## Introduction
In the reaction wheel system to be used in the N2, there is a need for the motor to rotate in both directions. This is easily achievable in brushed motors using H-Bridge motor controllers. However, in the current design, we are using, we want to use a BLDC motor. This type of motor is usually used in quadcopters and other drones where they are controlled using an Electronic Speed Controller. Standard ESCs usually come preconfigured with firmware which allows rotation in a single direction. Changing direction using such an ESC required the swapping of any 2 of the 3 phase wires from the motor.  
For our purposes, we needed to have the motor direction to be alterable in software. To solve this we used open-source firmware from [BLHeli suite](https://github.com/bitdump/BLHeli). The software allows for the configuration of a number of ESC parameters.  
The ESC we were using was a [30A BLHELI ESC from pixelelectric](https://www.pixelelectric.com/drones-parts/conrollers/speed-controllers-esc/emax-blheli-30a-brushless-esc/). However this will work with similar ESCs.
![](https://cdn11.bigcommerce.com/s-yo2n39m6g3/images/stencil/1280x1280/products/76/278/HTB1yM5qJVXXXXXeXpXXq6xXFXXXO__24044.1513186616.jpg?c=2?imbypass=on)
Programming via one wire interface is not enabled by default is not possible. As a result, we decided to use a 4-wire interface for programming the ESC.
## Four Wire interface
The first step was to remove the heat shrinkable tubing to access the PCB. 
![](https://user-images.githubusercontent.com/809734/29662844-07da8ef4-88c9-11e7-9b7a-cdfcdd9ebe50.jpg)  
Once this was done we have to solder wires on the pins cd2 and c2ck. We don't have to solder wires onto the ground pin as we can connect to the standard pin that is already connected to the ESC. 
![](https://github.com/nakujaproject/Flight-Control/blob/main/ESC%20programming%20wiki%20files/MVIMG_20210910_225655.jpg)
- Finally, reseal the ESC using heat shrinkable tubing or insulating tape.
![](https://github.com/nakujaproject/Flight-Control/blob/main/ESC%20programming%20wiki%20files/IMG_20210910_230235.jpg)
## Flashing the bootloader
- Open BLHELI Suite and connect an Arduino to the computer and note its COM port. In our case, we are using the Arduino UNO.
- Click on select ATMEL/SILABS interface and select SILABS BLHELI bootloader (4way-if).
![](https://github.com/nakujaproject/Flight-Control/blob/main/ESC%20programming%20wiki%20files/select%20interface.jpg)  
- Click on the make interfaces tab. Select the appropriate Arduino board and baud Rate as well as COM port. Once done click on the Arduino 4way-interface button.
![](https://github.com/nakujaproject/Flight-Control/blob/main/ESC%20programming%20wiki%20files/make%20interfaces.JPG)
- Click ok on the next prompt. Selected the highlighted file as in the image below and click open. Follow the prompts to flash the file onto the Arduino. 
![](https://github.com/nakujaproject/Flight-Control/blob/main/ESC%20programming%20wiki%20files/bootloader%20file.JPG)
## Connect the ESC
- Once done click on the select ATMEL/SILABS interface menu and select SILABS C2 (4way-if)
- Connect the wire soldered to the C2D pin to the MISO pin of the Arduino and C2CK to the MOSI pin of the Arduino. Connect the ground pin of the Arduino and the ground pin of the ESC. If the ESC is not connected to a motor make sure that the motor wires from the ESC do not touch each other. Power on the ESC by plugging it into its power supply.  
![](https://i0.wp.com/www.ktechnics.com/wp-content/uploads/2020/08/arduino-uno-r3.png?fit=643%2C576&ssl=1)
![](https://github.com/nakujaproject/Flight-Control/blob/main/ESC%20programming%20wiki%20files/MVIMG_20210910_225706.jpg)
## Flash BLHELI onto ESC
- On the ESC setup tab of BLHELI suite select the correct COM port and select connect. Click on flash BLHELI and select ok.
![](https://github.com/nakujaproject/Flight-Control/blob/main/ESC%20programming%20wiki%20files/flash%20blheli.JPG)
## Configuring the ESC
- Once flashed click on the read setup button to get parameters configured to the ESC. 
- Set the parameters as required and click on write setup  
![](https://github.com/nakujaproject/Flight-Control/blob/main/ESC%20programming%20wiki%20files/setup.JPG)
- Click on disconnect to finish the ESC setup.
- It is important to note the PPM center throttle value because it is the point at which motor direction changes
## Testing
To test connect the ESC to the Arduino using its standard wires with the ground and signal wire. In our case, the signal wire is connected to pin six. the programs sets rotation in the counter-clockwise direction followed by clockwise rotation. Before the main program the ESC is set first armed using the configuration function.  
```#include <Servo.h>
Servo ESC;     // create servo object to control the ESC
void initESC(){
  ESC.writeMicroseconds(1000);
  Serial.println("setup");
  delay(2000);
  ESC.writeMicroseconds(2000);
  delay(2000);
}
void setup() {
  // Attach the ESC on pin 9
  Serial.begin(9600);
  ESC.attach(6,1312,1832); // (pin, min pulse width, max pulse width in microseconds) 

  initESC();
 
}
void loop() {
  ESC.writeMicroseconds(1313);
  delay(1000);
  initESC();
  ESC.writeMicroseconds(1500);
  delay(1000);
}
```
  
## Conclusion
The motor is able to run in a bidirectional manner using PWM signals for control. However, the motor is unable to run at very low speeds. The nut used to secure the reaction wheel unwinds in the counterclockwise rotation due to the thread of the shaft on the motor hence the need for a different motor shaft and alternative method to secure the reaction wheel. 
[Youtube Video](https://youtu.be/8S9VbqsESTc)