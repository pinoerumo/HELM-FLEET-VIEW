# HELM-FLEET-VIEW

**See what your Codex and Claude Code agents are doing, side by side.** Follow a task from the agent that started it to the worker still running it, without switching between terminals.

**MH Studio · Windows · macOS · Linux · Free** · [日本語](README.ja.md)

![ORRERY view with two groups of agents and a live roster](images/ORRERY.png)

*ORRERY · The UI agent is waiting while its CSS worker is still running. All screenshots use synthetic activity.*

If you’d like to help fund development, you can buy MH Studio a coffee. Tips are optional and aren’t required to download or use the app.

<a href="https://ko-fi.com/pinoerumo"><img src="https://storage.ko-fi.com/cdn/kofi2.png" height="40" alt="Buy MH Studio a coffee on Ko-fi"></a>

## Download · v1.0.0

| Platform | Download | Getting started |
| --- | --- | --- |
| Windows x64 | [Portable ZIP](https://github.com/pinoerumo/HELM-FLEET-VIEW/releases/download/v1.0.0/HELM-FLEET-VIEW-1.0.0-Windows-x64.zip) | Extract the entire ZIP and run `FleetView.exe`. |
| macOS 11+ · Apple silicon & Intel | [Universal ZIP](https://github.com/pinoerumo/HELM-FLEET-VIEW/releases/download/v1.0.0/HELM-FLEET-VIEW-1.0.0-macOS-universal.zip) | Extract the ZIP and open `HELM-FLEET-VIEW.app`. |
| Ubuntu x86_64 | [Installer (.deb)](https://github.com/pinoerumo/HELM-FLEET-VIEW/releases/download/v1.0.0/helm-fleet-view_1.0.0_amd64.deb) | Install the package and launch **HELM-FLEET-VIEW** from the app menu. |
| Linux x86_64 | [Portable archive (.tar.gz)](https://github.com/pinoerumo/HELM-FLEET-VIEW/releases/download/v1.0.0/HELM-FLEET-VIEW-1.0.0-Linux-x86_64.tar.gz) | Extract the archive and run `FleetView/FleetView`. |

**Before you start**

- **Windows:** The executable is unsigned. We saw a warning during download, but not at launch. Windows sessions are detected automatically; WSL sessions are not.
- **Mac:** This build is not Developer ID signed or notarized by Apple. On an M1 Mac running macOS 13.2, we saw a warning on first launch. Intel is included but has not been tested on hardware.
- **Linux:** For Ubuntu 24.04 with X11 or XWayland. Other distributions may need additional libraries.

Use Codex, Claude Code or both. No separate account or API key is required for the viewer. GitHub’s automatic **Source code** archives contain the project page, not the application.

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
