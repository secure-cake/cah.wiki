What IOCs are you looking for? Start with a category (e.g. "Running Process" or "Scheduled Tasks"), then review suggested Commands below!

# Windows Commands - Windows PowerShell & Misc CMD

_NOTE: "Ctrl + L" = Clear the Screen!_<br />

## WSMan/PowerShell Remoting:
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

## Windows Registry (reg commands):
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

## Windows Services:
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

## Scheduled Tasks:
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

## Event Logs:
`get-winevent -listlog *`<br />
(lists all available event log sources)<br />
`get-winevent -listlog * | where logname -like “*Sysmon*”`
(do we have Sysmon logs?)<br />  
`get-winevent -FilterHashtable @{logname= 'security'; id=4625 | fl timecreated,message} | more`<br />
(search the Security log for event ID 4625, show time created and message, paginate output)<br />
`get-winevent -FilterHashtable @{logname= 'security'; id=4625} | measure`<br />
(count entries)<br />
`get-winevent -FilterHashtable @{logname='security';id=4625} | where {$_.properties[5].value -eq "Administrator"} | select timecreated,id | measure`<br />
`get-winevent -FilterHashtable @{logname='security';id=4624} | where {$_.properties[5].value -eq "Administrator" -and $_.Properties[8].Value -eq 2} | select timecreated,id | measure`<br />

***

## Firewall:
`netsh ?`<br />	
`netsh advfirewall ?`<br />
`netsh advfirewall show currentprofile`<br />
(if the currentprofile were “Off,” you could enable via the command below)<br />
`netsh advfirewall set currentprofile on`<br />
(be careful enabling this without first confirming access!)<br />
`netsh advfirewall firewall show rule name=all`<br />
`get-netconnectionprofile`<br />
`get-netfirewallprofile -profile private`<br />
`set-netfirewallprofile -profile private -enabled true`<br />
`get-netfirewallrule | where {$_.direction -eq “outbound” -and $_.action -eq “allow”}`<br />
(show all outbound allow rules for all profiles)<br />
`Get-NetFirewallPortFilter | where localport -eq 445 | get-netfirewallrule`<br />
(show all rules where localport is 445)<br />
`new-netfirewallrule -displayname "Block outbound TCP 444" -direction outbound -protocol TCP -RemotePort 444 -action block`<br />
(make a rule to block outbound TCP 444 for all profiles)<br />
`test-netconnection -p 444 portquiz.net`<br />
(test rule blocking outbound TCP 444...should now fail!)<br />

***

## User Accounts:
`net user ?`<br />
`net user`<br />
`net localgroup administrators`<br />
`net user administrator`<br />
`query /?`<br />
`query user /?`<br />
`query user`<br />
(you can abbreviate this and use “quser”)
`query session`<br />
`net sessions`<br />
(this is particularly useful for seeing active SMB sessions)<br />
`get-localuser -name administrator`<br />
`net user username password`<br />
(reset user password) <br />
`restart-computer -force`<br /><br />
Combine the next two commands to log off a user by session #:  <br />
`quser`<br />
(non-PowerShell commands to show user sessions; pass “session #” to next command)<br />
`logoff 2`<br />
(you can re-run the previous command to confirm)<br />
Combine the following two commands to enumerate logon sessions for a user on multiple systems. The first command queries Active Directory for a list of servers, populating the variable. The second command runs on each server in the list, querying user sessions and returning hostname:<br />
`$servers = (get-adcomputer –filter *).name` <br />
`invoke-command –computername $servers –scriptblock {quser;hostname} >> logged-in.txt` <br />


***

## Processes:
`tasklist /v /fi “username eq bsmith”`<br />
(tasklist is cmd but simple and has built-in filtering for a “username”)<br />
`get-wmiobject win32_process | select name,executablepath,processid,parentprocessid,commandline1<br />
`get-wmiobject win32_process | where processid -eq nnnn | select name,executablepath,processid,parentprocessid,commandline`<br />
`get-wmiobject win32_process | select name,@{Name="Username";expression={$_.getowner().Domain+"\"+$_.GetOwner().User}},executablepath,processid,parentprocessid,commandline | where username -like '*bsmith'`<br /><br />
Combine the next three commands to find processes for a specific user (“bsmith”), stop them, then confirm they are no longer running: <br />
`get-process -includeusername | where username -like “*bsmith”`
(verify selection)<br />
`get-process -includeusername | where username -like “*bsmith” | stop-process -force`<br />
(stop all processes running in the context of the bsmith account)<br />
`get-process -includeusername | where username -like “*bsmith”`<br />
(confirm success)<br />

***

## File System:
`gci C:\users\bsmith\appdata\path-to-your-suspicious-file\your-file-name-here.ps1 | select mode,lastwritetime,creationtime,lastaccesstime,length,fullname,name`<br />
(get details regarding a suspicious file)<br />
`type c:\path\to\your\suspicious\file\random-name.ps1`<br />
(view contents of a suspicious file)<br />
`get-filehash -algorithm sha256 c:\path\to\your\suspicious\file\random-name.ps1`<br />
(get the sha256 hash value of a suspicious files)<br /><br />
Combine the next three commands to search “writable” dirs for a specific user (change “bsmith” to your target user), to populate the $directories variable, then to search those directories for “.ps1” and “.exe” files created in the last “1” days (change ‘.adddays(-N)’ as needed):<br /> 
`Get-ChildItem -Directory -Recurse -Depth 1 -Force  C:\ -ErrorAction SilentlyContinue | where {(get-acl $_.fullname).access | where {($_.identityreference -eq "$env:computername\bsmith") -or ($_.identityreference -eq 'nt authority\authenticated users') -or ($_.identityreference -eq 'builtin\users') -or ($_.identityreference -eq "$env:computername\Users") -and ($_.filesystemrights -eq 'FullControl') -or ($_.filesystemrights -eq 'Modify') -or ($_.filesystemrights -eq 'Write')}}`<br />
`$directories= Get-ChildItem -Directory -Recurse -Depth 1 -Force  C:\ -ErrorAction SilentlyContinue | where {(get-acl $_.fullname).access | where {($_.identityreference -eq "$env:computername\bsmith") -or ($_.identityreference -eq 'nt authority\authenticated users') -or ($_.identityreference -eq 'builtin\users') -or ($_.identityreference -eq "$env:computername\Users") -and ($_.filesystemrights -eq 'FullControl') -or ($_.filesystemrights -eq 'Modify') -or ($_.filesystemrights -eq 'Write')}}`<br />
Now, we’ll search those directories for “exe” files and “ps1” files created in the last day:<br /> 
`Get-ChildItem -path $directories.fullname -recurse -force -include @("*.ps1","*.exe") -ErrorAction SilentlyContinue | where {$_.Attributes -NotMatch "ReparsePoint" -and $_.Attributes -notmatch "System" -and $_.Attributes -notmatch "Hidden"} | where {$_.creationtime -ge (get-date).adddays(-1)} | select directory,name`<br /><br />  
Combine the next five commands to populate the $directories variable with all “writable” dirs for a specific user (“bsmith”), search for all “.ps1” files in those directories, populate a list (txt file) with the full paths and filenames, review the list for accuracy, then delete those files, and finally confirm they are gone:<br />
`$directories= Get-ChildItem -Directory -Recurse -Depth 1 -Force  C:\ -ErrorAction SilentlyContinue | where {(get-acl $_.fullname).access | where {($_.identityreference -eq "$env:computername\bsmith") -or ($_.identityreference -eq 'nt authority\authenticated users') -or ($_.identityreference -eq 'builtin\users') -or ($_.identityreference -eq "$env:computername\Users") -and ($_.filesystemrights -eq 'FullControl') -or ($_.filesystemrights -eq 'Modify') -or ($_.filesystemrights -eq 'Write')}}`<br />
`(Get-ChildItem -path $directories.fullname -recurse -force -include @("*.ps1") -ErrorAction SilentlyContinue | where {$_.Attributes -NotMatch "ReparsePoint" -and $_.Attributes -notmatch "System" -and $_.Attributes -notmatch "Hidden"} | where {$_.creationtime -ge (get-date).adddays(-1)}).fullname | out-file files-to-delete.txt`<br />
`type files-to-delete.txt`<br />
(confirm file selection before deleting)<br />
`get-content .\files-to-delete.txt | remove-item -force`<br />
`(Get-ChildItem -path $directories.fullname -recurse -force -include @("*.ps1") -ErrorAction SilentlyContinue | where {$_.Attributes -NotMatch "ReparsePoint" -and $_.Attributes -notmatch "System" -and $_.Attributes -notmatch "Hidden"} | where {$_.creationtime -ge (get-date).adddays(-1)}).fullname`<br />
(confirm deletion was successful)<br />
Use the following command to remotely search a file path for a specific file extension, or multiple extensions (add an entry after "*.ps1," separated by a comma and in double quotes). Adjust the path to meet your requirements and remember the cost of a query! Be as specific in your path as possible:<br />
`invoke-command -computername util1 -scriptblock {gci -path "c:\users\administrator\" -recurse -force -include @("*.ps1") -ErrorAction SilentlyContinue | select directory,name} `<br />


***

## Network:
`netstat -naob`<br />
`netstat -naob | findstr /i “443”`<br />
(look for network sockets using port 443)<br />
`(Get-NetTCPConnection | where {($_.state -eq "ESTABLISHED") -or ($_.state -eq "TimeWait") -or ($_.state -eq "SynSent") -and ($_.RemoteAddress -notlike "192.168.*") -and ($_.RemoteAddress -notlike "172.*") -and ($_.RemoteAddress -notlike "10.*") -and ($_.RemoteAddress -notlike "127.*")}).remoteaddress`<br />
(search for all established connections, excluding common 'private' IP address ranges...looking for "external" connections)<br /> 


***
## WORK-IN-PROGRESS - Stay Tuned!