# NetworkWalks Cybersecurity Internship – Week 3

## Password Cracking and Hash Analysis

This repository documents my Week 3 practical exercises during the NetworkWalks Cybersecurity Internship. The exercises focused on extracting password hashes from a protected PDF, understanding password recovery techniques, and testing password recovery using different tools.

## Projects Completed

### PM1: Password Cracking with John the Ripper

**Tools used:** 
- John the Ripper (Jumbo)
- OnlineHashCrack PDF Hash Extractor
- Windows Command Prompt

**Activities:**
- Extracted the password hash from a password-protected PDF file.
- Saved the extracted hash in a text file.
- Used John the Ripper to perform a dictionary-based password recovery attempt.
- Verified the recovered password using John the Ripper's `--show` command.
- Confirmed that the recovered password successfully opened the protected PDF.

**Result:** Successfully recovered the PDF password: `good-luck`.

### PM2: Password Cracking with NetworkWalks Tools

**Tools used:**
- NetworkWalks Hash Calculator
- NetworkWalks Password Cracker

**Activities:**
- Extracted the PDF hash using the NetworkWalks Hash Calculator.
- Tested the hash with the Password Cracker's built-in wordlist.
- After the built-in wordlist did not find a match, created a custom wordlist containing the password recovered during PM1.
- Uploaded the custom wordlist and tested the hash again.

**Result:** Successfully verified the password `good-luck` using the custom wordlist.

*Note: PM2 served as a verification exercise using the password recovered in PM1. The built-in wordlist did not independently recover the password.*

## Evidence

Screenshots documenting the practical exercises are available in the `evidence` folder:

- `PM1_John_The_Ripper.png` – John the Ripper password recovery result.
- `PM2_NetworkWalks_Cracker.png` – Successful password verification using NetworkWalks Password Cracker.

## Key Learning Outcomes

- Understanding password hashes and their role in password protection.
- Extracting password hashes from protected PDF documents.
- Using John the Ripper for password recovery.
- Working with wordlists and custom password lists.
- Comparing command-line and web-based password recovery tools.
- Understanding the importance of strong, unique passwords.

## Tools and Technologies

- John the Ripper
- NetworkWalks Hash Calculator
- NetworkWalks Password Cracker
- Windows Command Prompt
- Notepad

## Disclaimer

These exercises were conducted for educational purposes as part of the NetworkWalks Cybersecurity Internship. All testing was performed on the provided practice file in an authorised learning environment.

---

**Intern:** Balogun Fawaz Opeyemi  
**Programme:** NetworkWalks Cybersecurity Internship  
**Week:** 3  
**Projects:** PM1 and PM2
