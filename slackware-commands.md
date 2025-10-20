```shell
slackpkg  # handle official packages for slackware
sbopkg    # handle unofficial packages
```

### places:
```shell
/etc/HOSTNAME  # update hostname 
```

### vnc
```shell
sudo /usr/bin/vncviewer 192.168.100.33::5901
```

### slackpkg
```shell
cat /var/lib/slackpkg/install.log
```

```shell
/etc/slackpkg/mirrors
```

```shell
slackpkg update gpg
slackpkg update

slackpkg update
slackpkg install-new
slackpkg upgrade-all
slackpkg clean-system
```

blacklist file
```shell
/etc/slackpkg/blacklist
```

```shell
sudo slackpkg search kernel-headers
sudo /etc/rc.d/rc.inet1 restart
```