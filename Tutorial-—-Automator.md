`Automator` is a graphical user interface (GUI) that controls a daemon (`zorroSkulkManager`) which watches an input directory for new `.dm4` files and automatically processes them.  Incidentally a skulk is a group of foxes; Zorro means fox in Spanish. Essentially it acts as a pipeline from a microscope image stack acquisition computer (in our case a Gatan computer running Latitude-Single Particle in GMS3.0) to a cluster, or less ideally a powerful workstation, where the resulting image stacks are registered, filtered, the CTF fitted, and the resulting image data and metadata outputted in a format suitable for immediate Relion processing.

# Using Automator

[[images/Automator_SS.png]]

The Automator interface consists of a control sidebar on the left and six changeable plot functions.  

[Explain the sidebar]

[Explain the processing options]

[Explain the Plotting options]

[Live view]

Embed screenshots.

# Configuration of the computer running Zorro Automator

### Write permissions on fast SSD storage for Acquisition Computer

(If your IT department setup the system for you, skip to "Using Automator." If you don't understand any of this, talk to your IT department.) Here we assume you are running `automator` on a Linux install. We prefer Ubuntu 14.04 LTS as of 24-Feb-2016. For automated data collection, the SSD-arrays provided by Gatan will fill-up in less than 24 hours of automated collection. Therefore, `automator` must have write access on the Gatan (or FEI) computer. Forcing write permissions from a Linux-box to a Windows-box is a bit tricky, but this can be accomplished with some complicated CIFS mount settings in `/etc/fstab`.  Here is the example from our system:

    //gatan01.ethz.ch   /mnt/gatan01   cifs      user,uid=152855,gid=13449,rw,suid,credentials=/etc/cina_automator.cred,rw,file_mode=0770,dir_mode=0770   0 0

We have set the group id (`gid=13449`) to that of our ETH Zurich group ID so all our users have group read-write permissions on the files cina_automator creates on our mini-cluster storage (about 40 TB). The user id (`user=152855`) corresponds to the account of our IT administrator.  

Here the credentials file `/etc/cina_automator.cred` has the contents:
    username=WORKGROUP/VALUEDGATANCUSTOMER
    password=<some secret word provided by gatan to login>

### VNC access to cluster

We use a cheap Linux box adjacent to our microscope to act as a VNC terminal to our mini-cluster computer.  
This box connects to our cluster controller via VNC, which is running on Red-hat Linux.  

http://www.putorius.net/2015/04/how-to-install-vnc-server-in-red-hat-7.html

###### Screen resolutions for VNC

This allows for some custom, high-resolution screens on a VNC connection

Generate a modeline string with gtw
`gtw 2560 1600 59.9`
Add it as a mode to xrandr
`xrandr --newmode "2560x1600_59.90"  347.58  2560 2752 3032 3504  1600 1601 1604 1656  -HSync +Vsync`
Add the mode to the display 'VNC-0'
`xrandr --addmode VNC-0 2560x1600_59.90`
Change the output mode
`xrandr --ouput VNC-0 --mode 2560x1600_59.90`





