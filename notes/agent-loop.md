# 一次工具调用，两轮模型请求

[回到主页](../README.md) · [my-harness](https://github.com/GitHub-qixi/my-harness) · [English](agent-loop.en.md)

向 Agent 问一次「现在几点？」，`now` 只执行了一次。把模型收到的历史直接存进数组，等回答结束再看，却发现两轮都有四条消息，连第一轮都带着最后的答案。

我在 [my-harness 的循环](https://github.com/GitHub-qixi/my-harness/blob/3f601d9e9577768dfac57b19f74e749faa5afab4/packages/core/agent-loop/src/index.ts#L17-L46)里换成[自带的模拟模型](https://github.com/GitHub-qixi/my-harness/blob/3f601d9e9577768dfac57b19f74e749faa5afab4/packages/llm/llm/src/index.ts#L19-L33)，保留真实的[时间工具](https://github.com/GitHub-qixi/my-harness/blob/3f601d9e9577768dfac57b19f74e749faa5afab4/packages/tool-now/src/index.ts#L11-L18)，按请求发出的瞬间记录角色。整个例子不用密钥。

| 观察时机 | 会话中已有的消息 | 接下来发生什么 |
| --- | --- | --- |
| 第一次调用模型 | `user` | 模型要求调用 `now`。 |
| 第二次调用模型 | `user → assistant → tool` | 模型读到时间，返回一句话。 |
| `followup` 返回 | `user → assistant → tool → assistant` | 最后一条是交给调用方的答案。 |

中间的 `assistant` 保存工具名、参数和调用 ID。下一条 `tool` 用 `toolCallId` 指回这次调用，因此可以检查回答到底用了哪次工具结果。系统提示词每轮重新组装，单独传给模型，不占这四个位置。

## 那两份四条消息的记录从哪里来？

[Session.append](https://github.com/GitHub-qixi/my-harness/blob/3f601d9e9577768dfac57b19f74e749faa5afab4/packages/core/session/src/index.ts#L25-L32) 一直往同一个数组追加。类型上的 `readonly` 约束模型适配器的写入行为，持有这个数组的会话仍然可以继续追加。直接记录 `messages`，两次拿到的引用都指向结束时的那四条消息。这里关心的是请求顺序，所以每次只复制角色名，也省去了记录用户原文和工具返回值。

## 本地复现

实测用 Node.js 26.15.0 和 pnpm 11.28.5。在新目录检出[这次实验的提交](https://github.com/GitHub-qixi/my-harness/commit/3f601d9e9577768dfac57b19f74e749faa5afab4)。安装依赖后，下面的例子可以断网运行。

```sh
git clone https://github.com/GitHub-qixi/my-harness.git
cd my-harness
git checkout --detach 3f601d9e9577768dfac57b19f74e749faa5afab4
pnpm install --frozen-lockfile --ignore-scripts
```

在仓库根目录将这段代码保存为 `trace.mts`，执行 `node trace.mts`。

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
    // 对照实验。一个存数组引用，一个存当时的角色快照。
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

这两轮来自模拟模型对时间问题的固定处理。继续向同一个 Agent 发「你好」，它会直接回复，第三次请求能看到前四条消息和新问题。真实模型也可能反复要求调用工具。这个版本的最小循环没有轮次上限。在[路线 Agent 的模型模式](https://github.com/GitHub-qixi/lgx-route-agent/blob/v0.3.0/src/lgx_route_agent/model.py)里，我把上限设为 6 轮、8 次模型工具请求，并在算路前[核对模型选择的地点](places.md)。
