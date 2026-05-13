# Agent Observability — No DataDog, No Honeycomb, No Bill

![cover](../assets/agent-observability.png)

> Production-grade monitoring for your agents using stuff you already have: SQLite + jq + grep + tail.

## The problem

You ship 3 agents to production. They quietly fail in weird ways. You can't afford DataDog ($15/host/month minimum, scales fast). Honeycomb's free tier runs out at 20M events. New Relic wants your firstborn.

## The receipt

I monitor a 6-agent stack on a $5/month VPS. Total observability cost: $0. Tools used:

```
tail -f /var/log/agent-*.log | jq .
sqlite3 ops.db 'SELECT * FROM cycles WHERE status="failed"'
grep "RuntimeError" /var/log/*.log | wc -l
```

## What's in this guide

- SQLite schema for cycle tracking (id, started_at, ended_at, status, cost_usd)
- Structured log format that's grep-friendly AND jq-parseable
- 5 SQL queries that catch 90% of real failures
- When to upgrade to real observability (and when never)

## What this is NOT

- A replacement for OpenTelemetry. If you're a team, use OTel.
- A high-volume solution. If you do >1M cycles/day, this breaks.
- Production for a regulated industry. If SOC2 matters, pay the bill.

## Status

🚧 Schema + queries coming next push.

---

*Part of [AgnOps](../README.md) · @AgnOps on X*
