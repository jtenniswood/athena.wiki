# Update Athena

Athena's container is the web interface. Updating it does not update or restart
your separate Hermes Gateway.

## Docker Compose

From the directory containing `compose.yml`, pull the latest published image
and recreate the container:

```sh
docker compose pull
docker compose up -d
```

## Docker run

Pull the current image:

```sh
docker pull ghcr.io/jtenniswood/athena:latest
docker rm -f athena
```

Then run the same `docker run` command you used for installation. Keep the
same `.env.hermes-web` file, port mapping, and volume mount so Athena retains
its runtime settings and access to plugin files.

If a newly loaded page still shows the old app, close and reopen its tabs or
installed app window, then allow the app to update. The browser stores app data
separately from the Docker container.
