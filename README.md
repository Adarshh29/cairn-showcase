# Cairn

**Your AI runs your website.**

Bring the AI you already use: Claude, ChatGPT or Cursor. Cairn gives it real tools for your site, so it can ship pages, run A/B tests, read the analytics and fix SEO. You approve what goes live.

**[See it live](https://cairn-web-nine.vercel.app/)** · **[Read the full case study](https://adarshsingh.net/engineering/cairn/)**

![An agent's change, ready for review next to a live preview](https://adarshsingh.net/media/cairn/09-preview.webp)

> This repo shows how Cairn is built. The source code is private.

## Agents can draft. Only people can ship.

![An agent's change moves from branch to preview to review. A person publishes it. If the agent tries to publish, the server refuses.](https://raw.githubusercontent.com/Adarshh29/Adarshh29/main/cairn/change-loop.png)

Every change gets its own git branch and its own preview build that never changes. Publishing moves one pointer to the new build. Rolling back moves it back, with nothing to rebuild.

If an agent tries to publish, the server says no. That rule lives in the code, not in a prompt.

## How it runs today

![People and agents reach one control plane, which works with the database, git repos and immutable deployments. The edge serves visitors.](https://raw.githubusercontent.com/Adarshh29/Adarshh29/main/cairn/architecture-today.png)

- **46 tools, one gate.** Every call from MCP, REST or a playbook goes through the same permission check and lands in the audit log, with the agent's reason.
- **Your site stays yours.** It's a plain Astro project. Cairn can also work inside your own GitHub repo through pull requests.
- **A/B tests without flicker.** The server picks the version before the page loads, and Cairn won't call a winner before the numbers support it.

![A headline test that isn't proven yet, with sample data](https://adarshsingh.net/media/cairn/13-experiments.webp)

## Problems I enjoyed solving

### Two people press Publish at the same moment

Only one can win. A single conditional update claims the change, and the second request finds nothing left to claim. If the winner crashes, its claim expires and the change goes back to review.

```sql
UPDATE changes SET status = 'publishing', updated_at = ?
WHERE id = ? AND (status IN ('open', 'in_review')
   OR (status = 'publishing' AND updated_at < ?))  -- claim expired
```

That was one of **16 race conditions** I found and closed. In another test, 60 previews at once against a limit of 50 let exactly 50 through.

### Forty sites publish in the same minute

![Four frames: 40 jobs arrive, an in-memory line loses them on restart, a durable queue keeps them, and a job that keeps failing is set aside.](https://raw.githubusercontent.com/Adarshh29/Adarshh29/main/cairn/publish-burst.png)

Today the waiting line lives in memory, so a restart would lose it. The new version is a durable queue: workers borrow a job, confirm it only when it's done, and a job that keeps failing is set aside for a person to look at. It's running in staging.

### Letting an AI attack it

I had a separate AI agent try to break Cairn. It found 14 issues. Every critical and high one is fixed, each guarded by an exploit test that runs on every pull request.

## What broke

| What happened | What I learned |
|---|---|
| Production wouldn't start after a database change, though every test passed | Test the thing you ship. CI now builds and boots the real image |
| A data copy from Pune to a US database ran for 10+ minutes | 8,000 round trips add up. Batching brought the same run down to about 11 seconds locally |
| Postgres tests failed at random in CI | The sandbox clean-up was killing the database, because both used the same user ID |

More of these in the [case study](https://adarshsingh.net/engineering/cairn/#broke).

## Where it's going

![The next version runs on Cloudflare, with labels for what is built, in staging and planned.](https://raw.githubusercontent.com/Adarshh29/Adarshh29/main/cairn/architecture-next.png)

One server was the right way to start, but if it goes down, everything goes down. So Cairn is moving to Cloudflare, one piece at a time.

**Status:** live beta, being tested with partner clients. The labels in the diagram show what's built, in staging or still planned.

**Built with** TypeScript, Node.js, Hono, MCP, OAuth 2.1, PostgreSQL, SQLite, Astro, Docker, Cloudflare Workers and GitHub Actions.

---

Built by [Adarsh Singh](https://adarshsingh.net). Questions, or want to try it? [Let's talk](https://cal.com/adarshsingh-net/intro-chat).
