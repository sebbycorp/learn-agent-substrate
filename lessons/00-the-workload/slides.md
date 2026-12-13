# The workload

One section is one slide. The sentences to say are in `script.md`.

---

# Harness agents are a workload Kubernetes was not shaped for

A Deployment keeps a process up.

An agent spends most of its life waiting.

---

# What a turn actually is

The model proposes a step.

The agent runs a command or calls a tool.

The result goes back to the model.

Then the agent waits: on the model, on a tool, or on a person.

---

# What you pay for with a Pod

The Pod is scheduled for the whole life of the conversation.

CPU and memory stay reserved while the agent holds context and does nothing.

The bill tracks agent count times how long each conversation lives.

---

# What Agent Substrate keeps warm

Workers are Pods, started before any conversation needs them.

A conversation runs as an Actor on a Worker that is already up.

Between turns the Actor suspends. The Worker is free for someone else.

The next message restores that Actor from its snapshot.

---

# Two decisions, two layers

kagent is what you author.

Harness: how this agent is allowed to run.

AgentTemplate: what it does.

Agent: one of each.

Agent Substrate is where the conversation runs.

WorkerPool, Actor, sandbox, snapshot.

---

# The question this course answers

Can you point at the object that declares the agent, and at the object that is running it right now?

By the last lesson, both answers are a command you have already run.
