To show several clusters on one map, run one PacketAtlas as the hub and an agent in each cluster. Each agent runs discovery and checks locally and pushes the results to the hub (`POST /api/ingest`) every `push_interval`. Connections only go outbound, so no API server is exposed and no kubeconfig leaves its cluster.

On the hub, list each cluster with its own token ([`examples/hub.yaml`](https://github.com/AgroDan/packetatlas/blob/main/examples/hub.yaml)):

```yaml
agents:
  - cluster: prod
    token_env: PROD_AGENT_TOKEN   # or token_file / token, at least 16 characters
    stale_after: 1m               # default 1m
    neighborhood_prefix: "prod/"  # the default, "<cluster>/"; "" for none
```

Then install the agent in each cluster:

```bash
helm install packetatlas oci://ghcr.io/agrodan/charts/packetatlas --version 0.4.0 \
  -n packetatlas --create-namespace \
  --set agent.hub=https://atlas.example.com \
  --set agent.cluster=prod \
  --set agent.token="$PROD_AGENT_TOKEN"        # or agent.existingSecret
```

Outside Kubernetes, run `packetatlas agent -config agent.yaml` ([`examples/agent.yaml`](https://github.com/AgroDan/packetatlas/blob/main/examples/agent.yaml)).

- **On the map:** the agent's neighborhoods appear on the hub as `prod/<namespace>`, and their buildings carry a "cluster prod" badge. To colour one, declare `prod/<namespace>` under the hub's `neighborhoods:`.
- **Updates:** each push replaces the cluster's buildings, so deleted workloads disappear. The agent's first push waits for its first discovery scan.
- **Outages:** if an agent stops pushing for `stale_after`, its buildings go grey (unknown) and show how long it has been silent.
- **History:** the hub keeps its own history for agent buildings; agents don't send theirs.
- **Health:** the agent pod is Ready once the hub has accepted a push. `/healthz` and `/readyz` are on `agent.listen` (default `:8081`).
- **Rejected pushes:** a wrong token gets `401`. A token used with another cluster's name gets `403`. If the agent and hub are on different report versions, the push gets `400`; upgrade the older side.
- **Security:** use HTTPS for the hub, because the token goes with every push. The agent warns about plain `http://`. `agent.caBundle` (chart) or `agent.ca_file` trusts a private CA.
