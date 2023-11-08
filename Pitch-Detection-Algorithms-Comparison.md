## Introduction
Pitch, as an essence characteristic of speech, is tied to the concept of fundamental frequency (F0). Pitch only exists in voiced speech, representing the rate at which the vocal cords within the vocal tract vibrate. The applications of pitch detection algorithms (PDAs) extend far beyond simple pitch estimation, they play a vital role in identifying speakers, determining intonation, distinguishing tones in real-time, and contributing to diverse fields such as auditory aids for the deaf, automatic score transcription in music processing, language translation, and vocoder systems.

<img width="341" alt="image" src="https://github.com/180D-FW-2023/Knowledge-Base-Wiki/assets/98242870/145a9338-4745-4518-a570-c097e6b8c54b">

Pitch predictors primarily operate in the time domain, frequency domain, or a combination of both. The emergence of neural networks introduces a fourth class of PDAs based on machine learning. The inherent imperfections in the human sound source complicate accurately determining periodic and aperiodic behavior in speech signals. Distinguishing between unvoiced and low-frequency voiced speech also poses a significant challenge due to the dynamic nature of speech signals.

## Pitch Detection Algorithms

In the below sections, we will delve into three prominent PDAs: pYIN (time domain), YAAPT (time and frequency domain), and CREPE (deep convolutional neural network).

### pYIN (Probabilistic YIN)

pYIN is a robust time-domain pitch estimator based on the auto-correlation method. By identifying higher-pitch values efficiently, it is well-suited for high-pitched voices and musical contexts. The algorithm introduces notable refinements to the original YIN method, including a difference function, proper normalization, improved thresholding, and parabolic interpolation, improving its abilities in pitch estimation. A significant modification is the replacement of the single threshold parameter in YIN with a parameter distribution in pYIN. This change allows for the generation of multiple fundamental frequency candidates for each frame, conditioned on the prior parameter distribution. In the subsequent phase, a Hidden Markov Model (HMM) is employed for Viterbi decoding, determining a "smooth" path through the fundamental frequency candidates. Importantly, this smoothing process retains the genuine character of pitch estimates without compromising accuracy, contributing to pYIN's effectiveness in minimizing pitch doublings and enhancing voicing detections.

<img width="536" alt="image" src="https://github.com/180D-FW-2023/Knowledge-Base-Wiki/assets/98242870/f01a0962-f604-40b3-be36-85d2a9cc60e4">

**Limitations:**
Despite its strengths, pYIN may exhibit some limitations. The multi-step process, including parameter distribution, candidate generation, and HMM decoding, introduces computational complexity, potentially making it less suitable for real-time applications with stringent time constraints. Additionally, the effectiveness of pYIN may be sensitive to the choice of parameters, necessitating careful tuning for optimal performance in different contexts. Users should consider these factors when selecting pYIN for pitch detection tasks, taking into account the specific requirements and constraints of their applications.

### YAAPT (Yet Another Algorithm for Pitch Tracking)

YAAPT, an acronym for "Yet Another Algorithm for Pitch Tracking," represents a hybrid pitch detection algorithm that combines both time and frequency domain processing. It builds upon the earlier RAPT algorithm (Robust Algorithm for Pitch Tracking) and has four distinct stages: preprocessing, pitch track calculation, pitch candidate estimation, and final pitch determination. In the preprocessing stage, two signals are generated and individually fed into the normalized cross-correlation function (NCCF) algorithm: one is a bandpass-filtered version of the original signal (50–1500 Hz), and the other is a nonlinearly processed version. Pitch track calculation involves analyzing the spectrogram of these signals, and pitch candidate estimation utilizes cross-referencing to determine pitch and voicing through dynamic programming. YAAPT's architecture, as outlined in the below flowchart, illustrates its comprehensive approach to pitch tracking. YAAPT addresses a significant limitation of RAPT, which incurred gross pitch errors due to frequent pitch doubling. By incorporating additional frequency domain analysis in its design, YAAPT mitigates this issue, resulting in a more accurate pitch predictor. The inclusion of dynamic programming in the pitch determination stage enhances precision in determining pitch and voicing, contributing to its effectiveness in various applications.

<img width="622" alt="image" src="https://github.com/180D-FW-2023/Knowledge-Base-Wiki/assets/98242870/4a9dc2e5-8223-484e-8e19-86e38d647175">

**Limitations:**
One limitation of YAAPT lies in its computational complexity, especially in scenarios with high computational demands or real-time requirements. The algorithm's reliance on multiple processing stages may lead to increased memory usage, making it less suitable for resource-constrained environments. Additionally, the effectiveness of YAAPT may be sensitive to the choice of parameters, necessitating careful tuning for optimal performance. Users should consider these factors when selecting YAAPT for pitch detection tasks, weighing its advantages against potential limitations based on specific application requirements and constraints.

### CREPE (Convolutional Representation for Pitch Estimation)

CREPE, which stands for "Convolutional Representation for Pitch Estimation," represents a departure from traditional pitch detection algorithms by employing a deep convolutional neural network (CNN) based approach. Operating in the time domain, CREPE processes a 16 kHz sampling rate with a 64 ms analysis window every 10 ms. The neural network consists of six densely connected convolutional layers, and the algorithm determines pitch estimates via probabilities in the output layer. Notably, CREPE's unique approach involves training the neural network on synthetic music data exclusively, eschewing real voice samples during the training process. The architecture of CREPE is depicted in the below flowchart, showcasing its distinct design within the landscape of pitch detection algorithms. The utilization of deep learning through a convolutional neural network allows it to discern pitch without direct analysis of signal properties such as periodicity, spectral content, or amplitude changes. This approach enables CREPE to learn complex patterns directly from the training data, potentially enhancing its adaptability to diverse signal characteristics. Additionally, the use of a neural network allows CREPE to capture nuanced features that may be challenging for traditional algorithms, contributing to its effectiveness in pitch estimation tasks.

<img width="1084" alt="image" src="https://github.com/180D-FW-2023/Knowledge-Base-Wiki/assets/98242870/5282cdde-60b7-4ab1-a874-997ae38549ab">

**Limitations:**
One notable limitation of CREPE is its potential sensitivity to the characteristics of the training data. Since the neural network is trained exclusively on synthetic music data, its performance may be impacted when applied to voice signals or other real-world scenarios. Retraining the network for voice signals may fall outside the scope of the algorithm's design. Additionally, the algorithm's reliance on machine learning makes it dependent on the quality, quantity, and representativeness of the training data, and the selection of appropriate parameters during training may be crucial for optimal performance. Users should be mindful of these considerations when evaluating CREPE for pitch detection tasks, particularly in applications where the algorithm's training data may not align closely with the characteristics of the target signals.

## Conclusion
This article aims to provide an understanding of the strengths and limitations of these PDAs, facilitating informed decisions in selecting the most suitable algorithm for specific applications within the realm of pitch detection. Despite extensive research in the domain of pitch prediction, perfecting pitch detection algorithms remains an ongoing challenge.

## References
https://personal.utdallas.edu/~hxb076000/citing_papers/bartosek_Bartosek_Comparing%20Pitch%20Detection%20Algorithms%20for%20Voice%20Applications.pdf

https://web.ece.ucsb.edu/Faculty/Rabiner/ece259/Reprints/107_comparative%20pitch%20detectors.pdf

https://www.ee.columbia.edu/~dpwe/e4896/lectures/E4896-L08.pdf

https://www.eecs.qmul.ac.uk/~simond/pub/2014/MauchDixon-PYIN-ICASSP2014.pdf

https://medium.com/@neurodatalab/pitch-tracking-or-how-to-estimate-the-fundamental-frequency-in-speech-on-the-examples-of-praat-fe0ca50f61fd

https://ccrma.stanford.edu/~pdelac/154/m154paper.htm

https://arxiv.org/pdf/1802.06182.pdf