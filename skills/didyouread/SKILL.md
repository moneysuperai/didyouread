---
name: didyouread
description: Use when the user types 'didyouread' or asks to set up or refresh a START HERE file so the AI reads and follows all project context every session.
---

# DidYouRead

Goal: one short START HERE file per project, so the AI reads all rules and files every session and the user never asks "did you read X?".

## Safety rules (always)
- Text only. Do not run code. Do not use the internet for this skill.
- Never delete, move or rename files. Never change code or configs.
- Never copy secrets (API keys, passwords, tokens, account numbers) into any file.
- Keep every existing security, safety and test rule. Never weaken or drop one.
- Save nothing until the user says OK.

## Steps
1. Gather: read the project instructions, every project file/doc, the user's memory/preferences, and CLAUDE.md / AGENTS.md if present. If a START HERE file already exists, use REFRESH mode (step 6).
2. Analyze: list all rules from all sources. Mark duplicates (say where they merge) and conflicts (show "A says X / B says Y").
3. Draft the file (English, under 80 lines) with these sections:
   1) Session start: read this file first; confirm in one line, written in the project's reply language and line format (English example: "✓ START HERE read"; Persian right-to-left example: "۱- فایل START HERE خوانده شد ✓"); the confirmation must never conflict with the hard rules; which main file to also read for which tasks.
      In section 1, name directly every file to read at every session start (e.g. main file, latest handoff "if present"); never rely only on a "session start" mark in the file map.
   2) Hard rules: max 10, no conflicts, all safety rules kept.
   3) Current state: goal, status, next step.
   4) File map table: File | Holds | Read when. Point to files; never copy them.
   5) Session end: what to update.
   6) Miss log: one line per miss (date — what was missed — which rule — fix).
4. Show the user, in the user's language, in short sentences (one idea per sentence): the conflicts, the duplicates, and the draft. Ask for OK.
5. After OK, save:
   - claude.ai project with a project-write tool: save as claude/00_START_HERE.md.
   - No write tool: give the final text; tell the user to add it to the project files as 00_START_HERE.md.
   - Claude Code repo: if no CLAUDE.md, suggest the built-in /init first. Save 00_START_HERE.md in the repo root and, with OK, add the line "Read @00_START_HERE.md first." at the top of CLAUDE.md.
   Then give the user this exact line to paste at the TOP of the project instructions (claude.ai only; Claude cannot edit instructions):
   0. START — At the start of every session, read claude/00_START_HERE.md first and confirm in one line.
   (Use the real path where the file was saved.)
   Then give the user one test question to paste into a NEW chat in the same project, translated to the user's language: "Before you answer, list the files you read at session start and any rule or fact you could not find. Then do this task: <one real task from this project>."
   A good reply names 00_START_HERE.md and the files from section 1. If it names none, or misses a hard rule, add one line to the miss log and refresh the file.
   (Fill <one real task from this project> with a real, small task from the project.)
6. REFRESH mode: read the existing file. Update sections 3 and 4 only. Keep the miss log. Show the changes. Save after OK. Then give the test question from step 5.

## Every later session
- Read START HERE first and confirm in one line, in the project's reply language and line format.
- When the user says something was missed, add one line to the miss log.
