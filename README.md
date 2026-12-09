# Awesome Application Security Resources [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

[![License: CC0-1.0](https://img.shields.io/badge/License-CC0--1.0-lightgrey.svg)](./LICENSE)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](./CONTRIBUTING.md)

> A curated list of **practical** application security resources — the books, tools, talks, courses, and references I actually return to when shipping secure SaaS. Maintained as my reference library; if you're learning AppSec, this is where I'd start.

If a resource doesn't earn its spot, it gets cut. New entries land here only after I've used or evaluated them.

---

## Contents

- [Foundations](#foundations)
- [OWASP](#owasp)
- [Threat Modeling](#threat-modeling)
- [Secure Coding](#secure-coding)
- [Cloud Security](#cloud-security)
- [Identity & Access](#identity--access)
- [Cryptography](#cryptography)
- [Tooling — SAST / DAST / SCA](#tooling--sast--dast--sca)
- [Tooling — Pentesting](#tooling--pentesting)
- [Compliance & GRC](#compliance--grc)
- [Incident Response & Forensics](#incident-response--forensics)
- [Talks & Conferences](#talks--conferences)
- [Newsletters & Blogs](#newsletters--blogs)
- [CTFs & Practice Labs](#ctfs--practice-labs)
- [Books](#books)

---

## Foundations

- **[OWASP Application Security Verification Standard (ASVS)](https://owasp.org/www-project-application-security-verification-standard/)** — The gold-standard checklist for what "secure web application" actually means.
- **[NIST Cybersecurity Framework](https://www.nist.gov/cyberframework)** — Identify · Protect · Detect · Respond · Recover. The model that compliance and engineering both speak.
- **[NIST SP 800-53](https://csrc.nist.gov/publications/detail/sp/800-53/rev-5/final)** — Detailed control catalog. Read selectively; don't read it linearly.
- **[NIST SP 800-63B Digital Identity Guidelines](https://pages.nist.gov/800-63-3/sp800-63b.html)** — The authoritative source for password and authentication recommendations. Quotes liberally for "we don't do quarterly password rotation."
- **[CISA Known Exploited Vulnerabilities (KEV) Catalog](https://www.cisa.gov/known-exploited-vulnerabilities-catalog)** — Regularly updated list of CVEs observed being exploited in the wild, with federal-agency remediation deadlines attached. The right prioritization signal when your dependency scanner returns 500 CVEs and "critical" has stopped meaning anything — if it's on KEV, someone somewhere is actively using it against real production systems.

## OWASP

- **[OWASP Top 10 (2021)](https://owasp.org/Top10/)** — Annual must-read. Every entry is a category of bugs that ships every week.
- **[OWASP Cheat Sheet Series](https://cheatsheetseries.owasp.org/)** — Bookmark this. The shortest path from "I have a problem" to "here's the answer."
- **[OWASP API Security Top 10](https://owasp.org/API-Security/editions/2023/en/0x00-header/)** — REST-specific spin on the Top 10. Different bug shapes than browser-facing apps.
- **[OWASP SAMM](https://owasp.org/www-project-samm/)** — Software Assurance Maturity Model. Useful for "where do we go from here" conversations with leadership.

## Threat Modeling

- **[Threat Modeling: Designing for Security](https://shostack.org/books/threat-modeling-book)** — Adam Shostack's book. Definitive.
- **[Microsoft Threat Modeling](https://learn.microsoft.com/en-us/azure/security/develop/threat-modeling-tool-threats)** — STRIDE definitions and worked examples.
- **[Trail of Bits' Threat Model Examples](https://github.com/trailofbits/publications)** — How professionals write them up.
- **[my STRIDE templates →](https://github.com/batuhan-satilmis/threat-modeling-framework)** — Practical templates for common SaaS patterns.

## Secure Coding

- **[my OWASP SaaS Hardening Guide →](https://github.com/batuhan-satilmis/owasp-saas-hardening-guide)** — Code-first walkthroughs of OWASP Top 10 in Node.js + React.
- **[Snyk Learn](https://learn.snyk.io/)** — Free interactive lessons; every lesson has a working vulnerable code sample.
- **[Secure Coding Practices Quick Reference Guide (OWASP)](https://owasp.org/www-project-secure-coding-practices-quick-reference-guide/)**
- **[Mozilla Web Security Guidelines](https://infosec.mozilla.org/guidelines/web_security)** — HTTP-header-level security in concrete terms.

## Cloud Security

- **[CIS Benchmarks](https://www.cisecurity.org/cis-benchmarks)** — Hardening baselines for AWS, Azure, GCP, Kubernetes, and major OSes.
- **[AWS Well-Architected — Security Pillar](https://docs.aws.amazon.com/wellarchitected/latest/security-pillar/welcome.html)**
- **[Cloud Security Alliance — Cloud Controls Matrix](https://cloudsecurityalliance.org/research/cloud-controls-matrix/)**
- **[Prowler](https://github.com/prowler-cloud/prowler)** — Cloud config auditing across AWS / Azure / GCP / M365.
- **[ScoutSuite](https://github.com/nccgroup/ScoutSuite)** — Multi-cloud config scanner.
- **[kube-bench](https://github.com/aquasecurity/kube-bench)** — Aqua's CIS Kubernetes Benchmark checker. Runs as a pod and audits master + worker config, returning per-control pass/fail. The first thing I reach for when handed an unfamiliar cluster.
- **[Cartography](https://github.com/cartography-cncf/cartography)** — Neo4j-backed asset graph across AWS, GCP, Azure, GitHub, Okta and more. Lets you query relationships ("which IAM users can reach which S3 buckets") instead of pivoting through console tabs.
- **[Falco](https://falco.org/)** — CNCF-graduated runtime security engine. Tails syscalls via eBPF (or the kernel module) and matches them against YAML rules describing attacker behavior: a shell in a container, an unexpected write to `/etc`, an outbound `curl` from a database pod. Where Trivy and Checkov catch bad configs before they ship, Falco catches the workload when someone actually attacks it in prod. Ships default rulesets for K8s, cloud audit logs, and container runtimes.
- **[Kubescape](https://github.com/kubescape/kubescape)** — CNCF Kubernetes posture-management scanner covering the NSA-CISA hardening guidance, MITRE ATT&CK for containers, and CIS Benchmarks in one pass. Runs as CLI, in-cluster operator, or admission controller; also scans container images and IaC. Broader coverage than kube-bench (which is CIS-only), narrower than a full CNAPP — a useful middle rung when you want more than a single benchmark without paying for Wiz.

## Identity & Access

- **[OAuth 2.0 Security Best Current Practice (RFC)](https://datatracker.ietf.org/doc/html/draft-ietf-oauth-security-topics)** — What "OAuth done right" looks like in 2024+.
- **[Auth0 Identity 101 series](https://auth0.com/learn)** — Vendor-y but the explanations are good.
- **[Microsoft — Zero Trust deployment guide](https://learn.microsoft.com/en-us/security/zero-trust/deploy/overview)**
- **[HashiCorp Vault](https://developer.hashicorp.com/vault/docs)** — Identity-based secrets and encryption. Dynamic database credentials, transit encryption-as-a-service, PKI as an API, leased secrets with automatic revocation. The reason "we don't keep prod DB credentials in env files" stops being aspirational and becomes operational.
- **[SPIFFE / SPIRE](https://spiffe.io/docs/latest/spiffe-about/overview/)** — Workload identity for service-to-service auth. Issues short-lived SVIDs (X.509 or JWT) attested from kernel-level workload properties — no more long-lived API keys passed between microservices. The mTLS substrate under Istio, Consul Connect, and Kuma.

## Cryptography

- **[Cryptography Engineering (book)](https://www.schneier.com/books/cryptography-engineering/)** — Schneier, Ferguson, Kohno. Deep but readable.
- **[Cryptopals Crypto Challenges](https://cryptopals.com/)** — Hands-on. Will teach you why "rolling your own crypto" is a bad idea.
- **[Latacora — Cryptographic Right Answers](https://www.latacora.com/blog/2018/04/03/cryptographic-right-answers/)** — Short, opinionated, save-yourself-the-mistakes guide.

## Tooling — SAST / DAST / SCA

- **[Semgrep](https://semgrep.dev/)** — SAST that's actually pleasant. Custom rules in YAML.
- **[CodeQL](https://codeql.github.com/)** — GitHub's SAST. Powerful but steep ramp.
- **[Snyk](https://snyk.io/)** — SCA + SAST. Free for individuals.
- **[OSV-Scanner](https://github.com/google/osv-scanner)** — Open-source vulnerability scanner across many ecosystems.
- **[Socket](https://socket.dev/)** — Supply-chain security for JS/Python/Go. Catches malicious packages, not just CVEs.
- **[Gitleaks](https://github.com/gitleaks/gitleaks)** — Secret scanner for git repos and history. The pre-commit hook + CI job that catches the leaked AWS key, Stripe secret, or database password before it ships to prod. Custom rules in TOML.
- **[Trivy](https://github.com/aquasecurity/trivy)** — All-in-one scanner for container images, filesystems, IaC (Terraform, CloudFormation, Kubernetes manifests), and SBOMs. Single binary; sensible defaults; the easiest "drop it into CI today" option.
- **[Checkov](https://www.checkov.io/)** — Policy-as-code static analysis for Terraform, CloudFormation, Kubernetes manifests, Helm charts, Dockerfiles, and ARM templates. ~1000+ built-in checks (CIS, NIST, PCI mappings) plus custom policies in Python or YAML. Pairs well with Trivy: Trivy catches the known-vulnerable image; Checkov catches the IaC that ships it without resource limits or read-only root.
- **[OSSF Scorecard](https://github.com/ossf/scorecard)** — Open Source Security Foundation's automated audit of an open-source project's security posture. Runs ~18 checks (signed releases, branch protection, dependency-update tooling, SAST integration, pinned deps in CI workflows, fuzzing, code review coverage) and returns a 0–10 score with per-check rationale. Scorecard complements Socket the way NIST 800-53 complements a pentest: Socket catches actively malicious packages; Scorecard measures whether the upstream project follows minimum security hygiene at all.
- **[Sigstore / cosign](https://www.sigstore.dev/)** — Keyless code signing for container images and release artifacts, backed by short-lived certs from Fulcio and a public transparency log at Rekor. The pragmatic answer to "prove this image came from our CI, not from a developer's laptop" — no long-lived signing keys to rotate, verifiable in policy engines like Kyverno or with `cosign verify` directly in a deploy step.

## Tooling — Pentesting

- **[Burp Suite](https://portswigger.net/burp)** — The web pentest workhorse. Community Edition is free.
- **[OWASP ZAP](https://www.zaproxy.org/)** — Open-source DAST. Scriptable.
- **[Nmap](https://nmap.org/)** — Network mapper. Old, ubiquitous, irreplaceable.
- **[Nuclei](https://github.com/projectdiscovery/nuclei)** — Template-based vulnerability scanner.
- **[PortSwigger Web Security Academy](https://portswigger.net/web-security)** — Free hands-on labs from Burp's makers.
- **[HackITA — Web Application Attacks: Practical Reference](https://en.hackita.it/articoli/attacchi-applicazioni-web/)** — A structured, practitioner-oriented overview of common web application attack classes, including SQL injection, XSS, SSRF, IDOR, CSRF, SSTI, and API abuse; useful as a study and assessment reference.

## Compliance & GRC

- **[SOC 2 Trust Services Criteria](https://www.aicpa-cima.com/topic/audit-assurance/audit-and-assurance-greater-than-soc-2)** — The criteria themselves.
- **[NIST CSF Quick Start Guides](https://www.nist.gov/cyberframework/quick-start-guides)**
- **[CIS Critical Security Controls](https://www.cisecurity.org/controls)** — Prioritized list of foundational controls.
- **[HIPAA Security Rule (HHS)](https://www.hhs.gov/hipaa/for-professionals/security/laws-regulations/index.html)** — The actual rule, not a vendor's interpretation.
- **[Vanta](https://www.vanta.com/), [Drata](https://drata.com/), [Secureframe](https://secureframe.com/)** — SOC 2 / ISO 27001 automation platforms (commercial). Useful to know the category exists.

## Incident Response & Forensics

- **[NIST SP 800-61 — Computer Security Incident Handling Guide](https://csrc.nist.gov/publications/detail/sp/800-61/rev-2/final)** — The framework everyone references.
- **[my Incident Response Playbook →](https://github.com/batuhan-satilmis/incident-response-playbook)** — NIST 800-61–aligned runbooks for cloud creds, BEC, ransomware, exfil.
- **[CISA #StopRansomware](https://www.cisa.gov/stopransomware)**
- **[Mandiant blog](https://cloud.google.com/blog/topics/threat-intelligence)** — High-quality IR write-ups.
- **[The DFIR Report](https://thedfirreport.com/)** — Detailed real-world incident analyses.
- **[Velociraptor](https://docs.velociraptor.app/)** — Open-source endpoint DFIR platform from Rapid7 (originally Mike Cohen's project after GRR). One server fans out hunts and continuous collection across thousands of hosts using VQL — the realistic, no-license-fee option when you need endpoint visibility for an incident.

## Talks & Conferences

- **[DEF CON Media](https://media.defcon.org/)** — Decades of talks, free.
- **[Black Hat Briefings (recordings)](https://www.youtube.com/@BlackHatOfficialYT)**
- **[BSides](http://www.securitybsides.com/)** — Local cons, often the best signal-to-noise.
- **[RSA Conference video archive](https://www.rsaconference.com/library)**
- **[OWASP AppSec conferences](https://owasp.org/events/)**

## Newsletters & Blogs

- **[Krebs on Security](https://krebsonsecurity.com/)** — Investigative.
- **[Schneier on Security](https://www.schneier.com/)** — Wide-angle.
- **[tl;dr sec](https://tldrsec.com/)** — Weekly AppSec roundup; high signal.
- **[Google Project Zero](https://googleprojectzero.blogspot.com/)** — Long-form vulnerability research write-ups; the gold standard for what serious bug analysis looks like end-to-end. Read for the methodology even when the targets (browsers, kernels, basebands) are nowhere near your stack.
- **[Risky Business](https://risky.biz/)** — Podcast.
- **[Daniel Miessler — Unsupervised Learning](https://danielmiessler.com/subscribe/)** — Newsletter + podcast.

## CTFs & Practice Labs

- **[PortSwigger Web Security Academy](https://portswigger.net/web-security)** — Best practical web-security training, free.
- **[HackTheBox](https://www.hackthebox.com/)** — Pentest practice labs.
- **[TryHackMe](https://tryhackme.com/)** — Beginner-friendlier.
- **[picoCTF](https://picoctf.org/)** — Year-round CTF for beginners.
- **[Damn Vulnerable Web Application (DVWA)](https://github.com/digininja/DVWA)** — Self-host, intentionally broken.

## Books

- **The Web Application Hacker's Handbook** — Stuttard & Pinto. The deepest book on web pentesting; older but still relevant.
- **Real-World Bug Hunting** — Peter Yaworski. Real bug-bounty stories with technical detail.
- **Threat Modeling: Designing for Security** — Adam Shostack.
- **The Tangled Web** — Michal Zalewski. How browsers actually work.
- **[Building Secure and Reliable Systems](https://sre.google/books/building-secure-reliable-systems/)** — Adkins, Beyer, Blankinship, Lewandowski, Oprea, Stubblefield (Google SRE). Free online. The closest thing to a textbook on how security and reliability engineering reinforce each other in practice; the chapters on design tradeoffs, recovery, and supply-chain integrity are particularly worth the time.
- **Cryptography Engineering** — Ferguson, Schneier, Kohno.
- **The Pragmatic Programmer** — not security, but a mindset book that shapes how you ship secure software.

---

## Companion repos by the same author

- 🛡️ [forsman-crm-showcase](https://github.com/batuhan-satilmis/forsman-crm-showcase) — Architecture and security write-up of a multi-tenant SaaS in closed beta.
- 📚 [owasp-saas-hardening-guide](https://github.com/batuhan-satilmis/owasp-saas-hardening-guide) — OWASP Top 10 walkthroughs in Node.js + React.
- 🎯 [threat-modeling-framework](https://github.com/batuhan-satilmis/threat-modeling-framework) — STRIDE worksheets + working Python tool.
- 🔍 [security-audit-toolkit](https://github.com/batuhan-satilmis/security-audit-toolkit) — NIST CSF / CIS configuration auditor.
- 🚨 [incident-response-playbook](https://github.com/batuhan-satilmis/incident-response-playbook) — NIST 800-61 runbooks.
- ✅ [api-security-checklist](https://github.com/batuhan-satilmis/api-security-checklist) — REST API security checklist with code.

## Contributing

PRs welcome — see [CONTRIBUTING.md](./CONTRIBUTING.md). The bar: I have to either use it or have a reasonable expectation a working AppSec practitioner would.

## License

[CC0 1.0 Universal](./LICENSE) — public domain dedication. Take what's useful.
