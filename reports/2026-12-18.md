# Threat Intel Pulse — 2026-12-18

**Window:** last 7 days · **Generated:** 2026-12-18T13:04:43Z UTC

| Metric | Value |
| --- | --- |
| Indicators tracked | 69067 |
| New in window | 14936 |
| Malware families (annotated) | 20 |
| ATT&CK techniques (heuristic) | 23 |

## Feed health

| Feed | Indicators this run | Status |
| --- | --- | --- |
| feodo | 5 | ok |
| openphish | 300 | ok |
| circl | 314 | ok |
| tor | 10666 | ok |
| blocklist_de | 3000 | ok |
| binarydefense | 1892 | ok |
| greensnow | 2000 | ok |
| phishing_army | 3000 | ok |
| et_compromised | 1000 | ok |
| urlhaus_filter | 5000 | ok |
| tweetfeed | 1709 | ok |

## Indicators by type

| Type | Total | New |
| --- | --- | --- |
| ipv4 | 45154 | 8881 |
| url | 11956 | 4237 |
| domain | 6973 | 1203 |
| ipv6 | 3835 | 248 |
| sha256 | 939 | 269 |
| md5 | 210 | 98 |

## Tor relay / exit nodes

| Metric | Value |
| --- | --- |
| Nodes tracked | 13559 |
| Exit nodes | 2786 |
| Other relays | 10773 |
| New in window | 1222 |

Sample (20 of 13559, source: Tor Project Onionoo):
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
| ClickFix | 112 | 14 | — |
| Magecart | 91 | 15 | — |
| ValleyRAT | 87 | 72 | — |
| Kimsuky | 59 | 12 | — |
| cryptoscam | 44 | 2 | — |
| Vidar | 37 | 0 | T1555, T1071.001, T1567 |
| Formbook | 16 | 0 | T1566.001, T1056.001, T1555, T1071.001, T1567 |
| AsyncRAT | 15 | 15 | T1566.001, T1547.001, T1056.001, T1113, T1071.001 |
| AiTM | 13 | 0 | — |
| DPRK | 9 | 1 | — |
| Mirai | 6 | 0 | T1498, T1071.001 |
| infostealer | 5 | 0 | — |
| GuLoader | 4 | 0 | T1027, T1059.005, T1055, T1105 |
| PHP2Shell | 4 | 4 | — |
| QakBot | 4 | 0 | T1566.001, T1204.002, T1055, T1071.001, T1105, T1027, T1041 |
| Sliver | 4 | 0 | T1071.001, T1573, T1090, T1055 |
| CobaltStrike | 3 | 0 | — |
| Mispadu | 3 | 0 | — |
| Xworm | 3 | 0 | — |
| Cobalt Strike | 2 | 0 | T1071.001, T1573, T1055, T1059.001, T1105, T1090 |

## ATT&CK coverage (heuristic)

| Technique | Name | Tactics | Indicators |
| --- | --- | --- | --- |
| T1566 | Phishing | initial-access | 14818 |
| T1566.002 | Spearphishing Link | initial-access | 14818 |
| T1071.001 | Web Protocols | command-and-control | 53235 |
| T1573 | Encrypted Channel | command-and-control | 6282 |
| T1056.001 | Keylogging | collection, credential-access | 132 |
| T1555 | Credentials from Password Stores | credential-access | 122 |
| T1567 | Exfiltration Over Web Service | exfiltration | 122 |
| T1552.001 | Credentials In Files | credential-access | 103 |
| T1566.001 | Spearphishing Attachment | initial-access | 38 |
| T1486 | Data Encrypted for Impact | impact | 31 |
| T1490 | Inhibit System Recovery | impact | 31 |
| T1562.001 | Disable or Modify Tools | defense-evasion | 31 |
| T1547.001 | Registry Run Keys / Startup Folder | persistence, privilege-escalation | 17 |
| T1113 | Screen Capture | collection | 16 |
| T1055 | Process Injection | defense-evasion, privilege-escalation | 15 |
| T1105 | Ingress Tool Transfer | command-and-control | 13 |
| T1027 | Obfuscated Files or Information | defense-evasion | 10 |
| T1204.002 | Malicious File | execution | 10 |
| T1498 | Network Denial of Service | impact | 8 |
| T1090 | Proxy | command-and-control | 6 |
| T1041 | Exfiltration Over C2 Channel | exfiltration | 5 |
| T1059.005 | Visual Basic | execution | 5 |
| T1059.001 | PowerShell | execution | 2 |

## Notable new indicators

| Indicator (defanged) | Type | Family | Sources | First seen | Confidence |
| --- | --- | --- | --- | --- | --- |
| [`hxxps://akalabar[.]com[.]br/securedocs/open[.]adobe[.]html`](https://www.virustotal.com/gui/search/https%3A%2F%2Fakalabar.com.br%2Fsecuredocs%2Fopen.adobe.html) | url | — | openphish, tweetfeed | 2026-12-18T04:40:44Z | 70 |
| [`hxxps://bncs[.]co[.]mz/Adobe_R[.]html`](https://www.virustotal.com/gui/search/https%3A%2F%2Fbncs.co.mz%2FAdobe_R.html) | url | — | openphish, tweetfeed | 2026-12-18T03:50:49Z | 70 |
| [`hxxps://mimagyarok[.]hu/swisspass-2026/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fmimagyarok.hu%2Fswisspass-2026%2F) | url | — | openphish, tweetfeed | 2026-12-17T18:05:57Z | 70 |
| [`hxxps://citrusfor[.]icu/neodumpster/opd[.]html`](https://www.virustotal.com/gui/search/https%3A%2F%2Fcitrusfor.icu%2Fneodumpster%2Fopd.html) | url | — | openphish, tweetfeed | 2026-12-17T03:58:05Z | 70 |
| [`hxxps://avciemlak[.]net/dhl/login[.]htm`](https://www.virustotal.com/gui/search/https%3A%2F%2Favciemlak.net%2Fdhl%2Flogin.htm) | url | — | openphish, tweetfeed | 2026-12-16T10:02:40Z | 70 |
| [`hxxps://qomirel[.]shop/ric/index[.]html`](https://www.virustotal.com/gui/search/https%3A%2F%2Fqomirel.shop%2Fric%2Findex.html) | url | — | openphish, tweetfeed | 2026-12-15T10:03:49Z | 70 |
| [`hxxps://cloudtahoe[.]cloud/pool[.]html`](https://www.virustotal.com/gui/search/https%3A%2F%2Fcloudtahoe.cloud%2Fpool.html) | url | — | openphish, tweetfeed | 2026-12-14T04:35:53Z | 70 |
| [`hxxps://orientethanol[.]com/htlm/linkedin[.]html`](https://www.virustotal.com/gui/search/https%3A%2F%2Forientethanol.com%2Fhtlm%2Flinkedin.html) | url | — | openphish, tweetfeed | 2026-12-13T06:01:13Z | 70 |
| [`hxxps://facebook-login0[.]blogspot[.]com/`](https://www.virustotal.com/gui/search/https%3A%2F%2Ffacebook-login0.blogspot.com%2F) | url | — | openphish | — | 70 |
| [`hxxps://www[.]facebook-login0[.]blogspot[.]com/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fwww.facebook-login0.blogspot.com%2F) | url | — | openphish | — | 70 |
| [`hxxps://check-poins-19[.]daphneyemmaed9359zmd1[.]workers[.]dev/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fcheck-poins-19.daphneyemmaed9359zmd1.workers.dev%2F) | url | — | openphish | — | 70 |
| [`hxxp://www[.]projeto-facebook[.]vercel[.]app/`](https://www.virustotal.com/gui/search/http%3A%2F%2Fwww.projeto-facebook.vercel.app%2F) | url | — | openphish | — | 70 |
| [`hxxp://www[.]instagram-seven-xi[.]vercel[.]app/`](https://www.virustotal.com/gui/search/http%3A%2F%2Fwww.instagram-seven-xi.vercel.app%2F) | url | — | openphish | — | 70 |
| [`hxxps://morquexalenthis-drelzavolarium-plunvexorith-bravandral[.]pages[.]dev/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fmorquexalenthis-drelzavolarium-plunvexorith-bravandral.pages.dev%2F) | url | — | openphish | — | 70 |
| [`hxxp://www[.]facebook-three-xi[.]vercel[.]app/`](https://www.virustotal.com/gui/search/http%3A%2F%2Fwww.facebook-three-xi.vercel.app%2F) | url | — | openphish | — | 70 |
| [`hxxp://instagram-seven-xi[.]vercel[.]app/`](https://www.virustotal.com/gui/search/http%3A%2F%2Finstagram-seven-xi.vercel.app%2F) | url | — | openphish | — | 70 |
| [`hxxp://www[.]facebook-seven-xi[.]vercel[.]app/`](https://www.virustotal.com/gui/search/http%3A%2F%2Fwww.facebook-seven-xi.vercel.app%2F) | url | — | openphish | — | 70 |
| [`hxxps://instagram-three-xi[.]vercel[.]app/`](https://www.virustotal.com/gui/search/https%3A%2F%2Finstagram-three-xi.vercel.app%2F) | url | — | openphish | — | 70 |
| [`hxxp://www[.]instagram-three-xi[.]vercel[.]app/`](https://www.virustotal.com/gui/search/http%3A%2F%2Fwww.instagram-three-xi.vercel.app%2F) | url | — | openphish | — | 70 |
| [`hxxp://www[.]leyyaeom2b-1712cb4013[.]vercel[.]app/`](https://www.virustotal.com/gui/search/http%3A%2F%2Fwww.leyyaeom2b-1712cb4013.vercel.app%2F) | url | — | openphish | — | 70 |
| [`hxxps://www[.]instagramlogin08[.]blogspot[.]com/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fwww.instagramlogin08.blogspot.com%2F) | url | — | openphish | — | 70 |
| [`hxxp://updatedmailingonanotherlevel[.]weebly[.]com/`](https://www.virustotal.com/gui/search/http%3A%2F%2Fupdatedmailingonanotherlevel.weebly.com%2F) | url | — | openphish | — | 70 |
| [`hxxps://welcome-ledger-to-com-strt-cdn[.]typedream[.]app/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fwelcome-ledger-to-com-strt-cdn.typedream.app%2F) | url | — | openphish | — | 70 |
| [`hxxps://hk-e1v[.]pages[.]dev/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fhk-e1v.pages.dev%2F) | url | — | openphish | — | 70 |
| [`hxxps://www[.]documents72881[.]click/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fwww.documents72881.click%2F) | url | — | openphish | — | 70 |
---

<sub>Generated by [threat-intel-pipeline](https://github.com/Enendugodwin/Threat-Intelligence-Platform) · Sources: URLhaus, Feodo Tracker, ThreatFox, Tor Project, AlienVault OTX · Indicators are defanged for safe display · Outputs: `dist/stix/bundle.json`, `dist/sigma/`, `dist/suricata/ti.rules`, `dist/iocs.csv`, `dist/tor/tor_nodes.txt` (published as the workflow artifact `threat-intel-output`).</sub>
