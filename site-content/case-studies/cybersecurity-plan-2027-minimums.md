---
title: "The 2027 cybersecurity plan: minimums, and why it should have been done in October"
summary: "A minimum checklist for any organization's 2027 security plan, built on NIST CSF 2.0, and a way to keep it alive when AI-driven attackers, new regulation and post-quantum deadlines keep moving the priorities."
type: "note"
status: "As of Dec 23, 2026"
date: 2026-12-23
region: ["Argentina", "Brazil", "LatAm"]
services: ["vCISO", "Regulatory coverage", "Threat-informed security programs", "Applied cryptography", "AI security"]
translation: "plan-ciberseguridad-2027-minimos"
language: "English"
featured: false
draft: false
---

A 2027 security plan should have been approved by October 2026. That is when budgets close, when the board calendar still has room, and when a team can start January with owners and money instead of a blank page. If yours is not done, this note is a minimum checklist to finish it in the next few weeks. If it is done, use the checklist to find the gaps.

The second point matters as much as the first. Reality does not wait for the plan. Between October and today, the FBI described AI-driven intrusion campaigns, Argentina's central bank tightened its fraud and technology rules, and the post-quantum debate got louder than the facts justified. A plan that cannot absorb events like these is a document, not a plan. So the minimums below come with a rule for changing them.

## How to read this

I use the six functions of [NIST CSF 2.0](https://www.nist.gov/cyberframework) as a skeleton: Govern, Identify, Protect, Detect, Respond, Recover. Any framework works. The point is that the plan covers all six, because the usual failure is a plan that is all Protect (tools) and thin on Govern, Respond and Recover.

## The minimums

**1. Govern: a named owner, a risk appetite and a calendar.**
- One accountable executive for security, with a direct line to the board or its risk committee. In regulated markets this is often not optional: Brazil's December 2025 rules require an accountable officer, and the BCRA expects the board to approve and follow the technology and fraud frameworks.
- A written statement of which risks you accept, which you transfer and which you will not tolerate. Without it, every priority change becomes an argument.
- A 12-month calendar with regulatory dates, audit windows, certification renewals and board reports. Section 2 below fills in the regulatory part.

**2. Identify: know what you have, including the cryptography.**
- Asset inventory with owners: systems, data, vendors, cloud accounts, internet-facing services, AI tools and agents that touch production.
- A cryptographic inventory: where RSA, ECC and TLS configurations live, which keys are long-lived, which vendors hold them. It serves compliance work today and the post-quantum migration later (section 4).
- A third-party register ranked by what each vendor can touch. The BCRA's rules for payment service providers already reach delegated third parties, and Brazil now treats cloud as critical infrastructure.

**3. Protect: identity and secrets before anything exotic.**
- Phishing-resistant multifactor authentication for administrators and anyone with access to production, money movement or customer data.
- Secrets and machine credentials: no hard-coded passwords, no long-lived tokens in pipelines, automated rotation and revocation.
- Patching and exposure management for what faces the internet, with a target time to fix for the exposures that matter.
- Security review before release for anything built fast, including code written with AI tools.

**4. Detect: logs you can read at 3 a.m.**
- Identity and API logs with alerts for the behaviors that matter: new credentials, privilege changes, unusual volume, access from new infrastructure.
- Coverage you have tested, not coverage you assume. Run a detection exercise at least once a year.

**5. Respond and recover: practiced, not written.**
- An incident response plan with named decision-makers, regulator and customer notification paths, and a legal and communications contact.
- At least two tabletop exercises in the year, one of them on a scenario that moves fast: an automated intrusion, a compromised vendor, a leaked key.
- Backups you have restored, and recovery targets agreed with the business.

**6. Measure: a few numbers the board can act on.**
Time to detect and contain, percentage of privileged accounts on strong authentication, internet-facing exposure and time to fix, critical vendors reviewed, exercises completed, regulatory commitments on track. Five to eight, reviewed every quarter.

## The regulatory calendar for fintech and crypto in LatAm

This is the part of the plan that cannot be improvised, and it changed a lot this year. My [regulatory coverage page](/regulatory-coverage) keeps the full matrix for Argentina, Mexico and Brazil. These are the items I would put on a 2027 calendar.

**Argentina, BCRA.**
- [Communication "A" 8398](https://www.marval.com/Publicacion/nuevas-obligaciones-para-psp-en-materia-de-ciberseguridad-17480) (Feb 5, 2026) added registered payment service providers to the BCRA's minimum requirements for technology and information security risk, including third parties to whom processes were delegated. Providers that used to sit outside that regime now answer to it ([text](https://www.bcra.gob.ar/archivos/Pdfs/Texord/t-rmgcti.pdf)).
- [Communication "A" 8471](https://abogados.com.ar/nueva-regulacion-del-bcra-sobre-gestion-del-riesgo-de-fraude-com-a-8471/39964) (Aug 27, 2026) requires an integral fraud risk management process, with the board approving strategy and policies and receiving reports at least quarterly.
- [Communication "A" 8473](https://www.bcra.gob.ar/archivos/Pdfs/comytexord/A8473.pdf) (Sept 3, 2026) creates a fraud risk score that entities and payment providers with payment accounts must use in onboarding, transaction monitoring and periodic reviews. The administrators of immediate-transfer schemes have 120 days from publication to deliver it; entities and providers then have 60 to 90 days from the moment the administrators hand over the technical documentation. As I read it, the entity-side deadlines fall in 2027. Check the exact dates with your counsel.
- Communication "A" 8482 (Sept 16, 2026) introduces an independent public accountant's report on provider compliance. I have not reviewed its full text; confirm scope and dates.

**Argentina, CNV.** [RG 1172/2026](https://abogados.com.ar/la-cnv-actualiza-el-regimen-aplicable-a-los-proveedores-de-servicios-de-activos-virtuales/40294) (Oct 14, 2026) replaced the whole virtual asset service provider chapter, in force since Oct 16. Among other things it requires custody providers to keep client assets and funds segregated from their own and adds [monthly reporting](https://siap.blogdelcontador.com.ar/?p=117961) of clients, volume and assets under custody, applicable from Nov 1, 2026. It builds on RG 1058/2025, whose cybersecurity and custody requirements were already in force.

**Brazil.** [CMN Resolution 5,274/2025 and BCB Resolution 538/2025](https://www.bakermckenzie.com/en/insights/brazil-bcb-and-cmn-establish-additional-cyber-security-requirements) (Dec 18, 2025) raised the floor: annual penetration testing, certificate and credential controls, cyber threat intelligence including dark web monitoring, isolation of Pix and STR environments, and cloud treated as critical. The adjustment deadline was March 1, 2026, so for most institutions 2027 is the first full year under them, with supervisors able to ask for evidence. See the [overview from Convergência Digital](https://convergenciadigital.com.br/seguranca/banco-central-impoe-mais-governanca-responsabilidade-e-resiliencia-operacional-a-seguranca-cibernetica-nas-instituicoes-financeiras/).

**Mexico.** The new personal data law has been in force since March 2025, and the authorities have announced an update of the Fintech Law. I did not find a new cybersecurity-specific rule for fintech this year, so this is a watch item, not a deadline.

Two cautions. Most of the dates above run from publication or from a later delivery of documentation, so confirm them against the primary text. And the BCRA, CNV and Brazilian rules overlap in themes (governance, third parties, fraud, testing), which is why I built a [crosswalk between RG 1058 and ISO 27001](/portfolio/regulatory-crosswalk-rg1058-iso27001): one control set, mapped to several regulators, costs less than one program per rule.

## Two threats that must be in the plan

**Attackers with AI.** The FBI's [Nov 13 alert](https://www.defconlevel.com/alert/2026-12-05-federal-bureau-of-investigation-public-service-announcement-details-super-intelligence-enabled-attacks-on-government-and-private-sector) on ARTEX, an open-source autonomous penetration testing framework, and its [Dec 5 follow-up](https://www.securitymagazine.com/articles/102766-fbi-releases-psa-regarding-ai-enabled-cyberattacks) describe campaigns by malicious actors, active since at least August and October 2026 respectively, that automate reconnaissance, credential exploitation and exfiltration. Financial services is among the affected sectors. The [FBI's recommendations](https://bleepingcomputer.com/news/security/fbi-urges-automated-defenses-against-ai-powered-cyberattacks) are the basics done fast: automate revocation of compromised credentials, short-lived tokens instead of persistent machine credentials, identity log monitoring, API rate limits, fewer internet-facing services, continuous secrets scanning, and human approval for sensitive operations of internal AI tools. I covered the entry points and a test method in [the ARTEX section of my AI-built product security note](/portfolio/ai-built-product-security-poc). For the plan, the lesson is about time: if an intruder can go from first access to privileged access in hours, a quarterly review of exposure is too slow, and detection and revocation have to be automatic.

**The post-quantum transition.** It is a multi-year program, not a 2027 emergency, and the facts are less dramatic than the headlines. NIST's final IR 8547 says to deprecate quantum-vulnerable algorithms after 2030 and disallow them after 2035. The 2027 minimum is small and concrete: finish the cryptographic inventory, retire RSA-1024 and below, ask vendors for written PQC roadmaps, and start evaluating PQC services. The details, with sources, are in my [post-quantum state of play note](/portfolio/post-quantum-state-of-play-2026-12).

## The plan that survives events

Events will change your priorities. Decide now how.

- **Reserve capacity.** Keep 15 to 20 percent of the year's budget and team time uncommitted. A plan with no slack breaks at the first incident.
- **Write the triggers.** For each of these, record in advance what you will do: a regulator publishes a new rule that touches you; a critical vendor is breached; an agency issues an alert about a threat that matches your exposure; a credible practical break of a cryptographic standard appears; a major customer changes its requirements. Some answers will be "read, assess, no change". Writing that down is the point.
- **Review quarterly, not annually.** Each quarter: what changed, what did we move, what did we drop on purpose. Share the answers with the board in a page.
- **Separate noise from signal.** Use primary sources (regulators, standards bodies, agencies) as the basis for re-planning and treat vendor and researcher announcements as inputs to check. The post-quantum weeks of November showed why.

## What I would do in the next two weeks

1. Name the owner and approve the risk appetite statement, if either is missing.
2. Build the regulatory calendar for the markets you operate in, with an owner per item.
3. Run a one-day exposure sweep: internet-facing services, long-lived credentials, secrets in pipelines.
4. Schedule two tabletop exercises, one on an automated intrusion.
5. Start the cryptographic inventory.
6. Fix the quarterly review dates now, before January fills the calendar.

If you want a second pair of eyes on a plan, I work with fintech and crypto teams as a [fractional CISO](/services), on [regulatory and VASP compliance across Argentina, Mexico and Brazil](/regulatory-coverage), and on security program and GRC design.

## Sources

- [NIST Cybersecurity Framework 2.0](https://www.nist.gov/cyberframework), NIST
- [Nuevas obligaciones para PSP en materia de ciberseguridad](https://www.marval.com/Publicacion/nuevas-obligaciones-para-psp-en-materia-de-ciberseguridad-17480), Marval; [Requisitos mínimos para la gestión y control de los riesgos de tecnología y seguridad de la información](https://www.bcra.gob.ar/archivos/Pdfs/Texord/t-rmgcti.pdf), BCRA
- [Nueva regulación del BCRA sobre gestión del riesgo de fraude (Com. "A" 8471)](https://abogados.com.ar/nueva-regulacion-del-bcra-sobre-gestion-del-riesgo-de-fraude-com-a-8471/39964), abogados.com.ar; [Comunicación "A" 8473](https://www.bcra.gob.ar/archivos/Pdfs/comytexord/A8473.pdf), BCRA
- [Comunicación "A" 8518 (texto ordenado de proveedores de servicios de pago, vigente desde 05/12/2026)](https://www.bcra.gob.ar/archivos/Pdfs/comytexord/A8518.pdf), BCRA
- [La CNV actualiza el régimen aplicable a los PSAV](https://abogados.com.ar/la-cnv-actualiza-el-regimen-aplicable-a-los-proveedores-de-servicios-de-activos-virtuales/40294), abogados.com.ar; [CNV: nuevas reglas para PSAV y su informe mensual](https://siap.blogdelcontador.com.ar/?p=117961), Blog del Contador
- [Brazil: BCB and CMN establish additional cyber security requirements](https://www.bakermckenzie.com/en/insights/brazil-bcb-and-cmn-establish-additional-cyber-security-requirements), Baker McKenzie; [Banco Central impõe mais governança, responsabilidade e resiliência operacional](https://convergenciadigital.com.br/seguranca/banco-central-impoe-mais-governanca-responsabilidade-e-resiliencia-operacional-a-seguranca-cibernetica-nas-instituicoes-financeiras/), Convergência Digital; [Resolução CMN 5.274/2025](https://www.normasbrasil.com.br/norma/resolucao-5274-2025_488277.html)
- [FBI alert I-120526-PSA, Dec 5, 2026](https://www.defconlevel.com/alert/2026-12-05-federal-bureau-of-investigation-public-service-announcement-details-super-intelligence-enabled-attacks-on-government-and-private-sector), as reproduced by Defcon Level; [FBI Releases PSA Regarding AI-Enabled Cyberattacks](https://www.securitymagazine.com/articles/102766-fbi-releases-psa-regarding-ai-enabled-cyberattacks), Security Magazine; [FBI urges automated defenses against AI-powered cyberattacks](https://bleepingcomputer.com/news/security/fbi-urges-automated-defenses-against-ai-powered-cyberattacks), BleepingComputer

*This note is general information, not legal advice. I will update it as the regulations and the threat picture develop.*
