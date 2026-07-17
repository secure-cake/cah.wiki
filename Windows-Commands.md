What IOCs are you looking for? Start with a category (e.g. "Running Process" or "Scheduled Tasks"), then review suggested Commands below!

# Windows Commands - Windows PowerShell & Misc CMD

_NOTE: "Ctrl + L" = Clear the Screen!_<br />

## WSMan/PowerShell Remoting
Test to see if WSMan/Remoting is enabled (default HTTP port = 5985):
```
test-netconnection 192.168.x.x -port 5985
```
Test WSMan specifically to HOST 192.168.x.x (you may need to use HOSTNAME not IP): 
```
test-wsman -computername 192.168.x.x
```
If you need to, you can add "192.168.x.x" to WSMan Trusted Hosts:
```
set-item wsman:\localhost\client\trustedhosts -value ‘192.168.x.x’ -Concatenate
```
Use WinRS to execute the "hostname" command against 192.168.x.x:
```
winrs -r:192.168.x.x hostname
```
Start an interactive PowerShell Remoting session:
```
enter-pssession -computername 192.168.x.x
```
Exit an interactive PowerShell Remoting session:
```
exit-pssession
```
Example of running a single ("hostname") command on a remote host:
```
invoke-command -computername 192.168.x.x -scriptblock {hostname}
```
Example of running multiple commands against a single remote host (hostname, get-process), then finding a specific process-name string:
```
invoke-command -computername 192.168.x.x -ScriptBlock {hostname; get-process | where name -like "*spool*" | select name,id,pscomputername}
```
Combine the next five commands to build a server list, populate the $servers variable, then execute a command against all servers in the list
NOTE: ">>" = append the text file; repeat for each Server entry; use "type" to verify your list before command execution; populate the $servers variable with the contents of your "servelist"; then execute your remote command to find any running process name containing "spool"!
```
echo 192.168.x.x >> serverlist.txt
```
```
echo 192.168.y.y >> serverlist.txt
```
```
type serverlist.txt
```
```
$servers = get-content .\serverlist.txt
```
```
invoke-command -computername $servers -scriptblock {get-process | where name -like “*spool*” | select name,id,pscomputername}
```
Continuing from the last five commands, using the same variable, we can “kill” the “spool” process:
```
invoke-command -computername $servers -scriptblock {get-process | where name -like “*spool*” | stop-process -force -passthru}
```
Similar to the last sets of commands, we can use the same logic to find a suspicious file ("evil.ps1"), then delete the file from all servers in our list:
``` 
$servers = get-content serverlist.txt
```
The next command just allows us to check all "*.ps1" files in the temp dir: 
```
invoke-command -computername $servers -ScriptBlock {get-childitem -path c:\windows\temp\ -filter *.ps1}
```
We can target the filename specifically and force deletion: 
```
invoke-command -computername $servers -ScriptBlock {get-childitem -path c:\windows\temp\ -filter evil.ps1 | Remove-Item -Force}
```
Did it work?:
```
invoke-command -computername $servers -ScriptBlock {get-childitem -path c:\windows\temp\ -filter *.ps1}
```
Similar to the last sets of commands, we can use the same logic to check status of the firewall, then add a firewall rule on all of the servers in our list: 
```
$servers = get-content serverlist.txt
```
Check current firewall status (all profiles that are "enabled"):
```
invoke-command -computername $servers -ScriptBlock {Get-NetFirewallProfile | select name,enabled}
```
Create a new rule to deny outbound UDP 5566:
```
invoke-command -computername $servers -scriptblock {New-NetFirewallRule -Name "Deny UDP 5566 Outbound" -DisplayName "Deny UDP 5566 Outbound" -Protocol UDP -RemotePort 5566 -Direction Outbound -Action Block}
```
Similar to the last sets of commands, change hosts file “DNS” entry for “evil.com” on a list of servers to "localhost": 
```
$servers = get-content serverlist.txt
```
```
invoke-command -computername $servers -scriptblock {$hostfile="c:\windows\system32\drivers\etc\hosts"; try { "127.0.0.1   evil.com" | Add-Content $hostfile -Erroraction Stop -passthru} catch {$error[0]}}
```
Add a firewall rule on a single host to block WSMan HTTP port from an IP address, then remove that same rule (important to know how to do!):
``` 
invoke-command -computername 192.168.x.x -scriptblock {New-NetFirewallRule -Name "Deny 5985 Inbound from .XX" -DisplayName "Deny 5985 Inbound from .XX" -Protocol TCP -LocalPort 5985 -Direction Inbound -RemoteAddress 192.168.x.NN -Action Block}
``` 
```
invoke-command -computername 1921.68.x.x -scriptblock {Remove-NetFirewallRule -Name "Deny 5985 Inbound from .XX"}
```
Options for defining “remote address” ranges for the preceding firewall commands: <br />
  -RemoteAddress 192.168.68.1-192.168.68.10		(range of addresses)<br />
  -RemoteAddress 192.168.68.128/25  			(subnet)<br /><br />
Lookup the existing firewall rules related to WinRM:
```
invoke-command -computername 192.168.x.x -scriptblock {get-NetFirewallRule -displayName "windows remote management (http-in)"}
```
Check current address filters for the “Domain/Private” WinRM profile rule:
```
invoke-command -computername 192.168.x.x -scriptblock {get-NetFirewallRule -Name "winrm-http-in-tcp" | Get-NetFirewallAddressFilter}
```
Update the existing rule to restrict inbound WinRM to a specific address range (don’t lock yourself out!):
```
invoke-command -computername 192.168.x.x -scriptblock {get-NetFirewallRule -Name "winrm-http-in-tcp" | Get-NetFirewallAddressFilter | Set-NetFirewallAddressFilter -RemoteAddress 192.168.68.1-192.168.68.10}
```


***

## Windows Registry (reg commands)
Get Help:
```
reg /?
```
```
reg query /?
```
Check the "run" key:
```
reg query hkcu\software\microsoft\windows\currentversion\run
```
Check the "run once" key (often empty, after "running once"):
```
reg query hkcu\software\microsoft\windows\currentversion\runonce
```
Get help with "delete," then delete a specific Run Key:
```
reg delete /?
```
```
reg delete HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\Run -v “MS Update”
```
Check the critical "winlogin" shell key:
```
reg query "hklm\software\microsoft\windows nt\currentversion\winlogon" -v shell
```
Alternately use PowerShell ("..." - tab-complete is your friend!): 
```
get-itemproperty -path HKLM:\Software\...
```

***

## Windows Services
Get help with "sc," then run some queries":
```
sc /?
```
```
sc query | more
```
Alternatives to "sc," tasklist...wmic...PowerShell:
```
tasklist /?
```
```
tasklist /svc
```
```
wmic service /?
```
```
wmic service list full
```
```
wmic service where "name like '%spool%'" get name,displayname,state,status,pathname,processid
```
Replace "nnnn" with a process ID, from the previous command:
```
get-process -pid nnnn
```
Kill the process (note "-id" in place of "-pid," using the same "nnnn"):
```
stop-process -id nnnn
```
Check a service failure actions (will it just restart after you kill it?):
```
sc qfailure “spooler”
```
Stop a service by it's "short name," e.g. "spooler":
```
sc stop spooler
```
Use PowerShell WmiObject commandlets; what is the Defender service actually named?:
```
Get-WmiObject win32_service | ?{$_.Name -like '*defend*'} | select name,state,status
```
```
Get-WmiObject win32_service | ?{$_.Name -like '*windef*'} | select *
```
Pathname from the previous command reveals the "service" executable name. Get more info on the associated running process:
```
get-wmiobject win32_process | select * | where name -eq "msmpeng.exe" | select name,processid
```
Let's investigate 7045 events ("new service installed")..."-1" = query for the last 24 hours: 
```
$startdate= (get-date).adddays(-1);get-winevent -FilterHashtable @{logname= 'system'; id=7045; starttime=$startdate} | fl timecreated,message
```
Find details for services running in the context of a specific user ID, e.g. "bsmith" (as opposed to localservice, localsystem): 
```
Get-WmiObject win32_service | where startname -like "*bsmith" | select name,state,startname
```
To find the details associated with a service (specific dll) utilizing a registry key “service host group,” combine the following three commands, replacing “networkservice” and/or “winrm” with the service you are investigating (NOTE: sometimes legacy commands are still easiest, like "tasklist" for certain queries. Combine with PowerShell for max efficacy!): 
```
tasklist /svc /fi “services eq winrm”  [svchost.exe –k NetworkService –p]
```
```
get-itemproperty -path 'HKLM:\software\Microsoft\Windows NT\CurrentVersion\Svchost\' -v NetworkService
```
```
Get-ItemProperty -path 'HKLM:\system\ControlSet001\Services\*\parameters' | where servicedll | select psparentpath,servicedll | sls "winrm"
```

***

## Scheduled Tasks
Get help then query tasks:
```
schtasks /?
```
Query all tasks, format output as a "list," show advanced properties, and paginate output:
```
schtasks /query /fo list /v | more
```
Use PowerShell to find all running tasks:
```
get-scheduledtask | where state -eq running
```
Find tasks with name containing keyword "edge":
```
get-scheduledtask | where taskname -like “*edge*”
```
Get detailed task output (XML-file equivalent) for a specific task by name:
```
export-scheduledtask -taskname microsoftedgeupdatetaskmachineua
```
Get all tasks that do not contain taskpath of "Microsoft" (common tasks, not commonly abused):
```
get-scheduledtask | where taskpath -notlike “*Microsoft*”
```
Combine the following commands to investigate the "google chrome updater" taskname:
```
export-scheduledtask -taskname “google chrome updater”
```
Review the scheduled task XML files:
```
gci c:\windows\system32\tasks
```
Delete the task XML (tab-completion is your friend):
```
del c:\windows\system32\tasks\google…
```
Remove the scheduled task entry: 
```
unregister-scheduledtask -taskname “google chrome updater” -confirm:$false
```
Combine the next two commands to find all tasks for a specific user (“bsmith”) and unregister them:
```
get-ScheduledTask -taskpath "\" | Select-Object taskname, @{Name="Run-As";Expression={$_.principal.userid}} | where run-as -eq "bsmith"
```
```
get-ScheduledTask -taskpath "\" | Select-Object taskname, @{Name="Run-As";Expression={$_.principal.userid}} | where run-as -eq "bsmith" | select taskname | Unregister-ScheduledTask
```


***

## Event Logs (EVTX)
Use PowerShell to list all available Event Log sources: 
```
get-winevent -listlog *
```
Check for a specific log source, e.g. "Sysmon":
```
get-winevent -listlog * | where logname -like “*Sysmon*”
```
Query for a specific event ID, e.g. "4625":
```
get-winevent -FilterHashtable @{logname= 'security'; id=4625 | fl timecreated,message} | more
```
Count the number of "4625" (login failure) events:
```
get-winevent -FilterHashtable @{logname= 'security'; id=4625} | measure
```
Count the login failure events for a specific user, e.g. Administrator:
```
get-winevent -FilterHashtable @{logname='security';id=4625} | where {$_.properties[5].value -eq "Administrator"} | select timecreated,id | measure
```
Count the login success events for a specific user: 
```
get-winevent -FilterHashtable @{logname='security';id=4624} | where {$_.properties[5].value -eq "Administrator" -and $_.Properties[8].Value -eq 2} | select timecreated,id | measure
```

***

## Windows Firewall
Network Shell (netsh) can execute a command or run via interactive shell. Get some help, then some context-sensitive help:
```
netsh ?
```
```
netsh advfirewall ?
```
```
netsh advfirewall show currentprofile
```
If you wanted to enable the currentprofile. BE CAREFUL, don't lock yourself out of remote access:
```
netsh advfirewall set currentprofile on
```
Show rules by name:
```
netsh advfirewall firewall show rule name=all
```
Use PowerShell to explore further:
```
get-netconnectionprofile
```
```
get-netfirewallprofile -profile private
```
```
set-netfirewallprofile -profile private -enabled true
```
Show rules based on a specific filter, direction and action: 
```
get-netfirewallrule | where {$_.direction -eq “outbound” -and $_.action -eq “allow”}
```
Show rules based on a port filter, e.g. 445 (the source of all evil):
```
Get-NetFirewallPortFilter | where localport -eq 445 | get-netfirewallrule
```
Create a new rule to block outbound TCP port 444:
```
new-netfirewallrule -displayname "Block outbound TCP 444" -direction outbound -protocol TCP -RemotePort 444 -action block
```
Test your new rule (portquiz.net "listens" on all ports, though you should confirm before implementing the rule):
```
test-netconnection -p 444 portquiz.net
```

***

## User Accounts (Local and Active Directory)
Get some help, then query local group/account:
```
net user ?
```
```
net user
```
```
net localgroup administrators
```
```
net user administrator
```
Explore the "query" command:
```
query /?
```
```
query user /?
```
NOTE: You can abbreviate "query user" to "quser":
```
query user
```
```
query session
```
Query "network" sessions (SMB):
```
net sessions
```
User PowerShell to query a local user by name:
```
get-localuser -name administrator
```
Reset a local users password via "net user":
```
net user username password
```
Combine the last command and the next command to revoke an active "local" user session:
```
restart-computer -force
```
Combine the next two commands to log off a user from a local session by session # (find the session #, logoff that session, e.g. session "2"):
```
quser
```
```
logoff 2
```
To logoff a user on a remote host, e.g. session "2": 
```
quser /server:192.168.x.x
```
```
logoff 2 /server:192.168.x.x
```
Combine the following two commands to enumerate all logon sessions for multiple systems. The first command queries Active Directory (REQUIRES AD PowerShell module installed) for a list of servers, populating the variable. The second command runs on each server in the list, querying user sessions and returning hostname:
```
$servers = (get-adcomputer –filter *).name
```
```
invoke-command –computername $servers –scriptblock {quser;hostname} >> logged-in.txt
```
We can combine multiple commands covered previously in this list to log off a User from all logged in sessions on a remote HOST, e.g. "bsmith":
```
invoke-command -computername 192.168.x.x -scriptblock {$session = (query user | where-object {$_ -like "*bsmith*"}) -split '\s+' | select-object -index 2; logoff $session}
```
We can also populate a $servers variable via "Get-ADComputer" and logoff a user from all sessions on all AD Computer objects: 
```
$servers = (get-adcomputer -filter *).name
```
```
invoke-command -computername $servers -scriptblock {$session = (query user | where-object {$_ -like "*bsmith*"}) -split '\s+' | select-object -index 2; logoff $session}
```
IMPORTANT: The last two commands are extremely powerful for running any PowerShell command "at scale" via a list of Computers. OBVIOUSLY EXERCISE CAUTION.
***

## Processes
Explore running processes for a specific User:
```
tasklist /v /fi “username eq bsmith”
```
Get details regarding running processes, including "command line" (very useful!);
```
get-wmiobject win32_process | select name,executablepath,processid,parentprocessid,commandline
```
By process ID (nnnn):
```
get-wmiobject win32_process | where processid -eq nnnn | select name,executablepath,processid,parentprocessid,commandline
```
Find all process running locally associated with the Username "bsmith":
```
get-wmiobject win32_process | select name,@{Name="Username";expression={$_.getowner().Domain+"\"+$_.GetOwner().User}},executablepath,processid,parentprocessid,commandline | where username -like '*bsmith'
```
Run the last command against a REMOTE system to see all running processes for a specific User:
```
invoke-command -computername 192.168.x.x -scriptblock {get-wmiobject win32_process | select name,@{Name="Username";expression={$_.getowner().Domain+"\"+$_.GetOwner().User}},executablepath,processid,parentprocessid,commandline | where username -like '*bsmith'
Combine the next three commands to find processes for a specific user (“bsmith”), stop them, then confirm they are no longer running: <br />
`get-process -includeusername | where username -like “*bsmith”}
```
The above command gives us detailed output! We can simplify a bit, review output for a user and specific processname, then "kill" them! Let's find "bsmith" PowerShell processes:
```
invoke-command -computername 192.168.68.53 -scriptblock {get-process -includeusername | where {$_.username -like "*bsmith*" -and $_.processname -eq "powershell"}}
```
Since we know that "evil" often runs from an "AppData" directory, let's search for a specific user with running process commandline that contains "AppData":
```
invoke-command -ComputerName 192.168.1.x -scriptblock {get-wmiobject win32_process | select name,@{Name="Username";expression={$_.getowner().Domain+"\"+$_.GetOwner().User}},executablepath,processid,parentprocessid,commandline | where {($_.username -like '*bsmith') -and ($_.commandline -like '*appdata*')}}
```
If the output looks good (or actually "evil!"), kill 'em: 
```
invoke-command -computername 192.168.68.53 -scriptblock {get-process -includeusername | where {$_.username -like "*bsmith*" -and $_.processname -eq "powershell"} | stop-process -force}
```
You can (should!) re-run the command without the "stop-process" parameter to confirm the last command worked!

IMPORTANT: If you need to you can combine the last "stop-process" command using a $servers variable to "kill" processes across multiple hosts!

***

## File System
Get details about a specific, suspicious file: 
```
gci C:\users\bsmith\appdata\path-to-your-suspicious-file\your-file-name-here.ps1 | select mode,lastwritetime,creationtime,lastaccesstime,length,fullname,name
```
View the contents of a file on screen:
```
type c:\path\to\your\suspicious\file\random-name.ps1
```
Calculate the SHA256 hash of a file:
```
get-filehash -algorithm sha256 c:\path\to\your\suspicious\file\random-name.ps1
```
Combine the next three commands to search “writable” dirs for a specific user (change “bsmith” to your target user), to populate the $directories variable, then to search those directories for “.ps1” and “.exe” files created in the last “1” days (change ‘.adddays(-N)’ as needed):
```
Get-ChildItem -Directory -Recurse -Depth 1 -Force  C:\ -ErrorAction SilentlyContinue | where {(get-acl $_.fullname).access | where {($_.identityreference -eq "$env:computername\bsmith") -or ($_.identityreference -eq 'nt authority\authenticated users') -or ($_.identityreference -eq 'builtin\users') -or ($_.identityreference -eq "$env:computername\Users") -and ($_.filesystemrights -eq 'FullControl') -or ($_.filesystemrights -eq 'Modify') -or ($_.filesystemrights -eq 'Write')}}
```
```
$directories= Get-ChildItem -Directory -Recurse -Depth 1 -Force  C:\ -ErrorAction SilentlyContinue | where {(get-acl $_.fullname).access | where {($_.identityreference -eq "$env:computername\bsmith") -or ($_.identityreference -eq 'nt authority\authenticated users') -or ($_.identityreference -eq 'builtin\users') -or ($_.identityreference -eq "$env:computername\Users") -and ($_.filesystemrights -eq 'FullControl') -or ($_.filesystemrights -eq 'Modify') -or ($_.filesystemrights -eq 'Write')}}
```
Now, we’ll search those directories for “exe” files and “ps1” files created in the last day:
``` 
Get-ChildItem -path $directories.fullname -recurse -force -include @("*.ps1","*.exe") -ErrorAction SilentlyContinue | where {$_.Attributes -NotMatch "ReparsePoint" -and $_.Attributes -notmatch "System" -and $_.Attributes -notmatch "Hidden"} | where {$_.creationtime -ge (get-date).adddays(-1)} | select directory,name
```  
Combine the next five commands to populate the $directories variable with all “writable” dirs for a specific user (“bsmith”), search for all “.ps1” files in those directories, populate a list (txt file) with the full paths and filenames, review the list for accuracy, then delete those files, and finally confirm they are gone:
```
$directories= Get-ChildItem -Directory -Recurse -Depth 1 -Force C:\ -ErrorAction SilentlyContinue | Where-Object { (Get-Acl $_.FullName -ErrorAction SilentlyContinue).Access | Where-Object { (($_.IdentityReference -eq 'nt authority\authenticated users') -or ($_.IdentityReference -eq 'builtin\users') -or ($_.IdentityReference -eq "$env:computername\Users")) -and (($_.FileSystemRights -match 'FullControl') -or ($_.FileSystemRights -match 'Modify') -or ($_.FileSystemRights -match 'Write')) } }
```
```
(Get-ChildItem -path $directories.fullname -recurse -force -include @("*.ps1") -ErrorAction SilentlyContinue | where {$_.Attributes -NotMatch "ReparsePoint" -and $_.Attributes -notmatch "System" -and $_.Attributes -notmatch "Hidden"} | where {$_.creationtime -ge (get-date).adddays(-1)}).fullname | out-file files-to-delete.txt
```
Review files before deletion!:
```
type files-to-delete.txt
```
```
get-content .\files-to-delete.txt | remove-item -force
```
Confirm deletion:
```
(Get-ChildItem -path $directories.fullname -recurse -force -include @("*.ps1") -ErrorAction SilentlyContinue | where {$_.Attributes -NotMatch "ReparsePoint" -and $_.Attributes -notmatch "System" -and $_.Attributes -notmatch "Hidden"} | where {$_.creationtime -ge (get-date).adddays(-1)}).fullname
```

Use the following command to remotely search a file path for a specific file extension, or multiple extensions (add an entry after "*.ps1," separated by a comma and in double quotes). Adjust the path to meet your requirements and remember the cost of a query! Be as specific in your path as possible:
```
invoke-command -computername util1 -scriptblock {gci -path "c:\users\administrator\" -recurse -force -include @("*.ps1") -ErrorAction SilentlyContinue | select directory,name}
```


***

## Network
Netstat is awesome!:
```
netstat /?
```
There are many switches: -naob = no name resolution, all connections/listening ports, owning process ID, and executable associated: 
```
netstat -naob
```
Find "443" related connections (note that line wrap interferes a bit and you won't see the executable, on a different line):
```
netstat -naob | findstr /i “443”
```
I like netstat, but sometimes PowerShell is in order. Lets attempt to filter out "private" IP address ranges and filter on connection types (established, synsent, timewait):
```
(Get-NetTCPConnection | where {($_.state -eq "ESTABLISHED") -or ($_.state -eq "TimeWait") -or ($_.state -eq "SynSent") -and ($_.RemoteAddress -notlike "192.168.*") -and ($_.RemoteAddress -notlike "172.*") -and ($_.RemoteAddress -notlike "10.*") -and ($_.RemoteAddress -notlike "127.*")}).remoteaddress
```
## Artifacts at Scale in an AD Environment
We can use many of the aforementioned queries and combine them with some Active Directory queries to populate "computers/servers," and generally take advantage of "domain" creds for access/auth, WSMan capabilities (assuming they are enabled domain wide), etc. Examples below!

Pre-Req's include the Active Directory PowerShell module (already part of an AD Domain Controller, but you'll need to add it an Analyst System):
```
Add-WindowsFeature  RSAT-AD-Tools,  RSAT-DNS-Server, RSAT-DHCP, GPMC
```
NOTE: That only installs the modules I generally care about: general AD tools/interfaces, DNS, DHCP and Group Policy management consoles. 

Let's start by populating a list of computers via AD queries (there are lots of ways to do this, multiple examples below depending on what you are looking for):

Populate a variables named $servers with "enabled" computers in the "Servers" OU in the test.local domain: 
```
$servers = (get-adcomputer -filter {enabled -eq $true} -searchbase "ou=servers,dc=test,dc=local").name
```
What if we just want "enabled" database servers?:
```
$servers = (get-adcomputer -filter {enabled -eq $true -and name -like "*db*"} -searchbase "ou=servers,dc=cah3,dc=local").name
```
What if we want "enabled" database servers running Windows 2022?:
```
$servers = (get-adcomputer -filter {enabled -eq $true -and name -like "*db*" -and operatingsystem -like "*2022*"} -searchbase "ou=servers,dc=cah3,dc=local").name
```
NOTE: You can also use - 'operatingsystem -notlike "*Server*"' to find Workstations, etc., etc. You can pipe the output of these commands to another command, as opposed to populating a variable! The nice thing about the variable, is you can check the contents by typing the variable name into your PowerShell prompt and mashing the "Enter" key!

Assuming you've come up with a list of computers, you can "cull" the list (test for connectivity), then run a remote command to populate an artifact search at scale (NOTE - we'll use the $servers variable from the previous steps). 

First, let's make sure our target servers are alive/reachable, then update the variable:
```
$activeservers = $servers | Where-Object {test-connection -computername $_ -count 1 -quiet} 
```
Next, let's run a simple command and output to screen as a test:
```
invoke-command -ComputerName $activeservers -scriptblock {hostname}
```
**IMPORTANT**: We will continue to use these variables for the commands below!

Check processes for a specific user:
```
invoke-command -ComputerName $activeservers -scriptblock {hostname; tasklist /v /fi “username eq administrator”}
```
Now, let's query all active servers in our list for all running processes and output those to a CSV file, grouped and sorted by "PSComputerName" (an auto-populated attribute when running 'invoke-command'):
```
$processqueryresults = invoke-command -ComputerName $activeservers -scriptblock {get-wmiobject win32_process | select-object name,processid,executablepath,commandline}
```
```
$processqueryresults | select pscomputername,name,processid,executablepath,commandline | Sort-Object pscomputername -Descending | Export-Csv -path .\servers-processes.csv -NoTypeInformation
```
What about Scheduled Tasks (output to screen)?:
```
invoke-command -ComputerName $activeservers -scriptblock {get-scheduledtask | where taskpath -notlike “*Microsoft*” | select pscomputername,taskname,principal,triggers}
```
How about all ".ps1" files modified in the last day within the "C:\Users" folders, output to CSV? (combine the next two commands):
```
$poshscriptcheckresults = invoke-command -ComputerName $activeservers -scriptblock {Get-ChildItem -path "c:\users" -recurse -force -include @("*.ps1") -ErrorAction SilentlyContinue | where {$_.Attributes -NotMatch "ReparsePoint" -and $_.Attributes -notmatch "System" -and $_.Attributes -notmatch "Hidden"} | where {$_.creationtime -ge (get-date).adddays(-1)} | select pscomputername, directory,name}
```
```
$poshscriptcheckresults | select pscomputername,directory,name | Sort-Object pscomputername -descending | export-csv -path .\servers-new-posh-files.csv
```
How about network sockets, output to CSV? Sorry, this is ugly...but it attempts to filter out private IP address ranges and add process, which is extra effort with get-nettcpconnections...(sometimes, 'netstat' is the way to go):
```
$networkqueryresults = invoke-command -ComputerName $activeservers -scriptblock {(Get-NetTCPConnection | where {($_.state -eq "ESTABLISHED") -or ($_.state -eq "CloseWait") -or ($_.state -eq "SynSent") -and ($_.RemoteAddress -notlike "192.168.*") -and ($_.RemoteAddress -notlike "172.*") -and ($_.RemoteAddress -notlike "10.*") -and ($_.RemoteAddress -notlike "127.*")}) | select localaddress, localport, remoteaddress, remoteport, state, @{Name="ProcessName";expression={(get-process -id $_.owningprocess -ErrorAction SilentlyContinue).ProcessName}}}
```
```
$networkqueryresults | select pscomputername,localaddress,localport,remoteaddress,remoteport,state,processname | Sort-Object pscomputername -Descending | Export-Csv -path .\network-sockets.csv -NoTypeInformation
```
Last but definitely NOT least...what about EVTX logs from remote hosts? Let's start by just grabbing the "Security" category and copying to our local, analyst system: 
```
$evtxCategories = @("Security")
$localDestination = "C:\EventLogs"
$searchBase = "OU=Servers,DC=test,DC=local"

# Populate hosts from AD
$remoteHosts = Get-ADComputer -Filter { Enabled -eq $true } -SearchBase $searchBase |
    Select-Object -ExpandProperty Name

foreach ($remoteHost in $remoteHosts) {
    if (Test-Connection -ComputerName $remoteHost -Count 1 -Quiet) {
        Write-Host "$remoteHost is reachable, proceeding..." -ForegroundColor Green

        foreach ($category in $evtxCategories) {
            $remotePath = "\\$remoteHost\C$\Windows\System32\winevt\Logs\$category.evtx"
            $localPath = "$localDestination\$remoteHost"

            New-Item -ItemType Directory -Path $localPath -Force | Out-Null

            Write-Host "  Copying $category.evtx from $remoteHost..." -ForegroundColor Cyan
            Copy-Item -Path $remotePath -Destination $localPath
            Write-Host "  Done." -ForegroundColor Green
        }
    } else {
        Write-Host "$remoteHost is unreachable, skipping." -ForegroundColor Red
    }
}
```
What if we want to enumerate potential Kerberoasting Events on a DC? The following command searches for the "Session Key Encryption Type" of RC4 (0x17), which represents the client (ticket requestor) advertising RC4 encryption (not necessarily "evil" but definitely "sus")...change the DC/domain: 
```
Invoke-Command -ComputerName dc1.domain.local -ScriptBlock {
    $XPath = "*[System[(EventID=4769)]] and *[EventData[Data[@Name='SessionKeyEncryptionType']='0x17']]"
    Get-WinEvent -LogName Security -FilterXPath $XPath |
      Select-Object TimeCreated,
        @{n='Account';e={$_.Properties[0].Value}},
        @{n='Service';e={$_.Properties[2].Value}},
        @{n='ClientIP';e={$_.Properties[9].Value}}
}
```
What if you find a "sus" IP and want to see if there was logon activity (4624 = successful login; adjust event as desired) on a remote system (change the IP and Domain):
```
Invoke-Command -ComputerName app1.domain.local -ScriptBlock {
    $XPath = "*[System[(EventID=4624)]] and *[EventData[Data[@Name='IpAddress']='10.10.101.89']]"

    Get-WinEvent -LogName Security -FilterXPath $XPath | ForEach-Object {
    $xml = [xml]$_.ToXml()
    [PSCustomObject]@{
        TimeCreated = $_.TimeCreated
        Account     = ($xml.Event.EventData.Data | Where-Object Name -eq 'TargetUserName').'#text'
        LogonType   = ($xml.Event.EventData.Data | Where-Object Name -eq 'LogonType').'#text'
        SourceIP    = ($xml.Event.EventData.Data | Where-Object Name -eq 'IpAddress').'#text'
        Workstation = ($xml.Event.EventData.Data | Where-Object Name -eq 'WorkstationName').'#text'
    }
  }
}
```
Obviously some complexity and lots of possibilities!!!
***
## WORK-IN-PROGRESS - Stay Tuned!