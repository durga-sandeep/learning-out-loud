# Rules for AI agents working in this repo

This repo is a public, year-long learning log. More than one AI assistant works in it, and the repo is the only memory they share. Read this file and `STATUS.md` before doing anything.

## What this repo is for

The owner is learning how AI agents and the systems around them work, by building things and writing down what they find. The goal is understanding. A run that finishes without anyone being able to explain what it showed has not achieved anything.

## Principles

1. **Ask before running.** Every experiment starts from a written question: what we want to find out and what we will look at. If the question cannot be stated, do not run it.
2. **Do not assume the outcome.** Describe what was observed. Do not write conclusions the evidence does not support, and do not frame a question so that it presumes its answer.
3. **Keep only what teaches.** Code, short notes and small result tables go in git. Raw run outputs, logs, caches and keys never do.
4. **Write one note per day.** Each day's log says what was done, what was learned and what is still unclear. Write it the same day.
5. **Make small commits.** One idea per commit, with a message that says why.
6. **Leave mistakes in.** Record wrong turns and correct them in a later note. Do not rewrite history to hide them.
7. **Make every number reproducible.** Any result in a note comes with the exact command and settings that produced it.
8. **Pull before you start, push when you finish.** Several people and agents edit this repo. Never leave work unpushed at the end of a session.

## Where things go

| Path | Contents |
|------|----------|
| `README.md` | Public intro and index of topics and days |
| `STATUS.md` | Current state: what is done, what is next, open questions |
| `log/day-NNN.md` | Facts from that day: what was done, learned and left unclear |
| `posts/day-NNN.md` | The public post for that day, drafted from the log |
| `topics/NN-name/` | Code, notes and results for one topic |
| `LOCAL.md` | Machine-specific notes. Ignored by git; never commit it |

## Roles

- **Technical work** (running experiments, reading code, recording facts) produces `log/` entries and files under `topics/`.
- **Writing posts** turns a `log/` entry into `posts/day-NNN.md`. A post may only state what the log supports. If the log is missing a fact, ask for it; do not fill the gap.

Whoever finishes a session updates `STATUS.md`.

## Never commit

- API keys, tokens or `.env` files
- Machine names, IP addresses or internal project names
- Anything belonging to the owner's employer or its clients
- Raw benchmark outputs or large files

## Tone

Humble and plain. The owner is a learner sharing what they find, including what went wrong. Avoid hype, and avoid claiming more than was shown.
