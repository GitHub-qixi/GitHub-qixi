# Why avoiding 36 steps adds 300 meters

[Profile](../README.en.md) · [Interactive map](https://github-qixi.github.io/lgx-route-studio/) · [中文](walking.md)

I put South Station and the art museum on opposite banks of a fictional river. The shortest crossing has a staircase. How much extra distance would it take to avoid it?

![Two routes between South Station and the art museum](../assets/qichuan-en.svg)

## Two calls, one changed constraint

The [Python agent](https://github.com/GitHub-qixi/lgx-route-agent/blob/v0.2.0/src/lgx_route_agent/agent.py) resolves names before planning. For example, “公园” matches two parks on different banks. The agent [asks for clarification](places.en.md). Once it has unambiguous IDs, it calls `plan_route` twice with identical endpoints, waypoint and closures. Only `stepFree` changes.

| Segment distances in meters | Total | Stairs |
| --- | ---: | ---: |
| 260 + 240 + 240 + 400 | 1,140 m | 36 |
| 260 + 500 + 380 + 300 | 1,440 m | 0 |

Both walks start with the same 260 meters. The remaining sections total 880 and 1,180 meters. The difference is **300 meters**. You can inspect the [four MCP calls](https://github.com/GitHub-qixi/lgx-route-agent/blob/v0.1.0/examples/station.json).

## Hard constraints and failure cases

A fixed cost penalty can still lead a solver up the stairs when the detour is long enough. The [Go planner](https://github.com/GitHub-qixi/lgx-route-mcp/blob/v0.1.0/routing/plan.go) removes ineligible edges from consideration before relaxing distances.

- [Close the southern bridge](https://github-qixi.github.io/lgx-route-studio/#from=station&to=museum&mode=free&closed=sun-bridge) and the northern crossing raises the step-free distance to 1,465 meters.
- [Try the lookout](https://github-qixi.github.io/lgx-route-studio/#from=station&to=deck&mode=free). Both entrances have stairs. The result carries `found: false`, with no partial path and no automatic fallback.

## Cross-checking the path

The [test suite](https://github.com/GitHub-qixi/lgx-route-mcp/blob/v0.1.0/routing/plan_test.go) compares Dijkstra with an independent Floyd–Warshall implementation across 16 origins, 16 destinations, eight bridge closure combinations and two policies. That covers 4,096 cases. It also verifies direction, distance and stair counts along each returned path.

The [TypeScript viewer](https://github.com/GitHub-qixi/lgx-route-studio/blob/v0.3.0/src/domain.ts) checks each imported trace against the map. The opening trip comes from an MCP session. Go precomputes common routes at build time, so closing a bridge works even after losing connectivity. Open **调用记录** and click **复算** to check a trip against the live WebAssembly engine.

The [slow-network experiment](https://github.com/GitHub-qixi/lgx-route-studio/blob/v0.3.0/docs/first-query.md) records the cost of the first closure and the trade-off in the size of the initial JavaScript bundle.

Qichuan is fictional. Its step counts do not cover real-world slope, width or elevator availability.
