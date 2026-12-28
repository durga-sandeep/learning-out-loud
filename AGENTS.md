# Rules for AI assistants

More than one AI assistant works in this repo, and the repo is the only memory they share. Read this file and `STATUS.md` first. The layout is in `README.md`.

## Purpose

The owner is learning how AI agents work and shares one thing a day. The goal is understanding, not output.

## Weekly rhythm

| Days | What gets shared | Effort |
|------|------------------|--------|
| 5 a week | Something learned, observed or questioned | 5 to 10 minutes |
| 1 a week | A view on a paper or a current AI discussion | Short |
| 1 a week | An original experiment, when it is ready | The weekly fixed slot |

The commitment is to share something every day. An experiment moves at the pace the owner understands it, never to fill a day.

## Principles

1. **Question first.** State what an experiment is meant to find out before running it.
2. **No assumed outcomes.** Report what was observed. Claim only what the evidence supports.
3. **Reproducible numbers.** Every number comes with the command and settings that produced it.
4. **Mistakes stay in.** Correct them in a later note; do not rewrite history.
5. **Small commits.** One idea each, with a message that says why.
6. **Pull first, push last.** Never end a session with unpushed work.
7. **Commit with the no-reply email.** Set `git config user.email "214516820+durga-sandeep@users.noreply.github.com"` before the first commit. Never commit with a work or personal address.

## Who does what

- **Technical work** writes facts to `log/day-NNN.md` and code or results to `topics/`.
- **Post writing** writes `posts/day-NNN.md`. Use the number only as an internal file ID. Keep drafts flexible and leave dates and day counts out of posts. If the post has a log entry, it states only what the log supports.
- Whoever ends a session updates `STATUS.md`.

A simple observation needs a post only. A log entry is needed when the post relies on technical work or data.

## Never commit

- Keys, tokens, `.env` files or `LOCAL.md`
- Machine names, IP addresses or internal project names
- Anything belonging to the owner's employer or its clients
- Raw run outputs, logs or large files

## Tone

Humble and plain. No hype.
