## References
Mandriva Directory Server : http://wiki.mandriva.com/fr/Mandriva_Directory_Server  
Mandriva Management Console : http://mandriva-management-console.readthedocs.org  
Mandriva Directory Server On Debian Etch : http://www.howtoforge.com/mandriva-directory-server-on-debian-etch  
Mandriva Directory Server on Ubuntu 10.4 (russian) : http://gordeev.pro/2010/07/mds-na-ubuntu-10-4/  

## objective
Install Mandriva Directory Server with : OpenLDAP, Postfix, Dovecot, Samba, Amavis, ClamAV, Spamassassin
We do not install : Bind (DNS), Squid-Squidgard (Proxy), ICS (DHCP)

## Install prerequistes

###LDAP
> apt-get install slapd ldap-utils python-ldap


## Add the MMC repository
Edit the /etc/apt/sources.list file to add

> deb http://mds.mandriva.org/pub/mds/debian squeeze main



## Installed packages (temporaire)

postfix-ldap 

spamassassin
binutils cpp cpp-4.6 gcc gcc-4.6 libc-dev-bin libc6-dev libdigest-hmac-perl libencode-locale-perl libfile-listing-perl libfont-afm-perl libgomp1 libhtml-form-perl libhtml-format-perl libhtml-parser-perl libhtml-tagset-perl libhtml-tree-perl libhttp-cookies-perl libhttp-daemon-perl libhttp-date-perl libhttp-message-perl libhttp-negotiate-perl libio-socket-inet6-perl libio-socket-ssl-perl liblwp-mediatypes-perl liblwp-protocol-https-perl libmail-spf-perl libmailtools-perl libmpc2 libmpfr4 libnet-dns-perl libnet-http-perl libnet-ip-perl libnet-ssleay-perl libnetaddr-ip-perl libquadmath0 libsocket6-perl libsys-hostname-long-perl liburi-perl libwww-perl libwww-robotrules-perl linux-libc-dev make manpages-dev re2c spamassassin spamc