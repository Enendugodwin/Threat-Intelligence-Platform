# Threat Intel Pulse — 2026-12-30

**Window:** last 7 days · **Generated:** 2026-12-30T23:35:49Z UTC

| Metric | Value |
| --- | --- |
| Indicators tracked | 69557 |
| New in window | 12851 |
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
| greensnow | 1999 | ok |
| phishing_army | 3000 | ok |
| et_compromised | 1000 | ok |
| urlhaus_filter | 5000 | ok |
| tweetfeed | 2422 | ok |

## Indicators by type

| Type | Total | New |
| --- | --- | --- |
| ipv4 | 45411 | 7925 |
| url | 11962 | 3422 |
| domain | 7188 | 1128 |
| ipv6 | 3858 | 162 |
| sha256 | 923 | 178 |
| md5 | 215 | 36 |

## Tor relay / exit nodes

| Metric | Value |
| --- | --- |
| Nodes tracked | 13509 |
| Exit nodes | 2805 |
| Other relays | 10704 |
| New in window | 830 |

Sample (20 of 13509, source: Tor Project Onionoo):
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
| ClickFix | 250 | 52 | — |
| ValleyRAT | 96 | 5 | — |
| Magecart | 87 | 0 | — |
| Kimsuky | 36 | 2 | — |
| AiTM | 33 | 0 | — |
| cryptoscam | 18 | 0 | — |
| AsyncRAT | 15 | 0 | T1566.001, T1547.001, T1056.001, T1113, T1071.001 |
| infostealer | 13 | 0 | — |
| DPRK | 9 | 0 | — |
| Mirai | 6 | 0 | T1498, T1071.001 |
| PHP2Shell | 4 | 0 | — |
| QakBot | 4 | 0 | T1566.001, T1204.002, T1055, T1071.001, T1105, T1027, T1041 |
| CobaltStrike | 3 | 0 | — |
| VShell | 2 | 0 | — |
| Bashlite | 1 | 0 | — |
| Cobalt Strike | 1 | 0 | T1071.001, T1573, T1055, T1059.001, T1105, T1090 |
| Emotet | 1 | 0 | T1566.001, T1204.002, T1059.005, T1547.001, T1071.001, T1105, T1027 |
| Sliver | 1 | 0 | T1071.001, T1573, T1090, T1055 |
| Unknown malware | 1 | 0 | — |
| Xworm | 1 | 0 | — |

## ATT&CK coverage (heuristic)

| Technique | Name | Tactics | Indicators |
| --- | --- | --- | --- |
| T1566 | Phishing | initial-access | 13979 |
| T1566.002 | Spearphishing Link | initial-access | 13979 |
| T1071.001 | Web Protocols | command-and-control | 54568 |
| T1573 | Encrypted Channel | command-and-control | 5221 |
| T1056.001 | Keylogging | collection, credential-access | 178 |
| T1552.001 | Credentials In Files | credential-access | 170 |
| T1555 | Credentials from Password Stores | credential-access | 170 |
| T1567 | Exfiltration Over Web Service | exfiltration | 170 |
| T1486 | Data Encrypted for Impact | impact | 29 |
| T1490 | Inhibit System Recovery | impact | 29 |
| T1562.001 | Disable or Modify Tools | defense-evasion | 29 |
| T1566.001 | Spearphishing Attachment | initial-access | 21 |
| T1547.001 | Registry Run Keys / Startup Folder | persistence, privilege-escalation | 16 |
| T1113 | Screen Capture | collection | 15 |
| T1105 | Ingress Tool Transfer | command-and-control | 8 |
| T1498 | Network Denial of Service | impact | 8 |
| T1055 | Process Injection | defense-evasion, privilege-escalation | 7 |
| T1027 | Obfuscated Files or Information | defense-evasion | 6 |
| T1204.002 | Malicious File | execution | 6 |
| T1041 | Exfiltration Over C2 Channel | exfiltration | 5 |
| T1090 | Proxy | command-and-control | 2 |
| T1059.001 | PowerShell | execution | 1 |
| T1059.005 | Visual Basic | execution | 1 |

## Notable new indicators

| Indicator (defanged) | Type | Family | Sources | First seen | Confidence |
| --- | --- | --- | --- | --- | --- |
| [`hxxps://onixone[.]com[.]co/UPDATE/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fonixone.com.co%2FUPDATE%2F) | url | — | openphish, tweetfeed | 2026-12-29T04:00:48Z | 70 |
| [`hxxps://misty-tweak-646487[.]framer[.]app/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fmisty-tweak-646487.framer.app%2F) | url | — | openphish | — | 70 |
| [`hxxp://reproduction-proportion-0dfb[.]s2485176[.]workers[.]dev/`](https://www.virustotal.com/gui/search/http%3A%2F%2Freproduction-proportion-0dfb.s2485176.workers.dev%2F) | url | — | openphish | — | 70 |
| [`hxxps://kucuoimlogxn[.]gitbook[.]io/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fkucuoimlogxn.gitbook.io%2F) | url | — | openphish | — | 70 |
| [`hxxp://checkpoins-8[.]masonlailad1z419ocd1[.]workers[.]dev/`](https://www.virustotal.com/gui/search/http%3A%2F%2Fcheckpoins-8.masonlailad1z419ocd1.workers.dev%2F) | url | — | openphish | — | 70 |
| [`hxxps://mkskm-ledger-pro[.]pages[.]dev/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fmkskm-ledger-pro.pages.dev%2F) | url | — | openphish | — | 70 |
| [`hxxps://u[.]to/roblox-com-users-45122223-profile-ynsuig/wQjkIg`](https://www.virustotal.com/gui/search/https%3A%2F%2Fu.to%2Froblox-com-users-45122223-profile-ynsuig%2FwQjkIg) | url | — | openphish | — | 70 |
| [`hxxps://cc-binance[.]hl[.]cn/zh-cn/cn/site/download[.]html`](https://www.virustotal.com/gui/search/https%3A%2F%2Fcc-binance.hl.cn%2Fzh-cn%2Fcn%2Fsite%2Fdownload.html) | url | — | openphish | — | 70 |
| [`hxxps://roblox[.]mw/NewLogin8603`](https://www.virustotal.com/gui/search/https%3A%2F%2Froblox.mw%2FNewLogin8603) | url | — | openphish | — | 70 |
| [`hxxps://www[.]nbogtrt[.]freehosting[.]dev/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fwww.nbogtrt.freehosting.dev%2F) | url | — | openphish | — | 70 |
| [`hxxps://wordpress-5rnp[.]frb[.]io/sant/auth/index[.]php`](https://www.virustotal.com/gui/search/https%3A%2F%2Fwordpress-5rnp.frb.io%2Fsant%2Fauth%2Findex.php) | url | — | openphish | — | 70 |
| [`hxxps://e[.]vg/lNTGrEWcm`](https://www.virustotal.com/gui/search/https%3A%2F%2Fe.vg%2FlNTGrEWcm) | url | — | openphish | — | 70 |
| [`hxxps://www[.]roblox[.]com[.]ss/games/130998040525296/Very-weird-game-UPDATE?privateServerLinkCode=44971076919986586143681178530162#!/game-instances`](https://www.virustotal.com/gui/search/https%3A%2F%2Fwww.roblox.com.ss%2Fgames%2F130998040525296%2FVery-weird-game-UPDATE%3FprivateServerLinkCode%3D44971076919986586143681178530162%23%21%2Fgame-instances) | url | — | openphish | — | 70 |
| [`hxxps://www[.]roblox[.]com[.]ss/games/18439170565/Roblox-Untitled-Sword-Fights?privateServerLinkCode=44971076919986586143681178530162`](https://www.virustotal.com/gui/search/https%3A%2F%2Fwww.roblox.com.ss%2Fgames%2F18439170565%2FRoblox-Untitled-Sword-Fights%3FprivateServerLinkCode%3D44971076919986586143681178530162) | url | — | openphish | — | 70 |
| [`hxxps://u[.]gy/Sreogk`](https://www.virustotal.com/gui/search/https%3A%2F%2Fu.gy%2FSreogk) | url | — | openphish | — | 70 |
| [`hxxps://buzia[.]app/buzon/wps[.]portal`](https://www.virustotal.com/gui/search/https%3A%2F%2Fbuzia.app%2Fbuzon%2Fwps.portal) | url | — | openphish | — | 70 |
| [`hxxps://www[.]webmail-orpin[.]vercel[.]app/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fwww.webmail-orpin.vercel.app%2F) | url | — | openphish | — | 70 |
| [`hxxps://www[.]roblox[.]ly/games/127888232241302/Anime-Pixel-Legends?privateServerLinkCode=21877825088140617590800882504389`](https://www.virustotal.com/gui/search/https%3A%2F%2Fwww.roblox.ly%2Fgames%2F127888232241302%2FAnime-Pixel-Legends%3FprivateServerLinkCode%3D21877825088140617590800882504389) | url | — | openphish | — | 70 |
| [`hxxps://kavzari-mavluko-zermdoro[.]pages[.]dev/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fkavzari-mavluko-zermdoro.pages.dev%2F) | url | — | openphish | — | 70 |
| [`hxxps://pemenangundianshopee89[.]blogspot[.]com/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fpemenangundianshopee89.blogspot.com%2F) | url | — | openphish | — | 70 |
| [`hxxps://billing[.]detail-edqa9iu8nhqa8iw9d[.]74-163-88-173[.]cpanel[.]site/signin?reff=dbf8a291fd78`](https://www.virustotal.com/gui/search/https%3A%2F%2Fbilling.detail-edqa9iu8nhqa8iw9d.74-163-88-173.cpanel.site%2Fsignin%3Freff%3Ddbf8a291fd78) | url | — | openphish | — | 70 |
| [`hxxps://billing[.]detail-edqa9iu8nhqa8iw9d[.]74-163-88-173[.]cpanel[.]site/?signin2`](https://www.virustotal.com/gui/search/https%3A%2F%2Fbilling.detail-edqa9iu8nhqa8iw9d.74-163-88-173.cpanel.site%2F%3Fsignin2) | url | — | openphish | — | 70 |
| [`hxxps://facebook-account-login-page[.]blogspot[.]com/`](https://www.virustotal.com/gui/search/https%3A%2F%2Ffacebook-account-login-page.blogspot.com%2F) | url | — | openphish | — | 70 |
| [`hxxps://kolbase[.]click/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fkolbase.click%2F) | url | — | openphish | — | 70 |
| [`hxxps://samuell334[.]github[.]io/itaulink-com/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fsamuell334.github.io%2Fitaulink-com%2F) | url | — | openphish | — | 70 |
---

<sub>Generated by [threat-intel-pipeline](https://github.com/Enendugodwin/Threat-Intelligence-Platform) · Sources: URLhaus, Feodo Tracker, ThreatFox, Tor Project, AlienVault OTX · Indicators are defanged for safe display · Outputs: `dist/stix/bundle.json`, `dist/sigma/`, `dist/suricata/ti.rules`, `dist/iocs.csv`, `dist/tor/tor_nodes.txt` (published as the workflow artifact `threat-intel-output`).</sub>
