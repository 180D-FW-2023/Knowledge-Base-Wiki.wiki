# **What is I2C?**

I2C is a synchronous serial bus communication protocol. In I2C there are two types of devices: controller (previously referred to as master) and target (previously referred to as slave). The controller is the device that initiates communication and the target is a device that responds to the instruction from the controller. Typical usage of this protocol is for the controller to be a microcontroller and for the target to be a sensor, display, or memory chip. I2C can have multiple controllers and/or multiple targets.

| <img width="350" alt="isabellajordan_i2c" src="https://github.com/180D-FW-2023/Knowledge-Base-Wiki/assets/103907560/80d279f2-4ef1-40e1-9ba8-9b708600da34"> |
|:--:| 
| Reference: https://learn.sparkfun.com/tutorials/i2c/all |

As seen in the image above, I2C is a two wire protocol, meaning that there are only two physical wires necessary to transmit data. These two lines are SDA (Serial Data) and SCL (Serial Clock), both of which are bidirectional, meaning either the controller or target can write to them. The SDA line transmits the data and the SCL line carries the clock signal.

Since there is only one data line (SDA), the bits are transmitted serially–one after the other as opposed to in parallel–as the name implies. These bits are synchronized by the clock line (SCL) that all devices share hence why it is a synchronous protocol. 

# **Hardware of I2C**

In order for the lines, SDA and SCL, to be bidirectional, the I2C devices on the bus are open-drain/open-collector. This means that they are able to pull down the lines to a logic level of LOW, and they are unable to pull the line HIGH. Both SDA and SCL have a pullup resistor attached to it, so if a device wants the line to go HIGH, it releases the line so the pullup resistor pulls it up to the voltage of the power rail which is a logic level of HIGH rather than the device itself pulling the line to HIGH. When no device is asserting it, the idle state of each of the lines is HIGH. The image below shows a typical setup where SDA and SCL are pulled up to VDD with a resistor with one controller and two peripherals.

| <img width="451" alt="isabellajordan_i2c_hw" src="https://github.com/180D-FW-2023/Knowledge-Base-Wiki/assets/103907560/aec18ef4-319f-4361-9dc7-b3d573e75a0c"> |
|:--:| 
| Reference: https://www.analog.com/en/technical-articles/i2c-primer-what-is-i2c-part-1.html |

When there are multiple controllers attempting to control the bus at the same time, only one can have control of the bus at one point. At some point one of the controllers will release their assertion of LOW, expecting the line to be pulled up to HIGH, and if it is not, this means another device is controlling the bus. The controller that tried to let it go HIGH will stop its communication and release control, allowing the other device on the bus that is driving the line LOW to have control.

# **How I2C Transactions Work**

A transaction is a full piece of communication between the controller and the target. Transactions are either a read or write operation. They are broken up into two types of frames: address frames and data frames. Address frames contain 7 bits used to address the targets and a read/write bit indicating the type of operation. Data frames are 8 bits of actual message data to be sent over the line. The transaction is made up of a start and stop condition, an address frame, data frames, and acknowledgements (acks) and no acknowledgements (nacks). All of these are sent over SDA while being synchronized with SCL which the controller drives. The image below shows a whole transaction and each of these sections will be explained more below.

| ![Example Transactionn](https://cdn.sparkfun.com/assets/learn_tutorials/8/2/I2C_Basic_Address_and_Data_Frames.jpg?_gl=1*1n8l0f8*_ga*MTIwMTUzMjk4My4xNjk5MjQ3Njkw*_ga_T369JS7J9N*MTY5OTMzMzAxNC40LjEuMTY5OTMzMzA2MS4xMy4wLjA.) |
|:--:| 
| Source: https://learn.sparkfun.com/tutorials/i2c/all |

## **Start and Stop Conditions**

Start and stop conditions are the only times when SDA is allowed to change while SCL is HIGH. If SDA changes while SCL is HIGH during a transaction, it will be misinterpreted. In all other circumstances, SDA changes while SCL is LOW.

| <img width="550" alt="isabellajordan_i2c_start_stop" src="https://github.com/180D-FW-2023/Knowledge-Base-Wiki/assets/103907560/562de6b1-3b60-4447-9f35-0fe3bcc22b2c"> |
|:--:| 
| Source: https://www.google.com/url?q=https://www.ti.com/lit/an/slva704/slva704.pdf?ts%3D1699159562162%26ref_url%3Dhttps%25253A%25252F%25252Fwww.google.com%25252F&sa=D&source=docs&ust=1699255983712325&usg=AOvVaw2UgCy1txA94gfOZeqP8ZRB |

### **Start Condition**

The start condition occurs at the beginning of a transaction and is initiated by the controller. This is what alerts the targets that a transaction is about to occur and they need to wake. A start condition is defined as when the SDA line goes from HIGH to LOW (pulled down by the controller) when SCL is HIGH. 

In the case that there are two controllers trying to gain control over the bus, the one who pulls SDA down first wins. The other controller will see that SDA is LOW and know that another device is using the bus and will stop its transaction, waiting until the bus is free.

### **Stop Condition**

The stop condition indicates the end of the transaction and is also generated by the controller. This tells the targets to go back to an idle slave. A stop condition is defined as when the SDA line goes from LOW to HIGH (by the controller) while SCL is HIGH. 

### **Repeated Start Condition**

A repeated start condition occurs during a transaction after the start condition but before the stop condition. It looks exactly like a start condition. It is used when the controller wants to do back to back transactions and does not want to release the bus for other controllers to potentially take over. It replaces a stop condition to an immediate start condition.

## **Address Frame**

### **Address**

I2C uses 7 bits to address the targets (0 to 0x7F) which gives 128 possible addresses for the targets as they must have unique addresses in order to be differentiated on the bus in communication. However, in practice there are some reserved addresses so there are less than 128 possible addresses for targets. The address comes immediately after the start condition, and it serially transfers the address bits starting from the most significant bit.

### **Read/Write Bit**

After the last (7th) bit of the address is sent across, a bit that indicates if the transaction is a read or write operation is sent. Reading, which means the controller wants to read from the target, is indicated by a 1, and writing, which means the controller wants to read from the target, is indicated by a 0.

## **Data Frame**

The data frame is 8 bits of data (1 byte) either sent by the controller or the receiver. They are sent with the Most Significant Bit first and contain the actual data of the transaction that needs to be communicated. Data frames are not sent until after the address frame.

## **ACK/NACK**

After every frame, whichever device is receiving the data, must respond with either an acknowledgement (ACK) which is a 0 or a not acknowledgment (NACK) which is a 1. An ACK means that the byte was transmitted and received successfully whereas a NACK typically means that an error occurred. After a NACK, the devices can react appropriately such as ending the whole transaction or resending the data. One special circumstance of a NACK is that after the controller is finished reading from the target, it will send a NACK on its last byte to indicate it is done.
	
# **Example Transactions**
	
In practice, many target devices have register files which is where they store their data and the controller will want to read or write from a specific register file. Therefore, the controller will need to first communicate which target device it wants to read from, then which register file on the device it wants to read or write, and then do the actual read or write operation. The following examples will operate under this structure.
	
## **Write Byte**
	
The image below shows an example of a controller writing one byte to a register on a target. When the box is shaded this means the controller has control of SDA and when the box is white the target has control of SDA. 

| <img width="1038" alt="isabellajordan_i2c_write" src="https://github.com/180D-FW-2023/Knowledge-Base-Wiki/assets/103907560/2d29a9c0-e5de-4ec9-8877-3adfe7fd7700"> |
|:--:| 
| Source: https://www.google.com/url?q=https://www.ti.com/lit/an/slva704/slva704.pdf?ts%3D1699159562162%26ref_url%3Dhttps%25253A%25252F%25252Fwww.google.com%25252F&sa=D&source=docs&ust=1699255983712325&usg=AOvVaw2UgCy1txA94gfOZeqP8ZRB |

First there is a start condition and the controller sends this on the data line. Next is the address frame where there are 7 bits for the address of the target device and a 0 to indicate the controller wants to write to the target, again where the controller has control of SDA for this section. After this, the target takes control of SDA to acknowledge, letting the controller know it is ready and understood it was being addressed. Then the controller sends a data frame of the register address which the target acknowledges it received properly. The controller then sends another data frame, this time of the data to write to the register it communicated in the previous data frame, and the target acknowledges this as well. Finally, the controller sends the stop condition, indicating the transaction is over.

## **Read Byte**
	
The image below shows an example of a controller reading one byte from a register on a target. Again, when the box is shaded this means the controller has control of SDA and when the box is white the target has control of SDA. This transaction is slightly different from the write transaction as the controller has to both write and read to the target in order to read a byte from a specified register on the target. This is because it needs to indicate to the target which register it wants to read from.

| <img width="1200" alt="isabellajordan_i2c_read" src="https://github.com/180D-FW-2023/Knowledge-Base-Wiki/assets/103907560/36b00f42-90c4-43db-aa4c-bdef7ec68168"> |
|:--:| 
| Source: https://www.google.com/url?q=https://www.ti.com/lit/an/slva704/slva704.pdf?ts%3D1699159562162%26ref_url%3Dhttps%25253A%25252F%25252Fwww.google.com%25252F&sa=D&source=docs&ust=1699255983712325&usg=AOvVaw2UgCy1txA94gfOZeqP8ZRB |

First there is a start condition and the controller sends this on the data line. Next is the address frame where there are 7 bits for the address of the target device and a 0 to indicate the controller wants to write to the target where the controller has control of SDA. After this, the target takes control of SDA to acknowledge, letting the controller know it is ready and understood it was being addressed. Then the controller sends a data frame of the register address that it wants to read from which the target acknowledges it received properly. Then the controller does a repeated start condition since now it wants to write rather than read from the target. It does the repeated start condition so that it does not lose control of the bus to another controller. Now the controller again has to address the target, this time with a write bit, which the target has to acknowledge. Finally the target takes control of SDA to transmit the data that the controller wanted to read from the register the controller communicated earlier. Then the controller takes control of SDA again and will NACK this, indicating to the target that it is done with reading as it only wanted one byte. Finally, the controller sends a stop condition, finishing the transaction.

# **References**

1. https://www.circuitbasics.com/basics-of-the-i2c-communication-protocol/
2. https://learn.sparkfun.com/tutorials/i2c/all
3. https://www.analog.com/en/technical-articles/i2c-primer-what-is-i2c-part-1.html
4. https://www.ti.com/lit/an/slva704/slva704.pdf?ts=1699159562162&ref_url=https%253A%252F%252Fwww.google.com%252F
5. https://www.infineon.com/dgdl/Infineon-Component_I2C_V3.0-Software%20Module%20Datasheets-v03_05-EN.pdf?fileId=8ac78c8c7d0d8da4017d0e952b3f1fbe#:~:text=The%20I2C%20component%20is%20an,combination%20of%20masters%20and%20slaves.&text=This%20section%20describes%20the%20various,connections%20for%20the%20I2C%20component.
