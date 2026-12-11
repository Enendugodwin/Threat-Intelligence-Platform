# Threat Intel Pulse — 2026-12-11

**Window:** last 7 days · **Generated:** 2026-12-11T15:27:13Z UTC

| Metric | Value |
| --- | --- |
| Indicators tracked | 69414 |
| New in window | 14410 |
| Malware families (annotated) | 20 |
| ATT&CK techniques (heuristic) | 23 |

## Feed health

| Feed | Indicators this run | Status |
| --- | --- | --- |
| feodo | 5 | ok |
| openphish | 300 | ok |
| circl | 314 | ok |
| tor | 10665 | ok |
| blocklist_de | 3000 | ok |
| binarydefense | 553 | ok |
| greensnow | 2000 | ok |
| phishing_army | 3000 | ok |
| et_compromised | 1000 | ok |
| urlhaus_filter | 5000 | ok |
| tweetfeed | 2814 | ok |

## Indicators by type

| Type | Total | New |
| --- | --- | --- |
| ipv4 | 44203 | 8022 |
| url | 12621 | 4377 |
| domain | 7626 | 1453 |
| ipv6 | 3750 | 154 |
| sha256 | 980 | 321 |
| md5 | 234 | 83 |

## Tor relay / exit nodes

| Metric | Value |
| --- | --- |
| Nodes tracked | 13216 |
| Exit nodes | 2485 |
| Other relays | 10731 |
| New in window | 930 |

Sample (20 of 13216, source: Tor Project Onionoo):
- `1[.]161[.]139[.]48`
- `1[.]34[.]44[.]234`
- `100[.]1[.]157[.]102`
- `100[.]12[.]167[.]245`
- `100[.]2[.]63[.]41`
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
- `102[.]130[.]119[.]48`

Full list: `dist/tor/tor_nodes.txt` (in the `threat-intel-output` workflow artifact).
## Top malware families

| Family | Indicators | New | ATT&CK (heuristic) |
| --- | --- | --- | --- |
| ClickFix | 318 | 23 | — |
| Kimsuky | 98 | 22 | — |
| Magecart | 76 | 70 | — |
| ValleyRAT | 63 | 49 | — |
| cryptoscam | 49 | 28 | — |
| Vidar | 37 | 6 | T1555, T1071.001, T1567 |
| AiTM | 21 | 0 | — |
| Formbook | 16 | 0 | T1566.001, T1056.001, T1555, T1071.001, T1567 |
| DPRK | 8 | 8 | — |
| Mirai | 7 | 0 | T1498, T1071.001 |
| Remcos | 6 | 0 | T1566.001, T1547.001, T1056.001, T1113, T1071.001, T1573 |
| infostealer | 6 | 0 | — |
| GuLoader | 4 | 0 | T1027, T1059.005, T1055, T1105 |
| MustangPanda | 4 | 0 | — |
| QakBot | 4 | 0 | T1566.001, T1204.002, T1055, T1071.001, T1105, T1027, T1041 |
| Sliver | 4 | 0 | T1071.001, T1573, T1090, T1055 |
| Cobalt Strike | 3 | 0 | T1071.001, T1573, T1055, T1059.001, T1105, T1090 |
| CobaltStrike | 3 | 3 | — |
| Mispadu | 3 | 0 | — |
| Unknown malware | 3 | 0 | — |

## ATT&CK coverage (heuristic)

| Technique | Name | Tactics | Indicators |
| --- | --- | --- | --- |
| T1566 | Phishing | initial-access | 15762 |
| T1566.002 | Spearphishing Link | initial-access | 15762 |
| T1071.001 | Web Protocols | command-and-control | 52555 |
| T1573 | Encrypted Channel | command-and-control | 5251 |
| T1555 | Credentials from Password Stores | credential-access | 128 |
| T1567 | Exfiltration Over Web Service | exfiltration | 128 |
| T1552.001 | Credentials In Files | credential-access | 109 |
| T1056.001 | Keylogging | collection, credential-access | 93 |
| T1566.001 | Spearphishing Attachment | initial-access | 28 |
| T1486 | Data Encrypted for Impact | impact | 18 |
| T1490 | Inhibit System Recovery | impact | 18 |
| T1562.001 | Disable or Modify Tools | defense-evasion | 18 |
| T1055 | Process Injection | defense-evasion, privilege-escalation | 16 |
| T1105 | Ingress Tool Transfer | command-and-control | 14 |
| T1027 | Obfuscated Files or Information | defense-evasion | 10 |
| T1204.002 | Malicious File | execution | 10 |
| T1498 | Network Denial of Service | impact | 9 |
| T1090 | Proxy | command-and-control | 7 |
| T1547.001 | Registry Run Keys / Startup Folder | persistence, privilege-escalation | 7 |
| T1113 | Screen Capture | collection | 6 |
| T1041 | Exfiltration Over C2 Channel | exfiltration | 5 |
| T1059.005 | Visual Basic | execution | 5 |
| T1059.001 | PowerShell | execution | 3 |

## Notable new indicators

| Indicator (defanged) | Type | Family | Sources | First seen | Confidence |
| --- | --- | --- | --- | --- | --- |
| [`hxxps://bombaygoldanddiamonds[.]com/homepage/drctpadobe[.]html`](https://www.virustotal.com/gui/search/https%3A%2F%2Fbombaygoldanddiamonds.com%2Fhomepage%2Fdrctpadobe.html) | url | — | openphish, tweetfeed | 2026-12-09T12:01:34Z | 70 |
| [`hxxps://docbolotov[.]ru/RED/madeinchina/madeinchina/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fdocbolotov.ru%2FRED%2Fmadeinchina%2Fmadeinchina%2F) | url | — | openphish, tweetfeed | 2026-12-07T12:10:25Z | 70 |
| [`hxxp://itm[.]ebay[.]co[.]uk[.]6e960cfc01e049[.]de/aw/eBayISAPIdll/01KGJ6AGTEYS8VNABTAH1DE3YS/7d2a13a39cbe24380978f354290c0/1`](https://www.virustotal.com/gui/search/http%3A%2F%2Fitm.ebay.co.uk.6e960cfc01e049.de%2Faw%2FeBayISAPIdll%2F01KGJ6AGTEYS8VNABTAH1DE3YS%2F7d2a13a39cbe24380978f354290c0%2F1) | url | — | openphish, tweetfeed | 2026-12-05T13:02:08Z | 70 |
| [`hxxp://gwsncz[.]top/`](https://www.virustotal.com/gui/search/http%3A%2F%2Fgwsncz.top%2F) | url | — | openphish | — | 70 |
| [`hxxps://erlval-sas[.]com/cloud/q/1674/`](https://www.virustotal.com/gui/search/https%3A%2F%2Ferlval-sas.com%2Fcloud%2Fq%2F1674%2F) | url | — | openphish | — | 70 |
| [`hxxps://mydpd[.]mpwjs[.]cc/track-ch`](https://www.virustotal.com/gui/search/https%3A%2F%2Fmydpd.mpwjs.cc%2Ftrack-ch) | url | — | openphish | — | 70 |
| [`hxxps://de6060[.]craftum[.]io/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fde6060.craftum.io%2F) | url | — | openphish | — | 70 |
| [`hxxp://whiskey-md-site-b544cfdc[.]pages[.]dev/`](https://www.virustotal.com/gui/search/http%3A%2F%2Fwhiskey-md-site-b544cfdc.pages.dev%2F) | url | — | openphish | — | 70 |
| [`hxxp://ceroaeroi[.]help/`](https://www.virustotal.com/gui/search/http%3A%2F%2Fceroaeroi.help%2F) | url | — | openphish | — | 70 |
| [`hxxps://stalwart-bienenstitch-4b3b5f[.]netlify[.]app/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fstalwart-bienenstitch-4b3b5f.netlify.app%2F) | url | — | openphish | — | 70 |
| [`hxxp://abcvf13-17[.]myrtieblanca7ui6547ig9[.]workers[.]dev/`](https://www.virustotal.com/gui/search/http%3A%2F%2Fabcvf13-17.myrtieblanca7ui6547ig9.workers.dev%2F) | url | — | openphish | — | 70 |
| [`hxxp://docx[.]amplify[.]app/`](https://www.virustotal.com/gui/search/http%3A%2F%2Fdocx.amplify.app%2F) | url | — | openphish | — | 70 |
| [`hxxps://zelmorquandralis-qelbravexonium-nexplaventhis-zorath[.]pages[.]dev/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fzelmorquandralis-qelbravexonium-nexplaventhis-zorath.pages.dev%2F) | url | — | openphish | — | 70 |
| [`hxxp://ifps62-1gso2ip5h-arcadawebapps2[.]vercel[.]app/`](https://www.virustotal.com/gui/search/http%3A%2F%2Fifps62-1gso2ip5h-arcadawebapps2.vercel.app%2F) | url | — | openphish | — | 70 |
| [`hxxp://resplendent-moxie-634ae9[.]netlify[.]app/`](https://www.virustotal.com/gui/search/http%3A%2F%2Fresplendent-moxie-634ae9.netlify.app%2F) | url | — | openphish | — | 70 |
| [`hxxp://info-pemenang88[.]blogspot[.]com/`](https://www.virustotal.com/gui/search/http%3A%2F%2Finfo-pemenang88.blogspot.com%2F) | url | — | openphish | — | 70 |
| [`hxxp://d4n4gr4r1skonfliemasl[.]pages[.]dev/robots[.]txt`](https://www.virustotal.com/gui/search/http%3A%2F%2Fd4n4gr4r1skonfliemasl.pages.dev%2Frobots.txt) | url | — | openphish | — | 70 |
| [`hxxp://id1038[.]media-agency-manage[.]com/`](https://www.virustotal.com/gui/search/http%3A%2F%2Fid1038.media-agency-manage.com%2F) | url | — | openphish | — | 70 |
| [`hxxp://onlineepaiy[.]weebly[.]com/`](https://www.virustotal.com/gui/search/http%3A%2F%2Fonlineepaiy.weebly.com%2F) | url | — | openphish | — | 70 |
| [`hxxp://3888-20260612[.]36503888[.]com/`](https://www.virustotal.com/gui/search/http%3A%2F%2F3888-20260612.36503888.com%2F) | url | — | openphish | — | 70 |
| [`hxxp://public-desktop-sso[.]square[.]site/`](https://www.virustotal.com/gui/search/http%3A%2F%2Fpublic-desktop-sso.square.site%2F) | url | — | openphish | — | 70 |
| [`hxxp://0365tt[.]com/fish/172`](https://www.virustotal.com/gui/search/http%3A%2F%2F0365tt.com%2Ffish%2F172) | url | — | openphish | — | 70 |
| [`hxxps://f005[.]backblazeb2[.]com/file/limbyss/SignintoXfinity[.]html`](https://www.virustotal.com/gui/search/https%3A%2F%2Ff005.backblazeb2.com%2Ffile%2Flimbyss%2FSignintoXfinity.html) | url | — | openphish | — | 70 |
| [`hxxp://giftshopee-129[.]blogspot[.]com/`](https://www.virustotal.com/gui/search/http%3A%2F%2Fgiftshopee-129.blogspot.com%2F) | url | — | openphish | — | 70 |
| [`hxxps://spetrum-mail-493t5[.]square[.]site/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fspetrum-mail-493t5.square.site%2F) | url | — | openphish | — | 70 |
---

<sub>Generated by [threat-intel-pipeline](https://github.com/Enendugodwin/Threat-Intelligence-Platform) · Sources: URLhaus, Feodo Tracker, ThreatFox, Tor Project, AlienVault OTX · Indicators are defanged for safe display · Outputs: `dist/stix/bundle.json`, `dist/sigma/`, `dist/suricata/ti.rules`, `dist/iocs.csv`, `dist/tor/tor_nodes.txt` (published as the workflow artifact `threat-intel-output`).</sub>
