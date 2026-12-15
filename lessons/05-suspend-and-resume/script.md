# Lesson 5 script: Suspend and resume

About 25 minutes. Two terminals. `kubectl-ate` from lesson 3. A Ready agent. The same `LAB_SESSION_ID` in both terminals. Export it in each shell before the first listing. `BETA_SESSION_ID` is preferred, then `NEW_SESSION_ID`, then `SESSION_ID`.

```bash
export LAB_SESSION_ID="${BETA_SESSION_ID:-${NEW_SESSION_ID:-$SESSION_ID}}"
echo "$LAB_SESSION_ID"
```

The failure mode of this lab is timing. A short question comes back before the second terminal refreshes, and the room concludes suspend "didn't happen" because they only ever saw the idle state. Warn them before the first invoke.

## Slide 1

kagent suspends the Actor at every turn boundary, as soon as nothing in the Session is running. There is no five-minute idle timeout in this design.

A boundary is a task that has reached a terminal state, or a task that has stopped to wait on a person (`INPUT_REQUIRED` or `AUTH_REQUIRED`). At that moment the Actor suspends durably, and kagent records the snapshot that the suspend wrote.

The snapshot is in the bucket you read off the Harness in lesson 3. Restoring that snapshot is what makes the next turn possible without having held the Worker.

Say the cost consequence in the same units as lesson 0. An idle conversation does not occupy a Worker slot. A hundred Sessions can exist on a pool whose DESIRED count is 1, as long as their turns do not all run at once. The pool fills when too many Actors are running together, not when too many Sessions exist.

## Slide 2

The Session object does not follow the Actor.

List it whenever you want during this lab:

```bash
kagent agent session list
```

STATE stays READY. People will tell you the agent is "up" because the CLI says so. The CLI trimmed a runtime enum. The same value is `RUNTIME_STATE_READY` on the API. Neither string means a Worker is assigned.

Also correct a reasonable guess: creating the Session does not start the Actor running. The Actor is created already suspended. The first `invoke` is the first resume. If someone lists Actors in the gap between `session create` and the first message, suspended and no Pod is the expected row, and it does not mean create failed.

The transcript is stored with the Session, server-side, and it is append-only. Suspending the Actor leaves the transcript where it is. A resumed runtime cannot delete earlier turns. That is why the second question in lesson 1 still knew the first question, after the Actor had already given the Worker back.

## Slide 3

Resume has no CLI verb.

```bash
kagent agent invoke --session "$LAB_SESSION_ID" --task "Summarize this conversation so far."
```

The controller passes the message to Agent Substrate. Substrate restores the Actor from its most recent snapshot onto a Worker with a free slot, then delivers the message. The caller does not say which Worker. The router resolves the Worker on each request, which is why the address from lesson 4 stays stable when the Actor moves.

Because suspend happens every turn, every message includes a resume. The next message waits for the Actor to come back. That wait is the latency cost of not paying for idle capacity. Say that trade in one sentence and move on. You are not tuning it today.

## Slide 4

Do this as a demonstration with two terminals, then let the room repeat it. One terminal is too slow. The running state is only true while the model is working.

Terminal A, before the invoke:

```bash
kubectl ate get actors --atespace kagent
```

Find `session-$LAB_SESSION_ID`. STATE is `ACTOR_STATE_SUSPENDED`. ATEOM POD is `<none>`. Note VERSION and AGE.

Terminal B:

```bash
kagent agent invoke --session "$LAB_SESSION_ID" --task "Count slowly to 5, one number per line, then stop."
```

The long task is deliberate. "What is 2+2?" often finishes before anyone's second listing. If your model still returns instantly, send a harder task, or have a neighbor start the listing the moment you press enter.

Terminal A, during the turn:

```bash
kubectl ate get actors --atespace kagent
```

You want `ACTOR_STATE_RUNNING`, a Pod name under ATEOM POD that starts with `kagent-default-`, an IP, and a larger VERSION.

If you already see SUSPENDED, you missed the window. The states `ACTOR_STATE_RESUMING` and `ACTOR_STATE_SUSPENDING` are even shorter. Missing them is normal. Run the invoke again.

Terminal A, after the reply has printed:

```bash
kubectl ate get actors --atespace kagent
```

SUSPENDED, `<none>`, no IP, VERSION higher than the first listing. NAME is unchanged. AGE is older, not reset. Same Actor, not a new one per turn.

Then Session list again. READY, same id, same created time.

Put the two outputs next to each other and be quiet for a moment. This is the slide from lesson 0, made visible: the conversation exists, and it is not holding the Pod.

## Slide 5

One caution, so nobody leaves thinking every snapshot is retained forever.

Each suspend writes a snapshot. When a newer snapshot supersedes it, Agent Substrate may collect the old one. A checkpoint is a pin on the snapshot for a finished turn, plus how far the transcript had got. Underneath, that pin is a tag named `checkpoint-<id>`. While the tag exists, the snapshot is not collected. A fork starts a new Session from that pin, on the same revision as the source Session, with its own conversation id.

Checkpoints have no kagent CLI in the version this course follows. The documented path is `grpcurl` against `CheckpointService`, with gRPC reflection enabled, and a port-forward to `kagent-controller` on 8083. That is a real procedure and it is not this lab. The example is here: https://kagent.dev/docs/kagent/latest/examples/agent-substrate/

If someone asks "can I branch this conversation," the answer is yes, from a checkpoint, and it is the next page after this course, not a second hour tacked on.

## Slide 6

The close of the course is the same question as the end of lesson 0.

What declares the agent? The Agent, pointing at an AgentTemplate and a Harness.

What ran the turn just now? An Actor on a Worker from `kagent-default`, in a gVisor sandbox, restored from the snapshot bucket on the Harness, then suspended again.

What stayed ready the whole time? The Session.

If they can show those three with commands, the workshop did what it was for.

Cleanup, when they are finished and not continuing into the upstream guides:

The commands are in `example/README.md`. Deleting the Agent does not delete its Sessions. Delete the Sessions first.
