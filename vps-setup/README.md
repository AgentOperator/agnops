# VPS Setup Guide — Sentinel 2.0 Runtime

![cover](../assets/vps-setup-guide.png)

> Deploy a working agent runtime on a fresh Ubuntu VPS in 11 minutes. Docker + systemd + cron. Zero hand-holding.

## What this gives you

- Docker compose file that boots the full agent stack
- systemd unit so the listener auto-restarts on crash
- cron entries for digest, replies, metrics-tick, weekly-report
- env template (you fill in your own API keys)

## What this is NOT

- A managed service. You run it on your own box.
- A framework. Just glue + structure.
- A magic trick. The agents still need your judgment on what to post.

## Stack

```
ubuntu 24.04 → docker → compose → systemd unit → cron entries
              ↓
        agent runtime (python 3.12)
              ↓
        telegram bot (your approval queue)
```

## Status

🚧 Files coming next push. Open an issue if you want a specific deploy target (Hetzner, Hostinger, DO).

---

*Part of [AgnOps](../README.md) · @AgnOps on X*
