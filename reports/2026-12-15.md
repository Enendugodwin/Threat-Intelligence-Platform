# Threat Intel Pulse — 2026-12-15

**Window:** last 7 days · **Generated:** 2026-12-15T14:13:07Z UTC

| Metric | Value |
| --- | --- |
| Indicators tracked | 68570 |
| New in window | 14172 |
| Malware families (annotated) | 20 |
| ATT&CK techniques (heuristic) | 23 |

## Feed health

| Feed | Indicators this run | Status |
| --- | --- | --- |
| feodo | 5 | ok |
| openphish | 300 | ok |
| circl | 314 | ok |
| tor | 10730 | ok |
| blocklist_de | 3000 | ok |
| binarydefense | 691 | ok |
| greensnow | 1986 | ok |
| phishing_army | 3000 | ok |
| et_compromised | 1000 | ok |
| urlhaus_filter | 5000 | ok |
| tweetfeed | 2698 | ok |

## Indicators by type

| Type | Total | New |
| --- | --- | --- |
| ipv4 | 44441 | 8392 |
| url | 11983 | 3816 |
| domain | 7173 | 1371 |
| ipv6 | 3830 | 225 |
| sha256 | 945 | 281 |
| md5 | 198 | 87 |

## Tor relay / exit nodes

| Metric | Value |
| --- | --- |
| Nodes tracked | 13553 |
| Exit nodes | 2766 |
| Other relays | 10787 |
| New in window | 1228 |

Sample (20 of 13553, source: Tor Project Onionoo):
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
| ClickFix | 236 | 12 | — |
| ValleyRAT | 77 | 63 | — |
| Magecart | 76 | 70 | — |
| Kimsuky | 74 | 34 | — |
| cryptoscam | 49 | 6 | — |
| Vidar | 37 | 0 | T1555, T1071.001, T1567 |
| Formbook | 16 | 0 | T1566.001, T1056.001, T1555, T1071.001, T1567 |
| AsyncRAT | 15 | 15 | T1566.001, T1547.001, T1056.001, T1113, T1071.001 |
| AiTM | 13 | 0 | — |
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
| T1566 | Phishing | initial-access | 15041 |
| T1566.002 | Spearphishing Link | initial-access | 15041 |
| T1071.001 | Web Protocols | command-and-control | 52510 |
| T1573 | Encrypted Channel | command-and-control | 5546 |
| T1555 | Credentials from Password Stores | credential-access | 126 |
| T1567 | Exfiltration Over Web Service | exfiltration | 126 |
| T1056.001 | Keylogging | collection, credential-access | 117 |
| T1552.001 | Credentials In Files | credential-access | 107 |
| T1566.001 | Spearphishing Attachment | initial-access | 41 |
| T1486 | Data Encrypted for Impact | impact | 30 |
| T1490 | Inhibit System Recovery | impact | 30 |
| T1562.001 | Disable or Modify Tools | defense-evasion | 30 |
| T1547.001 | Registry Run Keys / Startup Folder | persistence, privilege-escalation | 20 |
| T1113 | Screen Capture | collection | 19 |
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
| [`hxxps://qomirel[.]shop/ric/index[.]html`](https://www.virustotal.com/gui/search/https%3A%2F%2Fqomirel.shop%2Fric%2Findex.html) | url | — | openphish, tweetfeed | 2026-12-15T10:03:49Z | 70 |
| [`hxxps://cloudtahoe[.]cloud/pool[.]html`](https://www.virustotal.com/gui/search/https%3A%2F%2Fcloudtahoe.cloud%2Fpool.html) | url | — | openphish, tweetfeed | 2026-12-14T04:35:53Z | 70 |
| [`hxxps://orientethanol[.]com/htlm/linkedin[.]html`](https://www.virustotal.com/gui/search/https%3A%2F%2Forientethanol.com%2Fhtlm%2Flinkedin.html) | url | — | openphish, tweetfeed | 2026-12-13T06:01:13Z | 70 |
| [`hxxps://bombaygoldanddiamonds[.]com/homepage/drctpadobe[.]html`](https://www.virustotal.com/gui/search/https%3A%2F%2Fbombaygoldanddiamonds.com%2Fhomepage%2Fdrctpadobe.html) | url | — | openphish, tweetfeed | 2026-12-09T12:01:34Z | 70 |
| [`hxxps://computadorasbuenas[.]com[.]mx/img/p/1/linkedinEN[.]html`](https://www.virustotal.com/gui/search/https%3A%2F%2Fcomputadorasbuenas.com.mx%2Fimg%2Fp%2F1%2FlinkedinEN.html) | url | — | openphish | — | 70 |
| [`hxxp://www[.]data-synchronization[.]vercel[.]app/`](https://www.virustotal.com/gui/search/http%3A%2F%2Fwww.data-synchronization.vercel.app%2F) | url | — | openphish | — | 70 |
| [`hxxp://id1063[.]media-agency-manage[.]com/`](https://www.virustotal.com/gui/search/http%3A%2F%2Fid1063.media-agency-manage.com%2F) | url | — | openphish | — | 70 |
| [`hxxp://netflix-azerbaycan[.]vercel[.]app/`](https://www.virustotal.com/gui/search/http%3A%2F%2Fnetflix-azerbaycan.vercel.app%2F) | url | — | openphish | — | 70 |
| [`hxxp://www[.]todo--facebook[.]blogspot[.]com/`](https://www.virustotal.com/gui/search/http%3A%2F%2Fwww.todo--facebook.blogspot.com%2F) | url | — | openphish | — | 70 |
| [`hxxp://www[.]netflix-clone-rho-three-49[.]vercel[.]app/`](https://www.virustotal.com/gui/search/http%3A%2F%2Fwww.netflix-clone-rho-three-49.vercel.app%2F) | url | — | openphish | — | 70 |
| [`hxxp://invite[.]greenseedcare[.]com/Iphone/`](https://www.virustotal.com/gui/search/http%3A%2F%2Finvite.greenseedcare.com%2FIphone%2F) | url | — | openphish | — | 70 |
| [`hxxps://clone01[.]netlify[.]app/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fclone01.netlify.app%2F) | url | — | openphish | — | 70 |
| [`hxxp://nepropertymanagement[.]d2gu61dwu7u5ix[.]amplifyapp[.]com/`](https://www.virustotal.com/gui/search/http%3A%2F%2Fnepropertymanagement.d2gu61dwu7u5ix.amplifyapp.com%2F) | url | — | openphish | — | 70 |
| [`hxxps://www[.]messenger-clone-xi[.]vercel[.]app/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fwww.messenger-clone-xi.vercel.app%2F) | url | — | openphish | — | 70 |
| [`hxxp://messenger-clone-xi[.]vercel[.]app/`](https://www.virustotal.com/gui/search/http%3A%2F%2Fmessenger-clone-xi.vercel.app%2F) | url | — | openphish | — | 70 |
| [`hxxps://messenger-clone-kappa[.]vercel[.]app/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fmessenger-clone-kappa.vercel.app%2F) | url | — | openphish | — | 70 |
| [`hxxp://www[.]messenger-clone-kappa[.]vercel[.]app/`](https://www.virustotal.com/gui/search/http%3A%2F%2Fwww.messenger-clone-kappa.vercel.app%2F) | url | — | openphish | — | 70 |
| [`hxxps://znjmbwv[.]pages[.]dev/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fznjmbwv.pages.dev%2F) | url | — | openphish | — | 70 |
| [`hxxps://www[.]roblox[.]et/users/3836786822/profile`](https://www.virustotal.com/gui/search/https%3A%2F%2Fwww.roblox.et%2Fusers%2F3836786822%2Fprofile) | url | — | openphish | — | 70 |
| [`hxxps://metamask-docs-fbv47wj26-consensys-ddffed67[.]vercel[.]app/embedded-wallets/sdk/android`](https://www.virustotal.com/gui/search/https%3A%2F%2Fmetamask-docs-fbv47wj26-consensys-ddffed67.vercel.app%2Fembedded-wallets%2Fsdk%2Fandroid) | url | — | openphish | — | 70 |
| [`hxxps://metamask-docs-fbv47wj26-consensys-ddffed67[.]vercel[.]app/embedded-wallets/sdk/react-native`](https://www.virustotal.com/gui/search/https%3A%2F%2Fmetamask-docs-fbv47wj26-consensys-ddffed67.vercel.app%2Fembedded-wallets%2Fsdk%2Freact-native) | url | — | openphish | — | 70 |
| [`hxxps://metamask-docs-fbv47wj26-consensys-ddffed67[.]vercel[.]app/agent-wallet/reference/commands`](https://www.virustotal.com/gui/search/https%3A%2F%2Fmetamask-docs-fbv47wj26-consensys-ddffed67.vercel.app%2Fagent-wallet%2Freference%2Fcommands) | url | — | openphish | — | 70 |
| [`hxxps://metamask-docs-fbv47wj26-consensys-ddffed67[.]vercel[.]app/agent-wallet`](https://www.virustotal.com/gui/search/https%3A%2F%2Fmetamask-docs-fbv47wj26-consensys-ddffed67.vercel.app%2Fagent-wallet) | url | — | openphish | — | 70 |
| [`hxxps://metamask-docs-fbv47wj26-consensys-ddffed67[.]vercel[.]app/tutorials/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fmetamask-docs-fbv47wj26-consensys-ddffed67.vercel.app%2Ftutorials%2F) | url | — | openphish | — | 70 |
| [`hxxps://u[.]gy/www-roblox-com-user-41239451225-profile`](https://www.virustotal.com/gui/search/https%3A%2F%2Fu.gy%2Fwww-roblox-com-user-41239451225-profile) | url | — | openphish | — | 70 |
---

<sub>Generated by [threat-intel-pipeline](https://github.com/Enendugodwin/Threat-Intelligence-Platform) · Sources: URLhaus, Feodo Tracker, ThreatFox, Tor Project, AlienVault OTX · Indicators are defanged for safe display · Outputs: `dist/stix/bundle.json`, `dist/sigma/`, `dist/suricata/ti.rules`, `dist/iocs.csv`, `dist/tor/tor_nodes.txt` (published as the workflow artifact `threat-intel-output`).</sub>
