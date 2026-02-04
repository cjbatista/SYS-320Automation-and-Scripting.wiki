Deliverable-1
Objective

Call a PowerShell function from a separate file (ApacheLogs.ps1) inside a main script (main.ps1) using dot sourcing.

Code
ApacheLogs.ps1
function ApacheLogs1 {
    # Get contents of access.log file and store in variable
    $logs = Get-Content "C:\xampp\apache\logs\access.log"
    
    # Parse each line into a custom object
    $logs | ForEach-Object {
        $words = $_ -split ' '
        [PSCustomObject]@{
            IP        = $words[0]
            Time      = "$($words[3]) $($words[4])"
            Method    = $words[5]
            Page      = $words[6]
            Protocol  = $words[7]
            Response  = $words[8]
            Referrer  = $words[10]
        }
    }
}

main.ps1
# Load the ApacheLogs1 function from external file using dot sourcing
. "C:\Users\champuser\Desktop\ApacheLogs.ps1"

# Call the function and output all log entries as a formatted table
ApacheLogs1 | Format-Table -AutoSize

Deliverable-2
Objective

Call the same function from ApacheLogs.ps1 and filter the results so that only logs where:

"Page" contains "page2.html"

"Referrer" contains "index.html"

are displayed.

Code
main.ps1
# Load the ApacheLogs1 function from external file using dot sourcing
. "C:\Users\champuser\Desktop\ApacheLogs.ps1"

# Call the function and filter logs where Page contains page2.html AND Referrer contains index.html
ApacheLogs1 |
    Where-Object {
        $_.Page -like '*page2.html*' -and
        $_.Referrer -like '*index.html*'
    } |
    Format-Table -AutoSize

Usage Instructions

Make sure your Apache server is running and generating access.log at C:\xampp\apache\logs\access.log.

Place ApacheLogs.ps1 and main.ps1 files in desired locations. Update paths accordingly.

Run main.ps1 in PowerShell:

.\main.ps1


For Deliverable-2, ensure you have requested /page2.html from /index.html in your browser or HTTP client to generate appropriate log entries.