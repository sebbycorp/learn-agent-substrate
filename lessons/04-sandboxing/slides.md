# Sandboxing

One section is one slide. You read the default gVisor pool. You do not move it to micro-VMs.

---

# The loop runs commands the model chose

That process is the Actor.

The sandbox is around the Actor.

The Worker Pod is outside the sandbox, and it hosts many Actors.

---

# The pool picks the class

`spec.sandboxClasses` has one entry.

`gvisor` is the default. A user-space kernel handles the system calls.

`microvm` runs the Actor in a lightweight virtual machine.

The class, the Worker image, and the SandboxConfig have to agree.

kagent copies the class onto every ActorTemplate for that pool.

---

# Three boundaries

Process and kernel. The host kernel does not take the Actor's system calls.

Filesystem. The Actor sees its image, plus any durable volume. Writes to the root filesystem are a layer on the image.

Network. The Actor does not share the Worker Pod's network. Inbound traffic comes through the substrate router. Outbound traffic is default-deny.

---

# Egress follows the template

kagent allows the destinations the AgentTemplate already names, such as the model provider.

Anything else needs an EgressPolicy, or the gateway denies it.

The denial is in the gateway log. The agent's own error often does not name the rule.

---

# Two uses of the word

The sandbox class is the isolation boundary. You set it on the WorkerPool.

A Sandbox, from a SandboxTemplate, is a scratch environment on that same boundary. No model. No conversation.

This lesson is the boundary.

---

# Check

You can show `gvisor` on the pool, `gvisor-default` resolved, and the gateway log for a call your agent was allowed to make.
