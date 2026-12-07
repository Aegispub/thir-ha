# 🛡 THIR · SOC Shift Handover Report

| Field | Value |
|---|---|
| **Report Date** | 2026-12-07 |
| **Generated At** | 2026-12-07T05:03:02Z |
| **Shift Time** | 05:03 UTC |
| **Honeypot Status** | ✅ HEALTHY |
| **Source** | Cowrie SSH Honeypot · Oracle Cloud HA · Port 2222 |

---

## 📊 Executive Summary

| Metric | Value |
|---|---|
| Total Sessions Captured | **660** |
| Confirmed Threats | **634** |
| False Positives Filtered | **26** (3.9%) |
| Unique Attacker IPs | **471** |
| Countries of Origin | **64** |
| High Severity Cases | **537** |
| Medium Severity Cases | **0** |
| Low Severity Cases | **123** |
| Malware Samples Analyzed | **9** HIGH · **26** MED · 0 empty upload attempt(s) |

---

## 🔑 Credential Intelligence

| Metric | Value |
|---|---|
| Total Auth Attempts | **2362** |
| Unique Credential Pairs | **1788** |
| Unique Usernames | **66** |
| Unique Passwords | **1679** |
| Successful Auth Pairs | **2168** |

**Top Usernames:**

| Username | Attempts |
|---|---|
| `root` | 1559 |
| `admin` | 113 |
| `supervisor` | 87 |
| `support` | 67 |
| `operator` | 53 |

**Top Passwords:**

| Password | Attempts |
|---|---|
| `admin` | 24 |
| `1234` | 24 |
| `abcd1234` | 17 |
| `123456` | 16 |
| `12345678` | 14 |

**Top Credential Pairs:**

| Username | Password | Attempts |
|---|---|---|
| `support` | `support` | 9 |
| `root` | `abcd1234` | 8 |
| `root` | `default` | 7 |
| `supervisor` | `dietpi` | 6 |
| `comcast` | `1234` | 6 |

**⚠️ Successful Auth Pairs (Priority — cross-reference with IR cases):**

| Username | Password | Source IP | Timestamp |
|---|---|---|---|
| `Support` | `abcd1234` | `194.103.82.72` | 2026-12-07T00:00:12 |
| `root` | `root1` | `92.118.39.77` | 2026-12-07T00:00:22 |
| `supervisor` | `dietpi` | `196.0.41.134` | 2026-12-07T00:00:48 |
| `supervisor` | `dietpi` | `121.131.220.157` | 2026-12-07T00:00:57 |
| `support` | `1980` | `182.53.52.68` | 2026-12-07T00:01:19 |
| `support` | `1980` | `187.8.64.94` | 2026-12-07T00:01:27 |
| `uucp` | `uucp` | `65.20.198.159` | 2026-12-07T00:01:53 |
| `uucp` | `uucp` | `111.39.167.59` | 2026-12-07T00:02:01 |
| `default` | `1q2w3e` | `172.90.1.117` | 2026-12-07T00:02:35 |
| `root` | `root12` | `92.118.39.77` | 2026-12-07T00:02:38 |
| `default` | `1q2w3e` | `61.184.128.210` | 2026-12-07T00:02:43 |
| `ubuntu` | `test` | `182.66.211.2` | 2026-12-07T00:03:53 |
| `ubuntu` | `test` | `182.135.63.175` | 2026-12-07T00:04:03 |
| `supervisor` | `123abc` | `10.0.0.73` | 2026-12-07T00:04:07 |
| `unknown` | `12345678` | `10.0.0.73` | 2026-12-07T00:04:25 |
| `root` | `root123` | `92.118.39.77` | 2026-12-07T00:04:57 |
| `default` | `112233` | `10.0.0.73` | 2026-12-07T00:05:12 |
| `support` | `88` | `146.247.242.84` | 2026-12-07T00:06:01 |
| `default` | `0987654321` | `10.0.0.73` | 2026-12-07T00:06:05 |
| `support` | `88` | `62.182.132.94` | 2026-12-07T00:06:07 |
_… 2148 more successful pair(s) in credentials.json_

---

## 🖥 SSH Fingerprint Intelligence

| Metric | Value |
|---|---|
| Total Sessions Parsed | **660** |
| Sessions with Fingerprint | **21** |
| Unique HASSH Fingerprints | **21** |

**Client Family Distribution:**

| Client Family | Sessions |
|---|---|
| OpenSSH | 413 |
| Go SSH scanner | 141 |
| libssh | 7 |
| Unknown | 3 |
| AsyncSSH (Python) | 1 |

**⚠️ Botnet/Scanner KEX Signatures Detected:**

| HASSH | Signature | Sessions | IPs |
|---|---|---|---|
| `acaa53e0a7d7...` | Mirai/variant | 410 | 358 |
| `2ec37a7cc8da...` | Mirai/variant | 100 | 4 |
| `16443846184e...` | Generic scanner | 20 | 19 |
| `7d01d047ace6...` | Mirai/variant | 5 | 3 |
| `e54ef3ec27fe...` | Generic scanner | 3 | 3 |

**Top Fingerprints:**

| HASSH | Client | Sessions | IPs | Botnet Sig |
|---|---|---|---|---|
| `acaa53e0a7d7...` | OpenSSH | 410 | 358 | Mirai/variant |
| `2ec37a7cc8da...` | Go SSH scanner | 100 | 4 | Mirai/variant |
| `16443846184e...` | Go SSH scanner | 20 | 19 | Generic scanner |
| `95420f9d932d...` | Go SSH scanner | 5 | 5 | — |
| `7d01d047ace6...` | Go SSH scanner | 5 | 3 | Mirai/variant |
| `e54ef3ec27fe...` | Go SSH scanner | 3 | 3 | Generic scanner |
| `03a80b21afa8...` | libssh | 3 | 1 | Modern SSH client |
| `f555226df196...` | libssh | 3 | 2 | Mirai/variant |

---

## ⚔️ Attack Campaign Intelligence

| Metric | Value |
|---|---|
| Total Command Clusters | **102** |
| Campaign Clusters | **1** |
| Highest Severity | **HIGH** |

**Active Campaigns:**

| Campaign | Severity | Sessions | IPs | TTPs |
|---|---|---|---|---|
| **mdrfckr SSH Key Injection** | 🔴 HIGH | 4 | 3 | `T1021.004, T1078, T1070, T1140` |

**🔴 HIGH · mdrfckr SSH Key Injection**

> Backdoor SSH key injection campaign. Wipes existing authorized_keys and injects attacker public key.

Representative commands:
```
cd ~; chattr -ia .ssh; lockr -ia .ssh
```
```
cd ~ && rm -rf .ssh && mkdir .ssh && echo "ssh-rsa AAAAB3NzaC1yc2EAAAABJQAAAQEArDp4cun2lhr4KUhBGE7VvAcwdli2a8dbnrTOrbMz1+5O73fcBOx8NVbUT0bUanUV9tJ2/9p7+vD0EpZ3Tz/+0kX34uAx1RV/75GVOmNx+9EuWOnvNoaJe0QXxziIg9eLBHpgLMuakb5+BgTFB+rKJAw9u9FSTDengvS8hX1kNFS4Mjux0hJOK8rvcEmPecjdySYMb66nylAKGwCEE6WEQHmd1mUPgHwGQ0hWCwsQk13yCGPK5w6hYp5zYkFnvlC8hGmd4Ww+u97k6pfTGTUbJk14ujvcD9iUKQTTWYYjIIu5PmUux5bsZ0R4WFwdIe6+i6rBLAsPKgAySVKPRK+oRw== mdrfckr">>.ssh/authorized_keys && chmod -R go= ~/.ssh && cd ~
```
Source IPs: `182.237.13.208`, `117.50.44.85`, `217.154.228.0`

---

## 🌐 ASN Cluster Intelligence

| Metric | Value |
|---|---|
| Total IPs Analysed | **471** |
| Unique ASNs | **195** |
| High-Risk ASNs | **186** |
| Anon Infrastructure ASNs | **0** |

**Top Attack ASNs:**

| ASN | Provider | IPs | Risk |
|---|---|---|---|
| `AS4134` | CHINANET BACKBONE | 33 | HIGH |
| `AS4766` | Korea Telecom | 33 | HIGH |
| `AS0` |  | 29 | HIGH |
| `AS10429` | TELEFÔNICA BRASIL S.A | 17 | HIGH |
| `AS9498` | BHARTI Airtel Ltd. | 12 | HIGH |
| `AS25159` | PJSC MegaFon | 11 | HIGH |
| `AS4837` | CHINA UNICOM China169 Backbone | 11 | HIGH |
| `AS203214` | Hulum Almustakbal Company for Communication Engineering and Services Ltd | 11 | HIGH |

---

---

## 🚨 Priority Cases — Immediate Attention (534)

> Cases with auth success, command execution, or file downloads.
> Each requires individual review. Never grouped.

### 🔴 HIGH · IR-b4c08a33f4ec

| Field | Detail |
|---|---|
| **Source IP** | `194.103.82[.]72` |
| **First Seen** | 2026-12-07 00:00 |
| **Last Seen** | 2026-12-07 00:00 |
| **Session Duration** | 5s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TCP Tunnel** | ⚠️ `cowrie.direct-tcpip` — port forwarding / proxy attempt |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-07 00:00:11` | `cowrie.session.connect` |
| `2026-12-07 00:00:12` | `cowrie.client.version` |
| `2026-12-07 00:00:12` | `cowrie.client.kex` |
| `2026-12-07 00:00:12` | `cowrie.login.success` |
| `2026-12-07 00:00:13` | `cowrie.direct-tcpip.request` |
| `2026-12-07 00:00:17` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `194.103.82[.]72` to AbuseIPDB if not already reported
- [ ] Block `194.103.82[.]72` at perimeter firewall / security group
- [ ] Investigate TCP tunnel target — port forwarding via honeypot
- [ ] Confirm tunnel target is not internal infrastructure
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-14581adf39f0

| Field | Detail |
|---|---|
| **Source IP** | `92.118.39[.]77` |
| **First Seen** | 2026-12-07 00:00 |
| **Last Seen** | 2026-12-07 00:00 |
| **Session Duration** | 13s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_4cc7434824b37eb8c8519ee378dc98d1_small_control'"'"' '"'"'check_4cc7434824b37eb8c8519ee378dc98d1'"'"'', printf '\n%s|%s\n' 'check_4cc7434824b37eb8c8519ee378dc98d1_small_control' 'check_4cc7434824b37eb8c8519ee378dc98d1', sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_4cc7434824b37eb8c8519ee378dc98d1_small_math'"'"' "$((713*378+62))"', (713*378+62, printf '\n%s|%s\n' 'check_4cc7434824b37eb8c8519ee378dc98d1_small_math' ")"` |
| **TTPs (MITRE)** | T1059.004 · T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-07 00:00:17` | `cowrie.session.connect` |
| `2026-12-07 00:00:18` | `cowrie.client.version` |
| `2026-12-07 00:00:18` | `cowrie.client.kex` |
| `2026-12-07 00:00:22` | `cowrie.login.success` |
| `2026-12-07 00:00:25` | `cowrie.client.size` |
| `2026-12-07 00:00:26` | `cowrie.session.params` |
| `2026-12-07 00:00:27` | `cowrie.command.input` |
| `2026-12-07 00:00:27` | `cowrie.command.input` |
| `2026-12-07 00:00:27` | `cowrie.command.input` |
| `2026-12-07 00:00:27` | `cowrie.command.input` |
| `2026-12-07 00:00:27` | `cowrie.command.input` |
| `2026-12-07 00:00:27` | `cowrie.command.input` |
| `2026-12-07 00:00:27` | `cowrie.command.input` |
| `2026-12-07 00:00:27` | `cowrie.command.input` |
| `2026-12-07 00:00:27` | `cowrie.command.input` |
| … | _47 more event(s) — see ir_cases.json_ |

**Recommended Actions:**
- [ ] Submit `92.118.39[.]77` to AbuseIPDB if not already reported
- [ ] Block `92.118.39[.]77` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-9065bb38fcf4

| Field | Detail |
|---|---|
| **Source IP** | `196.0.41[.]134` |
| **First Seen** | 2026-12-07 00:00 |
| **Last Seen** | 2026-12-07 00:00 |
| **Session Duration** | 7s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TCP Tunnel** | ⚠️ `cowrie.direct-tcpip` — port forwarding / proxy attempt |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-07 00:00:46` | `cowrie.session.connect` |
| `2026-12-07 00:00:46` | `cowrie.client.version` |
| `2026-12-07 00:00:46` | `cowrie.client.kex` |
| `2026-12-07 00:00:48` | `cowrie.login.success` |
| `2026-12-07 00:00:49` | `cowrie.direct-tcpip.request` |
| `2026-12-07 00:00:53` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `196.0.41[.]134` to AbuseIPDB if not already reported
- [ ] Block `196.0.41[.]134` at perimeter firewall / security group
- [ ] Investigate TCP tunnel target — port forwarding via honeypot
- [ ] Confirm tunnel target is not internal infrastructure
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-ac1f8e252131

| Field | Detail |
|---|---|
| **Source IP** | `121.131.220[.]157` |
| **First Seen** | 2026-12-07 00:00 |
| **Last Seen** | 2026-12-07 00:01 |
| **Session Duration** | 8s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TCP Tunnel** | ⚠️ `cowrie.direct-tcpip` — port forwarding / proxy attempt |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-07 00:00:54` | `cowrie.session.connect` |
| `2026-12-07 00:00:55` | `cowrie.client.version` |
| `2026-12-07 00:00:55` | `cowrie.client.kex` |
| `2026-12-07 00:00:57` | `cowrie.login.success` |
| `2026-12-07 00:00:58` | `cowrie.direct-tcpip.request` |
| `2026-12-07 00:01:03` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `121.131.220[.]157` to AbuseIPDB if not already reported
- [ ] Block `121.131.220[.]157` at perimeter firewall / security group
- [ ] Investigate TCP tunnel target — port forwarding via honeypot
- [ ] Confirm tunnel target is not internal infrastructure
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-ecd04eeef88a

| Field | Detail |
|---|---|
| **Source IP** | `182.53.52[.]68` |
| **First Seen** | 2026-12-07 00:01 |
| **Last Seen** | 2026-12-07 00:01 |
| **Session Duration** | 7s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TCP Tunnel** | ⚠️ `cowrie.direct-tcpip` — port forwarding / proxy attempt |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-07 00:01:16` | `cowrie.session.connect` |
| `2026-12-07 00:01:17` | `cowrie.client.version` |
| `2026-12-07 00:01:17` | `cowrie.client.kex` |
| `2026-12-07 00:01:19` | `cowrie.login.success` |
| `2026-12-07 00:01:19` | `cowrie.direct-tcpip.request` |
| `2026-12-07 00:01:24` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `182.53.52[.]68` to AbuseIPDB if not already reported
- [ ] Block `182.53.52[.]68` at perimeter firewall / security group
- [ ] Investigate TCP tunnel target — port forwarding via honeypot
- [ ] Confirm tunnel target is not internal infrastructure
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-e02b52f9b1c5

| Field | Detail |
|---|---|
| **Source IP** | `187.8.64[.]94` |
| **First Seen** | 2026-12-07 00:01 |
| **Last Seen** | 2026-12-07 00:01 |
| **Session Duration** | 7s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TCP Tunnel** | ⚠️ `cowrie.direct-tcpip` — port forwarding / proxy attempt |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-07 00:01:24` | `cowrie.session.connect` |
| `2026-12-07 00:01:25` | `cowrie.client.version` |
| `2026-12-07 00:01:25` | `cowrie.client.kex` |
| `2026-12-07 00:01:27` | `cowrie.login.success` |
| `2026-12-07 00:01:27` | `cowrie.direct-tcpip.request` |
| `2026-12-07 00:01:32` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `187.8.64[.]94` to AbuseIPDB if not already reported
- [ ] Block `187.8.64[.]94` at perimeter firewall / security group
- [ ] Investigate TCP tunnel target — port forwarding via honeypot
- [ ] Confirm tunnel target is not internal infrastructure
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-ceddf7c32c39

| Field | Detail |
|---|---|
| **Source IP** | `65.20.198[.]159` |
| **First Seen** | 2026-12-07 00:01 |
| **Last Seen** | 2026-12-07 00:01 |
| **Session Duration** | 6s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TCP Tunnel** | ⚠️ `cowrie.direct-tcpip` — port forwarding / proxy attempt |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-07 00:01:51` | `cowrie.session.connect` |
| `2026-12-07 00:01:51` | `cowrie.client.version` |
| `2026-12-07 00:01:51` | `cowrie.client.kex` |
| `2026-12-07 00:01:53` | `cowrie.login.success` |
| `2026-12-07 00:01:53` | `cowrie.direct-tcpip.request` |
| `2026-12-07 00:01:58` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `65.20.198[.]159` to AbuseIPDB if not already reported
- [ ] Block `65.20.198[.]159` at perimeter firewall / security group
- [ ] Investigate TCP tunnel target — port forwarding via honeypot
- [ ] Confirm tunnel target is not internal infrastructure
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-c33d46560bb1

| Field | Detail |
|---|---|
| **Source IP** | `111.39.167[.]59` |
| **First Seen** | 2026-12-07 00:01 |
| **Last Seen** | 2026-12-07 00:02 |
| **Session Duration** | 8s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TCP Tunnel** | ⚠️ `cowrie.direct-tcpip` — port forwarding / proxy attempt |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-07 00:01:58` | `cowrie.session.connect` |
| `2026-12-07 00:01:59` | `cowrie.client.version` |
| `2026-12-07 00:01:59` | `cowrie.client.kex` |
| `2026-12-07 00:02:01` | `cowrie.login.success` |
| `2026-12-07 00:02:02` | `cowrie.direct-tcpip.request` |
| `2026-12-07 00:02:07` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `111.39.167[.]59` to AbuseIPDB if not already reported
- [ ] Block `111.39.167[.]59` at perimeter firewall / security group
- [ ] Investigate TCP tunnel target — port forwarding via honeypot
- [ ] Confirm tunnel target is not internal infrastructure
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-dec648b44c2b

| Field | Detail |
|---|---|
| **Source IP** | `92.118.39[.]77` |
| **First Seen** | 2026-12-07 00:02 |
| **Last Seen** | 2026-12-07 00:02 |
| **Session Duration** | 14s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_4c7a99dfc581cd70991ba6e6b169a475_small_control'"'"' '"'"'check_4c7a99dfc581cd70991ba6e6b169a475'"'"'', printf '\n%s|%s\n' 'check_4c7a99dfc581cd70991ba6e6b169a475_small_control' 'check_4c7a99dfc581cd70991ba6e6b169a475', sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_4c7a99dfc581cd70991ba6e6b169a475_small_math'"'"' "$((636*743+82))"', (636*743+82, printf '\n%s|%s\n' 'check_4c7a99dfc581cd70991ba6e6b169a475_small_math' ")"` |
| **TTPs (MITRE)** | T1059.004 · T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-07 00:02:33` | `cowrie.session.connect` |
| `2026-12-07 00:02:34` | `cowrie.client.version` |
| `2026-12-07 00:02:34` | `cowrie.client.kex` |
| `2026-12-07 00:02:38` | `cowrie.login.success` |
| `2026-12-07 00:02:41` | `cowrie.client.size` |
| `2026-12-07 00:02:42` | `cowrie.session.params` |
| `2026-12-07 00:02:44` | `cowrie.command.input` |
| `2026-12-07 00:02:44` | `cowrie.command.input` |
| `2026-12-07 00:02:44` | `cowrie.command.input` |
| `2026-12-07 00:02:44` | `cowrie.command.input` |
| `2026-12-07 00:02:44` | `cowrie.command.input` |
| `2026-12-07 00:02:44` | `cowrie.command.input` |
| `2026-12-07 00:02:44` | `cowrie.command.input` |
| `2026-12-07 00:02:44` | `cowrie.command.input` |
| `2026-12-07 00:02:44` | `cowrie.command.input` |
| … | _47 more event(s) — see ir_cases.json_ |

**Recommended Actions:**
- [ ] Submit `92.118.39[.]77` to AbuseIPDB if not already reported
- [ ] Block `92.118.39[.]77` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-fd0a5fdf011d

| Field | Detail |
|---|---|
| **Source IP** | `172.90.1[.]117` |
| **First Seen** | 2026-12-07 00:02 |
| **Last Seen** | 2026-12-07 00:02 |
| **Session Duration** | 6s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TCP Tunnel** | ⚠️ `cowrie.direct-tcpip` — port forwarding / proxy attempt |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-07 00:02:33` | `cowrie.session.connect` |
| `2026-12-07 00:02:34` | `cowrie.client.version` |
| `2026-12-07 00:02:34` | `cowrie.client.kex` |
| `2026-12-07 00:02:35` | `cowrie.login.success` |
| `2026-12-07 00:02:35` | `cowrie.direct-tcpip.request` |
| `2026-12-07 00:02:40` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `172.90.1[.]117` to AbuseIPDB if not already reported
- [ ] Block `172.90.1[.]117` at perimeter firewall / security group
- [ ] Investigate TCP tunnel target — port forwarding via honeypot
- [ ] Confirm tunnel target is not internal infrastructure
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-88bf8e0da57e

| Field | Detail |
|---|---|
| **Source IP** | `61.184.128[.]210` |
| **First Seen** | 2026-12-07 00:02 |
| **Last Seen** | 2026-12-07 00:02 |
| **Session Duration** | 8s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TCP Tunnel** | ⚠️ `cowrie.direct-tcpip` — port forwarding / proxy attempt |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-07 00:02:40` | `cowrie.session.connect` |
| `2026-12-07 00:02:41` | `cowrie.client.version` |
| `2026-12-07 00:02:41` | `cowrie.client.kex` |
| `2026-12-07 00:02:43` | `cowrie.login.success` |
| `2026-12-07 00:02:44` | `cowrie.direct-tcpip.request` |
| `2026-12-07 00:02:49` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `61.184.128[.]210` to AbuseIPDB if not already reported
- [ ] Block `61.184.128[.]210` at perimeter firewall / security group
- [ ] Investigate TCP tunnel target — port forwarding via honeypot
- [ ] Confirm tunnel target is not internal infrastructure
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-9d4b2241e8a5

| Field | Detail |
|---|---|
| **Source IP** | `182.66.211[.]2` |
| **First Seen** | 2026-12-07 00:03 |
| **Last Seen** | 2026-12-07 00:03 |
| **Session Duration** | 11s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TCP Tunnel** | ⚠️ `cowrie.direct-tcpip` — port forwarding / proxy attempt |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-07 00:03:48` | `cowrie.session.connect` |
| `2026-12-07 00:03:50` | `cowrie.client.version` |
| `2026-12-07 00:03:50` | `cowrie.client.kex` |
| `2026-12-07 00:03:53` | `cowrie.login.success` |
| `2026-12-07 00:03:54` | `cowrie.direct-tcpip.request` |
| `2026-12-07 00:03:59` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `182.66.211[.]2` to AbuseIPDB if not already reported
- [ ] Block `182.66.211[.]2` at perimeter firewall / security group
- [ ] Investigate TCP tunnel target — port forwarding via honeypot
- [ ] Confirm tunnel target is not internal infrastructure
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-bb4346ec4632

| Field | Detail |
|---|---|
| **Source IP** | `182.135.63[.]175` |
| **First Seen** | 2026-12-07 00:03 |
| **Last Seen** | 2026-12-07 00:04 |
| **Session Duration** | 9s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TCP Tunnel** | ⚠️ `cowrie.direct-tcpip` — port forwarding / proxy attempt |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-07 00:03:59` | `cowrie.session.connect` |
| `2026-12-07 00:04:00` | `cowrie.client.version` |
| `2026-12-07 00:04:00` | `cowrie.client.kex` |
| `2026-12-07 00:04:03` | `cowrie.login.success` |
| `2026-12-07 00:04:04` | `cowrie.direct-tcpip.request` |
| `2026-12-07 00:04:09` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `182.135.63[.]175` to AbuseIPDB if not already reported
- [ ] Block `182.135.63[.]175` at perimeter firewall / security group
- [ ] Investigate TCP tunnel target — port forwarding via honeypot
- [ ] Confirm tunnel target is not internal infrastructure
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-c560e988523f

| Field | Detail |
|---|---|
| **Source IP** | `92.118.39[.]77` |
| **First Seen** | 2026-12-07 00:04 |
| **Last Seen** | 2026-12-07 00:05 |
| **Session Duration** | 13s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_4bb3c34c87c51f6aa9909daedaa61b76_small_control'"'"' '"'"'check_4bb3c34c87c51f6aa9909daedaa61b76'"'"'', printf '\n%s|%s\n' 'check_4bb3c34c87c51f6aa9909daedaa61b76_small_control' 'check_4bb3c34c87c51f6aa9909daedaa61b76', sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_4bb3c34c87c51f6aa9909daedaa61b76_small_math'"'"' "$((437*447+77))"', (437*447+77, printf '\n%s|%s\n' 'check_4bb3c34c87c51f6aa9909daedaa61b76_small_math' ")"` |
| **TTPs (MITRE)** | T1059.004 · T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-07 00:04:53` | `cowrie.session.connect` |
| `2026-12-07 00:04:54` | `cowrie.client.version` |
| `2026-12-07 00:04:54` | `cowrie.client.kex` |
| `2026-12-07 00:04:57` | `cowrie.login.success` |
| `2026-12-07 00:05:00` | `cowrie.client.size` |
| `2026-12-07 00:05:02` | `cowrie.session.params` |
| `2026-12-07 00:05:03` | `cowrie.command.input` |
| `2026-12-07 00:05:03` | `cowrie.command.input` |
| `2026-12-07 00:05:03` | `cowrie.command.input` |
| `2026-12-07 00:05:03` | `cowrie.command.input` |
| `2026-12-07 00:05:03` | `cowrie.command.input` |
| `2026-12-07 00:05:03` | `cowrie.command.input` |
| `2026-12-07 00:05:03` | `cowrie.command.input` |
| `2026-12-07 00:05:03` | `cowrie.command.input` |
| `2026-12-07 00:05:03` | `cowrie.command.input` |
| … | _47 more event(s) — see ir_cases.json_ |

**Recommended Actions:**
- [ ] Submit `92.118.39[.]77` to AbuseIPDB if not already reported
- [ ] Block `92.118.39[.]77` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-95ebbd9b5706

| Field | Detail |
|---|---|
| **Source IP** | `146.247.242[.]84` |
| **First Seen** | 2026-12-07 00:06 |
| **Last Seen** | 2026-12-07 00:06 |
| **Session Duration** | 5s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TCP Tunnel** | ⚠️ `cowrie.direct-tcpip` — port forwarding / proxy attempt |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-07 00:06:00` | `cowrie.session.connect` |
| `2026-12-07 00:06:00` | `cowrie.client.version` |
| `2026-12-07 00:06:00` | `cowrie.client.kex` |
| `2026-12-07 00:06:01` | `cowrie.login.success` |
| `2026-12-07 00:06:01` | `cowrie.direct-tcpip.request` |
| `2026-12-07 00:06:06` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `146.247.242[.]84` to AbuseIPDB if not already reported
- [ ] Block `146.247.242[.]84` at perimeter firewall / security group
- [ ] Investigate TCP tunnel target — port forwarding via honeypot
- [ ] Confirm tunnel target is not internal infrastructure
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-da868d93c081

| Field | Detail |
|---|---|
| **Source IP** | `62.182.132[.]94` |
| **First Seen** | 2026-12-07 00:06 |
| **Last Seen** | 2026-12-07 00:06 |
| **Session Duration** | 5s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TCP Tunnel** | ⚠️ `cowrie.direct-tcpip` — port forwarding / proxy attempt |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-07 00:06:06` | `cowrie.session.connect` |
| `2026-12-07 00:06:06` | `cowrie.client.version` |
| `2026-12-07 00:06:06` | `cowrie.client.kex` |
| `2026-12-07 00:06:07` | `cowrie.login.success` |
| `2026-12-07 00:06:08` | `cowrie.direct-tcpip.request` |
| `2026-12-07 00:06:12` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `62.182.132[.]94` to AbuseIPDB if not already reported
- [ ] Block `62.182.132[.]94` at perimeter firewall / security group
- [ ] Investigate TCP tunnel target — port forwarding via honeypot
- [ ] Confirm tunnel target is not internal infrastructure
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-5caa3241ecab

| Field | Detail |
|---|---|
| **Source IP** | `92.118.39[.]77` |
| **First Seen** | 2026-12-07 00:07 |
| **Last Seen** | 2026-12-07 00:07 |
| **Session Duration** | 13s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_974abbfaff8ebe1c7864b36eb845e7b9_small_control'"'"' '"'"'check_974abbfaff8ebe1c7864b36eb845e7b9'"'"'', printf '\n%s|%s\n' 'check_974abbfaff8ebe1c7864b36eb845e7b9_small_control' 'check_974abbfaff8ebe1c7864b36eb845e7b9', sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_974abbfaff8ebe1c7864b36eb845e7b9_small_math'"'"' "$((845*555+28))"', (845*555+28, printf '\n%s|%s\n' 'check_974abbfaff8ebe1c7864b36eb845e7b9_small_math' ")"` |
| **TTPs (MITRE)** | T1059.004 · T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-07 00:07:16` | `cowrie.session.connect` |
| `2026-12-07 00:07:16` | `cowrie.client.version` |
| `2026-12-07 00:07:16` | `cowrie.client.kex` |
| `2026-12-07 00:07:21` | `cowrie.login.success` |
| `2026-12-07 00:07:24` | `cowrie.client.size` |
| `2026-12-07 00:07:25` | `cowrie.session.params` |
| `2026-12-07 00:07:26` | `cowrie.command.input` |
| `2026-12-07 00:07:26` | `cowrie.command.input` |
| `2026-12-07 00:07:26` | `cowrie.command.input` |
| `2026-12-07 00:07:26` | `cowrie.command.input` |
| `2026-12-07 00:07:26` | `cowrie.command.input` |
| `2026-12-07 00:07:26` | `cowrie.command.input` |
| `2026-12-07 00:07:26` | `cowrie.command.input` |
| `2026-12-07 00:07:26` | `cowrie.command.input` |
| `2026-12-07 00:07:26` | `cowrie.command.input` |
| … | _47 more event(s) — see ir_cases.json_ |

**Recommended Actions:**
- [ ] Submit `92.118.39[.]77` to AbuseIPDB if not already reported
- [ ] Block `92.118.39[.]77` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-c034a915141f

| Field | Detail |
|---|---|
| **Source IP** | `92.118.39[.]77` |
| **First Seen** | 2026-12-07 00:09 |
| **Last Seen** | 2026-12-07 00:09 |
| **Session Duration** | 14s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_78cea69f9c606d649dc9c33273f47e83_small_control'"'"' '"'"'check_78cea69f9c606d649dc9c33273f47e83'"'"'', printf '\n%s|%s\n' 'check_78cea69f9c606d649dc9c33273f47e83_small_control' 'check_78cea69f9c606d649dc9c33273f47e83', sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_78cea69f9c606d649dc9c33273f47e83_small_math'"'"' "$((20*43+81))"', (20*43+81, printf '\n%s|%s\n' 'check_78cea69f9c606d649dc9c33273f47e83_small_math' ")"` |
| **TTPs (MITRE)** | T1059.004 · T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-07 00:09:36` | `cowrie.session.connect` |
| `2026-12-07 00:09:36` | `cowrie.client.version` |
| `2026-12-07 00:09:36` | `cowrie.client.kex` |
| `2026-12-07 00:09:40` | `cowrie.login.success` |
| `2026-12-07 00:09:42` | `cowrie.client.size` |
| `2026-12-07 00:09:43` | `cowrie.session.params` |
| `2026-12-07 00:09:45` | `cowrie.command.input` |
| `2026-12-07 00:09:45` | `cowrie.command.input` |
| `2026-12-07 00:09:45` | `cowrie.command.input` |
| `2026-12-07 00:09:45` | `cowrie.command.input` |
| `2026-12-07 00:09:45` | `cowrie.command.input` |
| `2026-12-07 00:09:45` | `cowrie.command.input` |
| `2026-12-07 00:09:45` | `cowrie.command.input` |
| `2026-12-07 00:09:45` | `cowrie.command.input` |
| `2026-12-07 00:09:45` | `cowrie.command.input` |
| … | _47 more event(s) — see ir_cases.json_ |

**Recommended Actions:**
- [ ] Submit `92.118.39[.]77` to AbuseIPDB if not already reported
- [ ] Block `92.118.39[.]77` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-ac794ec97a80

| Field | Detail |
|---|---|
| **Source IP** | `222.104.76[.]94` |
| **First Seen** | 2026-12-07 00:10 |
| **Last Seen** | 2026-12-07 00:10 |
| **Session Duration** | 8s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TCP Tunnel** | ⚠️ `cowrie.direct-tcpip` — port forwarding / proxy attempt |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-07 00:10:22` | `cowrie.session.connect` |
| `2026-12-07 00:10:22` | `cowrie.client.version` |
| `2026-12-07 00:10:22` | `cowrie.client.kex` |
| `2026-12-07 00:10:24` | `cowrie.login.success` |
| `2026-12-07 00:10:25` | `cowrie.direct-tcpip.request` |
| `2026-12-07 00:10:30` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `222.104.76[.]94` to AbuseIPDB if not already reported
- [ ] Block `222.104.76[.]94` at perimeter firewall / security group
- [ ] Investigate TCP tunnel target — port forwarding via honeypot
- [ ] Confirm tunnel target is not internal infrastructure
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-95895acbed4b

| Field | Detail |
|---|---|
| **Source IP** | `177.7.30[.]146` |
| **First Seen** | 2026-12-07 00:10 |
| **Last Seen** | 2026-12-07 00:10 |
| **Session Duration** | 8s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TCP Tunnel** | ⚠️ `cowrie.direct-tcpip` — port forwarding / proxy attempt |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-07 00:10:30` | `cowrie.session.connect` |
| `2026-12-07 00:10:31` | `cowrie.client.version` |
| `2026-12-07 00:10:31` | `cowrie.client.kex` |
| `2026-12-07 00:10:33` | `cowrie.login.success` |
| `2026-12-07 00:10:34` | `cowrie.direct-tcpip.request` |
| `2026-12-07 00:10:39` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `177.7.30[.]146` to AbuseIPDB if not already reported
- [ ] Block `177.7.30[.]146` at perimeter firewall / security group
- [ ] Investigate TCP tunnel target — port forwarding via honeypot
- [ ] Confirm tunnel target is not internal infrastructure
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-51184e83d0f1

| Field | Detail |
|---|---|
| **Source IP** | `116.98.104[.]138` |
| **First Seen** | 2026-12-07 00:10 |
| **Last Seen** | 2026-12-07 00:10 |
| **Session Duration** | 7s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TCP Tunnel** | ⚠️ `cowrie.direct-tcpip` — port forwarding / proxy attempt |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-07 00:10:51` | `cowrie.session.connect` |
| `2026-12-07 00:10:52` | `cowrie.client.version` |
| `2026-12-07 00:10:52` | `cowrie.client.kex` |
| `2026-12-07 00:10:54` | `cowrie.login.success` |
| `2026-12-07 00:10:54` | `cowrie.direct-tcpip.request` |
| `2026-12-07 00:10:59` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `116.98.104[.]138` to AbuseIPDB if not already reported
- [ ] Block `116.98.104[.]138` at perimeter firewall / security group
- [ ] Investigate TCP tunnel target — port forwarding via honeypot
- [ ] Confirm tunnel target is not internal infrastructure
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-43428e4f6c04

| Field | Detail |
|---|---|
| **Source IP** | `60.172.54[.]36` |
| **First Seen** | 2026-12-07 00:11 |
| **Last Seen** | 2026-12-07 00:11 |
| **Session Duration** | 9s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-07 00:11:00` | `cowrie.session.connect` |
| `2026-12-07 00:11:00` | `cowrie.client.version` |
| `2026-12-07 00:11:00` | `cowrie.client.kex` |
| `2026-12-07 00:11:02` | `cowrie.login.success` |
| `2026-12-07 00:11:09` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `60.172.54[.]36` to AbuseIPDB if not already reported
- [ ] Block `60.172.54[.]36` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-cb967a38eb68

| Field | Detail |
|---|---|
| **Source IP** | `93.117.127[.]141` |
| **First Seen** | 2026-12-07 00:11 |
| **Last Seen** | 2026-12-07 00:11 |
| **Session Duration** | 6s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TCP Tunnel** | ⚠️ `cowrie.direct-tcpip` — port forwarding / proxy attempt |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-07 00:11:01` | `cowrie.session.connect` |
| `2026-12-07 00:11:01` | `cowrie.client.version` |
| `2026-12-07 00:11:01` | `cowrie.client.kex` |
| `2026-12-07 00:11:03` | `cowrie.login.success` |
| `2026-12-07 00:11:03` | `cowrie.direct-tcpip.request` |
| `2026-12-07 00:11:07` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `93.117.127[.]141` to AbuseIPDB if not already reported
- [ ] Block `93.117.127[.]141` at perimeter firewall / security group
- [ ] Investigate TCP tunnel target — port forwarding via honeypot
- [ ] Confirm tunnel target is not internal infrastructure
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-ab4aefcf6df3

| Field | Detail |
|---|---|
| **Source IP** | `187.51.219[.]26` |
| **First Seen** | 2026-12-07 00:11 |
| **Last Seen** | 2026-12-07 00:11 |
| **Session Duration** | 7s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TCP Tunnel** | ⚠️ `cowrie.direct-tcpip` — port forwarding / proxy attempt |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-07 00:11:08` | `cowrie.session.connect` |
| `2026-12-07 00:11:09` | `cowrie.client.version` |
| `2026-12-07 00:11:09` | `cowrie.client.kex` |
| `2026-12-07 00:11:10` | `cowrie.login.success` |
| `2026-12-07 00:11:11` | `cowrie.direct-tcpip.request` |
| `2026-12-07 00:11:16` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `187.51.219[.]26` to AbuseIPDB if not already reported
- [ ] Block `187.51.219[.]26` at perimeter firewall / security group
- [ ] Investigate TCP tunnel target — port forwarding via honeypot
- [ ] Confirm tunnel target is not internal infrastructure
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-e7083b2f12a1

| Field | Detail |
|---|---|
| **Source IP** | `49.206.194[.]29` |
| **First Seen** | 2026-12-07 00:11 |
| **Last Seen** | 2026-12-07 00:11 |
| **Session Duration** | 7s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TCP Tunnel** | ⚠️ `cowrie.direct-tcpip` — port forwarding / proxy attempt |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-07 00:11:11` | `cowrie.session.connect` |
| `2026-12-07 00:11:12` | `cowrie.client.version` |
| `2026-12-07 00:11:12` | `cowrie.client.kex` |
| `2026-12-07 00:11:14` | `cowrie.login.success` |
| `2026-12-07 00:11:14` | `cowrie.direct-tcpip.request` |
| `2026-12-07 00:11:19` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `49.206.194[.]29` to AbuseIPDB if not already reported
- [ ] Block `49.206.194[.]29` at perimeter firewall / security group
- [ ] Investigate TCP tunnel target — port forwarding via honeypot
- [ ] Confirm tunnel target is not internal infrastructure
- [ ] Escalate to Tier 2 if pattern repeats next shift

### Additional priority cases (509) — compact view

| Case | Severity | Source IP | First Seen | Auth | Cmds | DL | TTPs |
|---|---|---|---|---|---|---|---|
| IR-8906b5ccad8a | HIGH | `61.246.239[.]15` | 2026-12-07 00:11 | Y | 0 | 0 | `T1078 · T1592` |
| IR-62c5821123ff | HIGH | `220.93.167[.]144` | 2026-12-07 00:11 | Y | 0 | 0 | `T1078 · T1592` |
| IR-95210fc85bc7 | HIGH | `182.75.227[.]178` | 2026-12-07 00:11 | Y | 0 | 0 | `T1078 · T1592` |
| IR-5f70fc1b5b48 | HIGH | `92.118.39[.]77` | 2026-12-07 00:11 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-c629ee149c27 | HIGH | `92.118.39[.]77` | 2026-12-07 00:14 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-8cfcd1aab657 | HIGH | `92.118.39[.]77` | 2026-12-07 00:16 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-4963b42afc05 | HIGH | `92.118.39[.]77` | 2026-12-07 00:18 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-fd2f93cf239b | HIGH | `178.178.222[.]47` | 2026-12-07 00:19 | Y | 0 | 0 | `T1078 · T1592` |
| IR-a80a4e025915 | HIGH | `46.191.197[.]143` | 2026-12-07 00:19 | Y | 0 | 0 | `T1078 · T1592` |
| IR-d5764c8da496 | HIGH | `92.118.39[.]77` | 2026-12-07 00:20 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-c650f39ca65a | HIGH | `197.155.225[.]93` | 2026-12-07 00:21 | Y | 0 | 0 | `T1078 · T1592` |
| IR-6fe997bca5de | HIGH | `125.130.102[.]172` | 2026-12-07 00:21 | Y | 0 | 0 | `T1078 · T1592` |
| IR-f62fc367ac60 | HIGH | `121.131.220[.]142` | 2026-12-07 00:21 | Y | 0 | 0 | `T1078 · T1592` |
| IR-ee0dac7734e9 | HIGH | `189.56.0[.]19` | 2026-12-07 00:21 | Y | 0 | 0 | `T1078 · T1592` |
| IR-006565c6a437 | HIGH | `82.96.32[.]42` | 2026-12-07 00:21 | Y | 0 | 0 | `T1078 · T1592` |
| IR-cab54d96dc59 | HIGH | `121.131.220[.]150` | 2026-12-07 00:21 | Y | 0 | 0 | `T1078 · T1592` |
| IR-4644f508e294 | HIGH | `209.6.226[.]104` | 2026-12-07 00:22 | Y | 0 | 0 | `T1078 · T1592` |
| IR-3ed5736e0cb7 | HIGH | `217.211.237[.]213` | 2026-12-07 00:22 | Y | 0 | 0 | `T1078 · T1592` |
| IR-cf257c540e49 | HIGH | `92.118.39[.]77` | 2026-12-07 00:22 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-20cadc52bc7f | HIGH | `122.160.80[.]105` | 2026-12-07 00:23 | Y | 0 | 0 | `T1078 · T1592` |
| IR-6202a0dabb5c | HIGH | `201.28.237[.]90` | 2026-12-07 00:23 | Y | 0 | 0 | `T1078 · T1592` |
| IR-3b650d7f7f71 | HIGH | `178.178.222[.]50` | 2026-12-07 00:24 | Y | 0 | 0 | `T1078 · T1592` |
| IR-3a884549f7d3 | HIGH | `36.249.60[.]142` | 2026-12-07 00:24 | Y | 0 | 0 | `T1078 · T1592` |
| IR-2f3b9a371049 | HIGH | `222.117.0[.]253` | 2026-12-07 00:24 | Y | 0 | 0 | `T1078 · T1592` |
| IR-9c77e94ee316 | HIGH | `178.208.254[.]32` | 2026-12-07 00:24 | Y | 0 | 0 | `T1078 · T1592` |
| IR-fda112a5c4e7 | HIGH | `50.212.27[.]150` | 2026-12-07 00:24 | Y | 0 | 0 | `T1078 · T1592` |
| IR-5a14de028e09 | HIGH | `92.118.39[.]77` | 2026-12-07 00:25 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-cc3410a84570 | HIGH | `92.118.39[.]77` | 2026-12-07 00:27 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-3c101348f997 | HIGH | `82.117.126[.]160` | 2026-12-07 00:28 | Y | 0 | 0 | `T1078 · T1592` |
| IR-813ec2f011a6 | HIGH | `196.189.59[.]226` | 2026-12-07 00:28 | Y | 0 | 0 | `T1078 · T1592` |
| IR-1cc82f417f8b | HIGH | `92.118.39[.]77` | 2026-12-07 00:29 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-ed8b0f048fe7 | HIGH | `170.233.29[.]175` | 2026-12-07 00:30 | Y | 0 | 0 | `T1078 · T1592` |
| IR-b8b91c5fb3f8 | HIGH | `121.131.220[.]139` | 2026-12-07 00:30 | Y | 0 | 0 | `T1078 · T1592` |
| IR-699fa3be1f37 | HIGH | `78.66.45[.]101` | 2026-12-07 00:30 | Y | 0 | 0 | `T1078 · T1592` |
| IR-1dad02e90b7a | HIGH | `88.88.155[.]138` | 2026-12-07 00:30 | Y | 0 | 0 | `T1078 · T1592` |
| IR-8418b97ddc78 | HIGH | `36.64.36[.]101` | 2026-12-07 00:30 | Y | 0 | 0 | `T1078 · T1592` |
| IR-73797239c967 | HIGH | `201.163.73[.]93` | 2026-12-07 00:31 | Y | 0 | 0 | `T1078 · T1592` |
| IR-fe8db446d1a8 | HIGH | `36.64.33[.]82` | 2026-12-07 00:31 | Y | 0 | 0 | `T1078 · T1592` |
| IR-20989cb96822 | HIGH | `177.27.76[.]210` | 2026-12-07 00:31 | Y | 0 | 0 | `T1078 · T1592` |
| IR-7a1144adc593 | HIGH | `92.118.39[.]77` | 2026-12-07 00:31 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-c52116f8e09c | HIGH | `46.59.91[.]85` | 2026-12-07 00:32 | Y | 0 | 0 | `T1078 · T1592` |
| IR-3d60e465e573 | HIGH | `77.105.207[.]233` | 2026-12-07 00:32 | Y | 0 | 0 | `T1078 · T1592` |
| IR-594d5c65d120 | HIGH | `182.95.102[.]190` | 2026-12-07 00:32 | Y | 0 | 0 | `T1078 · T1592` |
| IR-1fefb0ea0d58 | HIGH | `125.72.150[.]250` | 2026-12-07 00:32 | Y | 0 | 0 | `T1078 · T1592` |
| IR-954fa3c21bef | HIGH | `200.232.114[.]71` | 2026-12-07 00:32 | Y | 0 | 0 | `T1078 · T1592` |
| IR-6f0c4797269c | HIGH | `58.57.154[.]146` | 2026-12-07 00:32 | Y | 0 | 0 | `T1078 · T1592` |
| IR-8cb4e695f27a | HIGH | `114.104.153[.]51` | 2026-12-07 00:33 | Y | 0 | 0 | `T1078 · T1592` |
| IR-a98ab877d910 | HIGH | `60.249.251[.]88` | 2026-12-07 00:33 | Y | 0 | 0 | `T1078 · T1592` |
| IR-810598075567 | HIGH | `92.118.39[.]77` | 2026-12-07 00:34 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-b94bf62231f8 | HIGH | `118.43.231[.]252` | 2026-12-07 00:34 | Y | 0 | 0 | `T1078 · T1592` |
| IR-5eb3528a628e | HIGH | `72.225.141[.]225` | 2026-12-07 00:34 | Y | 0 | 0 | `T1078 · T1592` |
| IR-29d7ab1d8ee8 | HIGH | `90.230.115[.]5` | 2026-12-07 00:34 | Y | 0 | 0 | `T1078 · T1592` |
| IR-d7646b7c584d | HIGH | `92.118.39[.]77` | 2026-12-07 00:36 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-9819482b8c62 | HIGH | `85.105.217[.]63` | 2026-12-07 00:37 | Y | 0 | 0 | `T1078 · T1592` |
| IR-7a26e904d949 | HIGH | `191.210.73[.]33` | 2026-12-07 00:37 | Y | 0 | 0 | `T1078 · T1592` |
| IR-2097d3227782 | HIGH | `178.178.222[.]57` | 2026-12-07 00:38 | Y | 0 | 0 | `T1078 · T1592` |
| IR-cdc1d9fecd43 | HIGH | `219.248.4[.]146` | 2026-12-07 00:38 | Y | 0 | 0 | `T1078 · T1592` |
| IR-535f5b29c9e3 | HIGH | `92.118.39[.]77` | 2026-12-07 00:38 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-4ce623db7b83 | HIGH | `92.118.39[.]77` | 2026-12-07 00:40 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-4c17de8589ce | HIGH | `92.118.39[.]77` | 2026-12-07 00:42 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-ffe5742979c9 | HIGH | `219.129.96[.]2` | 2026-12-07 00:43 | Y | 0 | 0 | `T1078 · T1592` |
| IR-b37f210eb256 | HIGH | `79.138.90[.]195` | 2026-12-07 00:43 | Y | 0 | 0 | `T1078 · T1592` |
| IR-e892c561205c | HIGH | `191.241.142[.]180` | 2026-12-07 00:43 | Y | 0 | 0 | `T1078 · T1592` |
| IR-87e38f83751d | HIGH | `201.28.171[.]203` | 2026-12-07 00:43 | Y | 0 | 0 | `T1078 · T1592` |
| IR-4ad595b27861 | HIGH | `125.228.154[.]55` | 2026-12-07 00:43 | Y | 0 | 0 | `T1078 · T1592` |
| IR-9432f5378bf4 | HIGH | `92.118.39[.]77` | 2026-12-07 00:45 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-a81eb09fa80c | HIGH | `87.103.126[.]54` | 2026-12-07 00:45 | Y | 0 | 0 | `T1078 · T1592` |
| IR-54cfdf9bcb51 | HIGH | `14.127.13[.]100` | 2026-12-07 00:45 | Y | 0 | 0 | `T1078 · T1592` |
| IR-a8fcdcee2f14 | HIGH | `92.118.39[.]77` | 2026-12-07 00:47 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-8e825871f973 | HIGH | `101.13.4[.]119` | 2026-12-07 00:48 | Y | 0 | 0 | `T1078 · T1592` |
| IR-78655938d71c | HIGH | `101.13.1[.]58` | 2026-12-07 00:49 | Y | 0 | 0 | `T1078 · T1592` |
| IR-b31a8a83e2c8 | HIGH | `60.166.8[.]174` | 2026-12-07 00:49 | Y | 0 | 0 | `T1078 · T1592` |
| IR-062ebba57a7a | HIGH | `186.201.240[.]42` | 2026-12-07 00:49 | Y | 0 | 0 | `T1078 · T1592` |
| IR-f911faaedd0b | HIGH | `92.118.39[.]77` | 2026-12-07 00:49 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-f05cdb67da85 | HIGH | `180.94.75[.]146` | 2026-12-07 00:50 | Y | 0 | 0 | `T1078 · T1592` |
| IR-d159fac4090e | HIGH | `103.67.188[.]52` | 2026-12-07 00:50 | Y | 0 | 0 | `T1078 · T1592` |
| IR-19af014dcd3b | HIGH | `92.118.39[.]77` | 2026-12-07 00:51 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-a2aa8bc21e0a | HIGH | `92.118.39[.]77` | 2026-12-07 00:53 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-df058392eb28 | HIGH | `49.124.151[.]13` | 2026-12-07 00:53 | Y | 0 | 0 | `T1078 · T1592` |
| IR-e008b2bd47c1 | HIGH | `110.172.147[.]190` | 2026-12-07 00:54 | Y | 0 | 0 | `T1078 · T1592` |
| IR-4adf80b1c571 | HIGH | `92.118.39[.]77` | 2026-12-07 00:55 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-9a4f22288f67 | HIGH | `92.118.39[.]77` | 2026-12-07 00:57 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-454d9c7639c5 | HIGH | `182.76.36[.]62` | 2026-12-07 00:59 | Y | 0 | 0 | `T1078 · T1592` |
| IR-1a9c5ba19228 | HIGH | `122.185.44[.]206` | 2026-12-07 01:00 | Y | 0 | 0 | `T1078 · T1592` |
| IR-a9746dbe370e | HIGH | `201.15.149[.]254` | 2026-12-07 01:01 | Y | 0 | 0 | `T1078 · T1592` |
| IR-eb1051a13f21 | HIGH | `175.43.184[.]213` | 2026-12-07 01:01 | Y | 0 | 0 | `T1078 · T1592` |
| IR-0f59b10ba496 | HIGH | `183.239.20[.]236` | 2026-12-07 01:02 | Y | 0 | 0 | `T1078 · T1592` |
| IR-c6c246722962 | HIGH | `218.29.196[.]162` | 2026-12-07 01:02 | Y | 0 | 0 | `T1078 · T1592` |
| IR-4d3ee48dd350 | HIGH | `207.219.222[.]29` | 2026-12-07 01:03 | Y | 0 | 0 | `T1078 · T1592` |
| IR-b9ec97cb21c4 | HIGH | `27.24.141[.]160` | 2026-12-07 01:03 | Y | 0 | 0 | `T1078 · T1592` |
| IR-f1f8cf9db137 | HIGH | `218.23.95[.]14` | 2026-12-07 01:04 | Y | 0 | 0 | `T1078 · T1592` |
| IR-6919fc054a78 | HIGH | `49.124.152[.]216` | 2026-12-07 01:06 | Y | 0 | 0 | `T1078 · T1592` |
| IR-a83523ca0d92 | HIGH | `176.103.15[.]188` | 2026-12-07 01:06 | Y | 0 | 0 | `T1078 · T1592` |
| IR-2682d5de37f8 | HIGH | `185.2.228[.]48` | 2026-12-07 01:06 | Y | 0 | 0 | `T1078 · T1592` |
| IR-d24bfbb8b187 | HIGH | `182.95.178[.]154` | 2026-12-07 01:06 | Y | 0 | 0 | `T1078 · T1592` |
| IR-c790a9070f8f | HIGH | `90.150.172[.]17` | 2026-12-07 01:07 | Y | 0 | 0 | `T1078 · T1592` |
| IR-3e1c46480323 | HIGH | `121.229.107[.]184` | 2026-12-07 01:07 | Y | 0 | 0 | `T1078 · T1592` |
| IR-049b0a2da5a4 | HIGH | `58.250.203[.]231` | 2026-12-07 01:10 | Y | 0 | 0 | `T1078 · T1592` |
| IR-0b4d1d412ccc | HIGH | `176.53.159[.]196` | 2026-12-07 01:10 | Y | 0 | 0 | `T1078 · T1592` |
| IR-696d3297c497 | HIGH | `186.239.41[.]74` | 2026-12-07 01:10 | Y | 0 | 0 | `T1078 · T1592` |
_… 409 more priority case(s) in ir_cases.json_

---

## 📡 Reconnaissance Activity — Grouped by Source IP

> Repeated connect/close sessions with no auth success, commands, or downloads.
> Grouped within a 120-minute window per IP to reduce noise.

| IP | Sessions | First Seen | Last Seen | Duration | Login Attempts | TTPs | Severity |
|---|---|---|---|---|---|---|---|
| `125.59.204[.]176` | **3** | 2026-12-07 01:30 | 2026-12-07 04:10 | 2m | 0 | `T1592` | 🟢 LOW |
| `103.190.133[.]14` | **2** | 2026-12-07 03:58 | 2026-12-07 04:01 | 0m | 0 | `T1592` | 🟢 LOW |
| `45.79.115[.]134` | **2** | 2026-12-07 01:43 | 2026-12-07 02:52 | 0m | 0 | `T1592` | 🟢 LOW |
| `70.32.86[.]195` | **2** | 2026-12-07 01:42 | 2026-12-07 02:08 | 2m | 0 | `T1592` | 🟢 LOW |
| `1.235.192[.]214` | 1 | 2026-12-07 02:31 | 2026-12-07 02:31 | 0s | 0 | `T1592` | 🟢 LOW |
| `103.159.167[.]129` | 1 | 2026-12-07 01:03 | 2026-12-07 01:03 | 11s | 0 | `T1592` | 🟢 LOW |
| `103.191.14[.]243` | 1 | 2026-12-07 01:40 | 2026-12-07 01:40 | 0s | 0 | `T1592` | 🟢 LOW |
| `103.29.185[.]162` | 1 | 2026-12-07 00:24 | 2026-12-07 00:25 | 9s | 0 | `T1592` | 🟢 LOW |
| `104.238.118[.]239` | 1 | 2026-12-07 04:07 | 2026-12-07 04:08 | 63s | 0 | `T1592` | 🟢 LOW |
| `106.0.165[.]219` | 1 | 2026-12-07 04:05 | 2026-12-07 04:05 | 8s | 0 | `T1592` | 🟢 LOW |
| `106.112.194[.]160` | 1 | 2026-12-07 02:40 | 2026-12-07 02:40 | 0s | 0 | `T1592` | 🟢 LOW |
| `110.78.165[.]192` | 1 | 2026-12-07 04:47 | 2026-12-07 04:48 | 8s | 0 | `T1592` | 🟢 LOW |
| `111.56.30[.]30` | 1 | 2026-12-07 04:00 | 2026-12-07 04:01 | 25s | 0 | `T1592` | 🟢 LOW |
| `119.93.153[.]178` | 1 | 2026-12-07 02:37 | 2026-12-07 02:37 | 0s | 0 | `T1592` | 🟢 LOW |
| `121.131.220[.]155` | 1 | 2026-12-07 00:34 | 2026-12-07 00:34 | 0s | 0 | `T1592` | 🟢 LOW |
| `121.177.214[.]72` | 1 | 2026-12-07 02:51 | 2026-12-07 02:51 | 25s | 0 | `T1592` | 🟢 LOW |
| `123.180.188[.]162` | 1 | 2026-12-07 03:26 | 2026-12-07 03:26 | 0s | 0 | `T1592` | 🟢 LOW |
| `124.83.9[.]140` | 1 | 2026-12-07 02:45 | 2026-12-07 02:45 | 2s | 0 | `T1592` | 🟢 LOW |
| `133.88.104[.]87` | 1 | 2026-12-07 01:41 | 2026-12-07 01:41 | 0s | 0 | `T1592` | 🟢 LOW |
| `138.97.64[.]146` | 1 | 2026-12-07 01:14 | 2026-12-07 01:14 | 2s | 0 | `T1592` | 🟢 LOW |
| `150.138.115[.]76` | 1 | 2026-12-07 02:29 | 2026-12-07 02:31 | 120s | 0 | `T1592` | 🟢 LOW |
| `159.196.65[.]138` | 1 | 2026-12-07 01:14 | 2026-12-07 01:14 | 0s | 0 | `T1592` | 🟢 LOW |
| `165.154.51[.]221` | 1 | 2026-12-07 01:28 | 2026-12-07 01:28 | 0s | 0 | `T1592` | 🟢 LOW |
| `165.22.105[.]175` | 1 | 2026-12-07 01:48 | 2026-12-07 01:50 | 120s | 0 | `T1592` | 🟢 LOW |
| `170.233.29[.]175` | 1 | 2026-12-07 01:31 | 2026-12-07 01:31 | 1s | 0 | `T1592` | 🟢 LOW |
| `171.8.7[.]8` | 1 | 2026-12-07 04:17 | 2026-12-07 04:18 | 2s | 0 | `T1592` | 🟢 LOW |
| `176.112.100[.]123` | 1 | 2026-12-07 01:04 | 2026-12-07 01:04 | 0s | 0 | `T1592` | 🟢 LOW |
| `176.57.76[.]206` | 1 | 2026-12-07 04:37 | 2026-12-07 04:37 | 4s | 0 | `T1592` | 🟢 LOW |
| `177.23.93[.]9` | 1 | 2026-12-07 02:33 | 2026-12-07 02:35 | 120s | 0 | `T1592` | 🟢 LOW |
| `18.218.118[.]203` | 1 | 2026-12-07 04:15 | 2026-12-07 04:15 | 0s | 0 | `T1592` | 🟢 LOW |
| `18.97.19[.]191` | 1 | 2026-12-07 00:27 | 2026-12-07 00:27 | 5s | 0 | `T1592` | 🟢 LOW |
| `18.97.5[.]6` | 1 | 2026-12-07 02:13 | 2026-12-07 02:13 | 5s | 0 | `T1592` | 🟢 LOW |
| `181.10.138[.]162` | 1 | 2026-12-07 01:31 | 2026-12-07 01:31 | 0s | 0 | `T1592` | 🟢 LOW |
| `183.171.154[.]29` | 1 | 2026-12-07 01:54 | 2026-12-07 01:54 | 1s | 0 | `T1592` | 🟢 LOW |
| `183.171.208[.]25` | 1 | 2026-12-07 03:28 | 2026-12-07 03:28 | 10s | 0 | `T1592` | 🟢 LOW |
| `183.171.4[.]138` | 1 | 2026-12-07 02:07 | 2026-12-07 02:07 | 0s | 0 | `T1592` | 🟢 LOW |
| `183.171.55[.]249` | 1 | 2026-12-07 03:22 | 2026-12-07 03:24 | 120s | 0 | `T1592` | 🟢 LOW |
| `185.129.216[.]63` | 1 | 2026-12-07 00:33 | 2026-12-07 00:35 | 120s | 0 | `T1592` | 🟢 LOW |
| `185.237.217[.]29` | 1 | 2026-12-07 01:18 | 2026-12-07 01:18 | 0s | 0 | `T1592` | 🟢 LOW |
| `186.64.123[.]242` | 1 | 2026-12-07 01:45 | 2026-12-07 01:45 | 0s | 0 | `T1592` | 🟢 LOW |
| `187.51.84[.]86` | 1 | 2026-12-07 04:28 | 2026-12-07 04:29 | 17s | 0 | `T1592` | 🟢 LOW |
| `189.56.0[.]19` | 1 | 2026-12-07 02:45 | 2026-12-07 02:45 | 13s | 0 | `T1592` | 🟢 LOW |
| `193.32.162[.]84` | 1 | 2026-12-07 04:20 | 2026-12-07 04:20 | 8s | 1 | `T1110.001 · T1592` | 🟢 LOW |
| `195.158.26[.]59` | 1 | 2026-12-07 03:07 | 2026-12-07 03:07 | 2s | 0 | `T1592` | 🟢 LOW |
| `195.178.110[.]217` | 1 | 2026-12-07 01:18 | 2026-12-07 01:18 | 3s | 1 | `T1110.001 · T1592` | 🟢 LOW |
| `195.225.96[.]236` | 1 | 2026-12-07 03:51 | 2026-12-07 03:51 | 0s | 0 | `T1592` | 🟢 LOW |
| `195.24.215[.]70` | 1 | 2026-12-07 01:37 | 2026-12-07 01:37 | 2s | 0 | `T1592` | 🟢 LOW |
| `196.189.124[.]218` | 1 | 2026-12-07 00:34 | 2026-12-07 00:34 | 0s | 0 | `T1592` | 🟢 LOW |
| `2.184.237[.]250` | 1 | 2026-12-07 04:01 | 2026-12-07 04:01 | 10s | 0 | `T1592` | 🟢 LOW |
| `2.184.61[.]196` | 1 | 2026-12-07 01:50 | 2026-12-07 01:50 | 2s | 0 | `T1592` | 🟢 LOW |
| `2.184.61[.]196` | 1 | 2026-12-07 04:54 | 2026-12-07 04:54 | 10s | 0 | `T1592` | 🟢 LOW |
| `20.118.27[.]146` | 1 | 2026-12-07 00:31 | 2026-12-07 00:31 | 10s | 0 | `T1592` | 🟢 LOW |
| `20.198.84[.]171` | 1 | 2026-12-07 02:26 | 2026-12-07 02:26 | 0s | 0 | `T1592` | 🟢 LOW |
| `20.83.27[.]69` | 1 | 2026-12-07 01:51 | 2026-12-07 01:51 | 0s | 0 | `T1592` | 🟢 LOW |
| `200.174.115[.]18` | 1 | 2026-12-07 02:38 | 2026-12-07 02:38 | 0s | 0 | `T1592` | 🟢 LOW |
| `202.150.138[.]153` | 1 | 2026-12-07 01:34 | 2026-12-07 01:34 | 0s | 0 | `T1592` | 🟢 LOW |
| `203.129.225[.]146` | 1 | 2026-12-07 03:25 | 2026-12-07 03:25 | 11s | 0 | `T1592` | 🟢 LOW |
| `217.154.228[.]0` | 1 | 2026-12-07 02:16 | 2026-12-07 02:16 | 0s | 0 | `T1592` | 🟢 LOW |
| `218.4.156[.]254` | 1 | 2026-12-07 04:14 | 2026-12-07 04:16 | 120s | 0 | `T1592` | 🟢 LOW |
| `220.119.37[.]141` | 1 | 2026-12-07 03:34 | 2026-12-07 03:34 | 0s | 0 | `T1592` | 🟢 LOW |
| `31.58.250[.]123` | 1 | 2026-12-07 02:39 | 2026-12-07 02:39 | 0s | 0 | `T1592` | 🟢 LOW |
| `35.206.181[.]15` | 1 | 2026-12-07 03:06 | 2026-12-07 03:06 | 0s | 0 | `T1592` | 🟢 LOW |
| `35.210.158[.]251` | 1 | 2026-12-07 03:41 | 2026-12-07 03:41 | 0s | 0 | `T1592` | 🟢 LOW |
| `35.210.17[.]107` | 1 | 2026-12-07 03:20 | 2026-12-07 03:20 | 0s | 0 | `T1592` | 🟢 LOW |
| `35.210.206[.]217` | 1 | 2026-12-07 04:15 | 2026-12-07 04:15 | 3s | 0 | `T1592` | 🟢 LOW |
| `35.210.98[.]104` | 1 | 2026-12-07 03:04 | 2026-12-07 03:04 | 2s | 0 | `T1592` | 🟢 LOW |
| `37.142.173[.]64` | 1 | 2026-12-07 00:28 | 2026-12-07 00:30 | 120s | 0 | `T1592` | 🟢 LOW |
| `39.109.114[.]248` | 1 | 2026-12-07 02:43 | 2026-12-07 02:43 | 0s | 0 | `T1592` | 🟢 LOW |
| `4.221.162[.]168` | 1 | 2026-12-07 02:16 | 2026-12-07 02:16 | 0s | 0 | `T1592` | 🟢 LOW |
| `43.133.249[.]60` | 1 | 2026-12-07 01:47 | 2026-12-07 01:47 | 0s | 0 | `T1592` | 🟢 LOW |
| `45.148.10[.]61` | 1 | 2026-12-07 04:05 | 2026-12-07 04:05 | 0s | 0 | `T1592` | 🟢 LOW |
| `45.194.92[.]46` | 1 | 2026-12-07 01:18 | 2026-12-07 01:18 | 0s | 0 | `T1592` | 🟢 LOW |
| `47.253.8[.]28` | 1 | 2026-12-07 04:45 | 2026-12-07 04:45 | 0s | 0 | `T1592` | 🟢 LOW |
| `49.124.152[.]240` | 1 | 2026-12-07 00:24 | 2026-12-07 00:24 | 0s | 0 | `T1592` | 🟢 LOW |
| `5.140.212[.]144` | 1 | 2026-12-07 00:59 | 2026-12-07 00:59 | 1s | 0 | `T1592` | 🟢 LOW |
| `52.17.17[.]185` | 1 | 2026-12-07 03:03 | 2026-12-07 03:03 | 0s | 0 | `T1592` | 🟢 LOW |
| `59.95.138[.]147` | 1 | 2026-12-07 00:14 | 2026-12-07 00:14 | 0s | 0 | `T1592` | 🟢 LOW |
| `61.2.246[.]139` | 1 | 2026-12-07 03:09 | 2026-12-07 03:09 | 6s | 0 | `T1592` | 🟢 LOW |
| `64.62.197[.]121` | 1 | 2026-12-07 04:41 | 2026-12-07 04:41 | 3s | 0 | `T1592` | 🟢 LOW |
| `65.20.138[.]3` | 1 | 2026-12-07 04:52 | 2026-12-07 04:53 | 81s | 0 | `T1592` | 🟢 LOW |
| `66.132.172[.]135` | 1 | 2026-12-07 03:03 | 2026-12-07 03:04 | 14s | 0 | `T1592` | 🟢 LOW |
| `66.132.172[.]43` | 1 | 2026-12-07 01:32 | 2026-12-07 01:32 | 4s | 0 | `T1592` | 🟢 LOW |
| `66.132.195[.]103` | 1 | 2026-12-07 01:45 | 2026-12-07 01:45 | 15s | 0 | `T1592` | 🟢 LOW |
| `66.23.115[.]214` | 1 | 2026-12-07 02:26 | 2026-12-07 02:26 | 0s | 0 | `T1592` | 🟢 LOW |
| `66.240.223[.]208` | 1 | 2026-12-07 02:46 | 2026-12-07 02:46 | 10s | 0 | `T1592` | 🟢 LOW |
| `77.239.124[.]120` | 1 | 2026-12-07 02:24 | 2026-12-07 02:24 | 0s | 0 | `T1592` | 🟢 LOW |
| `77.239.124[.]130` | 1 | 2026-12-07 00:34 | 2026-12-07 00:34 | 0s | 0 | `T1592` | 🟢 LOW |
| `78.128.112[.]74` | 1 | 2026-12-07 03:16 | 2026-12-07 03:16 | 6s | 0 | `T1592` | 🟢 LOW |
| `8.130.162[.]112` | 1 | 2026-12-07 02:27 | 2026-12-07 02:27 | 1s | 0 | `T1592` | 🟢 LOW |
| `8.243.73[.]199` | 1 | 2026-12-07 00:36 | 2026-12-07 00:36 | 6s | 0 | `T1592` | 🟢 LOW |
| `80.94.92[.]234` | 1 | 2026-12-07 02:23 | 2026-12-07 02:23 | 10s | 0 | `T1592` | 🟢 LOW |
| `84.54.72[.]218` | 1 | 2026-12-07 04:22 | 2026-12-07 04:22 | 0s | 0 | `T1592` | 🟢 LOW |
| `88.248.250[.]143` | 1 | 2026-12-07 04:26 | 2026-12-07 04:28 | 120s | 0 | `T1592` | 🟢 LOW |
| `98.70.48[.]241` | 1 | 2026-12-07 01:39 | 2026-12-07 01:39 | 0s | 0 | `T1592` | 🟢 LOW |
| `99.121.112[.]251` | 1 | 2026-12-07 01:47 | 2026-12-07 01:47 | 8s | 0 | `T1592` | 🟢 LOW |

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
| `178.208.254[.]32` | RU | Metroset Ltd. | **100** ⚠️ | 2 |
| `121.189.226[.]81` | KR | Korea Telecom | **100** ⚠️ | 50 |
| `147.15.110[.]51` | BR | Oracle Corporation | **100** ⚠️ | 23 |
| `66.45.144[.]201` | US | Midcontinent Communications | **100** ⚠️ | 50 |
| `196.216.81[.]126` | RW | Liquid Rwanda | **100** ⚠️ | 50 |
| `217.211.208[.]125` | SE | Telia Network Services | **100** ⚠️ | 50 |
| `35.210.158[.]251` | BE | Google LLC | **100** ⚠️ | 32 |
| `60.214.127[.]246` | CN | China Unicom Shandong province network | **100** ⚠️ | 50 |
| `82.117.126[.]160` | SE | Bredband2 AB | **100** ⚠️ | 24 |
| `176.103.15[.]188` | UA | CHP Zarko Alexandr Ivanovich | **100** ⚠️ | 24 |

---

## 🎯 Top TTPs Observed (MITRE ATT&CK)

| TTP ID | Count |
|---|---|
| [T1592](https://attack.mitre.org/techniques/T1592) | 566 |
| [T1078](https://attack.mitre.org/techniques/T1078) | 537 |
| [T1059.004](https://attack.mitre.org/techniques/T1059/004) | 96 |
| [T1021.004](https://attack.mitre.org/techniques/T1021/004) | 3 |
| [T1105](https://attack.mitre.org/techniques/T1105) | 3 |

---

## 🔕 False Positive Summary (26 filtered)

| Reason | Count |
|---|---|
| AbuseIPDB score 0 below threshold 25 | 12 |
| AbuseIPDB score 17 below threshold 25 | 1 |
| AbuseIPDB score 21 below threshold 25 | 1 |
| AbuseIPDB score 22 below threshold 25 | 2 |
| AbuseIPDB score 24 below threshold 25 | 1 |
| AbuseIPDB score 4 below threshold 25 | 1 |
| Mass-scanner pattern: no commands, no downloads, ≤2 login attempts | 8 |

> FP threshold: AbuseIPDB score < 25. Known scanner ISPs auto-filtered.

---

## ⚙️ Pipeline Health

| Tool | Role | Status |
|---|---|---|
| Tool 05  | Network Monitor (port 2222) | ✅ HEALTHY |
| Tool 26  | Incident Timeline Generator | ✅ 660 cases |
| Tool 34  | Credential Extractor        | ✅ 2362 attempts |
| Tool 35  | SSH Fingerprint Aggregator  | ✅ 21 fingerprints |
| Tool 36  | Command Clustering          | ✅ 102 clusters |
| Tool 27  | Threat Intel Feeder         | ✅ 471 IPs enriched |
| Tool 29  | False Positive Tracker      | ✅ 26 filtered (3.9%) |
| Tool 30  | Metric Exporter             | ✅ stats.json written |
| Tool 30b | ASN Clustering              | ✅ 195 ASNs |
| Tool 31  | Malware Analyzer            | ✅ 49 files |
| Tool 33  | YARA Classifier             | ✅ 39 classified |
| Tool 28  | SOC Handover Report         | ✅ This report (v2.2) |

> **Report grouping:** 534 priority case(s) shown individually · 95 recon entry/entries in table (4 group(s) consolidating 9 session(s)).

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
_Report time: 2026-12-07T05:03:02Z_
