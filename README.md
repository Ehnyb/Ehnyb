# Eniola Omowumi

**Data center operations · Networking · Cybersecurity**

Hi, I’m Enny. My background includes working as a Data Center Technician at Google and supporting users and systems in IT help desk roles. I build labs around questions I’d want to answer before handing off a rack or escalating a security alert.

## Two investigations to start with

### Both uplinks are up. Can the rack survive a switch failure?

In this simulated rack, both links lead to the same spine switch. One also runs at 40 Gbps instead of the planned 100 Gbps. My [Python rack checker](https://github.com/Ehnyb/Blue-team-portfolio/blob/main/labs/rack_check.py) compares the observed connections with the cabling plan and flags both problems before handoff.

### Which SSH login would you investigate first?

One source generated 180 failures. I’d start with the source that generated 22, because a successful sign-in followed. The next step is to check whether the account was running a scheduled job from an approved host.

[Read the simulated log analysis](https://github.com/Ehnyb/Blue-team-portfolio/blob/main/blue-team-portfolio/03-linux-log-analysis-siem/results/analysis-output.txt) · [Inspect the Python detection logic](https://github.com/Ehnyb/Blue-team-portfolio/blob/main/blue-team-portfolio/03-linux-log-analysis-siem/scripts/auth_log_analyzer.py)

## More hands-on labs

| Area | What to explore |
| --- | --- |
| Identity | [Audit stale accounts, password settings and Domain Admins membership with PowerShell](https://github.com/Ehnyb/Blue-team-portfolio/blob/main/blue-team-portfolio/01-active-directory-user-management/scripts/Get-AccountAudit.ps1) |
| Networking | [Review exposed services by network zone and prioritize fixes](https://github.com/Ehnyb/Blue-team-portfolio/blob/main/blue-team-portfolio/04-nmap-network-scanning/scans/port-inventory.csv) |
| Risk management | [Trace each risk from its score to a treatment plan and owner](https://github.com/Ehnyb/Blue-team-portfolio/blob/main/blue-team-portfolio/02-azure-grc-risk-assessment/docs/risk-register.csv) |
| Application security | [Review simulated web application findings and remediation guidance](https://github.com/Ehnyb/Blue-team-portfolio/blob/main/blue-team-portfolio/05-owasp-zap-appsec/findings-report.md) |

[Explore all six labs and run the examples →](https://github.com/Ehnyb/Blue-team-portfolio)

## Background

- **Education** — B.S. in Cybersecurity, Kennesaw State University
- **Credentials** — CompTIA Security+ · Google Cybersecurity Professional Certificate
- **Tools I use** — Linux, Windows, Active Directory, Python, PowerShell, Splunk, Wazuh and Wireshark

I’m interested in collaborating on open-source tools for network troubleshooting and threat detection. Outside of tech, I enjoy [photography and videography](https://instagram.com/ehny_b).
