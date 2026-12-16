# AI Binding — shared knowledge

One source of truth that every AI assistant I use (Claude, Grok, others) reads
before working with me, so they all start with the same context.

## Files

| File | What goes in it |
|---|---|
| [CONTEXT.md](CONTEXT.md) | Who I am, my goals, how I like to work |
| [PROJECTS.md](PROJECTS.md) | What I'm working on right now |
| [DECISIONS.md](DECISIONS.md) | Decisions already made, so no assistant re-argues them |
| [skills/](skills/README.md) | Writing, content and research skills from top GitHub repos |
| [notes/](notes/) | Longer reference notes, one topic per file |
| [AGENTS.md](AGENTS.md) | Instructions for any AI reading this repo |

## Using it with an assistant

- **Claude Code:** reads `CLAUDE.md` automatically when opened in this folder.
- **Grok / ChatGPT / others:** give them the repo link, or paste `AGENTS.md` +
  the files above at the start of a chat.

> This repo may be public. Never put passwords, API keys, account numbers,
> addresses or anything you wouldn't post online in it.
