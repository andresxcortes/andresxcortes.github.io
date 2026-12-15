---
title: "Will anyone pay to secure AI-built products? A hypothesis log"
summary: "Five open hypotheses about the market for securing AI-built software, with dated, sourced evidence for and against each. Updated weekly; conclusions will change."
type: "working-paper"
authors: ["Andrés Cortés"]
status: "Work in progress · evidence as of Nov 16, 2026"
date: 2026-11-16
services: ["AI security"]
featured: false
draft: false
---

> **Working paper, updated in place.** This is an open log, not a finished argument. Rows are added weekly as events happen, and evidence that weakens a hypothesis is logged as carefully as evidence that supports it. No hypothesis has been settled yet.

The evidence that AI-built software ships insecure is strong. The evidence that its builders will pay to fix it is weak. This log tracks which of the two is moving.

## The case, and where it is weak

| Claim | Evidence | Limit |
| --- | --- | --- |
| Many products are now built by people who cannot review the code | Lovable reports 8 million users, about four in five non-technical ([webhosting.today](https://webhosting.today/2026/06/10/lovable-bolt-and-replit-are-generating-millions-of-projects-every-week-traditional-hosting-is-not-where-they-land/)). A quarter of Y Combinator's Winter 2025 startups had codebases about 95% AI-generated ([TechCrunch](https://techcrunch.com/2025/03/06/a-quarter-of-startups-in-ycs-current-cohort-have-codebases-that-are-almost-entirely-ai-generated)) | Most of those builders make prototypes and internal tools with no regulated data and no budget. The YC founders were mostly technical |
| AI-generated code is insecure by default | Veracode's 2025 test found OWASP Top 10 flaws in 45% of tasks across 100+ models; its 2026 report puts the security pass rate at 56%, unchanged ([2025](https://www.veracode.com/press-release/ai-generated-code-poses-major-security-risks-in-nearly-half-of-all-development-tasks-veracode-research-reveals/), [2026](https://sdtimes.com/agentic-security/veracode-finds-ai-generated-code-security-has-barely-improved-since-last-year/)) | Lab tasks from a vendor that sells the remedy. It measures models, not shipped products |
| It is already causing real exposure | 170 of 1,645 scanned Lovable apps had databases open to anyone, CVE-2025-48757 ([Superblocks](https://www.superblocks.com/blog/lovable-vulnerabilities)). Georgia Tech traced 74 CVEs to AI coding tools by March 2026, 35 of them that month ([Cloud Security Alliance](https://labs.cloudsecurityalliance.org/research/csa-research-note-ai-generated-code-vulnerability-surge-2026/)) | 74 is small against tens of thousands of CVEs a year. The trend is the signal; the absolute number is not |
| Founders will pay for security | None found. The visible market is self-serve scanners at indie prices | This is the claim the log exists to test |

Two cautions follow from the table:

1. **The numbers prove supply, not demand.** Millions of insecure apps do not make millions of buyers. A buyer exists only where a regulator, a partner or a customer forces the question.
2. **Systemic risk is a true argument aimed at the wrong payer.** Sector-wide exposure in health, logistics or finance concerns regulators, insurers and large incumbents. No public evidence yet shows a sector-level failure caused by AI-written code; what exists is many small incidents.

## Hypotheses

| ID | Hypothesis | Supports it | Weakens it | Status |
| --- | --- | --- | --- | --- |
| H1 | A breach of an AI-built app with real consequences will happen and change founder behaviour | A fine, lawsuit or shutdown traced to AI-written code | Breaches keep making headlines with no cost to the founder | Open |
| H2 | Regulators and payment partners will demand security evidence from AI-built startups | New rules, guidance or partner onboarding checks naming AI-generated code | Regulators stay silent on it | Open |
| H3 | Insurers and investors will add security checks to due diligence | Cyber insurers or funds publishing AI-code requirements | No change in underwriting or term sheets | Open |
| H4 | Platforms will fix insecure defaults and shrink the gap (counter-hypothesis) | Lovable, Replit, Bolt, Supabase or Vercel shipping secure-by-default changes | Repeat incidents on the same platforms after the fixes | Open |
| H5 | Established vendors will buy small AI-code-security tools | Acquisitions of such tools, and what traction they had | Vendors building the same feature in-house | Open |

## Evidence

Newest first. "Vendor source" marks research published by a company that sells a remedy.

| Date | ID | Event | Direction | Source |
| --- | --- | --- | --- | --- |
| 13 Nov 2026 | H5 | Cohere buys cubic, a London AI code-review startup from Y Combinator, and closes its purchase of vulnerability-finder AISLE (about 50 staff); terms undisclosed and no revenue or user numbers given | Mixed: small AI-code-security tools do get bought, but by an AI lab integrating the tech and team, with no traction benchmark disclosed | [BetaKit](https://betakit.com/cohere-buys-ai-code-review-startup-cubic-as-acquisition-spree-continues) |
| 10 Nov 2026 | H1, H4 | Claroc finds 35,578 of 37,571 live Grok Build apps open without sign-in because the publish screen preselects "Anyone with the link"; exposed data includes patient records and plain-text passwords, and SpaceXSI took down only its own 24 staff apps | H1 weakens: no regulator action, fine or lawsuit reported. H4 weakens: a new platform shipped an open default and did not change it. Vendor source | [The Hacker News](https://thehackernews.com/2026/11/over-35000-grok-built-apps-exposed.html) |
| 2 Nov 2026 | H4, H1 | A Crissy Field and Handelsblatt study of 159,041 Lovable projects finds 24,664 returning Supabase records with no login, 7,403 of them with email addresses, plus passport and payment data | H4 weakens: same flaw class as CVE-2025-48757, after Lovable added its security scanner. H1 weakens: no penalty for any app owner reported | [Techzine](https://www.techzine.eu/news/security/145550/thousands-of-lovable-apps-are-leaking-personal-data/) |
| Mid-2026 | H1 | Veracode's 2026 report puts the security pass rate of AI-generated code at 56%, unchanged from 2025 | Supports: the flaw rate is not falling. Vendor source | [SD Times](https://sdtimes.com/agentic-security/veracode-finds-ai-generated-code-security-has-barely-improved-since-last-year/) |
| March 2026 | H1 | Georgia Tech's Vibe Security Radar confirms 74 CVEs traced to AI coding tools, 35 in March alone | Supports: rising trend | [Cloud Security Alliance](https://labs.cloudsecurityalliance.org/research/csa-research-note-ai-generated-code-vulnerability-surge-2026/) |
| 2026 | H5 | Backslash Security raises a USD 19 million Series A as a vibe-coding security company | Mixed: the category is fundable, and competitors are funded | [NoCode.Tech](https://www.nocode.tech/article/the-vibe-coding-backlash-is-now-a-product-category-and-its-coming-for-your-portfolio) |
| May 2025 | H1 | CVE-2025-48757: 170 of 1,645 scanned Lovable apps had databases open to anyone | Weakens: wide exposure, no reported penalty for founders | [Superblocks](https://www.superblocks.com/blog/lovable-vulnerabilities) |

No evidence is logged yet for H2 or H3.

## How this log is kept

- Events are searched weekly against each hypothesis and added newest first, each with a source that was opened and read.
- Only events with a primary or reputable source are logged. Research from a vendor selling a remedy is marked as such.
- A status changes from Open only when the evidence justifies it, and the change is dated here.
- The Cloud Security Alliance note cited above is labelled by CSA as unofficial, AI-assisted research; treat its figures as directional.
