The Hardware Watchdog Timer is a tool provided by IPMI on servers. It is generally used to automatically reboot the computer if this one crash or hang for too long. It can also be used to force stop a server in case of heat problem.

# Activate Watchdog in the bios

The hardware watchdog timer must first be enable from the bios to be effective. You may also activate remotely if your server have a specific administration tool this (like Dell DRAC or HP iLo).

# Watchdog daemon setup

We need to install the watchdog daemon :
> apt-get install watchdog  

And the tools to check and manage IPMI
> apt-get install openipmi  
> apt-get install ipmitool



# References
http://publib.boulder.ibm.com/infocenter/lnxinfo/v3r0m0/index.jsp?topic=%2Fliaai%2Fipmi%2Fliaaiipmiwatchdog.htm
http://buttersideup.com/docs/howto/IPMI_on_Debian.html
http://ipmitool.sourceforge.net/manpage.html
http://www.admin-linux.fr/?p=5267
http://blog.crifo.org/post/2010/04/02/Configurer-IPMI-simplement