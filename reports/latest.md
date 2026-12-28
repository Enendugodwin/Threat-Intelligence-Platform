# Threat Intel Pulse — 2026-12-28

**Window:** last 7 days · **Generated:** 2026-12-28T07:02:19Z UTC

| Metric | Value |
| --- | --- |
| Indicators tracked | 69753 |
| New in window | 12960 |
| Malware families (annotated) | 20 |
| ATT&CK techniques (heuristic) | 23 |

## Feed health

| Feed | Indicators this run | Status |
| --- | --- | --- |
| feodo | 5 | ok |
| openphish | 235 | ok |
| circl | 314 | ok |
| tor | 10657 | ok |
| blocklist_de | 3000 | ok |
| binarydefense | 2000 | ok |
| greensnow | 2000 | ok |
| phishing_army | 3000 | ok |
| et_compromised | 1000 | ok |
| urlhaus_filter | 5000 | ok |
| tweetfeed | 1891 | ok |

## Indicators by type

| Type | Total | New |
| --- | --- | --- |
| ipv4 | 45314 | 7643 |
| url | 12174 | 3809 |
| domain | 7265 | 1136 |
| ipv6 | 3844 | 123 |
| sha256 | 930 | 195 |
| md5 | 226 | 54 |

## Tor relay / exit nodes

| Metric | Value |
| --- | --- |
| Nodes tracked | 13534 |
| Exit nodes | 2793 |
| Other relays | 10741 |
| New in window | 766 |

Sample (20 of 13534, source: Tor Project Onionoo):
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
- `100[.]8[.]53[.]175`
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
| ClickFix | 207 | 19 | — |
| ValleyRAT | 96 | 19 | — |
| Magecart | 91 | 0 | — |
| cryptoscam | 43 | 0 | — |
| Kimsuky | 36 | 2 | — |
| AiTM | 33 | 4 | — |
| AsyncRAT | 15 | 0 | T1566.001, T1547.001, T1056.001, T1113, T1071.001 |
| infostealer | 13 | 8 | — |
| DPRK | 9 | 0 | — |
| Mirai | 6 | 0 | T1498, T1071.001 |
| Vidar | 6 | 0 | T1555, T1071.001, T1567 |
| PHP2Shell | 4 | 0 | — |
| QakBot | 4 | 0 | T1566.001, T1204.002, T1055, T1071.001, T1105, T1027, T1041 |
| CobaltStrike | 3 | 0 | — |
| Unknown malware | 2 | 0 | — |
| VShell | 2 | 0 | — |
| Bashlite | 1 | 0 | — |
| Cobalt Strike | 1 | 0 | T1071.001, T1573, T1055, T1059.001, T1105, T1090 |
| Emotet | 1 | 0 | T1566.001, T1204.002, T1059.005, T1547.001, T1071.001, T1105, T1027 |
| Sliver | 1 | 0 | T1071.001, T1573, T1090, T1055 |

## ATT&CK coverage (heuristic)

| Technique | Name | Tactics | Indicators |
| --- | --- | --- | --- |
| T1566 | Phishing | initial-access | 14644 |
| T1566.002 | Spearphishing Link | initial-access | 14644 |
| T1071.001 | Web Protocols | command-and-control | 54069 |
| T1573 | Encrypted Channel | command-and-control | 5691 |
| T1552.001 | Credentials In Files | credential-access | 184 |
| T1555 | Credentials from Password Stores | credential-access | 184 |
| T1567 | Exfiltration Over Web Service | exfiltration | 184 |
| T1056.001 | Keylogging | collection, credential-access | 164 |
| T1486 | Data Encrypted for Impact | impact | 29 |
| T1490 | Inhibit System Recovery | impact | 29 |
| T1562.001 | Disable or Modify Tools | defense-evasion | 29 |
| T1566.001 | Spearphishing Attachment | initial-access | 21 |
| T1547.001 | Registry Run Keys / Startup Folder | persistence, privilege-escalation | 16 |
| T1113 | Screen Capture | collection | 15 |
| T1105 | Ingress Tool Transfer | command-and-control | 8 |
| T1498 | Network Denial of Service | impact | 8 |
| T1055 | Process Injection | defense-evasion, privilege-escalation | 7 |
| T1027 | Obfuscated Files or Information | defense-evasion | 6 |
| T1204.002 | Malicious File | execution | 6 |
| T1041 | Exfiltration Over C2 Channel | exfiltration | 5 |
| T1090 | Proxy | command-and-control | 2 |
| T1059.001 | PowerShell | execution | 1 |
| T1059.005 | Visual Basic | execution | 1 |

## Notable new indicators

| Indicator (defanged) | Type | Family | Sources | First seen | Confidence |
| --- | --- | --- | --- | --- | --- |
| [`hxxps://www[.]roblox[.]com[.]ss/users/9183729360/profile`](https://www.virustotal.com/gui/search/https%3A%2F%2Fwww.roblox.com.ss%2Fusers%2F9183729360%2Fprofile) | url | — | openphish | — | 70 |
| [`hxxps://verification-access-center[.]vercel[.]app/privacy-center`](https://www.virustotal.com/gui/search/https%3A%2F%2Fverification-access-center.vercel.app%2Fprivacy-center) | url | — | openphish | — | 70 |
| [`hxxps://verification-access-center[.]vercel[.]app/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fverification-access-center.vercel.app%2F) | url | — | openphish | — | 70 |
| [`hxxps://verification-control-center[.]vercel[.]app/privacy-center`](https://www.virustotal.com/gui/search/https%3A%2F%2Fverification-control-center.vercel.app%2Fprivacy-center) | url | — | openphish | — | 70 |
| [`hxxp://verification-control-center[.]vercel[.]app/`](https://www.virustotal.com/gui/search/http%3A%2F%2Fverification-control-center.vercel.app%2F) | url | — | openphish | — | 70 |
| [`hxxps://www[.]facebook-clone-three-chi[.]vercel[.]app/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fwww.facebook-clone-three-chi.vercel.app%2F) | url | — | openphish | — | 70 |
| [`hxxps://verification-review-center[.]vercel[.]app/accounts-center`](https://www.virustotal.com/gui/search/https%3A%2F%2Fverification-review-center.vercel.app%2Faccounts-center) | url | — | openphish | — | 70 |
| [`hxxps://verification-data-center[.]vercel[.]app/accounts-center`](https://www.virustotal.com/gui/search/https%3A%2F%2Fverification-data-center.vercel.app%2Faccounts-center) | url | — | openphish | — | 70 |
| [`hxxps://verification-protection-center[.]vercel[.]app/accounts-center`](https://www.virustotal.com/gui/search/https%3A%2F%2Fverification-protection-center.vercel.app%2Faccounts-center) | url | — | openphish | — | 70 |
| [`hxxps://verification-data-center[.]vercel[.]app/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fverification-data-center.vercel.app%2F) | url | — | openphish | — | 70 |
| [`hxxps://verification-review-center[.]vercel[.]app/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fverification-review-center.vercel.app%2F) | url | — | openphish | — | 70 |
| [`hxxps://verification-governance-center[.]vercel[.]app/accounts-center`](https://www.virustotal.com/gui/search/https%3A%2F%2Fverification-governance-center.vercel.app%2Faccounts-center) | url | — | openphish | — | 70 |
| [`hxxps://verification-workflow-center[.]vercel[.]app/accounts-center`](https://www.virustotal.com/gui/search/https%3A%2F%2Fverification-workflow-center.vercel.app%2Faccounts-center) | url | — | openphish | — | 70 |
| [`hxxps://verification-protection-center[.]vercel[.]app/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fverification-protection-center.vercel.app%2F) | url | — | openphish | — | 70 |
| [`hxxp://travmarn-biz-florvund-skameli[.]pages[.]dev/`](https://www.virustotal.com/gui/search/http%3A%2F%2Ftravmarn-biz-florvund-skameli.pages.dev%2F) | url | — | openphish | — | 70 |
| [`hxxps://verification-governance-center[.]vercel[.]app/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fverification-governance-center.vercel.app%2F) | url | — | openphish | — | 70 |
| [`hxxps://verification-workflow-center[.]vercel[.]app/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fverification-workflow-center.vercel.app%2F) | url | — | openphish | — | 70 |
| [`hxxp://profile-verification-center[.]vercel[.]app/`](https://www.virustotal.com/gui/search/http%3A%2F%2Fprofile-verification-center.vercel.app%2F) | url | — | openphish | — | 70 |
| [`hxxps://cebcero[.]top/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fcebcero.top%2F) | url | — | openphish | — | 70 |
| [`hxxps://verification-registration-center[.]vercel[.]app/accounts-center`](https://www.virustotal.com/gui/search/https%3A%2F%2Fverification-registration-center.vercel.app%2Faccounts-center) | url | — | openphish | — | 70 |
| [`hxxps://verification-management-center[.]vercel[.]app/accounts-center`](https://www.virustotal.com/gui/search/https%3A%2F%2Fverification-management-center.vercel.app%2Faccounts-center) | url | — | openphish | — | 70 |
| [`hxxps://verification-compliance-center[.]vercel[.]app/accounts-center`](https://www.virustotal.com/gui/search/https%3A%2F%2Fverification-compliance-center.vercel.app%2Faccounts-center) | url | — | openphish | — | 70 |
| [`hxxps://verification-operations-center[.]vercel[.]app/accounts-center`](https://www.virustotal.com/gui/search/https%3A%2F%2Fverification-operations-center.vercel.app%2Faccounts-center) | url | — | openphish | — | 70 |
| [`hxxps://verification-registration-center[.]vercel[.]app/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fverification-registration-center.vercel.app%2F) | url | — | openphish | — | 70 |
| [`hxxps://verification-management-center[.]vercel[.]app/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fverification-management-center.vercel.app%2F) | url | — | openphish | — | 70 |
---

<sub>Generated by [threat-intel-pipeline](https://github.com/Enendugodwin/Threat-Intelligence-Platform) · Sources: URLhaus, Feodo Tracker, ThreatFox, Tor Project, AlienVault OTX · Indicators are defanged for safe display · Outputs: `dist/stix/bundle.json`, `dist/sigma/`, `dist/suricata/ti.rules`, `dist/iocs.csv`, `dist/tor/tor_nodes.txt` (published as the workflow artifact `threat-intel-output`).</sub>
