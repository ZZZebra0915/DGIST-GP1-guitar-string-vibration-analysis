# Physical Analysis of Guitar String Vibrations

## Effects of Plucking Position on Timbre and Harmonic Content

This repository contains a General Physics I project report on guitar string vibration, standing waves, FFT analysis, and the effect of plucking position on timbre.

## Project Overview

The purpose of this project is to analyze how the sound of a guitar string changes when the string is plucked at different positions. The project compares FFT frequency spectra for center plucking and bridge plucking, and it also examines how fret position changes the measured frequency of the string.

## Research Questions

1. How does plucking position affect the harmonic content of a guitar string?
2. Why does plucking near the bridge produce a brighter and sharper sound?
3. Does the measured frequency increase when the effective vibrating string length becomes shorter?

## Theoretical Background

A guitar string can be modeled as a string fixed at both ends. The resonant frequency of the nth harmonic is:

$$
f_n = \frac{n}{2L}\sqrt{\frac{T}{\mu}}
$$

where:

- `f_n`: frequency of the nth harmonic
- `n`: harmonic number
- `L`: vibrating length of the string
- `T`: string tension
- `μ`: linear mass density

The amplitude of the nth harmonic depends on plucking position and can be approximated by:

$$
A_n \propto \frac{1}{n^2}\sin\left(\frac{n\pi d}{L}\right)
$$

where `d` is the plucking position measured from one end of the string.

## Experimental Setup

- Guitar
- Smartphone
- Spectroid FFT application
- Ruler
- Tripod
- Quiet indoor environment

![Experimental setup](assets/figure-2-experimental-setup.png)

## Key Results

### Frequency by Fret Position

| Fret Position | Mean Frequency (Hz) | Standard Deviation (Hz) |
|---|---:|---:|
| Open String | 330.1 | < 0.3 |
| 3rd Fret | 392.0 | < 0.3 |
| 5th Fret | 440.0 | < 0.3 |

The frequency increased as the effective vibrating string length became shorter.

### FFT Comparison by Plucking Position

| Condition | Fundamental | Higher Harmonics | Observed Sound |
|---|---|---|---|
| Center pluck | Strong | Relatively weak | Soft and warm |
| Bridge pluck | Still present | Stronger | Bright and sharp |

The FFT results show that center plucking emphasizes the fundamental frequency, while bridge plucking increases the relative strength of higher harmonics.

## Main Conclusion

Plucking position changes the harmonic distribution of a guitar sound, which changes the perceived timbre. The fret experiment also supports the standing-wave model because shorter vibrating string length produced higher frequency.

## Repository Structure

```text
guitar-string-vibration-analysis/
├── README.md
├── GITHUB_UPLOAD_GUIDE_KR.md
├── .gitignore
├── assets/
│   ├── figure-1-standing-wave-patterns.png
│   └── figure-2-experimental-setup.png
├── data/
│   ├── fft_summary.csv
│   └── frequency_summary.csv
├── docs/
│   └── full_report.md
└── report/
    └── General_Physics_I_Guitar_String_Vibration_Project_Report.docx
```

## Files

- [`docs/full_report.md`](docs/full_report.md): GitHub-readable Markdown version of the full report
- [`report/General_Physics_I_Guitar_String_Vibration_Project_Report.docx`](report/General_Physics_I_Guitar_String_Vibration_Project_Report.docx): original Word report file
- [`data/frequency_summary.csv`](data/frequency_summary.csv): measured frequency data by fret position
- [`data/fft_summary.csv`](data/fft_summary.csv): qualitative FFT comparison by plucking position

## Authors

- 202662007 Ryu Jeonghun
- 202662008 Park Seojin
- 202662012 Son Jaejin
- 202662022 Jang Junhyeok

## Course

General Physics I
