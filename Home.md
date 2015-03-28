Welcome to the PegasusMiniVehicle wiki!
# **Brief**
The PegasusMinivehicle is an Arduino-Raspberry Pi based mini-vehicle controlling platform initially developed by Team Pegasus* for the DIT524 course in Gothenburg University, but now open for enthusiast for further development.
    
# **Functionality**
At current stage, major functions that are already implemented for the user are:
* Real time manually control of the vehicle through Graphical User Interface.
* Get live video stream from the vehicle and display through Graphical User Interface.
* Manipulate camera (or mechanical arm in the later version)in multi dimensions.
* Take snapshots and store them locally. 
* Automated lane following a specific route.
* Automated exploring surrounding environment(using ultrasonic sensor and inferred sensor) and generate mini-map accordingly.  

More functionality are expected from users to implement for their individual requirements, as the option to develop additional functionality is provided.

# **Architecture**
The project consists of the following components in three tier structure:
* a) A graphical user interface 
* b) A Central Processing Unit (High Level board)
* c) A Micro-controller Unit (Low Level board)
![structure](https://cloud.githubusercontent.com/assets/6660076/6880670/45c98364-d53e-11e4-8c8d-3bc3a4acc3e0.png)

The graphical user interface will enable the user to accurately drive the vehicle. There shall be multiple different graphical user interfaces (an Android version and a java desktop version for now), which will be offering similar functionality to the user: receives commands from the user, sends them to the processing units, while also receiving data from it and providing real-time feedback to the user.
![Java GUI](https://cloud.githubusercontent.com/assets/6660076/6880687/56243956-d53f-11e4-8213-25072f63bff6.png)
![Android client](https://cloud.githubusercontent.com/assets/6660076/6880668/0f5d64da-d53e-11e4-81a9-784c951ef8cc.jpg)
![Capture image](https://cloud.githubusercontent.com/assets/6660076/6880666/060c6584-d53e-11e4-8043-67bedd62c197.jpg)
The central processing unit (High Level board) takes commands from client layer and collects specific data from the hardware controller layer. The main task for this layer is to integrate all the information and run some decision algorithms to respond to user commands based on processed information, also, image processing on the images taken by the on-board camera.
The hardware controller layer's major focus is on the task of responding to instructions passed from the processing unit, driving the motors and utilizing the various sensors. No heavy processes are expected on this layer.

#  **Instantiates**
To proof the concept of our platform, several sets of robot were built, debugged, and maintained utilizing the project structure.
The earliest version of the prototype was a 4*4 drive vehicle with merely basic control. This early version proofs the feasibility of the concept for the project. Though based on relatively simple components, the performance was quite satisfactory.
![primitive prototype](https://cloud.githubusercontent.com/assets/6660076/6880660/a1edd6d2-d53d-11e4-873f-924911c62d49.jpg) 
After detailed analysis for the primitive version, we upgraded prototype and established a stable version, using modularized components, meanwhile the source code was refactored to be more structural.
![update version of prototype](https://cloud.githubusercontent.com/assets/6660076/6880661/ae61db52-d53d-11e4-8ee8-fbd587d9ec6f.jpg) 
To prove the portability of the system, a completely different set of caterpillar track vehicle
 was built. With more advanced hardware integrated to the system, the software kernel still remains unchanged.
![caterpillar track vehicle](https://cloud.githubusercontent.com/assets/6660076/6880663/dd3f215a-d53d-11e4-80f5-413de25edea6.jpg)  