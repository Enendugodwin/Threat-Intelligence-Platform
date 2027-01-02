# Threat Intel Pulse — 2027-01-02

**Window:** last 7 days · **Generated:** 2027-01-02T18:36:35Z UTC

| Metric | Value |
| --- | --- |
| Indicators tracked | 70958 |
| New in window | 12883 |
| Malware families (annotated) | 20 |
| ATT&CK techniques (heuristic) | 23 |

## Feed health

| Feed | Indicators this run | Status |
| --- | --- | --- |
| feodo | 5 | ok |
| openphish | 236 | ok |
| circl | 314 | ok |
| tor | 10748 | ok |
| blocklist_de | 3000 | ok |
| binarydefense | 383 | ok |
| greensnow | 1979 | ok |
| phishing_army | 3000 | ok |
| et_compromised | 1000 | ok |
| urlhaus_filter | 5000 | ok |
| tweetfeed | 1980 | ok |

## Indicators by type

| Type | Total | New |
| --- | --- | --- |
| ipv4 | 46505 | 8235 |
| url | 12264 | 3206 |
| domain | 7137 | 982 |
| ipv6 | 3902 | 190 |
| sha256 | 889 | 195 |
| md5 | 261 | 75 |

## Tor relay / exit nodes

| Metric | Value |
| --- | --- |
| Nodes tracked | 13452 |
| Exit nodes | 2622 |
| Other relays | 10830 |
| New in window | 912 |

Sample (20 of 13452, source: Tor Project Onionoo):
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
- `100[.]8[.]53[.]36`
- `101[.]182[.]237[.]6`
- `101[.]185[.]64[.]3`
- `101[.]186[.]183[.]53`
- `101[.]55[.]125[.]10`
- `102[.]130[.]113[.]29`
- `102[.]130[.]113[.]30`
- `102[.]130[.]113[.]42`

Full list: `dist/tor/tor_nodes.txt` (in the `threat-intel-output` workflow artifact).
## Top malware families

| Family | Indicators | New | ATT&CK (heuristic) |
| --- | --- | --- | --- |
| ClickFix | 248 | 63 | — |
| ValleyRAT | 120 | 26 | — |
| Magecart | 85 | 0 | — |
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
| T1566 | Phishing | initial-access | 14363 |
| T1566.002 | Spearphishing Link | initial-access | 14363 |
| T1071.001 | Web Protocols | command-and-control | 55582 |
| T1573 | Encrypted Channel | command-and-control | 5651 |
| T1056.001 | Keylogging | collection, credential-access | 184 |
| T1552.001 | Credentials In Files | credential-access | 164 |
| T1555 | Credentials from Password Stores | credential-access | 164 |
| T1567 | Exfiltration Over Web Service | exfiltration | 164 |
| T1486 | Data Encrypted for Impact | impact | 29 |
| T1490 | Inhibit System Recovery | impact | 29 |
| T1562.001 | Disable or Modify Tools | defense-evasion | 29 |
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
| [`hxxps://aramex[.]track-ek[.]com/`](https://www.virustotal.com/gui/search/https%3A%2F%2Faramex.track-ek.com%2F) | url | — | openphish | — | 70 |
| [`hxxps://www[.]roblox[.]com[.]et/games/135402310967020/Slap-to-AI-Mimi?privateServerLinkCode=29776265187243320540779985243582`](https://www.virustotal.com/gui/search/https%3A%2F%2Fwww.roblox.com.et%2Fgames%2F135402310967020%2FSlap-to-AI-Mimi%3FprivateServerLinkCode%3D29776265187243320540779985243582) | url | — | openphish | — | 70 |
| [`hxxps://689058004836-eux0ep3-5vu5smred3g-gobrezjke[.]pages[.]dev/`](https://www.virustotal.com/gui/search/https%3A%2F%2F689058004836-eux0ep3-5vu5smred3g-gobrezjke.pages.dev%2F) | url | — | openphish | — | 70 |
| [`hxxps://www[.]roblox[.]com[.]ss/games/92738420105158/DONT-JOIN-THIS-GAME?privateServerLinkCode=55722960761532806119397310219152`](https://www.virustotal.com/gui/search/https%3A%2F%2Fwww.roblox.com.ss%2Fgames%2F92738420105158%2FDONT-JOIN-THIS-GAME%3FprivateServerLinkCode%3D55722960761532806119397310219152) | url | — | openphish | — | 70 |
| [`hxxps://u[.]gy/www-roblox-com-users-59332582505-profile`](https://www.virustotal.com/gui/search/https%3A%2F%2Fu.gy%2Fwww-roblox-com-users-59332582505-profile) | url | — | openphish | — | 70 |
| [`hxxps://exchange-pairs[.]live/routerd?routerd=419&code=1000`](https://www.virustotal.com/gui/search/https%3A%2F%2Fexchange-pairs.live%2Frouterd%3Frouterd%3D419%26code%3D1000) | url | — | openphish | — | 70 |
| [`hxxps://boa[.]mwananatz[.]co[.]tz/error[.]html`](https://www.virustotal.com/gui/search/https%3A%2F%2Fboa.mwananatz.co.tz%2Ferror.html) | url | — | openphish | — | 70 |
| [`hxxps://page-timegtbv73[.]pages[.]dev/gp/video/detail/B0HSK246CV`](https://www.virustotal.com/gui/search/https%3A%2F%2Fpage-timegtbv73.pages.dev%2Fgp%2Fvideo%2Fdetail%2FB0HSK246CV) | url | — | openphish | — | 70 |
| [`hxxps://roblox[.]com[.]ss/communities/5951972065/Robloxplays`](https://www.virustotal.com/gui/search/https%3A%2F%2Froblox.com.ss%2Fcommunities%2F5951972065%2FRobloxplays) | url | — | openphish | — | 70 |
| [`hxxps://ledgerlive-ladgerlive[.]pages[.]dev/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fledgerlive-ladgerlive.pages.dev%2F) | url | — | openphish | — | 70 |
| [`hxxps://magav1-self[.]vercel[.]app/home`](https://www.virustotal.com/gui/search/https%3A%2F%2Fmagav1-self.vercel.app%2Fhome) | url | — | openphish | — | 70 |
| [`hxxps://appsupportledger-live-logincdnus[.]vercel[.]app/ledger%20form/verify[.]html`](https://www.virustotal.com/gui/search/https%3A%2F%2Fappsupportledger-live-logincdnus.vercel.app%2Fledger%2520form%2Fverify.html) | url | — | openphish | — | 70 |
| [`hxxps://v0-trezor-suite-website[.]vercel[.]app/features`](https://www.virustotal.com/gui/search/https%3A%2F%2Fv0-trezor-suite-website.vercel.app%2Ffeatures) | url | — | openphish | — | 70 |
| [`hxxps://www[.]roblox[.]com[.]pt/NewLogin6349`](https://www.virustotal.com/gui/search/https%3A%2F%2Fwww.roblox.com.pt%2FNewLogin6349) | url | — | openphish | — | 70 |
| [`hxxps://f[.]digitalmaillane[.]com/igit/4/c44val3y16h930hs82yltjyp0kzec2yid7y54wyfsy8y1`](https://www.virustotal.com/gui/search/https%3A%2F%2Ff.digitalmaillane.com%2Figit%2F4%2Fc44val3y16h930hs82yltjyp0kzec2yid7y54wyfsy8y1) | url | — | openphish | — | 70 |
| [`hxxps://verication-casefb281826[.]vercel[.]app/careers[.]html`](https://www.virustotal.com/gui/search/https%3A%2F%2Fverication-casefb281826.vercel.app%2Fcareers.html) | url | — | openphish | — | 70 |
| [`hxxps://sp30ct-qevul-biz-marek-zonix[.]pages[.]dev/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fsp30ct-qevul-biz-marek-zonix.pages.dev%2F) | url | — | openphish | — | 70 |
| [`hxxps://4nk-0pwp6y-1o0-km0-ypl0kb[.]pages[.]dev/`](https://www.virustotal.com/gui/search/https%3A%2F%2F4nk-0pwp6y-1o0-km0-ypl0kb.pages.dev%2F) | url | — | openphish | — | 70 |
| [`hxxps://main--magenta-zuccutto-e578bf[.]netlify[.]app/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fmain--magenta-zuccutto-e578bf.netlify.app%2F) | url | — | openphish | — | 70 |
| [`hxxp://www[.]jdksaljdkas283[.]com/`](https://www.virustotal.com/gui/search/http%3A%2F%2Fwww.jdksaljdkas283.com%2F) | url | — | openphish | — | 70 |
| [`hxxps://www[.]groooupnuitae[.]duckdns[.]org/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fwww.groooupnuitae.duckdns.org%2F) | url | — | openphish | — | 70 |
| [`hxxps://uiphlodlogen[.]gitbook[.]io/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fuiphlodlogen.gitbook.io%2F) | url | — | openphish | — | 70 |
---

<sub>Generated by [threat-intel-pipeline](https://github.com/Enendugodwin/Threat-Intelligence-Platform) · Sources: URLhaus, Feodo Tracker, ThreatFox, Tor Project, AlienVault OTX · Indicators are defanged for safe display · Outputs: `dist/stix/bundle.json`, `dist/sigma/`, `dist/suricata/ti.rules`, `dist/iocs.csv`, `dist/tor/tor_nodes.txt` (published as the workflow artifact `threat-intel-output`).</sub>
