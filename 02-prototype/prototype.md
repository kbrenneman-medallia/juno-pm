# Prototype · Day Starter

> Module 2 · Prototype. The working build that tests your idea, made with your build tool of choice.

Day Starter is a morning digest for a PM who works in GMT while most stakeholders don't. It turns "catching up" into "getting ahead": it reads everything since the last run, sorts it into tiers, and proposes replies, to-dos and meeting prep. The prototype applies the M1 skill-file method ([`01-prompting/skill-file.md`](../01-prompting/skill-file.md)) to this new use case. I wrote the skill file first, then built the prototype from it.

## Prototype link

- **Clickable prototype:** [`02-prototype/day-starter/index.html`](day-starter/index.html). It's a single HTML file with no dependencies, so download it and open it in a browser.
- **Skill file behind it:** [`02-prototype/day-starter/skill-file.md`](day-starter/skill-file.md)
- **Runnable skill:** [`02-prototype/day-starter/skill/`](day-starter/skill/). The same spec packaged as a Claude skill that runs read-only on live Slack, Gmail and Calendar data and fills this page's template. The personal watch list stays private.
- **Screenshot of the working flow:**

![Day Starter digest prototype: tier counts, a long-thread summary and today's calendar](day-starter/screenshot.png)

The prototype uses fictional sample data only. No real messages are in this repo.

## What it demonstrates

The flow it proves: **open one page in the morning and know in under a minute what needs you today, and why.**

- **Since-last-run window.** A Monday run covers the weekend on its own, with no fixed 24h cutoff.
- **Five tiers, each with a reason.** The tiers are Needs you today, Context for today, FYI, Noise (a count only) and Already handled. Every item states why it landed where it did.
- **Escalate when unsure.** An ambiguous Cc'd question is moved up to Needs you, not buried, and is labeled as escalated.
- **Proposed replies are marked DRAFT** and can be copied. Creating drafts in place in Gmail or Slack is visibly disabled until v2.
- **Long-thread summaries** show where the thread started, where it landed, what's still open and where you come in, plus seeded questions.
- **Calendar tie-in.** Each of today's meetings lists the overnight items that affect it and what to prep.
- **"What I skipped" and Coverage** are always shown, so the triage can be audited and gaps aren't read as "nothing happened."
- **Triage grading.** The user confirms or moves each item's tier and gets an agreement score. This is the v1 success measure from the brief.
- **Open questions made tangible:**
  - where the index lives (a private page, or a Slack DM to self)
  - when old items age out after PTO (an adjustable cutoff in back-from-PTO mode)

## Debrief

- **What worked:**
  - Writing the skill file before the UI. The tiers, the "why here" lines and the safety rules came straight from it, so the prototype and the eventual agent share one spec.
  - A follow-up live read-only run against real Gmail, Calendar and Slack, done outside this repo, confirmed the core approach. Reading full email threads, not search previews, made triage reliable. Spotting what I had already replied to or accepted removed a lot of clutter. Most items fell cleanly into To-line email versus channel traffic.
- **What broke / felt like a toy:**
  - The prototype runs on hand-written sample data. Drafts can't be saved in place, nothing is scheduled, and the last-run timestamp isn't stored.
  - In the live run, every Slack read needed its own permission approval. Reading all DMs and group DMs (100+ conversations) produced a flood of prompts, and I had to stop it.
  - The Slack connector can't see sidebar sections, so the must-watch list had to be picked by hand from 69 channel names. 19 of the 22 channels picked were empty for the window.
- **What I'd change next pass:**
  - Make the must-watch list explicit and short: named people for DMs, plus a handful of channels. That gives fewer reads, fewer prompts and a sharper digest.
  - Pre-approve only the read-only connector tools, so a run doesn't stall on prompts. Send, post, draft and label stay gated.
  - Store the last-run timestamp, render the live digest into this same page layout (kept private, never committed), and grade triage on real days before building v2 drafts.

_AI-generated drafts and summaries need human review before use._
