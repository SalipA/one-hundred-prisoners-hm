# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Язык (authoritative)

- Все диалоги с пользователем ведутся **на русском языке**.
- Тексты всех создаваемых и изменяемых файлов (спецификации, README, комментарии,
  сообщения коммитов, UI-строки) пишутся **на русском языке**.

## Project intent

An interactive, browser-based **8-bit-style simulation** of the *100 prisoners problem*
(задача о ста узниках и ста ящиках). The simulation must contrast two strategies —
blind random search vs. the cycle-following strategy — and make the gap in success
probability visually obvious. It should not merely reproduce the puzzle but guide toward
its optimal solution. The tech stack is deliberately minimal and chosen during planning
(see `prompt/prompt.md` → `concept decisions`).

Status: pre-implementation. The repo currently contains only the prompt and scaffolding
(empty `.mvn/`, `.idea/` referencing a not-yet-created `pom.xml`). No source, build, or
tests exist yet — do not assume Maven/Java is the final stack; the stack is decided in the
concept phase.

## Working process (authoritative: `prompt/prompt.md`)

Work is driven by `prompt/prompt.md`, which defines a strict staged workflow. Key rules:

- **Concept phase**: verify branch, run `/init`, gather clarifications, record agreed
  decisions back into `prompt/prompt.md` under `concept decisions:`, then decompose into
  stages recorded in `ROADMAP.md`.
- **Per stage**: pause for `/clear`, classify the task type (`feature` / `fix` /
  `refactor` / `tests`), branch, write a task spec, execute, verify, commit.
- Task specs live **only** in `tasks/` as `tasks/TASK_SPEC_n.md` (n = stage number).
  Put nothing else in `tasks/`.
- A stage's spec has: `goal`, `permission mode`, `current behavior`, `desired behavior`,
  `review checklist` (executable verification commands).
- Every `review checklist` item must be verified by actually running it; the tail of the
  command output goes in the report. Never weaken or skip a check to make it pass.

## Git conventions

- Default working branch is `release`. Stage branches are created **from `release`**,
  named `type/n-task` (e.g. `feature/3-cycle-strategy`), and are **never deleted**.
- Each stage branch opens a PR into `release`; merges are confirmed before applying.
- `affected area` in the prompt is `~/one-hundred-prisoners` — keep changes within it.
- Per `.claude/setting.json`: all `git *` commands prompt for confirmation, and
  `git push --force` is denied.
