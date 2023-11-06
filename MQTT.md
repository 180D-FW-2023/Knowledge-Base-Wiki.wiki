# MQTT 

## Introduction

In the ever-growing Internet of Things, IoT, reality that we live in today, having efficient and reliable communication protocols is fundamental. MQTT, meaning Message Queueing Telemetry Transport, is one of the established and relied upon protocols within this space. MQTT operates as a lightweight and easily versatile messaging protocol, specifically designed for resource-constrained systems. The protocol is also designed so that it can be easily scaled, which helped push its widespread adoption, and pushed the IoT to new heights.

MQTT was developed by Dr. Andy Stanford-Clark of IBM and Arlen Nipper of Arcom, now Eurotech, in the late 1990s. It was created to monitor oil pipelines and minimize network bandwidth usage, which explains its lightweight characteristics. Due to the widespread adoption, it has also become an OASIS standard in 2014. MQTT has been adapted to newer technologies and has successfully stayed relevant since its creation in the late 90’s.

## Understanding MQTT

MQTT operates with a publisher-subscriber architecture. In this, we see devices, known as publishers, send messages to different topics or channels while recipients, known as subscribers, choose topics to receive messages from. This structure decouples the direct publisher from the subscribers and vice versa, which allows for the widespread sending of messages without direct connections or the publisher/subscriber devices knowing of each other's existence.

This decoupling requires a middleman, which is known as the broker in MQTT. The broker will handle receiving the messages and sending them to the appropriate subscribers based on a list of predefined topics. A publisher will send information for a specific topic, and the broker will receive this message, and then appropriately store and forward it to the subscribers of this topic. The broker does not only handle message pathing, but it handles quality of service, QoS, for each topic as well.

<div align="center">
<img width="1009" alt="Screenshot 2023-11-05 at 9 50 15 PM" src="https://github.com/180D-FW-2023/Knowledge-Base-Wiki/assets/114553455/1fd9e1c6-f6b6-4ccf-b4ef-03f9829adb1f">
</div>

Figure 1. Here is an example of the interaction between MQTT publishers and subscribers, where the broker is symbolized by the cloud in the center.

QoS levels determine the reliability of message delivery, which can be chosen based on the topic’s desired behavior. MQTT supports three levels of QoS: 0 which is at most once, 1 which is at least once, and 2 which is exactly once. At most once means that the message will be sent once, and neither the sender nor receiver will acknowledge a successful delivery. At least once means the sender will continue sending messages until it receives an acknowledgment from the receiver. Exactly once means the sender and receiver will confirm connection before sending the message, so the message is only received a single time. As one would expect, these are in order of increasing overhead, so the QoS level is a choice made based on available resources, performance, and reliability requirements. These levels apply to both the publisher-broker interaction as well as the broker-subscriber.

The broker will by default only retain/store one message at a time per topic. This allows a subscriber to still receive the most recent publish, even if they were not online or connected to the broker when the publish occurred. A broker will only retain a published message, if the publisher marks the message to be retained, meaning that you can have a less recent message be the retained message in the broker. But if a publisher sends a new message marked to be retained, it will replace the previously retained message. However, some broker configurations will retain a history of the messages published, so there is a standard method for retaining a history of published messages, but it must be specifically configured for that behavior.

There is another key feature of MQTT, and it is called the last will and testament, LWT. LWT is a feature that was implemented to handle unexpected disconnection events. LWT is a feature that can be used by either the publisher or the subscriber. When a client connects to the MQTT broker, one of the things it can configure is an LWT, and then in the case of a sudden disconnection, it will publish its LWT message to the topic whether it was a subscriber or publisher. This allows the clients to communicate their status to other clients, allowing the overall system of clients to stay aware of its status if necessary.

Similarly, with the growing concerns about IoT security, MQTT implementations have introduced robust security measures. MQTT supports TLS/SSL encryption for secure communication, safeguarding data transmission between clients and brokers. TLS refers to Transport Layer Security, and its predecessor, SSL Secure Sockets Layer. These are both cryptographic protocols which require the MQTT broker and client to exchange encryption keys to validate before making a secure connection. Additionally, authentication mechanisms, such as username/password or client certificates, can be used instead so that only authorized clients can connect to the MQTT broker, preventing unauthorized access and potential data breaches. These security features are crucial in applications where sensitive data, such as personal or financial information, is exchanged between devices.

## Benefits And When To Use MQTT

Many of the benefits of MQTT have already been highlighted when describing the functionality, but it is good to reestablish these when discussing the best use cases of MQTT. Efficient data exchange, MQTT demonstrates an efficient use of bandwidth and device resources. Reliability within an unreliable environment, due to the QoS and configuration MQTT allows for ensured and reliable message communication where you may have a bad connection, etc. Scalability, MQTT allows for data communication to a large number of devices or applications without any change to the system. And finally, MQTT operates in real-time allowing for monitoring and controlling a network of devices in real time.

Another benefit to MQTT is it's open source community. The community has developed many open source brokers and clients, which allows for a deep repository of examples and resources to either use or help you learn about MQTT. The most notable example of this is Eclipse Mosquitto, an extremely popular open source implementation of an MQTT broker. You can even use the test broker to test whether your code is working as intended, without needing to set up or download anything from them. Additionally, many programming languages or software environments offer additional MQTT libraries for installation and use. This further simplifies the use and implementation of MQTT for everyone, giving yet another reason for such widespread use.

So then the next question is what uses allow us to take advantage of the above benefits. The first thoughts are systems where we have limited network bandwidth, limited battery capacity of devices, a requirement of reliable real-time data exchange allowing for instantaneous changes or responses, and large-scale networks of numerous devices. Of course, the use case doesn’t need to check all these boxes, but these are some of the main appealing use cases. Some real examples are IoT devices, many companies that use embedded systems will need to communicate large amounts of data with constrained memory on systems. Smart home devices also are IoT systems, and these require instant responses to changes in the environment, such as turning on a thermostat or alarms in security systems. Mobile applications also often require easy data transfer between devices and servers, especially in applications that use real-time updates. Of course, there are plenty more examples and beneficial times to take advantage of MQTT, but this was just to give an idea.

## Weaknesses And When Not To Use MQTT

Sadly no messaging protocol is one size fits all, so there are also some weaknesses of MQTT and cases where it would be better to pursue other options. Message ordering is not guaranteed across different topics with MQTT, so if you have a system where you need specific message sequences MQTT does not have that feature. In the most extreme of cases, other protocols have even more lightweight and less bandwidth-consuming implementations, so if you need the least bandwidth consumption and you'll only be communicating between a small number of devices, MQTT might be suboptimal. 

Along the same lines as the message ordering issue, if you have a system where the messages must be confirmed and processed in order then something that can do those quicker like a message queue could be more appropriate. While not the biggest issue, it should be mentioned that the MQTT implementation can be complicated for someone unfamiliar with the protocol, and more depending on the system you’re implementing from, so someone new to MQTT can probably find an easier protocol to use if they don’t require MQTT. 

There are other situations where a different protocol can be used over MQTT, but this was a general idea of some of those situations. Although some situations may have a hyper-specific protocol that suits them, it’s worth mentioning that due to the widespread familiarity with MQTT, many people will often use MQTT anyway. MQTT is extremely variable and can be configured for a wide range of uses, which often causes the slight optimality of a different messaging system to not be worthwhile for people to learn something besides MQTT.

## Conclusion

Through its lightweight nature, efficient data exchange, and reliable communication capabilities, MQTT has become an irreplaceable messaging protocol.

While MQTT excels in scenarios requiring efficient, low-overhead communication and reliable data exchange, its complexity and asynchronous nature might not match the needs of every application. As with everything you use, you should tailor your choice of protocol to your specific project requirements. By weighing some of the advantages and limitations of MQTT previously discussed against the demands of your application, you can decide whether MQTT would work seamlessly in your application.

In an era where rapid, reliable, and scalable communication is paramount, MQTT has not fallen behind more recent inventions and still plays a pivotal role, enabling the consistent and reliable flow of information between devices and applications. As IoT continues to evolve, MQTT is expected to stand right by its side as its right-hand man.

## References
[1] https://mqtt.org/

[2] https://psiborg.in/advantages-of-using-mqtt-for-iot-devices/

[3] https://mosquitto.org/