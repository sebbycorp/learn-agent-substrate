# Lesson 0 script: The workload

About 15 minutes. Slides only. No cluster.

You are talking to platform engineers. They already know what a Deployment costs. The job of this lesson is to make the shape of an agent specific enough that the later labs have something to attach to.

## Slide 1

A harness agent is a process that sits in a loop. It is long-lived, it remembers the conversation, and most of the time it is not doing anything. Kubernetes already knows how to keep a process running. That is a Deployment, a Pod, a replica that you pay for until you scale it down. The mismatch is the idle time.

Say that in one breath, then stop. Let the room picture the agent that waited twenty minutes for a person to answer, still holding its memory.

## Slide 2

Walk one turn so the word "idle" has a shape.

The model returns the next step. The agent carries it out, either by running a command or by calling a tool. That result goes back into the model. The loop repeats until the task is finished or the agent has to wait. Waiting is the common case: the model is thinking, a tool is slow, or a person has to approve something. When the turn ends, nothing in that conversation is running.

You will see that boundary in lesson 5. kagent suspends the Actor there, every time, as soon as nothing in the Session is running. It does not wait for a long idle timeout.

## Slide 3

Put the cost in the units this audience already uses.

If you run each conversation as its own Pod, that Pod is reserved from the first message until you delete it. The CPU request and the memory request do not care that the process is blocked on a human. Ten agents in a pilot is a small bill. A hundred conversations, each alive for hours and busy for seconds, is a large one, and it grows with lifetime rather than with work done.

Ask the room: if you scaled this the way you scale a web frontend, what metric would you scale on? Requests in flight is the honest metric. Replica count of long-lived Pods is the one you get if you do not have another primitive.

## Slide 4

Agent Substrate is that primitive. Stay concrete. Do not list product names yet.

A Worker is a Pod that the substrate starts ahead of time. A conversation does not wait for a new Pod. It is placed as an Actor on a Worker that is already running. One Worker hosts many Actors, up to a capacity the Worker reports when it starts. The gVisor and micro-VM Workers that ship with Agent Substrate report a capacity of 1000 Actors.

When the turn ends, the Actor suspends. Its state goes to a snapshot in object storage, and it stops occupying a slot on the Worker. The next message restores that Actor onto a Worker that has room. The caller does not ask for the resume. Sending the message is the resume.

The Worker pod is the warm capacity. The Actor is the conversation. Those are different objects, and lesson 3 is where everyone looks at both.

## Slide 5

Now name the two layers, because the labs are split the same way.

kagent is the Kubernetes API you author. Three resources, and you will apply all three in lesson 1.

A Harness says how an agent is allowed to run: which runtime image, which WorkerPool, where snapshots go. A Harness runs nothing by itself.

An AgentTemplate says what the agent does: which model, which prompt, and later which tools. It also runs nothing by itself.

An Agent pairs one template with one harness. A Session is one conversation with that Agent. The Session is not a Kubernetes resource. The controller and a PostgreSQL database track it. Under the Session, Agent Substrate creates an Actor.

Say the split once, the way you want them to remember it: kagent decides what. Agent Substrate decides where.

## Slide 6

Close on a check, not a summary of the slides.

Two questions, said out loud, answered in a sentence each:

1. Why does a chatty web frontend scale differently from a hundred agents that are usually waiting?
2. Which object is the conversation, and which object is the warm Pod?

The answers you want: the frontend is busy when requests are in flight, and the agents reserve capacity for their whole lifetime if each one is a Pod. The conversation is the Actor. The warm Pod is the Worker.

If someone says "the Session is the Pod," leave it. Lesson 5 shows a Session that stays ready while its Actor holds no Worker. Telling them twice now will not stick.

Point at lesson 1: the next half hour is three YAML files and one conversation.
