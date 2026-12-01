# Threat Intel Pulse — 2026-12-01

**Window:** last 7 days · **Generated:** 2026-12-01T02:45:35Z UTC

| Metric | Value |
| --- | --- |
| Indicators tracked | 69498 |
| New in window | 13242 |
| Malware families (annotated) | 20 |
| ATT&CK techniques (heuristic) | 23 |

## Feed health

| Feed | Indicators this run | Status |
| --- | --- | --- |
| feodo | 5 | ok |
| openphish | 300 | ok |
| circl | 314 | ok |
| tor | 10537 | ok |
| blocklist_de | 3000 | ok |
| binarydefense | 464 | ok |
| greensnow | 2000 | ok |
| phishing_army | 3000 | ok |
| et_compromised | 586 | ok |
| urlhaus_filter | 5000 | ok |
| tweetfeed | 1397 | ok |

## Indicators by type

| Type | Total | New |
| --- | --- | --- |
| ipv4 | 43603 | 7513 |
| url | 13746 | 4143 |
| domain | 7422 | 1140 |
| ipv6 | 3803 | 173 |
| sha256 | 748 | 234 |
| md5 | 176 | 39 |

## Tor relay / exit nodes

| Metric | Value |
| --- | --- |
| Nodes tracked | 13242 |
| Exit nodes | 2488 |
| Other relays | 10754 |
| New in window | 1012 |

Sample (20 of 13242, source: Tor Project Onionoo):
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
| ClickFix | 345 | 35 | — |
| Kimsuky | 84 | 6 | — |
| cryptoscam | 58 | 9 | — |
| Formbook | 57 | 16 | T1566.001, T1056.001, T1555, T1071.001, T1567 |
| AiTM | 29 | 13 | — |
| Vidar | 28 | 7 | T1555, T1071.001, T1567 |
| Remcos | 19 | 0 | T1566.001, T1547.001, T1056.001, T1113, T1071.001, T1573 |
| GuLoader | 12 | 4 | T1027, T1059.005, T1055, T1105 |
| ValleyRAT | 12 | 10 | — |
| infostealer | 10 | 3 | — |
| Mirai | 7 | 0 | T1498, T1071.001 |
| MustangPanda | 4 | 0 | — |
| QakBot | 4 | 0 | T1566.001, T1204.002, T1055, T1071.001, T1105, T1027, T1041 |
| Sliver | 4 | 3 | T1071.001, T1573, T1090, T1055 |
| Cobalt Strike | 3 | 0 | T1071.001, T1573, T1055, T1059.001, T1105, T1090 |
| Mispadu | 3 | 0 | — |
| Unknown malware | 3 | 0 | — |
| Xworm | 3 | 2 | — |
| Evilginx | 2 | 0 | — |
| Hookbot | 2 | 2 | — |

## ATT&CK coverage (heuristic)

| Technique | Name | Tactics | Indicators |
| --- | --- | --- | --- |
| T1566 | Phishing | initial-access | 18121 |
| T1566.002 | Spearphishing Link | initial-access | 18121 |
| T1071.001 | Web Protocols | command-and-control | 50453 |
| T1573 | Encrypted Channel | command-and-control | 5487 |
| T1555 | Credentials from Password Stores | credential-access | 177 |
| T1567 | Exfiltration Over Web Service | exfiltration | 177 |
| T1552.001 | Credentials In Files | credential-access | 117 |
| T1056.001 | Keylogging | collection, credential-access | 105 |
| T1486 | Data Encrypted for Impact | impact | 82 |
| T1490 | Inhibit System Recovery | impact | 82 |
| T1562.001 | Disable or Modify Tools | defense-evasion | 82 |
| T1566.001 | Spearphishing Attachment | initial-access | 82 |
| T1055 | Process Injection | defense-evasion, privilege-escalation | 24 |
| T1105 | Ingress Tool Transfer | command-and-control | 22 |
| T1547.001 | Registry Run Keys / Startup Folder | persistence, privilege-escalation | 20 |
| T1113 | Screen Capture | collection | 19 |
| T1027 | Obfuscated Files or Information | defense-evasion | 18 |
| T1204.002 | Malicious File | execution | 18 |
| T1059.005 | Visual Basic | execution | 13 |
| T1498 | Network Denial of Service | impact | 9 |
| T1090 | Proxy | command-and-control | 7 |
| T1041 | Exfiltration Over C2 Channel | exfiltration | 5 |
| T1059.001 | PowerShell | execution | 3 |

## Notable new indicators

| Indicator (defanged) | Type | Family | Sources | First seen | Confidence |
| --- | --- | --- | --- | --- | --- |
| [`hxxp://apple-supportt[.]click/isignesp[.]php`](https://www.virustotal.com/gui/search/http%3A%2F%2Fapple-supportt.click%2Fisignesp.php) | url | — | openphish, tweetfeed | 2026-11-29T08:00:41Z | 70 |
| [`hxxps://hsbcau[.]jrni[.]com/login`](https://www.virustotal.com/gui/search/https%3A%2F%2Fhsbcau.jrni.com%2Flogin) | url | — | openphish, tweetfeed | 2026-11-26T14:01:23Z | 70 |
| [`hxxps://php-intesasanpaolo-assistenza[.]wasmer[.]app/noaccount`](https://www.virustotal.com/gui/search/https%3A%2F%2Fphp-intesasanpaolo-assistenza.wasmer.app%2Fnoaccount) | url | — | openphish, tweetfeed | 2026-11-26T06:20:04Z | 70 |
| [`hxxps://bgbmail-gov[.]dgfiprotocolbd[.]workers[.]dev/login/?dhsfiourewjdfjgkfdgkldfjiorejfdjgfdgjkdfjgreioo=1`](https://www.virustotal.com/gui/search/https%3A%2F%2Fbgbmail-gov.dgfiprotocolbd.workers.dev%2Flogin%2F%3Fdhsfiourewjdfjgkfdgkldfjiorejfdjgfdgjkdfjgreioo%3D1) | url | — | openphish, tweetfeed | 2026-11-25T17:46:08Z | 70 |
| [`hxxps://www[.]belepes-telekom-hu[.]vh22325[.]vh[.]net[.]pl/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fwww.belepes-telekom-hu.vh22325.vh.net.pl%2F) | url | — | openphish | — | 70 |
| [`hxxps://belepes-telekom-hu[.]vh22325[.]vh[.]net[.]pl/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fbelepes-telekom-hu.vh22325.vh.net.pl%2F) | url | — | openphish | — | 70 |
| [`hxxp://id2140[.]business-support-partner[.]com/`](https://www.virustotal.com/gui/search/http%3A%2F%2Fid2140.business-support-partner.com%2F) | url | — | openphish | — | 70 |
| [`hxxp://dan-san2006[.]github[.]io/Netflix_gt`](https://www.virustotal.com/gui/search/http%3A%2F%2Fdan-san2006.github.io%2FNetflix_gt) | url | — | openphish | — | 70 |
| [`hxxps://ephemeral-squirrel-f84ee4[.]netlify[.]app/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fephemeral-squirrel-f84ee4.netlify.app%2F) | url | — | openphish | — | 70 |
| [`hxxp://id2138[.]business-support-partner[.]com/`](https://www.virustotal.com/gui/search/http%3A%2F%2Fid2138.business-support-partner.com%2F) | url | — | openphish | — | 70 |
| [`hxxp://hotelbs[.]websiteseguro[.]com/css/outl0ok/true/login/aces[.]php`](https://www.virustotal.com/gui/search/http%3A%2F%2Fhotelbs.websiteseguro.com%2Fcss%2Foutl0ok%2Ftrue%2Flogin%2Faces.php) | url | — | openphish | — | 70 |
| [`hxxps://sso-auth[.]com/E[.]bGYjM2SvWMNs4g?/facebook_secure_account?id=759347502378427672987349826578129038123807394`](https://www.virustotal.com/gui/search/https%3A%2F%2Fsso-auth.com%2FE.bGYjM2SvWMNs4g%3F%2Ffacebook_secure_account%3Fid%3D759347502378427672987349826578129038123807394) | url | — | openphish | — | 70 |
| [`hxxps://www[.]madethis[.]website/s/35ejwgy8/#tanum@f96bf19569d402cd21ad3f3e989b16c183b7[.]com`](https://www.virustotal.com/gui/search/https%3A%2F%2Fwww.madethis.website%2Fs%2F35ejwgy8%2F%23tanum%40f96bf19569d402cd21ad3f3e989b16c183b7.com) | url | — | openphish | — | 70 |
| [`hxxp://raeward-mymidasbuy[.]de5[.]net/`](https://www.virustotal.com/gui/search/http%3A%2F%2Fraeward-mymidasbuy.de5.net%2F) | url | — | openphish | — | 70 |
| [`hxxp://ifps62-458rn4tdu-arcadawebapps2[.]vercel[.]app/`](https://www.virustotal.com/gui/search/http%3A%2F%2Fifps62-458rn4tdu-arcadawebapps2.vercel.app%2F) | url | — | openphish | — | 70 |
| [`hxxp://netflix-clonepractice[.]vercel[.]app/`](https://www.virustotal.com/gui/search/http%3A%2F%2Fnetflix-clonepractice.vercel.app%2F) | url | — | openphish | — | 70 |
| [`hxxp://c1t77f-kehr8a7q8-arcadawebapps2[.]vercel[.]app/`](https://www.virustotal.com/gui/search/http%3A%2F%2Fc1t77f-kehr8a7q8-arcadawebapps2.vercel.app%2F) | url | — | openphish | — | 70 |
| [`hxxps://www[.]notflix-azure[.]vercel[.]app/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fwww.notflix-azure.vercel.app%2F) | url | — | openphish | — | 70 |
| [`hxxp://ifps62-ag1rcrr19-arcadawebapps2[.]vercel[.]app/`](https://www.virustotal.com/gui/search/http%3A%2F%2Fifps62-ag1rcrr19-arcadawebapps2.vercel.app%2F) | url | — | openphish | — | 70 |
| [`hxxp://netflix-clone-update-brown[.]vercel[.]app/`](https://www.virustotal.com/gui/search/http%3A%2F%2Fnetflix-clone-update-brown.vercel.app%2F) | url | — | openphish | — | 70 |
| [`hxxps://www[.]b35r[.]com/fish/61`](https://www.virustotal.com/gui/search/https%3A%2F%2Fwww.b35r.com%2Ffish%2F61) | url | — | openphish | — | 70 |
| [`hxxp://squeeth-uniswap[.]netlify[.]app/`](https://www.virustotal.com/gui/search/http%3A%2F%2Fsqueeth-uniswap.netlify.app%2F) | url | — | openphish | — | 70 |
| [`hxxp://facebook-ic[.]blogspot[.]com/?m=1`](https://www.virustotal.com/gui/search/http%3A%2F%2Ffacebook-ic.blogspot.com%2F%3Fm%3D1) | url | — | openphish | — | 70 |
| [`hxxps://klonex-ploko-b8c210-wplm-hfbb[.]pages[.]dev/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fklonex-ploko-b8c210-wplm-hfbb.pages.dev%2F) | url | — | openphish | — | 70 |
| [`hxxp://interface-4sv[.]pages[.]dev/`](https://www.virustotal.com/gui/search/http%3A%2F%2Finterface-4sv.pages.dev%2F) | url | — | openphish | — | 70 |
---

<sub>Generated by [threat-intel-pipeline](https://github.com/Enendugodwin/Threat-Intelligence-Platform) · Sources: URLhaus, Feodo Tracker, ThreatFox, Tor Project, AlienVault OTX · Indicators are defanged for safe display · Outputs: `dist/stix/bundle.json`, `dist/sigma/`, `dist/suricata/ti.rules`, `dist/iocs.csv`, `dist/tor/tor_nodes.txt` (published as the workflow artifact `threat-intel-output`).</sub>
