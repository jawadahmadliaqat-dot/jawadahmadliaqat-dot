# Jawad Ahmad — Security Researcher

**Security Researcher · Bug Bounty Hunter · Responsible Disclosure · Pakistan**

I find vulnerabilities in web applications, open-source software, and firmware, report them responsibly to the maintainers, and work with them until the issues are resolved. Below is my public record.

## Validated findings

Click an ID to open the official record where the finding was validated or resolved. Click "Explanation" to read how I found it.

| Project | Finding | ID (official record) | Status | Explanation |
|---------|---------|----------------------|--------|-------------|
| nbconvert | Stored XSS via Mermaid | [GHSA-5j5r-362v-cxq3](https://github.com/jupyter/nbconvert/security/advisories/GHSA-5j5r-362v-cxq3) | **Resolved — fixed in 7.18.0** | [Explanation](https://github.com/jawadahmadliaqat-dot/jawad-security-research/blob/main/nbconvert-mermaid-stored-xss.md) |
| Envoy | Connection-limit underflow | [envoyproxy/envoy #50320](https://github.com/envoyproxy/envoy/issues/50320) | Maintainer validated, fix in progress | [Explanation](https://github.com/jawadahmadliaqat-dot/jawad-security-research/blob/main/envoy-connection-limit-underflow.md) |
| ModSecurity CRS | PL1 detection gap | [coreruleset/coreruleset #5014](https://github.com/coreruleset/coreruleset/issues/5014) | **Fixed & released in CRS v4.26.0** | [Explanation](https://github.com/jawadahmadliaqat-dot/jawad-security-research/blob/main/modsecurity-crs-pl1-detection-gap.md) |
| WP Webhooks | User password-hash disclosure | [Vendor changelog](https://wp-webhooks.com/changelog/) | **Resolved — fixed in 3.5.1** | [Explanation](https://github.com/jawadahmadliaqat-dot/jawad-security-research/blob/main/wp-webhooks-hash-disclosure.md) |
| Medusa | Race condition allows duplicate returns for the same order items | [GHSA-vqfw-jjrh-jhgm](https://github.com/medusajs/medusa/security/advisories/GHSA-vqfw-jjrh-jhgm) | **Accepted by maintainer (Dec 31, 2026) — Draft advisory, Moderate severity, not yet published or patched** | — |

## Platforms

- HackerOne: [jawadxhacks202](https://hackerone.com/jawadxhacks202)
- Bugcrowd: jawadxhacks
- Intigriti: jawadxhacks401

## How I work

- Code-first analysis: I read the actual code, bundle, or firmware before testing.
- Responsible disclosure: every finding goes to the maintainers first, privately.
- Proof over claims: a finding counts when the maintainer validates it or ships a fix.

## Skills

- **Vulnerability classes:** XSS, IDOR/BOLA, SQLi, SSRF, auth bypass, race conditions, logic flaws
- **Approach:** Manual testing, code review, Burp Suite
- **Languages:** Python, JavaScript, Bash

## Projects

- **[jawad-security-research](https://github.com/jawadahmadliaqat-dot/jawad-security-research)** — Security research portfolio: responsibly disclosed, maintainer-validated findings with advisory and issue IDs
- **[ProdPilot](https://github.com/jawadahmadliaqat-dot/prodpilot)** — AI-powered product management assistant

## Contact

- GitHub: [@jawadahmadliaqat-dot](https://github.com/jawadahmadliaqat-dot)
- Portfolio: [jawad-security-research](https://github.com/jawadahmadliaqat-dot/jawad-security-research)
