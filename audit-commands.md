```shell
htop  			- show all running process
dmesg | less 	 	- display system/kernel messages
ps aux --sort=start	- sort process running according start
grep -rnw ./ -e [name]  - look for [name] word in all files on [./]
strace -p <pid> 	- show calls to system done by each process
iotop			- show process writing and reading, I/O
lsof -p <pid>		- see all files open by the process
time /etc/rc.d/<file> start	- measure the time to start of scripts
```