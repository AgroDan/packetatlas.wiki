```bash
go build -o packetatlas ./cmd/packetatlas
go test ./...
./packetatlas -config examples/demo.yaml -demo -web web/static   # UI edits need only a browser refresh
docker build -t ghcr.io/agrodan/packetatlas:dev .
```

```
cmd/packetatlas/      entry point, flags, `agent` subcommand
internal/config/      YAML loading, merging, neighborhood grouping, validation
internal/monitor/     scheduler + history, discovery, checkers (kube, docker, ping, http, tcp, prometheus, demo)
internal/agent/       agent → hub push loop, report format, health endpoints
internal/server/      /api/state (JSON), /api/stream (SSE), /api/ingest (agent pushes), static UI
chart/packetatlas/    Helm chart (agent or server mode)
examples/             demo, discovery, docker-compose + docker, hub and agent configs
web/static/           embedded UI (plain ES modules, no build step)
  js/pixel.js         pixel buffer + isometric box rasteriser
  js/city.js          organic block layout, borders, roads, water, BFS paths, ground rendering
  js/environments.js  the map environments: borders, scenery, trees, palettes
  js/sprites.js       procedural buildings and landmarks, cars, trees, mountains and mesas, pins
  js/traffic.js       car spawning, lane following, queueing
  js/renderer.js      camera, depth-sorted drawing, pins/labels, effects, minimap
  js/ui.js            search, info panel, summary chips, tooltip
```
