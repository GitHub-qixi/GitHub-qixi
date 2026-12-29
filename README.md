## 你好，我是 qixi

我做 **AI Agent 和全栈开发**。一直想写自己的地图软件，就画了一座虚构的小城「栖川」。

「从公园到美术馆，避开台阶。」河两岸各有一座公园，你从哪座出发？

**[选公园](https://github-qixi.github.io/lgx-route-studio/#ask)** · [五步回放](https://github-qixi.github.io/lgx-route-studio/#trace) · [English](README.en.md)

<p><a href="https://github-qixi.github.io/lgx-route-studio/#ask">
  <picture>
    <source media="(max-width: 659px), (min-width: 768px) and (max-width: 959px)" srcset="./assets/parks-mobile.svg">
    <img src="./assets/parks.svg" width="100%" alt="到美术馆的两条无台阶路线。从西岸柳堤公园过桥走 755 米，从东岸滨江公园走 680 米。">
  </picture>
</a></p>

### 一次问路背后的代码

- [**Python Agent**](https://github.com/GitHub-qixi/lgx-route-agent) 先确认起点，再比较路线。[24 个用例](https://github.com/GitHub-qixi/lgx-route-agent/blob/main/evals/walks.json)
- [**Go MCP 服务**](https://github.com/GitHub-qixi/lgx-route-mcp) 算步行路线，浏览器用 WebAssembly 复算。[封桥绕行](https://github-qixi.github.io/lgx-route-studio/#from=station&to=museum&mode=free&closed=sun-bridge)
- [**TypeScript 地图**](https://github.com/GitHub-qixi/lgx-route-studio) 用 React 绘图，Hono 和 SQLite 保存路线。[跟一次请求](https://github-qixi.github.io/myself-skills/#debug)

用 [my-harness](https://github.com/GitHub-qixi/my-harness) 可以离线跑一次 Agent 循环。我也在维护[源码学习技能](https://github.com/GitHub-qixi/myself-skills)和[财税工作台插件](https://github.com/GitHub-qixi/Allin-dsh-finance-console)。

### 开发笔记

- [一条路线，为什么要调五次工具？](notes/replay.md)
- [一次工具调用，两轮模型请求](notes/agent-loop.md)
- [点的是公园，为什么关了桥？](https://github.com/GitHub-qixi/lgx-route-studio/blob/main/docs/map-labels.md)

[全部笔记](notes/README.md) · [全部仓库](https://github.com/GitHub-qixi?tab=repositories) · [邮件联系](mailto:3535680189@qq.com)
