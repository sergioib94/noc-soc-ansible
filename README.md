# noc-soc-ansible

Automatización con Ansible del lab NOC/SOC ([sergioib94.github.io](https://sergioib94.github.io)): Zabbix, Grafana, VictoriaMetrics, Loki/Alloy, n8n y el mecanismo de backup con Restic, todo gestionado por código en vez de a mano.

Este repositorio es la continuación natural de la serie de posts sobre el lab:
- [Backups con Restic (I)](https://sergioib94.github.io/homelab/devops/backups/2026/08/04/lab-soc-noc-backup-1.html)
- [Backups con Restic (II): destruyendo el lab a propósito](https://sergioib94.github.io/homelab/devops/backups/2026/08/04/lab-soc-noc-backup-2.html)

## Qué gestiona

| Rol | Qué hace |
|---|---|
| `docker_base` | Instala Docker Engine + plugin de Compose, crea la red compartida `noc-soc-shared` y el directorio base del lab |
| `restic` | Instala el binario de Restic, inicializa los repositorios (local y Backblaze B2), despliega el script de backup |
| `zabbix_stack` | Postgres, Zabbix server y Zabbix web, con arranque secuencial (Postgres primero, verificado con `pg_isready`) |
| `monitoring_stack` | VictoriaMetrics, Grafana, node-exporter, cadvisor |
| `logging_stack` | Loki + Alloy, con `discovery.docker` y relabeling de contenedores |
| `automation_stack` | n8n |
| `backup_alerting` | Regla de alerta de Grafana ("Failed Backup") provisionada por fichero, y cron diario del backup |

## Requisitos

- Ubuntu/WSL2 con `sudo` disponible
- Ansible ≥ 2.16
- Colección `community.docker`

```bash
sudo apt update && sudo apt install -y ansible
ansible-galaxy collection install -r requirements.yml
```

## Estructura

```
noc-soc-ansible/
├── ansible.cfg
├── requirements.yml
├── inventory/
│   └── hosts.yml
├── group_vars/
│   └── all/
│       ├── vars.yml       # variables en claro
│       └── vault.yml      # secretos, cifrado con ansible-vault
├── roles/
│   ├── docker_base/
│   ├── restic/
│   ├── zabbix_stack/
│   ├── monitoring_stack/
│   ├── logging_stack/
│   ├── automation_stack/
│   └── backup_alerting/
└── site.yml                # playbook principal
```

## Puesta en marcha desde cero

1. Clona el repositorio:
   ```bash
   git clone git@github.com:sergioib94/noc-soc-ansible.git
   cd noc-soc-ansible
   ```

2. Crea el fichero de contraseña del vault (no se versiona):
   ```bash
   echo 'tu-contraseña-de-vault' > .vault_pass
   chmod 600 .vault_pass
   ```

3. Rellena los secretos reales en el vault:
   ```bash
   ansible-vault edit group_vars/all/vault.yml --vault-password-file .vault_pass
   ```
   Variables necesarias:
   ```yaml
   vault_restic_password: "..."
   vault_b2_account_id: "..."
   vault_b2_account_key: "..."
   vault_zabbix_postgres_password: "..."
   ```

4. Ajusta `group_vars/all/vars.yml` si el usuario o las rutas de repositorio de Restic difieren de las por defecto:
   ```yaml
   lab_user: sergioib
   noc_soc_home: "/home/{{ lab_user }}/noc-soc"
   restic_repo_local: "/mnt/c/Users/sergio.ib/noc-soc-backups/restic-repo"
   restic_repo_remote: "b2:noc-soc-restic-backup:restic-repo"
   ```

5. Comprueba la conexión:
   ```bash
   ansible lab -m ping
   ```

6. Aplica el playbook completo:
   ```bash
   ansible-playbook site.yml --ask-become-pass --diff
   ```

## Ejecutar un único rol

Cada rol tiene su tag en `site.yml`, útil para iterar sin recorrer el playbook entero:

```bash
ansible-playbook site.yml --ask-become-pass --diff --tags monitoring_stack
```

## Notas y decisiones tomadas

- **`--check` no es fiable con el rol `restic`**: la descarga/descompresión/instalación del binario son pasos encadenados que el modo dry-run no ejecuta de verdad, así que una tarea posterior puede fallar por depender de un fichero que `--check` "dijo" haber creado sin crearlo. Para ese rol, valida con `--diff` sin `--check`.
- **`ansible_user_id` no es fiable con `become: true` a nivel de play**: los hechos se recogen ya como el usuario elevado. Por eso existe la variable explícita `lab_user` en vez de depender de los hechos de Ansible.
- **Los nombres de servicio de Compose no coinciden con los nombres de contenedor**: `docker compose stop/up` necesitan el nombre de servicio (`postgres-server`), no el de contenedor (`zabbix-postgres-server-1`). Confirmar con `docker compose config --services` si se añaden stacks nuevos.
- **`zabbix_stack` levanta Postgres en un paso separado**, con espera activa vía `pg_isready` ejecutado dentro del contenedor (no `wait_for` contra el host, porque `postgres-server` no publica el puerto 5432 fuera de la red Docker interna).
- **La regla de alerta de Grafana depende de `datasourceUid`**, un identificador interno de la instancia. Si se reconstruye Grafana desde cero sin provisionar también el datasource por código, ese UID no está garantizado — pendiente de mejora futura.

## Próximos pasos

- Provisionar el datasource de VictoriaMetrics en Grafana por código, para eliminar la dependencia del UID fijo en la regla de alerta.
- Prueba de destrucción completa (host + configuración, no solo los volúmenes de datos) usando este playbook como mecanismo único de reconstrucción.
- Terraform para el aprovisionamiento de infraestructura, el día que parte del lab viva fuera de esta máquina (candidato: una VM de Azure).
