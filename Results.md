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

