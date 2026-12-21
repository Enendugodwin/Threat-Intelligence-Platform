# Threat Intel Pulse — 2026-12-21

**Window:** last 7 days · **Generated:** 2026-12-21T05:56:39Z UTC

| Metric | Value |
| --- | --- |
| Indicators tracked | 68215 |
| New in window | 14609 |
| Malware families (annotated) | 20 |
| ATT&CK techniques (heuristic) | 23 |

## Feed health

| Feed | Indicators this run | Status |
| --- | --- | --- |
| feodo | 5 | ok |
| openphish | 300 | ok |
| circl | 314 | ok |
| tor | 10702 | ok |
| blocklist_de | 3000 | ok |
| binarydefense | 2000 | ok |
| greensnow | 2000 | ok |
| phishing_army | 3000 | ok |
| et_compromised | 1000 | ok |
| urlhaus_filter | 5000 | ok |
| tweetfeed | 1653 | ok |

## Indicators by type

| Type | Total | New |
| --- | --- | --- |
| ipv4 | 44936 | 8885 |
| url | 11535 | 4214 |
| domain | 6781 | 942 |
| ipv6 | 3827 | 230 |
| sha256 | 944 | 270 |
| md5 | 192 | 68 |

## Tor relay / exit nodes

| Metric | Value |
| --- | --- |
| Nodes tracked | 13506 |
| Exit nodes | 2777 |
| Other relays | 10729 |
| New in window | 1025 |

Sample (20 of 13506, source: Tor Project Onionoo):
- `1[.]161[.]139[.]48`
- `1[.]248[.]96[.]163`
- `1[.]34[.]44[.]234`
- `100[.]1[.]157[.]102`
- `100[.]1[.]74[.]22`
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

Full list: `dist/tor/tor_nodes.txt` (in the `threat-intel-output` workflow artifact).
## Top malware families

| Family | Indicators | New | ATT&CK (heuristic) |
| --- | --- | --- | --- |
| ClickFix | 215 | 142 | — |
| Magecart | 91 | 15 | — |
| ValleyRAT | 84 | 26 | — |
| cryptoscam | 47 | 8 | — |
| Kimsuky | 38 | 12 | — |
| Vidar | 37 | 0 | T1555, T1071.001, T1567 |
| AiTM | 29 | 29 | — |
| Formbook | 16 | 0 | T1566.001, T1056.001, T1555, T1071.001, T1567 |
| AsyncRAT | 15 | 2 | T1566.001, T1547.001, T1056.001, T1113, T1071.001 |
| DPRK | 9 | 1 | — |
| Mirai | 6 | 0 | T1498, T1071.001 |
| infostealer | 5 | 0 | — |
| GuLoader | 4 | 0 | T1027, T1059.005, T1055, T1105 |
| PHP2Shell | 4 | 4 | — |
| QakBot | 4 | 0 | T1566.001, T1204.002, T1055, T1071.001, T1105, T1027, T1041 |
| Sliver | 4 | 0 | T1071.001, T1573, T1090, T1055 |
| CobaltStrike | 3 | 0 | — |
| Xworm | 3 | 0 | — |
| Cobalt Strike | 2 | 0 | T1071.001, T1573, T1055, T1059.001, T1105, T1090 |
| Unknown malware | 2 | 0 | — |

## ATT&CK coverage (heuristic)

| Technique | Name | Tactics | Indicators |
| --- | --- | --- | --- |
| T1566 | Phishing | initial-access | 14424 |
| T1566.002 | Spearphishing Link | initial-access | 14424 |
| T1071.001 | Web Protocols | command-and-control | 52761 |
| T1573 | Encrypted Channel | command-and-control | 5995 |
| T1555 | Credentials from Password Stores | credential-access | 199 |
| T1567 | Exfiltration Over Web Service | exfiltration | 199 |
| T1552.001 | Credentials In Files | credential-access | 180 |
| T1056.001 | Keylogging | collection, credential-access | 150 |
| T1566.001 | Spearphishing Attachment | initial-access | 37 |
| T1486 | Data Encrypted for Impact | impact | 28 |
| T1490 | Inhibit System Recovery | impact | 28 |
| T1562.001 | Disable or Modify Tools | defense-evasion | 28 |
| T1547.001 | Registry Run Keys / Startup Folder | persistence, privilege-escalation | 16 |
| T1055 | Process Injection | defense-evasion, privilege-escalation | 15 |
| T1113 | Screen Capture | collection | 15 |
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
| [`hxxps://hawaiiprize[.]com/akpbel/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fhawaiiprize.com%2Fakpbel%2F) | url | — | openphish, tweetfeed | 2026-12-19T20:13:31Z | 70 |
| [`hxxps://akalabar[.]com[.]br/securedocs/open[.]adobe[.]html`](https://www.virustotal.com/gui/search/https%3A%2F%2Fakalabar.com.br%2Fsecuredocs%2Fopen.adobe.html) | url | — | openphish, tweetfeed | 2026-12-18T04:40:44Z | 70 |
| [`hxxps://bncs[.]co[.]mz/Adobe_R[.]html`](https://www.virustotal.com/gui/search/https%3A%2F%2Fbncs.co.mz%2FAdobe_R.html) | url | — | openphish, tweetfeed | 2026-12-18T03:50:49Z | 70 |
| [`hxxps://mimagyarok[.]hu/swisspass-2026/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fmimagyarok.hu%2Fswisspass-2026%2F) | url | — | openphish, tweetfeed | 2026-12-17T18:05:57Z | 70 |
| [`hxxps://citrusfor[.]icu/neodumpster/opd[.]html`](https://www.virustotal.com/gui/search/https%3A%2F%2Fcitrusfor.icu%2Fneodumpster%2Fopd.html) | url | — | openphish, tweetfeed | 2026-12-17T03:58:05Z | 70 |
| [`hxxps://avciemlak[.]net/dhl/login[.]htm`](https://www.virustotal.com/gui/search/https%3A%2F%2Favciemlak.net%2Fdhl%2Flogin.htm) | url | — | openphish, tweetfeed | 2026-12-16T10:02:40Z | 70 |
| [`hxxps://qomirel[.]shop/ric/index[.]html`](https://www.virustotal.com/gui/search/https%3A%2F%2Fqomirel.shop%2Fric%2Findex.html) | url | — | openphish, tweetfeed | 2026-12-15T10:03:49Z | 70 |
| [`hxxp://supportsite[.]help/Dv8`](https://www.virustotal.com/gui/search/http%3A%2F%2Fsupportsite.help%2FDv8) | url | — | openphish | — | 70 |
| [`hxxps://www[.]tryghjbnbnjn[.]gt[.]tc/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fwww.tryghjbnbnjn.gt.tc%2F) | url | — | openphish | — | 70 |
| [`hxxps://tryghjbnbnjn[.]gt[.]tc/`](https://www.virustotal.com/gui/search/https%3A%2F%2Ftryghjbnbnjn.gt.tc%2F) | url | — | openphish | — | 70 |
| [`hxxps://lolike[.]cyou/kt32sswzd2/`](https://www.virustotal.com/gui/search/https%3A%2F%2Flolike.cyou%2Fkt32sswzd2%2F) | url | — | openphish | — | 70 |
| [`hxxp://ledger-black-glass-preview[.]pages[.]dev/`](https://www.virustotal.com/gui/search/http%3A%2F%2Fledger-black-glass-preview.pages.dev%2F) | url | — | openphish | — | 70 |
| [`hxxps://cueie[.]romafitness[.]live/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fcueie.romafitness.live%2F) | url | — | openphish | — | 70 |
| [`hxxp://1nstagram[.]vercel[.]app/`](https://www.virustotal.com/gui/search/http%3A%2F%2F1nstagram.vercel.app%2F) | url | — | openphish | — | 70 |
| [`hxxps://metmskwidlogwinuio[.]gitbook[.]io/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fmetmskwidlogwinuio.gitbook.io%2F) | url | — | openphish | — | 70 |
| [`hxxps://9-205-255-27[.]cprapid[.]com/pl/update[.]php?s3e7uikrpr924vyzcz6n`](https://www.virustotal.com/gui/search/https%3A%2F%2F9-205-255-27.cprapid.com%2Fpl%2Fupdate.php%3Fs3e7uikrpr924vyzcz6n) | url | — | openphish | — | 70 |
| [`hxxps://cateringkoeln[.]net/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fcateringkoeln.net%2F) | url | — | openphish | — | 70 |
| [`hxxps://facebook[.]185-215-180-52[.]sslip[.]io/`](https://www.virustotal.com/gui/search/https%3A%2F%2Ffacebook.185-215-180-52.sslip.io%2F) | url | — | openphish | — | 70 |
| [`hxxps://s[.]teambqi[.]com/p/bsd-gwe/KWPVGTSV/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fs.teambqi.com%2Fp%2Fbsd-gwe%2FKWPVGTSV%2F) | url | — | openphish | — | 70 |
| [`hxxps://sicredi[.]atendimento-empresa[.]com/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fsicredi.atendimento-empresa.com%2F) | url | — | openphish | — | 70 |
| [`hxxps://39a2b2f4[.]pinme[.]dev/#salum@0dc0e95c64af6ae93166a61ac3a3193488a1[.]net`](https://www.virustotal.com/gui/search/https%3A%2F%2F39a2b2f4.pinme.dev%2F%23salum%400dc0e95c64af6ae93166a61ac3a3193488a1.net) | url | — | openphish | — | 70 |
| [`hxxps://facebook-developers[.]blogspot[.]com/`](https://www.virustotal.com/gui/search/https%3A%2F%2Ffacebook-developers.blogspot.com%2F) | url | — | openphish | — | 70 |
| [`hxxps://mydpd[.]wdbjg[.]cc/track-ch/#/index`](https://www.virustotal.com/gui/search/https%3A%2F%2Fmydpd.wdbjg.cc%2Ftrack-ch%2F%23%2Findex) | url | — | openphish | — | 70 |
| [`hxxps://mydpd[.]cbcci[.]cc/track-ch`](https://www.virustotal.com/gui/search/https%3A%2F%2Fmydpd.cbcci.cc%2Ftrack-ch) | url | — | openphish | — | 70 |
| [`hxxp://support-coinbase-help[.]vercel[.]app/`](https://www.virustotal.com/gui/search/http%3A%2F%2Fsupport-coinbase-help.vercel.app%2F) | url | — | openphish | — | 70 |
---

<sub>Generated by [threat-intel-pipeline](https://github.com/Enendugodwin/Threat-Intelligence-Platform) · Sources: URLhaus, Feodo Tracker, ThreatFox, Tor Project, AlienVault OTX · Indicators are defanged for safe display · Outputs: `dist/stix/bundle.json`, `dist/sigma/`, `dist/suricata/ti.rules`, `dist/iocs.csv`, `dist/tor/tor_nodes.txt` (published as the workflow artifact `threat-intel-output`).</sub>
