# Run Athena with Docker Compose

Docker Compose is optional. For a direct `docker run` setup, see [Quick start](Quick-Start).

Athena serves the web app and proxies requests to a Hermes Gateway that you run
separately. The Compose service does not start a gateway or model runtime.

For identity-provider sign-in, follow [Set up OIDC](Set-up-OIDC) after configuring
the backend connection and HTTPS access.

## 1. Create the environment file

Create `.env.hermes-web` in the directory where you will keep `compose.yml`.
For a gateway running on the same Docker host, use:

```dotenv
HERMES_GATEWAY_URL=http://host.docker.internal:9119
HERMES_GATEWAY_NAME=Local Hermes
HERMES_HOME=/data/hermes
```

If the gateway runs elsewhere, set `HERMES_GATEWAY_URL` to an address
reachable from Docker. Use the HTTP(S) origin only; do not add a path such as
`/api`. See [Gateway configuration](Gateway-Configuration).

## 2. Create `compose.yml`

Save this file beside `.env.hermes-web`:

```yaml
services:
  athena:
    image: ghcr.io/jtenniswood/athena:latest
    container_name: athena
    restart: unless-stopped
    env_file:
      - .env.hermes-web
    extra_hosts:
      - host.docker.internal:host-gateway
    ports:
      - "4174:80"
    volumes:
      - "${HOME}/.hermes:/data/hermes:ro"
```

The volume lets Athena read installed `plugins/` and `desktop-plugins/` assets
from your Hermes home directory. Remove the `volumes` section if you do not use
filesystem plugins.

## 3. Start Athena

Run from the directory containing `compose.yml`:

```sh
docker compose up -d
```

Open <http://localhost:4174/>. To view logs, run `docker compose logs -f athena`.
To stop and remove the container, run `docker compose down`.

## Update Athena

Pull the latest image and recreate the service:

```sh
docker compose pull
docker compose up -d
```

For microphone access from another device, expose Athena over HTTPS, for
example with Tailscale Serve. See [Remote access](Remote-Access).
