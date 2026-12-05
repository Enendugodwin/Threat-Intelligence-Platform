# Threat Intel Pulse — 2026-12-05

**Window:** last 7 days · **Generated:** 2026-12-05T08:06:01Z UTC

| Metric | Value |
| --- | --- |
| Indicators tracked | 68655 |
| New in window | 13735 |
| Malware families (annotated) | 20 |
| ATT&CK techniques (heuristic) | 23 |

## Feed health

| Feed | Indicators this run | Status |
| --- | --- | --- |
| feodo | 5 | ok |
| openphish | 300 | ok |
| circl | 314 | ok |
| tor | 10696 | ok |
| blocklist_de | 3000 | ok |
| binarydefense | 511 | ok |
| greensnow | 2000 | ok |
| phishing_army | 3000 | ok |
| et_compromised | 630 | ok |
| urlhaus_filter | 5000 | ok |
| tweetfeed | 2151 | ok |

## Indicators by type

| Type | Total | New |
| --- | --- | --- |
| ipv4 | 43878 | 7834 |
| url | 12937 | 4164 |
| domain | 7093 | 1322 |
| ipv6 | 3746 | 167 |
| sha256 | 811 | 208 |
| md5 | 190 | 40 |

## Tor relay / exit nodes

| Metric | Value |
| --- | --- |
| Nodes tracked | 13100 |
| Exit nodes | 2514 |
| Other relays | 10586 |
| New in window | 993 |

Sample (20 of 13100, source: Tor Project Onionoo):
- `1[.]161[.]139[.]48`
- `1[.]248[.]96[.]163`
- `1[.]34[.]44[.]234`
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
| ClickFix | 346 | 32 | — |
| Kimsuky | 76 | 0 | — |
| Vidar | 58 | 37 | T1555, T1071.001, T1567 |
| Formbook | 57 | 0 | T1566.001, T1056.001, T1555, T1071.001, T1567 |
| cryptoscam | 50 | 29 | — |
| AiTM | 21 | 0 | — |
| Remcos | 19 | 0 | T1566.001, T1547.001, T1056.001, T1113, T1071.001, T1573 |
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
| Xworm | 3 | 0 | — |
| Evilginx | 2 | 0 | — |

## ATT&CK coverage (heuristic)

| Technique | Name | Tactics | Indicators |
| --- | --- | --- | --- |
| T1566 | Phishing | initial-access | 16785 |
| T1566.002 | Spearphishing Link | initial-access | 16785 |
| T1071.001 | Web Protocols | command-and-control | 50895 |
| T1573 | Encrypted Channel | command-and-control | 5681 |
| T1555 | Credentials from Password Stores | credential-access | 190 |
| T1567 | Exfiltration Over Web Service | exfiltration | 190 |
| T1552.001 | Credentials In Files | credential-access | 130 |
| T1056.001 | Keylogging | collection, credential-access | 100 |
| T1566.001 | Spearphishing Attachment | initial-access | 82 |
| T1486 | Data Encrypted for Impact | impact | 80 |
| T1490 | Inhibit System Recovery | impact | 80 |
| T1562.001 | Disable or Modify Tools | defense-evasion | 80 |
| T1547.001 | Registry Run Keys / Startup Folder | persistence, privilege-escalation | 20 |
| T1113 | Screen Capture | collection | 19 |
| T1055 | Process Injection | defense-evasion, privilege-escalation | 16 |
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
| [`hxxps://institutoinfantil[.]com[.]br/wp-admin/acrbtinstall[.]html`](https://www.virustotal.com/gui/search/https%3A%2F%2Finstitutoinfantil.com.br%2Fwp-admin%2Facrbtinstall.html) | url | — | openphish, tweetfeed | 2026-12-04T08:49:34Z | 70 |
| [`hxxp://apple-supportt[.]click/isignesp[.]php`](https://www.virustotal.com/gui/search/http%3A%2F%2Fapple-supportt.click%2Fisignesp.php) | url | — | openphish, tweetfeed | 2026-11-29T08:00:41Z | 70 |
| [`hxxp://f0undersfirm[.]com/home`](https://www.virustotal.com/gui/search/http%3A%2F%2Ff0undersfirm.com%2Fhome) | url | — | openphish | — | 70 |
| [`hxxps://www[.]hadiah-telkomsel95[.]blogspot[.]com/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fwww.hadiah-telkomsel95.blogspot.com%2F) | url | — | openphish | — | 70 |
| [`hxxps://hadiah-telkomsel95[.]blogspot[.]com/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fhadiah-telkomsel95.blogspot.com%2F) | url | — | openphish | — | 70 |
| [`hxxp://hadiah-ke2telkomsel1[.]blogspot[.]com/`](https://www.virustotal.com/gui/search/http%3A%2F%2Fhadiah-ke2telkomsel1.blogspot.com%2F) | url | — | openphish | — | 70 |
| [`hxxp://www[.]hadiah-ke2telkomsel1[.]blogspot[.]com/`](https://www.virustotal.com/gui/search/http%3A%2F%2Fwww.hadiah-ke2telkomsel1.blogspot.com%2F) | url | — | openphish | — | 70 |
| [`hxxp://hadiah-telkomsel4343[.]blogspot[.]com/`](https://www.virustotal.com/gui/search/http%3A%2F%2Fhadiah-telkomsel4343.blogspot.com%2F) | url | — | openphish | — | 70 |
| [`hxxp://5fbd3-4pl-ih6s-05yzn-20-10-2026-aa[.]pages[.]dev/`](https://www.virustotal.com/gui/search/http%3A%2F%2F5fbd3-4pl-ih6s-05yzn-20-10-2026-aa.pages.dev%2F) | url | — | openphish | — | 70 |
| [`hxxps://confirmarlogin365[.]yzz[.]me/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fconfirmarlogin365.yzz.me%2F) | url | — | openphish | — | 70 |
| [`hxxp://c0nf1rmessent3valid65[.]gt[.]tc/`](https://www.virustotal.com/gui/search/http%3A%2F%2Fc0nf1rmessent3valid65.gt.tc%2F) | url | — | openphish | — | 70 |
| [`hxxp://icb[.]lat/wd1/index[.]php`](https://www.virustotal.com/gui/search/http%3A%2F%2Ficb.lat%2Fwd1%2Findex.php) | url | — | openphish | — | 70 |
| [`hxxp://www[.]wrtyuuuu[.]weebly[.]com/`](https://www.virustotal.com/gui/search/http%3A%2F%2Fwww.wrtyuuuu.weebly.com%2F) | url | — | openphish | — | 70 |
| [`hxxp://aditya18633[.]github[.]io/First-project_Amazon-clone`](https://www.virustotal.com/gui/search/http%3A%2F%2Faditya18633.github.io%2FFirst-project_Amazon-clone) | url | — | openphish | — | 70 |
| [`hxxps://na-apple9[.]xyz/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fna-apple9.xyz%2F) | url | — | openphish | — | 70 |
| [`hxxp://na-apple11[.]xyz/`](https://www.virustotal.com/gui/search/http%3A%2F%2Fna-apple11.xyz%2F) | url | — | openphish | — | 70 |
| [`hxxps://na-apple12[.]xyz/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fna-apple12.xyz%2F) | url | — | openphish | — | 70 |
| [`hxxp://na-apple16[.]xyz/`](https://www.virustotal.com/gui/search/http%3A%2F%2Fna-apple16.xyz%2F) | url | — | openphish | — | 70 |
| [`hxxp://a-apple7[.]xyz/`](https://www.virustotal.com/gui/search/http%3A%2F%2Fa-apple7.xyz%2F) | url | — | openphish | — | 70 |
| [`hxxp://na-apple4[.]xyz/`](https://www.virustotal.com/gui/search/http%3A%2F%2Fna-apple4.xyz%2F) | url | — | openphish | — | 70 |
| [`hxxp://na-apple6[.]xyz/`](https://www.virustotal.com/gui/search/http%3A%2F%2Fna-apple6.xyz%2F) | url | — | openphish | — | 70 |
| [`hxxp://b-apple11[.]xyz/`](https://www.virustotal.com/gui/search/http%3A%2F%2Fb-apple11.xyz%2F) | url | — | openphish | — | 70 |
| [`hxxp://a-apple6[.]xyz/`](https://www.virustotal.com/gui/search/http%3A%2F%2Fa-apple6.xyz%2F) | url | — | openphish | — | 70 |
| [`hxxp://a-apple4[.]xyz/`](https://www.virustotal.com/gui/search/http%3A%2F%2Fa-apple4.xyz%2F) | url | — | openphish | — | 70 |
| [`hxxps://b-apple5[.]xyz/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fb-apple5.xyz%2F) | url | — | openphish | — | 70 |
---

<sub>Generated by [threat-intel-pipeline](https://github.com/Enendugodwin/Threat-Intelligence-Platform) · Sources: URLhaus, Feodo Tracker, ThreatFox, Tor Project, AlienVault OTX · Indicators are defanged for safe display · Outputs: `dist/stix/bundle.json`, `dist/sigma/`, `dist/suricata/ti.rules`, `dist/iocs.csv`, `dist/tor/tor_nodes.txt` (published as the workflow artifact `threat-intel-output`).</sub>
