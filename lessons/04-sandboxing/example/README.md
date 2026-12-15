# Lab: read the sandbox you are already running

Requires lesson 3: `kubectl-ate` works, `my-first-agent` is Ready, and a Session id is exported. In a new shell:

```bash
export LAB_SESSION_ID="${BETA_SESSION_ID:-${NEW_SESSION_ID:-$SESSION_ID}}"
echo "$LAB_SESSION_ID"
```

The echoed id must be non-empty. This prefers the Session on the current revision.

You are not changing the pool.

## The class on the pool

```bash
kubectl get workerpool kagent-default -n kagent -o yaml
```

Under `spec.sandboxClasses`, expect one entry:

- `name: gvisor`
- `configRef.name: gvisor-default`

```bash
kubectl get sandboxconfigs
kubectl get sandboxconfig gvisor-default -o yaml
```

Confirm `spec.sandboxClass` is `gvisor`. Note `spec.defaultVersion` and that each asset has a URL and a sha256. You do not need to copy those hashes anywhere.

```bash
kubectl get workerpool kagent-default -n kagent -o jsonpath='{.status.sandboxClasses}' | jq
```

Resolved should be true for `gvisor`.

## An allowed call, then the gateway log

```bash
kagent agent invoke --session "$LAB_SESSION_ID" --task "What is the course token?"
kubectl logs -n ate-system deploy/atenet-egress -c agentgateway --tail=100
```

Find `http.host` for the model provider. A 403 in this log means a destination was denied. The lab agent should not produce one for that invoke. Denial signatures are in `../troubleshooting.md`.

## The admission condition

```bash
kubectl get agent my-first-agent -n kagent \
  -o jsonpath='{range .status.conditions[*]}{.type}{"="}{.status}{"  "}{.reason}{": "}{.message}{"\n"}{end}'
```

Look for `EgressPoliciesApplied`. This lab selects no extra EgressPolicy. Ready True does not, by itself, tell you that condition is True.

Leave the pool on gVisor for lesson 5.
