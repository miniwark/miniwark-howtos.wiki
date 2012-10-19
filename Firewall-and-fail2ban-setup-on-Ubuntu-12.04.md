# References
https://help.ubuntu.com/community/UFW

# firewall setup

In this setup we have:
* two network cards: eth0 for local network and eth1 for public services
* service than we want to be available everywhere
* services restricted to the local network
* service available only for localhost

## First steps
We will we ufw to manage the firewall (iptables) so we need first to remove `apparmor` than may interfere with our config.
> apt-get remove apparmor
(this will need reboot to take full effect)

Now we add a default deny rule for everything
> ufw default deny

## Apache setup
> ufw allow http
> ufw allow https
or
> ufw allow "Apache Full"

## Mail services setup
> ufw allow smtp
> ufw allow imaps
> ufw allow pop3s

TODO: differentiate smtp/smtps

## SSH setup
We want ssh only from the local network
> ufw allow in on eth0 from 192.168.1.0/24 port 22
and eventually one ip from a friend admin from outside
> ufw allow in on eth1 from 123.123.123.123 port 22

We also add anti-brute force attack limitation
> ufw limit ssh

I recommend you to test the ssh rule before anything else if you are working from ssh...

## Samba firewall setup
In the `/etc/samba/smb.conf` Samba was setup to respond only to the local interface:

    interfaces = 192.168.1.12
    bind interfaces only = yes

So, even if the server have another public IP address it will respond only to the local one, even without a firewall setup.

In this case, the firewall rule is simply:
> ufw allow samba

Because, even, if it's open to everyone by the firewall, it's close anyway by the samba setup.

The alternative would have been to explicitly setup samba on interfaces for the local network, something like:
> ufw allow in on eth0 from 192.168.1.0/24 port 139,445 proto tcp
> ufw allow in on eth0 from 192.168.1.0/24 port 137,138 proto udp

## Last steep
> ufw enable

We can list the rules with:
> ufw status verbose

    Status: active
    Logging: on (low)
    Default: deny (incoming), allow (outgoing)
    New profiles: skip
    
    To                         Action      From
    --                         ------      ----
    80                         ALLOW IN    Anywhere
    443                        ALLOW IN    Anywhere
    25/tcp                     ALLOW IN    Anywhere
    993                        ALLOW IN    Anywhere
    995                        ALLOW IN    Anywhere
    Anywhere on eth0           ALLOW IN    192.168.1.0/24 22
    22                         LIMIT IN    Anywhere
    137,138/udp (Samba)        ALLOW IN    Anywhere
    139,445/tcp (Samba)        ALLOW IN    Anywhere
    80                         ALLOW IN    Anywhere (v6)
    443                        ALLOW IN    Anywhere (v6)
    25/tcp                     ALLOW IN    Anywhere (v6)
    993                        ALLOW IN    Anywhere (v6)
    995                        ALLOW IN    Anywhere (v6)
    137,138/udp (Samba (v6))   ALLOW IN    Anywhere (v6)
    139,445/tcp (Samba (v6))   ALLOW IN    Anywhere (v6)

I recommend you to check after the open port with `nmap` from inside and outside.

## if something go wrong
Disable ufw:
> ufw disable
And eventually completely reset the rules:
> ufw reset

## testing a rule
> ufw --dry-run allow rule

# fail2ban