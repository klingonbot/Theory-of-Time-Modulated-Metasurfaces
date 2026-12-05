# Time-Modulated Metasurface (TMMS): Radar Countermeasure and Secure Communication

This document explains the working principle of a **time-modulated metasurface (TMMS)** and the mathematics behind two applications:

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

### 3.3 Why the carrier must be suppressed

The radar picks the strongest spectral line in its Doppler processing. If the carrier line were still the strongest, the radar would simply read the true velocity. Carrier suppression makes the shifted line the strongest:

$$|C_1| > |C_0| \;\;\Longleftrightarrow\;\; \text{CSR} > 0\ \text{dB}$$

The larger the CSR, the more reliably the radar is deceived. A time-domain view of the same fact: a reflected field whose amplitude envelope varies at $f_b$ (an amplitude-modulated echo) has a spectrum with the carrier weaker than the sidebands.

### 3.4 Practical constraints on the shift

- **Doppler resolution.** With coherent processing time $T_{cpi}$ the radar resolves frequencies separated by about $1/T_{cpi}$. The induced shift must exceed this to be seen as a distinct line: $f_b \gtrsim 1/T_{cpi}$.
- **Ambiguity.** A pulsed radar with pulse repetition frequency PRF can only measure Doppler within $\pm \text{PRF}/2$, so apparent velocities alias beyond $v_{max} = \lambda\,\text{PRF}/4$.
- **Residual lines.** Harmonics other than $k=1$ remain at the level set by $C_k$ and appear as additional (weaker) false targets spaced by $\lambda f_b/2$ in velocity.

---

## 4. Secure Communication

The surface's reflection coefficient can also carry information. Instead of a regular (tonal) modulation as in the radar case, it is switched according to a data stream that has been **spread by a pseudo-random binary sequence (PRBS)**.

### 4.1 Signal model

Let the surface switch between two reflection states $\Gamma_0$ and $\Gamma_1$. Write the reflection coefficient as

$$\Gamma_s(t) = \Gamma_m + \Gamma_d\, b(t), \qquad \Gamma_m = \frac{\Gamma_1+\Gamma_0}{2},\quad \Gamma_d = \frac{\Gamma_1-\Gamma_0}{2}$$

where $b(t)\in\{-1,+1\}$ is the baseband switching waveform. The reflected field is

$$E_r(t) = E_0\left[\Gamma_m + \Gamma_d\, b(t)\right] e^{j2\pi f_i t}$$

The first term is a constant carrier component; the second carries the information. If the two states are balanced ($\Gamma_m \to 0$), the unmodulated carrier component is removed and only the information-bearing term remains.

### 4.2 Spreading with a PRBS

Data bits $d_i \in \{-1,+1\}$ at bit rate $R_b$ (bit period $T_{bit}$) are multiplied by a code of $L$ chips per bit, $c[m]\in\{-1,+1\}$, at chip rate $R_c$ (chip period $T_c$):

$$b(t) = \sum_i d_i \sum_{m=0}^{L-1} c[m]\; p\!\left(t - iT_{bit} - mT_c\right), \qquad T_{bit} = L\,T_c$$

where $p(t)$ is a rectangular pulse of length $T_c$. The code is a maximal-length sequence (m-sequence) generated by an $n$-stage shift register, so

$$L = 2^n - 1$$

An m-sequence has a two-valued periodic autocorrelation:

$$R_c(\tau) = \begin{cases} 1, & \tau = 0 \\ -\dfrac{1}{L}, & \tau \neq 0 \ (\text{in chips}) \end{cases}$$

### 4.3 Spectrum and processing gain

For random-like chips the power spectral density of the information-bearing term is

$$S_b(f) = T_c\,\operatorname{sinc}^2(f\,T_c), \qquad \text{null-to-null bandwidth} \approx 2R_c = 2L R_b$$

Compared with the unspread data (bandwidth about $2R_b$), the occupied bandwidth grows by a factor of $L$. With the same total power, the peak power spectral density falls by about the same factor. The **processing gain** is

$$G_p = \frac{R_c}{R_b} = L \qquad\Longleftrightarrow\qquad G_p\,[\text{dB}] = 10\log_{10} L$$

For example, a 7-stage register gives $L = 127$ and $G_p \approx 21$ dB.

### 4.4 Despreading at the legitimate receiver

The receiver knows the code and its timing. For bit $i$, the received chip samples are $r[m] = d_i\,c[m] + w[m]$ with noise $w[m]$ of variance $\sigma^2$. Correlating with the code:

$$z_i = \frac{1}{L}\sum_{m=0}^{L-1} r[m]\,c[m] = d_i + \underbrace{\frac{1}{L}\sum_{m} w[m]\,c[m]}_{\text{variance } \sigma^2/L}$$

The signal adds coherently ($L$ times) while the noise adds incoherently ($\sqrt{L}$ times), so the post-despreading SNR improves by $L$:

$$\text{SNR}_{out} = L\cdot \text{SNR}_{chip}, \qquad \frac{E_b}{N_0} = L\,\frac{E_c}{N_0}$$

The bit decision is $\hat d_i = \operatorname{sign}(z_i)$, with bit error probability (antipodal signalling in AWGN)

$$P_b = Q\!\left(\sqrt{\frac{2E_b}{N_0}}\right) = Q\!\left(\sqrt{\frac{2L\,E_c}{N_0}}\right)$$

### 4.5 Why it is secure

An eavesdropper without the code (or with the wrong code phase) correlates against a sequence uncorrelated with the transmitted one. By the autocorrelation property in 4.2, the despread output for a wrong code phase is

$$z_i^{wrong} \approx -\frac{d_i}{L} + \frac{1}{L}\sum_m w[m]\,c'[m]$$

which is noise-like, so the bits are recovered with about 50% error probability. The security properties follow from the mathematics above:

- **Low probability of detection.** The power is spread over a bandwidth $L$ times wider, so the spectral density can sit at or below the noise floor ($\text{SNR}_{chip} < 0$ dB) and the signal does not stand out to a spectrum analyzer.
- **Low probability of interception.** Without the code, the chip-level SNR is too low to demodulate, and the receiver gets no processing gain.
- **Anti-jamming margin.** A narrowband jammer is spread by the despreading operation. The jamming margin is

$$M_J\,[\text{dB}] = G_p\,[\text{dB}] - \left(\frac{E_b}{N_0}\right)_{req}[\text{dB}] - L_{sys}\,[\text{dB}]$$

- **Multiple access.** Different low-cross-correlation codes allow several backscatter links to share the same band (CDMA).

---

## 5. Side-by-Side Summary

| | Radar countermeasure | Secure communication |
|---|---|---|
| Time variation of $\Gamma_s(t)$ | Periodic, tonal, at $f_b$ | Binary, PRBS-spread data |
| Spectrum of the echo | Discrete lines at $f_i + kf_b$ | Wideband, noise-like (sinc² envelope) |
| Goal | Carrier suppressed, one line dominant | Low spectral density, recoverable only with the code |
| Key quantity | $\Delta v = \dfrac{c f_b}{2 f_i}$, CSR | $G_p = L$, $E_b/N_0$ |
| Receiver | Radar reads the wrong Doppler | Correlator with the known code |
| Core condition | $\|C_0\| \le \|C_1\|$ (half-wave antisymmetry) | Code autocorrelation $R_c(\tau\ne0) = -1/L$ |

---

## 6. Symbols

| Symbol | Meaning |
|---|---|
| $f_i$ | Incident (carrier) frequency |
| $f_b$ | Modulation frequency of the surface |
| $T_b = 1/f_b$ | Modulation period (radar case) |
| $T_{bit}$ | Data bit period (communication case) |
| $\Gamma_s(t)$ | Time-varying reflection coefficient |
| $C_k$ | Fourier coefficient of $\Gamma_s(t)$ for harmonic $k$ |
| $\kappa,\ \theta$ | Magnitude ratio and phase difference of $\Gamma_s$ at symmetric time points (half a period apart) |
| $f_d$ | Doppler shift from true target velocity |
| $v,\ v_{app}$ | True and apparent radial velocity |
| $c,\ \lambda$ | Speed of light, wavelength |
| $L,\ G_p$ | Code length (chips per bit), processing gain |
| $R_b,\ R_c$ | Bit rate, chip rate |

---

## 7. References

1. M. Saikia, K. V. Srivastava, and S. A. Ramakrishna, "Frequency-shifted reflection of electromagnetic waves using a time-modulated active tunable frequency selective surface," *IEEE Transactions on Antennas and Propagation*, vol. 68, no. 4, pp. 2937-2944, Apr. 2020.
2. N. Yu *et al.*, "Light propagation with phase discontinuities: generalized laws of reflection and refraction," *Science*, vol. 334, pp. 333-337, 2011.
3. Q. Wu and R. Zhang, "Towards smart and reconfigurable environment: intelligent reflecting surface aided wireless network," *IEEE Communications Magazine*, vol. 58, no. 1, pp. 106-112, Jan. 2020.
4. R. L. Peterson, R. E. Ziemer, and D. E. Borth, *Introduction to Spread Spectrum Communications*, Prentice Hall, 1995. (PRBS, processing gain, jamming margin)
