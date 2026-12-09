# 🛡 THIR · SOC Shift Handover Report

| Field | Value |
|---|---|
| **Report Date** | 2026-12-09 |
| **Generated At** | 2026-12-09T08:28:16Z |
| **Shift Time** | 08:28 UTC |
| **Honeypot Status** | ✅ HEALTHY |
| **Source** | Cowrie SSH Honeypot · Oracle Cloud HA · Port 2222 |

---

## 📊 Executive Summary

| Metric | Value |
|---|---|
| Total Sessions Captured | **127** |
| Confirmed Threats | **103** |
| False Positives Filtered | **24** (18.9%) |
| Unique Attacker IPs | **86** |
| Countries of Origin | **29** |
| High Severity Cases | **50** |
| Medium Severity Cases | **0** |
| Low Severity Cases | **77** |
| Malware Samples Analyzed | **9** HIGH · **26** MED · 0 empty upload attempt(s) |

---

## 🔑 Credential Intelligence

| Metric | Value |
|---|---|
| Total Auth Attempts | **166** |
| Unique Credential Pairs | **116** |
| Unique Usernames | **29** |
| Unique Passwords | **104** |
| Successful Auth Pairs | **138** |

**Top Usernames:**

| Username | Attempts |
|---|---|
| `ubuntu` | 59 |
| `root` | 27 |
| `support` | 14 |
| `user` | 9 |
| `Sujan` | 9 |

**Top Passwords:**

| Password | Attempts |
|---|---|
| `support` | 14 |
| `admin` | 13 |
| `masGdokM1` | 9 |
| `123456` | 7 |
| `abcd1234` | 5 |

**Top Credential Pairs:**

| Username | Password | Attempts |
|---|---|---|
| `support` | `support` | 14 |
| `Sujan` | `masGdokM1` | 9 |
| `sshd` | `admin` | 8 |
| `admin` | `admin` | 5 |
| `root` | `abcd1234` | 4 |

**⚠️ Successful Auth Pairs (Priority — cross-reference with IR cases):**

| Username | Password | Source IP | Timestamp |
|---|---|---|---|
| `ubuntu` | `111.com` | `209.99.190.186` | 2026-12-09T00:00:53 |
| `ubuntu` | `111111` | `209.99.190.186` | 2026-12-09T00:03:14 |
| `ubuntu` | `123` | `209.99.190.186` | 2026-12-09T00:05:41 |
| `ubuntu` | `123.123` | `209.99.190.186` | 2026-12-09T00:08:04 |
| `GET / HTTP/1.1` | `Host: 129.80.119.236:2323` | `162.216.149.30` | 2026-12-09T00:08:42 |
| `ubuntu` | `123123` | `209.99.190.186` | 2026-12-09T00:10:30 |
| `ubuntu` | `1234` | `209.99.190.186` | 2026-12-09T00:13:02 |
| `ubuntu` | `123456` | `209.99.190.186` | 2026-12-09T00:15:29 |
| `ubuntu` | `12345678` | `209.99.190.186` | 2026-12-09T00:17:59 |
| `ubuntu` | `123458` | `209.99.190.186` | 2026-12-09T00:20:27 |
| `root` | `xAqljA5GK4h6` | `115.79.192.73` | 2026-12-09T00:22:25 |
| `ubuntu` | `1q2w3e4r` | `209.99.190.186` | 2026-12-09T00:22:50 |
| `user` | `Admin@1234` | `10.0.0.73` | 2026-12-09T00:24:55 |
| `ubuntu` | `1qaz2wsx` | `209.99.190.186` | 2026-12-09T00:25:20 |
| `root` | `111111` | `92.118.39.63` | 2026-12-09T00:26:18 |
| `ubuntu` | `1qaz@WSX3edc` | `209.99.190.186` | 2026-12-09T00:27:47 |
| `ubuntu` | `21ops.comM` | `209.99.190.186` | 2026-12-09T00:30:20 |
| `ubuntu` | `22&%DJO*8Ph@1ZlfyaT^Y8#Iw&Od0B&W` | `209.99.190.186` | 2026-12-09T00:32:57 |
| `ubuntu` | `@P5820-TX` | `209.99.190.186` | 2026-12-09T00:35:25 |
| `ubuntu` | `Aa!@#456` | `209.99.190.186` | 2026-12-09T00:37:59 |
_… 118 more successful pair(s) in credentials.json_

---

## 🖥 SSH Fingerprint Intelligence

| Metric | Value |
|---|---|
| Total Sessions Parsed | **127** |
| Sessions with Fingerprint | **18** |
| Unique HASSH Fingerprints | **18** |

**Client Family Distribution:**

| Client Family | Sessions |
|---|---|
| Go SSH scanner | 47 |
| Unknown | 5 |
| OpenSSH | 3 |
| libssh | 3 |
| Nmap scanner | 1 |

**⚠️ Botnet/Scanner KEX Signatures Detected:**

| HASSH | Signature | Sessions | IPs |
|---|---|---|---|
| `16443846184e...` | Generic scanner | 17 | 11 |
| `7d01d047ace6...` | Mirai/variant | 10 | 4 |
| `2ec37a7cc8da...` | Mirai/variant | 4 | 2 |
| `eff4c24daffc...` | Modern SSH client | 4 | 1 |
| `52c99fce46b6...` | Mirai/variant | 3 | 3 |

**Top Fingerprints:**

| HASSH | Client | Sessions | IPs | Botnet Sig |
|---|---|---|---|---|
| `16443846184e...` | Go SSH scanner | 17 | 11 | Generic scanner |
| `7d01d047ace6...` | Go SSH scanner | 10 | 4 | Mirai/variant |
| `2ec37a7cc8da...` | Go SSH scanner | 4 | 2 | Mirai/variant |
| `eff4c24daffc...` | Go SSH scanner | 4 | 1 | Modern SSH client |
| `52c99fce46b6...` | Go SSH scanner | 3 | 3 | Mirai/variant |
| `dd9bcf093c35...` | Unknown | 3 | 3 | Mirai/variant |
| `95420f9d932d...` | OpenSSH | 3 | 3 | — |
| `f555226df196...` | libssh | 3 | 2 | Mirai/variant |

---

## ⚔️ Attack Campaign Intelligence

| Metric | Value |
|---|---|
| Total Command Clusters | **11** |
| Campaign Clusters | **1** |
| Highest Severity | **HIGH** |

**Active Campaigns:**

| Campaign | Severity | Sessions | IPs | TTPs |
|---|---|---|---|---|
| **mdrfckr SSH Key Injection** | 🔴 HIGH | 2 | 1 | `T1021.004, T1078, T1070, T1140` |

**🔴 HIGH · mdrfckr SSH Key Injection**

> Backdoor SSH key injection campaign. Wipes existing authorized_keys and injects attacker public key.

Representative commands:
```
cd ~; chattr -ia .ssh; lockr -ia .ssh
```
```
cd ~ && rm -rf .ssh && mkdir .ssh && echo "ssh-rsa AAAAB3NzaC1yc2EAAAABJQAAAQEArDp4cun2lhr4KUhBGE7VvAcwdli2a8dbnrTOrbMz1+5O73fcBOx8NVbUT0bUanUV9tJ2/9p7+vD0EpZ3Tz/+0kX34uAx1RV/75GVOmNx+9EuWOnvNoaJe0QXxziIg9eLBHpgLMuakb5+BgTFB+rKJAw9u9FSTDengvS8hX1kNFS4Mjux0hJOK8rvcEmPecjdySYMb66nylAKGwCEE6WEQHmd1mUPgHwGQ0hWCwsQk13yCGPK5w6hYp5zYkFnvlC8hGmd4Ww+u97k6pfTGTUbJk14ujvcD9iUKQTTWYYjIIu5PmUux5bsZ0R4WFwdIe6+i6rBLAsPKgAySVKPRK+oRw== mdrfckr">>.ssh/authorized_keys && chmod -R go= ~/.ssh && cd ~
```
Source IPs: `45.161.237.220`

---

## 🌐 ASN Cluster Intelligence

| Metric | Value |
|---|---|
| Total IPs Analysed | **86** |
| Unique ASNs | **36** |
| High-Risk ASNs | **28** |
| Anon Infrastructure ASNs | **0** |

**Top Attack ASNs:**

| ASN | Provider | IPs | Risk |
|---|---|---|---|
| `AS0` |  | 33 | HIGH |
| `AS396982` | Google LLC | 7 | LOW |
| `AS15169` | Google LLC | 6 | HIGH |
| `AS6939` | Hurricane Electric LLC | 5 | HIGH |
| `AS398324` | Censys, Inc. | 2 | HIGH |
| `AS31898` | Oracle Corporation | 2 | HIGH |
| `AS4811` | China Telecom (Group) | 2 | HIGH |
| `AS61512` | GIG@NET SOCIEDAD ANONIMA | 1 | HIGH |

---

---

## 🚨 Priority Cases — Immediate Attention (44)

> Cases with auth success, command execution, or file downloads.
> Each requires individual review. Never grouped.

### 🔴 HIGH · IR-2403f1e43da6

| Field | Detail |
|---|---|
| **Source IP** | `209.99.190[.]186` |
| **First Seen** | 2026-12-09 00:00 |
| **Last Seen** | 2026-12-09 00:00 |
| **Session Duration** | 1s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `/bin/./uname -s -v -n -r -m` |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-09 00:00:53` | `cowrie.session.connect` |
| `2026-12-09 00:00:53` | `cowrie.client.version` |
| `2026-12-09 00:00:53` | `cowrie.client.kex` |
| `2026-12-09 00:00:53` | `cowrie.login.success` |
| `2026-12-09 00:00:54` | `cowrie.session.params` |
| `2026-12-09 00:00:54` | `cowrie.command.input` |
| `2026-12-09 00:00:54` | `cowrie.log.closed` |
| `2026-12-09 00:00:54` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `209.99.190[.]186` to AbuseIPDB if not already reported
- [ ] Block `209.99.190[.]186` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-6c0ecadf80a4

| Field | Detail |
|---|---|
| **Source IP** | `115.79.192[.]73` |
| **First Seen** | 2026-12-09 00:22 |
| **Last Seen** | 2026-12-09 00:22 |
| **Session Duration** | 4s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-09 00:22:22` | `cowrie.session.connect` |
| `2026-12-09 00:22:22` | `cowrie.client.version` |
| `2026-12-09 00:22:23` | `cowrie.client.kex` |
| `2026-12-09 00:22:25` | `cowrie.login.success` |
| `2026-12-09 00:22:27` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `115.79.192[.]73` to AbuseIPDB if not already reported
- [ ] Block `115.79.192[.]73` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-91bb02e5954c

| Field | Detail |
|---|---|
| **Source IP** | `92.118.39[.]63` |
| **First Seen** | 2026-12-09 00:26 |
| **Last Seen** | 2026-12-09 00:26 |
| **Session Duration** | 14s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_fea38bd0bcdc87ea34d46a8d827521ad_small_control'"'"' '"'"'check_fea38bd0bcdc87ea34d46a8d827521ad'"'"'', printf '\n%s|%s\n' 'check_fea38bd0bcdc87ea34d46a8d827521ad_small_control' 'check_fea38bd0bcdc87ea34d46a8d827521ad', sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_fea38bd0bcdc87ea34d46a8d827521ad_small_math'"'"' "$((383*117+4))"', (383*117+4, printf '\n%s|%s\n' 'check_fea38bd0bcdc87ea34d46a8d827521ad_small_math' ")"` |
| **TTPs (MITRE)** | T1059.004 · T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-09 00:26:15` | `cowrie.session.connect` |
| `2026-12-09 00:26:15` | `cowrie.client.version` |
| `2026-12-09 00:26:15` | `cowrie.client.kex` |
| `2026-12-09 00:26:18` | `cowrie.login.success` |
| `2026-12-09 00:26:20` | `cowrie.client.size` |
| `2026-12-09 00:26:21` | `cowrie.session.params` |
| `2026-12-09 00:26:21` | `cowrie.command.input` |
| `2026-12-09 00:26:21` | `cowrie.command.input` |
| `2026-12-09 00:26:21` | `cowrie.command.input` |
| `2026-12-09 00:26:21` | `cowrie.command.input` |
| `2026-12-09 00:26:21` | `cowrie.command.input` |
| `2026-12-09 00:26:21` | `cowrie.command.input` |
| `2026-12-09 00:26:21` | `cowrie.command.input` |
| `2026-12-09 00:26:21` | `cowrie.command.input` |
| `2026-12-09 00:26:21` | `cowrie.command.input` |
| … | _47 more event(s) — see ir_cases.json_ |

**Recommended Actions:**
- [ ] Submit `92.118.39[.]63` to AbuseIPDB if not already reported
- [ ] Block `92.118.39[.]63` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-00ef0d5444f2

| Field | Detail |
|---|---|
| **Source IP** | `176.53.159[.]196` |
| **First Seen** | 2026-12-09 00:49 |
| **Last Seen** | 2026-12-09 00:49 |
| **Session Duration** | 0s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TCP Tunnel** | ⚠️ `cowrie.direct-tcpip` — port forwarding / proxy attempt |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-09 00:49:46` | `cowrie.session.connect` |
| `2026-12-09 00:49:46` | `cowrie.client.version` |
| `2026-12-09 00:49:47` | `cowrie.client.kex` |
| `2026-12-09 00:49:47` | `cowrie.login.success` |
| `2026-12-09 00:49:47` | `cowrie.direct-tcpip.request` |
| `2026-12-09 00:49:47` | `cowrie.direct-tcpip.data` |
| `2026-12-09 00:49:47` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `176.53.159[.]196` to AbuseIPDB if not already reported
- [ ] Block `176.53.159[.]196` at perimeter firewall / security group
- [ ] Investigate TCP tunnel target — port forwarding via honeypot
- [ ] Confirm tunnel target is not internal infrastructure
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-f09a47bc8c5a

| Field | Detail |
|---|---|
| **Source IP** | `92.118.39[.]63` |
| **First Seen** | 2026-12-09 00:50 |
| **Last Seen** | 2026-12-09 00:50 |
| **Session Duration** | 10s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-09 00:50:47` | `cowrie.session.connect` |
| `2026-12-09 00:50:49` | `cowrie.client.version` |
| `2026-12-09 00:50:49` | `cowrie.client.kex` |
| `2026-12-09 00:50:55` | `cowrie.login.success` |
| `2026-12-09 00:50:58` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `92.118.39[.]63` to AbuseIPDB if not already reported
- [ ] Block `92.118.39[.]63` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-afc6a33ea025

| Field | Detail |
|---|---|
| **Source IP** | `78.128.112[.]74` |
| **First Seen** | 2026-12-09 00:58 |
| **Last Seen** | 2026-12-09 00:58 |
| **Session Duration** | 2s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `echo 'SSH check'` |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-09 00:58:52` | `cowrie.session.connect` |
| `2026-12-09 00:58:52` | `cowrie.client.version` |
| `2026-12-09 00:58:52` | `cowrie.client.kex` |
| `2026-12-09 00:58:52` | `cowrie.login.success` |
| `2026-12-09 00:58:54` | `cowrie.session.params` |
| `2026-12-09 00:58:54` | `cowrie.command.input` |
| `2026-12-09 00:58:54` | `cowrie.log.closed` |
| `2026-12-09 00:58:54` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `78.128.112[.]74` to AbuseIPDB if not already reported
- [ ] Block `78.128.112[.]74` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-a9abb4e968ff

| Field | Detail |
|---|---|
| **Source IP** | `43.106.17[.]250` |
| **First Seen** | 2026-12-09 01:23 |
| **Last Seen** | 2026-12-09 01:23 |
| **Session Duration** | 30s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `uname -s -m` |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-09 01:23:28` | `cowrie.session.connect` |
| `2026-12-09 01:23:33` | `cowrie.client.version` |
| `2026-12-09 01:23:33` | `cowrie.client.kex` |
| `2026-12-09 01:23:50` | `cowrie.login.success` |
| `2026-12-09 01:23:55` | `cowrie.session.params` |
| `2026-12-09 01:23:55` | `cowrie.command.input` |
| `2026-12-09 01:23:58` | `cowrie.log.closed` |
| `2026-12-09 01:23:58` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `43.106.17[.]250` to AbuseIPDB if not already reported
- [ ] Block `43.106.17[.]250` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-3717d1a40343

| Field | Detail |
|---|---|
| **Source IP** | `138.226.239[.]234` |
| **First Seen** | 2026-12-09 01:31 |
| **Last Seen** | 2026-12-09 01:31 |
| **Session Duration** | 0s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TCP Tunnel** | ⚠️ `cowrie.direct-tcpip` — port forwarding / proxy attempt |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-09 01:31:43` | `cowrie.session.connect` |
| `2026-12-09 01:31:43` | `cowrie.client.version` |
| `2026-12-09 01:31:43` | `cowrie.client.kex` |
| `2026-12-09 01:31:44` | `cowrie.login.success` |
| `2026-12-09 01:31:44` | `cowrie.direct-tcpip.request` |
| `2026-12-09 01:31:44` | `cowrie.direct-tcpip.ja4` |
| `2026-12-09 01:31:44` | `cowrie.direct-tcpip.data` |
| `2026-12-09 01:31:44` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `138.226.239[.]234` to AbuseIPDB if not already reported
- [ ] Block `138.226.239[.]234` at perimeter firewall / security group
- [ ] Investigate TCP tunnel target — port forwarding via honeypot
- [ ] Confirm tunnel target is not internal infrastructure
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-0b0e34b1f21d

| Field | Detail |
|---|---|
| **Source IP** | `80.94.95[.]118` |
| **First Seen** | 2026-12-09 01:33 |
| **Last Seen** | 2026-12-09 01:33 |
| **Session Duration** | 1s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TCP Tunnel** | ⚠️ `cowrie.direct-tcpip` — port forwarding / proxy attempt |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-09 01:33:30` | `cowrie.session.connect` |
| `2026-12-09 01:33:30` | `cowrie.client.version` |
| `2026-12-09 01:33:30` | `cowrie.client.kex` |
| `2026-12-09 01:33:30` | `cowrie.login.success` |
| `2026-12-09 01:33:30` | `cowrie.direct-tcpip.request` |
| `2026-12-09 01:33:31` | `cowrie.direct-tcpip.ja4` |
| `2026-12-09 01:33:31` | `cowrie.direct-tcpip.data` |
| `2026-12-09 01:33:31` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `80.94.95[.]118` to AbuseIPDB if not already reported
- [ ] Block `80.94.95[.]118` at perimeter firewall / security group
- [ ] Investigate TCP tunnel target — port forwarding via honeypot
- [ ] Confirm tunnel target is not internal infrastructure
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-631f0caf1e8f

| Field | Detail |
|---|---|
| **Source IP** | `77.90.185[.]29` |
| **First Seen** | 2026-12-09 01:33 |
| **Last Seen** | 2026-12-09 01:33 |
| **Session Duration** | 0s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TCP Tunnel** | ⚠️ `cowrie.direct-tcpip` — port forwarding / proxy attempt |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-09 01:33:54` | `cowrie.session.connect` |
| `2026-12-09 01:33:54` | `cowrie.client.version` |
| `2026-12-09 01:33:54` | `cowrie.client.kex` |
| `2026-12-09 01:33:54` | `cowrie.login.success` |
| `2026-12-09 01:33:54` | `cowrie.direct-tcpip.request` |
| `2026-12-09 01:33:54` | `cowrie.direct-tcpip.ja4` |
| `2026-12-09 01:33:54` | `cowrie.direct-tcpip.data` |
| `2026-12-09 01:33:54` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `77.90.185[.]29` to AbuseIPDB if not already reported
- [ ] Block `77.90.185[.]29` at perimeter firewall / security group
- [ ] Investigate TCP tunnel target — port forwarding via honeypot
- [ ] Confirm tunnel target is not internal infrastructure
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-5d6960bd1d9b

| Field | Detail |
|---|---|
| **Source IP** | `182.156.1[.]170` |
| **First Seen** | 2026-12-09 01:47 |
| **Last Seen** | 2026-12-09 01:47 |
| **Session Duration** | 1s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-09 01:47:11` | `cowrie.session.connect` |
| `2026-12-09 01:47:11` | `cowrie.client.version` |
| `2026-12-09 01:47:12` | `cowrie.client.kex` |
| `2026-12-09 01:47:12` | `cowrie.login.success` |
| `2026-12-09 01:47:13` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `182.156.1[.]170` to AbuseIPDB if not already reported
- [ ] Block `182.156.1[.]170` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-cf3d5a3529da

| Field | Detail |
|---|---|
| **Source IP** | `94.20.62[.]78` |
| **First Seen** | 2026-12-09 01:48 |
| **Last Seen** | 2026-12-09 01:48 |
| **Session Duration** | 1s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-09 01:48:01` | `cowrie.session.connect` |
| `2026-12-09 01:48:01` | `cowrie.client.version` |
| `2026-12-09 01:48:01` | `cowrie.client.kex` |
| `2026-12-09 01:48:02` | `cowrie.login.success` |
| `2026-12-09 01:48:02` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `94.20.62[.]78` to AbuseIPDB if not already reported
- [ ] Block `94.20.62[.]78` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-9f5cae7ce981

| Field | Detail |
|---|---|
| **Source IP** | `103.155.47[.]50` |
| **First Seen** | 2026-12-09 01:49 |
| **Last Seen** | 2026-12-09 01:49 |
| **Session Duration** | 1s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-09 01:49:08` | `cowrie.session.connect` |
| `2026-12-09 01:49:08` | `cowrie.client.version` |
| `2026-12-09 01:49:08` | `cowrie.client.kex` |
| `2026-12-09 01:49:09` | `cowrie.login.success` |
| `2026-12-09 01:49:09` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `103.155.47[.]50` to AbuseIPDB if not already reported
- [ ] Block `103.155.47[.]50` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-dce973d2795a

| Field | Detail |
|---|---|
| **Source IP** | `137.131.139[.]17` |
| **First Seen** | 2026-12-09 01:49 |
| **Last Seen** | 2026-12-09 01:49 |
| **Session Duration** | 0s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-09 01:49:43` | `cowrie.session.connect` |
| `2026-12-09 01:49:43` | `cowrie.client.version` |
| `2026-12-09 01:49:43` | `cowrie.client.kex` |
| `2026-12-09 01:49:43` | `cowrie.login.success` |
| `2026-12-09 01:49:43` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `137.131.139[.]17` to AbuseIPDB if not already reported
- [ ] Block `137.131.139[.]17` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-2163d2124971

| Field | Detail |
|---|---|
| **Source IP** | `43.167.156[.]43` |
| **First Seen** | 2026-12-09 01:52 |
| **Last Seen** | 2026-12-09 01:52 |
| **Session Duration** | 1s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-09 01:52:00` | `cowrie.session.connect` |
| `2026-12-09 01:52:00` | `cowrie.client.version` |
| `2026-12-09 01:52:00` | `cowrie.client.kex` |
| `2026-12-09 01:52:00` | `cowrie.login.success` |
| `2026-12-09 01:52:01` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `43.167.156[.]43` to AbuseIPDB if not already reported
- [ ] Block `43.167.156[.]43` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-8eca27d3cc20

| Field | Detail |
|---|---|
| **Source IP** | `209.99.190[.]186` |
| **First Seen** | 2026-12-09 02:01 |
| **Last Seen** | 2026-12-09 02:01 |
| **Session Duration** | 1s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `/bin/./uname -s -v -n -r -m` |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-09 02:01:48` | `cowrie.session.connect` |
| `2026-12-09 02:01:48` | `cowrie.client.version` |
| `2026-12-09 02:01:48` | `cowrie.client.kex` |
| `2026-12-09 02:01:48` | `cowrie.login.success` |
| `2026-12-09 02:01:49` | `cowrie.session.params` |
| `2026-12-09 02:01:49` | `cowrie.command.input` |
| `2026-12-09 02:01:49` | `cowrie.log.closed` |
| `2026-12-09 02:01:49` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `209.99.190[.]186` to AbuseIPDB if not already reported
- [ ] Block `209.99.190[.]186` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-76e67c820c3f

| Field | Detail |
|---|---|
| **Source IP** | `195.178.110[.]204` |
| **First Seen** | 2026-12-09 02:03 |
| **Last Seen** | 2026-12-09 02:03 |
| **Session Duration** | 0s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-09 02:03:11` | `cowrie.session.connect` |
| `2026-12-09 02:03:12` | `cowrie.telnet.option` |
| `2026-12-09 02:03:12` | `cowrie.telnet.option` |
| `2026-12-09 02:03:42` | `cowrie.login.success` |
| `2026-12-09 02:03:42` | `cowrie.session.params` |

**Recommended Actions:**
- [ ] Submit `195.178.110[.]204` to AbuseIPDB if not already reported
- [ ] Block `195.178.110[.]204` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-84d2c2785999

| Field | Detail |
|---|---|
| **Source IP** | `114.217.10[.]60` |
| **First Seen** | 2026-12-09 02:17 |
| **Last Seen** | 2026-12-09 02:22 |
| **Session Duration** | 300s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-09 02:17:00` | `cowrie.session.connect` |
| `2026-12-09 02:17:00` | `cowrie.client.version` |
| `2026-12-09 02:17:00` | `cowrie.client.kex` |
| `2026-12-09 02:17:01` | `cowrie.login.success` |
| `2026-12-09 02:22:01` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `114.217.10[.]60` to AbuseIPDB if not already reported
- [ ] Block `114.217.10[.]60` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-ad6e5016e6f5

| Field | Detail |
|---|---|
| **Source IP** | `45.161.237[.]220` |
| **First Seen** | 2026-12-09 02:18 |
| **Last Seen** | 2026-12-09 02:18 |
| **Session Duration** | 9s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `cd ~; chattr -ia .ssh; lockr -ia .ssh, cd ~ && rm -rf .ssh && mkdir .ssh && echo "ssh-rsa AAAAB3NzaC1yc2EAAAABJQAAAQEArDp4cun2lhr4KUhBGE7VvAcwdli2a8dbnrTOrbMz1+5O73fcBOx8NVbUT0bUanUV9tJ2/9p7+vD0EpZ3Tz/+0kX34uAx1RV/75GVOmNx+9EuWOnvNoaJe0QXxziIg9eLBHpgLMuakb5+BgTFB+rKJAw9u9FSTDengvS8hX1kNFS4Mjux0hJOK8rvcEmPecjdySYMb66nylAKGwCEE6WEQHmd1mUPgHwGQ0hWCwsQk13yCGPK5w6hYp5zYkFnvlC8hGmd4Ww+u97k6pfTGTUbJk14ujvcD9iUKQTTWYYjIIu5PmUux5bsZ0R4WFwdIe6+i6rBLAsPKgAySVKPRK+oRw== mdrfckr">>.ssh/authorized_keys && chmod -R go= ~/.ssh && cd ~` |
| **Download Attempts** | a8460f446be540410004b1a8db4083773fa46f7fe76fa84219c93daa1669f8f2 |
| **TTPs (MITRE)** | T1021.004 · T1078 · T1105 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-09 02:18:15` | `cowrie.session.connect` |
| `2026-12-09 02:18:15` | `cowrie.client.version` |
| `2026-12-09 02:18:15` | `cowrie.client.kex` |
| `2026-12-09 02:18:15` | `cowrie.login.success` |
| `2026-12-09 02:18:16` | `cowrie.session.params` |
| `2026-12-09 02:18:16` | `cowrie.command.input` |
| `2026-12-09 02:18:16` | `cowrie.command.failed` |
| `2026-12-09 02:18:16` | `cowrie.log.closed` |
| `2026-12-09 02:18:17` | `cowrie.session.params` |
| `2026-12-09 02:18:17` | `cowrie.command.input` |
| `2026-12-09 02:18:17` | `cowrie.session.file_download` |
| `2026-12-09 02:18:17` | `cowrie.log.closed` |
| `2026-12-09 02:18:24` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `45.161.237[.]220` to AbuseIPDB if not already reported
- [ ] Block `45.161.237[.]220` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Submit download hash(es) to VirusTotal
- [ ] Run Tool 31 malware analyzer on captured payload(s)
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-a47662c81e8a

| Field | Detail |
|---|---|
| **Source IP** | `45.161.237[.]220` |
| **First Seen** | 2026-12-09 02:18 |
| **Last Seen** | 2026-12-09 02:18 |
| **Session Duration** | 0s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-09 02:18:17` | `cowrie.session.connect` |
| `2026-12-09 02:18:17` | `cowrie.client.version` |
| `2026-12-09 02:18:17` | `cowrie.client.kex` |
| `2026-12-09 02:18:18` | `cowrie.login.success` |
| `2026-12-09 02:18:18` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `45.161.237[.]220` to AbuseIPDB if not already reported
- [ ] Block `45.161.237[.]220` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-41e417d9337f

| Field | Detail |
|---|---|
| **Source IP** | `35.210.13[.]57` |
| **First Seen** | 2026-12-09 02:18 |
| **Last Seen** | 2026-12-09 02:18 |
| **Session Duration** | 2s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-09 02:18:54` | `cowrie.session.connect` |
| `2026-12-09 02:18:54` | `cowrie.client.version` |
| `2026-12-09 02:18:54` | `cowrie.client.kex` |
| `2026-12-09 02:18:57` | `cowrie.login.success` |
| `2026-12-09 02:18:57` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `35.210.13[.]57` to AbuseIPDB if not already reported
- [ ] Block `35.210.13[.]57` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-9916a2a437b0

| Field | Detail |
|---|---|
| **Source IP** | `176.53.159[.]196` |
| **First Seen** | 2026-12-09 02:34 |
| **Last Seen** | 2026-12-09 02:34 |
| **Session Duration** | 0s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TCP Tunnel** | ⚠️ `cowrie.direct-tcpip` — port forwarding / proxy attempt |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-09 02:34:20` | `cowrie.session.connect` |
| `2026-12-09 02:34:20` | `cowrie.client.version` |
| `2026-12-09 02:34:20` | `cowrie.client.kex` |
| `2026-12-09 02:34:20` | `cowrie.login.success` |
| `2026-12-09 02:34:20` | `cowrie.direct-tcpip.request` |
| `2026-12-09 02:34:20` | `cowrie.direct-tcpip.data` |
| `2026-12-09 02:34:20` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `176.53.159[.]196` to AbuseIPDB if not already reported
- [ ] Block `176.53.159[.]196` at perimeter firewall / security group
- [ ] Investigate TCP tunnel target — port forwarding via honeypot
- [ ] Confirm tunnel target is not internal infrastructure
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-e4bdd31600b7

| Field | Detail |
|---|---|
| **Source IP** | `35.210.170[.]229` |
| **First Seen** | 2026-12-09 03:04 |
| **Last Seen** | 2026-12-09 03:05 |
| **Session Duration** | 2s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-09 03:04:57` | `cowrie.session.connect` |
| `2026-12-09 03:04:57` | `cowrie.client.version` |
| `2026-12-09 03:04:57` | `cowrie.client.kex` |
| `2026-12-09 03:04:59` | `cowrie.login.success` |
| `2026-12-09 03:05:00` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `35.210.170[.]229` to AbuseIPDB if not already reported
- [ ] Block `35.210.170[.]229` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-2b411d80aa8b

| Field | Detail |
|---|---|
| **Source IP** | `14.103.118[.]107` |
| **First Seen** | 2026-12-09 03:29 |
| **Last Seen** | 2026-12-09 03:30 |
| **Session Duration** | 11s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `cat /proc/version 2>/dev/null, for f in /sys/class/dmi/id/sys_vendor /sys/class/dmi/id/product_name /sys/class/dmi/id/bios_vendor /sys/class/dmi/id/board_vendor; do printf '%s=' "$f"; cat "$f" 2>/dev/null | head -c 64; echo; done; printf 'hypervisor_flag='; grep -m1 -o hypervisor /proc/cpuinfo 2>/dev/null; echo; printf 'block='; ls /sys/block 2>/dev/null | tr '\n' ',' | head -c 200; echo; printf 'detectvirt='; (systemd-detect-virt 2>/dev/null || echo '-'); echo; printf 'dockerenv='; ([ -f /.dockerenv ] && echo yes || echo no); echo; prin, systemd-detect-virt 2 > /dev/null, echo -, [ -f /.dockerenv ]` |
| **TTPs (MITRE)** | T1078 · T1083 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-09 03:29:51` | `cowrie.session.connect` |
| `2026-12-09 03:29:51` | `cowrie.client.version` |
| `2026-12-09 03:29:52` | `cowrie.client.kex` |
| `2026-12-09 03:29:53` | `cowrie.login.success` |
| `2026-12-09 03:29:56` | `cowrie.session.params` |
| `2026-12-09 03:29:56` | `cowrie.command.input` |
| `2026-12-09 03:29:56` | `cowrie.session.params` |
| `2026-12-09 03:29:56` | `cowrie.command.input` |
| `2026-12-09 03:29:56` | `cowrie.command.input` |
| `2026-12-09 03:29:56` | `cowrie.command.failed` |
| `2026-12-09 03:29:56` | `cowrie.command.input` |
| `2026-12-09 03:29:57` | `cowrie.command.input` |
| `2026-12-09 03:29:57` | `cowrie.command.input` |
| `2026-12-09 03:29:57` | `cowrie.command.input` |
| `2026-12-09 03:29:57` | `cowrie.command.input` |
| … | _34 more event(s) — see ir_cases.json_ |

**Recommended Actions:**
- [ ] Submit `14.103.118[.]107` to AbuseIPDB if not already reported
- [ ] Block `14.103.118[.]107` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-d10fa85d756a

| Field | Detail |
|---|---|
| **Source IP** | `138.226.239[.]234` |
| **First Seen** | 2026-12-09 03:37 |
| **Last Seen** | 2026-12-09 03:37 |
| **Session Duration** | 0s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TCP Tunnel** | ⚠️ `cowrie.direct-tcpip` — port forwarding / proxy attempt |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-09 03:37:13` | `cowrie.session.connect` |
| `2026-12-09 03:37:13` | `cowrie.client.version` |
| `2026-12-09 03:37:13` | `cowrie.client.kex` |
| `2026-12-09 03:37:14` | `cowrie.login.success` |
| `2026-12-09 03:37:14` | `cowrie.direct-tcpip.request` |
| `2026-12-09 03:37:14` | `cowrie.direct-tcpip.ja4` |
| `2026-12-09 03:37:14` | `cowrie.direct-tcpip.data` |
| `2026-12-09 03:37:14` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `138.226.239[.]234` to AbuseIPDB if not already reported
- [ ] Block `138.226.239[.]234` at perimeter firewall / security group
- [ ] Investigate TCP tunnel target — port forwarding via honeypot
- [ ] Confirm tunnel target is not internal infrastructure
- [ ] Escalate to Tier 2 if pattern repeats next shift

### Additional priority cases (19) — compact view

| Case | Severity | Source IP | First Seen | Auth | Cmds | DL | TTPs |
|---|---|---|---|---|---|---|---|
| IR-4a3618257c2e | HIGH | `80.94.95[.]118` | 2026-12-09 03:37 | Y | 0 | 0 | `T1078 · T1592` |
| IR-42265fa4d4e8 | HIGH | `77.90.185[.]29` | 2026-12-09 03:39 | Y | 0 | 0 | `T1078 · T1592` |
| IR-3f99a5bc4a81 | HIGH | `138.226.239[.]233` | 2026-12-09 03:39 | Y | 0 | 0 | `T1078 · T1592` |
| IR-1cd1213c2ea2 | HIGH | `35.210.226[.]150` | 2026-12-09 04:14 | Y | 3 | 0 | `T1078` |
| IR-d69de6f0243b | HIGH | `35.206.185[.]160` | 2026-12-09 04:29 | Y | 3 | 0 | `T1078` |
| IR-c9ed197fe3fd | HIGH | `35.210.112[.]129` | 2026-12-09 04:50 | Y | 3 | 0 | `T1078` |
| IR-5e08611e506b | HIGH | `176.53.159[.]196` | 2026-12-09 05:06 | Y | 0 | 0 | `T1078 · T1592` |
| IR-5a7a8ae49ba3 | HIGH | `78.128.112[.]74` | 2026-12-09 05:08 | Y | 1 | 0 | `T1078 · T1592` |
| IR-645cfb657b6c | HIGH | `77.90.185[.]29` | 2026-12-09 05:42 | Y | 0 | 0 | `T1078 · T1592` |
| IR-e5d807cee76a | HIGH | `138.226.239[.]233` | 2026-12-09 05:42 | Y | 0 | 0 | `T1078 · T1592` |
| IR-4d97264b7053 | HIGH | `80.94.95[.]118` | 2026-12-09 05:42 | Y | 0 | 0 | `T1078 · T1592` |
| IR-438a4e42851c | HIGH | `193.47.62[.]149` | 2026-12-09 05:42 | Y | 1 | 0 | `T1078 · T1592` |
| IR-82a545c237cd | HIGH | `2.27.41[.]23` | 2026-12-09 05:43 | Y | 4 | 0 | `T1078` |
| IR-0ab553645480 | HIGH | `193.47.62[.]149` | 2026-12-09 06:02 | Y | 1 | 0 | `T1078 · T1592` |
| IR-9ee8ecc34618 | HIGH | `45.198.224[.]192` | 2026-12-09 06:10 | Y | 2 | 0 | `T1078` |
| IR-cbd2fe35ffd7 | HIGH | `176.53.159[.]196` | 2026-12-09 06:16 | Y | 0 | 0 | `T1078 · T1592` |
| IR-47080191546a | HIGH | `150.241.96[.]65` | 2026-12-09 06:17 | Y | 0 | 0 | `T1078` |
| IR-2a233a83d503 | HIGH | `138.124.116[.]194` | 2026-12-09 06:37 | Y | 0 | 0 | `T1078` |
| IR-f071f8a39870 | HIGH | `156.225.1[.]45` | 2026-12-09 06:46 | Y | 1 | 0 | `T1078` |

---

## 📡 Reconnaissance Activity — Grouped by Source IP

> Repeated connect/close sessions with no auth success, commands, or downloads.
> Grouped within a 120-minute window per IP to reduce noise.

| IP | Sessions | First Seen | Last Seen | Duration | Login Attempts | TTPs | Severity |
|---|---|---|---|---|---|---|---|
| `104.238.118[.]239` | **2** | 2026-12-09 01:56 | 2026-12-09 02:41 | 4m | 0 | `T1592` | 🟢 LOW |
| `193.47.62[.]149` | **2** | 2026-12-09 05:47 | 2026-12-09 06:51 | 0m | 2 | `T1110.001 · T1592` | 🟢 LOW |
| `72.167.49[.]132` | **2** | 2026-12-09 04:27 | 2026-12-09 06:09 | 1m | 0 | `T1592` | 🟢 LOW |
| `92.118.39[.]75` | **2** | 2026-12-09 01:39 | 2026-12-09 02:07 | 0m | 0 | `T1592` | 🟢 LOW |
| `103.155.47[.]50` | 1 | 2026-12-09 01:49 | 2026-12-09 01:49 | 0s | 0 | `T1592` | 🟢 LOW |
| `111.33.71[.]238` | 1 | 2026-12-09 00:07 | 2026-12-09 00:07 | 0s | 0 | `T1592` | 🟢 LOW |
| `124.174.22[.]26` | 1 | 2026-12-09 05:42 | 2026-12-09 05:43 | 23s | 0 | `T1592` | 🟢 LOW |
| `137.131.139[.]17` | 1 | 2026-12-09 01:49 | 2026-12-09 01:49 | 0s | 0 | `T1592` | 🟢 LOW |
| `14.103.118[.]107` | 1 | 2026-12-09 03:34 | 2026-12-09 03:36 | 120s | 0 | `T1592` | 🟢 LOW |
| `14.103.123[.]169` | 1 | 2026-12-09 02:32 | 2026-12-09 02:33 | 61s | 0 | `T1592` | 🟢 LOW |
| `14.35.45[.]71` | 1 | 2026-12-09 05:18 | 2026-12-09 05:18 | 0s | 0 | `T1592` | 🟢 LOW |
| `147.224.204[.]133` | 1 | 2026-12-09 03:32 | 2026-12-09 03:33 | 30s | 0 | `T1592` | 🟢 LOW |
| `156.225.1[.]45` | 1 | 2026-12-09 06:46 | 2026-12-09 06:46 | 9s | 0 | `T1592` | 🟢 LOW |
| `165.22.105[.]175` | 1 | 2026-12-09 06:28 | 2026-12-09 06:29 | 89s | 0 | `T1592` | 🟢 LOW |
| `174.49.181[.]32` | 1 | 2026-12-09 03:49 | 2026-12-09 03:49 | 0s | 0 | `T1592` | 🟢 LOW |
| `182.156.1[.]170` | 1 | 2026-12-09 01:47 | 2026-12-09 01:47 | 0s | 0 | `T1592` | 🟢 LOW |
| `184.105.247[.]196` | 1 | 2026-12-09 01:44 | 2026-12-09 01:44 | 0s | 0 | `T1592` | 🟢 LOW |
| `185.226.197[.]32` | 1 | 2026-12-09 03:35 | 2026-12-09 03:35 | 8s | 0 | `T1592` | 🟢 LOW |
| `185.242.226[.]17` | 1 | 2026-12-09 03:03 | 2026-12-09 03:04 | 10s | 0 | `T1592` | 🟢 LOW |
| `187.188.10[.]82` | 1 | 2026-12-09 02:28 | 2026-12-09 02:28 | 13s | 0 | `T1592` | 🟢 LOW |
| `187.50.194[.]182` | 1 | 2026-12-09 01:45 | 2026-12-09 01:45 | 10s | 0 | `T1592` | 🟢 LOW |
| `195.66.192[.]18` | 1 | 2026-12-09 05:10 | 2026-12-09 05:10 | 18s | 0 | `T1592` | 🟢 LOW |
| `20.163.12[.]185` | 1 | 2026-12-09 02:48 | 2026-12-09 02:48 | 9s | 0 | `T1592` | 🟢 LOW |
| `212.92.248[.]141` | 1 | 2026-12-09 03:35 | 2026-12-09 03:35 | 11s | 0 | `T1592` | 🟢 LOW |
| `3.130.168[.]2` | 1 | 2026-12-09 05:22 | 2026-12-09 05:22 | 0s | 0 | `T1592` | 🟢 LOW |
| `31.47.135[.]35` | 1 | 2026-12-09 06:07 | 2026-12-09 06:07 | 12s | 0 | `T1592` | 🟢 LOW |
| `35.206.185[.]160` | 1 | 2026-12-09 04:28 | 2026-12-09 04:28 | 0s | 0 | `T1592` | 🟢 LOW |
| `35.210.112[.]129` | 1 | 2026-12-09 04:50 | 2026-12-09 04:50 | 0s | 0 | `T1592` | 🟢 LOW |
| `35.210.13[.]57` | 1 | 2026-12-09 02:18 | 2026-12-09 02:18 | 3s | 0 | `T1592` | 🟢 LOW |
| `35.210.138[.]51` | 1 | 2026-12-09 02:19 | 2026-12-09 02:19 | 0s | 0 | `T1592` | 🟢 LOW |
| `35.210.170[.]229` | 1 | 2026-12-09 03:04 | 2026-12-09 03:05 | 3s | 0 | `T1592` | 🟢 LOW |
| `35.210.226[.]150` | 1 | 2026-12-09 04:14 | 2026-12-09 04:14 | 0s | 0 | `T1592` | 🟢 LOW |
| `40.124.84[.]222` | 1 | 2026-12-09 04:01 | 2026-12-09 04:01 | 0s | 0 | `T1592` | 🟢 LOW |
| `43.106.17[.]250` | 1 | 2026-12-09 01:23 | 2026-12-09 01:23 | 1s | 0 | `T1592` | 🟢 LOW |
| `43.167.156[.]43` | 1 | 2026-12-09 01:52 | 2026-12-09 01:52 | 0s | 0 | `T1592` | 🟢 LOW |
| `45.148.10[.]61` | 1 | 2026-12-09 05:10 | 2026-12-09 05:10 | 0s | 0 | `T1592` | 🟢 LOW |
| `52.17.17[.]185` | 1 | 2026-12-09 02:31 | 2026-12-09 02:31 | 0s | 0 | `T1592` | 🟢 LOW |
| `64.62.197[.]127` | 1 | 2026-12-09 03:56 | 2026-12-09 03:56 | 4s | 0 | `T1592` | 🟢 LOW |
| `64.62.197[.]152` | 1 | 2026-12-09 01:46 | 2026-12-09 01:46 | 2s | 0 | `T1592` | 🟢 LOW |
| `64.62.197[.]2` | 1 | 2026-12-09 05:13 | 2026-12-09 05:13 | 2s | 0 | `T1592` | 🟢 LOW |
| `65.49.1[.]152` | 1 | 2026-12-09 04:29 | 2026-12-09 04:29 | 0s | 0 | `T1592` | 🟢 LOW |
| `66.132.195[.]217` | 1 | 2026-12-09 03:33 | 2026-12-09 03:33 | 1s | 0 | `T1592` | 🟢 LOW |
| `66.132.224[.]237` | 1 | 2026-12-09 00:32 | 2026-12-09 00:33 | 3s | 0 | `T1592` | 🟢 LOW |
| `70.32.86[.]195` | 1 | 2026-12-09 04:15 | 2026-12-09 04:16 | 56s | 0 | `T1592` | 🟢 LOW |
| `70.32.86[.]195` | 1 | 2026-12-09 06:18 | 2026-12-09 06:18 | 1s | 0 | `T1592` | 🟢 LOW |
| `72.167.49[.]132` | 1 | 2026-12-09 02:17 | 2026-12-09 02:18 | 39s | 0 | `T1592` | 🟢 LOW |
| `77.239.124[.]120` | 1 | 2026-12-09 02:32 | 2026-12-09 02:32 | 0s | 0 | `T1592` | 🟢 LOW |
| `77.239.124[.]130` | 1 | 2026-12-09 01:05 | 2026-12-09 01:05 | 0s | 0 | `T1592` | 🟢 LOW |
| `77.239.124[.]130` | 1 | 2026-12-09 04:49 | 2026-12-09 04:49 | 0s | 0 | `T1592` | 🟢 LOW |
| `77.90.185[.]14` | 1 | 2026-12-09 00:00 | 2026-12-09 00:00 | 0s | 0 | `T1592` | 🟢 LOW |
| `78.128.112[.]74` | 1 | 2026-12-09 00:58 | 2026-12-09 00:58 | 6s | 0 | `T1592` | 🟢 LOW |
| `78.128.112[.]74` | 1 | 2026-12-09 05:08 | 2026-12-09 05:09 | 6s | 0 | `T1592` | 🟢 LOW |
| `80.94.92[.]234` | 1 | 2026-12-09 04:02 | 2026-12-09 04:02 | 0s | 0 | `T1592` | 🟢 LOW |
| `92.118.39[.]63` | 1 | 2026-12-09 00:30 | 2026-12-09 00:30 | 10s | 0 | `T1592` | 🟢 LOW |
| `94.20.62[.]78` | 1 | 2026-12-09 01:48 | 2026-12-09 01:48 | 0s | 0 | `T1592` | 🟢 LOW |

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
| `20.163.12[.]185` | US | Microsoft Corporation | **100** ⚠️ | 26 |
| `195.178.110[.]204` | NL | TECHOFF SRV LIMITED | **100** ⚠️ | 50 |
| `80.94.95[.]118` | RO | UNMANAGED LTD | **100** ⚠️ | 0 |
| `187.50.194[.]182` | BR | TELEFÔNICA BRASIL S.A | **100** ⚠️ | 50 |
| `209.99.190[.]186` | CH | SKN Subnet & Telecom Ltd | **100** ⚠️ | 50 |
| `147.224.204[.]133` | US | Oracle Corporation | **100** ⚠️ | 0 |
| `45.198.224[.]192` | CA | VPSVAULT.HOST LTD | **100** ⚠️ | 0 |
| `174.49.181[.]32` | US | Comcast Cable Communications, Inc. | **100** ⚠️ | 1 |
| `35.210.138[.]51` | BE | Google LLC | **100** ⚠️ | 49 |
| `187.188.10[.]82` | MX | TOTAL PLAY TELECOMUNICACIONES, S.A.P.I. DE C.V. | **100** ⚠️ | 3 |

---

## 🎯 Top TTPs Observed (MITRE ATT&CK)

| TTP ID | Count |
|---|---|
| [T1592](https://attack.mitre.org/techniques/T1592) | 60 |
| [T1078](https://attack.mitre.org/techniques/T1078) | 50 |
| [T1083](https://attack.mitre.org/techniques/T1083) | 2 |
| [T1110.001](https://attack.mitre.org/techniques/T1110/001) | 2 |
| [T1059.004](https://attack.mitre.org/techniques/T1059/004) | 1 |

---

## 🔕 False Positive Summary (24 filtered)

| Reason | Count |
|---|---|
| AbuseIPDB score 0 below threshold 25 | 10 |
| AbuseIPDB score 15 below threshold 25 | 1 |
| AbuseIPDB score 19 below threshold 25 | 2 |
| AbuseIPDB score 2 below threshold 25 | 1 |
| AbuseIPDB score 22 below threshold 25 | 1 |
| AbuseIPDB score 23 below threshold 25 | 1 |
| AbuseIPDB score 24 below threshold 25 | 2 |
| AbuseIPDB score 4 below threshold 25 | 1 |
| Mass-scanner pattern: no commands, no downloads, ≤2 login attempts | 5 |

> FP threshold: AbuseIPDB score < 25. Known scanner ISPs auto-filtered.

---

## ⚙️ Pipeline Health

| Tool | Role | Status |
|---|---|---|
| Tool 05  | Network Monitor (port 2222) | ✅ HEALTHY |
| Tool 26  | Incident Timeline Generator | ✅ 127 cases |
| Tool 34  | Credential Extractor        | ✅ 166 attempts |
| Tool 35  | SSH Fingerprint Aggregator  | ✅ 18 fingerprints |
| Tool 36  | Command Clustering          | ✅ 11 clusters |
| Tool 27  | Threat Intel Feeder         | ✅ 86 IPs enriched |
| Tool 29  | False Positive Tracker      | ✅ 24 filtered (18.9%) |
| Tool 30  | Metric Exporter             | ✅ stats.json written |
| Tool 30b | ASN Clustering              | ✅ 36 ASNs |
| Tool 31  | Malware Analyzer            | ✅ 49 files |
| Tool 33  | YARA Classifier             | ✅ 39 classified |
| Tool 28  | SOC Handover Report         | ✅ This report (v2.2) |

> **Report grouping:** 44 priority case(s) shown individually · 55 recon entry/entries in table (4 group(s) consolidating 8 session(s)).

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
_Report time: 2026-12-09T08:28:16Z_
