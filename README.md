# 📧 AIFY Email Categorizer

AI-powered email categorization and Slack notifications for sales automation.

> **Based on Nova** - Andreas's n8n workflow for email automation.  
> Original workflow: `workflows/nova-original.json`

## Overview

This system monitors Gmail inboxes and automatically:
1. **Categorizes** incoming emails using AI
2. **Notifies** via Slack for sales-relevant messages
3. **Logs** all activity for tracking

## Categories

| Category | Emoji | Description | Action |
|----------|-------|-------------|--------|
| SALES_HOT | 🔥 | New lead, inquiry, meeting request | Slack + Priority |
| SALES_REPLY | 💬 | Response from prospect/lead | Slack |
| CUSTOMER | 👤 | Existing customer | Slack (optional) |
| INTERNAL | 📋 | Internal team (@aifysweden.com) | Log only |
| NOTIFICATION | 🔔 | Auto-notifications, newsletters | Ignore |
| OTHER | ❓ | Uncategorized | Log only |

## Tech Stack

- **Runtime:** Node.js / TypeScript
- **Email:** Gmail API via Maton Gateway
- **Notifications:** Slack Incoming Webhook
- **AI:** Claude API for categorization
- **Scheduling:** Cron (every 5-10 min)

## Setup

### 1. Environment Variables

```bash
cp .env.example .env
```

Required:
- `MATON_API_KEY` - Maton.ai API key for Gmail access
- `SLACK_WEBHOOK_URL` - Slack incoming webhook
- `ANTHROPIC_API_KEY` - Claude API key
- `CHECK_INTERVAL_MS` - Polling interval (default: 300000 = 5 min)

### 2. Install & Run

```bash
npm install
npm run build
npm start
```

### 3. Deploy

Options:
- Cron job on server
- GitHub Actions scheduled workflow
- Vercel/Railway cron

## Project Structure

```
email-categorizer/
├── src/
│   ├── index.ts          # Main entry point
│   ├── gmail.ts          # Gmail API client
│   ├── categorizer.ts    # AI categorization logic
│   ├── slack.ts          # Slack notifications
│   ├── types.ts          # TypeScript types
│   └── config.ts         # Configuration
├── categories/
│   └── rules.json        # Category rules & examples
├── package.json
├── tsconfig.json
└── .env.example
```

## Configuration

See `categories/rules.json` for customizing:
- Category definitions
- Keywords and patterns
- AI prompt templates
- Slack message formats

## Authors

- **Zeta** ⚡ - AI Assistant @ AIFY Sweden
- **Andreas Frånlund** - AIFY Sweden

## License

Private - AIFY Sweden AB
