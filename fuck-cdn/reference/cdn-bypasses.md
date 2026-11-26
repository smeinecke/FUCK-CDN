<!-- fuck-cdn skill reference file - loaded on demand, see ../SKILL.md -->

## CDN 特定绕过方法

根据阶段 P0-4 识别到的 CDN 类型，执行对应的特定绕过技术。

### Cloudflare

```bash
# 1. Cloudflare 仅代理特定端口（HTTP: 80 8080 8880 2052 2082 2086 2095；
#    HTTPS: 443 2053 2083 2087 2096 8443）。
#    注意：<target> 的 DNS 永远解析到 CF 边缘 IP - 直接 curl http://<target>:8888
#    只会打到 CF 节点，到不了源站。正确姿势是找 DNS-only（灰云）子域名，
#    或拿到候选 IP 后扫该 IP 的端口（见 P2-3 / V-4）
for sub in ftp mail direct direct-connect origin ssh dev; do
  nslookup $sub.<root_domain>   # 非 CF IP 段 / 无 CF CNAME → 可能直连源站
done

# 2. CrimeFlare 后继工具（crimeflare.org 数据库已关停）
#    - github.com/christophetd/CloudFlair - Censys 证书命中与 CF IP 段比对
#    - github.com/musana/CF-Hero - 多源情报（Shodan/Censys/SecurityTrails）
#    - github.com/intspired/CloudRecon - 免 Key 综合侦查
# Search: "<root_domain>" cloudflare bypass real IP

# 3. direct-connect 子域名
curl -sI "https://direct.<root_domain>"
curl -sI "https://direct-connect.<root_domain>"

# 4. Cloudflare 不代理非 HTTP 协议 - 但前提是主机名本身是 DNS-only 记录
#    （如 ftp.<root_domain> 灰云）。对 <target>:22 的连接仍打到 CF 节点。

# 5. 老旧 DNS 记录
#    Cloudflare 接入前的 A 记录（通过 P0-3 历史 DNS 查）

# 6. Cloudflare Partner 泄露
#    某些 Cloudflare 合作伙伴的 CNAME 接入可能泄露
```

### 腾讯 EdgeOne

```bash
# 特征：CNAME *.eo.dnse5.com, Server: TencentEdgeOne
# HTTP 567 = WAF 拦截, HTTP 418 = 无匹配域名

# 1. 腾讯云网络层保护
#    即使直连源站 IP + Host 头，可能仍被 EdgeOne 拦截
#    表现：返回 567 而非源站内容
#    判定：如果某 IP 对域名返回 567 但直连返回 nginx/apache → 这是源站

# 2. 源站通常在腾讯云 CVM
#    常见网段: 101.32-35.x.x, 43.x.x.x, 49.x.x.x, 118.x.x.x, 129.x.x.x
#    用历史 DNS 找到的 IP 如果在这些段内 → 重点验证

# 3. EdgeOne 的 SSL 证书由 EdgeOne 管理
#    源站可能部署了相同证书（自动同步）
#    SSL 证书比对仍然有效
```

### 阿里云 CDN / DCDN

```bash
# 特征：CNAME *.cdngslb.com / *.alikunlun.com / *.tbcache.com
# 响应头：Server: Tengine, EagleId, Via: cache*.cn

# 1. 阿里云 CDN 的回源 Host 配置
#    如果回源 Host 与加速域名不同，直接用回源 Host 访问源站 IP 可能绕过

# 2. 阿里云源站通常在 ECS
#    常见网段: 47.x.x.x, 39.x.x.x, 120.x.x.x, 121.x.x.x, 106.x.x.x

# 3. OSS Bucket 源站
#    CNAME 含 oss-cn-*.aliyuncs.com → 源站是 OSS，非传统服务器
#    此时"真实 IP"是 OSS 的 IP，意义不大

# 4. 函数计算 / Serverless
#    如果源站是 FC，同理没有固定 IP
```

### AWS CloudFront

```bash
# 特征：CNAME *.cloudfront.net, Via: *.cloudfront.net

# 1. CloudFront 仅代理 HTTP/HTTPS
#    SSH/FTP/其他端口不代理

# 2. S3 Bucket 源站
#    如果源站是 S3，域名格式 <bucket>.s3.amazonaws.com
#    尝试直接访问 S3 endpoint

# 3. ALB/ELB 源站
#    通过 DNS 枚举可能找到直接的 ALB 域名

# 4. AWS IP 段非常大
#    https://ip-ranges.amazonaws.com/ip-ranges.json 可下载
#    筛选 service=EC2 的段缩小范围

# 5. 旧 SSL 证书可能在 ACM 中有记录
```

### Azure CDN / Front Door

```bash
# 特征：CNAME *.azureedge.net / *.azurefd.net, X-Azure-Ref

# 1. Azure 源站通常在 Azure VM
#    常见域名: *.cloudapp.azure.com

# 2. Front Door 后端池探测
#    Front Door 的 health probe 路径可能暴露后端信息

# 3. 非标准端口不代理
```

### Fastly

```bash
# 特征：CNAME *.fastly.net, X-Fastly-Request-ID

# 1. Fastly 使用 Anycast，所有 CDN 节点共享 IP 池
#    nslookup 返回少量固定 IP（非基于地理的）

# 2. X-Served-By 头有时泄露 cache 节点信息

# 3. Fastly Shield 配置可能暴露源站区域
```

### Akamai

```bash
# 特征：CNAME *.akamaiedge.net / *.akamai.net, X-Akamai-*

# 1. Akamai SureRoute Test Object
#    某些配置下 /_akamai/sureroute-test-object.html 可访问

# 2. Akamai Ghost 头
#    Pragma: akamai-x-cache-on, akamai-x-get-true-cache-key
#    添加这些 Pragma 头可能获得更多源站信息
curl -sI -H "Pragma: akamai-x-cache-on, akamai-x-get-true-cache-key, akamai-x-check-cacheable, akamai-x-get-extracted-values" https://<target>

# 3. Akamai 的 staging 网络
#    将域名解析到 *.akamaiedge-staging.net 的 IP 可获得调试信息
```

### Imperva / Incapsula

```bash
# 特征：CNAME *.incapdns.net, X-CDN: Incapsula, X-Iinfo

# 1. Incapsula 的回源可能不验证 Host
#    直接 IP 访问可能返回源站内容

# 2. X-Iinfo 头包含 session 信息，可能泄露源站标识

# 3. Incapsula 仅代理 80 和 443
```

### Sucuri WAF

```bash
# 特征：CNAME *.sucuri.net, X-Sucuri-*

# 1. Sucuri 的 firewall 通常只代理 80/443
#    非标准端口直达源站

# 2. Sucuri 历史 IP
#    Sucuri 接入前的 DNS 记录通常就是源站 IP

# 3. X-Sucuri-Cache 头
```

### 华为云 CDN

```bash
# 特征：CNAME *.cdnhwc*.com, X-HW-*

# 1. 源站通常在华为云 ECS
#    通过历史 DNS + IP 反查确认

# 2. 华为云 CDN 的调试头
#    X-HW-Via 可能包含节点信息
```

### 网宿 CDN (ChinaNetCenter)

```bash
# 特征：CNAME *.wscloudcdn.com / *.ourwebpic.com, X-Ws-Request-Id

# 1. 国内老牌 CDN，早期配置可能有缺陷
# 2. 网宿的节点 IP 通常在运营商网段
# 3. 历史 DNS 回溯效果好
```

### 百度云 CDN

```bash
# 特征：CNAME *.baidustatic.com / *.bdydns.com / *.bcebos.com

# 1. BCH (百度云虚机) 源站
# 2. BOS (百度对象存储) 源站
# 3. 百度云加速的历史 DNS 泄露率较高
```

### 通用 CDN / 未知厂商（兜底）

当 CNAME / 响应头无法匹配上述任何已知厂商时，执行以下通用绕过流程：

**第一步：识别 CDN 类型**

```bash
# 1. CNAME 链追踪 — 看最终 CNAME 归属
nslookup -type=CNAME <target>
# 将末端域名（如 *.cdn.example.com）用 Search 能力查询确认是哪家 CDN

# 2. HTTP 响应头指纹采集
curl -sI https://<target> | grep -iE "^(Server|Via|X-CDN|X-Cache|X-Served-By|X-Edge|CF-RAY|X-Amz|X-HW|X-Swift|X-Varnish|Powered-By):"
# 上述头中任意一个即可定位 CDN 厂商

# 3. IP 归属 ASN 查询
curl -s "https://ipinfo.io/<cdn_node_ip>/json" | grep -E "(org|asn)"
# ASN 名称通常直接包含 CDN 厂商名（如 AS13335=Cloudflare, AS16509=AWS）

# 4. 在线 CDN 检测服务
# Search: "<target>" CDN detection
# Fetch: https://check-host.net/check-dns?host=<target>
```

**第二步：通用绕过方法（适用于任何 CDN）**

```bash
# 1. 非标准端口扫描 - 绝大多数 CDN 只代理 80/443
#    注意：必须扫 <candidate_ip> 而非 <target>。对域名的请求永远先到 CDN 边缘
for port in 21 22 25 81 888 2222 3000 3306 4443 5432 5900 6379 8000 8080 8443 8888 9090 9443; do
  result=$(curl -sI -m 2 http://<candidate_ip>:$port 2>&1 | head -3)
  [ -n "$result" ] && echo "Port $port: $result"
done

# 2. 直接 IP 访问行为差异
#    CDN 节点通常：返回 403/421/418/502 或 CDN 自定义错误
#    源站通常：返回 200/301/nginx-apache 默认页
curl -sI -k https://<candidate_ip>
curl -sI http://<candidate_ip>
# 对比 Server 头：CDN 标识 vs 真实 Web 服务器

# 3. 协议层绕过
#    CDN 通常只代理 HTTP/HTTPS，不代理：
#    - SSH (22)、FTP (21)、SMTP (25)、数据库端口
#    直接连接这些端口可确认是否是真实服务器
timeout 3 bash -c "echo | curl -s -m 3 telnet://<candidate_ip>:22" 2>&1 | head -1
timeout 3 bash -c "echo | curl -s -m 3 telnet://<candidate_ip>:21" 2>&1 | head -1

# 4. EDNS Client Subnet 绕过
#    某些 CDN 根据客户端 IP 返回不同节点
#    使用不同地区 DNS + EDNS 可能获得不同结果
#    需要 dig 命令（Linux）；解析器换可用的（见 SKILL.md P1-3 的 RESOLVER 选择）
dig +subnet=0.0.0.0/0 <target> @1.1.1.1

# 5. 老旧/过期 CDN 配置
#    某些小众 CDN 仅保护主域名，www/子域名可能未接入
#    或 CDN 仅覆盖 HTTPS 而 HTTP 直连源站
curl -sI http://<target>    # HTTP 可能未走 CDN
curl -sI https://<target>   # HTTPS 走 CDN
# 对比两者 Server 头和响应 IP
```

**第三步：通用空间搜索（CDN 无关）**

```bash
# 所有空间搜索引擎方法（P2）本身就不依赖 CDN 类型
# 以下查询对任何 CDN 都有效：

# Shodan: 按 SSL 证书搜索
# Fetch: https://api.shodan.io/shodan/host/search?key=${SHODAN_API_KEY}&query=ssl.cert.serial:<cert_serial>

# FOFA: 按 favicon hash 搜索
# 先计算 favicon 的 mmh3 hash，再搜索
# Fetch: https://<target>/favicon.ico  # 获取 favicon
# python3 -c "import mmh3,codecs; print(mmh3.hash(codecs.lookup('base64').encode(open('/tmp/fav.ico','rb').read())[0]))"

# Censys: 按证书指纹搜索（需 API Key，见 SKILL.md P2-1；v2 2026-09 关停）
# Fetch: https://search.censys.io/api/v2/hosts/search?q=services.tls.certificates.leaf_data.fingerprint_sha256:<sha256>&per_page=25

# 这些搜索返回的 IP 中排除 CDN ASN 后就是候选源站
```

**注意事项**：
- 对于未知 CDN，P0-P2 通用方法的命中率已经很高（历史 DNS + SSL 证书比对覆盖 80%+ 场景）
- CDN 特定绕过只是在通用方法失败时的补充
- 遇到完全未知的 CDN，优先查其文档了解代理范围（哪些端口/协议被代理），然后从未代理的端口/协议入手
