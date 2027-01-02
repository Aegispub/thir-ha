# 🛡 THIR · SOC Shift Handover Report

| Field | Value |
|---|---|
| **Report Date** | 2027-01-02 |
| **Generated At** | 2027-01-02T03:58:04Z |
| **Shift Time** | 03:58 UTC |
| **Honeypot Status** | ✅ HEALTHY |
| **Source** | Cowrie SSH Honeypot · Oracle Cloud HA · Port 2222 |

---

## 📊 Executive Summary

| Metric | Value |
|---|---|
| Total Sessions Captured | **109** |
| Confirmed Threats | **104** |
| False Positives Filtered | **5** (4.6%) |
| Unique Attacker IPs | **94** |
| Countries of Origin | **26** |
| High Severity Cases | **78** |
| Medium Severity Cases | **0** |
| Low Severity Cases | **31** |
| Malware Samples Analyzed | **9** HIGH · **24** MED · 0 empty upload attempt(s) |

---

## 🔑 Credential Intelligence

| Metric | Value |
|---|---|
| Total Auth Attempts | **1649** |
| Unique Credential Pairs | **1608** |
| Unique Usernames | **458** |
| Unique Passwords | **1147** |
| Successful Auth Pairs | **1639** |

**Top Usernames:**

| Username | Attempts |
|---|---|
| `root` | 481 |
| `ubuntu` | 313 |
| `admin` | 34 |
| `user` | 28 |
| `deploy` | 23 |

**Top Passwords:**

| Password | Attempts |
|---|---|
| `123456` | 81 |
| `123` | 40 |
| `1234` | 29 |
| `root` | 21 |
| `12345678` | 19 |

**Top Credential Pairs:**

| Username | Password | Attempts |
|---|---|---|
| `oracle` | `oracle123` | 3 |
| `app` | `app` | 3 |
| `root` | `xc3511` | 3 |
| `ftpuser` | `ftpuser` | 3 |
| `admin` | `vivo12345` | 3 |

**⚠️ Successful Auth Pairs (Priority — cross-reference with IR cases):**

| Username | Password | Source IP | Timestamp |
|---|---|---|---|
| `user` | `root` | `93.123.109.181` | 2027-01-02T00:00:32 |
| `ubuntu` | `user1234` | `47.236.105.25` | 2027-01-02T00:00:35 |
| `ubuntu` | `XIZclu6edVob` | `47.236.105.25` | 2027-01-02T00:00:36 |
| `root` | `1234567` | `80.94.92.179` | 2027-01-02T00:02:23 |
| `ubuntu` | `Admin123!` | `10.0.0.73` | 2027-01-02T00:03:10 |
| `ubuntu` | `Xc1L5FxacyIq` | `10.0.0.73` | 2027-01-02T00:03:11 |
| `ubuntu` | `1qa@WS3ed` | `51.170.135.101` | 2027-01-02T00:04:25 |
| `ubuntu` | `pp2pjQ71lCsa` | `51.170.135.101` | 2027-01-02T00:04:25 |
| `user` | `admin` | `93.123.109.181` | 2027-01-02T00:09:43 |
| `root` | `1234567890` | `80.94.92.179` | 2027-01-02T00:11:13 |
| `ubuntu` | `Abc@123456` | `176.31.43.255` | 2027-01-02T00:12:11 |
| `ubuntu` | `U0DkFc9nGRgZ` | `176.31.43.255` | 2027-01-02T00:12:12 |
| `ubuntu` | `1qaz@WSX!QAZ` | `10.0.0.73` | 2027-01-02T00:12:48 |
| `ubuntu` | `a5aSWEF4lL7B` | `10.0.0.73` | 2027-01-02T00:12:48 |
| `ubuntu` | `qwaszx` | `10.0.0.73` | 2027-01-02T00:13:22 |
| `ubuntu` | `xHAexUIuDK3M` | `10.0.0.73` | 2027-01-02T00:13:24 |
| `ubuntu` | `abcd-1234` | `10.0.0.73` | 2027-01-02T00:16:51 |
| `ubuntu` | `NzvekGpXhuok` | `10.0.0.73` | 2027-01-02T00:16:51 |
| `ubuntu` | `1a2b3c!@#` | `10.0.0.73` | 2027-01-02T00:17:19 |
| `ubuntu` | `Sl3R4YHobv2c` | `10.0.0.73` | 2027-01-02T00:17:20 |
_… 1619 more successful pair(s) in credentials.json_

---

## 🖥 SSH Fingerprint Intelligence

| Metric | Value |
|---|---|
| Total Sessions Parsed | **109** |
| Sessions with Fingerprint | **9** |
| Unique HASSH Fingerprints | **9** |

**Client Family Distribution:**

| Client Family | Sessions |
|---|---|
| OpenSSH | 63 |
| Go SSH scanner | 19 |
| Unknown | 1 |

**⚠️ Botnet/Scanner KEX Signatures Detected:**

| HASSH | Signature | Sessions | IPs |
|---|---|---|---|
| `f02b0c462905...` | libssh-based | 63 | 62 |
| `16443846184e...` | Generic scanner | 7 | 5 |
| `2ec37a7cc8da...` | Mirai/variant | 3 | 1 |
| `0a07365cc01f...` | Generic scanner | 3 | 1 |
| `084386fa7ae5...` | Mirai/variant | 2 | 2 |

**Top Fingerprints:**

| HASSH | Client | Sessions | IPs | Botnet Sig |
|---|---|---|---|---|
| `f02b0c462905...` | OpenSSH | 63 | 62 | libssh-based |
| `16443846184e...` | Go SSH scanner | 7 | 5 | Generic scanner |
| `2ec37a7cc8da...` | Go SSH scanner | 3 | 1 | Mirai/variant |
| `0a07365cc01f...` | Go SSH scanner | 3 | 1 | Generic scanner |
| `084386fa7ae5...` | Go SSH scanner | 2 | 2 | Mirai/variant |
| `7d01d047ace6...` | Go SSH scanner | 2 | 2 | Mirai/variant |
| `4060bb2b0e83...` | Go SSH scanner | 1 | 1 | Generic scanner |
| `95420f9d932d...` | Unknown | 1 | 1 | — |

---

## 🌐 ASN Cluster Intelligence

| Metric | Value |
|---|---|
| Total IPs Analysed | **94** |
| Unique ASNs | **37** |
| High-Risk ASNs | **36** |
| Anon Infrastructure ASNs | **0** |

**Top Attack ASNs:**

| ASN | Provider | IPs | Risk |
|---|---|---|---|
| `AS0` |  | 28 | HIGH |
| `AS45102` | Alibaba (US) Technology Co., Ltd. | 13 | HIGH |
| `AS14061` | DigitalOcean, LLC | 6 | HIGH |
| `AS31898` | Oracle Corporation | 4 | HIGH |
| `AS37963` | Hangzhou Alibaba Advertising Co.,Ltd. | 2 | HIGH |
| `AS8075` | Microsoft Corporation | 2 | HIGH |
| `AS24961` | WIIT AG | 2 | HIGH |
| `AS16276` | OVH SAS | 2 | HIGH |

---

---

## 🚨 Priority Cases — Immediate Attention (78)

> Cases with auth success, command execution, or file downloads.
> Each requires individual review. Never grouped.

### 🔴 HIGH · IR-4186ae76e630

| Field | Detail |
|---|---|
| **Source IP** | `93.123.109[.]181` |
| **First Seen** | 2027-01-02 00:00 |
| **Last Seen** | 2027-01-02 00:00 |
| **Session Duration** | 1s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `/bin/./uname -s -v -n -r -m` |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2027-01-02 00:00:32` | `cowrie.session.connect` |
| `2027-01-02 00:00:32` | `cowrie.client.version` |
| `2027-01-02 00:00:32` | `cowrie.client.kex` |
| `2027-01-02 00:00:32` | `cowrie.login.success` |
| `2027-01-02 00:00:33` | `cowrie.session.params` |
| `2027-01-02 00:00:33` | `cowrie.command.input` |
| `2027-01-02 00:00:34` | `cowrie.log.closed` |
| `2027-01-02 00:00:34` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `93.123.109[.]181` to AbuseIPDB if not already reported
- [ ] Block `93.123.109[.]181` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-149de5b3342c

| Field | Detail |
|---|---|
| **Source IP** | `47.236.105[.]25` |
| **First Seen** | 2027-01-02 00:00 |
| **Last Seen** | 2027-01-02 00:00 |
| **Session Duration** | 3s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2027-01-02 00:00:33` | `cowrie.session.connect` |
| `2027-01-02 00:00:33` | `cowrie.client.version` |
| `2027-01-02 00:00:33` | `cowrie.client.kex` |
| `2027-01-02 00:00:35` | `cowrie.login.success` |
| `2027-01-02 00:00:37` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `47.236.105[.]25` to AbuseIPDB if not already reported
- [ ] Block `47.236.105[.]25` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-897ae43c2088

| Field | Detail |
|---|---|
| **Source IP** | `80.94.92[.]179` |
| **First Seen** | 2027-01-02 00:02 |
| **Last Seen** | 2027-01-02 00:02 |
| **Session Duration** | 22s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_e83344f797c1d2890687be42fb3a31e4_small_control'"'"' '"'"'check_e83344f797c1d2890687be42fb3a31e4'"'"'', printf '\n%s|%s\n' 'check_e83344f797c1d2890687be42fb3a31e4_small_control' 'check_e83344f797c1d2890687be42fb3a31e4', sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_e83344f797c1d2890687be42fb3a31e4_small_math'"'"' "$((621*809+80))"', (621*809+80, printf '\n%s|%s\n' 'check_e83344f797c1d2890687be42fb3a31e4_small_math' ")"` |
| **TTPs (MITRE)** | T1059.004 · T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2027-01-02 00:02:14` | `cowrie.session.connect` |
| `2027-01-02 00:02:16` | `cowrie.client.version` |
| `2027-01-02 00:02:16` | `cowrie.client.kex` |
| `2027-01-02 00:02:23` | `cowrie.login.success` |
| `2027-01-02 00:02:26` | `cowrie.client.size` |
| `2027-01-02 00:02:28` | `cowrie.session.params` |
| `2027-01-02 00:02:30` | `cowrie.command.input` |
| `2027-01-02 00:02:30` | `cowrie.command.input` |
| `2027-01-02 00:02:30` | `cowrie.command.input` |
| `2027-01-02 00:02:30` | `cowrie.command.input` |
| `2027-01-02 00:02:30` | `cowrie.command.input` |
| `2027-01-02 00:02:30` | `cowrie.command.input` |
| `2027-01-02 00:02:30` | `cowrie.command.input` |
| `2027-01-02 00:02:30` | `cowrie.command.input` |
| `2027-01-02 00:02:30` | `cowrie.command.input` |
| … | _47 more event(s) — see ir_cases.json_ |

**Recommended Actions:**
- [ ] Submit `80.94.92[.]179` to AbuseIPDB if not already reported
- [ ] Block `80.94.92[.]179` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-55c72b6d5eae

| Field | Detail |
|---|---|
| **Source IP** | `51.170.135[.]101` |
| **First Seen** | 2027-01-02 00:04 |
| **Last Seen** | 2027-01-02 00:04 |
| **Session Duration** | 1s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2027-01-02 00:04:24` | `cowrie.session.connect` |
| `2027-01-02 00:04:24` | `cowrie.client.version` |
| `2027-01-02 00:04:24` | `cowrie.client.kex` |
| `2027-01-02 00:04:25` | `cowrie.login.success` |
| `2027-01-02 00:04:25` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `51.170.135[.]101` to AbuseIPDB if not already reported
- [ ] Block `51.170.135[.]101` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-11fa1424eee0

| Field | Detail |
|---|---|
| **Source IP** | `80.94.92[.]179` |
| **First Seen** | 2027-01-02 00:11 |
| **Last Seen** | 2027-01-02 00:11 |
| **Session Duration** | 10s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2027-01-02 00:11:04` | `cowrie.session.connect` |
| `2027-01-02 00:11:07` | `cowrie.client.version` |
| `2027-01-02 00:11:07` | `cowrie.client.kex` |
| `2027-01-02 00:11:13` | `cowrie.login.success` |
| `2027-01-02 00:11:14` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `80.94.92[.]179` to AbuseIPDB if not already reported
- [ ] Block `80.94.92[.]179` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-90e751bcae80

| Field | Detail |
|---|---|
| **Source IP** | `176.31.43[.]255` |
| **First Seen** | 2027-01-02 00:12 |
| **Last Seen** | 2027-01-02 00:12 |
| **Session Duration** | 1s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2027-01-02 00:12:10` | `cowrie.session.connect` |
| `2027-01-02 00:12:10` | `cowrie.client.version` |
| `2027-01-02 00:12:10` | `cowrie.client.kex` |
| `2027-01-02 00:12:11` | `cowrie.login.success` |
| `2027-01-02 00:12:12` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `176.31.43[.]255` to AbuseIPDB if not already reported
- [ ] Block `176.31.43[.]255` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-90b643f54021

| Field | Detail |
|---|---|
| **Source IP** | `8.138.213[.]141` |
| **First Seen** | 2027-01-02 00:23 |
| **Last Seen** | 2027-01-02 00:24 |
| **Session Duration** | 3s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2027-01-02 00:23:57` | `cowrie.session.connect` |
| `2027-01-02 00:23:57` | `cowrie.client.version` |
| `2027-01-02 00:23:57` | `cowrie.client.kex` |
| `2027-01-02 00:23:58` | `cowrie.login.success` |
| `2027-01-02 00:24:00` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `8.138.213[.]141` to AbuseIPDB if not already reported
- [ ] Block `8.138.213[.]141` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-f84c48d8ca51

| Field | Detail |
|---|---|
| **Source IP** | `159.223.219[.]109` |
| **First Seen** | 2027-01-02 00:25 |
| **Last Seen** | 2027-01-02 00:25 |
| **Session Duration** | 1s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2027-01-02 00:25:22` | `cowrie.session.connect` |
| `2027-01-02 00:25:22` | `cowrie.client.version` |
| `2027-01-02 00:25:22` | `cowrie.client.kex` |
| `2027-01-02 00:25:23` | `cowrie.login.success` |
| `2027-01-02 00:25:24` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `159.223.219[.]109` to AbuseIPDB if not already reported
- [ ] Block `159.223.219[.]109` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-807e4fb7943c

| Field | Detail |
|---|---|
| **Source IP** | `156.227.238[.]219` |
| **First Seen** | 2027-01-02 00:30 |
| **Last Seen** | 2027-01-02 00:30 |
| **Session Duration** | 2s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2027-01-02 00:30:28` | `cowrie.session.connect` |
| `2027-01-02 00:30:28` | `cowrie.client.version` |
| `2027-01-02 00:30:28` | `cowrie.client.kex` |
| `2027-01-02 00:30:29` | `cowrie.login.success` |
| `2027-01-02 00:30:30` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `156.227.238[.]219` to AbuseIPDB if not already reported
- [ ] Block `156.227.238[.]219` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-e32e11a50d22

| Field | Detail |
|---|---|
| **Source IP** | `36.95.221[.]140` |
| **First Seen** | 2027-01-02 00:30 |
| **Last Seen** | 2027-01-02 00:30 |
| **Session Duration** | 3s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2027-01-02 00:30:38` | `cowrie.session.connect` |
| `2027-01-02 00:30:38` | `cowrie.client.version` |
| `2027-01-02 00:30:38` | `cowrie.client.kex` |
| `2027-01-02 00:30:40` | `cowrie.login.success` |
| `2027-01-02 00:30:42` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `36.95.221[.]140` to AbuseIPDB if not already reported
- [ ] Block `36.95.221[.]140` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-69d0349651ee

| Field | Detail |
|---|---|
| **Source IP** | `47.82.101[.]195` |
| **First Seen** | 2027-01-02 00:33 |
| **Last Seen** | 2027-01-02 00:33 |
| **Session Duration** | 3s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2027-01-02 00:33:55` | `cowrie.session.connect` |
| `2027-01-02 00:33:55` | `cowrie.client.version` |
| `2027-01-02 00:33:55` | `cowrie.client.kex` |
| `2027-01-02 00:33:56` | `cowrie.login.success` |
| `2027-01-02 00:33:58` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `47.82.101[.]195` to AbuseIPDB if not already reported
- [ ] Block `47.82.101[.]195` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-904f8f04a388

| Field | Detail |
|---|---|
| **Source IP** | `99.92.204[.]98` |
| **First Seen** | 2027-01-02 00:37 |
| **Last Seen** | 2027-01-02 00:37 |
| **Session Duration** | 0s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2027-01-02 00:37:10` | `cowrie.session.connect` |
| `2027-01-02 00:37:10` | `cowrie.client.version` |
| `2027-01-02 00:37:10` | `cowrie.client.kex` |
| `2027-01-02 00:37:11` | `cowrie.login.success` |
| `2027-01-02 00:37:11` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `99.92.204[.]98` to AbuseIPDB if not already reported
- [ ] Block `99.92.204[.]98` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-209eac871a0e

| Field | Detail |
|---|---|
| **Source IP** | `47.80.6[.]223` |
| **First Seen** | 2027-01-02 00:40 |
| **Last Seen** | 2027-01-02 00:40 |
| **Session Duration** | 2s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2027-01-02 00:40:46` | `cowrie.session.connect` |
| `2027-01-02 00:40:46` | `cowrie.client.version` |
| `2027-01-02 00:40:46` | `cowrie.client.kex` |
| `2027-01-02 00:40:47` | `cowrie.login.success` |
| `2027-01-02 00:40:49` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `47.80.6[.]223` to AbuseIPDB if not already reported
- [ ] Block `47.80.6[.]223` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-011d34403b32

| Field | Detail |
|---|---|
| **Source IP** | `101.42.235[.]213` |
| **First Seen** | 2027-01-02 00:41 |
| **Last Seen** | 2027-01-02 00:43 |
| **Session Duration** | 117s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2027-01-02 00:41:06` | `cowrie.session.connect` |
| `2027-01-02 00:41:06` | `cowrie.client.version` |
| `2027-01-02 00:41:06` | `cowrie.client.kex` |
| `2027-01-02 00:41:08` | `cowrie.login.success` |
| `2027-01-02 00:43:03` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `101.42.235[.]213` to AbuseIPDB if not already reported
- [ ] Block `101.42.235[.]213` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-16faba71c2db

| Field | Detail |
|---|---|
| **Source IP** | `92.118.39[.]10` |
| **First Seen** | 2027-01-02 00:41 |
| **Last Seen** | 2027-01-02 00:44 |
| **Session Duration** | 180s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2027-01-02 00:41:50` | `cowrie.session.connect` |
| `2027-01-02 00:41:50` | `cowrie.login.success` |
| `2027-01-02 00:41:50` | `cowrie.session.params` |
| `2027-01-02 00:44:50` | `cowrie.log.closed` |
| `2027-01-02 00:44:50` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `92.118.39[.]10` to AbuseIPDB if not already reported
- [ ] Block `92.118.39[.]10` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-9eced164f50b

| Field | Detail |
|---|---|
| **Source IP** | `51.124.186[.]154` |
| **First Seen** | 2027-01-02 00:43 |
| **Last Seen** | 2027-01-02 00:43 |
| **Session Duration** | 1s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2027-01-02 00:43:06` | `cowrie.session.connect` |
| `2027-01-02 00:43:06` | `cowrie.client.version` |
| `2027-01-02 00:43:06` | `cowrie.client.kex` |
| `2027-01-02 00:43:07` | `cowrie.login.success` |
| `2027-01-02 00:43:08` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `51.124.186[.]154` to AbuseIPDB if not already reported
- [ ] Block `51.124.186[.]154` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-46632ad3004d

| Field | Detail |
|---|---|
| **Source IP** | `72.253.251[.]3` |
| **First Seen** | 2027-01-02 00:43 |
| **Last Seen** | 2027-01-02 00:43 |
| **Session Duration** | 1s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2027-01-02 00:43:47` | `cowrie.session.connect` |
| `2027-01-02 00:43:47` | `cowrie.client.version` |
| `2027-01-02 00:43:47` | `cowrie.client.kex` |
| `2027-01-02 00:43:47` | `cowrie.login.success` |
| `2027-01-02 00:43:48` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `72.253.251[.]3` to AbuseIPDB if not already reported
- [ ] Block `72.253.251[.]3` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-e9482b716d3c

| Field | Detail |
|---|---|
| **Source IP** | `65.108.89[.]193` |
| **First Seen** | 2027-01-02 00:46 |
| **Last Seen** | 2027-01-02 00:46 |
| **Session Duration** | 1s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2027-01-02 00:46:36` | `cowrie.session.connect` |
| `2027-01-02 00:46:36` | `cowrie.client.version` |
| `2027-01-02 00:46:36` | `cowrie.client.kex` |
| `2027-01-02 00:46:36` | `cowrie.login.success` |
| `2027-01-02 00:46:37` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `65.108.89[.]193` to AbuseIPDB if not already reported
- [ ] Block `65.108.89[.]193` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-45894ac2c5f5

| Field | Detail |
|---|---|
| **Source IP** | `182.253.79[.]195` |
| **First Seen** | 2027-01-02 00:50 |
| **Last Seen** | 2027-01-02 00:50 |
| **Session Duration** | 3s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2027-01-02 00:50:45` | `cowrie.session.connect` |
| `2027-01-02 00:50:45` | `cowrie.client.version` |
| `2027-01-02 00:50:45` | `cowrie.client.kex` |
| `2027-01-02 00:50:46` | `cowrie.login.success` |
| `2027-01-02 00:50:49` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `182.253.79[.]195` to AbuseIPDB if not already reported
- [ ] Block `182.253.79[.]195` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-52ae4457d10b

| Field | Detail |
|---|---|
| **Source IP** | `2.57.122[.]166` |
| **First Seen** | 2027-01-02 00:52 |
| **Last Seen** | 2027-01-02 00:52 |
| **Session Duration** | 1s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `/bin/./uname -s -v -n -r -m` |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2027-01-02 00:52:24` | `cowrie.session.connect` |
| `2027-01-02 00:52:24` | `cowrie.client.version` |
| `2027-01-02 00:52:25` | `cowrie.client.kex` |
| `2027-01-02 00:52:25` | `cowrie.login.success` |
| `2027-01-02 00:52:26` | `cowrie.session.params` |
| `2027-01-02 00:52:26` | `cowrie.command.input` |
| `2027-01-02 00:52:26` | `cowrie.log.closed` |
| `2027-01-02 00:52:26` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `2.57.122[.]166` to AbuseIPDB if not already reported
- [ ] Block `2.57.122[.]166` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-9caab5e93c67

| Field | Detail |
|---|---|
| **Source IP** | `171.248.160[.]179` |
| **First Seen** | 2027-01-02 00:53 |
| **Last Seen** | 2027-01-02 00:53 |
| **Session Duration** | 3s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2027-01-02 00:53:15` | `cowrie.session.connect` |
| `2027-01-02 00:53:15` | `cowrie.client.version` |
| `2027-01-02 00:53:15` | `cowrie.client.kex` |
| `2027-01-02 00:53:16` | `cowrie.login.success` |
| `2027-01-02 00:53:18` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `171.248.160[.]179` to AbuseIPDB if not already reported
- [ ] Block `171.248.160[.]179` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-42dd4541b463

| Field | Detail |
|---|---|
| **Source IP** | `164.90.142[.]33` |
| **First Seen** | 2027-01-02 00:53 |
| **Last Seen** | 2027-01-02 00:53 |
| **Session Duration** | 0s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2027-01-02 00:53:21` | `cowrie.session.connect` |
| `2027-01-02 00:53:21` | `cowrie.client.version` |
| `2027-01-02 00:53:21` | `cowrie.client.kex` |
| `2027-01-02 00:53:21` | `cowrie.login.success` |
| `2027-01-02 00:53:21` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `164.90.142[.]33` to AbuseIPDB if not already reported
- [ ] Block `164.90.142[.]33` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-8af5bb0be966

| Field | Detail |
|---|---|
| **Source IP** | `52.118.184[.]144` |
| **First Seen** | 2027-01-02 00:54 |
| **Last Seen** | 2027-01-02 00:54 |
| **Session Duration** | 0s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2027-01-02 00:54:16` | `cowrie.session.connect` |
| `2027-01-02 00:54:16` | `cowrie.client.version` |
| `2027-01-02 00:54:16` | `cowrie.client.kex` |
| `2027-01-02 00:54:17` | `cowrie.login.success` |
| `2027-01-02 00:54:17` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `52.118.184[.]144` to AbuseIPDB if not already reported
- [ ] Block `52.118.184[.]144` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-93dc9682ce3b

| Field | Detail |
|---|---|
| **Source IP** | `47.84.46[.]181` |
| **First Seen** | 2027-01-02 00:54 |
| **Last Seen** | 2027-01-02 00:54 |
| **Session Duration** | 3s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2027-01-02 00:54:38` | `cowrie.session.connect` |
| `2027-01-02 00:54:38` | `cowrie.client.version` |
| `2027-01-02 00:54:38` | `cowrie.client.kex` |
| `2027-01-02 00:54:40` | `cowrie.login.success` |
| `2027-01-02 00:54:41` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `47.84.46[.]181` to AbuseIPDB if not already reported
- [ ] Block `47.84.46[.]181` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-a1c24eb48839

| Field | Detail |
|---|---|
| **Source IP** | `77.239.124[.]246` |
| **First Seen** | 2027-01-02 00:57 |
| **Last Seen** | 2027-01-02 00:57 |
| **Session Duration** | 5s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `uname -s -v -n -r -m` |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2027-01-02 00:57:18` | `cowrie.session.connect` |
| `2027-01-02 00:57:18` | `cowrie.client.version` |
| `2027-01-02 00:57:18` | `cowrie.client.kex` |
| `2027-01-02 00:57:20` | `cowrie.login.success` |
| `2027-01-02 00:57:22` | `cowrie.session.params` |
| `2027-01-02 00:57:22` | `cowrie.command.input` |
| `2027-01-02 00:57:23` | `cowrie.log.closed` |
| `2027-01-02 00:57:23` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `77.239.124[.]246` to AbuseIPDB if not already reported
- [ ] Block `77.239.124[.]246` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### Additional priority cases (53) — compact view

| Case | Severity | Source IP | First Seen | Auth | Cmds | DL | TTPs |
|---|---|---|---|---|---|---|---|
| IR-36f3278b336a | HIGH | `37.202.226[.]159` | 2027-01-02 00:57 | Y | 0 | 0 | `T1078 · T1592` |
| IR-33001b12d602 | HIGH | `8.222.143[.]24` | 2027-01-02 00:58 | Y | 0 | 0 | `T1078 · T1592` |
| IR-49d894f6ecde | HIGH | `2.57.122[.]165` | 2027-01-02 00:59 | Y | 1 | 0 | `T1078 · T1592` |
| IR-d06b0d2bdd09 | HIGH | `47.83.27[.]244` | 2027-01-02 00:59 | Y | 0 | 0 | `T1078 · T1592` |
| IR-e3c797f4742c | HIGH | `129.121.151[.]7` | 2027-01-02 00:59 | Y | 0 | 0 | `T1078 · T1592` |
| IR-d691cf64eec5 | HIGH | `52.172.177[.]191` | 2027-01-02 01:00 | Y | 0 | 0 | `T1078 · T1592` |
| IR-7e88bb77ef1b | HIGH | `159.223.37[.]230` | 2027-01-02 01:01 | Y | 0 | 0 | `T1078 · T1592` |
| IR-a3592beebbcc | HIGH | `45.194.92[.]21` | 2027-01-02 01:01 | Y | 0 | 0 | `T1078 · T1592` |
| IR-17bdffa6b2da | HIGH | `129.121.138[.]48` | 2027-01-02 01:03 | Y | 0 | 0 | `T1078 · T1592` |
| IR-13a94abc9f85 | HIGH | `45.175.67[.]2` | 2027-01-02 01:06 | Y | 0 | 0 | `T1078 · T1592` |
| IR-ac34bea9dc64 | HIGH | `47.236.171[.]170` | 2027-01-02 01:09 | Y | 0 | 0 | `T1078 · T1592` |
| IR-a135771bea9f | HIGH | `64.227.1[.]78` | 2027-01-02 01:10 | Y | 0 | 0 | `T1078 · T1592` |
| IR-8b6269c8e1c6 | HIGH | `196.189.126[.]28` | 2027-01-02 01:12 | Y | 0 | 0 | `T1078 · T1592` |
| IR-f93a69346d48 | HIGH | `46.228.205[.]236` | 2027-01-02 01:21 | Y | 0 | 0 | `T1078 · T1592` |
| IR-a341bec3d692 | HIGH | `157.230.252[.]135` | 2027-01-02 01:22 | Y | 3 | 0 | `T1078 · T1083` |
| IR-99c4ca1ec0f6 | HIGH | `157.230.252[.]135` | 2027-01-02 01:22 | Y | 4 | 0 | `T1078 · T1083` |
| IR-c2782e7ab16f | HIGH | `178.104.240[.]76` | 2027-01-02 01:22 | Y | 0 | 0 | `T1078 · T1592` |
| IR-913eb01d79c0 | HIGH | `103.189.89[.]145` | 2027-01-02 01:26 | Y | 0 | 0 | `T1078 · T1592` |
| IR-5aa793829841 | HIGH | `50.6.20[.]133` | 2027-01-02 01:27 | Y | 0 | 0 | `T1078 · T1592` |
| IR-20c4af1b26f1 | HIGH | `47.237.102[.]61` | 2027-01-02 01:35 | Y | 0 | 0 | `T1078 · T1592` |
| IR-9feb304db7d0 | HIGH | `43.167.28[.]122` | 2027-01-02 01:41 | Y | 0 | 0 | `T1078 · T1592` |
| IR-b2fe14abc8e3 | HIGH | `175.200.68[.]27` | 2027-01-02 01:44 | Y | 0 | 0 | `T1078 · T1592` |
| IR-ec36094d5890 | HIGH | `8.219.1[.]128` | 2027-01-02 01:46 | Y | 0 | 0 | `T1078 · T1592` |
| IR-dd4ea6a4b453 | HIGH | `189.244.72[.]205` | 2027-01-02 01:49 | Y | 0 | 0 | `T1078 · T1592` |
| IR-c79125cbe3f5 | HIGH | `138.226.239[.]233` | 2027-01-02 01:53 | Y | 0 | 0 | `T1078 · T1592` |
| IR-5fb73dffae38 | HIGH | `138.226.239[.]234` | 2027-01-02 01:53 | Y | 0 | 0 | `T1078 · T1592` |
| IR-d268c20603a7 | HIGH | `8.222.218[.]198` | 2027-01-02 01:57 | Y | 0 | 0 | `T1078 · T1592` |
| IR-ca9966be94dd | HIGH | `129.121.143[.]33` | 2027-01-02 01:59 | Y | 0 | 0 | `T1078 · T1592` |
| IR-afbec01048d2 | HIGH | `77.239.124[.]246` | 2027-01-02 02:00 | Y | 1 | 0 | `T1078 · T1592` |
| IR-d91ce354932b | HIGH | `2.57.122[.]165` | 2027-01-02 02:00 | Y | 1 | 0 | `T1078 · T1592` |
| IR-371507f2f0e2 | HIGH | `2.57.122[.]166` | 2027-01-02 02:00 | Y | 1 | 0 | `T1078 · T1592` |
| IR-d52a18c77783 | HIGH | `47.237.102[.]61` | 2027-01-02 02:03 | Y | 0 | 0 | `T1078 · T1592` |
| IR-6d66a7a82856 | HIGH | `143.110.250[.]179` | 2027-01-02 02:07 | Y | 0 | 0 | `T1078 · T1592` |
| IR-0905ca2c63a6 | HIGH | `106.15.233[.]254` | 2027-01-02 02:11 | Y | 0 | 0 | `T1078 · T1592` |
| IR-e83a6c0cc969 | HIGH | `170.239.84[.]32` | 2027-01-02 02:12 | Y | 0 | 0 | `T1078 · T1592` |
| IR-80727938e2f4 | HIGH | `129.121.139[.]41` | 2027-01-02 02:13 | Y | 0 | 0 | `T1078 · T1592` |
| IR-30569dfb9813 | HIGH | `8.222.151[.]143` | 2027-01-02 02:16 | Y | 0 | 0 | `T1078 · T1592` |
| IR-9e5b43ac6259 | HIGH | `47.245.112[.]102` | 2027-01-02 02:27 | Y | 0 | 0 | `T1078 · T1592` |
| IR-ed1400615900 | HIGH | `47.237.74[.]157` | 2027-01-02 02:28 | Y | 0 | 0 | `T1078 · T1592` |
| IR-448993244ad0 | HIGH | `8.222.161[.]11` | 2027-01-02 02:28 | Y | 0 | 0 | `T1078 · T1592` |
| IR-ebc86330e5a7 | HIGH | `91.187.212[.]130` | 2027-01-02 02:32 | Y | 0 | 0 | `T1078 · T1592` |
| IR-fe0f8ad2a996 | HIGH | `51.75.247[.]232` | 2027-01-02 02:32 | Y | 0 | 0 | `T1078 · T1592` |
| IR-41e37fcf1353 | HIGH | `61.76.38[.]54` | 2027-01-02 02:34 | Y | 0 | 0 | `T1078 · T1592` |
| IR-48ed421dcd17 | HIGH | `47.101.169[.]132` | 2027-01-02 02:34 | Y | 0 | 0 | `T1078 · T1592` |
| IR-db72ee03a79d | HIGH | `48.102.181[.]245` | 2027-01-02 02:36 | Y | 0 | 0 | `T1078 · T1592` |
| IR-471fe6e3d59d | HIGH | `46.243.4[.]44` | 2027-01-02 02:36 | Y | 0 | 0 | `T1078 · T1592` |
| IR-b0d02daf5c07 | HIGH | `47.237.7[.]8` | 2027-01-02 02:38 | Y | 0 | 0 | `T1078 · T1592` |
| IR-15f370b90a50 | HIGH | `8.219.233[.]243` | 2027-01-02 02:43 | Y | 0 | 0 | `T1078 · T1592` |
| IR-2f0751518f58 | HIGH | `47.77.232[.]222` | 2027-01-02 02:45 | Y | 0 | 0 | `T1078 · T1592` |
| IR-7d9cb47717b4 | HIGH | `129.121.139[.]180` | 2027-01-02 02:46 | Y | 0 | 0 | `T1078 · T1592` |
| IR-cfd08db4e5a3 | HIGH | `47.85.57[.]56` | 2027-01-02 02:47 | Y | 0 | 0 | `T1078 · T1592` |
| IR-2a31374f9e9a | HIGH | `115.241.83[.]3` | 2027-01-02 02:49 | Y | 0 | 0 | `T1078 · T1592` |
| IR-d919f58cba58 | HIGH | `213.202.211[.]102` | 2027-01-02 02:53 | Y | 0 | 0 | `T1078 · T1592` |

---

## 📡 Reconnaissance Activity — Grouped by Source IP

> Repeated connect/close sessions with no auth success, commands, or downloads.
> Grouped within a 120-minute window per IP to reduce noise.

| IP | Sessions | First Seen | Last Seen | Duration | Login Attempts | TTPs | Severity |
|---|---|---|---|---|---|---|---|
| `167.71.153[.]165` | **2** | 2027-01-02 01:50 | 2027-01-02 02:18 | 2m | 0 | `T1592` | 🟢 LOW |
| `45.79.207[.]71` | **2** | 2027-01-02 01:45 | 2027-01-02 02:54 | 0m | 0 | `T1592` | 🟢 LOW |
| `77.239.124[.]246` | **2** | 2027-01-02 00:56 | 2027-01-02 02:25 | 0m | 1 | `T1110.001 · T1592` | 🟢 LOW |
| `165.154.255[.]24` | 1 | 2027-01-02 01:33 | 2027-01-02 01:33 | 0s | 0 | `T1592` | 🟢 LOW |
| `172.56.108[.]88` | 1 | 2027-01-02 01:44 | 2027-01-02 01:45 | 15s | 0 | `T1592` | 🟢 LOW |
| `185.208.230[.]13` | 1 | 2027-01-02 02:29 | 2027-01-02 02:29 | 0s | 0 | `T1592` | 🟢 LOW |
| `186.195.16[.]41` | 1 | 2027-01-02 00:12 | 2027-01-02 00:14 | 120s | 0 | `T1592` | 🟢 LOW |
| `186.195.16[.]41` | 1 | 2027-01-02 02:53 | 2027-01-02 02:53 | 0s | 0 | `T1592` | 🟢 LOW |
| `189.244.72[.]205` | 1 | 2027-01-02 01:49 | 2027-01-02 01:49 | 0s | 0 | `T1592` | 🟢 LOW |
| `2.57.122[.]165` | 1 | 2027-01-02 00:56 | 2027-01-02 00:56 | 0s | 0 | `T1592` | 🟢 LOW |
| `2.57.122[.]166` | 1 | 2027-01-02 00:48 | 2027-01-02 00:48 | 0s | 0 | `T1592` | 🟢 LOW |
| `20.83.27[.]50` | 1 | 2027-01-02 02:47 | 2027-01-02 02:47 | 9s | 0 | `T1592` | 🟢 LOW |
| `31.220.0[.]26` | 1 | 2027-01-02 02:31 | 2027-01-02 02:31 | 10s | 0 | `T1592` | 🟢 LOW |
| `45.156.128[.]73` | 1 | 2027-01-02 01:53 | 2027-01-02 01:53 | 8s | 0 | `T1592` | 🟢 LOW |
| `45.79.115[.]134` | 1 | 2027-01-02 00:35 | 2027-01-02 00:35 | 1s | 0 | `T1592` | 🟢 LOW |
| `45.79.168[.]172` | 1 | 2027-01-02 01:47 | 2027-01-02 01:47 | 2s | 0 | `T1592` | 🟢 LOW |
| `45.79.211[.]97` | 1 | 2027-01-02 02:51 | 2027-01-02 02:51 | 2s | 0 | `T1592` | 🟢 LOW |
| `64.205.72[.]217` | 1 | 2027-01-02 01:32 | 2027-01-02 01:32 | 0s | 0 | `T1592` | 🟢 LOW |
| `66.132.172[.]135` | 1 | 2027-01-02 02:18 | 2027-01-02 02:18 | 14s | 0 | `T1592` | 🟢 LOW |
| `71.6.135[.]131` | 1 | 2027-01-02 02:36 | 2027-01-02 02:36 | 0s | 0 | `T1592` | 🟢 LOW |
| `80.94.92[.]179` | 1 | 2027-01-02 00:05 | 2027-01-02 00:05 | 9s | 0 | `T1592` | 🟢 LOW |
| `85.155.15[.]188` | 1 | 2027-01-02 02:12 | 2027-01-02 02:12 | 10s | 0 | `T1592` | 🟢 LOW |
| `87.107.144[.]44` | 1 | 2027-01-02 01:27 | 2027-01-02 01:29 | 120s | 0 | `T1592` | 🟢 LOW |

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
| `172.56.108[.]88` | US | T-Mobile USA, Inc. | **100** ⚠️ | 0 |
| `213.202.211[.]102` | DE | WIIT AG | **100** ⚠️ | 5 |
| `8.222.151[.]143` | SG | Alibaba Cloud (Singapore) Private Limited | **100** ⚠️ | 6 |
| `164.90.142[.]33` | US | DigitalOcean, LLC | **100** ⚠️ | 50 |
| `2.57.122[.]165` | RO | TECHOFF SRV LIMITED | **100** ⚠️ | 50 |
| `47.237.74[.]157` | SG | Alibaba Cloud LLC | **100** ⚠️ | 10 |
| `129.121.139[.]180` | US | Oso Grande IP Services, LLC | **100** ⚠️ | 42 |
| `196.189.126[.]28` | ET | Ethio Telecom | **100** ⚠️ | 50 |
| `47.82.101[.]195` | HK | Alibaba Cloud LLC | **100** ⚠️ | 0 |
| `50.6.20[.]133` | US | Newfold Digital, Inc. | **100** ⚠️ | 26 |

---

## 🎯 Top TTPs Observed (MITRE ATT&CK)

| TTP ID | Count |
|---|---|
| [T1592](https://attack.mitre.org/techniques/T1592) | 83 |
| [T1078](https://attack.mitre.org/techniques/T1078) | 78 |
| [T1083](https://attack.mitre.org/techniques/T1083) | 2 |
| [T1110.001](https://attack.mitre.org/techniques/T1110/001) | 1 |
| [T1059.004](https://attack.mitre.org/techniques/T1059/004) | 1 |

---

## 🔕 False Positive Summary (5 filtered)

| Reason | Count |
|---|---|
| AbuseIPDB score 0 below threshold 25 | 5 |

> FP threshold: AbuseIPDB score < 25. Known scanner ISPs auto-filtered.

---

## ⚙️ Pipeline Health

| Tool | Role | Status |
|---|---|---|
| Tool 05  | Network Monitor (port 2222) | ✅ HEALTHY |
| Tool 26  | Incident Timeline Generator | ✅ 109 cases |
| Tool 34  | Credential Extractor        | ✅ 1649 attempts |
| Tool 35  | SSH Fingerprint Aggregator  | ✅ 9 fingerprints |
| Tool 36  | Command Clustering          | ✅ 4 clusters |
| Tool 27  | Threat Intel Feeder         | ✅ 94 IPs enriched |
| Tool 29  | False Positive Tracker      | ✅ 5 filtered (4.6%) |
| Tool 30  | Metric Exporter             | ✅ stats.json written |
| Tool 30b | ASN Clustering              | ✅ 37 ASNs |
| Tool 31  | Malware Analyzer            | ✅ 49 files |
| Tool 33  | YARA Classifier             | ✅ 37 classified |
| Tool 28  | SOC Handover Report         | ✅ This report (v2.2) |

> **Report grouping:** 78 priority case(s) shown individually · 23 recon entry/entries in table (3 group(s) consolidating 6 session(s)).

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
_Report time: 2027-01-02T03:58:04Z_
