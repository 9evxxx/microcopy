# The voice file

A project can describe its voice in `.agents/voice.md` at the project root. Read it before writing or reviewing any string.

## Applying it

Work in this order: facts, then clarity, then voice. The voice decides how a clear, true string sounds; it never decides what the string says.

- **Turn traits into choices.** A trait like "light" or "calm" shows in verbs, rhythm and sentence length, not in adjectives about the product. "Magic" or "effortless" means the user sees things happen without work: «Квитки вже в гаманці» shows it; the word «магія» only claims it.
- **A trait is a feeling, not a vocabulary.** Grading words stay out of the copy even when the voice names them: a brand built on magic still doesn't call itself magical. Use a trait word on screen only if the file explicitly allows the word itself (a line such as «Магія: трохи, як приправа» does), and then at most once per screen, next to a string that already says what happens.
- **Spend personality by the moment.** More room on success, empty states and onboarding; none in payments, deletion, privacy and health. Errors stay plain unless the voice file explicitly allows personality in them; then the error still opens with what to do. A rule about how errors are built («спершу що робити») is not such a permission. If the voice file sets its own budget, follow it.
- **Changed strings carry the voice.** When you write or rewrite a string, season it where the moment allows. A string that works but breaks the file (wrong address, a banned word, a tone the file rules out) needs a change; a string that merely could sound more on-brand stays as it is.
- **Address and person** come from the file. Apply them to every string, pushes included.
- **Word lists** are binding: use the listed words, replace the banned ones even in strings that are otherwise fine.
- **When the voice and clarity conflict,** clarity wins. Say so in the "Why" line: "voice asks for X; kept it plain because Y".
- **When the voice file is silent** on something (say, which person the product speaks in), follow what most screens already do, and mention once, in the last line of the answer, that the file could settle it.
- Platform rules (system permission dialogs, store requirements) win over the voice.

## Offering to draft it

When there is no voice file and the task covers two or more screens, end the answer with one line such as: "There's no `.agents/voice.md` yet. Want me to draft one from these screens?" Offer once per conversation and don't hold the work for it.

If the user agrees:

1. Infer what you can from the existing screens: form of address, how the product refers to itself, recurring terms, how much personality the copy already has.
2. Ask only what the screens can't answer, three questions at most (usually: the feeling the product should leave, and words that are off-limits).
3. Fill in the template below, keep it under about 40 lines, show it, and save it only after the user approves.

## Template

```markdown
# Voice

## Who reads our text
<one or two lines: who the users are and in what situation they open the app>

## Traits
<two or three traits, each as "this, not that">
- <trait>: <what it looks like in a string>, not <the failure next to it>

## Address
<keep only the languages the product has>
- Ukrainian: <ти | ви>
- Russian: <ты | вы>
- English: you

## The product speaks as
<ми / мы / we | impersonal | я / I (then name the character)>

## Words
- Use: <the user's names for key things>
- Avoid: <internal terms, overused words, words that clash with the brand>

## Personality
- Allowed in: <e.g. success messages, empty states, onboarding>
- Never in: <e.g. errors, payments, deletion, health>
- How much: <e.g. one light touch per screen at most>

## Errors
<how errors open: with what to do, or with what happened>
```
