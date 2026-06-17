# Physical Analysis of Guitar String Vibrations

## Effects of Plucking Position on Timbre and Harmonic Content

**Course:** General Physics I  
**Topic:** Guitar String Vibration and Standing Waves  
**Tools:** Guitar, smartphone FFT application, and ruler  
**Authors:** 202662007 Ryu Jeonghun, 202662008 Park Seojin, 202662012 Son Jaejin, 202662022 Jang Junhyeok

---

## Abstract

This project studied how the sound of a guitar string changes when the string is plucked at different positions. The sound was recorded with a smartphone FFT application, and the frequency spectra were compared. The results showed that plucking near the center made the fundamental frequency stronger, while plucking near the bridge made higher harmonics stronger. The frequencies of the open string, 3rd fret, and 5th fret were also measured. The measured frequencies increased when the vibrating length of the string became shorter, which agrees with the basic standing-wave model.

## 1. Introduction

A guitar can produce different sounds even when the same note is played. For example, the sound is usually softer when the string is plucked near the center, but it becomes brighter and sharper when it is plucked near the bridge. This topic was selected because this everyday musical effect can be explained using wave concepts learned in General Physics I.

The main purpose of this experiment was to observe how plucking position changes the harmonic content of a guitar string. Another purpose was to check whether the frequency increases when the string length becomes shorter by pressing the frets.

## 2. Theoretical Background

A guitar string can be considered as a string fixed at both ends. When the string vibrates, standing waves can form only at certain frequencies. The frequency of the nth harmonic is written as:

$$
f_n = \frac{n}{2L}\sqrt{\frac{T}{\mu}}
$$

In this equation, `L` is the vibrating length of the string, `T` is the tension, and `μ` is the linear mass density. The first harmonic is called the fundamental frequency. Higher harmonics are frequencies above the fundamental frequency.

A real guitar sound is not made of only one frequency. It is a mixture of the fundamental frequency and many harmonics. This is why two sounds can have the same pitch but different timbre. FFT, or Fast Fourier Transform, is useful because it changes sound data into a frequency spectrum. This makes it possible to see which harmonics are strong or weak.

When a string is plucked, the initial shape of the string affects which harmonics appear strongly. For a simple triangular initial shape, the amplitude of the nth harmonic is approximately related to:

$$
A_n \propto \frac{1}{n^2}\sin\left(\frac{n\pi d}{L}\right)
$$

Here, `d` is the plucking position measured from one end of the string. This formula means that the plucking position can increase or reduce certain harmonics. For example, when the string is plucked at the center, some even harmonics become weak. This idea is often called the missing harmonics effect.

![Figure 1. Standing wave patterns of a string fixed at both ends.](../assets/figure-1-standing-wave-patterns.png)

**Figure 1.** Standing wave patterns of a string fixed at both ends.

## 3. Materials and Methods

**Equipment:** an electric/acoustic guitar, a smartphone, the Spectroid FFT application, a ruler, and a tripod.

**Environment:** a quiet indoor place was used, and the guitar was tuned before measuring.

**Experiment 1:** the string was plucked near the center, and the FFT spectrum was recorded.

**Experiment 2:** the string was plucked near the bridge, and the FFT spectrum was recorded.

**Experiment 3:** the frequencies of the open string, 3rd fret, and 5th fret were measured.

Each condition was measured five times to reduce random error.

![Figure 2. Experimental setup used for measuring guitar string vibration.](../assets/figure-2-experimental-setup.png)

**Figure 2.** Experimental setup used for measuring guitar string vibration.

## 4. Results

The measured frequencies are summarized in Table 1.

| Fret Position | Mean Frequency (Hz) | Standard Deviation (Hz) |
|---|---:|---:|
| Open String | 330.1 | < 0.3 |
| 3rd Fret | 392.0 | < 0.3 |
| 5th Fret | 440.0 | < 0.3 |

**Table 1.** Mean frequencies measured for different fret positions.

The open string had the lowest frequency. The 3rd fret had a higher frequency, and the 5th fret had the highest frequency among the measured positions. This result matches the idea that shorter string length gives higher frequency.

The FFT results are summarized in Table 2.

| Condition | Fundamental | Higher Harmonics | Observed Sound |
|---|---|---|---|
| Center pluck | Strong | Relatively weak | Soft and warm |
| Bridge pluck | Still present | Stronger | Bright and sharp |

**Table 2.** Simple comparison of FFT results for two plucking positions.

## 5. Discussion

The FFT results showed that the plucking position changed the harmonic content of the guitar sound. When the string was plucked near the center, the fundamental frequency was the strongest part of the spectrum. The higher harmonics were not as strong, so the sound was softer and warmer.

When the string was plucked near the bridge, the higher harmonics became more noticeable. This made the sound brighter and sharper. This result can be explained by the formula:

$$
A_n \propto \frac{1}{n^2}\sin\left(\frac{n\pi d}{L}\right)
$$

The sine term depends on the plucking position, so changing the position changes which harmonics are excited.

The fret experiment also supported the standing-wave equation. Pressing a fret makes the vibrating part of the string shorter. Since the frequency is inversely related to the string length, the frequency increased at the 3rd fret and increased more at the 5th fret. The results were not perfect theoretical values, but the overall trend was clear.

Overall, the experiment showed that timbre is not only a feeling that we hear. It is related to measurable frequency components. This helped connect wave physics with the sound of a real musical instrument.

## 6. Error Analysis and Future Work

There were several possible sources of error. First, it was difficult to pluck the string with exactly the same force every time. If the plucking force changed, the strength of the harmonics could also change.

Second, the smartphone microphone was not a professional measuring device. It may not record all frequencies with the same accuracy, especially at higher frequencies. Third, background noise and sound reflection in the room could affect the FFT spectrum.

Another limitation is that the model assumes an ideal string. A real guitar string has stiffness, and the guitar body also affects the final sound. For a better experiment, a microphone with better quality or an electric guitar pickup could be used. A pick could also be used instead of a finger to make the plucking condition more consistent.

## 7. Conclusion

In this project, guitar string vibration was analyzed using standing-wave theory and FFT. The experiment showed that plucking near the center made the fundamental frequency stronger, while plucking near the bridge made higher harmonics stronger. This difference caused a clear change in timbre.

The fret experiment also showed that the frequency increased when the string length became shorter. This agreed with the standing-wave equation. Through this project, wave concepts learned in class were connected with the sound of a real musical instrument.

## 8. References

Fletcher, N. H., & Rossing, T. D. (2012). *The physics of musical instruments* (2nd ed.). Springer.

Hall, D. E. (2016). The physics of guitar string vibrations. *American Journal of Physics, 84*(1), 30-37.

Halliday, D., Resnick, R., & Walker, J. (2014). *Fundamentals of Physics* (10th ed.). Wiley.

Spectroid. (n.d.). *Spectroid FFT analyzer application*.
