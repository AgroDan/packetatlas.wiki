PacketAtlas uses two Engine API calls, both read-only:

- `GET /containers/json`: lists containers, for discovery and status.
- `GET /containers/{id}/stats?stream=false&one-shot=true`: reads network counters, for traffic.

There are three ways to give it that access, from most to least locked down:

1. **Through socket-proxy (recommended).** This is the [compose quickstart](Installation#docker-compose). The proxy's allowlist permits exactly those two paths, and only from the `packetatlas` host on an internal network.
   - Everything else is refused: inspect, logs, export, exec, images and `/info` get `403`, and any write such as start or stop gets `405`.
   - The `:ro` on the socket mount does not provide any of that protection, because a read-only socket can still be written to. The allowlist does.
   - If you rename the `packetatlas` service, change `-allowfrom` to match.
2. **Rootless Podman.** Set `docker.host: unix:///run/user/<uid>/podman/podman.sock` after `systemctl --user enable --now podman.socket`. Podman serves the same API with no root involved. This option is untested.
3. **The socket directly.** Mount `/var/run/docker.sock` into the container and add `group_add: ["${DOCKER_GID}"]`, or run the binary as a user in the `docker` group. This works, but it gives PacketAtlas full control of Docker.
