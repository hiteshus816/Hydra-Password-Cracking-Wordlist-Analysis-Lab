# Hydra-Password-Cracking-Wordlist-Analysis-Lab
Hands-on lab demonstrating password list analysis and brute-force concepts using Hydra. Includes wordlist filtering, password policy checks, and service enumeration with real-world attack simulation.
# 🔐 Hydra Password Cracking & Wordlist Analysis Lab

## 📌 Overview

This lab demonstrates practical password analysis and brute-force concepts using Hydra and Linux utilities. The exercise focuses on analyzing password wordlists, applying filtering techniques, and preparing for authentication attacks.

The lab simulates real-world penetration testing scenarios involving password auditing and service enumeration.

---

## 🎯 Objectives

* Analyze password wordlists (`password.lst`)
* Filter passwords based on policies (length, characters)
* Count and extract specific password patterns
* Verify system users and services
* Understand Hydra brute-force behavior

---

## 🛠️ Tools Used

* Kali Linux
* Hydra
* pw-inspector
* netstat
* Linux CLI tools (`cat`, `wc`, `grep`)

---

## 📂 Lab Steps & Screenshots

---

### 🔹 Step 1: View Password List

Displayed the first 40 passwords from the wordlist.

```bash
head -40 /usr/share/john/password.lst
```

📸 Screenshot:

![Step 1](images/step1.png)

---

### 🔹 Step 2: Count and Filter Passwords

Count total passwords and filter those containing lowercase letters and numbers.

```bash
wc -l /usr/share/john/password.lst
cat /usr/share/john/password.lst | pw-inspector -l 1 -m 1
```

📸 Screenshots:

![Step 2](images/step2.png)
![Step 2 Output](images/step2-output.png)

---

### 🔹 Step 3: User Creation & Service Verification

* Created user `monk`
* Verified user details
* Checked if SSH (port 22) is listening

```bash
sudo useradd monk
sudo passwd monk
getent passwd monk
netstat -an | grep 22
```

📸 Screenshots:

![Step 3](images/step3.png)
![Step 3 Output](images/step3-output.png)

---

### 🔹 Step 4: Password Policy Testing

Tested password conditions using `pw-inspector`.

#### ✔ Minimum length = 5 + lowercase

```bash
cat /usr/share/john/password.lst | pw-inspector -m 5 -l | wc -l
```

#### ✔ Minimum length = 5 + numbers

```bash
cat /usr/share/john/password.lst | pw-inspector -m 5 -n | wc -l
```

#### ✔ Minimum length = 5 + special characters

```bash
cat /usr/share/john/password.lst | pw-inspector -m 5 -s | wc -l
```

📸 Screenshot:

![Step 4](images/step4.png)

---

## 📊 Key Concepts

* Wordlist-based password attacks
* Password policy enforcement
* Filtering techniques using pw-inspector
* Service enumeration (port scanning basics)
* Hydra attack preparation

## 🧠 Learning Outcome

This lab helped in understanding how attackers prepare password lists, apply filtering techniques, and verify services before launching brute-force attacks using Hydra.

---

## ⚠️ Disclaimer

This lab is for educational purposes only. All activities were performed in a controlled environment.

---
