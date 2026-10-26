Cars come from rx/tx bytes per second:

- **`docker` and `kubernetes` checks** measure traffic themselves.
- **Checks without traffic data** (`http`, `tcp`, `ping`) show a light trickle of cars while they're up.
- **`defaults.traffic_max`** sets the rate that renders as gridlock, on a log scale.

Any target can take its traffic from Prometheus instead, which replaces what the check measures:

```yaml
prometheus:
  url: http://prometheus:9090

targets:
  - name: Ingress
    http: { url: https://shop.example.com }
    traffic:
      rx: sum(rate(nginx_ingress_controller_request_size_sum[1m]))
      tx: sum(rate(nginx_ingress_controller_response_size_sum[1m]))
      unit: B/s        # label only; e.g. req/s for request rates
      max: 10000000    # gridlock value for this target; default defaults.traffic_max
```
