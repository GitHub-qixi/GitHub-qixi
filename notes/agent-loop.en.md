# One tool call, two model requests

[Profile](../README.en.md) · [my-harness](https://github.com/GitHub-qixi/my-harness) · [中文](agent-loop.md)

I asked an agent for the time. It read the clock once. When I saved the message history passed to the model and inspected it after the turn, both requests appeared to contain four messages. The first one even included the final answer.

I ran the [agent loop](https://github.com/GitHub-qixi/my-harness/blob/3f601d9e9577768dfac57b19f74e749faa5afab4/packages/core/agent-loop/src/index.ts#L17-L46) with the repository’s [mock model](https://github.com/GitHub-qixi/my-harness/blob/3f601d9e9577768dfac57b19f74e749faa5afab4/packages/llm/llm/src/index.ts#L19-L33) and the [real clock tool](https://github.com/GitHub-qixi/my-harness/blob/3f601d9e9577768dfac57b19f74e749faa5afab4/packages/tool-now/src/index.ts#L11-L18). Here is what the model actually saw when I copied the roles at the start of each call.

| Observation | Conversation so far | What happens next |
| --- | --- | --- |
| First model request | `user` | The model asks for `now`. |
| Second model request | `user → assistant → tool` | The model reads the time and writes a reply. |
| `followup` returns | `user → assistant → tool → assistant` | The caller receives the last message. |

The first assistant message records the tool name, arguments and call ID. The tool result carries the same ID in `toolCallId`. The loop rebuilds the system prompt on each pass and sends it separately.

## Where did the two four-message histories come from?

[Session.append](https://github.com/GitHub-qixi/my-harness/blob/3f601d9e9577768dfac57b19f74e749faa5afab4/packages/core/session/src/index.ts#L25-L32) keeps appending to one array. Its `readonly` type restricts writes from the adapter. The session can still extend the array. Storing `messages` twice gives two references to the eventual four-message log. Copying the role names captures exactly the sequence I need without keeping the user’s words or the tool output in my diagnostic log.

## Reproduce it locally

I used Node.js 26.15.0 and pnpm 11.28.5. Check out the [tested revision](https://github.com/GitHub-qixi/my-harness/commit/3f601d9e9577768dfac57b19f74e749faa5afab4) in a fresh directory. After installing the dependencies, the example runs offline without a key.

```sh
git clone https://github.com/GitHub-qixi/my-harness.git
cd my-harness
git checkout --detach 3f601d9e9577768dfac57b19f74e749faa5afab4
pnpm install --frozen-lockfile --ignore-scripts
```

Save this as `trace.mts` in the repository root and run `node trace.mts`. The Chinese prompt asks for the current time.

```ts
import assert from "node:assert/strict"
import { createAgent } from "./packages/core/agent-loop/src/index.ts"
import type { Message } from "./packages/core/session/src/index.ts"
import { createSystemPrompt } from "./packages/core/system-prompt/src/index.ts"
import { createToolRegistry } from "./packages/core/tools/src/index.ts"
import { createMockLlm } from "./packages/llm/llm/src/index.ts"
import { registerNowTool } from "./packages/tool-now/src/index.ts"

const tools = createToolRegistry()
registerNowTool(tools)
const mock = createMockLlm()
const seen: string[][] = []
const refs: ReadonlyArray<Message>[] = []
const agent = createAgent({
  async complete(system, messages, schemas) {
    // Compare a live reference with a snapshot of the roles at call time.
    refs.push(messages)
    seen.push(messages.map(m => m.role))
    return mock.complete(system, messages, schemas)
  },
}, tools, createSystemPrompt())

const answer = await agent.followup("现在几点？")
const log = agent.session.messages
assert.deepEqual(seen, [["user"], ["user", "assistant", "tool"]])
assert.deepEqual(log.map(m => m.role), ["user", "assistant", "tool", "assistant"])
const call = log[1]?.toolCalls?.[0]
const result = log[2]
assert.ok(call && result && result.content)
assert.equal(call.name, "now")
assert.equal(result.toolCallId, call.id)
assert.equal(answer, "现在是 " + result.content)
assert.equal(refs[0], refs[1])
console.log("snapshots", seen.map(m => m.length))
console.log("references", refs.map(m => m.length))
```

```text
snapshots [ 1, 3 ]
references [ 4, 4 ]
```

The mock always requests the clock for this question. Send `你好` (“hello”) to the same agent and it replies immediately. That third request sees the four earlier messages plus the greeting. A real model may keep asking for tools. This revision of the minimal loop has no turn limit. In the [route agent’s model mode](https://github.com/GitHub-qixi/lgx-route-agent/blob/v0.3.0/src/lgx_route_agent/model.py), I set limits of six rounds and eight model tool requests and [check the proposed stops](places.en.md) before planning.
