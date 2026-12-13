# Lab: share a prompt and pin a revision

Requires lesson 1: `my-first-agent` is Ready, and `SESSION_ID` is the Session you created then.

From this directory.

## Render a prompt from the template and a ConfigMap

```bash
kubectl apply -f prompts.yaml
kubectl apply -f agenttemplate.yaml
```

Wait until the new revision is the ready one. The two digests differ while it compiles.

```bash
kubectl get agent my-first-agent -n kagent \
  -o jsonpath='desired={.status.desiredRevision}{"\n"}ready={.status.latestSuccessfulRevision}{"\n"}'
```

When they match, Ready is True on the alpha prompt. Confirm with the condition listing in `../troubleshooting.md` if they do not match within a couple of minutes.

Ask the original Session. Its prompt has no course token.

```bash
kagent agent invoke --session "$SESSION_ID" --task "What is the course token?"
```

Create a Session on the new revision and ask again.

```bash
export NEW_SESSION_ID=$(kagent agent session create --agent my-first-agent -o json | jq -r '.session.id')
kagent agent invoke --session "$NEW_SESSION_ID" --task "What is the course token?"
```

Expect `ALPHA-19`.

## Edit the template and prove the old Session stays put

```bash
kubectl apply -f agenttemplate-beta.yaml
```

Wait until `desired` and `ready` match again, on a different digest than the alpha revision.

```bash
export BETA_SESSION_ID=$(kagent agent session create --agent my-first-agent -o json | jq -r '.session.id')
kagent agent invoke --session "$BETA_SESSION_ID" --task "What is the course token?"
kagent agent invoke --session "$NEW_SESSION_ID" --task "What is the course token?"
```

Expect `BETA-19` from `BETA_SESSION_ID` and `ALPHA-19` from `NEW_SESSION_ID`.

`inline-agent.yaml` is there to read. Applying it is optional, and it is a second Agent to delete later.

Leave `my-first-agent` Ready on the beta template for the next lesson.
