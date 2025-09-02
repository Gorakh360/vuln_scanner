# Automated Vulnerability Scanner 🔍

This is a lightweight Python wrapper around **Nmap** that I built to automate scanning tasks.  
It runs Nmap, parses XML output, and generates clean HTML reports for findings.

---

## ✨ Features
- Runs `nmap -sV` scans directly from Python
- Parses XML output into a readable format
- Generates HTML reports in the `reports/` folder
- Includes demo screenshots and usage logs

---

## 🚀 Quick Start (Windows 11)
1. Install [Nmap](https://nmap.org/download.html) and add it to PATH.  
   ```powershell
   nmap -v
   ```

2. Clone repo:
   ```powershell
   git clone https://github.com/your-username/vuln_scanner.git
   cd vuln_scanner
   ```

3. Run a scan:
   ```powershell
   python scanner.py 127.0.0.1
   ```

4. Open `reports/report_*.html` in your browser.

---

## 📸 Screenshots
![scan run](assets/screenshots/run_scan.png)

---

## 📂 Project Structure
```
vuln_scanner/
├── scanner.py
├── reports/
├── assets/screenshots/
├── demo_run.txt
├── CHANGELOG.md
└── README.md
```

---

⚠️ **Disclaimer:** For lab/demo use only. Do not scan systems without permission.
