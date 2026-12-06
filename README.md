# FUCK-CDN

**Use every means necessary to strip the CDN bare and find the real IP.**

An automated CDN origin-tracing skill for AI coding agents ([Claude Code](https://claude.ai/code), Devin, Cursor, and any agent that reads `SKILL.md` files). Feed it a target domain and it automatically executes 40+ OSINT methods in priority order, builds an evidence chain, and outputs a final verdict.

```markdown
## Verdict

- **Real IP:** `103.***.**.32`
- **Confidence:** Confirmed (95%+)
- **Location:** Shenzhen, Guangdong, China - CT
- **ISP/Org:** China Telecom
- **Server:** nginx

## Evidence chain

- **[S]** SSL cert serial match + different default cert
- **[A]** Historical DNS direct resolution
- **[A]** Response body identical via --resolve
```

<img width="1098" height="502" alt="1" src="https://github.com/user-attachments/assets/769523f3-e947-4ac4-849f-84aa665a0a64" />

---

## What it does

No matter which CDN the target hides behind - Cloudflare, Tencent EdgeOne, Alibaba Cloud, AWS CloudFront, Akamai, Fastly, Azure, Imperva, Sucuri, Huawei Cloud, Wangsu, Baidu Cloud, **or any unknown CDN not on the list** - FUCK-CDN tries methods in order of increasing cost:

| Priority | Methods | Token cost |
|:---:|---|:---:|
| **P0** | SPF/MX/TXT record leaks, IPv6 direct connect, historical DNS backtracking | Minimal |
| **P1** | SSL cert serial exact match, CT-log SAN mining, wildcard-checked subdomain enumeration, HTTP Server-header behavior analysis | Medium |
| **P2** | Shodan / FOFA / Censys / ZoomEye / Quake / Hunter space-search engines, favicon hash, candidate-IP port scan, ASN/netblock pivot | Higher |
| **P3** | Email header tracing, JS source audit, same-organization domain correlation, GA/AdSense ID reverse lookup | High |
| **P4** | Deep digging: Web Archive archaeology, source/config audit, passive intel, cloud metadata, WAF penetration, time-dimension attacks, social-assisted intel, network topology, regional differences, server-side callback | Extreme |

**Stop as soon as P0 hits - don't waste a single token.** Only escalate to the next tier on a miss. If P0-P3 plus CDN-specific/generic bypasses all fail, P4 exhausts every unconventional method to the bitter end. Once a candidate IP is found, it automatically enters the five-stage verification pipeline (V-0 ASN pre-filter → V-1 cert serial → V-2 HTTP behavior + body diff → V-3 reverse lookup → V-4 service ports) that produces an evidence-graded confidence rating.

---

## Installation

### Option 1: Clone the whole project (recommended)

```bash
git clone <repo_url> FUCK-CDN
cd FUCK-CDN
claude
```

After cloning, start Claude Code inside the project directory - the skill loads automatically.

### Option 2: Install just the skill directory

If you already have your own project, copy the `fuck-cdn/` skill directory (contains `SKILL.md` + `reference/`) into it:

```bash
# Run in your project root
mkdir -p .claude/skills
git clone <repo_url> /tmp/fuck-cdn-repo
cp -r /tmp/fuck-cdn-repo/fuck-cdn .claude/skills/
```

Or do it manually:

1. Download the `fuck-cdn/` directory (`SKILL.md` + `reference/` files)
2. Place it in your project's skills directory:
   - Claude Code: `.claude/skills/fuck-cdn/`
   - Devin: `.devin/skills/fuck-cdn/`
   - Any SKILL.md-aware agent: its skills directory
3. Start the agent in the project directory

### Option 3: Global install (available in all projects)

```bash
# Put it in the user-level skills directory, shared by all projects
mkdir -p ~/.claude/skills          # or ~/.agents/skills for other agents
cp -r fuck-cdn ~/.claude/skills/
```

### Verify the install

After starting Claude Code, type `/` to list available skills - you should see `fuck-cdn`. In other agents the skill triggers automatically when you give it a domain.

---

## Usage

### Basic usage

Invoke directly in Claude Code:

```
/fuck-cdn example.com
```

In other agents (Devin, Cursor, etc.) there's no slash command - just use natural language:

```
Find the real IP of example.com
```

### API key configuration

There are two ways to configure API keys:

#### Option 1: Environment variables (recommended, set once)

Export the keys in your shell environment - the skill picks them up automatically on every run:

```bash
export SHODAN_API_KEY="your key"
export FOFA_EMAIL="your email"
export FOFA_API_KEY="your key"
export CENSYS_API_ID="your ID"        # legacy v2 (sunsets 2026-09)
export CENSYS_API_SECRET="your secret" # legacy v2
export CENSYS_PAT="your PAT"           # Platform API v3 (recommended)
export SECURITYTRAILS_KEY="your key"
export ZOOMEYE_API_KEY="your key"
export QUAKE_API_KEY="your key"
export HUNTER_API_KEY="your key"
export VIRUSTOTAL_KEY="your key"
export NETLAS_API_KEY="your key"      # optional; some whois endpoints work anonymously
export CRIMINALIP_KEY="your key"      # optional, free tier
export CTLOGS_API_KEY="your key"        # optional; ctlogs.dev works anonymously
```

(Persist them in your `~/.bashrc` / `~/.zshrc` / PowerShell profile if you want them always available.)

> **Security note:** Never write keys into the skill file or commit them to git. Keys are only ever read from the environment or accepted ad hoc in conversation.

#### Option 2: Provide ad hoc in the conversation

Tell the agent your keys directly in chat - they're used only in the current session's memory and never written to any file:

```
My Shodan key is xxxx, my FOFA email is xxx and key is xxx
Find the real IP of example.com
```

#### Supported platforms

| Platform | Key format | Free tier | Purpose |
|---|---|---|---|
| [Shodan](https://shodan.io) | `SHODAN_API_KEY` | Included on signup | Find IPs with the same cert / favicon / title |
| [FOFA](https://fofa.info) | `FOFA_EMAIL` + `FOFA_API_KEY` | **API requires VIP** - free accounts get 0 API queries | icon_hash, cert, body keyword search |
| [Censys](https://search.censys.io) | `CENSYS_PAT` (Platform v3) or `CENSYS_API_ID` + `CENSYS_API_SECRET` (legacy, sunsets 2026-09) | **API requires org plan** - free accounts are UI-only | Exact cert fingerprint SHA256 search |
| [SecurityTrails](https://securitytrails.com) | `SECURITYTRAILS_KEY` | **No free tier** - signup starts a $500/mo plan | Historical DNS records, subdomain enumeration |
| [ZoomEye](https://www.zoomeye.org) | `ZOOMEYE_API_KEY` | Included on signup | Cert, title search |
| [360 Quake](https://quake.360.net) | `QUAKE_API_KEY` | Included on signup | Cert search |
| [Hunter (Qianxin)](https://hunter.qianxin.com) | `HUNTER_API_KEY` | Included on signup | Cert search |
| [VirusTotal](https://www.virustotal.com) | `VIRUSTOTAL_KEY` | 500 queries/day free | Resolution history, subdomain enumeration |
| [Netlas](https://netlas.io) | `NETLAS_API_KEY` | Free key on signup; whois endpoints work anonymously | Cert/domain search (Spyse successor) |
| [Criminal IP](https://www.criminalip.io) | `CRIMINALIP_KEY` | Effectively paid - free membership gets only a handful of credits | IP/domain threat search |
| [ctlogs.dev](https://ctlogs.dev) | `CTLOGS_API_KEY` | Anonymous free quota; free key available | CT-log hostnames, cert issuer/serial metadata |

**Works without any keys.** All P0 and P1 methods (historical DNS, cert comparison, subdomain enumeration, HTTP behavior analysis) need no keys and already have a high hit rate. Keys pay off at P2 - space-search engines dramatically improve hit rate against hardened targets.

> **Free-tier API caveats:**
> - **FOFA:** key + email are at 个人中心 → 个人资料 (`https://fofa.info/user/api`), but API query quota is **VIP-only** - free accounts return `remain_api_query: 0`. Check yours with `curl "https://fofa.info/api/v1/info/my?key=<key>"`.
> - **Censys:** the v3 search API requires a paid **organization plan** - free PATs get `403 "This endpoint requires an organization ID"` and can only use the Platform UI. (Legacy v2 ID+SECRET creds from older paid accounts still work until 2026-09.)
> - **SecurityTrails:** the old "50 free queries/mo" tier is gone - `/app/signup` now enrolls you in the **$500/mo Professional** plan. Skip unless you have an existing paid key.
> - **Criminal IP:** their FAQ mentions a free membership, but it only grants a handful of credits - treat as trial-only, effectively a paid engine.
>
> The skill skips a failing engine silently and falls back to the others, so partial keys are fine.

---

## Covered CDNs

Not just detection - each CDN gets a **dedicated bypass method**:

| CDN | Detection | Dedicated bypass |
|---|:---:|---|
| Cloudflare | ✅ | Non-proxied port direct access, [CloudFlair](https://github.com/christophetd/CloudFlair)/[CF-Hero](https://github.com/musana/CF-Hero)/[CloudRecon](https://github.com/intspired/CloudRecon) tooling, direct subdomain |
| Tencent EdgeOne | ✅ | Network-layer block detection, CVM netblock traits, cert sync mechanism |
| Alibaba Cloud CDN/DCDN | ✅ | Origin-fetch Host difference, ECS netblocks, OSS/FC detection |
| AWS CloudFront | ✅ | S3 bucket origin, ALB domain, [AWS IP-range](https://ip-ranges.amazonaws.com/ip-ranges.json) filtering |
| Akamai | ✅ | SureRoute test object, Ghost debug headers, staging network |
| Azure CDN/Front Door | ✅ | Azure VM domains, health probe leaks |
| Fastly | ✅ | Anycast traits, X-Served-By leak, Shield region |
| Imperva/Incapsula | ✅ | Origin fetch doesn't verify Host, X-Iinfo leak |
| Sucuri WAF | ✅ | Non-standard port direct access, high historical-DNS leak rate |
| Huawei Cloud CDN | ✅ | X-HW-Via debug header, ECS netblocks |
| Wangsu CDN | ✅ | ISP netblock traits, historical DNS |
| Baidu Cloud CDN | ✅ | BCH/BOS origins, high leak rate |
| CDN77 / KeyCDN / StackPath | ✅ | Generic methods |
| Vercel / Netlify | ✅ | Generic methods |
| Jiasule / Yundun / Anquanbao | ✅ | Generic methods |
| **Other / unknown CDN** | ✅ | **Generic fallback pipeline**: auto-identify CDN type → non-standard port scan → protocol-layer bypass → EDNS bypass → space-search cross-verification |

> **What if it's not on the list?** All P0-P2 methods (historical DNS, SSL cert comparison, subdomain enumeration, space-search engines, etc.) are CDN-agnostic and work against any vendor. CDN-specific bypasses are a bonus - a last resort when generic methods fail. Even against a completely unfamiliar niche CDN, the skill automatically falls back to the generic pipeline: identify the CDN type first, then bypass via ports/protocols/EDNS and other generic approaches.

---

## Complete method list

### DNS series
- SPF/TXT records leaking origin IP directly
- MX record mail server leak
- DMARC report address leak
- IPv6 AAAA record not behind CDN
- Resolver fallback selection (CN-friendly: 223.5.5.5 / 114.114.114.114 / 1.1.1.1)
- Multi-location & multi-resolver DNS queries ([check-host.net](https://check-host.net), [whatsmydns.net](https://www.whatsmydns.net), 8 public resolvers)
- Subdomain enumeration (50+ high-priority subdomains)
- Explicit wildcard-DNS test before enumeration
- DNS Zone Transfer (AXFR)
- DNSSEC NSEC walking (dig +trace / ldns-walk)
- Authoritative DNS direct query

### Historical data series
- [ipchaxun.com](https://ipchaxun.com) historical DNS
- [ip138.com](https://ip138.com) domain reverse lookup
- [rapiddns.io](https://rapiddns.io) DNS records
- [HackerTarget](https://api.hackertarget.com) hostsearch (`subdomain,ip` CSV, ~100/day free, no key)
- [ViewDNS.info](https://viewdns.info) IP history
- [SecurityTrails](https://securitytrails.com) historical records
- [VirusTotal](https://www.virustotal.com) resolution history
- [Web Archive](https://web.archive.org) historical snapshots

### SSL certificate series
- Certificate Transparency logs ([ctlogs.dev](https://ctlogs.dev) primary, [crt.sh](https://crt.sh) with [certspotter](https://sslmate.com/certspotter) fallback)
- Cert serial number exact comparison (decisive verification)
- Cert SHA256 fingerprint search
- SNI vs default cert difference analysis
- SAN domain mining (origin-like hostnames)
- Cloudflare Origin CA cert detection (cert proves origin existence)

### Space-search engine series
- [Shodan](https://shodan.io) (cert / title / favicon / body hash)
- [FOFA](https://fofa.info) (cert / icon_hash / title / body keywords)
- [Censys](https://search.censys.io) (cert fingerprint / CN / body hash; legacy v2 + Platform v3)
- [LeakIX](https://leakix.net) exposed-service index (origin's non-standard ports leak even when 443 is behind CDN; keyless UI search)
- ASN/netblock pivot (historical IP -> ASN -> cert x ASN queries via [RIPEstat](https://stat.ripe.net)/[ipctl](https://ipctl.io))
- [ZoomEye](https://www.zoomeye.org) (cert / title)
- [360 Quake](https://quake.360.net) (cert)
- [Hunter](https://hunter.qianxin.com) (cert)
- [Netlas](https://netlas.io) (cert/domain, Spyse successor)
- [Criminal IP](https://www.criminalip.io) (IP/domain)
- Live vendor range filtering ([Fastly](https://api.fastly.com/public-ip-list) / [Gcore](https://api.gcore.com/cdn/public-net-list) official JSONs, CF ips-v4)
- Netblock sweep + per-/24 sampling (Host/SNI header probes over small ASN ranges)

### HTTP behavior analysis series
- Server response-header differences (CDN identifier vs real server)
- Response-header leaks (X-Real-IP / X-Backend-Server / X-Upstream-Addr)
- CORS header analysis
- CSP header analysis
- Multi-port scan (24 common ports)
- SSH / FTP service probing
- WebSocket probing

### Advanced techniques series
- Favicon mmh3 hash reverse lookup
- Site fingerprint matching (title / body hash / unique keywords)
- Email header tracing (triggered via register / password reset)
- Source code audit (phpinfo / .env / API addresses in JS)
- Google Analytics / AdSense ID correlation
- Same-organization domain correlation (WHOIS reverse lookup)
- /24 neighbor scan
- CDN-specific bypass (12 dedicated CDN methods + generic fallback)

### P4 deep-digging series (exhaust every means)
- Web Archive timeline archaeology (historical snapshot resource-reference analysis)
- Deep source & config audit (40+ sensitive path probes, IP extraction from JS/HTML, WebSocket addresses)
- Passive intel aggregation ([DNSDumpster](https://dnsdumpster.com) / [AlienVault OTX](https://otx.alienvault.com) / [Mnemonic pDNS](https://api.mnemonic.no) / [Pulsedive](https://pulsedive.com) / [BGP Toolkit](https://bgp.he.net) / [URLScan.io](https://urlscan.io) / [Netcraft](https://netcraft.com) / [BuiltWith](https://builtwith.com))
- Cloud-vendor metadata probing (AWS / Azure / GCP / Tencent Cloud / Alibaba Cloud internal-domain stitching; [AWS ip-ranges](https://ip-ranges.amazonaws.com/ip-ranges.json), [Azure service tags](https://www.microsoft.com/en-us/download/details.aspx?id=56519), GCP netblocks)
- WAF penetration (HTTP method bypass, path obfuscation, Host header injection, X-Forwarded-For spoofing, large-request-body bypass)
- Time-dimension attacks (SSL cert renewal window, CDN config change monitoring, new subdomain monitoring)
- Social-assisted intel (GitHub/GitLab code search, Pastebin leaks, search engine caches, security reports)
- Network topology inference (traceroute / MTR analysis, TCP fingerprint comparison, geographic-difference exploitation)
- Server-side callback (avatar-by-URL, RSS import, webhooks, link unfurl, XML-RPC pingback -> controlled listener leaks origin IP)
- Same-CDN distribution callback ([cdn-proxy](https://github.com/RyanJarv/cdn-proxy)) - defeats origins IP-allowlisted to the CDN's shared range by routing via your own same-vendor distribution

### Auxiliary verification series
- WHOIS lookup
- [ICP filing](https://beian.miit.gov.cn) lookup
- IP geolocation / ISP lookup ([ipinfo.io](https://ipinfo.io), [ipchaxun](https://ipchaxun.com))
- IP reverse domain-binding history (ipchaxun, [HackerTarget reversedns](https://api.hackertarget.com))
- CDN ASN exclusion + Cloudflare official [IP-range check](https://www.cloudflare.com/ips-v4)
- PTR record analysis (vendor-named = CDN edge)

---

## Verification mechanism

Finding a candidate IP isn't the end. FUCK-CDN has a complete verification pipeline:

```
Candidate IP
  │
  ├─ V-0: Does the IP's ASN belong to a CDN? (pre-filter, instant exclusion;
  │       exact CF-range check via cloudflare.com/ips-v4)
  │
  ├─ V-1: Does the SSL cert serial match the CDN's?
  │       └─ Is the default cert for a different domain? (multi-vhost origin trait)
  │
  ├─ V-2: Does direct connect show nginx/apache Server header or a CDN identifier?
  │       └─ Body diff: identical response via --resolve = strong same-backend proof
  │
  ├─ V-3: PTR record vendor-named or ISP/self-named? Does IP reverse lookup
  │       show binding records for the target domain?
  │
  └─ V-4: Are SSH/FTP ports open? (CDN nodes don't run these)
         │
         ▼
    Evidence grade: S(decisive) / A(strong) / B(supporting) / C(weak) / X(excluded)
         │
         ▼
    Confidence: Confirmed(95%+) / Highly likely(80-95%) / Probable(60-80%) / Guess(<60%)
         │
         ▼
    Markdown report written to <target>-report.md:
      ## Verdict
      - Real IP:    x.x.x.x
      - Confidence: Confirmed (95%+)
```

---

## Cross-platform

Automatically detects the runtime environment and adapts:

| | Windows | Linux / macOS |
|---|:---:|:---:|
| DNS query | `nslookup` | `nslookup` / `dig` / `host` |
| HTTP request | `curl` (Git Bash) | `curl` |
| SSL certificate | `openssl` (Git Bash) | `openssl` |
| WHOIS | web fetch / search substitute | `whois` |
| Python | `python` | `python3` |
| Temp files | `$env:TEMP` | `/tmp` |

---

## Real-world screenshots


### Case 1

<img width="821" height="1172" alt="2" src="https://github.com/user-attachments/assets/9f263809-f0c9-4654-8ef5-664f75fd000d" />
<img width="817" height="1164" alt="3" src="https://github.com/user-attachments/assets/1a74c9ba-f8af-4b56-b7e0-d373bdb98fb9" />


---

---

## Disclaimer

This tool is intended only for **authorized security testing**, **security education**, **CTF competitions**, and other lawful scenarios. Users must ensure they have explicit authorization from the owner of the target system. All legal liability arising from use of this tool is borne by the user.

---


## Contact

Author: 0xShe · WeChat Official Account: 安全社 · Website: sbbbb.cn
