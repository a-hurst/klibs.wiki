# KLibs on Windows

As of version 0.7.1, KLibs finally runs on Windows! However, because Windows lacks a package manager that lets you easily install things like SDL2 and Git, the setup process is a little more involved. 

Also, please note that Windows support is currently experimental, and that there might be some bugs or quirks that I have yet to fix. If you encounter any, please report them on the project's [Issues page](https://github.com/a-hurst/klibs/issues).

## Installation

Only Python 2.7 is currently supported on Windows systems. This is because one of KLibs' dependencies (the aggdraw module) currently requires a working C++ compiler in order to install, and this is a significantly more involved process for Python 3.6 than it is for 2.7.

However, if you *do* manage to get a working compiler installed for Python 3.6 for Windows (and install Git and SDL2 as per the instructions below), it *should* work without issue.

### Dependencies

- Install [Python 2.7 for Windows](https://www.python.org/downloads/release/python-2715/) (download the 'x86-64' version if you're not sure which one to get). Make sure to select "Add python.exe to path" during installation as shown in [this guide](https://www.howtogeek.com/197947/how-to-install-python-on-windows/).

- Install the [Microsoft Visual C++ Compiler for Python 2.7](https://www.microsoft.com/en-ca/download/details.aspx?id=44266) (required for building the aggdraw dependency).

- Install the latest version of [Git for Windows](https://git-scm.com/downloads).

- Download the [SDL2](https://www.libsdl.org/download-2.0.php), [SDL2\_ttf](https://www.libsdl.org/projects/SDL_ttf/), and [SDL2\_Mixer](https://www.libsdl.org/projects/SDL_mixer/) runtime libraries matching the architecture of your Python install (64-bit if you installed the x86-64 version of Python, 32-bit if you installed the x86 version), and copy all the `.dll` files within each into your computer's `C:\Windows\` folder. You will need administrator privileges to do this.

### Installing KLibs

- Open the program 'Git Bash' from the Start menu. It should have been installed along with Git for Windows. 

- Run the command `pip install git+https://github.com/a-hurst/klibs.git` in the terminal window that appears. If the C++ compiler from above was installed correctly, this command should install KLibs to your system without errors.
	- If you recieve an error saying that the command "pip" could not be found, it means that 'Add python.exe to path' was not selected during Python installation. If this is the case, you should re-run the Python installer with that option selected.

- Try running `klibs --help` from the command line to test out your new KLibs install. If you see a help screen and no errors, everything should be working as intended!

### Notes

It is highly recommended that you run KLibs using the 'Git Bash' program installed along with Git for Windows. Unlike the default Windows command prompt (`cmd.exe`), Git Bash properly supports the colour output used extensively by the KLibs command-line interface, and includes many additional features (e.g. tab completion of filenames) that are missing from the default Windows shell. KLibs can still be run with `cmd.exe` and other terminal emulators for Windows, but some text might not be rendered to the terminal properly.