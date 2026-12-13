# Suspend and resume

One section is one slide. Use two terminals for the listing in the middle of a turn.

---

# Suspend happens at the turn boundary

kagent does not wait for a long idle timer.

When the task finishes, or when it stops to wait on a person, the Actor suspends.

The snapshot is the state. The Worker slot is released.

---

# The Session does not suspend

The Session stays READY.

Its transcript stays.

Creating a Session does not leave an Actor running. The Actor is created suspended. The first message resumes it.

---

# Resume is the next message

The controller hands the message to Agent Substrate.

Substrate restores the Actor from the latest snapshot onto a Worker that has room.

The invoke command does not have a resume flag.

Every message pays for one resume. An idle Session costs no compute.

---

# What you are looking at

Between turns: `ACTOR_STATE_SUSPENDED`, no Pod.

During a turn: `ACTOR_STATE_RUNNING`, a Worker Pod, a higher VERSION.

After the turn: suspended again. Same Actor name. Same age. Higher VERSION.

The Session list says READY the whole time.

---

# Snapshots get collected

A newer snapshot supersedes the old one.

A checkpoint pins a snapshot so it is kept, and a second Session can be forked from it.

This lab does not create a checkpoint.

---

# Check

You saw one Actor suspend, run, and suspend again.

You saw the Session stay READY while the Actor held no Worker.
