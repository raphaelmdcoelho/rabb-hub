# rabb-hub

Public page with the latest updates to the software on rabb.com.br: <https://rabb.com.br/novidades/>.

## Post an update

Copy an `<article>` in `public/index.html`, paste it at the top of the list and push to `main`.

## Deploy

Every push to `main` copies `docker-compose.yml` and `public/` to `/opt/novidades` on the VPS and runs `docker compose up -d`.
The repository needs the secrets `VPS_SSH_KEY`, `VPS_KNOWN_HOSTS`, `VPS_USER`, `VPS_HOST` and `VPS_PORT`.

The route lives in [rabb-reverse-proxy](https://github.com/raphaelmdcoelho/rabb-reverse-proxy), in `sites/root.caddy`.
