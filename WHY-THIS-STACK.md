# Why this stack

Short answers to "why this one?" for the main choices in [Cairn](README.md).

## The two decisions behind everything

**Start on one server.** Cairn began as one app, one database file and git on disk. That was the fastest way to find out whether the idea worked.

**Move the parts that outgrow it.** Serving many sites, running many builds and handling bursts of work all need more than one server. Those parts are moving to Cloudflare, tested in staging first.

## Why this one?

| Choice | Why | What I'd have to accept |
|---|---|---|
| **MCP** | People already have an AI they like. MCP lets Claude, ChatGPT and Cursor use the same tools, so I don't build one integration for each | It's a young standard and still changing |
| **Hono** | It's small, and the same code can run on a normal server today and on Cloudflare later, with small changes | It gives you less out of the box than a big framework |
| **zod** | One description of each tool's input does two jobs: it checks what comes in and generates the tool docs, so they don't drift apart | Every tool needs its input written out properly |
| **Astro and git** | A customer's site is a normal project they own and can take away. Git gives each change its own branch and a full history | Customers get code, not a drag-and-drop editor |
| **SQLite, to start** | One file and nothing extra to run. Good for proving the idea | One writer at a time, on one machine |
| **PostgreSQL, next** | It can keep each customer's rows separate inside the database itself, so one forgotten filter in my code can't show someone else's data. It also handles many servers at once | Every question to the database is now a trip over the network, so I count them |
| **Neon** | Managed Postgres, with copies of the database I can branch for testing changes | It's another company to rely on |
| **Drizzle** | Database changes are written down as files and applied in order, close to plain SQL | I still need to know SQL well |
| **Cloudflare Workers** | Sites are served close to the visitor, and it scales up and down by itself | Code has to fit the platform's limits |
| **R2** | Finished builds never change, which suits simple file storage, and there's no charge for sending files out | It stores files, so finding the live version is a separate job |
| **KV** | Very fast lookup of which build is live for each site | A publish can take up to about a minute to reach everywhere. Previews have their own address, so they aren't affected |
| **Durable Objects** | A lock in one server's memory stops working once there are two servers. This gives each change and each site one shared place to take turns | It ties that part of Cairn to Cloudflare |
| **Queues** | A burst of publishes waits safely in line, retries if something fails, and survives a restart | A job can occasionally run twice, so repeats must be harmless |
| **GitHub App** | Access is limited to the repos a customer picks, and isn't tied to one person's token | More setup than pasting in a token |
| **Docker** | The whole app ships as one package. Every pull request builds it, starts it and checks that it answers | An extra build step on every change |

## Choices I decided against

- **Kubernetes.** At this size I'd spend more time running the cluster than building the product.
- **One Cloudflare project for every customer site.** It runs into account limits. One shared edge that knows which site to serve is simpler.
- **A separate analytics database.** Postgres can count visitors exactly, which the A/B tests need. I'd look again at around 50 million events a month.

---

Cloudflare, PostgreSQL and the queue are running in staging and move to production next. See [what's live](README.md#whats-live-and-whats-next).
