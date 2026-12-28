# Hi, I'm Billy

I fix things and build small tools. My background is U.S. Navy aircraft electronics, Geek Squad and industrial equipment
repair. I run my own Linux server and use Tailscale every day.

**How I work:** I design, direct, test and run software built with AI coding agents. The agents write nearly all of the
code. I decide what it has to do, test it on real devices, find the bugs and approve each release.

## Security findings

Both were reported privately with a fix, then fixed and publicly credited. The research was AI-assisted.

| App | Problem | Result |
|---|---|---|
| [DataDock](https://github.com/ZacharyKeatings/DataDock/security/advisories/GHSA-5c4q-vq85-c787) | Account takeover through the password-reset page | Critical (CVSS 9.8), fixed in 2.6.1 |
| [axeloz/filesharing](https://github.com/axeloz/filesharing/releases/tag/2.14.4) | A missing owner check exposed a shared bundle's password | Fixed in 2.14.4, about 12 hours after the report |

[Read the write-ups](https://github.com/BillyBuilds/security-findings)

## Guides

- **[How I run my own Linux server](https://github.com/BillyBuilds/linux-server-guide)**: key-only login, a firewall, Cloudflare
  and Caddy, backups, updates I can undo, and the things I had to fix.
- **[Control your home PC from anywhere with Tailscale, Sunshine and Moonlight](https://github.com/BillyBuilds/tailscale-moonlight-guide)**:
  the setup I use every day, with how to keep it reachable, keep it safe and fix it when it breaks.

## Projects

- **[Project Starter](https://github.com/BillyBuilds/project-starter)** (open source): a Claude Code kit that turns an
  idea into a design, a build plan and tests.
- **[BenchSlip](https://github.com/BillyBuilds/benchslip)** (open source): a repair desk for an equipment repair shop, from intake and
  diagnosis to quotes and reports. Python, Flask, SQLite.
- **Channel Hub** (private): a YouTube Shorts dashboard where Claude proposes changes and nothing goes public without
  approval. TypeScript, React, MCP.

## What I run

An Ubuntu server for my website and apps, with Cloudflare, a Caddy reverse proxy, a locked-down firewall, key-only login,
nightly backups and one-command deploys with rollback.

## Contact

[billybuilds.org](https://billybuilds.org) · billy@billybuilds.org
