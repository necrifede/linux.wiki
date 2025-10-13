The intent of this linux wiki is to store all knowled about linux.

# Content

1. [Commands for network](commands-for-network)
2. [iptables](command-iptables)

# Topic specific

## Command iptables

here a list of command to handle iptables

```shell
Command							Description
-------							-----------
iptables -t [filter|nat]				- t=table, filter by default     
iptables -nL						- list of current rules n=legible parameters
iptables -L -nv --line-numbers				- n=numeric for IP and ports, v=verbose another way to list all rules
iptables -S 						- dump all commands necessary to replicate current table
iptables -Z 						- restart content of tables
iptables -F						- F=flush clean all rules
iptables -P INPUT ACCEPT				- P=policy possible chains [INPUT|OUTPUT|FORWARD] possible policies [ACCEPT|DROP]
iptables [-A|-I]					- A=append add a rule the end of the table, -I=insert a rule at the beggining
iptables -A INPUT -s 192.168.1.0/24 -j ACCEPT		- s=source  j=jump or target [ACCEPT|DROP|REJECT]
iptables -A INPUT -p tcp --dport 5160 -j ACCEPT		- p=protocol
iptables -A INPUT -s 192.168.1.0/24
iptables -D INPUT 3					- D=delete 
iptables -A {chain} [-i/-o] {interface} [-s/-d] {addr} -p [udp|tcp] [--sport/--dport] {number} -j {target} 	- -i=in -o=output -s=source -d=destination -p=protocol

ss -ltuna -p						- check open ports p=process 
route -n
ip route show

```

