<div align="center">

# 🔴 RedRecon v3.2

**Advanced OSINT & Passive Reconnaissance for Red Team**

![Version](https://img.shields.io/badge/version-3.2.0-red)
![Python](https://img.shields.io/badge/python-3.8%2B-blue)
![Modules](https://img.shields.io/badge/modules-22-orange)
![License](https://img.shields.io/badge/license-Open%20Source-green)

*Course: Build a Cybersecurity Tool with Vibe Coding · August 30, 2026*

</div>

> [!WARNING]
> Use this tool only on targets you have **explicit authorization** to test.

## Table of Contents

- [Executive Summary](#executive-summary)
- [Introduction](#introduction)
- [The Problem It Solves](#the-problem-it-solves)
- [Target Users](#target-users)
- [Tool Classification](#tool-classification)
- [Architecture & Design](#architecture--design)
- [Installation](#installation)
- [Usage](#usage)
- [Module Deep Dive](#module-deep-dive)
- [Comparison with Existing Tools](#comparison-with-existing-tools)
- [MITRE ATT&CK Mapping](#mitre-attck-mapping)
- [Screenshots & Evidence](#screenshots--evidence)
- [Testing & Validation](#testing--validation)
- [Future Enhancements](#future-enhancements)
- [Conclusion](#conclusion)
- [References](#references)

## Executive Summary

RedRecon is a comprehensive, open-source OSINT (Open Source Intelligence) and passive reconnaissance framework designed for Red Team operations, penetration testing, and bug bounty hunting. Built entirely through AI-assisted development (vibe coding), it consolidates **22 specialized reconnaissance modules** into a single command-line interface that generates interactive HTML reports.

Security professionals typically need to chain 5–10 separate tools (Amass, Subfinder, Nmap, Shodan CLI, theHarvester, etc.) to build a complete picture of a target's attack surface. RedRecon provides a single entry point that orchestrates parallel reconnaissance across DNS, subdomains, technology fingerprinting, security headers, GitHub OSINT, Wayback Machine archives, email enumeration, exposed file detection, WAF detection, subdomain takeover analysis, CVE mapping, and more.

It was developed using AI coding assistants (Claude Code, Cursor), which enabled 22+ modules, a Jinja2-based HTML report generator, a concurrent execution architecture, and robust error handling within a compressed timeline.

## Introduction

### Background

Reconnaissance is the critical first phase of any security engagement. According to NIST SP 800-115, *Technical Guide to Information Security Testing*, it involves gathering information about a target system or organization to identify potential attack vectors. Its quality directly impacts the effectiveness of later testing phases.

### The Reconnaissance Challenge

- **Tool fragmentation:** analysts must run 8–12 separate tools to gather complete intelligence
- **Format inconsistency:** each tool outputs different formats (text, JSON, CSV, XML)
- **Manual correlation:** findings must be correlated by hand
- **Reporting gap:** client-ready reports require hours of formatting
- **No baseline comparison:** most tools lack built-in diff capabilities

## The Problem It Solves

**RedRecon** (Red Team Reconnaissance) provides Red Teams and offensive security professionals with deep, actionable intelligence gathered through passive and semi-active reconnaissance.

### A typical workflow today

| Task | Tool Required | Output Format |
|---|---|---|
| Subdomain Enumeration | Subfinder / Amass | JSON / Text |
| Email Discovery | theHarvester | Text |
| Port Scanning | Nmap | XML |
| Service Intelligence | Shodan CLI | JSON |
| Technology Detection | Wappalyzer / WhatWeb | JSON |
| Secret Hunting | GitHub Dorks | Web UI |
| Historical URLs | Wayback Tools | JSON |
| Exposed Files | Nuclei / Nikto | JSON |
| WAF Detection | Custom Scripts | Text |
| Subdomain Takeover | Custom Scripts | Text |

Each tool has different syntax, formats, dependencies, and rate limits. Building a client-ready report means manually copying and visualizing data, few tools highlight changes between scans, and many scan actively by default, generating noise that can trigger IDS/IPS alerts.

### How RedRecon solves it

| Problem | RedRecon Solution |
|---|---|
| Tool Fragmentation | 22 modules in one CLI: a single command runs the full suite |
| Reporting Gap | Interactive HTML report (Jinja2 + Chart.js + embedded screenshots) |
| No Diff Capability | `--diff-against` compares against a previous JSON baseline |
| Active/Passive Control | Run only passive modules, or opt into active checks (`--axfr`, `--port-scan`) |
| Rate Limiting | Exponential backoff, `--delay`, and User-Agent rotation (`--rotate-ua`) |
| Cloudflare Bypass | `--cf-bypass` with `curl_cffi` TLS impersonation |

## Target Users

| Persona | Use Case | Skill Level |
|---|---|---|
| Penetration Tester | Map the attack surface before active testing | Intermediate |
| Red Team Operator | Passive intelligence gathering to avoid detection | Advanced |
| Bug Bounty Hunter | Subdomain discovery, fingerprinting, exposed file hunting | Intermediate |
| SOC Analyst | Understand what attackers can see about their organization | Beginner |
| Security Consultant | Client reporting with HTML reports and evidence screenshots | Intermediate |

- **Beginner-friendly:** single-command operation with sensible defaults
- **Advanced-friendly:** modular control, proxy support, custom wordlists, JSON output for CI/CD

## Tool Classification

**New tool, built from scratch.** RedRecon is not a fork, wrapper, or modification of any existing open-source project. It integrates with public APIs and data sources (crt.sh, Shodan, GitHub, etc.), while all 22 modules, the CLI framework, report generator, and concurrent execution engine are original code.

| Feature | RedRecon | Existing Tools |
|---|---|---|
| Single-command full recon | ✅ Yes | ❌ Requires 5–10 tools |
| Interactive HTML report | ✅ Built-in | ❌ Manual effort |
| Diff mode | ✅ `--diff-against` | ❌ Not available in most |
| WAF + DNS correlation | ✅ Combined analysis | ❌ Separate tools |
| Favicon MMH3 hashing | ✅ Built-in | ❌ Custom scripts |
| Subdomain permutations | ✅ dnsgen-style (`--permute`) | ❌ Separate tool |
| Cloudflare bypass | ✅ `curl_cffi` | ❌ Not standard |
| 22 concurrent modules | ✅ Parallel execution | ❌ Sequential in most |
| Screenshots with fallback | ✅ Playwright + fallback | ❌ Separate tool |
| CVE auto-mapping | ✅ Technology → CVE | ❌ Manual correlation |

## Architecture & Design

### Project Structure

```text
redrecon/
├── README.md                       # Documentation
├── pyproject.toml                  # Modern Python packaging
├── requirements.txt                # Core dependencies
├── requirements-screenshots.txt    # Core + Playwright
│
├── redrecon/                       # Python Package
│   ├── __main__.py                 # python -m redrecon
│   ├── redrecon.py                 # CLI entry point + argument parser
│   └── modules/                    # 22 specialized modules
│       ├── __init__.py
│       ├── api_security.py          # GraphQL + Swagger + CORS testing
│       ├── cloud_buckets.py         # S3/Azure/GCP enumeration
│       ├── cms_deep.py              # WordPress/Joomla/Drupal deep scan
│       ├── cve_mapper.py            # NVD CVE mapping by technology
│       ├── dns_records.py           # DNS + SPF + DMARC + AXFR
│       ├── email_enum.py            # Email/employee enumeration
│       ├── exposed_files.py         # 90+ sensitive file paths
│       ├── favicon.py               # Favicon hash (MMH3) for Shodan
│       ├── github_osint.py          # GitHub dorks + secrets hunting
│       ├── http_posture.py          # Security headers + TLS scoring
│       ├── js_analyzer.py           # JS endpoints + secrets extraction
│       ├── mail_security.py         # DKIM + MTA-STS + STARTTLS
│       ├── os_fingerprint.py        # OS detection via banners
│       ├── port_scan.py             # Top 50 ports scanner
│       ├── report.py                # HTML report generator (Jinja2)
│       ├── screenshot_grabber.py    # Playwright screenshots
│       ├── subdomain.py             # Subdomain enum (9 sources)
│       ├── subdomain_permutations.py # dnsgen-style permutations
│       ├── subdomain_takeover.py    # CNAME takeover detection
│       ├── techdetect.py            # Technology fingerprinting
│       ├── utils.py                 # Shared helpers + cf_request + UA rotation
│       ├── waf_detect.py            # WAF detection + DNS correlation
│       ├── wayback.py               # Wayback Machine + CommonCrawl
│       └── whois_info.py            # WHOIS + IP geolocation
│
├── templates/
│   └── report_template.html        # Jinja2 HTML template (Chart.js)
│
└── wordlists/
    └── subs.txt                    # Sample brute-force wordlist
```

### Technology Stack

| Component | Technology | Purpose |
|---|---|---|
| Language | Python 3.8+ | Cross-platform compatibility |
| Async HTTP | aiohttp | Concurrent requests across modules |
| CLI Framework | argparse + rich | Terminal output with progress bars |
| Report Engine | Jinja2 + Chart.js | Interactive HTML reports |
| Screenshots | Playwright (optional) | Headless Chromium screenshots |
| DNS Resolution | dnspython | DNS queries, AXFR, SPF/DMARC parsing |
| HTML Parsing | BeautifulSoup4 + lxml | Technology detection, form analysis |
| TLS Impersonation | curl_cffi (optional) | Cloudflare bypass |

### Execution Model

1. **Module discovery:** all modules in `modules/` are auto-discovered
2. **Concurrent execution:** modules run in parallel using `asyncio`
3. **Result aggregation:** each module returns structured data to a shared dictionary
4. **Report generation:** a Jinja2 template renders the data into HTML
5. **Screenshot capture:** runs last, using subdomain results as targets

## Installation

### System Requirements

| Requirement | Specification |
|---|---|
| OS | Linux (Kali, Ubuntu), macOS, Windows (WSL recommended) |
| Python | 3.8 or higher |
| RAM | 2 GB minimum (4 GB recommended for screenshots) |
| Disk | 50 MB core, ~300 MB additional with Playwright |
| Network | Internet connection for API queries |

### Dependencies

```text
# Core
aiohttp>=3.8.0          # Async HTTP client
rich>=13.0.0            # Terminal formatting & progress bars
Jinja2>=3.1.0           # HTML report templating
beautifulsoup4>=4.12.0  # HTML parsing
lxml>=4.9.0             # XML/HTML parser backend
dnspython>=2.4.0        # DNS resolution and queries

# Optional
playwright>=1.40.0      # Screenshot capture (~300 MB with Chromium)
curl_cffi               # Cloudflare TLS impersonation
```

### Steps

```bash
# 1. Clone the repository
git clone <repository-url>
cd redrecon

# 2. Install the core package
pip install -e .

# 3. Optional: screenshot support
pip install -e ".[screenshots]"
playwright install chromium

# 4. Verify
redrecon --help
```

## Usage

### Basic

```bash
# Full reconnaissance scan
redrecon -d example.com

# Skip screenshots for faster execution
redrecon -d example.com --no-screenshots

# Run specific modules only
redrecon -d example.com --modules dns,subdomains,tech,http,exposed
```

### Advanced

```bash
# Run through a proxy (e.g., Burp Suite)
redrecon -d example.com --proxy http://127.0.0.1:8080

# Enable active checks (AXFR zone transfer + port scan)
redrecon -d example.com --axfr --port-scan

# Generate permutations from discovered subdomains
redrecon -d example.com --permute

# Show only NEW findings compared to a previous scan
redrecon -d example.com --diff-against reports/old_scan.json

# Custom wordlist for active subdomain brute-force
redrecon -d example.com --wordlist wordlists/subs.txt

# Export raw JSON for automation pipelines
redrecon -d example.com --json-out reports/scan.json

# Rotate User-Agent on every request
redrecon -d example.com --rotate-ua

# Bypass Cloudflare with TLS impersonation
redrecon -d example.com --cf-bypass

# Set per-module timeout and limit screenshots
redrecon -d example.com --timeout 90 --max-screenshots 2
```

### API Keys

```bash
export GITHUB_TOKEN=ghp_xxxxxxxxxxxxxxxxxxxx
export HUNTER_API_KEY=xxxxxxxxxxxxxxxx
export SHODAN_API_KEY=xxxxxxxxxxxxxxxx
redrecon -d example.com
```

### Real-World Example: cyberpedia.site

```bash
redrecon -d cyberpedia.site --no-screenshots
```

| Module | Finding | Detail |
|---|---|---|
| DNS Records | 22 records | Provider: Cloudflare |
| Subdomains | 36 discovered | From 9 passive sources |
| IP Address | 216.150.1.1 | Age: None years |
| WAF | None detected | 0% confidence |
| Technology | 1 detected | Headers + HTML analysis |
| HTTP/TLS Posture | Score: 0/100 | HTTP 429 (Rate Limited) |
| SSL/TLS | Grade C | 1 finding |
| Mail Security | 2 MX records | DKIM: No, MTA-STS: No |
| Wayback URLs | 3,404 historical | Archive.org + CommonCrawl |
| Emails | 1 found | 1 employee identified |
| Reverse IP | 500 co-hosted | 500 domains on same IP |
| CVEs | 1 technology | With known CVEs mapped |
| OS Fingerprint | Windows | 20% confidence |
| GitHub OSINT | 0 repos, 0 secrets | 1 warning (no token) |
| Exposed Files | 0 critical | 0 sensitive files found |
| Subdomain Takeover | 0 vulnerable | No dangling CNAMEs |
| API Security | 0 issues | GraphQL/Swagger/CORS |
| Cloud Assets | 0 buckets | S3/Azure/GCP |

## Module Deep Dive

### 1. Infrastructure Mapping (Passive)

| Module | Description | Data Sources |
|---|---|---|
| `dns_records` | DNS deep dive with SPF, DMARC, CAA, wildcard detection | DNS queries, dnspython |
| `subdomain` | Subdomain enumeration from 9 passive sources | crt.sh, HackerTarget, CertSpotter, BufferOver, RapidDNS, AlienVault OTX, urlscan.io |
| `subdomain_permutations` | dnsgen-style permutations from discovered subs | Algorithmic generation |
| `whois_info` | WHOIS data + IP geolocation | WHOIS servers, IP APIs |
| `reverse_ip` | Co-hosted domain discovery | Reverse DNS lookups |

### 2. Technology & Fingerprinting

| Module | Description | Technique |
|---|---|---|
| `techdetect` | Technology stack identification | HTTP headers + HTML analysis |
| `favicon` | Favicon hash extraction (MMH3) | Shodan correlation |
| `os_fingerprint` | Operating system detection | Banner analysis |
| `cve_mapper` | CVE mapping for detected technologies | NVD database correlation |

### 3. Security Posture Assessment

| Module | Description | Checks |
|---|---|---|
| `http_posture` | HTTP security headers scoring | 15+ headers, score /100 |
| `ssl_tls` | SSL/TLS deep scan | Certificate analysis, cipher suites |
| `waf_detect` | Web Application Firewall detection | Header & cookie signatures |
| `mail_security` | Email security assessment | DKIM, MTA-STS, STARTTLS |
| `api_security` | API endpoint security | GraphQL introspection, Swagger, CORS |

### 4. Content Discovery

| Module | Description | Coverage |
|---|---|---|
| `exposed_files` | Sensitive file detection | 90+ paths (.env, config, backup, etc.) |
| `js_analyzer` | JavaScript analysis | Endpoint extraction, secret patterns |
| `wayback` | Historical URL discovery | Archive.org + CommonCrawl |
| `sitemap` | Sitemap & robots.txt analysis | XML parsing, interesting paths |
| `cms_deep` | CMS-specific scanning | WordPress, Joomla, Drupal |

### 5. OSINT & Intelligence

| Module | Description | Sources |
|---|---|---|
| `github_osint` | GitHub dorks & secrets hunting | 27 dorks, recursive repo scan |
| `email_enum` | Email & employee enumeration | Search engines, keys.openpgp.org, Skymem |
| `cloud_buckets` | Cloud storage enumeration | S3, Azure Blob, GCP buckets |

### 6. Active Assessment

| Module | Description | Activation |
|---|---|---|
| `port_scan` | TCP port scanning (top 50) | `--port-scan` |
| `subdomain_takeover` | CNAME takeover detection | Always runs, reports vulnerable services |
| `axfr` | DNS zone transfer attempt | `--axfr` |
| `screenshot_grabber` | Visual capture of discovered subdomains | On by default, `--no-screenshots` to skip |

### Key Technical Features

**Concurrent execution:** all modules run in parallel using `asyncio` and `aiohttp`, dramatically reducing scan time.

**Error resilience**

- Per-module timeout (`--timeout`, default 180s)
- Exponential backoff for flaky sources (e.g., crt.sh)
- Graceful degradation: if one module fails, others continue
- Full error messages with `--verbose`

**Stealth features**

- `--rotate-ua` rotates the User-Agent on every request
- `--delay` adds a delay between requests to avoid rate limits
- `--proxy` routes traffic through an HTTP proxy
- `--cf-bypass` uses `curl_cffi` TLS impersonation to bypass Cloudflare

## Comparison with Existing Tools

| Tool | Type | Subdomains | Tech Detect | GitHub OSINT | Report | Diff Mode | Modules |
|---|---|---|---|---|---|---|---|
| **RedRecon** | All-in-One | ✅ 9 sources | ✅ Headers+HTML | ✅ 27 dorks | ✅ HTML | ✅ Built-in | 22 |
| theHarvester | Email/Sub | ✅ Limited | ❌ | ❌ | ❌ Text | ❌ | ~10 |
| Amass | DNS/Sub | ✅ Deep | ❌ | ❌ | ❌ Graph | ❌ | DNS only |
| Subfinder | Subdomain | ✅ Fast | ❌ | ❌ | ❌ JSON | ❌ | 1 |
| Recon-ng | Framework | ✅ Modular | ❌ | ✅ | ❌ DB | ❌ | 80+ (separate) |
| SpiderFoot | Framework | ✅ | ✅ | ✅ | ✅ Web UI | ❌ | 200+ (heavy) |
| Nmap | Port Scan | ❌ | ✅ Limited | ❌ | ❌ XML | ❌ | 1 |
| Shodan CLI | Search | ❌ | ✅ | ❌ | ❌ JSON | ❌ | 1 |

RedRecon is more comprehensive than single-purpose tools, lighter than full frameworks, and report-focused.

- **vs. theHarvester:** covers emails, subdomains, and IPs, plus 18 additional modules
- **vs. Amass:** matches its subdomain depth and adds technology detection, CVE mapping, GitHub OSINT, and HTML reporting
- **vs. Recon-ng:** no database setup or module installation; works out of the box with `pip install`
- **vs. SpiderFoot:** significantly lighter (~50 MB) with portable HTML reports

## MITRE ATT&CK Mapping

| Module | Technique | Description |
|---|---|---|
| `dns_records`, `subdomain` | T1590.002: Gather Victim Network Info: DNS | DNS enumeration, subdomain discovery |
| `whois_info`, `reverse_ip` | T1590.001: Domain Properties | WHOIS data, IP geolocation |
| `techdetect`, `os_fingerprint` | T1592.002: Gather Victim Host Info: Software | Technology and OS fingerprinting |
| `cve_mapper` | T1595.002: Active Scanning: Vulnerability Scanning | CVE mapping |
| `port_scan` | T1595.001: Active Scanning: Scanning IP Blocks | TCP port scanning |
| `email_enum` | T1589.002: Gather Victim Identity Info: Email Addresses | Email and employee enumeration |
| `github_osint` | T1593.003: Search Open Websites/Domains: Code Repositories | GitHub secrets and repository analysis |
| `wayback` | T1596.001: Search Open Technical Databases: DNS/Passive DNS | Historical URL and DNS data |
| `exposed_files` | T1595.003: Active Scanning: Wordlist Scanning | Sensitive file and path discovery |
| `waf_detect` | T1590.006: Network Security Appliances | WAF and security control identification |
| `cloud_buckets` | T1590.005: IP Addresses | Cloud asset enumeration |
| `subdomain_takeover` | T1584.001: Compromise Infrastructure: Domains | Dangling CNAME exploitation |

## Screenshots & Evidence

### 1. Help Menu (`redrecon --help`)

![RedRecon help menu](docs/images/help-menu.png)

*Figure 1: CLI options including domain targeting, API keys, proxy support, module selection, timeout control, screenshot limits, JSON export, diff mode, wordlist brute-force, UA rotation, Cloudflare bypass, and subdomain permutations.*

### 2. Installation (`pip install -e .`)

![RedRecon installation](docs/images/installation.png)

*Figure 2: Successful editable installation of RedRecon v3.1.0, resolving all dependencies.*

### 3. Full Scan: Live Execution

![Live scan against cyberpedia.site](docs/images/live-scan.png)

*Figure 3: Real-time execution against cyberpedia.site showing concurrent module progress. Visible: 22 DNS records, 36 subdomains, IP 216.150.1.1, Cloudflare provider, 3,404 Wayback URLs, 500 co-hosted domains, and 1 technology.*

### 4. Summary Table & Report Generation

![Summary table and report generation](docs/images/summary-report.png)

*Figure 4: Final summary table. The HTML report is generated at `reports/redrecon_cyberpedia.site_2026-08-30_07-30-22.html` with a completion message and legal disclaimer.*

## Testing & Validation

**Environment:** Kali Linux 2024.4 · Python 3.13.3 · Internet-connected · Target: cyberpedia.site (authorized test target)

| Test Case | Expected | Actual | Status |
|---|---|---|---|
| Installation | Successful `pip install` | All dependencies resolved | ✅ Pass |
| Help Menu | Display all options | All 22 modules and flags listed | ✅ Pass |
| Full Scan | Complete all modules | 22/22 modules completed | ✅ Pass |
| Report Generation | HTML file created | Report saved | ✅ Pass |
| Error Handling | Graceful failure | Timeout and retry working | ✅ Pass |
| Concurrent Execution | Parallel modules | All ran concurrently | ✅ Pass |

## Future Enhancements

| Enhancement | Description | Priority |
|---|---|---|
| API Server Mode | REST API for CI/CD integration | High |
| Nuclei Integration | Auto-run templates on discovered endpoints | High |
| Slack/Discord Webhooks | Real-time notifications for critical findings | Medium |
| ASN & BGP Enumeration | Internet routing intelligence | Medium |
| Certificate Transparency v2 | Real-time CT log monitoring | Medium |
| Dark Web Search | Tor-based intelligence gathering | Low |
| Machine Learning | Anomaly detection in subdomain patterns | Research |

## Conclusion

RedRecon v3.2 consolidates 22 reconnaissance modules into a single Python package with a clear CLI and interactive HTML reporting, addressing tool fragmentation. Built entirely through vibe coding, it shows how AI coding assistants can accelerate security tool development without sacrificing code quality or architectural rigor. One command turns a domain name into an intelligence report covering subdomains, technologies, CVEs, exposed files, emails, GitHub secrets, historical URLs, WAF detection, and screenshots.

**Key achievements:** 22 modules · concurrent execution · HTML reports · diff detection · stealth features · modular design · terminal UI with progress tracking · MITRE ATT&CK mapping · zero-cost operation (all passive sources are free)

## References

1. [OWASP Amass](https://github.com/OWASP/Amass)
2. [ProjectDiscovery Subfinder](https://github.com/projectdiscovery/subfinder)
3. [theHarvester](https://github.com/laramies/theHarvester)
4. [Recon-ng](https://github.com/lanmaster53/recon-ng)
5. [SpiderFoot](https://github.com/smicallef/spiderfoot)
6. [MITRE ATT&CK Framework](https://attack.mitre.org/)
7. NIST SP 800-115: Technical Guide to Information Security Testing
8. HackerDNA: OSINT Tools: 12 Free Picks That Pros Actually Use (2026)
9. Xhield: Top OSINT Tools for Penetration Testers in 2026
10. F5 Community: MITRE ATT&CK Tactic TA0043: Reconnaissance
