# Як читати дані Tornado Cash

[Як читати дані Tornado Cash](data-guide/README.uk.md)

[English](README.md) · [简体中文](README.zh-CN.md) · [Español](README.es.md) · [Français](README.fr.md) · [Русский](README.ru.md) · [Türkçe](README.tr.md) · [Українська](README.uk.md)

Перевіряйте квитанції транзакцій, обсяг переказів TORN і результати голосувань DAO без підключення гаманця.

**[Як читати дані Tornado Cash ↗](https://tornadocash.vip/guides/uk/?utm_source=github&utm_medium=referral&utm_campaign=tornado_guide)** · [Telegram](https://t.me/SBWBOT) · [@duyuesheng](https://t.me/duyuesheng)

## Центр даних Tornado Cash

Це незалежний неофіційний посібник спільноти. Для перегляду відкритих даних підключати гаманець не потрібно.

- Виберіть розділи на сторінці «[Моя панель](https://tornadocash.vip/center/uk/dashboard/?utm_source=github&utm_medium=referral&utm_campaign=tornado_guide)». Щоб ознайомитися з інтерфейсом на умовних даних, відкрийте «[Навчальний режим](https://tornadocash.vip/center/uk/demo/?utm_source=github&utm_medium=referral&utm_campaign=tornado_guide)».
- Порівняйте дані розділів «[Курс TORN](https://tornadocash.vip/center/uk/price/?utm_source=github&utm_medium=referral&utm_campaign=tornado_guide)» та «[Історія мереж](https://tornadocash.vip/center/uk/history/?utm_source=github&utm_medium=referral&utm_campaign=tornado_guide)» за однакові дати. Сама зміна ціни не пояснює коливань активності.
- Звірте номер у розділі «[Відстеження пропозицій](https://tornadocash.vip/center/uk/governance/?utm_source=github&utm_medium=referral&utm_campaign=tornado_guide)», а потім збережіть кінцеву дату з розділу «[Календар голосувань](https://tornadocash.vip/center/uk/calendar/?utm_source=github&utm_medium=referral&utm_campaign=tornado_guide)». Якщо голосування продовжать, оновіть запис у календарі.
- Читайте оголошення в розділі «[Новини спільноти](https://tornadocash.vip/center/uk/news/?utm_source=github&utm_medium=referral&utm_campaign=tornado_guide)». Якщо дані застаріли, перевірте затримки й час відновлення на сторінці «[Стан сервісів](https://tornadocash.vip/center/uk/status/?utm_source=github&utm_medium=referral&utm_campaign=tornado_guide)».
- У розділі «[Перевірка домену](https://tornadocash.vip/center/uk/security/?utm_source=github&utm_medium=referral&utm_campaign=tornado_guide)» вводьте лише публічне доменне ім’я. У розділі «[Довідник контрактів](https://tornadocash.vip/center/uk/contracts/?utm_source=github&utm_medium=referral&utm_campaign=tornado_guide)» звірте мережу й повну адресу. Збіг не гарантує безпеки.

### Як тлумачити показники

Відкрийте «[Звіти протоколу](https://tornadocash.vip/center/uk/reports/?utm_source=github&utm_medium=referral&utm_campaign=tornado_guide)» і звірте дати. Рухомі періоди охоплюють приблизно 1, 7 і 30 днів. За неповних даних період може бути коротшим. Пропуск означає, що значення невідоме.

Наприклад, якщо лічильник зріс із 1 200 до 1 218, за період було 18 поповнень. Одна людина може здійснити кілька операцій. Показники охоплюють різні інтерфейси протоколу та містять оцінки кількості виведень. За ними не можна визначити кількість користувачів сайту.

## [Пошук транзакції](https://tornadocash.vip/tools/?utm_source=github&utm_medium=referral&utm_campaign=tornado_guide)

Виберіть мережу, у якій надіслано транзакцію. Якщо квитанції немає, транзакція може очікувати підтвердження або мережу вибрано неправильно. Звірте номер блока в оглядачі цієї мережі.

## [Обсяг переказів TORN](https://tornadocash.vip/monitor/?utm_source=github&utm_medium=referral&utm_campaign=tornado_guide#torn-flow)

А надсилає 10 TORN на адресу Б, а Б переказує їх на адресу В. Обсяг двох переказів становить 20 TORN. Баланс Б у підсумку не змінився.

### Приклад розрахунку

| | A | B | C |
|---|---:|---:|---:|
| A → B | −10 | +10 | 0 |
| B → C | 0 | −10 | +10 |
| Δ TORN | −10 | 0 | +10 |

У двох переказах беруть участь три адреси. Усіма трьома може керувати одна людина. Кількість адрес не показує, скільки людей користувалися сайтом.

## [Пропозиції DAO](https://tornadocash.vip/governance/?utm_source=github&utm_medium=referral&utm_campaign=tornado_guide)

Після голосування звірте номер пропозиції та кінцеву дату. Окремо перевірте запис про виконання. Схвалена пропозиція може ще чекати на виконання.

## [Діагностика](https://tornadocash.vip/diagnostics/?utm_source=github&utm_medium=referral&utm_campaign=tornado_guide)

Якщо графік перестав змінюватися, перевірте час оновлення та висоту ланцюга. Дані можуть надходити із затримкою.

> Незалежний посібник спільноти. Нікому не передавайте фразу відновлення, приватний ключ чи Tornado Note.

## Чому підсумки на двох панелях різняться?

Звірте мережу та межі періоду за UTC. Останні 24 години й поточна доба охоплюють різні проміжки часу. Перевірте останній синхронізований блок. Відсутність даних не означає нуль.

[Історія мереж ↗](https://tornadocash.vip/center/uk/history/?utm_source=github&utm_medium=referral&utm_campaign=tornado_guide)
