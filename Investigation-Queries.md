\# Splunk SOC Investigation – SPL Queries



\## 1. Failed Login Analysis



Purpose:



Identify failed authentication attempts targeting SOC-Test.



spl



index=\* sourcetype="WinEventLog:Security" EventCode=4625 Account\_Name="SOC-Test"



| table \_time Account\_Name Source\_Network\_Address Logon\_Type host



| sort 0 \_time







Finding:



Repeated failed authentication attempts were observed.



\## 2. Source IP Analysis



Purpose:



Identify accounts associated with failed authentication attempts from the same source IP.



spl



index=\* sourcetype="WinEventLog:Security" EventCode=4625



| where Source\_Network\_Address="192.168.68.21"



| eval target\_account=mvindex(Account\_Name,-1)



| stats count as failed\_attempts by target\_account



| sort -failed\_attempts







Finding:



The source IP was associated with an internal Windows workstation.



\## 3. Successful Login Analysis



Purpose:



Identify successful authentication events for SOC-Test.



spl



index=\* sourcetype="WinEventLog:Security" EventCode=4624 Account\_Name="SOC-Test"



| table \_time Account\_Name Logon\_ID Logon\_Type Source\_Network\_Address host







Finding:



Two successful network logins were observed on December 10, 2026.



\## 4. Privilege Analysis



Purpose:



Investigate special privilege assignments associated with the target account.



spl



index=\* sourcetype="WinEventLog:Security" EventCode=4672 Account\_Name="SOC-Test"



| table \_time Account\_Name Logon\_ID host



| sort 0 \_time







Finding:



No matching privilege assignment events were observed within the investigated time range.



\## 5. Process Creation Analysis



Purpose:



Investigate process creation activity on the monitored Windows system.



spl



index=\* sourcetype="WinEventLog:Security" EventCode=4688



| table \_time Account\_Name New\_Process\_Name Creator\_Process\_Name



| sort 0 \_time







Finding:



Several Windows system processes were identified. Their observed activity was consistent with normal Windows startup behavior.



\## 6. Session-Based Investigation



Purpose:



Search for privilege assignments and process creation events associated with the investigated logon sessions.



spl



index=\* sourcetype="WinEventLog:Security" (EventCode=4672 OR EventCode=4688) ("0x1F5220" OR "0x1D1213")



| table \_time EventCode Account\_Name Logon\_ID New\_Process\_Name host



| sort 0 \_time







Finding:



No matching events were returned within the investigated time range.



\## 7. Event Correlation



Purpose:



Identify failed authentication attempts followed by successful authentication.



spl



index=\* sourcetype="WinEventLog:Security" (EventCode=4624 OR EventCode=4625) Account\_Name="SOC-Test"



| where Source\_Network\_Address="192.168.68.21"



| table \_time EventCode Account\_Name Source\_Network\_Address



| sort 0 \_time







Finding:



Repeated failed login attempts were followed by two successful authentication events from the same source IP.



\## 8. Investigation Limitations



\- Findings are limited to the collected logs and selected time ranges.



\- Account\_Name and Logon\_ID may contain multiple values.



\- Session identifiers must be validated against the original event fields.



\- Missing events do not prove that an activity did not occur.



\- Successful authentication does not confirm account compromise.



\## 9. Final Assessment



Initial Severity: Medium



Incident Type: Suspected Brute Force



Compromise Status: Not Confirmed



User verification and further investigation are required.

