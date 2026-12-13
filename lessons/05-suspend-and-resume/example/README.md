# Lab: watch one Actor suspend and resume

Requires `kubectl-ate`, a Ready `my-first-agent`, and `BETA_SESSION_ID`.

Open two terminals.

## While it is idle

Terminal A:

```bash
kubectl ate get actors --atespace kagent
kagent agent session list
```

The Actor `session-$BETA_SESSION_ID` is `ACTOR_STATE_SUSPENDED`, with ATEOM POD `<none>`. The Session is READY. Write down VERSION.

## Catch it running

Terminal B, a task long enough that you can refresh the list:

```bash
kagent agent invoke --session "$BETA_SESSION_ID" --task "Count slowly to 5, one number per line, then stop."
```

Terminal A, immediately:

```bash
kubectl ate get actors --atespace kagent
```

During the turn you want `ACTOR_STATE_RUNNING` and a Pod whose name starts with `kagent-default-`. If you only see SUSPENDED, the turn already ended. Invoke again and list faster.

`ACTOR_STATE_RESUMING` and `ACTOR_STATE_SUSPENDING` are brief. You may never see them. The running row and the suspended row are the evidence.

## After the reply

Terminal A:

```bash
kubectl ate get actors --atespace kagent
kagent agent session list
```

The same Actor name is SUSPENDED again, with no Pod, and a higher VERSION. The Session is still READY.

## Clean up

Do this when you are finished with the course. Later kagent guides reuse `my-first-agent`. Deleting the Agent does not delete Sessions, so delete the Sessions first.

```bash
kagent agent session list -o json \
  | jq -r '.sessions[] | select(.agent.ref.name == "my-first-agent") | .id' \
  | xargs -n1 kagent agent session delete
```

If you applied the optional inline Agent in lesson 2, delete its Sessions the same way with `course-inline-agent`, then:

```bash
kubectl delete agent course-inline-agent -n kagent
```

Remove the course resources:

```bash
kubectl delete agent my-first-agent -n kagent
kubectl delete agenttemplate my-first-template -n kagent
kubectl delete configmap course-prompts -n kagent
kubectl delete harness my-first-harness -n kagent
```

Leave the WorkerPool, the SandboxConfig, and the rest of the kagent install in place unless you are uninstalling kagent itself.
