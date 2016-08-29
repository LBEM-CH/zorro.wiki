# Step 1: Install Scientific Python Distribution

A scientific python distribution, with the `numpy`/`Scipy` stack, is required.  Here we provide some suggestions for Linux/MacOSX and Windows. Currently Python 2.7 and 3.4 are supported.

### For Linux and MacOSX

Linux and MacOSX come packaged with a Python distribution, but it may not be the easiest path to install the necessary scientific computing modules. Rather, we recommend the free Anaconda Python 2.7 distribution from Continuum.

https://www.continuum.io/downloads

#####  Setup PATH environment variable

On linux, in your `~/.profile` file, append the environment variable PATH to point to the Anaconda executable, typically

    export PATH = "~/anaconda3/bin:$PATH"

On MacOSX and Windows this should be done by the installer.

## For Windows

Anaconda is also available for Windows, using the above link. WinPython is also another good choice:

https://winpython.github.io/

For Windows, Christoph Gohlke maintains a large repository for scientific Python modules that can be used to install dependencies (such as pyFFTW):

http://www.lfd.uci.edu/~gohlke/pythonlibs/

# Step 2: Install pyFFTW

`FFTW` is the Fastest-Fourier Transform in the West library, which accelerates `zorro` by almost 400 % compared to `Scipy`'s FFTpack.  `pyFFTW` is a simple Python binding around `FFTW` that `zorro` uses.  

###For Linux and Mac

Install FFTW itself. Ideally one would compile FFTW from source with all optimizations enabled. The difference between repo FFTWs and a fully optimized one can be up to 200 %.  A step-by-step guide is provided at: https://github.com/C-CINA/zorro/wiki/Benchmarking

To install from a repo:

**For Ubuntu**:

`apt-get install libfftw3-dev`

**For RHEL/CentOS/Fedora**:

`yum install fftw3-devel`

**For MacOSX**:

`brew install fftw`

If you don't have `brew` installed on MacOSX ask Google how to do so.

***


After installing `fftw` you can install `pyfftw` as follows:

`pip install pyfftw`


###Windows

On Windows systems, we recommend downloading the pyFFTW installer from Christoph Gohlke:

http://www.lfd.uci.edu/~gohlke/pythonlibs/#pyfftw

Alternatively, it may be built from the Github source:

https://github.com/hgomersall/pyFFTW

# Step 3: Install PySide

With Anaconda, PySide may be installed as 

`conda install pyside`

If the version of PySide is not recent enough (i.e. MacOSX), you may need to install PySide from source using pip (which will be slower),

`pip install pyside`

See the PySide installation guide for more information: 

http://pyside.readthedocs.org/en/latest/building/linux.html

# Step 4: Install Zorro

Install `zorro` using the wheel appropriate to your OS.  With your Python installation bin directory in your system path, start a terminal and type:

`pip install zorroautomator`

We may also provide `conda` wheels in the future.

**For Windows users**: Use the link "Anaconda Command Prompt" found the the Start Menu folder for Anaconda, or similar for WinPython.  These links will set your environment variables appropriately so that `pip` is in the path.

The PyPi repository for `zorro` may be found here:

https://pypi.python.org/pypi/zorroautomator/

If we have not built a wheel for your OS, then pip will try to compile `zorro` from source.

# (Optional) Step 5: Using Anaconda with EMAN2

If you are a heavy user of `EMAN2` you may want to modify it to work with a more recent Python installation. `EMAN2` comes with its own unique Python installation that tries to override the system python executable.  This can be bypassed with some simple changes to the `eman2.bashrc` file, to not use `EMAN2/extlib/bin/python` :

    export EMAN2DIR=/opt/EMAN2
    export PATH=${EMAN2DIR}/bin:$PATH
    export PYTHONPATH=${EMAN2DIR}/lib:${EMAN2DIR}/bin:${PYTHONPATH}
    alias sparx=sx.py

Anaconda will need an additional database package and GUI handles which may be installed with the conda manager:

`conda install bsddb pyqt pyopengl`

With this, command-line `EMAN2` apps should work normally, as will `iPython`. The `spyder` IDE is in general not very compatible with `EMAN2`, unless you manage to get them both using the same copy of `Qt`. `Sparx` will work with `Spyder`, and some sub-imports can be done from `EMAN2` (i.e. `from eman2 import EMData`). `EMAN`2 and `Sparx` both make widespread use of global imports (such as `from eman2 import *`) which often cause namespace collisions and may cause you to pull out your hair. Guido van Rossum (the original author of the Python language) is on record as stating that global imports is a mistake. You have been warned. Often a better solution is to run `bash` scripts for `EMAN2` scripts that you use that call the `source eman2.bashrc` and then call the python script in question.  