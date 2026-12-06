---
name: fuck-cdn
description: "Find a website's real origin IP behind any CDN. Given a target domain, exhaust prioritized OSINT methods, build an evidence chain, and output a verdict. FUCK-CDN：绕过CDN查询网站真实源站IP。支持 Shodan/FOFA/Censys API Key（环境变量注入），跨平台，兼容任何支持 SKILL.md 的 agent。"
---

# FUCK-CDN — 穷尽一切手段，扒光 CDN 的底裤，找到真实 IP

## 调用方式

用户输入目标域名即启动：`example.com` 或 `sub.example.com`。兼容任何支持 SKILL.md 的 agent（Claude Code / Devin / Cursor / 其他）。

**输入预处理**（先把用户输入归一化成 `<target>` / `<root_domain>`）：

- 输入是 URL（`https://example.com/path?x=1`）→ 取 hostname 作为 `<target>`
- 输入是裸 IP → 没有域名可查，直接跳验证阶段做 IP 画像（ASN/PTR/反查）
- 输入是 `www.example.com` → `<target>` 保留原样，`<root_domain>` = `example.com`
- `<root_domain>` = eTLD+1 可注册域：一般取最后两段；遇到 `co.uk` / `com.cn` / `com.tw` / `co.jp` 等公共后缀取最后三段（不确定时查 Public Suffix List）

**变量约定**（下文所有命令中的占位符）：

| 占位符 | 含义 |
|---|---|
| `<target>` | 用户输入的目标域名（可能是子域名） |
| `<root_domain>` | 可注册根域（eTLD+1），用于历史 DNS / 证书 / WHOIS 查询 |
| `<candidate_ip>` | 当前待验证的候选源站 IP |
| `<cdn_node_ip>` | 目标域名正常解析出的 CDN 边缘节点 IP（作对照基线） |

其他尖括号占位符（`<page_title>`、`<cert_sha256>`、`<asn>`、`<root_domain_no_tld>`
= 去 TLD 的域名主体、`<your_listener>` 等）由前文对应步骤产出后填入。

## 工具能力约定（Agent 无关）

本技能不绑定特定工具名。把下列能力映射到当前 agent 的等价工具即可：

| 本技能写法 | 能力 | Claude Code | Devin | 无对应工具时 |
|---|---|---|---|---|
| `Fetch <url>` | 抓取网页并提取信息 | WebFetch | webfetch | `curl` 抓取后人工/正则提取 |
| `Search <query>` | 搜索引擎查询 | WebSearch | web_search | `curl` 查搜索引擎或跳过 |
| Shell 命令块 | 执行系统命令 | Bash / PowerShell | exec | 任意终端 |
| Browser | 真实浏览器渲染（抗 JS 挑战） | playwright-mcp 等 | playwright-mcp | 任何浏览器自动化 MCP/工具 |

下文所有 `Fetch:` / `Search:` 伪指令均指这两种能力。

**抓取被挡时的回退**：`Fetch`/`Search` 遇到 403 / Cloudflare 挑战页（"Just a moment"）/
JS 渲染的空页时，换真实浏览器自动化（Playwright MCP 等）重试一次；部分站点（如
whatsmydns、search.censys.io、hunter.qianxin.com）对非浏览器访问直接 403，属正常 WAF
行为而非服务不可用。浏览器也拿不到时标记该源失败并继续 - 不阻塞流程。

---

## API Key 配置

所有 Key 通过**环境变量**注入，或在对话中临时告知。**未设置的 Key 跳过对应模块**，不报错。Key 越多精度越高。

```bash
# 按需在环境中设置，只配置有的平台即可
export SHODAN_API_KEY=""
export FOFA_EMAIL=""
export FOFA_API_KEY=""
export CENSYS_API_ID=""        # Legacy v2（2026-09 关停）
export CENSYS_API_SECRET=""    # Legacy v2
export CENSYS_PAT=""           # Platform API v3（推荐）
export SECURITYTRAILS_KEY=""
export ZOOMEYE_API_KEY=""
export QUAKE_API_KEY=""
export HUNTER_API_KEY=""
export VIRUSTOTAL_KEY=""
export NETLAS_API_KEY=""        # app.netlas.io 注册免费给 key
export CRIMINALIP_KEY=""        # criminalip.io 免费会员额度极少，实质付费
export CTLOGS_API_KEY=""        # ctlogs.dev 可选；匿名也可用，Key 提升配额/分页
```

检测某个 Key 是否可用：`[ -n "$SHODAN_API_KEY" ]`（Windows PowerShell：`$env:SHODAN_API_KEY`）。

**Key 安全红线**：绝不写入 skill 文件、不提交 git、不在输出中回显完整值。用户在对话中提供 Key（如"我的 Shodan key 是 xxx"）时，仅在当次会话内存中使用。

---

## 跨平台适配规则

**工具预检**（开始前跑一次，后面按结果选命令）：

```bash
for t in nslookup dig host whois curl openssl python3 python; do
  command -v $t >/dev/null 2>&1 && echo "[+] $t" || echo "[-] $t"
done
# mmh3 是 Python 模块不是命令，单独检测
python3 -c "import mmh3" 2>/dev/null && echo "[+] mmh3(py)" || echo "[-] mmh3(py)"
```

开始执行前先检测当前平台：

```
if platform == win32:
    shell = PowerShell       # 走系统 shell（exec/terminal 工具）
    nslookup 可用，dig 通常不可用
    openssl/curl 通过 Git Bash 执行（Git for Windows 自带）
    python 命令用 python 而非 python3
    临时文件路径用 $env:TEMP 而非 /tmp
else:
    shell = Bash
    dig/host/whois 可能可用
    openssl/curl 直接使用
    python 命令用 python3
    临时文件路径用 /tmp
```

**原则**：
- `nslookup` 跨平台可用，优先使用；`-timeout`/`-retry` 参数 BusyBox/部分 BSD 不支持，失败则去掉
- `curl` / `openssl` 统一走 shell（Windows 上 Git Bash 自带）
- `dig` / `host` / `whois` 仅 Linux/macOS 可用，Windows 上用 `nslookup` 或 Fetch 能力替代
- Python 脚本中 Windows 用 `python`，Linux 用 `python3`
- `grep -oP`（Perl 正则）仅 GNU grep；macOS 用 `perl -nle` 或 `ggrep` 替代
- `timeout` 命令 macOS 默认没有（装 coreutils 得 `gtimeout`），Windows Git Bash 有
- `openssl x509 -ext` 需要 OpenSSL 3.x；旧版（1.1.1）改用 `openssl x509 -text | grep -A1 "Subject Alternative Name"`

---

## 核心原则

1. **最小 Token 优先**：按优先级执行，P0 方法命中即进入验证，未命中再升级到 P1、P2、P3
2. **早停机制**：当 P0/P1 阶段已有 2+ 独立来源交叉确认同一 IP，直接进入验证阶段，不必穷尽所有 P2/P3 方法
3. **晚停兜底**：如果到 P2 仍无候选 IP，才执行全部 P3 高级方法
4. **死磕到底**：如果 P0-P3 + CDN 特定绕过 + 通用绕过全部失败，进入 P4 深度挖掘——穷尽一切非常规手段，不留死角
5. **证据分级**：每条发现标注强度（决定性 / 强佐证 / 弱线索 / 已排除）
6. **误判排除**：每个候选 IP 必须通过验证流程，排除 CDN/WAF/废弃服务器
7. **并行执行**：同一优先级内的独立步骤并行调用，节省 Token 和时间

---

## 优先级分层

| 优先级 | 方法类别 | Token 成本 | 命中率 | 说明 |
|---|---|---|---|---|
| **P0** | 快速低成本 | 极低 | 高 | DNS 记录泄露、SPF/MX、历史 DNS 回溯 |
| **P1** | 中等成本 | 中 | 中高 | SSL 证书比对、子域名枚举、HTTP 行为分析 |
| **P2** | 较高成本 | 较高 | 中 | 空间搜索引擎、Favicon/Body Hash、全端口扫描 |
| **P3** | 高成本/手动 | 高 | 低 | 邮件触发、源码审计、同组织关联、CDN 特定绕过 |
| **P4** | 深度挖掘 | 极高 | 不定 | 穷尽一切非常规手段：时间线考古、被动流量分析、云厂商元数据、WAF 绕过、社工辅助等 |

**执行策略**：P0 全部执行 → 有候选则验证 → 无候选执行 P1 → 有候选则验证 → 无候选执行 P2 → ... → P3

---

## P0：快速命中（必须全部执行）

所有 P0 步骤并行执行，总成本极低。

### P0-1：SPF/MX/TXT 记录直接泄露

```bash
# 这些记录经常直接包含源站 IP
nslookup -type=TXT <root_domain>          # 看 SPF: v=spf1 ip4:x.x.x.x
nslookup -type=MX <root_domain>           # 邮件服务器可能就是源站
nslookup -type=TXT _dmarc.<root_domain>   # DMARC 报告地址
nslookup -type=TXT _spf.<root_domain>     # SPF 子记录
```

**解析 SPF**：如果 TXT 记录包含 `v=spf1 ip4:1.2.3.4` 或 `v=spf1 include:... ip4:1.2.3.4`，这个 IP 极可能是源站。

**解析 MX**：MX 记录指向的主机名再做 A 记录解析，如果不是第三方邮件服务（Gmail/QQ 企业邮/阿里企业邮），则可能是源站自建邮件。

### P0-2：IPv6 记录

```bash
nslookup -type=AAAA <target>
nslookup -type=AAAA <root_domain>
```

很多站只给 IPv4 接了 CDN，IPv6 AAAA 记录直接指向源站。

### P0-3：历史 DNS 回溯（最高命中率方法）

**并行查询以下平台**：

```
# Fetch: https://ipchaxun.com/<target>/
  → prompt: "提取所有历史 IP 地址及日期范围，重点关注最早的记录"

# Fetch: https://ipchaxun.com/<root_domain>/
  → prompt: "提取所有历史 IP 地址及日期范围，重点关注最早的记录"

# Fetch: https://site.ip138.com/<root_domain>/
  → prompt: "提取所有绑定过的域名和 IP 地址及日期"

# Fetch: https://viewdns.info/iphistory/?domain=<root_domain>
  → prompt: "提取 IP history 表中的所有历史 IP 和日期"

# Fetch: https://rapiddns.io/subdomain/<root_domain>
  → prompt: "提取子域名及其 A 记录 IP，标注非 CDN 的 IP"

# 免 Key API - HackerTarget hostsearch（限 ~100 次/天/IP），直接返回
# subdomain,ip CSV：
curl -s -m 10 "https://api.hackertarget.com/hostsearch/?q=<root_domain>"
# 输出格式: <subdomain>,<ip> 每行一条 → 筛非 CDN IP
```

**关键分析**：
- 找**最早的** A 记录 IP — 通常是 CDN 接入前的源站
- 找 CDN 启用的时间拐点 — 拐点前后 IP 数量从 1-2 个暴增到 10+ 个
- 长期稳定的 1-2 个 IP = 可能是源站；大量频繁变化的 IP = CDN 节点

### P0-4：基础 DNS + CDN 识别（画像用，同步进行）

```bash
nslookup <target>             # CNAME 链 → 识别 CDN 类型
nslookup <root_domain>        # 根域是否也走 CDN
# 逐条核对根域的每个 A/AAAA：配置粗糙时 apex 挂多条 A，
# 其中非 CDN 段的那条往往就是源站（round-robin 泄露，CF-Hero 技巧）
nslookup -type=NS <root_domain>  # DNS 托管商
nslookup -type=SOA <root_domain> # 权威 DNS
```

CDN CNAME 指纹表：

| CNAME 关键字 | CDN |
|---|---|
| `cloudflare` | Cloudflare |
| `eo.dnse5.com` / `edgeone` | 腾讯 EdgeOne |
| `cdn.dnsv1.com` | 腾讯云 CDN |
| `kunlun` / `tbcache` / `alikunlun` / `cdngslb` | 阿里云 CDN/DCDN |
| `cdnhwc` / `huaweicloud` | 华为云 CDN |
| `cloudfront.net` | AWS CloudFront |
| `azureedge.net` / `azurefd.net` | Azure CDN/Front Door |
| `fastly.net` / `fastlylb.net` | Fastly |
| `akamai` / `akamaiedge` / `akadns` | Akamai |
| `cdn77.org` | CDN77 |
| `kxcdn.com` / `keycdn` | KeyCDN |
| `stackpathdns` / `highwinds` / `hwcdn` | StackPath |
| `vercel-dns.com` | Vercel |
| `netlify` | Netlify |
| `incapdns.net` / `impervadns` | Imperva/Incapsula |
| `sucuri.net` | Sucuri WAF |
| `baidustatic` / `bdydns` / `bcebos` | 百度云 CDN |
| `wscloudcdn` / `ourwebpic` / `wswebpic` | 网宿 CDN |
| `lxdns.com` / `chinacache` | 蓝汛 CDN |
| `ccgslb.com` | 联通 CDN |
| `bsclink` / `bsgslb` | 白山云 CDN |
| `jiashule.com` / `jiasule` | 知道创宇加速乐 |
| `yundunddos` / `yundun` | 云盾 |
| `nscloudwaf` | 创宇盾 |
| `365cyd` | 365 CDN |
| `anquanbao` | 安全宝 |
| `doyocdn` | DoYo CDN |

同时通过 HTTP 响应头确认：

```bash
curl -sI -m 10 https://<target> -A "Mozilla/5.0"
```

响应头指纹表：

| 响应头 | CDN |
|---|---|
| `Server: cloudflare` + `CF-RAY` | Cloudflare |
| `Server: TencentEdgeOne` + `EO-LOG-UUID` | 腾讯 EdgeOne |
| `Server: Tengine` / `EagleId` / `Via: cache*.cn` | 阿里云 CDN |
| `X-Cache-Lookup` + `Server: JSP3/2.0.14` | 腾讯云 CDN |
| `Via: *.cloudfront.net` / `X-Amz-Cf-*` | AWS CloudFront |
| `X-Azure-Ref` / `X-MSEdge-Ref` | Azure CDN/Front Door |
| `X-Fastly-Request-ID` / `Fastly-Debug-*` | Fastly |
| `X-Akamai-*` / `X-True-Cache-Key` | Akamai |
| `X-CDN: Incapsula` / `X-Iinfo` | Imperva |
| `X-Sucuri-*` | Sucuri |
| `Powered-By-ChinaCache` | 蓝汛 |
| `X-Ws-Request-Id` | 网宿 |
| `Server: yunjiasu` / `X-Jiasule-*` | 加速乐 |
| `X-Via: *.hwcdn.net` | StackPath/Highwinds |
| `X-HW-*` | 华为云 CDN |

**同时注意泄露头**（有的 CDN/反代配置不当会直接暴露源站）：
- `X-Real-IP` / `X-Forwarded-For`（可能是源站 IP 而非客户端 IP）
- `X-Origin-IP` / `X-Backend-Server` / `X-Backend-Host`
- `X-Upstream-Addr` / `X-Served-By`
- `Via`（某些格式会包含源站地址）

### P0 结果判断

如果 P0 产出了候选 IP → 跳转到**验证阶段**
如果无候选 IP → 继续 P1

---

## P1：证书与行为分析

### P1-1：SSL 证书指纹提取

通过 shell 执行（跨平台）：

```bash
# 提取完整证书信息
echo | openssl s_client -connect <target>:443 -servername <target> 2>/dev/null | \
  openssl x509 -noout -subject -issuer -serial -dates -ext subjectAltName 2>/dev/null

# SHA256 指纹（用于空间搜索引擎）
echo | openssl s_client -connect <target>:443 -servername <target> 2>/dev/null | \
  openssl x509 -outform DER 2>/dev/null | openssl dgst -sha256
```

记录：**Serial Number**（验证阶段的核心比对字段）、Subject CN、SHA256、SAN 列表。

### P1-2：证书透明度日志

优先使用 [ctlogs.dev](https://ctlogs.dev/)：它聚合全部公开 CT 日志，匿名查询免费
（约 200 次/天），可选 `CTLOGS_API_KEY` 提升配额；失败再回退 crt.sh → certspotter。

```bash
# ctlogs.dev（主源）：/v1/hosts 返回去重后的主机名；/v1/subdomains 返回证书行（含 issuer/serial）
CTLOGS_HEADERS=()
[ -n "$CTLOGS_API_KEY" ] && CTLOGS_HEADERS=(-H "Authorization: Bearer $CTLOGS_API_KEY")

rm -f /tmp/ct_hosts.json /tmp/ct_hosts_history.json /tmp/ct_subdomains.json /tmp/ct.json /tmp/ct_issuer_hints.txt
ctlogs_ok=0
curl -sf -m 15 "${CTLOGS_HEADERS[@]}" \
  "https://api.ctlogs.dev/v1/hosts/<root_domain>" \
  -o /tmp/ct_hosts.json 2>/dev/null && ctlogs_ok=1
curl -sf -m 15 "${CTLOGS_HEADERS[@]}" \
  "https://api.ctlogs.dev/v1/subdomains/<root_domain>" \
  -o /tmp/ct_subdomains.json 2>/dev/null && ctlogs_ok=1
# 可选深度历史（Pro Lite/Pro Key 才可用；免费 Key/匿名会 403，静默跳过）
[ -n "$CTLOGS_API_KEY" ] && \
  curl -sf -m 15 "${CTLOGS_HEADERS[@]}" \
    "https://api.ctlogs.dev/v1/hosts-history/<root_domain>" \
    -o /tmp/ct_hosts_history.json 2>/dev/null

# ctlogs.dev 不可用时回退 crt.sh / certspotter
if [ "$ctlogs_ok" -eq 0 ]; then
  curl -sf -m 15 "https://crt.sh/?q=%25.<root_domain>&output=json" \
    -o /tmp/ct.json 2>/dev/null || \
  curl -sf -m 15 "https://api.certspotter.com/v1/issuances?domain=<root_domain>&include_subdomains=true&expand=dns_names" \
    -o /tmp/ct.json 2>/dev/null
fi

python3 - <<'PY' 2>/dev/null
import json
seen, issuer_hints = set(), []

def add_name(name):
    name = (name or '').strip().lower().lstrip('*.')
    if name:
        seen.add(name)

def load(path):
    try:
        with open(path) as f:
            return json.load(f)
    except Exception:
        return None

for path in ('/tmp/ct_hosts.json', '/tmp/ct_hosts_history.json', '/tmp/ct_subdomains.json', '/tmp/ct.json'):
    data = load(path)
    if isinstance(data, dict):
        # ctlogs.dev /v1/hosts: {"hosts":[{"host":"a.example.com",...}]}
        for e in data.get('hosts', []):
            add_name(e.get('host'))
        # ctlogs.dev /v1/subdomains: {"rows":[{"match":"...","matches":[...],"issuer":"...","serial_hex":"..."}]}
        for e in data.get('rows', []):
            add_name(e.get('match'))
            for name in e.get('matches', []):
                add_name(name)
            issuer = e.get('issuer', '')
            if issuer:
                issuer_hints.append(f"{e.get('match', '')}: {issuer} serial={e.get('serial_hex', '')}")
    elif isinstance(data, list):
        # crt.sh / certspotter fallback
        for e in data:
            names = e.get('name_value', '').split('\n') if 'name_value' in e else e.get('dns_names', [])
            for name in names:
                add_name(name)
            issuer = e.get('issuer_name') or e.get('issuer') or ''
            serial = e.get('serial_number') or e.get('serial_hex') or ''
            if issuer:
                issuer_hints.append(f"{e.get('common_name', '')}: {issuer} serial={serial}")

for name in sorted(seen):
    print(name)
if issuer_hints:
    with open('/tmp/ct_issuer_hints.txt', 'w') as f:
        f.write('# CT issuer hints\n')
        f.write('\n'.join(issuer_hints[:80]) + '\n')
PY
# issuer/serial 线索另存 /tmp/ct_issuer_hints.txt，配合下方 SAN 挖掘人工判读
```

从 CT 日志发现的子域名，逐个做 DNS 查询，找非 CDN 的。大域名若响应 `has_next=true`，用 `?after=<next_cursor>` 继续翻页；匿名最多 10 页，Key 可翻得更深，但命中高价值子域后即停。

**SAN 挖掘**：除了主机名列表，还要检查证书的 SAN 字段和签发者：

- 源站自签发的证书（Let's Encrypt 等）SAN 常直接包含 `origin.`、`direct.`、`backend.`、`real.` 这类直连主机名 - 而 CDN 签发的证书一般只含 `*.domain` 通配
- 签发者特征：`Cloudflare Origin Certificate` / `Cloudflare Inc ECC CA-3` = CF Origin CA 证书，只会部署在源站上 - 在 ctlogs.dev/crt.sh 搜到这个签发者 + 域名，说明存在源站侧证书
- 反之 `Google Trust Services`（CF）、`Let's Encrypt` 经 CDN 代签的证书在边缘也持有，不能区分

### P1-3：高优先级子域名枚举

```bash
# 解析器选择：优先系统默认 DNS，其次公共 DNS
# （国内网络 8.8.8.8 不可达，备用 223.5.5.5 阿里 / 114.114.114.114 / 1.1.1.1）
RESOLVER=""   # 空 = 用系统默认解析器
for r in 223.5.5.5 114.114.114.114 1.1.1.1 8.8.8.8; do
  nslookup -timeout=2 -retry=1 "www.baidu.com" "$r" >/dev/null 2>&1 && RESOLVER="$r" && break
done
echo "using resolver: ${RESOLVER:-system-default}"

# 通配符检测：随机子域名能解析 = *.domain 通配，枚举无意义
# 注意判据用 "Name:"（答案段）而非 "Address"（服务器段总含解析器 IP，恒真）
RAND_SUB="nonexistent-$RANDOM$RANDOM.<root_domain>"
if nslookup "$RAND_SUB" $RESOLVER 2>&1 | grep -q "^Name:"; then
  echo "WILDCARD DNS detected - skip enumeration"
fi

# 这些子域名最可能直接暴露源站 IP
for sub in mail mx smtp pop imap webmail \
           ftp sftp ssh vpn \
           origin direct real backend internal src \
           api api2 gateway \
           admin panel cpanel whm \
           dev test staging beta uat \
           db mysql redis \
           monitor grafana zabbix \
           git gitlab jenkins ci \
           oa erp crm \
           old bak backup \
           m wap h5 app \
           pay cdn static img; do
  full="$sub.<root_domain>"
  result=$(nslookup "$full" $RESOLVER 2>&1)

  # 判断是否绕过了 CDN
  # 判据同上：必须出现答案段 "Name:"，否则 NXDOMAIN 也会被误判为 POTENTIAL
  if echo "$result" | grep -q "^Name:" && \
     ! echo "$result" | grep -qi "cdn\|cloudflare\|dnse5\|edgeone\|akamai\|fastly\|cloudfront\|kunlun\|tbcache\|azureedge\|incapd\|sucuri\|hwcdn\|wscloud\|lxdns"; then
    echo "[POTENTIAL] $full"
    echo "$result" | tail -5
  fi
done
```

**注意通配符**：如果所有子域名都解析到相同 CDN CNAME，说明是通配符记录 `*.domain`。此时子域名枚举方法失效，跳过。

**注意 IP 归属**：子域名直接解析出 A 记录 IP（无 CDN CNAME）也可能仍是 CDN 的 Anycast/共享 IP。所有候选 IP 先过验证阶段的 ASN 排除（V-0）再判定。

### P1-4：CDN 节点行为基线

从 DNS 解析出的 IP 中任选一个，建立 CDN 节点的"指纹"：

```bash
CDN_IP="<dns_resolved_ip>"

# 三个测试
curl -sI -m 5 -k https://$CDN_IP                                          # 直连无 Host
curl -sI -m 5 http://$CDN_IP                                              # HTTP 直连
curl -sI -m 5 -k --resolve <target>:443:$CDN_IP https://<target>          # 带 Host
```

记录 CDN 节点的响应模式（如 EdgeOne 返回 `418`+`TencentEdgeOne`，Cloudflare 返回默认页等），后续用来区分源站。

### P1 结果判断

如果子域名枚举发现了非 CDN 的 IP → 跳转**验证阶段**
如果有历史 DNS 候选但还没验证 → 跳转**验证阶段**
如果仍无候选 → 继续 P2

---

## P2：深度搜索

### P2-1：空间搜索引擎 — 证书搜索

这是最强力的方法之一：在全网扫描数据库中搜索持有同一 SSL 证书的所有 IP。

#### Shodan（需要 SHODAN_API_KEY）

```bash
# 按证书 CN 搜索
curl -s "https://api.shodan.io/shodan/host/search?key=${SHODAN_API_KEY}&query=ssl.cert.subject.CN:%22<root_domain>%22"

# 按 HTTP 标题搜索
curl -s "https://api.shodan.io/shodan/host/search?key=${SHODAN_API_KEY}&query=http.title:%22<page_title>%22"

# 按 favicon hash 搜索
curl -s "https://api.shodan.io/shodan/host/search?key=${SHODAN_API_KEY}&query=http.favicon.hash:<favicon_murmur3>"

# 验证候选 IP 详情
curl -s "https://api.shodan.io/shodan/host/<candidate_ip>?key=${SHODAN_API_KEY}"
```

#### FOFA（需要 FOFA_EMAIL + FOFA_API_KEY）

```bash
# 按证书搜索
Q=$(echo -n 'cert="<root_domain>"' | base64)
curl -s "https://fofa.info/api/v1/search/all?email=${FOFA_EMAIL}&key=${FOFA_API_KEY}&qbase64=${Q}&size=100&fields=ip,port,title,server,domain"

# 按 favicon mmh3 hash 搜索
Q=$(echo -n 'icon_hash="<mmh3_hash>"' | base64)
curl -s "https://fofa.info/api/v1/search/all?email=${FOFA_EMAIL}&key=${FOFA_API_KEY}&qbase64=${Q}&size=100&fields=ip,port,title,server,domain"

# 按 body 关键字搜索
Q=$(echo -n 'body="<unique_keyword>"' | base64)
curl -s "https://fofa.info/api/v1/search/all?email=${FOFA_EMAIL}&key=${FOFA_API_KEY}&qbase64=${Q}&size=100&fields=ip,port,title,server,domain"

# 按标题搜索
Q=$(echo -n 'title="<page_title>"' | base64)
curl -s "https://fofa.info/api/v1/search/all?email=${FOFA_EMAIL}&key=${FOFA_API_KEY}&qbase64=${Q}&size=100&fields=ip,port,title,server,domain"
```

#### Censys（Legacy: CENSYS_API_ID + CENSYS_API_SECRET；Platform: CENSYS_PAT）

Legacy Search API v2 将于 2026-09 关停，优先用 Platform API v3（PAT 鉴权 + CenQL）：

```bash
# Platform API v3（推荐）- Authorization: Bearer <Personal Access Token>
curl -s -X POST "https://api.platform.censys.io/v3/global/search/query" \
  -H "Authorization: Bearer ${CENSYS_PAT}" \
  -H "Content-Type: application/json" \
  -d '{"query":"host.services.tls.certificates.leaf_data.subject.common_name: <root_domain>","page_size":50}'

# Legacy API v2（2026-09 前仍可用，需 ID+SECRET）
curl -s -u "${CENSYS_API_ID}:${CENSYS_API_SECRET}" \
  "https://search.censys.io/api/v2/hosts/search?q=services.tls.certificates.leaf_data.subject.common_name%3A<root_domain>&per_page=50"

curl -s -u "${CENSYS_API_ID}:${CENSYS_API_SECRET}" \
  "https://search.censys.io/api/v2/hosts/search?q=services.tls.certificates.leaf_data.fingerprint_sha256%3A<cert_sha256>&per_page=50"
```

#### ZoomEye（需要 ZOOMEYE_API_KEY）

```bash
curl -s -H "API-KEY: ${ZOOMEYE_API_KEY}" \
  "https://api.zoomeye.org/host/search?query=ssl.cert.subject.cn%3A<root_domain>&page=1"
```

#### 360 Quake（需要 QUAKE_API_KEY）

```bash
curl -s -X POST "https://quake.360.net/api/v3/search/quake_service" \
  -H "X-QuakeToken: ${QUAKE_API_KEY}" \
  -H "Content-Type: application/json" \
  -d '{"query":"cert:\"<root_domain>\"","start":0,"size":50}'
```

#### 鹰图 Hunter（需要 HUNTER_API_KEY）

```bash
# Hunter 要求 base64url 编码（标准 base64 的 +/ 字符会截断 query）
Q=$(echo -n 'cert.subject.cn="<root_domain>"' | base64 | tr '+/' '-_')
curl -s "https://hunter.qianxin.com/openApi/search?api-key=${HUNTER_API_KEY}&search=${Q}&page=1&page_size=100"
```

#### SecurityTrails（需要 SECURITYTRAILS_KEY）

```bash
curl -s "https://api.securitytrails.com/v1/history/<root_domain>/dns/a" \
  -H "APIKEY: ${SECURITYTRAILS_KEY}"
```

#### VirusTotal（需要 VIRUSTOTAL_KEY）

```bash
curl -s "https://www.virustotal.com/api/v3/domains/<root_domain>/resolutions" \
  -H "x-apikey: ${VIRUSTOTAL_KEY}"
```

#### Netlas（NETLAS_API_KEY；Spyse 后继，部分接口匿名可用）

```bash
# whois 系接口实测匿名可用（无需 key）：
curl -s "https://app.netlas.io/api/whois_ip/?q=<candidate_ip>"
# 搜索系接口需要 key（注册免费给）：
curl -s "https://app.netlas.io/api/responses/?q=cert.subject.common_name:<root_domain>" \
  -H "X-Api-Key: ${NETLAS_API_KEY}"
```

#### Criminal IP（需要 CRIMINALIP_KEY，AI 驱动 IP 搜索引擎；免费会员仅个位数 credit，实质付费）

```bash
curl -s "https://api.criminalip.io/v1/asset/ip/report?ip=<candidate_ip>" \
  -H "x-api-key: ${CRIMINALIP_KEY}"
# domain search: https://api.criminalip.io/v1/domain/reports?query=<root_domain>
```

#### 无 Key 时替代方案

```
# Search: site:shodan.io "<root_domain>"
# Search: site:search.censys.io "<root_domain>"
# Search: fofa.info "<root_domain>" cert
# Fetch: https://www.shodan.io/search?query=ssl.cert.subject.CN%3A<root_domain>

# LeakIX - 免 Key 暴露面搜索（对源站特别有效：索引非标端口上的暴露服务，
# 源站的 :8080/SSH/随机端口服务即使 443 走 CDN 也会被收录）
# Fetch: https://leakix.net/domain/<root_domain>
  → prompt: "提取所有 IP 地址及其开放端口/服务，标注非 CDN 的 IP"
# Search: site:leakix.net "<root_domain>"
```

### P2-2：Favicon Hash 计算

```bash
# 下载 favicon
curl -sL -m 10 -o /tmp/fav.ico "https://<target>/favicon.ico" \
  -A "Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36"

# 计算 hash（跨平台 Python）
python -c "
import hashlib,base64,struct,sys
try:
    with open('/tmp/fav.ico','rb') as f: data=f.read()
    if len(data)<100: print('WARN: too small, likely error page'); sys.exit(1)
    b64=base64.encodebytes(data)
    # mmh3 hash (FOFA/Shodan)
    try:
        import mmh3
        print(f'FOFA: icon_hash=\"{mmh3.hash(b64)}\"')
    except ImportError:
        print('mmh3 not installed, try: pip install mmh3')
    print(f'MD5: {hashlib.md5(data).hexdigest()}')
    print(f'SHA256: {hashlib.sha256(data).hexdigest()}')
except Exception as e: print(f'Error: {e}')
"
```

### P2-3：多端口扫描

```bash
CANDIDATE="<candidate_ip>"
for port in 80 81 443 2052 2053 2082 2083 2086 2087 2095 2096 \
            3000 4443 5000 8000 8001 8008 8080 8081 8443 8880 8888 9000 9090 9443; do
  r=$(curl -sI -m 2 -k https://$CANDIDATE:$port 2>&1 | head -1)
  [ -n "$r" ] && ! echo "$r"|grep -q "curl:" && echo "HTTPS:$port $r"
  r=$(curl -sI -m 2 http://$CANDIDATE:$port 2>&1 | head -1)
  [ -n "$r" ] && ! echo "$r"|grep -q "curl:" && echo "HTTP:$port  $r"
done
```

### P2-4：IP 反查确认

对每个候选 IP：

```
# Fetch: https://ipchaxun.com/<candidate_ip>/
  → prompt: "提取该IP的归属地、运营商、以及绑定过的所有域名列表"

# Fetch: https://site.ip138.com/<candidate_ip>/
  → prompt: "提取该IP绑定过的所有域名及时间"
```

### P2-5：网站特征指纹搜索

```bash
# 获取页面源码，提取唯一特征
PAGE=$(curl -s -m 10 https://<target> -A "Mozilla/5.0")

# 提取 title
echo "$PAGE" | grep -oiE '<title>[^<]+</title>'

# 查找页面中硬编码的 IP
echo "$PAGE" | grep -oE '([0-9]{1,3}\.){3}[0-9]{1,3}'

# 查找 JS/CSS 资源路径（可能指向非 CDN 源）
echo "$PAGE" | grep -oE '(src|href)="https?://[^"]*"'

# 查找唯一关键字（版权声明、特殊 ID 等）
echo "$PAGE" | grep -oiE '(copyright|powered by|generator)[^<]*'
```

### P2-6：ASN / 网段反查（最强缩小范围法）

思路：目标换过 IP 但通常没换"家" - 历史 IP 或同组织域名解析出的 IP 所在的 ASN/网段，大概率仍包含现在的源站。

```bash
# 1. 由历史 IP 找组织 ASN
curl -s "https://ipinfo.io/<historical_ip>/json" | grep -E '"(org|asn)"'
# whois <historical_ip> | grep -iE '(netname|orgname|origin)'

# 2. 列出该 ASN 的全部网段（BGPView 已于 2025-11 关停）
# Fetch: https://bgp.he.net/AS<asn>
# 或用 RIPEstat API（RIPE NCC 官方，免 Key）：
curl -s "https://stat.ripe.net/data/announced-prefixes/data.json?resource=AS<asn>" | \
  python3 -c "import sys,json; [print(p['prefix']) for p in json.load(sys.stdin)['data'].get('prefixes',[])]"
# 或 ipctl.io（BGPView 替代，匿名 250 次/天）：
curl -s "https://api.ipctl.io/v1/asn/<asn>" | \
  python3 -c "import sys,json; [print(p['prefix']) for p in json.load(sys.stdin)['data'].get('prefixes',[])]"

# 3. 在空间搜索引擎中做 网段 AND 证书 的交集查询（命中率极高）
# Censys（legacy v2 写法；Platform v3 查询同字段，见 P2-1）:
curl -s -u "${CENSYS_API_ID}:${CENSYS_API_SECRET}" \
  "https://search.censys.io/api/v2/hosts/search?q=services.tls.certificates.leaf_data.subject.common_name%3A<root_domain>%20and%20autonomous_system.asn%3A<asn>&per_page=50"

# Shodan:
curl -s "https://api.shodan.io/shodan/host/search?key=${SHODAN_API_KEY}&query=ssl.cert.subject.CN:%22<root_domain>%22%20asn:<asn>"

# FOFA:
Q=$(echo -n 'cert="<root_domain>" && asn="<asn>"' | base64)
curl -s "https://fofa.info/api/v1/search/all?email=${FOFA_EMAIL}&key=${FOFA_API_KEY}&qbase64=${Q}&size=100"

# 4. 网段较小时直接 Host 头扫全段（不依赖搜索引擎；量大注意授权与限速）
#    例：/24 ≈ 256 IP，对每 IP 发 SNI=<target> 的 HTTPS 请求看是否返回目标内容
for ip in $(seq 1 254); do
  code=$(curl -s -o /dev/null -m 3 -k -w "%{http_code}" \
         --resolve <target>:443:<cidr_prefix>.$ip https://<target>)
  [ "$code" = "200" ] && echo "HIT: <cidr_prefix>.$ip"
done
# 或直接用现成工具：origindive（github.com/jhaxce/origindive，Go 实现，
# 内置 108+ CDN/WAF 段过滤 + 按 body hash 去重找 unique 响应）

# 大范围先采样：每个 /24 前缀只探 1 个 IP（whereorigin --sample 思路），
# 命中率高的段再全扫 - 把请求量降 ~256 倍

# 5. 免扫段捷径：整段喂 rapiddns sameip，先问"这段上已索引哪些域名"
# Fetch: https://rapiddns.io/sameip/<cidr>?full=1  （支持 /24 等前缀，免 Key）
#   返回该网段上所有已索引域名 - 出现 *.<root_domain> 直接命中源站邻居/本体，
#   命中后的域名再 A 解析取 IP，比逐 IP Host 扫省数量级请求
```

---

## P3：高级 / 手动方法

仅在 P0-P2 均未找到候选 IP 时执行。

### P3-1：邮件触发法

提示用户操作：

```
请尝试以下操作，然后将邮件原始头部（raw headers）粘贴给我：
1. 在目标网站注册一个账号（会收到验证邮件）
2. 或使用"找回密码"功能
3. 或使用"联系我们"表单

收到邮件后，查看邮件原始头部（Gmail: 显示原始邮件; QQ邮箱: 显示邮件头），
重点关注 Received: 字段中的 IP 地址。
```

解析 `Received:` 头中的 IP：

```
Received: from mail.example.com (1.2.3.4) by ...
→ 1.2.3.4 很可能是源站 IP
```

### P3-2：网站源码深度审计

```bash
# phpinfo 泄露
for path in phpinfo.php info.php test.php pi.php; do
  curl -sI -m 3 "https://<target>/$path" -A "Mozilla/5.0"
done

# 环境文件泄露
for path in .env .env.local .env.production config.php wp-config.php; do
  curl -sI -m 3 "https://<target>/$path"
done

# robots.txt / sitemap / crossdomain
curl -s -m 5 "https://<target>/robots.txt"
curl -s -m 5 "https://<target>/sitemap.xml" | head -30
curl -s -m 5 "https://<target>/crossdomain.xml"
curl -s -m 5 "https://<target>/.well-known/security.txt"

# JS 文件中的 API 地址/IP
curl -s "https://<target>" | grep -oE 'src="[^"]*\.js"' | head -10
# 对每个 JS 文件：
curl -s "<js_url>" | grep -oE '(https?://[0-9]+\.[0-9]+\.[0-9]+\.[0-9]+|api[._-]?url|baseURL|endpoint)[^"'"'"']*'
```

（更深的 40+ 敏感路径清单见 `reference/p4-deep-digging.md` 的 P4-2）

### P3-3：Web Archive

```
# Fetch: https://web.archive.org/web/2024*/https://<target>
→ 查找 CDN 接入前的历史快照，提取其中的绝对 URL
```

### P3-4：DNS Zone Transfer

```bash
# 仅 Linux/macOS
dig @<ns_server> <root_domain> AXFR 2>&1 | head -50
```

### P3-5：DNSSEC NSEC Walking

```bash
# 仅 Linux/macOS；NSEC walking 需要迭代查询，nslookup 做不了
dig <root_domain> NSEC +short
# 完整枚举 zone 内主机名：ldns-walk <root_domain>（需安装 ldns 工具包）
```

### P3-6：同组织域名关联

```
# Search: "<registrant_email>" 域名注册
# Search: "<registrant_org>" 域名 备案
# Search: site:whois "<registrant_name>"
```

找到同一注册人/组织的其他域名 → 查这些域名的 A 记录 → 可能共用源站。

### P3-7：Google Analytics / AdSense ID 关联

```bash
# 提取页面中的 GA/AdSense ID
curl -s "https://<target>" | grep -oE 'UA-[0-9]+-[0-9]+|G-[A-Z0-9]+|ca-pub-[0-9]+'
```

用提取到的 ID 搜索：`Search "UA-XXXXXX" site`，找到使用同一统计 ID 的其他网站，这些网站可能直接暴露源站 IP。

### P3-8：SSH / FTP 探测

与验证阶段 V-4 相同 - 对候选 IP 探测 22/21 端口 banner，CDN 节点不开放这些端口。也可用于快速筛查子域名解析出的裸 IP。

### P3-9：WebSocket 探测

```bash
# 检查目标是否使用 WebSocket
curl -s "https://<target>" | grep -i "websocket\|ws://\|wss://"
# 某些 CDN 不完全代理 WebSocket 的握手过程，可能泄露源站
```

### P3-10：CORS / CSP 头分析

```bash
# 某些 CORS 配置会泄露源站域名或 IP
curl -sI -m 5 -H "Origin: https://evil.com" https://<target>
# 检查 Access-Control-Allow-Origin
# 检查 Content-Security-Policy 中的 connect-src / script-src
```

### P3-11：/24 邻居扫描

如果有一个可能的源站 IP 但不确定：

```bash
# 扫描同 C 段
# 仅在有空间搜索引擎 Key 时有效
Q=$(echo -n 'ip="<candidate_ip>/24"' | base64)
curl -s "https://fofa.info/api/v1/search/all?email=${FOFA_EMAIL}&key=${FOFA_API_KEY}&qbase64=${Q}&size=100&fields=ip,port,title,server,domain"
```

---

## CDN 特定绕过方法（按需加载）

当 P0-P3 通用方法未产出候选 IP 时，根据 P0-4 识别到的 CDN 类型，加载
`reference/cdn-bypasses.md` 并执行对应厂商的专属绕过。

覆盖厂商：Cloudflare / 腾讯 EdgeOne / 阿里云 CDN+DCDN / AWS CloudFront /
Azure / Fastly / Akamai / Imperva / Sucuri / 华为云 / 网宿 / 百度云。
文件末尾还包含**未知 CDN 的通用兜底流程**（识别厂商 → 非标端口 → 协议层 →
EDNS → 空间搜索交叉验证）。

---

## P4：深度挖掘（按需加载）

**触发条件**：P0-P3 + CDN 特定绕过均未产出可验证的候选 IP。

加载 `reference/p4-deep-digging.md`，内容：Web Archive 考古、配置深度审计、
被动情报聚合、云厂商元数据、WAF 穿透、时间维度攻击、社工情报、网络拓扑推断、
地域差异利用、服务端外联回连、同源 CDN 分发回连（P4-1 ~ P4-11）。

---
## 验证阶段（对每个候选 IP 执行）

无论哪个优先级发现了候选 IP，都必须通过此阶段验证。

### V-0：ASN 归属排除（前置过滤）

最先执行：候选 IP 的 ASN 若属于 CDN 厂商，直接排除，无需后续验证。

```bash
# 查 IP 归属 ASN / 组织
curl -s "https://ipinfo.io/<candidate_ip>/json" | grep -E '"(org|asn|hostname)"'
# 或：whois -h whois.cymru.com " -v <candidate_ip>"

# Cloudflare 目标专用：官方 IP 段精确匹配（比 ASN 更准）
# 其他厂商也发布官方段：Fastly api.fastly.com/public-ip-list、
# Gcore api.gcore.com/cdn/public-net-list、AWS ip-ranges.json、
# Azure service-tags JSON（见 P4-4）
# 注意：AWS/Azure 只取 CDN 服务段（CLOUDFRONT / AzureFrontDoor 标签），
# 整份文件含 EC2 等通用段，全量匹配会误杀跑在同云上的真实源站。
# GCP 无独立 CDN 段 - _cloud-netblocks 是整个 GCP 池，不可用于排除；
# GCP 前端目标改用 ASN + 特征判定。
curl -s https://www.cloudflare.com/ips-v4 | python3 -c "
import sys,ipaddress
cidr=[l.strip() for l in sys.stdin if l.strip()]
try:
    ip=ipaddress.ip_address('<candidate_ip>')
    print('IN CLOUDFLARE RANGE - exclude' if any(ip in ipaddress.ip_network(c) for c in cidr) else 'not a CF edge')
except Exception as e: print('check failed:', e)
"
```

常见 CDN ASN 速查：

| ASN | 厂商 |
|---|---|
| AS13335 | Cloudflare |
| AS20940 / AS16625 | Akamai |
| AS54113 | Fastly |
| AS16509 / AS14618 | AWS (CloudFront/EC2) |
| AS8075 | Microsoft (Azure) |
| AS19551 | Imperva/Incapsula |
| AS30148 | Sucuri |
| AS37963 / AS45102 | 阿里云 |
| AS45090 | 腾讯云 |

**注意歧义**：源站常直接部署在云厂商 ECS/CVM，与 CDN 共享 ASN 前缀（如 AWS AS16509、阿里云 AS45102），ASN 相同不必然排除 - 需结合 V-1/V-2 判断。反向确认法：先查已解析出的 CDN 节点 IP 的 ASN，候选 IP 与其 ASN 完全相同时高度可疑。

### V-1：SSL 证书序列号精确比对（决定性验证）

```bash
CANDIDATE="<candidate_ip>"
CDN_NODE="<any_cdn_node_ip>"

# CDN 节点证书序列号（基准）
CDN_SERIAL=$(echo | openssl s_client -connect $CDN_NODE:443 -servername <target> 2>/dev/null | \
  openssl x509 -noout -serial 2>/dev/null)

# 候选 IP - 使用 SNI 的证书
CAND_SERIAL=$(echo | openssl s_client -connect $CANDIDATE:443 -servername <target> 2>/dev/null | \
  openssl x509 -noout -serial 2>/dev/null)

# 候选 IP - 默认证书（不使用 SNI）
DEFAULT_CERT=$(echo | openssl s_client -connect $CANDIDATE:443 2>/dev/null | \
  openssl x509 -noout -subject -serial 2>/dev/null)

echo "CDN 证书 Serial: $CDN_SERIAL"
echo "候选 IP SNI 证书 Serial: $CAND_SERIAL"
echo "候选 IP 默认证书: $DEFAULT_CERT"
```

**判定规则**：

| CDN Serial = 候选 SNI Serial? | 默认证书 | Server 头 | 结论 |
|---|---|---|---|
| 一致 | 是另一个域名的 | nginx/apache/IIS | **确认源站**（决定性） |
| 一致 | 无 / 连接失败 | nginx/apache/IIS | **高度可能源站** |
| 一致 | 与 SNI 相同 | CDN 标识 | CDN 节点，排除 |
| 不一致 | — | — | 非关联服务器，排除 |
| 连接失败 | — | — | 需其他方法验证（可能是 CDN-IP 白名单加固 → 见 P4-11 同源分发回连） |

### V-2：HTTP 行为对比

```bash
CANDIDATE="<candidate_ip>"

# 直接访问（核心差异点）
echo "=== Direct HTTP ==="
curl -sI -m 5 http://$CANDIDATE | head -10

echo "=== Direct HTTPS ==="
curl -sI -m 5 -k https://$CANDIDATE | head -10

echo "=== With Host header ==="
curl -sI -m 5 -k --resolve <target>:443:$CANDIDATE https://<target> | head -10

# 批量预筛（候选列表来自 VT/OTX/hackertarget 历史数据时先批量过滤）
# 等效于 CloudSniffer 的 hosts 注入法，但 --resolve 跨平台且不动系统文件
for ip in $(cat candidates.txt); do
  code=$(curl -s -o /dev/null -m 4 -k -w "%{http_code}" --resolve <target>:443:$ip https://<target>)
  echo "$ip -> $code"
done  # 只对返回 200/3xx 的 IP 做下面的逐项验证
# 注意：200 不等于命中 - 同段邻居 vhost 常返回停放页（"Coming Soon"等
# 极小/通用 body）。逐项验证阶段的 body-diff/title 比对负责剔除

# 响应体比对（成本最低的强证据）
# 前置：先确认 CDN 参考页不是挑战页 - <title> 含 "Just a moment"/
# "Attention Required"/cf-chl 时整个比对失效，须换无挑战路径或浏览器取参考页
echo "=== Body diff: CDN vs candidate ==="
CDN_BODY=$(curl -s -m 10 https://<target> | sha256sum | awk '{print $1}')
CAND_BODY=$(curl -s -m 10 -k --resolve <target>:443:$CANDIDATE https://<target> | sha256sum | awk '{print $1}')
echo "CDN body hash:       $CDN_BODY"
echo "Candidate body hash: $CAND_BODY"
# 哈希相同 → 同一后端（强证据）

# 哈希不同（动态页面常态）→ 算相似度而非弃证（difflib ratio）
curl -s -m 10 https://<target> -o /tmp/cdn.html
curl -s -m 10 -k --resolve <target>:443:$CANDIDATE https://<target> -o /tmp/cand.html
python3 -c "
import difflib
a=open('/tmp/cdn.html',errors='ignore').read()
b=open('/tmp/cand.html',errors='ignore').read()
print('similarity: %.1f%%' % (difflib.SequenceMatcher(None,a,b).quick_ratio()*100))
# ratio() 更准但大页面慢；quick_ratio 足够判同源
"
# >85% = 同源（A 级）；<40% = 不同后端，排除。也可对比 <title>/favicon：
curl -s -m 5 -k --resolve <target>:443:$CANDIDATE https://<target>/favicon.ico -o /tmp/cand_fav.ico
# 与 P2-2 算出的 favicon mmh3 比对
# 注意：通用 favicon（WP 默认/DVWA 等）会误报 - 需结合其他信号

# TLS 指纹注意：curl/python 的 JA3/JA4 可能被 WAF 在 TLS 层拦截
# （连接被 RST 或握手后 403、HTTP 层无响应）- 换浏览器或
# curl-impersonate 重试再判失败
```

**源站特征**：直连返回 `Server: nginx/apache/IIS`（非 CDN 标识）；
`Set-Cookie` 出现应用会话 cookie（`PHPSESSID`/`JSESSIONID`/`laravel_session` 等）
**CDN 特征**：直连返回 CDN 专属标识（`TencentEdgeOne` / `cloudflare` / `Tengine` 等）；
`Set-Cookie` 出现厂商 cookie（`__cf_bm`/`__cfduid`/`TS*`/`incap_ses`/`visid_incap`）
**Body 比对**：`--resolve` 指向候选 IP 后响应体与真实站点一致 = 强佐证（A 级）；返回 CDN 错误页/挑战页 = CDN 节点，排除

### V-3：IP 归属与域名反查

```bash
# PTR 反查 - CDN 边缘通常有厂商命名的 PTR，源站常是 IDC/ISP 或自有命名
# Windows 输出 "Name: x"，Linux 输出 "name = x"，grep "name" 两者兼容
nslookup <candidate_ip> 2>&1 | grep -i "name"
# dig -x <candidate_ip> +short（Linux/macOS）
# 结果含 cloudflare/akamai/fastly/cdn 等厂商名 → CDN 节点，排除
# 结果含 IDC/ISP/自有域名（如 web1.<root_domain>）→ 源站特征
```

```
# Fetch: https://ipchaxun.com/<candidate_ip>/
  → 确认归属地、运营商
  → 确认是否有目标域名的绑定记录

# 免 Key 第二来源 - HackerTarget reversedns（IP 上绑定的域名）：
curl -sL -m 10 "https://api.hackertarget.com/reversedns/?q=<candidate_ip>"
# 返回 "<ip> <domain>" 每行一条 - 出现 <root_domain> 或其子域名 = 强证据

# 主动验证：vhost fuzz - 对候选 IP 逐个 Host 头探测目标的已知子域名
for sub in www api mail direct origin staging; do
  code=$(curl -s -o /dev/null -m 4 -k -w "%{http_code}" \
         --resolve $sub.<root_domain>:443:<candidate_ip> https://$sub.<root_domain>)
  [ "$code" != "000" ] && echo "$sub.<root_domain> @ <candidate_ip> -> $code"
done
# 任一子域名在该 IP 上返回内容 = 强绑定证据（vhost 发现）
```

辅助弱信号（仅供参考，不单独定级）：

- **RTT 时序**：从同一网络测 CDN 边缘与候选 IP 的 TLS 握手 RTT - 源站
  通常距用户更远/RTT 更高；同机房邻居则 RTT 接近。可作旁证（OriginReaper 技巧）。

### V-4：多端口/服务验证

```bash
# SSH 存在 = 真实服务器
timeout 3 bash -c "echo|curl -s -m 3 telnet://$CANDIDATE:22" 2>&1 | head -1

# 非标准端口 web 服务
for port in 8080 8443 8888 3000; do
  curl -sI -m 2 http://$CANDIDATE:$port 2>&1 | head -3
done
```

---

## 证据链与最终判定 (Evidence Chain & Final Verdict)

**All findings, verdicts, and reports produced by this skill MUST be written in English.**

### Evidence strength levels

| Level | Name | Typical evidence |
|---|---|---|
| S | Decisive | SSL cert serial match + different default cert + Server header difference |
| A | Strong | Historical DNS direct resolution / IP reverse-bind confirmation / OSINT search engine hit |
| B | Supporting | Included in SPF record / resolved via subdomain / related domain in same /24 |
| C | Weak | Search engine mention / GA ID correlation / same-organization domain |
| X | Excluded | Confirmed CDN node / unrelated server / offline |

### Confidence ratings

| Confidence | Condition |
|---|---|
| **Confirmed** (95%+) | >=1 S-level evidence + >=1 A-level evidence |
| **Highly likely** (80-95%) | >=2 mutually confirming A-level evidence |
| **Probable** (60-80%) | 1 A-level + >=1 B-level |
| **Guess** (<60%) | Only B/C-level leads |

### Final report format

Render the report in Markdown (headings, tables, bullet lists - no ASCII boxes). Write the report to `<target>-report.md` in the workspace and also show it to the user:

```markdown
# CDN Real-IP Trace Report

| Field   | Value             |
|---------|-------------------|
| Target  | <target_domain>   |
| Date    | <date>            |

## Environment

- **CDN type:** <cdn_name>
- **DNS provider:** <dns_provider>
- **SSL cert:** <cert_cn> (Serial: <serial>)

## Verdict

- **Real IP:** `<final_ip>`
- **Confidence:** <confidence> (<percentage>)
- **Location:** <location>
- **ISP/Org:** <isp>
- **Server:** <server_software>

## Evidence chain

- **[S]** <evidence_1>
- **[A]** <evidence_2>
- **[A]** <evidence_3>
- **[B]** <evidence_4>

## Excluded IPs

- **[X]** `<ip_1>` - <reason>
- **[X]** `<ip_2>` - <reason>

## Methods executed (<N>)

- **P0:** <method> -> <result>
- **P1:** <method> -> <result>
- **P2:** <method> -> <result>
```

### Report when the real IP cannot be determined

```
Verdict: real IP could not be determined
Methods executed: <N> (P0: X, P1: X, P2: X, P3: X)
Best candidate: <ip> (confidence <X>%, could not be confirmed because <reason>)
Suggested follow-up:
  1. Try the email-trigger method (register / password reset) to obtain mail headers
  2. Get Shodan/FOFA/Censys accounts and re-run the space-search scans
  3. Wait for SSL cert renewal (Let's Encrypt every ~90 days); the DNS/HTTP
     validation step may briefly expose the origin
  4. Monitor DNS changes (CDN switchover/outage may fall back to the origin A record)
```

---

## 执行控制

0. **授权前置**：开始前确认用户已获得目标的测试授权；进入主动探测阶段（端口扫描、WAF 穿透、P4-10 回连触发）前再次与用户确认范围
1. **Token 节省**：P0 全部并行 → 有候选即验证 → 无候选再逐级升级
2. **并行执行**：同优先级内的独立步骤并行调用工具
3. **跨平台**：openssl / curl 通过 shell 执行；nslookup 通过系统原生 shell；Python 注意 python vs python3
4. **容错**：某平台/工具不可用时跳过，不阻塞流程
5. **频率控制**：避免短时间大量请求同一目标触发 WAF
6. **Key 安全**：API Key 仅在内存中使用，不写入任何文件
7. **合法合规**：仅用于授权安全测试、教学、CTF 竞赛
8. **记录一切**：每个步骤的结果必须记录，包括"无结果"
9. **候选追踪**：全程维护候选表，每发现一个候选即登记一行：

```
| candidate_ip | 来源方法 | 证据等级 | V-0..V-4 验证结果 |
|---|---|---|---|
```
