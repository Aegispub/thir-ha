# 🛡 THIR · SOC Shift Handover Report

| Field | Value |
|---|---|
| **Report Date** | 2026-12-17 |
| **Generated At** | 2026-12-17T03:54:03Z |
| **Shift Time** | 03:54 UTC |
| **Honeypot Status** | ✅ HEALTHY |
| **Source** | Cowrie SSH Honeypot · Oracle Cloud HA · Port 2222 |

---

## 📊 Executive Summary

| Metric | Value |
|---|---|
| Total Sessions Captured | **53** |
| Confirmed Threats | **39** |
| False Positives Filtered | **14** (26.4%) |
| Unique Attacker IPs | **47** |
| Countries of Origin | **18** |
| High Severity Cases | **12** |
| Medium Severity Cases | **0** |
| Low Severity Cases | **41** |
| Malware Samples Analyzed | **9** HIGH · **26** MED · 0 empty upload attempt(s) |

---

## 🔑 Credential Intelligence

| Metric | Value |
|---|---|
| Total Auth Attempts | **379** |
| Unique Credential Pairs | **375** |
| Unique Usernames | **177** |
| Unique Passwords | **296** |
| Successful Auth Pairs | **378** |

**Top Usernames:**

| Username | Attempts |
|---|---|
| `root` | 129 |
| `admin` | 18 |
| `ubuntu` | 9 |
| `deploy` | 8 |
| `kryan` | 4 |

**Top Passwords:**

| Password | Attempts |
|---|---|
| `123456` | 20 |
| `123` | 10 |
| `12345678` | 7 |
| `1234` | 7 |
| `password` | 6 |

**Top Credential Pairs:**

| Username | Password | Attempts |
|---|---|---|
| `nvidia` | `nvidia` | 2 |
| `GET / HTTP/1.1` | `Host: 129.80.119.236:2323` | 2 |
| `admin` | `password` | 2 |
| `admin` | `admin` | 2 |
| `debian` | `debian` | 1 |

**⚠️ Successful Auth Pairs (Priority — cross-reference with IR cases):**

| Username | Password | Source IP | Timestamp |
|---|---|---|---|
| `debian` | `debian` | `93.123.109.181` | 2026-12-17T00:01:29 |
| `ftpuser` | `ftpuser` | `93.123.109.181` | 2026-12-17T00:04:50 |
| `root` | `112233` | `104.244.79.113` | 2026-12-17T00:06:09 |
| `root` | `1122331234` | `104.244.79.113` | 2026-12-17T00:06:09 |
| `nvidia` | `nvidia` | `93.123.109.181` | 2026-12-17T00:07:40 |
| `mapr` | `mapr` | `93.123.109.181` | 2026-12-17T00:11:11 |
| `GET / HTTP/1.1` | `Host: 129.80.119.236:2323` | `162.216.150.24` | 2026-12-17T00:11:16 |
| `root` | `pgj-heu05HQM=bMvz` | `93.123.109.181` | 2026-12-17T00:14:53 |
| `f5admin` | `f5admin` | `93.123.109.181` | 2026-12-17T00:20:54 |
| `azureuser` | `azureuser` | `93.123.109.181` | 2026-12-17T00:24:21 |
| `azureuser` | `1qaz@WSX` | `93.123.109.181` | 2026-12-17T00:27:14 |
| `vps` | `111` | `154.73.171.250` | 2026-12-17T00:29:18 |
| `jack` | `jack` | `93.123.109.181` | 2026-12-17T00:29:48 |
| `odoo` | `odoo` | `104.248.160.169` | 2026-12-17T00:31:25 |
| `kryan` | `kryan` | `93.123.109.181` | 2026-12-17T00:33:23 |
| `khe01` | `khe01` | `93.123.109.181` | 2026-12-17T00:36:28 |
| `gsulliva` | `gsulliva` | `93.123.109.181` | 2026-12-17T00:39:32 |
| `nadiah` | `nadiah` | `93.123.109.181` | 2026-12-17T00:42:52 |
| `nadiah` | `12345678` | `93.123.109.181` | 2026-12-17T00:46:12 |
| `kryan` | `12345678` | `93.123.109.181` | 2026-12-17T00:49:03 |
_… 358 more successful pair(s) in credentials.json_

---

## 🖥 SSH Fingerprint Intelligence

| Metric | Value |
|---|---|
| Total Sessions Parsed | **53** |
| Sessions with Fingerprint | **17** |
| Unique HASSH Fingerprints | **17** |

**Client Family Distribution:**

| Client Family | Sessions |
|---|---|
| Go SSH scanner | 12 |
| libssh | 6 |
| Unknown | 3 |
| OpenSSH | 2 |
| Perl Net::SSH | 1 |

**⚠️ Botnet/Scanner KEX Signatures Detected:**

| HASSH | Signature | Sessions | IPs |
|---|---|---|---|
| `16443846184e...` | Generic scanner | 3 | 2 |
| `f02b0c462905...` | libssh-based | 2 | 2 |
| `0a07365cc01f...` | Generic scanner | 2 | 2 |
| `c80a4c0a662b...` | Generic scanner | 1 | 1 |
| `3c0eaacec19b...` | Mirai/variant | 1 | 1 |

**Top Fingerprints:**

| HASSH | Client | Sessions | IPs | Botnet Sig |
|---|---|---|---|---|
| `95420f9d932d...` | libssh | 6 | 6 | — |
| `16443846184e...` | Go SSH scanner | 3 | 2 | Generic scanner |
| `f02b0c462905...` | OpenSSH | 2 | 2 | libssh-based |
| `0a07365cc01f...` | Go SSH scanner | 2 | 2 | Generic scanner |
| `c80a4c0a662b...` | Go SSH scanner | 1 | 1 | Generic scanner |
| `3c0eaacec19b...` | Perl Net::SSH | 1 | 1 | Mirai/variant |
| `f25b2be37ce3...` | Unknown | 1 | 1 | Modern SSH client |
| `98f63c4d9c87...` | Go SSH scanner | 1 | 1 | Generic scanner |

---

## ⚔️ Attack Campaign Intelligence

| Metric | Value |
|---|---|
| Total Command Clusters | **6** |
| Campaign Clusters | **1** |
| Highest Severity | **HIGH** |

**Active Campaigns:**

| Campaign | Severity | Sessions | IPs | TTPs |
|---|---|---|---|---|
| **mdrfckr SSH Key Injection** | 🔴 HIGH | 2 | 2 | `T1021.004, T1078, T1082, T1592` |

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
Source IPs: `104.248.160.169`, `154.73.171.250`

---

## 🌐 ASN Cluster Intelligence

| Metric | Value |
|---|---|
| Total IPs Analysed | **47** |
| Unique ASNs | **34** |
| High-Risk ASNs | **25** |
| Anon Infrastructure ASNs | **0** |

**Top Attack ASNs:**

| ASN | Provider | IPs | Risk |
|---|---|---|---|
| `AS0` |  | 7 | HIGH |
| `AS396982` | Google LLC | 4 | LOW |
| `AS6939` | Hurricane Electric LLC | 3 | HIGH |
| `AS15169` | Google LLC | 2 | HIGH |
| `AS213412` | ONYPHE SAS | 2 | LOW |
| `AS48090` | TECHOFF SRV LIMITED | 1 | HIGH |
| `AS201211` | LLC "Drugoy Telecom" | 1 | HIGH |
| `AS136880` | PT. Sumatra Multimedia Solusi | 1 | HIGH |

---

---

## 🚨 Priority Cases — Immediate Attention (9)

> Cases with auth success, command execution, or file downloads.
> Each requires individual review. Never grouped.

### 🔴 HIGH · IR-b81e0a96c74f

| Field | Detail |
|---|---|
| **Source IP** | `93.123.109[.]181` |
| **First Seen** | 2026-12-17 00:01 |
| **Last Seen** | 2026-12-17 00:01 |
| **Session Duration** | 1s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `/bin/./uname -s -v -n -r -m` |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-17 00:01:29` | `cowrie.session.connect` |
| `2026-12-17 00:01:29` | `cowrie.client.version` |
| `2026-12-17 00:01:29` | `cowrie.client.kex` |
| `2026-12-17 00:01:29` | `cowrie.login.success` |
| `2026-12-17 00:01:30` | `cowrie.session.params` |
| `2026-12-17 00:01:30` | `cowrie.command.input` |
| `2026-12-17 00:01:30` | `cowrie.log.closed` |
| `2026-12-17 00:01:30` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `93.123.109[.]181` to AbuseIPDB if not already reported
- [ ] Block `93.123.109[.]181` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-d6798ddda3ec

| Field | Detail |
|---|---|
| **Source IP** | `104.244.79[.]113` |
| **First Seen** | 2026-12-17 00:06 |
| **Last Seen** | 2026-12-17 00:06 |
| **Session Duration** | 2s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-17 00:06:07` | `cowrie.session.connect` |
| `2026-12-17 00:06:08` | `cowrie.client.version` |
| `2026-12-17 00:06:08` | `cowrie.client.kex` |
| `2026-12-17 00:06:09` | `cowrie.login.success` |
| `2026-12-17 00:06:10` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `104.244.79[.]113` to AbuseIPDB if not already reported
- [ ] Block `104.244.79[.]113` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-1cca9005a0f8

| Field | Detail |
|---|---|
| **Source IP** | `154.73.171[.]250` |
| **First Seen** | 2026-12-17 00:29 |
| **Last Seen** | 2026-12-17 00:29 |
| **Session Duration** | 23s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `cd ~; chattr -ia .ssh; lockr -ia .ssh, cd ~ && rm -rf .ssh && mkdir .ssh && echo "ssh-rsa AAAAB3NzaC1yc2EAAAABJQAAAQEArDp4cun2lhr4KUhBGE7VvAcwdli2a8dbnrTOrbMz1+5O73fcBOx8NVbUT0bUanUV9tJ2/9p7+vD0EpZ3Tz/+0kX34uAx1RV/75GVOmNx+9EuWOnvNoaJe0QXxziIg9eLBHpgLMuakb5+BgTFB+rKJAw9u9FSTDengvS8hX1kNFS4Mjux0hJOK8rvcEmPecjdySYMb66nylAKGwCEE6WEQHmd1mUPgHwGQ0hWCwsQk13yCGPK5w6hYp5zYkFnvlC8hGmd4Ww+u97k6pfTGTUbJk14ujvcD9iUKQTTWYYjIIu5PmUux5bsZ0R4WFwdIe6+i6rBLAsPKgAySVKPRK+oRw== mdrfckr">>.ssh/authorized_keys && chmod -R go= ~/.ssh && cd ~, echo __SSHB_0__; cat /proc/loadavg; ec=$?; echo; echo __SSHE_0_${ec}__; echo __SSHB_1__; uptime; ec=$?; echo; echo __SSHE_1_${ec}__; echo __SSHB_2__; cat /proc/uptime; ec=$?; echo; echo __SSHE_2_${ec}__; echo __SSHB_3__; uname -a; ec=$?; echo; echo __SSHE_3_${ec}__; echo __SSHB_4__; uname -r; ec=$?; echo; echo __SSHE_4_${ec}__; echo __SSHB_5__; cat /proc/version; ec=$?; echo; echo __SSHE_5_${ec}__; echo __SSHB_6__; cat /proc/sys/kernel/osrelease; ec=$?; echo; echo __SSHE_6_${ec}__; echo __SSHB_7__; hostname, cat /proc/loadavg, uptime` |
| **Download Attempts** | a8460f446be540410004b1a8db4083773fa46f7fe76fa84219c93daa1669f8f2 |
| **TTPs (MITRE)** | T1021.004 · T1078 · T1083 · T1105 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-17 00:29:16` | `cowrie.session.connect` |
| `2026-12-17 00:29:16` | `cowrie.client.version` |
| `2026-12-17 00:29:16` | `cowrie.client.kex` |
| `2026-12-17 00:29:18` | `cowrie.login.success` |
| `2026-12-17 00:29:18` | `cowrie.session.params` |
| `2026-12-17 00:29:18` | `cowrie.command.input` |
| `2026-12-17 00:29:18` | `cowrie.command.failed` |
| `2026-12-17 00:29:19` | `cowrie.log.closed` |
| `2026-12-17 00:29:20` | `cowrie.session.params` |
| `2026-12-17 00:29:20` | `cowrie.command.input` |
| `2026-12-17 00:29:20` | `cowrie.session.file_download` |
| `2026-12-17 00:29:20` | `cowrie.log.closed` |
| `2026-12-17 00:29:21` | `cowrie.session.params` |
| `2026-12-17 00:29:21` | `cowrie.command.input` |
| `2026-12-17 00:29:21` | `cowrie.log.closed` |
| … | _43 more event(s) — see ir_cases.json_ |

**Recommended Actions:**
- [ ] Submit `154.73.171[.]250` to AbuseIPDB if not already reported
- [ ] Block `154.73.171[.]250` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Submit download hash(es) to VirusTotal
- [ ] Run Tool 31 malware analyzer on captured payload(s)
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-c56e957c0471

| Field | Detail |
|---|---|
| **Source IP** | `104.248.160[.]169` |
| **First Seen** | 2026-12-17 00:31 |
| **Last Seen** | 2026-12-17 00:31 |
| **Session Duration** | 14s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `cd ~; chattr -ia .ssh; lockr -ia .ssh, cd ~ && rm -rf .ssh && mkdir .ssh && echo "ssh-rsa AAAAB3NzaC1yc2EAAAABJQAAAQEArDp4cun2lhr4KUhBGE7VvAcwdli2a8dbnrTOrbMz1+5O73fcBOx8NVbUT0bUanUV9tJ2/9p7+vD0EpZ3Tz/+0kX34uAx1RV/75GVOmNx+9EuWOnvNoaJe0QXxziIg9eLBHpgLMuakb5+BgTFB+rKJAw9u9FSTDengvS8hX1kNFS4Mjux0hJOK8rvcEmPecjdySYMb66nylAKGwCEE6WEQHmd1mUPgHwGQ0hWCwsQk13yCGPK5w6hYp5zYkFnvlC8hGmd4Ww+u97k6pfTGTUbJk14ujvcD9iUKQTTWYYjIIu5PmUux5bsZ0R4WFwdIe6+i6rBLAsPKgAySVKPRK+oRw== mdrfckr">>.ssh/authorized_keys && chmod -R go= ~/.ssh && cd ~, echo __SSHB_0__; cat /proc/loadavg; ec=$?; echo; echo __SSHE_0_${ec}__; echo __SSHB_1__; uptime; ec=$?; echo; echo __SSHE_1_${ec}__; echo __SSHB_2__; cat /proc/uptime; ec=$?; echo; echo __SSHE_2_${ec}__; echo __SSHB_3__; uname -a; ec=$?; echo; echo __SSHE_3_${ec}__; echo __SSHB_4__; uname -r; ec=$?; echo; echo __SSHE_4_${ec}__; echo __SSHB_5__; cat /proc/version; ec=$?; echo; echo __SSHE_5_${ec}__; echo __SSHB_6__; cat /proc/sys/kernel/osrelease; ec=$?; echo; echo __SSHE_6_${ec}__; echo __SSHB_7__; hostname, cat /proc/loadavg, uptime` |
| **Download Attempts** | a8460f446be540410004b1a8db4083773fa46f7fe76fa84219c93daa1669f8f2 |
| **TTPs (MITRE)** | T1021.004 · T1078 · T1083 · T1105 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-17 00:31:24` | `cowrie.session.connect` |
| `2026-12-17 00:31:24` | `cowrie.client.version` |
| `2026-12-17 00:31:25` | `cowrie.client.kex` |
| `2026-12-17 00:31:25` | `cowrie.login.success` |
| `2026-12-17 00:31:26` | `cowrie.session.params` |
| `2026-12-17 00:31:26` | `cowrie.command.input` |
| `2026-12-17 00:31:26` | `cowrie.command.failed` |
| `2026-12-17 00:31:26` | `cowrie.log.closed` |
| `2026-12-17 00:31:27` | `cowrie.session.params` |
| `2026-12-17 00:31:27` | `cowrie.command.input` |
| `2026-12-17 00:31:27` | `cowrie.session.file_download` |
| `2026-12-17 00:31:27` | `cowrie.log.closed` |
| `2026-12-17 00:31:27` | `cowrie.session.params` |
| `2026-12-17 00:31:27` | `cowrie.command.input` |
| `2026-12-17 00:31:28` | `cowrie.log.closed` |
| … | _43 more event(s) — see ir_cases.json_ |

**Recommended Actions:**
- [ ] Submit `104.248.160[.]169` to AbuseIPDB if not already reported
- [ ] Block `104.248.160[.]169` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Submit download hash(es) to VirusTotal
- [ ] Run Tool 31 malware analyzer on captured payload(s)
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-077849d01509

| Field | Detail |
|---|---|
| **Source IP** | `118.145.161[.]78` |
| **First Seen** | 2026-12-17 01:15 |
| **Last Seen** | 2026-12-17 01:21 |
| **Session Duration** | 301s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-17 01:15:58` | `cowrie.session.connect` |
| `2026-12-17 01:15:58` | `cowrie.client.version` |
| `2026-12-17 01:15:59` | `cowrie.client.kex` |
| `2026-12-17 01:16:00` | `cowrie.login.success` |
| `2026-12-17 01:21:00` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `118.145.161[.]78` to AbuseIPDB if not already reported
- [ ] Block `118.145.161[.]78` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-ebcc54af56da

| Field | Detail |
|---|---|
| **Source IP** | `5.255.99[.]194` |
| **First Seen** | 2026-12-17 01:45 |
| **Last Seen** | 2026-12-17 01:45 |
| **Session Duration** | 1s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `pwd` |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-17 01:45:19` | `cowrie.session.connect` |
| `2026-12-17 01:45:19` | `cowrie.client.version` |
| `2026-12-17 01:45:20` | `cowrie.client.kex` |
| `2026-12-17 01:45:20` | `cowrie.login.success` |
| `2026-12-17 01:45:21` | `cowrie.session.params` |
| `2026-12-17 01:45:21` | `cowrie.command.input` |
| `2026-12-17 01:45:21` | `cowrie.log.closed` |
| `2026-12-17 01:45:21` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `5.255.99[.]194` to AbuseIPDB if not already reported
- [ ] Block `5.255.99[.]194` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-39ae4de2db3f

| Field | Detail |
|---|---|
| **Source IP** | `97.105.118[.]78` |
| **First Seen** | 2026-12-17 01:50 |
| **Last Seen** | 2026-12-17 01:51 |
| **Session Duration** | 11s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-17 01:50:57` | `cowrie.session.connect` |
| `2026-12-17 01:50:57` | `cowrie.login.success` |
| `2026-12-17 01:50:58` | `cowrie.session.params` |
| `2026-12-17 01:51:09` | `cowrie.log.closed` |
| `2026-12-17 01:51:09` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `97.105.118[.]78` to AbuseIPDB if not already reported
- [ ] Block `97.105.118[.]78` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-1f7d02cda081

| Field | Detail |
|---|---|
| **Source IP** | `77.239.124[.]146` |
| **First Seen** | 2026-12-17 02:19 |
| **Last Seen** | 2026-12-17 02:19 |
| **Session Duration** | 1s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `uname -s -v -n -r -m` |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-17 02:19:55` | `cowrie.session.connect` |
| `2026-12-17 02:19:55` | `cowrie.client.version` |
| `2026-12-17 02:19:55` | `cowrie.client.kex` |
| `2026-12-17 02:19:55` | `cowrie.login.success` |
| `2026-12-17 02:19:56` | `cowrie.session.params` |
| `2026-12-17 02:19:56` | `cowrie.command.input` |
| `2026-12-17 02:19:56` | `cowrie.log.closed` |
| `2026-12-17 02:19:56` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `77.239.124[.]146` to AbuseIPDB if not already reported
- [ ] Block `77.239.124[.]146` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-f919eb36cb3a

| Field | Detail |
|---|---|
| **Source IP** | `35.210.125[.]55` |
| **First Seen** | 2026-12-17 02:28 |
| **Last Seen** | 2026-12-17 02:29 |
| **Session Duration** | 2s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-17 02:28:57` | `cowrie.session.connect` |
| `2026-12-17 02:28:57` | `cowrie.client.version` |
| `2026-12-17 02:28:57` | `cowrie.client.kex` |
| `2026-12-17 02:29:00` | `cowrie.login.success` |
| `2026-12-17 02:29:00` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `35.210.125[.]55` to AbuseIPDB if not already reported
- [ ] Block `35.210.125[.]55` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

---

## 📡 Reconnaissance Activity — Grouped by Source IP

> Repeated connect/close sessions with no auth success, commands, or downloads.
> Grouped within a 120-minute window per IP to reduce noise.

| IP | Sessions | First Seen | Last Seen | Duration | Login Attempts | TTPs | Severity |
|---|---|---|---|---|---|---|---|
| `101.227.82[.]227` | 1 | 2026-12-17 01:21 | 2026-12-17 01:23 | 120s | 0 | `T1592` | 🟢 LOW |
| `103.106.113[.]38` | 1 | 2026-12-17 00:39 | 2026-12-17 00:39 | 0s | 0 | `T1592` | 🟢 LOW |
| `114.239.63[.]219` | 1 | 2026-12-17 00:42 | 2026-12-17 00:42 | 13s | 0 | `T1592` | 🟢 LOW |
| `117.216.42[.]243` | 1 | 2026-12-17 01:47 | 2026-12-17 01:47 | 0s | 0 | `T1592` | 🟢 LOW |
| `118.145.161[.]78` | 1 | 2026-12-17 01:15 | 2026-12-17 01:15 | 0s | 0 | `T1592` | 🟢 LOW |
| `121.146.231[.]73` | 1 | 2026-12-17 00:50 | 2026-12-17 00:50 | 30s | 0 | `T1592` | 🟢 LOW |
| `138.59.175[.]47` | 1 | 2026-12-17 00:26 | 2026-12-17 00:26 | 0s | 0 | `T1592` | 🟢 LOW |
| `151.243.11[.]136` | 1 | 2026-12-17 00:39 | 2026-12-17 00:39 | 3s | 0 | `T1592` | 🟢 LOW |
| `152.32.209[.]108` | 1 | 2026-12-17 01:26 | 2026-12-17 01:27 | 15s | 0 | `T1592` | 🟢 LOW |
| `165.22.105[.]175` | 1 | 2026-12-17 02:19 | 2026-12-17 02:19 | 30s | 0 | `T1592` | 🟢 LOW |
| `172.236.228[.]197` | 1 | 2026-12-17 01:09 | 2026-12-17 01:09 | 0s | 0 | `T1592` | 🟢 LOW |
| `185.73.16[.]102` | 1 | 2026-12-17 01:55 | 2026-12-17 01:55 | 0s | 0 | `T1592` | 🟢 LOW |
| `186.19.64[.]124` | 1 | 2026-12-17 01:35 | 2026-12-17 01:35 | 0s | 0 | `T1592` | 🟢 LOW |
| `186.195.16[.]41` | 1 | 2026-12-17 00:00 | 2026-12-17 00:00 | 84s | 0 | `T1592` | 🟢 LOW |
| `186.195.16[.]41` | 1 | 2026-12-17 02:15 | 2026-12-17 02:17 | 108s | 0 | `T1592` | 🟢 LOW |
| `190.183.193[.]170` | 1 | 2026-12-17 00:51 | 2026-12-17 00:52 | 12s | 0 | `T1592` | 🟢 LOW |
| `222.30.69[.]15` | 1 | 2026-12-17 02:40 | 2026-12-17 02:42 | 120s | 0 | `T1592` | 🟢 LOW |
| `27.150.188[.]148` | 1 | 2026-12-17 01:11 | 2026-12-17 01:13 | 120s | 0 | `T1592` | 🟢 LOW |
| `35.210.125[.]55` | 1 | 2026-12-17 02:28 | 2026-12-17 02:29 | 3s | 0 | `T1592` | 🟢 LOW |
| `35.210.135[.]54` | 1 | 2026-12-17 02:31 | 2026-12-17 02:31 | 0s | 0 | `T1592` | 🟢 LOW |
| `37.53.85[.]218` | 1 | 2026-12-17 02:46 | 2026-12-17 02:46 | 0s | 0 | `T1592` | 🟢 LOW |
| `45.79.115[.]134` | 1 | 2026-12-17 01:42 | 2026-12-17 01:42 | 0s | 0 | `T1592` | 🟢 LOW |
| `64.62.197[.]2` | 1 | 2026-12-17 02:36 | 2026-12-17 02:36 | 2s | 0 | `T1592` | 🟢 LOW |
| `64.62.197[.]33` | 1 | 2026-12-17 02:38 | 2026-12-17 02:38 | 4s | 0 | `T1592` | 🟢 LOW |
| `64.89.160[.]135` | 1 | 2026-12-17 02:11 | 2026-12-17 02:11 | 0s | 0 | `T1592` | 🟢 LOW |
| `65.49.1[.]142` | 1 | 2026-12-17 01:34 | 2026-12-17 01:34 | 0s | 0 | `T1592` | 🟢 LOW |
| `66.240.219[.]146` | 1 | 2026-12-17 02:48 | 2026-12-17 02:48 | 0s | 0 | `T1592` | 🟢 LOW |
| `77.239.124[.]146` | 1 | 2026-12-17 02:19 | 2026-12-17 02:19 | 8s | 0 | `T1592` | 🟢 LOW |
| `84.241.15[.]48` | 1 | 2026-12-17 02:36 | 2026-12-17 02:36 | 14s | 0 | `T1592` | 🟢 LOW |
| `93.123.109[.]181` | 1 | 2026-12-17 00:18 | 2026-12-17 00:18 | 6s | 0 | `T1592` | 🟢 LOW |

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
| `104.244.79[.]113` | US | BuyVM | **100** ⚠️ | 50 |
| `101.227.82[.]227` | CN | CHINANET SHANGHAI PROVINCE NETWORK | **100** ⚠️ | 0 |
| `45.79.115[.]134` | US | Linode | **100** ⚠️ | 50 |
| `117.216.42[.]243` | IN | Broadband Multiplay Project, O/o DGM BB, NOC BSNL Bangalore | **100** ⚠️ | 0 |
| `186.19.64[.]124` | AR | Telecentro S.A. - Clientes Residenciales | **100** ⚠️ | 1 |
| `138.59.175[.]47` | AR | Mauro Daniel Fortini (2F INFORMATICA) | **100** ⚠️ | 1 |
| `121.146.231[.]73` | KR | Korea Telecom | **100** ⚠️ | 17 |
| `35.210.125[.]55` | BE | Google LLC | **100** ⚠️ | 50 |
| `186.195.16[.]41` | BR | BRASIL TECPAR | AMIGO | AVATO | **100** ⚠️ | 19 |
| `172.236.228[.]197` | US | Linode | **100** ⚠️ | 50 |

---

## 🎯 Top TTPs Observed (MITRE ATT&CK)

| TTP ID | Count |
|---|---|
| [T1592](https://attack.mitre.org/techniques/T1592) | 26 |
| [T1078](https://attack.mitre.org/techniques/T1078) | 12 |
| [T1083](https://attack.mitre.org/techniques/T1083) | 4 |
| [T1105](https://attack.mitre.org/techniques/T1105) | 2 |
| [T1021.004](https://attack.mitre.org/techniques/T1021/004) | 2 |

---

## 🔕 False Positive Summary (14 filtered)

| Reason | Count |
|---|---|
| AbuseIPDB score 0 below threshold 25 | 10 |
| AbuseIPDB score 18 below threshold 25 | 1 |
| AbuseIPDB score 23 below threshold 25 | 1 |
| Mass-scanner pattern: no commands, no downloads, ≤2 login attempts | 2 |

> FP threshold: AbuseIPDB score < 25. Known scanner ISPs auto-filtered.

---

## ⚙️ Pipeline Health

| Tool | Role | Status |
|---|---|---|
| Tool 05  | Network Monitor (port 2222) | ✅ HEALTHY |
| Tool 26  | Incident Timeline Generator | ✅ 53 cases |
| Tool 34  | Credential Extractor        | ✅ 379 attempts |
| Tool 35  | SSH Fingerprint Aggregator  | ✅ 17 fingerprints |
| Tool 36  | Command Clustering          | ✅ 6 clusters |
| Tool 27  | Threat Intel Feeder         | ✅ 47 IPs enriched |
| Tool 29  | False Positive Tracker      | ✅ 14 filtered (26.4%) |
| Tool 30  | Metric Exporter             | ✅ stats.json written |
| Tool 30b | ASN Clustering              | ✅ 34 ASNs |
| Tool 31  | Malware Analyzer            | ✅ 49 files |
| Tool 33  | YARA Classifier             | ✅ 39 classified |
| Tool 28  | SOC Handover Report         | ✅ This report (v2.2) |

> **Report grouping:** 9 priority case(s) shown individually · 30 recon entry/entries in table (0 group(s) consolidating 0 session(s)).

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
_Report time: 2026-12-17T03:54:03Z_
