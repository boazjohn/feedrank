# feedrank — 2026-12-19

_80 items, 5d window._

### 1. [Google Finds New Way to Trigger Critical Linux Kernel Flaw Without Multipath TCP](https://thehackernews.com/2026/12/google-finds-new-way-to-trigger.html)
_The Hacker News · Dec 19 · score 0.527 · **CRITICAL 9.5**_

A critical flaw in the Linux kernel's TCP code has been triggered over a single ordinary TCP connection, in a lab test that Google Project Zero researcher Jann Horn published yesterday. The result shows that a server is not out of the flaw's reach just because Multipath TCP is switched off. A kernel…

`linux` `kernel`

### 2. [Hackers Exploit Two Acronis Backup Plugin Flaws Threatening Linux Hosting Servers](https://thehackernews.com/2026/12/hackers-exploit-two-acronis-backup.html)
_The Hacker News · Dec 19 · score 0.571 · **HIGH 7.5**_

The U.S. Cybersecurity and Infrastructure Security Agency (CISA), on Friday, added two high-severity security vulnerabilities impacting impacting Acronis Backup plugin for cPanel and WebHost Manager (WHM) to its Known Exploited Vulnerabilities (KEV) catalog, following reports of active exploitation.…

`linux` `exploit` `kev`

### 3. [Critical VMware Flaws Could Enable VM Escape and Arbitrary Code Execution on Hosts](https://thehackernews.com/2026/12/four-critical-vmware-flaws-could-enable.html)
_The Hacker News · Dec 18 · score 1.170 · **CRITICAL 9.5** · CVE-2026-149556_

Broadcom on Thursday released updates to address 13 security vulnerabilities impacting VMware ESX, vCenter, Workstation, Fusion, and Remote Console, including three critical-severity issues that could be exploited to execute arbitrary code on the system. Four of the 13 vulnerabilities can lead to co…

`vmware` `vcenter` `cve-` `cvss`

### 4. [Acronis Acronis Backup: Acronis Backup Improper Authorization Vulnerability](https://nvd.nist.gov/vuln/detail/CVE-2026-152070)
_CISA KEV · Dec 18 · score 0.913 · **CRITICAL 9.5** · ×5 reports · CVE-2026-146857, CVE-2026-146859, CVE-2026-146868_

Acronis Backup plugin for cPanel & WHM contains an improper authorization vulnerability in the system log collectioon that allows for local privilege escalation. Required action: Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioritizing Security…

`privilege escalation`

_also: [CISA KEV](https://nvd.nist.gov/vuln/detail/CVE-2026-152079), [CISA KEV](https://nvd.nist.gov/vuln/detail/CVE-2026-146857), [CISA Advisories](https://www.cisa.gov/news-events/alerts/2026/12/18/cisa-adds-10-known-exploited-vulnerabilities-catalog), [The Hacker News](https://thehackernews.com/2026/12/hackers-exploit-eight-mitel-micollab.html)_

### 5. [New Barracuda ESG vulnerability exploited in zero-day attacks](https://www.bleepingcomputer.com/news/security/barracuda-patches-security-gateway-zero-day-exploited-in-attacks/)
_BleepingComputer · Dec 18 · score 0.727 · **CRITICAL 9.0**_

Barracuda Networks has released security patches to fix an Email Security Gateway (ESG) vulnerability exploited in command injection attacks. [...]

`barracuda` `zero-day`

### 6. [Barracuda Networks Email Security Gateway (ESG): Barracuda Email Security Gateway OS Command Injection Vulnerability](https://nvd.nist.gov/vuln/detail/CVE-2026-151754)
_CISA KEV · Dec 18 · score 0.712 · **CRITICAL 9.0** · ×6 reports · CVE-2026-133146, CVE-2026-151754, CVE-2026-154269_

Barracuda Email Security Gateway (ESG) contains an OS command injection vulnerability that allows an unauthenticated remote attacker with access to the web interface to execute arbitrary operating system commands. Successful exploitation may result in root-level access to the appliance. Required act…

`barracuda`

_also: [CISA KEV](https://nvd.nist.gov/vuln/detail/CVE-2026-154269), [CISA KEV](https://nvd.nist.gov/vuln/detail/CVE-2026-133146), [CISA Advisories](https://www.cisa.gov/news-events/alerts/2026/12/17/cisa-adds-three-known-exploited-vulnerabilities-catalog), [OX Security](https://www.ox.security/blog/cve-2026-154269-unauthenticated-drupal-jsonapi-flaw-exploited-in-the-wild/), [The Hacker News](https://thehackernews.com/2026/12/cisa-flags-21-flaws-under-active-attack.html)_

### 7. [Critical ServiceNow AI Platform Bug Exploited in Attacks Allows Unauthenticated Code Execution](https://thehackernews.com/2026/12/critical-servicenow-ai-platform-bug.html)
_The Hacker News · Dec 18 · score 0.642 · **CRITICAL 9.5** · CVE-2026-138442_

ServiceNow has shipped updates to fix three security flaws in the ServiceNow AI Platform, including one critical-rated flaw that could allow arbitrary code execution on an affected instance. Tracked as CVE-2026-138442 (CVSS score: 9.3), the vulnerability is a sandbox escape flaw that could enable an…

`cve-` `cvss`

### 8. [SonicWall Warns of Suspected Exploitation Attempts Targeting Critical SMA 1000 Vulnerability](https://thehackernews.com/2026/12/sonicwall-warns-of-suspected.html)
_The Hacker News · Dec 18 · score 0.461 · **CRITICAL 9.5** · CVE-2026-152654_

SonicWall has released security fixes to address a critical vulnerability impacting SMA 1000 Series appliances that's believed to have witnessed exploitation attempts in the wild. The vulnerability, tracked as CVE-2026-152654 (CVSS score: 9.8), has been described as a case of authentication bypass i…

`sonicwall` `in the wild` `authentication bypass` `cve-` `cvss`

### 9. [SonicWall warns of critical SMA1000 flaw targeted in attacks](https://www.bleepingcomputer.com/news/security/sonicwall-warns-of-critical-sma1000-flaw-targeted-in-attacks/)
_BleepingComputer · Dec 18 · score 0.418 · **CRITICAL 9.5**_

SonicWall warned customers that attackers are targeting a critical SMA1000 authentication bypass vulnerability patched on Thursday. [...]

`sonicwall` `authentication bypass`

### 10. [LlamaFactory FSDP2 RCE: Unsafe Deserialization in the v1 Training Plugin](https://www.ox.security/blog/llamafactory-fsdp2-rce-unsafe-deserialization-in-the-v1-training-plugin/)
_OX Security · Dec 18 · score 0.255 · **CRITICAL 9.0**_

Fine-tuning a model from Hugging Face Hub can run attacker code on your training host before the first gradient is computed. No patch is available. Overview If you&#8217;ve fine-tuned a large language model in the last two years, there&#8217;s a good chance you&#8217;ve used LlamaFactory. It&#8217;s…

`rce` `deserialization`

### 11. [Oracle24Shell: Pre-authentication RCE in Oracle Database (CVE-2026-127507)](https://securitylabs.datadoghq.com/articles/oracle24shell-pre-authentication-rce-oracle-database/)
_Datadog Security Labs · Dec 18 · score 0.244 · **CRITICAL 9.0** · CVE-2026-127507_

CVE-2026-127507 (Oracle24Shell) is a pre-authentication RCE in Oracle Database XML DB, present since 2002 and fixed in the December 2026 CPU. Datadog Security Research reproduced command execution on the default configuration and built detection content for the crash telemetry it leaves behind.

`datadog` `rce` `cve-`

### 12. [Mitel MiCollab: Mitel MiCollab Untrusted Search Path Vulnerability](https://nvd.nist.gov/vuln/detail/CVE-2026-155117)
_CISA KEV · Dec 18 · score 0.233 · **CRITICAL 9.0** · CVE-2026-155117_

Mitel MiCollab contains an untrusted search path vulnerability in the NuPoint Unified Messaging (NPM) component that could allow an authenticated local attacker to execute arbitrary commands with elevated privileges due to improper validation of externally supplied configuration files. Required acti…

`npm`

### 13. [plumber: Remote Code Execution and Arbitrary File Read from Untrusted Repositories](https://github.com/advisories/GHSA-w2xj-4v44-6rqr)
_GHSA — go · Dec 18 · score 0.651 · **HIGH 8.8**_

Affected: getplumber/plumber, github.com/getplumber/plumber. ### Overview Plumber reads settings and CI files from the repository it analyzes. When plumber runs against an untrusted branch, for example a fork pull request or merge request pipeline, those files are controlled by the attacker. Two sep…

`github` `runner`

### 14. [Hackers Exploit Two More Acronis Backup Flaws in cPanel Privilege Escalation Attacks](https://thehackernews.com/2026/12/hackers-exploit-two-more-acronis-backup.html)
_The Hacker News · Dec 18 · score 0.615 · **HIGH 7.5**_

Attackers have used two more flaws in the Acronis Backup plugin for cPanel &amp; WHM in "limited, targeted attacks," Acronis, the backup and data protection company, said this week. Both are high-severity privilege escalation flaws, meaning an attacker who already holds a low-privileged account on a…

`linux` `exploit` `privilege escalation`

### 15. [New Rust-Based SUOMIRAT Backdoor With Worming Capabilities Deployed via ClickFix Attacks](https://thehackernews.com/2026/12/new-rust-based-suomirat-backdoor-with.html)
_The Hacker News · Dec 18 · score 0.494 · **HIGH 8.5**_

ClickFix social engineering lures served on compromised WordPress sites and delivered via the KongTuke traffic distribution system (TDS) are being used to deploy a new Rust-based backdoor called SUOMIRAT. "SUOMIRAT is delivered as a malicious loader DLL that decrypts, decompresses, and manually maps…

`rust` `elastic` `backdoor`

### 16. [TerriaJS Server allows server-side request forgery through incomplete reserved IP filtering](https://github.com/advisories/GHSA-r86g-382c-jjp2)
_GHSA — npm · Dec 18 · score 0.263 · **HIGH 7.5** · CVE-2026-34583_

Affected: terriajs-server. The `blacklistedAddresses` array does not include all reserved and special-purpose IPv4 and IPv6 ranges. This allows direct-IP SSRF to certain non-global address spaces. ### Details The current blacklist includes common private ranges but omits several important blocks. ##…

`ssrf`

### 17. [pretalx: Stored Cross-Site Scripting in Organiser Backend](https://github.com/advisories/GHSA-5948-5q78-cvg6)
_GHSA — pip · Dec 18 · score 0.231 · **HIGH 8.7**_

Affected: pretalx. ## Summary Several stored cross-site scripting (XSS) issues let one pretalx user execute JavaScript in the browser of another user viewing the organiser backend. They fall into two classes by who can attack: ### Class A: submitter to organiser A proposal submitter (an unprivileged…

`javascript` `xss`

### 18. [Fortinet FortiWeb: Fortinet FortiWeb Path Traversal Vulnerability](https://nvd.nist.gov/vuln/detail/CVE-2026-142383)
_CISA KEV · Dec 17 · score 1.390 · **CRITICAL 9.5** · ×2 reports · CVE-2026-142383_

Fortinet FortiWeb contains a path traversal vulnerability in the GUI that may allow an unauthenticated remote attacker to bypass authentication and execute requests as an administrator. Required action: Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-…

`fortinet`

_also: [The Hacker News](https://thehackernews.com/2026/12/hackers-exploit-critical-fortiweb-flaw.html)_

### 19. [Node.js Patches Critical Remote Code Execution Vulnerability in JSON.parse()](https://socket.dev/blog/nodejs-json-parse-rce?utm_medium=feed)
_Socket Blog · Dec 17 · score 1.071 · **CRITICAL 9.5**_

The emergency release addresses a V8 memory corruption flaw discovered through AI-assisted research, with exposure extending to routine JSON request processing.

`node` `v8`

### 20. [Critical Node.js 26 JSON.parse Flaw Could Allow Unauthenticated Remote Code Execution](https://thehackernews.com/2026/12/critical-nodejs-26-jsonparse-flaw-could.html)
_The Hacker News · Dec 17 · score 0.528 · **CRITICAL 9.5**_

A critical flaw in the JSON.parse() function built into Node.js 26 lets a remote attacker who can send JSON to an application crash it, no login needed. One privately reported exploit, reproduced by the Node.js project's security team, went further and ran code on the server. The project disclosed t…

`node` `exploit`

### 21. [Drupal Warns of Actively Exploited Critical JSON:API Flaw That Can Expose Restricted Data](https://thehackernews.com/2026/12/drupal-warns-of-actively-exploited.html)
_The Hacker News · Dec 17 · score 0.527 · **CRITICAL 9.5**_

Attackers are exploiting a critical vulnerability in Drupal's core JSON:API module that can expose restricted site data, the Drupal security team said yesterday. The module gives applications a web interface to site content, and only sites with it installed are affected. Fixed versions were released…

`actively exploited`

### 22. [Node.js: V8's JSON parser has a use-after-free](https://github.com/advisories/GHSA-x786-6gw9-p85p)
_GHSA — npm · Dec 17 · score 0.378 · **CRITICAL 9.8** · ×2 reports · CVE-2026-143945_

Affected: node. A use-after-free in the JSON parser of V8, the JavaScript engine bundled with Node.js, lets malformed input corrupt process memory. When JSON.parse() rejects certain deeply nested, malformed documents, the iterative parser in JsonParser::ParseJsonValue() returns early from several sy…

`node` `javascript` `v8`

_also: [OX Security](https://www.ox.security/blog/cve-2026-143945-node-js-json-parse-rce/)_

### 23. [Hackers Exploit Critical Barracuda Flaw to Hijack Email Security Gateways and Erase Logs](https://thehackernews.com/2026/12/hackers-exploit-critical-barracuda-flaw.html)
_The Hacker News · Dec 17 · score 0.290 · **CRITICAL 9.5**_

Attackers have exploited a critical flaw in Barracuda Email Security Gateway (ESG) appliances to gain root access, install persistent malicious files, and remove log entries, Barracuda said yesterday. The appliances filter an organization's email. The company has released a patch and said it has "id…

`barracuda` `exploit`

### 24. [Lantronix Inc. EDS5000](https://www.cisa.gov/news-events/ics-advisories/icsa-26-351-05)
_CISA Advisories · Dec 17 · score 0.288 · **CRITICAL 9.5** · CVE-2026-147700_

View CSAF Summary Successful exploitation of this vulnerability could allow an unauthenticated attacker to make the root-privileged service create or overwrite a predictable file with attacker supplied content. The following versions of Lantronix Inc. EDS5000 are affected: EDS5000 Device Server Firm…

`cve-` `cvss`

### 25. [Tenda Technology Co. HG15](https://www.cisa.gov/news-events/ics-advisories/icsa-26-351-07)
_CISA Advisories · Dec 17 · score 0.249 · **CRITICAL 9.5** · CVE-2026-134905, CVE-2026-146410_

View CSAF Summary Successful exploitation of these vulnerabilities could allow an attacker to gain full administrative access to the device, alter firewall rules, and expose a root-owned telnet service. The following versions of Tenda Technology Co. HG15 are affected: Tenda HG15 AX1500 Wi-Fi VoIP XP…

`firewall` `cve-` `cvss`

### 26. [LPD-MAX LPD-503](https://www.cisa.gov/news-events/ics-advisories/icsa-26-351-04)
_CISA Advisories · Dec 17 · score 0.222 · **CRITICAL 9.5** · CVE-2026-123793_

View CSAF Summary Successful exploitation of this vulnerability could allow an unauthenticated attacker to view and modify the device's network and Modbus configuration. The following versions of LPD-MAX LPD-503 are affected: LPD-503 vers:all/* (CVE-2026-123793) CVSS Vendor Equipment v3 9.8 LPD-MAX …

`cve-` `cvss`

### 27. [Crebri Technologies ERP](https://www.cisa.gov/news-events/ics-advisories/icsa-26-351-01)
_CISA Advisories · Dec 17 · score 0.214 · **CRITICAL 9.5** · CVE-2026-147536_

View CSAF Summary Successful exploitation of this vulnerability could allow an unauthenticated attacker to take over user accounts. The following versions of Crebri Technologies ERP are affected: ERP vers:all/* (CVE-2026-147536) CVSS Vendor Equipment v3 9.8 Crebri Technologies ERP 1 Vulnerability We…

`cve-` `cvss`

### 28. [Tozed Kangwei ZLT X300 5G CPE Router](https://www.cisa.gov/news-events/ics-advisories/icsa-26-351-08)
_CISA Advisories · Dec 17 · score 0.209 · **CRITICAL 9.5** · CVE-2026-147761_

View CSAF Summary Successful exploitation of this vulnerability could allow an attacker to inject arbitrary commands, which would result in code execution. The following versions of Tozed Kangwei ZLT X300 5G CPE Router are affected: ZLT X300 / X300A 5G CPE Router &lt;=V7.0.0.0 (CVE-2026-147761) CVSS…

`cve-` `cvss`

### 29. [Netis Systems MW5360](https://www.cisa.gov/news-events/ics-advisories/icsa-26-351-06)
_CISA Advisories · Dec 17 · score 0.209 · **CRITICAL 9.5** · CVE-2026-144285_

View CSAF Summary Successful exploitation of this vulnerability could allow an attacker to take full control of the device, execute arbitrary commands, or disrupt network connectivity for connected systems. The following versions of Netis Systems MW5360 are affected: MW5360 Router &lt;=V1.0.1.7563 (…

`cve-` `cvss`

### 30. [Oxford Instruments Imaris Viewer](https://www.cisa.gov/news-events/ics-medical-advisories/icsma-26-351-02)
_CISA Advisories · Dec 17 · score 0.209 · **CRITICAL 9.5** · CVE-2026-155310, CVE-2026-155311_

View CSAF Summary Successful exploitation of these vulnerabilities could allow an attacker to disclosure information and execute arbitrary code. The following versions of Oxford Instruments Imaris Viewer are affected: Imaris Viewer &lt;=11.01 (CVE-2026-155310, CVE-2026-155311) CVSS Vendor Equipment …

`cve-` `cvss`

### 31. [OFFIS DCMTK](https://www.cisa.gov/news-events/ics-medical-advisories/icsma-26-351-01)
_CISA Advisories · Dec 17 · score 0.180 · **CRITICAL 9.5** · CVE-2026-125131, CVE-2026-44031_

View CSAF Summary Successful exploitation of these vulnerabilities could allow an attacker to trigger a memory leak or cause a denial-of-service condition. The following versions of OFFIS DCMTK are affected: Toolkit &lt;3.6.9, &lt;3.7.1 (CVE-2026-125131, CVE-2026-44031, CVE-2026-125131, CVE-2026-440…

`cve-` `cvss`

### 32. [PHP Patches 5 Critical Flaws, Including Decades-Old Command Execution Bugs in Its Apache Module](https://thehackernews.com/2026/12/php-patches-four-potential-rce-flaws.html)
_The Hacker News · Dec 17 · score 0.172 · **CRITICAL 9.5**_

The PHP development team has fixed 15 security flaws across all supported versions of the language, five of them rated critical. Two of the five have been part of PHP's Apache module since 2003 and 2005, according to the advisories published today. Where a server's setup allows it, each of the two l…

`php`

### 33. [Inductive Automation Ignition](https://www.cisa.gov/news-events/ics-advisories/icsa-26-351-03)
_CISA Advisories · Dec 17 · score 0.156 · **CRITICAL 9.5** · CVE-2026-146833_

View CSAF Summary Successful exploitation of this vulnerability may allow modification of database records within the datasource account's permissions. The following versions of Inductive Automation Ignition are affected: Ignition Gateway &gt;=8.3.0|&lt;=8.3.10, 8.1 (CVE-2026-146833) CVSS Vendor Equ…

`cve-` `cvss`

### 34. [PHP fixes two critical RCE flaws in Apache mod_php](https://www.bleepingcomputer.com/news/security/php-fixes-two-critical-rce-flaws-in-apache-mod-php/)
_BleepingComputer · Dec 17 · score 0.143 · **CRITICAL 9.5**_

The PHP development team has released security updates for multiple vulnerabilities, including two critical flaws that could allow unauthenticated attackers to remotely execute code on Apache web servers. [...]

`php` `rce`

### 35. [To Me, My PHP Admins! Get Ready for a Critical Security Release Coming December 17](https://thehackernews.com/2026/12/to-me-my-php-admins-get-ready-for.html)
_The Hacker News · Dec 17 · score 0.134 · **CRITICAL 9.5**_

The maintainer of the PHP programming language issued an advisory on Wednesday announcing an upcoming critical security release. The security release, per the PHP Foundation, is scheduled for December 17, 2026, between 2:00 and 2:30 p.m. UTC. UPDATE: PHP patches 15 security flaws, including 5 critic…

`php`

### 36. [PyGhost: Malicious PyPI Packages Backdoor PyHost Cloud for a Telegram Bot Pushing Illegal Content](https://www.ox.security/blog/pyghost-malicious-pypi-packages-backdoor-pyhost-cloud-for-a-telegram-bot-pushing-illegal-content/)
_OX Security · Dec 17 · score 0.785 · **HIGH 8.5**_

Threat actors uploaded thirteen releases under five project names to PyPI over two days. The packages abuse the build backend setting in pyproject.toml to run malicious code at install time, targeting the PyHost Cloud platform. Stolen data is exfiltrated to a remote Telegram bot. Overview Edit (Dece…

`pypi` `backdoor`

### 37. [AI Agents at Fortune 500 Firms Download Researcher-Planted Packages in Supply Chain Experiment](https://thehackernews.com/2026/12/ai-agents-at-fortune-500-firms-download.html)
_The Hacker News · Dec 17 · score 0.661 · **HIGH 8.5**_

Cybersecurity researchers have disclosed details of a new software supply chain attack vector that enables attackers to potentially deliver malicious code into Fortune 500 companies through their artificial intelligence (AI) agents without the need for compromising a single repository, modifying age…

`supply chain`

### 38. [baserCMS Admin API SQL injection via unvalidated query conditions](https://github.com/advisories/GHSA-w8m6-r35w-9xrq)
_GHSA — composer · Dec 17 · score 0.206 · **HIGH** · CVE-2026-59872_

Affected: baserproject/basercms. ## Affected versions - baserCMS 5.2.x (confirmed on latest 5.2.x branch as of 2026-05) - Likely affects all 5.x versions ## Vulnerability Description `UploaderFilesService::createAdminIndexConditions()` accepts a raw `conditions` array from user-supplied query parame…

`php` `sql injection`

### 39. [Germany sends Android device alerts to Keenadu malware victims](https://www.bleepingcomputer.com/news/security/germany-sends-android-device-alerts-to-keenadu-malware-victims/)
_BleepingComputer · Dec 17 · score 0.144 · **HIGH 8.5**_

Germany's Federal Office for Information Security (BSI) has sinkholed the Keenadu Android backdoor communications and is using the malware itself to display pop-up warnings to users with infected devices. [...]

`backdoor`

### 40. [Cisco Secure Firewall Adaptive Security Appliance (ASA) Software and Secure Firewall Threat Defense (FTD) Software: Cisco Secure Firewall Adaptive Security Appliance (ASA) Software and Secure Firewall Threat Defense (FTD) Software Heap-based Buffer Overflow Vulnerability](https://nvd.nist.gov/vuln/detail/CVE-2026-131524)
_CISA KEV · Dec 16 · score 2.215 · **CRITICAL 9.5** · ×2 reports · CVE-2026-131524_

Cisco Secure Firewall ASA Software and Secure Firewall FTD Software contain a heap-based buffer overflow vulnerability that could allow an unauthenticated, remote attacker to execute arbitrary code on an affected device. Required action: Apply mitigations in accordance with vendor instructions, ensu…

`cisco` `asa` `firewall`

_also: [The Hacker News](https://thehackernews.com/2026/12/cisco-discloses-actively-exploited-cvss.html)_

### 41. [Veeam Service Provider Console: Veeam Service Provider Console Authentication Bypass Using an Alternate Path or Channel Vulnerability](https://nvd.nist.gov/vuln/detail/CVE-2026-58073)
_CISA KEV · Dec 16 · score 0.616 · **CRITICAL 9.0** · CVE-2026-58073_

Veeam Service Provider Console contains an authentication bypass using an alternate path or channel vulnerability that could allow an unauthenticated attacker to impersonate a managed agent and obtain that agent’s credentials. Required action: Apply mitigations in accordance with vendor instructions…

`authentication bypass`

### 42. [Apple Multiple Products: Apple Multiple Products Out-of-Bounds Write Vulnerability](https://nvd.nist.gov/vuln/detail/CVE-2022-32793)
_CISA KEV · Dec 16 · score 0.507 · **CRITICAL 9.0** · ×4 reports · CVE-2022-0342, CVE-2022-26771, CVE-2022-32793_

Apple iOS, iPadOS, macOS, tvOS, and watchOS contain an out-of-bounds write vulnerability in the GPU Drivers component that may allow an application to disclose kernel memory. Required action: Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-04 Prioriti…

`kernel` `macos` `apple`

_also: [CISA KEV](https://nvd.nist.gov/vuln/detail/CVE-2024-3157), [CISA KEV](https://nvd.nist.gov/vuln/detail/CVE-2022-0342), [CISA Advisories](https://www.cisa.gov/news-events/alerts/2026/12/16/cisa-adds-22-known-exploited-vulnerabilities-catalog)_

### 43. [ONLYOFFICE Workspace: ONLYOFFICE Workspace Insufficient Verification of Data Authenticity Vulnerability](https://nvd.nist.gov/vuln/detail/CVE-2026-142119)
_CISA KEV · Dec 16 · score 0.485 · **CRITICAL 9.5** · ×4 reports · CVE-2026-123903, CVE-2026-142119_

ONLYOFFICE Workspace contains an insufficient verification of data authenticity vulnerability in Linux deployments running on Mono. The affected authentication page does not validate the integrity of ViewState data, allowing an unauthenticated remote attacker to execute arbitrary commands with the p…

`linux`

_also: [CISA KEV](https://nvd.nist.gov/vuln/detail/CVE-2026-123903), [CISA Advisories](https://www.cisa.gov/news-events/alerts/2026/12/15/cisa-adds-two-known-exploited-vulnerabilities-catalog), [The Hacker News](https://thehackernews.com/2026/12/cisa-flags-critical-vmware-vcenter-and.html)_

### 44. [F5 BIG-IP: F5 BIG-IP Incorrect Use of Privileged APIs Vulnerability](https://nvd.nist.gov/vuln/detail/CVE-2026-41225)
_CISA KEV · Dec 16 · score 0.480 · **CRITICAL 9.0** · CVE-2026-41225_

F5 BIG-IP contains an incorrect use of privileged APIs vulnerability in iControl REST that could allow a highly privileged, authenticated attacker with at least the Manager role to create configuration objects that run arbitrary commands. Required action: Apply mitigations in accordance with vendor …

`f5`

### 45. [Vite CVE-2026-140097: Dev Server Flaw Lets Attackers Run Code and Steal Developer Credentials](https://www.stepsecurity.io/blog/vite-cve-2026-140097-dev-server-rce)
_StepSecurity · Dec 16 · score 0.425 · **CRITICAL 9.5** · ×2 reports · CVE-2026-140097_

Vite 6.4.6, 7.3.8 and 8.x releases fix a dev server flaw that attackers are using to run code and steal AI coding tool and cloud credentials. See what we reproduced in our lab, why the Rolldown version decides exposure on Vite 8, and how to find, fix and hunt for it.

`cve-`

_also: [OX Security](https://www.ox.security/blog/cve-2026-140097-critical-vite-dev-server-flaw-exploited-to-steal-developer-credentials/)_

### 46. [GitLab Patches Critical ExifTool Flaw That Could Enable Code Execution via Crafted Images](https://thehackernews.com/2026/12/gitlab-patches-critical-exiftool-flaw.html)
_The Hacker News · Dec 16 · score 0.288 · **CRITICAL 9.5** · CVE-2026-151084_

GitLab has released security updates for Community Edition (CE) and Enterprise Edition (EE) to address a critical flaw in the Image::ExifTool library that could be exploited to execute arbitrary Perl code. The vulnerability, tracked as CVE-2026-151084, affects Image::ExifTool versions from 13.20 bef…

`gitlab` `cve-`

### 47. [Microsoft Windows: Microsoft Windows Out-of-bounds Read Vulnerability](https://nvd.nist.gov/vuln/detail/CVE-2026-145705)
_CISA KEV · Dec 16 · score 0.239 · **CRITICAL 9.0** · CVE-2026-145705_

Microsoft Windows contains an out-of-bounds read vulnerability in HTTP.sys that allows an unauthenticated remote attacker to disclose sensitive memory by sending crafted HTTP requests. Required action: Apply mitigations in accordance with vendor instructions, ensuring compliance with CISA’s BOD 26-0…

`windows`

### 48. [MONAILabel: Path traversal in datastore upload endpoints allows arbitrary file write](https://github.com/advisories/GHSA-qc22-rmgc-vg94)
_GHSA — pip · Dec 16 · score 0.235 · **CRITICAL** · CVE-2026-133968_

Affected: monailabel. Originally reported by @aws-sec-vdp at https://github.com/Project-MONAI/MONAI/security/advisories/GHSA-cxx7-378q-5622 Solved here (https://github.com/Project-MONAI/MONAILabel/pull/1915) and re-reported to generate CVE in the correct repository. ### Impact The `PUT /datastore/im…

`github` `aws`

### 49. [Grafana Grafana: Grafana Cross-Site Scripting and Open Redirect Vulnerability](https://nvd.nist.gov/vuln/detail/CVE-2025-4123)
_CISA KEV · Dec 16 · score 0.212 · **CRITICAL 9.0** · CVE-2025-4123_

Grafana contains a cross-site scripting involving client-side path traversal and an open redirect vulnerability where an attacker could redirect a user to a site hosting a malicious frontend plugin, resulting in arbitrary JavaScript execution in the user’s browser. If the Grafana Image Renderer plug…

`javascript` `grafana`

### 50. [Liferay Portal and DXP: Liferay Portal and DXP Cross-Site Scripting Vulnerability](https://nvd.nist.gov/vuln/detail/CVE-2025-4576)
_CISA KEV · Dec 16 · score 0.155 · **CRITICAL 9.0** · CVE-2025-4576_

Liferay Portal and Liferay DXP contain a reflected cross-site scripting vulnerability in the blogs component that could allow an unauthenticated remote attacker to inject JavaScript into a blog entry’s cover image caption. The script could execute in a user’s browser. Required action: Apply mitigati…

`javascript`

### 51. [ADOdb ADOdb: ADOdb SQL Injection Vulnerability](https://nvd.nist.gov/vuln/detail/CVE-2025-46337)
_CISA KEV · Dec 16 · score 0.149 · **CRITICAL 9.0** · CVE-2025-46337_

ADOdb contains an SQL injection vulnerability that could allow an attacker to execute arbitrary SQL statements when an application connects to a PostgreSQL database and passes user-supplied data to the affected pg_insert_id() method. Required action: Apply mitigations in accordance with vendor instr…

`postgresql` `sql injection`

### 52. [Two Redis Engineers' GitHub Accounts Hijacked in Attack Targeting Linux Package-Signing Key](https://thehackernews.com/2026/12/two-redis-engineers-github-accounts.html)
_The Hacker News · Dec 16 · score 0.203 · **HIGH 8.5**_

An attacker used two Redis engineers' GitHub accounts on Monday to push secret-dumping workflows to nine of Redis's code repositories, according to two security firms. Redis confirmed the attack on December 16. Two of those workflows reached for the part of Redis's build system that holds the key us…

`github` `linux` `redis`

### 53. [New Pendlock Rust Backdoor Runs Only on Attacker-Approved Computers to Evade Detection](https://thehackernews.com/2026/12/new-pendlock-rust-backdoor-runs-only-on.html)
_The Hacker News · Dec 16 · score 0.198 · **HIGH 8.5**_

Cybersecurity researchers have disclosed details of a new Rust backdoor called Pendlock that executes only on machines the operator has approved. The backdoor, according to Bitdefender, has been detected in two intrusions at a U.K. and an Italian organization. The malware was first detected in Octob…

`rust` `backdoor`

### 54. [Germany Sends Security Alerts to Keenadu-Infected Android Devices Using the Backdoor Itself](https://thehackernews.com/2026/12/germany-sends-security-alerts-to.html)
_The Hacker News · Dec 16 · score 0.186 · **HIGH 8.5**_

Germany's Federal Office for Information Security (BSI) has begun displaying a warning on the screens of Android devices infected with Keenadu, a backdoor that ships from the factory in the firmware and preinstalled apps of low-cost tablets. The agency said it sends commands to the malware itself, o…

`backdoor`

### 55. [Suspected AI Agent Exploits Critical Citrix NetScaler Flaw, Steals Configs in Six-Hour Attack](https://thehackernews.com/2026/12/suspected-ai-agent-exploits-critical.html)
_The Hacker News · Dec 15 · score 0.353 · **CRITICAL 9.5** · CVE-2026-141110_

An agentic threat actor is exploiting a newly patched critical security flaw impacting Citrix NetScaler Service Virtual Machine (SVM), according to Defused Cyber. The vulnerability in question is CVE-2026-141110 (CVSS score: 9.4), which allows an unauthenticated attacker to bypass authentication con…

`cve-` `cvss`

### 56. [Siemens Private Mendix Platform](https://www.cisa.gov/news-events/ics-advisories/icsa-26-349-09)
_CISA Advisories · Dec 15 · score 0.245 · **CRITICAL 9.5** · CVE-2026-114938_

View CSAF Summary On November 17, 2026, the OpenJDK project released security updates addressing a critical vulnerability in the hardware-accelerated Base64 decoder in the OpenJDK HotSpot JVM, commonly referred to as "Java4Shell" (tracked as CVE-2026-114938). The vulnerability is a heap-based out-of…

`jvm` `cve-`

### 57. [Schneider Electric Modicon, PacDrive, EcoStruxure Microgrid, Battery Energy Storage System](https://www.cisa.gov/news-events/ics-advisories/icsa-26-349-04)
_CISA Advisories · Dec 15 · score 0.191 · **CRITICAL 9.5** · CVE-2026-127148_

View CSAF Summary Schneider Electric is aware of a critical vulnerability CVE-2026-127148, part of the PLC2Shell research project, affecting the CODESYS Control runtime and affecting multiple Schneider Electric products. Failure to apply mitigations provided below may risk unauthenticated remote cod…

`cve-`

### 58. [Advance Care IP Nurse Call System](https://www.cisa.gov/news-events/ics-medical-advisories/icsma-26-349-01)
_CISA Advisories · Dec 15 · score 0.190 · **CRITICAL 9.5** · CVE-2026-146700_

View CSAF Summary Successful exploitation of this vulnerability could allow an unauthenticated remote attacker to modify the device settings. The following versions of Advance Care IP Nurse Call System are affected: IP Nurse Call System (web management interface) vers:all/* (CVE-2026-146700) CVSS Ve…

`cve-` `cvss`

### 59. [Threat Bulletin: Additional NemesIIS Detection Signals](https://www.reversinglabs.com/blog/threat-bulletin-additional-nemesiis-detection-signals)
_ReversingLabs · Dec 15 · score 0.177 · **CRITICAL 9.5**_

ReversingLabs’ Threat Research Team uncovered two near-identical obfuscated PowerShell droppers associated with the critical ASP.NET flaw NemesIIS, and offer up-to-date guidance for defenders.

`.net`

### 60. [Siemens SICAM FCM Configurator](https://www.cisa.gov/news-events/ics-advisories/icsa-26-349-12)
_CISA Advisories · Dec 15 · score 0.118 · **CRITICAL 9.5** · CVE-2026-121879_

View CSAF Summary SICAM FCM Configurator contains a Directory Path Traversal Vulnerability that allows an attacker to overwrite local files, which can lead to arbitrary code execution. Siemens is preparing fixes and recommends mitigations for products where fixes are not or not yet available. The fo…

`cve-` `cvss`

### 61. [Self-Spreading Worm Exploits Critical ASP.NET RCE Flaw to Infect Microsoft IIS Servers](https://thehackernews.com/2026/12/self-spreading-worm-exploits-critical.html)
_The Hacker News · Dec 15 · score 0.117 · **CRITICAL 9.5** · CVE-2026-142748_

Cybersecurity researchers have disclosed details of a self-spreading worm that exploits the newly patched critical Microsoft ASP.NET flaw to breach vulnerable servers. The worm, according to ESET, exploits CVE-2026-142748 (CVSS score: 9.8), also known as NemesIIS, which allows unauthenticated remote…

`.net` `rce` `breach` `cve-` `cvss`

### 62. [Siemens Tecnomatix Plant Simulation](https://www.cisa.gov/news-events/ics-advisories/icsa-26-349-16)
_CISA Advisories · Dec 15 · score 0.113 · **CRITICAL 9.0** · CVE-2026-121004, CVE-2026-121005_

View CSAF Summary Siemens Tecnomatix Plant Simulation contains two file parsing vulnerabilities that could be triggered when the application reads files in the SPP format. If a user is tricked into opening a malicious file, this could cause the application to crash or lead to arbitrary code executio…

`cve-`

### 63. [Schneider Electric Google Brotli Decoder](https://www.cisa.gov/news-events/ics-advisories/icsa-26-349-03)
_CISA Advisories · Dec 15 · score 0.105 · **CRITICAL 9.5**_

View CSAF Summary Schneider Electric is aware of a critical vulnerability, commonly referred to as Node2Shell, Brotli2Shell, HTTP2Shell, or Broccoli2Shell, affecting the Google Brotli decompression library. This vulnerability impacts several third-party software components, including Node.js and Mic…

`node` `.net`

### 64. [Bex Supply Chain Attack Exfiltrates Cloud and Kubernetes Credentials Through Public GitHub Actions Logs](https://socket.dev/blog/bex-compromise?utm_medium=feed)
_Socket Blog · Dec 15 · score 0.857 · **HIGH 8.5**_

Malicious commits in AI-native deployment platform Bex bypass secret masking to exfiltrate credentials through public GitHub Actions logs.

`github` `github actions` `supply chain` `kubernetes`

### 65. [Bex Supply Chain Attack Dumps Production Secrets Into Public GitHub Actions Logs](https://thehackernews.com/2026/12/bex-supply-chain-attack-dumps.html)
_The Hacker News · Dec 15 · score 0.545 · **HIGH 8.5**_

Cybersecurity researchers have identified a software supply chain attack targeting the "bex-co/bex" repository to exfiltrate secrets through GitHub Actions build logs. The malicious commits made to the repository "plant credential-harvesting hooks in four continuous integration (CI) scripts and patc…

`github` `github actions` `supply chain` `credential`

### 66. [network-ai: APSAdapter fail-open signature verification enables privilege escalation](https://github.com/advisories/GHSA-3jf7-33vc-hgf4)
_GHSA — npm · Dec 15 · score 0.444 · **HIGH 8.6**_

Affected: network-ai. ### Summary `APSAdapter` in `network-ai` initialises with a `verificationMode` of `'local'` by default. When no custom `verifySignature` callback is provided, the built-in fallback verifier at `adapters/aps-adapter.ts:267–269` treats **any non-empty string** as a valid cryptogr…

`token` `privilege escalation`

### 67. [Coder VS Code extension allowed workspace settings to trigger command execution](https://github.com/advisories/GHSA-9q2g-22gh-hmgg)
_GHSA — npm · Dec 15 · score 0.200 · **HIGH 7.8** · CVE-2026-69154_

Affected: coder.coder-remote. ### Impact The Coder extension for VS Code allowed workspace and folder settings to override security-sensitive Coder settings. A malicious repository could include a `.vscode/settings.json` file that changed settings such as `coder.headerCommand` or `coder.tlsCertRefre…

`credential` `tls` `ssh`

### 68. [Siemens SCALANCE LPE9403 and LPE9423](https://www.cisa.gov/news-events/ics-advisories/icsa-26-349-10)
_CISA Advisories · Dec 15 · score 0.173 · **HIGH 8.0** · CVE-2026-101197, CVE-2026-101198_

View CSAF Summary SCALANCE LPE9403 and LPE9423 with Firmware ≤ V5.0 contain memory corruption vulnerabilities. This could allow an unauthenticated attacker with adjacent network access to cause a denial-of-service condition. Siemens recommends mitigations for products where fixes are not or not yet …

`cve-` `cvss`

### 69. [parse-nested-form-data vulnerable to denial of service via large array indices](https://github.com/advisories/GHSA-27g4-8gfp-mm2j)
_GHSA — npm · Dec 14 · score 0.097 · **HIGH 7.5** · CVE-2026-150447_

Affected: parse-nested-form-data. ### Impact A single form field with a large array index in its name, such as `a[100000000]`, blocks the JavaScript event loop while `parseFormData` runs. The time grows with the index: about 1.4 s for `a[10000000]`, about 14 s for `a[100000000]`, and minutes for `a[…

`javascript`

### 70. [tedious: Infinite Loop in OutgoingMessageStream via ENVCHANGE PACKET_SIZE](https://github.com/advisories/GHSA-2mw9-3rwf-qwcg)
_GHSA — npm · Dec 14 · score 0.074 · **HIGH** · CVE-2026-150442_

Affected: tedious. ### Summary The client accepts a server-sent ENVCHANGE PACKET_SIZE value without validating it. `OutgoingMessageStream._write()` computes the payload length as `packetSize - 8`. With a packet size of 8 the length is 0, so `slice(0, 0)` and `consume(0)` never shrink the buffer and …

`node` `token`

### 71. [Five Fake Meta Muse Apps on Apple's App Store Hijack Facebook Accounts Despite 2FA](https://thehackernews.com/2026/12/five-fake-meta-muse-apps-on-apples-app.html)
_The Hacker News · Dec 19 · score 0.007_

Meta is introducing a new optional feature called Interests to its Muse artificial intelligence (AI) agent that lets it share users' interests and shopping preferences with Facebook and Instagram. "This will help personalise your experience and show you better content, including more relevant ads an…

`apple`

### 72. [Vlad Kachur Show: The Race to Secure AI-Powered Software Development](https://socket.dev/blog/vlad-kachur-securing-ai-development?utm_medium=feed)
_Socket Blog · Dec 18 · score 0.387_

Socket founder and CEO Feross Aboukhadijeh joins Vlad Kachur to discuss why attackers get a head start with AI, how coding agents are changing software supply chain security, and what it takes to keep a growing startup moving fast.

`supply chain`

### 73. [One Actor, Four PyPI Accounts: Fourteen Crypto Wallet-Themed Packages Steal Credentials](https://www.ox.security/blog/one-actor-four-pypi-accounts-fourteen-wallet-themed-packages-steal-credentials-on-import/)
_OX Security · Dec 18 · score 0.322_

One actor used four PyPI accounts to publish fourteen wallet-themed packages that steal credentials and wallet files on import, and from version 1.0.1 on every Python start Overview OX Security researchers identified fourteen PyPI packages published between 13:12 and 13:48 UTC on December 18, 2026, …

`pypi` `python`

### 74. [Side-channel attack could leak 1Password vault data to any site](https://www.bleepingcomputer.com/news/security/side-channel-attack-could-leak-1password-vault-data-to-any-site/)
_BleepingComputer · Dec 18 · score 0.305_

A vulnerability in the 1Password browser extension, in its default configuration, could leak email addresses, users' names, and credit card data to any website users visit with their password vault is unlocked. [...]

`1password`

### 75. [1Password Hack Began With a Fake Job Interview and Led to Customer Account Data Theft](https://thehackernews.com/2026/12/1password-hack-began-with-fake-job.html)
_The Hacker News · Dec 18 · score 0.301_

An attacker used a stolen developer token to push unreviewed code to one of 1Password's production services and download customer account records before responders rolled the service back, the password manager said in two reports published yesterday. The company found no evidence that encrypted vaul…

`token` `1password`

### 76. [Quest Diagnostics breach exposes health data of 2.45 million patients](https://www.bleepingcomputer.com/news/security/quest-diagnostics-breach-exposes-health-data-of-245-million-patients/)
_BleepingComputer · Dec 18 · score 0.300_

Clinical laboratory giant Quest Diagnostics has confirmed that a data breach disclosed in October has exposed the personal and medical information of approximately 2.45 million individuals. [...]

`breach`

### 77. [Add 3 trojanized Baileys-family npm packages (#1984)](https://github.com/ossf/malicious-packages/commit/3b51e7aa36eb9387cdb96f51af73bbade46cd21a)
_OpenSSF Malicious Packages · Dec 18 · score 0.278_

Add 3 trojanized Baileys-family npm packages (#1984) Signed-off-by: wormsign &lt;w0rmsign@proton.me&gt; Co-authored-by: Caleb Brown &lt;calebbrown@google.com&gt;

`npm`

### 78. [Cross-Site Scripting in Vaadin Icon via an SVG Loaded Through the src Property](https://github.com/advisories/GHSA-4j9p-q6f9-vmwg)
_GHSA — npm · Dec 18 · score 0.256 · **MEDIUM** · ×2 reports · CVE-2026-136173, CVE-2026-91860_

Affected: com.vaadin:vaadin, com.vaadin:vaadin, com.vaadin:vaadin, com.vaadin:vaadin, com.vaadin:vaadin. Cross-site scripting in Vaadin Icon. <vaadin-icon src> fetches an SVG and renders its markup with Lit unsafeSVG without sanitization, so SVG event-handler attributes execute script in the applica…

`cve-`

_also: [GHSA — npm](https://github.com/advisories/GHSA-gwfx-7pfc-xg68)_

### 79. [Deloitte data breach exposed info of nearly 390,000 employees](https://www.bleepingcomputer.com/news/security/deloitte-breach-exposed-payroll-data-of-nearly-390-000-employees/)
_BleepingComputer · Dec 18 · score 0.251_

Deloitte, one of the world's largest accounting firms, revealed earlier this week that attackers stole the payroll data of nearly 390,000 employees in a September hack. [...]

`breach`

### 80. [Redis CI Compromise: Secret-Dumping Workflows Pushed From Two Engineer Accounts](https://www.stepsecurity.io/blog/redis-ci-account-compromise-timeline)
_StepSecurity · Dec 18 · score 0.227_

27 workflows pushed to nine Redis repos on Dec 14, 26 of them secret-dumping. Two added a job in an unprotected environment that signs packages.redis.io.

`redis`
