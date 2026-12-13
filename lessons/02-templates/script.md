# Lesson 2 script: Templates

About 30 minutes. Builds on lesson 1. Keep `my-first-agent` and the original `SESSION_ID`.

Two meanings of "template" get taught today, and they are easy to mash together. Separate them on the first slide and do not let the lab collapse them back into one word.

## Slide 1

An AgentTemplate is a Kubernetes resource. It is the portable behavior: which model, the description, the system prompt, and, when you add them later, tools, skills, and plugins. Those last three are fields on this same object. This lesson does not bind any of them. `.ToolNames` will be empty, and that is fine. You are here to see how the prompt is assembled.

The template runs nothing. An Agent pairs it with a Harness.

`spec.template.ref` names an AgentTemplate in the Agent's namespace. Two Agents can name the same template. Edit the template once, and the next revision of each Agent is compiled from that edit.

`spec.template.inline` is the other choice. It is a full AgentTemplate spec stored on the Agent. It is not a patch on top of a named template. kagent does not create an AgentTemplate resource for it. You cannot `kubectl get` it. You will not apply an inline Agent in this lab. The example folder has `inline-agent.yaml` so you can read the shape, and so you can see that applying it would not add a row to `kubectl get agenttemplate`. Leave it unapplied unless you have time at the end. If you do apply it, delete that Agent before lesson 5 so the cleanup list stays the one you already have.

`spec.harnessRef` has no inline form. The Harness must exist.

## Slide 2

The prompt text has two homes, and they exclude each other.

`spec.systemPrompt` is the text on the template. Use it when one template owns the words. Write it as a YAML block scalar, `|` or `|-`. A folded scalar, `>`, turns the blank lines and the list into one paragraph, and the model receives a different document from the one you think you wrote.

`spec.systemPromptFrom` names a ConfigMap and a key, in the same namespace as the template. Several templates can share that key. You can change the prompt without editing each template. The lab uses this only as a fragment, via `include`. The main prompt stays inline so the Go template and the shared paragraph are both visible in one file.

If you set both `systemPrompt` and `systemPromptFrom`, the object is rejected.

If you set neither, kagent compiles the revision with no system prompt, and the agent runs on the harness's default behavior. That is a quiet way to ship an agent that has no instructions.

A system prompt is not a Secret. Older kagent APIs accepted a Secret reference. `v1alpha3` does not. Credentials for the model stay on the ModelConfig. Anything the runtime process itself needs goes in the Harness environment, not in the prompt.

## Slide 3

`spec.promptTemplate` turns that text into a Go template. kagent renders it while it builds a revision. The model never sees `{{ .Description }}`. It sees the description string that was current at compile time.

Four values, and only these, plus whatever `include` pulls in:

| Value | What it is |
| --- | --- |
| `.AgentTemplateName` | `metadata.name` |
| `.AgentTemplateNamespace` | `metadata.namespace` |
| `.Description` | `spec.description` |
| `.ToolNames` | Tool names selected from MCP servers bound on this template. Agents bound as tools are not in this list. |

`.ToolNames` is the one to prefer once you do bind tools, because a hand-written list in the prompt drifts from the bindings. Today the template binds no MCP server, so the value is empty. The lab does not print it.

`include` takes `"source/key"`. `source` is the ConfigMap name, or the alias if you set `dataSources[].alias`. `key` is the ConfigMap key. Every key of every listed ConfigMap is available. Two sources that would expose the same `source/key` path are a collision, and kagent rejects the revision. An alias exists so you can rename that path. The lookup is still by `name`.

The template cannot read arbitrary Kubernetes objects. If the value is not in the table and not in `dataSources`, it is not available. That is a feature. A prompt render should not be a cluster read.

Open `example/agenttemplate.yaml` and `example/prompts.yaml` and read them before apply.

The prompt tells the model: if asked for the course token, reply with the token only. The token starts as `ALPHA-19`. The included key adds one line of response format. You are using the token because "did the model feel different" is not a check. A string you control is a check. Models still sometimes add a sentence around the token. The revision digest in the next slide is the check that does not depend on the model obeying you.

## Slide 4

Apply the ConfigMap, then the template.

```bash
kubectl apply -f prompts.yaml
kubectl apply -f agenttemplate.yaml
```

Watch the Agent, not the template.

```bash
kubectl get agent my-first-agent -n kagent \
  -o jsonpath='desired={.status.desiredRevision}{"\n"}ready={.status.latestSuccessfulRevision}{"\n"}'
```

Those two digests differ while the new revision is compiling. When Ready is True again, they match, and the digest is not the one you saw before the edit. A Session created after that uses the new revision. The Session from lesson 1 was created from the old one and keeps it for the life of that Session.

kagent identifies a revision by a SHA-256 digest of the compiled configuration. Editing the Agent, the template, the harness, or a ConfigMap the prompt includes changes the digest. The controller creates a new ActorTemplate for the new revision. It does not rewrite the old one.

Ask the old Session first, while you still have its id:

```bash
kagent agent invoke --session "$SESSION_ID" --task "What is the course token?"
```

That Session's prompt never contained a course token. The model may guess, refuse, or invent one. What it must not have is a reliable `ALPHA-19` from instructions it was never given. Say that out loud so a confident hallucination does not become the lesson.

Create a new Session and ask it the same question:

```bash
export NEW_SESSION_ID=$(kagent agent session create --agent my-first-agent -o json | jq -r '.session.id')
kagent agent invoke --session "$NEW_SESSION_ID" --task "What is the course token?"
```

You want `ALPHA-19` and little else.

Then change the token. `example/agenttemplate-beta.yaml` sets the description to a new sentence and the token to `BETA-19`. Apply it. Wait until the two revision digests match again. Create a third Session.

```bash
export BETA_SESSION_ID=$(kagent agent session create --agent my-first-agent -o json | jq -r '.session.id')
kagent agent invoke --session "$BETA_SESSION_ID" --task "What is the course token?"
kagent agent invoke --session "$NEW_SESSION_ID" --task "What is the course token?"
```

The third Session should report `BETA-19`. The second should still report `ALPHA-19`, because it is pinned to the revision it was created on. If the model paraphrases, show the digests and the apply order. Do not spend the room's time coaching the model.

## Slide 5

Break one reference on purpose if you have five minutes. It teaches the only status surface that matters.

Edit the template so `include` names `course-prompts/missing`, apply, and read:

```bash
kubectl get agent my-first-agent -n kagent \
  -o jsonpath='{range .status.conditions[*]}{.type}{"="}{.status}{"  "}{.reason}{": "}{.message}{"\n"}{end}'
```

`ResolvedRefs` goes `False` with reason `ReferenceResolutionFailed`. The message lists the paths that do exist. kagent does not build a revision for this edit. An Agent that was Ready before keeps starting new Sessions from the last ready revision. Put the include path back before lesson 3, and wait until Ready is True on the beta template.

The troubleshooting page has the other messages: ConfigMap missing, key missing, duplicate `source/key`, and a Go template that does not parse.

## Slide 6

The check for this lesson:

- `course-prompts` exists, and the template includes `response-format`.
- `desiredRevision` and `latestSuccessfulRevision` match after the beta apply.
- A Session created after the beta apply answers `BETA-19`.
- A Session created after the alpha apply and before the beta apply still answers `ALPHA-19`.

Keep the beta template applied. Later lessons do not depend on the token. They depend on an Agent that is Ready.
