# 🛡️ Snort Challenge - Live Attacks (Brute-Force Scenario)

## 📘 Overview
This repository contains documentation for the **Snort Challenge - Live Attacks** under the **TryHackMe SOC Level 1 Path**.  
The challenge simulates a real-world brute-force attack scenario targeting SSH services.  
The objective is to **analyze live network traffic using Snort**, **detect brute-force activity**, and **create an inline rule to mitigate the attack**.

---

## ⚙️ Phase 1: Traffic Investigation

**Objective:** Identify suspicious traffic and extract essential details such as:
- Source IP Address  
- Port  
- Service Used  
- Protocol  

**Command Used:**
```bash
sudo snort -v -l .
```
This command runs Snort in **sniffer mode**, allowing you to view live traffic and log packets to the current directory (`-l .`).

After capturing traffic, the log file `snort.log.xxxxx` is analyzed:
```bash
sudo snort -r snort.log.1759630546 -X
```
This reads the saved log file and displays full packet details in **hex** and **ASCII** format for deeper inspection.

**Key Findings:**
- Port **22** repeatedly accessed  
- **TCP protocol**  
- **SSH service** — possible brute-force attempt

Further filtering:
```bash
snort -r snort.log.1759630546 | grep :22
snort -r snort.log.1759630546 | grep "ssh"
```

---

## 🔒 Phase 2: Creating Snort Rule to Block SSH Brute Force

Once the attacker’s behavior is identified, create a detection and prevention rule:

```bash
cd /etc/snort/rules
sudo nano local.rules
```

**Custom Rule:**
```snort
drop tcp any 22 <> any any (msg:"SSH Connection Detected"; sid:100001; rev:1;)
```

This rule **drops** any TCP traffic using port 22 in both directions, effectively mitigating the SSH brute-force attempts.

Run Snort in **inline NIPS mode**:
```bash
sudo snort -c /etc/snort/snort.conf -q -Q --daq afpacket -i eth0:eth1 -A full
```
Snort now actively blocks malicious packets in real time.

---

## 🧠 Phase 3: Verification and Analysis
After the rule is active, Snort monitors the traffic and logs alerts.  
Successful mitigation is indicated by the appearance of the **flag** on the desktop or matching alerts in the Snort logs.

You can also verify detection through Snort’s alert file:
```bash
cat /var/log/snort/alert
```
Check for messages labeled:
```
SSH Connection Detected
```

---

## 🚀 Future Improvements

To enhance the detection and accuracy of Snort rules:
- Utilize the **flow keyword** to track connection states (e.g., `flow:to_server,established;`).  
- Apply **thresholding** to limit alert noise during brute-force attempts.  
- Create **service-specific rules** for SSH using content matching (e.g., `"SSH-"` in payloads).  
- Integrate Snort alerts with a **SIEM platform (e.g., Splunk, Wazuh, or ELK)** for centralized monitoring.  
- Regularly **update Snort rules and signatures** to cover new attack patterns.  



## 🏁 Conclusion
This lab demonstrates how Snort can be used not only as a passive IDS but also as an active NIPS to block brute-force attacks in real time.  
Through traffic analysis, custom rule creation, and inline deployment, this challenge strengthens fundamental SOC skills in **network intrusion detection and prevention**.

---

> 🧑‍💻 *Part of the TryHackMe SOC Level 1 Path – Defensive Security Labs*
