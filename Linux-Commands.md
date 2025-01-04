## Linux Shell Commands
### Networking/SSH: <br />
`ip -br a`<br />
(view brief ip address info)<br />
`ssh security@192.168.x.x`<br />
(remote shell to 192.168.x.x using security account)<br />
`lastlog`<br />
(show last login info)<br />
`iptables --help`<br />
(view iptables firewall help)<br />
`sudo iptables -L` <br />
(“List” firewall rules, empty by default)<br />
`netstat --help`<br />
`netstat -antuep`<br />
(show all connections, don’t resolve names, show tcp and udp, extended info, associated program)<br />
`netstat -antuep | awk ‘{ print $5 }’ | sort -u`<br />
(show fifth column, only unique values)<br />
`$while :; do sudo netstat -antup | grep 13.248.243.5 | grep -i ESTAB; sleep 2; done`<br />
   (looking for a specific IP connections every couple of seconds)<br />

### File System:
`df --help`<br />
(that is two dashes, followed by “help”)<br />
`df -Th`<br />
(shows file system type, commonly “ext4,” and sizes in “human-readable” format)<br />
`find ./ -type f -name *.sh`<br />
(you should see a couple of entries)<br />
`find ./ -type f -name "*" -newermt 2024-12-15 ! -newermt 2024-12-20 2>/dev/null`<br />
(find all files, starting at current path "./" modified between specified dates, send error to null)<br />
`sudo find / -type f -perm /111 -newermt 2024-12-1 ! -newermt 2024-12-20 2>/dev/null`<br />
(find all executable files starting at root of file system "\" modified between specified dates, send errors to null)<br />
`stat /home/security/cah/scripts/update.sh`<br />
(show details about a file named updat.sh)<br />
`sha256sum /home/security/cah/scripts/update.sh`<br />
(calculate sha256 hash of a file named update.sh)<br />
`sudo find / -type f -perm /111 -newermt 2024-12-1 ! -newermt 2024-12-20 -exec sha256sum {} \; 2>/dev/null`<br />
(find all executable files modified within a date range and calculate the sha256 hash for each file)<br />
`sudo find /etc -type f -name *.conf -newermt 2024-12-1 ! -newermt 2024-12-20 2>/dev/null`<br />
(find all configuration .conf files in the /etc dir modified between specified dates)<br />
`sudo find /etc -type f -name sshd*`<br />
`cat /etc/ssh/sshd_config | more`<br />
(view contents of the sshd_config file, with paginated output)<br />
`grep -i port /etc/ssh/sshd_config`<br />
(search for “port” in the ssh_config file, case insensitive)<br />
`ls -la	/home/security`<br />
(shows directory contents, “all” in “long” format, which includes hidden dirs)<br />
`cat .bashrc`<br />
(show contents of the hidden file, .bashrc)<br />
`grep firststring /var/some/file.log | grep -i secondstring`<br />
(search file.log for a string, case sensitive, then search those lines for a case-insensitive secondstring)<br />
Run the next four commands in sequence to delete all “.sh” shell script files from the “test” user home dir:<br />
`sudo su`<br />
(switch user to root; sudo and file-system can be tricky!)<br />
`rm /home/test/*.sh`<br />
(deletes all files ending in .sh in the /home/test dir)<br />
`ls -la /home/test`<br />
(confirm deletion!)<br />
`exit`
(return to “security” user context)<br />

Combine the next four commands to make an IR working dir, grab hash, view file contents, and copy suspicious file to working dir: <br />
`mkdir /home/security/lab1`<br />
`sudo sha256sum /home/test/update.sh >> /home/security/lab1/update-sh-sha256.txt`<br />
`sudo cp /home/test/update.sh /home/security/lab1/`<br />
`sudo cat /home/test/update.sh`<br />

### Services/Processes:
  $service --help 
  $service --status-all	(output: “+” = running, “-“ = stopped)
  $sudo ps aux	(show all running processes)
  $sudo ps aux | grep security	(show all processes with keyword security)
  $nano &	(starts the “nano” text editor in the “background” and displays the PID)
  $ps aux | grep nano	(view all running processes, search for “nano,” note the PID, second column)
  $pidof nano		(shortcut to determining the process ID)
  $sudo pwdx XXXXX	(get details about a process by PID)
  $top -U root	(process resource utilization for a specific user)
  $htop		(semi-graphical process-resource utilization display, can sort)
  $kill xxxxx		(kill a process “gracefully”)
  $kill -s SIGKILL xxxx	(kill a process “forcefully”)
Scheduled Tasks:  
  $crontab -l 	(“list” jobs for the currently logged-in user)
  $sudo crontab -u root -l	(“list” jobs for the “root” user)
  $sudo crontab -u test -r	(remove all crontab entries for the “test” user)
Combine the next three commands to list all user crontab entries: 
  $sudo su		(switch to “root” user to run the next command)
  #for user in $(cut -f1 -d: /etc/passwd); do echo $user; crontab -u $user -l; done
  #exit			(return to “security” user)
  $sudo cat /etc/crontab		(check for system-level jobs)
User Accounts:
  $cat /etc/passwd
  $cat /etc/passwd | grep -v nologin | grep -v false    
  $id test	(account details)
  $sudo -l -U test (“-l” = lowercase L; check to see if the account has “sudo” privileges – e.g. act as “root”)
  $grep test /etc/passwd		(confirm account home dir and check for shell/allowed)
  $ lastlog | grep test		(check “test” last login details)
  $sudo passwd test		(change the password for the “test” user account)
Remote Commands using SSH:
  >ssh security@192.168.x.x hostname
   (you’ll be prompted for password and possibly fingerprint acceptance)
  >ssh security@192.168.x.x ‘id;hostname’		(run multiple commands)
  >ssh security@192.168.x.x ‘id;hostname’ >> output.txt	(capture output to file on localhost)
Remote Commands using “expect”:
1.	Install “expect” and “tk8.6” (official Ubuntu repos):
$sudo apt update
$sudo apt install expect
$sudo apt install tk8.6
2.	Create an “expect” script to automate password authentication: 
$nano ssh-expect.sh
#!/usr/bin/expect
 
set timeout 20
 
set cmd [lrange $argv 1 end]
set password [lindex $argv 0]
 
eval spawn $cmd
expect "password:"
send "$password\r";
interact

NOTE: Don’t copy and paste that! Type it in manually. Sorry. 
3.	Make ssh-expect.sh executable and copy to /usr/bin/exp:
$chmod +x ssh-expect.sh
$sudo cp ssh-expect.sh /usr/bin/exp
4.	Configure SSH to not prompt for hostkey validation when you ssh to a system: 

$sudo nano /etc/ssh/ssh_config

Set the following value in the ssh_config file:  StrictHostKeyChecking no

NOTE: This is not “ideal” from a security perspective but risk-benefit is worthwhile in active IR.
Using your “expect” script against multiple hosts, first make a “hosts” file with IP addresses or names for your targets: 
  $rm hosts				(make sure there isn’t a hosts file already)
  $echo 192.168.x.x >> hosts			(use your Ubuntu VM IP address)
Now, we’ll use the “exp” script in a “for loop” to run a command/s against one or more Linux endpoints, without being prompted to accept hostkey at first login: 
  $for server in $(cat hosts); do exp security ssh security@$server hostname; done
NOTE: General syntax is “do exp password ssh user@$server.” Change the password and username as required. 
You can run multiple commands and write output to the local filesystem, as we did with SSH alone: 
  $for server in $(cat hosts); do exp security ssh security@$server ‘id;hostname’; done
  $for server in $(cat hosts); do exp security ssh security@$server ‘id;hostname’ >> output.txt; done

