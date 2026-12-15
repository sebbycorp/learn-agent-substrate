# Lesson 4 script: Sandboxing

About 25 minutes. Read-only, plus one invoke so the egress log has a line that was allowed. Use the same `LAB_SESSION_ID` as lesson 3. In a new shell:

```bash
export LAB_SESSION_ID="${BETA_SESSION_ID:-${NEW_SESSION_ID:-$SESSION_ID}}"
echo "$LAB_SESSION_ID"
```

Do not helm-upgrade the pool onto micro-VMs in class. That needs nodes with the virtualization devices, a `microvm` SandboxConfig, and a matching Worker image. The troubleshooting page is the procedure, for later, on a cluster that has those nodes.

## Slide 1

Go back to the loop from lesson 0. The agent runs a command the model chose, so isolation is required from the first Agent.

The model proposes a step. The agent carries it out by running a command or calling a tool. The result goes back to the model. The thing executing that step is the Actor. A default install puts every Actor in its own sandbox. You did not enable this in lesson 1. `kagent install` created a pool with one `gvisor` entry, and the controller copied that class onto the ActorTemplate.

Draw the nesting, even if you only say it:

Worker Pod, then sandbox, then Actor, then the agent process.

The sandbox is not a second Pod. The Worker is the Pod. Many Actors share one Worker, and each of them has its own sandbox. That is why "we sandboxed the pod" is the wrong sentence. The Pod is the host. The Actor is what must not reach the host kernel.

## Slide 2

Have them print the class from the object, not from memory.

```bash
kubectl get workerpool kagent-default -n kagent -o yaml
```

`spec.sandboxClasses` is a list of exactly one entry. The entry has `name: gvisor` and a `configRef` to `gvisor-default`. The chart value you would set at install is `substrateWorkerPool.sandboxClass`. The field on the resource is the list. If you tell them to `kubectl edit` a field called `sandboxClass`, they will edit something that is not there.

kagent copies that class onto every ActorTemplate it generates for the pool. The pool resolves the SandboxConfig. The template does not.

Two classes exist.

`gvisor` runs the workload against a user-space kernel. System calls stop there, short of the host kernel.

`microvm` runs the workload in a lightweight virtual machine: Cloud Hypervisor, with a Kata kernel and root image. The hypervisor is the boundary.

A SandboxConfig is cluster-scoped. It does not contain the runtime files. It records the URL and the sha256 of each file, per architecture, so the node agent can fetch them. A config holds up to 16 versions. `defaultVersion` is what new sandboxes boot. Older enabled versions stay available so a snapshot taken on them can still restore.

```bash
kubectl get sandboxconfigs
kubectl get sandboxconfig gvisor-default -o yaml
```

Read `spec.sandboxClass`, `spec.defaultVersion`, and one asset URL. Do not read the whole file aloud. The point is that the digest is pinned and the node agent checks it.

The pool reports whether that resolution worked. You already saw RESOLVED True in lesson 3. If you want the condition itself:

```bash
kubectl get workerpool kagent-default -n kagent -o jsonpath='{.status.sandboxClasses}' | jq
```

Three settings have to name the same class: the pool entry, the Worker image (`ateworker-gvisor` or `ateworker-microvm`), and the SandboxConfig. When they disagree, the Actor is rejected. Snapshots do not move between classes. An Actor cannot resume from a snapshot taken on the other class. That is why this is not a live toggle in the middle of a workshop.

## Slide 3

Three boundaries, each one a place the Actor is not the Worker.

Process and kernel. The Actor's system calls are handled by gVisor's user-space kernel, or by the guest kernel inside the micro-VM.

Filesystem. The Actor sees the filesystem from its container image, plus a durable volume if the ActorTemplate declares one. Writes on top of the image are a layer. A `Full` snapshot keeps that layer. A `Data` snapshot discards it. You do not pick the scope in this course. You only need to know that "what is on disk" and "what the snapshot kept" are not always the same set.

Network. The Actor does not sit on the Worker Pod's network. The node agent gives the active Actor a private path inside the Pod. Reaching the Actor means going through Agent Substrate.

Walk the inbound path once.

1. The Actor's name is `<atespace>.<name>.actors.resources.substrate.ate.dev`.
2. Substrate DNS answers that name with the router, not with a Worker IP.
3. The router asks the substrate API to resume the Actor and to say which Worker it landed on.
4. The router connects to a listener on that Worker over mutual TLS. The listener only forwards to the Actor assigned there.

A kagent user never uses that DNS name. `kagent agent invoke` hits the controller. The controller resolves the Session.

Agent Substrate also creates a NetworkPolicy for each WorkerPool, selecting that pool's Worker Pods, and restricts ingress to the router. Another Pod in the cluster cannot open a connection to the Worker and skip the router.

Outbound is a different control, on a different hop. Traffic leaves through an egress gateway. The policy is default-deny.

## Slide 4

kagent builds the allow list from what the AgentTemplate already names. The model provider on `default-model-config` is the destination this lab's agent needs. MCP servers would be on the list too, if the template bound any. The agent does not grow an egress stanza of its own for those.

To allow some other host, you select an EgressPolicy on the Agent. That is a separate guide. Do not invent a policy in this hour.

The compiled policy is not a kubectl object you can dump. The source of truth is the AgentTemplate plus any EgressPolicy the Agent selects. Whether those selected policies were admitted is the Agent condition `EgressPoliciesApplied`. It is independent of Ready. An Agent can be Ready, serve Sessions, and still have `EgressPoliciesApplied` False. In that case the inferred destinations from the template still apply, and the bad extra grant does not.

```bash
kubectl get agent my-first-agent -n kagent \
  -o jsonpath='{range .status.conditions[*]}{.type}{"="}{.status}{"  "}{.reason}{": "}{.message}{"\n"}{end}'
```

Find `EgressPoliciesApplied`. On this lab's Agent you have not selected an extra policy. The condition may be absent or True with reason `Applied`. Either is a reasonable reading. What you want the room to remember is the name of the condition, and that Ready does not vouch for it.

Send one more message so the gateway has an allowed request to show.

```bash
kagent agent invoke --session "$LAB_SESSION_ID" --task "What is the course token?"
```

Then:

```bash
kubectl logs -n ate-system deploy/atenet-egress -c agentgateway --tail=100
```

An allowed line includes `http.host`, `http.path`, and `substrate.connect.authority`. You should see the model host, not a random internet host.

A denial is an HTTP 403 with `reason=Authorization` and an error such as `EgressPolicy not found`. `http.host` is the destination the Actor asked for. Compare that host to the template. A 503 means the gateway could not reach the control plane or a credential provider. That is an install problem, not a policy refusal.

Inside a Session, a destination with no grant often fails name resolution. `curl` exits 6, `Could not resolve host`. A plain HTTP request that still reaches the gateway, for example to an IP, is a 403. The agent's own error text usually names neither the host nor the rule. The log is the place you look.

You are not shelling into the Actor to run curl. This course did not give the agent a tool that runs arbitrary commands. The allowed model call is the observation you can make honestly. The 403 line is in the troubleshooting page so they recognize it the first time a tool calls a host the template does not name.

## Slide 5

Stop and split the vocabulary, or lesson 4 will be quoted wrong in the hallway.

The isolation boundary is the sandbox class on the WorkerPool, backed by a cluster-scoped SandboxConfig. Every Session's Actor runs behind it. You configure it once per pool. You do not create one per conversation.

A Sandbox, capital S in the kagent docs, is a different runtime. You create it from a SandboxTemplate. It has a tools image, a lifetime, and a private `/data`. It has no harness, no model, and no conversation. A person, an application, or an agent uses it to run a command. It sits on the same kind of Actor, behind the same class of sandbox, with the same default-deny egress. Deleting the Session does not delete that Sandbox. They do not share files.

Say the sentence: today you inspected the boundary. You did not create a Sandbox.

## Slide 6

The check:

- `spec.sandboxClasses` on `kagent-default` names `gvisor` and `gvisor-default`
- `kubectl get sandboxconfig gvisor-default` shows `sandboxClass: gvisor`
- the egress log shows the model host for the invoke you just sent

If RESOLVED is False, stop and use the troubleshooting page. Do not start lesson 5 on a pool that cannot place Actors. Lesson 5 needs a suspend and a resume, which means it needs a Worker.
