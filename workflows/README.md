# n8n Automation Workflows

Two working [n8n](https://n8n.io) workflows that show how to run vulnerability management and incident response at machine speed instead of manual speed. Both are demo-scale but built on production patterns — swap the static/demo data source for your real tooling and they run as-is.

## Import instructions (both workflows)

1. In n8n: **Workflows → Add workflow → Import from File** (or the `⋯` menu → Import), and select the `.json` file.
2. n8n will show the nodes with credentials unassigned — the exported files reference the original author's credentials, which won't exist in your instance. Click each flagged node and select or create your own credential (see per-workflow list below).
3. Update any Google Sheet / Slack channel references to point at your own sheet and channel (see per-workflow notes below).
4. Read the sticky notes on the canvas — each workflow has inline notes explaining the design decisions and gotchas.

---

## 1. `vulnerability-prioritization-pipeline.n8n.json`

**Vulnerability Prioritisation Pipeline (KEV + EPSS + Asset Context)**

Turns a raw, CVSS-sorted vulnerability backlog into a defensible, context-aware priority queue — the same approach behind Domain 1 and 2 of the readiness assessment (Patch & Exposure Velocity, Vulnerability Management at Scale).

**Why context beats severity alone:** a CVSS 9.8 on an air-gapped internal box is not the same risk as a CVSS 7.5 on an internet-facing edge device with confirmed active exploitation. This pipeline scores on **KEV status + EPSS probability + asset exposure + business criticality**, not CVSS alone — then shows you how many "critical" findings that reprioritizes.

### Pipeline stages

1. **Ingest** — static demo data (6 fields required: `cve, asset, cvss, internetFacing, criticality, owner`). Swap this node for a real feed: Qualys, Tenable, Wiz, Defender, Inspector, Snyk, Trivy, etc.
2. **Enrich** — queries two live public APIs:
   - **EPSS** (FIRST.org) — probability of exploitation in the next 30 days
   - **CISA KEV catalog** — confirmed exploitation in the wild
3. **Score & Prioritise** — a Python code node partitions the merged KEV/EPSS/findings streams by shape and assigns `P0`–`P3` with SLA days (`P0`=1 day, `P1`=7, `P2`=30, `P3`=90). Every finding gets a `rationale` array — the auditable reasoning behind the score.
4. **Decide** — P0 findings branch to emergency ticket + Slack notification; everything else queues into standard remediation.
5. **Dashboard Summary** — quantifies how many findings were promoted/demoted vs. a severity-only (CVSS ≥ 9.0 = critical) worldview, and writes results to Google Sheets.
6. **Optional AI layer** — an Anthropic Claude node (disabled by default) explains the prioritization decision in plain language. It is explicitly instructed *not* to alter the priority or invent exploitation evidence — the model narrates the decision, it doesn't make it.

### Credentials needed

| Node | Credential type |
|---|---|
| Write Results (Google Sheets) | Google Sheets OAuth2 |
| Send a message (Slack) | Slack OAuth2 |
| Anthropic Chat Model *(optional AI explainer)* | Anthropic API key |

### Notes

- The EPSS thresholds (`EPSS_HIGH = 0.10`, `EPSS_MED = 0.01`) and CVSS threshold in the `Score & Prioritise` node are **demonstration values, not industry standards** — FIRST is explicit that there's no universal EPSS cutoff. Calibrate against your own remediation capacity.
- `Query CISA KEV` is set to **Execute Once** — it's a single catalog download, not a per-CVE lookup.
- n8n's native Python runner (used in the code nodes) can't reference other nodes directly (no `_input`, no `$('Node Name')` — only `_items`) and blocks stdlib imports. That's why a `Merge` node pushes all three data streams into one input first, and why dates are stamped by a downstream `Set` node instead of inside Python (`$now` isn't available there).
- Trigger: manual (`Run Demo`) for testing, or `Weekly Schedule` (Mondays 07:00) for a recurring run — wire your ingest node to the schedule trigger for production use.

---

## 2. `soc-incident-response-agent.n8n.json`

**SOC-Demo — Expanded Investigation Evidence**

A multi-agent SOC pipeline: a new alert row in Google Sheets triggers a **Team Lead agent** that orchestrates a **Triage agent** → **Investigation agent** → **Response agent** chain, mirroring how a real SOC escalates work from Tier-1 to Tier-2 while keeping humans in control of containment.

### Agent chain

1. **SOC Team Lead Agent** (orchestrator) — always calls Triage first; only calls Investigation if severity is MEDIUM or above; then hands off to Response. Deterministic, not creative — never invents facts.
2. **Triage Agent** (Tier-1) — first-level severity call (`LOW`/`MEDIUM`/`HIGH`/`CRITICAL`) and noise filter. Does not investigate or recommend remediation. Clear LOW events stop the pipeline here — this is the alert-fatigue reducer.
3. **Investigation Agent** (Tier-2) — enriches the event using four **read-only** evidence tools: User History, Identity Events, Endpoint Events, Cloud Activity. Correlates by user/time, states evidence gaps explicitly, never invents logs or IPs. Does not assign severity or recommend action.
4. **Response Agent** — the only agent with write permissions (Slack + spreadsheet). HIGH/CRITICAL → Slack message to the incident channel *and* update the alert record; LOW/MEDIUM → update the record only. One action per event, no speculation.

**AI investigates. It does not contain or remediate.** — the workflow is scoped so the agents accelerate Tier-1/Tier-2 triage and investigation, while any actual containment action stays a human decision.

### Setup: Google Sheet structure

Create one Google Sheet with these tabs (the demo trigger polls every minute for new rows):

| Tab | Purpose |
|---|---|
| `Alerts` (or your trigger sheet) | Incoming alerts — needs `AlertID`, `Date`, `Event`, `User` columns at minimum |
| `EventHistory` | User History tool source |
| `IdentityEvents` | Identity Events tool source |
| `EndpointEvents` | Endpoint Events tool source |
| `CloudActivity` | Cloud Activity tool source |

All four evidence tools filter on `User` in this lightweight demo — in production, also correlate on host, IP, resource, identity, and time window.

### Credentials needed

| Node | Credential type |
|---|---|
| New Alert Added (trigger), Get User History, Get Identity/Endpoint Events, Get Cloud Activity, Update row in sheet | Google Sheets OAuth2 |
| Send a message in Slack | Slack OAuth2 |
| OpenRouter Chat Model (×4 — one per agent) | OpenRouter API key |

### Notes

- Point every Google Sheets node at your own spreadsheet and every Slack node at your own channel before running — the imported file references the original demo sheet/channel, which you won't have access to.
- The four LLM sub-nodes all run through OpenRouter, so you can swap the underlying model per agent without touching the agent logic.
