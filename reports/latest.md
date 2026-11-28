# Threat Intel Pulse — 2026-11-28

**Window:** last 7 days · **Generated:** 2026-11-28T20:22:26Z UTC

| Metric | Value |
| --- | --- |
| Indicators tracked | 71065 |
| New in window | 13155 |
| Malware families (annotated) | 20 |
| ATT&CK techniques (heuristic) | 23 |

## Feed health

| Feed | Indicators this run | Status |
| --- | --- | --- |
| feodo | 5 | ok |
| openphish | 300 | ok |
| circl | 314 | ok |
| tor | 10249 | ok |
| blocklist_de | 3000 | ok |
| binarydefense | 1286 | ok |
| greensnow | 2000 | ok |
| phishing_army | 3000 | ok |
| et_compromised | 577 | ok |
| urlhaus_filter | 5000 | ok |
| tweetfeed | 1620 | ok |

## Indicators by type

| Type | Total | New |
| --- | --- | --- |
| ipv4 | 45087 | 7611 |
| url | 13636 | 4015 |
| domain | 7524 | 1121 |
| ipv6 | 3815 | 144 |
| sha256 | 828 | 225 |
| md5 | 175 | 39 |

## Tor relay / exit nodes

| Metric | Value |
| --- | --- |
| Nodes tracked | 13267 |
| Exit nodes | 2488 |
| Other relays | 10779 |
| New in window | 852 |

Sample (20 of 13267, source: Tor Project Onionoo):
- `1[.]161[.]130[.]49`
- `1[.]161[.]139[.]48`
- `1[.]201[.]176[.]169`
- `1[.]201[.]176[.]176`
- `1[.]248[.]96[.]163`
- `1[.]34[.]44[.]234`
- `100[.]12[.]167[.]245`
- `100[.]2[.]63[.]41`
- `100[.]35[.]77[.]114`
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
- `102[.]130[.]127[.]117`

Full list: `dist/tor/tor_nodes.txt` (in the `threat-intel-output` workflow artifact).
## Top malware families

| Family | Indicators | New | ATT&CK (heuristic) |
| --- | --- | --- | --- |
| ClickFix | 407 | 47 | — |
| cryptoscam | 108 | 5 | — |
| Kimsuky | 84 | 18 | — |
| Formbook | 57 | 16 | T1566.001, T1056.001, T1555, T1071.001, T1567 |
| AiTM | 29 | 13 | — |
| Vidar | 21 | 0 | T1555, T1071.001, T1567 |
| Remcos | 19 | 1 | T1566.001, T1547.001, T1056.001, T1113, T1071.001, T1573 |
| GuLoader | 12 | 4 | T1027, T1059.005, T1055, T1105 |
| ValleyRAT | 12 | 10 | — |
| infostealer | 10 | 3 | — |
| Cobalt Strike | 7 | 0 | T1071.001, T1573, T1055, T1059.001, T1105, T1090 |
| Mirai | 7 | 0 | T1498, T1071.001 |
| Sliver | 7 | 3 | T1071.001, T1573, T1090, T1055 |
| Unknown malware | 5 | 0 | — |
| Evilginx | 4 | 0 | — |
| MustangPanda | 4 | 0 | — |
| QakBot | 4 | 0 | T1566.001, T1204.002, T1055, T1071.001, T1105, T1027, T1041 |
| Mispadu | 3 | 3 | — |
| PHP2Shell | 3 | 0 | — |
| Xworm | 3 | 2 | — |

## ATT&CK coverage (heuristic)

| Technique | Name | Tactics | Indicators |
| --- | --- | --- | --- |
| T1566 | Phishing | initial-access | 18051 |
| T1566.002 | Spearphishing Link | initial-access | 18051 |
| T1071.001 | Web Protocols | command-and-control | 51998 |
| T1573 | Encrypted Channel | command-and-control | 6327 |
| T1555 | Credentials from Password Stores | credential-access | 179 |
| T1567 | Exfiltration Over Web Service | exfiltration | 179 |
| T1552.001 | Credentials In Files | credential-access | 122 |
| T1056.001 | Keylogging | collection, credential-access | 106 |
| T1486 | Data Encrypted for Impact | impact | 87 |
| T1490 | Inhibit System Recovery | impact | 87 |
| T1562.001 | Disable or Modify Tools | defense-evasion | 87 |
| T1566.001 | Spearphishing Attachment | initial-access | 82 |
| T1055 | Process Injection | defense-evasion, privilege-escalation | 31 |
| T1105 | Ingress Tool Transfer | command-and-control | 28 |
| T1547.001 | Registry Run Keys / Startup Folder | persistence, privilege-escalation | 20 |
| T1113 | Screen Capture | collection | 19 |
| T1027 | Obfuscated Files or Information | defense-evasion | 18 |
| T1204.002 | Malicious File | execution | 18 |
| T1090 | Proxy | command-and-control | 14 |
| T1059.005 | Visual Basic | execution | 13 |
| T1498 | Network Denial of Service | impact | 9 |
| T1059.001 | PowerShell | execution | 7 |
| T1041 | Exfiltration Over C2 Channel | exfiltration | 5 |

## Notable new indicators

| Indicator (defanged) | Type | Family | Sources | First seen | Confidence |
| --- | --- | --- | --- | --- | --- |
| [`hxxps://hsbcau[.]jrni[.]com/login`](https://www.virustotal.com/gui/search/https%3A%2F%2Fhsbcau.jrni.com%2Flogin) | url | — | openphish, tweetfeed | 2026-11-26T14:01:23Z | 70 |
| [`hxxps://php-intesasanpaolo-assistenza[.]wasmer[.]app/noaccount`](https://www.virustotal.com/gui/search/https%3A%2F%2Fphp-intesasanpaolo-assistenza.wasmer.app%2Fnoaccount) | url | — | openphish, tweetfeed | 2026-11-26T06:20:04Z | 70 |
| [`hxxps://bgbmail-gov[.]dgfiprotocolbd[.]workers[.]dev/login/?dhsfiourewjdfjgkfdgkldfjiorejfdjgfdgjkdfjgreioo=1`](https://www.virustotal.com/gui/search/https%3A%2F%2Fbgbmail-gov.dgfiprotocolbd.workers.dev%2Flogin%2F%3Fdhsfiourewjdfjgkfdgkldfjiorejfdjgfdgjkdfjgreioo%3D1) | url | — | openphish, tweetfeed | 2026-11-25T17:46:08Z | 70 |
| [`hxxps://f005[.]backblazeb2[.]com/file/0000055/SignintoXfinity[.]html`](https://www.virustotal.com/gui/search/https%3A%2F%2Ff005.backblazeb2.com%2Ffile%2F0000055%2FSignintoXfinity.html) | url | — | openphish, tweetfeed | 2026-11-23T02:02:14Z | 70 |
| [`hxxp://ns1[.]az/c6/alibaba/`](https://www.virustotal.com/gui/search/http%3A%2F%2Fns1.az%2Fc6%2Falibaba%2F) | url | — | openphish, tweetfeed | 2026-11-22T13:00:57Z | 70 |
| [`hxxps://www[.]roblox[.]ly/games/84833567598383/fight-on-a-baseplate?privateServerLinkCode=60606758548615559075198493138760`](https://www.virustotal.com/gui/search/https%3A%2F%2Fwww.roblox.ly%2Fgames%2F84833567598383%2Ffight-on-a-baseplate%3FprivateServerLinkCode%3D60606758548615559075198493138760) | url | — | openphish | — | 70 |
| [`hxxp://www[.]galeri-pemenang99[.]blogspot[.]com/`](https://www.virustotal.com/gui/search/http%3A%2F%2Fwww.galeri-pemenang99.blogspot.com%2F) | url | — | openphish | — | 70 |
| [`hxxps://facebooklogin123[.]blogspot[.]com/`](https://www.virustotal.com/gui/search/https%3A%2F%2Ffacebooklogin123.blogspot.com%2F) | url | — | openphish | — | 70 |
| [`hxxps://www[.]facebooklogin123[.]blogspot[.]com/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fwww.facebooklogin123.blogspot.com%2F) | url | — | openphish | — | 70 |
| [`hxxps://checkallyournotifications[.]vercel[.]app/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fcheckallyournotifications.vercel.app%2F) | url | — | openphish | — | 70 |
| [`hxxp://www[.]checkallyournotifications[.]vercel[.]app/`](https://www.virustotal.com/gui/search/http%3A%2F%2Fwww.checkallyournotifications.vercel.app%2F) | url | — | openphish | — | 70 |
| [`hxxp://app-kleinanzeigen[.]de/login[.]php?state=zcbj6I2k31dKKgrAsLVBwIVFufHtbl4d8Sxs0WIfQo`](https://www.virustotal.com/gui/search/http%3A%2F%2Fapp-kleinanzeigen.de%2Flogin.php%3Fstate%3Dzcbj6I2k31dKKgrAsLVBwIVFufHtbl4d8Sxs0WIfQo) | url | — | openphish | — | 70 |
| [`hxxp://app-kleinanzeigen[.]de/`](https://www.virustotal.com/gui/search/http%3A%2F%2Fapp-kleinanzeigen.de%2F) | url | — | openphish | — | 70 |
| [`hxxps://www[.]docaposteinfoar24[.]abrdns[.]com/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fwww.docaposteinfoar24.abrdns.com%2F) | url | — | openphish | — | 70 |
| [`hxxps://magazineluiza-blackfriday[.]vercel[.]app/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fmagazineluiza-blackfriday.vercel.app%2F) | url | — | openphish | — | 70 |
| [`hxxps://f005[.]backblazeb2[.]com/file/jufuhudu/index[.]html`](https://www.virustotal.com/gui/search/https%3A%2F%2Ff005.backblazeb2.com%2Ffile%2Fjufuhudu%2Findex.html) | url | — | openphish | — | 70 |
| [`hxxps://s[.]teamrv[.]homes/p/asb-pfq/jmencser/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fs.teamrv.homes%2Fp%2Fasb-pfq%2Fjmencser%2F) | url | — | openphish | — | 70 |
| [`hxxp://jnkf6x-vmgun2sg-yd4t-0lj0wb05-8etrg-eet71d66[.]pages[.]dev/`](https://www.virustotal.com/gui/search/http%3A%2F%2Fjnkf6x-vmgun2sg-yd4t-0lj0wb05-8etrg-eet71d66.pages.dev%2F) | url | — | openphish | — | 70 |
| [`hxxps://hadiahresmi-jkt648[.]blogspot[.]com/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fhadiahresmi-jkt648.blogspot.com%2F) | url | — | openphish | — | 70 |
| [`hxxp://wlwlwlwkonga[.]pages[.]dev/`](https://www.virustotal.com/gui/search/http%3A%2F%2Fwlwlwlwkonga.pages.dev%2F) | url | — | openphish | — | 70 |
| [`hxxp://roblox[.]rw/communities/322769214560/One-Time-YT`](https://www.virustotal.com/gui/search/http%3A%2F%2Froblox.rw%2Fcommunities%2F322769214560%2FOne-Time-YT) | url | — | openphish | — | 70 |
| [`hxxps://118462[.]xyz/BCP/login[.]html`](https://www.virustotal.com/gui/search/https%3A%2F%2F118462.xyz%2FBCP%2Flogin.html) | url | — | openphish | — | 70 |
| [`hxxps://www[.]facebookloginfriends[.]blogspot[.]com/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fwww.facebookloginfriends.blogspot.com%2F) | url | — | openphish | — | 70 |
| [`hxxps://alisacruise[.]com/public/uikits/js/images/transferwe`](https://www.virustotal.com/gui/search/https%3A%2F%2Falisacruise.com%2Fpublic%2Fuikits%2Fjs%2Fimages%2Ftransferwe) | url | — | openphish | — | 70 |
| [`hxxps://sin1[.]contabostorage[.]com/1138d2933bea4364a3f392f25fb77c62:client133798efvhcbjnczcchzkjcbbvkdfjvbldfbvkuvblvkerdviuv/Solution[.]fx[.]html`](https://www.virustotal.com/gui/search/https%3A%2F%2Fsin1.contabostorage.com%2F1138d2933bea4364a3f392f25fb77c62%3Aclient133798efvhcbjnczcchzkjcbbvkdfjvbldfbvkuvblvkerdviuv%2FSolution.fx.html) | url | — | openphish | — | 70 |
---

<sub>Generated by [threat-intel-pipeline](https://github.com/Enendugodwin/Threat-Intelligence-Platform) · Sources: URLhaus, Feodo Tracker, ThreatFox, Tor Project, AlienVault OTX · Indicators are defanged for safe display · Outputs: `dist/stix/bundle.json`, `dist/sigma/`, `dist/suricata/ti.rules`, `dist/iocs.csv`, `dist/tor/tor_nodes.txt` (published as the workflow artifact `threat-intel-output`).</sub>
