SOC Incident Investigation Using Splunk

Project Overview

A hands-on SOC investigation project focused on detecting and analyzing suspected brute-force authentication activity using Splunk Enterprise and Windows Security Event Logs.

Lab Environment

* Splunk Enterprise
* Splunk Universal Forwarder
* Windows 10
* Windows Server
* Oracle VirtualBox

Investigation Workflow

* Failed Login Analysis
* Source IP Analysis
* Successful Login Analysis
* Privilege Analysis
* Process Creation Analysis
* Session Analysis
* Event Correlation
* Incident Classification
* Incident Response Planning

Key Findings

* Repeated failed authentication attempts targeting SOC-Test.
* Two successful network logins following repeated failures.
* Authentication activity originating from 192.168.68.21.
* No matching special privilege or process creation events for the investigated sessions within the available logs.
* Initial severity classified as Medium.
* Account compromise was not confirmed.

## Investigation Documentation

- [Incident Investigation Report](Incident-%20Investigation-Report.md)
- [SPL Investigation Queries](Investigation-Queries.md)
## Investigation Evidence

### Failed Login Analysis

![Failed Logins](Screenshots/01-Failed-Logins.Png)

![Failed Logins Part 2](Screenshots/02-Failed-Logins2.png)

### Source IP Analysis

![Source IP](Screenshots/03-Source-IP.png)

### Successful Login Analysis

![Successful Logins](Screenshots/04-Successful-Logins.Png)

### Privilege Analysis

![Privilege Analysis](Screenshots/05-Privilege-Analysis.Png)

### Process Creation Analysis

![Process Analysis](Screenshots/06-Process-Analysis.Png)

### Session Analysis

![Session Analysis](Screenshots/07-Session_Analysis.png)

### Event Correlation

![Event Correlation](Screenshots/08-Event-Correlation.png

Skills Demonstrated

* SIEM
* Splunk SPL
* Security Monitoring
* Windows Event Log Analysis
* Threat Detection
* Event Correlation
* SOC Investigation
* Incident Response Planning

Disclaimer

This project was conducted in a controlled cybersecurity lab for educational purposes. Incident response actions were simulated and not executed.
