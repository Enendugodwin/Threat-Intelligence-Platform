# Threat Intel Pulse — 2026-12-08

**Window:** last 7 days · **Generated:** 2026-12-08T18:51:26Z UTC

| Metric | Value |
| --- | --- |
| Indicators tracked | 69522 |
| New in window | 13676 |
| Malware families (annotated) | 20 |
| ATT&CK techniques (heuristic) | 23 |

## Feed health

| Feed | Indicators this run | Status |
| --- | --- | --- |
| feodo | 5 | ok |
| openphish | 300 | ok |
| circl | 314 | ok |
| tor | 10666 | ok |
| blocklist_de | 3000 | ok |
| binarydefense | 826 | ok |
| greensnow | - | error: RetryError: HTTPSConnectionPool(host='blocklist.greensnow.co', port=443): Max retries exceeded with url: /greensnow.txt (Caused by ResponseError('too many 503 error responses')) |
| phishing_army | 3000 | ok |
| et_compromised | 1000 | ok |
| urlhaus_filter | 5000 | ok |
| tweetfeed | 2271 | ok |

## Indicators by type

| Type | Total | New |
| --- | --- | --- |
| ipv4 | 44762 | 7861 |
| url | 12758 | 4014 |
| domain | 7144 | 1288 |
| ipv6 | 3750 | 153 |
| sha256 | 905 | 303 |
| md5 | 203 | 57 |

## Tor relay / exit nodes

| Metric | Value |
| --- | --- |
| Nodes tracked | 13175 |
| Exit nodes | 2510 |
| Other relays | 10665 |
| New in window | 911 |

Sample (20 of 13175, source: Tor Project Onionoo):
- `1[.]161[.]139[.]48`
- `1[.]34[.]44[.]234`
- `100[.]1[.]157[.]102`
- `100[.]12[.]167[.]245`
- `100[.]2[.]63[.]41`
- `100[.]35[.]77[.]114`
- `100[.]35[.]77[.]36`
- `100[.]42[.]29[.]161`
- `100[.]42[.]29[.]162`
- `100[.]42[.]29[.]163`
- `100[.]8[.]164[.]103`
- `101[.]182[.]237[.]6`
- `101[.]186[.]183[.]53`
- `101[.]55[.]125[.]10`
- `102[.]130[.]113[.]29`
- `102[.]130[.]113[.]30`
- `102[.]130[.]113[.]42`
- `102[.]130[.]113[.]9`
- `102[.]130[.]115[.]59`
- `102[.]130[.]117[.]167`

Full list: `dist/tor/tor_nodes.txt` (in the `threat-intel-output` workflow artifact).
## Top malware families

| Family | Indicators | New | ATT&CK (heuristic) |
| --- | --- | --- | --- |
| ClickFix | 318 | 30 | — |
| Kimsuky | 76 | 0 | — |
| Magecart | 68 | 68 | — |
| cryptoscam | 45 | 29 | — |
| Vidar | 37 | 30 | T1555, T1071.001, T1567 |
| AiTM | 21 | 0 | — |
| Formbook | 17 | 0 | T1566.001, T1056.001, T1555, T1071.001, T1567 |
| Remcos | 16 | 0 | T1566.001, T1547.001, T1056.001, T1113, T1071.001, T1573 |
| ValleyRAT | 12 | 0 | — |
| infostealer | 8 | 0 | — |
| Mirai | 7 | 0 | T1498, T1071.001 |
| GuLoader | 4 | 0 | T1027, T1059.005, T1055, T1105 |
| MustangPanda | 4 | 0 | — |
| QakBot | 4 | 0 | T1566.001, T1204.002, T1055, T1071.001, T1105, T1027, T1041 |
| Sliver | 4 | 0 | T1071.001, T1573, T1090, T1055 |
| Cobalt Strike | 3 | 0 | T1071.001, T1573, T1055, T1059.001, T1105, T1090 |
| Mispadu | 3 | 0 | — |
| Unknown malware | 3 | 0 | — |
| Xworm | 3 | 1 | — |
| Evilginx | 2 | 0 | — |

## ATT&CK coverage (heuristic)

| Technique | Name | Tactics | Indicators |
| --- | --- | --- | --- |
| T1566 | Phishing | initial-access | 16501 |
| T1566.002 | Spearphishing Link | initial-access | 16501 |
| T1071.001 | Web Protocols | command-and-control | 51955 |
| T1573 | Encrypted Channel | command-and-control | 6161 |
| T1555 | Credentials from Password Stores | credential-access | 132 |
| T1567 | Exfiltration Over Web Service | exfiltration | 132 |
| T1552.001 | Credentials In Files | credential-access | 112 |
| T1056.001 | Keylogging | collection, credential-access | 73 |
| T1486 | Data Encrypted for Impact | impact | 63 |
| T1490 | Inhibit System Recovery | impact | 63 |
| T1562.001 | Disable or Modify Tools | defense-evasion | 63 |
| T1566.001 | Spearphishing Attachment | initial-access | 39 |
| T1547.001 | Registry Run Keys / Startup Folder | persistence, privilege-escalation | 17 |
| T1055 | Process Injection | defense-evasion, privilege-escalation | 16 |
| T1113 | Screen Capture | collection | 16 |
| T1105 | Ingress Tool Transfer | command-and-control | 14 |
| T1027 | Obfuscated Files or Information | defense-evasion | 10 |
| T1204.002 | Malicious File | execution | 10 |
| T1498 | Network Denial of Service | impact | 9 |
| T1090 | Proxy | command-and-control | 7 |
| T1041 | Exfiltration Over C2 Channel | exfiltration | 5 |
| T1059.005 | Visual Basic | execution | 5 |
| T1059.001 | PowerShell | execution | 3 |

## Notable new indicators

| Indicator (defanged) | Type | Family | Sources | First seen | Confidence |
| --- | --- | --- | --- | --- | --- |
| [`hxxps://docbolotov[.]ru/RED/madeinchina/madeinchina/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fdocbolotov.ru%2FRED%2Fmadeinchina%2Fmadeinchina%2F) | url | — | openphish, tweetfeed | 2026-12-07T12:10:25Z | 70 |
| [`hxxp://itm[.]ebay[.]co[.]uk[.]6e960cfc01e049[.]de/aw/eBayISAPIdll/01KGJ6AGTEYS8VNABTAH1DE3YS/7d2a13a39cbe24380978f354290c0/1`](https://www.virustotal.com/gui/search/http%3A%2F%2Fitm.ebay.co.uk.6e960cfc01e049.de%2Faw%2FeBayISAPIdll%2F01KGJ6AGTEYS8VNABTAH1DE3YS%2F7d2a13a39cbe24380978f354290c0%2F1) | url | — | openphish, tweetfeed | 2026-12-05T13:02:08Z | 70 |
| [`hxxps://institutoinfantil[.]com[.]br/wp-admin/acrbtinstall[.]html`](https://www.virustotal.com/gui/search/https%3A%2F%2Finstitutoinfantil.com.br%2Fwp-admin%2Facrbtinstall.html) | url | — | openphish, tweetfeed | 2026-12-04T08:49:34Z | 70 |
| [`hxxps://cairo-ledger-industrial[.]pages[.]dev/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fcairo-ledger-industrial.pages.dev%2F) | url | — | openphish | — | 70 |
| [`hxxps://www[.]twomensnap[.]com/Korea[.]html#aret@6641e8c72bb9b8e28682e28524a2a0dfbe57[.]net`](https://www.virustotal.com/gui/search/https%3A%2F%2Fwww.twomensnap.com%2FKorea.html%23aret%406641e8c72bb9b8e28682e28524a2a0dfbe57.net) | url | — | openphish | — | 70 |
| [`hxxps://gemnimlogmn[.]gitbook[.]io/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fgemnimlogmn.gitbook.io%2F) | url | — | openphish | — | 70 |
| [`hxxps://www[.]roblox[.]com[.]ss/users/6714926237/profile`](https://www.virustotal.com/gui/search/https%3A%2F%2Fwww.roblox.com.ss%2Fusers%2F6714926237%2Fprofile) | url | — | openphish | — | 70 |
| [`hxxps://u[.]gy/www-roblox-com-users-4968273821-profile`](https://www.virustotal.com/gui/search/https%3A%2F%2Fu.gy%2Fwww-roblox-com-users-4968273821-profile) | url | — | openphish | — | 70 |
| [`hxxps://dolphin-apppp-9pg7m[.]ondigitalocean[.]app/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fdolphin-apppp-9pg7m.ondigitalocean.app%2F) | url | — | openphish | — | 70 |
| [`hxxps://mj8523[.]craftum[.]io/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fmj8523.craftum.io%2F) | url | — | openphish | — | 70 |
| [`hxxps://sfjackets[.]com/admin/azoz/azoz/log[.]php?uid=user_6b0f4e20a0eb35[.]80894367`](https://www.virustotal.com/gui/search/https%3A%2F%2Fsfjackets.com%2Fadmin%2Fazoz%2Fazoz%2Flog.php%3Fuid%3Duser_6b0f4e20a0eb35.80894367) | url | — | openphish | — | 70 |
| [`hxxps://rcill[.]com/?rid=pfbDvSJ`](https://www.virustotal.com/gui/search/https%3A%2F%2Frcill.com%2F%3Frid%3DpfbDvSJ) | url | — | openphish | — | 70 |
| [`hxxps://lighthearted-banoffee-8c77d0[.]netlify[.]app/`](https://www.virustotal.com/gui/search/https%3A%2F%2Flighthearted-banoffee-8c77d0.netlify.app%2F) | url | — | openphish | — | 70 |
| [`hxxps://tetriorebite[.]pages[.]dev/`](https://www.virustotal.com/gui/search/https%3A%2F%2Ftetriorebite.pages.dev%2F) | url | — | openphish | — | 70 |
| [`hxxp://to[.]lk/vGEKZo`](https://www.virustotal.com/gui/search/http%3A%2F%2Fto.lk%2FvGEKZo) | url | — | openphish | — | 70 |
| [`hxxps://www[.]roblox[.]ly/users/7116333505/profile`](https://www.virustotal.com/gui/search/https%3A%2F%2Fwww.roblox.ly%2Fusers%2F7116333505%2Fprofile) | url | — | openphish | — | 70 |
| [`hxxp://stored[.]steamcommunite[.]com/profile/76561116233252110/`](https://www.virustotal.com/gui/search/http%3A%2F%2Fstored.steamcommunite.com%2Fprofile%2F76561116233252110%2F) | url | — | openphish | — | 70 |
| [`hxxps://recovery[.]cibccaribbeanmiles[.]com/#/v1/resetPassword/JDJhJDEwJGVtYkprZEZSSm1HTDlMcEk3U09ReHVDa2VKN1NSU2ZxUUVhU0ZSalhEQWtlL0ZIZ05XbXVp/16/en`](https://www.virustotal.com/gui/search/https%3A%2F%2Frecovery.cibccaribbeanmiles.com%2F%23%2Fv1%2FresetPassword%2FJDJhJDEwJGVtYkprZEZSSm1HTDlMcEk3U09ReHVDa2VKN1NSU2ZxUUVhU0ZSalhEQWtlL0ZIZ05XbXVp%2F16%2Fen) | url | — | openphish | — | 70 |
| [`hxxps://bikinihostelcafebeergardenadultsonly[.]hostel[.]town/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fbikinihostelcafebeergardenadultsonly.hostel.town%2F) | url | — | openphish | — | 70 |
| [`hxxp://obocjway30p-y9da7k4-8912655842-kouuiniiq[.]pages[.]dev/`](https://www.virustotal.com/gui/search/http%3A%2F%2Fobocjway30p-y9da7k4-8912655842-kouuiniiq.pages.dev%2F) | url | — | openphish | — | 70 |
| [`hxxp://j0m6b-z7f-q1ki-frhxl-20-11-2026-aa[.]pages[.]dev/`](https://www.virustotal.com/gui/search/http%3A%2F%2Fj0m6b-z7f-q1ki-frhxl-20-11-2026-aa.pages.dev%2F) | url | — | openphish | — | 70 |
| [`hxxp://oygzq-tsn-u8dm-jk1or-20-11-2026-aa[.]pages[.]dev/`](https://www.virustotal.com/gui/search/http%3A%2F%2Foygzq-tsn-u8dm-jk1or-20-11-2026-aa.pages.dev%2F) | url | — | openphish | — | 70 |
| [`hxxps://mhbkt24zgo-xwldg81lsi-0e2f6a-xwq24c[.]pages[.]dev/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fmhbkt24zgo-xwldg81lsi-0e2f6a-xwq24c.pages.dev%2F) | url | — | openphish | — | 70 |
| [`hxxp://5nyvp-9os-o32u-ga03c-26-09-2026-hh[.]pages[.]dev/`](https://www.virustotal.com/gui/search/http%3A%2F%2F5nyvp-9os-o32u-ga03c-26-09-2026-hh.pages.dev%2F) | url | — | openphish | — | 70 |
| [`hxxps://hv1nq-ejh-dmm9-33szw-18-11-2026-aa[.]pages[.]dev/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fhv1nq-ejh-dmm9-33szw-18-11-2026-aa.pages.dev%2F) | url | — | openphish | — | 70 |
---

<sub>Generated by [threat-intel-pipeline](https://github.com/Enendugodwin/Threat-Intelligence-Platform) · Sources: URLhaus, Feodo Tracker, ThreatFox, Tor Project, AlienVault OTX · Indicators are defanged for safe display · Outputs: `dist/stix/bundle.json`, `dist/sigma/`, `dist/suricata/ti.rules`, `dist/iocs.csv`, `dist/tor/tor_nodes.txt` (published as the workflow artifact `threat-intel-output`).</sub>
