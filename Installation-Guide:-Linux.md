# Step 1: Install Scientific Python Distribution

A scientific python distribution, with the `numpy`/`Scipy` stack, is required.  Here we provide some suggestions for Linux.  We test on Ubuntu 16.04 LTS, Redhat 7.0, and CentOS 6.5; other distributions may have their own quirks. Currently Python 2.7 and 3.4 are supported.

Linux distributions come packaged with a Python distribution. However, it may not be the easiest path to install the necessary scientific computing modules in the system python. Rather, we recommend the free Anaconda Python 2.7 distribution from Continuum.

https://www.continuum.io/downloads

#####  Setup PATH environment variable

On linux, in your `~/.profile` file, append the environment variable PATH to point to the Anaconda executables, typically

    export PATH = "~/anaconda3/bin:$PATH"

# Step 2: Install pyFFTW

`FFTW` is the Fastest-Fourier Transform in the West library, which accelerates `zorro` by almost 400 % compared to `Scipy`'s FFTpack.  `pyFFTW` is a simple Python binding around `FFTW` that `zorro` uses.  

Install FFTW itself. Ideally one would compile FFTW from source with all optimizations enabled. The difference between repo FFTWs and a fully optimized one can be up to 200 %.  A step-by-step guide is provided at: https://github.com/C-CINA/zorro/wiki/Benchmarking

To install from a repo:

**For Ubuntu**:

`apt-get install libfftw3-dev`

**For RHEL/CentOS/Fedora**:

`yum install fftw3-devel`

After installing `fftw` you can install `pyfftw` as follows:

`pip install pyfftw`

Alternatively, it may be built from the Github source:

https://github.com/hgomersall/pyFFTW

# Step 3: Install PySide

With Anaconda, PySide may be installed as 

`conda install pyside`

You may prefer to install PySide from source using pip (which will be slower), but can be a more recent version:

`pip install pyside`

See the PySide installation guide for more information: 

http://pyside.readthedocs.org/en/latest/building/linux.html

# Step 4: Install Zorro

Install `zorro` using the wheel appropriate to your OS. With your Python installation bin directory in your system path, start a terminal and type:

`pip install -I zorroautomator`

We may provide `conda` wheels in the future.

The PyPi repository for `zorro` may be found here:

https://pypi.python.org/pypi/zorroautomator/

# (Optional) Step 5: Using Anaconda with EMAN2

If you are a heavy user of `EMAN2` you may want to modify it to work with a more recent Python installation. `EMAN2` comes with its own unique Python installation that tries to override the system python executable.  This can be bypassed with some simple changes to the `eman2.bashrc` file, to not use `EMAN2/extlib/bin/python` :

    export EMAN2DIR=/opt/EMAN2
    export PATH=${EMAN2DIR}/bin:$PATH
    export PYTHONPATH=${EMAN2DIR}/lib:${EMAN2DIR}/bin:${PYTHONPATH}
    alias sparx=sx.py

Anaconda will need an additional database package and GUI handles which may be installed with the conda manager:

`conda install bsddb pyqt pyopengl`

With this, command-line `EMAN2` apps should work normally, as will `iPython`. The `spyder` IDE is in general not very compatible with `EMAN2`, unless you manage to get them both using the same copy of `Qt`. `Sparx` will work with `Spyder`, and some sub-imports can be done from `EMAN2` (i.e. `from eman2 import EMData`). `EMAN`2 and `Sparx` both make widespread use of global imports (such as `from eman2 import *`) which often cause namespace collisions. Often a better solution is to run `bash` scripts for `EMAN2` scripts that you use that call the `source eman2.bashrc` and then call the python script in question.  E.g. in a file called `e2projectmanager.bash`,

    #!/usr/bash -l
    source eman2.bashrc
    e2projectmanager.py