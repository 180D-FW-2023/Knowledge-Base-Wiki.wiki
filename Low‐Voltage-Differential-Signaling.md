# What is LVDS?

Low Voltage Differential Signaling (LVDS) is a high speed, low voltage interface to send and receive signals. At the core of LVDS is a transmitter with a non-inverting and inverting output and a receiver with the same inverting and non-inverting input.  Instead of measuring the difference between the signal and ground, like with single-ended signaling, LVDS measures the difference between the inverting and non-inverting levels of the signals.

## Before LVDS...

In the old days, a signal would be sent with a high voltage or ground. This was a simple way to send over data but it had noise limitations. As noise over the ground signal increased, our signal would be directly affected, greatly decreasing how much data could be sent before losing information. 

![image](https://github.com/180D-FW-2023/Knowledge-Base-Wiki/assets/72328941/48f04c81-6952-40f2-ac60-92a1e8a1e258)

The old solution to this problem was to increase the voltage of our signal was so noise would be proportionally smaller. This wasn’t a free solution. Higher voltages meant that it took our system longer to switch between high and low, limiting how much data we could send. Once that limit was reached, designers started using these cables in parallel but that meant we needed to have more complex systems to receive eight signals at a time as well as even more noise from neighboring wires. LVDS was developed to overcome limitations that came with these single ended systems.

# How LVDS works

![image](https://github.com/180D-FW-2023/Knowledge-Base-Wiki/assets/72328941/b2bd856d-6754-4113-aa8b-cc36fe35d323)
(source <https://hackaday.com/2016/03/29/when-difference-matters/>)

LVDS takes advantage of two main properties, low voltage signals and differential signaling. Low voltage means that we have low power costs and fast switching speeds. A 1 or 0 is measured by the difference between the two input voltages. This creates means that most noise induced in one wire, the same noise will be induced in the other wire, making it so that the difference in voltages is still the same that’s outputted by the transmitter.

## LVDS Components and Implementation

# Where LVDS is used today

## Applications of LVDS

## Future Directions of LVDS

# Conclusion

## References
<https://ieeexplore.ieee.org/stamp/stamp.jsp?tp=&arnumber=503756>

<https://www.ti.com/lit/an/snla165/snla165.pdf>

<https://www.ti.com/lit/an/slla038b/slla038b.pdf?ts=1699361629382&ref_url=https%253A%252F%252Fwww.google.com%252F>

<https://hackaday.com/2016/03/29/when-difference-matters/>