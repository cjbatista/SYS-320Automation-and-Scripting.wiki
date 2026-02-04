Lab Overview
This lab creates PowerShell functions to retrieve Windows Event Logs for login/logoff and computer startup/shutdown events. The project demonstrates creating custom objects, translating SIDs to usernames, and using dot sourcing.

Requirement 1: Get Login and Logoff Records from Windows Events
Basic Command
powershellGet-EventLog -LogName System -Source Microsoft-Windows-Winlogon
Event IDs

7001 = User Logon
7002 = User Logoff

Filter for Login/Logoff Events
powershellGet-EventLog -LogName System -Source Microsoft-Windows-Winlogon |
    Where-Object { $_.InstanceID -in 7001, 7002 }

Requirement 2: Create Empty Array and Loop Over Records
A) New Object with 4 Properties

Time - TimeGenerated from event logs
Id - InstanceId from event logs
Event - "Logon" or "Logoff" based on InstanceID value
User - From ReplacementStrings array

Traditional Loop Approach
powershell# Create empty array
$loginoutsTable = @()

# Get event logs from last 14 days
$startDate = (Get-Date).AddDays(-14)
$events = Get-EventLog -LogName System -Source Microsoft-Windows-Winlogon -After $startDate |
    Where-Object { $_.InstanceID -in 7001, 7002 }

# Loop through each event
foreach ($event in $events) {
    # Determine event type
    if ($event.InstanceID -eq 7001) {
        $eventType = "Logon"
    } else {
        $eventType = "Logoff"
    }
    
    # Get user from ReplacementStrings
    $user = $event.ReplacementStrings[1]
    
    # Create custom object
    $customObject = [PSCustomObject]@{
        Time  = $event.TimeGenerated
        Id    = $event.InstanceID
        Event = $eventType
        User  = $user
    }
    
    # Add to array
    $loginoutsTable += $customObject
}

# Display results
$loginoutsTable
B) Event Logs for Last 14 Days
powershell$startDate = (Get-Date).AddDays(-14)
Get-EventLog -LogName System -Source Microsoft-Windows-Winlogon -After $startDate

Requirement 3: Translate User ID to Username
Using System.Security.Principal.SecurityIdentifier
The ReplacementStrings array contains a SID (Security Identifier) that needs to be translated to a readable username.
powershell# Get SID from event
$sid = $event.ReplacementStrings[1]

# Create SecurityIdentifier object
$objSID = New-Object System.Security.Principal.SecurityIdentifier($sid)

# Translate to username
$username = $objSID.Translate([System.Security.Principal.NTAccount]).Value
Complete Loop with SID Translation
powershell# Create empty array
$loginoutsTable = @()

# Get event logs from last 14 days
$startDate = (Get-Date).AddDays(-14)
$events = Get-EventLog -LogName System -Source Microsoft-Windows-Winlogon -After $startDate |
    Where-Object { $_.InstanceID -in 7001, 7002 }

# Loop through each event
foreach ($event in $events) {
    # Determine event type
    if ($event.InstanceID -eq 7001) {
        $eventType = "Logon"
    } else {
        $eventType = "Logoff"
    }
    
    # Translate SID to username
    try {
        $sid = $event.ReplacementStrings[1]
        $objSID = New-Object System.Security.Principal.SecurityIdentifier($sid)
        $username = $objSID.Translate([System.Security.Principal.NTAccount]).Value
    } catch {
        $username = $event.ReplacementStrings[1]  # Use SID if translation fails
    }
    
    # Create custom object
    $customObject = [PSCustomObject]@{
        Time  = $event.TimeGenerated
        Id    = $event.InstanceID
        Event = $eventType
        User  = $username
    }
    
    # Add to array
    $loginoutsTable += $customObject
}

# Display results
$loginoutsTable

Complete Final Code Files
Event-Logs.ps1
powershellfunction Get-LoginLogoffHistory {
    param([int]$Days = 15)
    
    $startDate = (Get-Date).AddDays(-$Days)
    
    Get-EventLog -LogName System -Source Microsoft-Windows-Winlogon -After $startDate |
        Where-Object { $_.InstanceID -in 7001, 7002 } |
        ForEach-Object {
            # Translate SID to Username
            try {
                $sid = $_.ReplacementStrings[1]
                $objSID = New-Object System.Security.Principal.SecurityIdentifier($sid)
                $username = $objSID.Translate([System.Security.Principal.NTAccount]).Value
            } catch {
                $username = if ($_.ReplacementStrings.Count -gt 1) { $_.ReplacementStrings[1] } else { "Unknown" }
            }
            
            [PSCustomObject]@{
                Time  = $_.TimeGenerated
                Id    = $_.InstanceID
                Event = if ($_.InstanceID -eq 7001) { "Logon" } else { "Logoff" }
                User  = $username
            }
        } |
        Sort-Object Time
}

function Get-ComputerStartShutdown {
    param([int]$Days = 25)
    
    $startDate = (Get-Date).AddDays(-$Days)
    
    # Get Shutdowns (Event ID 1074)
    $shutdowns = Get-EventLog -LogName System -Source USER32 -After $startDate |
        Where-Object { $_.InstanceID -eq 1074 } |
        ForEach-Object {
            [PSCustomObject]@{
                Time  = $_.TimeGenerated
                Id    = $_.InstanceID
                Event = "Shutdown"
                User  = if ($_.UserName) { $_.UserName } else { "System" }
            }
        }
    
    # Get Startups (Event ID 6005)
    $startups = Get-EventLog -LogName System -Source EventLog -After $startDate |
        Where-Object { $_.InstanceID -eq 6005 } |
        ForEach-Object {
            [PSCustomObject]@{
                Time  = $_.TimeGenerated
                Id    = $_.InstanceID
                Event = "Startup"
                User  = "System"
            }
        }
    
    # Combine and sort by time
    ($shutdowns + $startups) | Sort-Object Time
}
main.ps1
powershell. (Join-Path $PSScriptRoot "Event-Logs.ps1")

Clear-Host

# Get Login and Logoffs from the last 15 days
$loginoutsTable = Get-LoginLogoffHistory -Days 15
$loginoutsTable

# Get Shut Downs from the last 25 days
$shutdownsTable = Get-ComputerStartShutdown -Days 25 | Where-Object {$_.Event -eq "Shutdown"}
$shutdownsTable

# Get Start Ups from the last 25 days
$startupsTable = Get-ComputerStartShutdown -Days 25 | Where-Object {$_.Event -eq "Startup"}
$startupsTable

How to Run

Save both files in the same directory
Open PowerShell ISE as Administrator
Navigate to the directory
Run the script:

powershell.\main.ps1

Key Concepts
Dot Sourcing
powershell. (Join-Path $PSScriptRoot "Event-Logs.ps1")

Loads functions from Event-Logs.ps1 into current session

Custom Objects
powershell[PSCustomObject]@{
    Time  = $_.TimeGenerated
    Id    = $_.InstanceID
    Event = "Logon"
    User  = $username
}

Creates structured output with named properties

SID Translation
powershell$objSID = New-Object System.Security.Principal.SecurityIdentifier($sid)
$username = $objSID.Translate([System.Security.Principal.NTAccount]).Value

Converts Security Identifier to readable username

Event IDs Used

7001 - User Logon
7002 - User Logoff
1074 - System Shutdown
6005 - System Startup

