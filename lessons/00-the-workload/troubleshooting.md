# Lesson 0 troubleshooting

This lesson has no cluster. These are the misunderstandings that make the later labs feel arbitrary. Correct them here, in the room, before anyone applies YAML.

## "We will just run the agent as a Deployment"

That works for a demo with one agent. The Pod stays scheduled for the life of the conversation, including every stretch where it is waiting on a person. Cost then follows how many conversations exist, not how many turns are in flight.

Agent Substrate keeps Worker Pods warm and places Actors on them only while a turn runs. Idle conversations keep their snapshot, not a reserved slot.

## "The model is the hard part"

The model endpoint can already be in the environment you trust. The new operational objects are the conversation, the tools it can call, the identity of the caller, and the fact that the process runs commands the model chose. This course covers the runtime shape: declare the agent, isolate it, and suspend it. It does not cover the gateway or the registry.

## "Sandboxing is something we turn on later"

A default kagent install already runs each Actor in a gVisor sandbox. Lesson 4 reads that configuration. There is no step where you opt in for the first agent.

## "When the Session says ready, a Pod is running for it"

The Session stays ready across suspend. The Actor is what starts, runs, and suspends. Lesson 5 lists both at the same time so this stops being a verbal distinction.

## "AgentTemplate and ActorTemplate are the same word"

They are different resources.

An AgentTemplate is yours. You write it. It describes behavior: model, prompt, tools.

An ActorTemplate is the substrate's. The kagent controller compiles an Agent into one. Agent Substrate refuses to change an ActorTemplate after it is created, so a running Session stays on a fixed definition. A new compile creates a new ActorTemplate.

Lesson 2 changes the AgentTemplate and shows a new revision. Lesson 3 shows the Actor's template column.
