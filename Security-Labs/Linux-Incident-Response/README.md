
# Linux Incident Response – Volatile Evidence Collection and Log Analysis

## Project Overview

This project demonstrates practical incident response procedures within an authorized, isolated virtual lab environment. The investigation focused on collecting system evidence, reviewing Linux authentication logs, examining login history, and understanding the importance of preserving volatile data during a security incident.

## Project Objectives

- Verify the identity and working directory of an established remote shell session.
- Collect system and network information for incident investigation.
- Create and review an incident investigation report.
- Examine Linux authentication logs.
- Review failed login records and login history.
- Understand the relationship between incident response and Identity and Access Management (IAM).

## Tools and Technologies

- Kali Linux
- Ubuntu Linux
- pfSense
- Linux Command-Line Interface (CLI)
- Linux Authentication Logs
- Linux System and Network Utilities

## Skills Demonstrated

- Incident Response
- Linux Administration
- Volatile Data Collection
- Evidence Preservation
- Authentication Log Analysis
- Network Information Gathering
- Security Investigation
- Technical Documentation
- Identity and Access Management

## Lab Environment

All activities were performed within an authorized, isolated virtual lab environment designed for cybersecurity education and practical skills development.

## Investigation Process

### 1. Session Verification

Verified the user identity and working directory of an established remote shell session. This provided information about the account context and access level within the simulated compromised system.

![Session Verification](screenshots/01-session-verification.webp)

### 2. Investigation Report Creation

Created an investigation report to organize collected system information and support incident response documentation.

![Investigation Report](screenshots/02-investigation-report.webp)

### 3. System and Volatile Data Collection

Collected system and network information to support the investigation, including:

- System timestamps
- Operating system information
- Hostname
- Network interface information
- Network connection information
- Running processes
- Routing information

This information can help incident responders understand the state of a system during a security incident.

![System Evidence Collection](screenshots/03-volatile-data-collection.webp)

### 4. Authentication Log Analysis

Reviewed Linux authentication logs to examine account and session activity.

Authentication logs can assist investigators in identifying suspicious authentication behavior, establishing timelines, and investigating potential unauthorized access.

![Authentication Log Analysis](screenshots/04-authentication-log.webp)

### 5. Failed Login Review

Reviewed failed login records to identify potential unsuccessful authentication attempts.

No failed login entries were displayed in the reviewed output. This does not establish that unauthorized authentication attempts never occurred.

![Failed Login Review](screenshots/05-failed-login-review.webp)

### 6. Login History Review

Examined login history to identify user sessions and system activity. Login history can help investigators establish patterns of account usage and identify activity that may require further investigation.

![Login History](screenshots/06-login-history.webp)

## Key Findings

- The established shell session operated under the sysadmin account rather than the root account.
- System and network information was collected to support incident investigation.
- Authentication logs displayed session-related activity.
- No failed login entries were displayed in the reviewed failed login output.
- Login history provided information about user sessions and system reboots.

## Challenges and Troubleshooting

The lab was completed successfully without technical issues. All commands executed as expected, and I was able to collect system evidence and review authentication and login records.

## Lessons Learned

I learned the importance of collecting volatile data before shutting down or restarting a compromised system. Collecting this information allows incident responders to preserve evidence, establish a timeline of events, identify suspicious activity, and investigate potential causes of an incident.

Prematurely shutting down or restarting a system could result in critical evidence being lost or altered, making it more difficult to determine what occurred. Therefore, collecting available evidence while the system is still running, when safe and appropriate, is essential to supporting an effective investigation.

## Connection to Identity and Access Management (IAM)

As an IAM Analyst, I would review authentication logs, failed login attempts, and login history to identify activity that differs from an employee's normal login behavior. For example, authentication attempts originating from unfamiliar locations, devices, or IP addresses could indicate a potential account compromise and warrant further investigation.

If unauthorized access were confirmed, I would follow the organization's incident response procedures to secure the account. This could include verifying the employee's identity, resetting compromised credentials, revoking active sessions, and reviewing or re-registering multifactor authentication methods.

This lab reinforced my understanding of how authentication logs and login records can support identity-related investigations, protect user accounts, and reduce the risk of unauthorized access within an organization.

## Security+ Concepts Reinforced

- Incident Response
- Order of Volatility
- Digital Evidence Preservation
- Log Analysis
- Authentication and Authorization
- Indicators of Compromise
- Account Compromise Remediation
- Least Privilege

## Conclusion

This project strengthened my understanding of Linux incident response, evidence collection, and authentication log analysis. It also demonstrated how incident response procedures and identity security practices work together to support the protection of organizational systems and user accounts.

## Disclaimer

This project was completed strictly for educational and professional development purposes within an authorized virtual lab environment.
