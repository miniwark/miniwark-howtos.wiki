The Hardware Watchdog Timer is a tool provided by IPMI on servers. It is generally used to automatically reboot the computer if this one crash or hang for too long. It can also be used to force stop a server in case of heat problem.

## Activate Watchdog in the bios

The Hardware Watchdog Timer must first be enable from the bios to be effective. You may also activate remotely if your server have a specific administration tool this (like Dell DRAC or HP iLo).

When done, the kernel modules for IPMI will be automatically added at the next boot. You can check them with:
> lsmod | grep ipmi  

Witch will list at last:
    ipmi_devintf
    ipmi_si
    ipmi_msghandler

## Add the IPM tools and the Watchdog daemon

Add the tools to check and manage IPMI:  
> apt-get install openipmi  
> apt-get install ipmitool

And install the Watchdog daemon :
> apt-get install watchdog  

## Configure the hardware timer

Before configuration you can check the hardware watchdog timer status with :
> ipmitool mc watchdog get

    Watchdog Timer Use:     Reserved (0x00)
    Watchdog Timer Is:      Stopped
    Watchdog Timer Actions: No action (0x00)
    Pre-timeout interval:   1 seconds
    Timer Expiration Flags: 0x00
    Initial Countdown:      15 sec
    Present Countdown:      15 sec

In this case, the timeout is only 15 seconds, the Watchdog is inactive and it will perform no actions.

Personality i have decided than for
- a 5 minutes countdown (300 secs)
- a reboot as action

The way to go is to setup them during the loading of the kernel modules. Edit /etc/modules ans add this line at the end:
    ipmi_watchdog

At the next boot, the module will be charged in the kernel with the options.

Note: It is also probably to setup this option with `bmc-watchdog` tool and with the manufacturer Bios tools but i have not tested this options.

## Configure the daemon

To activate the watchdog daemon set the `watchdog-device` `interval` parameters in `/etc/watchdog.conf`:

   watchdog-device        = /dev/watchdog
   interval               = 5

and start the daemon:
> service watchdog start

The job of the daemon is to reset the Watchdog timer every 5 seconds (the `interval` parameter). If the daemon can't speak to the timer then the countdown will continue until 0 witch will initiate the timer action (generally a reboot). 

The daemon can also force an action if it is configured to do so (for example halt the computer if the temperature is to high or launch a custom script).

Warning: There is two obvious cases where the daemon can't speak anymore to the hardware timer:
 * The system have crashed or is overloaded
 * The daemon itself have die

The first case, is the expected behavior (reboot if crashed) but you may add service monitor utilities (like _monit_) to avoid the second case.

## Testing

After reboot test first than all the necessary modules are loaded:
> lsmod | grep ipmi

    ipmi_devintf
    ipmi_si
    ipmi_watchdog
    ipmi_msghandler

Then check the hardware timer status:
> ipmitool mc watchdog get

    Watchdog Timer Use:     SMS/OS (0x44)
    Watchdog Timer Is:      Started/Running
    Watchdog Timer Actions: Hard Reset (0x01)
    Pre-timeout interval:   0 seconds
    Timer Expiration Flags: 0x00
    Initial Countdown:      60 sec
    Present Countdown:      59 sec

Finaly check the daemon
> service watchdog status

     * watchdog is running
    

## Deactivate the watchdog

You may need to deactivate the watchdog for maintenance stuff.

> ipmitool mc watchdog off
> service watchdog stop

## References
http://publib.boulder.ibm.com/infocenter/lnxinfo/v3r0m0/index.jsp?topic=%2Fliaai%2Fipmi%2Fliaaiipmiwatchdog.htm
http://buttersideup.com/docs/howto/IPMI_on_Debian.html
http://ipmitool.sourceforge.net/manpage.html
http://www.admin-linux.fr/?p=5267
http://blog.crifo.org/post/2010/04/02/Configurer-IPMI-simplement