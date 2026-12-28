# Lab: Analyzing Windows Sysmon Events for Security Incidents

![Windows](https://img.shields.io/badge/OS-Windows_10%2F11-0078D4?logo=windows)
![Sysmon](https://img.shields.io/badge/Tool-Microsoft_Sysmon-005A9C)
![PowerShell](https://img.shields.io/badge/Scripting-PowerShell-5391FE?logo=powershell)
![Level](https://img.shields.io/badge/Level-Beginner--Intermediate-success)
![Project](https://img.shields.io/badge/Type-Endpoint_Security_Monitoring-blue)

## 1. Introduction

Endpoint monitoring is an important part of cybersecurity. Windows computers continuously generate system activity involving process execution, network connections, file operations, registry modifications, and other operating system activities.

Monitoring these activities helps system administrators and security analysts identify unusual behavior, investigate suspicious processes, and understand potential security incidents.

**Microsoft Sysmon (System Monitor)** is a Windows system service and device driver from the Microsoft Sysinternals suite. It monitors system activity and records detailed events in the Windows Event Log.

Unlike basic Windows event logging, Sysmon provides additional information that can help analysts investigate endpoint activity, including:

- Process creation and execution details.
- Parent-child process relationships.
- Process command-line arguments.
- Network connections.
- File creation and modification activity.
- DLL and executable image loading.
- Registry modifications.
- DNS queries.
- Process termination.

Sysmon does not independently determine whether an event is malicious. It generates telemetry that security analysts can investigate using Event Viewer, PowerShell, and security monitoring platforms.

In this lab, we will install Sysmon, configure event collection, generate controlled system activity, and investigate the resulting events.

By completing this project, students will understand how Sysmon supports endpoint detection, threat hunting, and security incident investigation.

## 2. Project Objectives

The primary objectives are:

1. Understand the purpose and architecture of Microsoft Sysmon.
2. Install Sysmon on a Windows endpoint.
3. Configure Sysmon using an XML configuration file.
4. Verify Sysmon service and event collection.
5. Analyze process creation events (Event ID 1).
6. Investigate network connection events (Event ID 3).
7. Examine file creation events (Event ID 11).
8. Investigate image load events (Event ID 7).
9. Use PowerShell to retrieve and filter Sysmon events.
10. Understand parent-child process relationships.
11. Identify suspicious endpoint activity and investigate its context.
12. Understand how Sysmon contributes to a broader security monitoring solution.

## 3. Lab Environment and Tools

### 3.1 Lab Setup

| Component | Description |
|---|---|
| Operating System | Windows 10 or Windows 11 |
| Virtualization | VMware Workstation, Hyper-V, or VirtualBox (recommended) |
| Monitoring Tool | Microsoft Sysmon |
| Configuration | SwiftOnSecurity Sysmon Configuration |
| Log Analysis | Windows Event Viewer |
| Scripting | Windows PowerShell |
| Administrative Access | Local Administrator |
| Internet Connection | Required for downloading Sysmon and its configuration |

**Recommendation:** Perform this exercise inside a Windows virtual machine. Take a VM snapshot before making system-level changes.

### 3.2 Tools Required

| Tool | Purpose | Official Resource |
|---|---|---|
| Microsoft Sysmon | Endpoint activity monitoring | [Sysinternals Sysmon](https://learn.microsoft.com/en-us/sysinternals/downloads/sysmon) |
| Event Viewer | Reviewing Windows event logs | Included with Windows |
| PowerShell | Searching and analyzing event records | Included with Windows |
| Sysmon Configuration | Defining event collection rules | [SwiftOnSecurity Sysmon Configuration](https://github.com/SwiftOnSecurity/sysmon-config) |
| Windows Terminal or Command Prompt | Running administrative commands | Included with Windows |

### 3.3 Sysmon Architecture

```mermaid
flowchart TD
    A[Windows Endpoint Activity] --> B[Sysmon Driver]
    B --> C[Sysmon Service]
    C --> D[Sysmon Event Processing]
    D --> E[Windows Event Log]
    E --> F[Event Viewer]
    E --> G[PowerShell]
    G --> H[Security Investigation]
    F --> H
    H --> I[Incident Analysis and Response]
```

### 3.4 How Sysmon Works

1. The Sysmon driver monitors selected operating system activity.
2. The Sysmon service processes the collected telemetry.
3. Sysmon applies configured event filtering rules.
4. Relevant events are written to the Sysmon Operational event log.
5. Security analysts investigate these events using Event Viewer or PowerShell.
6. Findings can be correlated with other Windows logs and security monitoring platforms.

**Important:** Sysmon is a telemetry collection tool. It does not block malicious activity, independently classify events as malicious, or replace antivirus, endpoint detection and response (EDR), or Windows Security auditing.

## 4. Understanding Important Sysmon Event IDs

Before starting the practical exercises, understand the Sysmon Event IDs that will be investigated.

| Event ID | Event Name | Description | Security Investigation Use |
|---|---|---|---|
| 1 | Process Create | Records process creation. | Investigate suspicious executable launches and process relationships. |
| 2 | File Creation Time Changed | Records changes to file creation timestamps. | Investigate timestamp manipulation. |
| 3 | Network Connect | Records TCP/UDP network connections. | Investigate unexpected network communication. |
| 5 | Process Terminated | Records process termination. | Reconstruct process activity. |
| 6 | Driver Loaded | Records driver loading. | Investigate unexpected driver activity. |
| 7 | Image Loaded | Records module and DLL loading. | Investigate unusual module loading. |
| 8 | CreateRemoteThread | Records remote thread creation. | Investigate possible process injection behavior. |
| 10 | Process Access | Records one process accessing another process. | Investigate unusual process access. |
| 11 | File Create | Records file creation or overwrite activity. | Investigate suspicious file drops and staging. |
| 12 | Registry Object Created or Deleted | Records selected registry object creation or deletion. | Investigate registry changes. |
| 13 | Registry Value Set | Records registry value modifications. | Investigate configuration and persistence changes. |
| 14 | Registry Object Renamed | Records registry key or value renaming. | Investigate registry manipulation. |
| 15 | File Create Stream Hash | Records named file streams. | Investigate alternate data streams. |
| 22 | DNS Query | Records DNS queries. | Investigate suspicious domain lookups. |
| 23 | File Delete Archived | Records file deletion and archives the deleted file. | Investigate file deletion activity. |
| 25 | Process Tampering | Records selected process image changes. | Investigate potential process tampering. |
| 26 | File Delete Detected | Records file deletion without archiving the deleted file. | Investigate deletion activity. |

**Note:** Event IDs are only generated when the corresponding event type is enabled by the active Sysmon configuration. Some events also depend on Windows version, activity, and filtering rules.

Event ID 7 can generate a large volume of data. Event ID 3 and other network-related events may also be filtered out by some configurations.

For detailed event definitions, refer to the [Microsoft Sysmon Events documentation](https://learn.microsoft.com/en-us/windows/security/operating-system-security/sysmon/sysmon-events).

## 5. Practical Exercises

### Exercise 1: Downloading and Installing Sysmon

**Objective:** Download Sysmon from Microsoft and install it on the Windows endpoint.

#### Step 1: Download Sysmon

Open the official Microsoft Sysinternals download page:

https://learn.microsoft.com/en-us/sysinternals/downloads/sysmon

Download the Sysmon package.

#### Step 2: Extract the Downloaded Files

1. Open the downloaded ZIP file.
2. Extract its contents.
3. Create a directory:

```powershell
New-Item -Path "C:\Sysmon" -ItemType Directory -Force
```

4. Copy the extracted Sysmon files into:

```text
C:\Sysmon
```

The directory should contain the Sysmon executable files, including the appropriate executable for the system architecture.

#### Step 3: Open PowerShell as Administrator

1. Open the Start menu.
2. Search for PowerShell.
3. Right-click Windows PowerShell.
4. Select **Run as administrator**.

Navigate to the Sysmon directory:

```powershell
Set-Location C:\Sysmon
```

#### Step 4: Check for an Existing Sysmon Installation

Run:

```powershell
Get-Service -Name 'Sysmon*' -ErrorAction SilentlyContinue
```

If an existing Sysmon service is present, investigate its installation and configuration before proceeding.

Do not install another standalone Sysmon instance over an existing installation.

#### Step 5: Check the Sysmon Version

```powershell
.\Sysmon64.exe -?
```

Use the executable supplied in the downloaded package. The filename can vary by package version and architecture.

#### Step 6: Install Sysmon

For a basic installation without a custom configuration:

```powershell
.\Sysmon64.exe -accepteula -i
```

This installs the Sysmon service and driver using default settings.

For this lab, we will subsequently apply a more useful configuration file.

#### Step 7: Verify the Sysmon Service

```powershell
Get-Service -Name 'Sysmon*'
```

You should see a Sysmon service in the output.

**Expected Outcome:**

- Sysmon downloaded from Microsoft.
- Installation directory created.
- Sysmon service and driver installed.
- Sysmon service visible in Windows.
- No duplicate or conflicting Sysmon installation.

### Exercise 2: Configuring Sysmon with an XML Configuration File

**Objective:** Configure Sysmon to collect useful endpoint security telemetry.

Sysmon uses XML configuration files to determine which event types are collected and which events are excluded.

A configuration file helps control event volume and ensures that the monitoring environment collects the telemetry required for investigation.

#### Step 1: Download the SwiftOnSecurity Configuration

Open the following GitHub repository:

https://github.com/SwiftOnSecurity/sysmon-config

Download the configuration file:

```text
sysmonconfig-export.xml
```

Place the file in:

```text
C:\Sysmon\sysmonconfig-export.xml
```

#### Step 2: Understand the Configuration

The SwiftOnSecurity configuration is a community-maintained starting point for Sysmon monitoring.

It contains filtering rules and explanations for different event categories.

Before using it in a production environment, review the configuration and test it against the applications and software installed on your systems.

Different configurations can produce different event volumes and visibility.

#### Step 3: Apply the Configuration

Open PowerShell as Administrator and run:

```powershell
Set-Location C:\Sysmon
```

Apply the configuration:

```powershell
.\Sysmon64.exe -c .\sysmonconfig-export.xml
```

This updates the configuration of an existing Sysmon installation.

If Sysmon has not yet been installed, you can install it directly with the configuration:

```powershell
.\Sysmon64.exe -accepteula -i .\sysmonconfig-export.xml
```

Use one installation method rather than running both installation commands unnecessarily.

#### Step 4: Verify the Active Configuration

Run:

```powershell
.\Sysmon64.exe -c
```

This displays the currently active Sysmon configuration.

You can also inspect the available configuration schema:

```powershell
.\Sysmon64.exe -s
```

#### Step 5: Verify the Configuration in Event Viewer

1. Open Event Viewer.
2. Navigate to:

```text
Applications and Services Logs
    └── Microsoft
        └── Windows
            └── Sysmon
                └── Operational
```

3. Review recent events.
4. Confirm that Sysmon is generating event records.

**Expected Outcome:**

- Sysmon configuration downloaded.
- XML configuration applied successfully.
- Active configuration verified.
- Sysmon Operational event log populated.

**Important:** A configuration update does not require a system reboot. Sysmon applies configuration changes dynamically.

### Exercise 3: Verifying Sysmon Events in Event Viewer

**Objective:** Confirm that Sysmon is collecting endpoint activity and understand how to inspect individual event records.

#### Step 1: Open Event Viewer

Press:

```text
Windows + R
```

Enter:

```text
eventvwr.msc
```

Press Enter.

#### Step 2: Navigate to the Sysmon Operational Log

Expand:

```text
Applications and Services Logs
    └── Microsoft
        └── Windows
            └── Sysmon
                └── Operational
```

Select **Operational**.

#### Step 3: Review Recent Events

The event list should display records generated by Sysmon.

Depending on your system activity and configuration, you may see:

- Process creation events.
- Network connection events.
- File creation events.
- DNS query events.
- Registry activity.

#### Step 4: Inspect an Event

Double-click any event.

Review the General and Details tabs.

The General tab provides a readable event summary.

The Details tab provides additional structured event information.

Important fields can include:

| Field | Description |
|---|---|
| UtcTime | Event timestamp in UTC. |
| ProcessGuid | Unique identifier associated with a process instance. |
| ProcessId | Process identifier. |
| Image | Executable path. |
| User | Account associated with the activity. |
| Computer | Endpoint that generated the event. |
| RuleName | Configuration rule associated with the event, when available. |

The available fields vary depending on the event type.

#### Step 5: Filter Events by Event ID

In Event Viewer:

1. Select the Sysmon Operational log.
2. Select **Filter Current Log**.
3. Enter the required Event ID.
4. Select OK.

For example, enter:

```text
1
```

This filters the event list to process creation events.

Repeat the process for Event IDs 3, 7, and 11.

**Expected Outcome:**

- Sysmon Operational log located.
- Recent Sysmon events reviewed.
- Event details inspected.
- Event filtering performed successfully.

### Exercise 4: Analyzing Process Creation Events (Event ID 1)

**Objective:** Investigate process creation activity and identify unusual parent-child process relationships.

Process creation events are among the most valuable Sysmon records for endpoint investigations.

Event ID 1 provides information about a newly created process, including its executable path, command line, parent process, user context, and process hashes.

#### Step 1: Filter Event ID 1

Open Event Viewer and navigate to:

```text
Microsoft-Windows-Sysmon/Operational
```

Filter the log using:

```text
Event ID: 1
```

#### Step 2: Review Important Fields

| Field | Description |
|---|---|
| UtcTime | Time when the process was created. |
| Image | Full executable path. |
| CommandLine | Command-line arguments used to start the process. |
| ProcessId | Process identifier. |
| ProcessGuid | Unique process identifier. |
| ParentImage | Parent executable path. |
| ParentProcessId | Parent process identifier. |
| ParentCommandLine | Parent process command line. |
| User | User account associated with the process. |
| Hashes | Available file hashes. |
| IntegrityLevel | Process integrity level. |

#### Step 3: Generate a Controlled Process Creation Event

Open PowerShell and run:

```powershell
Start-Process notepad.exe
```

This launches Notepad.

Return to Event Viewer and refresh the Sysmon Operational log.

Find the corresponding Event ID 1 record.

#### Step 4: Analyze the Event

Inspect:

- Executable path.
- Process ID.
- Parent process.
- Command line.
- User account.
- File hash.

You should be able to identify the Notepad process and the application that launched it.

#### Step 5: Search for Process Creation Events Using PowerShell

Open PowerShell as Administrator:

```powershell
$SysmonLog = 'Microsoft-Windows-Sysmon/Operational'

Get-WinEvent -FilterHashtable @{
    LogName = $SysmonLog
    Id      = 1
} -MaxEvents 20 |
Select-Object TimeCreated, Id, ProviderName, Message |
Format-List
```

This command retrieves the latest 20 process creation events.

#### Step 6: Investigate Suspicious Process Relationships

During an investigation, pay attention to unusual parent-child relationships.

Examples that may deserve investigation include:

- An Office application launching an unexpected command interpreter.
- A script host starting an unfamiliar executable.
- An application running from an unusual user-writable directory.
- An unexpected executable launched with encoded or obfuscated command-line arguments.
- A process running under an unexpected account.

These are investigation indicators, not automatic proof of malware.

**Expected Outcome:**

- Event ID 1 records identified.
- Controlled Notepad process creation observed.
- Parent-child process relationship examined.
- PowerShell used to retrieve process creation records.
- Potentially suspicious process behavior understood.

### Exercise 5: Monitoring Network Connections (Event ID 3)

**Objective:** Investigate network connections initiated by processes running on the Windows endpoint.

Sysmon Event ID 3 records network connection activity when network monitoring is enabled in the active configuration.

This event can help analysts associate network activity with the process responsible for establishing the connection.

#### Step 1: Verify Network Connection Event Collection

Review the active configuration:

```powershell
.\Sysmon64.exe -c
```

Confirm that the configuration includes the NetworkConnect event type and that its filtering rules permit the connections being investigated.

If necessary, review and update the XML configuration before continuing.

#### Step 2: Filter Event ID 3

In Event Viewer, navigate to the Sysmon Operational log.

Select **Filter Current Log** and enter:

```text
3
```

#### Step 3: Review Important Fields

| Field | Description |
|---|---|
| UtcTime | Time of the connection. |
| Image | Process responsible for the connection. |
| ProcessId | Process identifier. |
| ProcessGuid | Unique process identifier. |
| Protocol | TCP or UDP. |
| Initiated | Indicates whether the connection was initiated by the process. |
| SourceIp | Local source IP address. |
| SourcePort | Local source port. |
| DestinationIp | Remote destination IP address. |
| DestinationPort | Remote destination port. |
| DestinationHostname | Destination hostname, when available. |

#### Step 4: Generate Controlled Network Activity

Use PowerShell to generate a DNS lookup:

```powershell
Resolve-DnsName example.com
```

Then establish a controlled HTTPS connection:

```powershell
Test-NetConnection example.com -Port 443
```

These commands generate network activity, although the exact events recorded depend on the configuration, application behavior, and network conditions.

#### Step 5: Investigate Network Connection Events

Review the Event ID 3 records.

Focus on:

- Source and destination IP addresses.
- Destination ports.
- Executable responsible for the connection.
- Process ID and Process GUID.
- Connection timestamp.

For example, investigate whether an unfamiliar executable is communicating with an unexpected external destination.

#### Step 6: Search Network Events Using PowerShell

```powershell
Get-WinEvent -FilterHashtable @{
    LogName = 'Microsoft-Windows-Sysmon/Operational'
    Id      = 3
} -MaxEvents 20 |
Select-Object TimeCreated, Id, Message |
Format-List
```

#### Step 7: Investigate Unexpected Network Destinations

Potential indicators include:

- Unexpected connections from unfamiliar executables.
- Applications communicating with unusual destinations.
- Connections to unexpected ports.
- Repeated communication patterns that require further investigation.

Do not classify an IP address as malicious based only on its appearance in an event. Consider DNS resolution, application ownership, threat intelligence, proxy infrastructure, and business requirements.

**Expected Outcome:**

- Network connection event collection verified.
- Event ID 3 records examined.
- Controlled network activity generated.
- Process-to-network relationships investigated.
- PowerShell used to search network events.

### Exercise 6: Investigating File Creation Events (Event ID 11)

**Objective:** Monitor file creation activity and investigate files created by unexpected processes.

Sysmon Event ID 11 records file creation and overwrite activity when the event type is enabled by the active configuration.

This event is useful for investigating suspicious file drops, temporary files, and activity involving sensitive directories.

#### Step 1: Verify File Creation Monitoring

Review the active Sysmon configuration and confirm that FileCreate events are enabled.

#### Step 2: Generate a Controlled File Creation Event

Open PowerShell:

```powershell
New-Item -Path "$env:TEMP\SysmonLab" -ItemType Directory -Force
```

Create a sample text file:

```powershell
Set-Content -Path "$env:TEMP\SysmonLab\sample.txt" `
-Value "This is a controlled Sysmon file creation test."
```

#### Step 3: Locate Event ID 11

Open Event Viewer and filter the Sysmon Operational log using:

```text
11
```

Find the record corresponding to:

```text
sample.txt
```

#### Step 4: Review Important Fields

| Field | Description |
|---|---|
| UtcTime | Time of file creation. |
| ProcessGuid | Process that created the file. |
| ProcessId | Process identifier. |
| Image | Executable responsible for file creation. |
| TargetFilename | Created or overwritten file path. |
| User | User associated with the activity. |

#### Step 5: Search File Creation Events Using PowerShell

```powershell
Get-WinEvent -FilterHashtable @{
    LogName = 'Microsoft-Windows-Sysmon/Operational'
    Id      = 11
} -MaxEvents 20 |
Select-Object TimeCreated, Id, Message |
Format-List
```

#### Step 6: Investigate Suspicious File Activity

Review whether files are being created in unexpected locations.

Examples of locations that may deserve additional investigation include:

- User temporary directories.
- Startup folders.
- Application data directories.
- Unexpected executable locations.
- Sensitive application directories.

A file created in a temporary directory is not automatically malicious. Correlate the file path with its creator process, user, timestamp, hash, and surrounding activity.

**Expected Outcome:**

- Controlled file creation event generated.
- Event ID 11 identified.
- File path and creating process examined.
- PowerShell used to retrieve file creation events.

### Exercise 7: Investigating Image Load Events (Event ID 7)

**Objective:** Understand how Sysmon records DLL and executable image loading activity and how these events can support investigations.

Image load events provide information about modules loaded by processes.

This information can help investigate unexpected DLL loading, suspicious module paths, and unusual executable behavior.

However, Event ID 7 can generate a substantial amount of data, so it is often filtered carefully in practical deployments.

#### Step 1: Verify Image Load Event Collection

Review the active Sysmon configuration.

Confirm that ImageLoad events are enabled and that filtering rules permit the activity you want to investigate.

Do not assume Event ID 7 is collected merely because Sysmon is installed.

#### Step 2: Generate Controlled Activity

Launch a standard Windows application:

```powershell
Start-Process notepad.exe
```

This creates a process that loads Windows modules.

Whether the corresponding image loads appear depends on the active configuration.

#### Step 3: Filter Event ID 7

In Event Viewer, filter the Sysmon Operational log using:

```text
7
```

#### Step 4: Review Important Fields

| Field | Description |
|---|---|
| UtcTime | Time when the image was loaded. |
| ProcessGuid | Process that loaded the image. |
| ProcessId | Process identifier. |
| Image | Executable that loaded the module. |
| ImageLoaded | Path of the loaded image or DLL. |
| FileVersion | File version, when available. |
| Description | File description, when available. |
| Product | Product information, when available. |
| Company | Publisher or company information, when available. |
| Hashes | Available image hashes. |
| Signed | Signature status, when available. |
| Signature | Signer information, when available. |

#### Step 5: Search Image Load Events Using PowerShell

```powershell
Get-WinEvent -FilterHashtable @{
    LogName = 'Microsoft-Windows-Sysmon/Operational'
    Id      = 7
} -MaxEvents 20 |
Select-Object TimeCreated, Id, Message |
Format-List
```

#### Step 6: Investigate Unusual Image Loads

Consider investigating:

- DLLs loaded from unusual user-writable directories.
- Unexpected modules loaded by sensitive processes.
- Modules with unexpected publishers or signatures.
- Unusual image paths.
- Unexpected changes in the modules loaded by an application.

**Important:** An unsigned DLL or an unusual image path does not automatically indicate malicious activity. Legitimate software may use unsigned components or nonstandard installation paths.

Sysmon Event ID 7 records image loading; it does not independently prove DLL injection. Investigate related process access, remote thread, process tampering, and other telemetry where appropriate.

**Expected Outcome:**

- Image load monitoring verified.
- Event ID 7 records examined, where collected.
- Executable and loaded module paths reviewed.
- PowerShell used to retrieve image load records.
- Potentially unusual image loading behavior understood.

## 6. Advanced Exercise: Filtering and Analyzing Sysmon Events with PowerShell

**Objective:** Use PowerShell to retrieve, filter, and export Sysmon events for further investigation.

Event Viewer is useful for manually reviewing individual events. PowerShell is more suitable for repeatable analysis and exporting event records.

### Step 1: Retrieve Recent Sysmon Events

```powershell
$LogName = 'Microsoft-Windows-Sysmon/Operational'

Get-WinEvent -LogName $LogName -MaxEvents 20 |
Select-Object TimeCreated, Id, ProviderName, Message |
Format-List
```

### Step 2: Retrieve Specific Event IDs

Process creation:

```powershell
Get-WinEvent -FilterHashtable @{
    LogName = $LogName
    Id      = 1
} -MaxEvents 50
```

Network connections:

```powershell
Get-WinEvent -FilterHashtable @{
    LogName = $LogName
    Id      = 3
} -MaxEvents 50
```

File creation:

```powershell
Get-WinEvent -FilterHashtable @{
    LogName = $LogName
    Id      = 11
} -MaxEvents 50
```

Image loading:

```powershell
Get-WinEvent -FilterHashtable @{
    LogName = $LogName
    Id      = 7
} -MaxEvents 50
```

### Step 3: Filter Events by Time

The following example retrieves process creation events from the last 24 hours:

```powershell
$StartTime = (Get-Date).AddHours(-24)

Get-WinEvent -FilterHashtable @{
    LogName   = $LogName
    Id        = 1
    StartTime = $StartTime
} |
Select-Object TimeCreated, Id, Message |
Format-List
```

### Step 4: Export Sysmon Events to CSV

Create an export directory:

```powershell
New-Item -Path "C:\SysmonLab\Reports" `
-ItemType Directory -Force
```

Export recent process creation events:

```powershell
Get-WinEvent -FilterHashtable @{
    LogName = $LogName
    Id      = 1
} -MaxEvents 100 |
Select-Object TimeCreated, Id, ProviderName, MachineName, Message |
Export-Csv -Path "C:\SysmonLab\Reports\ProcessCreationEvents.csv" `
-NoTypeInformation
```

Export network connection events:

```powershell
Get-WinEvent -FilterHashtable @{
    LogName = $LogName
    Id      = 3
} -MaxEvents 100 |
Select-Object TimeCreated, Id, ProviderName, MachineName, Message |
Export-Csv -Path "C:\SysmonLab\Reports\NetworkConnectionEvents.csv" `
-NoTypeInformation
```

### Step 5: Create an Event ID Summary

```powershell
Get-WinEvent -LogName $LogName -MaxEvents 1000 |
Group-Object Id |
Sort-Object Count -Descending |
Select-Object Name, Count
```

This summarizes the number of collected events by Event ID within the retrieved sample.

**Expected Outcome:**

- Sysmon records retrieved using PowerShell.
- Event IDs filtered.
- Events filtered by time.
- CSV reports generated.
- Event frequency summary displayed.

**Note:** The examples retrieve event messages for readability. For structured analysis, parse the event XML using `ToXml()` and extract named EventData fields rather than relying on fixed positions in the message text.

## 7. Advanced Exercise: Extracting Structured Sysmon Event Fields

**Objective:** Extract useful fields from Sysmon XML event data so that events can be searched, compared, and exported more effectively.

Windows Event Log records contain structured XML data. PowerShell can parse this XML to extract individual fields.

### Step 1: Create a Reusable Event Extraction Function

Run the following PowerShell script:

```powershell
function Get-SysmonEventData {
    param(
        [Parameter(Mandatory)]
        [int]$EventId,

        [int]$MaxEvents = 100
    )

    $LogName = 'Microsoft-Windows-Sysmon/Operational'

    Get-WinEvent -FilterHashtable @{
        LogName = $LogName
        Id      = $EventId
    } -MaxEvents $MaxEvents -ErrorAction SilentlyContinue |
    ForEach-Object {

        $Xml = [xml]$_.ToXml()

        $EventData = @{}

        foreach ($Data in $Xml.Event.EventData.Data) {
            $EventData[$Data.Name] = [string]$Data.'#text'
        }

        [PSCustomObject]@{
            TimeCreated = $_.TimeCreated
            EventId     = $_.Id
            Computer    = $_.MachineName
            ProcessId   = $EventData['ProcessId']
            Image       = $EventData['Image']
            ParentImage = $EventData['ParentImage']
            CommandLine = $EventData['CommandLine']
            SourceIp    = $EventData['SourceIp']
            DestinationIp = $EventData['DestinationIp']
            DestinationPort = $EventData['DestinationPort']
            TargetFilename = $EventData['TargetFilename']
            User        = $EventData['User']
        }
    }
}
```

The function extracts a common set of fields. Fields that do not apply to a particular Event ID will be blank.

### Step 2: Extract Process Creation Events

```powershell
Get-SysmonEventData -EventId 1 -MaxEvents 50 |
Format-Table TimeCreated, Image, ParentImage, ProcessId -AutoSize
```

### Step 3: Extract Network Connection Events

```powershell
Get-SysmonEventData -EventId 3 -MaxEvents 50 |
Format-Table TimeCreated, Image, SourceIp, DestinationIp, DestinationPort -AutoSize
```

### Step 4: Extract File Creation Events

```powershell
Get-SysmonEventData -EventId 11 -MaxEvents 50 |
Format-Table TimeCreated, Image, TargetFilename -AutoSize
```

### Step 5: Export Structured Events

```powershell
Get-SysmonEventData -EventId 1 -MaxEvents 100 |
Export-Csv "C:\SysmonLab\Reports\StructuredProcessEvents.csv" `
-NoTypeInformation
```

**Expected Outcome:**

- XML event data parsed.
- Named event fields extracted.
- Process, network, and file events displayed in tables.
- Structured CSV report generated.

## 8. Incident Investigation: Correlating Sysmon Events

**Objective:** Understand how multiple Sysmon events can be combined to investigate a suspicious sequence of activity.

A single Sysmon event rarely provides enough information to confirm a security incident.

For example, a suspicious process creation event may be followed by network communication and file creation.

Correlating these records can provide a clearer picture of what happened.

### Example Investigation Scenario

Consider a hypothetical endpoint investigation:

1. A process is launched from an unexpected directory.
2. The process establishes an external network connection.
3. The process creates a file in a temporary directory.
4. An analyst investigates the relationship between the events.

### Investigation Workflow

```mermaid
flowchart TD
    A[Identify Unusual Process Event] --> B[Review Event ID 1]
    B --> C[Inspect Parent Process and Command Line]
    C --> D[Check Process Network Activity]
    D --> E[Review Event ID 3]
    E --> F[Investigate File Activity]
    F --> G[Review Event ID 11]
    G --> H[Correlate Timestamp and Process GUID]
    H --> I[Assess Evidence]
    I --> J[Document Findings]
```

### 8.1 Investigation Checklist

| Investigation Area | Questions |
|---|---|
| Process creation | Is the executable expected? |
| Parent process | Is the parent-child relationship normal? |
| Command line | Are the arguments expected? |
| User context | Is the process running under an appropriate account? |
| Network activity | Is the destination expected? |
| File activity | Was a file created in an unusual location? |
| Image loading | Were unexpected DLLs or modules loaded? |
| Timeline | Do the events form a related sequence? |
| Process identity | Do Process GUIDs help correlate the same process across events? |

### 8.2 Understanding Process GUID Correlation

Sysmon assigns a Process GUID that can help distinguish process instances, even when Windows reuses process IDs.

For example, an Event ID 1 record may contain:

```text
ProcessGuid: {EXAMPLE-PROCESS-GUID}
ProcessId: 4520
```

A related Event ID 3 or Event ID 11 record may contain the same Process GUID.

This can help establish that multiple activities were associated with the same process instance.

**Important:** The values above are illustrative. A Process GUID is an identifier for correlation, not proof that an activity is malicious.

### 8.3 Document Investigation Findings

For each investigation, record:

- Endpoint name.
- Event timestamp.
- Event ID.
- Process name.
- Parent process.
- User account.
- Process GUID.
- Network destination, where applicable.
- File path, where applicable.
- Investigation observations.
- Evidence supporting the conclusion.
- Recommended response.

A useful incident report should distinguish observed facts from assumptions and conclusions.

## 9. Common Sysmon Security Investigation Indicators

The following activities may deserve further investigation depending on the environment.

| Indicator | Relevant Sysmon Event | Investigation Focus |
|---|---|---|
| Unexpected script interpreter activity | Event ID 1 | Parent process and command line. |
| Executable launched from a temporary directory | Event ID 1 | File origin, hash, and process ancestry. |
| Unusual external network connection | Event ID 3 | Destination, process, and timing. |
| Unexpected file created in a startup location | Event ID 11 | Creating process and persistence context. |
| Unusual DLL loading | Event ID 7 | Module path, publisher, and process. |
| Unexpected registry modification | Event ID 12 or 13 | Registry location and modifying process. |
| Suspicious DNS lookup | Event ID 22 | Queried domain and initiating process. |
| Unexpected process access | Event ID 10 | Source process and target process. |
| Remote thread creation | Event ID 8 | Source process and target process. |
| Process tampering | Event ID 25 | Process identity and related telemetry. |

These indicators are intended to guide investigation. They should not be treated as automatic malware classifications.

## 10. Security Best Practices

When deploying Sysmon in a real environment, follow these practices:

1. **Use trusted configuration files:** Obtain configuration files from reputable sources and review changes before deployment.
2. **Test before production:** Evaluate configuration behavior in a controlled environment.
3. **Control event volume:** Excessive event collection can increase storage requirements and make investigations harder.
4. **Protect event logs:** Restrict access to Sysmon logs and exported reports.
5. **Monitor service health:** Check that the Sysmon service and driver remain operational.
6. **Maintain configuration versions:** Document configuration changes and retain known-good versions.
7. **Use centralized collection:** Forward important events to an approved SIEM or log collection platform.
8. **Synchronize system time:** Accurate timestamps are essential for event correlation.
9. **Correlate with other logs:** Combine Sysmon telemetry with Windows Security, PowerShell, Defender, firewall, and application logs.
10. **Investigate process context:** Review parent processes, user accounts, command lines, hashes, and file paths.
11. **Avoid unsupported assumptions:** A suspicious-looking event does not automatically prove malicious activity.
12. **Protect sensitive information:** Event records may expose usernames, command-line arguments, file paths, and network details.
13. **Keep Sysmon updated:** Use supported versions and review Microsoft security and product documentation.
14. **Use appropriate access controls:** Limit administrative access to Sysmon configuration and event logs.

### 10.1 Sysmon Is Not a Replacement for Windows Security Auditing

Sysmon provides detailed endpoint telemetry, but it does not replace native Windows Security event logging.

For a more complete investigation, consider correlating Sysmon with:

- Windows Security Event ID 4624: Successful logon.
- Windows Security Event ID 4625: Failed logon.
- Windows Security Event ID 4688: Process creation, when process creation auditing is enabled.
- Windows Security Event ID 4720: User account created.
- Windows Defender events.
- Windows Firewall logs.
- PowerShell operational logs.

This provides a broader picture of endpoint and user activity.

## 11. Troubleshooting

| Problem | Possible Cause | Recommended Solution |
|---|---|---|
| Sysmon service not found | Sysmon not installed or installation failed. | Verify the executable and installation command. |
| Sysmon events are missing | Configuration filtering or service issue. | Inspect active configuration and service status. |
| Event ID 3 not visible | NetworkConnect event type disabled or filtered. | Review the XML configuration. |
| Event ID 7 not visible | ImageLoad event type disabled or filtered. | Review the XML configuration. |
| Event ID 11 not visible | FileCreate event type disabled or filtered. | Review the XML configuration. |
| Too many events generated | Configuration is too broad. | Tune include and exclude rules. |
| Configuration update fails | Invalid XML or unsupported schema. | Check the configuration syntax and Sysmon schema. |
| Event Viewer log unavailable | Event channel or service issue. | Verify Sysmon installation and Windows Event Log service. |
| PowerShell returns no records | Incorrect Event ID or time range. | Verify the log name and available records. |
| Exported CSV contains blank fields | The fields do not exist in that event type. | Extract fields appropriate to the selected Event ID. |

### 11.1 Verify Sysmon Service

```powershell
Get-Service -Name 'Sysmon*'
```

### 11.2 Review Sysmon Installation Information

```powershell
Get-CimInstance Win32_SystemDriver |
Where-Object {
    $_.Name -like 'Sysmon*'
} |
Select-Object Name, State, StartMode, PathName
```

### 11.3 Verify the Event Log Channel

```powershell
Get-WinEvent -ListLog 'Microsoft-Windows-Sysmon/Operational'
```

### 11.4 Retrieve the Latest Sysmon Events

```powershell
Get-WinEvent -LogName 'Microsoft-Windows-Sysmon/Operational' `
-MaxEvents 10 |
Format-List TimeCreated, Id, Message
```

### 11.5 Review Sysmon Configuration

From the Sysmon installation directory, run:

```powershell
.\Sysmon64.exe -c
```

### 11.6 Review Sysmon Command-Line Help

```powershell
.\Sysmon64.exe -?
```

## 12. Lab Cleanup and Uninstallation

After completing the lab, remove the temporary files and uninstall Sysmon if it is no longer required.

**Warning:** Do not uninstall Sysmon from a production endpoint or an organization-managed device without approval. Follow your organization's monitoring and retention requirements.

### Step 1: Remove the Test Files

```powershell
Remove-Item "$env:TEMP\SysmonLab" -Recurse -Force `
-ErrorAction SilentlyContinue
```

### Step 2: Export Logs Before Uninstallation (Optional)

If you need to preserve the lab evidence, export the Sysmon Operational log.

```powershell
New-Item -Path "C:\SysmonLab\Reports" `
-ItemType Directory -Force
```

```powershell
wevtutil epl Microsoft-Windows-Sysmon/Operational `
"C:\SysmonLab\Reports\Sysmon-Operational.evtx"
```

The exported EVTX file can be opened later using Event Viewer.

Treat exported logs as sensitive evidence and store them securely.

### Step 3: Uninstall Sysmon

Open PowerShell as Administrator.

Navigate to the Sysmon directory:

```powershell
Set-Location C:\Sysmon
```

Run:

```powershell
.\Sysmon64.exe -u
```

This removes the Sysmon service and driver.

### Step 4: Verify Uninstallation

```powershell
Get-Service -Name 'Sysmon*' -ErrorAction SilentlyContinue
```

No matching Sysmon service should remain after a successful uninstall.

**Note:** The event log channel and previously collected event records may remain available after uninstallation. Removing the service does not automatically mean that historical evidence has been securely erased.

## 13. Learning Outcomes

After completing this lab, students should be able to:

- Explain the purpose of Microsoft Sysmon.
- Understand how Sysmon collects endpoint telemetry.
- Install and configure Sysmon on Windows.
- Work with XML-based Sysmon configurations.
- Locate the Sysmon Operational event log.
- Understand important Sysmon Event IDs.
- Investigate process creation and parent-child relationships.
- Analyze network connection records.
- Investigate file creation activity.
- Examine image load events.
- Use PowerShell to retrieve and filter Sysmon records.
- Export event records for further analysis.
- Extract structured fields from Windows event XML.
- Correlate related events using Process GUIDs and timestamps.
- Recognize suspicious endpoint behavior.
- Understand how Sysmon supports threat hunting and incident response.

## 14. Conclusion

Sysmon is a valuable Windows endpoint monitoring tool that provides detailed visibility into system activity.

Through this lab, we installed Sysmon, configured event collection, and explored how its records can be used to investigate process creation, network connections, file creation, and image loading.

We also used Event Viewer and PowerShell to filter, retrieve, and export event records. By correlating multiple event types, we learned how security analysts can reconstruct activity and investigate potentially suspicious behavior.

In enterprise environments, Sysmon can be integrated with centralized logging and SIEM platforms to provide visibility across multiple Windows endpoints.

When deployed with appropriate configuration management, event collection, and investigation processes, Sysmon can significantly improve endpoint visibility and support security monitoring, threat hunting, and incident response.

## 15. References and Official Documentation

### Microsoft Documentation

1. [Microsoft Sysinternals – Sysmon](https://learn.microsoft.com/en-us/sysinternals/downloads/sysmon) — Official download, installation, command-line options, and event logging.
2. [Microsoft Learn – Sysmon Events](https://learn.microsoft.com/en-us/windows/security/operating-system-security/sysmon/sysmon-events) — Detailed descriptions of Sysmon event types.
3. [Microsoft Learn – Enable and Configure Sysmon](https://learn.microsoft.com/en-us/windows/security/operating-system-security/sysmon/how-to-enable-sysmon) — Sysmon installation and configuration guidance.
4. [Microsoft Learn – Sysmon Command](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/sysmon) — Sysmon command-line reference.
5. [Microsoft Learn – Get-WinEvent](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.diagnostics/get-winevent) — PowerShell event retrieval documentation.

### Community Configuration and Learning Resources

6. [SwiftOnSecurity – Sysmon Configuration](https://github.com/SwiftOnSecurity/sysmon-config) — Community-maintained Sysmon configuration template.
7. [Olaf Hartong – Sysmon Modular](https://github.com/olafhartong/sysmon-modular) — Modular Sysmon configuration framework.
8. [TrustedSec – Sysmon Community Guide](https://github.com/trustedsec/SysmonCommunityGuide) — Additional Sysmon configuration and investigation guidance.

---

**Project Category:** Windows System Administration | Endpoint Monitoring | Digital Forensics | Threat Hunting | Security Incident Investigation

**Recommended Next Step:** Extend this lab by forwarding Sysmon events to a SIEM platform such as Splunk or Microsoft Sentinel, then create detection rules and dashboards for suspicious process execution, unexpected network connections, and unusual file activity.
