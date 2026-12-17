---
description: Use when the user wants a task, ticket, spec, document or topic explained in zoom levels, or is faced with long source material and needs the big picture before the detail. Triggers include "powers of five", "zoom 5 to zoom 1", "zoom out", "zoom in", "break this down in zoom levels", "explain this from far away", "zoom doc".
---

# Powers of Five

One subject, explained five times, from far away to the original. The reader starts at Zoom 5 and
stops at the level where they know enough.

**Core rule:** every level tells the whole story again from the start, closer up. Levels differ in
distance, not in topic. So there is no "decisions level" or "sources level".

## 1. Collect the sources

Read everything the subject rests on before writing: the ticket with its comments, linked docs with
their comment threads, the chat or call where it was agreed, and the code it touches. Follow links.

Save each source to a file as you read it. Zoom 1 is built from those files.

## 2. Write the levels

| Level | Name | Contains | Length |
|---|---|---|---|
| 5 | From far away | What it is and what has to be done | 1 or 2 short sentences, 35 words in total |
| 4 | The short version | Why it exists, what we will do, the one thing that could change the plan | About half a page |
| 3 | The pieces | The parts and how they fit, what is in and out, what could go wrong | About 1 page |
| 2 | The details | Every part worked out: steps, numbers, what exists already, where the sources disagree, open decisions | 2 pages or more |
| 1 | The original | Every source, complete and word for word | As long as it is |

- Write them in the order 5, 4, 3, 2, 1, under headings like `## Zoom 4: The short version`.
- Each level opens with a plain sentence that says what this is, as if the reader skipped the levels
  before it. Explain a term the first time each level uses it.
- Each level from 5 to 2 is longer than the one before it. Everything in a level is also in the next
  one, with more detail. If Zoom 3 comes out longer than Zoom 2, move its detail down.
- Zoom 5 is one thought a stranger understands when it is read aloud: what we build, and for whom.
  Add a second sentence for the single most important fact, such as "this does not fit the deadline".
  Example: "We let customers change their delivery address after they order. It takes about two
  weeks, unless the warehouse system has to change too." Everything else starts at Zoom 4.
- Mark what is yours. Estimates, proposals and guesses are labelled as such in Zoom 5 to 2.
- Where sources disagree, quote both sides with their source and leave the choice to the reader.
  You may add a proposal.

## 3. Build Zoom 1 by copying

Zoom 1 is the source material itself, so paste it in with a command (`cat`, a script). Retyping it
turns into summarising.

- One subheading per source: what it is, where it lives, the date you read it.
- Keep comments and replies with their authors, next to or below the text they belong to.
- Keep mistakes, outdated parts and contradictions as they are.
- If a source can't be opened, give it a subheading anyway, with its link and the words "Not read",
  and say in Zoom 2 what that leaves uncertain.
- If something must be left out (a secret, a remark about a person in a file others will read), put
  `[shortened: reason]` in its place and tell the user.

## 4. Check before delivering

1. Zoom 5 is at most 2 sentences and 35 words. Count both.
2. Zoom 5 < 4 < 3 < 2 in words. Run `wc -w`.
3. Every non-empty source line is in Zoom 1. Check with a script, not by eye.
4. Every number in Zoom 5 to 2 is in Zoom 1 or is marked as yours.

## Delivery

Use the format the user asked for. Otherwise write one Markdown file per subject and show Zoom 5 in
the chat. Several subjects means several documents, each with its own five levels.

For PDF or e-ink (reMarkable, Kindle): start each level on a new page, and put a five-step bar at the
top that shows the current level. Look at the rendered pages before sending them.
