# MY-PLAN.md — How I work on this bootcamp

Personal working notes for **Muhammad (MAKHDOOM-AI)**, learner in *Build and Sell MCP Apps: The CCDV-F Bootcamp Part I*.
This file is mine — the bootcamp doesn't own it, so syncing my fork won't conflict.
I may paste its contents (or a trimmed version) into my Claude project instructions.

I am **new to MCP, MCP Apps and TypeScript-heavy work**. Claude writes most of the
code; my job is to read, question and check it. The plan below exists so every
session starts the same way and nothing important gets skipped.

---

## 1. My goal

Build Stockroom's MCP server step by step (Steps 00 → 24), understand every step
well enough to **defend** it, pass the CCDV-F exam, and come out able to build an
MCP app for a real client. I am not racing: understanding beats finishing.

## 2. Where I work

- This local clone: `D:\Code\learn-mcp` (my fork `makhdoomahmed/learn-mcp`,
  with `panaversity/learn-mcp` added as `upstream` for syncing).
- One Claude project per bootcamp, with this folder and my GitHub fork added.
- **A new thread per step**, named after the step (e.g. "Step 03"). Threads get
  long; a fresh thread keeps context small and cheap.
- Git work (commit, tag, push, sync) happens in **GitHub Desktop**, done by me.
  Claude may read status and diffs but **never commits or pushes**.

## 3. Rules for Claude (in every thread)

1. Never commit or push. I review and commit in GitHub Desktop myself.
2. Before any big change, show a plan first and wait for my approval.
3. Explain every command you want to run the first time you use it — one
   sentence, in beginner terms. I approve each one.
4. Never write or edit any step's `README.md`, or any bootcamp-owned file
   (`README.md`, `AGENTS.md`, `SUBMITTING.md`, `.claude/skills/`). My write-ups
   go in `NOTES.md` inside the step folder.
5. Never put secrets, tokens or connection strings in code, chat or commits.
   Write `cf workers secrets update <NAME>` for me to run in my own terminal.
6. Prefer beginner-friendly explanations: when you introduce a concept
   (Zod, Hyperdrive, a Durable Object…), add one short "what this is" note.
7. When a step's `README.md` prompt and these rules disagree, follow the
   README's prompt for the *build* and these rules for *how we work*.

## 4. My rules for me (the habit loop)

For **every step**, in this order:

1. **Learn first.** Read the step's `## Learn first` book lessons before
   building. Don't skip this even when I'm eager.
2. **Predict.** Before Claude runs or writes something, I say what I think
   will happen. Wrong predictions are the best way to learn.
3. **Build** by pasting the step's prompts into the thread, one at a time —
   never dump several at once. I read each plan before approving.
4. **Test** against the step's `## Testing targets` — in the MCP Inspector
   locally, then in claude.ai / Claude Desktop, then ChatGPT where required.
5. **Reflect.** Write the Reflection (what I learned, what was hard and how I
   got past it, what I'll learn next) at the end of the step's `NOTES.md`.
6. **Commit** the step myself in GitHub Desktop, tag `step-NN-done`, push.
7. Only then start the next step. If a step failed, I fix it before moving on.

## 5. Beginner safety rails

- **Secrets:** keys live only in `.dev.vars` (git-ignored) or as Cloudflare
  secrets. If I ever paste a key anywhere public: rotate it first, then clean up.
- **Spending:** Cloudflare, Neon and Stripe accounts are bootcamp-only, and
  Stripe is test mode. Ask Claude before anything costly or irreversible.
- **Approvals:** I read each command before approving. If I don't understand
  it, I ask Claude to explain before approving. An instruction is not a
  permission — I periodically ask Claude what it can actually reach.
- **No pull requests** to `panaversity/learn-mcp`, ever. Questions go to
  issues in the bootcamp repo.
- **Line endings:** my Windows clone shows many files as modified with CRLF
  diffs. I don't commit those line-ending-only changes; I check diffs for real
  content before committing anything.

## 6. Where I am

| Step | Status | Notes |
| --- | --- | --- |
| 00 — Readiness check | **In progress** | Seven checks being taken; NOTES.md pending |
| 01 — Hello World | not started | |
| 02 — Tool design | not started | |
| 03 — Resources & prompts | not started | |
| 04+ | not started | update this table as I go |

*(From Step 05 each step gets its own Neon branch; from Step 09 widgets;
Steps 22–24 are exam prep. Milestone defences after steps 4, 8, 10, 15, 18, 21.)*

## 7. What I still need to do for Step 00

- [x] Run `node --version`, `npm --version`, `git --version` in my own terminal — Node upgraded to v26.15.0 (npm 12.0.2, git 2.52.0)
- [ ] Take all seven readiness checks (done: 2 terminal, 3 TypeScript, 4 HTTP/JSON, 5 SQL, 6 secrets; in progress: 1 Git, 7 Claude project)
- [ ] Have Claude create `step-00-readiness-check/NOTES.md` from my answers
- [ ] Add Reflection lines, commit `step-00: readiness check` in GitHub
      Desktop, tag `step-00-done`, push
