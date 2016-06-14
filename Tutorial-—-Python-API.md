Zorro is currently organized similar to `numpy` in that it has several sub-packages: `zorro` itself, the `automator` GUI which also includes the skulk manager for pipelined operation in a network connected to the detector computer, and `numexprz` which is a variation on the standard `numexpr` library but with support for `complex-64` data types.  We hope to eventually remove `numexprz` with the eventual release of `numexpr-3.0` which will include support for all `numpy` data types.  

`zorro` and `automator` share `matplotlib` plotting functions in `zorro.zorro_plotting`.

`zorro.zorro_util` contains a number of useful utility functions for file manipulation and other stand-alone functions that do not fill well into the `zorro.ImageRegistrator` class.  

The input-output modules `zorro.ioMRC` and `zorro,ioDM` include support for reading and writing `.MRC` files, and reading Digital Micrograph `.DM4` files respectively.  Zorro can also read `TIFF` format stacks and `HDF5` format files with `PyTables` (although at present it is not compatible with EMAN2’s `HDF5` files).  
There are a number of sample scripts available in the `…/zorro/scripts/` directory that may be used as learning templates for your custom applications.

[Output doc-string output.]
