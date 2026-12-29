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
- Verify the agent is ready before sending the first brief. `hc send --if <idle|working>` types only when the status matches exactly. For an idle agent with Herdr status reporting, use `hc send --if idle <terminal> '<task>'`. An agent that finished a turn reports `done`, so `--if idle` refuses with `status_mismatch`; confirm an empty prompt with `hc read`, then use plain `hc send`. Do the same for agents without status reporting. Check the send result and use `hc get` or `hc read` to confirm receipt. Use `hc send --if working` to deliberately steer a working agent when the user requests a change. Avoid `--force` through blocked prompts.
- For multiple agents, give one the lead. Define ownership to avoid overlapping edits and assign integration and reporting to the lead. Give the agents each other's terminal IDs so they can coordinate directly through `hc` even when they use different CLIs. Authorize further workers only when the user asks for agent-led orchestration or additional workers. Reviewers can be read-only; tell them not to edit or commit in a shared checkout.
- Pin every commit review to a revision. Immediately before dispatch, including after restoring a window or any other delay, resolve the full base and head SHAs with `git rev-parse`. Put both in the brief and record them with the reviewer's terminal ID. Tell the reviewer to read only that revision, through `git diff <base> <head>` and `git show <head>:<path>` or a detached worktree at the head SHA, because working-tree files in a shared checkout may be newer. Have it include `REVIEWED: <base>..<head>` in its report.
- Agents may sit in a different git worktree than the project root. Run `git worktree list` and `hc get <terminal>`, then give the exact working directory and branch in the brief.
- To change a pi agent's model in place, run `hc interrupt <terminal>`, then `hc send <terminal> '/model <model-id>'` and `hc send <terminal> '/thinking <level>'`, then resend or continue the task. When the user states a cost goal, choose model and thinking level per agent.

## Wait and report

**Report back to T3.** Give the Herdr agent the originating T3 thread ID in the brief. Instruct it to use the T3 thread skill to send its completion report directly: `t3 thread send <thread-id> '<report>'`. A busy thread receives the report on its next turn; the send does not interrupt it. If T3 is unreachable from the agent's terminal, have it leave the report in the pane and collect it with `hc read`.

Start the report with `DONE:` or `BLOCKED:`. Include pushed commit IDs, the PR link, checks run, and any paid or external calls made, as applicable.

- Use `hc wait <terminal>` instead of sleeping and polling with `hc get` / `hc read`. It blocks inside one tool call and costs no T3 tokens while agents work. Use it whenever the user asks for progress on delegated work, not only when they say "wait". Run one wait per tool call, and set `--timeout` within the tool call's own time limit. `reason: timeout` is a check-in, so wait again. For agents without status reporting, wait for the explicit completion report.
- `hc wait` returns on any status change, not only completion. Before reporting, confirm with `hc get` / `hc read` and the repo (`git log origin/<branch>`, PR checks) that the work is finished and the reported checks, commit, or PR exist. For a review, compare the reported `REVIEWED:` SHAs with the ones you dispatched and the head SHA with the current branch head. If the SHAs are missing or don't match the dispatch, the reviewed revision is unconfirmed. If the branch has moved, the review covers only the older revision; dispatch a review of the new range before treating the branch as reviewed.
- Report the active project tab, agent roles, and observed status. Leave the agents' panes open unless asked to close them.
