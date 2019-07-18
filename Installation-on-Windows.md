As of version 0.7.1, KLibs finally runs on Windows! However, because Windows lacks a package manager that lets you easily install things like SDL2 and Git, the setup process is a little more involved. 

Also, please note that Windows support is currently experimental, and that there might be some bugs or quirks that I have yet to fix. If you encounter any, please report them on the project's [Issues page](https://github.com/a-hurst/klibs/issues).

## Installation

Both Python 2.7 and Python 3.4+ (32-bit and 64-bit) are supported on Windows systems. If you are trying to replicate an existing KLibs experiment and don't know which version to choose, check its README file to see which version of Python it was written for. If a project supports both, Python 3 is preferable.


### Dependencies

- Install either [Python 2.7](https://www.python.org/downloads/release/python-2715/) or [Python 3.7](https://www.python.org/downloads/release/python-371/) for Windows (download the 'x86-64' executable version if you're not sure which one to get). Make sure to select "Add python.exe to path" during installation as shown in [this guide](https://www.howtogeek.com/197947/how-to-install-python-on-windows/).

- Install the latest version of [Git for Windows](https://git-scm.com/downloads).


### Installing KLibs

- Open the program 'Git Bash' from the Start menu. It should have been installed along with Git for Windows. 

- Run the command `pip install git+https://github.com/a-hurst/klibs.git` in the terminal window that appears. If the C++ compiler from above was installed correctly, this command should install KLibs to your system without errors.
	- If you recieve an error saying that the command "pip" could not be found, it means that 'Add python.exe to path' was not selected during Python installation. If this is the case, you should re-run the Python installer with that option selected.

- Run the following additional commands to install the SDL2 libraries required to run KLibs (Note: these will be installed directly within your Python environment and will not affect other installs of SDL or SDL2 on your system):

        pip install -U git+https://github.com/a-hurst/py-sdl2.git@sdl2dll
        pip install -U git+https://github.com/a-hurst/pysdl2-dll.git@master

- Try running `klibs --help` from the command line to test out your new KLibs install. If you see a help screen and no errors, everything should be working as intended!

### Notes

It is highly recommended that you run KLibs using the 'Git Bash' program installed along with Git for Windows. Unlike the default Windows command prompt (`cmd.exe`), Git Bash properly supports the colour output used extensively by the KLibs command-line interface, and includes many additional features (e.g. tab completion of filenames) that are missing from the default Windows shell. KLibs can still be run with `cmd.exe` and other terminal emulators for Windows, but some text might not be rendered to the terminal properly.

If installing SDL2 as described above did no not work, you will need to install SDL2 on your system manually. To do this, download the [SDL2](https://www.libsdl.org/download-2.0.php), [SDL2\_ttf](https://www.libsdl.org/projects/SDL_ttf/), and [SDL2\_Mixer](https://www.libsdl.org/projects/SDL_mixer/) runtime libraries matching the architecture of your Python install (64-bit if you installed the x86-64 version of Python, 32-bit if you installed the x86 version), and copy all the `.dll` files within each into your computer's `C:\Windows\` folder. You will need administrator privileges to do this.