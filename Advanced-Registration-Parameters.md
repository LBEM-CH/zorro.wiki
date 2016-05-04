Zorro has a large number of options because it is designed to work for a wide variety of applications.  Hence it often may need to be tweaked for your particular application. For cryo-TEM Zorro is automatically optimized and the amount of user input is minimal.  

### Image Padding

`shapePadded` is the shape to pad each image with zeros to.  Typically for a Gatan K2 with `3838 x 3710` pixels we pad to `4096 x 4096` as this is a 'fast' dimension (being a power of the smallest prime number).  For other image dimensions, roughly a 15 % increase in each image dimension is appropriate. Images with high signal-to-noise ratio can use the `util.edge_mask` function instead of being padded.

`fouCrop` gives the shape the Fourier transformed images are cropped to before the inverse Fourier transforms.  This has a large impact on speed and registration precision.  Generally we like to crop to permit the first inter-atomic spacing ring (~ 0.35 nm) into the cropped Fourier space, which is usually `3072 x 3072`, or perhaps less at higher magnifications.

### Registration options

`alignMode` is typically 'diag' and should be 4-6, depending on how fast the cross-correlations deteriorate with dose.  
* `'first'` is a conventional template-matching, using the first image in the stack as the template
* `'tri'` aligns each image to every other image
* `'diag'` aligns each image to `diagWidth` number of 
* `'auto'` is sort of like `diag` but automatically stops itself when the calculated peak significance drops below the `peaksigThres` score, or when it exceeds `autoMax`. This mode is not especially reliable at present and is not recommended.




### Masked intensity-Normalized Cross-Correlation

Zorro uses a correlation algorithm that minimizes the impact of fixed-pattern noise from detector artifacts and uneven intensity.  Furthermore a mask with arbitrary shape can be applied, for example, if you have a feature of interest. **A mask is required with Zorro.**  If you don't want to use a mask, use a phase correlation algorithm, it's much more efficient. Typically we just zero-pad our images and use those new pixels as the mask.

`shapePadded` If the user doesn't supply a mask, images will be zero padded out to this shape. This is highly recommended for cryo-TEM, for our Gatan K-2 we pad from `[3838,3710]` to `[4096,4096]`. FFTW cannot compute all dimensions equally fast. The function `util.findValidFFTWDim` can be used to select intelligent dimensions that FFTW can compute (relatively) efficiently.
`subPixReg` must be an integer. Sets the degree of oversampling, or fraction of a pixel, to locate the correlation peak to. The default of 16 works well in all tested cases thus far. 

`subPixMethod = ` sets the subpixel alignment method to
* `'lanczos'` applies a real-space Lanczos kernel to effect subpixel shifts. This is fast.
* `'fourier'` applies a phase gradient in Fourier-space to effect subpixel shifts.  This requires additional Fourier transforms and hence is slow. If you have very sharp features in your image it will produce fewer artifacts than `lanczos`.
* `'none'` just applies integer-pixel shifts, regardless of what `subPixReg` is set to.

_Merits of subpixel alignment:_ All subpixel alignment methods will change the histogram of the underlying data. For cryo-TEM, it's of questionable value due to the poor SNR.  If you are concerned about recovering the original information and don't have enough storage space to keep the raw data, then use `none`. In contrast, we did tests of STEM at about 70 pm resolution and there we find subpixel alignment is significant. However, even if you don't want to align the data to subpixel precision, registering it to subpixel precision seems to improve the stability of the result, probably because it reduces degeneracy in the equation set. 

### Multi-reference mode

Zorro differs from most image alignment software in that it defaults to a multi-reference approach, i.e. it tries to minimize the impact of noise in images by aligning each image to multiple images and minimizing the error of the resulting set of equations. 

* `maxShift` allows one to limit the maximum radius to which each frame shift can be.  This can improve stability a bit, and speed a bit, and is highly recommended when `saveC` is `True` to conserve memory.  It only applies up to `diagWidth`. For crystalline specimens `maxShift` should be around half of the lattice spacing and `preShift` should be `True`.  `preShift` shifts the mask that is `maskShift` to be centered over the previous frame-to-frame shift. `preShift` is not recommended for very noisy data (i.e. cryo-TEM).  


`weightMode = ` 
* `corr` uses the raw correlation scores as weights
* `norm` normalizes the raw correlation scores to `[0,1]`.  This is equivalent to subtracting the smallest correlation score from all values
* `unweighted` uses weights of `1.0` for all equations.  Not recommended.
* `logistic` uses a logistics curve to smoothly weight correlations based on some threshold.  This requires some additional information, namely a threshold for set by `peaksigThres`.  There are also two ancilliary values `logisticK` and `logisticNu` which normally should not be changed. If you want to test different values of `logisticK` and `logisticNu` there is a test plotting function `plotLogistic`.

`originMode = `
* `'centroid'` uses the center-of-mass of all frames as the `[0,0]` position.
* `None` sets the first frame as having position `[0,0]` and all other frames

`suppressOrigin` is `True` or `False` and tells whether a shift of `[0,0]` should be accepted or not.  Generally this should be `False` because the point of the MNXC algorithm is to suppress this fixed-pattern noise naturally. However, if the gain reference is stale, or if a high dose rate (~ 8.0 e/pix/s) has been used the origin may still have a peak.

### Correlation filtering

Applying a filter to the correlation map itself can enhance stability of the translation location, potentially at some loss of precision, depending on the SNR. For historical reasons we call this B-factor filtering 

`Bmode = `
* `'conv'` filters the correlation map with a Gaussian kernel in realspace. This is computationally cheap and effective in most situations.
* `'fourier'` uses Fourier filtering, which is expensive because it requires two additional Fourier transforms for each correlation, but can use arbitrary filters (such as Butterworth, Lanczos, and truncated Gaussians).
* `'opti'` uses a `conv` filter but automatically optimizes the `Brad` applied for each frame-to-frame correlation in order to maximize the peak significance score. 

`Brad` Sets the cut-off frequency radius (in pixels) where the filter damps the signal and noise to 1/e. See the function `setBfiltCutoff` if you want to calculate the `bRad` for a specific period (i.e. 0.3 nm).
`BfiltType` is the name of the filter used by `util.apodization` to construct a `fourier` filter.


### FFTW Interface

`fftw_effort` can be `FFTW_ESTIMATE`, `FFTW_MEASURE`, or `FFTW_PATIENT`.  We've had some bugs with `FFTW_PATIENT` and power-of-two size Fourier transforms, so we recommend the default `FFTW_MEASURE`.

`wisdom_file` points to a pickle file (e.g. `\mnt\cache\my_plans.pkl`). FFTW literally measures the speed of different algorithms and picks the best one; this is the planning process. It's important to do the planning while the computer is idle or the plan may be very bad.

### Cluster options

See: 
[Insert link]

`n_threads` How many threads to run `numexpr` and `pyfftw` with. Normally we pick the number of physical cores, and ignore whether a computer has hyperthreading or not.  Often two processes running simultaneously is the most efficient approach.