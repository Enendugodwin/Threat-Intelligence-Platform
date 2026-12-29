# Threat Intel Pulse — 2026-12-29

**Window:** last 7 days · **Generated:** 2026-12-29T07:27:24Z UTC

| Metric | Value |
| --- | --- |
| Indicators tracked | 70162 |
| New in window | 12581 |
| Malware families (annotated) | 20 |
| ATT&CK techniques (heuristic) | 23 |

## Feed health

| Feed | Indicators this run | Status |
| --- | --- | --- |
| feodo | 5 | ok |
| openphish | 300 | ok |
| circl | 314 | ok |
| tor | 10702 | ok |
| blocklist_de | 3000 | ok |
| binarydefense | 2000 | ok |
| greensnow | 2000 | ok |
| phishing_army | 3000 | ok |
| et_compromised | 1000 | ok |
| urlhaus_filter | 5000 | ok |
| tweetfeed | 1740 | ok |

## Indicators by type

| Type | Total | New |
| --- | --- | --- |
| ipv4 | 45595 | 7693 |
| url | 12259 | 3436 |
| domain | 7274 | 1062 |
| ipv6 | 3861 | 138 |
| sha256 | 943 | 196 |
| md5 | 230 | 56 |

## Tor relay / exit nodes

| Metric | Value |
| --- | --- |
| Nodes tracked | 13582 |
| Exit nodes | 2794 |
| Other relays | 10788 |
| New in window | 821 |

Sample (20 of 13582, source: Tor Project Onionoo):
- `1[.]161[.]139[.]48`
- `1[.]248[.]96[.]163`
- `1[.]34[.]44[.]234`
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
- `102[.]130[.]113[.]9`

Full list: `dist/tor/tor_nodes.txt` (in the `threat-intel-output` workflow artifact).
## Top malware families

| Family | Indicators | New | ATT&CK (heuristic) |
| --- | --- | --- | --- |
| ClickFix | 257 | 50 | — |
| ValleyRAT | 96 | 14 | — |
| Magecart | 89 | 0 | — |
| cryptoscam | 41 | 0 | — |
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
| VShell | 2 | 0 | — |
| Bashlite | 1 | 0 | — |
| Cobalt Strike | 1 | 0 | T1071.001, T1573, T1055, T1059.001, T1105, T1090 |
| Emotet | 1 | 0 | T1566.001, T1204.002, T1059.005, T1547.001, T1071.001, T1105, T1027 |
| Sliver | 1 | 0 | T1071.001, T1573, T1090, T1055 |
| Unknown malware | 1 | 0 | — |

## ATT&CK coverage (heuristic)

| Technique | Name | Tactics | Indicators |
| --- | --- | --- | --- |
| T1566 | Phishing | initial-access | 14617 |
| T1566.002 | Spearphishing Link | initial-access | 14617 |
| T1071.001 | Web Protocols | command-and-control | 54486 |
| T1573 | Encrypted Channel | command-and-control | 5457 |
| T1552.001 | Credentials In Files | credential-access | 184 |
| T1555 | Credentials from Password Stores | credential-access | 184 |
| T1567 | Exfiltration Over Web Service | exfiltration | 184 |
| T1056.001 | Keylogging | collection, credential-access | 163 |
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
| [`hxxp://file[.]novem-asset[.]com/`](https://www.virustotal.com/gui/search/http%3A%2F%2Ffile.novem-asset.com%2F) | url | — | openphish | — | 70 |
| [`hxxp://checkpoins-1[.]arliekhalid81l924uad1[.]workers[.]dev/`](https://www.virustotal.com/gui/search/http%3A%2F%2Fcheckpoins-1.arliekhalid81l924uad1.workers.dev%2F) | url | — | openphish | — | 70 |
| [`hxxp://shuttler[.]s3-website[.]it-mil[.]scw[.]cloud/`](https://www.virustotal.com/gui/search/http%3A%2F%2Fshuttler.s3-website.it-mil.scw.cloud%2F) | url | — | openphish | — | 70 |
| [`hxxps://instareel[.]fr/reel/d56jtmpl25n/`](https://www.virustotal.com/gui/search/https%3A%2F%2Finstareel.fr%2Freel%2Fd56jtmpl25n%2F) | url | — | openphish | — | 70 |
| [`hxxp://instareel[.]fr/`](https://www.virustotal.com/gui/search/http%3A%2F%2Finstareel.fr%2F) | url | — | openphish | — | 70 |
| [`hxxps://verification-resource-center[.]vercel[.]app/accounts-center`](https://www.virustotal.com/gui/search/https%3A%2F%2Fverification-resource-center.vercel.app%2Faccounts-center) | url | — | openphish | — | 70 |
| [`hxxps://verification-client-center[.]vercel[.]app/accounts-center`](https://www.virustotal.com/gui/search/https%3A%2F%2Fverification-client-center.vercel.app%2Faccounts-center) | url | — | openphish | — | 70 |
| [`hxxps://verification-team-center[.]vercel[.]app/accounts-center`](https://www.virustotal.com/gui/search/https%3A%2F%2Fverification-team-center.vercel.app%2Faccounts-center) | url | — | openphish | — | 70 |
| [`hxxps://verification-system-center[.]vercel[.]app/accounts-center`](https://www.virustotal.com/gui/search/https%3A%2F%2Fverification-system-center.vercel.app%2Faccounts-center) | url | — | openphish | — | 70 |
| [`hxxps://verification-resource-center[.]vercel[.]app/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fverification-resource-center.vercel.app%2F) | url | — | openphish | — | 70 |
| [`hxxp://verification-client-center[.]vercel[.]app/`](https://www.virustotal.com/gui/search/http%3A%2F%2Fverification-client-center.vercel.app%2F) | url | — | openphish | — | 70 |
| [`hxxps://verification-process-center[.]vercel[.]app/accounts-center`](https://www.virustotal.com/gui/search/https%3A%2F%2Fverification-process-center.vercel.app%2Faccounts-center) | url | — | openphish | — | 70 |
| [`hxxp://verification-team-center[.]vercel[.]app/`](https://www.virustotal.com/gui/search/http%3A%2F%2Fverification-team-center.vercel.app%2F) | url | — | openphish | — | 70 |
| [`hxxp://verification-system-center[.]vercel[.]app/`](https://www.virustotal.com/gui/search/http%3A%2F%2Fverification-system-center.vercel.app%2F) | url | — | openphish | — | 70 |
| [`hxxps://verification-process-center[.]vercel[.]app/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fverification-process-center.vercel.app%2F) | url | — | openphish | — | 70 |
| [`hxxps://verification-network-center[.]vercel[.]app/accounts-center`](https://www.virustotal.com/gui/search/https%3A%2F%2Fverification-network-center.vercel.app%2Faccounts-center) | url | — | openphish | — | 70 |
| [`hxxps://verification-network-center[.]vercel[.]app/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fverification-network-center.vercel.app%2F) | url | — | openphish | — | 70 |
| [`hxxps://nivethan12[.]github[.]io/docusign/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fnivethan12.github.io%2Fdocusign%2F) | url | — | openphish | — | 70 |
| [`hxxps://billingoffice[.]github[.]io/sign/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fbillingoffice.github.io%2Fsign%2F) | url | — | openphish | — | 70 |
| [`hxxp://dorkelo-velzari-kavzuko[.]pages[.]dev/favicon[.]icoappeals/submit-appeal-form/return`](https://www.virustotal.com/gui/search/http%3A%2F%2Fdorkelo-velzari-kavzuko.pages.dev%2Ffavicon.icoappeals%2Fsubmit-appeal-form%2Freturn) | url | — | openphish | — | 70 |
| [`hxxp://54830012-h1dtystnf-6639540672-vzk4a1z[.]pages[.]dev/appeals/submit-appeal-form/return/appeals/submit-appeal-form`](https://www.virustotal.com/gui/search/http%3A%2F%2F54830012-h1dtystnf-6639540672-vzk4a1z.pages.dev%2Fappeals%2Fsubmit-appeal-form%2Freturn%2Fappeals%2Fsubmit-appeal-form) | url | — | openphish | — | 70 |
| [`hxxp://54830012-h1dtystnf-6639540672-vzk4a1z[.]pages[.]dev/favicon[.]icoappeals/submit-appeal-form`](https://www.virustotal.com/gui/search/http%3A%2F%2F54830012-h1dtystnf-6639540672-vzk4a1z.pages.dev%2Ffavicon.icoappeals%2Fsubmit-appeal-form) | url | — | openphish | — | 70 |
| [`hxxp://54830012-h1dtystnf-6639540672-vzk4a1z[.]pages[.]dev/favicon[.]icoappeals/submit-appeal-form/appeals/submit-appeal-form/return`](https://www.virustotal.com/gui/search/http%3A%2F%2F54830012-h1dtystnf-6639540672-vzk4a1z.pages.dev%2Ffavicon.icoappeals%2Fsubmit-appeal-form%2Fappeals%2Fsubmit-appeal-form%2Freturn) | url | — | openphish | — | 70 |
| [`hxxps://healthyemployee[.]me/2513501[.]doc/18a80a/fad0f483-81b2-45c6-ad47-7272058d9cb6`](https://www.virustotal.com/gui/search/https%3A%2F%2Fhealthyemployee.me%2F2513501.doc%2F18a80a%2Ffad0f483-81b2-45c6-ad47-7272058d9cb6) | url | — | openphish | — | 70 |
| [`hxxps://3476419080589785658[.]allaccess[.]xyz/2513501[.]doc/18a80a/fad0f483-81b2-45c6-ad47-7272058d9cb6`](https://www.virustotal.com/gui/search/https%3A%2F%2F3476419080589785658.allaccess.xyz%2F2513501.doc%2F18a80a%2Ffad0f483-81b2-45c6-ad47-7272058d9cb6) | url | — | openphish | — | 70 |
---

<sub>Generated by [threat-intel-pipeline](https://github.com/Enendugodwin/Threat-Intelligence-Platform) · Sources: URLhaus, Feodo Tracker, ThreatFox, Tor Project, AlienVault OTX · Indicators are defanged for safe display · Outputs: `dist/stix/bundle.json`, `dist/sigma/`, `dist/suricata/ti.rules`, `dist/iocs.csv`, `dist/tor/tor_nodes.txt` (published as the workflow artifact `threat-intel-output`).</sub>
