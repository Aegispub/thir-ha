# 🛡 THIR · SOC Shift Handover Report

| Field | Value |
|---|---|
| **Report Date** | 2027-01-01 |
| **Generated At** | 2027-01-01T04:30:29Z |
| **Shift Time** | 04:30 UTC |
| **Honeypot Status** | ✅ HEALTHY |
| **Source** | Cowrie SSH Honeypot · Oracle Cloud HA · Port 2222 |

---

## 📊 Executive Summary

| Metric | Value |
|---|---|
| Total Sessions Captured | **90** |
| Confirmed Threats | **73** |
| False Positives Filtered | **17** (18.9%) |
| Unique Attacker IPs | **82** |
| Countries of Origin | **24** |
| High Severity Cases | **46** |
| Medium Severity Cases | **0** |
| Low Severity Cases | **44** |
| Malware Samples Analyzed | **9** HIGH · **24** MED · 0 empty upload attempt(s) |

---

## 🔑 Credential Intelligence

| Metric | Value |
|---|---|
| Total Auth Attempts | **179** |
| Unique Credential Pairs | **173** |
| Unique Usernames | **44** |
| Unique Passwords | **165** |
| Successful Auth Pairs | **177** |

**Top Usernames:**

| Username | Attempts |
|---|---|
| `root` | 80 |
| `admin` | 21 |
| `deploy` | 4 |
| `user` | 4 |
| `arm` | 2 |

**Top Passwords:**

| Password | Attempts |
|---|---|
| `admin` | 5 |
| `123456` | 4 |
| `password` | 4 |
| `vivo12345` | 3 |
| `Admin@1234` | 2 |

**Top Credential Pairs:**

| Username | Password | Attempts |
|---|---|---|
| `admin` | `vivo12345` | 3 |
| `root` | `admin` | 3 |
| `admin` | `Admin@1234` | 2 |
| `admin` | `admin` | 2 |
| `admin` | `Passw0rd!` | 1 |

**⚠️ Successful Auth Pairs (Priority — cross-reference with IR cases):**

| Username | Password | Source IP | Timestamp |
|---|---|---|---|
| `admin` | `Passw0rd!` | `210.90.155.178` | 2027-01-01T00:01:02 |
| `admin` | `yEUZQevFHpZB` | `210.90.155.178` | 2027-01-01T00:01:03 |
| `root` | `Qwer123456` | `116.123.150.231` | 2027-01-01T00:03:37 |
| `root` | `2F9v1OuIChg6` | `116.123.150.231` | 2027-01-01T00:03:39 |
| `root` | `passW0rd` | `47.237.157.143` | 2027-01-01T00:08:33 |
| `root` | `lrpKXnKWbHYc` | `47.237.157.143` | 2027-01-01T00:08:35 |
| `arm` | `arm` | `10.0.0.73` | 2027-01-01T00:08:52 |
| `arm` | `yKWu4vEynNmJ` | `10.0.0.73` | 2027-01-01T00:08:54 |
| `ubuntu` | `2022` | `20.102.98.53` | 2027-01-01T00:11:11 |
| `ubuntu` | `bW1mfEN6qDpa` | `20.102.98.53` | 2027-01-01T00:11:11 |
| `root` | `ABcd1234` | `10.0.0.73` | 2027-01-01T00:16:27 |
| `root` | `hyiGzGwKPklp` | `10.0.0.73` | 2027-01-01T00:16:28 |
| `root` | `zxcv1234!@#$` | `10.0.0.73` | 2027-01-01T00:16:36 |
| `root` | `m813aCgjvB3u` | `10.0.0.73` | 2027-01-01T00:16:38 |
| `root` | `Qf123456.` | `211.240.117.71` | 2027-01-01T00:21:30 |
| `root` | `k4pcYWdykcy7` | `211.240.117.71` | 2027-01-01T00:21:32 |
| `root` | `6` | `177.185.137.56` | 2027-01-01T00:23:54 |
| `root` | `NUdaxKQ5YpjF` | `177.185.137.56` | 2027-01-01T00:23:55 |
| `root` | `123456as` | `8.219.92.99` | 2027-01-01T00:25:24 |
| `root` | `GU5sIpPyUEnk` | `8.219.92.99` | 2027-01-01T00:25:25 |
_… 157 more successful pair(s) in credentials.json_

---

## 🖥 SSH Fingerprint Intelligence

| Metric | Value |
|---|---|
| Total Sessions Parsed | **90** |
| Sessions with Fingerprint | **11** |
| Unique HASSH Fingerprints | **11** |

**Client Family Distribution:**

| Client Family | Sessions |
|---|---|
| OpenSSH | 44 |
| Go SSH scanner | 7 |
| Unknown | 6 |
| Perl Net::SSH | 2 |

**⚠️ Botnet/Scanner KEX Signatures Detected:**

| HASSH | Signature | Sessions | IPs |
|---|---|---|---|
| `f02b0c462905...` | libssh-based | 44 | 41 |
| `3c0eaacec19b...` | Mirai/variant | 2 | 2 |
| `7d01d047ace6...` | Mirai/variant | 1 | 1 |
| `4e066189c3bb...` | Generic scanner | 1 | 1 |
| `52c99fce46b6...` | Mirai/variant | 1 | 1 |

**Top Fingerprints:**

| HASSH | Client | Sessions | IPs | Botnet Sig |
|---|---|---|---|---|
| `f02b0c462905...` | OpenSSH | 44 | 41 | libssh-based |
| `95420f9d932d...` | Unknown | 5 | 5 | — |
| `3c0eaacec19b...` | Perl Net::SSH | 2 | 2 | Mirai/variant |
| `7d01d047ace6...` | Go SSH scanner | 1 | 1 | Mirai/variant |
| `4e066189c3bb...` | Go SSH scanner | 1 | 1 | Generic scanner |
| `52c99fce46b6...` | Go SSH scanner | 1 | 1 | Mirai/variant |
| `e54ef3ec27fe...` | Go SSH scanner | 1 | 1 | Generic scanner |
| `7216c7c47391...` | Go SSH scanner | 1 | 1 | Mirai/variant |

---

## 🌐 ASN Cluster Intelligence

| Metric | Value |
|---|---|
| Total IPs Analysed | **82** |
| Unique ASNs | **32** |
| High-Risk ASNs | **26** |
| Anon Infrastructure ASNs | **0** |

**Top Attack ASNs:**

| ASN | Provider | IPs | Risk |
|---|---|---|---|
| `AS0` |  | 21 | HIGH |
| `AS45102` | Alibaba (US) Technology Co., Ltd. | 10 | HIGH |
| `AS213412` | ONYPHE SAS | 5 | LOW |
| `AS37963` | Hangzhou Alibaba Advertising Co.,Ltd. | 5 | HIGH |
| `AS63949` | Akamai Connected Cloud | 5 | HIGH |
| `AS4766` | Korea Telecom | 4 | HIGH |
| `AS396982` | Google LLC | 3 | LOW |
| `AS45090` | Shenzhen Tencent Computer Systems Company Limited | 2 | HIGH |

---

---

## 🚨 Priority Cases — Immediate Attention (45)

> Cases with auth success, command execution, or file downloads.
> Each requires individual review. Never grouped.

### 🔴 HIGH · IR-6ceccd98da08

| Field | Detail |
|---|---|
| **Source IP** | `210.90.155[.]178` |
| **First Seen** | 2027-01-01 00:01 |
| **Last Seen** | 2027-01-01 00:01 |
| **Session Duration** | 2s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2027-01-01 00:01:00` | `cowrie.session.connect` |
| `2027-01-01 00:01:00` | `cowrie.client.version` |
| `2027-01-01 00:01:01` | `cowrie.client.kex` |
| `2027-01-01 00:01:02` | `cowrie.login.success` |
| `2027-01-01 00:01:03` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `210.90.155[.]178` to AbuseIPDB if not already reported
- [ ] Block `210.90.155[.]178` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-e150b429eed9

| Field | Detail |
|---|---|
| **Source IP** | `116.123.150[.]231` |
| **First Seen** | 2027-01-01 00:03 |
| **Last Seen** | 2027-01-01 00:03 |
| **Session Duration** | 2s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2027-01-01 00:03:36` | `cowrie.session.connect` |
| `2027-01-01 00:03:36` | `cowrie.client.version` |
| `2027-01-01 00:03:36` | `cowrie.client.kex` |
| `2027-01-01 00:03:37` | `cowrie.login.success` |
| `2027-01-01 00:03:39` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `116.123.150[.]231` to AbuseIPDB if not already reported
- [ ] Block `116.123.150[.]231` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-1e40c7b19e10

| Field | Detail |
|---|---|
| **Source IP** | `47.237.157[.]143` |
| **First Seen** | 2027-01-01 00:08 |
| **Last Seen** | 2027-01-01 00:08 |
| **Session Duration** | 3s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2027-01-01 00:08:32` | `cowrie.session.connect` |
| `2027-01-01 00:08:32` | `cowrie.client.version` |
| `2027-01-01 00:08:32` | `cowrie.client.kex` |
| `2027-01-01 00:08:33` | `cowrie.login.success` |
| `2027-01-01 00:08:35` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `47.237.157[.]143` to AbuseIPDB if not already reported
- [ ] Block `47.237.157[.]143` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-b58648a96c6d

| Field | Detail |
|---|---|
| **Source IP** | `20.102.98[.]53` |
| **First Seen** | 2027-01-01 00:11 |
| **Last Seen** | 2027-01-01 00:11 |
| **Session Duration** | 0s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2027-01-01 00:11:11` | `cowrie.session.connect` |
| `2027-01-01 00:11:11` | `cowrie.client.version` |
| `2027-01-01 00:11:11` | `cowrie.client.kex` |
| `2027-01-01 00:11:11` | `cowrie.login.success` |
| `2027-01-01 00:11:11` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `20.102.98[.]53` to AbuseIPDB if not already reported
- [ ] Block `20.102.98[.]53` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-ec18161492b9

| Field | Detail |
|---|---|
| **Source IP** | `211.240.117[.]71` |
| **First Seen** | 2027-01-01 00:21 |
| **Last Seen** | 2027-01-01 00:21 |
| **Session Duration** | 2s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2027-01-01 00:21:29` | `cowrie.session.connect` |
| `2027-01-01 00:21:29` | `cowrie.client.version` |
| `2027-01-01 00:21:29` | `cowrie.client.kex` |
| `2027-01-01 00:21:30` | `cowrie.login.success` |
| `2027-01-01 00:21:32` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `211.240.117[.]71` to AbuseIPDB if not already reported
- [ ] Block `211.240.117[.]71` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-ca9ac5113424

| Field | Detail |
|---|---|
| **Source IP** | `177.185.137[.]56` |
| **First Seen** | 2027-01-01 00:23 |
| **Last Seen** | 2027-01-01 00:23 |
| **Session Duration** | 2s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2027-01-01 00:23:54` | `cowrie.session.connect` |
| `2027-01-01 00:23:54` | `cowrie.client.version` |
| `2027-01-01 00:23:54` | `cowrie.client.kex` |
| `2027-01-01 00:23:54` | `cowrie.login.success` |
| `2027-01-01 00:23:56` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `177.185.137[.]56` to AbuseIPDB if not already reported
- [ ] Block `177.185.137[.]56` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-190486587036

| Field | Detail |
|---|---|
| **Source IP** | `8.219.92[.]99` |
| **First Seen** | 2027-01-01 00:25 |
| **Last Seen** | 2027-01-01 00:25 |
| **Session Duration** | 3s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2027-01-01 00:25:22` | `cowrie.session.connect` |
| `2027-01-01 00:25:22` | `cowrie.client.version` |
| `2027-01-01 00:25:22` | `cowrie.client.kex` |
| `2027-01-01 00:25:24` | `cowrie.login.success` |
| `2027-01-01 00:25:25` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `8.219.92[.]99` to AbuseIPDB if not already reported
- [ ] Block `8.219.92[.]99` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-914a827831a8

| Field | Detail |
|---|---|
| **Source IP** | `47.237.129[.]9` |
| **First Seen** | 2027-01-01 00:26 |
| **Last Seen** | 2027-01-01 00:26 |
| **Session Duration** | 3s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2027-01-01 00:26:44` | `cowrie.session.connect` |
| `2027-01-01 00:26:44` | `cowrie.client.version` |
| `2027-01-01 00:26:44` | `cowrie.client.kex` |
| `2027-01-01 00:26:46` | `cowrie.login.success` |
| `2027-01-01 00:26:47` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `47.237.129[.]9` to AbuseIPDB if not already reported
- [ ] Block `47.237.129[.]9` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-87c33c59334f

| Field | Detail |
|---|---|
| **Source IP** | `8.222.233[.]235` |
| **First Seen** | 2027-01-01 00:27 |
| **Last Seen** | 2027-01-01 00:28 |
| **Session Duration** | 3s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2027-01-01 00:27:59` | `cowrie.session.connect` |
| `2027-01-01 00:27:59` | `cowrie.client.version` |
| `2027-01-01 00:28:00` | `cowrie.client.kex` |
| `2027-01-01 00:28:01` | `cowrie.login.success` |
| `2027-01-01 00:28:03` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `8.222.233[.]235` to AbuseIPDB if not already reported
- [ ] Block `8.222.233[.]235` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-869906285699

| Field | Detail |
|---|---|
| **Source IP** | `112.28.234[.]152` |
| **First Seen** | 2027-01-01 00:29 |
| **Last Seen** | 2027-01-01 00:29 |
| **Session Duration** | 3s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2027-01-01 00:29:10` | `cowrie.session.connect` |
| `2027-01-01 00:29:10` | `cowrie.client.version` |
| `2027-01-01 00:29:10` | `cowrie.client.kex` |
| `2027-01-01 00:29:11` | `cowrie.login.success` |
| `2027-01-01 00:29:13` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `112.28.234[.]152` to AbuseIPDB if not already reported
- [ ] Block `112.28.234[.]152` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-46668e835ab1

| Field | Detail |
|---|---|
| **Source IP** | `138.226.239[.]233` |
| **First Seen** | 2027-01-01 00:36 |
| **Last Seen** | 2027-01-01 00:36 |
| **Session Duration** | 1s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TCP Tunnel** | ⚠️ `cowrie.direct-tcpip` — port forwarding / proxy attempt |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2027-01-01 00:36:20` | `cowrie.session.connect` |
| `2027-01-01 00:36:20` | `cowrie.client.version` |
| `2027-01-01 00:36:20` | `cowrie.client.kex` |
| `2027-01-01 00:36:20` | `cowrie.login.success` |
| `2027-01-01 00:36:20` | `cowrie.direct-tcpip.request` |
| `2027-01-01 00:36:21` | `cowrie.direct-tcpip.ja4` |
| `2027-01-01 00:36:21` | `cowrie.direct-tcpip.data` |
| `2027-01-01 00:36:21` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `138.226.239[.]233` to AbuseIPDB if not already reported
- [ ] Block `138.226.239[.]233` at perimeter firewall / security group
- [ ] Investigate TCP tunnel target — port forwarding via honeypot
- [ ] Confirm tunnel target is not internal infrastructure
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-94e76c13956e

| Field | Detail |
|---|---|
| **Source IP** | `47.236.191[.]76` |
| **First Seen** | 2027-01-01 00:40 |
| **Last Seen** | 2027-01-01 00:40 |
| **Session Duration** | 3s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2027-01-01 00:40:16` | `cowrie.session.connect` |
| `2027-01-01 00:40:16` | `cowrie.client.version` |
| `2027-01-01 00:40:17` | `cowrie.client.kex` |
| `2027-01-01 00:40:18` | `cowrie.login.success` |
| `2027-01-01 00:40:20` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `47.236.191[.]76` to AbuseIPDB if not already reported
- [ ] Block `47.236.191[.]76` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-0069ab46236e

| Field | Detail |
|---|---|
| **Source IP** | `47.110.3[.]109` |
| **First Seen** | 2027-01-01 00:44 |
| **Last Seen** | 2027-01-01 00:44 |
| **Session Duration** | 3s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2027-01-01 00:44:02` | `cowrie.session.connect` |
| `2027-01-01 00:44:02` | `cowrie.client.version` |
| `2027-01-01 00:44:02` | `cowrie.client.kex` |
| `2027-01-01 00:44:03` | `cowrie.login.success` |
| `2027-01-01 00:44:05` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `47.110.3[.]109` to AbuseIPDB if not already reported
- [ ] Block `47.110.3[.]109` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-9c0f30be0306

| Field | Detail |
|---|---|
| **Source IP** | `47.237.17[.]137` |
| **First Seen** | 2027-01-01 00:50 |
| **Last Seen** | 2027-01-01 00:50 |
| **Session Duration** | 3s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2027-01-01 00:50:05` | `cowrie.session.connect` |
| `2027-01-01 00:50:05` | `cowrie.client.version` |
| `2027-01-01 00:50:05` | `cowrie.client.kex` |
| `2027-01-01 00:50:06` | `cowrie.login.success` |
| `2027-01-01 00:50:08` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `47.237.17[.]137` to AbuseIPDB if not already reported
- [ ] Block `47.237.17[.]137` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-c192e04f76e0

| Field | Detail |
|---|---|
| **Source IP** | `207.154.250[.]9` |
| **First Seen** | 2027-01-01 00:57 |
| **Last Seen** | 2027-01-01 00:57 |
| **Session Duration** | 1s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2027-01-01 00:57:02` | `cowrie.session.connect` |
| `2027-01-01 00:57:02` | `cowrie.client.version` |
| `2027-01-01 00:57:02` | `cowrie.client.kex` |
| `2027-01-01 00:57:02` | `cowrie.login.success` |
| `2027-01-01 00:57:03` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `207.154.250[.]9` to AbuseIPDB if not already reported
- [ ] Block `207.154.250[.]9` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-6231d81d1613

| Field | Detail |
|---|---|
| **Source IP** | `8.219.155[.]112` |
| **First Seen** | 2027-01-01 01:01 |
| **Last Seen** | 2027-01-01 01:01 |
| **Session Duration** | 3s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2027-01-01 01:01:39` | `cowrie.session.connect` |
| `2027-01-01 01:01:39` | `cowrie.client.version` |
| `2027-01-01 01:01:39` | `cowrie.client.kex` |
| `2027-01-01 01:01:40` | `cowrie.login.success` |
| `2027-01-01 01:01:42` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `8.219.155[.]112` to AbuseIPDB if not already reported
- [ ] Block `8.219.155[.]112` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-c2b36343f63c

| Field | Detail |
|---|---|
| **Source IP** | `47.237.109[.]126` |
| **First Seen** | 2027-01-01 01:02 |
| **Last Seen** | 2027-01-01 01:02 |
| **Session Duration** | 3s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2027-01-01 01:02:26` | `cowrie.session.connect` |
| `2027-01-01 01:02:26` | `cowrie.client.version` |
| `2027-01-01 01:02:26` | `cowrie.client.kex` |
| `2027-01-01 01:02:27` | `cowrie.login.success` |
| `2027-01-01 01:02:29` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `47.237.109[.]126` to AbuseIPDB if not already reported
- [ ] Block `47.237.109[.]126` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-a934ef7bacbc

| Field | Detail |
|---|---|
| **Source IP** | `161.35.232[.]200` |
| **First Seen** | 2027-01-01 01:06 |
| **Last Seen** | 2027-01-01 01:06 |
| **Session Duration** | 1s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2027-01-01 01:06:29` | `cowrie.session.connect` |
| `2027-01-01 01:06:29` | `cowrie.client.version` |
| `2027-01-01 01:06:29` | `cowrie.client.kex` |
| `2027-01-01 01:06:29` | `cowrie.login.success` |
| `2027-01-01 01:06:30` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `161.35.232[.]200` to AbuseIPDB if not already reported
- [ ] Block `161.35.232[.]200` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-e4be32847c6b

| Field | Detail |
|---|---|
| **Source IP** | `221.132.21[.]185` |
| **First Seen** | 2027-01-01 01:07 |
| **Last Seen** | 2027-01-01 01:07 |
| **Session Duration** | 3s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2027-01-01 01:07:33` | `cowrie.session.connect` |
| `2027-01-01 01:07:33` | `cowrie.client.version` |
| `2027-01-01 01:07:33` | `cowrie.client.kex` |
| `2027-01-01 01:07:35` | `cowrie.login.success` |
| `2027-01-01 01:07:37` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `221.132.21[.]185` to AbuseIPDB if not already reported
- [ ] Block `221.132.21[.]185` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-0b70dc1dad46

| Field | Detail |
|---|---|
| **Source IP** | `47.242.72[.]3` |
| **First Seen** | 2027-01-01 01:11 |
| **Last Seen** | 2027-01-01 01:11 |
| **Session Duration** | 3s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2027-01-01 01:11:09` | `cowrie.session.connect` |
| `2027-01-01 01:11:09` | `cowrie.client.version` |
| `2027-01-01 01:11:09` | `cowrie.client.kex` |
| `2027-01-01 01:11:10` | `cowrie.login.success` |
| `2027-01-01 01:11:12` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `47.242.72[.]3` to AbuseIPDB if not already reported
- [ ] Block `47.242.72[.]3` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-e59ec948bcd9

| Field | Detail |
|---|---|
| **Source IP** | `213.160.82[.]6` |
| **First Seen** | 2027-01-01 01:17 |
| **Last Seen** | 2027-01-01 01:17 |
| **Session Duration** | 1s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2027-01-01 01:17:33` | `cowrie.session.connect` |
| `2027-01-01 01:17:33` | `cowrie.client.version` |
| `2027-01-01 01:17:33` | `cowrie.client.kex` |
| `2027-01-01 01:17:34` | `cowrie.login.success` |
| `2027-01-01 01:17:35` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `213.160.82[.]6` to AbuseIPDB if not already reported
- [ ] Block `213.160.82[.]6` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-a1c336c3fe66

| Field | Detail |
|---|---|
| **Source IP** | `47.243.151[.]226` |
| **First Seen** | 2027-01-01 01:20 |
| **Last Seen** | 2027-01-01 01:20 |
| **Session Duration** | 3s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2027-01-01 01:20:07` | `cowrie.session.connect` |
| `2027-01-01 01:20:07` | `cowrie.client.version` |
| `2027-01-01 01:20:07` | `cowrie.client.kex` |
| `2027-01-01 01:20:09` | `cowrie.login.success` |
| `2027-01-01 01:20:10` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `47.243.151[.]226` to AbuseIPDB if not already reported
- [ ] Block `47.243.151[.]226` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-dee50a48f48b

| Field | Detail |
|---|---|
| **Source IP** | `82.156.216[.]123` |
| **First Seen** | 2027-01-01 01:23 |
| **Last Seen** | 2027-01-01 01:23 |
| **Session Duration** | 3s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2027-01-01 01:23:50` | `cowrie.session.connect` |
| `2027-01-01 01:23:50` | `cowrie.client.version` |
| `2027-01-01 01:23:51` | `cowrie.client.kex` |
| `2027-01-01 01:23:52` | `cowrie.login.success` |
| `2027-01-01 01:23:54` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `82.156.216[.]123` to AbuseIPDB if not already reported
- [ ] Block `82.156.216[.]123` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-53a3df41f415

| Field | Detail |
|---|---|
| **Source IP** | `93.63.237[.]36` |
| **First Seen** | 2027-01-01 01:26 |
| **Last Seen** | 2027-01-01 01:26 |
| **Session Duration** | 1s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2027-01-01 01:26:18` | `cowrie.session.connect` |
| `2027-01-01 01:26:18` | `cowrie.client.version` |
| `2027-01-01 01:26:18` | `cowrie.client.kex` |
| `2027-01-01 01:26:19` | `cowrie.login.success` |
| `2027-01-01 01:26:20` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `93.63.237[.]36` to AbuseIPDB if not already reported
- [ ] Block `93.63.237[.]36` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-668ca95d7b53

| Field | Detail |
|---|---|
| **Source IP** | `47.95.201[.]71` |
| **First Seen** | 2027-01-01 01:30 |
| **Last Seen** | 2027-01-01 01:30 |
| **Session Duration** | 3s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2027-01-01 01:30:33` | `cowrie.session.connect` |
| `2027-01-01 01:30:33` | `cowrie.client.version` |
| `2027-01-01 01:30:33` | `cowrie.client.kex` |
| `2027-01-01 01:30:35` | `cowrie.login.success` |
| `2027-01-01 01:30:37` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `47.95.201[.]71` to AbuseIPDB if not already reported
- [ ] Block `47.95.201[.]71` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### Additional priority cases (20) — compact view

| Case | Severity | Source IP | First Seen | Auth | Cmds | DL | TTPs |
|---|---|---|---|---|---|---|---|
| IR-12aee57ab2a8 | HIGH | `47.81.33[.]98` | 2027-01-01 01:32 | Y | 0 | 0 | `T1078 · T1592` |
| IR-a07a425d4e8f | HIGH | `124.221.38[.]212` | 2027-01-01 01:40 | Y | 0 | 0 | `T1078 · T1592` |
| IR-02b59bb4aae8 | HIGH | `49.207.40[.]162` | 2027-01-01 01:42 | Y | 0 | 0 | `T1078 · T1592` |
| IR-03a42d32b7b5 | HIGH | `103.214.55[.]7` | 2027-01-01 01:47 | Y | 0 | 0 | `T1078 · T1592` |
| IR-228d2763fa9f | HIGH | `124.221.38[.]212` | 2027-01-01 01:49 | Y | 26 | 0 | `T1003.008 · T1078 · T1083` |
| IR-080ba53ed405 | HIGH | `47.236.124[.]67` | 2027-01-01 01:51 | Y | 0 | 0 | `T1078 · T1592` |
| IR-fd343dc3b666 | HIGH | `92.118.39[.]10` | 2027-01-01 01:56 | Y | 0 | 0 | `T1078` |
| IR-545603974bf8 | HIGH | `47.79.224[.]8` | 2027-01-01 01:57 | Y | 0 | 0 | `T1078 · T1592` |
| IR-d4ab2789a6ea | HIGH | `119.45.212[.]175` | 2027-01-01 02:00 | Y | 0 | 0 | `T1078 · T1592` |
| IR-6ae51b14c31e | HIGH | `124.221.38[.]212` | 2027-01-01 02:02 | Y | 0 | 0 | `T1078 · T1592` |
| IR-2d5a1cb714d8 | HIGH | `77.239.124[.]53` | 2027-01-01 02:04 | Y | 0 | 0 | `T1078` |
| IR-f1313b010a57 | HIGH | `106.15.233[.]254` | 2027-01-01 02:16 | Y | 0 | 0 | `T1078 · T1592` |
| IR-e7feb04812ac | HIGH | `118.190.46[.]69` | 2027-01-01 02:21 | Y | 0 | 0 | `T1078 · T1592` |
| IR-ea2dd8a46e11 | HIGH | `47.245.102[.]90` | 2027-01-01 02:22 | Y | 0 | 0 | `T1078 · T1592` |
| IR-159b935637ec | HIGH | `47.236.4[.]167` | 2027-01-01 02:27 | Y | 0 | 0 | `T1078 · T1592` |
| IR-f03edbb3aac7 | HIGH | `51.254.103[.]32` | 2027-01-01 02:37 | Y | 0 | 0 | `T1078 · T1592` |
| IR-cdaf96ead648 | HIGH | `178.105.191[.]27` | 2027-01-01 02:37 | Y | 0 | 0 | `T1078 · T1592` |
| IR-9c84ea30062f | HIGH | `71.6.134[.]235` | 2027-01-01 02:38 | Y | 3 | 0 | `T1078` |
| IR-0c9f652e45b5 | HIGH | `47.250.221[.]22` | 2027-01-01 02:42 | Y | 0 | 0 | `T1078 · T1592` |
| IR-805062fe9b36 | HIGH | `35.210.97[.]115` | 2027-01-01 02:48 | Y | 0 | 0 | `T1078 · T1592` |

---

## 📡 Reconnaissance Activity — Grouped by Source IP

> Repeated connect/close sessions with no auth success, commands, or downloads.
> Grouped within a 120-minute window per IP to reduce noise.

| IP | Sessions | First Seen | Last Seen | Duration | Login Attempts | TTPs | Severity |
|---|---|---|---|---|---|---|---|
| `109.86.217[.]217` | 1 | 2027-01-01 02:12 | 2027-01-01 02:12 | 0s | 0 | `T1592` | 🟢 LOW |
| `109.86.225[.]138` | 1 | 2027-01-01 00:34 | 2027-01-01 00:34 | 0s | 0 | `T1592` | 🟢 LOW |
| `112.163.169[.]164` | 1 | 2027-01-01 01:36 | 2027-01-01 01:36 | 7s | 0 | `T1592` | 🟢 LOW |
| `124.221.38[.]212` | 1 | 2027-01-01 02:05 | 2027-01-01 02:07 | 120s | 0 | `T1592` | 🟢 LOW |
| `169.211.212[.]42` | 1 | 2027-01-01 00:12 | 2027-01-01 00:13 | 29s | 0 | `T1592` | 🟢 LOW |
| `170.84.172[.]34` | 1 | 2027-01-01 01:06 | 2027-01-01 01:06 | 0s | 0 | `T1592` | 🟢 LOW |
| `172.105.128[.]13` | 1 | 2027-01-01 00:37 | 2027-01-01 00:37 | 0s | 0 | `T1592` | 🟢 LOW |
| `180.184.141[.]117` | 1 | 2027-01-01 02:29 | 2027-01-01 02:29 | 8s | 0 | `T1592` | 🟢 LOW |
| `180.184.61[.]251` | 1 | 2027-01-01 02:40 | 2027-01-01 02:42 | 120s | 0 | `T1592` | 🟢 LOW |
| `184.105.247[.]194` | 1 | 2027-01-01 01:35 | 2027-01-01 01:35 | 0s | 0 | `T1592` | 🟢 LOW |
| `20.169.84[.]52` | 1 | 2027-01-01 01:29 | 2027-01-01 01:29 | 9s | 0 | `T1592` | 🟢 LOW |
| `35.210.97[.]115` | 1 | 2027-01-01 02:48 | 2027-01-01 02:48 | 3s | 0 | `T1592` | 🟢 LOW |
| `45.33.109[.]10` | 1 | 2027-01-01 00:36 | 2027-01-01 00:36 | 2s | 0 | `T1592` | 🟢 LOW |
| `45.33.109[.]10` | 1 | 2027-01-01 02:48 | 2027-01-01 02:48 | 3s | 0 | `T1592` | 🟢 LOW |
| `45.33.109[.]18` | 1 | 2027-01-01 02:54 | 2027-01-01 02:54 | 2s | 0 | `T1592` | 🟢 LOW |
| `45.33.109[.]8` | 1 | 2027-01-01 01:54 | 2027-01-01 01:54 | 0s | 0 | `T1592` | 🟢 LOW |
| `45.79.181[.]179` | 1 | 2027-01-01 02:32 | 2027-01-01 02:32 | 0s | 0 | `T1592` | 🟢 LOW |
| `45.79.207[.]252` | 1 | 2027-01-01 01:44 | 2027-01-01 01:44 | 0s | 0 | `T1592` | 🟢 LOW |
| `47.102.100[.]45` | 1 | 2027-01-01 02:26 | 2027-01-01 02:26 | 12s | 0 | `T1592` | 🟢 LOW |
| `49.115.122[.]21` | 1 | 2027-01-01 01:48 | 2027-01-01 01:48 | 3s | 0 | `T1592` | 🟢 LOW |
| `5.187.44[.]27` | 1 | 2027-01-01 02:07 | 2027-01-01 02:08 | 51s | 0 | `T1592` | 🟢 LOW |
| `64.227.150[.]86` | 1 | 2027-01-01 01:41 | 2027-01-01 01:41 | 0s | 0 | `T1592` | 🟢 LOW |
| `64.62.197[.]58` | 1 | 2027-01-01 01:47 | 2027-01-01 01:47 | 4s | 0 | `T1592` | 🟢 LOW |
| `66.132.224[.]246` | 1 | 2027-01-01 01:32 | 2027-01-01 01:32 | 1s | 0 | `T1592` | 🟢 LOW |
| `71.6.134[.]235` | 1 | 2027-01-01 02:07 | 2027-01-01 02:07 | 14s | 0 | `T1592` | 🟢 LOW |
| `85.154.10[.]27` | 1 | 2027-01-01 00:09 | 2027-01-01 00:09 | 0s | 0 | `T1592` | 🟢 LOW |
| `87.236.176[.]23` | 1 | 2027-01-01 00:35 | 2027-01-01 00:35 | 1s | 0 | `T1592` | 🟢 LOW |
| `91.246.145[.]202` | 1 | 2027-01-01 02:19 | 2027-01-01 02:19 | 14s | 0 | `T1592` | 🟢 LOW |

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
| `66.132.224[.]246` | US | Censys, Inc. | **100** ⚠️ | 46 |
| `138.226.239[.]233` | NL | Vlad Cojuhari | **100** ⚠️ | 50 |
| `47.81.33[.]98` | TH | Alibaba Cloud LLC | **100** ⚠️ | 9 |
| `47.237.157[.]143` | SG | Alibaba Cloud LLC | **100** ⚠️ | 1 |
| `77.239.124[.]53` | NL | ROCKET & MARINICA LTD | **100** ⚠️ | 6 |
| `93.63.237[.]36` | IT | Fastweb SpA | **100** ⚠️ | 42 |
| `213.160.82[.]6` | DE | Hosting.de GmbH | **100** ⚠️ | 0 |
| `184.105.247[.]194` | US | The Shadowserver Foundation, Inc. | **100** ⚠️ | 0 |
| `47.237.17[.]137` | SG | Alibaba Cloud LLC | **100** ⚠️ | 3 |
| `106.15.233[.]254` | CN | Aliyun Computing Co., LTD | **100** ⚠️ | 2 |

---

## 🎯 Top TTPs Observed (MITRE ATT&CK)

| TTP ID | Count |
|---|---|
| [T1592](https://attack.mitre.org/techniques/T1592) | 59 |
| [T1078](https://attack.mitre.org/techniques/T1078) | 46 |
| [T1003.008](https://attack.mitre.org/techniques/T1003/008) | 1 |
| [T1083](https://attack.mitre.org/techniques/T1083) | 1 |

---

## 🔕 False Positive Summary (17 filtered)

| Reason | Count |
|---|---|
| AbuseIPDB score 0 below threshold 25 | 12 |
| Mass-scanner pattern: no commands, no downloads, ≤2 login attempts | 5 |

> FP threshold: AbuseIPDB score < 25. Known scanner ISPs auto-filtered.

---

## ⚙️ Pipeline Health

| Tool | Role | Status |
|---|---|---|
| Tool 05  | Network Monitor (port 2222) | ✅ HEALTHY |
| Tool 26  | Incident Timeline Generator | ✅ 90 cases |
| Tool 34  | Credential Extractor        | ✅ 179 attempts |
| Tool 35  | SSH Fingerprint Aggregator  | ✅ 11 fingerprints |
| Tool 36  | Command Clustering          | ✅ 2 clusters |
| Tool 27  | Threat Intel Feeder         | ✅ 82 IPs enriched |
| Tool 29  | False Positive Tracker      | ✅ 17 filtered (18.9%) |
| Tool 30  | Metric Exporter             | ✅ stats.json written |
| Tool 30b | ASN Clustering              | ✅ 32 ASNs |
| Tool 31  | Malware Analyzer            | ✅ 49 files |
| Tool 33  | YARA Classifier             | ✅ 37 classified |
| Tool 28  | SOC Handover Report         | ✅ This report (v2.2) |

> **Report grouping:** 45 priority case(s) shown individually · 28 recon entry/entries in table (0 group(s) consolidating 0 session(s)).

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
_Report time: 2027-01-01T04:30:29Z_
