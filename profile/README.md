<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/laneforge-dev/laneforge/main/docs/assets/laneforge-logo-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/laneforge-dev/laneforge/main/docs/assets/laneforge-logo-light.svg">
    <img src="https://raw.githubusercontent.com/laneforge-dev/laneforge/main/docs/assets/laneforge-logo-light.svg" alt="Laneforge" width="440">
  </picture>
</p>

<p align="center"><sub>OPEN SOURCE &nbsp;/&nbsp; LOCAL ONLY &nbsp;/&nbsp; EARLY ACCESS</sub></p>

<h3 align="center">Parallel agents, without terminal chaos.</h3>

<p align="center">
  Five agents in five terminals doesn't scale. Lanes do.<br>
  We build a local cockpit for Claude Code and Codex where every task gets its own lane:<br>
  an isolated Git branch and worktree, visible in one window.
</p>

<p align="center">
  <a href="https://laneforge.dev"><b>laneforge.dev</b></a> &nbsp;·&nbsp;
  <a href="https://github.com/laneforge-dev/laneforge">The app</a> &nbsp;·&nbsp;
  <a href="https://github.com/laneforge-dev/laneforge/blob/main/CONTRIBUTING.md">Contribute</a> &nbsp;·&nbsp;
  <a href="mailto:info@laneforge.dev">info@laneforge.dev</a>
</p>

<div align="center">

| License | Platform | Agents | Data |
|:---:|:---:|:---:|:---:|
| Apache-2.0 | macOS · Windows soon | Claude Code + Codex | Stays on your machine |

</div>

<br>

## Three lanes, one workshop

<sub>LANE 1 &nbsp;/&nbsp; THE SYSTEM</sub>

### [laneforge-design](https://github.com/laneforge-dev/laneforge-design)

The foundation the app and the website build on. Tokens, fonts and brand assets live here and nowhere else. Colours are used by role, never by hue, so all nine palettes keep the same meaning. No glows, no gradients, and the accent stays scarce.

<sub>Plain CSS · light-dark() tokens · guideline checker in CI</sub>

<br>

<sub>LANE 2 &nbsp;/&nbsp; THE APP</sub>

### [laneforge](https://github.com/laneforge-dev/laneforge)

Every Claude Code and Codex session across your repositories, in one window. Anything waiting on you rises to the top; Conflict Radar warns when two lanes touch the same files; cost tracking shows what each lane spent.

<a href="https://github.com/laneforge-dev/laneforge">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/cockpit-dark.png">
    <source media="(prefers-color-scheme: light)" srcset="assets/cockpit-light.png">
    <img src="assets/cockpit-light.png" alt="Laneforge cockpit: parallel Claude Code and Codex sessions grouped by repository, with waiting approvals at the top" width="100%">
  </picture>
</a>

<p align="center"><sub>Laneforge / Cockpit &nbsp;·&nbsp; Tauri 2 · React · .NET 10 · SQLite</sub></p>

<br>

<sub>LANE 3 &nbsp;/&nbsp; THE FRONT DOOR</sub>

### [laneforge-website](https://github.com/laneforge-dev/laneforge-website)

The source of [laneforge.dev](https://laneforge.dev). A static site built on the same tokens as the app, so both feel like one product.

<a href="https://laneforge.dev">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/website-dark.png">
    <source media="(prefers-color-scheme: light)" srcset="assets/website-light.png">
    <img src="assets/website-light.png" alt="The laneforge.dev homepage: One local cockpit for Claude Code and Codex" width="100%">
  </picture>
</a>

<p align="center"><sub>Laneforge / Website &nbsp;·&nbsp; Astro · Tailwind v4 · Cloudflare</sub></p>

<br>

<p align="center"><sub>Free to use, inspect, modify, and contribute to. Built in the open, one lane at a time.</sub></p>
