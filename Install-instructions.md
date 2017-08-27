# Installing the alignment calculator program
By Anders A. Søndergaard

This document describes how to install the alignment calculator on
the Linux, Windows and Mac OS X operating systems.

***


## Linux

The following instructions have been tested on a freshly installed
Ubuntu 16.04.1 LTS

### Making sure Python and compilers are installed
In order to run the program, python3 with numpy, scipy, matplotlib and pyqt5 must be installed.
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

Since compilation of programs on Windows is an unwieldly task,
precompiled .dll files are supplied with the zip file. These are optimized to run
on CPUs with the AVX instruction set, and may therefore not work on older systems.


## OS X

This guide is written with limited access to a borrowed mac (thanks Adam Chatterley). Your mileage may vary!

### Installing prerequisite programs

The alignment calculator requires python3, numpy, scipy, matplotlib and
pyqt5. 
To install these on a Mac, just 
install Anaconda from http://continuum.io/downloads/#osx.
Make sure you select the Python 3 version.

It is also strongly recommended to install GSL and compile the U2d and propagation
libraries. To do so,
install gsl with the terminal command
```shell
conda install gsl-devel
```
You may also/in stead need
```shell
conda install gsl
```
Install the Fortran and C compilers gfortran and gcc from http://gcc.gnu.org/wiki/GFortranBinaries#MacOS

### Downloading and compiling the program

Download the alignment calculator program from
https://github.com/femtolab-aarhus/alignment_calculator


In the alignment calculator folder, from a terminal run the command
```shell
make CC=/usr/local/gfortran/bin/gcc libpropagation.dylib libU2d.dylib
```

You can then run the GUI.py program with:

```shell
./GUI.py
```

## Any system

A simple way to make the program work regardless of operating system
is to install Linux on a virtual machine, eg. with [VirtualBox](http://www.virtualbox.org). Then follow the Linux instructions.

***
