## Jacob Stephens

I build **[thirdshift](https://github.com/JacobStephens2/thirdshift)**, an open-source software factory written in Rust. It turns GitHub issues into reviewed pull requests. I use it to ship changes to the reservations and payments platform my team runs at **Educational Travel Adventures**, where I’m Head of Engineering.

[stephens.page](https://stephens.page/) · [Portfolio](https://stephens.page/portfolio.html) · [Resume](https://stephens.page/resume/) · [Writing](https://stephens.page/blog/) · [LinkedIn](https://www.linkedin.com/in/jacob-c-stephens) · [Contact](https://stephens.page/contact.html)

### Building and testing thirdshift

[thirdshift](https://thirdshift.app/) supports [seven coding agent CLIs](https://github.com/JacobStephens2/thirdshift/blob/main/docs/guide.md#harness-model-and-effort) and runs independent tasks in parallel across Git worktrees. It checks each change against the issue and repository standards, watches CI, and preserves work after a failure. [Scheduled fleet checks](https://github.com/JacobStephens2/thirdshift/releases/tag/v0.51.0) can retry failed jobs and flag decisions for a human.

I replay past issues and reviews to decide how the system should work.

- **Should separate agents plan, write tests, and implement each change?** Across [30 paired trials](https://stephens.page/blog/one-mind-to-build-one-blind-mind-to-break/), the single-session workflow opened pull requests for **27 of 27 distinct issues**. The split workflow opened PRs for **19 of 27**.
- **When does a second reviewer help?** In [183 replayed code reviews](https://stephens.page/blog/fresh-eyes-beat-a-second-family/paper/), the clearest benefit came after the whole feature was assembled. A fresh session of the same model found missed bugs in **19 of 30 features**.

### Production engineering

I lead a two-person team at ETA and work on the application, database, and Linux fleet.

- Cut passenger manifest load time from **5–7 seconds to about 1 second** and SQL statements from **2,650 to 183** per request, with byte-identical HTML.
- Used 27 days of database measurements to choose three indexes that eliminated **about 80% of measured query time**.
- Built Docker sandboxes where managers can propose changes with coding agents. Engineering has merged **30+ pull requests** from marketing alone.
- Set up Prometheus, Grafana, and Alertmanager across **14 hosts** to monitor replication, uptime, TLS expiry, and host health.

[ETA platform case study](https://stephens.page/blog/one-engineer-platform-production-systems/) · [Architecture decisions](https://adr.stephens.page/) · [infrastructure-patterns](https://github.com/JacobStephens2/infrastructure-patterns)

### Open-source tools

| Project | What it does |
| --- | --- |
| [vaulted-agent](https://github.com/JacobStephens2/vaulted-agent) | Launches coding agents with credentials from a vault. Each agent’s manifest lists the secret references it needs, so access changes show up in code review. [Rust CLI](https://vaultedagent.com/) |
| [voice-agent-scheduling](https://github.com/JacobStephens2/voice-agent-scheduling) | Books Google Calendar appointments by phone. If the audio cuts out during [readback](https://github.com/JacobStephens2/voice-agent-scheduling/pull/130), the agent must repeat the details before accepting confirmation. |
| [skills](https://github.com/JacobStephens2/skills) | Reusable agent instructions for research, narrated explainers, and transcripts. The [research workflow](https://github.com/JacobStephens2/skills/tree/main/skills/anti-sycophancy-research) looks for failed replications and asks an independent agent to challenge the conclusion. |
| [muxboard](https://github.com/JacobStephens2/muxboard) | A [Python dashboard](https://muxboard.dev/) for finding and attaching to tmux sessions across a fleet, with authentication, connection limits, and a documented threat model. |

### Product engineering

**[Chart35](https://chart35.com/creighton/)** is a fertility charting app for the Creighton Model, with paying subscribers and more than 200 accounts. In December 2026, over 100 of them synced a chart within 30 days. It works offline on the web, iOS, Android, Mac and Windows, and encrypts synced charts on the device before upload. Couples can share one chart without sharing a password. TypeScript, Swift and Kotlin versions of the charting rules all pass the same tests. [Architecture](https://github.com/JacobStephens2/chart35-showcase) · [Case study](https://stephens.page/blog/a-privacy-first-fertility-chart-encrypted-on-your-device/)

**[Nightloch](https://nightloch.com/)** is accountability software for someone who has chosen to stop looking at pornography. Filters and screenshot apps can be stepped around, so it tells the person’s partners when that happens: Tor or hidden windows on a Mac, or any app installed or removed on an Android phone. It never saves or sends a picture of the screen. I compared six commercial products, and none documents detecting Tor or hidden windows on a Mac. Built with Swift, Kotlin and Cloudflare Workers. [Code](https://github.com/JacobStephens2/nightloch) · [Why it only reports](https://github.com/JacobStephens2/nightloch/blob/main/docs/adr/0001-report-only-silence-is-a-report.md)

**[Codex: Card-Time Strategy](https://codex.stephens.page/)** is my unofficial browser adaptation of David Sirlin’s game. One rules engine powers offline solo play and online duels. While you choose cards for your deck, your opponent can start their turn. Once you commit, the game replays the moves you missed.

- **[Game catalog](https://games.stephens.page/)** · Try [Copper Vale](https://games.stephens.page/copper-vale/), a 100-second duel over a power grid, or govern Philadelphia in [The Public City](https://publiccity.stephens.page/). The [catalog repo](https://github.com/JacobStephens2/games) includes shared TypeScript tools for seeded simulations and [scripted playtests](https://github.com/JacobStephens2/games/blob/main/research/2026-12-16-game-openings.md).
- **[Drome](https://github.com/JacobStephens2/drome)** · My sister used this [SwiftUI app](https://drome.day/) throughout her 75-day challenge. Her day often ended after midnight, so I built a configurable day boundary into the Rust rules engine.

<details>
<summary>More products and games</summary>

- **[Copper Vale](https://github.com/JacobStephens2/copper-vale)** · Send two crews to restore power to towns. A postgame chart compares both sides’ income second by second.
- **[The Public City](https://github.com/JacobStephens2/the-public-city)** · A historical simulation of Philadelphia. District petitions put the city budget and public trust in tension.
- **[Thereish](https://github.com/JacobStephens2/thereish)** · A couch word game in Elixir and Phoenix LiveView. A language model grades the answers and the game engine enforces the rules. [Play](https://thereish.app/game) · [Write-up](https://stephens.page/blog/the-machine-grades-it-never-rules/)
- **[Wire Report](https://wire.stephens.page/)** · Real-time tactics on OpenStreetMap terrain. A deterministic TypeScript simulation powers solo play, replays, and [live 1v1](https://wire.stephens.page/play/) over WebSockets.
- **[Cascade](https://github.com/JacobStephens2/cascade)** · A waterfall sound player with [one Rust core](https://cascade.stephens.page/architecture/) and [six platform clients](https://cascade.stephens.page/apps/).
- **[Sotto for Android](https://github.com/JacobStephens2/sotto-android)** · On-device narration in Kotlin. The local build has no `INTERNET` permission. Shared test vectors keep its text pipeline aligned with the [Python service](https://github.com/JacobStephens2/sotto).
- **[Quadrille](https://github.com/JacobStephens2/quadrille)** · Local-first Flutter workout tracker with SQLite, optional sync, and a reusable [countdown ring](https://github.com/JacobStephens2/countdown-ring).
- **[Clave](https://github.com/JacobStephens2/clave)** · [Cooperative salsa card game](https://clave.dance/) with a TypeScript rules engine and server-authoritative rooms.

</details>

### Upstream contributions

**[Patzer](https://github.com/SikamikanikoBG/patzer)** shipped nine of my pull requests across four releases. I fixed [truncated Gemini game reviews](https://github.com/SikamikanikoBG/patzer/releases/tag/v7.22.0), added [configurable hints and cost tracking for the AI coach](https://github.com/SikamikanikoBG/patzer/releases/tag/v7.23.0), tracked [OpenRouter billing](https://github.com/SikamikanikoBG/patzer/releases/tag/v7.24.0), and made it possible to [compare an in-game hint with the postgame analysis](https://github.com/SikamikanikoBG/patzer/releases/tag/v7.28.0).

<details>
<summary>More upstream work and published libraries</summary>

- **obsidian-remote-ssh** · Added [per-profile access to hidden folders](https://github.com/JacobStephens2/obsidian-remote-ssh/commit/55faf3fa0929d016f86b4323fbac8b655bc07cb8), including agent worktrees, in [v1.1.8](https://github.com/JacobStephens2/obsidian-remote-ssh/commit/ab4458fa855bf677503f784826846c9e64f72cbe).
- **flintmark** · Contributed a [Catppuccin theme](https://github.com/quboliu/flintmark/pull/9) and fixes for [keyboard focus](https://github.com/quboliu/flintmark/pull/12), [workspace rescans](https://github.com/quboliu/flintmark/issues/13), [saving pending edits](https://github.com/quboliu/flintmark/pull/22), and [indexing under sustained filesystem activity](https://github.com/quboliu/flintmark/pull/28).
- **php-mysql-replication** · Fixed [MySQL 8.4 authentication](https://github.com/krowinski/php-mysql-replication/pull/148) for binlog readers.
- **Herdr / Muse** · Reported and verified a workaround for a [stale working-state bug](https://github.com/herdrdev/herdr/issues/3951) fixed in Muse Code 1.2.1.

I publish each library in TypeScript and Go with shared test fixtures.

| Library | TypeScript | Go |
| --- | --- | --- |
| HMAC webhook verification | [webhook-verify](https://github.com/JacobStephens2/webhook-verify) · [npm](https://www.npmjs.com/package/@stephenspage/webhook-verify) | [webhook-verify-go](https://github.com/JacobStephens2/webhook-verify-go) |
| AES-256-GCM encryption envelopes | [webcrypto-envelope](https://github.com/JacobStephens2/webcrypto-envelope) · [npm](https://www.npmjs.com/package/@stephenspage/webcrypto-envelope) | [webcrypto-envelope-go](https://github.com/JacobStephens2/webcrypto-envelope-go) |

</details>
