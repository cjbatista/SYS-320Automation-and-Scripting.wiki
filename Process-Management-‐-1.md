# PowerShell Assignment

## Task 1: List Processes Starting with 'C'
```powershell
Get-Process | Where-Object {$_.ProcessName -like 'C*'} | Format-Table -AutoSize
```
Gets all processes where the name starts with 'C' (Chrome, Calculator, etc.)

**How I figured it out:**
- Used `Get-Process` to get all running processes
- Used `Where-Object` to filter results
- Used `-like 'C*'` wildcard pattern to match names starting with 'C'
- Used `Format-Table -AutoSize` to display in a clean table

---

## Task 2: List Processes Excluding System32
```powershell
Get-Process | Where-Object {$_.Path -and $_.Path -notlike '*system32*'} | Format-Table -AutoSize
```
Shows all processes that are NOT in the system32 folder

**How I figured it out:**
- Used `Get-Process` to retrieve all processes
- Used `$_.Path -and` to filter out processes without a path property
- Used `-notlike '*system32*'` to exclude anything with "system32" in the path
- The asterisks (*) are wildcards that match any characters before/after "system32"

---

## Task 3: Export Stopped Services to CSV
```powershell
Get-Service | Where-Object {$_.Status -eq 'Stopped'} | Sort-Object Name | Export-Csv "stopped_services.csv" -NoTypeInformation
```
Gets all stopped services, sorts alphabetically, saves to CSV file

**How I figured it out:**
- Used `Get-Service` to get all Windows services
- Used `Where-Object {$_.Status -eq 'Stopped'}` to filter only stopped services
- Used `Sort-Object Name` to sort alphabetically by service name
- Used `Export-Csv` with `-NoTypeInformation` flag to create clean CSV without extra headers
- Piped everything together using the `|` operator

---

## Task 4: Chrome Toggle Script
```powershell
if (Get-Process chrome -ErrorAction SilentlyContinue) {
    Stop-Process -Name chrome -Force
} else {
    Start-Process "chrome.exe" "https://www.champlain.edu"
}
```
If Chrome is running → stops it  
If Chrome is NOT running → starts it with Champlain.edu

**How I figured it out:**
- Used `if` statement to check Chrome's status
- Used `Get-Process chrome` to check if Chrome is running
- Added `-ErrorAction SilentlyContinue` to prevent errors if Chrome isn't found
- If Chrome exists: used `Stop-Process -Name chrome -Force` to kill all Chrome processes
- If Chrome doesn't exist: used `Start-Process` to launch Chrome with the Champlain.edu URL
- The script acts as a toggle switch based on Chrome's current state

---

