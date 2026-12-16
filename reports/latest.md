# Threat Intel Pulse — 2026-12-16

**Window:** last 7 days · **Generated:** 2026-12-16T08:44:00Z UTC

| Metric | Value |
| --- | --- |
| Indicators tracked | 68084 |
| New in window | 14620 |
| Malware families (annotated) | 20 |
| ATT&CK techniques (heuristic) | 23 |

## Feed health

| Feed | Indicators this run | Status |
| --- | --- | --- |
| feodo | 5 | ok |
| openphish | 300 | ok |
| circl | 314 | ok |
| tor | 10706 | ok |
| blocklist_de | 3000 | ok |
| binarydefense | 1106 | ok |
| greensnow | 2000 | ok |
| phishing_army | 3000 | ok |
| et_compromised | 1000 | ok |
| urlhaus_filter | 5000 | ok |
| tweetfeed | 2266 | ok |

## Indicators by type

| Type | Total | New |
| --- | --- | --- |
| ipv4 | 44442 | 8967 |
| url | 11644 | 3740 |
| domain | 7070 | 1334 |
| ipv6 | 3799 | 226 |
| sha256 | 925 | 275 |
| md5 | 204 | 78 |

## Tor relay / exit nodes

| Metric | Value |
| --- | --- |
| Nodes tracked | 13467 |
| Exit nodes | 2763 |
| Other relays | 10704 |
| New in window | 1239 |

Sample (20 of 13467, source: Tor Project Onionoo):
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
| ClickFix | 139 | 14 | — |
| Magecart | 80 | 12 | — |
| ValleyRAT | 77 | 63 | — |
| Kimsuky | 65 | 34 | — |
| cryptoscam | 44 | 6 | — |
| Vidar | 37 | 0 | T1555, T1071.001, T1567 |
| Formbook | 16 | 0 | T1566.001, T1056.001, T1555, T1071.001, T1567 |
| AsyncRAT | 15 | 15 | T1566.001, T1547.001, T1056.001, T1113, T1071.001 |
| AiTM | 13 | 0 | — |
| DPRK | 8 | 8 | — |
| Mirai | 6 | 0 | T1498, T1071.001 |
| infostealer | 5 | 0 | — |
| GuLoader | 4 | 0 | T1027, T1059.005, T1055, T1105 |
| QakBot | 4 | 0 | T1566.001, T1204.002, T1055, T1071.001, T1105, T1027, T1041 |
| Sliver | 4 | 0 | T1071.001, T1573, T1090, T1055 |
| Cobalt Strike | 3 | 0 | T1071.001, T1573, T1055, T1059.001, T1105, T1090 |
| CobaltStrike | 3 | 3 | — |
| Mispadu | 3 | 0 | — |
| Xworm | 3 | 0 | — |
| Hookbot | 2 | 0 | — |

## ATT&CK coverage (heuristic)

| Technique | Name | Tactics | Indicators |
| --- | --- | --- | --- |
| T1566 | Phishing | initial-access | 14645 |
| T1566.002 | Spearphishing Link | initial-access | 14645 |
| T1071.001 | Web Protocols | command-and-control | 52438 |
| T1573 | Encrypted Channel | command-and-control | 5741 |
| T1056.001 | Keylogging | collection, credential-access | 130 |
| T1555 | Credentials from Password Stores | credential-access | 124 |
| T1567 | Exfiltration Over Web Service | exfiltration | 124 |
| T1552.001 | Credentials In Files | credential-access | 105 |
| T1566.001 | Spearphishing Attachment | initial-access | 38 |
| T1486 | Data Encrypted for Impact | impact | 29 |
| T1490 | Inhibit System Recovery | impact | 29 |
| T1562.001 | Disable or Modify Tools | defense-evasion | 29 |
| T1547.001 | Registry Run Keys / Startup Folder | persistence, privilege-escalation | 17 |
| T1055 | Process Injection | defense-evasion, privilege-escalation | 16 |
| T1113 | Screen Capture | collection | 16 |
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
| [`hxxp://e2protection[.]com/ups/DHL_MultiLang2026/track/track[.]php`](https://www.virustotal.com/gui/search/http%3A%2F%2Fe2protection.com%2Fups%2FDHL_MultiLang2026%2Ftrack%2Ftrack.php) | url | — | openphish | — | 70 |
| [`hxxps://zolpixal[.]com/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fzolpixal.com%2F) | url | — | openphish | — | 70 |
| [`hxxps://frequent-approach-976984[.]framer[.]app/`](https://www.virustotal.com/gui/search/https%3A%2F%2Ffrequent-approach-976984.framer.app%2F) | url | — | openphish | — | 70 |
| [`hxxps://mjdiscord[.]aigcsight[.]com/developers/build`](https://www.virustotal.com/gui/search/https%3A%2F%2Fmjdiscord.aigcsight.com%2Fdevelopers%2Fbuild) | url | — | openphish | — | 70 |
| [`hxxps://tracking[.]cleverhandy-nl[.]com/view/?r=47477122924517790&lid=4129290&pm_ln=13`](https://www.virustotal.com/gui/search/https%3A%2F%2Ftracking.cleverhandy-nl.com%2Fview%2F%3Fr%3D47477122924517790%26lid%3D4129290%26pm_ln%3D13) | url | — | openphish | — | 70 |
| [`hxxps://tracking[.]cleverhandy-nl[.]com/red[.]php?r=47477122924517790&lid=4129290&ln=13`](https://www.virustotal.com/gui/search/https%3A%2F%2Ftracking.cleverhandy-nl.com%2Fred.php%3Fr%3D47477122924517790%26lid%3D4129290%26ln%3D13) | url | — | openphish | — | 70 |
| [`hxxps://zh[.]bian-binance[.]cn/zh-hans/cn/index[.]html`](https://www.virustotal.com/gui/search/https%3A%2F%2Fzh.bian-binance.cn%2Fzh-hans%2Fcn%2Findex.html) | url | — | openphish | — | 70 |
| [`hxxps://www[.]ew-uniswap[.]vercel[.]app/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fwww.ew-uniswap.vercel.app%2F) | url | — | openphish | — | 70 |
| [`hxxps://connect-xfnityaccountsummary[.]help/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fconnect-xfnityaccountsummary.help%2F) | url | — | openphish | — | 70 |
| [`hxxps://icloud[.]1n8-cw0[.]com/`](https://www.virustotal.com/gui/search/https%3A%2F%2Ficloud.1n8-cw0.com%2F) | url | — | openphish | — | 70 |
| [`hxxps://login[.]vpn-service[.]ch/portal/session/authorize?client_id=4765445b-32c6-49b0-83e6-1d93765276ca&redirect_uri=https%3A%2F%2Fofficehome[.]vpn-service[.]ch%2Flandingv2&response_type=code%20id_token&scope=openid%20profile%20https%3A%2F%2Fofficehome[.]vpn-service[.]ch%2Fv2%2FOfficeHome[.]All&response_mode=form_post&nonce=639323523097949210[.]NzVkMTY3YWItZGEzNS00YzQ0LWE0YmQtY2ZjNjRmYjRkYzQ0NjQxNzg3NjctOWU1Mi00ZTRkLWJiYmYtMjRmMjVhNWUxNWU0&ui_locales=en-US&mkt=en-US&client-request-id=3be38e95-cbbd-4e2b-a711-838ffb2ddc8a&siwa=1&siwg=1&state=U9Z86xAg0yr7Ym-l8UI0EsQaj5Ao4qmy26egjvUUWgzzbvrLEn8Dod-3B2wHGcu50TF0yO3EqkdZZXaC5X1IVRStERUMtl5m2fSdPlcyQ_eSwIqmkPVpE0oa-BHFFTBr9alg1kMnx9Q_XW-aiUU0SC1sz0VjFJ8-mLBIfiPjCR7AAJrLPf1U7rA5ma586dWUBPgTWyN10t2KZZruYB4ky_jnbE-iYSYSJzUCOVcWB9svMyZ8RZm1yVa_Ng2RgOhqv9PpahThA6IpZKZSDyZkIb18a3bp7dUHwtafunxcYJ_MpVwApna5g4C2iWhunPuy8qXVwsLCzfX7i3TOMuTb21t0VFA4NUEYbJBo8G5D_r4X4vJiNjN47uuSctRA8N-Z2Zg0zwLXMDswyzPCb02dKSMgzQF8GnjPbNQB5-7PGO46WnDT2849lm0xDM9vXzyI&x-client-SKU=ID_NET8_0&x-client-ver=8[.]16[.]0[.]0`](https://www.virustotal.com/gui/search/https%3A%2F%2Flogin.vpn-service.ch%2Fportal%2Fsession%2Fauthorize%3Fclient_id%3D4765445b-32c6-49b0-83e6-1d93765276ca%26redirect_uri%3Dhttps%253A%252F%252Fofficehome.vpn-service.ch%252Flandingv2%26response_type%3Dcode%2520id_token%26scope%3Dopenid%2520profile%2520https%253A%252F%252Fofficehome.vpn-service.ch%252Fv2%252FOfficeHome.All%26response_mode%3Dform_post%26nonce%3D639323523097949210.NzVkMTY3YWItZGEzNS00YzQ0LWE0YmQtY2ZjNjRmYjRkYzQ0NjQxNzg3NjctOWU1Mi00ZTRkLWJiYmYtMjRmMjVhNWUxNWU0%26ui_locales%3Den-US%26mkt%3Den-US%26client-request-id%3D3be38e95-cbbd-4e2b-a711-838ffb2ddc8a%26siwa%3D1%26siwg%3D1%26state%3DU9Z86xAg0yr7Ym-l8UI0EsQaj5Ao4qmy26egjvUUWgzzbvrLEn8Dod-3B2wHGcu50TF0yO3EqkdZZXaC5X1IVRStERUMtl5m2fSdPlcyQ_eSwIqmkPVpE0oa-BHFFTBr9alg1kMnx9Q_XW-aiUU0SC1sz0VjFJ8-mLBIfiPjCR7AAJrLPf1U7rA5ma586dWUBPgTWyN10t2KZZruYB4ky_jnbE-iYSYSJzUCOVcWB9svMyZ8RZm1yVa_Ng2RgOhqv9PpahThA6IpZKZSDyZkIb18a3bp7dUHwtafunxcYJ_MpVwApna5g4C2iWhunPuy8qXVwsLCzfX7i3TOMuTb21t0VFA4NUEYbJBo8G5D_r4X4vJiNjN47uuSctRA8N-Z2Zg0zwLXMDswyzPCb02dKSMgzQF8GnjPbNQB5-7PGO46WnDT2849lm0xDM9vXzyI%26x-client-SKU%3DID_NET8_0%26x-client-ver%3D8.16.0.0) | url | — | openphish | — | 70 |
| [`hxxp://login[.]vpn-service[.]ch/`](https://www.virustotal.com/gui/search/http%3A%2F%2Flogin.vpn-service.ch%2F) | url | — | openphish | — | 70 |
| [`hxxp://mailerserve-104458[.]square[.]site/`](https://www.virustotal.com/gui/search/http%3A%2F%2Fmailerserve-104458.square.site%2F) | url | — | openphish | — | 70 |
| [`hxxps://www[.]1avpc1-intelligence-agentic-models[.]vercel[.]app/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fwww.1avpc1-intelligence-agentic-models.vercel.app%2F) | url | — | openphish | — | 70 |
| [`hxxps://6y6hg-e2b-6jd6-h52dy-03122026-aa[.]pages[.]dev/`](https://www.virustotal.com/gui/search/https%3A%2F%2F6y6hg-e2b-6jd6-h52dy-03122026-aa.pages.dev%2F) | url | — | openphish | — | 70 |
| [`hxxps://ripple-bank-nine[.]vercel[.]app/register`](https://www.virustotal.com/gui/search/https%3A%2F%2Fripple-bank-nine.vercel.app%2Fregister) | url | — | openphish | — | 70 |
| [`hxxps://www[.]info-shopee617[.]blogspot[.]com/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fwww.info-shopee617.blogspot.com%2F) | url | — | openphish | — | 70 |
| [`hxxps://ct002365[.]tw1[.]ru/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fct002365.tw1.ru%2F) | url | — | openphish | — | 70 |
| [`hxxp://kolbosi[.]cfd/`](https://www.virustotal.com/gui/search/http%3A%2F%2Fkolbosi.cfd%2F) | url | — | openphish | — | 70 |
| [`hxxp://rulzari-mavkumo-veldani[.]pages[.]dev/`](https://www.virustotal.com/gui/search/http%3A%2F%2Frulzari-mavkumo-veldani.pages.dev%2F) | url | — | openphish | — | 70 |
| [`hxxp://www[.]netflix-clown-blush[.]vercel[.]app/`](https://www.virustotal.com/gui/search/http%3A%2F%2Fwww.netflix-clown-blush.vercel.app%2F) | url | — | openphish | — | 70 |
---

<sub>Generated by [threat-intel-pipeline](https://github.com/Enendugodwin/Threat-Intelligence-Platform) · Sources: URLhaus, Feodo Tracker, ThreatFox, Tor Project, AlienVault OTX · Indicators are defanged for safe display · Outputs: `dist/stix/bundle.json`, `dist/sigma/`, `dist/suricata/ti.rules`, `dist/iocs.csv`, `dist/tor/tor_nodes.txt` (published as the workflow artifact `threat-intel-output`).</sub>
