# 🛡 THIR · SOC Shift Handover Report

| Field | Value |
|---|---|
| **Report Date** | 2026-11-30 |
| **Generated At** | 2026-11-30T05:02:27Z |
| **Shift Time** | 05:02 UTC |
| **Honeypot Status** | ✅ HEALTHY |
| **Source** | Cowrie SSH Honeypot · Oracle Cloud HA · Port 2222 |

---

## 📊 Executive Summary

| Metric | Value |
|---|---|
| Total Sessions Captured | **168** |
| Confirmed Threats | **143** |
| False Positives Filtered | **25** (14.9%) |
| Unique Attacker IPs | **96** |
| Countries of Origin | **37** |
| High Severity Cases | **90** |
| Medium Severity Cases | **0** |
| Low Severity Cases | **78** |
| Malware Samples Analyzed | **9** HIGH · **26** MED · 0 empty upload attempt(s) |

---

## 🔑 Credential Intelligence

| Metric | Value |
|---|---|
| Total Auth Attempts | **359** |
| Unique Credential Pairs | **268** |
| Unique Usernames | **86** |
| Unique Passwords | **216** |
| Successful Auth Pairs | **302** |

**Top Usernames:**

| Username | Attempts |
|---|---|
| `root` | 141 |
| `admin` | 35 |
| `ubuntu` | 27 |
| `support` | 12 |
| `erp` | 11 |

**Top Passwords:**

| Password | Attempts |
|---|---|
| `root3245gs5662d34111111111` | 23 |
| `123456` | 19 |
| `admin` | 11 |
| `support` | 10 |
| `admintelecom` | 9 |

**Top Credential Pairs:**

| Username | Password | Attempts |
|---|---|---|
| `root` | `root3245gs5662d34111111111` | 22 |
| `support` | `support` | 10 |
| `admin` | `admin` | 10 |
| `telecomadmin` | `admintelecom` | 9 |
| `root` | `` | 9 |

**⚠️ Successful Auth Pairs (Priority — cross-reference with IR cases):**

| Username | Password | Source IP | Timestamp |
|---|---|---|---|
| `support` | `support` | `10.0.0.73` | 2026-11-30T00:00:14 |
| `root` | `!QAZ@WSX#EDC` | `193.47.62.153` | 2026-11-30T00:00:21 |
| `ingres` | `123` | `209.99.190.215` | 2026-11-30T00:01:55 |
| `root` | `1qaz2wsx3edc` | `193.47.62.153` | 2026-11-30T00:02:20 |
| `ftpadmin` | `ftpadmin` | `209.99.190.215` | 2026-11-30T00:04:14 |
| `root` | `ZAQ!XSW@CDE#` | `193.47.62.153` | 2026-11-30T00:04:18 |
| `root` | `zxcv!@#$` | `193.47.62.153` | 2026-11-30T00:06:11 |
| `chengfeng` | `chengfeng` | `209.99.190.215` | 2026-11-30T00:06:24 |
| `root` | `------fuck------` | `218.78.140.242` | 2026-11-30T00:07:13 |
| `root` | `QWER!@#$` | `193.47.62.153` | 2026-11-30T00:08:13 |
| `liuwei` | `liuwei` | `209.99.190.215` | 2026-11-30T00:08:43 |
| `root` | `QWERASDFZXCV!@#$` | `193.47.62.153` | 2026-11-30T00:10:25 |
| `ywt` | `ywt` | `209.99.190.215` | 2026-11-30T00:11:03 |
| `ps` | `123456` | `193.47.62.153` | 2026-11-30T00:12:32 |
| `ycy` | `ycy` | `209.99.190.215` | 2026-11-30T00:13:21 |
| `oneadmin` | `oneadmin` | `193.47.62.153` | 2026-11-30T00:14:40 |
| `sol` | `1234` | `209.99.190.215` | 2026-11-30T00:15:47 |
| `oneadmin` | `admin` | `193.47.62.153` | 2026-11-30T00:16:50 |
| `root` | `root1991` | `197.248.178.226` | 2026-11-30T00:17:03 |
| `root` | `49yf7RVwHvfF` | `197.248.178.226` | 2026-11-30T00:17:37 |
_… 282 more successful pair(s) in credentials.json_

---

## 🖥 SSH Fingerprint Intelligence

| Metric | Value |
|---|---|
| Total Sessions Parsed | **168** |
| Sessions with Fingerprint | **23** |
| Unique HASSH Fingerprints | **23** |

**Client Family Distribution:**

| Client Family | Sessions |
|---|---|
| Go SSH scanner | 55 |
| libssh | 36 |
| OpenSSH | 7 |
| Unknown | 5 |
| PuTTY | 1 |

**⚠️ Botnet/Scanner KEX Signatures Detected:**

| HASSH | Signature | Sessions | IPs |
|---|---|---|---|
| `2ec37a7cc8da...` | Mirai/variant | 32 | 2 |
| `03a80b21afa8...` | Modern SSH client | 25 | 11 |
| `f555226df196...` | Mirai/variant | 10 | 6 |
| `16443846184e...` | Generic scanner | 7 | 4 |
| `7d01d047ace6...` | Mirai/variant | 4 | 3 |

**Top Fingerprints:**

| HASSH | Client | Sessions | IPs | Botnet Sig |
|---|---|---|---|---|
| `2ec37a7cc8da...` | Go SSH scanner | 32 | 2 | Mirai/variant |
| `03a80b21afa8...` | libssh | 25 | 11 | Modern SSH client |
| `f555226df196...` | libssh | 10 | 6 | Mirai/variant |
| `16443846184e...` | Go SSH scanner | 7 | 4 | Generic scanner |
| `95420f9d932d...` | OpenSSH | 6 | 6 | — |
| `7d01d047ace6...` | Go SSH scanner | 4 | 3 | Mirai/variant |
| `eff4c24daffc...` | Go SSH scanner | 2 | 1 | Modern SSH client |
| `f1e5e9d24e5e...` | Go SSH scanner | 2 | 1 | Mirai/variant |

---

## ⚔️ Attack Campaign Intelligence

| Metric | Value |
|---|---|
| Total Command Clusters | **39** |
| Campaign Clusters | **2** |
| Highest Severity | **HIGH** |

**Active Campaigns:**

| Campaign | Severity | Sessions | IPs | TTPs |
|---|---|---|---|---|
| **Mirai/IoT Botnet** | 🔴 HIGH | 1 | 1 | `T1105, T1083, T1140, T1059.004` |
| **mdrfckr SSH Key Injection** | 🔴 HIGH | 23 | 14 | `T1021.004, T1078, T1070, T1140` |

**🔴 HIGH · Mirai/IoT Botnet**

> Mirai-family IoT botnet. Executes busybox payloads for DDoS bot recruitment.

Representative commands:
```
enable
```
```
linuxshell
```
```
system
```
```
sh
```
```
ls /home; /bin/busybox BOTNET
```
Source IPs: `160.119.66.206`

**🔴 HIGH · mdrfckr SSH Key Injection**

> Backdoor SSH key injection campaign. Wipes existing authorized_keys and injects attacker public key.

Representative commands:
```
cd ~; chattr -ia .ssh; lockr -ia .ssh
```
```
cd ~ && rm -rf .ssh && mkdir .ssh && echo "ssh-rsa AAAAB3NzaC1yc2EAAAABJQAAAQEArDp4cun2lhr4KUhBGE7VvAcwdli2a8dbnrTOrbMz1+5O73fcBOx8NVbUT0bUanUV9tJ2/9p7+vD0EpZ3Tz/+0kX34uAx1RV/75GVOmNx+9EuWOnvNoaJe0QXxziIg9eLBHpgLMuakb5+BgTFB+rKJAw9u9FSTDengvS8hX1kNFS4Mjux0hJOK8rvcEmPecjdySYMb66nylAKGwCEE6WEQHmd1mUPgHwGQ0hWCwsQk13yCGPK5w6hYp5zYkFnvlC8hGmd4Ww+u97k6pfTGTUbJk14ujvcD9iUKQTTWYYjIIu5PmUux5bsZ0R4WFwdIe6+i6rBLAsPKgAySVKPRK+oRw== mdrfckr">>.ssh/authorized_keys && chmod -R go= ~/.ssh && cd ~
```
Source IPs: `190.1.59.148`, `43.133.165.156`, `186.96.158.180`, `66.116.253.148`, `185.143.197.45`, `43.167.253.83`

---

## 🌐 ASN Cluster Intelligence

| Metric | Value |
|---|---|
| Total IPs Analysed | **96** |
| Unique ASNs | **45** |
| High-Risk ASNs | **34** |
| Anon Infrastructure ASNs | **0** |

**Top Attack ASNs:**

| ASN | Provider | IPs | Risk |
|---|---|---|---|
| `AS0` |  | 32 | HIGH |
| `AS396982` | Google LLC | 7 | LOW |
| `AS15169` | Google LLC | 5 | HIGH |
| `AS6939` | Hurricane Electric LLC | 4 | HIGH |
| `AS4766` | Korea Telecom | 4 | HIGH |
| `AS132203` | Tencent Building, Kejizhongyi Avenue | 2 | HIGH |
| `AS25369` | Hydra Communications Ltd | 2 | LOW |
| `AS209630` | LLC VASH KREDIT BANK | 2 | HIGH |

---

---

## 🚨 Priority Cases — Immediate Attention (87)

> Cases with auth success, command execution, or file downloads.
> Each requires individual review. Never grouped.

### 🔴 HIGH · IR-98faaab55fd8

| Field | Detail |
|---|---|
| **Source IP** | `193.47.62[.]153` |
| **First Seen** | 2026-11-30 00:00 |
| **Last Seen** | 2026-11-30 00:00 |
| **Session Duration** | 1s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `/bin/./uname -s -v -n -r -m` |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-11-30 00:00:20` | `cowrie.session.connect` |
| `2026-11-30 00:00:20` | `cowrie.client.version` |
| `2026-11-30 00:00:21` | `cowrie.client.kex` |
| `2026-11-30 00:00:21` | `cowrie.login.success` |
| `2026-11-30 00:00:22` | `cowrie.session.params` |
| `2026-11-30 00:00:22` | `cowrie.command.input` |
| `2026-11-30 00:00:22` | `cowrie.log.closed` |
| `2026-11-30 00:00:22` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `193.47.62[.]153` to AbuseIPDB if not already reported
- [ ] Block `193.47.62[.]153` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-23e7923ea490

| Field | Detail |
|---|---|
| **Source IP** | `209.99.190[.]215` |
| **First Seen** | 2026-11-30 00:01 |
| **Last Seen** | 2026-11-30 00:01 |
| **Session Duration** | 1s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `/bin/./uname -s -v -n -r -m` |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-11-30 00:01:54` | `cowrie.session.connect` |
| `2026-11-30 00:01:54` | `cowrie.client.version` |
| `2026-11-30 00:01:54` | `cowrie.client.kex` |
| `2026-11-30 00:01:55` | `cowrie.login.success` |
| `2026-11-30 00:01:55` | `cowrie.session.params` |
| `2026-11-30 00:01:56` | `cowrie.command.input` |
| `2026-11-30 00:01:56` | `cowrie.log.closed` |
| `2026-11-30 00:01:56` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `209.99.190[.]215` to AbuseIPDB if not already reported
- [ ] Block `209.99.190[.]215` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-cb122cc164e1

| Field | Detail |
|---|---|
| **Source IP** | `218.78.140[.]242` |
| **First Seen** | 2026-11-30 00:07 |
| **Last Seen** | 2026-11-30 00:12 |
| **Session Duration** | 300s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-11-30 00:07:12` | `cowrie.session.connect` |
| `2026-11-30 00:07:12` | `cowrie.client.version` |
| `2026-11-30 00:07:13` | `cowrie.client.kex` |
| `2026-11-30 00:07:13` | `cowrie.login.success` |
| `2026-11-30 00:12:13` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `218.78.140[.]242` to AbuseIPDB if not already reported
- [ ] Block `218.78.140[.]242` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-85aa5631427a

| Field | Detail |
|---|---|
| **Source IP** | `197.248.178[.]226` |
| **First Seen** | 2026-11-30 00:17 |
| **Last Seen** | 2026-11-30 00:17 |
| **Session Duration** | 36s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `cd ~; chattr -ia .ssh; lockr -ia .ssh, cd ~ && rm -rf .ssh && mkdir .ssh && echo "ssh-rsa AAAAB3NzaC1yc2EAAAABJQAAAQEArDp4cun2lhr4KUhBGE7VvAcwdli2a8dbnrTOrbMz1+5O73fcBOx8NVbUT0bUanUV9tJ2/9p7+vD0EpZ3Tz/+0kX34uAx1RV/75GVOmNx+9EuWOnvNoaJe0QXxziIg9eLBHpgLMuakb5+BgTFB+rKJAw9u9FSTDengvS8hX1kNFS4Mjux0hJOK8rvcEmPecjdySYMb66nylAKGwCEE6WEQHmd1mUPgHwGQ0hWCwsQk13yCGPK5w6hYp5zYkFnvlC8hGmd4Ww+u97k6pfTGTUbJk14ujvcD9iUKQTTWYYjIIu5PmUux5bsZ0R4WFwdIe6+i6rBLAsPKgAySVKPRK+oRw== mdrfckr">>.ssh/authorized_keys && chmod -R go= ~/.ssh && cd ~` |
| **Download Attempts** | a8460f446be540410004b1a8db4083773fa46f7fe76fa84219c93daa1669f8f2 |
| **TTPs (MITRE)** | T1021.004 · T1078 · T1105 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-11-30 00:17:02` | `cowrie.session.connect` |
| `2026-11-30 00:17:02` | `cowrie.client.version` |
| `2026-11-30 00:17:02` | `cowrie.client.kex` |
| `2026-11-30 00:17:03` | `cowrie.login.success` |
| `2026-11-30 00:17:04` | `cowrie.session.params` |
| `2026-11-30 00:17:04` | `cowrie.command.input` |
| `2026-11-30 00:17:04` | `cowrie.command.failed` |
| `2026-11-30 00:17:04` | `cowrie.log.closed` |
| `2026-11-30 00:17:05` | `cowrie.session.params` |
| `2026-11-30 00:17:05` | `cowrie.command.input` |
| `2026-11-30 00:17:06` | `cowrie.session.file_download` |
| `2026-11-30 00:17:06` | `cowrie.log.closed` |
| `2026-11-30 00:17:39` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `197.248.178[.]226` to AbuseIPDB if not already reported
- [ ] Block `197.248.178[.]226` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Submit download hash(es) to VirusTotal
- [ ] Run Tool 31 malware analyzer on captured payload(s)
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-c10b89b32a60

| Field | Detail |
|---|---|
| **Source IP** | `197.248.178[.]226` |
| **First Seen** | 2026-11-30 00:17 |
| **Last Seen** | 2026-11-30 00:17 |
| **Session Duration** | 1s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-11-30 00:17:36` | `cowrie.session.connect` |
| `2026-11-30 00:17:36` | `cowrie.client.version` |
| `2026-11-30 00:17:36` | `cowrie.client.kex` |
| `2026-11-30 00:17:37` | `cowrie.login.success` |
| `2026-11-30 00:17:37` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `197.248.178[.]226` to AbuseIPDB if not already reported
- [ ] Block `197.248.178[.]226` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-e29680e42722

| Field | Detail |
|---|---|
| **Source IP** | `43.167.253[.]83` |
| **First Seen** | 2026-11-30 00:20 |
| **Last Seen** | 2026-11-30 00:20 |
| **Session Duration** | 6s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `cd ~; chattr -ia .ssh; lockr -ia .ssh, cd ~ && rm -rf .ssh && mkdir .ssh && echo "ssh-rsa AAAAB3NzaC1yc2EAAAABJQAAAQEArDp4cun2lhr4KUhBGE7VvAcwdli2a8dbnrTOrbMz1+5O73fcBOx8NVbUT0bUanUV9tJ2/9p7+vD0EpZ3Tz/+0kX34uAx1RV/75GVOmNx+9EuWOnvNoaJe0QXxziIg9eLBHpgLMuakb5+BgTFB+rKJAw9u9FSTDengvS8hX1kNFS4Mjux0hJOK8rvcEmPecjdySYMb66nylAKGwCEE6WEQHmd1mUPgHwGQ0hWCwsQk13yCGPK5w6hYp5zYkFnvlC8hGmd4Ww+u97k6pfTGTUbJk14ujvcD9iUKQTTWYYjIIu5PmUux5bsZ0R4WFwdIe6+i6rBLAsPKgAySVKPRK+oRw== mdrfckr">>.ssh/authorized_keys && chmod -R go= ~/.ssh && cd ~` |
| **Download Attempts** | a8460f446be540410004b1a8db4083773fa46f7fe76fa84219c93daa1669f8f2 |
| **TTPs (MITRE)** | T1021.004 · T1078 · T1105 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-11-30 00:20:03` | `cowrie.session.connect` |
| `2026-11-30 00:20:03` | `cowrie.client.version` |
| `2026-11-30 00:20:03` | `cowrie.client.kex` |
| `2026-11-30 00:20:04` | `cowrie.login.success` |
| `2026-11-30 00:20:05` | `cowrie.session.params` |
| `2026-11-30 00:20:05` | `cowrie.command.input` |
| `2026-11-30 00:20:05` | `cowrie.command.failed` |
| `2026-11-30 00:20:05` | `cowrie.log.closed` |
| `2026-11-30 00:20:06` | `cowrie.session.params` |
| `2026-11-30 00:20:06` | `cowrie.command.input` |
| `2026-11-30 00:20:06` | `cowrie.session.file_download` |
| `2026-11-30 00:20:06` | `cowrie.log.closed` |
| `2026-11-30 00:20:10` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `43.167.253[.]83` to AbuseIPDB if not already reported
- [ ] Block `43.167.253[.]83` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Submit download hash(es) to VirusTotal
- [ ] Run Tool 31 malware analyzer on captured payload(s)
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-fe9ff6904e74

| Field | Detail |
|---|---|
| **Source IP** | `43.167.253[.]83` |
| **First Seen** | 2026-11-30 00:20 |
| **Last Seen** | 2026-11-30 00:20 |
| **Session Duration** | 1s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-11-30 00:20:08` | `cowrie.session.connect` |
| `2026-11-30 00:20:08` | `cowrie.client.version` |
| `2026-11-30 00:20:08` | `cowrie.client.kex` |
| `2026-11-30 00:20:08` | `cowrie.login.success` |
| `2026-11-30 00:20:09` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `43.167.253[.]83` to AbuseIPDB if not already reported
- [ ] Block `43.167.253[.]83` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-6df90650858e

| Field | Detail |
|---|---|
| **Source IP** | `80.94.95[.]118` |
| **First Seen** | 2026-11-30 00:20 |
| **Last Seen** | 2026-11-30 00:20 |
| **Session Duration** | 0s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TCP Tunnel** | ⚠️ `cowrie.direct-tcpip` — port forwarding / proxy attempt |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-11-30 00:20:39` | `cowrie.session.connect` |
| `2026-11-30 00:20:39` | `cowrie.client.version` |
| `2026-11-30 00:20:39` | `cowrie.client.kex` |
| `2026-11-30 00:20:39` | `cowrie.login.success` |
| `2026-11-30 00:20:39` | `cowrie.direct-tcpip.request` |
| `2026-11-30 00:20:39` | `cowrie.direct-tcpip.ja4` |
| `2026-11-30 00:20:39` | `cowrie.direct-tcpip.data` |
| `2026-11-30 00:20:40` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `80.94.95[.]118` to AbuseIPDB if not already reported
- [ ] Block `80.94.95[.]118` at perimeter firewall / security group
- [ ] Investigate TCP tunnel target — port forwarding via honeypot
- [ ] Confirm tunnel target is not internal infrastructure
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-291fb6785b7e

| Field | Detail |
|---|---|
| **Source IP** | `154.57.216[.]142` |
| **First Seen** | 2026-11-30 00:21 |
| **Last Seen** | 2026-11-30 00:26 |
| **Session Duration** | 301s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-11-30 00:21:21` | `cowrie.session.connect` |
| `2026-11-30 00:21:21` | `cowrie.client.version` |
| `2026-11-30 00:21:21` | `cowrie.client.kex` |
| `2026-11-30 00:21:22` | `cowrie.login.success` |
| `2026-11-30 00:26:22` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `154.57.216[.]142` to AbuseIPDB if not already reported
- [ ] Block `154.57.216[.]142` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-0286a14f169c

| Field | Detail |
|---|---|
| **Source IP** | `176.53.159[.]196` |
| **First Seen** | 2026-11-30 00:23 |
| **Last Seen** | 2026-11-30 00:23 |
| **Session Duration** | 0s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TCP Tunnel** | ⚠️ `cowrie.direct-tcpip` — port forwarding / proxy attempt |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-11-30 00:23:10` | `cowrie.session.connect` |
| `2026-11-30 00:23:10` | `cowrie.client.version` |
| `2026-11-30 00:23:10` | `cowrie.client.kex` |
| `2026-11-30 00:23:10` | `cowrie.login.success` |
| `2026-11-30 00:23:11` | `cowrie.direct-tcpip.request` |
| `2026-11-30 00:23:11` | `cowrie.direct-tcpip.data` |
| `2026-11-30 00:23:11` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `176.53.159[.]196` to AbuseIPDB if not already reported
- [ ] Block `176.53.159[.]196` at perimeter firewall / security group
- [ ] Investigate TCP tunnel target — port forwarding via honeypot
- [ ] Confirm tunnel target is not internal infrastructure
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-ac83f9dfcb6f

| Field | Detail |
|---|---|
| **Source IP** | `51.68.151[.]167` |
| **First Seen** | 2026-11-30 00:26 |
| **Last Seen** | 2026-11-30 00:27 |
| **Session Duration** | 34s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `cd ~; chattr -ia .ssh; lockr -ia .ssh, cd ~ && rm -rf .ssh && mkdir .ssh && echo "ssh-rsa AAAAB3NzaC1yc2EAAAABJQAAAQEArDp4cun2lhr4KUhBGE7VvAcwdli2a8dbnrTOrbMz1+5O73fcBOx8NVbUT0bUanUV9tJ2/9p7+vD0EpZ3Tz/+0kX34uAx1RV/75GVOmNx+9EuWOnvNoaJe0QXxziIg9eLBHpgLMuakb5+BgTFB+rKJAw9u9FSTDengvS8hX1kNFS4Mjux0hJOK8rvcEmPecjdySYMb66nylAKGwCEE6WEQHmd1mUPgHwGQ0hWCwsQk13yCGPK5w6hYp5zYkFnvlC8hGmd4Ww+u97k6pfTGTUbJk14ujvcD9iUKQTTWYYjIIu5PmUux5bsZ0R4WFwdIe6+i6rBLAsPKgAySVKPRK+oRw== mdrfckr">>.ssh/authorized_keys && chmod -R go= ~/.ssh && cd ~` |
| **Download Attempts** | a8460f446be540410004b1a8db4083773fa46f7fe76fa84219c93daa1669f8f2 |
| **TTPs (MITRE)** | T1021.004 · T1078 · T1105 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-11-30 00:26:53` | `cowrie.session.connect` |
| `2026-11-30 00:26:53` | `cowrie.client.version` |
| `2026-11-30 00:26:53` | `cowrie.client.kex` |
| `2026-11-30 00:26:53` | `cowrie.login.success` |
| `2026-11-30 00:26:54` | `cowrie.session.params` |
| `2026-11-30 00:26:54` | `cowrie.command.input` |
| `2026-11-30 00:26:54` | `cowrie.command.failed` |
| `2026-11-30 00:26:54` | `cowrie.log.closed` |
| `2026-11-30 00:26:55` | `cowrie.session.params` |
| `2026-11-30 00:26:55` | `cowrie.command.input` |
| `2026-11-30 00:26:55` | `cowrie.session.file_download` |
| `2026-11-30 00:26:55` | `cowrie.log.closed` |
| `2026-11-30 00:27:27` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `51.68.151[.]167` to AbuseIPDB if not already reported
- [ ] Block `51.68.151[.]167` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Submit download hash(es) to VirusTotal
- [ ] Run Tool 31 malware analyzer on captured payload(s)
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-e08ec73cb912

| Field | Detail |
|---|---|
| **Source IP** | `51.68.151[.]167` |
| **First Seen** | 2026-11-30 00:27 |
| **Last Seen** | 2026-11-30 00:27 |
| **Session Duration** | 0s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-11-30 00:27:25` | `cowrie.session.connect` |
| `2026-11-30 00:27:25` | `cowrie.client.version` |
| `2026-11-30 00:27:25` | `cowrie.client.kex` |
| `2026-11-30 00:27:26` | `cowrie.login.success` |
| `2026-11-30 00:27:26` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `51.68.151[.]167` to AbuseIPDB if not already reported
- [ ] Block `51.68.151[.]167` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-468370e13446

| Field | Detail |
|---|---|
| **Source IP** | `190.1.59[.]148` |
| **First Seen** | 2026-11-30 00:28 |
| **Last Seen** | 2026-11-30 00:28 |
| **Session Duration** | 35s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `cd ~; chattr -ia .ssh; lockr -ia .ssh, cd ~ && rm -rf .ssh && mkdir .ssh && echo "ssh-rsa AAAAB3NzaC1yc2EAAAABJQAAAQEArDp4cun2lhr4KUhBGE7VvAcwdli2a8dbnrTOrbMz1+5O73fcBOx8NVbUT0bUanUV9tJ2/9p7+vD0EpZ3Tz/+0kX34uAx1RV/75GVOmNx+9EuWOnvNoaJe0QXxziIg9eLBHpgLMuakb5+BgTFB+rKJAw9u9FSTDengvS8hX1kNFS4Mjux0hJOK8rvcEmPecjdySYMb66nylAKGwCEE6WEQHmd1mUPgHwGQ0hWCwsQk13yCGPK5w6hYp5zYkFnvlC8hGmd4Ww+u97k6pfTGTUbJk14ujvcD9iUKQTTWYYjIIu5PmUux5bsZ0R4WFwdIe6+i6rBLAsPKgAySVKPRK+oRw== mdrfckr">>.ssh/authorized_keys && chmod -R go= ~/.ssh && cd ~` |
| **Download Attempts** | a8460f446be540410004b1a8db4083773fa46f7fe76fa84219c93daa1669f8f2 |
| **TTPs (MITRE)** | T1021.004 · T1078 · T1105 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-11-30 00:28:09` | `cowrie.session.connect` |
| `2026-11-30 00:28:09` | `cowrie.client.version` |
| `2026-11-30 00:28:09` | `cowrie.client.kex` |
| `2026-11-30 00:28:10` | `cowrie.login.success` |
| `2026-11-30 00:28:11` | `cowrie.session.params` |
| `2026-11-30 00:28:11` | `cowrie.command.input` |
| `2026-11-30 00:28:11` | `cowrie.command.failed` |
| `2026-11-30 00:28:11` | `cowrie.log.closed` |
| `2026-11-30 00:28:12` | `cowrie.session.params` |
| `2026-11-30 00:28:12` | `cowrie.command.input` |
| `2026-11-30 00:28:12` | `cowrie.session.file_download` |
| `2026-11-30 00:28:12` | `cowrie.log.closed` |
| `2026-11-30 00:28:44` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `190.1.59[.]148` to AbuseIPDB if not already reported
- [ ] Block `190.1.59[.]148` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Submit download hash(es) to VirusTotal
- [ ] Run Tool 31 malware analyzer on captured payload(s)
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-bae9416050a8

| Field | Detail |
|---|---|
| **Source IP** | `195.178.110[.]78` |
| **First Seen** | 2026-11-30 00:28 |
| **Last Seen** | 2026-11-30 00:28 |
| **Session Duration** | 1s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-11-30 00:28:23` | `cowrie.session.connect` |
| `2026-11-30 00:28:24` | `cowrie.login.success` |
| `2026-11-30 00:28:24` | `cowrie.session.params` |
| `2026-11-30 00:28:24` | `cowrie.log.closed` |
| `2026-11-30 00:28:24` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `195.178.110[.]78` to AbuseIPDB if not already reported
- [ ] Block `195.178.110[.]78` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-0af34a0adbd6

| Field | Detail |
|---|---|
| **Source IP** | `190.1.59[.]148` |
| **First Seen** | 2026-11-30 00:28 |
| **Last Seen** | 2026-11-30 00:28 |
| **Session Duration** | 1s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-11-30 00:28:42` | `cowrie.session.connect` |
| `2026-11-30 00:28:42` | `cowrie.client.version` |
| `2026-11-30 00:28:43` | `cowrie.client.kex` |
| `2026-11-30 00:28:43` | `cowrie.login.success` |
| `2026-11-30 00:28:43` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `190.1.59[.]148` to AbuseIPDB if not already reported
- [ ] Block `190.1.59[.]148` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-3452571ad9ca

| Field | Detail |
|---|---|
| **Source IP** | `41.33.45[.]100` |
| **First Seen** | 2026-11-30 00:33 |
| **Last Seen** | 2026-11-30 00:33 |
| **Session Duration** | 17s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `cd ~; chattr -ia .ssh; lockr -ia .ssh, cd ~ && rm -rf .ssh && mkdir .ssh && echo "ssh-rsa AAAAB3NzaC1yc2EAAAABJQAAAQEArDp4cun2lhr4KUhBGE7VvAcwdli2a8dbnrTOrbMz1+5O73fcBOx8NVbUT0bUanUV9tJ2/9p7+vD0EpZ3Tz/+0kX34uAx1RV/75GVOmNx+9EuWOnvNoaJe0QXxziIg9eLBHpgLMuakb5+BgTFB+rKJAw9u9FSTDengvS8hX1kNFS4Mjux0hJOK8rvcEmPecjdySYMb66nylAKGwCEE6WEQHmd1mUPgHwGQ0hWCwsQk13yCGPK5w6hYp5zYkFnvlC8hGmd4Ww+u97k6pfTGTUbJk14ujvcD9iUKQTTWYYjIIu5PmUux5bsZ0R4WFwdIe6+i6rBLAsPKgAySVKPRK+oRw== mdrfckr">>.ssh/authorized_keys && chmod -R go= ~/.ssh && cd ~` |
| **Download Attempts** | a8460f446be540410004b1a8db4083773fa46f7fe76fa84219c93daa1669f8f2 |
| **TTPs (MITRE)** | T1021.004 · T1078 · T1105 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-11-30 00:33:06` | `cowrie.session.connect` |
| `2026-11-30 00:33:06` | `cowrie.client.version` |
| `2026-11-30 00:33:06` | `cowrie.client.kex` |
| `2026-11-30 00:33:06` | `cowrie.login.success` |
| `2026-11-30 00:33:07` | `cowrie.session.params` |
| `2026-11-30 00:33:07` | `cowrie.command.input` |
| `2026-11-30 00:33:07` | `cowrie.command.failed` |
| `2026-11-30 00:33:08` | `cowrie.log.closed` |
| `2026-11-30 00:33:09` | `cowrie.session.params` |
| `2026-11-30 00:33:09` | `cowrie.command.input` |
| `2026-11-30 00:33:09` | `cowrie.session.file_download` |
| `2026-11-30 00:33:09` | `cowrie.log.closed` |
| `2026-11-30 00:33:23` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `41.33.45[.]100` to AbuseIPDB if not already reported
- [ ] Block `41.33.45[.]100` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Submit download hash(es) to VirusTotal
- [ ] Run Tool 31 malware analyzer on captured payload(s)
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-fd9b3a63289e

| Field | Detail |
|---|---|
| **Source IP** | `82.129.237[.]3` |
| **First Seen** | 2026-11-30 00:33 |
| **Last Seen** | 2026-11-30 00:33 |
| **Session Duration** | 1s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-11-30 00:33:22` | `cowrie.session.connect` |
| `2026-11-30 00:33:22` | `cowrie.client.version` |
| `2026-11-30 00:33:22` | `cowrie.client.kex` |
| `2026-11-30 00:33:23` | `cowrie.login.success` |
| `2026-11-30 00:33:23` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `82.129.237[.]3` to AbuseIPDB if not already reported
- [ ] Block `82.129.237[.]3` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-36ce383d160d

| Field | Detail |
|---|---|
| **Source IP** | `107.174.137[.]235` |
| **First Seen** | 2026-11-30 00:33 |
| **Last Seen** | 2026-11-30 00:33 |
| **Session Duration** | 3s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `cd ~; chattr -ia .ssh; lockr -ia .ssh, cd ~ && rm -rf .ssh && mkdir .ssh && echo "ssh-rsa AAAAB3NzaC1yc2EAAAABJQAAAQEArDp4cun2lhr4KUhBGE7VvAcwdli2a8dbnrTOrbMz1+5O73fcBOx8NVbUT0bUanUV9tJ2/9p7+vD0EpZ3Tz/+0kX34uAx1RV/75GVOmNx+9EuWOnvNoaJe0QXxziIg9eLBHpgLMuakb5+BgTFB+rKJAw9u9FSTDengvS8hX1kNFS4Mjux0hJOK8rvcEmPecjdySYMb66nylAKGwCEE6WEQHmd1mUPgHwGQ0hWCwsQk13yCGPK5w6hYp5zYkFnvlC8hGmd4Ww+u97k6pfTGTUbJk14ujvcD9iUKQTTWYYjIIu5PmUux5bsZ0R4WFwdIe6+i6rBLAsPKgAySVKPRK+oRw== mdrfckr">>.ssh/authorized_keys && chmod -R go= ~/.ssh && cd ~` |
| **Download Attempts** | a8460f446be540410004b1a8db4083773fa46f7fe76fa84219c93daa1669f8f2 |
| **TTPs (MITRE)** | T1021.004 · T1078 · T1105 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-11-30 00:33:34` | `cowrie.session.connect` |
| `2026-11-30 00:33:34` | `cowrie.client.version` |
| `2026-11-30 00:33:34` | `cowrie.client.kex` |
| `2026-11-30 00:33:34` | `cowrie.login.success` |
| `2026-11-30 00:33:35` | `cowrie.session.params` |
| `2026-11-30 00:33:35` | `cowrie.command.input` |
| `2026-11-30 00:33:35` | `cowrie.command.failed` |
| `2026-11-30 00:33:35` | `cowrie.log.closed` |
| `2026-11-30 00:33:36` | `cowrie.session.params` |
| `2026-11-30 00:33:36` | `cowrie.command.input` |
| `2026-11-30 00:33:36` | `cowrie.session.file_download` |
| `2026-11-30 00:33:36` | `cowrie.log.closed` |
| `2026-11-30 00:33:37` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `107.174.137[.]235` to AbuseIPDB if not already reported
- [ ] Block `107.174.137[.]235` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Submit download hash(es) to VirusTotal
- [ ] Run Tool 31 malware analyzer on captured payload(s)
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-8d6e97f1903a

| Field | Detail |
|---|---|
| **Source IP** | `107.174.137[.]235` |
| **First Seen** | 2026-11-30 00:33 |
| **Last Seen** | 2026-11-30 00:33 |
| **Session Duration** | 0s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-11-30 00:33:36` | `cowrie.session.connect` |
| `2026-11-30 00:33:36` | `cowrie.client.version` |
| `2026-11-30 00:33:36` | `cowrie.client.kex` |
| `2026-11-30 00:33:36` | `cowrie.login.success` |
| `2026-11-30 00:33:36` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `107.174.137[.]235` to AbuseIPDB if not already reported
- [ ] Block `107.174.137[.]235` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-852c8dee1271

| Field | Detail |
|---|---|
| **Source IP** | `43.133.165[.]156` |
| **First Seen** | 2026-11-30 00:34 |
| **Last Seen** | 2026-11-30 00:34 |
| **Session Duration** | 35s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `cd ~; chattr -ia .ssh; lockr -ia .ssh, cd ~ && rm -rf .ssh && mkdir .ssh && echo "ssh-rsa AAAAB3NzaC1yc2EAAAABJQAAAQEArDp4cun2lhr4KUhBGE7VvAcwdli2a8dbnrTOrbMz1+5O73fcBOx8NVbUT0bUanUV9tJ2/9p7+vD0EpZ3Tz/+0kX34uAx1RV/75GVOmNx+9EuWOnvNoaJe0QXxziIg9eLBHpgLMuakb5+BgTFB+rKJAw9u9FSTDengvS8hX1kNFS4Mjux0hJOK8rvcEmPecjdySYMb66nylAKGwCEE6WEQHmd1mUPgHwGQ0hWCwsQk13yCGPK5w6hYp5zYkFnvlC8hGmd4Ww+u97k6pfTGTUbJk14ujvcD9iUKQTTWYYjIIu5PmUux5bsZ0R4WFwdIe6+i6rBLAsPKgAySVKPRK+oRw== mdrfckr">>.ssh/authorized_keys && chmod -R go= ~/.ssh && cd ~` |
| **Download Attempts** | a8460f446be540410004b1a8db4083773fa46f7fe76fa84219c93daa1669f8f2 |
| **TTPs (MITRE)** | T1021.004 · T1078 · T1105 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-11-30 00:34:14` | `cowrie.session.connect` |
| `2026-11-30 00:34:14` | `cowrie.client.version` |
| `2026-11-30 00:34:14` | `cowrie.client.kex` |
| `2026-11-30 00:34:14` | `cowrie.login.success` |
| `2026-11-30 00:34:15` | `cowrie.session.params` |
| `2026-11-30 00:34:15` | `cowrie.command.input` |
| `2026-11-30 00:34:15` | `cowrie.command.failed` |
| `2026-11-30 00:34:15` | `cowrie.log.closed` |
| `2026-11-30 00:34:16` | `cowrie.session.params` |
| `2026-11-30 00:34:16` | `cowrie.command.input` |
| `2026-11-30 00:34:17` | `cowrie.session.file_download` |
| `2026-11-30 00:34:17` | `cowrie.log.closed` |
| `2026-11-30 00:34:49` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `43.133.165[.]156` to AbuseIPDB if not already reported
- [ ] Block `43.133.165[.]156` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Submit download hash(es) to VirusTotal
- [ ] Run Tool 31 malware analyzer on captured payload(s)
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-ebcdb86297fc

| Field | Detail |
|---|---|
| **Source IP** | `43.133.165[.]156` |
| **First Seen** | 2026-11-30 00:34 |
| **Last Seen** | 2026-11-30 00:34 |
| **Session Duration** | 1s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-11-30 00:34:47` | `cowrie.session.connect` |
| `2026-11-30 00:34:47` | `cowrie.client.version` |
| `2026-11-30 00:34:47` | `cowrie.client.kex` |
| `2026-11-30 00:34:48` | `cowrie.login.success` |
| `2026-11-30 00:34:48` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `43.133.165[.]156` to AbuseIPDB if not already reported
- [ ] Block `43.133.165[.]156` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-377b47bbe491

| Field | Detail |
|---|---|
| **Source IP** | `165.154.207[.]2` |
| **First Seen** | 2026-11-30 01:25 |
| **Last Seen** | 2026-11-30 01:25 |
| **Session Duration** | 19s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `cd ~; chattr -ia .ssh; lockr -ia .ssh, cd ~ && rm -rf .ssh && mkdir .ssh && echo "ssh-rsa AAAAB3NzaC1yc2EAAAABJQAAAQEArDp4cun2lhr4KUhBGE7VvAcwdli2a8dbnrTOrbMz1+5O73fcBOx8NVbUT0bUanUV9tJ2/9p7+vD0EpZ3Tz/+0kX34uAx1RV/75GVOmNx+9EuWOnvNoaJe0QXxziIg9eLBHpgLMuakb5+BgTFB+rKJAw9u9FSTDengvS8hX1kNFS4Mjux0hJOK8rvcEmPecjdySYMb66nylAKGwCEE6WEQHmd1mUPgHwGQ0hWCwsQk13yCGPK5w6hYp5zYkFnvlC8hGmd4Ww+u97k6pfTGTUbJk14ujvcD9iUKQTTWYYjIIu5PmUux5bsZ0R4WFwdIe6+i6rBLAsPKgAySVKPRK+oRw== mdrfckr">>.ssh/authorized_keys && chmod -R go= ~/.ssh && cd ~` |
| **Download Attempts** | a8460f446be540410004b1a8db4083773fa46f7fe76fa84219c93daa1669f8f2 |
| **TTPs (MITRE)** | T1021.004 · T1078 · T1105 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-11-30 01:25:39` | `cowrie.session.connect` |
| `2026-11-30 01:25:39` | `cowrie.client.version` |
| `2026-11-30 01:25:39` | `cowrie.client.kex` |
| `2026-11-30 01:25:40` | `cowrie.login.success` |
| `2026-11-30 01:25:41` | `cowrie.session.params` |
| `2026-11-30 01:25:41` | `cowrie.command.input` |
| `2026-11-30 01:25:41` | `cowrie.command.failed` |
| `2026-11-30 01:25:41` | `cowrie.log.closed` |
| `2026-11-30 01:25:41` | `cowrie.session.params` |
| `2026-11-30 01:25:41` | `cowrie.command.input` |
| `2026-11-30 01:25:41` | `cowrie.session.file_download` |
| `2026-11-30 01:25:41` | `cowrie.log.closed` |
| `2026-11-30 01:25:59` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `165.154.207[.]2` to AbuseIPDB if not already reported
- [ ] Block `165.154.207[.]2` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Submit download hash(es) to VirusTotal
- [ ] Run Tool 31 malware analyzer on captured payload(s)
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-415a3913f781

| Field | Detail |
|---|---|
| **Source IP** | `165.154.207[.]2` |
| **First Seen** | 2026-11-30 01:25 |
| **Last Seen** | 2026-11-30 01:25 |
| **Session Duration** | 0s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-11-30 01:25:43` | `cowrie.session.connect` |
| `2026-11-30 01:25:43` | `cowrie.client.version` |
| `2026-11-30 01:25:43` | `cowrie.client.kex` |
| `2026-11-30 01:25:43` | `cowrie.login.success` |
| `2026-11-30 01:25:43` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `165.154.207[.]2` to AbuseIPDB if not already reported
- [ ] Block `165.154.207[.]2` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-7631825a0506

| Field | Detail |
|---|---|
| **Source IP** | `196.189.124[.]195` |
| **First Seen** | 2026-11-30 01:42 |
| **Last Seen** | 2026-11-30 01:42 |
| **Session Duration** | 14s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `cd ~; chattr -ia .ssh; lockr -ia .ssh, cd ~ && rm -rf .ssh && mkdir .ssh && echo "ssh-rsa AAAAB3NzaC1yc2EAAAABJQAAAQEArDp4cun2lhr4KUhBGE7VvAcwdli2a8dbnrTOrbMz1+5O73fcBOx8NVbUT0bUanUV9tJ2/9p7+vD0EpZ3Tz/+0kX34uAx1RV/75GVOmNx+9EuWOnvNoaJe0QXxziIg9eLBHpgLMuakb5+BgTFB+rKJAw9u9FSTDengvS8hX1kNFS4Mjux0hJOK8rvcEmPecjdySYMb66nylAKGwCEE6WEQHmd1mUPgHwGQ0hWCwsQk13yCGPK5w6hYp5zYkFnvlC8hGmd4Ww+u97k6pfTGTUbJk14ujvcD9iUKQTTWYYjIIu5PmUux5bsZ0R4WFwdIe6+i6rBLAsPKgAySVKPRK+oRw== mdrfckr">>.ssh/authorized_keys && chmod -R go= ~/.ssh && cd ~` |
| **Download Attempts** | a8460f446be540410004b1a8db4083773fa46f7fe76fa84219c93daa1669f8f2 |
| **TTPs (MITRE)** | T1021.004 · T1078 · T1105 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-11-30 01:42:22` | `cowrie.session.connect` |
| `2026-11-30 01:42:22` | `cowrie.client.version` |
| `2026-11-30 01:42:22` | `cowrie.client.kex` |
| `2026-11-30 01:42:23` | `cowrie.login.success` |
| `2026-11-30 01:42:24` | `cowrie.session.params` |
| `2026-11-30 01:42:24` | `cowrie.command.input` |
| `2026-11-30 01:42:24` | `cowrie.command.failed` |
| `2026-11-30 01:42:24` | `cowrie.log.closed` |
| `2026-11-30 01:42:25` | `cowrie.session.params` |
| `2026-11-30 01:42:25` | `cowrie.command.input` |
| `2026-11-30 01:42:25` | `cowrie.session.file_download` |
| `2026-11-30 01:42:25` | `cowrie.log.closed` |
| `2026-11-30 01:42:37` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `196.189.124[.]195` to AbuseIPDB if not already reported
- [ ] Block `196.189.124[.]195` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Submit download hash(es) to VirusTotal
- [ ] Run Tool 31 malware analyzer on captured payload(s)
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-0ec3198ffeb9

| Field | Detail |
|---|---|
| **Source IP** | `196.189.124[.]195` |
| **First Seen** | 2026-11-30 01:42 |
| **Last Seen** | 2026-11-30 01:42 |
| **Session Duration** | 1s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-11-30 01:42:33` | `cowrie.session.connect` |
| `2026-11-30 01:42:33` | `cowrie.client.version` |
| `2026-11-30 01:42:33` | `cowrie.client.kex` |
| `2026-11-30 01:42:34` | `cowrie.login.success` |
| `2026-11-30 01:42:34` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `196.189.124[.]195` to AbuseIPDB if not already reported
- [ ] Block `196.189.124[.]195` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### Additional priority cases (62) — compact view

| Case | Severity | Source IP | First Seen | Auth | Cmds | DL | TTPs |
|---|---|---|---|---|---|---|---|
| IR-bc693ba5d1cc | HIGH | `186.96.158[.]180` | 2026-11-30 01:42 | Y | 2 | 1 | `T1021.004 · T1078 · T1105` |
| IR-cd592eb42a0b | HIGH | `186.96.158[.]180` | 2026-11-30 01:42 | Y | 0 | 0 | `T1078 · T1592` |
| IR-880c02fd6cfe | HIGH | `112.197.2[.]116` | 2026-11-30 01:43 | Y | 1 | 0 | `T1078 · T1592` |
| IR-af1d1e0d0b8a | HIGH | `78.128.112[.]74` | 2026-11-30 01:44 | Y | 1 | 0 | `T1078 · T1592` |
| IR-4989bdc8e815 | HIGH | `183.91.11[.]36` | 2026-11-30 01:45 | Y | 2 | 1 | `T1021.004 · T1078 · T1105` |
| IR-c0f885fbb755 | HIGH | `183.91.11[.]36` | 2026-11-30 01:46 | Y | 0 | 0 | `T1078 · T1592` |
| IR-24b8ac474609 | HIGH | `80.94.92[.]55` | 2026-11-30 01:51 | Y | 0 | 0 | `T1078 · T1592` |
| IR-06c850fb3e07 | HIGH | `209.99.190[.]215` | 2026-11-30 02:00 | Y | 1 | 0 | `T1078 · T1592` |
| IR-ada308ae3ba0 | HIGH | `195.178.110[.]78` | 2026-11-30 02:02 | Y | 0 | 0 | `T1078` |
| IR-82a66d68d32b | HIGH | `193.47.62[.]153` | 2026-11-30 02:02 | Y | 1 | 0 | `T1078 · T1592` |
| IR-3a78c6e4c7aa | HIGH | `216.218.206[.]69` | 2026-11-30 02:05 | Y | 3 | 0 | `T1078` |
| IR-8a0bc90f4554 | HIGH | `66.116.253[.]148` | 2026-11-30 02:17 | Y | 2 | 1 | `T1021.004 · T1078 · T1105` |
| IR-83287027f070 | HIGH | `66.116.253[.]148` | 2026-11-30 02:17 | Y | 0 | 0 | `T1078 · T1592` |
| IR-05b2240d85ea | HIGH | `35.206.177[.]22` | 2026-11-30 02:21 | Y | 3 | 0 | `T1078` |
| IR-86c2300c34c5 | HIGH | `77.90.185[.]29` | 2026-11-30 02:22 | Y | 0 | 0 | `T1078 · T1592` |
| IR-0e0012b85803 | HIGH | `165.154.199[.]223` | 2026-11-30 02:23 | Y | 0 | 0 | `T1078 · T1592` |
| IR-4893c031a974 | HIGH | `118.122.73[.]105` | 2026-11-30 02:32 | Y | 1 | 0 | `T1021.004 · T1078 · T1592` |
| IR-a0f3e42bebe5 | HIGH | `118.122.73[.]105` | 2026-11-30 02:32 | Y | 0 | 0 | `T1078 · T1592` |
| IR-85ecff9986f8 | HIGH | `35.206.153[.]174` | 2026-11-30 02:34 | Y | 3 | 0 | `T1078` |
| IR-75623f099036 | HIGH | `160.119.66[.]206` | 2026-11-30 02:44 | Y | 6 | 0 | `T1059.004 · T1078 · T1105` |
| IR-e6284b946bc8 | HIGH | `35.206.152[.]188` | 2026-11-30 02:55 | Y | 3 | 0 | `T1078` |
| IR-5c347d66655e | HIGH | `35.206.160[.]252` | 2026-11-30 03:15 | Y | 0 | 0 | `T1078 · T1592` |
| IR-db0dceed97fb | HIGH | `176.53.159[.]196` | 2026-11-30 03:21 | Y | 0 | 0 | `T1078 · T1592` |
| IR-6ea49fee9245 | HIGH | `35.210.246[.]75` | 2026-11-30 03:38 | Y | 0 | 0 | `T1078 · T1592` |
| IR-a5c3dccc6195 | HIGH | `209.99.190[.]215` | 2026-11-30 04:00 | Y | 1 | 0 | `T1078 · T1592` |
| IR-dc0cd17f0141 | HIGH | `195.178.110[.]228` | 2026-11-30 04:09 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-57897249ffaf | HIGH | `195.178.110[.]228` | 2026-11-30 04:11 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-f693e89b7f8e | HIGH | `195.178.110[.]228` | 2026-11-30 04:12 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-a421c3b3d712 | HIGH | `195.178.110[.]228` | 2026-11-30 04:14 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-5858845b4121 | HIGH | `195.178.110[.]228` | 2026-11-30 04:15 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-1f3113db0391 | HIGH | `185.143.197[.]45` | 2026-11-30 04:16 | Y | 2 | 1 | `T1021.004 · T1078 · T1105` |
| IR-ad17fded2892 | HIGH | `185.143.197[.]45` | 2026-11-30 04:16 | Y | 0 | 0 | `T1078 · T1592` |
| IR-79e8ccb68623 | HIGH | `195.178.110[.]228` | 2026-11-30 04:16 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-eed1e4110746 | HIGH | `95.255.158[.]96` | 2026-11-30 04:17 | Y | 2 | 1 | `T1021.004 · T1078 · T1105` |
| IR-fc6067e44813 | HIGH | `95.255.158[.]96` | 2026-11-30 04:17 | Y | 0 | 0 | `T1078 · T1592` |
| IR-82c6c496f9fb | HIGH | `195.178.110[.]78` | 2026-11-30 04:18 | Y | 0 | 0 | `T1078` |
| IR-200c1d091a7a | HIGH | `195.178.110[.]228` | 2026-11-30 04:18 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-edf5809c22a2 | HIGH | `195.178.110[.]228` | 2026-11-30 04:19 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-40b8aeae796d | HIGH | `195.178.110[.]228` | 2026-11-30 04:21 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-9b57145252ab | HIGH | `202.141.230[.]246` | 2026-11-30 04:22 | Y | 0 | 0 | `T1078 · T1592` |
| IR-c2dec46d7d4c | HIGH | `195.178.110[.]228` | 2026-11-30 04:22 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-b3a1c024ea81 | HIGH | `195.178.110[.]228` | 2026-11-30 04:24 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-475c484d1cf9 | HIGH | `138.226.239[.]234` | 2026-11-30 04:24 | Y | 0 | 0 | `T1078 · T1592` |
| IR-8c4d1940f114 | HIGH | `77.90.185[.]29` | 2026-11-30 04:24 | Y | 0 | 0 | `T1078 · T1592` |
| IR-0aa4ccede364 | HIGH | `195.178.110[.]228` | 2026-11-30 04:25 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-e5ee07ceb1e9 | HIGH | `195.178.110[.]228` | 2026-11-30 04:26 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-dd8129687cc4 | HIGH | `195.178.110[.]228` | 2026-11-30 04:28 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-5774ccf0a24d | HIGH | `195.178.110[.]228` | 2026-11-30 04:29 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-aac68be9251f | HIGH | `195.178.110[.]228` | 2026-11-30 04:32 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-3858c7ab4ec9 | HIGH | `195.178.110[.]228` | 2026-11-30 04:33 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-671c35019a12 | HIGH | `195.178.110[.]228` | 2026-11-30 04:35 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-db77ee3a98fd | HIGH | `195.178.110[.]228` | 2026-11-30 04:36 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-7e6a23968eb7 | HIGH | `195.178.110[.]228` | 2026-11-30 04:37 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-d80939532358 | HIGH | `195.178.110[.]228` | 2026-11-30 04:39 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-b1b634d8156a | HIGH | `195.178.110[.]228` | 2026-11-30 04:40 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-8100e97c4560 | HIGH | `195.178.110[.]228` | 2026-11-30 04:42 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-4bc1dd1d3936 | HIGH | `195.178.110[.]228` | 2026-11-30 04:43 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-1d4977fa89a6 | HIGH | `195.178.110[.]228` | 2026-11-30 04:44 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-1dfe6dd9f5df | HIGH | `195.178.110[.]228` | 2026-11-30 04:46 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-6da8837a443e | HIGH | `195.178.110[.]228` | 2026-11-30 04:47 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-5e11e6d80ad5 | HIGH | `195.178.110[.]228` | 2026-11-30 04:48 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-d2f1bbb75224 | HIGH | `195.178.110[.]228` | 2026-11-30 04:49 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |

---

## 📡 Reconnaissance Activity — Grouped by Source IP

> Repeated connect/close sessions with no auth success, commands, or downloads.
> Grouped within a 120-minute window per IP to reduce noise.

| IP | Sessions | First Seen | Last Seen | Duration | Login Attempts | TTPs | Severity |
|---|---|---|---|---|---|---|---|
| `139.19.117[.]129` | **2** | 2026-11-30 00:24 | 2026-11-30 02:24 | 0m | 4 | `T1110.001 · T1592` | 🟢 LOW |
| `188.166.223[.]22` | **2** | 2026-11-30 02:21 | 2026-11-30 04:03 | 1m | 0 | `T1592` | 🟢 LOW |
| `195.178.110[.]78` | **2** | 2026-11-30 00:28 | 2026-11-30 02:02 | 0m | 2 | `T1110.001` | 🟢 LOW |
| `103.103.88[.]131` | 1 | 2026-11-30 04:54 | 2026-11-30 04:54 | 0s | 0 | `T1592` | 🟢 LOW |
| `104.234.41[.]32` | 1 | 2026-11-30 03:45 | 2026-11-30 03:45 | 0s | 0 | `T1592` | 🟢 LOW |
| `130.12.182[.]98` | 1 | 2026-11-30 03:47 | 2026-11-30 03:47 | 28s | 0 | `T1592` | 🟢 LOW |
| `137.184.5[.]188` | 1 | 2026-11-30 04:28 | 2026-11-30 04:28 | 44s | 0 | `T1592` | 🟢 LOW |
| `142.93.207[.]61` | 1 | 2026-11-30 03:45 | 2026-11-30 03:45 | 0s | 0 | `T1592` | 🟢 LOW |
| `151.243.11[.]133` | 1 | 2026-11-30 02:55 | 2026-11-30 02:55 | 3s | 0 | `T1592` | 🟢 LOW |
| `151.243.11[.]184` | 1 | 2026-11-30 03:15 | 2026-11-30 03:15 | 3s | 0 | `T1592` | 🟢 LOW |
| `154.57.216[.]142` | 1 | 2026-11-30 00:21 | 2026-11-30 00:21 | 1s | 0 | `T1592` | 🟢 LOW |
| `165.154.207[.]2` | 1 | 2026-11-30 01:25 | 2026-11-30 01:25 | 0s | 0 | `T1592` | 🟢 LOW |
| `165.22.105[.]175` | 1 | 2026-11-30 00:03 | 2026-11-30 00:05 | 113s | 0 | `T1592` | 🟢 LOW |
| `172.236.228[.]115` | 1 | 2026-11-30 03:29 | 2026-11-30 03:29 | 0s | 0 | `T1592` | 🟢 LOW |
| `184.105.139[.]70` | 1 | 2026-11-30 01:31 | 2026-11-30 01:31 | 0s | 0 | `T1592` | 🟢 LOW |
| `188.166.223[.]22` | 1 | 2026-11-30 00:03 | 2026-11-30 00:04 | 45s | 0 | `T1592` | 🟢 LOW |
| `188.18.77[.]184` | 1 | 2026-11-30 02:34 | 2026-11-30 02:35 | 12s | 0 | `T1592` | 🟢 LOW |
| `195.178.110[.]228` | 1 | 2026-11-30 04:08 | 2026-11-30 04:08 | 3s | 1 | `T1110.001 · T1592` | 🟢 LOW |
| `195.178.110[.]78` | 1 | 2026-11-30 04:18 | 2026-11-30 04:18 | 1s | 1 | `T1110.001` | 🟢 LOW |
| `195.96.139[.]227` | 1 | 2026-11-30 00:13 | 2026-11-30 00:13 | 1s | 0 | `T1592` | 🟢 LOW |
| `209.99.187[.]10` | 1 | 2026-11-30 02:09 | 2026-11-30 02:11 | 120s | 0 | `T1592` | 🟢 LOW |
| `218.78.140[.]242` | 1 | 2026-11-30 00:07 | 2026-11-30 00:07 | 0s | 0 | `T1592` | 🟢 LOW |
| `220.82.215[.]158` | 1 | 2026-11-30 00:44 | 2026-11-30 00:45 | 25s | 0 | `T1592` | 🟢 LOW |
| `23.132.164[.]233` | 1 | 2026-11-30 01:14 | 2026-11-30 01:14 | 30s | 0 | `T1592` | 🟢 LOW |
| `3.91.220[.]193` | 1 | 2026-11-30 01:20 | 2026-11-30 01:20 | 2s | 0 | `T1592` | 🟢 LOW |
| `35.206.152[.]188` | 1 | 2026-11-30 02:55 | 2026-11-30 02:55 | 0s | 0 | `T1592` | 🟢 LOW |
| `35.206.153[.]174` | 1 | 2026-11-30 02:34 | 2026-11-30 02:34 | 0s | 0 | `T1592` | 🟢 LOW |
| `35.206.160[.]252` | 1 | 2026-11-30 03:15 | 2026-11-30 03:15 | 2s | 0 | `T1592` | 🟢 LOW |
| `35.206.177[.]22` | 1 | 2026-11-30 02:21 | 2026-11-30 02:21 | 0s | 0 | `T1592` | 🟢 LOW |
| `35.210.246[.]75` | 1 | 2026-11-30 03:38 | 2026-11-30 03:38 | 3s | 0 | `T1592` | 🟢 LOW |
| `35.210.69[.]247` | 1 | 2026-11-30 04:09 | 2026-11-30 04:09 | 0s | 0 | `T1592` | 🟢 LOW |
| `39.152.176[.]56` | 1 | 2026-11-30 00:04 | 2026-11-30 00:05 | 19s | 0 | `T1592` | 🟢 LOW |
| `43.167.253[.]83` | 1 | 2026-11-30 00:20 | 2026-11-30 00:20 | 1s | 0 | `T1592` | 🟢 LOW |
| `45.148.10[.]183` | 1 | 2026-11-30 03:18 | 2026-11-30 03:18 | 0s | 0 | `T1592` | 🟢 LOW |
| `45.249.245[.]55` | 1 | 2026-11-30 00:56 | 2026-11-30 00:56 | 15s | 0 | `T1592` | 🟢 LOW |
| `45.79.207[.]110` | 1 | 2026-11-30 01:42 | 2026-11-30 01:42 | 2s | 0 | `T1592` | 🟢 LOW |
| `45.85.65[.]74` | 1 | 2026-11-30 01:51 | 2026-11-30 01:51 | 12s | 0 | `T1592` | 🟢 LOW |
| `59.29.75[.]107` | 1 | 2026-11-30 04:50 | 2026-11-30 04:50 | 25s | 0 | `T1592` | 🟢 LOW |
| `59.3.218[.]15` | 1 | 2026-11-30 03:38 | 2026-11-30 03:38 | 23s | 0 | `T1592` | 🟢 LOW |
| `61.84.246[.]193` | 1 | 2026-11-30 00:43 | 2026-11-30 00:43 | 23s | 0 | `T1592` | 🟢 LOW |
| `61.84.246[.]193` | 1 | 2026-11-30 03:38 | 2026-11-30 03:38 | 26s | 0 | `T1592` | 🟢 LOW |
| `61.85.22[.]19` | 1 | 2026-11-30 02:12 | 2026-11-30 02:13 | 19s | 0 | `T1592` | 🟢 LOW |
| `62.60.130[.]148` | 1 | 2026-11-30 01:07 | 2026-11-30 01:07 | 0s | 0 | `T1592` | 🟢 LOW |
| `64.62.197[.]211` | 1 | 2026-11-30 02:24 | 2026-11-30 02:24 | 4s | 0 | `T1592` | 🟢 LOW |
| `64.62.197[.]32` | 1 | 2026-11-30 00:27 | 2026-11-30 00:28 | 2s | 0 | `T1592` | 🟢 LOW |
| `66.116.253[.]148` | 1 | 2026-11-30 02:17 | 2026-11-30 02:17 | 1s | 0 | `T1592` | 🟢 LOW |
| `66.240.223[.]214` | 1 | 2026-11-30 03:28 | 2026-11-30 03:28 | 10s | 0 | `T1592` | 🟢 LOW |
| `74.82.47[.]2` | 1 | 2026-11-30 01:31 | 2026-11-30 01:31 | 0s | 0 | `T1592` | 🟢 LOW |
| `77.239.124[.]130` | 1 | 2026-11-30 04:16 | 2026-11-30 04:16 | 0s | 0 | `T1592` | 🟢 LOW |
| `78.128.112[.]74` | 1 | 2026-11-30 01:44 | 2026-11-30 01:44 | 6s | 0 | `T1592` | 🟢 LOW |
| `78.128.114[.]162` | 1 | 2026-11-30 02:52 | 2026-11-30 02:52 | 1s | 0 | `T1592` | 🟢 LOW |
| `80.94.92[.]55` | 1 | 2026-11-30 01:36 | 2026-11-30 01:36 | 10s | 0 | `T1592` | 🟢 LOW |
| `85.155.15[.]188` | 1 | 2026-11-30 02:17 | 2026-11-30 02:18 | 10s | 0 | `T1592` | 🟢 LOW |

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
| `104.234.41[.]32` | BR | Internet Utilities NA LLC | **100** ⚠️ | 9 |
| `80.94.95[.]118` | RO | UNMANAGED LTD | **100** ⚠️ | 0 |
| `139.19.117[.]129` | DE | Max-Planck-Institut fuer Informatik | **100** ⚠️ | 50 |
| `165.22.105[.]175` | SG | DigitalOcean, LLC | **100** ⚠️ | 10 |
| `220.82.215[.]158` | KR | Jeonbukbonbujang | **100** ⚠️ | 24 |
| `195.96.139[.]227` | GB | Driftnet Ltd | **100** ⚠️ | 22 |
| `45.249.245[.]55` | HK | UCLOUD INFORMATION TECHNOLOGY (HK) LIMITED | **100** ⚠️ | 19 |
| `45.79.207[.]110` | US | Linode | **100** ⚠️ | 50 |
| `185.143.197[.]45` | AZ | AzInTelecom LLC | **100** ⚠️ | 50 |
| `195.178.110[.]228` | NL | TECHOFF SRV LIMITED | **100** ⚠️ | 50 |

---

## 🎯 Top TTPs Observed (MITRE ATT&CK)

| TTP ID | Count |
|---|---|
| [T1592](https://attack.mitre.org/techniques/T1592) | 106 |
| [T1078](https://attack.mitre.org/techniques/T1078) | 90 |
| [T1059.004](https://attack.mitre.org/techniques/T1059/004) | 30 |
| [T1021.004](https://attack.mitre.org/techniques/T1021/004) | 15 |
| [T1105](https://attack.mitre.org/techniques/T1105) | 15 |

---

## 🔕 False Positive Summary (25 filtered)

| Reason | Count |
|---|---|
| AbuseIPDB score 0 below threshold 25 | 10 |
| AbuseIPDB score 15 below threshold 25 | 1 |
| AbuseIPDB score 19 below threshold 25 | 2 |
| AbuseIPDB score 4 below threshold 25 | 1 |
| Mass-scanner pattern: no commands, no downloads, ≤2 login attempts | 11 |

> FP threshold: AbuseIPDB score < 25. Known scanner ISPs auto-filtered.

---

## ⚙️ Pipeline Health

| Tool | Role | Status |
|---|---|---|
| Tool 05  | Network Monitor (port 2222) | ✅ HEALTHY |
| Tool 26  | Incident Timeline Generator | ✅ 168 cases |
| Tool 34  | Credential Extractor        | ✅ 359 attempts |
| Tool 35  | SSH Fingerprint Aggregator  | ✅ 23 fingerprints |
| Tool 36  | Command Clustering          | ✅ 39 clusters |
| Tool 27  | Threat Intel Feeder         | ✅ 96 IPs enriched |
| Tool 29  | False Positive Tracker      | ✅ 25 filtered (14.9%) |
| Tool 30  | Metric Exporter             | ✅ stats.json written |
| Tool 30b | ASN Clustering              | ✅ 45 ASNs |
| Tool 31  | Malware Analyzer            | ✅ 49 files |
| Tool 33  | YARA Classifier             | ✅ 39 classified |
| Tool 28  | SOC Handover Report         | ✅ This report (v2.2) |

> **Report grouping:** 87 priority case(s) shown individually · 53 recon entry/entries in table (3 group(s) consolidating 6 session(s)).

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
_Report time: 2026-11-30T05:02:27Z_
