# Troubleshooting

## Athena does not open

Check that the container is running and review its logs:

```sh
docker ps --filter name=athena
docker logs --tail 100 athena
```

Confirm the host port in the run command or Compose file. The examples use
`4174`, so open <http://localhost:4174/> on the Docker host.

## Gateway is unavailable

- Check that the Hermes Gateway is running and listening on the configured
  address and port.
- Make sure `HERMES_GATEWAY_URL` is reachable from the Docker host. A gateway
  running on the Docker host can use `http://host.docker.internal:9119`.
- On Linux, include `--add-host host.docker.internal:host-gateway` in `docker run`
  or the matching `extra_hosts` entry in Compose.
- Use the gateway origin only; remove paths such as `/api`.
- After editing `.env.hermes-web`, recreate the Athena container to apply the
  change.

For more details, see [Gateway configuration](Gateway-Configuration).

## Microphone access is blocked

Browsers generally require HTTPS for microphone access from another device.
Use Tailscale Serve or an HTTPS reverse proxy, then allow microphone access in
the browser's site permissions. Localhost is treated as a secure context by
most browsers.

## Plugin assets are missing

The Docker examples mount `$HOME/.hermes` at `/data/hermes`. Check that the
mount points to the Hermes home directory that contains `plugins/` or
`desktop-plugins/`. Remove `:ro` only if your setup specifically requires the
container to write to that directory; Athena normally needs read access to
serve plugin assets.
