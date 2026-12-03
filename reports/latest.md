# Threat Intel Pulse — 2026-12-03

**Window:** last 7 days · **Generated:** 2026-12-03T07:56:02Z UTC

| Metric | Value |
| --- | --- |
| Indicators tracked | 67392 |
| New in window | 13304 |
| Malware families (annotated) | 20 |
| ATT&CK techniques (heuristic) | 23 |

## Feed health

| Feed | Indicators this run | Status |
| --- | --- | --- |
| feodo | 5 | ok |
| openphish | 300 | ok |
| circl | 314 | ok |
| tor | 10493 | ok |
| blocklist_de | 3000 | ok |
| binarydefense | 1221 | ok |
| greensnow | 2000 | ok |
| phishing_army | 3000 | ok |
| et_compromised | 618 | ok |
| urlhaus_filter | 5000 | ok |
| tweetfeed | 1347 | ok |

## Indicators by type

| Type | Total | New |
| --- | --- | --- |
| ipv4 | 43042 | 7642 |
| url | 12834 | 4124 |
| domain | 6811 | 1114 |
| ipv6 | 3797 | 170 |
| sha256 | 748 | 234 |
| md5 | 160 | 20 |

## Tor relay / exit nodes

| Metric | Value |
| --- | --- |
| Nodes tracked | 13168 |
| Exit nodes | 2508 |
| Other relays | 10660 |
| New in window | 1042 |

Sample (20 of 13168, source: Tor Project Onionoo):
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
| ClickFix | 347 | 8 | — |
| Kimsuky | 76 | 2 | — |
| Formbook | 57 | 16 | T1566.001, T1056.001, T1555, T1071.001, T1567 |
| Vidar | 52 | 31 | T1555, T1071.001, T1567 |
| cryptoscam | 48 | 9 | — |
| AiTM | 21 | 0 | — |
| Remcos | 19 | 0 | T1566.001, T1547.001, T1056.001, T1113, T1071.001, T1573 |
| ValleyRAT | 12 | 7 | — |
| infostealer | 10 | 0 | — |
| Mirai | 7 | 0 | T1498, T1071.001 |
| GuLoader | 4 | 4 | T1027, T1059.005, T1055, T1105 |
| MustangPanda | 4 | 0 | — |
| QakBot | 4 | 0 | T1566.001, T1204.002, T1055, T1071.001, T1105, T1027, T1041 |
| Sliver | 4 | 3 | T1071.001, T1573, T1090, T1055 |
| Cobalt Strike | 3 | 0 | T1071.001, T1573, T1055, T1059.001, T1105, T1090 |
| Mispadu | 3 | 0 | — |
| Unknown malware | 3 | 0 | — |
| Xworm | 3 | 2 | — |
| Evilginx | 2 | 0 | — |
| Hookbot | 2 | 0 | — |

## ATT&CK coverage (heuristic)

| Technique | Name | Tactics | Indicators |
| --- | --- | --- | --- |
| T1566 | Phishing | initial-access | 16732 |
| T1566.002 | Spearphishing Link | initial-access | 16732 |
| T1071.001 | Web Protocols | command-and-control | 49766 |
| T1573 | Encrypted Channel | command-and-control | 5495 |
| T1555 | Credentials from Password Stores | credential-access | 199 |
| T1567 | Exfiltration Over Web Service | exfiltration | 199 |
| T1552.001 | Credentials In Files | credential-access | 139 |
| T1056.001 | Keylogging | collection, credential-access | 102 |
| T1566.001 | Spearphishing Attachment | initial-access | 82 |
| T1486 | Data Encrypted for Impact | impact | 80 |
| T1490 | Inhibit System Recovery | impact | 80 |
| T1562.001 | Disable or Modify Tools | defense-evasion | 80 |
| T1547.001 | Registry Run Keys / Startup Folder | persistence, privilege-escalation | 20 |
| T1113 | Screen Capture | collection | 19 |
| T1055 | Process Injection | defense-evasion, privilege-escalation | 16 |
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
| [`hxxp://apple-supportt[.]click/isignesp[.]php`](https://www.virustotal.com/gui/search/http%3A%2F%2Fapple-supportt.click%2Fisignesp.php) | url | — | openphish, tweetfeed | 2026-11-29T08:00:41Z | 70 |
| [`hxxps://php-intesasanpaolo-assistenza[.]wasmer[.]app/noaccount`](https://www.virustotal.com/gui/search/https%3A%2F%2Fphp-intesasanpaolo-assistenza.wasmer.app%2Fnoaccount) | url | — | openphish, tweetfeed | 2026-11-26T06:20:04Z | 70 |
| [`hxxps://roblox[.]com[.]sy/users/834919932/profile`](https://www.virustotal.com/gui/search/https%3A%2F%2Froblox.com.sy%2Fusers%2F834919932%2Fprofile) | url | — | openphish | — | 70 |
| [`hxxps://mhojiakbar0717-max[.]github[.]io/instagram`](https://www.virustotal.com/gui/search/https%3A%2F%2Fmhojiakbar0717-max.github.io%2Finstagram) | url | — | openphish | — | 70 |
| [`hxxps://www[.]roblox[.]com[.]pt/games/2753915549/Blox-Fruits?privateServerLinkCode=22137769717455509702998655069555`](https://www.virustotal.com/gui/search/https%3A%2F%2Fwww.roblox.com.pt%2Fgames%2F2753915549%2FBlox-Fruits%3FprivateServerLinkCode%3D22137769717455509702998655069555) | url | — | openphish | — | 70 |
| [`hxxps://aprobacion[.]github[.]io/hf[.]com//`](https://www.virustotal.com/gui/search/https%3A%2F%2Faprobacion.github.io%2Fhf.com%2F%2F) | url | — | openphish | — | 70 |
| [`hxxps://roblox[.]com[.]ss/communities/7124082469/OBSIDIAN-ANGELS`](https://www.virustotal.com/gui/search/https%3A%2F%2Froblox.com.ss%2Fcommunities%2F7124082469%2FOBSIDIAN-ANGELS) | url | — | openphish | — | 70 |
| [`hxxp://exxodus-web-get-is[.]pages[.]dev/`](https://www.virustotal.com/gui/search/http%3A%2F%2Fexxodus-web-get-is.pages.dev%2F) | url | — | openphish | — | 70 |
| [`hxxps://phantomconnect-admin[.]pages[.]dev/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fphantomconnect-admin.pages.dev%2F) | url | — | openphish | — | 70 |
| [`hxxp://exosdusweb-us[.]pages[.]dev/`](https://www.virustotal.com/gui/search/http%3A%2F%2Fexosdusweb-us.pages.dev%2F) | url | — | openphish | — | 70 |
| [`hxxps://lhttps-www--roblox[.]com/games/2753915549/-Blox-Fruits?privateServerLinkCode=21034893676802289822134376246399`](https://www.virustotal.com/gui/search/https%3A%2F%2Flhttps-www--roblox.com%2Fgames%2F2753915549%2F-Blox-Fruits%3FprivateServerLinkCode%3D21034893676802289822134376246399) | url | — | openphish | — | 70 |
| [`hxxps://prsnasvirtlsucrsal[.]netlify[.]app/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fprsnasvirtlsucrsal.netlify.app%2F) | url | — | openphish | — | 70 |
| [`hxxp://meta-tron[.]cards/`](https://www.virustotal.com/gui/search/http%3A%2F%2Fmeta-tron.cards%2F) | url | — | openphish | — | 70 |
| [`hxxps://www[.]roblox[.]et/games/98487757108234/The-Great-Build?privateServerLinkCode=07549708849696327093505746556069`](https://www.virustotal.com/gui/search/https%3A%2F%2Fwww.roblox.et%2Fgames%2F98487757108234%2FThe-Great-Build%3FprivateServerLinkCode%3D07549708849696327093505746556069) | url | — | openphish | — | 70 |
| [`hxxps://m[.]bet63uu[.]com/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fm.bet63uu.com%2F) | url | — | openphish | — | 70 |
| [`hxxps://www[.]amazonbusinessreviewgifts[.]com/rewards_login`](https://www.virustotal.com/gui/search/https%3A%2F%2Fwww.amazonbusinessreviewgifts.com%2Frewards_login) | url | — | openphish | — | 70 |
| [`hxxps://amazonreviewgifts[.]bamkounified[.]com/`](https://www.virustotal.com/gui/search/https%3A%2F%2Famazonreviewgifts.bamkounified.com%2F) | url | — | openphish | — | 70 |
| [`hxxp://s[.]teamrx[.]homes/p/asb-zfq/jmencser/`](https://www.virustotal.com/gui/search/http%3A%2F%2Fs.teamrx.homes%2Fp%2Fasb-zfq%2Fjmencser%2F) | url | — | openphish | — | 70 |
| [`hxxps://stupefied-mahavira-8d0501[.]netlify[.]app/signup`](https://www.virustotal.com/gui/search/https%3A%2F%2Fstupefied-mahavira-8d0501.netlify.app%2Fsignup) | url | — | openphish | — | 70 |
| [`hxxp://allegrolokalnie[.]pl-oferta-0731-3941-2931[.]sbs/playstation-portable/m8ujba1/`](https://www.virustotal.com/gui/search/http%3A%2F%2Fallegrolokalnie.pl-oferta-0731-3941-2931.sbs%2Fplaystation-portable%2Fm8ujba1%2F) | url | — | openphish | — | 70 |
| [`hxxps://dhl-express[.]llaanidads[.]com/app/de/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fdhl-express.llaanidads.com%2Fapp%2Fde%2F) | url | — | openphish | — | 70 |
| [`hxxps://www[.]roblox[.]com[.]ss/games/98487757108234/The-Great-Build?privateServerLinkCode=07549708849696327093505746556069`](https://www.virustotal.com/gui/search/https%3A%2F%2Fwww.roblox.com.ss%2Fgames%2F98487757108234%2FThe-Great-Build%3FprivateServerLinkCode%3D07549708849696327093505746556069) | url | — | openphish | — | 70 |
| [`hxxp://nhbgvfcdsw[.]weebly[.]com/`](https://www.virustotal.com/gui/search/http%3A%2F%2Fnhbgvfcdsw.weebly.com%2F) | url | — | openphish | — | 70 |
| [`hxxp://www[.]netflix-clone-ten-liart[.]vercel[.]app/`](https://www.virustotal.com/gui/search/http%3A%2F%2Fwww.netflix-clone-ten-liart.vercel.app%2F) | url | — | openphish | — | 70 |
| [`hxxps://kjklm[.]online/icloud[.]html`](https://www.virustotal.com/gui/search/https%3A%2F%2Fkjklm.online%2Ficloud.html) | url | — | openphish | — | 70 |
---

<sub>Generated by [threat-intel-pipeline](https://github.com/Enendugodwin/Threat-Intelligence-Platform) · Sources: URLhaus, Feodo Tracker, ThreatFox, Tor Project, AlienVault OTX · Indicators are defanged for safe display · Outputs: `dist/stix/bundle.json`, `dist/sigma/`, `dist/suricata/ti.rules`, `dist/iocs.csv`, `dist/tor/tor_nodes.txt` (published as the workflow artifact `threat-intel-output`).</sub>
