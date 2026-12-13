# Why Agent Substrate matters

A workshop for platform engineers. You leave able to say why a harness agent is a poor fit for an ordinary Pod, and able to prove it on a cluster: declare an agent with kagent, see the WorkerPool and Actor underneath it, read the sandbox it runs in, and watch that Actor suspend when the turn ends.

kagent decides what the agent is. Agent Substrate decides where that conversation runs.

The materials follow the kagent 1.0.1 guides and the `api.kagent.dev/v1alpha3` resources those guides apply. Field names and commands are taken from the docs linked in each lesson. If a command disagrees with the cluster you installed, trust that version and the current page on [kagent.dev](https://kagent.dev/docs/kagent/latest/).

## Who it is for

People who already operate Kubernetes and have been asked to run agents on it. You should be comfortable with `kubectl`, YAML, and a kubeconfig pointed at a cluster you can change. You do not need to have written an agent before.

## What you will be able to do

- Explain why an agent that is idle between turns is a different scheduling problem from a request-serving Pod.
- Apply a Harness, an AgentTemplate, and an Agent, then hold a Session with the kagent CLI.
- Share one AgentTemplate, assemble its prompt from a ConfigMap, and tell a new Session from one that is still on the previous revision.
- Point at the WorkerPool, the Actor, and the snapshot location for a running conversation.
- Read the sandbox class and the default-deny egress path, and diagnose a class mismatch or a denied call.
- Watch an Actor suspend at a turn boundary and resume on the next message, while the Session stays ready.

## How to use the materials

Each lesson is a folder.

| File | Use it as |
| --- | --- |
| `slides.md` | The deck. One section is one slide. |
| `script.md` | The words to say if you are teaching it live. |
| `example/` | The lab, written so someone can follow it alone. |
| `troubleshooting.md` | Symptom, what it means, the command, what healthy looks like. |

Lessons 1 through 5 use one cluster and one agent. Leave the resources in place as you go. Cleanup is at the end of lesson 5.

| Lesson | Minutes | Cluster |
| --- | --- | --- |
| [0. The workload](lessons/00-the-workload/) | 15 | No |
| [1. Declare the agent](lessons/01-declare-the-agent/) | 25 | Yes |
| [2. Templates](lessons/02-templates/) | 30 | Yes |
| [3. Look under it](lessons/03-look-under-it/) | 20 | Yes |
| [4. Sandboxing](lessons/04-sandboxing/) | 25 | Yes |
| [5. Suspend and resume](lessons/05-suspend-and-resume/) | 25 | Yes |

About two and a half hours, plus time for a cluster that is slow to pull images.

## Before lesson 1

Install kagent with a WorkerPool, and install the CLI, using the current install guide:

https://kagent.dev/docs/kagent/latest/setup/installation/

The labs assume the defaults from that guide:

- namespace `kagent`
- WorkerPool `kagent-default`
- ModelConfig `default-model-config`, created from the provider key you supplied at install
- snapshot bucket `s3://ate-snapshots/kagent/` when you use the bundled object store

You also need `kubectl`, `jq`, and a kubeconfig for that cluster. Lesson 3 installs `kubectl-ate`.

Confirm the pool before you start the first lab:

```bash
kubectl get workerpools -n kagent
```

`READY` should match `DESIRED`. If it does not, fix that with the install guide before lesson 1. An Agent cannot compile without a pool.

## What this course leaves out

The agent gateway, the agent registry, skills, plugins, and tool bindings are named where a learner might confuse them with the thing being taught. They are not labs. A kagent Sandbox (`SandboxTemplate`) is a scratch environment on the same isolation boundary, with no model and no conversation. Lesson 4 says what it is so the two uses of the word "sandbox" stay distinct. It does not create one.

## Docs this course follows

- [What is kagent?](https://kagent.dev/docs/kagent/latest/about/what-is-kagent/)
- [Your first agent](https://kagent.dev/docs/kagent/latest/get-started/your-first-agent/)
- [System prompts](https://kagent.dev/docs/kagent/latest/agents/system-prompts/)
- [Agent Substrate architecture](https://kagent.dev/docs/kagent/latest/about/architecture/agent-substrate/)
- [Sandboxing](https://kagent.dev/docs/kagent/latest/about/substrate-runtime/sandboxing/)
- [Suspend and resume](https://kagent.dev/docs/kagent/latest/about/substrate-runtime/suspend-and-resume/)
- [Agent Substrate example](https://kagent.dev/docs/kagent/latest/examples/agent-substrate/)
- [Debug](https://kagent.dev/docs/kagent/latest/operations/debug/)
- [Tune Agent Substrate](https://kagent.dev/docs/kagent/latest/operations/tune-agent-substrate/)
- [Egress control](https://kagent.dev/docs/kagent/latest/about/substrate-runtime/networking-and-egress/)
