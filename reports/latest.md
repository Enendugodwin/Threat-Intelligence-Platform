# Threat Intel Pulse — 2027-01-01

**Window:** last 7 days · **Generated:** 2027-01-01T07:19:29Z UTC

| Metric | Value |
| --- | --- |
| Indicators tracked | 70792 |
| New in window | 12598 |
| Malware families (annotated) | 20 |
| ATT&CK techniques (heuristic) | 23 |

## Feed health

| Feed | Indicators this run | Status |
| --- | --- | --- |
| feodo | 5 | ok |
| openphish | 300 | ok |
| circl | 314 | ok |
| tor | 10714 | ok |
| blocklist_de | 3000 | ok |
| binarydefense | 828 | ok |
| greensnow | 2000 | ok |
| phishing_army | 3000 | ok |
| et_compromised | 1000 | ok |
| urlhaus_filter | 5000 | ok |
| tweetfeed | 1855 | ok |

## Indicators by type

| Type | Total | New |
| --- | --- | --- |
| ipv4 | 46371 | 8000 |
| url | 12307 | 3252 |
| domain | 7114 | 922 |
| ipv6 | 3877 | 175 |
| sha256 | 872 | 182 |
| md5 | 251 | 67 |

## Tor relay / exit nodes

| Metric | Value |
| --- | --- |
| Nodes tracked | 13614 |
| Exit nodes | 2806 |
| Other relays | 10808 |
| New in window | 880 |

Sample (20 of 13614, source: Tor Project Onionoo):
- `1[.]248[.]96[.]163`
- `1[.]34[.]44[.]234`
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
- `101[.]185[.]64[.]3`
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
| ClickFix | 245 | 60 | — |
| ValleyRAT | 122 | 26 | — |
| Magecart | 87 | 0 | — |
| Kimsuky | 36 | 0 | — |
| AiTM | 33 | 0 | — |
| cryptoscam | 18 | 0 | — |
| AsyncRAT | 15 | 0 | T1566.001, T1547.001, T1056.001, T1113, T1071.001 |
| DPRK | 9 | 0 | — |
| infostealer | 8 | 0 | — |
| Mirai | 6 | 0 | T1498, T1071.001 |
| PHP2Shell | 4 | 0 | — |
| QakBot | 4 | 0 | T1566.001, T1204.002, T1055, T1071.001, T1105, T1027, T1041 |
| Sliver | 4 | 3 | T1071.001, T1573, T1090, T1055 |
| CobaltStrike | 3 | 0 | — |
| VShell | 2 | 0 | — |
| Bashlite | 1 | 0 | — |
| Cobalt Strike | 1 | 0 | T1071.001, T1573, T1055, T1059.001, T1105, T1090 |
| Emotet | 1 | 0 | T1566.001, T1204.002, T1059.005, T1547.001, T1071.001, T1105, T1027 |
| Unknown malware | 1 | 0 | — |
| Xworm | 1 | 0 | — |

## ATT&CK coverage (heuristic)

| Technique | Name | Tactics | Indicators |
| --- | --- | --- | --- |
| T1566 | Phishing | initial-access | 14395 |
| T1566.002 | Spearphishing Link | initial-access | 14395 |
| T1071.001 | Web Protocols | command-and-control | 55403 |
| T1573 | Encrypted Channel | command-and-control | 5613 |
| T1056.001 | Keylogging | collection, credential-access | 178 |
| T1552.001 | Credentials In Files | credential-access | 165 |
| T1555 | Credentials from Password Stores | credential-access | 165 |
| T1567 | Exfiltration Over Web Service | exfiltration | 165 |
| T1486 | Data Encrypted for Impact | impact | 33 |
| T1490 | Inhibit System Recovery | impact | 33 |
| T1562.001 | Disable or Modify Tools | defense-evasion | 33 |
| T1566.001 | Spearphishing Attachment | initial-access | 21 |
| T1547.001 | Registry Run Keys / Startup Folder | persistence, privilege-escalation | 16 |
| T1113 | Screen Capture | collection | 15 |
| T1055 | Process Injection | defense-evasion, privilege-escalation | 10 |
| T1105 | Ingress Tool Transfer | command-and-control | 8 |
| T1498 | Network Denial of Service | impact | 8 |
| T1027 | Obfuscated Files or Information | defense-evasion | 6 |
| T1204.002 | Malicious File | execution | 6 |
| T1041 | Exfiltration Over C2 Channel | exfiltration | 5 |
| T1090 | Proxy | command-and-control | 5 |
| T1059.001 | PowerShell | execution | 1 |
| T1059.005 | Visual Basic | execution | 1 |

## Notable new indicators

| Indicator (defanged) | Type | Family | Sources | First seen | Confidence |
| --- | --- | --- | --- | --- | --- |
| [`hxxps://hasanjamali[.]ir/invitee/download[.]html`](https://www.virustotal.com/gui/search/https%3A%2F%2Fhasanjamali.ir%2Finvitee%2Fdownload.html) | url | — | openphish, tweetfeed | 2026-12-31T06:00:58Z | 70 |
| [`hxxps://hasanjamali[.]ir/invitee/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fhasanjamali.ir%2Finvitee%2F) | url | — | openphish, tweetfeed | 2026-12-31T02:57:35Z | 70 |
| [`hxxps://onixone[.]com[.]co/UPDATE/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fonixone.com.co%2FUPDATE%2F) | url | — | openphish, tweetfeed | 2026-12-29T04:00:48Z | 70 |
| [`hxxps://rpy2i-vz3-x5y9-qonss-01122026-hh[.]pages[.]dev/appeals/submit-appeal-form/return/appeals/submit-appeal-form/return/`](https://www.virustotal.com/gui/search/https%3A%2F%2Frpy2i-vz3-x5y9-qonss-01122026-hh.pages.dev%2Fappeals%2Fsubmit-appeal-form%2Freturn%2Fappeals%2Fsubmit-appeal-form%2Freturn%2F) | url | — | openphish | — | 70 |
| [`hxxps://rulvuko-kavmari-zermelo[.]pages[.]dev/`](https://www.virustotal.com/gui/search/https%3A%2F%2Frulvuko-kavmari-zermelo.pages.dev%2F) | url | — | openphish | — | 70 |
| [`hxxps://owa[.]inboxadmin[.]org/education_redirect_second?8c5781c2-7b1e-4035-b1d7-990e269e5380`](https://www.virustotal.com/gui/search/https%3A%2F%2Fowa.inboxadmin.org%2Feducation_redirect_second%3F8c5781c2-7b1e-4035-b1d7-990e269e5380) | url | — | openphish | — | 70 |
| [`hxxps://owa[.]inboxadmin[.]org/secure/training/6422c2/8c5781c2-7b1e-4035-b1d7-990e269e5380/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fowa.inboxadmin.org%2Fsecure%2Ftraining%2F6422c2%2F8c5781c2-7b1e-4035-b1d7-990e269e5380%2F) | url | — | openphish | — | 70 |
| [`hxxps://www[.]verification-portal-center[.]vercel[.]app/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fwww.verification-portal-center.vercel.app%2F) | url | — | openphish | — | 70 |
| [`hxxps://facebook-login-login[.]blogspot[.]com/`](https://www.virustotal.com/gui/search/https%3A%2F%2Ffacebook-login-login.blogspot.com%2F) | url | — | openphish | — | 70 |
| [`hxxps://qwe-9zc[.]pages[.]dev/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fqwe-9zc.pages.dev%2F) | url | — | openphish | — | 70 |
| [`hxxps://a[.]app-alrts[.]com/education_redirect_second?8c5781c2-7b1e-4035-b1d7-990e269e5380`](https://www.virustotal.com/gui/search/https%3A%2F%2Fa.app-alrts.com%2Feducation_redirect_second%3F8c5781c2-7b1e-4035-b1d7-990e269e5380) | url | — | openphish | — | 70 |
| [`hxxps://a[.]app-alrts[.]com/education_redirect_second/8c5781c2-7b1e-4035-b1d7-990e269e5380`](https://www.virustotal.com/gui/search/https%3A%2F%2Fa.app-alrts.com%2Feducation_redirect_second%2F8c5781c2-7b1e-4035-b1d7-990e269e5380) | url | — | openphish | — | 70 |
| [`hxxps://ebaymclaren-austin[.]eventshouse[.]app/?waid=6bc9fd8a3e4bb14e6204274b6d87e8ac7c9bf79f48669e8cc4a18c628c255b06994daab049299b4f3731e658f24e2ed0cb77601977abb84b7d3e262b59227596MTX6o%2FOTKSyB7cy%2FCWY3t5cyxPxaScFSYSdfCeXgjAo%3D`](https://www.virustotal.com/gui/search/https%3A%2F%2Febaymclaren-austin.eventshouse.app%2F%3Fwaid%3D6bc9fd8a3e4bb14e6204274b6d87e8ac7c9bf79f48669e8cc4a18c628c255b06994daab049299b4f3731e658f24e2ed0cb77601977abb84b7d3e262b59227596MTX6o%252FOTKSyB7cy%252FCWY3t5cyxPxaScFSYSdfCeXgjAo%253D) | url | — | openphish | — | 70 |
| [`hxxps://prevaqf-6021318891-2d6dmpnn-3202855[.]pages[.]dev/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fprevaqf-6021318891-2d6dmpnn-3202855.pages.dev%2F) | url | — | openphish | — | 70 |
| [`hxxps://netflix-clone-nine-ashy[.]vercel[.]app/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fnetflix-clone-nine-ashy.vercel.app%2F) | url | — | openphish | — | 70 |
| [`hxxps://qdnsm-qhy-8cwf-1cw47-02-10-2026-hh[.]pages[.]dev/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fqdnsm-qhy-8cwf-1cw47-02-10-2026-hh.pages.dev%2F) | url | — | openphish | — | 70 |
| [`hxxps://webmail[.]careerpostings[.]org/education_redirect_second?8c5781c2-7b1e-4035-b1d7-990e269e5380`](https://www.virustotal.com/gui/search/https%3A%2F%2Fwebmail.careerpostings.org%2Feducation_redirect_second%3F8c5781c2-7b1e-4035-b1d7-990e269e5380) | url | — | openphish | — | 70 |
| [`hxxps://sharepoint[.]securefiledrives[.]com/education_redirect_second?8c5781c2-7b1e-4035-b1d7-990e269e5380`](https://www.virustotal.com/gui/search/https%3A%2F%2Fsharepoint.securefiledrives.com%2Feducation_redirect_second%3F8c5781c2-7b1e-4035-b1d7-990e269e5380) | url | — | openphish | — | 70 |
| [`hxxps://webmail[.]careerpostings[.]org/secure/training/6422c2/8c5781c2-7b1e-4035-b1d7-990e269e5380/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fwebmail.careerpostings.org%2Fsecure%2Ftraining%2F6422c2%2F8c5781c2-7b1e-4035-b1d7-990e269e5380%2F) | url | — | openphish | — | 70 |
| [`hxxps://sharepoint[.]securefiledrives[.]com/education_redirect_second/8c5781c2-7b1e-4035-b1d7-990e269e5380/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fsharepoint.securefiledrives.com%2Feducation_redirect_second%2F8c5781c2-7b1e-4035-b1d7-990e269e5380%2F) | url | — | openphish | — | 70 |
| [`hxxps://trst-walet-en[.]pages[.]dev/`](https://www.virustotal.com/gui/search/https%3A%2F%2Ftrst-walet-en.pages.dev%2F) | url | — | openphish | — | 70 |
| [`hxxps://newcfvl[.]pages[.]dev/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fnewcfvl.pages.dev%2F) | url | — | openphish | — | 70 |
| [`hxxps://mzjias3ed[.]pages[.]dev/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fmzjias3ed.pages.dev%2F) | url | — | openphish | — | 70 |
| [`hxxps://remaxresidential[.]pages[.]dev/AdobeEstate/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fremaxresidential.pages.dev%2FAdobeEstate%2F) | url | — | openphish | — | 70 |
| [`hxxps://morzelo-kavdari-cu20[.]pages[.]dev/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fmorzelo-kavdari-cu20.pages.dev%2F) | url | — | openphish | — | 70 |
---

<sub>Generated by [threat-intel-pipeline](https://github.com/Enendugodwin/Threat-Intelligence-Platform) · Sources: URLhaus, Feodo Tracker, ThreatFox, Tor Project, AlienVault OTX · Indicators are defanged for safe display · Outputs: `dist/stix/bundle.json`, `dist/sigma/`, `dist/suricata/ti.rules`, `dist/iocs.csv`, `dist/tor/tor_nodes.txt` (published as the workflow artifact `threat-intel-output`).</sub>
