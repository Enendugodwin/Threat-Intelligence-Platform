# Threat Intel Pulse — 2026-12-24

**Window:** last 7 days · **Generated:** 2026-12-24T18:59:52Z UTC

| Metric | Value |
| --- | --- |
| Indicators tracked | 71199 |
| New in window | 14542 |
| Malware families (annotated) | 20 |
| ATT&CK techniques (heuristic) | 23 |

## Feed health

| Feed | Indicators this run | Status |
| --- | --- | --- |
| feodo | 5 | ok |
| openphish | 300 | ok |
| circl | 314 | ok |
| tor | 10653 | ok |
| blocklist_de | 3000 | ok |
| binarydefense | 2000 | ok |
| greensnow | 2000 | ok |
| phishing_army | 3000 | ok |
| et_compromised | 1000 | ok |
| urlhaus_filter | 5000 | ok |
| tweetfeed | 2447 | ok |

## Indicators by type

| Type | Total | New |
| --- | --- | --- |
| ipv4 | 45954 | 8305 |
| url | 13026 | 4627 |
| domain | 7193 | 1129 |
| ipv6 | 3838 | 144 |
| sha256 | 964 | 269 |
| md5 | 224 | 68 |

## Tor relay / exit nodes

| Metric | Value |
| --- | --- |
| Nodes tracked | 13602 |
| Exit nodes | 2790 |
| Other relays | 10812 |
| New in window | 821 |

Sample (20 of 13602, source: Tor Project Onionoo):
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
| ClickFix | 213 | 155 | — |
| ValleyRAT | 96 | 30 | — |
| Magecart | 91 | 5 | — |
| cryptoscam | 47 | 8 | — |
| Vidar | 37 | 0 | T1555, T1071.001, T1567 |
| Kimsuky | 36 | 2 | — |
| AiTM | 33 | 33 | — |
| AsyncRAT | 15 | 0 | T1566.001, T1547.001, T1056.001, T1113, T1071.001 |
| infostealer | 13 | 8 | — |
| DPRK | 9 | 0 | — |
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
| T1566 | Phishing | initial-access | 15521 |
| T1566.002 | Spearphishing Link | initial-access | 15521 |
| T1071.001 | Web Protocols | command-and-control | 54609 |
| T1573 | Encrypted Channel | command-and-control | 5954 |
| T1555 | Credentials from Password Stores | credential-access | 215 |
| T1567 | Exfiltration Over Web Service | exfiltration | 215 |
| T1552.001 | Credentials In Files | credential-access | 212 |
| T1056.001 | Keylogging | collection, credential-access | 153 |
| T1486 | Data Encrypted for Impact | impact | 31 |
| T1490 | Inhibit System Recovery | impact | 31 |
| T1562.001 | Disable or Modify Tools | defense-evasion | 31 |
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
| [`hxxp://www[.]hepislot88[.]co/`](https://www.virustotal.com/gui/search/http%3A%2F%2Fwww.hepislot88.co%2F) | url | — | openphish | — | 70 |
| [`hxxps://4sytelending[.]uk/feder[.]php`](https://www.virustotal.com/gui/search/https%3A%2F%2F4sytelending.uk%2Ffeder.php) | url | — | openphish | — | 70 |
| [`hxxp://kervmari-rulvuko-cu12[.]pages[.]dev/`](https://www.virustotal.com/gui/search/http%3A%2F%2Fkervmari-rulvuko-cu12.pages.dev%2F) | url | — | openphish | — | 70 |
| [`hxxp://sign-in-to-xfinity-7653[.]weebly[.]com/`](https://www.virustotal.com/gui/search/http%3A%2F%2Fsign-in-to-xfinity-7653.weebly.com%2F) | url | — | openphish | — | 70 |
| [`hxxps://achadinhosdablack[.]shop/produto/produto-82d07514b323/?utm_sourc`](https://www.virustotal.com/gui/search/https%3A%2F%2Fachadinhosdablack.shop%2Fproduto%2Fproduto-82d07514b323%2F%3Futm_sourc) | url | — | openphish | — | 70 |
| [`hxxps://gemiminngolig[.]gitbook[.]io/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fgemiminngolig.gitbook.io%2F) | url | — | openphish | — | 70 |
| [`hxxps://crowdergulf[.]399202[.]com/67ea5wb0AxNzRkYTZmMwAQAKYozreYuPqM1HuI8wne95484mMwAQAKYozreYuPqM1ZmMwAQAKYozra`](https://www.virustotal.com/gui/search/https%3A%2F%2Fcrowdergulf.399202.com%2F67ea5wb0AxNzRkYTZmMwAQAKYozreYuPqM1HuI8wne95484mMwAQAKYozreYuPqM1ZmMwAQAKYozra) | url | — | openphish | — | 70 |
| [`hxxps://www[.]pemenangshopee8[.]blogspot[.]com/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fwww.pemenangshopee8.blogspot.com%2F) | url | — | openphish | — | 70 |
| [`hxxp://ceratops[.]click/`](https://www.virustotal.com/gui/search/http%3A%2F%2Fceratops.click%2F) | url | — | openphish | — | 70 |
| [`hxxps://orbitdreamer[.]mobiletierphysiotherapie-lualhati[.]de/`](https://www.virustotal.com/gui/search/https%3A%2F%2Forbitdreamer.mobiletierphysiotherapie-lualhati.de%2F) | url | — | openphish | — | 70 |
| [`hxxps://cersop[.]click/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fcersop.click%2F) | url | — | openphish | — | 70 |
| [`hxxps://support-wallet-ledger-live-logincdn[.]vercel[.]app/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fsupport-wallet-ledger-live-logincdn.vercel.app%2F) | url | — | openphish | — | 70 |
| [`hxxps://dazlori-rulmuko-zavkelo-cu[.]pages[.]dev/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fdazlori-rulmuko-zavkelo-cu.pages.dev%2F) | url | — | openphish | — | 70 |
| [`hxxps://1stsaviourfinance[.]uk/feder[.]php`](https://www.virustotal.com/gui/search/https%3A%2F%2F1stsaviourfinance.uk%2Ffeder.php) | url | — | openphish | — | 70 |
| [`hxxps://8ufwi-ofa-0qpz-2gzm6-13122026-aa[.]pages[.]dev/`](https://www.virustotal.com/gui/search/https%3A%2F%2F8ufwi-ofa-0qpz-2gzm6-13122026-aa.pages.dev%2F) | url | — | openphish | — | 70 |
| [`hxxps://newsletter-info-a897[.]63061796[.]workers[.]dev/overview_library`](https://www.virustotal.com/gui/search/https%3A%2F%2Fnewsletter-info-a897.63061796.workers.dev%2Foverview_library) | url | — | openphish | — | 70 |
| [`hxxps://reminders-collection-6b18[.]63186967-1f6[.]workers[.]dev/overview_library`](https://www.virustotal.com/gui/search/https%3A%2F%2Freminders-collection-6b18.63186967-1f6.workers.dev%2Foverview_library) | url | — | openphish | — | 70 |
| [`hxxp://airadio[.]399202[.]com/`](https://www.virustotal.com/gui/search/http%3A%2F%2Fairadio.399202.com%2F) | url | — | openphish | — | 70 |
| [`hxxp://62mo9-4ug-njsc-v65yr-6vr[.]pages[.]dev/`](https://www.virustotal.com/gui/search/http%3A%2F%2F62mo9-4ug-njsc-v65yr-6vr.pages.dev%2F) | url | — | openphish | — | 70 |
| [`hxxp://velmorquazenthis-brundralexorium-qelplaventhis-zunxavor[.]pages[.]dev/`](https://www.virustotal.com/gui/search/http%3A%2F%2Fvelmorquazenthis-brundralexorium-qelplaventhis-zunxavor.pages.dev%2F) | url | — | openphish | — | 70 |
| [`hxxp://lorzavi-kxt-zenquro-r9t2hk41[.]pages[.]dev/`](https://www.virustotal.com/gui/search/http%3A%2F%2Florzavi-kxt-zenquro-r9t2hk41.pages.dev%2F) | url | — | openphish | — | 70 |
| [`hxxp://v05fk-g6n-43qw-u64r4-15122026-aa[.]pages[.]dev/`](https://www.virustotal.com/gui/search/http%3A%2F%2Fv05fk-g6n-43qw-u64r4-15122026-aa.pages.dev%2F) | url | — | openphish | — | 70 |
| [`hxxps://inb-5a15-b0qtg-ev18ti-80g[.]pages[.]dev/`](https://www.virustotal.com/gui/search/https%3A%2F%2Finb-5a15-b0qtg-ev18ti-80g.pages.dev%2F) | url | — | openphish | — | 70 |
---

<sub>Generated by [threat-intel-pipeline](https://github.com/Enendugodwin/Threat-Intelligence-Platform) · Sources: URLhaus, Feodo Tracker, ThreatFox, Tor Project, AlienVault OTX · Indicators are defanged for safe display · Outputs: `dist/stix/bundle.json`, `dist/sigma/`, `dist/suricata/ti.rules`, `dist/iocs.csv`, `dist/tor/tor_nodes.txt` (published as the workflow artifact `threat-intel-output`).</sub>
