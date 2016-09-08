When working at high resolution, crystalline contrast is often periodic, which generates periodicities in the cross-correlation.  Therefore we change a number of parameters to limit the likelihood of the cross-correlation "jumping a fringe" in the solution.

This is currently a "quick-and-dirty" tutorial, we will write a more complete one in the future.

    maxShift = 18
    preShift = True

Here we need to know the distance from the origin in the Fourier transform to the first Bragg spot in the Fourier transform.  This depends on your crystal and your pixelsize.  Use 50-65 % of the distance to the first Bragg spot (in pixels) to prevent fringe jumping.

Next, your image shape is probably not 4k x 4k.  Therefore you need to adjust `shapePadded` and `fouCrop`.  Ideally `shapePadded` should be a nice FFT dimension (see a list here: http://blake.bcm.edu/emanwiki/EMAN2/BoxSize).  We also probably want to use the information in the FFT up to Nyquist, so set `fouCrop` to zeros.

    shapePadded = [2400,2400]
    fouCrop = [0,0]

You may also want to turn up to the subpixel fraction to try and find the peak, to increase precision.

    subpixReg = 32

Last, you can use simpler correlation filtering/weighting schemes, here the Brad is the radius of the filter in Fourier space to apply to the cross-correlations.

    Bmode = 'conv'
    Brad = 1024
    weightMode = 'corr'

Also don't use dose filtering.  Hot pixel filtering should still work with scintillator CCD/CMOS detectors, as will background subtraction.