# 🛡 THIR · SOC Shift Handover Report

| Field | Value |
|---|---|
| **Report Date** | 2026-12-08 |
| **Generated At** | 2026-12-08T22:48:04Z |
| **Shift Time** | 22:48 UTC |
| **Honeypot Status** | ✅ HEALTHY |
| **Source** | Cowrie SSH Honeypot · Oracle Cloud HA · Port 2222 |

---

## 📊 Executive Summary

| Metric | Value |
|---|---|
| Total Sessions Captured | **659** |
| Confirmed Threats | **573** |
| False Positives Filtered | **86** (13.1%) |
| Unique Attacker IPs | **266** |
| Countries of Origin | **53** |
| High Severity Cases | **389** |
| Medium Severity Cases | **1** |
| Low Severity Cases | **269** |
| Malware Samples Analyzed | **9** HIGH · **26** MED · 0 empty upload attempt(s) |

---

## 🔑 Credential Intelligence

| Metric | Value |
|---|---|
| Total Auth Attempts | **799** |
| Unique Credential Pairs | **596** |
| Unique Usernames | **121** |
| Unique Passwords | **459** |
| Successful Auth Pairs | **678** |

**Top Usernames:**

| Username | Attempts |
|---|---|
| `root` | 350 |
| `admin` | 68 |
| `support` | 36 |
| `user` | 29 |
| `sshd` | 28 |

**Top Passwords:**

| Password | Attempts |
|---|---|
| `support` | 36 |
| `admin` | 36 |
| `masGdokM1` | 27 |
| `1234` | 24 |
| `abcd1234` | 20 |

**Top Credential Pairs:**

| Username | Password | Attempts |
|---|---|---|
| `support` | `support` | 36 |
| `sshd` | `admin` | 27 |
| `Sujan` | `masGdokM1` | 27 |
| `root` | `abcd1234` | 18 |
| `user` | `1234` | 9 |

**⚠️ Successful Auth Pairs (Priority — cross-reference with IR cases):**

| Username | Password | Source IP | Timestamp |
|---|---|---|---|
| `root` | `mybaby1` | `121.43.60.61` | 2026-12-08T00:55:08 |
| `root` | `miranda1` | `121.43.60.61` | 2026-12-08T00:55:13 |
| `root` | `metropolis` | `121.43.60.61` | 2026-12-08T00:55:15 |
| `root` | `mercier` | `121.43.60.61` | 2026-12-08T00:55:18 |
| `root` | `manons` | `121.43.60.61` | 2026-12-08T00:55:21 |
| `root` | `magloire` | `121.43.60.61` | 2026-12-08T00:55:23 |
| `root` | `louloune` | `121.43.60.61` | 2026-12-08T00:55:26 |
| `root` | `lalune` | `121.43.60.61` | 2026-12-08T00:55:28 |
| `root` | `kahitano1` | `121.43.60.61` | 2026-12-08T00:55:31 |
| `root` | `jonjon` | `121.43.60.61` | 2026-12-08T00:55:33 |
| `root` | `joker1` | `121.43.60.61` | 2026-12-08T00:55:36 |
| `root` | `jjj` | `121.43.60.61` | 2026-12-08T00:55:39 |
| `root` | `jalousie` | `121.43.60.61` | 2026-12-08T00:55:42 |
| `root` | `incubus` | `121.43.60.61` | 2026-12-08T00:55:44 |
| `root` | `hugohugo` | `121.43.60.61` | 2026-12-08T00:55:47 |
| `root` | `hanna1` | `121.43.60.61` | 2026-12-08T00:55:50 |
| `root` | `generation` | `121.43.60.61` | 2026-12-08T00:55:52 |
| `root` | `fourchette` | `121.43.60.61` | 2026-12-08T00:55:55 |
| `root` | `fireball` | `121.43.60.61` | 2026-12-08T00:55:57 |
| `root` | `fille` | `121.43.60.61` | 2026-12-08T00:56:00 |
_… 658 more successful pair(s) in credentials.json_

---

## 🖥 SSH Fingerprint Intelligence

| Metric | Value |
|---|---|
| Total Sessions Parsed | **659** |
| Sessions with Fingerprint | **31** |
| Unique HASSH Fingerprints | **31** |

**Client Family Distribution:**

| Client Family | Sessions |
|---|---|
| Go SSH scanner | 375 |
| libssh | 16 |
| Paramiko (Python) | 9 |
| Unknown | 6 |
| OpenSSH | 4 |

**⚠️ Botnet/Scanner KEX Signatures Detected:**

| HASSH | Signature | Sessions | IPs |
|---|---|---|---|
| `2ec37a7cc8da...` | Mirai/variant | 223 | 5 |
| `16443846184e...` | Generic scanner | 81 | 73 |
| `7d01d047ace6...` | Mirai/variant | 28 | 4 |
| `eff4c24daffc...` | Modern SSH client | 11 | 1 |
| `e54ef3ec27fe...` | Generic scanner | 6 | 6 |

**Top Fingerprints:**

| HASSH | Client | Sessions | IPs | Botnet Sig |
|---|---|---|---|---|
| `2ec37a7cc8da...` | Go SSH scanner | 223 | 5 | Mirai/variant |
| `16443846184e...` | Go SSH scanner | 81 | 73 | Generic scanner |
| `7d01d047ace6...` | Go SSH scanner | 28 | 4 | Mirai/variant |
| `95420f9d932d...` | Go SSH scanner | 12 | 12 | — |
| `eff4c24daffc...` | Go SSH scanner | 11 | 1 | Modern SSH client |
| `e54ef3ec27fe...` | Go SSH scanner | 6 | 6 | Generic scanner |
| `f555226df196...` | libssh | 5 | 3 | Mirai/variant |
| `03a80b21afa8...` | libssh | 5 | 2 | Modern SSH client |

---

## ⚔️ Attack Campaign Intelligence

| Metric | Value |
|---|---|
| Total Command Clusters | **239** |
| Campaign Clusters | **5** |
| Highest Severity | **HIGH** |

**Active Campaigns:**

| Campaign | Severity | Sessions | IPs | TTPs |
|---|---|---|---|---|
| **mdrfckr SSH Key Injection** | 🔴 HIGH | 1 | 1 | `T1021.004, T1078, T1082, T1592` |
| **Mirai/IoT Botnet** | 🔴 HIGH | 1 | 1 | `T1082, T1592, T1105, T1059.004` |
| **Mirai/IoT Botnet** | 🔴 HIGH | 1 | 1 | `T1082, T1592, T1105, T1059.004` |
| **Mirai/IoT Botnet** | 🔴 HIGH | 2 | 1 | `T1082, T1105, T1059.004` |
| **mdrfckr SSH Key Injection** | 🔴 HIGH | 6 | 5 | `T1021.004, T1078, T1070, T1140` |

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
Source IPs: `36.75.2.232`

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
cat /proc/mounts; /bin/busybox XUAEH
```
Source IPs: `185.144.55.16`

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
cat /proc/mounts; /bin/busybox YZVXR
```
Source IPs: `212.35.188.8`

---

## 🌐 ASN Cluster Intelligence

| Metric | Value |
|---|---|
| Total IPs Analysed | **266** |
| Unique ASNs | **117** |
| High-Risk ASNs | **90** |
| Anon Infrastructure ASNs | **0** |

**Top Attack ASNs:**

| ASN | Provider | IPs | Risk |
|---|---|---|---|
| `AS0` |  | 60 | HIGH |
| `AS14061` | DigitalOcean, LLC | 9 | HIGH |
| `AS25369` | Hydra Communications Ltd | 8 | HIGH |
| `AS396982` | Google LLC | 7 | LOW |
| `AS31898` | Oracle Corporation | 7 | HIGH |
| `AS14618` | Amazon.com, Inc. | 6 | HIGH |
| `AS398324` | Censys, Inc. | 6 | HIGH |
| `AS8075` | Microsoft Corporation | 5 | HIGH |

---

---

## 🚨 Priority Cases — Immediate Attention (375)

> Cases with auth success, command execution, or file downloads.
> Each requires individual review. Never grouped.

### 🔴 HIGH · IR-ba1e6703e98e

| Field | Detail |
|---|---|
| **Source IP** | `121.43.60[.]61` |
| **First Seen** | 2026-12-08 00:55 |
| **Last Seen** | 2026-12-08 00:55 |
| **Session Duration** | 4s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `echo -e "\x6F\x6B"` |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-08 00:55:06` | `cowrie.session.connect` |
| `2026-12-08 00:55:06` | `cowrie.client.version` |
| `2026-12-08 00:55:06` | `cowrie.client.kex` |
| `2026-12-08 00:55:08` | `cowrie.login.success` |
| `2026-12-08 00:55:10` | `cowrie.session.params` |
| `2026-12-08 00:55:10` | `cowrie.command.input` |
| `2026-12-08 00:55:10` | `cowrie.log.closed` |
| `2026-12-08 00:55:10` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `121.43.60[.]61` to AbuseIPDB if not already reported
- [ ] Block `121.43.60[.]61` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-a5ea9d7f01fe

| Field | Detail |
|---|---|
| **Source IP** | `176.53.159[.]196` |
| **First Seen** | 2026-12-08 01:27 |
| **Last Seen** | 2026-12-08 01:27 |
| **Session Duration** | 0s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TCP Tunnel** | ⚠️ `cowrie.direct-tcpip` — port forwarding / proxy attempt |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-08 01:27:14` | `cowrie.session.connect` |
| `2026-12-08 01:27:14` | `cowrie.client.version` |
| `2026-12-08 01:27:14` | `cowrie.client.kex` |
| `2026-12-08 01:27:14` | `cowrie.login.success` |
| `2026-12-08 01:27:14` | `cowrie.direct-tcpip.request` |
| `2026-12-08 01:27:15` | `cowrie.direct-tcpip.data` |
| `2026-12-08 01:27:15` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `176.53.159[.]196` to AbuseIPDB if not already reported
- [ ] Block `176.53.159[.]196` at perimeter firewall / security group
- [ ] Investigate TCP tunnel target — port forwarding via honeypot
- [ ] Confirm tunnel target is not internal infrastructure
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-60ccf9482661

| Field | Detail |
|---|---|
| **Source IP** | `111.160.133[.]62` |
| **First Seen** | 2026-12-08 01:37 |
| **Last Seen** | 2026-12-08 01:42 |
| **Session Duration** | 300s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 · T1105 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-08 01:37:14` | `cowrie.session.connect` |
| `2026-12-08 01:37:15` | `cowrie.client.version` |
| `2026-12-08 01:37:15` | `cowrie.client.kex` |
| `2026-12-08 01:37:15` | `cowrie.login.success` |
| `2026-12-08 01:42:15` | `cowrie.session.file_upload` |
| `2026-12-08 01:42:15` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `111.160.133[.]62` to AbuseIPDB if not already reported
- [ ] Block `111.160.133[.]62` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-68a0b1a427ff

| Field | Detail |
|---|---|
| **Source IP** | `50.6.207[.]74` |
| **First Seen** | 2026-12-08 01:42 |
| **Last Seen** | 2026-12-08 01:42 |
| **Session Duration** | 0s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-08 01:42:25` | `cowrie.session.connect` |
| `2026-12-08 01:42:25` | `cowrie.client.version` |
| `2026-12-08 01:42:25` | `cowrie.client.kex` |
| `2026-12-08 01:42:25` | `cowrie.login.success` |
| `2026-12-08 01:42:25` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `50.6.207[.]74` to AbuseIPDB if not already reported
- [ ] Block `50.6.207[.]74` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-1cf063115abf

| Field | Detail |
|---|---|
| **Source IP** | `120.48.109[.]10` |
| **First Seen** | 2026-12-08 01:50 |
| **Last Seen** | 2026-12-08 01:54 |
| **Session Duration** | 253s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `cd ~; chattr -ia .ssh; lockr -ia .ssh, cd ~ && rm -rf .ssh && mkdir .ssh && echo "ssh-rsa AAAAB3NzaC1yc2EAAAABJQAAAQEArDp4cun2lhr4KUhBGE7VvAcwdli2a8dbnrTOrbMz1+5O73fcBOx8NVbUT0bUanUV9tJ2/9p7+vD0EpZ3Tz/+0kX34uAx1RV/75GVOmNx+9EuWOnvNoaJe0QXxziIg9eLBHpgLMuakb5+BgTFB+rKJAw9u9FSTDengvS8hX1kNFS4Mjux0hJOK8rvcEmPecjdySYMb66nylAKGwCEE6WEQHmd1mUPgHwGQ0hWCwsQk13yCGPK5w6hYp5zYkFnvlC8hGmd4Ww+u97k6pfTGTUbJk14ujvcD9iUKQTTWYYjIIu5PmUux5bsZ0R4WFwdIe6+i6rBLAsPKgAySVKPRK+oRw== mdrfckr">>.ssh/authorized_keys && chmod -R go= ~/.ssh && cd ~` |
| **TTPs (MITRE)** | T1021.004 · T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-08 01:50:12` | `cowrie.session.connect` |
| `2026-12-08 01:50:12` | `cowrie.client.version` |
| `2026-12-08 01:50:12` | `cowrie.client.kex` |
| `2026-12-08 01:50:13` | `cowrie.login.success` |
| `2026-12-08 01:50:14` | `cowrie.session.params` |
| `2026-12-08 01:50:14` | `cowrie.command.input` |
| `2026-12-08 01:50:14` | `cowrie.command.failed` |
| `2026-12-08 01:50:15` | `cowrie.log.closed` |
| `2026-12-08 01:50:16` | `cowrie.session.params` |
| `2026-12-08 01:50:16` | `cowrie.command.input` |
| `2026-12-08 01:54:25` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `120.48.109[.]10` to AbuseIPDB if not already reported
- [ ] Block `120.48.109[.]10` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-e4a8c6848d06

| Field | Detail |
|---|---|
| **Source IP** | `80.94.92[.]69` |
| **First Seen** | 2026-12-08 01:57 |
| **Last Seen** | 2026-12-08 01:57 |
| **Session Duration** | 3s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `echo SHELL_TEST, /bin/busybox TEST, cat /proc, ./` |
| **TTPs (MITRE)** | T1078 · T1083 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-08 01:57:05` | `cowrie.session.connect` |
| `2026-12-08 01:57:05` | `cowrie.login.success` |
| `2026-12-08 01:57:06` | `cowrie.session.params` |
| `2026-12-08 01:57:06` | `cowrie.command.input` |
| `2026-12-08 01:57:07` | `cowrie.command.input` |
| `2026-12-08 01:57:07` | `cowrie.command.input` |
| `2026-12-08 01:57:08` | `cowrie.command.input` |
| `2026-12-08 01:57:08` | `cowrie.command.failed` |
| `2026-12-08 01:57:09` | `cowrie.log.closed` |
| `2026-12-08 01:57:09` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `80.94.92[.]69` to AbuseIPDB if not already reported
- [ ] Block `80.94.92[.]69` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-789273258171

| Field | Detail |
|---|---|
| **Source IP** | `91.132.196[.]187` |
| **First Seen** | 2026-12-08 02:00 |
| **Last Seen** | 2026-12-08 02:00 |
| **Session Duration** | 0s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-08 02:00:18` | `cowrie.session.connect` |
| `2026-12-08 02:00:18` | `cowrie.client.version` |
| `2026-12-08 02:00:19` | `cowrie.client.kex` |
| `2026-12-08 02:00:19` | `cowrie.login.success` |
| `2026-12-08 02:00:19` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `91.132.196[.]187` to AbuseIPDB if not already reported
- [ ] Block `91.132.196[.]187` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-f59e73057ea4

| Field | Detail |
|---|---|
| **Source IP** | `50.6.206[.]244` |
| **First Seen** | 2026-12-08 02:01 |
| **Last Seen** | 2026-12-08 02:01 |
| **Session Duration** | 0s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-08 02:01:07` | `cowrie.session.connect` |
| `2026-12-08 02:01:07` | `cowrie.client.version` |
| `2026-12-08 02:01:07` | `cowrie.client.kex` |
| `2026-12-08 02:01:07` | `cowrie.login.success` |
| `2026-12-08 02:01:07` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `50.6.206[.]244` to AbuseIPDB if not already reported
- [ ] Block `50.6.206[.]244` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-695703f1b2f1

| Field | Detail |
|---|---|
| **Source IP** | `4.210.91[.]174` |
| **First Seen** | 2026-12-08 02:04 |
| **Last Seen** | 2026-12-08 02:04 |
| **Session Duration** | 0s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-08 02:04:32` | `cowrie.session.connect` |
| `2026-12-08 02:04:32` | `cowrie.client.version` |
| `2026-12-08 02:04:32` | `cowrie.client.kex` |
| `2026-12-08 02:04:32` | `cowrie.login.success` |
| `2026-12-08 02:04:32` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `4.210.91[.]174` to AbuseIPDB if not already reported
- [ ] Block `4.210.91[.]174` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-dc1a32cc6027

| Field | Detail |
|---|---|
| **Source IP** | `31.76.20[.]232` |
| **First Seen** | 2026-12-08 02:05 |
| **Last Seen** | 2026-12-08 02:05 |
| **Session Duration** | 0s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-08 02:05:36` | `cowrie.session.connect` |
| `2026-12-08 02:05:36` | `cowrie.client.version` |
| `2026-12-08 02:05:36` | `cowrie.client.kex` |
| `2026-12-08 02:05:37` | `cowrie.login.success` |
| `2026-12-08 02:05:37` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `31.76.20[.]232` to AbuseIPDB if not already reported
- [ ] Block `31.76.20[.]232` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-872affc0e344

| Field | Detail |
|---|---|
| **Source IP** | `209.99.190[.]200` |
| **First Seen** | 2026-12-08 02:06 |
| **Last Seen** | 2026-12-08 02:06 |
| **Session Duration** | 0s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-08 02:06:38` | `cowrie.session.connect` |
| `2026-12-08 02:06:38` | `cowrie.client.version` |
| `2026-12-08 02:06:38` | `cowrie.client.kex` |
| `2026-12-08 02:06:38` | `cowrie.login.success` |
| `2026-12-08 02:06:39` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `209.99.190[.]200` to AbuseIPDB if not already reported
- [ ] Block `209.99.190[.]200` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-a31cce40a86d

| Field | Detail |
|---|---|
| **Source IP** | `101.36.121[.]238` |
| **First Seen** | 2026-12-08 02:10 |
| **Last Seen** | 2026-12-08 02:10 |
| **Session Duration** | 1s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-08 02:10:24` | `cowrie.session.connect` |
| `2026-12-08 02:10:24` | `cowrie.client.version` |
| `2026-12-08 02:10:24` | `cowrie.client.kex` |
| `2026-12-08 02:10:25` | `cowrie.login.success` |
| `2026-12-08 02:10:26` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `101.36.121[.]238` to AbuseIPDB if not already reported
- [ ] Block `101.36.121[.]238` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-3134cff0bf96

| Field | Detail |
|---|---|
| **Source IP** | `78.89.154[.]59` |
| **First Seen** | 2026-12-08 02:14 |
| **Last Seen** | 2026-12-08 02:14 |
| **Session Duration** | 7s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `uname -a 2>/dev/null, for f in /sys/class/dmi/id/sys_vendor /sys/class/dmi/id/product_name /sys/class/dmi/id/bios_vendor /sys/class/dmi/id/board_vendor; do printf '%s=' "$f"; cat "$f" 2>/dev/null | head -c 64; echo; done; printf 'hypervisor_flag='; grep -m1 -o hypervisor /proc/cpuinfo 2>/dev/null; echo; printf 'block='; ls /sys/block 2>/dev/null | tr '\n' ',' | head -c 200; echo; printf 'detectvirt='; (systemd-detect-virt 2>/dev/null || echo '-'); echo; printf 'dockerenv='; ([ -f /.dockerenv ] && echo yes || echo no); echo; prin, systemd-detect-virt 2 > /dev/null, echo -, [ -f /.dockerenv ]` |
| **TTPs (MITRE)** | T1078 · T1083 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-08 02:14:42` | `cowrie.session.connect` |
| `2026-12-08 02:14:42` | `cowrie.client.version` |
| `2026-12-08 02:14:42` | `cowrie.client.kex` |
| `2026-12-08 02:14:43` | `cowrie.login.success` |
| `2026-12-08 02:14:43` | `cowrie.session.params` |
| `2026-12-08 02:14:43` | `cowrie.command.input` |
| `2026-12-08 02:14:44` | `cowrie.session.params` |
| `2026-12-08 02:14:44` | `cowrie.command.input` |
| `2026-12-08 02:14:44` | `cowrie.command.input` |
| `2026-12-08 02:14:44` | `cowrie.command.failed` |
| `2026-12-08 02:14:44` | `cowrie.command.input` |
| `2026-12-08 02:14:44` | `cowrie.command.input` |
| `2026-12-08 02:14:44` | `cowrie.command.input` |
| `2026-12-08 02:14:44` | `cowrie.command.input` |
| `2026-12-08 02:14:44` | `cowrie.command.input` |
| … | _34 more event(s) — see ir_cases.json_ |

**Recommended Actions:**
- [ ] Submit `78.89.154[.]59` to AbuseIPDB if not already reported
- [ ] Block `78.89.154[.]59` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-7112ffc4bcbc

| Field | Detail |
|---|---|
| **Source IP** | `129.121.151[.]7` |
| **First Seen** | 2026-12-08 02:15 |
| **Last Seen** | 2026-12-08 02:15 |
| **Session Duration** | 0s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-08 02:15:02` | `cowrie.session.connect` |
| `2026-12-08 02:15:02` | `cowrie.client.version` |
| `2026-12-08 02:15:03` | `cowrie.client.kex` |
| `2026-12-08 02:15:03` | `cowrie.login.success` |
| `2026-12-08 02:15:03` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `129.121.151[.]7` to AbuseIPDB if not already reported
- [ ] Block `129.121.151[.]7` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-0a5cfd506d0d

| Field | Detail |
|---|---|
| **Source IP** | `112.197.2[.]116` |
| **First Seen** | 2026-12-08 02:29 |
| **Last Seen** | 2026-12-08 02:29 |
| **Session Duration** | 2s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `echo OK` |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-08 02:29:21` | `cowrie.session.connect` |
| `2026-12-08 02:29:21` | `cowrie.client.version` |
| `2026-12-08 02:29:21` | `cowrie.client.kex` |
| `2026-12-08 02:29:21` | `cowrie.login.success` |
| `2026-12-08 02:29:22` | `cowrie.session.params` |
| `2026-12-08 02:29:22` | `cowrie.command.input` |
| `2026-12-08 02:29:23` | `cowrie.log.closed` |
| `2026-12-08 02:29:23` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `112.197.2[.]116` to AbuseIPDB if not already reported
- [ ] Block `112.197.2[.]116` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-eab962157e4e

| Field | Detail |
|---|---|
| **Source IP** | `78.101.20[.]105` |
| **First Seen** | 2026-12-08 02:33 |
| **Last Seen** | 2026-12-08 02:33 |
| **Session Duration** | 1s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-08 02:33:20` | `cowrie.session.connect` |
| `2026-12-08 02:33:20` | `cowrie.client.version` |
| `2026-12-08 02:33:20` | `cowrie.client.kex` |
| `2026-12-08 02:33:21` | `cowrie.login.success` |
| `2026-12-08 02:33:21` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `78.101.20[.]105` to AbuseIPDB if not already reported
- [ ] Block `78.101.20[.]105` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-2c7ab078cfb5

| Field | Detail |
|---|---|
| **Source IP** | `79.3.96[.]178` |
| **First Seen** | 2026-12-08 02:48 |
| **Last Seen** | 2026-12-08 02:48 |
| **Session Duration** | 6s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `cd ~; chattr -ia .ssh; lockr -ia .ssh, cd ~ && rm -rf .ssh && mkdir .ssh && echo "ssh-rsa AAAAB3NzaC1yc2EAAAABJQAAAQEArDp4cun2lhr4KUhBGE7VvAcwdli2a8dbnrTOrbMz1+5O73fcBOx8NVbUT0bUanUV9tJ2/9p7+vD0EpZ3Tz/+0kX34uAx1RV/75GVOmNx+9EuWOnvNoaJe0QXxziIg9eLBHpgLMuakb5+BgTFB+rKJAw9u9FSTDengvS8hX1kNFS4Mjux0hJOK8rvcEmPecjdySYMb66nylAKGwCEE6WEQHmd1mUPgHwGQ0hWCwsQk13yCGPK5w6hYp5zYkFnvlC8hGmd4Ww+u97k6pfTGTUbJk14ujvcD9iUKQTTWYYjIIu5PmUux5bsZ0R4WFwdIe6+i6rBLAsPKgAySVKPRK+oRw== mdrfckr">>.ssh/authorized_keys && chmod -R go= ~/.ssh && cd ~` |
| **Download Attempts** | a8460f446be540410004b1a8db4083773fa46f7fe76fa84219c93daa1669f8f2 |
| **TTPs (MITRE)** | T1021.004 · T1078 · T1105 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-08 02:48:10` | `cowrie.session.connect` |
| `2026-12-08 02:48:10` | `cowrie.client.version` |
| `2026-12-08 02:48:11` | `cowrie.client.kex` |
| `2026-12-08 02:48:11` | `cowrie.login.success` |
| `2026-12-08 02:48:12` | `cowrie.session.params` |
| `2026-12-08 02:48:12` | `cowrie.command.input` |
| `2026-12-08 02:48:12` | `cowrie.command.failed` |
| `2026-12-08 02:48:12` | `cowrie.log.closed` |
| `2026-12-08 02:48:13` | `cowrie.session.params` |
| `2026-12-08 02:48:13` | `cowrie.command.input` |
| `2026-12-08 02:48:13` | `cowrie.session.file_download` |
| `2026-12-08 02:48:13` | `cowrie.log.closed` |
| `2026-12-08 02:48:17` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `79.3.96[.]178` to AbuseIPDB if not already reported
- [ ] Block `79.3.96[.]178` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Submit download hash(es) to VirusTotal
- [ ] Run Tool 31 malware analyzer on captured payload(s)
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-dcaf69791a8a

| Field | Detail |
|---|---|
| **Source IP** | `79.3.96[.]178` |
| **First Seen** | 2026-12-08 02:48 |
| **Last Seen** | 2026-12-08 02:48 |
| **Session Duration** | 0s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-08 02:48:13` | `cowrie.session.connect` |
| `2026-12-08 02:48:13` | `cowrie.client.version` |
| `2026-12-08 02:48:13` | `cowrie.client.kex` |
| `2026-12-08 02:48:14` | `cowrie.login.success` |
| `2026-12-08 02:48:14` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `79.3.96[.]178` to AbuseIPDB if not already reported
- [ ] Block `79.3.96[.]178` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-959cce15e157

| Field | Detail |
|---|---|
| **Source IP** | `195.178.110[.]228` |
| **First Seen** | 2026-12-08 02:49 |
| **Last Seen** | 2026-12-08 02:49 |
| **Session Duration** | 6s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_6c39f98469d5af2418c4c0a3b68b0f4b_small_control'"'"' '"'"'check_6c39f98469d5af2418c4c0a3b68b0f4b'"'"'', printf '\n%s|%s\n' 'check_6c39f98469d5af2418c4c0a3b68b0f4b_small_control' 'check_6c39f98469d5af2418c4c0a3b68b0f4b', sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_6c39f98469d5af2418c4c0a3b68b0f4b_small_math'"'"' "$((787*453+61))"', (787*453+61, printf '\n%s|%s\n' 'check_6c39f98469d5af2418c4c0a3b68b0f4b_small_math' ")"` |
| **TTPs (MITRE)** | T1059.004 · T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-08 02:49:17` | `cowrie.session.connect` |
| `2026-12-08 02:49:17` | `cowrie.client.version` |
| `2026-12-08 02:49:17` | `cowrie.client.kex` |
| `2026-12-08 02:49:19` | `cowrie.login.success` |
| `2026-12-08 02:49:21` | `cowrie.client.size` |
| `2026-12-08 02:49:21` | `cowrie.session.params` |
| `2026-12-08 02:49:22` | `cowrie.command.input` |
| `2026-12-08 02:49:22` | `cowrie.command.input` |
| `2026-12-08 02:49:22` | `cowrie.command.input` |
| `2026-12-08 02:49:22` | `cowrie.command.input` |
| `2026-12-08 02:49:22` | `cowrie.command.input` |
| `2026-12-08 02:49:22` | `cowrie.command.input` |
| `2026-12-08 02:49:22` | `cowrie.command.input` |
| `2026-12-08 02:49:22` | `cowrie.command.input` |
| `2026-12-08 02:49:22` | `cowrie.command.input` |
| … | _47 more event(s) — see ir_cases.json_ |

**Recommended Actions:**
- [ ] Submit `195.178.110[.]228` to AbuseIPDB if not already reported
- [ ] Block `195.178.110[.]228` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-893f578a7c8b

| Field | Detail |
|---|---|
| **Source IP** | `77.90.185[.]29` |
| **First Seen** | 2026-12-08 02:50 |
| **Last Seen** | 2026-12-08 02:50 |
| **Session Duration** | 0s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TCP Tunnel** | ⚠️ `cowrie.direct-tcpip` — port forwarding / proxy attempt |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-08 02:50:47` | `cowrie.session.connect` |
| `2026-12-08 02:50:47` | `cowrie.client.version` |
| `2026-12-08 02:50:47` | `cowrie.client.kex` |
| `2026-12-08 02:50:48` | `cowrie.login.success` |
| `2026-12-08 02:50:48` | `cowrie.direct-tcpip.request` |
| `2026-12-08 02:50:48` | `cowrie.direct-tcpip.ja4` |
| `2026-12-08 02:50:48` | `cowrie.direct-tcpip.data` |
| `2026-12-08 02:50:48` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `77.90.185[.]29` to AbuseIPDB if not already reported
- [ ] Block `77.90.185[.]29` at perimeter firewall / security group
- [ ] Investigate TCP tunnel target — port forwarding via honeypot
- [ ] Confirm tunnel target is not internal infrastructure
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-fbc643a48f39

| Field | Detail |
|---|---|
| **Source IP** | `195.178.110[.]228` |
| **First Seen** | 2026-12-08 02:50 |
| **Last Seen** | 2026-12-08 02:51 |
| **Session Duration** | 8s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_1f5e1f228dab6096806c20144f095456_small_control'"'"' '"'"'check_1f5e1f228dab6096806c20144f095456'"'"'', printf '\n%s|%s\n' 'check_1f5e1f228dab6096806c20144f095456_small_control' 'check_1f5e1f228dab6096806c20144f095456', sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_1f5e1f228dab6096806c20144f095456_small_math'"'"' "$((55*43+77))"', (55*43+77, printf '\n%s|%s\n' 'check_1f5e1f228dab6096806c20144f095456_small_math' ")"` |
| **TTPs (MITRE)** | T1059.004 · T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-08 02:50:57` | `cowrie.session.connect` |
| `2026-12-08 02:50:58` | `cowrie.client.version` |
| `2026-12-08 02:50:58` | `cowrie.client.kex` |
| `2026-12-08 02:51:00` | `cowrie.login.success` |
| `2026-12-08 02:51:02` | `cowrie.client.size` |
| `2026-12-08 02:51:02` | `cowrie.session.params` |
| `2026-12-08 02:51:03` | `cowrie.command.input` |
| `2026-12-08 02:51:03` | `cowrie.command.input` |
| `2026-12-08 02:51:03` | `cowrie.command.input` |
| `2026-12-08 02:51:03` | `cowrie.command.input` |
| `2026-12-08 02:51:03` | `cowrie.command.input` |
| `2026-12-08 02:51:03` | `cowrie.command.input` |
| `2026-12-08 02:51:03` | `cowrie.command.input` |
| `2026-12-08 02:51:03` | `cowrie.command.input` |
| `2026-12-08 02:51:03` | `cowrie.command.input` |
| … | _47 more event(s) — see ir_cases.json_ |

**Recommended Actions:**
- [ ] Submit `195.178.110[.]228` to AbuseIPDB if not already reported
- [ ] Block `195.178.110[.]228` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-dfe35029b86d

| Field | Detail |
|---|---|
| **Source IP** | `138.226.239[.]234` |
| **First Seen** | 2026-12-08 02:51 |
| **Last Seen** | 2026-12-08 02:51 |
| **Session Duration** | 0s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TCP Tunnel** | ⚠️ `cowrie.direct-tcpip` — port forwarding / proxy attempt |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-08 02:51:04` | `cowrie.session.connect` |
| `2026-12-08 02:51:04` | `cowrie.client.version` |
| `2026-12-08 02:51:04` | `cowrie.client.kex` |
| `2026-12-08 02:51:05` | `cowrie.login.success` |
| `2026-12-08 02:51:05` | `cowrie.direct-tcpip.request` |
| `2026-12-08 02:51:05` | `cowrie.direct-tcpip.ja4` |
| `2026-12-08 02:51:05` | `cowrie.direct-tcpip.data` |
| `2026-12-08 02:51:05` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `138.226.239[.]234` to AbuseIPDB if not already reported
- [ ] Block `138.226.239[.]234` at perimeter firewall / security group
- [ ] Investigate TCP tunnel target — port forwarding via honeypot
- [ ] Confirm tunnel target is not internal infrastructure
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-66fe2fa77012

| Field | Detail |
|---|---|
| **Source IP** | `80.94.95[.]118` |
| **First Seen** | 2026-12-08 02:51 |
| **Last Seen** | 2026-12-08 02:51 |
| **Session Duration** | 0s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TCP Tunnel** | ⚠️ `cowrie.direct-tcpip` — port forwarding / proxy attempt |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-08 02:51:19` | `cowrie.session.connect` |
| `2026-12-08 02:51:19` | `cowrie.client.version` |
| `2026-12-08 02:51:19` | `cowrie.client.kex` |
| `2026-12-08 02:51:19` | `cowrie.login.success` |
| `2026-12-08 02:51:19` | `cowrie.direct-tcpip.request` |
| `2026-12-08 02:51:19` | `cowrie.direct-tcpip.ja4` |
| `2026-12-08 02:51:19` | `cowrie.direct-tcpip.data` |
| `2026-12-08 02:51:20` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `80.94.95[.]118` to AbuseIPDB if not already reported
- [ ] Block `80.94.95[.]118` at perimeter firewall / security group
- [ ] Investigate TCP tunnel target — port forwarding via honeypot
- [ ] Confirm tunnel target is not internal infrastructure
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-ae749a0073a9

| Field | Detail |
|---|---|
| **Source IP** | `182.253.79[.]194` |
| **First Seen** | 2026-12-08 02:52 |
| **Last Seen** | 2026-12-08 02:52 |
| **Session Duration** | 1s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-08 02:52:29` | `cowrie.session.connect` |
| `2026-12-08 02:52:29` | `cowrie.client.version` |
| `2026-12-08 02:52:29` | `cowrie.client.kex` |
| `2026-12-08 02:52:30` | `cowrie.login.success` |
| `2026-12-08 02:52:30` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `182.253.79[.]194` to AbuseIPDB if not already reported
- [ ] Block `182.253.79[.]194` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-7a7a274621a7

| Field | Detail |
|---|---|
| **Source IP** | `195.178.110[.]228` |
| **First Seen** | 2026-12-08 02:52 |
| **Last Seen** | 2026-12-08 02:52 |
| **Session Duration** | 7s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_6d150603e77974394c9b59089083934c_small_control'"'"' '"'"'check_6d150603e77974394c9b59089083934c'"'"'', printf '\n%s|%s\n' 'check_6d150603e77974394c9b59089083934c_small_control' 'check_6d150603e77974394c9b59089083934c', sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_6d150603e77974394c9b59089083934c_small_math'"'"' "$((10*549+87))"', (10*549+87, printf '\n%s|%s\n' 'check_6d150603e77974394c9b59089083934c_small_math' ")"` |
| **TTPs (MITRE)** | T1059.004 · T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-08 02:52:34` | `cowrie.session.connect` |
| `2026-12-08 02:52:34` | `cowrie.client.version` |
| `2026-12-08 02:52:34` | `cowrie.client.kex` |
| `2026-12-08 02:52:36` | `cowrie.login.success` |
| `2026-12-08 02:52:38` | `cowrie.client.size` |
| `2026-12-08 02:52:38` | `cowrie.session.params` |
| `2026-12-08 02:52:39` | `cowrie.command.input` |
| `2026-12-08 02:52:39` | `cowrie.command.input` |
| `2026-12-08 02:52:39` | `cowrie.command.input` |
| `2026-12-08 02:52:39` | `cowrie.command.input` |
| `2026-12-08 02:52:39` | `cowrie.command.input` |
| `2026-12-08 02:52:39` | `cowrie.command.input` |
| `2026-12-08 02:52:39` | `cowrie.command.input` |
| `2026-12-08 02:52:39` | `cowrie.command.input` |
| `2026-12-08 02:52:39` | `cowrie.command.input` |
| … | _47 more event(s) — see ir_cases.json_ |

**Recommended Actions:**
- [ ] Submit `195.178.110[.]228` to AbuseIPDB if not already reported
- [ ] Block `195.178.110[.]228` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### Additional priority cases (350) — compact view

| Case | Severity | Source IP | First Seen | Auth | Cmds | DL | TTPs |
|---|---|---|---|---|---|---|---|
| IR-900937f7e449 | HIGH | `195.178.110[.]228` | 2026-12-08 02:54 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-89d2356da0b3 | HIGH | `195.178.110[.]228` | 2026-12-08 02:55 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-4a7ad2c770e9 | HIGH | `195.178.110[.]228` | 2026-12-08 02:57 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-47e1c94c469a | HIGH | `195.178.110[.]228` | 2026-12-08 02:58 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-f7ae81637a33 | HIGH | `195.178.110[.]228` | 2026-12-08 03:00 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-efd8f4762996 | HIGH | `195.178.110[.]228` | 2026-12-08 03:01 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-c6ff217ddaf1 | HIGH | `195.178.110[.]228` | 2026-12-08 03:03 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-61fc52804fe9 | HIGH | `195.178.110[.]228` | 2026-12-08 03:05 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-af0ca3abae0d | HIGH | `195.178.110[.]228` | 2026-12-08 03:06 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-d0e1e0287266 | HIGH | `195.178.110[.]228` | 2026-12-08 03:08 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-e5a1ce4dcba4 | HIGH | `195.178.110[.]228` | 2026-12-08 03:09 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-590e41bfafc4 | HIGH | `201.124.179[.]118` | 2026-12-08 03:09 | Y | 0 | 0 | `T1078 · T1592` |
| IR-3d0a9c20520c | HIGH | `195.178.110[.]228` | 2026-12-08 03:11 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-7dda92e1dac9 | HIGH | `195.178.110[.]228` | 2026-12-08 03:14 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-1492b7a5266f | HIGH | `195.178.110[.]228` | 2026-12-08 03:15 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-72fe409b4792 | HIGH | `195.178.110[.]228` | 2026-12-08 03:17 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-54ad7fb2dd00 | HIGH | `102.88.137[.]80` | 2026-12-08 03:18 | Y | 2 | 1 | `T1021.004 · T1078 · T1105` |
| IR-d634056f4c17 | HIGH | `102.88.137[.]80` | 2026-12-08 03:18 | Y | 0 | 0 | `T1078 · T1592` |
| IR-349396dbb21d | HIGH | `195.178.110[.]228` | 2026-12-08 03:18 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-76bc2163f99f | HIGH | `195.178.110[.]228` | 2026-12-08 03:20 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-f0a6722aaa1a | HIGH | `195.178.110[.]228` | 2026-12-08 03:21 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-f35960b5f397 | HIGH | `195.178.110[.]228` | 2026-12-08 03:23 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-b9fd8d0f2627 | HIGH | `202.165.22[.]173` | 2026-12-08 03:24 | Y | 0 | 0 | `T1078 · T1592` |
| IR-37f889bb8a71 | HIGH | `195.178.110[.]228` | 2026-12-08 03:25 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-dc35d2150fb5 | HIGH | `195.178.110[.]228` | 2026-12-08 03:26 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-05afc8505f43 | HIGH | `176.53.159[.]196` | 2026-12-08 03:27 | Y | 0 | 0 | `T1078 · T1592` |
| IR-1bfb020213de | HIGH | `195.178.110[.]228` | 2026-12-08 03:27 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-c2492edfca2b | HIGH | `195.178.110[.]228` | 2026-12-08 03:29 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-a0637c3dc646 | HIGH | `195.178.110[.]228` | 2026-12-08 03:30 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-c6e0345ee286 | HIGH | `195.178.110[.]228` | 2026-12-08 03:32 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-e3bfcf3558c1 | HIGH | `195.178.110[.]228` | 2026-12-08 03:33 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-5ecb78814bd7 | HIGH | `195.178.110[.]228` | 2026-12-08 03:34 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-8fe092ba2db7 | HIGH | `195.178.110[.]228` | 2026-12-08 03:36 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-60b58410e289 | HIGH | `195.178.110[.]228` | 2026-12-08 03:37 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-915c119ac6cd | HIGH | `195.178.110[.]228` | 2026-12-08 03:39 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-88d5fe7b4a2c | HIGH | `195.178.110[.]228` | 2026-12-08 03:40 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-3d0f0c1dbd1c | HIGH | `195.178.110[.]228` | 2026-12-08 03:42 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-5ba2f3cda2a4 | HIGH | `195.178.110[.]228` | 2026-12-08 03:43 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-4792f5745ba3 | HIGH | `195.178.110[.]228` | 2026-12-08 03:45 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-ad3ddffeea48 | HIGH | `195.178.110[.]228` | 2026-12-08 03:46 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-dd13021fcec1 | HIGH | `195.178.110[.]228` | 2026-12-08 03:47 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-b1d0c64a469f | HIGH | `195.178.110[.]228` | 2026-12-08 03:49 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-bd1a4ebd20cc | HIGH | `201.79.102[.]82` | 2026-12-08 03:50 | Y | 1 | 0 | `T1078 · T1592` |
| IR-c6e95c25f40f | HIGH | `78.128.112[.]74` | 2026-12-08 04:10 | Y | 1 | 0 | `T1078 · T1592` |
| IR-bb957f298f16 | HIGH | `81.218.86[.]52` | 2026-12-08 04:22 | Y | 0 | 0 | `T1078 · T1592` |
| IR-c1a42c25ebdf | HIGH | `213.32.19[.]170` | 2026-12-08 04:22 | Y | 0 | 0 | `T1078 · T1592` |
| IR-77a7c82525bd | HIGH | `210.172.166[.]75` | 2026-12-08 04:30 | Y | 0 | 0 | `T1078 · T1592` |
| IR-eafd04a49172 | HIGH | `35.206.171[.]144` | 2026-12-08 04:32 | Y | 0 | 0 | `T1078 · T1592` |
| IR-58105e5678f1 | HIGH | `58.69.56[.]44` | 2026-12-08 04:38 | Y | 0 | 0 | `T1078 · T1592` |
| IR-210e5c1c52f0 | HIGH | `35.210.83[.]18` | 2026-12-08 04:40 | Y | 3 | 0 | `T1078` |
| IR-d22e67079d77 | HIGH | `35.210.83[.]18` | 2026-12-08 04:41 | Y | 1 | 0 | `T1078` |
| IR-8fe392b9c3f8 | HIGH | `43.167.161[.]123` | 2026-12-08 04:43 | Y | 0 | 0 | `T1078 · T1592` |
| IR-de9ef26f6add | HIGH | `80.94.95[.]118` | 2026-12-08 04:54 | Y | 0 | 0 | `T1078 · T1592` |
| IR-516b92d63a36 | HIGH | `138.226.239[.]234` | 2026-12-08 04:54 | Y | 0 | 0 | `T1078 · T1592` |
| IR-a9b550de08c9 | HIGH | `77.90.185[.]29` | 2026-12-08 04:54 | Y | 0 | 0 | `T1078 · T1592` |
| IR-3ef50630e98f | HIGH | `35.206.145[.]105` | 2026-12-08 04:55 | Y | 3 | 0 | `T1078` |
| IR-882cbd62f511 | HIGH | `138.226.239[.]233` | 2026-12-08 04:57 | Y | 0 | 0 | `T1078 · T1592` |
| IR-58e1abf06dfe | HIGH | `176.53.159[.]196` | 2026-12-08 05:00 | Y | 0 | 0 | `T1078 · T1592` |
| IR-cb4527ccbfb9 | HIGH | `102.88.137[.]80` | 2026-12-08 05:02 | Y | 2 | 1 | `T1021.004 · T1078 · T1105` |
| IR-feef132e94e1 | HIGH | `102.88.137[.]80` | 2026-12-08 05:02 | Y | 0 | 0 | `T1078 · T1592` |
| IR-ba06359b6efe | HIGH | `51.68.226[.]87` | 2026-12-08 05:05 | Y | 0 | 0 | `T1078 · T1592` |
| IR-f0e5c74961f7 | HIGH | `197.5.145[.]150` | 2026-12-08 05:08 | Y | 0 | 0 | `T1078 · T1592` |
| IR-54e730c5a3ee | HIGH | `50.6.205[.]197` | 2026-12-08 05:08 | Y | 0 | 0 | `T1078 · T1592` |
| IR-af238c2c0811 | HIGH | `164.52.105[.]37` | 2026-12-08 05:08 | Y | 0 | 0 | `T1078 · T1592` |
| IR-67c4297bfdb2 | HIGH | `195.15.215[.]207` | 2026-12-08 05:13 | Y | 0 | 0 | `T1078 · T1592` |
| IR-17735650bdb9 | HIGH | `129.121.101[.]28` | 2026-12-08 05:14 | Y | 0 | 0 | `T1078 · T1592` |
| IR-2dd662600115 | HIGH | `129.121.97[.]237` | 2026-12-08 05:15 | Y | 0 | 0 | `T1078 · T1592` |
| IR-c14007fd169f | HIGH | `78.142.230[.]207` | 2026-12-08 05:16 | Y | 0 | 0 | `T1078 · T1592` |
| IR-5823fe205f2a | HIGH | `35.206.177[.]26` | 2026-12-08 05:19 | Y | 3 | 0 | `T1078` |
| IR-ab9fcecaaca4 | HIGH | `35.210.22[.]147` | 2026-12-08 05:39 | Y | 0 | 0 | `T1078 · T1592` |
| IR-baa8c546c548 | HIGH | `78.17.187[.]4` | 2026-12-08 05:46 | Y | 1 | 0 | `T1078 · T1083 · T1592` |
| IR-91ae20cf273e | HIGH | `172.200.195[.]165` | 2026-12-08 05:47 | Y | 0 | 0 | `T1078 · T1592` |
| IR-4d9f57e4552a | HIGH | `190.221.188[.]218` | 2026-12-08 06:06 | Y | 0 | 0 | `T1078 · T1592` |
| IR-6252acf9d18e | HIGH | `58.222.244[.]226` | 2026-12-08 06:06 | Y | 2 | 1 | `T1021.004 · T1078 · T1105` |
| IR-920bfd4a5692 | HIGH | `58.222.244[.]226` | 2026-12-08 06:06 | Y | 0 | 0 | `T1078 · T1592` |
| IR-3d09d095089f | HIGH | `103.189.89[.]145` | 2026-12-08 06:08 | Y | 0 | 0 | `T1078 · T1592` |
| IR-991d4c5eaf8c | HIGH | `129.121.97[.]74` | 2026-12-08 06:11 | Y | 0 | 0 | `T1078 · T1592` |
| IR-47d28541e4fa | HIGH | `49.72.212[.]22` | 2026-12-08 06:11 | Y | 2 | 1 | `T1021.004 · T1078 · T1105` |
| IR-bd78e697dd54 | HIGH | `49.72.212[.]22` | 2026-12-08 06:11 | Y | 0 | 0 | `T1078 · T1592` |
| IR-d688bb2c5021 | HIGH | `195.178.110[.]204` | 2026-12-08 06:12 | Y | 0 | 0 | `T1078` |
| IR-5a8ef1ad746d | HIGH | `219.77.169[.]219` | 2026-12-08 06:13 | Y | 0 | 0 | `T1078 · T1592` |
| IR-d872ea1b5feb | HIGH | `138.124.116[.]194` | 2026-12-08 06:14 | Y | 4 | 0 | `T1078` |
| IR-f5349f6e034e | HIGH | `179.184.0[.]32` | 2026-12-08 06:15 | Y | 0 | 0 | `T1078 · T1592` |
| IR-d49838139c98 | HIGH | `221.163.5[.]228` | 2026-12-08 06:19 | Y | 0 | 0 | `T1078 · T1592` |
| IR-0346f0d95240 | HIGH | `138.124.116[.]194` | 2026-12-08 06:42 | Y | 0 | 0 | `T1078` |
| IR-5c51a1d9e22c | HIGH | `186.64.123[.]242` | 2026-12-08 06:46 | Y | 0 | 0 | `T1078 · T1592` |
| IR-a1fb0eded080 | HIGH | `196.92.7[.]249` | 2026-12-08 06:47 | Y | 0 | 0 | `T1078 · T1592` |
| IR-a60304ee35a8 | HIGH | `80.94.95[.]118` | 2026-12-08 06:59 | Y | 0 | 0 | `T1078 · T1592` |
| IR-3dfb1dcb57bc | HIGH | `77.90.185[.]29` | 2026-12-08 06:59 | Y | 0 | 0 | `T1078 · T1592` |
| IR-f2cf3c0c44c7 | HIGH | `138.226.239[.]234` | 2026-12-08 07:00 | Y | 0 | 0 | `T1078 · T1592` |
| IR-b87b1c050e8f | HIGH | `103.69.96[.]120` | 2026-12-08 07:05 | Y | 0 | 0 | `T1078 · T1592` |
| IR-1bf14d574d07 | HIGH | `59.153.151[.]173` | 2026-12-08 07:14 | Y | 0 | 0 | `T1078 · T1592` |
| IR-a7664ef0c3b4 | HIGH | `185.144.55[.]16` | 2026-12-08 07:24 | Y | 5 | 0 | `T1059.004 · T1078 · T1083` |
| IR-067de7a84a75 | HIGH | `176.53.159[.]196` | 2026-12-08 07:55 | Y | 0 | 0 | `T1078 · T1592` |
| IR-9b74c4b64fc9 | HIGH | `158.51.96[.]38` | 2026-12-08 08:00 | Y | 0 | 0 | `T1078 · T1105 · T1592` |
| IR-d20e2a7ff922 | HIGH | `92.118.39[.]49` | 2026-12-08 08:08 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-1ff22a5cefd5 | HIGH | `78.128.112[.]74` | 2026-12-08 08:26 | Y | 1 | 0 | `T1078 · T1592` |
| IR-5776009ed420 | HIGH | `176.53.159[.]196` | 2026-12-08 08:28 | Y | 0 | 0 | `T1078 · T1592` |
| IR-10b516fbf81f | HIGH | `45.172.152[.]74` | 2026-12-08 09:00 | Y | 0 | 0 | `T1078 · T1592` |
| IR-4a22ccad06bc | HIGH | `77.90.185[.]29` | 2026-12-08 09:00 | Y | 0 | 0 | `T1078 · T1592` |
_… 250 more priority case(s) in ir_cases.json_

---

## 📡 Reconnaissance Activity — Grouped by Source IP

> Repeated connect/close sessions with no auth success, commands, or downloads.
> Grouped within a 120-minute window per IP to reduce noise.

| IP | Sessions | First Seen | Last Seen | Duration | Login Attempts | TTPs | Severity |
|---|---|---|---|---|---|---|---|
| `104.238.118[.]239` | **2** | 2026-12-08 05:26 | 2026-12-08 06:46 | 1m | 0 | `T1592` | 🟢 LOW |
| `70.32.86[.]195` | **2** | 2026-12-08 00:57 | 2026-12-08 02:21 | 4m | 0 | `T1592` | 🟢 LOW |
| `70.32.86[.]195` | **2** | 2026-12-08 15:42 | 2026-12-08 16:18 | 2m | 0 | `T1592` | 🟢 LOW |
| `92.118.39[.]49` | **2** | 2026-12-08 07:49 | 2026-12-08 08:11 | 0m | 0 | `T1592` | 🟢 LOW |
| `92.118.39[.]77` | **2** | 2026-12-08 09:57 | 2026-12-08 10:09 | 0m | 1 | `T1110.001 · T1592` | 🟢 LOW |
| `101.33.220[.]205` | 1 | 2026-12-08 00:59 | 2026-12-08 01:01 | 120s | 0 | `T1592` | 🟢 LOW |
| `101.36.121[.]238` | 1 | 2026-12-08 02:10 | 2026-12-08 02:10 | 0s | 0 | `T1592` | 🟢 LOW |
| `102.135.110[.]32` | 1 | 2026-12-08 01:33 | 2026-12-08 01:34 | 30s | 0 | `T1592` | 🟢 LOW |
| `102.204.4[.]28` | 1 | 2026-12-08 20:02 | 2026-12-08 20:02 | 0s | 0 | `T1592` | 🟢 LOW |
| `102.88.137[.]145` | 1 | 2026-12-08 09:07 | 2026-12-08 09:07 | 0s | 0 | `T1592` | 🟢 LOW |
| `103.186.128[.]10` | 1 | 2026-12-08 09:01 | 2026-12-08 09:01 | 0s | 0 | `T1592` | 🟢 LOW |
| `103.189.89[.]145` | 1 | 2026-12-08 06:08 | 2026-12-08 06:08 | 0s | 0 | `T1592` | 🟢 LOW |
| `103.29.70[.]204` | 1 | 2026-12-08 12:17 | 2026-12-08 12:18 | 10s | 0 | `T1592` | 🟢 LOW |
| `103.69.96[.]120` | 1 | 2026-12-08 07:05 | 2026-12-08 07:05 | 0s | 0 | `T1592` | 🟢 LOW |
| `103.69.96[.]120` | 1 | 2026-12-08 10:57 | 2026-12-08 10:57 | 0s | 0 | `T1592` | 🟢 LOW |
| `103.91.246[.]101` | 1 | 2026-12-08 09:02 | 2026-12-08 09:02 | 0s | 0 | `T1592` | 🟢 LOW |
| `104.131.37[.]35` | 1 | 2026-12-08 04:15 | 2026-12-08 04:15 | 0s | 0 | `T1592` | 🟢 LOW |
| `104.248.201[.]187` | 1 | 2026-12-08 10:56 | 2026-12-08 10:56 | 0s | 0 | `T1592` | 🟢 LOW |
| `111.33.71[.]238` | 1 | 2026-12-08 13:24 | 2026-12-08 13:24 | 0s | 0 | `T1592` | 🟢 LOW |
| `111.33.71[.]238` | 1 | 2026-12-08 15:40 | 2026-12-08 15:40 | 0s | 0 | `T1592` | 🟢 LOW |
| `113.253.141[.]201` | 1 | 2026-12-08 09:05 | 2026-12-08 09:06 | 23s | 0 | `T1592` | 🟢 LOW |
| `118.169.73[.]13` | 1 | 2026-12-08 04:50 | 2026-12-08 04:50 | 29s | 0 | `T1592` | 🟢 LOW |
| `119.204.110[.]172` | 1 | 2026-12-08 04:23 | 2026-12-08 04:23 | 18s | 0 | `T1592` | 🟢 LOW |
| `120.27.122[.]227` | 1 | 2026-12-08 18:47 | 2026-12-08 18:47 | 1s | 0 | `T1592` | 🟢 LOW |
| `121.43.60[.]61` | 1 | 2026-12-08 01:05 | 2026-12-08 01:07 | 120s | 0 | `T1592` | 🟢 LOW |
| `122.168.123[.]73` | 1 | 2026-12-08 17:56 | 2026-12-08 17:56 | 0s | 0 | `T1592` | 🟢 LOW |
| `122.199.225[.]53` | 1 | 2026-12-08 09:07 | 2026-12-08 09:07 | 0s | 0 | `T1592` | 🟢 LOW |
| `124.18.182[.]99` | 1 | 2026-12-08 10:43 | 2026-12-08 10:43 | 0s | 0 | `T1592` | 🟢 LOW |
| `129.121.101[.]28` | 1 | 2026-12-08 05:14 | 2026-12-08 05:14 | 0s | 0 | `T1592` | 🟢 LOW |
| `129.121.151[.]7` | 1 | 2026-12-08 02:15 | 2026-12-08 02:15 | 0s | 0 | `T1592` | 🟢 LOW |
| `129.121.97[.]237` | 1 | 2026-12-08 05:15 | 2026-12-08 05:15 | 0s | 0 | `T1592` | 🟢 LOW |
| `129.121.97[.]74` | 1 | 2026-12-08 06:11 | 2026-12-08 06:11 | 0s | 0 | `T1592` | 🟢 LOW |
| `13.89.123[.]168` | 1 | 2026-12-08 03:24 | 2026-12-08 03:24 | 9s | 0 | `T1592` | 🟢 LOW |
| `139.59.37[.]187` | 1 | 2026-12-08 11:36 | 2026-12-08 11:36 | 0s | 0 | `T1592` | 🟢 LOW |
| `14.103.117[.]85` | 1 | 2026-12-08 19:15 | 2026-12-08 19:17 | 120s | 0 | `T1592` | 🟢 LOW |
| `14.194.125[.]58` | 1 | 2026-12-08 13:40 | 2026-12-08 13:40 | 0s | 0 | `T1592` | 🟢 LOW |
| `151.243.11[.]104` | 1 | 2026-12-08 09:08 | 2026-12-08 09:08 | 4s | 0 | `T1592` | 🟢 LOW |
| `151.243.11[.]107` | 1 | 2026-12-08 09:08 | 2026-12-08 09:08 | 3s | 0 | `T1592` | 🟢 LOW |
| `151.245.151[.]117` | 1 | 2026-12-08 17:29 | 2026-12-08 17:29 | 0s | 0 | `T1592` | 🟢 LOW |
| `151.245.151[.]43` | 1 | 2026-12-08 17:39 | 2026-12-08 17:39 | 0s | 0 | `T1592` | 🟢 LOW |
| `151.245.151[.]71` | 1 | 2026-12-08 17:57 | 2026-12-08 17:57 | 0s | 0 | `T1592` | 🟢 LOW |
| `152.32.213[.]85` | 1 | 2026-12-08 12:51 | 2026-12-08 12:52 | 15s | 0 | `T1592` | 🟢 LOW |
| `152.32.254[.]89` | 1 | 2026-12-08 11:46 | 2026-12-08 11:46 | 0s | 0 | `T1592` | 🟢 LOW |
| `154.221.20[.]92` | 1 | 2026-12-08 13:17 | 2026-12-08 13:17 | 0s | 0 | `T1592` | 🟢 LOW |
| `159.65.113[.]136` | 1 | 2026-12-08 05:16 | 2026-12-08 05:16 | 0s | 0 | `T1592` | 🟢 LOW |
| `164.52.105[.]37` | 1 | 2026-12-08 05:08 | 2026-12-08 05:08 | 0s | 0 | `T1592` | 🟢 LOW |
| `165.22.105[.]175` | 1 | 2026-12-08 01:53 | 2026-12-08 01:53 | 19s | 0 | `T1592` | 🟢 LOW |
| `165.22.105[.]175` | 1 | 2026-12-08 04:26 | 2026-12-08 04:28 | 98s | 0 | `T1592` | 🟢 LOW |
| `165.22.105[.]175` | 1 | 2026-12-08 08:52 | 2026-12-08 08:52 | 23s | 0 | `T1592` | 🟢 LOW |
| `165.227.204[.]92` | 1 | 2026-12-08 09:40 | 2026-12-08 09:40 | 0s | 0 | `T1592` | 🟢 LOW |
| `166.62.41[.]96` | 1 | 2026-12-08 04:23 | 2026-12-08 04:23 | 38s | 0 | `T1592` | 🟢 LOW |
| `172.104.11[.]46` | 1 | 2026-12-08 19:08 | 2026-12-08 19:08 | 0s | 0 | `T1592` | 🟢 LOW |
| `172.105.128[.]13` | 1 | 2026-12-08 10:46 | 2026-12-08 10:46 | 0s | 0 | `T1592` | 🟢 LOW |
| `172.200.195[.]165` | 1 | 2026-12-08 05:47 | 2026-12-08 05:47 | 0s | 0 | `T1592` | 🟢 LOW |
| `172.235.41[.]110` | 1 | 2026-12-08 10:45 | 2026-12-08 10:45 | 0s | 0 | `T1592` | 🟢 LOW |
| `176.120.98[.]70` | 1 | 2026-12-08 14:15 | 2026-12-08 14:15 | 0s | 0 | `T1592` | 🟢 LOW |
| `176.32.193[.]16` | 1 | 2026-12-08 16:11 | 2026-12-08 16:11 | 2s | 0 | `T1592` | 🟢 LOW |
| `179.184.0[.]32` | 1 | 2026-12-08 06:15 | 2026-12-08 06:15 | 0s | 0 | `T1592` | 🟢 LOW |
| `18.116.101[.]220` | 1 | 2026-12-08 07:50 | 2026-12-08 07:50 | 9s | 0 | `T1592` | 🟢 LOW |
| `18.218.118[.]203` | 1 | 2026-12-08 05:25 | 2026-12-08 05:25 | 0s | 0 | `T1592` | 🟢 LOW |
| `181.45.183[.]129` | 1 | 2026-12-08 12:17 | 2026-12-08 12:17 | 14s | 0 | `T1592` | 🟢 LOW |
| `181.46.22[.]77` | 1 | 2026-12-08 17:41 | 2026-12-08 17:41 | 0s | 0 | `T1592` | 🟢 LOW |
| `182.242.168[.]104` | 1 | 2026-12-08 04:51 | 2026-12-08 04:51 | 2s | 0 | `T1592` | 🟢 LOW |
| `182.253.79[.]194` | 1 | 2026-12-08 02:52 | 2026-12-08 02:52 | 0s | 0 | `T1592` | 🟢 LOW |
| `185.247.137[.]162` | 1 | 2026-12-08 16:54 | 2026-12-08 16:54 | 2s | 0 | `T1592` | 🟢 LOW |
| `186.64.123[.]242` | 1 | 2026-12-08 06:46 | 2026-12-08 06:46 | 0s | 0 | `T1592` | 🟢 LOW |
| `187.120.25[.]148` | 1 | 2026-12-08 04:11 | 2026-12-08 04:11 | 12s | 0 | `T1592` | 🟢 LOW |
| `189.143.90[.]66` | 1 | 2026-12-08 09:43 | 2026-12-08 09:43 | 0s | 0 | `T1592` | 🟢 LOW |
| `190.109.124[.]216` | 1 | 2026-12-08 18:40 | 2026-12-08 18:40 | 0s | 0 | `T1592` | 🟢 LOW |
| `190.221.188[.]218` | 1 | 2026-12-08 06:06 | 2026-12-08 06:06 | 0s | 0 | `T1592` | 🟢 LOW |
| `190.55.17[.]82` | 1 | 2026-12-08 04:06 | 2026-12-08 04:06 | 0s | 0 | `T1592` | 🟢 LOW |
| `191.80.247[.]135` | 1 | 2026-12-08 03:09 | 2026-12-08 03:09 | 0s | 0 | `T1592` | 🟢 LOW |
| `194.44.131[.]244` | 1 | 2026-12-08 01:37 | 2026-12-08 01:37 | 0s | 0 | `T1592` | 🟢 LOW |
| `195.15.215[.]207` | 1 | 2026-12-08 05:13 | 2026-12-08 05:13 | 0s | 0 | `T1592` | 🟢 LOW |
| `195.178.110[.]228` | 1 | 2026-12-08 02:47 | 2026-12-08 02:47 | 3s | 1 | `T1110.001 · T1592` | 🟢 LOW |
| `195.178.110[.]232` | 1 | 2026-12-08 15:39 | 2026-12-08 15:39 | 4s | 1 | `T1110.001 · T1592` | 🟢 LOW |
| `195.96.139[.]83` | 1 | 2026-12-08 06:52 | 2026-12-08 06:52 | 1s | 0 | `T1592` | 🟢 LOW |
| `196.92.7[.]247` | 1 | 2026-12-08 06:47 | 2026-12-08 06:47 | 0s | 0 | `T1592` | 🟢 LOW |
| `197.5.145[.]150` | 1 | 2026-12-08 05:08 | 2026-12-08 05:08 | 0s | 0 | `T1592` | 🟢 LOW |
| `198.52.141[.]27` | 1 | 2026-12-08 05:58 | 2026-12-08 05:59 | 26s | 0 | `T1592` | 🟢 LOW |
| `20.84.113[.]94` | 1 | 2026-12-08 04:47 | 2026-12-08 04:47 | 0s | 0 | `T1592` | 🟢 LOW |
| `200.138.46[.]6` | 1 | 2026-12-08 20:02 | 2026-12-08 20:02 | 10s | 0 | `T1592` | 🟢 LOW |
| `201.79.102[.]82` | 1 | 2026-12-08 03:50 | 2026-12-08 03:50 | 0s | 0 | `T1592` | 🟢 LOW |
| `202.165.14[.]135` | 1 | 2026-12-08 09:09 | 2026-12-08 09:09 | 0s | 0 | `T1592` | 🟢 LOW |
| `202.165.22[.]173` | 1 | 2026-12-08 03:24 | 2026-12-08 03:24 | 0s | 0 | `T1592` | 🟢 LOW |
| `206.189.63[.]208` | 1 | 2026-12-08 01:45 | 2026-12-08 01:45 | 5s | 0 | `T1592` | 🟢 LOW |
| `206.42.56[.]228` | 1 | 2026-12-08 09:08 | 2026-12-08 09:08 | 0s | 0 | `T1592` | 🟢 LOW |
| `209.99.190[.]186` | 1 | 2026-12-08 19:34 | 2026-12-08 19:34 | 0s | 0 | `T1592` | 🟢 LOW |
| `209.99.190[.]200` | 1 | 2026-12-08 02:06 | 2026-12-08 02:06 | 0s | 0 | `T1592` | 🟢 LOW |
| `211.201.170[.]210` | 1 | 2026-12-08 11:52 | 2026-12-08 11:52 | 0s | 0 | `T1592` | 🟢 LOW |
| `213.32.19[.]170` | 1 | 2026-12-08 04:22 | 2026-12-08 04:22 | 0s | 0 | `T1592` | 🟢 LOW |
| `216.155.93[.]75` | 1 | 2026-12-08 10:44 | 2026-12-08 10:44 | 0s | 0 | `T1592` | 🟢 LOW |
| `219.77.169[.]219` | 1 | 2026-12-08 06:13 | 2026-12-08 06:13 | 0s | 0 | `T1592` | 🟢 LOW |
| `221.127.50[.]104` | 1 | 2026-12-08 12:51 | 2026-12-08 12:51 | 17s | 0 | `T1592` | 🟢 LOW |
| `221.163.5[.]228` | 1 | 2026-12-08 06:19 | 2026-12-08 06:19 | 0s | 0 | `T1592` | 🟢 LOW |
| `221.226.27[.]242` | 1 | 2026-12-08 07:18 | 2026-12-08 07:18 | 0s | 0 | `T1592` | 🟢 LOW |
| `3.129.187[.]38` | 1 | 2026-12-08 07:30 | 2026-12-08 07:30 | 9s | 0 | `T1592` | 🟢 LOW |
| `3.129.187[.]38` | 1 | 2026-12-08 19:05 | 2026-12-08 19:05 | 0s | 0 | `T1592` | 🟢 LOW |
| `3.130.168[.]2` | 1 | 2026-12-08 04:20 | 2026-12-08 04:20 | 0s | 0 | `T1592` | 🟢 LOW |
| `31.148.165[.]175` | 1 | 2026-12-08 20:07 | 2026-12-08 20:08 | 12s | 0 | `T1592` | 🟢 LOW |
| `31.76.20[.]232` | 1 | 2026-12-08 02:05 | 2026-12-08 02:05 | 0s | 0 | `T1592` | 🟢 LOW |
| `35.206.145[.]105` | 1 | 2026-12-08 04:55 | 2026-12-08 04:55 | 0s | 0 | `T1592` | 🟢 LOW |
| `35.206.171[.]144` | 1 | 2026-12-08 04:32 | 2026-12-08 04:32 | 2s | 0 | `T1592` | 🟢 LOW |
| `35.206.177[.]26` | 1 | 2026-12-08 05:19 | 2026-12-08 05:19 | 0s | 0 | `T1592` | 🟢 LOW |
| `35.210.132[.]236` | 1 | 2026-12-08 05:13 | 2026-12-08 05:13 | 0s | 0 | `T1592` | 🟢 LOW |
| `35.210.22[.]147` | 1 | 2026-12-08 05:39 | 2026-12-08 05:39 | 2s | 0 | `T1592` | 🟢 LOW |
| `35.210.83[.]18` | 1 | 2026-12-08 04:40 | 2026-12-08 04:40 | 0s | 0 | `T1592` | 🟢 LOW |
| `36.134.203[.]156` | 1 | 2026-12-08 04:11 | 2026-12-08 04:13 | 120s | 0 | `T1592` | 🟢 LOW |
| `36.255.97[.]240` | 1 | 2026-12-08 05:08 | 2026-12-08 05:08 | 0s | 0 | `T1592` | 🟢 LOW |
| `37.202.234[.]167` | 1 | 2026-12-08 13:42 | 2026-12-08 13:42 | 0s | 0 | `T1592` | 🟢 LOW |
| `37.232.162[.]50` | 1 | 2026-12-08 17:08 | 2026-12-08 17:09 | 12s | 0 | `T1592` | 🟢 LOW |
| `4.210.91[.]174` | 1 | 2026-12-08 02:04 | 2026-12-08 02:04 | 0s | 0 | `T1592` | 🟢 LOW |
| `4.210.91[.]174` | 1 | 2026-12-08 13:20 | 2026-12-08 13:20 | 0s | 0 | `T1592` | 🟢 LOW |
| `40.124.172[.]27` | 1 | 2026-12-08 04:40 | 2026-12-08 04:40 | 0s | 0 | `T1592` | 🟢 LOW |
| `43.153.121[.]250` | 1 | 2026-12-08 10:42 | 2026-12-08 10:42 | 0s | 0 | `T1592` | 🟢 LOW |
| `43.156.115[.]178` | 1 | 2026-12-08 09:47 | 2026-12-08 09:47 | 0s | 0 | `T1592` | 🟢 LOW |
| `43.159.51[.]254` | 1 | 2026-12-08 09:01 | 2026-12-08 09:01 | 0s | 0 | `T1592` | 🟢 LOW |
| `43.162.96[.]212` | 1 | 2026-12-08 10:45 | 2026-12-08 10:45 | 0s | 0 | `T1592` | 🟢 LOW |
| `43.167.161[.]123` | 1 | 2026-12-08 04:43 | 2026-12-08 04:43 | 0s | 0 | `T1592` | 🟢 LOW |
| `44.220.185[.]156` | 1 | 2026-12-08 11:00 | 2026-12-08 11:00 | 5s | 0 | `T1592` | 🟢 LOW |
| `44.220.95[.]202` | 1 | 2026-12-08 10:28 | 2026-12-08 10:28 | 2s | 0 | `T1592` | 🟢 LOW |
| `45.148.10[.]61` | 1 | 2026-12-08 05:30 | 2026-12-08 05:30 | 0s | 0 | `T1592` | 🟢 LOW |
| `45.148.10[.]61` | 1 | 2026-12-08 12:59 | 2026-12-08 12:59 | 0s | 0 | `T1592` | 🟢 LOW |
| `45.153.26[.]252` | 1 | 2026-12-08 16:07 | 2026-12-08 16:07 | 0s | 0 | `T1592` | 🟢 LOW |
| `45.172.152[.]74` | 1 | 2026-12-08 09:00 | 2026-12-08 09:00 | 0s | 0 | `T1592` | 🟢 LOW |
| `45.77.61[.]56` | 1 | 2026-12-08 13:42 | 2026-12-08 13:42 | 0s | 0 | `T1592` | 🟢 LOW |
| `49.229.72[.]68` | 1 | 2026-12-08 09:38 | 2026-12-08 09:38 | 0s | 0 | `T1592` | 🟢 LOW |
| `49.72.212[.]22` | 1 | 2026-12-08 06:11 | 2026-12-08 06:11 | 6s | 0 | `T1592` | 🟢 LOW |
| `50.6.205[.]197` | 1 | 2026-12-08 05:08 | 2026-12-08 05:08 | 0s | 0 | `T1592` | 🟢 LOW |
| `50.6.206[.]244` | 1 | 2026-12-08 02:01 | 2026-12-08 02:01 | 0s | 0 | `T1592` | 🟢 LOW |
| `50.6.207[.]212` | 1 | 2026-12-08 10:59 | 2026-12-08 10:59 | 0s | 0 | `T1592` | 🟢 LOW |
| `50.6.207[.]74` | 1 | 2026-12-08 01:42 | 2026-12-08 01:42 | 0s | 0 | `T1592` | 🟢 LOW |
| `51.68.226[.]87` | 1 | 2026-12-08 05:05 | 2026-12-08 05:05 | 0s | 0 | `T1592` | 🟢 LOW |
| `52.17.17[.]185` | 1 | 2026-12-08 01:13 | 2026-12-08 01:13 | 0s | 0 | `T1592` | 🟢 LOW |
| `57.152.33[.]198` | 1 | 2026-12-08 12:55 | 2026-12-08 12:55 | 9s | 0 | `T1592` | 🟢 LOW |
| `58.69.56[.]44` | 1 | 2026-12-08 04:38 | 2026-12-08 04:38 | 0s | 0 | `T1592` | 🟢 LOW |
| `63.41.16[.]4` | 1 | 2026-12-08 09:14 | 2026-12-08 09:14 | 10s | 0 | `T1592` | 🟢 LOW |
| `64.205.72[.]154` | 1 | 2026-12-08 16:46 | 2026-12-08 16:46 | 0s | 0 | `T1592` | 🟢 LOW |
| `64.205.72[.]177` | 1 | 2026-12-08 08:28 | 2026-12-08 08:28 | 0s | 0 | `T1592` | 🟢 LOW |
| `64.227.90[.]185` | 1 | 2026-12-08 18:55 | 2026-12-08 18:55 | 0s | 0 | `T1592` | 🟢 LOW |
| `64.62.197[.]48` | 1 | 2026-12-08 05:03 | 2026-12-08 05:03 | 2s | 0 | `T1592` | 🟢 LOW |
| `64.89.160[.]135` | 1 | 2026-12-08 04:58 | 2026-12-08 04:58 | 0s | 0 | `T1592` | 🟢 LOW |
| `65.49.1[.]192` | 1 | 2026-12-08 04:19 | 2026-12-08 04:19 | 0s | 0 | `T1592` | 🟢 LOW |
| `65.49.20[.]69` | 1 | 2026-12-08 09:45 | 2026-12-08 09:45 | 0s | 0 | `T1592` | 🟢 LOW |
| `66.132.172[.]111` | 1 | 2026-12-08 13:31 | 2026-12-08 13:32 | 14s | 0 | `T1592` | 🟢 LOW |
| `66.132.172[.]197` | 1 | 2026-12-08 13:32 | 2026-12-08 13:32 | 15s | 0 | `T1592` | 🟢 LOW |
| `66.132.186[.]184` | 1 | 2026-12-08 02:32 | 2026-12-08 02:32 | 1s | 0 | `T1592` | 🟢 LOW |
| `66.132.186[.]184` | 1 | 2026-12-08 13:32 | 2026-12-08 13:32 | 14s | 0 | `T1592` | 🟢 LOW |
| `66.132.195[.]111` | 1 | 2026-12-08 14:31 | 2026-12-08 14:31 | 1s | 0 | `T1592` | 🟢 LOW |
| `66.132.195[.]115` | 1 | 2026-12-08 14:32 | 2026-12-08 14:32 | 15s | 0 | `T1592` | 🟢 LOW |
| `66.132.195[.]172` | 1 | 2026-12-08 14:32 | 2026-12-08 14:33 | 15s | 0 | `T1592` | 🟢 LOW |
| `66.132.195[.]79` | 1 | 2026-12-08 14:33 | 2026-12-08 14:33 | 15s | 0 | `T1592` | 🟢 LOW |
| `66.205.236[.]194` | 1 | 2026-12-08 14:59 | 2026-12-08 14:59 | 13s | 0 | `T1592` | 🟢 LOW |
| `70.32.86[.]195` | 1 | 2026-12-08 06:08 | 2026-12-08 06:10 | 120s | 0 | `T1592` | 🟢 LOW |
| `70.32.86[.]195` | 1 | 2026-12-08 10:00 | 2026-12-08 10:02 | 120s | 0 | `T1592` | 🟢 LOW |
| `70.32.86[.]195` | 1 | 2026-12-08 12:31 | 2026-12-08 12:33 | 120s | 0 | `T1592` | 🟢 LOW |
| `70.32.86[.]195` | 1 | 2026-12-08 18:39 | 2026-12-08 18:41 | 120s | 0 | `T1592` | 🟢 LOW |
| `71.6.146[.]130` | 1 | 2026-12-08 09:39 | 2026-12-08 09:39 | 0s | 0 | `T1592` | 🟢 LOW |
| `71.6.146[.]185` | 1 | 2026-12-08 04:15 | 2026-12-08 04:15 | 0s | 0 | `T1592` | 🟢 LOW |
| `71.6.167[.]142` | 1 | 2026-12-08 18:37 | 2026-12-08 18:37 | 0s | 0 | `T1592` | 🟢 LOW |
| `77.239.124[.]120` | 1 | 2026-12-08 03:13 | 2026-12-08 03:13 | 0s | 0 | `T1592` | 🟢 LOW |
| `77.239.124[.]120` | 1 | 2026-12-08 06:13 | 2026-12-08 06:13 | 0s | 0 | `T1592` | 🟢 LOW |
| `77.239.124[.]120` | 1 | 2026-12-08 09:07 | 2026-12-08 09:07 | 0s | 0 | `T1592` | 🟢 LOW |
| `77.239.124[.]120` | 1 | 2026-12-08 13:13 | 2026-12-08 13:13 | 0s | 0 | `T1592` | 🟢 LOW |
| `77.239.124[.]120` | 1 | 2026-12-08 16:41 | 2026-12-08 16:41 | 0s | 0 | `T1592` | 🟢 LOW |
| `77.239.124[.]120` | 1 | 2026-12-08 19:38 | 2026-12-08 19:38 | 0s | 0 | `T1592` | 🟢 LOW |
| `77.239.124[.]130` | 1 | 2026-12-08 06:57 | 2026-12-08 06:57 | 0s | 0 | `T1592` | 🟢 LOW |
| `77.239.124[.]130` | 1 | 2026-12-08 11:22 | 2026-12-08 11:22 | 0s | 0 | `T1592` | 🟢 LOW |
| `77.90.185[.]14` | 1 | 2026-12-08 01:28 | 2026-12-08 01:28 | 0s | 0 | `T1592` | 🟢 LOW |
| `77.90.185[.]14` | 1 | 2026-12-08 12:08 | 2026-12-08 12:08 | 0s | 0 | `T1592` | 🟢 LOW |
| `78.101.20[.]105` | 1 | 2026-12-08 02:33 | 2026-12-08 02:33 | 0s | 0 | `T1592` | 🟢 LOW |
| `78.119.143[.]66` | 1 | 2026-12-08 07:58 | 2026-12-08 07:58 | 0s | 0 | `T1592` | 🟢 LOW |
| `78.128.112[.]74` | 1 | 2026-12-08 04:10 | 2026-12-08 04:10 | 6s | 0 | `T1592` | 🟢 LOW |
| `78.128.112[.]74` | 1 | 2026-12-08 08:26 | 2026-12-08 08:26 | 6s | 0 | `T1592` | 🟢 LOW |
| `78.128.112[.]74` | 1 | 2026-12-08 12:37 | 2026-12-08 12:37 | 6s | 0 | `T1592` | 🟢 LOW |
| `78.128.112[.]74` | 1 | 2026-12-08 16:45 | 2026-12-08 16:45 | 6s | 0 | `T1592` | 🟢 LOW |
| `78.128.112[.]74` | 1 | 2026-12-08 20:53 | 2026-12-08 20:53 | 6s | 0 | `T1592` | 🟢 LOW |
| `78.142.230[.]207` | 1 | 2026-12-08 05:16 | 2026-12-08 05:16 | 0s | 0 | `T1592` | 🟢 LOW |
| `79.106.6[.]207` | 1 | 2026-12-08 15:52 | 2026-12-08 15:53 | 12s | 0 | `T1592` | 🟢 LOW |
| `8.134.157[.]132` | 1 | 2026-12-08 05:01 | 2026-12-08 05:01 | 2s | 0 | `T1592` | 🟢 LOW |
| `80.94.92[.]69` | 1 | 2026-12-08 01:57 | 2026-12-08 01:57 | 0s | 0 | `T1592` | 🟢 LOW |
| `80.94.92[.]69` | 1 | 2026-12-08 14:46 | 2026-12-08 14:46 | 0s | 0 | `T1592` | 🟢 LOW |
| `81.218.86[.]52` | 1 | 2026-12-08 04:22 | 2026-12-08 04:22 | 0s | 0 | `T1592` | 🟢 LOW |
| `84.200.192[.]126` | 1 | 2026-12-08 13:35 | 2026-12-08 13:35 | 0s | 0 | `T1592` | 🟢 LOW |
| `85.217.149[.]28` | 1 | 2026-12-08 17:06 | 2026-12-08 17:06 | 0s | 0 | `T1592` | 🟢 LOW |
| `85.217.149[.]32` | 1 | 2026-12-08 09:56 | 2026-12-08 09:56 | 0s | 0 | `T1592` | 🟢 LOW |
| `85.217.149[.]4` | 1 | 2026-12-08 20:17 | 2026-12-08 20:17 | 0s | 0 | `T1592` | 🟢 LOW |
| `85.217.149[.]53` | 1 | 2026-12-08 18:05 | 2026-12-08 18:05 | 0s | 0 | `T1592` | 🟢 LOW |
| `85.217.149[.]61` | 1 | 2026-12-08 15:02 | 2026-12-08 15:02 | 0s | 0 | `T1592` | 🟢 LOW |
| `86.54.31[.]40` | 1 | 2026-12-08 11:08 | 2026-12-08 11:08 | 1s | 0 | `T1592` | 🟢 LOW |
| `91.231.218[.]149` | 1 | 2026-12-08 17:50 | 2026-12-08 17:50 | 0s | 0 | `T1592` | 🟢 LOW |
| `92.118.39[.]64` | 1 | 2026-12-08 11:23 | 2026-12-08 11:23 | 0s | 0 | `T1592` | 🟢 LOW |
| `98.80.4[.]92` | 1 | 2026-12-08 14:52 | 2026-12-08 14:52 | 0s | 0 | `T1592` | 🟢 LOW |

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
| `144.22.238[.]238` | BR | Oracle Corporation | **100** ⚠️ | 17 |
| `186.64.123[.]242` | CL | ZAM LTDA. | **100** ⚠️ | 4 |
| `92.118.39[.]77` | RO | DMZHOST | **100** ⚠️ | 50 |
| `181.46.22[.]77` | AR | Telecentro S.A. - Clientes Residenciales | **100** ⚠️ | 2 |
| `206.189.63[.]208` | DE | DigitalOcean, LLC | **100** ⚠️ | 14 |
| `176.53.159[.]196` | PL | BearShield Technologies S.R.O. | **100** ⚠️ | 50 |
| `50.6.207[.]74` | US | Newfold Digital, Inc. | **100** ⚠️ | 5 |
| `172.235.41[.]110` | US | Linode | **100** ⚠️ | 50 |
| `103.29.70[.]204` | JP | Akamai Connected Cloud / Linode | **100** ⚠️ | 50 |
| `198.52.141[.]27` | CA | Carrytel | **100** ⚠️ | 9 |

---

## 🎯 Top TTPs Observed (MITRE ATT&CK)

| TTP ID | Count |
|---|---|
| [T1592](https://attack.mitre.org/techniques/T1592) | 414 |
| [T1078](https://attack.mitre.org/techniques/T1078) | 389 |
| [T1059.004](https://attack.mitre.org/techniques/T1059/004) | 220 |
| [T1083](https://attack.mitre.org/techniques/T1083) | 9 |
| [T1105](https://attack.mitre.org/techniques/T1105) | 8 |

---

## 🔕 False Positive Summary (86 filtered)

| Reason | Count |
|---|---|
| AbuseIPDB score 0 below threshold 25 | 28 |
| AbuseIPDB score 15 below threshold 25 | 5 |
| AbuseIPDB score 16 below threshold 25 | 2 |
| AbuseIPDB score 17 below threshold 25 | 1 |
| AbuseIPDB score 19 below threshold 25 | 5 |
| AbuseIPDB score 2 below threshold 25 | 3 |
| AbuseIPDB score 20 below threshold 25 | 2 |
| AbuseIPDB score 22 below threshold 25 | 3 |
| AbuseIPDB score 23 below threshold 25 | 3 |
| AbuseIPDB score 24 below threshold 25 | 6 |
| AbuseIPDB score 4 below threshold 25 | 1 |
| AbuseIPDB score 5 below threshold 25 | 1 |
| AbuseIPDB score 9 below threshold 25 | 1 |
| Mass-scanner pattern: no commands, no downloads, ≤2 login attempts | 25 |

> FP threshold: AbuseIPDB score < 25. Known scanner ISPs auto-filtered.

---

## ⚙️ Pipeline Health

| Tool | Role | Status |
|---|---|---|
| Tool 05  | Network Monitor (port 2222) | ✅ HEALTHY |
| Tool 26  | Incident Timeline Generator | ✅ 659 cases |
| Tool 34  | Credential Extractor        | ✅ 799 attempts |
| Tool 35  | SSH Fingerprint Aggregator  | ✅ 31 fingerprints |
| Tool 36  | Command Clustering          | ✅ 239 clusters |
| Tool 27  | Threat Intel Feeder         | ✅ 266 IPs enriched |
| Tool 29  | False Positive Tracker      | ✅ 86 filtered (13.1%) |
| Tool 30  | Metric Exporter             | ✅ stats.json written |
| Tool 30b | ASN Clustering              | ✅ 117 ASNs |
| Tool 31  | Malware Analyzer            | ✅ 49 files |
| Tool 33  | YARA Classifier             | ✅ 39 classified |
| Tool 28  | SOC Handover Report         | ✅ This report (v2.2) |

> **Report grouping:** 375 priority case(s) shown individually · 193 recon entry/entries in table (5 group(s) consolidating 10 session(s)).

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
_Report time: 2026-12-08T22:48:04Z_
