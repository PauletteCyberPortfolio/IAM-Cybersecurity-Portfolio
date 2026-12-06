# Network Intrusion Detection and Security Alert Analysis

## Lab Overview

This hands-on cybersecurity lab demonstrates network traffic monitoring, packet capture analysis, intrusion detection, and security alert investigation within an authorized virtual lab environment.

The exercise involved generating network scanning activity, capturing network traffic using Wireshark, importing packet capture data into Security Onion, and examining security alerts associated with potentially suspicious network activity.

## Lab Objectives

- Capture and examine network traffic.
- Identify network scanning activity.
- Export network traffic into a PCAP file.
- Import captured traffic into Security Onion.
- Review network-based and host-based security alerts.
- Examine security alert severity levels.
- Investigate individual intrusion detection alerts.
- Understand the importance of alert validation and prioritization.

## Tools and Technologies Used

- Kali Linux
- Ubuntu Linux
- Wireshark
- Nmap
- Security Onion
- Suricata
- Zeek
- OSSEC
- pfSense
- PCAP files

## Security Concepts

**Network-Based Intrusion Detection System (NIDS):** Monitors network traffic to identify potentially suspicious or malicious activity.

**Host-Based Intrusion Detection System (HIDS):** Monitors activity on individual systems, including system events, logs, and configuration changes.

**Packet Capture (PCAP):** Records network packets for analysis, troubleshooting, and security investigations.

**Network Reconnaissance:** The process of gathering information about network hosts, ports, and services.

**Alert Triage:** Reviewing, validating, and prioritizing security alerts based on their severity, context, and potential impact.

**Security Monitoring:** Observing network and system activity to identify potential security threats.

## Lab Workflow

1. Generated authorized network scanning activity using Nmap.
2. Captured network traffic using Wireshark.
3. Exported the captured traffic into a PCAP file.
4. Imported the PCAP file into Security Onion.
5. Reviewed grouped security alerts and severity classifications.
6. Examined the details of an individual intrusion detection alert.

## Lab Screenshots and Technical Findings

### Step 1: Network Traffic Capture and Analysis

![Network Traffic Analysis](screenshots/01-network-traffic-analysis.webp)

Wireshark was used to capture network traffic while Nmap performed an authorized network scan.

The captured traffic included TCP and DNS activity, source and destination IP addresses, protocol information, and packet-level details.

The Nmap output also displayed service detection and certificate information.

**Key findings:**

- Captured 15,608 packets at the time of the screenshot.
- Observed TCP and DNS network traffic.
- Identified source and destination IP addresses.
- Examined network service and certificate information.

### Step 2: Exporting Captured Network Traffic

![PCAP Export](screenshots/02-pcap-export.webp)

The captured network traffic was prepared for export into a PCAP file named `scan.pcap`.

At the time of export, Wireshark displayed 15,661 captured packets.

Saving captured network traffic allows security analysts to preserve network evidence and perform additional analysis using other security tools.

### Step 3: Importing Network Traffic into Security Onion

![PCAP Import](screenshots/03-pcap-import.webp)

The PCAP file was imported into Security Onion for further analysis.

The terminal output confirmed that the traffic was analyzed using Zeek and that the import process completed successfully.

This demonstrated how captured network traffic can be transferred into a centralized security monitoring platform for investigation.

### Step 4: Security Alert Overview

![Security Alert Overview](screenshots/04-security-alert-overview.webp)

The Security Onion Alerts interface displayed 131 results at the time of review.

Alerts were grouped by rule name, detection module, and severity level.

The dashboard displayed both network-based alerts from Suricata and host-based events from OSSEC.

#### Observed Security Alerts

| Alert Description | Count | Severity |
| --- | ---: | --- |
| Possible Nmap User-Agent Observed | 29 | High |
| Nmap Scripting Engine User-Agent Detected | 29 | High |
| Suspicious inbound traffic to MySQL port 3306 | 10 | Medium |
| Suspicious inbound traffic to PostgreSQL port 5432 | 9 | Medium |
| Suspicious inbound traffic to Oracle SQL port 1521 | 9 | Medium |
| Suspicious inbound traffic to MSSQL port 1433 | 9 | Medium |
| System Audit Event | 7 | Low |
| Listened Ports Status Changed | 5 | Low |
| Python SimpleHTTP Server Banner | 4 | Low |
| Potential VNC Scan | 3 | Medium |

These alerts demonstrate how intrusion detection systems identify different types of network and system activity.

An alert alone does not confirm a successful attack or system compromise. Additional investigation is necessary to determine the legitimacy and potential impact of the activity.

### Step 5: Individual Intrusion Alert Investigation

![Intrusion Alert Analysis](screenshots/05-intrusion-alert-analysis.webp)

An individual high-severity alert associated with possible Nmap scanning activity was examined in Security Onion.

#### Alert Details

| Field | Observed Value |
| --- | --- |
| Alert Name | ET SCAN Possible Nmap User-Agent Observed |
| Severity | High |
| Source IP Address | 203.0.113.2 |
| Source Port | 45724 |
| Destination IP Address | 172.16.1.10 |
| Destination Port | 80 |
| Event Category | Network |
| Event Dataset | Alert |
| Detection Module | Suricata |
| Matching Results | 29 |

The alert indicated possible network reconnaissance activity within the controlled lab environment.

Reviewing individual alert details demonstrated how security analysts can identify the source and destination of suspicious traffic, examine associated network services, and determine whether further investigation is necessary.

## Lessons Learned

### Network Traffic Analysis

Through this lab, I gained a better understanding of how Wireshark and Nmap can work together to identify network activity, examine IP addresses, discover services, and investigate potentially suspicious behavior.

I learned how monitoring network traffic can provide valuable information when determining the source and nature of suspicious activity and identifying appropriate containment measures.

### Intrusion Detection and Alert Prioritization

Using Security Onion helped me understand the importance of prioritizing security alerts based on their severity.

Although high-severity alerts require greater urgency, I believe all alert levels deserve attention because lower-severity events may contribute to a larger security incident.

I also learned the importance of validating potential threats and taking appropriate precautions during an investigation to avoid worsening the situation or disrupting legitimate operations.

## Healthcare Cybersecurity and IAM Connection

In a healthcare environment, unauthorized network scanning would be a significant security concern because it could indicate an attempt to identify systems containing sensitive patient information.

As part of an investigation, I would:

- Identify the source of the suspicious network activity.
- Determine whether the individual or device was authorized.
- Identify potentially affected systems and resources.
- Review authentication records and access permissions.
- Determine whether sensitive patient information may have been exposed.
- Coordinate appropriate containment measures.
- Recommend preventive controls to reduce the likelihood of recurrence.

This exercise reinforced the importance of combining network monitoring, identity verification, access control, and incident response to protect sensitive healthcare information.

## Challenges Encountered

One challenge I encountered involved navigating Security Onion and organizing security events within the appropriate areas of the platform.

Some information appeared differently than I anticipated, which made portions of the investigation process more challenging.

Although I was unable to complete every portion of the exercise, I successfully captured network traffic, imported packet capture data into Security Onion, reviewed security alerts, and examined individual alert details.

This experience identified an opportunity for continued practice with Security Onion, particularly in alert investigation, event organization, and case management.

## Skills Demonstrated

- Network traffic monitoring
- Packet capture analysis
- Network reconnaissance awareness
- PCAP export and import
- Security Onion navigation
- Intrusion detection alert review
- Security alert prioritization
- Source and destination IP identification
- Network protocol identification
- Security event investigation
- Technical documentation
- Healthcare cybersecurity risk awareness

## Future Learning Objectives

- Continue practicing Security Onion alert investigation.
- Develop additional experience with security case management.
- Explore event correlation and threat hunting.
- Practice distinguishing legitimate activity from malicious activity.
- Strengthen incident containment and remediation skills.
- Explore the relationship between network security events and identity-based threats.

## Conclusion

This lab strengthened my understanding of network security monitoring, intrusion detection systems, and the importance of investigating suspicious activity.

It also demonstrated how multiple security tools can work together to provide greater visibility into network activity and support informed cybersecurity decisions.

As I continue developing my skills in cybersecurity and Identity and Access Management, I recognize the importance of combining technical monitoring capabilities with effective access controls to protect organizational systems and sensitive information.

## Disclaimer

All network scanning, packet capture, and security monitoring activities were conducted within an authorized, controlled virtual lab environment for educational purposes.

Screenshots have been sanitized to remove unnecessary lab environment identifiers.

---

**Lead with integrity. Learn with purpose. Protect with intention.**
