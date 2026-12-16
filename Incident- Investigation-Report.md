SOC Incident Investigation-Suspected Brute Force Attack Using Splunk 
 
1. Executive Summary 

This Project demonstrates a SOC investigation of suspicious Windows authentication activity using Splunk Enterprise

The investigation focused on repeated failed login attempts by successful authentication. Windows Security Event logs were analyzed to identify suspicious behavior,correlate events,assess potential account compromise,and recommend appropriate incident response actions 

2. Lap Environment 

. SIEM: Splunk Enterprise
. Operation System: Windows 10 and Widows server 
. Virtualization: Oracle VirtualBox
. Log Collection: Splunk Universal Forwarder 
. Data Source: Windows Security Event Logs 
. Investigation Tool: Splunk Search Processing language(SPL)

3. Investigation Objectives 

. Detect repeated failed login attempts. 

. Identify affected user account 
. Investigate source IP addresses 
. Analyze successful authentication events.
. Investigate special privilege assignments.
. Analyze process creation events.
. perform event correlation.
. classify incident severity. 
. Recommend incident response action.

4. Incident Details

- Incident Type: Suspected Brute Force

- Target Account: SOC-Test

- Source IP: 192.168.68.21

- Logon Type: 3 – Network

- Investigation Date: December 2026

- Initial Severity: Medium

- Compromise Status: Not Confirmed

## 5. Windows Security Event IDs

- Event ID 4625: Failed Logon

- Event ID 4624: Successful Logon

- Event ID 4672: Special Privileges Assigned to New Logon

- Event ID 4688: New Process Created

## 6. Investigation Methodology

### 6.1 Failed Login Analysis

Repeated failed authentication attempts were investigated to identify affected accounts, authentication patterns, source IP addresses, and failure reasons.

### 6.2 Source IP Analysis

The source IP address was identified as 192.168.68.21, associated with an internal Windows workstation in the lab environment.

### 6.3 Successful Login Analysis

Two successful network authentication events were identified for the SOC-Test account.

### 6.4 Privilege Analysis

No special privilege assignment events were identified for the two investigated SOC-Test logon sessions within the available logs.

### 6.5 Process Creation Analysis

No process creation events were identified for the two investigated SOC-Test logon sessions.

Additional SYSTEM process creation events were examined, including:

- lsass.exe

- services.exe

- winlogon.exe

- wininit.exe

- csrss.exe

- smss.exe

The observed process activity was consistent with normal Windows startup behavior.

### 6.6 Event Correlation

Authentication events were correlated using timestamps, account names, source IP addresses, and available logon session identifiers.

Repeated failed authentication attempts followed by successful logins were observed.

## 7. Incident Timeline

Date: December 10, 2026

- 04:18 – 04:20: Multiple failed login attempts.

- 04:24: Successful login.

- 04:27 – 04:29: Multiple failed login attempts.

- 04:30: Successful login.

This pattern may indicate a successful brute-force attempt. However, legitimate user authentication errors remain a possible explanation.

## 8. Incident Classification

Initial Severity: Medium

The initial classification was based on:

- Repeated authentication failures.

- Successful authentication following failed attempts.

- Identical source IP address.

- No observed special privilege assignments associated with the investigated sessions.

- No observed process creation events associated with the investigated sessions.

User verification is required before confirming unauthorized access.

## 9. Incident Response

### Initial Response

Contact the account owner through a trusted communication channel to verify the authentication activity.

### Simulated Escalation Scenario

For training purposes, the account owner was assumed to deny performing the authentication attempts.

Under this hypothetical scenario, the incident severity was elevated from Medium to High.

### Recommended Response Actions

1. Escalate the incident to SOC Tier 2.

2. Preserve security logs and investigation evidence.

3. Temporarily disable the affected account and revoke active sessions where possible.

4. Block the suspicious source IP or isolate the source workstation when appropriate.

5. Reset the affected account password.

6. Monitor for additional suspicious activity.

7. Document investigation findings and response actions.

These actions were proposed as part of the simulated incident response exercise and were not executed.

## 10. Conclusion

The investigation identified suspicious authentication behavior involving repeated failed login attempts followed by successful authentication.

Although the observed activity was consistent with a possible successful brute-force attempt, the available evidence was insufficient to confirm account compromise.

This project demonstrates practical SOC investigation skills, including log analysis, event correlation, incident classification, and incident response planning using Splunk Enterprise.

## 11. Skills Demonstrated

- Security Information and Event Management (SIEM)

- Splunk SPL

- Windows Security Log Analysis

- Brute Force Detection

- Authentication Analysis

- Event Correlation

- Timeline Analysis

- Privilege Analysis

- Process Creation Analysis

- Incident Classification

- Incident Response

- Security Documentation

## 12. Investigation Evidence

Screenshots and SPL queries will be added to support the investigation findings.