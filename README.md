# Shubham Sharma

**Data Engineer** — I build data platforms: ingestion, storage, the query layer, the services on top, and the infrastructure underneath.

Most of my work starts the same way: data that lives in someone else's system, behind a rate-limited API or no API at all, in a shape nobody can query. I turn that into partitioned Parquet on S3 with an Athena query layer, scheduled pipelines that recover from failure, data-quality checks that catch bad runs before anyone sees them, and services that let other people use the result without asking an engineer.

Currently a Data Engineer at an e-commerce advertising company, where I own the data platform end to end.

---

## What I have built and run in production

| System | What it does | Scale / result |
|---|---|---|
| **MCP tool server** | 99 tools over Athena + S3 Parquet, so a non-technical team queries and changes live systems in plain English | 1,500+ tool calls/day · payloads cut 99.6% (264 MB → 1.1 MB) · tokens 66M → 270K · 136 tests |
| **Nightly ETL + data lake** | Scrapers and APIs → partitioned Parquet (PyArrow) on S3 → Athena external tables | 43,991 records/run · 99.88% success · 98 partitions · resumable, audited, monitored |
| **Marketplace intelligence service** | FastAPI + scheduler + browser automation + LLM layer over 4 providers | 20 internal users · 1,083-item job: 9 h → 18 min · 193 release checks |
| **OAuth integration suite** | 4 approved marketplace API integrations | Fernet-encrypted tokens · HMAC-signed state · RSA request signing |
| **Review syndication audit** | Proves whether a brand's reviews actually render on retailer pages | 15 retailers · 40,505 SKUs · 215,355 checks · page-level proof |
| **Pipeline control plane** | 30 cron jobs / 44 legacy scripts → 12 validated programs, one control workbook | Offline-testable with fake cloud adapters · schema validation |
| **Cloud infrastructure** | AWS estate and its security; led the technical side of an external audit | CodeQL, Dependabot, Config, Inspector, Macie, CloudTrail → SIEM · ~USD 600/yr saved on migration |

---

## Stack

**Languages** Python · SQL · JavaScript · Bash

**Data** ETL/ELT · pandas · PyArrow / Parquet · AWS Athena (Glue Data Catalog) · S3 data lakes · partitioned external tables · data-quality checks

**Cloud & ops** AWS (S3, Athena, EC2, IAM, CloudWatch, CloudTrail, SSM, VPC endpoints, Inspector, Macie, Config) · Linux · nginx · gunicorn/uvicorn · Docker · cron · pm2/systemd

**Backend & APIs** FastAPI · Flask · REST · OAuth 2.0/2.1 (PKCE) · JWT/JWKS · HMAC · RSA signing · rate-limit and retry design

**AI / LLM** MCP servers (FastMCP) · LLM agents and tool calling · prompt and context design · token/cost optimisation

**Testing & security** pytest · regression suites (2,000+ checks across builds) · Fernet encryption · TOTP/MFA · RBAC · CodeQL · Dependabot

---

## Education

**MCA**, Dr. A.P.J. Abdul Kalam Technical University — 7.99 CGPA, First Division with Honours
**B.Sc. Physical Science (with Computer Science)**, University of Delhi — 8.27 CGPA, First Division

Currently preparing for the **AWS Certified Data Engineer – Associate**.

---

## A note on the repositories here

Most of what I build runs inside a company and its source stays there. The repositories on this profile are
write-ups: architecture, design decisions, trade-offs and the things that went wrong — the parts that are
actually worth reading. Where a project is public-facing I link it.

📫 Reach me on [LinkedIn](https://www.linkedin.com/in/shubhamdu/)
