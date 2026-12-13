# Templates

One section is one slide. The lab is `example/README.md`. It edits the Agent from lesson 1.

---

# AgentTemplate is the behavior you can share

Model, description, prompt.

An Agent points at it with `spec.template.ref`.

Or it carries a complete copy under `spec.template.inline`.

Inline does not create an AgentTemplate, and it does not override one.

---

# Where the prompt text lives

`systemPrompt` keeps the text on the template.

`systemPromptFrom` reads one key of a ConfigMap in the same namespace.

Set one of them. Setting both is rejected.

A prompt is not a place for a credential.

---

# Go templates, rendered at compile time

`spec.promptTemplate` runs the prompt through Go templates.

`.AgentTemplateName`

`.AgentTemplateNamespace`

`.Description`

`.ToolNames`

`include "source/key"` reads a ConfigMap listed in `dataSources`.

---

# The rendered text is part of the revision

kagent compiles the Agent into a revision, named by a digest of that configuration.

A Session is created on one revision and keeps it.

Editing the template or the ConfigMap compiles a new revision.

Sessions that already exist stay on the old text.

---

# Failures show up on the Agent

The template has no status.

`ResolvedRefs` is `False`, reason `ReferenceResolutionFailed`, when the prompt cannot be built.

kagent does not publish a new revision for that edit.

---

# Check

A ConfigMap fragment included into the prompt.

A new Session whose instructions contain the new token.

The original Session still on the previous revision.
