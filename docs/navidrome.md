# navidrome — Reproductor de música self-hosted (API Subsonic)

## Qué es

Navidrome es un servidor de música autoalojado compatible con la API Subsonic.

- **App / imagen (`Image=`):** `docker.io/deluan/navidrome:latest`, contenedor `navidrome`.
- **Nº contenedores:** 1.
- **Red:** `proxy.network` (red edge de Traefik), alias `navidrome`.
- **Dominio:** `navidrome.${FQDN}` (router Traefik `navidrome`).
- **Puerto interno (Traefik):** `4533` (`traefik.http.services.navidrome.loadbalancer.server.port=4533`).
- No hay `PublishPort`: el acceso es solo vía Traefik.

## Ficheros

- Quadlet: `.config/containers/available/navidrome/navidrome.container`
- Unidades `.volume` (volúmenes nombrados gestionados por Podman):
  - `navidrome-music.volume` (`VolumeName=navidrome-music`) → `/music` (ro): biblioteca de música.
  - `navidrome-data.volume` (`VolumeName=navidrome-data`) → `/data` (rw): base de datos SQLite y caché.
- Config no secreta: no existe `.env` de stack (no hay `.config/navidrome/navidrome.env`).
- Secretos: ninguno.

## Cómo funciona

- **Red:** se une a `proxy.network`; Traefik lo descubre y enruta.
- **Enrutado Traefik:** `traefik.enable=true`, servicio `navidrome` puerto `4533`, router `navidrome` con `Host(`navidrome.${FQDN}`)`, entrypoint `websecure`, `certresolver=letsencrypt` y middlewares `seguridadHeaders@file,compresionHeaders@file`.
- **Volúmenes (nombrados):** `/music` (ro) con la biblioteca y `/data` (rw) con la BD, como volúmenes gestionados por Podman (`navidrome-music`, `navidrome-data`) declarados en sendas unidades `.volume`. Navidrome lee su configuración solo de variables de entorno (no hay fichero de config): usa los defaults `/music` y `/data`, que coinciden con los montajes. Al usar volúmenes (en lugar de binds) **no hay que crear ni `chown` directorios en el host**: Podman inicializa el volumen vacío con el propietario del punto de montaje de la imagen (uid 1000), que coincide con `User=1000:1000`.
- **Secretos / EnvironmentFile:** ninguno.
- **Socket del daemon:** no monta `podman.sock`.
- **Healthcheck:** no define `Health*`.
- **Hardening:** solo `User=1000:1000` (sin `NoNewPrivileges` ni `ReadOnly`).
- **AutoUpdate:** `AutoUpdate=registry` (imagen `latest`).
- **Arranque:** `After=network-online.target traefik.service`, `Restart=always`, `RestartSec=10s`, `StartLimitIntervalSec=300` y `StartLimitBurst=3` (van en `[Unit]`), `TimeoutStartSec=60`, `WantedBy=default.target`.

## Variables / configuración

| Var | Dónde | Valor | Descripción |
|---|---|---|---|
| `FQDN` | label del router | *(inyectada por systemd desde `~/.config/environment.d/fqdn.conf`)* | Dominio raíz; el stack usa `navidrome.${FQDN}` |

No hay `.env` de stack ni variables propias; Navidrome usa sus defaults (`/music`, `/data`).

## Cómo habilitar / desplegar

1. `cd .config/containers/available/navidrome && qctl install`
2. `systemctl --user daemon-reload`
3. (Opcional) Poblar la biblioteca copiando música dentro del volumen `navidrome-music`. Como el
   volumen va montado `ro` en navidrome, no se puede escribir desde la app: úsalo desde un
   contenedor auxiliar.
   ```bash
   podman run --rm \
     -v navidrome-music:/music:Z \
     -v /ruta/a/tu/musica:/src:ro,Z \
     docker.io/library/alpine:latest cp -a /src/. /music/
   ```

## Follow-ups

- Arranca con biblioteca vacía si el volumen `navidrome-music` está vacío.
- Sin healthcheck ni `NoNewPrivileges`.
- Imagen `latest` con `AutoUpdate=registry`.
- Falta `PodmanArgs=--init` respecto al esqueleto canónico.

## Estado de despliegue

Desplegado y verificado en producción (`new_atareao`) el 2026-11-09 (PLAN-011, issue #5), y
**desinstalado ese mismo día**: units desenlazados (`qctl uninstall`), volúmenes, secretos y datos
eliminados. Estado actual: **no desplegado**.

**2026-11-15 — binds → volúmenes nombrados.** Se rediseñó el stack para usar volúmenes gestionados
por Podman (`navidrome-music`, `navidrome-data`) en lugar de binds bajo `%h/.config/navidrome/`, en
línea con `jellyfin` (mismo patrón `User=1000:1000` + volúmenes `:Z`, verificado E2E). Ventajas:
desaparece el `mkdir` + `podman unshare chown/rm` (uid 1000 mapeado) tanto al desplegar como al
purgar (basta `qctl clean-volumes`). Contrapartida: la biblioteca debe repoblarse copiando la música
al volumen (ver «Cómo habilitar / desplegar»), no copiando ficheros a un directorio del host.
