A neighborhood is a part of the city. Each target lands in exactly one, chosen by the first rule that matches:

1. **You named one.** The target is nested in a `neighborhoods:` entry, has a `neighborhood:` field, or a discovered service carries a `packetatlas.io/neighborhood` label or annotation.
2. **Its Kubernetes namespace**, for `kubernetes` targets.
3. **Its compose project**, for `docker` targets with a `project`.
4. **Outskirts**, the catch-all.

There are three simple ways to put things together. They all give the same result, and you can mix them:

```yaml
# a) Nest targets under the neighborhood.
neighborhoods:
  - name: Home Lab
    color: green                      # optional: a name or "#6aa84f"
    targets:
      - name: NAS
        tcp: { address: 192.168.1.10:445 }
      - name: Router
        ping: { host: 192.168.1.1 }

# b) Point a top-level target at it.
targets:
  - name: Printer
    neighborhood: Home Lab
    ping: { host: 192.168.1.30 }
```

```yaml
# c) Label a compose service (or annotate a Kubernetes workload) that discovery finds.
services:
  pihole:
    image: pihole/pihole
    labels:
      packetatlas.io/neighborhood: "Home Lab"
```

An entry under `neighborhoods:` with no targets only styles an automatic neighborhood of the same name, such as a namespace or compose project. It can set the colour, or `outside` (see [Inside and outside](Inside-and-Outside)):

```yaml
neighborhoods:
  - name: shop          # the "shop" namespace or compose project
    color: steelblue
```

How the city is laid out:

- **Blocks:** neighborhoods with four or more buildings get whole blocks. Smaller ones share blocks, one lot per building, with plain paving marking the boundary between them.
- **Growth:** neighborhoods grow outward from the middle as organic clusters of blocks.
- **Scenery:** set by the [environment](Environments). Rivers, lakes, peaks or mesas appear once the city is big enough, and on islands the sea surrounds the city. Highways lead to each edge of the map, where through-traffic enters.
- **Stability:** the layout is seeded from neighborhood names, so it stays the same between reloads.
- **Labels:** when zoomed out, neighborhood labels say where each one came from ("k8s namespace" or "compose app").
- **Shared names:** a namespace and a compose project with the same name become one neighborhood.
- **Across the border:** neighborhoods outside the Docker host or cluster sit on the far side of a river, mountain range, sea or canyon (see [Inside and outside](Inside-and-Outside)).
- **Unique names:** target names must be unique within a neighborhood.

## Colours

Neighborhoods and buildings take a `color` in any of these forms:

- **A colour name:** any of the [CSS colour names](https://developer.mozilla.org/en-US/docs/Web/CSS/named-color), such as `pink`, `darkblue`, `gray`, `teal`, `orange`, `slategray` or `rebeccapurple`.
- **`light` or `dark` plus a name**, for shades CSS doesn't name, such as `lightpurple`, `darkpink` or `lightorange`. CSS's own names win where they exist: `lightblue` is CSS's light blue.
- **Hex:** `"#4f7cc4"` or the short `"#47c"`. Quote it, because an unquoted `#` starts a YAML comment. Hex also works without the `#`.

Names ignore case, spaces, dashes and underscores, so `Light Purple`, `light-purple` and `lightpurple` are the same colour. An unknown colour never hides anything. The neighborhood or building is drawn in its default colour instead: the next colour in the map's palette for a neighborhood, or its neighborhood's colour for a building. A warning naming the item and the colour is logged, once per bad value:

```
neighborhood "Media": unknown colour "blurple": use a name such as "pink", "darkblue" or "lightpurple", or hex such as "#4f7cc4"; using the default colour
```

In Kubernetes, see it with `kubectl -n packetatlas logs deploy/packetatlas`; in Docker Compose, with `docker compose logs packetatlas`.
