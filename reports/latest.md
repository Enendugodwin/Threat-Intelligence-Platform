# Threat Intel Pulse — 2026-12-31

**Window:** last 7 days · **Generated:** 2026-12-31T06:56:11Z UTC

| Metric | Value |
| --- | --- |
| Indicators tracked | 70191 |
| New in window | 12792 |
| Malware families (annotated) | 20 |
| ATT&CK techniques (heuristic) | 23 |

## Feed health

| Feed | Indicators this run | Status |
| --- | --- | --- |
| feodo | 5 | ok |
| openphish | 300 | ok |
| circl | 314 | ok |
| tor | 10661 | ok |
| blocklist_de | 3000 | ok |
| binarydefense | 2000 | ok |
| greensnow | 2000 | ok |
| phishing_army | 3000 | ok |
| et_compromised | 1000 | ok |
| urlhaus_filter | 5000 | ok |
| tweetfeed | 1751 | ok |

## Indicators by type

| Type | Total | New |
| --- | --- | --- |
| ipv4 | 45697 | 7860 |
| url | 12266 | 3431 |
| domain | 7222 | 1126 |
| ipv6 | 3865 | 163 |
| sha256 | 926 | 179 |
| md5 | 215 | 33 |

## Tor relay / exit nodes

| Metric | Value |
| --- | --- |
| Nodes tracked | 13564 |
| Exit nodes | 2805 |
| Other relays | 10759 |
| New in window | 826 |

Sample (20 of 13564, source: Tor Project Onionoo):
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
| ClickFix | 250 | 52 | — |
| ValleyRAT | 96 | 5 | — |
| Magecart | 87 | 0 | — |
| Kimsuky | 36 | 2 | — |
| AiTM | 33 | 0 | — |
| cryptoscam | 18 | 0 | — |
| AsyncRAT | 15 | 0 | T1566.001, T1547.001, T1056.001, T1113, T1071.001 |
| infostealer | 13 | 0 | — |
| DPRK | 9 | 0 | — |
| Mirai | 6 | 0 | T1498, T1071.001 |
| PHP2Shell | 4 | 0 | — |
| QakBot | 4 | 0 | T1566.001, T1204.002, T1055, T1071.001, T1105, T1027, T1041 |
| CobaltStrike | 3 | 0 | — |
| VShell | 2 | 0 | — |
| Bashlite | 1 | 0 | — |
| Cobalt Strike | 1 | 0 | T1071.001, T1573, T1055, T1059.001, T1105, T1090 |
| Emotet | 1 | 0 | T1566.001, T1204.002, T1059.005, T1547.001, T1071.001, T1105, T1027 |
| Sliver | 1 | 0 | T1071.001, T1573, T1090, T1055 |
| Unknown malware | 1 | 0 | — |
| Xworm | 1 | 0 | — |

## ATT&CK coverage (heuristic)

| Technique | Name | Tactics | Indicators |
| --- | --- | --- | --- |
| T1566 | Phishing | initial-access | 14314 |
| T1566.002 | Spearphishing Link | initial-access | 14314 |
| T1071.001 | Web Protocols | command-and-control | 54866 |
| T1573 | Encrypted Channel | command-and-control | 5287 |
| T1056.001 | Keylogging | collection, credential-access | 178 |
| T1552.001 | Credentials In Files | credential-access | 170 |
| T1555 | Credentials from Password Stores | credential-access | 170 |
| T1567 | Exfiltration Over Web Service | exfiltration | 170 |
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
| [`hxxps://hasanjamali[.]ir/invitee/download[.]html`](https://www.virustotal.com/gui/search/https%3A%2F%2Fhasanjamali.ir%2Finvitee%2Fdownload.html) | url | — | openphish, tweetfeed | 2026-12-31T06:00:58Z | 70 |
| [`hxxps://onixone[.]com[.]co/UPDATE/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fonixone.com.co%2FUPDATE%2F) | url | — | openphish, tweetfeed | 2026-12-29T04:00:48Z | 70 |
| [`hxxps://www[.]facebook-4[.]blogspot[.]com/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fwww.facebook-4.blogspot.com%2F) | url | — | openphish | — | 70 |
| [`hxxps://u[.]gy/roblox-com-users-4307842826-profile`](https://www.virustotal.com/gui/search/https%3A%2F%2Fu.gy%2Froblox-com-users-4307842826-profile) | url | — | openphish | — | 70 |
| [`hxxps://www[.]roblox[.]com[.]et/users/4307842826/profile`](https://www.virustotal.com/gui/search/https%3A%2F%2Fwww.roblox.com.et%2Fusers%2F4307842826%2Fprofile) | url | — | openphish | — | 70 |
| [`hxxp://costaegarciaadvogados[.]com[.]br/modelo/[.]well-known/pki-validation/Pearson_Anderson_Ltd_Contract_Document[.]html`](https://www.virustotal.com/gui/search/http%3A%2F%2Fcostaegarciaadvogados.com.br%2Fmodelo%2F.well-known%2Fpki-validation%2FPearson_Anderson_Ltd_Contract_Document.html) | url | — | openphish | — | 70 |
| [`hxxp://bwxeanof-lf1g7u7-qt2hf91t-fj3lg1mgkmq-sjcfljqz[.]pages[.]dev/`](https://www.virustotal.com/gui/search/http%3A%2F%2Fbwxeanof-lf1g7u7-qt2hf91t-fj3lg1mgkmq-sjcfljqz.pages.dev%2F) | url | — | openphish | — | 70 |
| [`hxxp://netflix-clone-ten-xi-99[.]vercel[.]app/`](https://www.virustotal.com/gui/search/http%3A%2F%2Fnetflix-clone-ten-xi-99.vercel.app%2F) | url | — | openphish | — | 70 |
| [`hxxps://trezorwlthrds[.]gitbook[.]io/`](https://www.virustotal.com/gui/search/https%3A%2F%2Ftrezorwlthrds.gitbook.io%2F) | url | — | openphish | — | 70 |
| [`hxxp://timgig[.]dpdns[.]org/`](https://www.virustotal.com/gui/search/http%3A%2F%2Ftimgig.dpdns.org%2F) | url | — | openphish | — | 70 |
| [`hxxp://www[.]ikonresmi[.]art/`](https://www.virustotal.com/gui/search/http%3A%2F%2Fwww.ikonresmi.art%2F) | url | — | openphish | — | 70 |
| [`hxxps://netflix-clone-project-10[.]vercel[.]app/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fnetflix-clone-project-10.vercel.app%2F) | url | — | openphish | — | 70 |
| [`hxxps://lbserve[.]com/`](https://www.virustotal.com/gui/search/https%3A%2F%2Flbserve.com%2F) | url | — | openphish | — | 70 |
| [`hxxps://1xlite-25924[.]pro/`](https://www.virustotal.com/gui/search/https%3A%2F%2F1xlite-25924.pro%2F) | url | — | openphish | — | 70 |
| [`hxxps://620842012756-yq7trx2d-4brlqc4cgei-77753942773[.]pages[.]dev/`](https://www.virustotal.com/gui/search/https%3A%2F%2F620842012756-yq7trx2d-4brlqc4cgei-77753942773.pages.dev%2F) | url | — | openphish | — | 70 |
| [`hxxps://www[.]roblox[.]ss/users/5304785699/profile`](https://www.virustotal.com/gui/search/https%3A%2F%2Fwww.roblox.ss%2Fusers%2F5304785699%2Fprofile) | url | — | openphish | — | 70 |
| [`hxxps://kausalamar[.]github[.]io/Netflix-Clone/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fkausalamar.github.io%2FNetflix-Clone%2F) | url | — | openphish | — | 70 |
| [`hxxps://announcements-home-eb2f[.]62110777-860[.]workers[.]dev/overview_library`](https://www.virustotal.com/gui/search/https%3A%2F%2Fannouncements-home-eb2f.62110777-860.workers.dev%2Foverview_library) | url | — | openphish | — | 70 |
| [`hxxps://user-account-check[.]vercel[.]app/login`](https://www.virustotal.com/gui/search/https%3A%2F%2Fuser-account-check.vercel.app%2Flogin) | url | — | openphish | — | 70 |
| [`hxxps://mrityunjaydeepak[.]github[.]io/Netflix_Clone_css_javascript_html[.]github[.]io/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fmrityunjaydeepak.github.io%2FNetflix_Clone_css_javascript_html.github.io%2F) | url | — | openphish | — | 70 |
| [`hxxps://my-project-new[.]biz[.]id/project/gig`](https://www.virustotal.com/gui/search/https%3A%2F%2Fmy-project-new.biz.id%2Fproject%2Fgig) | url | — | openphish | — | 70 |
| [`hxxps://ecngx290[.]inmotionhosting[.]com/~sdwe345/paper/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fecngx290.inmotionhosting.com%2F~sdwe345%2Fpaper%2F) | url | — | openphish | — | 70 |
| [`hxxps://geminilagin-usa[.]gitbook[.]io/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fgeminilagin-usa.gitbook.io%2F) | url | — | openphish | — | 70 |
| [`hxxp://mfacebook[.]com[.]vn/w6h7khmxto?1pW&SYX`](https://www.virustotal.com/gui/search/http%3A%2F%2Fmfacebook.com.vn%2Fw6h7khmxto%3F1pW%26SYX) | url | — | openphish | — | 70 |
| [`hxxps://u[.]gy/www-roblox-com-user-412312556123-profile`](https://www.virustotal.com/gui/search/https%3A%2F%2Fu.gy%2Fwww-roblox-com-user-412312556123-profile) | url | — | openphish | — | 70 |
---

<sub>Generated by [threat-intel-pipeline](https://github.com/Enendugodwin/Threat-Intelligence-Platform) · Sources: URLhaus, Feodo Tracker, ThreatFox, Tor Project, AlienVault OTX · Indicators are defanged for safe display · Outputs: `dist/stix/bundle.json`, `dist/sigma/`, `dist/suricata/ti.rules`, `dist/iocs.csv`, `dist/tor/tor_nodes.txt` (published as the workflow artifact `threat-intel-output`).</sub>
