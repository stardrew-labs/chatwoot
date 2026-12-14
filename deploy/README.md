# Chatwoot en nuestros servidores

**Chatwoot es la bandeja donde el equipo responde a los clientes:** WhatsApp, correo y web en un solo lugar. El nuestro está en [chat.stardrew.com](https://chat.stardrew.com). Esta carpeta dice cómo se instala; [`vps-setup`](https://github.com/stardrew-labs/vps-setup) hace el trabajo.

## Cómo se usa

1. En `vps-inventory`, agrega `chatwoot` a las apps del servidor y su clave `chatwoot_secret_key_base` al baúl (`openssl rand -hex 64`).
2. Desde `vps-setup`, aplica: `make apply HOST=st1`. La primera vez tarda, porque compila.
3. Crea el primer administrador: `make play P=stardrew.chatwoot.admin HOST=st1`. Te muestra la contraseña **una sola vez**.

## Lo que harás casi siempre

| Quiero… | Cómo |
|---|---|
| Cambiar el dominio, el correo saliente u otra opción | Su valor en `vps-inventory` y `make apply HOST=st1` |
| Subir de versión | [Seguir a Chatwoot](../STARDREW.md#seguir-a-upstream), cambiar `chatwoot_version` y `make apply HOST=st1` |
| Conectar WhatsApp | [Unirlo con Evolution](DETAILS.md#conectar-evolution-api-whatsapp--paso-manual) |
| Sacar una copia ahora | En el servidor: `sudo systemctl start chatwoot-backup` |
| Recuperar una copia | [Copias](DETAILS.md#copias) |

Cada noche se guarda una copia y se conservan las 7 últimas. **Quedan en el mismo servidor:** si importa no perderlas, llévalas a otro lugar.

## Si algo falla

| Pasa esto | Haz esto |
|---|---|
| La página no abre | En el servidor: `systemctl status chatwoot-web chatwoot-worker chatwoot-redis` |
| Los mensajes de WhatsApp no llegan o no salen | Revisa `journalctl -u chatwoot-worker` y que Evolution siga conectado |
| No llegan los correos de invitación | Falta configurar el correo saliente (`chatwoot_smtp_address`) |

## Para saber más

| Guía | Cuándo leerla |
|---|---|
| [Detalle de la instalación](DETAILS.md) | Vas a cambiar la receta o a resolver un problema del servidor |
| [Nuestra copia de Chatwoot](../STARDREW.md) | Vas a traer una versión nueva |
