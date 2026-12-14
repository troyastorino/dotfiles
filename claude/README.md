# Claude Code config

The repo's `install.sh` installs this directory. It uses two mechanisms, because the two
files work differently.

| What | Where it goes | How |
|---|---|---|
| `output-styles/*.md` | `~/.claude/output-styles/` | Symlink, so `git pull` updates them |
| `rules/*.md` | `~/.claude/rules/` | Symlink, so `git pull` updates them |
| `settings.json` | `~/.claude/settings.json` | Merge, because Claude Code writes there too |
| `~/picnic/skills/*` (Mac only) | `~/.claude/skills/` | One symlink per skill, by `link-picnic-skills.sh` |
| `~/.claude/*` (Coder only) | `~/.claude-personal/`, `~/.claude-research/` | Symlinks, by `link-account-dirs.sh` |

- `output-styles/writing-rules.md` tells Claude how to write when it writes as itself. It
  pairs the structure rules of ASD-STE100 (Simplified Technical English) with Orwell's six
  rules. It does not cover ghostwriting.
- `rules/time-zone.md` says I'm on Pacific Time, that a Coder workspace clock runs on UTC,
  and how to tell from my calendar when I'm traveling. A short fact like this works as a
  rules file. The writing rules do not, as the section below explains.
- `rules/memory-path.md` tells Claude to reach its memory files through
  `~/.claude/projects/`. The personal and research accounts name the same files through
  their own directory, and a write through that path stops on a permission prompt.
- `settings.json` holds user-scope settings. It sets `outputStyle` to the style above. Its
  `permissions.allow` list is a starter set of read-only git commands. Edit the list, or
  empty it. To build a real allowlist from your own transcripts, run
  `/fewer-permission-prompts` in a session.
- `rules-body.sh` prints the style file without its YAML frontmatter. `install.sh` and
  `sync-prefs.sh` both call it, so both agree on what "the rules" are.

## Picnic skills on the Mac

A Coder workspace links the picnic repo's skills into `~/.claude/skills` during setup
(`link_repo_skills` in `picnic/infra/cloud/workspace/lib/agent-setup.sh`). The Mac has no
such step, so `link-picnic-skills.sh` does it, for the same set:

- It asks picnic's own filter, `skills/scripts/list-coder-skills.py`, which skills Coder
  links: those with `plugin: engineering`, or with `metadata.install-in-coder: true`. When
  picnic changes that rule, the Mac follows.
- The filter needs PyYAML, which the Mac python lacks. The script builds a private venv
  for it in `~/.cache/picnic-skills/venv`, and rebuilds it if it breaks.
- It links each selected skill as `~/.claude/skills/<name>`. The link is to the whole
  directory, so a file added to a skill shows up at once.
- It links from the primary checkout, so the skills follow the branch `~/picnic` is on.
- It never replaces an entry it did not make. A personal skill of the same name wins, and
  the script prints that it skipped the picnic one.
- It removes its own links whose skill is gone or has left the Coder set.
- If the filter fails or selects nothing, it leaves the links as they are and says so.

`install.sh` runs it. `dotfiles-picnic-skills-check` in `zsh-functions` runs it again at
shell start when `~/picnic/skills` or any `SKILL.md` is newer than the script's stamp in
`~/.cache/picnic-skills/`. A `git pull` or branch switch in `~/picnic` causes that. A
running session picks up the new links without a restart.

## More than one Claude account

A Claude Code login belongs to a config directory. So each account gets its own directory,
and a login in one account leaves the sessions of the others alone.

| Command | Account | Config directory |
|---|---|---|
| `claude`, `claude-team` | Team | `~/.claude` |
| `claude-personal` | Personal | `~/.claude-personal` |
| `claude-research` | Research | `~/.claude-research` |

The launchers are in `bin/`. Each one sets `CLAUDE_CONFIG_DIR` and runs `claude` with the
arguments it got. Sign in once for each directory, with `claude-personal auth login`.
`claude-personal auth status` prints the account that a directory holds.

`link-account-dirs.sh` makes the other directories read the team directory's files:

- `CLAUDE.md`, `rules`, `agents`, `commands`, `hooks`, `output-styles`, `settings.json` and
  `keybindings.json` become links.
- `projects` becomes a link, so the accounts share transcripts and auto memory. A
  conversation that one account started resumes on another: `claude-research --resume <id>`.
- Each skill in `~/.claude/skills` gets a link. The account's own `skills/synced` folder
  stays, because Claude Code fills it per account.
- `.claude.json` stays separate, because it holds the login. The script copies in the MCP
  servers the account lacks.

The script never replaces a file it did not make. It skips a directory that a running
session uses. On Coder, `install.sh` runs it at every workspace start, so a new skill gets
its link.

`bin/claude-switch` moves the conversation in a tmux pane to another account. Use it when
one account reaches its usage limit:

```sh
! claude-switch research        # typed inside the session
claude-switch research %12      # from another pane
```

It stops the session, then starts the same conversation in the same pane and directory. A
busy session loses the turn it is in, so the script refuses one unless you pass `--now`.
Artifacts and claude.ai connectors belong to the first account, and they stay there.

The pane snapshot leaves out a session whose config directory is not the default. A
workspace restart therefore does not bring that session back. Resume it by hand.

## Why an output style, and not `~/.claude/rules/`

This directory shipped the rules as `rules/writing.md` first. That file loaded. Claude
still wrote past it. The Claude Code docs explain why:

> CLAUDE.md content is delivered as a user message after the system prompt, not as part of
> the system prompt itself. Claude reads it and tries to follow it, but there's no
> guarantee of strict compliance, especially for vague or conflicting instructions.

Rules files take that same path. They arrive as a user message, beside every other
instruction file. In a picnic checkout the rules arrived beside these:

| File | Bytes |
|---|---|
| `picnic/AGENTS.md` | 38,712 |
| `picnic/docs/conventions/prose-conventions.md` | 24,818 |
| `~/.claude/CLAUDE.md` | 4,038 |
| the writing rules | 1,927 |

The rules held 2.8 percent of that text. `prose-conventions.md` covers the same topic at 13
times the length, and it sets no word cap and no sentence cap. The docs name that result:

> If two files give different guidance for the same behavior, Claude may pick one
> arbitrarily.

An output style avoids the fight. The docs are specific about what it does:

- It writes into the system prompt. A rules file cannot.
- It triggers reminders to follow the style during the conversation.
- `keep-coding-instructions: true` keeps Claude Code's software engineering behavior. Leave
  it set. Dropping it turns Claude into a writing assistant that no longer codes.

Two limits are worth knowing. Claude Code reads `outputStyle` once at session start, so a
change lands after `/clear` or a new session. And an output style is still context, not
enforcement. It is stronger than a rules file. It is not a guarantee.

The style file also carries one line that the rules file lacked: it states that it outranks
`prose-conventions.md`. That removes the conflict rather than shouting over it.

## Why install.sh merges settings.json

Claude Code writes to `~/.claude/settings.json` at runtime. It writes:

- `model`, from `/model`
- `effortLevel`, from `/effort`
- `advisorModel`, from `/advisor`
- `askUserQuestionTimeout`, `autoCompactWindow`, and the `/config` toggles

You and the app share that file. A symlink would turn every mid-session `/model` switch
into an uncommitted change in this repo. Two machines with different local choices would
overwrite each other. So `merge-settings.py` merges instead:

- Dicts recurse.
- Lists union: the merge keeps order and drops duplicates.
- The keys declared here win.
- Every key the app wrote survives.

The script also removes settings, which a plain merge cannot do. It records the previous
dotfiles settings in `~/.claude/.dotfiles-managed.json`. If you delete a key here, the
next run removes that key from `~/.claude/settings.json`. If you delete one entry from
`permissions.allow`, the next run removes only that entry. The script never touches a key
that the app or another tool added.

Claude Code unions lists across settings scopes. Entries here therefore compose with a
project's `.claude/settings.json` instead of replacing it.

## What this repo cannot manage on a picnic workspace

A picnic checkout installs its own merge, `infra/cloud/workspace/configs/claude/hooks/sync-claude-settings.py`.
Its `SessionStart` hook runs it at every session start, after `install.sh`. It rewrites
three top-level keys from its own template, and it forces two more:

| Key | Result on a picnic workspace |
|---|---|
| `permissions.allow` entries | Kept |
| `outputStyle`, and any key picnic's template omits | Kept |
| `env` | Overwritten |
| `hooks` | Overwritten |
| `extraKnownMarketplaces` | Overwritten |
| `permissions.deny` | Overwritten |
| `permissions.defaultMode` | Forced to the template value |

So do not put a hook or an env var in `settings.json` here and expect it to survive. It
will work on the Mac and vanish on the workspace. `outputStyle` is safe, because picnic's
template never sets it.

One caveat sits outside picnic. Choosing a style through `/config` writes `outputStyle` to
the project's `.claude/settings.local.json`, and that layer outranks this one.

## Verify

```sh
~/.dotfiles/install.sh      # ~/dotfiles/install.sh on the Mac
ls -l ~/.claude/output-styles/
ls -l ~/.claude/skills/ | grep picnic   # Mac only
python3 -m json.tool ~/.claude/settings.json
```

Then start a session. Run `/config` and check **Output style**. It reads `Writing rules`.

## What reads what

| Surface | Reads `~/.claude` | Gets the rules |
|---|---|---|
| Claude Code, Mac and Coder | Yes | Yes, via this repo |
| Claude Code on the web (claude.ai/code) | Its own container | No. Add a dotfiles clone to the environment setup script |
| Claude Code subagents | Yes | No. A subagent runs its own system prompt |
| Cowork | Reads `~/.claude/skills/`. Styles unconfirmed | Test it: ask what writing rules it follows |
| Claude chat, web and Desktop in Chat mode | No | Paste only, see below |
| Claude mobile | No filesystem | Paste only, see below |

## Keep claude.ai personal preferences in sync

Claude chat and Claude mobile read no local files. They read only the personal-preferences
box in claude.ai settings. That box has no API and no config file, so you must paste by
hand. The paste stays manual, but the staleness check does not:

```sh
claude/sync-prefs.sh
```

The script copies the rules to the clipboard, without their frontmatter. It also writes
their hash to the stamp file, `claude/.prefs-synced`. Paste the rules, then commit the
stamp. On every run after that, `install.sh` compares the stamp against the current rules.
When the rules changed but the paste did not, it warns you. Commit the stamp so every
machine agrees on what the web account runs.
