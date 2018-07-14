asterisk -cvvvvvvvv 

/usr/sbin/asterisk

You can get a CLI console to an already-running daemon by typing

/usr/sbin/asterisk -r

on the same computer on which Asterisk is running. More than one console CLI can connect to Asterisk simultaneously.

Here are the available command line parameters:

-h : Help. Run ‘/sbin/asterisk -h’ to get a list of the available command line parameters.
-C <configfile>: Starts Asterisk with a different configuration file than the default /etc/asterisk/asterisk.conf.
-f : Foreground. Starts Asterisk but does not fork as a background daemon.
-c : Enables console mode. Starts Asterisk in the foreground (implies -f), with a console command line interface (CLI) that can be used to issue commands and view the state of the system.
-r : Remote console. Starts a CLI console which connects to an instance of Asterisk already running on this machine as a background daemon.
-R : Remote console. Starts a CLI console which connects to an instance of Asterisk already running on this machine as a background daemon and attempts to reconnect if disconnected.
-t : Record soundfiles in /var/tmp and move them where they belong after they are done.
-T : Display the time in “Mmm dd hh:mm:ss” format for each line of output to the CLI.
-n : Disable console colorization (for use with -c or -r)
-i: Prompt for cryptographic initialization passcodes at startup.
-p : Run as pseudo-realtime thread. Run with a real-time priority. (Whatever that means.)
-q : Quiet mode (supress output)
-v : Increase verbosity (multiple v’s = more verbose)
-V : Display version number and exit.
-d : Enable extra debugging across all modules.
-g : Makes Asterisk dump core in the case of a segmentation violation.
-G <group> : Run as a group other than the caller.
-U <user> : Run as a user other than the caller
-x <cmd> : Execute command <cmd> (only valid with -r)
Starting Asterisk at Boot Time
Different operating systems have slightly different methods of starting programs at boot time. The /usr/src/asterisk/contrib/init.d directory contains some sample scripts for some operating systems. Choose one or write your own to suit your particular installation.

You can choose either to launch /sbin/asterisk directly, or make use of the shell script installed as /sbin/safe_asterisk which launches Asterisk and attempts to relaunch Asterisk if it crashes.

For systems which still use inittab, one very simple way to start asterisk at boot and restart it if it crashes, is by adding the following line to /etc/inittab:
as:2:respawn:/usr/sbin/asterisk -f

The ‘2’ in the entry above is the run level(s) in which you wish the asterisk process to run. You can specify multiple run levels, see man inittab for details. Many Debian systems default to run level 2, so setting asterisk to start in runlevel 2 via inittab will result in it always starting at boot time and also being respawned if the process dies for any reason. There may be reasons to prefer a boot script to inittab, and your mileage may vary, but this works well for me.

If you are using an Ubuntu system (6.06 and newer), inittab has been deprecated in favor of “upstart”. To start Asterisk with upstart, create/edit the asterisk startup file:

$ sudo vi /etc/event.d/asterisk

Then put the contents of the following in the file:

This service maintains Asterisk from the point the system is
started until it is shut down again.
description “Asterisk daemon”

start on runlevel-2
stop on shutdown

respawn
exec //usr/sbin/asterisk -f

If you are using a Red Hat environment, you might be able to get a working rc.d/init.d script by typing:

cd /usr/src/asterisk
make config

This copies the script from contrib/init.d/rc.redhat.asterisk as the file /etc/rc.d/init.d/asterisk and then runs
/sbin/chkconfig –add asterisk