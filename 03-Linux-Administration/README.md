# Linux Administration

## System inventory
`hostname`, `cat /etc/os-release`, `uname -r`, `uname -m`, `uptime -p`.

Reported Ubuntu 24.04.3 LTS, kernel 6.8.0-155-generic, x86_64, uptime two minutes. Hostname omitted for privacy.

## Processes
`ps aux` lists processes. `ps aux | grep ssh` was tested, but the matching row was grep itself, not sshd. For verification use `pgrep -a sshd` and `ps -o user,pid,comm -p PID` (replace PID).

## Storage
`df -h` shows filesystem, size, used, available and mount point. Root filesystem screenshot shows 14G total, 5.5G used and 7.6G available.

## Services
`systemctl list-units --type=service --state=active` and `systemctl list-units --type=service --state=inactive` distinguish unit states. `systemctl status ssh` showed the SSH service inactive (dead), disabled, with ssh.socket listed as a trigger. Socket activation must be checked separately.
