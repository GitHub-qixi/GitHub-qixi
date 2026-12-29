# Why does one walk need five tool calls?

[Profile](../README.en.md) · [Replay the walk](https://github-qixi.github.io/lgx-route-studio/?lang=en#trace) · [中文](replay.md)

“From the park to the museum, step-free.” One park is only 680 m away. Choosing it for someone standing in Willow Park would put them on the wrong bank of the river.

[The recorded walk](https://github.com/GitHub-qixi/lgx-route-agent/blob/v0.4.0/examples/parks.json) starts at Willow Park. Expand the second call in the replay and look for `willow`.

## Three place lookups

1. A search for `公园` (park) returns Willow Park and River Park. The agent waits for a choice or uses the ID supplied on the command line.
2. The agent looks up the selected ID, `willow`. [The Python code](https://github.com/GitHub-qixi/lgx-route-agent/blob/v0.4.0/src/lgx_route_agent/agent.py#L94-L110) requires the result to match the original candidate. If the candidate changed, it asks for a new choice.
3. The art museum has one match, `museum`.

## Two route calculations

[The planner](https://github.com/GitHub-qixi/lgx-route-agent/blob/v0.4.0/src/lgx_route_agent/agent.py#L112-L132) first finds the shortest walk, then excludes stairs. Both results say **755 m, 0 steps**. The shortest walk already avoids stairs.

[Start at South Station](https://github-qixi.github.io/lgx-route-studio/?lang=en#from=station&to=museum&mode=free) and the answers diverge. The shortest route takes 1,140 m and 36 steps. Avoiding the stairs takes 1,440 m. [Close Sun Bridge](https://github-qixi.github.io/lgx-route-studio/?lang=en#from=station&to=museum&mode=free&closed=sun-bridge) and the walk grows to 1,465 m.

## Check the record

The online replay shows a saved MCP session. Click **Verify** to repeat the lookups and calculations in Go WebAssembly. To record a new walk, [install the tools](https://github.com/GitHub-qixi/lgx-route-agent/blob/v0.4.0/README.en.md) and run this in a directory without an existing `walk.json`.

```sh
lgx-route-agent "公园到美术馆，避开台阶" --choose willow --lang en --trace --output walk.json
```

Import the file under **Trace** on [the map](https://github-qixi.github.io/lgx-route-studio/?lang=en). In a copy, change the first `"query": "公园"` to `"query": "钟楼"` (bell tower), leaving the results untouched. The distance still adds up. Import fails because [the app repeats the searches](https://github.com/GitHub-qixi/lgx-route-studio/blob/v0.5.1/src/client.ts#L135-L159) to check whether the choices were available.

[Next · When both ends of a walk are called “the park”](places.en.md) · [All notes](README.en.md)
