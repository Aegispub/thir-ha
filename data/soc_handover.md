# 🛡 THIR · SOC Shift Handover Report

| Field | Value |
|---|---|
| **Report Date** | 2026-12-01 |
| **Generated At** | 2026-12-01T00:40:11Z |
| **Shift Time** | 00:40 UTC |
| **Honeypot Status** | ✅ HEALTHY |
| **Source** | Cowrie SSH Honeypot · Oracle Cloud HA · Port 2222 |

---

## 📊 Executive Summary

| Metric | Value |
|---|---|
| Total Sessions Captured | **433** |
| Confirmed Threats | **364** |
| False Positives Filtered | **69** (15.9%) |
| Unique Attacker IPs | **236** |
| Countries of Origin | **55** |
| High Severity Cases | **207** |
| Medium Severity Cases | **0** |
| Low Severity Cases | **226** |
| Malware Samples Analyzed | **9** HIGH · **26** MED · 0 empty upload attempt(s) |

---

## 🔑 Credential Intelligence

| Metric | Value |
|---|---|
| Total Auth Attempts | **4199** |
| Unique Credential Pairs | **3988** |
| Unique Usernames | **124** |
| Unique Passwords | **3915** |
| Successful Auth Pairs | **4046** |

**Top Usernames:**

| Username | Attempts |
|---|---|
| `root` | 3857 |
| `support` | 42 |
| `ubuntu` | 37 |
| `telecomadmin` | 28 |
| `admin` | 21 |

**Top Passwords:**

| Password | Attempts |
|---|---|
| `` | 37 |
| `support` | 33 |
| `123456` | 31 |
| `admintelecom` | 28 |
| `root3245gs5662d34111111111` | 27 |

**Top Credential Pairs:**

| Username | Password | Attempts |
|---|---|---|
| `root` | `` | 37 |
| `support` | `support` | 33 |
| `telecomadmin` | `admintelecom` | 28 |
| `root` | `root3245gs5662d34111111111` | 26 |
| `root` | `root` | 15 |

**⚠️ Successful Auth Pairs (Priority — cross-reference with IR cases):**

| Username | Password | Source IP | Timestamp |
|---|---|---|---|
| `CONNECT www.google.com:443 HTTP/1.1` | `Host: www.google.com:443` | `147.45.77.223` | 2026-11-30T04:55:06 |
| `admin` | `123456!` | `10.0.0.73` | 2026-11-30T04:55:59 |
| `CONNECT www.google.com:443 HTTP/1.1` | `Host: www.google.com:443` | `138.124.124.210` | 2026-11-30T04:56:21 |
| `root` | `Nutanix/4u` | `209.99.190.215` | 2026-11-30T04:57:48 |
| `admin` | `Nutanix/4u` | `209.99.190.215` | 2026-11-30T05:01:03 |
| `root` | `1234569` | `197.248.207.139` | 2026-11-30T05:02:45 |
| `root` | `123muie123` | `202.165.28.182` | 2026-11-30T05:02:51 |
| `root` | `DtPzil97XWIY` | `197.248.207.139` | 2026-11-30T05:03:19 |
| `root` | `root3245gs5662d34111111111` | `197.248.207.139` | 2026-11-30T05:03:21 |
| `root` | `bN6CvTLiFGJD` | `202.165.28.182` | 2026-11-30T05:03:25 |
| `root` | `root3245gs5662d34111111111` | `202.165.28.182` | 2026-11-30T05:03:27 |
| `root` | `pr1dSe3ALHr6` | `197.248.207.139` | 2026-11-30T05:03:57 |
| `root` | `XLkg3OFMttuL` | `202.165.28.182` | 2026-11-30T05:04:03 |
| `root` | `nutanix/4u` | `209.99.190.215` | 2026-11-30T05:04:20 |
| `root` | `password1212` | `82.200.235.132` | 2026-11-30T05:05:07 |
| `root` | `dNslAlH3iKnq` | `82.200.235.132` | 2026-11-30T05:05:11 |
| `root` | `root3245gs5662d34111111111` | `82.200.235.132` | 2026-11-30T05:05:13 |
| `root` | `ZEY6YaWrgDdH` | `82.200.235.132` | 2026-11-30T05:05:19 |
| `ubuntu` | `0123456` | `209.99.190.215` | 2026-11-30T05:07:43 |
| `hossein` | `hossein` | `209.99.190.215` | 2026-11-30T05:11:10 |
_… 4026 more successful pair(s) in credentials.json_

---

## 🖥 SSH Fingerprint Intelligence

| Metric | Value |
|---|---|
| Total Sessions Parsed | **433** |
| Sessions with Fingerprint | **30** |
| Unique HASSH Fingerprints | **30** |

**Client Family Distribution:**

| Client Family | Sessions |
|---|---|
| libssh | 125 |
| Go SSH scanner | 93 |
| OpenSSH | 10 |
| Unknown | 4 |
| Paramiko (Python) | 3 |

**⚠️ Botnet/Scanner KEX Signatures Detected:**

| HASSH | Signature | Sessions | IPs |
|---|---|---|---|
| `f555226df196...` | Mirai/variant | 90 | 46 |
| `03a80b21afa8...` | Modern SSH client | 30 | 14 |
| `16443846184e...` | Generic scanner | 28 | 7 |
| `7d01d047ace6...` | Mirai/variant | 16 | 4 |
| `f1e5e9d24e5e...` | Mirai/variant | 10 | 1 |

**Top Fingerprints:**

| HASSH | Client | Sessions | IPs | Botnet Sig |
|---|---|---|---|---|
| `f555226df196...` | libssh | 90 | 46 | Mirai/variant |
| `03a80b21afa8...` | libssh | 30 | 14 | Modern SSH client |
| `16443846184e...` | Go SSH scanner | 28 | 7 | Generic scanner |
| `7d01d047ace6...` | Go SSH scanner | 16 | 4 | Mirai/variant |
| `f1e5e9d24e5e...` | Go SSH scanner | 10 | 1 | Mirai/variant |
| `eff4c24daffc...` | Go SSH scanner | 10 | 1 | Modern SSH client |
| `2ec37a7cc8da...` | Go SSH scanner | 7 | 2 | Mirai/variant |
| `e54ef3ec27fe...` | Go SSH scanner | 5 | 5 | Generic scanner |

---

## ⚔️ Attack Campaign Intelligence

| Metric | Value |
|---|---|
| Total Command Clusters | **25** |
| Campaign Clusters | **4** |
| Highest Severity | **HIGH** |

**Active Campaigns:**

| Campaign | Severity | Sessions | IPs | TTPs |
|---|---|---|---|---|
| **mdrfckr SSH Key Injection** | 🔴 HIGH | 37 | 36 | `T1021.004, T1078, T1082, T1592` |
| **Mirai/IoT Botnet** | 🔴 HIGH | 5 | 1 | `T1105, T1083, T1140, T1059.004` |
| **Mirai/IoT Botnet** | 🔴 HIGH | 1 | 1 | `T1082, T1592, T1105, T1059.004` |
| **mdrfckr SSH Key Injection** | 🔴 HIGH | 35 | 21 | `T1021.004, T1078, T1070, T1140` |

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
Source IPs: `45.65.233.18`, `172.172.170.199`, `150.241.77.28`, `185.225.41.192`, `122.166.49.42`, `45.119.81.245`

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
linuxshell
```
```
sh
```
```
/bin/busybox BOTNET 2>/dev/null; /usr/bin/busybox BOTNET 2>/dev/null; /sbin/busybox BOTNET 2>/dev/null; /usr/sbin/busybox BOTNET 2>/dev/null; busybox BOTNET 2>/dev/null
```
```
echo "23BP""_ARCH""_BEGIN"; uname -a; uname -m; cat /proc/cpuinfo; echo "23BP""_ARCH""_END"
```
Source IPs: `154.219.116.232`

---

## 🌐 ASN Cluster Intelligence

| Metric | Value |
|---|---|
| Total IPs Analysed | **236** |
| Unique ASNs | **116** |
| High-Risk ASNs | **94** |
| Anon Infrastructure ASNs | **0** |

**Top Attack ASNs:**

| ASN | Provider | IPs | Risk |
|---|---|---|---|
| `AS0` |  | 64 | HIGH |
| `AS396982` | Google LLC | 9 | HIGH |
| `AS8075` | Microsoft Corporation | 7 | HIGH |
| `AS398324` | Censys, Inc. | 6 | HIGH |
| `AS31898` | Oracle Corporation | 5 | HIGH |
| `AS25369` | Hydra Communications Ltd | 5 | HIGH |
| `AS4134` | CHINANET BACKBONE | 4 | HIGH |
| `AS135377` | UCLOUD INFORMATION TECHNOLOGY (HK) LIMITED | 4 | HIGH |

---

---

## 🚨 Priority Cases — Immediate Attention (203)

> Cases with auth success, command execution, or file downloads.
> Each requires individual review. Never grouped.

### 🔴 HIGH · IR-83b447badc2d

| Field | Detail |
|---|---|
| **Source IP** | `138.124.124[.]210` |
| **First Seen** | 2026-11-30 04:56 |
| **Last Seen** | 2026-11-30 04:56 |
| **Session Duration** | 0s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-11-30 04:56:21` | `cowrie.session.connect` |
| `2026-11-30 04:56:21` | `cowrie.login.success` |
| `2026-11-30 04:56:21` | `cowrie.session.params` |
| `2026-11-30 04:56:21` | `cowrie.command.input` |
| `2026-11-30 04:56:22` | `cowrie.log.closed` |
| `2026-11-30 04:56:22` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `138.124.124[.]210` to AbuseIPDB if not already reported
- [ ] Block `138.124.124[.]210` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-a5c3dccc6195

| Field | Detail |
|---|---|
| **Source IP** | `209.99.190[.]215` |
| **First Seen** | 2026-11-30 04:57 |
| **Last Seen** | 2026-11-30 04:57 |
| **Session Duration** | 1s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `/bin/./uname -s -v -n -r -m` |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-11-30 04:57:48` | `cowrie.session.connect` |
| `2026-11-30 04:57:48` | `cowrie.client.version` |
| `2026-11-30 04:57:48` | `cowrie.client.kex` |
| `2026-11-30 04:57:48` | `cowrie.login.success` |
| `2026-11-30 04:57:49` | `cowrie.session.params` |
| `2026-11-30 04:57:49` | `cowrie.command.input` |
| `2026-11-30 04:57:49` | `cowrie.log.closed` |
| `2026-11-30 04:57:49` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `209.99.190[.]215` to AbuseIPDB if not already reported
- [ ] Block `209.99.190[.]215` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-1876038db823

| Field | Detail |
|---|---|
| **Source IP** | `197.248.207[.]139` |
| **First Seen** | 2026-11-30 05:02 |
| **Last Seen** | 2026-11-30 05:03 |
| **Session Duration** | 37s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `cd ~; chattr -ia .ssh; lockr -ia .ssh, cd ~ && rm -rf .ssh && mkdir .ssh && echo "ssh-rsa AAAAB3NzaC1yc2EAAAABJQAAAQEArDp4cun2lhr4KUhBGE7VvAcwdli2a8dbnrTOrbMz1+5O73fcBOx8NVbUT0bUanUV9tJ2/9p7+vD0EpZ3Tz/+0kX34uAx1RV/75GVOmNx+9EuWOnvNoaJe0QXxziIg9eLBHpgLMuakb5+BgTFB+rKJAw9u9FSTDengvS8hX1kNFS4Mjux0hJOK8rvcEmPecjdySYMb66nylAKGwCEE6WEQHmd1mUPgHwGQ0hWCwsQk13yCGPK5w6hYp5zYkFnvlC8hGmd4Ww+u97k6pfTGTUbJk14ujvcD9iUKQTTWYYjIIu5PmUux5bsZ0R4WFwdIe6+i6rBLAsPKgAySVKPRK+oRw== mdrfckr">>.ssh/authorized_keys && chmod -R go= ~/.ssh && cd ~` |
| **Download Attempts** | a8460f446be540410004b1a8db4083773fa46f7fe76fa84219c93daa1669f8f2 |
| **TTPs (MITRE)** | T1021.004 · T1078 · T1105 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-11-30 05:02:44` | `cowrie.session.connect` |
| `2026-11-30 05:02:44` | `cowrie.client.version` |
| `2026-11-30 05:02:44` | `cowrie.client.kex` |
| `2026-11-30 05:02:45` | `cowrie.login.success` |
| `2026-11-30 05:02:46` | `cowrie.session.params` |
| `2026-11-30 05:02:46` | `cowrie.command.input` |
| `2026-11-30 05:02:46` | `cowrie.command.failed` |
| `2026-11-30 05:02:46` | `cowrie.log.closed` |
| `2026-11-30 05:02:47` | `cowrie.session.params` |
| `2026-11-30 05:02:47` | `cowrie.command.input` |
| `2026-11-30 05:02:48` | `cowrie.session.file_download` |
| `2026-11-30 05:02:48` | `cowrie.log.closed` |
| `2026-11-30 05:03:21` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `197.248.207[.]139` to AbuseIPDB if not already reported
- [ ] Block `197.248.207[.]139` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Submit download hash(es) to VirusTotal
- [ ] Run Tool 31 malware analyzer on captured payload(s)
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-864808b17441

| Field | Detail |
|---|---|
| **Source IP** | `202.165.28[.]182` |
| **First Seen** | 2026-11-30 05:02 |
| **Last Seen** | 2026-11-30 05:03 |
| **Session Duration** | 37s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `cd ~; chattr -ia .ssh; lockr -ia .ssh, cd ~ && rm -rf .ssh && mkdir .ssh && echo "ssh-rsa AAAAB3NzaC1yc2EAAAABJQAAAQEArDp4cun2lhr4KUhBGE7VvAcwdli2a8dbnrTOrbMz1+5O73fcBOx8NVbUT0bUanUV9tJ2/9p7+vD0EpZ3Tz/+0kX34uAx1RV/75GVOmNx+9EuWOnvNoaJe0QXxziIg9eLBHpgLMuakb5+BgTFB+rKJAw9u9FSTDengvS8hX1kNFS4Mjux0hJOK8rvcEmPecjdySYMb66nylAKGwCEE6WEQHmd1mUPgHwGQ0hWCwsQk13yCGPK5w6hYp5zYkFnvlC8hGmd4Ww+u97k6pfTGTUbJk14ujvcD9iUKQTTWYYjIIu5PmUux5bsZ0R4WFwdIe6+i6rBLAsPKgAySVKPRK+oRw== mdrfckr">>.ssh/authorized_keys && chmod -R go= ~/.ssh && cd ~` |
| **Download Attempts** | a8460f446be540410004b1a8db4083773fa46f7fe76fa84219c93daa1669f8f2 |
| **TTPs (MITRE)** | T1021.004 · T1078 · T1105 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-11-30 05:02:49` | `cowrie.session.connect` |
| `2026-11-30 05:02:49` | `cowrie.client.version` |
| `2026-11-30 05:02:50` | `cowrie.client.kex` |
| `2026-11-30 05:02:51` | `cowrie.login.success` |
| `2026-11-30 05:02:52` | `cowrie.session.params` |
| `2026-11-30 05:02:52` | `cowrie.command.input` |
| `2026-11-30 05:02:52` | `cowrie.command.failed` |
| `2026-11-30 05:02:52` | `cowrie.log.closed` |
| `2026-11-30 05:02:53` | `cowrie.session.params` |
| `2026-11-30 05:02:53` | `cowrie.command.input` |
| `2026-11-30 05:02:53` | `cowrie.session.file_download` |
| `2026-11-30 05:02:53` | `cowrie.log.closed` |
| `2026-11-30 05:03:27` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `202.165.28[.]182` to AbuseIPDB if not already reported
- [ ] Block `202.165.28[.]182` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Submit download hash(es) to VirusTotal
- [ ] Run Tool 31 malware analyzer on captured payload(s)
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-c095704ed71a

| Field | Detail |
|---|---|
| **Source IP** | `197.248.207[.]139` |
| **First Seen** | 2026-11-30 05:03 |
| **Last Seen** | 2026-11-30 05:03 |
| **Session Duration** | 1s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-11-30 05:03:18` | `cowrie.session.connect` |
| `2026-11-30 05:03:18` | `cowrie.client.version` |
| `2026-11-30 05:03:18` | `cowrie.client.kex` |
| `2026-11-30 05:03:19` | `cowrie.login.success` |
| `2026-11-30 05:03:19` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `197.248.207[.]139` to AbuseIPDB if not already reported
- [ ] Block `197.248.207[.]139` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-8b345718aaa7

| Field | Detail |
|---|---|
| **Source IP** | `202.165.28[.]182` |
| **First Seen** | 2026-11-30 05:03 |
| **Last Seen** | 2026-11-30 05:03 |
| **Session Duration** | 1s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-11-30 05:03:24` | `cowrie.session.connect` |
| `2026-11-30 05:03:24` | `cowrie.client.version` |
| `2026-11-30 05:03:24` | `cowrie.client.kex` |
| `2026-11-30 05:03:25` | `cowrie.login.success` |
| `2026-11-30 05:03:26` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `202.165.28[.]182` to AbuseIPDB if not already reported
- [ ] Block `202.165.28[.]182` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-6453d951068c

| Field | Detail |
|---|---|
| **Source IP** | `82.200.235[.]132` |
| **First Seen** | 2026-11-30 05:05 |
| **Last Seen** | 2026-11-30 05:05 |
| **Session Duration** | 7s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `cd ~; chattr -ia .ssh; lockr -ia .ssh, cd ~ && rm -rf .ssh && mkdir .ssh && echo "ssh-rsa AAAAB3NzaC1yc2EAAAABJQAAAQEArDp4cun2lhr4KUhBGE7VvAcwdli2a8dbnrTOrbMz1+5O73fcBOx8NVbUT0bUanUV9tJ2/9p7+vD0EpZ3Tz/+0kX34uAx1RV/75GVOmNx+9EuWOnvNoaJe0QXxziIg9eLBHpgLMuakb5+BgTFB+rKJAw9u9FSTDengvS8hX1kNFS4Mjux0hJOK8rvcEmPecjdySYMb66nylAKGwCEE6WEQHmd1mUPgHwGQ0hWCwsQk13yCGPK5w6hYp5zYkFnvlC8hGmd4Ww+u97k6pfTGTUbJk14ujvcD9iUKQTTWYYjIIu5PmUux5bsZ0R4WFwdIe6+i6rBLAsPKgAySVKPRK+oRw== mdrfckr">>.ssh/authorized_keys && chmod -R go= ~/.ssh && cd ~` |
| **Download Attempts** | a8460f446be540410004b1a8db4083773fa46f7fe76fa84219c93daa1669f8f2 |
| **TTPs (MITRE)** | T1021.004 · T1078 · T1105 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-11-30 05:05:06` | `cowrie.session.connect` |
| `2026-11-30 05:05:06` | `cowrie.client.version` |
| `2026-11-30 05:05:06` | `cowrie.client.kex` |
| `2026-11-30 05:05:07` | `cowrie.login.success` |
| `2026-11-30 05:05:08` | `cowrie.session.params` |
| `2026-11-30 05:05:08` | `cowrie.command.input` |
| `2026-11-30 05:05:08` | `cowrie.command.failed` |
| `2026-11-30 05:05:08` | `cowrie.log.closed` |
| `2026-11-30 05:05:09` | `cowrie.session.params` |
| `2026-11-30 05:05:09` | `cowrie.command.input` |
| `2026-11-30 05:05:09` | `cowrie.session.file_download` |
| `2026-11-30 05:05:09` | `cowrie.log.closed` |
| `2026-11-30 05:05:13` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `82.200.235[.]132` to AbuseIPDB if not already reported
- [ ] Block `82.200.235[.]132` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Submit download hash(es) to VirusTotal
- [ ] Run Tool 31 malware analyzer on captured payload(s)
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-fae9698ee162

| Field | Detail |
|---|---|
| **Source IP** | `82.200.235[.]132` |
| **First Seen** | 2026-11-30 05:05 |
| **Last Seen** | 2026-11-30 05:05 |
| **Session Duration** | 1s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-11-30 05:05:11` | `cowrie.session.connect` |
| `2026-11-30 05:05:11` | `cowrie.client.version` |
| `2026-11-30 05:05:11` | `cowrie.client.kex` |
| `2026-11-30 05:05:11` | `cowrie.login.success` |
| `2026-11-30 05:05:12` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `82.200.235[.]132` to AbuseIPDB if not already reported
- [ ] Block `82.200.235[.]132` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-c2654dd3b067

| Field | Detail |
|---|---|
| **Source IP** | `176.65.149[.]113` |
| **First Seen** | 2026-11-30 05:12 |
| **Last Seen** | 2026-11-30 05:15 |
| **Session Duration** | 180s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-11-30 05:12:51` | `cowrie.session.connect` |
| `2026-11-30 05:12:52` | `cowrie.login.success` |
| `2026-11-30 05:12:52` | `cowrie.session.params` |
| `2026-11-30 05:15:52` | `cowrie.log.closed` |
| `2026-11-30 05:15:52` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `176.65.149[.]113` to AbuseIPDB if not already reported
- [ ] Block `176.65.149[.]113` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-dc49017afd0f

| Field | Detail |
|---|---|
| **Source IP** | `176.53.159[.]196` |
| **First Seen** | 2026-11-30 05:24 |
| **Last Seen** | 2026-11-30 05:24 |
| **Session Duration** | 0s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TCP Tunnel** | ⚠️ `cowrie.direct-tcpip` — port forwarding / proxy attempt |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-11-30 05:24:13` | `cowrie.session.connect` |
| `2026-11-30 05:24:13` | `cowrie.client.version` |
| `2026-11-30 05:24:13` | `cowrie.client.kex` |
| `2026-11-30 05:24:13` | `cowrie.login.success` |
| `2026-11-30 05:24:14` | `cowrie.direct-tcpip.request` |
| `2026-11-30 05:24:14` | `cowrie.direct-tcpip.data` |
| `2026-11-30 05:24:14` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `176.53.159[.]196` to AbuseIPDB if not already reported
- [ ] Block `176.53.159[.]196` at perimeter firewall / security group
- [ ] Investigate TCP tunnel target — port forwarding via honeypot
- [ ] Confirm tunnel target is not internal infrastructure
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-046fed79e6f6

| Field | Detail |
|---|---|
| **Source IP** | `104.244.79[.]113` |
| **First Seen** | 2026-11-30 05:44 |
| **Last Seen** | 2026-11-30 05:44 |
| **Session Duration** | 1s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-11-30 05:44:30` | `cowrie.session.connect` |
| `2026-11-30 05:44:30` | `cowrie.client.version` |
| `2026-11-30 05:44:30` | `cowrie.client.kex` |
| `2026-11-30 05:44:30` | `cowrie.login.success` |
| `2026-11-30 05:44:31` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `104.244.79[.]113` to AbuseIPDB if not already reported
- [ ] Block `104.244.79[.]113` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-5f423d2f20dc

| Field | Detail |
|---|---|
| **Source IP** | `195.178.110[.]78` |
| **First Seen** | 2026-11-30 05:50 |
| **Last Seen** | 2026-11-30 05:50 |
| **Session Duration** | 1s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-11-30 05:50:29` | `cowrie.session.connect` |
| `2026-11-30 05:50:30` | `cowrie.login.success` |
| `2026-11-30 05:50:30` | `cowrie.session.params` |
| `2026-11-30 05:50:30` | `cowrie.log.closed` |
| `2026-11-30 05:50:30` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `195.178.110[.]78` to AbuseIPDB if not already reported
- [ ] Block `195.178.110[.]78` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-5e069e60ad56

| Field | Detail |
|---|---|
| **Source IP** | `39.97.250[.]212` |
| **First Seen** | 2026-11-30 05:54 |
| **Last Seen** | 2026-11-30 05:54 |
| **Session Duration** | 3s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `echo -e "\x6F\x6B"` |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-11-30 05:54:12` | `cowrie.session.connect` |
| `2026-11-30 05:54:12` | `cowrie.client.version` |
| `2026-11-30 05:54:13` | `cowrie.client.kex` |
| `2026-11-30 05:54:14` | `cowrie.login.success` |
| `2026-11-30 05:54:15` | `cowrie.session.params` |
| `2026-11-30 05:54:15` | `cowrie.command.input` |
| `2026-11-30 05:54:15` | `cowrie.log.closed` |
| `2026-11-30 05:54:15` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `39.97.250[.]212` to AbuseIPDB if not already reported
- [ ] Block `39.97.250[.]212` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-7f5cc9227ad0

| Field | Detail |
|---|---|
| **Source IP** | `39.97.250[.]212` |
| **First Seen** | 2026-11-30 06:00 |
| **Last Seen** | 2026-11-30 06:00 |
| **Session Duration** | 2s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `echo -e "\x6F\x6B"` |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-11-30 06:00:02` | `cowrie.session.connect` |
| `2026-11-30 06:00:02` | `cowrie.client.version` |
| `2026-11-30 06:00:02` | `cowrie.client.kex` |
| `2026-11-30 06:00:03` | `cowrie.login.success` |
| `2026-11-30 06:00:04` | `cowrie.session.params` |
| `2026-11-30 06:00:04` | `cowrie.command.input` |
| `2026-11-30 06:00:04` | `cowrie.log.closed` |
| `2026-11-30 06:00:04` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `39.97.250[.]212` to AbuseIPDB if not already reported
- [ ] Block `39.97.250[.]212` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-c9ff6c3142b7

| Field | Detail |
|---|---|
| **Source IP** | `209.99.190[.]215` |
| **First Seen** | 2026-11-30 06:00 |
| **Last Seen** | 2026-11-30 06:00 |
| **Session Duration** | 1s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `/bin/./uname -s -v -n -r -m` |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-11-30 06:00:09` | `cowrie.session.connect` |
| `2026-11-30 06:00:09` | `cowrie.client.version` |
| `2026-11-30 06:00:09` | `cowrie.client.kex` |
| `2026-11-30 06:00:10` | `cowrie.login.success` |
| `2026-11-30 06:00:11` | `cowrie.session.params` |
| `2026-11-30 06:00:11` | `cowrie.command.input` |
| `2026-11-30 06:00:11` | `cowrie.log.closed` |
| `2026-11-30 06:00:11` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `209.99.190[.]215` to AbuseIPDB if not already reported
- [ ] Block `209.99.190[.]215` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-37a4d3d81fb0

| Field | Detail |
|---|---|
| **Source IP** | `78.128.112[.]74` |
| **First Seen** | 2026-11-30 06:03 |
| **Last Seen** | 2026-11-30 06:03 |
| **Session Duration** | 2s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `echo 'SSH check'` |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-11-30 06:03:51` | `cowrie.session.connect` |
| `2026-11-30 06:03:51` | `cowrie.client.version` |
| `2026-11-30 06:03:52` | `cowrie.client.kex` |
| `2026-11-30 06:03:52` | `cowrie.login.success` |
| `2026-11-30 06:03:53` | `cowrie.session.params` |
| `2026-11-30 06:03:53` | `cowrie.command.input` |
| `2026-11-30 06:03:54` | `cowrie.log.closed` |
| `2026-11-30 06:03:54` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `78.128.112[.]74` to AbuseIPDB if not already reported
- [ ] Block `78.128.112[.]74` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-7457f67d1429

| Field | Detail |
|---|---|
| **Source IP** | `138.226.239[.]233` |
| **First Seen** | 2026-11-30 06:25 |
| **Last Seen** | 2026-11-30 06:25 |
| **Session Duration** | 0s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TCP Tunnel** | ⚠️ `cowrie.direct-tcpip` — port forwarding / proxy attempt |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-11-30 06:25:56` | `cowrie.session.connect` |
| `2026-11-30 06:25:56` | `cowrie.client.version` |
| `2026-11-30 06:25:56` | `cowrie.client.kex` |
| `2026-11-30 06:25:56` | `cowrie.login.success` |
| `2026-11-30 06:25:56` | `cowrie.direct-tcpip.request` |
| `2026-11-30 06:25:56` | `cowrie.direct-tcpip.ja4` |
| `2026-11-30 06:25:56` | `cowrie.direct-tcpip.data` |
| `2026-11-30 06:25:57` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `138.226.239[.]233` to AbuseIPDB if not already reported
- [ ] Block `138.226.239[.]233` at perimeter firewall / security group
- [ ] Investigate TCP tunnel target — port forwarding via honeypot
- [ ] Confirm tunnel target is not internal infrastructure
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-9f2ccfe30ec6

| Field | Detail |
|---|---|
| **Source IP** | `80.94.95[.]118` |
| **First Seen** | 2026-11-30 06:26 |
| **Last Seen** | 2026-11-30 06:26 |
| **Session Duration** | 0s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TCP Tunnel** | ⚠️ `cowrie.direct-tcpip` — port forwarding / proxy attempt |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-11-30 06:26:08` | `cowrie.session.connect` |
| `2026-11-30 06:26:08` | `cowrie.client.version` |
| `2026-11-30 06:26:08` | `cowrie.client.kex` |
| `2026-11-30 06:26:08` | `cowrie.login.success` |
| `2026-11-30 06:26:08` | `cowrie.direct-tcpip.request` |
| `2026-11-30 06:26:08` | `cowrie.direct-tcpip.ja4` |
| `2026-11-30 06:26:08` | `cowrie.direct-tcpip.data` |
| `2026-11-30 06:26:09` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `80.94.95[.]118` to AbuseIPDB if not already reported
- [ ] Block `80.94.95[.]118` at perimeter firewall / security group
- [ ] Investigate TCP tunnel target — port forwarding via honeypot
- [ ] Confirm tunnel target is not internal infrastructure
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-229e7782a707

| Field | Detail |
|---|---|
| **Source IP** | `154.219.116[.]232` |
| **First Seen** | 2026-11-30 06:39 |
| **Last Seen** | 2026-11-30 06:39 |
| **Session Duration** | 17s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `linuxshell, sh, /bin/busybox BOTNET 2>/dev/null; /usr/bin/busybox BOTNET 2>/dev/null; /sbin/busybox BOTNET 2>/dev/null; /usr/sbin/busybox BOTNET 2>/dev/null; busybox BOTNET 2>/dev/null, echo "23BP""_ARCH""_BEGIN"; uname -a; uname -m; cat /proc/cpuinfo; echo "23BP""_ARCH""_END"` |
| **TTPs (MITRE)** | T1059.004 · T1078 · T1083 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-11-30 06:39:34` | `cowrie.session.connect` |
| `2026-11-30 06:39:35` | `cowrie.login.success` |
| `2026-11-30 06:39:35` | `cowrie.session.params` |
| `2026-11-30 06:39:35` | `cowrie.command.input` |
| `2026-11-30 06:39:35` | `cowrie.command.failed` |
| `2026-11-30 06:39:35` | `cowrie.command.input` |
| `2026-11-30 06:39:35` | `cowrie.command.input` |
| `2026-11-30 06:39:35` | `cowrie.command.failed` |
| `2026-11-30 06:39:35` | `cowrie.command.failed` |
| `2026-11-30 06:39:35` | `cowrie.command.failed` |
| `2026-11-30 06:39:36` | `cowrie.command.input` |
| `2026-11-30 06:39:51` | `cowrie.log.closed` |
| `2026-11-30 06:39:51` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `154.219.116[.]232` to AbuseIPDB if not already reported
- [ ] Block `154.219.116[.]232` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-8f2872519111

| Field | Detail |
|---|---|
| **Source IP** | `103.43.191[.]43` |
| **First Seen** | 2026-11-30 06:52 |
| **Last Seen** | 2026-11-30 06:52 |
| **Session Duration** | 37s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `cd ~; chattr -ia .ssh; lockr -ia .ssh, cd ~ && rm -rf .ssh && mkdir .ssh && echo "ssh-rsa AAAAB3NzaC1yc2EAAAABJQAAAQEArDp4cun2lhr4KUhBGE7VvAcwdli2a8dbnrTOrbMz1+5O73fcBOx8NVbUT0bUanUV9tJ2/9p7+vD0EpZ3Tz/+0kX34uAx1RV/75GVOmNx+9EuWOnvNoaJe0QXxziIg9eLBHpgLMuakb5+BgTFB+rKJAw9u9FSTDengvS8hX1kNFS4Mjux0hJOK8rvcEmPecjdySYMb66nylAKGwCEE6WEQHmd1mUPgHwGQ0hWCwsQk13yCGPK5w6hYp5zYkFnvlC8hGmd4Ww+u97k6pfTGTUbJk14ujvcD9iUKQTTWYYjIIu5PmUux5bsZ0R4WFwdIe6+i6rBLAsPKgAySVKPRK+oRw== mdrfckr">>.ssh/authorized_keys && chmod -R go= ~/.ssh && cd ~` |
| **Download Attempts** | a8460f446be540410004b1a8db4083773fa46f7fe76fa84219c93daa1669f8f2 |
| **TTPs (MITRE)** | T1021.004 · T1078 · T1105 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-11-30 06:52:08` | `cowrie.session.connect` |
| `2026-11-30 06:52:08` | `cowrie.client.version` |
| `2026-11-30 06:52:09` | `cowrie.client.kex` |
| `2026-11-30 06:52:10` | `cowrie.login.success` |
| `2026-11-30 06:52:11` | `cowrie.session.params` |
| `2026-11-30 06:52:11` | `cowrie.command.input` |
| `2026-11-30 06:52:11` | `cowrie.command.failed` |
| `2026-11-30 06:52:11` | `cowrie.log.closed` |
| `2026-11-30 06:52:12` | `cowrie.session.params` |
| `2026-11-30 06:52:12` | `cowrie.command.input` |
| `2026-11-30 06:52:12` | `cowrie.session.file_download` |
| `2026-11-30 06:52:12` | `cowrie.log.closed` |
| `2026-11-30 06:52:46` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `103.43.191[.]43` to AbuseIPDB if not already reported
- [ ] Block `103.43.191[.]43` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Submit download hash(es) to VirusTotal
- [ ] Run Tool 31 malware analyzer on captured payload(s)
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-a14591473443

| Field | Detail |
|---|---|
| **Source IP** | `103.43.191[.]43` |
| **First Seen** | 2026-11-30 06:52 |
| **Last Seen** | 2026-11-30 06:52 |
| **Session Duration** | 1s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-11-30 06:52:42` | `cowrie.session.connect` |
| `2026-11-30 06:52:42` | `cowrie.client.version` |
| `2026-11-30 06:52:43` | `cowrie.client.kex` |
| `2026-11-30 06:52:44` | `cowrie.login.success` |
| `2026-11-30 06:52:44` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `103.43.191[.]43` to AbuseIPDB if not already reported
- [ ] Block `103.43.191[.]43` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-deb1361991c8

| Field | Detail |
|---|---|
| **Source IP** | `176.53.159[.]196` |
| **First Seen** | 2026-11-30 07:30 |
| **Last Seen** | 2026-11-30 07:30 |
| **Session Duration** | 2s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TCP Tunnel** | ⚠️ `cowrie.direct-tcpip` — port forwarding / proxy attempt |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-11-30 07:30:41` | `cowrie.session.connect` |
| `2026-11-30 07:30:41` | `cowrie.client.version` |
| `2026-11-30 07:30:41` | `cowrie.client.kex` |
| `2026-11-30 07:30:42` | `cowrie.login.success` |
| `2026-11-30 07:30:42` | `cowrie.direct-tcpip.request` |
| `2026-11-30 07:30:43` | `cowrie.direct-tcpip.data` |
| `2026-11-30 07:30:43` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `176.53.159[.]196` to AbuseIPDB if not already reported
- [ ] Block `176.53.159[.]196` at perimeter firewall / security group
- [ ] Investigate TCP tunnel target — port forwarding via honeypot
- [ ] Confirm tunnel target is not internal infrastructure
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-25788c0bd117

| Field | Detail |
|---|---|
| **Source IP** | `39.97.250[.]212` |
| **First Seen** | 2026-11-30 08:00 |
| **Last Seen** | 2026-11-30 08:00 |
| **Session Duration** | 2s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `echo -e "\x6F\x6B"` |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-11-30 08:00:03` | `cowrie.session.connect` |
| `2026-11-30 08:00:03` | `cowrie.client.version` |
| `2026-11-30 08:00:03` | `cowrie.client.kex` |
| `2026-11-30 08:00:04` | `cowrie.login.success` |
| `2026-11-30 08:00:04` | `cowrie.session.params` |
| `2026-11-30 08:00:04` | `cowrie.command.input` |
| `2026-11-30 08:00:05` | `cowrie.log.closed` |
| `2026-11-30 08:00:05` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `39.97.250[.]212` to AbuseIPDB if not already reported
- [ ] Block `39.97.250[.]212` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-425ec89ab1b0

| Field | Detail |
|---|---|
| **Source IP** | `209.99.190[.]215` |
| **First Seen** | 2026-11-30 08:03 |
| **Last Seen** | 2026-11-30 08:03 |
| **Session Duration** | 1s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `/bin/./uname -s -v -n -r -m` |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-11-30 08:03:17` | `cowrie.session.connect` |
| `2026-11-30 08:03:17` | `cowrie.client.version` |
| `2026-11-30 08:03:17` | `cowrie.client.kex` |
| `2026-11-30 08:03:17` | `cowrie.login.success` |
| `2026-11-30 08:03:18` | `cowrie.session.params` |
| `2026-11-30 08:03:18` | `cowrie.command.input` |
| `2026-11-30 08:03:18` | `cowrie.log.closed` |
| `2026-11-30 08:03:18` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `209.99.190[.]215` to AbuseIPDB if not already reported
- [ ] Block `209.99.190[.]215` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-9d50451c697b

| Field | Detail |
|---|---|
| **Source IP** | `195.178.110[.]78` |
| **First Seen** | 2026-11-30 08:03 |
| **Last Seen** | 2026-11-30 08:03 |
| **Session Duration** | 1s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-11-30 08:03:28` | `cowrie.session.connect` |
| `2026-11-30 08:03:28` | `cowrie.login.success` |
| `2026-11-30 08:03:28` | `cowrie.session.params` |
| `2026-11-30 08:03:29` | `cowrie.log.closed` |
| `2026-11-30 08:03:29` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `195.178.110[.]78` to AbuseIPDB if not already reported
- [ ] Block `195.178.110[.]78` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### Additional priority cases (178) — compact view

| Case | Severity | Source IP | First Seen | Auth | Cmds | DL | TTPs |
|---|---|---|---|---|---|---|---|
| IR-ff988edf40d4 | HIGH | `77.90.185[.]29` | 2026-11-30 08:27 | Y | 0 | 0 | `T1078 · T1592` |
| IR-d1a6061098a4 | HIGH | `160.119.66[.]206` | 2026-11-30 08:31 | Y | 6 | 0 | `T1059.004 · T1078 · T1105` |
| IR-6bed6d094377 | HIGH | `114.34.106[.]146` | 2026-11-30 08:55 | Y | 2 | 1 | `T1021.004 · T1078 · T1105` |
| IR-0710a13e137a | HIGH | `114.34.106[.]146` | 2026-11-30 08:55 | Y | 0 | 0 | `T1078 · T1592` |
| IR-b8e53961335b | HIGH | `176.53.159[.]196` | 2026-11-30 09:00 | Y | 0 | 0 | `T1078 · T1592` |
| IR-fa364c4dc9fe | HIGH | `172.203.134[.]70` | 2026-11-30 09:14 | Y | 2 | 1 | `T1021.004 · T1078 · T1105` |
| IR-4fe28fea5d3e | HIGH | `172.203.134[.]70` | 2026-11-30 09:14 | Y | 0 | 0 | `T1078 · T1592` |
| IR-bfeb59aae98c | HIGH | `85.198.19[.]239` | 2026-11-30 09:21 | Y | 2 | 1 | `T1021.004 · T1078 · T1105` |
| IR-c1b1c964d707 | HIGH | `85.198.19[.]239` | 2026-11-30 09:21 | Y | 0 | 0 | `T1078 · T1592` |
| IR-04738cbf8e5b | HIGH | `37.120.213[.]13` | 2026-11-30 09:22 | Y | 10 | 0 | `T1003.008 · T1059.004 · T1078` |
| IR-c83691fba1ac | HIGH | `185.28.61[.]19` | 2026-11-30 09:27 | Y | 2 | 1 | `T1021.004 · T1078 · T1105` |
| IR-eaa9ebc42001 | HIGH | `185.28.61[.]19` | 2026-11-30 09:28 | Y | 0 | 0 | `T1078 · T1592` |
| IR-623dfc133cf2 | HIGH | `176.53.159[.]196` | 2026-11-30 10:00 | Y | 0 | 0 | `T1078 · T1592` |
| IR-e469d952cc43 | HIGH | `209.99.190[.]215` | 2026-11-30 10:02 | Y | 1 | 0 | `T1078 · T1592` |
| IR-70dff2ddffe0 | HIGH | `195.178.110[.]78` | 2026-11-30 10:04 | Y | 0 | 0 | `T1078` |
| IR-ec25379c74d8 | HIGH | `78.142.230[.]207` | 2026-11-30 10:04 | Y | 2 | 1 | `T1021.004 · T1078 · T1105` |
| IR-ae0a5f43da77 | HIGH | `78.142.230[.]207` | 2026-11-30 10:05 | Y | 0 | 0 | `T1078 · T1592` |
| IR-312997af0f92 | HIGH | `78.44.192[.]210` | 2026-11-30 10:10 | Y | 2 | 1 | `T1021.004 · T1078 · T1105` |
| IR-718d12c3c35e | HIGH | `78.44.192[.]210` | 2026-11-30 10:11 | Y | 0 | 0 | `T1078 · T1592` |
| IR-54baaf141141 | HIGH | `81.192.46[.]45` | 2026-11-30 10:14 | Y | 2 | 1 | `T1021.004 · T1078 · T1105` |
| IR-dab8488052ea | HIGH | `81.192.46[.]45` | 2026-11-30 10:14 | Y | 0 | 0 | `T1078 · T1592` |
| IR-463f41790a93 | HIGH | `220.118.173[.]234` | 2026-11-30 10:15 | Y | 2 | 1 | `T1021.004 · T1078 · T1105` |
| IR-e3c926f03fe2 | HIGH | `220.118.173[.]234` | 2026-11-30 10:16 | Y | 0 | 0 | `T1078 · T1592` |
| IR-a568cd6406a8 | HIGH | `122.160.221[.]219` | 2026-11-30 10:16 | Y | 2 | 1 | `T1021.004 · T1078 · T1105` |
| IR-24eb0be41f1a | HIGH | `122.160.221[.]219` | 2026-11-30 10:16 | Y | 0 | 0 | `T1078 · T1592` |
| IR-b882e43094e3 | HIGH | `78.128.112[.]74` | 2026-11-30 10:20 | Y | 1 | 0 | `T1078 · T1592` |
| IR-1a59ec312ef3 | HIGH | `77.90.185[.]29` | 2026-11-30 10:29 | Y | 0 | 0 | `T1078 · T1592` |
| IR-49d2dd4a1f62 | HIGH | `138.226.239[.]234` | 2026-11-30 10:30 | Y | 0 | 0 | `T1078 · T1592` |
| IR-56b85ad47b24 | HIGH | `172.236.228[.]198` | 2026-11-30 10:57 | Y | 3 | 0 | `T1078` |
| IR-97056fa4f458 | HIGH | `102.88.137[.]80` | 2026-11-30 11:08 | Y | 2 | 1 | `T1021.004 · T1078 · T1105` |
| IR-f5db8bc9b8ba | HIGH | `102.88.137[.]80` | 2026-11-30 11:08 | Y | 0 | 0 | `T1078 · T1592` |
| IR-976a6a5a94e6 | HIGH | `23.95.201[.]156` | 2026-11-30 11:11 | Y | 1 | 0 | `T1078 · T1592` |
| IR-025b6ada49b8 | HIGH | `160.119.66[.]206` | 2026-11-30 11:16 | Y | 6 | 0 | `T1059.004 · T1078 · T1105` |
| IR-0a14e781827b | HIGH | `209.99.190[.]215` | 2026-11-30 12:04 | Y | 1 | 0 | `T1078 · T1592` |
| IR-ba6a0431ec6c | HIGH | `176.53.159[.]196` | 2026-11-30 12:09 | Y | 0 | 0 | `T1078 · T1592` |
| IR-cb5297309cd2 | HIGH | `77.90.185[.]29` | 2026-11-30 12:31 | Y | 0 | 0 | `T1078 · T1592` |
| IR-26cc5bd02672 | HIGH | `138.226.239[.]233` | 2026-11-30 12:31 | Y | 0 | 0 | `T1078 · T1592` |
| IR-38f58b4eb874 | HIGH | `170.231.237[.]214` | 2026-11-30 13:29 | Y | 4 | 0 | `T1078` |
| IR-9566d90f841f | HIGH | `170.231.236[.]98` | 2026-11-30 13:29 | Y | 2 | 0 | `T1078` |
| IR-998bab5f49c7 | HIGH | `3.139.191[.]225` | 2026-11-30 13:30 | Y | 4 | 0 | `T1078` |
| IR-fd472a4b24b3 | HIGH | `13.62.143[.]68` | 2026-11-30 13:30 | Y | 2 | 0 | `T1078` |
| IR-6594c204efeb | HIGH | `176.65.149[.]113` | 2026-11-30 13:48 | Y | 0 | 0 | `T1078` |
| IR-390e11b7ebb6 | HIGH | `209.99.190[.]215` | 2026-11-30 14:01 | Y | 1 | 0 | `T1078 · T1592` |
| IR-9e3850506050 | HIGH | `200.196.50[.]91` | 2026-11-30 14:27 | Y | 8 | 1 | `T1021.004 · T1078 · T1083` |
| IR-6991d1a412f9 | HIGH | `200.196.50[.]91` | 2026-11-30 14:27 | Y | 0 | 0 | `T1078 · T1592` |
| IR-2bfa9e8b0442 | HIGH | `77.90.185[.]29` | 2026-11-30 14:33 | Y | 0 | 0 | `T1078 · T1592` |
| IR-a4db35f37b7f | HIGH | `138.226.239[.]234` | 2026-11-30 14:33 | Y | 0 | 0 | `T1078 · T1592` |
| IR-3920ad7c2cf4 | HIGH | `78.128.112[.]74` | 2026-11-30 14:34 | Y | 1 | 0 | `T1078 · T1592` |
| IR-e6e36d5d81aa | HIGH | `176.53.159[.]196` | 2026-11-30 14:41 | Y | 0 | 0 | `T1078 · T1592` |
| IR-0204a222dd9b | HIGH | `138.124.124[.]212` | 2026-11-30 14:43 | Y | 4 | 0 | `T1078` |
| IR-17d00882c873 | HIGH | `92.118.39[.]63` | 2026-11-30 14:47 | Y | 0 | 0 | `T1078 · T1592` |
| IR-58bfc5d5a339 | HIGH | `50.6.207[.]146` | 2026-11-30 14:53 | Y | 8 | 1 | `T1021.004 · T1078 · T1083` |
| IR-d0dbf5049b99 | HIGH | `50.6.207[.]146` | 2026-11-30 14:53 | Y | 0 | 0 | `T1078 · T1592` |
| IR-dc3b3cb023d3 | HIGH | `179.62.216[.]38` | 2026-11-30 14:53 | Y | 8 | 1 | `T1021.004 · T1078 · T1083` |
| IR-99d0e7013e09 | HIGH | `179.62.216[.]38` | 2026-11-30 14:53 | Y | 0 | 0 | `T1078 · T1592` |
| IR-f7b3cc0d3448 | HIGH | `138.124.116[.]194` | 2026-11-30 14:55 | Y | 4 | 0 | `T1078` |
| IR-a4dcf1076c6c | HIGH | `138.124.124[.]210` | 2026-11-30 14:57 | Y | 4 | 0 | `T1078` |
| IR-adbd0b60bf87 | HIGH | `41.215.133[.]245` | 2026-11-30 15:00 | Y | 8 | 1 | `T1021.004 · T1078 · T1083` |
| IR-eb7c08b0a304 | HIGH | `41.215.133[.]245` | 2026-11-30 15:00 | Y | 0 | 0 | `T1078 · T1592` |
| IR-5a1bb4e43948 | HIGH | `4.221.162[.]168` | 2026-11-30 15:00 | Y | 8 | 1 | `T1021.004 · T1078 · T1083` |
| IR-5fc6cb7e181d | HIGH | `4.221.162[.]168` | 2026-11-30 15:00 | Y | 0 | 0 | `T1078 · T1592` |
| IR-cf4f6e5c5739 | HIGH | `158.178.141[.]16` | 2026-11-30 15:00 | Y | 2 | 1 | `T1021.004 · T1078 · T1105` |
| IR-d4f78ac02a38 | HIGH | `158.178.141[.]16` | 2026-11-30 15:00 | Y | 0 | 0 | `T1078 · T1592` |
| IR-a2e85afd36ab | HIGH | `85.198.19[.]241` | 2026-11-30 15:01 | Y | 8 | 1 | `T1021.004 · T1078 · T1083` |
| IR-10886cb7415f | HIGH | `85.198.19[.]241` | 2026-11-30 15:01 | Y | 0 | 0 | `T1078 · T1592` |
| IR-58b09d08caa4 | HIGH | `45.65.233[.]18` | 2026-11-30 15:01 | Y | 8 | 1 | `T1021.004 · T1078 · T1083` |
| IR-235101fd91a7 | HIGH | `45.65.233[.]18` | 2026-11-30 15:01 | Y | 0 | 0 | `T1078 · T1592` |
| IR-ab4c2acb3697 | HIGH | `172.172.170[.]199` | 2026-11-30 15:01 | Y | 8 | 1 | `T1021.004 · T1078 · T1083` |
| IR-6b54f5e1fb3c | HIGH | `172.172.170[.]199` | 2026-11-30 15:01 | Y | 0 | 0 | `T1078 · T1592` |
| IR-eee86d0d0e81 | HIGH | `203.156.216[.]10` | 2026-11-30 15:05 | Y | 1 | 0 | `T1078 · T1592` |
| IR-28a9164d91c6 | HIGH | `190.60.55[.]86` | 2026-11-30 15:08 | Y | 8 | 1 | `T1021.004 · T1078 · T1083` |
| IR-cd60b467c7a0 | HIGH | `190.60.55[.]86` | 2026-11-30 15:08 | Y | 0 | 0 | `T1078 · T1592` |
| IR-7a1d915ab5a3 | HIGH | `138.124.124[.]212` | 2026-11-30 15:10 | Y | 0 | 0 | `T1078` |
| IR-02321d3b797b | HIGH | `103.71.176[.]31` | 2026-11-30 15:12 | Y | 8 | 1 | `T1021.004 · T1078 · T1083` |
| IR-f1725c295cdc | HIGH | `103.71.176[.]31` | 2026-11-30 15:12 | Y | 0 | 0 | `T1078 · T1592` |
| IR-63a9802dde72 | HIGH | `138.124.116[.]194` | 2026-11-30 15:21 | Y | 0 | 0 | `T1078` |
| IR-714a0db7db06 | HIGH | `193.47.62[.]147` | 2026-11-30 15:22 | Y | 1 | 0 | `T1078 · T1592` |
| IR-696956146c3f | HIGH | `118.179.102[.]248` | 2026-11-30 15:24 | Y | 8 | 1 | `T1021.004 · T1078 · T1083` |
| IR-92499d13aa32 | HIGH | `118.179.102[.]248` | 2026-11-30 15:24 | Y | 0 | 0 | `T1078 · T1592` |
| IR-4036b3474b63 | HIGH | `123.21.9[.]48` | 2026-11-30 15:27 | Y | 8 | 1 | `T1021.004 · T1078 · T1083` |
| IR-df00fff3e194 | HIGH | `123.21.9[.]48` | 2026-11-30 15:27 | Y | 0 | 0 | `T1078 · T1592` |
| IR-fc421374d86c | HIGH | `50.6.200[.]164` | 2026-11-30 15:28 | Y | 8 | 1 | `T1021.004 · T1078 · T1083` |
| IR-ebfbaf8ae76a | HIGH | `50.6.200[.]164` | 2026-11-30 15:28 | Y | 0 | 0 | `T1078 · T1592` |
| IR-88bf5dc31507 | HIGH | `112.86.163[.]43` | 2026-11-30 15:30 | Y | 8 | 1 | `T1021.004 · T1078 · T1083` |
| IR-4c951febe1d1 | HIGH | `112.86.163[.]43` | 2026-11-30 15:30 | Y | 0 | 0 | `T1078 · T1592` |
| IR-905cb87f0b75 | HIGH | `195.178.110[.]78` | 2026-11-30 15:47 | Y | 0 | 0 | `T1078 · T1592` |
| IR-18111742f216 | HIGH | `195.178.110[.]78` | 2026-11-30 15:47 | Y | 1 | 0 | `T1078 · T1592` |
| IR-593a72af6b38 | HIGH | `165.154.193[.]219` | 2026-11-30 16:02 | Y | 8 | 1 | `T1021.004 · T1078 · T1083` |
| IR-63e3114f6794 | HIGH | `165.154.193[.]219` | 2026-11-30 16:03 | Y | 0 | 0 | `T1078 · T1592` |
| IR-3cc669779103 | HIGH | `193.47.62[.]147` | 2026-11-30 16:03 | Y | 1 | 0 | `T1078 · T1592` |
| IR-5bcd8ac0d3fb | HIGH | `92.118.39[.]75` | 2026-11-30 16:03 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-879b0cb27c36 | HIGH | `150.241.77[.]28` | 2026-11-30 16:03 | Y | 8 | 1 | `T1021.004 · T1078 · T1083` |
| IR-9530ff5f72e6 | HIGH | `150.241.77[.]28` | 2026-11-30 16:03 | Y | 0 | 0 | `T1078 · T1592` |
| IR-e47313ed7bb3 | HIGH | `118.193.45[.]134` | 2026-11-30 16:05 | Y | 2 | 1 | `T1021.004 · T1078 · T1105` |
| IR-941c45c0a216 | HIGH | `118.193.45[.]134` | 2026-11-30 16:05 | Y | 0 | 0 | `T1078 · T1592` |
| IR-4490c3c7b587 | HIGH | `92.118.39[.]75` | 2026-11-30 16:08 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-e0cf3d99a401 | HIGH | `176.53.159[.]196` | 2026-11-30 16:16 | Y | 0 | 0 | `T1078 · T1592` |
| IR-98c3981727ee | HIGH | `92.118.39[.]75` | 2026-11-30 16:30 | Y | 42 | 0 | `T1059.004 · T1078 · T1592` |
| IR-edfd03d6bb3c | HIGH | `152.32.229[.]251` | 2026-11-30 16:31 | Y | 8 | 1 | `T1021.004 · T1078 · T1083` |
| IR-0ecff4ec0261 | HIGH | `152.32.229[.]251` | 2026-11-30 16:31 | Y | 0 | 0 | `T1078 · T1592` |
_… 78 more priority case(s) in ir_cases.json_

---

## 📡 Reconnaissance Activity — Grouped by Source IP

> Repeated connect/close sessions with no auth success, commands, or downloads.
> Grouped within a 120-minute window per IP to reduce noise.

| IP | Sessions | First Seen | Last Seen | Duration | Login Attempts | TTPs | Severity |
|---|---|---|---|---|---|---|---|
| `139.19.117[.]129` | **4** | 2026-11-30 05:23 | 2026-11-30 10:20 | 0m | 8 | `T1110.001 · T1592` | 🟢 LOW |
| `139.19.117[.]129` | **3** | 2026-11-30 12:21 | 2026-11-30 16:19 | 0m | 6 | `T1110.001 · T1592` | 🟢 LOW |
| `139.19.117[.]129` | **3** | 2026-11-30 19:13 | 2026-11-30 22:10 | 0m | 6 | `T1110.001 · T1592` | 🟢 LOW |
| `188.166.223[.]22` | **3** | 2026-11-30 04:57 | 2026-11-30 08:06 | 2m | 0 | `T1592` | 🟢 LOW |
| `188.166.223[.]22` | **3** | 2026-11-30 10:14 | 2026-11-30 14:05 | 2m | 0 | `T1592` | 🟢 LOW |
| `195.178.110[.]78` | **3** | 2026-11-30 15:46 | 2026-11-30 18:33 | 0m | 3 | `T1110.001 · T1592` | 🟢 LOW |
| `176.32.193[.]16` | **2** | 2026-11-30 10:44 | 2026-11-30 12:21 | 0m | 0 | `T1592` | 🟢 LOW |
| `188.166.223[.]22` | **2** | 2026-11-30 16:30 | 2026-11-30 18:02 | 1m | 0 | `T1592` | 🟢 LOW |
| `188.166.223[.]22` | **2** | 2026-11-30 20:30 | 2026-11-30 22:05 | 1m | 0 | `T1592` | 🟢 LOW |
| `193.47.62[.]147` | **2** | 2026-11-30 15:40 | 2026-11-30 16:01 | 0m | 2 | `T1110.001 · T1592` | 🟢 LOW |
| `209.99.190[.]215` | **2** | 2026-11-30 11:42 | 2026-11-30 12:21 | 0m | 2 | `T1110.001 · T1592` | 🟢 LOW |
| `31.184.195[.]248` | **2** | 2026-11-30 10:43 | 2026-11-30 12:21 | 0m | 0 | `T1592` | 🟢 LOW |
| `45.148.10[.]183` | **2** | 2026-11-30 05:06 | 2026-11-30 06:36 | 0m | 0 | `T1592` | 🟢 LOW |
| `45.148.10[.]61` | **2** | 2026-11-30 14:05 | 2026-11-30 16:00 | 0m | 0 | `T1592` | 🟢 LOW |
| `92.118.39[.]75` | **2** | 2026-11-30 15:59 | 2026-11-30 16:06 | 0m | 0 | `T1592` | 🟢 LOW |
| `103.203.57[.]11` | 1 | 2026-11-30 21:53 | 2026-11-30 21:53 | 0s | 0 | `T1592` | 🟢 LOW |
| `109.186.33[.]125` | 1 | 2026-11-30 10:37 | 2026-11-30 10:37 | 0s | 0 | `T1592` | 🟢 LOW |
| `109.86.231[.]26` | 1 | 2026-11-30 06:41 | 2026-11-30 06:41 | 13s | 0 | `T1592` | 🟢 LOW |
| `110.166.87[.]119` | 1 | 2026-11-30 14:26 | 2026-11-30 14:26 | 2s | 0 | `T1592` | 🟢 LOW |
| `111.173.158[.]252` | 1 | 2026-11-30 05:09 | 2026-11-30 05:09 | 13s | 0 | `T1592` | 🟢 LOW |
| `115.191.45[.]206` | 1 | 2026-11-30 10:12 | 2026-11-30 10:14 | 120s | 0 | `T1592` | 🟢 LOW |
| `119.236.65[.]187` | 1 | 2026-11-30 10:20 | 2026-11-30 10:21 | 28s | 0 | `T1592` | 🟢 LOW |
| `122.96.50[.]137` | 1 | 2026-11-30 06:06 | 2026-11-30 06:06 | 0s | 0 | `T1592` | 🟢 LOW |
| `123.187.57[.]238` | 1 | 2026-11-30 18:41 | 2026-11-30 18:41 | 0s | 0 | `T1592` | 🟢 LOW |
| `124.174.7[.]42` | 1 | 2026-11-30 18:48 | 2026-11-30 18:50 | 120s | 0 | `T1592` | 🟢 LOW |
| `13.62.142[.]172` | 1 | 2026-11-30 13:30 | 2026-11-30 13:30 | 2s | 0 | `T1592` | 🟢 LOW |
| `13.62.143[.]68` | 1 | 2026-11-30 13:30 | 2026-11-30 13:30 | 2s | 0 | `T1592` | 🟢 LOW |
| `137.184.5[.]188` | 1 | 2026-11-30 05:01 | 2026-11-30 05:03 | 102s | 0 | `T1592` | 🟢 LOW |
| `137.184.5[.]188` | 1 | 2026-11-30 07:08 | 2026-11-30 07:09 | 45s | 0 | `T1592` | 🟢 LOW |
| `137.184.5[.]188` | 1 | 2026-11-30 14:24 | 2026-11-30 14:24 | 44s | 0 | `T1592` | 🟢 LOW |
| `137.184.5[.]188` | 1 | 2026-11-30 19:02 | 2026-11-30 19:03 | 37s | 0 | `T1592` | 🟢 LOW |
| `14.103.118[.]150` | 1 | 2026-11-30 06:15 | 2026-11-30 06:17 | 120s | 0 | `T1592` | 🟢 LOW |
| `14.57.186[.]60` | 1 | 2026-11-30 18:28 | 2026-11-30 18:29 | 27s | 0 | `T1592` | 🟢 LOW |
| `142.93.57[.]185` | 1 | 2026-11-30 06:00 | 2026-11-30 06:00 | 0s | 0 | `T1592` | 🟢 LOW |
| `148.153.56[.]174` | 1 | 2026-11-30 14:14 | 2026-11-30 14:14 | 15s | 0 | `T1592` | 🟢 LOW |
| `153.124.165[.]161` | 1 | 2026-11-30 14:30 | 2026-11-30 14:30 | 0s | 0 | `T1592` | 🟢 LOW |
| `156.225.1[.]96` | 1 | 2026-11-30 17:46 | 2026-11-30 17:46 | 9s | 0 | `T1592` | 🟢 LOW |
| `163.172.255[.]239` | 1 | 2026-11-30 09:50 | 2026-11-30 09:50 | 0s | 0 | `T1592` | 🟢 LOW |
| `165.154.162[.]4` | 1 | 2026-11-30 19:00 | 2026-11-30 19:00 | 5s | 0 | `T1592` | 🟢 LOW |
| `165.154.29[.]157` | 1 | 2026-11-30 19:18 | 2026-11-30 19:18 | 5s | 0 | `T1592` | 🟢 LOW |
| `166.62.41[.]96` | 1 | 2026-11-30 13:04 | 2026-11-30 13:05 | 40s | 0 | `T1592` | 🟢 LOW |
| `166.62.41[.]96` | 1 | 2026-11-30 21:37 | 2026-11-30 21:38 | 63s | 0 | `T1592` | 🟢 LOW |
| `167.99.93[.]212` | 1 | 2026-11-30 16:14 | 2026-11-30 16:14 | 0s | 0 | `T1592` | 🟢 LOW |
| `168.181.217[.]105` | 1 | 2026-11-30 21:55 | 2026-11-30 21:55 | 0s | 0 | `T1592` | 🟢 LOW |
| `170.231.236[.]98` | 1 | 2026-11-30 13:29 | 2026-11-30 13:29 | 18s | 0 | `T1592` | 🟢 LOW |
| `170.231.236[.]98` | 1 | 2026-11-30 19:03 | 2026-11-30 19:03 | 7s | 0 | `T1592` | 🟢 LOW |
| `170.244.91[.]9` | 1 | 2026-11-30 12:21 | 2026-11-30 12:21 | 0s | 0 | `T1592` | 🟢 LOW |
| `171.243.48[.]229` | 1 | 2026-11-30 22:40 | 2026-11-30 22:40 | 0s | 0 | `T1592` | 🟢 LOW |
| `172.236.228[.]198` | 1 | 2026-11-30 10:57 | 2026-11-30 10:57 | 0s | 0 | `T1592` | 🟢 LOW |
| `172.236.228[.]227` | 1 | 2026-11-30 07:08 | 2026-11-30 07:08 | 0s | 0 | `T1592` | 🟢 LOW |
| `175.203.243[.]177` | 1 | 2026-11-30 06:11 | 2026-11-30 06:11 | 31s | 0 | `T1592` | 🟢 LOW |
| `177.75.235[.]46` | 1 | 2026-11-30 16:06 | 2026-11-30 16:06 | 0s | 0 | `T1592` | 🟢 LOW |
| `18.218.118[.]203` | 1 | 2026-11-30 05:10 | 2026-11-30 05:10 | 0s | 0 | `T1592` | 🟢 LOW |
| `183.247.202[.]167` | 1 | 2026-11-30 19:36 | 2026-11-30 19:36 | 0s | 0 | `T1592` | 🟢 LOW |
| `185.191.236[.]38` | 1 | 2026-11-30 13:29 | 2026-11-30 13:29 | 2s | 0 | `T1592` | 🟢 LOW |
| `185.226.197[.]27` | 1 | 2026-11-30 17:24 | 2026-11-30 17:24 | 8s | 0 | `T1592` | 🟢 LOW |
| `185.28.61[.]19` | 1 | 2026-11-30 09:28 | 2026-11-30 09:28 | 0s | 0 | `T1592` | 🟢 LOW |
| `186.158.183[.]66` | 1 | 2026-11-30 16:40 | 2026-11-30 16:40 | 1s | 0 | `T1592` | 🟢 LOW |
| `190.6.254[.]93` | 1 | 2026-11-30 13:44 | 2026-11-30 13:44 | 0s | 0 | `T1592` | 🟢 LOW |
| `194.164.107[.]6` | 1 | 2026-11-30 09:17 | 2026-11-30 09:17 | 0s | 0 | `T1592` | 🟢 LOW |
| `194.44.104[.]234` | 1 | 2026-11-30 10:55 | 2026-11-30 10:55 | 0s | 0 | `T1592` | 🟢 LOW |
| `195.178.110[.]78` | 1 | 2026-11-30 05:50 | 2026-11-30 05:50 | 1s | 1 | `T1110.001` | 🟢 LOW |
| `195.178.110[.]78` | 1 | 2026-11-30 08:03 | 2026-11-30 08:03 | 1s | 1 | `T1110.001` | 🟢 LOW |
| `195.178.110[.]78` | 1 | 2026-11-30 10:04 | 2026-11-30 10:04 | 1s | 1 | `T1110.001` | 🟢 LOW |
| `20.40.233[.]159` | 1 | 2026-11-30 18:29 | 2026-11-30 18:29 | 0s | 0 | `T1592` | 🟢 LOW |
| `20.84.74[.]102` | 1 | 2026-11-30 09:18 | 2026-11-30 09:18 | 9s | 0 | `T1592` | 🟢 LOW |
| `203.156.216[.]10` | 1 | 2026-11-30 15:05 | 2026-11-30 15:05 | 0s | 0 | `T1592` | 🟢 LOW |
| `209.99.190[.]215` | 1 | 2026-11-30 09:16 | 2026-11-30 09:17 | 1s | 1 | `T1110.001 · T1592` | 🟢 LOW |
| `216.226.78[.]110` | 1 | 2026-11-30 13:29 | 2026-11-30 13:29 | 0s | 0 | `T1592` | 🟢 LOW |
| `216.226.78[.]123` | 1 | 2026-11-30 13:29 | 2026-11-30 13:29 | 0s | 0 | `T1592` | 🟢 LOW |
| `221.160.31[.]251` | 1 | 2026-11-30 13:28 | 2026-11-30 13:28 | 11s | 0 | `T1592` | 🟢 LOW |
| `221.166.164[.]167` | 1 | 2026-11-30 09:06 | 2026-11-30 09:06 | 28s | 0 | `T1592` | 🟢 LOW |
| `221.166.164[.]167` | 1 | 2026-11-30 11:13 | 2026-11-30 11:14 | 26s | 0 | `T1592` | 🟢 LOW |
| `222.127.77[.]227` | 1 | 2026-11-30 11:15 | 2026-11-30 11:15 | 12s | 0 | `T1592` | 🟢 LOW |
| `223.83.183[.]254` | 1 | 2026-11-30 16:23 | 2026-11-30 16:25 | 120s | 0 | `T1592` | 🟢 LOW |
| `23.95.201[.]156` | 1 | 2026-11-30 11:11 | 2026-11-30 11:11 | 0s | 0 | `T1592` | 🟢 LOW |
| `27.156.154[.]3` | 1 | 2026-11-30 18:00 | 2026-11-30 18:00 | 26s | 0 | `T1592` | 🟢 LOW |
| `27.45.242[.]220` | 1 | 2026-11-30 06:30 | 2026-11-30 06:30 | 12s | 0 | `T1592` | 🟢 LOW |
| `31.220.0[.]26` | 1 | 2026-11-30 22:30 | 2026-11-30 22:30 | 10s | 0 | `T1592` | 🟢 LOW |
| `31.42.47[.]201` | 1 | 2026-11-30 07:21 | 2026-11-30 07:21 | 13s | 0 | `T1592` | 🟢 LOW |
| `35.202.9[.]133` | 1 | 2026-11-30 10:11 | 2026-11-30 10:12 | 40s | 0 | `T1592` | 🟢 LOW |
| `39.105.212[.]205` | 1 | 2026-11-30 11:37 | 2026-11-30 11:39 | 120s | 0 | `T1592` | 🟢 LOW |
| `40.124.123[.]191` | 1 | 2026-11-30 15:34 | 2026-11-30 15:35 | 10s | 0 | `T1592` | 🟢 LOW |
| `40.124.178[.]137` | 1 | 2026-11-30 13:23 | 2026-11-30 13:23 | 10s | 0 | `T1592` | 🟢 LOW |
| `42.51.41[.]137` | 1 | 2026-11-30 15:01 | 2026-11-30 15:01 | 12s | 0 | `T1592` | 🟢 LOW |
| `43.103.47[.]152` | 1 | 2026-11-30 22:08 | 2026-11-30 22:08 | 0s | 0 | `T1592` | 🟢 LOW |
| `43.166.242[.]149` | 1 | 2026-11-30 19:01 | 2026-11-30 19:02 | 29s | 0 | `T1592` | 🟢 LOW |
| `45.148.10[.]183` | 1 | 2026-11-30 08:43 | 2026-11-30 08:43 | 0s | 0 | `T1592` | 🟢 LOW |
| `45.148.10[.]183` | 1 | 2026-11-30 12:06 | 2026-11-30 12:06 | 0s | 0 | `T1592` | 🟢 LOW |
| `45.148.10[.]61` | 1 | 2026-11-30 19:33 | 2026-11-30 19:33 | 0s | 0 | `T1592` | 🟢 LOW |
| `45.63.4[.]69` | 1 | 2026-11-30 06:34 | 2026-11-30 06:34 | 0s | 0 | `T1592` | 🟢 LOW |
| `46.150.66[.]236` | 1 | 2026-11-30 17:00 | 2026-11-30 17:00 | 13s | 0 | `T1592` | 🟢 LOW |
| `49.142.208[.]11` | 1 | 2026-11-30 06:42 | 2026-11-30 06:42 | 30s | 0 | `T1592` | 🟢 LOW |
| `5.165.59[.]70` | 1 | 2026-11-30 05:49 | 2026-11-30 05:49 | 0s | 0 | `T1592` | 🟢 LOW |
| `5.77.141[.]69` | 1 | 2026-11-30 18:55 | 2026-11-30 18:55 | 0s | 0 | `T1592` | 🟢 LOW |
| `51.24.186[.]244` | 1 | 2026-11-30 13:30 | 2026-11-30 13:30 | 18s | 0 | `T1592` | 🟢 LOW |
| `59.12.111[.]239` | 1 | 2026-11-30 21:53 | 2026-11-30 21:53 | 13s | 0 | `T1592` | 🟢 LOW |
| `62.60.130[.]148` | 1 | 2026-11-30 10:10 | 2026-11-30 10:10 | 0s | 0 | `T1592` | 🟢 LOW |
| `62.60.130[.]219` | 1 | 2026-11-30 19:13 | 2026-11-30 19:13 | 0s | 0 | `T1592` | 🟢 LOW |
| `64.227.8[.]76` | 1 | 2026-11-30 22:48 | 2026-11-30 22:48 | 0s | 0 | `T1592` | 🟢 LOW |
| `64.62.197[.]137` | 1 | 2026-11-30 05:25 | 2026-11-30 05:25 | 2s | 0 | `T1592` | 🟢 LOW |
| `66.132.159[.]156` | 1 | 2026-11-30 16:31 | 2026-11-30 16:31 | 7s | 0 | `T1592` | 🟢 LOW |
| `66.132.186[.]163` | 1 | 2026-11-30 16:31 | 2026-11-30 16:31 | 3s | 0 | `T1592` | 🟢 LOW |
| `66.132.195[.]124` | 1 | 2026-11-30 22:32 | 2026-11-30 22:32 | 14s | 0 | `T1592` | 🟢 LOW |
| `66.132.195[.]59` | 1 | 2026-11-30 06:31 | 2026-11-30 06:31 | 1s | 0 | `T1592` | 🟢 LOW |
| `66.132.195[.]84` | 1 | 2026-11-30 22:33 | 2026-11-30 22:33 | 15s | 0 | `T1592` | 🟢 LOW |
| `66.132.224[.]230` | 1 | 2026-11-30 17:28 | 2026-11-30 17:29 | 14s | 0 | `T1592` | 🟢 LOW |
| `66.132.224[.]239` | 1 | 2026-11-30 22:32 | 2026-11-30 22:33 | 15s | 0 | `T1592` | 🟢 LOW |
| `66.240.236[.]116` | 1 | 2026-11-30 08:22 | 2026-11-30 08:23 | 10s | 0 | `T1592` | 🟢 LOW |
| `71.6.199[.]87` | 1 | 2026-11-30 18:01 | 2026-11-30 18:01 | 10s | 0 | `T1592` | 🟢 LOW |
| `71.6.232[.]29` | 1 | 2026-11-30 07:30 | 2026-11-30 07:30 | 8s | 0 | `T1592` | 🟢 LOW |
| `71.6.232[.]29` | 1 | 2026-11-30 18:45 | 2026-11-30 18:45 | 7s | 0 | `T1592` | 🟢 LOW |
| `73.179.246[.]4` | 1 | 2026-11-30 07:27 | 2026-11-30 07:27 | 0s | 0 | `T1592` | 🟢 LOW |
| `77.239.124[.]130` | 1 | 2026-11-30 08:06 | 2026-11-30 08:06 | 0s | 0 | `T1592` | 🟢 LOW |
| `77.239.124[.]130` | 1 | 2026-11-30 20:16 | 2026-11-30 20:16 | 0s | 0 | `T1592` | 🟢 LOW |
| `77.239.124[.]192` | 1 | 2026-11-30 09:40 | 2026-11-30 09:41 | 29s | 0 | `T1592` | 🟢 LOW |
| `77.67.26[.]63` | 1 | 2026-11-30 21:39 | 2026-11-30 21:39 | 0s | 0 | `T1592` | 🟢 LOW |
| `77.67.26[.]98` | 1 | 2026-11-30 19:44 | 2026-11-30 19:44 | 0s | 0 | `T1592` | 🟢 LOW |
| `77.90.185[.]14` | 1 | 2026-11-30 18:48 | 2026-11-30 18:48 | 0s | 0 | `T1592` | 🟢 LOW |
| `78.128.112[.]74` | 1 | 2026-11-30 06:03 | 2026-11-30 06:03 | 6s | 0 | `T1592` | 🟢 LOW |
| `78.128.112[.]74` | 1 | 2026-11-30 10:20 | 2026-11-30 10:20 | 6s | 0 | `T1592` | 🟢 LOW |
| `78.128.112[.]74` | 1 | 2026-11-30 14:34 | 2026-11-30 14:34 | 6s | 0 | `T1592` | 🟢 LOW |
| `78.128.112[.]74` | 1 | 2026-11-30 18:49 | 2026-11-30 18:50 | 9s | 0 | `T1592` | 🟢 LOW |
| `78.142.230[.]207` | 1 | 2026-11-30 10:05 | 2026-11-30 10:05 | 0s | 0 | `T1592` | 🟢 LOW |
| `79.80.122[.]49` | 1 | 2026-11-30 07:38 | 2026-11-30 07:38 | 0s | 0 | `T1592` | 🟢 LOW |
| `8.137.55[.]67` | 1 | 2026-11-30 21:08 | 2026-11-30 21:10 | 120s | 0 | `T1592` | 🟢 LOW |
| `80.82.77[.]33` | 1 | 2026-11-30 06:05 | 2026-11-30 06:05 | 0s | 0 | `T1592` | 🟢 LOW |
| `80.94.92[.]55` | 1 | 2026-11-30 07:22 | 2026-11-30 07:22 | 0s | 0 | `T1592` | 🟢 LOW |
| `82.200.235[.]132` | 1 | 2026-11-30 05:05 | 2026-11-30 05:05 | 1s | 0 | `T1592` | 🟢 LOW |
| `84.41.83[.]66` | 1 | 2026-11-30 09:20 | 2026-11-30 09:20 | 0s | 0 | `T1592` | 🟢 LOW |
| `85.217.149[.]0` | 1 | 2026-11-30 22:29 | 2026-11-30 22:29 | 0s | 0 | `T1592` | 🟢 LOW |
| `86.38.187[.]93` | 1 | 2026-11-30 21:39 | 2026-11-30 21:39 | 0s | 0 | `T1592` | 🟢 LOW |
| `87.236.176[.]120` | 1 | 2026-11-30 12:47 | 2026-11-30 12:47 | 0s | 0 | `T1592` | 🟢 LOW |
| `88.246.198[.]147` | 1 | 2026-11-30 21:33 | 2026-11-30 21:33 | 0s | 0 | `T1592` | 🟢 LOW |
| `9.234.9[.]151` | 1 | 2026-11-30 05:15 | 2026-11-30 05:15 | 9s | 0 | `T1592` | 🟢 LOW |
| `92.118.39[.]63` | 1 | 2026-11-30 14:26 | 2026-11-30 14:26 | 0s | 0 | `T1592` | 🟢 LOW |
| `93.170.161[.]120` | 1 | 2026-11-30 18:20 | 2026-11-30 18:20 | 0s | 0 | `T1592` | 🟢 LOW |
| `93.174.95[.]106` | 1 | 2026-11-30 10:01 | 2026-11-30 10:01 | 0s | 0 | `T1592` | 🟢 LOW |
| `94.26.68[.]175` | 1 | 2026-11-30 20:20 | 2026-11-30 20:20 | 0s | 0 | `T1592` | 🟢 LOW |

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
| `92.118.39[.]63` | RO | DMZHOST | **100** ⚠️ | 50 |
| `180.94.179[.]239` | MO | CTM | **100** ⚠️ | 6 |
| `5.77.141[.]69` | AM | Ucom CJSC | **100** ⚠️ | 5 |
| `195.178.110[.]78` | NL | TECHOFF SRV LIMITED | **100** ⚠️ | 50 |
| `109.86.231[.]26` | UA | CONTENT DELIVERY NETWORK LTD | **100** ⚠️ | 7 |
| `172.172.170[.]199` | US | Microsoft Limited | **100** ⚠️ | 50 |
| `111.173.158[.]252` | CN | CHINANET HUBEI PROVINCE NETWORK | **100** ⚠️ | 7 |
| `45.63.4[.]69` | US | Vultr Holdings, LLC | **100** ⚠️ | 50 |
| `84.41.83[.]66` | SI | Zavod kabelske televizije - NHM Sevnica | **100** ⚠️ | 0 |
| `3.139.191[.]225` | US | Amazon Technologies Inc. | **100** ⚠️ | 3 |

---

## 🎯 Top TTPs Observed (MITRE ATT&CK)

| TTP ID | Count |
|---|---|
| [T1592](https://attack.mitre.org/techniques/T1592) | 238 |
| [T1078](https://attack.mitre.org/techniques/T1078) | 207 |
| [T1105](https://attack.mitre.org/techniques/T1105) | 61 |
| [T1021.004](https://attack.mitre.org/techniques/T1021/004) | 58 |
| [T1083](https://attack.mitre.org/techniques/T1083) | 41 |

---

## 🔕 False Positive Summary (69 filtered)

| Reason | Count |
|---|---|
| AbuseIPDB score 0 below threshold 25 | 15 |
| AbuseIPDB score 10 below threshold 25 | 1 |
| AbuseIPDB score 15 below threshold 25 | 1 |
| AbuseIPDB score 16 below threshold 25 | 1 |
| AbuseIPDB score 17 below threshold 25 | 1 |
| AbuseIPDB score 19 below threshold 25 | 5 |
| AbuseIPDB score 2 below threshold 25 | 2 |
| AbuseIPDB score 20 below threshold 25 | 1 |
| AbuseIPDB score 24 below threshold 25 | 6 |
| AbuseIPDB score 4 below threshold 25 | 1 |
| AbuseIPDB score 5 below threshold 25 | 1 |
| Mass-scanner pattern: no commands, no downloads, ≤2 login attempts | 34 |

> FP threshold: AbuseIPDB score < 25. Known scanner ISPs auto-filtered.

---

## ⚙️ Pipeline Health

| Tool | Role | Status |
|---|---|---|
| Tool 05  | Network Monitor (port 2222) | ✅ HEALTHY |
| Tool 26  | Incident Timeline Generator | ✅ 433 cases |
| Tool 34  | Credential Extractor        | ✅ 4199 attempts |
| Tool 35  | SSH Fingerprint Aggregator  | ✅ 30 fingerprints |
| Tool 36  | Command Clustering          | ✅ 25 clusters |
| Tool 27  | Threat Intel Feeder         | ✅ 236 IPs enriched |
| Tool 29  | False Positive Tracker      | ✅ 69 filtered (15.9%) |
| Tool 30  | Metric Exporter             | ✅ stats.json written |
| Tool 30b | ASN Clustering              | ✅ 116 ASNs |
| Tool 31  | Malware Analyzer            | ✅ 49 files |
| Tool 33  | YARA Classifier             | ✅ 39 classified |
| Tool 28  | SOC Handover Report         | ✅ This report (v2.2) |

> **Report grouping:** 203 priority case(s) shown individually · 139 recon entry/entries in table (15 group(s) consolidating 37 session(s)).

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
_Report time: 2026-12-01T00:40:11Z_
