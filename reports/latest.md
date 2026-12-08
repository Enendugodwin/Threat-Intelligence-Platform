# Threat Intel Pulse — 2026-12-08

**Window:** last 7 days · **Generated:** 2026-12-08T02:21:43Z UTC

| Metric | Value |
| --- | --- |
| Indicators tracked | 69469 |
| New in window | 14361 |
| Malware families (annotated) | 20 |
| ATT&CK techniques (heuristic) | 23 |

## Feed health

| Feed | Indicators this run | Status |
| --- | --- | --- |
| feodo | 5 | ok |
| openphish | 300 | ok |
| circl | 314 | ok |
| tor | 10706 | ok |
| blocklist_de | 3000 | ok |
| binarydefense | 826 | ok |
| greensnow | 2000 | ok |
| phishing_army | 3000 | ok |
| et_compromised | 1000 | ok |
| urlhaus_filter | 5000 | ok |
| tweetfeed | 2033 | ok |

## Indicators by type

| Type | Total | New |
| --- | --- | --- |
| ipv4 | 44930 | 8408 |
| url | 12675 | 4096 |
| domain | 7062 | 1345 |
| ipv6 | 3744 | 167 |
| sha256 | 875 | 308 |
| md5 | 183 | 37 |

## Tor relay / exit nodes

| Metric | Value |
| --- | --- |
| Nodes tracked | 13119 |
| Exit nodes | 2511 |
| Other relays | 10608 |
| New in window | 989 |

Sample (20 of 13119, source: Tor Project Onionoo):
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
| ClickFix | 318 | 36 | — |
| Kimsuky | 76 | 0 | — |
| cryptoscam | 45 | 33 | — |
| Vidar | 37 | 34 | T1555, T1071.001, T1567 |
| AiTM | 21 | 0 | — |
| Formbook | 17 | 0 | T1566.001, T1056.001, T1555, T1071.001, T1567 |
| Remcos | 16 | 0 | T1566.001, T1547.001, T1056.001, T1113, T1071.001, T1573 |
| ValleyRAT | 12 | 0 | — |
| infostealer | 8 | 0 | — |
| Mirai | 7 | 0 | T1498, T1071.001 |
| Magecart | 6 | 6 | — |
| GuLoader | 4 | 0 | T1027, T1059.005, T1055, T1105 |
| MustangPanda | 4 | 0 | — |
| QakBot | 4 | 0 | T1566.001, T1204.002, T1055, T1071.001, T1105, T1027, T1041 |
| Sliver | 4 | 0 | T1071.001, T1573, T1090, T1055 |
| Cobalt Strike | 3 | 0 | T1071.001, T1573, T1055, T1059.001, T1105, T1090 |
| Mispadu | 3 | 0 | — |
| Unknown malware | 3 | 0 | — |
| Evilginx | 2 | 0 | — |
| Hookbot | 2 | 0 | — |

## ATT&CK coverage (heuristic)

| Technique | Name | Tactics | Indicators |
| --- | --- | --- | --- |
| T1566 | Phishing | initial-access | 16446 |
| T1566.002 | Spearphishing Link | initial-access | 16446 |
| T1071.001 | Web Protocols | command-and-control | 52003 |
| T1573 | Encrypted Channel | command-and-control | 6148 |
| T1555 | Credentials from Password Stores | credential-access | 130 |
| T1567 | Exfiltration Over Web Service | exfiltration | 130 |
| T1552.001 | Credentials In Files | credential-access | 110 |
| T1486 | Data Encrypted for Impact | impact | 63 |
| T1490 | Inhibit System Recovery | impact | 63 |
| T1562.001 | Disable or Modify Tools | defense-evasion | 63 |
| T1056.001 | Keylogging | collection, credential-access | 62 |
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
| [`hxxps://mongi[.]com[.]tw/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fmongi.com.tw%2F) | url | — | openphish | — | 70 |
| [`hxxp://rkbagrointl[.]com/cloud/check/mail/index[.]html`](https://www.virustotal.com/gui/search/http%3A%2F%2Frkbagrointl.com%2Fcloud%2Fcheck%2Fmail%2Findex.html) | url | — | openphish | — | 70 |
| [`hxxp://rkbagrointl[.]com/cloud/check/mail/process[.]php`](https://www.virustotal.com/gui/search/http%3A%2F%2Frkbagrointl.com%2Fcloud%2Fcheck%2Fmail%2Fprocess.php) | url | — | openphish | — | 70 |
| [`hxxps://rbx[.]tg/hFs0fxj-`](https://www.virustotal.com/gui/search/https%3A%2F%2Frbx.tg%2FhFs0fxj-) | url | — | openphish | — | 70 |
| [`hxxps://www[.]instagramlogin99[.]blogspot[.]com/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fwww.instagramlogin99.blogspot.com%2F) | url | — | openphish | — | 70 |
| [`hxxp://www[.]roblox[.]ly/communities/1316633067/Robloxlular`](https://www.virustotal.com/gui/search/http%3A%2F%2Fwww.roblox.ly%2Fcommunities%2F1316633067%2FRobloxlular) | url | — | openphish | — | 70 |
| [`hxxps://gdfdcfv-anmxyzrc[.]4everland[.]app/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fgdfdcfv-anmxyzrc.4everland.app%2F) | url | — | openphish | — | 70 |
| [`hxxp://fgijidj[.]weebly[.]com/`](https://www.virustotal.com/gui/search/http%3A%2F%2Ffgijidj.weebly.com%2F) | url | — | openphish | — | 70 |
| [`hxxps://www[.]qbitship[.]com/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fwww.qbitship.com%2F) | url | — | openphish | — | 70 |
| [`hxxps://dtoneycpa[.]com/stapiacpa[.]html`](https://www.virustotal.com/gui/search/https%3A%2F%2Fdtoneycpa.com%2Fstapiacpa.html) | url | — | openphish | — | 70 |
| [`hxxp://mailservicexfinity-102196[.]weeblysite[.]com/`](https://www.virustotal.com/gui/search/http%3A%2F%2Fmailservicexfinity-102196.weeblysite.com%2F) | url | — | openphish | — | 70 |
| [`hxxps://imttokenn[.]cc/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fimttokenn.cc%2F) | url | — | openphish | — | 70 |
| [`hxxps://g5[.]lu/2mtda`](https://www.virustotal.com/gui/search/https%3A%2F%2Fg5.lu%2F2mtda) | url | — | openphish | — | 70 |
| [`hxxps://www[.]roblox[.]rw/games/100968599141301/4nn1s-PIace?privateServerLinkCode=714640859425335499420613227994495362633`](https://www.virustotal.com/gui/search/https%3A%2F%2Fwww.roblox.rw%2Fgames%2F100968599141301%2F4nn1s-PIace%3FprivateServerLinkCode%3D714640859425335499420613227994495362633) | url | — | openphish | — | 70 |
| [`hxxps://website-development-y6qa[.]bolt[.]host/#a[.]b@c`](https://www.virustotal.com/gui/search/https%3A%2F%2Fwebsite-development-y6qa.bolt.host%2F%23a.b%40c) | url | — | openphish | — | 70 |
| [`hxxps://amazon02222[.]blogspot[.]com/`](https://www.virustotal.com/gui/search/https%3A%2F%2Famazon02222.blogspot.com%2F) | url | — | openphish | — | 70 |
| [`hxxps://www[.]amazon02222[.]blogspot[.]com/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fwww.amazon02222.blogspot.com%2F) | url | — | openphish | — | 70 |
| [`hxxps://roblox[.]com[.]sy/games/8737899170/SQUISHY-Pet-Simulator-99?privateServerLinkCode=68675122082554590806434924665361`](https://www.virustotal.com/gui/search/https%3A%2F%2Froblox.com.sy%2Fgames%2F8737899170%2FSQUISHY-Pet-Simulator-99%3FprivateServerLinkCode%3D68675122082554590806434924665361) | url | — | openphish | — | 70 |
| [`hxxps://instagramincreasefollowers[.]blogspot[.]com/`](https://www.virustotal.com/gui/search/https%3A%2F%2Finstagramincreasefollowers.blogspot.com%2F) | url | — | openphish | — | 70 |
| [`hxxp://www[.]instagramincreasefollowers[.]blogspot[.]com/`](https://www.virustotal.com/gui/search/http%3A%2F%2Fwww.instagramincreasefollowers.blogspot.com%2F) | url | — | openphish | — | 70 |
| [`hxxps://if2bpo[.]com/monogram/filea/index[.]html`](https://www.virustotal.com/gui/search/https%3A%2F%2Fif2bpo.com%2Fmonogram%2Ffilea%2Findex.html) | url | — | openphish | — | 70 |
| [`hxxps://if2bpo[.]com/prosentry/fileb`](https://www.virustotal.com/gui/search/https%3A%2F%2Fif2bpo.com%2Fprosentry%2Ffileb) | url | — | openphish | — | 70 |
---

<sub>Generated by [threat-intel-pipeline](https://github.com/Enendugodwin/Threat-Intelligence-Platform) · Sources: URLhaus, Feodo Tracker, ThreatFox, Tor Project, AlienVault OTX · Indicators are defanged for safe display · Outputs: `dist/stix/bundle.json`, `dist/sigma/`, `dist/suricata/ti.rules`, `dist/iocs.csv`, `dist/tor/tor_nodes.txt` (published as the workflow artifact `threat-intel-output`).</sub>
