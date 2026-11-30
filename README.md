## Latest verified updates — 30 Nov 2026

- **FreNiMiGuard:** the [product tour](https://frenimiguard.com/resources/product-tour.html) provides a product overview and five sample-workspace walkthroughs covering inventory, findings, prioritisation, remediation, and reporting. The recordings use sample data and do not claim a fresh live-device acceptance test.
- **Portfolio:** the public [Omobolaji Adeyan portfolio](https://omobolajiadeyan.com) highlights FreNiMiGuard, LearnFolk, Chicago Trading Academy, First Zion Homes, Archived Blueprint, and selected open-source contributions.
- **Active projects:** FreNiMi Checkers continues to maintain turn handling and passing CI, while PhishGuard AI keeps its browser demo, CLI, REST API, SARIF reporting, and GitHub Marketplace Action visible.

## Open-source contribution targets

- [pip-audit](https://github.com/pypa/pip-audit): Python dependency and vulnerability auditing with good-first-issue candidates in CLI, output formats, and CI workflows.
- [OWASP Agent Security Regression Harness](https://github.com/OWASP/Agent-Security-Regression-Harness): Python security regression testing for agents and MCP-integrated systems.
- [AIF360](https://github.com/Trusted-AI/AIF360): AI fairness metrics, bias mitigation, documentation, and Python examples.
- [Juice Shop](https://github.com/juice-shop/juice-shop): OWASP application security practice with TypeScript and JavaScript contributions.
- [CISA ScubaGear](https://github.com/cisagov/ScubaGear): Microsoft 365 security assessment automation in PowerShell.

<div align="center">

<img src="assets/profile-banner.svg?v=20261003-2" alt="Omobolaji Adeyan — cybersecurity engineer and security tool builder. Vulnerability management with signed, approved endpoint fixes, plus merged security fixes in CISA, OWASP, and Prowler projects." width="100%" />

<br />

<a href="https://frenimiguard.com">
  <img src="https://img.shields.io/badge/FreNiMiGuard-Live-1E3A8A?style=flat-square" alt="FreNiMiGuard is live at frenimiguard.com" />
</a>
<a href="https://github.com/cisagov/ScubaGear/pull/2237">
  <img src="https://img.shields.io/badge/CISA%20ScubaGear-Merged%20fix-2EA44F?style=flat-square&logo=github" alt="Merged fix in CISA ScubaGear" />
</a>
<a href="#merged-upstream-security-fixes">
  <img src="https://img.shields.io/badge/OWASP-Contributor-E0461C?style=flat-square" alt="OWASP Contributor" />
</a>
<a href="https://www.credly.com/badges/0b64bbac-e9a0-4889-a017-8894513823dc/public_url">
  <img src="https://img.shields.io/badge/Security%2B-Verify_on_Credly-0052CC?style=flat-square" alt="CompTIA Security+ — verify on Credly" />
</a>
<a href="https://www.linkedin.com/in/oeadeyan">
  <img src="https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=flat-square&logo=linkedin&logoColor=white" alt="Connect with Omobolaji Adeyan on LinkedIn" />
</a>
<a href="https://github.com/omobolajiadeyan?tab=followers">
  <img src="https://img.shields.io/github/followers/omobolajiadeyan?style=social" alt="Follow Omobolaji Adeyan on GitHub" />
</a>

</div>

<div align="center">

**[FreNiMiGuard](#frenimiguard--vulnerability-management-you-can-prove)** · **[Security design](#security-design)** · **[Evidence](#evidence)** · **[Upstream fixes](#merged-upstream-security-fixes)** · **[Tools](#open-source-security-tools)** · **[Contact](#work-with-me)**

</div>

---

I'm a cybersecurity engineer who builds security products end to end: threat
model, backend, agent, UI, tests, and deployment. My main work is
**[FreNiMiGuard](https://frenimiguard.com)**, a vulnerability-management
platform I designed and built at [FreNiMi](https://frenimi.com). Outside that,
I land security fixes upstream in projects from the US CISA agency, OWASP, and Prowler.

Each claim on this page links to something you can check, and I state the
limits alongside the results.

<table role="presentation">
  <tr>
    <td width="25%" align="center"><a href="https://frenimiguard.com"><strong>FreNiMiGuard</strong></a><br /><sub>Live vulnerability-management platform</sub></td>
    <td width="25%" align="center"><a href="#merged-upstream-security-fixes"><strong>7 merged PRs</strong></a><br /><sub>CISA · OWASP · Prowler · more</sub></td>
    <td width="25%" align="center"><a href="#evidence"><strong>Evidence with limits</strong></a><br /><sub>Local checks are dated and qualified</sub></td>
    <td width="25%" align="center"><a href="#open-source-security-tools"><strong>5 focused security tools</strong></a><br /><sub>With quick-start and CI links</sub></td>
  </tr>
</table>

---

## FreNiMiGuard — vulnerability management you can prove

FreNiMiGuard matches every asset's installed software against CISA's Known
Exploited Vulnerabilities catalog and NVD. It ranks what to fix first and sets
an SLA deadline and owner. It can push the fix through an endpoint agent the
customer installs, then checks that the fix actually landed. Closed findings
become NIST 800-53 and OSCAL evidence.

<p align="center">
  <strong><a href="https://frenimiguard.com">Visit the live product</a></strong> ·
  <strong><a href="reports/frenimiguard/PROJECT_EVIDENCE.md">Read the evidence record</a></strong>
</p>

<p align="center">
  <img src="assets/frenimiguard-dashboard.png?v=20261003-1" alt="FreNiMiGuard dashboard: 5 assets, 12 installed apps, 635 vulnerabilities needing attention of which 296 are known exploited, an SLA status gauge, and a deadline breakdown by severity" width="100%" />
</p>
<p align="center"><sub>The dashboard on a test instance, 3 Oct 2026: live CISA KEV and NVD feeds matched against a sample inventory of third-party apps on five machines. Not customer data.</sub></p>

<p align="center">
  <img src="assets/frenimiguard-flow.svg?v=20261003-1" alt="FreNiMiGuard pipeline: inventory, match against CISA KEV and NVD, prioritize by risk and SLA, fix through approved and signed actions, verify by rescanning, and export NIST 800-53 and OSCAL evidence. Remote actions sit behind an endpoint trust boundary." width="100%" />
</p>

**What I built:** a FastAPI backend with SQLCipher storage, a React and
TypeScript frontend, NVD and CISA KEV feed ingestion with CPE version-range
matching, Intune, Jamf, and CSV inventory import, SAML SSO, role-based access,
OSCAL SSP, SAR, and POA&M export, and Windows, Linux, and macOS endpoint agents
with signed remote actions.

### Security design

An agent that runs fixes on customer machines is a remote-code-execution
channel, so I treated it as the main attack surface:

| Threat I designed against | Control in FreNiMiGuard |
|---|---|
| A compromised server pushes scripts to every endpoint | Remote actions are off by default. Each machine must also opt in at install, and the agent enforces that locally whatever the server says |
| One stolen admin session runs code on endpoints | By default, a second administrator must approve every remote action. Each request and decision goes into the audit trail |
| An approved action is replayed or sent to another machine | The signed envelope binds the action ID, the target agent, and an expiry. The agent rejects anything unsigned, expired, meant for another agent, or already run |
| A forged action from someone who is not the server | Actions are RSA-signed (SHA-256), and the agent pins the workspace public key at enrollment |
| A leaked API key | There are no admin API keys, only auditor and analyst roles. Keys and agent tokens are stored only as SHA-256 hashes and can expire |
| A leaked JWT secret also exposes cloud credentials | Integration credentials are encrypted with a separate key, so one leaked secret does not unlock the other |
| A finding is marked "patched" but never was | Findings close automatically only when a fresh inventory shows the installed version is outside NVD's affected range. Name-only matches go to an analyst |

<p align="center">
  <img src="assets/frenimiguard-remote-actions.png?v=20261003-1" alt="FreNiMiGuard endpoint settings: Allow remote actions is off by default; Require a second administrator to approve is on; actions are signed with the workspace key, which agents pin at enrollment" width="100%" />
</p>
<p align="center"><sub>The same controls in the product's endpoint settings.</sub></p>

**Found and fixed in my own code:**
- The read-only auditor role could write to assets, incidents, alerts,
  controls, compliance answers, and integrations. Every write path now
  requires the editor role.
- `python-jose` pulled in an unpatched `ecdsa` dependency. I migrated JWT
  handling to PyJWT and kept the algorithm allow-list.
- Every known-exploited Windows CVE matched every Windows machine by name, so a
  patched Windows 11 laptop showed EternalBlue. Windows findings are now checked
  against NVD's data for the machine's own release and build. On real CISA and
  NVD data, a machine reporting its full build got a definite answer on every
  Windows CVE checked: 47 ruled out, 14 confirmed. Insider and unknown builds
  are never ruled out.
- NVD records list the platform a product runs on beside the vulnerable
  product, and the feed counted both, so a GLib bug matched every Windows
  machine. Only vulnerable products and real version bounds count now. On
  the one live workstation, open findings fell from 1,457 to 462.
- Signing in logged false "Compliance update" audit events, because loading
  the checklist also saved it. Loading no longer writes anything.
- Pages were served without CSP, HSTS, or anti-framing headers, because an
  nginx block that sets its own headers silently drops the server-wide ones.
  Every response now carries them.

### Evidence

| Check | Result |
|---|---|
| Live service (25 Oct 2026) | `GET https://frenimiguard.com/api/v1/health` -> HTTP 200, API and database online |
| Live security headers (25 Oct 2026) | Homepage response included CSP, one-year HSTS with `includeSubDomains`, `X-Frame-Options: DENY`, `nosniff`, `Referrer-Policy`, and `Permissions-Policy` |
| Backend tests (6 Oct 2026) | 340 passed, 11 skipped |
| Frontend tests (6 Oct 2026) | 220 passed across 31 files |
| Dependency audits (4 Oct 2026 snapshot) | `npm audit`: 0 vulnerabilities · `pip-audit`: no known vulnerabilities in the Windows-installable dependency set |

<sub>FreNiMiGuard source is in a private repository, so these tests and audits
can't be reproduced from this public profile. The newer test counts are from
the private source checkout; they do not establish that those changes are
deployed. No penetration test, authorization to operate, compliance
certification, or customer deployment is claimed. The
[evidence record](reports/frenimiguard/PROJECT_EVIDENCE.md) says exactly what
these results do and don't prove.</sub>

---

## Merged upstream security fixes

| Project | Merged PR | What it fixed |
|---|---|---|
| CISA | [ScubaGear #2237](https://github.com/cisagov/ScubaGear/pull/2237) | Made M365 DMARC policy discovery follow the RFC 9989 DNS tree walk. Policies on multi-label public suffixes such as `.fed.us` were being missed |
| TruFoundation | [TruShell #55](https://github.com/TruFoundation/TruShell/pull/55) | Fixed a shell-injection vulnerability in the OS fallback path |
| Prowler | [Prowler #11098](https://github.com/prowler-cloud/prowler/pull/11098) | Added an M365 check for directory-sync object-takeover protection (co-authored) |
| OWASP | [Agent Security Regression Harness #150](https://github.com/OWASP/Agent-Security-Regression-Harness/pull/150) | Added scenario-directory and glob validation for repeatable agent-security tests |
| OWASP | [cve-lite-cli #602](https://github.com/OWASP/cve-lite-cli/pull/602) | Added risk context and next-action guidance to vulnerability reports |
| RamenDR | [ramenctl #466](https://github.com/RamenDR/ramenctl/pull/466) | Pinned GitHub Actions to commit SHAs to harden the supply chain |
| SecOps-NG | [secops-ng-framework #281](https://github.com/secops-ng/secops-ng-framework/pull/281) | Added the EU Cyber Resilience Act Article 13(8) support-period mapping |

Only merged work is listed. These are contributions to the upstream projects,
not claims that their fork mirrors are products I maintain. The
[Open Source Log](OPEN_SOURCE_LOG.md) keeps the dated record and separates
merged work from PRs still under review.

---

## Open-source security tools

These projects target different jobs: phishing triage, exposed-secret detection,
event-level log signals, population-based anomaly triage, and CVE remediation
guidance. Start with the linked quick-start in each repository before using it
on real data.

| Tool | What it does | Output | Tests |
|---|---|---|---|
| [PhishGuard](https://github.com/omobolajiadeyan/phishguard-ai) | Scores URLs and email for phishing offline and explains each score | SARIF · [Marketplace Action](https://github.com/marketplace/actions/phishguard-ai-phishing-detector) · [Evidence](https://github.com/omobolajiadeyan/phishguard-ai/blob/main/docs/PROJECT_EVIDENCE.md) | [![Tests](https://github.com/omobolajiadeyan/phishguard-ai/actions/workflows/tests.yml/badge.svg)](https://github.com/omobolajiadeyan/phishguard-ai/actions/workflows/tests.yml) |
| [Secrets Scanner](https://github.com/omobolajiadeyan/secrets-scanner) | Finds exposed credentials in CI and redacts them in findings | JSON · SARIF · GitHub Action · [Evidence](https://github.com/omobolajiadeyan/secrets-scanner/blob/main/docs/PROJECT_EVIDENCE.md) | [![Tests](https://github.com/omobolajiadeyan/secrets-scanner/actions/workflows/tests.yml/badge.svg)](https://github.com/omobolajiadeyan/secrets-scanner/actions/workflows/tests.yml) |
| [Log Analyzer](https://github.com/omobolajiadeyan/log-analyzer) | Turns raw logs into MITRE ATT&CK-mapped investigation leads | SARIF · GitHub Action · [Evidence](https://github.com/omobolajiadeyan/log-analyzer/blob/main/docs/PROJECT_EVIDENCE.md) | [![Tests](https://github.com/omobolajiadeyan/log-analyzer/actions/workflows/tests.yml/badge.svg)](https://github.com/omobolajiadeyan/log-analyzer/actions/workflows/tests.yml) |
| [BehaviorSense](https://github.com/omobolajiadeyan/behaviorsense) | Scores user and IP activity for explainable anomaly triage | Python · TypeScript · [Evidence](https://github.com/omobolajiadeyan/behaviorsense/blob/main/docs/PROJECT_EVIDENCE.md) | [![Tests](https://github.com/omobolajiadeyan/behaviorsense/actions/workflows/tests.yml/badge.svg)](https://github.com/omobolajiadeyan/behaviorsense/actions/workflows/tests.yml) |
| [VulnGPT](https://github.com/omobolajiadeyan/vulngpt) | Turns NVD CVE data into prioritized remediation guidance | NVD · CVSS · CWE · [Evidence](https://github.com/omobolajiadeyan/vulngpt/blob/main/docs/PROJECT_EVIDENCE.md) | [![Tests](https://github.com/omobolajiadeyan/vulngpt/actions/workflows/tests.yml/badge.svg)](https://github.com/omobolajiadeyan/vulngpt/actions/workflows/tests.yml) |

**Choosing a tool:** use Log Analyzer for explicit indicators in individual log
events and BehaviorSense for unusual behavior compared with a population
baseline. [CVE Dashboard](https://github.com/omobolajiadeyan/cve-dashboard)
is a quick filtered NVD feed
([evidence](https://github.com/omobolajiadeyan/cve-dashboard/blob/main/docs/PROJECT_EVIDENCE.md));
[VulnGPT](https://github.com/omobolajiadeyan/vulngpt) turns an individual CVE
into triage and remediation guidance.

---

## Other engineering projects

[FreNiMi Checkers](https://github.com/omobolajiadeyan/frenimi-checkers) is a
separate product-engineering project: an American-checkers game with local AI,
offline play, and an optional ranked multiplayer service. The
[browser demo](https://omobolajiadeyan.github.io/frenimi-checkers/) is the
fastest way to try it; server-backed matchmaking requires a separate
deployment.

## Recent project updates

- **[FreNiMiGuard](https://github.com/omobolajiadeyan/frenimiguard):** recorded
  production server hardening and corrected the pricing section's sticky-header
  offset ([#2](https://github.com/omobolajiadeyan/frenimiguard/pull/2),
  [#3](https://github.com/omobolajiadeyan/frenimiguard/pull/3)).
- **[FreNiMi Checkers](https://github.com/omobolajiadeyan/frenimi-checkers):**
  improved turn handling when a checker is crowned and completed dependency and
  workflow maintenance with passing CI ([#67](https://github.com/omobolajiadeyan/frenimi-checkers/pull/67),
  [#64](https://github.com/omobolajiadeyan/frenimi-checkers/pull/64),
  [#69](https://github.com/omobolajiadeyan/frenimi-checkers/pull/69),
  [#70](https://github.com/omobolajiadeyan/frenimi-checkers/pull/70),
  [#71](https://github.com/omobolajiadeyan/frenimi-checkers/pull/71),
  [#73](https://github.com/omobolajiadeyan/frenimi-checkers/pull/73),
  [#74](https://github.com/omobolajiadeyan/frenimi-checkers/pull/74),
  [#75](https://github.com/omobolajiadeyan/frenimi-checkers/pull/75)).
- **[PhishGuard AI](https://github.com/omobolajiadeyan/phishguard-ai):**
  refreshed pinned GitHub Actions and kept the full test and security-check
  suite green ([#115](https://github.com/omobolajiadeyan/phishguard-ai/pull/115)).

### LearnFolk launch-readiness engineering

In a live launch-readiness review of the tutoring marketplace, I found
transaction-integrity and access-control gaps. I implemented source fixes and
added regression tests in
[LearnFolk PR #1](https://github.com/omobolajiadeyan/learnfolk/pull/1).
The changes are not deployed: the PR is open, a database migration is
required, and production retesting remains a launch gate. I do not present
these source fixes as a production resolution.

---

<details>
<summary><strong>Credentials</strong></summary>

<br />

| Credential | |
|---|---|
| **[Certified Information Systems Auditor (CISA)](https://www.credly.com/badges/9b20da73-5cf6-47f1-86db-215a27acf33a/public_url)** | ISACA, 2024 · Verify on Credly |
| **[CompTIA Security+ ce](https://www.credly.com/badges/0b64bbac-e9a0-4889-a017-8894513823dc/public_url)** | CompTIA, 2024 · Verify on Credly |
| **AWS Academy Cloud Foundations** | Cloud architecture, shared responsibility, and security fundamentals |
| **BSc, Information Technology** | Arizona State University, 2025 |
| **MA, Human Resource Management** | University of Plymouth, 2016 |
| **BSc (Hons), Business and Management** | University of Plymouth, 2015 |
| **GitHub Marketplace publisher** | Published and maintain a reusable security GitHub Action |

</details>

<details>
<summary><strong>Writing</strong></summary>

<br />

- [SPF, DKIM, and DMARC in Phishing Detection: Useful Signals, Not Magic Answers](https://dev.to/doidun2/spf-dkim-and-dmarc-in-phishing-detection-useful-signals-not-magic-answers-4g91)
- [From Single Files to Scenario Suites: Batch Validation in the OWASP Agent Security Regression Harness](https://dev.to/doidun2/from-single-files-to-scenario-suites-batch-validation-in-the-owasp-agent-security-regression-4hn7)

</details>

---

## Work with me

If you work on application security, vulnerability management, or detection
engineering, I'd like to compare notes or build something useful together.

<p align="center">
  <a href="https://frenimiguard.com">FreNiMiGuard</a> ·
  <a href="https://omobolajiadeyan.com">Website</a> ·
  <a href="https://www.linkedin.com/in/oeadeyan">LinkedIn</a> ·
  <a href="https://dev.to/doidun2">Writing</a> ·
  <a href="https://hackerone.com/doidun">HackerOne</a> ·
  <a href="mailto:omobolaji.adeyan@gmail.com">Email</a>
</p>


---

## Current focus — 30 Nov 2026

- **AI security:** agent, MCP, LLM, regression-testing, and signed-action hardening.
- **Python:** CVE intelligence, vulnerability management, detection, and security automation.
- **TypeScript and JavaScript:** security-focused web tools, developer tooling, and user interfaces.
- **Open source:** practical fixes with reproducible tests, evidence, and clear limitations.


---

## Latest verified updates — 30 Nov 2026

- **FreNiMiGuard:** the [product tour](https://frenimiguard.com/resources/product-tour.html) now provides a product overview and five sample-workspace walkthroughs covering inventory, findings, prioritisation, remediation, and reporting. Recordings use sample data and do not claim a fresh live-device acceptance test.
- **Portfolio:** the public [Omobolaji Adeyan portfolio](https://omobolajiadeyan.com) highlights FreNiMiGuard, LearnFolk, Chicago Trading Academy, First Zion Homes, Archived Blueprint, and selected open-source contributions.
- **Active projects:** FreNiMi Checkers continues to maintain turn handling and passing CI, while PhishGuard AI keeps its browser demo, CLI, REST API, SARIF reporting, and GitHub Marketplace Action visible.

## Open-source contribution targets

These are active projects that match the profile's Python, TypeScript, AI, and security interests:

- [pip-audit](https://github.com/pypa/pip-audit): Python dependency and vulnerability auditing with active good-first-issue candidates in CLI, output formats, and CI workflows.
- [OWASP Agent Security Regression Harness](https://github.com/OWASP/Agent-Security-Regression-Harness): executable security regression testing for agentic applications and MCP-integrated systems.
- [AIF360](https://github.com/Trusted-AI/AIF360): fairness metrics, bias mitigation, documentation, and Python examples for trusted AI.
- [Juice Shop](https://github.com/juice-shop/juice-shop): OWASP application-security practice and TypeScript/JavaScript contribution opportunities.
- [CISA ScubaGear](https://github.com/cisagov/ScubaGear): Microsoft 365 security assessment automation in PowerShell.
