# 从公园到公园，为什么要问两次？

[回到主页](../README.md) · [试试问路](https://github-qixi.github.io/lgx-route-studio/#ask) · [English](places.en.md)

在栖川输入“从公园到美术馆，避开台阶”，第一步要先弄清楚人在哪一岸。柳堤公园在西岸，滨江公园在东岸。从两个起点出发，连要不要过河都不同。

| 确认的起点 | 沿途经过 | 步行距离 |
| --- | --- | ---: |
| [柳堤公园](https://github-qixi.github.io/lgx-route-studio/#from=willow&to=museum&mode=free) | 柳堤桥、栖川大学 | 755 米 |
| [滨江公园](https://github-qixi.github.io/lgx-route-studio/#from=park&to=museum&mode=free) | 书店 | 680 米 |

如果按距离替用户选起点，就可能把站在西岸的人放到东岸。我的做法是让查找工具返回两个地点和它们的 ID。网页再补上河岸及附近地标，等用户选好。

## 缓存候选，分别确认

更有意思的输入是“从公园到公园”。起点选柳堤公园，终点依然可能是滨江公园。如果把首次回答直接记成“公园 = 柳堤公园”，第二次就会误报零米。

[Python Agent](https://github.com/GitHub-qixi/lgx-route-agent/blob/v0.3.0/src/lgx_route_agent/agent.py) 把一次规划内的查找结果存在字典里。“公园”始终对应两个候选。用户每次选择后，再用明确的 ID 查询并核对。下面是选择西岸出发、东岸到达时的五次工具调用。

| 次序 | 操作 | 返回 |
| ---: | --- | --- |
| 1 | 查「公园」 | `willow`、`park`，暂停并询问起点 |
| 2 | 核对 `willow` | 柳堤公园。终点复用第一步的候选，再问一次 |
| 3 | 核对 `park` | 滨江公园 |
| 4 | 求最短路线 | 890 米，36 级台阶 |
| 5 | 限定无台阶 | 1,080 米，多走 190 米 |

在[地图中查看这条路线](https://github-qixi.github.io/lgx-route-studio/#from=willow&to=park&mode=free)。两个地点都选柳堤公园时，返回零米也正确。

## 模型猜对了一个有效 ID，为什么还要拦？

问路时写 `Park`，可能指两岸的任一公园。直接把 `park` 交给[Go 查找工具](https://github.com/GitHub-qixi/lgx-route-mcp/blob/v0.2.1/docs/search.md)，却会精确命中滨江公园。一个合法的 ID 也可能选错岸。

对于本地能解析的句子，Python 会重新查找原文里的地名，核对模型给出的起点、终点和途经点。[一条工具循环测试](https://github.com/GitHub-qixi/lgx-route-agent/blob/v0.3.0/evals/model_loop.py)让模拟模型直接猜滨江公园。真实 MCP 服务收到了一次查找、零次算路。程序停下来等用户确认。超出本地句式的表达仍依赖模型理解。

## 复现一次

安装 [Go 工具](https://github.com/GitHub-qixi/lgx-route-mcp/tree/v0.2.1) 并把可执行目录加入 PATH 后，以下命令可重放上面的选择并输出地图链接。把 `--map-link` 换成 `--json` 可以核对五次调用。用 `-i` 替换两个 `--choose` 参数，可以亲自在终端回答。

```sh
uvx --from git+https://github.com/GitHub-qixi/lgx-route-agent@v0.3.0 lgx-route-agent "公园到公园，避开台阶" --choose willow --choose park --map-link
```

[浏览器版](https://github.com/GitHub-qixi/lgx-route-studio/blob/v0.4.0/src/question.ts)用异步生成器暂停和继续问路。输入被改写或对话框关闭时，旧查询不能再更新地图。网页根据 Go 生成的索引查找地名和路线，点击「复算」时再加载完整引擎。本机服务也能交给 Python 通过 MCP 再次核对。两条路径使用同一份虚构路网，以上例子都不需要模型密钥。

[查看 Python 回归案例](https://github.com/GitHub-qixi/lgx-route-agent/blob/v0.3.0/evals/walks.json) · [查看浏览器测试](https://github.com/GitHub-qixi/lgx-route-studio/blob/v0.4.0/e2e/ask.spec.ts) · [继续读算路笔记](walking.md)
