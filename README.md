# microcopy

A Claude skill for the words on a screen, in Ukrainian and English: headings, buttons, form labels and hints, errors, empty and loading states, onboarding, permission requests, confirmations, toasts, push notifications and paywalls. It writes new copy and reviews what you already have.

## What it does

- **Says what the product does.** In «Рахуй калорії за одне фото - це магія» it drops «це магія» and keeps what the app does.
- **Leaves working strings alone.** A clear button such as «Почати» stays, and the review says so in one line.
- **Keeps one voice.** One form of address (ти or ви) and one person for the product on every screen, notifications included.
- **Uses the user's words.** «Запис їжі», not «трекер»; "This was changed on another device", not "sync conflict".
- **Doesn't invent facts.** A number, a result or a claim with no source gets flagged, and the skill asks where it comes from.
- **Follows your voice file.** If the project has `.agents/voice.md`, the skill reads it first. Without one it writes plain copy and, on a task of two or more screens, offers to draft the file.

A review goes string by string: before, after, and one line on why.

## Install

1. Download this repository: **Code → Download ZIP**.
2. Unpack it and rename the folder to `microcopy`.
3. Put the folder in `.claude/skills/` at the root of your project, or in `~/.claude/skills/` to use it in every project.

Then ask Claude to check your onboarding copy, or type `/microcopy` with the strings or a file.

## The voice file

`.agents/voice.md` describes how your product sounds: who reads it, two or three traits, ти or ви, the words to use and to avoid, and where personality fits. The skill follows it, with clarity first: a trait shapes how a string sounds, never what it says. The template is in [references/voice-file.md](references/voice-file.md).

## What's inside

| File | What it holds |
|---|---|
| `SKILL.md` | The workflow, the rules and the review format |
| `references/elements.md` | Guidance for each element, from headings to paywalls |
| `references/ukrainian.md` | ти or ви, gender-neutral phrasing, the 2019 spelling rules, punctuation, numbers, common calques |
| `references/english.md` | Sentence case, plain words, buttons, errors, numbers, punctuation |
| `references/voice-file.md` | How the skill applies `.agents/voice.md`, and a template |

## License

[MIT](LICENSE)
