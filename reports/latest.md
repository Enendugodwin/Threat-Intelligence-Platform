# Threat Intel Pulse — 2026-12-23

**Window:** last 7 days · **Generated:** 2026-12-23T23:17:47Z UTC

| Metric | Value |
| --- | --- |
| Indicators tracked | 70419 |
| New in window | 14463 |
| Malware families (annotated) | 20 |
| ATT&CK techniques (heuristic) | 23 |

## Feed health

| Feed | Indicators this run | Status |
| --- | --- | --- |
| feodo | 5 | ok |
| openphish | 300 | ok |
| circl | 314 | ok |
| tor | 10670 | ok |
| blocklist_de | 3000 | ok |
| binarydefense | 2000 | ok |
| greensnow | 2000 | ok |
| phishing_army | 3000 | ok |
| et_compromised | 1000 | ok |
| urlhaus_filter | 5000 | ok |
| tweetfeed | 2315 | ok |

## Indicators by type

| Type | Total | New |
| --- | --- | --- |
| ipv4 | 45624 | 8252 |
| url | 12688 | 4618 |
| domain | 7104 | 1094 |
| ipv6 | 3834 | 149 |
| sha256 | 950 | 278 |
| md5 | 219 | 72 |

## Tor relay / exit nodes

| Metric | Value |
| --- | --- |
| Nodes tracked | 13565 |
| Exit nodes | 2789 |
| Other relays | 10776 |
| New in window | 831 |

Sample (20 of 13565, source: Tor Project Onionoo):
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
| ClickFix | 213 | 157 | — |
| Magecart | 91 | 11 | — |
| ValleyRAT | 91 | 26 | — |
| cryptoscam | 47 | 8 | — |
| Vidar | 37 | 0 | T1555, T1071.001, T1567 |
| Kimsuky | 34 | 0 | — |
| AiTM | 33 | 33 | — |
| AsyncRAT | 15 | 0 | T1566.001, T1547.001, T1056.001, T1113, T1071.001 |
| infostealer | 13 | 8 | — |
| DPRK | 9 | 1 | — |
| Mirai | 6 | 0 | T1498, T1071.001 |
| PHP2Shell | 4 | 4 | — |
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
| T1566 | Phishing | initial-access | 15310 |
| T1566.002 | Spearphishing Link | initial-access | 15310 |
| T1071.001 | Web Protocols | command-and-control | 54055 |
| T1573 | Encrypted Channel | command-and-control | 5847 |
| T1555 | Credentials from Password Stores | credential-access | 214 |
| T1567 | Exfiltration Over Web Service | exfiltration | 214 |
| T1552.001 | Credentials In Files | credential-access | 211 |
| T1056.001 | Keylogging | collection, credential-access | 152 |
| T1486 | Data Encrypted for Impact | impact | 29 |
| T1490 | Inhibit System Recovery | impact | 29 |
| T1562.001 | Disable or Modify Tools | defense-evasion | 29 |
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
| [`hxxps://akalabar[.]com[.]br/securedocs/open[.]adobe[.]html`](https://www.virustotal.com/gui/search/https%3A%2F%2Fakalabar.com.br%2Fsecuredocs%2Fopen.adobe.html) | url | — | openphish, tweetfeed | 2026-12-18T04:40:44Z | 70 |
| [`hxxps://bncs[.]co[.]mz/Adobe_R[.]html`](https://www.virustotal.com/gui/search/https%3A%2F%2Fbncs.co.mz%2FAdobe_R.html) | url | — | openphish, tweetfeed | 2026-12-18T03:50:49Z | 70 |
| [`hxxps://mimagyarok[.]hu/swisspass-2026/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fmimagyarok.hu%2Fswisspass-2026%2F) | url | — | openphish, tweetfeed | 2026-12-17T18:05:57Z | 70 |
| [`hxxps://citrusfor[.]icu/neodumpster/opd[.]html`](https://www.virustotal.com/gui/search/https%3A%2F%2Fcitrusfor.icu%2Fneodumpster%2Fopd.html) | url | — | openphish, tweetfeed | 2026-12-17T03:58:05Z | 70 |
| [`hxxp://www[.]sklsckkslkss[.]weebly[.]com/`](https://www.virustotal.com/gui/search/http%3A%2F%2Fwww.sklsckkslkss.weebly.com%2F) | url | — | openphish | — | 70 |
| [`hxxp://3ewkg-gjk-kopq-g3ehz-17-09-2026-hh[.]pages[.]dev/`](https://www.virustotal.com/gui/search/http%3A%2F%2F3ewkg-gjk-kopq-g3ehz-17-09-2026-hh.pages.dev%2F) | url | — | openphish | — | 70 |
| [`hxxps://mobilelegendsbangbang[.]blogspot[.]com/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fmobilelegendsbangbang.blogspot.com%2F) | url | — | openphish | — | 70 |
| [`hxxps://ithelpbay[.]com/?r=c150114b-b904-499d-9552-e51a4201ca4e&rg=eu`](https://www.virustotal.com/gui/search/https%3A%2F%2Fithelpbay.com%2F%3Fr%3Dc150114b-b904-499d-9552-e51a4201ca4e%26rg%3Deu) | url | — | openphish | — | 70 |
| [`hxxp://pp[.]fixonget[.]com/us/smarthelp/contact-us`](https://www.virustotal.com/gui/search/http%3A%2F%2Fpp.fixonget.com%2Fus%2Fsmarthelp%2Fcontact-us) | url | — | openphish | — | 70 |
| [`hxxps://kuiycoin-org[.]gitbook[.]io/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fkuiycoin-org.gitbook.io%2F) | url | — | openphish | — | 70 |
| [`hxxps://braventhornix[.]pro/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fbraventhornix.pro%2F) | url | — | openphish | — | 70 |
| [`hxxp://dynad-61d-vogv-0wd69-12122026-aa[.]pages[.]dev/`](https://www.virustotal.com/gui/search/http%3A%2F%2Fdynad-61d-vogv-0wd69-12122026-aa.pages.dev%2F) | url | — | openphish | — | 70 |
| [`hxxps://www[.]roblox[.]com[.]pt/games/110351569067280/DO-NOT-JOIN?privateServerLinkCode=08023925143516806444568088490647`](https://www.virustotal.com/gui/search/https%3A%2F%2Fwww.roblox.com.pt%2Fgames%2F110351569067280%2FDO-NOT-JOIN%3FprivateServerLinkCode%3D08023925143516806444568088490647) | url | — | openphish | — | 70 |
| [`hxxps://authentication[.]ms/E[.]ZTfrCOyZUQ8?/VGhlIG5leHQgZ2VuZXJhdGlvbiBvZiBzZWN1cml0eSBhd2FyZW5lc3MgaXMgZGVzaWduZWQgZm9yIGVtcGxveWVlcyBhbmQgYnVpbHQgZm9yIGVudGVycHJpc2VzLiBPdXIgaW5kdXN0cnktbGVhZGluZyByZXN1bHRzIGFyZSBwb3dlcmVkIGJ5IGNvZ25pdGl2ZSBhdXRvbWF0aW9uLg`](https://www.virustotal.com/gui/search/https%3A%2F%2Fauthentication.ms%2FE.ZTfrCOyZUQ8%3F%2FVGhlIG5leHQgZ2VuZXJhdGlvbiBvZiBzZWN1cml0eSBhd2FyZW5lc3MgaXMgZGVzaWduZWQgZm9yIGVtcGxveWVlcyBhbmQgYnVpbHQgZm9yIGVudGVycHJpc2VzLiBPdXIgaW5kdXN0cnktbGVhZGluZyByZXN1bHRzIGFyZSBwb3dlcmVkIGJ5IGNvZ25pdGl2ZSBhdXRvbWF0aW9uLg) | url | — | openphish | — | 70 |
| [`hxxps://142cee4[.]sazivann[.]at/referal/load71[.]php`](https://www.virustotal.com/gui/search/https%3A%2F%2F142cee4.sazivann.at%2Freferal%2Fload71.php) | url | — | openphish | — | 70 |
| [`hxxps://pp[.]fixonget[.]com/login/authflow[.]html`](https://www.virustotal.com/gui/search/https%3A%2F%2Fpp.fixonget.com%2Flogin%2Fauthflow.html) | url | — | openphish | — | 70 |
| [`hxxps://kcucoin-login[.]gitbook[.]io/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fkcucoin-login.gitbook.io%2F) | url | — | openphish | — | 70 |
| [`hxxps://atttdssfvfsdfbvsf[.]weebly[.]com/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fatttdssfvfsdfbvsf.weebly.com%2F) | url | — | openphish | — | 70 |
| [`hxxp://www[.]01kk[.]vip/`](https://www.virustotal.com/gui/search/http%3A%2F%2Fwww.01kk.vip%2F) | url | — | openphish | — | 70 |
| [`hxxp://wap-online[.]aniter65[.]cc/`](https://www.virustotal.com/gui/search/http%3A%2F%2Fwap-online.aniter65.cc%2F) | url | — | openphish | — | 70 |
| [`hxxps://tiny-smoke-7070[.]robbiewatkins31[.]workers[.]dev/`](https://www.virustotal.com/gui/search/https%3A%2F%2Ftiny-smoke-7070.robbiewatkins31.workers.dev%2F) | url | — | openphish | — | 70 |
| [`hxxps://gunceldenizmenu[.]vercel[.]app/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fgunceldenizmenu.vercel.app%2F) | url | — | openphish | — | 70 |
| [`hxxps://metamaskdiuxtension[.]gitbook[.]io/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fmetamaskdiuxtension.gitbook.io%2F) | url | — | openphish | — | 70 |
| [`hxxps://verfynewupdte[.]square[.]site/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fverfynewupdte.square.site%2F) | url | — | openphish | — | 70 |
---

<sub>Generated by [threat-intel-pipeline](https://github.com/Enendugodwin/Threat-Intelligence-Platform) · Sources: URLhaus, Feodo Tracker, ThreatFox, Tor Project, AlienVault OTX · Indicators are defanged for safe display · Outputs: `dist/stix/bundle.json`, `dist/sigma/`, `dist/suricata/ti.rules`, `dist/iocs.csv`, `dist/tor/tor_nodes.txt` (published as the workflow artifact `threat-intel-output`).</sub>
