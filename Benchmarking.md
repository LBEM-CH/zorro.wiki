For optimal performance, Zorro may be run with multiple processes, with each process handling one image stack, and each Zorro process having some number of threads.  With modern processors and multi-threaded algorithms, often moving data from disk or memory to the CPU is the bounding step, and CPU features such as Hyperthreading can make the optimal distribution of resources non-obvious. This can be done seemlessly by using the Automator GUI to handle the separate processes (or using the zorroSkulkManager API from a scripting environment).

**The tl;dr is when using _Automator_ on machines with two Intel processors with Hyperthreading: use 2-4 processes at once and split the `n_threads` equal to the number of physical cores divided by the number of processes. I.e. run one job on each physical processor and ignore Hyperthreading.  By default it picks the right number of cores on Linux machines.**

Here we present some benchmarks for aligning single particle data consisting of 40 x 3838 x 3710 image stacks (2.27 GB). The file `zorro/scipts/zorro_benchmark.py` was used to generate these results, and can be used for testing on other CPUs (Linux-only). All benchmarks are conducted from a "standing start", which means there is some file I/O collisions when multiple processes are used. Each process does have its own separate file on disk, however.   

On linux systems, information about the CPU is contained in `/proc/cpuinfo`

###Test machine
* Dell Precision 7810 workstation
* Intel(R) Xeon(R) CPU E5-2680 v3 @ 2.50GHz CPUs
* Number of CPUs: 2
* Cores per CPU: 12
* Maximum threads per CPU: 24
* Total cores: 24
* Total threads: 48
* Disk: Kingston HyperX PCIe 480 GB SSD (~ 1.1 GB/s read rate)
* System RAM: 128 GB

Each of these CPUs have 12 cores and Hyperthreading, so the maximum number of threads is 2 x 12 x 2 = 48. 

### Benchmarks as of Zorro 0.6.0 (Python 3.4.5)

Using hyper-threading:
* 1 proc, 48 threads, time/stack: 85.4 s, CPU usage: 1668 %, max mem: 23.4 GB
* 2 procs, 24 threads, time/stack: 52.5 s, CPU usage: 2494 %, max mem: 33.8 GB
* 3 procs, 16 threads, time/stack: 41.1 s, CPU usage: 2230 %, max mem: 44.40 GB
* 4 procs, 12 threads, time/stack: 34.1 s, CPU usage: 2435 %, max mem: 57.8 GB

Avoiding hyper-threading:
* 1 proc, 24 threads, time/stack: 76.3 s, CPU usage: 1172 %, max mem: 32.3 GB
* 2 procs, 12 threads, time/stack: 41.8 s, CPU usage: 1473 %, max mem: 41.47 GB
* 3 procs, 8 threads, time/stack: 41.8 s, CPU usage: 1494 %, max mem: 50.48 GB
* 4 procs, 6 threads, time/stack: 32.2 s, CPU usage: 1746 %, max mem: 59.49 GB

Here we see 1-2 processes per physical CPU being a rule-of-thumb compromise between file I/O-bound and CPU-bound steps and RAM consumption. Due to the heavy optimization of CPU cache present in `FFTW` and `numexpr`, Zorro does not benefit from using hyperthreading to over-subscribe the number of physical cores. Zorro requires approximately 4x the stack size in free RAM.

[[images/Benchmark_Np2_Nt12.png]]

Figure 1: Example of benchmarking for 2 simultaneous processes of 12 threads each (i.e. full physical CPUs).  CPU throttle shows the active overclocking of the Xeon processor, and gives the rate relative to the advertised speed of 2.5 GHz. In our experience file I/O information is not updated in real-time, so the actual file I/O occurred at the start, during stack loading from disk.

[[images/perCPU_Np2_Nt12.png]]

Figure 2: Example of per CPU benchmarking, where each color represents a different physical core.  Here the maximum usage should be for 24 physical cores, 2400 %.

## Optimized Compilation of FFTW Library ##

The various FFTWs available online (in repos) are not necessarily well optimized (especially Red-Hat Linux, we've found).  `pyfftw` should have access to single-, double, and long-double-precision multi-threaded FFTW, compiled with all optimization flags (especially SSE and SSE2).  Here are step-by-step instructions on how to compile FFTW optimized for your machine.

First, download a tarball from www.fftw.org (http://www.fftw.org/download.html)

i.e. Download and untar, for example in `/tmp`:

    wget http://www.fftw.org/fftw-3.3.5.tar.gz
    tar -xvf fftw-3.3.5.tar.gz

then compile and install double-precision:

    ./configure --enable-sse2 --enable-avx --enable-threads --enable-fma --enable-shared 
    make all -j 8
    sudo make install

Then compile and install for single-precision:

    make clean
    ./configure --enable-single --enable-threads --enable-sse2 --enable-avx --enable-fma --enable-shared
    make all -j 8
    sudo make install

And finally long-double precision:

    make clean
    ./configure --enable-long-double --enable-threads --enable-fma --enable-shared
    make all -j 8
    sudo make install

If you previously installed `pyFFTW` you should reinstall it,

    pip install -I pyfftw

You may also want to set `--prefix=/some/path` if you prefer to install it somewhere other than the default location, if you don't have `sudo` rights or are using a `module` system, for example. Our module file contains the following `define`s for example:

    prepend-path	CPATH		$root/include
    prepend-path	LD_LIBRARY_PATH		$root/lib
    prepend-path	LIBRARY_PATH		$root/lib
    prepend-path	MANPATH		$root/share/man
    prepend-path	PATH		$root/bin
    prepend-path	PKG_CONFIG_PATH		$root/lib/pkgconfig


If you have the Intel C++ Compiler installed, you can compile with it instead and enable some more AVX instructions.  Newer versions of GCC (e.g. 5.4) can also compile with all instructions. e.g. :

    ./configure --enable-float --enable-threads --enable-sse2 --enable-avx --enable-avx2 --enable-avx512 -enable-fma --enable-shared "CC=icc"

## Enabling _Performance_ CPU Frequency Governor ##

Most modern highly parallelized CPUs scale dynamically with load, and almost all operating systems default to a mode that slows CPU clock speed.  Enabling the _performance_ mode can significantly increase the speed of all your processing tasks as there's never any delay in clock speed ramp-up.  First install cpufreq-utils if it's not already present, e.g. on Ubuntu/Debian,

    sudo apt-get install cpufrequtils

There are many ways to setup the performance governor, but here is a way to ensure that it stays on upon rebooting. On Ubuntu 16.04 LTS one can edit the following file:

    gksudo gedit /etc/init.d/ondemand

and insert the script fragment:

    ...
    read governors < $AVAILABLE
    case $governors in
        *performance*)
            GOVERNOR="performance"
            break
            ;;
        *interactive*)
            ...

Then reboot the machine. 
