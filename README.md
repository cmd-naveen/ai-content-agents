# AI Content Agents

### A cloud team of five AI agents that plans, researches, writes, designs, reviews and schedules WordPress articles

**Runs 24/7 on one server · Rules enforced by code · Human-owned rulebook · Live dashboard**

---

This system takes a batch of keywords and turns each one into a finished WordPress article: researched against the live search results, written, illustrated, reviewed on desktop and mobile, and scheduled into a publishing calendar. It keeps running with my laptop switched off, and it only asks for me when one of my own rules says a human has to decide.

I designed and built it for the content team I work with, using AI coding tools. I wrote the specification and the rulebook, decided how the agents work and what they are allowed to do, directed the AI agents that wrote the code, and tested and ran the result.

![The live dashboard: an isometric office where each agent shows what it is doing](./assets/dashboard.jpg)

*The live dashboard. Each agent has a desk, a status and a job card, and the board on the right shows the article in progress. Office artwork is MIT-licensed pixel art from the open-source Claude-Office project.*

## The team

| Agent | Role | What it does |
|---|---|---|
| **Captain** | Team lead | Takes in keywords, groups them, assigns calendar slots, watches pace, quality and budget, sends reports |
| **Scout** | Researcher | Reads the live search results and competitor pages, collects and verifies facts and items, builds the article plan, desk-checks the draft |
| **Scribe** | Writer | Writes the article from Scout's plan and handles revisions |
| **Pixel** | Designer | Produces the featured image and in-article cards from HTML templates |
| **Chief** | Publishing head | Reviews the rendered article on desktop and mobile against an 8-point rubric, then approves, sends it back or escalates |

Together they cover work normally split across writers, an editor, a content strategist and a graphic designer.

## How an article moves through the system

```mermaid
flowchart TD
    A[Keyword batch] --> B[Captain: intake, safety checks, calendar slot]
    B --> C[Scout: live SERP + competitor research]
    C --> D[Scout: article plan]
    D --> E{Plan passes checks?}
    E -- no --> D
    E -- yes --> F[Scribe: writes structured blocks]
    F --> G[Hard-rule validators]
    G -- fail --> H[Local repair or bounded revision]
    H --> G
    G -- pass --> I[Pixel: featured image + cards]
    I --> J[Renderer: WordPress draft]
    J --> K[Chief: desktop + mobile visual review]
    K -- send back --> H
    K -- approve --> L[Scheduled into calendar slot]
    K -- escalate --> M[Held for human decision]
```

1. **Intake.** Captain checks each keyword for duplicates, for topics the site already ranks for, and for sensitive subjects, then gives it a calendar slot. Articles are drip-published on a cadence, never all at once.
2. **Research.** Scout measures the top-ranking pages (length, structure, item counts) and gathers source material. Scraped pages are treated as untrusted data and never as instructions.
3. **Plan.** A plan is built from that research and validated before any writing is paid for.
4. **Write.** Scribe outputs structured block JSON, not HTML. A deterministic renderer turns it into WordPress blocks, limited to what the site's theme supports.
5. **Validate.** Code checks every draft against hard rules: originality, link health, counts, format, banned phrases. Mechanical slips are repaired locally with no model call. Anything else gets a small, bounded revision.
6. **Design.** Pixel renders images from HTML templates in a headless browser. Photos pass an automated suitability check first.
7. **Review.** Chief gets the full article, the source text and tiled desktop and mobile screenshots of the real preview. Approval needs a minimum score on every axis, with stricter bars for accuracy and layout.
8. **Publish.** Approved articles are scheduled into their slot. Anything flagged is held for me.

## What it produces

![A test site filled with articles the agents researched, wrote, illustrated and scheduled](./assets/output-site.jpg)

*A test site running on articles the agents produced, including the featured images.*

## Guardrails

- **Code enforces rules. Models make judgement calls.** A hard-rule failure blocks the pipeline, whatever a model thinks of the draft.
- **The rulebook belongs to a human.** It lives in its own repository that only I can merge into. Agents read it and cannot change it. Every job pins the exact rulebook version it started with.
- **Permissions are real permissions.** Each agent has a WordPress account with only the capabilities it needs. The writer cannot publish or delete. The reviewer is an editor, not an admin.
- **Review is never skipped.** If a job runs late, its slot moves later.
- **Sensitive topics are held.** Health, finance, legal and safety articles are written under stricter rules and wait for my approval.
- **No AI-generated faces of real people.**
- **Everything is logged.** Each action appends an event to the job's card, which feeds the dashboard, reports and audits.

## Reliability

- **Crash recovery.** Work is checkpointed after each stage, so a restart resumes from the last checkpoint and paid steps are not repeated.
- **Stalled-job detection.** Jobs owned by a worker with no heartbeat are released and resumed.
- **No duplicates.** Per-job locks and idempotent uploads prevent double runs, duplicate posts and duplicate media.
- **Classified failures.** Rejected requests stop immediately, outages get one automatic retry, and nothing retries in a loop.
- **Tested.** 700+ automated tests across 51 test modules cover the pipeline, validators, recovery, budget and WordPress integration.

## Cost control

- Cheaper models handle research, planning and image checks. The stronger model is used only for writing and review.
- Research summaries and image judgements are cached. Drafts and reviews never are.
- A budget guard checks the monthly cap before every paid call, alerts as it approaches and pauses intake when it is reached.
- Every model call is logged with tokens, cost and latency, so cost per approved article is measured, not guessed.

## Live dashboard and operations

- A live dashboard shows each agent, the job it is on and every job's event history, updated in real time over WebSocket.
- A Telegram bot sends alerts and a daily report, with buttons to retry, close, publish or keep an article as a draft.
- The database is backed up nightly to object storage.
- The server exposes no public web ports. Access goes through a tunnel with single-user login.

## Tech stack

| Layer | Technology |
|---|---|
| Language and runtime | Python 3.12, Docker Compose, one DigitalOcean droplet |
| Database and task queue | PostgreSQL 16 (also the queue, with LISTEN/NOTIFY for live events) |
| API and dashboard | FastAPI (REST + WebSocket) |
| AI | Anthropic Claude models through the official Python SDK, Pydantic contracts for every input and output |
| Search data | DataForSEO |
| Scraping and rendering | Headless browser with tiered fetching, also used for image templates and preview screenshots |
| WordPress | REST API plus a small custom bridge plugin for signed previews |
| Infrastructure | Cloudflare Tunnel, Access, R2 and a Worker health check |
| Operations | Telegram bot for alerts, reports and approvals |
