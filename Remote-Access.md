# Access Athena remotely

Keep Athena on a private network. The project is not hardened for public
internet exposure.

## Private network access

If Docker and your browser are on the same machine, open
<http://localhost:4174/>. From another device, use the Docker host's private
LAN or Tailscale address with port `4174`, and make sure the device can reach
that host.

For microphone access and other browser features that require a secure
context, use HTTPS. For private use, Tailscale Serve can provide HTTPS without
making Athena public. An existing HTTPS reverse proxy is another option; it
must support WebSocket connections.

## Change the published port

The Docker examples publish container port `80` as host port `4174`. To choose
another host port, change the left side of the mapping. For example,
`-p 8080:80` publishes Athena at `http://localhost:8080/`. In Compose, update
the left side of the `ports` entry in the same way.

For a reverse proxy, bind the published port to an interface or private
network appropriate for your setup rather than exposing it publicly.
