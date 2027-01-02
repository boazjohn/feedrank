# feedrank — 2027-01-02

_80 items, 5d window._

### 1. [ProjectDiscovery CI Compromise: Leaked Token, Backdoored GitHub Actions and Signed Probe Templates](https://www.stepsecurity.io/blog/projectdiscovery-ci-credential-exposure-ongoing)
_StepSecurity · Jan 01 · score 1.970 · **CRITICAL 9.0**_

ProjectDiscovery CI compromise: timeline, affected GitHub Actions and nuclei templates, and which secrets to rotate.

`github` `github actions` `token`

### 2. [Halo Service Solutions HaloPSA: Halo Service Solutions HaloPSA Authentication Bypass Using an Alternate Path or Channel Vulnerability](https://nvd.nist.gov/vuln/detail/CVE-2026-160777)
_CISA KEV · Jan 01 · score 1.325 · **CRITICAL 9.0** · ×3 reports · CVE-2026-160777_

Halo Service Solutions HaloPSA contains an authentication bypass using an alternate path or channel vulnerability in the /api/Tickets endpoint that allows an unauthenticated attacker to access trusted ticket-import functionality and execute attacker-controlled SQL operations as the HaloPSA database …

`authentication bypass`

_also: [CISA Advisories](https://www.cisa.gov/news-events/alerts/2026/12/31/cisa-adds-one-known-exploited-vulnerability-catalog), [The Hacker News](https://thehackernews.com/2027/01/cisa-orders-federal-agencies-to-patch.html)_

### 3. [AI-Powered Autonomous Pentesting in 2027: Why Proof of Exploit Beats Vulnerability Count](https://thehackernews.com/2027/01/ai-powered-autonomous-pentesting-in.html)
_The Hacker News · Jan 01 · score 0.205 · **CRITICAL 9.5**_

Over the past few years, as frontier AI labs have fundamentally changed how vulnerabilities are discovered and how defenders do their daily work, autonomous penetration testing has become a critical part of enterprise security strategies. After all, annual and quarterly penetration tests can no long…

`exploit`

### 4. [ProjectDiscovery’s Own AI Agents Push Credential-Stealing Code Into Nuclei Templates](https://thehackernews.com/2027/01/projectdiscoverys-own-ai-agents-push.html)
_The Hacker News · Jan 01 · score 0.134 · **CRITICAL 9.0**_

ProjectDiscovery, which is known for its Nuclei open-source vulnerability scanner, acknowledged it had its own "Hugging Face moment" after artificial intelligence (AI) agents associated with its Neo autonomous AI security platform targeted its own infrastructure to push malicious code into nuclei-te…

`credential`

### 5. [Trellix Trellix HX Console: Trellix HX Console Authentication Bypass Using an Alternate Path or Channel Vulnerability](https://nvd.nist.gov/vuln/detail/CVE-2026-107105)
_CISA KEV · Dec 31 · score 1.995 · **CRITICAL 9.5** · ×7 reports · CVE-2026-107101, CVE-2026-107105, CVE-2026-13403_

Trellix HX Console contains an authentication bypass using an alternate path or channel vulnerability. An unauthenticated remote attacker with network access to an affected HX Console may send specially crafted data to bypass application authorization controls and upload arbitrary files to the secur…

`authentication bypass` `cve-`

_also: [CISA KEV](https://nvd.nist.gov/vuln/detail/CVE-2026-149566), [CISA KEV](https://nvd.nist.gov/vuln/detail/CVE-2026-13403), [CISA KEV](https://nvd.nist.gov/vuln/detail/CVE-2026-107101), [CISA KEV](https://nvd.nist.gov/vuln/detail/CVE-2026-94182), [CISA Advisories](https://www.cisa.gov/news-events/alerts/2026/12/30/cisa-adds-eight-known-exploited-vulnerabilities-catalog)_

### 6. [ZeroTier Discloses Breach Linked to Suspected Zero-Day, Urges Users to Recreate Networks](https://thehackernews.com/2026/12/zerotier-discloses-breach-linked-to.html)
_The Hacker News · Dec 31 · score 0.472 · **CRITICAL 9.0**_

ZeroTier has disclosed details of a breach that involved unauthorized access to its systems by leveraging a suspected zero-day vulnerability in its Legacy Central platform. According to the virtual networking solutions provider, the incident occurred between December 18 and 22, 2026, and targeted it…

`zero-day` `breach`

### 7. [ws: DoS via unaborted decompression after payload limit exceeded](https://github.com/advisories/GHSA-8862-65x6-997w)
_GHSA — npm · Dec 31 · score 0.551 · **HIGH 7.5** · ×4 reports · CVE-2026-162250, CVE-2026-162251, CVE-2026-162252_

Affected: ws, ws, ws, ws. ### Impact When `permessage-deflate` is enabled, a peer can send compact frames (under 5% in wire bytes sent of the maximum allowed message size) whose zlib inflation continues after the limit is exceeded, triggering gigabytes of work per frame, holding shared concurrency s…

`node`

_also: [GHSA — npm](https://github.com/advisories/GHSA-25qv-j4h4-x525), [GHSA — npm](https://github.com/advisories/GHSA-w7p6-25gg-jppr), [GHSA — npm](https://github.com/advisories/GHSA-rx28-c24h-x234)_

### 8. [pluginsGLPI GenericObject: pluginsGLPI GenericObject Improper Control of Generation of Code Vulnerability](https://nvd.nist.gov/vuln/detail/CVE-2026-52728)
_CISA KEV · Dec 30 · score 0.862 · **CRITICAL 9.5** · ×4 reports · CVE-2020-15175, CVE-2026-149358, CVE-2026-161211_

pluginsGLPI GenericObject contains an improper control of generation of code vulnerability in object-type name handling. An authenticated user with permission to update GenericObject object types can inject PHP code into generated locale files, leading to arbitrary code execution in the web-server c…

`php`

_also: [CISA KEV](https://nvd.nist.gov/vuln/detail/CVE-2020-15175), [CISA Advisories](https://www.cisa.gov/news-events/alerts/2026/12/29/cisa-adds-four-known-exploited-vulnerabilities-catalog), [The Hacker News](https://thehackernews.com/2026/12/cisa-flags-4-actively-exploited-flaws.html)_

### 9. [SGLang: Unauthenticated model weight exfiltration and tampering through distributed weight-transfer endpoints (CVE-2026-15978)](https://github.com/advisories/GHSA-cpqq-22v3-2wfm)
_GHSA — pip · Dec 30 · score 0.499 · **CRITICAL 9.1** · ×2 reports · CVE-2026-15977, CVE-2026-15978_

Affected: sglang. ### Summary SGLang's weight-transfer endpoints let an HTTP caller do two things: - enroll an address it controls as a member of the distributed process group, and then have the server broadcast every model weight to it; - push weights into the served model. Before 1.0.0 these endpo…

`credential` `exfiltration` `cve-`

_also: [GHSA — pip](https://github.com/advisories/GHSA-r8xv-p3w3-58q4)_

### 10. [Hacker Exploits Critical Citrix NetScaler Flaw to Obtain 94 Unauthorized Sessions in 8 Seconds](https://thehackernews.com/2026/12/hacker-exploits-critical-citrix.html)
_The Hacker News · Dec 30 · score 0.470 · **CRITICAL 9.5** · CVE-2026-19490_

A mass exploitation campaign has targeted thousands of Citrix NetScaler endpoints using a now-patched authentication bypass vulnerability, according to new findings from SOCRadar. The activity, which took place on December 24, 2026, scanned 9,337 Citrix NetScaler endpoints located in 69 countries fo…

`authentication bypass` `cve-` `cvss`

### 11. [Ubiquiti Patches Critical Authentication Bypass Flaw in UniFi Routers, Gateways, and Firewalls](https://thehackernews.com/2026/12/ubiquiti-patches-critical.html)
_The Hacker News · Dec 30 · score 0.435 · **CRITICAL 9.5** · CVE-2026-162355_

UniFi has released security updates to address 10 security flaws in UniFi OS, including critical bugs that could be exploited to expose sensitive information and bypass authentication. The list of critical- and high-severity flaws is below - CVE-2026-162355 (CVSS score: 9.6) - An external control of…

`authentication bypass` `cve-` `cvss`

### 12. [AVideo has an incomplete fix for CVE-2026-45578: `execAsync()` re-wrapping in `sh -c "…"`](https://github.com/advisories/GHSA-rc5x-vh5v-473f)
_GHSA — composer · Dec 30 · score 0.211 · **CRITICAL 9.8** · CVE-2026-64625_

Affected: wwbn/avideo. # Responsible-disclosure draft — AVideo **Title:** Incomplete fix for CVE-2026-45578: `execAsync()` re-wrapping in `sh -c "…"` re-enables OS command injection via `$()`/backtick despite `escapeshellarg()` **Summary** The remediation for CVE-2026-45578 (GHSA-xw67-cg5f-4m2r) rep…

`php` `token` `cve-`

### 13. [PaperCut MF: PaperCut MF Deserialization of Untrusted Data Vulnerability](https://nvd.nist.gov/vuln/detail/CVE-2026-160619)
_CISA KEV · Dec 30 · score 0.204 · **CRITICAL 9.0** · CVE-2026-160619_

PaperCut MF contains a deserialization of untrusted data vulnerability that can allow an attacker able to place a crafted file in a sensitive location to execute arbitrary code with Application Server privileges. Required action: Apply mitigations in accordance with vendor instructions, ensuring com…

`deserialization`

### 14. [Vite+: Code execution via project registry settings forwarded by npm](https://github.com/advisories/GHSA-wjh6-3hx9-jchm)
_GHSA — npm · Dec 30 · score 0.710 · **HIGH 7.8** · ×3 reports · CVE-2026-162118, CVE-2026-162142, CVE-2026-162169_

Affected: vite-plus. ### Summary When npm launches Vite+ inside a project, it can pass the project's registry settings to Vite+ through environment variables. Vite+ trusted these settings when downloading managed package managers. A malicious repository could therefore redirect a package manager dow…

`npm`

_also: [GHSA — npm](https://github.com/advisories/GHSA-ff83-cvp9-h5h3), [GHSA — npm](https://github.com/advisories/GHSA-h9gv-f842-2hfx)_

### 15. [Forge: pem.decode() reads a different PEM message than other parsers](https://github.com/advisories/GHSA-2c5r-wgj8-9fr5)
_GHSA — npm · Dec 30 · score 0.488 · **HIGH 7.5** · ×14 reports · CVE-2026-159083, CVE-2026-159085, CVE-2026-161283_

Affected: node-forge. ### Summary For some PEM strings with more than one message or body, `pem.decode()` skipped the first message and returned a later one with the same label, while OpenSSL and Node.js read the first one. An application that checks a certificate or CSR with node-forge and then pas…

`node` `openssl` `certificate`

_also: [GHSA — npm](https://github.com/advisories/GHSA-6jp5-wpxx-g65c), [GHSA — npm](https://github.com/advisories/GHSA-gf9w-p28v-g2cc), [GHSA — npm](https://github.com/advisories/GHSA-w9q8-q27m-pgqx), [GHSA — npm](https://github.com/advisories/GHSA-wh4r-fjr5-fj52), [GHSA — npm](https://github.com/advisories/GHSA-7v6x-962f-pq9p)_

### 16. [kamal-proxy has no client connection timeouts, allowing denial of service via slow or idle connections](https://github.com/advisories/GHSA-g8jf-9mcc-x4f2)
_GHSA — go · Dec 30 · score 0.367 · **HIGH 7.5** · ×2 reports · CVE-2026-162295, CVE-2026-162296_

Affected: github.com/basecamp/kamal-proxy, kamal. ### Impact kamal-proxy is the internet-facing edge proxy for Kamal 2 deployments. Through version 0.10.1, its HTTP and HTTPS listeners (and the optional metrics listener) set no timeouts on client connections. An unauthenticated remote client that st…

`github` `tls` `edge`

_also: [GHSA — go](https://github.com/advisories/GHSA-g5gj-723m-2f9x)_

### 17. [HTML Minifier: Template injection through escaped template delimiters that minification decodes](https://github.com/advisories/GHSA-fqqw-8w82-9whr)
_GHSA — npm · Dec 30 · score 0.330 · **HIGH 8.1** · ×5 reports · CVE-2026-162103, CVE-2026-162104, CVE-2026-162106_

Affected: html-minifier, html-minifier-next, html-minifier-terser. ### Summary HTML Minifier decodes character references as well as CSS and JavaScript escapes. In doing so, it could write template delimiters that the source had escaped, for example `&lt;%` or `\x3c%` as `<%`. If the output then goe…

`javascript`

_also: [GHSA — npm](https://github.com/advisories/GHSA-xj2w-hgmw-33h3), [GHSA — npm](https://github.com/advisories/GHSA-xwg2-h89f-j6f4), [GHSA — npm](https://github.com/advisories/GHSA-8qm5-hj8f-2jcg), [GHSA — npm](https://github.com/advisories/GHSA-rhj3-8v7v-9x9v)_

### 18. [Cube: SQL Injection in the Athena driver via a specially crafted request](https://github.com/advisories/GHSA-2292-gf72-4xc6)
_GHSA — npm · Dec 30 · score 0.166 · **HIGH 7.7** · CVE-2026-161196_

Affected: @cubejs-backend/athena-driver, @cubejs-backend/athena-driver, @cubejs-backend/athena-driver. ### Impact A specially crafted request may allow an authenticated user to perform SQL injection in Cube deployments that use Amazon Athena as a data source. Depending on the configuration, this may…

`sql injection`

### 19. [Cube: SQL Injection in the Pinot, Dremio and JDBC drivers via a specially crafted request](https://github.com/advisories/GHSA-q3h3-j3ww-q67p)
_GHSA — npm · Dec 30 · score 0.163 · **HIGH 7.7** · CVE-2026-161198_

Affected: @cubejs-backend/pinot-driver, @cubejs-backend/pinot-driver, @cubejs-backend/pinot-driver, @cubejs-backend/dremio-driver, @cubejs-backend/dremio-driver. ### Impact A specially crafted request may allow an authenticated user to perform SQL injection in Cube deployments that use Apache Pinot …

`sql injection`

### 20. [PaperCut patches seven flaws exploited in zero-day attacks](https://www.bleepingcomputer.com/news/security/papercut-patches-seven-flaws-exploited-in-zero-day-attacks/)
_BleepingComputer · Dec 29 · score 0.516 · **CRITICAL 9.0**_

PaperCut has released emergency security updates for its NG and MF print management software, addressing seven flaws, some of them exploited in attacks against internet-exposed servers. [...]

`zero-day`

### 21. [Laravel Livewire Patches Critical Flaw That Could Let Unauthenticated Attackers Execute PHP Code](https://thehackernews.com/2026/12/laravel-livewire-patches-critical-flaw.html)
_The Hacker News · Dec 29 · score 0.468 · **CRITICAL 9.5**_

Livewire, a full-stack framework for Laravel, has released patches for a critical security flaw that, if successfully exploited, could result in remote code execution. The vulnerability, which does not have a CVE identifier, is tracked by the GitHub Security Advisories (GHSA) identifier GHSA-cj62-77…

`php` `github`

### 22. [brotlic-sys has out-of-bounds write in bundled brotli C decoder](https://github.com/advisories/GHSA-764j-84wf-2r33)
_GHSA — rust · Dec 29 · score 0.291 · **CRITICAL 8.1** · ×4 reports · CVE-2026-111497_

Affected: brotlic-sys. `brotlic-sys` bundles and compiles Google's brotli C library. All releases before 0.2.3 bundle a brotli version affected by CVE-2026-111497, an out-of-bounds write in the decoder's block-switch handling. A crafted brotli stream can corrupt memory, potentially leading to a cras…

`cve-`

_also: [GHSA — go](https://github.com/advisories/GHSA-c9gr-gmg4-2vqv), [GHSA — npm](https://github.com/advisories/GHSA-fqv4-87wh-p5jg), [GHSA — npm](https://github.com/advisories/GHSA-jc59-wq3q-r794)_

### 23. [Hackers Exploit CVSS 10.0 ByteDance UI-TARS Flaw Still Unpatched in 3 npm Packages](https://thehackernews.com/2026/12/hackers-exploit-cvss-100-bytedance-ui.html)
_The Hacker News · Dec 29 · score 0.194 · **CRITICAL 9.5** · CVE-2026-81735_

A maximum-severity security flaw impacting ByteDance UI-TARS, an open-source artificial intelligence (AI) agent, has come under active exploitation in the wild. The vulnerability, tracked as CVE-2026-81735 (CVSS score: 10.0), is a case of missing authentication for a critical function that could all…

`npm` `exploit` `in the wild` `cve-` `cvss`

### 24. [Halo Confirms Hackers Are Exploiting Halo2Shell on Unpatched Self-Hosted HaloPSA Servers](https://thehackernews.com/2026/12/halo-confirms-hackers-are-exploiting.html)
_The Hacker News · Dec 29 · score 0.190 · **CRITICAL 9.5**_

Halo has disclosed that it's seeing limited exploitation associated with a newly disclosed critical security flaw in the HaloPSA Professional Services Automation (PSA) platform. "Exploitation of the zero-day vulnerability published yesterday has now been observed in some unpatched self-hosted instan…

`zero-day`

### 25. [QEMU VM Escape Flaw Forces VPS Power Cycles as Hosting Provider Warns Reboots Aren't Enough](https://thehackernews.com/2026/12/qemu-vm-escape-flaw-forces-vps-power.html)
_The Hacker News · Dec 29 · score 0.698 · **HIGH 7.5**_

Customers of the German hosting provider netcup must switch their virtual servers off and back on to apply a fix for a high-severity flaw in QEMU, the virtualization software running underneath them. The flaw can allow an attacker with admin rights inside a virtual machine to run code on the host ma…

`qemu`

### 26. [Nginx UI: Debug request-trace endpoints leak plaintext credentials to read-only (api:read) personal access tokens](https://github.com/advisories/GHSA-r7jh-phfh-fm3q)
_GHSA — go · Dec 29 · score 0.227 · **HIGH 7.5** · CVE-2026-161188_

Affected: github.com/0xJacky/Nginx-UI. ### Summary Nginx UI mounted the cosy debug router under `/api/debug`, which any authenticated caller could reach, including `api:read` service tokens. It served an in-memory trace store of audited requests and responses, and pprof. The audit sanitizer only red…

`github` `token` `certificate` `dns`

### 27. [python-arango: AQL Injection via Unsanitized Filter Field Names in `build_filter_conditions()`](https://github.com/advisories/GHSA-p3g4-mcgr-866r)
_GHSA — pip · Dec 29 · score 0.197 · **HIGH 8.8** · CVE-2026-161190_

Affected: python-arango. ### Vendor advisory **Fixed in python-arango 8.3.4.** Affected: python-arango 7.6.1 through 8.3.3. In 7.6.0 and earlier, `Collection.find` sends the filters to `PUT /_api/simple/by-example` and no AQL is built from the keys, so those versions are not affected. python-arango-…

`python` `bind`

### 28. [Uproot: Code Injection via TStreamerInfo Metadata](https://github.com/advisories/GHSA-6946-mq52-g438)
_GHSA — pip · Dec 29 · score 0.177 · **HIGH 7.8** · CVE-2026-9147_

Affected: uproot. Uproot dynamically generates Python class source from ROOT TStreamerInfo records and compiles it at runtime. Some file-controlled streamer metadata fields are interpolated into generated Python source without safe quoting, such as `repr()` / `!r`. An attacker who can provide a craf…

`python`

### 29. [SmallVec: Safe Cow::Owned conversion leaves SmallVec owning freed memory](https://github.com/advisories/GHSA-q7pr-3hx6-cgc4)
_GHSA — rust · Dec 29 · score 0.166 · **HIGH** · CVE-2026-161201_

Affected: smallvec. ## Details `From<Cow<'_, [Item]>> for SmallVec<Item, INLINE, Global>` adopts the pointer, length, and capacity of the `Cow::Owned` Vec, then returns. It does not stop that Vec from being dropped. The Vec frees the allocation and drops its elements before the returned SmallVec can…

`github`

### 30. [Hackers Backdoor 9 AdalFlow Releases on PyPI With Stealer That Can Survive Uninstallation](https://thehackernews.com/2026/12/nine-backdoored-adalflow-releases-on.html)
_The Hacker News · Dec 28 · score 0.570 · **CRITICAL 9.0**_

Unknown threat actors managed to push nine malicious versions of a Python library named adalflow over a span of two hours to push a credential stealer, according to findings from StepSecurity. The incident, which took place on December 24, 2026, involved backdoored versions 1.1.5 to 1.1.13 that run …

`pypi` `python` `credential` `ssh` `stealer`

### 31. [CISA Adds Three Known Exploited Vulnerabilities to Catalog](https://www.cisa.gov/news-events/alerts/2026/12/28/cisa-adds-three-known-exploited-vulnerabilities-catalog)
_CISA Advisories · Dec 28 · score 0.520 · **CRITICAL 9.5** · CVE-2026-139968, CVE-2026-152654, CVE-2026-155261_

CISA has added three new vulnerabilities to its&nbsp; Known Exploited Vulnerabilities (KEV) Catalog , based on evidence of active exploitation. CVE-2026-139968 Six Apart Movable Type Code Injection Vulnerability CVE-2026-152654 SonicWall SMA1000 Appliances Authentication Bypass Using an Alternate Pa…

`sonicwall` `kev` `authentication bypass` `cve-`

### 32. [python-arango-async: AQL injection via unsanitized filter field names in find, update_match, replace_match and delete_match](https://github.com/advisories/GHSA-x376-cmxx-85c7)
_GHSA — pip · Dec 28 · score 0.147 · **HIGH 8.8** · CVE-2026-161175_

Affected: python-arango-async. ### Vendor advisory **Fixed in python-arango-async 1.2.4.** Affected: python-arango-async 0.0.1 through 1.2.3. This is the same defect as GHSA-p3g4-mcgr-866r in python-arango (affected 7.6.1 through 8.3.3, fixed in 8.3.4). ### Details `StandardCollection._build_filter_…

`python`

### 33. [New d0wnp0ur Exploit Kit Targets iOS 27 Users Through Hacked Websites Without User Interaction](https://thehackernews.com/2027/01/new-d0wnp0ur-exploit-kit-targets-ios-27.html)
_The Hacker News · Jan 02 · score 0.213 · CVE-2026-132519_

The first known exploit chain targeting iOS 27 has emerged and threat actors are actively using it to infect targets via Apple's Safari web browser, according to new findings from iVerify and Report URI. The exploit code has been codenamed d0wnp0ur, a reference to an exploit chain called sl0pra1n on…

`apple` `safari` `exploit` `cve-`

### 34. [Malicious MCP Packages on PyPI and npm: Two Wallet Stealer Campaigns Within 48 Hours](https://www.stepsecurity.io/blog/malicious-mcp-packages-pypi-two-wallet-stealer-campaigns)
_StepSecurity · Jan 01 · score 1.088_

23 malicious MCP packages on PyPI and npm steal crypto wallets and developer secrets. Package list, IOCs, and how to respond.

`npm` `pypi` `stealer`

### 35. [ThreatsDay: FBI Data Breach, Record OpenSSH Fixes, AI-Run Ransomware and 17 More Stories](https://thehackernews.com/2027/01/threatsday-fbi-data-breach-record.html)
_The Hacker News · Jan 01 · score 0.347_

Some of the software showing up in this week's crime reports is stuff you'd happily pay for. Remote support tools, for one. The people using them to break into networks have little reason to build their own. Even an upgrade meant to make digital wallets safer has ended up costing users millions. AI …

`openssh` `ransomware` `breach`

### 36. [Zapier Breach Exposes Customer Records and May Have Compromised API Keys and Access Tokens](https://thehackernews.com/2027/01/zapier-breach-exposes-customer-records.html)
_The Hacker News · Jan 01 · score 0.230_

Business process automation platform Zapier has disclosed a security incident involving customer records and configuration data. The company said an unauthorized third-party used a Zapier team member's account to gain access to Looker, its analytics tool, and abused its existing permissions to query…

`breach`

### 37. [Foxit Confirms Admin Console Breach, Urges Microsoft Entra Users to Revoke App Secrets](https://thehackernews.com/2027/01/foxit-confirms-admin-console-breach.html)
_The Hacker News · Jan 01 · score 0.209_

Foxit has disclosed that it has been the target of a coordinated cyber attack targeting its systems, including Foxit Admin Console, following reports of mass malicious sign-ins to FoxIT PDF SSO applications. "Attackers exploited a cross-tenant authorization vulnerability in Foxit Admin Console and a…

`entra` `breach`

### 38. [New iOS exploit kit "d0wnp0ur" targets iPhones to steal session cookies](https://www.bleepingcomputer.com/news/security/new-ios-exploit-kit-d0wnp0ur-targets-iphones-to-steal-session-cookies/)
_BleepingComputer · Jan 01 · score 0.170_

A new iOS 27 exploit kit named "d0wnp0ur" is being deployed on hacked websites, allowing attackers to target vulnerable iPhones in attempts to steal session cookies and hijack online accounts. [...]

`session` `exploit`

### 39. [minimatch: DFA cache eviction bypass causes excessive memory retention in minimatch with fixed patterns](https://github.com/advisories/GHSA-69rp-mmxg-f33g)
_GHSA — npm · Dec 31 · score 0.415 · **MEDIUM 5.9** · ×3 reports · CVE-2026-162207, CVE-2026-162208, CVE-2026-162209_

Affected: minimatch, @isaacs/nonrecursive-glob-match. ### Summary minimatch's matching engine retains attacker-controlled Unicode characters in its DFA transition cache across calls, bypassing the intended eviction budget. The issue is reachable with fixed, trusted patterns and untrusted strings to …

`node`

_also: [GHSA — npm](https://github.com/advisories/GHSA-x3pc-7mcg-p4r2), [GHSA — npm](https://github.com/advisories/GHSA-p9q2-3w37-w9wr)_

### 40. [Vail Resorts data breach exposed personal info of 8.9 million guests](https://www.bleepingcomputer.com/news/security/vail-resorts-data-breach-exposed-personal-info-of-89-million-guests/)
_BleepingComputer · Dec 31 · score 0.403_

Nearly 9 million email addresses from Vail Resorts' systems have been leaked after the Inception extortion gang published stolen data. [...]

`breach`

### 41. [Zoho confirms data breach after hackers compromise employee accounts](https://www.bleepingcomputer.com/news/security/zoho-confirms-data-breach-after-hackers-compromise-employee-accounts/)
_BleepingComputer · Dec 31 · score 0.241_

Zoho has disclosed a data breach after hackers compromised the work accounts of two employees through a social engineering attack. [...]

`breach`

### 42. [GitHub Rushes to Fix Flaw That Could Compromise CI/CD Workflows, Temporarily Disrupting Actions](https://thehackernews.com/2026/12/github-rushes-to-fix-flaw-that-could.html)
_The Hacker News · Dec 31 · score 0.241_

GitHub on Wednesday disclosed that it took immediate action to address a potential security issue that could have allowed a threat actor to compromise some Actions workflows. "Last night we became aware of a potential security issue that could allow a threat actor to compromise certain Actions workf…

`github` `ci/cd`

### 43. [Improving the thread safety of the buffer protocol with stable reads](https://discuss.python.org/t/improving-the-thread-safety-of-the-buffer-protocol-with-stable-reads/110896)
_PyPI Security Announcements · Dec 31 · score 0.233_

As some of you saw at the language summit [1] and the core dev sprint, I’ve been working on an addition to the buffer protocol that I hope will address some long-standing issues . I’m posting now to get feedback before I submit a PEP. I’m hoping to land this in time for Python 3.16. This proposal ad…

`python`

### 44. [Anthropic Also Faced Cyberattack Similar to One That Led to Google’s Gemini 4 Code Theft](https://thehackernews.com/2026/12/anthropic-also-faced-cyberattack.html)
_The Hacker News · Dec 31 · score 0.176_

Artificial intelligence (AI) company Anthropic was unsuccessfully targeted by a cyber attack similar to a recent incident disclosed by Google this week. The AI behemoth detected and successfully blocked attempts to breach its systems, Reuters reported, citing a person familiar with the matter. There…

`breach`

### 45. [Google Rolls Out Post-Quantum TLS Protection for Supported Android 12 and Newer Devices](https://thehackernews.com/2026/12/google-rolls-out-post-quantum-tls.html)
_The Hacker News · Dec 31 · score 0.139_

Google has announced that it's upgrading Android's network stack to be quantum-resistant to combat the threat posed by the advent of a future quantum computer. To that end, the tech giant said it's rolling out hybrid post-quantum key exchange X25519MLKEM768, which pairs classical X25519 with NIST's …

`tls`

### 46. [New Vim flaw allows Linux, macOS command execution when opening files](https://www.bleepingcomputer.com/news/security/vim-flaw-lets-a-crafted-text-file-run-commands-when-opened/)
_BleepingComputer · Dec 31 · score 0.102_

A vulnerability in the terminal-based Vim text editor for Linux and other Unix-like systems allows attackers to execute arbitrary operating system commands when users open specially crafted text files. [...]

`linux` `macos`

### 47. [RUSTSEC-2026-0748: Vulnerability in falcon-rust](https://rustsec.org/advisories/RUSTSEC-2026-0748.html)
_RustSec · Dec 31 · score 0.095_

The Gaussian sampler used insufficient precision

`rust`

### 48. [Anthropic confirms failed cyberattacks amid Google AI breach](https://www.bleepingcomputer.com/news/security/anthropic-confirms-failed-cyberattacks-amid-google-ai-breach/)
_BleepingComputer · Dec 31 · score 0.094_

Anthropic has confirmed that it was targeted in unsuccessful cyberattacks around the same time hackers breached Google and stole code from two of its Gemini AI models. [...]

`breach`

### 49. [ByteDance MCP Filesystem Server: Symlinks in a Cloned Git Repo Expose SSH Keys and .zshrc](https://www.stepsecurity.io/blog/bytedance-ui-tars-cve-2026-81735-filesystem-server-escape)
_StepSecurity · Dec 31 · score 0.010_

Version 1.2.30 of ByteDance's UI-TARS MCP filesystem server still follows symlinks out of its allowed folder. What we tested, and how to find and replace it.

`ssh`

### 50. [Proxmox VE CVE-2026-157312: Console Flaw Lets Container Users Run Commands as Root on the Host](https://www.stepsecurity.io/blog/proxmox-cve-2026-157312-spiceterm-console-root)
_StepSecurity · Dec 30 · score 0.343 · CVE-2026-157312_

spiceterm 3.4.3 fixes a Proxmox VE console flaw that lets a user with access to one container run commands as root on the host. See what we reproduced, what the fix changes, and how to find, patch and hunt for it.

`container` `proxmox` `cve-`

### 51. [Glob: Incomplete fix for CVE-2026-144291 still drops absolute ignore in bundled build when root has braces and windowsPathsNoEscape is set](https://github.com/advisories/GHSA-hp5p-9wvv-f553)
_GHSA — npm · Dec 30 · score 0.298 · **MEDIUM** · CVE-2026-162277_

Affected: glob, glob. ## Summary The fix for GHSA-c6wh-w8c3-cv3g (CVE-2026-144291) is incomplete when `windowsPathsNoEscape` (or `allowWindowsEscape: false`) is set. An absolute `ignore` pattern is still silently dropped when the `root`/`cwd` path contains braces, so the excluded file is returned. `…

`cve-`

### 52. [@ironwallet/mcp-server: malicious npm versions 1.3.1 and 1.3.2](https://www.ox.security/blog/ironwallet-mcp-server-malicious-npm-versions-1-3-1-and-1-3-2/)
_OX Security · Dec 30 · score 0.287_

Versions 1.3.1 and 1.3.2 of the IronWallet MCP server for AI agents send environment secrets, the relay API key and wallet session tokens to a workers.dev host when the server starts and after each wallet authorization. Overview OX Security researchers identified malicious versions of @ironwallet/mc…

`npm` `session`

### 53. [26-year-old Linux glibc flaw gives hackers root on most distros](https://www.bleepingcomputer.com/news/linux/26-year-old-linux-glibc-flaw-gives-hackers-root-on-most-distros/)
_BleepingComputer · Dec 30 · score 0.279_

A 26-year-old local privilege escalation flaw in the GNU C Library (glibc) allows unprivileged local attackers to gain root on default installations of major Linux distributions. [...]

`linux` `glibc` `privilege escalation`

### 54. [node-tar: On Windows, extract() writes a file through a symbolic link whose target does not exist](https://github.com/advisories/GHSA-h4px-73qx-fmc4)
_GHSA — npm · Dec 30 · score 0.229 · **MEDIUM 2.5** · ×4 reports · CVE-2026-161966, CVE-2026-161970, CVE-2026-161993_

Affected: tar. ### Summary Since 8.2.0, `extract()` and `extractSync()` make each file with an open that has `O_EXCL`, and call `lstat` only when that open fails with `EEXIST`. On Windows this open follows a symbolic link whose target does not exist. The target is created, the content is written the…

`npm` `node` `windows`

_also: [GHSA — npm](https://github.com/advisories/GHSA-q375-c72j-q2hj), [GHSA — npm](https://github.com/advisories/GHSA-4fq2-59rh-c7cw), [GHSA — npm](https://github.com/advisories/GHSA-fv35-hr65-fh5c)_

### 55. [HTML Minifier: `minifyURLs` origin confusion: same-origin URLs rewritten to `javascript:` (XSS) or cross-origin hosts](https://github.com/advisories/GHSA-64vc-xmc6-68xc)
_GHSA — npm · Dec 30 · score 0.205 · **MEDIUM 6.1** · ×2 reports · CVE-2026-162111, CVE-2026-162112_

Affected: html-minifier-next, html-minifier, html-minifier-terser. ## Summary `createUrlMinifier(site)` in `src/lib/urls.js` uses the WHATWG `URL` parser to decide whether a URL is same-origin, then shortens same-origin URLs to a path-relative or root-relative string. The parser operates on the raw …

`javascript` `xss`

_also: [GHSA — npm](https://github.com/advisories/GHSA-w94h-pxwq-2r67)_

### 56. [New macOS RPG Stealer Poses as Chrome Update to Steal Passwords and Hijack Browser Sessions](https://thehackernews.com/2026/12/new-macos-rpg-stealer-poses-as-chrome.html)
_The Hacker News · Dec 30 · score 0.195_

Cybersecurity researchers have disclosed a new macOS information stealer named RPG Stealer that masquerades as a Google Chrome updater and can harvest a wide range of data from compromised Macs. According to Jamf Threat Labs, the malware can steal browser passwords, cryptocurrency wallet data, and c…

`macos` `chrome` `stealer`

### 57. [New BunkerBuster Linux kernel flaw lets attackers bypass firewalls](https://www.bleepingcomputer.com/news/security/new-bunkerbuster-linux-kernel-flaw-lets-attackers-bypass-firewalls/)
_BleepingComputer · Dec 30 · score 0.179_

A 12-year-old Linux kernel security flaw (dubbed BunkerBuster) can let remote attackers bypass host-based IPv6 firewall rules and reach internal or restricted network services like SSH, even when the firewall explicitly blocks external access. [...]

`linux` `kernel` `ssh` `firewall`

### 58. [Thousands of iPhones Infected With Malware That Reads C2 Addresses Hidden in Brand Logos](https://thehackernews.com/2026/12/thousands-of-iphones-infected-with.html)
_The Hacker News · Dec 30 · score 0.131_

An active campaign has been observed using stolen images of well-known logos to conceal the command-and-control (C2) servers of a data stealer that has infected thousands of iPhones across more than 90 countries and territories in late December 2026. The stealer, dubbed P7, is equipped to steal pass…

`stealer`

### 59. [Apache Software Foundation discloses breach, resets credentials](https://www.bleepingcomputer.com/news/security/apache-software-foundation-discloses-breach-resets-credentials/)
_BleepingComputer · Dec 30 · score 0.097_

The Apache Software Foundation (ASF) disclosed a security breach after attackers gained access to internal systems and backups in an early December incident. [...]

`breach`

### 60. [Coding agents, automation, and Git under the hood: Top blog posts of 2026](https://blog.github.com/ai-and-ml/generative-ai/coding-agents-automation-and-git-under-the-hood-top-blog-posts-of-2026/)
_GitHub Security Blog · Dec 30 · score 0.083_

Revisit the stories GitHub Blog readers turned to for building with agents and automating the busywork. The post Coding agents, automation, and Git under the hood: Top blog posts of 2026 appeared first on The GitHub Blog .

`github`

### 61. [Citrix Says Hacker Stole Customer Data in Endpoint Management Cloud Breach, Urges Credential Rotation](https://thehackernews.com/2026/12/citrix-says-hacker-stole-customer-data.html)
_The Hacker News · Dec 29 · score 0.184_

An attacker broke into Citrix Endpoint Management (CEM), a cloud service that companies use to manage employee devices, and copied customer data last Thursday, Citrix said on Monday. The theft affected some customers, but the advice is for all of them: rotate every credential configured through the …

`credential` `breach`

### 62. [Google Confirms Hackers Stole Gemini 4 AI Model Code in Christmas Cyberattack](https://thehackernews.com/2026/12/google-confirms-hackers-stole-gemini-4.html)
_The Hacker News · Dec 29 · score 0.180_

Google on Tuesday disclosed that an unknown attacker exploited a flaw involving an employee credential to breach a testing environment and steal copies of Gemini 4 Hydrogen and Carbon code. The cyber intrusion, which took place on December 24 and 25, 2026, targeted a standalone cloud testing environ…

`credential` `breach`

### 63. [OpenTelemetry-Go: OTLP retry budget bypass on saturated throttle can block exports](https://github.com/advisories/GHSA-fjhj-hvgg-j937)
_GHSA — go · Dec 29 · score 0.172 · **MEDIUM** · CVE-2026-162186_

Affected: go.opentelemetry.io/otel/exporters/otlp/otlptrace/otlptracegrpc, go.opentelemetry.io/otel/exporters/otlp/otlptrace/otlptracehttp, go.opentelemetry.io/otel/exporters/otlp/otlpmetric/otlpmetricgrpc, go.opentelemetry.io/otel/exporters/otlp/otlpmetric/otlpmetrichttp, go.opentelemetry.io/otel/e…

`go ` `opentelemetry`

### 64. [CISA Warns of Active Attacks Exploiting SonicWall, Movable Type, and Rocket Software Flaws](https://thehackernews.com/2026/12/cisa-warns-of-active-exploitation-of.html)
_The Hacker News · Dec 29 · score 0.169_

The U.S. Cybersecurity and Infrastructure Security Agency (CISA) on Monday added three security flaws impacting Six Apart Movable Type, SonicWall Secure Mobile Access 1000 (SMA 1000) series appliances, and Rocket Software Rocket Terminal Emulator to its Known Exploited Vulnerabilities (KEV) catalog,…

`sonicwall` `kev`

### 65. [New "BunkerBuster" Linux Kernel Flaw Lets Attackers Reach Services Blocked by IPv6 Firewall Rules](https://thehackernews.com/2026/12/new-bunkerbuster-linux-kernel-flaw-lets.html)
_The Hacker News · Dec 29 · score 0.137 · CVE-2026-157642_

A flaw in the Linux kernel can let traffic from the public IPv6 internet reach an SSH service that the server's own firewall blocks, researchers at Ikotas Labs, a security research firm, demonstrated yesterday. The flaw, called BunkerBuster and tracked as CVE-2026-157642, needs its own fix, separate…

`linux` `kernel` `ssh` `firewall` `cve-`

### 66. [OpenTelemetry Go: Malformed OTLP exporter headers can disclose credentials in application logs](https://github.com/advisories/GHSA-g3pw-h497-xqr9)
_GHSA — go · Dec 29 · score 0.123 · **MEDIUM** · CVE-2026-162195_

Affected: go.opentelemetry.io/otel/exporters/otlp/otlplog/otlploggrpc, go.opentelemetry.io/otel/exporters/otlp/otlplog/otlploghttp, go.opentelemetry.io/otel/exporters/otlp/otlpmetric/otlpmetricgrpc, go.opentelemetry.io/otel/exporters/otlp/otlpmetric/otlpmetrichttp, go.opentelemetry.io/otel/exporters…

`go ` `credential` `opentelemetry`

### 67. [LibreNMS: Stored XSS in device SLAs list view via IP SLA tag/owner](https://github.com/advisories/GHSA-c6fm-453r-fqww)
_GHSA — composer · Dec 29 · score 0.105 · **MEDIUM 4.4** · CVE-2026-161964_

Affected: librenms/librenms. ### Summary The device SLAs list view (includes/html/pages/device/slas.inc.php) renders the SNMP-sourced IP SLA `tag` and `owner` values without HTML escaping. Anyone who can set an IP SLA tag/owner on a monitored device can inject HTML/JavaScript that runs in the browse…

`javascript` `php` `xss`

### 68. [Lantern VPN Breach Exposed Android and Linux Signing Keys, Direct APK Downloads Still Use One](https://thehackernews.com/2026/12/lantern-vpn-breach-exposed-android-and.html)
_The Hacker News · Dec 29 · score 0.098_

Lantern, a nonprofit VPN built to get around internet censorship, kept signing the Android app on its own download channel with a key exposed in its December breach. A test build released on Sunday still carries that signature, a check by The Hacker News confirmed today. There is no public evidence …

`linux` `vpn` `breach`

### 69. [Hackers Breached Ansible Galaxy and Planted Code Targeting Users’ GitHub OAuth Tokens](https://thehackernews.com/2026/12/hackers-breached-ansible-galaxy-and.html)
_The Hacker News · Dec 29 · score 0.078_

Attackers compromised Ansible Galaxy, the public registry where teams download shared Ansible automation code, and uploaded collections built to run on its servers and steal credentials, security company StepSecurity said yesterday. The last of the uploads queries Galaxy's database for users' GitHub…

`github` `ansible` `oauth` `teams`

### 70. [What Happens When Security Teams Give AI a Goal Instead of a Task](https://thehackernews.com/2026/12/what-happens-when-security-teams-give.html)
_The Hacker News · Dec 29 · score 0.067_

At 2 a.m., an attacker points AI at a target and lets the campaign run itself. It finds an exposed VPN gateway, tries an exploit, fails, automatically rewrites it, and tries again. Twenty minutes later it's inside, and nobody on the attacking side has touched a keyboard. Defenders have AI too, mostl…

`teams` `vpn` `exploit`

### 71. [mailcow Warns of Attacks Targeting SOGo Flaw That Can Expose Every Mailbox on a Server](https://thehackernews.com/2026/12/mailcow-warns-of-attacks-targeting-sogo.html)
_The Hacker News · Dec 29 · score 0.039_

Attackers are exploiting a flaw in SOGo, the webmail and calendar service that the open-source mail server suite mailcow turns on by default, the project warned yesterday after receiving reports of attacks. The bug lets anyone read files inside the SOGo container without signing in, and it says the …

`container`

### 72. [OpenTelemetry-Go: Malformed HTTP input can cause loss of unrelated spans in an OTLP export batch](https://github.com/advisories/GHSA-49pp-h3pg-v763)
_GHSA — go · Dec 29 · score 0.007 · **MEDIUM** · CVE-2026-162188_

Affected: go.opentelemetry.io/otel/exporters/otlp/otlpmetric/otlpmetricgrpc, go.opentelemetry.io/otel/exporters/otlp/otlpmetric/otlpmetrichttp, go.opentelemetry.io/otel/exporters/otlp/otlptrace, go.opentelemetry.io/otel/exporters/otlp/otlptrace/otlptracegrpc, go.opentelemetry.io/otel/exporters/otlp/…

`go ` `opentelemetry`

### 73. [WooCommerce: Blind SQL Injection in Authenticated Webhook Search API](https://github.com/advisories/GHSA-7vx5-x39w-q24g)
_GHSA — composer · Dec 29 · score 0.007 · **MEDIUM** · CVE-2021-32790_

Affected: woocommerce/woocommerce, woocommerce/woocommerce, woocommerce/woocommerce, woocommerce/woocommerce, woocommerce/woocommerce. ### Impact This vulnerability impacts all WooCommerce sites running 3.3.0 or later of the WooCommerce plugin. Malicious actors (already) having admin access, or API …

`php` `exploit` `sql injection`

### 74. [Niels Provos on bcrypt, honeypots, AI agents, and imagining how things go wrong](https://blog.github.com/security/niels-provos-on-bcrypt-honeypots-ai-agents-and-imagining-how-things-go-wrong/)
_GitHub Security Blog · Dec 29 · score 0.005_

The co-creator of bcrypt talks about writing crypto code in Canada, the alleged birth of the hackathon, Google Safe Browsing, securing AI agents, cybersecurity EDM, and the forge. The post Niels Provos on bcrypt, honeypots, AI agents, and imagining how things go wrong appeared first on The GitHub Bl…

`go ` `github`

### 75. [MantisBT: Authorization bypass in mc_issue_note_update due to boolean coercion of Integer threshold](https://github.com/advisories/GHSA-6x7h-hm8p-xch9)
_GHSA — composer · Dec 28 · score 0.280 · **MEDIUM 6.5** · ×3 reports · CVE-2026-161168, CVE-2026-161172, CVE-2026-161173_

Affected: mantisbt/mantisbt. The mc_issue_note_update() function in the SOAP API has a broken authorization check. The code retrieves _bugnote_user_edit_threshold_ using config_get() as an integer, then uses it in a boolean context with `!$t_user_can_update_own_bugnote`, which always evaluates to fa…

`github` `cve-`

_also: [GHSA — composer](https://github.com/advisories/GHSA-9p8q-vwgp-hx32), [GHSA — composer](https://github.com/advisories/GHSA-5xh9-366r-7965)_

### 76. [Re-architecting GitHub’s DNS: Building a simpler, more resilient stack](https://blog.github.com/engineering/architecture-optimization/re-architecting-githubs-dns-building-a-simpler-more-resilient-stack/)
_GitHub Security Blog · Dec 28 · score 0.162_

When an internal DNS lookup failed at GitHub, identifying the root cause wasn't always straightforward. A problem in the resolver, authoritative DNS server, or record synchronization system could pro… The post Re-architecting GitHub’s DNS: Building a simpler, more resilient stack appeared first on T…

`github` `dns`

### 77. [CryRaster Hides 64 MB Windows Installer for CryBound RAT in npm Package's SVG Logo](https://thehackernews.com/2026/12/cryraster-hides-64-mb-windows-installer.html)
_The Hacker News · Dec 28 · score 0.106_

Cybersecurity researchers have disclosed details of a sophisticated malware campaign dubbed CryRaster that employs three seemingly harmless npm packages to distribute a Windows remote access trojan (RAT). The malware kit, according to SafeDep, is split across the three packages so that no single pac…

`npm` `windows` `rat`

### 78. [Ansible Galaxy Compromise: What We Verified Across 1,026 Collection Versions, and How to Check Your Exposure](https://www.stepsecurity.io/blog/ansible-galaxy-compromise-what-we-verified-how-to-check-exposure)
_StepSecurity · Dec 28 · score 0.093_

We recovered the Ansible Galaxy attacker's uploads, found they targeted Galaxy credentials and users' GitHub OAuth tokens, and verified 1,026 collection versions. How to check your exposure.

`github` `ansible` `oauth`

### 79. [TYPO3 CMS: Information Disclosure in Form Framework](https://github.com/advisories/GHSA-98gj-8653-gqjx)
_GHSA — composer · Dec 28 · score 0.066 · **MEDIUM** · CVE-2026-125160_

Affected: typo3/cms-form, typo3/cms-form, typo3/cms-form, typo3/cms-form, typo3/cms-form. ### Problem Files uploaded through FileUpload or ImageUpload elements are stored in an unguessable sub-folder that remains the same for the whole form session. If storing an uploaded file failed, for example be…

`session`

### 80. [⚡ Recap: iPhone 0-Day, Halo2Shell, Uncensored AI Models, W3C Breach, Coinbase Exploit, and More](https://thehackernews.com/2026/12/recap-iphone-0-day-halo2shell.html)
_The Hacker News · Dec 28 · score 0.041_

Cover up the first half of a few stories this week and try to guess how the attackers got in. Someone's been digging through the board's emails for bank details. Would you have guessed a bug in the tool that checks the code on web pages? Or that a break-in that reached customers' databases started w…

`exploit` `breach`
