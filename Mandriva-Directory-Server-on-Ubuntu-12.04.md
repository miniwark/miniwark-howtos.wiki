## References
Mandriva Directory Server : http://wiki.mandriva.com/fr/Mandriva_Directory_Server  
Mandriva Management Console : http://mandriva-management-console.readthedocs.org  
Mandriva Directory Server On Debian Etch : http://www.howtoforge.com/mandriva-directory-server-on-debian-etch  
Mandriva Directory Server on Ubuntu 10.4 (russian) : http://gordeev.pro/2010/07/mds-na-ubuntu-10-4/  

## objective
Install Mandriva Directory Server with : OpenLDAP, Postfix, Dovecot, Samba, Amavis, ClamAV, Spamassassin
We do not install : Bind (DNS), Squid-Squidgard (Proxy), ICS (DHCP)


??????????????? necessaire ? : NSS LDAP ?

## Install prerequistes

###LDAP
> apt-get install slapd ldap-utils
Installed packages : 
`ldap-utils libltdl7 libodbc1 libperl5.14 libslp1 slapd`

###Mail
> apt-get install postfix dovecot-core dovecot-imapd

??????????? necessaire ? posfix-ldap

###Samba

###Python prerequistes
python-ldap


###MMC console prerequistes 
> apt-get install apache2 libapache2-mod-php5

## Configure or reconfigure
> dkpg-reconfigure slapd
postfix


## Add the MMC repository
Edit the /etc/apt/sources.list file to add

> deb http://mds.mandriva.org/pub/mds/debian squeeze main
