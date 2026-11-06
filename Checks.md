Each target is one building with a `name` and exactly one check block. These are the common ones:

```yaml
targets:
  # A website or API: up on 2xx/3xx.
  - name: Billing API
    http:
      url: https://billing.example.com/healthz
      expect_status: [200]          # optional: only these codes count as up
      contains: '"status":"ok"'     # optional: body must contain this, else amber
    degraded_latency: 800ms         # optional: slower than this → amber

  # Anything listening on a port: databases, SSH, SMTP, …
  - name: Postgres
    tcp: { address: db.internal:5432 }

  # A host that should answer ping.
  - name: Office router
    ping: { host: 192.168.1.1 }

  # A compose service, or a single container by name.
  - name: Blog
    docker: { project: blog, service: web }

  # A Kubernetes workload.
  - name: Orders
    kubernetes: { namespace: shop, deployment: orders }
```

Every target can also take these options:

| Option | Default | Meaning |
|---|---|---|
| `neighborhood` | automatic | which neighborhood it goes in (see below) |
| `outside` | guessed from the host | `true` / `false`: whether it's outside the Docker host or cluster (see [Inside and outside](Inside-and-Outside)) |
| `building` | per check type | `auto`, `office`, `apartment`, `house`, `deco`, `modern`, `tower`, `datacenter`, `factory`, `shop`, `radio`, or a [landmark](Landmarks) |
| `important` | `false` | `true` shows it as a [landmark](Landmarks) |
| `abandoned` | `false` | `true`: it's off on purpose, so while it's down it's boarded up instead of on fire (see [Abandoned services](Abandoned-Services)) |
| `color` | | building colour: a name such as `pink`, `darkblue` or `lightpurple`, or hex such as `"#c44f4f"` (see [Colours](Neighborhoods#colours)) |
| `interval` | `defaults.interval` (15s) | how often to check |
| `timeout` | `defaults.timeout` (3s) | how long a check may take |
| `degraded_latency` | off | turn an up check amber when it is slower than this |
| `traffic` | | take rx/tx from Prometheus instead (see [Traffic](Traffic)) |

[Check types](#check-types) lists every option of every check type.

## Check types

| Block | Measures | Default building |
|---|---|---|
| `http` | status code, optional body match, latency | `shop` |
| `tcp` | connect time | `datacenter` |
| `ping` | ICMP echo, loss and RTT | `radio` |
| `docker` | containers running/healthy; per-container rx/tx bytes/s | `auto` |
| `kubernetes` | pod readiness vs desired replicas; per-pod rx/tx bytes/s | `auto` |

A target's `type` is inferred from its block. Every check also turns amber if it's up but slower than the target's `degraded_latency`. A check that can't run at all, such as when the Docker API is unreachable, shows grey (unknown) with the error in the side panel. A down check on an `abandoned` target shows brown (abandoned) instead of red.

### `http`

```yaml
http:
  url: https://example.com/healthz   # required
  method: GET                        # default GET
  expect_status: [200, 204]          # default: any 2xx or 3xx
  contains: ok                       # optional
  insecure_skip_verify: false        # true: accept any TLS certificate
```

- **Down:** no response, or a status code outside `expect_status`.
- **Degraded:** the body (first 1 MiB) doesn't contain `contains`.
- **Redirects:** followed.

### `tcp`

```yaml
tcp:
  address: db.internal:5432          # required, host:port
```

Up if the connection opens within `timeout`. Down otherwise.

### `ping`

```yaml
ping:
  host: 192.168.1.1                  # required, name or IP
  count: 3                           # echoes per check, default 3
```

Up if all replies arrive, degraded if some are lost, down if none arrive.

PacketAtlas first tries an unprivileged ICMP socket, which needs Linux `net.ipv4.ping_group_range` to include its group. The compose example and the Helm chart both set this. If that fails, it falls back to a raw socket, which needs root or `CAP_NET_RAW`.

### `docker`

```yaml
docker:
  project: blog                      # a whole compose project…
  service: web                       # …optionally narrowed to one service
  # container: my-container          # …or one container by exact name instead
```

The building gets one floor per container:

- **Ready:** a container that is running and not `unhealthy` or `health: starting`.
- **Up / degraded / down:** up when every container is ready, degraded when only some are (for example while one restarts or is rebuilt), down when none are or no containers exist.
- **One-shot jobs:** containers that exited with code 0, such as migrations, are ignored.
- **Traffic:** comes from the Engine stats API. Containers with `network_mode: host` report none.

### `kubernetes`

```yaml
kubernetes:
  namespace: shop                    # default "default"
  deployment: orders                 # exactly one of: deployment, statefulset,
  # statefulset / daemonset / service / selector: "app=orders,tier=api"
```

The building gets one floor per pod:

- **Up / degraded / down:** up when ready pods match the desired replicas, degraded when some are ready, down when none are.
- **Traffic:** per pod, from the kubelet Summary API. Pods with `hostNetwork: true` report none.

## Where checks run

A check always runs from wherever PacketAtlas (or its agent) is running, so declare it in a place that can reach the service.

| Your setup | Where to declare an outside service |
|---|---|
| A single binary or container, or Docker Compose | its config file, under `targets:` |
| The Helm chart in `mode: server` | the chart's `config:` value |
| A hub plus cluster agents | the **hub's** config, so it shows as its own neighborhood. If you declare it in an agent's config, the check runs inside that cluster and shows under that cluster's prefix (e.g. `prod/External services`). Do that only for services that only the cluster can reach. |
