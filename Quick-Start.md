# Quick start with Docker

This starts Athena's web interface. It does not install or start Hermes Agent
or the Hermes Gateway; those must already be running.

## 1. Create the environment file

Create a file named `.env.hermes-web` in a directory you can keep for Athena.
For a Hermes Gateway running on the same machine as Docker, add:

```dotenv
HERMES_GATEWAY_URL=http://host.docker.internal:9119
HERMES_GATEWAY_NAME=Local Hermes
HERMES_HOME=/data/hermes
```

If your gateway runs elsewhere, set `HERMES_GATEWAY_URL` to an HTTP(S) address
the Docker host can reach. See [Gateway configuration](Gateway-Configuration).

## 2. Start Athena

Run this command from the directory containing `.env.hermes-web`:

```sh
docker run -d \
  --name athena \
  --restart unless-stopped \
  --env-file .env.hermes-web \
  --add-host host.docker.internal:host-gateway \
  -p 4174:80 \
  -v "$HOME/.hermes:/data/hermes:ro" \
  ghcr.io/jtenniswood/athena:latest
```

On Linux, `--add-host` lets the container reach services on the Docker host. The
volume gives Athena read-only access to installed `plugins/` and
`desktop-plugins/` assets in `$HOME/.hermes`; remove the `-v` line if you do not
use filesystem plugins.

Open <http://localhost:4174/>. For browser features such as microphone access
from another device, use an HTTPS address; see [Remote access](Remote-Access).

## Stop Athena

```sh
docker stop athena
```

To use Docker Compose instead, follow [Run with Docker Compose](Run-with-Docker-Compose).
