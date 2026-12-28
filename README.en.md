## Hi, I’m qixi

I build **AI agents and full-stack tools**. I’ve always wanted to make a map, so I drew a city called Qichuan. How much farther would I have to walk to avoid 36 steps? I built a route planner to find out.

**[Map](https://github-qixi.github.io/lgx-route-studio/?lang=en)** · [Ask](https://github-qixi.github.io/lgx-route-studio/?lang=en#ask) · [Close a bridge](https://github-qixi.github.io/lgx-route-studio/?lang=en#from=station&to=museum&mode=free&closed=sun-bridge) · [中文](README.md)

<p><a href="https://github-qixi.github.io/lgx-route-studio/?lang=en">
  <picture>
    <source media="(max-width: 659px), (min-width: 768px) and (max-width: 959px)" srcset="./assets/qichuan-mobile-en.svg">
    <img src="./assets/qichuan-en.svg" width="100%" alt="In fictional Qichuan, the shortest walk is 1,140 m and the step-free route is 1,440 m. The detour adds 300 m.">
  </picture>
</a></p>

- [**lgx-route-agent**](https://github.com/GitHub-qixi/lgx-route-agent) uses **Python** to clarify ambiguous place names before comparing two walks with MCP tools.
- [**lgx-route-mcp**](https://github.com/GitHub-qixi/lgx-route-mcp) runs the same **Go** planner in an MCP server and a browser via WebAssembly.
- [**lgx-route-studio**](https://github.com/GitHub-qixi/lgx-route-studio) is a **TypeScript** app for comparing walks and inspecting tool calls, built with React, Hono and SQLite.

I’m also building [my-harness](https://github.com/GitHub-qixi/my-harness) to explore the agent loop and turning my approach to reading source code into a [project walkthrough skill](https://github.com/GitHub-qixi/myself-skills/blob/main/project-deep-dive/SKILL.md).

### Engineering notes

- [One tool call, two model requests](notes/agent-loop.en.md)
- [Why did tapping a park close a bridge?](https://github.com/GitHub-qixi/lgx-route-studio/blob/v0.4.1/docs/map-labels.md#why-did-tapping-a-park-close-a-bridge)
- [Why did closing one bridge take 15 seconds?](notes/first-query.en.md)
- [Why ask twice for a walk from “the park” to “the park”?](notes/places.en.md)
- [Why avoiding 36 steps adds 300 meters](notes/walking.en.md)

[Email me](mailto:3535680189@qq.com) · [All repositories](https://github.com/GitHub-qixi?tab=repositories)
