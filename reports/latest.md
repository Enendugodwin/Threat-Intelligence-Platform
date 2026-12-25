# Threat Intel Pulse — 2026-12-25

**Window:** last 7 days · **Generated:** 2026-12-25T18:52:31Z UTC

| Metric | Value |
| --- | --- |
| Indicators tracked | 70984 |
| New in window | 14330 |
| Malware families (annotated) | 20 |
| ATT&CK techniques (heuristic) | 23 |

## Feed health

| Feed | Indicators this run | Status |
| --- | --- | --- |
| feodo | 5 | ok |
| openphish | 297 | ok |
| circl | 314 | ok |
| tor | 10655 | ok |
| blocklist_de | 3000 | ok |
| binarydefense | 2000 | ok |
| greensnow | 1879 | ok |
| phishing_army | 3000 | ok |
| et_compromised | 1000 | ok |
| urlhaus_filter | 5000 | ok |
| tweetfeed | 2597 | ok |

## Indicators by type

| Type | Total | New |
| --- | --- | --- |
| ipv4 | 45791 | 8309 |
| url | 12859 | 4413 |
| domain | 7306 | 1186 |
| ipv6 | 3841 | 118 |
| sha256 | 961 | 250 |
| md5 | 226 | 54 |

## Tor relay / exit nodes

| Metric | Value |
| --- | --- |
| Nodes tracked | 13595 |
| Exit nodes | 2786 |
| Other relays | 10809 |
| New in window | 792 |

Sample (20 of 13595, source: Tor Project Onionoo):
- `1[.]161[.]139[.]48`
- `1[.]248[.]96[.]163`
- `1[.]34[.]44[.]234`
- `100[.]1[.]157[.]102`
- `100[.]1[.]74[.]22`
- `100[.]12[.]167[.]245`
- `100[.]2[.]63[.]41`
- `100[.]35[.]52[.]216`
- `100[.]35[.]68[.]51`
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
- `102[.]130[.]113[.]9`

Full list: `dist/tor/tor_nodes.txt` (in the `threat-intel-output` workflow artifact).
## Top malware families

| Family | Indicators | New | ATT&CK (heuristic) |
| --- | --- | --- | --- |
| ClickFix | 211 | 153 | — |
| ValleyRAT | 96 | 19 | — |
| Magecart | 91 | 0 | — |
| cryptoscam | 47 | 8 | — |
| Vidar | 37 | 0 | T1555, T1071.001, T1567 |
| Kimsuky | 36 | 2 | — |
| AiTM | 33 | 33 | — |
| AsyncRAT | 15 | 0 | T1566.001, T1547.001, T1056.001, T1113, T1071.001 |
| infostealer | 13 | 8 | — |
| DPRK | 9 | 0 | — |
| Mirai | 6 | 0 | T1498, T1071.001 |
| PHP2Shell | 4 | 0 | — |
| QakBot | 4 | 0 | T1566.001, T1204.002, T1055, T1071.001, T1105, T1027, T1041 |
| CobaltStrike | 3 | 0 | — |
| GuLoader | 2 | 0 | T1027, T1059.005, T1055, T1105 |
| Unknown malware | 2 | 0 | — |
| VShell | 2 | 0 | — |
| Bashlite | 1 | 0 | — |
| Cobalt Strike | 1 | 0 | T1071.001, T1573, T1055, T1059.001, T1105, T1090 |
| Emotet | 1 | 0 | T1566.001, T1204.002, T1059.005, T1547.001, T1071.001, T1105, T1027 |

## ATT&CK coverage (heuristic)

| Technique | Name | Tactics | Indicators |
| --- | --- | --- | --- |
| T1566 | Phishing | initial-access | 15198 |
| T1566.002 | Spearphishing Link | initial-access | 15198 |
| T1071.001 | Web Protocols | command-and-control | 54723 |
| T1573 | Encrypted Channel | command-and-control | 5798 |
| T1555 | Credentials from Password Stores | credential-access | 214 |
| T1567 | Exfiltration Over Web Service | exfiltration | 214 |
| T1552.001 | Credentials In Files | credential-access | 211 |
| T1056.001 | Keylogging | collection, credential-access | 156 |
| T1486 | Data Encrypted for Impact | impact | 30 |
| T1490 | Inhibit System Recovery | impact | 30 |
| T1562.001 | Disable or Modify Tools | defense-evasion | 30 |
| T1566.001 | Spearphishing Attachment | initial-access | 21 |
| T1547.001 | Registry Run Keys / Startup Folder | persistence, privilege-escalation | 16 |
| T1113 | Screen Capture | collection | 15 |
| T1105 | Ingress Tool Transfer | command-and-control | 10 |
| T1055 | Process Injection | defense-evasion, privilege-escalation | 9 |
| T1027 | Obfuscated Files or Information | defense-evasion | 8 |
| T1204.002 | Malicious File | execution | 8 |
| T1498 | Network Denial of Service | impact | 8 |
| T1041 | Exfiltration Over C2 Channel | exfiltration | 5 |
| T1059.005 | Visual Basic | execution | 3 |
| T1090 | Proxy | command-and-control | 2 |
| T1059.001 | PowerShell | execution | 1 |

## Notable new indicators

| Indicator (defanged) | Type | Family | Sources | First seen | Confidence |
| --- | --- | --- | --- | --- | --- |
| [`hxxps://hawaiiprize[.]com/akpbel/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fhawaiiprize.com%2Fakpbel%2F) | url | — | openphish, tweetfeed | 2026-12-19T20:13:31Z | 70 |
| [`hxxps://reviewonevent[.]shop/`](https://www.virustotal.com/gui/search/https%3A%2F%2Freviewonevent.shop%2F) | url | — | openphish | — | 70 |
| [`hxxp://melaniemcallister[.]com/PQJtkKCZjSG/2FEWg0AVc9BiRvJ90qD`](https://www.virustotal.com/gui/search/http%3A%2F%2Fmelaniemcallister.com%2FPQJtkKCZjSG%2F2FEWg0AVc9BiRvJ90qD) | url | — | openphish | — | 70 |
| [`hxxps://misaldodepuntos[.]click/bac[.]pa`](https://www.virustotal.com/gui/search/https%3A%2F%2Fmisaldodepuntos.click%2Fbac.pa) | url | — | openphish | — | 70 |
| [`hxxps://en-trezor-hardware-wallets[.]pages[.]dev/&quot;/&gt;Trezor`](https://www.virustotal.com/gui/search/https%3A%2F%2Fen-trezor-hardware-wallets.pages.dev%2F%26quot%3B%2F%26gt%3BTrezor) | url | — | openphish | — | 70 |
| [`hxxps://trzer-hardwere-walett-in[.]pages[.]dev/]Trezor`](https://www.virustotal.com/gui/search/https%3A%2F%2Ftrzer-hardwere-walett-in.pages.dev%2F%5DTrezor) | url | — | openphish | — | 70 |
| [`hxxps://steps-journeys6kj[.]swedencentral[.]cloudapp[.]azure[.]com/tracking/track[.]php`](https://www.virustotal.com/gui/search/https%3A%2F%2Fsteps-journeys6kj.swedencentral.cloudapp.azure.com%2Ftracking%2Ftrack.php) | url | — | openphish | — | 70 |
| [`hxxps://www[.]instagramlogin74[.]blogspot[.]com/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fwww.instagramlogin74.blogspot.com%2F) | url | — | openphish | — | 70 |
| [`hxxps://www[.]roblox[.]com[.]ss/users/9142844851/profile`](https://www.virustotal.com/gui/search/https%3A%2F%2Fwww.roblox.com.ss%2Fusers%2F9142844851%2Fprofile) | url | — | openphish | — | 70 |
| [`hxxps://mydpd[.]kmlfr[.]top/track-ch/#%252Findex`](https://www.virustotal.com/gui/search/https%3A%2F%2Fmydpd.kmlfr.top%2Ftrack-ch%2F%23%25252Findex) | url | — | openphish | — | 70 |
| [`hxxps://abholstatus-paket[.]com/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fabholstatus-paket.com%2F) | url | — | openphish | — | 70 |
| [`hxxps://cr1964[.]craftum[.]io/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fcr1964.craftum.io%2F) | url | — | openphish | — | 70 |
| [`hxxps://st91732[.]ispot[.]cc/e/index[.]php`](https://www.virustotal.com/gui/search/https%3A%2F%2Fst91732.ispot.cc%2Fe%2Findex.php) | url | — | openphish | — | 70 |
| [`hxxp://kiziltastur[.]com[.]tr/TTalbott/OLATHEKSI[.]html`](https://www.virustotal.com/gui/search/http%3A%2F%2Fkiziltastur.com.tr%2FTTalbott%2FOLATHEKSI.html) | url | — | openphish | — | 70 |
| [`hxxp://xfinityjiiiuriur[.]weebly[.]com/`](https://www.virustotal.com/gui/search/http%3A%2F%2Fxfinityjiiiuriur.weebly.com%2F) | url | — | openphish | — | 70 |
| [`hxxps://nt2072[.]craftum[.]io/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fnt2072.craftum.io%2F) | url | — | openphish | — | 70 |
| [`hxxps://gb5559[.]craftum[.]io/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fgb5559.craftum.io%2F) | url | — | openphish | — | 70 |
| [`hxxp://kejutanwhatsappakhirtahun2018[.]blogspot[.]com/`](https://www.virustotal.com/gui/search/http%3A%2F%2Fkejutanwhatsappakhirtahun2018.blogspot.com%2F) | url | — | openphish | — | 70 |
| [`hxxp://pxj[.]xvx[.]mybluehost[.]me/kv/o[.]html`](https://www.virustotal.com/gui/search/http%3A%2F%2Fpxj.xvx.mybluehost.me%2Fkv%2Fo.html) | url | — | openphish | — | 70 |
| [`hxxps://docs-advantech[.]com/?rid=t0FnP8s`](https://www.virustotal.com/gui/search/https%3A%2F%2Fdocs-advantech.com%2F%3Frid%3Dt0FnP8s) | url | — | openphish | — | 70 |
| [`hxxps://www[.]validatucuenta[.]com/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fwww.validatucuenta.com%2F) | url | — | openphish | — | 70 |
| [`hxxps://giang5272829-ops[.]github[.]io/gh-official1111111111/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fgiang5272829-ops.github.io%2Fgh-official1111111111%2F) | url | — | openphish | — | 70 |
| [`hxxps://www[.]roblox[.]com[.]gr/users/731759431437/profile`](https://www.virustotal.com/gui/search/https%3A%2F%2Fwww.roblox.com.gr%2Fusers%2F731759431437%2Fprofile) | url | — | openphish | — | 70 |
| [`hxxps://www[.]ledgerloginget[.]blogspot[.]com/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fwww.ledgerloginget.blogspot.com%2F) | url | — | openphish | — | 70 |
| [`hxxps://121ae3[.]rialona[.]at/stakings/`](https://www.virustotal.com/gui/search/https%3A%2F%2F121ae3.rialona.at%2Fstakings%2F) | url | — | openphish | — | 70 |
---

<sub>Generated by [threat-intel-pipeline](https://github.com/Enendugodwin/Threat-Intelligence-Platform) · Sources: URLhaus, Feodo Tracker, ThreatFox, Tor Project, AlienVault OTX · Indicators are defanged for safe display · Outputs: `dist/stix/bundle.json`, `dist/sigma/`, `dist/suricata/ti.rules`, `dist/iocs.csv`, `dist/tor/tor_nodes.txt` (published as the workflow artifact `threat-intel-output`).</sub>
