# Welcome to the RPi3withOpenCV wiki!

The purpose of this project is to port the current RoHAWKtics image processing system from Java/GRIP to C/C++ using openCV.  The advantage of using GRIP is the simplicity of designing the image processing pipeline and being able to experiment and adjust in real time.  The disadvantage is the complexity of installation and performance issues.  There are three reasons to move away from Java/GRIP.

1. No need for a Java VM which has exhibited memory issues
2. GRIP does not support direct input of a web cam on RPi3
  * With GRIP, the web cam was captured using the 'streamer' app, the stream compressed and output as a video stream.  GRIP then reads the video stream, decompress and provide the frame to the image processing pipeline.  This approach introduces significant delays in the system.
  * With the openCV C/C++ implementation, the web cam can be captured directly and frames provided immediately to the image processing pipeline.  No compression/decompression is required.  This saves memory and reduces delays.
3. GRIP provides no way to save images or overlay information on the image or output video stream.
  * With the openCV C/C++ implementation, targeting images can be captured and images or the output video stream can be overlayed with important information

## Tasks

While completing these steps, document, on the [[Results|Results]] page, the completion of each step, the process and the outcome.  If there are any errors, update this page with the corrections.

- [x] 1. Install RPi OS with OpenCV
  * http://www.pyimagesearch.com/2016/04/18/install-guide-raspberry-pi-3-raspbian-jessie-opencv-3/
  * TEST: run one of the included OpenCV examples
- [x] 2. Set up your computer for cross compiling
  * http://raspberrypi.stackexchange.com/questions/1/how-do-i-build-a-gcc-4-7-toolchain-for-cross-compiling
  * https://launchpad.net/gcc-arm-embedded
  * http://crosstool-ng.org
  * compile and debug on your computer
  * deploy to the RPi
  * TEST: write a 'Hello World' app, deploy to RPi and debug
  * GIT: check the app into the 'master' branch
-[ ] 3. Write an OpenCV 'Hello World' app, deploy to RPi and debug
  * GIT: create an 'openCV_HW' branch
  * This should use OpenCV to create a window and display 'Hello World' in the window
  * TEST: does the windows appear and does it correctly display 'Hello World'
  * GIT: check the app into the 'openCV_HW' branch
  * GIT: merge the 'openCV_HW' branch into 'master'
  * GIT: delete the 'openCV_HW' branch
- [ ] 3. Using OpenCV, write an app that captures the webcam steam and displays it in a window on the RPi display
  * GIT: create a 'webcam' branch
  * TEST: view the window and ensure that it is displaying what the webcam is seeing
  * GIT: check the code into the 'webcam' branch
  * GIT: merge the 'webcam' branch into 'master'
- [ ] 4. Modify the app to capture frames and write the frames to the same window on the RPi display
  * GIT: do development in the 'webcam' branch
  * TEST: view the window and ensure that it is displaying what the webcam is seeing
  * GIT: check the code into the 'webcam' branch
  * GIT: merge the 'webcam' branch into 'master'
  * GIT: delete the 'webcam' branch
- [ ] 5. Modify the app to write every 10th frame to the file system in addition to displaying it on the RPi display
  * GIT: create a 'webcam_archive' branch
  * TEST: verify the images are being written to disk on the RPi
  * GIT: check the code into the 'webcam_archive' branch
  * GIT: do NOT delete the 'webcam_archive' branch
- [ ] 6. Convert the grip image processing pipeline to OpenCV
  * GIT: switch to the 'master' branch
  * GIT: create 'image_processing' branch
  * the input to the pipeline should be frames from the webcam
  * the output should be a window on the RPi display
  * this should highlight the target somehow (bounding box, highlight color, etc)
  * the coordinates of the target data should be overlayed on the image
  * TEST: verify that the targets are being identified and the data is being overlayed on the image
  * GIT: check the code into the 'image_processing' branch
  * GIT: merge the 'image_processing' into master
  * GIT: do NOT delete the 'image_processing' branch
- [ ] 7. Install the NetworkTables project on the RPi and build the NetworkTables library
  * TEST: verify that the library is built
- [ ] 8. Add the NetworkTables to the program and write the target data to the NetworkTables
  * GIT: create a 'network_tables' branch
  * ensure that the NetworkTable names and formats are the same as what is in the GRIP pipeline
  * TEST: verify that the NetworkTables contain the correct data
  * GIT: check the code into 'network_tables'
  * GIT: merge the 'network_tables' into 'master'
- [ ] 9. Add a sequence number, time, or unique ID to each frame
  * GIT: work in the 'network_tables' branch
  * TEST: verify that the data in the NetworkTables includes the frame identifier
  * GIT: check the code into the 'network_tables'
  * GIT: merge the 'network_tables' into 'master'
- [ ] 10. Add the ability to READ from the NetworkTables an indicator that a frame with the specified identifier should be stored
  * GIT: work in the 'network_tables' branch
  * e.g. if the entry is -1 do nothing, if the entry is positive, write that frame to a file
  * this allows the RoboRIO to tell the RPi to save a specific frame (e.g. the frame used to 'fire')
  * TEST: Use the RoboRIO to write the trigger data to the NetworkTables and ensure that the specified frame is stored to the RPi file system
  * GIT: check the code into the 'network_tables'
  * GIT: merge the 'network_tables' into the 'master'