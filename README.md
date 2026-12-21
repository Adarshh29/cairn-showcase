# Cairn

**Your AI runs your website.**

Bring the AI you already use: Claude, ChatGPT or Cursor. Cairn gives it real tools for your site, so it can ship pages, run A/B tests, read the analytics and fix SEO. You approve what goes live.

**[See it live](https://cairn-web-nine.vercel.app/)** · **[Read the full case study](https://adarshsingh.net/engineering/cairn/)**

![An agent's change, ready for review next to a live preview](https://adarshsingh.net/media/cairn/09-preview.webp)

> This repo is a showcase. Cairn's source code is private.

## How it works

```mermaid
flowchart LR
    A["Your AI"] -->|"MCP"| B["Cairn: permission check and audit log"]
    B --> C["Draft on its own branch"]
    C --> D["Live preview and checks"]
    D --> E["You press Publish"]
    E --> F["Live site"]
    F -.->|"Instant rollback"| E
```

Your site stays a plain Astro project that you own. Agents can prepare anything, but only a person can publish. The server enforces that, not a prompt.

## The parts I'm proud of

- **46 tools, one gate.** Every call from MCP, REST or a playbook goes through the same permission check and lands in the audit log.
- **16 race conditions found and closed.** 60 parallel previews against a limit of 50 let exactly 50 through.
- **Attacked on purpose.** I had a separate AI agent try to break it. It found 14 issues. All the critical and high ones are fixed, each guarded by a test.
- **A/B tests without flicker.** The server picks the version, and Cairn won't call a winner before the numbers support it.

![A headline test that isn't proven yet, with sample data](https://adarshsingh.net/media/cairn/13-experiments.webp)

## What broke

| What happened | What I learned |
|---|---|
| Production wouldn't start after a database change, though every test passed | Test the thing you ship. CI now builds and boots the real image |
| A data copy from Pune to a US database ran for 10+ minutes | 8,000 round trips add up. Batching brought the same run down to about 11 seconds locally |
| Postgres tests failed at random in CI | The sandbox clean-up was killing the database, because both used the same user ID |

More of these in the [case study](https://adarshsingh.net/engineering/cairn/#broke).

## Where it stands

Live beta, being tested with partner clients. Postgres with row-level security, job queues and the Cloudflare edge are running in staging and move to production next. Custom domains aren't built yet.

**Built with** TypeScript, Node.js, Hono, MCP, PostgreSQL, Astro, Docker, Cloudflare Workers and GitHub Actions.

---

Built by [Adarsh Singh](https://adarshsingh.net). Questions, or want to try it? [Let's talk](https://cal.com/adarshsingh-net/intro-chat).
