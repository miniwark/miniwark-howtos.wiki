_Fail2ban_ is a tool who use iptable to ban suspicious people for a while. It is generally used to add a security layer to apache, ssh, ftp, etc.

## Fail2ban setup

For the install and setup just follow the [Ubuntu How-to](http://help.ubuntu.com/community/Fail2ban). Main important option to take care in ``jail.conf`` are ``ignoreip`` and ``destemail``. 

For the jails, it is highly recommended to activate at last the ``ssh`` jail. For the other jails i prefer to configure them directly in the ``jail.local`` file.

## Personal jails


