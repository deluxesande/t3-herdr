# T3 Code and Herdr Desktop

An agent skill for coordinating visible coding agents in Herdr Desktop from T3 Code. Use Pi, Codex, Claude Code, or another installed interactive agent CLI. Each agent can use a different provider or model.

The skill uses `herdr-app` to show the right project tab and Herdr Core's `hc` to start, message, and check agents. It verifies that agents received their tasks and keeps implementation with the assigned agents.

## Install

Install T3 Code, Herdr Desktop with its `herdr-app` and `hc` commands on your PATH, and the agent CLIs you want to use. For a Codex harness, clone the skill into your personal skills directory:

```sh
skill_dir="${CODEX_HOME:-$HOME/.codex}/skills"
mkdir -p "$skill_dir"
git clone https://github.com/deluxesande/t3-herdr.git "$skill_dir/t3-herdr"
```

If you already have a local `t3-herdr` skill, compare it with this repository before replacing it. Start a fresh session to discover the installed skill. For other skill-compatible harnesses, install [SKILL.md](SKILL.md) according to your harness's instructions.

## Use

> Use $t3-herdr to start one Claude Code agent for implementation and one Codex agent for review in this project's existing Herdr tab. Keep both panes visible.

> Use $t3-herdr to find the Herdr agent already working on this project and report its status.

No provider is configured or installed by the skill. Use `hc --skill` and `herdr-app --skill` for the commands supported by your installed version.
