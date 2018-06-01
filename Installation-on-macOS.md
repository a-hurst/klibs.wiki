KLibs has been tested as working with versions of macOS from 10.9 to 10.13, but it should work on versions as early as 10.6 provided that they have a working Homebrew installation.

## Dependencies

If you have the [Homebrew package manager](https://brew.sh) installed, you can install all the libraries required for KLibs to run by entering the following line at a Terminal prompt:

```
brew install sdl2 sdl2_ttf sdl2_mixer portaudio
```

As of June 2018, installing packages from the Python Package Index (PyPI) no longer works with the preinstalled Python that comes with any version of macOS, thus preventing KLibs installation. You can fix the issue by installing a fresh version of Python [from Python.org](https://www.python.org/downloads/release/python-2715/) or with Homebrew (recommended):

```
brew install python2  # installs a fresh version of Python 2.7
```

Alternatively, if you *really* want to use the default system Python for some reason, you will need to install pip 9.0.3 or newer with the following command:

```
curl https://bootstrap.pypa.io/get-pip.py | python
```

## Installation

Once the required libraries (and optionally a fresh Python) have been installed, you can then install KLibs using the **pip** package manager by running the following in a Terminal window:

```
pip install git+https://github.com/a-hurst/klibs.git
```