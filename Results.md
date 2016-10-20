** THE FOLLOWING HAS ONLY BEEN TESTED ON macOS **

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
_NOTE: `ssh -X pi@raspberrypi` starts a remote x11 session on a system with x11 installed
This should allow you to see opencv windows
`/etc/x11/xsession` starts the desktop, but isn't neccessary

## Testing opencv on raspberry pi
1. connected to pi with ssh -X pi@raspberrypi
2. installed opencv with `sudo apt-get update`, followed by `sudo apt-get install libopencv-dev`
3. installed make `sudo apt-get install cmake`
4. Made an opencv directory and created [DisplayImage.cpp](https://github.com/HVA-FRC-3824/RPi3withOpenCV/blob/master/testOpenCVOnPi/DisplayImage.cpp) and [CMakeLists.txt](https://github.com/HVA-FRC-3824/RPi3withOpenCV/blob/master/testOpenCVOnPi/CMakeLists.txt) files
5. Generated files with `cmake .` and compiled with `make`
6. Ran with `./DisplayImage`