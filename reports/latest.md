# Threat Intel Pulse — 2026-12-02

**Window:** last 7 days · **Generated:** 2026-12-02T03:09:07Z UTC

| Metric | Value |
| --- | --- |
| Indicators tracked | 69004 |
| New in window | 13345 |
| Malware families (annotated) | 20 |
| ATT&CK techniques (heuristic) | 23 |

## Feed health

| Feed | Indicators this run | Status |
| --- | --- | --- |
| feodo | 5 | ok |
| openphish | 300 | ok |
| circl | 314 | ok |
| tor | 10556 | ok |
| blocklist_de | 3000 | ok |
| binarydefense | 829 | ok |
| greensnow | 2000 | ok |
| phishing_army | 3000 | ok |
| et_compromised | 577 | ok |
| urlhaus_filter | 5000 | ok |
| tweetfeed | 1264 | ok |

## Indicators by type

| Type | Total | New |
| --- | --- | --- |
| ipv4 | 43804 | 7732 |
| url | 13487 | 4098 |
| domain | 7002 | 1074 |
| ipv6 | 3800 | 174 |
| sha256 | 750 | 236 |
| md5 | 161 | 31 |

## Tor relay / exit nodes

| Metric | Value |
| --- | --- |
| Nodes tracked | 13232 |
| Exit nodes | 2496 |
| Other relays | 10736 |
| New in window | 1036 |

Sample (20 of 13232, source: Tor Project Onionoo):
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
| Kimsuky | 84 | 4 | — |
| Formbook | 57 | 16 | T1566.001, T1056.001, T1555, T1071.001, T1567 |
| Vidar | 52 | 31 | T1555, T1071.001, T1567 |
| cryptoscam | 43 | 9 | — |
| AiTM | 21 | 13 | — |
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
| Hookbot | 2 | 2 | — |

## ATT&CK coverage (heuristic)

| Technique | Name | Tactics | Indicators |
| --- | --- | --- | --- |
| T1566 | Phishing | initial-access | 17693 |
| T1566.002 | Spearphishing Link | initial-access | 17693 |
| T1071.001 | Web Protocols | command-and-control | 50409 |
| T1573 | Encrypted Channel | command-and-control | 5681 |
| T1555 | Credentials from Password Stores | credential-access | 201 |
| T1567 | Exfiltration Over Web Service | exfiltration | 201 |
| T1552.001 | Credentials In Files | credential-access | 141 |
| T1056.001 | Keylogging | collection, credential-access | 101 |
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
| [`hxxps://hsbcau[.]jrni[.]com/login`](https://www.virustotal.com/gui/search/https%3A%2F%2Fhsbcau.jrni.com%2Flogin) | url | — | openphish, tweetfeed | 2026-11-26T14:01:23Z | 70 |
| [`hxxps://php-intesasanpaolo-assistenza[.]wasmer[.]app/noaccount`](https://www.virustotal.com/gui/search/https%3A%2F%2Fphp-intesasanpaolo-assistenza.wasmer.app%2Fnoaccount) | url | — | openphish, tweetfeed | 2026-11-26T06:20:04Z | 70 |
| [`hxxps://bgbmail-gov[.]dgfiprotocolbd[.]workers[.]dev/login/?dhsfiourewjdfjgkfdgkldfjiorejfdjgfdgjkdfjgreioo=1`](https://www.virustotal.com/gui/search/https%3A%2F%2Fbgbmail-gov.dgfiprotocolbd.workers.dev%2Flogin%2F%3Fdhsfiourewjdfjgkfdgkldfjiorejfdjgfdgjkdfjgreioo%3D1) | url | — | openphish, tweetfeed | 2026-11-25T17:46:08Z | 70 |
| [`hxxps://hsbcau[.]jrni[.]com/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fhsbcau.jrni.com%2F) | url | — | openphish | — | 70 |
| [`hxxps://djicameradrones[.]store/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fdjicameradrones.store%2F) | url | — | openphish | — | 70 |
| [`hxxp://ladysmithpetsupplies-co-uk-109425-crp[.]pages[.]dev/`](https://www.virustotal.com/gui/search/http%3A%2F%2Fladysmithpetsupplies-co-uk-109425-crp.pages.dev%2F) | url | — | openphish | — | 70 |
| [`hxxp://official-good[.]mymidasbuy[.]cc[.]cd/`](https://www.virustotal.com/gui/search/http%3A%2F%2Fofficial-good.mymidasbuy.cc.cd%2F) | url | — | openphish | — | 70 |
| [`hxxp://mymidasbuys[.]gamerstored[.]com/`](https://www.virustotal.com/gui/search/http%3A%2F%2Fmymidasbuys.gamerstored.com%2F) | url | — | openphish | — | 70 |
| [`hxxp://netflix-clone-nine-beta-20[.]vercel[.]app/`](https://www.virustotal.com/gui/search/http%3A%2F%2Fnetflix-clone-nine-beta-20.vercel.app%2F) | url | — | openphish | — | 70 |
| [`hxxp://ifps62-58hfrz16z-arcadawebapps2[.]vercel[.]app/`](https://www.virustotal.com/gui/search/http%3A%2F%2Fifps62-58hfrz16z-arcadawebapps2.vercel.app%2F) | url | — | openphish | — | 70 |
| [`hxxps://web[.]whatsappe[.]us[.]cc/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fweb.whatsappe.us.cc%2F) | url | — | openphish | — | 70 |
| [`hxxp://rajafortei[.]pages[.]dev/`](https://www.virustotal.com/gui/search/http%3A%2F%2Frajafortei.pages.dev%2F) | url | — | openphish | — | 70 |
| [`hxxps://akukuat[.]pages[.]dev/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fakukuat.pages.dev%2F) | url | — | openphish | — | 70 |
| [`hxxps://xjo25-1mg-gw1i-fnru2-28-09-2026-hh[.]pages[.]dev/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fxjo25-1mg-gw1i-fnru2-28-09-2026-hh.pages.dev%2F) | url | — | openphish | — | 70 |
| [`hxxp://ifps62-af7a9tq4g-arcadawebapps2[.]vercel[.]app/`](https://www.virustotal.com/gui/search/http%3A%2F%2Fifps62-af7a9tq4g-arcadawebapps2.vercel.app%2F) | url | — | openphish | — | 70 |
| [`hxxps://c1t77f[.]vercel[.]app/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fc1t77f.vercel.app%2F) | url | — | openphish | — | 70 |
| [`hxxp://ifps62-5bi67kqct-arcadawebapps2[.]vercel[.]app/`](https://www.virustotal.com/gui/search/http%3A%2F%2Fifps62-5bi67kqct-arcadawebapps2.vercel.app%2F) | url | — | openphish | — | 70 |
| [`hxxp://netflix-clone-chi-pearl[.]vercel[.]app/`](https://www.virustotal.com/gui/search/http%3A%2F%2Fnetflix-clone-chi-pearl.vercel.app%2F) | url | — | openphish | — | 70 |
| [`hxxp://cock-oliot-f46c1[.]netlify[.]app/`](https://www.virustotal.com/gui/search/http%3A%2F%2Fcock-oliot-f46c1.netlify.app%2F) | url | — | openphish | — | 70 |
| [`hxxp://capable-caramel-55c524[.]netlify[.]app/`](https://www.virustotal.com/gui/search/http%3A%2F%2Fcapable-caramel-55c524.netlify.app%2F) | url | — | openphish | — | 70 |
| [`hxxp://ifps62-3ot7lat3p-arcadawebapps2[.]vercel[.]app/`](https://www.virustotal.com/gui/search/http%3A%2F%2Fifps62-3ot7lat3p-arcadawebapps2.vercel.app%2F) | url | — | openphish | — | 70 |
| [`hxxps://facebook-view[.]slplus[.]pro/`](https://www.virustotal.com/gui/search/https%3A%2F%2Ffacebook-view.slplus.pro%2F) | url | — | openphish | — | 70 |
| [`hxxp://biruk-movie-app[.]netlify[.]app/`](https://www.virustotal.com/gui/search/http%3A%2F%2Fbiruk-movie-app.netlify.app%2F) | url | — | openphish | — | 70 |
| [`hxxps://w9ti1a[.]tokeonptiket[.]com/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fw9ti1a.tokeonptiket.com%2F) | url | — | openphish | — | 70 |
---

<sub>Generated by [threat-intel-pipeline](https://github.com/Enendugodwin/Threat-Intelligence-Platform) · Sources: URLhaus, Feodo Tracker, ThreatFox, Tor Project, AlienVault OTX · Indicators are defanged for safe display · Outputs: `dist/stix/bundle.json`, `dist/sigma/`, `dist/suricata/ti.rules`, `dist/iocs.csv`, `dist/tor/tor_nodes.txt` (published as the workflow artifact `threat-intel-output`).</sub>
