# Threat Intel Pulse — 2026-12-06

**Window:** last 7 days · **Generated:** 2026-12-06T07:52:17Z UTC

| Metric | Value |
| --- | --- |
| Indicators tracked | 69048 |
| New in window | 13287 |
| Malware families (annotated) | 20 |
| ATT&CK techniques (heuristic) | 23 |

## Feed health

| Feed | Indicators this run | Status |
| --- | --- | --- |
| feodo | 5 | ok |
| openphish | 300 | ok |
| circl | 314 | ok |
| tor | 10684 | ok |
| blocklist_de | 3000 | ok |
| binarydefense | 861 | ok |
| greensnow | 2000 | ok |
| phishing_army | 3000 | ok |
| et_compromised | 630 | ok |
| urlhaus_filter | 5000 | ok |
| tweetfeed | 2403 | ok |

## Indicators by type

| Type | Total | New |
| --- | --- | --- |
| ipv4 | 44092 | 7559 |
| url | 12977 | 3942 |
| domain | 7155 | 1314 |
| ipv6 | 3748 | 164 |
| sha256 | 889 | 268 |
| md5 | 187 | 40 |

## Tor relay / exit nodes

| Metric | Value |
| --- | --- |
| Nodes tracked | 13128 |
| Exit nodes | 2518 |
| Other relays | 10610 |
| New in window | 944 |

Sample (20 of 13128, source: Tor Project Onionoo):
- `1[.]161[.]139[.]48`
- `1[.]34[.]44[.]234`
- `100[.]12[.]167[.]245`
- `100[.]2[.]63[.]41`
- `100[.]35[.]77[.]114`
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
| ClickFix | 338 | 32 | — |
| Kimsuky | 76 | 0 | — |
| Vidar | 58 | 37 | T1555, T1071.001, T1567 |
| Formbook | 57 | 0 | T1566.001, T1056.001, T1555, T1071.001, T1567 |
| cryptoscam | 41 | 29 | — |
| AiTM | 21 | 0 | — |
| Remcos | 16 | 0 | T1566.001, T1547.001, T1056.001, T1113, T1071.001, T1573 |
| ValleyRAT | 12 | 0 | — |
| infostealer | 8 | 0 | — |
| Mirai | 7 | 0 | T1498, T1071.001 |
| Magecart | 6 | 6 | — |
| GuLoader | 4 | 0 | T1027, T1059.005, T1055, T1105 |
| MustangPanda | 4 | 0 | — |
| QakBot | 4 | 0 | T1566.001, T1204.002, T1055, T1071.001, T1105, T1027, T1041 |
| Sliver | 4 | 0 | T1071.001, T1573, T1090, T1055 |
| Cobalt Strike | 3 | 0 | T1071.001, T1573, T1055, T1059.001, T1105, T1090 |
| Mispadu | 3 | 0 | — |
| Unknown malware | 3 | 0 | — |
| Xworm | 3 | 0 | — |
| Evilginx | 2 | 0 | — |

## ATT&CK coverage (heuristic)

| Technique | Name | Tactics | Indicators |
| --- | --- | --- | --- |
| T1566 | Phishing | initial-access | 16732 |
| T1566.002 | Spearphishing Link | initial-access | 16732 |
| T1071.001 | Web Protocols | command-and-control | 51269 |
| T1573 | Encrypted Channel | command-and-control | 5879 |
| T1555 | Credentials from Password Stores | credential-access | 187 |
| T1567 | Exfiltration Over Web Service | exfiltration | 187 |
| T1552.001 | Credentials In Files | credential-access | 127 |
| T1056.001 | Keylogging | collection, credential-access | 97 |
| T1486 | Data Encrypted for Impact | impact | 80 |
| T1490 | Inhibit System Recovery | impact | 80 |
| T1562.001 | Disable or Modify Tools | defense-evasion | 80 |
| T1566.001 | Spearphishing Attachment | initial-access | 79 |
| T1547.001 | Registry Run Keys / Startup Folder | persistence, privilege-escalation | 17 |
| T1055 | Process Injection | defense-evasion, privilege-escalation | 16 |
| T1113 | Screen Capture | collection | 16 |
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
| [`hxxp://itm[.]ebay[.]co[.]uk[.]6e960cfc01e049[.]de/aw/eBayISAPIdll/01KGJ6AGTEYS8VNABTAH1DE3YS/7d2a13a39cbe24380978f354290c0/1`](https://www.virustotal.com/gui/search/http%3A%2F%2Fitm.ebay.co.uk.6e960cfc01e049.de%2Faw%2FeBayISAPIdll%2F01KGJ6AGTEYS8VNABTAH1DE3YS%2F7d2a13a39cbe24380978f354290c0%2F1) | url | — | openphish, tweetfeed | 2026-12-05T13:02:08Z | 70 |
| [`hxxps://institutoinfantil[.]com[.]br/wp-admin/acrbtinstall[.]html`](https://www.virustotal.com/gui/search/https%3A%2F%2Finstitutoinfantil.com.br%2Fwp-admin%2Facrbtinstall.html) | url | — | openphish, tweetfeed | 2026-12-04T08:49:34Z | 70 |
| [`hxxps://supplemental-steps-cf49[.]abubakari-kalinyi23[.]workers[.]dev/career_journal/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fsupplemental-steps-cf49.abubakari-kalinyi23.workers.dev%2Fcareer_journal%2F) | url | — | openphish | — | 70 |
| [`hxxps://meta-meluno-biz-dakaro-zupaki[.]pages[.]dev/rtyu-iopj-qewr-thjm?welcome=882839591571314&idnp=882839591571314&name_idnp=CTECH%20Technology%20Servicesappeals%2Fsubmit-appeal-form%2Freturn%2F`](https://www.virustotal.com/gui/search/https%3A%2F%2Fmeta-meluno-biz-dakaro-zupaki.pages.dev%2Frtyu-iopj-qewr-thjm%3Fwelcome%3D882839591571314%26idnp%3D882839591571314%26name_idnp%3DCTECH%2520Technology%2520Servicesappeals%252Fsubmit-appeal-form%252Freturn%252F) | url | — | openphish | — | 70 |
| [`hxxps://qualification-attainment-baee[.]s2446-8c1[.]workers[.]dev/analysis_workspace/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fqualification-attainment-baee.s2446-8c1.workers.dev%2Fanalysis_workspace%2F) | url | — | openphish | — | 70 |
| [`hxxps://www[.]roblox[.]com[.]kz/users/702643930/profile`](https://www.virustotal.com/gui/search/https%3A%2F%2Fwww.roblox.com.kz%2Fusers%2F702643930%2Fprofile) | url | — | openphish | — | 70 |
| [`hxxps://correction-review-f66c[.]s2497[.]workers[.]dev/analysis_workspace`](https://www.virustotal.com/gui/search/https%3A%2F%2Fcorrection-review-f66c.s2497.workers.dev%2Fanalysis_workspace) | url | — | openphish | — | 70 |
| [`hxxps://ads-policy-warning-dashboard[.]pages[.]dev/appeals/submit-appeal-form/return/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fads-policy-warning-dashboard.pages.dev%2Fappeals%2Fsubmit-appeal-form%2Freturn%2F) | url | — | openphish | — | 70 |
| [`hxxps://qenmero-mpt-fuzqelo-h4d9ka71[.]pages[.]dev/appeals/submit-appeal-form/return/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fqenmero-mpt-fuzqelo-h4d9ka71.pages.dev%2Fappeals%2Fsubmit-appeal-form%2Freturn%2F) | url | — | openphish | — | 70 |
| [`hxxps://approval-excellence-ab15[.]s2450-690[.]workers[.]dev/analysis_workspace/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fapproval-excellence-ab15.s2450-690.workers.dev%2Fanalysis_workspace%2F) | url | — | openphish | — | 70 |
| [`hxxps://selliue-3ae-12[.]odakeegan74330j2[.]workers[.]dev/facebook[.]com-1024553743?hl=en`](https://www.virustotal.com/gui/search/https%3A%2F%2Fselliue-3ae-12.odakeegan74330j2.workers.dev%2Ffacebook.com-1024553743%3Fhl%3Den) | url | — | openphish | — | 70 |
| [`hxxps://1amk1amna[.]pages[.]dev/`](https://www.virustotal.com/gui/search/https%3A%2F%2F1amk1amna.pages.dev%2F) | url | — | openphish | — | 70 |
| [`hxxps://selliue-3ae-6[.]odakeegan74330j2[.]workers[.]dev/facebook[.]com-1024553743?hl=en`](https://www.virustotal.com/gui/search/https%3A%2F%2Fselliue-3ae-6.odakeegan74330j2.workers.dev%2Ffacebook.com-1024553743%3Fhl%3Den) | url | — | openphish | — | 70 |
| [`hxxps://toolkit-collection-bec5[.]3512064[.]workers[.]dev/Advertising_Appeal_Atlas/`](https://www.virustotal.com/gui/search/https%3A%2F%2Ftoolkit-collection-bec5.3512064.workers.dev%2FAdvertising_Appeal_Atlas%2F) | url | — | openphish | — | 70 |
| [`hxxps://xenluro-mpt-qunzari-r5x7ka63[.]pages[.]dev/appeals/submit-appeal-form/return/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fxenluro-mpt-qunzari-r5x7ka63.pages.dev%2Fappeals%2Fsubmit-appeal-form%2Freturn%2F) | url | — | openphish | — | 70 |
| [`hxxps://fog-computing[.]pages[.]dev/appeals/submit-appeal-form/return/`](https://www.virustotal.com/gui/search/https%3A%2F%2Ffog-computing.pages.dev%2Fappeals%2Fsubmit-appeal-form%2Freturn%2F) | url | — | openphish | — | 70 |
| [`hxxps://melrox-sinter-biz-darvik-gelvon-sp7ct12[.]pages[.]dev/appeals/submit-appeal-form/return/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fmelrox-sinter-biz-darvik-gelvon-sp7ct12.pages.dev%2Fappeals%2Fsubmit-appeal-form%2Freturn%2F) | url | — | openphish | — | 70 |
| [`hxxps://widgets-media-c3ac[.]s2868[.]workers[.]dev/Honest_Review_Guide/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fwidgets-media-c3ac.s2868.workers.dev%2FHonest_Review_Guide%2F) | url | — | openphish | — | 70 |
| [`hxxps://qualification-criterion-64c4[.]s2446-8c1[.]workers[.]dev/analysis_workspace/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fqualification-criterion-64c4.s2446-8c1.workers.dev%2Fanalysis_workspace%2F) | url | — | openphish | — | 70 |
| [`hxxps://qualification-prestige-45e2[.]s2447[.]workers[.]dev/analysis_workspace/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fqualification-prestige-45e2.s2447.workers.dev%2Fanalysis_workspace%2F) | url | — | openphish | — | 70 |
| [`hxxps://meta-element-4yw[.]pages[.]dev/appeals/submit-appeal-form/return/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fmeta-element-4yw.pages.dev%2Fappeals%2Fsubmit-appeal-form%2Freturn%2F) | url | — | openphish | — | 70 |
| [`hxxps://substantiating-accuracy-7513[.]s2472-4ac[.]workers[.]dev/Reconcile_Resource_Allocations/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fsubstantiating-accuracy-7513.s2472-4ac.workers.dev%2FReconcile_Resource_Allocations%2F) | url | — | openphish | — | 70 |
| [`hxxps://substantiating-accuracy-7513[.]s2472-4ac[.]workers[.]dev/analysis_workspace/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fsubstantiating-accuracy-7513.s2472-4ac.workers.dev%2Fanalysis_workspace%2F) | url | — | openphish | — | 70 |
| [`hxxps://ba7yxx-j9vfma-gdj-erc-ixpp[.]pages[.]dev/appeals/submit-appeal-form/return/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fba7yxx-j9vfma-gdj-erc-ixpp.pages.dev%2Fappeals%2Fsubmit-appeal-form%2Freturn%2F) | url | — | openphish | — | 70 |
| [`hxxps://qualification-merit-343b[.]s2447[.]workers[.]dev/analysis_workspace/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fqualification-merit-343b.s2447.workers.dev%2Fanalysis_workspace%2F) | url | — | openphish | — | 70 |
---

<sub>Generated by [threat-intel-pipeline](https://github.com/Enendugodwin/Threat-Intelligence-Platform) · Sources: URLhaus, Feodo Tracker, ThreatFox, Tor Project, AlienVault OTX · Indicators are defanged for safe display · Outputs: `dist/stix/bundle.json`, `dist/sigma/`, `dist/suricata/ti.rules`, `dist/iocs.csv`, `dist/tor/tor_nodes.txt` (published as the workflow artifact `threat-intel-output`).</sub>
