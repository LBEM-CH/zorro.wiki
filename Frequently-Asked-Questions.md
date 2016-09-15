### Can I use my favorite Python distribution?

In general, yes, but it may be (much) slower. `pyFFTW` should be linked to an `FFTW` compiled with all optimizations enabled (especially SSE, SSE2 instructions and multi-threading). Having our `numexprz` package (which is compatible with `float32` and not `float64`) is also important for CPU based computation.  We are working on a `numexpr-3.0` branch which hopefully will remove `numexprz` from `zorro` in the future (https://github.com/robbmcleod/numexpr/tree/numexpr-3.0).  

### Do I have to use a mask?

Yes, otherwise you should use a phase correlation algorithm as they are more computationally efficient.  Zero-padding is the typical way to make a mask, if you merely want to reduce intensity variation and fixed-pattern noise correlation artifacts.  

### What shape can my mask be?

Masks do not have to be rectangular, but they should preferably be binary (composed of 0s and 1s, although soft masks _are_ possible), reasonably smooth and not have overly small elements. I.e. you can mask out a 100 pixel area in the middle of the image, but masking single pixels will not produce the desired results.  This is due to sampling issues between real-space and reciprocal-space (ringing artifacts). Ideally around 10-20% of your total pixels should be mask pixels to limit the dynamic range issues that can result with single-precision reals ('float32').  

Masks can be designed in-advance for segmented detectors, beamstops, and other apertures/vignettes in the field-of-view and loaded through the interface.

### Can I import 4-bit/8-bit data from SerialEM?

We offer support for 4-bit MRCs saved with data type `101` as well as 8-bit MRCs.  You must save the appropriate gain reference and point to it (the Automator GUI has a field for this, or set `zorro.ImageRegistrator.files['gainRef']` if you are scripting). Usually we make a folder for each set of raw images associated with a gain reference, and put the gain reference (which can be `.dm4`) in a subfolder, e.g.

`./raw_<date_and_time>/`

and

`./raw_<data_and_time>/gainref/`

### Can I import `SER`/`EMI` files from my FEI microscope?

No but this is on our TODO list.  Python packages such as `hyperspy` can be used to do the image conversions.

### How can the result be computed faster?

1. Use a `fouCrop` value.  `UnBlur` for example automatically Fourier crops your Fourier spectra to `[1024,1024]`.  In general, `Zorro` prefers to have high-frequency information up to about 3.0 Angstroms.  We typically use `fouCrop = [3072,3072]` which at a magnification of about x37k on a Gatan K-2 still permits the carbon and ice  rings to contribute to the alignment.  If using super-resolution data, use `shapeBinned` to bin the data before alignment.
2. Set the environment variable `$TMPDIR` to point to a fast scratch space (i.e. SSD or RAMdisk).
2. If you just want a semi-live result, use 'fouCrop = [1024,1024]' and a `diagWidth=3` for example, and reprocess the result later with greater values on a cluster environment.
3. Do operations such as subpixel interpolation and B-factor filtering in real-space with convolutions ('lanczos' instead of 'fourier'), as they are faster and tend to generate fewer artifacts.  
4. Use a cluster environment with a very short queue so Zorro can sneak in jobs onto idle nodes.
5. Use GCTF or CTFFIND4.1 instead of CTFFIND4.0, and run on the stack sum instead of incoherently on the raw frames. This can save about 40 s per stack; GCTF requires a GPU on-board the processing computer.
6. Turn on multiprocessing of plots. Rendering some of the individual plots takes ~5 s each, so if they are rendered in parallel rather than serially about 30 s can be saved per stack. 
7. Turn off options such as dose filtering and and file compression.
8. Do not save an aligned movie (it can be computed later from the `.log` file if needed)
9. Do not use interactive (-i) mode with the Python console.
10. Our TODO list includes a number of optimizations for the future: 1.) Switch to real -> complex -> real FFTs, which will not be faster but roughly halve the memory requirements; 2.) memory mapped files could also let us greatly improve file IO load, multi-threading, and memory consumption (currently numpy.memmap has some bugs when we tested it). Primarily though we want to release a new and improved `numexpr3` virtual machine. 
