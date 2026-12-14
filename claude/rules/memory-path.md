# Memory file paths

On a Coder workspace I run Claude Code on three accounts. The personal and research accounts keep their config in `~/.claude-personal` and `~/.claude-research`. In both directories, `projects` is a link to `~/.claude/projects`, so the three accounts share one set of memory files.

When the memory directory you are given starts with `~/.claude-personal/` or `~/.claude-research/`, reach it through `~/.claude/` instead:

- Given: `/home/coder/.claude-personal/projects/<project>/memory/`
- Use: `/home/coder/.claude/projects/<project>/memory/`

Use the `~/.claude/` path for every Read, Write and Edit of a memory file, `MEMORY.md` included. Both paths reach the same files. A Write or an Edit through the account's own path stops on a permission prompt, even where my settings allow that path. The session then waits until I answer.
