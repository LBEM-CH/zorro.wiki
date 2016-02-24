# Install Scientific Python 2.7 Distribution

A scientific python distribution, with the Numpy/Scipy stack, is required.  Here we provide some suggestions for Linux/MacOSX and Windows.

### For Linux and MacOSX

Linux and MacOSX come packaged with a Python distribution, but it may not be the easiest path to install the necessary scientific computing modules.  Rather, we recommend the Anaconda Python 2.7 distribution from Continuum.

https://www.continuum.io/downloads

#####  Setup PATH environment variable

On linux, the `.profile` file should define the environment variable PATH to point to the Anaconda executable, typically

    export PATH = "/opt/anaconda/bin:$PATH"

On MacOSX this should be done by the installer.

## For Windows

Anaconda is also available for Windows. WinPython is also another good choice:

https://winpython.github.io/

For Windows, Christoph Gohlke maintains a large repository for scientific Python modules:

http://www.lfd.uci.edu/~gohlke/pythonlibs/

**For Windows users, use the command-prompt link provided by the installer** (WinPython or Anaconda), which can be found in the associated start menu.  This will setup your system environment variables correctly.

# Install pyFFTW module

FFTW is the Fastest-Fourier Transform in the West library, which accelerates Augur by almost 400 % compared to Scipy's FFTPACK.  pyFFTW is a simple Python binding around FFTW.  

For Linux and Mac, first you should first install FFTW itself. **For Ubuntu**:

`apt-get install libfftw3-dev`

**For RHEL/CentOS/Fedora**:

`yum install fftw3-devel`

**For MacOSX**:

`brew install fftw`

Then, open a terminal window and install pyFFTW into Anaconda using pip:

`pip install pyfftw`

Alternatively, it may be built from the Github source:

https://github.com/hgomersall/pyFFTW

**For Windows**, we recommend downloading the installer from Christoph Gohlke:

http://www.lfd.uci.edu/~gohlke/pythonlibs/#pyfftw

# Optional: 
### Install our `numexpr` for `float-32` CPU computing

The default `numexpr` package (included in almost every scientific Python distribution) can only use the `float-64` data type, which negates all its performance improvements versus `numpy` on `float-32` data.  We have made a new version which exchanges `float-64` for `float-32`.  Unfortunately adding support for both is difficult because the `numexpr` virtual machine is at its character limit for `ascii` and would need significant re-writes to use `unicode`, which is a pain in Python 2.7.

One can clone the repository from git:

https://github.com/robbmcleod/numexpr

Then from the `numexpr` directory, run

`python setup.py build`

`python setup.py install`

### Using Anaconda with EMAN2

EMAN2 comes with its own unique Python installation that tries to override the system python executable.  This can be bypassed with some simple changes to the `eman2.bashrc` file, to not use `EMAN2/extlib/bin/python` :

    export EMAN2DIR=/opt/EMAN2
    export PATH=${EMAN2DIR}/bin:$PATH
    export PYTHONPATH=${EMAN2DIR}/lib:${EMAN2DIR}/bin:${PYTHONPATH}
    alias sparx=sx.py

Anaconda will need an additional database package and GUI handles to be installed with the conda manager:

`conda install bsddb pyqt pyopengl`

With this, command-line EMAN2 apps should work normally, as will iPython. The Spyder IDE is in general not very compatible with EMAN2, unless you manage to get them both using the same copy of Qt. Sparx will work with Spyder, and some sub-imports can be done from EMAN2 (i.e. from eman2 import EMData).

### Install Anaconda Accelerate for GPU computing
_In progress_

NumbaPro is part of Anaconda Accelerate.  The license is free for academic use, and $500/year otherwise.

http://docs.continuum.io/accelerate/index

_[PROBLEM: NUMBRAPRO HAS ITS OWN NUMEXPR.]_


