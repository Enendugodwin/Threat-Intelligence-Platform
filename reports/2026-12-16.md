# Threat Intel Pulse — 2026-12-16

**Window:** last 7 days · **Generated:** 2026-12-16T21:16:27Z UTC

| Metric | Value |
| --- | --- |
| Indicators tracked | 69072 |
| New in window | 14289 |
| Malware families (annotated) | 20 |
| ATT&CK techniques (heuristic) | 23 |

## Feed health

| Feed | Indicators this run | Status |
| --- | --- | --- |
| feodo | 5 | ok |
| openphish | 300 | ok |
| circl | 314 | ok |
| tor | 10559 | ok |
| blocklist_de | 3000 | ok |
| binarydefense | 1106 | ok |
| greensnow | 2000 | ok |
| phishing_army | 3000 | ok |
| et_compromised | 1000 | ok |
| urlhaus_filter | 5000 | ok |
| tweetfeed | 2401 | ok |

## Indicators by type

| Type | Total | New |
| --- | --- | --- |
| ipv4 | 44976 | 8599 |
| url | 11999 | 3788 |
| domain | 7138 | 1337 |
| ipv6 | 3814 | 225 |
| sha256 | 938 | 264 |
| md5 | 207 | 76 |

## Tor relay / exit nodes

| Metric | Value |
| --- | --- |
| Nodes tracked | 13530 |
| Exit nodes | 2773 |
| Other relays | 10757 |
| New in window | 1170 |

Sample (20 of 13530, source: Tor Project Onionoo):
- `1[.]161[.]139[.]48`
- `1[.]248[.]96[.]163`
- `1[.]34[.]44[.]234`
- `100[.]1[.]157[.]102`
- `100[.]12[.]167[.]245`
- `100[.]2[.]63[.]41`
- `100[.]35[.]52[.]216`
- `100[.]35[.]68[.]51`
- `100[.]35[.]77[.]36`
- `100[.]42[.]29[.]161`
- `100[.]42[.]29[.]162`
- `100[.]42[.]29[.]163`
- `100[.]8[.]164[.]103`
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
| ClickFix | 139 | 12 | — |
| Magecart | 80 | 12 | — |
| ValleyRAT | 77 | 63 | — |
| Kimsuky | 65 | 12 | — |
| cryptoscam | 44 | 6 | — |
| Vidar | 37 | 0 | T1555, T1071.001, T1567 |
| Formbook | 16 | 0 | T1566.001, T1056.001, T1555, T1071.001, T1567 |
| AsyncRAT | 15 | 15 | T1566.001, T1547.001, T1056.001, T1113, T1071.001 |
| AiTM | 13 | 0 | — |
| DPRK | 8 | 8 | — |
| Mirai | 6 | 0 | T1498, T1071.001 |
| infostealer | 5 | 0 | — |
| GuLoader | 4 | 0 | T1027, T1059.005, T1055, T1105 |
| QakBot | 4 | 0 | T1566.001, T1204.002, T1055, T1071.001, T1105, T1027, T1041 |
| Sliver | 4 | 0 | T1071.001, T1573, T1090, T1055 |
| Cobalt Strike | 3 | 0 | T1071.001, T1573, T1055, T1059.001, T1105, T1090 |
| CobaltStrike | 3 | 3 | — |
| Mispadu | 3 | 0 | — |
| Xworm | 3 | 0 | — |
| Hookbot | 2 | 0 | — |

## ATT&CK coverage (heuristic)

| Technique | Name | Tactics | Indicators |
| --- | --- | --- | --- |
| T1566 | Phishing | initial-access | 14991 |
| T1566.002 | Spearphishing Link | initial-access | 14991 |
| T1071.001 | Web Protocols | command-and-control | 53066 |
| T1573 | Encrypted Channel | command-and-control | 5741 |
| T1056.001 | Keylogging | collection, credential-access | 130 |
| T1555 | Credentials from Password Stores | credential-access | 124 |
| T1567 | Exfiltration Over Web Service | exfiltration | 124 |
| T1552.001 | Credentials In Files | credential-access | 105 |
| T1566.001 | Spearphishing Attachment | initial-access | 38 |
| T1486 | Data Encrypted for Impact | impact | 29 |
| T1490 | Inhibit System Recovery | impact | 29 |
| T1562.001 | Disable or Modify Tools | defense-evasion | 29 |
| T1547.001 | Registry Run Keys / Startup Folder | persistence, privilege-escalation | 17 |
| T1055 | Process Injection | defense-evasion, privilege-escalation | 16 |
| T1113 | Screen Capture | collection | 16 |
| T1105 | Ingress Tool Transfer | command-and-control | 14 |
| T1027 | Obfuscated Files or Information | defense-evasion | 10 |
| T1204.002 | Malicious File | execution | 10 |
| T1498 | Network Denial of Service | impact | 8 |
| T1090 | Proxy | command-and-control | 7 |
| T1041 | Exfiltration Over C2 Channel | exfiltration | 5 |
| T1059.005 | Visual Basic | execution | 5 |
| T1059.001 | PowerShell | execution | 3 |

## Notable new indicators

| Indicator (defanged) | Type | Family | Sources | First seen | Confidence |
| --- | --- | --- | --- | --- | --- |
| [`hxxps://avciemlak[.]net/dhl/login[.]htm`](https://www.virustotal.com/gui/search/https%3A%2F%2Favciemlak.net%2Fdhl%2Flogin.htm) | url | — | openphish, tweetfeed | 2026-12-16T10:02:40Z | 70 |
| [`hxxps://qomirel[.]shop/ric/index[.]html`](https://www.virustotal.com/gui/search/https%3A%2F%2Fqomirel.shop%2Fric%2Findex.html) | url | — | openphish, tweetfeed | 2026-12-15T10:03:49Z | 70 |
| [`hxxps://cloudtahoe[.]cloud/pool[.]html`](https://www.virustotal.com/gui/search/https%3A%2F%2Fcloudtahoe.cloud%2Fpool.html) | url | — | openphish, tweetfeed | 2026-12-14T04:35:53Z | 70 |
| [`hxxps://orientethanol[.]com/htlm/linkedin[.]html`](https://www.virustotal.com/gui/search/https%3A%2F%2Forientethanol.com%2Fhtlm%2Flinkedin.html) | url | — | openphish, tweetfeed | 2026-12-13T06:01:13Z | 70 |
| [`hxxps://scotia-csausa-uat[.]castineapps[.]com/auth/login/local`](https://www.virustotal.com/gui/search/https%3A%2F%2Fscotia-csausa-uat.castineapps.com%2Fauth%2Flogin%2Flocal) | url | — | openphish | — | 70 |
| [`hxxps://scotia-csausa-uat[.]castineapps[.]com/auth/login/?1=%2Fauth%2Flogin`](https://www.virustotal.com/gui/search/https%3A%2F%2Fscotia-csausa-uat.castineapps.com%2Fauth%2Flogin%2F%3F1%3D%252Fauth%252Flogin) | url | — | openphish | — | 70 |
| [`hxxps://airbnb-next-mongodb[.]vercel[.]app/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fairbnb-next-mongodb.vercel.app%2F) | url | — | openphish | — | 70 |
| [`hxxps://id1090[.]business-manage-agency[.]com/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fid1090.business-manage-agency.com%2F) | url | — | openphish | — | 70 |
| [`hxxp://idmsa[.]appleid-verify[.]cloud/`](https://www.virustotal.com/gui/search/http%3A%2F%2Fidmsa.appleid-verify.cloud%2F) | url | — | openphish | — | 70 |
| [`hxxp://appleid[.]appleid-verify[.]cloud/`](https://www.virustotal.com/gui/search/http%3A%2F%2Fappleid.appleid-verify.cloud%2F) | url | — | openphish | — | 70 |
| [`hxxp://ebay-phone-number[.]blogspot[.]com/`](https://www.virustotal.com/gui/search/http%3A%2F%2Febay-phone-number.blogspot.com%2F) | url | — | openphish | — | 70 |
| [`hxxp://berbagi-facebook[.]blogspot[.]com/`](https://www.virustotal.com/gui/search/http%3A%2F%2Fberbagi-facebook.blogspot.com%2F) | url | — | openphish | — | 70 |
| [`hxxp://teachschool[.]up[.]railway[.]app/wp-content/plugins/Seurnation/seur/page/index[.]php/`](https://www.virustotal.com/gui/search/http%3A%2F%2Fteachschool.up.railway.app%2Fwp-content%2Fplugins%2FSeurnation%2Fseur%2Fpage%2Findex.php%2F) | url | — | openphish | — | 70 |
| [`hxxp://facebooklogincc[.]blogspot[.]com/`](https://www.virustotal.com/gui/search/http%3A%2F%2Ffacebooklogincc.blogspot.com%2F) | url | — | openphish | — | 70 |
| [`hxxp://instagramlikescheap[.]blogspot[.]com/`](https://www.virustotal.com/gui/search/http%3A%2F%2Finstagramlikescheap.blogspot.com%2F) | url | — | openphish | — | 70 |
| [`hxxp://facebook-esp[.]blogspot[.]com/`](https://www.virustotal.com/gui/search/http%3A%2F%2Ffacebook-esp.blogspot.com%2F) | url | — | openphish | — | 70 |
| [`hxxp://log-in-facebook[.]blogspot[.]com/`](https://www.virustotal.com/gui/search/http%3A%2F%2Flog-in-facebook.blogspot.com%2F) | url | — | openphish | — | 70 |
| [`hxxp://facebookahla[.]blogspot[.]com/`](https://www.virustotal.com/gui/search/http%3A%2F%2Ffacebookahla.blogspot.com%2F) | url | — | openphish | — | 70 |
| [`hxxp://www[.]meraksoul[.]com/docv/Adobe_Installer[.]html`](https://www.virustotal.com/gui/search/http%3A%2F%2Fwww.meraksoul.com%2Fdocv%2FAdobe_Installer.html) | url | — | openphish | — | 70 |
| [`hxxp://facebooklogin18[.]blogspot[.]com/`](https://www.virustotal.com/gui/search/http%3A%2F%2Ffacebooklogin18.blogspot.com%2F) | url | — | openphish | — | 70 |
| [`hxxp://instagramlogin-k[.]blogspot[.]com/`](https://www.virustotal.com/gui/search/http%3A%2F%2Finstagramlogin-k.blogspot.com%2F) | url | — | openphish | — | 70 |
| [`hxxp://instagramlogin24[.]blogspot[.]com/`](https://www.virustotal.com/gui/search/http%3A%2F%2Finstagramlogin24.blogspot.com%2F) | url | — | openphish | — | 70 |
| [`hxxp://facebook-carol[.]blogspot[.]com/`](https://www.virustotal.com/gui/search/http%3A%2F%2Ffacebook-carol.blogspot.com%2F) | url | — | openphish | — | 70 |
| [`hxxp://instagramlogin77[.]blogspot[.]com/`](https://www.virustotal.com/gui/search/http%3A%2F%2Finstagramlogin77.blogspot.com%2F) | url | — | openphish | — | 70 |
| [`hxxp://facebooklogin123[.]blogspot[.]com/`](https://www.virustotal.com/gui/search/http%3A%2F%2Ffacebooklogin123.blogspot.com%2F) | url | — | openphish | — | 70 |
---

<sub>Generated by [threat-intel-pipeline](https://github.com/Enendugodwin/Threat-Intelligence-Platform) · Sources: URLhaus, Feodo Tracker, ThreatFox, Tor Project, AlienVault OTX · Indicators are defanged for safe display · Outputs: `dist/stix/bundle.json`, `dist/sigma/`, `dist/suricata/ti.rules`, `dist/iocs.csv`, `dist/tor/tor_nodes.txt` (published as the workflow artifact `threat-intel-output`).</sub>
