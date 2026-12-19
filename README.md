# HELM-FLEET-VIEW

**See what your Codex and Claude Code agents are doing, side by side.** Follow a task from the agent that started it to the worker still running it, without switching between terminals.

[Download for Linux · x86_64](https://github.com/pinoerumo/HELM-FLEET-VIEW/releases/latest) · [日本語](README.ja.md)

![ORRERY view with two groups of agents and a live roster](images/ORRERY.png)

*ORRERY · The UI agent is waiting while its CSS worker is still running. All screenshots use synthetic activity.*

## Get started

Free to use. No subscription, API key or separate account for the viewer. This is a binary distribution; the application source is private.

For Ubuntu 24.04 on x86_64 with X11 or XWayland. Choose **one** file under **Assets** on the [latest release](https://github.com/pinoerumo/HELM-FLEET-VIEW/releases/latest):

- **Desktop install — .deb** · Open the package with your installer. Launch **HELM-FLEET-VIEW** from the app menu.
- **Portable — FleetView-linux-x86_64.tar.gz** · Extract it and run **FleetView** inside the extracted folder. From a terminal:

```sh
tar -xzf FleetView-linux-x86_64.tar.gz
./FleetView/FleetView
```

The viewer detects local Codex or Claude Code sessions. Either works on its own. If the board is empty, start a task in your coding tool and press **F5** to rescan.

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
