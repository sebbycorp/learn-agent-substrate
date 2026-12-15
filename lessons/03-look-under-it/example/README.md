# Lab: point at the pool, the snapshot, and the Actor

Requires a Ready `my-first-agent` and a Session from lesson 1 or 2.

```bash
export LAB_SESSION_ID="${BETA_SESSION_ID:-${NEW_SESSION_ID:-$SESSION_ID}}"
echo "$LAB_SESSION_ID"
```

The echoed id must be non-empty. `BETA_SESSION_ID` is the Session on the current revision. If you stopped before the beta template, this uses the alpha Session, then the Session from lesson 1.

## Read the where off the Harness

```bash
kubectl get harness my-first-harness -n kagent -o yaml
```

Find these fields:

- `spec.substrate.workerPoolRef.name`
- `spec.substrate.snapshotPolicy.location`

## Read the pool

```bash
kubectl get workerpools -n kagent
kubectl get pods -n kagent
```

`kagent-default` should show READY equal to DESIRED, SANDBOXCONFIG `gvisor-default`, RESOLVED True.

One Worker Pod is enough. Its name starts with `kagent-default-`. It is running even when no invoke is in flight.

## Install kubectl-ate

This is the v1.0.0 release named in the kagent Agent Substrate example.

```bash
curl -fsSL -o kubectl-ate \
  "https://github.com/kagent-dev/substrate/releases/download/v1.0.0/kubectl-ate-$(uname -s | tr '[:upper:]' '[:lower:]')-$(uname -m | sed 's/x86_64/amd64/; s/aarch64/arm64/')"
chmod +x kubectl-ate
sudo mv kubectl-ate /usr/local/bin/
kubectl ate --help
```

If you cannot write to `/usr/local/bin`, leave the binary on your `PATH` another way. `sudo` is only there to match the upstream install.

## List the Actor for your Session

```bash
kubectl ate get actors --atespace kagent
```

Look for `session-$LAB_SESSION_ID`.

Between turns, STATE is `ACTOR_STATE_SUSPENDED` and ATEOM POD is `<none>`. TEMPLATE starts with `kagent/my-first-agent-`.

Do not edit the WorkerPool in this lab.
