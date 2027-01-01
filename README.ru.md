# Как читать данные Tornado Cash

[Как читать данные Tornado Cash](data-guide/README.ru.md)

[English](README.md) · [简体中文](README.zh-CN.md) · [Español](README.es.md) · [Français](README.fr.md) · [Русский](README.ru.md) · [Türkçe](README.tr.md) · [Українська](README.uk.md)

Проверяйте квитанции транзакций, объём переводов TORN и итоги голосований DAO без подключения кошелька.

**[Как читать данные Tornado Cash ↗](https://tornadocash.vip/guides/ru/?utm_source=github&utm_medium=referral&utm_campaign=tornado_guide)** · [Telegram](https://t.me/SBWBOT) · [@duyuesheng](https://t.me/duyuesheng)

## Центр данных Tornado Cash

Это независимое неофициальное руководство сообщества. Для просмотра открытых данных подключать кошелёк не нужно.

- Выберите разделы на странице «[Моя панель](https://tornadocash.vip/center/ru/dashboard/?utm_source=github&utm_medium=referral&utm_campaign=tornado_guide)». Для знакомства с интерфейсом на учебных данных откройте «[Учебный режим](https://tornadocash.vip/center/ru/demo/?utm_source=github&utm_medium=referral&utm_campaign=tornado_guide)».
- Сопоставьте разделы «[Курс TORN](https://tornadocash.vip/center/ru/price/?utm_source=github&utm_medium=referral&utm_campaign=tornado_guide)» и «[История сетей](https://tornadocash.vip/center/ru/history/?utm_source=github&utm_medium=referral&utm_campaign=tornado_guide)» за одни и те же даты. Само по себе изменение цены не объясняет динамику активности.
- Уточните номер в разделе «[Отслеживание предложений](https://tornadocash.vip/center/ru/governance/?utm_source=github&utm_medium=referral&utm_campaign=tornado_guide)», затем сохраните срок из раздела «[Календарь голосований](https://tornadocash.vip/center/ru/calendar/?utm_source=github&utm_medium=referral&utm_campaign=tornado_guide)». Если срок продлят, обновите запись в календаре.
- Объявления доступны в разделе «[Новости сообщества](https://tornadocash.vip/center/ru/news/?utm_source=github&utm_medium=referral&utm_campaign=tornado_guide)». Если данные устарели, проверьте задержки и время восстановления на странице «[Статус сервисов](https://tornadocash.vip/center/ru/status/?utm_source=github&utm_medium=referral&utm_campaign=tornado_guide)».
- В разделе «[Проверка домена](https://tornadocash.vip/center/ru/security/?utm_source=github&utm_medium=referral&utm_campaign=tornado_guide)» вводите только публичное доменное имя. В разделе «[Справочник контрактов](https://tornadocash.vip/center/ru/contracts/?utm_source=github&utm_medium=referral&utm_campaign=tornado_guide)» сверьте сеть и полный адрес. Совпадение не гарантирует безопасность.

### Как понимать показатели

Откройте «[Отчёты протокола](https://tornadocash.vip/center/ru/reports/?utm_source=github&utm_medium=referral&utm_campaign=tornado_guide)» и проверьте даты. Скользящие периоды охватывают примерно 1, 7 и 30 дней. При неполных данных период может быть короче. Пропуск означает, что значение неизвестно.

Например, если счётчик вырос с 1 200 до 1 218, за период было 18 пополнений. Один человек может совершить несколько операций. Показатели охватывают разные интерфейсы протокола и включают оценку числа выводов. По ним нельзя определить число пользователей сайта.

## [Проверка транзакции](https://tornadocash.vip/tools/?utm_source=github&utm_medium=referral&utm_campaign=tornado_guide)

Выберите сеть, в которой отправлена транзакция. Если квитанции нет, транзакция может ждать подтверждения или выбрана неверная сеть. Сверьте номер блока в обозревателе этой сети.

## [Объём переводов TORN](https://tornadocash.vip/monitor/?utm_source=github&utm_medium=referral&utm_campaign=tornado_guide#torn-flow)

А отправляет 10 TORN на адрес Б, а Б пересылает их на адрес В. Объём двух переводов равен 20 TORN. Баланс Б в итоге не изменился.

### Пример расчёта

| | A | B | C |
|---|---:|---:|---:|
| A → B | −10 | +10 | 0 |
| B → C | 0 | −10 | +10 |
| Δ TORN | −10 | 0 | +10 |

В двух переводах участвуют три адреса. Ими может управлять один человек. По числу адресов нельзя определить число пользователей сайта.

## [Предложения DAO](https://tornadocash.vip/governance/?utm_source=github&utm_medium=referral&utm_campaign=tornado_guide)

После голосования сверьте номер предложения и срок голосования. Отдельно проверьте запись об исполнении. Одобренное предложение может ещё ждать исполнения.

## [Диагностика](https://tornadocash.vip/diagnostics/?utm_source=github&utm_medium=referral&utm_campaign=tornado_guide)

Если график перестал меняться, проверьте время обновления и высоту цепочки. Данные могут поступать с задержкой.

> Независимое руководство сообщества. Никому не передавайте сид-фразу, закрытый ключ или Tornado Note.

## Почему итоги на двух панелях различаются?

Сверьте сеть и границы периода по UTC. Последние 24 часа и текущие сутки — разные периоды. Проверьте последний синхронизированный блок. Отсутствие данных не означает ноль.

[История по сетям ↗](https://tornadocash.vip/center/ru/history/?utm_source=github&utm_medium=referral&utm_campaign=tornado_guide)
