---
title: Rate limits and concurrency
description: Submissions per minute, Free's daily cap, requests running at once, and the headers that report them.
---

| | Free | Basic | Pro | Ultimate |
|---|---|---|---|---|
| Submissions per minute | 10 | 30 | 120 | 300 |
| Submissions per 24 hours | 500 | no cap | no cap | no cap |
| Requests at once | 2 | 5 | 15 | 40 |

The limits apply to the account: all its keys, the dashboard and MCP share them.

## Submissions per minute

Only submissions are counted. Reads of statuses, results, events and history are not. Without a key, reads and live connections are limited per IP address.

The limit is a token bucket: it refills continuously at the plan's rate and holds at most one minute's worth, so after an idle period a full minute's allowance can be submitted at once.

Over the limit, the submission is refused:

```http
HTTP/1.1 429 Too Many Requests
Retry-After: 3
```

`Retry-After` is the number of seconds until the bucket has a token again.

## Free: submissions per 24 hours

Free also counts submissions over a sliding 24 hours: at most 500. Past that the submission is refused with `429 rate_limited`; `Retry-After` is the number of seconds until the oldest of those 500 is 24 hours old, and `detail` says it in words. Paid plans have no such cap.

## Requests at once

A request occupies a slot from the moment it starts until it is `ready` or `failed`. A submission made while all slots are busy is accepted (`201`) with status `queued` and starts automatically when a slot frees.

## Headers

Submissions from an account on a metered plan carry the bucket state, on success and on `429`:

```http
RateLimit-Policy: 120;w=60
RateLimit: limit=120, remaining=101, reset=0
X-RateLimit-Limit: 120
X-RateLimit-Remaining: 101
X-RateLimit-Reset: 0
```

`remaining` — submissions available now; `reset` — seconds until the next token (`0` while tokens remain). On Free, once the 24-hour cap is the closer limit, the headers report that window instead.

## Current state

`GET /api/v1/me` (not counted):

```json title="data.meta"
{
  "rate-limit":  { "metered": true, "limit-minute": 120, "remaining-minute": 101, "reset-minute-sec": 0 },
  "concurrency": { "metered": true, "limit": 15, "in-flight": 4, "waiting": 0, "available": 11 }
}
```

`in-flight` — running, `waiting` — queued, `available` — free slots. On Free, `rate-limit` also has `limit-day`, `remaining-day` and `reset-day-sec`.
