## References
Mandriva Directory Server : http://wiki.mandriva.com/fr/Mandriva_Directory_Server  
Mandriva Management Console : http://mandriva-management-console.readthedocs.org  
Mandriva Directory Server On Debian Etch : http://www.howtoforge.com/mandriva-directory-server-on-debian-etch  
Mandriva Directory Server on Ubuntu 10.4 (russian) : http://gordeev.pro/2010/07/mds-na-ubuntu-10-4/  

## objective
Install Mandriva Directory Server with : OpenLDAP, Postfix, Dovecot, Samba, Amavis, ClamAV, Spamassassin  
We do not install : Bind (DNS), Squid-Squidgard (Proxy), ICS (DHCP), OpenXchange, Print server


??????????????? necessaire ? : NSS LDAP ?

## Install prerequistes

###LDAP
> apt-get install slapd ldap-utils libltdl7 libodbc1 libperl5.14 libslp1

###Mail
> apt-get install postfix dovecot-core dovecot-imapd

???? or (more packages)
.... > tasksel install mail-server

??????????? necessaire ? posfix-ldap

###Mail tools

###Samba
> apt-get install samba-common samba-common-bin acl libtalloc2 libtdb1 libwbclient0

###Python prerequistes for Mandriva management console
> apt-get install python-ldap python-support python-twisted-web python-configobj python-pylibacl python-smbpasswd

###MMC console prerequistes (mmc-web-base)
> apt-get install apache2 libapache2-mod-php5 php5-gd php5-xmlrpc fontconfig-config libfontconfig1 libgd2-xpm libt1-5 libxpm4 ttf-dejavu-core wwwconfig-common


## Configure or reconfigure
> dkpg-reconfigure slapd
postfix


## Add the MMC repository
Edit the /etc/apt/sources.list file to add

> deb http://mds.mandriva.org/pub/mds/debian squeeze main


## Install MMC components
> apt-get install mmc-agent python-mmc-base python-mmc-core mmc-web-base mmc-web-mail
(in our case we do not need DNS, proxy, squid, dhcp, openXchange and print servers)

## Activate the MMC web fontend
> cp /etc/mmc/apache/mmc.conf /etc/apache2/conf.d/mmc.conf
> /etc/init.d/apache2 restart

and test the web frontend 

Eventualy edit the /etc/apache2/conf.d/mmc.conf to :
* restric allow IPs
* move to https

## Test the install
test the agent:  
> invoke-rc.d mmc-agent status

test the web frontend:
http://myIP/mmc
