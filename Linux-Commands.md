## Shell Commands (Ubuntu/bash)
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

***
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

***
### Services/Processes:
`service --help`<br />
`service --status-all`<br />
(output: “+” = running, “-“ = stopped)<br />
`sudo ps aux`<br />
(show all running processes)<br />
`sudo ps aux | grep security`
(show all processes with keyword security)<br />
`nano &`<br />
(starts the “nano” text editor in the “background” and displays the PID)<br />
`ps aux | grep nano`<br />
(view all running processes, search for “nano,” note the PID, second column)<br />
`pidof nano`<br />
(shortcut to determining the process ID)<br />
`sudo pwdx XXXXX`<br />
(get details about a process by PID)<br />
`top -U root`<br />
(process resource utilization for a specific user)<br />
`htop`<br />
(semi-graphical process-resource utilization display, can sort)<br />
`kill xxxxx`<br />
(kill a process “gracefully”)<br />
`kill -s SIGKILL xxxx`<br />
(kill a process “forcefully”)<br />

***
### Scheduled Tasks:  
`crontab -l`<br />
(“list” jobs for the currently logged-in user)<br />
`sudo crontab -u root -l`<br />
(“list” jobs for the “root” user)<br />
`sudo crontab -u test -r`<br />
(remove all crontab entries for the “test” user)<br />
Combine the next three commands to list all user crontab entries: <br />
`sudo su`<br />
(switch to “root” user to run the next command)<br />
`for user in $(cut -f1 -d: /etc/passwd); do echo $user; crontab -u $user -l; done`<br />
`exit`<br />
(return to “security” user)<br />
`sudo cat /etc/crontab`<br />
(check for system-level jobs)<br />

***
### User Accounts:
`cat /etc/passwd`<br />
(view etc/passwd...user account info)<br />
`cat /etc/passwd | grep -v nologin | grep -v false`<br />
(search user accounts with nologin/false configured...no shell access)<br />    
`id test`<br />
(show account details for username test)<br />
`sudo -l -U test`<br />
(“-l” = lowercase L; check to see if the account has “sudo” privileges – e.g. act as “root”)<br />
`grep test /etc/passwd`<br />
(confirm account home dir and check for shell/allowed for username test)<br />
`lastlog | grep test`<br />
(check username test last login details)<br />
`sudo passwd test`<br />
(change the password for the “test” user account)<br />
***
### Remote Commands using SSH:
`ssh security@192.168.x.x hostname`<br />
(authenticate as security to 192.168.x.x using ssh and execute the 'hostname' command against 192.168.x.x)<br />
(you’ll be prompted for password and possibly fingerprint acceptance)<br />
`ssh security@192.168.x.x ‘id;hostname’`<br />
(run multiple commands against host 192.168.x.x via ssh)<br />
`ssh security@192.168.x.x ‘id;hostname’ >> output.txt`<br />
(run multiple commands against host 192.168.x.x and capture output to file on localhost)<br />

***

#### Remote Commands using “expect”:
1. Install “expect” and “tk8.6” (official Ubuntu repos):<br />
`sudo apt update`<br />
`sudo apt install expect`<br />
`sudo apt install tk8.6`<br />
2. Create an “expect” script to automate password authentication:<br /> 
`nano ssh-expect.sh`<br />
   `#!/usr/bin/expect`<br />  
   `set timeout 20`<br />
   `set cmd [lrange $argv 1 end]`<br />
   `set password [lindex $argv 0]`<br />
   `eval spawn $cmd`<br />
   `expect "password:"`<br />
   `send "$password\r";`<br />
   `interact`<br />
3. Make "ssh-expect.sh" executable and copy to /usr/bin/exp:<br />
   `chmod +x ssh-expect.sh`<br />
   `sudo cp ssh-expect.sh /usr/bin/exp`<br />
4. Configure SSH to not prompt for hostkey validation when you ssh to a system: <br />
   `sudo nano /etc/ssh/ssh_config`
    (set the "StrictHostKeyChecking" to "no" in the ssh_config file)<br />
    (exit/save "ssh_config")
    `exit`<br />
    (return to security user context)<br />
NOTE: This is not “ideal” from a security perspective but risk-benefit is worthwhile in active IR.<br />
Using your “expect” script against multiple hosts, first make a “hosts” file with IP addresses or names for your targets: <br />
   `echo 192.168.x.x >> hosts`<br />
    (repeat, adding each host to your "hosts" file)<br />
Now, we’ll use the “exp” script in a “for loop” to run a command/s against one or more Linux endpoints, without being prompted for password or to accept hostkey at first login: <br />
   `for server in $(cat hosts); do exp security ssh security@$server hostname; done`<br />
NOTE: General syntax is “do exp password ssh user@$server.” Change the password and username as required.<br /> 
You can run multiple commands and write output to the local filesystem, as we did with SSH alone: <br />
  `for server in $(cat hosts); do exp security ssh security@$server ‘id;hostname’; done`<br />
  `for server in $(cat hosts); do exp security ssh security@$server ‘id;hostname’ >> output.txt; done`<br />

***


