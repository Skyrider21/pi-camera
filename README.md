# pi-camera

Container image that turns a Raspberry Pi with a camera module into a camera for a
**Watch Grandma** server: it streams H.264 from the camera to the server and follows
its control connection (commands, status reports).

```
docker pull ghcr.io/skyrider21/pi-camera:latest
```

This repository holds the documentation and a compose file for the image. The image
is built from the main project, which is not public.

## What it does

- Captures with `rpicam-vid` (libcamera) and sends H.264 over **RTSP** to the
  server's media server: `rtsp://SERVER_HOST:8554/DEVICE_ID`.
- Connects to the server over a **WebSocket** (`wss://SERVER_HOST/ws/device`),
  authenticates with the device token and reports its status every 10 seconds.
- Runs unprivileged: UID 10001, all capabilities dropped, only the camera's device
  nodes passed in, 256 MB memory limit.

It only makes outgoing connections, to SERVER_HOST on TCP **443** (WebSocket)
and **8554** (RTSP).

## Requirements

| | |
|---|---|
| Board | Raspberry Pi 3B or newer |
| OS | Raspberry Pi OS **64-bit** (`uname -m` shows `aarch64`) |
| Camera | Raspberry Pi camera module on the CSI port (tested: Camera Module v2.1, IMX219) |
| Software | Docker Engine with Compose v2 |
| Network | A route from the Pi to the server (VPN, Tailscale, LAN). The stack does not set one up. |
| Server | A Watch Grandma server with the camera registered under Admin → Devices |

Check that the Pi sees the camera before starting:

```sh
rpicam-hello --list-cameras     # should list e.g. imx219
```

If it lists nothing although the cable is fine, set the sensor explicitly in
`/boot/firmware/config.txt` and reboot:

```
camera_auto_detect=0
dtoverlay=imx219
```

## Setup

1. Register the camera on the server (Admin → Devices): choose an ID, a profile
   (**Fixed camera** for a camera without pan/tilt), and generate a token.
2. On the Pi:
   ```sh
   git clone https://github.com/Skyrider21/pi-camera.git && cd pi-camera
   cp .env.example .env && chmod 600 .env
   # fill in .env
   docker compose up -d
   docker compose logs -f
   ```
   With a Docker UI such as Arcane or Portainer, paste `compose.yml` and set the
   variables there instead.

## Settings

| Variable | Required | Meaning |
|---|---|---|
| `DEVICE_ID` | yes | Camera ID as registered on the server. Also the RTSP path. |
| `DEVICE_TOKEN` | yes | Token generated for this camera on the server. |
| `SERVER_HOST` | yes | Server host name, without scheme. TLS is checked against it. |
| `SERVER_IP` | yes | Address the Pi reaches `SERVER_HOST` at; pinned in the container's `/etc/hosts`. |
| `PI_CAMERA_VERSION` | no | Image tag, default `latest`. `sha-<short commit>` tags pin a version. |
| `RUST_LOG` | no | Log filter, default `info`; `device_agent=debug` for details. |

## Device nodes

`compose.yml` passes the device nodes of a **Pi 3B** with a CSI camera on Raspberry
Pi OS trixie, plus the `video` group (GID 44) that owns them. Other models can name
them differently; compare with

```sh
ls -l /dev/video* /dev/v4l-subdev* /dev/media* /dev/vchiq /dev/dma_heap/
getent group video
```

and adjust `devices:` and `group_add:`. Docker refuses to start the container if a
listed node does not exist.

## Troubleshooting

| Symptom | Likely cause |
|---|---|
| `no cameras available` / `Device node /dev/v4l-subdev0 can't` | Camera not detected on the host (see Requirements), or a device node (often `/dev/v4l-subdev*`) missing from `devices:` |
| `Permission denied` on `/dev/video*` or `/dev/dma_heap` | Wrong group in `group_add:` |
| WebSocket connection refused / timeout | No route to `SERVER_IP` on TCP 443, or wrong `SERVER_IP` |
| `401` from the server | Wrong `DEVICE_ID` or `DEVICE_TOKEN` |
| Connected, but no picture | TCP 8554 not reachable on `SERVER_IP` |
| Freezes under load | Weak power supply: `vcgencmd get_throttled` should print `0x0` |
