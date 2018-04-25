# Introduction
Some cats are born with a lot of energy. And keeping them occupied requires either constant attention or letting them roam free. The latter presents all sorts of health hazards, cars and dogs being the primary concerns. Cats frequently enjoy chasing small feather toys and I found that by attaching a feathers on fishing line to an RC car I could keep my cat entertained. This still required my attention so I came up with the idea of creating an autopilot for my rc car that would allow me to let it run free and entertain my cat while I did other things. The original plan was to use optical flow to perform object avoidance and to stay clear of the walls but I found that was 

# Hardware implementation
I used the donkeycar template : http://docs.donkeycar.com/ 
* Spitfire RC car
* 16 Channel PWM Servo drive shield
* Raspberry Pi 3
* Raspberry Pi Camera
* Sandisk Extreme 32 GB
* Anker Astro E1 battery
* Breadboard jumper wires

I found that the  Rasberry Pi was too slow for my needs so I replaced the raspberry pi and accompanying camera with an odroid xu4 and a logitech webcam. In order to get the Odroid-xu4 working I needed the following pieces of hardware:
* EP-AC1607 wifi module
* eMMC adapter
* 64 GB eMMC module
The eMMC 64GB module is where the OS for the odroid is installed. This is better than using an SD card because it doesn’t have the same vulnerabilities to a power outage that an SD card has. The adapter is required to flash the OS img onto the eMMC module allowing the use of an SD card reader. 

## Operating System Set Up
The first OS I used was the standard ubuntu image offered by the Odroid manufacturers. Unfortunately that image didn’t come with the the kernel headers so installing a kernel driver was impossible. The EP-AC1607 required the rtl8812 driver to function, and while the robocar would not require wireless once it was fully functional it would be required during the design and debugging phases. I tried multiple ubuntu images from the manufacturers but none of those worked so instead I tried the Armbian ubuntu based image. This image came with the rtl8812 driver preinstalled so the adapter configuration was fairly straightforward. Simply type sudo armbian-config into the command line and follow the prompts for networking.

# Controller Design
## Controller Interface
Before Implementing any sort of autopilot a manual control system needed to be built to replace the radio remote controller. This will create an interface for the autopilot system as well as ensure that a kill switch is available in the event that anything goes wrong. 

For the controller to function the PCA9685 driver needs to be installed to create an interface from python to the servo shield.

There are three different sections to the controller interface: getPulse, setAngle, and set Throttle. Steering and Throttle both are controlled by pulse width modulation. Calibrating the car is the necessary first step.
## Calibration
In python import PCA9685 from Adafruit_PCA9685. The steering channel is 0 while the throttle channel is 1. Using the set_pwm method to set pulses I callibrated my car to find the minimum and maximum pulses for steering as well as the minimum and maximum throttle pwm.

For steering starting at 360 for neutral I found the minimum pulse on my system was 250 and the maximum pulse was 470.

For throttle starting at 350 for neutral I decreased the pwm to find the maximum forward throttle at 290. In order to callibrate reverse a ‘negative pulse’ should be sent followed by a ‘zero’ and a negative pulse again. A negative pulse is any pulse greater than 350. After the system is put in reverse By testing the system with increasing PWMs I found the maximum reverse throttle is 460 on the spitfire.
## Get Pulse
Using the donkey car software as a reference I pulled out the map_range function from https://github.com/wroscoe/donkey/blob/master/donkeycar/utils.py

This function takes in a minimum pulse, maximum pulse and a minimum and maximum value. 
## Set Steering Angle
The steering angle is defined as -1 to 1. The angle then calls getPulse to send the right PWM to the servo shield for the steering. This method is then called by three separate categories: lean, mid, and sharp turns for both left and right steering.
## Set Throttle
Throttle is defined with a max forward motion at -1 and a max backward motion at 1. Because forward and backward motion are divided into two different systems on the ESC if the throttle is set to a forward value between 0 and -1 then calling get pulse uses the minimum pulse and the zero pulse. If the the throttle value is between 1 and 0 however the minimum pulse is the zero pulse and the maximum pulse is the maximum pulse found during calibration for backwards movement.
# Optical Flow object avoidance
There were several different objectives that needed to be met for the autopilot to be left unattended. First it needed to be able to avoid all walls, and second it needed to be able to avoid objects on the ground, primarily furniture but also possibly people. 
## Object avoidance
Using dense optical flow on two 200 by 200 pixel squares set adjacent horizontally near the center of the camera image. Both left and right squares each have 40 feature points set at equidistant spaces within the squares.
![](https://github.com/erconui/robocar/blob/master/object-sensor.png)
The optical flow is calculated and averaged across all feature points giving an average left and right optical flow value. This system run by optical_avoider.py was very adept at avoiding objects on the floor but completely failed when confronted by walls, either when running parallel to the wall or charging it head on.  Because of this the need for handling some optical flow specifically for walls was required.

## Wall Tracking
In order to deal with halls and barriers three more optical flow boxes needed to be made in the sensor. In order to prevent collisions a block 300 by 100 pixels at the bottom center of the camera image with dense optical flow is used to prevent collisions. In many cases this worked very well however when confronted with a wall devoid of features this completely failed to register the wall even after a collision had occurred.

Corridor following is accomplished by dense optical flow on two boxes 100 by 200 pixels on the edges of the camera image two thirds of the way down.
![](https://github.com/erconui/robocar/blob/master/wallTracker.png)
This had decent effectiveness in a conference room when treating the chairs as the sides of a corridor but when dealing with uniform walls the optical flow became exceedingly noisy. Sometimes the noise made the robot believe the wall was open space causing it to veer into the wall even when there were no obstacles ahead. Despite changing the shape and position of the optical flow boxes the results remained consistent. Because of this a new control strategy needed to be decided on
https://drive.google.com/file/d/120jvHvuzgZ4VhBDKWscwqIYlHEqfiwAV/view?usp=sharing

# Hue Controller
Instead of using optical flow to determine where walls or or objects on the floor were located using the hue and brightness of the ground made a reliable alternative. Since the floor in the areas the robot was going to deal with had consistent coloring that were not matched by either walls or common furniture or household objects using hue to determine the path forward. To make the hue path finding work the camera image was divided into a 10 by 10 grid with a value equal to the average hue and brightness of the square. The squares have boolean values based on if the hue was within the error threshold for the floor’s hue and above a brightness threshold. If over seventy percent of the grid is false then the car reverses with the steering angle designed to reorient the car parallel to the blocked area so it can go around. Otherwise the car moves forward and steers around potential obstacles if one side of the image or the other drops below 70% open. This resulted in excellent results although occasionally the RC car would find itself stuck for a period when faced with a corner. However frequently the RC car would manage to find a path out of the corner given enough time.
https://drive.google.com/file/d/1cR_Mg18paWwBg_H_ZBY3EcniSS5oMa0I/view?usp=sharing