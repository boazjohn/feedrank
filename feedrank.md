# feedrank — 2026-12-12

_80 items, 5d window._

### 1. [Snipe-IT: FMCS tenant isolation bypass for company-less users — regression of GHSA-jqgw-vpjc-86fc via Company::isCurrentUserHasAccess()](https://github.com/advisories/GHSA-8hq6-r8cw-gqwh)
_GHSA — composer · Dec 12 · score 0.681 · **HIGH 8.5** · CVE-2026-130175_

Affected: snipe/snipe-it. ### Summary An authorization regression introduced in v8.7.0 allows any active user with **no company membership** (empty `company_user` pivot) to pass the canonical FMCS instance-authorization gate `Company::isCurrentUserHasAccess()` for targets belonging to **any other co…

`v8`

### 2. [convex: DNS rebinding can execute code on a developer’s computer in anonymous mode](https://github.com/advisories/GHSA-qw8j-4xj7-6f28)
_GHSA — npm · Dec 12 · score 0.274 · **HIGH**_

Affected: convex. ## Summary **Fix: update to `convex@1.48.0` or later and restart `npx convex dev`.** In `convex` 1.41.0 to 1.47.0, the local dashboard that `npx convex dev` serves in anonymous mode (including [agent mode](https://docs.convex.dev/cli/agent-mode)) was vulnerable to DNS rebinding. A …

`dns`

### 3. [Preventing Active NemesIIS (CVE-2026-142748) Exploitation with the Wiz Runtime Sensor](https://www.wiz.io/blog/blocking-active-nemesiis-exploitation-with-the-wiz-sensor)
_Wiz Research · Dec 11 · score 2.059 · **CRITICAL 9.5** · ×22 reports · CVE-2026-0342, CVE-2026-105519, CVE-2026-131530_

Stop active NemesIIS exploitation attempts in real time and keep your IIS workloads online while your team patches and reboots.

`cve-`

_also: [Wiz Research](https://www.wiz.io/blog/cve-2026-142748-asp-net-framework-remote-code-execution-vulnerability), [CISA KEV](https://nvd.nist.gov/vuln/detail/CVE-2026-147577), [CISA KEV](https://nvd.nist.gov/vuln/detail/CVE-2026-0342), [CISA KEV](https://nvd.nist.gov/vuln/detail/CVE-2026-105519), [CISA KEV](https://nvd.nist.gov/vuln/detail/CVE-2026-52910)_

### 4. [CISA Adds One Known Exploited Vulnerability to Catalog](https://www.cisa.gov/news-events/alerts/2026/12/11/cisa-adds-one-known-exploited-vulnerability-catalog)
_CISA Advisories · Dec 11 · score 1.829 · **CRITICAL 9.5** · ×2 reports · CVE-2026-140097_

CISA has added one new vulnerability to its&nbsp; Known Exploited Vulnerabilities (KEV) Catalog , based on evidence of active exploitation. CVE-2026-140097 &nbsp;Vite Improper Encoding or Escaping of Output Vulnerability This type of vulnerability is a frequent attack vector for malicious cyber acto…

`kev` `cve-`

_also: [The Hacker News](https://thehackernews.com/2026/12/hackers-exploit-critical-vite-flaw-to.html)_

### 5. [CircleCI MCP Server: Remote transport serves to unauthenticated non-browser clients when request auth is disabled (Host/Origin bypass)](https://github.com/advisories/GHSA-xv5j-cwgj-22r4)
_GHSA — npm · Dec 11 · score 1.258 · **CRITICAL 8.8** · ×5 reports · CVE-2026-95854, CVE-2026-95855, CVE-2026-95856_

Affected: @circleci/mcp-server-circleci. ### Summary @circleci/mcp-server-circleci's remote (Streamable HTTP/SSE) transport supports a shared-token deployment mode (REQUIRE_REQUEST_TOKEN=false) where the org's CircleCI Personal API Token lives on the server and callers don't present a credential. Th…

`circleci` `token` `credential` `dns`

_also: [GHSA — npm](https://github.com/advisories/GHSA-4pxc-9x5p-39fc), [GHSA — npm](https://github.com/advisories/GHSA-m9x7-h9px-p447), [GHSA — npm](https://github.com/advisories/GHSA-jwj7-74jh-p5c4), [GHSA — npm](https://github.com/advisories/GHSA-8xjg-jpfh-5257)_

### 6. [Kargo: Privilege escalation via Generic Resource Creation API Endpoints](https://github.com/advisories/GHSA-xx8h-gw9m-m95p)
_GHSA — go · Dec 11 · score 0.912 · **CRITICAL** · ×2 reports · CVE-2026-77623, CVE-2026-77624_

Affected: github.com/akuity/kargo, github.com/akuity/kargo, github.com/akuity/kargo. ## Summary GHSA-wp4p-hr79-q4g8 fixed a privilege-escalation flaw in Kargo's project-scoped RBAC API by adding a per-request check that verifies a requester already holds every permission they confer. That check live…

`github` `kubernetes` `privilege escalation`

_also: [GHSA — go](https://github.com/advisories/GHSA-f72x-6fm6-94rq)_

### 7. [F5 warns of BIG-IP APM, AI security zero-days exploited in attacks](https://www.bleepingcomputer.com/news/security/f5-patches-big-ip-apm-ai-security-flaws-exploited-as-zero-days/)
_BleepingComputer · Dec 11 · score 0.624 · **CRITICAL 9.0**_

F5 Networks warned customers to patch vulnerabilities in BIG-IP APM, AI Guardrails, and AI Red Team that have been exploited in zero-day attacks. [...]

`f5` `zero-day`

### 8. [Citrix Patches Six Critical NetScaler Flaws That Could Allow RCE and Authentication Bypass](https://thehackernews.com/2026/12/citrix-patches-six-critical-netscaler.html)
_The Hacker News · Dec 11 · score 0.623 · **CRITICAL 9.5**_

Citrix has published security updates to address multiple security flaws in customer-managed NetScaler ADC, NetScaler Gateway, and NetScaler Console products. "As part of our commitment to continuously improving product security, Cloud Software Group has expanded its secure development lifecycle by …

`rce` `authentication bypass`

### 9. [Spiral Framework: Session id path traversal in spiral/session leading to arbitrary file write](https://github.com/advisories/GHSA-c84m-p8px-4wpx)
_GHSA — composer · Dec 11 · score 0.497 · **CRITICAL 9.8** · CVE-2026-77402_

Affected: spiral/framework, spiral/framework, spiral/session, spiral/session. ## Impact The HTTP session component takes the session id straight from the client-supplied `sid` cookie. The id validator `Session::validID()` was inert because it compared the result of `preg_match()` with `!== false`: `…

`session`

### 10. [Kubeflow Model Registry allows cross-tenant access through an overly broad Istio authorization policy](https://github.com/advisories/GHSA-r7g8-78wq-m666)
_GHSA — go · Dec 11 · score 0.480 · **CRITICAL 9.9** · CVE-2026-63631_

Affected: github.com/kubeflow/hub. ## Summary The Kubeflow Model Registry core REST server performs no authentication or authorization of its own. It never reads the caller identity; the only Authorization reference anywhere in the server is a CORS allowlist. Tenancy is meant to be enforced by deplo…

`github` `istio`

### 11. [SharePoint 0-Day Exploited 2 Months Pre-Patch, NetScaler Hit With Firmware-Resistant Bootkit](https://thehackernews.com/2026/12/sharepoint-0-day-exploited-2-months-pre.html)
_The Hacker News · Dec 11 · score 0.437 · **CRITICAL 9.0**_

A security flaw impacting Microsoft SharePoint Server was exploited as a zero-day by a suspected China-nexus cyber espionage cluster dubbed Plume Castle (formerly UNC6851) two months before it was patched by Microsoft. That's according to new findings from Google Threat Intelligence Group (GTIG) and…

`zero-day`

### 12. [Unpatched critical orjson Python library flaws allow code execution](https://www.bleepingcomputer.com/news/security/unpatched-critical-orjson-python-library-flaws-allow-code-execution/)
_BleepingComputer · Dec 11 · score 0.369 · **CRITICAL 9.5**_

Multiple critical vulnerabilities in orjson, a popular Python library for processing JSON data, remain unpatched, and attackers could exploit them to escalate privileges, access sensitive information, and execute arbitrary code. [...]

`python` `exploit`

### 13. [Braintrust: LiteLLM instrumentation may record provider credentials in Braintrust trace metadata](https://github.com/advisories/GHSA-xwg7-7579-vg67)
_GHSA — pip · Dec 11 · score 1.318 · **HIGH 7.7** · ×2 reports · CVE-2026-85273, CVE-2026-85276_

Affected: braintrust. ### Impact An implementation bug in Braintrust-maintained LiteLLM instrumentation caused most keyword arguments passed directly to instrumented LiteLLM calls to be included in Braintrust span metadata. This could include provider credentials and cloud secrets such as: - `api_ke…

`pypi` `supply chain` `aws` `azure` `session`

_also: [GHSA — npm](https://github.com/advisories/GHSA-h8xp-g5cq-35xw)_

### 14. [FrontMCP: Transparent JWT Issuer and Audience Validation Bypass in `@frontmcp/auth` and `@frontmcp/sdk`](https://github.com/advisories/GHSA-hvvp-67p3-j379)
_GHSA — npm · Dec 11 · score 1.281 · **HIGH 8.1** · CVE-2026-67532_

Affected: @frontmcp/auth, @frontmcp/sdk. ### Summary `verifyTransparentToken()` in `@frontmcp/auth` v1.4.0 extracts the `iss` claim from the unverified JWT payload and appends it to the issuer allowlist passed to `jose`'s `jwtVerify`. This makes the issuer check a tautology — a token's own claimed i…

`jwt` `session` `token`

### 15. [sdns: CD-bit query poisons shared cache - Bogus records served to validating (CD=0) clients](https://github.com/advisories/GHSA-g5mh-6738-qgh9)
_GHSA — go · Dec 11 · score 0.735 · **HIGH 7.5** · ×2 reports · CVE-2026-85997, CVE-2026-85998_

Affected: github.com/semihalev/sdns. ### Summary A validating sdns instance (dnssec = "on") does not isolate the DNSSEC validation state of cached data across the CD (Checking Disabled) bit. A single query with CD=1 for a Bogus (validation-failing) name causes sdns to cache the unvalidated answer an…

`github` `dnssec`

_also: [GHSA — go](https://github.com/advisories/GHSA-mqfw-f48p-2vc8)_

### 16. [d9: Directus GraphQL Field Duplication Denial of Service](https://github.com/advisories/GHSA-xgcf-vwwf-555c)
_GHSA — npm · Dec 11 · score 0.706 · **HIGH 7.5** · ×12 reports · CVE-2024-39895, CVE-2025-30225, CVE-2025-30350_

Affected: @wbce-d9/api, @wbce-d9/directus9. > Port of upstream [GHSA-7hmh-pfrp-vcx4](https://github.com/advisories/GHSA-7hmh-pfrp-vcx4) (CVE-2024-39895). d9 inherits the vulnerable code from Directus 9. Fixed in d9 by #528, released in `@wbce-d9/api` 12.9.1, `@wbce-d9/directus9` 12.0.29. ### Summary…

`github` `cve-`

_also: [GHSA — npm](https://github.com/advisories/GHSA-3422-566c-6jgv), [GHSA — npm](https://github.com/advisories/GHSA-vj8w-6ggc-jp53), [GHSA — npm](https://github.com/advisories/GHSA-x6rf-prwv-q8pp), [GHSA — npm](https://github.com/advisories/GHSA-8882-8vh7-g5jc), [GHSA — npm](https://github.com/advisories/GHSA-x9gr-mm2r-m58r)_

### 17. [DevGuard: Cross-tenant webhook hijacking and deletion: missing organization-ownership check on webhook update/delete](https://github.com/advisories/GHSA-gxhm-8569-26mq)
_GHSA — go · Dec 11 · score 0.600 · **HIGH 8.8** · ×5 reports · CVE-2026-63480, CVE-2026-77527, CVE-2026-77562_

Affected: github.com/l3montree-dev/devguard. ### Impact The webhook update and delete operations resolve the target webhook integration solely by its identifier and never verify that it belongs to the organization in the request path. An authenticated user who is only an administrator of their **own…

`github`

_also: [GHSA — go](https://github.com/advisories/GHSA-pr5r-qq8m-ppjq), [GHSA — go](https://github.com/advisories/GHSA-479r-gv45-rqj9), [GHSA — go](https://github.com/advisories/GHSA-2r59-v6hw-47v8), [GHSA — go](https://github.com/advisories/GHSA-55x7-cxhh-m8j3)_

### 18. [GitHub Confirms Enterprise Customer Data Exposure in Breach of About 4,300 Internal Repositories](https://thehackernews.com/2026/12/github-confirms-enterprise-customer.html)
_The Hacker News · Dec 11 · score 0.591 · **HIGH 8.5**_

The May supply chain attack on GitHub exposed information that some of its enterprise customers had supplied to the company. The theft is now put at about 4,300 internal repositories, around 500 more than first reported. Affected customers were notified yesterday, when the Microsoft-owned developer …

`github` `supply chain` `breach`

### 19. [convex-helpers stream and paginator cursors can bypass index range constraints](https://github.com/advisories/GHSA-g5c8-w9fp-h5vm)
_GHSA — npm · Dec 11 · score 0.444 · **HIGH**_

Affected: convex-helpers. ## Summary In `convex-helpers` before 0.1.127, the `paginate()` method of the [`stream` helper](https://github.com/get-convex/convex-helpers/blob/main/packages/convex-helpers/README.md#composable-querystreams) (`convex-helpers/server/stream`) and the [`paginator` helper](ht…

`github`

### 20. [zotero-mcp-server 0.18.1: Hijacked MCP Server Drops Malware | Endor Labs](https://www.endorlabs.com/learn/zotero-mcp-server-0-18-1-a-hijacked-maintainer-account-turned-a-popular-mcp-server-into-a-macos-and-windows-dropper)
_Endor Labs · Dec 11 · score 0.372 · **HIGH 8.5**_

A hijacked maintainer account pushed a malicious release of a popular MCP server to PyPI. AI clients started it automatically on macOS and Windows. Endor Labs flagged it 11 minutes after upload.

`pypi` `windows` `macos`

### 21. [Kanban: Command Execution via `runCommand` API is possible through DNS Rebinding](https://github.com/advisories/GHSA-33x2-jv8j-4cxv)
_GHSA — npm · Dec 11 · score 0.285 · **HIGH** · CVE-2026-62678_

Affected: kanban. ### Summary The `runCommand` tRPC endpoint executes arbitrary shell commands with `shell: true`. The server does not validate the `Host` header, making it vulnerable to DNS rebinding. Using DNS rebinding, a remote attacker with zero access can reach this endpoint. Requires tricking…

`dns` `csrf`

### 22. [go-openapi swag: Uncontrolled resource consumption via YAML anchor/alias expansion in YAMLToJSON ("billion laughs") (DoS)](https://github.com/advisories/GHSA-hwp8-w8pv-xq8f)
_GHSA — go · Dec 11 · score 0.276 · **HIGH** · CVE-2026-85280_

Affected: github.com/go-openapi/swag/yamlutils. ### Summary `yamlutils.YAMLToJSON` resolves YAML anchor/alias references by re-walking and re-expanding the aliased node tree on every reference (`yamlNode`, case `yaml.AliasNode`), rather than memoizing already-resolved aliases. A YAML document with a…

`node` `go ` `github`

### 23. [fastCRW: SSRF via JS-Rendering (CDP) Tiers Bypasses URL Safety Filter in crw Allows Attacker to Read Internal Network Responses via Open Redirect](https://github.com/advisories/GHSA-5jp3-339h-vxqw)
_GHSA — rust · Dec 11 · score 0.263 · **HIGH 7.5** · CVE-2026-87007_

Affected: crw-renderer, crw-server. **Summary** In `crw-server`, the SSRF allow/deny-list (`crw_core::url_safety`) is enforced only once, against the caller-supplied `url`, before the request is dispatched to a renderer; the CDP-driven JS-rendering tiers (LightPanda — the default JS renderer — and C…

`chrome` `ssrf`

### 24. [Microsoft releases emergency patch for new IIS zero-day exploited in attacks](https://www.bleepingcomputer.com/news/security/microsoft-releases-emergency-patch-for-new-iis-zero-day-exploited-in-attacks/)
_BleepingComputer · Dec 10 · score 1.170 · **CRITICAL 9.5**_

Microsoft has released emergency out-of-band security updates to patch a new critical Internet Information Services (IIS) vulnerability that attackers exploited in zero-day attacks. [...]

`zero-day`

### 25. [Attackers Target Ivanti ITSM Just One Day After Patch Released for CVSS 10.0 RCE Flaw](https://thehackernews.com/2026/12/attackers-target-ivanti-itsm-just-one.html)
_The Hacker News · Dec 10 · score 0.464 · **CRITICAL 9.0**_

Threat actors have been observed attempting to break into Ivanti IT Service Management (ITSM) and execute arbitrary code, according to telemetry data from Previdian. The threat intelligence firm said it observed an exploitation attempt targeting Ivanti ITSM through its global honeypot network. The a…

`.net` `ivanti` `rce` `cvss`

### 26. [Apache Patches Critical HTTP/2 Flaw That Could Allow RCE on Servers Using Reverse DNS Lookups](https://thehackernews.com/2026/12/apache-patches-critical-http2-flaw-that.html)
_The Hacker News · Dec 10 · score 0.413 · **CRITICAL 9.5**_

A critical flaw in Apache HTTP Server's HTTP/2 module allows a remote attacker to corrupt the server's memory, crash one of its child processes, and potentially lead to remote code execution. Only servers that have HTTP/2 turned on and that perform reverse DNS lookups of a client's address are affec…

`dns` `rce`

### 27. [Systerel S2OPC](https://www.cisa.gov/news-events/ics-advisories/icsa-26-344-06)
_CISA Advisories · Dec 10 · score 0.285 · **CRITICAL 9.5** · CVE-2026-142466_

View CSAF Summary Successful exploitation of this vulnerability may allow an attacker to forge a discovery entry. The following versions of Systerel S2OPC are affected: S2OPC &gt;=1.0.0|&lt;1.7.4 (CVE-2026-142466) CVSS Vendor Equipment v3 6.5 Systerel S2OPC 1 Vulnerability Missing Authentication for…

`cve-` `cvss`

### 28. [Sungrow Logger1000A](https://www.cisa.gov/news-events/ics-advisories/icsa-26-344-04)
_CISA Advisories · Dec 10 · score 0.276 · **CRITICAL 9.5**_

View CSAF Summary Successful exploitation of these vulnerabilities could allow for an attacker to execute arbitrary code, gain unauthorized access to privileged accounts, or access hard-coded credentials. The following versions of Sungrow Logger1000A are affected: Logger1000A CVSS Vendor Equipment v…

`cvss`

### 29. [CyberPower Systems PowerPanel Business Edition (PPBE)](https://www.cisa.gov/news-events/ics-advisories/icsa-26-344-02)
_CISA Advisories · Dec 10 · score 0.266 · **CRITICAL 9.5** · CVE-2026-120992, CVE-2026-123004_

View CSAF Summary Successful exploitation of these vulnerabilities could allow an attacker to upload and execute arbitrary code. The following versions of CyberPower Systems PowerPanel Business Edition (PPBE) are affected: PowerPanel Business 4.12.4 (CVE-2026-120992, CVE-2026-123004) CVSS Vendor Equ…

`cve-` `cvss`

### 30. [ThreatsDay: NVIDIA Zero-Click RCE, Linux Backdoor Returns, Antivirus-Killing Driver + 18 More Stories](https://thehackernews.com/2026/12/threatsday-nvidia-zero-click-rce-linux.html)
_The Hacker News · Dec 10 · score 0.248 · **CRITICAL 9.0**_

How much of a cyber attack can happen without anything looking out of place? Quite a bit, judging by this week's stories. Even a genuine website, a routine software update, or a tool meant to stop malware can end up helping the wrong people. There’s also a strange gap between what attackers are alre…

`linux` `rce` `backdoor`

### 31. [New Palo Alto Networks PAN-OS flaw actively targeted in attacks](https://www.bleepingcomputer.com/news/security/new-palo-alto-networks-pan-os-flaw-actively-targeted-in-attacks/)
_BleepingComputer · Dec 10 · score 0.781 · **HIGH 7.5**_

Palo Alto Networks is warning that threat actors are trying to exploit a high-severity vulnerability in its PAN-OS software for firewall appliances. [...]

`palo alto` `firewall` `exploit`

### 32. [Sunhillo Sureline](https://www.cisa.gov/news-events/ics-advisories/icsa-26-344-05)
_CISA Advisories · Dec 10 · score 0.477 · **HIGH 8.0** · CVE-2026-105819, CVE-2026-112350, CVE-2026-112351_

View CSAF Summary Successful exploitation of these vulnerabilities could result in unauthenticated access, execution of arbitrary commands, and data exfiltration on the target device. The following versions of Sunhillo Sureline are affected: Sureline &lt;9.1.5 (CVE-2026-105819, CVE-2026-112350, CVE-…

`exfiltration` `cve-` `cvss`

### 33. [Enclave: Sandbox Escape - return-value sanitizer leaks host callback via Proxy .map()](https://github.com/advisories/GHSA-6mpw-63xj-mghh)
_GHSA — npm · Dec 09 · score 1.237 · **CRITICAL 10.0** · ×2 reports · CVE-2026-85282, CVE-2026-85283_

Affected: enclave-vm. ### Summary https://github.com/agentfront/enclave/blob/05915178eec54180dbb96079f31f074b3168d49f/libs/core/src/value-sanitizer.ts#L158-L165 `sanitizeValue`, in its array branch, calls `.map()` with a host callback on an untrusted return value -> the attacker Proxy's `map` trap r…

`github` `rce`

_also: [GHSA — npm](https://github.com/advisories/GHSA-grmc-r8vw-226r)_

### 34. [F5 BIG-IP APM: F5 BIG-IP APM Improper Neutralization of Directives in Dynamically Evaluated Code ('Eval Injection') Vulnerability](https://nvd.nist.gov/vuln/detail/CVE-2026-145717)
_CISA KEV · Dec 09 · score 0.485 · **CRITICAL 9.0** · CVE-2026-145717_

F5 BIG-IP Access Policy Manager (APM) contains an improper neutralization of directives in dynamically evaluated code vulnerability when APM is provisioned and a Virtual Desktop Infrastructure (VDI) profile is configured. An unauthenticated remote attacker can send crafted requests that cause the Tr…

`f5`

### 35. [Ivanti, SAP, and WatchGuard Patch Critical Flaws, Including Three CVSS 10.0 Bugs Requiring No Login](https://thehackernews.com/2026/12/ivanti-sap-and-watchguard-patch.html)
_The Hacker News · Dec 09 · score 0.376 · **CRITICAL 9.5**_

Ivanti, SAP, and WatchGuard released patches yesterday for critical flaws in their enterprise software and firewalls, including three rated a maximum 10.0 on the CVSS scale that need no login to exploit. The most severe allows a remote attacker to run code on Ivanti IT Service Management (ITSM) serv…

`ivanti` `watchguard` `exploit` `cvss`

### 36. [Enclave: The host process can crash on Node.js 24 when scripts are run repeatedly with @enclave-vm/core](https://github.com/advisories/GHSA-j3v4-xfqw-7r96)
_GHSA — npm · Dec 09 · score 0.358 · **CRITICAL** · ×2 reports · CVE-2026-103934, CVE-2026-129310_

Affected: @enclave-vm/core. ### Summary On Node.js 24 the host process can crash with a segmentation fault while scripts are executed, without any hostile script. V8 13.x has a defect in the entry into baseline-compiled code that is reused in a new context, and running scripts repeatedly in fresh co…

`node` `v8`

_also: [GHSA — npm](https://github.com/advisories/GHSA-r2vf-x7cg-3g52)_

### 37. [ZITADEL: Server-Side Request Forgery (SSRF) in Organization Domain HTTP Verification](https://github.com/advisories/GHSA-93hm-8q29-c8cr)
_GHSA — go · Dec 09 · score 0.336 · **CRITICAL 9.1** · ×3 reports · CVE-2026-110796, CVE-2026-110800, CVE-2026-110801_

Affected: github.com/zitadel/zitadel. ### Summary A Server-Side Request Forgery (SSRF) vulnerability was discovered in Zitadel affecting: - **Organization Domain HTTP Verification:** Verifies organization domain ownership by fetching a challenge token from an organization-controlled domain over HTTP…

`github` `token` `dns` `ssrf`

_also: [GHSA — go](https://github.com/advisories/GHSA-45f2-5q3r-xgg6), [GHSA — go](https://github.com/advisories/GHSA-738m-7888-jfv8)_

### 38. [IIS2Bleed: Researchers Turn 7.5-Rated Windows Flaw Into Unauthenticated RCE on IIS Servers](https://thehackernews.com/2026/12/iis2bleed-researchers-turn-75-rated.html)
_The Hacker News · Dec 09 · score 0.279 · **CRITICAL 9.0**_

A flaw in HTTP.sys, the Windows driver that answers web requests for IIS, can leak a server's memory to anyone who can reach it over the network. Researchers at the security companies HWG Sababa and Equixly demonstrated in a lab that the leak can expose an ASP.NET application's cryptographic keys, a…

`.net` `windows` `rce`

### 39. [pyxcp 0.31.1 Malware: PyPI Supply Chain Attack Explained | Endor Labs](https://www.endorlabs.com/learn/pyxcp-0-31-1-a-hijacked-maintainer-account-turned-a-signed-pypi-release-into-an-import-time-dropper)
_Endor Labs · Dec 09 · score 1.000 · **HIGH 8.5**_

pyxcp 0.31.1 on PyPI was malicious: a hijacked maintainer account shipped an import-time dropper. See who is affected, the IOCs, and how to remediate.

`pypi` `supply chain`

### 40. [django CMS stored XSS in page deletion confirmation allows editor-to-administrator privilege escalation](https://github.com/advisories/GHSA-mgv8-5r6j-2gjq)
_GHSA — pip · Dec 09 · score 0.737 · **HIGH 7.1** · ×3 reports_

Affected: django-cms, django-cms. ## Affected version notes Verified by inspecting `cms/admin/pageadmin.py` at every release tag. The vulnerable branch was introduced by df4066639 (“fix: Added the new delete confirmation for pages also to delete translation”, #8111, 2025-01-30) and is present in eve…

`xss` `privilege escalation`

_also: [GHSA — pip](https://github.com/advisories/GHSA-cx9c-3cc5-gg94), [GHSA — pip](https://github.com/advisories/GHSA-79vf-xh44-8cpm)_

### 41. [imgproxy: SVG sanitizer bypass: javascript: href on anchor elements survives sanitization](https://github.com/advisories/GHSA-96f3-j94p-x9jv)
_GHSA — go · Dec 09 · score 0.476 · **HIGH 7.5** · ×2 reports · CVE-2026-115581, CVE-2026-115583_

Affected: github.com/imgproxy/imgproxy/v4. ### Summary There is a cross-site scripting (XSS) vulnerability in imgproxy's SVG sanitization logic. When `IMGPROXY_SANITIZE_SVG` is enabled, the sanitizer correctly strips dangerous tags and event handler attributes, but it fails to filter `javascript:` s…

`javascript` `github` `xss`

_also: [GHSA — go](https://github.com/advisories/GHSA-55vq-g34m-xp8f)_

### 42. [httpsign: Remote unauthenticated panic in VerifyRequest/VerifyResponse via crafted Signature-Input component parameters](https://github.com/advisories/GHSA-6wwm-chj6-h3p2)
_GHSA — go · Dec 09 · score 0.298 · **HIGH 7.5** · CVE-2026-73859_

Affected: github.com/yaronf/httpsign. ### Summary `httpsign` parses the client-supplied `Signature-Input` header as an RFC 8941 inner list and later iterates the attacker's component list to build the signature base. Several `field` accessors (`associatedRequest`, `structuredField`, `binarySequence`…

`github`

### 43. [Hackers Poison WordPress Plugin Notification Feeds to Plant Hidden Admin Accounts](https://thehackernews.com/2026/12/hackers-poison-wordpress-plugin.html)
_The Hacker News · Dec 09 · score 0.274 · **HIGH 8.5**_

Cybersecurity researchers have disclosed details of a software supply chain attack targeting the ExtendThemes ecosystem by poisoning the notification feeds associated with eight WordPress plugins to run malicious JavaScript and create rogue administrator accounts. "The attackers did not modify plugi…

`javascript` `supply chain`

### 44. [Ray Data read_numpy deserialization of untrusted data via hardcoded allow_pickle=True](https://github.com/advisories/GHSA-3pfc-79r8-p8r7)
_GHSA — pip · Dec 09 · score 0.218 · **HIGH 8.0** · CVE-2026-126195_

Affected: ray. ### Summary Ray is a distributed computing framework for AI and Python workloads. In Ray versions prior to 2.57.0, the `NumpyDatasource` used by the public `ray.data.read_numpy()` API calls `numpy.load()` with `allow_pickle=True` unconditionally on file contents, causing Python pickle…

`python` `deserialization`

### 45. [ContractCase: Unauthenticated Local gRPC Plugin Load RCE via Unsanitized dynamic import()](https://github.com/advisories/GHSA-q786-2x7v-hqmc)
_GHSA — npm · Dec 09 · score 0.198 · **HIGH 7.3** · CVE-2026-71484_

Affected: @contract-case/case-connector, io.contract-testing.contractcase:contract-case. ### Summary `@contract-case/case-connector@0.29.1` starts an unauthenticated gRPC server on loopback when executed. The `LOAD_PLUGIN` request handler passes the caller-supplied `moduleNames` field directly into …

`node` `javascript` `rce`

### 46. [Saulx Utils: Prototype pollution possible in deepMerge and deepMergeArrays](https://github.com/advisories/GHSA-h939-v5pf-p5xq)
_GHSA — npm · Dec 09 · score 0.185 · **HIGH 7.3** · CVE-2026-113777_

Affected: @saulx/utils. # Vulnerability Disclosure Report (Server-Side Prototype Pollution) --- ## Title Server-Side Prototype Pollution in `@saulx/utils@6.7.2` via `deepMerge()` and `deepMergeArrays()` --- ## Summary `@saulx/utils` versions `<= 6.7.2` are vulnerable to server-side prototype polluti…

`node`

### 47. [Siemens Industrial Edge Management Pro/Virtual](https://www.cisa.gov/news-events/ics-advisories/icsa-26-342-07)
_CISA Advisories · Dec 08 · score 0.267 · **CRITICAL 9.5** · ×2 reports · CVE-2026-114938_

View CSAF Summary Siemens is currently assessing the impact of Java4Shell (CVE-2026-114938) on Industrial Edge. Please check your Industrial Edge Management (IEM) setup and the underlying hardware. For your system to be exposed to this vulnerability, all of the following conditions must be met: - An…

`java` `jvm` `edge` `cve-`

_also: [CISA Advisories](https://www.cisa.gov/news-events/ics-advisories/icsa-26-342-05)_

### 48. [Gogs: Arbitrary file write via git diff --output argument injection in DiffBinary](https://github.com/advisories/GHSA-2grc-qr7q-6m36)
_GHSA — go · Dec 08 · score 0.250 · **CRITICAL 9.6** · ×2 reports · CVE-2026-82401, CVE-2026-84362_

Affected: gogs.io/gogs. ## Summary The `DiffBinary()` function in gogs/git-module passes user-controlled branch names to `git diff --full-index --binary <base> <head>` without `--end-of-options`. An attacker who pushes a branch named `--output=/path/to/target` can trigger arbitrary file writes on th…

`go `

_also: [GHSA — go](https://github.com/advisories/GHSA-mxrh-2rxr-6mqc)_

### 49. [CISA Warns of Critical Microsoft Exchange Flaw Hackers Are Exploiting to Target Email Accounts](https://thehackernews.com/2026/12/cisa-warns-of-critical-microsoft.html)
_The Hacker News · Dec 08 · score 0.233 · **CRITICAL 9.5** · CVE-2026-145693_

The U.S. Cybersecurity and Infrastructure Security Agency (CISA) on Monday added a critical security flaw impacting Microsoft Exchange to its Known Exploited Vulnerabilities (KEV) catalog, citing evidence of active exploitation. The vulnerability, tracked as CVE-2026-145693 (CVSS score: 9.3), has be…

`kev` `cve-` `cvss`

### 50. [CEFALY Connected](https://www.cisa.gov/news-events/ics-advisories/icsa-26-342-01)
_CISA Advisories · Dec 08 · score 0.222 · **CRITICAL 9.5** · CVE-2026-3414_

View CSAF Summary Successful exploitation of this vulnerability could allow an attacker to either take control of the active connection or impersonate a legitimate device. The following versions of CEFALY Connected are affected: Connected vers:all/* (CVE-2026-3414) CVSS Vendor Equipment v3 8.1 CEFAL…

`cve-` `cvss`

### 51. [HashiCorp Urges Users to Pause Automated Terraform and Vault Upgrades After CI Attack](https://thehackernews.com/2026/12/hashicorp-urges-users-to-pause.html)
_The Hacker News · Dec 08 · score 0.115 · **CRITICAL 9.0**_

HashiCorp has restricted new software releases and advised users to temporarily avoid automated upgrades of Terraform, Vault, and its other products. The move follows an attack late last week in which the infrastructure software maker's own automation accounts were used to run credential-stealing co…

`terraform` `credential`

### 52. [Syliud PayPal Plugin: Access token leak and SSRF via unauthenticated PayPal refund webhook](https://github.com/advisories/GHSA-68x5-h4fj-7x4j)
_GHSA — composer · Dec 08 · score 0.281 · **HIGH 8.2** · CVE-2026-97388_

Affected: sylius/paypal-plugin, sylius/paypal-plugin. ### Impact An unauthenticated attacker could leak a store's PayPal OAuth 2.0 access token and use the server as an SSRF proxy. The refund webhook endpoint (`POST /paypal-webhook/api/`, route `sylius_paypal_webhook_refund_order`) did not verify th…

`oauth` `token` `ssrf`

### 53. [ESPHome: XSS via malformed SSID in the captive portal](https://github.com/advisories/GHSA-f5mx-f697-fcp9)
_GHSA — pip · Dec 08 · score 0.202 · **HIGH 8.8** · CVE-2026-110781_

Affected: esphome. > **Who should care:** This is a targeted, close range attack that most operators will never face. Every outcome, including the theft of the home WiFi credentials, requires an attacker physically within WiFi range of one specific device for the whole attack: in range to broadcast …

`xss`

### 54. [Terragrunt: Engine ZIP archive extraction has no size or file-count limits, enabling decompression bomb DoS](https://github.com/advisories/GHSA-qchr-fph4-5x9f)
_GHSA — go · Dec 08 · score 0.194 · **HIGH 2.8** · ×3 reports · CVE-2026-104193, CVE-2026-115761, CVE-2026-64673_

Affected: github.com/gruntwork-io/terragrunt. ### Summary Terragrunt's experimental IaC engine feature downloads an engine archive from the location given by the `engine.source` value in your Terragrunt configuration and extracts it locally. When that source is a direct URL, Terragrunt unpacks the r…

`github`

_also: [GHSA — go](https://github.com/advisories/GHSA-mgh6-c957-m897), [GHSA — go](https://github.com/advisories/GHSA-hcvx-6gpv-2x44)_

### 55. [pygeoapi: SQL Injection in OGRProvider via unescaped attribute filter values and item identifiers](https://github.com/advisories/GHSA-6x95-wq6m-qwpf)
_GHSA — pip · Dec 08 · score 0.156 · **HIGH 8.2** · CVE-2026-77576_

Affected: pygeoapi. ### Impact pygeoapi.provider.ogr.OGRProvider constructs `OGRLayer.SetAttributeFilter()` expressions by directly interpolating unescaped user input from OGC API - Features query parameters and item identifiers. For SQLite/GeoPackage and relational database data sources, this allow…

`sqlite` `sql injection`

### 56. [imgproxy source-address guard permits CGNAT addresses](https://github.com/advisories/GHSA-8w7m-q6hg-mfqm)
_GHSA — go · Dec 08 · score 0.150 · **HIGH 7.5** · CVE-2026-115582_

Affected: github.com/imgproxy/imgproxy. ## Affected product imgproxy's HTTP/HTTPS source-image fetcher when `IMGPROXY_ALLOW_PRIVATE_SOURCE_ADDRESSES=false` and an untrusted party can select a source URL. ## Summary The source-address guard permits addresses in `100.64.0.0/10` because `VerifySourceNe…

`github` `cve-`

### 57. [OpenBao - Internal Operation Dispatching Leads to Token Creation](https://github.com/advisories/GHSA-rh46-vc3j-w2w3)
_GHSA — go · Dec 07 · score 0.272 · **CRITICAL** · CVE-2026-104088_

Affected: github.com/openbao/openbao, github.com/openbao/openbao/v2. ### Impact OpenBao's request handling mechanism did not validate operation type when non-HTTP API requests were created, such as with inline authentication and workflows. Certain internal operation types would result in token issue…

`github` `token`

### 58. [TeamViewer Warns of Critical CVSS 10.0 Flaw That Could Allow Remote Code Execution](https://thehackernews.com/2026/12/teamviewer-warns-of-critical-cvss-100.html)
_The Hacker News · Dec 07 · score 0.269 · **CRITICAL 9.5** · CVE-2026-125690_

TeamViewer on Monday released security updates for all supported platforms, including a fix for a critical vulnerability chain that could allow an attacker to execute code over a network. The vulnerability, tracked as CVE-2026-125690, carries a CVSS score of 10.0, indicating maximum severity. "Succe…

`cve-` `cvss`

### 59. [Versity Gateway: Pre-auth LDAP filter injection via access-key-id allows blind extraction of user secret keys](https://github.com/advisories/GHSA-h9jm-vfr6-ppcp)
_GHSA — go · Dec 07 · score 0.212 · **CRITICAL 9.8** · ×2 reports · CVE-2026-64853, CVE-2026-64854_

Affected: github.com/versity/versitygw. ### Summary A pre-authentication LDAP filter injection in the LDAP IAM backend allows any unauthenticated network attacker to extract the S3 secret key of any LDAP-backed user (including admin-role users) via a blind boolean oracle, and subsequently authentica…

`go ` `github` `iam` `s3`

_also: [GHSA — go](https://github.com/advisories/GHSA-4j3m-92w4-89g3)_

### 60. [phonenumbers: Unbounded allocation in Format()/IsValidNumber() via untrusted PhoneNumber.NumberOfLeadingZeros](https://github.com/advisories/GHSA-4h7c-rcfg-mqmw)
_GHSA — go · Dec 07 · score 0.167 · **HIGH 7.5** · ×2 reports · CVE-2026-81193, CVE-2026-81492_

Affected: github.com/nyaruka/phonenumbers, github.com/nyaruka/phonenumbers/v2. ### Summary `GetNationalSignificantNumber()` allocates a byte slice whose length is taken directly from the `number_of_leading_zeros` field of the `PhoneNumber` protobuf message, with no upper bound. This function is call…

`github`

_also: [GHSA — go](https://github.com/advisories/GHSA-374v-j3m9-frpm)_

### 61. [Secure Registry Now Supports the Terraform Registry: Protect Your Infrastructure from Compromised Providers and Modules](https://www.stepsecurity.io/blog/secure-registry-now-supports-the-terraform-registry-protect-your-infrastructure-from-compromised-providers-and-modules)
_StepSecurity · Dec 12 · score 0.234_

Secure Registry now supports the Terraform Registry. Protect your infrastructure from compromised providers and modules with cooldown and block list controls.

`terraform`

### 62. [Improvements to GitHub Copilot usage reporting](https://blog.github.com/changelog/2026-12-11-two-fixes-to-copilot-usage-reporting-ga/)
_GitHub Changelog · Dec 12 · score 0.036_

We fixed a bug that counted Copilot code review as Copilot cloud agent activity. We also changed how code review sessions are counted, so each review now counts once. You may see lower cloud agent co… The post Improvements to GitHub Copilot usage reporting appeared first on The GitHub Blog .

`github`

### 63. [GPT-6.3 Astra in GitHub Copilot](https://blog.github.com/changelog/2026-12-11-gpt-6-3-astra-in-github-copilot/)
_GitHub Changelog · Dec 12 · score 0.036_

GPT-6.3 Astra, OpenAI's latest Astra model, is now generally available in GitHub Copilot. It is designed for agentic coding, long-running tasks, and terminal work. In early testing, GPT-6.3 Astra sol… The post GPT-6.3 Astra in GitHub Copilot appeared first on The GitHub Blog .

`github`

### 64. [Introducing Wiz Supply Chain Gateway](https://www.wiz.io/blog/introducing-wiz-supply-chain-gateway)
_Wiz Research · Dec 11 · score 1.001_

AI coding agents install open-source packages at machine speed, creating new supply chain risks. Learn how Wiz Supply Chain Gateway blocks malicious npm and PyPI packages at install time using your policies and Wiz threat intelligence.

`npm` `pypi` `supply chain`

### 65. [Holocron: Remote code execution via git ext:: transport in a crafted webhook clone URL (holocron-sync --webhook)](https://github.com/advisories/GHSA-82ww-mx23-fmq6)
_GHSA — pip · Dec 11 · score 0.693 · **MEDIUM 6.7** · ×2 reports · CVE-2026-81512, CVE-2026-81514_

Affected: holocron-sync. ## Impact The webhook listener passes the push event's repository.clone_url unsanitized into git clone (sync_one_repo → _ensure_local_mirror in src/holocron/mirror.py). Because the value is not restricted to an http(s) URL, a clone_url using git's ext:: transport — e.g. ext:…

`container` `docker`

_also: [GHSA — pip](https://github.com/advisories/GHSA-fcw5-h6vw-hqqh)_

### 66. [AbstractIntegratedModule: Exposed authentication Security Vulnerability in the P2P Layer](https://github.com/advisories/GHSA-fph3-ppxq-vg3g)
_GHSA — pip · Dec 11 · score 0.626 · **MEDIUM** · CVE-2026-97383_

Affected: AbstractIntegratedModule. ### Vulnerabilities and Impacts - AbstractIntegratedModule has a Vulnerability in its P2P Layer using Socket based comms, The Vulnerability includes: - Vulnerability — auth token logged in plaintext in specific edge Cases during production (line 5929) CONFIRMED: p…

`token` `edge`

### 67. [Zotero MCP Server Compromise Delivers Malfunctioning Windows and macOS Malware](https://socket.dev/blog/zotero-mcp-compromise?utm_medium=feed)
_Socket Blog · Dec 11 · score 0.524_

A compromised Zotero MCP server release on PyPI delivers Windows and macOS malware. Dynamic analysis reveals why both payloads failed to execute as intended.

`pypi` `windows` `macos`

### 68. [Ryanair data breach at payment provider impacts 500,000 passengers](https://www.bleepingcomputer.com/news/security/ryanair-data-breach-at-payment-provider-impacts-500-000-passengers/)
_BleepingComputer · Dec 11 · score 0.453_

Irish airline Ryanair has disclosed that a data breach at its third-party payment service provider, APEXX, exposed the personal information of approximately 500,000 passengers. [...]

`breach`

### 69. [OpenLore: Path Traversal in OpenLore Spec-Generation Writer via Unsanitized LLM-Derived domain Field](https://github.com/advisories/GHSA-5j8x-q7q6-58j5)
_GHSA — npm · Dec 11 · score 0.392 · **MEDIUM 4.7** · CVE-2026-87001_

Affected: openlore. **Summary**: An attacker who controls the content of a repository analyzed by `openlore generate` can cause the OpenSpec spec-generation pipeline to write attacker-influenced Markdown to an arbitrary filesystem path outside the target project, because the `domain` value returned …

`npm`

### 70. [Malicious packages: 7 trojanized Baileys forks auto-following channel…](https://github.com/ossf/malicious-packages/commit/2175038d1c0f0ee5238979c2c7b50b94dd902ab7)
_OpenSSF Malicious Packages · Dec 11 · score 0.222_

Malicious packages: 7 trojanized Baileys forks auto-following channels (npm), plus versions for @udmodz0/baileys (#1931) * Malicious packages: 9 trojanized Baileys forks auto-following channels (npm), plus versions for @udmodz0/baileys Signed-off-by: wormsign &lt;w0rmsign@proton.me&gt; * Drop @depay…

`npm`

### 71. [deja-vu: Agent config backups can expose credentials and crafted session IDs can alter resume commands](https://github.com/advisories/GHSA-x885-hr98-9crg)
_GHSA — go · Dec 11 · score 0.219 · **MEDIUM** · CVE-2026-85991_

Affected: github.com/vshulcz/deja-vu. ## Summary Two security weaknesses were found while reviewing deja-vu's trust boundaries around agent-config installation and session resume. Both are present in the current v0.12.0 release and in `main` at `0134378914a99f989f14ed8089fa88cc075e4663` (2026-07-18)…

`github` `session`

### 72. [Police seize Chaos ransomware sites, confirm link to BlackSuit](https://www.bleepingcomputer.com/news/security/police-seize-chaos-ransomware-sites-confirm-link-to-blacksuit/)
_BleepingComputer · Dec 11 · score 0.215_

In a joint press release on December 8, the Oldenburg Public Prosecutor's Office and the Lower Saxony State Criminal Police Office (LKA) said investigators had continued monitoring the ransomware gang after the July 2025 BlackSuit takedown. [...]

`ransomware`

### 73. [Bump the actions-minor-updates group across 1 directory with 6 update…](https://github.com/ossf/malicious-packages/commit/b84e31666f735d4decd9aeef9f5db982563530aa)
_OpenSSF Malicious Packages · Dec 11 · score 0.214_

Bump the actions-minor-updates group across 1 directory with 6 updates (#1936) Bumps the actions-minor-updates group with 6 updates in the / directory: | Package | From | To | | --- | --- | --- | | [github/codeql-action/init](https://github.com/github/codeql-action) | `4.39.3` | `4.39.5` | | [github…

`github` `aws`

### 74. [btrfs-backup-ng: Raw-target encryption silently ignored — backups written in plaintext](https://github.com/advisories/GHSA-vr25-6vrh-869j)
_GHSA — pip · Dec 11 · score 0.211 · **MEDIUM** · CVE-2026-86057_

Affected: btrfs-backup-ng. ### Summary A raw target (`raw://` / `raw+ssh://`) configured with `encrypt = "gpg"` or `encrypt = "openssl_enc"` was written **unencrypted**. The configuration loader dropped the `encrypt` / `gpg_recipient` / `gpg_keyring` / `openssl_cipher` settings, so the raw endpoint …

`openssl` `ssh`

### 75. [Bump the go-minor-updates group across 1 directory with 2 updates (#1…](https://github.com/ossf/malicious-packages/commit/d5eda0fe26a3b0a4bc3f6eedebfaf51b2c46a1da)
_OpenSSF Malicious Packages · Dec 11 · score 0.208_

Bump the go-minor-updates group across 1 directory with 2 updates (#1937) Bumps the go-minor-updates group with 2 updates in the / directory: [cloud.google.com/go/storage](https://github.com/googleapis/google-cloud-go) and [github.com/aws/aws-sdk-go-v2/service/s3](https://github.com/aws/aws-sdk-go-v…

`github` `aws` `s3`

### 76. [async-upnp-client: SSRF via unvalidated service URLs and weak discovery-location validation](https://github.com/advisories/GHSA-94v4-2fvf-ff8p)
_GHSA — pip · Dec 11 · score 0.189 · **LOW 3.1** · CVE-2026-75515_

Affected: async-upnp-client. ### Impact A malicious UPnP device on the local network — or an attacker able to inject SSDP responses — can cause an application using `async-upnp-client` to issue HTTP requests to arbitrary internal or external hosts, including cloud-metadata endpoints (`169.254.169.25…

`ssrf`

### 77. [Add OSV report for zotero-mcp-server 0.18.1 (PyPI) (#1938)](https://github.com/ossf/malicious-packages/commit/ae0fd82e63b54b809d693c540fc90f40d034c7d4)
_OpenSSF Malicious Packages · Dec 11 · score 0.164_

Add OSV report for zotero-mcp-server 0.18.1 (PyPI) (#1938) Signed-off-by: Kunal Singh &lt;kunalsin9h@gmail.com&gt; Co-authored-by: Caleb Brown &lt;calebbrown@google.com&gt;

`pypi`

### 78. [Gortex: Symlink Following in Indexer File-Walk Allows Out-of-Repo Content Disclosure via search_text](https://github.com/advisories/GHSA-6vhf-4wcm-2r83)
_GHSA — go · Dec 11 · score 0.162 · **MEDIUM 5.5** · CVE-2026-87003_

Affected: github.com/zzet/gortex. ## Summary An improper link resolution flaw in gortex's repository indexer allows a symlinked *file* entry pointing outside the indexed repository root to be silently walked, content-indexed, and later served verbatim — including to a fully out-of-root target — by t…

`github`

### 79. [GitHub says hackers breached 4,300 internal repos in May incident](https://www.bleepingcomputer.com/news/security/github-says-hackers-breached-4-300-internal-repos-in-may-incident/)
_BleepingComputer · Dec 11 · score 0.151_

In an update published Thursday, GitHub said that attackers breached approximately 4,300 internal repositories in a May 2026 incident. [...]

`github`

### 80. [tinyhttp: Path Traversal in `res.sendFile()` and `res.download()` when `root` option is not specified.](https://github.com/advisories/GHSA-6j45-w2wp-gg6g)
_GHSA — npm · Dec 11 · score 0.151 · **MEDIUM 5.9** · CVE-2026-85722_

Affected: @tinyhttp/send. ### Summary `res.sendFile()` and `res.download()` in `@tinyhttp/send` v2.2.5 fail to check for directory traversal sequences (`../`) when the `root` option is omitted. This allows an attacker to read **any file on the server filesystem** accessible to the Node.js process (i…

`node`
