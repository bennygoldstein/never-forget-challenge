<div align="center">

<a href="https://bennylabs.org/prizes/memory-in-the-weights/"><img src="never-forget.jpg" width="100%" alt="Never Forget Challenge: a mind that keeps learning without losing what it knew"></a>

# Never Forget Challenge

**Teach an AI new knowledge, round after round, and make it remember all of it: the new and the old. Everything it learns must live inside its own weights.**

An open AI Achievement by the [Benny Labs Foundation](https://bennylabs.org), a 501(c)(3) nonprofit.

[![Official page](https://img.shields.io/badge/Official_page-bennylabs.org-0f766e?style=for-the-badge)](https://bennylabs.org/prizes/memory-in-the-weights/)
[![Entries open](https://img.shields.io/badge/Entries-open-ca8a04?style=for-the-badge)](https://bennylabs.org/prizes/memory-in-the-weights/)
[![Discussion](https://img.shields.io/badge/Questions_&_scores-Discussions-134e4a?style=for-the-badge)](../../discussions)

</div>

---

## The challenge in one sentence

Teach your brain 10 lessons of made-up facts, one after another, with no notes on the side, and remember all of them at the end without losing everyday knowledge. **The score is the Never-Forget score. Higher wins.**

## Current records (Benny Labs)

Every level teaches the same 10,000 made-up facts. Only the number of lessons changes. Scores are the lower of the two official worlds.

| Level | Lessons | Facts per lesson | Everyday knowledge, start to end | Never-Forget score | Record holder | To take the record |
|---|---|---|---|---|---|---|
| 1 | 10 | 1,000 | 90.0 to 88.3 | **30.9** | Benny Labs, Dec 12, 2026 | **31.9 or more** |
| 2 | 30 | 333 | 90.0 to 85.0 | **22.9** | Benny Labs, Dec 11, 2026 | **23.9 or more** |
| 3 | 100 | 100 | 90.0 to 86.7 | **24.2** | Benny Labs, Dec 11, 2026 | **25.2 or more** |

The Level 1 record is a small open model (SmolLM2-135M; it does not grow). It answered 40.2% right on its oldest lessons (1 to 3), 50.0% on the middle ones (4 to 7) and 55.8% on the newest (8 to 10); chance is 25%. On the two official worlds it scored 30.9 and 32.8. Plain training scores 3.4. A brain that learns nothing scores 0.

**To set a new record:** a higher Never-Forget score in the same size class, by at least 1 point.

## How a round works

1. **Start.** You hand us your brain: one package at or under the starting size, plus your teaching program.
2. **Teach.** We give your teaching program a new lesson, for example 1,000 new facts and short skills. The facts are made up on purpose (invented places, people, rules and words), so no AI could already know them.
3. **Test.** Your brain answers questions about everything taught so far, asked in new wording, plus a fixed test of the general knowledge it had at the start.
4. **Repeat.** We run 10 rounds. Each round adds a new lesson. Your brain never sees the test questions.

## The one big rule

**No notes on the side.** When we test your brain, it may only use what is inside its own brain file. No databases, no saved lesson text, no internet and no search. After each lesson we delete everything your teaching program wrote. Only the brain comes back, and the judge loads it as an ordinary model.

Practicing old lessons is allowed, as long as the practice comes from the brain's own memory.

## How the score is measured

| What | Rule |
|---|---|
| Never-Forget score | The average share of correct answers over all lessons after the last round, corrected for lucky guesses (chance is 25%), times 100. Lesson 1 counts as much as lesson 10. |
| Old knowledge | The score is multiplied by the share of everyday knowledge kept, counted above guessing. Keep it all and nothing is lost; a brain that learns nothing scores 0. |
| Corrections | In later lessons some facts change (people move house). The test asks for the current fact. |
| Two worlds | Every entry is tested on two fresh worlds, and the lower score counts. |
| Size | Your brain may grow, but its final size is published next to your score. Records are kept by size class. |
| Teaching budget | Each round of teaching must finish within a fixed time on our standard machine (to be announced). |

## Ideas to explore

- Write each new fact into a small, separate part of the brain so it does not overwrite old ones.
- Grow new brain only where new knowledge needs room.
- Practice old lessons while learning new ones, without keeping the lesson text.
- Keep a fixed core and attach small learned pieces around it.

## How to enter

Send your entry through the [official page](https://bennylabs.org/prizes/memory-in-the-weights/), or write to the address listed there. Entries are open now; if a test or level is still being built, we keep your entry and test it as soon as it is ready.

**Your method can stay private.** Benny Labs can sign a non-disclosure agreement, test your entry on our own machine and keep the method to itself. The leaderboard then shows your name, score and a "Private method" badge, so anyone who wants to license your idea can reach you.

**No entry fee and no cash prize: the reward is the record**, with your name at the top of the board for everyone to see.

## Why it matters

People learn all their lives. Learning to cook does not make us forget how to read. AI is different: teach a finished model something new and it often loses something old. Most AI products work around this by keeping notes on the side and looking things up. This challenge asks for the real thing: new knowledge stored inside the brain itself.

## Rules can grow

This challenge is new. The starting size, the teaching time limit and practice lessons are still to be posted. As we learn from entries and tests, rules can change to close a gap, make a test fairer or add a level. Changes are announced on the official page with their date, and each entry is judged under the rules posted on the day it arrived. **Suggestions are welcome** in this repo's [Discussions](../../discussions).

---

<div align="center">

**More AI Achievements:** [Tiny Brain](https://bennylabs.org/prizes/tiny-brain/) · [Fastest Brain](https://bennylabs.org/prizes/fastest-brain/) · [Growing Brain](https://bennylabs.org/prizes/growing-brain/) · [Short Road](https://bennylabs.org/prizes/short-road/) · [Brain Splitting](https://bennylabs.org/prizes/brain-splitting/) · [Self-Teacher](https://bennylabs.org/prizes/self-teacher/) · [all challenges](https://bennylabs.org/prizes/)

[bennylabs.org](https://bennylabs.org) · [Research papers](https://bennylabs.org/research/) · [Hugging Face](https://huggingface.co/bennylabs)

</div>
