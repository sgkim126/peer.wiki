# Why peer uses Pi

## Why maintaining an agent runtime became difficult

[Early versions](https://github.com/sgkim126/peer/releases/tag/v0.11.2) of `peer` implemented the agent runtime that handled the model calls and tool executions.
`peer` also implemented each model provider's API integration.
Building a custom runtime allowed fine control over it's behavior.
However, as development continued, more work was needed outside the review functionality itself.
There are two main sources of maintenance work.

The first is handling exceptional situations during execution.
An agent runtime can begin as a loop that sends a request to a model, handles its tool calls, and returns the results.
Handling failures, interruptions, and resumption requires managing more state.
For example, saving a conversation is not enough to resume interrupted work.
Tool calls and their responses must form a valid sequence, and any provider-specific state needed for the next call must also be preserved.

The second issue is the variation between provider and model APIs.
Even when they offered similar capabilities, request parameters, tool-call representations, and the state carried into the next turn differed in subtle ways.
Handling these differences behind a common interface was more complicated than expected.

The work did not end with the initial integration.
For example, "[Migrate OpenAI provider to the Responses API](https://github.com/sgkim126/peer/pull/30)" also required handling reasoning and function-call state.
I didn't think I could keep up with these differences and add support for new models quickly enough.

So I started looking for an existing agent runtime I could use instead.

## Choosing an implementation

Actually, the first option I considered was [Goose](https://github.com/aaif-goose/goose), which is implemented in Rust.
Since `peer` was also written in Rust, integrating with an implementation in the same language was appealing.

However, being written in Rust does not necessarily make a project easy to use from another Rust program.
At the time, the Goose team was still discussing how to make its components independently reusable by other Rust programs.
Goose's [official Rust API design discussion](https://github.com/aaif-goose/goose/discussions/9848) describes this situation.
A maintainer explained that Goose had been developed as a single application and that its internal crate boundaries had not been designed for independent reuse.
Separating provider integrations and the agent loop into reusable crates was under discussion.
That meant I also had to consider the maintenance work needed to keep `peer` working with future versions of Goose.
The benefit of keeping everything in Rust was not enough on its own.

The next option I considered was Pi.
Its RPC mode already provided the operations `peer` needed to control an agent in a separate process, including submitting prompts, receiving execution events, and resuming saved sessions.
Its extension API also allowed `peer` to connect its own tools to the agent loop.
Having these integration points made Pi's approach seem mature enough to build on, and its large user community gave me additional confidence in relying on it.
Using Pi required Node.js, but I considered that dependency an acceptable trade-off for reducing the work needed to maintain the agent runtime.

## Conclusion

`peer` does not have to use Pi indefinitely.
I chose Pi because its active development gives me confidence that support for new models will be added quickly.
Its RPC mode provides a reliable way to communicate with the agent, and its extension API makes it easy to control which tools the agent can use.
These qualities make Pi a good fit for `peer`'s current needs.
If I find another tool that meets those needs better, `peer` may move to it.
