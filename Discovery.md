Discovery is off by default. Turn it on per source:

```yaml
discovery:
  interval: 30s                 # rescan period
  docker:
    enabled: true
    projects: []                # default: all compose projects
    exclude_projects: []
    require_label: false        # true: only containers labelled packetatlas.io/discover=true
  kubernetes:
    enabled: true
    namespaces: []              # default: all
    exclude_namespaces: [...]   # default: kube-system, kube-public, kube-node-lease; [] includes them
    kinds: [deployment, statefulset, daemonset]
    require_annotation: false   # true: only workloads annotated packetatlas.io/discover: "true"
```

- **Docker:** each compose service becomes a building in its project's neighborhood. Services whose containers all exited with code 0 are treated as finished jobs and skipped, unless they're marked [abandoned](Abandoned-Services). `docker compose down` removes the building, while a crashed or killed service stays and burns.
- **Kubernetes:** each deployment, statefulset and daemonset becomes a building in its namespace's neighborhood. Workloads scaled to zero are skipped, unless they're marked [abandoned](Abandoned-Services).
- **Changes:** new workloads appear and deleted ones disappear on the next scan. If the API can't be reached, the current buildings stay.
- **Badge:** discovered buildings carry a "discovered" badge in the side panel.
- **Demo mode:** discovery is off in `-demo` mode.

Discovery doesn't switch itself on: nothing is mapped unless you enable a source, so PacketAtlas never shows more than you asked for. Labels, annotations and overrides are covered in [Tune discovered buildings](#tune-discovered-buildings).

## Tune discovered buildings

Discovery guesses a building from the workload's name and images:

- Databases and caches (postgres, redis, mongo, …) and statefulsets are datacenters.
- Gateways and proxies (ingress, traefik, envoy, …) are towers.
- Workers and queues are factories.
- Daemonsets are shops.
- Everything else is `auto`, a mix of styles.

To change any of that, put these keys in Docker labels on a compose service, or in Kubernetes annotations on a workload:

| Label / annotation | Effect |
|---|---|
| `packetatlas.io/ignore: "true"` | never discover this one |
| `packetatlas.io/discover: "true"` | opt in, when `require_label` / `require_annotation` is set |
| `packetatlas.io/name` | building label |
| `packetatlas.io/building` | any [building](Checks) |
| `packetatlas.io/neighborhood` | place it in a named neighborhood instead |
| `packetatlas.io/color` | building colour: a [name or hex](Neighborhoods#colours) |
| `packetatlas.io/important: "true"` | show it as a [landmark](Landmarks) |
| `packetatlas.io/abandoned: "true"` | it's off on purpose: board it up instead of setting it on fire while it's down, and keep it on the map when it's stopped or scaled to zero (see [Abandoned services](Abandoned-Services)) |

```yaml
# docker-compose.yml
services:
  db:
    image: postgres:16
    labels:
      packetatlas.io/name: "Orders database"
      packetatlas.io/neighborhood: "Storefront"
  adminer:
    image: adminer
    labels:
      packetatlas.io/ignore: "true"
```

```bash
# Kubernetes
kubectl -n shop annotate deploy/orders packetatlas.io/name="Orders API" packetatlas.io/building=tower
```

Changes apply on the next discovery scan (30s by default). Compose labels apply when the container is recreated (`docker compose up -d`).

To tune a discovered building beyond what labels can do, declare a target for the same workload: the same compose project and service, or the same namespace and deployment/statefulset/daemonset. Your declaration replaces the discovered one.
