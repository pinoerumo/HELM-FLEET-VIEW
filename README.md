# HELM-FLEET-VIEW

**See what your Codex and Claude Code agents are doing, side by side.** Follow a task from the agent that started it to the worker still running it, without switching between terminals.

**MH Studio · Linux x86_64 · Free release coming soon** · [日本語](README.ja.md)

![ORRERY view with two groups of agents and a live roster](images/ORRERY.png)

*ORRERY · The UI agent is waiting while its CSS worker is still running. All screenshots use synthetic activity.*

If you’d like to help fund development, you can buy MH Studio a coffee. Tips are optional and won’t be required to download or use the app.

<a href="https://ko-fi.com/pinoerumo"><img src="https://storage.ko-fi.com/cdn/kofi2.png" height="40" alt="Buy MH Studio a coffee on Ko-fi"></a>

## Availability

MH Studio is preparing a free Linux release. Downloads are not available yet. The installer (.deb) and portable archive will be linked here when ready.

Designed for Ubuntu 24.04 on x86_64 with X11 or XWayland. Use Codex, Claude Code or both. The viewer requires no separate account or API key.

## Follow the work

- **Who is waiting?** Select a session to isolate its graph. Choose an agent to see its recent activity. Press **0** to show all sessions.
- **Which task used the tokens?** Press **S**, open **TOKENS**, then select an agent and a task. Compare processed tokens with cache reads. Points are estimates, not a bill.
- **Want one central hub?** Turn on **HELM** under **Settings → Sources**. This changes the view, not how your agents run.

![Token usage by agent with processed tokens and cache reads](images/tokens.png)

## Choose a view

Open **Settings → Design** to switch between ORRERY, RELIEF and Deep. Press **M** to pause animation without interrupting monitoring.

| RELIEF · Follow the connections | Deep · Click the central ring to zoom in |
| --- | --- |
| ![RELIEF](images/RELIEF.png) | ![Deep](images/Deep.png) |

English, Japanese, Simplified Chinese, Traditional Chinese and Korean are available under **Settings → General**.

## What stays on your machine

The viewer reads local session records in `~/.codex/sessions` and `~/.claude/projects` by default. It does not upload those records or send commands to your agents. Session names and task descriptions may be sensitive. Press **A** for anonymous mode and check the screen before sharing. This changes the display only, not the original logs or diagnostic output.

HELM-FLEET-VIEW is an independent project, not an official OpenAI or Anthropic product.
