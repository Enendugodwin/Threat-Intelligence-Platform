# Threat Intel Pulse — 2026-12-28

**Window:** last 7 days · **Generated:** 2026-12-28T22:47:01Z UTC

| Metric | Value |
| --- | --- |
| Indicators tracked | 69536 |
| New in window | 12778 |
| Malware families (annotated) | 20 |
| ATT&CK techniques (heuristic) | 23 |

## Feed health

| Feed | Indicators this run | Status |
| --- | --- | --- |
| feodo | 5 | ok |
| openphish | 219 | ok |
| circl | 314 | ok |
| tor | 10685 | ok |
| blocklist_de | 3000 | ok |
| binarydefense | 2000 | ok |
| greensnow | 2000 | ok |
| phishing_army | 3000 | ok |
| et_compromised | 1000 | ok |
| urlhaus_filter | 5000 | ok |
| tweetfeed | 2176 | ok |

## Indicators by type

| Type | Total | New |
| --- | --- | --- |
| ipv4 | 45221 | 7734 |
| url | 12049 | 3532 |
| domain | 7243 | 1104 |
| ipv6 | 3856 | 140 |
| sha256 | 940 | 214 |
| md5 | 227 | 54 |

## Tor relay / exit nodes

| Metric | Value |
| --- | --- |
| Nodes tracked | 13519 |
| Exit nodes | 2792 |
| Other relays | 10727 |
| New in window | 794 |

Sample (20 of 13519, source: Tor Project Onionoo):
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
| ValleyRAT | 96 | 19 | — |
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
| T1566 | Phishing | initial-access | 14380 |
| T1566.002 | Spearphishing Link | initial-access | 14380 |
| T1071.001 | Web Protocols | command-and-control | 54100 |
| T1573 | Encrypted Channel | command-and-control | 5379 |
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
| [`hxxps://macrojimperiousk7-c0a0emagccgxe2b6[.]z03[.]azurefd[.]net/index[.]html`](https://www.virustotal.com/gui/search/https%3A%2F%2Fmacrojimperiousk7-c0a0emagccgxe2b6.z03.azurefd.net%2Findex.html) | url | — | openphish | — | 70 |
| [`hxxps://www[.]roblox[.]com[.]mw/users/981684418/profile`](https://www.virustotal.com/gui/search/https%3A%2F%2Fwww.roblox.com.mw%2Fusers%2F981684418%2Fprofile) | url | — | openphish | — | 70 |
| [`hxxp://bxt6l-r32wx10y-es4d3077j-2225509393-yn2tegjd2p[.]pages[.]dev/`](https://www.virustotal.com/gui/search/http%3A%2F%2Fbxt6l-r32wx10y-es4d3077j-2225509393-yn2tegjd2p.pages.dev%2F) | url | — | openphish | — | 70 |
| [`hxxps://kucoixilogin[.]gitbook[.]io/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fkucoixilogin.gitbook.io%2F) | url | — | openphish | — | 70 |
| [`hxxp://certei[.]top/`](https://www.virustotal.com/gui/search/http%3A%2F%2Fcertei.top%2F) | url | — | openphish | — | 70 |
| [`hxxps://macadvocaciaimobiliaria[.]com[.]br/winwaveadobe/index[.]php`](https://www.virustotal.com/gui/search/https%3A%2F%2Fmacadvocaciaimobiliaria.com.br%2Fwinwaveadobe%2Findex.php) | url | — | openphish | — | 70 |
| [`hxxps://f005[.]backblazeb2[.]com/file/jhtxcgf/comcastscc[.]html`](https://www.virustotal.com/gui/search/https%3A%2F%2Ff005.backblazeb2.com%2Ffile%2Fjhtxcgf%2Fcomcastscc.html) | url | — | openphish | — | 70 |
| [`hxxps://store[.]workshopcommunitydesignvoting[.]com/sharedfiles/filedetails/id=38283357370/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fstore.workshopcommunitydesignvoting.com%2Fsharedfiles%2Ffiledetails%2Fid%3D38283357370%2F) | url | — | openphish | — | 70 |
| [`hxxp://core-listings[.]xyz/`](https://www.virustotal.com/gui/search/http%3A%2F%2Fcore-listings.xyz%2F) | url | — | openphish | — | 70 |
| [`hxxps://www[.]verification-management-center[.]vercel[.]app/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fwww.verification-management-center.vercel.app%2F) | url | — | openphish | — | 70 |
| [`hxxps://www[.]verification-compliance-center[.]vercel[.]app/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fwww.verification-compliance-center.vercel.app%2F) | url | — | openphish | — | 70 |
| [`hxxp://www[.]verification-access-center[.]vercel[.]app/`](https://www.virustotal.com/gui/search/http%3A%2F%2Fwww.verification-access-center.vercel.app%2F) | url | — | openphish | — | 70 |
| [`hxxp://whatsapp[.]blogspot[.]com/`](https://www.virustotal.com/gui/search/http%3A%2F%2Fwhatsapp.blogspot.com%2F) | url | — | openphish | — | 70 |
| [`hxxp://www[.]whatsapp[.]blogspot[.]com/`](https://www.virustotal.com/gui/search/http%3A%2F%2Fwww.whatsapp.blogspot.com%2F) | url | — | openphish | — | 70 |
| [`hxxps://googlerelayinbox[.]blogspot[.]com/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fgooglerelayinbox.blogspot.com%2F) | url | — | openphish | — | 70 |
| [`hxxp://zarkumo-davlori-kelvani[.]pages[.]dev/appeals/submit-appeal-form/return`](https://www.virustotal.com/gui/search/http%3A%2F%2Fzarkumo-davlori-kelvani.pages.dev%2Fappeals%2Fsubmit-appeal-form%2Freturn) | url | — | openphish | — | 70 |
| [`hxxp://insight[.]novarisbusinesssolutions[.]co[.]th/`](https://www.virustotal.com/gui/search/http%3A%2F%2Finsight.novarisbusinesssolutions.co.th%2F) | url | — | openphish | — | 70 |
| [`hxxps://justification-deduction-8ad9[.]s3399[.]workers[.]dev/analysis_workspace/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fjustification-deduction-8ad9.s3399.workers.dev%2Fanalysis_workspace%2F) | url | — | openphish | — | 70 |
| [`hxxps://account[.]apple[.]com[.]tlmco[.]org/`](https://www.virustotal.com/gui/search/https%3A%2F%2Faccount.apple.com.tlmco.org%2F) | url | — | openphish | — | 70 |
| [`hxxps://rulvuko-kervani-mavdari[.]pages[.]dev/`](https://www.virustotal.com/gui/search/https%3A%2F%2Frulvuko-kervani-mavdari.pages.dev%2F) | url | — | openphish | — | 70 |
| [`hxxp://nevdumi-talmelo-mirzumi[.]pages[.]dev/`](https://www.virustotal.com/gui/search/http%3A%2F%2Fnevdumi-talmelo-mirzumi.pages.dev%2F) | url | — | openphish | — | 70 |
| [`hxxp://oacvzlgps-7sutu8q-957nqwq48-xmuqclkjb[.]pages[.]dev/`](https://www.virustotal.com/gui/search/http%3A%2F%2Foacvzlgps-7sutu8q-957nqwq48-xmuqclkjb.pages.dev%2F) | url | — | openphish | — | 70 |
| [`hxxp://xyfiphyult-ne6jzev9vn-ghexrdi5-83881ivk1[.]pages[.]dev/`](https://www.virustotal.com/gui/search/http%3A%2F%2Fxyfiphyult-ne6jzev9vn-ghexrdi5-83881ivk1.pages.dev%2F) | url | — | openphish | — | 70 |
| [`hxxp://kervmari-zavdani-mavluko[.]pages[.]dev/`](https://www.virustotal.com/gui/search/http%3A%2F%2Fkervmari-zavdani-mavluko.pages.dev%2F) | url | — | openphish | — | 70 |
| [`hxxps://sp29ct-felvi-biz-nakro-tumel[.]pages[.]dev/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fsp29ct-felvi-biz-nakro-tumel.pages.dev%2F) | url | — | openphish | — | 70 |
---

<sub>Generated by [threat-intel-pipeline](https://github.com/Enendugodwin/Threat-Intelligence-Platform) · Sources: URLhaus, Feodo Tracker, ThreatFox, Tor Project, AlienVault OTX · Indicators are defanged for safe display · Outputs: `dist/stix/bundle.json`, `dist/sigma/`, `dist/suricata/ti.rules`, `dist/iocs.csv`, `dist/tor/tor_nodes.txt` (published as the workflow artifact `threat-intel-output`).</sub>
