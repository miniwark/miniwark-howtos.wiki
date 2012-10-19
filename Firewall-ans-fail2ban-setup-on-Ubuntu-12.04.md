
# firewall setup

In this setup we have:
* two network cards: eth0 for local network and eth1 for public services
* service than we want to be available everywhere
* services restricted to the local network
* service available only for localhost

## First steeps
We will we ufw to manage the firewall (iptables) so we need first to remove `apparmor` than may interfere with our config.
> apt-get remove apparmor

Now we add a default deny rule for everything
> ufw default deny

## Apache setup
> ufw allow http
> ufw allow https
or
> ufw allow "Appache Full"

## Mail services setup
> ufw allow smtp
> ufw allow imaps
> ufw allow pop3s

TODO: differentiate smtp/smtps

## SSH setup
We want ssh only from the local network
> ufw allow in on eth0 from 192.168.1.0/24 port 22
and one ip from a friend admin from outside
> ufw allow in on eth1 from 123.123.123.123 port 22

We also add anti-brute force attack limitation
> ufw limit ssh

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
> ufw allow out on eth0 to 192.168.1.0/24 port 139,445 proto tcp
> ufw allow out on eth0 to 192.168.1.0/24 port 137,138 proto udp

## Check the rules
We can list the rules with:
> ufw status verbose



