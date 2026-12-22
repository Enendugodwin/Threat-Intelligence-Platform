# Threat Intel Pulse — 2026-12-22

**Window:** last 7 days · **Generated:** 2026-12-22T23:22:18Z UTC

| Metric | Value |
| --- | --- |
| Indicators tracked | 70452 |
| New in window | 15133 |
| Malware families (annotated) | 20 |
| ATT&CK techniques (heuristic) | 23 |

## Feed health

| Feed | Indicators this run | Status |
| --- | --- | --- |
| feodo | 5 | ok |
| openphish | 300 | ok |
| circl | 314 | ok |
| tor | 10681 | ok |
| blocklist_de | 3000 | ok |
| binarydefense | 2000 | ok |
| greensnow | 2000 | ok |
| phishing_army | 3000 | ok |
| et_compromised | 1000 | ok |
| urlhaus_filter | 5000 | ok |
| tweetfeed | 2359 | ok |

## Indicators by type

| Type | Total | New |
| --- | --- | --- |
| ipv4 | 45953 | 8773 |
| url | 12432 | 4718 |
| domain | 7041 | 1109 |
| ipv6 | 3838 | 166 |
| sha256 | 968 | 282 |
| md5 | 220 | 85 |

## Tor relay / exit nodes

| Metric | Value |
| --- | --- |
| Nodes tracked | 13582 |
| Exit nodes | 2792 |
| Other relays | 10790 |
| New in window | 902 |

Sample (20 of 13582, source: Tor Project Onionoo):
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
| ClickFix | 213 | 159 | — |
| Magecart | 91 | 15 | — |
| ValleyRAT | 91 | 26 | — |
| cryptoscam | 47 | 8 | — |
| Vidar | 37 | 0 | T1555, T1071.001, T1567 |
| Kimsuky | 34 | 0 | — |
| AiTM | 29 | 29 | — |
| AsyncRAT | 15 | 0 | T1566.001, T1547.001, T1056.001, T1113, T1071.001 |
| DPRK | 9 | 1 | — |
| Mirai | 6 | 0 | T1498, T1071.001 |
| infostealer | 5 | 0 | — |
| GuLoader | 4 | 0 | T1027, T1059.005, T1055, T1105 |
| PHP2Shell | 4 | 4 | — |
| QakBot | 4 | 0 | T1566.001, T1204.002, T1055, T1071.001, T1105, T1027, T1041 |
| Sliver | 4 | 0 | T1071.001, T1573, T1090, T1055 |
| CobaltStrike | 3 | 0 | — |
| Cobalt Strike | 2 | 0 | T1071.001, T1573, T1055, T1059.001, T1105, T1090 |
| Unknown malware | 2 | 0 | — |
| VShell | 2 | 0 | — |
| Bashlite | 1 | 0 | — |

## ATT&CK coverage (heuristic)

| Technique | Name | Tactics | Indicators |
| --- | --- | --- | --- |
| T1566 | Phishing | initial-access | 15012 |
| T1566.002 | Spearphishing Link | initial-access | 15012 |
| T1071.001 | Web Protocols | command-and-control | 54372 |
| T1573 | Encrypted Channel | command-and-control | 6120 |
| T1555 | Credentials from Password Stores | credential-access | 195 |
| T1567 | Exfiltration Over Web Service | exfiltration | 195 |
| T1552.001 | Credentials In Files | credential-access | 192 |
| T1056.001 | Keylogging | collection, credential-access | 142 |
| T1486 | Data Encrypted for Impact | impact | 27 |
| T1490 | Inhibit System Recovery | impact | 27 |
| T1562.001 | Disable or Modify Tools | defense-evasion | 27 |
| T1566.001 | Spearphishing Attachment | initial-access | 21 |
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
| [`hxxp://sp5ct12-lurvako-biz-528[.]pages[.]dev/`](https://www.virustotal.com/gui/search/http%3A%2F%2Fsp5ct12-lurvako-biz-528.pages.dev%2F) | url | — | openphish | — | 70 |
| [`hxxp://04x5w-808-kwnz-qgolu-10-10-2026-hh[.]pages[.]dev/`](https://www.virustotal.com/gui/search/http%3A%2F%2F04x5w-808-kwnz-qgolu-10-10-2026-hh.pages.dev%2F) | url | — | openphish | — | 70 |
| [`hxxps://www[.]roblox[.]com[.]ss/users/2659386004/profile`](https://www.virustotal.com/gui/search/https%3A%2F%2Fwww.roblox.com.ss%2Fusers%2F2659386004%2Fprofile) | url | — | openphish | — | 70 |
| [`hxxp://mavluko-zervani-dazkori-cu[.]pages[.]dev/`](https://www.virustotal.com/gui/search/http%3A%2F%2Fmavluko-zervani-dazkori-cu.pages.dev%2F) | url | — | openphish | — | 70 |
| [`hxxp://odontoprev[.]weebly[.]com/`](https://www.virustotal.com/gui/search/http%3A%2F%2Fodontoprev.weebly.com%2F) | url | — | openphish | — | 70 |
| [`hxxps://wvvwroblox[.]com/share?code=2698545e0694bd649efc46286dda0c40&type=Server`](https://www.virustotal.com/gui/search/https%3A%2F%2Fwvvwroblox.com%2Fshare%3Fcode%3D2698545e0694bd649efc46286dda0c40%26type%3DServer) | url | — | openphish | — | 70 |
| [`hxxps://www[.]roblox[.]com[.]ss/games/13831863192/Neko-Infection?privateServerLinkCode=67290872946242764815068724158716`](https://www.virustotal.com/gui/search/https%3A%2F%2Fwww.roblox.com.ss%2Fgames%2F13831863192%2FNeko-Infection%3FprivateServerLinkCode%3D67290872946242764815068724158716) | url | — | openphish | — | 70 |
| [`hxxps://u[.]gy/tbQI5w`](https://www.virustotal.com/gui/search/https%3A%2F%2Fu.gy%2FtbQI5w) | url | — | openphish | — | 70 |
| [`hxxps://img05[.]t9[.]workers[.]dev/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fimg05.t9.workers.dev%2F) | url | — | openphish | — | 70 |
| [`hxxps://www[.]age[.]citi0662[.]cc/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fwww.age.citi0662.cc%2F) | url | — | openphish | — | 70 |
| [`hxxp://g4j0k-mjc-tk6j-ewfl0-12-10-2026-hh[.]pages[.]dev/`](https://www.virustotal.com/gui/search/http%3A%2F%2Fg4j0k-mjc-tk6j-ewfl0-12-10-2026-hh.pages.dev%2F) | url | — | openphish | — | 70 |
| [`hxxp://kervlori-mavzuko-cu12[.]pages[.]dev/`](https://www.virustotal.com/gui/search/http%3A%2F%2Fkervlori-mavzuko-cu12.pages.dev%2F) | url | — | openphish | — | 70 |
| [`hxxps://discord[.]hcap[.]wtf/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fdiscord.hcap.wtf%2F) | url | — | openphish | — | 70 |
| [`hxxps://www[.]roblox[.]com[.]ss/communities/7756355221/SsClothes#!/about`](https://www.virustotal.com/gui/search/https%3A%2F%2Fwww.roblox.com.ss%2Fcommunities%2F7756355221%2FSsClothes%23%21%2Fabout) | url | — | openphish | — | 70 |
| [`hxxps://call-ledger-20v[.]pages[.]dev/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fcall-ledger-20v.pages.dev%2F) | url | — | openphish | — | 70 |
| [`hxxps://prime-regulierung[.]myvnc[.]com/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fprime-regulierung.myvnc.com%2F) | url | — | openphish | — | 70 |
| [`hxxps://kals-chlodwigsemicubvb[.]pages[.]dev/help/contact/41422158752597appeals/submit-appeal-form/return/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fkals-chlodwigsemicubvb.pages.dev%2Fhelp%2Fcontact%2F41422158752597appeals%2Fsubmit-appeal-form%2Freturn%2F) | url | — | openphish | — | 70 |
| [`hxxps://sp12ct-vazsel-biz-kermor-fraldik[.]pages[.]dev/appeals/submit-appeal-form/return/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fsp12ct-vazsel-biz-kermor-fraldik.pages.dev%2Fappeals%2Fsubmit-appeal-form%2Freturn%2F) | url | — | openphish | — | 70 |
| [`hxxps://hakanackgz[.]github[.]io/amazon-clone/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fhakanackgz.github.io%2Famazon-clone%2F) | url | — | openphish | — | 70 |
---

<sub>Generated by [threat-intel-pipeline](https://github.com/Enendugodwin/Threat-Intelligence-Platform) · Sources: URLhaus, Feodo Tracker, ThreatFox, Tor Project, AlienVault OTX · Indicators are defanged for safe display · Outputs: `dist/stix/bundle.json`, `dist/sigma/`, `dist/suricata/ti.rules`, `dist/iocs.csv`, `dist/tor/tor_nodes.txt` (published as the workflow artifact `threat-intel-output`).</sub>
