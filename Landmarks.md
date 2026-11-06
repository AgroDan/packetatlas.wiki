Mark the services that matter most, such as the firewall, the NAS or the ingress, as important, and each becomes a landmark: a big, ornate building that takes a whole city block and towers over the rest. Landmarks still show status like any building: they light up when healthy, get scaffolding and a crane when degraded, catch fire when down, fall into ruin when [abandoned](Abandoned-Services), and grey out when unknown.

| Landmark | Looks like |
|---|---|
| `skyscraper` | a supertall glass tower in four setbacks, with a glowing crown and a spire |
| `twins` | two glass towers joined by a sky bridge |
| `capitol` | a colonnaded marble hall with a portico, a dome and a flag |
| `pylon` | a tapering neon-laced obelisk, ringed by halos, with an orb hovering over it |
| `fortress` | a castle: curtain walls and a gatehouse, corner towers, and a keep flying a banner |
| `arcology` | a stepped megastructure of glass terraces and roof gardens, with a greenhouse dome |

The landmark is picked at random from the service's id, so it stays the same between reloads, unless you name one. Its colours (the capitol's dome, the castle's roofs and banner, the pylon's stone) follow the building or neighborhood [colour](Neighborhoods#colours).

**A configured check:** set `important: true`, or choose a landmark as its `building`, which makes it important too:

```yaml
neighborhoods:
  - name: Infrastructure
    targets:
      - name: Firewall
        building: fortress          # a chosen landmark
        ping: { host: 10.10.90.1 }
      - name: Main NAS
        important: true             # a random landmark
        http: { url: https://nas.example.lan }
```

An important check with an ordinary building, such as `building: house`, gets a random landmark instead, and a warning is logged.

**A discovered service:** list it under a top-level `important:`, by name. Each entry is either just the name, or a mapping that also narrows it to one neighborhood or picks the landmark:

```yaml
important:
  - traefik                         # any discovered service named traefik
  - synology-csi/synology-csi-node  # "<neighborhood>/<name>"
  - name: jellyfin
    neighborhood: media             # only the one in "media"
    building: capitol               # optional: which landmark
```

- **Matching:** names are matched against the building's name on the map, ignoring case: the workload or compose service name, or its `packetatlas.io/name`. Agent-reported services on a hub match too, by their prefixed neighborhood (`prod/traefik/traefik`).
- **Only discovered services:** an entry only applies to a service that discovery actually found. A name that matches nothing, including a service you declared as a check yourself, is ignored, and the log says so once every discovery source has finished its first scan:

  ```
  important "nothere": no discovered service has that name; ignoring it until one does
  ```

  If the service turns up later, it becomes a landmark and that's logged too. With discovery turned off (and no agents pushing to this hub), the whole list is ignored with one warning at startup.
- **Labels and annotations:** instead of listing it, you can also put `packetatlas.io/important: "true"`, or a landmark in `packetatlas.io/building`, on the service itself.

**On the map:** landmarks are placed first in their neighborhood, one per block, so a neighborhood with landmarks grows by a block for each. The side panel marks them with a "landmark" tag.
