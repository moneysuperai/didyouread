# Changelog

## 1.2.2 - 2027-01-01
- Changed: the handoff sentence you paste in the old chat now also tells Claude to keep everything in the handoff file that is still true.
- Fixed: refresh adds the handoff step to the session-end section of older START HERE files and then gives you the handoff sentence.
- The session line for "Your Claude" did not change.

## 1.2.1 - 2027-01-01
- Fixed: an old line in one project's instructions no longer counts as the general session line, so people who update are offered the new line.
- Changed: the new-chat test also asks which files were read, so a skipped file shows up.
- Fixed: refresh adds the handoff file to the session-start list when it is missing.
- Added: in a project where Claude cannot save files, the skill tells you to add the handoff text yourself before the new chat.
- The two texts you copy and paste did not change.

## 1.2.0 - 2027-01-01
- Changed: one session line in your general Claude instructions now covers all projects. Before, you had to paste a line into every project.
- Added: the skill checks that the session line is in place and says so when it is missing.
- Changed: refresh also picks up new rules and new session-start files, not only the state and the file map.
- README: the session line is now an install step; it says that each project needs one setup; new section "Every time, before you start a new chat".
- Added: one sentence to paste in the old chat, so Claude saves everything to a handoff file before you open a new chat.
- Changed: after saving, the skill gives one thing at a time, not everything together.
- README: new sections for updating from an older version and for first use in Claude Code.
- The old "0. START" line from 1.1.0 still works.

## 1.1.0 - 2026-12-11
- Added: after saving or refreshing, the skill gives one test question for a new chat to check that the AI read START HERE.
- README: explains why the code execution setting is needed.
- README: new Uninstall section.
- README: Skills Directory security badge (Grade A).
- README: new "Made by" section with the Money Super AI site and X links.
- Docs: README hero line, before/after image, and a Check that it worked section.

## 1.0.0 - 2026-12-05
- First public version of the DidYouRead skill.
- README, MIT license, example START HERE file.
- README: clearer download step (do not unzip the file).
