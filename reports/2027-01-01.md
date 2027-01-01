# Threat Intel Pulse — 2027-01-01

**Window:** last 7 days · **Generated:** 2027-01-01T20:09:29Z UTC

| Metric | Value |
| --- | --- |
| Indicators tracked | 70264 |
| New in window | 12596 |
| Malware families (annotated) | 20 |
| ATT&CK techniques (heuristic) | 23 |

## Feed health

| Feed | Indicators this run | Status |
| --- | --- | --- |
| feodo | 5 | ok |
| openphish | 300 | ok |
| circl | 314 | ok |
| tor | 10729 | ok |
| blocklist_de | 3000 | ok |
| binarydefense | 828 | ok |
| greensnow | 1903 | ok |
| phishing_army | 3000 | ok |
| et_compromised | 1000 | ok |
| urlhaus_filter | 5000 | ok |
| tweetfeed | 1932 | ok |

## Indicators by type

| Type | Total | New |
| --- | --- | --- |
| ipv4 | 46106 | 7995 |
| url | 12087 | 3225 |
| domain | 7058 | 934 |
| ipv6 | 3885 | 186 |
| sha256 | 871 | 184 |
| md5 | 257 | 72 |

## Tor relay / exit nodes

| Metric | Value |
| --- | --- |
| Nodes tracked | 13409 |
| Exit nodes | 2626 |
| Other relays | 10783 |
| New in window | 897 |

Sample (20 of 13409, source: Tor Project Onionoo):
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
- `101[.]185[.]64[.]3`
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
| ClickFix | 245 | 60 | — |
| ValleyRAT | 120 | 26 | — |
| Magecart | 85 | 0 | — |
| Kimsuky | 36 | 0 | — |
| AiTM | 33 | 0 | — |
| cryptoscam | 18 | 0 | — |
| AsyncRAT | 15 | 0 | T1566.001, T1547.001, T1056.001, T1113, T1071.001 |
| DPRK | 9 | 0 | — |
| infostealer | 8 | 0 | — |
| Mirai | 6 | 0 | T1498, T1071.001 |
| PHP2Shell | 4 | 0 | — |
| QakBot | 4 | 0 | T1566.001, T1204.002, T1055, T1071.001, T1105, T1027, T1041 |
| Sliver | 4 | 3 | T1071.001, T1573, T1090, T1055 |
| CobaltStrike | 3 | 0 | — |
| VShell | 2 | 0 | — |
| Bashlite | 1 | 0 | — |
| Cobalt Strike | 1 | 0 | T1071.001, T1573, T1055, T1059.001, T1105, T1090 |
| Emotet | 1 | 0 | T1566.001, T1204.002, T1059.005, T1547.001, T1071.001, T1105, T1027 |
| Unknown malware | 1 | 0 | — |
| Xworm | 1 | 0 | — |

## ATT&CK coverage (heuristic)

| Technique | Name | Tactics | Indicators |
| --- | --- | --- | --- |
| T1566 | Phishing | initial-access | 14203 |
| T1566.002 | Spearphishing Link | initial-access | 14203 |
| T1071.001 | Web Protocols | command-and-control | 55064 |
| T1573 | Encrypted Channel | command-and-control | 5611 |
| T1056.001 | Keylogging | collection, credential-access | 178 |
| T1552.001 | Credentials In Files | credential-access | 164 |
| T1555 | Credentials from Password Stores | credential-access | 164 |
| T1567 | Exfiltration Over Web Service | exfiltration | 164 |
| T1486 | Data Encrypted for Impact | impact | 29 |
| T1490 | Inhibit System Recovery | impact | 29 |
| T1562.001 | Disable or Modify Tools | defense-evasion | 29 |
| T1566.001 | Spearphishing Attachment | initial-access | 21 |
| T1547.001 | Registry Run Keys / Startup Folder | persistence, privilege-escalation | 16 |
| T1113 | Screen Capture | collection | 15 |
| T1055 | Process Injection | defense-evasion, privilege-escalation | 10 |
| T1105 | Ingress Tool Transfer | command-and-control | 8 |
| T1498 | Network Denial of Service | impact | 8 |
| T1027 | Obfuscated Files or Information | defense-evasion | 6 |
| T1204.002 | Malicious File | execution | 6 |
| T1041 | Exfiltration Over C2 Channel | exfiltration | 5 |
| T1090 | Proxy | command-and-control | 5 |
| T1059.001 | PowerShell | execution | 1 |
| T1059.005 | Visual Basic | execution | 1 |

## Notable new indicators

| Indicator (defanged) | Type | Family | Sources | First seen | Confidence |
| --- | --- | --- | --- | --- | --- |
| [`hxxps://hasanjamali[.]ir/invitee/download[.]html`](https://www.virustotal.com/gui/search/https%3A%2F%2Fhasanjamali.ir%2Finvitee%2Fdownload.html) | url | — | openphish, tweetfeed | 2026-12-31T06:00:58Z | 70 |
| [`hxxps://hasanjamali[.]ir/invitee/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fhasanjamali.ir%2Finvitee%2F) | url | — | openphish, tweetfeed | 2026-12-31T02:57:35Z | 70 |
| [`hxxps://onixone[.]com[.]co/UPDATE/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fonixone.com.co%2FUPDATE%2F) | url | — | openphish, tweetfeed | 2026-12-29T04:00:48Z | 70 |
| [`hxxp://kelmari-zovkelo-ravzani[.]pages[.]dev/`](https://www.virustotal.com/gui/search/http%3A%2F%2Fkelmari-zovkelo-ravzani.pages.dev%2F) | url | — | openphish | — | 70 |
| [`hxxp://instagramfeed[.]pages[.]dev/`](https://www.virustotal.com/gui/search/http%3A%2F%2Finstagramfeed.pages.dev%2F) | url | — | openphish | — | 70 |
| [`hxxps://7716dsboards-91123sttingsdvice[.]74-163-88-173[.]cpanel[.]site/?microcok`](https://www.virustotal.com/gui/search/https%3A%2F%2F7716dsboards-91123sttingsdvice.74-163-88-173.cpanel.site%2F%3Fmicrocok) | url | — | openphish | — | 70 |
| [`hxxps://7716dsboards-91123sttingsdvice[.]74-163-88-173[.]cpanel[.]site/dash/microcoklogin[.]php?c_ds_na=FepdDMMLwLG9QFTeNyD27M6y5cqRS1XkzHuUpdtGGT&c_ds_no=%2A%2F%2A`](https://www.virustotal.com/gui/search/https%3A%2F%2F7716dsboards-91123sttingsdvice.74-163-88-173.cpanel.site%2Fdash%2Fmicrocoklogin.php%3Fc_ds_na%3DFepdDMMLwLG9QFTeNyD27M6y5cqRS1XkzHuUpdtGGT%26c_ds_no%3D%252A%252F%252A) | url | — | openphish | — | 70 |
| [`hxxp://574839129[.]amplify[.]app/`](https://www.virustotal.com/gui/search/http%3A%2F%2F574839129.amplify.app%2F) | url | — | openphish | — | 70 |
| [`hxxps://netflix[.]ativapp[.]us/login[.]php`](https://www.virustotal.com/gui/search/https%3A%2F%2Fnetflix.ativapp.us%2Flogin.php) | url | — | openphish | — | 70 |
| [`hxxps://netflix[.]ativapp[.]us/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fnetflix.ativapp.us%2F) | url | — | openphish | — | 70 |
| [`hxxps://www[.]activar-124-198-132-135[.]sslip[.]io/wps[.]portal`](https://www.virustotal.com/gui/search/https%3A%2F%2Fwww.activar-124-198-132-135.sslip.io%2Fwps.portal) | url | — | openphish | — | 70 |
| [`hxxps://www[.]activar-124-198-132-135[.]sslip[.]io/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fwww.activar-124-198-132-135.sslip.io%2F) | url | — | openphish | — | 70 |
| [`hxxps://www[.]facebookloginapp[.]blogspot[.]com/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fwww.facebookloginapp.blogspot.com%2F) | url | — | openphish | — | 70 |
| [`hxxps://melrox-sinter-biz-darvik-gelvon-sp7ct12[.]pages[.]dev/rtyu-iopj-qewr-thjm/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fmelrox-sinter-biz-darvik-gelvon-sp7ct12.pages.dev%2Frtyu-iopj-qewr-thjm%2F) | url | — | openphish | — | 70 |
| [`hxxps://www[.]roblox[.]com[.]ss/users/2270432306/profile`](https://www.virustotal.com/gui/search/https%3A%2F%2Fwww.roblox.com.ss%2Fusers%2F2270432306%2Fprofile) | url | — | openphish | — | 70 |
| [`hxxps://hedoesnotcareaboutyou[.]com/login-check[.]html`](https://www.virustotal.com/gui/search/https%3A%2F%2Fhedoesnotcareaboutyou.com%2Flogin-check.html) | url | — | openphish | — | 70 |
| [`hxxps://billing[.]verify-netflix[.]com/billing`](https://www.virustotal.com/gui/search/https%3A%2F%2Fbilling.verify-netflix.com%2Fbilling) | url | — | openphish | — | 70 |
| [`hxxp://esl-org-msg-claim-verify[.]cfd/`](https://www.virustotal.com/gui/search/http%3A%2F%2Fesl-org-msg-claim-verify.cfd%2F) | url | — | openphish | — | 70 |
| [`hxxps://webapps-suitestrezer[.]systeme[.]io/eng-start`](https://www.virustotal.com/gui/search/https%3A%2F%2Fwebapps-suitestrezer.systeme.io%2Feng-start) | url | — | openphish | — | 70 |
| [`hxxps://www[.]roblox[.]com[.]pt/users/736829475892/profile`](https://www.virustotal.com/gui/search/https%3A%2F%2Fwww.roblox.com.pt%2Fusers%2F736829475892%2Fprofile) | url | — | openphish | — | 70 |
| [`hxxp://rfp-docs[.]amplify[.]app/`](https://www.virustotal.com/gui/search/http%3A%2F%2Frfp-docs.amplify.app%2F) | url | — | openphish | — | 70 |
| [`hxxps://chat-whatsapp-verif[.]vercel[.]app/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fchat-whatsapp-verif.vercel.app%2F) | url | — | openphish | — | 70 |
| [`hxxps://lty47-owx-wc9s-u03k1-29-09-2026-hh[.]pages[.]dev/appeal_form`](https://www.virustotal.com/gui/search/https%3A%2F%2Flty47-owx-wc9s-u03k1-29-09-2026-hh.pages.dev%2Fappeal_form) | url | — | openphish | — | 70 |
| [`hxxps://lty47-owx-wc9s-u03k1-29-09-2026-hh[.]pages[.]dev/rtyu-iopj-qewr-thjm/`](https://www.virustotal.com/gui/search/https%3A%2F%2Flty47-owx-wc9s-u03k1-29-09-2026-hh.pages.dev%2Frtyu-iopj-qewr-thjm%2F) | url | — | openphish | — | 70 |
| [`hxxps://51c015ee[.]adobesecureportal[.]pages[.]dev/`](https://www.virustotal.com/gui/search/https%3A%2F%2F51c015ee.adobesecureportal.pages.dev%2F) | url | — | openphish | — | 70 |
---

<sub>Generated by [threat-intel-pipeline](https://github.com/Enendugodwin/Threat-Intelligence-Platform) · Sources: URLhaus, Feodo Tracker, ThreatFox, Tor Project, AlienVault OTX · Indicators are defanged for safe display · Outputs: `dist/stix/bundle.json`, `dist/sigma/`, `dist/suricata/ti.rules`, `dist/iocs.csv`, `dist/tor/tor_nodes.txt` (published as the workflow artifact `threat-intel-output`).</sub>
