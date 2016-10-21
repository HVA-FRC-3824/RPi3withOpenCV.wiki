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
`/etc/x11/xsession` starts the desktop, but isn't neccessary

## Testing opencv on raspberry pi
1. connected to pi with ssh -X pi@raspberrypi
2. installed opencv with `sudo apt-get update`, followed by `sudo apt-get install libopencv-dev`
3. installed make `sudo apt-get install cmake`
4. Made an opencv directory and created [DisplayImage.cpp] and [CMakeLists.txt](https://github.com/HVA-FRC-3824/RPi3withOpenCV/blob/master/testOpenCVOnPi/CMakeLists.txt) files
5. Generated files with `cmake .` and compiled with `make`
6. Ran with `./DisplayImage`

## Cross Compiling opencv code
*(Referenced [opencv docs][opencv cross docs] for cross compiling)* 

1. Downloaded latest opencv code from [opencv master] branch (you could also get the pre-packaged version, but the cmake files are configured differently and will require slightly different steps)    

2. Be sure to have cmake installed (`brew install cmake`)    

3. Open opencv source code and navigate to `platforms/linux/`  
..(this folder has cmake configurations for various linux platforms)    

4. Make a new configuration for the raspberry pi (called mine `arm-rpi3.toolchain.cmake`) by copying an existing one  
..(I copied `arm-gnueabi.toolchain.cmake`. This could be different depending on which version of the opencv source you have, make sure get the right one)    

5. Edit the line that looks with `set(GNU_MACHINE "arm-something-linux-gnu" ...` replacing what is in the first quotes with the toolchain you want to use (in this case it would be `set(GNU_MACHINE "armv8-rpi3-linux-gnueabihf"`)  
..Save that file  

6. Make sure the toolchain files (bunch of files that start with "armv8-rpi3-linux-gnueabihf" in the `bin` folder ) are in your path.  
Most idiot proof way to do this is just copy all the files to your /usr/local/bin folder, but there are better ways (use google)  

6. Make a directory for cross compiling code and change working directory to it (cmake will load your current folder with files, so make sure you are in the right one  

7. Run cmake to setup the project: `cmake -DCMAKE_TOOLCHAIN_FILE=<path to the .cmake file created earlier> <path to opencv`  
..EX: `cmake -DCMAKE_TOOLCHAIN_FILE=../../opencv/platforms/linux/arm-rpi3.toolchain.cmake ../../opencv`  

8. Watch as cmake loads your current directory with files  

9. Set `OpenCV_DIR` to the path to your current directory (or just copy the path)

10. Build and run an opencv program like before (In a different folder), but tell cmake where you build opencv for the raspberry pi by setting the OpenCV_DIR cmake variable  
..EX: `cmake -DOpenCV_DIR=$OpenCV_DIR`  
..CMake with save this setting in `CMakeCache.txt`  

_TODO: Is there a better way to do this?_  
_TODO: Also do you need to build opencv?_  
_TODO: Need to test linking to pi_  

[opencv master]: https://github.com/opencv/opencv
[opencv cross docs]: http://docs.opencv.org/3.0-beta/doc/tutorials/introduction/crosscompilation/arm_crosscompile_with_cmake.html#arm-linux-cross-compile)
[DisplayImage.cpp]: https://github.com/HVA-FRC-3824/RPi3withOpenCV/blob/master/testOpenCVOnPi/DisplayImage.cpp
[CMakeLists.txt]: https://github.com/HVA-FRC-3824/RPi3withOpenCV/blob/master/testOpenCVOnPi/CMakeLists.txt

[xquartz]: https://xquartz.macosforge.org