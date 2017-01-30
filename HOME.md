# RaspberryPI OpenCV Project

## TASKS

* [x] **Get code running on the RaspberryPI**
* [ ] Add a realtime timestamp to the frame information so we can correlate the files to actual matches
* [ ] Configuration file - read by the RPI (semi-permanent)
* [ ] TCP connection from RoboRio TO RPI (for dynamic update)
    * RoboRIO gets IP address from UDP packet
    * RoboRIO creates a TCP connection to the RPi
    * RoboRIO sends commands
* [ ] Define a set of commands
    * re-read config file
    * setValue (String, value)
    * save current values (RPi will write current values to config file)
    * save-frames (frame number, pre_count, post_count)
* [ ] Create a circular buffer of frames
    * this will allow us to save a group of frames to disk
    * use the frame number and a frame timestamp