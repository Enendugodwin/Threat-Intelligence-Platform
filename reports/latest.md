# Threat Intel Pulse — 2026-12-25

**Window:** last 7 days · **Generated:** 2026-12-25T06:34:14Z UTC

| Metric | Value |
| --- | --- |
| Indicators tracked | 71220 |
| New in window | 14277 |
| Malware families (annotated) | 20 |
| ATT&CK techniques (heuristic) | 23 |

## Feed health

| Feed | Indicators this run | Status |
| --- | --- | --- |
| feodo | 5 | ok |
| openphish | 300 | ok |
| circl | 314 | ok |
| tor | 10664 | ok |
| blocklist_de | 3000 | ok |
| binarydefense | 2000 | ok |
| greensnow | 2000 | ok |
| phishing_army | 3000 | ok |
| et_compromised | 1000 | ok |
| urlhaus_filter | 5000 | ok |
| tweetfeed | 2538 | ok |

## Indicators by type

| Type | Total | New |
| --- | --- | --- |
| ipv4 | 45859 | 8066 |
| url | 13011 | 4576 |
| domain | 7326 | 1191 |
| ipv6 | 3842 | 118 |
| sha256 | 958 | 262 |
| md5 | 224 | 64 |

## Tor relay / exit nodes

| Metric | Value |
| --- | --- |
| Nodes tracked | 13605 |
| Exit nodes | 2791 |
| Other relays | 10814 |
| New in window | 784 |

Sample (20 of 13605, source: Tor Project Onionoo):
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
| ClickFix | 213 | 155 | — |
| ValleyRAT | 96 | 30 | — |
| Magecart | 91 | 0 | — |
| cryptoscam | 47 | 8 | — |
| Vidar | 37 | 0 | T1555, T1071.001, T1567 |
| Kimsuky | 36 | 2 | — |
| AiTM | 33 | 33 | — |
| AsyncRAT | 15 | 0 | T1566.001, T1547.001, T1056.001, T1113, T1071.001 |
| infostealer | 13 | 8 | — |
| DPRK | 9 | 0 | — |
| Mirai | 6 | 0 | T1498, T1071.001 |
| PHP2Shell | 4 | 0 | — |
| QakBot | 4 | 0 | T1566.001, T1204.002, T1055, T1071.001, T1105, T1027, T1041 |
| CobaltStrike | 3 | 0 | — |
| GuLoader | 2 | 0 | T1027, T1059.005, T1055, T1105 |
| Unknown malware | 2 | 0 | — |
| VShell | 2 | 0 | — |
| Bashlite | 1 | 0 | — |
| Cobalt Strike | 1 | 0 | T1071.001, T1573, T1055, T1059.001, T1105, T1090 |
| Emotet | 1 | 0 | T1566.001, T1204.002, T1059.005, T1547.001, T1071.001, T1105, T1027 |

## ATT&CK coverage (heuristic)

| Technique | Name | Tactics | Indicators |
| --- | --- | --- | --- |
| T1566 | Phishing | initial-access | 15368 |
| T1566.002 | Spearphishing Link | initial-access | 15368 |
| T1071.001 | Web Protocols | command-and-control | 54789 |
| T1573 | Encrypted Channel | command-and-control | 5794 |
| T1555 | Credentials from Password Stores | credential-access | 213 |
| T1567 | Exfiltration Over Web Service | exfiltration | 213 |
| T1552.001 | Credentials In Files | credential-access | 210 |
| T1056.001 | Keylogging | collection, credential-access | 153 |
| T1486 | Data Encrypted for Impact | impact | 31 |
| T1490 | Inhibit System Recovery | impact | 31 |
| T1562.001 | Disable or Modify Tools | defense-evasion | 31 |
| T1566.001 | Spearphishing Attachment | initial-access | 21 |
| T1547.001 | Registry Run Keys / Startup Folder | persistence, privilege-escalation | 16 |
| T1113 | Screen Capture | collection | 15 |
| T1105 | Ingress Tool Transfer | command-and-control | 10 |
| T1055 | Process Injection | defense-evasion, privilege-escalation | 9 |
| T1027 | Obfuscated Files or Information | defense-evasion | 8 |
| T1204.002 | Malicious File | execution | 8 |
| T1498 | Network Denial of Service | impact | 8 |
| T1041 | Exfiltration Over C2 Channel | exfiltration | 5 |
| T1059.005 | Visual Basic | execution | 3 |
| T1090 | Proxy | command-and-control | 2 |
| T1059.001 | PowerShell | execution | 1 |

## Notable new indicators

| Indicator (defanged) | Type | Family | Sources | First seen | Confidence |
| --- | --- | --- | --- | --- | --- |
| [`hxxps://hawaiiprize[.]com/akpbel/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fhawaiiprize.com%2Fakpbel%2F) | url | — | openphish, tweetfeed | 2026-12-19T20:13:31Z | 70 |
| [`hxxp://endearing-lebkuchen-4bb0b4[.]netlify[.]app/`](https://www.virustotal.com/gui/search/http%3A%2F%2Fendearing-lebkuchen-4bb0b4.netlify.app%2F) | url | — | openphish | — | 70 |
| [`hxxps://www[.]customhousebaptist[.]org[.]uk/sbb/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fwww.customhousebaptist.org.uk%2Fsbb%2F) | url | — | openphish | — | 70 |
| [`hxxps://www[.]customhousebaptist[.]org[.]uk/swiss-pass-sbb/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fwww.customhousebaptist.org.uk%2Fswiss-pass-sbb%2F) | url | — | openphish | — | 70 |
| [`hxxps://www[.]lovenewham[.]org[.]uk/ppppppppeuoeueuoouieoui[.]html`](https://www.virustotal.com/gui/search/https%3A%2F%2Fwww.lovenewham.org.uk%2Fppppppppeuoeueuoouieoui.html) | url | — | openphish | — | 70 |
| [`hxxps://www[.]joyfulkids[.]org[.]uk/ppppppueueuoueoiiuoeuoioui[.]html`](https://www.virustotal.com/gui/search/https%3A%2F%2Fwww.joyfulkids.org.uk%2Fppppppueueuoueoiiuoeuoioui.html) | url | — | openphish | — | 70 |
| [`hxxps://fx6305[.]craftum[.]io/`](https://www.virustotal.com/gui/search/https%3A%2F%2Ffx6305.craftum.io%2F) | url | — | openphish | — | 70 |
| [`hxxps://site-c41d7hcfh[.]godaddysites[.]com/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fsite-c41d7hcfh.godaddysites.com%2F) | url | — | openphish | — | 70 |
| [`hxxp://linktr[.]ee/Spectrum[.]user`](https://www.virustotal.com/gui/search/http%3A%2F%2Flinktr.ee%2FSpectrum.user) | url | — | openphish | — | 70 |
| [`hxxps://spectrum-net-c1893e[.]webflow[.]io/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fspectrum-net-c1893e.webflow.io%2F) | url | — | openphish | — | 70 |
| [`hxxps://facebooklende[.]blogspot[.]com/`](https://www.virustotal.com/gui/search/https%3A%2F%2Ffacebooklende.blogspot.com%2F) | url | — | openphish | — | 70 |
| [`hxxp://splendorous-moonbeam-0c78a9[.]netlify[.]app/`](https://www.virustotal.com/gui/search/http%3A%2F%2Fsplendorous-moonbeam-0c78a9.netlify.app%2F) | url | — | openphish | — | 70 |
| [`hxxp://pletform-suites[.]pages[.]dev/appeals/submit-appeal-form/return`](https://www.virustotal.com/gui/search/http%3A%2F%2Fpletform-suites.pages.dev%2Fappeals%2Fsubmit-appeal-form%2Freturn) | url | — | openphish | — | 70 |
| [`hxxps://infoshopee28[.]blogspot[.]com/`](https://www.virustotal.com/gui/search/https%3A%2F%2Finfoshopee28.blogspot.com%2F) | url | — | openphish | — | 70 |
| [`hxxp://joyful-zabaione-afb4a0[.]netlify[.]app/`](https://www.virustotal.com/gui/search/http%3A%2F%2Fjoyful-zabaione-afb4a0.netlify.app%2F) | url | — | openphish | — | 70 |
| [`hxxps://loginmetamasklogin[.]gitbook[.]io/`](https://www.virustotal.com/gui/search/https%3A%2F%2Floginmetamasklogin.gitbook.io%2F) | url | — | openphish | — | 70 |
| [`hxxp://rtshome[.]com/`](https://www.virustotal.com/gui/search/http%3A%2F%2Frtshome.com%2F) | url | — | openphish | — | 70 |
| [`hxxp://ads45[.]business-partner-center[.]com/`](https://www.virustotal.com/gui/search/http%3A%2F%2Fads45.business-partner-center.com%2F) | url | — | openphish | — | 70 |
| [`hxxp://store[.]steampoweredq[.]com/`](https://www.virustotal.com/gui/search/http%3A%2F%2Fstore.steampoweredq.com%2F) | url | — | openphish | — | 70 |
| [`hxxp://admirable-jelly-4f6704[.]netlify[.]app/`](https://www.virustotal.com/gui/search/http%3A%2F%2Fadmirable-jelly-4f6704.netlify.app%2F) | url | — | openphish | — | 70 |
| [`hxxps://f005[.]backblazeb2[.]com/file/ruhggg/SignintoXfinity[.]html`](https://www.virustotal.com/gui/search/https%3A%2F%2Ff005.backblazeb2.com%2Ffile%2Fruhggg%2FSignintoXfinity.html) | url | — | openphish | — | 70 |
| [`hxxp://id40[.]business-partner-center[.]com/`](https://www.virustotal.com/gui/search/http%3A%2F%2Fid40.business-partner-center.com%2F) | url | — | openphish | — | 70 |
| [`hxxp://multi-sync[.]pages[.]dev/`](https://www.virustotal.com/gui/search/http%3A%2F%2Fmulti-sync.pages.dev%2F) | url | — | openphish | — | 70 |
| [`hxxps://sharemyhtml[.]com/p/XqBemaM2Yn?eta=oren@410e2593127a3f32db9d684796de3e35f15e[.]net`](https://www.virustotal.com/gui/search/https%3A%2F%2Fsharemyhtml.com%2Fp%2FXqBemaM2Yn%3Feta%3Doren%40410e2593127a3f32db9d684796de3e35f15e.net) | url | — | openphish | — | 70 |
| [`hxxps://63183839-cpxtwnpqug-71061686-279979893[.]pages[.]dev/`](https://www.virustotal.com/gui/search/https%3A%2F%2F63183839-cpxtwnpqug-71061686-279979893.pages.dev%2F) | url | — | openphish | — | 70 |
---

<sub>Generated by [threat-intel-pipeline](https://github.com/Enendugodwin/Threat-Intelligence-Platform) · Sources: URLhaus, Feodo Tracker, ThreatFox, Tor Project, AlienVault OTX · Indicators are defanged for safe display · Outputs: `dist/stix/bundle.json`, `dist/sigma/`, `dist/suricata/ti.rules`, `dist/iocs.csv`, `dist/tor/tor_nodes.txt` (published as the workflow artifact `threat-intel-output`).</sub>
