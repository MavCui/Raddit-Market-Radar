<p align="center">
  <img src="./assets/readme-cover.webp" alt="Reddit Market Radar: a gramophone horn catching one signal" width="100%">
</p>

# Reddit Market Radar

**People describe the product they wish they could buy, in public, every day. This finds the posts worth answering.**

Radar collects posts from the subreddits you choose, works out who is asking and how badly they need it, and ranks them. You get a short list with quotes as evidence, not a dashboard of mentions.

<p align="center">
  <img src="./docs/figure-radar-scope.svg" alt="Radar scope with the four leads from the bundled demo. A salon owner struggling with WhatsApp booking scores 89.2 and lands in the Hot ring. The other three score 81.1, 77.6 and 74.8 and land in the Qualified ring. The score is 25 percent intent, 20 ICP match, 15 pain, 15 product fit, 10 urgency, and 5 each for budget, engagement and freshness." width="100%">
</p>

## Try it with no accounts

The whole system runs on bundled sample posts and a mock model. No Reddit key, no LLM key.

```bash
git clone https://github.com/MavCui/Raddit-Market-Radar.git
cd Raddit-Market-Radar/apps/api
python3.11 -m venv .venv && source .venv/bin/activate   # Python 3.10+
pip install -r requirements.txt

python demo_slice.py              # prints the four leads in the figure
uvicorn app.main:app --reload     # API and Swagger at localhost:8000/docs
```

For the interface, in a second terminal:

```bash
cd apps/web && npm install && npm run dev     # localhost:3000
```

Open **Radar Setup** to seed subreddits and keywords, then run a mock scan.

<p align="center">
  <img src="docs/screenshot-overview.png" alt="Overview dashboard with hot leads, competitor signals and top opportunities" width="100%">
</p>

## Why the salon owner is number one

Take the top lead apart and nothing is hidden:

| | Sub-score | × Weight | = Points |
|---|---:|---:|---:|
| Intent: asks for a system outright | 100 | 25% | 25.0 |
| ICP: small-business owner | 100 | 20% | 20.0 |
| Pain: double bookings, no-shows | 100 | 15% | 15.0 |
| Product fit: booking | 100 | 15% | 15.0 |
| Urgency | 60 | 10% | 6.0 |
| Freshness | 80 | 5% | 4.0 |
| Engagement | 65 | 5% | 3.3 |
| Budget: no figure named | 20 | 5% | 1.0 |
| **Opportunity score** | | | **89.2** |

Every sub-score is stored with the post. Change a weight in **Settings**, press **Rescore**, and the feed reorders without calling the model again.

Two more scores answer the neighbouring questions: **Channel Score** for which subreddits deserve your time, and **Active User Score** for who is worth knowing in them.

## From post to follow-up

```mermaid
flowchart LR
    A["Collect<br/>mock or live Reddit"] --> B["Dedupe"] --> C["Analyse<br/>schema-checked"] --> D["Score"] --> E["Feed"]
    E --> F["Human triage"]
    D --> G["Trends, competitors,<br/>daily and weekly reports"]
```

- **A bad answer stays local.** If the model fails on one post, the scan carries on.
- **Scans can repeat.** Collection is idempotent and keeps checkpoints, so a restart does not create duplicates.
- **Reports use structured insights**, never a second pass over raw text.
- **A person makes contact.** Radar suggests an angle; it does not post or message.

## Going live

Copy `.env.example` to `.env`, set `SOURCE_ADAPTER=reddit` and `LLM_PROVIDER=openai-compatible`, and add your credentials. The interface does not change.

<details>
<summary><b>All live settings</b></summary>

```bash
SOURCE_ADAPTER=reddit
REDDIT_CLIENT_ID=...          REDDIT_CLIENT_SECRET=...
LLM_PROVIDER=openai-compatible
LLM_API_KEY=...               LLM_BASE_URL=https://api.openai.com/v1
DATABASE_URL=postgresql+asyncpg://medo:medo@localhost:5432/medo_radar
SCHEDULER_ENABLED=true        SCAN_NEW_INTERVAL_MINUTES=10
```

Live Reddit and Postgres also need `pip install async-praw asyncpg`. `/health` and `/api/status` report which mode is active.

</details>

<details>
<summary><strong>Tech stack & data flow</strong></summary>

**Backend** — FastAPI · async SQLAlchemy 2.0 · Pydantic v2 · SQLite (dev) / Postgres + pgvector (prod)
**Frontend** — Next.js 14 (App Router) · TypeScript · Tailwind · TanStack Query
**Workers** — in-process asyncio scheduler (MVP) → Celery Beat (prod); scan service unchanged

```
             ┌────────────────────────────────────────────┐
 Next.js  ──▶│  FastAPI                                     │
 Dashboard   │   routers: projects · radar · analytics       │
             │   services: scan · scoring · channel_score ·  │
             │             active_user · scheduler · report  │
             │   adapters: SourceAdapter (Reddit, …)         │
             │   llm:      LLMProvider · Embedding           │
             └───────────────┬───────────────┬──────────────┘
                     ┌────────▼─────┐  ┌───────▼──────┐
                     │  PostgreSQL  │  │    Redis     │  (prod)
                     │  + pgvector  │  │  Celery broker│
                     └──────────────┘  └──────────────┘
```

Everything runs on SQLite + mock adapters for local dev; the same interfaces back the Postgres/Redis stack via `docker-compose.yml`.

</details>

<details>
<summary><strong>Repository layout</strong></summary>

```
apps/api/            FastAPI backend
  app/adapters/      SourceAdapter (mock + Async PRAW)
  app/llm/           LLMProvider + Embedding (mock + OpenAI-compatible)
  app/services/      scoring · channel_score · active_user · scan · scheduler · report
  app/routers/       projects · radar · analytics
  tests/             unit + API integration (12 tests)
  demo_slice.py      end-to-end demo
apps/web/            Next.js 14 dashboard (9 pages)
fixtures/reddit/     mock data
docs/                PRD · ARCHITECTURE · DATA_MODEL · API · PROMPTS · DEVELOPMENT
docker-compose.yml   Postgres + Redis + API (full stack)
```

</details>

## Where it stands

A working MVP, with 12 passing tests on the mock path. It is a single-tenant internal tool with no login. The scheduler runs in-process, embeddings are mocked, and the `recency` and `growth` channel sub-scores are placeholders until there is history to compare against. Next: more sources, CRM export, and authentication.

**Documentation:** [Product](docs/PRD.md) · [Architecture](docs/ARCHITECTURE.md) · [Data model](docs/DATA_MODEL.md) · [API](docs/API.md) · [Prompts](docs/PROMPTS.md) · [Development](docs/DEVELOPMENT.md)

Issues and pull requests are welcome. Please keep the mock path green: it is what lets anyone run this without credentials.

## Licence

[MIT](LICENSE)
