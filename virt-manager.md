command
```shell
> virt-manager
```

# Additional dependencies installed
```shell
sudo sbopkg -i libvirt-glib
sudo sbopkg -i libosinfo
sudo sbopkg -i gtk-vnc
```

# Managing networks
```shell
sudo virsh net-list --all

sudo virsh net-start default
sudo virsh net-autostart default

sudo virsh net-info default
Name:           default
UUID:           <some-uuid>
Active:         yes
Persistent:     yes
Autostart:      yes
Bridge:         virbr0

ip link show virbr0

sudo virsh net-dumpxml default  # Check range of ip's
```

# To run with no errors
```shell
sudo virtlogd -d
sudo libvirtd
sudo virt-manager
```
