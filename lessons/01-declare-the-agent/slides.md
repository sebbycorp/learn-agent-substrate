# Declare the agent

One section is one slide. Do the lab from `example/README.md` while you talk through slides 4 to 7.

---

# Three resources, and none of them is the conversation

Harness. How it may run.

AgentTemplate. What it does.

Agent. One Harness, one AgentTemplate.

The conversation is a Session. You create it with the CLI. It is not a manifest.

---

# The Harness

Runtime image.

WorkerPool.

Where snapshots are stored.

A Harness with nobody pointing at it runs nothing.

---

# The AgentTemplate

Model config.

Description.

System prompt.

Still runs nothing until an Agent pairs it with a Harness.

---

# The Agent

`spec.template.ref` names the AgentTemplate.

`spec.harnessRef` names the Harness.

Both names are in the Agent's own namespace.

---

# Ready is a pipeline

Accepted.

ResolvedRefs.

Compatible.

Ready.

Read the first condition that is False and whose reason is not Blocked.

---

# A Session is one conversation

Create it against an Agent that is Ready.

Invoke it with a task.

Invoke it again on the same id. The transcript is still there.

---

# What you can point at

The three manifests.

An Agent whose Ready condition is True.

A Session id, and a reply that used the earlier turn.
