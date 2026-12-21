# Ukrainian

Rules for Ukrainian interface text, by the 2019 spelling standard (Український правопис 2019) and current usage. The last section covers running text.

## Addressing the user: ти or ви

- **ви** is the safe default: broad audiences, money, health, documents. **ти** suits friendly consumer apps when the project chooses it.
- In the interface, write «ви» with a small letter. The capital «Ви» belongs to letters addressed to one person.
- Instructions follow the chosen form: «Введи код» / «Введіть код», «Додай страву» / «Додайте страву».
- Buttons take the infinitive or a short word, the same under both forms: «Додати страву», «Далі», «Готово».
- Never mix forms within one product, pushes, emails and store page included.

## How the product speaks

- **ми**: warm, a team behind the app. «Ми надішлемо код на пошту».
- **impersonal**: shortest and neutral. «Код надіслано», «Зміни збережено».
- **я**: a character or assistant. Use it only if the voice file defines that character, and never alternate it with «ми».
- The «-но/-то» forms («додано», «збережено», «відкрито») suit statuses and toasts under any choice.
- A stored name comes in the nominative and won't decline, so build the phrase around it: «Велосипед у {ім’я}» → «У кого велосипед: {ім’я}».
- For "app", prefer «застосунок»; «додаток» is common too. Pick one and keep it.

## Gender-neutral phrasing

The past tense and adjectives mark gender: «ти додав / додала», «готовий / готова», «зареєстрований». When the user's gender is unknown:

- Use the «-но/-то» form: «Ти додав страву» → «Страву додано»; «Ти досяг мети!» → «Мету досягнуто!».
- Use the present or future tense: «Ти записуєш…», «Ти отримаєш…».
- Rebuild the phrase around the action: «Готовий почати?» → «Почнемо?».
- Past forms with «ви» are plural and therefore neutral: «ви додали».
- No slashes or brackets: not «додав(-ла)», not «готовий/-а».
- If the profile stores the user's gender, use it consistently, including feminine nouns for roles: «авторка», «учасниця».

## Spelling

- Compounds whose first part is фото-, відео-, аудіо-, авто-, мікро- or супер- are one word: «фотозвіт», «відеоурок», «автозбереження». A hyphen there is a mistake.

## Capital letters

- Capitalise only the first word and proper names: «Налаштування сповіщень», «Видалити акаунт». English Title Case doesn't carry over.
- Days and months take a small letter: «понеділок», «грудень».
- After a colon, start with a small letter unless a proper name or a quote follows.
- Brand and product names stay as their owners write them.
- No ALL CAPS for emphasis.

## Punctuation

- Quotes: «…»; quotes inside quotes: „…“. Straight "…" only in code.
- Dash between parts of a sentence: «—» with spaces: «Пароль — щонайменше 8 символів». A spaced hyphen «-» is a typo.
- Hyphen only inside words: «будь-який», «що-небудь».
- Ranges: an en dash without spaces, «5–10 хв», or words: «від 5 до 10 хв».
- No period after buttons, labels, headings, menu items or a one-sentence message. When a text has two or more sentences, each ends with a period, the last one too.
- Ellipsis is one character «…»: «Завантаження…».
- A comma goes before «що», «щоб», «який», «якщо», «коли» when they start a clause: «Сфотографуй страву, щоб її додати».
- Exclamation marks: rarely, never in errors.

## Apostrophe

- Write it before я, ю, є, ї:
  - after б, п, в, м, ф: «м’ясо», «п’ять», «ім’я», «пам’ять», «сім’я», «об’єм»;
  - after р at the end of a syllable: «пір’я», «кур’єр»;
  - after a prefix or a first part ending in a consonant: «з’їсти», «з’явитися», «під’єднати», «з’єднання».
- No apostrophe when another consonant (except р) stands before the labial in the same root: «свято», «цвях». And «буряк», where р is soft.
- Use one apostrophe character across the project: ’ (U+2019) or ʼ (U+02BC). Never mix it with the straight ' or a backtick.

## Numbers and units

- Decimal comma: «1,5 л», «72,5 кг».
- Thousands: a non-breaking space from five digits on: «12 500 кроків». Four digits usually stay together: «2500 ккал».
- A non-breaking space between number and unit: «250 ккал», «30 хв», «2 год».
- Unit abbreviations have no period: г, кг, мл, л, км, ккал, хв, год, с. «тис.» has one; «млн» and «млрд» don't.
- Percent: «15 %» and «15%» both occur. Pick one for the product.
- Currency after the number: «199 грн» or «199 ₴».
- Time: 24-hour, «08:30». Dates: «13 грудня», «13.12.2026». Format dates and numbers with the platform's formatter for `uk-UA` instead of building them by hand.
- Plurals have three forms: «1 страва», «2 страви», «5 страв»; «21 страва», «11 страв». Use the plural rules of the i18n library, never «страв(и)». After a fraction, the noun goes in the genitive singular: «1,5 склянки».
- Counts, amounts and times are written in digits: «3 страви», not «три страви». The exception is the start of a sentence: «Три нагадування на день», not «3 нагадування на день».

## Natural Ukrainian

Russisms and calques that often slip into interfaces:

| Instead of | Write |
|---|---|
| на протязі дня | протягом дня |
| слідуючий крок | наступний крок |
| являється | є |
| відмінити (cancel) | скасувати |
| вірний пароль | правильний пароль |
| включити / виключити | увімкнути / вимкнути |
| паролі не співпадають | паролі не збігаються |
| по причині збою | через збій |
| у випадку помилки | якщо сталася помилка, у разі помилки |
| при необхідності | за потреби |
| настройки | налаштування |
| загрузка, скачати | завантаження, завантажити |
| получити | отримати |
| любий файл | будь-який файл |
| самий простий | найпростіший |
| зовнішній вид | зовнішній вигляд |
| на рахунок оплати | щодо оплати |
| на даний момент | зараз, наразі |
| в якості прикладу | як приклад |
| пройти реєстрацію | зареєструватися |
| по замовчуванню | типово, за замовчуванням |
| ми рахуємо, що… (think) | ми вважаємо, що… («рахувати калорії» is fine) |

Calques from English:

- «Ви можете змінити це пізніше» → «Це можна змінити пізніше».
- «Ваш профіль», «Ваші налаштування» → «Профіль», «Налаштування». Ukrainian rarely needs the possessive.
- «Будь ласка, введіть пошту» → «Введіть пошту».
- «Успішно збережено» → «Збережено».
- «Ваш запит було відправлено» → «Запит надіслано».
- «Здійснити оплату», «виконати вхід» → «оплатити», «увійти».
- «Продовжити з Google» → «Увійти через Google».
- «Упс!», «Вау!» → nothing.
- Team slang doesn't belong on screen: «юзер» → «користувач», «фіча» → «функція», «апдейт» → «оновлення», «тапнути» → «торкнутися» or «натиснути», «скролити» → «гортати». «Онбординг» and «пейвол» are words for the team; users never need to see them.

## Length

Ukrainian usually takes more space than English. Check buttons, tabs and push titles on the smallest supported screen. Shorten by rephrasing or picking a shorter word, never by cutting words into abbreviations like «налашт.».

## Common interface words

Get started — Почати · Next — Далі · Done — Готово · Skip — Пропустити · Cancel — Скасувати · Undo — Скасувати · Try again — Спробувати ще раз · Allow — Дозволити · Not now — Не зараз · Sign in — Увійти · Sign up — Зареєструватися · Log out — Вийти · Settings — Налаштування · Learn more — Докладніше · Got it — Зрозуміло · Account — акаунт or обліковий запис (pick one)

## In longer text

- **Verbs hidden in nouns.** «Здійснили перевірку» → «перевірили», «надаємо допомогу» → «допомагаємо». Nouns that name a thing stay: «навчання», «розклад».
- **Named doer.** Give the sentence back to the one who acts: «Заявки розглядаються комісією» → «Заявки розглядає комісія». The «-но/-то» form takes no doer either: «Рішення ухвалено радою» → «Рада ухвалила рішення». Without a doer, «Рішення ухвалено» is fine.
- **Active participles in -учий, -ючий, -ачий, -ячий.** «Працюючі батьки» → «батьки, які працюють», «діючі правила» → «чинні правила». Plain adjectives with the same ending stay: «гарячий», «блискучий», «терплячий».
- **Genitive chains.** Unpack three or more in a row: «порядок оформлення повернення квитків» → «як повернути квитки».
- **у / в.** «У» between consonants, at the start before a consonant, and always before в, ф and clusters like льв, св, тв, хв: «ліс у тумані», «живе у Львові». «В» between vowels and after a vowel before other consonants: «була в Одесі», «пішла в сад».
- **і / й.** «Й» after a vowel: «Оля й Андрій», «мама й тато». «І» between consonants, in contrasts («дні і ночі») and before й, є, ї, ю, я: «Ольга і Юрій».
- Don't rebuild a sentence for the sake of sound, and don't touch quotes or official names.
- **Russisms of running text.** «Приймати участь» → «брати участь», «мова йде про» → «ідеться про», «так як» → «бо», «оскільки», «дякуючи підтримці» → «завдяки підтримці».
- **Team slang** («зарелізили», «пофіксили», «таска») is fine in a team chat, a post for colleagues and the author's own blog. Clients and the general public get the plain word.
