# Threat Intel Pulse — 2026-12-29

**Window:** last 7 days · **Generated:** 2026-12-29T20:13:08Z UTC

| Metric | Value |
| --- | --- |
| Indicators tracked | 70268 |
| New in window | 12993 |
| Malware families (annotated) | 20 |
| ATT&CK techniques (heuristic) | 23 |

## Feed health

| Feed | Indicators this run | Status |
| --- | --- | --- |
| feodo | 5 | ok |
| openphish | 300 | ok |
| circl | 314 | ok |
| tor | 10666 | ok |
| blocklist_de | 3000 | ok |
| binarydefense | 2000 | ok |
| greensnow | 2000 | ok |
| phishing_army | 3000 | ok |
| et_compromised | 1000 | ok |
| urlhaus_filter | 5000 | ok |
| tweetfeed | 2308 | ok |

## Indicators by type

| Type | Total | New |
| --- | --- | --- |
| ipv4 | 45957 | 7993 |
| url | 12070 | 3433 |
| domain | 7221 | 1184 |
| ipv6 | 3861 | 149 |
| sha256 | 937 | 211 |
| md5 | 222 | 23 |

## Tor relay / exit nodes

| Metric | Value |
| --- | --- |
| Nodes tracked | 13568 |
| Exit nodes | 2795 |
| Other relays | 10773 |
| New in window | 823 |

Sample (20 of 13568, source: Tor Project Onionoo):
- `1[.]161[.]139[.]48`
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

Full list: `dist/tor/tor_nodes.txt` (in the `threat-intel-output` workflow artifact).
## Top malware families

| Family | Indicators | New | ATT&CK (heuristic) |
| --- | --- | --- | --- |
| ClickFix | 252 | 54 | — |
| ValleyRAT | 96 | 5 | — |
| Magecart | 87 | 0 | — |
| cryptoscam | 38 | 0 | — |
| Kimsuky | 36 | 2 | — |
| AiTM | 33 | 4 | — |
| AsyncRAT | 15 | 0 | T1566.001, T1547.001, T1056.001, T1113, T1071.001 |
| infostealer | 13 | 7 | — |
| DPRK | 9 | 0 | — |
| Mirai | 6 | 0 | T1498, T1071.001 |
| Vidar | 6 | 0 | T1555, T1071.001, T1567 |
| PHP2Shell | 4 | 0 | — |
| QakBot | 4 | 0 | T1566.001, T1204.002, T1055, T1071.001, T1105, T1027, T1041 |
| CobaltStrike | 3 | 0 | — |
| VShell | 2 | 0 | — |
| Bashlite | 1 | 0 | — |
| Cobalt Strike | 1 | 0 | T1071.001, T1573, T1055, T1059.001, T1105, T1090 |
| Emotet | 1 | 0 | T1566.001, T1204.002, T1059.005, T1547.001, T1071.001, T1105, T1027 |
| Sliver | 1 | 0 | T1071.001, T1573, T1090, T1055 |
| Unknown malware | 1 | 0 | — |

## ATT&CK coverage (heuristic)

| Technique | Name | Tactics | Indicators |
| --- | --- | --- | --- |
| T1566 | Phishing | initial-access | 14104 |
| T1566.002 | Spearphishing Link | initial-access | 14104 |
| T1071.001 | Web Protocols | command-and-control | 55118 |
| T1573 | Encrypted Channel | command-and-control | 5456 |
| T1552.001 | Credentials In Files | credential-access | 184 |
| T1555 | Credentials from Password Stores | credential-access | 184 |
| T1567 | Exfiltration Over Web Service | exfiltration | 184 |
| T1056.001 | Keylogging | collection, credential-access | 163 |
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
| [`hxxp://www[.]verification-protection-center[.]vercel[.]app/`](https://www.virustotal.com/gui/search/http%3A%2F%2Fwww.verification-protection-center.vercel.app%2F) | url | — | openphish | — | 70 |
| [`hxxps://info-facebook[.]blogspot[.]com/`](https://www.virustotal.com/gui/search/https%3A%2F%2Finfo-facebook.blogspot.com%2F) | url | — | openphish | — | 70 |
| [`hxxps://www[.]dhlreggio[.]andrewebsite[.]it/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fwww.dhlreggio.andrewebsite.it%2F) | url | — | openphish | — | 70 |
| [`hxxp://kraken[.]plat-forme[.]com/api/auth/google/callback`](https://www.virustotal.com/gui/search/http%3A%2F%2Fkraken.plat-forme.com%2Fapi%2Fauth%2Fgoogle%2Fcallback) | url | — | openphish | — | 70 |
| [`hxxps://vikas7350[.]github[.]io/Netflix_clone`](https://www.virustotal.com/gui/search/https%3A%2F%2Fvikas7350.github.io%2FNetflix_clone) | url | — | openphish | — | 70 |
| [`hxxps://ns2[.]coinbex[.]app/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fns2.coinbex.app%2F) | url | — | openphish | — | 70 |
| [`hxxp://metamaskeswallet[.]gitbook[.]io/us/`](https://www.virustotal.com/gui/search/http%3A%2F%2Fmetamaskeswallet.gitbook.io%2Fus%2F) | url | — | openphish | — | 70 |
| [`hxxp://www[.]www-uspstracking[.]com/`](https://www.virustotal.com/gui/search/http%3A%2F%2Fwww.www-uspstracking.com%2F) | url | — | openphish | — | 70 |
| [`hxxp://bas[.]api[.]usps[.]zda[.]com/`](https://www.virustotal.com/gui/search/http%3A%2F%2Fbas.api.usps.zda.com%2F) | url | — | openphish | — | 70 |
| [`hxxp://instagramlogin68[.]blogspot[.]com/`](https://www.virustotal.com/gui/search/http%3A%2F%2Finstagramlogin68.blogspot.com%2F) | url | — | openphish | — | 70 |
| [`hxxp://whatsapp[.]waplusapks[.]net/`](https://www.virustotal.com/gui/search/http%3A%2F%2Fwhatsapp.waplusapks.net%2F) | url | — | openphish | — | 70 |
| [`hxxp://facebook-vn-com[.]blogspot[.]com/`](https://www.virustotal.com/gui/search/http%3A%2F%2Ffacebook-vn-com.blogspot.com%2F) | url | — | openphish | — | 70 |
| [`hxxp://icloud[.]delacion[.]com/`](https://www.virustotal.com/gui/search/http%3A%2F%2Ficloud.delacion.com%2F) | url | — | openphish | — | 70 |
| [`hxxp://ktp3ze-2[.]innapreston544306gwtjh64s[.]workers[.]dev/facebook[.]com-1024553743`](https://www.virustotal.com/gui/search/http%3A%2F%2Fktp3ze-2.innapreston544306gwtjh64s.workers.dev%2Ffacebook.com-1024553743) | url | — | openphish | — | 70 |
| [`hxxp://ktp3ze-2[.]innapreston544306gwtjh64s[.]workers[.]dev/facebook[.]com-1024553743[.]html`](https://www.virustotal.com/gui/search/http%3A%2F%2Fktp3ze-2.innapreston544306gwtjh64s.workers.dev%2Ffacebook.com-1024553743.html) | url | — | openphish | — | 70 |
| [`hxxp://coinbase-signin[.]firebaseapp[.]com/`](https://www.virustotal.com/gui/search/http%3A%2F%2Fcoinbase-signin.firebaseapp.com%2F) | url | — | openphish | — | 70 |
| [`hxxp://netflixgpt-sigma[.]vercel[.]app/`](https://www.virustotal.com/gui/search/http%3A%2F%2Fnetflixgpt-sigma.vercel.app%2F) | url | — | openphish | — | 70 |
| [`hxxp://instagram-zeta[.]vercel[.]app/`](https://www.virustotal.com/gui/search/http%3A%2F%2Finstagram-zeta.vercel.app%2F) | url | — | openphish | — | 70 |
| [`hxxp://kie3ei-3[.]lulitagood544305gw10tr7g[.]workers[.]dev/facebook[.]com-1024553743`](https://www.virustotal.com/gui/search/http%3A%2F%2Fkie3ei-3.lulitagood544305gw10tr7g.workers.dev%2Ffacebook.com-1024553743) | url | — | openphish | — | 70 |
| [`hxxp://us-trezr-start[.]pages[.]dev/robots[.]txt/`](https://www.virustotal.com/gui/search/http%3A%2F%2Fus-trezr-start.pages.dev%2Frobots.txt%2F) | url | — | openphish | — | 70 |
| [`hxxp://abc45-2[.]colemancarlo418htj2[.]workers[.]dev/facebook[.]com-1024553743`](https://www.virustotal.com/gui/search/http%3A%2F%2Fabc45-2.colemancarlo418htj2.workers.dev%2Ffacebook.com-1024553743) | url | — | openphish | — | 70 |
| [`hxxp://binance-pnl[.]vercel[.]app/`](https://www.virustotal.com/gui/search/http%3A%2F%2Fbinance-pnl.vercel.app%2F) | url | — | openphish | — | 70 |
| [`hxxp://abc45-2[.]colemancarlo418htj2[.]workers[.]dev/facebook[.]com-1024553743[.]html`](https://www.virustotal.com/gui/search/http%3A%2F%2Fabc45-2.colemancarlo418htj2.workers.dev%2Ffacebook.com-1024553743.html) | url | — | openphish | — | 70 |
| [`hxxp://rulzani-kervumo-zorkelo[.]pages[.]dev/`](https://www.virustotal.com/gui/search/http%3A%2F%2Frulzani-kervumo-zorkelo.pages.dev%2F) | url | — | openphish | — | 70 |
---

<sub>Generated by [threat-intel-pipeline](https://github.com/Enendugodwin/Threat-Intelligence-Platform) · Sources: URLhaus, Feodo Tracker, ThreatFox, Tor Project, AlienVault OTX · Indicators are defanged for safe display · Outputs: `dist/stix/bundle.json`, `dist/sigma/`, `dist/suricata/ti.rules`, `dist/iocs.csv`, `dist/tor/tor_nodes.txt` (published as the workflow artifact `threat-intel-output`).</sub>
