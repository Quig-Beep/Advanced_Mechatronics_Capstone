# Advanced_Mechatronics_Capstone
Introduction
-
Our Fall 2026 semester project was the design, fabrication, and testing of a 3DOF balancing cube. It was inspired by ETH Zurich's Cubli (https://www.youtube.com/watch?v=n_6p-1J551Y). Our cube was designed to be able to balance on either its edge or corner one placed there and activated via a button press. Switching between edge and corner modes was also done via a button press. 

All of our code is accessible through the ME5305FinalProject.zip file. Code was flashed to our STM32G483RET6 MCU via ST-link and the STM32CubeIDE 2.2.0. 

What worked in our project:
-
1. MCU power up​ and code flashing via ST-Link
   - Our power regulation hardware worked properly and facilitated the safe booting of our hardware. The MCU was able to
   communicate with our computer with zero issues.
2. UART communication with MCU via ST-LINK, Bluetooth, and USB connections
   - We had multiple UART connection ports for both redundancy and ease of use. When we were testing, having a wireless connection method allowed for less outside disturbance than a wired one. The ST link was convenient to use when flashing and talking rapidly, as well as for initial UART tests. USB existed purely for redundancy in case the ST link and bluetooth connections failed. Our code includes a neat feature where whenever you communicate to the board, it saves the peripheral location to then send only to that peripheral. For example: if you send a message through the ST link, messages will only be sent through the ST link. However, if you send a message through bluetooth then every message moving forward will be through bluetooth. The code stores the last contacted peripheral in deep memory; if we reflash the code without disconnecting power then the MCU will continue broadcasting through the most recently used peripheral.​
3. Button and Buzzer functionalities
   - Reset button works as planned. Our selector button can toggle between edge and corner modes, with an audible cue from the buzzer to indicate the mode has changed.​
4.IMU read and calibration​
   - Our BNO055 chip successfully calibrated and could output accelerometer and gyroscope data.
5. Motor driver SPI communication with MCU
   - Our DRV8136 drivers successfully connected with our MCU through a shared SPI bus. They could send and receive data through this bus, but a PCB design error made them unable to commit the MCU's SPI commands and change its software configuration.​
6. Motor hall sensor readings
   - The MCU received proper 6 step sequence from each motor​

What did not work:
-
1. Motor Drivers
   -
<img width="1338" height="126" alt="Screenshot 2026-12-12 134207" src="https://github.com/user-attachments/assets/1ec744b9-954c-4810-bea7-eeb95c1635f1" />


What was untested / future test plans:
-
1. Motor rotation and FOC control​
   - Because we could not configure the drivers properly, we could not get our BLDC motors to rotate. The next step after verifying the drivers configuration would have been to calibrate our adcs and implement proper motor driving using assistance of the SimpleFOC online library​ (https://docs.simplefoc.com/)​​
2. Closed loop control system and IMU integration​
   - The IMU would have been triggered to output data continuously and our control model would have been ported over from MATLAB to the MCU.
3. Swap to battery pwoer
   - Up until this point our project has been running on the benchtop power supply. Once we confirmed that our motors were running within proper current levels and we had overcurrent protections in place, the board would have battery connections soldered on to allow for independent powering.
4. Mechanical design properly interfacing with PCB to balance cube
   -​ We would allow the mode set with the input button to change the control method between edge and corner, as well as arm the cube for balancing. We would then begin testing and tuning the hardware/software for consistent and smooth balancing capabilities
