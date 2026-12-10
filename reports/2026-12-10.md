# Threat Intel Pulse — 2026-12-10

**Window:** last 7 days · **Generated:** 2026-12-10T03:23:17Z UTC

| Metric | Value |
| --- | --- |
| Indicators tracked | 68639 |
| New in window | 14970 |
| Malware families (annotated) | 20 |
| ATT&CK techniques (heuristic) | 23 |

## Feed health

| Feed | Indicators this run | Status |
| --- | --- | --- |
| feodo | 5 | ok |
| openphish | 300 | ok |
| circl | 314 | ok |
| tor | 10725 | ok |
| blocklist_de | 3000 | ok |
| binarydefense | 858 | ok |
| greensnow | 2000 | ok |
| phishing_army | 3000 | ok |
| et_compromised | 1000 | ok |
| urlhaus_filter | 5000 | ok |
| tweetfeed | 2128 | ok |

## Indicators by type

| Type | Total | New |
| --- | --- | --- |
| ipv4 | 44013 | 8570 |
| url | 12481 | 4381 |
| domain | 7274 | 1464 |
| ipv6 | 3738 | 162 |
| sha256 | 933 | 331 |
| md5 | 200 | 62 |

## Tor relay / exit nodes

| Metric | Value |
| --- | --- |
| Nodes tracked | 13148 |
| Exit nodes | 2491 |
| Other relays | 10657 |
| New in window | 989 |

Sample (20 of 13148, source: Tor Project Onionoo):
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
| ClickFix | 316 | 34 | — |
| Kimsuky | 98 | 22 | — |
| Magecart | 76 | 76 | — |
| cryptoscam | 49 | 33 | — |
| Vidar | 37 | 6 | T1555, T1071.001, T1567 |
| AiTM | 21 | 0 | — |
| Formbook | 16 | 0 | T1566.001, T1056.001, T1555, T1071.001, T1567 |
| ValleyRAT | 12 | 0 | — |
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
| Xworm | 3 | 1 | — |

## ATT&CK coverage (heuristic)

| Technique | Name | Tactics | Indicators |
| --- | --- | --- | --- |
| T1566 | Phishing | initial-access | 15966 |
| T1566.002 | Spearphishing Link | initial-access | 15966 |
| T1071.001 | Web Protocols | command-and-control | 51630 |
| T1573 | Encrypted Channel | command-and-control | 5214 |
| T1555 | Credentials from Password Stores | credential-access | 125 |
| T1567 | Exfiltration Over Web Service | exfiltration | 125 |
| T1552.001 | Credentials In Files | credential-access | 106 |
| T1056.001 | Keylogging | collection, credential-access | 71 |
| T1566.001 | Spearphishing Attachment | initial-access | 28 |
| T1055 | Process Injection | defense-evasion, privilege-escalation | 16 |
| T1486 | Data Encrypted for Impact | impact | 15 |
| T1490 | Inhibit System Recovery | impact | 15 |
| T1562.001 | Disable or Modify Tools | defense-evasion | 15 |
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
| [`hxxp://roblox[.]ly/communities/1371631068/xias-hood`](https://www.virustotal.com/gui/search/http%3A%2F%2Froblox.ly%2Fcommunities%2F1371631068%2Fxias-hood) | url | — | openphish | — | 70 |
| [`hxxps://wvvw--roblox[.]com/users/703448677/profile`](https://www.virustotal.com/gui/search/https%3A%2F%2Fwvvw--roblox.com%2Fusers%2F703448677%2Fprofile) | url | — | openphish | — | 70 |
| [`hxxps://apps-talktalk-co-uk-appsuite[.]framer[.]ai/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fapps-talktalk-co-uk-appsuite.framer.ai%2F) | url | — | openphish | — | 70 |
| [`hxxps://security-server-stat-e8il[.]bolt[.]host/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fsecurity-server-stat-e8il.bolt.host%2F) | url | — | openphish | — | 70 |
| [`hxxp://cerozai[.]lol/`](https://www.virustotal.com/gui/search/http%3A%2F%2Fcerozai.lol%2F) | url | — | openphish | — | 70 |
| [`hxxp://cof-ddrp-t4u-q84uo-fzxxy[.]pages[.]dev/`](https://www.virustotal.com/gui/search/http%3A%2F%2Fcof-ddrp-t4u-q84uo-fzxxy.pages.dev%2F) | url | — | openphish | — | 70 |
| [`hxxps://mongo-db-amazon-clone-w1eu[.]vercel[.]app/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fmongo-db-amazon-clone-w1eu.vercel.app%2F) | url | — | openphish | — | 70 |
| [`hxxp://www[.]mongo-db-amazon-clone-w1eu[.]vercel[.]app/`](https://www.virustotal.com/gui/search/http%3A%2F%2Fwww.mongo-db-amazon-clone-w1eu.vercel.app%2F) | url | — | openphish | — | 70 |
| [`hxxps://inicio-anular-solicitud[.]lxi[.]be/`](https://www.virustotal.com/gui/search/https%3A%2F%2Finicio-anular-solicitud.lxi.be%2F) | url | — | openphish | — | 70 |
| [`hxxps://powered[.]steamcommunite[.]com/profile/76561116233252110`](https://www.virustotal.com/gui/search/https%3A%2F%2Fpowered.steamcommunite.com%2Fprofile%2F76561116233252110) | url | — | openphish | — | 70 |
| [`hxxps://nvidia-global-head[.]us-sea-1[.]linodeobjects[.]com/index[.]html`](https://www.virustotal.com/gui/search/https%3A%2F%2Fnvidia-global-head.us-sea-1.linodeobjects.com%2Findex.html) | url | — | openphish | — | 70 |
| [`hxxps://magazines-vehicles-url-silver[.]trycloudflare[.]com/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fmagazines-vehicles-url-silver.trycloudflare.com%2F) | url | — | openphish | — | 70 |
| [`hxxps://mtmskchrpmxtnsion[.]gitbook[.]io/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fmtmskchrpmxtnsion.gitbook.io%2F) | url | — | openphish | — | 70 |
| [`hxxp://www[.]softbanana[.]online/Norwesco/nor[.]html`](https://www.virustotal.com/gui/search/http%3A%2F%2Fwww.softbanana.online%2FNorwesco%2Fnor.html) | url | — | openphish | — | 70 |
| [`hxxps://spotifypremiumm[.]com[.]in/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fspotifypremiumm.com.in%2F) | url | — | openphish | — | 70 |
| [`hxxps://www[.]roblox[.]com[.]ss/games/127764019442807/Fame-20?privateServerLinkCode=44971076919986586143681178530162`](https://www.virustotal.com/gui/search/https%3A%2F%2Fwww.roblox.com.ss%2Fgames%2F127764019442807%2FFame-20%3FprivateServerLinkCode%3D44971076919986586143681178530162) | url | — | openphish | — | 70 |
| [`hxxps://olx[.]pl-oferta8219319391[.]sbs/boss-kurtka-zimowa-meska/1`](https://www.virustotal.com/gui/search/https%3A%2F%2Folx.pl-oferta8219319391.sbs%2Fboss-kurtka-zimowa-meska%2F1) | url | — | openphish | — | 70 |
| [`hxxps://olx[.]pl-oferta8219319391[.]sbs/karta-graficzna-geforce-rtx-3060/1`](https://www.virustotal.com/gui/search/https%3A%2F%2Folx.pl-oferta8219319391.sbs%2Fkarta-graficzna-geforce-rtx-3060%2F1) | url | — | openphish | — | 70 |
| [`hxxps://netflix-clone-ahpn[.]vercel[.]app/latest`](https://www.virustotal.com/gui/search/https%3A%2F%2Fnetflix-clone-ahpn.vercel.app%2Flatest) | url | — | openphish | — | 70 |
| [`hxxp://utfgg-e5d-gnf6-a2s6n-22-11-2026-aa[.]pages[.]dev/`](https://www.virustotal.com/gui/search/http%3A%2F%2Futfgg-e5d-gnf6-a2s6n-22-11-2026-aa.pages.dev%2F) | url | — | openphish | — | 70 |
| [`hxxp://netflix-angular[.]pages[.]dev/`](https://www.virustotal.com/gui/search/http%3A%2F%2Fnetflix-angular.pages.dev%2F) | url | — | openphish | — | 70 |
---

<sub>Generated by [threat-intel-pipeline](https://github.com/Enendugodwin/Threat-Intelligence-Platform) · Sources: URLhaus, Feodo Tracker, ThreatFox, Tor Project, AlienVault OTX · Indicators are defanged for safe display · Outputs: `dist/stix/bundle.json`, `dist/sigma/`, `dist/suricata/ti.rules`, `dist/iocs.csv`, `dist/tor/tor_nodes.txt` (published as the workflow artifact `threat-intel-output`).</sub>
