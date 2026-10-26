| Symptom | Cause and fix |
|---|---|
| `config defines no targets` at startup | Add a target, enable a discovery source, or list `agents:`. |
| A building stays grey | Its first check hasn't finished, or the check couldn't run. Click it: the side panel shows the error. |
| Docker buildings grey, with a `403 Forbidden` error | socket-proxy refused the request. The PacketAtlas service must be named as in `-allowfrom`, and both must be on the `docker-api` network. `docker compose logs socket-proxy` shows the refusals. |
| socket-proxy logs `permission denied` on `docker.sock` | `DOCKER_GID` doesn't match the socket's group. Re-run `stat -c %g /var/run/docker.sock`. |
| No compose services appear | Discovery isn't enabled, `projects:` filters them out, or they carry `packetatlas.io/ignore`. Only containers with compose labels are discovered. Declare others as `docker: { container: name }`. |
| Ping is always down | ICMP is blocked on the path, or the process can't open an ICMP socket. Set the `ping_group_range` sysctl as in the examples, or give it `CAP_NET_RAW`. |
| A Docker or Kubernetes building has no cars | It uses host networking, which has no per-container counters. In Kubernetes, check the `nodes/proxy` RBAC rule. Or take traffic from [Prometheus](Traffic). |
| HTTP check to a compose service fails to resolve | PacketAtlas isn't on that service's network. Add the network to the `packetatlas` service. |
| Agent pushes rejected | `401`: wrong token. `403`: token belongs to another cluster. `400`: version mismatch, so upgrade the older side. |
