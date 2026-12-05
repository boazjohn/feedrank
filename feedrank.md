# feedrank — 2026-12-05

_80 items, 5d window._

### 1. [Microsoft Azure API Management (APIM): Microsoft Azure API Management Incorrect Authorization Vulnerability](https://nvd.nist.gov/vuln/detail/CVE-2026-139934)
_CISA KEV · Dec 05 · score 2.590 · **CRITICAL 9.5** · ×5 reports · CVE-2026-139934, CVE-2026-80325, CVE-2026-80326_

Microsoft Azure API Management contains an incorrect authorization vulnerability that allows an unauthenticated remote attacker to send specially crafted requests to affected APIM Classic instances and perform unauthorized administrative operations, including secrets-management operations. Required …

`azure`

_also: [CISA KEV](https://nvd.nist.gov/vuln/detail/CVE-2026-80325), [CISA KEV](https://nvd.nist.gov/vuln/detail/CVE-2026-80326), [CISA Advisories](https://www.cisa.gov/news-events/alerts/2026/12/04/cisa-adds-three-known-exploited-vulnerabilities-catalog), [The Hacker News](https://thehackernews.com/2026/12/cisa-warns-of-3-critical-pingidm-and.html)_

### 2. [node-tar: Denial of service via unbounded memory allocation bypassing maxDecompressionRatio](https://github.com/advisories/GHSA-9239-v992-p74f)
_GHSA — npm · Dec 05 · score 1.316 · **HIGH** · ×21 reports · CVE-2026-140229, CVE-2026-140230, CVE-2026-140231_

Affected: tar. ### Summary The `maxDecompressionRatio` guard `tar` added for GHSA-23hp-3jrh-7fpw is evaluated *after* node zlib has already materialized the inflated output, so it observes an allocation rather than bounding one. A remote, unauthenticated party who can hand `tar.t()`/`tar.x()` an arc…

`node`

_also: [GHSA — npm](https://github.com/advisories/GHSA-xm6h-2993-3ch9), [GHSA — npm](https://github.com/advisories/GHSA-9hmx-4f52-v64x), [GHSA — npm](https://github.com/advisories/GHSA-wpwg-r92p-fjjh), [GHSA — npm](https://github.com/advisories/GHSA-rgjp-p5j7-w36x), [GHSA — npm](https://github.com/advisories/GHSA-qv2w-fc3h-pm27)_

### 3. [Hackers exploit new Acronis Backup vulnerability in the wild](https://www.bleepingcomputer.com/news/security/acronis-warns-of-new-backup-plugin-flaw-exploited-in-attacks/)
_BleepingComputer · Dec 04 · score 1.022 · **CRITICAL 9.5**_

Acronis has released hotfixes for an actively exploited vulnerability in its cPanel, WebHost Manager (WHM), and Plesk backup extension. [...]

`exploit` `actively exploited` `in the wild`

### 4. [Algernon: Authorization bypass on case-insensitive filesystems](https://github.com/advisories/GHSA-vm84-8c4p-64hx)
_GHSA — go · Dec 04 · score 0.876 · **CRITICAL 9.4** · CVE-2026-68548_

Affected: github.com/xyproto/algernon. ## Summary Algernon's URL-prefix authorization gate matches its protected prefixes (`/admin`, `/repo`, `/data`) with **case-sensitive** `strings.HasPrefix`, while the exact same raw `req.URL.Path` is later resolved against the filesystem. On case-insensitive fi…

`github` `windows` `macos`

### 5. [Risky Bulletin: NSA urges immediate PQC transition](https://risky.biz/RBNEWS642/)
_Risky Business News · Dec 04 · score 0.856 · **CRITICAL 9.5**_

The NSA urges an immediate transition to post quantum algorithms, hackers breach a New Zealand Ministry of Foreign Affairs system, the UK will ban critical infrastructure ransomware payments, and Drupal’s parent company gets hacked.

`ransomware` `breach`

### 6. [Critical JetBrains TeamCity flaw exploited to hijack build agents](https://www.bleepingcomputer.com/news/security/critical-jetbrains-teamcity-flaw-exploited-to-hijack-build-agents/)
_BleepingComputer · Dec 04 · score 0.666 · **CRITICAL 9.5** · ×2 reports · CVE-2026-136858_

Hackers are targeting JetBrains TeamCity On-Premises in attacks that exploit a critical vulnerability tracked as CVE-2026-136858 to hijack build agents. [...]

`exploit` `cve-`

_also: [The Hacker News](https://thehackernews.com/2026/12/critical-jetbrains-teamcity-flaw-lets.html)_

### 7. [Hackers now exploiting critical Veeam flaws patched in August](https://www.bleepingcomputer.com/news/security/hackers-now-exploiting-critical-veeam-flaws-patched-in-august/)
_BleepingComputer · Dec 04 · score 0.552 · **CRITICAL 9.5**_

Two critical-severity Veeam vulnerabilities patched in August are now being actively exploited in attacks, according to the Canadian Centre for Cyber Security. [...]

`actively exploited`

### 8. [U.K. to Ban Hospitals, Schools, and Critical Infrastructure From Paying Ransomware Gangs](https://thehackernews.com/2026/12/uk-to-ban-hospitals-schools-and.html)
_The Hacker News · Dec 04 · score 0.496 · **CRITICAL 9.5**_

The U.K. government has announced plans to bar public sector entities and critical national infrastructure (CNI) providers from paying ransomware gangs in an attempt to tackle cybercrime and cut the financial motive that underpins the scheme. As part of the National Cyber Action Plan due to be annou…

`ransomware`

### 9. [MoggyDay Hub: The Operation Behind the Fake GTA VI Launchers](https://www.reversinglabs.com/blog/moggyday-hub-the-operation-behind-the-fake-gta-vi-launchers)
_ReversingLabs · Dec 04 · score 0.268 · **CRITICAL 9.0**_

ReversingLabs researchers uncover a broader malware distribution operation, tracing related credential-stealing malware back nearly two months before the GTA VI lure and identifying previously undocumented threat infrastructure.

`credential`

### 10. [Istio: Workload identity impersonation via a mis-encoded SAN when using an external certificate signer](https://github.com/advisories/GHSA-jjv7-h974-mjch)
_GHSA — go · Dec 04 · score 3.194 · **HIGH 8.6** · ×17 reports · CVE-2026-144418, CVE-2026-144419, CVE-2026-144420_

Affected: istio.io/istio. ### Summary A URI SAN is a context-specific, primitive GeneralName with tag number 6 (identifier octet `0x86`). `ExtractIDsFromSAN` ([san.go](https://github.com/istio/istio/blob/1.32.0/security/pkg/pki/util/san.go#L149-L194)) matched on the tag number alone, ignoring the AS…

`go ` `github` `istio` `tls` `certificate`

_also: [GHSA — go](https://github.com/advisories/GHSA-2crx-44xc-8wq7), [GHSA — go](https://github.com/advisories/GHSA-g435-phf9-7g5m), [GHSA — go](https://github.com/advisories/GHSA-r567-vfff-9c27), [GHSA — go](https://github.com/advisories/GHSA-vwc3-94w5-r373), [GHSA — go](https://github.com/advisories/GHSA-94hp-7c48-x2x3)_

### 11. [CISA Adds One Known Exploited Vulnerability to Catalog](https://www.cisa.gov/news-events/alerts/2026/12/03/cisa-adds-one-known-exploited-vulnerability-catalog)
_CISA Advisories · Dec 04 · score 2.021 · **HIGH 7.5** · ×2 reports · CVE-2026-87887_

CISA has added one new vulnerability to its&nbsp; Known Exploited Vulnerabilities (KEV) Catalog , based on evidence of active exploitation. CVE-2026-87887 Acronis Backup Incorrect Authorization Vulnerability This type of vulnerability is a frequent attack vector for malicious cyber actors and poses …

`kev` `cve-`

_also: [The Hacker News](https://thehackernews.com/2026/12/hackers-target-acronis-backup-plugin.html)_

### 12. [Vue I18n: sanitizeTranslatedHtml bypass via unterminated attribute values](https://github.com/advisories/GHSA-9qc3-h48f-7h96)
_GHSA — npm · Dec 04 · score 1.282 · **HIGH 7.3** · ×2 reports · CVE-2026-144408, CVE-2026-144409_

Affected: vue-i18n, vue-i18n, vue-i18n, vue-i18n, petite-vue-i18n. ## Summary When `escapeParameter` is enabled (`escapeParameterHtml` in the Legacy API), Vue I18n passes the translated string through `sanitizeTranslatedHtml()`. The sanitizer disables `javascript:` URLs by rewriting them to `about:b…

`javascript` `token`

_also: [GHSA — npm](https://github.com/advisories/GHSA-mp7h-j8pr-w35w)_

### 13. [Mongoose: `sanitizeFilter` bypass via MongoDB internal top-level query operators such as `$_internalSchemaXor`](https://github.com/advisories/GHSA-25v4-hrwm-qj9f)
_GHSA — npm · Dec 04 · score 0.917 · **HIGH 7.5** · ×3 reports · CVE-2026-142595, CVE-2026-142596, CVE-2026-142608_

Affected: mongoose, mongoose, mongoose, mongoose. ### Summary Mongoose's `sanitizeFilter` option is meant to block query selector injection. Before this fix, it only refused four top-level operators by name: `$jsonSchema`, `$where`, `$expr` and `$text`. Any other top-level `$` operator was passed to…

`mongodb`

_also: [GHSA — npm](https://github.com/advisories/GHSA-xfcm-rmv3-crmq), [GHSA — npm](https://github.com/advisories/GHSA-rxm2-55pg-68q6)_

### 14. [Laravel: Numeric validation can exhaust resources via extreme exponent input](https://github.com/advisories/GHSA-c25c-x5r7-2v5m)
_GHSA — composer · Dec 04 · score 0.849 · **HIGH 7.5** · ×16 reports · CVE-2026-142610, CVE-2026-142612, CVE-2026-142622_

Affected: laravel/framework, laravel/framework. ### Impact The `multiple_of` validation rule, and the `gt`, `gte`, `lt` and `lte` rules when they compare against another numeric field, expand numeric input using arbitrary-precision arithmetic without bounding its exponent. A request containing a ver…

`php`

_also: [GHSA — composer](https://github.com/advisories/GHSA-ww2c-pqp9-rvrq), [GHSA — composer](https://github.com/advisories/GHSA-h84h-g58v-xg2h), [GHSA — composer](https://github.com/advisories/GHSA-h2hg-mfj4-rg7q), [GHSA — composer](https://github.com/advisories/GHSA-wwq3-m3j5-wv66), [GHSA — composer](https://github.com/advisories/GHSA-cgwv-q695-mj8g)_

### 15. [OpenEMR healthcare software bugs exploited for credential theft](https://www.bleepingcomputer.com/news/security/openemr-healthcare-software-bugs-exploited-for-credential-theft/)
_BleepingComputer · Dec 04 · score 0.751 · **HIGH 8.5**_

Threat actors began exploiting multiple vulnerabilities in the open-source OpenEMR electronic health records system within 24 hours of their public disclosure. [...]

`credential`

### 16. [GotaTun: Oversized UDP datagram can stop default Windows Device reception](https://github.com/advisories/GHSA-fc57-wfhg-7c2w)
_GHSA — rust · Dec 04 · score 0.511 · **HIGH 7.5** · CVE-2026-144412_

Affected: gotatun. ### Summary An unauthenticated sender able to deliver a UDP datagram larger than 4096 bytes to a Windows Device using the built-in transport without `windows-gro` can stop inbound processing for all peers on that Device. Source inspection indicates that the outage lasts until the …

`windows`

### 17. [Hackers Target Russia and Belarus With EAGERBEE Backdoor Featuring 52-Command Spy Plugin](https://thehackernews.com/2026/12/hackers-target-russia-and-belarus-with.html)
_The Hacker News · Dec 04 · score 0.361 · **HIGH 8.5**_

Cybersecurity researchers have discovered a previously undocumented plugin associated with a backdoor called EAGERBEE that has been put to use in attacks targeting Russian and Belarusian entities since 2024. The plugin, called HiveMind, supports more than 50 commands, according to a detailed technic…

`backdoor`

### 18. [websocket-driver: Server crash triggered by client sending message data in the same TCP chunk as request headers](https://github.com/advisories/GHSA-mxfr-rg9v-vp3c)
_GHSA — npm · Dec 04 · score 0.357 · **HIGH 7.5** · CVE-2026-144303_

Affected: websocket-driver. ### Summary A WebSocket server implemented using `websocket-driver` can be made to crash by a remote client sending WebSocket message data in the TCP chunk as its handshake request headers. ### Details The `websocket.http()` driver constructor is designed to be used with …

`node`

### 19. [cross-spawn: Command injection on Windows when the command is not a plain program name or path](https://github.com/advisories/GHSA-w3gc-668g-rf8f)
_GHSA — npm · Dec 04 · score 0.346 · **HIGH 8.1** · ×2 reports · CVE-2026-137197, CVE-2026-137198_

Affected: cross-spawn, cross-spawn. ### Impact On Windows, cross-spawn runs commands that aren't executables, such as batch files (`.bat` and `.cmd`), through `cmd.exe`, and escapes their arguments for it. Batch files need a stricter escaping, because `cmd.exe` parses their arguments a second time. …

`node` `github` `windows`

_also: [GHSA — npm](https://github.com/advisories/GHSA-m6qr-m48x-3xhh)_

### 20. [G.SKILL website hacked to distribute malware in software downloads](https://www.bleepingcomputer.com/news/security/gskill-website-hacked-to-distribute-malware-in-software-downloads/)
_BleepingComputer · Dec 04 · score 0.284 · **HIGH 8.5**_

The official website of computer accessory manufacturer G.SKILL has been hacked, and threat actors have modified software download links to distribute malware that acts as a backdoor on Windows devices. [...]

`windows` `backdoor`

### 21. [Pion DTLS: Client authentication bypass when client and server connections share a session store](https://github.com/advisories/GHSA-cqhp-ggp7-58qj)
_GHSA — go · Dec 03 · score 1.931 · **CRITICAL 9.1** · ×2 reports · CVE-2026-135389, CVE-2026-135390_

Affected: github.com/pion/dtls/v2, github.com/pion/dtls/v3, github.com/pion/dtls/v4. ### Summary Pion DTLS does not distinguish sessions created by a client from sessions created by a server. When an application shares a SessionStore between its outbound connections and its listener, a malicious ser…

`github` `session` `authentication bypass`

_also: [GHSA — go](https://github.com/advisories/GHSA-hhpj-h56m-9f2p)_

### 22. [Critical vBulletin Flaw Gets Public Exploit for Unauthenticated Remote Code Execution](https://thehackernews.com/2026/12/critical-vbulletin-flaw-gets-public.html)
_The Hacker News · Dec 03 · score 0.773 · **CRITICAL 9.5** · CVE-2026-137330_

A proof-of-concept exploit is now public for a critical flaw in vBulletin that allows anyone without an account to run operating system commands on a self-hosted forum server. The flaw, tracked as CVE-2026-137330 and named vBulletin2Shell, was fixed in a November 19 update, and security researcher D…

`exploit` `cve-`

### 23. [Fider: Multi-tenant verification-key bypass enables cross-tenant account takeover](https://github.com/advisories/GHSA-vxjw-gv4f-vq58)
_GHSA — go · Dec 03 · score 0.702 · **CRITICAL 9.6** · CVE-2026-65840_

Affected: github.com/getfider/fider. ## Summary In multi-tenant mode (`HOST_MODE=multi`), an attacker can use an email verification key issued by Tenant A to authenticate as the same email address on Tenant B. This completely bypasses tenant isolation and allows unauthorized account takeover across …

`github` `postgres`

### 24. [Critical 21-Year-Old Linux Kernel Flaw Lets Attackers Bypass Firewalls with Crafted IPv6 Packets](https://thehackernews.com/2026/12/critical-21-year-old-linux-kernel-flaw.html)
_The Hacker News · Dec 03 · score 0.467 · **CRITICAL 9.5** · CVE-2026-139281_

A critical flaw in the Linux kernel's Netfilter connection tracking can let a remote attacker send crafted IPv6 traffic past stateful firewall rules to services those rules are meant to block. The bug, tracked as CVE-2026-139281, is rated 9.1 out of 10 by Red Hat and requires no credentials or user …

`linux` `kernel` `firewall` `cve-`

### 25. [DOMPurify SAFE_FOR_TEMPLATES bypass: nested <form> makes a template expression reassemble when sanitized output is reparsed](https://github.com/advisories/GHSA-hrxw-jjj6-2g2j)
_GHSA — npm · Dec 03 · score 0.718 · **HIGH 6.1** · ×2 reports · CVE-2026-140391, CVE-2026-144292_

Affected: dompurify. ### Summary With `SAFE_FOR_TEMPLATES: true`, DOMPurify 3.4.18 returns a string that contains no `{{` or `}}`, yet becomes a live `{{…}}` expression as soon as it is assigned to `innerHTML`. A template engine that compiles that DOM (verified with Vue 3 in-DOM templates and Angula…

`npm` `javascript`

_also: [GHSA — npm](https://github.com/advisories/GHSA-qm7q-q8h9-jg8q)_

### 26. [TastyIgniter: Forged Webhook Payload Leads to Order Fraud Without Payment](https://github.com/advisories/GHSA-v7c9-gjc9-fv7g)
_GHSA — composer · Dec 03 · score 0.639 · **HIGH 8.6** · CVE-2026-69180_

Affected: tastyigniter/ti-ext-payregister. # Security Advisory: Forged Webhook Payload Leads to Order Fraud Without Payment ## Summary | Field | Details | |---|---| | **Package** | `tastyigniter/ti-ext-payregister` | | **Affected File** | `src/Payments/Stripe.php` — `getWebhookPayload()` (lines 741–…

`php` `stripe`

### 27. [Eclipse Theia: SSRF and internal response disclosure via request-service RPC](https://github.com/advisories/GHSA-2m57-xxmh-v696)
_GHSA — npm · Dec 03 · score 0.476 · **HIGH 8.8** · ×2 reports · CVE-2026-10054, CVE-2026-10055_

Affected: @theia/core, @theia/request. ### Impact A client that can reach the standard browser-facing `/services` messaging endpoint can invoke the `/services/request-service` RPC with an attacker-controlled URL. The Theia backend performs the HTTP request server-side via `BackendRequestFacade` (`pa…

`node` `ssrf`

_also: [GHSA — npm](https://github.com/advisories/GHSA-78g8-vm3p-97c6)_

### 28. [WhoDB: Unauthenticated host file read through forged profile trust](https://github.com/advisories/GHSA-2mwr-p8j5-rm33)
_GHSA — go · Dec 03 · score 0.360 · **HIGH 8.6** · CVE-2026-142651_

Affected: github.com/clidey/whodb/core. ## Summary WhoDB accepted a client-controlled `IsProfile` flag from legacy Bearer and `Token` cookie credentials. Setting this flag to `true` allowed an unauthenticated requester to pass arbitrary advanced MySQL connection options, including `allowAllFiles=tru…

`github` `mysql` `token`

### 29. [Fickling safety checks can miss dangerous standard-library imports](https://github.com/advisories/GHSA-m6fh-58r7-x697)
_GHSA — pip · Dec 03 · score 0.255 · **HIGH** · ×2 reports · CVE-2026-14534, CVE-2026-14535_

Affected: fickling. # Analysis The fix adds `_posixsubprocess`, `site` and `atexit` to the blocklist (https://github.com/trailofbits/fickling/commit/e8408615b63adf034f891f653692ab9b51f0f5af). # Original report _posixsubprocess, site, and atexit are missing from UNSAFE_IMPORTS in fickle.py. This shar…

`github` `cve-`

_also: [GHSA — pip](https://github.com/advisories/GHSA-cffv-grgg-g429)_

### 30. [Agenta: SQL injection in tracing full-text content filter](https://github.com/advisories/GHSA-96p7-33vc-xgf2)
_GHSA — pip · Dec 03 · score 0.205 · **HIGH 7.7** · CVE-2026-142652_

Affected: agenta. ### Impact The full-text `content` filter used by the span query endpoint (`POST /api/spans/query`) inserted the user-supplied search term into the SQL query without parameter binding or escaping. A single quote in the search term ends the SQL string literal, and the rest of the te…

`sql injection`

### 31. [Pion DTLS: Oversized peer RSA keys allow excessive CPU consumption during DTLS handshakes](https://github.com/advisories/GHSA-jp25-wc3w-p9xp)
_GHSA — go · Dec 02 · score 0.383 · **CRITICAL 9.1** · ×3 reports · CVE-2026-135388, CVE-2026-135391, CVE-2026-135392_

Affected: github.com/pion/dtls/v3, github.com/pion/dtls/v2, github.com/pion/dtls/v4. ### Summary Pion DTLS did not limit the size of RSA public keys in peer certificates before performing signature verification. A remote peer could provide a certificate containing an unusually large RSA modulus and …

`github` `certificate`

_also: [GHSA — go](https://github.com/advisories/GHSA-jm57-r6vj-mwg9), [GHSA — go](https://github.com/advisories/GHSA-7c2r-jhm9-43vf)_

### 32. [Google Fixes Android Video Decoder and IMS Flaws That Could Allow RCE Without User Interaction](https://thehackernews.com/2026/12/google-fixes-android-video-decoder-and.html)
_The Hacker News · Dec 02 · score 0.320 · **CRITICAL 9.0**_

Three security flaws fixed in Android 17 QPR2 could let an attacker run code on a device without any action from its user, according to the CVE descriptions Google wrote for them. They sit among 85 flaws the company disclosed yesterday in the quarterly release's security notes, and a device is prote…

`rce`

### 33. [Introducing Wiz for SaaS: Protect Critical Business Platforms with the Security Graph](https://www.wiz.io/blog/introducing-wiz-for-saas-security)
_Wiz Research · Dec 02 · score 0.246 · **CRITICAL 9.5**_

SaaS platforms now hold your most sensitive data and run AI agents that can reach your crown jewels and production environments. Wiz brings them into the Security Graph alongside your cloud, so teams can find the toxic combinations that cross between SaaS and cloud.

`teams`

### 34. [New Django4Shell Vulnerability Enables Django RCE via GeoDjango Form Validation](https://thehackernews.com/2026/12/new-django4shell-vulnerability-enables.html)
_The Hacker News · Dec 02 · score 0.208 · **CRITICAL 9.5** · CVE-2026-124827_

The maintainers of Django have released versions 6.1.4, 6.0.11, and 5.2.20 to address seven security vulnerabilities, including a critical security flaw that could potentially enable remote code execution. The vulnerability, tracked as CVE-2026-124827 (CVSS score: 9.0), has been codenamed Django4she…

`rce` `cve-` `cvss`

### 35. [RubyGems Is No Longer Sitting Out: The 2026 Almanac of Malicious Gems](https://www.reversinglabs.com/blog/rubygems-is-no-longer-sitting-out-the-2026-almanac-of-malicious-gems)
_ReversingLabs · Dec 02 · score 3.277 · **HIGH 8.5** · ×6 reports_

In 2026, RubyGems went from a quiet corner of open-source supply chain security to an active target. ReversingLabs researchers walk through this year's campaigns, from infostealers and a mass-publishing wave to hijacked dormant packages and a Shai-Hulud descendant, and explain why repositories with …

`npm` `rubygems` `supply chain` `shai-hulud`

_also: [GHSA — pip](https://github.com/advisories/GHSA-m6xr-c2x3-g93f), [GHSA — pip](https://github.com/advisories/GHSA-298x-3jqf-3wvc), [GHSA — pip](https://github.com/advisories/GHSA-qmjc-65wp-7v34), [GHSA — pip](https://github.com/advisories/GHSA-jwjq-c2gw-w78m), [GHSA — pip](https://github.com/advisories/GHSA-2cv2-jjxv-85fg)_

### 36. [OpenTelemetry Collector gRPC zstd decoder permits pre-authentication memory exhaustion](https://github.com/advisories/GHSA-vf52-ppm4-c35w)
_GHSA — go · Dec 02 · score 0.351 · **HIGH 7.5**_

Affected: go.opentelemetry.io/collector/config/confighttp, go.opentelemetry.io/collector/config/configgrpc. ## Summary The OTLP/HTTP and OTLP/gRPC receive paths decode zstd-compressed requests without limiting the decoder's history window. A sender declares that window in a single header byte, and t…

`opentelemetry`

### 37. [Fail2Install (CVE-2026-132165): Drupal Installer Flaw Lets Attackers Take Over Sites and Run Code](https://www.stepsecurity.io/blog/fail2install-cve-2026-132165)
_StepSecurity · Dec 02 · score 0.304 · **HIGH 8.0** · CVE-2026-132165_

Drupal CVE-2026-132165 (Fail2Install) is an unauthenticated installer flaw that can reinstall a live site and run code. We reproduced the re-entry, confirmed the fix, and show how to detect and block it.

`cve-`

### 38. [Waline: UserList stored XSS via unescaped commenter fields](https://github.com/advisories/GHSA-7w94-hxwm-gg99)
_GHSA — npm · Dec 02 · score 0.184 · **HIGH 7.2** · CVE-2026-64671_

Affected: @waline/client. ### Summary The `@waline/client` `UserList` widget builds its DOM by concatenating server-returned commenter fields directly into `root.innerHTML` with no HTML escaping. The commenter `nick` and `link` are stored and returned verbatim by the server (only the comment body is…

`xss`

### 39. [Hackers Target Critical WP Rocket Flaw Allowing Unauthenticated Remote Code Execution](https://thehackernews.com/2026/12/hackers-target-critical-wp-rocket-flaw.html)
_The Hacker News · Dec 01 · score 0.582 · **CRITICAL 9.5** · CVE-2026-125812_

Threat actors are actively exploiting a newly patched critical security flaw in the WP Rocket caching plugin for WordPress. The vulnerability, tracked as CVE-2026-125812, is rated 9.8 on the CVSS scoring system. It affects all versions of the plugin prior to version 3.24.2, which was released on Nov…

`cve-` `cvss`

### 40. [Nextgen Healthcare Mirth Connect](https://www.cisa.gov/news-events/ics-medical-advisories/icsma-26-335-01)
_CISA Advisories · Dec 01 · score 0.267 · **CRITICAL 9.5** · CVE-2026-128050, CVE-2026-128061, CVE-2026-128062_

View CSAF Summary Successful exploitation of these vulnerabilities could allow an attacker to execute arbitrary scripts, obtain credentials, and impersonate a server, which would result in a man-in-the-middle attack. The following versions of Nextgen Healthcare Mirth Connect are affected: BridgeLink…

`cve-` `cvss`

### 41. [Google and Anthropic AI Found an 18-Year-Old UEFI Flaw That Can Bypass Secure Boot](https://thehackernews.com/2026/12/google-and-anthropic-ai-found-18-year.html)
_The Hacker News · Dec 01 · score 0.219 · **CRITICAL 9.5** · CVE-2026-97631_

AI models at Google and Anthropic independently found a critical flaw in EDK II's network-boot code months before its October disclosure, the two companies said in accounts published last week and on Monday. The 18-year-old bug, tracked as CVE-2026-97631, allows an attacker who can reach a machine o…

`cve-`

### 42. [OFFIS DCMTK (DICOM Toolkit)](https://www.cisa.gov/news-events/ics-medical-advisories/icsma-26-335-02)
_CISA Advisories · Dec 01 · score 0.128 · **CRITICAL 9.5** · CVE-2026-125130, CVE-2026-126500_

View CSAF Summary Successful exploitation of these vulnerabilities could allow an attacker to make unauthorized changes, which would impact the integrity and availability of the product. The following versions of OFFIS DCMTK (DICOM Toolkit) are affected: Toolkit &gt;=3.5.4|&lt;=3.7.0 (CVE-2026-12513…

`cve-` `cvss`

### 43. [ARTEX vulnerability: prompt injection to RCE in an AI pentest agent (GHSA-9fqx-7xv3-gj58) | Endor Labs](https://www.endorlabs.com/learn/aartex-ai-pentest-agent-prompt-injection-rce-ghsa-9fqx-7xv3-gj58)
_Endor Labs · Dec 01 · score 0.107 · **CRITICAL 9.0**_

A web page prompt made ARTEX, an open-source AI pentest agent, run shell commands and read other clients' credentials. Tracked as GHSA-9fqx-7xv3-gj58 and fixed in v0.7.1.

`rce`

### 44. [NATS Server: Denial of service via repeated pre-authentication leafnode INFO messages](https://github.com/advisories/GHSA-3g5q-cfh2-cq67)
_GHSA — go · Dec 01 · score 0.441 · **HIGH 8.6** · CVE-2026-58250_

Affected: github.com/nats-io/nats-server/v2, github.com/nats-io/nats-server/v2. ### Background NATS.io is a high performance open source pub-sub distributed communication technology, built for the cloud, on-premise, IoT and edge computing. The NATS Server supports leafnode connections between server…

`github` `nats` `edge`

### 45. [Symfony: Programmatic Logins Skip the checkPostAuth() Method of User Checkers](https://github.com/advisories/GHSA-8f57-m8wj-x65w)
_GHSA — composer · Dec 01 · score 0.264 · **HIGH** · ×2 reports · CVE-2026-118513, CVE-2026-123746_

Affected: symfony/security-http, symfony/security-http, symfony/security-http, symfony/security-http, symfony/symfony. ### Description `Security::login()` and `UserAuthenticatorInterface::authenticateUser()` log a user in programmatically, for example after a password reset or after an email verific…

`firewall` `cve-`

_also: [GHSA — composer](https://github.com/advisories/GHSA-5w3m-mfwg-9f8r)_

### 46. [blakesmith/ar: Denial of service through negative archive-member size](https://github.com/advisories/GHSA-8r27-mm5g-38ww)
_GHSA — go · Dec 01 · score 0.153 · **HIGH 7.5**_

Affected: github.com/blakesmith/ar. Reader.Next parses the 10-byte decimal size field of an archive member header with strconv.ParseInt without rejecting negative values. A header with a negative size leaves the reader with a negative remaining byte count, causing the subsequent call to Reader.Read …

`github`

### 47. [Go Event Log: Denial of service through unknown event types](https://github.com/advisories/GHSA-q8r2-h7c5-29vp)
_GHSA — go · Dec 01 · score 0.148 · **HIGH**_

Affected: github.com/google/go-eventlog. In github.com/google/go-eventlog/tcg, Event exposes UntrustedType, which returns the raw event type header from the TCG event log without verifying that the event data matches its digest. Callers that dispatch on Event.UntrustedType after ParseAndReplay can b…

`go ` `github`

### 48. [OpenFGA: Request timeouts can cause OpenFGA to grant unauthorized access](https://github.com/advisories/GHSA-637h-v79h-mvqf)
_GHSA — go · Dec 01 · score 0.080 · **HIGH** · CVE-2026-137181_

Affected: github.com/openfga/openfga. In OpenFGA, the Check or BatchCheck APIs, as well as ListObjects or StreamedListObjects with `--listObjects-pipeline-enabled=false`, could return incorrect results. ### Preconditions This applies if all of the following are true: 1. An application uses Check, Ba…

`github`

### 49. [NukeViet CMS: Reflected XSS in news module search via double URL decoding of the q parameter](https://github.com/advisories/GHSA-3q6c-wfxw-7hj6)
_GHSA — composer · Nov 30 · score 0.737 · **CRITICAL 9.3** · ×4 reports · CVE-2026-94567, CVE-2026-94597, CVE-2026-94598_

Affected: nukeviet/nukeviet, nukeviet/nukeviet. ### Impact This is a reflected Cross-Site Scripting (XSS) vulnerability in the search function of the `news` module. It is caused by the search keyword being URL-decoded after it has already been sanitized (CWE-174: Double Decoding of the Same Data). T…

`php` `xss`

_also: [GHSA — composer](https://github.com/advisories/GHSA-p7cw-whjw-crcm), [GHSA — composer](https://github.com/advisories/GHSA-2cvj-x8hg-6wcq), [GHSA — composer](https://github.com/advisories/GHSA-cp55-wmv6-wxpp)_

### 50. [Traefik: ForwardAuth authentication-server connection reuse allows cross-client NTLM/Negotiate impersonation](https://github.com/advisories/GHSA-hrpp-p4fc-wwf8)
_GHSA — go · Nov 30 · score 0.281 · **HIGH**_

Affected: github.com/traefik/traefik/v2, github.com/traefik/traefik/v3. ## Summary There is a high severity authentication vulnerability in Traefik's ForwardAuth middleware when the authentication server uses a connection-bound scheme such as NTLM or SPNEGO/Kerberos "Negotiate" (for example IIS Wind…

`github` `windows` `ntlm` `kerberos` `high severity`

### 51. [TastyIgniter: Password reset code comparison is not constant-time (timing side-channel)](https://github.com/advisories/GHSA-46f8-hgf3-9p6m)
_GHSA — composer · Nov 30 · score 0.245 · **HIGH 7.4** · ×2 reports · CVE-2026-134022, CVE-2026-134023_

Affected: tastyigniter/ti-ext-user. ### Summary The password-reset code verification compares the submitted code to the stored value using PHP's `!=` operator instead of a constant-time comparison function, creating a theoretical timing side-channel on a security-sensitive token comparison. ### Deta…

`php` `token`

_also: [GHSA — composer](https://github.com/advisories/GHSA-w5x6-r6v9-m8mg)_

### 52. [RUSTSEC-2026-0645: Vulnerability in wasmtime](https://rustsec.org/advisories/RUSTSEC-2026-0645.html)
_RustSec · Dec 05 · score 0.406_

Dangling TLS store pointer when unknown async import stub drops a resource

`tls`

### 53. [GL.iNet admits using reverse shells on routers during breach response](https://www.bleepingcomputer.com/news/security/glinet-admits-using-reverse-shells-on-routers-during-breach-response/)
_BleepingComputer · Dec 05 · score 0.400_

GL.iNet has confirmed it initiated reverse-shell connections to customer routers while responding to a November security breach, using an IP address security researchers had previously flagged as suspicious. [...]

`breach`

### 54. [MIOU After Disclosure: 910 Live Malicious Repos, Fake MCP Servers Back at #1, and a 27,170 USDT Clipper Payment](https://www.stepsecurity.io/blog/miou-malicious-mcp-servers-after-disclosure)
_StepSecurity · Dec 05 · score 0.355_

910 GitHub repos still carry MIOU's loader, 621 of them forks of removed repos. Fake MCP servers rank first on Glama and remain listed on LobeHub.

`github`

### 55. [Hackers Exploit 10 Veeam and OpenEMR Vulnerabilities in Active Cyberattacks](https://thehackernews.com/2026/12/hackers-exploit-10-veeam-and-openemr.html)
_The Hacker News · Dec 05 · score 0.232 · CVE-2026-58072_

The Canadian Centre for Cyber Security has warned that two now-patched security flaws impacting the Service Provider Console have come under active exploitation in the wild. The vulnerabilities, which were patched by Veeam in August 2026 in version 9.3.0.35057, are listed below - CVE-2026-58072 (CVS…

`exploit` `in the wild` `cve-` `cvss`

### 56. [Google Chrome to Distrust P-256 CA Keys in March 2027 Amid Growing Cryptography Concerns](https://thehackernews.com/2026/12/google-chrome-to-distrust-p-256-ca-keys.html)
_The Hacker News · Dec 05 · score 0.124_

Google Chrome plans to stop trusting websites whose certificate chains rely on a certificate authority (CA) key that uses ECDSA P-256, one of the most common key types on the web, starting March 15, 2027. From that date, under the plan Google announced yesterday, visitors to an affected site will se…

`certificate` `ca` `chrome`

### 57. [The State of Cybersecurity in the Age of AI](https://thehackernews.com/2026/12/the-state-of-cybersecurity-in-age-of-ai.html)
_The Hacker News · Dec 05 · score 0.103_

Insights and innovations from the companies shaping what comes next Featuring: Cybersecurity is entering a period of rapid change. Cloud environments, interconnected applications, digital assets, and AI systems are expanding the attack surface, while attackers are using more sophisticated methods to…

`exploit`

### 58. [Commercial iPhone Spyware UltraMob Went Undetected on Apple's App Store for Six Months](https://thehackernews.com/2026/12/commercial-iphone-spyware-ultramob-went.html)
_The Hacker News · Dec 05 · score 0.100_

A previously unknown Italian spyware vendor named Robco SpA managed to sneak a spyware app into the Apple App Store, where it managed to stay undetected for six months, according to new findings from Italian digital rights group Osservatorio Nessuno. The spyware, dubbed UltraMob, was available on th…

`apple`

### 59. [filelock: Read-only local account can stall strict lock acquisition on Windows](https://github.com/advisories/GHSA-jcqr-c9r9-vgjh)
_GHSA — pip · Dec 04 · score 1.494 · **MEDIUM 4.7** · ×26 reports · CVE-2026-144334, CVE-2026-144335, CVE-2026-144336_

Affected: filelock. ## Impact On Windows, a local account with read access to a shared strict-lock claims directory can delay a later `StrictSoftFileLock` acquisition beyond its timeout. This requires an aged private record left by an interrupted acquisition. The observed effect was a delayed acquis…

`windows`

_also: [GHSA — pip](https://github.com/advisories/GHSA-5qxg-3g64-7g62), [GHSA — pip](https://github.com/advisories/GHSA-fmp2-7mgr-gp5h), [GHSA — pip](https://github.com/advisories/GHSA-x9cq-qqfm-8972), [GHSA — pip](https://github.com/advisories/GHSA-7mx6-8qvh-pvc4), [GHSA — pip](https://github.com/advisories/GHSA-gqj6-5294-r46r)_

### 60. [DoorDash discloses data breach caused by AI-powered cyberattack](https://www.bleepingcomputer.com/news/security/doordash-discloses-data-breach-caused-by-ai-powered-cyberattack/)
_BleepingComputer · Dec 04 · score 0.452_

DoorDash is notifying users of a data breach after threat actors used automated AI tools to breach the company's systems and steal customer information. [...]

`breach`

### 61. [Woolworths discloses data breach affecting up to 14 million Australians](https://www.bleepingcomputer.com/news/security/woolworths-discloses-data-breach-affecting-14-million-australians/)
_BleepingComputer · Dec 04 · score 0.350_

Woolworths Group, the largest supermarket chain in Australia and New Zealand, said today that attackers accessed a customer database containing the personal information of up to 14 million Australians. [...]

`breach`

### 62. [GitHub Commit History Exposes 80,409 Espionage Commands From Chinese-Speaking Hackers](https://thehackernews.com/2026/12/github-commit-history-exposes-80409.html)
_The Hacker News · Dec 04 · score 0.346_

A recently disclosed intrusion set that was disclosed as using GitHub for command-and-control (C2) has exposed a broader cyber espionage campaign that has been active for a little over two years, an analysis of the GitHub commit history has revealed. Operation ShadowCloud is the moniker assigned to …

`github`

### 63. [Fast, Governed Cloud Response: Wiz Cloud Remediation and Response Is Now Generally Available](https://www.wiz.io/blog/wiz-cloud-remediation-and-response-generally-available)
_Wiz Research · Dec 04 · score 0.311_

Give security teams a fast, governed way to break attack paths, using least-privilege and revertible actions deployed inside their own cloud and orchestrated with Green Agent and Wiz Workflows.

`teams`

### 64. [The First Phase of Post-Quantum Readiness: Inventory | Endor Labs](https://www.endorlabs.com/learn/post-quantum-inventory)
_Endor Labs · Dec 04 · score 0.206_

TLS is where this week's crypto news lands hardest. Which connections to fix first, where TLS is configured, and what to ask each team to get an inventory

`tls`

### 65. [Potato: SSRF protection in /api/web_agent/proxy can be bypassed with a redirect or a backslash in the URL](https://github.com/advisories/GHSA-hh7f-fmp2-c679)
_GHSA — pip · Dec 04 · score 0.177 · **MEDIUM 4.3** · CVE-2026-141557_

Affected: potato-annotation. ### Summary When a task config uses the `web_agent_trace` or `web_agent_recorder` display type, Potato registers a web proxy at `/api/web_agent/proxy/<url>` for logged-in annotators. The proxy is meant to refuse private and loopback addresses, and it does return 403 for …

`ssrf`

### 66. [Checkmarx Named a Leader for the 8th Time in the 2026 Gartner® Magic Quadrant™ for Application Security Testing](https://checkmarx.com/blog/checkmarx-named-leader-8th-time-2026-gartner-magic-quadrant-ast/)
_Checkmarx Zero · Dec 04 · score 0.154_

In the past 12 months, vulnerability submissions rose 76% while the number of fixes shipped each month fell 46%, according to “The Rising Exposure Debt,” The Weather Report, May 2026. Discovery scaled. Remediation did not. Software is now written at machine speed and attacked at machine speed, and s…

`teams`

### 67. [NSA Advises Inventorying Your Cryptography First: Here's How to Start Today](https://snyk.io/blog/nsa-post-quantum-cryptography-inventory-cbom/)
_Snyk · Dec 04 · score 0.146_

Find quantum-vulnerable algorithms in your code and map the cryptography inherited through libraries, runtimes, and container images. The Snyk Labs toolkit helps teams assess exposure and plan fixes.

`container` `teams`

### 68. [New GitHub Apps and OAuth apps require expiring user tokens](https://blog.github.com/changelog/2026-12-04-require-expiring-user-tokens-for-new-github-apps-and-oauth-apps-ga-ga/)
_GitHub Changelog · Dec 04 · score 0.118_

Starting January 5, 2027, newly registered GitHub Apps and OAuth apps support only expiring user access tokens. Tokens issued before then aren't affected. The post New GitHub Apps and OAuth apps require expiring user tokens appeared first on The GitHub Blog .

`github` `oauth`

### 69. [Socket Zero Introduces Automated Remediation PRs](https://socket.dev/blog/automated-remediation-prs?utm_medium=feed)
_Socket Blog · Dec 04 · score 0.113_

Put vulnerability remediation on autopilot with automated security patches and intelligent dependency upgrades across your GitHub repositories.

`github`

### 70. [ARTEX Was Taken Down But 7,596 New Consoles Showed Up Anyway](https://thehackernews.com/2026/12/artex-was-taken-down-but-7596-new.html)
_The Hacker News · Dec 04 · score 0.102_

On October 8, 2026, the developer behind ARTEX pulled the project from GitHub and said it would go closed source. By then, security vendors had already tied the LLM-driven penetration testing framework to state-aligned intrusions. Pulling the code was supposed to slow it down. The opposite happened.…

`go ` `github`

### 71. [Hackers use 820 YouTube videos to spread Roblox-themed malware](https://www.bleepingcomputer.com/news/security/hackers-use-820-youtube-videos-to-spread-roblox-themed-malware/)
_BleepingComputer · Dec 04 · score 0.072_

A campaign targeting Roblox users has promoted malicious Chrome extensions through hundreds of YouTube videos, leading viewers to download extensions that delivered information-stealing malware. [...]

`chrome`

### 72. [GitHub Copilot server-to-server authentication is now generally available](https://blog.github.com/changelog/2026-12-03-github-copilot-server-to-server-authentication-is-now-generally-available/)
_GitHub Changelog · Dec 04 · score 0.064_

Server-to-server authentication for GitHub Copilot is now generally available. Introduced in public preview in October, this capability lets services and agents built with the Copilot SDK use short-l… The post GitHub Copilot server-to-server authentication is now generally available appeared first o…

`github`

### 73. [Repository code coverage view is now in public preview](https://blog.github.com/changelog/2026-12-04-repository-code-coverage-view-is-now-in-public-preview/)
_GitHub Changelog · Dec 04 · score 0.051_

GitHub Code Quality now has a Code coverage view for each repository, in public preview. Code coverage measures the percentage of reported source-code lines that your tests execute. In your repositor… The post Repository code coverage view is now in public preview appeared first on The GitHub Blog .

`github`

### 74. [GitHub Copilot in VS Code, November 2026 releases](https://blog.github.com/changelog/2026-12-04-github-copilot-in-visual-studio-code-november-2026-releases/)
_GitHub Changelog · Dec 04 · score 0.051_

This changelog highlights key updates from VS Code v1.145, v1.146, v1.147, and v1.148, shipped throughout November 2026. The post GitHub Copilot in VS Code, November 2026 releases appeared first on The GitHub Blog .

`github`

### 75. [CodeQL 2.27.5/6 improves precision and updates bundled JDK](https://blog.github.com/changelog/2026-12-04-codeql-2-27-5-6-improves-precision-and-updates-bundled-jdk/)
_GitHub Changelog · Dec 04 · score 0.033_

CodeQL is the static analysis engine behind GitHub code scanning, which finds and remediates security issues in your code. We've recently released CodeQL 2.27.5 and 2.27.6. CodeQL 2.27.5 brings detec… The post CodeQL 2.27.5/6 improves precision and updates bundled JDK appeared first on The GitHub Bl…

`jdk` `github`

### 76. [Google Chrome to block ECDSA P-256 CA certs amid cryptography warnings](https://www.bleepingcomputer.com/news/security/google-chrome-to-block-ecdsa-p-256-ca-certs-amid-cryptography-warnings/)
_BleepingComputer · Dec 04 · score 0.006_

Google has announced that Chrome will stop trusting digital certificates issued by certificate authorities using ECDSA P-256 keys in March 2027, as the company accelerates its transition to post-quantum cryptography. [...]

`certificate` `ca` `chrome`

### 77. [Billing contact email verification is now available](https://blog.github.com/changelog/2026-12-04-billing-contact-emails-need-verification/)
_GitHub Changelog · Dec 04 · score 0.003_

Billing email verification is now available as an additional guardrail for organizations and enterprise accounts. It helps confirm access to billing contact email addresses and gives admins visibilit… The post Billing contact email verification is now available appeared first on The GitHub Blog .

`github`

### 78. [Copilot usage metrics API adds user pull request activity](https://blog.github.com/changelog/2026-12-04-copilot-usage-metrics-api-adds-pull-request-activity-to-user-reports/)
_GitHub Changelog · Dec 04 · score 0.003_

The user-level 1-day and 28-day reports in the Copilot usage metrics API now include pull request activity for enterprises and organizations. Each user row includes a pull_requests object showing how… The post Copilot usage metrics API adds user pull request activity appeared first on The GitHub Blo…

`github`

### 79. [Pull request Overview updates for comments and reviews](https://blog.github.com/changelog/2026-12-03-pull-request-overview-page-improvements-nov-16-30-public-preview/)
_GitHub Changelog · Dec 04 · score 0.003_

You can now update branches, manage the merge queue, and scan comments and reviews more easily on the pull request Overview page. The post Pull request Overview updates for comments and reviews appeared first on The GitHub Blog .

`github`

### 80. [CVE-2026-85259: Gemini CLI Triage Flaw Lets Issue Authors Run Code in GitHub Actions](https://www.stepsecurity.io/blog/cve-2026-85259-gemini-cli-triage-flaw-lets-issue-authors-run-code-in-github-actions)
_StepSecurity · Dec 03 · score 0.514 · CVE-2026-85259_

This CVSS 10.0 vulnerability affects legacy Gemini issue-triage workflows. Learn how untrusted issue content reaches a runner, why checkout credentials matter, and what to change in your repositories.

`github` `github actions` `runner` `cve-` `cvss`
