When the map holds both inside and outside services, a border runs between them. What the border is depends on the [environment](Environments):

- **Inside:** services that are part of your Docker host or cluster form the city on one side.
- **Outside:** services outside it sit on the far side. Examples are SaaS APIs, a VM, your router or a managed database.
- **Crossing:** the two sides are joined by a bridge, or by a road over a mountain pass.
- **Marking:** the land on the far side is a little different (drier, wilder, or a separate island). Outside neighborhoods are labelled "outside", and so is each outside building's side panel.

If everything is inside, or everything is outside (for example, a standalone PacketAtlas that only runs HTTP checks), the map is one city as usual.

**Which targets count as outside:**

- **Inside:** `docker` and `kubernetes` targets, and discovered workloads (including those an agent discovers in its cluster).
- **`http`, `tcp` and `ping` targets** go by their host:
  - **Inside:** cluster DNS names (`*.svc`, `*.svc.cluster.local`).
  - **Inside:** bare names like `web` or `orders`, but only when the config uses Docker or Kubernetes. These are usually compose service names or same-namespace services.
  - **Outside:** everything else, including IP addresses, `localhost` and public or LAN hostnames.

**Which neighborhoods count as outside:** a neighborhood goes across the border when every building in it is outside. A neighborhood that mixes the two stays in the city.

To override the guess, set `outside` on a target or on a neighborhood. The neighborhood setting wins.

```yaml
neighborhoods:
  - name: Home Lab
    outside: true          # the whole neighborhood across the border
    targets:
      - name: NAS
        tcp: { address: nas:445 }

targets:
  - name: Legacy box
    outside: false         # treat as inside, even though it has a LAN address
    tcp: { address: 10.0.0.5:22 }
```

For an agent's cluster on a hub, the agent decides what's outside. Its outside neighborhoods (e.g. `prod/External services`) go across the border on the hub's map, alongside the hub's own outside checks.
