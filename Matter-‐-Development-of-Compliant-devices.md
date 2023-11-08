
![image](https://github.com/180D-FW-2023/Knowledge-Base-Wiki/assets/105705018/d334921e-d38a-48c6-a4b1-0013b60d9f88)
# Background
Beginning as Project Connected Home over IP, Matter is a standard started by some of the most influential technology companies – Amazon, Apple, Google, Samsung, and the Zigbee Alliance. The ultimate goal of matter is to enable interoperability between smart devices created by different manufacturers and brands. As the original name suggests the standard utilizes the widely used Internet Protocol (IP) (commonly known as TCP/IP) as a foundation for the protocol. Addressing a common problem of cloud dependency, an intrinsic property of many current smart home devices, Matter allows for products to run over the local network and does not require proprietary hardware. 

# Specification Documents
These are documents released by the governing body of Matter, Connectivity Standards Alliance (CSA). The information provided in the documents establishes the specifications for supported devices and their implementation. 

### Matter Core Specification [[4]](https://github.com/180D-FW-2023/Knowledge-Base-Wiki/files/13292383/Matter-1.2-Core-Specification.pdf)
This document outlines the fundamental requirements of the Matter standard to enable it to function over Internet Protocol or TCP/IP. An example of an important definition in the core specification is the product identifier (Product ID, PID). This is a 16-bit number that identifies the product under a certain vendor. These PIDs must be unique for each product under the vendor’s Vendor ID or VID. For example if Test Vendor #1 with VID `0xFFF1` uses the the PID `0x0001`, Test Vendor #2 with VID `0xFFF2` may also use the PID `0x0001` regardless of the device types. On the other hand if Test Vendor #1 has two products they can not both share PID `0x0001`. 

### Matter Standard Namespace Specification [[6]](https://github.com/180D-FW-2023/Knowledge-Base-Wiki/files/13292385/Matter-1.2-Standard-Namespace-Specification.pdf)
The purpose of namespaces is to establish unique global identifiers for devices and associated properties. For example Matter defines the namespace “Common Compass Direction Namespace” by ID `0x02`. The subsequent tags or properties associated with this namespace are as follows: 
`0x00 Northward`
`0x01 North-Eastward`
`0x02 Eastward`
`0x03 South-Eastward`
`0x04 Southward`
`0x05 South-Westward`
`0x06 Westward`
`0x07 North-Westward`

![image](https://github.com/180D-FW-2023/Knowledge-Base-Wiki/assets/105705018/bd4ae965-19a1-4dae-8cc8-ce009e0716a4)

(Courtesy of Geeks for Geeks) 
[[8]](https://www.geeksforgeeks.org/namespaces-and-scope-in-python/#)

### Matter Device Library Specification [[5]](https://github.com/180D-FW-2023/Knowledge-Base-Wiki/files/13292384/Matter-1.2-Device-Library-Specification.pdf)
The purpose of this device library specification is to define “fundamental requirements for Matter Device Types” [[5]](https://github.com/180D-FW-2023/Knowledge-Base-Wiki/files/13292384/Matter-1.2-Device-Library-Specification.pdf). For example, a contact sensor, ID `0x0015` must have the following properties in order to be considered a contact sensor within the Matter standard:
`0x0003 Identity `
`0x0045 Boolean State`

![image](https://github.com/180D-FW-2023/Knowledge-Base-Wiki/assets/105705018/f4996195-6fe3-4e8e-a2e7-f287d9f666d8)

(Courtesy of Google Developer Center)
[[7]](https://developers.home.google.com/matter/primer/device-data-model)

### Matter Application Cluster Specification [[3]](https://github.com/180D-FW-2023/Knowledge-Base-Wiki/files/13292382/Matter-1.2-Application-Cluster-Specification.pdf)
This defines the Matter Application Cluster Library (MACL). Clusters combine functions that are commonly used together into a building block for larger applications. An example of a cluster would be an On/Off cluster which tells a group of things to turn on and off. If one were to combine the On/Off cluster with a Level control cluster, it would be possible to configure groups of lights to dim to a defined level and to turn on and off in unison. 

![image](https://github.com/180D-FW-2023/Knowledge-Base-Wiki/assets/105705018/d51e6cec-67d1-4ceb-af7c-fa59ea87d3e0)

(Courtesy of The ESP Journal) 
[[2]](https://blog.espressif.com/matter-clusters-attributes-commands-82b8ec1640a0)

# Versions
### Version 1.0 (October 4, 2022)
The initial release of the Matter provided a framework for power plugs, lights, and light switches, locks, air conditioners, thermostats, motorized window treatments, TVs, motion sensors, and contact sensors (doors and windows). 


### Version 1.1 (May 18, 2023)
This update to Matter was a behind the scenes update and did not provide any new functionality. The focus was on bug fixes and revision of the existing code base. 


### Version 1.2 (October 23, 2023)
This updated added support for: “Refrigerators, Dishwashers, Laundry Washers, Robotic Vacuums, Smoke and Carbon Monoxide Alarms, Air Quality Sensors, Air Purifiers, and Fan” [1] and improved the specification, certification process, and testing tools for Matter.


[1] https://en.wikipedia.org/wiki/Matter_(standard)

[2] [Matter: Clusters, Attributes, Commands](https://blog.espressif.com/matter-clusters-attributes-commands-82b8ec1640a0)

[3] [Matter-1.2-Application-Cluster-Specification.pdf](https://github.com/180D-FW-2023/Knowledge-Base-Wiki/files/13292382/Matter-1.2-Application-Cluster-Specification.pdf)

[4] [Matter-1.2-Core-Specification.pdf](https://github.com/180D-FW-2023/Knowledge-Base-Wiki/files/13292383/Matter-1.2-Core-Specification.pdf)

[5] [Matter-1.2-Device-Library-Specification.pdf](https://github.com/180D-FW-2023/Knowledge-Base-Wiki/files/13292384/Matter-1.2-Device-Library-Specification.pdf)

[6] [Matter-1.2-Standard-Namespace-Specification.pdf](https://github.com/180D-FW-2023/Knowledge-Base-Wiki/files/13292385/Matter-1.2-Standard-Namespace-Specification.pdf)

[7] [Google Developer Center - The Device Data Model](https://developers.home.google.com/matter/primer/device-data-model)

[8] [Geeks for Geeks - Namespaces and Scope in Python](https://www.geeksforgeeks.org/namespaces-and-scope-in-python/#)
