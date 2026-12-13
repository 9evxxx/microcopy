# English

Rules for English interface text.

## Case

- Sentence case everywhere, buttons and titles included: "Notification settings", "Delete account".
- Use title case only if the project already uses it consistently for an element type; then keep it.

## Plain words

Prefer the short, common word:

| Instead of | Write |
|---|---|
| utilize | use |
| commence, initiate | start |
| assist, facilitate | help |
| obtain, receive | get |
| require | need |
| approximately | about |
| additional | more |
| prior to | before |
| in order to | to |
| at this time | now |
| terminate | end, stop |

- Use the user's terms for things, not the internal ones: "meal", not "food entry object".
- Name actions with one verb where one exists: "turn on", not "enable the activation of".

## Addressing the user

- Talk to the user as "you".
- The product speaks as "we" or impersonally, as the voice file says. Don't switch between screens.
- Possessives are often unnecessary: "Settings", not "Your settings". If you do use them, use "your" throughout; don't mix it with "my".
- Gender-neutral by default: "they", "people", "everyone". No "guys".

## Buttons and actions

- Start with a verb, and add the object when the verb alone is vague: "Save", "Save meal", "Delete account".
- "OK" fits only when the dialog asks nothing. "Submit", "Yes" and "No" almost never fit.
- On touch screens write "tap", not "click". "Select" works on any device.

## Tone words to drop

- "please" (except when you ask for real patience: "Please wait while we restore your data"), "sorry" (except when the product cost the user something), "oops", "uh-oh".
- "simply", "just", "easy", "obviously": they make people feel slow when it isn't easy for them.
- "successfully": "Saved" says it.

## Errors

- Lead with what happened in plain words, then the fix: "Can't connect. Check your internet and try again."
- "Couldn't…" and "Can't…" read better than "Failed to…" or "Error:".
- Avoid "invalid", "illegal", "forbidden", "fatal". Describe what's wrong with the input instead.

## Contractions

- Use the natural ones: you'll, we'll, can't, don't, it's.
- Spell out "not" when it's the word that matters: "Do not close the app while it's updating."

## Numbers and units

- Digits for counts, amounts and times: "3 meals", "5 min".
- Thousands with commas: "12,500 steps". Decimal point: "72.5 kg".
- A space between number and unit, none before %: "250 kcal", "1.5 L", "15%".
- Ranges with an en dash and no spaces: "5–10 min".
- Let the platform format dates and times for the locale.
- Plurals through the i18n library: "1 meal", "2 meals". Never "meal(s)".

## Punctuation

- No period after buttons, labels, headings, menu items or a one-sentence message. When a text has two or more sentences, each ends with a period, the last one too.
- Curly quotes and apostrophes: “ ” ’.
- Ellipsis "…" for something in progress: "Saving…".
- At most one exclamation mark in a flow, and never in an error.
- Dash and spelling (US or UK) follow the project. With no precedent, use US spelling and an unspaced em dash.

## Accessibility

- Link text says where it goes: "Read the subscription terms", not "click here".
- Don't refer to color or position alone: "the red button", "the link on the right".
- Avoid idioms if the text will be translated.
