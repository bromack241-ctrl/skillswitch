# SkillSwitch

**English** | [中文](README.md)

A Windows desktop app for managing **skills / plugins / MCP servers / subagents / slash commands** across several AI coding agents — see them in one place, toggle them, install new ones from GitHub, and remove them without fear. **Every config change is backed up first and can be rolled back.**

![screenshot](docs/assets/ui-preview.png)

## Why

If you use more than one AI coding agent (DSH, Claude Code, Codex, Antigravity Desktop…), you hit the same problems:

- Dozens of installed skills, all English folder names — **you can't tell what's what**
- Too scared to delete an unused one, because **you don't know what else references it**
- MCP servers and plugins live in `config.toml` / `cordis.patch.yml` / `mcp_config.json` — **one bad edit and the agent won't start**
- Installing an MCP from GitHub means reading its README, finding the launch command, and hand-writing a config block

SkillSwitch puts all of that behind one UI and makes config edits **undoable**.

## Features

### Skills

- Scans multiple agents × multiple skill roots (custom folders supported, such as Antigravity Desktop's `~/.gemini/config/skills` and `~/.agents/skills`)
- Enable / disable with one click (renames `SKILL.md`, never deletes content)
- Deletes go to the Recycle Bin
- Understands both `<name>/SKILL.md` and flat `<name>.md`

### MCP servers (Codex)

- **Inspect** what's installed in `~/.codex/config.toml`, with a plain-language description
- **Install** from a GitHub repo: reads the README, suggests `npx` / `uvx` / `docker` commands, **you confirm** before anything is written
- **Toggle** with one line (`enabled = true|false`)
- **Remove** exactly one section (including sub-sections like `.env`) — everything else stays byte-identical

### Plugins (Codex)

- Lists declared plugins and marketplaces with descriptions
- Enable / disable / remove declarations
- Declaring a new plugin requires its marketplace to already exist — otherwise it refuses and lists what's available

### Safety

| Mechanism | What it does |
|---|---|
| Backup before every write | Stored in `%APPDATA%\SkillSwitch\backups\` (`<tool>__<filename>` naming), last 20 kept |
| One-click rollback | Restores to the mapped target file; **backs up the current file first**, so a rollback is itself reversible |
| Section-scoped & atomic writes | Never touches unrelated content; validates TOML before writing and replaces via atomic temp-file rename |
| Refuse when unsure | Unknown marketplace, illegal name, duplicate section/key — refused, never guessed |
| Loopback-only + local token | Strictly binds to loopback only (non-loopback `host` is normalized back to `127.0.0.1`), requires `%APPDATA%\SkillSwitch\token.txt`, and validates Host against DNS rebinding |
| Reversible skill actions | Toggling only renames `SKILL.md`; deleting moves items to the Windows Recycle Bin instead of permanent removal |

## Install

Download `SkillSwitch.exe` from [Releases](https://github.com/bromack241-ctrl/skillswitch/releases) and run it. No installer, no dependencies.

> The binary is currently unsigned, so Windows SmartScreen may warn about an unknown publisher. The full source is in this repository — audit it or build it yourself.

## Build from source

Requires Node.js 22+:

```bash
pnpm install          # or npm install
node build/build.mjs  # produces dist/SkillSwitch.exe
```

Pipeline: bundle `src/server.js` with the inlined UI into a SEA blob → inject with `postject` → embed icon and version info with `resedit` → flip the PE subsystem from CUI to GUI so no console window appears.

For development:

```bash
node src/server.js
```

## Supported agents

| Agent | Skills | MCP | Plugins |
|---|---|---|---|
| Codex | ✅ (`~/.codex/skills`, `~/.agents/skills`) | ✅ full | ✅ full |
| DSH | ✅ (`~/.dsh/skills`, `~/.agents/skills`) | not yet | read-only |
| Claude Code | ✅ (`~/.claude/skills`) | read-only | — |
| WorkBuddy | ✅ (`~/.workbuddy/skills`, `~/.codebuddy/skills`) | — | — |
| Antigravity Desktop | Add `~/.gemini/config/skills` in Settings (`~/.agents/skills` already covered) | roadmap (see note below) | use native Desktop plugin toggle |

> **Note for Antigravity Desktop (Antigravity 2.0):** Antigravity manages `~/.gemini/config/config.json` atomically and supports live one-click plugin toggling in **Skills & Customizations** for bundles under `~/.gemini/config/plugins/<name>/` (enabling/disabling MCP servers, skills, and rules together with zero idle overhead). Avoid hand-editing `config.json`; use the native Desktop toggle for plugins.

## Roadmap

- [ ] Native Antigravity Desktop support (`~/.gemini/config/mcp_config.json` safe edits & `~/.gemini/config/plugins/` bundle inspection)
- [ ] DSH plugin / MCP install (requires a package manager — generate the command, don't run it)
- [x] Multi-agent backup rollback (backups are tagged by agent kind and mapped dynamically on restore)
- [ ] "Blast radius" preview before deleting a skill
- [ ] Highlighted diff before writing
- [ ] Code signing

## License

[Apache-2.0](LICENSE)

---

See [docs/CHANGELOG.md](docs/CHANGELOG.md) for version history.