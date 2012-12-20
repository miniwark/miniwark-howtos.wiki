The Hardware Watchdog Timer is a tool provided by IPMI on servers. It is generally used to automatically reboot the computer if this one crash or hang for too long. It can also be used to force stop a server in case of heat problem.

## Activate Watchdog in the bios

The Hardware Watchdog Timer must first be enable from the bios to be effective. You may also activate remotely if your server have a specific administration tool this (like Dell DRAC or HP iLo).

When done, the kernel modules for IPMI will be automatically added at the next boot. You can check them with:
> lsmod | grep ipmi  

Witch will list at last:
 * ipmi_devintf
 * ipmi_si
 * ipmi_msghandler

## Add the IPM tools and the watchdog daemon

Add the tools to check and manage IPMI:  
> apt-get install openipmi  
> apt-get install ipmitool

And install the Watchdog daemon :
> apt-get install watchdog  

## Configure

You can the hardware watchdog timer initial status with :
> ipmitool mc watchdog get

    Watchdog Timer Use:     Reserved (0x00)
    Watchdog Timer Is:      Stopped
    Watchdog Timer Actions: No action (0x00)
    Pre-timeout interval:   1 seconds
    Timer Expiration Flags: 0x00
    **Initial Countdown:      15 sec**
    Present Countdown:      15 sec

# References
http://publib.boulder.ibm.com/infocenter/lnxinfo/v3r0m0/index.jsp?topic=%2Fliaai%2Fipmi%2Fliaaiipmiwatchdog.htm
http://buttersideup.com/docs/howto/IPMI_on_Debian.html
http://ipmitool.sourceforge.net/manpage.html
http://www.admin-linux.fr/?p=5267
http://blog.crifo.org/post/2010/04/02/Configurer-IPMI-simplement