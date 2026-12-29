# 🛡 THIR · SOC Shift Handover Report

| Field | Value |
|---|---|
| **Report Date** | 2026-12-29 |
| **Generated At** | 2026-12-29T05:12:09Z |
| **Shift Time** | 05:12 UTC |
| **Honeypot Status** | ✅ HEALTHY |
| **Source** | Cowrie SSH Honeypot · Oracle Cloud HA · Port 2222 |

---

## 📊 Executive Summary

| Metric | Value |
|---|---|
| Total Sessions Captured | **117** |
| Confirmed Threats | **103** |
| False Positives Filtered | **14** (12.0%) |
| Unique Attacker IPs | **103** |
| Countries of Origin | **35** |
| High Severity Cases | **74** |
| Medium Severity Cases | **0** |
| Low Severity Cases | **43** |
| Malware Samples Analyzed | **9** HIGH · **26** MED · 0 empty upload attempt(s) |

---

## 🔑 Credential Intelligence

| Metric | Value |
|---|---|
| Total Auth Attempts | **258** |
| Unique Credential Pairs | **230** |
| Unique Usernames | **68** |
| Unique Passwords | **215** |
| Successful Auth Pairs | **239** |

**Top Usernames:**

| Username | Attempts |
|---|---|
| `root` | 88 |
| `admin` | 20 |
| `pi` | 12 |
| `test` | 8 |
| `user` | 5 |

**Top Passwords:**

| Password | Attempts |
|---|---|
| `123456` | 9 |
| `admin` | 7 |
| `blueberry` | 6 |
| `raspberry` | 6 |
| `vivo12345` | 6 |

**Top Credential Pairs:**

| Username | Password | Attempts |
|---|---|---|
| `pi` | `blueberry` | 6 |
| `pi` | `raspberry` | 6 |
| `admin` | `vivo12345` | 6 |
| `admin` | `admin` | 5 |
| `test` | `test` | 4 |

**⚠️ Successful Auth Pairs (Priority — cross-reference with IR cases):**

| Username | Password | Source IP | Timestamp |
|---|---|---|---|
| `root` | `1234` | `92.118.39.63` | 2026-12-29T00:03:41 |
| `pi` | `blueberry` | `102.220.88.35` | 2026-12-29T00:13:58 |
| `root` | `openstack` | `47.237.115.131` | 2026-12-29T00:14:22 |
| `root` | `1UzZ6gt24zwK` | `47.237.115.131` | 2026-12-29T00:14:24 |
| `pi` | `raspberry` | `10.0.0.73` | 2026-12-29T00:14:58 |
| `ubuntu` | `Aa1234567` | `10.0.0.73` | 2026-12-29T00:15:02 |
| `ubuntu` | `5y0TXBMjMDK0` | `10.0.0.73` | 2026-12-29T00:15:03 |
| `root` | `Lf123456@` | `10.0.0.73` | 2026-12-29T00:16:18 |
| `root` | `6VEvDfZgOpwP` | `10.0.0.73` | 2026-12-29T00:16:20 |
| `test` | `Qwerty12345` | `43.143.113.228` | 2026-12-29T00:16:36 |
| `test` | `7Vo5PNpANgMq` | `43.143.113.228` | 2026-12-29T00:16:38 |
| `root` | `root@123456789` | `47.237.93.200` | 2026-12-29T00:26:53 |
| `root` | `EAuQpca226CS` | `47.237.93.200` | 2026-12-29T00:26:55 |
| `auditor` | `P@ssw0rd` | `54.38.109.115` | 2026-12-29T00:31:13 |
| `auditor` | `9rUQv36pTpyS` | `54.38.109.115` | 2026-12-29T00:31:14 |
| `root` | `p@ssword1234` | `47.236.24.190` | 2026-12-29T00:33:10 |
| `root` | `kMoF8T2mNaEO` | `47.236.24.190` | 2026-12-29T00:33:12 |
| `postgres` | `postgres1234` | `202.64.141.218` | 2026-12-29T00:33:37 |
| `postgres` | `7hyrldGqaUdJ` | `202.64.141.218` | 2026-12-29T00:33:39 |
| `user` | `gameboy2` | `10.0.0.73` | 2026-12-29T00:33:54 |
_… 219 more successful pair(s) in credentials.json_

---

## 🖥 SSH Fingerprint Intelligence

| Metric | Value |
|---|---|
| Total Sessions Parsed | **117** |
| Sessions with Fingerprint | **17** |
| Unique HASSH Fingerprints | **17** |

**Client Family Distribution:**

| Client Family | Sessions |
|---|---|
| OpenSSH | 62 |
| Go SSH scanner | 15 |
| Unknown | 7 |
| libssh | 2 |
| Nmap scanner | 1 |

**⚠️ Botnet/Scanner KEX Signatures Detected:**

| HASSH | Signature | Sessions | IPs |
|---|---|---|---|
| `f02b0c462905...` | libssh-based | 57 | 55 |
| `7d01d047ace6...` | Mirai/variant | 6 | 3 |
| `aae6b9604f6f...` | libssh-based | 3 | 1 |
| `2ec37a7cc8da...` | Mirai/variant | 2 | 1 |
| `9052c4ab4164...` | Mirai/variant | 2 | 2 |

**Top Fingerprints:**

| HASSH | Client | Sessions | IPs | Botnet Sig |
|---|---|---|---|---|
| `f02b0c462905...` | OpenSSH | 57 | 55 | libssh-based |
| `7d01d047ace6...` | Go SSH scanner | 6 | 3 | Mirai/variant |
| `aae6b9604f6f...` | OpenSSH | 3 | 1 | libssh-based |
| `2ec37a7cc8da...` | Go SSH scanner | 2 | 1 | Mirai/variant |
| `9052c4ab4164...` | OpenSSH | 2 | 2 | Mirai/variant |
| `95420f9d932d...` | Unknown | 2 | 2 | — |
| `084386fa7ae5...` | Go SSH scanner | 2 | 1 | Mirai/variant |
| `b7ecb387a4d7...` | Unknown | 2 | 2 | Generic scanner |

---

## 🌐 ASN Cluster Intelligence

| Metric | Value |
|---|---|
| Total IPs Analysed | **103** |
| Unique ASNs | **41** |
| High-Risk ASNs | **33** |
| Anon Infrastructure ASNs | **0** |

**Top Attack ASNs:**

| ASN | Provider | IPs | Risk |
|---|---|---|---|
| `AS0` |  | 31 | HIGH |
| `AS45102` | Alibaba (US) Technology Co., Ltd. | 17 | HIGH |
| `AS45090` | Shenzhen Tencent Computer Systems Company Limited | 5 | HIGH |
| `AS396982` | Google LLC | 5 | LOW |
| `AS31898` | Oracle Corporation | 4 | HIGH |
| `AS63949` | Akamai Connected Cloud | 3 | HIGH |
| `AS8075` | Microsoft Corporation | 2 | HIGH |
| `AS15169` | Google LLC | 2 | HIGH |

---

---

## 🚨 Priority Cases — Immediate Attention (70)

> Cases with auth success, command execution, or file downloads.
> Each requires individual review. Never grouped.

### 🔴 HIGH · IR-85a626894326

| Field | Detail |
|---|---|
| **Source IP** | `92.118.39[.]63` |
| **First Seen** | 2026-12-29 00:03 |
| **Last Seen** | 2026-12-29 00:03 |
| **Session Duration** | 12s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-29 00:03:31` | `cowrie.session.connect` |
| `2026-12-29 00:03:38` | `cowrie.client.version` |
| `2026-12-29 00:03:38` | `cowrie.client.kex` |
| `2026-12-29 00:03:41` | `cowrie.login.success` |
| `2026-12-29 00:03:43` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `92.118.39[.]63` to AbuseIPDB if not already reported
- [ ] Block `92.118.39[.]63` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-1c6084203d25

| Field | Detail |
|---|---|
| **Source IP** | `47.237.115[.]131` |
| **First Seen** | 2026-12-29 00:14 |
| **Last Seen** | 2026-12-29 00:14 |
| **Session Duration** | 3s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-29 00:14:21` | `cowrie.session.connect` |
| `2026-12-29 00:14:21` | `cowrie.client.version` |
| `2026-12-29 00:14:21` | `cowrie.client.kex` |
| `2026-12-29 00:14:22` | `cowrie.login.success` |
| `2026-12-29 00:14:24` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `47.237.115[.]131` to AbuseIPDB if not already reported
- [ ] Block `47.237.115[.]131` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-52b3ab724ba5

| Field | Detail |
|---|---|
| **Source IP** | `43.143.113[.]228` |
| **First Seen** | 2026-12-29 00:16 |
| **Last Seen** | 2026-12-29 00:21 |
| **Session Duration** | 301s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-29 00:16:35` | `cowrie.session.connect` |
| `2026-12-29 00:16:35` | `cowrie.client.version` |
| `2026-12-29 00:16:35` | `cowrie.client.kex` |
| `2026-12-29 00:16:36` | `cowrie.login.success` |
| `2026-12-29 00:21:36` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `43.143.113[.]228` to AbuseIPDB if not already reported
- [ ] Block `43.143.113[.]228` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-59ef6b36c8ca

| Field | Detail |
|---|---|
| **Source IP** | `47.237.93[.]200` |
| **First Seen** | 2026-12-29 00:26 |
| **Last Seen** | 2026-12-29 00:26 |
| **Session Duration** | 3s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-29 00:26:52` | `cowrie.session.connect` |
| `2026-12-29 00:26:52` | `cowrie.client.version` |
| `2026-12-29 00:26:52` | `cowrie.client.kex` |
| `2026-12-29 00:26:53` | `cowrie.login.success` |
| `2026-12-29 00:26:55` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `47.237.93[.]200` to AbuseIPDB if not already reported
- [ ] Block `47.237.93[.]200` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-a0012cb47129

| Field | Detail |
|---|---|
| **Source IP** | `54.38.109[.]115` |
| **First Seen** | 2026-12-29 00:31 |
| **Last Seen** | 2026-12-29 00:31 |
| **Session Duration** | 1s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-29 00:31:13` | `cowrie.session.connect` |
| `2026-12-29 00:31:13` | `cowrie.client.version` |
| `2026-12-29 00:31:13` | `cowrie.client.kex` |
| `2026-12-29 00:31:13` | `cowrie.login.success` |
| `2026-12-29 00:31:14` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `54.38.109[.]115` to AbuseIPDB if not already reported
- [ ] Block `54.38.109[.]115` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-2189c3abdd5a

| Field | Detail |
|---|---|
| **Source IP** | `47.236.24[.]190` |
| **First Seen** | 2026-12-29 00:33 |
| **Last Seen** | 2026-12-29 00:33 |
| **Session Duration** | 3s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-29 00:33:09` | `cowrie.session.connect` |
| `2026-12-29 00:33:09` | `cowrie.client.version` |
| `2026-12-29 00:33:09` | `cowrie.client.kex` |
| `2026-12-29 00:33:10` | `cowrie.login.success` |
| `2026-12-29 00:33:12` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `47.236.24[.]190` to AbuseIPDB if not already reported
- [ ] Block `47.236.24[.]190` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-a2d5659d9746

| Field | Detail |
|---|---|
| **Source IP** | `202.64.141[.]218` |
| **First Seen** | 2026-12-29 00:33 |
| **Last Seen** | 2026-12-29 00:33 |
| **Session Duration** | 3s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-29 00:33:36` | `cowrie.session.connect` |
| `2026-12-29 00:33:36` | `cowrie.client.version` |
| `2026-12-29 00:33:36` | `cowrie.client.kex` |
| `2026-12-29 00:33:37` | `cowrie.login.success` |
| `2026-12-29 00:33:39` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `202.64.141[.]218` to AbuseIPDB if not already reported
- [ ] Block `202.64.141[.]218` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-7cf7367a1515

| Field | Detail |
|---|---|
| **Source IP** | `187.237.252[.]211` |
| **First Seen** | 2026-12-29 00:41 |
| **Last Seen** | 2026-12-29 00:41 |
| **Session Duration** | 1s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-29 00:41:48` | `cowrie.session.connect` |
| `2026-12-29 00:41:48` | `cowrie.client.version` |
| `2026-12-29 00:41:48` | `cowrie.client.kex` |
| `2026-12-29 00:41:48` | `cowrie.login.success` |
| `2026-12-29 00:41:49` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `187.237.252[.]211` to AbuseIPDB if not already reported
- [ ] Block `187.237.252[.]211` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-304a27399e13

| Field | Detail |
|---|---|
| **Source IP** | `47.236.182[.]68` |
| **First Seen** | 2026-12-29 00:42 |
| **Last Seen** | 2026-12-29 00:42 |
| **Session Duration** | 3s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-29 00:42:27` | `cowrie.session.connect` |
| `2026-12-29 00:42:27` | `cowrie.client.version` |
| `2026-12-29 00:42:27` | `cowrie.client.kex` |
| `2026-12-29 00:42:28` | `cowrie.login.success` |
| `2026-12-29 00:42:30` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `47.236.182[.]68` to AbuseIPDB if not already reported
- [ ] Block `47.236.182[.]68` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-c4871a14f1bb

| Field | Detail |
|---|---|
| **Source IP** | `57.128.201[.]68` |
| **First Seen** | 2026-12-29 00:43 |
| **Last Seen** | 2026-12-29 00:43 |
| **Session Duration** | 1s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-29 00:43:18` | `cowrie.session.connect` |
| `2026-12-29 00:43:18` | `cowrie.client.version` |
| `2026-12-29 00:43:18` | `cowrie.client.kex` |
| `2026-12-29 00:43:19` | `cowrie.login.success` |
| `2026-12-29 00:43:20` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `57.128.201[.]68` to AbuseIPDB if not already reported
- [ ] Block `57.128.201[.]68` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-6a78ed5b4470

| Field | Detail |
|---|---|
| **Source IP** | `47.236.58[.]35` |
| **First Seen** | 2026-12-29 00:48 |
| **Last Seen** | 2026-12-29 00:48 |
| **Session Duration** | 3s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-29 00:48:50` | `cowrie.session.connect` |
| `2026-12-29 00:48:50` | `cowrie.client.version` |
| `2026-12-29 00:48:50` | `cowrie.client.kex` |
| `2026-12-29 00:48:51` | `cowrie.login.success` |
| `2026-12-29 00:48:53` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `47.236.58[.]35` to AbuseIPDB if not already reported
- [ ] Block `47.236.58[.]35` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-fcb9b19ac7b4

| Field | Detail |
|---|---|
| **Source IP** | `77.90.185[.]29` |
| **First Seen** | 2026-12-29 00:49 |
| **Last Seen** | 2026-12-29 00:49 |
| **Session Duration** | 0s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TCP Tunnel** | ⚠️ `cowrie.direct-tcpip` — port forwarding / proxy attempt |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-29 00:49:58` | `cowrie.session.connect` |
| `2026-12-29 00:49:58` | `cowrie.client.version` |
| `2026-12-29 00:49:58` | `cowrie.client.kex` |
| `2026-12-29 00:49:59` | `cowrie.login.success` |
| `2026-12-29 00:49:59` | `cowrie.direct-tcpip.request` |
| `2026-12-29 00:49:59` | `cowrie.direct-tcpip.ja4` |
| `2026-12-29 00:49:59` | `cowrie.direct-tcpip.data` |
| `2026-12-29 00:49:59` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `77.90.185[.]29` to AbuseIPDB if not already reported
- [ ] Block `77.90.185[.]29` at perimeter firewall / security group
- [ ] Investigate TCP tunnel target — port forwarding via honeypot
- [ ] Confirm tunnel target is not internal infrastructure
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-07cdaf4d7725

| Field | Detail |
|---|---|
| **Source IP** | `47.236.241[.]240` |
| **First Seen** | 2026-12-29 00:52 |
| **Last Seen** | 2026-12-29 00:53 |
| **Session Duration** | 3s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-29 00:52:59` | `cowrie.session.connect` |
| `2026-12-29 00:52:59` | `cowrie.client.version` |
| `2026-12-29 00:53:00` | `cowrie.client.kex` |
| `2026-12-29 00:53:01` | `cowrie.login.success` |
| `2026-12-29 00:53:03` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `47.236.241[.]240` to AbuseIPDB if not already reported
- [ ] Block `47.236.241[.]240` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-cf5f5c3c569e

| Field | Detail |
|---|---|
| **Source IP** | `138.226.239[.]234` |
| **First Seen** | 2026-12-29 00:54 |
| **Last Seen** | 2026-12-29 00:54 |
| **Session Duration** | 0s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TCP Tunnel** | ⚠️ `cowrie.direct-tcpip` — port forwarding / proxy attempt |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-29 00:54:15` | `cowrie.session.connect` |
| `2026-12-29 00:54:15` | `cowrie.client.version` |
| `2026-12-29 00:54:15` | `cowrie.client.kex` |
| `2026-12-29 00:54:16` | `cowrie.login.success` |
| `2026-12-29 00:54:16` | `cowrie.direct-tcpip.request` |
| `2026-12-29 00:54:16` | `cowrie.direct-tcpip.ja4` |
| `2026-12-29 00:54:16` | `cowrie.direct-tcpip.data` |
| `2026-12-29 00:54:16` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `138.226.239[.]234` to AbuseIPDB if not already reported
- [ ] Block `138.226.239[.]234` at perimeter firewall / security group
- [ ] Investigate TCP tunnel target — port forwarding via honeypot
- [ ] Confirm tunnel target is not internal infrastructure
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-27c4ced41e15

| Field | Detail |
|---|---|
| **Source IP** | `157.230.20[.]248` |
| **First Seen** | 2026-12-29 00:56 |
| **Last Seen** | 2026-12-29 00:56 |
| **Session Duration** | 1s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-29 00:56:00` | `cowrie.session.connect` |
| `2026-12-29 00:56:00` | `cowrie.client.version` |
| `2026-12-29 00:56:00` | `cowrie.client.kex` |
| `2026-12-29 00:56:01` | `cowrie.login.success` |
| `2026-12-29 00:56:02` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `157.230.20[.]248` to AbuseIPDB if not already reported
- [ ] Block `157.230.20[.]248` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-808376e1c5fe

| Field | Detail |
|---|---|
| **Source IP** | `47.85.25[.]32` |
| **First Seen** | 2026-12-29 00:57 |
| **Last Seen** | 2026-12-29 00:57 |
| **Session Duration** | 0s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-29 00:57:36` | `cowrie.session.connect` |
| `2026-12-29 00:57:36` | `cowrie.client.version` |
| `2026-12-29 00:57:36` | `cowrie.client.kex` |
| `2026-12-29 00:57:36` | `cowrie.login.success` |
| `2026-12-29 00:57:36` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `47.85.25[.]32` to AbuseIPDB if not already reported
- [ ] Block `47.85.25[.]32` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-8812c4ebc54e

| Field | Detail |
|---|---|
| **Source IP** | `138.226.239[.]233` |
| **First Seen** | 2026-12-29 00:59 |
| **Last Seen** | 2026-12-29 00:59 |
| **Session Duration** | 1s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TCP Tunnel** | ⚠️ `cowrie.direct-tcpip` — port forwarding / proxy attempt |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-29 00:59:49` | `cowrie.session.connect` |
| `2026-12-29 00:59:49` | `cowrie.client.version` |
| `2026-12-29 00:59:50` | `cowrie.client.kex` |
| `2026-12-29 00:59:51` | `cowrie.login.success` |
| `2026-12-29 00:59:51` | `cowrie.direct-tcpip.request` |
| `2026-12-29 00:59:51` | `cowrie.direct-tcpip.ja4` |
| `2026-12-29 00:59:51` | `cowrie.direct-tcpip.data` |
| `2026-12-29 00:59:51` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `138.226.239[.]233` to AbuseIPDB if not already reported
- [ ] Block `138.226.239[.]233` at perimeter firewall / security group
- [ ] Investigate TCP tunnel target — port forwarding via honeypot
- [ ] Confirm tunnel target is not internal infrastructure
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-791038a6867e

| Field | Detail |
|---|---|
| **Source IP** | `14.103.9[.]211` |
| **First Seen** | 2026-12-29 01:20 |
| **Last Seen** | 2026-12-29 01:20 |
| **Session Duration** | 1s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-29 01:20:53` | `cowrie.session.connect` |
| `2026-12-29 01:20:53` | `cowrie.client.version` |
| `2026-12-29 01:20:54` | `cowrie.client.kex` |
| `2026-12-29 01:20:55` | `cowrie.login.success` |
| `2026-12-29 01:20:55` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `14.103.9[.]211` to AbuseIPDB if not already reported
- [ ] Block `14.103.9[.]211` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-5b583680a517

| Field | Detail |
|---|---|
| **Source IP** | `194.249.0[.]151` |
| **First Seen** | 2026-12-29 01:22 |
| **Last Seen** | 2026-12-29 01:22 |
| **Session Duration** | 9s |
| **Login Attempts** | 2 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `/ip cloud print, ifconfig, uname -a, cat /proc/cpuinfo, ps | grep '[Mm]iner'` |
| **TTPs (MITRE)** | T1057 · T1078 · T1083 · T1110.001 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-29 01:22:01` | `cowrie.session.connect` |
| `2026-12-29 01:22:01` | `cowrie.client.version` |
| `2026-12-29 01:22:01` | `cowrie.client.kex` |
| `2026-12-29 01:22:02` | `cowrie.login.failed` |
| `2026-12-29 01:22:03` | `cowrie.login.success` |
| `2026-12-29 01:22:04` | `cowrie.session.params` |
| `2026-12-29 01:22:04` | `cowrie.command.input` |
| `2026-12-29 01:22:04` | `cowrie.command.failed` |
| `2026-12-29 01:22:04` | `cowrie.log.closed` |
| `2026-12-29 01:22:04` | `cowrie.session.params` |
| `2026-12-29 01:22:04` | `cowrie.command.input` |
| `2026-12-29 01:22:04` | `cowrie.log.closed` |
| `2026-12-29 01:22:05` | `cowrie.session.params` |
| `2026-12-29 01:22:05` | `cowrie.command.input` |
| `2026-12-29 01:22:05` | `cowrie.log.closed` |
| … | _19 more event(s) — see ir_cases.json_ |

**Recommended Actions:**
- [ ] Submit `194.249.0[.]151` to AbuseIPDB if not already reported
- [ ] Block `194.249.0[.]151` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-018aed52e5c1

| Field | Detail |
|---|---|
| **Source IP** | `110.166.65[.]129` |
| **First Seen** | 2026-12-29 01:25 |
| **Last Seen** | 2026-12-29 01:30 |
| **Session Duration** | 301s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-29 01:25:27` | `cowrie.session.connect` |
| `2026-12-29 01:25:27` | `cowrie.client.version` |
| `2026-12-29 01:25:27` | `cowrie.client.kex` |
| `2026-12-29 01:25:29` | `cowrie.login.success` |
| `2026-12-29 01:30:29` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `110.166.65[.]129` to AbuseIPDB if not already reported
- [ ] Block `110.166.65[.]129` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-f3f071f721cc

| Field | Detail |
|---|---|
| **Source IP** | `45.154.89[.]168` |
| **First Seen** | 2026-12-29 01:30 |
| **Last Seen** | 2026-12-29 01:30 |
| **Session Duration** | 2s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-29 01:30:43` | `cowrie.session.connect` |
| `2026-12-29 01:30:43` | `cowrie.client.version` |
| `2026-12-29 01:30:44` | `cowrie.client.kex` |
| `2026-12-29 01:30:44` | `cowrie.login.success` |
| `2026-12-29 01:30:46` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `45.154.89[.]168` to AbuseIPDB if not already reported
- [ ] Block `45.154.89[.]168` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-5b782d67fc64

| Field | Detail |
|---|---|
| **Source IP** | `115.178.75[.]243` |
| **First Seen** | 2026-12-29 01:32 |
| **Last Seen** | 2026-12-29 01:32 |
| **Session Duration** | 2s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-29 01:32:54` | `cowrie.session.connect` |
| `2026-12-29 01:32:54` | `cowrie.client.version` |
| `2026-12-29 01:32:54` | `cowrie.client.kex` |
| `2026-12-29 01:32:55` | `cowrie.login.success` |
| `2026-12-29 01:32:56` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `115.178.75[.]243` to AbuseIPDB if not already reported
- [ ] Block `115.178.75[.]243` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-dc47d242ede5

| Field | Detail |
|---|---|
| **Source IP** | `129.121.47[.]202` |
| **First Seen** | 2026-12-29 01:33 |
| **Last Seen** | 2026-12-29 01:33 |
| **Session Duration** | 1s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-29 01:33:04` | `cowrie.session.connect` |
| `2026-12-29 01:33:04` | `cowrie.client.version` |
| `2026-12-29 01:33:04` | `cowrie.client.kex` |
| `2026-12-29 01:33:05` | `cowrie.login.success` |
| `2026-12-29 01:33:06` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `129.121.47[.]202` to AbuseIPDB if not already reported
- [ ] Block `129.121.47[.]202` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-89d8a2343b67

| Field | Detail |
|---|---|
| **Source IP** | `175.178.99[.]93` |
| **First Seen** | 2026-12-29 01:43 |
| **Last Seen** | 2026-12-29 01:43 |
| **Session Duration** | 3s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-29 01:43:47` | `cowrie.session.connect` |
| `2026-12-29 01:43:47` | `cowrie.client.version` |
| `2026-12-29 01:43:48` | `cowrie.client.kex` |
| `2026-12-29 01:43:49` | `cowrie.login.success` |
| `2026-12-29 01:43:51` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `175.178.99[.]93` to AbuseIPDB if not already reported
- [ ] Block `175.178.99[.]93` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-d69a88909380

| Field | Detail |
|---|---|
| **Source IP** | `87.228.99[.]223` |
| **First Seen** | 2026-12-29 01:49 |
| **Last Seen** | 2026-12-29 01:49 |
| **Session Duration** | 1s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-29 01:49:26` | `cowrie.session.connect` |
| `2026-12-29 01:49:26` | `cowrie.client.version` |
| `2026-12-29 01:49:26` | `cowrie.client.kex` |
| `2026-12-29 01:49:27` | `cowrie.login.success` |
| `2026-12-29 01:49:28` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `87.228.99[.]223` to AbuseIPDB if not already reported
- [ ] Block `87.228.99[.]223` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### Additional priority cases (45) — compact view

| Case | Severity | Source IP | First Seen | Auth | Cmds | DL | TTPs |
|---|---|---|---|---|---|---|---|
| IR-3dfb622a1b3e | HIGH | `136.248.121[.]226` | 2026-12-29 01:56 | Y | 0 | 0 | `T1078 · T1592` |
| IR-c6eaf7cf83b1 | HIGH | `47.117.57[.]135` | 2026-12-29 01:57 | Y | 0 | 0 | `T1078 · T1592` |
| IR-cc0490b3c280 | HIGH | `142.93.116[.]14` | 2026-12-29 01:59 | Y | 0 | 0 | `T1078 · T1592` |
| IR-4bcd01339caf | HIGH | `199.165.159[.]89` | 2026-12-29 02:12 | Y | 3 | 0 | `T1078` |
| IR-c5be94577d14 | HIGH | `12.156.67[.]18` | 2026-12-29 02:14 | Y | 0 | 0 | `T1078 · T1592` |
| IR-f9d4c7d18411 | HIGH | `8.219.214[.]109` | 2026-12-29 02:15 | Y | 0 | 0 | `T1078 · T1592` |
| IR-1301b83c3f45 | HIGH | `8.219.200[.]224` | 2026-12-29 02:18 | Y | 0 | 0 | `T1078 · T1592` |
| IR-6280e6caf895 | HIGH | `81.68.238[.]92` | 2026-12-29 02:20 | Y | 0 | 0 | `T1078 · T1592` |
| IR-69238b86c84c | HIGH | `47.237.2[.]246` | 2026-12-29 02:24 | Y | 0 | 0 | `T1078 · T1592` |
| IR-552332c966be | HIGH | `196.189.126[.]28` | 2026-12-29 02:30 | Y | 0 | 0 | `T1078 · T1592` |
| IR-ef985a756d9e | HIGH | `139.198.113[.]29` | 2026-12-29 02:31 | Y | 0 | 0 | `T1078 · T1592` |
| IR-63599514f927 | HIGH | `47.237.15[.]82` | 2026-12-29 02:34 | Y | 0 | 0 | `T1078 · T1592` |
| IR-9cceaaaf31fe | HIGH | `118.107.139[.]224` | 2026-12-29 02:36 | Y | 0 | 0 | `T1078 · T1592` |
| IR-79cb7de0d326 | HIGH | `47.84.32[.]159` | 2026-12-29 02:45 | Y | 0 | 0 | `T1078 · T1592` |
| IR-b46cd73d1903 | HIGH | `77.90.185[.]29` | 2026-12-29 03:02 | Y | 0 | 0 | `T1078 · T1592` |
| IR-e75a78ebb0c1 | HIGH | `138.226.239[.]233` | 2026-12-29 03:03 | Y | 0 | 0 | `T1078 · T1592` |
| IR-b1515aa92877 | HIGH | `138.226.239[.]234` | 2026-12-29 03:04 | Y | 0 | 0 | `T1078 · T1592` |
| IR-cb5221deefa8 | HIGH | `182.44.27[.]231` | 2026-12-29 03:04 | Y | 0 | 0 | `T1078 · T1592` |
| IR-0c7b5a2f5a32 | HIGH | `47.84.2[.]3` | 2026-12-29 03:08 | Y | 0 | 0 | `T1078 · T1592` |
| IR-0cac224eda28 | HIGH | `161.97.134[.]31` | 2026-12-29 03:18 | Y | 0 | 0 | `T1078 · T1592` |
| IR-befdb307ad13 | HIGH | `47.84.84[.]111` | 2026-12-29 03:23 | Y | 0 | 0 | `T1078 · T1592` |
| IR-7b995b92903b | HIGH | `47.236.107[.]69` | 2026-12-29 03:25 | Y | 0 | 0 | `T1078 · T1592` |
| IR-a51855be7a70 | HIGH | `46.218.112[.]38` | 2026-12-29 03:30 | Y | 0 | 0 | `T1078 · T1592` |
| IR-3080ed32e21d | HIGH | `73.144.162[.]209` | 2026-12-29 03:31 | Y | 9 | 0 | `T1057 · T1078 · T1083` |
| IR-9f4d06fe1248 | HIGH | `41.128.181[.]199` | 2026-12-29 03:31 | Y | 0 | 0 | `T1078 · T1592` |
| IR-d82709635d6e | HIGH | `47.236.232[.]113` | 2026-12-29 03:32 | Y | 0 | 0 | `T1078 · T1592` |
| IR-9cb10e6a5b32 | HIGH | `203.113.105[.]99` | 2026-12-29 03:35 | Y | 0 | 0 | `T1078 · T1592` |
| IR-3852a29e0b40 | HIGH | `8.219.150[.]6` | 2026-12-29 03:35 | Y | 0 | 0 | `T1078 · T1592` |
| IR-3728ae67a700 | HIGH | `70.54.182[.]130` | 2026-12-29 03:36 | Y | 0 | 0 | `T1078 · T1592` |
| IR-0c867a393afd | HIGH | `35.210.158[.]251` | 2026-12-29 03:40 | Y | 0 | 0 | `T1078 · T1592` |
| IR-b5c7513ce2b2 | HIGH | `81.70.78[.]41` | 2026-12-29 03:43 | Y | 0 | 0 | `T1078 · T1592` |
| IR-3990f3408db3 | HIGH | `129.121.139[.]180` | 2026-12-29 03:45 | Y | 0 | 0 | `T1078 · T1592` |
| IR-369055b3132d | HIGH | `50.6.23[.]55` | 2026-12-29 03:46 | Y | 0 | 0 | `T1078 · T1592` |
| IR-c3a2979c9c09 | HIGH | `177.70.164[.]29` | 2026-12-29 03:52 | Y | 0 | 0 | `T1078 · T1592` |
| IR-35ffaae69ebf | HIGH | `129.121.47[.]202` | 2026-12-29 03:53 | Y | 0 | 0 | `T1078 · T1592` |
| IR-959dcc5663f3 | HIGH | `43.139.150[.]30` | 2026-12-29 04:13 | Y | 0 | 0 | `T1078 · T1592` |
| IR-4ebf4f2813fa | HIGH | `43.110.37[.]23` | 2026-12-29 04:31 | Y | 0 | 0 | `T1078 · T1592` |
| IR-f148c1eeefa1 | HIGH | `47.237.120[.]59` | 2026-12-29 04:33 | Y | 0 | 0 | `T1078 · T1592` |
| IR-516f281897fc | HIGH | `35.210.107[.]20` | 2026-12-29 04:34 | Y | 0 | 0 | `T1078 · T1592` |
| IR-e3e8a3f74cfe | HIGH | `129.121.139[.]180` | 2026-12-29 04:42 | Y | 0 | 0 | `T1078 · T1592` |
| IR-9c1e5a8621bf | HIGH | `49.233.135[.]115` | 2026-12-29 04:45 | Y | 0 | 0 | `T1078 · T1592` |
| IR-9fd03cc86486 | HIGH | `47.253.135[.]6` | 2026-12-29 04:47 | Y | 0 | 0 | `T1078 · T1592` |
| IR-afbd1e06b941 | HIGH | `45.172.153[.]100` | 2026-12-29 04:53 | Y | 0 | 0 | `T1078 · T1592` |
| IR-ef5e3210f818 | HIGH | `62.10.174[.]7` | 2026-12-29 04:54 | Y | 0 | 0 | `T1078 · T1592` |
| IR-1e10f8af758c | HIGH | `47.237.122[.]43` | 2026-12-29 04:54 | Y | 0 | 0 | `T1078 · T1592` |

---

## 📡 Reconnaissance Activity — Grouped by Source IP

> Repeated connect/close sessions with no auth success, commands, or downloads.
> Grouped within a 120-minute window per IP to reduce noise.

| IP | Sessions | First Seen | Last Seen | Duration | Login Attempts | TTPs | Severity |
|---|---|---|---|---|---|---|---|
| `186.195.16[.]41` | **2** | 2026-12-29 03:52 | 2026-12-29 04:21 | 3m | 0 | `T1592` | 🟢 LOW |
| `100.55.80[.]1` | 1 | 2026-12-29 00:01 | 2026-12-29 00:01 | 3s | 0 | `T1592` | 🟢 LOW |
| `113.192.48[.]182` | 1 | 2026-12-29 00:33 | 2026-12-29 00:33 | 0s | 0 | `T1592` | 🟢 LOW |
| `151.243.11[.]184` | 1 | 2026-12-29 01:44 | 2026-12-29 01:44 | 3s | 0 | `T1592` | 🟢 LOW |
| `172.234.217[.]129` | 1 | 2026-12-29 00:30 | 2026-12-29 00:30 | 0s | 0 | `T1592` | 🟢 LOW |
| `18.218.118[.]203` | 1 | 2026-12-29 03:13 | 2026-12-29 03:13 | 0s | 0 | `T1592` | 🟢 LOW |
| `186.195.16[.]41` | 1 | 2026-12-29 00:07 | 2026-12-29 00:07 | 0s | 0 | `T1592` | 🟢 LOW |
| `190.163.114[.]247` | 1 | 2026-12-29 04:28 | 2026-12-29 04:28 | 0s | 0 | `T1592` | 🟢 LOW |
| `216.226.77[.]10` | 1 | 2026-12-29 03:27 | 2026-12-29 03:27 | 0s | 0 | `T1592` | 🟢 LOW |
| `24.168.236[.]15` | 1 | 2026-12-29 03:01 | 2026-12-29 03:01 | 13s | 0 | `T1592` | 🟢 LOW |
| `3.129.187[.]38` | 1 | 2026-12-29 04:16 | 2026-12-29 04:16 | 0s | 0 | `T1592` | 🟢 LOW |
| `31.220.3[.]165` | 1 | 2026-12-29 01:49 | 2026-12-29 01:49 | 33s | 0 | `T1592` | 🟢 LOW |
| `35.210.107[.]20` | 1 | 2026-12-29 04:34 | 2026-12-29 04:34 | 2s | 0 | `T1592` | 🟢 LOW |
| `35.210.158[.]251` | 1 | 2026-12-29 03:40 | 2026-12-29 03:41 | 3s | 0 | `T1592` | 🟢 LOW |
| `35.210.23[.]62` | 1 | 2026-12-29 04:14 | 2026-12-29 04:14 | 0s | 0 | `T1592` | 🟢 LOW |
| `45.148.10[.]61` | 1 | 2026-12-29 01:11 | 2026-12-29 01:11 | 0s | 0 | `T1592` | 🟢 LOW |
| `45.148.10[.]61` | 1 | 2026-12-29 04:36 | 2026-12-29 04:36 | 0s | 0 | `T1592` | 🟢 LOW |
| `45.188.186[.]150` | 1 | 2026-12-29 01:53 | 2026-12-29 01:53 | 13s | 0 | `T1592` | 🟢 LOW |
| `52.170.194[.]23` | 1 | 2026-12-29 02:09 | 2026-12-29 02:09 | 7s | 0 | `T1592` | 🟢 LOW |
| `52.188.82[.]159` | 1 | 2026-12-29 00:31 | 2026-12-29 00:31 | 9s | 0 | `T1592` | 🟢 LOW |
| `64.62.197[.]236` | 1 | 2026-12-29 03:30 | 2026-12-29 03:30 | 4s | 0 | `T1592` | 🟢 LOW |
| `64.62.197[.]62` | 1 | 2026-12-29 03:03 | 2026-12-29 03:03 | 2s | 0 | `T1592` | 🟢 LOW |
| `69.164.214[.]189` | 1 | 2026-12-29 02:34 | 2026-12-29 02:34 | 31s | 0 | `T1592` | 🟢 LOW |
| `79.108.231[.]5` | 1 | 2026-12-29 02:35 | 2026-12-29 02:35 | 0s | 0 | `T1592` | 🟢 LOW |
| `80.94.92[.]69` | 1 | 2026-12-29 00:56 | 2026-12-29 00:56 | 0s | 0 | `T1592` | 🟢 LOW |
| `85.155.15[.]188` | 1 | 2026-12-29 00:59 | 2026-12-29 00:59 | 10s | 0 | `T1592` | 🟢 LOW |
| `85.155.15[.]188` | 1 | 2026-12-29 03:21 | 2026-12-29 03:21 | 10s | 0 | `T1592` | 🟢 LOW |
| `85.192.188[.]155` | 1 | 2026-12-29 04:05 | 2026-12-29 04:05 | 0s | 0 | `T1592` | 🟢 LOW |
| `85.217.149[.]21` | 1 | 2026-12-29 04:24 | 2026-12-29 04:24 | 0s | 0 | `T1592` | 🟢 LOW |
| `87.236.176[.]253` | 1 | 2026-12-29 00:21 | 2026-12-29 00:21 | 1s | 0 | `T1592` | 🟢 LOW |
| `91.204.188[.]157` | 1 | 2026-12-29 01:52 | 2026-12-29 01:52 | 0s | 0 | `T1592` | 🟢 LOW |
| `92.118.39[.]63` | 1 | 2026-12-29 00:00 | 2026-12-29 00:00 | 9s | 0 | `T1592` | 🟢 LOW |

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
| `77.90.185[.]29` | LT | IIC RAIL LIMITED | **100** ⚠️ | 50 |
| `35.210.107[.]20` | BE | Google LLC | **100** ⚠️ | 50 |
| `199.165.159[.]89` | US | The Shadowserver Foundation, Inc. | **100** ⚠️ | 50 |
| `79.108.231[.]5` | ES | ATUAXANELA, S.L. | **100** ⚠️ | 8 |
| `85.217.149[.]21` | CA | Modat B.V. | **100** ⚠️ | 50 |
| `203.113.105[.]99` | TH | TOT Public Company Limited Bangkok | **100** ⚠️ | 50 |
| `47.237.115[.]131` | SG | Alibaba Cloud LLC | **100** ⚠️ | 9 |
| `151.243.11[.]184` | NL | LLC VASH KREDIT BANK | **100** ⚠️ | 50 |
| `87.236.176[.]253` | GB | Driftnet Ltd | **100** ⚠️ | 50 |
| `47.237.15[.]82` | SG | Alibaba Cloud LLC | **100** ⚠️ | 18 |

---

## 🎯 Top TTPs Observed (MITRE ATT&CK)

| TTP ID | Count |
|---|---|
| [T1592](https://attack.mitre.org/techniques/T1592) | 87 |
| [T1078](https://attack.mitre.org/techniques/T1078) | 74 |
| [T1057](https://attack.mitre.org/techniques/T1057) | 5 |
| [T1083](https://attack.mitre.org/techniques/T1083) | 3 |
| [T1110.001](https://attack.mitre.org/techniques/T1110/001) | 2 |

---

## 🔕 False Positive Summary (14 filtered)

| Reason | Count |
|---|---|
| AbuseIPDB score 0 below threshold 25 | 5 |
| AbuseIPDB score 19 below threshold 25 | 3 |
| AbuseIPDB score 4 below threshold 25 | 1 |
| Mass-scanner pattern: no commands, no downloads, ≤2 login attempts | 5 |

> FP threshold: AbuseIPDB score < 25. Known scanner ISPs auto-filtered.

---

## ⚙️ Pipeline Health

| Tool | Role | Status |
|---|---|---|
| Tool 05  | Network Monitor (port 2222) | ✅ HEALTHY |
| Tool 26  | Incident Timeline Generator | ✅ 117 cases |
| Tool 34  | Credential Extractor        | ✅ 258 attempts |
| Tool 35  | SSH Fingerprint Aggregator  | ✅ 17 fingerprints |
| Tool 36  | Command Clustering          | ✅ 4 clusters |
| Tool 27  | Threat Intel Feeder         | ✅ 103 IPs enriched |
| Tool 29  | False Positive Tracker      | ✅ 14 filtered (12.0%) |
| Tool 30  | Metric Exporter             | ✅ stats.json written |
| Tool 30b | ASN Clustering              | ✅ 41 ASNs |
| Tool 31  | Malware Analyzer            | ✅ 49 files |
| Tool 33  | YARA Classifier             | ✅ 39 classified |
| Tool 28  | SOC Handover Report         | ✅ This report (v2.2) |

> **Report grouping:** 70 priority case(s) shown individually · 32 recon entry/entries in table (1 group(s) consolidating 2 session(s)).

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
_Report time: 2026-12-29T05:12:09Z_
