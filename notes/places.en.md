# Why ask twice for a walk from “the park” to “the park”?

[Profile](../README.en.md) · [Try the question](https://github-qixi.github.io/lgx-route-studio/#ask) · [中文](places.md)

In fictional Qichuan, the word `公园` means “park” and matches two places on opposite riverbanks. Starting from [Willow Park](https://github-qixi.github.io/lgx-route-studio/#from=willow&to=museum&mode=free), the walk to the art museum crosses a bridge and takes 755 m. From [River Park](https://github-qixi.github.io/lgx-route-studio/#from=park&to=museum&mode=free), it passes the bookshop and takes 680 m. Choosing the shorter walk automatically could put the walker on the wrong side of the river.

## Cache candidates and confirm each endpoint

Consider the request `公园到公园`, or “park to park”. If the first answer replaced the cached search result with a single place, the second search would silently reuse the same park. Every such trip would have a distance of zero.

The [Python agent](https://github.com/GitHub-qixi/lgx-route-agent/blob/v0.2.0/src/lgx_route_agent/agent.py) caches the list of candidates for a single trip. It asks a separate question for each ambiguous field and verifies each answer by ID. Here are the calls for a crossing from west to east.

| Tool input | Result |
| --- | --- |
| Search `公园` | `willow` and `park`. Ask which park the walk starts from. |
| Look up `willow` | Willow Park. Reuse the two candidates to ask about the destination. |
| Look up `park` | River Park. |
| Plan the shortest walk | 890 m, 36 steps. |
| Exclude stairs | 1,080 m, an extra 190 m. |

[See the crossing](https://github-qixi.github.io/lgx-route-studio/#from=willow&to=park&mode=free). Selecting Willow Park twice still gives the correct zero-length trip.

## Replay the choices

Install the [Go tools](https://github.com/GitHub-qixi/lgx-route-mcp/tree/v0.2.0) and put their binary directory on PATH. Replace the two `--choose` options with `-i` to pick the parks interactively.

```sh
uvx --from git+https://github.com/GitHub-qixi/lgx-route-agent@v0.2.0 lgx-route-agent "公园到公园，避开台阶" --choose willow --choose park --json
```

The [web version](https://github.com/GitHub-qixi/lgx-route-studio/blob/v0.2.0/src/question.ts) suspends an async generator while it waits for a choice. Editing the question or closing the dialog invalidates the old generator. The public demo uses Go WebAssembly locally. The optional Node server can repeat the lookups in Python over MCP.

[Python scenarios](https://github.com/GitHub-qixi/lgx-route-agent/blob/v0.2.0/evals/walks.json) · [Browser tests](https://github.com/GitHub-qixi/lgx-route-studio/blob/v0.2.0/e2e/ask.spec.ts) · [The 300 m detour](walking.en.md)
