# XAMPP Web Server Setup and Apache Log Analysis

## Creating HTML Files in C:\xampp\htdocs

Delete existing files, then create:

**index.html** - Main page with links to other pages
```html
<html>
<head>
    <title>Main Page</title>
</head>
<body>
This is the main Page <br>
<li><a href="page1.html">Page - 1</a></li>
<li><a href="page2.html">Page - 2</a></li>
<li><a href="page3.html">Page - 3</a></li>
</body>
</html>
```

**page1.html** - First subpage with back link
```html
<html>
<head>
    <title>Page - 1</title>
</head>
<body>
This is Page - 1 <br>
<a href="index.html">Back to main page</a>
</body>
</html>
```

**page2.html** - Second subpage with back link
```html
<html>
<head>
    <title>Page - 2</title>
</head>
<body>
This is Page - 2 <br>
<a href="index.html">Back to main page</a>
</body>
</html>
```

**page3.html** - Third subpage with back link
```html
<html>
<head>
    <title>Page - 3</title>
</head>
<body>
This is Page - 3 <br>
<a href="index.html">Back to main page</a>
</body>
</html>
```

## Generating 404 Errors

**From Local Machine (5+ times):** - Creates 404 logs from your own IP
- http://localhost/fake1.html
- http://localhost/fake2.html
- http://localhost/notfound.html
- http://localhost/missing.html
- http://localhost/error404.html

**From Another IP (5+ times):** - Creates 404 logs from different IP address
Get your IP: `ipconfig` (look for IPv4 Address)
From Ubuntu VM or another computer, access:
- http://YOUR_IP/fake1.html
- http://YOUR_IP/fake2.html
- http://YOUR_IP/notfound.html
- http://YOUR_IP/missing.html
- http://YOUR_IP/error404.html

Or use curl in Ubuntu terminal:
```bash
curl http://YOUR_IP/fake1.html  # Request non-existent page
curl http://YOUR_IP/fake2.html  # Request non-existent page
curl http://YOUR_IP/notfound.html  # Request non-existent page
curl http://YOUR_IP/missing.html  # Request non-existent page
curl http://YOUR_IP/error404.html  # Request non-existent page
```

## PowerShell Log Analysis

Open PowerShell ISE as Administrator, then navigate to logs:
```powershell
cd C:\xampp\apache\logs  # Changes directory to Apache logs folder
```

**Deliverable 2: Last 5 logs** - Shows only the most recent 5 log entries
```powershell
Get-Content access.log -Tail 5  # Reads access.log and displays last 5 lines
```

**Deliverable 3: Display 404 or 400** - Shows all logs with 404 (Not Found) or 400 (Bad Request) status codes
```powershell
Select-String -Path access.log -Pattern "404|400"  # Searches for lines containing "404" OR "400"
```

**Deliverable 4: Display logs NOT containing 200** - Shows all logs except successful requests (200 OK)
```powershell
Select-String -Path access.log -Pattern "200" -NotMatch  # Finds lines that DON'T contain "200"
```

**Deliverable 5: Get 'error' from all .log files with line numbers** - Searches all log files for the word "error" and shows which file and line number
```powershell
Select-String -Path *.log -Pattern "error"  # Searches all .log files for "error", displays filename:linenumber:content
```

**Deliverable 6: Display only IP addresses for 404** - Extracts just the IP addresses from 404 error logs
```powershell
Select-String -Path access.log -Pattern "404" | ForEach-Object { ($_.Line -split " ")[0] }
# Select-String finds all lines with "404"
# ForEach-Object processes each line
# ($_.Line -split " ")[0] splits line by spaces and takes first part (the IP address)
```

**Deliverable 7: Count IPs from Deliverable 6** - Counts how many 404 requests came from each IP address
```powershell
Select-String -Path access.log -Pattern "404" | ForEach-Object { ($_.Line -split " ")[0] } | Group-Object | Select-Object Count, Name
# Select-String finds all 404 lines
# ForEach-Object extracts IP addresses
# Group-Object groups identical IPs together and counts them
# Select-Object displays Count (number of requests) and Name (IP address)
```