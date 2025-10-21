Here is the list of iptables options:


```shell
Command												Description
-------												-----------
iptables -t [filter|nat]							- t=table, filter by default     
iptables -nL										- list of current rules n=legible parameters
iptables -L -nv --line-numbers						- n=numeric for IP and ports, v=verbose another way to list all rules
iptables -S 										- dump all commands necessary to replicate current table
iptables -Z 										- restart content of tables
iptables -F											- F=flush clean all rules
iptables -P INPUT ACCEPT							- P=policy possible chains [INPUT|OUTPUT|FORWARD] possible policies [ACCEPT|DROP]
iptables [-A|-I]									- A=append add a rule the end of the table, -I=insert a rule at the beggining
iptables -A INPUT -s 192.168.1.0/24 -j ACCEPT		- s=source  j=jump or target [ACCEPT|DROP|REJECT]
iptables -A INPUT -p tcp --dport 5160 -j ACCEPT		- p=protocol
iptables -A INPUT -s 192.168.1.0/24
iptables -D INPUT 3									- D=delete 
iptables -A {chain} [-i/-o] {interface} [-s/-d] {addr} -p [udp|tcp] [--sport/--dport] {number} -j {target} 	- -i=in -o=output -s=source -d=destination -p=protocol
```

## Configure linux hosts as router

### Diagram:
```mermaid

flowchart LR;
    subgraph A [Wan];

       Z@{ shape: stadium, label: "Internet" }
    end 

    subgraph PC [Linux PC];
        direction LR;
        E1(eth0
           192.168.10.15);
        E0(virbr0
           192.168.122.1);
        lo1(lo)
        E1 --- E0
        E1 --- lo1
        lo1 --- E0
    end

    subgraph PC1 [PC 1];
        direction LR;
        E3(eth0
           192.168.122. 103);
        lo2(lo)
        E3 --- lo2
    end

    A <--> E1
    E0 <--> E3 
   

```

Computer 'PC 1' has 
```shell
-P INPUT ACCEPT
-P FORWARD ACCEPT
-P OUTPUT ACCEPT
```

Computer 'Linux PC' has 
```shell
-P INPUT DROP
-P FORWARD DROP
-P OUTPUT ACCEPT
-A INPUT -i lo -j ACCEPT
-A INPUT -p icmp -j ACCEPT
-A INPUT -m state --state RELATED,ESTABLISHED -j ACCEPT
-A FORWARD -i eth1 -j ACCEPT
-A FORWARD -m state --state RELATED,ESTABLISHED -j ACCEPT
```

On 'Linux PC' accept new connections from 'PC 1'
```shell
iptables -A INPUT -i virbr0 -j ACCEPT
# iptables -A INPUT -i virbr0 -p tcp --dport 8000 -j ACCEPT -- more restrictive by port
```

### Sharing internet conection

On 'Linux PC'
```shell
echo 1 > /proc/sys/net/ipv4/ip_forward
# FORWARD -i virbr0 -j ACCEPT - not necessary this it is already accepting it.
iptables -t nat -A POSTROUTING -o eth0 -j MASQUERADE
```

On 'PC 1' add default gateway
```shell
route add default gw 192.168.122.1
```

and condigure DNS, set values on `/etc/resolv.conf` file
```shell
nameserver 8.8.8.8
nameserver 8.8.4.4
```

#### Explanation
Cuando el computador B (192.168.122.103) quiere acceder a internet:
1. B envía un paquete a google.com, pero con IP origen 192.168.122.103
2. El computador A intercepta ese paquete y cambia la IP origen de 192.168.122.103 a 192.168.10.15 (su IP pública)
3. Google recibe el paquete desde 192.168.10.15 y responde a esa IP
4. A recibe la respuesta y cambia la IP destino de vuelta a 192.168.122.103
5. B recibe la respuesta

Es como un traductor de direcciones. A "enmascara" (MASQUERADE) la IP privada de B con su propia IP pública.

¿Por qué es necesario?

Porque internet no sabe cómo llegar a 192.168.122.103 (es una IP privada), pero sí sabe llegar a 192.168.10.15.

La regla `iptables -t nat -A POSTROUTING -o eth0 -j MASQUERADE` dice: "todos los paquetes que salgan por eth0, cámbiales la IP origen a la IP de eth0".

### 

Based on forum of [here](https://serverfault.com/questions/453254/routing-between-two-networks-on-linux)

