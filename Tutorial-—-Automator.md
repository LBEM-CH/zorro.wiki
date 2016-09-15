`Automator` is a graphical user interface (GUI) that controls a daemon (`zorroSkulkManager`) which watches an input directory for new `.dm4` files and automatically processes them.  Incidentally a skulk is a group of foxes; Zorro means fox in Spanish. Essentially it acts as a pipeline from a microscope image stack acquisition computer (in our case a Gatan computer running Latitude-Single Particle in GMS3.0) to a cluster, or less ideally a powerful workstation, where the resulting image stacks are registered, filtered, the CTF fitted, and the resulting image data and metadata outputted in a format suitable for immediate Relion processing.

# Using Automator

If you installed `zorro` with `pip` then navigate to where you want your output files to be and then the automator GUI can be started as:

`> automator &`

[[images/Automator_SS.png]]

The Automator interface consists of a control sidebar on the left and six changeable plot functions.  

Automator uses `.ini` files to save its current configuration.  If there is one (_and only one_) `.ini` file in the current working directory, then it will be loaded on startup. Initialization files can be manually saved and loaded by the user in `Files->Save config` and `Files->Load config`.  

###Folder locations

The first task before you can run Automator is to set the pathing for where input stacks to-be-processed are expected to appear, and where you would like the results to be placed. 

[[images/FolderLocs_SS.png]]
_This image is out-of-date, but shows the main features of the path interface_

The input directory is usually for us a `cifs` folder mounted on our Gatan control computer where `SerialEM` or `Gatan Microscopy Suite` save the output stacks to.  This directory is polled by Automator when it is running.  Having write permissions on this folder to delete stacks once they are moved is helpful to avoid filling up the disk.

Zorro works similar to Relion and similar programs, in that it uses the directory it was started from as the <project> directory and places all files relative to the <project> directory. The relative pathing allows entire projects to be archived and moved between computers without sacrificing portability. The log directory is where the `.zor` log files are placed.  All other output files are stored with paths relative to the `.zor` file, so this is essentially the root directory for your project.  The subdirectory paths indicate where to put stack sums, aligned stacks (for movie processing), raw stacks (for archiving for future improvements to `zorro`), and the output figures.  These subdirectories can be relative (to the current directory) or real paths.  

###Configuration 

The configuration tabs work like an accordion in that the user clicks the headers to see the various tool boxes of parameters.  For specific advice on which parameters are best see:

https://github.com/C-CINA/zorro/wiki/Advanced-Registration-Parameters

###Stack browser

The stack browser shows all the image stacks in the input or output directories. Double-click the file to make it active, for both the plot frames and the controls button bar. The color of the name indicates its status:

* yellow - new file
* deep pink - file is copying
* forest green- ready for processing (in the queue)
* steel blue - processing
* purple - finished, (waiting on archiving)
* grey - complete (any archiving)
* red - error state

When files are finished their extension will change from `.dm4` to `.dm4.zor` or `.mrc` to `.mrc.zor`, indicating that the Zorro log file now is the representation.  All paths are stored relative to this log file, if you wish to move the data in the future.

###Controls button bar

This button bar in the bottom-left corner controls the entire Automator system or operates on the selected image stacks in the stack browser.  

* [[images/go-next.png]] Starts running Automator in automatic mode, using a `zorroSkulkManager`.  It will poll the input directory every second for new files and automatically process them using the parameters set in the Configuration tabs.

* [[images/process-stop.png]] Halts all operations of the `zorroSkulkManager`.  

* [[images/boxes.png]] Applies particle picking to all highlighted stacks in the browser using the selected method and parameters.  `cntl-A` will highlight all stacks in the browser.  

* [[images/view-refresh.png]] Deletes the results for the selected images and puts them back into the queue with top priority to be reprocessed.  This is useful if you want to test different configuration parameters. `cntl-A` will highlight all stacks in the browser 

* [[images/user-trash.png]] Deletes **all** files associated with the selected stack.  A confirmation dialog will pop-up.  Deleted stacks cannot be recovered.  We generally use this for completely broken stacks, or when `ctffind4` fails.  Note that `ctffind4.1` and `gctf` are generally 100 % stable.

###Plot frames

The plotting functionality is controlled with each of the six frames being independant and customizable.  The configuration of the plot frames is saved with the `.ini` files from `File->Save config`.  

* [[images/application-resize.png]] Pops-out a new plot in its own window which may be maximized, to better view the plot.  

* [[images/monitor-live.png]] The _live view_ button controls whether the plots are rendered on-the-fly, or if saved `.png` files on disk are used. This can cause a large performance penalty when used with full-size output images.  However, many of the interactive functions only work in live mode.

* [[images/color.png]] Cycles the colormap for image and matrix type plots from grayscale to jet to gnuplots.  

* [[images/colorbar.png]] Toggles when a colorbar (i.e. z-axis) is shown on image-style plots.  

* [[images/magnifier-zoom-in.png]] Zooms in on live plots.

* [[images/magnifier-zoom-in.png]] Zooms out on live plots.

* [[images/boxes.png]] Toggles whether to display particle boxes or not if particles have been picked for the current micrograph.

* [[images/logscale.png]] Toggles whether to use log scaling for images.  Recommended for diffraction and Fourier transformed data, to increase the dynamic range.  

* [[images/histogram.png]] Toggles whether to use histogram-normalized contrast limits for images or not.  Otherwise the image min-max is used. The spinbox to the right controls the order of magnitude of the histogram cutoff, so `-3` is `1.0E-3`.  

* For image stacks, [[images/arrow.png]] and [[images/arrow-180.png]] controls the image index, shown by the edit box in-between the two buttons.

Finally the combination box on the far-right changes the type of plot used. In general one can simply explore the options, but here are some popular options:

* Drift: gives the frame translations with error bars as precision estimates.
* Drift error: gives the error (clustering) of the frames.  The provided mean values do not include weighting so may not reflect the actual precision of the result.
* CTFFIND4 Diagnostic: shows the output of CTFFIND4 plus some additional annotations.
* Image Sum: The sum of all aligned frames
* Dose-filtered image sum: The sum of aligned frames, with per-frame Gaussian filtering applied using the approach outlined in _UnBlur_.
* Fourier mag: Fourier transformed magnitude (absolute values).  Use log-scaling.
* Polar Fourier mag: The Fourier magnitude polar transformed, which makes it easier to see astigmatism in the Thon rings (which are not straight when astigmatism is present).

###Judging alignment success

* Did CTF fitting work?  This is usually the weakest link, and there's no point in particle picking if the CTF parameter of the particles cannot be estimated.  Look at the correlation coefficient and the maximum fit resolution values.
* Drift: Does it follow a trajectory?  Are the error bars larger than the drift?  
* Drift error: Because weighting is not applied here, high pixel errors may not be indicative of registration success.  However in general, and error > 1.0 pix is a failure and < 0.33 pix is successful, for cryo-TEM.  For materials science often the pixel error is 1/16th of a pixel.
* Logistics plot: This is the most useful plot to evaluate success but also the hardest to understand. The weighting curve should be roughly orthogonal to the scattered data, such that scatter points that have high error (> 1.0 pix) are deweighted to nothing. See the Zorro publications to better understand this plot.
* Dose-filtered sum: Can you see your particles?

# Configuration of the computer running Zorro Automator (Advanced)

### Adding auxiliary programs

Automator can use various auxiliary programs for: particle picking, CTF estimation, and file compression, as part of its pipeline processing.  The end goal of the Zorro pipeline is to generate extracted particle stacks ready for 2-D classification in `Relion` or other single particle reconstruction software.  They must be found in your system path (i.e `echo $PATH` on Linux systems). 

The currently supported  auxiliary programs are:

* CTFFIND4 as `ctffind`
* Gautomatch as `gautomatch`
* Gctf as `gctf` (**TODO**)
* 7-zip as `7z`
* lbzip2 as `lbzip2`
* pigz as `pigz`

where the `code` indicates the expected name of the executable function.


### Write (delete) permissions on fast SSD storage for (Gatan) Acquisition Computer

_(If you don't understand this section, please see your IT department.)_

Here we assume you are running `automator` on a Linux install. We prefer Ubuntu 14.04 LTS as of 24-Feb-2016. For automated data collection, the SSD-arrays provided by Gatan will fill-up in less than 24 hours of automated collection. Therefore, `automator` must have write access on the Gatan (or FEI) computer. Forcing write permissions from a Linux-box to a Windows-box is a bit tricky, but this can be accomplished with some complicated CIFS mount settings in `/etc/fstab`.  Here is the example from our system:

    //gatan01.ethz.ch   /mnt/gatan01   cifs      user,uid=152855,gid=13449,rw,suid,credentials=/etc/cina_automator.cred,rw,file_mode=0770,dir_mode=0770   0 0

We have set the group id (`gid=XXX`) to that of our ETH Zurich group ID so all our users have group read-write permissions on the files cina_automator creates on our mini-cluster storage (about 40 TB). The user id (`user=YYY`) corresponds to the account of our IT administrator.  

Here the credentials file `/etc/cina_automator.cred` has the contents:
    username=WORKGROUP/VALUEDGATANCUSTOMER
    password=<some secret word provided by gatan to login>

### Using `sshfs` to mount remote 

_(If you don't understand any of this, talk to your IT department.)_

Our cluster systems are not located within our IT domain so we make use of the `sshfs` file system to remotely mount a petabyte system in our `/etc/fstab`:

`<username>@<remote server IP>:/<remote target directory>           /mnt/<mount point>  fuse.sshfs   nobootwait,allow_other,IdentityFile=~/.ssh.id_rsa                  0 0`

On Ubuntu/Debian the appropriate pre-requisite repo is 

`sudo apt-get install sshfs`

Here `ssh` keys were copied using `ssh-copy-id`. For security reasons you should have a user on the remote that has no write permissions except to the remote target.  

**Note:** `sshfs` has a major performance penalty associated with it. We recommend saving the figures locally in this case.  

### VNC access to cluster

_(If you don't understand this section, please see your IT department.)_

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




