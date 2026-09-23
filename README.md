# Claude docs

Personal reference docs loaded by Claude Code on this machine, cloned to `~/.claude/docs`.

| File | What it is |
|---|---|
| `wagering-code-standards.md` | Review standards for `techdevnepal/wagering-platform` — the rules a human reviewer enforces that no CI gate catches. Read before writing PHP in that repo. |

## Setting this up on a new machine

```bash
git clone <this repo> ~/.claude/docs
```

`~/.claude/CLAUDE.md` points at `~/.claude/docs/wagering-code-standards.md`, so once it is cloned
to that path every session picks it up with no further setup.
