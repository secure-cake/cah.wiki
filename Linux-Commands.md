## Shell Commands (Ubuntu/Bash)
### Networking/SSH: 
View "brief" IP address info:
```
ip -br a
```
Remote Secure Shell session to 192.168.x.x:
```
ssh security@192.168.x.x
```
Show "last login" info for the local host:
```
lastlog
```
View IPTables firewall info:
```
iptables --help
```
You'll need to interact as "root" to List all firewall rules:
```
sudo iptables -L
```
Netstat is everywhere!:
```
netstat --help
```
But syntax is a little different from Windows, "-antuep" = all connections, no name resolution, tcp and udp, extended info, and associated program:
```
netstat -antuep
```
Lets filter/sort using "awk": show the fifth column (IP address), sorted and Unique values:
```
netstat -antuep | awk ‘{ print $5 }’ | sort -u
```
Run a search for a specific IP every two seconds (intermittent, C2?): 
```
$while :; do sudo netstat -antup | grep 13.248.243.5 | grep -i ESTAB; sleep 2; done
```

***
### File System:
Use "df" to get file system info (that's two dashes in the command below):
```
df --help
```
View file-system type and sizes in "human readable" format:
```
df -Th
```
Find all "*.sh" (shell script) files in the current directory:
```
find ./ -type f -name *.sh
```
Find all files in the current directory that were modified between two specified dates, output errors to "null":
```
find ./ -type f -name "*" -newermt 2026-4-15 ! -newermt 2026-4-20 2>/dev/null
```
Find all "executable" files, starting at the "root" (/) of the file system, that were modified between specified dates: 
```
sudo find / -type f -perm /111 -newermt 2024-12-1 ! -newermt 2024-12-20 2>/dev/null
```
Show details about a specified file:
```
stat /home/security/cah/scripts/update.sh
```
Calculate the SHA256 hash value for a specified file:
```
sha256sum /home/security/cah/scripts/update.sh
```
Find all executable files modified between specified dates, calculate the SHA256 hash value, and write the output to a file:
```
sudo find / -type f -perm /111 -newermt 2024-12-1 ! -newermt 2024-12-20 -exec sha256sum {} \; 2>/dev/null` >> exe-hash-values.txt
```
Find all configuration files modified between specified dates: 
```
sudo find /etc -type f -name *.conf -newermt 2024-12-1 ! -newermt 2024-12-20 2>/dev/null
```
View the contents of some critical files related to SSH: 
```
sudo find /etc -type f -name sshd*
```
```
cat /etc/ssh/sshd_config | more
```
Check SSHD config for the "port" keyword:
```
grep -i port /etc/ssh/sshd_config
```
Show "all" directory contents in "long" format:
```
ls -la	/home/security
```
View the contents of a hidden file:
```
cat .bashrc
```
Search a file for a specific string...or two (-i = case insensitive)!:
```
grep firststring /var/some/file.log | grep -i secondstring
```
Run the next four commands in sequence to delete all “.sh” shell script files from the “test” user home dir:
```
sudo su
```
```
rm /home/test/*.sh
```
Did it work?:
```
ls -la /home/test
```
Exit "root" user session:
```
exit
```
Combine the next four commands to make an IR working dir, grab hash, view file contents, and copy suspicious file to working dir: 
```
mkdir /home/security/lab1
```
```
sudo sha256sum /home/test/update.sh >> /home/security/lab1/update-sh-sha256.txt
```
```
sudo cp /home/test/update.sh /home/security/lab1/
```
```
sudo cat /home/test/update.sh
```

***
### Services/Processes:
Review services and processes:
```
service --help
```
NOTE: "+" = running; "-" = stopped:
```
service --status-all
```
Show all running processes:
```
sudo ps aux
```
Find processes with keyword "security" (user, path, etc.):
```
sudo ps aux | grep security
```
To experiment, start the "nano" text editor in the background, note PID (shown):
```
nano &
```
Find "nano" a couple different ways:
```
ps aux | grep nano
```
```
pidof nano
```
Get details about the PID:
```
sudo pwdx XXXXX
```
View processes by Utilization for "root" user:
```
top -U root
```
Get a semi-graphical view of processes by resource utilization (not always installed): 
```
htop
```
Kill a process by PID, gracefully:
```
kill xxxxx
```
Kill a process by PID, forcefully: 
```
kill -s SIGKILL xxxx
```

***
### Scheduled Tasks:  
Explore chronological table..."crontab", list jobs for current user:
```
crontab -l
```
List jobs for the "root" user:
```
sudo crontab -u root -l
```
REMOVE all jobs for the "test" user:
```
sudo crontab -u test -r
```
Combine the next three commands to list all user crontab entries:
```
sudo su
```
```
for user in $(cut -f1 -d: /etc/passwd); do echo $user; crontab -u $user -l; done
```
```
exit
```
Check for system-level CRON jobs:
```
sudo cat /etc/crontab
```

***
### User Accounts:
Check the "passwd" file for user info (SPOILER: doesn't contain the passwords): 
```
cat /etc/passwd
```
Look for users with "no shell access" (shell set to "nologin" or "false"):
```
cat /etc/passwd | grep -v nologin | grep -v false
```
Get info about the "test" user account: 
```
id test
```
Check to see if the "test" user has "sudo" privileges (that's a lowercase "L"):
```
sudo -l -U test
```
Check the details (shell, home dir, etc.) for the "test" user:
```
grep test /etc/passwd
```
Search "lastlog" for login info for the "test" user:
```
lastlog | grep test
```
Change the password for the "test" user:
```
sudo passwd test
```

***
### Remote Commands using SSH:
You can run commands on a remote host via SSH, if you have a cred that works for SSH access on that HOST:
```
ssh security@192.168.x.x hostname
```
Combine multiple commands with a ";" separator: 
```
ssh security@192.168.x.x ‘id;hostname’
```
Redirect command output to a text file:
```
ssh security@192.168.x.x ‘id;hostname’ >> output.txt
```

***

#### Remote Commands using “expect”:
This is not super elegant but, to run commands against multiple Linux hosts, you can use an "expect" script so you don't have to "auth" to every single host. This requires a little prep on your Analyst System: 

1. Install “expect” and “tk8.6” (official Ubuntu repos):
```
sudo apt update
```
```
sudo apt install expect
```
```
sudo apt install tk8.6
```
2. Create an “expect” script to automate password authentication:
``` 
nano ssh-expect.sh
```
Input the info below to make your script:

 `#!/usr/bin/expect`<br />  
 `set timeout 20`<br />
 `set cmd [lrange $argv 1 end]`<br />
 `set password [lindex $argv 0]`<br />
 `eval spawn $cmd`<br />
 `expect "password:"`<br />
 `send "$password\r";`<br />
 `interact`<br />

3. Make "ssh-expect.sh" executable and copy to /usr/bin/exp:<br />
```
chmod +x ssh-expect.sh
```
```
sudo cp ssh-expect.sh /usr/bin/exp
```
4. Configure SSH to not prompt for hostkey validation when you ssh to a system:
```
sudo nano /etc/ssh/ssh_config
```
Edit as below, then exit/save: 
   set the "StrictHostKeyChecking" to "no" in the ssh_config file)<br />

Exit the "root" session context: 
```
exit
```  
NOTE: This is not “ideal” from a security perspective but risk-benefit is worthwhile in active IR.<br />

Using your “expect” script against multiple hosts, first make a “hosts” file with IP addresses or names for your targets: 
```
echo 192.168.x.x >> hosts.txt
```
Now, we’ll use the “exp” script in a “for loop” to run a command/s against one or more Linux endpoints, without being prompted for password or to accept hostkey at first login: 
```
for server in $(cat hosts); do exp security ssh security@$server hostname; done
```
NOTE: General syntax is “do exp password ssh user@$server.” Change the password and username as required.<br /> 
You can run multiple commands and write output to the local filesystem, as we did with SSH alone: 
```
for server in $(cat hosts); do exp security ssh security@$server ‘id;hostname’; done
```
```
for server in $(cat hosts); do exp security ssh security@$server ‘id;hostname’ >> output.txt; done
```

***


