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

# [Optional] Build Zorro from source on Windows

On Windows for Python 2.7 we use the Windows SDK 7.0 and for Python 3.4 SDK 7.1.  You also need the .NET Framework 3.5 SP1 installed for Python 2.7.

First open a command prompt (the link in the start menu for the SDK is the best choice):

    cmd /e:on /v:on /k

Then activate the SDK for Python 2.7:

    set distutils_use_sdk=1
    set mssdk=1
    "c:\program files\microsoft sdks\windows\v7.0\setup\windowssdkver.exe" -q -version:v7.0
    "c:\program files\microsoft sdks\windows\v7.0\bin\setenv.cmd" /x64 /release

and optionally if you use conda to change your Python environment

    activate py27

If you want to use Python 3.4, you also need the .NET Framework 4.0 installed:

    set distutils_use_sdk=1
    set mssdk=1
    "c:\program files\microsoft sdks\windows\v7.0\setup\windowssdkver.exe" -q -version:v7.1
    "c:\program files\microsoft sdks\windows\v7.0\bin\setenv.cmd" /x64 /release

and optionally if you use conda to change your Python environment

    activate py34

Replace /x64 by /x86 to build for 32-bit python instead of 64-bit python. Ignore the "Missing compiler_cxx fix for MSVCCompiler" error message.

The Scikit-learn wiki page is a valuable resource for compiling on Windows: http://scikit-learn.org/stable/developers/advanced_installation.html#windows

