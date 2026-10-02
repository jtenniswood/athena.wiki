# Configure the Hermes Gateway

Athena is a web interface for a Hermes Gateway that is already running. It
does not start the gateway or model runtime. The gateway URL is set when the
Athena container starts.

## Set the gateway URL

Set `HERMES_GATEWAY_URL` in `.env.hermes-web` to the gateway's HTTP(S) origin.
For example, when the gateway runs on the Docker host:

```dotenv
HERMES_GATEWAY_URL=http://host.docker.internal:9119
HERMES_GATEWAY_NAME=Local Hermes
HERMES_HOME=/data/hermes
```

If the gateway is on another machine, use an address reachable from the Docker
host, such as its private IP or Tailscale MagicDNS name:

```dotenv
HERMES_GATEWAY_URL=http://gateway.example:9119
```

Use an origin only. Do not include a path, query string, fragment, username,
or password. For example, `http://gateway.example:9119/api` is invalid; Athena
routes API and login requests through its own web origin.

## Docker host networking

Inside a container, `localhost` refers to the container itself. On Linux, add
this mapping when Athena needs to reach a service running on the Docker host:

```sh
--add-host host.docker.internal:host-gateway
```

The Quick Start and Compose examples include the mapping. For a gateway on a
different machine, make sure the Docker host can reach its address and port.

After changing `.env.hermes-web`, recreate the Athena container so it reads the
new values. Restarting an existing container does not replace its environment.
