# Threat Intel Pulse — 2026-12-27

**Window:** last 7 days · **Generated:** 2026-12-27T06:06:33Z UTC

| Metric | Value |
| --- | --- |
| Indicators tracked | 70373 |
| New in window | 13291 |
| Malware families (annotated) | 20 |
| ATT&CK techniques (heuristic) | 23 |

## Feed health

| Feed | Indicators this run | Status |
| --- | --- | --- |
| feodo | 5 | ok |
| openphish | 284 | ok |
| circl | 314 | ok |
| tor | 10662 | ok |
| blocklist_de | 3000 | ok |
| binarydefense | 2000 | ok |
| greensnow | 2000 | ok |
| phishing_army | 3000 | ok |
| et_compromised | 1000 | ok |
| urlhaus_filter | 5000 | ok |
| tweetfeed | 2238 | ok |

## Indicators by type

| Type | Total | New |
| --- | --- | --- |
| ipv4 | 45569 | 7820 |
| url | 12526 | 3970 |
| domain | 7272 | 1125 |
| ipv6 | 3847 | 120 |
| sha256 | 933 | 202 |
| md5 | 226 | 54 |

## Tor relay / exit nodes

| Metric | Value |
| --- | --- |
| Nodes tracked | 13551 |
| Exit nodes | 2799 |
| Other relays | 10752 |
| New in window | 758 |

Sample (20 of 13551, source: Tor Project Onionoo):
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
| ClickFix | 205 | 22 | — |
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
| T1566 | Phishing | initial-access | 14929 |
| T1566.002 | Spearphishing Link | initial-access | 14929 |
| T1071.001 | Web Protocols | command-and-control | 54401 |
| T1573 | Encrypted Channel | command-and-control | 5645 |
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
| [`hxxps://balkavi-zurmelo-cu20[.]pages[.]dev/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fbalkavi-zurmelo-cu20.pages.dev%2F) | url | — | openphish | — | 70 |
| [`hxxps://balkumo-ravzari-cu20[.]pages[.]dev/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fbalkumo-ravzari-cu20.pages.dev%2F) | url | — | openphish | — | 70 |
| [`hxxps://balkori-vazdumi-cu19[.]pages[.]dev/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fbalkori-vazdumi-cu19.pages.dev%2F) | url | — | openphish | — | 70 |
| [`hxxps://balkeri-zumvani-cu19[.]pages[.]dev/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fbalkeri-zumvani-cu19.pages.dev%2F) | url | — | openphish | — | 70 |
| [`hxxps://balkumo-zernavi-cu19[.]pages[.]dev/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fbalkumo-zernavi-cu19.pages.dev%2F) | url | — | openphish | — | 70 |
| [`hxxps://balkori-zendumo-cu20[.]pages[.]dev/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fbalkori-zendumo-cu20.pages.dev%2F) | url | — | openphish | — | 70 |
| [`hxxp://www[.]shopee661[.]blogspot[.]com/`](https://www.virustotal.com/gui/search/http%3A%2F%2Fwww.shopee661.blogspot.com%2F) | url | — | openphish | — | 70 |
| [`hxxp://roblox[.]com[.]ss/communities/3260715211/TelanthricTTD`](https://www.virustotal.com/gui/search/http%3A%2F%2Froblox.com.ss%2Fcommunities%2F3260715211%2FTelanthricTTD) | url | — | openphish | — | 70 |
| [`hxxps://accounts-e58773c1[.]ghapsiingapore[.]workers[.]dev/`](https://www.virustotal.com/gui/search/https%3A%2F%2Faccounts-e58773c1.ghapsiingapore.workers.dev%2F) | url | — | openphish | — | 70 |
| [`hxxps://undianshopeeramadhan2020[.]blogspot[.]com/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fundianshopeeramadhan2020.blogspot.com%2F) | url | — | openphish | — | 70 |
| [`hxxp://pemenangshopee324[.]blogspot[.]com/`](https://www.virustotal.com/gui/search/http%3A%2F%2Fpemenangshopee324.blogspot.com%2F) | url | — | openphish | — | 70 |
| [`hxxps://facebook-channel[.]blogspot[.]com/`](https://www.virustotal.com/gui/search/https%3A%2F%2Ffacebook-channel.blogspot.com%2F) | url | — | openphish | — | 70 |
| [`hxxps://instagram-login-clone-three[.]vercel[.]app/`](https://www.virustotal.com/gui/search/https%3A%2F%2Finstagram-login-clone-three.vercel.app%2F) | url | — | openphish | — | 70 |
| [`hxxps://www[.]instagram-login-clone-three[.]vercel[.]app/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fwww.instagram-login-clone-three.vercel.app%2F) | url | — | openphish | — | 70 |
| [`hxxp://faceb00kloginpage[.]blogspot[.]com/?m=1`](https://www.virustotal.com/gui/search/http%3A%2F%2Ffaceb00kloginpage.blogspot.com%2F%3Fm%3D1) | url | — | openphish | — | 70 |
| [`hxxps://www[.]instagram-teal[.]vercel[.]app/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fwww.instagram-teal.vercel.app%2F) | url | — | openphish | — | 70 |
| [`hxxps://www[.]instagram-clone-amber[.]vercel[.]app/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fwww.instagram-clone-amber.vercel.app%2F) | url | — | openphish | — | 70 |
| [`hxxps://instagram-clone-amber[.]vercel[.]app/`](https://www.virustotal.com/gui/search/https%3A%2F%2Finstagram-clone-amber.vercel.app%2F) | url | — | openphish | — | 70 |
| [`hxxps://rakuview[.]trade/`](https://www.virustotal.com/gui/search/https%3A%2F%2Frakuview.trade%2F) | url | — | openphish | — | 70 |
| [`hxxps://m365[.]cloud[.]microsoft[.]go[.]fivestarpf[.]com/?trysignin=0`](https://www.virustotal.com/gui/search/https%3A%2F%2Fm365.cloud.microsoft.go.fivestarpf.com%2F%3Ftrysignin%3D0) | url | — | openphish | — | 70 |
| [`hxxps://www[.]office[.]com[.]go[.]fivestarpf[.]com/landingv2`](https://www.virustotal.com/gui/search/https%3A%2F%2Fwww.office.com.go.fivestarpf.com%2Flandingv2) | url | — | openphish | — | 70 |
| [`hxxp://to[.]lk/TeuyOv`](https://www.virustotal.com/gui/search/http%3A%2F%2Fto.lk%2FTeuyOv) | url | — | openphish | — | 70 |
| [`hxxps://www[.]roblox[.]com[.]ss/users/8053293013/profile`](https://www.virustotal.com/gui/search/https%3A%2F%2Fwww.roblox.com.ss%2Fusers%2F8053293013%2Fprofile) | url | — | openphish | — | 70 |
| [`hxxps://rbcroyalbank[.]vercel[.]app/client/login`](https://www.virustotal.com/gui/search/https%3A%2F%2Frbcroyalbank.vercel.app%2Fclient%2Flogin) | url | — | openphish | — | 70 |
| [`hxxp://ba7gh-0qw-w1no-38d7a-12122026-aa[.]pages[.]dev/`](https://www.virustotal.com/gui/search/http%3A%2F%2Fba7gh-0qw-w1no-38d7a-12122026-aa.pages.dev%2F) | url | — | openphish | — | 70 |
---

<sub>Generated by [threat-intel-pipeline](https://github.com/Enendugodwin/Threat-Intelligence-Platform) · Sources: URLhaus, Feodo Tracker, ThreatFox, Tor Project, AlienVault OTX · Indicators are defanged for safe display · Outputs: `dist/stix/bundle.json`, `dist/sigma/`, `dist/suricata/ti.rules`, `dist/iocs.csv`, `dist/tor/tor_nodes.txt` (published as the workflow artifact `threat-intel-output`).</sub>
