# Chatwoot en un VPS STARDREW (Debian 13 «trixie» + nginx, sin Docker)

Esta carpeta es la colección Ansible **`stardrew.chatwoot`** (rol `stardrew.chatwoot.chatwoot`, playbook `stardrew.chatwoot.admin`). [vps-setup](https://github.com/stardrew-labs/vps-setup) la instala en los servidores que listan `chatwoot` en sus `apps`, fijada a un tag de este repo en `vps-inventory/apps.yml`. Qué es este fork y cómo se sigue a upstream: [`../STARDREW.md`](../STARDREW.md).

## Qué instala

| Pieza | Dónde | Notas |
|---|---|---|
| Usuario, carpetas, base de datos | `chatwoot` (sin shell), `/opt/chatwoot`, `/var/lib/chatwoot`, `/etc/chatwoot` | rol `app_base` de vps-setup |
| PostgreSQL 19 | base `chatwoot`, socket + `peer` (sin contraseña) | extensiones `vector` (pgvector), `pg_trgm`, `pgcrypto`, `pg_stat_statements` creadas como superusuario |
| Redis propio | `chatwoot-redis.service`, solo socket `/run/chatwoot-redis/redis.sock`, `maxmemory` 256 MB | `REDIS_URL` en `/etc/chatwoot/runtime.env` |
| Ruby 3.4.13 y Node.js 24 | `/opt/chatwoot/ruby/current`, `/opt/chatwoot/node/current` | propios de Chatwoot; pnpm sale del `corepack` de ese Node (versión fijada en `package.json`) |
| Código | `/opt/chatwoot/releases/<versión>`, enlace `/opt/chatwoot/current` | clon de este repo en `chatwoot_version`; se compila **una sola vez por versión** (gemas en `vendor/bundle`, `pnpm install`, `assets:precompile`) y luego `rails db:chatwoot_prepare` (esquema + semillas la primera vez, migraciones después) |
| Datos | `/var/lib/chatwoot/storage` (adjuntos, avatares), `/var/lib/chatwoot/tmp/<versión>` | enlazados como `storage/` y `tmp/` de cada versión; los servicios ven `/opt` en solo lectura |
| Web | `chatwoot-web.service`: Puma en `127.0.0.1:3100` | `MemoryMax=1G` |
| Worker | `chatwoot-worker.service`: Sidekiq (`config/sidekiq.yml`, 5 hilos) | `MemoryMax=1G` |
| nginx + TLS | `conf.d/chatwoot.conf` para `chat.stardrew.com`, certificado con el rol `tls` | websockets en `/cable`, `client_max_body_size 40m`, `/vite/assets/` desde disco, `limit_req` `chatwoot_auth` en inicio de sesión y contraseñas, `/installation/` cerrado (ver «Primer administrador») |
| Copias | `chatwoot-backup.timer` (diario, 03:45): `pg_dump` + `tar` de `storage/` | en `/var/lib/chatwoot/backups`, se guardan las 7 más recientes de cada tipo |

Lo que **no** hace: no habilita el registro público (`ENABLE_ACCOUNT_SIGNUP=false`), no envía métricas de uso al hub de Chatwoot (`DISABLE_TELEMETRY=true`) ni usa su relé de notificaciones push para la app móvil (`ENABLE_PUSH_RELAY_SERVER=false`). El trabajo diario `CheckNewVersionsJob` de upstream sigue consultando a `hub.2.chatwoot.com` la última versión (envía id de instalación, versión y dominio; sin métricas): upstream no trae una variable para apagarlo.

## Variables

En `vps-inventory/host_vars/<host>/main.yml` (todas opcionales; valores por defecto en `roles/chatwoot/defaults/main.yml`):

| Variable | Por defecto | Para qué |
|---|---|---|
| `chatwoot_domain` | `chat.stardrew.com` | dominio público (`FRONTEND_URL`, nginx, certificado) |
| `chatwoot_repo` | `https://github.com/stardrew-labs/chatwoot.git` | de dónde se clona el código; por SSH el servidor necesita una deploy key. Sin llave: `https://github.com/chatwoot/chatwoot.git` (upstream) o el fork por https si es público |
| `chatwoot_version` | `v4.20.3` | tag (o rama/commit) que se instala. Cambiarlo compila una versión nueva, migra y cambia `current` |
| `chatwoot_runtimes` | `{}` | sobrescribe `chatwoot_runtime_defaults` (`ruby: "3.4.13"`, `node: "24"`, `postgresql: 19`). Súbelos junto con `chatwoot_version` cuando upstream cambie `.ruby-version` o `engines` |
| `chatwoot_redis_maxmemory` | `256mb` | memoria máxima del Redis propio |
| `chatwoot_enable_account_signup` | `false` | registro de cuentas desde la pantalla de inicio |
| `chatwoot_rails_max_threads` / `chatwoot_sidekiq_concurrency` | `5` / `5` | hilos de Puma y de Sidekiq |
| `chatwoot_allow_private_network` | `true` | `SAFE_FETCH_ALLOW_PRIVATE_NETWORK`: permite webhooks a `127.0.0.1` (Evolution API). Ponlo en `false` si ningún servicio local recibe webhooks |
| `chatwoot_mailer_sender_email` | `Chatwoot <noreply@chat.stardrew.com>` | remitente de los correos |
| `chatwoot_smtp_address`, `_port`, `_domain`, `_username`, `_authentication`, `_enable_starttls_auto` | vacío, `587`, el dominio, vacío, `login`, `true` | SMTP saliente; con la dirección vacía no se envía correo (invitaciones y recuperación de contraseña no llegan) |
| `chatwoot_extra_env` | `{}` | más variables de `.env.example` de upstream, p. ej. `{LOG_LEVEL: warn}` |

## Claves del vault

En `vps-inventory/host_vars/<host>/vault.yml` (cifrado con ansible-vault):

| Clave | Cómo se genera |
|---|---|
| `chatwoot_secret_key_base` | `openssl rand -hex 64` (obligatoria; hexadecimal, 64+ caracteres) |
| `chatwoot_smtp_password` | la del proveedor de correo; solo si `chatwoot_smtp_address` no está vacío |

El rol las escribe en `/etc/chatwoot/chatwoot.env` (`chatwoot:chatwoot`, 0600). Cambiar una reinicia web y worker.

## Cómo aplicarlo

```bash
# en vps-setup, mientras se prueba la receta local (luego: make deps vuelve a la versión fijada)
make app-dev SRC=../chatwoot/deploy
# vps-inventory/hosts.yml:      apps: [trazer, chatwoot]   en el servidor (p. ej. st1)
# vps-inventory/host_vars/st1/: valores de arriba + chatwoot_secret_key_base en vault.yml
make apply HOST=st1
```

La primera pasada tarda (compilar Ruby, gemas y assets: 15–30 min en 2 CPU). Las siguientes no compilan nada mientras `chatwoot_version` no cambie (marcas `.stardrew-built` y `.stardrew-migrated` dentro de cada versión) y deben terminar con `changed=0`.

Para fijar la receta: tag en este repo y, en `vps-inventory/apps.yml`:

```yaml
  - name: https://github.com/stardrew-labs/chatwoot.git#/deploy
    type: git
    version: <tag>
```

**Actualizar Chatwoot**: sincroniza el fork (`../STARDREW.md`), cambia `chatwoot_version` (y `chatwoot_runtime_defaults` si upstream subió Ruby o Node) y `make apply`. La versión anterior queda en `/opt/chatwoot/releases/` para volver atrás (volver atrás de una migración de base de datos requiere restaurar la copia). Las versiones viejas se borran a mano junto con su `/var/lib/chatwoot/tmp/<versión>`.

## Primer administrador

La página de primer uso de Chatwoot (`/installation/onboarding`) crea un superadministrador para quien la abra primero, así que nginx la cierra. La cuenta y su administrador se crean desde vps-setup:

```bash
make play P=stardrew.chatwoot.admin HOST=st1
```

Pide correo, nombre y nombre de la cuenta (empresa), crea la cuenta y el usuario `SuperAdmin` confirmado e imprime **una sola vez** una contraseña aleatoria: entrégala por un canal privado y cámbiala al entrar. La consola de superadministración queda en `https://chat.stardrew.com/super_admin`.

## Copias

`chatwoot-backup.timer` deja cada día en `/var/lib/chatwoot/backups/`:

- `chatwoot-db-<fecha>.dump`: `pg_dump --format=custom` de la base `chatwoot`.
- `chatwoot-storage-<fecha>.tar.gz`: los archivos de `/var/lib/chatwoot/storage`.

Se conservan las 7 más recientes de cada tipo. Están en el mismo disco que el servidor: cópialas fuera del VPS (p. ej. `rsync` desde tu equipo). Restaurar (con web y worker detenidos):

```bash
sudo systemctl stop chatwoot-web chatwoot-worker
sudo -u chatwoot bash -c 'set -a; . /etc/chatwoot/runtime.env; pg_restore --clean --if-exists --no-owner -d chatwoot /var/lib/chatwoot/backups/chatwoot-db-<fecha>.dump'
sudo -u chatwoot tar -C /var/lib/chatwoot -xzf /var/lib/chatwoot/backups/chatwoot-storage-<fecha>.tar.gz
sudo systemctl start chatwoot-web chatwoot-worker
```

Copia manual en cualquier momento: `sudo systemctl start chatwoot-backup.service`.

## Verificación

```bash
systemctl status chatwoot-web chatwoot-worker chatwoot-redis
curl -sI http://127.0.0.1:3100/ | head -1           # en el servidor
curl -s https://chat.stardrew.com/api | head -c 200  # desde fuera: versión de la instalación
journalctl -u chatwoot-web -u chatwoot-worker -f
```

## Conectar Evolution API (WhatsApp) — paso manual

Evolution API trae una integración propia con Chatwoot: crea en Chatwoot una bandeja de tipo **API** y sincroniza los mensajes en ambos sentidos. Ambos corren en el mismo servidor y se hablan por `127.0.0.1` (Evolution en `8085`, sin dominio público; Chatwoot en `3100`).

1. **Token de Chatwoot**: entra a Chatwoot con un administrador de la cuenta → *Perfil › Token de acceso* y cópialo. Anota también el **id de la cuenta** (el número en la URL: `/app/accounts/<id>/…`).
2. **Evolution** debe tener la integración activa (`CHATWOOT_ENABLED=true` en su configuración) y su `SERVER_URL` debe ser una dirección que Chatwoot alcance, p. ej. `http://127.0.0.1:8085`, porque Chatwoot envía las respuestas de los agentes al webhook `SERVER_URL/chatwoot/webhook/<instancia>`. Eso exige `chatwoot_allow_private_network: true` (el valor por defecto).
3. **Configura la instancia** (desde el servidor o por túnel SSH a `127.0.0.1:8085`):

   ```bash
   curl -s -X POST http://127.0.0.1:8085/chatwoot/set/<instancia> \
     -H "apikey: <clave de Evolution>" -H 'Content-Type: application/json' \
     -d '{
       "enabled": true,
       "accountId": "<id de la cuenta>",
       "token": "<token de acceso de Chatwoot>",
       "url": "http://127.0.0.1:3100",
       "nameInbox": "WhatsApp",
       "signMsg": true,
       "reopenConversation": true,
       "conversationPending": false,
       "importContacts": false,
       "importMessages": false,
       "autoCreate": true
     }'
   ```

   Con `autoCreate: true` Evolution crea la bandeja API y su webhook. Comprueba con `GET /chatwoot/find/<instancia>`.
4. Escribe al número de WhatsApp: la conversación debe aparecer en la bandeja; responde desde Chatwoot y debe llegar al teléfono. Si no llega, revisa `journalctl -u chatwoot-worker` (errores del webhook) y los registros de Evolution.

Los nombres de campos son los de Evolution API v2; si la versión instalada difiere, revisa su documentación (`/chatwoot/set`).

## Revisar la receta

Desde esta carpeta: `ansible-lint`. Scripts: `shellcheck bin/*`. Sin Docker: la receta se prueba en un servidor de pruebas con `make app-dev` y `make apply`.
