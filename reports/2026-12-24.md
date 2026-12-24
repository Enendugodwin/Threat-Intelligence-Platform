# Threat Intel Pulse — 2026-12-24

**Window:** last 7 days · **Generated:** 2026-12-24T06:26:56Z UTC

| Metric | Value |
| --- | --- |
| Indicators tracked | 71112 |
| New in window | 14210 |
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
| binarydefense | 2000 | ok |
| greensnow | 2000 | ok |
| phishing_army | 3000 | ok |
| et_compromised | 1000 | ok |
| urlhaus_filter | 5000 | ok |
| tweetfeed | 2099 | ok |

## Indicators by type

| Type | Total | New |
| --- | --- | --- |
| ipv4 | 45975 | 7995 |
| url | 12983 | 4635 |
| domain | 7140 | 1094 |
| ipv6 | 3840 | 141 |
| sha256 | 952 | 271 |
| md5 | 222 | 74 |

## Tor relay / exit nodes

| Metric | Value |
| --- | --- |
| Nodes tracked | 13624 |
| Exit nodes | 2792 |
| Other relays | 10832 |
| New in window | 812 |

Sample (20 of 13624, source: Tor Project Onionoo):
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
| ClickFix | 213 | 157 | — |
| Magecart | 91 | 11 | — |
| ValleyRAT | 91 | 26 | — |
| cryptoscam | 47 | 8 | — |
| Vidar | 37 | 0 | T1555, T1071.001, T1567 |
| Kimsuky | 34 | 0 | — |
| AiTM | 33 | 33 | — |
| AsyncRAT | 15 | 0 | T1566.001, T1547.001, T1056.001, T1113, T1071.001 |
| infostealer | 13 | 8 | — |
| DPRK | 9 | 1 | — |
| Mirai | 6 | 0 | T1498, T1071.001 |
| PHP2Shell | 4 | 4 | — |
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
| T1566 | Phishing | initial-access | 15631 |
| T1566.002 | Spearphishing Link | initial-access | 15631 |
| T1071.001 | Web Protocols | command-and-control | 54424 |
| T1573 | Encrypted Channel | command-and-control | 5957 |
| T1555 | Credentials from Password Stores | credential-access | 214 |
| T1567 | Exfiltration Over Web Service | exfiltration | 214 |
| T1552.001 | Credentials In Files | credential-access | 211 |
| T1056.001 | Keylogging | collection, credential-access | 152 |
| T1486 | Data Encrypted for Impact | impact | 29 |
| T1490 | Inhibit System Recovery | impact | 29 |
| T1562.001 | Disable or Modify Tools | defense-evasion | 29 |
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
| [`hxxps://bncs[.]co[.]mz/Adobe_R[.]html`](https://www.virustotal.com/gui/search/https%3A%2F%2Fbncs.co.mz%2FAdobe_R.html) | url | — | openphish, tweetfeed | 2026-12-18T03:50:49Z | 70 |
| [`hxxps://mimagyarok[.]hu/swisspass-2026/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fmimagyarok.hu%2Fswisspass-2026%2F) | url | — | openphish, tweetfeed | 2026-12-17T18:05:57Z | 70 |
| [`hxxps://signin[.]broker/E[.]2s-8W0iYO7mg0g?/link?url=d42cf86bz535433d4918f6725dca3821r_348756293`](https://www.virustotal.com/gui/search/https%3A%2F%2Fsignin.broker%2FE.2s-8W0iYO7mg0g%3F%2Flink%3Furl%3Dd42cf86bz535433d4918f6725dca3821r_348756293) | url | — | openphish | — | 70 |
| [`hxxps://wwwhg1717[.]com/index[.]html`](https://www.virustotal.com/gui/search/https%3A%2F%2Fwwwhg1717.com%2Findex.html) | url | — | openphish | — | 70 |
| [`hxxps://m365-uni-jena[.]de/app/UWTbFR8b7CmAXYMFXwwwdK`](https://www.virustotal.com/gui/search/https%3A%2F%2Fm365-uni-jena.de%2Fapp%2FUWTbFR8b7CmAXYMFXwwwdK) | url | — | openphish | — | 70 |
| [`hxxp://whatsapp[.]my[.]canvasite[.]cn/`](https://www.virustotal.com/gui/search/http%3A%2F%2Fwhatsapp.my.canvasite.cn%2F) | url | — | openphish | — | 70 |
| [`hxxps://undianshopee2024[.]blogspot[.]com/?m=1`](https://www.virustotal.com/gui/search/https%3A%2F%2Fundianshopee2024.blogspot.com%2F%3Fm%3D1) | url | — | openphish | — | 70 |
| [`hxxps://sistemadeemissao[.]com/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fsistemadeemissao.com%2F) | url | — | openphish | — | 70 |
| [`hxxp://ads30[.]business-partner-center[.]com/`](https://www.virustotal.com/gui/search/http%3A%2F%2Fads30.business-partner-center.com%2F) | url | — | openphish | — | 70 |
| [`hxxp://ads24[.]business-partner-center[.]com/`](https://www.virustotal.com/gui/search/http%3A%2F%2Fads24.business-partner-center.com%2F) | url | — | openphish | — | 70 |
| [`hxxps://b365z[.]com/server/php/libs/vendors/OAuth2/ClientAssertionType`](https://www.virustotal.com/gui/search/https%3A%2F%2Fb365z.com%2Fserver%2Fphp%2Flibs%2Fvendors%2FOAuth2%2FClientAssertionType) | url | — | openphish | — | 70 |
| [`hxxp://www[.]mfab[.]hu/artworks/10478/`](https://www.virustotal.com/gui/search/http%3A%2F%2Fwww.mfab.hu%2Fartworks%2F10478%2F) | url | — | openphish | — | 70 |
| [`hxxps://b365z[.]com/browser/page3[.]html`](https://www.virustotal.com/gui/search/https%3A%2F%2Fb365z.com%2Fbrowser%2Fpage3.html) | url | — | openphish | — | 70 |
| [`hxxps://b365z[.]com/applet`](https://www.virustotal.com/gui/search/https%3A%2F%2Fb365z.com%2Fapplet) | url | — | openphish | — | 70 |
| [`hxxp://www[.]mobilelegendsbangbang[.]blogspot[.]com/`](https://www.virustotal.com/gui/search/http%3A%2F%2Fwww.mobilelegendsbangbang.blogspot.com%2F) | url | — | openphish | — | 70 |
| [`hxxp://pt-shopee4799[.]blogspot[.]com/?m=1`](https://www.virustotal.com/gui/search/http%3A%2F%2Fpt-shopee4799.blogspot.com%2F%3Fm%3D1) | url | — | openphish | — | 70 |
| [`hxxps://qenvaro-mpt-zulfani-k6x5pe83[.]pages[.]dev/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fqenvaro-mpt-zulfani-k6x5pe83.pages.dev%2F) | url | — | openphish | — | 70 |
| [`hxxp://ledger-live-desktop[.]square[.]site/`](https://www.virustotal.com/gui/search/http%3A%2F%2Fledger-live-desktop.square.site%2F) | url | — | openphish | — | 70 |
| [`hxxps://b365z[.]com/th`](https://www.virustotal.com/gui/search/https%3A%2F%2Fb365z.com%2Fth) | url | — | openphish | — | 70 |
| [`hxxps://b365z[.]com/buffer/cuid[.]php`](https://www.virustotal.com/gui/search/https%3A%2F%2Fb365z.com%2Fbuffer%2Fcuid.php) | url | — | openphish | — | 70 |
| [`hxxps://reminders-timeline-19a4[.]62826877[.]workers[.]dev/Policy_Violation/`](https://www.virustotal.com/gui/search/https%3A%2F%2Freminders-timeline-19a4.62826877.workers.dev%2FPolicy_Violation%2F) | url | — | openphish | — | 70 |
| [`hxxps://meta-micro[.]pages[.]dev/appeal_form`](https://www.virustotal.com/gui/search/https%3A%2F%2Fmeta-micro.pages.dev%2Fappeal_form) | url | — | openphish | — | 70 |
| [`hxxps://meta-micro[.]pages[.]dev/rtyu-iopj-qewr-thjm/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fmeta-micro.pages.dev%2Frtyu-iopj-qewr-thjm%2F) | url | — | openphish | — | 70 |
| [`hxxps://meta-micro[.]pages[.]dev/appeals/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fmeta-micro.pages.dev%2Fappeals%2F) | url | — | openphish | — | 70 |
---

<sub>Generated by [threat-intel-pipeline](https://github.com/Enendugodwin/Threat-Intelligence-Platform) · Sources: URLhaus, Feodo Tracker, ThreatFox, Tor Project, AlienVault OTX · Indicators are defanged for safe display · Outputs: `dist/stix/bundle.json`, `dist/sigma/`, `dist/suricata/ti.rules`, `dist/iocs.csv`, `dist/tor/tor_nodes.txt` (published as the workflow artifact `threat-intel-output`).</sub>
