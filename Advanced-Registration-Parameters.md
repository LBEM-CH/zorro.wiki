Zorro has a large number of options because it is designed to work for a wide variety of applications.  Hence it may need to be tweaked for your particular application. For cryo-TEM Zorro is automatically optimized and the amount of user input is minimal.  

### Basic Options

`suppressOrigin` is `True` or `False` and tells whether a shift of `[0,0]` should be accepted or not.  It can be set to `True` if the gain reference is stale, or if a high dose rate (~ 8.0 e/pix/s) has been used as the origin may still have a peak.

`diagWidth` is the number of following frames to cross-correlate each frame to, and should be depending on how fast the cross-correlations deteriorate with dose. Typically we use 5 frames in all cases.

`CTFProgram` is whether to apply CTFFIND4 or GCTF to each stack. Optionally `'CTFFDIND4,Sum'` or `'GCTF,Sum'` operates on the Zorro-generated image sum (and is considerably faster). `Relion` compatible `_ctffind3.log` files are automatically generated as output. If `savePNG = True` then diagnostic images will also be generated.  Results are stored in the `CTFInfo` dictionary. 

`filterMode` is whether a `_zorro_filt.mrc` sum should be created, using per-frame dose-dependant filtering.  The methodology used is ported from `UnBlur`.  Operations are an ordered, command-seperated string.  For example, `'doseNorm,background'` applies first noise-power spectrum normalized dose filtering to an image, followed by fitting and subtraction of a 2D Gaussian to the intensity background.  Valid filter operations are 'dose', 'doseNorm', 'gaussLP', and 'background'

`compressFiles` is whether to compress all (large) output files or not.  In general this has a major performance penalty due to disk IO. We plan to add streaming compression in the future, which should greatly improve performance.

`gainRef` is the pointer to an array that contains a gain reference.  This can be used, for example, with SerialEM, to apply the gain reference during `loadData()` in `Zorro`.  One can set a filename in `files['gainRef']` which will then automatically apply the gain reference.  It is assumed the gain reference is a multiplication operation, not a division operation.

### Image Padding

`shapePadded` is the shape to pad each image with zeros to.  Typically for a Gatan K2 with `3838 x 3710` pixels we pad to `4096 x 4096` as this is a 'fast' dimension (being a power of the smallest prime number).  For other image dimensions, roughly a 15 % increase in each image dimension is appropriate. Images with high signal-to-noise ratio can use the `util.edge_mask` function instead of being padded. **A mask is required with Zorro.**  If you don't want to use a mask, use a phase correlation algorithm, it's much more efficient.

Furthermore a mask with arbitrary shape can be applied, for example, if you have a feature of interest, when interfacing via the Python API. 

`fouCrop` gives the shape the Fourier transformed images are cropped to before the inverse Fourier transforms.  This has a large impact on speed and registration precision.  Generally we like to crop to permit the first inter-atomic spacing ring (~ 0.35 nm) into the cropped Fourier space, which is usually `3072 x 3072`, or perhaps less at higher magnifications.

`shapeBinned` allows the images to be cropped prior to processing, which by default is done with Fourier cropping.  If `shapeBinned = None` no binning will be performed.  This is intended for use with super-resolution data.

### Registration options

`alignMode` is typically 'diag'.
* `'first'` is a conventional template-matching, using the first image in the stack as the template
* `'tri'` aligns each image to every other image.  
* `'diag'` aligns each image to `diagWidth` number of 
* `'auto'` is similar to `diag` but automatically stops itself when the calculated peak significance drops below the `peaksigThres` score, or when the diagonal width exceeds `autoMax`. This mode is not especially reliable at present and is not recommended.
* `‘autocorr‘` computes the autocorrelation of each image in the stack.

`maxShift`gives the maximum radius of the shift that can occur within `‘diagWidth‘` frames.  As such `80 x 80` pixels is usually more than sufficient.  If `preShift = True` is set then the window will follow the cross-correlation for the previous frame.  Pre-shifting is useful at high resolution with good SNR, such as STEM, were there is a potential for ‘lattice-jumping.’ 

`originMode` can be `None`, in which case the first frame is located at the origin, or `’centroid’` where the mean position of all frames is used as the origin.

`peaksigThres` is the peak significance (sigma) value to apply when using `’logistic’` as a weighting scheme or ‘`

`’logisticK’` and `’logisticNu’` are the other parameters used for `’logistic’` and `’autologistic’` modes.  

`Bmode` filtering the correlation map itself can enhance stability of the translation location, potentially at some loss of precision, depending on the SNR. For historical reasons we call this B-factor filtering 

* `'conv'` filters the correlation map with a Gaussian kernel in realspace. This is computationally cheap and effective in most situations.
* `'fourier'` uses Fourier filtering, which is expensive because it requires two additional Fourier transforms for each correlation, but can use arbitrarily sharp filters (such as Butterworth, Lanczos, and truncated Gaussians) available in `zorro.util.apodization`.
* `'opti'` uses a `conv` filter but automatically optimizes the `Brad` applied for each frame-to-frame correlation in order to maximize the peak significance score. 

`Brad` Sets the cut-off frequency radius (in pixels) where the filter damps the signal and noise to 1/e. See the function `setBfiltCutoff` if you want to calculate the `bRad` for a specific period (i.e. 0.3 nm).

`weightMode = ` 
* `corr` uses the raw correlation scores as weights. 
* `norm` normalizes the raw correlation scores to `[0,1]`.  This is equivalent to subtracting the smallest correlation score from all values.  Often used for materials science where transients can negatively affect some cross-correlations.
* `unweighted` uses weights of `1.0` for all equations.  Not recommended.
* `logistic` uses a logistics curve to smoothly weight correlations based on some threshold.  This requires some additional information, namely a threshold for set by `peaksigThres`.  There are also two ancilliary values `logisticK` and `logisticNu` which normally should not be changed. If you want to test different values of `logisticK` and `logisticNu` there is a test plotting function `plotLogistic`.
* `autologistic` is as for `logistic` but is calculated automatically from the cumulative distribution function of the sampled peak significance scores within `diagWidth`. 

`subPixReg` must be an integer. Sets the degree of oversampling (fraction of a pixel) to locate the correlation peak to. The default of 16 works well in all tested cases thus far. 

`subPixMethod = ` sets the subpixel alignment method to
* `'lanczos'` applies a real-space Lanczos kernel to effect subpixel shifts. This is fast and has limited drawbacks.
* `'fourier'` applies a phase gradient in Fourier-space to effect subpixel shifts.  This requires additional Fourier transforms and hence is slow. `‘fourier‘` results in strong sub-pixel shift artifacts compared to the `‘lanczos‘` mode and is not recommended.
* `'none'` just applies integer-pixel shifts, regardless of what `subPixReg` is set to, which has the benefit that it does not modify the underlying histogram of the image.

_Merits of subpixel alignment:_ All subpixel alignment methods will change the histogram of the underlying data. If you are concerned about recovering the original information and don't have enough storage space to keep the raw data, then use `none`. We did tests of STEM at about 70 pm resolution and there we find subpixel alignment is significant. However, even if you don't want to align the data to subpixel precision, registering it to subpixel precision seems to improve the stability of the result, probably because it reduces degeneracy in the equation set. 

### FFTW Interface

`fftw_effort` can be `FFTW_ESTIMATE`, `FFTW_MEASURE`, or `FFTW_PATIENT`.  We've had some bugs with `FFTW_PATIENT` and power-of-two size Fourier transforms, so we recommend the default `FFTW_MEASURE`.

`wisdom_file` points to a pickle file (e.g. `\mnt\cache\my_plans.pkl`). FFTW literally measures the speed of different algorithms and picks the best one; this is the planning process. It's important to do the planning while the computer is idle or the plan may be very bad.

### Cluster options

See: [Cluster Operation](https://github.com/C-CINA/zorro/wiki/Hardware-Recommendations-and-Cluster-Operation), which also contains information on optimizing for a single host.
