<img src="images/header.png" alt="Егор Квакин. Python-разработчик, ИИ-агенты и автоматизация">

Пишу бэкенды на Python, Telegram-ботов и инструменты для ИИ-агентов, разворачиваю их на Linux-серверах и поддерживаю. Четыре года коммерческой разработки, удалённо, UTC+7. Работаю письменно: задачи, отчёты и pull request'ы.

[egor.kwakin@gmail.com](mailto:egor.kwakin@gmail.com) или [@remmkas](https://t.me/remmkas) в Telegram. [This page in English](README.md)

## Проекты

<table>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/Xeiks/cordon"><img src="images/cordon.png" alt="Терминал: cordon не пускает программу к серверу не из списка"></a>
<h3><a href="https://github.com/Xeiks/cordon">cordon</a></h3>
<p>Песочница для программ, которые пишут ИИ-агенты, на C++20. Работает без root, пускает программу только к серверам из списка, сообщает об отказах и подключается к агенту как MCP-сервер. Запуск дольше примерно на 1,5 мс.</p>
</td>
<td width="50%" valign="top">
<a href="https://github.com/Xeiks/canwhy"><img src="images/canwhy.png" alt="Чат: canwhy находит сообщение, которое блок тормозов грузовика не закончил"></a>
<h3><a href="https://github.com/Xeiks/canwhy">canwhy</a></h3>
<p>Объясняет, что пошло не так в записи шины CAN: ISO-TP, UDS и J1939, на C++20. Проверен на реализации протоколов в ядре Linux и на 37,7 млн сообщений с настоящего грузовика, их он читает примерно за 8 секунд.</p>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/Xeiks/nutrition-mcp"><img src="images/nutrition.png" alt="Чат: сервер предупреждает, что калории йогурта не сходятся с составом"></a>
<h3><a href="https://github.com/Xeiks/nutrition-mcp">nutrition-mcp</a></h3>
<p>MCP-сервер, с которым ИИ-ассистент ищет продукты и ведёт дневник питания. Отмечает записи базы, которые противоречат сами себе: 21 из 7793 в справочнике, где простое правило отмечает 127.</p>
</td>
<td width="50%" valign="top">
<a href="https://github.com/Xeiks/ai-consultant-bot"><img src="images/consultant.png" alt="Экраны бота: консультант и карточка заявки для менеджера"></a>
<h3><a href="https://github.com/Xeiks/ai-consultant-bot">ai-consultant-bot</a></h3>
<p>Telegram-бот, который отвечает клиентам по базе знаний, считает стоимость в коде и передаёт заявку менеджеру. Демо для вымышленной студии ремонта.</p>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/Xeiks/telegram-booking-bot"><img src="images/booking.png" alt="Экраны Mini App: главная, выбор мастера, проверка записи"></a>
</td>
<td width="50%">
<h3><a href="https://github.com/Xeiks/telegram-booking-bot">telegram-booking-bot</a></h3>
<p>Telegram-бот с Mini App для записи на визит. Двое не займут одно время, а сервер проверяет подпись Telegram, прежде чем поверить пользователю. Демо для вымышленного барбершопа.</p>
</td>
</tr>
</table>

## Опыт

Проекты заказчиков под NDA, поэтому вместо названий указана отрасль.

| | |
|---|---|
| **Панели оператора дорожной техники** | Сервис состояния машины на Python и веб-интерфейс панели на встраиваемом Linux. Шина CAN с J1939 и UDS, прошивка и калибровка блоков управления, диагностика, которая находит пропавшие устройства, проверки безопасности в GitLab CI. |
| **Система управления 200 Android-устройствами** | Очередь заданий, планировщик, отдельный процесс на каждое устройство, автоматическая проверка результата и панель оператора. FastAPI, PostgreSQL, Docker, ADB. Работает ежедневно. |
| **Веб-приложение с ИИ-чатом для англоязычной аудитории** | Аккаунты, подписки и письма. Возвраты, которые не ломаются, когда платёжная система повторяет уведомление. Переезд с файлов на PostgreSQL и резервные копии. |
| **Сервис пакетной обработки видео** | Очередь рендера с автоматической проверкой качества, тарифы, оплата и бот поддержки. FastAPI, Celery, Redis, PostgreSQL, React, S3. |
| **Раньше** | Сервис междугородних попутчиков (Flutter, Telegram Mini App, Python), интернет-магазины и приложение на React Native для сети почти из 30 шинных центров, плеер аудиокниг для незрячих (Java). |

## Инструменты

Python: FastAPI, aiogram 3, SQLAlchemy, Celery, asyncio, pytest<br>
ИИ: API Anthropic и OpenAI, агенты, MCP, распознавание речи<br>
Данные: PostgreSQL, Redis, SQLite, S3<br>
Серверы: Linux, systemd, Docker, Nginx, Caddy, GitHub Actions, GitLab CI<br>
Фронтенд и мобильные: TypeScript, React, Next.js, React Native, Flutter

## Как я работаю с ИИ

Пользуюсь Claude Code каждый день, в том числе в проектах выше, и проверяю результат тестами и ревью. Сами тесты тоже проверяются: в cordon защиты отключали по одной и смотрели, заметит ли это тест. Десять раз не заметил ни один, теперь замечают.
