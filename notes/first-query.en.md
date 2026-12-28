# Why did closing one bridge take 15 seconds?

[Profile](../README.en.md) · [Try the map](https://github-qixi.github.io/lgx-route-studio/?lang=en) · [中文](https://github.com/GitHub-qixi/lgx-route-studio/blob/v0.3.0/docs/first-query.md)

On the first load, the map had already drawn a blue line from South Station to the Art Museum. I tapped Sun Bridge to close it. The map kept showing the old route for almost 15 seconds on a simulated slow connection.

The initial example came from a recorded MCP session. The first edit had to fetch a 1.37 MB compressed WebAssembly binary before the Go planner could calculate a new walk. In one trace that download alone took 13.95 seconds.

## Count the possible walks first

Qichuan has 16 places and three bridges. Each bridge is either open or closed. For either walking policy, that’s a small set of queries.

```text
16 starts × 16 destinations × 8 bridge states × 2 policies = 4,096
```

I ran the [Go engine during the build](https://github.com/GitHub-qixi/lgx-route-studio/blob/v0.3.0/scripts/precompute.mjs) and kept each answer as a sequence of edge numbers. An empty sequence means the walker is already there. A null entry means the destination is unreachable. A trip with a stop combines two lookups. If either leg is unreachable, the whole walk is unreachable.

The table and the place-search index compress to about 4.65 KB. [An exhaustive test](https://github.com/GitHub-qixi/lgx-route-studio/blob/v0.3.0/tests/index.test.ts) checks the 4,096 direct walks and 65,536 walks with a stop against the live engine. Closing an ordinary street still runs WebAssembly. You can also open **Trace** and click **Verify** to run the calculation again.

## What changed

I measured three cold starts per build on Windows with Chrome 159, a 375 × 812 viewport, 4× CPU throttling and a local server that delays and paces each response. Times below are medians. The first row includes the browser driver's click and the wait for the new distance.

| Measurement | [v0.2.0](https://github.com/GitHub-qixi/lgx-route-studio/tree/v0.2.0) | [v0.3.0](https://github.com/GitHub-qixi/lgx-route-studio/tree/v0.3.0) |
| --- | ---: | ---: |
| First tap to 1,465 m | 14,801 ms | 113 ms |
| Largest Contentful Paint | 1,852 ms | 1,936 ms |
| Main JavaScript, gzip estimate | 111.90 KB | 118.06 KB |

The first edit became faster. The main bundle grew by about 6 KB, and median LCP increased by 84 ms. The LCP ranges overlap. Three runs tell me little about the experience on other people's phones.

This approach works because the map is tiny. Every new independently closable bridge doubles the number of states. The [build script](https://github.com/GitHub-qixi/lgx-route-studio/blob/v0.3.0/scripts/precompute.mjs) limits the number of places, bridges and compressed bytes.

[Run the experiment](https://github.com/GitHub-qixi/lgx-route-studio/blob/v0.3.0/scripts/measure.mjs) · [Inspect the detour](https://github-qixi.github.io/lgx-route-studio/?lang=en#from=station&to=museum&mode=free&closed=sun-bridge) · [Why the extra 300 meters?](walking.en.md)
