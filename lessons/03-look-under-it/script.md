# Lesson 3 script: Look under it

About 20 minutes. The agent from lesson 2 is Ready. You need one Session id. Have the room export it before the Actor listing. `BETA_SESSION_ID` is the Session on the current revision. The same line still works if someone only has the alpha Session, or only the Session from lesson 1.

```bash
export LAB_SESSION_ID="${BETA_SESSION_ID:-${NEW_SESSION_ID:-$SESSION_ID}}"
echo "$LAB_SESSION_ID"
```

This lesson is mostly looking. Resist the urge to change the pool. An operator provisions a WorkerPool before any Agent can compile. Editing `sandboxClasses` or the replica count is lesson 4's troubleshooting page, not this lab.

## Slide 1

Restate the split with the objects they now have.

The AgentTemplate you edited is the behavior. The Harness is the permission to run: which image, which pool, which bucket. The Agent is the pair, and its status is the only place readiness shows up. None of those three is the process that answered "BETA-19."

That process is an Actor. Agent Substrate placed it on a Worker. When the invoke returned, the Actor suspended, and the snapshot went to the location on the Harness.

## Slide 2

Open the Harness and read two fields. Have everyone run the command on their own machine.

```bash
kubectl get harness my-first-harness -n kagent -o yaml
```

`spec.substrate.workerPoolRef.name` is `kagent-default`.

`spec.substrate.snapshotPolicy.location` is the bucket, `s3://ate-snapshots/kagent/` if they used the bundled store.

Those two lines are the entire "where" as far as an author is concerned. You do not select a node. You do not name a Pod. The pool is a reference, and the bucket is a URL.

If someone changed the bucket in lesson 1, their YAML will differ. You want that. You are teaching the field. The example string is only the bucket from the bundled install.

## Slide 3

```bash
kubectl get workerpools -n kagent
```

A healthy default install looks like this:

```text
NAME             DESIRED   REPLICAS   READY   SANDBOXCONFIG    RESOLVED   AGE
kagent-default   1         1          1       gvisor-default   True       ...
```

Say what the counts mean, because people raise the replica count when the wrong one is low.

`DESIRED` is the replica count you asked for. `REPLICAS` is how many Worker Pods exist. `READY` is how many are serving. A gap between DESIRED and REPLICAS means the controller is not creating Pods. A gap between REPLICAS and READY means the Pods exist and are not becoming ready. Adding replicas only helps when all three already agree and you need more room.

`SANDBOXCONFIG` and `RESOLVED` are lesson 4. Note that the default row says `gvisor-default` and `True`, then leave it.

You never create a Worker. The substrate keeps the pool's Pods running so an Actor does not wait for a new Pod to schedule. Find the Pod if you want a picture:

```bash
kubectl get pods -n kagent
```

The Worker Pod name starts with the pool name, `kagent-default-`. One replica means one of those Pods. It is up whether or not anyone is mid-conversation.

The architecture detail worth one sentence: one Worker hosts many Actors at once, up to a capacity the Worker reports at start. The builds Agent Substrate ships, gVisor and micro-VM, report 1000. You will not fill that in this class. The point is that conversations are not 1:1 with Worker Pods.

## Slide 4

Install `kubectl-ate` if it is not on the machine yet. The binary in the lab is the v1.0.0 release, which matches the kagent 1.0.1 docs this course follows.

```bash
kubectl ate get actors --atespace kagent
```

An atespace is the substrate's isolation boundary and the first half of an Actor's identity. It is global to Agent Substrate. It is not a Kubernetes namespace. The default install uses `kagent` for both the Kubernetes namespace and the atespace, which is why the flag and the `-n` flag look redundant and are not.

Find the row whose name is `session-$LAB_SESSION_ID`. Between turns the state is `ACTOR_STATE_SUSPENDED`. `ATEOM POD` is `<none>`. There is no IP. `VERSION` is a counter on the Actor record. It goes up when the record changes. It is not the kagent revision digest.

The `TEMPLATE` column looks like `kagent/my-first-agent-<digest>`. That is the ActorTemplate the controller compiled. Agent Substrate rejects changes to an ActorTemplate after creation. When you edited the prompt in lesson 2, the controller created a new ActorTemplate for the new revision. Sessions started before that edit still name the old template. If you still have the lesson 1 Session and the beta Session, list Actors and compare the template column. Same agent name, different template suffix, if both Sessions still exist.

The Actor's address inside the substrate is `<atespace>.<name>.actors.resources.substrate.ate.dev`. You will not curl it. A message goes to the kagent API, the controller resolves the Session to the Actor, and everything after that stays inside the runtime. The stable name survives suspend, resume, and a move to another Worker because the router looks up the assignment on each request. Lesson 4 is why you cannot skip that router and dial the Worker Pod.

## Slide 5

Each person shows:

- worker pool name and snapshot location, read from the Harness
- `kagent-default` with READY equal to DESIRED, `RESOLVED` True
- one Actor row for a Session they created

Then stop. The next lesson reads the sandbox class that this pool already selected.
