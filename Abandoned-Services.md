Sometimes a service is down because you switched it off: a retired server you haven't removed from the config yet, a workload scaled to zero for the season, a box that's off until a part arrives. Normally a down service catches fire, with a fire engine on the way. Mark it **abandoned** and, while it's down, it's boarded up and left to rot instead, so the fires on the map are only the outages you need to look at.

## Mark a service abandoned

**A configured check:** set `abandoned: true`.

```yaml
targets:
  - name: Old file server
    abandoned: true                 # off on purpose
    tcp: { address: 192.168.1.21:445 }
```

**A discovered service:** put `packetatlas.io/abandoned: "true"` on it, as a Docker label on the compose service or a Kubernetes annotation on the workload (see [Tune discovered buildings](Discovery#tune-discovered-buildings)).

```bash
kubectl -n legacy annotate deploy/reports packetatlas.io/abandoned=true
kubectl -n legacy scale deploy/reports --replicas=0
```

Discovery normally skips workloads scaled to zero and compose services whose containers all exited cleanly. It keeps abandoned ones, so switching an abandoned service off boards it up instead of taking it off the map.

## How it behaves

- **Only while it's down.** An abandoned service is still checked. While the check fails, its state is `abandoned` instead of `down`. If it comes back up it's shown as it is, lit and busy, and a degraded one still becomes a construction site. A check that can't run at all is still `unknown`.
- **On the map:** the pin turns brown and the summary bar gets an *abandoned* chip that jumps between them. The streets around it are empty, with no fire, smoke, fire engine or beacon lights. The side panel shows the state and an "abandoned" tag whenever the flag is set, even while the service is up.
- **Uptime and history:** abandoned checks are recorded in the status history in brown, and they count as not up in the uptime figure.
- **Agents and a hub:** agents report the state as it is, so an abandoned service in another cluster looks the same on the hub.
- **Demo mode:** with `-demo`, an abandoned service is always switched off. [`examples/demo.yaml`](https://github.com/AgroDan/packetatlas/blob/main/examples/demo.yaml) has one, the *Old file server*.

## What it looks like

Every abandoned building is faded and filthy, with grime streaks, cracks, and ivy climbing the walls from the ground. Windows within reach are boarded over or smashed, higher ones are only smashed, and the doors are boarded over with an X of battens. A sagging chain-link fence, torn down in places, runs along the front of the lot, with a keep-out sign inside it.

On top of that, each building falls apart in its own way:

| Building | Abandoned |
|---|---|
| `office` | one rusted roof unit left, the other stripped down to its pad |
| `apartment` | rusted fire escape with landings missing; the water tower's legs gave way and its barrel lies on the roof |
| `house` | X-boarded windows, shutters missing or hanging crooked, holes through the roof, a short chimney |
| `deco` | the crown crumbling, the spire snapped |
| `modern` | the roof overgrown with weeds, dead grass and scrub |
| `tower` | glass gone in whole patches, plywood over the lobby, the antenna snapped |
| `datacenter` | rack lights dark instead of red, rust-stained panels, a cooling unit gone |
| `factory` | smashed skylights, a rusted roller door, the chimney crumbled to a stump |
| `shop` | the awning torn to ribbons, plywood over the shopfront, the roof sign hanging by one end with letters missing |
| `radio` | the mast buckled, its rusted top folded over |
| `skyscraper` | the crown gone dark, the mast snapped |
| `twins` | the sky bridge collapsed to a stub on each tower |
| `capitol` | the dome caved in down to its ribs, the flag gone |
| `pylon` | neon dead, the halos broken into rusted pieces, cladding fallen away, the orb cracked on the plinth |
| `fortress` | battlements crumbled, tower roofs fallen in, the banner gone |
| `arcology` | the gardens dead, bare trees, the dome shattered |
