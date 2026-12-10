# Threat Intel Pulse — 2026-12-10

**Window:** last 7 days · **Generated:** 2026-12-10T23:11:56Z UTC

| Metric | Value |
| --- | --- |
| Indicators tracked | 68223 |
| New in window | 14710 |
| Malware families (annotated) | 20 |
| ATT&CK techniques (heuristic) | 23 |

## Feed health

| Feed | Indicators this run | Status |
| --- | --- | --- |
| feodo | 5 | ok |
| openphish | 300 | ok |
| circl | 314 | ok |
| tor | 10722 | ok |
| blocklist_de | 3000 | ok |
| binarydefense | 858 | ok |
| greensnow | 2000 | ok |
| phishing_army | 3000 | ok |
| et_compromised | 1000 | ok |
| urlhaus_filter | 5000 | ok |
| tweetfeed | 2437 | ok |

## Indicators by type

| Type | Total | New |
| --- | --- | --- |
| ipv4 | 43735 | 8383 |
| url | 12286 | 4357 |
| domain | 7306 | 1402 |
| ipv6 | 3745 | 168 |
| sha256 | 953 | 336 |
| md5 | 198 | 64 |

## Tor relay / exit nodes

| Metric | Value |
| --- | --- |
| Nodes tracked | 13172 |
| Exit nodes | 2482 |
| Other relays | 10690 |
| New in window | 992 |

Sample (20 of 13172, source: Tor Project Onionoo):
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
| ClickFix | 316 | 32 | — |
| Kimsuky | 98 | 22 | — |
| Magecart | 76 | 74 | — |
| cryptoscam | 49 | 28 | — |
| Vidar | 37 | 6 | T1555, T1071.001, T1567 |
| AiTM | 21 | 0 | — |
| Formbook | 16 | 0 | T1566.001, T1056.001, T1555, T1071.001, T1567 |
| ValleyRAT | 15 | 3 | — |
| DPRK | 8 | 8 | — |
| Mirai | 7 | 0 | T1498, T1071.001 |
| Remcos | 6 | 0 | T1566.001, T1547.001, T1056.001, T1113, T1071.001, T1573 |
| infostealer | 6 | 0 | — |
| GuLoader | 4 | 0 | T1027, T1059.005, T1055, T1105 |
| MustangPanda | 4 | 0 | — |
| QakBot | 4 | 0 | T1566.001, T1204.002, T1055, T1071.001, T1105, T1027, T1041 |
| Sliver | 4 | 0 | T1071.001, T1573, T1090, T1055 |
| Cobalt Strike | 3 | 0 | T1071.001, T1573, T1055, T1059.001, T1105, T1090 |
| CobaltStrike | 3 | 3 | — |
| Mispadu | 3 | 0 | — |
| Unknown malware | 3 | 0 | — |

## ATT&CK coverage (heuristic)

| Technique | Name | Tactics | Indicators |
| --- | --- | --- | --- |
| T1566 | Phishing | initial-access | 15729 |
| T1566.002 | Spearphishing Link | initial-access | 15729 |
| T1071.001 | Web Protocols | command-and-control | 51457 |
| T1573 | Encrypted Channel | command-and-control | 5115 |
| T1555 | Credentials from Password Stores | credential-access | 128 |
| T1567 | Exfiltration Over Web Service | exfiltration | 128 |
| T1552.001 | Credentials In Files | credential-access | 109 |
| T1056.001 | Keylogging | collection, credential-access | 93 |
| T1566.001 | Spearphishing Attachment | initial-access | 28 |
| T1486 | Data Encrypted for Impact | impact | 18 |
| T1490 | Inhibit System Recovery | impact | 18 |
| T1562.001 | Disable or Modify Tools | defense-evasion | 18 |
| T1055 | Process Injection | defense-evasion, privilege-escalation | 16 |
| T1105 | Ingress Tool Transfer | command-and-control | 14 |
| T1027 | Obfuscated Files or Information | defense-evasion | 10 |
| T1204.002 | Malicious File | execution | 10 |
| T1498 | Network Denial of Service | impact | 9 |
| T1090 | Proxy | command-and-control | 7 |
| T1547.001 | Registry Run Keys / Startup Folder | persistence, privilege-escalation | 7 |
| T1113 | Screen Capture | collection | 6 |
| T1041 | Exfiltration Over C2 Channel | exfiltration | 5 |
| T1059.005 | Visual Basic | execution | 5 |
| T1059.001 | PowerShell | execution | 3 |

## Notable new indicators

| Indicator (defanged) | Type | Family | Sources | First seen | Confidence |
| --- | --- | --- | --- | --- | --- |
| [`hxxps://bombaygoldanddiamonds[.]com/homepage/drctpadobe[.]html`](https://www.virustotal.com/gui/search/https%3A%2F%2Fbombaygoldanddiamonds.com%2Fhomepage%2Fdrctpadobe.html) | url | — | openphish, tweetfeed | 2026-12-09T12:01:34Z | 70 |
| [`hxxps://docbolotov[.]ru/RED/madeinchina/madeinchina/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fdocbolotov.ru%2FRED%2Fmadeinchina%2Fmadeinchina%2F) | url | — | openphish, tweetfeed | 2026-12-07T12:10:25Z | 70 |
| [`hxxp://itm[.]ebay[.]co[.]uk[.]6e960cfc01e049[.]de/aw/eBayISAPIdll/01KGJ6AGTEYS8VNABTAH1DE3YS/7d2a13a39cbe24380978f354290c0/1`](https://www.virustotal.com/gui/search/http%3A%2F%2Fitm.ebay.co.uk.6e960cfc01e049.de%2Faw%2FeBayISAPIdll%2F01KGJ6AGTEYS8VNABTAH1DE3YS%2F7d2a13a39cbe24380978f354290c0%2F1) | url | — | openphish, tweetfeed | 2026-12-05T13:02:08Z | 70 |
| [`hxxps://institutoinfantil[.]com[.]br/wp-admin/acrbtinstall[.]html`](https://www.virustotal.com/gui/search/https%3A%2F%2Finstitutoinfantil.com.br%2Fwp-admin%2Facrbtinstall.html) | url | — | openphish, tweetfeed | 2026-12-04T08:49:34Z | 70 |
| [`hxxps://aramex[.]qj-track-au[.]com/`](https://www.virustotal.com/gui/search/https%3A%2F%2Faramex.qj-track-au.com%2F) | url | — | openphish | — | 70 |
| [`hxxp://aramex[.]qg-track-au[.]com/`](https://www.virustotal.com/gui/search/http%3A%2F%2Faramex.qg-track-au.com%2F) | url | — | openphish | — | 70 |
| [`hxxps://yh7746[.]craftum[.]io/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fyh7746.craftum.io%2F) | url | — | openphish | — | 70 |
| [`hxxp://www[.]pubgtoken[.]app/`](https://www.virustotal.com/gui/search/http%3A%2F%2Fwww.pubgtoken.app%2F) | url | — | openphish | — | 70 |
| [`hxxps://emaiolproactov[.]typedream[.]app/`](https://www.virustotal.com/gui/search/https%3A%2F%2Femaiolproactov.typedream.app%2F) | url | — | openphish | — | 70 |
| [`hxxps://flower-fin-4579[.]typedream[.]app/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fflower-fin-4579.typedream.app%2F) | url | — | openphish | — | 70 |
| [`hxxp://empowered-sheet-491205[.]framer[.]app/`](https://www.virustotal.com/gui/search/http%3A%2F%2Fempowered-sheet-491205.framer.app%2F) | url | — | openphish | — | 70 |
| [`hxxps://www[.]netflixclone-pratham[.]vercel[.]app/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fwww.netflixclone-pratham.vercel.app%2F) | url | — | openphish | — | 70 |
| [`hxxp://www[.]netflix-clone-lyart-mu[.]vercel[.]app/`](https://www.virustotal.com/gui/search/http%3A%2F%2Fwww.netflix-clone-lyart-mu.vercel.app%2F) | url | — | openphish | — | 70 |
| [`hxxps://www[.]netfilx-clone-av[.]vercel[.]app/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fwww.netfilx-clone-av.vercel.app%2F) | url | — | openphish | — | 70 |
| [`hxxps://www[.]new-netflix-eight[.]vercel[.]app/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fwww.new-netflix-eight.vercel.app%2F) | url | — | openphish | — | 70 |
| [`hxxps://www[.]netflix-clone-project-10[.]vercel[.]app/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fwww.netflix-clone-project-10.vercel.app%2F) | url | — | openphish | — | 70 |
| [`hxxp://1am1k2amaa[.]pages[.]dev/`](https://www.virustotal.com/gui/search/http%3A%2F%2F1am1k2amaa.pages.dev%2F) | url | — | openphish | — | 70 |
| [`hxxps://splendid-listening-905294[.]framer[.]app/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fsplendid-listening-905294.framer.app%2F) | url | — | openphish | — | 70 |
| [`hxxps://risa-2506[.]github[.]io/Amazon-Clone/orders[.]html`](https://www.virustotal.com/gui/search/https%3A%2F%2Frisa-2506.github.io%2FAmazon-Clone%2Forders.html) | url | — | openphish | — | 70 |
| [`hxxps://cs462343[.]tw1[.]ru/irs`](https://www.virustotal.com/gui/search/https%3A%2F%2Fcs462343.tw1.ru%2Firs) | url | — | openphish | — | 70 |
| [`hxxps://mnclk[.]com/css/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fmnclk.com%2Fcss%2F) | url | — | openphish | — | 70 |
| [`hxxps://comcastbhdj[.]weebly[.]com/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fcomcastbhdj.weebly.com%2F) | url | — | openphish | — | 70 |
| [`hxxp://roblox[.]com[.]ss/communities/363926328/SHOTERKETU-GIVEAWAYS-FREE-`](https://www.virustotal.com/gui/search/http%3A%2F%2Froblox.com.ss%2Fcommunities%2F363926328%2FSHOTERKETU-GIVEAWAYS-FREE-) | url | — | openphish | — | 70 |
| [`hxxps://yulmarn-biz-skarvund-tremqar[.]pages[.]dev/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fyulmarn-biz-skarvund-tremqar.pages.dev%2F) | url | — | openphish | — | 70 |
| [`hxxps://n52aw-f31-i4uf-wrxzy-03122026-aa[.]pages[.]dev/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fn52aw-f31-i4uf-wrxzy-03122026-aa.pages.dev%2F) | url | — | openphish | — | 70 |
---

<sub>Generated by [threat-intel-pipeline](https://github.com/Enendugodwin/Threat-Intelligence-Platform) · Sources: URLhaus, Feodo Tracker, ThreatFox, Tor Project, AlienVault OTX · Indicators are defanged for safe display · Outputs: `dist/stix/bundle.json`, `dist/sigma/`, `dist/suricata/ti.rules`, `dist/iocs.csv`, `dist/tor/tor_nodes.txt` (published as the workflow artifact `threat-intel-output`).</sub>
