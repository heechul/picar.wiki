# Parts
Complete list: [excel file](https://docs.google.com/spreadsheets/d/1MQ87oQr9L5UGiyn7mGLbHQ4aPoBG_XnHZZKDkzNgQ8M/edit#gid=0)
* RC Car body, $74
* Raspberry Pi 3, $35
* Adafruit DC & Stepper Motor HAT for Raspberry Pi, $22
* HobbyWing QUICRUN 1060 Brushed ESC, $20
* Battery pack (for Pi3), $6
* Playstation 3 Eye (webcam), $5
* MPU-6050 3 axis gyro + accelerometer. $5

# Run

## Basic control (w/o ROS)

You can run the following simple test program to check whether both the steering (left/right) and throttle motors work.

    $ sudo ./servod
      --> launch Pi3's pwm driver (wiringPi) to control the throttle motor. 
    $ sudo ./picar-kbd.py
      --> manual control program. 

The basic usage of the 'picar-kbd.py' is as follows:

* 'j' : left by one step
* 'k' : right by one step
* 'a' : increase the throttle.
* 'z' : decrease the throttle (negative: backward)
* 's' : stop
* 'q' : quit
 
## Web-based control and video streaming (w/ ROS)

You can control and access the picar, including the real-time camera video stream. 

    $ roslaunch picar_base picar_base.launch

Open a web browser on your PC and access http://devboard-picar-wifi:8080

To open the video stream only, access http://devboard-picar-wifi:8080/?action=stream

# Todo/Ideas
* Use 3D printed platform to mount components.
* Use Intel Up board (x86), instead of PI3. (This could eliminate the need for the motor hat.)
* Use [Traxxas Rustler 1/10](https://www.amazon.com/dp/B06XKD9P4J/ref=psdc_166587011_t2_B01DU474EC). (This could eliminate the need to use HobbyWing ESC)

