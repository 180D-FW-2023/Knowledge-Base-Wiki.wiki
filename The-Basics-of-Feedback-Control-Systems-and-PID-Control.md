# Introduction
At the core of any control system is a control loop, which consists of a controller, system, and sensor. In a closed loop feedback system, the output of our system modifies the behavior of our controller. A simple diagram of an electric clothes dryer is pasted below:

![image](https://github.com/180D-FW-2023/Knowledge-Base-Wiki/assets/86886275/88ce6bdf-6100-43d7-9448-5348190c72f3)

In the above example, we have a controller, a sensor, and our system would consist of the heating elements and the clothes together. The output of our clothes dryer, the actual dryness of our clothes, is fed back into the controller to allow our control system to correct itself if the clothes are actually too dry or if the clothes are actually too wet. 

This simple example provides a basic use case of a closed-loop control system, however many control systems use a more complicated feedback control technique called a PID Controller. A PID Controller is a type of closed-loop control system that utilizes three terms for continuous control correction: a proportional term, an integral term, and a derivative term. The purpose of this article will be to provide more background information on closed-loop control systems, as a primer for the rest of this article which will be dedicated to exploring the basics of PID controllers. 

# Closed-Loop Control Systems
In a closed loop control system, the output: _y(t)_ is fed through the sensor to then be compared with the desired reference input: _r(t)_. The difference between the input and output is called the error, and can be shown as: _e(t)_ = _r(t)_ - _y(t)_ . This error is then fed into the controller to continuously modify our output. A very general closed-loop system is pasted below to help visualize the flow of these variables: 

![image](https://github.com/180D-FW-2023/Knowledge-Base-Wiki/assets/86886275/648a50b0-0935-4b58-99d3-5d191f6bb74a)

With this in mind, we have the prerequisite background to begin exploring PID Controllers.

# PID Controllers
For our discussion on PID controllers, let us use the following controls diagram as the centerpiece of our following discussion:

![image](https://github.com/180D-FW-2023/Knowledge-Base-Wiki/assets/86886275/28c61834-5fca-470f-83ff-81a674e09eb6)

The output of a PID controller  

References:

1. 
https://www.electronics-tutorials.ws/systems/closed-loop-system.html

2. https://eng.libretexts.org/Bookshelves/Industrial_and_Systems_Engineering/Chemical_Process_Dynamics_and_Controls_(Woolf)/11%3A_Control_Architectures/11.01%3A_Feedback_control-_What_is_it%3F_When_useful%3F_When_not%3F_Common_usage.

3. 
https://ctms.engin.umich.edu/CTMS/index.php?example=Introduction&section=ControlPID