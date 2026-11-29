# Incident Response Simulation

An interactive, browser-based incident response exercise. You play the on-shift SOC analyst at a fictional company (Northbridge Logistics) and work a phishing-to-ransomware intrusion from first alert to post-incident review.

## How to run

Open `index.html` in any modern browser. No install, no server, no dependencies.

Or play it online: **[Incident Response Simulation](https://tabiuq.github.io/Incident-response-simulation/)** (served by GitHub Pages from `index.html` on `main`).

## What it covers

The scenario follows the **NIST SP 800-61** incident handling lifecycle across 12 decisions:

| Phase | What you decide |
|---|---|
| Preparation | What to confirm before acting (authority, IR plan, out-of-band comms) |
| Detection | How to triage an EDR alert: Office spawning encoded PowerShell |
| Analysis | Pick the IOCs out of log lines, classify severity, scope across the fleet |
| Containment | Isolate hosts and block C2, handle a compromised service account, preserve evidence in order of volatility (RFC 3227) |
| Eradication | Remove persistence and rebuild from known-good images |
| Recovery | Staged return to production with enhanced monitoring |
| Post-incident | Stakeholder notification and root-cause lessons learned |

## Mechanics

- **Score**: each decision is graded against the best-practice answer, with feedback explaining why.
- **Attacker progress meter**: slow or poor decisions let the attacker advance. If it reaches 100% before containment, ransomware detonates on the file server.
- **Simulated clock**: every action costs time.
- **Evidence locker**: builds an incident timeline as you investigate.
- **After-action report**: grade, decision breakdown, MITRE ATT&CK mapping, and a copy-to-clipboard summary.

## MITRE ATT&CK techniques in the scenario

T1566.001 Spearphishing Attachment · T1204.002 Malicious File · T1059.001 PowerShell · T1053.005 Scheduled Task · T1547.001 Registry Run Keys · T1003.001 LSASS Memory · T1021.002 SMB/Admin Shares · T1074 Data Staged · T1071.001 Web Protocols C2

## Disclaimer

All hosts, users, IP addresses (RFC 5737 documentation ranges) and domains are fictional.
