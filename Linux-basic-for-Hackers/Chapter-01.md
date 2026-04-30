# Chapter 1: Getting Started with the Basics
**Reference:** Linux Basics for Hackers (OccupyTheWeb)

## 1. The Hacker Mindset
Hackers are "doers" who want to interact with and understand how systems work. This chapter provides the fundamental skills to start exploring Linux.

## 2. Essential Concepts
* **Binaries:** Files that can be executed (like .exe in Windows).
* **Case Sensitivity:** Linux is case-sensitive; "Desktop" and "desktop" are different.

## 3. Basic Navigation Commands
* `pwd`: Print Working Directory - Shows exactly where I am.
* `whoami`: Confirms my current user account.
* `ls`: Lists the contents of the current directory.
    * `ls -l`: Shows detailed info like permissions and size.
    * `ls -a`: Shows hidden files.
* `cd`: Change Directory - Moves between folders.

## 4. File & Directory Management
* `mkdir`: Create a new directory.
* `touch`: Create a new, empty file.
* `rm`: Remove/Delete a file.
* `cp`: Copy a file.
* `mv`: Move or rename a file.

## 5. Getting Help
* `man`: Displays the manual for any command.
# Project 01: Linux Filesystem Reconnaissance
**Objective:** Master foundational navigation and file manipulation required for SOC Analyst operations.

## 🛠 Phase 1: Orientation
Before moving, I must know where I am and who I am on the system.
* **Command:** `pwd` 
  * **Result:** Confirmed my current working directory path.
* **Command:** `whoami`
  * **Result:** Verified I am logged in as the current user.

## 📂 Phase 2: Directory Architecture
* **Action:** Created a new directory for this project.
* **Command:** `mkdir Cyber_Project_01`.
* **Navigation:** `cd Cyber_Project_01`.

## 🔍 Phase 3: Stealth & Visibility
Identifying hidden files that could contain sensitive configuration data.
* **Command:** `ls -la`.
* **Observation:** Using the `-a` flag revealed hidden files (starting with `.`). This is critical for finding hidden "flags" or backdoors.

## 📝 Phase 4: Data Manipulation
* **Action:** Created an empty log file.
* **Command:** `touch daily_log.txt`.
