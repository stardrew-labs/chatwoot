# Chatwoot en STARDREW

Este repositorio (`stardrew-labs/chatwoot`) es el fork de STARDREW de [Chatwoot](https://github.com/chatwoot/chatwoot), la bandeja de atención multicanal (WhatsApp vía Evolution API, correo, web) que corre en `chat.stardrew.com`.

- **Upstream**: `https://github.com/chatwoot/chatwoot` (remoto `upstream`).
- **Versión fijada**: `v4.20.3` (rama `stardrew` = ese tag + nuestros archivos).
- **Lo nuestro**: solo `deploy/` (colección Ansible `stardrew.chatwoot` que instala Chatwoot con vps-setup, sin Docker; ver [`deploy/README.md`](deploy/README.md)) y este archivo. El código de upstream no se modifica salvo que sea estrictamente necesario; cualquier cambio así se anota aquí abajo.

## Seguir a upstream

```bash
git fetch upstream --tags
git checkout stardrew
git rebase <nuevo-tag>          # o: git merge <nuevo-tag>
```

Luego:

1. Revisa si upstream cambió `.ruby-version` o `engines` de `package.json` y ajusta `chatwoot_runtime_defaults` en `deploy/roles/chatwoot/defaults/main.yml`.
2. Revisa cambios en `.env.example`, `config/database.yml`, `Procfile` y `deployment/` por variables o procesos nuevos.
3. Sube `chatwoot_version` (por defecto de la receta) al nuevo tag y la `version` de `deploy/galaxy.yml`.
4. Publica (push de `stardrew` y un tag de la receta) y fíjala en `vps-inventory/apps.yml`; `make deps && make apply HOST=<host>` en vps-setup.

## Cambios al código de upstream

Ninguno.
