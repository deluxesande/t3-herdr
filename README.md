![T3 Code × Herdr Desktop](assets/t3-herdr-banner.png)

# T3 Code and Herdr Desktop

An agent skill for coordinating visible coding agents in Herdr Desktop from T3 Code. Run Claude Code, Codex, Pi, or another installed interactive agent CLI side-by-side in one Herdr tab—each on its own provider or model—while T3 Code handles dispatch, layout visibility, and status.

The skill uses `herdr-app` to show and split the project tab and Herdr Core's `hc` to launch, message, and monitor agents. It verifies idle prompts before sending tasks, keeps implementation with the assigned agents, and recovers closed Herdr windows without interrupting running `hc` sessions.

## Install

Requires T3 Code, Herdr Desktop (`herdr-app` and `hc` on your `PATH`), and the agent CLIs you want to use.

### Quick install (Skills CLI)

Use your preferred package runner (`npx`, `bunx`, `pnpm dlx`, etc.):

```sh
# npm
npx skills add deluxesande/t3-herdr

# bun
bunx skills add deluxesande/t3-herdr

# pnpm
pnpm dlx skills add deluxesande/t3-herdr
```

Append `-g` to install globally across supported harnesses (for example, `npx skills add deluxesande/t3-herdr -g` or `bunx skills add deluxesande/t3-herdr -g`).

### Manual install (Codex)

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

---

<sub>Banner marks: T3 Code icon from T3 Code; Herdr ram mark adapted from [Herdr](https://github.com/herdrdev/herdr) (Apache-2.0).</sub>
