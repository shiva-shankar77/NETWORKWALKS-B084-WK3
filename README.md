# 🔐 Week 3 – Password Cracking & PDF Password Recovery

## 📌 Internship Program

- **Organization:** Networkwalks
- **Program:** Cybersecurity Internship
- **Week:** 03
- **Project Module:** Password Cracking Using John the Ripper (JTR) and Johnny

## 📖 Overview

This project focuses on understanding password security and performing password recovery on a password-protected PDF file using **John the Ripper (JTR)** and **Johnny**.

John the Ripper is a popular password security auditing tool used to test password strength by analyzing password hashes. Johnny provides a graphical user interface (GUI) for John the Ripper, making password auditing easier for beginners.

In this practical task, I worked with a protected PDF file and used dictionary-based password testing with the RockYou wordlist.

## 🎯 Objectives

- Understand password-cracking concepts and dictionary attacks.
- Learn how John the Ripper works.
- Explore the Johnny graphical interface.
- Extract password hashes from protected PDF files.
- Perform password recovery using the RockYou wordlist.
- Understand the importance of strong password practices.

## 🛠️ Tools & Technologies Used

| Tool                  | Purpose                           |
| --------------------- | --------------------------------- |
| John the Ripper (JTR) | Password auditing and recovery    |
| Johnny                | GUI for John the Ripper           |
| PDF2John              | Extracting PDF password hashes    |
| RockYou Wordlist      | Dictionary-based password testing |
| Windows PC            | Practical execution environment   |

## ⚙️ Practical Implementation

### Step 1: Environment Setup

- Prepared the Windows environment.
- Installed and configured John the Ripper Jumbo.
- Prepared the required wordlist.

### Step 2: RockYou Wordlist Preparation

- Located the RockYou password dictionary.
- Extracted the compressed wordlist.
- Verified that `rockyou.txt` was available for testing.

### Step 3: PDF Hash Extraction

Used PDF2John to extract the password hash from the protected PDF file.

**Target File:** `My Locked PDF1.pdf`

The extracted hash was saved for password auditing.

### Step 4: Password Testing Using John the Ripper

Used John the Ripper with the RockYou wordlist to perform dictionary-based password testing against the extracted PDF hash.

### Step 5: Password Recovery Using Johnny

Explored the Johnny graphical interface to perform the password recovery process and understand the GUI-based workflow.

### Step 6: Result Verification

Verified the password recovery result and successfully captured the CTF flag provided by the challenge.

## 🏆 Outcome

**Status:** Successfully Completed ✅

- Practiced dictionary-based password auditing.
- Learned PDF password hash extraction.
- Worked with both CLI and GUI password auditing tools.
- Successfully captured the challenge flag.
- Improved practical understanding of password security.

## 📚 Key Learnings

- Working with John the Ripper Jumbo.
- Understanding Johnny and its graphical workflow.
- Understanding dictionary-based password attacks.
- Learning how PDF password hashes are extracted and tested.
- Recognizing the importance of strong and unique passwords.

## 🔒 Security Note

This exercise was performed for educational purposes in an authorized cybersecurity training environment. Password auditing should only be conducted on files and systems for which permission has been granted.

## 🙏 Acknowledgement

Special thanks to **Waqas Karim (CCIE)** and the **Networkwalks team** for providing practical cybersecurity training, guidance, and hands-on learning opportunities.

---

**#CyberSecurity #Networkwalks #JohnTheRipper #Johnny #PasswordCracking #EthicalHacking #CyberSecurityInternship**
