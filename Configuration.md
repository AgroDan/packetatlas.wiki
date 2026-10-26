All top-level keys, with their defaults. Everything is optional except that you need at least one target, an enabled discovery source, or an `agents:` list. [`examples/demo.yaml`](https://github.com/AgroDan/packetatlas/blob/main/examples/demo.yaml) shows every option in context.

```yaml
server:
  listen: ":8080"
  push_interval: 2s         # how often browsers receive fresh state

map:
  environment: suburban     # suburban, mountains, islands, desert or winter; see Environments

defaults:                   # per-target values when a target doesn't set them
  interval: 15s
  timeout: 3s
  history_size: 120         # samples kept per target for the sparklines
  traffic_max: 50000000     # bytes/s that renders as gridlock (log scale)

docker:
  host: ""                  # unix://, tcp:// or http(s)://; empty = $DOCKER_HOST, then /var/run/docker.sock

kubernetes:
  kubeconfig: ""            # empty = in-cluster, then $KUBECONFIG / ~/.kube/config
  context: ""

prometheus:
  url: ""                   # needed only for `traffic:` queries

discovery: { ... }          # see Discovery
agents: [ ... ]             # hub side, see Multiple clusters
agent: { ... }              # agent side, see Multiple clusters
neighborhoods: [ ... ]      # see Put it in a neighborhood
targets: [ ... ]            # see Add a check
important: [ ... ]          # discovered services to show as landmarks; see Landmarks
```

## Split the config across files

`-config` also accepts a directory. Every `*.yaml` / `*.yml` file in it is loaded in name order:

- Later files override settings.
- Neighborhoods with the same name are merged.
- Targets are combined.

That makes it easy to keep one file per team or neighborhood:

```
conf.d/
  00-base.yaml          # server, defaults, discovery
  10-external.yaml      # the "External services" neighborhood
  20-home-lab.yaml
```

In Docker Compose, mount the directory (`./conf.d:/etc/packetatlas:ro`) and pass `-config /etc/packetatlas`.
