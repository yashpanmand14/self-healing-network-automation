# Self-Healing Network Automation Framework

## Overview
This project demonstrates a self-healing network concept using Python automation.
The script monitors network latency and connectivity and automatically triggers
recovery actions when abnormal conditions are detected.

The goal is to simulate how modern enterprise networks detect issues and
respond automatically to maintain availability.

---

## Features
- Network latency monitoring using ICMP (ping)
- Automatic detection of:
  - Link failure
  - High latency
- Self-healing action simulation
- Incident logging for recovery events

---

## Technologies Used
- Python 3
- Linux (Kali)
- Networking fundamentals (ICMP, latency monitoring)
- Automation & monitoring concepts

---

## How It Works
1. The script continuously checks network latency to a target IP.
2. If the link is unreachable, a self-healing action is triggered.
3. If latency exceeds a defined threshold, routing optimization is simulated.
4. All recovery actions are logged for audit and analysis.

---

## Usage

Run the script:
```bash
python3 self_healing.py
