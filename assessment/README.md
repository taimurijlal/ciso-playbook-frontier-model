# Frontier-Model (Mythos) Cybersecurity Readiness Assessment

An executive-level scorecard for how ready your security program is for AI-accelerated offense — the world where frontier models like Claude Mythos Preview let attackers find and weaponize vulnerabilities in hours instead of weeks.

## Files

- **`Mythos-Frontier-Model-Cybersecurity-Readiness.xlsx`** — the blank template. Start here.
- **`Mythos-Frontier-Model-Cybersecurity-Readiness-SAMPLE.xlsx`** — the original 50-question version (domains 1–8) pre-filled with a worked example (fictional company), so you can see what a completed assessment and roadmap look like before you score your own program.

## How it's structured

| Tab | Purpose |
|---|---|
| `Read Me` | Why this exists, how to use it, the 0–4 maturity scale, and sources |
| `Assessment` | The 58 readiness questions across 9 domains — score each 0–4 |
| `Executive Dashboard` | Auto-calculated overall readiness, per-domain scores, RAG status |
| `CISO Charts` | Visual breakdown for exec/board reporting |
| `Remediation Roadmap` | Every gap (score below target) turned into a tracked action with priority, horizon, owner, and status |
| `Frameworks & Sources` | Maps each domain to the standards you likely already report against (SOC 2 / ISO 27001, NIST CSF, MITRE ATT&CK, etc.) |

## The 9 domains

1. Patch & Exposure Velocity
2. Vulnerability Management at Scale
3. Secure Development (Shift-Left)
4. Proactive Vulnerability Discovery
5. Design for Breach / Zero Trust
6. Attack Surface Management
7. Detection & Response Velocity
8. AI Governance & Program Readiness
9. Agentic Offensive Framework Resilience (questions 51–58, covering tools such as ARTEX)

> **Scored an earlier version?** The overall score now averages 9 domains instead of 8, so answer questions 51–58 before comparing totals. Questions 1–50 are unchanged.

## How to use it

1. Go to the **Assessment** tab. For each of the 58 questions, pick a maturity score of 0–4 from the dropdown in the **Score** column.
2. Use the **"What a 4 looks like"** column and the maturity scale in `Read Me` to score honestly and consistently.
3. Add an **Owner** and **Notes/Evidence** for each item — this is what makes the assessment defensible and auditable.
4. The **Executive Dashboard** and **CISO Charts** tabs update automatically — no manual formulas needed.
5. Work the **Remediation Roadmap** tab: filter Priority to HIGH/MEDIUM to see the gaps that need action first, and fill in Target, Owner, Target date, and Status to run it as a plan.

**Tip:** always choose scores from the 0–4 dropdown (they're stored as numbers). Pasting text into the Score column will break the dashboard math.

### The 0–4 maturity scale

| Score | Level | Meaning |
|---|---|---|
| 0 | Not Started | No capability. The risk is unaddressed. |
| 1 | Initial | Ad hoc / reactive; a few pockets, no consistency or ownership. |
| 2 | Developing | Partial coverage; defined intent but inconsistent execution or gaps. |
| 3 | Managed | Consistent, documented, measured across the organization. |
| 4 | Optimized | Automated / AI-augmented, continuous, and operating at machine speed. |

### Readiness bands (overall score)

- **0.00–0.99** — Not Ready (Critical Gap)
- **1.00–1.99** — Emerging
- **2.00–2.99** — Developing
- **3.00–3.49** — Managed
- **3.50–4.00** — Optimized / AI-Ready

## Sources

- Anthropic — [Preparing your security program for AI-accelerated offense](https://claude.com/blog/preparing-your-security-program-for-ai-accelerated-offense)
- Cognizant — [Mythos exposed cybersecurity flaws. Here's how to respond](https://www.cognizant.com/us/en/insights/insights-blog/mythos-exposes-cybersecurity-flaws)
- Cloud Security Alliance — [Project Glasswing and the AI Vulnerability Disclosure Velocity Crisis](https://labs.cloudsecurityalliance.org/research/csa-research-note-ai-vuln-discovery-velocity-disclosure-cris/)
- Cloud Security Alliance — The Third Wave: ARTEX and Agentic Offensive Frameworks (draft v0.83, Nov 24, 2026); domain 9 is paraphrased from this paper and the other sources listed in the `Frameworks & Sources` tab
