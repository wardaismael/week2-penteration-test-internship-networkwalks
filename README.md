# NETWORKWALKS-warda-B082-WK2-PENETRATION-TESTING

**Week 2 – Footprinting, Reconnaissance & Network Scanning**

## 1. Project Overview

As part of my Ethical Hacking Internship at Networkwalks Academy, I worked on this Week 2 project to explore the early stages of penetration testing.

The project focused on two main areas: Footprinting & Reconnaissance and Network Scanning. I used different Kali Linux tools to collect domain-related information and used Zenmap to discover active devices on my local network.

This project gave me a chance to practise these concepts and understand how different tools are used during the initial stages of a security assessment.

## 2. Project Objectives

The main objectives of this project were to:
* Understand how footprinting and reconnaissance work.
* Collect publicly available information about a domain.
* Identify web technologies, server details, and WAF protection.
* Enumerate DNS records and mail servers.
* Perform network scanning to discover live hosts on a local network.
* Document findings clearly and professionally in a formal report.

## 3. Tools Used

* **Reconnaissance:** WHOIS, WhatWeb, Nslookup, Curl, Wafw00f, DNSRecon.
* **Network Scanning:** Zenmap (Nmap GUI).
* **Environment:** Kali Linux (VMware).

## 4. Project Tasks Completed

### 4.1 Task 1: Footprinting (networkwalks.com)
*   Ran **WHOIS** to gather domain registration details (Registrar: GoDaddy, Name Servers: HostGator).
*   Used **WhatWeb** to fingerprint technologies (Apache, WordPress 7.1.5, Bootstrap, jQuery).
*   Used **Nslookup** to resolve the domain IP address (192.232.216.135).
*   Ran **Curl -I** to inspect HTTP response headers and server information.
*   Used **Wafw00f** to detect the Web Application Firewall (ModSecurity - SpiderLabs).
*   Used **DNSRecon** to enumerate DNS records (SOA, NS, MX, TXT, and SRV records).

### 4.2 Task 2: Network Scanning (Local Lab)
*   Ran an **Intense Scan** using Zenmap on the local network (10.0.0.3/24).
*   Discovered 3 active hosts on the network: 10.0.0.1, 10.0.0.2, and 10.0.0.3.
*   Verified that other IP addresses in the range were down.

## 5. Risk Analysis & Findings

*   **Web Technology Exposure:** Identifying WordPress and plugin versions may help attackers find known vulnerabilities. (Medium Risk)
*   **DNS Infrastructure Exposure:** DNSRecon revealed detailed records and BIND versions. (Medium Risk)
*   **Server IP Identifiable:** The public IP address of the server is easily discoverable. (Low Risk)
*   **WAF Identifiable:** The WAF technology is detectable, revealing security design. (Low Risk)
*   **Live Hosts Visible:** Zenmap revealed active devices on the local network. (Low Risk)

*(Note: These are observations from information gathering only. No exploitation was performed.)*

## 6. Recommendations

*   Hide version details of CMS and plugins to prevent fingerprinting.
*   Keep WordPress, plugins, and server software updated.
*   Review DNS records and hide the DNS software version.
*   Enable DNSSEC for domain verification.
*   Keep the WAF (ModSecurity) active and tuned.
*   Perform regular internal network discovery to monitor unauthorized devices.

## 7. Repository Contents

*   `Report.pdf` - The full detailed penetration testing report (with screenshots).
*   `Letter_of_Authorization.pdf` - The signed authorization document for testing.
*   `/Screenshots` - Folder containing all terminal and Zenmap outputs.

## ⚠️ Disclaimer
All activities were performed within the authorized scope provided by Networkwalks. This repository is for educational and research purposes only.
