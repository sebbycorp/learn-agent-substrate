# Lesson 1 script: Declare the agent

About 25 minutes. Cluster required. Follow `example/README.md` for every command. The YAML there matches the kagent 1.0.1 "Your first agent" guide, with names you will reuse in later lessons.

Prerequisite, said before anyone types: `kubectl get workerpools -n kagent` shows `kagent-default` with READY equal to DESIRED, and `default-model-config` exists because install was given a model provider key.

## Slide 1

Tell them what they are about to create, and what they are not.

Three Kubernetes resources. A Harness, an AgentTemplate, an Agent. Then a Session, which the CLI creates through the kagent API. There is no Session manifest to apply. If they go looking for `kind: Session` they will not find it.

The install also ships Harnesses named `kagent-default`, `codex-default`, and `claude-default` in the `kagent` namespace. You could point an Agent at `kagent-default` and skip writing a Harness. You are writing one anyway, because lesson 3 reads the WorkerPool name and the snapshot location off this object, and those fields are invisible if you only use the stock harness by name.

## Slide 2

Open `example/harness.yaml` and read it field by field. Do not paraphrase past the fields.

`spec.kagent: {}` selects kagent's own engine.

`spec.workload.image` is that engine's container image, pinned by digest. The digest in the file is the one published in the 1.0.1 first-agent guide. If apply or the later snapshot fails on an image pull, replace the digest with the one in the current guide at https://kagent.dev/docs/kagent/latest/get-started/your-first-agent/ and do not keep going on a tag you invented.

`spec.substrate.workerPoolRef.name` is `kagent-default`. Every Actor for this Harness is scheduled onto that pool.

`spec.substrate.snapshotPolicy.location` is `s3://ate-snapshots/kagent/` when the install used the bundled object store. If your install uses another bucket, put that location here. Lesson 5 restores Actors from this store. A wrong location shows up as an Agent that never becomes Ready.

Apply it. A Harness has no Ready column. `kubectl get harness -n kagent` showing the name is the success check. It is shared configuration. Runtime status lives on the Agent.

## Slide 3

Open `example/agenttemplate.yaml`.

`spec.modelConfig.name` is `default-model-config`. Every agent compiled from this template calls the model that config names. The credentials stay on the ModelConfig. They do not go in the prompt.

`spec.description` is a string other templates and, in the next lesson, the prompt itself can read.

`spec.systemPrompt` is the whole instruction, inline. Lesson 2 moves this into a ConfigMap and a Go template. Today it is one sentence so the first failure you hit is wiring, not prompt syntax.

Apply it. Same as the Harness: the object exists, and it does not report Ready.

## Slide 4

Open `example/agent.yaml`.

`spec.template.ref.name` is the template. The alternative is `spec.template.inline`, a complete template spec copied onto the Agent. Inline does not create an AgentTemplate object, and it does not patch a named template. You will use a reference today so lesson 2 can edit one template and have this Agent pick up the new revision.

`spec.harnessRef.name` is the Harness. There is no inline Harness.

Both names resolve in namespace `kagent`. A reference does not reach into another namespace.

Apply the Agent.

## Slide 5

This is the part people skip, and it is the part that explains every red lab after this.

`kagent agent get my-first-agent` prints READY. UNKNOWN means the controller has not reconciled it yet. False, for the first minute, is normal: kagent builds a snapshot of the runtime before it reports Ready. If False is still there after a couple of minutes, stop polling and read conditions.

```bash
kubectl get agent my-first-agent -n kagent \
  -o jsonpath='{range .status.conditions[*]}{.type}{"="}{.status}{"  "}{.reason}{": "}{.message}{"\n"}{end}'
```

Four conditions, in order. A later stage runs only after the one before it succeeded. When a stage fails, kagent marks that stage False with the real reason, then marks every later stage False with reason `Blocked`.

Accepted is True when the Agent explicitly selects a template and a harness. kagent writes this condition only as True.

ResolvedRefs means the template, the harness, the ModelConfig, and any tool references were found.

Compatible means that resolved configuration is valid for this Harness.

Ready means the ActorTemplate's golden snapshot exists, so a Session can start from it.

Read the first False whose reason is not Blocked. Say that sentence twice. The troubleshooting page is the same rule with the messages filled in.

A healthy Agent looks like this:

```text
Accepted=True  Accepted: Agent explicitly selects its template and harness
ResolvedRefs=True  Resolved: All runtime references resolved
Compatible=True  Compatible: Resolved configuration is compatible with the Harness
Ready=True  Ready: ActorTemplate golden snapshot is ready
```

## Slide 6

Create the Session only after READY is True.

```bash
export SESSION_ID=$(kagent agent session create --agent my-first-agent -o json | jq -r '.session.id')
echo "$SESSION_ID"
```

The command returns when the Session is READY. The error "no ready prepared revision" means you created the Session too early. Go back to the conditions.

Invoke:

```bash
kagent agent invoke --session "$SESSION_ID" --task "What is 2+2?"
```

Then:

```bash
kagent agent invoke --session "$SESSION_ID" --task "What did I just ask you?"
```

The second reply has to mention the first question. That is the evidence that the Session kept the transcript. The wording of the arithmetic answer depends on the model. The follow-up is the check that does not.

The CLI talks to the controller at `localhost:8083`. If nothing is listening there, the CLI port-forwards `kagent-controller` for the length of the command and then closes it. kubectl has to be on the path, and the kubeconfig has to be this cluster.

Mention, and do not demonstrate yet: when the invoke returns, the Actor gives the Worker back. The Session stays READY. Lesson 5 is the listing that shows that. If you open it now, the room splits its attention.

## Slide 7

Before you let them leave the lab, each person should be able to show four things on their own screen:

- the Harness, the AgentTemplate, and the Agent in `kubectl get`
- READY True on `kagent agent get my-first-agent`
- a Session id
- a second invoke that refers to the first question

Keep `SESSION_ID` exported. Lesson 2 creates a second Session and compares them.

If Ready never arrives, use `troubleshooting.md` in this folder. Do not start lesson 2 on an Agent that is still False.
