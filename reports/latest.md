# Threat Intel Pulse — 2026-12-30

**Window:** last 7 days · **Generated:** 2026-12-30T06:54:01Z UTC

| Metric | Value |
| --- | --- |
| Indicators tracked | 69858 |
| New in window | 12472 |
| Malware families (annotated) | 20 |
| ATT&CK techniques (heuristic) | 23 |

## Feed health

| Feed | Indicators this run | Status |
| --- | --- | --- |
| feodo | 5 | ok |
| openphish | 300 | ok |
| circl | 314 | ok |
| tor | 10655 | ok |
| blocklist_de | 3000 | ok |
| binarydefense | 2000 | ok |
| greensnow | - | error: RetryError: HTTPSConnectionPool(host='blocklist.greensnow.co', port=443): Max retries exceeded with url: /greensnow.txt (Caused by ResponseError('too many 503 error responses')) |
| phishing_army | 3000 | ok |
| et_compromised | 1000 | ok |
| urlhaus_filter | 5000 | ok |
| tweetfeed | 2221 | ok |

## Indicators by type

| Type | Total | New |
| --- | --- | --- |
| ipv4 | 45575 | 7666 |
| url | 12021 | 3324 |
| domain | 7242 | 1119 |
| ipv6 | 3850 | 147 |
| sha256 | 947 | 193 |
| md5 | 223 | 23 |

## Tor relay / exit nodes

| Metric | Value |
| --- | --- |
| Nodes tracked | 13517 |
| Exit nodes | 2786 |
| Other relays | 10731 |
| New in window | 788 |

Sample (20 of 13517, source: Tor Project Onionoo):
- `1[.]248[.]96[.]163`
- `1[.]34[.]44[.]234`
- `100[.]1[.]74[.]22`
- `100[.]12[.]167[.]245`
- `100[.]2[.]63[.]41`
- `100[.]35[.]52[.]216`
- `100[.]35[.]68[.]51`
- `100[.]42[.]29[.]161`
- `100[.]42[.]29[.]162`
- `100[.]42[.]29[.]163`
- `100[.]8[.]53[.]175`
- `100[.]8[.]53[.]245`
- `101[.]182[.]237[.]6`
- `101[.]185[.]64[.]3`
- `101[.]186[.]183[.]53`
- `101[.]55[.]125[.]10`
- `102[.]130[.]113[.]29`
- `102[.]130[.]113[.]30`
- `102[.]130[.]113[.]42`
- `102[.]130[.]113[.]9`

Full list: `dist/tor/tor_nodes.txt` (in the `threat-intel-output` workflow artifact).
## Top malware families

| Family | Indicators | New | ATT&CK (heuristic) |
| --- | --- | --- | --- |
| ClickFix | 252 | 54 | — |
| ValleyRAT | 96 | 5 | — |
| Magecart | 87 | 0 | — |
| cryptoscam | 38 | 0 | — |
| Kimsuky | 36 | 2 | — |
| AiTM | 33 | 4 | — |
| AsyncRAT | 15 | 0 | T1566.001, T1547.001, T1056.001, T1113, T1071.001 |
| infostealer | 13 | 4 | — |
| DPRK | 9 | 0 | — |
| Mirai | 6 | 0 | T1498, T1071.001 |
| Vidar | 6 | 0 | T1555, T1071.001, T1567 |
| PHP2Shell | 4 | 0 | — |
| QakBot | 4 | 0 | T1566.001, T1204.002, T1055, T1071.001, T1105, T1027, T1041 |
| CobaltStrike | 3 | 0 | — |
| VShell | 2 | 0 | — |
| Bashlite | 1 | 0 | — |
| Cobalt Strike | 1 | 0 | T1071.001, T1573, T1055, T1059.001, T1105, T1090 |
| Emotet | 1 | 0 | T1566.001, T1204.002, T1059.005, T1547.001, T1071.001, T1105, T1027 |
| Sliver | 1 | 0 | T1071.001, T1573, T1090, T1055 |
| Unknown malware | 1 | 0 | — |

## ATT&CK coverage (heuristic)

| Technique | Name | Tactics | Indicators |
| --- | --- | --- | --- |
| T1566 | Phishing | initial-access | 14036 |
| T1566.002 | Spearphishing Link | initial-access | 14036 |
| T1071.001 | Web Protocols | command-and-control | 54768 |
| T1573 | Encrypted Channel | command-and-control | 5529 |
| T1552.001 | Credentials In Files | credential-access | 184 |
| T1555 | Credentials from Password Stores | credential-access | 184 |
| T1567 | Exfiltration Over Web Service | exfiltration | 184 |
| T1056.001 | Keylogging | collection, credential-access | 163 |
| T1486 | Data Encrypted for Impact | impact | 29 |
| T1490 | Inhibit System Recovery | impact | 29 |
| T1562.001 | Disable or Modify Tools | defense-evasion | 29 |
| T1566.001 | Spearphishing Attachment | initial-access | 21 |
| T1547.001 | Registry Run Keys / Startup Folder | persistence, privilege-escalation | 16 |
| T1113 | Screen Capture | collection | 15 |
| T1105 | Ingress Tool Transfer | command-and-control | 8 |
| T1498 | Network Denial of Service | impact | 8 |
| T1055 | Process Injection | defense-evasion, privilege-escalation | 7 |
| T1027 | Obfuscated Files or Information | defense-evasion | 6 |
| T1204.002 | Malicious File | execution | 6 |
| T1041 | Exfiltration Over C2 Channel | exfiltration | 5 |
| T1090 | Proxy | command-and-control | 2 |
| T1059.001 | PowerShell | execution | 1 |
| T1059.005 | Visual Basic | execution | 1 |

## Notable new indicators

| Indicator (defanged) | Type | Family | Sources | First seen | Confidence |
| --- | --- | --- | --- | --- | --- |
| [`hxxps://onixone[.]com[.]co/UPDATE/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fonixone.com.co%2FUPDATE%2F) | url | — | openphish, tweetfeed | 2026-12-29T04:00:48Z | 70 |
| [`hxxps://reyyi58476jlmbnzcas[.]s3[.]us-east-2[.]amazonaws[.]com/gh8wafzm3hgrtw/en/index[.]html`](https://www.virustotal.com/gui/search/https%3A%2F%2Freyyi58476jlmbnzcas.s3.us-east-2.amazonaws.com%2Fgh8wafzm3hgrtw%2Fen%2Findex.html) | url | — | openphish | — | 70 |
| [`hxxps://site-58q8vydfd[.]godaddysites[.]com/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fsite-58q8vydfd.godaddysites.com%2F) | url | — | openphish | — | 70 |
| [`hxxps://www[.]roblox[.]com[.]et/games/120926508889714/eating-rocks-simulator?privateServerLinkCode=29776265187243320540779985243582`](https://www.virustotal.com/gui/search/https%3A%2F%2Fwww.roblox.com.et%2Fgames%2F120926508889714%2Feating-rocks-simulator%3FprivateServerLinkCode%3D29776265187243320540779985243582) | url | — | openphish | — | 70 |
| [`hxxps://www[.]roblox[.]com[.]pt/communities/295563282319/One-Three-Family`](https://www.virustotal.com/gui/search/https%3A%2F%2Fwww.roblox.com.pt%2Fcommunities%2F295563282319%2FOne-Three-Family) | url | — | openphish | — | 70 |
| [`hxxps://zorkari-rulmero-mavzelo[.]pages[.]dev/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fzorkari-rulmero-mavzelo.pages.dev%2F) | url | — | openphish | — | 70 |
| [`hxxps://zermari-mavdoro-velkari[.]pages[.]dev/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fzermari-mavdoro-velkari.pages.dev%2F) | url | — | openphish | — | 70 |
| [`hxxps://zermuko-ravzari-dorkavi[.]pages[.]dev/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fzermuko-ravzari-dorkavi.pages.dev%2F) | url | — | openphish | — | 70 |
| [`hxxps://zavdoro-kervmari-mavzelo[.]pages[.]dev/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fzavdoro-kervmari-mavzelo.pages.dev%2F) | url | — | openphish | — | 70 |
| [`hxxps://zavluko-mavdoro-velkari[.]pages[.]dev/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fzavluko-mavdoro-velkari.pages.dev%2F) | url | — | openphish | — | 70 |
| [`hxxps://ppwoqeuqwhs[.]blogspot[.]com/?id=077c0c4e&m=1`](https://www.virustotal.com/gui/search/https%3A%2F%2Fppwoqeuqwhs.blogspot.com%2F%3Fid%3D077c0c4e%26m%3D1) | url | — | openphish | — | 70 |
| [`hxxps://whateep[.]sbs/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fwhateep.sbs%2F) | url | — | openphish | — | 70 |
| [`hxxps://pcksirlse[.]top/query/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fpcksirlse.top%2Fquery%2F) | url | — | openphish | — | 70 |
| [`hxxps://vemzari-kulmero-dorkavi[.]pages[.]dev/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fvemzari-kulmero-dorkavi.pages.dev%2F) | url | — | openphish | — | 70 |
| [`hxxps://velvori-zermari-rulmuko[.]pages[.]dev/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fvelvori-zermari-rulmuko.pages.dev%2F) | url | — | openphish | — | 70 |
| [`hxxps://www[.]my-wame[.]homes/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fwww.my-wame.homes%2F) | url | — | openphish | — | 70 |
| [`hxxps://shiv-show[.]github[.]io/prac/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fshiv-show.github.io%2Fprac%2F) | url | — | openphish | — | 70 |
| [`hxxps://portal[.]sflclinic[.]org/?rid=TyR2i16`](https://www.virustotal.com/gui/search/https%3A%2F%2Fportal.sflclinic.org%2F%3Frid%3DTyR2i16) | url | — | openphish | — | 70 |
| [`hxxps://ruldoro-kavdani-zavmuko[.]pages[.]dev/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fruldoro-kavdani-zavmuko.pages.dev%2F) | url | — | openphish | — | 70 |
| [`hxxps://ruldani-kervmari-zavzelo[.]pages[.]dev/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fruldani-kervmari-zavzelo.pages.dev%2F) | url | — | openphish | — | 70 |
| [`hxxps://rulmari-zavkari-kervzelo[.]pages[.]dev/`](https://www.virustotal.com/gui/search/https%3A%2F%2Frulmari-zavkari-kervzelo.pages.dev%2F) | url | — | openphish | — | 70 |
| [`hxxps://ruldani-velzuko-kervmari[.]pages[.]dev/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fruldani-velzuko-kervmari.pages.dev%2F) | url | — | openphish | — | 70 |
| [`hxxps://weathered-brook-d526[.]78322479[.]workers[.]dev/information_privacy_center/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fweathered-brook-d526.78322479.workers.dev%2Finformation_privacy_center%2F) | url | — | openphish | — | 70 |
| [`hxxps://fiverr[.]project-new[.]web[.]id/project/gig`](https://www.virustotal.com/gui/search/https%3A%2F%2Ffiverr.project-new.web.id%2Fproject%2Fgig) | url | — | openphish | — | 70 |
| [`hxxps://jihadelyoussfi15-dotcom[.]github[.]io/google/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fjihadelyoussfi15-dotcom.github.io%2Fgoogle%2F) | url | — | openphish | — | 70 |
---

<sub>Generated by [threat-intel-pipeline](https://github.com/Enendugodwin/Threat-Intelligence-Platform) · Sources: URLhaus, Feodo Tracker, ThreatFox, Tor Project, AlienVault OTX · Indicators are defanged for safe display · Outputs: `dist/stix/bundle.json`, `dist/sigma/`, `dist/suricata/ti.rules`, `dist/iocs.csv`, `dist/tor/tor_nodes.txt` (published as the workflow artifact `threat-intel-output`).</sub>
