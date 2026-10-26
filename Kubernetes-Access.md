The client uses in-cluster config. Otherwise it uses `kubernetes.kubeconfig` / `context`, or `$KUBECONFIG` / `~/.kube/config`, so you can also run the binary on a workstation against a cluster. The chart creates these read-only rules as a ClusterRole:

```yaml
rules:
  - apiGroups: [""]
    resources: [pods, services, nodes]
    verbs: [get, list]
  - apiGroups: [""]
    resources: [nodes/proxy]          # per-pod traffic from the kubelet
    verbs: [get]
  - apiGroups: [apps]
    resources: [deployments, statefulsets, daemonsets]
    verbs: [get, list]                # list: only for discovery
```

If you manage RBAC yourself (`rbac.create: false`) and set `discovery.kubernetes.namespaces`, a Role in each namespace is enough for status. Traffic still needs `nodes/proxy`, which is cluster-scoped.
