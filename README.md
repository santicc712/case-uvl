# UVL · uvalentine

> **Case study** · Telegram Mini App for anonymous Valentine's exchange · solo full-stack project

[![Status](https://img.shields.io/badge/status-production-22c55e)]()
[![Role](https://img.shields.io/badge/role-solo-blue)]()
[![Platform](https://img.shields.io/badge/platform-Telegram%20Mini%20App-26A5E4?logo=telegram&logoColor=white)]()
[![Users](https://img.shields.io/badge/active%20users-~150-ff6b9d)]()

**Try it:** [@uvalentinebox_bot](https://t.me/uvalentinebox_bot/uvlbox) · **Code:** private — access on request

---

## TL;DR

A seasonal Telegram Mini App that lets people send anonymous Valentine's notes to friends and reveal the sender only when **both sides** sent each other a note — a "mutual match". Built end-to-end as a solo project: product, design, backend, frontend, deploy, and user growth. **First product to reach real users (~150 active).**

## Why this exists

Anonymous notes on social apps usually lead nowhere — you write, you wait, you never know who sent what. I wanted to fix the asymmetry with a simple rule: **identity is revealed only on mutual interest.** Telegram Mini Apps were the obvious distribution channel: zero install, native auth via `initData`, virality through chat sharing.

## What it does

- **Send** an anonymous Valentine to any Telegram user (up to 3 to the same person before a match)
- **Match** automatically when both users sent each other a note — identities reveal
- **Receive & open** Valentine messages with a satisfying reveal animation
- **Public top** — leaderboard by valentines received (opt-in side feature for virality)

## Outcome

| | |
|---|---|
| Active users | **~150** during the season |
| Conception → live | **~10 days** solo |
| Platforms | Telegram Mini App (mobile & desktop) |
| Lifecycle | Built for Valentine's '25, kept live for repeat seasons |

## Stack

- **Frontend** — React + TypeScript + Vite + Tailwind CSS, Zustand store
- **Backend** — Fastify + TypeScript, Drizzle ORM
- **Auth** — Telegram WebApp `initData` (HMAC-SHA256 validation) → JWT (7 days)
- **DB** — SQLite (libsql)
- **Bot** — Grammy (Telegram Bot API)
- **Deploy** — Linux VPS · PM2 · Nginx · Let's Encrypt

## Architecture

```
Telegram client
    │  (Mini App webview)
    ▼
React frontend (Vite) ──► /api/auth (initData → JWT)
    │                     /api/valentines
    │                     /api/matches
    ▼                     /api/top
Fastify backend ──► SQLite ──► matching engine
    │                          (mutual-pair detection)
    ▼
Grammy bot (notifications on match)
```

## Screenshots

<table>
<tr>
<td width="33%"><img src="screenshots/1-home.jpg" alt="Home"/><br/><sub><b>Home</b> — main CTA to send a Valentine; received counter on top.</sub></td>
<td width="33%"><img src="screenshots/2-matches.jpg" alt="Matches"/><br/><sub><b>Matches</b> — list of mutual matches with a "Read" entry point.</sub></td>
<td width="33%"><img src="screenshots/3-gift.jpg" alt="Open gift"/><br/><sub><b>Gift reveal</b> — opening a received Valentine with a sticker animation.</sub></td>
</tr>
</table>

## What I learned

- **Telegram WebApp auth is the hidden killer feature** — zero-friction sign-in unlocks shipping speed for solo work
- **Seasonal products need a virality loop in the core flow**, not bolted on — the public top board was the right call
- **Solo means scope discipline**: I cut "themes" and "GIF replies" pre-launch to ship for V-day, would have missed otherwise
- **Match logic is a graph problem in disguise** — clean schema for `valentines(sender, recipient)` and a single SQL query for mutual-pair detection beat any ad-hoc state machine I tried first

## Code access

Source code is in a private repository. Happy to share read access with hiring teams on request — ping me on **[Telegram @santicc712](https://t.me/santicc712)**.

---

<details>
<summary><b>🇷🇺 По-русски</b></summary>

<br/>

**Case study** · TMA для анонимных валентинок · соло full-stack проект

### TL;DR

Сезонный Telegram Mini App: пользователи отправляют анонимные валентинки друг другу, а имя отправителя раскрывается только если **оба** отправили друг другу — "мэтч". Сделан end-to-end соло: продукт, дизайн, бэк, фронт, деплой, развитие до юзеров. **Первый продукт, который вышел к реальным пользователям (~150 активных).**

### Зачем

Анонимные сообщения в соцсетях обычно ведут в никуда — написал, ждёшь, ничего не узнаёшь. Хотелось убрать асимметрию простым правилом: **личность раскрывается только на встречный интерес.** Telegram Mini Apps — очевидный канал: нулевая установка, нативная авторизация через `initData`, виральность через шеринг в чатах.

### Что внутри

- Отправка анонимных валентинок (до 3 одному человеку до мэтча)
- Автомэтч когда оба отправили друг другу — раскрытие
- Открытие валентинок с reveal-анимацией
- Публичный топ по количеству полученных (опциональная виральная фича)

### Цифры

- **~150 активных юзеров** в сезон
- **~10 дней** от идеи до прода соло
- TMA на mobile + desktop
- Сделан под Валентинов день '25, остаётся живым на повторные сезоны

### Стек

- **Frontend** — React + TypeScript + Vite + Tailwind, Zustand
- **Backend** — Fastify + TypeScript, Drizzle ORM
- **Auth** — Telegram WebApp `initData` (HMAC-SHA256) → JWT (7 дней)
- **DB** — SQLite (libsql)
- **Бот** — Grammy
- **Deploy** — Linux VPS · PM2 · Nginx · Let's Encrypt

### Что вынес из проекта

- **Telegram WebApp auth — скрытая киллер-фича**: нулевой friction в авторизации для соло-проектов = скорость шипа
- **Сезонные продукты требуют виральной петли в основном флоу**, а не пришитой сбоку — публичный топ зашёл правильно
- **Соло = жёсткая дисциплина по скоупу**: вырезал "темы" и "GIF-ответы" до релиза, иначе бы не успел к 14 февраля
- **Логика мэтчей — это граф в маскировке**: чистая схема `valentines(sender, recipient)` и один SQL для мэтча оказались лучше любого state-machine, который я пробовал сначала

### Доступ к коду

Исходники в приватном репо. Готов дать read-доступ командам найма — пингуй в **[Telegram @santicc712](https://t.me/santicc712)**.

</details>
