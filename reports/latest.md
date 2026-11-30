# Threat Intel Pulse — 2026-11-30

**Window:** last 7 days · **Generated:** 2026-11-30T08:45:40Z UTC

| Metric | Value |
| --- | --- |
| Indicators tracked | 69159 |
| New in window | 12832 |
| Malware families (annotated) | 20 |
| ATT&CK techniques (heuristic) | 23 |

## Feed health

| Feed | Indicators this run | Status |
| --- | --- | --- |
| feodo | 5 | ok |
| openphish | 300 | ok |
| circl | 314 | ok |
| tor | 8648 | ok |
| blocklist_de | 3000 | ok |
| binarydefense | 929 | ok |
| greensnow | 2000 | ok |
| phishing_army | 3000 | ok |
| et_compromised | 577 | ok |
| urlhaus_filter | 5000 | ok |
| tweetfeed | 1333 | ok |

## Indicators by type

| Type | Total | New |
| --- | --- | --- |
| ipv4 | 43447 | 7265 |
| url | 13574 | 4048 |
| domain | 7377 | 1102 |
| ipv6 | 3785 | 156 |
| sha256 | 798 | 216 |
| md5 | 178 | 45 |

## Tor relay / exit nodes

| Metric | Value |
| --- | --- |
| Nodes tracked | 13132 |
| Exit nodes | 2481 |
| Other relays | 10651 |
| New in window | 891 |

Sample (20 of 13132, source: Tor Project Onionoo):
- `1[.]161[.]139[.]48`
- `1[.]248[.]96[.]163`
- `1[.]34[.]44[.]234`
- `100[.]12[.]167[.]245`
- `100[.]2[.]63[.]41`
- `100[.]35[.]77[.]114`
- `100[.]35[.]77[.]36`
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
| ClickFix | 399 | 29 | — |
| Kimsuky | 84 | 16 | — |
| cryptoscam | 59 | 5 | — |
| Formbook | 57 | 16 | T1566.001, T1056.001, T1555, T1071.001, T1567 |
| AiTM | 29 | 13 | — |
| Vidar | 24 | 3 | T1555, T1071.001, T1567 |
| Remcos | 19 | 0 | T1566.001, T1547.001, T1056.001, T1113, T1071.001, T1573 |
| GuLoader | 12 | 4 | T1027, T1059.005, T1055, T1105 |
| ValleyRAT | 12 | 10 | — |
| infostealer | 10 | 3 | — |
| Mirai | 7 | 0 | T1498, T1071.001 |
| Sliver | 6 | 3 | T1071.001, T1573, T1090, T1055 |
| MustangPanda | 4 | 0 | — |
| QakBot | 4 | 0 | T1566.001, T1204.002, T1055, T1071.001, T1105, T1027, T1041 |
| Unknown malware | 4 | 0 | — |
| Cobalt Strike | 3 | 0 | T1071.001, T1573, T1055, T1059.001, T1105, T1090 |
| Mispadu | 3 | 0 | — |
| Xworm | 3 | 2 | — |
| Evilginx | 2 | 0 | — |
| Hookbot | 2 | 2 | — |

## ATT&CK coverage (heuristic)

| Technique | Name | Tactics | Indicators |
| --- | --- | --- | --- |
| T1566 | Phishing | initial-access | 17998 |
| T1566.002 | Spearphishing Link | initial-access | 17998 |
| T1071.001 | Web Protocols | command-and-control | 50183 |
| T1573 | Encrypted Channel | command-and-control | 5618 |
| T1555 | Credentials from Password Stores | credential-access | 177 |
| T1567 | Exfiltration Over Web Service | exfiltration | 177 |
| T1552.001 | Credentials In Files | credential-access | 117 |
| T1056.001 | Keylogging | collection, credential-access | 105 |
| T1486 | Data Encrypted for Impact | impact | 83 |
| T1490 | Inhibit System Recovery | impact | 83 |
| T1562.001 | Disable or Modify Tools | defense-evasion | 83 |
| T1566.001 | Spearphishing Attachment | initial-access | 82 |
| T1055 | Process Injection | defense-evasion, privilege-escalation | 26 |
| T1105 | Ingress Tool Transfer | command-and-control | 24 |
| T1547.001 | Registry Run Keys / Startup Folder | persistence, privilege-escalation | 20 |
| T1113 | Screen Capture | collection | 19 |
| T1027 | Obfuscated Files or Information | defense-evasion | 18 |
| T1204.002 | Malicious File | execution | 18 |
| T1059.005 | Visual Basic | execution | 13 |
| T1090 | Proxy | command-and-control | 9 |
| T1498 | Network Denial of Service | impact | 9 |
| T1041 | Exfiltration Over C2 Channel | exfiltration | 5 |
| T1059.001 | PowerShell | execution | 3 |

## Notable new indicators

| Indicator (defanged) | Type | Family | Sources | First seen | Confidence |
| --- | --- | --- | --- | --- | --- |
| [`hxxp://apple-supportt[.]click/isignesp[.]php`](https://www.virustotal.com/gui/search/http%3A%2F%2Fapple-supportt.click%2Fisignesp.php) | url | — | openphish, tweetfeed | 2026-11-29T08:00:41Z | 70 |
| [`hxxps://hsbcau[.]jrni[.]com/login`](https://www.virustotal.com/gui/search/https%3A%2F%2Fhsbcau.jrni.com%2Flogin) | url | — | openphish, tweetfeed | 2026-11-26T14:01:23Z | 70 |
| [`hxxps://php-intesasanpaolo-assistenza[.]wasmer[.]app/noaccount`](https://www.virustotal.com/gui/search/https%3A%2F%2Fphp-intesasanpaolo-assistenza.wasmer.app%2Fnoaccount) | url | — | openphish, tweetfeed | 2026-11-26T06:20:04Z | 70 |
| [`hxxps://bgbmail-gov[.]dgfiprotocolbd[.]workers[.]dev/login/?dhsfiourewjdfjgkfdgkldfjiorejfdjgfdgjkdfjgreioo=1`](https://www.virustotal.com/gui/search/https%3A%2F%2Fbgbmail-gov.dgfiprotocolbd.workers.dev%2Flogin%2F%3Fdhsfiourewjdfjgkfdgkldfjiorejfdjgfdgjkdfjgreioo%3D1) | url | — | openphish, tweetfeed | 2026-11-25T17:46:08Z | 70 |
| [`hxxp://readeach[.]com/Jgsxw`](https://www.virustotal.com/gui/search/http%3A%2F%2Freadeach.com%2FJgsxw) | url | — | openphish | — | 70 |
| [`hxxp://www[.]1avpc1-intelligence-agentic-models[.]vercel[.]app/`](https://www.virustotal.com/gui/search/http%3A%2F%2Fwww.1avpc1-intelligence-agentic-models.vercel.app%2F) | url | — | openphish | — | 70 |
| [`hxxps://www[.]site-i8beh80dq[.]godaddysites[.]com/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fwww.site-i8beh80dq.godaddysites.com%2F) | url | — | openphish | — | 70 |
| [`hxxps://sso-auth[.]com/E[.]leSJRdgQPEM?/facebook_secure_account?id=759347502378427672987349826578129038123807394%22`](https://www.virustotal.com/gui/search/https%3A%2F%2Fsso-auth.com%2FE.leSJRdgQPEM%3F%2Ffacebook_secure_account%3Fid%3D759347502378427672987349826578129038123807394%2522) | url | — | openphish | — | 70 |
| [`hxxps://sso-auth[.]com/E[.]DOAdMFOdrzsC?/facebook_secure_account?id=759347502378427672987349826578129038123807394`](https://www.virustotal.com/gui/search/https%3A%2F%2Fsso-auth.com%2FE.DOAdMFOdrzsC%3F%2Ffacebook_secure_account%3Fid%3D759347502378427672987349826578129038123807394) | url | — | openphish | — | 70 |
| [`hxxps://sso-auth[.]com/E[.]ZHA5UVlx6yiu?/facebook_secure_account?id=759347502378427672987349826578129038123807394`](https://www.virustotal.com/gui/search/https%3A%2F%2Fsso-auth.com%2FE.ZHA5UVlx6yiu%3F%2Ffacebook_secure_account%3Fid%3D759347502378427672987349826578129038123807394) | url | — | openphish | — | 70 |
| [`hxxp://spi14[.]com/`](https://www.virustotal.com/gui/search/http%3A%2F%2Fspi14.com%2F) | url | — | openphish | — | 70 |
| [`hxxps://www[.]roblox[.]rw/games/112515763994859/Sleepy-Time?privateServerLinkCode=11040290185766545005746312904812&game_id=112515763994859&game_name=Sleepy-Time/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fwww.roblox.rw%2Fgames%2F112515763994859%2FSleepy-Time%3FprivateServerLinkCode%3D11040290185766545005746312904812%26game_id%3D112515763994859%26game_name%3DSleepy-Time%2F) | url | — | openphish | — | 70 |
| [`hxxps://abumaryamrahmat2554-sudo[.]github[.]io/f010/`](https://www.virustotal.com/gui/search/https%3A%2F%2Fabumaryamrahmat2554-sudo.github.io%2Ff010%2F) | url | — | openphish | — | 70 |
| [`hxxp://usps-for-business-website-2-1[.]vercel[.]app/`](https://www.virustotal.com/gui/search/http%3A%2F%2Fusps-for-business-website-2-1.vercel.app%2F) | url | — | openphish | — | 70 |
| [`hxxp://s0y17[.]com/`](https://www.virustotal.com/gui/search/http%3A%2F%2Fs0y17.com%2F) | url | — | openphish | — | 70 |
| [`hxxps://36399[.]cc/`](https://www.virustotal.com/gui/search/https%3A%2F%2F36399.cc%2F) | url | — | openphish | — | 70 |
| [`hxxps://netflix[.]paineljota[.]top/login[.]php`](https://www.virustotal.com/gui/search/https%3A%2F%2Fnetflix.paineljota.top%2Flogin.php) | url | — | openphish | — | 70 |
| [`hxxps://nfacebook[.]vn/01nlasxc1qmg?lxJ&Pot`](https://www.virustotal.com/gui/search/https%3A%2F%2Fnfacebook.vn%2F01nlasxc1qmg%3FlxJ%26Pot) | url | — | openphish | — | 70 |
| [`hxxps://155aes[.]senes[.]at/mining?b=yto0ontzoju6imxhymvsijtzoja6iii7czozoij1c3iio2k6mty5ottzojq6im5vcgqio3m6mtq6injzcziuc2f5bgvylmf0ijtzoje6im8io2k6mte1ntt9`](https://www.virustotal.com/gui/search/https%3A%2F%2F155aes.senes.at%2Fmining%3Fb%3Dyto0ontzoju6imxhymvsijtzoja6iii7czozoij1c3iio2k6mty5ottzojq6im5vcgqio3m6mtq6injzcziuc2f5bgvylmf0ijtzoje6im8io2k6mte1ntt9) | url | — | openphish | — | 70 |
| [`hxxp://xfinityloggingin[.]weebly[.]com/`](https://www.virustotal.com/gui/search/http%3A%2F%2Fxfinityloggingin.weebly.com%2F) | url | — | openphish | — | 70 |
| [`hxxps://ueya[.]mx/tress/4`](https://www.virustotal.com/gui/search/https%3A%2F%2Fueya.mx%2Ftress%2F4) | url | — | openphish | — | 70 |
| [`hxxps://sso-auth[.]com/E[.]3rQGWSavmw6XfUY4?/facebook_secure_account?id=759347502378427672987349826578129038123807394`](https://www.virustotal.com/gui/search/https%3A%2F%2Fsso-auth.com%2FE.3rQGWSavmw6XfUY4%3F%2Ffacebook_secure_account%3Fid%3D759347502378427672987349826578129038123807394) | url | — | openphish | — | 70 |
| [`hxxps://sso-auth[.]com/E[.]Qp3l8UShyE3Z?/facebook_secure_account?id=759347502378427672987349826578129038123807394%22`](https://www.virustotal.com/gui/search/https%3A%2F%2Fsso-auth.com%2FE.Qp3l8UShyE3Z%3F%2Ffacebook_secure_account%3Fid%3D759347502378427672987349826578129038123807394%2522) | url | — | openphish | — | 70 |
| [`hxxps://sso-auth[.]com/E[.]vh34aTeFidO5?/facebook_secure_account?id=759347502378427672987349826578129038123807394%22`](https://www.virustotal.com/gui/search/https%3A%2F%2Fsso-auth.com%2FE.vh34aTeFidO5%3F%2Ffacebook_secure_account%3Fid%3D759347502378427672987349826578129038123807394%2522) | url | — | openphish | — | 70 |
| [`hxxps://sso-auth[.]com/E[.]-yfwNigNT2B0pKw?/facebook_secure_account?id=759347502378427672987349826578129038123807394`](https://www.virustotal.com/gui/search/https%3A%2F%2Fsso-auth.com%2FE.-yfwNigNT2B0pKw%3F%2Ffacebook_secure_account%3Fid%3D759347502378427672987349826578129038123807394) | url | — | openphish | — | 70 |
---

<sub>Generated by [threat-intel-pipeline](https://github.com/Enendugodwin/Threat-Intelligence-Platform) · Sources: URLhaus, Feodo Tracker, ThreatFox, Tor Project, AlienVault OTX · Indicators are defanged for safe display · Outputs: `dist/stix/bundle.json`, `dist/sigma/`, `dist/suricata/ti.rules`, `dist/iocs.csv`, `dist/tor/tor_nodes.txt` (published as the workflow artifact `threat-intel-output`).</sub>
