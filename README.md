## 你好，我是 qixi

我做 **AI Agent 和全栈开发**。一直想写自己的地图软件，于是画了一座叫「栖川」的小城，让 Agent 帮我选路。

**[打开步行地图](https://github-qixi.github.io/lgx-route-studio/)** · [模拟封桥](https://github-qixi.github.io/lgx-route-studio/#from=station&to=museum&mode=free&closed=sun-bridge) · [为什么多走 300 米？](notes/walking.md) · [English](README.en.md)

<a href="https://github-qixi.github.io/lgx-route-studio/">
  <picture>
    <source media="(max-width: 600px)" srcset="./assets/qichuan-mobile.svg">
    <img src="./assets/qichuan.svg" width="100%" alt="栖川示意图。南站到美术馆，走石阶桥 1,140 米，避开台阶要走 1,440 米，多走 300 米。">
  </picture>
</a>

- [**lgx-route-agent**](https://github.com/GitHub-qixi/lgx-route-agent) 用 **Python** 调用 MCP 工具，地名匹配多处时会先请用户确认。
- [**lgx-route-mcp**](https://github.com/GitHub-qixi/lgx-route-mcp) 让 MCP 服务和浏览器共用一套 **Go** 算路引擎。
- [**lgx-route-studio**](https://github.com/GitHub-qixi/lgx-route-studio) 用 **TypeScript**、React 和 Hono 实现路线对比与调用回放。

我也在写 [my-harness](https://github.com/GitHub-qixi/my-harness)，把会话、模型和工具调用拆开实现。我把读源码的方法整理成了 [项目学习 Skill](https://github.com/GitHub-qixi/myself-skills/tree/main/project-deep-dive)。

[邮件联系](mailto:3535680189@qq.com) · [全部仓库](https://github.com/GitHub-qixi?tab=repositories)
