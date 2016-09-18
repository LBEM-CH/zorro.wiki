**A word of warning, installation on MacOSX is significantly more challenging due to the lack of an official package manager an unavailability of pre-compiled Python wheels for packages.  I.e. you will have to do a fair amount of compiling yourself.  We recommend trying Linux or Windows first.**

# Step 1: Install Scientific Python Distribution

A scientific python distribution, with the `numpy`/`Scipy` stack, is required.  Here we provide some suggestions for MacOSX. Currently Python 2.7 is supported for MacOSX. MacOSX comes packaged with a Python distribution, but it is not be the easiest path to install the necessary scientific computing modules. Rather, we recommend the free Anaconda Python 2.7 distribution from Continuum.

https://www.continuum.io/downloads

#####  Setup PATH environment variable

On MacOSX verify that, in your `~/.profile` file, the environment variable `PATH` has been appended to point to the Anaconda executable, typically:

    export PATH = "~/anaconda3/bin:$PATH"

This ensures that you will be able to call commands from the terminal.


# Step 2: Install pyFFTW

`FFTW` is the Fastest-Fourier Transform in the West library, which accelerates `zorro` by almost 400 % compared to `Scipy`'s FFTpack.  `pyFFTW` is a simple Python binding around `FFTW` that `zorro` uses.  

Install FFTW itself. Ideally one would compile FFTW from source with all optimizations enabled. The difference between repo FFTWs and a fully optimized one can be up to 200 %.  A step-by-step guide is provided at: https://github.com/C-CINA/zorro/wiki/Benchmarking

`fftw` can be installed by the unofficial package manager `brew` as follows:

`brew install fftw`

If you don't have `brew` installed on MacOSX, the homepage with installation instructions is here:

http://brew.sh/

After installing `fftw` you can install `pyfftw` as follows:

`pip install pyfftw`

If not everything goes well then you the most common problem is that the C-header file `fftw3.h`.  You may also have trouble with `clang` if it is not matched well to that used in the `brew fftw` repo.  A solution is to locate the `fftw3.h` file and add an environment variable `CPATH=/<path_to_fftw3.h>' to the terminal.


# Step 3: Install PySide

With Anaconda, the package version of PySide is too old.  The first step is to install the `Qt` GUI library, which can also be done from `brew`.  

`brew install qt`

And then you can install `PySide` from source.  

`pip install pyside`

See the notes on PyPI for more information: 

https://pypi.python.org/pypi/PySide/1.2.4

# Step 4: Install Zorro

Install `zorro` using the wheel appropriate to your OS.  At present we do not have access to virtual machines for MacOSX for building so we are not able to provide pre-built binaries.  With your Python installation bin directory in your system path, start a terminal and type:

`pip install -I zorroautomator`

We may provide `conda` wheels in the future.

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

With this, command-line `EMAN2` apps should work normally, as will `iPython`. The `spyder` IDE is in general not very compatible with `EMAN2`, unless you manage to get them both using the same copy of `Qt`. `Sparx` will work with `Spyder`, and some sub-imports can be done from `EMAN2` (i.e. `from eman2 import EMData`). `EMAN`2 and `Sparx` both make widespread use of global imports (such as `from eman2 import *`) which often cause namespace collisions. Often a better solution is to run `bash` scripts for `EMAN2` scripts that you use that call the `source eman2.bashrc` and then call the python script in question.  