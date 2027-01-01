# Emre Dönmez

I’m a software engineering student working on database performance, backend systems and applied machine learning.

[Portfolio](https://emreedonmez.com/) · [CV in English and Turkish](https://emreedonmez.com/resume/) · [LinkedIn](https://www.linkedin.com/in/emreedonmez/)

[![QueryLens latest release](https://img.shields.io/github/v/release/emreedonmez/querylens?label=QueryLens&labelColor=162c43&color=137669)](https://github.com/emreedonmez/querylens/releases/latest)
[![QueryLens checks on main](https://img.shields.io/github/actions/workflow/status/emreedonmez/querylens/checks.yml?branch=main&label=QueryLens%20CI&labelColor=162c43)](https://github.com/emreedonmez/querylens/actions/workflows/checks.yml)
[![HydroScope checks on main](https://img.shields.io/github/actions/workflow/status/emreedonmez/hydroscope/ci.yml?branch=main&label=HydroScope&labelColor=162c43)](https://github.com/emreedonmez/hydroscope/actions/workflows/ci.yml)
[![TaskFlow API checks on main](https://img.shields.io/github/actions/workflow/status/emreedonmez/taskflow-api/ci.yml?branch=main&label=TaskFlow%20API&labelColor=162c43)](https://github.com/emreedonmez/taskflow-api/actions/workflows/ci.yml)
[![NovaStore Android releases including demos](https://img.shields.io/github/v/release/emreedonmez/novastore-mobile?include_prereleases&label=NovaStore&labelColor=162c43&color=385f98)](https://github.com/emreedonmez/novastore-mobile/releases)

## Selected projects

**[QueryLens](https://github.com/emreedonmez/querylens)** · TypeScript, SQLite, PostgreSQL, WebAssembly<br>
How many warm reads pay for a new index? In one recorded run on 50,000 orders, changing the share of customer lookups changed the estimate from 18 to 68 reads. Both estimates use the same SQLite measurements and exclude writes.

[![Estimated index payback for 80% customer lookups is 18 reads. At 20% it takes 68 reads.](assets/index-payback.svg)](https://emreedonmez.github.io/querylens/?view=lab&mix=20)

[Try 80%](https://emreedonmez.github.io/querylens/?view=lab&mix=80) · [Try 20%](https://emreedonmez.github.io/querylens/?view=lab&mix=20) · [Run PostgreSQL](https://emreedonmez.github.io/querylens/?view=postgres) · [Read the experiment](https://github.com/emreedonmez/querylens/blob/main/docs/case-study/README.md) · [First contributions](https://github.com/emreedonmez/querylens/issues?q=is%3Aissue+is%3Aopen+label%3A%22good+first+issue%22)

**[HydroScope](https://github.com/emreedonmez/hydroscope)** · Python, scikit-learn, FastAPI, React  
Which cycles should get another sensor reading? On a retrospective replay of 284 hydraulic cycles, ranking by uncertainty yielded 13 more correct component predictions than regular spacing at the same cost. Valve predictions lost four correct calls.<br>
[Compare equal budgets](https://emreedonmez.github.io/hydroscope/?study=budget#benchmarks) · [Replay a recorded case](https://emreedonmez.github.io/hydroscope/#replay) · [Read the limitations](https://github.com/emreedonmez/hydroscope/blob/main/docs/LIMITATIONS.md)

**[TaskFlow Teams](https://github.com/emreedonmez/taskflow-api)** · React, Node.js, SQLite, Cloudflare Workers<br>
Try a shared board in two browsers. Each team has its own database. A card move and its history are saved together, and a stale edit cannot overwrite a teammate’s work. Demo boards expire after seven days.<br>
[Create a demo board](https://taskflow-teams.e-emreedonmez.workers.dev/?lang=en) · [Local workspace](https://emreedonmez.github.io/taskflow-workspace/) · [Team API](https://github.com/emreedonmez/taskflow-api/blob/main/docs/teams.md) · [Integration tests](https://github.com/emreedonmez/taskflow-api/blob/main/tests/integration/teams.test.js)

## Open source

Two pull requests I submitted to [PGlite](https://github.com/electric-sql/pglite) cover different parts of live queries.

- [Selecting and aliasing an incremental query key](https://github.com/electric-sql/pglite/pull/1354) shows how the result columns determine which key to use.
- [Caching notification triggers after commit](https://github.com/electric-sql/pglite/pull/1355) addresses what happens when setup rolls back.

## On the web

- [Pikopy](https://pikopy.app/) helps Turkish speakers learn Python with short lessons and an in-browser code editor. [Why each Python run starts fresh](https://github.com/emreedonmez/emreedonmez/blob/main/projects/pikopy.md)
- [İpucum](https://ipucum.com/) brings friends together in real-time multiplayer game rooms. [What survives a reconnect](https://github.com/emreedonmez/emreedonmez/blob/main/projects/ipucum.md)
- [My 3D portfolio](https://emreedonmez.com/) is an interactive room built with Three.js. [View the source](https://github.com/emreedonmez/BMO-portfolio)
