# NetworkWalks Cybersecurity Internship — Week 3 Report

**Participant:** Balogun Fawaz Opeyemi  
**Week:** 3  
**Modules:** W3-PM1 — Password Cracking with JTR; W3-PM2 — Password Cracking with NetworkWalks Tools  
**Environment:** Windows 10

## Objective
Recover the password of the training PDF supplied for the Week 3 lab using John the Ripper and the NetworkWalks online tools.

## W3-PM1 — Password Cracking with John the Ripper

### Procedure
1. Downloaded and extracted the John the Ripper Jumbo Windows package.
2. Located the executable in the package's `run` directory.
3. Extracted the PDF hash using a PDF hash-extraction website.
4. Saved the hash in a text file in the `run` directory.
5. Ran John the Ripper against the hash file.
6. Used John's `--show` option to display the recovered result.
7. Verified the recovered password by opening the protected PDF.

### Result
**Recovered password:** `good-luck`

John reported **“1 password hash cracked, 0 left.”** The recovered password successfully opened the supplied PDF.

**Note:** The Johnny graphical interface was not successfully installed/launched. The password recovery was completed using John's command-line executable.

## W3-PM2 — Password Cracking with NetworkWalks Tools

### Procedure
1. Uploaded the supplied PDF to the NetworkWalks Hash Calculator.
2. Copied the complete PDF hash beginning with `$pdf$`.
3. Pasted the hash into the NetworkWalks Password Cracker.
4. Created a one-entry test wordlist containing `good-luck`, the password already recovered and verified in PM1.
5. Uploaded the test wordlist and started the attack.

### Result
The NetworkWalks Password Cracker displayed **“PASSWORD CRACKED SUCCESSFULLY”** and returned **`good-luck`**.

**Important clarification:** PM2 used a custom one-entry wordlist containing the password already recovered in PM1. This verified that the NetworkWalks tool accepted the hash and matched the known password; it was not an independent discovery using the built-in 100-password list.

## Evidence
- `evidence/PM1_John_The_Ripper.png` — John the Ripper terminal output showing the recovered password and one hash cracked.
- `evidence/PM2_NetworkWalks_Cracker.png` — NetworkWalks Password Cracker success screen showing `good-luck`.

## Conclusion
The password of the supplied training PDF was recovered with John the Ripper and verified by opening the PDF. The same known password was then successfully matched by the NetworkWalks Password Cracker using a custom test wordlist.

All testing was limited to the PDF supplied for this training exercise.
