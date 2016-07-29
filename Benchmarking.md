For optimal performance, Zorro may be run with multiple processes, with each process handling one image stack, and each Zorro process having some number of threads.  With modern processors and multi-threaded algorithms, often moving data from disk or memory to the CPU is the bounding step, and CPU features such as Hyperthreading can make the optimal distribution of resources non-obvious.   

**The tl;dr is for machines with two Intel processors with Hyperthreading: use 2 processes at once and each process has `n_threads` equal to the half the number of physical cores.  I.e. run one job on each physical processor and ignore Hyperthreading**

Here we present some benchmarks for aligning single particle data consisting of 40 x 3838 x 3710 image stacks. The file `zorro/scipts/zorro_benchmark.py` was used to generate these results, and can be used for testing on other CPUs. All benchmarks are conducted from a "standing start", which means there is some file I/O collisions when multiple processes are used. Each process does have its own separate file on disk, however.   

On linux systems, information about the CPU is contained in `/proc/cpuinfo`

Test machine:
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

* Case 0: 1 processes, 48 threads each, time per stack: 99.721 s
* Case 1: 2 processes, 24 threads each, time per stack: 78.520 s
* Case 2: 3 processes, 16 threads each, time per stack: 58.777 s
* Case 3: 4 processes, 12 threads each, time per stack: 212.723 s
* Case 4: 1 processes, 24 threads each, time per stack: 98.512 s
* Case 5: 2 processes, 12 threads each, time per stack: 57.180 s
* Case 6: 3 processes, 8 threads each, time per stack: **48.202 s**
* Case 7: 4 processes, 6 threads each, time per stack: 240.462 s


When there are too many threads moving too much data between memory and the CPUs, the performance of Zorro drops of.  Here we see 1.5 processes per physical CPU being an ideal compromise between file I/O-bound and CPU-bound steps. Due to the heavy optimization of CPU cache present in `FFTW` and `numexpr`, Zorro does not benefit from Hyperthreading.  
