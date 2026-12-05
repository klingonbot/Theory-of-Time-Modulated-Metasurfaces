# Time-Modulated Metasurface (TMMS): Radar Countermeasure and Secure Communication

This document explains the working principle of a **time-modulated metasurface (TMMS)** and the mathematics behind the radar countermeasure application. It also describes how the same surface can be used for secure communication.

1. **Radar countermeasure**: making a target appear to move at a velocity it does not have (Doppler deception).
2. **Secure communication**: carrying data on the reflected wave using a pseudo-random code (spread-spectrum backscatter).

Both applications use the same idea: the surface's reflection coefficient is varied *in time*, and that time variation is imprinted on the reflected wave as new frequency components.

---

## Table of Contents

- [1. Background](#1-background)
- [2. Core Principle: Time-Varying Reflection](#2-core-principle-time-varying-reflection)
- [3. Radar Countermeasure](#3-radar-countermeasure)
- [4. Secure Communication](#4-secure-communication)
- [5. Side-by-Side Summary](#5-side-by-side-summary)
- [6. Symbols](#6-symbols)
- [7. References](#7-references)

---

## 1. Background

A metasurface is a thin, flat sheet of engineered periodic structures that controls electromagnetic waves through its **surface impedance**:

$$Z_s = R + jX$$

The reflection coefficient seen by a normally incident wave is

$$\Gamma = \frac{Z_s - \eta_0}{Z_s + \eta_0}, \qquad \eta_0 \approx 377\ \Omega$$

so changing $Z_s$ changes both the magnitude and the phase of the reflected wave.

| Type | What varies | Effect on the reflected wave |
|---|---|---|
| Static (passive) | Nothing | Fixed response |
| Space-modulated (reconfigurable) | $\Gamma$ across **position** | Steers the beam direction (generalized Snell's law) |
| **Time-modulated (TMMS)** | $\Gamma$ over **time** | Shifts or spreads the reflected **frequency** |

Space modulation changes *where* the wave goes. Time modulation changes *what frequencies* the wave contains. This document covers only the time-modulated case.

---

## 2. Core Principle: Time-Varying Reflection

### 2.1 Reflected field

Let the incident wave be

$$E_i(t) = E_0\, e^{j2\pi f_i t}$$

If the surface reflection coefficient is time-varying, the reflected wave is the incident wave multiplied by $\Gamma_s(t)$:

$$E_r(t) = \Gamma_s(t)\, E_0\, e^{j2\pi f_i t}$$

The incident frequency is not preserved, because multiplication in time is convolution in frequency.

### 2.2 Periodic modulation gives discrete harmonics

The reflection coefficient is varied by a periodic control signal (for example, a bias voltage $V_b + A\sin(2\pi f_b t)$ applied to active elements). The modulation frequency is $f_b$ and the period is $T_b = 1/f_b$. Because $\Gamma_s(t)$ is periodic, it has a Fourier series:

$$\Gamma_s(t) = \sum_{k=-\infty}^{\infty} C_k\, e^{j2\pi k f_b t}$$

$$C_k = \frac{1}{T_b}\int_0^{T_b} \Gamma_s(t)\, e^{-j2\pi k f_b t}\, dt$$

Substituting into the reflected field:

$$E_r(t) = E_0 \sum_{k=-\infty}^{\infty} C_k\, e^{j2\pi (f_i + k f_b)t}$$

**The reflected wave contains spectral lines at $f_i + k f_b$**, with complex weights $C_k$. The $k=0$ line is the original carrier, and $k=\pm1,\pm2,\dots$ are sidebands spaced by $f_b$.

### 2.3 Power in each harmonic

By Parseval's theorem:

$$\sum_{k} |C_k|^2 = \frac{1}{T_b}\int_0^{T_b} |\Gamma_s(t)|^2\, dt \;\le\; \max_t |\Gamma_s(t)|^2$$

The surface cannot create power; it redistributes the reflected power among the harmonics. Two useful figures of merit follow:

$$\text{Carrier suppression ratio:}\quad \text{CSR} = 20\log_{10}\left|\frac{C_1}{C_0}\right| \ \text{dB}$$

$$\text{Conversion efficiency into harmonic } k:\quad \eta_k = \frac{|C_k|^2}{\sum_m |C_m|^2}$$

### 2.4 The ideal case: a pure frequency shift

If the phase of the reflection coefficient is ramped linearly through $2\pi$ every period (a "serrodyne" or sawtooth phase profile) with constant magnitude,

$$\Gamma_s(t) = |\Gamma|\, e^{j2\pi f_b t}$$

then

$$E_r(t) = |\Gamma|\, E_0\, e^{j2\pi (f_i + f_b)t}$$

All the energy lands on the single line $f_i + f_b$: a clean frequency shift of $+f_b$ with no carrier left. In practice the available phase range and the magnitude variation are limited, so $\Gamma_s(t)$ only approximates this, and energy spreads over several harmonics. The next section shows how to choose the waveform so the carrier is cancelled and a chosen harmonic dominates.

### 2.5 Carrier cancellation by half-period symmetry

Suppose the response at two time instants half a period apart is related by

$$\Gamma_s\!\left(t + \tfrac{T_b}{2}\right) = \kappa\, e^{j\theta}\, \Gamma_s(t)$$

where $\kappa$ is the magnitude ratio and $\theta$ is the phase difference between the symmetric time points. Splitting the integral for $C_k$ into the two half periods and using $e^{-j2\pi k f_b T_b/2} = (-1)^k$ gives

$$C_k = \left[\,1 + (-1)^k\, \kappa\, e^{j\theta}\right] A_k, \qquad A_k = \frac{1}{T_b}\int_0^{T_b/2}\Gamma_s(t)\, e^{-j2\pi k f_b t}\, dt$$

Therefore:

- For the carrier ($k=0$): $C_0 = (1+\kappa e^{j\theta})A_0$, which goes to **zero** when $\kappa = 1$ and $\theta = 180^\circ$.
- For odd harmonics ($k=\pm1,\pm3,\dots$): $C_k = (1-\kappa e^{j\theta})A_k = 2A_k$ when $\kappa=1,\ \theta = 180^\circ$, so odd sidebands are **doubled**.
- For even harmonics ($k=\pm2,\pm4,\dots$): they vanish at the same condition.

So a reflection coefficient with **half-wave antisymmetry**, $\Gamma_s(t+T_b/2) = -\Gamma_s(t)$, suppresses the carrier and the even harmonics and concentrates power in the first sidebands. In general the design goal is the inequality

$$|E_r(f_i)| \;\le\; |E_r(f_i + f_b)|$$

i.e. $|C_0| \le |C_1|$, which in terms of the symmetry parameters is $|1+\kappa e^{j\theta}|\,|A_0| \le |1-\kappa e^{j\theta}|\,|A_1|$. The achievable $(\kappa, \theta)$ region depends on the reflection response that the surface can actually realize.

---

## 3. Radar Countermeasure

<img width="1339" height="743" alt="tmms_radar" src="https://github.com/user-attachments/assets/51d02289-1bd7-43a0-a496-ec2586982058" />


### 3.1 How a radar measures velocity

A radar transmits $f_i$ and measures the frequency of the returned echo. A target moving at radial velocity $v$ (positive = approaching) shifts the echo by the Doppler frequency

$$f_d = \frac{2\,v\,f_i}{c} = \frac{2v}{\lambda}$$

The radar inverts this to estimate velocity:

$$\boxed{\,v = \frac{c\,\Delta f}{2 f_i}\,}$$

where $\Delta f$ is the measured frequency shift of the echo relative to the transmitted carrier.

### 3.2 Adding an artificial shift

A target covered with a TMMS returns lines at $f_i + f_d + k f_b$. The radar sees the shift

$$\Delta f = f_d + k f_b$$

If the modulation is designed so that the carrier is suppressed and the $k=1$ sideband dominates (Section 2.5), the radar locks onto the $k=1$ line and reads an **apparent velocity**

$$v_{app} = \frac{c\,(f_d + f_b)}{2 f_i} = v + \frac{c\, f_b}{2 f_i} = v + \frac{\lambda f_b}{2}$$

The extra term is entirely under the control of the modulation frequency:

$$\Delta v = \frac{\lambda f_b}{2} = \frac{c\, f_b}{2 f_i}$$

Using $k = -1$ instead shifts the echo down, so the target can be made to look slower, or to look as if it is receding.

**Worked example.** A stationary target ($v = 0$) with $f_i = 5$ GHz and a modulation frequency $f_b = \Delta f = 2$ kHz:

$$v_{app} = \frac{(3\times10^{8})(2\times10^{3})}{2\,(5\times10^{9})} = 60\ \text{m/s} = 216\ \text{km/h}$$

A stationary object appears to move at 216 km/h.

| $f_i$ | $f_b$ | $\Delta v = c f_b / (2 f_i)$ |
|---|---|---|
| 5 GHz | 2 kHz | 60 m/s |
| 5 GHz | 10 kHz | 300 m/s |
| 10 GHz | 10 kHz | 150 m/s |

<!-- Add image here: radar scene showing the jet, Doppler shift without the metasurface, and the extra shift with the metasurface -->

### 3.3 Why the carrier must be suppressed

The radar picks the strongest spectral line in its Doppler processing. If the carrier line were still the strongest, the radar would simply read the true velocity. Carrier suppression makes the shifted line the strongest:

$$|C_1| > |C_0| \;\;\Longleftrightarrow\;\; \text{CSR} > 0\ \text{dB}$$

The larger the CSR, the more reliably the radar is deceived. A time-domain view of the same fact: a reflected field whose amplitude envelope varies at $f_b$ (an amplitude-modulated echo) has a spectrum with the carrier weaker than the sidebands.

<!-- Add image here: reflected spectrum showing the carrier weaker than the sidebands -->

### 3.4 Practical constraints on the shift

- **Doppler resolution.** With coherent processing time $T_{cpi}$ the radar resolves frequencies separated by about $1/T_{cpi}$. The induced shift must exceed this to be seen as a distinct line: $f_b \gtrsim 1/T_{cpi}$.
- **Ambiguity.** A pulsed radar with pulse repetition frequency PRF can only measure Doppler within $\pm \text{PRF}/2$, so apparent velocities alias beyond $v_{max} = \lambda\,\text{PRF}/4$.
- **Residual lines.** Harmonics other than $k=1$ remain at the level set by $C_k$ and appear as additional (weaker) false targets spaced by $\lambda f_b/2$ in velocity.

---

## 4. Secure Communication

The same surface can also carry data. Instead of switching its reflection in a regular, repeating pattern (as in the radar case), it is switched according to a **pseudo-random code** combined with the data. The reflected wave then carries the message, but to anyone without the code it looks like random noise.

### 4.1 The idea 


<img width="1345" height="747" alt="tmms_secure_communcniton " src="https://github.com/user-attachments/assets/930e5fe3-9d8f-417a-bf1d-91eb6d3120d2" />


A transmitter sends a plain carrier toward the surface. The surface does not generate any signal of its own. It reflects the carrier and changes how strongly (or with what phase) it reflects it, following the data and the secret code. The receiver recovers the data from the reflected wave using the same code.

### 4.2 How it works

1. **A carrier is sent to the surface.** A transmitter illuminates the metasurface with an unmodulated carrier.
2. **The data is prepared.** The message is a stream of bits (0s and 1s).
3. **A secret code is applied.** A pseudo-random binary sequence (PRBS) runs much faster than the data. Each data bit is combined with many code pulses (called chips), so one slow data bit becomes a long, fast, random-looking pattern. This step is called **spreading**.
4. **The surface switches between two reflection states.** The combined pattern controls the surface. Chip by chip, it toggles between two states, for example a strongly reflecting state and a weakly reflecting state.
5. **The reflected wave carries the message.** Because the surface switches so fast, the reflected carrier is changed in a way that spreads its energy over a much wider range of frequencies than the data alone would need.
6. **The receiver despreads it.** A receiver that knows the same code lines it up with the incoming signal and multiplies the two. The random pattern cancels out and the original data bits come back. This step is called **despreading**.

<!-- Add image here: block diagram of the secure link (transmitter -> metasurface -> receiver), with the data and code feeding the surface -->

### 4.3 What the signal looks like

- **Without spreading**, the data would occupy a narrow band and form a clear peak in the spectrum, easy to spot and read.
- **With spreading**, the same power is stretched over a wide band. The peak becomes low and flat, close to the noise floor, so it looks like background noise on a spectrum analyzer.

<!-- Add image here: spectrum of the plain data signal (narrow and tall) next to the spread signal (wide and low) -->

### 4.4 What the receiver sees

- **With the correct code**, the receiver's despreading step collects the energy from all the chips of a bit and adds it up. The bit stands out clearly above the noise, so the data is recovered even when the raw signal is weaker than the noise.
- **With the wrong code, or the right code at the wrong timing**, the despreading step finds no match. The output stays noise-like, and the receiver gets essentially random bits.

<!-- Add image here: recovered data with the correct code versus the output with a wrong code -->

### 4.5 Why this makes the link secure

- **Hard to detect.** The signal power is spread so thin that it can sit below the noise, so an observer may not realize a transmission is happening.
- **Hard to read.** Without the exact code and its timing, the signal cannot be turned back into data.
- **Resistant to jamming.** A narrowband jammer is spread out by the receiver's despreading step, so it does little damage, while the wanted signal is concentrated.
- **Shareable.** Different codes let several links use the same band at the same time, with each receiver only picking out its own data.

### 4.6 Relation to the radar countermeasure

Both applications rely on the same hardware behavior: the reflected wave is changed by switching the surface in time.

- For the **radar countermeasure**, the switching is a regular, repeating pattern. The result is a clean frequency shift that fools the radar's velocity estimate.
- For **secure communication**, the switching follows the data and a random code. The result is a wide, noise-like spectrum that hides the data from anyone without the code.

---

## 5. Side-by-Side Summary

| | Radar countermeasure | Secure communication |
|---|---|---|
| How the surface is switched | Regular, repeating pattern at $f_b$ | Data combined with a pseudo-random code |
| What the reflected spectrum looks like | A few clear lines at $f_i + kf_b$ | Wide, low, noise-like |
| Goal | Carrier suppressed, one line dominant, false velocity | Message hidden from anyone without the code |
| Who is affected | The radar, which reads the wrong velocity | An eavesdropper, who sees only noise |
| Receiver | Radar reads the wrong Doppler | Correlator using the known code |

---

## 6. Symbols

Used in the radar countermeasure sections.

| Symbol | Meaning |
|---|---|
| $f_i$ | Incident (carrier) frequency |
| $f_b$ | Modulation frequency of the surface |
| $T_b = 1/f_b$ | Modulation period |
| $\Gamma_s(t)$ | Time-varying reflection coefficient |
| $C_k$ | Fourier coefficient of $\Gamma_s(t)$ for harmonic $k$ |
| $\kappa,\ \theta$ | Magnitude ratio and phase difference of $\Gamma_s$ at symmetric time points (half a period apart) |
| $f_d$ | Doppler shift from true target velocity |
| $v,\ v_{app}$ | True and apparent radial velocity |
| $c,\ \lambda$ | Speed of light, wavelength |

---

## 7. References

1. M. Saikia, K. V. Srivastava, and S. A. Ramakrishna, "Frequency-shifted reflection of electromagnetic waves using a time-modulated active tunable frequency selective surface," *IEEE Transactions on Antennas and Propagation*, vol. 68, no. 4, pp. 2937-2944, Apr. 2020.
2. N. Yu *et al.*, "Light propagation with phase discontinuities: generalized laws of reflection and refraction," *Science*, vol. 334, pp. 333-337, 2011.
3. Q. Wu and R. Zhang, "Towards smart and reconfigurable environment: intelligent reflecting surface aided wireless network," *IEEE Communications Magazine*, vol. 58, no. 1, pp. 106-112, Jan. 2020.
4. R. L. Peterson, R. E. Ziemer, and D. E. Borth, *Introduction to Spread Spectrum Communications*, Prentice Hall, 1995. (Background on spread-spectrum links)
