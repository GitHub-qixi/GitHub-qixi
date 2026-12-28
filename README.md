## 你好，我是 qixi

我做 **AI Agent 和全栈开发**。一直想写自己的地图软件，就画了一座叫「栖川」的小城，试着让 Agent 帮我绕开台阶。

**[打开地图](https://github-qixi.github.io/lgx-route-studio/)** · [问路](https://github-qixi.github.io/lgx-route-studio/#ask) · [封桥绕行](https://github-qixi.github.io/lgx-route-studio/#from=station&to=museum&mode=free&closed=sun-bridge) · [English](README.en.md)

<p><a href="https://github-qixi.github.io/lgx-route-studio/">
  <picture>
    <source media="(max-width: 659px), (min-width: 768px) and (max-width: 959px)" srcset="./assets/qichuan-mobile.svg">
    <img src="./assets/qichuan.svg" width="100%" alt="栖川示意图。南站到美术馆，走石阶桥 1,140 米，避开台阶要走 1,440 米，多走 300 米。">
  </picture>
</a></p>

- [**lgx-route-agent**](https://github.com/GitHub-qixi/lgx-route-agent) 用 **Python** 编排 MCP 工具，遇到同名地点先追问，再比较两条路线。
- [**lgx-route-mcp**](https://github.com/GitHub-qixi/lgx-route-mcp) 让 MCP 服务和浏览器共用一套 **Go** 算路引擎。
- [**lgx-route-studio**](https://github.com/GitHub-qixi/lgx-route-studio) 用 **TypeScript**、React 和 Hono 实现路线对比与调用回放。

地图之外，我在 [my-harness](https://github.com/GitHub-qixi/my-harness) 里实现 Agent 循环，也把读源码的方法整理成了 [项目学习 Skill](https://github.com/GitHub-qixi/myself-skills/blob/main/project-deep-dive/SKILL.md)。

### 开发笔记

- [一次工具调用，两轮模型请求](notes/agent-loop.md)
- [点的是公园，为什么关了桥？](https://github.com/GitHub-qixi/lgx-route-studio/blob/v0.4.1/docs/map-labels.md)
- [慢网下，封一座桥为什么要等近 15 秒？](https://github.com/GitHub-qixi/lgx-route-studio/blob/v0.3.0/docs/first-query.md)
- [从公园到公园，为什么要问两次？](notes/places.md)
- [避开 36 级台阶，为什么要多走 300 米？](notes/walking.md)

[邮件联系](mailto:3535680189@qq.com) · [全部仓库](https://github.com/GitHub-qixi?tab=repositories)
