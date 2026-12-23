# Threat Intel Pulse — 2026-12-23

**Window:** last 7 days · **Generated:** 2026-12-23T14:06:45Z UTC

| Metric | Value |
| --- | --- |
| Indicators tracked | 70049 |
| New in window | 15081 |
| Malware families (annotated) | 20 |
| ATT&CK techniques (heuristic) | 23 |

## Feed health

| Feed | Indicators this run | Status |
| --- | --- | --- |
| feodo | 5 | ok |
| openphish | 300 | ok |
| circl | 314 | ok |
| tor | 10685 | ok |
| blocklist_de | 3000 | ok |
| binarydefense | 2000 | ok |
| greensnow | 2000 | ok |
| phishing_army | 3000 | ok |
| et_compromised | 1000 | ok |
| urlhaus_filter | 5000 | ok |
| tweetfeed | 2226 | ok |

## Indicators by type

| Type | Total | New |
| --- | --- | --- |
| ipv4 | 45349 | 8511 |
| url | 12655 | 4940 |
| domain | 7062 | 1120 |
| ipv6 | 3831 | 161 |
| sha256 | 933 | 274 |
| md5 | 219 | 75 |

## Tor relay / exit nodes

| Metric | Value |
| --- | --- |
| Nodes tracked | 13546 |
| Exit nodes | 2788 |
| Other relays | 10758 |
| New in window | 875 |

Sample (20 of 13546, source: Tor Project Onionoo):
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
| infostealer | 12 | 7 | — |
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
| T1566 | Phishing | initial-access | 15265 |
| T1566.002 | Spearphishing Link | initial-access | 15265 |
| T1071.001 | Web Protocols | command-and-control | 53746 |
| T1573 | Encrypted Channel | command-and-control | 5846 |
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
| [`hxxps://akalabar[.]com[.]br/securedocs/open[.]adobe[.]html`](https://www.virustotal.com/gui/search/https%3A%2F%2Fakalabar.com.br%2Fsecuredocs%2Fopen.adobe.html) | url | — | openphish, tweetfeed | 2026-12-18T04:40:44Z | 70 |
| [`hxxps://bncs[.]co[.]mz/Adobe_R[.]html`](https://www.virustotal.com/gui/search/https%3A%2F%2Fbncs.co.mz%2FAdobe_R.html) | url | — | openphish, tweetfeed | 2026-12-18T03:50:49Z | 70 |
| [`hxxps://mimagyarok[.]hu/swisspass-2026/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fmimagyarok.hu%2Fswisspass-2026%2F) | url | — | openphish, tweetfeed | 2026-12-17T18:05:57Z | 70 |
| [`hxxps://citrusfor[.]icu/neodumpster/opd[.]html`](https://www.virustotal.com/gui/search/https%3A%2F%2Fcitrusfor.icu%2Fneodumpster%2Fopd.html) | url | — | openphish, tweetfeed | 2026-12-17T03:58:05Z | 70 |
| [`hxxps://neew-recoovery[.]id-id[.]net/P4`](https://www.virustotal.com/gui/search/https%3A%2F%2Fneew-recoovery.id-id.net%2FP4) | url | — | openphish | — | 70 |
| [`hxxps://neew-recoovery[.]id-id[.]net/P4/Proses1[.]php`](https://www.virustotal.com/gui/search/https%3A%2F%2Fneew-recoovery.id-id.net%2FP4%2FProses1.php) | url | — | openphish | — | 70 |
| [`hxxps://neew-recoovery[.]id-id[.]net/P4/Proses2[.]php`](https://www.virustotal.com/gui/search/https%3A%2F%2Fneew-recoovery.id-id.net%2FP4%2FProses2.php) | url | — | openphish | — | 70 |
| [`hxxps://neew-recoovery[.]id-id[.]net/P4/Cadangan[.]php`](https://www.virustotal.com/gui/search/https%3A%2F%2Fneew-recoovery.id-id.net%2FP4%2FCadangan.php) | url | — | openphish | — | 70 |
| [`hxxps://neew-recoovery[.]id-id[.]net/P4/Done[.]php`](https://www.virustotal.com/gui/search/https%3A%2F%2Fneew-recoovery.id-id.net%2FP4%2FDone.php) | url | — | openphish | — | 70 |
| [`hxxps://www[.]roblox[.]com[.]ss/users/8826134063/profile`](https://www.virustotal.com/gui/search/https%3A%2F%2Fwww.roblox.com.ss%2Fusers%2F8826134063%2Fprofile) | url | — | openphish | — | 70 |
| [`hxxps://dorkari-velzuko-zermani[.]pages[.]dev/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fdorkari-velzuko-zermani.pages.dev%2F) | url | — | openphish | — | 70 |
| [`hxxps://st-remservice[.]ru/apeasy`](https://www.virustotal.com/gui/search/https%3A%2F%2Fst-remservice.ru%2Fapeasy) | url | — | openphish | — | 70 |
| [`hxxps://dazkelo-velzari-cu12[.]pages[.]dev/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fdazkelo-velzari-cu12.pages.dev%2F) | url | — | openphish | — | 70 |
| [`hxxps://mydpd[.]opzhm[.]help/track-ch`](https://www.virustotal.com/gui/search/https%3A%2F%2Fmydpd.opzhm.help%2Ftrack-ch) | url | — | openphish | — | 70 |
| [`hxxp://17a39c34-e2bd-4eb4-8f4f-4a1d2f7496e5[.]atarimworker[.]dev/stores/page/8065B440-8FF1-4136-9D76-2252F86AE3F4`](https://www.virustotal.com/gui/search/http%3A%2F%2F17a39c34-e2bd-4eb4-8f4f-4a1d2f7496e5.atarimworker.dev%2Fstores%2Fpage%2F8065B440-8FF1-4136-9D76-2252F86AE3F4) | url | — | openphish | — | 70 |
| [`hxxps://realloginfacebook[.]blogspot[.]com/`](https://www.virustotal.com/gui/search/https%3A%2F%2Frealloginfacebook.blogspot.com%2F) | url | — | openphish | — | 70 |
| [`hxxp://www[.]realloginfacebook[.]blogspot[.]com/`](https://www.virustotal.com/gui/search/http%3A%2F%2Fwww.realloginfacebook.blogspot.com%2F) | url | — | openphish | — | 70 |
| [`hxxp://api[.]sxmyvip[.]com/`](https://www.virustotal.com/gui/search/http%3A%2F%2Fapi.sxmyvip.com%2F) | url | — | openphish | — | 70 |
| [`hxxps://f005[.]backblazeb2[.]com/file/007473002/index[.]html`](https://www.virustotal.com/gui/search/https%3A%2F%2Ff005.backblazeb2.com%2Ffile%2F007473002%2Findex.html) | url | — | openphish | — | 70 |
| [`hxxps://046928845170-4307434-igtpvxu-lw2r1qzmwmm7-npvoyt1x4gn4[.]pages[.]dev/`](https://www.virustotal.com/gui/search/https%3A%2F%2F046928845170-4307434-igtpvxu-lw2r1qzmwmm7-npvoyt1x4gn4.pages.dev%2F) | url | — | openphish | — | 70 |
| [`hxxp://17a39c34-e2bd-4eb4-8f4f-4a1d2f7496e5[.]atarimworker[.]dev/stores/page/6CB84381-6174-4614-8296-D569DCC03BF8`](https://www.virustotal.com/gui/search/http%3A%2F%2F17a39c34-e2bd-4eb4-8f4f-4a1d2f7496e5.atarimworker.dev%2Fstores%2Fpage%2F6CB84381-6174-4614-8296-D569DCC03BF8) | url | — | openphish | — | 70 |
| [`hxxp://17a39c34-e2bd-4eb4-8f4f-4a1d2f7496e5[.]atarimworker[.]dev/Best-Sellers-Health-Household-Personal-Care-Products/zgbs/hpc/3777891/ref=zg_bs_nav_hpc_1_120225718011`](https://www.virustotal.com/gui/search/http%3A%2F%2F17a39c34-e2bd-4eb4-8f4f-4a1d2f7496e5.atarimworker.dev%2FBest-Sellers-Health-Household-Personal-Care-Products%2Fzgbs%2Fhpc%2F3777891%2Fref%3Dzg_bs_nav_hpc_1_120225718011) | url | — | openphish | — | 70 |
| [`hxxps://security-server-stat-l4xl[.]bolt[.]host/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fsecurity-server-stat-l4xl.bolt.host%2F) | url | — | openphish | — | 70 |
| [`hxxps://www[.]shopee1184[.]blogspot[.]com/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fwww.shopee1184.blogspot.com%2F) | url | — | openphish | — | 70 |
---

<sub>Generated by [threat-intel-pipeline](https://github.com/Enendugodwin/Threat-Intelligence-Platform) · Sources: URLhaus, Feodo Tracker, ThreatFox, Tor Project, AlienVault OTX · Indicators are defanged for safe display · Outputs: `dist/stix/bundle.json`, `dist/sigma/`, `dist/suricata/ti.rules`, `dist/iocs.csv`, `dist/tor/tor_nodes.txt` (published as the workflow artifact `threat-intel-output`).</sub>
