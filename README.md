# Jane Hotel Manager

> Jane should be built as a multi-skill, multi-OTA operations agent with a shared normalization and guardrail layer sitting in front of Booking.com Connectivity and Expedia Connectivity Hub adapters. Read workflows can fan out across channels in parallel; write workflows must normalize scope, preview diffs, require approval, then execute per-channel actions with audit logging. Expedia support should be modeled as a supply-side connectivity integration, not Rapid traveler shopping. Webhooks should be preferred where available, with polling-based reconciliation and health checks as fallback.

## Structure
- `SOUL.md` — Agent personality, rules, and mission
- `skills/` — Agent skills (one directory per skill)
- `.openclaw/config.yml` — Runtime configuration

## Deploy
```bash
openclaw deploy .
```

Built with [Ruh.ai](https://ruh.ai)