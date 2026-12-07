# codex-config

Portable config for [Codex CLI](https://github.com/openai/codex), copied into `~/.codex/`.

## Files

| File | Purpose | Installed as |
| --- | --- | --- |
| `AGENTS.md` | Global instructions for every session: the Ambient memory block plus primary-only orchestration rules | `~/.codex/AGENTS.md` |
| `config.toml` | Essentials merged into the live config: `multi_agent` on and the `reviewer` agent registration | merged into `~/.codex/config.toml` |
| `agents/worker.toml`, `agents/scout.toml` | Standalone implementation and read-only research roles | `~/.codex/agents/` |
| `agents/reviewer.toml` | `reviewer` agent: an independent, read-only code reviewer with the same brief as the other agents' reviewers | `~/.codex/agents/reviewer.toml` |
| `scripts/merge_config.mjs` | Deep-merges `config.toml` into `~/.codex/config.toml` and backs up the live file first; needs `npm install` in this folder | not installed |

Nothing is linked. `install.sh` (Git Bash, macOS, Linux) and `install.ps1` (PowerShell) copy the
files and back up anything they replace as `*.bak.<timestamp>`; re-run the installer after editing.
Codex owns `~/.codex/config.toml` and rewrites it itself, so that one file is merged key by key
rather than copied; keys it holds that are not listed here are left alone, so a key this repo stops
setting has to be removed from the live file by hand.

## New machine

Run `./install.sh` or `./install.ps1`. Both need Node.js for the TOML merge.

## Orchestration and roles

The primary agent coordinates rather than implementing: it delegates edits, commands and tests to
`worker`, uses `scout` for read-only research, and has `reviewer` check non-trivial diffs.
The primary-only rule does not apply to delegated workers: they implement and validate directly.
There is no fixed pipeline or requirement to manufacture parallel tasks.

`worker` and `scout` use the documented [standalone custom agent format](https://developers.openai.com/codex/multi-agent/):
Codex discovers `~/.codex/agents/*.toml` files with `name`, `description` and
`developer_instructions`. They inherit the session model, provider, permissions and MCP servers;
no additional config registration, feature flags or permission settings are introduced here.
The existing reviewer registration and config settings are retained.

`scout` researches without writing or running side-effecting commands. `reviewer` reports
findings rather than fixing them. These role boundaries and the primary's delegation rule are
prompt instructions, not security boundaries, including when the session runs with `--yolo`.
The existing reviewer file's `sandbox_mode` setting is not a guarantee of an isolated read-only
boundary: current custom agents inherit the parent's permissions. If a custom agent name matches
a built-in one (such as `worker`), the custom agent wins.

The installers copy the entire repository `AGENTS.md`. If your live file contains personal
instructions, merge only the `## Orchestration` section in place of the old `## Review before done`
section, preserve the rest (including Ambient), and copy the role files into `~/.codex/agents/`.
Existing installations need no config merge for these new standalone roles; avoid rewriting live
settings or MCP configuration just to install them. Start a new Codex session to pick up the changes.

## Ambient memory

The shared `ambient` server runs `ambient mcp` and uses the running Ambient Desktop (Rune) app.

`AGENTS.md` carries the same "always check Ambient memory" block Ambient writes into this file
itself, with the same `ambient-memory:begin/end` markers, so Ambient keeps managing it. The
Ambient app also installs a Codex plugin that provides the same MCP server; if that plugin stays
enabled you may see the ambient server twice in `codex mcp list`, so disable one of the two routes.

## T3 Code MCP gateway

Configure shared MCP servers through T3 Code. [t3code-config](https://github.com/keejkrej/t3code-config)

Review existing entries with `codex mcp list`. To remove a duplicate, use `codex mcp remove <name>`.
