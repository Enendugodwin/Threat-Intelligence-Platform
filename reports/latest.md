# Threat Intel Pulse — 2026-12-20

**Window:** last 7 days · **Generated:** 2026-12-20T12:41:26Z UTC

| Metric | Value |
| --- | --- |
| Indicators tracked | 68371 |
| New in window | 14479 |
| Malware families (annotated) | 20 |
| ATT&CK techniques (heuristic) | 23 |

## Feed health

| Feed | Indicators this run | Status |
| --- | --- | --- |
| feodo | 5 | ok |
| openphish | 300 | ok |
| circl | 314 | ok |
| tor | 10702 | ok |
| blocklist_de | 3000 | ok |
| binarydefense | 2000 | ok |
| greensnow | 1811 | ok |
| phishing_army | 3000 | ok |
| et_compromised | 1000 | ok |
| urlhaus_filter | 5000 | ok |
| tweetfeed | 1764 | ok |

## Indicators by type

| Type | Total | New |
| --- | --- | --- |
| ipv4 | 44953 | 8937 |
| url | 11614 | 4066 |
| domain | 6836 | 907 |
| ipv6 | 3836 | 245 |
| sha256 | 934 | 261 |
| md5 | 198 | 63 |

## Tor relay / exit nodes

| Metric | Value |
| --- | --- |
| Nodes tracked | 13537 |
| Exit nodes | 2775 |
| Other relays | 10762 |
| New in window | 1054 |

Sample (20 of 13537, source: Tor Project Onionoo):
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
| ClickFix | 222 | 143 | — |
| Magecart | 91 | 15 | — |
| ValleyRAT | 84 | 26 | — |
| cryptoscam | 52 | 8 | — |
| Kimsuky | 40 | 12 | — |
| AiTM | 38 | 25 | — |
| Vidar | 37 | 0 | T1555, T1071.001, T1567 |
| Formbook | 16 | 0 | T1566.001, T1056.001, T1555, T1071.001, T1567 |
| AsyncRAT | 15 | 2 | T1566.001, T1547.001, T1056.001, T1113, T1071.001 |
| DPRK | 9 | 1 | — |
| Mirai | 6 | 0 | T1498, T1071.001 |
| infostealer | 5 | 0 | — |
| GuLoader | 4 | 0 | T1027, T1059.005, T1055, T1105 |
| PHP2Shell | 4 | 4 | — |
| QakBot | 4 | 0 | T1566.001, T1204.002, T1055, T1071.001, T1105, T1027, T1041 |
| Sliver | 4 | 0 | T1071.001, T1573, T1090, T1055 |
| CobaltStrike | 3 | 0 | — |
| Xworm | 3 | 0 | — |
| Cobalt Strike | 2 | 0 | T1071.001, T1573, T1055, T1059.001, T1105, T1090 |
| Hookbot | 2 | 0 | — |

## ATT&CK coverage (heuristic)

| Technique | Name | Tactics | Indicators |
| --- | --- | --- | --- |
| T1566 | Phishing | initial-access | 14525 |
| T1566.002 | Spearphishing Link | initial-access | 14525 |
| T1071.001 | Web Protocols | command-and-control | 52816 |
| T1573 | Encrypted Channel | command-and-control | 5870 |
| T1555 | Credentials from Password Stores | credential-access | 204 |
| T1567 | Exfiltration Over Web Service | exfiltration | 204 |
| T1552.001 | Credentials In Files | credential-access | 185 |
| T1056.001 | Keylogging | collection, credential-access | 152 |
| T1566.001 | Spearphishing Attachment | initial-access | 37 |
| T1486 | Data Encrypted for Impact | impact | 28 |
| T1490 | Inhibit System Recovery | impact | 28 |
| T1562.001 | Disable or Modify Tools | defense-evasion | 28 |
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
| [`hxxps://qomirel[.]shop/ric/index[.]html`](https://www.virustotal.com/gui/search/https%3A%2F%2Fqomirel.shop%2Fric%2Findex.html) | url | — | openphish, tweetfeed | 2026-12-15T10:03:49Z | 70 |
| [`hxxps://dehoofdzaak[.]eu/images/jgdwfze/wdqsjit/hmqngzt/emailloader[.]html`](https://www.virustotal.com/gui/search/https%3A%2F%2Fdehoofdzaak.eu%2Fimages%2Fjgdwfze%2Fwdqsjit%2Fhmqngzt%2Femailloader.html) | url | — | openphish | — | 70 |
| [`hxxps://dorkelo-velzani-mavkori[.]pages[.]dev/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fdorkelo-velzani-mavkori.pages.dev%2F) | url | — | openphish | — | 70 |
| [`hxxps://dappsolmainnet[.]pages[.]dev/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fdappsolmainnet.pages.dev%2F) | url | — | openphish | — | 70 |
| [`hxxp://www[.]facebook-six-delta[.]vercel[.]app/`](https://www.virustotal.com/gui/search/http%3A%2F%2Fwww.facebook-six-delta.vercel.app%2F) | url | — | openphish | — | 70 |
| [`hxxps://p77so-kl6-glbu-fl2wb-06122026-aa[.]pages[.]dev/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fp77so-kl6-glbu-fl2wb-06122026-aa.pages.dev%2F) | url | — | openphish | — | 70 |
| [`hxxps://bravorzundralis-xelquendravex-morplazenthis-qelvath[.]pages[.]dev/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fbravorzundralis-xelquendravex-morplazenthis-qelvath.pages.dev%2F) | url | — | openphish | — | 70 |
| [`hxxps://qelplavexandrium-zunbravolenthis-morquazix-nexthor[.]pages[.]dev/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fqelplavexandrium-zunbravolenthis-morquazix-nexthor.pages.dev%2F) | url | — | openphish | — | 70 |
| [`hxxps://www[.]instagram-clone-ivory-eight[.]vercel[.]app/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fwww.instagram-clone-ivory-eight.vercel.app%2F) | url | — | openphish | — | 70 |
| [`hxxp://hwqzqmeh[.]a2hosted[.]com/`](https://www.virustotal.com/gui/search/http%3A%2F%2Fhwqzqmeh.a2hosted.com%2F) | url | — | openphish | — | 70 |
| [`hxxp://42c7-1c3e-coinbase-listing-solana[.]pages[.]dev/`](https://www.virustotal.com/gui/search/http%3A%2F%2F42c7-1c3e-coinbase-listing-solana.pages.dev%2F) | url | — | openphish | — | 70 |
| [`hxxps://roblox[.]com[.]kz/share?privateServerLinkCode=61867596850972724755866116531582&type=Profile&source=ProfileShare&gameid=8619175784`](https://www.virustotal.com/gui/search/https%3A%2F%2Froblox.com.kz%2Fshare%3FprivateServerLinkCode%3D61867596850972724755866116531582%26type%3DProfile%26source%3DProfileShare%26gameid%3D8619175784) | url | — | openphish | — | 70 |
| [`hxxp://www[.]is[.]gd/yNzxRw/`](https://www.virustotal.com/gui/search/http%3A%2F%2Fwww.is.gd%2FyNzxRw%2F) | url | — | openphish | — | 70 |
| [`hxxp://www[.]roblox[.]com[.]pt/users/133565866456/profile/`](https://www.virustotal.com/gui/search/http%3A%2F%2Fwww.roblox.com.pt%2Fusers%2F133565866456%2Fprofile%2F) | url | — | openphish | — | 70 |
| [`hxxps://loquacious-sprinkles-a03acc[.]netlify[.]app/`](https://www.virustotal.com/gui/search/https%3A%2F%2Floquacious-sprinkles-a03acc.netlify.app%2F) | url | — | openphish | — | 70 |
| [`hxxps://www[.]sexy-whatsapp[.]blogspot[.]com/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fwww.sexy-whatsapp.blogspot.com%2F) | url | — | openphish | — | 70 |
| [`hxxps://jj-facebook[.]blogspot[.]com/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fjj-facebook.blogspot.com%2F) | url | — | openphish | — | 70 |
| [`hxxp://cgk02-070-mrzp-xnef3-12122026-aa[.]pages[.]dev/`](https://www.virustotal.com/gui/search/http%3A%2F%2Fcgk02-070-mrzp-xnef3-12122026-aa.pages.dev%2F) | url | — | openphish | — | 70 |
| [`hxxp://fpeoh-8qv-mv68-6fzis-12122026-aa[.]pages[.]dev/`](https://www.virustotal.com/gui/search/http%3A%2F%2Ffpeoh-8qv-mv68-6fzis-12122026-aa.pages.dev%2F) | url | — | openphish | — | 70 |
---

<sub>Generated by [threat-intel-pipeline](https://github.com/Enendugodwin/Threat-Intelligence-Platform) · Sources: URLhaus, Feodo Tracker, ThreatFox, Tor Project, AlienVault OTX · Indicators are defanged for safe display · Outputs: `dist/stix/bundle.json`, `dist/sigma/`, `dist/suricata/ti.rules`, `dist/iocs.csv`, `dist/tor/tor_nodes.txt` (published as the workflow artifact `threat-intel-output`).</sub>
