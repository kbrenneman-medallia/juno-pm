## 01 · Context
My email, my slack (a subset of prioritized DMs, channels, and projects/initiatives), and my calendar. Even then it misses things: doc-comment replies don't show up, and Gmail can hit a cap. It also reads some threads in full and others only as previews.

## 02 · Tools
On manual trigger and manual permission approval, it creates a page with 'needs you', 'context', 'FYI', 'already handled', 'noise', and 'what I skipped'. In this page it shows the source, a quick summary, whether it impacts a meeting for the upcoming day, a draft response that I can copy and reuse in the respective surface, to-dos, and questions for me.

## 03 · Loop
One pass per surface/context. It will deepen conditionally - it'll open a thread only if I'm mentioned, there's a question, or it's long. And it never retries a failed lookup.

## 04 · Memory
As written, the tool remembers nothing between runs. It works out the window from the weekday rule or from what I tell it. Persisting an open-items list would be the highest-value upgrade. config.md is static memory, which holds the channels and my user ID. It remembers where to look but not what happened last time.

## 05 · Permissions
It can read only the sources in my config, and each call needs my approval. It can never write anywhere, and drafts exist only as text. It also has guardrails: no drafts for legal, HR, compensation or security topics, and no copying customer PII. It does NOT send, post, label, or react.

## 06 · Verification
Every item cites its source and time. It reads full threads before summarizing. It marks uncertain items "Unsure, escalated" and tells me to check everything. What's missing is any way to measure whether it was right. That's mostly recall: I can't see what it missed. Two cheap fixes: have it list what it didn't read, and keep a weekly tally of items I ignored or that it buried.
