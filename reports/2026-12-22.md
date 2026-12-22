# Threat Intel Pulse — 2026-12-22

**Window:** last 7 days · **Generated:** 2026-12-22T00:51:12Z UTC

| Metric | Value |
| --- | --- |
| Indicators tracked | 70334 |
| New in window | 15346 |
| Malware families (annotated) | 20 |
| ATT&CK techniques (heuristic) | 23 |

## Feed health

| Feed | Indicators this run | Status |
| --- | --- | --- |
| feodo | 5 | ok |
| openphish | 300 | ok |
| circl | 314 | ok |
| tor | 10695 | ok |
| blocklist_de | 3000 | ok |
| binarydefense | 2000 | ok |
| greensnow | 2000 | ok |
| phishing_army | 3000 | ok |
| et_compromised | 1000 | ok |
| urlhaus_filter | 5000 | ok |
| tweetfeed | 1888 | ok |

## Indicators by type

| Type | Total | New |
| --- | --- | --- |
| ipv4 | 45965 | 9046 |
| url | 12353 | 4684 |
| domain | 7005 | 1087 |
| ipv6 | 3840 | 178 |
| sha256 | 976 | 284 |
| md5 | 195 | 67 |

## Tor relay / exit nodes

| Metric | Value |
| --- | --- |
| Nodes tracked | 13586 |
| Exit nodes | 2789 |
| Other relays | 10797 |
| New in window | 920 |

Sample (20 of 13586, source: Tor Project Onionoo):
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
| ClickFix | 232 | 159 | — |
| Magecart | 91 | 15 | — |
| ValleyRAT | 84 | 21 | — |
| cryptoscam | 47 | 8 | — |
| Kimsuky | 38 | 4 | — |
| Vidar | 37 | 0 | T1555, T1071.001, T1567 |
| AiTM | 29 | 29 | — |
| Formbook | 16 | 0 | T1566.001, T1056.001, T1555, T1071.001, T1567 |
| AsyncRAT | 15 | 2 | T1566.001, T1547.001, T1056.001, T1113, T1071.001 |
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
| Unknown malware | 2 | 0 | — |

## ATT&CK coverage (heuristic)

| Technique | Name | Tactics | Indicators |
| --- | --- | --- | --- |
| T1566 | Phishing | initial-access | 15068 |
| T1566.002 | Spearphishing Link | initial-access | 15068 |
| T1071.001 | Web Protocols | command-and-control | 54213 |
| T1573 | Encrypted Channel | command-and-control | 6139 |
| T1555 | Credentials from Password Stores | credential-access | 206 |
| T1567 | Exfiltration Over Web Service | exfiltration | 206 |
| T1552.001 | Credentials In Files | credential-access | 187 |
| T1056.001 | Keylogging | collection, credential-access | 157 |
| T1566.001 | Spearphishing Attachment | initial-access | 37 |
| T1486 | Data Encrypted for Impact | impact | 28 |
| T1490 | Inhibit System Recovery | impact | 28 |
| T1562.001 | Disable or Modify Tools | defense-evasion | 28 |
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
| [`hxxp://ew-uniswap[.]vercel[.]app/sell`](https://www.virustotal.com/gui/search/http%3A%2F%2Few-uniswap.vercel.app%2Fsell) | url | — | openphish | — | 70 |
| [`hxxps://velzari-kavmari-dazvori[.]pages[.]dev/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fvelzari-kavmari-dazvori.pages.dev%2F) | url | — | openphish | — | 70 |
| [`hxxps://velzani-dorkumo-kavmari[.]pages[.]dev/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fvelzani-dorkumo-kavmari.pages.dev%2F) | url | — | openphish | — | 70 |
| [`hxxps://super-duper-garbanzo[.]amarachiedom001[.]workers[.]dev/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fsuper-duper-garbanzo.amarachiedom001.workers.dev%2F) | url | — | openphish | — | 70 |
| [`hxxps://sp5ct12-kormelo-biz-1pv[.]pages[.]dev/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fsp5ct12-kormelo-biz-1pv.pages.dev%2F) | url | — | openphish | — | 70 |
| [`hxxps://aramex[.]track-qp[.]com/`](https://www.virustotal.com/gui/search/https%3A%2F%2Faramex.track-qp.com%2F) | url | — | openphish | — | 70 |
| [`hxxps://aramex[.]track-qu[.]com/`](https://www.virustotal.com/gui/search/https%3A%2F%2Faramex.track-qu.com%2F) | url | — | openphish | — | 70 |
| [`hxxps://aramex[.]track-qo[.]com/`](https://www.virustotal.com/gui/search/https%3A%2F%2Faramex.track-qo.com%2F) | url | — | openphish | — | 70 |
| [`hxxps://aramex[.]track-qf[.]com/`](https://www.virustotal.com/gui/search/https%3A%2F%2Faramex.track-qf.com%2F) | url | — | openphish | — | 70 |
| [`hxxps://garena-free-fire-k7f-roblox[.]en[.]programy[.]net[.]pl/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fgarena-free-fire-k7f-roblox.en.programy.net.pl%2F) | url | — | openphish | — | 70 |
| [`hxxps://alternatives-ideas-27dc[.]s2726[.]workers[.]dev/Social_Advertising_Appeals/`](https://www.virustotal.com/gui/search/https%3A%2F%2Falternatives-ideas-27dc.s2726.workers.dev%2FSocial_Advertising_Appeals%2F) | url | — | openphish | — | 70 |
| [`hxxps://rulzani-kervdelo-mavvori[.]pages[.]dev/`](https://www.virustotal.com/gui/search/https%3A%2F%2Frulzani-kervdelo-mavvori.pages.dev%2F) | url | — | openphish | — | 70 |
| [`hxxps://rulmuko-mavzelo-dazkari[.]pages[.]dev/`](https://www.virustotal.com/gui/search/https%3A%2F%2Frulmuko-mavzelo-dazkari.pages.dev%2F) | url | — | openphish | — | 70 |
| [`hxxps://cdpsx[.]eventzones[.]de/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fcdpsx.eventzones.de%2F) | url | — | openphish | — | 70 |
| [`hxxps://42[.]kk[.]iupouihb[.]icu/h5/`](https://www.virustotal.com/gui/search/https%3A%2F%2F42.kk.iupouihb.icu%2Fh5%2F) | url | — | openphish | — | 70 |
| [`hxxps://www[.]roblox[.]com[.]ss/users/7527030507/profile`](https://www.virustotal.com/gui/search/https%3A%2F%2Fwww.roblox.com.ss%2Fusers%2F7527030507%2Fprofile) | url | — | openphish | — | 70 |
| [`hxxps://www[.]roblox[.]com[.]ss/games/2753915549/Blox-Fruits?privateServerLinkCode=63379931244861459180892054754644`](https://www.virustotal.com/gui/search/https%3A%2F%2Fwww.roblox.com.ss%2Fgames%2F2753915549%2FBlox-Fruits%3FprivateServerLinkCode%3D63379931244861459180892054754644) | url | — | openphish | — | 70 |
| [`hxxps://shopee1184[.]blogspot[.]com/?m=1`](https://www.virustotal.com/gui/search/https%3A%2F%2Fshopee1184.blogspot.com%2F%3Fm%3D1) | url | — | openphish | — | 70 |
---

<sub>Generated by [threat-intel-pipeline](https://github.com/Enendugodwin/Threat-Intelligence-Platform) · Sources: URLhaus, Feodo Tracker, ThreatFox, Tor Project, AlienVault OTX · Indicators are defanged for safe display · Outputs: `dist/stix/bundle.json`, `dist/sigma/`, `dist/suricata/ti.rules`, `dist/iocs.csv`, `dist/tor/tor_nodes.txt` (published as the workflow artifact `threat-intel-output`).</sub>
