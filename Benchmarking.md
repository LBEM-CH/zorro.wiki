For optimal performance, Zorro may be run with multiple processes, with each process handling one image stack, and each Zorro process having some number of threads.  With modern processors, often moving data from disk or memory to the CPU is the bounding step, and CPU features such as Hyperthreading can make the optimal distribution of resources non-intuitive.   

**The tl;dr is for machines with two Intel processors with Hyperthreading: use 2 processes at once and each process has `n_threads` equal to the half the number of physical cores.  I.e. run one job on each processor and ignore Hyperthreading**

Here we present some benchmarks for aligning single particle data consisting of 40 x 3838 x 3710 image stacks. All results here are presented for a Dell Precision T7810 equipped with two Intel(R) Xeon(R) CPU E5-2680 v3 @ 2.50GHz CPUs.  Each of these CPUs have 12 cores and Hyperthreading, so the maximum number of threads is 48. The file `zorro/scipts/zorro_benchmark.py` was used to generate these results, and can be used for testing on other CPUs. All benchmarks are conducted from a "standing start", which means there is some file I/O collisions when multiple processes are used. Each process does have its own separate file, however.   

On linux systems, information about the CPU is contained in `/proc/cpuinfo`

Intel(R) Xeon(R) CPU E5-2680 v3 @ 2.50GHz CPUs

Number of CPUs: 2

Cores per CPU: 12

Maximum threads per CPU: 24

Total cores: 24

Total threads: 48

Disk: Kingston HyperX PCIe 480 GB SSD (~ 1.1 GB/s read rate)

System RAM: 128 GB

* Case #1: 1 process, 48 threads: 102 s per 40-frame stack
* Case #2: 2 processes, 24 threads each: 89 s per 40-frame stack
* Case #3: 4 processes, 12 threads each: 221 s per 40-frame stack
* Case #4: 1 process, 24 threads: 105 s per 40 frame-stack
* Case #5: 2 processes, 12 threads: **67 s per 40 frame-stack**

Due to the heavy optimization of CPU cache present in `FFTW` and `numexpr`, Zorro does not benefit from Hyperthreading.  
