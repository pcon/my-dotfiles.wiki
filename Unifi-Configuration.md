Unifi router commands and information

#Add new hostname to `etc/hosts` and `dnsmasq`
```bash
configure
set system static-host-mapping host-name <hostname> inet <ip>
commit
save
```

#Add new ssh key to user
##Command
```bash
configure
loadkey <username> /path/to/key.pub
save
quit
```
##Verify
```bash
show system login user <username>
```
_output_
```
authentication {
     encrypted-password $1$zKNoUbAo$gomzUbYvgyUMcD436Wo66.
     public-keys ubnt@host {
         key ...
         type ssh-rsa
     }
 }
 level admin
```