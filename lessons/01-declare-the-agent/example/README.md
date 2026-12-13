# Lab: declare an agent and talk to it

Start here if you are following the course alone. The script in the parent folder is the same lab with the explanation in between the commands.

## Before you begin

kagent is installed, the CLI is on your path, and `jq` is installed.

```bash
kubectl get workerpools -n kagent
```

`kagent-default` should show READY equal to DESIRED.

```bash
kubectl get modelconfig default-model-config -n kagent
```

That object is created at install time from the model provider key. If it is missing, stop and finish the install guide. Do not put an API key in the AgentTemplate.

The CLI uses `localhost:8083`. When that port is closed, it port-forwards the `kagent-controller` service for the duration of the command. `kubectl` must be on your path.

If your install does not use the bundled snapshot bucket, edit `snapshotPolicy.location` in `harness.yaml` before you apply it.

## Apply the three resources

From this directory:

```bash
kubectl apply -f harness.yaml
kubectl apply -f agenttemplate.yaml
kubectl apply -f agent.yaml
```

## Wait until the Agent is ready

```bash
kagent agent get my-first-agent
```

READY `UNKNOWN` means the controller has not reconciled yet. READY `False` for the first minute is normal, because kagent is building a snapshot. If it stays `False`, read the conditions. The first `False` whose reason is not `Blocked` is the one that matters.

```bash
kubectl get agent my-first-agent -n kagent \
  -o jsonpath='{range .status.conditions[*]}{.type}{"="}{.status}{"  "}{.reason}{": "}{.message}{"\n"}{end}'
```

A healthy Agent:

```text
Accepted=True  Accepted: Agent explicitly selects its template and harness
ResolvedRefs=True  Resolved: All runtime references resolved
Compatible=True  Compatible: Resolved configuration is compatible with the Harness
Ready=True  Ready: ActorTemplate golden snapshot is ready
```

The parent `troubleshooting.md` lists the failures these lines report.

## Create a Session and talk to it

```bash
export SESSION_ID=$(kagent agent session create --agent my-first-agent -o json | jq -r '.session.id')
echo "$SESSION_ID"
```

The command returns when the Session is READY. If it errors because the Agent has no ready prepared revision, Ready was still False. Check the conditions again.

```bash
kagent agent invoke --session "$SESSION_ID" --task "What is 2+2?"
kagent agent invoke --session "$SESSION_ID" --task "What did I just ask you?"
```

The second reply should refer to the first question. The exact wording of the arithmetic answer depends on the model.

Leave the three resources and `SESSION_ID` in place. Lesson 2 edits the template. Lesson 5 deletes them.
