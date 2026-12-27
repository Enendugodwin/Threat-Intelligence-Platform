# Threat Intel Pulse — 2026-12-27

**Window:** last 7 days · **Generated:** 2026-12-27T22:30:48Z UTC

| Metric | Value |
| --- | --- |
| Indicators tracked | 70169 |
| New in window | 13060 |
| Malware families (annotated) | 20 |
| ATT&CK techniques (heuristic) | 23 |

## Feed health

| Feed | Indicators this run | Status |
| --- | --- | --- |
| feodo | 5 | ok |
| openphish | 273 | ok |
| circl | 314 | ok |
| tor | 10673 | ok |
| blocklist_de | 3000 | ok |
| binarydefense | 2000 | ok |
| greensnow | 1964 | ok |
| phishing_army | 3000 | ok |
| et_compromised | 1000 | ok |
| urlhaus_filter | 5000 | ok |
| tweetfeed | 2412 | ok |

## Indicators by type

| Type | Total | New |
| --- | --- | --- |
| ipv4 | 45603 | 7633 |
| url | 12330 | 3950 |
| domain | 7242 | 1113 |
| ipv6 | 3848 | 119 |
| sha256 | 921 | 190 |
| md5 | 225 | 55 |

## Tor relay / exit nodes

| Metric | Value |
| --- | --- |
| Nodes tracked | 13562 |
| Exit nodes | 2798 |
| Other relays | 10764 |
| New in window | 750 |

Sample (20 of 13562, source: Tor Project Onionoo):
- `1[.]161[.]139[.]48`
- `1[.]248[.]96[.]163`
- `1[.]34[.]44[.]234`
- `100[.]1[.]157[.]102`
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
- `101[.]186[.]183[.]53`
- `101[.]55[.]125[.]10`
- `102[.]130[.]113[.]29`
- `102[.]130[.]113[.]30`
- `102[.]130[.]113[.]42`

Full list: `dist/tor/tor_nodes.txt` (in the `threat-intel-output` workflow artifact).
## Top malware families

| Family | Indicators | New | ATT&CK (heuristic) |
| --- | --- | --- | --- |
| ClickFix | 207 | 19 | — |
| ValleyRAT | 96 | 19 | — |
| Magecart | 91 | 0 | — |
| cryptoscam | 43 | 0 | — |
| Kimsuky | 36 | 2 | — |
| AiTM | 33 | 4 | — |
| AsyncRAT | 15 | 0 | T1566.001, T1547.001, T1056.001, T1113, T1071.001 |
| infostealer | 13 | 8 | — |
| DPRK | 9 | 0 | — |
| Mirai | 6 | 0 | T1498, T1071.001 |
| Vidar | 6 | 0 | T1555, T1071.001, T1567 |
| PHP2Shell | 4 | 0 | — |
| QakBot | 4 | 0 | T1566.001, T1204.002, T1055, T1071.001, T1105, T1027, T1041 |
| CobaltStrike | 3 | 0 | — |
| Unknown malware | 2 | 0 | — |
| VShell | 2 | 0 | — |
| Bashlite | 1 | 0 | — |
| Cobalt Strike | 1 | 0 | T1071.001, T1573, T1055, T1059.001, T1105, T1090 |
| Emotet | 1 | 0 | T1566.001, T1204.002, T1059.005, T1547.001, T1071.001, T1105, T1027 |
| Sliver | 1 | 0 | T1071.001, T1573, T1090, T1055 |

## ATT&CK coverage (heuristic)

| Technique | Name | Tactics | Indicators |
| --- | --- | --- | --- |
| T1566 | Phishing | initial-access | 14772 |
| T1566.002 | Spearphishing Link | initial-access | 14772 |
| T1071.001 | Web Protocols | command-and-control | 54362 |
| T1573 | Encrypted Channel | command-and-control | 5623 |
| T1552.001 | Credentials In Files | credential-access | 184 |
| T1555 | Credentials from Password Stores | credential-access | 184 |
| T1567 | Exfiltration Over Web Service | exfiltration | 184 |
| T1056.001 | Keylogging | collection, credential-access | 164 |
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
| [`hxxps://www[.]roblox[.]com[.]ss/users/7052906203/profile`](https://www.virustotal.com/gui/search/https%3A%2F%2Fwww.roblox.com.ss%2Fusers%2F7052906203%2Fprofile) | url | — | openphish | — | 70 |
| [`hxxps://support-wallet-ledger-live-login-cd-five[.]vercel[.]app/ledger%20form/index[.]html`](https://www.virustotal.com/gui/search/https%3A%2F%2Fsupport-wallet-ledger-live-login-cd-five.vercel.app%2Fledger%2520form%2Findex.html) | url | — | openphish | — | 70 |
| [`hxxps://tetes-air[.]pages[.]dev/product-reviews/B0DG4WZZPV/ref=acr_dp_hist_5?ie=UTF8&filterByStar=five_star&reviewerType=all_reviews/`](https://www.virustotal.com/gui/search/https%3A%2F%2Ftetes-air.pages.dev%2Fproduct-reviews%2FB0DG4WZZPV%2Fref%3Dacr_dp_hist_5%3Fie%3DUTF8%26filterByStar%3Dfive_star%26reviewerType%3Dall_reviews%2F) | url | — | openphish | — | 70 |
| [`hxxps://tetes-air[.]pages[.]dev/dp/B0CP31QS6R?ref=MarsFS_KINDLE_rs/`](https://www.virustotal.com/gui/search/https%3A%2F%2Ftetes-air.pages.dev%2Fdp%2FB0CP31QS6R%3Fref%3DMarsFS_KINDLE_rs%2F) | url | — | openphish | — | 70 |
| [`hxxps://tetes-air[.]pages[.]dev/dp/B085Q2ZF1X?ref=MarsFS_eero_ccc/`](https://www.virustotal.com/gui/search/https%3A%2F%2Ftetes-air.pages.dev%2Fdp%2FB085Q2ZF1X%3Fref%3DMarsFS_eero_ccc%2F) | url | — | openphish | — | 70 |
| [`hxxps://1561airway[.]com/~aplceukc`](https://www.virustotal.com/gui/search/https%3A%2F%2F1561airway.com%2F~aplceukc) | url | — | openphish | — | 70 |
| [`hxxps://from[.]bride-whatsapp[.]com[.]cn/`](https://www.virustotal.com/gui/search/https%3A%2F%2Ffrom.bride-whatsapp.com.cn%2F) | url | — | openphish | — | 70 |
| [`hxxps://www[.]roblox[.]com[.]ss/users/5169171171/profile`](https://www.virustotal.com/gui/search/https%3A%2F%2Fwww.roblox.com.ss%2Fusers%2F5169171171%2Fprofile) | url | — | openphish | — | 70 |
| [`hxxps://srv133457[.]seohost[.]com[.]pl/net/app/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fsrv133457.seohost.com.pl%2Fnet%2Fapp%2F) | url | — | openphish | — | 70 |
| [`hxxps://s[.]team-kf[.]cc/p/sst-cgj/hweqtsbl`](https://www.virustotal.com/gui/search/https%3A%2F%2Fs.team-kf.cc%2Fp%2Fsst-cgj%2Fhweqtsbl) | url | — | openphish | — | 70 |
| [`hxxp://bet365361[.]vip/`](https://www.virustotal.com/gui/search/http%3A%2F%2Fbet365361.vip%2F) | url | — | openphish | — | 70 |
| [`hxxps://suivienlignech[.]info/lkco2e6xj9`](https://www.virustotal.com/gui/search/https%3A%2F%2Fsuivienlignech.info%2Flkco2e6xj9) | url | — | openphish | — | 70 |
| [`hxxp://du4gsgbfjyzpa[.]cloudfront[.]net/`](https://www.virustotal.com/gui/search/http%3A%2F%2Fdu4gsgbfjyzpa.cloudfront.net%2F) | url | — | openphish | — | 70 |
| [`hxxp://url4084[.]muncha[.]com/ls/click?upn=u001[.]kU0tSZc1CWFpvSz3XQgXTyVvfHDBYdg0tfISzOe2JhI-2F1CLNw6-2BSdDBS2mEhg4VU-VtB_qCGpc9Zk9Yvb0x6Swq3ez84EHCm94kdzS4-2FQQOkKtEDfK7dhx6uFDj0MIGbRXsKRBZ15iuyHoOpz00zpvR4ploIakLeyTIl5fJOwYzyZW0d8SOpthrLcE-2BwFhdAaumNzwRmKXBTss-2FeJLS0FB5FOzAQM3Auqr3kPzUtCFAYRcURcBChEaaUrEsobzeZG3sUvWhgkT-2BrAXpYEfAEw1Q3AJA-3D-3D`](https://www.virustotal.com/gui/search/http%3A%2F%2Furl4084.muncha.com%2Fls%2Fclick%3Fupn%3Du001.kU0tSZc1CWFpvSz3XQgXTyVvfHDBYdg0tfISzOe2JhI-2F1CLNw6-2BSdDBS2mEhg4VU-VtB_qCGpc9Zk9Yvb0x6Swq3ez84EHCm94kdzS4-2FQQOkKtEDfK7dhx6uFDj0MIGbRXsKRBZ15iuyHoOpz00zpvR4ploIakLeyTIl5fJOwYzyZW0d8SOpthrLcE-2BwFhdAaumNzwRmKXBTss-2FeJLS0FB5FOzAQM3Auqr3kPzUtCFAYRcURcBChEaaUrEsobzeZG3sUvWhgkT-2BrAXpYEfAEw1Q3AJA-3D-3D) | url | — | openphish | — | 70 |
| [`hxxp://xfinity-signin-page-102500[.]weeblysite[.]com/`](https://www.virustotal.com/gui/search/http%3A%2F%2Fxfinity-signin-page-102500.weeblysite.com%2F) | url | — | openphish | — | 70 |
| [`hxxp://www[.]pasffg[.]weebly[.]com/`](https://www.virustotal.com/gui/search/http%3A%2F%2Fwww.pasffg.weebly.com%2F) | url | — | openphish | — | 70 |
| [`hxxps://www[.]register-facebook[.]blogspot[.]com/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fwww.register-facebook.blogspot.com%2F) | url | — | openphish | — | 70 |
| [`hxxps://www[.]roblox[.]com[.]pt/users/666301220246/profile`](https://www.virustotal.com/gui/search/https%3A%2F%2Fwww.roblox.com.pt%2Fusers%2F666301220246%2Fprofile) | url | — | openphish | — | 70 |
| [`hxxp://new-web-netcoins[.]square[.]site/`](https://www.virustotal.com/gui/search/http%3A%2F%2Fnew-web-netcoins.square.site%2F) | url | — | openphish | — | 70 |
| [`hxxps://www[.]i-instagram[.]pl/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fwww.i-instagram.pl%2F) | url | — | openphish | — | 70 |
| [`hxxps://missiramshahzadi9-code[.]github[.]io/netflix-clone-/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fmissiramshahzadi9-code.github.io%2Fnetflix-clone-%2F) | url | — | openphish | — | 70 |
| [`hxxps://facechatting[.]github[.]io/facebackv[.]com/`](https://www.virustotal.com/gui/search/https%3A%2F%2Ffacechatting.github.io%2Ffacebackv.com%2F) | url | — | openphish | — | 70 |
| [`hxxps://program-26[.]my[.]id/pasti/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fprogram-26.my.id%2Fpasti%2F) | url | — | openphish | — | 70 |
| [`hxxps://4t523efeo-szmzpvnihl-5db39txn-5507wdhv93[.]pages[.]dev/`](https://www.virustotal.com/gui/search/https%3A%2F%2F4t523efeo-szmzpvnihl-5db39txn-5507wdhv93.pages.dev%2F) | url | — | openphish | — | 70 |
| [`hxxp://54454649-nx5c7elgux-hnigiutfz-3272315102[.]pages[.]dev/`](https://www.virustotal.com/gui/search/http%3A%2F%2F54454649-nx5c7elgux-hnigiutfz-3272315102.pages.dev%2F) | url | — | openphish | — | 70 |
---

<sub>Generated by [threat-intel-pipeline](https://github.com/Enendugodwin/Threat-Intelligence-Platform) · Sources: URLhaus, Feodo Tracker, ThreatFox, Tor Project, AlienVault OTX · Indicators are defanged for safe display · Outputs: `dist/stix/bundle.json`, `dist/sigma/`, `dist/suricata/ti.rules`, `dist/iocs.csv`, `dist/tor/tor_nodes.txt` (published as the workflow artifact `threat-intel-output`).</sub>
