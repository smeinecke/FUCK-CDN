<!-- fuck-cdn skill reference file - loaded on demand, see ../SKILL.md -->

## P4：深度挖掘（穷尽一切手段）

**触发条件**：P0-P3 通用方法 + CDN 特定绕过 + 通用 CDN 兜底均未产出可验证的候选 IP。进入此阶段意味着目标防护极强，需要动用一切非常规手段。

### P4-1：Web Archive 时间线考古

```bash
# 1. Wayback Machine 历史快照
# Fetch: https://web.archive.org/cdx/search/cdx?url=<target>&output=json&fl=timestamp,original,statuscode,mimetype&collapse=digest&limit=50

# 2. 分析历史快照中的资源引用
#    某些历史快照可能包含源站 IP 的直接引用（JS/CSS/图片 URL）
#    重点关注最早期的快照——CDN 接入前的状态
# Fetch: https://web.archive.org/web/20240101000000*/<target>

# 3. 历史快照中的响应头
#    Wayback CDX API 存储了历史响应头（部分），可能包含源站 IP
# Fetch: https://web.archive.org/cdx/search/cdx?url=<target>&output=json&fl=timestamp,original,statuscode,digest&filter=statuscode:200&limit=20
```

### P4-2：源码与配置文件深度审计

```bash
# 1. 常见泄露路径——逐一探测
for path in \
  "/.env" "/.env.bak" "/.env.production" "/.env.local" \
  "/wp-config.php.bak" "/wp-config.php~" "/wp-config.php.old" \
  "/config.php.bak" "/configuration.php.old" \
  "/phpinfo.php" "/info.php" "/test.php" "/i.php" \
  "/.git/config" "/.svn/entries" "/.DS_Store" \
  "/server-status" "/server-info" \
  "/.well-known/security.txt" \
  "/crossdomain.xml" "/clientaccesspolicy.xml" \
  "/sitemap.xml" "/robots.txt" \
  "/readme.html" "/README.md" \
  "/debug" "/trace" "/actuator/env" "/actuator/health" \
  "/.htaccess" "/web.config" \
  "/api/config" "/api/v1/config" "/api/debug" \
  "/graphql" "/.graphql" \
  "/swagger.json" "/swagger-ui.html" "/api-docs" \
  "/elmah.axd" "/error_log" "/errors.log"; do
  code=$(curl -s -m 3 -o /dev/null -w "%{http_code}" "https://<target>$path")  # 用 GET：部分服务器对 HEAD 返回 405/403
  [ "$code" != "404" ] && [ "$code" != "000" ] && echo "$path → HTTP $code"
done

# 2. JS 文件中的 IP / 内网地址 / API endpoint
curl -s "https://<target>" | grep -oP 'src="[^"]*\.js[^"]*"' | sed 's/src="//;s/"//' | while read js; do
  [ "${js:0:2}" = "//" ] && js="https:$js"
  [ "${js:0:1}" = "/" ] && js="https://<target>$js"
  curl -s "$js" | grep -oP '(?:https?://|//)[0-9]{1,3}\.[0-9]{1,3}\.[0-9]{1,3}\.[0-9]{1,3}[:/]?' | sort -u
  curl -s "$js" | grep -oP '(?:https?://|//)((?:api|backend|server|origin|internal|staging|dev|admin|gateway)\.[a-z0-9.-]+)' | sort -u
done

# 3. HTML 注释中的 IP / 内网域名
curl -s "https://<target>" | grep -oP '<!--[\s\S]*?-->' | grep -oP '[0-9]{1,3}\.[0-9]{1,3}\.[0-9]{1,3}\.[0-9]{1,3}'

# 4. WebSocket 连接地址
curl -s "https://<target>" | grep -oP 'wss?://[^"'"'"'\s<>]+' | sort -u
```

### P4-3：被动情报与第三方数据源

```bash
# 1. DNSDumpster — 被动 DNS 聚合
# Search: site:dnsdumpster.com "<root_domain>"

# 2. AlienVault OTX — 开源威胁情报（替代已关停的 ThreatCrowd）
# Fetch: https://otx.alienvault.com/api/v1/indicators/domain/<root_domain>/passive_dns

# 3. Mnemonic pDNS — 免 Key 被动 DNS API（替代已关停的 RiskIQ/PassiveTotal
#    Community；其后继 Microsoft Defender TI 需要账号+门户，不适合自动化）
# Fetch: https://api.mnemonic.no/pdns/v3/<root_domain>?limit=100

# 4. Pulsedive — 威胁情报（基础查询免 Key）
# Fetch: https://pulsedive.com/api/info.php?indicator=<root_domain>&pretty=1

# 5. BGP Toolkit — ASN 和 IP 段关联
# Search: "<root_domain>" bgp.he.net

# 6. Netcraft — 站点技术栈和历史
# Search: site:netcraft.com "<root_domain>"

# 7. BuiltWith — 技术栈指纹
# Search: site:builtwith.com "<root_domain>"

# 8. URLScan.io — 最近扫描记录中可能包含源站连接
# Fetch: https://urlscan.io/api/v1/search/?q=domain:<root_domain>&size=10
```

### P4-4：云厂商元数据与特征

```bash
# 1. 常见云厂商内部域名探测
#    很多源站在云上部署时有内部域名（无 CDN 保护）
for prefix in \
  "<root_domain_no_tld>" "<root_domain_no_tld>-prod" "<root_domain_no_tld>-api" \
  "<root_domain_no_tld>-backend" "<root_domain_no_tld>-origin" "<root_domain_no_tld>-server"; do
  for suffix in \
    ".vm.elb.amazonaws.com" ".elasticbeanstalk.com" \
    ".azurewebsites.net" ".cloudapp.azure.com" \
    ".appspot.com" ".run.app" \
    ".herokuapp.com" \
    ".myqcloud.com" ".ap-guangzhou.myqcloud.com" ".ap-shanghai.myqcloud.com" \
    ".aliyuncs.com" ".ecs.aliyuncs.com"; do
    ip=$(nslookup "${prefix}${suffix}" 2>/dev/null | grep -A1 "Name:" | grep "Address" | awk '{print $2}')
    [ -n "$ip" ] && echo "FOUND: ${prefix}${suffix} → $ip"
  done
done

# 2. 云厂商 IP 段筛选
#    如果已知源站在某云厂商，可从空间搜索引擎按 IP 段 + 证书缩小范围
#    AWS: https://ip-ranges.amazonaws.com/ip-ranges.json
#    Azure: https://www.microsoft.com/en-us/download/details.aspx?id=56519
#    GCP: nslookup -type=TXT _cloud-netblocks.googleusercontent.com
```

### P4-5：WAF / 防护层穿透

```bash
# 1. HTTP 方法绕过
#    某些 WAF 只拦截 GET/POST，不拦截其他方法
for method in OPTIONS HEAD TRACE PUT DELETE PATCH CONNECT; do
  curl -s -X $method -m 3 -o /dev/null -w "$method → %{http_code} %{size_download}B\n" "https://<target>"
done

# 2. 路径混淆
#    通过特殊字符绕过 WAF 路径匹配
curl -sI "https://<target>/..;/"
curl -sI "https://<target>/%2e%2e/"
curl -sI "https://<target>/.%00/"

# 3. Host 头注入测试
#    某些服务器对异常 Host 头返回源站 IP
curl -sI -H "Host: localhost" "https://<cdn_node_ip>" -k
curl -sI -H "Host: 127.0.0.1" "https://<cdn_node_ip>" -k
curl -sI -H "Host: " "https://<cdn_node_ip>" -k

# 4. X-Forwarded-For / X-Real-IP 欺骗
#    某些后端会在响应中回显真实 IP
curl -sI -H "X-Forwarded-For: 127.0.0.1" "https://<target>"
curl -sI -H "X-Real-IP: 127.0.0.1" "https://<target>"
# 检查响应头和响应体中是否出现源站 IP

# 5. 大请求体绕过
#    某些 CDN/WAF 对超大请求体不检测直接转发
python3 -c "print('A'*1000000)" | curl -s -X POST -d @- "https://<target>" -o /dev/null -w "%{http_code} %{size_download}B"
```

### P4-6：时间维度攻击

```bash
# 1. SSL 证书续期监控
#    Let's Encrypt 证书 90 天续期，续期时的 ACME HTTP-01 验证
#    可能暂时绕过 CDN（取决于验证路径配置）
curl -sI "https://<target>/.well-known/acme-challenge/test"
# 如果返回源站特征而非 CDN 特征 → 存在绕过窗口

# 2. CDN 配置不一致时间窗
#    某些目标在更新 CDN 配置时会短暂暴露源站
#    通过反复 DNS 查询（不同时间段）捕捉配置变更瞬间
#    可设置定时任务监控：
# */5 * * * * dig +short <target> >> /tmp/dns_monitor.log

# 3. 新增子域名监控
#    新上线的子域名可能还未接入 CDN
# Fetch: https://api.ctlogs.dev/v1/hosts/<root_domain>
#    （ctlogs.dev 主源；不可用时回退 https://crt.sh/?q=%25.<root_domain>&output=json）
# 筛选 first_seen / last_seen 最近 7 天内出现的新子域名
# 逐一 nslookup 检查是否直连
```

### P4-7：社工辅助情报（被动收集）

```bash
# 1. GitHub / GitLab 代码搜索
#    搜索目标域名在公开代码仓库中的引用，可能包含源站 IP、配置文件
# Search: site:github.com "<root_domain>" ip OR host OR server OR origin OR backend
# Search: site:github.com "<root_domain>" ".env" OR "config" OR "database_host"

# 2. Pastebin / 代码分享平台
# Search: site:pastebin.com "<root_domain>"
# Search: site:paste.ee "<root_domain>"

# 3. 搜索引擎缓存
#    Google 可能缓存了包含源站 IP 的页面
# Search: "<root_domain>" intext:"server" intext:"nginx" OR intext:"apache" -site:<root_domain>
# Search: "<root_domain>" "real ip" OR "origin ip" OR "源站" OR "真实IP"

# 4. 社交媒体 / 论坛泄露
# Search: "<root_domain>" ip address site:reddit.com OR site:stackoverflow.com OR site:v2ex.com OR site:52pojie.cn

# 5. 安全报告 / 漏洞披露
# Search: "<root_domain>" "HackerOne" OR "bugcrowd" OR "vulnerability" OR "漏洞"
```

### P4-8：网络拓扑推断

```bash
# 1. Traceroute 分析
#    对 CDN 节点 traceroute，分析倒数几跳的网络拓扑
#    某些 CDN 的回源路径在 traceroute 中可见
traceroute <target> 2>/dev/null || tracert <target> 2>/dev/null

# 2. MTR 分析（Linux）
mtr --report --report-cycles 5 <target> 2>/dev/null

# 3. TCP 指纹比对
#    不同操作系统的 TCP 实现有不同指纹（TTL、窗口大小等）
#    CDN 节点通常是 Linux，如果源站是 Windows 可通过 TTL 区分
curl -sI -m 3 "https://<target>" -w "\nTTL-related: local_ip=%{local_ip} remote_ip=%{remote_ip}\n" 2>&1

# 4. ICMP Ping 对比
#    CDN 节点和源站的 TTL / 响应时间可能有明显差异
ping -c 3 <target> 2>/dev/null || ping -n 3 <target> 2>/dev/null
```

### P4-9：国际出口 / 地域差异利用

```bash
# 1. 某些 CDN 只覆盖特定地区
#    使用不同地区的 DNS / 代理可能获得不同结果
#    在线多地点 DNS 查询工具：
# Fetch: https://check-host.net/check-dns?host=<target>
# Fetch: https://www.whatsmydns.net/api/details?server=dns&q=<target>&type=A

# 2. IPv4 vs IPv6 差异
#    某些 CDN 仅覆盖 IPv4，IPv6 直连源站
nslookup -type=AAAA <target>
# 如果有 AAAA 记录，curl -6 直连测试

# 3. 境外 DNS 解析可能跳过国内 CDN
#    8 个公共解析器对比：境外 4 个 + 境内 4 个
for r in 8.8.8.8 1.1.1.1 9.9.9.9 208.67.222.222 \
         114.114.114.114 223.5.5.5 119.29.29.29 180.76.76.76; do
  echo "=== $r ==="; nslookup <target> $r 2>&1 | tail -4
done
# 境内解析器返回不同 IP = 目标做了分地域调度，境外段可能是源站
```

### P4-10：服务端外联回连（功能触发）

**原理**：很多网站功能会让源站主动向外部发起请求 - 只要让它访问你控制的地址，回连的来源 IP 就是源站（或至少是不经 CDN 的出口）。这是实战中命中率最高的方法之一。

```bash
# 1. 先准备一个回连监听器（任选）：
#    - 自有服务器: nc -lvnp 80 / python3 -m http.server 看访问日志
#    - interactsh / burp collaborator / requestbin 等在线 canary

# 2. 在目标上寻找会触发服务端外联的功能：
#    - "通过 URL 上传头像/图片"、"远程图片抓取"
#    - RSS 订阅导入、播客订阅
#    - Webhook / 回调地址配置（通知、CI、支付回调）
#    - 链接预览 / URL 解析 / oEmbed（发帖粘贴 URL 自动展开）
#    - 在线翻译、网站截图、PDF 导出生成
#    - XML-RPC pingback（WordPress: POST /xmlrpc.php）
#    - 探活/监控类功能（填一个 URL 让它帮你"检测"）

# 3. 在这些功能的 URL 字段填入 http://<your_listener>/test 并触发
# 4. 查看监听器日志 - 来源 IP 即源站出口 IP
#    注意：若回连来自第三方 worker（如 serverless 函数），记录下来做 ASN 比对
```

**注意**：此方法需要目标提供这类功能且通常要注册账号，属于需要用户操作的半自动步骤 - 使用时需明确获得目标授权。

### P4-11：同源 CDN 分发回连（绕过源站 IP 白名单）

**原理**：源站常见加固 = 只允许 CDN 共享 IP 段回源。此时即使找到了源站 IP，
直连也会失败。但 CDN 的回源 IP 池是全体租户共享的 - 在**同一 CDN 上自建一个
分发**（自己的 CloudFront distribution / Cloudflare zone），将其源站指向目标源站 IP，
请求就会从 CDN 自己的 IP 池发出，白名单放行；且因为是你自己的分发，目标分发上
配置的 WAF/限流/鉴权全部不生效。

```bash
# 工具：github.com/RyanJarv/cdn-proxy（需自有 AWS/CF 账号）
#   cdn-proxy cloudfront create → 部署带 Lambda@Edge 的分发
#   之后用自定义头动态指定回源：
curl -H 'Cdn-Proxy-Origin: <candidate_ip>' -H 'Cdn-Proxy-Host: <target>' \
     https://<your_distribution>.cloudfront.net
# 响应 200 + 与 <target> 相同的内容 → 确认源站且可自由探测其后端
```

**判定逻辑**：
- 直连失败但 cert/ASN 匹配 + 经同源 CDN 分发可访问 = **确认源站**（S 级）
- Cloudflare 限制：免费账号无法任意设 Host 头 → 仅当源站以默认 vhost
  提供服务时有效；Enterprise 账号可完整控制 Host
- 前提：需要自有同厂商 CDN 账号（CloudFront / Cloudflare），属于半自动步骤

**合规注意**：仅对授权目标使用。该方法的"确认源站"结论同时验证了
"源站仅允许 CDN 回源"这一加固配置存在。
