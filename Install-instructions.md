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
Download Winpython https://winpython.github.io version 3.5.2.3 Qt5
(important Qt5 is in the executable name).
Run the installation program. It will take some time to unpack.

Use the installation wizard. Note where the installation files
end up. Installing to the ``Downloads'' folder
works fine.

After the installation program has finished,
go to where the program files were installed.
Run the `WinPython Control Panel` program.

### Downloading and running the program
Download the program from
https://github.com/Femtolab-aarhus/alignment_calculator/archive/master.zip
and unpack the zip file.
Locate and run the GUI.py program.

Since compilation of programs on windows is disproportionately complicated
precompiled .dll files are supplied with the zip file. These, however, are optimized to run
on CPUs with the AVX instruction set, and may not work on older systems.


## OS X

TODO

***
