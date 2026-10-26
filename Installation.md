Pick the one that matches where PacketAtlas will run. All three end with the map at http://localhost:8080. The config is read at startup only, so restart PacketAtlas after editing it.

## Standalone: a binary or a Docker container

**See it with fake data.** No setup needed: `-demo` invents statuses and traffic so you can look around.

```bash
git clone https://github.com/AgroDan/packetatlas && cd packetatlas
go build -o packetatlas ./cmd/packetatlas
./packetatlas -config examples/demo.yaml -demo
```

Or, without Go:

```bash
docker run --rm -p 8080:8080 -v "$PWD/examples/demo.yaml:/etc/packetatlas.yaml:ro" \
  ghcr.io/agrodan/packetatlas:latest -config /etc/packetatlas.yaml -demo
```

**Point it at something real.** Create `packetatlas.yaml` with one target per thing to watch. Each target needs a `name` and one check block:

```yaml
targets:
  - name: Company website
    http: { url: https://example.com }
  - name: Office router
    ping: { host: 192.168.1.1 }
```

```bash
./packetatlas -config packetatlas.yaml
# or
docker run --rm -p 8080:8080 -v "$PWD/packetatlas.yaml:/etc/packetatlas.yaml:ro" \
  ghcr.io/agrodan/packetatlas:latest -config /etc/packetatlas.yaml
```

Buildings are grey until their first check finishes (within 15s by default), then turn green, amber or red. Next: [add more checks](Checks) and [group them into neighborhoods](Neighborhoods).

## Docker Compose

This adds PacketAtlas to an existing `docker-compose.yml`. Each compose project on the host becomes a neighborhood, with a building for each service showing its containers, their health and their network traffic.

PacketAtlas doesn't get the Docker socket. Access to the socket is root-equivalent. It only needs two read-only API calls, so a [socket-proxy](https://github.com/wollomatic/socket-proxy) holds the socket and allows exactly those calls, and only from the PacketAtlas container. [Docker access](Docker-Access) has the details.

**1. Add these stanzas** to your `docker-compose.yml`. Merge the `networks:` entry into yours if you already have one. A complete standalone file is in [`examples/docker-compose.yaml`](https://github.com/AgroDan/packetatlas/blob/main/examples/docker-compose.yaml).

```yaml
services:
  # ... your existing services ...

  socket-proxy:
    image: wollomatic/socket-proxy:1.13.2
    restart: unless-stopped
    user: "65534:${DOCKER_GID:?set DOCKER_GID in .env}"   # group that owns docker.sock
    mem_limit: 64M
    read_only: true
    cap_drop: [ALL]
    security_opt: [no-new-privileges]
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock:ro
    command:
      - -listenip=0.0.0.0
      - -allowfrom=packetatlas            # the service name below; change both together
      - -allowGET=(/v1\.[0-9]+)?/containers/(json|[0-9a-f]+/stats)
      - -watchdoginterval=3600
      - -stoponwatchdog
    networks: [docker-api]

  packetatlas:
    image: ghcr.io/agrodan/packetatlas:latest
    restart: unless-stopped
    depends_on: [socket-proxy]
    command: ["-config", "/etc/packetatlas.yaml"]
    volumes:
      - ./packetatlas.yaml:/etc/packetatlas.yaml:ro
    ports:
      - "8080:8080"
    read_only: true
    cap_drop: [ALL]
    security_opt: [no-new-privileges]
    sysctls:
      net.ipv4.ping_group_range: "0 2147483647"   # ping targets without root
    networks: [docker-api, default]

networks:
  docker-api:
    internal: true    # only the proxy and PacketAtlas; no route out
```

**2. Tell compose which group owns the Docker socket**, in the `.env` file next to `docker-compose.yml`:

```bash
echo "DOCKER_GID=$(stat -c %g /var/run/docker.sock)" >> .env
```

**3. Create `packetatlas.yaml`** next to `docker-compose.yml`:

```yaml
docker:
  host: tcp://socket-proxy:2375     # through the proxy, not the socket

discovery:
  docker: { enabled: true }         # every compose project on this host

# Optional: things Docker doesn't run, or deeper checks of things it does.
targets:
  - name: Web health endpoint
    http: { url: http://web:8080/healthz }   # compose service names resolve here
  - name: Router
    ping: { host: 192.168.1.1 }
```

**4. Start it** with `docker compose up -d`, and open http://localhost:8080.

Notes:

- **Reaching your services:** PacketAtlas is on the project's `default` network, so HTTP and TCP checks can use compose service names (`http://web:8080`). If a service is only on a custom network, add that network to `packetatlas` too.
- **Simple ways to place services:** add [labels](Discovery#tune-discovered-buildings) to your services to rename them, pick their building, or move them into another neighborhood. For example, `packetatlas.io/neighborhood: "Storefront"`.
- **Turning off discovery:** to watch only some projects, set `discovery.docker.projects: [myapp]`. To use no discovery at all, list services as [`docker` targets](Checks#docker) instead. They still go through the proxy.
- **Checking the proxy:** `docker compose logs socket-proxy` shows the active allowlist and any blocked requests.

## Kubernetes

The Helm chart runs the map inside the cluster (`mode: server`). It is published to GHCR as an OCI chart, so Helm can install it straight from `oci://ghcr.io/agrodan/charts/packetatlas` without a clone. This example installs it into the namespace it watches. Install it into its own namespace instead if you'd rather keep it separate.

**1. Write a values file** (`packetatlas-values.yaml`). It only needs the settings that differ from the chart's defaults in [`values.yaml`](https://github.com/AgroDan/packetatlas/blob/main/chart/packetatlas/values.yaml). The [Helm chart](Helm-Chart) page documents every value, with more examples:

```yaml
mode: server

discovery:
  namespaces: [shop]                # watch only this namespace; [] = all

config:                             # any PacketAtlas config, merged over the chart's
  neighborhoods:
    - name: shop                    # no targets: just colours the "shop" namespace
      color: "#4f7cc4"
    - name: External services
      targets:
        - name: Payment provider
          http: { url: https://api.payments.example/health }
  targets:
    - name: Orders API health
      neighborhood: shop
      http: { url: http://orders.shop.svc.cluster.local/healthz, expect_status: [200] }
```

**2. Install it:**

```bash
helm upgrade --install packetatlas oci://ghcr.io/agrodan/charts/packetatlas --version 0.4.0 \
  -n shop -f packetatlas-values.yaml
kubectl -n shop port-forward svc/packetatlas 8080:80
```

The chart version is the PacketAtlas version, and the chart runs the image of that same version. To upgrade later, change `--version`. To use a clone of this repo instead, replace the chart reference with `./chart/packetatlas` and drop `--version`.

Open http://localhost:8080. Every deployment, statefulset and daemonset in `shop` becomes a building, with a floor per pod and traffic per pod. To expose the map without port-forwarding, set `server.ingress.enabled: true` and `server.ingress.host` (see [Helm chart](Helm-Chart)).

Notes:

- **RBAC:** the chart creates a read-only **ClusterRole**, so installing it needs permission to create cluster-scoped RBAC. Per-pod traffic comes from the kubelet through `nodes/proxy`, which is cluster-scoped. [Kubernetes access](Kubernetes-Access) lists the rules.
- **Changing the map:** edit the values file and run the same `helm upgrade` command. The pod restarts with the new config.
- **Tuning workloads:** annotate a workload to rename it, pick its building or move it to another neighborhood. For example, `kubectl -n shop annotate deploy/orders packetatlas.io/building=factory` (see [Tune discovered buildings](Discovery#tune-discovered-buildings)).
- **Several clusters on one map:** run a hub and install the chart in agent mode in each cluster (see [Multiple clusters](Agents-and-Hub)).
