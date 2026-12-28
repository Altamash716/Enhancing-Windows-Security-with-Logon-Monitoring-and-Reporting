
A hands-on Windows security monitoring project built in a controlled VMware lab using Windows Server 2022, PowerShell, Windows Security Event Logs, and Internet Information Services (IIS).
The project demonstrates how Windows auditing can be configured to capture security-relevant activity, how administrators can query selected events with PowerShell, 
And how event-log information can be presented through a browser-accessible HTML report.

Project Overview:

Organizations need visibility into authentication activity and actions performed on their Windows systems. Without appropriate auditing, administrators may have difficulty investigating successful logons, failed access attempts, process creation, and other security-relevant events.

In this project, I configured Windows Advanced Audit Policy settings, generated test activity using separate local user accounts, inspected Security event logs, and created a basic reporting workflow using PowerShell and IIS.

The project was completed for educational purposes in a virtualized lab. It is a foundational monitoring exercise, not a production-grade SIEM or an automated incident-response platform.

Objectives
- Configure Windows Advanced Audit Policies to record selected security events.
- Enable auditing for successful and failed activity in selected categories.
- Enable PowerShell script execution and module logging for lab observation.
- Generate test activity using a standard local user account.
- Review Windows Security logs through Event Viewer.
- Query selected security events with PowerShell.
- Publish an HTML representation of Security event-log information through IIS.
- Document the setup, monitoring workflow, and areas for improvement.

Tools and Technologies
Tool / Technology	Purpose
VMware Workstation	Runs the isolated Windows Server lab
Windows Server 2022	Host operating system used for the exercises
Local Group Policy Editor / MMC	Configures audit and PowerShell logging policies
Windows Advanced Audit Policy	Enables auditing across selected security categories
Windows Event Viewer	Reviews and filters Security event logs
PowerShell / PowerShell ISE	Queries event logs and automates reporting
IIS (Internet Information Services)	Hosts the generated HTML report locally

Implementation
1. Windows Audit Policy Configuration
Configured Advanced Audit Policy settings through the Local Group Policy Object using the Microsoft Management Console.

The project covers audit categories and subcategories including:
- Account Logon: Credential Validation and Other Account Logon Events
- Detailed Tracking: Process Creation
- Logon/Logoff: Logon, Logoff, Other Logon/Logoff Events, and Special Logon
- Object Access: File System and Registry
- Privilege Use: selected privilege-use categories
- System: Other System Events and System Integrity
- Global Object Access Auditing: File System and Registry auditing configuration
The selected audit policies were configured to record Success and Failure events where shown in the project procedure.


2. PowerShell Logging and Test Account
Enabled the PowerShell logging policies demonstrated in the lab:
- Turn on PowerShell Script Execution
- Turn on Module Logging
The project procedure configures module logging with a wildcard (*) to include all modules for the lab exercise.

A separate local user account named Rob was created to generate test activity. The user was used to perform actions such as signing in, running PowerShell commands, and launching an application. The Administrator account was then used to inspect the resulting logs.

Security note: The original lab guide selects an unrestricted script execution option. For safer practice, do not apply unrestricted execution settings broadly on production systems. Prefer a controlled policy, trusted scripts, and an isolated test environment.

3. Windows Security Event Log Monitoring
Used Event Viewer to inspect the Windows Security log and filter events by Event ID.

The project demonstrates queries for:
Event ID	Meaning	Project relevance
4624	Successful logon	Identifies successful account logons
4688	Process creation	Provides visibility into newly created processes

The guide also demonstrates filtering process-creation events by a searched account or name. Event ID 4688 is a process creation event, not a process termination event.

Important distinction: Windows Event ID 4625 represents a failed logon. Although failure auditing is enabled in the audit-policy configuration, the supplied project guide does not demonstrate a dedicated 4625 query or failed-logon analysis output. This is a useful extension to add and validate in the lab.
4. Web-Based Security Reporting with IIS
Installed the Web Server (IIS) role through Server Manager and used PowerShell to generate a report file in the IIS web root.

The report-generation procedure uses a 900-second sleep interval, which is equivalent to 15 minutes. The intended workflow is:
1. Read Windows Security event-log information.
2. Generate or refresh an HTML report.
3. Save the report under the IIS web root.
4. Access the report through a browser on the lab server.

Security Event IDs Worth Knowing
The following event IDs are relevant to the monitoring concepts in this project:
Event ID	Description
4624	An account successfully logged on
4625	An account failed to log on
4688	A new process was created

The project guide explicitly demonstrates 4624 and 4688. Event ID 4625 is included here as a relevant extension for a more complete failed-logon monitoring workflow, not as a completed result documented in the supplied guide.
Key Learning Outcomes
- Understanding Windows Advanced Audit Policy and security-event collection.
- Configuring local audit policies through Group Policy and MMC.
- Understanding the role of Windows Security Event Logs in investigations.
- Distinguishing successful logon events from process-creation events.
- Using PowerShell to query and filter Windows event logs.
- Understanding PowerShell script and module logging.
- Installing and using IIS to serve a locally generated report.
- Building a basic workflow from event collection to browser-based reporting.
- Recognizing the difference between periodic reporting and real-time alerting.

Limitations and Future Improvements
This project is a foundational lab implementation. The following enhancements would make it stronger:
- Add and validate a dedicated Event ID 4625 query for failed-logon monitoring.
- Improve the PowerShell scripts with structured output, error handling, and configurable time ranges.
- Filter reports to relevant event IDs instead of exporting the entire Security log.
- Add summary counts for successful and failed logons.
- Add timestamps, account names, source information where available, and process details to the report.
- Protect the report with appropriate IIS access controls. Do not expose Security logs publicly.
- Replace continuous polling with a more robust scheduled task or event-driven collection design.
- Add alerting for repeated failed logons and unusual activity.
- Consider forwarding events to a SIEM for centralized monitoring and correlation.
These are proposed improvements, not features claimed as completed in the original lab.
Project Report
The accompanying project report contains the step-by-step lab procedure and screenshots for:
- VMware and Windows Server 2022 setup
- Advanced Audit Policy configuration
- PowerShell logging configuration
- Test-user activity
- Event Viewer inspection
- PowerShell event queries
- IIS installation and HTML report access

Place the original PDF in docs/project-report.pdf when adding it to the repository.

Disclaimer
This project was performed in a simulated, controlled lab environment for educational purposes. The procedures and observations are limited to the supplied project guide. 
The project does not claim production deployment, threat detection accuracy, or prevention of security incidents. Test only on systems you own or are explicitly authorized to assess.


