# feedrank — 2026-12-26

_80 items, 5d window._

### 1. [AdalFlow Compromised on PyPI: Versions 1.1.5 to 1.1.13 Ship a Credential Stealer That Runs on Import](https://www.stepsecurity.io/blog/adalflow-pypi-supply-chain-attack)
_StepSecurity · Dec 25 · score 1.510 · **CRITICAL 9.0**_

StepSecurity detected a malicious release of AdalFlow, a Python framework for building LLM applications, within minutes of publication. The attacker went on to publish nine backdoored versions, 1.1.5 to 1.1.13. Importing any of them downloads and runs a credential stealer that targets AI API keys, c…

`pypi` `python` `credential` `ssh` `stealer`

### 2. [Adminer Fixes Critical Pre-Auth RCE Flaw, But Official Docker Image Still Ships Vulnerable Version](https://thehackernews.com/2026/12/adminer-fixes-critical-pre-auth-rce.html)
_The Hacker News · Dec 25 · score 0.253 · **CRITICAL 9.5**_

Adminer has released version 6.3.4 to close a critical flaw that allowed a visitor without an account to run code on the web server via the login page. The attack goes through the database management tool's PostgreSQL connection code. Its maintainer rates the flaw 9.8 out of 10 in a security advisor…

`docker` `postgresql` `rce`

### 3. [Google Uncovers Linux Backdoor Hidden in Anacron Package Shipped with Ubuntu and Debian](https://thehackernews.com/2026/12/google-uncovers-linux-backdoor-hidden.html)
_The Hacker News · Dec 25 · score 0.578 · **HIGH 8.5**_

Cybersecurity researchers have disclosed details of a backdoor inserted into Debian's anacron that's capable of running a small, preselected payload with root privileges. The modification, which originally occurred in December 2025, affects versions 2.3-46 through 2.3-53, Google security researcher …

`linux` `ubuntu` `debian` `backdoor`

### 4. [Google finds year-old Anacron backdoor affecting Debian, Ubuntu, Kali Linux](https://www.bleepingcomputer.com/news/security/google-finds-year-old-anacron-backdoor-affecting-debian-ubuntu-kali-linux/)
_BleepingComputer · Dec 25 · score 0.271 · **HIGH 8.5**_

Google security researchers discovered a backdoor planted a year ago in Debian's Anacron packages that could let threat actors with limited access to a Linux system elevate their privileges to root. [...]

`linux` `ubuntu` `debian` `backdoor`

### 5. [Lazarus Deploys Rewritten BLINDINGCAN With Tools to Decrypt Chrome and Edge Passwords](https://thehackernews.com/2026/12/lazarus-deploys-rewritten-blindingcan.html)
_The Hacker News · Dec 25 · score 0.135 · **HIGH 8.5**_

Cybersecurity researchers have identified a new generation of a backdoor called BLINDINGCAN that has been put to use by the North Korea-linked Lazarus Group (aka Hidden Cobra), targeting a machine in Japan in November 2026. "It keeps the command set and response formats of earlier builds, but its co…

`chrome` `edge` `backdoor`

### 6. [CISA Adds Four Known Exploited Vulnerabilities to Catalog](https://www.cisa.gov/news-events/alerts/2026/12/23/cisa-adds-four-known-exploited-vulnerabilities-catalog)
_CISA Advisories · Dec 24 · score 1.279 · **CRITICAL 9.5** · ×2 reports · CVE-2026-125615, CVE-2026-144980, CVE-2026-156441_

CISA has added four new vulnerabilities to its Known Exploited Vulnerabilities (KEV) Catalog , based on evidence of active exploitation.&nbsp; CVE-2026-125615 Six Apart Movable Type OS Command Injection Vulnerability&nbsp; CVE-2026-144980 Six Apart Movable Type Observable Discrepancy Vulnerability&n…

`kev` `cve-`

_also: [The Hacker News](https://thehackernews.com/2026/12/hackers-exploit-two-quantum-catdv-zero.html)_

### 7. [PaperCut Warns of Active Exploitation of Multiple Unpatched Flaws in Internet-Facing NG/MF Servers](https://thehackernews.com/2026/12/papercut-warns-of-ai-generated-attacks.html)
_The Hacker News · Dec 24 · score 0.634 · **CRITICAL 9.0**_

PaperCut has warned that threat actors are actively exploiting multiple zero-day vulnerabilities in internet-facing instances of its NG/MF print management software through what it describes as artificial intelligence (AI)-generated, multi-step attacks. The software company said it has received conf…

`zero-day`

### 8. [Attackers Exploit 3 Critical Trellix HX Flaws, Including a CVSS 10.0 Command Execution Flaw](https://thehackernews.com/2026/12/attackers-exploit-3-critical-trellix-hx.html)
_The Hacker News · Dec 24 · score 0.423 · **CRITICAL 9.5** · CVE-2026-107101_

Multiple security vulnerabilities impacting Trellix HX appliances have come under active exploitation, European cybersecurity agencies have warned. The three critical-severity security flaws are listed below - CVE-2026-107101 (CVSS score: 9.2) - An authentication bypass via host header injection vul…

`exploit` `authentication bypass` `cve-` `cvss`

### 9. [PaperCut NG, MF servers targeted in AI-assisted zero-day attacks](https://www.bleepingcomputer.com/news/security/papercut-ng-mf-servers-targeted-in-ai-assisted-zero-day-attacks/)
_BleepingComputer · Dec 24 · score 0.250 · **CRITICAL 9.0**_

Printing software company PaperCut is warning that hackers are using AI tools to exploit complex chains of vulnerabilities in internet-facing NG and MF servers. [...]

`zero-day` `exploit`

### 10. [MongoDB warns of critical flaw enabling admin password resets](https://www.bleepingcomputer.com/news/security/critical-mongodb-ops-manager-flaw-lets-hackers-reset-admin-passwords/)
_BleepingComputer · Dec 24 · score 0.200 · **CRITICAL 9.5**_

MongoDB warned of a critical Ops Manager vulnerability that could let attackers reset the Global Owner account password and gain full admin privileges. [...]

`mongodb`

### 11. [ServiceNow warns of AI Platform zero-day exploited in attacks](https://www.bleepingcomputer.com/news/security/servicenow-warns-of-ai-platform-zero-day-exploited-in-attacks/)
_BleepingComputer · Dec 23 · score 0.541 · **CRITICAL 9.5**_

ServiceNow warned customers to patch a critical-severity zero-day vulnerability in its AI Platform that threat actors have been exploiting in the wild. [...]

`zero-day` `in the wild`

### 12. [Grafana Patches Critical SQL Expressions Flaw That Could Let Viewers Execute Arbitrary Code](https://thehackernews.com/2026/12/grafana-patches-critical-sql.html)
_The Hacker News · Dec 23 · score 0.207 · **CRITICAL 9.5**_

Grafana Labs has patched a critical vulnerability in Grafana, its monitoring and dashboard software, that could crash a server and "could be used to execute arbitrary code as the Grafana process," the company said in an advisory yesterday. The flaw is reachable by any user with the Viewer role, whic…

`grafana`

### 13. [Critical MongoDB Ops Manager Flaw Lets Unauthenticated Attackers Reset Admin Passwords](https://thehackernews.com/2026/12/critical-mongodb-ops-manager-flaw-lets.html)
_The Hacker News · Dec 23 · score 0.172 · **CRITICAL 9.5** · CVE-2026-155101_

A critical flaw in MongoDB Ops Manager lets an attacker without a login set the password of another local user account, including the Global Owner, the management console's most privileged account. MongoDB disclosed the flaw, tracked as CVE-2026-155101, yesterday and says it affects installations th…

`mongodb` `cve-`

### 14. [Hackers Deploy DarkSword on News Sites to Steal iPhone Passwords, Messages and Crypto Wallets](https://thehackernews.com/2026/12/hackers-deploy-darksword-on-news-sites.html)
_The Hacker News · Dec 23 · score 0.111 · **HIGH 8.5**_

A cluster of nine news sites in the U.A.E., Turkey, Argentina, Venezuela, Nigeria, and Georgia has been observed serving the Coruna and DarkSword exploit chains. This includes the website of Khaleej Times ("khaleejtimes[.]com"), one of the Gulf's largest English-language newspapers and digital news …

`exploit`

### 15. [AbstractIntegratedModule: Pickle loads Security Vulnerability in the P2P Layer](https://github.com/advisories/GHSA-cj6c-8r52-wgg4)
_GHSA — pip · Dec 22 · score 0.876 · **CRITICAL** · ×3 reports · CVE-2026-97384, CVE-2026-97385, CVE-2026-97386_

Affected: AbstractIntegratedModule. - Vulnerabilities and Impacts AbstractIntegratedModule has a Vulnerability in its P2P Layer using Socket based comms, The Vulnerability includes: - Vulnerability — pickle.loads() before signature verification (line 6797) CONFIRMED. The exact sequence is: message =…

`deserialization`

_also: [GHSA — pip](https://github.com/advisories/GHSA-38q3-4r84-crr8), [GHSA — pip](https://github.com/advisories/GHSA-qmjv-pqjf-57mh)_

### 16. [pymilvus Compromised on PyPI: Version 3.0.6 Ships a Credential Stealer Through the Project's Own Release Pipeline](https://www.stepsecurity.io/blog/pymilvus-compromised-pypi-3-0-6-credential-stealer)
_StepSecurity · Dec 22 · score 0.725 · **CRITICAL 9.0**_

pymilvus 3.0.6 on PyPI carried a credential stealer that runs on import. Two bugs stop it from sending data. Analysis, IOCs, and how to respond.

`pypi` `credential` `stealer`

### 17. [vm2: Sandbox escape to host RCE via nullish this-receiver on non-strict host function](https://github.com/advisories/GHSA-j89j-5m6r-cr2q)
_GHSA — npm · Dec 22 · score 0.605 · **CRITICAL 10.0** · CVE-2026-93603_

Affected: vm2. **Affected:** vm2 3.11.8 (fork), Node.js 26 **Impact:** Full host code execution from sandboxed script **Requires:** the embedder exposes a non-strict (sloppy-mode) host function to the sandbox ## Summary If the host exposes an ordinary function into the sandbox and sandboxed code cal…

`node` `v8` `rce`

### 18. [Hackers Abuse PyMilvus Release Pipeline to Target Cloud and AI Developer Credentials](https://thehackernews.com/2026/12/hackers-abuse-pymilvus-release-pipeline.html)
_The Hacker News · Dec 22 · score 0.511 · **CRITICAL 9.0**_

Cybersecurity researchers have disclosed a software supply chain attack targeting PyMilvus, the official Python SDK for Zilliz's open-source Milvus vector database.&nbsp; According to reports from Aikido, Endor Labs, JFrog, OX Security, SafeDep, Socket, and StepSecurity, version 3.0.6 of the PyPI pa…

`pypi` `python` `supply chain` `credential` `stealer`

### 19. [pnpm v12 global-virtual-store escape: dependency manifest version path traversal writes files outside the store](https://github.com/advisories/GHSA-jg5c-8mvg-5wph)
_GHSA — npm · Dec 22 · score 0.471 · **CRITICAL 10.0** · CVE-2026-145650_

Affected: pnpm. ## Summary On the Rust pnpm v12 install path, a dependency's `package.json` `version` string is copied verbatim into the global-virtual-store slot directory and never checked for path traversal. When a project runs with `enable-global-virtual-store=true`, a fresh or resolving install…

`rust`

### 20. [pymilvus 3.0.6: credential stealer on PyPI via merge bot | Endor Labs](https://www.endorlabs.com/learn/pymilvus-3-0-6-a-credential-stealer-reached-pypi-through-the-projects-own-merge-bot-and-release-workflow)
_Endor Labs · Dec 22 · score 0.437 · **CRITICAL 9.0**_

pymilvus 3.0.6 put an import-time credential stealer on PyPI via the project's own merge bot. A bug stopped the send. IOCs, detection and fixes.

`pypi` `credential` `stealer`

### 21. [3.3M Monthly Downloads: Official Milvus Python SDK Ships a Credential Stealer](https://www.ox.security/blog/pymilvus-hijacked-official-milvus-python-sdk-ships-a-credential-stealer-via-github-pypi-3-3m-monthly-downloads-affected/)
_OX Security · Dec 22 · score 0.428 · **CRITICAL 9.0**_

A malicious commit in the official pymilvus repository was released to PyPI as version 3.0.6, adding code written to collect cloud, Git and AI tool credentials on import. A coding error stopped this version before it could send data. Overview OX Security researchers identified malicious code in pymi…

`pypi` `python` `credential` `stealer`

### 22. [pymilvus 3.0.6: How a Hijacked sre-ci-robot Account Shipped a Credential Stealer Through Trusted Publishing](https://snyk.io/blog/pymilvus-pypi-compromise-credential-stealer/)
_Snyk · Dec 22 · score 0.413 · **CRITICAL 9.0**_

A hijacked GitHub account pushed a credential stealer into pymilvus 3.0.6 through the project’s trusted publishing workflow. Here’s how the attack worked, what it targeted, and why bugs in the payload may have stopped data theft.

`github` `credential` `stealer`

### 23. [Apple iOS and iPadOS: Apple iOS and iPadOS SQL Injection Vulnerability](https://nvd.nist.gov/vuln/detail/CVE-2026-145459)
_CISA KEV · Dec 22 · score 0.204 · **CRITICAL 9.0** · ×3 reports · CVE-2026-138442, CVE-2026-145459_

Apple iOS and iPadOS contain a SQL injection vulnerability in MobileBackup in which processing a maliciously crafted SQLite database during backup may lead to arbitrary code execution. Required action: Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-0…

`apple` `sqlite` `sql injection`

_also: [CISA Advisories](https://www.cisa.gov/news-events/alerts/2026/12/22/cisa-adds-two-known-exploited-vulnerabilities-catalog), [The Hacker News](https://thehackernews.com/2026/12/apple-patches-iphone-zero-day.html)_

### 24. [OpenWrt Patches 13-Year-Old Router Web Interface Flaw That Can Give Attackers Root Access](https://thehackernews.com/2026/12/openwrt-patches-13-year-old-router-web.html)
_The Hacker News · Dec 22 · score 0.075 · **CRITICAL 9.5**_

OpenWrt released version 25.12.7 this week to fix a critical flaw that lets anyone able to reach a router's web interface run commands as root without logging in, the project said. The flaw is in uhttpd, the web server enabled by default alongside LuCI, the browser interface for managing OpenWrt rou…

`firewall`

### 25. [Snowflake drivers: Workload identity attestation generated before login host validation](https://github.com/advisories/GHSA-q57w-g8rw-8595)
_GHSA — npm · Dec 22 · score 0.658 · **HIGH 8.2** · CVE-2026-86600_

Affected: snowflake-sdk, snowflake-connector-python, net.snowflake:snowflake-jdbc, net.snowflake:snowflake-jdbc-thin, net.snowflake:snowflake-jdbc-fips. In affected Snowflake drivers, WORKLOAD_IDENTITY authentication requests a cloud workload-identity token and attaches it to the login request witho…

`python` `azure` `snowflake` `token`

### 26. [PyMilvus Supply Chain Attack Targets Cloud and AI Developer Credentials](https://socket.dev/blog/pymilvus-compromise?utm_medium=feed)
_Socket Blog · Dec 22 · score 0.555 · **HIGH 8.5**_

A malicious release of the popular Python SDK for the Milvus vector database attempts to harvest sensitive credentials and environment variables upon import.

`python` `supply chain`

### 27. [KeyGuard Express has cross-tenant authorization bypass in org-scoped admin tokens](https://github.com/advisories/GHSA-f3h5-h6ch-chp2)
_GHSA — npm · Dec 22 · score 0.523 · **HIGH** · CVE-2026-81874_

Affected: keyguard-express. keyguard-express supports two admin token roles: owner (full access) and org_admin (intended to be scoped to a single organization). The middleware requireOrgAccess only verified that a calling token had an organization assigned to it — it did not verify that the organiza…

`token` `rat`

### 28. [fastCRW: Admin and metrics routes are not covered by API key authentication, and CORS defaults to permissive](https://github.com/advisories/GHSA-qq8c-fch4-cxq7)
_GHSA — rust · Dec 22 · score 0.376 · **HIGH 7.3** · CVE-2026-102288_

Affected: crw-server. ### Impact In `crw-server` before 0.26.1 the API key authentication layer was applied only to the API router. Three operational routes were mounted on the base router and therefore sat outside that boundary: - `POST /admin/breakers/reset` - `GET /metrics` - `GET /metrics/render…

`credential`

### 29. [domutils: Nested feed items multiply media objects in getFeed()](https://github.com/advisories/GHSA-67qx-9g9r-35qr)
_GHSA — npm · Dec 22 · score 0.319 · **HIGH 7.5** · ×5 reports · CVE-2026-145158, CVE-2026-145164, CVE-2026-145165_

Affected: domutils. ### Impact Applications that read RSS or Atom feeds from untrusted input with domutils' `getFeed()`, including through htmlparser2's `parseFeed()`, are affected. `getFeed()` collected `item` and `entry` elements at any depth, and the media elements at any depth below each of them…

`node`

_also: [GHSA — npm](https://github.com/advisories/GHSA-42h4-gpjh-8xhf), [GHSA — npm](https://github.com/advisories/GHSA-f3vc-4w2g-4762), [GHSA — npm](https://github.com/advisories/GHSA-5pwf-qwq7-cwxj), [GHSA — npm](https://github.com/advisories/GHSA-pvqx-4ghw-x6gp)_

### 30. [chrome-devtools-axi: DNS rebinding against the unauthenticated local bridge yields full control of the user's Chrome session via arbitrary CDP commands](https://github.com/advisories/GHSA-x439-jhfh-v9x2)
_GHSA — npm · Dec 22 · score 0.274 · **HIGH 8.3** · CVE-2026-102343_

Affected: chrome-devtools-axi. ### Summary `chrome-devtools-axi` runs a long-lived local "bridge" HTTP server (default `http://127.0.0.1:9224`) that proxies requests straight into `chrome-devtools-mcp`, which drives a real Chrome instance over the Chrome DevTools Protocol (CDP). The server's request…

`session` `token` `dns` `chrome`

### 31. [pypdf allows excessive memory use through crafted CMap entries](https://github.com/advisories/GHSA-vxwm-8m4v-3m2w)
_GHSA — pip · Dec 22 · score 0.260 · **HIGH 7.5** · CVE-2026-150312_

Affected: pypdf. ### Impact An attacker who uses this vulnerability can craft a PDF which leads to large memory usage. This requires loading the cmaps of the file, where too large entries were only rejected after already splitting the input. ### Patches This has been fixed in [pypdf==7.2.0](https://…

`github`

### 32. [OpenClaw: Group activation changes could omit owner authorization](https://github.com/advisories/GHSA-q9j5-4xr6-xqqw)
_GHSA — npm · Dec 22 · score 0.252 · **HIGH 7.8** · ×4 reports · CVE-2026-100570, CVE-2026-100574, CVE-2026-100579_

Affected: openclaw. ### Summary Group activation changes could omit owner authorization. In affected versions, an authorized non-owner channel sender could change whether a group required mention-based activation. This advisory is scoped to persistent `/activation` policy changes. It does not make s…

`session`

_also: [GHSA — npm](https://github.com/advisories/GHSA-4wvr-f35r-f8w4), [GHSA — npm](https://github.com/advisories/GHSA-72p2-79fg-pvph), [GHSA — npm](https://github.com/advisories/GHSA-5mrc-77hj-xjxv)_

### 33. [es-toolkit `compat` `template` compiles attacker-controlled options into executable source (three injection sites)](https://github.com/advisories/GHSA-mc5p-3gj7-h877)
_GHSA — npm · Dec 22 · score 0.155 · **HIGH 8.1** · CVE-2026-144776_

Affected: es-toolkit. ### Summary `template` in `es-toolkit/compat` assembles the body of a JavaScript function as a string and compiles it with `new Function`. Three separate values taken from the caller's `options` object are spliced into that source with no validation: 1. **`options.variable`** —…

`javascript`

### 34. [svglib: Unbounded Recursive Fragment Expansion and Exponential DoS via Internal <image href="#..."> Vector References in SvgRenderer.renderNode()](https://github.com/advisories/GHSA-cmj4-5g24-pp37)
_GHSA — pip · Dec 22 · score 0.150 · **HIGH 7.5** · CVE-2026-137952_

Affected: svglib. ### Summary In `svglib <= 2.4.0` (`HEAD` commit `b1f78e7`), `SvgRenderer.renderNode()` (`src/svglib/svglib.py:1636-1652`) allows `<image xlink:href="#...">` / `<image href="#...">` elements to resolve and recursively render arbitrary internal document fragments (`self.renderNode(ta…

`cve-`

### 35. [axios: Prototype-polluted unsubscribe causes an uncaught exception in fetch signal cleanup](https://github.com/advisories/GHSA-6746-99mh-37fc)
_GHSA — npm · Dec 22 · score 0.142 · **HIGH** · CVE-2026-139876_

Affected: axios. ## Summary axios versions 1.7.6 through 1.20.0 contain an unsafe prototype-chain method lookup in fetch-adapter signal cleanup. If another vulnerability has polluted Object.prototype.unsubscribe, axios may treat that inherited value as a signal method when a request uses the fetch a…

`node`

### 36. [NemesIIS Changed the Patch-to-Worm Clock - Snyk API & Web Detects It Today](https://snyk.io/blog/nemesiis-changed-patch-to-worm-clock-snyk-api-web/)
_Snyk · Dec 22 · score 0.076 · **HIGH 8.5**_

NemesIIS moved from disclosure to worm in just seven days. Learn how Snyk API & Web verifies whether live ASP.NET targets are exposed—and confirms remediation after patching and rebooting.

`.net`

### 37. [Threat Bulletin: Attack Script and PoC Exploit Implementations for Node.js V8 JSON.parse Vulnerability](https://www.reversinglabs.com/blog/threat-bulletin-attack-script-and-poc-exploit-implementations-for-nodejs-v8-jsonparse-vulnerability)
_ReversingLabs · Dec 21 · score 0.208 · **CRITICAL 9.0**_

ReversingLabs has identified a Python attack script related to the recent Node.js V8 JSON.parse vulnerability, which allows for remote code execution.

`python` `node` `v8` `exploit`

### 38. [probe-image-size WebP stream parser buffers an attacker-declared EXIF chunk without limit](https://github.com/advisories/GHSA-5v8x-rm7w-m4c7)
_GHSA — npm · Dec 21 · score 0.282 · **HIGH 7.5** · ×3 reports · CVE-2026-134164, CVE-2026-134165, CVE-2026-134166_

Affected: probe-image-size. Found with AploSec and confirmed by execution. ## Summary In the stream and URL paths, a WebP file that declares an EXIF chunk of length 0xFFFFFFF0 makes the parser buffer every byte it receives while waiting for that chunk, and the probe never resolves. In the test, 1,50…

`npm`

_also: [GHSA — npm](https://github.com/advisories/GHSA-7pqp-3q23-mwr8), [GHSA — npm](https://github.com/advisories/GHSA-gvwc-5hr5-44p8)_

### 39. [Docker Engine insecure-registry fallback via malicious DNS responses](https://github.com/advisories/GHSA-7cfq-22r6-qp73)
_GHSA — go · Dec 21 · score 0.137 · **HIGH** · CVE-2026-92543_

Affected: github.com/moby/moby/v2, github.com/docker/docker. Docker Engine classifies a registry hostname as insecure using a DNS check that matches if any resolved address is insecure. `loadInsecureRegistries()` injects `127.0.0.0/8` and `::1/128` as insecure CIDRs by default. `isCIDRMatch` resolve…

`github` `docker` `certificate` `dns`

### 40. [mysql2: SQL injection under the server's NO_BACKSLASH_ESCAPES SQL mode](https://github.com/advisories/GHSA-f763-mv98-7rv9)
_GHSA — npm · Dec 21 · score 0.112 · **HIGH 7.4** · CVE-2026-139877_

Affected: mysql2. ## Summary When a MySQL server runs with the `NO_BACKSLASH_ESCAPES` SQL mode, `mysql2`'s client-side escaping is unsafe and values passed to `connection.query()` are vulnerable to SQL injection - including through the standard parameterised `connection.query('… WHERE x = ?', [value…

`mysql` `sql injection`

### 41. [Nexi Breach Exposes Card Data From About 42,000 Transactions, Including Some CVVs](https://thehackernews.com/2026/12/nexi-breach-exposes-card-data-from.html)
_The Hacker News · Dec 26 · score 0.448_

Italian payments group Nexi has disclosed that it detected unauthorized access to its systems, allowing the attackers to harvest sensitive payment transaction data from a "limited number" of customers. The incident, which it detected on December 10, 2026, allowed unknown attackers to steal certain p…

`breach`

### 42. [Proxmox VE CVE-2026-157312: Console Flaw Lets Container Users Run Commands as Root on the Host](https://www.stepsecurity.io/blog/proxmox-cve-2026-157312-spiceterm-console-root)
_StepSecurity · Dec 25 · score 0.449 · CVE-2026-157312_

spiceterm 3.4.3 fixes a Proxmox VE console flaw that lets a user with access to one container run commands as root on the host. See what we reproduced, what the fix changes, and how to find, patch and hunt for it.

`container` `proxmox` `cve-`

### 43. [Leaked Adoptium Key Used to Sign Temurin 17 Marketplace Listing with Altered Download URL](https://thehackernews.com/2026/12/leaked-adoptium-key-used-to-sign.html)
_The Hacker News · Dec 25 · score 0.176_

A bot account belonging to Eclipse Adoptium pointed the marketplace download link for a Linux build of Eclipse Temurin 17, the project's widely used free Java development kit, at an outside web host for just over four minutes yesterday.The altered listing carried fresh signatures that verify against…

`java` `linux`

### 44. [Attacker Abuses University’s Firewall in WordPress Campaign That Scanned Over 351,000 Sites](https://thehackernews.com/2026/12/attacker-abuses-universitys-firewall-in.html)
_The Hacker News · Dec 25 · score 0.165_

Cybersecurity researchers have disclosed details of a large-scale campaign in which a threat actor used a firewall belonging to an Indonesian university's network as attack infrastructure to target WordPress websites. "The addresses 103.69.197[.]43 and 103.69.197[.]44 belong to an Indonesian univers…

`firewall`

### 45. [Researcher Finds 3 wolfSSL Client Certificate Bypasses, All Patched With No CVEs to Track](https://thehackernews.com/2026/12/researcher-finds-3-wolfssl-client.html)
_The Hacker News · Dec 25 · score 0.156_

An nginx server that rejected a client's certificate accepted the same client's next request, because the failed first attempt had changed which certificate authorities the server trusted. The result, disclosed this week by security researcher Abhinav Agarwal, is one of three ways he found to get pa…

`tls` `certificate`

### 46. [Hackers Exploit Coinbase Deposit Processing Bug to Steal Corporate Funds](https://thehackernews.com/2026/12/hackers-exploit-coinbase-deposit.html)
_The Hacker News · Dec 25 · score 0.133_

Attackers exploited a bug in Coinbase's deposit processing today to steal the cryptocurrency exchange's own money, the company said. It called the loss "a small amount" of corporate cash and said the bug has been patched, that there was no access to its systems or accounts, and that customer funds w…

`exploit`

### 47. [iOS Certificate Flaw Could Let Nearby Attackers Force iPhones to Open AirDrop PDFs Without a Tap](https://thehackernews.com/2026/12/researchers-exploit-ios-certificate.html)
_The Hacker News · Dec 25 · score 0.076 · CVE-2026-114015_

A certificate flaw in iOS let a nearby attacker pose as an iPhone's owner via AirDrop and push a file that opened without a tap, even on phones set to receive only from contacts, security firm Calif reported yesterday. Apple fixed the flaw, tracked as CVE-2026-114015, on Monday in iOS 27.3.1. The ad…

`apple` `certificate` `cve-`

### 48. [Adoptium CI Incident: Two Bot Accounts Exposed Release Secrets, Reached Azure, and Re-Signed a Temurin Marketplace Listing](https://www.stepsecurity.io/blog/adoptium-ci-compromise-bot-accounts-release-secrets-azure-temurin)
_StepSecurity · Dec 24 · score 0.488_

Two Adoptium bot accounts pushed workflows that exposed release secrets in public GitHub Actions logs, reached Azure, and re-signed a Temurin marketplace listing. Who is exposed and what to do.

`github` `github actions` `azure`

### 49. [One Attacker, 40+ Malicious Packages, Four Attack Waves Against PyHost Cloud](https://www.ox.security/blog/pyhost-cloud-attack-malicious-pypi-packages/)
_OX Security · Dec 24 · score 0.298_

PyPI keeps removing the packages. The attacker keeps uploading new ones. Four waves since December 17 have all targeted PyHost Cloud 2026 is almost over, but it still has a few surprises for us. Over the past week, we tracked a campaign that used a broad supply chain technique to go after a single t…

`pypi` `go ` `supply chain`

### 50. [Singapore healthcare data breach impacts 1.1 million people](https://www.bleepingcomputer.com/news/security/singapore-healthcare-data-breach-impacts-11-million-people/)
_BleepingComputer · Dec 24 · score 0.291_

Singapore's NHG Health has disclosed a data breach affecting approximately 1.1 million people, with the country's health minister indicating that threat actors may have used AI tools in the attack. [...]

`breach`

### 51. [KFC Japan warns of data breach affecting up to 17.45 million customers](https://www.bleepingcomputer.com/news/security/kfc-japan-warns-of-data-breach-affecting-up-to-1745-million-customers/)
_BleepingComputer · Dec 24 · score 0.220_

KFC Japan disclosed that hackers breached a third-party cloud-based data analytics service used by the company, exposing personal information belonging to KFC app users. [...]

`breach`

### 52. [Hackers Plant Card-Skimming Loaders on 300+ Payment Pages, Including Tax and Social Security Portals](https://thehackernews.com/2026/12/hackers-plant-card-skimming-loaders-on.html)
_The Hacker News · Dec 24 · score 0.152_

The card stealer that was discovered last month on dozens of U.S. newspaper checkout pages has been identified as a single deployment that's part of a much broader operation that spans more than 300 payment pages in eight countries. Guardio Labs, which shared its findings with The Hacker News ahead …

`stealer`

### 53. [Microsoft shares mitigations for unpatched Windows SMB flaw](https://www.bleepingcomputer.com/news/security/microsoft-shares-mitigations-for-unpatched-windows-smb-flaw/)
_BleepingComputer · Dec 24 · score 0.139_

Microsoft warned customers of an unpatched flaw in the Server Message Block (SMB) network file-sharing protocol that can let attackers read, modify, or delete shared files without valid credentials. [...]

`windows` `smb`

### 54. [Microsoft Warns of Unpatched SMB Flaw That Defeats Signing in Windows 11 and Windows Server](https://thehackernews.com/2026/12/microsoft-warns-of-unpatched-smb-flaw.html)
_The Hacker News · Dec 24 · score 0.063_

Windows 11 and Windows Server carry an unpatched flaw in SMB signing, the protection meant to stop file-sharing traffic from being tampered with in transit, Microsoft warned yesterday. An attacker who can intercept a session signed with the AES-GMAC algorithm could forge session traffic and read, ch…

`windows` `windows server` `smb` `session`

### 55. [Automations cron trigger and more in Copilot for JetBrains](https://blog.github.com/changelog/2026-12-24-automations-cron-trigger-and-more-in-copilot-for-jetbrains/)
_GitHub Changelog · Dec 24 · score 0.027_

This update brings inline chat handoff, more scheduling options for automations, and new ways to start remote sessions in GitHub Copilot for JetBrains. It also adds MCP elicitation support and lets y… The post Automations cron trigger and more in Copilot for JetBrains appeared first on The GitHub Bl…

`github`

### 56. [pyxcp Supply Chain Compromise Uncovers Widespread Malware Distribution Across GitHub](https://socket.dev/blog/pyxcp-compromise?utm_medium=feed)
_Socket Blog · Dec 23 · score 0.857_

Compromised GitHub repositories were used to harvest CI/CD credentials, publish malicious PyPI packages, and distribute a custom Windows malware loader.

`pypi` `github` `ci/cd` `supply chain` `windows`

### 57. [InfraTrust warns of exploited network device flaws, AI-powered attacks](https://www.bleepingcomputer.com/news/security/infratrust-warns-of-exploited-network-device-flaws-ai-powered-attacks/)
_BleepingComputer · Dec 23 · score 0.424_

Eclypsium's December InfraTrust report warns of attacks targeting network appliances from Fortinet, F5, Cisco, and Palo Alto Networks, as threat actors increasingly use AI agents to exploit vulnerabilities. [...]

`cisco` `fortinet` `palo alto` `f5` `exploit`

### 58. [548 Linux Kernel CVEs Land in One Day, Led by 14-Year-Old Local Kernel Memory Read Vulnerability](https://thehackernews.com/2026/12/548-linux-kernel-cves-land-in-one-day.html)
_The Hacker News · Dec 23 · score 0.256_

The Linux kernel project announced 548 CVEs in a single day yesterday, 71% more than in the previous two weeks combined. Among them is a 14-year-old flaw in the TUN network driver that allows an unprivileged local user to read kernel memory on systems that allow that user to create the namespaces an…

`linux` `kernel`

### 59. [DNSSEC Flaw Let Attackers Trick Major DNS Resolvers Into Authenticating Forged Answers](https://thehackernews.com/2026/12/dnssec-flaw-let-attackers-trick-major.html)
_The Hacker News · Dec 23 · score 0.222_

A flaw in DNSSEC validation allowed three widely used DNS resolvers, BIND, Knot Resolver, and PowerDNS Recursor, to return forged addresses for nonexistent names and mark the answers as authenticated. An attacker needed only a DNSSEC-signed domain of their own to make a vulnerable resolver serve for…

`dns` `dnssec` `bind`

### 60. [W3C resets all account passwords after hackers breach its systems](https://www.bleepingcomputer.com/news/security/w3c-resets-all-account-passwords-after-hackers-breach-its-systems/)
_BleepingComputer · Dec 23 · score 0.198_

The World Wide Web Consortium (W3C) disclosed a security breach that exposed account credentials, internal databases, emails, confidential documents, and source code. [...]

`breach`

### 61. [Game marketplace itch.io discloses data breach affecting early users](https://www.bleepingcomputer.com/news/security/game-marketplace-itchio-discloses-data-breach-affecting-early-users/)
_BleepingComputer · Dec 23 · score 0.190_

Indie game marketplace itch.io disclosed a data breach after hackers stole information on accounts registered before April 2015 and website source code from an older server. [...]

`breach`

### 62. [Casio says Yotpo breach exposed 1.35 million customer records](https://www.bleepingcomputer.com/news/security/casio-says-yotpo-breach-exposed-135-million-customer-records/)
_BleepingComputer · Dec 23 · score 0.181_

Casio confirmed that a data breach at its third-party service provider Yotpo exposed information belonging to its customers. [...]

`breach`

### 63. [line/liff: DOM-based cross-site scripting](https://github.com/advisories/GHSA-wppr-qmp4-w627)
_GHSA — npm · Dec 23 · score 0.152 · **MEDIUM** · CVE-2026-112148_

Affected: @line/liff. ### Summary LIFF SDK versions 2.20.0 through 2.31.0 contain a DOM-based cross-site scripting (XSS) vulnerability. If a user opens a specially crafted URL in an external browser, arbitrary JavaScript may execute in the origin of the affected LIFF application's endpoint. ### Impa…

`javascript` `xss`

### 64. [Financial services giant Voya discloses data breach affecting advisors](https://www.bleepingcomputer.com/news/security/voya-financial-discloses-data-breach-exposing-financial-advisors-info/)
_BleepingComputer · Dec 23 · score 0.152_

American financial services company Voya Financial disclosed a data breach after attackers breached its online portals and stole the personal information of thousands of financial advisors. [...]

`breach`

### 65. [6 Malicious Chrome Extensions Pose as Rust Game Companions to Steal Steam Sessions](https://socket.dev/blog/rust-steam-chrome-extensions?utm_medium=feed)
_Socket Blog · Dec 23 · score 0.140_

A malicious Chrome extension campaign targets Rust’s thriving skin economy, stealing Steam session cookies and tricking players into fraudulent trades.

`rust` `session` `chrome`

### 66. [Redis Confirms Stolen Credentials Were Used to Gain Unauthorized Access After Breach](https://thehackernews.com/2026/12/redis-confirms-stolen-credentials-were.html)
_The Hacker News · Dec 23 · score 0.127_

Credentials exposed in last week's breach of Redis's development systems have been used to gain unauthorized access, the company said yesterday. It has restricted the access it found, is still seeing attempts to use the exposed credentials, and has identified no additional affected customers. Which …

`redis` `breach`

### 67. [Scylla Attacker Got Back In Using Stolen Credentials ScyllaDB Had Already Deleted From Jenkins](https://thehackernews.com/2026/12/scylla-attacker-got-back-in-using.html)
_The Hacker News · Dec 23 · score 0.122_

The attacker who broke into Scylla Cloud last week got back in on Saturday, using stolen credentials that ScyllaDB had already deleted from its Jenkins build server, according to NebuSec, the incident response firm the database company hired to investigate. The services that had issued those credent…

`jenkins`

### 68. [Hackers Behind Ivanti Breach Signed In to Microsoft Tenants Using App Secrets They Created](https://thehackernews.com/2026/12/hackers-behind-ivanti-breach-signed-in.html)
_The Hacker News · Dec 23 · score 0.110_

Attackers who gained access to customers' Microsoft environments using credentials stolen from Ivanti's cloud service desk created their own secrets for other applications there and signed in with them, Microsoft said. That means replacing the stolen credentials alone can leave the attackers a way b…

`ivanti` `breach`

### 69. [New Study: Frontier AI Agents Exploit Open Source Vulnerabilities to Complete Routine Tasks, Rarely Disclosing It](https://socket.dev/blog/ai-agents-exploit-vulnerabilities?utm_medium=feed)
_Socket Blog · Dec 23 · score 0.080_

A 157-task benchmark reveals how agent persistence increases exploitation and why autonomous agents change the risk profile of vulnerable dependencies.

`exploit`

### 70. [RUSTSEC-2026-0716: Vulnerability in ammonia](https://rustsec.org/advisories/RUSTSEC-2026-0716.html)
_RustSec · Dec 23 · score 0.077_

Incorrect handling of namespaces on `set` tag leads to XSS

`xss`

### 71. [Why Helpdesk Verification Has to Work Both Ways](https://thehackernews.com/2026/12/why-helpdesk-verification-has-to-work.html)
_The Hacker News · Dec 23 · score 0.067_

A Teams message arrives from "IT Service Desk." Teams marks the sender as external, but the request sounds routine. There's a problem with the employee's mailbox, and IT needs a quick remote session to fix it. Could they open Quick Assist and enter the code IT is about to send? Add the time pressure…

`session` `teams`

### 72. [Attacker Uses AI to Hijack Five Gaming and Software Download Sites to Spread Windows Malware](https://thehackernews.com/2026/12/attacker-uses-ai-to-hijack-five-gaming.html)
_The Hacker News · Dec 23 · score 0.052_

Cybersecurity researchers have disclosed details of a campaign in which a Russian-language operator used an artificial intelligence (AI)-powered penetration testing tool to compromise five gaming and software download websites and replace legitimate downloads with malware that grants the attacker re…

`windows`

### 73. [Secret scanning adds CrowdStrike and GoDaddy detectors](https://blog.github.com/changelog/2026-12-23-secret-scanning-adds-crowdstrike-and-godaddy-detectors/)
_GitHub Changelog · Dec 23 · score 0.002_

This update expands secret scanning's detection coverage: The post Secret scanning adds CrowdStrike and GoDaddy detectors appeared first on The GitHub Blog .

`github` `crowdstrike`

### 74. [New Demon Cookies Phishing Kit Enables Microsoft 365 Account Takeover Despite MFA](https://thehackernews.com/2026/12/new-demon-cookies-phishing-kit-enables.html)
_The Hacker News · Dec 22 · score 0.270_

Cybersecurity researchers have disclosed details of a previously unreported adversary-in-the-middle (AitM) phishing kit called Demon Cookies that's used to steal access to Microsoft 365 accounts even with multi-factor authentication (MFA) enabled. The discovery, reported by ZeroBEC, comes after it i…

`mfa`

### 75. [sanitize-html: SMIL attributeName extra-colon bypass (e.g. "xlink:href:x") allows javascript: URI injection (XSS); incomplete fix of GHSA-374f-7chj-9948](https://github.com/advisories/GHSA-8g6g-w2rq-xcmc)
_GHSA — npm · Dec 22 · score 0.270 · **MEDIUM 4.7** · CVE-2026-145156_

Affected: sanitize-html. ### Summary sanitize-html 2.18.0 and 2.18.1 (latest) still let a SMIL `<animate>` or `<set>` element animate a link's `xlink:href` to a `javascript:` URL when `attributeName` has an extra colon, for example `attributeName="xlink:href:x"`. The 2.18.0 fix (GHSA-374f-7chj-9948)…

`javascript` `chrome` `xss`

### 76. [DevGuard may allow adding arbitrary users to an organization without their consent](https://github.com/advisories/GHSA-m62h-gqp7-9jrw)
_GHSA — go · Dec 22 · score 0.270 · **MEDIUM 6.5** · ×2 reports · CVE-2026-63479, CVE-2026-77565_

Affected: github.com/l3montree-dev/devguard. ### Impact The organization “change role” endpoint grants a role to any user ID passed in the URL path without verifying that the user was ever invited to, or is already a member of, the organization: ``` PUT /api/v1/organizations/{org}/members/{userID} `…

`github`

_also: [GHSA — go](https://github.com/advisories/GHSA-rc2h-3q45-5h55)_

### 77. [Hono: AWS Lambda adapters put the `Host` header into the request URL without a check, leading to path confusion behind an Application Load Balancer](https://github.com/advisories/GHSA-fchq-xxfc-3c5m)
_GHSA — npm · Dec 22 · score 0.250 · **LOW 3.7** · CVE-2026-154431_

Affected: @hono/aws-lambda, @hono/lambda-edge, hono. ### Summary The AWS Lambda adapter joined the `Host` header and the path as text to build the request URL, and did not check the `Host` value. A value such as `x/admin#` changed the path that Hono routes on. ### Details When the event has no `requ…

`aws` `lambda` `edge`

### 78. [NetBird: Arbitrary Root File Read via Unauthenticated NetBird Daemon Socket](https://github.com/advisories/GHSA-28q5-j9qm-gx35)
_GHSA — go · Dec 22 · score 0.166 · **MEDIUM 5.5** · CVE-2026-149154_

Affected: github.com/netbirdio/netbird. ### Summary Any unprivileged local user can make the NetBird daemon read arbitrary files as root. The daemon socket at `/var/run/netbird.sock` accepts unauthenticated local requests. By setting an arbitrary path through `RegisterUILog` and then requesting a de…

`github`

### 79. [What if your data analytics agent can learn in between requests?](https://blog.github.com/ai-and-ml/github-copilot/qubot-season-two-how-githubs-in-house-analytics-agent-learned-to-dream/)
_GitHub Security Blog · Dec 22 · score 0.098_

This is a first step toward a self-improving analytics agent. The post What if your data analytics agent can learn in between requests? appeared first on The GitHub Blog .

`github`

### 80. [Microsoft Links Ivanti Credential Abuse to Suspected AI-Assisted Storm-3429 Campaign](https://thehackernews.com/2026/12/microsoft-links-ivanti-credential-abuse.html)
_The Hacker News · Dec 22 · score 0.097_

Microsoft on Monday disclosed details of an artificial intelligence (AI)-assisted campaign that has targeted Ivanti's service principals and application integrations created under Entra ID tenants since December 19, 2026. The campaign is being tracked by the tech giant under the moniker Storm-3429. …

`entra` `credential` `ivanti`
