# HonarShirazNews

A .NET 9 Telegram bot that scrapes the Shiraz University of Arts website (`shirazartu.ac.ir`) and posts formatted news, announcements, and events to a Telegram channel via GitHub Actions or standalone hosting.

## Features

- **Smart HTML Scraping** — Uses AngleSharp to automatically detect post cards across News, Announcements, and Events, filter out navigation/sidebars/widgets, and handle lazy-loaded images and CSS `background-image` thumbnails.
- **Detail-Page Enrichment** — Fetches each newly discovered post's page to fill missing titles/summaries and upgrade images via `og:image`, `og:description`, and body paragraphs.
- **Rich Telegram Formatting** — Downloads images locally (up to 10 MB) and sends via `SendPhoto` (falling back to `SendMessage` if needed) with HTML formatting, category header, bold title, expandable blockquote summary, hashtags, footer, and an inline link button.
- **Persistent State Deduplication** — Stores seen URLs per source in `artu.json` on the `state` branch (capped at 500 entries per source) using atomic writes and a `bot.lock` guard.
- **Retry & Dry-Run Support** — Processes new posts oldest-first, retries HTTP `429` (`RetryAfter`), and supports `dry_run` preview mode without sending messages or saving state.

## Tech Stack

- .NET 9.0 (`Microsoft.NET.Sdk.Worker`, `RollForward: LatestMajor`)
- `AngleSharp` (`1.*`)
- `Microsoft.Extensions.Hosting` (`9.*`)
- `Microsoft.Extensions.Http` (`9.*`)
- `Telegram.Bot` (`22.*`)

## GitHub Actions Setup

The workflow at `.github/workflows/run.yml` runs every **10 minutes** (`cron: "3,13,23,33,43,53 * * * *"`) and persists seen posts in `artu.json` on the `state` branch.

1. Go to **Settings → Secrets and variables → Actions → New repository secret** and add:
   - `TELEGRAM_BOT_TOKEN` — Bot token from `@BotFather` (add the bot as an admin of the channel)
   - `ARTU_CHANNEL_ID` — Target channel username (e.g., `@HonarShirazStudents`) or numeric chat ID
2. Ensure **Settings → Actions → General → Workflow permissions** is set to **Read and write permissions** so the workflow can push updates to the `state` branch.
3. Open the **Actions** tab, select **HonarShirazNews**, and run **Run workflow** with `dry_run` enabled (`true`) first to verify scraping before live runs.

> **Note:** `Bot__InitialPostCount` is set to `0` in GitHub Actions so an empty state file records existing posts without flooding the channel. The `state` branch is already seeded with prior `artu.json` state.

## Running Locally

```bash
dotnet user-secrets set "Bot:Token" "your-telegram-bot-token"
dotnet run -- --Bot:DryRun=true    # preview only (no token required)
dotnet run                         # run continuously using PollMinutes (default: 15)
```

## Key Settings (`Bot:*` / `appsettings.json`)

| Setting | Env Variable | Default | Description |
| :--- | :--- | :--- | :--- |
| `Token` | `Bot__Token` | `""` | Telegram bot token from `@BotFather` |
| `ChannelId` | `Bot__ChannelId` | `@HonarShirazStudents` | Target channel username or numeric chat ID |
| `DataFile` | `Bot__DataFile` | `posts.json` | Path to JSON state file (`state/artu.json` in Actions) |
| `PollMinutes` | `Bot__PollMinutes` | `15` | Polling interval in continuous mode |
| `InitialPostCount` | `Bot__InitialPostCount` | `3` (`0` in Actions) | Posts sent per source when state is empty |
| `RunOnce` | `Bot__RunOnce` | `false` (`true` in Actions) | Execute a single check and exit |
| `DryRun` | `Bot__DryRun` | `false` | Log preview output without sending or saving |
| `TelegramProxy` | `Bot__TelegramProxy` | `""` | Optional proxy for Telegram API requests |
| `TelegramApiBaseUrl` | `Bot__TelegramApiBaseUrl` | `""` | Optional custom Telegram Bot API base URL |
