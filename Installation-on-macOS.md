KLibs has been tested as working with versions of macOS from 10.9 to 10.14, but it should work on versions as early as 10.6 provided all the dependencies are installed.

## Dependencies

To install and run properly, KLibs requires a functioning install of Git. If you do not already have a version installed on your Mac (run `git --version` in a Terminal window to check), you can install it by downloading and running the official [Git installer](https://sourceforge.net/projects/git-osx-installer/files/).

You will also need a working version of Python 2.7 or 3.4+. Although recent versions of macOS come pre-installed with an older copy of Python 2.7, we highly recommend installing a fresh version [from Python.org](https://www.python.org/downloads/release/python-2715/) or with the [Homebrew package manager](https://brew.sh) (recommended):

```
brew install python@2  # installs a fresh version of Python 2.7
brew install python    # installs a fresh version of Python 3.7
```

If you *really* want to use the default system Python for some reason, you will need to install pip 9.0.3 or newer with the following command (otherwise, KLibs and its dependencies will not be able to be installed):

```
curl https://bootstrap.pypa.io/get-pip.py | python
```

## Installation

Once the required libraries (and optionally a fresh Python) have been installed, you can then install KLibs using the **pip** package manager by running the following in a Terminal window:

```
pip install -U git+https://github.com/a-hurst/klibs.git@testing
```

then, to install the required SDL2 binaries into your Python environment, install pysdl2-dll using the following lines

```
pip install -U git+https://github.com/a-hurst/py-sdl2.git@sdl2dll
pip install -U git+https://github.com/a-hurst/pysdl2-dll.git@master
```

If you are installing KLibs with Python 3, you will need to replace "pip" with "pip3" in the above commands.