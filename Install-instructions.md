# Installation instructions
Anders A. Søndergaard

This document describes how to install the alignment calculator on
the Linux, Windows and Mac OS X operating systems.

***


## Linux

The following instructions have been tested on a freshly installed
Ubuntu 16.04.1 LTS

### Making sure python and compilers are installed
In order to run the program, Python3 with numpy, scipy, matplotlib and pyqt5 must be installed.
gcc, gfortran and the GNU Scientific Library are also highly recommended.
gcc comes pre-installed on Ubuntu Linux.

Before installing, run the command
```shell
sudo apt-get update && sudo apt-get dist-upgrade
```
to ensure that the newest package definitions are used.
Then install the prerequisite packages with
```shell
sudo apt-get install git python3-matplotlib python3-numpy python3-scipy python3-pyqt5 gfortran libgsl-dev
```
The git program is recommended for downloading the alignment calculator.

### Downloading and compiling the calculator program
When you are ready to download and compile the alignment calculator program, run the command
```shell
git clone https://github.com/femtolab-aarhus/alignment_calculator.git
```
This will create the folder ``alignment_calculator`` in the
current working directory. Change to that directory (``cd alignment_calculator``) and run ``make``.
This will compile the program. Note that the calculator will work albeit with limited functionality and speed
if you do not compile the program.

### Running the calculator program

The graphical interface of the calculator program is opened by executing the ``./GUI.py`` script.


## Windows

The following has been tested to work on a Windows 7 installation.

### Installing Winpython
Download Winpython https://winpython.github.io version 3.5.2.3 Qt5.
Note that the executable file name must contain Qt5.
Run the installation program. It will take some time to unpack.

Follow the installation wizard. Note where the files are installed.
Installing to the ``Downloads'' folder works fine.

After the installation program has finished,
go to where the program files were installed.
Run the `WinPython Control Panel` program.
In the control panel, click the "Advanced" tab and choose "Register distribution" and click "Yes".
This will let Windows know what to do when the user opens a .py file. When the distribution
has been registered, .py files will work essentially as if they were .exe files.


### Downloading and running the program
Download the program from
https://github.com/Femtolab-aarhus/alignment_calculator/archive/master.zip
and unpack the zip file.
Locate and run the GUI.py program.

Since compilation of programs on windows is disproportionately complicated,
precompiled .dll files are supplied with the zip file. These are optimized to run
on CPUs with the AVX instruction set, and may not work on older systems.


## OS X

Probably the easiest way is to run Ubuntu Linux under a virtual machine from your Mac.

Otherwise, try following the instructions here to install the required python environment:
http://www.lowindata.com/2013/installing-scientific-python-on-mac-os-x/

You will also need a working version of both gcc and gfortran (llvm/clang is a fine alternative),
and GNU make. Once these are installed, you can follow the Linux instructions above to get the program working.


***
