# Threat Intel Pulse — 2026-12-17

**Window:** last 7 days · **Generated:** 2026-12-17T13:31:52Z UTC

| Metric | Value |
| --- | --- |
| Indicators tracked | 68946 |
| New in window | 14443 |
| Malware families (annotated) | 20 |
| ATT&CK techniques (heuristic) | 23 |

## Feed health

| Feed | Indicators this run | Status |
| --- | --- | --- |
| feodo | 5 | ok |
| openphish | 300 | ok |
| circl | 314 | ok |
| tor | 10726 | ok |
| blocklist_de | 3000 | ok |
| binarydefense | 1510 | ok |
| greensnow | 2000 | ok |
| phishing_army | 3000 | ok |
| et_compromised | 1000 | ok |
| urlhaus_filter | 5000 | ok |
| tweetfeed | 2266 | ok |

## Indicators by type

| Type | Total | New |
| --- | --- | --- |
| ipv4 | 45061 | 8739 |
| url | 11936 | 3973 |
| domain | 7011 | 1160 |
| ipv6 | 3820 | 231 |
| sha256 | 919 | 255 |
| md5 | 199 | 85 |

## Tor relay / exit nodes

| Metric | Value |
| --- | --- |
| Nodes tracked | 13540 |
| Exit nodes | 2782 |
| Other relays | 10758 |
| New in window | 1208 |

Sample (20 of 13540, source: Tor Project Onionoo):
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
| ClickFix | 133 | 12 | — |
| Magecart | 86 | 10 | — |
| ValleyRAT | 76 | 64 | — |
| Kimsuky | 59 | 12 | — |
| cryptoscam | 44 | 2 | — |
| Vidar | 37 | 0 | T1555, T1071.001, T1567 |
| Formbook | 16 | 0 | T1566.001, T1056.001, T1555, T1071.001, T1567 |
| AsyncRAT | 15 | 15 | T1566.001, T1547.001, T1056.001, T1113, T1071.001 |
| AiTM | 13 | 0 | — |
| DPRK | 9 | 9 | — |
| Mirai | 6 | 0 | T1498, T1071.001 |
| infostealer | 5 | 0 | — |
| GuLoader | 4 | 0 | T1027, T1059.005, T1055, T1105 |
| QakBot | 4 | 0 | T1566.001, T1204.002, T1055, T1071.001, T1105, T1027, T1041 |
| Sliver | 4 | 0 | T1071.001, T1573, T1090, T1055 |
| Cobalt Strike | 3 | 0 | T1071.001, T1573, T1055, T1059.001, T1105, T1090 |
| CobaltStrike | 3 | 0 | — |
| Mispadu | 3 | 0 | — |
| Xworm | 3 | 0 | — |
| Hookbot | 2 | 0 | — |

## ATT&CK coverage (heuristic)

| Technique | Name | Tactics | Indicators |
| --- | --- | --- | --- |
| T1566 | Phishing | initial-access | 14873 |
| T1566.002 | Spearphishing Link | initial-access | 14873 |
| T1071.001 | Web Protocols | command-and-control | 53086 |
| T1573 | Encrypted Channel | command-and-control | 6012 |
| T1056.001 | Keylogging | collection, credential-access | 128 |
| T1555 | Credentials from Password Stores | credential-access | 124 |
| T1567 | Exfiltration Over Web Service | exfiltration | 124 |
| T1552.001 | Credentials In Files | credential-access | 105 |
| T1566.001 | Spearphishing Attachment | initial-access | 38 |
| T1486 | Data Encrypted for Impact | impact | 31 |
| T1490 | Inhibit System Recovery | impact | 31 |
| T1562.001 | Disable or Modify Tools | defense-evasion | 31 |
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
| [`hxxps://citrusfor[.]icu/neodumpster/opd[.]html`](https://www.virustotal.com/gui/search/https%3A%2F%2Fcitrusfor.icu%2Fneodumpster%2Fopd.html) | url | — | openphish, tweetfeed | 2026-12-17T03:58:05Z | 70 |
| [`hxxps://avciemlak[.]net/dhl/login[.]htm`](https://www.virustotal.com/gui/search/https%3A%2F%2Favciemlak.net%2Fdhl%2Flogin.htm) | url | — | openphish, tweetfeed | 2026-12-16T10:02:40Z | 70 |
| [`hxxps://qomirel[.]shop/ric/index[.]html`](https://www.virustotal.com/gui/search/https%3A%2F%2Fqomirel.shop%2Fric%2Findex.html) | url | — | openphish, tweetfeed | 2026-12-15T10:03:49Z | 70 |
| [`hxxps://cloudtahoe[.]cloud/pool[.]html`](https://www.virustotal.com/gui/search/https%3A%2F%2Fcloudtahoe.cloud%2Fpool.html) | url | — | openphish, tweetfeed | 2026-12-14T04:35:53Z | 70 |
| [`hxxps://orientethanol[.]com/htlm/linkedin[.]html`](https://www.virustotal.com/gui/search/https%3A%2F%2Forientethanol.com%2Fhtlm%2Flinkedin.html) | url | — | openphish, tweetfeed | 2026-12-13T06:01:13Z | 70 |
| [`hxxps://tghbvdfs[.]eu[.]cc/`](https://www.virustotal.com/gui/search/https%3A%2F%2Ftghbvdfs.eu.cc%2F) | url | — | openphish | — | 70 |
| [`hxxp://www[.]notflix-azure[.]vercel[.]app/`](https://www.virustotal.com/gui/search/http%3A%2F%2Fwww.notflix-azure.vercel.app%2F) | url | — | openphish | — | 70 |
| [`hxxps://meta-business-center-appeal-1410[.]vercel[.]app/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fmeta-business-center-appeal-1410.vercel.app%2F) | url | — | openphish | — | 70 |
| [`hxxp://a2fg4-10[.]sarinajefferyunc408s3s3[.]workers[.]dev/`](https://www.virustotal.com/gui/search/http%3A%2F%2Fa2fg4-10.sarinajefferyunc408s3s3.workers.dev%2F) | url | — | openphish | — | 70 |
| [`hxxp://myjunoupdatemail[.]weeblysite[.]com/`](https://www.virustotal.com/gui/search/http%3A%2F%2Fmyjunoupdatemail.weeblysite.com%2F) | url | — | openphish | — | 70 |
| [`hxxps://pinjem[.]topup-diamonds[.]com/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fpinjem.topup-diamonds.com%2F) | url | — | openphish | — | 70 |
| [`hxxps://id3117[.]business-hub-agency[.]com/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fid3117.business-hub-agency.com%2F) | url | — | openphish | — | 70 |
| [`hxxps://suretyy[.]amplify[.]app/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fsuretyy.amplify.app%2F) | url | — | openphish | — | 70 |
| [`hxxps://admin6[.]business-partner-page[.]com/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fadmin6.business-partner-page.com%2F) | url | — | openphish | — | 70 |
| [`hxxps://weetran-sfer-0456ec[.]netlify[.]app/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fweetran-sfer-0456ec.netlify.app%2F) | url | — | openphish | — | 70 |
| [`hxxps://instagram-login-account[.]vercel[.]app/`](https://www.virustotal.com/gui/search/https%3A%2F%2Finstagram-login-account.vercel.app%2F) | url | — | openphish | — | 70 |
| [`hxxp://vaskmarn-biz-plendvost-flurqar[.]pages[.]dev/`](https://www.virustotal.com/gui/search/http%3A%2F%2Fvaskmarn-biz-plendvost-flurqar.pages.dev%2F) | url | — | openphish | — | 70 |
| [`hxxps://leyyaeom2b-1712cb4013[.]vercel[.]app/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fleyyaeom2b-1712cb4013.vercel.app%2F) | url | — | openphish | — | 70 |
| [`hxxp://www[.]instagram-login-account[.]vercel[.]app/`](https://www.virustotal.com/gui/search/http%3A%2F%2Fwww.instagram-login-account.vercel.app%2F) | url | — | openphish | — | 70 |
| [`hxxp://www[.]messenger-clone-rho[.]vercel[.]app/`](https://www.virustotal.com/gui/search/http%3A%2F%2Fwww.messenger-clone-rho.vercel.app%2F) | url | — | openphish | — | 70 |
| [`hxxps://lucky-sfogliatella-8dd0d5[.]netlify[.]app/`](https://www.virustotal.com/gui/search/https%3A%2F%2Flucky-sfogliatella-8dd0d5.netlify.app%2F) | url | — | openphish | — | 70 |
| [`hxxps://crkappraisals[.]amplify[.]app/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fcrkappraisals.amplify.app%2F) | url | — | openphish | — | 70 |
| [`hxxp://www[.]messenger-clone-pi[.]vercel[.]app/`](https://www.virustotal.com/gui/search/http%3A%2F%2Fwww.messenger-clone-pi.vercel.app%2F) | url | — | openphish | — | 70 |
| [`hxxp://messenger-clone-rho[.]vercel[.]app/`](https://www.virustotal.com/gui/search/http%3A%2F%2Fmessenger-clone-rho.vercel.app%2F) | url | — | openphish | — | 70 |
| [`hxxp://exoneration-liberation-9a56[.]s4564[.]workers[.]dev/`](https://www.virustotal.com/gui/search/http%3A%2F%2Fexoneration-liberation-9a56.s4564.workers.dev%2F) | url | — | openphish | — | 70 |
---

<sub>Generated by [threat-intel-pipeline](https://github.com/Enendugodwin/Threat-Intelligence-Platform) · Sources: URLhaus, Feodo Tracker, ThreatFox, Tor Project, AlienVault OTX · Indicators are defanged for safe display · Outputs: `dist/stix/bundle.json`, `dist/sigma/`, `dist/suricata/ti.rules`, `dist/iocs.csv`, `dist/tor/tor_nodes.txt` (published as the workflow artifact `threat-intel-output`).</sub>
