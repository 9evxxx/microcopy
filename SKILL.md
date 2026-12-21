---
name: microcopy
description: "Write, edit, review and localise text in Ukrainian, Russian and English. Interface copy: headings, buttons, form hints, errors, empty and loading states, onboarding, permission requests, confirmations, toasts, pushes, paywalls. Running text: articles, posts, emails, announcements, chat messages. Replaces praise with facts, leaves working text alone, keeps one voice, never invents facts, follows the project voice file .agents/voice.md. Use whenever the task is about the words on a screen or in a text, even if the user never says 'copy': 'write the text for this screen', 'what should this button say', 'fix this error message', 'edit this', 'sounds like AI', «напиши тексти для екрана», «як підписати кнопку», «текст пуша», «відредагуй», «прибери воду», «напиши відповідь», «напиши тексты для экрана», «как назвать кнопку», «текст ошибки», «отредактируй», «убери воду», «звучит как ИИ», «напиши ответ». Also runs as /microcopy."
license: MIT
metadata:
  version: 2.1.0
---

# Microcopy

Interface text has one job: help a person see where they are and do the next thing.
Write and review every string with that job in mind.

The skill also writes and edits running text: articles, posts, emails, announcements, chat messages. The rules below apply there too, with the changes listed in "Running text".

Languages: Ukrainian, Russian and English. A Russian request about a Ukrainian screen gets Ukrainian strings. Never let Ukrainian and Russian words mix in one text.

When invoked as `/microcopy` with text or a file path, review that text. With nothing attached, ask for the strings, the screen or the text.

## Load what you need

| When | Read |
|---|---|
| Always, first | `.agents/voice.md` in the project root, if it exists |
| Any Ukrainian string | `references/ukrainian.md` |
| Any Russian string | `references/russian.md` |
| Any English string | `references/english.md` |
| An article, post, email, announcement or chat message | `references/longer-text.md` |
| A specific element (button, error, push, paywall…) | its section in `references/elements.md` |
| `.agents/voice.md` exists | `references/voice-file.md`, section "Applying it" |
| The user accepts your offer to draft a voice file | `references/voice-file.md`, the rest |

## Workflow

1. **Voice.** Look for `.agents/voice.md`. If it exists, read it before anything else and follow it. If it doesn't, write plain, clear copy without added personality. When the task covers two or more screens, offer once, in the last line of your answer and in the user's language, to draft the file. Never wait for an answer before doing the work, and don't repeat the offer in the same conversation.
2. **Facts.** Find out what the screen really does: what each button triggers, what gets saved, limits, prices, timings. Use only facts from the user, the code, the design or the existing copy. Where a fact is missing, put a placeholder (`{ціна}`, `{price}`) and ask.
3. **Context.** For each string, know the element (heading, button, error…), the moment (first launch, after a failure, before a payment) and the space it has (a button, a push title, a two-line heading).
4. **Consistency.** On a multi-screen task, check how the screens address the user (ти or ви; ты or вы; you), how the product refers to itself (ми, я, or impersonal) and which terms repeat. The voice file decides; where it is silent or missing, follow what most screens already do. If they split evenly, choose by the language file, use that form everywhere and list it as an open question. This check is for you: report only the strings that break the pattern. Also give each screen its own job, so two screens don't say the same thing.
5. **Write or review** by the rules below.
6. **Check** the result against the list at the end before you answer.

## Rules

1. **Say what it does, not how good it is.** Words that grade the product ("magic", "effortless", "the best", «неймовірно», «ідеально», «магія») give the user nothing to check. Replace them with the action or the result: what the user does, what the app does in return, what they end up with. Test: if the sentence would fit any app, it says nothing about this one.
   - «Найкращий спосіб керувати витратами» → «Усі витрати за місяць на одному екрані»
   - "Budgeting has never been easier" → "See where your money went this month"
2. **Leave working strings alone.** If a string is clear, true, fits its space and the voice, keep it and say so in a few words. Don't rewrite for taste, to look thorough, or to swap a word for a synonym. When a string does need changing, fix every real problem in it and keep everything else.
3. **One voice across screens.** The same form of address everywhere (all ти or all ви, all ты or all вы), the same grammatical person for the product (if it speaks as «ми» on one screen, it never says «я» on another), one name for each thing, one verb for each action. Fix the screen that breaks the pattern, not the pattern.
4. **The user's words, not ours.** Name things the way users say them out loud. Internal feature names, marketing coinages and technical terms give way to the plain thing: «трекер» → «запис їжі», «дашборд» → «огляд», "sync conflict" → "This was changed on another device".
5. **Never invent facts.** Don't add numbers, percentages, durations, results, reviews, health claims, guarantees, prices or features that nobody gave you. What the product does, as its code or copy shows, counts as fact, figures included: a timing or a count already in the product's copy stays, with an open question if it looks doubtful. Outcomes for the user, research and statistics need a source. Comparatives and promised outcomes («легше схуднути», "see results faster") are claims too. When existing copy makes a claim without a source («9 з 10 користувачів знаходять житло за тиждень»), flag it, ask where it comes from, and offer a version that works without it. Don't keep it silently, and don't supply a source yourself.
6. **Clarity first, personality second.** Personality may season a clear string; it never replaces what the string says. A voice trait such as "magic" describes how the product should feel; it puts the word on screen only when the voice file explicitly allows the word. No jokes, puns or cheerfulness in payments, data loss, privacy or health warnings, nor in errors unless the voice file explicitly allows personality there.
7. **Short, with the point first.** One idea per string. The key words come first. Cut filler: please, simply, just, successfully, «будь ласка», «просто», «успішно», «Ви можете».
8. **Always a next step.** Errors, empty states, permission requests and dead ends tell the user what to do now, and the button names that action.
9. **No pressure, no blame.** Don't blame the user for an error, don't shame them out of a choice ("No thanks, I like wasting money"), don't make up urgency or scarcity.

## Running text

For anything longer than a screen string, and for messages to people, follow `references/longer-text.md`. What changes against the interface rules:

- **Settle the reader and the point first.** Work out who reads it and what they should know or do afterwards. When neither the draft nor the request shows it, ask one question.
- **The author's voice comes first.** Match the samples or the draft you were given. `.agents/voice.md` applies only when the product is the one speaking.
- **Rules 1–5 hold in full.** Rule 8 (a next step) applies only when the text asks the reader for something. An honest opinion in the author's name is not a grading word; praise nobody stands behind is.
- **Length limits for buttons and headings don't apply.** The text is as long as its content needs.
- **The output is the text.** Use the string-by-string format below only for screens; for running text use the two modes in `longer-text.md`.

## Reviewing screens

Go string by string, grouped by screen, in the order the user gave them. Decide for each: keep or change.
Write the labels in the language of the conversation; in Ukrainian: «Було», «Стало», «Чому», «залишити», «Відкриті питання», «(голос: …)», and element names such as «заголовок», «текст», «кнопка»; in Russian: «Было», «Стало», «Почему», «оставить», «Открытые вопросы», «(голос: …)», «заголовок», «текст», «кнопка».

A changed string:

```
**O-03 · heading**
Before: «…»
After: «…»
Why: <one line: what was wrong and what the new version does>
```

A kept string, on one line:

```
**O-03 · button** — keep «Далі»: clear, same as the other screens.
```

- A string the screen needs but doesn't have: "Before: none" («немає», «нет»).
- A string with parts (a push title and body, a dialog with buttons): list the parts under "After".
- A string that contains quotes goes without the outer quotes, so it can be pasted as is.
- "Why" names the main problem. If a spelling or typography slip also went away (a spaced hyphen, a word split wrongly), add it in a few words so it isn't repeated elsewhere.
- For a claim without a source, the "After" leaves the claim out and "Why" says which source is missing. If the whole string is the claim, write "remove" («прибрати», «убрать») when the screen works without it. If the screen still needs the string (a heading usually does), write a replacement from facts the product's copy already states; if that repeats another screen, keep it as a stopgap and ask what this screen is for.
- When the voice file shaped a change, say so in "Why" (voice: …).
- When nothing needs changing, say that in one line and stop.
- After the strings, add **Open questions** only if facts are missing: a source, a price, what a button triggers, what a screen is for. One line each.
- No preamble, no recap of the rules, no closing summary.

## Writing new screen copy

- Give one recommended string per slot, ready to paste. Add one alternative only for a real trade-off (shorter vs more explicit), with a few words on when to pick it.
- For several strings, use a short list or table: element, string and, where space is tight, the length in characters.
- Use placeholders for facts you don't have. Never fill them in yourself.
- When localising, carry over the meaning and the job of the string, not its words, then check it against the language reference.

## Before you answer

- Every new or changed string says something concrete the user can see or do.
- No fact, number or claim appears that the user didn't give you.
- Strings that already worked are marked keep, not rewritten.
- One form of address and one product person across all strings.
- The voice file is followed where it exists, and clarity still wins over it.
- The language rules hold: quotes, apostrophe, dashes, numbers, capital letters. No word from a neighbouring language slipped in.
- Each string fits its place: a button in one to three words (a few more when it names a trial or an object), a push title in one short line.
- Running text: the main point is easy to find, nothing repeats, and it still sounds like its author.
- The answer is short: strings or text first, open questions after, then at most one line about the voice file (the offer to draft it, or what it leaves unsettled). Nothing else.
