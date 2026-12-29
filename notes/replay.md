# 一条路线，为什么要调五次工具？

[回到主页](../README.md) · [打开回放](https://github-qixi.github.io/lgx-route-studio/#trace) · [English](replay.en.md)

在栖川问“公园到美术馆，避开台阶”，最近的公园离美术馆只有 680 米。可如果我站在河对岸的柳堤公园，直接推荐这条路，起点就错了。

所以我把选择权留给问路的人。[这份记录](https://github.com/GitHub-qixi/lgx-route-agent/blob/v0.4.0/examples/parks.json)选了柳堤公园。打开回放，展开第二步，能看到一个很短的查询词 `willow`。

## 三次找地点

1. `search_places("公园")` 返回柳堤公园和滨江公园。程序停下来等人选，或者接收命令行里事先指定的选择。
2. 确认柳堤公园后，用它的 ID `willow` 再查一次。只有查询结果和刚才给出的候选一致，[Python 才会继续](https://github.com/GitHub-qixi/lgx-route-agent/blob/v0.4.0/src/lgx_route_agent/agent.py#L94-L110)。如果候选已变，就请人重选。
3. 查“美术馆”只得到一个结果，终点是 `museum`。

## 两次算路

[规划器](https://github.com/GitHub-qixi/lgx-route-agent/blob/v0.4.0/src/lgx_route_agent/agent.py#L112-L132)先求最短路线，再加上避开台阶的条件。两次结果都是 **755 米，0 级台阶**。这说明从这里出发，本来就不用绕行。

[把起点换成南站](https://github-qixi.github.io/lgx-route-studio/#from=station&to=museum&mode=free)，差异就出现了。最短路线是 1,140 米，走石阶桥。避开 36 级台阶要走 1,440 米。[再封闭晴川桥](https://github-qixi.github.io/lgx-route-studio/#from=station&to=museum&mode=free&closed=sun-bridge)，就要走 1,465 米。

## 自己核对

在线回放使用已保存的 MCP 记录。点「复算」，浏览器会用 Go WebAssembly 重新查询。想看新产生的调用，按[安装说明](https://github.com/GitHub-qixi/lgx-route-agent/blob/v0.4.0/docs/guide.md)准备好命令行工具，在一个没有 `walk.json` 的目录运行。

```sh
lgx-route-agent "公园到美术馆，避开台阶" --choose willow --trace --output walk.json
```

把文件导入[地图](https://github-qixi.github.io/lgx-route-studio/)的「调用记录」。再做一次小实验，在副本里把第一次查询的 `"query": "公园"` 改成 `"query": "钟楼"`，保留原结果。里程仍然对得上，地图却会拒绝导入。因为[导入时还会重查地名](https://github.com/GitHub-qixi/lgx-route-studio/blob/v0.5.1/src/client.ts#L135-L159)，检查当时的选择是否有依据。

[继续读 · 起点和终点都叫公园怎么办？](places.md) · [全部笔记](README.md)
