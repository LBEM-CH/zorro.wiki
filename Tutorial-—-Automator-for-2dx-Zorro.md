`Automator` is a graphical user interface (GUI) that controls a daemon (`zorroSkulkManager`) which watches an input directory for new `.dm4` files and automatically processes them.  Incidentally a skulk is a group of foxes; Zorro means fox in Spanish. Essentially it acts as a pipeline from a microscope image stack acquisition computer (in our case a Gatan computer running Latitude-Single Particle in GMS3.0) to a cluster, or less ideally a powerful workstation, where the resulting image stacks are registered, filtered, the CTF fitted, and the resulting image data and metadata outputted in a format suitable for immediate Relion processing.

# Configuration of the computer running Zorro Automator

(If your IT department setup the system for you, skip to "Using Automator") Here we assume you are running `automator` on a Linux install. We prefer Ubuntu 14.04 LTS as of 24-Feb-2016. For automated data collection, the SSD-arrays provided by Gatan will fill-up in less than 24 hours of automated collection. Therefore, `automator` must have write access on the Gatan (or FEI) computer. This can be accomplished with some complicated CIFS mount settings in `/etc/fstab`:

    //172.31.72.221/Users   /mnt/gatan01users   cifs      user,uid=152855,gid=13449,rw,suid,credentials=/etc/cina_automator.cred,rw,file_mode=0770,dir_mode=0770   0 0

Here the credentials file has the format:
    username=WORKGROUP/VALUEDGATANCUSTOMER
    password=<some secret>

We have a terminal-box setup adjacent to the 
This box connects to our cluster controller via VNC, which is running on Red-hat Linux.  

http://www.putorius.net/2015/04/how-to-install-vnc-server-in-red-hat-7.html

# Using Automator



TO DO

Embed screenshots.

Emphasize the need to take a movie of vacuum to establish the base peak significance threshold.

