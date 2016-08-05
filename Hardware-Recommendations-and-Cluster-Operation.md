Zorro/Automator can keep up with automated data collection (approximately 700 x 5.0 GByte image stacks per day when using Latitude-S) if you design your pipeline well.

Zorro/Automator is designed to work with automatic data compression using one of lbzip2/pigz/7z.  All of these are parallelized compression programs that can compress and decompress data quickly. At some point we may go to `blosc` data compression.  Data compression relies on repeated elements, so floating-point data is harder to compress than integers.  **However we don't want to round to the nearest electron on counting detectors because the gain reference normalization will be lost!**  If your data is rounded to the nearest 0.01 of an electron  you can expect compression ratios of about x3.5, which means your data storage costs will be 350 % lower. 

The alternative is to track the gain reference, within the `ImageRegistrator.gainRef` and `ImageRegistrator.files['gainRef']` variables.  In this case `Zorro` will apply the gain reference when loading the data.

## Network

The `Automator` GUI is designed to move data across NFS (or CIFS) file shares.  If your microscope is not in the same domain as your cluster, then one possibility to push data across domains is to mount the cluster or microscope using Fuse SSHFS.  However, there is a large amount of overhead to SSHFS, so a dedicated synchronization script may be much faster, especially if you have FTP file transfer (as opposed to rsync/SCP).

## Cluster

`n_threads` How many threads to run `numexpr` and `pyfftw` with. Normally we pick the number of physical cores, and ignore whether a computer has hyperthreading or not, as Zorro is typically either memory- or IO-bound. 

`n_processes` for when using the Zorro skulk manager or Automator, the number of simultaneous processes to launch.  This should in general not be more than two per physical machine.  If operating on a cluster this is the maximum number of jobs that Zorro will have submitted at any one time (so in general you should set this to some number slightly greater than the number of nodes).  

`n_syncs` is the number of simultaneous synchronization (file copying) jobs to perform at once.  Depending on your network latency, 1-4 is suitable, with more syncs for a high network latency.  If the input and output folders are on the same file system the operation will be a rename rather than a copy.  Because registration and syncing operations are conducted asynchronously in `Automator` it is faster than using serial operation of `Zorro` on large data sets.

`files['qsubHeader']` should point to a header that contains all the magic lines that your `qsub` requires. The variables $JOB_NAME, $OUT_NAME, $ERR_NAME, and $N_THREADS will be filled in by Zorro (they are not environment variables).  Ours is as follows:
\#! /bin/bash
    \#\! /bin/bash
    #$ -N $JOB_NAME
    #$ -l nodes=1,rpn=1,ppr=$N_THREADS
    #$ -l membycore=3.6G
    #$ -cwd
    #$ -S /bin/bash
    #$ -o $OUT_NAME
    #$ -e $ERR_NAME
    #$ -j y
    #$ -m ea
    #$ -pe hybrid.$N_THREADS $N_THREADS
    #$ -q refinement.q

    export PATH="/scicore/projects/scicore-p-structsoft/ctf4:/scicore/pfs/scicore-p-structsoft/anaconda2/bin:/scicore/pfs/scicore-p-structsoft/Gctf_v0.50/bin:$PATH"
    export PYTHONPATH="$PYTHONPATH"
    source /scicore/soft/UGE/current/util/gepetools/gepetools.sh


### Installation on a Cluster

We've found it necessary to install our Python distribution onto our parallel file system, otherwise the modules `subprocess` and `multiprocessing` tend to be accessed too many times simultaneously and cause many problems.  If you have problems with submissions, or incomplete plots, this is a good sign there's too many simultaneous file accesses.  



## Cache Storage

The `ImageRegistrator.cachePath` can be set to some fast swap space to speed up some operations, when `Zorro` calls external operations such as `CTFFIND4` or `GCTF` or `GAutomatch`.  The default on Linux systems will be `/tmp`.  
