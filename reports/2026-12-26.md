# Threat Intel Pulse — 2026-12-26

**Window:** last 7 days · **Generated:** 2026-12-26T06:19:01Z UTC

| Metric | Value |
| --- | --- |
| Indicators tracked | 70864 |
| New in window | 13772 |
| Malware families (annotated) | 20 |
| ATT&CK techniques (heuristic) | 23 |

## Feed health

| Feed | Indicators this run | Status |
| --- | --- | --- |
| feodo | 5 | ok |
| openphish | 300 | ok |
| circl | 314 | ok |
| tor | 10675 | ok |
| blocklist_de | 3000 | ok |
| binarydefense | 2000 | ok |
| greensnow | 2000 | ok |
| phishing_army | 3000 | ok |
| et_compromised | 1000 | ok |
| urlhaus_filter | 5000 | ok |
| tweetfeed | 2422 | ok |

## Indicators by type

| Type | Total | New |
| --- | --- | --- |
| ipv4 | 45781 | 7934 |
| url | 12764 | 4269 |
| domain | 7287 | 1166 |
| ipv6 | 3848 | 119 |
| sha256 | 957 | 230 |
| md5 | 227 | 54 |

## Tor relay / exit nodes

| Metric | Value |
| --- | --- |
| Nodes tracked | 13591 |
| Exit nodes | 2791 |
| Other relays | 10800 |
| New in window | 782 |

Sample (20 of 13591, source: Tor Project Onionoo):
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
| ClickFix | 211 | 149 | — |
| ValleyRAT | 96 | 19 | — |
| Magecart | 91 | 0 | — |
| cryptoscam | 47 | 8 | — |
| Kimsuky | 36 | 2 | — |
| Vidar | 34 | 0 | T1555, T1071.001, T1567 |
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
| T1566 | Phishing | initial-access | 15086 |
| T1566.002 | Spearphishing Link | initial-access | 15086 |
| T1071.001 | Web Protocols | command-and-control | 54715 |
| T1573 | Encrypted Channel | command-and-control | 5882 |
| T1552.001 | Credentials In Files | credential-access | 211 |
| T1555 | Credentials from Password Stores | credential-access | 211 |
| T1567 | Exfiltration Over Web Service | exfiltration | 211 |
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
| [`hxxp://spetrummail[.]weebly[.]com/`](https://www.virustotal.com/gui/search/http%3A%2F%2Fspetrummail.weebly.com%2F) | url | — | openphish | — | 70 |
| [`hxxp://id1004[.]business-partner-platform[.]com/`](https://www.virustotal.com/gui/search/http%3A%2F%2Fid1004.business-partner-platform.com%2F) | url | — | openphish | — | 70 |
| [`hxxp://bt-internet-106744[.]weeblysite[.]com/`](https://www.virustotal.com/gui/search/http%3A%2F%2Fbt-internet-106744.weeblysite.com%2F) | url | — | openphish | — | 70 |
| [`hxxp://uranus-725[.]synology[.]me/wordpress/wp-includes/spp/sp/redirect/p`](https://www.virustotal.com/gui/search/http%3A%2F%2Furanus-725.synology.me%2Fwordpress%2Fwp-includes%2Fspp%2Fsp%2Fredirect%2Fp) | url | — | openphish | — | 70 |
| [`hxxp://www[.]comcastxfinity6467[.]weebly[.]com/`](https://www.virustotal.com/gui/search/http%3A%2F%2Fwww.comcastxfinity6467.weebly.com%2F) | url | — | openphish | — | 70 |
| [`hxxps://mubashiralicp[.]github[.]io/opensea-clone`](https://www.virustotal.com/gui/search/https%3A%2F%2Fmubashiralicp.github.io%2Fopensea-clone) | url | — | openphish | — | 70 |
| [`hxxps://itannouncements[.]com[.]au/?r=9bc61440-ce05-42a1-93b5-0a88ded18145&rg=eu`](https://www.virustotal.com/gui/search/https%3A%2F%2Fitannouncements.com.au%2F%3Fr%3D9bc61440-ce05-42a1-93b5-0a88ded18145%26rg%3Deu) | url | — | openphish | — | 70 |
| [`hxxps://49ldk-my2-dl9p-r9ev8-13122026-aa[.]pages[.]dev/`](https://www.virustotal.com/gui/search/https%3A%2F%2F49ldk-my2-dl9p-r9ev8-13122026-aa.pages.dev%2F) | url | — | openphish | — | 70 |
| [`hxxp://sofiaacastillo[.]github[.]io/Netflix-sala5`](https://www.virustotal.com/gui/search/http%3A%2F%2Fsofiaacastillo.github.io%2FNetflix-sala5) | url | — | openphish | — | 70 |
| [`hxxp://admissions[.]eelouniversity[.]org/js/made[.]in[.]china/membercenter[.]made-in-china[.]com/index[.]html`](https://www.virustotal.com/gui/search/http%3A%2F%2Fadmissions.eelouniversity.org%2Fjs%2Fmade.in.china%2Fmembercenter.made-in-china.com%2Findex.html) | url | — | openphish | — | 70 |
| [`hxxps://sbc-att-updating-sign-in[.]webflow[.]io/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fsbc-att-updating-sign-in.webflow.io%2F) | url | — | openphish | — | 70 |
| [`hxxp://8cw12-p3e-hfws-yg7zw-07122026-aa[.]pages[.]dev/appeals/submit-appeal-form/return/appeals/submit-appeal-form/return`](https://www.virustotal.com/gui/search/http%3A%2F%2F8cw12-p3e-hfws-yg7zw-07122026-aa.pages.dev%2Fappeals%2Fsubmit-appeal-form%2Freturn%2Fappeals%2Fsubmit-appeal-form%2Freturn) | url | — | openphish | — | 70 |
| [`hxxp://www[.]xfinityjiiiuriur[.]weebly[.]com/`](https://www.virustotal.com/gui/search/http%3A%2F%2Fwww.xfinityjiiiuriur.weebly.com%2F) | url | — | openphish | — | 70 |
| [`hxxp://www[.]serasaonline[.]vercel[.]app/`](https://www.virustotal.com/gui/search/http%3A%2F%2Fwww.serasaonline.vercel.app%2F) | url | — | openphish | — | 70 |
| [`hxxps://support-wallet-ledger-live-login-cd-five[.]vercel[.]app/ledger%20form/verify[.]html/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fsupport-wallet-ledger-live-login-cd-five.vercel.app%2Fledger%2520form%2Fverify.html%2F) | url | — | openphish | — | 70 |
| [`hxxps://facebooklogininn[.]blogspot[.]com/`](https://www.virustotal.com/gui/search/https%3A%2F%2Ffacebooklogininn.blogspot.com%2F) | url | — | openphish | — | 70 |
| [`hxxp://soap[.]snow-whatsapp-8[.]com[.]cn/`](https://www.virustotal.com/gui/search/http%3A%2F%2Fsoap.snow-whatsapp-8.com.cn%2F) | url | — | openphish | — | 70 |
| [`hxxps://slice[.]silk-whatsapp-8[.]com[.]cn/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fslice.silk-whatsapp-8.com.cn%2F) | url | — | openphish | — | 70 |
| [`hxxp://login-iik3100[.]vercel[.]app/`](https://www.virustotal.com/gui/search/http%3A%2F%2Flogin-iik3100.vercel.app%2F) | url | — | openphish | — | 70 |
| [`hxxp://2022eyye[.]netlify[.]app/`](https://www.virustotal.com/gui/search/http%3A%2F%2F2022eyye.netlify.app%2F) | url | — | openphish | — | 70 |
| [`hxxps://mfacebook[.]vn/tuanpham789?Gtw&Dc3`](https://www.virustotal.com/gui/search/https%3A%2F%2Fmfacebook.vn%2Ftuanpham789%3FGtw%26Dc3) | url | — | openphish | — | 70 |
| [`hxxp://u[.]to/26rgIg`](https://www.virustotal.com/gui/search/http%3A%2F%2Fu.to%2F26rgIg) | url | — | openphish | — | 70 |
| [`hxxp://yohannesdemeke189-stack[.]github[.]io/Snapchat-login`](https://www.virustotal.com/gui/search/http%3A%2F%2Fyohannesdemeke189-stack.github.io%2FSnapchat-login) | url | — | openphish | — | 70 |
| [`hxxps://tanyanegir-bit[.]github[.]io/Amazon-Clone/signin[.]html`](https://www.virustotal.com/gui/search/https%3A%2F%2Ftanyanegir-bit.github.io%2FAmazon-Clone%2Fsignin.html) | url | — | openphish | — | 70 |
| [`hxxps://start-faq-trezr[.]pages[.]dev/robots[.]txt`](https://www.virustotal.com/gui/search/https%3A%2F%2Fstart-faq-trezr.pages.dev%2Frobots.txt) | url | — | openphish | — | 70 |
---

<sub>Generated by [threat-intel-pipeline](https://github.com/Enendugodwin/Threat-Intelligence-Platform) · Sources: URLhaus, Feodo Tracker, ThreatFox, Tor Project, AlienVault OTX · Indicators are defanged for safe display · Outputs: `dist/stix/bundle.json`, `dist/sigma/`, `dist/suricata/ti.rules`, `dist/iocs.csv`, `dist/tor/tor_nodes.txt` (published as the workflow artifact `threat-intel-output`).</sub>
