The environment sets the land around the city, and the border between inside and outside services:

| `environment` | Land | Border between inside and outside |
|---|---|---|
| `suburban` (default) | green lawns, parks, a river and lakes, leafy trees | a river, crossed by a bridge |
| `mountains` | alpine meadows, pines and scattered peaks | a mountain range of tall, snow-capped peaks, crossed by a road over a pass |
| `islands` | a tropical island with beaches and palms, in open sea | the sea: outside services are on an island of their own, reached by a long bridge |
| `desert` | sand, cacti, mesas and oases | a canyon, crossed by a bridge |
| `winter` | snow, snowy pines and peaks, frozen lakes | a frozen river, crossed by a bridge |

Set it in the config:

```yaml
map:
  environment: islands
```

- **Helm chart:** put it under `config:` (`config: { map: { environment: islands } }`).
- **Preview:** to try one without changing the config, add `?environment=<name>` to the map's URL, for example `http://localhost:8080/?environment=desert`. Only your browser changes.
- **Effect on the layout:** the city's blocks don't depend on the environment, except in `islands`, which has no river or lakes. Switching between the other environments keeps every building where it was.
- **Side panel:** a building's preview uses the environment's sky and the ground the building stands on, so outside buildings show the far side's ground.
- **Adding an environment:** each one is an entry in [`web/static/js/environments.js`](https://github.com/AgroDan/packetatlas/blob/main/web/static/js/environments.js): its border (`river`, `canyon`, `ridge` or `sea`), whether the city gets a river and lakes, the scenery on open land, tree types, sky and ground colours. Add its name to `Environments` in `internal/config/config.go` too, so the config accepts it.
