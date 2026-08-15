# reverse_proxy

Reverse proxy con TLS local (CA propia vía mkcert) y autenticación centralizada
(SSO + 2FA con Authelia) delante de Grafana, Zabbix y n8n.

## Qué hace

1. Crea la red Docker `lab_proxy`, compartida por Traefik y los backends.
2. Genera una CA local con mkcert y un certificado wildcard `*.lab.local`,
   para servir TLS válido sin depender de un dominio público.
3. Despliega Traefik (v3.6) como único punto de entrada HTTP/HTTPS,
   con descubrimiento automático de servicios vía labels de Docker.
4. Despliega Authelia como capa de autenticación (SSO a nivel de proxy + 2FA TOTP),
   aplicada como middleware `forwardAuth` a cada servicio protegido.

## Requisitos previos

- Docker Engine con soporte de compose v2.
- Resolución de nombres para `*.lab.local` (hosts file en Windows y WSL2 —
  ver sección "Resolución de nombres" más abajo).
- Secretos de Authelia definidos en `group_vars/all/vault.yml` (ansible-vault):
  - `vault_authelia_session_secret`
  - `vault_authelia_storage_encryption_key`
  - `vault_authelia_jwt_secret`

## Variables (`defaults/main.yml`)

| Variable | Descripción | Valor por defecto |
|---|---|---|
| `lab_domain` | Dominio interno del lab | `lab.local` |
| `lab_base_dir` | Directorio base donde se despliegan los archivos | `/home/sergioib/noc-soc-ansible` |
| `traefik_image` | Imagen de Traefik | `traefik:v3.6` |
| `authelia_image` | Imagen de Authelia | `authelia/authelia:latest` |

## Despliegue

```bash
ansible-playbook site.yml --ask-vault-pass --ask-become-pass --tags reverse_proxy
```

## Paso manual obligatorio (fuera de Ansible)

La CA generada por mkcert debe importarse manualmente en el almacén de
certificados de confianza de Windows (no automatizable desde WSL2/Ansible sin
privilegios elevados en el host Windows):

1. Copiar `certs/ca/rootCA.pem` a una ruta accesible desde Windows.
2. `certmgr.msc` → *Entidades de certificación raíz de confianza* → *Certificados*
   → clic derecho → *Todas las tareas* → *Importar...* → seleccionar el archivo.

## Migración de servicios existentes al proxy

Para cada servicio a proteger (patrón aplicado a Grafana, Zabbix-web y n8n):

1. Añadir la red `lab_proxy` al servicio.
2. Eliminar su bloque `ports:` (deja de exponerse directo al host).
3. Añadir labels de Traefik:
```yaml
   labels:
     - "traefik.enable=true"
     - "traefik.http.routers.<nombre>.rule=Host(`<subdominio>.lab.local`)"
     - "traefik.http.routers.<nombre>.entrypoints=websecure"
     - "traefik.http.routers.<nombre>.tls=true"
     - "traefik.docker.network=lab_proxy"
     - "traefik.http.services.<nombre>.loadbalancer.server.port=<puerto_interno>"
     - "traefik.http.routers.<nombre>.middlewares=authelia@file"
```

## Limitaciones conocidas

- **SSO a nivel de proxy, no de aplicación**: Authelia protege el acceso a la
  ruta, pero cada app (Grafana, Zabbix, n8n) mantiene su propio login interno.
  Grafana soporta auto-login vía headers (`auth.proxy`); Zabbix y n8n no de
  forma fiable/nativa — no implementado en esta fase.
- El registro TOTP se pierde si se recrea el volumen `authelia-data`
  (ej. tras un cambio de secretos en el vault) — requiere re-registro manual.

## Troubleshooting

- **Traefik en bucle `client version too old`**: bug de versiones ≤v3.5.x
  con Docker Engine recientes — solucionado fijando `traefik_image: traefik:v3.6`
  o superior.
- **Authelia `encryption key does not appear to be valid`**: la base de datos
  SQLite fue cifrada con un `storage.encryption_key` distinto al configurado
  actualmente. Solución: eliminar el volumen `authelia-data` y dejar que se
  recree (implica volver a registrar el TOTP).
