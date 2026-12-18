# 🛡 THIR · SOC Shift Handover Report

| Field | Value |
|---|---|
| **Report Date** | 2026-12-18 |
| **Generated At** | 2026-12-18T17:07:26Z |
| **Shift Time** | 17:07 UTC |
| **Honeypot Status** | ✅ HEALTHY |
| **Source** | Cowrie SSH Honeypot · Oracle Cloud HA · Port 2222 |

---

## 📊 Executive Summary

| Metric | Value |
|---|---|
| Total Sessions Captured | **240** |
| Confirmed Threats | **186** |
| False Positives Filtered | **54** (22.5%) |
| Unique Attacker IPs | **173** |
| Countries of Origin | **45** |
| High Severity Cases | **104** |
| Medium Severity Cases | **0** |
| Low Severity Cases | **136** |
| Malware Samples Analyzed | **9** HIGH · **26** MED · 0 empty upload attempt(s) |

---

## 🔑 Credential Intelligence

| Metric | Value |
|---|---|
| Total Auth Attempts | **718** |
| Unique Credential Pairs | **615** |
| Unique Usernames | **473** |
| Unique Passwords | **521** |
| Successful Auth Pairs | **642** |

**Top Usernames:**

| Username | Attempts |
|---|---|
| `root` | 91 |
| `support` | 36 |
| `admin` | 19 |
| `pi` | 15 |
| `test` | 14 |

**Top Passwords:**

| Password | Attempts |
|---|---|
| `support` | 36 |
| `test` | 15 |
| `admin` | 13 |
| `abcd1234` | 8 |
| `Admin@1234` | 8 |

**Top Credential Pairs:**

| Username | Password | Attempts |
|---|---|---|
| `support` | `support` | 36 |
| `test` | `test` | 14 |
| `admin` | `admin` | 11 |
| `pi` | `abcd1234` | 8 |
| `admin` | `Admin@1234` | 8 |

**⚠️ Successful Auth Pairs (Priority — cross-reference with IR cases):**

| Username | Password | Source IP | Timestamp |
|---|---|---|---|
| `root` | `QWEasdQWE` | `103.172.28.62` | 2026-12-18T03:30:31 |
| `root` | `clPgZUshpanK` | `103.172.28.62` | 2026-12-18T03:30:32 |
| `root` | `qwe@1234` | `60.54.77.201` | 2026-12-18T03:33:51 |
| `admin` | `admin` | `35.210.204.204` | 2026-12-18T03:55:13 |
| `root` | `123@@@` | `144.22.238.238` | 2026-12-18T03:56:49 |
| `root` | `LeitboGi0ro` | `144.22.238.238` | 2026-12-18T03:56:49 |
| `root` | `smo@@kkklss` | `144.22.238.238` | 2026-12-18T03:56:56 |
| `root` | `admin` | `189.23.52.71` | 2026-12-18T04:06:45 |
| `GET / HTTP/1.1` | `Host: 129.80.119.236:2323` | `147.185.132.140` | 2026-12-18T04:12:47 |
| `admin` | `admin` | `138.226.239.234` | 2026-12-18T04:13:37 |
| `test` | `test` | `10.0.0.73` | 2026-12-18T04:14:47 |
| `test` | `test` | `138.226.239.234` | 2026-12-18T04:15:05 |
| `admin` | `admin` | `10.0.0.73` | 2026-12-18T04:25:18 |
| `root` | `abcde` | `10.0.0.73` | 2026-12-18T04:37:25 |
| `pi` | `starfish` | `121.167.171.219` | 2026-12-18T04:41:40 |
| `root` | `12345` | `144.6.23.192` | 2026-12-18T05:02:39 |
| `root` | `xc3511` | `45.198.224.192` | 2026-12-18T05:04:47 |
| `admin` | `admin` | `35.210.200.154` | 2026-12-18T05:05:34 |
| `GET / HTTP/1.1` | `Host: 192.0.2.1` | `5.226.140.27` | 2026-12-18T05:18:21 |
| `support` | `support` | `103.214.74.138` | 2026-12-18T05:18:36 |
_… 622 more successful pair(s) in credentials.json_

---

## 🖥 SSH Fingerprint Intelligence

| Metric | Value |
|---|---|
| Total Sessions Parsed | **240** |
| Sessions with Fingerprint | **30** |
| Unique HASSH Fingerprints | **30** |

**Client Family Distribution:**

| Client Family | Sessions |
|---|---|
| Go SSH scanner | 40 |
| OpenSSH | 32 |
| libssh | 15 |
| Unknown | 10 |
| AsyncSSH (Python) | 2 |

**⚠️ Botnet/Scanner KEX Signatures Detected:**

| HASSH | Signature | Sessions | IPs |
|---|---|---|---|
| `f02b0c462905...` | libssh-based | 29 | 29 |
| `7d01d047ace6...` | Mirai/variant | 15 | 4 |
| `eff4c24daffc...` | Modern SSH client | 7 | 1 |
| `f555226df196...` | Mirai/variant | 6 | 4 |
| `dd9bcf093c35...` | Mirai/variant | 4 | 4 |

**Top Fingerprints:**

| HASSH | Client | Sessions | IPs | Botnet Sig |
|---|---|---|---|---|
| `f02b0c462905...` | OpenSSH | 29 | 29 | libssh-based |
| `7d01d047ace6...` | Go SSH scanner | 15 | 4 | Mirai/variant |
| `eff4c24daffc...` | Go SSH scanner | 7 | 1 | Modern SSH client |
| `f555226df196...` | libssh | 6 | 4 | Mirai/variant |
| `dd9bcf093c35...` | Unknown | 4 | 4 | Mirai/variant |
| `e54ef3ec27fe...` | Go SSH scanner | 4 | 4 | Generic scanner |
| `95420f9d932d...` | Unknown | 3 | 3 | — |
| `98f63c4d9c87...` | Go SSH scanner | 3 | 3 | Generic scanner |

---

## ⚔️ Attack Campaign Intelligence

| Metric | Value |
|---|---|
| Total Command Clusters | **21** |
| Campaign Clusters | **4** |
| Highest Severity | **HIGH** |

**Active Campaigns:**

| Campaign | Severity | Sessions | IPs | TTPs |
|---|---|---|---|---|
| **mdrfckr SSH Key Injection** | 🔴 HIGH | 2 | 2 | `T1021.004, T1078, T1082, T1592` |
| **Mirai/IoT Botnet** | 🔴 HIGH | 1 | 1 | `T1105, T1082, T1140, T1547` |
| **mdrfckr SSH Key Injection** | 🔴 HIGH | 1 | 1 | `T1021.004, T1078, T1082, T1592` |
| **mdrfckr SSH Key Injection** | 🔴 HIGH | 2 | 2 | `T1021.004, T1078, T1070, T1140` |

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
Source IPs: `4.193.104.104`, `60.54.77.201`

**🔴 HIGH · Mirai/IoT Botnet**

> Mirai-family IoT botnet. Executes busybox payloads for DDoS bot recruitment.

Representative commands:
```
mkdir -p /var/.c/.s 2>/dev/null; cat > /var/.c/.s/.u
```
```
mkdir -p /var/.c/.s 2>/dev/null; dd of=/var/.c/.s/.u bs=4096 2>/dev/null
```
```
mkdir -p /var/.c/.s 2>/dev/null; busybox cat > /var/.c/.s/.u
```
```
mkdir -p /var/.c/.s 2>/dev/null; busybox dd of=/var/.c/.s/.u 2>/dev/null
```
```
scp -t '/var/.c/.s/.u'
```
Source IPs: `195.226.92.4`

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
Source IPs: `183.251.230.98`

---

## 🌐 ASN Cluster Intelligence

| Metric | Value |
|---|---|
| Total IPs Analysed | **173** |
| Unique ASNs | **90** |
| High-Risk ASNs | **67** |
| Anon Infrastructure ASNs | **0** |

**Top Attack ASNs:**

| ASN | Provider | IPs | Risk |
|---|---|---|---|
| `AS0` |  | 35 | HIGH |
| `AS213412` | ONYPHE SAS | 9 | LOW |
| `AS396982` | Google LLC | 8 | LOW |
| `AS8075` | Microsoft Corporation | 6 | HIGH |
| `AS15169` | Google LLC | 6 | HIGH |
| `AS398324` | Censys, Inc. | 4 | HIGH |
| `AS14061` | DigitalOcean, LLC | 4 | HIGH |
| `AS25369` | Hydra Communications Ltd | 4 | LOW |

---

---

## 🚨 Priority Cases — Immediate Attention (96)

> Cases with auth success, command execution, or file downloads.
> Each requires individual review. Never grouped.

### 🔴 HIGH · IR-ac7f17f929ed

| Field | Detail |
|---|---|
| **Source IP** | `103.172.28[.]62` |
| **First Seen** | 2026-12-18 03:30 |
| **Last Seen** | 2026-12-18 03:30 |
| **Session Duration** | 3s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-18 03:30:29` | `cowrie.session.connect` |
| `2026-12-18 03:30:29` | `cowrie.client.version` |
| `2026-12-18 03:30:29` | `cowrie.client.kex` |
| `2026-12-18 03:30:31` | `cowrie.login.success` |
| `2026-12-18 03:30:33` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `103.172.28[.]62` to AbuseIPDB if not already reported
- [ ] Block `103.172.28[.]62` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-83d05ce2be0f

| Field | Detail |
|---|---|
| **Source IP** | `60.54.77[.]201` |
| **First Seen** | 2026-12-18 03:33 |
| **Last Seen** | 2026-12-18 03:34 |
| **Session Duration** | 23s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `cd ~; chattr -ia .ssh; lockr -ia .ssh, cd ~ && rm -rf .ssh && mkdir .ssh && echo "ssh-rsa AAAAB3NzaC1yc2EAAAABJQAAAQEArDp4cun2lhr4KUhBGE7VvAcwdli2a8dbnrTOrbMz1+5O73fcBOx8NVbUT0bUanUV9tJ2/9p7+vD0EpZ3Tz/+0kX34uAx1RV/75GVOmNx+9EuWOnvNoaJe0QXxziIg9eLBHpgLMuakb5+BgTFB+rKJAw9u9FSTDengvS8hX1kNFS4Mjux0hJOK8rvcEmPecjdySYMb66nylAKGwCEE6WEQHmd1mUPgHwGQ0hWCwsQk13yCGPK5w6hYp5zYkFnvlC8hGmd4Ww+u97k6pfTGTUbJk14ujvcD9iUKQTTWYYjIIu5PmUux5bsZ0R4WFwdIe6+i6rBLAsPKgAySVKPRK+oRw== mdrfckr">>.ssh/authorized_keys && chmod -R go= ~/.ssh && cd ~, echo __SSHB_0__; cat /proc/loadavg; ec=$?; echo; echo __SSHE_0_${ec}__; echo __SSHB_1__; uptime; ec=$?; echo; echo __SSHE_1_${ec}__; echo __SSHB_2__; cat /proc/uptime; ec=$?; echo; echo __SSHE_2_${ec}__; echo __SSHB_3__; uname -a; ec=$?; echo; echo __SSHE_3_${ec}__; echo __SSHB_4__; uname -r; ec=$?; echo; echo __SSHE_4_${ec}__; echo __SSHB_5__; cat /proc/version; ec=$?; echo; echo __SSHE_5_${ec}__; echo __SSHB_6__; cat /proc/sys/kernel/osrelease; ec=$?; echo; echo __SSHE_6_${ec}__; echo __SSHB_7__; hostname, cat /proc/loadavg, uptime` |
| **Download Attempts** | a8460f446be540410004b1a8db4083773fa46f7fe76fa84219c93daa1669f8f2 |
| **TTPs (MITRE)** | T1021.004 · T1078 · T1083 · T1105 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-18 03:33:50` | `cowrie.session.connect` |
| `2026-12-18 03:33:50` | `cowrie.client.version` |
| `2026-12-18 03:33:50` | `cowrie.client.kex` |
| `2026-12-18 03:33:51` | `cowrie.login.success` |
| `2026-12-18 03:33:52` | `cowrie.session.params` |
| `2026-12-18 03:33:52` | `cowrie.command.input` |
| `2026-12-18 03:33:52` | `cowrie.command.failed` |
| `2026-12-18 03:33:53` | `cowrie.log.closed` |
| `2026-12-18 03:33:54` | `cowrie.session.params` |
| `2026-12-18 03:33:54` | `cowrie.command.input` |
| `2026-12-18 03:33:54` | `cowrie.session.file_download` |
| `2026-12-18 03:33:54` | `cowrie.log.closed` |
| `2026-12-18 03:33:55` | `cowrie.session.params` |
| `2026-12-18 03:33:55` | `cowrie.command.input` |
| `2026-12-18 03:33:55` | `cowrie.log.closed` |
| … | _43 more event(s) — see ir_cases.json_ |

**Recommended Actions:**
- [ ] Submit `60.54.77[.]201` to AbuseIPDB if not already reported
- [ ] Block `60.54.77[.]201` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Submit download hash(es) to VirusTotal
- [ ] Run Tool 31 malware analyzer on captured payload(s)
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-e3fbbbc23e1b

| Field | Detail |
|---|---|
| **Source IP** | `35.210.204[.]204` |
| **First Seen** | 2026-12-18 03:55 |
| **Last Seen** | 2026-12-18 03:55 |
| **Session Duration** | 2s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-18 03:55:10` | `cowrie.session.connect` |
| `2026-12-18 03:55:10` | `cowrie.client.version` |
| `2026-12-18 03:55:11` | `cowrie.client.kex` |
| `2026-12-18 03:55:13` | `cowrie.login.success` |
| `2026-12-18 03:55:13` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `35.210.204[.]204` to AbuseIPDB if not already reported
- [ ] Block `35.210.204[.]204` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-5132c580a445

| Field | Detail |
|---|---|
| **Source IP** | `144.22.238[.]238` |
| **First Seen** | 2026-12-18 03:56 |
| **Last Seen** | 2026-12-18 03:56 |
| **Session Duration** | 0s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-18 03:56:48` | `cowrie.session.connect` |
| `2026-12-18 03:56:48` | `cowrie.client.version` |
| `2026-12-18 03:56:49` | `cowrie.client.kex` |
| `2026-12-18 03:56:49` | `cowrie.login.success` |
| `2026-12-18 03:56:49` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `144.22.238[.]238` to AbuseIPDB if not already reported
- [ ] Block `144.22.238[.]238` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-8e4d144bf5cf

| Field | Detail |
|---|---|
| **Source IP** | `189.23.52[.]71` |
| **First Seen** | 2026-12-18 04:06 |
| **Last Seen** | 2026-12-18 04:06 |
| **Session Duration** | 12s |
| **Login Attempts** | 2 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `/ip cloud print, ifconfig, uname -a, cat /proc/cpuinfo, ps | grep '[Mm]iner'` |
| **TTPs (MITRE)** | T1057 · T1078 · T1083 · T1110.001 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-18 04:06:43` | `cowrie.session.connect` |
| `2026-12-18 04:06:43` | `cowrie.client.version` |
| `2026-12-18 04:06:43` | `cowrie.client.kex` |
| `2026-12-18 04:06:43` | `cowrie.login.failed` |
| `2026-12-18 04:06:45` | `cowrie.login.success` |
| `2026-12-18 04:06:45` | `cowrie.session.params` |
| `2026-12-18 04:06:45` | `cowrie.command.input` |
| `2026-12-18 04:06:45` | `cowrie.command.failed` |
| `2026-12-18 04:06:46` | `cowrie.log.closed` |
| `2026-12-18 04:06:47` | `cowrie.session.params` |
| `2026-12-18 04:06:47` | `cowrie.command.input` |
| `2026-12-18 04:06:47` | `cowrie.log.closed` |
| `2026-12-18 04:06:48` | `cowrie.session.params` |
| `2026-12-18 04:06:48` | `cowrie.command.input` |
| `2026-12-18 04:06:48` | `cowrie.log.closed` |
| … | _19 more event(s) — see ir_cases.json_ |

**Recommended Actions:**
- [ ] Submit `189.23.52[.]71` to AbuseIPDB if not already reported
- [ ] Block `189.23.52[.]71` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-078a26f4e100

| Field | Detail |
|---|---|
| **Source IP** | `138.226.239[.]234` |
| **First Seen** | 2026-12-18 04:13 |
| **Last Seen** | 2026-12-18 04:13 |
| **Session Duration** | 0s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TCP Tunnel** | ⚠️ `cowrie.direct-tcpip` — port forwarding / proxy attempt |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-18 04:13:36` | `cowrie.session.connect` |
| `2026-12-18 04:13:36` | `cowrie.client.version` |
| `2026-12-18 04:13:37` | `cowrie.client.kex` |
| `2026-12-18 04:13:37` | `cowrie.login.success` |
| `2026-12-18 04:13:37` | `cowrie.direct-tcpip.request` |
| `2026-12-18 04:13:37` | `cowrie.direct-tcpip.ja4` |
| `2026-12-18 04:13:37` | `cowrie.direct-tcpip.data` |
| `2026-12-18 04:13:37` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `138.226.239[.]234` to AbuseIPDB if not already reported
- [ ] Block `138.226.239[.]234` at perimeter firewall / security group
- [ ] Investigate TCP tunnel target — port forwarding via honeypot
- [ ] Confirm tunnel target is not internal infrastructure
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-ea1250be3416

| Field | Detail |
|---|---|
| **Source IP** | `144.6.23[.]192` |
| **First Seen** | 2026-12-18 05:02 |
| **Last Seen** | 2026-12-18 05:02 |
| **Session Duration** | 12s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-18 05:02:39` | `cowrie.session.connect` |
| `2026-12-18 05:02:39` | `cowrie.login.success` |
| `2026-12-18 05:02:40` | `cowrie.session.params` |
| `2026-12-18 05:02:51` | `cowrie.log.closed` |
| `2026-12-18 05:02:51` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `144.6.23[.]192` to AbuseIPDB if not already reported
- [ ] Block `144.6.23[.]192` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-b288c31569d6

| Field | Detail |
|---|---|
| **Source IP** | `45.198.224[.]192` |
| **First Seen** | 2026-12-18 05:04 |
| **Last Seen** | 2026-12-18 05:04 |
| **Session Duration** | 4s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `echo QZ9$((3+4)), (3+4` |
| **TTPs (MITRE)** | T1078 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-18 05:04:47` | `cowrie.session.connect` |
| `2026-12-18 05:04:47` | `cowrie.login.success` |
| `2026-12-18 05:04:47` | `cowrie.session.params` |
| `2026-12-18 05:04:47` | `cowrie.command.input` |
| `2026-12-18 05:04:47` | `cowrie.command.input` |
| `2026-12-18 05:04:51` | `cowrie.log.closed` |
| `2026-12-18 05:04:51` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `45.198.224[.]192` to AbuseIPDB if not already reported
- [ ] Block `45.198.224[.]192` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-b0ff2b9edd83

| Field | Detail |
|---|---|
| **Source IP** | `35.210.200[.]154` |
| **First Seen** | 2026-12-18 05:05 |
| **Last Seen** | 2026-12-18 05:05 |
| **Session Duration** | 3s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-18 05:05:31` | `cowrie.session.connect` |
| `2026-12-18 05:05:31` | `cowrie.client.version` |
| `2026-12-18 05:05:31` | `cowrie.client.kex` |
| `2026-12-18 05:05:34` | `cowrie.login.success` |
| `2026-12-18 05:05:34` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `35.210.200[.]154` to AbuseIPDB if not already reported
- [ ] Block `35.210.200[.]154` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-b4fa2bc11711

| Field | Detail |
|---|---|
| **Source IP** | `103.214.74[.]138` |
| **First Seen** | 2026-12-18 05:18 |
| **Last Seen** | 2026-12-18 05:18 |
| **Session Duration** | 0s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TCP Tunnel** | ⚠️ `cowrie.direct-tcpip` — port forwarding / proxy attempt |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-18 05:18:36` | `cowrie.session.connect` |
| `2026-12-18 05:18:36` | `cowrie.client.version` |
| `2026-12-18 05:18:36` | `cowrie.client.kex` |
| `2026-12-18 05:18:36` | `cowrie.login.success` |
| `2026-12-18 05:18:37` | `cowrie.direct-tcpip.request` |
| `2026-12-18 05:18:37` | `cowrie.direct-tcpip.data` |
| `2026-12-18 05:18:37` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `103.214.74[.]138` to AbuseIPDB if not already reported
- [ ] Block `103.214.74[.]138` at perimeter firewall / security group
- [ ] Investigate TCP tunnel target — port forwarding via honeypot
- [ ] Confirm tunnel target is not internal infrastructure
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-6f5b028fc348

| Field | Detail |
|---|---|
| **Source IP** | `176.98.9[.]22` |
| **First Seen** | 2026-12-18 05:24 |
| **Last Seen** | 2026-12-18 05:24 |
| **Session Duration** | 1s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `enable` |
| **TTPs (MITRE)** | T1078 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-18 05:24:52` | `cowrie.session.connect` |
| `2026-12-18 05:24:52` | `cowrie.login.success` |
| `2026-12-18 05:24:53` | `cowrie.session.params` |
| `2026-12-18 05:24:53` | `cowrie.command.input` |
| `2026-12-18 05:24:53` | `cowrie.command.failed` |
| `2026-12-18 05:24:53` | `cowrie.log.closed` |
| `2026-12-18 05:24:53` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `176.98.9[.]22` to AbuseIPDB if not already reported
- [ ] Block `176.98.9[.]22` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-bd415788686f

| Field | Detail |
|---|---|
| **Source IP** | `35.210.145[.]127` |
| **First Seen** | 2026-12-18 05:28 |
| **Last Seen** | 2026-12-18 05:28 |
| **Session Duration** | 0s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `Accept: application/json, Connection: close` |
| **TTPs (MITRE)** | T1078 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-18 05:28:11` | `cowrie.session.connect` |
| `2026-12-18 05:28:11` | `cowrie.login.success` |
| `2026-12-18 05:28:11` | `cowrie.session.params` |
| `2026-12-18 05:28:11` | `cowrie.command.input` |
| `2026-12-18 05:28:11` | `cowrie.command.failed` |
| `2026-12-18 05:28:11` | `cowrie.command.input` |
| `2026-12-18 05:28:11` | `cowrie.command.failed` |
| `2026-12-18 05:28:11` | `cowrie.command.input` |
| `2026-12-18 05:28:11` | `cowrie.log.closed` |
| `2026-12-18 05:28:11` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `35.210.145[.]127` to AbuseIPDB if not already reported
- [ ] Block `35.210.145[.]127` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-e9e1d49e41b2

| Field | Detail |
|---|---|
| **Source IP** | `35.210.145[.]127` |
| **First Seen** | 2026-12-18 05:28 |
| **Last Seen** | 2026-12-18 05:28 |
| **Session Duration** | 1s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `HL:19` |
| **TTPs (MITRE)** | T1078 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-18 05:28:12` | `cowrie.session.connect` |
| `2026-12-18 05:28:12` | `cowrie.login.success` |
| `2026-12-18 05:28:12` | `cowrie.session.params` |
| `2026-12-18 05:28:12` | `cowrie.command.input` |
| `2026-12-18 05:28:12` | `cowrie.command.failed` |
| `2026-12-18 05:28:12` | `cowrie.command.input` |
| `2026-12-18 05:28:13` | `cowrie.log.closed` |
| `2026-12-18 05:28:13` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `35.210.145[.]127` to AbuseIPDB if not already reported
- [ ] Block `35.210.145[.]127` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-8fdce936a893

| Field | Detail |
|---|---|
| **Source IP** | `35.210.145[.]127` |
| **First Seen** | 2026-12-18 05:28 |
| **Last Seen** | 2026-12-18 05:28 |
| **Session Duration** | 0s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `User-Agent: nerva/1.0, Accept-Encoding: gzip` |
| **TTPs (MITRE)** | T1078 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-18 05:28:12` | `cowrie.session.connect` |
| `2026-12-18 05:28:12` | `cowrie.login.success` |
| `2026-12-18 05:28:13` | `cowrie.session.params` |
| `2026-12-18 05:28:13` | `cowrie.command.input` |
| `2026-12-18 05:28:13` | `cowrie.command.failed` |
| `2026-12-18 05:28:13` | `cowrie.command.input` |
| `2026-12-18 05:28:13` | `cowrie.command.failed` |
| `2026-12-18 05:28:13` | `cowrie.command.input` |
| `2026-12-18 05:28:13` | `cowrie.log.closed` |
| `2026-12-18 05:28:13` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `35.210.145[.]127` to AbuseIPDB if not already reported
- [ ] Block `35.210.145[.]127` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-02e320ac3e97

| Field | Detail |
|---|---|
| **Source IP** | `35.210.145[.]127` |
| **First Seen** | 2026-12-18 05:28 |
| **Last Seen** | 2026-12-18 05:28 |
| **Session Duration** | 5s |
| **Login Attempts** | 2 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-18 05:28:13` | `cowrie.session.connect` |
| `2026-12-18 05:28:13` | `cowrie.login.success` |
| `2026-12-18 05:28:13` | `cowrie.login.success` |
| `2026-12-18 05:28:14` | `cowrie.session.params` |
| `2026-12-18 05:28:18` | `cowrie.log.closed` |
| `2026-12-18 05:28:18` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `35.210.145[.]127` to AbuseIPDB if not already reported
- [ ] Block `35.210.145[.]127` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-b02a4894599b

| Field | Detail |
|---|---|
| **Source IP** | `35.210.145[.]127` |
| **First Seen** | 2026-12-18 05:28 |
| **Last Seen** | 2026-12-18 05:28 |
| **Session Duration** | 0s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `User-Agent: nerva/1.0, Content-Length: 399, Content-Type: text/xml; charset=utf-8, Soapaction: , Accept-Encoding: gzip` |
| **TTPs (MITRE)** | T1078 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-18 05:28:18` | `cowrie.session.connect` |
| `2026-12-18 05:28:18` | `cowrie.login.success` |
| `2026-12-18 05:28:19` | `cowrie.session.params` |
| `2026-12-18 05:28:19` | `cowrie.command.input` |
| `2026-12-18 05:28:19` | `cowrie.command.failed` |
| `2026-12-18 05:28:19` | `cowrie.command.input` |
| `2026-12-18 05:28:19` | `cowrie.command.failed` |
| `2026-12-18 05:28:19` | `cowrie.command.input` |
| `2026-12-18 05:28:19` | `cowrie.command.failed` |
| `2026-12-18 05:28:19` | `cowrie.command.input` |
| `2026-12-18 05:28:19` | `cowrie.command.failed` |
| `2026-12-18 05:28:19` | `cowrie.command.input` |
| `2026-12-18 05:28:19` | `cowrie.command.failed` |
| `2026-12-18 05:28:19` | `cowrie.command.input` |
| `2026-12-18 05:28:19` | `cowrie.command.input` |
| … | _12 more event(s) — see ir_cases.json_ |

**Recommended Actions:**
- [ ] Submit `35.210.145[.]127` to AbuseIPDB if not already reported
- [ ] Block `35.210.145[.]127` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-16d8f547cf67

| Field | Detail |
|---|---|
| **Source IP** | `35.210.145[.]127` |
| **First Seen** | 2026-12-18 05:28 |
| **Last Seen** | 2026-12-18 05:28 |
| **Session Duration** | 0s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `User-Agent: Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/127.0.0[.]0 Safari/537.36` |
| **TTPs (MITRE)** | T1078 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-18 05:28:19` | `cowrie.session.connect` |
| `2026-12-18 05:28:19` | `cowrie.login.success` |
| `2026-12-18 05:28:20` | `cowrie.session.params` |
| `2026-12-18 05:28:20` | `cowrie.command.input` |
| `2026-12-18 05:28:20` | `cowrie.command.input` |
| `2026-12-18 05:28:20` | `cowrie.log.closed` |
| `2026-12-18 05:28:20` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `35.210.145[.]127` to AbuseIPDB if not already reported
- [ ] Block `35.210.145[.]127` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-5b370598112f

| Field | Detail |
|---|---|
| **Source IP** | `4.240.74[.]205` |
| **First Seen** | 2026-12-18 05:41 |
| **Last Seen** | 2026-12-18 05:41 |
| **Session Duration** | 2s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-18 05:41:48` | `cowrie.session.connect` |
| `2026-12-18 05:41:48` | `cowrie.client.version` |
| `2026-12-18 05:41:49` | `cowrie.client.kex` |
| `2026-12-18 05:41:50` | `cowrie.login.success` |
| `2026-12-18 05:41:51` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `4.240.74[.]205` to AbuseIPDB if not already reported
- [ ] Block `4.240.74[.]205` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-a96c706870bd

| Field | Detail |
|---|---|
| **Source IP** | `35.206.169[.]137` |
| **First Seen** | 2026-12-18 05:42 |
| **Last Seen** | 2026-12-18 05:42 |
| **Session Duration** | 0s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `Accept: application/json, Connection: close` |
| **TTPs (MITRE)** | T1078 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-18 05:42:09` | `cowrie.session.connect` |
| `2026-12-18 05:42:09` | `cowrie.login.success` |
| `2026-12-18 05:42:09` | `cowrie.session.params` |
| `2026-12-18 05:42:09` | `cowrie.command.input` |
| `2026-12-18 05:42:09` | `cowrie.command.failed` |
| `2026-12-18 05:42:09` | `cowrie.command.input` |
| `2026-12-18 05:42:09` | `cowrie.command.failed` |
| `2026-12-18 05:42:09` | `cowrie.command.input` |
| `2026-12-18 05:42:09` | `cowrie.log.closed` |
| `2026-12-18 05:42:09` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `35.206.169[.]137` to AbuseIPDB if not already reported
- [ ] Block `35.206.169[.]137` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-299e79cb4b5e

| Field | Detail |
|---|---|
| **Source IP** | `104.248.235[.]31` |
| **First Seen** | 2026-12-18 05:44 |
| **Last Seen** | 2026-12-18 05:44 |
| **Session Duration** | 2s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TTPs (MITRE)** | T1078 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-18 05:44:26` | `cowrie.session.connect` |
| `2026-12-18 05:44:26` | `cowrie.login.success` |
| `2026-12-18 05:44:26` | `cowrie.session.params` |
| `2026-12-18 05:44:28` | `cowrie.log.closed` |
| `2026-12-18 05:44:28` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `104.248.235[.]31` to AbuseIPDB if not already reported
- [ ] Block `104.248.235[.]31` at perimeter firewall / security group
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-552e49c51555

| Field | Detail |
|---|---|
| **Source IP** | `104.248.235[.]31` |
| **First Seen** | 2026-12-18 05:44 |
| **Last Seen** | 2026-12-18 05:44 |
| **Session Duration** | 2s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `From: <sip:nm@nm>;tag=root, To: <sip:nm2@nm2>, Call-ID: 50000, CSeq: 42 OPTIONS, Max-Forwards: 70` |
| **TTPs (MITRE)** | T1078 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-18 05:44:56` | `cowrie.session.connect` |
| `2026-12-18 05:44:56` | `cowrie.login.success` |
| `2026-12-18 05:44:56` | `cowrie.session.params` |
| `2026-12-18 05:44:56` | `cowrie.command.input` |
| `2026-12-18 05:44:56` | `cowrie.command.failed` |
| `2026-12-18 05:44:56` | `cowrie.command.input` |
| `2026-12-18 05:44:56` | `cowrie.command.failed` |
| `2026-12-18 05:44:56` | `cowrie.command.input` |
| `2026-12-18 05:44:56` | `cowrie.command.failed` |
| `2026-12-18 05:44:56` | `cowrie.command.input` |
| `2026-12-18 05:44:56` | `cowrie.command.failed` |
| `2026-12-18 05:44:56` | `cowrie.command.input` |
| `2026-12-18 05:44:56` | `cowrie.command.failed` |
| `2026-12-18 05:44:56` | `cowrie.command.input` |
| `2026-12-18 05:44:56` | `cowrie.command.failed` |
| … | _7 more event(s) — see ir_cases.json_ |

**Recommended Actions:**
- [ ] Submit `104.248.235[.]31` to AbuseIPDB if not already reported
- [ ] Block `104.248.235[.]31` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-acdcc5d5387d

| Field | Detail |
|---|---|
| **Source IP** | `104.248.235[.]31` |
| **First Seen** | 2026-12-18 05:45 |
| **Last Seen** | 2026-12-18 05:45 |
| **Session Duration** | 1s |
| **Login Attempts** | 2 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `   <action>MSMQ:poc</action>,    <to>hxxp://192.168.10[.]100/msmq/private$/queuejumper</to>,    <id>uuid:1@00000000-0000-0000-0000-000000000000</id>,  </path>,  <properties se:mustUnderstand="1">` |
| **TTPs (MITRE)** | T1078 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-18 05:45:10` | `cowrie.session.connect` |
| `2026-12-18 05:45:10` | `cowrie.login.success` |
| `2026-12-18 05:45:10` | `cowrie.login.success` |
| `2026-12-18 05:45:11` | `cowrie.session.params` |
| `2026-12-18 05:45:11` | `cowrie.command.input` |
| `2026-12-18 05:45:11` | `cowrie.command.input` |
| `2026-12-18 05:45:11` | `cowrie.command.input` |
| `2026-12-18 05:45:11` | `cowrie.command.input` |
| `2026-12-18 05:45:11` | `cowrie.command.input` |
| `2026-12-18 05:45:11` | `cowrie.command.input` |
| `2026-12-18 05:45:11` | `cowrie.command.input` |
| `2026-12-18 05:45:11` | `cowrie.command.input` |
| `2026-12-18 05:45:11` | `cowrie.command.input` |
| `2026-12-18 05:45:11` | `cowrie.command.failed` |
| `2026-12-18 05:45:11` | `cowrie.command.input` |
| … | _68 more event(s) — see ir_cases.json_ |

**Recommended Actions:**
- [ ] Submit `104.248.235[.]31` to AbuseIPDB if not already reported
- [ ] Block `104.248.235[.]31` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-4f77476458f7

| Field | Detail |
|---|---|
| **Source IP** | `77.67.26[.]83` |
| **First Seen** | 2026-12-18 05:51 |
| **Last Seen** | 2026-12-18 05:51 |
| **Session Duration** | 0s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `User-Agent: Mozilla/5.0 (compatible; Infrawatch/1.0; +hxxps://infrawat.ch/), Accept: */*, Connection: close` |
| **TTPs (MITRE)** | T1078 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-18 05:51:23` | `cowrie.session.connect` |
| `2026-12-18 05:51:23` | `cowrie.login.success` |
| `2026-12-18 05:51:24` | `cowrie.session.params` |
| `2026-12-18 05:51:24` | `cowrie.command.input` |
| `2026-12-18 05:51:24` | `cowrie.command.input` |
| `2026-12-18 05:51:24` | `cowrie.command.failed` |
| `2026-12-18 05:51:24` | `cowrie.command.input` |
| `2026-12-18 05:51:24` | `cowrie.command.failed` |
| `2026-12-18 05:51:24` | `cowrie.command.input` |
| `2026-12-18 05:51:24` | `cowrie.log.closed` |
| `2026-12-18 05:51:24` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `77.67.26[.]83` to AbuseIPDB if not already reported
- [ ] Block `77.67.26[.]83` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-2e9a739043a7

| Field | Detail |
|---|---|
| **Source IP** | `103.214.74[.]138` |
| **First Seen** | 2026-12-18 06:02 |
| **Last Seen** | 2026-12-18 06:02 |
| **Session Duration** | 0s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **TCP Tunnel** | ⚠️ `cowrie.direct-tcpip` — port forwarding / proxy attempt |
| **TTPs (MITRE)** | T1078 · T1592 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-18 06:02:34` | `cowrie.session.connect` |
| `2026-12-18 06:02:34` | `cowrie.client.version` |
| `2026-12-18 06:02:35` | `cowrie.client.kex` |
| `2026-12-18 06:02:35` | `cowrie.login.success` |
| `2026-12-18 06:02:35` | `cowrie.direct-tcpip.request` |
| `2026-12-18 06:02:35` | `cowrie.direct-tcpip.data` |
| `2026-12-18 06:02:35` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `103.214.74[.]138` to AbuseIPDB if not already reported
- [ ] Block `103.214.74[.]138` at perimeter firewall / security group
- [ ] Investigate TCP tunnel target — port forwarding via honeypot
- [ ] Confirm tunnel target is not internal infrastructure
- [ ] Escalate to Tier 2 if pattern repeats next shift

### 🔴 HIGH · IR-c9624132f70a

| Field | Detail |
|---|---|
| **Source IP** | `35.210.201[.]136` |
| **First Seen** | 2026-12-18 06:03 |
| **Last Seen** | 2026-12-18 06:03 |
| **Session Duration** | 0s |
| **Login Attempts** | 1 |
| **Auth Success** | ✅ Yes — session established |
| **Commands Executed** | `Accept: application/json, Connection: close` |
| **TTPs (MITRE)** | T1078 |

**Attack Timeline:**

| Time (UTC) | Event |
|---|---|
| `2026-12-18 06:03:07` | `cowrie.session.connect` |
| `2026-12-18 06:03:07` | `cowrie.login.success` |
| `2026-12-18 06:03:08` | `cowrie.session.params` |
| `2026-12-18 06:03:08` | `cowrie.command.input` |
| `2026-12-18 06:03:08` | `cowrie.command.failed` |
| `2026-12-18 06:03:08` | `cowrie.command.input` |
| `2026-12-18 06:03:08` | `cowrie.command.failed` |
| `2026-12-18 06:03:08` | `cowrie.command.input` |
| `2026-12-18 06:03:08` | `cowrie.log.closed` |
| `2026-12-18 06:03:08` | `cowrie.session.closed` |

**Recommended Actions:**
- [ ] Submit `35.210.201[.]136` to AbuseIPDB if not already reported
- [ ] Block `35.210.201[.]136` at perimeter firewall / security group
- [ ] Review commands for lateral movement indicators
- [ ] Escalate to Tier 2 if pattern repeats next shift

### Additional priority cases (71) — compact view

| Case | Severity | Source IP | First Seen | Auth | Cmds | DL | TTPs |
|---|---|---|---|---|---|---|---|
| IR-d25a47db0146 | HIGH | `80.94.95[.]118` | 2026-12-18 06:17 | Y | 0 | 0 | `T1078 · T1592` |
| IR-94f0128cde80 | HIGH | `81.231.148[.]227` | 2026-12-18 06:30 | Y | 9 | 0 | `T1057 · T1078 · T1083` |
| IR-847bfea1c393 | HIGH | `195.226.92[.]4` | 2026-12-18 06:43 | Y | 15 | 6 | `T1021.004 · T1053.003 · T1078` |
| IR-203fd6828fcd | HIGH | `209.141.47[.]217` | 2026-12-18 06:44 | Y | 0 | 0 | `T1078 · T1592` |
| IR-462392b67695 | HIGH | `45.198.224[.]192` | 2026-12-18 07:17 | Y | 2 | 0 | `T1078` |
| IR-111aa61c6065 | HIGH | `103.214.74[.]138` | 2026-12-18 08:00 | Y | 0 | 0 | `T1078 · T1592` |
| IR-7b5d2525156a | HIGH | `167.172.165[.]203` | 2026-12-18 08:09 | Y | 0 | 0 | `T1078 · T1592` |
| IR-bbf8a47f37fd | HIGH | `101.36.116[.]204` | 2026-12-18 08:10 | Y | 0 | 0 | `T1078 · T1592` |
| IR-53650802f69c | HIGH | `1.222.80[.]212` | 2026-12-18 08:13 | Y | 0 | 0 | `T1078 · T1592` |
| IR-3a6c4d3dc79f | HIGH | `198.46.168[.]34` | 2026-12-18 08:18 | Y | 0 | 0 | `T1078 · T1592` |
| IR-251daf3f80c4 | HIGH | `183.251.230[.]98` | 2026-12-18 08:19 | Y | 8 | 1 | `T1021.004 · T1078 · T1083` |
| IR-530e3af414ed | HIGH | `183.251.230[.]98` | 2026-12-18 08:20 | Y | 0 | 0 | `T1078 · T1592` |
| IR-36a7399bd2b9 | HIGH | `138.226.239[.]233` | 2026-12-18 08:22 | Y | 0 | 0 | `T1078 · T1592` |
| IR-94a1ed1232d4 | HIGH | `80.94.95[.]118` | 2026-12-18 08:23 | Y | 0 | 0 | `T1078 · T1592` |
| IR-f473354dfc13 | HIGH | `168.167.228[.]123` | 2026-12-18 08:23 | Y | 0 | 0 | `T1078 · T1592` |
| IR-0dde81576248 | HIGH | `88.147.140[.]153` | 2026-12-18 08:49 | Y | 0 | 0 | `T1078 · T1105 · T1592` |
| IR-0bf2d1701dba | HIGH | `110.232.113[.]173` | 2026-12-18 08:56 | Y | 1 | 0 | `T1078 · T1592` |
| IR-38ffe6d6438a | HIGH | `223.109.49[.]166` | 2026-12-18 08:58 | Y | 0 | 0 | `T1078 · T1592` |
| IR-abeb9b330614 | HIGH | `187.73.183[.]12` | 2026-12-18 09:03 | Y | 0 | 0 | `T1078 · T1592` |
| IR-03fba892da6e | HIGH | `163.7.11[.]126` | 2026-12-18 09:04 | Y | 0 | 0 | `T1078 · T1592` |
| IR-22839472d955 | HIGH | `1.235.192[.]214` | 2026-12-18 09:14 | Y | 0 | 0 | `T1078 · T1592` |
| IR-9d0ed1eec567 | HIGH | `45.198.224[.]192` | 2026-12-18 09:36 | Y | 2 | 0 | `T1078` |
| IR-4602b1050a37 | HIGH | `195.88.80[.]6` | 2026-12-18 09:45 | Y | 0 | 0 | `T1078 · T1592` |
| IR-7116b3c7574e | HIGH | `80.94.95[.]115` | 2026-12-18 10:10 | Y | 0 | 0 | `T1078 · T1592` |
| IR-3875b4b12c0c | HIGH | `103.214.74[.]138` | 2026-12-18 10:12 | Y | 0 | 0 | `T1078 · T1592` |
| IR-74b090e30c59 | HIGH | `138.226.239[.]234` | 2026-12-18 10:12 | Y | 0 | 0 | `T1078 · T1592` |
| IR-e0e33bb6194b | HIGH | `103.132.243[.]250` | 2026-12-18 10:21 | Y | 0 | 0 | `T1078 · T1592` |
| IR-05c9f23d2ec4 | HIGH | `80.94.95[.]116` | 2026-12-18 10:26 | Y | 0 | 0 | `T1078 · T1592` |
| IR-ff02ade8f7a5 | HIGH | `191.248.99[.]119` | 2026-12-18 10:27 | Y | 0 | 0 | `T1078 · T1592` |
| IR-e17bddabee37 | HIGH | `77.90.185[.]29` | 2026-12-18 10:28 | Y | 0 | 0 | `T1078 · T1592` |
| IR-696a54da9a51 | HIGH | `138.226.239[.]233` | 2026-12-18 10:29 | Y | 0 | 0 | `T1078 · T1592` |
| IR-620ceaca8b0f | HIGH | `191.22.34[.]111` | 2026-12-18 11:55 | Y | 0 | 0 | `T1078 · T1592` |
| IR-06df9f44537e | HIGH | `45.198.224[.]192` | 2026-12-18 11:56 | Y | 2 | 0 | `T1078` |
| IR-11598913a1e9 | HIGH | `196.251.102[.]210` | 2026-12-18 12:06 | Y | 1 | 1 | `T1078 · T1105 · T1592` |
| IR-d77dd6059a5d | HIGH | `103.214.74[.]138` | 2026-12-18 12:19 | Y | 0 | 0 | `T1078 · T1592` |
| IR-cc0015f38a38 | HIGH | `202.165.26[.]170` | 2026-12-18 12:27 | Y | 0 | 0 | `T1078 · T1592` |
| IR-fdb885c0dc8d | HIGH | `80.94.95[.]118` | 2026-12-18 12:30 | Y | 0 | 0 | `T1078 · T1592` |
| IR-99ad0768bc8d | HIGH | `77.90.185[.]29` | 2026-12-18 12:32 | Y | 0 | 0 | `T1078 · T1592` |
| IR-f0f4e9251ace | HIGH | `121.121.72[.]125` | 2026-12-18 12:44 | Y | 0 | 0 | `T1078 · T1592` |
| IR-222300e31068 | HIGH | `77.239.124[.]219` | 2026-12-18 12:49 | Y | 1 | 0 | `T1078 · T1592` |
| IR-9a29ccde41f8 | HIGH | `43.165.191[.]19` | 2026-12-18 12:56 | Y | 0 | 0 | `T1078 · T1592` |
| IR-00e66598bb2a | HIGH | `213.230.127[.]104` | 2026-12-18 12:58 | Y | 2 | 1 | `T1021.004 · T1078 · T1105` |
| IR-aaf6094e9574 | HIGH | `213.230.127[.]104` | 2026-12-18 12:58 | Y | 0 | 0 | `T1078 · T1592` |
| IR-0b37e772a517 | HIGH | `202.104.14[.]68` | 2026-12-18 13:17 | Y | 0 | 0 | `T1078 · T1592` |
| IR-4010403afa2b | HIGH | `193.24.211[.]213` | 2026-12-18 13:19 | Y | 0 | 0 | `T1078 · T1592` |
| IR-ea8281c5fdb3 | HIGH | `82.192.128[.]59` | 2026-12-18 13:51 | Y | 0 | 0 | `T1078 · T1592` |
| IR-4e9725c5a4c7 | HIGH | `120.48.112[.]221` | 2026-12-18 14:00 | Y | 0 | 0 | `T1078 · T1592` |
| IR-8604c66269af | HIGH | `31.77.173[.]187` | 2026-12-18 14:06 | Y | 0 | 0 | `T1078 · T1592` |
| IR-78b6233dc748 | HIGH | `103.214.74[.]138` | 2026-12-18 14:07 | Y | 0 | 0 | `T1078 · T1592` |
| IR-0d9e84ea4f3a | HIGH | `45.198.224[.]192` | 2026-12-18 14:15 | Y | 2 | 0 | `T1078` |
| IR-2e4d9708b04f | HIGH | `41.90.100[.]147` | 2026-12-18 14:20 | Y | 0 | 0 | `T1078 · T1592` |
| IR-8f9a118f2c66 | HIGH | `138.226.239[.]234` | 2026-12-18 14:31 | Y | 0 | 0 | `T1078 · T1592` |
| IR-4bfe8efb9b1e | HIGH | `80.94.95[.]118` | 2026-12-18 14:31 | Y | 0 | 0 | `T1078 · T1592` |
| IR-187e4ce4d8cc | HIGH | `77.90.185[.]29` | 2026-12-18 14:33 | Y | 0 | 0 | `T1078 · T1592` |
| IR-5fb8ffa2ab43 | HIGH | `138.226.239[.]233` | 2026-12-18 14:34 | Y | 0 | 0 | `T1078 · T1592` |
| IR-c68cd25295ae | HIGH | `103.63.101[.]24` | 2026-12-18 14:39 | Y | 0 | 0 | `T1078 · T1592` |
| IR-3f50b52dad82 | HIGH | `49.229.72[.]68` | 2026-12-18 14:43 | Y | 0 | 0 | `T1078 · T1592` |
| IR-a223b3fd02b6 | HIGH | `114.34.130[.]221` | 2026-12-18 14:43 | Y | 0 | 0 | `T1078 · T1592` |
| IR-20a760d81a86 | HIGH | `196.251.102[.]78` | 2026-12-18 14:46 | Y | 1 | 0 | `T1078 · T1110.001` |
| IR-96cd2cebdfe5 | HIGH | `165.73.201[.]216` | 2026-12-18 14:49 | Y | 0 | 0 | `T1078 · T1592` |
| IR-ab7e7d6fbdd1 | HIGH | `4.193.104[.]104` | 2026-12-18 15:17 | Y | 16 | 1 | `T1021.004 · T1078 · T1083` |
| IR-71feffdb77c2 | HIGH | `106.13.95[.]100` | 2026-12-18 15:40 | Y | 1 | 0 | `T1078 · T1592` |
| IR-3399ae12c43d | HIGH | `195.7.15[.]250` | 2026-12-18 16:10 | Y | 0 | 0 | `T1078 · T1592` |
| IR-7d70c9cd7cd5 | HIGH | `43.128.70[.]38` | 2026-12-18 16:13 | Y | 0 | 0 | `T1078 · T1592` |
| IR-215f6e45f339 | HIGH | `177.53.247[.]76` | 2026-12-18 16:31 | Y | 0 | 0 | `T1078 · T1592` |
| IR-4c0b86218c75 | HIGH | `203.83.234[.]180` | 2026-12-18 16:35 | Y | 2 | 1 | `T1021.004 · T1078 · T1105` |
| IR-8c88b15cfbe3 | HIGH | `45.198.224[.]192` | 2026-12-18 16:35 | Y | 2 | 0 | `T1078` |
| IR-50210a60845c | HIGH | `103.214.74[.]138` | 2026-12-18 16:37 | Y | 0 | 0 | `T1078 · T1592` |
| IR-b0a5e09f0961 | HIGH | `138.226.239[.]233` | 2026-12-18 16:40 | Y | 0 | 0 | `T1078 · T1592` |
| IR-95962363e7ce | HIGH | `77.90.185[.]29` | 2026-12-18 16:40 | Y | 0 | 0 | `T1078 · T1592` |
| IR-d1c5075794a9 | HIGH | `80.94.95[.]118` | 2026-12-18 16:41 | Y | 0 | 0 | `T1078 · T1592` |

---

## 📡 Reconnaissance Activity — Grouped by Source IP

> Repeated connect/close sessions with no auth success, commands, or downloads.
> Grouped within a 120-minute window per IP to reduce noise.

| IP | Sessions | First Seen | Last Seen | Duration | Login Attempts | TTPs | Severity |
|---|---|---|---|---|---|---|---|
| `186.195.16[.]41` | **3** | 2026-12-18 03:28 | 2026-12-18 06:16 | 2m | 0 | `T1592` | 🟢 LOW |
| `186.195.16[.]41` | **3** | 2026-12-18 08:50 | 2026-12-18 12:17 | 6m | 0 | `T1592` | 🟢 LOW |
| `186.195.16[.]41` | **2** | 2026-12-18 15:00 | 2026-12-18 16:06 | 3m | 0 | `T1592` | 🟢 LOW |
| `45.148.10[.]61` | **2** | 2026-12-18 09:29 | 2026-12-18 11:27 | 0m | 0 | `T1592` | 🟢 LOW |
| `70.32.86[.]195` | **2** | 2026-12-18 13:43 | 2026-12-18 14:03 | 4m | 0 | `T1592` | 🟢 LOW |
| `1.36.201[.]185` | 1 | 2026-12-18 03:13 | 2026-12-18 03:13 | 13s | 0 | `T1592` | 🟢 LOW |
| `104.238.118[.]239` | 1 | 2026-12-18 04:01 | 2026-12-18 04:02 | 78s | 0 | `T1592` | 🟢 LOW |
| `104.238.118[.]239` | 1 | 2026-12-18 07:23 | 2026-12-18 07:24 | 53s | 0 | `T1592` | 🟢 LOW |
| `104.238.118[.]239` | 1 | 2026-12-18 11:26 | 2026-12-18 11:28 | 120s | 0 | `T1592` | 🟢 LOW |
| `104.248.235[.]31` | 1 | 2026-12-18 05:44 | 2026-12-18 05:44 | 1s | 0 | `T1592` | 🟢 LOW |
| `106.13.95[.]100` | 1 | 2026-12-18 15:40 | 2026-12-18 15:40 | 0s | 0 | `T1592` | 🟢 LOW |
| `110.232.113[.]173` | 1 | 2026-12-18 08:56 | 2026-12-18 08:56 | 6s | 0 | `T1592` | 🟢 LOW |
| `118.196.4[.]150` | 1 | 2026-12-18 12:52 | 2026-12-18 12:52 | 0s | 0 | `T1592` | 🟢 LOW |
| `118.26.110[.]171` | 1 | 2026-12-18 03:19 | 2026-12-18 03:19 | 0s | 0 | `T1592` | 🟢 LOW |
| `118.26.110[.]171` | 1 | 2026-12-18 13:24 | 2026-12-18 13:24 | 0s | 0 | `T1592` | 🟢 LOW |
| `138.68.143[.]68` | 1 | 2026-12-18 14:38 | 2026-12-18 14:38 | 0s | 0 | `T1592` | 🟢 LOW |
| `151.243.11[.]26` | 1 | 2026-12-18 04:59 | 2026-12-18 04:59 | 3s | 0 | `T1592` | 🟢 LOW |
| `151.243.11[.]27` | 1 | 2026-12-18 04:59 | 2026-12-18 04:59 | 3s | 0 | `T1592` | 🟢 LOW |
| `152.89.168[.]220` | 1 | 2026-12-18 13:08 | 2026-12-18 13:08 | 0s | 0 | `T1592` | 🟢 LOW |
| `154.117.199[.]71` | 1 | 2026-12-18 09:28 | 2026-12-18 09:28 | 0s | 0 | `T1592` | 🟢 LOW |
| `165.227.62[.]247` | 1 | 2026-12-18 09:20 | 2026-12-18 09:20 | 0s | 0 | `T1592` | 🟢 LOW |
| `172.203.229[.]120` | 1 | 2026-12-18 08:17 | 2026-12-18 08:17 | 9s | 0 | `T1592` | 🟢 LOW |
| `179.106.82[.]148` | 1 | 2026-12-18 12:50 | 2026-12-18 12:50 | 13s | 0 | `T1592` | 🟢 LOW |
| `18.116.101[.]220` | 1 | 2026-12-18 09:08 | 2026-12-18 09:08 | 9s | 0 | `T1592` | 🟢 LOW |
| `183.107.10[.]76` | 1 | 2026-12-18 11:58 | 2026-12-18 11:58 | 18s | 0 | `T1592` | 🟢 LOW |
| `183.107.21[.]105` | 1 | 2026-12-18 03:47 | 2026-12-18 03:47 | 22s | 0 | `T1592` | 🟢 LOW |
| `187.130.7[.]253` | 1 | 2026-12-18 13:03 | 2026-12-18 13:03 | 0s | 0 | `T1592` | 🟢 LOW |
| `187.175.202[.]105` | 1 | 2026-12-18 13:03 | 2026-12-18 13:03 | 0s | 0 | `T1592` | 🟢 LOW |
| `188.191.74[.]22` | 1 | 2026-12-18 03:00 | 2026-12-18 03:00 | 0s | 0 | `T1592` | 🟢 LOW |
| `190.33.88[.]130` | 1 | 2026-12-18 04:58 | 2026-12-18 04:58 | 0s | 0 | `T1592` | 🟢 LOW |
| `192.248.150[.]180` | 1 | 2026-12-18 07:43 | 2026-12-18 07:43 | 0s | 0 | `T1592` | 🟢 LOW |
| `210.178.145[.]188` | 1 | 2026-12-18 08:01 | 2026-12-18 08:02 | 30s | 0 | `T1592` | 🟢 LOW |
| `213.177.179[.]80` | 1 | 2026-12-18 15:03 | 2026-12-18 15:03 | 10s | 0 | `T1592` | 🟢 LOW |
| `213.230.86[.]125` | 1 | 2026-12-18 02:56 | 2026-12-18 02:56 | 0s | 0 | `T1592` | 🟢 LOW |
| `222.112.46[.]78` | 1 | 2026-12-18 12:45 | 2026-12-18 12:46 | 30s | 0 | `T1592` | 🟢 LOW |
| `23.239.4[.]160` | 1 | 2026-12-18 05:23 | 2026-12-18 05:24 | 59s | 0 | `T1592` | 🟢 LOW |
| `3.130.168[.]2` | 1 | 2026-12-18 04:19 | 2026-12-18 04:19 | 0s | 0 | `T1592` | 🟢 LOW |
| `35.206.169[.]137` | 1 | 2026-12-18 05:41 | 2026-12-18 05:41 | 0s | 0 | `T1592` | 🟢 LOW |
| `35.210.145[.]127` | 1 | 2026-12-18 05:28 | 2026-12-18 05:28 | 0s | 0 | `T1592` | 🟢 LOW |
| `35.210.19[.]110` | 1 | 2026-12-18 04:05 | 2026-12-18 04:05 | 0s | 0 | `T1592` | 🟢 LOW |
| `35.210.200[.]154` | 1 | 2026-12-18 05:05 | 2026-12-18 05:05 | 3s | 0 | `T1592` | 🟢 LOW |
| `35.210.201[.]136` | 1 | 2026-12-18 06:02 | 2026-12-18 06:02 | 0s | 0 | `T1592` | 🟢 LOW |
| `35.210.204[.]204` | 1 | 2026-12-18 03:55 | 2026-12-18 03:55 | 3s | 0 | `T1592` | 🟢 LOW |
| `40.124.186[.]157` | 1 | 2026-12-18 16:44 | 2026-12-18 16:45 | 9s | 0 | `T1592` | 🟢 LOW |
| `45.148.10[.]61` | 1 | 2026-12-18 04:21 | 2026-12-18 04:21 | 0s | 0 | `T1592` | 🟢 LOW |
| `45.175.93[.]214` | 1 | 2026-12-18 15:56 | 2026-12-18 15:56 | 13s | 0 | `T1592` | 🟢 LOW |
| `45.58.152[.]67` | 1 | 2026-12-18 15:09 | 2026-12-18 15:09 | 0s | 0 | `T1592` | 🟢 LOW |
| `45.63.4[.]69` | 1 | 2026-12-18 09:19 | 2026-12-18 09:19 | 0s | 0 | `T1592` | 🟢 LOW |
| `45.77.61[.]56` | 1 | 2026-12-18 09:30 | 2026-12-18 09:30 | 0s | 0 | `T1592` | 🟢 LOW |
| `45.79.115[.]134` | 1 | 2026-12-18 07:40 | 2026-12-18 07:40 | 0s | 0 | `T1592` | 🟢 LOW |
| `46.49.47[.]113` | 1 | 2026-12-18 06:44 | 2026-12-18 06:44 | 12s | 0 | `T1592` | 🟢 LOW |
| `52.180.140[.]72` | 1 | 2026-12-18 14:49 | 2026-12-18 14:49 | 10s | 0 | `T1592` | 🟢 LOW |
| `62.215.108[.]21` | 1 | 2026-12-18 15:54 | 2026-12-18 15:54 | 5s | 0 | `T1592` | 🟢 LOW |
| `64.62.197[.]17` | 1 | 2026-12-18 06:30 | 2026-12-18 06:30 | 2s | 0 | `T1592` | 🟢 LOW |
| `65.49.20[.]67` | 1 | 2026-12-18 09:38 | 2026-12-18 09:38 | 0s | 0 | `T1592` | 🟢 LOW |
| `66.132.159[.]165` | 1 | 2026-12-18 15:30 | 2026-12-18 15:31 | 2s | 0 | `T1592` | 🟢 LOW |
| `66.132.172[.]129` | 1 | 2026-12-18 11:31 | 2026-12-18 11:31 | 18s | 0 | `T1592` | 🟢 LOW |
| `66.132.224[.]224` | 1 | 2026-12-18 11:31 | 2026-12-18 11:32 | 14s | 0 | `T1592` | 🟢 LOW |
| `66.132.224[.]91` | 1 | 2026-12-18 11:32 | 2026-12-18 11:32 | 15s | 0 | `T1592` | 🟢 LOW |
| `66.205.236[.]194` | 1 | 2026-12-18 12:38 | 2026-12-18 12:38 | 13s | 0 | `T1592` | 🟢 LOW |
| `66.228.62[.]150` | 1 | 2026-12-18 07:41 | 2026-12-18 07:41 | 0s | 0 | `T1592` | 🟢 LOW |
| `69.5.21[.]194` | 1 | 2026-12-18 08:42 | 2026-12-18 08:44 | 120s | 0 | `T1592` | 🟢 LOW |
| `70.32.86[.]195` | 1 | 2026-12-18 04:22 | 2026-12-18 04:22 | 6s | 0 | `T1592` | 🟢 LOW |
| `70.32.86[.]195` | 1 | 2026-12-18 07:01 | 2026-12-18 07:03 | 120s | 0 | `T1592` | 🟢 LOW |
| `70.32.86[.]195` | 1 | 2026-12-18 16:48 | 2026-12-18 16:49 | 48s | 0 | `T1592` | 🟢 LOW |
| `77.239.124[.]120` | 1 | 2026-12-18 03:33 | 2026-12-18 03:33 | 0s | 0 | `T1592` | 🟢 LOW |
| `77.239.124[.]120` | 1 | 2026-12-18 07:27 | 2026-12-18 07:27 | 0s | 0 | `T1592` | 🟢 LOW |
| `77.239.124[.]120` | 1 | 2026-12-18 11:54 | 2026-12-18 11:54 | 0s | 0 | `T1592` | 🟢 LOW |
| `77.239.124[.]120` | 1 | 2026-12-18 15:58 | 2026-12-18 15:58 | 0s | 0 | `T1592` | 🟢 LOW |
| `77.239.124[.]219` | 1 | 2026-12-18 12:48 | 2026-12-18 12:48 | 8s | 0 | `T1592` | 🟢 LOW |
| `77.90.185[.]14` | 1 | 2026-12-18 09:41 | 2026-12-18 09:41 | 0s | 0 | `T1592` | 🟢 LOW |
| `8.210.28[.]151` | 1 | 2026-12-18 08:26 | 2026-12-18 08:26 | 2s | 0 | `T1592` | 🟢 LOW |
| `82.114.226[.]141` | 1 | 2026-12-18 13:18 | 2026-12-18 13:18 | 0s | 0 | `T1592` | 🟢 LOW |
| `85.217.140[.]4` | 1 | 2026-12-18 03:37 | 2026-12-18 03:37 | 0s | 0 | `T1592` | 🟢 LOW |
| `85.217.149[.]69` | 1 | 2026-12-18 12:51 | 2026-12-18 12:51 | 0s | 0 | `T1592` | 🟢 LOW |
| `85.217.149[.]69` | 1 | 2026-12-18 14:53 | 2026-12-18 14:53 | 0s | 0 | `T1592` | 🟢 LOW |
| `86.196.187[.]44` | 1 | 2026-12-18 09:57 | 2026-12-18 09:57 | 13s | 0 | `T1592` | 🟢 LOW |
| `89.107.204[.]193` | 1 | 2026-12-18 15:29 | 2026-12-18 15:29 | 0s | 0 | `T1592` | 🟢 LOW |
| `91.234.25[.]228` | 1 | 2026-12-18 09:22 | 2026-12-18 09:22 | 13s | 0 | `T1592` | 🟢 LOW |
| `92.118.39[.]49` | 1 | 2026-12-18 04:16 | 2026-12-18 04:16 | 0s | 0 | `T1592` | 🟢 LOW |
| `92.118.39[.]56` | 1 | 2026-12-18 13:06 | 2026-12-18 13:06 | 0s | 0 | `T1592` | 🟢 LOW |
| `95.85.244[.]17` | 1 | 2026-12-18 13:17 | 2026-12-18 13:17 | 0s | 0 | `T1592` | 🟢 LOW |
| `99.110.25[.]193` | 1 | 2026-12-18 15:12 | 2026-12-18 15:12 | 0s | 0 | `T1592` | 🟢 LOW |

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
| `154.117.199[.]71` | BI | DATA CENTER SERVICE | **100** ⚠️ | 9 |
| `188.191.74[.]22` | UA | Centr Servisnogo Oblslugovuvannya Ltd | **100** ⚠️ | 10 |
| `77.90.185[.]14` | GB | IIC RAIL LIMITED | **100** ⚠️ | 50 |
| `80.94.95[.]115` | RO | UNMANAGED LTD | **100** ⚠️ | 50 |
| `81.231.148[.]227` | SE | Telia Network Services | **100** ⚠️ | 4 |
| `193.24.211[.]213` | BG | Layer7 Networks GmbH | **100** ⚠️ | 50 |
| `66.132.172[.]129` | US | Censys, Inc. | **100** ⚠️ | 50 |
| `45.79.115[.]134` | US | Linode | **100** ⚠️ | 50 |
| `4.193.104[.]104` | SG | Microsoft Corporation | **100** ⚠️ | 43 |
| `1.36.201[.]185` | HK | Hong Kong Telecommunications (HKT) Limited Mass Internet | **100** ⚠️ | 1 |

---

## 🎯 Top TTPs Observed (MITRE ATT&CK)

| TTP ID | Count |
|---|---|
| [T1592](https://attack.mitre.org/techniques/T1592) | 105 |
| [T1078](https://attack.mitre.org/techniques/T1078) | 104 |
| [T1105](https://attack.mitre.org/techniques/T1105) | 8 |
| [T1083](https://attack.mitre.org/techniques/T1083) | 7 |
| [T1021.004](https://attack.mitre.org/techniques/T1021/004) | 6 |

---

## 🔕 False Positive Summary (54 filtered)

| Reason | Count |
|---|---|
| AbuseIPDB score 0 below threshold 25 | 26 |
| AbuseIPDB score 19 below threshold 25 | 5 |
| AbuseIPDB score 22 below threshold 25 | 1 |
| AbuseIPDB score 23 below threshold 25 | 2 |
| AbuseIPDB score 24 below threshold 25 | 3 |
| Mass-scanner pattern: no commands, no downloads, ≤2 login attempts | 17 |

> FP threshold: AbuseIPDB score < 25. Known scanner ISPs auto-filtered.

---

## ⚙️ Pipeline Health

| Tool | Role | Status |
|---|---|---|
| Tool 05  | Network Monitor (port 2222) | ✅ HEALTHY |
| Tool 26  | Incident Timeline Generator | ✅ 240 cases |
| Tool 34  | Credential Extractor        | ✅ 718 attempts |
| Tool 35  | SSH Fingerprint Aggregator  | ✅ 30 fingerprints |
| Tool 36  | Command Clustering          | ✅ 21 clusters |
| Tool 27  | Threat Intel Feeder         | ✅ 173 IPs enriched |
| Tool 29  | False Positive Tracker      | ✅ 54 filtered (22.5%) |
| Tool 30  | Metric Exporter             | ✅ stats.json written |
| Tool 30b | ASN Clustering              | ✅ 90 ASNs |
| Tool 31  | Malware Analyzer            | ✅ 49 files |
| Tool 33  | YARA Classifier             | ✅ 39 classified |
| Tool 28  | SOC Handover Report         | ✅ This report (v2.2) |

> **Report grouping:** 96 priority case(s) shown individually · 83 recon entry/entries in table (5 group(s) consolidating 12 session(s)).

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
_Report time: 2026-12-18T17:07:26Z_
