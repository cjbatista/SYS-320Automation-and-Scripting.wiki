<html>
<body>
<!--StartFragment--><html><head></head><body><h1>PowerShell Event Logs Lab</h1>
<h2>Overview</h2>
<p>This lab creates PowerShell functions to retrieve Windows Event Logs for user login/logoff and computer startup/shutdown events. You'll learn to create custom objects, translate SIDs to usernames, and use dot sourcing to organize your code.</p>
<h2>What You'll Build</h2>
<p>Two main functions:</p>
<ul>
<li><strong>Get-LoginLogoffHistory</strong> - Tracks user logins and logoffs</li>
<li><strong>Get-ComputerStartShutdown</strong> - Tracks system startups and shutdowns</li>
</ul>
<hr>
<h2>Complete Solution Files</h2>
<h3>File 1: Event-Logs.ps1</h3>
<pre><code class="language-powershell">function Get-LoginLogoffHistory {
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
</code></pre>
<h3>File 2: main.ps1</h3>
<pre><code class="language-powershell"># Load functions from Event-Logs.ps1
. (Join-Path $PSScriptRoot "Event-Logs.ps1")

Clear-Host

# Get Login and Logoffs from the last 15 days
Write-Host "`n=== LOGIN/LOGOFF HISTORY (Last 15 Days) ===" -ForegroundColor Cyan
$loginoutsTable = Get-LoginLogoffHistory -Days 15
$loginoutsTable

# Get Shut Downs from the last 25 days
Write-Host "`n=== SHUTDOWN HISTORY (Last 25 Days) ===" -ForegroundColor Yellow
$shutdownsTable = Get-ComputerStartShutdown -Days 25 | Where-Object {$_.Event -eq "Shutdown"}
$shutdownsTable

# Get Start Ups from the last 25 days
Write-Host "`n=== STARTUP HISTORY (Last 25 Days) ===" -ForegroundColor Green
$startupsTable = Get-ComputerStartShutdown -Days 25 | Where-Object {$_.Event -eq "Startup"}
$startupsTable
</code></pre>
<h3>How to Run</h3>
<ol>
<li>Save both files in the same directory</li>
<li>Open <strong>PowerShell ISE as Administrator</strong> (required for event log access)</li>
<li>Navigate to your directory: <code>cd C:\path\to\your\files</code></li>
<li>Run: <code>.\main.ps1</code></li>
</ol>
<hr>
<h2>Step-by-Step Breakdown</h2>
<h3>Step 1: Understanding Event IDs</h3>
<p>Windows tracks different events with specific Event IDs:</p>

Event ID | Event Type | Log Source
-- | -- | --
7001 | User Logon | Microsoft-Windows-Winlogon
7002 | User Logoff | Microsoft-Windows-Winlogon
1074 | System Shutdown | USER32
6005 | System Startup | EventLog


<h3>Step 2: Basic Event Retrieval</h3>
<p><strong>Get all login/logoff events:</strong></p>
<pre><code class="language-powershell">Get-EventLog -LogName System -Source Microsoft-Windows-Winlogon
</code></pre>
<p><strong>Filter for specific event types:</strong></p>
<pre><code class="language-powershell">Get-EventLog -LogName System -Source Microsoft-Windows-Winlogon |
    Where-Object { $_.InstanceID -in 7001, 7002 }
</code></pre>
<p><strong>Filter by date (last 14 days):</strong></p>
<pre><code class="language-powershell">$startDate = (Get-Date).AddDays(-14)
Get-EventLog -LogName System -Source Microsoft-Windows-Winlogon -After $startDate |
    Where-Object { $_.InstanceID -in 7001, 7002 }
</code></pre>
<h3>Step 3: Creating Custom Objects</h3>
<p>Each event needs to be transformed into a readable format with 4 properties:</p>
<ul>
<li><strong>Time</strong> - When the event occurred</li>
<li><strong>Id</strong> - The Event ID number</li>
<li><strong>Event</strong> - Human-readable event name ("Logon", "Logoff", etc.)</li>
<li><strong>User</strong> - Who performed the action</li>
</ul>
<p><strong>Basic custom object creation:</strong></p>
<pre><code class="language-powershell">[PSCustomObject]@{
    Time  = $event.TimeGenerated
    Id    = $event.InstanceID
    Event = "Logon"
    User  = $username
}
</code></pre>
<h3>Step 4: SID to Username Translation</h3>
<p>Event logs store user identities as SIDs (Security Identifiers) like <code>S-1-5-21-...</code>. We need to translate these to readable usernames.</p>
<p><strong>The translation process:</strong></p>
<pre><code class="language-powershell"># Get SID from event's ReplacementStrings array
$sid = $event.ReplacementStrings[1]

# Create SecurityIdentifier object
$objSID = New-Object System.Security.Principal.SecurityIdentifier($sid)

# Translate to username
$username = $objSID.Translate([System.Security.Principal.NTAccount]).Value
</code></pre>
<p><strong>With error handling:</strong></p>
<pre><code class="language-powershell">try {
    $sid = $event.ReplacementStrings[1]
    $objSID = New-Object System.Security.Principal.SecurityIdentifier($sid)
    $username = $objSID.Translate([System.Security.Principal.NTAccount]).Value
} catch {
    $username = $event.ReplacementStrings[1]  # Use SID if translation fails
}
</code></pre>
<h3>Step 5: Traditional Loop Approach</h3>
<p>Before creating functions, here's how you'd do this with a basic loop:</p>
<pre><code class="language-powershell"># Create empty array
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
        $username = $event.ReplacementStrings[1]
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
$loginoutsTable | Format-Table -AutoSize
</code></pre>
<hr>
<h2>Key Concepts Explained</h2>
<h3>1. Dot Sourcing</h3>
<pre><code class="language-powershell">. (Join-Path $PSScriptRoot "Event-Logs.ps1")
</code></pre>
<p>The dot (<code>.</code>) followed by a space loads functions from another file into your current PowerShell session. This keeps your code organized in separate files.</p>
<h3>2. Pipeline vs. Array Building</h3>
<p>The final functions use the <strong>pipeline</strong> (more efficient):</p>
<pre><code class="language-powershell">Get-EventLog | Where-Object | ForEach-Object | Sort-Object
</code></pre>
<p>Instead of <strong>array building</strong> (less efficient):</p>
<pre><code class="language-powershell">$array = @()
foreach ($item in $items) {
    $array += $item  # Creates new array each time!
}
</code></pre>
<h3>3. Parameters with Default Values</h3>
<pre><code class="language-powershell">param([int]$Days = 15)
</code></pre>
<p>This allows flexible usage:</p>
<ul>
<li><code>Get-LoginLogoffHistory</code> uses default 15 days</li>
<li><code>Get-LoginLogoffHistory -Days 30</code> retrieves 30 days</li>
</ul>
<h3>4. Conditional Property Assignment</h3>
<pre><code class="language-powershell">Event = if ($_.InstanceID -eq 7001) { "Logon" } else { "Logoff" }
</code></pre>
<p>This sets the property value based on a condition inline.</p>
<hr>
<h2>Troubleshooting</h2>
<h3>Error: "Access Denied"</h3>
<ul>
<li>Run PowerShell ISE <strong>as Administrator</strong></li>
</ul>
<h3>Error: "No events found"</h3>
<ul>
<li>Check if you have login/logoff events in the specified timeframe</li>
<li>Try increasing the <code>-Days</code> parameter</li>
</ul>
<h3>SIDs not translating</h3>
<ul>
<li>Some system SIDs may not translate (this is normal)</li>
<li>The code handles this with try/catch blocks</li>
</ul>
<h3>Empty results</h3>
<ul>
<li>Ensure you have events in the specified date range</li>
<li>Try: <code>Get-EventLog -LogName System -Newest 100</code> to see recent events</li>
</ul>
<hr>
<h2>Expected Output</h2>
<pre><code>=== LOGIN/LOGOFF HISTORY (Last 15 Days) ===

Time                  Id Event  User
----                  -- -----  ----
2/3/2026 8:15:23 AM   7001 Logon  DOMAIN\john.doe
2/3/2026 5:45:12 PM   7002 Logoff DOMAIN\john.doe
2/4/2026 8:30:05 AM   7001 Logon  DOMAIN\john.doe

=== SHUTDOWN HISTORY (Last 25 Days) ===

Time                  Id Event    User
----                  -- -----    ----
2/1/2026 10:30:00 PM  1074 Shutdown DOMAIN\admin
2/3/2026 6:00:15 PM   1074 Shutdown DOMAIN\john.doe

=== STARTUP HISTORY (Last 25 Days) ===

Time                  Id Event   User
----                  -- -----   ----
2/2/2026 8:00:22 AM   6005 Startup System
2/4/2026 8:00:05 AM   6005 Startup System
</code></pre>
<hr>
<h2>Next Steps</h2>
<p><strong>Try these enhancements:</strong></p>
<ol>
<li>Export results to CSV: <code>$loginoutsTable | Export-Csv -Path "LoginHistory.csv" -NoTypeInformation</code></li>
<li>Filter by specific user: <code>$loginoutsTable | Where-Object {$_.User -like "*john*"}</code></li>
<li>Count events: <code>$loginoutsTable | Group-Object Event | Select-Object Name, Count</code></li>
<li>Add more event types (failed logins, screen locks, etc.)</li>
</ol></body></html><!--EndFragment-->
</body>
</html>