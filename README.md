# DropLink

Send text and files between devices in a room. Nothing is uploaded or stored: devices connect to each other directly,
and a small TURN relay carries the (encrypted) traffic for networks that cannot connect directly.

- Open a room and you are in the app as soon as its code appears. Read the 6-character code (it also shows a phonetic spelling) to other people, or join by typing a code on the on-screen keyboard (a hardware keyboard works too; `1` and `2` are shortcuts on the start screen).
- Nobody types a name: each person gets a callsign and colour (Ember, Saffron, Volt, Mint, Ice, Lilac, Orchid, Rose: eight hues kept far apart), unique within the room. Your colour marks everything you send.
- Anything you send is held on your device and handed to everyone who joins later, so you can share first and have people join afterwards. People who joined earlier get it live.
- The host approves each person (one tap) while the guest waits on a "Knocking on" screen. Room settings (host only): the maximum number of people (2 to 8), lock the room, auto-admit (no approval), a new code (the old one stops working) and close the room. Everyone is linked to everyone.
- Leaving or closing starts a 10-second countdown that can be cancelled. When the host leaves, a random member becomes host and keeps the same code; closing the room disconnects everyone.
- A `?c=CODE` link opens the join panel with the code filled in and knocks straight away.
- Held items live in the sender's open tab. If a sender closes the page, what only they had is gone.
- Light and dark themes follow the device until someone taps the sun/moon button; that choice is remembered.

## Screenshots

![Start screen](docs/screenshots/start.webp)

| ![A room, seen by the host](docs/screenshots/room-host.webp) | ![Letting someone in](docs/screenshots/knock.webp) | ![The same room, seen by a guest](docs/screenshots/room-guest.webp) |
|---|---|---|

## Run it
You do not build anything locally: GitHub builds the image and publishes it to `ghcr.io/trentnbauer/droplink` (see Versions below).
```
cp .env.example .env     # set TURN_HOST and TURN_SECRET (openssl rand -hex 24)
docker compose up -d
```
To update later: `docker compose pull && docker compose up -d`. In Portainer, redeploy the stack with "Re-pull image" ticked.
The web app is on port `WEBPORT` (default 3000). Put it behind a Cloudflare Tunnel or any reverse proxy. It must be served over
HTTPS for browsers to allow everything it needs.

- **Dockflare:** use the complete `docker-compose.dockflare.yml` instead of `docker-compose.yml` (web app, relay and Dockflare labels in one file):
  `docker compose -f docker-compose.dockflare.yml up -d`. Set `DOMAIN`, `SUBDOMAIN` (with its trailing dot) and `HOSTNAME` in `.env`. Dockflare then creates the hostname and tunnel route.
- **Plain Cloudflare Tunnel:** `docker compose --profile tunnel up -d` with `TUNNEL_TOKEN` set, hostname pointing at `http://app:3000`.

Two containers:
- **app**: serves the page and hands each device short-lived relay credentials at `/config.json` (valid 24 hours, derived from `TURN_SECRET`). Read-only filesystem, nothing written to disk.
- **turn**: a [coturn](https://github.com/coturn/coturn) relay on the host network.

## The relay needs open ports
A Cloudflare Tunnel only carries web traffic, so the relay has to be reachable directly:
- Forward **UDP and TCP 3478** and **UDP 49160-49300** from your router to this machine.
- `TURN_HOST` is the name or IP devices use from outside. If it is a DNS name, make it **DNS only** (grey cloud in Cloudflare).
- If the machine is behind NAT, set `TURN_EXTERNAL_IP=PUBLIC_IP/LAN_IP` (for example `203.0.113.5/10.0.0.246`).

Without a relay, joining fails after 20 seconds with "Couldn't connect to the host" on networks that block direct links (mobile data, strict routers, offices, two devices behind one router).

To test the relay, set `ICE_POLICY=relay` in `.env` and restart: every connection is then forced through it, so if people still connect, the relay works. Remove it afterwards.

## Notes
- The relay refuses to forward to private address ranges (10/8, 172.16/12, 192.168/16, 127/8, link-local), so the public credentials cannot be used to reach into your home network. Set `TURN_ALLOW_PRIVATE=1` only for testing on a private network.
- Devices find each other through the public PeerJS broker (`0.peerjs.com`), which sees connection setup (IP addresses) but never files or text. To use your own broker, pass `{ host, port, path, secure }` to `new Peer(...)` in `public/app.js` and add it to the CSP in `public/index.html`.
- No build step. The design is "7a HUD / signal orange": colours are the CSS variables at the top of `public/style.css` (a dark set and a light set). Fonts (Archivo, IBM Plex Mono) and icons (Phosphor, inline sprite in `index.html`) are self-hosted for the strict CSP. Animations stop when the device asks for reduced motion.
- Tests: `npm test` (server only; no dependencies to install).

## Versions and releases
Images are built by `.github/workflows/docker.yml` (it runs the tests first, and builds for amd64 and arm64).
- **Automatic:** every merge to `main` gets the next version number (`0.3.0`, `0.3.1`, `0.3.2`, ...), is tagged `vX.Y.Z`, published as a GitHub release, and the image is tagged `X.Y.Z`, `X.Y`, `X` and `latest` (plus `sha-<commit>`).
- **Bump the minor or major version** by editing `version` in `package.json` (for example `0.4.0`). The patch number is always automatic.
- **A tag pushed by hand** (for example `v1.0.0`) builds that exact version. Pre-release tags such as `v1.0.0-rc.1` get only their own tag, never `latest`.
- **Pull requests** only test and build, they do not publish, and report themselves as `dev-<commit>`.
- **Pin a version** with `DROPLINK_VERSION=0.3.1` in `.env`. The default is `latest`.
- **Which version is running:** shown bottom right of the start screen, at `/version`, in the startup log, and in the image labels (`docker inspect`).
- **First time:** the package is private until you make it public (GitHub > your profile > Packages > droplink > Package settings > Change visibility), or run `docker login ghcr.io` on the host.
