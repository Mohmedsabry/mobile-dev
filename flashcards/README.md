# Flashcards (Anki)

[interview-questions.txt](interview-questions.txt) has **1,201 cards**:
- every interview question from all 148 topic files,
- plus the 15 problems from the two system design practice sets.

Each card has 3 fields:
- **Front:** the question.
- **Back:** the file to check your answer against.
- **Tags:** the phase, for example `01-Kotlin-Mastery`. Practice-set problems also get the
  `design-problem` tag.

The files don't contain written answers to the questions. The card points you to the right file. This
is on purpose: answering out loud first, then checking, builds memory much better than reading an
answer.

## Import into Anki (5 minutes)

1. Install **Anki** on your computer (apps.ankiweb.net). For your phone, use **AnkiDroid** (Android,
   free), and sync both with a free AnkiWeb account.
2. In Anki: **File → Import**, then choose `interview-questions.txt`.
3. Check these settings:
   - **Note type:** Basic
   - **Deck:** create a deck called `DevMastery`
   - **Field separator:** Tab (detected from the file header)
   - Field 1 → Front, Field 2 → Back, Field 3 → Tags
4. Click **Import**.

## Use only the current phase

Don't study all 1,201 cards at once. When you start a phase:
1. In the browser (**Browse**), search `tag:01-Kotlin-Mastery` (or the current phase).
2. Select the cards and use **Cards → Change Deck** to move them into an active deck, for example
   `DevMastery::Active`.
3. Study only the active deck. Leave the other cards in a suspended or inactive deck until their phase.

**Settings:** 10–15 new cards per day, and keep the default review limit. That's about 10–15 minutes a
day, and it covers the README's spaced repetition rule automatically.

## When a card is hard

- Open the file and re-read the section.
- Write your own short answer on the back of the card (**Edit**). Your own words stick better.
- If a question is too vague for you, rewrite it or delete it. These cards are yours.

## Regenerate after editing files

The cards were generated from the `## Interview…` sections and `## Problem N:` headings. If you add
questions to the files later, ask Claude to regenerate this file, then import it again. Anki updates
existing cards when the Front field matches.
