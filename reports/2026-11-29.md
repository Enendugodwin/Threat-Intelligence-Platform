# Threat Intel Pulse — 2026-11-29

**Window:** last 7 days · **Generated:** 2026-11-29T07:46:43Z UTC

| Metric | Value |
| --- | --- |
| Indicators tracked | 70022 |
| New in window | 12882 |
| Malware families (annotated) | 20 |
| ATT&CK techniques (heuristic) | 23 |

## Feed health

| Feed | Indicators this run | Status |
| --- | --- | --- |
| feodo | 5 | ok |
| openphish | 300 | ok |
| circl | 314 | ok |
| tor | 10261 | ok |
| blocklist_de | 3000 | ok |
| binarydefense | 509 | ok |
| greensnow | 2000 | ok |
| phishing_army | 3000 | ok |
| et_compromised | 577 | ok |
| urlhaus_filter | 5000 | ok |
| tweetfeed | 1434 | ok |

## Indicators by type

| Type | Total | New |
| --- | --- | --- |
| ipv4 | 44366 | 7338 |
| url | 13481 | 4029 |
| domain | 7396 | 1114 |
| ipv6 | 3800 | 146 |
| sha256 | 806 | 218 |
| md5 | 173 | 37 |

## Tor relay / exit nodes

| Metric | Value |
| --- | --- |
| Nodes tracked | 13194 |
| Exit nodes | 2486 |
| Other relays | 10708 |
| New in window | 865 |

Sample (20 of 13194, source: Tor Project Onionoo):
- `1[.]161[.]130[.]49`
- `1[.]161[.]139[.]48`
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
- `102[.]130[.]49[.]203`
- `102[.]135[.]10[.]34`

Full list: `dist/tor/tor_nodes.txt` (in the `threat-intel-output` workflow artifact).
## Top malware families

| Family | Indicators | New | ATT&CK (heuristic) |
| --- | --- | --- | --- |
| ClickFix | 405 | 30 | — |
| Kimsuky | 84 | 18 | — |
| cryptoscam | 72 | 5 | — |
| Formbook | 57 | 16 | T1566.001, T1056.001, T1555, T1071.001, T1567 |
| AiTM | 29 | 13 | — |
| Vidar | 21 | 0 | T1555, T1071.001, T1567 |
| Remcos | 19 | 0 | T1566.001, T1547.001, T1056.001, T1113, T1071.001, T1573 |
| GuLoader | 12 | 4 | T1027, T1059.005, T1055, T1105 |
| ValleyRAT | 12 | 10 | — |
| infostealer | 10 | 3 | — |
| Cobalt Strike | 7 | 0 | T1071.001, T1573, T1055, T1059.001, T1105, T1090 |
| Mirai | 7 | 0 | T1498, T1071.001 |
| Sliver | 7 | 3 | T1071.001, T1573, T1090, T1055 |
| MustangPanda | 4 | 0 | — |
| QakBot | 4 | 0 | T1566.001, T1204.002, T1055, T1071.001, T1105, T1027, T1041 |
| Unknown malware | 4 | 0 | — |
| Mispadu | 3 | 3 | — |
| PHP2Shell | 3 | 0 | — |
| Xworm | 3 | 2 | — |
| Evilginx | 2 | 0 | — |

## ATT&CK coverage (heuristic)

| Technique | Name | Tactics | Indicators |
| --- | --- | --- | --- |
| T1566 | Phishing | initial-access | 17890 |
| T1566.002 | Spearphishing Link | initial-access | 17890 |
| T1071.001 | Web Protocols | command-and-control | 51139 |
| T1573 | Encrypted Channel | command-and-control | 6394 |
| T1555 | Credentials from Password Stores | credential-access | 174 |
| T1567 | Exfiltration Over Web Service | exfiltration | 174 |
| T1552.001 | Credentials In Files | credential-access | 117 |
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
| [`hxxps://www[.]roblox[.]ly/users/6253294004/profile`](https://www.virustotal.com/gui/search/https%3A%2F%2Fwww.roblox.ly%2Fusers%2F6253294004%2Fprofile) | url | — | openphish | — | 70 |
| [`hxxp://vodafone-admin-app[.]netlify[.]app/`](https://www.virustotal.com/gui/search/http%3A%2F%2Fvodafone-admin-app.netlify.app%2F) | url | — | openphish | — | 70 |
| [`hxxps://sovereign-cipher-f211[.]shy-art-d1e0[.]workers[.]dev/analysis_center/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fsovereign-cipher-f211.shy-art-d1e0.workers.dev%2Fanalysis_center%2F) | url | — | openphish | — | 70 |
| [`hxxp://web-vodafone[.]netlify[.]app/`](https://www.virustotal.com/gui/search/http%3A%2F%2Fweb-vodafone.netlify.app%2F) | url | — | openphish | — | 70 |
| [`hxxp://u[.]to/WvvhIg`](https://www.virustotal.com/gui/search/http%3A%2F%2Fu.to%2FWvvhIg) | url | — | openphish | — | 70 |
| [`hxxps://www[.]bluetick-aurorafb-1001[.]vercel[.]app/Meta-for-business`](https://www.virustotal.com/gui/search/https%3A%2F%2Fwww.bluetick-aurorafb-1001.vercel.app%2FMeta-for-business) | url | — | openphish | — | 70 |
| [`hxxp://radioespectral[.]scmedios[.]com/radioespectralsc[.]listen2myradio[.]com_files/comments[.]html`](https://www.virustotal.com/gui/search/http%3A%2F%2Fradioespectral.scmedios.com%2Fradioespectralsc.listen2myradio.com_files%2Fcomments.html) | url | — | openphish | — | 70 |
| [`hxxp://www[.]hadiahresmi-jkt648[.]blogspot[.]com/`](https://www.virustotal.com/gui/search/http%3A%2F%2Fwww.hadiahresmi-jkt648.blogspot.com%2F) | url | — | openphish | — | 70 |
| [`hxxp://v-i-d[.]pages[.]dev/`](https://www.virustotal.com/gui/search/http%3A%2F%2Fv-i-d.pages.dev%2F) | url | — | openphish | — | 70 |
| [`hxxp://instagramrecovery[.]blogspot[.]com/`](https://www.virustotal.com/gui/search/http%3A%2F%2Finstagramrecovery.blogspot.com%2F) | url | — | openphish | — | 70 |
| [`hxxp://maryam-cognition-presentation[.]netlify[.]app/`](https://www.virustotal.com/gui/search/http%3A%2F%2Fmaryam-cognition-presentation.netlify.app%2F) | url | — | openphish | — | 70 |
| [`hxxp://5y617-2kw-21zt-cuprd-21-10-2026-aa[.]pages[.]dev/`](https://www.virustotal.com/gui/search/http%3A%2F%2F5y617-2kw-21zt-cuprd-21-10-2026-aa.pages.dev%2F) | url | — | openphish | — | 70 |
| [`hxxps://dyowl-llu-7y22-1tz7a-22-10-2026-aa[.]pages[.]dev/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fdyowl-llu-7y22-1tz7a-22-10-2026-aa.pages.dev%2F) | url | — | openphish | — | 70 |
| [`hxxp://ea1u4-ssa-esbo-pw8yx-23-10-2026-aa[.]pages[.]dev/`](https://www.virustotal.com/gui/search/http%3A%2F%2Fea1u4-ssa-esbo-pw8yx-23-10-2026-aa.pages.dev%2F) | url | — | openphish | — | 70 |
| [`hxxp://jrrd6-1eq-e451-6hdzi-23-10-2026-aa[.]pages[.]dev/`](https://www.virustotal.com/gui/search/http%3A%2F%2Fjrrd6-1eq-e451-6hdzi-23-10-2026-aa.pages.dev%2F) | url | — | openphish | — | 70 |
| [`hxxp://gomsp-xr1-fsj4-988xq-22-10-2026-aa[.]pages[.]dev/`](https://www.virustotal.com/gui/search/http%3A%2F%2Fgomsp-xr1-fsj4-988xq-22-10-2026-aa.pages.dev%2F) | url | — | openphish | — | 70 |
| [`hxxps://7v60w-9vx-t2cg-q2r0o-22-10-2026-aa[.]pages[.]dev/`](https://www.virustotal.com/gui/search/https%3A%2F%2F7v60w-9vx-t2cg-q2r0o-22-10-2026-aa.pages.dev%2F) | url | — | openphish | — | 70 |
| [`hxxps://cf6ap-jjq-ogf4-j2cd8-23-10-2026-aa[.]pages[.]dev/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fcf6ap-jjq-ogf4-j2cd8-23-10-2026-aa.pages.dev%2F) | url | — | openphish | — | 70 |
| [`hxxps://7iamd-dtn-31w5-8xxza-22-10-2026-aa[.]pages[.]dev/`](https://www.virustotal.com/gui/search/https%3A%2F%2F7iamd-dtn-31w5-8xxza-22-10-2026-aa.pages.dev%2F) | url | — | openphish | — | 70 |
| [`hxxps://j36po-nmd-emf4-kq8un-21-10-2026-aa[.]pages[.]dev/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fj36po-nmd-emf4-kq8un-21-10-2026-aa.pages.dev%2F) | url | — | openphish | — | 70 |
| [`hxxp://toc8x-kov-x9q9-9iug4-21-10-2026-aa[.]pages[.]dev/`](https://www.virustotal.com/gui/search/http%3A%2F%2Ftoc8x-kov-x9q9-9iug4-21-10-2026-aa.pages.dev%2F) | url | — | openphish | — | 70 |
---

<sub>Generated by [threat-intel-pipeline](https://github.com/Enendugodwin/Threat-Intelligence-Platform) · Sources: URLhaus, Feodo Tracker, ThreatFox, Tor Project, AlienVault OTX · Indicators are defanged for safe display · Outputs: `dist/stix/bundle.json`, `dist/sigma/`, `dist/suricata/ti.rules`, `dist/iocs.csv`, `dist/tor/tor_nodes.txt` (published as the workflow artifact `threat-intel-output`).</sub>
