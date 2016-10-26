#** THE FOLLOWING HAS ONLY BEEN TESTED ON macOS **
## Cross Compiling c code

1. This website is for the manual building of your own tool chain; a PREBUILT TOOLCHAIN can be found here: http://www.jaredwolff.com/toolchains/ IT IS NOT NECESSARY TO BUILD YOUR OWN TOOLCHAIN

2. Used the following website for testing of the raspberrypi cross compiling toolchain: http://www.jaredwolff.com/blog/cross-compiling-on-mac-osx-for-raspberry-pi/

3. Built and ran a `Hello World` c program
Compiled from the command line with
`/Volumes/xtools/armv8-rpi3-linux-gnueabihf/bin/armv8-rpi3-linux-gnueabihf-cpp -o test test.c`

Copied to the raspberry pi with
`rsync -rtzh --delete test pi@raspberrypi:/home/pi`
_NOTE: rsync installed with homebrew_

Ran with
`ssh pi@raspberrypi '/home/pi/test'`
_NOTE: `ssh -X pi@raspberrypi` starts a remote xserver session on a system with [xquartz] installed
This should allow you to see opencv windows
`/etc/X11/Xsession` starts the desktop, but isn't neccessary

## Testing opencv on raspberry pi
1. connected to pi with ssh -X pi@raspberrypi
2. installed opencv with `sudo apt-get update`, followed by `sudo apt-get install libopencv-dev`
3. installed make `sudo apt-get install cmake`
4. Made an opencv directory and created [DisplayImage.cpp] and [CMakeLists.txt](https://github.com/HVA-FRC-3824/RPi3withOpenCV/blob/master/testOpenCVOnPi/CMakeLists.txt) files
5. Generated files with `cmake .` and compiled with `make`
6. Ran with `./DisplayImage`

## Cross Compiling opencv code
*(currently doesn't work on macOS)*
*(Referenced [opencv docs][opencv cross docs] for cross compiling)* 

1. Downloaded latest opencv code (`git checkout -b "v3.1.0" https://github.com/opencv/opencv`
..* Be sure to have cmake installed (`brew install cmake`, etc.)    

2. Export environment variables `CC`, `CXX`, and `OpenCV_DIR` to tell cmake where the compiler and and opencv files are  
..*EX: `export CC=/Volumes/xtools/armv8-rpi3-linux-gnueabihf/bin/armv8-rpi3-linux-gnueabihf-gcc`  
..*`export CXX=/Volumes/xtools/armv8-rpi3-linux-gnueabihf/bin/armv8-rpi3-linux-gnueabihf-g++`  
..*`export OpenCV_DIR=$(pwd)`

4. Export environment variables `CC`, `CXX`, and `OpenCV_DIR` to tell cmake where the compiler and and opencv files are  
..*EX: `export CC=/Volumes/xtools/armv8-rpi3-linux-gnueabihf/bin/armv8-rpi3-linux-gnueabihf-gcc`  
..*`export CXX=/Volumes/xtools/armv8-rpi3-linux-gnueabihf/bin/armv8-rpi3-linux-gnueabihf-g++`  
..*`export OpenCV_DIR=$(pwd)`  

5. Make a directory for cross compiling opencv code.  
..* cmake will load your current folder with files, so make sure you change your working directory to it

6. Run cmake to setup the opencv project: `cmake <path to opencv>`  
..EX: `cmake ../../opencv`

7. Watch as cmake loads your current directory with files  
..* When it's done, build opencv with the `make` command (this will take a while)
..* NOTE: I can't get opencv to build on my computer.. we might just try copying the .dylib files from the pi

8. Build and run an opencv program like before (In a different folder).  
cmake will use the CC, CXX, and OpenCV_DIR variables to configure the project and will attempt to use .dylib files from `$OpenCV_DIR/bin/` folder.

## Cross Compiling using opencv shared libraries
1. make `include` dir with all need opencv header files

2. make `rpi-lib` dir with all shared objects and their dependencies

3. make CMakeLists.txt file using example from this repository

4. running `cmake .` will cause cmake to find all files in the include and lib directories

5. running `make` will compile the project and attempt to link it against shared libraries  
..**NOTE: make will expect a `libc.so.6` to be in `/lib/arm-linux-gnueabihf/`**

[opencv master]: https://github.com/opencv/opencv
[opencv cross docs]: http://docs.opencv.org/3.0-beta/doc/tutorials/introduction/crosscompilation/arm_crosscompile_with_cmake.html#arm-linux-cross-compile)
[DisplayImage.cpp]: https://github.com/HVA-FRC-3824/RPi3withOpenCV/blob/master/testOpenCVOnPi/DisplayImage.cpp
[CMakeLists.txt]: https://github.com/HVA-FRC-3824/RPi3withOpenCV/blob/master/testOpenCVOnPi/CMakeLists.txt

[xquartz]: https://xquartz.macosforge.org