# Elements

Guidance per interface element. Read only the section you need.
Ukrainian examples use the ти form unless noted; switch to ви if the project uses it.
The rules are the same for Russian: write the string by `russian.md` instead of translating the Ukrainian example word for word.

## Headings and body text

- A navigation title names the place in a word or two: «Налаштування», «Щоденник», "Settings".
- A heading on onboarding, an empty state or a dialog states the point: what the user gets or does here.
- The body adds what the heading can't hold: a condition, a consequence, how it works. If it repeats the heading, cut it.
- One or two sentences. Anything longer belongs on a help screen.
- No period after a heading. A question keeps its question mark.

## Buttons and links

- Name the result with a verb: «Зберегти страву», «Видалити акаунт», "Save meal", "Delete account".
- Ukrainian buttons take the infinitive or a short word like «Далі», «Готово». That keeps them the same under ти and ви.
- A label must make sense on its own, because screen readers read it alone. Avoid «Так» / «Ні», "Submit", "Click here", and "OK" where there is an action to name.
- One action, one label across the product. Don't mix «Далі», «Продовжити» and «Наступний крок» in a flow.
- The primary button is what the screen is for. The secondary is the way out: «Не зараз», «Скасувати», "Not now".
- If a button starts a payment or something irreversible, its label says so: «Оформити підписку», «Видалити назавжди».
- Link text says where it leads: «Умови підписки», not «тут» or «за посиланням».

## Forms

- Label: a short noun phrase above the field, always visible: «Вага, кг», «Електронна пошта». A placeholder is not a label; it vanishes once the user types.
- Placeholder: an example of the format, or nothing: «Наприклад, 72,5».
- Hint: the rule, shown before the user breaks it: «Щонайменше 8 символів».
- Validation: say what to fix, using the label's words, next to the field, after the user leaves it, not on the first keystroke.
  - «Невірний формат» → «Введи пошту повністю, наприклад name@example.com»
  - "Invalid value" → "Enter your weight in kilograms, for example 72.5"
- Mark the few optional fields «(необов’язково)» instead of starring every required one. Ask only for what the app needs.
- Keep everything the user typed when an error appears.

## Errors

What happened, in the user's terms, plus what to do now. Add the cause only if it helps them act. If the voice file says errors start with the action, put the action first.

- No codes, exception names or system words in the main text. If support needs a code, show it small, after the message.
- No blame: «Ти ввів неправильний код» → «Код не підходить. Перевір його в SMS або надішли новий.»
- Not generic. «Щось пішло не так» on its own is a last resort; add what still works and what to try.
  - «Помилка мережі» → «Немає з’єднання. Перевір інтернет і спробуй ще раз.»
  - "Network error" → "Can't connect. Check your internet and try again."
- No «Упс», no "Oops", no jokes. Apologise only when the product cost the user something: lost data, a failed payment.
- The button is the fix: «Спробувати ще раз», «Змінити пошту». When the user has nothing to fix, because the app has already handled it, «ОК» / "OK" is right; don't swap it for «Зрозуміло».

## Empty states

- Say what will appear here and how to make it appear, then offer the button.
  - Heading «Поки що жодної страви», body «Сфотографуй першу, і вона з’явиться в щоденнику», button «Додати страву».
- Tell the three cases apart: first use (teach), no results (suggest another query or filter), everything done (confirm it: «Усе прочитано»).
- Never show "nothing here" before loading has finished.
- For no results, repeat the query and give a way out: «За запитом «гречка» нічого не знайшли. Спробуй іншу назву або додай страву вручну.»

## Loading, progress and success

- If a wait is noticeable, name what is happening: «Розпізнаємо страву…», "Reading the photo…". Use the single ellipsis character.
- Don't promise durations you can't guarantee.
- Confirm success briefly, in an impersonal form: «Збережено», «Страву додано», "Meal saved". Drop «Успішно».
- Skip the message when the result is already visible on screen.
- Celebrate only real milestones the user cares about, and only once.

## Onboarding

- One idea per screen: a heading that says what the user gets or does, a short body, one button.
- Show real actions and outcomes. No self-praise, no claims about results without a source.
- Ask only for data the app needs now, and say why right where you ask: «Зріст і вага потрібні, щоб порахувати твою денну норму».
- One forward label between screens («Далі»). The first and the last screen may have their own («Почати»).
- Offer «Пропустити» on any step that isn't required.

## Permission requests

Two texts: the app's own screen before the system dialog, and the purpose string inside it (iOS `NS…UsageDescription`, Android rationale). Both say what the access is for, in terms of the user's benefit, and both must be true.

- «Дозволь доступ до камери, щоб фотографувати страви» / "Allow camera access to photograph your meals".
- Ask at the moment of need, such as the first tap on the camera button, not on first launch.
- If the app still works without the permission, say how: «Без доступу страви можна додавати вручну».
- The main button on the app's own screen opens the system dialog. Give it the app's usual forward label, «Далі» or «Продовжити» / "Continue", never «Дозволити» / "Allow": that is the system's button, and the choice is made there.
- The second button depends on the platform. iOS: none, and no other way to leave the screen; the user declines in the system dialog. Android: a neutral «Не зараз» / "Not now", so the user can go on without the permission. If the app ships on both, mark that button as Android only.
- Purpose strings: one plain sentence naming the specific use. App review can reject vague ones.

## Confirmations and destructive actions

- Ask for confirmation only when an action is hard to undo. Otherwise act at once and offer «Скасувати» / "Undo" in a toast.
- The heading is the action with its object: «Видалити страву?», "Delete this meal?". «Ви впевнені?» and "Are you sure?" ask nothing useful.
- The body says exactly what will be lost and whether it can come back: «Страва зникне з щоденника. Відновити її не вийде.»
- Buttons name the outcomes: «Видалити» and «Скасувати», "Delete" and "Cancel". The destructive button repeats the verb from the heading. Never «Так» / «Ні».
- For account deletion, list what disappears and say what happens to an active subscription.

## Toasts and snackbars

- One short line about what just happened, plus at most one action: «Страву видалено · Скасувати».
- Nothing the user must read to continue. Blocking errors go into the screen or a dialog.
- Impersonal past: «Нагадування вимкнено», "Reminder turned off".

## Notifications and push

- One notification, one useful thing for this user: a reminder they asked for, a result that's ready, a change to their data. No "We miss you".
- Title: the point in a few words. Body: the detail or the action. Assume only the first line gets read.
- Keep the product's usual address and person; a push speaks in the same voice as the app.
- Counts and results come from real data through variables, with proper plural forms: «Сьогодні записано {n} страв». Never invent a streak or a result.
- The request to allow notifications says what they'll be about, and comes after the user has seen the app work: «Нагадаємо про їжу в час, який ти обереш».

## Paywall

- Lead with what the user gets: concrete features they'll use, not adjectives.
- Next to the button, state the terms plainly: price, billing period, trial length, when charging starts, how to cancel. Take them from the real store setup; until then use placeholders: «Безкоштовно {період}, далі {ціна} на рік».
- The button names what the tap starts. With a free trial, say that it's free: «Спробувати {період} безкоштовно», or «Спробувати безкоштовно» where space is tight; "Try for free". Without a trial: «Оформити підписку», "Subscribe".
- The way out is visible and neutral: «Не зараз», "Not now". No shaming, no timers or "today only" unless that is literally true.
- Keep «Відновити покупки» / "Restore purchases" in view.
- Store rules for subscription wording change; check the current App Store and Google Play requirements instead of relying on memory.
