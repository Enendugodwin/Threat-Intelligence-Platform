# Threat Intel Pulse — 2026-12-14

**Window:** last 7 days · **Generated:** 2026-12-14T14:34:35Z UTC

| Metric | Value |
| --- | --- |
| Indicators tracked | 68499 |
| New in window | 13818 |
| Malware families (annotated) | 20 |
| ATT&CK techniques (heuristic) | 23 |

## Feed health

| Feed | Indicators this run | Status |
| --- | --- | --- |
| feodo | 5 | ok |
| openphish | 300 | ok |
| circl | 314 | ok |
| tor | 10710 | ok |
| blocklist_de | 3000 | ok |
| binarydefense | 1727 | ok |
| greensnow | 2000 | ok |
| phishing_army | 3000 | ok |
| et_compromised | 1000 | ok |
| urlhaus_filter | 5000 | ok |
| tweetfeed | 2625 | ok |

## Indicators by type

| Type | Total | New |
| --- | --- | --- |
| ipv4 | 44488 | 8203 |
| url | 11915 | 3744 |
| domain | 7172 | 1311 |
| ipv6 | 3817 | 206 |
| sha256 | 923 | 281 |
| md5 | 184 | 73 |

## Tor relay / exit nodes

| Metric | Value |
| --- | --- |
| Nodes tracked | 13536 |
| Exit nodes | 2751 |
| Other relays | 10785 |
| New in window | 1156 |

Sample (20 of 13536, source: Tor Project Onionoo):
- `1[.]161[.]139[.]48`
- `1[.]248[.]96[.]163`
- `1[.]34[.]44[.]234`
- `100[.]1[.]157[.]102`
- `100[.]12[.]167[.]245`
- `100[.]2[.]63[.]41`
- `100[.]35[.]68[.]51`
- `100[.]35[.]77[.]36`
- `100[.]42[.]29[.]161`
- `100[.]42[.]29[.]162`
- `100[.]42[.]29[.]163`
- `100[.]8[.]164[.]103`
- `100[.]8[.]53[.]245`
- `101[.]182[.]237[.]6`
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
| ClickFix | 237 | 16 | — |
| Magecart | 76 | 70 | — |
| Kimsuky | 72 | 30 | — |
| ValleyRAT | 68 | 54 | — |
| cryptoscam | 49 | 10 | — |
| Vidar | 37 | 0 | T1555, T1071.001, T1567 |
| AiTM | 21 | 0 | — |
| Formbook | 16 | 0 | T1566.001, T1056.001, T1555, T1071.001, T1567 |
| AsyncRAT | 13 | 13 | T1566.001, T1547.001, T1056.001, T1113, T1071.001 |
| DPRK | 8 | 8 | — |
| Mirai | 6 | 0 | T1498, T1071.001 |
| infostealer | 5 | 0 | — |
| GuLoader | 4 | 0 | T1027, T1059.005, T1055, T1105 |
| MustangPanda | 4 | 0 | — |
| QakBot | 4 | 0 | T1566.001, T1204.002, T1055, T1071.001, T1105, T1027, T1041 |
| Remcos | 4 | 0 | T1566.001, T1547.001, T1056.001, T1113, T1071.001, T1573 |
| Sliver | 4 | 0 | T1071.001, T1573, T1090, T1055 |
| Cobalt Strike | 3 | 0 | T1071.001, T1573, T1055, T1059.001, T1105, T1090 |
| CobaltStrike | 3 | 3 | — |
| Mispadu | 3 | 0 | — |

## ATT&CK coverage (heuristic)

| Technique | Name | Tactics | Indicators |
| --- | --- | --- | --- |
| T1566 | Phishing | initial-access | 15087 |
| T1566.002 | Spearphishing Link | initial-access | 15087 |
| T1071.001 | Web Protocols | command-and-control | 52432 |
| T1573 | Encrypted Channel | command-and-control | 5721 |
| T1555 | Credentials from Password Stores | credential-access | 126 |
| T1567 | Exfiltration Over Web Service | exfiltration | 126 |
| T1056.001 | Keylogging | collection, credential-access | 115 |
| T1552.001 | Credentials In Files | credential-access | 107 |
| T1566.001 | Spearphishing Attachment | initial-access | 39 |
| T1486 | Data Encrypted for Impact | impact | 30 |
| T1490 | Inhibit System Recovery | impact | 30 |
| T1562.001 | Disable or Modify Tools | defense-evasion | 30 |
| T1547.001 | Registry Run Keys / Startup Folder | persistence, privilege-escalation | 18 |
| T1113 | Screen Capture | collection | 17 |
| T1055 | Process Injection | defense-evasion, privilege-escalation | 16 |
| T1105 | Ingress Tool Transfer | command-and-control | 14 |
| T1027 | Obfuscated Files or Information | defense-evasion | 10 |
| T1204.002 | Malicious File | execution | 10 |
| T1498 | Network Denial of Service | impact | 8 |
| T1090 | Proxy | command-and-control | 7 |
| T1041 | Exfiltration Over C2 Channel | exfiltration | 5 |
| T1059.005 | Visual Basic | execution | 5 |
| T1059.001 | PowerShell | execution | 3 |

## Notable new indicators

| Indicator (defanged) | Type | Family | Sources | First seen | Confidence |
| --- | --- | --- | --- | --- | --- |
| [`hxxps://cloudtahoe[.]cloud/pool[.]html`](https://www.virustotal.com/gui/search/https%3A%2F%2Fcloudtahoe.cloud%2Fpool.html) | url | — | openphish, tweetfeed | 2026-12-14T04:35:53Z | 70 |
| [`hxxps://orientethanol[.]com/htlm/linkedin[.]html`](https://www.virustotal.com/gui/search/https%3A%2F%2Forientethanol.com%2Fhtlm%2Flinkedin.html) | url | — | openphish, tweetfeed | 2026-12-13T06:01:13Z | 70 |
| [`hxxps://bombaygoldanddiamonds[.]com/homepage/drctpadobe[.]html`](https://www.virustotal.com/gui/search/https%3A%2F%2Fbombaygoldanddiamonds.com%2Fhomepage%2Fdrctpadobe.html) | url | — | openphish, tweetfeed | 2026-12-09T12:01:34Z | 70 |
| [`hxxps://readable-works-198325[.]framer[.]app/`](https://www.virustotal.com/gui/search/https%3A%2F%2Freadable-works-198325.framer.app%2F) | url | — | openphish | — | 70 |
| [`hxxps://booking-confirmation301472app[.]online/723804961`](https://www.virustotal.com/gui/search/https%3A%2F%2Fbooking-confirmation301472app.online%2F723804961) | url | — | openphish | — | 70 |
| [`hxxp://www[.]netflix-update[.]employmentlawyerlongisland[.]com/`](https://www.virustotal.com/gui/search/http%3A%2F%2Fwww.netflix-update.employmentlawyerlongisland.com%2F) | url | — | openphish | — | 70 |
| [`hxxp://ledgerpro-download[.]pages[.]dev/`](https://www.virustotal.com/gui/search/http%3A%2F%2Fledgerpro-download.pages.dev%2F) | url | — | openphish | — | 70 |
| [`hxxps://bip-39[.]top/update/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fbip-39.top%2Fupdate%2F) | url | — | openphish | — | 70 |
| [`hxxps://bip-39[.]top/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fbip-39.top%2F) | url | — | openphish | — | 70 |
| [`hxxps://devmaazcodes[.]github[.]io/netflix-clone-html-css`](https://www.virustotal.com/gui/search/https%3A%2F%2Fdevmaazcodes.github.io%2Fnetflix-clone-html-css) | url | — | openphish | — | 70 |
| [`hxxps://gemini-login-account[.]gitbook[.]io/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fgemini-login-account.gitbook.io%2F) | url | — | openphish | — | 70 |
| [`hxxps://valid365identidd[.]fwh[.]is/?i=1`](https://www.virustotal.com/gui/search/https%3A%2F%2Fvalid365identidd.fwh.is%2F%3Fi%3D1) | url | — | openphish | — | 70 |
| [`hxxps://nationwide-settlements-claims-document[.]antonina-korenha[.]workers[.]dev/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fnationwide-settlements-claims-document.antonina-korenha.workers.dev%2F) | url | — | openphish | — | 70 |
| [`hxxps://www402-www0402[.]pages[.]dev/help/contact/848852106326583`](https://www.virustotal.com/gui/search/https%3A%2F%2Fwww402-www0402.pages.dev%2Fhelp%2Fcontact%2F848852106326583) | url | — | openphish | — | 70 |
| [`hxxps://bijageeclaphe[.]beget[.]app/amazon/login[.]php`](https://www.virustotal.com/gui/search/https%3A%2F%2Fbijageeclaphe.beget.app%2Famazon%2Flogin.php) | url | — | openphish | — | 70 |
| [`hxxps://invalidation-findings-f99e[.]s3380[.]workers[.]dev/Verify_Resource_Association/`](https://www.virustotal.com/gui/search/https%3A%2F%2Finvalidation-findings-f99e.s3380.workers.dev%2FVerify_Resource_Association%2F) | url | — | openphish | — | 70 |
| [`hxxps://www[.]lp[.]grouptopservice[.]com[.]br/dob/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fwww.lp.grouptopservice.com.br%2Fdob%2F) | url | — | openphish | — | 70 |
| [`hxxps://gebyarshopee739[.]blogspot[.]com/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fgebyarshopee739.blogspot.com%2F) | url | — | openphish | — | 70 |
| [`hxxps://geimini-zlognw[.]gitbook[.]io/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fgeimini-zlognw.gitbook.io%2F) | url | — | openphish | — | 70 |
| [`hxxps://142cee2[.]xelasiz[.]at/referal/chatop27f2[.]php`](https://www.virustotal.com/gui/search/https%3A%2F%2F142cee2.xelasiz.at%2Freferal%2Fchatop27f2.php) | url | — | openphish | — | 70 |
| [`hxxps://bernhard-opitz-proposal-3dv59[.]ondigitalocean[.]app/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fbernhard-opitz-proposal-3dv59.ondigitalocean.app%2F) | url | — | openphish | — | 70 |
| [`hxxp://www[.]uspusdelivery[.]com/`](https://www.virustotal.com/gui/search/http%3A%2F%2Fwww.uspusdelivery.com%2F) | url | — | openphish | — | 70 |
| [`hxxp://cosafile-somo[.]wasmer[.]app/`](https://www.virustotal.com/gui/search/http%3A%2F%2Fcosafile-somo.wasmer.app%2F) | url | — | openphish | — | 70 |
| [`hxxps://shopee758[.]blogspot[.]com/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fshopee758.blogspot.com%2F) | url | — | openphish | — | 70 |
| [`hxxps://choto[.]co/qvypg2pa`](https://www.virustotal.com/gui/search/https%3A%2F%2Fchoto.co%2Fqvypg2pa) | url | — | openphish | — | 70 |
---

<sub>Generated by [threat-intel-pipeline](https://github.com/Enendugodwin/Threat-Intelligence-Platform) · Sources: URLhaus, Feodo Tracker, ThreatFox, Tor Project, AlienVault OTX · Indicators are defanged for safe display · Outputs: `dist/stix/bundle.json`, `dist/sigma/`, `dist/suricata/ti.rules`, `dist/iocs.csv`, `dist/tor/tor_nodes.txt` (published as the workflow artifact `threat-intel-output`).</sub>
