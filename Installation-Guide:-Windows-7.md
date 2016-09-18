# Step 1: Install Scientific Python Distribution

A scientific python distribution, with the `numpy`/`Scipy` stack, is required.  Here we provide some suggestions for Windows. Currently Python 2.7 and 3.4 are supported. We recommend the free Anaconda Python 2.7 distribution from Continuum.

https://www.continuum.io/downloads

WinPython is also another good choice:

https://winpython.github.io/

**For Windows users**: to execute command-line installation instructions, please use the command prompt that comes bundled with your Python package, it will set environment paths properly so that you can call commands like `pip` and `python`.  

# Step 2: Install pyFFTW

`FFTW` is the Fastest-Fourier Transform in the West library, which accelerates `zorro` by almost 400 % compared to `Scipy`'s FFTpack.  `pyFFTW` is a simple Python binding around `FFTW` that `zorro` uses.  From your Python command window, install `pyfftw` from the PyPI repository as follows:

`pip install pyfftw`

If that is not successful, for Windows, Christoph Gohlke maintains a large repository for scientific Python modules that can be used to install dependencies (such as pyFFTW):

http://www.lfd.uci.edu/~gohlke/pythonlibs/#pyfftw

Download the appropriate version (usually cp27 for Python 2.7):

Alternatively, it may be built from the Github source:

https://github.com/hgomersall/pyFFTW

# Step 3: Install PySide

With Anaconda, PySide may be installed as:

`pip install pyside`

or if you have trouble with that, as:

`conda install pyside`

See the PySide installation guide for more information: 

https://pypi.python.org/pypi/PySide/1.2.4

# Step 4: Install Zorro

Install `zorro` using the wheel appropriate to your OS.  With your Python installation command prompt:

`pip install -I zorroautomator`

We may also provide `conda` wheels in the future. The PyPi repository for `zorro` may be found here:

https://pypi.python.org/pypi/zorroautomator/

If we have not built a wheel for your OS, then pip will try to compile `zorro` from source.
