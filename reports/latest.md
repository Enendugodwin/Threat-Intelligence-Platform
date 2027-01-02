# Threat Intel Pulse — 2027-01-02

**Window:** last 7 days · **Generated:** 2027-01-02T06:50:54Z UTC

| Metric | Value |
| --- | --- |
| Indicators tracked | 70073 |
| New in window | 12585 |
| Malware families (annotated) | 20 |
| ATT&CK techniques (heuristic) | 23 |

## Feed health

| Feed | Indicators this run | Status |
| --- | --- | --- |
| feodo | 5 | ok |
| openphish | 251 | ok |
| circl | 314 | ok |
| tor | 10741 | ok |
| blocklist_de | 3000 | ok |
| binarydefense | 383 | ok |
| greensnow | 2000 | ok |
| phishing_army | 3000 | ok |
| et_compromised | 1000 | ok |
| urlhaus_filter | 5000 | ok |
| tweetfeed | 1864 | ok |

## Indicators by type

| Type | Total | New |
| --- | --- | --- |
| ipv4 | 45850 | 8004 |
| url | 12124 | 3208 |
| domain | 7075 | 932 |
| ipv6 | 3888 | 184 |
| sha256 | 879 | 186 |
| md5 | 257 | 71 |

## Tor relay / exit nodes

| Metric | Value |
| --- | --- |
| Nodes tracked | 13409 |
| Exit nodes | 2622 |
| Other relays | 10787 |
| New in window | 893 |

Sample (20 of 13409, source: Tor Project Onionoo):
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
| T1566 | Phishing | initial-access | 14230 |
| T1566.002 | Spearphishing Link | initial-access | 14230 |
| T1071.001 | Web Protocols | command-and-control | 54841 |
| T1573 | Encrypted Channel | command-and-control | 5645 |
| T1056.001 | Keylogging | collection, credential-access | 178 |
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
| [`hxxps://rewardsttkbrl[.]cc/`](https://www.virustotal.com/gui/search/https%3A%2F%2Frewardsttkbrl.cc%2F) | url | — | openphish | — | 70 |
| [`hxxps://amit310720[.]github[.]io/spotify-clone`](https://www.virustotal.com/gui/search/https%3A%2F%2Famit310720.github.io%2Fspotify-clone) | url | — | openphish | — | 70 |
| [`hxxp://verication-casefb281826[.]vercel[.]app/`](https://www.virustotal.com/gui/search/http%3A%2F%2Fverication-casefb281826.vercel.app%2F) | url | — | openphish | — | 70 |
| [`hxxp://investigate-record-48de[.]s3348[.]workers[.]dev/`](https://www.virustotal.com/gui/search/http%3A%2F%2Finvestigate-record-48de.s3348.workers.dev%2F) | url | — | openphish | — | 70 |
| [`hxxps://www[.]roblox[.]com[.]pt/games/84818699017739/Weird-Neko-Game?privateServerLinkCode=06713340521095578656367400665464`](https://www.virustotal.com/gui/search/https%3A%2F%2Fwww.roblox.com.pt%2Fgames%2F84818699017739%2FWeird-Neko-Game%3FprivateServerLinkCode%3D06713340521095578656367400665464) | url | — | openphish | — | 70 |
| [`hxxps://www[.]chat-whatsapp-verif[.]vercel[.]app/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fwww.chat-whatsapp-verif.vercel.app%2F) | url | — | openphish | — | 70 |
| [`hxxps://sites[.]google[.]com/view/agri-kvs/accueil/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fsites.google.com%2Fview%2Fagri-kvs%2Faccueil%2F) | url | — | openphish | — | 70 |
| [`hxxps://www[.]roblox[.]ly/users/6367474818/profile`](https://www.virustotal.com/gui/search/https%3A%2F%2Fwww.roblox.ly%2Fusers%2F6367474818%2Fprofile) | url | — | openphish | — | 70 |
| [`hxxps://mlogenkucon[.]webflow[.]io/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fmlogenkucon.webflow.io%2F) | url | — | openphish | — | 70 |
| [`hxxps://debank-hq[.]github[.]io/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fdebank-hq.github.io%2F) | url | — | openphish | — | 70 |
| [`hxxps://zulkelo-velkari-kervmari[.]pages[.]dev/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fzulkelo-velkari-kervmari.pages.dev%2F) | url | — | openphish | — | 70 |
| [`hxxps://yphvfegx-flcvwajn-nkmyxsm-es3j3y6gs2[.]pages[.]dev/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fyphvfegx-flcvwajn-nkmyxsm-es3j3y6gs2.pages.dev%2F) | url | — | openphish | — | 70 |
| [`hxxps://vybkej9n5x-5219309928-aiktbahzkq-fykukkvhpwyf-qkyksfqz[.]pages[.]dev/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fvybkej9n5x-5219309928-aiktbahzkq-fykukkvhpwyf-qkyksfqz.pages.dev%2F) | url | — | openphish | — | 70 |
| [`hxxps://vjakqhbuouse-441289916-vwpituyl-gwvs92eqqz4[.]pages[.]dev/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fvjakqhbuouse-441289916-vwpituyl-gwvs92eqqz4.pages.dev%2F) | url | — | openphish | — | 70 |
| [`hxxps://umlaxqpu-d4tqufoir4-14feoy2-qjboogfry[.]pages[.]dev/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fumlaxqpu-d4tqufoir4-14feoy2-qjboogfry.pages.dev%2F) | url | — | openphish | — | 70 |
| [`hxxp://www[.]netflix-clone-ten-xi-99[.]vercel[.]app/`](https://www.virustotal.com/gui/search/http%3A%2F%2Fwww.netflix-clone-ten-xi-99.vercel.app%2F) | url | — | openphish | — | 70 |
| [`hxxps://r7vxn2hpt7-666811059-izxteoy7-wpvilphtkk[.]pages[.]dev/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fr7vxn2hpt7-666811059-izxteoy7-wpvilphtkk.pages.dev%2F) | url | — | openphish | — | 70 |
| [`hxxps://www[.]roblox[.]com[.]pt/games/93404595203104/Urban-Education-V4?privateServerLinkCode=06713340521095578656367400665464`](https://www.virustotal.com/gui/search/https%3A%2F%2Fwww.roblox.com.pt%2Fgames%2F93404595203104%2FUrban-Education-V4%3FprivateServerLinkCode%3D06713340521095578656367400665464) | url | — | openphish | — | 70 |
| [`hxxp://account[.]asasbafsddsfa[.]pro/`](https://www.virustotal.com/gui/search/http%3A%2F%2Faccount.asasbafsddsfa.pro%2F) | url | — | openphish | — | 70 |
| [`hxxps://kprlpj6elzpt-ce6appcy-66781531-xulfpjabzoqg[.]pages[.]dev/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fkprlpj6elzpt-ce6appcy-66781531-xulfpjabzoqg.pages.dev%2F) | url | — | openphish | — | 70 |
| [`hxxps://dorlavo-zumdoro-kavdumi[.]pages[.]dev/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fdorlavo-zumdoro-kavdumi.pages.dev%2F) | url | — | openphish | — | 70 |
| [`hxxps://mfacebook[.]vn/trangnguyen92?TkW&XQ9`](https://www.virustotal.com/gui/search/https%3A%2F%2Fmfacebook.vn%2Ftrangnguyen92%3FTkW%26XQ9) | url | — | openphish | — | 70 |
---

<sub>Generated by [threat-intel-pipeline](https://github.com/Enendugodwin/Threat-Intelligence-Platform) · Sources: URLhaus, Feodo Tracker, ThreatFox, Tor Project, AlienVault OTX · Indicators are defanged for safe display · Outputs: `dist/stix/bundle.json`, `dist/sigma/`, `dist/suricata/ti.rules`, `dist/iocs.csv`, `dist/tor/tor_nodes.txt` (published as the workflow artifact `threat-intel-output`).</sub>
