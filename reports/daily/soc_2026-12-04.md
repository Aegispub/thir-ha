# 🛡 THIR · SOC Shift Handover Report

| Field | Value |
|---|---|
| **Report Date** | 2026-12-04 |
| **Generated At** | 2026-12-04T12:00:13Z |
| **Shift Time** | 12:00 UTC |
| **Honeypot Status** | ✅ HEALTHY |
| **Source** | Cowrie SSH Honeypot · Oracle Cloud HA · Port 2222 |

---

## 📊 Executive Summary

| Metric | Value |
|---|---|
| Total Sessions Captured | **224** |
| Confirmed Threats | **162** |
| False Positives Filtered | **62** (27.7%) |
| Unique Attacker IPs | **149** |
| Countries of Origin | **32** |
| High Severity Cases | **76** |
| Medium Severity Cases | **0** |
| Low Severity Cases | **148** |
| Malware Samples Analyzed | **9** HIGH · **26** MED · 0 empty upload attempt(s) |

---

## 🔑 Credential Intelligence

| Metric | Value |
|---|---|
| Total Auth Attempts | **396** |
| Unique Credential Pairs | **265** |
| Unique Usernames | **150** |
| Unique Passwords | **242** |
| Successful Auth Pairs | **309** |

**Top Usernames:**

| Username | Attempts |
|---|---|
| `root` | 114 |
| `support` | 22 |
| `admin` | 20 |
| `sshd` | 15 |
| `telecomadmin` | 15 |

**Top Passwords:**

| Password | Attempts |
|---|---|
| `admin` | 29 |
| `support` | 22 |
| `Lt111111` | 16 |
| `admintelecom` | 15 |
| `abcd1234` | 14 |

**Top Credential Pairs:**

| Username | Password | Attempts |
|---|---|---|
| `support` | `support` | 22 |
| `sshd` | `admin` | 15 |
| `telecomadmin` | `admintelecom` | 15 |
| `admin` | `admin` | 12 |
| `root` | `root` | 11 |

**⚠️ Successful Auth Pairs (Priority — cross-reference with IR cases):**

| Username | Password | Source IP | Timestamp |
|---|---|---|---|
| `root` | `test@123` | `2.57.122.165` | 2026-12-04T00:00:07 |
| `root` | `root@123` | `2.57.122.165` | 2026-12-04T00:02:29 |
| `admin` | `SEVICE@123456` | `10.0.0.73` | 2026-12-04T00:16:39 |
| `support` | `support` | `10.0.0.73` | 2026-12-04T00:16:56 |
| `wasu` | `!QAZxsw2cde3` | `10.0.0.73` | 2026-12-04T00:16:57 |
| `b` | `b` | `10.0.0.73` | 2026-12-04T00:18:32 |
| `root` | `ZAQ!2wsx` | `103.248.120.6` | 2026-12-04T00:20:22 |
| `345gs5662d34` | `345gs5662d34` | `103.248.120.6` | 2026-12-04T00:20:33 |
| `root` | `3245gs5662d34` | `103.248.120.6` | 2026-12-04T00:20:36 |
| `root` | `Root2022$` | `10.0.0.73` | 2026-12-04T00:21:16 |
| `support` | `support` | `176.53.159.196` | 2026-12-04T00:24:08 |
| `root` | `Hierarchy@123` | `10.0.0.73` | 2026-12-04T00:31:52 |
| `GET / HTTP/1.1` | `Host: 129.80.119.236:2323` | `162.216.150.133` | 2026-12-04T00:33:28 |
| `root` | `Junction@123` | `10.0.0.73` | 2026-12-04T00:33:40 |
| `root` | `Abcd@123456` | `103.248.120.6` | 2026-12-04T00:44:19 |
| `sshd` | `admin` | `77.90.185.29` | 2026-12-04T00:52:06 |
| `telecomadmin` | `admintelecom` | `10.0.0.73` | 2026-12-04T00:53:01 |
| `sshd` | `admin` | `10.0.0.73` | 2026-12-04T00:53:08 |
| `sshd` | `admin` | `138.226.239.233` | 2026-12-04T00:53:45 |
| `root` | `abcd1234` | `77.90.185.29` | 2026-12-04T00:53:55 |
_… 289 more successful pair(s) in credentials.json_

---

## 🖥 SSH Fingerprint Intelligence

| Metric | Value |
|---|---|
| Total Sessions Parsed | **224** |
| Sessions with Fingerprint | **29** |
| Unique HASSH Fingerprints | **29** |

**Client Family Distribution:**

| Client Family | Sessions |
|---|---|
| Go SSH scanner | 54 |
| libssh | 17 |
| OpenSSH | 8 |
| Unknown | 6 |
| Perl Net::SSH | 3 |

**⚠️ Botnet/Scanner KEX Signatures Detected:**

| HASSH | Signature | Sessions | IPs |
|---|---|---|---|
| `7d01d047ace6...` | Mirai/variant | 16 | 4 |
| `f555226df196...` | Mirai/variant | 10 | 6 |
| `16443846184e...` | Generic scanner | 9 | 5 |
| `eff4c24daffc...` | Modern SSH client | 6 | 1 |
| `03a80b21afa8...` | Modern SSH client | 5 | 2 |

**Top Fingerprints:**

| HASSH | Client | Sessions | IPs | Botnet Sig |
|---|---|---|---|---|
| `7d01d047ace6...` | Go SSH scanner | 16 | 4 | Mirai/variant |
| `f555226df196...` | libssh | 10 | 6 | Mirai/variant |
| `16443846184e...` | Go SSH scanner | 9 | 5 | Generic scanner |
| `eff4c24daffc...` | Go SSH scanner | 6 | 1 | Modern SSH client |
| `95420f9d932d...` | OpenSSH | 6 | 6 | — |
| `03a80b21afa8...` | libssh | 5 | 2 | Modern SSH client |
| `0a07365cc01f...` | Go SSH scanner | 4 | 3 | Generic scanner |
| `98ddc5604ef6...` | Go SSH scanner | 4 | 2 | Modern SSH client |

---

## ⚔️ Attack Campaign Intelligence

| Metric | Value |
|---|---|
| Total Command Clusters | **14** |
| Campaign Clusters | **4** |
| Highest Severity | **HIGH** |

**Active Campaigns:**

| Campaign | Severity | Sessions | IPs | TTPs |
|---|---|---|---|---|
| **mdrfckr SSH Key Injection** | 🔴 HIGH | 1 | 1 | `T1021.004, T1078, T1082, T1592` |
| **mdrfckr SSH Key Injection** | 🔴 HIGH | 1 | 1 | `T1021.004, T1078, T1082, T1592` |
| **Mirai/IoT Botnet** | 🔴 HIGH | 1 | 1 | `T1082, T1592, T1105, T1059.004` |
| **mdrfckr SSH Key Injection** | 🔴 HIGH | 9 | 6 | `T1021.004, T1078, T1070, T1140` |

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
cat /proc/loadavg
```
```
uptime
```
```
cat /proc/uptime
```
Source IPs: `38.76.162.149`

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
Source IPs: `117.211.76.94`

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
cat /proc/mounts; /bin/busybox OJCWZ
```
Source IPs: `200.53.26.246`

---

## 🌐 ASN Cluster Intelligence

| Metric | Value |
|---|---|
| Total IPs Analysed | **149** |
| Unique ASNs | **70** |
| High-Risk ASNs | **49** |
| Anon Infrastructure ASNs | **0** |

**Top Attack ASNs:**

| ASN | Provider | IPs | Risk |
|---|---|---|---|
| `AS0` |  | 34 | HIGH |
| `AS213412` | ONYPHE SAS | 11 | LOW |
| `AS15169` | Google LLC | 7 | HIGH |
| `AS398324` | Censys, Inc. | 6 | HIGH |
| `AS396982` | Google LLC | 5 | LOW |
| `AS25369` | Hydra Communications Ltd | 5 | HIGH |
| `AS4766` | Korea Telecom | 4 | HIGH |
| `AS14061` | DigitalOcean, LLC | 4 | HIGH |

---

---

## 🚨 Priority Cases — Immediate Attention (69)

> Cases with auth success, command execution, or file downloads.
> Each requires individual review. Never grouped.

### 🔴 HIGH · IR-576a902143c6

| Field | Detail |
|---|---|
| **Source IP** | `2.57.122[.]165` |
| **First Seen** | 2026-12-04 00:00 |
| **Last Seen** | 2026-12-04 00:00 |
| **Session Duration** | 1s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `/bin/./uname -s -v -n -r -m` |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-04 00:00:07` | `cowrie.session.connect` |
| `2026-12-04 00:00:07` | `cowrie.client.version` |
| `2026-12-04 00:00:07` | `cowrie.client.kex` |
| `2026-12-04 00:00:07` | `cowrie.login.success` |
| `2026-12-04 00:00:08` | `cowrie.session.params` |
| `2026-12-04 00:00:08` | `cowrie.command.input` |
| `2026-12-04 00:00:08` | `cowrie.log.closed` |
| `2026-12-04 00:00:08` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `2.57.122[.]165` to AbuseIPDB if not already reported
- [ ] Block `2.57.122[.]165` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-55172ec07b1f

| Field | Detail |
|---|---|
| **Source IP** | `103.248.120[.]6` |
| **First Seen** | 2026-12-04 00:20 |
| **Last Seen** | 2026-12-04 00:20 |
| **Session Duration** | 15s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `cd ~; chattr -ia .ssh; lockr -ia .ssh, cd ~ && rm -rf .ssh && mkdir .ssh && echo "ssh-rsa AAAAB3NzaC1yc2EAAAABJQAAAQEArDp4cun2lhr4KUhBGE7VvAcwdli2a8dbnrTOrbMz1+5O73fcBOx8NVbUT0bUanUV9tJ2/9p7+vD0EpZ3Tz/+0kX34uAx1RV/75GVOmNx+9EuWOnvNoaJe0QXxziIg9eLBHpgLMuakb5+BgTFB+rKJAw9u9FSTDengvS8hX1kNFS4Mjux0hJOK8rvcEmPecjdySYMb66nylAKGwCEE6WEQHmd1mUPgHwGQ0hWCwsQk13yCGPK5w6hYp5zYkFnvlC8hGmd4Ww+u97k6pfTGTUbJk14ujvcD9iUKQTTWYYjIIu5PmUux5bsZ0R4WFwdIe6+i6rBLAsPKgAySVKPRK+oRw== mdrfckr">>.ssh/authorized_keys && chmod -R go= ~/.ssh && cd ~` |
| **Download Attempts** | a8460f446be540410004b1a8db4083773fa46f7fe76fa84219c93daa1669f8f2 |
| **TTPs (MITRE)** | T1021.004 · T1078 · T1105 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-04 00:20:21` | `cowrie.session.connect` |
| `2026-12-04 00:20:21` | `cowrie.client.version` |
| `2026-12-04 00:20:21` | `cowrie.client.kex` |
| `2026-12-04 00:20:22` | `cowrie.login.success` |
| `2026-12-04 00:20:23` | `cowrie.session.params` |
| `2026-12-04 00:20:23` | `cowrie.command.input` |
| `2026-12-04 00:20:23` | `cowrie.command.failed` |
| `2026-12-04 00:20:23` | `cowrie.log.closed` |
| `2026-12-04 00:20:24` | `cowrie.session.params` |
| `2026-12-04 00:20:24` | `cowrie.command.input` |
| `2026-12-04 00:20:25` | `cowrie.session.file_download` |
| `2026-12-04 00:20:25` | `cowrie.log.closed` |
| `2026-12-04 00:20:36` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `103.248.120[.]6` to AbuseIPDB if not already reported
- [ ] Block `103.248.120[.]6` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Submit download hash(es) to VirusTotal
- [ ] Run Tool 31 malware analyzer on captured payload(s)
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-a212c89ce322

| Field | Detail |
|---|---|
| **Source IP** | `103.248.120[.]6` |
| **First Seen** | 2026-12-04 00:20 |
| **Last Seen** | 2026-12-04 00:20 |
| **Session Duration** | 1s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-04 00:20:32` | `cowrie.session.connect` |
| `2026-12-04 00:20:32` | `cowrie.client.version` |
| `2026-12-04 00:20:32` | `cowrie.client.kex` |
| `2026-12-04 00:20:33` | `cowrie.login.success` |
| `2026-12-04 00:20:33` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `103.248.120[.]6` to AbuseIPDB if not already reported
- [ ] Block `103.248.120[.]6` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-41c345fae4fe

| Field | Detail |
|---|---|
| **Source IP** | `176.53.159[.]196` |
| **First Seen** | 2026-12-04 00:24 |
| **Last Seen** | 2026-12-04 00:24 |
| **Session Duration** | 0s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TCP Tunnel** | ⚠️ `cowrie.direct-tcpip` — port forwarding / proxy attempt |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-04 00:24:07` | `cowrie.session.connect` |
| `2026-12-04 00:24:07` | `cowrie.client.version` |
| `2026-12-04 00:24:08` | `cowrie.client.kex` |
| `2026-12-04 00:24:08` | `cowrie.login.success` |
| `2026-12-04 00:24:08` | `cowrie.direct-tcpip.request` |
| `2026-12-04 00:24:08` | `cowrie.direct-tcpip.data` |
| `2026-12-04 00:24:08` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `176.53.159[.]196` to AbuseIPDB if not already reported
- [ ] Block `176.53.159[.]196` at perimeter firewall / security group
- [ ] Investigate TCP tunnel target — port forwarding via honeypot
- [ ] Confirm tunnel target is not internal infrastructure
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-7632c04e86d3

| Field | Detail |
|---|---|
| **Source IP** | `77.90.185[.]29` |
| **First Seen** | 2026-12-04 00:52 |
| **Last Seen** | 2026-12-04 00:52 |
| **Session Duration** | 0s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TCP Tunnel** | ⚠️ `cowrie.direct-tcpip` — port forwarding / proxy attempt |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-04 00:52:05` | `cowrie.session.connect` |
| `2026-12-04 00:52:05` | `cowrie.client.version` |
| `2026-12-04 00:52:05` | `cowrie.client.kex` |
| `2026-12-04 00:52:06` | `cowrie.login.success` |
| `2026-12-04 00:52:06` | `cowrie.direct-tcpip.request` |
| `2026-12-04 00:52:06` | `cowrie.direct-tcpip.ja4` |
| `2026-12-04 00:52:06` | `cowrie.direct-tcpip.data` |
| `2026-12-04 00:52:06` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `77.90.185[.]29` to AbuseIPDB if not already reported
- [ ] Block `77.90.185[.]29` at perimeter firewall / security group
- [ ] Investigate TCP tunnel target — port forwarding via honeypot
- [ ] Confirm tunnel target is not internal infrastructure
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-2222eac6d9a0

| Field | Detail |
|---|---|
| **Source IP** | `138.226.239[.]233` |
| **First Seen** | 2026-12-04 00:53 |
| **Last Seen** | 2026-12-04 00:53 |
| **Session Duration** | 0s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TCP Tunnel** | ⚠️ `cowrie.direct-tcpip` — port forwarding / proxy attempt |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-04 00:53:44` | `cowrie.session.connect` |
| `2026-12-04 00:53:44` | `cowrie.client.version` |
| `2026-12-04 00:53:44` | `cowrie.client.kex` |
| `2026-12-04 00:53:45` | `cowrie.login.success` |
| `2026-12-04 00:53:45` | `cowrie.direct-tcpip.request` |
| `2026-12-04 00:53:45` | `cowrie.direct-tcpip.ja4` |
| `2026-12-04 00:53:45` | `cowrie.direct-tcpip.data` |
| `2026-12-04 00:53:45` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `138.226.239[.]233` to AbuseIPDB if not already reported
- [ ] Block `138.226.239[.]233` at perimeter firewall / security group
- [ ] Investigate TCP tunnel target — port forwarding via honeypot
- [ ] Confirm tunnel target is not internal infrastructure
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-129a8c38a3ac

| Field | Detail |
|---|---|
| **Source IP** | `138.226.239[.]234` |
| **First Seen** | 2026-12-04 00:54 |
| **Last Seen** | 2026-12-04 00:54 |
| **Session Duration** | 0s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TCP Tunnel** | ⚠️ `cowrie.direct-tcpip` — port forwarding / proxy attempt |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-04 00:54:05` | `cowrie.session.connect` |
| `2026-12-04 00:54:05` | `cowrie.client.version` |
| `2026-12-04 00:54:05` | `cowrie.client.kex` |
| `2026-12-04 00:54:05` | `cowrie.login.success` |
| `2026-12-04 00:54:05` | `cowrie.direct-tcpip.request` |
| `2026-12-04 00:54:05` | `cowrie.direct-tcpip.ja4` |
| `2026-12-04 00:54:05` | `cowrie.direct-tcpip.data` |
| `2026-12-04 00:54:06` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `138.226.239[.]234` to AbuseIPDB if not already reported
- [ ] Block `138.226.239[.]234` at perimeter firewall / security group
- [ ] Investigate TCP tunnel target — port forwarding via honeypot
- [ ] Confirm tunnel target is not internal infrastructure
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-d127a8d9427e

| Field | Detail |
|---|---|
| **Source IP** | `195.178.110[.]78` |
| **First Seen** | 2026-12-04 02:27 |
| **Last Seen** | 2026-12-04 02:27 |
| **Session Duration** | 1s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-04 02:27:43` | `cowrie.session.connect` |
| `2026-12-04 02:27:43` | `cowrie.login.success` |
| `2026-12-04 02:27:44` | `cowrie.session.params` |
| `2026-12-04 02:27:44` | `cowrie.log.closed` |
| `2026-12-04 02:27:44` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `195.178.110[.]78` to AbuseIPDB if not already reported
- [ ] Block `195.178.110[.]78` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-b9ab3e6441d5

| Field | Detail |
|---|---|
| **Source IP** | `176.53.159[.]196` |
| **First Seen** | 2026-12-04 02:45 |
| **Last Seen** | 2026-12-04 02:45 |
| **Session Duration** | 0s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TCP Tunnel** | ⚠️ `cowrie.direct-tcpip` — port forwarding / proxy attempt |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-04 02:45:35` | `cowrie.session.connect` |
| `2026-12-04 02:45:35` | `cowrie.client.version` |
| `2026-12-04 02:45:35` | `cowrie.client.kex` |
| `2026-12-04 02:45:36` | `cowrie.login.success` |
| `2026-12-04 02:45:36` | `cowrie.direct-tcpip.request` |
| `2026-12-04 02:45:36` | `cowrie.direct-tcpip.data` |
| `2026-12-04 02:45:36` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `176.53.159[.]196` to AbuseIPDB if not already reported
- [ ] Block `176.53.159[.]196` at perimeter firewall / security group
- [ ] Investigate TCP tunnel target — port forwarding via honeypot
- [ ] Confirm tunnel target is not internal infrastructure
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-d3de2f447c21

| Field | Detail |
|---|---|
| **Source IP** | `35.210.55[.]156` |
| **First Seen** | 2026-12-04 02:53 |
| **Last Seen** | 2026-12-04 02:53 |
| **Session Duration** | 2s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-04 02:53:35` | `cowrie.session.connect` |
| `2026-12-04 02:53:35` | `cowrie.client.version` |
| `2026-12-04 02:53:35` | `cowrie.client.kex` |
| `2026-12-04 02:53:38` | `cowrie.login.success` |
| `2026-12-04 02:53:38` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `35.210.55[.]156` to AbuseIPDB if not already reported
- [ ] Block `35.210.55[.]156` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-614c122c89d5

| Field | Detail |
|---|---|
| **Source IP** | `138.226.239[.]233` |
| **First Seen** | 2026-12-04 02:56 |
| **Last Seen** | 2026-12-04 02:56 |
| **Session Duration** | 0s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TCP Tunnel** | ⚠️ `cowrie.direct-tcpip` — port forwarding / proxy attempt |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-04 02:56:40` | `cowrie.session.connect` |
| `2026-12-04 02:56:40` | `cowrie.client.version` |
| `2026-12-04 02:56:40` | `cowrie.client.kex` |
| `2026-12-04 02:56:40` | `cowrie.login.success` |
| `2026-12-04 02:56:40` | `cowrie.direct-tcpip.request` |
| `2026-12-04 02:56:40` | `cowrie.direct-tcpip.ja4` |
| `2026-12-04 02:56:40` | `cowrie.direct-tcpip.data` |
| `2026-12-04 02:56:40` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `138.226.239[.]233` to AbuseIPDB if not already reported
- [ ] Block `138.226.239[.]233` at perimeter firewall / security group
- [ ] Investigate TCP tunnel target — port forwarding via honeypot
- [ ] Confirm tunnel target is not internal infrastructure
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-9a6348742a9a

| Field | Detail |
|---|---|
| **Source IP** | `77.90.185[.]29` |
| **First Seen** | 2026-12-04 02:58 |
| **Last Seen** | 2026-12-04 02:58 |
| **Session Duration** | 0s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TCP Tunnel** | ⚠️ `cowrie.direct-tcpip` — port forwarding / proxy attempt |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-04 02:58:27` | `cowrie.session.connect` |
| `2026-12-04 02:58:27` | `cowrie.client.version` |
| `2026-12-04 02:58:27` | `cowrie.client.kex` |
| `2026-12-04 02:58:27` | `cowrie.login.success` |
| `2026-12-04 02:58:27` | `cowrie.direct-tcpip.request` |
| `2026-12-04 02:58:27` | `cowrie.direct-tcpip.ja4` |
| `2026-12-04 02:58:27` | `cowrie.direct-tcpip.data` |
| `2026-12-04 02:58:27` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `77.90.185[.]29` to AbuseIPDB if not already reported
- [ ] Block `77.90.185[.]29` at perimeter firewall / security group
- [ ] Investigate TCP tunnel target — port forwarding via honeypot
- [ ] Confirm tunnel target is not internal infrastructure
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-0cc6a52fe48a

| Field | Detail |
|---|---|
| **Source IP** | `80.94.95[.]118` |
| **First Seen** | 2026-12-04 02:58 |
| **Last Seen** | 2026-12-04 02:58 |
| **Session Duration** | 0s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TCP Tunnel** | ⚠️ `cowrie.direct-tcpip` — port forwarding / proxy attempt |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-04 02:58:36` | `cowrie.session.connect` |
| `2026-12-04 02:58:36` | `cowrie.client.version` |
| `2026-12-04 02:58:36` | `cowrie.client.kex` |
| `2026-12-04 02:58:37` | `cowrie.login.success` |
| `2026-12-04 02:58:37` | `cowrie.direct-tcpip.request` |
| `2026-12-04 02:58:37` | `cowrie.direct-tcpip.ja4` |
| `2026-12-04 02:58:37` | `cowrie.direct-tcpip.data` |
| `2026-12-04 02:58:37` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `80.94.95[.]118` to AbuseIPDB if not already reported
- [ ] Block `80.94.95[.]118` at perimeter firewall / security group
- [ ] Investigate TCP tunnel target — port forwarding via honeypot
- [ ] Confirm tunnel target is not internal infrastructure
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-9aca0d87be80

| Field | Detail |
|---|---|
| **Source IP** | `78.128.112[.]74` |
| **First Seen** | 2026-12-04 03:39 |
| **Last Seen** | 2026-12-04 03:39 |
| **Session Duration** | 2s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `echo 'SSH check'` |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-04 03:39:18` | `cowrie.session.connect` |
| `2026-12-04 03:39:18` | `cowrie.client.version` |
| `2026-12-04 03:39:18` | `cowrie.client.kex` |
| `2026-12-04 03:39:20` | `cowrie.login.success` |
| `2026-12-04 03:39:20` | `cowrie.session.params` |
| `2026-12-04 03:39:20` | `cowrie.command.input` |
| `2026-12-04 03:39:21` | `cowrie.log.closed` |
| `2026-12-04 03:39:21` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `78.128.112[.]74` to AbuseIPDB if not already reported
- [ ] Block `78.128.112[.]74` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-4b681ea34edf

| Field | Detail |
|---|---|
| **Source IP** | `122.15.129[.]26` |
| **First Seen** | 2026-12-04 03:44 |
| **Last Seen** | 2026-12-04 03:44 |
| **Session Duration** | 17s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `cd ~; chattr -ia .ssh; lockr -ia .ssh, cd ~ && rm -rf .ssh && mkdir .ssh && echo "ssh-rsa AAAAB3NzaC1yc2EAAAABJQAAAQEArDp4cun2lhr4KUhBGE7VvAcwdli2a8dbnrTOrbMz1+5O73fcBOx8NVbUT0bUanUV9tJ2/9p7+vD0EpZ3Tz/+0kX34uAx1RV/75GVOmNx+9EuWOnvNoaJe0QXxziIg9eLBHpgLMuakb5+BgTFB+rKJAw9u9FSTDengvS8hX1kNFS4Mjux0hJOK8rvcEmPecjdySYMb66nylAKGwCEE6WEQHmd1mUPgHwGQ0hWCwsQk13yCGPK5w6hYp5zYkFnvlC8hGmd4Ww+u97k6pfTGTUbJk14ujvcD9iUKQTTWYYjIIu5PmUux5bsZ0R4WFwdIe6+i6rBLAsPKgAySVKPRK+oRw== mdrfckr">>.ssh/authorized_keys && chmod -R go= ~/.ssh && cd ~` |
| **Download Attempts** | a8460f446be540410004b1a8db4083773fa46f7fe76fa84219c93daa1669f8f2 |
| **TTPs (MITRE)** | T1021.004 · T1078 · T1105 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-04 03:44:13` | `cowrie.session.connect` |
| `2026-12-04 03:44:13` | `cowrie.client.version` |
| `2026-12-04 03:44:13` | `cowrie.client.kex` |
| `2026-12-04 03:44:14` | `cowrie.login.success` |
| `2026-12-04 03:44:15` | `cowrie.session.params` |
| `2026-12-04 03:44:15` | `cowrie.command.input` |
| `2026-12-04 03:44:15` | `cowrie.command.failed` |
| `2026-12-04 03:44:15` | `cowrie.log.closed` |
| `2026-12-04 03:44:17` | `cowrie.session.params` |
| `2026-12-04 03:44:17` | `cowrie.command.input` |
| `2026-12-04 03:44:27` | `cowrie.session.file_download` |
| `2026-12-04 03:44:27` | `cowrie.log.closed` |
| `2026-12-04 03:44:30` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `122.15.129[.]26` to AbuseIPDB if not already reported
- [ ] Block `122.15.129[.]26` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Submit download hash(es) to VirusTotal
- [ ] Run Tool 31 malware analyzer on captured payload(s)
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-5ffe80dc77ca

| Field | Detail |
|---|---|
| **Source IP** | `122.15.129[.]26` |
| **First Seen** | 2026-12-04 03:44 |
| **Last Seen** | 2026-12-04 03:44 |
| **Session Duration** | 1s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-04 03:44:27` | `cowrie.session.connect` |
| `2026-12-04 03:44:27` | `cowrie.client.version` |
| `2026-12-04 03:44:28` | `cowrie.client.kex` |
| `2026-12-04 03:44:29` | `cowrie.login.success` |
| `2026-12-04 03:44:29` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `122.15.129[.]26` to AbuseIPDB if not already reported
- [ ] Block `122.15.129[.]26` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-4fdff2bac5d1

| Field | Detail |
|---|---|
| **Source IP** | `195.178.110[.]78` |
| **First Seen** | 2026-12-04 04:01 |
| **Last Seen** | 2026-12-04 04:01 |
| **Session Duration** | 0s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-04 04:01:54` | `cowrie.session.connect` |
| `2026-12-04 04:01:54` | `cowrie.login.success` |
| `2026-12-04 04:01:55` | `cowrie.session.params` |
| `2026-12-04 04:01:55` | `cowrie.log.closed` |
| `2026-12-04 04:01:55` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `195.178.110[.]78` to AbuseIPDB if not already reported
- [ ] Block `195.178.110[.]78` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-d7b89b517ef4

| Field | Detail |
|---|---|
| **Source IP** | `27.128.240[.]75` |
| **First Seen** | 2026-12-04 04:13 |
| **Last Seen** | 2026-12-04 04:14 |
| **Session Duration** | 52s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-04 04:13:21` | `cowrie.session.connect` |
| `2026-12-04 04:13:21` | `cowrie.client.version` |
| `2026-12-04 04:13:21` | `cowrie.client.kex` |
| `2026-12-04 04:13:23` | `cowrie.login.success` |
| `2026-12-04 04:14:13` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `27.128.240[.]75` to AbuseIPDB if not already reported
- [ ] Block `27.128.240[.]75` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-f3f5ec9a89e6

| Field | Detail |
|---|---|
| **Source IP** | `35.210.238[.]150` |
| **First Seen** | 2026-12-04 04:29 |
| **Last Seen** | 2026-12-04 04:29 |
| **Session Duration** | 2s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-04 04:29:30` | `cowrie.session.connect` |
| `2026-12-04 04:29:30` | `cowrie.client.version` |
| `2026-12-04 04:29:30` | `cowrie.client.kex` |
| `2026-12-04 04:29:32` | `cowrie.login.success` |
| `2026-12-04 04:29:32` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `35.210.238[.]150` to AbuseIPDB if not already reported
- [ ] Block `35.210.238[.]150` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-2efd9078b706

| Field | Detail |
|---|---|
| **Source IP** | `35.210.166[.]45` |
| **First Seen** | 2026-12-04 04:44 |
| **Last Seen** | 2026-12-04 04:44 |
| **Session Duration** | 0s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `User-Agent: Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/127.0.0[.]0 Safari/537.36, Accept-Encoding: gzip, Connection: close` |
| **TTPs (MITRE)** | T1078 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-04 04:44:41` | `cowrie.session.connect` |
| `2026-12-04 04:44:41` | `cowrie.login.success` |
| `2026-12-04 04:44:42` | `cowrie.session.params` |
| `2026-12-04 04:44:42` | `cowrie.command.input` |
| `2026-12-04 04:44:42` | `cowrie.command.input` |
| `2026-12-04 04:44:42` | `cowrie.command.failed` |
| `2026-12-04 04:44:42` | `cowrie.command.input` |
| `2026-12-04 04:44:42` | `cowrie.command.failed` |
| `2026-12-04 04:44:42` | `cowrie.command.input` |
| `2026-12-04 04:44:42` | `cowrie.log.closed` |
| `2026-12-04 04:44:42` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `35.210.166[.]45` to AbuseIPDB if not already reported
- [ ] Block `35.210.166[.]45` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-5d244fe16fe4

| Field | Detail |
|---|---|
| **Source IP** | `217.154.228[.]0` |
| **First Seen** | 2026-12-04 04:53 |
| **Last Seen** | 2026-12-04 04:53 |
| **Session Duration** | 4s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `cd ~; chattr -ia .ssh; lockr -ia .ssh, cd ~ && rm -rf .ssh && mkdir .ssh && echo "ssh-rsa AAAAB3NzaC1yc2EAAAABJQAAAQEArDp4cun2lhr4KUhBGE7VvAcwdli2a8dbnrTOrbMz1+5O73fcBOx8NVbUT0bUanUV9tJ2/9p7+vD0EpZ3Tz/+0kX34uAx1RV/75GVOmNx+9EuWOnvNoaJe0QXxziIg9eLBHpgLMuakb5+BgTFB+rKJAw9u9FSTDengvS8hX1kNFS4Mjux0hJOK8rvcEmPecjdySYMb66nylAKGwCEE6WEQHmd1mUPgHwGQ0hWCwsQk13yCGPK5w6hYp5zYkFnvlC8hGmd4Ww+u97k6pfTGTUbJk14ujvcD9iUKQTTWYYjIIu5PmUux5bsZ0R4WFwdIe6+i6rBLAsPKgAySVKPRK+oRw== mdrfckr">>.ssh/authorized_keys && chmod -R go= ~/.ssh && cd ~` |
| **Download Attempts** | a8460f446be540410004b1a8db4083773fa46f7fe76fa84219c93daa1669f8f2 |
| **TTPs (MITRE)** | T1021.004 · T1078 · T1105 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-04 04:53:30` | `cowrie.session.connect` |
| `2026-12-04 04:53:30` | `cowrie.client.version` |
| `2026-12-04 04:53:30` | `cowrie.client.kex` |
| `2026-12-04 04:53:31` | `cowrie.login.success` |
| `2026-12-04 04:53:31` | `cowrie.session.params` |
| `2026-12-04 04:53:31` | `cowrie.command.input` |
| `2026-12-04 04:53:31` | `cowrie.command.failed` |
| `2026-12-04 04:53:31` | `cowrie.log.closed` |
| `2026-12-04 04:53:32` | `cowrie.session.params` |
| `2026-12-04 04:53:32` | `cowrie.command.input` |
| `2026-12-04 04:53:32` | `cowrie.session.file_download` |
| `2026-12-04 04:53:32` | `cowrie.log.closed` |
| `2026-12-04 04:53:35` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `217.154.228[.]0` to AbuseIPDB if not already reported
- [ ] Block `217.154.228[.]0` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Submit download hash(es) to VirusTotal
- [ ] Run Tool 31 malware analyzer on captured payload(s)
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-f49f8560fbf8

| Field | Detail |
|---|---|
| **Source IP** | `217.154.228[.]0` |
| **First Seen** | 2026-12-04 04:53 |
| **Last Seen** | 2026-12-04 04:53 |
| **Session Duration** | 0s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-04 04:53:33` | `cowrie.session.connect` |
| `2026-12-04 04:53:33` | `cowrie.client.version` |
| `2026-12-04 04:53:33` | `cowrie.client.kex` |
| `2026-12-04 04:53:34` | `cowrie.login.success` |
| `2026-12-04 04:53:34` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `217.154.228[.]0` to AbuseIPDB if not already reported
- [ ] Block `217.154.228[.]0` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-d13b7c7893c1

| Field | Detail |
|---|---|
| **Source IP** | `35.210.230[.]229` |
| **First Seen** | 2026-12-04 04:55 |
| **Last Seen** | 2026-12-04 04:55 |
| **Session Duration** | 0s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `User-Agent: Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/127.0.0[.]0 Safari/537.36, Accept-Encoding: gzip, Connection: close` |
| **TTPs (MITRE)** | T1078 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-04 04:55:27` | `cowrie.session.connect` |
| `2026-12-04 04:55:27` | `cowrie.login.success` |
| `2026-12-04 04:55:27` | `cowrie.session.params` |
| `2026-12-04 04:55:27` | `cowrie.command.input` |
| `2026-12-04 04:55:27` | `cowrie.command.input` |
| `2026-12-04 04:55:27` | `cowrie.command.failed` |
| `2026-12-04 04:55:27` | `cowrie.command.input` |
| `2026-12-04 04:55:27` | `cowrie.command.failed` |
| `2026-12-04 04:55:27` | `cowrie.command.input` |
| `2026-12-04 04:55:28` | `cowrie.log.closed` |
| `2026-12-04 04:55:28` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `35.210.230[.]229` to AbuseIPDB if not already reported
- [ ] Block `35.210.230[.]229` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-6f6aa758ce3e

| Field | Detail |
|---|---|
| **Source IP** | `176.53.159[.]196` |
| **First Seen** | 2026-12-04 05:00 |
| **Last Seen** | 2026-12-04 05:00 |
| **Session Duration** | 0s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TCP Tunnel** | ⚠️ `cowrie.direct-tcpip` — port forwarding / proxy attempt |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-04 05:00:06` | `cowrie.session.connect` |
| `2026-12-04 05:00:06` | `cowrie.client.version` |
| `2026-12-04 05:00:06` | `cowrie.client.kex` |
| `2026-12-04 05:00:07` | `cowrie.login.success` |
| `2026-12-04 05:00:07` | `cowrie.direct-tcpip.request` |
| `2026-12-04 05:00:07` | `cowrie.direct-tcpip.data` |
| `2026-12-04 05:00:07` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `176.53.159[.]196` to AbuseIPDB if not already reported
- [ ] Block `176.53.159[.]196` at perimeter firewall / security group
- [ ] Investigate TCP tunnel target — port forwarding via honeypot
- [ ] Confirm tunnel target is not internal infrastructure
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-0306bf7d33c0

| Field | Detail |
|---|---|
| **Source IP** | `80.94.95[.]118` |
| **First Seen** | 2026-12-04 05:02 |
| **Last Seen** | 2026-12-04 05:02 |
| **Session Duration** | 0s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TCP Tunnel** | ⚠️ `cowrie.direct-tcpip` — port forwarding / proxy attempt |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-04 05:02:21` | `cowrie.session.connect` |
| `2026-12-04 05:02:21` | `cowrie.client.version` |
| `2026-12-04 05:02:21` | `cowrie.client.kex` |
| `2026-12-04 05:02:22` | `cowrie.login.success` |
| `2026-12-04 05:02:22` | `cowrie.direct-tcpip.request` |
| `2026-12-04 05:02:22` | `cowrie.direct-tcpip.ja4` |
| `2026-12-04 05:02:22` | `cowrie.direct-tcpip.data` |
| `2026-12-04 05:02:22` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `80.94.95[.]118` to AbuseIPDB if not already reported
- [ ] Block `80.94.95[.]118` at perimeter firewall / security group
- [ ] Investigate TCP tunnel target — port forwarding via honeypot
- [ ] Confirm tunnel target is not internal infrastructure
- [ ] Escalate to Tier 2 if pattern repeats next shift

### Additional priority cases (44) — compact view

| Case | Severity | Source IP | First Seen | Auth | Cmds | DL | TTPs |
|---|---|---|---|---|---|---|---|
| IR-f1e3c781492b | HIGH | `77.90.185[.]29` | 2026-12-04 05:03 | Y | 0 | 0 | `T1078 · T1592` |
| IR-06d053af5302 | HIGH | `35.210.102[.]188` | 2026-12-04 05:18 | Y | 3 | 0 | `T1078` |
| IR-fa01535fccb5 | HIGH | `45.198.224[.]192` | 2026-12-04 05:21 | Y | 2 | 0 | `T1078` |
| IR-91c088bf0440 | HIGH | `195.178.110[.]78` | 2026-12-04 06:06 | Y | 0 | 0 | `T1078` |
| IR-b581fa81c8c2 | HIGH | `47.251.27[.]136` | 2026-12-04 06:30 | Y | 2 | 0 | `T1078 · T1105` |
| IR-1cddc203a27d | HIGH | `92.118.39[.]64` | 2026-12-04 06:42 | Y | 0 | 0 | `T1078 · T1592` |
| IR-43f0fbed81ad | HIGH | `176.53.159[.]196` | 2026-12-04 06:48 | Y | 0 | 0 | `T1078 · T1592` |
| IR-822aed65e9f7 | HIGH | `193.47.62[.]148` | 2026-12-04 06:51 | Y | 1 | 0 | `T1078 · T1592` |
| IR-ee81826a4201 | HIGH | `172.252.13[.]101` | 2026-12-04 06:56 | Y | 2 | 1 | `T1021.004 · T1078 · T1105` |
| IR-731f5a507894 | HIGH | `172.252.13[.]101` | 2026-12-04 06:56 | Y | 0 | 0 | `T1078 · T1592` |
| IR-2aff6b9cf0f2 | HIGH | `138.226.239[.]233` | 2026-12-04 07:06 | Y | 0 | 0 | `T1078 · T1592` |
| IR-5628a884cb3f | HIGH | `138.226.239[.]234` | 2026-12-04 07:06 | Y | 0 | 0 | `T1078 · T1592` |
| IR-043dd3680c28 | HIGH | `80.94.95[.]118` | 2026-12-04 07:07 | Y | 0 | 0 | `T1078 · T1592` |
| IR-330ae0c71021 | HIGH | `77.90.185[.]29` | 2026-12-04 07:08 | Y | 0 | 0 | `T1078 · T1592` |
| IR-626d8c0deddd | HIGH | `138.124.116[.]194` | 2026-12-04 07:21 | Y | 0 | 0 | `T1078` |
| IR-c4c34060729b | HIGH | `192.255.209[.]14` | 2026-12-04 07:24 | Y | 0 | 0 | `T1078 · T1592` |
| IR-4a2e267d61e0 | HIGH | `150.241.96[.]65` | 2026-12-04 07:26 | Y | 0 | 0 | `T1078` |
| IR-c2ac6e764825 | HIGH | `168.144.58[.]83` | 2026-12-04 07:31 | Y | 1 | 0 | `T1078 · T1592` |
| IR-ed0bd32f4d3c | HIGH | `78.128.112[.]74` | 2026-12-04 07:51 | Y | 1 | 0 | `T1078 · T1592` |
| IR-7010f8c8e114 | HIGH | `221.120.248[.]107` | 2026-12-04 07:59 | Y | 0 | 0 | `T1078 · T1592` |
| IR-825f48cf7901 | HIGH | `193.47.62[.]148` | 2026-12-04 08:01 | Y | 1 | 0 | `T1078 · T1592` |
| IR-33bd81a484e1 | HIGH | `168.144.58[.]83` | 2026-12-04 08:02 | Y | 1 | 0 | `T1078 · T1592` |
| IR-d93f0b3f1e23 | HIGH | `175.203.23[.]245` | 2026-12-04 08:07 | Y | 0 | 0 | `T1078 · T1105 · T1592` |
| IR-10ebbe5b414d | HIGH | `118.193.45[.]134` | 2026-12-04 08:20 | Y | 2 | 1 | `T1021.004 · T1078 · T1105` |
| IR-dd924d66cfb1 | HIGH | `118.193.45[.]134` | 2026-12-04 08:20 | Y | 0 | 0 | `T1078 · T1592` |
| IR-3166775348e6 | HIGH | `38.76.162[.]149` | 2026-12-04 08:36 | Y | 16 | 1 | `T1021.004 · T1078 · T1083` |
| IR-0a2fe2902d7d | HIGH | `195.178.110[.]78` | 2026-12-04 08:39 | Y | 0 | 0 | `T1078` |
| IR-39ffd2bc9e74 | HIGH | `102.88.137[.]80` | 2026-12-04 08:46 | Y | 2 | 1 | `T1021.004 · T1078 · T1105` |
| IR-806ed72c90f0 | HIGH | `102.88.137[.]80` | 2026-12-04 08:46 | Y | 0 | 0 | `T1078 · T1592` |
| IR-ba0cf27120a4 | HIGH | `117.211.76[.]94` | 2026-12-04 09:06 | Y | 8 | 1 | `T1021.004 · T1078 · T1083` |
| IR-601d4b51a62a | HIGH | `117.211.76[.]94` | 2026-12-04 09:07 | Y | 0 | 0 | `T1078 · T1592` |
| IR-5b5d950e196a | HIGH | `176.53.159[.]196` | 2026-12-04 09:10 | Y | 0 | 0 | `T1078 · T1592` |
| IR-4ecfa4ecf9e8 | HIGH | `77.90.185[.]29` | 2026-12-04 09:11 | Y | 0 | 0 | `T1078 · T1592` |
| IR-df9a92330df7 | HIGH | `80.94.95[.]118` | 2026-12-04 09:12 | Y | 0 | 0 | `T1078 · T1592` |
| IR-1b54d2c7e769 | HIGH | `138.226.239[.]233` | 2026-12-04 09:13 | Y | 0 | 0 | `T1078 · T1592` |
| IR-8ac536cfb076 | HIGH | `138.226.239[.]234` | 2026-12-04 09:13 | Y | 0 | 0 | `T1078 · T1592` |
| IR-b18825799a94 | HIGH | `200.53.26[.]246` | 2026-12-04 09:46 | Y | 5 | 0 | `T1059.004 · T1078 · T1083` |
| IR-45cf95a6eb6e | HIGH | `193.47.62[.]148` | 2026-12-04 10:01 | Y | 1 | 0 | `T1078 · T1592` |
| IR-8f9cd92d88fa | HIGH | `176.53.159[.]196` | 2026-12-04 10:07 | Y | 0 | 0 | `T1078 · T1592` |
| IR-20df1ae49ec6 | HIGH | `201.249.89[.]102` | 2026-12-04 10:08 | Y | 1 | 0 | `T1078 · T1083 · T1592` |
| IR-34c8530f1cc4 | HIGH | `195.178.110[.]78` | 2026-12-04 10:37 | Y | 0 | 0 | `T1078` |
| IR-7c985d95ebd2 | HIGH | `77.239.124[.]150` | 2026-12-04 10:47 | Y | 1 | 0 | `T1078 · T1592` |
| IR-e5ef2294daa5 | HIGH | `47.184.58[.]103` | 2026-12-04 10:49 | Y | 1 | 0 | `T1078 · T1592` |
| IR-fbdb12e8d251 | HIGH | `77.239.124[.]150` | 2026-12-04 10:55 | Y | 0 | 0 | `T1078 · T1592` |

---

## 📡 Reconnaissance Activity — Grouped by Source IP

> Repeated connect/close sessions with no auth success, commands, or downloads.
> Grouped within a 120-minute window per IP to reduce noise.

| IP | Sessions | First Seen | Last Seen | Duration | Login Attempts | TTPs | Severity |
|---|---|---|---|---|---|---|---|
| `165.22.105[.]175` | **2** | 2026-12-04 09:30 | 2026-12-04 10:08 | 2m | 0 | `T1592` | 🟢 LOW |
| `176.122.109[.]166` | **2** | 2026-12-04 03:59 | 2026-12-04 04:00 | 0m | 0 | `T1592` | 🟢 LOW |
| `195.178.110[.]78` | **2** | 2026-12-04 02:27 | 2026-12-04 04:01 | 0m | 2 | `T1110.001` | 🟢 LOW |
| `195.178.110[.]78` | **2** | 2026-12-04 08:39 | 2026-12-04 10:37 | 0m | 2 | `T1110.001` | 🟢 LOW |
| `70.32.86[.]195` | **2** | 2026-12-04 00:02 | 2026-12-04 02:03 | 2m | 0 | `T1592` | 🟢 LOW |
| `70.32.86[.]195` | **2** | 2026-12-04 04:08 | 2026-12-04 06:02 | 2m | 0 | `T1592` | 🟢 LOW |
| `70.32.86[.]195` | **2** | 2026-12-04 08:17 | 2026-12-04 10:09 | 2m | 0 | `T1592` | 🟢 LOW |
| `107.150.47[.]42` | 1 | 2026-12-04 02:00 | 2026-12-04 02:00 | 0s | 0 | `T1592` | 🟢 LOW |
| `108.165.95[.]36` | 1 | 2026-12-04 01:01 | 2026-12-04 01:01 | 0s | 0 | `T1592` | 🟢 LOW |
| `108.216.102[.]172` | 1 | 2026-12-04 00:46 | 2026-12-04 00:46 | 0s | 0 | `T1592` | 🟢 LOW |
| `118.47.255[.]44` | 1 | 2026-12-04 07:16 | 2026-12-04 07:16 | 30s | 0 | `T1592` | 🟢 LOW |
| `121.155.6[.]214` | 1 | 2026-12-04 09:35 | 2026-12-04 09:35 | 23s | 0 | `T1592` | 🟢 LOW |
| `123.241.190[.]31` | 1 | 2026-12-04 02:09 | 2026-12-04 02:09 | 14s | 0 | `T1592` | 🟢 LOW |
| `137.184.169[.]96` | 1 | 2026-12-04 01:42 | 2026-12-04 01:43 | 50s | 0 | `T1592` | 🟢 LOW |
| `14.44.31[.]59` | 1 | 2026-12-04 02:33 | 2026-12-04 02:33 | 20s | 0 | `T1592` | 🟢 LOW |
| `151.243.11[.]108` | 1 | 2026-12-04 05:22 | 2026-12-04 05:22 | 3s | 0 | `T1592` | 🟢 LOW |
| `151.243.11[.]110` | 1 | 2026-12-04 05:22 | 2026-12-04 05:22 | 4s | 0 | `T1592` | 🟢 LOW |
| `166.62.41[.]96` | 1 | 2026-12-04 08:53 | 2026-12-04 08:54 | 48s | 0 | `T1592` | 🟢 LOW |
| `168.144.58[.]83` | 1 | 2026-12-04 07:53 | 2026-12-04 07:53 | 1s | 1 | `T1110.001 · T1592` | 🟢 LOW |
| `168.144.62[.]48` | 1 | 2026-12-04 07:08 | 2026-12-04 07:08 | 0s | 0 | `T1592` | 🟢 LOW |
| `170.0.127[.]68` | 1 | 2026-12-04 01:01 | 2026-12-04 01:01 | 12s | 0 | `T1592` | 🟢 LOW |
| `172.105.128[.]13` | 1 | 2026-12-04 07:09 | 2026-12-04 07:09 | 0s | 0 | `T1592` | 🟢 LOW |
| `18.116.101[.]220` | 1 | 2026-12-04 06:44 | 2026-12-04 06:44 | 9s | 0 | `T1592` | 🟢 LOW |
| `190.161.73[.]219` | 1 | 2026-12-04 03:03 | 2026-12-04 03:03 | 0s | 0 | `T1592` | 🟢 LOW |
| `191.101.96[.]235` | 1 | 2026-12-04 02:53 | 2026-12-04 02:54 | 15s | 0 | `T1592` | 🟢 LOW |
| `193.47.62[.]148` | 1 | 2026-12-04 06:49 | 2026-12-04 06:49 | 2s | 1 | `T1110.001 · T1592` | 🟢 LOW |
| `193.93.230[.]49` | 1 | 2026-12-04 00:51 | 2026-12-04 00:51 | 0s | 0 | `T1592` | 🟢 LOW |
| `195.178.110[.]78` | 1 | 2026-12-04 06:06 | 2026-12-04 06:06 | 1s | 1 | `T1110.001` | 🟢 LOW |
| `195.96.139[.]74` | 1 | 2026-12-04 09:32 | 2026-12-04 09:33 | 0s | 0 | `T1592` | 🟢 LOW |
| `20.112.236[.]17` | 1 | 2026-12-04 06:29 | 2026-12-04 06:29 | 9s | 0 | `T1592` | 🟢 LOW |
| `20.163.12[.]185` | 1 | 2026-12-04 05:24 | 2026-12-04 05:24 | 0s | 0 | `T1592` | 🟢 LOW |
| `20.65.171[.]51` | 1 | 2026-12-04 03:31 | 2026-12-04 03:31 | 10s | 0 | `T1592` | 🟢 LOW |
| `213.177.179[.]80` | 1 | 2026-12-04 09:38 | 2026-12-04 09:39 | 10s | 0 | `T1592` | 🟢 LOW |
| `217.154.228[.]0` | 1 | 2026-12-04 04:53 | 2026-12-04 04:53 | 0s | 0 | `T1592` | 🟢 LOW |
| `218.255.162[.]148` | 1 | 2026-12-04 06:03 | 2026-12-04 06:03 | 0s | 0 | `T1592` | 🟢 LOW |
| `220.93.200[.]5` | 1 | 2026-12-04 04:48 | 2026-12-04 04:49 | 24s | 0 | `T1592` | 🟢 LOW |
| `3.129.187[.]38` | 1 | 2026-12-04 04:26 | 2026-12-04 04:26 | 0s | 0 | `T1592` | 🟢 LOW |
| `3.130.168[.]2` | 1 | 2026-12-04 05:25 | 2026-12-04 05:25 | 0s | 0 | `T1592` | 🟢 LOW |
| `3.82.217[.]164` | 1 | 2026-12-04 01:22 | 2026-12-04 01:22 | 2s | 0 | `T1592` | 🟢 LOW |
| `31.134.107[.]227` | 1 | 2026-12-04 03:31 | 2026-12-04 03:32 | 13s | 0 | `T1592` | 🟢 LOW |
| `31.184.195[.]248` | 1 | 2026-12-04 05:41 | 2026-12-04 05:41 | 0s | 0 | `T1592` | 🟢 LOW |
| `35.206.177[.]162` | 1 | 2026-12-04 03:04 | 2026-12-04 03:04 | 0s | 0 | `T1592` | 🟢 LOW |
| `35.210.102[.]188` | 1 | 2026-12-04 05:17 | 2026-12-04 05:17 | 0s | 0 | `T1592` | 🟢 LOW |
| `35.210.166[.]45` | 1 | 2026-12-04 04:44 | 2026-12-04 04:44 | 0s | 0 | `T1592` | 🟢 LOW |
| `35.210.230[.]229` | 1 | 2026-12-04 04:55 | 2026-12-04 04:55 | 0s | 0 | `T1592` | 🟢 LOW |
| `35.210.238[.]150` | 1 | 2026-12-04 04:29 | 2026-12-04 04:29 | 3s | 0 | `T1592` | 🟢 LOW |
| `35.210.55[.]156` | 1 | 2026-12-04 02:53 | 2026-12-04 02:53 | 3s | 0 | `T1592` | 🟢 LOW |
| `35.210.98[.]104` | 1 | 2026-12-04 04:53 | 2026-12-04 04:53 | 0s | 0 | `T1592` | 🟢 LOW |
| `45.233.112[.]228` | 1 | 2026-12-04 00:14 | 2026-12-04 00:14 | 0s | 0 | `T1592` | 🟢 LOW |
| `45.79.181[.]94` | 1 | 2026-12-04 08:58 | 2026-12-04 08:58 | 0s | 0 | `T1592` | 🟢 LOW |
| `45.91.64[.]10` | 1 | 2026-12-04 06:46 | 2026-12-04 06:46 | 0s | 0 | `T1592` | 🟢 LOW |
| `46.8.60[.]76` | 1 | 2026-12-04 08:11 | 2026-12-04 08:11 | 12s | 0 | `T1592` | 🟢 LOW |
| `47.184.58[.]103` | 1 | 2026-12-04 10:49 | 2026-12-04 10:49 | 2s | 0 | `T1592` | 🟢 LOW |
| `47.251.27[.]136` | 1 | 2026-12-04 06:30 | 2026-12-04 06:30 | 0s | 0 | `T1592` | 🟢 LOW |
| `52.188.82[.]159` | 1 | 2026-12-04 10:17 | 2026-12-04 10:17 | 9s | 0 | `T1592` | 🟢 LOW |
| `62.60.130[.]148` | 1 | 2026-12-04 10:09 | 2026-12-04 10:09 | 0s | 0 | `T1592` | 🟢 LOW |
| `62.60.130[.]219` | 1 | 2026-12-04 01:06 | 2026-12-04 01:06 | 0s | 0 | `T1592` | 🟢 LOW |
| `64.62.197[.]207` | 1 | 2026-12-04 02:24 | 2026-12-04 02:24 | 4s | 0 | `T1592` | 🟢 LOW |
| `64.62.197[.]212` | 1 | 2026-12-04 04:01 | 2026-12-04 04:01 | 2s | 0 | `T1592` | 🟢 LOW |
| `64.62.197[.]48` | 1 | 2026-12-04 01:37 | 2026-12-04 01:38 | 2s | 0 | `T1592` | 🟢 LOW |
| `66.132.172[.]135` | 1 | 2026-12-04 06:33 | 2026-12-04 06:33 | 0s | 0 | `T1592` | 🟢 LOW |
| `66.132.172[.]194` | 1 | 2026-12-04 02:32 | 2026-12-04 02:32 | 14s | 0 | `T1592` | 🟢 LOW |
| `66.132.172[.]42` | 1 | 2026-12-04 09:31 | 2026-12-04 09:31 | 4s | 0 | `T1592` | 🟢 LOW |
| `66.132.186[.]163` | 1 | 2026-12-04 02:32 | 2026-12-04 02:32 | 15s | 0 | `T1592` | 🟢 LOW |
| `66.132.195[.]236` | 1 | 2026-12-04 02:31 | 2026-12-04 02:31 | 14s | 0 | `T1592` | 🟢 LOW |
| `66.132.195[.]78` | 1 | 2026-12-04 02:31 | 2026-12-04 02:31 | 1s | 0 | `T1592` | 🟢 LOW |
| `66.132.224[.]224` | 1 | 2026-12-04 06:33 | 2026-12-04 06:33 | 1s | 0 | `T1592` | 🟢 LOW |
| `71.6.146[.]186` | 1 | 2026-12-04 07:47 | 2026-12-04 07:47 | 0s | 0 | `T1592` | 🟢 LOW |
| `76.37.214[.]156` | 1 | 2026-12-04 02:13 | 2026-12-04 02:13 | 0s | 0 | `T1592` | 🟢 LOW |
| `77.239.124[.]130` | 1 | 2026-12-04 05:40 | 2026-12-04 05:40 | 0s | 0 | `T1592` | 🟢 LOW |
| `77.239.124[.]130` | 1 | 2026-12-04 09:51 | 2026-12-04 09:51 | 0s | 0 | `T1592` | 🟢 LOW |
| `77.239.124[.]150` | 1 | 2026-12-04 10:46 | 2026-12-04 10:47 | 8s | 0 | `T1592` | 🟢 LOW |
| `77.67.26[.]129` | 1 | 2026-12-04 03:19 | 2026-12-04 03:19 | 0s | 0 | `T1592` | 🟢 LOW |
| `77.90.185[.]14` | 1 | 2026-12-04 04:25 | 2026-12-04 04:25 | 0s | 0 | `T1592` | 🟢 LOW |
| `78.128.112[.]74` | 1 | 2026-12-04 03:39 | 2026-12-04 03:39 | 6s | 0 | `T1592` | 🟢 LOW |
| `78.128.112[.]74` | 1 | 2026-12-04 07:51 | 2026-12-04 07:51 | 6s | 0 | `T1592` | 🟢 LOW |
| `80.1.200[.]175` | 1 | 2026-12-04 07:26 | 2026-12-04 07:26 | 0s | 0 | `T1592` | 🟢 LOW |
| `85.217.149[.]36` | 1 | 2026-12-04 10:39 | 2026-12-04 10:39 | 0s | 0 | `T1592` | 🟢 LOW |
| `86.38.187[.]210` | 1 | 2026-12-04 02:26 | 2026-12-04 02:26 | 0s | 0 | `T1592` | 🟢 LOW |
| `87.110.5[.]72` | 1 | 2026-12-04 10:41 | 2026-12-04 10:41 | 28s | 0 | `T1592` | 🟢 LOW |
| `91.106.45[.]189` | 1 | 2026-12-04 02:52 | 2026-12-04 02:52 | 33s | 0 | `T1592` | 🟢 LOW |
| `91.221.6[.]203` | 1 | 2026-12-04 07:04 | 2026-12-04 07:04 | 10s | 0 | `T1592` | 🟢 LOW |
| `91.229.243[.]109` | 1 | 2026-12-04 07:26 | 2026-12-04 07:26 | 0s | 0 | `T1592` | 🟢 LOW |
| `92.118.39[.]50` | 1 | 2026-12-04 07:08 | 2026-12-04 07:08 | 0s | 0 | `T1592` | 🟢 LOW |
| `92.118.39[.]64` | 1 | 2026-12-04 06:21 | 2026-12-04 06:21 | 10s | 0 | `T1592` | 🟢 LOW |
| `99.230.40[.]53` | 1 | 2026-12-04 07:47 | 2026-12-04 07:47 | 0s | 0 | `T1592` | 🟢 LOW |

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
| `117.211.76[.]94` | IN | O/o DGM BB, NOC BSNL Bangalore | **100** ⚠️ | 30 |
| `138.226.239[.]233` | NL | Vlad Cojuhari | **100** ⚠️ | 50 |
| `66.132.195[.]236` | US | Censys, Inc. | **100** ⚠️ | 25 |
| `108.216.102[.]172` | US | AT&T Enterprises, LLC | **100** ⚠️ | 3 |
| `3.130.168[.]2` | US | Amazon Technologies Inc. | **100** ⚠️ | 50 |
| `77.90.185[.]14` | LT | Limited Network LTD | **100** ⚠️ | 50 |
| `172.252.13[.]101` | US | Subnet Digital LLC | **100** ⚠️ | 39 |
| `165.22.105[.]175` | SG | DigitalOcean, LLC | **100** ⚠️ | 15 |
| `66.132.172[.]42` | US | Censys, Inc. | **100** ⚠️ | 50 |
| `47.184.58[.]103` | US | Verizon Business | **100** ⚠️ | 0 |

---

## 🎯 Top TTPs Observed (MITRE ATT&CK)

| TTP ID | Count |
|---|---|
| [T1592](https://attack.mitre.org/techniques/T1592) | 95 |
| [T1078](https://attack.mitre.org/techniques/T1078) | 76 |
| [T1105](https://attack.mitre.org/techniques/T1105) | 10 |
| [T1021.004](https://attack.mitre.org/techniques/T1021/004) | 8 |
| [T1110.001](https://attack.mitre.org/techniques/T1110/001) | 7 |

---

## 🔕 False Positive Summary (62 filtered)

| Reason | Count |
|---|---|
| AbuseIPDB score 0 below threshold 25 | 27 |
| AbuseIPDB score 15 below threshold 25 | 7 |
| AbuseIPDB score 19 below threshold 25 | 3 |
| AbuseIPDB score 22 below threshold 25 | 2 |
| AbuseIPDB score 23 below threshold 25 | 3 |
| AbuseIPDB score 24 below threshold 25 | 4 |
| AbuseIPDB score 4 below threshold 25 | 3 |
| AbuseIPDB score 5 below threshold 25 | 1 |
| Mass-scanner pattern: no commands, no downloads, ≤2 login attempts | 12 |

> FP threshold: AbuseIPDB score < 25. Known scanner ISPs auto-filtered.

---

## ⚙️ Pipeline Health

| Tool | Role | Status |
|---|---|---|
| Tool 05  | Network Monitor (port 2222) | ✅ HEALTHY |
| Tool 26  | Incident Timeline Generator | ✅ 224 cases |
| Tool 34  | Credential Extractor        | ✅ 396 attempts |
| Tool 35  | SSH Fingerprint Aggregator  | ✅ 29 fingerprints |
| Tool 36  | Command Clustering          | ✅ 14 clusters |
| Tool 27  | Threat Intel Feeder         | ✅ 149 IPs enriched |
| Tool 29  | False Positive Tracker      | ✅ 62 filtered (27.7%) |
| Tool 30  | Metric Exporter             | ✅ stats.json written |
| Tool 30b | ASN Clustering              | ✅ 70 ASNs |
| Tool 31  | Malware Analyzer            | ✅ 49 files |
| Tool 33  | YARA Classifier             | ✅ 39 classified |
| Tool 28  | SOC Handover Report         | ✅ This report (v2.2) |

> **Report grouping:** 69 priority case(s) shown individually · 86 recon entry/entries in table (7 group(s) consolidating 14 session(s)).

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
_Report time: 2026-12-04T12:00:13Z_
