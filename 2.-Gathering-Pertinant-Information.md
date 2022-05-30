## Master-Slave Configuration Based Bluetooth Controlled Robots
### Introduction 
 Multiple control devices are required for multiple working devices executing the same job. This leads to the wastage
of resources, time, workforce and it also hinders the coordination between the devices with similar applications. The wired connections between multiple control and controlled devices lead to the complexities
Taking these points into consideration and to increase the simplicity of the system, we have provided an
application based solution through our project demonstration named ‘Imitating Bots’.In this
system, there will be a controller device (a master device) which will control the other devices(slaves) while executing
the instructions received from an android device(remote) and number of slave devices who will follow the master.In this application, we are using an Android based mobile phone as a controller. The commands given by the
master doesn’t fall into any limitations or restrictions which abide the slave to perform the action mentioned in the form
of an instruction/command which is transmitted by the master. Then, the slaves will perform the same task in real time as that of the
master.

### Methodology
One robot is having unidirectional control
over twoother robots. Master robot establishes its control over slaves using RF communication links. The commands to
be executed are modulated at master robot using Amplitude Shift Keying. A four bit command is encoded by
the master robot which later is decoded by each slave robot. Motors connected to each robot react according to the
inputs given to their H-bridge driver circuits. 


| SL. No. | Electronic Components | Mechanical Components | Mechanism | Links | 
|---------|-----------------------|-----------------------|-----------|-------|
| 1 |  Arduino | - | Arduino is an open-source electronics platform based on easy-to-use hardware and software. Arduino boards are able to read inputs - light on a sensor, a finger on a button, or a Twitter message - and turn it into an output - activating a motor, turning on an LED, publishing something online| https://www.arduino.cc/en/Guide/Introduction#:~:text=Arduino%20is%20an%20open%2Dsource,an%20LED%2C%20publishing%20something%20online. |
| 2 |  Bluetooth module | - | Bluetooth serial modules allow all serial enabled devices to communicate with each other using Bluetooth | https://www.electronicwings.com/sensors-modules/bluetooth-module-hc-05- |
| 3 |  RF module | - | An RF module (short for radio-frequency module) is a (usually) small electronic device used to transmit and/or receive radio signals between two devices.| https://en.wikipedia.org/wiki/RF_module#:~:text=An%20RF%20module%20(short%20for,communicate%20with%20another%20device%20wirelessly.| 
| 4 | - | motor driver | Motor drivers acts as an interface between the motors and the control circuits. |  https://sproboticworks.com/blog/choosing-the-right-motor-driver#:~:text=Motor%20drivers%20acts%20as%20an,that%20can%20drive%20a%20motor. |


### Explanation
EXPLAINATION OF MASTER:
Power supply is given to the Arduino, the Bluetooth module, the RF module and the motor driver. The
remote used here is anandroid mobile phone. The mobile phone is here to give commands to the master. We are using
Android software Blue-Control as the remote. The mobile phone is connected to Arduino via Bluetooth module. The
Bluetooth module is used because of the security and better communication mediumit provides. Bluetooth requires
pairing and hence it is controllable by the person who is desired to control it. With the help mobile phone the Master
Robot will be assigned with certain tasks. These instructions given through mobile phone will be executed by the
Master Robot. Further, after execution, the same commands will be send to the Slave Robot. The data from Arduino is
given to the motor driver. The motor driver drives the motor  accordingly. Inverted commands are given to
HT12Eencoder This IC converts the parallel data from Arduino into serial data. This serial data is then given to RF
transmitter. The RF transmitter transmits the data into free space using ASK modulation 

3) EXPLAINATION OF SLAVE:
Power supply is given to the RF Receiver module and the motor driver. The RF Receiver module receives the
commands from the master. The data is then given to HT12D  which converts the serial data input into 4-bit parallel
data. The parallel data is inverted using a not gate. The motor driver receives the commands from the not gate IC and
then the motor is driven accordingly. The main advantage here is that there is no controller used in the circuit. This reduces the cost and complexity of the overall circuit. Also, multiple circuits with identical circuitry can act as slaves
without any changes made in the master.

### Conclusion
The execution of the master and all the slaves is at the same time, hence they are100% synchronous. The slave
bots execute the commands at the same time as that of the master hence the slave and the master bots both are synchronous. Due to this, the task can be done effectively and accurately as lag will not be introduced in the 
system . Use of Bluetooth also brings security to the whole system.
https://www.google.com/imgres?imgurl=https%3A%2F%2Fcircuitdiagrams.in%2Fwp-content%2Fuploads%2F2021%2F12%2FArduinoBluetoothControlledRobot.jpg&imgrefurl=https%3A%2F%2Fcircuitdiagrams.in%2Fbluetooth-controlled-robot%2F&tbnid=Saip6N5_cQNOPM&vet=12ahUKEwilzvPX89v3AhWR_DgGHXfNCDgQMygOegUIARCyAQ..i&docid=SKn9Cj35dSz8dM&w=1280&h=720&q=Master-Slave%20Configuration%20Based%20Bluetooth%20Controlled%20Robots&ved=2ahUKEwilzvPX89v3AhWR_DgGHXfNCDgQMygOegUIARCyAQ

