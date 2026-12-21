# Cairn

**Your AI runs your website.**

Bring the AI you already use: Claude, ChatGPT or Cursor. Cairn gives it real tools for your site, so it can ship pages, run A/B tests, read the analytics and fix SEO. Every change is a draft with a live preview, and you approve what goes live.

**[See it live](https://cairn-web-nine.vercel.app/)** · **[Case study](https://adarshsingh.net/engineering/cairn/)** · **[Concept lab](https://adarshsingh.net/engineering/cairn/lab/)**

![An agent's change, ready for review next to a live preview](https://adarshsingh.net/media/cairn/09-preview.webp)

*The next interface, shown with sample data.*

> Live beta, being tested with partner clients. This repo shows how Cairn is built. The source code is private, and I'm happy to walk you through it.

## Tech stack

Curious why I picked each one? [Why this stack](WHY-THIS-STACK.md)

| Part | Built with | What it does in Cairn |
|---|---|---|
| **Language** | TypeScript, Node.js 22 | Strict types across the server, edge, command line and analytics script |
| **API and dashboard** | Hono, zod | One server runs the API, dashboard and agent tools. Outside input is checked before it's used |
| **Agent access** | MCP, OAuth 2.1 with PKCE | How Claude, ChatGPT and Cursor connect and use the 46 tools |
| **Database** | SQLite today, PostgreSQL (Neon) with row-level security in staging, Drizzle | Sites, changes, analytics and the audit log |
| **Customer sites** | Astro, git | Every site is a plain Astro project, with a branch for each change |
| **Edge** | Cloudflare Workers, KV, R2, Queues, Durable Objects (in staging) | Serving sites, A/B tests, forms, analytics and background jobs |
| **GitHub** | GitHub App | Opens pull requests in a customer's own repo and reads their previews |
| **Landing page** | Astro, React, GSAP, Motion | Cairn's own website |
| **Testing and CI** | GitHub Actions, PGlite, Postgres 16, Miniflare | Runs the tests, then builds and boots the real Docker image |
| **Hosting** | Docker, Railway, Vercel | The app on Railway, the landing page on Vercel |

## Agents can draft. Only people can ship.

![An agent's change moves from branch to preview to review. A person publishes it. If the agent tries to publish, the server refuses.](https://raw.githubusercontent.com/Adarshh29/Adarshh29/main/cairn/change-loop.png)

Every change gets its own git branch and its own preview build that never changes. Publishing moves one pointer to the new build. Rolling back moves it back, with nothing to rebuild.

If an agent tries to publish, the server says no. That rule lives in the code, not in a prompt.

## How it runs today

![People and agents reach one control plane, which works with the database, git repos and immutable deployments. The edge serves visitors.](https://raw.githubusercontent.com/Adarshh29/Adarshh29/main/cairn/architecture-today.png)

- **46 tools, one gate.** Every call from MCP, REST or a playbook goes through the same permission check and lands in the audit log, with the agent's reason.
- **Your site stays yours.** It's a plain Astro project. Cairn can also work inside your own GitHub repo: it opens pull requests and reads the preview from your CI.
- **A/B tests without flicker.** The server picks the version before the page loads.

## What's live, and what's next

| | |
|---|---|
| **Live** | 46 MCP tools, permission checks and audit log, a branch and preview per change, publish and instant rollback, review with diffs and comments, Google and GitHub sign-in, OAuth 2.1 for agents, forms, CMS, cookieless analytics with AI-crawler tracking, A/B tests, 9 growth playbooks, site import, GitHub connected mode, Claude Code plugin |
| **In staging** | PostgreSQL with row-level security, the edge on Cloudflare Workers, deployments on R2, queues with retries, Durable Objects for locking, a build sandbox per change |
| **Planned** | Custom domains, Google Search Console data in the SEO audit, dashboard pages for AI visibility and funnels |

![The next version runs on Cloudflare, with labels for what is built, in staging and planned.](https://raw.githubusercontent.com/Adarshh29/Adarshh29/main/cairn/architecture-next.png)

One server was the right way to start, but if it goes down, everything goes down. So Cairn is moving to Cloudflare one piece at a time. New code merges switched off, runs in staging, then gets switched on workspace by workspace.

## Problems I enjoyed solving

### Two people press Publish at the same moment

Making the database layer async turned safe code into a race: two requests could both read "in review", then both publish.

Now a single conditional update claims the change, and the database picks the winner. The second request finds nothing left to claim. If the winner crashes, its claim expires and the change goes back to review.

```sql
UPDATE changes SET status = 'publishing', updated_at = ?
WHERE id = ? AND (status IN ('open', 'in_review')
   OR (status = 'publishing' AND updated_at < ?))  -- claim expired
```

That was one of **16 race conditions** I found and closed in the same change.

### The bug that would have made a new workspace on every restart

At startup, Cairn asked the database for "the first workspace". Once each customer's rows were locked down, that question correctly came back empty, so every restart would have created another default workspace.

A test rule caught it on its first run: any query that doesn't say which workspace it's for fails loudly. The few questions that really need to look across customers now go through one small, separate module.

### One address, many spellings

A security review showed that an internal address could be written in an unusual IPv6 form and slip past a check that only looked at the text. A site import could then have reached places it shouldn't.

The fix was to compare the address itself, not how it's spelled, and to check again on every redirect.

That review was done by a separate AI agent I set loose on Cairn. It found 14 issues. Every critical and high one is fixed, and the exploit tests run on every pull request.

### Forty sites publish in the same minute

![Four frames: 40 jobs arrive, an in-memory line loses them on restart, a durable queue keeps them, and a job that keeps failing is set aside.](https://raw.githubusercontent.com/Adarshh29/Adarshh29/main/cairn/publish-burst.png)

Today the waiting line lives in memory, so a restart would lose it. The new version is a durable queue: workers borrow a job, confirm it only when it's done, and a job that keeps failing is set aside for a person to look at. It's running in staging.

## Numbers

| | |
|---|---|
| **0** | ways for an agent to publish, roll back or change where form data goes |
| **60 → 50** | 60 previews at once against a limit of 50 a day: exactly 50 got through |
| **3** | database engines the test suites run on: SQLite, PGlite and Postgres 16 |
| **26+** | exploit tests on every pull request |
| **28** | steps in the end-to-end test, driven by a real MCP client |
| **10+ min → ~11 s** | a data copy, after sending 500 rows at a time instead of one. The slow run was Pune to a US database, the fast one local |

## What else broke

| What happened | What I learned |
|---|---|
| Production wouldn't start after a database change, though every test passed | Test the thing you ship. CI now builds and boots the real image |
| Postgres tests failed at random in CI | The sandbox clean-up was killing the database, because both used the same user ID |

More of these in the [case study](https://adarshsingh.net/engineering/cairn/#broke).

## A look at the next interface

| Only a person can publish | Analytics |
|---|---|
| ![The publish dialog, with the number of files changed and all checks passing](https://adarshsingh.net/media/cairn/10-publish-modal.webp) | ![Visitors, bookings and AI crawler reads](https://adarshsingh.net/media/cairn/12-analytics.webp) |

![A headline test where version B is ahead but not proven yet](https://adarshsingh.net/media/cairn/13-experiments.webp)

*Prototype screens with sample data.*

---

Built by [Adarsh Singh](https://adarshsingh.net). Questions, or want to try it? [Let's talk](https://cal.com/adarshsingh-net/intro-chat).
