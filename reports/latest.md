# Threat Intel Pulse — 2026-12-12

**Window:** last 7 days · **Generated:** 2026-12-12T09:47:58Z UTC

| Metric | Value |
| --- | --- |
| Indicators tracked | 69193 |
| New in window | 13593 |
| Malware families (annotated) | 20 |
| ATT&CK techniques (heuristic) | 23 |

## Feed health

| Feed | Indicators this run | Status |
| --- | --- | --- |
| feodo | 5 | ok |
| openphish | 300 | ok |
| circl | 314 | ok |
| tor | 10749 | ok |
| blocklist_de | 3000 | ok |
| binarydefense | 993 | ok |
| greensnow | 2000 | ok |
| phishing_army | 3000 | ok |
| et_compromised | 1000 | ok |
| urlhaus_filter | 5000 | ok |
| tweetfeed | 2626 | ok |

## Indicators by type

| Type | Total | New |
| --- | --- | --- |
| ipv4 | 44314 | 7718 |
| url | 12349 | 3989 |
| domain | 7581 | 1355 |
| ipv6 | 3746 | 146 |
| sha256 | 997 | 316 |
| md5 | 206 | 69 |

## Tor relay / exit nodes

| Metric | Value |
| --- | --- |
| Nodes tracked | 13391 |
| Exit nodes | 2658 |
| Other relays | 10733 |
| New in window | 1070 |

Sample (20 of 13391, source: Tor Project Onionoo):
- `1[.]161[.]139[.]48`
- `1[.]248[.]96[.]163`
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

Full list: `dist/tor/tor_nodes.txt` (in the `threat-intel-output` workflow artifact).
## Top malware families

| Family | Indicators | New | ATT&CK (heuristic) |
| --- | --- | --- | --- |
| ClickFix | 309 | 10 | — |
| Kimsuky | 98 | 22 | — |
| Magecart | 76 | 70 | — |
| ValleyRAT | 63 | 49 | — |
| cryptoscam | 49 | 8 | — |
| Vidar | 37 | 0 | T1555, T1071.001, T1567 |
| AiTM | 21 | 0 | — |
| Formbook | 16 | 0 | T1566.001, T1056.001, T1555, T1071.001, T1567 |
| DPRK | 8 | 8 | — |
| Mirai | 7 | 0 | T1498, T1071.001 |
| Remcos | 5 | 0 | T1566.001, T1547.001, T1056.001, T1113, T1071.001, T1573 |
| infostealer | 5 | 0 | — |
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
| T1566 | Phishing | initial-access | 15445 |
| T1566.002 | Spearphishing Link | initial-access | 15445 |
| T1071.001 | Web Protocols | command-and-control | 52666 |
| T1573 | Encrypted Channel | command-and-control | 5543 |
| T1555 | Credentials from Password Stores | credential-access | 126 |
| T1567 | Exfiltration Over Web Service | exfiltration | 126 |
| T1552.001 | Credentials In Files | credential-access | 107 |
| T1056.001 | Keylogging | collection, credential-access | 95 |
| T1566.001 | Spearphishing Attachment | initial-access | 27 |
| T1055 | Process Injection | defense-evasion, privilege-escalation | 16 |
| T1486 | Data Encrypted for Impact | impact | 16 |
| T1490 | Inhibit System Recovery | impact | 16 |
| T1562.001 | Disable or Modify Tools | defense-evasion | 16 |
| T1105 | Ingress Tool Transfer | command-and-control | 14 |
| T1027 | Obfuscated Files or Information | defense-evasion | 10 |
| T1204.002 | Malicious File | execution | 10 |
| T1498 | Network Denial of Service | impact | 9 |
| T1090 | Proxy | command-and-control | 7 |
| T1547.001 | Registry Run Keys / Startup Folder | persistence, privilege-escalation | 6 |
| T1041 | Exfiltration Over C2 Channel | exfiltration | 5 |
| T1059.005 | Visual Basic | execution | 5 |
| T1113 | Screen Capture | collection | 5 |
| T1059.001 | PowerShell | execution | 3 |

## Notable new indicators

| Indicator (defanged) | Type | Family | Sources | First seen | Confidence |
| --- | --- | --- | --- | --- | --- |
| [`hxxps://bombaygoldanddiamonds[.]com/homepage/drctpadobe[.]html`](https://www.virustotal.com/gui/search/https%3A%2F%2Fbombaygoldanddiamonds.com%2Fhomepage%2Fdrctpadobe.html) | url | — | openphish, tweetfeed | 2026-12-09T12:01:34Z | 70 |
| [`hxxps://docbolotov[.]ru/RED/madeinchina/madeinchina/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fdocbolotov.ru%2FRED%2Fmadeinchina%2Fmadeinchina%2F) | url | — | openphish, tweetfeed | 2026-12-07T12:10:25Z | 70 |
| [`hxxp://www[.]bancol-three[.]vercel[.]app/`](https://www.virustotal.com/gui/search/http%3A%2F%2Fwww.bancol-three.vercel.app%2F) | url | — | openphish | — | 70 |
| [`hxxp://pgslot-truewallet-official[.]pages[.]dev/`](https://www.virustotal.com/gui/search/http%3A%2F%2Fpgslot-truewallet-official.pages.dev%2F) | url | — | openphish | — | 70 |
| [`hxxps://infosec[.]fit/?r=e6651b65-7ac3-45de-871f-ec6f22e70219&rg=eu`](https://www.virustotal.com/gui/search/https%3A%2F%2Finfosec.fit%2F%3Fr%3De6651b65-7ac3-45de-871f-ec6f22e70219%26rg%3Deu) | url | — | openphish | — | 70 |
| [`hxxps://accounts[.]zoriveli[.]com/fl/SV9aLQ/SLEaMVILOZ?continue=https%3A%2F%2Faccounts[.]zoriveli[.]com%2F&followup=https%3A%2F%2Faccounts[.]zoriveli[.]com%2F&flowEntry=ServiceLogin&flowName=GlifWebSignIn&dsh=S3751726892%3A1796471282761980`](https://www.virustotal.com/gui/search/https%3A%2F%2Faccounts.zoriveli.com%2Ffl%2FSV9aLQ%2FSLEaMVILOZ%3Fcontinue%3Dhttps%253A%252F%252Faccounts.zoriveli.com%252F%26followup%3Dhttps%253A%252F%252Faccounts.zoriveli.com%252F%26flowEntry%3DServiceLogin%26flowName%3DGlifWebSignIn%26dsh%3DS3751726892%253A1796471282761980) | url | — | openphish | — | 70 |
| [`hxxps://accounts[.]zoriveli[.]com/`](https://www.virustotal.com/gui/search/https%3A%2F%2Faccounts.zoriveli.com%2F) | url | — | openphish | — | 70 |
| [`hxxp://bybitr[.]top/`](https://www.virustotal.com/gui/search/http%3A%2F%2Fbybitr.top%2F) | url | — | openphish | — | 70 |
| [`hxxp://a32tr-2[.]aidalarue80y544ils3[.]workers[.]dev/`](https://www.virustotal.com/gui/search/http%3A%2F%2Fa32tr-2.aidalarue80y544ils3.workers.dev%2F) | url | — | openphish | — | 70 |
| [`hxxp://abc45-20[.]colemancarlo418htj2[.]workers[.]dev/`](https://www.virustotal.com/gui/search/http%3A%2F%2Fabc45-20.colemancarlo418htj2.workers.dev%2F) | url | — | openphish | — | 70 |
| [`hxxps://whastsaqq[.]com/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fwhastsaqq.com%2F) | url | — | openphish | — | 70 |
| [`hxxp://www[.]messenger-clone-mocha[.]vercel[.]app/`](https://www.virustotal.com/gui/search/http%3A%2F%2Fwww.messenger-clone-mocha.vercel.app%2F) | url | — | openphish | — | 70 |
| [`hxxp://4f8mi-wkf-7qtr-yww4o-02122026-aa[.]pages[.]dev/`](https://www.virustotal.com/gui/search/http%3A%2F%2F4f8mi-wkf-7qtr-yww4o-02122026-aa.pages.dev%2F) | url | — | openphish | — | 70 |
| [`hxxps://stalwart-duckanoo-51434b[.]netlify[.]app/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fstalwart-duckanoo-51434b.netlify.app%2F) | url | — | openphish | — | 70 |
| [`hxxp://xcjkw3ehuidc-sdjgdv8wejhzxcwa21xz[.]vercel[.]app/`](https://www.virustotal.com/gui/search/http%3A%2F%2Fxcjkw3ehuidc-sdjgdv8wejhzxcwa21xz.vercel.app%2F) | url | — | openphish | — | 70 |
| [`hxxps://messenger-clone-mocha[.]vercel[.]app/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fmessenger-clone-mocha.vercel.app%2F) | url | — | openphish | — | 70 |
| [`hxxp://messenger-clone-mu[.]vercel[.]app/`](https://www.virustotal.com/gui/search/http%3A%2F%2Fmessenger-clone-mu.vercel.app%2F) | url | — | openphish | — | 70 |
| [`hxxps://go6739[.]craftum[.]io/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fgo6739.craftum.io%2F) | url | — | openphish | — | 70 |
| [`hxxp://jaiminijain[.]github[.]io/netflix`](https://www.virustotal.com/gui/search/http%3A%2F%2Fjaiminijain.github.io%2Fnetflix) | url | — | openphish | — | 70 |
| [`hxxp://gleaming-madeleine-7d87cd[.]netlify[.]app/`](https://www.virustotal.com/gui/search/http%3A%2F%2Fgleaming-madeleine-7d87cd.netlify.app%2F) | url | — | openphish | — | 70 |
| [`hxxp://m[.]105655999[.]com/`](https://www.virustotal.com/gui/search/http%3A%2F%2Fm.105655999.com%2F) | url | — | openphish | — | 70 |
| [`hxxp://m[.]1086ss[.]com/`](https://www.virustotal.com/gui/search/http%3A%2F%2Fm.1086ss.com%2F) | url | — | openphish | — | 70 |
| [`hxxps://site-bhngsgown[.]godaddysites[.]com/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fsite-bhngsgown.godaddysites.com%2F) | url | — | openphish | — | 70 |
| [`hxxps://site-br7dyx2gy[.]godaddysites[.]com/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fsite-br7dyx2gy.godaddysites.com%2F) | url | — | openphish | — | 70 |
| [`hxxps://www[.]roblox[.]com[.]ss/users/5827510563/profile`](https://www.virustotal.com/gui/search/https%3A%2F%2Fwww.roblox.com.ss%2Fusers%2F5827510563%2Fprofile) | url | — | openphish | — | 70 |
---

<sub>Generated by [threat-intel-pipeline](https://github.com/Enendugodwin/Threat-Intelligence-Platform) · Sources: URLhaus, Feodo Tracker, ThreatFox, Tor Project, AlienVault OTX · Indicators are defanged for safe display · Outputs: `dist/stix/bundle.json`, `dist/sigma/`, `dist/suricata/ti.rules`, `dist/iocs.csv`, `dist/tor/tor_nodes.txt` (published as the workflow artifact `threat-intel-output`).</sub>
