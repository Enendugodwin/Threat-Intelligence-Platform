# Threat Intel Pulse — 2026-12-07

**Window:** last 7 days · **Generated:** 2026-12-07T08:38:52Z UTC

| Metric | Value |
| --- | --- |
| Indicators tracked | 69002 |
| New in window | 13841 |
| Malware families (annotated) | 20 |
| ATT&CK techniques (heuristic) | 23 |

## Feed health

| Feed | Indicators this run | Status |
| --- | --- | --- |
| feodo | 5 | ok |
| openphish | 300 | ok |
| circl | 314 | ok |
| tor | 10678 | ok |
| blocklist_de | 3000 | ok |
| binarydefense | 413 | ok |
| greensnow | 2000 | ok |
| phishing_army | 3000 | ok |
| et_compromised | 630 | ok |
| urlhaus_filter | 5000 | ok |
| tweetfeed | 2092 | ok |

## Indicators by type

| Type | Total | New |
| --- | --- | --- |
| ipv4 | 44400 | 7974 |
| url | 12729 | 4063 |
| domain | 7076 | 1317 |
| ipv6 | 3747 | 173 |
| sha256 | 866 | 272 |
| md5 | 184 | 42 |

## Tor relay / exit nodes

| Metric | Value |
| --- | --- |
| Nodes tracked | 13146 |
| Exit nodes | 2519 |
| Other relays | 10627 |
| New in window | 1006 |

Sample (20 of 13146, source: Tor Project Onionoo):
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
| ClickFix | 322 | 32 | — |
| Kimsuky | 76 | 0 | — |
| Formbook | 53 | 0 | T1566.001, T1056.001, T1555, T1071.001, T1567 |
| cryptoscam | 41 | 29 | — |
| Vidar | 38 | 34 | T1555, T1071.001, T1567 |
| AiTM | 21 | 0 | — |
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
| T1566 | Phishing | initial-access | 16474 |
| T1566.002 | Spearphishing Link | initial-access | 16474 |
| T1071.001 | Web Protocols | command-and-control | 51505 |
| T1573 | Encrypted Channel | command-and-control | 5933 |
| T1555 | Credentials from Password Stores | credential-access | 163 |
| T1567 | Exfiltration Over Web Service | exfiltration | 163 |
| T1552.001 | Credentials In Files | credential-access | 107 |
| T1056.001 | Keylogging | collection, credential-access | 93 |
| T1486 | Data Encrypted for Impact | impact | 79 |
| T1490 | Inhibit System Recovery | impact | 79 |
| T1562.001 | Disable or Modify Tools | defense-evasion | 79 |
| T1566.001 | Spearphishing Attachment | initial-access | 75 |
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
| [`hxxp://itm[.]ebay[.]co[.]uk[.]6e960cfc01e049[.]de/aw/eBayISAPIdll/01KGJ6AGTEYS8VNABTAH1DE3YS/7d2a13a39cbe24380978f354290c0/1`](https://www.virustotal.com/gui/search/http%3A%2F%2Fitm.ebay.co.uk.6e960cfc01e049.de%2Faw%2FeBayISAPIdll%2F01KGJ6AGTEYS8VNABTAH1DE3YS%2F7d2a13a39cbe24380978f354290c0%2F1) | url | — | openphish, tweetfeed | 2026-12-05T13:02:08Z | 70 |
| [`hxxps://institutoinfantil[.]com[.]br/wp-admin/acrbtinstall[.]html`](https://www.virustotal.com/gui/search/https%3A%2F%2Finstitutoinfantil.com.br%2Fwp-admin%2Facrbtinstall.html) | url | — | openphish, tweetfeed | 2026-12-04T08:49:34Z | 70 |
| [`hxxps://allegro[.]pl-oferta802389426[.]sbs/sony-alpha-6000-z-obiektywem-i-t/hsua8il`](https://www.virustotal.com/gui/search/https%3A%2F%2Fallegro.pl-oferta802389426.sbs%2Fsony-alpha-6000-z-obiektywem-i-t%2Fhsua8il) | url | — | openphish | — | 70 |
| [`hxxps://allegro[.]pl-oferta-9312-39123-342132-2312[.]sbs/sony-alpha-6000-z-obiektywem-i-t/hsua8il`](https://www.virustotal.com/gui/search/https%3A%2F%2Fallegro.pl-oferta-9312-39123-342132-2312.sbs%2Fsony-alpha-6000-z-obiektywem-i-t%2Fhsua8il) | url | — | openphish | — | 70 |
| [`hxxps://vinted[.]pl-oferta-9312-39123-342132-2312[.]sbs/sony-alpha-6000-z-obiektywem-i-t/hsua8il`](https://www.virustotal.com/gui/search/https%3A%2F%2Fvinted.pl-oferta-9312-39123-342132-2312.sbs%2Fsony-alpha-6000-z-obiektywem-i-t%2Fhsua8il) | url | — | openphish | — | 70 |
| [`hxxp://att-1079[.]weeblysite[.]com/`](https://www.virustotal.com/gui/search/http%3A%2F%2Fatt-1079.weeblysite.com%2F) | url | — | openphish | — | 70 |
| [`hxxp://smnx2-3zv-d9jo-i4jjt-05-10-2026-hh[.]pages[.]dev/`](https://www.virustotal.com/gui/search/http%3A%2F%2Fsmnx2-3zv-d9jo-i4jjt-05-10-2026-hh.pages.dev%2F) | url | — | openphish | — | 70 |
| [`hxxps://www[.]roblox[.]com[.]ss/communities/9523690897/vibesanctuary#!/about`](https://www.virustotal.com/gui/search/https%3A%2F%2Fwww.roblox.com.ss%2Fcommunities%2F9523690897%2Fvibesanctuary%23%21%2Fabout) | url | — | openphish | — | 70 |
| [`hxxp://lost-id-device[.]live/isignesp[.]php`](https://www.virustotal.com/gui/search/http%3A%2F%2Flost-id-device.live%2Fisignesp.php) | url | — | openphish | — | 70 |
| [`hxxp://mapa-lcloudslocalizador[.]click/isignesp[.]php`](https://www.virustotal.com/gui/search/http%3A%2F%2Fmapa-lcloudslocalizador.click%2Fisignesp.php) | url | — | openphish | — | 70 |
| [`hxxp://mapslocation-fmi[.]cfd/isignesp[.]php`](https://www.virustotal.com/gui/search/http%3A%2F%2Fmapslocation-fmi.cfd%2Fisignesp.php) | url | — | openphish | — | 70 |
| [`hxxp://www[.]hadiah-shopee589[.]blogspot[.]com/`](https://www.virustotal.com/gui/search/http%3A%2F%2Fwww.hadiah-shopee589.blogspot.com%2F) | url | — | openphish | — | 70 |
| [`hxxp://cf[.]780411[.]xyz/accessibility/microsoft-365`](https://www.virustotal.com/gui/search/http%3A%2F%2Fcf.780411.xyz%2Faccessibility%2Fmicrosoft-365) | url | — | openphish | — | 70 |
| [`hxxps://roblox[.]mq/users/3202088340/profilehttps://discord[.]gg/3tyQ9V2Vwz`](https://www.virustotal.com/gui/search/https%3A%2F%2Froblox.mq%2Fusers%2F3202088340%2Fprofilehttps%3A%2F%2Fdiscord.gg%2F3tyQ9V2Vwz) | url | — | openphish | — | 70 |
| [`hxxp://top-illuminate-854421[.]framer[.]app/`](https://www.virustotal.com/gui/search/http%3A%2F%2Ftop-illuminate-854421.framer.app%2F) | url | — | openphish | — | 70 |
| [`hxxps://mapslocation-fmi[.]cfd/isignesp[.]php/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fmapslocation-fmi.cfd%2Fisignesp.php%2F) | url | — | openphish | — | 70 |
| [`hxxps://35bar[.]anixas[.]at/info`](https://www.virustotal.com/gui/search/https%3A%2F%2F35bar.anixas.at%2Finfo) | url | — | openphish | — | 70 |
| [`hxxp://lost-id-device[.]live/isignesp[.]php/`](https://www.virustotal.com/gui/search/http%3A%2F%2Flost-id-device.live%2Fisignesp.php%2F) | url | — | openphish | — | 70 |
| [`hxxps://mapa-lcloudslocalizador[.]click/isignesp[.]php/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fmapa-lcloudslocalizador.click%2Fisignesp.php%2F) | url | — | openphish | — | 70 |
| [`hxxps://www[.]roblox[.]com[.]et/users/1371426575/profile`](https://www.virustotal.com/gui/search/https%3A%2F%2Fwww.roblox.com.et%2Fusers%2F1371426575%2Fprofile) | url | — | openphish | — | 70 |
| [`hxxp://app-suit-trezer[.]pages[.]dev/`](https://www.virustotal.com/gui/search/http%3A%2F%2Fapp-suit-trezer.pages.dev%2F) | url | — | openphish | — | 70 |
| [`hxxp://view-trezer-iostart-usa[.]pages[.]dev/`](https://www.virustotal.com/gui/search/http%3A%2F%2Fview-trezer-iostart-usa.pages.dev%2F) | url | — | openphish | — | 70 |
| [`hxxps://id3053[.]business-hub-agency[.]com/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fid3053.business-hub-agency.com%2F) | url | — | openphish | — | 70 |
| [`hxxps://id3053[.]business-hub-agency[.]com/readme[.]html`](https://www.virustotal.com/gui/search/https%3A%2F%2Fid3053.business-hub-agency.com%2Freadme.html) | url | — | openphish | — | 70 |
| [`hxxps://roblox[.]com[.]sy/games/134463334822167/?privateServerLinkCode=51962363404589466179898208589351`](https://www.virustotal.com/gui/search/https%3A%2F%2Froblox.com.sy%2Fgames%2F134463334822167%2F%3FprivateServerLinkCode%3D51962363404589466179898208589351) | url | — | openphish | — | 70 |
---

<sub>Generated by [threat-intel-pipeline](https://github.com/Enendugodwin/Threat-Intelligence-Platform) · Sources: URLhaus, Feodo Tracker, ThreatFox, Tor Project, AlienVault OTX · Indicators are defanged for safe display · Outputs: `dist/stix/bundle.json`, `dist/sigma/`, `dist/suricata/ti.rules`, `dist/iocs.csv`, `dist/tor/tor_nodes.txt` (published as the workflow artifact `threat-intel-output`).</sub>
