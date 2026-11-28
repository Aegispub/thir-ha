# 🛡 THIR · SOC Shift Handover Report

| Field | Value |
|---|---|
| **Report Date** | 2026-11-28 |
| **Generated At** | 2026-11-28T19:18:39Z |
| **Shift Time** | 19:18 UTC |
| **Honeypot Status** | ✅ HEALTHY |
| **Source** | Cowrie SSH Honeypot · Oracle Cloud HA · Port 2222 |

---

## 📊 Executive Summary

| Metric | Value |
|---|---|
| Total Sessions Captured | **406** |
| Confirmed Threats | **360** |
| False Positives Filtered | **46** (11.3%) |
| Unique Attacker IPs | **160** |
| Countries of Origin | **41** |
| High Severity Cases | **267** |
| Medium Severity Cases | **1** |
| Low Severity Cases | **138** |
| Malware Samples Analyzed | **9** HIGH · **26** MED · 0 empty upload attempt(s) |

---

## 🔑 Credential Intelligence

| Metric | Value |
|---|---|
| Total Auth Attempts | **15836** |
| Unique Credential Pairs | **15365** |
| Unique Usernames | **36** |
| Unique Passwords | **15171** |
| Successful Auth Pairs | **15767** |

**Top Usernames:**

| Username | Attempts |
|---|---|
| `root` | 15123 |
| `ubuntu` | 557 |
| `support` | 32 |
| `rootssssss23424123123` | 28 |
| `admin` | 23 |

**Top Passwords:**

| Password | Attempts |
|---|---|
| `root3245gs5662d34111111111` | 53 |
| `rootssssss23424123123` | 28 |
| `support` | 27 |
| `123456` | 11 |
| `password` | 8 |

**Top Credential Pairs:**

| Username | Password | Attempts |
|---|---|---|
| `root` | `root3245gs5662d34111111111` | 42 |
| `rootssssss23424123123` | `rootssssss23424123123` | 28 |
| `support` | `support` | 26 |
| `root` | `123456` | 5 |
| `root` | `` | 4 |

**⚠️ Successful Auth Pairs (Priority — cross-reference with IR cases):**

| Username | Password | Source IP | Timestamp |
|---|---|---|---|
| `root` | `abc$123` | `20.229.185.186` | 2026-11-28T04:55:15 |
| `rootssssss23424123123` | `rootssssss23424123123` | `20.229.185.186` | 2026-11-28T04:55:17 |
| `root` | `root3245gs5662d34111111111` | `20.229.185.186` | 2026-11-28T04:55:24 |
| `ubuntu` | `Changeme1234` | `10.0.0.73` | 2026-11-28T04:57:19 |
| `ubuntu` | `@admin` | `177.75.235.46` | 2026-11-28T04:58:06 |
| `ubuntu` | `@admin` | `10.0.0.73` | 2026-11-28T05:00:25 |
| `root` | `Pass!@#123` | `163.52.135.28` | 2026-11-28T05:00:32 |
| `ubuntu` | `P@ssw0rd@1` | `177.75.235.46` | 2026-11-28T05:01:14 |
| `testtest` | `123` | `154.83.196.237` | 2026-11-28T05:02:43 |
| `rootssssss23424123123` | `rootssssss23424123123` | `154.83.196.237` | 2026-11-28T05:02:46 |
| `testtest` | `root3245gs5662d34111111111` | `154.83.196.237` | 2026-11-28T05:02:51 |
| `ubuntu` | `P@ssw0rd@1` | `10.0.0.73` | 2026-11-28T05:03:30 |
| `ubuntu` | `123!@#asd` | `177.75.235.46` | 2026-11-28T05:04:16 |
| `ubuntu` | `123!@#asd` | `10.0.0.73` | 2026-11-28T05:06:33 |
| `oratest` | `password` | `103.26.136.20` | 2026-11-28T05:06:38 |
| `rootssssss23424123123` | `rootssssss23424123123` | `103.26.136.20` | 2026-11-28T05:06:42 |
| `oratest` | `root3245gs5662d34111111111` | `103.26.136.20` | 2026-11-28T05:06:50 |
| `ubuntu` | `Q1w2e3r4t5` | `177.75.235.46` | 2026-11-28T05:07:16 |
| `ubuntu` | `Q1w2e3r4t5` | `10.0.0.73` | 2026-11-28T05:09:36 |
| `ubuntu` | `qazwsx123` | `177.75.235.46` | 2026-11-28T05:10:24 |
_… 15747 more successful pair(s) in credentials.json_

---

## 🖥 SSH Fingerprint Intelligence

| Metric | Value |
|---|---|
| Total Sessions Parsed | **406** |
| Sessions with Fingerprint | **17** |
| Unique HASSH Fingerprints | **17** |

**Client Family Distribution:**

| Client Family | Sessions |
|---|---|
| Go SSH scanner | 166 |
| libssh | 113 |
| Unknown | 5 |
| OpenSSH | 1 |
| PuTTY | 1 |

**⚠️ Botnet/Scanner KEX Signatures Detected:**

| HASSH | Signature | Sessions | IPs |
|---|---|---|---|
| `2ec37a7cc8da...` | Mirai/variant | 124 | 3 |
| `f555226df196...` | Mirai/variant | 62 | 32 |
| `03a80b21afa8...` | Modern SSH client | 44 | 18 |
| `98ddc5604ef6...` | Modern SSH client | 18 | 3 |
| `eff4c24daffc...` | Modern SSH client | 8 | 1 |

**Top Fingerprints:**

| HASSH | Client | Sessions | IPs | Botnet Sig |
|---|---|---|---|---|
| `2ec37a7cc8da...` | Go SSH scanner | 124 | 3 | Mirai/variant |
| `f555226df196...` | libssh | 62 | 32 | Mirai/variant |
| `03a80b21afa8...` | libssh | 44 | 18 | Modern SSH client |
| `98ddc5604ef6...` | Go SSH scanner | 18 | 3 | Modern SSH client |
| `eff4c24daffc...` | Go SSH scanner | 8 | 1 | Modern SSH client |
| `95420f9d932d...` | libssh | 5 | 5 | — |
| `16443846184e...` | Go SSH scanner | 5 | 3 | Generic scanner |
| `e54ef3ec27fe...` | Go SSH scanner | 5 | 5 | Generic scanner |

---

## ⚔️ Attack Campaign Intelligence

| Metric | Value |
|---|---|
| Total Command Clusters | **136** |
| Campaign Clusters | **7** |
| Highest Severity | **HIGH** |

**Active Campaigns:**

| Campaign | Severity | Sessions | IPs | TTPs |
|---|---|---|---|---|
| **Mirai/IoT Botnet** | 🔴 HIGH | 3 | 1 | `T1105, T1083, T1140, T1059.004` |
| **Mirai/IoT Botnet** | 🔴 HIGH | 1 | 1 | `T1082, T1592, T1105, T1059.004` |
| **Mirai/IoT Botnet** | 🔴 HIGH | 1 | 1 | `T1082, T1592, T1105, T1059.004` |
| **Mirai/IoT Botnet** | 🔴 HIGH | 1 | 1 | `T1082, T1592, T1105, T1059.004` |
| **Mirai/IoT Botnet** | 🔴 HIGH | 1 | 1 | `T1082, T1592, T1105, T1059.004` |
| **Mirai/IoT Botnet** | 🔴 HIGH | 1 | 1 | `T1082, T1105, T1059.004` |
| **mdrfckr SSH Key Injection** | 🔴 HIGH | 61 | 44 | `T1021.004, T1078, T1070, T1140` |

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
cat /proc/mounts; /bin/busybox RVHQL
```
Source IPs: `103.90.39.142`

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
cat /proc/mounts; /bin/busybox OQGOP
```
Source IPs: `217.28.134.151`

---

## 🌐 ASN Cluster Intelligence

| Metric | Value |
|---|---|
| Total IPs Analysed | **160** |
| Unique ASNs | **86** |
| High-Risk ASNs | **65** |
| Anon Infrastructure ASNs | **0** |

**Top Attack ASNs:**

| ASN | Provider | IPs | Risk |
|---|---|---|---|
| `AS0` |  | 48 | HIGH |
| `AS4766` | Korea Telecom | 9 | HIGH |
| `AS396982` | Google LLC | 6 | HIGH |
| `AS8075` | Microsoft Corporation | 5 | HIGH |
| `AS25369` | Hydra Communications Ltd | 3 | HIGH |
| `AS63949` | Akamai Connected Cloud | 2 | HIGH |
| `AS28787` | Aztelekom LLC | 2 | LOW |
| `AS37963` | Hangzhou Alibaba Advertising Co.,Ltd. | 2 | HIGH |

---

---

## 🚨 Priority Cases — Immediate Attention (262)

> Cases with auth success, command execution, or file downloads.
> Each requires individual review. Never grouped.

### 🔴 HIGH · IR-aaf2d1de8f4f

| Field | Detail |
|---|---|
| **Source IP** | `20.229.185[.]186` |
| **First Seen** | 2026-11-28 04:55 |
| **Last Seen** | 2026-11-28 04:55 |
| **Session Duration** | 9s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `cd ~; chattr -ia .ssh; lockr -ia .ssh, cd ~ && rm -rf .ssh && mkdir .ssh && echo "ssh-rsa AAAAB3NzaC1yc2EAAAABJQAAAQEArDp4cun2lhr4KUhBGE7VvAcwdli2a8dbnrTOrbMz1+5O73fcBOx8NVbUT0bUanUV9tJ2/9p7+vD0EpZ3Tz/+0kX34uAx1RV/75GVOmNx+9EuWOnvNoaJe0QXxziIg9eLBHpgLMuakb5+BgTFB+rKJAw9u9FSTDengvS8hX1kNFS4Mjux0hJOK8rvcEmPecjdySYMb66nylAKGwCEE6WEQHmd1mUPgHwGQ0hWCwsQk13yCGPK5w6hYp5zYkFnvlC8hGmd4Ww+u97k6pfTGTUbJk14ujvcD9iUKQTTWYYjIIu5PmUux5bsZ0R4WFwdIe6+i6rBLAsPKgAySVKPRK+oRw== mdrfckr">>.ssh/authorized_keys && chmod -R go= ~/.ssh && cd ~` |
| **Download Attempts** | a8460f446be540410004b1a8db4083773fa46f7fe76fa84219c93daa1669f8f2 |
| **TTPs (MITRE)** | T1021.004 · T1078 · T1105 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-11-28 04:55:14` | `cowrie.session.connect` |
| `2026-11-28 04:55:14` | `cowrie.client.version` |
| `2026-11-28 04:55:15` | `cowrie.client.kex` |
| `2026-11-28 04:55:15` | `cowrie.login.success` |
| `2026-11-28 04:55:16` | `cowrie.session.params` |
| `2026-11-28 04:55:16` | `cowrie.command.input` |
| `2026-11-28 04:55:16` | `cowrie.command.failed` |
| `2026-11-28 04:55:16` | `cowrie.log.closed` |
| `2026-11-28 04:55:17` | `cowrie.session.params` |
| `2026-11-28 04:55:17` | `cowrie.command.input` |
| `2026-11-28 04:55:17` | `cowrie.session.file_download` |
| `2026-11-28 04:55:17` | `cowrie.log.closed` |
| `2026-11-28 04:55:24` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `20.229.185[.]186` to AbuseIPDB if not already reported
- [ ] Block `20.229.185[.]186` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Submit download hash(es) to VirusTotal
- [ ] Run Tool 31 malware analyzer on captured payload(s)
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-8217fac87c5a

| Field | Detail |
|---|---|
| **Source IP** | `20.229.185[.]186` |
| **First Seen** | 2026-11-28 04:55 |
| **Last Seen** | 2026-11-28 04:55 |
| **Session Duration** | 0s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-11-28 04:55:17` | `cowrie.session.connect` |
| `2026-11-28 04:55:17` | `cowrie.client.version` |
| `2026-11-28 04:55:17` | `cowrie.client.kex` |
| `2026-11-28 04:55:17` | `cowrie.login.success` |
| `2026-11-28 04:55:17` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `20.229.185[.]186` to AbuseIPDB if not already reported
- [ ] Block `20.229.185[.]186` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-529fec4804e6

| Field | Detail |
|---|---|
| **Source IP** | `177.75.235[.]46` |
| **First Seen** | 2026-11-28 04:57 |
| **Last Seen** | 2026-11-28 04:58 |
| **Session Duration** | 26s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `echo xsec` |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-11-28 04:57:51` | `cowrie.session.connect` |
| `2026-11-28 04:57:54` | `cowrie.client.version` |
| `2026-11-28 04:57:54` | `cowrie.client.kex` |
| `2026-11-28 04:58:06` | `cowrie.login.success` |
| `2026-11-28 04:58:14` | `cowrie.session.params` |
| `2026-11-28 04:58:14` | `cowrie.command.input` |
| `2026-11-28 04:58:17` | `cowrie.log.closed` |
| `2026-11-28 04:58:17` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `177.75.235[.]46` to AbuseIPDB if not already reported
- [ ] Block `177.75.235[.]46` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-c0e50a48c822

| Field | Detail |
|---|---|
| **Source IP** | `163.52.135[.]28` |
| **First Seen** | 2026-11-28 05:00 |
| **Last Seen** | 2026-11-28 05:00 |
| **Session Duration** | 19s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `echo xsec` |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-11-28 05:00:14` | `cowrie.session.connect` |
| `2026-11-28 05:00:14` | `cowrie.client.version` |
| `2026-11-28 05:00:31` | `cowrie.client.kex` |
| `2026-11-28 05:00:32` | `cowrie.login.success` |
| `2026-11-28 05:00:33` | `cowrie.session.params` |
| `2026-11-28 05:00:33` | `cowrie.command.input` |
| `2026-11-28 05:00:33` | `cowrie.log.closed` |
| `2026-11-28 05:00:33` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `163.52.135[.]28` to AbuseIPDB if not already reported
- [ ] Block `163.52.135[.]28` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-3db27ce0d134

| Field | Detail |
|---|---|
| **Source IP** | `154.83.196[.]237` |
| **First Seen** | 2026-11-28 05:02 |
| **Last Seen** | 2026-11-28 05:02 |
| **Session Duration** | 8s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `cd ~; chattr -ia .ssh; lockr -ia .ssh, cd ~ && rm -rf .ssh && mkdir .ssh && echo "ssh-rsa AAAAB3NzaC1yc2EAAAABJQAAAQEArDp4cun2lhr4KUhBGE7VvAcwdli2a8dbnrTOrbMz1+5O73fcBOx8NVbUT0bUanUV9tJ2/9p7+vD0EpZ3Tz/+0kX34uAx1RV/75GVOmNx+9EuWOnvNoaJe0QXxziIg9eLBHpgLMuakb5+BgTFB+rKJAw9u9FSTDengvS8hX1kNFS4Mjux0hJOK8rvcEmPecjdySYMb66nylAKGwCEE6WEQHmd1mUPgHwGQ0hWCwsQk13yCGPK5w6hYp5zYkFnvlC8hGmd4Ww+u97k6pfTGTUbJk14ujvcD9iUKQTTWYYjIIu5PmUux5bsZ0R4WFwdIe6+i6rBLAsPKgAySVKPRK+oRw== mdrfckr">>.ssh/authorized_keys && chmod -R go= ~/.ssh && cd ~` |
| **Download Attempts** | a8460f446be540410004b1a8db4083773fa46f7fe76fa84219c93daa1669f8f2 |
| **TTPs (MITRE)** | T1021.004 · T1078 · T1105 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-11-28 05:02:42` | `cowrie.session.connect` |
| `2026-11-28 05:02:42` | `cowrie.client.version` |
| `2026-11-28 05:02:42` | `cowrie.client.kex` |
| `2026-11-28 05:02:43` | `cowrie.login.success` |
| `2026-11-28 05:02:44` | `cowrie.session.params` |
| `2026-11-28 05:02:44` | `cowrie.command.input` |
| `2026-11-28 05:02:44` | `cowrie.command.failed` |
| `2026-11-28 05:02:44` | `cowrie.log.closed` |
| `2026-11-28 05:02:45` | `cowrie.session.params` |
| `2026-11-28 05:02:45` | `cowrie.command.input` |
| `2026-11-28 05:02:45` | `cowrie.session.file_download` |
| `2026-11-28 05:02:45` | `cowrie.log.closed` |
| `2026-11-28 05:02:51` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `154.83.196[.]237` to AbuseIPDB if not already reported
- [ ] Block `154.83.196[.]237` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Submit download hash(es) to VirusTotal
- [ ] Run Tool 31 malware analyzer on captured payload(s)
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-5e9a8b30aa3f

| Field | Detail |
|---|---|
| **Source IP** | `154.83.196[.]237` |
| **First Seen** | 2026-11-28 05:02 |
| **Last Seen** | 2026-11-28 05:02 |
| **Session Duration** | 0s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-11-28 05:02:45` | `cowrie.session.connect` |
| `2026-11-28 05:02:45` | `cowrie.client.version` |
| `2026-11-28 05:02:45` | `cowrie.client.kex` |
| `2026-11-28 05:02:46` | `cowrie.login.success` |
| `2026-11-28 05:02:46` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `154.83.196[.]237` to AbuseIPDB if not already reported
- [ ] Block `154.83.196[.]237` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-6f52b123b034

| Field | Detail |
|---|---|
| **Source IP** | `103.26.136[.]20` |
| **First Seen** | 2026-11-28 05:06 |
| **Last Seen** | 2026-11-28 05:06 |
| **Session Duration** | 13s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `cd ~; chattr -ia .ssh; lockr -ia .ssh, cd ~ && rm -rf .ssh && mkdir .ssh && echo "ssh-rsa AAAAB3NzaC1yc2EAAAABJQAAAQEArDp4cun2lhr4KUhBGE7VvAcwdli2a8dbnrTOrbMz1+5O73fcBOx8NVbUT0bUanUV9tJ2/9p7+vD0EpZ3Tz/+0kX34uAx1RV/75GVOmNx+9EuWOnvNoaJe0QXxziIg9eLBHpgLMuakb5+BgTFB+rKJAw9u9FSTDengvS8hX1kNFS4Mjux0hJOK8rvcEmPecjdySYMb66nylAKGwCEE6WEQHmd1mUPgHwGQ0hWCwsQk13yCGPK5w6hYp5zYkFnvlC8hGmd4Ww+u97k6pfTGTUbJk14ujvcD9iUKQTTWYYjIIu5PmUux5bsZ0R4WFwdIe6+i6rBLAsPKgAySVKPRK+oRw== mdrfckr">>.ssh/authorized_keys && chmod -R go= ~/.ssh && cd ~` |
| **Download Attempts** | a8460f446be540410004b1a8db4083773fa46f7fe76fa84219c93daa1669f8f2 |
| **TTPs (MITRE)** | T1021.004 · T1078 · T1105 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-11-28 05:06:37` | `cowrie.session.connect` |
| `2026-11-28 05:06:37` | `cowrie.client.version` |
| `2026-11-28 05:06:37` | `cowrie.client.kex` |
| `2026-11-28 05:06:38` | `cowrie.login.success` |
| `2026-11-28 05:06:39` | `cowrie.session.params` |
| `2026-11-28 05:06:39` | `cowrie.command.input` |
| `2026-11-28 05:06:39` | `cowrie.command.failed` |
| `2026-11-28 05:06:40` | `cowrie.log.closed` |
| `2026-11-28 05:06:40` | `cowrie.session.params` |
| `2026-11-28 05:06:40` | `cowrie.command.input` |
| `2026-11-28 05:06:41` | `cowrie.session.file_download` |
| `2026-11-28 05:06:41` | `cowrie.log.closed` |
| `2026-11-28 05:06:50` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `103.26.136[.]20` to AbuseIPDB if not already reported
- [ ] Block `103.26.136[.]20` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Submit download hash(es) to VirusTotal
- [ ] Run Tool 31 malware analyzer on captured payload(s)
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-c53d8fb9e28a

| Field | Detail |
|---|---|
| **Source IP** | `103.26.136[.]20` |
| **First Seen** | 2026-11-28 05:06 |
| **Last Seen** | 2026-11-28 05:06 |
| **Session Duration** | 1s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-11-28 05:06:41` | `cowrie.session.connect` |
| `2026-11-28 05:06:41` | `cowrie.client.version` |
| `2026-11-28 05:06:41` | `cowrie.client.kex` |
| `2026-11-28 05:06:42` | `cowrie.login.success` |
| `2026-11-28 05:06:43` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `103.26.136[.]20` to AbuseIPDB if not already reported
- [ ] Block `103.26.136[.]20` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-f24a5a56db49

| Field | Detail |
|---|---|
| **Source IP** | `80.94.92[.]234` |
| **First Seen** | 2026-11-28 05:30 |
| **Last Seen** | 2026-11-28 05:30 |
| **Session Duration** | 11s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-11-28 05:30:07` | `cowrie.session.connect` |
| `2026-11-28 05:30:08` | `cowrie.client.version` |
| `2026-11-28 05:30:08` | `cowrie.client.kex` |
| `2026-11-28 05:30:16` | `cowrie.login.success` |
| `2026-11-28 05:30:17` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `80.94.92[.]234` to AbuseIPDB if not already reported
- [ ] Block `80.94.92[.]234` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-6627c2de1bae

| Field | Detail |
|---|---|
| **Source IP** | `176.53.159[.]196` |
| **First Seen** | 2026-11-28 05:43 |
| **Last Seen** | 2026-11-28 05:43 |
| **Session Duration** | 0s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TCP Tunnel** | ⚠️ `cowrie.direct-tcpip` — port forwarding / proxy attempt |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-11-28 05:43:18` | `cowrie.session.connect` |
| `2026-11-28 05:43:18` | `cowrie.client.version` |
| `2026-11-28 05:43:18` | `cowrie.client.kex` |
| `2026-11-28 05:43:18` | `cowrie.login.success` |
| `2026-11-28 05:43:18` | `cowrie.direct-tcpip.request` |
| `2026-11-28 05:43:18` | `cowrie.direct-tcpip.data` |
| `2026-11-28 05:43:18` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `176.53.159[.]196` to AbuseIPDB if not already reported
- [ ] Block `176.53.159[.]196` at perimeter firewall / security group
- [ ] Investigate TCP tunnel target — port forwarding via honeypot
- [ ] Confirm tunnel target is not internal infrastructure
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-86601ed5300e

| Field | Detail |
|---|---|
| **Source IP** | `78.138.168[.]46` |
| **First Seen** | 2026-11-28 06:00 |
| **Last Seen** | 2026-11-28 06:00 |
| **Session Duration** | 7s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `cd ~; chattr -ia .ssh; lockr -ia .ssh, cd ~ && rm -rf .ssh && mkdir .ssh && echo "ssh-rsa AAAAB3NzaC1yc2EAAAABJQAAAQEArDp4cun2lhr4KUhBGE7VvAcwdli2a8dbnrTOrbMz1+5O73fcBOx8NVbUT0bUanUV9tJ2/9p7+vD0EpZ3Tz/+0kX34uAx1RV/75GVOmNx+9EuWOnvNoaJe0QXxziIg9eLBHpgLMuakb5+BgTFB+rKJAw9u9FSTDengvS8hX1kNFS4Mjux0hJOK8rvcEmPecjdySYMb66nylAKGwCEE6WEQHmd1mUPgHwGQ0hWCwsQk13yCGPK5w6hYp5zYkFnvlC8hGmd4Ww+u97k6pfTGTUbJk14ujvcD9iUKQTTWYYjIIu5PmUux5bsZ0R4WFwdIe6+i6rBLAsPKgAySVKPRK+oRw== mdrfckr">>.ssh/authorized_keys && chmod -R go= ~/.ssh && cd ~` |
| **Download Attempts** | a8460f446be540410004b1a8db4083773fa46f7fe76fa84219c93daa1669f8f2 |
| **TTPs (MITRE)** | T1021.004 · T1078 · T1105 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-11-28 06:00:25` | `cowrie.session.connect` |
| `2026-11-28 06:00:25` | `cowrie.client.version` |
| `2026-11-28 06:00:25` | `cowrie.client.kex` |
| `2026-11-28 06:00:25` | `cowrie.login.success` |
| `2026-11-28 06:00:26` | `cowrie.session.params` |
| `2026-11-28 06:00:26` | `cowrie.command.input` |
| `2026-11-28 06:00:26` | `cowrie.command.failed` |
| `2026-11-28 06:00:27` | `cowrie.log.closed` |
| `2026-11-28 06:00:27` | `cowrie.session.params` |
| `2026-11-28 06:00:27` | `cowrie.command.input` |
| `2026-11-28 06:00:27` | `cowrie.session.file_download` |
| `2026-11-28 06:00:27` | `cowrie.log.closed` |
| `2026-11-28 06:00:32` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `78.138.168[.]46` to AbuseIPDB if not already reported
- [ ] Block `78.138.168[.]46` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Submit download hash(es) to VirusTotal
- [ ] Run Tool 31 malware analyzer on captured payload(s)
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-92132b2d4347

| Field | Detail |
|---|---|
| **Source IP** | `78.138.168[.]46` |
| **First Seen** | 2026-11-28 06:00 |
| **Last Seen** | 2026-11-28 06:00 |
| **Session Duration** | 0s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-11-28 06:00:27` | `cowrie.session.connect` |
| `2026-11-28 06:00:27` | `cowrie.client.version` |
| `2026-11-28 06:00:28` | `cowrie.client.kex` |
| `2026-11-28 06:00:28` | `cowrie.login.success` |
| `2026-11-28 06:00:28` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `78.138.168[.]46` to AbuseIPDB if not already reported
- [ ] Block `78.138.168[.]46` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-ad33a5a60737

| Field | Detail |
|---|---|
| **Source IP** | `177.75.235[.]46` |
| **First Seen** | 2026-11-28 06:01 |
| **Last Seen** | 2026-11-28 06:01 |
| **Session Duration** | 22s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `echo xsec` |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-11-28 06:01:27` | `cowrie.session.connect` |
| `2026-11-28 06:01:30` | `cowrie.client.version` |
| `2026-11-28 06:01:30` | `cowrie.client.kex` |
| `2026-11-28 06:01:41` | `cowrie.login.success` |
| `2026-11-28 06:01:47` | `cowrie.session.params` |
| `2026-11-28 06:01:47` | `cowrie.command.input` |
| `2026-11-28 06:01:50` | `cowrie.log.closed` |
| `2026-11-28 06:01:50` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `177.75.235[.]46` to AbuseIPDB if not already reported
- [ ] Block `177.75.235[.]46` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-053b063a06ef

| Field | Detail |
|---|---|
| **Source IP** | `176.53.159[.]196` |
| **First Seen** | 2026-11-28 06:01 |
| **Last Seen** | 2026-11-28 06:01 |
| **Session Duration** | 0s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TCP Tunnel** | ⚠️ `cowrie.direct-tcpip` — port forwarding / proxy attempt |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-11-28 06:01:30` | `cowrie.session.connect` |
| `2026-11-28 06:01:30` | `cowrie.client.version` |
| `2026-11-28 06:01:30` | `cowrie.client.kex` |
| `2026-11-28 06:01:30` | `cowrie.login.success` |
| `2026-11-28 06:01:30` | `cowrie.direct-tcpip.request` |
| `2026-11-28 06:01:30` | `cowrie.direct-tcpip.data` |
| `2026-11-28 06:01:30` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `176.53.159[.]196` to AbuseIPDB if not already reported
- [ ] Block `176.53.159[.]196` at perimeter firewall / security group
- [ ] Investigate TCP tunnel target — port forwarding via honeypot
- [ ] Confirm tunnel target is not internal infrastructure
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-e11bb30724f8

| Field | Detail |
|---|---|
| **Source IP** | `163.52.135[.]28` |
| **First Seen** | 2026-11-28 06:05 |
| **Last Seen** | 2026-11-28 06:05 |
| **Session Duration** | 2s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `echo xsec` |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-11-28 06:05:51` | `cowrie.session.connect` |
| `2026-11-28 06:05:51` | `cowrie.client.version` |
| `2026-11-28 06:05:51` | `cowrie.client.kex` |
| `2026-11-28 06:05:52` | `cowrie.login.success` |
| `2026-11-28 06:05:53` | `cowrie.session.params` |
| `2026-11-28 06:05:53` | `cowrie.command.input` |
| `2026-11-28 06:05:53` | `cowrie.log.closed` |
| `2026-11-28 06:05:53` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `163.52.135[.]28` to AbuseIPDB if not already reported
- [ ] Block `163.52.135[.]28` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-336e86515021

| Field | Detail |
|---|---|
| **Source IP** | `43.167.165[.]156` |
| **First Seen** | 2026-11-28 06:09 |
| **Last Seen** | 2026-11-28 06:09 |
| **Session Duration** | 6s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `cd ~; chattr -ia .ssh; lockr -ia .ssh, cd ~ && rm -rf .ssh && mkdir .ssh && echo "ssh-rsa AAAAB3NzaC1yc2EAAAABJQAAAQEArDp4cun2lhr4KUhBGE7VvAcwdli2a8dbnrTOrbMz1+5O73fcBOx8NVbUT0bUanUV9tJ2/9p7+vD0EpZ3Tz/+0kX34uAx1RV/75GVOmNx+9EuWOnvNoaJe0QXxziIg9eLBHpgLMuakb5+BgTFB+rKJAw9u9FSTDengvS8hX1kNFS4Mjux0hJOK8rvcEmPecjdySYMb66nylAKGwCEE6WEQHmd1mUPgHwGQ0hWCwsQk13yCGPK5w6hYp5zYkFnvlC8hGmd4Ww+u97k6pfTGTUbJk14ujvcD9iUKQTTWYYjIIu5PmUux5bsZ0R4WFwdIe6+i6rBLAsPKgAySVKPRK+oRw== mdrfckr">>.ssh/authorized_keys && chmod -R go= ~/.ssh && cd ~` |
| **Download Attempts** | a8460f446be540410004b1a8db4083773fa46f7fe76fa84219c93daa1669f8f2 |
| **TTPs (MITRE)** | T1021.004 · T1078 · T1105 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-11-28 06:09:40` | `cowrie.session.connect` |
| `2026-11-28 06:09:40` | `cowrie.client.version` |
| `2026-11-28 06:09:40` | `cowrie.client.kex` |
| `2026-11-28 06:09:41` | `cowrie.login.success` |
| `2026-11-28 06:09:42` | `cowrie.session.params` |
| `2026-11-28 06:09:42` | `cowrie.command.input` |
| `2026-11-28 06:09:42` | `cowrie.command.failed` |
| `2026-11-28 06:09:43` | `cowrie.log.closed` |
| `2026-11-28 06:09:44` | `cowrie.session.params` |
| `2026-11-28 06:09:44` | `cowrie.command.input` |
| `2026-11-28 06:09:44` | `cowrie.session.file_download` |
| `2026-11-28 06:09:44` | `cowrie.log.closed` |
| `2026-11-28 06:09:47` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `43.167.165[.]156` to AbuseIPDB if not already reported
- [ ] Block `43.167.165[.]156` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Submit download hash(es) to VirusTotal
- [ ] Run Tool 31 malware analyzer on captured payload(s)
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-1f56df0de5aa

| Field | Detail |
|---|---|
| **Source IP** | `43.167.165[.]156` |
| **First Seen** | 2026-11-28 06:09 |
| **Last Seen** | 2026-11-28 06:09 |
| **Session Duration** | 1s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-11-28 06:09:44` | `cowrie.session.connect` |
| `2026-11-28 06:09:44` | `cowrie.client.version` |
| `2026-11-28 06:09:44` | `cowrie.client.kex` |
| `2026-11-28 06:09:45` | `cowrie.login.success` |
| `2026-11-28 06:09:45` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `43.167.165[.]156` to AbuseIPDB if not already reported
- [ ] Block `43.167.165[.]156` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-da4483a78afb

| Field | Detail |
|---|---|
| **Source IP** | `78.128.112[.]74` |
| **First Seen** | 2026-11-28 07:00 |
| **Last Seen** | 2026-11-28 07:00 |
| **Session Duration** | 2s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `echo 'SSH check'` |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-11-28 07:00:21` | `cowrie.session.connect` |
| `2026-11-28 07:00:21` | `cowrie.client.version` |
| `2026-11-28 07:00:21` | `cowrie.client.kex` |
| `2026-11-28 07:00:21` | `cowrie.login.success` |
| `2026-11-28 07:00:22` | `cowrie.session.params` |
| `2026-11-28 07:00:22` | `cowrie.command.input` |
| `2026-11-28 07:00:23` | `cowrie.log.closed` |
| `2026-11-28 07:00:23` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `78.128.112[.]74` to AbuseIPDB if not already reported
- [ ] Block `78.128.112[.]74` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-3172a236e140

| Field | Detail |
|---|---|
| **Source IP** | `195.178.110[.]227` |
| **First Seen** | 2026-11-28 07:41 |
| **Last Seen** | 2026-11-28 07:41 |
| **Session Duration** | 8s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_62d4167eaaf76899f85c483ecbd49b8b_small_control'"'"' '"'"'check_62d4167eaaf76899f85c483ecbd49b8b'"'"'', printf '\n%s|%s\n' 'check_62d4167eaaf76899f85c483ecbd49b8b_small_control' 'check_62d4167eaaf76899f85c483ecbd49b8b', sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_62d4167eaaf76899f85c483ecbd49b8b_small_math'"'"' "$((376*804+81))"', (376*804+81, printf '\n%s|%s\n' 'check_62d4167eaaf76899f85c483ecbd49b8b_small_math' ")"` |
| **TTPs (MITRE)** | T1059.004 · T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-11-28 07:41:32` | `cowrie.session.connect` |
| `2026-11-28 07:41:32` | `cowrie.client.version` |
| `2026-11-28 07:41:32` | `cowrie.client.kex` |
| `2026-11-28 07:41:34` | `cowrie.login.success` |
| `2026-11-28 07:41:36` | `cowrie.client.size` |
| `2026-11-28 07:41:37` | `cowrie.session.params` |
| `2026-11-28 07:41:38` | `cowrie.command.input` |
| `2026-11-28 07:41:38` | `cowrie.command.input` |
| `2026-11-28 07:41:38` | `cowrie.command.input` |
| `2026-11-28 07:41:38` | `cowrie.command.input` |
| `2026-11-28 07:41:38` | `cowrie.command.input` |
| `2026-11-28 07:41:38` | `cowrie.command.input` |
| `2026-11-28 07:41:38` | `cowrie.command.input` |
| `2026-11-28 07:41:38` | `cowrie.command.input` |
| `2026-11-28 07:41:38` | `cowrie.command.input` |
| … | _47 more event(s) — see ir_cases.json_ |

**Recommended Actions:**
- [ ] Submit `195.178.110[.]227` to AbuseIPDB if not already reported
- [ ] Block `195.178.110[.]227` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-aa8e7926b0ce

| Field | Detail |
|---|---|
| **Source IP** | `36.212.155[.]87` |
| **First Seen** | 2026-11-28 07:41 |
| **Last Seen** | 2026-11-28 07:42 |
| **Session Duration** | 15s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `cd ~; chattr -ia .ssh; lockr -ia .ssh, cd ~ && rm -rf .ssh && mkdir .ssh && echo "ssh-rsa AAAAB3NzaC1yc2EAAAABJQAAAQEArDp4cun2lhr4KUhBGE7VvAcwdli2a8dbnrTOrbMz1+5O73fcBOx8NVbUT0bUanUV9tJ2/9p7+vD0EpZ3Tz/+0kX34uAx1RV/75GVOmNx+9EuWOnvNoaJe0QXxziIg9eLBHpgLMuakb5+BgTFB+rKJAw9u9FSTDengvS8hX1kNFS4Mjux0hJOK8rvcEmPecjdySYMb66nylAKGwCEE6WEQHmd1mUPgHwGQ0hWCwsQk13yCGPK5w6hYp5zYkFnvlC8hGmd4Ww+u97k6pfTGTUbJk14ujvcD9iUKQTTWYYjIIu5PmUux5bsZ0R4WFwdIe6+i6rBLAsPKgAySVKPRK+oRw== mdrfckr">>.ssh/authorized_keys && chmod -R go= ~/.ssh && cd ~` |
| **Download Attempts** | a8460f446be540410004b1a8db4083773fa46f7fe76fa84219c93daa1669f8f2 |
| **TTPs (MITRE)** | T1021.004 · T1078 · T1105 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-11-28 07:41:54` | `cowrie.session.connect` |
| `2026-11-28 07:41:54` | `cowrie.client.version` |
| `2026-11-28 07:41:54` | `cowrie.client.kex` |
| `2026-11-28 07:41:55` | `cowrie.login.success` |
| `2026-11-28 07:41:57` | `cowrie.session.params` |
| `2026-11-28 07:41:57` | `cowrie.command.input` |
| `2026-11-28 07:41:57` | `cowrie.command.failed` |
| `2026-11-28 07:41:57` | `cowrie.log.closed` |
| `2026-11-28 07:41:58` | `cowrie.session.params` |
| `2026-11-28 07:41:58` | `cowrie.command.input` |
| `2026-11-28 07:41:58` | `cowrie.session.file_download` |
| `2026-11-28 07:41:58` | `cowrie.log.closed` |
| `2026-11-28 07:42:09` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `36.212.155[.]87` to AbuseIPDB if not already reported
- [ ] Block `36.212.155[.]87` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Submit download hash(es) to VirusTotal
- [ ] Run Tool 31 malware analyzer on captured payload(s)
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-5a6b215dbc74

| Field | Detail |
|---|---|
| **Source IP** | `36.212.155[.]87` |
| **First Seen** | 2026-11-28 07:41 |
| **Last Seen** | 2026-11-28 07:42 |
| **Session Duration** | 3s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-11-28 07:41:59` | `cowrie.session.connect` |
| `2026-11-28 07:42:00` | `cowrie.client.version` |
| `2026-11-28 07:42:00` | `cowrie.client.kex` |
| `2026-11-28 07:42:01` | `cowrie.login.success` |
| `2026-11-28 07:42:02` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `36.212.155[.]87` to AbuseIPDB if not already reported
- [ ] Block `36.212.155[.]87` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-f8753a17e71b

| Field | Detail |
|---|---|
| **Source IP** | `195.178.110[.]227` |
| **First Seen** | 2026-11-28 07:43 |
| **Last Seen** | 2026-11-28 07:43 |
| **Session Duration** | 8s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_135cb50a272b1337cd637253c6126316_small_control'"'"' '"'"'check_135cb50a272b1337cd637253c6126316'"'"'', printf '\n%s|%s\n' 'check_135cb50a272b1337cd637253c6126316_small_control' 'check_135cb50a272b1337cd637253c6126316', sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_135cb50a272b1337cd637253c6126316_small_math'"'"' "$((969*761+10))"', (969*761+10, printf '\n%s|%s\n' 'check_135cb50a272b1337cd637253c6126316_small_math' ")"` |
| **TTPs (MITRE)** | T1059.004 · T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-11-28 07:43:18` | `cowrie.session.connect` |
| `2026-11-28 07:43:19` | `cowrie.client.version` |
| `2026-11-28 07:43:19` | `cowrie.client.kex` |
| `2026-11-28 07:43:21` | `cowrie.login.success` |
| `2026-11-28 07:43:24` | `cowrie.client.size` |
| `2026-11-28 07:43:24` | `cowrie.session.params` |
| `2026-11-28 07:43:25` | `cowrie.command.input` |
| `2026-11-28 07:43:25` | `cowrie.command.input` |
| `2026-11-28 07:43:25` | `cowrie.command.input` |
| `2026-11-28 07:43:25` | `cowrie.command.input` |
| `2026-11-28 07:43:25` | `cowrie.command.input` |
| `2026-11-28 07:43:25` | `cowrie.command.input` |
| `2026-11-28 07:43:25` | `cowrie.command.input` |
| `2026-11-28 07:43:25` | `cowrie.command.input` |
| `2026-11-28 07:43:25` | `cowrie.command.input` |
| … | _47 more event(s) — see ir_cases.json_ |

**Recommended Actions:**
- [ ] Submit `195.178.110[.]227` to AbuseIPDB if not already reported
- [ ] Block `195.178.110[.]227` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-c3fbfc30f0a7

| Field | Detail |
|---|---|
| **Source IP** | `195.178.110[.]227` |
| **First Seen** | 2026-11-28 07:45 |
| **Last Seen** | 2026-11-28 07:45 |
| **Session Duration** | 8s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_88b512220ed6b641dc38fe855b3a7948_small_control'"'"' '"'"'check_88b512220ed6b641dc38fe855b3a7948'"'"'', printf '\n%s|%s\n' 'check_88b512220ed6b641dc38fe855b3a7948_small_control' 'check_88b512220ed6b641dc38fe855b3a7948', sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_88b512220ed6b641dc38fe855b3a7948_small_math'"'"' "$((103*679+78))"', (103*679+78, printf '\n%s|%s\n' 'check_88b512220ed6b641dc38fe855b3a7948_small_math' ")"` |
| **TTPs (MITRE)** | T1059.004 · T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-11-28 07:45:03` | `cowrie.session.connect` |
| `2026-11-28 07:45:04` | `cowrie.client.version` |
| `2026-11-28 07:45:04` | `cowrie.client.kex` |
| `2026-11-28 07:45:06` | `cowrie.login.success` |
| `2026-11-28 07:45:07` | `cowrie.client.size` |
| `2026-11-28 07:45:09` | `cowrie.session.params` |
| `2026-11-28 07:45:09` | `cowrie.command.input` |
| `2026-11-28 07:45:09` | `cowrie.command.input` |
| `2026-11-28 07:45:09` | `cowrie.command.input` |
| `2026-11-28 07:45:09` | `cowrie.command.input` |
| `2026-11-28 07:45:09` | `cowrie.command.input` |
| `2026-11-28 07:45:09` | `cowrie.command.input` |
| `2026-11-28 07:45:09` | `cowrie.command.input` |
| `2026-11-28 07:45:09` | `cowrie.command.input` |
| `2026-11-28 07:45:09` | `cowrie.command.input` |
| … | _47 more event(s) — see ir_cases.json_ |

**Recommended Actions:**
- [ ] Submit `195.178.110[.]227` to AbuseIPDB if not already reported
- [ ] Block `195.178.110[.]227` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-00fc20daf11f

| Field | Detail |
|---|---|
| **Source IP** | `195.178.110[.]227` |
| **First Seen** | 2026-11-28 07:46 |
| **Last Seen** | 2026-11-28 07:46 |
| **Session Duration** | 8s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_e5103f8a9d84e59457274ce468dd29c7_small_control'"'"' '"'"'check_e5103f8a9d84e59457274ce468dd29c7'"'"'', printf '\n%s|%s\n' 'check_e5103f8a9d84e59457274ce468dd29c7_small_control' 'check_e5103f8a9d84e59457274ce468dd29c7', sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_e5103f8a9d84e59457274ce468dd29c7_small_math'"'"' "$((815*411+53))"', (815*411+53, printf '\n%s|%s\n' 'check_e5103f8a9d84e59457274ce468dd29c7_small_math' ")"` |
| **TTPs (MITRE)** | T1059.004 · T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-11-28 07:46:47` | `cowrie.session.connect` |
| `2026-11-28 07:46:48` | `cowrie.client.version` |
| `2026-11-28 07:46:48` | `cowrie.client.kex` |
| `2026-11-28 07:46:51` | `cowrie.login.success` |
| `2026-11-28 07:46:52` | `cowrie.client.size` |
| `2026-11-28 07:46:53` | `cowrie.session.params` |
| `2026-11-28 07:46:53` | `cowrie.command.input` |
| `2026-11-28 07:46:53` | `cowrie.command.input` |
| `2026-11-28 07:46:53` | `cowrie.command.input` |
| `2026-11-28 07:46:53` | `cowrie.command.input` |
| `2026-11-28 07:46:53` | `cowrie.command.input` |
| `2026-11-28 07:46:53` | `cowrie.command.input` |
| `2026-11-28 07:46:53` | `cowrie.command.input` |
| `2026-11-28 07:46:53` | `cowrie.command.input` |
| `2026-11-28 07:46:53` | `cowrie.command.input` |
| … | _47 more event(s) — see ir_cases.json_ |

**Recommended Actions:**
- [ ] Submit `195.178.110[.]227` to AbuseIPDB if not already reported
- [ ] Block `195.178.110[.]227` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-fb74b1d57b8e

| Field | Detail |
|---|---|
| **Source IP** | `195.178.110[.]227` |
| **First Seen** | 2026-11-28 07:48 |
| **Last Seen** | 2026-11-28 07:48 |
| **Session Duration** | 9s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_1f1e85fa618e2c8dec5a97fd92eb5606_small_control'"'"' '"'"'check_1f1e85fa618e2c8dec5a97fd92eb5606'"'"'', printf '\n%s|%s\n' 'check_1f1e85fa618e2c8dec5a97fd92eb5606_small_control' 'check_1f1e85fa618e2c8dec5a97fd92eb5606', sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_1f1e85fa618e2c8dec5a97fd92eb5606_small_math'"'"' "$((988*605+13))"', (988*605+13, printf '\n%s|%s\n' 'check_1f1e85fa618e2c8dec5a97fd92eb5606_small_math' ")"` |
| **TTPs (MITRE)** | T1059.004 · T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-11-28 07:48:32` | `cowrie.session.connect` |
| `2026-11-28 07:48:33` | `cowrie.client.version` |
| `2026-11-28 07:48:33` | `cowrie.client.kex` |
| `2026-11-28 07:48:36` | `cowrie.login.success` |
| `2026-11-28 07:48:37` | `cowrie.client.size` |
| `2026-11-28 07:48:38` | `cowrie.session.params` |
| `2026-11-28 07:48:39` | `cowrie.command.input` |
| `2026-11-28 07:48:39` | `cowrie.command.input` |
| `2026-11-28 07:48:39` | `cowrie.command.input` |
| `2026-11-28 07:48:39` | `cowrie.command.input` |
| `2026-11-28 07:48:39` | `cowrie.command.input` |
| `2026-11-28 07:48:39` | `cowrie.command.input` |
| `2026-11-28 07:48:39` | `cowrie.command.input` |
| `2026-11-28 07:48:39` | `cowrie.command.input` |
| `2026-11-28 07:48:39` | `cowrie.command.input` |
| … | _47 more event(s) — see ir_cases.json_ |

**Recommended Actions:**
- [ ] Submit `195.178.110[.]227` to AbuseIPDB if not already reported
- [ ] Block `195.178.110[.]227` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### Additional priority cases (237) — compact view

| Case | Severity | Source IP | First Seen | Auth | Cmds | DL | TTPs |
|---|---|---|---|---|---|---|---|
| IR-1d1f7e050c6e | HIGH | `195.178.110[.]227` | 2026-11-28 07:50 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-6be3e9a0a77d | HIGH | `195.178.110[.]227` | 2026-11-28 07:53 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-3b1fc07502bc | HIGH | `195.178.110[.]227` | 2026-11-28 07:55 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-c8e6a356f9c4 | HIGH | `160.119.66[.]206` | 2026-11-28 07:56 | Y | 6 | 0 | `T1059.004 · T1078 · T1105` |
| IR-5cc84a97f514 | HIGH | `195.178.110[.]227` | 2026-11-28 07:57 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-c11a68f5dad6 | HIGH | `195.178.110[.]227` | 2026-11-28 07:59 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-16e4b691479b | HIGH | `177.75.235[.]46` | 2026-11-28 08:00 | Y | 1 | 0 | `T1078 · T1592` |
| IR-7e0f40651798 | HIGH | `85.9.104[.]65` | 2026-11-28 08:00 | Y | 2 | 1 | `T1021.004 · T1078 · T1105` |
| IR-ddb81c0df93d | HIGH | `85.9.104[.]65` | 2026-11-28 08:00 | Y | 0 | 0 | `T1078 · T1592` |
| IR-a6115f50a141 | HIGH | `163.52.135[.]28` | 2026-11-28 08:00 | Y | 1 | 0 | `T1078 · T1592` |
| IR-117abc5c9573 | HIGH | `195.178.110[.]227` | 2026-11-28 08:00 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-c865c37ad722 | HIGH | `195.178.110[.]227` | 2026-11-28 08:02 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-1424163a40fd | HIGH | `202.51.214[.]99` | 2026-11-28 08:03 | Y | 2 | 1 | `T1021.004 · T1078 · T1105` |
| IR-9ca85600a2ff | HIGH | `202.51.214[.]99` | 2026-11-28 08:03 | Y | 0 | 0 | `T1078 · T1592` |
| IR-81af87c38462 | HIGH | `195.178.110[.]227` | 2026-11-28 08:04 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-b6601fb77cbb | HIGH | `195.178.110[.]227` | 2026-11-28 08:06 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-e34b27fb9013 | HIGH | `195.178.110[.]227` | 2026-11-28 08:08 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-f419de8d9485 | HIGH | `195.178.110[.]227` | 2026-11-28 08:10 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-8aceb559fae3 | HIGH | `85.198.19[.]239` | 2026-11-28 08:10 | Y | 2 | 1 | `T1021.004 · T1078 · T1105` |
| IR-4dd296c9c3c7 | HIGH | `85.198.19[.]239` | 2026-11-28 08:10 | Y | 0 | 0 | `T1078 · T1592` |
| IR-b0a35644e7b9 | HIGH | `108.174.156[.]122` | 2026-11-28 08:10 | Y | 2 | 1 | `T1021.004 · T1078 · T1105` |
| IR-1668d94f5cb5 | HIGH | `108.174.156[.]122` | 2026-11-28 08:10 | Y | 0 | 0 | `T1078 · T1592` |
| IR-c3f6c42b25ee | HIGH | `195.178.110[.]227` | 2026-11-28 08:11 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-7e1ade748689 | HIGH | `195.178.110[.]227` | 2026-11-28 08:13 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-cadbcaa78bbd | HIGH | `195.178.110[.]227` | 2026-11-28 08:15 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-d7d6aacee463 | HIGH | `195.178.110[.]227` | 2026-11-28 08:17 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-e4f84da8cf53 | HIGH | `195.178.110[.]227` | 2026-11-28 08:18 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-93942fb221df | HIGH | `195.178.110[.]227` | 2026-11-28 08:20 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-848b49ddd44e | HIGH | `195.178.110[.]227` | 2026-11-28 08:22 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-ba63a1e43751 | HIGH | `195.178.110[.]227` | 2026-11-28 08:24 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-c9d33558e56f | HIGH | `195.178.110[.]227` | 2026-11-28 08:26 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-c11b268bc5f9 | HIGH | `195.178.110[.]227` | 2026-11-28 08:28 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-575c9745c516 | HIGH | `195.178.110[.]227` | 2026-11-28 08:30 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-a1d397f7f9f8 | HIGH | `195.178.110[.]227` | 2026-11-28 08:31 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-f09ae501e657 | HIGH | `195.178.110[.]227` | 2026-11-28 08:33 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-075556eded7c | HIGH | `195.178.110[.]227` | 2026-11-28 08:35 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-a6a1e9a654ef | HIGH | `195.178.110[.]227` | 2026-11-28 08:37 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-190cc9b1da0a | HIGH | `195.178.110[.]227` | 2026-11-28 08:39 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-aeb7fb008dd6 | HIGH | `195.178.110[.]227` | 2026-11-28 08:40 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-d799d3ceedd9 | HIGH | `195.178.110[.]227` | 2026-11-28 08:42 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-3de4c0ad6c5e | HIGH | `195.178.110[.]227` | 2026-11-28 08:44 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-fd0116169688 | HIGH | `202.51.214[.]98` | 2026-11-28 08:44 | Y | 2 | 1 | `T1021.004 · T1078 · T1105` |
| IR-db21ce35d9c1 | HIGH | `202.51.214[.]98` | 2026-11-28 08:44 | Y | 0 | 0 | `T1078 · T1592` |
| IR-df37b8f7c8ac | HIGH | `195.178.110[.]227` | 2026-11-28 08:46 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-a823a3d549d3 | HIGH | `195.178.110[.]227` | 2026-11-28 08:48 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-67544b9ac49e | HIGH | `103.159.54[.]61` | 2026-11-28 08:49 | Y | 2 | 1 | `T1021.004 · T1078 · T1105` |
| IR-8eedef28c589 | HIGH | `103.159.54[.]61` | 2026-11-28 08:49 | Y | 0 | 0 | `T1078 · T1592` |
| IR-e6d656820e71 | HIGH | `195.178.110[.]227` | 2026-11-28 08:49 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-e58a3b472067 | HIGH | `195.178.110[.]227` | 2026-11-28 08:51 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-74a127af178e | HIGH | `195.178.110[.]227` | 2026-11-28 08:53 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-83365b34ae37 | HIGH | `195.178.110[.]227` | 2026-11-28 08:55 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-97f4003b4c6f | HIGH | `195.178.110[.]227` | 2026-11-28 08:57 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-8b49feaec83c | HIGH | `195.178.110[.]227` | 2026-11-28 08:59 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-30668ced01a9 | HIGH | `195.178.110[.]227` | 2026-11-28 09:01 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-3a385f7940d3 | HIGH | `195.178.110[.]227` | 2026-11-28 09:03 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-044753b0265b | HIGH | `195.178.110[.]227` | 2026-11-28 09:04 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-e58eff190765 | HIGH | `176.53.159[.]196` | 2026-11-28 09:16 | Y | 0 | 0 | `T1078 · T1592` |
| IR-62723013c073 | HIGH | `200.196.50[.]91` | 2026-11-28 09:38 | Y | 2 | 1 | `T1021.004 · T1078 · T1105` |
| IR-cae1ac9cd5e7 | HIGH | `200.196.50[.]91` | 2026-11-28 09:38 | Y | 0 | 0 | `T1078 · T1592` |
| IR-d225af5daf51 | HIGH | `58.48.170[.]235` | 2026-11-28 09:41 | Y | 1 | 0 | `T1021.004 · T1078 · T1592` |
| IR-f036c46d3fcb | HIGH | `199.165.159[.]73` | 2026-11-28 09:53 | Y | 3 | 0 | `T1078` |
| IR-1355caf76df1 | HIGH | `119.246.15[.]94` | 2026-11-28 09:59 | Y | 2 | 1 | `T1021.004 · T1078 · T1105` |
| IR-c174fe8a524c | HIGH | `119.246.15[.]94` | 2026-11-28 09:59 | Y | 0 | 0 | `T1078 · T1592` |
| IR-7c4a1ae92f9f | HIGH | `177.75.235[.]46` | 2026-11-28 10:00 | Y | 1 | 0 | `T1078 · T1592` |
| IR-e27cda4e343b | HIGH | `163.52.135[.]28` | 2026-11-28 10:10 | Y | 1 | 0 | `T1078 · T1592` |
| IR-f04a78bf3cc9 | HIGH | `176.53.159[.]196` | 2026-11-28 10:15 | Y | 0 | 0 | `T1078 · T1592` |
| IR-540d5407979d | HIGH | `103.248.120[.]6` | 2026-11-28 10:30 | Y | 2 | 1 | `T1021.004 · T1078 · T1105` |
| IR-a02a663a3f2b | HIGH | `103.248.120[.]6` | 2026-11-28 10:30 | Y | 0 | 0 | `T1078 · T1592` |
| IR-be084a325245 | HIGH | `1.214.214[.]114` | 2026-11-28 10:35 | Y | 2 | 1 | `T1021.004 · T1078 · T1105` |
| IR-0bb5033fe83c | HIGH | `1.214.214[.]114` | 2026-11-28 10:35 | Y | 0 | 0 | `T1078 · T1592` |
| IR-9bf914fc044f | HIGH | `114.219.157[.]97` | 2026-11-28 10:40 | Y | 2 | 1 | `T1021.004 · T1078 · T1105` |
| IR-237a97eb624b | HIGH | `114.219.157[.]97` | 2026-11-28 10:40 | Y | 0 | 0 | `T1078 · T1592` |
| IR-cb2d1b5eb02c | HIGH | `20.124.84[.]235` | 2026-11-28 10:40 | Y | 2 | 1 | `T1021.004 · T1078 · T1105` |
| IR-9ce01d79117d | HIGH | `20.124.84[.]235` | 2026-11-28 10:40 | Y | 0 | 0 | `T1078 · T1592` |
| IR-1fab47eed7d8 | HIGH | `192.169.232[.]223` | 2026-11-28 10:41 | Y | 2 | 1 | `T1021.004 · T1078 · T1105` |
| IR-a4840544cbad | HIGH | `192.169.232[.]223` | 2026-11-28 10:41 | Y | 0 | 0 | `T1078 · T1592` |
| IR-e285223faa0c | HIGH | `72.253.251[.]7` | 2026-11-28 11:00 | Y | 2 | 1 | `T1021.004 · T1078 · T1105` |
| IR-42f3906d59a2 | HIGH | `72.253.251[.]7` | 2026-11-28 11:00 | Y | 0 | 0 | `T1078 · T1592` |
| IR-2ff45acd6a53 | HIGH | `117.72.35[.]56` | 2026-11-28 11:02 | Y | 1 | 0 | `T1021.004 · T1078 · T1592` |
| IR-b03977c251c0 | HIGH | `121.224.78[.]164` | 2026-11-28 11:17 | Y | 2 | 1 | `T1021.004 · T1078 · T1105` |
| IR-ef29b885c57a | HIGH | `160.119.66[.]206` | 2026-11-28 11:17 | Y | 6 | 0 | `T1059.004 · T1078 · T1105` |
| IR-fda7d17294ae | HIGH | `112.197.2[.]116` | 2026-11-28 11:21 | Y | 1 | 0 | `T1078 · T1592` |
| IR-f761fdd56018 | HIGH | `103.159.54[.]61` | 2026-11-28 11:21 | Y | 2 | 1 | `T1021.004 · T1078 · T1105` |
| IR-94ec0d5e48f0 | HIGH | `103.159.54[.]61` | 2026-11-28 11:21 | Y | 0 | 0 | `T1078 · T1592` |
| IR-d71aad2e93a8 | HIGH | `78.128.112[.]74` | 2026-11-28 11:23 | Y | 1 | 0 | `T1078 · T1592` |
| IR-3530322a8eeb | HIGH | `106.227.76[.]197` | 2026-11-28 11:29 | Y | 2 | 1 | `T1021.004 · T1078 · T1105` |
| IR-957e66ad14fc | HIGH | `106.227.76[.]197` | 2026-11-28 11:29 | Y | 0 | 0 | `T1078 · T1592` |
| IR-a1b803ed1f5a | HIGH | `104.244.79[.]113` | 2026-11-28 12:00 | Y | 0 | 0 | `T1078 · T1592` |
| IR-342664f18711 | HIGH | `163.52.135[.]28` | 2026-11-28 12:01 | Y | 1 | 0 | `T1078 · T1592` |
| IR-0fcdbeb87e14 | HIGH | `177.75.235[.]46` | 2026-11-28 12:01 | Y | 1 | 0 | `T1078 · T1592` |
| IR-39ef43c10c6c | HIGH | `58.229.253[.]119` | 2026-11-28 12:07 | Y | 2 | 1 | `T1021.004 · T1078 · T1105` |
| IR-86d1e6673441 | HIGH | `58.229.253[.]119` | 2026-11-28 12:07 | Y | 0 | 0 | `T1078 · T1592` |
| IR-fe78fd08ac32 | HIGH | `5.89.75[.]194` | 2026-11-28 12:22 | Y | 2 | 1 | `T1021.004 · T1078 · T1105` |
| IR-abf83de1c652 | HIGH | `5.89.75[.]194` | 2026-11-28 12:22 | Y | 0 | 0 | `T1078 · T1592` |
| IR-c8abeb2766f3 | HIGH | `222.97.112[.]179` | 2026-11-28 12:35 | Y | 6 | 0 | `T1078` |
| IR-659b7e147269 | HIGH | `222.97.112[.]179` | 2026-11-28 12:38 | Y | 4 | 0 | `T1078` |
| IR-df0d7e00981d | HIGH | `99.92.204[.]98` | 2026-11-28 12:41 | Y | 2 | 1 | `T1021.004 · T1078 · T1105` |
| IR-e32a91ff5f0c | HIGH | `99.92.204[.]98` | 2026-11-28 12:41 | Y | 0 | 0 | `T1078 · T1592` |
| IR-9d8542344d72 | HIGH | `176.53.159[.]196` | 2026-11-28 12:43 | Y | 0 | 0 | `T1078 · T1592` |
| IR-5bb4b7376ad4 | HIGH | `202.72.220[.]90` | 2026-11-28 12:50 | Y | 5 | 0 | `T1059.004 · T1078 · T1083` |
_… 137 more priority case(s) in ir_cases.json_

---

## 📡 Reconnaissance Activity — Grouped by Source IP

> Repeated connect/close sessions with no auth success, commands, or downloads.
> Grouped within a 120-minute window per IP to reduce noise.

| IP | Sessions | First Seen | Last Seen | Duration | Login Attempts | TTPs | Severity |
|---|---|---|---|---|---|---|---|
| `77.239.124[.]132` | **4** | 2026-11-28 05:52 | 2026-11-28 10:13 | 0m | 0 | `T1592` | 🟢 LOW |
| `137.184.5[.]188` | **2** | 2026-11-28 11:09 | 2026-11-28 12:21 | 2m | 0 | `T1592` | 🟢 LOW |
| `195.178.110[.]227` | **2** | 2026-11-28 07:51 | 2026-11-28 09:06 | 0m | 2 | `T1110.001 · T1592` | 🟢 LOW |
| `92.118.39[.]77` | **2** | 2026-11-28 13:28 | 2026-11-28 14:08 | 0m | 2 | `T1110.001 · T1592` | 🟢 LOW |
| `101.66.165[.]103` | 1 | 2026-11-28 15:10 | 2026-11-28 15:10 | 0s | 0 | `T1592` | 🟢 LOW |
| `106.12.4[.]208` | 1 | 2026-11-28 14:17 | 2026-11-28 14:17 | 12s | 0 | `T1592` | 🟢 LOW |
| `114.111.21[.]42` | 1 | 2026-11-28 15:14 | 2026-11-28 15:16 | 120s | 0 | `T1592` | 🟢 LOW |
| `114.219.157[.]97` | 1 | 2026-11-28 10:40 | 2026-11-28 10:42 | 120s | 0 | `T1592` | 🟢 LOW |
| `119.204.20[.]40` | 1 | 2026-11-28 09:32 | 2026-11-28 09:33 | 30s | 0 | `T1592` | 🟢 LOW |
| `121.152.123[.]106` | 1 | 2026-11-28 07:06 | 2026-11-28 07:06 | 17s | 0 | `T1592` | 🟢 LOW |
| `123.58.200[.]147` | 1 | 2026-11-28 17:43 | 2026-11-28 17:43 | 0s | 0 | `T1592` | 🟢 LOW |
| `124.43.10[.]224` | 1 | 2026-11-28 12:27 | 2026-11-28 12:29 | 120s | 0 | `T1592` | 🟢 LOW |
| `128.199.235[.]161` | 1 | 2026-11-28 09:00 | 2026-11-28 09:00 | 0s | 0 | `T1592` | 🟢 LOW |
| `128.75.252[.]232` | 1 | 2026-11-28 17:00 | 2026-11-28 17:00 | 0s | 0 | `T1592` | 🟢 LOW |
| `137.184.5[.]188` | 1 | 2026-11-28 15:09 | 2026-11-28 15:09 | 39s | 0 | `T1592` | 🟢 LOW |
| `14.57.186[.]60` | 1 | 2026-11-28 16:20 | 2026-11-28 16:20 | 28s | 0 | `T1592` | 🟢 LOW |
| `150.5.130[.]26` | 1 | 2026-11-28 16:30 | 2026-11-28 16:30 | 3s | 0 | `T1592` | 🟢 LOW |
| `157.245.69[.]67` | 1 | 2026-11-28 11:05 | 2026-11-28 11:05 | 0s | 0 | `T1592` | 🟢 LOW |
| `160.155.45[.]190` | 1 | 2026-11-28 08:49 | 2026-11-28 08:49 | 12s | 0 | `T1592` | 🟢 LOW |
| `163.52.135[.]28` | 1 | 2026-11-28 18:02 | 2026-11-28 18:04 | 120s | 0 | `T1592` | 🟢 LOW |
| `165.154.236[.]104` | 1 | 2026-11-28 16:16 | 2026-11-28 16:16 | 1s | 0 | `T1592` | 🟢 LOW |
| `166.62.41[.]96` | 1 | 2026-11-28 14:09 | 2026-11-28 14:10 | 33s | 0 | `T1592` | 🟢 LOW |
| `172.210.9[.]208` | 1 | 2026-11-28 11:52 | 2026-11-28 11:52 | 0s | 0 | `T1592` | 🟢 LOW |
| `172.236.228[.]197` | 1 | 2026-11-28 09:12 | 2026-11-28 09:12 | 0s | 0 | `T1592` | 🟢 LOW |
| `172.236.228[.]38` | 1 | 2026-11-28 13:08 | 2026-11-28 13:08 | 0s | 0 | `T1592` | 🟢 LOW |
| `176.39.19[.]110` | 1 | 2026-11-28 11:24 | 2026-11-28 11:24 | 10s | 0 | `T1592` | 🟢 LOW |
| `177.212.97[.]110` | 1 | 2026-11-28 07:53 | 2026-11-28 07:53 | 0s | 0 | `T1592` | 🟢 LOW |
| `179.216.16[.]184` | 1 | 2026-11-28 10:58 | 2026-11-28 10:59 | 17s | 0 | `T1592` | 🟢 LOW |
| `181.224.67[.]110` | 1 | 2026-11-28 18:43 | 2026-11-28 18:43 | 0s | 0 | `T1592` | 🟢 LOW |
| `190.162.113[.]74` | 1 | 2026-11-28 17:59 | 2026-11-28 17:59 | 10s | 0 | `T1592` | 🟢 LOW |
| `190.242.129[.]158` | 1 | 2026-11-28 08:49 | 2026-11-28 08:49 | 0s | 0 | `T1592` | 🟢 LOW |
| `192.248.150[.]180` | 1 | 2026-11-28 17:24 | 2026-11-28 17:24 | 0s | 0 | `T1592` | 🟢 LOW |
| `195.178.110[.]78` | 1 | 2026-11-28 14:18 | 2026-11-28 14:18 | 1s | 1 | `T1110.001` | 🟢 LOW |
| `198.163.193[.]128` | 1 | 2026-11-28 05:03 | 2026-11-28 05:03 | 0s | 0 | `T1592` | 🟢 LOW |
| `198.179.70[.]19` | 1 | 2026-11-28 11:31 | 2026-11-28 11:32 | 11s | 0 | `T1592` | 🟢 LOW |
| `199.165.159[.]105` | 1 | 2026-11-28 09:22 | 2026-11-28 09:22 | 0s | 0 | `T1592` | 🟢 LOW |
| `20.150.212[.]101` | 1 | 2026-11-28 09:53 | 2026-11-28 09:53 | 0s | 0 | `T1592` | 🟢 LOW |
| `20.219.91[.]90` | 1 | 2026-11-28 16:11 | 2026-11-28 16:11 | 2s | 0 | `T1592` | 🟢 LOW |
| `202.145.0[.]18` | 1 | 2026-11-28 18:43 | 2026-11-28 18:43 | 2s | 0 | `T1592` | 🟢 LOW |
| `203.150.157[.]146` | 1 | 2026-11-28 07:37 | 2026-11-28 07:38 | 33s | 0 | `T1592` | 🟢 LOW |
| `211.193.149[.]175` | 1 | 2026-11-28 17:12 | 2026-11-28 17:12 | 22s | 0 | `T1592` | 🟢 LOW |
| `212.56.43[.]199` | 1 | 2026-11-28 15:21 | 2026-11-28 15:21 | 0s | 0 | `T1592` | 🟢 LOW |
| `213.177.179[.]79` | 1 | 2026-11-28 10:09 | 2026-11-28 10:09 | 10s | 0 | `T1592` | 🟢 LOW |
| `218.150.184[.]241` | 1 | 2026-11-28 18:30 | 2026-11-28 18:30 | 1s | 0 | `T1592` | 🟢 LOW |
| `218.154.214[.]92` | 1 | 2026-11-28 08:15 | 2026-11-28 08:16 | 15s | 0 | `T1592` | 🟢 LOW |
| `220.87.110[.]141` | 1 | 2026-11-28 09:59 | 2026-11-28 09:59 | 20s | 0 | `T1592` | 🟢 LOW |
| `221.124.64[.]49` | 1 | 2026-11-28 16:19 | 2026-11-28 16:19 | 1s | 0 | `T1592` | 🟢 LOW |
| `222.109.132[.]225` | 1 | 2026-11-28 13:27 | 2026-11-28 13:27 | 17s | 0 | `T1592` | 🟢 LOW |
| `222.97.112[.]179` | 1 | 2026-11-28 12:40 | 2026-11-28 12:40 | 32s | 0 | `T1592` | 🟢 LOW |
| `24.76.172[.]191` | 1 | 2026-11-28 17:25 | 2026-11-28 17:25 | 0s | 0 | `T1592` | 🟢 LOW |
| `31.220.0[.]26` | 1 | 2026-11-28 10:11 | 2026-11-28 10:12 | 58s | 0 | `T1592` | 🟢 LOW |
| `31.220.0[.]26` | 1 | 2026-11-28 15:37 | 2026-11-28 15:38 | 68s | 0 | `T1592` | 🟢 LOW |
| `35.147.104[.]135` | 1 | 2026-11-28 13:08 | 2026-11-28 13:08 | 0s | 0 | `T1592` | 🟢 LOW |
| `42.51.37[.]22` | 1 | 2026-11-28 18:14 | 2026-11-28 18:14 | 2s | 0 | `T1592` | 🟢 LOW |
| `45.148.10[.]61` | 1 | 2026-11-28 10:12 | 2026-11-28 10:12 | 0s | 0 | `T1592` | 🟢 LOW |
| `45.77.61[.]56` | 1 | 2026-11-28 10:33 | 2026-11-28 10:33 | 0s | 0 | `T1592` | 🟢 LOW |
| `45.79.207[.]110` | 1 | 2026-11-28 14:40 | 2026-11-28 14:40 | 0s | 0 | `T1592` | 🟢 LOW |
| `47.120.30[.]67` | 1 | 2026-11-28 11:39 | 2026-11-28 11:41 | 92s | 0 | `T1592` | 🟢 LOW |
| `47.184.58[.]103` | 1 | 2026-11-28 16:14 | 2026-11-28 16:14 | 4s | 0 | `T1592` | 🟢 LOW |
| `58.48.170[.]235` | 1 | 2026-11-28 09:42 | 2026-11-28 09:44 | 120s | 0 | `T1592` | 🟢 LOW |
| `59.3.218[.]15` | 1 | 2026-11-28 05:39 | 2026-11-28 05:39 | 25s | 0 | `T1592` | 🟢 LOW |
| `61.76.136[.]25` | 1 | 2026-11-28 09:55 | 2026-11-28 09:55 | 2s | 0 | `T1592` | 🟢 LOW |
| `62.60.130[.]148` | 1 | 2026-11-28 10:10 | 2026-11-28 10:10 | 0s | 0 | `T1592` | 🟢 LOW |
| `64.89.160[.]135` | 1 | 2026-11-28 04:56 | 2026-11-28 04:56 | 0s | 0 | `T1592` | 🟢 LOW |
| `66.132.159[.]148` | 1 | 2026-11-28 12:31 | 2026-11-28 12:31 | 0s | 0 | `T1592` | 🟢 LOW |
| `66.132.172[.]181` | 1 | 2026-11-28 14:31 | 2026-11-28 14:31 | 1s | 0 | `T1592` | 🟢 LOW |
| `68.210.120[.]110` | 1 | 2026-11-28 18:29 | 2026-11-28 18:29 | 0s | 0 | `T1592` | 🟢 LOW |
| `70.82.14[.]105` | 1 | 2026-11-28 15:30 | 2026-11-28 15:30 | 13s | 0 | `T1592` | 🟢 LOW |
| `74.131.230[.]110` | 1 | 2026-11-28 07:23 | 2026-11-28 07:23 | 0s | 0 | `T1592` | 🟢 LOW |
| `77.239.124[.]130` | 1 | 2026-11-28 05:46 | 2026-11-28 05:46 | 0s | 0 | `T1592` | 🟢 LOW |
| `77.239.124[.]130` | 1 | 2026-11-28 09:42 | 2026-11-28 09:42 | 0s | 0 | `T1592` | 🟢 LOW |
| `77.239.124[.]132` | 1 | 2026-11-28 12:54 | 2026-11-28 12:54 | 0s | 0 | `T1592` | 🟢 LOW |
| `77.239.124[.]132` | 1 | 2026-11-28 15:21 | 2026-11-28 15:21 | 0s | 0 | `T1592` | 🟢 LOW |
| `77.239.124[.]132` | 1 | 2026-11-28 18:24 | 2026-11-28 18:24 | 0s | 0 | `T1592` | 🟢 LOW |
| `77.239.124[.]161` | 1 | 2026-11-28 12:35 | 2026-11-28 12:35 | 0s | 0 | `T1592` | 🟢 LOW |
| `77.90.185[.]14` | 1 | 2026-11-28 07:51 | 2026-11-28 07:51 | 0s | 0 | `T1592` | 🟢 LOW |
| `77.90.185[.]14` | 1 | 2026-11-28 10:34 | 2026-11-28 10:34 | 0s | 0 | `T1592` | 🟢 LOW |
| `78.128.112[.]74` | 1 | 2026-11-28 07:00 | 2026-11-28 07:00 | 6s | 0 | `T1592` | 🟢 LOW |
| `78.128.112[.]74` | 1 | 2026-11-28 11:23 | 2026-11-28 11:23 | 6s | 0 | `T1592` | 🟢 LOW |
| `78.128.112[.]74` | 1 | 2026-11-28 15:35 | 2026-11-28 15:35 | 6s | 0 | `T1592` | 🟢 LOW |
| `8.134.239[.]76` | 1 | 2026-11-28 18:08 | 2026-11-28 18:08 | 0s | 0 | `T1592` | 🟢 LOW |
| `80.70.78[.]36` | 1 | 2026-11-28 08:33 | 2026-11-28 08:33 | 0s | 0 | `T1592` | 🟢 LOW |
| `80.94.92[.]234` | 1 | 2026-11-28 05:04 | 2026-11-28 05:04 | 4s | 1 | `T1110.001 · T1592` | 🟢 LOW |
| `82.147.85[.]98` | 1 | 2026-11-28 09:30 | 2026-11-28 09:30 | 0s | 0 | `T1592` | 🟢 LOW |
| `82.212.126[.]117` | 1 | 2026-11-28 14:42 | 2026-11-28 14:44 | 120s | 0 | `T1592` | 🟢 LOW |
| `84.201.243[.]44` | 1 | 2026-11-28 08:23 | 2026-11-28 08:25 | 121s | 0 | `T1592` | 🟢 LOW |
| `84.241.14[.]134` | 1 | 2026-11-28 18:19 | 2026-11-28 18:19 | 1s | 0 | `T1592` | 🟢 LOW |
| `85.74.220[.]101` | 1 | 2026-11-28 08:38 | 2026-11-28 08:38 | 12s | 0 | `T1592` | 🟢 LOW |
| `86.38.187[.]195` | 1 | 2026-11-28 17:00 | 2026-11-28 17:00 | 0s | 0 | `T1592` | 🟢 LOW |
| `91.187.212[.]130` | 1 | 2026-11-28 18:31 | 2026-11-28 18:31 | 0s | 0 | `T1592` | 🟢 LOW |
| `91.239.105[.]74` | 1 | 2026-11-28 07:19 | 2026-11-28 07:19 | 11s | 0 | `T1592` | 🟢 LOW |
| `94.102.49[.]125` | 1 | 2026-11-28 18:30 | 2026-11-28 18:30 | 0s | 0 | `T1592` | 🟢 LOW |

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
| `222.109.132[.]225` | KR | Korea Telecom | **100** ⚠️ | 26 |
| `199.165.159[.]105` | US | The Shadowserver Foundation, Inc. | **100** ⚠️ | 11 |
| `94.102.49[.]125` | NL | FiberXpress BV | **100** ⚠️ | 50 |
| `211.193.149[.]175` | KR | Korea Telecom | **100** ⚠️ | 44 |
| `5.89.75[.]194` | IT | Vodafone Italia S.p.A. | **100** ⚠️ | 0 |
| `31.220.0[.]26` | NL | KODDOS | **100** ⚠️ | 33 |
| `91.187.212[.]130` | IT | INTRED S.p.A. | **100** ⚠️ | 16 |
| `59.3.218[.]15` | KR | Korea Telecom | **100** ⚠️ | 50 |
| `78.128.112[.]74` | BG | Lir.bg EOOD | **100** ⚠️ | 50 |
| `20.150.212[.]101` | US | Microsoft Corporation | **100** ⚠️ | 22 |

---

## 🎯 Top TTPs Observed (MITRE ATT&CK)

| TTP ID | Count |
|---|---|
| [T1592](https://attack.mitre.org/techniques/T1592) | 286 |
| [T1078](https://attack.mitre.org/techniques/T1078) | 267 |
| [T1059.004](https://attack.mitre.org/techniques/T1059/004) | 125 |
| [T1105](https://attack.mitre.org/techniques/T1105) | 49 |
| [T1021.004](https://attack.mitre.org/techniques/T1021/004) | 49 |

---

## 🔕 False Positive Summary (46 filtered)

| Reason | Count |
|---|---|
| AbuseIPDB score 0 below threshold 25 | 14 |
| AbuseIPDB score 11 below threshold 25 | 1 |
| AbuseIPDB score 19 below threshold 25 | 4 |
| AbuseIPDB score 22 below threshold 25 | 1 |
| AbuseIPDB score 24 below threshold 25 | 6 |
| AbuseIPDB score 5 below threshold 25 | 2 |
| AbuseIPDB score 8 below threshold 25 | 1 |
| Mass-scanner pattern: no commands, no downloads, ≤2 login attempts | 17 |

> FP threshold: AbuseIPDB score < 25. Known scanner ISPs auto-filtered.

---

## ⚙️ Pipeline Health

| Tool | Role | Status |
|---|---|---|
| Tool 05  | Network Monitor (port 2222) | ✅ HEALTHY |
| Tool 26  | Incident Timeline Generator | ✅ 406 cases |
| Tool 34  | Credential Extractor        | ✅ 15836 attempts |
| Tool 35  | SSH Fingerprint Aggregator  | ✅ 17 fingerprints |
| Tool 36  | Command Clustering          | ✅ 136 clusters |
| Tool 27  | Threat Intel Feeder         | ✅ 160 IPs enriched |
| Tool 29  | False Positive Tracker      | ✅ 46 filtered (11.3%) |
| Tool 30  | Metric Exporter             | ✅ stats.json written |
| Tool 30b | ASN Clustering              | ✅ 86 ASNs |
| Tool 31  | Malware Analyzer            | ✅ 49 files |
| Tool 33  | YARA Classifier             | ✅ 39 classified |
| Tool 28  | SOC Handover Report         | ✅ This report (v2.2) |

> **Report grouping:** 262 priority case(s) shown individually · 92 recon entry/entries in table (4 group(s) consolidating 10 session(s)).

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
_Report time: 2026-11-28T19:18:39Z_
