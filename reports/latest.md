# Threat Intel Pulse — 2026-12-26

**Window:** last 7 days · **Generated:** 2026-12-26T22:08:29Z UTC

| Metric | Value |
| --- | --- |
| Indicators tracked | 69718 |
| New in window | 13453 |
| Malware families (annotated) | 20 |
| ATT&CK techniques (heuristic) | 23 |

## Feed health

| Feed | Indicators this run | Status |
| --- | --- | --- |
| feodo | 5 | ok |
| openphish | 300 | ok |
| circl | 314 | ok |
| tor | 10680 | ok |
| blocklist_de | 3000 | ok |
| binarydefense | 2000 | ok |
| greensnow | 1822 | ok |
| phishing_army | 3000 | ok |
| et_compromised | 1000 | ok |
| urlhaus_filter | 5000 | ok |
| tweetfeed | 2493 | ok |

## Indicators by type

| Type | Total | New |
| --- | --- | --- |
| ipv4 | 45130 | 7900 |
| url | 12364 | 4067 |
| domain | 7227 | 1110 |
| ipv6 | 3845 | 122 |
| sha256 | 926 | 200 |
| md5 | 226 | 54 |

## Tor relay / exit nodes

| Metric | Value |
| --- | --- |
| Nodes tracked | 13523 |
| Exit nodes | 2799 |
| Other relays | 10724 |
| New in window | 769 |

Sample (20 of 13523, source: Tor Project Onionoo):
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
| ClickFix | 205 | 24 | — |
| ValleyRAT | 96 | 19 | — |
| Magecart | 91 | 0 | — |
| cryptoscam | 43 | 8 | — |
| Kimsuky | 36 | 2 | — |
| AiTM | 33 | 33 | — |
| Vidar | 30 | 0 | T1555, T1071.001, T1567 |
| AsyncRAT | 15 | 0 | T1566.001, T1547.001, T1056.001, T1113, T1071.001 |
| infostealer | 13 | 8 | — |
| DPRK | 9 | 0 | — |
| Mirai | 6 | 0 | T1498, T1071.001 |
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
| T1566 | Phishing | initial-access | 14756 |
| T1566.002 | Spearphishing Link | initial-access | 14756 |
| T1071.001 | Web Protocols | command-and-control | 53923 |
| T1573 | Encrypted Channel | command-and-control | 5563 |
| T1552.001 | Credentials In Files | credential-access | 206 |
| T1555 | Credentials from Password Stores | credential-access | 206 |
| T1567 | Exfiltration Over Web Service | exfiltration | 206 |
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
| [`hxxps://binance[.]crn452t99[.]support/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fbinance.crn452t99.support%2F) | url | — | openphish | — | 70 |
| [`hxxps://www[.]roblox[.]com[.]ss/communities/3086969899/GiveawayGroup`](https://www.virustotal.com/gui/search/https%3A%2F%2Fwww.roblox.com.ss%2Fcommunities%2F3086969899%2FGiveawayGroup) | url | — | openphish | — | 70 |
| [`hxxp://www[.]tailwind-facebook-project[.]vercel[.]app/`](https://www.virustotal.com/gui/search/http%3A%2F%2Fwww.tailwind-facebook-project.vercel.app%2F) | url | — | openphish | — | 70 |
| [`hxxp://www[.]facebook-eight-orcin[.]vercel[.]app/`](https://www.virustotal.com/gui/search/http%3A%2F%2Fwww.facebook-eight-orcin.vercel.app%2F) | url | — | openphish | — | 70 |
| [`hxxps://microsoft-customer-center[.]gitbook[.]io/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fmicrosoft-customer-center.gitbook.io%2F) | url | — | openphish | — | 70 |
| [`hxxp://ripple-bank-ss[.]vercel[.]app/`](https://www.virustotal.com/gui/search/http%3A%2F%2Fripple-bank-ss.vercel.app%2F) | url | — | openphish | — | 70 |
| [`hxxps://poshmark[.]3682941[.]shop/183250184`](https://www.virustotal.com/gui/search/https%3A%2F%2Fposhmark.3682941.shop%2F183250184) | url | — | openphish | — | 70 |
| [`hxxps://www[.]rbcroyalbank[.]vercel[.]app/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fwww.rbcroyalbank.vercel.app%2F) | url | — | openphish | — | 70 |
| [`hxxps://facebooklogin19[.]blogspot[.]com/`](https://www.virustotal.com/gui/search/https%3A%2F%2Ffacebooklogin19.blogspot.com%2F) | url | — | openphish | — | 70 |
| [`hxxps://www[.]facebooklogin19[.]blogspot[.]com/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fwww.facebooklogin19.blogspot.com%2F) | url | — | openphish | — | 70 |
| [`hxxp://ficohsahnseguro[.]vercel[.]app/home[.]html/`](https://www.virustotal.com/gui/search/http%3A%2F%2Fficohsahnseguro.vercel.app%2Fhome.html%2F) | url | — | openphish | — | 70 |
| [`hxxp://www[.]infoshopee28[.]blogspot[.]com/`](https://www.virustotal.com/gui/search/http%3A%2F%2Fwww.infoshopee28.blogspot.com%2F) | url | — | openphish | — | 70 |
| [`hxxp://www[.]ledgerlatestupdates[.]com/`](https://www.virustotal.com/gui/search/http%3A%2F%2Fwww.ledgerlatestupdates.com%2F) | url | — | openphish | — | 70 |
| [`hxxp://www[.]bellmailupdateavailable[.]weebly[.]com/`](https://www.virustotal.com/gui/search/http%3A%2F%2Fwww.bellmailupdateavailable.weebly.com%2F) | url | — | openphish | — | 70 |
| [`hxxps://apple-security[.]app/aU3V36/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fapple-security.app%2FaU3V36%2F) | url | — | openphish | — | 70 |
| [`hxxps://www[.]facebook-sa[.]blogspot[.]com/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fwww.facebook-sa.blogspot.com%2F) | url | — | openphish | — | 70 |
| [`hxxps://goo[.]su/Rot8U`](https://www.virustotal.com/gui/search/https%3A%2F%2Fgoo.su%2FRot8U) | url | — | openphish | — | 70 |
| [`hxxps://testwalid47-code[.]github[.]io/rbxo/`](https://www.virustotal.com/gui/search/https%3A%2F%2Ftestwalid47-code.github.io%2Frbxo%2F) | url | — | openphish | — | 70 |
| [`hxxps://sanatxtripathi[.]github[.]io/Sem_1_Project_E-commerce/clone[.]html`](https://www.virustotal.com/gui/search/https%3A%2F%2Fsanatxtripathi.github.io%2FSem_1_Project_E-commerce%2Fclone.html) | url | — | openphish | — | 70 |
| [`hxxps://qcc-v4o-q91w-o7m-397hs-lgy[.]pages[.]dev/send_appeal_request/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fqcc-v4o-q91w-o7m-397hs-lgy.pages.dev%2Fsend_appeal_request%2F) | url | — | openphish | — | 70 |
| [`hxxps://member27[.]business-partner-center[.]com/meta[.]html`](https://www.virustotal.com/gui/search/https%3A%2F%2Fmember27.business-partner-center.com%2Fmeta.html) | url | — | openphish | — | 70 |
| [`hxxps://ggbrosceip[.]github[.]io/Ig-pagesj/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fggbrosceip.github.io%2FIg-pagesj%2F) | url | — | openphish | — | 70 |
| [`hxxps://pagina-facebook[.]vercel[.]app/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fpagina-facebook.vercel.app%2F) | url | — | openphish | — | 70 |
| [`hxxps://www[.]kraken[.]plat-forme[.]com/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fwww.kraken.plat-forme.com%2F) | url | — | openphish | — | 70 |
| [`hxxp://juhipanday84-beep[.]github[.]io/Netflix-Clone`](https://www.virustotal.com/gui/search/http%3A%2F%2Fjuhipanday84-beep.github.io%2FNetflix-Clone) | url | — | openphish | — | 70 |
---

<sub>Generated by [threat-intel-pipeline](https://github.com/Enendugodwin/Threat-Intelligence-Platform) · Sources: URLhaus, Feodo Tracker, ThreatFox, Tor Project, AlienVault OTX · Indicators are defanged for safe display · Outputs: `dist/stix/bundle.json`, `dist/sigma/`, `dist/suricata/ti.rules`, `dist/iocs.csv`, `dist/tor/tor_nodes.txt` (published as the workflow artifact `threat-intel-output`).</sub>
