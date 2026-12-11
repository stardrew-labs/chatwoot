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

## Publicar una versión STARDREW (interfaz precompilada y firmada)

La interfaz web (vite) necesita ~5 GB de RAM para compilar, así que se compila en GitHub Actions y no en el VPS:

1. Rama `stardrew` al día con la versión de upstream elegida (ver «Sincronizar»).
2. `git tag v4.20.3-stardrew.1 && git push origin v4.20.3-stardrew.1` (`N` sube con cada cambio nuestro sobre la misma versión).
3. `.github/workflows/stardrew-release.yml` compila con el mismo `deploy/bin/chatwoot-release` que usa el servidor,
   firma tras tu aprobación (entorno `production`, solo etiquetas `v*-stardrew.*`; llave de repos públicos de la organización, secreto `STARDREW_PUBLIC_SIGNING_KEY`) y publica
   `chatwoot-assets-<tag>.tar.gz` + `.sig` + `.sha256` en la release.
4. En vps-inventory: `chatwoot_version: v4.20.3-stardrew.1` y `make apply`. El servidor instala solo las gems,
   verifica la firma y usa la interfaz descargada. Sin release publicada compila todo allí (como antes).

`deploy/bin/stardrew-sign` es copia de `vps-setup/roles/app_base/files/stardrew-sign` (deben ser iguales).

### Workflows de upstream en el fork

Los workflows de Chatwoot (Docker, specs, stale, lock, nightly…) no aplican aquí. Tras crear el fork se desactivan:
`gh workflow list -R stardrew-labs/chatwoot` y `gh workflow disable <nombre> -R stardrew-labs/chatwoot` para todos
menos «STARDREW release (prebuilt assets)». No se borran del repo para no generar conflictos al sincronizar.
