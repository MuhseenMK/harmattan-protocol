# Harmattan Protocol

A browser-based cybersecurity training game. You are a new analyst at a fictional Kano security firm, CyberShield Solutions Ltd. Your mentor, Malam Sage, takes you through an 8-week programme of hands-on cases, then a sealed final case.

Single file. No build step, no dependencies, no server. Open `index.html`.

## What you practise

| Week | Topic | Format |
|---|---|---|
| 1 | Orientation: ethics charter, CIA triad, ports and the OSI stack, what a SOC does | Questions, matching |
| 2 | Terminals and logs: Linux commands, file permissions, `/var/log`, Windows event IDs, web logs | Simulated shell, log search |
| 3 | Know the enemy: malware types, kill chain, MITRE ATT&CK, reading packets | Ordering, Wireshark-style filters |
| 4 | The SIEM room: SPL-style searches, dashboards and alerts | Query console |
| 5 | Recon lab: scope and rules of engagement, Nmap, Gobuster, reading enumeration, vulnerability triage, OWASP Top 10 | Simulated tools on fictional hosts |
| 6 | Hunt and respond: phishing analysis, threat intel and IOCs, evidence hashing, EDR containment, NIST incident response | Mixed |
| 7 | Breach files: Binance, Microsoft SharePoint and Patch Tuesday, vishing, supply chain, OT and edge devices, Nigeria data protection | Case studies |
| 8 | Risk room: risk matrix, naira risk calculations, defence in depth | Calculation, scoring |
| Final | The sealed case: Kano Trust Breach, seven stages | Everything above |

Plus an arcade of timed drills (subnetting, chmod, ports, binary and hex, risk), a notebook that fills with lessons as you play, and an Analyst Report Card with skill bars you can screenshot.

## Ethics

- Everything is defensive. You detect, analyse, contain and report.
- Week 5 tools run in a simulation against fictional lab hosts. A signed scope document comes first, and targets outside it are refused.
- There is no exploit code, no password cracking and no injection payloads. OWASP categories are taught as what it is, how it shows in logs and how to fix it.
- All companies, domains and IPs are fictional. Real incidents in Week 7 are summarised from public reporting and labelled as reported facts, not final findings. Attribution is left to the investigators.
- Do your real practice on authorised platforms such as TryHackMe or your own lab.

## Skills it demonstrates

Linux command line, log analysis, SIEM-style searching, packet filtering, phishing triage, threat intelligence, authorised reconnaissance workflow, vulnerability prioritisation, incident response, qualitative and quantitative risk assessment, security reporting.

## Run it

Locally: open `index.html` in any modern browser.

GitHub Pages: push this folder, then Settings, Pages, deploy from the `main` branch root.

Progress saves in the browser (localStorage). A save code in the Report tab moves progress between devices.

## Notes

- Built with vanilla HTML, CSS and JavaScript. Fonts load from Google Fonts and fall back to system monospace offline.
- Tested with an automatic player that completes every case and drill through the real interface in headless Chrome. Not yet tested on physical phones.

## Author

Muhammad Muhsin Khamis (DarkSage), Cybersecurity, Bayero University Kano.
Training content informed by the TechBiz Academy SOC Analyst and Ethical Hacking internship tracks.

## Licence

MIT
