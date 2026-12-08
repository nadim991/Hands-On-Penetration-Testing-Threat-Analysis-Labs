# OS Fingerprinting using Unicornscan

## 📌 Overview
Operating System fingerprinting determines the remote OS type running on target devices. This lab utilizes **Unicornscan**, an asynchronous high-speed network scanner, to gather network responses for rapid OS identification.

## 📑 Lab Objectives & Execution
* **Asynchronous Scanning:** Conducted high-speed port probes with minimal connection overhead.
* **TTL & TCP Window Analysis:** Evaluated returned packet headers (such as Time to Live values) to identify OS signatures (Linux, Windows, Unix).
* **Speed & Accuracy Assessment:** Compared asynchronous scanning performance against traditional scanners.

## 🛠️ Tools Used
* **Unicornscan:** Asynchronous network scanner and OS fingerprinting engine

## 🎯 Key Takeaways
Accurate OS identification helps security teams locate system-specific kernel vulnerabilities and implement OS-level hardening guidelines.