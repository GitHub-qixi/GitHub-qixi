# 避开 36 级台阶，为什么要多走 300 米？

[回到主页](../README.md) · [打开栖川步行地图](https://github-qixi.github.io/lgx-route-studio/) · [English](walking.en.md)

我把南站和美术馆放在一条河的两岸，给它们之间画了三座桥。中间的石阶桥最近，但有 36 级台阶。提着行李时，我想知道绕道要多走多少路。

![南站到美术馆的两条路线](../assets/qichuan.svg)

## 只改一个条件，再算一次

第一步是确认地点。输入“公园”时，`search_places` 会找到柳堤公园和滨江公园。两个地方隔着一条河。程序在这里停下来[请用户选择](places.md)，以免从错误的起点算出一条看似合理的路线。

地点确定后，[Python Agent](https://github.com/GitHub-qixi/lgx-route-agent/blob/v0.3.0/src/lgx_route_agent/agent.py) 调用两次 `plan_route`。两次使用同一张图、同一个途经点和同一组封路条件，只改变 `stepFree`。

| 路段 | 最短路线 | 避开台阶 |
| --- | --- | --- |
| 共同起步 | 花园路 260 米 | 花园路 260 米 |
| 第二段 | 河西步道 240 米 | 晴川桥 500 米 |
| 第三段 | 石阶桥 240 米 | 梧桐路 380 米 |
| 到达美术馆 | 银杏大道 400 米 | 画廊街 300 米 |
| **全程** | **1,140 米** | **1,440 米** |

两条路线共用的 260 米可以抵消。剩下的三段路分别为 880 米和 1,180 米，相差 **300 米**。打开[原始记录](https://github.com/GitHub-qixi/lgx-route-agent/blob/v0.3.0/examples/station.json)可核对四次 MCP 调用。

## 为什么直接排除台阶

给台阶增加一个固定的距离惩罚，会留下一个问题。只要绕行足够远，算法仍可能选中含台阶的边。[Go 算路器](https://github.com/GitHub-qixi/lgx-route-mcp/blob/v0.2.1/routing/plan.go) 在遍历邻接边时直接跳过封闭路段和明确禁止的台阶，再在剩余图中找最短路。

试试这两个边界情况。

- [封闭晴川桥](https://github-qixi.github.io/lgx-route-studio/#from=station&to=museum&mode=free&closed=sun-bridge)后，无台阶路线走北边的柳堤桥，全程 1,465 米，还要多走 25 米。
- [改去观景台](https://github-qixi.github.io/lgx-route-studio/#from=station&to=deck&mode=free)时，两条入口都有台阶。工具返回 `found: false`，页面保留用户的选择，并说明没有符合条件的路线。

## 怎么验证地图画的是同一条路

[Go 测试](https://github.com/GitHub-qixi/lgx-route-mcp/blob/v0.2.1/routing/plan_test.go)用 Floyd–Warshall 独立计算各点之间的距离，与实际使用的 Dijkstra 算法核对。16 个起点 × 16 个终点 × 8 种封桥组合 × 2 种台阶策略，共 4,096 组。每条可达路线还要逐段检查起终点、方向、距离和台阶总数。

[TypeScript 客户端](https://github.com/GitHub-qixi/lgx-route-studio/blob/v0.4.0/src/domain.ts)导入记录时先确认每一段路都接得上，再核对地名、路线和距离。首次画面来自实测 MCP 记录。常用路线由 Go 在构建时预先计算，封桥后就能直接在浏览器里查到结果。打开「调用记录」，点击「复算」，还可以用 WebAssembly 实时跑一遍。

我把两版的测试方法、首次封桥耗时和首页体积变化记在了[慢网实验](https://github.com/GitHub-qixi/lgx-route-studio/blob/v0.3.0/docs/first-query.md)里。

栖川是虚构路网。这里只验证是否包含台阶，真实出行还要考虑坡度、路宽、电梯状态等信息。
