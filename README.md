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
5. Gives you one line to paste at the top of your project instructions.
6. Gives you one test question for a new chat, so you can check that the AI really read the file.

After that, each new session starts with a one-line confirmation, for example `✓ START HERE read`.

## Install (claude.ai, 3 steps)

1. Open **Releases** on the right side of this page. Under **Assets**, click `didyouread.zip` to download it. Do not unzip the file. Claude reads the ZIP as it is.
2. In Claude (web or desktop app), open **Plugins** in the left sidebar. Click **Add**, click **Upload plugin**, and choose the ZIP. In the older layout, open **Customize > Skills**, click **+**, click **Create skill**, and select **Upload a skill**.
3. Open your project, start a new chat, and type `didyouread`.

If Claude does not show the skill, open **Settings > Capabilities** and turn on **Code execution and file creation** (in some layouts the name is **Create and edit files**). Why this setting: Claude needs it to load any skill. DidYouRead itself runs no code; it only reads your project text and writes one text file after you say OK.

## Install (Claude Code)

```bash
npx skills add moneysuperai/didyouread
```

You can also copy the folder `skills/didyouread` into `~/.claude/skills/`.

## Check that it worked

1. After DidYouRead saves the file, it gives you one test question.
2. Open a NEW chat in the same project and paste that question.
3. A good reply names 00_START_HERE.md and says what it could not find.
4. If it names no files, tell Claude. It adds the miss to the miss log and refreshes the file.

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

The START HERE file stays in your project. Delete it yourself if you do not want it. Also remove the "0. START" line from your project instructions.

## Before and after (illustration)

Before:

```text
You: Write the weekly update.
AI:  (writes a long update with bullet lists)
You: Did you read the style rules? No bullets, max 150 words.
```

After:

```text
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
- Claude cannot edit project instructions. You paste one line yourself.
- The skill also reads your saved preferences. Your personal rules can appear in the hard rules of the project. Read the draft before you say OK.
- If your project has no file-write tool, Claude gives you the text and you add the file yourself.
- Founder test only: the author used it in 6 of his own claude.ai projects. This is not a study.
- For Claude Code rule audits, Claude Code has its own built-in tools. This skill focuses on claude.ai Projects.

## Not affiliated

DidYouRead is an independent project. It works with Claude. It is not affiliated with or endorsed by Anthropic.

## License

MIT. See `LICENSE`.

## Made by

- Money Super AI: https://www.moneysuperai.com
- X: https://x.com/moneysuperai
