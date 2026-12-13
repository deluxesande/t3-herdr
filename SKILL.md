---
name: t3-herdr
description: Coordinate coding agents in Herdr Desktop from T3 Code across agent CLIs and providers. Use when the user asks to start, message, steer, show, or hand work off to Herdr agents, or asks why they are missing from the Herdr window.
---

# T3 Code and Herdr Desktop

When the user delegates work to agents in Herdr, those agents own implementation and verification. T3 handles dispatch, visibility, and status. Include commit, push, and PR ownership in the brief when the user or repository workflow calls for them. Avoid duplicate edits or builds in T3. Pass any project-specific constraints from the user or repository into the brief.

## Find and show the project

1. Use `herdr-app ls` for the window, space, tab, and pane layout and `hc ls` / `hc get <terminal>` for live terminal state and working directory. Use `hc` (Herdr Core) from T3 Code without `HERDR_ENV`. Consult `hc --skill` and `herdr-app --skill` for syntax. T3 delegation, the legacy `herdr` CLI, and a T3 thread are separate from these desktop agents.
2. Reuse the project's existing tab. If the window socket refuses the connection, check `hc ls` before doing anything to the agents. The core may still be running. If the user requested visible desktop agents, open Herdr using a launch method that survives the T3 command ending. On Linux with a graphical user systemd session, use a transient user service such as `systemd-run --user --collect --unit=t3-herdr-desktop "$(command -v herdr-app)"` when the window is closed and the unit name is free. Do not restart the core to restore the window.
3. Select the existing project space with `herdr-app do space.select --id <space-id>`, or use `herdr-app do agent.focus --terminal <terminal>` to reveal the exact tab. Recheck `herdr-app ls` for the active space/tab and the agents' panes. Use terminal state plus placement before telling the user the agents are visible. If the GUI is unavailable, report whether the agents are still running in the core.

## Dispatch and coordinate

- Honor the requested agent CLI, provider, and model per agent. Use an existing matching project session or a configured Herdr launcher or template if its settings match. When no agent is named, prefer the project's established choice or the user's configured default. If a requested choice is unavailable, report the blocker and get the user's choice before substituting. Use each CLI's interactive launch syntax and Herdr's documented integration flags, such as `--no-daemon` for Codex.
- For a new agent, use `hc get` and `hc read` to verify a free shell is at its prompt before starting the chosen CLI. If no shell is free, split the existing tab next to a verified project pane with `herdr-app do pane.split --direction right --pane <pane-id>`, then verify and use the new shell. Create a new tab only if requested or if the project has no tab to reuse. Desktop layout commands use pane IDs and `hc` uses terminal IDs.
- Verify the agent is ready before sending the first brief. For agents with Herdr status reporting, use `hc send --if idle <terminal> '<task>'`. For agents without it, verify a ready, empty agent prompt with `hc read` before using plain `hc send`. Check the send result and use `hc get` or `hc read` to confirm receipt. Use `hc send --if working` to deliberately steer a reporting agent when the user requests a change. Avoid force-sending through blocked prompts.
- For multiple agents, give one the lead. Define ownership to avoid overlapping edits and assign integration and reporting to the lead. Give the agents each other's terminal IDs so they can coordinate directly through `hc` even when they use different CLIs. Authorize further workers only when the user asks for agent-led orchestration or additional workers.
- When asked to wait for results, use `hc wait` for agents that report status or agree on an explicit completion report for agents that do not. Read the completed report with `hc read`. Report the active project tab, agent roles, and observed status. For completed implementation, verify the reported checks and any required commit or PR before reporting completion. Leave the agents' panes open unless asked to close them.
