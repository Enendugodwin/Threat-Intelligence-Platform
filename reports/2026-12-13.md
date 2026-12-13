# Threat Intel Pulse — 2026-12-13

**Window:** last 7 days · **Generated:** 2026-12-13T21:58:59Z UTC

| Metric | Value |
| --- | --- |
| Indicators tracked | 68279 |
| New in window | 13083 |
| Malware families (annotated) | 20 |
| ATT&CK techniques (heuristic) | 23 |

## Feed health

| Feed | Indicators this run | Status |
| --- | --- | --- |
| feodo | 5 | ok |
| openphish | 300 | ok |
| circl | 314 | ok |
| tor | 10717 | ok |
| blocklist_de | 3000 | ok |
| binarydefense | 1392 | ok |
| greensnow | 2000 | ok |
| phishing_army | 3000 | ok |
| et_compromised | 1000 | ok |
| urlhaus_filter | 5000 | ok |
| tweetfeed | 2681 | ok |

## Indicators by type

| Type | Total | New |
| --- | --- | --- |
| ipv4 | 44339 | 7741 |
| url | 11866 | 3584 |
| domain | 7218 | 1262 |
| ipv6 | 3771 | 156 |
| sha256 | 905 | 269 |
| md5 | 180 | 71 |

## Tor relay / exit nodes

| Metric | Value |
| --- | --- |
| Nodes tracked | 13443 |
| Exit nodes | 2662 |
| Other relays | 10781 |
| New in window | 1050 |

Sample (20 of 13443, source: Tor Project Onionoo):
- `1[.]161[.]139[.]48`
- `1[.]248[.]96[.]163`
- `1[.]34[.]44[.]234`
- `100[.]1[.]157[.]102`
- `100[.]12[.]167[.]245`
- `100[.]2[.]63[.]41`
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
- `102[.]130[.]113[.]9`

Full list: `dist/tor/tor_nodes.txt` (in the `threat-intel-output` workflow artifact).
## Top malware families

| Family | Indicators | New | ATT&CK (heuristic) |
| --- | --- | --- | --- |
| ClickFix | 237 | 16 | — |
| Magecart | 76 | 70 | — |
| Kimsuky | 64 | 22 | — |
| ValleyRAT | 63 | 49 | — |
| cryptoscam | 49 | 10 | — |
| Vidar | 37 | 0 | T1555, T1071.001, T1567 |
| AiTM | 21 | 0 | — |
| Formbook | 16 | 0 | T1566.001, T1056.001, T1555, T1071.001, T1567 |
| AsyncRAT | 13 | 13 | T1566.001, T1547.001, T1056.001, T1113, T1071.001 |
| DPRK | 8 | 8 | — |
| Mirai | 6 | 0 | T1498, T1071.001 |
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
| T1566 | Phishing | initial-access | 15126 |
| T1566.002 | Spearphishing Link | initial-access | 15126 |
| T1071.001 | Web Protocols | command-and-control | 52181 |
| T1573 | Encrypted Channel | command-and-control | 5474 |
| T1555 | Credentials from Password Stores | credential-access | 126 |
| T1567 | Exfiltration Over Web Service | exfiltration | 126 |
| T1056.001 | Keylogging | collection, credential-access | 107 |
| T1552.001 | Credentials In Files | credential-access | 107 |
| T1566.001 | Spearphishing Attachment | initial-access | 39 |
| T1486 | Data Encrypted for Impact | impact | 30 |
| T1490 | Inhibit System Recovery | impact | 30 |
| T1562.001 | Disable or Modify Tools | defense-evasion | 30 |
| T1547.001 | Registry Run Keys / Startup Folder | persistence, privilege-escalation | 18 |
| T1113 | Screen Capture | collection | 17 |
| T1055 | Process Injection | defense-evasion, privilege-escalation | 16 |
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
| [`hxxps://orientethanol[.]com/htlm/linkedin[.]html`](https://www.virustotal.com/gui/search/https%3A%2F%2Forientethanol.com%2Fhtlm%2Flinkedin.html) | url | — | openphish, tweetfeed | 2026-12-13T06:01:13Z | 70 |
| [`hxxps://bombaygoldanddiamonds[.]com/homepage/drctpadobe[.]html`](https://www.virustotal.com/gui/search/https%3A%2F%2Fbombaygoldanddiamonds.com%2Fhomepage%2Fdrctpadobe.html) | url | — | openphish, tweetfeed | 2026-12-09T12:01:34Z | 70 |
| [`hxxps://docbolotov[.]ru/RED/madeinchina/madeinchina/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fdocbolotov.ru%2FRED%2Fmadeinchina%2Fmadeinchina%2F) | url | — | openphish, tweetfeed | 2026-12-07T12:10:25Z | 70 |
| [`hxxp://id3112[.]business-hub-agency[.]com/`](https://www.virustotal.com/gui/search/http%3A%2F%2Fid3112.business-hub-agency.com%2F) | url | — | openphish | — | 70 |
| [`hxxps://grizint-theecex[.]netlify[.]app/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fgrizint-theecex.netlify.app%2F) | url | — | openphish | — | 70 |
| [`hxxps://vemlori-dazmero-kavzumo[.]pages[.]dev/appeals/submit-appeal-form/return/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fvemlori-dazmero-kavzumo.pages.dev%2Fappeals%2Fsubmit-appeal-form%2Freturn%2F) | url | — | openphish | — | 70 |
| [`hxxps://zermari-kuzvori-lavmero[.]pages[.]dev/appeals/submit-appeal-form/return/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fzermari-kuzvori-lavmero.pages.dev%2Fappeals%2Fsubmit-appeal-form%2Freturn%2F) | url | — | openphish | — | 70 |
| [`hxxp://mavdumo-zelrani-kavkelo[.]pages[.]dev/`](https://www.virustotal.com/gui/search/http%3A%2F%2Fmavdumo-zelrani-kavkelo.pages.dev%2F) | url | — | openphish | — | 70 |
| [`hxxp://sp5ct12-ravzelo-biz-94i[.]pages[.]dev/`](https://www.virustotal.com/gui/search/http%3A%2F%2Fsp5ct12-ravzelo-biz-94i.pages.dev%2F) | url | — | openphish | — | 70 |
| [`hxxp://gzuwh-18o-8bwl-yf3vh-12-10-2026-hh[.]pages[.]dev/`](https://www.virustotal.com/gui/search/http%3A%2F%2Fgzuwh-18o-8bwl-yf3vh-12-10-2026-hh.pages.dev%2F) | url | — | openphish | — | 70 |
| [`hxxps://macroxcunningpb-f0ewdtgpfmd9a5cy[.]z02[.]azurefd[.]net/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fmacroxcunningpb-f0ewdtgpfmd9a5cy.z02.azurefd.net%2F) | url | — | openphish | — | 70 |
| [`hxxps://dev[.]regent-lighting[.]co[.]in/acc/membercenter[.]made-in-china[.]com/index[.]html`](https://www.virustotal.com/gui/search/https%3A%2F%2Fdev.regent-lighting.co.in%2Facc%2Fmembercenter.made-in-china.com%2Findex.html) | url | — | openphish | — | 70 |
| [`hxxps://geminixllogin[.]gitbook[.]io/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fgeminixllogin.gitbook.io%2F) | url | — | openphish | — | 70 |
| [`hxxp://8312211422245222224552245597[.]biz/`](https://www.virustotal.com/gui/search/http%3A%2F%2F8312211422245222224552245597.biz%2F) | url | — | openphish | — | 70 |
| [`hxxps://8312211422245222224552245596[.]biz/`](https://www.virustotal.com/gui/search/https%3A%2F%2F8312211422245222224552245596.biz%2F) | url | — | openphish | — | 70 |
| [`hxxps://www[.]13367788[.]com/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fwww.13367788.com%2F) | url | — | openphish | — | 70 |
| [`hxxps://mteamasklogxin[.]gitbook[.]io/us/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fmteamasklogxin.gitbook.io%2Fus%2F) | url | — | openphish | — | 70 |
| [`hxxp://skoldrix-biz-bravane-plumtel[.]pages[.]dev/`](https://www.virustotal.com/gui/search/http%3A%2F%2Fskoldrix-biz-bravane-plumtel.pages.dev%2F) | url | — | openphish | — | 70 |
| [`hxxp://lazkumo-zermari-mavkori[.]pages[.]dev/`](https://www.virustotal.com/gui/search/http%3A%2F%2Flazkumo-zermari-mavkori.pages.dev%2F) | url | — | openphish | — | 70 |
| [`hxxp://asterion-legacy-ed8f[.]s2506085[.]workers[.]dev/`](https://www.virustotal.com/gui/search/http%3A%2F%2Fasterion-legacy-ed8f.s2506085.workers.dev%2F) | url | — | openphish | — | 70 |
| [`hxxp://www[.]xfwebmailsdss[.]weebly[.]com/`](https://www.virustotal.com/gui/search/http%3A%2F%2Fwww.xfwebmailsdss.weebly.com%2F) | url | — | openphish | — | 70 |
| [`hxxps://www[.]kucoinrewards[.]blogspot[.]com/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fwww.kucoinrewards.blogspot.com%2F) | url | — | openphish | — | 70 |
| [`hxxps://help-io-trezo-en[.]pages[.]dev/robots[.]txt`](https://www.virustotal.com/gui/search/https%3A%2F%2Fhelp-io-trezo-en.pages.dev%2Frobots.txt) | url | — | openphish | — | 70 |
| [`hxxp://www[.]plazapelicanosclubbeach[.]hoteltodoincluido[.]org/`](https://www.virustotal.com/gui/search/http%3A%2F%2Fwww.plazapelicanosclubbeach.hoteltodoincluido.org%2F) | url | — | openphish | — | 70 |
| [`hxxp://facebook-login-facebook[.]blogspot[.]com/`](https://www.virustotal.com/gui/search/http%3A%2F%2Ffacebook-login-facebook.blogspot.com%2F) | url | — | openphish | — | 70 |
---

<sub>Generated by [threat-intel-pipeline](https://github.com/Enendugodwin/Threat-Intelligence-Platform) · Sources: URLhaus, Feodo Tracker, ThreatFox, Tor Project, AlienVault OTX · Indicators are defanged for safe display · Outputs: `dist/stix/bundle.json`, `dist/sigma/`, `dist/suricata/ti.rules`, `dist/iocs.csv`, `dist/tor/tor_nodes.txt` (published as the workflow artifact `threat-intel-output`).</sub>
