# Day Starter skill

The runnable version of the Day Starter prototype. It's a Claude skill that reads my must-watch Slack conversations, Gmail and today's calendar, then returns a private digest page built from the prototype's layout.

| File | What it is |
|---|---|
| [`SKILL.md`](SKILL.md) | Instructions: role, window, read steps, triage tiers, data handling, output format |
| [`config.example.md`](config.example.md) | Template for the private watch list (DMs, group DMs, channels) |
| [`assets/template.html`](assets/template.html) | The prototype page. The skill replaces the data block between `DATA:START` and `DATA:END` on each run |

## Use it

1. Copy `config.example.md` to `config.md` and fill in your IDs. `config.md` is git-ignored. Don't commit it.
2. Zip the folder (with your `config.md`) and upload it as a skill in Claude (claude.ai). The same folder also works as a Claude Code skill.
3. Say "run my Day Starter". Add "since Friday 10:30" to change the window.
4. On the first run, allow only the read tools (Slack read, Gmail search/read, Calendar list) to run without asking each time. Keep send, post, draft and label tools on ask.

## What changed after the first live run

- An explicit, short watch list with conversation IDs, instead of reading every DM and channel. Most channels and group DMs were empty, and each read cost an approval prompt.
- Personal messages are counted under "What I skipped", not summarized.
- No drafts for legal, privacy or HR items.
- Unreachable conversations are listed as coverage gaps, not retried.

Read-only by design. Drafts are text in the digest, never sent. AI-generated output needs human review before anyone acts on it.
