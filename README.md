# DidYouRead

[![Security: A - Skills Directory](https://www.skillsdirectory.com/api/skills/moneysuperai-didyouread/badge)](https://www.skillsdirectory.com/skills/moneysuperai-didyouread)

**Your AI forgot your rules again? DidYouRead finds duplicate and clashing rules and writes one START HERE file that Claude reads first, every session.**

**[⬇ Download DidYouRead for Claude (free ZIP)](https://github.com/moneysuperai/didyouread/releases/latest/download/didyouread.zip)**, then follow the [3 install steps](#install-claudeai-3-steps).

![Before and after: rules in three places with clashes, then one START HERE file](docs/before-after.png)

**Watch the 40-second video:** https://www.youtube.com/shorts/XrNwlWmIWls

A free, text-only skill for Claude. It makes one short START HERE file for your project, so the AI reads your rules and files at the start of every session.

Made for people who use claude.ai Projects and are not developers.

## The problem

Your project has instructions, files and saved preferences. Over time they grow. Some rules repeat. Some rules conflict. Then you ask the same question again and again: "Did you read the file?"

## What it does

When you type `didyouread` in a project, Claude does this:

1. Reads the project instructions, the project files, and your saved preferences.
2. Lists duplicate rules and conflicting rules ("A says X / B says Y").
3. Drafts one START HERE file (under 80 lines): session start, hard rules, current state, file map, session end, miss log.
4. Shows you the draft and waits for your OK. It saves nothing before your OK.
5. Checks that the session line (install step 2) is in place, and gives it to you if it is missing.
6. Gives you one test for a new chat, so you can check that the AI really read the file.

After that, the first reply of each new chat in that project starts with a one-line confirmation, for example `✓ START HERE read`. This needs the session line from install step 2.

## Install (claude.ai, 3 steps)

### Step 1. Add the skill (one time)

1. [Download didyouread.zip](https://github.com/moneysuperai/didyouread/releases/latest/download/didyouread.zip). Do not unzip it.
2. In Claude (web or desktop app), open **Plugins** in the left sidebar.
3. Click **Add**, click **Upload plugin**, and choose the ZIP.

Older layout: open **Customize > Skills**, click **+**, click **Create skill**, and select **Upload a skill**.

If Claude does not show the skill, open **Settings > Capabilities** and turn on **Code execution and file creation** (in some layouts the name is **Create and edit files**). Why this setting: Claude needs it to load any skill. DidYouRead itself runs no code; it only reads your project text and writes text files after you say OK.

### Step 2. Paste one line in "Your Claude" (one time)

This is the session line. Without it, new chats do not look for the file.

**Where:**

1. In Claude, click your initials in the lower left corner.
2. Open **Settings**, then **Your Claude**.
3. Find the **Instructions** box. Keep the text that is already there.
4. Go to the end of the box, paste the line below, and save.

Older layout: **Settings > Account > Instructions for Claude**.

**Copy only this:**

```text
In my projects, in your first reply of a new chat: if the project has a file whose name starts with 00_START_HERE, read it and the files it names for session start, then confirm in one line. If there is none, say so in one line and offer to run didyouread. Do not create or change that file until I say OK.
```

### Step 3. Set up your project (one time in every project)

Open a new chat in the project.

**Type only this:**

```text
didyouread
```

Read the draft, then say OK. Wait until Claude says the file is saved. Do this also in projects you make later. Each project needs its own file.

After that, one habit: [save the handoff before you start a new chat](#every-time-before-you-start-a-new-chat).

## Check that it worked

1. Open a NEW chat in the same project and say hi.
2. The first reply should confirm in one line that START HERE was read. Then ask: "Which files did you read at the start?" The answer should name START HERE and the files it lists for session start.
3. If the reply says the project has no START HERE file, do install step 3 in that project. You need this also when the project already has a handoff file. They are two different files.
4. If the reply says nothing about START HERE, check install step 2. The line works only in chats you open after you save it.

## Need help?

Something does not work? Tell us:

- Email: info@moneysuperai.com
- GitHub: https://github.com/moneysuperai/didyouread/issues
- X: https://x.com/moneysuperai

Write what you typed and what Claude answered. Do not send passwords or private project files.

## Every time, before you start a new chat

A new chat knows only what was saved. So save first.

**Where:** in the OLD chat, as a normal message. Not in Settings.

**Copy only this:**

```text
Save everything important from this chat to the handoff file of this project (handoff-latest.md if there is none): what is done, decisions, new rules, open tasks and the next step. Keep everything in that file that is still true. Leave out passwords and keys. Show me the text first and save it after I say OK. Then run didyouread refresh.
```

**Then:**

1. Read the text and say OK. Claude then shows the START HERE changes; say OK again.
2. Wait until Claude says both files are saved.
3. Open the new chat and say hi. Claude reads START HERE and the handoff, and confirms in one line.

Two files, two jobs:

- **START HERE** says which files to read and which rules count. DidYouRead makes it once per project.
- **The handoff** says what was done and what comes next. You save it each time before you leave a chat.

If nothing new happened in the old chat, you can skip this.

## Install (Claude Code)

```bash
npx skills add moneysuperai/didyouread
```

You can also copy the folder `skills/didyouread` into `~/.claude/skills/`.

Then open each repo and type `didyouread` once. After your OK, it saves 00_START_HERE.md and adds one line to CLAUDE.md, so new sessions read the file. You do not need the session line from claude.ai.

## Update from version 1.1.0 or older

1. Delete the old skill (see [Uninstall](#uninstall)), then upload the new ZIP (install step 1).
2. Add the session line (install step 2).
3. Your START HERE files stay. You do not have to set up those projects again. The old "0. START" line in your project instructions still works, and you can keep it.

## Uninstall

claude.ai (web or desktop):

1. Open **Plugins** in the left sidebar (older layout: **Customize > Skills**).
2. Click **DidYouRead** to open it.
3. Remove it. The button is named **Delete**, **Remove** or **Uninstall**, depending on your layout. It can be inside the "..." menu.

Claude Code:

```bash
npx skills remove didyouread
```

If you installed it globally, add `-g` at the end of the command.

The START HERE file stays in your project. Delete it yourself if you do not want it. Also remove the session line from **Settings > Your Claude > Instructions**. If you used version 1.1.0 or older, remove the "0. START" line from your project instructions too.

## Before and after (illustration)

Before:

```text
You: Write the weekly update.
AI:  (writes a long update with bullet lists)
You: Did you read the style rules? No bullets, max 150 words.
```

After:

```text
You: hi
AI:  ✓ START HERE read
You: Write the weekly update.
AI:  (writes 140 words, no bullets)
```

This is an example of the intended result. It is not a measured result.

See `examples/00_START_HERE.md` for a sample file with invented content.

## Data and safety

- Text only. No scripts. No network calls. No analytics.
- The skill sends no data to the author or to any other service. It works only inside your own Claude project.
- It never deletes, moves or renames files. It never copies secrets into a file.
- It keeps every existing security, safety and test rule in your project.
- It saves nothing until you say OK.

## Limits

- It does not force the AI to obey. It makes your rules short, clear and easy to find. The AI can still miss a rule. When it does, tell it, and it adds one line to the miss log.
- Claude cannot edit your settings or project instructions. You paste the session line yourself, one time.
- In a project without a START HERE file, Claude says so in the first reply of each new chat. To stop that, set up the project (install step 3) or remove the session line.
- The skill also reads your saved preferences. Your personal rules can appear in the hard rules of the project. Read the draft before you say OK.
- If Claude cannot save files in your project, it gives you the text and you add it to the project files yourself. This is the same for START HERE and the handoff.
- Founder test only: the author used it in 6 of his own claude.ai projects. This is not a study.
- For Claude Code rule audits, Claude Code has its own built-in tools. This skill focuses on claude.ai Projects.

## Not affiliated

DidYouRead is an independent project. It works with Claude. It is not affiliated with or endorsed by Anthropic.

## License

MIT. See `LICENSE`.

## Made by

- Money Super AI: https://www.moneysuperai.com
- X: https://x.com/moneysuperai
