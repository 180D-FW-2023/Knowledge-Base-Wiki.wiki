# Introduction
Our existence in this universe is entirely governed by the reception of stimuli; Whether it be the shade of a certain color, a musical note, or the vibration from a passing car our experiences and perception rest on sensory input. Thus, the study of signal processing, a field concerned with the analysis of any function that delivers information, is an indispensable and uniquely important aspect of Electrical Engineering. The extent to which signal processing applies to the operation of everyday life in the modern world has garnered it the status as the crown jewel of engineering; within this field, the single most crucial concept is the Fast Fourier transform algorithm. 
# The FFT and Its History 
While we are most comfortable investigating information within the time domain, it is possible and extraordinarily important to perform our analysis through the lens of the frequency domain. Rather than characterizing a signal through its temporal behavior, a signal can be decomposed into a collection of independent sine and cosine functions. In particular, we can leverage complex exponentials, which are equivalent to the superposition of a real cosine and imaginary sine wave by Euler's identity, as a basis to convert mathematical computations into the realm of frequencies. The Fourier Transform is the primary tool utilized to carry out this conversion.


![](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcQg6T4XqoXISCyIqTwpsrZpAHHXPdfFsNcuGg&usqp=CAU)

_Figure 1: Fourier Transform analysis and synthesis equations_

As presented in the figure above, the Fourier Transform is an integral formula that determines the presence of frequencies in a signal by calculating their "weight" through a summation of the product of a complex exponential of the respective frequency and the signal of interest. In essence, the Fourier Transform converts information into a circular framework, which is achieved by the complex exponential component, and identifies the strength of specific frequencies by calculating their center of mass within the framework, a process executed by the integration. 

![](https://github.com/HaydenFriedman/180DA-WarmUp/blob/main/5bps_FFT.gif)

_Figure 2: Visual representation of Fourier Transform for an elementary signal _
