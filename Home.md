<p align="center"><img src="https://raw.githubusercontent.com/rye0x/menuki/main/docs/images/icon-no-outline.png" width="112" alt="Menuki bunny app icon"></p>

<h1 align="center">Menuki</h1>

<p align="center"><b>Your AI plan limits, right in your Mac's menu bar.</b><br>
See how much of Claude Code and Codex (ChatGPT) you've used, across all your accounts, at a glance.</p>

<p align="center"><a href="https://menuki.app">menuki.app</a> · <a href="https://github.com/rye0x/menuki/releases/latest">Download</a> · <a href="https://github.com/rye0x/menuki/issues">Report a problem</a></p>

<p align="center"><img src="https://raw.githubusercontent.com/rye0x/menuki/main/docs/images/menuki-demo.png" width="680" alt="Menuki in the menu bar: clicking it opens a panel with each account's limits, and hovering an account's 7-day row shows its tokens, models and estimated cost"></p>

## Why Menuki

If you use Claude Code or Codex, you usually find out you've hit a limit when a request fails in the middle of something. With more than one account (a personal plan, a work plan, a team one) it gets worse: each has its own 5-hour session and weekly cap, and none of them warn you before you run out.

Menuki puts every account's usage next to the clock, so you can see which one still has room before you start.

## What it does

- **See your limits at a glance.** Session and weekly usage for every account, each with its own letter and color.
- **Know when they reset.** Click for every limit and the exact time it resets, including Claude's per-model limits.
- **See your week.** Hover an account for 7 days of tokens, your most used model and an estimated cost.
- **Get a heads-up.** A notification near the limit, when it runs out and when it refills, with a little "minuuukii!" call by default.
- **Make it yours.** Eleven menu bar styles, six color themes, light or dark.
- **Stay up to date.** Menuki tells you when a new version is out.

More on each in [[Using Menuki]].

## Quick start

1. **Download** `Menuki.dmg` from [menuki.app](https://menuki.app) and drag Menuki to Applications.
2. **Open it once with Open Anyway.** It isn't signed with an Apple developer certificate yet, so macOS asks the first time. Steps in [[Installation]].
3. **Sign in to your tools** if you haven't: `claude` then `/login`, or `codex login`. Menuki finds every login on your Mac by itself.

Have a personal and a work account? See [[Setting up accounts]].

## Works with

| Tool | Status |
| --- | --- |
| Claude Code | Supported: session, weekly and per-model limits, 7-day stats with estimated cost |
| Codex (ChatGPT) | Supported: session and weekly limits, 7-day token stats |
| Gemini CLI, Cursor | Investigating ([#17](https://github.com/rye0x/menuki/issues/17)) |
| Grok, Antigravity, others | Requested ([#18](https://github.com/rye0x/menuki/issues/18)) |

Needs macOS 14 or later on an Apple silicon Mac. Windows and Linux are on the [[Roadmap]].

## Private by design

Your logins, usage and history stay on your Mac. Menuki only talks to the AI services you add, and to GitHub once a day to check for updates (you can turn that off). No account, no server, no tracking. Details in [[Privacy]].

## Find your way around

| Get started | Help | Project |
| --- | --- | --- |
| [[Installation]] | [[Troubleshooting]] | [[Privacy]] |
| [[Setting up accounts]] | [[FAQ]] | [[Roadmap]] |
| [[Using Menuki]] | [[Uninstalling]] | [[Contributing]] |
| [[Recommended setup]] | | |

## Support Menuki

Menuki is free and open source, made in spare time. If it saves you from a surprise rate limit, you can [buy me a coffee](https://buymeacoffee.com/rye0x), star the repo, or tell a friend.
