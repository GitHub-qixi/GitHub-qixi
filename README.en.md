## Hi, I’m qixi

I build **AI agents and full-stack tools**. I’ve always wanted to make a map, so I drew a fictional city called Qichuan.

“Take me from the park to the museum without stairs.” There’s a park on each bank. Which one are you starting from?

**[Pick a park](https://github-qixi.github.io/lgx-route-studio/?lang=en#ask)** · [Replay](https://github-qixi.github.io/lgx-route-studio/?lang=en#trace) · [中文](README.md)

<p><a href="https://github-qixi.github.io/lgx-route-studio/?lang=en#ask">
  <picture>
    <source media="(max-width: 659px), (min-width: 768px) and (max-width: 959px)" srcset="./assets/parks-mobile-en.svg">
    <img src="./assets/parks-en.svg" width="100%" alt="Two step-free walks to the Art Museum. From Willow Park, cross the river and walk 755 m. From River Park, stay on the east bank and walk 680 m.">
  </picture>
</a></p>

### How the walk comes together

- The [**Python agent**](https://github.com/GitHub-qixi/lgx-route-agent) checks your choice before comparing walks. [24 test cases](https://github.com/GitHub-qixi/lgx-route-agent/blob/main/evals/walks.json)
- The [**Go MCP server**](https://github.com/GitHub-qixi/lgx-route-mcp) shares its planner with the browser through WebAssembly. [Close a bridge](https://github-qixi.github.io/lgx-route-studio/?lang=en#from=station&to=museum&mode=free&closed=sun-bridge)
- The [**TypeScript map**](https://github.com/GitHub-qixi/lgx-route-studio) draws streets in React. A local Hono server stores [favorites](https://github.com/GitHub-qixi/lgx-route-studio/blob/main/server/store.ts) in SQLite.

I also work on [my-harness](https://github.com/GitHub-qixi/my-harness), a terminal agent, [skills for reading code](https://github.com/GitHub-qixi/myself-skills) and a [DSH plugin](https://github.com/GitHub-qixi/Allin-dsh-finance-console) that lets you preview a finance task before sending it to an assistant.

### Engineering notes

- [Why does one walk need five tool calls?](notes/replay.en.md)
- [One tool call, two model requests](notes/agent-loop.en.md)
- [Why did tapping a park close a bridge?](https://github.com/GitHub-qixi/lgx-route-studio/blob/main/docs/map-labels.md#why-did-tapping-a-park-close-a-bridge)

[All notes](notes/README.en.md) · [All repositories](https://github.com/GitHub-qixi?tab=repositories) · [Email me](mailto:3535680189@qq.com)
