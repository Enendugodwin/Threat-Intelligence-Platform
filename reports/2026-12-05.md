# Threat Intel Pulse — 2026-12-05

**Window:** last 7 days · **Generated:** 2026-12-05T20:43:34Z UTC

| Metric | Value |
| --- | --- |
| Indicators tracked | 68963 |
| New in window | 13164 |
| Malware families (annotated) | 20 |
| ATT&CK techniques (heuristic) | 23 |

## Feed health

| Feed | Indicators this run | Status |
| --- | --- | --- |
| feodo | 5 | ok |
| openphish | 300 | ok |
| circl | 314 | ok |
| tor | 10650 | ok |
| blocklist_de | 3000 | ok |
| binarydefense | 511 | ok |
| greensnow | 1825 | ok |
| phishing_army | 3000 | ok |
| et_compromised | 630 | ok |
| urlhaus_filter | 5000 | ok |
| tweetfeed | 2404 | ok |

## Indicators by type

| Type | Total | New |
| --- | --- | --- |
| ipv4 | 43990 | 7392 |
| url | 13009 | 3985 |
| domain | 7148 | 1323 |
| ipv6 | 3754 | 164 |
| sha256 | 875 | 260 |
| md5 | 187 | 40 |

## Tor relay / exit nodes

| Metric | Value |
| --- | --- |
| Nodes tracked | 13109 |
| Exit nodes | 2517 |
| Other relays | 10592 |
| New in window | 936 |

Sample (20 of 13109, source: Tor Project Onionoo):
- `1[.]161[.]139[.]48`
- `1[.]248[.]96[.]163`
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
| T1566 | Phishing | initial-access | 16787 |
| T1566.002 | Spearphishing Link | initial-access | 16787 |
| T1071.001 | Web Protocols | command-and-control | 51141 |
| T1573 | Encrypted Channel | command-and-control | 5675 |
| T1555 | Credentials from Password Stores | credential-access | 186 |
| T1567 | Exfiltration Over Web Service | exfiltration | 186 |
| T1552.001 | Credentials In Files | credential-access | 126 |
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
| [`hxxp://freeloginxfinity[.]weebly[.]com/`](https://www.virustotal.com/gui/search/http%3A%2F%2Ffreeloginxfinity.weebly.com%2F) | url | — | openphish | — | 70 |
| [`hxxp://soravitgranville[.]com/Public/kindeditor-415/attached/file/20250605/20250605201824_64222[.]html`](https://www.virustotal.com/gui/search/http%3A%2F%2Fsoravitgranville.com%2FPublic%2Fkindeditor-415%2Fattached%2Ffile%2F20250605%2F20250605201824_64222.html) | url | — | openphish | — | 70 |
| [`hxxps://learn-ttrzzor--sso[.]gitbook[.]io/`](https://www.virustotal.com/gui/search/https%3A%2F%2Flearn-ttrzzor--sso.gitbook.io%2F) | url | — | openphish | — | 70 |
| [`hxxps://asteriod-v7[.]github[.]io/Spotify-Clone/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fasteriod-v7.github.io%2FSpotify-Clone%2F) | url | — | openphish | — | 70 |
| [`hxxps://reverification-registry-3be9[.]s2467-05b[.]workers[.]dev/analysis_workspace/`](https://www.virustotal.com/gui/search/https%3A%2F%2Freverification-registry-3be9.s2467-05b.workers.dev%2Fanalysis_workspace%2F) | url | — | openphish | — | 70 |
| [`hxxps://reverification-traceability-7be4[.]s2467-05b[.]workers[.]dev/analysis_workspace/`](https://www.virustotal.com/gui/search/https%3A%2F%2Freverification-traceability-7be4.s2467-05b.workers.dev%2Fanalysis_workspace%2F) | url | — | openphish | — | 70 |
| [`hxxps://reverification-framework-8846[.]s2466[.]workers[.]dev/analysis_workspace/`](https://www.virustotal.com/gui/search/https%3A%2F%2Freverification-framework-8846.s2466.workers.dev%2Fanalysis_workspace%2F) | url | — | openphish | — | 70 |
| [`hxxps://reverification-focus-3fa0[.]s2466[.]workers[.]dev/analysis_workspace/`](https://www.virustotal.com/gui/search/https%3A%2F%2Freverification-focus-3fa0.s2466.workers.dev%2Fanalysis_workspace%2F) | url | — | openphish | — | 70 |
| [`hxxps://ads-6mgu[.]vercel[.]app/verify[.]html`](https://www.virustotal.com/gui/search/https%3A%2F%2Fads-6mgu.vercel.app%2Fverify.html) | url | — | openphish | — | 70 |
| [`hxxps://aqeel5577[.]github[.]io/amazon-project/`](https://www.virustotal.com/gui/search/https%3A%2F%2Faqeel5577.github.io%2Famazon-project%2F) | url | — | openphish | — | 70 |
| [`hxxps://certifying-capability-4a3f[.]s2470-9b6[.]workers[.]dev/analysis_workspace/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fcertifying-capability-4a3f.s2470-9b6.workers.dev%2Fanalysis_workspace%2F) | url | — | openphish | — | 70 |
| [`hxxps://reverification-confidence-49fa[.]s2469-d81[.]workers[.]dev/analysis_workspace/`](https://www.virustotal.com/gui/search/https%3A%2F%2Freverification-confidence-49fa.s2469-d81.workers.dev%2Fanalysis_workspace%2F) | url | — | openphish | — | 70 |
| [`hxxps://reverification-credentials-1f9b[.]s2467-05b[.]workers[.]dev/analysis_workspace/`](https://www.virustotal.com/gui/search/https%3A%2F%2Freverification-credentials-1f9b.s2467-05b.workers.dev%2Fanalysis_workspace%2F) | url | — | openphish | — | 70 |
| [`hxxps://aquamarine-starlight-1564bd[.]netlify[.]app/`](https://www.virustotal.com/gui/search/https%3A%2F%2Faquamarine-starlight-1564bd.netlify.app%2F) | url | — | openphish | — | 70 |
| [`hxxps://www[.]roblox[.]com[.]et/users/1302653936/profile/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fwww.roblox.com.et%2Fusers%2F1302653936%2Fprofile%2F) | url | — | openphish | — | 70 |
| [`hxxps://blackmagalu[.]netlify[.]app/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fblackmagalu.netlify.app%2F) | url | — | openphish | — | 70 |
| [`hxxps://rbx[.]tg/Ppvf-Jkx`](https://www.virustotal.com/gui/search/https%3A%2F%2Frbx.tg%2FPpvf-Jkx) | url | — | openphish | — | 70 |
| [`hxxps://www[.]roblox[.]com[.]et/games/16732694052/Fisch-HORSEMAN?privateServerLinkCode=22875733661963450060766549538873`](https://www.virustotal.com/gui/search/https%3A%2F%2Fwww.roblox.com.et%2Fgames%2F16732694052%2FFisch-HORSEMAN%3FprivateServerLinkCode%3D22875733661963450060766549538873) | url | — | openphish | — | 70 |
| [`hxxp://www[.]xfiikj87[.]weebly[.]com/`](https://www.virustotal.com/gui/search/http%3A%2F%2Fwww.xfiikj87.weebly.com%2F) | url | — | openphish | — | 70 |
| [`hxxp://xfinitydesktoplogin[.]weebly[.]com/`](https://www.virustotal.com/gui/search/http%3A%2F%2Fxfinitydesktoplogin.weebly.com%2F) | url | — | openphish | — | 70 |
| [`hxxp://support-treezorsuite-en-cdn[.]typedream[.]app/`](https://www.virustotal.com/gui/search/http%3A%2F%2Fsupport-treezorsuite-en-cdn.typedream.app%2F) | url | — | openphish | — | 70 |
| [`hxxps://roblox[.]com[.]sy/games/14153443454/Meet-a-neko?privateServerLinkCode=85099278063413671251135119441329`](https://www.virustotal.com/gui/search/https%3A%2F%2Froblox.com.sy%2Fgames%2F14153443454%2FMeet-a-neko%3FprivateServerLinkCode%3D85099278063413671251135119441329) | url | — | openphish | — | 70 |
| [`hxxp://shopeeapp[.]vercel[.]app/`](https://www.virustotal.com/gui/search/http%3A%2F%2Fshopeeapp.vercel.app%2F) | url | — | openphish | — | 70 |
---

<sub>Generated by [threat-intel-pipeline](https://github.com/Enendugodwin/Threat-Intelligence-Platform) · Sources: URLhaus, Feodo Tracker, ThreatFox, Tor Project, AlienVault OTX · Indicators are defanged for safe display · Outputs: `dist/stix/bundle.json`, `dist/sigma/`, `dist/suricata/ti.rules`, `dist/iocs.csv`, `dist/tor/tor_nodes.txt` (published as the workflow artifact `threat-intel-output`).</sub>
