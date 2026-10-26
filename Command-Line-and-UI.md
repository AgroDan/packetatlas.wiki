```
packetatlas [-config FILE|DIR] [-listen ADDR] [-demo] [-web DIR]
packetatlas agent -config FILE
```

| Flag | Default | Meaning |
|---|---|---|
| `-config` | `packetatlas.yaml` | config file, or a directory of `*.yaml` files |
| `-listen` | `server.listen` | listen address |
| `-demo` | off | simulate every check with fake data |
| `-web` | embedded | serve the UI from this directory (UI development) |

**In the browser:**

- Drag to pan, scroll to zoom, and click a building for details: its pods or containers, latency, a traffic sparkline, its status history and the last error.
- Press `/` to search.
- The URL hash deep-links to the selected building.

**HTTP endpoints:** `/api/state` returns the current state as JSON, and `/api/stream` streams it as server-sent events, if you want to script against it.
