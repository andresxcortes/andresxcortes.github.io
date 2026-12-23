---
title: "Post-quantum cryptography: state of play, December 2026"
summary: "What NIST, the NCSC, the EU and US agencies actually say, what the loudest weeks of 2026 did and did not show, and a plan: retire RSA-1024 now, start evaluating PQC services in 2027."
type: "note"
status: "As of Dec 23, 2026"
date: 2026-12-23
region: ["LatAm"]
services: ["Applied cryptography", "Security architecture", "Regulatory coverage"]
translation: "criptografia-post-cuantica-2026-12"
language: "English"
featured: false
draft: false
---

Nobody has broken RSA-2048, and no quantum computer able to do it exists. Both statements held through the loudest weeks of 2026. What did change is that the official timelines tightened and a few real research results landed next to a lot of rumor. This note keeps the standards and agency guidance apart from the noise, and ends with a plan.

## What the standard-setting bodies say

- **NIST.** The final [IR 8547](https://nvlpubs.nist.gov/nistpubs/ir/2026/NIST.IR.8547.pdf) (October 2026) says NIST will "deprecate all quantum-vulnerable digital signature algorithms after 2030" and disallow them after 2035, with the same schedule for key establishment. Its tables cover RSA, ECDSA, EdDSA and Diffie-Hellman at 112 bits of security or more, which includes RSA-2048 and RSA-3072. NIST adds that going from standard to full integration "can take 10 to 20 years", and accepts hybrid schemes in which at least one component is approved.
- **UK NCSC.** Three dates: by 2028, discover what you use and build a plan; by 2031, finish the highest-priority migrations; by 2035, everything else ([NCSC](https://www.ncsc.gov.uk/guidance/pqc-migration-timelines)).
- **EU.** The member-state [roadmap](https://digital-strategy.ec.europa.eu/en/library/coordinated-implementation-roadmap-transition-post-quantum-cryptography) asks for a start by the end of 2026, high-risk use cases migrated as soon as possible and by the end of 2030, and the rest by 2035 as far as feasible.
- **United States.** Executive Order 14412 (June 2026) sets, for federal high-value assets, post-quantum key establishment by Dec 31, 2030 and signatures by Dec 31, 2031 ([Help Net Security](https://www.helpnetsecurity.com/2026/10/28/nist-post-quantum-cryptography-migration-roadmap/)). These dates bind federal systems, not private companies.
- **Latin America.** I did not find a post-quantum rule from the BCRA, the CNBV or the Banco Central do Brasil in this review. Brazil's ITI says ICP-Brasil should begin its migration around 2028 and has a working group on the topic ([Let's Money](https://letsmoney.com.br/noticias/iti-icp-brasil-criptografia-pos-quantica-2028/)). For now the practical benchmarks are NIST, the NCSC and the EU.

## How far away the hardware is

In May 2025 a Google Quantum AI [estimate](https://arxiv.org/abs/2505.15917) put RSA-2048 within reach of fewer than a million noisy qubits running for less than a week, down from 20 million in the 2019 estimate. It is a resource estimate, not a machine. Google's own [post](https://blog.google/security/tracking-cost-of-quantum-factori/?hl=en) noted that devices with relevant error rates then had on the order of 100 to 1,000 qubits. The estimates keep falling, and nobody can date the machine. That is why the guidance is built on migration time (a decade or more) rather than on a prediction.

The first thing at risk is confidentiality: someone can record encrypted traffic today and decrypt it later. Signatures matter once the machine exists, except for keys that must stay trustworthy for years, such as firmware and root keys. Symmetric encryption and hashing are not the problem.

## The loud weeks, sorted

**"AI broke RSA-2048" (late November).**
- *Not established:* a paper, a factored number, or a claim from any lab. Germany's BSI reportedly called the claims unsubstantiated.
- *Confirmed:* on Dec 2 the White House cyber office, the NSA and CISA [said](https://www.whitehouse.gov/wp-content/uploads/2026/12/Encryption-Statement.pdf) that US AI companies had disclosed discoveries affecting some cryptography in use, and that recent advances "do not present an immediate and widespread threat" to it.

**Anthropic's lattice papers (Nov 30).**
- *Confirmed:* four theoretical papers, produced with help from unreleased Claude models, describe a quantum algorithm for some module-lattice problems, the family behind ML-KEM and ML-DSA. The Cryptography Incident Review Group, 21 cryptographers who saw the work beforehand, [concluded](https://www.techzine.eu/news/security/146175/anthropic-cracks-the-math-behind-pqc-but-practical-security-remains-intact/) that it is far out of practical reach and recommended continuing the migration. Its speedup appears as the lattice degree grows, while ML-KEM and ML-DSA raise security by growing the rank and keeping the degree at 256.
- *Not established:* any practical attack on the standards. Anthropic itself says the results have no practical consequences today and still calls ML-KEM and ML-DSA two of the strongest public-key algorithms ([Mobile World Live](https://www.mobileworldlive.com/ai-cloud/anthropic-ai-model-exposes-encryption-weaknesses/)).
- *Worth keeping:* a new line of attack on a young standard is a reason to build the ability to change algorithms, not a reason to stop.

**RSA-1024 (September and November).**
- *Confirmed:* a September factoring record of 896 bits, and a November [DeepMind result](https://www.securityweek.com/google-deepminds-ai-agents-make-1024-bit-rsa-keys-cheaper-to-attack/amp/) that re-ran a 1024-bit signature-forgery attack with 3.5 times less CPU time. The 1,600x and 30x gains DeepMind quotes for forgery and batch factoring are theoretical estimates ([PostQuantum.com](https://postquantum.com/security-pqc/deepmind-rsa-1024-attacks/)). All of it is classical; no quantum computer is involved.
- *Reading:* DeepMind says only obsolete 1024-bit systems are affected. That is exactly the point: RSA-1024 is the part of this story that is real today.

**The NSA advisory (Dec 2).**
- *Confirmed:* "Immediate Actions to Push Toward Post-Quantum" is addressed to owners, operators and vendors of National Security Systems. Its order of work is visibility first, then TLS and signing dependencies, then enabling capabilities through upgrades, then containing what cannot yet be fixed ([advisory text](https://aha.org/cybersecurity-government-intelligence-reports/2026-12-03-national-security-agency-cybersecurity-advisory-immediate-actions-push)).
- *Reading:* it is a mandate for national security systems and a useful checklist for everyone else, not a new deadline for the private sector.

## Three questions to ask of any announcement

1. **Classical or quantum?** A record on a 900-bit number is not a quantum event.
2. **Which algorithm and which key size?** "RSA" without a size means little. 1024 and 2048 are different worlds.
3. **Is there a paper, a number factored, and someone independent who checked it?** If the answer is a post and a reply, it is a rumor.

## What to do

**Now (first quarter of 2027)**
1. **Retire RSA-1024 and anything below 112 bits.** Check certificates, SSH keys, code signing, partner mTLS and old integrations. NIST stopped approving it for signatures years ago, and 2026 made it cheaper to attack.
2. **Check that no HSM or KMS interface signs raw data.** The September forgery reportedly went through a raw signing interface.
3. **Build a cryptographic inventory.** TLS, SSH, IPsec, certificate authorities, code and firmware signing, JWT and API signing, identity credentials, and custody and wallet keys. Mark what must stay confidential or trustworthy beyond 2035 first.
4. **Move to TLS 1.3** and enable hybrid key exchange (X25519MLKEM768) wherever the product already offers it, starting with data that has a long shelf life.

**During 2027**
5. **Evaluate PQC services.** Ask your cloud KMS and HSM, CDN and TLS terminators, VPN, PKI and signing vendors for a written roadmap: ML-KEM, ML-DSA and SLH-DSA support dates (FIPS 203, 204, 205) and FIPS 140-3 status. Pilot hybrids on a non-critical path and on one long-lived flow.
6. **Test the size.** ML-DSA-65 signatures are about 3.3 KB against 256 bytes for RSA-2048. Handshakes, HSMs, firmware and logs may not like that.
7. **Build crypto-agility.** No hard-coded algorithms, configuration-driven choices, and an owner for each key.
8. **Put it in contracts and frameworks.** Require a PQC roadmap and algorithm agility in new procurement, and tie the inventory to the cryptography controls you already report on, such as ISO 27001 Annex A 8.24 and PCI DSS requirement 12.3.3.

**2028 to 2030**
9. **Follow the dates.** Discovery and plan complete by 2028 (NCSC), high-priority migrations by 2030 to 2031 (NIST, EU, NCSC), and an internal rule that no new long-lived RSA or ECC deployment goes in without a migration path.
10. **Use standardized algorithms only.** Skip proprietary "quantum-safe" schemes. The NSA's guidance is built on standardized algorithms, not quantum key distribution.

**What would make me move faster:** a peer-reviewed practical break of ML-KEM or ML-DSA, a demonstrated quantum machine at relevant scale, or a rule from a regulator you answer to.

## Sources

- [Transition to Post-Quantum Cryptography Standards (NIST IR 8547)](https://nvlpubs.nist.gov/nistpubs/ir/2026/NIST.IR.8547.pdf), NIST, October 2026
- [Timelines for migration to post-quantum cryptography](https://www.ncsc.gov.uk/guidance/pqc-migration-timelines), UK NCSC
- [A Coordinated Implementation Roadmap for the Transition to Post-Quantum Cryptography](https://digital-strategy.ec.europa.eu/en/library/coordinated-implementation-roadmap-transition-post-quantum-cryptography), European Commission and Member States, June 2025
- [NIST starts the countdown to retire quantum-vulnerable encryption](https://www.helpnetsecurity.com/2026/10/28/nist-post-quantum-cryptography-migration-roadmap/), Help Net Security, Oct 28, 2026
- [How to factor 2048 bit RSA integers with less than a million noisy qubits](https://arxiv.org/abs/2505.15917), Craig Gidney, May 2025; [Tracking the Cost of Quantum Factoring](https://blog.google/security/tracking-cost-of-quantum-factori/?hl=en), Google, May 23, 2025
- [Joint Statement on Recent Advances in Cryptographic and Cybersecurity Capabilities](https://www.whitehouse.gov/wp-content/uploads/2026/12/Encryption-Statement.pdf), ONCD, NSA and CISA, Dec 2, 2026
- [NSA advisory: Immediate Actions to Push Toward Post-Quantum](https://aha.org/cybersecurity-government-intelligence-reports/2026-12-03-national-security-agency-cybersecurity-advisory-immediate-actions-push), as reproduced by the American Hospital Association
- [Anthropic cracks the math behind PQC, but practical security remains intact](https://www.techzine.eu/news/security/146175/anthropic-cracks-the-math-behind-pqc-but-practical-security-remains-intact/), Techzine; [Anthropic AI model exposes encryption weaknesses](https://www.mobileworldlive.com/ai-cloud/anthropic-ai-model-exposes-encryption-weaknesses/), Mobile World Live
- [Google DeepMind's AI Agents Make 1024-Bit RSA Keys Cheaper to Attack](https://www.securityweek.com/google-deepminds-ai-agents-make-1024-bit-rsa-keys-cheaper-to-attack/amp/), SecurityWeek; [DeepMind RSA-1024 attacks](https://postquantum.com/security-pqc/deepmind-rsa-1024-attacks/), PostQuantum.com
- [ICP-Brasil deve iniciar troca pós-quântica em 2028, diz ITI](https://letsmoney.com.br/noticias/iti-icp-brasil-criptografia-pos-quantica-2028/), Let's Money

*Disclosure: Anthropic published one of the research results discussed here, and it also makes the AI assistant used to research and draft this note. I will update this note as the guidance develops.*
