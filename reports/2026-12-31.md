# Threat Intel Pulse — 2026-12-31

**Window:** last 7 days · **Generated:** 2026-12-31T20:01:43Z UTC

| Metric | Value |
| --- | --- |
| Indicators tracked | 69835 |
| New in window | 12671 |
| Malware families (annotated) | 20 |
| ATT&CK techniques (heuristic) | 23 |

## Feed health

| Feed | Indicators this run | Status |
| --- | --- | --- |
| feodo | 5 | ok |
| openphish | 300 | ok |
| circl | 314 | ok |
| tor | 10691 | ok |
| blocklist_de | 3000 | ok |
| binarydefense | 2000 | ok |
| greensnow | 2000 | ok |
| phishing_army | 3000 | ok |
| et_compromised | 1000 | ok |
| urlhaus_filter | 5000 | ok |
| tweetfeed | 1932 | ok |

## Indicators by type

| Type | Total | New |
| --- | --- | --- |
| ipv4 | 45712 | 7854 |
| url | 12055 | 3307 |
| domain | 7095 | 1086 |
| ipv6 | 3855 | 163 |
| sha256 | 868 | 195 |
| md5 | 250 | 66 |

## Tor relay / exit nodes

| Metric | Value |
| --- | --- |
| Nodes tracked | 13490 |
| Exit nodes | 2805 |
| Other relays | 10685 |
| New in window | 823 |

Sample (20 of 13490, source: Tor Project Onionoo):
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
- `102[.]130[.]113[.]9`

Full list: `dist/tor/tor_nodes.txt` (in the `threat-intel-output` workflow artifact).
## Top malware families

| Family | Indicators | New | ATT&CK (heuristic) |
| --- | --- | --- | --- |
| ClickFix | 245 | 60 | — |
| ValleyRAT | 122 | 26 | — |
| Magecart | 87 | 0 | — |
| Kimsuky | 36 | 0 | — |
| AiTM | 33 | 0 | — |
| cryptoscam | 18 | 0 | — |
| AsyncRAT | 15 | 0 | T1566.001, T1547.001, T1056.001, T1113, T1071.001 |
| DPRK | 9 | 0 | — |
| infostealer | 8 | 0 | — |
| Mirai | 6 | 0 | T1498, T1071.001 |
| PHP2Shell | 4 | 0 | — |
| QakBot | 4 | 0 | T1566.001, T1204.002, T1055, T1071.001, T1105, T1027, T1041 |
| Sliver | 4 | 3 | T1071.001, T1573, T1090, T1055 |
| CobaltStrike | 3 | 0 | — |
| VShell | 2 | 0 | — |
| Bashlite | 1 | 0 | — |
| Cobalt Strike | 1 | 0 | T1071.001, T1573, T1055, T1059.001, T1105, T1090 |
| Emotet | 1 | 0 | T1566.001, T1204.002, T1059.005, T1547.001, T1071.001, T1105, T1027 |
| Unknown malware | 1 | 0 | — |
| Xworm | 1 | 0 | — |

## ATT&CK coverage (heuristic)

| Technique | Name | Tactics | Indicators |
| --- | --- | --- | --- |
| T1566 | Phishing | initial-access | 14128 |
| T1566.002 | Spearphishing Link | initial-access | 14128 |
| T1071.001 | Web Protocols | command-and-control | 54716 |
| T1573 | Encrypted Channel | command-and-control | 5286 |
| T1056.001 | Keylogging | collection, credential-access | 178 |
| T1552.001 | Credentials In Files | credential-access | 165 |
| T1555 | Credentials from Password Stores | credential-access | 165 |
| T1567 | Exfiltration Over Web Service | exfiltration | 165 |
| T1486 | Data Encrypted for Impact | impact | 33 |
| T1490 | Inhibit System Recovery | impact | 33 |
| T1562.001 | Disable or Modify Tools | defense-evasion | 33 |
| T1566.001 | Spearphishing Attachment | initial-access | 21 |
| T1547.001 | Registry Run Keys / Startup Folder | persistence, privilege-escalation | 16 |
| T1113 | Screen Capture | collection | 15 |
| T1055 | Process Injection | defense-evasion, privilege-escalation | 10 |
| T1105 | Ingress Tool Transfer | command-and-control | 8 |
| T1498 | Network Denial of Service | impact | 8 |
| T1027 | Obfuscated Files or Information | defense-evasion | 6 |
| T1204.002 | Malicious File | execution | 6 |
| T1041 | Exfiltration Over C2 Channel | exfiltration | 5 |
| T1090 | Proxy | command-and-control | 5 |
| T1059.001 | PowerShell | execution | 1 |
| T1059.005 | Visual Basic | execution | 1 |

## Notable new indicators

| Indicator (defanged) | Type | Family | Sources | First seen | Confidence |
| --- | --- | --- | --- | --- | --- |
| [`hxxps://hasanjamali[.]ir/invitee/download[.]html`](https://www.virustotal.com/gui/search/https%3A%2F%2Fhasanjamali.ir%2Finvitee%2Fdownload.html) | url | — | openphish, tweetfeed | 2026-12-31T06:00:58Z | 70 |
| [`hxxps://hasanjamali[.]ir/invitee/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fhasanjamali.ir%2Finvitee%2F) | url | — | openphish, tweetfeed | 2026-12-31T02:57:35Z | 70 |
| [`hxxps://onixone[.]com[.]co/UPDATE/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fonixone.com.co%2FUPDATE%2F) | url | — | openphish, tweetfeed | 2026-12-29T04:00:48Z | 70 |
| [`hxxps://mail-cpec-gov-pk-2faregistration[.]pages[.]dev/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fmail-cpec-gov-pk-2faregistration.pages.dev%2F) | url | — | openphish | — | 70 |
| [`hxxps://syshub[.]com[.]au/?r=99e7ed2e-f0cd-4746-90b6-0d28d69e1995&rg=us`](https://www.virustotal.com/gui/search/https%3A%2F%2Fsyshub.com.au%2F%3Fr%3D99e7ed2e-f0cd-4746-90b6-0d28d69e1995%26rg%3Dus) | url | — | openphish | — | 70 |
| [`hxxp://mrityunjaydeepak[.]github[.]io/Netflix_Clone_css_javascript_html[.]github[.]io`](https://www.virustotal.com/gui/search/http%3A%2F%2Fmrityunjaydeepak.github.io%2FNetflix_Clone_css_javascript_html.github.io) | url | — | openphish | — | 70 |
| [`hxxps://signin[.]broker/E[.]BMr3kd_TpfzU?/link?url=d42cf86bz535433d4918f6725dca3821r_348756293`](https://www.virustotal.com/gui/search/https%3A%2F%2Fsignin.broker%2FE.BMr3kd_TpfzU%3F%2Flink%3Furl%3Dd42cf86bz535433d4918f6725dca3821r_348756293) | url | — | openphish | — | 70 |
| [`hxxps://www[.]ysguie-mai384903l[.]surge[.]sh/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fwww.ysguie-mai384903l.surge.sh%2F) | url | — | openphish | — | 70 |
| [`hxxps://xin365nn[.]cc:8443/index[.]html`](https://www.virustotal.com/gui/search/https%3A%2F%2Fxin365nn.cc%3A8443%2Findex.html) | url | — | openphish | — | 70 |
| [`hxxps://www[.]roblox[.]et/users/5392218533/profile`](https://www.virustotal.com/gui/search/https%3A%2F%2Fwww.roblox.et%2Fusers%2F5392218533%2Fprofile) | url | — | openphish | — | 70 |
| [`hxxps://ns5033919[.]ip-148-113-213[.]net/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fns5033919.ip-148-113-213.net%2F) | url | — | openphish | — | 70 |
| [`hxxp://wallet-audit[.]vercel[.]app/`](https://www.virustotal.com/gui/search/http%3A%2F%2Fwallet-audit.vercel.app%2F) | url | — | openphish | — | 70 |
| [`hxxps://terqelo-mpt-fanmavi-u8c1ra65[.]pages[.]dev/thn-yjm-uio-lkh?welcome=1325932737262667&stt=1325932737262667&name_stt=Vite%20%26%20S%C3%BBr%20224appeals%2Fsubmit-appeal-form%2Freturn%2F/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fterqelo-mpt-fanmavi-u8c1ra65.pages.dev%2Fthn-yjm-uio-lkh%3Fwelcome%3D1325932737262667%26stt%3D1325932737262667%26name_stt%3DVite%2520%2526%2520S%25C3%25BBr%2520224appeals%252Fsubmit-appeal-form%252Freturn%252F%2F) | url | — | openphish | — | 70 |
| [`hxxps://www[.]roblox[.]ss/users/1946433177/profile[.]`](https://www.virustotal.com/gui/search/https%3A%2F%2Fwww.roblox.ss%2Fusers%2F1946433177%2Fprofile.) | url | — | openphish | — | 70 |
| [`hxxps://s[.]team-ys[.]cc/p/sst-cgj/pfsaclhu`](https://www.virustotal.com/gui/search/https%3A%2F%2Fs.team-ys.cc%2Fp%2Fsst-cgj%2Fpfsaclhu) | url | — | openphish | — | 70 |
| [`hxxps://gh-z5h8mq4lf-8mh[.]pages[.]dev/gh-z5h8mq4lf/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fgh-z5h8mq4lf-8mh.pages.dev%2Fgh-z5h8mq4lf%2F) | url | — | openphish | — | 70 |
| [`hxxps://auth-gstage-identify[.]click/youtube/apploginlight/?landingId=calendly`](https://www.virustotal.com/gui/search/https%3A%2F%2Fauth-gstage-identify.click%2Fyoutube%2Fapploginlight%2F%3FlandingId%3Dcalendly) | url | — | openphish | — | 70 |
| [`hxxps://r28r99mf[.]mr2dr[.]com/chat-proxy/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fr28r99mf.mr2dr.com%2Fchat-proxy%2F) | url | — | openphish | — | 70 |
| [`hxxps://wa-verinest[.]com/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fwa-verinest.com%2F) | url | — | openphish | — | 70 |
| [`hxxps://differentiation-complexification-c6fd[.]90527901[.]workers[.]dev/analysis_workspace/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fdifferentiation-complexification-c6fd.90527901.workers.dev%2Fanalysis_workspace%2F) | url | — | openphish | — | 70 |
| [`hxxps://support-wallet-ledger-live-logincdn[.]vercel[.]app/ledger%20form/verify[.]html`](https://www.virustotal.com/gui/search/https%3A%2F%2Fsupport-wallet-ledger-live-logincdn.vercel.app%2Fledger%2520form%2Fverify.html) | url | — | openphish | — | 70 |
| [`hxxps://differentiation-complexification-c6fd[.]90527901[.]workers[.]dev/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fdifferentiation-complexification-c6fd.90527901.workers.dev%2F) | url | — | openphish | — | 70 |
| [`hxxps://support-wallet-ledger-live-login-cd-lyart[.]vercel[.]app/ledger%20form/verify[.]html`](https://www.virustotal.com/gui/search/https%3A%2F%2Fsupport-wallet-ledger-live-login-cd-lyart.vercel.app%2Fledger%2520form%2Fverify.html) | url | — | openphish | — | 70 |
| [`hxxps://help-ledger-live-login-wallet-suppo-two[.]vercel[.]app/ledger%20form/verify[.]html`](https://www.virustotal.com/gui/search/https%3A%2F%2Fhelp-ledger-live-login-wallet-suppo-two.vercel.app%2Fledger%2520form%2Fverify.html) | url | — | openphish | — | 70 |
| [`hxxps://www[.]borderclick[.]com/BC/media/Borderclick/Files/tiktok-2026_2[.]html`](https://www.virustotal.com/gui/search/https%3A%2F%2Fwww.borderclick.com%2FBC%2Fmedia%2FBorderclick%2FFiles%2Ftiktok-2026_2.html) | url | — | openphish | — | 70 |
---

<sub>Generated by [threat-intel-pipeline](https://github.com/Enendugodwin/Threat-Intelligence-Platform) · Sources: URLhaus, Feodo Tracker, ThreatFox, Tor Project, AlienVault OTX · Indicators are defanged for safe display · Outputs: `dist/stix/bundle.json`, `dist/sigma/`, `dist/suricata/ti.rules`, `dist/iocs.csv`, `dist/tor/tor_nodes.txt` (published as the workflow artifact `threat-intel-output`).</sub>
