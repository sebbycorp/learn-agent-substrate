# Look under it

One section is one slide. Install `kubectl-ate` before the lab.

---

# kagent decides what. Substrate decides where.

You have already authored the what.

Harness, AgentTemplate, Agent.

The where is an Actor, placed on a Worker from a WorkerPool, restored from a snapshot.

---

# The Harness is the pointer

`spec.substrate.workerPoolRef.name`

`spec.substrate.snapshotPolicy.location`

The pool has to exist before the Agent can compile.

You do not create Workers yourself.

---

# Workers are warm Pods

A WorkerPool keeps Worker Pods running ahead of demand.

One Worker hosts many Actors, up to the capacity that Worker reports.

The shipped gVisor and micro-VM builds report 1000.

Between turns, this conversation's Actor holds none of them.

---

# The Actor is the conversation's compute

A Session named `<id>` runs as an Actor named `session-<id>`.

The template column is the compiled ActorTemplate.

That object is immutable. A new revision is a new ActorTemplate.

---

# What you can point at

The pool name and the snapshot URL, on the Harness.

The WorkerPool row: desired, ready, sandbox config.

One Actor whose name contains your Session id.
