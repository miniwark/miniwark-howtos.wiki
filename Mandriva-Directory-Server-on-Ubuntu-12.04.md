## References
Mandriva Directory Server : http://wiki.mandriva.com/fr/Mandriva_Directory_Server  
Mandriva Management Console : http://mandriva-management-console.readthedocs.org  
Mandriva Directory Server On Debian Etch : http://www.howtoforge.com/mandriva-directory-server-on-debian-etch  
Mandriva Directory Server On Debian Squeeze : http://www.isalo.org/wiki.debian-fr/index.php?title=Debian_Squeeze:_LDAP_-_Mandriva_Directory_Server_%28MDS%29  
Mandriva Directory Server on Ubuntu 10.4 (russian) : http://gordeev.pro/2010/07/mds-na-ubuntu-10-4/  

## Objective
Install Mandriva Directory Server with : OpenLDAP, Postfix, Dovecot, Samba, Amavis, ClamAV, Spamassassin  
We do not install : Bind (DNS), Squid-Squidgard (Proxy), ICS (DHCP), OpenXchange, Print server


??????????????? necessaire ? : NSS LDAP ?

## Configure the hostname
During his install dpkg will use your hostname as a base dn for openldap.


## Install prerequistes

###LDAP
> apt-get install slapd ldap-utils libltdl7 libodbc1 libperl5.14 libslp1

###Mail
> apt-get install postfix dovecot-core dovecot-imapd

??????????? necessaire ? posfix-ldap

###Mail tools

###Samba
> apt-get install samba-common samba-common-bin acl libtalloc2 libtdb1 libwbclient0

###Python prerequistes for Mandriva management console
> apt-get install python-ldap python-support python-twisted-web python-configobj python-pylibacl python-smbpasswd

###MMC console prerequistes (mmc-web-base)
> apt-get install apache2 libapache2-mod-php5 php5-gd php5-xmlrpc fontconfig-config libfontconfig1 libgd2-xpm libt1-5 libxpm4 ttf-dejavu-core wwwconfig-common

## Add the MMC repository
Edit the /etc/apt/sources.list file to add

> deb http://mds.mandriva.org/pub/mds/debian squeeze main

## Install MMC components
> apt-get install mmc-agent python-mmc-base python-mmc-core mmc-web-base mmc-web-mail
(in our case we do not need DNS, proxy, squid, dhcp, openXchange and print servers)

## Activate the MMC web fontend
> cp /etc/mmc/apache/mmc.conf /etc/apache2/conf.d/mmc.conf
> /etc/init.d/apache2 restart

Eventualy edit the /etc/apache2/conf.d/mmc.conf to :
* restric allow IPs
* move to https

## Activate xml-rpc for the agent
xml-rpc is used by the mmc-agent to communicate with the web frontend  
Edit the /etc/default/mmc-agent file and set :
> ENABLE=yes


## Configure LDAP
> dkpg-reconfigure slapd
This will set the main LDAP password and the base dn

Copy the needed mmc schemas:  
> mmc-add-schema /usr/share/doc/python-mmc-base/contrib/ldap/mmc.schema /etc/ldap/schema/  
> mmc-add-schema /usr/share/doc/python-mmc-base/contrib/ldap/mail.schema /etc/ldap/schema/

Get the encrypted password value for config files
> slappasswd -s secret  
{SSHA}gqNR92aL44vUg8aoQ9wcZYzvUxMqU6/8

Create a base ldif to populate the LDAP database as /tmp/ldap-init.ldif  
This steep may not be necessary as dpkg install have normaly already created the base dn for you

    dn: dc=mydomain,dc=com
    objectClass: top
    objectClass: dcObject
    objectClass: organization
    dc: mydomain
    o: mydomain
    
    dn: cn=admin,dc=mydomain,dc=com
    objectClass: simpleSecurityObject
    objectClass: organizationalRole
    cn: admin
    description: LDAP Administrator
    userPassword: gqNR92aL44vUg8aoQ9wcZYzvUxMqU6/8

> /etc/init.d/slapd stop  
> slapadd -l /tmp/ldap-init.ldif  
> /etc/init.d/slapd start  

You can check the result with:
> slapcat

## Configure the base plugin
The agent need to know the LDAP credentials.  
Edit /etc/mmc/plugins/base.ini

   baseDN = dc=mydomain, dc=com  
   password = secret

(unfortunately the password is in plain text here)

## Test the install
Test the agent:  
> /etc/init.d/mmc-agent stop
> /etc/init.d/mmc-agent start

Test the web frontend:  
http://myIP/mmc

### In case of errors
* check the logs in /var/log/mmc/mmc-agent.log