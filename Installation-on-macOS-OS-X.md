KLibs has been tested as working with versions of macOS/OS X from 10.9 to 10.13, but it should work on versions as early as 10.6 provided that they have a working Homebrew installation.

## Dependencies

If you have the [Homebrew package manager](https://brew.sh) installed, you can install all the libraries required for KLibs to run by entering the following line at a Terminal prompt:

```
brew install sdl2 sdl2_ttf sdl2_mixer portaudio
```

In addition, it is highly recommended (but not required) that you use a Python installation other than the default one macOS comes with. You can also easily do this with Homebrew:

```
brew install python2  # installs a fresh version of Python 2.7
```

## Installation

Once the required libraries (and optionally a fresh Python) have been installed, you can then install KLibs using the **pip** package manager by running the following in a terminal:

```
pip install git+https://github.com/a-hurst/klibs.git
```

Note that if you're using macOS system-default Python, you'll have to add `sudo -H ` to the beginning of the command in order for it to install.