# Windows Commands - Windows PowerShell & Misc CMD
## WSMan/PowerShell Remoting:
`enter-pssession -computername 192.168.x.x`<br />
(start interactive session with 192.168.x.x)<br />
`exit-pssession`<br />
(stop interactive session)<br />
`test-netconnection 192.168.x.x -port 5985`<br />
(test connectivity from 192.168.x.x to tcp port 5985, default WS-Man HTTP port)<br />
`test-wsman -computername 192.168.x.x`<br />
(test ws-man to 192.168.x.x)<br />
`set-item wsman:\localhost\client\trustedhosts -value ‘192.168.x.x’ -Concatenate`<br />
(add 192.168.x.x to local trustedhosts)<br />
`winrs -r:192.168.x.x hostname`<br />
(use winrs to execute the hostname command against 192.168.x.x)<br />
`invoke-command -computername 192.168.x.x -scriptblock {hostname}`
(invoke a simple powershell "hostname" test command against 192.168.x.x)<br />
`invoke-command -computername 192.168.x.x -ScriptBlock {hostname; get-process | where name -like "*spool*" | select name,id,pscomputername}`<br />
(combine multiple commands via “;” separator)<br /><br />
Combine the next five commands to build a server list, populate the $servers variable, then execute a command against all systems in the list:<br /> 
`echo 192.168.x.x >> serverlist.txt`<br />
`echo 192.168.y.y >> serverlist.txt`<br />
(“>>” appends string to text file)<br />
`type serverlist.txt`<br />
(verify server list contents)<br />
`$servers = get-content .\serverlist.txt`<br />
(populate $servers variable from text file)<br />
`invoke-command -computername $servers -scriptblock {get-process | where name -like “*spool*” | select name,id,pscomputername}`<br />
(get processes with "spool" in the name from all servers in your list of servers)<br /><br />
Continuing from the last five commands, using the same variable, we can “kill” the “spool” process:<br />
`invoke-command -computername $servers -scriptblock {get-process | where name -like “*spool*” | stop-process -force -passthru}`<br /><br />
Similar to the last sets of commands, we can use the same logic to find a suspicious file, then delete the file from all servers in our list:<br /> 
`$servers = get-content serverlist.txt`<br />
`invoke-command -computername $servers -ScriptBlock {get-childitem -path c:\windows\temp\ -filter *.log}`<br />
`invoke-command -computername $servers -ScriptBlock {get-childitem -path c:\windows\temp\ -filter silconfig.log | Remove-Item -Force}`<br />
`invoke-command -computername $servers -ScriptBlock {get-childitem -path c:\windows\temp\ -filter *.log}`<br />
(confirm deletion)<br /><br />
Similar to the last sets of commands, we can use the same logic to check status of the firewall, then add a firewall rule on all of the servers in our list: <br />
`$servers = get-content serverlist.txt`<br />
`invoke-command -computername $servers -ScriptBlock {Get-NetFirewallProfile | select name,enabled}`
(confirm firewall status)<br />
`invoke-command -computername $servers -scriptblock {New-NetFirewallRule -Name "Deny UDP 5566 Outbound" -DisplayName "Deny UDP 5566 Outbound" -Protocol UDP -RemotePort 5566 -Direction Outbound -Action Block}`<br /><br />
Similar to the last sets of commands, change hosts file “DNS” entry for “boattrader.net” on a list of servers: <br />
 `$servers = get-content serverlist.txt	`<br />
`invoke-command -computername $servers -scriptblock {$hostfile="c:\windows\system32\drivers\etc\hosts"; try { "127.0.0.1   boattrader.net" | Add-Content $hostfile -Erroraction Stop -passthru} catch {$error[0]}}`<br /><br /> 
Add a firewall rule on a single host to block WSMan HTTP port from an IP address, then remove that same rule:<br /> 
`invoke-command -computername 192.168.x.x -scriptblock {New-NetFirewallRule -Name "Deny 5985 Inbound from .XX" -DisplayName "Deny 5985 Inbound from .XX" -Protocol TCP -LocalPort 5985 -Direction Inbound -RemoteAddress 192.168.x.NN -Action Block}`<br /> 
`invoke-command -computername 1921.68.x.x -scriptblock {Remove-NetFirewallRule -Name "Deny 5985 Inbound from .XX"}`<br />
(remove the rule you just created)<br /> 
Options for defining “remote address” ranges for the preceding firewall commands: <br />
  -RemoteAddress 192.168.68.1-192.168.68.10		(range of addresses)<br />
  -RemoteAddress 192.168.68.128/25  			(subnet)<br /><br />
Lookup the existing firewall rules related to WinRM: <br />
`invoke-command -computername 192.168.x.x -scriptblock {get-NetFirewallRule -displayName "windows remote management (http-in)"}`<br /><br /> 
Check current address filters for the “Domain/Private” WinRM profile rule:<br />
`invoke-command -computername 192.168.x.x -scriptblock {get-NetFirewallRule -Name "winrm-http-in-tcp" | Get-NetFirewallAddressFilter}`<br /><br /> 
Update the existing rule to restrict inbound WinRM to a specific address range (don’t lock yourself out!):<br />
`invoke-command -computername 192.168.x.x -scriptblock {get-NetFirewallRule -Name "winrm-http-in-tcp" | Get-NetFirewallAddressFilter | Set-NetFirewallAddressFilter -RemoteAddress 192.168.68.1-192.168.68.10}`<br />


***

## Registry:
`reg /?`<br />
`reg query /?`<br />
`reg query hkcu\software\microsoft\windows\currentversion\run`<br />
`reg query hkcu\software\microsoft\windows\currentversion\runonce`<br />
(may not exist!)<br />
`reg delete /?`<br />
`reg delete HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\Run -v “MS Update”`<br />
`reg query "hklm\software\microsoft\windows nt\currentversion\winlogon" -v shell`<br />
`get-itemproperty -path HKLM:\Software\...` [tab-complete is your friend!]<br />

***

## Services:
`sc /?`<br />
`sc query | more`<br />
`tasklist /?`<br />
`tasklist /svc`<br />
 `wmic service /?`<br />
`wmic service list full`<br />
`wmic service where "name like '%spool%'" get name,displayname,state,status,pathname,processid`<br /> 
`get-process -pid nnnn`<br />
(replace “nnnn” with the process ID from the previous step)<br />
`stop-process -id nnnn`<br />
(note “-id” as opposed to “-pid”)<br />
`sc qfailure “spooler”`<br />
(note “failure actions”)<br />
`sc stop spooler`<br />
(referred to as the “short name,” as opposed to display name)<br />
`Get-WmiObject win32_service | ?{$_.Name -like '*defend*'} | select name,state,status`<br />
`get-WmiObject win32_service | ?{$_.Name -like '*windef*'} | select *`<br />
`get-wmiobject win32_process | select * | where name -eq "msmpeng.exe" | select name,processid`<br />
`$startdate= (get-date).adddays(-1);get-winevent -FilterHashtable @{logname= 'system'; id=7042; starttime=$startdate} | fl timecreated,message`<br />
(look for update service events)<br />
`Get-WmiObject win32_service | where startname -like "*bsmith" | select name,state,startname`<br /><br />
To find the details associated with a service utilizing a registry key “service host group,” combine the following three commands, replacing “networkservice” and/or “winrm” with the service you are investigating: <br />
`tasklist /svc /fi “services eq winrm”  [svchost.exe –k NetworkService –p]`<br />
`get-itemproperty -path 'HKLM:\software\Microsoft\Windows NT\CurrentVersion\Svchost\' -v NetworkService`<br />
`Get-ItemProperty -path 'HKLM:\system\ControlSet001\Services\*\parameters' | where servicedll | select psparentpath,servicedll | sls "winrm"`<br />

***

## Scheduled Tasks:
`schtasks /?
`schtasks /query /fo list /v | more  
           (query all tasks, format output as “list,” show advanced properties, and paginate the output) 
`get-scheduledtask | where state -eq running 	(show all “running” tasks)
`get-scheduledtask | where taskname -like “*edge*” (fine “edge” related tasks)
`export-scheduledtask -taskname microsoftedgeupdatetaskmachineua 
`get-scheduledtask | where taskpath -notlike “*Microsoft*”
`export-scheduledtask -taskname “google chrome updater” 
`gci c:\windows\system32\tasks
`del c:\windows\system32\tasks\google… (tab-completion is your friend!)
`unregister-scheduledtask -taskname “google chrome updater” -confirm:$false
Combine the next two commands to find all tasks for a specific user (“bsmith”) and unregister them:
`get-ScheduledTask -taskpath "\" | Select-Object taskname, @{Name="Run-As";Expression={$_.principal.userid}} | where run-as -eq "bsmith" 
`get-ScheduledTask -taskpath "\" | Select-Object taskname, @{Name="Run-As";Expression={$_.principal.userid}} | where run-as -eq "bsmith" | select taskname | Unregister-ScheduledTask 

Event Logs:
`get-winevent -listlog *	(lists all available event log sources)
`get-winevent -listlog * | where logname -like “*Sysmon*”	(do we have Sysmon logs?)  
`get-winevent -FilterHashtable @{logname= 'security'; id=4625 | fl timecreated,message} | more
  (search the Security log for event ID 4625, show time created and message, paginate output)
`get-winevent -FilterHashtable @{logname= 'security'; id=4625} | measure   (count entries)
`get-winevent -FilterHashtable @{logname='security';id=4625} | where {$_.properties[5].value -eq "Administrator"} | select timecreated,id | measure
`get-winevent -FilterHashtable @{logname='security';id=4624} | where {$_.properties[5].value -eq "Administrator" -and $_.Properties[8].Value -eq 2} | select timecreated,id | measure
Firewall:
`netsh ?	
`netsh advfirewall ?
`netsh advfirewall show currentprofile
    (if the currentprofile were “Off,” you could enable via the command below)
`netsh advfirewall set currentprofile on   (IRL, be careful enabling this without first confirming access!)
`netsh advfirewall firewall show rule name=all
`get-netconnectionprofile
`get-netfirewallprofile -profile private
`set-netfirewallprofile -profile private -enabled true
`get-netfirewallrule | where {$_.direction -eq “outbound” -and $_.action -eq “allow”}
`Get-NetFirewallPortFilter | where localport -eq 445 | get-netfirewallrule
`new-netfirewallrule -displayname "Block outbound TCP 444" -direction outbound -protocol TCP -RemotePort 444 -action block
`test-netconnection -p 444 portquiz.net	(should now fail!)
User Accounts:
`net user ?
`net user
`net localgroup administrators
`net user administrator
`query /?
`query user /?
`query user			(you can abbreviate this and use “quser”)
`query session
`net sessions			(this is particularly useful for seeing active SMB sessions)
`get-localuser -name administrator
`net user username password	(reset user password) 
`restart-computer -force
Combine the next two commands to log off a user by session #:  
`quser		(non-PowerShell commands to show user sessions; pass “session #” to next command)
`logoff 2	(you can re-run the previous command to confirm)
  

Processes:
`tasklist /v /fi “username eq bsmith”	(tasklist is cmd but simple and has built-in filtering for a “username”)
`get-wmiobject win32_process | select name,executablepath,processid,parentprocessid,commandline
`get-wmiobject win32_process | where processid -eq nnnn | select name,executablepath,processid,parentprocessid,commandline 
`get-wmiobject win32_process | select name,@{Name="Username";expression={$_.getowner().Domain+"\"+$_.GetOwner().User}},executablepath,processid,parentprocessid,commandline | where username -like '*bsmith'
Combine the next three commands to find processes for a specific user (“bsmith”), stop them, then confirm they are no longer running: 
`get-process -includeusername | where username -like “*bsmith”	(verify selection)
`get-process -includeusername | where username -like “*bsmith” | stop-process -force 
`get-process -includeusername | where username -like “*bsmith”	 (confirm success)

File System:
`gci C:\users\bsmith\appdata\path-to-your-suspicious-file\your-file-name-here.ps1 | select mode,lastwritetime,creationtime,lastaccesstime,length,fullname,name
`type c:\path\to\your\suspicious\file\random-name.ps1
`get-filehash -algorithm sha256 c:\path\to\your\suspicious\file\random-name.ps1
Combine the next three commands to search “writable” dirs for a specific user (change “bsmith” to your target user), to populate the $directories variable, then to search those directories for “.ps1” and “.exe” files created in the last “1” days (change ‘.adddays(-N)’ as needed): 
`Get-ChildItem -Directory -Recurse -Depth 1 -Force  C:\ -ErrorAction SilentlyContinue | where {(get-acl $_.fullname).access | where {($_.identityreference -eq "$env:computername\bsmith") -or ($_.identityreference -eq 'nt authority\authenticated users') -or ($_.identityreference -eq 'builtin\users') -or ($_.identityreference -eq "$env:computername\Users") -and ($_.filesystemrights -eq 'FullControl') -or ($_.filesystemrights -eq 'Modify') -or ($_.filesystemrights -eq 'Write')}}	 (find “writable” dir, change “bsmith” to target user)
>$directories= Get-ChildItem -Directory -Recurse -Depth 1 -Force  C:\ -ErrorAction SilentlyContinue | where {(get-acl $_.fullname).access | where {($_.identityreference -eq "$env:computername\bsmith") -or ($_.identityreference -eq 'nt authority\authenticated users') -or ($_.identityreference -eq 'builtin\users') -or ($_.identityreference -eq "$env:computername\Users") -and ($_.filesystemrights -eq 'FullControl') -or ($_.filesystemrights -eq 'Modify') -or ($_.filesystemrights -eq 'Write')}}
Now, we’ll search those directories for “exe” files and “ps1” files created in the last day: 
`Get-ChildItem -path $directories.fullname -recurse -force -include @("*.ps1","*.exe") -ErrorAction SilentlyContinue | where {$_.Attributes -NotMatch "ReparsePoint" -and $_.Attributes -notmatch "System" -and $_.Attributes -notmatch "Hidden"} | where {$_.creationtime -ge (get-date).adddays(-1)} | select directory,name  
Combine the next five commands to populate the $directories variable with all “writable” dirs for a specific user (“bsmith”), search for all “.ps1” files in those directories, populate a list (txt file) with the full paths and filenames, review the list for accuracy, then delete those files, and finally confirm they are gone:
`$directories= Get-ChildItem -Directory -Recurse -Depth 1 -Force  C:\ -ErrorAction SilentlyContinue | where {(get-acl $_.fullname).access | where {($_.identityreference -eq "$env:computername\bsmith") -or ($_.identityreference -eq 'nt authority\authenticated users') -or ($_.identityreference -eq 'builtin\users') -or ($_.identityreference -eq "$env:computername\Users") -and ($_.filesystemrights -eq 'FullControl') -or ($_.filesystemrights -eq 'Modify') -or ($_.filesystemrights -eq 'Write')}}
`(Get-ChildItem -path $directories.fullname -recurse -force -include @("*.ps1") -ErrorAction SilentlyContinue | where {$_.Attributes -NotMatch "ReparsePoint" -and $_.Attributes -notmatch "System" -and $_.Attributes -notmatch "Hidden"} | where {$_.creationtime -ge (get-date).adddays(-1)}).fullname | out-file files-to-delete.txt
`type files-to-delete.txt
`get-content .\files-to-delete.txt | remove-item -force
`(Get-ChildItem -path $directories.fullname -recurse -force -include @("*.ps1") -ErrorAction SilentlyContinue | where {$_.Attributes -NotMatch "ReparsePoint" -and $_.Attributes -notmatch "System" -and $_.Attributes -notmatch "Hidden"} | where {$_.creationtime -ge (get-date).adddays(-1)}).fullname
Network:
`netstat -naob
`netstat -naob | findstr /i “443”
`(Get-NetTCPConnection | where {($_.state -eq "ESTABLISHED") -or ($_.state -eq "TimeWait") -or ($_.state -eq "SynSent") -and ($_.RemoteAddress -notlike "192.168.*") -and ($_.RemoteAddress -notlike "172.*") -and ($_.RemoteAddress -notlike "10.*") -and ($_.RemoteAddress -notlike "127.*")}).remoteaddress 

