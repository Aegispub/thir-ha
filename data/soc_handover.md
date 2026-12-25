# 🛡 THIR · SOC Shift Handover Report

| Field | Value |
|---|---|
| **Report Date** | 2026-12-25 |
| **Generated At** | 2026-12-25T18:04:37Z |
| **Shift Time** | 18:04 UTC |
| **Honeypot Status** | ✅ HEALTHY |
| **Source** | Cowrie SSH Honeypot · Oracle Cloud HA · Port 2222 |

---

## 📊 Executive Summary

| Metric | Value |
|---|---|
| Total Sessions Captured | **354** |
| Confirmed Threats | **303** |
| False Positives Filtered | **51** (14.4%) |
| Unique Attacker IPs | **255** |
| Countries of Origin | **47** |
| High Severity Cases | **197** |
| Medium Severity Cases | **0** |
| Low Severity Cases | **157** |
| Malware Samples Analyzed | **9** HIGH · **26** MED · 0 empty upload attempt(s) |

---

## 🔑 Credential Intelligence

| Metric | Value |
|---|---|
| Total Auth Attempts | **2071** |
| Unique Credential Pairs | **1908** |
| Unique Usernames | **441** |
| Unique Passwords | **1471** |
| Successful Auth Pairs | **1982** |

**Top Usernames:**

| Username | Attempts |
|---|---|
| `root` | 1163 |
| `admin` | 73 |
| `ubuntu` | 39 |
| `test` | 27 |
| `user` | 25 |

**Top Passwords:**

| Password | Attempts |
|---|---|
| `123456` | 84 |
| `123` | 46 |
| `1234` | 32 |
| `` | 30 |
| `root` | 24 |

**Top Credential Pairs:**

| Username | Password | Attempts |
|---|---|---|
| `root` | `` | 29 |
| `admin` | `vivo12345` | 18 |
| `admin` | `admin` | 12 |
| `test` | `test` | 12 |
| `admin` | `Admin@1234` | 11 |

**⚠️ Successful Auth Pairs (Priority — cross-reference with IR cases):**

| Username | Password | Source IP | Timestamp |
|---|---|---|---|
| `root` | `$upp0rt` | `47.85.40.102` | 2026-12-25T03:01:45 |
| `root` | `ahq9rRphUnh5` | `47.85.40.102` | 2026-12-25T03:01:45 |
| `root` | `test00` | `167.99.98.129` | 2026-12-25T03:05:06 |
| `root` | `M6nMTOQnlQZI` | `167.99.98.129` | 2026-12-25T03:05:06 |
| `root` | `qazqazqaz` | `167.71.228.54` | 2026-12-25T03:06:16 |
| `root` | `WKEVt33wipY0` | `167.71.228.54` | 2026-12-25T03:06:18 |
| `root` | `Aa55558888` | `158.220.124.17` | 2026-12-25T03:07:12 |
| `root` | `zPpGDcVZg7iz` | `158.220.124.17` | 2026-12-25T03:07:12 |
| `root` | `xerox` | `52.140.76.154` | 2026-12-25T03:09:38 |
| `root` | `JMtHANrbVnjo` | `52.140.76.154` | 2026-12-25T03:09:40 |
| `root` | `Ecnu@!2024cc@92` | `10.0.0.73` | 2026-12-25T03:09:52 |
| `root` | `6xCBMpLRGrzL` | `10.0.0.73` | 2026-12-25T03:09:52 |
| `root` | `2027@Qw` | `181.123.136.11` | 2026-12-25T03:11:54 |
| `root` | `n5VTvjMBLiAl` | `181.123.136.11` | 2026-12-25T03:11:55 |
| `root` | `YDY@E1VTz+QquNo` | `159.253.36.225` | 2026-12-25T03:12:51 |
| `root` | `j6av8Z0pR5dh` | `159.253.36.225` | 2026-12-25T03:12:52 |
| `root` | `userroot_123456` | `10.0.0.73` | 2026-12-25T03:13:20 |
| `root` | `XDVI7RtK5ScF` | `10.0.0.73` | 2026-12-25T03:13:22 |
| `root` | `111111` | `195.178.110.228` | 2026-12-25T03:15:14 |
| `root` | `Aa55558888` | `20.49.2.187` | 2026-12-25T03:15:41 |
_… 1962 more successful pair(s) in credentials.json_

---

## 🖥 SSH Fingerprint Intelligence

| Metric | Value |
|---|---|
| Total Sessions Parsed | **354** |
| Sessions with Fingerprint | **30** |
| Unique HASSH Fingerprints | **30** |

**Client Family Distribution:**

| Client Family | Sessions |
|---|---|
| OpenSSH | 128 |
| Go SSH scanner | 82 |
| libssh | 9 |
| Unknown | 7 |
| Perl Net::SSH | 2 |

**⚠️ Botnet/Scanner KEX Signatures Detected:**

| HASSH | Signature | Sessions | IPs |
|---|---|---|---|
| `f02b0c462905...` | libssh-based | 118 | 114 |
| `2ec37a7cc8da...` | Mirai/variant | 31 | 3 |
| `c80a4c0a662b...` | Generic scanner | 10 | 3 |
| `f1e5e9d24e5e...` | Mirai/variant | 8 | 1 |
| `16443846184e...` | Generic scanner | 8 | 5 |

**Top Fingerprints:**

| HASSH | Client | Sessions | IPs | Botnet Sig |
|---|---|---|---|---|
| `f02b0c462905...` | OpenSSH | 118 | 114 | libssh-based |
| `2ec37a7cc8da...` | Go SSH scanner | 31 | 3 | Mirai/variant |
| `c80a4c0a662b...` | Go SSH scanner | 10 | 3 | Generic scanner |
| `f1e5e9d24e5e...` | Go SSH scanner | 8 | 1 | Mirai/variant |
| `16443846184e...` | Go SSH scanner | 8 | 5 | Generic scanner |
| `7d01d047ace6...` | Go SSH scanner | 7 | 1 | Mirai/variant |
| `95420f9d932d...` | OpenSSH | 6 | 5 | — |
| `0a07365cc01f...` | Go SSH scanner | 6 | 2 | Generic scanner |

---

## ⚔️ Attack Campaign Intelligence

| Metric | Value |
|---|---|
| Total Command Clusters | **41** |
| Campaign Clusters | **3** |
| Highest Severity | **HIGH** |

**Active Campaigns:**

| Campaign | Severity | Sessions | IPs | TTPs |
|---|---|---|---|---|
| **mdrfckr SSH Key Injection** | 🔴 HIGH | 1 | 1 | `T1021.004, T1078, T1082, T1592` |
| **Mirai/IoT Botnet** | 🔴 HIGH | 3 | 1 | `T1082, T1105, T1059.004` |
| **mdrfckr SSH Key Injection** | 🔴 HIGH | 3 | 2 | `T1021.004, T1078, T1070, T1140` |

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
Source IPs: `181.23.80.242`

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
Source IPs: `92.118.39.10`

**🔴 HIGH · mdrfckr SSH Key Injection**

> Backdoor SSH key injection campaign. Wipes existing authorized_keys and injects attacker public key.

Representative commands:
```
cd ~; chattr -ia .ssh; lockr -ia .ssh
```
```
cd ~ && rm -rf .ssh && mkdir .ssh && echo "ssh-rsa AAAAB3NzaC1yc2EAAAABJQAAAQEArDp4cun2lhr4KUhBGE7VvAcwdli2a8dbnrTOrbMz1+5O73fcBOx8NVbUT0bUanUV9tJ2/9p7+vD0EpZ3Tz/+0kX34uAx1RV/75GVOmNx+9EuWOnvNoaJe0QXxziIg9eLBHpgLMuakb5+BgTFB+rKJAw9u9FSTDengvS8hX1kNFS4Mjux0hJOK8rvcEmPecjdySYMb66nylAKGwCEE6WEQHmd1mUPgHwGQ0hWCwsQk13yCGPK5w6hYp5zYkFnvlC8hGmd4Ww+u97k6pfTGTUbJk14ujvcD9iUKQTTWYYjIIu5PmUux5bsZ0R4WFwdIe6+i6rBLAsPKgAySVKPRK+oRw== mdrfckr">>.ssh/authorized_keys && chmod -R go= ~/.ssh && cd ~
```
Source IPs: `154.124.47.40`, `102.88.137.213`

---

## 🌐 ASN Cluster Intelligence

| Metric | Value |
|---|---|
| Total IPs Analysed | **255** |
| Unique ASNs | **92** |
| High-Risk ASNs | **68** |
| Anon Infrastructure ASNs | **0** |

**Top Attack ASNs:**

| ASN | Provider | IPs | Risk |
|---|---|---|---|
| `AS0` |  | 53 | HIGH |
| `AS45102` | Alibaba (US) Technology Co., Ltd. | 24 | HIGH |
| `AS14061` | DigitalOcean, LLC | 15 | HIGH |
| `AS213412` | ONYPHE SAS | 9 | LOW |
| `AS398324` | Censys, Inc. | 8 | HIGH |
| `AS8075` | Microsoft Corporation | 7 | HIGH |
| `AS63949` | Akamai Connected Cloud | 7 | MEDIUM |
| `AS132203` | Tencent Building, Kejizhongyi Avenue | 7 | HIGH |

---

---

## 🚨 Priority Cases — Immediate Attention (196)

> Cases with auth success, command execution, or file downloads.
> Each requires individual review. Never grouped.

### 🔴 HIGH · IR-af3d7fe50915

| Field | Detail |
|---|---|
| **Source IP** | `47.85.40[.]102` |
| **First Seen** | 2026-12-25 03:01 |
| **Last Seen** | 2026-12-25 03:01 |
| **Session Duration** | 0s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-25 03:01:45` | `cowrie.session.connect` |
| `2026-12-25 03:01:45` | `cowrie.client.version` |
| `2026-12-25 03:01:45` | `cowrie.client.kex` |
| `2026-12-25 03:01:45` | `cowrie.login.success` |
| `2026-12-25 03:01:45` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `47.85.40[.]102` to AbuseIPDB if not already reported
- [ ] Block `47.85.40[.]102` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-4ff13a1ae4cd

| Field | Detail |
|---|---|
| **Source IP** | `167.99.98[.]129` |
| **First Seen** | 2026-12-25 03:05 |
| **Last Seen** | 2026-12-25 03:05 |
| **Session Duration** | 1s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-25 03:05:05` | `cowrie.session.connect` |
| `2026-12-25 03:05:05` | `cowrie.client.version` |
| `2026-12-25 03:05:05` | `cowrie.client.kex` |
| `2026-12-25 03:05:06` | `cowrie.login.success` |
| `2026-12-25 03:05:06` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `167.99.98[.]129` to AbuseIPDB if not already reported
- [ ] Block `167.99.98[.]129` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-ace8fa0e920e

| Field | Detail |
|---|---|
| **Source IP** | `167.71.228[.]54` |
| **First Seen** | 2026-12-25 03:06 |
| **Last Seen** | 2026-12-25 03:06 |
| **Session Duration** | 3s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-25 03:06:15` | `cowrie.session.connect` |
| `2026-12-25 03:06:15` | `cowrie.client.version` |
| `2026-12-25 03:06:15` | `cowrie.client.kex` |
| `2026-12-25 03:06:16` | `cowrie.login.success` |
| `2026-12-25 03:06:19` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `167.71.228[.]54` to AbuseIPDB if not already reported
- [ ] Block `167.71.228[.]54` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-8e8749821c6c

| Field | Detail |
|---|---|
| **Source IP** | `158.220.124[.]17` |
| **First Seen** | 2026-12-25 03:07 |
| **Last Seen** | 2026-12-25 03:07 |
| **Session Duration** | 1s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-25 03:07:11` | `cowrie.session.connect` |
| `2026-12-25 03:07:11` | `cowrie.client.version` |
| `2026-12-25 03:07:11` | `cowrie.client.kex` |
| `2026-12-25 03:07:12` | `cowrie.login.success` |
| `2026-12-25 03:07:12` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `158.220.124[.]17` to AbuseIPDB if not already reported
- [ ] Block `158.220.124[.]17` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-ce5410c95549

| Field | Detail |
|---|---|
| **Source IP** | `52.140.76[.]154` |
| **First Seen** | 2026-12-25 03:09 |
| **Last Seen** | 2026-12-25 03:09 |
| **Session Duration** | 2s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-25 03:09:37` | `cowrie.session.connect` |
| `2026-12-25 03:09:37` | `cowrie.client.version` |
| `2026-12-25 03:09:37` | `cowrie.client.kex` |
| `2026-12-25 03:09:38` | `cowrie.login.success` |
| `2026-12-25 03:09:40` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `52.140.76[.]154` to AbuseIPDB if not already reported
- [ ] Block `52.140.76[.]154` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-191d562695c3

| Field | Detail |
|---|---|
| **Source IP** | `181.123.136[.]11` |
| **First Seen** | 2026-12-25 03:11 |
| **Last Seen** | 2026-12-25 03:11 |
| **Session Duration** | 2s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-25 03:11:53` | `cowrie.session.connect` |
| `2026-12-25 03:11:53` | `cowrie.client.version` |
| `2026-12-25 03:11:53` | `cowrie.client.kex` |
| `2026-12-25 03:11:54` | `cowrie.login.success` |
| `2026-12-25 03:11:55` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `181.123.136[.]11` to AbuseIPDB if not already reported
- [ ] Block `181.123.136[.]11` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-8cd1179ef20d

| Field | Detail |
|---|---|
| **Source IP** | `159.253.36[.]225` |
| **First Seen** | 2026-12-25 03:12 |
| **Last Seen** | 2026-12-25 03:12 |
| **Session Duration** | 2s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-25 03:12:50` | `cowrie.session.connect` |
| `2026-12-25 03:12:50` | `cowrie.client.version` |
| `2026-12-25 03:12:51` | `cowrie.client.kex` |
| `2026-12-25 03:12:51` | `cowrie.login.success` |
| `2026-12-25 03:12:52` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `159.253.36[.]225` to AbuseIPDB if not already reported
- [ ] Block `159.253.36[.]225` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-3e86fb2393f5

| Field | Detail |
|---|---|
| **Source IP** | `195.178.110[.]228` |
| **First Seen** | 2026-12-25 03:15 |
| **Last Seen** | 2026-12-25 03:15 |
| **Session Duration** | 8s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_3385c0843024cea4a97028d1528c81e4_small_control'"'"' '"'"'check_3385c0843024cea4a97028d1528c81e4'"'"'', printf '\n%s|%s\n' 'check_3385c0843024cea4a97028d1528c81e4_small_control' 'check_3385c0843024cea4a97028d1528c81e4', sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_3385c0843024cea4a97028d1528c81e4_small_math'"'"' "$((229*726+95))"', (229*726+95, printf '\n%s|%s\n' 'check_3385c0843024cea4a97028d1528c81e4_small_math' ")"` |
| **TTPs (MITRE)** | T1059.004 · T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-25 03:15:10` | `cowrie.session.connect` |
| `2026-12-25 03:15:11` | `cowrie.client.version` |
| `2026-12-25 03:15:11` | `cowrie.client.kex` |
| `2026-12-25 03:15:14` | `cowrie.login.success` |
| `2026-12-25 03:15:16` | `cowrie.client.size` |
| `2026-12-25 03:15:16` | `cowrie.session.params` |
| `2026-12-25 03:15:17` | `cowrie.command.input` |
| `2026-12-25 03:15:17` | `cowrie.command.input` |
| `2026-12-25 03:15:17` | `cowrie.command.input` |
| `2026-12-25 03:15:17` | `cowrie.command.input` |
| `2026-12-25 03:15:17` | `cowrie.command.input` |
| `2026-12-25 03:15:17` | `cowrie.command.input` |
| `2026-12-25 03:15:17` | `cowrie.command.input` |
| `2026-12-25 03:15:17` | `cowrie.command.input` |
| `2026-12-25 03:15:17` | `cowrie.command.input` |
| … | _47 more event(s) — see ir_cases.json_ |

**Recommended Actions:**
- [ ] Submit `195.178.110[.]228` to AbuseIPDB if not already reported
- [ ] Block `195.178.110[.]228` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-a7570790e43f

| Field | Detail |
|---|---|
| **Source IP** | `20.49.2[.]187` |
| **First Seen** | 2026-12-25 03:15 |
| **Last Seen** | 2026-12-25 03:15 |
| **Session Duration** | 0s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-25 03:15:41` | `cowrie.session.connect` |
| `2026-12-25 03:15:41` | `cowrie.client.version` |
| `2026-12-25 03:15:41` | `cowrie.client.kex` |
| `2026-12-25 03:15:41` | `cowrie.login.success` |
| `2026-12-25 03:15:41` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `20.49.2[.]187` to AbuseIPDB if not already reported
- [ ] Block `20.49.2[.]187` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-acbf5f92316c

| Field | Detail |
|---|---|
| **Source IP** | `195.178.110[.]228` |
| **First Seen** | 2026-12-25 03:16 |
| **Last Seen** | 2026-12-25 03:17 |
| **Session Duration** | 12s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_9feeddc56e3eeb77cd7f0697aaffe33a_small_control'"'"' '"'"'check_9feeddc56e3eeb77cd7f0697aaffe33a'"'"'', printf '\n%s|%s\n' 'check_9feeddc56e3eeb77cd7f0697aaffe33a_small_control' 'check_9feeddc56e3eeb77cd7f0697aaffe33a', sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_9feeddc56e3eeb77cd7f0697aaffe33a_small_math'"'"' "$((66*287+9))"', (66*287+9, printf '\n%s|%s\n' 'check_9feeddc56e3eeb77cd7f0697aaffe33a_small_math' ")"` |
| **TTPs (MITRE)** | T1059.004 · T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-25 03:16:57` | `cowrie.session.connect` |
| `2026-12-25 03:16:57` | `cowrie.client.version` |
| `2026-12-25 03:16:57` | `cowrie.client.kex` |
| `2026-12-25 03:17:01` | `cowrie.login.success` |
| `2026-12-25 03:17:05` | `cowrie.client.size` |
| `2026-12-25 03:17:06` | `cowrie.session.params` |
| `2026-12-25 03:17:07` | `cowrie.command.input` |
| `2026-12-25 03:17:07` | `cowrie.command.input` |
| `2026-12-25 03:17:07` | `cowrie.command.input` |
| `2026-12-25 03:17:07` | `cowrie.command.input` |
| `2026-12-25 03:17:07` | `cowrie.command.input` |
| `2026-12-25 03:17:07` | `cowrie.command.input` |
| `2026-12-25 03:17:07` | `cowrie.command.input` |
| `2026-12-25 03:17:07` | `cowrie.command.input` |
| `2026-12-25 03:17:07` | `cowrie.command.input` |
| … | _47 more event(s) — see ir_cases.json_ |

**Recommended Actions:**
- [ ] Submit `195.178.110[.]228` to AbuseIPDB if not already reported
- [ ] Block `195.178.110[.]228` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-56acf9e97125

| Field | Detail |
|---|---|
| **Source IP** | `195.178.110[.]228` |
| **First Seen** | 2026-12-25 03:18 |
| **Last Seen** | 2026-12-25 03:18 |
| **Session Duration** | 12s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_b93dfc6d807f1da373e200d3034cb6ae_small_control'"'"' '"'"'check_b93dfc6d807f1da373e200d3034cb6ae'"'"'', printf '\n%s|%s\n' 'check_b93dfc6d807f1da373e200d3034cb6ae_small_control' 'check_b93dfc6d807f1da373e200d3034cb6ae', sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_b93dfc6d807f1da373e200d3034cb6ae_small_math'"'"' "$((563*207+86))"', (563*207+86, printf '\n%s|%s\n' 'check_b93dfc6d807f1da373e200d3034cb6ae_small_math' ")"` |
| **TTPs (MITRE)** | T1059.004 · T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-25 03:18:45` | `cowrie.session.connect` |
| `2026-12-25 03:18:45` | `cowrie.client.version` |
| `2026-12-25 03:18:45` | `cowrie.client.kex` |
| `2026-12-25 03:18:50` | `cowrie.login.success` |
| `2026-12-25 03:18:52` | `cowrie.client.size` |
| `2026-12-25 03:18:52` | `cowrie.session.params` |
| `2026-12-25 03:18:54` | `cowrie.command.input` |
| `2026-12-25 03:18:54` | `cowrie.command.input` |
| `2026-12-25 03:18:54` | `cowrie.command.input` |
| `2026-12-25 03:18:54` | `cowrie.command.input` |
| `2026-12-25 03:18:54` | `cowrie.command.input` |
| `2026-12-25 03:18:54` | `cowrie.command.input` |
| `2026-12-25 03:18:54` | `cowrie.command.input` |
| `2026-12-25 03:18:54` | `cowrie.command.input` |
| `2026-12-25 03:18:54` | `cowrie.command.input` |
| … | _47 more event(s) — see ir_cases.json_ |

**Recommended Actions:**
- [ ] Submit `195.178.110[.]228` to AbuseIPDB if not already reported
- [ ] Block `195.178.110[.]228` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-f1515d9b4a8d

| Field | Detail |
|---|---|
| **Source IP** | `195.178.110[.]228` |
| **First Seen** | 2026-12-25 03:20 |
| **Last Seen** | 2026-12-25 03:20 |
| **Session Duration** | 13s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_f03aa55f50bfb40f7bc71bfda4fae532_small_control'"'"' '"'"'check_f03aa55f50bfb40f7bc71bfda4fae532'"'"'', printf '\n%s|%s\n' 'check_f03aa55f50bfb40f7bc71bfda4fae532_small_control' 'check_f03aa55f50bfb40f7bc71bfda4fae532', sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_f03aa55f50bfb40f7bc71bfda4fae532_small_math'"'"' "$((682*714+1))"', (682*714+1, printf '\n%s|%s\n' 'check_f03aa55f50bfb40f7bc71bfda4fae532_small_math' ")"` |
| **TTPs (MITRE)** | T1059.004 · T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-25 03:20:27` | `cowrie.session.connect` |
| `2026-12-25 03:20:28` | `cowrie.client.version` |
| `2026-12-25 03:20:28` | `cowrie.client.kex` |
| `2026-12-25 03:20:31` | `cowrie.login.success` |
| `2026-12-25 03:20:34` | `cowrie.client.size` |
| `2026-12-25 03:20:35` | `cowrie.session.params` |
| `2026-12-25 03:20:36` | `cowrie.command.input` |
| `2026-12-25 03:20:36` | `cowrie.command.input` |
| `2026-12-25 03:20:36` | `cowrie.command.input` |
| `2026-12-25 03:20:36` | `cowrie.command.input` |
| `2026-12-25 03:20:36` | `cowrie.command.input` |
| `2026-12-25 03:20:36` | `cowrie.command.input` |
| `2026-12-25 03:20:36` | `cowrie.command.input` |
| `2026-12-25 03:20:36` | `cowrie.command.input` |
| `2026-12-25 03:20:36` | `cowrie.command.input` |
| … | _47 more event(s) — see ir_cases.json_ |

**Recommended Actions:**
- [ ] Submit `195.178.110[.]228` to AbuseIPDB if not already reported
- [ ] Block `195.178.110[.]228` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-43a76117b53e

| Field | Detail |
|---|---|
| **Source IP** | `195.178.110[.]228` |
| **First Seen** | 2026-12-25 03:22 |
| **Last Seen** | 2026-12-25 03:22 |
| **Session Duration** | 13s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_e3d744d7c930ceaa118eb68211f512bb_small_control'"'"' '"'"'check_e3d744d7c930ceaa118eb68211f512bb'"'"'', printf '\n%s|%s\n' 'check_e3d744d7c930ceaa118eb68211f512bb_small_control' 'check_e3d744d7c930ceaa118eb68211f512bb', sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_e3d744d7c930ceaa118eb68211f512bb_small_math'"'"' "$((502*777+31))"', (502*777+31, printf '\n%s|%s\n' 'check_e3d744d7c930ceaa118eb68211f512bb_small_math' ")"` |
| **TTPs (MITRE)** | T1059.004 · T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-25 03:22:07` | `cowrie.session.connect` |
| `2026-12-25 03:22:08` | `cowrie.client.version` |
| `2026-12-25 03:22:08` | `cowrie.client.kex` |
| `2026-12-25 03:22:12` | `cowrie.login.success` |
| `2026-12-25 03:22:15` | `cowrie.client.size` |
| `2026-12-25 03:22:16` | `cowrie.session.params` |
| `2026-12-25 03:22:16` | `cowrie.command.input` |
| `2026-12-25 03:22:16` | `cowrie.command.input` |
| `2026-12-25 03:22:16` | `cowrie.command.input` |
| `2026-12-25 03:22:16` | `cowrie.command.input` |
| `2026-12-25 03:22:16` | `cowrie.command.input` |
| `2026-12-25 03:22:16` | `cowrie.command.input` |
| `2026-12-25 03:22:16` | `cowrie.command.input` |
| `2026-12-25 03:22:16` | `cowrie.command.input` |
| `2026-12-25 03:22:16` | `cowrie.command.input` |
| … | _47 more event(s) — see ir_cases.json_ |

**Recommended Actions:**
- [ ] Submit `195.178.110[.]228` to AbuseIPDB if not already reported
- [ ] Block `195.178.110[.]228` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-abd3faf58293

| Field | Detail |
|---|---|
| **Source IP** | `8.137.172[.]120` |
| **First Seen** | 2026-12-25 03:23 |
| **Last Seen** | 2026-12-25 03:23 |
| **Session Duration** | 3s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-25 03:23:12` | `cowrie.session.connect` |
| `2026-12-25 03:23:12` | `cowrie.client.version` |
| `2026-12-25 03:23:12` | `cowrie.client.kex` |
| `2026-12-25 03:23:13` | `cowrie.login.success` |
| `2026-12-25 03:23:15` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `8.137.172[.]120` to AbuseIPDB if not already reported
- [ ] Block `8.137.172[.]120` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-e44171f357a9

| Field | Detail |
|---|---|
| **Source IP** | `8.218.69[.]102` |
| **First Seen** | 2026-12-25 03:23 |
| **Last Seen** | 2026-12-25 03:23 |
| **Session Duration** | 3s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-25 03:23:28` | `cowrie.session.connect` |
| `2026-12-25 03:23:28` | `cowrie.client.version` |
| `2026-12-25 03:23:28` | `cowrie.client.kex` |
| `2026-12-25 03:23:29` | `cowrie.login.success` |
| `2026-12-25 03:23:31` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `8.218.69[.]102` to AbuseIPDB if not already reported
- [ ] Block `8.218.69[.]102` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-f139ef15bed4

| Field | Detail |
|---|---|
| **Source IP** | `195.178.110[.]228` |
| **First Seen** | 2026-12-25 03:23 |
| **Last Seen** | 2026-12-25 03:24 |
| **Session Duration** | 17s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_f84f5d8a3960acb6e582a953a2713a6e_small_control'"'"' '"'"'check_f84f5d8a3960acb6e582a953a2713a6e'"'"'', printf '\n%s|%s\n' 'check_f84f5d8a3960acb6e582a953a2713a6e_small_control' 'check_f84f5d8a3960acb6e582a953a2713a6e', sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_f84f5d8a3960acb6e582a953a2713a6e_small_math'"'"' "$((757*163+33))"', (757*163+33, printf '\n%s|%s\n' 'check_f84f5d8a3960acb6e582a953a2713a6e_small_math' ")"` |
| **TTPs (MITRE)** | T1059.004 · T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-25 03:23:47` | `cowrie.session.connect` |
| `2026-12-25 03:23:48` | `cowrie.client.version` |
| `2026-12-25 03:23:48` | `cowrie.client.kex` |
| `2026-12-25 03:23:54` | `cowrie.login.success` |
| `2026-12-25 03:23:57` | `cowrie.client.size` |
| `2026-12-25 03:23:58` | `cowrie.session.params` |
| `2026-12-25 03:24:00` | `cowrie.command.input` |
| `2026-12-25 03:24:00` | `cowrie.command.input` |
| `2026-12-25 03:24:00` | `cowrie.command.input` |
| `2026-12-25 03:24:00` | `cowrie.command.input` |
| `2026-12-25 03:24:00` | `cowrie.command.input` |
| `2026-12-25 03:24:00` | `cowrie.command.input` |
| `2026-12-25 03:24:00` | `cowrie.command.input` |
| `2026-12-25 03:24:00` | `cowrie.command.input` |
| `2026-12-25 03:24:00` | `cowrie.command.input` |
| … | _47 more event(s) — see ir_cases.json_ |

**Recommended Actions:**
- [ ] Submit `195.178.110[.]228` to AbuseIPDB if not already reported
- [ ] Block `195.178.110[.]228` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-45d5534cdb50

| Field | Detail |
|---|---|
| **Source IP** | `121.43.26[.]53` |
| **First Seen** | 2026-12-25 03:25 |
| **Last Seen** | 2026-12-25 03:25 |
| **Session Duration** | 3s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-25 03:25:03` | `cowrie.session.connect` |
| `2026-12-25 03:25:03` | `cowrie.client.version` |
| `2026-12-25 03:25:03` | `cowrie.client.kex` |
| `2026-12-25 03:25:04` | `cowrie.login.success` |
| `2026-12-25 03:25:07` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `121.43.26[.]53` to AbuseIPDB if not already reported
- [ ] Block `121.43.26[.]53` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-653569a3e9ca

| Field | Detail |
|---|---|
| **Source IP** | `195.178.110[.]228` |
| **First Seen** | 2026-12-25 03:27 |
| **Last Seen** | 2026-12-25 03:27 |
| **Session Duration** | 20s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_cb91221d22afa29d101570d2811b7be4_small_control'"'"' '"'"'check_cb91221d22afa29d101570d2811b7be4'"'"'', printf '\n%s|%s\n' 'check_cb91221d22afa29d101570d2811b7be4_small_control' 'check_cb91221d22afa29d101570d2811b7be4', sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_cb91221d22afa29d101570d2811b7be4_small_math'"'"' "$((270*806+25))"', (270*806+25, printf '\n%s|%s\n' 'check_cb91221d22afa29d101570d2811b7be4_small_math' ")"` |
| **TTPs (MITRE)** | T1059.004 · T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-25 03:27:05` | `cowrie.session.connect` |
| `2026-12-25 03:27:06` | `cowrie.client.version` |
| `2026-12-25 03:27:06` | `cowrie.client.kex` |
| `2026-12-25 03:27:12` | `cowrie.login.success` |
| `2026-12-25 03:27:15` | `cowrie.client.size` |
| `2026-12-25 03:27:17` | `cowrie.session.params` |
| `2026-12-25 03:27:20` | `cowrie.command.input` |
| `2026-12-25 03:27:20` | `cowrie.command.input` |
| `2026-12-25 03:27:20` | `cowrie.command.input` |
| `2026-12-25 03:27:20` | `cowrie.command.input` |
| `2026-12-25 03:27:20` | `cowrie.command.input` |
| `2026-12-25 03:27:20` | `cowrie.command.input` |
| `2026-12-25 03:27:20` | `cowrie.command.input` |
| `2026-12-25 03:27:20` | `cowrie.command.input` |
| `2026-12-25 03:27:20` | `cowrie.command.input` |
| … | _47 more event(s) — see ir_cases.json_ |

**Recommended Actions:**
- [ ] Submit `195.178.110[.]228` to AbuseIPDB if not already reported
- [ ] Block `195.178.110[.]228` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-e08ea4ba512d

| Field | Detail |
|---|---|
| **Source IP** | `164.90.239[.]158` |
| **First Seen** | 2026-12-25 03:27 |
| **Last Seen** | 2026-12-25 03:27 |
| **Session Duration** | 1s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-25 03:27:54` | `cowrie.session.connect` |
| `2026-12-25 03:27:54` | `cowrie.client.version` |
| `2026-12-25 03:27:54` | `cowrie.client.kex` |
| `2026-12-25 03:27:55` | `cowrie.login.success` |
| `2026-12-25 03:27:56` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `164.90.239[.]158` to AbuseIPDB if not already reported
- [ ] Block `164.90.239[.]158` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-ec15329de375

| Field | Detail |
|---|---|
| **Source IP** | `195.178.110[.]228` |
| **First Seen** | 2026-12-25 03:28 |
| **Last Seen** | 2026-12-25 03:28 |
| **Session Duration** | 10s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-25 03:28:38` | `cowrie.session.connect` |
| `2026-12-25 03:28:40` | `cowrie.client.version` |
| `2026-12-25 03:28:40` | `cowrie.client.kex` |
| `2026-12-25 03:28:48` | `cowrie.login.success` |
| `2026-12-25 03:28:48` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `195.178.110[.]228` to AbuseIPDB if not already reported
- [ ] Block `195.178.110[.]228` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-ed516ada9134

| Field | Detail |
|---|---|
| **Source IP** | `47.84.142[.]165` |
| **First Seen** | 2026-12-25 03:29 |
| **Last Seen** | 2026-12-25 03:29 |
| **Session Duration** | 3s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-25 03:29:21` | `cowrie.session.connect` |
| `2026-12-25 03:29:21` | `cowrie.client.version` |
| `2026-12-25 03:29:21` | `cowrie.client.kex` |
| `2026-12-25 03:29:22` | `cowrie.login.success` |
| `2026-12-25 03:29:24` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `47.84.142[.]165` to AbuseIPDB if not already reported
- [ ] Block `47.84.142[.]165` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-3fa57408141a

| Field | Detail |
|---|---|
| **Source IP** | `195.178.110[.]228` |
| **First Seen** | 2026-12-25 03:31 |
| **Last Seen** | 2026-12-25 03:32 |
| **Session Duration** | 30s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_34ada3c6bdd134a752a8e89db157af59_small_control'"'"' '"'"'check_34ada3c6bdd134a752a8e89db157af59'"'"'', printf '\n%s|%s\n' 'check_34ada3c6bdd134a752a8e89db157af59_small_control' 'check_34ada3c6bdd134a752a8e89db157af59', sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_34ada3c6bdd134a752a8e89db157af59_small_math'"'"' "$((525*305+3))"', (525*305+3, printf '\n%s|%s\n' 'check_34ada3c6bdd134a752a8e89db157af59_small_math' ")"` |
| **TTPs (MITRE)** | T1059.004 · T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-25 03:31:39` | `cowrie.session.connect` |
| `2026-12-25 03:31:40` | `cowrie.client.version` |
| `2026-12-25 03:31:40` | `cowrie.client.kex` |
| `2026-12-25 03:31:47` | `cowrie.login.success` |
| `2026-12-25 03:31:51` | `cowrie.client.size` |
| `2026-12-25 03:31:54` | `cowrie.session.params` |
| `2026-12-25 03:31:57` | `cowrie.command.input` |
| `2026-12-25 03:31:57` | `cowrie.command.input` |
| `2026-12-25 03:31:57` | `cowrie.command.input` |
| `2026-12-25 03:31:57` | `cowrie.command.input` |
| `2026-12-25 03:31:57` | `cowrie.command.input` |
| `2026-12-25 03:31:57` | `cowrie.command.input` |
| `2026-12-25 03:31:57` | `cowrie.command.input` |
| `2026-12-25 03:31:57` | `cowrie.command.input` |
| `2026-12-25 03:31:57` | `cowrie.command.input` |
| … | _47 more event(s) — see ir_cases.json_ |

**Recommended Actions:**
- [ ] Submit `195.178.110[.]228` to AbuseIPDB if not already reported
- [ ] Block `195.178.110[.]228` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-bf0e0b550d7c

| Field | Detail |
|---|---|
| **Source IP** | `35.210.45[.]240` |
| **First Seen** | 2026-12-25 03:39 |
| **Last Seen** | 2026-12-25 03:39 |
| **Session Duration** | 3s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-25 03:39:29` | `cowrie.session.connect` |
| `2026-12-25 03:39:29` | `cowrie.client.version` |
| `2026-12-25 03:39:29` | `cowrie.client.kex` |
| `2026-12-25 03:39:32` | `cowrie.login.success` |
| `2026-12-25 03:39:32` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `35.210.45[.]240` to AbuseIPDB if not already reported
- [ ] Block `35.210.45[.]240` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-33b9504d0781

| Field | Detail |
|---|---|
| **Source IP** | `195.178.110[.]228` |
| **First Seen** | 2026-12-25 03:42 |
| **Last Seen** | 2026-12-25 03:42 |
| **Session Duration** | 12s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_ceafec921b4d1e7ed91569de0b73e2d4_small_control'"'"' '"'"'check_ceafec921b4d1e7ed91569de0b73e2d4'"'"'', printf '\n%s|%s\n' 'check_ceafec921b4d1e7ed91569de0b73e2d4_small_control' 'check_ceafec921b4d1e7ed91569de0b73e2d4', sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_ceafec921b4d1e7ed91569de0b73e2d4_small_math'"'"' "$((71*112+47))"', (71*112+47, printf '\n%s|%s\n' 'check_ceafec921b4d1e7ed91569de0b73e2d4_small_math' ")"` |
| **TTPs (MITRE)** | T1059.004 · T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-25 03:42:02` | `cowrie.session.connect` |
| `2026-12-25 03:42:03` | `cowrie.client.version` |
| `2026-12-25 03:42:03` | `cowrie.client.kex` |
| `2026-12-25 03:42:10` | `cowrie.login.success` |
| `2026-12-25 03:42:11` | `cowrie.client.size` |
| `2026-12-25 03:42:11` | `cowrie.session.params` |
| `2026-12-25 03:42:11` | `cowrie.command.input` |
| `2026-12-25 03:42:11` | `cowrie.command.input` |
| `2026-12-25 03:42:11` | `cowrie.command.input` |
| `2026-12-25 03:42:11` | `cowrie.command.input` |
| `2026-12-25 03:42:11` | `cowrie.command.input` |
| `2026-12-25 03:42:11` | `cowrie.command.input` |
| `2026-12-25 03:42:11` | `cowrie.command.input` |
| `2026-12-25 03:42:11` | `cowrie.command.input` |
| `2026-12-25 03:42:11` | `cowrie.command.input` |
| … | _47 more event(s) — see ir_cases.json_ |

**Recommended Actions:**
- [ ] Submit `195.178.110[.]228` to AbuseIPDB if not already reported
- [ ] Block `195.178.110[.]228` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-46d80a87b2cc

| Field | Detail |
|---|---|
| **Source IP** | `211.223.96[.]54` |
| **First Seen** | 2026-12-25 04:01 |
| **Last Seen** | 2026-12-25 04:01 |
| **Session Duration** | 2s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-25 04:01:24` | `cowrie.session.connect` |
| `2026-12-25 04:01:24` | `cowrie.client.version` |
| `2026-12-25 04:01:24` | `cowrie.client.kex` |
| `2026-12-25 04:01:25` | `cowrie.login.success` |
| `2026-12-25 04:01:27` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `211.223.96[.]54` to AbuseIPDB if not already reported
- [ ] Block `211.223.96[.]54` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### Additional priority cases (171) — compact view

| Case | Severity | Source IP | First Seen | Auth | Cmds | DL | TTPs |
|---|---|---|---|---|---|---|---|
| IR-6b0e8787d7ee | HIGH | `103.176.79[.]139` | 2026-12-25 04:27 | Y | 0 | 0 | `T1078 · T1592` |
| IR-fd72755e2c6e | HIGH | `47.236.230[.]28` | 2026-12-25 04:27 | Y | 0 | 0 | `T1078 · T1592` |
| IR-45fa10a8f339 | HIGH | `102.88.137[.]213` | 2026-12-25 04:28 | Y | 2 | 1 | `T1021.004 · T1078 · T1105` |
| IR-33e0db124115 | HIGH | `102.88.137[.]213` | 2026-12-25 04:28 | Y | 0 | 0 | `T1078 · T1592` |
| IR-4dc311530756 | HIGH | `185.194.36[.]216` | 2026-12-25 04:44 | Y | 0 | 0 | `T1078 · T1592` |
| IR-ab49615e6e23 | HIGH | `207.154.240[.]124` | 2026-12-25 04:44 | Y | 0 | 0 | `T1078 · T1592` |
| IR-f78323c37df0 | HIGH | `83.168.89[.]209` | 2026-12-25 04:50 | Y | 0 | 0 | `T1078 · T1592` |
| IR-7d4e91c5f8d3 | HIGH | `120.48.9[.]221` | 2026-12-25 04:51 | Y | 0 | 0 | `T1078 · T1592` |
| IR-493c2251bc17 | HIGH | `197.153.57[.]103` | 2026-12-25 04:54 | Y | 0 | 0 | `T1078 · T1592` |
| IR-1446fd53a53c | HIGH | `77.90.185[.]29` | 2026-12-25 04:54 | Y | 0 | 0 | `T1078 · T1592` |
| IR-824f1a467488 | HIGH | `187.35.110[.]147` | 2026-12-25 04:58 | Y | 0 | 0 | `T1078 · T1592` |
| IR-58dc973c8771 | HIGH | `43.131.232[.]98` | 2026-12-25 05:00 | Y | 0 | 0 | `T1078 · T1592` |
| IR-65c59d5241bc | HIGH | `64.227.120[.]102` | 2026-12-25 05:01 | Y | 0 | 0 | `T1078 · T1592` |
| IR-848a96d79dd4 | HIGH | `81.192.46[.]45` | 2026-12-25 05:02 | Y | 0 | 0 | `T1078 · T1592` |
| IR-2c807e911e67 | HIGH | `181.23.80[.]242` | 2026-12-25 05:03 | Y | 17 | 1 | `T1021.004 · T1078 · T1083` |
| IR-31fad74f39dc | HIGH | `35.210.164[.]173` | 2026-12-25 05:22 | Y | 0 | 0 | `T1078 · T1592` |
| IR-750d02c26051 | HIGH | `35.210.12[.]136` | 2026-12-25 05:26 | Y | 2 | 0 | `T1078` |
| IR-594a4f7688cd | HIGH | `35.210.12[.]136` | 2026-12-25 05:26 | Y | 1 | 0 | `T1078` |
| IR-8468bcdb2245 | HIGH | `35.210.12[.]136` | 2026-12-25 05:27 | Y | 2 | 0 | `T1078` |
| IR-22d72a284348 | HIGH | `35.210.12[.]136` | 2026-12-25 05:27 | Y | 0 | 0 | `T1078` |
| IR-ee1b73bc5f03 | HIGH | `35.210.12[.]136` | 2026-12-25 05:27 | Y | 13 | 0 | `T1078` |
| IR-0dbbd197195e | HIGH | `47.117.112[.]199` | 2026-12-25 05:30 | Y | 0 | 0 | `T1078 · T1592` |
| IR-22a707836a6e | HIGH | `35.210.33[.]61` | 2026-12-25 05:41 | Y | 2 | 0 | `T1078` |
| IR-015f94f9186c | HIGH | `50.6.207[.]12` | 2026-12-25 05:57 | Y | 0 | 0 | `T1078 · T1592` |
| IR-430b3a028e7e | HIGH | `81.21.28[.]208` | 2026-12-25 06:01 | Y | 0 | 0 | `T1078 · T1592` |
| IR-3163b2b9e1da | HIGH | `35.210.21[.]227` | 2026-12-25 06:04 | Y | 2 | 0 | `T1078` |
| IR-7a19808f2ab2 | HIGH | `92.118.39[.]71` | 2026-12-25 06:08 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-66016385e1d3 | HIGH | `92.118.39[.]71` | 2026-12-25 06:10 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-ca5bac3bd1cb | HIGH | `92.118.39[.]71` | 2026-12-25 06:12 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-1730ac9c2d0a | HIGH | `92.118.39[.]71` | 2026-12-25 06:13 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-e3ad757a09d7 | HIGH | `94.125.103[.]130` | 2026-12-25 06:14 | Y | 0 | 0 | `T1078 · T1592` |
| IR-47ab56ad4028 | HIGH | `92.118.39[.]71` | 2026-12-25 06:15 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-d2814e19935b | HIGH | `92.118.39[.]71` | 2026-12-25 06:17 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-dd16233e35bb | HIGH | `92.118.39[.]71` | 2026-12-25 06:20 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-3f266d3a1efc | HIGH | `92.118.39[.]71` | 2026-12-25 06:22 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-f4cb4b93e9d4 | HIGH | `92.118.39[.]71` | 2026-12-25 06:24 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-fa2a064672cc | HIGH | `92.118.39[.]71` | 2026-12-25 06:25 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-9085b8a3e85d | HIGH | `92.118.39[.]71` | 2026-12-25 06:27 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-3f71ed5f7911 | HIGH | `92.118.39[.]71` | 2026-12-25 06:29 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-5bd72ac86cb5 | HIGH | `92.118.39[.]71` | 2026-12-25 06:32 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-09910e9b3fe2 | HIGH | `92.118.39[.]71` | 2026-12-25 06:40 | Y | 0 | 0 | `T1078 · T1592` |
| IR-46c391945474 | HIGH | `47.85.21[.]19` | 2026-12-25 07:02 | Y | 0 | 0 | `T1078 · T1592` |
| IR-c34800cd88fd | HIGH | `8.222.135[.]252` | 2026-12-25 07:17 | Y | 0 | 0 | `T1078 · T1592` |
| IR-d3881f1e49e9 | HIGH | `77.90.185[.]29` | 2026-12-25 07:19 | Y | 0 | 0 | `T1078 · T1592` |
| IR-3b578a4b3034 | HIGH | `71.27.86[.]44` | 2026-12-25 07:25 | Y | 0 | 0 | `T1078 · T1592` |
| IR-af03eec9d573 | HIGH | `68.178.175[.]36` | 2026-12-25 07:29 | Y | 0 | 0 | `T1078 · T1592` |
| IR-e00b26dbf2c5 | HIGH | `103.75.198[.]61` | 2026-12-25 07:30 | Y | 0 | 0 | `T1078 · T1592` |
| IR-9b009308abd0 | HIGH | `1.14.180[.]89` | 2026-12-25 07:36 | Y | 0 | 0 | `T1078 · T1592` |
| IR-9724cd0717df | HIGH | `129.121.138[.]211` | 2026-12-25 07:51 | Y | 0 | 0 | `T1078 · T1592` |
| IR-1857e375d7ba | HIGH | `185.180.141[.]8` | 2026-12-25 07:53 | Y | 3 | 0 | `T1078` |
| IR-c46fc418a86a | HIGH | `8.211.176[.]157` | 2026-12-25 07:55 | Y | 0 | 0 | `T1078 · T1592` |
| IR-f1c18f43da1c | HIGH | `47.236.29[.]217` | 2026-12-25 08:01 | Y | 0 | 0 | `T1078 · T1592` |
| IR-db766ce61bb9 | HIGH | `8.222.168[.]236` | 2026-12-25 08:03 | Y | 0 | 0 | `T1078 · T1592` |
| IR-e24ad4c7f227 | HIGH | `142.93.51[.]142` | 2026-12-25 08:03 | Y | 0 | 0 | `T1078 · T1592` |
| IR-63610fcd4404 | HIGH | `47.236.151[.]109` | 2026-12-25 08:07 | Y | 0 | 0 | `T1078 · T1592` |
| IR-46807e3ddab1 | HIGH | `172.56.105[.]74` | 2026-12-25 08:08 | Y | 0 | 0 | `T1078 · T1592` |
| IR-98a2af6a5e51 | HIGH | `91.99.6[.]184` | 2026-12-25 08:11 | Y | 0 | 0 | `T1078 · T1592` |
| IR-50d795563165 | HIGH | `47.250.39[.]214` | 2026-12-25 08:13 | Y | 0 | 0 | `T1078 · T1592` |
| IR-5972b7e0413f | HIGH | `134.255.183[.]88` | 2026-12-25 08:14 | Y | 0 | 0 | `T1078 · T1592` |
| IR-eb7ae9b9bce7 | HIGH | `45.61.187[.]220` | 2026-12-25 08:16 | Y | 0 | 0 | `T1078 · T1592` |
| IR-dde6dee0fda2 | HIGH | `47.236.228[.]246` | 2026-12-25 08:17 | Y | 0 | 0 | `T1078 · T1592` |
| IR-7b9acd05ffcb | HIGH | `51.38.224[.]114` | 2026-12-25 08:24 | Y | 0 | 0 | `T1078 · T1592` |
| IR-629fe7d39f7e | HIGH | `8.219.108[.]44` | 2026-12-25 08:25 | Y | 0 | 0 | `T1078 · T1592` |
| IR-33d44fc051cf | HIGH | `35.237.89[.]18` | 2026-12-25 08:26 | Y | 0 | 0 | `T1078` |
| IR-6674c550e114 | HIGH | `35.237.89[.]18` | 2026-12-25 08:28 | Y | 4 | 0 | `T1059.004 · T1078` |
| IR-02f6d2d72e9c | HIGH | `118.145.237[.]236` | 2026-12-25 08:38 | Y | 0 | 0 | `T1078 · T1592` |
| IR-bf59797deefa | HIGH | `195.178.110[.]204` | 2026-12-25 08:54 | Y | 0 | 0 | `T1078` |
| IR-23e5c53fb3f2 | HIGH | `154.124.47[.]40` | 2026-12-25 09:13 | Y | 2 | 1 | `T1021.004 · T1078 · T1105` |
| IR-b372dccf0a6c | HIGH | `154.124.47[.]40` | 2026-12-25 09:13 | Y | 0 | 0 | `T1078 · T1592` |
| IR-34cdf83aed7f | HIGH | `47.79.237[.]142` | 2026-12-25 09:18 | Y | 0 | 0 | `T1078 · T1592` |
| IR-42d3d32cc5d3 | HIGH | `157.230.113[.]25` | 2026-12-25 09:32 | Y | 0 | 0 | `T1078 · T1592` |
| IR-9220d85d816a | HIGH | `8.219.13[.]246` | 2026-12-25 09:37 | Y | 0 | 0 | `T1078 · T1592` |
| IR-3dece773ae79 | HIGH | `202.152.201[.]166` | 2026-12-25 09:43 | Y | 0 | 0 | `T1078 · T1592` |
| IR-9be1056a21ab | HIGH | `92.118.39[.]10` | 2026-12-25 09:44 | Y | 4 | 0 | `T1078 · T1083` |
| IR-9de65e5f6710 | HIGH | `77.90.185[.]29` | 2026-12-25 09:47 | Y | 0 | 0 | `T1078 · T1592` |
| IR-d51e510b6396 | HIGH | `77.90.185[.]29` | 2026-12-25 10:02 | Y | 0 | 0 | `T1078 · T1592` |
| IR-b2a51ec6788e | HIGH | `8.219.182[.]144` | 2026-12-25 10:15 | Y | 0 | 0 | `T1078 · T1592` |
| IR-3d7e264e6b14 | HIGH | `134.209.193[.]165` | 2026-12-25 10:19 | Y | 0 | 0 | `T1078 · T1592` |
| IR-34088dd74baa | HIGH | `152.32.240[.]86` | 2026-12-25 10:22 | Y | 0 | 0 | `T1078 · T1592` |
| IR-a053bd49d5ed | HIGH | `96.78.175[.]36` | 2026-12-25 10:22 | Y | 0 | 0 | `T1078 · T1592` |
| IR-a5bcdd75b78d | HIGH | `110.40.134[.]244` | 2026-12-25 10:24 | Y | 0 | 0 | `T1078 · T1592` |
| IR-ee322be14c5d | HIGH | `92.118.39[.]10` | 2026-12-25 10:25 | Y | 4 | 0 | `T1078 · T1083` |
| IR-feaf2435fba2 | HIGH | `43.139.209[.]243` | 2026-12-25 10:26 | Y | 0 | 0 | `T1078 · T1592` |
| IR-3c56fa1ce2a7 | HIGH | `1.14.180[.]89` | 2026-12-25 10:29 | Y | 0 | 0 | `T1078 · T1592` |
| IR-3d71587d6165 | HIGH | `129.121.141[.]205` | 2026-12-25 10:29 | Y | 0 | 0 | `T1078 · T1592` |
| IR-ebd0e14d3ef5 | HIGH | `43.153.139[.]36` | 2026-12-25 10:32 | Y | 0 | 0 | `T1078 · T1592` |
| IR-b0a25099bc51 | HIGH | `167.172.187[.]11` | 2026-12-25 10:38 | Y | 0 | 0 | `T1078 · T1592` |
| IR-cc74b5388e33 | HIGH | `165.22.62[.]203` | 2026-12-25 10:38 | Y | 0 | 0 | `T1078 · T1592` |
| IR-d8069ecad6c3 | HIGH | `124.223.179[.]31` | 2026-12-25 10:51 | Y | 0 | 0 | `T1078 · T1592` |
| IR-92f85e97c1a3 | HIGH | `76.81.71[.]226` | 2026-12-25 10:53 | Y | 0 | 0 | `T1078 · T1592` |
| IR-2fe92e6ad8ca | HIGH | `43.153.172[.]242` | 2026-12-25 10:54 | Y | 0 | 0 | `T1078 · T1592` |
| IR-28cb5e4a5c34 | HIGH | `92.47.46[.]174` | 2026-12-25 10:55 | Y | 0 | 0 | `T1078 · T1592` |
| IR-4fea5c445edd | HIGH | `81.192.46[.]45` | 2026-12-25 11:02 | Y | 0 | 0 | `T1078 · T1592` |
| IR-a73395c32559 | HIGH | `202.145.0[.]61` | 2026-12-25 11:02 | Y | 0 | 0 | `T1078 · T1592` |
| IR-41ef10d2fc38 | HIGH | `43.108.10[.]122` | 2026-12-25 11:11 | Y | 0 | 0 | `T1078 · T1592` |
| IR-f70f5b41a082 | HIGH | `45.249.111[.]40` | 2026-12-25 11:13 | Y | 0 | 0 | `T1078 · T1592` |
| IR-3a71caeb739b | HIGH | `154.203.172[.]63` | 2026-12-25 11:21 | Y | 0 | 0 | `T1078 · T1592` |
| IR-37b6e921c355 | HIGH | `20.124.29[.]8` | 2026-12-25 11:23 | Y | 0 | 0 | `T1078 · T1592` |
| IR-df089e615e25 | HIGH | `37.60.242[.]96` | 2026-12-25 11:25 | Y | 0 | 0 | `T1078 · T1592` |
| IR-ff29ce13d772 | HIGH | `47.245.102[.]90` | 2026-12-25 11:26 | Y | 0 | 0 | `T1078 · T1592` |
_… 71 more priority case(s) in ir_cases.json_

---

## 📡 Reconnaissance Activity — Grouped by Source IP

> Repeated connect/close sessions with no auth success, commands, or downloads.
> Grouped within a 120-minute window per IP to reduce noise.

| IP | Sessions | First Seen | Last Seen | Duration | Login Attempts | TTPs | Severity |
|---|---|---|---|---|---|---|---|
| `186.195.16[.]41` | **4** | 2026-12-25 08:38 | 2026-12-25 14:12 | 6m | 0 | `T1592` | 🟢 LOW |
| `139.19.117[.]129` | **3** | 2026-12-25 03:01 | 2026-12-25 06:02 | 0m | 6 | `T1110.001 · T1592` | 🟢 LOW |
| `139.19.117[.]129` | **3** | 2026-12-25 08:54 | 2026-12-25 12:54 | 0m | 6 | `T1110.001 · T1592` | 🟢 LOW |
| `139.19.117[.]129` | **2** | 2026-12-25 15:54 | 2026-12-25 16:52 | 0m | 4 | `T1110.001 · T1592` | 🟢 LOW |
| `186.195.16[.]41` | **2** | 2026-12-25 02:56 | 2026-12-25 04:16 | 4m | 0 | `T1592` | 🟢 LOW |
| `45.79.207[.]110` | **2** | 2026-12-25 06:40 | 2026-12-25 08:40 | 0m | 0 | `T1592` | 🟢 LOW |
| `77.239.124[.]208` | **2** | 2026-12-25 11:48 | 2026-12-25 12:23 | 0m | 1 | `T1110.001 · T1592` | 🟢 LOW |
| `92.118.39[.]10` | **2** | 2026-12-25 09:44 | 2026-12-25 10:25 | 0m | 0 | `T1592` | 🟢 LOW |
| `92.118.39[.]14` | **2** | 2026-12-25 13:19 | 2026-12-25 15:14 | 0m | 2 | `T1110.001 · T1592` | 🟢 LOW |
| `1.169.200[.]42` | 1 | 2026-12-25 14:39 | 2026-12-25 14:39 | 10s | 0 | `T1592` | 🟢 LOW |
| `102.88.137[.]213` | 1 | 2026-12-25 04:28 | 2026-12-25 04:28 | 1s | 0 | `T1592` | 🟢 LOW |
| `103.160.131[.]46` | 1 | 2026-12-25 11:34 | 2026-12-25 11:34 | 12s | 0 | `T1592` | 🟢 LOW |
| `103.203.57[.]11` | 1 | 2026-12-25 09:50 | 2026-12-25 09:50 | 0s | 0 | `T1592` | 🟢 LOW |
| `104.238.118[.]239` | 1 | 2026-12-25 15:33 | 2026-12-25 15:35 | 120s | 0 | `T1592` | 🟢 LOW |
| `106.12.167[.]25` | 1 | 2026-12-25 07:43 | 2026-12-25 07:45 | 120s | 0 | `T1592` | 🟢 LOW |
| `111.33.71[.]238` | 1 | 2026-12-25 04:50 | 2026-12-25 04:50 | 0s | 0 | `T1592` | 🟢 LOW |
| `117.50.51[.]119` | 1 | 2026-12-25 12:54 | 2026-12-25 12:56 | 120s | 0 | `T1592` | 🟢 LOW |
| `118.145.237[.]236` | 1 | 2026-12-25 08:06 | 2026-12-25 08:08 | 120s | 0 | `T1592` | 🟢 LOW |
| `119.167.206[.]194` | 1 | 2026-12-25 11:34 | 2026-12-25 11:36 | 120s | 0 | `T1592` | 🟢 LOW |
| `129.80.117[.]189` | 1 | 2026-12-25 07:52 | 2026-12-25 07:52 | 12s | 0 | `T1592` | 🟢 LOW |
| `13.89.123[.]145` | 1 | 2026-12-25 15:03 | 2026-12-25 15:03 | 10s | 0 | `T1592` | 🟢 LOW |
| `134.209.104[.]151` | 1 | 2026-12-25 03:52 | 2026-12-25 03:52 | 0s | 0 | `T1592` | 🟢 LOW |
| `14.103.118[.]177` | 1 | 2026-12-25 03:29 | 2026-12-25 03:31 | 120s | 0 | `T1592` | 🟢 LOW |
| `151.243.11[.]26` | 1 | 2026-12-25 13:27 | 2026-12-25 13:27 | 4s | 0 | `T1592` | 🟢 LOW |
| `151.243.11[.]28` | 1 | 2026-12-25 13:27 | 2026-12-25 13:27 | 3s | 0 | `T1592` | 🟢 LOW |
| `152.32.135[.]168` | 1 | 2026-12-25 10:42 | 2026-12-25 10:43 | 15s | 0 | `T1592` | 🟢 LOW |
| `152.32.208[.]9` | 1 | 2026-12-25 04:34 | 2026-12-25 04:34 | 0s | 0 | `T1592` | 🟢 LOW |
| `165.154.11[.]37` | 1 | 2026-12-25 10:03 | 2026-12-25 10:03 | 0s | 0 | `T1592` | 🟢 LOW |
| `172.56.105[.]74` | 1 | 2026-12-25 08:09 | 2026-12-25 08:09 | 0s | 0 | `T1592` | 🟢 LOW |
| `178.221.50[.]172` | 1 | 2026-12-25 12:25 | 2026-12-25 12:25 | 13s | 0 | `T1592` | 🟢 LOW |
| `18.116.101[.]220` | 1 | 2026-12-25 08:35 | 2026-12-25 08:35 | 9s | 0 | `T1592` | 🟢 LOW |
| `18.218.118[.]203` | 1 | 2026-12-25 04:19 | 2026-12-25 04:19 | 0s | 0 | `T1592` | 🟢 LOW |
| `180.195.101[.]19` | 1 | 2026-12-25 12:57 | 2026-12-25 12:57 | 0s | 0 | `T1592` | 🟢 LOW |
| `185.180.141[.]7` | 1 | 2026-12-25 07:53 | 2026-12-25 07:53 | 5s | 0 | `T1592` | 🟢 LOW |
| `185.180.141[.]8` | 1 | 2026-12-25 07:53 | 2026-12-25 07:53 | 4s | 0 | `T1592` | 🟢 LOW |
| `185.180.141[.]9` | 1 | 2026-12-25 07:53 | 2026-12-25 07:53 | 4s | 0 | `T1592` | 🟢 LOW |
| `186.195.16[.]41` | 1 | 2026-12-25 06:25 | 2026-12-25 06:27 | 120s | 0 | `T1592` | 🟢 LOW |
| `186.195.16[.]41` | 1 | 2026-12-25 16:39 | 2026-12-25 16:41 | 120s | 0 | `T1592` | 🟢 LOW |
| `190.162.113[.]74` | 1 | 2026-12-25 03:49 | 2026-12-25 03:49 | 0s | 0 | `T1592` | 🟢 LOW |
| `193.32.162[.]159` | 1 | 2026-12-25 14:09 | 2026-12-25 14:09 | 2s | 1 | `T1110.001 · T1592` | 🟢 LOW |
| `193.32.162[.]159` | 1 | 2026-12-25 16:51 | 2026-12-25 16:51 | 1s | 1 | `T1110.001 · T1592` | 🟢 LOW |
| `193.32.162[.]84` | 1 | 2026-12-25 13:23 | 2026-12-25 13:24 | 10s | 0 | `T1592` | 🟢 LOW |
| `193.47.62[.]153` | 1 | 2026-12-25 15:01 | 2026-12-25 15:01 | 2s | 1 | `T1110.001 · T1592` | 🟢 LOW |
| `195.178.110[.]228` | 1 | 2026-12-25 03:25 | 2026-12-25 03:25 | 8s | 1 | `T1110.001 · T1592` | 🟢 LOW |
| `197.248.39[.]154` | 1 | 2026-12-25 03:03 | 2026-12-25 03:03 | 9s | 0 | `T1592` | 🟢 LOW |
| `197.86.222[.]127` | 1 | 2026-12-25 07:21 | 2026-12-25 07:21 | 0s | 0 | `T1592` | 🟢 LOW |
| `20.150.195[.]29` | 1 | 2026-12-25 10:02 | 2026-12-25 10:02 | 0s | 0 | `T1592` | 🟢 LOW |
| `20.169.91[.]38` | 1 | 2026-12-25 08:22 | 2026-12-25 08:22 | 9s | 0 | `T1592` | 🟢 LOW |
| `201.77.63[.]32` | 1 | 2026-12-25 03:34 | 2026-12-25 03:34 | 14s | 0 | `T1592` | 🟢 LOW |
| `206.189.57[.]162` | 1 | 2026-12-25 09:20 | 2026-12-25 09:20 | 0s | 0 | `T1592` | 🟢 LOW |
| `213.230.93[.]56` | 1 | 2026-12-25 12:58 | 2026-12-25 12:58 | 0s | 0 | `T1592` | 🟢 LOW |
| `35.210.11[.]252` | 1 | 2026-12-25 05:35 | 2026-12-25 05:35 | 0s | 0 | `T1592` | 🟢 LOW |
| `35.210.12[.]136` | 1 | 2026-12-25 05:26 | 2026-12-25 05:26 | 0s | 0 | `T1592` | 🟢 LOW |
| `35.210.164[.]173` | 1 | 2026-12-25 05:22 | 2026-12-25 05:22 | 2s | 0 | `T1592` | 🟢 LOW |
| `35.210.188[.]215` | 1 | 2026-12-25 03:59 | 2026-12-25 03:59 | 0s | 0 | `T1592` | 🟢 LOW |
| `35.210.21[.]227` | 1 | 2026-12-25 06:04 | 2026-12-25 06:04 | 0s | 0 | `T1592` | 🟢 LOW |
| `35.210.33[.]61` | 1 | 2026-12-25 05:41 | 2026-12-25 05:41 | 0s | 0 | `T1592` | 🟢 LOW |
| `35.210.45[.]240` | 1 | 2026-12-25 03:39 | 2026-12-25 03:39 | 3s | 0 | `T1592` | 🟢 LOW |
| `35.237.89[.]18` | 1 | 2026-12-25 08:26 | 2026-12-25 08:26 | 0s | 0 | `T1592` | 🟢 LOW |
| `40.67.178[.]181` | 1 | 2026-12-25 05:53 | 2026-12-25 05:53 | 0s | 0 | `T1592` | 🟢 LOW |
| `45.153.26[.]252` | 1 | 2026-12-25 14:22 | 2026-12-25 14:22 | 0s | 0 | `T1592` | 🟢 LOW |
| `45.79.145[.]135` | 1 | 2026-12-25 10:35 | 2026-12-25 10:35 | 31s | 0 | `T1592` | 🟢 LOW |
| `45.79.207[.]110` | 1 | 2026-12-25 14:37 | 2026-12-25 14:37 | 0s | 0 | `T1592` | 🟢 LOW |
| `50.116.52[.]178` | 1 | 2026-12-25 06:35 | 2026-12-25 06:35 | 31s | 0 | `T1592` | 🟢 LOW |
| `54.146.247[.]185` | 1 | 2026-12-25 14:34 | 2026-12-25 14:34 | 2s | 0 | `T1592` | 🟢 LOW |
| `64.62.197[.]227` | 1 | 2026-12-25 03:03 | 2026-12-25 03:03 | 2s | 0 | `T1592` | 🟢 LOW |
| `64.62.197[.]81` | 1 | 2026-12-25 04:48 | 2026-12-25 04:48 | 4s | 0 | `T1592` | 🟢 LOW |
| `66.132.159[.]111` | 1 | 2026-12-25 07:49 | 2026-12-25 07:49 | 15s | 0 | `T1592` | 🟢 LOW |
| `66.132.172[.]139` | 1 | 2026-12-25 08:49 | 2026-12-25 08:49 | 2s | 0 | `T1592` | 🟢 LOW |
| `66.132.172[.]176` | 1 | 2026-12-25 12:50 | 2026-12-25 12:50 | 15s | 0 | `T1592` | 🟢 LOW |
| `66.132.172[.]197` | 1 | 2026-12-25 12:52 | 2026-12-25 12:52 | 15s | 0 | `T1592` | 🟢 LOW |
| `66.132.186[.]178` | 1 | 2026-12-25 07:49 | 2026-12-25 07:49 | 9s | 0 | `T1592` | 🟢 LOW |
| `66.132.195[.]59` | 1 | 2026-12-25 15:33 | 2026-12-25 15:33 | 15s | 0 | `T1592` | 🟢 LOW |
| `66.132.224[.]228` | 1 | 2026-12-25 07:53 | 2026-12-25 07:53 | 14s | 0 | `T1592` | 🟢 LOW |
| `66.132.224[.]232` | 1 | 2026-12-25 12:51 | 2026-12-25 12:51 | 14s | 0 | `T1592` | 🟢 LOW |
| `66.132.224[.]83` | 1 | 2026-12-25 07:48 | 2026-12-25 07:49 | 15s | 0 | `T1592` | 🟢 LOW |
| `66.132.224[.]89` | 1 | 2026-12-25 05:45 | 2026-12-25 05:45 | 1s | 0 | `T1592` | 🟢 LOW |
| `67.180.35[.]115` | 1 | 2026-12-25 10:16 | 2026-12-25 10:16 | 5s | 0 | `T1592` | 🟢 LOW |
| `70.32.86[.]195` | 1 | 2026-12-25 06:02 | 2026-12-25 06:02 | 0s | 0 | `T1592` | 🟢 LOW |
| `70.32.86[.]195` | 1 | 2026-12-25 15:17 | 2026-12-25 15:17 | 0s | 0 | `T1592` | 🟢 LOW |
| `77.239.124[.]168` | 1 | 2026-12-25 08:45 | 2026-12-25 08:45 | 0s | 0 | `T1592` | 🟢 LOW |
| `77.239.124[.]168` | 1 | 2026-12-25 11:50 | 2026-12-25 11:50 | 0s | 0 | `T1592` | 🟢 LOW |
| `77.239.124[.]168` | 1 | 2026-12-25 15:13 | 2026-12-25 15:13 | 0s | 0 | `T1592` | 🟢 LOW |
| `80.94.92[.]69` | 1 | 2026-12-25 14:08 | 2026-12-25 14:08 | 3s | 1 | `T1110.001 · T1592` | 🟢 LOW |
| `81.24.135[.]206` | 1 | 2026-12-25 04:08 | 2026-12-25 04:08 | 14s | 0 | `T1592` | 🟢 LOW |
| `85.155.15[.]188` | 1 | 2026-12-25 13:19 | 2026-12-25 13:19 | 10s | 0 | `T1592` | 🟢 LOW |
| `85.217.140[.]46` | 1 | 2026-12-25 10:53 | 2026-12-25 10:53 | 0s | 0 | `T1592` | 🟢 LOW |
| `85.217.140[.]54` | 1 | 2026-12-25 13:59 | 2026-12-25 13:59 | 0s | 0 | `T1592` | 🟢 LOW |
| `85.217.149[.]4` | 1 | 2026-12-25 04:47 | 2026-12-25 04:47 | 0s | 0 | `T1592` | 🟢 LOW |
| `89.248.172[.]12` | 1 | 2026-12-25 12:15 | 2026-12-25 12:15 | 31s | 0 | `T1592` | 🟢 LOW |
| `91.218.102[.]44` | 1 | 2026-12-25 10:56 | 2026-12-25 10:56 | 13s | 0 | `T1592` | 🟢 LOW |
| `92.118.39[.]10` | 1 | 2026-12-25 13:20 | 2026-12-25 13:20 | 0s | 0 | `T1592` | 🟢 LOW |
| `92.118.39[.]71` | 1 | 2026-12-25 06:19 | 2026-12-25 06:19 | 5s | 1 | `T1110.001 · T1592` | 🟢 LOW |
| `99.238.32[.]147` | 1 | 2026-12-25 04:21 | 2026-12-25 04:21 | 0s | 0 | `T1592` | 🟢 LOW |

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
| `206.189.57[.]162` | DE | DigitalOcean, LLC | **100** ⚠️ | 0 |
| `220.118.173[.]234` | KR | Korea Telecom | **100** ⚠️ | 50 |
| `92.118.39[.]71` | RO | DMZHOST | **100** ⚠️ | 50 |
| `91.99.6[.]184` | DE | Hetzner Online GmbH | **100** ⚠️ | 0 |
| `35.210.33[.]61` | BE | Google LLC | **100** ⚠️ | 50 |
| `20.169.91[.]38` | US | Microsoft Corporation | **100** ⚠️ | 50 |
| `47.237.146[.]184` | SG | Alibaba Cloud LLC | **100** ⚠️ | 13 |
| `85.217.140[.]54` | FR | Modat B.V. | **100** ⚠️ | 50 |
| `71.27.86[.]44` | US | Comcast Cable Communications, LLC | **100** ⚠️ | 50 |
| `45.249.111[.]40` | IN | DATA 101 Solutions Private Limited | **100** ⚠️ | 50 |

---

## 🎯 Top TTPs Observed (MITRE ATT&CK)

| TTP ID | Count |
|---|---|
| [T1592](https://attack.mitre.org/techniques/T1592) | 230 |
| [T1078](https://attack.mitre.org/techniques/T1078) | 197 |
| [T1059.004](https://attack.mitre.org/techniques/T1059/004) | 26 |
| [T1110.001](https://attack.mitre.org/techniques/T1110/001) | 17 |
| [T1083](https://attack.mitre.org/techniques/T1083) | 9 |

---

## 🔕 False Positive Summary (51 filtered)

| Reason | Count |
|---|---|
| AbuseIPDB score 0 below threshold 25 | 20 |
| AbuseIPDB score 13 below threshold 25 | 2 |
| AbuseIPDB score 16 below threshold 25 | 1 |
| AbuseIPDB score 22 below threshold 25 | 1 |
| AbuseIPDB score 23 below threshold 25 | 1 |
| AbuseIPDB score 24 below threshold 25 | 3 |
| AbuseIPDB score 5 below threshold 25 | 1 |
| Mass-scanner pattern: no commands, no downloads, ≤2 login attempts | 22 |

> FP threshold: AbuseIPDB score < 25. Known scanner ISPs auto-filtered.

---

## ⚙️ Pipeline Health

| Tool | Role | Status |
|---|---|---|
| Tool 05  | Network Monitor (port 2222) | ✅ HEALTHY |
| Tool 26  | Incident Timeline Generator | ✅ 354 cases |
| Tool 34  | Credential Extractor        | ✅ 2071 attempts |
| Tool 35  | SSH Fingerprint Aggregator  | ✅ 30 fingerprints |
| Tool 36  | Command Clustering          | ✅ 41 clusters |
| Tool 27  | Threat Intel Feeder         | ✅ 255 IPs enriched |
| Tool 29  | False Positive Tracker      | ✅ 51 filtered (14.4%) |
| Tool 30  | Metric Exporter             | ✅ stats.json written |
| Tool 30b | ASN Clustering              | ✅ 92 ASNs |
| Tool 31  | Malware Analyzer            | ✅ 49 files |
| Tool 33  | YARA Classifier             | ✅ 39 classified |
| Tool 28  | SOC Handover Report         | ✅ This report (v2.2) |

> **Report grouping:** 196 priority case(s) shown individually · 94 recon entry/entries in table (9 group(s) consolidating 22 session(s)).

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
_Report time: 2026-12-25T18:04:37Z_
