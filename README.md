<div align="center">

<img src="docs/hero.svg" alt="WorkTrack — shift, order and payroll tracking for delivery crews" width="100%">

<br>

<a href="https://t.me/tt00116"><img src="https://img.shields.io/badge/Telegram-@tt00116-26A5E4?style=for-the-badge&logo=telegram&logoColor=white" alt="Telegram"></a>
<img src="https://img.shields.io/badge/PWA-offline--first-5A0FC8?style=for-the-badge&logo=pwa&logoColor=white" alt="PWA">
<img src="https://img.shields.io/badge/PHP-8.1+-777BB4?style=for-the-badge&logo=php&logoColor=white" alt="PHP">
<img src="https://img.shields.io/badge/SQLite-WAL-003B57?style=for-the-badge&logo=sqlite&logoColor=white" alt="SQLite">
<img src="https://img.shields.io/badge/UI-RU%20%7C%20PL-c8371e?style=for-the-badge" alt="RU | PL">

**[Demo](#-see-it-in-action) · [Features](#-features) · [Screenshots](#-screenshots) · [Tech](#-tech-stack) · [Setup](#-getting-started) · [Contact](#-get-access)**

</div>

---

## 🎬 See it in action

<div align="center">
  <img src="docs/demo-desktop.gif" alt="Desktop walkthrough: summary, analytics, schedule, payouts, payslip, language switch" width="100%">
  <sub>Desktop: summary → analytics → weekly schedule → payouts → payslip (RU → PL) → interface in Polish</sub>
</div>

<br>

<table>
<tr>
<td width="38%" align="center">
  <img src="docs/demo-mobile.gif" alt="Mobile walkthrough: closing a shift and opening shift details" width="320">
</td>
<td width="62%">

### On the phone

1. **Running shift with a live timer.** One tap starts it, one tap ends it.
2. **Close the shift:** enter orders, delivered and the odometer. That's it.
3. **Shift card:** time, completion %, km, fuel cost per km, and money for each crew member.
4. **Summary** updates at once, even offline.

> Installs on the home screen like a native app, and works in basements and dead zones. Everything syncs when the connection is back.

</td>
</tr>
</table>

---

## ⚡ At a glance

<table>
<tr>
<td align="center" width="33%"><h3>⏱️</h3><b>One-tap shifts</b><br><sub>Time is recorded automatically</sub></td>
<td align="center" width="33%"><h3>👥</h3><b>Crew-aware</b><br><sub>Shared orders counted once, pay split fairly</sub></td>
<td align="center" width="33%"><h3>📴</h3><b>Offline-first</b><br><sub>Outbox queue and photo queue</sub></td>
</tr>
<tr>
<td align="center"><h3>💸</h3><b>Net pay and payouts</b><br><sub>Income − expenses − advances</sub></td>
<td align="center"><h3>⛽</h3><b>Mileage and fuel</b><br><sub>L/100 km · cost per km and per order</sub></td>
<td align="center"><h3>📄</h3><b>PDF and Excel</b><br><sub>Firm report · settlement · payslip</sub></td>
</tr>
<tr>
<td align="center"><h3>📊</h3><b>Analytics</b><br><sub>Best firm per hour, day and crew</sub></td>
<td align="center"><h3>🤖</h3><b>Telegram bot</b><br><sub>Reminders and daily DB backup</sub></td>
<td align="center"><h3>🌍</h3><b>RU / PL</b><br><sub>UI and reports, chosen separately</sub></td>
</tr>
</table>

---

## 🧩 Features

<details open>
<summary><b>🚚 Shifts</b></summary>

<br>

- **One-tap start**, with an optional odometer reading. At the end you only enter the orders.
- **Pair and crew shifts:** shared orders are counted once in totals; income and shared expenses are split evenly.
- **Backdated entry**, edit, and delete with undo.
- **Quick and voice input**, e.g. *"22 orders, 20 delivered, fuel 150"*, is parsed into fields.
- **Delivery-note photos** are compressed on the device. Without a connection they are queued and uploaded later.
- **Shift details card** with everything in one place: time, orders, mileage, fuel, money per person, expenses, photos and comment.
</details>

<details>
<summary><b>💰 Money</b></summary>

<br>

- **Expenses:** fuel (with litres), parking, car wash, other. Each is attached to a shift or general.
- **Rates:** per worker per hour, per firm per hour and per order.
- **Payouts and advances:** earned, paid, outstanding for the month, and total debt per worker.
- **Mileage and fuel:** km driven, L/100 km, cost per km and fuel cost per order.
</details>

<details>
<summary><b>🗓️ Planning and goals</b></summary>

<br>

- **Weekly schedule** with copy-last-week. A planned shift starts with one tap on the Today screen.
- **Monthly goals** for the team and each worker (orders, net earnings), with a progress bar and an end-of-month forecast.
</details>

<details>
<summary><b>📈 Analytics and reports</b></summary>

<br>

- **Summary** for any period, with a fair month-over-month comparison (same number of days).
- **Timesheet heatmap:** worker × day, switchable metric.
- **Analytics:** most profitable firm per hour, best weekdays and start hours, most efficient crews.
- **PDF and Excel:** firm report, team settlement, and an individual **payslip** with payouts and signature lines.
- **Report language** (RU / PL) is independent of the interface language.
- Import from an existing Excel log and full export.
</details>

<details>
<summary><b>🔐 Team and access</b></summary>

<br>

- Login and password accounts with server-side sessions.
- **Owner** sees everything, manages rates, payouts and the schedule, and creates worker accounts.
- **Worker** sees only their own stats and logs their own shifts and their pair's shifts. Permissions are enforced on the server.
- Optional **PIN lock** for shared phones.
</details>

<details>
<summary><b>🤖 Telegram bot</b></summary>

<br>

- Reminder when a shift has not been closed after *N* hours.
- **Daily database backup** delivered to the owner.
- `/status` and `/backup` commands. Each user links their own chat in one tap.
</details>

---

## 🖼️ Screenshots

| 📋 Today | 📊 Summary |
|:---:|:---:|
| ![Today](docs/screenshots/today.png) | ![Summary](docs/screenshots/summary.png) |
| **🏆 Analytics** | **🗓️ Weekly schedule** |
| ![Analytics](docs/screenshots/analytics.png) | ![Schedule](docs/screenshots/schedule.png) |
| **💸 Payouts and advances** | **📄 Payslip (PDF)** |
| ![Payouts](docs/screenshots/payouts.png) | ![Payslip](docs/screenshots/payslip.png) |

<p align="center">
  <img src="docs/screenshots/m-today.png" width="23%" alt="Mobile — today">
  <img src="docs/screenshots/m-shift.png" width="23%" alt="Mobile — shift card">
  <img src="docs/screenshots/m-stats.png" width="23%" alt="Mobile — statistics">
  <img src="docs/screenshots/m-login.png" width="23%" alt="Mobile — sign in">
</p>

<p align="center"><sub>All screenshots and recordings use demo data. Names and firms are fictional.</sub></p>

---

## 🛠️ Tech stack

<div align="center">

<img src="https://img.shields.io/badge/JavaScript-vanilla-F7DF1E?style=flat-square&logo=javascript&logoColor=black">
<img src="https://img.shields.io/badge/Service%20Worker-offline-5A0FC8?style=flat-square&logo=pwa&logoColor=white">
<img src="https://img.shields.io/badge/IndexedDB-photo%20queue-4285F4?style=flat-square">
<img src="https://img.shields.io/badge/PHP-8.1+-777BB4?style=flat-square&logo=php&logoColor=white">
<img src="https://img.shields.io/badge/SQLite-WAL-003B57?style=flat-square&logo=sqlite&logoColor=white">
<img src="https://img.shields.io/badge/html2pdf.js-PDF-E34F26?style=flat-square">
<img src="https://img.shields.io/badge/SheetJS-XLSX-217346?style=flat-square&logo=microsoftexcel&logoColor=white">
<img src="https://img.shields.io/badge/Telegram%20Bot%20API-webhook-26A5E4?style=flat-square&logo=telegram&logoColor=white">
<img src="https://img.shields.io/badge/Cloudflare-Tunnel-F38020?style=flat-square&logo=cloudflare&logoColor=white">

</div>

| Layer | Choice | Why |
|---|---|---|
| Frontend | Single-file vanilla JS + CSS, no build step | Loads instantly, hosts anywhere |
| Offline | Service Worker, localStorage outbox, IndexedDB photo queue | Works without signal |
| Backend | PHP 8.1+, one JSON API endpoint | Runs on the cheapest hosting |
| Database | SQLite (WAL) outside the web root | Zero setup; backup is one file |
| Reports | html2pdf.js and SheetJS, loaded on demand | PDF and XLSX are built in the browser |
| Bot | Telegram Bot API (webhook) | Reminders and backups without extra services |

### Architecture

```mermaid
flowchart LR
    subgraph Client["📱 Browser / PWA"]
        UI[UI · index.html]
        C[(Local cache)]
        Q[Outbox queue]
        P[(Photo queue<br>IndexedDB)]
        UI --> C
        UI --> Q
        UI --> P
    end
    subgraph Server["🖥️ PHP server"]
        API[api.php<br>auth · roles · ACL]
        LIB[lib.php<br>DB · settings · jobs]
        CRON[cron.php<br>reminders · backup]
        BOT[telegram.php<br>webhook]
    end
    DB[(SQLite<br>outside web root)]
    TG([Telegram])
    Q -- "HTTPS · JSON · cursor sync" --> API
    P -- upload when online --> API
    API --> LIB --> DB
    CRON --> LIB
    BOT --> LIB
    LIB -- reminders · backups --> TG
    TG -- /status · /backup --> BOT
```

- **Sync:** the client sends queued operations, then pulls documents changed since its cursor every 15 seconds.
- **Access control:** every document is checked against the user's role and crew before it is returned or written.
- **Jobs** run after a sync (at most every 5 minutes) or from a real cron entry.

---

## 🚀 Getting started

<details>
<summary><b>Install on your server</b></summary>

<br>

**Requirements:** PHP 8.1+ with `pdo_sqlite` and `curl`, any web server, and HTTPS (needed to install as an app and for the bot).

```bash
# 1. Upload the project to your web root
# 2. Make sure PHP can write the data directory
#    (created one level above the web root, or set UCHET_DATA_DIR)
# 3. Open the site: the first launch creates the owner account
```

Local test run:

```bash
php -S 127.0.0.1:8080
```
</details>

<details>
<summary><b>Connect the Telegram bot</b></summary>

<br>

1. Create a bot with **@BotFather** and copy the token.
2. In the app, open **Settings → Telegram** and paste the token.
3. Each user taps **Connect Telegram** in their account.
4. For reminders even when nobody opens the app, add a cron entry:

```cron
*/5 * * * * php /path/to/worktrack/cron.php
```
</details>

---

## 🛡️ Security

- 🔑 Passwords hashed with `password_hash`; login attempts are rate-limited.
- 🍪 HttpOnly, SameSite session cookies; state-changing requests require a custom header (CSRF guard).
- 🗄️ The database and photos live **outside the web root** and are served only to authorised users.
- ✅ The Telegram webhook is verified with a secret token.
- 🚫 No third-party analytics or trackers.

## 🗺️ Roadmap

- [ ] Delivery-note OCR (fill order counts from a photo)
- [ ] Log shifts directly from Telegram
- [ ] Reconciliation with the firm's actual monthly payment
- [ ] Vehicle reminders (inspection, insurance, oil change)
- [ ] Weekly summary for the owner

---

## 💬 Get access

<div align="center">

<a href="https://t.me/tt00116"><img src="docs/contact.svg" alt="Want a test account or a custom build? Telegram @tt00116" width="100%"></a>

**Want a test account or a version built for your company?** Message me on Telegram: **[@tt00116](https://t.me/tt00116)**

🇷🇺 Хотите тестовый доступ или разработку под себя? Пишите в Telegram **[@tt00116](https://t.me/tt00116)**<br>
🇵🇱 Chcesz dostęp testowy lub wersję pod swoją firmę? Napisz na Telegramie **[@tt00116](https://t.me/tt00116)**

</div>

---

<div align="center">
<sub>Designed and built by <b>Yevhen</b>, based on the day-to-day needs of a real delivery crew in Poland.</sub><br>
<sub>© 2026 Yevhen. All rights reserved. The source code is not licensed for redistribution or reuse.</sub>
</div>
