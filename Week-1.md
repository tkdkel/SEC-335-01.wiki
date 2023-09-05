# Intro to Eth. Hacking and Passive Recon

### Ethical Hacking
* [Code of ethics](https://www.eccouncil.org/code-of-ethics/)
* Penetration testing- defined as a legal and authorized attempt to locate and successfully exploit computer systems for the purpose of making those systems more secure

### Types of Security Assessments
* Vulnerability scanning
  * Identifies potential vulnerabilities
  * Identify and fix potential vulnerabilities
* Penetration Testing
  * Identifies and exploits vulnerabilities to verify
  * Identify and fix proven vulnerabilities
  * Not trying to evade detection
* Red Teaming
  * Attempts to evade detection
* Adversary Emulation
  * Attempts to emulate a specific adversary/threat

### Transparent vs Opaque Box Testing
* Transparent Box
  * AKA White Box, Open Box
  * Testers have knowledge of target systems/networks
  * Work with and/or get documentation from system administrators
* Opaque Box
  * AKA Black Box, Closed Box
  * Tests have no knowledge of target systems/networks
  * Simulate what an attacker would do

### Phases of Penetration Testing
* Reconnaissance
  * Identify potential targets
  * No interaction with environment yet!
* Scanning
  * Scan for live hosts (web applications, databases, etc.)
  * Identify potential vulnerabilities (misconfigurations, missing patches, password spraying)
* Exploitation
  * Attempt to exploit vulnerabilities found in scanning phase
* Post-Exploitation & Maintaining Access
  * Maintain persistence, pivot, escalate privileges
* Reporting
  * Difference between attackers and testers!

### Step 1 - Reconnaissance 
* Active vs Passive Recon
  * Passive - Open-Source Intelligence (OSINT), publicly available information
  * Active - interacting directly with the target - Need permission if going beyond public access
* Goals of Recon
  * Network Information (IPs, CIDR, Domains)
  * Systems (Server Names/IPs)
  * Web Applications
  * Security Tools (Firewalls, IDS/IPS, Endpoint Secuirty)
  * People (Leadership, Admins, Engineers, Developers, etc.)
  * Partners (Vendors, Hosting Providers)

### Passive Reconnaissance Sources
* Domain Registration
  * Internet Corporation for Assigned Names and Numbers (ICANN)
    * Domain Registration (contact names, addresses, nameserver info)
* IP Address Registration
  * Internet Assigned Numbers Authority (IANA) - Five regions
    * AfriNIC - Africa
    * APNIC - Asia/Pacfic
    * ARIN - North America
    * LACNIC - Latin America and Caribbean
    * RIPE - Europe, Middle East, Central Asia
* Google Dorking - [Offensive Security’s Google Hacking Database](https://www.exploit-db.com/google-hacking-database)
  * AKA Google Hacking
* Shodan – Search engine for servers

### Passive Reconnaissance Tools
* TheHarvester
  * Command line tool to query multiple search engines (also DNS stuff)
  * Included in Kali, but included version can have problems: when in doubt, pull it down from GitHub
* Netcraft
  * Provides technical reports on other websites
* Metagoofil
  * Kali utility that is designed for extracting metadata from public documents