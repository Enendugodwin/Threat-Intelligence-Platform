# Threat Intel Pulse — 2026-12-19

**Window:** last 7 days · **Generated:** 2026-12-19T21:31:25Z UTC

| Metric | Value |
| --- | --- |
| Indicators tracked | 68422 |
| New in window | 14105 |
| Malware families (annotated) | 20 |
| ATT&CK techniques (heuristic) | 23 |

## Feed health

| Feed | Indicators this run | Status |
| --- | --- | --- |
| feodo | 5 | ok |
| openphish | 300 | ok |
| circl | 314 | ok |
| tor | 10674 | ok |
| blocklist_de | 3000 | ok |
| binarydefense | 2000 | ok |
| greensnow | 2000 | ok |
| phishing_army | 3000 | ok |
| et_compromised | 1000 | ok |
| urlhaus_filter | 5000 | ok |
| tweetfeed | 1721 | ok |

## Indicators by type

| Type | Total | New |
| --- | --- | --- |
| ipv4 | 44938 | 8664 |
| url | 11590 | 3954 |
| domain | 6898 | 898 |
| ipv6 | 3829 | 247 |
| sha256 | 961 | 278 |
| md5 | 206 | 64 |

## Tor relay / exit nodes

| Metric | Value |
| --- | --- |
| Nodes tracked | 13503 |
| Exit nodes | 2780 |
| Other relays | 10723 |
| New in window | 1030 |

Sample (20 of 13503, source: Tor Project Onionoo):
- `1[.]161[.]139[.]48`
- `1[.]248[.]96[.]163`
- `1[.]34[.]44[.]234`
- `100[.]1[.]157[.]102`
- `100[.]1[.]74[.]22`
- `100[.]12[.]167[.]245`
- `100[.]2[.]63[.]41`
- `100[.]35[.]52[.]216`
- `100[.]35[.]68[.]51`
- `100[.]35[.]77[.]36`
- `100[.]42[.]29[.]161`
- `100[.]42[.]29[.]162`
- `100[.]42[.]29[.]163`
- `100[.]8[.]53[.]245`
- `101[.]182[.]237[.]6`
- `101[.]186[.]183[.]53`
- `101[.]55[.]125[.]10`
- `102[.]130[.]113[.]29`
- `102[.]130[.]113[.]30`
- `102[.]130[.]113[.]42`

Full list: `dist/tor/tor_nodes.txt` (in the `threat-intel-output` workflow artifact).
## Top malware families

| Family | Indicators | New | ATT&CK (heuristic) |
| --- | --- | --- | --- |
| ClickFix | 220 | 141 | — |
| Magecart | 91 | 15 | — |
| ValleyRAT | 87 | 26 | — |
| cryptoscam | 44 | 2 | — |
| Kimsuky | 42 | 12 | — |
| Vidar | 37 | 0 | T1555, T1071.001, T1567 |
| Formbook | 16 | 0 | T1566.001, T1056.001, T1555, T1071.001, T1567 |
| AsyncRAT | 15 | 15 | T1566.001, T1547.001, T1056.001, T1113, T1071.001 |
| AiTM | 13 | 0 | — |
| DPRK | 9 | 1 | — |
| Mirai | 6 | 0 | T1498, T1071.001 |
| infostealer | 5 | 0 | — |
| GuLoader | 4 | 0 | T1027, T1059.005, T1055, T1105 |
| PHP2Shell | 4 | 4 | — |
| QakBot | 4 | 0 | T1566.001, T1204.002, T1055, T1071.001, T1105, T1027, T1041 |
| Sliver | 4 | 0 | T1071.001, T1573, T1090, T1055 |
| CobaltStrike | 3 | 0 | — |
| Xworm | 3 | 0 | — |
| Cobalt Strike | 2 | 0 | T1071.001, T1573, T1055, T1059.001, T1105, T1090 |
| Hookbot | 2 | 0 | — |

## ATT&CK coverage (heuristic)

| Technique | Name | Tactics | Indicators |
| --- | --- | --- | --- |
| T1566 | Phishing | initial-access | 14421 |
| T1566.002 | Spearphishing Link | initial-access | 14421 |
| T1071.001 | Web Protocols | command-and-control | 52933 |
| T1573 | Encrypted Channel | command-and-control | 6062 |
| T1555 | Credentials from Password Stores | credential-access | 204 |
| T1567 | Exfiltration Over Web Service | exfiltration | 204 |
| T1552.001 | Credentials In Files | credential-access | 185 |
| T1056.001 | Keylogging | collection, credential-access | 150 |
| T1566.001 | Spearphishing Attachment | initial-access | 37 |
| T1486 | Data Encrypted for Impact | impact | 31 |
| T1490 | Inhibit System Recovery | impact | 31 |
| T1562.001 | Disable or Modify Tools | defense-evasion | 31 |
| T1547.001 | Registry Run Keys / Startup Folder | persistence, privilege-escalation | 16 |
| T1055 | Process Injection | defense-evasion, privilege-escalation | 15 |
| T1113 | Screen Capture | collection | 15 |
| T1105 | Ingress Tool Transfer | command-and-control | 13 |
| T1027 | Obfuscated Files or Information | defense-evasion | 10 |
| T1204.002 | Malicious File | execution | 10 |
| T1498 | Network Denial of Service | impact | 8 |
| T1090 | Proxy | command-and-control | 6 |
| T1041 | Exfiltration Over C2 Channel | exfiltration | 5 |
| T1059.005 | Visual Basic | execution | 5 |
| T1059.001 | PowerShell | execution | 2 |

## Notable new indicators

| Indicator (defanged) | Type | Family | Sources | First seen | Confidence |
| --- | --- | --- | --- | --- | --- |
| [`hxxps://hawaiiprize[.]com/akpbel/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fhawaiiprize.com%2Fakpbel%2F) | url | — | openphish, tweetfeed | 2026-12-19T20:13:31Z | 70 |
| [`hxxps://akalabar[.]com[.]br/securedocs/open[.]adobe[.]html`](https://www.virustotal.com/gui/search/https%3A%2F%2Fakalabar.com.br%2Fsecuredocs%2Fopen.adobe.html) | url | — | openphish, tweetfeed | 2026-12-18T04:40:44Z | 70 |
| [`hxxps://bncs[.]co[.]mz/Adobe_R[.]html`](https://www.virustotal.com/gui/search/https%3A%2F%2Fbncs.co.mz%2FAdobe_R.html) | url | — | openphish, tweetfeed | 2026-12-18T03:50:49Z | 70 |
| [`hxxps://mimagyarok[.]hu/swisspass-2026/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fmimagyarok.hu%2Fswisspass-2026%2F) | url | — | openphish, tweetfeed | 2026-12-17T18:05:57Z | 70 |
| [`hxxps://citrusfor[.]icu/neodumpster/opd[.]html`](https://www.virustotal.com/gui/search/https%3A%2F%2Fcitrusfor.icu%2Fneodumpster%2Fopd.html) | url | — | openphish, tweetfeed | 2026-12-17T03:58:05Z | 70 |
| [`hxxps://avciemlak[.]net/dhl/login[.]htm`](https://www.virustotal.com/gui/search/https%3A%2F%2Favciemlak.net%2Fdhl%2Flogin.htm) | url | — | openphish, tweetfeed | 2026-12-16T10:02:40Z | 70 |
| [`hxxps://qomirel[.]shop/ric/index[.]html`](https://www.virustotal.com/gui/search/https%3A%2F%2Fqomirel.shop%2Fric%2Findex.html) | url | — | openphish, tweetfeed | 2026-12-15T10:03:49Z | 70 |
| [`hxxps://cloudtahoe[.]cloud/pool[.]html`](https://www.virustotal.com/gui/search/https%3A%2F%2Fcloudtahoe.cloud%2Fpool.html) | url | — | openphish, tweetfeed | 2026-12-14T04:35:53Z | 70 |
| [`hxxps://orientethanol[.]com/htlm/linkedin[.]html`](https://www.virustotal.com/gui/search/https%3A%2F%2Forientethanol.com%2Fhtlm%2Flinkedin.html) | url | — | openphish, tweetfeed | 2026-12-13T06:01:13Z | 70 |
| [`hxxp://www[.]microsoft-cloudplatform[.]com/`](https://www.virustotal.com/gui/search/http%3A%2F%2Fwww.microsoft-cloudplatform.com%2F) | url | — | openphish | — | 70 |
| [`hxxps://www[.]roblox[.]com[.]ss/games/920587237/DAY-9-Adopt-Me?privateServerLinkCode=11942731168300701161259922393636`](https://www.virustotal.com/gui/search/https%3A%2F%2Fwww.roblox.com.ss%2Fgames%2F920587237%2FDAY-9-Adopt-Me%3FprivateServerLinkCode%3D11942731168300701161259922393636) | url | — | openphish | — | 70 |
| [`hxxps://profound-dieffenbachia-54815f[.]netlify[.]app/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fprofound-dieffenbachia-54815f.netlify.app%2F) | url | — | openphish | — | 70 |
| [`hxxp://sdredv[.]eu[.]cc/`](https://www.virustotal.com/gui/search/http%3A%2F%2Fsdredv.eu.cc%2F) | url | — | openphish | — | 70 |
| [`hxxps://s[.]teaqwh[.]homes/p/djf-jen/jmencser/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fs.teaqwh.homes%2Fp%2Fdjf-jen%2Fjmencser%2F) | url | — | openphish | — | 70 |
| [`hxxp://7445-1536-coinbase-listing-evm[.]pages[.]dev/`](https://www.virustotal.com/gui/search/http%3A%2F%2F7445-1536-coinbase-listing-evm.pages.dev%2F) | url | — | openphish | — | 70 |
| [`hxxps://matumasklogie[.]gitbook[.]io/us`](https://www.virustotal.com/gui/search/https%3A%2F%2Fmatumasklogie.gitbook.io%2Fus) | url | — | openphish | — | 70 |
| [`hxxps://matumasklogie[.]gitbook[.]io/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fmatumasklogie.gitbook.io%2F) | url | — | openphish | — | 70 |
| [`hxxps://www[.]viecomcast5[.]vercel[.]app/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fwww.viecomcast5.vercel.app%2F) | url | — | openphish | — | 70 |
| [`hxxp://www[.]tyxdny[.]com/`](https://www.virustotal.com/gui/search/http%3A%2F%2Fwww.tyxdny.com%2F) | url | — | openphish | — | 70 |
| [`hxxps://htrdts9[.]pages[.]dev/-/zh/gp/bestsellers/audible/18573697011/ref=zg_b_bs_18573697011_1??pf_rd_r=PQX8AFGC35FWHK2D8VJW/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fhtrdts9.pages.dev%2F-%2Fzh%2Fgp%2Fbestsellers%2Faudible%2F18573697011%2Fref%3Dzg_b_bs_18573697011_1%3F%3Fpf_rd_r%3DPQX8AFGC35FWHK2D8VJW%2F) | url | — | openphish | — | 70 |
| [`hxxps://dfhttr3[.]pages[.]dev/-/zh/gp/bestsellers/mobile-apps/ref=zg_bs_unv_mobile-apps_1_9408451011_3?ie=UTF8&tf=1/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fdfhttr3.pages.dev%2F-%2Fzh%2Fgp%2Fbestsellers%2Fmobile-apps%2Fref%3Dzg_bs_unv_mobile-apps_1_9408451011_3%3Fie%3DUTF8%26tf%3D1%2F) | url | — | openphish | — | 70 |
| [`hxxp://roblox[.]com[.]et/communities/8433115774/Etheria-Fan-Group`](https://www.virustotal.com/gui/search/http%3A%2F%2Froblox.com.et%2Fcommunities%2F8433115774%2FEtheria-Fan-Group) | url | — | openphish | — | 70 |
| [`hxxps://2-atd[.]pages[.]dev/Amazon-Video/b/?ie=UTF8&node=2858778011&ref_=nav_cs_prime_video/`](https://www.virustotal.com/gui/search/https%3A%2F%2F2-atd.pages.dev%2FAmazon-Video%2Fb%2F%3Fie%3DUTF8%26node%3D2858778011%26ref_%3Dnav_cs_prime_video%2F) | url | — | openphish | — | 70 |
| [`hxxps://ig[.]darklabs[.]2bd[.]net/login/?next=https%3A%2F%2Ffb[.]darklabs[.]2bd[.]net%2F`](https://www.virustotal.com/gui/search/https%3A%2F%2Fig.darklabs.2bd.net%2Flogin%2F%3Fnext%3Dhttps%253A%252F%252Ffb.darklabs.2bd.net%252F) | url | — | openphish | — | 70 |
| [`hxxps://verdeb[.]torresengel545[.]workers[.]dev/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fverdeb.torresengel545.workers.dev%2F) | url | — | openphish | — | 70 |
---

<sub>Generated by [threat-intel-pipeline](https://github.com/Enendugodwin/Threat-Intelligence-Platform) · Sources: URLhaus, Feodo Tracker, ThreatFox, Tor Project, AlienVault OTX · Indicators are defanged for safe display · Outputs: `dist/stix/bundle.json`, `dist/sigma/`, `dist/suricata/ti.rules`, `dist/iocs.csv`, `dist/tor/tor_nodes.txt` (published as the workflow artifact `threat-intel-output`).</sub>
