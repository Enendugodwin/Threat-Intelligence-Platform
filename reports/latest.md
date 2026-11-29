# Threat Intel Pulse — 2026-11-29

**Window:** last 7 days · **Generated:** 2026-11-29T20:43:27Z UTC

| Metric | Value |
| --- | --- |
| Indicators tracked | 70897 |
| New in window | 12813 |
| Malware families (annotated) | 20 |
| ATT&CK techniques (heuristic) | 23 |

## Feed health

| Feed | Indicators this run | Status |
| --- | --- | --- |
| feodo | 5 | ok |
| openphish | 300 | ok |
| circl | 314 | ok |
| tor | 10252 | ok |
| blocklist_de | 3000 | ok |
| binarydefense | 509 | ok |
| greensnow | 2000 | ok |
| phishing_army | 3000 | ok |
| et_compromised | 577 | ok |
| urlhaus_filter | 5000 | ok |
| tweetfeed | 1470 | ok |

## Indicators by type

| Type | Total | New |
| --- | --- | --- |
| ipv4 | 44845 | 7280 |
| url | 13792 | 4016 |
| domain | 7464 | 1110 |
| ipv6 | 3811 | 152 |
| sha256 | 812 | 218 |
| md5 | 173 | 37 |

## Tor relay / exit nodes

| Metric | Value |
| --- | --- |
| Nodes tracked | 13253 |
| Exit nodes | 2487 |
| Other relays | 10766 |
| New in window | 886 |

Sample (20 of 13253, source: Tor Project Onionoo):
- `1[.]161[.]130[.]49`
- `1[.]161[.]139[.]48`
- `1[.]248[.]96[.]163`
- `1[.]34[.]44[.]234`
- `100[.]12[.]167[.]245`
- `100[.]2[.]63[.]41`
- `100[.]35[.]77[.]114`
- `100[.]35[.]77[.]36`
- `100[.]8[.]164[.]103`
- `101[.]186[.]183[.]53`
- `101[.]55[.]125[.]10`
- `102[.]130[.]113[.]29`
- `102[.]130[.]113[.]30`
- `102[.]130[.]113[.]42`
- `102[.]130[.]113[.]9`
- `102[.]130[.]115[.]59`
- `102[.]130[.]117[.]167`
- `102[.]130[.]119[.]48`
- `102[.]130[.]127[.]117`
- `102[.]130[.]49[.]203`

Full list: `dist/tor/tor_nodes.txt` (in the `threat-intel-output` workflow artifact).
## Top malware families

| Family | Indicators | New | ATT&CK (heuristic) |
| --- | --- | --- | --- |
| ClickFix | 405 | 29 | — |
| Kimsuky | 84 | 16 | — |
| cryptoscam | 72 | 5 | — |
| Formbook | 57 | 16 | T1566.001, T1056.001, T1555, T1071.001, T1567 |
| AiTM | 29 | 13 | — |
| Vidar | 24 | 3 | T1555, T1071.001, T1567 |
| Remcos | 19 | 0 | T1566.001, T1547.001, T1056.001, T1113, T1071.001, T1573 |
| GuLoader | 12 | 4 | T1027, T1059.005, T1055, T1105 |
| ValleyRAT | 12 | 10 | — |
| infostealer | 10 | 3 | — |
| Cobalt Strike | 7 | 0 | T1071.001, T1573, T1055, T1059.001, T1105, T1090 |
| Mirai | 7 | 0 | T1498, T1071.001 |
| Sliver | 7 | 3 | T1071.001, T1573, T1090, T1055 |
| MustangPanda | 4 | 0 | — |
| QakBot | 4 | 0 | T1566.001, T1204.002, T1055, T1071.001, T1105, T1027, T1041 |
| Unknown malware | 4 | 0 | — |
| Mispadu | 3 | 0 | — |
| PHP2Shell | 3 | 0 | — |
| Xworm | 3 | 2 | — |
| Evilginx | 2 | 0 | — |

## ATT&CK coverage (heuristic)

| Technique | Name | Tactics | Indicators |
| --- | --- | --- | --- |
| T1566 | Phishing | initial-access | 18263 |
| T1566.002 | Spearphishing Link | initial-access | 18263 |
| T1071.001 | Web Protocols | command-and-control | 51637 |
| T1573 | Encrypted Channel | command-and-control | 6394 |
| T1555 | Credentials from Password Stores | credential-access | 177 |
| T1567 | Exfiltration Over Web Service | exfiltration | 177 |
| T1552.001 | Credentials In Files | credential-access | 117 |
| T1056.001 | Keylogging | collection, credential-access | 106 |
| T1486 | Data Encrypted for Impact | impact | 87 |
| T1490 | Inhibit System Recovery | impact | 87 |
| T1562.001 | Disable or Modify Tools | defense-evasion | 87 |
| T1566.001 | Spearphishing Attachment | initial-access | 82 |
| T1055 | Process Injection | defense-evasion, privilege-escalation | 31 |
| T1105 | Ingress Tool Transfer | command-and-control | 28 |
| T1547.001 | Registry Run Keys / Startup Folder | persistence, privilege-escalation | 20 |
| T1113 | Screen Capture | collection | 19 |
| T1027 | Obfuscated Files or Information | defense-evasion | 18 |
| T1204.002 | Malicious File | execution | 18 |
| T1090 | Proxy | command-and-control | 14 |
| T1059.005 | Visual Basic | execution | 13 |
| T1498 | Network Denial of Service | impact | 9 |
| T1059.001 | PowerShell | execution | 7 |
| T1041 | Exfiltration Over C2 Channel | exfiltration | 5 |

## Notable new indicators

| Indicator (defanged) | Type | Family | Sources | First seen | Confidence |
| --- | --- | --- | --- | --- | --- |
| [`hxxp://apple-supportt[.]click/isignesp[.]php`](https://www.virustotal.com/gui/search/http%3A%2F%2Fapple-supportt.click%2Fisignesp.php) | url | — | openphish, tweetfeed | 2026-11-29T08:00:41Z | 70 |
| [`hxxps://hsbcau[.]jrni[.]com/login`](https://www.virustotal.com/gui/search/https%3A%2F%2Fhsbcau.jrni.com%2Flogin) | url | — | openphish, tweetfeed | 2026-11-26T14:01:23Z | 70 |
| [`hxxps://php-intesasanpaolo-assistenza[.]wasmer[.]app/noaccount`](https://www.virustotal.com/gui/search/https%3A%2F%2Fphp-intesasanpaolo-assistenza.wasmer.app%2Fnoaccount) | url | — | openphish, tweetfeed | 2026-11-26T06:20:04Z | 70 |
| [`hxxps://bgbmail-gov[.]dgfiprotocolbd[.]workers[.]dev/login/?dhsfiourewjdfjgkfdgkldfjiorejfdjgfdgjkdfjgreioo=1`](https://www.virustotal.com/gui/search/https%3A%2F%2Fbgbmail-gov.dgfiprotocolbd.workers.dev%2Flogin%2F%3Fdhsfiourewjdfjgkfdgkldfjiorejfdjgfdgjkdfjgreioo%3D1) | url | — | openphish, tweetfeed | 2026-11-25T17:46:08Z | 70 |
| [`hxxp://www[.]shopeeid79[.]blogspot[.]com/`](https://www.virustotal.com/gui/search/http%3A%2F%2Fwww.shopeeid79.blogspot.com%2F) | url | — | openphish | — | 70 |
| [`hxxp://www[.]facebook-source[.]blogspot[.]com/`](https://www.virustotal.com/gui/search/http%3A%2F%2Fwww.facebook-source.blogspot.com%2F) | url | — | openphish | — | 70 |
| [`hxxps://melodious-figolla-db551d[.]netlify[.]app/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fmelodious-figolla-db551d.netlify.app%2F) | url | — | openphish | — | 70 |
| [`hxxp://infinix02882[.]square[.]site/`](https://www.virustotal.com/gui/search/http%3A%2F%2Finfinix02882.square.site%2F) | url | — | openphish | — | 70 |
| [`hxxps://facebook-247-support[.]blogspot[.]com/`](https://www.virustotal.com/gui/search/https%3A%2F%2Ffacebook-247-support.blogspot.com%2F) | url | — | openphish | — | 70 |
| [`hxxps://steamconmmunity[.]life/profile/7655462238669691`](https://www.virustotal.com/gui/search/https%3A%2F%2Fsteamconmmunity.life%2Fprofile%2F7655462238669691) | url | — | openphish | — | 70 |
| [`hxxp://sp28ct11-rumvani-biz-zemkaro[.]pages[.]dev/`](https://www.virustotal.com/gui/search/http%3A%2F%2Fsp28ct11-rumvani-biz-zemkaro.pages.dev%2F) | url | — | openphish | — | 70 |
| [`hxxps://php-code2000[.]info/lum`](https://www.virustotal.com/gui/search/https%3A%2F%2Fphp-code2000.info%2Flum) | url | — | openphish | — | 70 |
| [`hxxp://centerproxc[.]xyz/`](https://www.virustotal.com/gui/search/http%3A%2F%2Fcenterproxc.xyz%2F) | url | — | openphish | — | 70 |
| [`hxxps://jlu[.]evgom[.]shop/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fjlu.evgom.shop%2F) | url | — | openphish | — | 70 |
| [`hxxps://mid6gg[.]eventzones[.]de/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fmid6gg.eventzones.de%2F) | url | — | openphish | — | 70 |
| [`hxxps://aprovesecenter[.]com/`](https://www.virustotal.com/gui/search/https%3A%2F%2Faprovesecenter.com%2F) | url | — | openphish | — | 70 |
| [`hxxps://www[.]facebooklogin01[.]blogspot[.]com/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fwww.facebooklogin01.blogspot.com%2F) | url | — | openphish | — | 70 |
| [`hxxp://www[.]88ehs[.]tenantid472384782[.]sbs/`](https://www.virustotal.com/gui/search/http%3A%2F%2Fwww.88ehs.tenantid472384782.sbs%2F) | url | — | openphish | — | 70 |
| [`hxxps://mercadolivre-mobile[.]217-77-5-150[.]sslip[.]io/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fmercadolivre-mobile.217-77-5-150.sslip.io%2F) | url | — | openphish | — | 70 |
| [`hxxps://badenwuerttemberg[.]info/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fbadenwuerttemberg.info%2F) | url | — | openphish | — | 70 |
| [`hxxps://www[.]jlgenfekjlfnvtgpegkwr[.]xyz/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fwww.jlgenfekjlfnvtgpegkwr.xyz%2F) | url | — | openphish | — | 70 |
| [`hxxps://www[.]noticeofpleadings[.]net/amadey/domainseizurenotice[.]htm`](https://www.virustotal.com/gui/search/https%3A%2F%2Fwww.noticeofpleadings.net%2Famadey%2Fdomainseizurenotice.htm) | url | — | openphish | — | 70 |
| [`hxxp://www[.]ultimateamplifier[.]world/`](https://www.virustotal.com/gui/search/http%3A%2F%2Fwww.ultimateamplifier.world%2F) | url | — | openphish | — | 70 |
| [`hxxps://spf66[.]com/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fspf66.com%2F) | url | — | openphish | — | 70 |
| [`hxxps://spy63[.]com/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fspy63.com%2F) | url | — | openphish | — | 70 |
---

<sub>Generated by [threat-intel-pipeline](https://github.com/Enendugodwin/Threat-Intelligence-Platform) · Sources: URLhaus, Feodo Tracker, ThreatFox, Tor Project, AlienVault OTX · Indicators are defanged for safe display · Outputs: `dist/stix/bundle.json`, `dist/sigma/`, `dist/suricata/ti.rules`, `dist/iocs.csv`, `dist/tor/tor_nodes.txt` (published as the workflow artifact `threat-intel-output`).</sub>
