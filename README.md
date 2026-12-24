<img src="images/header.png" alt="Egor Kwakin. Python developer, AI agents and automation">

I build Python backends, Telegram bots and tools for AI agents, deploy them to Linux servers and keep them running. Four years of commercial development, remote, UTC+7. I work in writing: tasks, updates and pull requests.

[egor.kwakin@gmail.com](mailto:egor.kwakin@gmail.com) or [@remmkas](https://t.me/remmkas) in Telegram. [Эта страница на русском](README.ru.md)

## Projects

<table>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/Xeiks/cordon"><img src="images/cordon.png" alt="Terminal: cordon refuses a connection to a host that is not on the list"></a>
<h3><a href="https://github.com/Xeiks/cordon">cordon</a></h3>
<p>A Linux sandbox for programs written by AI agents, in C++20. It needs no root, lets the program reach only the listed hosts, reports refused connections and works as an MCP server. Adds about 1.5 ms to a start.</p>
</td>
<td width="50%" valign="top">
<a href="https://github.com/Xeiks/canwhy"><img src="images/canwhy.png" alt="Chat: canwhy finds a message that a truck's brake controller did not finish"></a>
<h3><a href="https://github.com/Xeiks/canwhy">canwhy</a></h3>
<p>Explains what went wrong in a recorded CAN bus log: ISO-TP, UDS and J1939, in C++20. Checked against the Linux kernel's own protocol stacks and 37.7 million frames from a real truck, which it reads in about 8 seconds.</p>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/Xeiks/nutrition-mcp"><img src="images/nutrition.png" alt="Chat: the server warns that the calories of a yogurt do not match its macros"></a>
<h3><a href="https://github.com/Xeiks/nutrition-mcp">nutrition-mcp</a></h3>
<p>An MCP server that lets an AI assistant look up foods and keep a food diary. It flags database records that contradict themselves: 21 of 7,793 reference foods, where the plain rule flags 127.</p>
</td>
<td width="50%" valign="top">
<a href="https://github.com/Xeiks/ai-consultant-bot"><img src="images/consultant.png" alt="Bot screens: the consultant and the manager's card with a lead"></a>
<h3><a href="https://github.com/Xeiks/ai-consultant-bot">ai-consultant-bot</a></h3>
<p>A Telegram bot that answers clients from a knowledge base, estimates the price in code and hands the lead to a manager. A demo for a made-up renovation studio.</p>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/Xeiks/telegram-booking-bot"><img src="images/booking.png" alt="Mini App screens: home, choice of barber, booking check"></a>
</td>
<td width="50%">
<h3><a href="https://github.com/Xeiks/telegram-booking-bot">telegram-booking-bot</a></h3>
<p>A Telegram bot with a Mini App for booking a visit. Two people can't take the same slot, and the server checks Telegram's signature before it trusts a user. A demo for a made-up barbershop.</p>
</td>
</tr>
</table>

## Experience

Client work is under NDA, so companies are described by industry.

| | |
|---|---|
| **Operator panels for road construction machinery** | The machine state service in Python and the panel's web interface on embedded Linux. CAN bus with J1939 and UDS, firmware updates and calibration of control units, diagnostics that find missing devices on the bus, security checks in GitLab CI. |
| **Management system for 200 Android devices** | A job queue, a scheduler, a worker per device, automatic checks of results and an operator dashboard. FastAPI, PostgreSQL, Docker, ADB. Runs daily. |
| **Web app with an AI chat for an English-speaking audience** | Accounts, subscriptions and emails. Refunds that stay correct when the payment provider repeats a notification. A move from files to PostgreSQL, with backups. |
| **Batch video processing service** | A render queue with automatic quality checks, plans, payments and a support bot. FastAPI, Celery, Redis, PostgreSQL, React, S3. |
| **Earlier** | An intercity ride-sharing service (Flutter, Telegram Mini App, Python), online stores and a React Native app for a chain of almost 30 tire shops, an audiobook player for blind people (Java). |

## Tools

Python: FastAPI, aiogram 3, SQLAlchemy, Celery, asyncio, pytest<br>
AI: Anthropic and OpenAI APIs, agents, MCP, speech recognition<br>
Data: PostgreSQL, Redis, SQLite, S3<br>
Servers: Linux, systemd, Docker, Nginx, Caddy, GitHub Actions, GitLab CI<br>
Frontend and mobile: TypeScript, React, Next.js, React Native, Flutter

## How I work with AI

I use Claude Code every day, including on the projects above, and check its output with tests and code review. The tests get checked too: in cordon the protections were removed one at a time to see whether a test would notice. Ten times none did, and now they do.
