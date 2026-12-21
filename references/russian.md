# Russian

Rules for Russian interface text, by the current spelling rules and usage. The last section covers running text.

## Addressing the user: ты or вы

- **вы** is the safe default: broad audiences, money, health, documents. **ты** suits friendly consumer apps when the project chooses it.
- Write «вы» with a small letter in the interface, pushes and newsletters. The capital «Вы» belongs in a letter to one person.
- Instructions follow the chosen form: «Выбери зал» / «Выберите зал».
- Buttons take the infinitive or a short word, the same under both forms: «Оформить заказ», «Далее», «Готово». A one-time action is perfective («Сохранить»), a lasting setting imperfective («Получать напоминания»).

## How the product speaks

- **мы**: a team behind the product. The pronoun can often go: «Отправим код на почту».
- **impersonal**: shortest and neutral. «Код отправлен», «Изменения сохранены».
- **я**: only a character the voice file defines. The past tense gives that character a gender («я нашёл / нашла»), so the file has to set it.
- The short participle agrees with its noun: «Заказ отменён», «Запись отменена», «Напоминание отменено», «Данные удалены». With a variable the ending can go wrong: «{название} добавлен» → «Добавлено: {название}».
- A stored name comes in the nominative and won't decline, so build the phrase around it: «Велосипед у {имя}» → «У кого велосипед: {имя}».

## Gender-neutral phrasing

The singular past tense and short adjectives mark gender: «ты выбрал / выбрала», «готов / готова», «уверен / уверена». When the user's gender is unknown:

- Talk about the thing: «Ты выбрал тариф» → «Тариф выбран»; «Ты прошёл 5 уроков» → «Пройдено уроков: 5».
- Use the present or the future: «Готов начать?» → «Начнём?».
- With «вы» these forms are plural and therefore neutral: «вы выбрали», «вы готовы».
- The same goes for other people: «{имя} оставил комментарий» → «{имя}: новый комментарий».
- No slashes or brackets: not «выбрал(а)», not «готов/-а».
- If the profile stores the gender, use it consistently. «Участница» and «ученица» are settled words; «авторка» and the like divide readers, so use them only if the project already does.

## Capital letters

- Capitalise only the first word and proper names: «Способы оплаты», «Удалить аккаунт».
- Days, months and languages take a small letter: «среда», «август», «русский».
- After a colon, a small letter unless a proper name or a quote follows.
- Brand names stay as their owners write them. No ALL CAPS for emphasis.

## Punctuation

- Quotes: «…»; inside quotes: „…“. Straight "…" only in code.
- Dash between parts of a sentence: «—» with spaces: «Пароль — не короче 8 символов». A spaced hyphen is a typo.
- Ranges: an en dash without spaces, «5–10 мин», or words: «от 5 до 10 мин».
- No period after buttons, labels, headings, menu items or a one-sentence message. In a text of two or more sentences, each ends with a period.
- Ellipsis is one character: «Загрузка…».
- A comma goes before «что», «чтобы», «который», «если», «когда» when they start a clause: «Введите почту, чтобы получить чек».
- No comma after an opening phrase of time or place; that is an English habit: «После оплаты, билет придёт на почту» → «После оплаты билет придёт на почту».
- Exclamation marks: rarely, never in errors.

## Spelling

- **ё**: either everywhere or only where the word could be misread («всё» / «все», «узнаём» / «узнаем»). Follow the product; in a new one, write it everywhere. Keep people's names as they write them.
- «-ться» only in the infinitive: «Черновик не сохранится», but «может не сохраниться».
- «В течение часа», not «в течении»; «по окончании срока», not «по окончанию».
- «Аккаунт» has two к, «офлайн» one ф.
- One word with видео-, фото-, аудио-, авто-: «видеоурок», «автосохранение». A hyphen with онлайн-, офлайн-, веб- and usually мини-: «онлайн-оплата», «офлайн-карта», «веб-версия».

## Numbers and units

- Decimal comma: «1,5 л». Thousands: a non-breaking space from five digits on, «12 500 шагов»; four digits usually stay together, «2500 ккал».
- A non-breaking space between number and unit: «30 мин», «2 ч».
- No period: г, кг, мл, л, м, км, ккал, с, мин, ч, млн, млрд. With a period: «тыс.», «руб.».
- Percent: «15 %» and «15%» both occur. Pick one for the product.
- Currency after the number, and always the product's own: «199 ₴», «12 €», «500 ₸», «199 ₽». Russian text doesn't mean roubles; if the currency is unknown, use «{цена}» and ask.
- Time: 24-hour, «08:30». Dates: «13 декабря», «13.12.2026». Use the platform's formatter with the product's locale: `ru-RU`, `ru-UA`, `ru-KZ`.
- Plurals have three forms, and adjectives change too: «1 новое письмо», «2 новых письма», «5 новых писем»; «21 новое письмо», «11 новых писем». Use the plural rules of the i18n library, never «письмо(-а)». After a fraction, the genitive singular: «1,5 стакана».
- Counts, amounts and times are written in digits, except at the start of a sentence: «Три занятия в неделю».

## Natural Russian

| Instead of | Write |
|---|---|
| осуществить оплату, произвести оплату | оплатить |
| выполнить вход, авторизоваться | войти |
| пройти регистрацию | зарегистрироваться |
| в случае возникновения ошибки | если возникла ошибка |
| произошла ошибка при отправке | не удалось отправить |
| отсутствует подключение | нет подключения |
| не представляется возможным | нельзя, не получится |
| на данный момент | сейчас |
| данный файл | этот файл |
| оплатить за подписку | оплатить подписку |
| согласно правил | по правилам, согласно правилам |
| функционал | функции, возможности |
| загрузить (to the device) | скачать; «загрузить» is for sending a file to the service |

Calques from English:

- «Вы можете изменить это позже» → «Это можно изменить позже».
- «Ваши настройки» → «Настройки». «Введите ваш адрес» → «Введите адрес», or «свой адрес» when it matters whose.
- «Пожалуйста, введите номер» → «Введите номер».
- «Успешно отправлено» → «Отправлено».
- «Ваш платёж был обработан» → «Платёж прошёл».
- «Продолжить с Google» → «Войти через Google».
- «Упс!», «Вау!» → nothing.
- Team slang stays off the screen: «юзер» → «пользователь», «фича» → «функция», «апдейт» → «обновление», «залогиниться» → «войти», «тапнуть» → «нажать», «скроллить» → «листать».

## Russian and Ukrainian side by side

Never mix the two in one string. Search the Russian file for і, ї, є, ґ, and the Ukrainian one for ы, э, ъ, ё. An apostrophe inside a Russian word is a leftover too, except in foreign names.

| Meaning | Ukrainian | Russian | Trap |
|---|---|---|---|
| week | тиждень | неделя | Ukrainian «неділя» is Sunday |
| time; hour | час; година | время; час | «час» means time in Ukrainian, an hour in Russian |
| 2 hours, short | 2 год | 2 ч | Russian «год» is a year |
| at 8:30 | о 8:30 | в 8:30 | the preposition gets copied |
| email message | лист | письмо | Russian «лист» is a sheet |
| turn on, off | увімкнути, вимкнути | включить, выключить | «включити» is wrong only in Ukrainian |
| cancel | скасувати | отменить | «відмінити» is a Russism |
| entry deleted | запис видалено | запись удалена | the Russian form agrees with the noun |
| we thank you | дякуємо вам | благодарим вас | dative, accusative |

## Length

Russian usually takes more space than English. Check buttons, tabs and push titles on the smallest supported screen. Pick a shorter word («Далее», not «Продолжить») instead of an abbreviation like «настр.».

## Common interface words

Get started — Начать · Next — Далее · Done — Готово · Skip — Пропустить · Cancel — Отмена · Undo — Отменить · Try again — Повторить · Allow — Разрешить · Not now — Не сейчас · Sign in — Войти · Sign up — Зарегистрироваться · Log out — Выйти · Settings — Настройки · Learn more — Подробнее · Got it — Понятно · Account — аккаунт or учётная запись (pick one)

Never put «Отмена» next to «Отменить». For «Отменить бронь?» the buttons are «Отменить бронь» and «Оставить».

## In longer text

- **Verbal nouns.** An empty verb plus a noun in -ние or -ция is one verb: «провели тестирование» → «протестировали». Nouns that name a thing stay: «обучение», «расписание».
- **Genitive chains.** Three in a row is too many: «порядок согласования графика отпусков сотрудников» → «как согласовать график отпусков».
- **«Является».** Use a dash or a real verb: «Причиной задержки является ремонт дороги» → «Причина задержки — ремонт дороги». It may stay in legal definitions.
- **Passive with a named doer.** «Комиссией было принято решение перенести ярмарку» → «Комиссия решила перенести ярмарку»; «Заявки рассматриваются бухгалтерией» → «Заявки рассматривает бухгалтерия». If the doer doesn't matter: «Дорогу закрыли до мая».
- **Gerunds.** The subject of the sentence must be the one doing the gerund's action: «Возвращаясь домой, у Оли сломался каблук» → «Оля возвращалась домой, и у неё сломался каблук». Set the clause off with commas.
- **Participles.** One short clause right after its noun reads well. With two in one sentence, rebuild one of them: «Туристы, заблудившиеся в лесу, окружающем озеро, вышли к дороге» → «Туристы, заблудившиеся в лесу вокруг озера, вышли к дороге».
- **Compound prepositions.** «В целях экономии» → «чтобы сэкономить», «в связи с тем что» → «потому что», «в рамках фестиваля» → «на фестивале».
