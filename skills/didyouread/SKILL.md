---
name: didyouread
description: Use when the user types 'didyouread' or 'didyouread refresh', or asks to set up or refresh a START HERE file so the AI reads and follows all project context every session.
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
1. Gather: read the project instructions, every project file/doc, the user's memory/preferences, and CLAUDE.md / AGENTS.md if present. If a file whose name starts with 00_START_HERE already exists, use REFRESH mode (step 6).
2. Analyze: list all rules from all sources. Mark duplicates (say where they merge) and conflicts (show "A says X / B says Y").
3. Draft the file (English, under 80 lines) with these sections:
   1) Session start: read this file first; confirm in one line, written in the project's reply language and line format (English example: "✓ START HERE read"; Persian right-to-left example: "۱- فایل START HERE خوانده شد ✓"); the confirmation must never conflict with the hard rules; which main file to also read for which tasks.
      In section 1, name directly every file to read at every session start (e.g. main file); always include "handoff-latest.md, if present", or the handoff file the project already uses; never rely only on a "session start" mark in the file map.
   2) Hard rules: max 10, no conflicts, all safety rules kept.
   3) Current state: goal, status, next step.
   4) File map table: File | Holds | Read when. Point to files; never copy them.
   5) Session end: before the user opens a new chat, save the handoff (what is done, decisions, new rules, open tasks, next step) and refresh this file, both after the user's OK.
   6) Miss log: one line per miss (date — what was missed — which rule — fix). Start this section with: "When the user says something was missed, add one line here."
4. Show the user, in the user's language, in short sentences (one idea per sentence): the conflicts, the duplicates, and the draft. Ask for OK.
5. After OK, save:
   - claude.ai project with a project-write tool: save as claude/00_START_HERE.md.
   - No write tool: give the final text; tell the user to add it to the project files as 00_START_HERE.md.
   - Claude Code repo: if no CLAUDE.md, suggest the built-in /init first. Save 00_START_HERE.md in the repo root and, with OK, add the line "Read @00_START_HERE.md first." at the top of CLAUDE.md.
   After saving, give the user one thing at a time and wait for the answer before the next: first the session line (only if missing), then the test, then the handoff sentence from "Later sessions".
   Session line (claude.ai only). Look in the user's general Claude instructions for a line that tells you to read START HERE at the start of a chat. A line in one project's instructions covers only that project: it does not count as found.
   - Found: say in one line that it is in place. Do not give it again.
   - Not found: the user may have saved it after this chat was opened, so ask first. If it is not saved yet, say that new chats will not read the file without it. Give the user this exact line to paste one time at the END of Settings > Your Claude > Instructions (it covers all projects; the user keeps the existing text; you cannot edit it):
   In my projects, in your first reply of a new chat: if the project has a file whose name starts with 00_START_HERE, read it and the files it names for session start, then confirm in one line. If there is none, say so in one line and offer to run didyouread. Do not create or change that file until I say OK.
   Test: open a NEW chat in the same project and say hi. The first reply must confirm in one line that START HERE was read. If it does not, check the session line. Then ask in that chat: "Which files did you read at the start?" The answer must name every file from section 1 that exists. Tell the user to do `didyouread` once in every other project.
6. REFRESH mode: read the existing file and all project files again. Update section 3 (state) and section 4 (file map). Add new rules to section 2 and new session-start files to section 1. Section 1 must name the handoff file (see step 3); add it if it is missing. Section 5 must have the handoff step (see step 3); add it if it is missing. Remove a rule only when the user says so. Keep the miss log. Show the changes. Save after OK, under the same file name. Then check the session line and give the test from step 5. If section 5 had no handoff step before, also give the handoff sentence from "Later sessions".

## Later sessions
- This skill does not load by itself in a new chat. The session line from step 5 makes Claude read START HERE.
- START HERE and the handoff are two files. START HERE: which files to read, which rules count. Handoff: what is done, what comes next. Having one does not replace the other. If the user mixes them up, say this in one line.
- A new chat knows only what was saved. After setup, tell the user to paste this in the old chat before opening a new one:
  Save everything important from this chat to the handoff file of this project (handoff-latest.md if there is none): what is done, decisions, new rules, open tasks and the next step. Keep everything in that file that is still true. Leave out passwords and keys. Show me the text first and save it after I say OK. Then run didyouread refresh.
- When you save a handoff: use the handoff file and rules the project already has. Keep everything that is still true. Show what you would remove before you save. Save only after OK. No write tool: give the final text and tell the user to add it to the project files before the refresh and before the new chat.
