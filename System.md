### 01. In what file can you find the installed version of your Debian?

**Answer**

`/etc/debian_version`

### 02. What command can you use to rename your system?

**Answer**

`hostname new_name`

_Explanation_

[wiki](https://askubuntu.com/questions/588210/how-to-change-my-device-name)
[wiki](https://www.cyberciti.biz/faq/ubuntu-change-hostname-command/)

`man hostname`:

> Hostname is used to display the system's DNS name, and to display or set its hostname or NIS domain name.

### 03. What file has to be modified to make it permanent?

**Answer**

`/etc/hostname`

### 04. What command gives you the time since your system was last booted?

**Answer**

`uptime`

_Explanation_

`man uptime`:

> uptime gives a one line display of the following information. The current time, how long the system has been running, how many users are currently logged on, and the system load averages for the past 1, 5, and 15 minutes.

### 05. Name the command that determines the state of the SSH service.

**Answer**

`service ssh status`

_Tip_

Install SSH server:

`apt-get install openssh-server`

_Explanation_

[WIKI](https://www.cyberciti.biz/faq/howto-start-stop-ssh-server/)

### 06. Name the command that reboots the SSH service.

**Answer**

`service ssh restart`

_Explanation_

[WIKI](https://www.cyberciti.biz/faq/howto-start-stop-ssh-server/)

### 07. Figure out the PID of the SSHD service.

**Answer**

`cat /var/run/sshd.pid`

OR

`ps aux | grep -e /usr/sbin/sshd | grep -v grep | tr -s " " | cut -d " " -f2`

### 08. What file contains the RSA keys that are authorized to connect via SSH?

**Answer**

`~/.ssh/authorized_keys`

OR
`cat ~/.ssh/known_hosts`

_Explanation_

The file contains public keys for public key authentication.

### 09. What command lets you know who is connected to the System?

**Answer**

`who`

OR 

`w -h`

_Explanation_

`man who`:

> Print information about users who are currently logged in.

### 10. Name the command that lists the partition tables of external devices?

**Answer**

`fdisk -l`

_Explanation_
[WIKI](https://www.binarytides.com/linux-command-check-disk-partitions/)


`man fdisk`:

> `-l`, `--list` — List the partition tables for the specified devices and then exit. If no devices are given, those mentioned in /proc/partitions (if that exists) are used.

### 11. Name the command that displays the available space left on the system?

**Answer**

`df -h --total`

_Explanation_

[wiki](https://www.tecmint.com/how-to-check-disk-space-in-linux/)


`man df`:

> `df` — report file system disk space usage.

> `-h`, `--human-readable` — Print sizes in powers of 1024 (e.g., 1023M).

> `--total` — Elide all entries insignificant to available space, and produce a grand total.

### 12. Figure out the exact size of each folder of /var

**Answer**

`du -sh /var/*`

_Explanation_

> `du` — estimate file space usage.

> Summarize disk usage of each FILE, recursively for directories.

> `-s`, `--summarize` — Display only a total for each argument.

> `-h`, `--human-readable` — Print sizes in human readable format (e.g., 1K 234M 2G).

**Alternative answers**

`du -hd0 /var/*`

`du -h --max-depth=0 /var/*`

_Explanation_

> `-d`, `--max-depth=N` — Print the total for a directory (or file, with `--all`) only if it is N or fewer levels below the command line argument; `--max-depth=0` is the same as `--summarize`.

### 13. Name the command that find currently running processes.

**Answer**

`ps aux`

[wiki](https://www.cyberciti.biz/faq/show-all-running-processes-in-linux/)

### 14. Run the ‘tail -f /var/log/syslog‘ command in background.

**Answer**

`tail -f /var/log/syslog &`

_Explanation_

[Running Bash Commands in the Background the Right Way [Linux]](https://www.maketecheasier.com/run-bash-commands-background-linux/):
>If you want to push a command into the background, using & at the end is an easy way to do that. It comes with a catch, though. Using & doesn’t disconnect the command away from you; it just pushes it in the background so you can continue using a terminal.
>```
>command &
>```
>When the terminal session is closed, the command ends. Using & is good if you need to push something off for a bit, but don’t expect it to continue forever.

### 15. Find the command that kills the background command’s process.

**Answer**

`pkill tail`

_Explanation_

The `pkill` command allows to kill a program by specifying the full name or partial name.

**Alternative answer**

`kill %<job number>`

_Explanation_

Instead of `<job number>` we need to place job number of process, which we want to kill.

**Alternative answer**

`kill <PID>`

_Explanation_

[How do I run a Unix process in the background?](https://kb.iu.edu/d/afnz):
>You can kill a background process by entering:
>```
>kill PID
>```
>Replace PID with the process ID of the job. If that fails, enter the following:
>```
>kill -KILL PID
>```

[kill(1) - Linux man page](https://linux.die.net/man/1/kill):
>The command kill sends the specified signal to the specified process or process group. If no signal is specified, the TERM signal is sent. The TERM signal will kill processes which do not catch this signal. For other processes, it may be necessary to use the KILL (9) signal, since this signal cannot be caught.

If we want to do it this way, first of all we need to know PID of process. `jobs -l` will help us.

[Linux 2.6 - man page for jobs (linux section 1)](https://www.unix.com/man-page/linux/1/jobs/):

>`jobs` — display status of jobs in the current session.

>`-l` — Provide more information about each job listed. This information shall include the job number, current job, process group ID, state, and the command that formed the job.

### 16. Find the service which makes it possible to run specific tasks following a regular schedule.

**Answer**

`cron`

_Explanation_

`man cron`:

> `cron` — daemon to execute scheduled commands.

### 17. Find the command which gives the list of firewall rules.

**Answer**

`ssh root@34.70.214.223`

_Note_
`vi ../../etc/ssh/sshd_config
Change the value next to PasswordAuthentication from no to yes.
PermitRootLogin prohibit-password to PermitRootLogin yes 
sudo service ssh restart`


_Explanation_

[WIKI](https://www.digitalocean.com/community/questions/error-permission-denied-publickey-when-i-try-to-ssh):
[WIKI_1](https://wpguru.co.uk/2014/02/how-to-ssh-into-a-virtual-machine-in-parallels-desktop/)

### 18. Find the command that kills ssh service

**Answer**

`sudo service ssh stop`

_Explanation_

[WIKI](https://www.cyberciti.biz/faq/howto-start-stop-ssh-server/)

### 19. List all services which are started at boot time and name this kind of services

**Answer**

`systemctl list-units --type service --all`

_Explanation_


### 20.  List all existing users on the VM

**Answer**

`awk -F':' '{ print }' /etc/passwd`

_Explanation_
[WIKI](https://www.cyberciti.biz/faq/linux-list-users-command/)


### 21 List all real users on the VM

[WIKI](https://www.lostsaloon.com/technology/how-to-list-all-users-in-linux/)

**Answer**

`cat /etc/passwd | grep '/home' | cut -d: -f1`

_Explanation_


### 22 Find the command that add a new local user

[WIKI](https://linuxize.com/post/how-to-create-a-sudo-user-on-debian/)

**Answer**

`adduser`

_Explanation_

### 23 Explain how connect yourself as new user. (With graphic session and ssh session)

### 24 Find the command that list all packages

**Answer**

`dpkg -l`
OR
`apt list --installed`

_Explanation_

[WIKI](https://www.rosehosting.com/blog/list-all-installed-packages-with-apt-on-ubuntu/)