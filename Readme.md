# Open Source Audit Project: Python

**Student Name:** Abhishek Nayak  
**Registration Number:** 24BSA10188  
**Chosen Software:** Python  

## Project Overview
This repository contains the five Bash shell scripts required for the Open Source Software (OSS) Capstone Project. These scripts were written and tested on an Ubuntu 24.04 (WSL) environment. They demonstrate practical Linux command-line skills, system auditing, and automation based on the open-source philosophy.

## Dependencies and Prerequisites
To successfully execute these scripts, the host system requires:
* A Debian/Ubuntu-based Linux environment (to support the `dpkg` command used in Script 2).
* A standard `bash` shell.
* Standard Linux core utilities (`awk`, `grep`, `du`, `uname`, `cut`).
* No external downloads or third-party APIs are required.

## Execution Instructions

Before running any of the individual scripts, you must grant them execution permissions. Open your terminal, navigate to the folder containing these files, and run:

`chmod +x *.sh`

---

### Script 1: System Identity Report
* **File:** `01_system_identity.sh`
* **Description:** Acts as a system welcome screen. It pulls real-time data from the Linux kernel to display the OS version, uptime, active user, and a note about the GNU General Public License (GPL).
* **How to run:** `./01_system_identity.sh`

### Script 2: FOSS Package Inspector
* **File:** `02_package_inspector.sh`
* **Description:** Verifies whether Python 3 is installed on the local system using the package manager. It then uses a case statement to output a philosophical note regarding Python's community-driven nature.
* **How to run:** `./02_package_inspector.sh`

### Script 3: Disk and Permission Auditor
* **File:** `03_disk_auditor.sh`
* **Description:** Audits a predefined list of critical system directories (including Python's `/usr/lib/python3` library path). It uses a loop to report the human-readable storage size and current user permissions for each directory.
* **How to run:** `./03_disk_auditor.sh`

### Script 4: Log File Analyzer
* **File:** `04_log_analyzer.sh`
* **Description:** Reads a specified system log file line-by-line to count how many times a certain keyword appears. It uses a while-loop and accepts command-line arguments. If no arguments are provided, it falls back to defaults or prompts the user.
* **How to run:** For the best result, pass a log file and a keyword (like 'install' or 'status') directly in the command:
  `./04_log_analyzer.sh /var/log/dpkg.log install`

### Script 5: The Open Source Manifesto Generator
* **File:** `05_manifesto_gen.sh`
* **Description:** An interactive script that prompts the user with three questions about their perspective on open-source software. It takes their answers and dynamically generates a personalized text file using string concatenation and output redirection.
* **How to run:** `./05_manifesto_gen.sh`
  *(Note: You will need to type answers into the terminal when prompted).*