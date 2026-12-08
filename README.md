# add-skill

Install skills from a local repository to Claude Code, Codex, or Kiro CLI.

## Install

```bash
# Symlink add-skill to ~/.local/bin
./add-skill --install
```

## Usage

```bash
add-skill <skills-repo-path> [options]
```

The source repository must have either a `.claude-plugin/marketplace.json` (preferred), a `skills/` directory containing skill subdirectories with `SKILL.md`, or a `SKILL.md` at the repo root.

### Basic

```bash
# List available skills
add-skill ~/my-skills-repo --list

# Install all skills (to ./.claude/skills)
add-skill ~/my-skills-repo

# Install specific skills
add-skill ~/my-skills-repo --skill my-skill --skill another-skill

# Install all skills, allowing replacement of a real file or directory
add-skill ~/my-skills-repo --force --all
```

### Target Agents

The destination is picked by two independent choices. An agent flag picks the agent: `--codex`, `--kiro`, or Claude Code when neither is given. `--global` picks the scope: without it, every agent installs into the current directory; with it, into that agent's user-level directory.

| Agent | *(no scope flag)* | `--global` |
|-------|-------------------|------------|
| Claude Code *(no agent flag)* | `./.claude/skills` | `~/.claude/skills` |
| `--codex` | `./.agents/skills` | `~/.agents/skills` |
| `--kiro` | `./.kiro/skills` | `~/.kiro/skills` |

`--codex` and `--kiro` cannot be given together; run once per agent.

```bash
# Claude Code (global)
add-skill ~/my-skills-repo --global --all

# Codex (project)
add-skill ~/my-skills-repo --codex --all

# Codex (global)
add-skill ~/my-skills-repo --codex --global --all

# Kiro (project)
add-skill ~/my-skills-repo --kiro --all

# Kiro (global)
add-skill ~/my-skills-repo --kiro --global --all
```

Codex searches project-level locations before global ones, but same-name skills are not merged or overridden — both can show up in the skill selector. For Kiro, project-level skills override global skills with the same name.

### What happens at the destination

Each skill is installed as a symlink pointing at the source repository, so an edit there is live in every project that installed from it, with no reinstall in between.

What `add-skill` does with whatever already sits at a skill's destination:

- A **symlink** is replaced. It is unlinked rather than followed, so whatever it pointed at is untouched.
- A **real file or directory** is refused, and the message says so. Pass `--force` to replace it. Since this version only ever creates symlinks, a real entry is not one it made — for example, your own file, or an install left by an older version that copied.

An install whose destination is, or contains, its own source is refused. A destination *inside* the source is not — a repository that is itself a skill can install into the `.claude/skills` within it.

Nothing prompts for confirmation — if a skill cannot be installed, `add-skill` reports the reason on stderr and exits non-zero without installing the rest.

### How much it prints

A successful install prints the two paths it works between, then one line naming every skill it linked:

```bash
$ add-skill ~/my-skills-repo
[INFO] Source: /path/to/my-skills-repo/skills
[INFO] Destination: /path/to/project/.claude/skills
[INFO] Symlinked 3 skills: alpha bravo charlie
```

The destination shown is the default, `$PWD/.claude/skills`, which is why it appears absolute. `SKILLS_INSTALL_PATH` overrides it and prints exactly as you set it.

When `--force` replaced something real, a fourth line names which skills it replaced:

```
[INFO] Replaced a real file or directory for: alpha
```

Two flags move off that default:

| Flag | Effect |
|------|--------|
| `--quiet`, `-q` | Print no progress. Warnings and errors still appear. |
| `--verbose`, `-v` | Print two lines per skill as it is linked, plus a closing block. |

`-v` is the verbose flag; the version is `--version` or `-V`.

Warnings and errors go to stderr at every level, so `--quiet` silences a run that works without hiding one that does not:

```bash
add-skill ~/my-skills-repo --quiet
```

Redirecting stdout is a separate lever, not a substitute for either half. `>/dev/null` drops the summary whether or not `--quiet` was passed, and it never drops the errors.

`--quiet` suppresses progress, not output you asked for: `--list` keeps its entries, losing only the header and the blank lines around them, and `--version` and `--help` print as they always do.

### Environment Variables

```bash
# Override the installation path
SKILLS_INSTALL_PATH=/custom/path add-skill ~/my-skills-repo

# Disable colored output
NO_COLOR=1 add-skill ~/my-skills-repo
```

[`NO_COLOR`](https://no-color.org) disables color when set to any non-empty value. Color is switched off per stream anyway when that stream is not a terminal, so a run whose output you redirect or pipe gets no escape sequences of `add-skill`'s own either way.

A skill whose directory name itself contains an escape byte is a separate matter, since the name is your data rather than this tool's formatting. The default level's summary shell-quotes a name holding whitespace or a control character, so such a name comes out escaped; every other name, and every name under `--verbose`, is printed as it is.

## Tests

```bash
./tests/smoke.sh
```

Builds a throwaway skills repository and installs from it, covering the successful path, the destination guard, and the failure path. Exits non-zero if any assertion fails. Set `ADD_SKILL` to test a different copy of the script.
