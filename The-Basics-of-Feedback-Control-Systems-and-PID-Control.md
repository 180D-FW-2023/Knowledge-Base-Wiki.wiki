# Introduction
At the core of any control system is a control loop, which consists of a controller, system, and sensor. In a closed loop feedback system, the output of our system modifies the behavior of our controller. A simple diagram of an electric clothes dryer is pasted below:

![image](https://github.com/180D-FW-2023/Knowledge-Base-Wiki/assets/86886275/88ce6bdf-6100-43d7-9448-5348190c72f3)

In the above example, we have a controller, a sensor, and our system would consist of the heating elements and clothes together. The output of our clothes dryer, the actual dryness of our clothes, is fed back into the controller to allow our control system to correct itself if the clothes are actually too dry or if the clothes are actually too wet. 

This simple example provides a basic use case of a closed-loop control system, however many control systems use a more complicated feedback control technique called a PID Controller. A PID Controller is a type of closed-loop control system that utilizes three terms for continuous control correction: a proportional term, an integral term, and a derivative term. The purpose of this article will be to provide more background information on closed-loop control systems, as a primer for the rest of this article which will be dedicated to exploring the basics of PID controllers. 

References:

1. https://www.electronics-tutorials.ws/systems/closed-loop-system.html