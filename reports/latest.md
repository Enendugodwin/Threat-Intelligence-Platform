# Threat Intel Pulse — 2026-12-13

**Window:** last 7 days · **Generated:** 2026-12-13T04:43:08Z UTC

| Metric | Value |
| --- | --- |
| Indicators tracked | 68782 |
| New in window | 13635 |
| Malware families (annotated) | 20 |
| ATT&CK techniques (heuristic) | 23 |

## Feed health

| Feed | Indicators this run | Status |
| --- | --- | --- |
| feodo | 5 | ok |
| openphish | 300 | ok |
| circl | 314 | ok |
| tor | 10694 | ok |
| blocklist_de | 3000 | ok |
| binarydefense | 1392 | ok |
| greensnow | 2000 | ok |
| phishing_army | 3000 | ok |
| et_compromised | 1000 | ok |
| urlhaus_filter | 5000 | ok |
| tweetfeed | 2556 | ok |

## Indicators by type

| Type | Total | New |
| --- | --- | --- |
| ipv4 | 44285 | 7946 |
| url | 12216 | 3921 |
| domain | 7411 | 1283 |
| ipv6 | 3755 | 145 |
| sha256 | 914 | 270 |
| md5 | 201 | 70 |

## Tor relay / exit nodes

| Metric | Value |
| --- | --- |
| Nodes tracked | 13394 |
| Exit nodes | 2659 |
| Other relays | 10735 |
| New in window | 1066 |

Sample (20 of 13394, source: Tor Project Onionoo):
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
- `100[.]8[.]53[.]245`
- `101[.]182[.]237[.]6`
- `101[.]186[.]183[.]53`
- `101[.]55[.]125[.]10`
- `102[.]130[.]113[.]29`
- `102[.]130[.]113[.]30`
- `102[.]130[.]113[.]42`
- `102[.]130[.]113[.]9`
- `102[.]130[.]115[.]59`

Full list: `dist/tor/tor_nodes.txt` (in the `threat-intel-output` workflow artifact).
## Top malware families

| Family | Indicators | New | ATT&CK (heuristic) |
| --- | --- | --- | --- |
| ClickFix | 261 | 10 | — |
| Kimsuky | 92 | 22 | — |
| Magecart | 76 | 70 | — |
| ValleyRAT | 63 | 49 | — |
| cryptoscam | 51 | 10 | — |
| Vidar | 37 | 0 | T1555, T1071.001, T1567 |
| AiTM | 21 | 0 | — |
| Formbook | 16 | 0 | T1566.001, T1056.001, T1555, T1071.001, T1567 |
| AsyncRAT | 13 | 13 | T1566.001, T1547.001, T1056.001, T1113, T1071.001 |
| DPRK | 8 | 8 | — |
| Mirai | 7 | 0 | T1498, T1071.001 |
| infostealer | 5 | 0 | — |
| GuLoader | 4 | 0 | T1027, T1059.005, T1055, T1105 |
| MustangPanda | 4 | 0 | — |
| QakBot | 4 | 0 | T1566.001, T1204.002, T1055, T1071.001, T1105, T1027, T1041 |
| Remcos | 4 | 0 | T1566.001, T1547.001, T1056.001, T1113, T1071.001, T1573 |
| Sliver | 4 | 0 | T1071.001, T1573, T1090, T1055 |
| Cobalt Strike | 3 | 0 | T1071.001, T1573, T1055, T1059.001, T1105, T1090 |
| CobaltStrike | 3 | 3 | — |
| Mispadu | 3 | 0 | — |

## ATT&CK coverage (heuristic)

| Technique | Name | Tactics | Indicators |
| --- | --- | --- | --- |
| T1566 | Phishing | initial-access | 15379 |
| T1566.002 | Spearphishing Link | initial-access | 15379 |
| T1071.001 | Web Protocols | command-and-control | 52408 |
| T1573 | Encrypted Channel | command-and-control | 5491 |
| T1555 | Credentials from Password Stores | credential-access | 131 |
| T1567 | Exfiltration Over Web Service | exfiltration | 131 |
| T1552.001 | Credentials In Files | credential-access | 112 |
| T1056.001 | Keylogging | collection, credential-access | 109 |
| T1566.001 | Spearphishing Attachment | initial-access | 39 |
| T1486 | Data Encrypted for Impact | impact | 26 |
| T1490 | Inhibit System Recovery | impact | 26 |
| T1562.001 | Disable or Modify Tools | defense-evasion | 26 |
| T1547.001 | Registry Run Keys / Startup Folder | persistence, privilege-escalation | 18 |
| T1113 | Screen Capture | collection | 17 |
| T1055 | Process Injection | defense-evasion, privilege-escalation | 16 |
| T1105 | Ingress Tool Transfer | command-and-control | 14 |
| T1027 | Obfuscated Files or Information | defense-evasion | 10 |
| T1204.002 | Malicious File | execution | 10 |
| T1498 | Network Denial of Service | impact | 9 |
| T1090 | Proxy | command-and-control | 7 |
| T1041 | Exfiltration Over C2 Channel | exfiltration | 5 |
| T1059.005 | Visual Basic | execution | 5 |
| T1059.001 | PowerShell | execution | 3 |

## Notable new indicators

| Indicator (defanged) | Type | Family | Sources | First seen | Confidence |
| --- | --- | --- | --- | --- | --- |
| [`hxxps://bombaygoldanddiamonds[.]com/homepage/drctpadobe[.]html`](https://www.virustotal.com/gui/search/https%3A%2F%2Fbombaygoldanddiamonds.com%2Fhomepage%2Fdrctpadobe.html) | url | — | openphish, tweetfeed | 2026-12-09T12:01:34Z | 70 |
| [`hxxps://docbolotov[.]ru/RED/madeinchina/madeinchina/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fdocbolotov.ru%2FRED%2Fmadeinchina%2Fmadeinchina%2F) | url | — | openphish, tweetfeed | 2026-12-07T12:10:25Z | 70 |
| [`hxxps://errrnda403-emc0hxhhekb9amgw[.]australiacentral-01[.]azurewebsites[.]net/`](https://www.virustotal.com/gui/search/https%3A%2F%2Ferrrnda403-emc0hxhhekb9amgw.australiacentral-01.azurewebsites.net%2F) | url | — | openphish | — | 70 |
| [`hxxp://www[.]nepbe[.]com/`](https://www.virustotal.com/gui/search/http%3A%2F%2Fwww.nepbe.com%2F) | url | — | openphish | — | 70 |
| [`hxxp://adfccc[.]blogspot[.]com/`](https://www.virustotal.com/gui/search/http%3A%2F%2Fadfccc.blogspot.com%2F) | url | — | openphish | — | 70 |
| [`hxxp://www[.]adfccc[.]blogspot[.]com/`](https://www.virustotal.com/gui/search/http%3A%2F%2Fwww.adfccc.blogspot.com%2F) | url | — | openphish | — | 70 |
| [`hxxps://www[.]binance-news[.]blogspot[.]com/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fwww.binance-news.blogspot.com%2F) | url | — | openphish | — | 70 |
| [`hxxp://www[.]cek-profil-facebook-com1fgv234vdxytr6[.]blogspot[.]com/`](https://www.virustotal.com/gui/search/http%3A%2F%2Fwww.cek-profil-facebook-com1fgv234vdxytr6.blogspot.com%2F) | url | — | openphish | — | 70 |
| [`hxxps://www[.]bigshopee597[.]blogspot[.]com/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fwww.bigshopee597.blogspot.com%2F) | url | — | openphish | — | 70 |
| [`hxxp://www[.]facebooksocialpage[.]blogspot[.]com/`](https://www.virustotal.com/gui/search/http%3A%2F%2Fwww.facebooksocialpage.blogspot.com%2F) | url | — | openphish | — | 70 |
| [`hxxp://www[.]facebooklinksk[.]blogspot[.]com/`](https://www.virustotal.com/gui/search/http%3A%2F%2Fwww.facebooklinksk.blogspot.com%2F) | url | — | openphish | — | 70 |
| [`hxxps://www[.]facebookmz[.]blogspot[.]com/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fwww.facebookmz.blogspot.com%2F) | url | — | openphish | — | 70 |
| [`hxxps://www[.]facebook-reward[.]blogspot[.]com/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fwww.facebook-reward.blogspot.com%2F) | url | — | openphish | — | 70 |
| [`hxxp://www[.]facebooklende[.]blogspot[.]com/`](https://www.virustotal.com/gui/search/http%3A%2F%2Fwww.facebooklende.blogspot.com%2F) | url | — | openphish | — | 70 |
| [`hxxps://956473coinbase[.]com/pages/coinbase/load/`](https://www.virustotal.com/gui/search/https%3A%2F%2F956473coinbase.com%2Fpages%2Fcoinbase%2Fload%2F) | url | — | openphish | — | 70 |
| [`hxxps://control-found-rocky-llp[.]trycloudflare[.]com/public/index?ref=business-support-center-DASDFDSYUYEE43FJDSHFSDFsetting%25popup%3Fclient_id=889943718806-ual26tplnot2ea8b7n5t4p77keo8eb`](https://www.virustotal.com/gui/search/https%3A%2F%2Fcontrol-found-rocky-llp.trycloudflare.com%2Fpublic%2Findex%3Fref%3Dbusiness-support-center-DASDFDSYUYEE43FJDSHFSDFsetting%2525popup%253Fclient_id%3D889943718806-ual26tplnot2ea8b7n5t4p77keo8eb) | url | — | openphish | — | 70 |
| [`hxxps://facebooklogin9902[.]blogspot[.]com/`](https://www.virustotal.com/gui/search/https%3A%2F%2Ffacebooklogin9902.blogspot.com%2F) | url | — | openphish | — | 70 |
| [`hxxps://customer-sp-opwincouresilvia[.]pages[.]dev/help/contact/116479291539690appeals/appeals/appeals/submit-appeal-form/return/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fcustomer-sp-opwincouresilvia.pages.dev%2Fhelp%2Fcontact%2F116479291539690appeals%2Fappeals%2Fappeals%2Fsubmit-appeal-form%2Freturn%2F) | url | — | openphish | — | 70 |
| [`hxxps://glittery-dodol-d87481[.]netlify[.]app/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fglittery-dodol-d87481.netlify.app%2F) | url | — | openphish | — | 70 |
| [`hxxp://shopee1799[.]blogspot[.]com/`](https://www.virustotal.com/gui/search/http%3A%2F%2Fshopee1799.blogspot.com%2F) | url | — | openphish | — | 70 |
| [`hxxps://irarities[.]com/__//eqpuwogtu/qcwvj2/x2[.]0/cwvjqtkbg?tgurqpug_varg=eqfg&ueqrg=Ugetgvu[.]TgcfYtkvg[.]EtgcvgfDaCrr[.]Ugewtg%2520qhhnkpg_ceeguu&enkgpv_kf=229h4f61-07gd-454c-9453-f27ddc7ee95d&tgfktgev_wtk=jvvru%253C%252H%252Hnqikp[.]oketquqhvqpnkpg[.]eqo%252Heqooqp%252Hqcwvj2%252Hpcvkxgenkgpv&tgurqpug_oqfg=swgta&uvcvg=%257D%2522kf%2522%253C%2522hkgfdhiengffndeoifkilifheiilekqp%2522%257F`](https://www.virustotal.com/gui/search/https%3A%2F%2Firarities.com%2F__%2F%2Feqpuwogtu%2Fqcwvj2%2Fx2.0%2Fcwvjqtkbg%3Ftgurqpug_varg%3Deqfg%26ueqrg%3DUgetgvu.TgcfYtkvg.EtgcvgfDaCrr.Ugewtg%252520qhhnkpg_ceeguu%26enkgpv_kf%3D229h4f61-07gd-454c-9453-f27ddc7ee95d%26tgfktgev_wtk%3Djvvru%25253C%25252H%25252Hnqikp.oketquqhvqpnkpg.eqo%25252Heqooqp%25252Hqcwvj2%25252Hpcvkxgenkgpv%26tgurqpug_oqfg%3Dswgta%26uvcvg%3D%25257D%252522kf%252522%25253C%252522hkgfdhiengffndeoifkilifheiilekqp%252522%25257F) | url | — | openphish | — | 70 |
| [`hxxps://irarities[.]com/?fmmohahp`](https://www.virustotal.com/gui/search/https%3A%2F%2Firarities.com%2F%3Ffmmohahp) | url | — | openphish | — | 70 |
| [`hxxps://xcjkw3ehuidc-sdjgdv8wejhzxcwa21xz[.]vercel[.]app/careers[.]html/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fxcjkw3ehuidc-sdjgdv8wejhzxcwa21xz.vercel.app%2Fcareers.html%2F) | url | — | openphish | — | 70 |
| [`hxxps://phantom-eight-nu[.]vercel[.]app/signin`](https://www.virustotal.com/gui/search/https%3A%2F%2Fphantom-eight-nu.vercel.app%2Fsignin) | url | — | openphish | — | 70 |
| [`hxxps://consultaserasa[.]online/chat/index[.]html`](https://www.virustotal.com/gui/search/https%3A%2F%2Fconsultaserasa.online%2Fchat%2Findex.html) | url | — | openphish | — | 70 |
---

<sub>Generated by [threat-intel-pipeline](https://github.com/Enendugodwin/Threat-Intelligence-Platform) · Sources: URLhaus, Feodo Tracker, ThreatFox, Tor Project, AlienVault OTX · Indicators are defanged for safe display · Outputs: `dist/stix/bundle.json`, `dist/sigma/`, `dist/suricata/ti.rules`, `dist/iocs.csv`, `dist/tor/tor_nodes.txt` (published as the workflow artifact `threat-intel-output`).</sub>
