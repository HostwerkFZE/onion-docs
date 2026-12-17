---
title: Plans and limits
description: Limits of each plan and where to read the account's current state.
---

Values from the plan catalogue, [`GET /api/v1/plans`](https://user.onion4.ai/api/v1/plans) (public). The dashboard shows them under **Plan & billing**.

| | Free | Basic | Pro | Ultimate |
|---|---|---|---|---|
| Price per month | $0 | $29 | $99 | $299 |
| Submissions per minute | 10 | 30 | 120 | 300 |
| Submissions per 24 hours | 500 | no cap | no cap | no cap |
| Requests at once | 2 | 5 | 15 | 40 |
| Prompt size, characters | 256 | 1,024 | 4,096 | 8,192 |
| History retention | 14 days | unlimited | unlimited | unlimited |
| WebSocket (live updates) | — | ✓ | ✓ | ✓ |
| `device` / `os` | — | ✓ | ✓ | ✓ |
| `location` | — | — | chosen for the site | ✓ |
| Webhooks | — | ✓ | ✓ | ✓ |

Enterprise is negotiated individually.

Every plan: `result-schema`, `mode: full`.

## Limits

- **Submissions per minute** — only submissions are counted; reads are not. [Rate limits](/guides/rate-limits/)
- **Submissions per 24 hours** — Free only, over a sliding 24 hours. [Free's daily cap](/guides/rate-limits/#free-submissions-per-24-hours)
- **Requests at once** — requests in `processing`. Extra submissions wait as `queued`. [Concurrency](/guides/rate-limits/#requests-at-once)
- **Prompt size** — length of the instruction without the URL. [Instructions](/guides/instructions/#size-limit)
- **History retention** — how far back history and activity are shown.

## Current state

`GET /api/v1/me`, in `data.meta`:

```json
{
  "entitlements": { "rate-per-minute": 120, "concurrent-requests": 15, "prompt-budget": 4096, … },
  "rate-limit":   { "metered": true, "limit-minute": 120, "remaining-minute": 101, "reset-minute-sec": 0 },
  "concurrency":  { "metered": true, "limit": 15, "in-flight": 4, "waiting": 0, "available": 11 }
}
```

See [Account](/api/account/#me).
