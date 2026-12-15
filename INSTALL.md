# Installing the DataLens skills

Each skill is a folder with a `SKILL.md`, written to the open
[Agent Skills standard](https://agentskills.io). "Installing" one means putting that folder where
your agent looks for skills. Any of the paths below work — pick one.

## Any agent — the `skills` CLI (recommended)

The community [`skills`](https://www.npmjs.com/package/skills) CLI installs into whichever agent you
use — Claude Code, Codex, OpenCode, and more — detecting it automatically:

```bash
npx skills add datalens-tech/datalens-skills --skill datalens
npx skills add datalens-tech/datalens-skills --skill datalens-platform
npx skills add datalens-tech/datalens-skills --skill datalens-html-pages
npx skills add datalens-tech/datalens-skills --skill datalens-onprem-install
npx skills add datalens-tech/datalens-skills --skill datalens-sdk
npx skills add datalens-tech/datalens-skills --skill datalens-yc-rls-resolve
```

- `--agent '*'` — install into every agent you have (by default it targets the one it detects)
- `-g` — install globally (all projects) instead of just the current one
- `--copy` — copy the files instead of symlinking into the agent's directory
- `--list` — just list the skills in this repo without installing

## Codex — native plugin

Add this repository as a marketplace and install the plugin:

```bash
codex plugin marketplace add datalens-tech/datalens-skills
codex plugin add datalens-skills@datalens
```

This repository-root plugin layout requires Codex CLI 0.142.0 or newer. Check with
`codex --version`; upgrade with `codex update` when available, or with the package manager used to
install Codex.

Start a new Codex session afterward so it discovers the installed skills. Every skill under
`skills/` is included and namespaced by the plugin, e.g. `datalens-skills:datalens-sdk`.

## Claude Code — native plugin

If you prefer the built-in flow, this repo is also a Claude Code plugin marketplace:

```
/plugin marketplace add datalens-tech/datalens-skills
/plugin install datalens-skills@datalens
```

Every skill under `skills/` is included and namespaced by the plugin, e.g.
`datalens-skills:datalens-sdk`.

## Manual — copy the folder

For a specific version, download `datalens-skills-YYYY.MM.N.tar.gz` from
[GitHub Releases](https://github.com/datalens-tech/datalens-skills/releases). Extract it and
copy the folders you need from `skills/` into the appropriate directory below.

| Tool | Single project | Personal (all projects) |
|------|----------------|-------------------------|
| Claude Code | `.claude/skills/` | `~/.claude/skills/` |
| Codex | `.agents/skills/` | `~/.agents/skills/` |
| OpenCode | `.opencode/skills/` | `~/.config/opencode/skills/` |

From the extracted release directory, install the SDK skill and its companion skill for Claude Code.

```bash
mkdir -p ~/.claude/skills/
cp -R skills/datalens skills/datalens-sdk ~/.claude/skills/
```

To install the latest skills from `main`, clone the repository.

```bash
mkdir -p ~/.claude/skills/
git clone https://github.com/datalens-tech/datalens-skills
cp -R datalens-skills/skills/datalens ~/.claude/skills/
cp -R datalens-skills/skills/datalens-platform ~/.claude/skills/
cp -R datalens-skills/skills/datalens-html-pages ~/.claude/skills/
cp -R datalens-skills/skills/datalens-onprem-install ~/.claude/skills/
cp -R datalens-skills/skills/datalens-sdk ~/.claude/skills/
cp -R datalens-skills/skills/datalens-yc-rls-resolve ~/.claude/skills/
```

Copy only the skill or skills you need; `~/.claude/skills/` can be replaced with any other supported
directory from the table above.

Two things make this simpler than the table suggests:

- **`.agents/skills/` is vendor-neutral** — both Codex and OpenCode read it, so one folder there
  covers both. Codex scans `.agents/skills` from your working directory up to the repo root, and
  globally at `~/.agents/skills/`.
- **OpenCode also reads `.claude/skills/` and `.agents/skills/`** (per-project and under `~/`), so
  it rarely needs its own directory.

Restart your agent afterward so it re-scans skills.

## Verify it loaded

The selected skill should show up in your agent's list of available skills — under its own name
when installed directly, and prefixed with `datalens-skills:` when installed through a native
plugin.

---

## Developing inside this repo (contributors)

You only need this if you clone the repo and open it *as your agent's workspace* to add or edit
skills. The canonical skills live in `skills/`, and each tool's project directory
(`.claude/skills`, `.agents/skills`, `.opencode/skills`) is a **committed symlink** to it, so all
three tools discover them while you work. If those symlinks didn't survive checkout — common on
Windows, or with `git config core.symlinks=false` — recreate them (the script copies the folder as
a fallback):

```bash
node scripts/install.mjs
```

This is a maintainer convenience only; consumers of the skills never need it.
