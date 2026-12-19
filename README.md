# GuardPost AI

AI-Powered IDPS and SOC for Schools, Hospitals and Small Companies.

Pak Angels Cohort 12 Mid Hackathon project. Category: AI & Cybersecurity.

## Team
- Syed Azhar Shah (Leader)
- Muhammad Yasir
- Bisma Khalid
- Muhammad Hassan Ansari
- Ruqiya Aqdas

## Problem
Schools, hospitals and small companies in Pakistan have important records but no security team. One ransomware, phishing or brute-force attack can stop work and leak data.

## Solution
GuardPost AI is an AI-powered IDPS and SOC dashboard for a non-technical administrator. A sensor detects attacks. AI checks if an alert is a real attack or a false alarm, explains it in simple English, blocks attacker IPs at the firewall, and sends every update by email to the email used at login. Normal traffic is allowed, trusted systems are never auto-blocked, and one-click reports explain the full story.

## Hybrid detection
GuardPost AI uses hybrid detection, not only one method:
- **Signature-based detection** matches known attack patterns, such as known malware, scanning and password guessing, and blocks known attacks quickly. It can miss a new attack with no signature.
- **Anomaly-based detection** learns normal activity and flags strange activity, such as large data leaving a fees computer at 2 AM, to catch unknown attacks. Normal activity can sometimes look strange and cause a false alarm.
- **Hybrid detection** uses both together. AI checks both results and makes the final decision: block a real attack, allow normal activity, and reduce false alarms. Trusted systems are never auto-blocked.

## Prototype
Open `index.html` in a browser, or use the deployed application link. Click Demo Login, press Start Live Demo, open Live Attacks, and check Blocked Attackers, False Alarm Check and Reports.

Prototype technology: HTML, CSS, JavaScript. This is a simulation lab with simulated attacks only. No real attacks, no real account, and no data leaves the page. In the real system, the server sends the actual alert emails.

## Final prototype features
- Simple Dashboard: All Safe / Action Needed banner, 4 cards, live defence visualization, traffic chart, recent events
- Alert priority: critical alert first, one red DO THIS NOW card with Block button
- One alert, one story: Detected, AI checked, Blocked or Allowed, Email sent, Resolved
- Live Attacks queue with IP, port, protocol, confidence and status
- Blocked Attackers with safe unblock and block-safety warnings for trusted systems
- False Alarm Check: normal traffic allowed, false-positive rate
- Computers & Records: red / yellow / green risk with reason
- Reports: incident report, monthly summary and shift handover summary
- Email updates to the login email: critical alert, attack blocked, false alarm stopped, unblock, daily summary
- Login / sign up, responsive design for mobile and computer, organized and commented code

## Real system technology
Suricata IDPS sensor, Wazuh endpoint agents, Python AI agents, Groq LLM, secure backend and database, email alert service, GitHub and cloud deployment. Suricata and Wazuh are proven open-source engines. Our original work is the AI triage, simple-English explanation, safe response, false-alarm reduction, email alerts and administrator dashboard.
