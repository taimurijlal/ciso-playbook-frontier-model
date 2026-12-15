# The CISO Playbook for Frontier Model Attacks

**Defending Against Mythos & AI-Accelerated Cyber Attacks**

Course resources: a cybersecurity program readiness assessment and two ready-to-import n8n automation workflows that show how to defend at the speed AI-accelerated attackers now operate at.

Frontier models have collapsed the time, skill, and cost required to find and weaponize software vulnerabilities. The defining problem for security programs today is the gap between **discovery abundance** and **remediation scarcity** — attackers use AI to find bugs by the thousands while defenders still triage and patch by hand. These resources give you both sides: a way to measure how ready your program is for that world, and two working automations that close the gap.

## What's in this repo

| Folder | What it is | Format |
|---|---|---|
| [`assessment/`](assessment/) | 58-question cybersecurity program readiness assessment, with an auto-scoring dashboard and remediation roadmap | Excel (`.xlsx`) |
| [`workflows/`](workflows/) | Two automation workflows: vulnerability prioritization (KEV + EPSS + asset context) and a multi-agent SOC triage/investigation/response pipeline | n8n (`.json`) |

See the README inside each folder for setup instructions.

## Quick start

1. **Assess your program.** Open `assessment/Mythos-Frontier-Model-Cybersecurity-Readiness.xlsx`, work through the 58 questions in the `Assessment` tab, and watch the `Executive Dashboard` and `Remediation Roadmap` tabs populate automatically. Look at the `-SAMPLE.xlsx` file first if you want to see a worked example before you start (it covers the original 50 questions, domains 1–8).
2. **Automate vulnerability triage.** Import `workflows/vulnerability-prioritization-pipeline.n8n.json` into n8n to see how KEV + EPSS + asset context turns a raw CVSS-sorted backlog into a defensible, machine-speed priority queue.
3. **Automate SOC investigation.** Import `workflows/soc-incident-response-agent.n8n.json` into n8n to see a multi-agent (triage → investigate → respond) pipeline that reduces analyst toil while keeping a human in the loop for containment.

## Requirements

- **Assessment:** Microsoft Excel or Google Sheets (upload the `.xlsx` to Sheets — the dropdowns and formulas convert cleanly).
- **Workflows:** An [n8n](https://n8n.io) instance (cloud or self-hosted, n8n v1.6x+). Free-tier n8n Cloud or a local Docker install both work.

## Sources referenced in the assessment

- Anthropic — *Preparing your security program for AI-accelerated offense*
- Cognizant — *Mythos exposed cybersecurity flaws. Here's how to respond*
- Cloud Security Alliance — *Project Glasswing and the AI Vulnerability Disclosure Velocity Crisis*
- Cloud Security Alliance — *The Third Wave: ARTEX and Agentic Offensive Frameworks* (draft v0.83)

---

© Taimur Ijlal. Course materials for *The CISO Playbook for Frontier Model Attacks*. All rights reserved — provided to enrolled students for personal, educational use.
