# Threat Intel Pulse — 2026-12-04

**Window:** last 7 days · **Generated:** 2026-12-04T08:04:39Z UTC

| Metric | Value |
| --- | --- |
| Indicators tracked | 68184 |
| New in window | 13418 |
| Malware families (annotated) | 20 |
| ATT&CK techniques (heuristic) | 23 |

## Feed health

| Feed | Indicators this run | Status |
| --- | --- | --- |
| feodo | 5 | ok |
| openphish | 300 | ok |
| circl | 314 | ok |
| tor | 10635 | ok |
| blocklist_de | 3000 | ok |
| binarydefense | 726 | ok |
| greensnow | 2000 | ok |
| phishing_army | 3000 | ok |
| et_compromised | 622 | ok |
| urlhaus_filter | 5000 | ok |
| tweetfeed | 1874 | ok |

## Indicators by type

| Type | Total | New |
| --- | --- | --- |
| ipv4 | 43616 | 7701 |
| url | 12841 | 4041 |
| domain | 7017 | 1261 |
| ipv6 | 3746 | 165 |
| sha256 | 787 | 222 |
| md5 | 177 | 28 |

## Tor relay / exit nodes

| Metric | Value |
| --- | --- |
| Nodes tracked | 13089 |
| Exit nodes | 2512 |
| Other relays | 10577 |
| New in window | 1019 |

Sample (20 of 13089, source: Tor Project Onionoo):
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
| ClickFix | 358 | 19 | — |
| Kimsuky | 76 | 0 | — |
| Formbook | 57 | 0 | T1566.001, T1056.001, T1555, T1071.001, T1567 |
| Vidar | 52 | 31 | T1555, T1071.001, T1567 |
| cryptoscam | 48 | 9 | — |
| AiTM | 21 | 0 | — |
| Remcos | 19 | 0 | T1566.001, T1547.001, T1056.001, T1113, T1071.001, T1573 |
| ValleyRAT | 12 | 0 | — |
| infostealer | 10 | 0 | — |
| Mirai | 7 | 0 | T1498, T1071.001 |
| Magecart | 6 | 6 | — |
| GuLoader | 4 | 4 | T1027, T1059.005, T1055, T1105 |
| MustangPanda | 4 | 0 | — |
| QakBot | 4 | 0 | T1566.001, T1204.002, T1055, T1071.001, T1105, T1027, T1041 |
| Sliver | 4 | 3 | T1071.001, T1573, T1090, T1055 |
| Cobalt Strike | 3 | 0 | T1071.001, T1573, T1055, T1059.001, T1105, T1090 |
| Mispadu | 3 | 0 | — |
| Unknown malware | 3 | 0 | — |
| Xworm | 3 | 0 | — |
| Evilginx | 2 | 0 | — |

## ATT&CK coverage (heuristic)

| Technique | Name | Tactics | Indicators |
| --- | --- | --- | --- |
| T1566 | Phishing | initial-access | 16745 |
| T1566.002 | Spearphishing Link | initial-access | 16745 |
| T1071.001 | Web Protocols | command-and-control | 50490 |
| T1573 | Encrypted Channel | command-and-control | 5577 |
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
| [`hxxps://sso-auth[.]com/E[.]twfJHicKjhI?/facebook_secure_account?id=759347502378427672987349826578129038123807394`](https://www.virustotal.com/gui/search/https%3A%2F%2Fsso-auth.com%2FE.twfJHicKjhI%3F%2Ffacebook_secure_account%3Fid%3D759347502378427672987349826578129038123807394) | url | — | openphish | — | 70 |
| [`hxxp://orego-six[.]vercel[.]app/`](https://www.virustotal.com/gui/search/http%3A%2F%2Forego-six.vercel.app%2F) | url | — | openphish | — | 70 |
| [`hxxp://bets365[.]tw/e-sport`](https://www.virustotal.com/gui/search/http%3A%2F%2Fbets365.tw%2Fe-sport) | url | — | openphish | — | 70 |
| [`hxxps://zd[.]lc/gk1YA`](https://www.virustotal.com/gui/search/https%3A%2F%2Fzd.lc%2Fgk1YA) | url | — | openphish | — | 70 |
| [`hxxp://app[.]sync-tangem[.]com/`](https://www.virustotal.com/gui/search/http%3A%2F%2Fapp.sync-tangem.com%2F) | url | — | openphish | — | 70 |
| [`hxxps://www[.]tekonpcket[.]pro/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fwww.tekonpcket.pro%2F) | url | — | openphish | — | 70 |
| [`hxxps://web-nickkoutrelakos-eco-178-unblock-permissioned-f27a9b-uniswap[.]vercel[.]app/portfolio/pools`](https://www.virustotal.com/gui/search/https%3A%2F%2Fweb-nickkoutrelakos-eco-178-unblock-permissioned-f27a9b-uniswap.vercel.app%2Fportfolio%2Fpools) | url | — | openphish | — | 70 |
| [`hxxps://umbrecali[.]pro/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fumbrecali.pro%2F) | url | — | openphish | — | 70 |
| [`hxxps://booking[.]3825[.]rest/1317092020`](https://www.virustotal.com/gui/search/https%3A%2F%2Fbooking.3825.rest%2F1317092020) | url | — | openphish | — | 70 |
| [`hxxps://ledger-live-login-access[.]pages[.]dev/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fledger-live-login-access.pages.dev%2F) | url | — | openphish | — | 70 |
| [`hxxps://is[.]gd/ZXODyf`](https://www.virustotal.com/gui/search/https%3A%2F%2Fis.gd%2FZXODyf) | url | — | openphish | — | 70 |
| [`hxxps://sp12ct-frensor-biz-zamdik-holvek[.]pages[.]dev/send_appeal_request`](https://www.virustotal.com/gui/search/https%3A%2F%2Fsp12ct-frensor-biz-zamdik-holvek.pages.dev%2Fsend_appeal_request) | url | — | openphish | — | 70 |
| [`hxxps://sp12ct-frensor-biz-zamdik-holvek[.]pages[.]dev/appeals/submit-appeal-form/return/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fsp12ct-frensor-biz-zamdik-holvek.pages.dev%2Fappeals%2Fsubmit-appeal-form%2Freturn%2F) | url | — | openphish | — | 70 |
| [`hxxps://dataserver-kappa[.]vercel[.]app/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fdataserver-kappa.vercel.app%2F) | url | — | openphish | — | 70 |
| [`hxxps://www[.]sso[.]bumbudapurkita[.]com/ilmu/hotelmanteo[.]html`](https://www.virustotal.com/gui/search/https%3A%2F%2Fwww.sso.bumbudapurkita.com%2Filmu%2Fhotelmanteo.html) | url | — | openphish | — | 70 |
| [`hxxps://sugosh1[.]github[.]io/Netflix_Landing-page_Clone/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fsugosh1.github.io%2FNetflix_Landing-page_Clone%2F) | url | — | openphish | — | 70 |
| [`hxxps://f1700qgk-4321[.]brs[.]devtunnels[.]ms/index[.]html?nombreUsuario=NBMIN`](https://www.virustotal.com/gui/search/https%3A%2F%2Ff1700qgk-4321.brs.devtunnels.ms%2Findex.html%3FnombreUsuario%3DNBMIN) | url | — | openphish | — | 70 |
| [`hxxps://netflis-gpt[.]netlify[.]app/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fnetflis-gpt.netlify.app%2F) | url | — | openphish | — | 70 |
| [`hxxps://metamask173[.]blogspot[.]com/2026/11/?m=1`](https://www.virustotal.com/gui/search/https%3A%2F%2Fmetamask173.blogspot.com%2F2026%2F11%2F%3Fm%3D1) | url | — | openphish | — | 70 |
| [`hxxps://gerentexgerenciador[.]online/sala_espera[.]php?id=b2eed445c7e06da4`](https://www.virustotal.com/gui/search/https%3A%2F%2Fgerentexgerenciador.online%2Fsala_espera.php%3Fid%3Db2eed445c7e06da4) | url | — | openphish | — | 70 |
| [`hxxps://xunxproccessooxx[.]com/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fxunxproccessooxx.com%2F) | url | — | openphish | — | 70 |
| [`hxxps://xfm31-z75-urmp-7tlst-07-10-2026-hh[.]pages[.]dev/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fxfm31-z75-urmp-7tlst-07-10-2026-hh.pages.dev%2F) | url | — | openphish | — | 70 |
| [`hxxps://5bxiv-ipj-cjiq-hgftl-07-10-2026-hh[.]pages[.]dev/`](https://www.virustotal.com/gui/search/https%3A%2F%2F5bxiv-ipj-cjiq-hgftl-07-10-2026-hh.pages.dev%2F) | url | — | openphish | — | 70 |
| [`hxxps://bn9mv-qiz-9axn-7j4op-07-10-2026-hh[.]pages[.]dev/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fbn9mv-qiz-9axn-7j4op-07-10-2026-hh.pages.dev%2F) | url | — | openphish | — | 70 |
---

<sub>Generated by [threat-intel-pipeline](https://github.com/Enendugodwin/Threat-Intelligence-Platform) · Sources: URLhaus, Feodo Tracker, ThreatFox, Tor Project, AlienVault OTX · Indicators are defanged for safe display · Outputs: `dist/stix/bundle.json`, `dist/sigma/`, `dist/suricata/ti.rules`, `dist/iocs.csv`, `dist/tor/tor_nodes.txt` (published as the workflow artifact `threat-intel-output`).</sub>
