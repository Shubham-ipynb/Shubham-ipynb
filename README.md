# Shubham Sharma

**Data & Platform Engineer** — I build the systems a business runs on: ingestion, storage, the query layer, the services on top, and the infrastructure underneath.

Most of my work starts the same way: data that lives in someone else's system, behind a rate-limited API or no API at all, in a shape nobody can query. I turn that into partitioned Parquet on S3 with an Athena query layer, scheduled pipelines that recover from failure, data-quality checks that catch bad runs before anyone sees them, and services that let other people use the result without asking an engineer.

Three years at an e-commerce advertising company serving 60+ brands across Amazon, Walmart, Flipkart and Myntra, where I own the data platform end to end — and most of the internal products that sit on it.

---

## ▶ Use the interfaces, don't just read about them

### **[shubham-ipynb.github.io/live-demos](https://shubham-ipynb.github.io/live-demos/)**

Real production front-ends, running live in your browser, rebuilt against **entirely synthetic data**.

---

## Data & platform engineering

| Project | What it does | Scale / result |
|---|---|---|
| **[MCP tool server](https://github.com/Shubham-ipynb/mcp-athena-tool-server)** | 99 tools over Athena + S3 Parquet, so a non-technical team queries and changes live ad campaigns in plain English | 1,500+ calls/day · payloads −99.6% (264 MB → 1.1 MB) · tokens 66M → 270K · 136 tests |
| **[Marketplace data lake](https://github.com/Shubham-ipynb/marketplace-data-lake)** | Nightly ETL from scrapers and APIs into partitioned Parquet on S3, queried through Athena | 43,991 records/run · 99.88% success · 98 partitions · resumable and audited |
| **[Listing intelligence platform](https://github.com/Shubham-ipynb/listing-intelligence-platform)** | Price, stock, rank, content and delivery tracked across 6 marketplaces, credit-costed and scheduled | 20 users · 1,083-item job 9 h → 18 min · 193 release checks |
| **[Pipeline control plane](https://github.com/Shubham-ipynb/pipeline-control-plane)** | 30 cron jobs / 44 legacy scripts → 12 validated programs driven by one control workbook | Offline-testable against fake cloud adapters |
| **[Review syndication audit](https://github.com/Shubham-ipynb/review-syndication-audit)** | Proves whether a brand's reviews actually render on retailer pages | 15 retailers · 40,505 SKUs · 215,355 checks |

## Platforms & products

| Project | What it does | Highlights |
|---|---|---|
| **[Prism — AI listing-image studio](https://github.com/Shubham-ipynb/prism-listing-image-studio)** | Researches a product, plans 9 image slots, generates, grades its own output with a vision model, takes designer notes | Claude Agent SDK · 18,497 tagged references · per-project credit budgets · caught a factual conflict before anything was drawn |
| **[CloudPix image platform](https://github.com/Shubham-ipynb/cloudpix-image-platform)** | 48 image/PDF tools that run entirely in the browser — no upload — plus an S3-backed workspace | Live in production · per-marketplace link-sheet export |
| **[Walmart ads manager](https://github.com/Shubham-ipynb/walmart-ads-manager)** | Full Sponsored Products platform: bidding, multipliers, harvesting, dayparting, rules engine | Automations propose into a review queue, never apply silently |
| **[Walmart seller onboarding](https://github.com/Shubham-ipynb/walmart-seller-onboarding-platform)** | Self-serve OAuth onboarding across Walmart Marketplace and Walmart Connect | Removed credential-collection-by-email entirely |
| **[Replicolor Studio](https://github.com/Shubham-ipynb/replicolor-studio)** | N photographic colourways from one product photo; AI builds the mask, deterministic LAB transfer paints the pixels | 45 MCP tools · 156/156 tests · colour leak 33,704 px → 0 |
| **[Demand & inventory planner](https://github.com/Shubham-ipynb/demand-inventory-planner)** | 52-week forward demand model: projection vs actual, inbound, weeks of stock, recommended shipment | Local-first — the planner owns the data, no server, no account |

## Security & access

| Project | What it does | Highlights |
|---|---|---|
| **[OAuth 2.1 authorization server](https://github.com/Shubham-ipynb/oauth21-authorization-server)** | Written from the specs to guard an MCP endpoint — AI clients self-register, consent, get scoped tokens | **6 RFCs** · PKCE · RS256 + JWKS · verification at nginx · three-tier permission scoping |
| **[TOTP access manager](https://github.com/Shubham-ipynb/totp-access-manager)** | Team-shared two-factor secrets without the group-chat screenshot | Seeds encrypted at rest, codes generated server-side, every reveal audited |
| **[HR document portal](https://github.com/Shubham-ipynb/hr-document-portal)** | Employee documents encrypted at rest under a rotatable, KDF-wrapped master key | Idempotent bulk ingestion · quarantine queue · append-only audit |
| **[KSecure — dark pattern detection](https://github.com/Shubham-ipynb/ksecure-dark-pattern-detection)** | Chrome extension that finds, classifies and explains manipulative design on shopping pages | Two-stage Bernoulli Naive Bayes · Princeton corpus · university team project |

**Also:** 4 approved OAuth 2.0 / API integrations (Amazon SP-API, Amazon Ads, Walmart Marketplace, Walmart Connect) with Fernet-encrypted tokens, HMAC-signed state and RSA request signing — and ownership of the AWS estate and its security, including the technical side of an external audit (CodeQL, Dependabot, Config, Inspector, Macie, CloudTrail → SIEM).

---

## A few things I'm proud of

**9 hours → 18 minutes.** A 1,083-product extraction job was slow, and the obvious answer — "add workers" — would have multiplied the proxy bill and fixed nothing. Profiling found a quadratic inner loop instead. Hoisting the per-run setup out of it gave a 30× speedup with no extra concurrency and no extra cost. *Measure before you parallelise.*

**66M → 270K tokens.** The MCP server was returning whole result sets to an LLM that needed a summary. Profiling the response payloads cut them 99.6%, and the token bill with them — same answers, 1/244th of the cost.

**A factual conflict caught before anything was drawn.** Prism's research stage found the source data disagreed with itself about a product's burn time (30–40 h vs 40–50 h). That is the error that otherwise reaches a live listing and becomes a compliance problem rather than a design one.

**33,704 leaking pixels → 0.** Recoloured product photos had a visible fringe because the mask treated anti-aliased edge pixels as in-or-out. They are genuinely partially transparent, so modelling them that way removed the artefact — and it is now asserted on every run rather than checked by eye.

---

## Stack

**Languages** Python · SQL · JavaScript · Bash

**Data** ETL/ELT · pandas · PyArrow / Parquet · AWS Athena (Glue Data Catalog) · S3 data lakes · partitioned external tables · data-quality checks · Power BI

**Cloud & ops** AWS (S3, Athena, EC2, IAM, CloudWatch, CloudTrail, SSM, VPC endpoints, Inspector, Macie, Config) · Contabo VPS · Linux · nginx · gunicorn/uvicorn · systemd · pm2 · Docker · cron

**Backend & APIs** FastAPI · Flask · REST · OAuth 2.0/2.1 (PKCE) · JWT/JWKS · HMAC · RSA signing · rate-limit and retry design · Amazon SP-API · Amazon Ads API · Walmart Marketplace & Connect APIs

**Extraction** Playwright · Selenium · BeautifulSoup · curl_cffi · proxy rotation · anti-bot handling

**AI / LLM** MCP servers (FastMCP) · Claude Agent SDK · LLM agents and tool calling · vision models for QA · prompt and context design · token/cost optimisation · PyTorch · OpenCV · SAM · CLIP

**Testing & security** pytest · regression suites (2,000+ checks across builds) · Fernet / AES-GCM · TOTP/MFA · RBAC · CodeQL · Dependabot

---

## Education

**MCA**, Dr. A.P.J. Abdul Kalam Technical University — 7.99 CGPA, First Division with Honours
**B.Sc. Physical Science (with Computer Science)**, University of Delhi — 8.27 CGPA, First Division

Currently preparing for the **AWS Certified Data Engineer – Associate**.

---

## A note on the repositories here

Most of what I build runs inside a company and its source stays there. **These repositories are write-ups** — architecture, design decisions, trade-offs, and the things that went wrong, which are the parts actually worth reading.

Where you see a screenshot or a live demo, it is the real interface **rebuilt against entirely synthetic data**: fictional companies, fictional people, fictional documents and invented identifiers. No employer data, no client data, no credentials and no source code are published anywhere on this profile.

📫 [LinkedIn](https://www.linkedin.com/in/shubhamdu/) · [Interactive demos](https://shubham-ipynb.github.io/live-demos/)
