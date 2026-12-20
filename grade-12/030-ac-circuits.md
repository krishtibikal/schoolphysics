# Chapter 30 — Alternating Current and AC Circuits
*Grade 12*

## Learning Goals
By the end of this chapter you will be able to:
- Explain how a rotating coil in a magnetic field generates a sinusoidal emf and write the instantaneous emf and current as functions of time.
- Define and calculate mean (average) and root-mean-square (rms) values of an alternating quantity, including for non-sinusoidal waveforms, using integration.
- Represent alternating voltages and currents as rotating vectors (phasors) and add them to analyse circuits.
- Derive the voltage–current relations for a pure resistor, inductor and capacitor, and define inductive and capacitive reactance.
- Analyse a series LCR circuit: impedance, phase angle, and voltage phasor diagram.
- Derive the resonance frequency, the half-power bandwidth and the quality factor $Q$ of a series LCR circuit, and interpret $Q$ physically.
- Calculate instantaneous and average power, the power factor, and describe wattless current and power-factor correction.
- Derive and use the equations for free LC oscillations (and damped oscillations in an LCR circuit) by analogy with a mass on a spring.
- Explain the operation of an ideal and a real transformer and calculate the power losses in long-distance transmission.

## Key Terms
**alternating current (AC)**, **frequency**, **angular frequency**, **peak value (amplitude)**, **mean value**, **root-mean-square (rms) value**, **phasor**, **phase angle**, **inductive reactance**, **capacitive reactance**, **impedance**, **resonance**, **quality factor (Q)**, **bandwidth**, **half-power frequencies**, **power factor**, **wattless (reactive) current**, **LC oscillation**, **transformer**, **turns ratio**, **eddy-current loss**, **hysteresis loss**, **step-up / step-down**.

---

## 1. Generating Alternating Current

Almost every power station in the world, whether it burns coal, splits uranium, harnesses wind or dams a river, does the same thing: it turns a coil in a magnetic field (or a magnet near a coil). From [Faraday's law](029-induction.md) we know that a changing magnetic flux induces an emf. Let us see exactly what emf a *rotating* coil gives.

Take a flat coil of $N$ turns and area $A$ rotating at constant angular speed $\omega$ about an axis perpendicular to a uniform field $B$. If the angle between the field and the coil's normal is $\theta=\omega t$ (we start with the normal along $\vec B$ at $t=0$), the flux linked is

$$\Phi = NBA\cos\omega t .$$

Faraday's law gives

$$\varepsilon = -\frac{d\Phi}{dt} = NBA\,\omega\sin\omega t = \varepsilon_0\sin\omega t,\qquad \varepsilon_0 = NBA\omega .$$

The emf is **sinusoidal**: it reverses direction twice per revolution and its peak value (amplitude) is $\varepsilon_0=NBA\omega$. The emf is largest when the plane of the coil is *parallel* to the field (the flux is zero but changing fastest) and zero when the plane is perpendicular to the field (the flux is maximum but momentarily not changing).

If the coil drives a circuit, the current is $i = I_0\sin(\omega t-\varphi)$, where $\varphi$ is a phase angle that depends on the circuit. The terms we use are:

| Quantity | Symbol | Relation |
|---|---|---|
| Period | $T$ | time for one cycle |
| Frequency | $f$ | $f=1/T$, in hertz (Hz) |
| Angular frequency | $\omega$ | $\omega=2\pi f=2\pi/T$ |
| Peak value | $I_0,\ V_0$ | maximum magnitude |
| Phase | $\omega t+\phi$ | argument of the sine |

Mains supply is 50 Hz in India, Europe and most of the world, and 60 Hz in North America; the corresponding angular frequencies are $314\ \text{rad/s}$ and $377\ \text{rad/s}$.

![A sinusoidal alternating current with its peak and rms values](assets/ch030-sine-rms.svg)

**Why AC and not DC?** AC became the standard in the 1890s because its voltage can be changed easily with a transformer (Section 11), which makes economical long-distance transmission possible (Section 12). DC also has to be transmitted at high voltage for efficiency, and in the age of power electronics high-voltage DC links are used for very long lines; but AC remains the universal choice for distribution.

---

## 2. Mean and RMS Values

### 2.1 Mean value
The average of $i=I_0\sin\omega t$ over a full cycle is

$$\langle i\rangle=\frac1T\int_0^T I_0\sin\omega t\,dt=\frac{I_0}{\omega T}\big[-\cos\omega t\big]_0^T=0 ,$$

because the positive and negative halves cancel. A moving-coil DC ammeter would read zero on an AC line. For this reason the *half-cycle mean* is sometimes quoted:

$$\langle i\rangle_{\text{half}}=\frac{2}{T}\int_0^{T/2}I_0\sin\omega t\,dt=\frac{2I_0}{\omega T}\Big[-\cos\omega t\Big]_0^{T/2}=\frac{2I_0}{\omega T}\cdot 2=\frac{2I_0}{\pi}\approx0.637\,I_0 .$$

(using $\omega T=2\pi$.) This is the value a rectifier-type meter reads.

### 2.2 RMS value
What matters for heating is the *square* of the current, which is never negative. We define the **rms value** $I_{\text{rms}}$ as the DC current that would deliver the same average power to a resistor:

$$I_{\text{rms}}^2R=\langle i^2R\rangle\ \Rightarrow\ I_{\text{rms}}=\sqrt{\langle i^2\rangle}.$$

Using $\sin^2\theta=\tfrac12(1-\cos2\theta)$,

$$\langle i^2\rangle=\frac1T\int_0^T I_0^2\sin^2\omega t\,dt=\frac{I_0^2}{2T}\int_0^T(1-\cos2\omega t)\,dt=\frac{I_0^2}{2},$$

since the integral of $\cos 2\omega t$ over two full periods vanishes. Hence

$$\boxed{I_{\text{rms}}=\frac{I_0}{\sqrt2}\approx0.707\,I_0,\qquad V_{\text{rms}}=\frac{V_0}{\sqrt2}}$$

**Why it works.** $\sin^2$ oscillates symmetrically about $\tfrac12$ between 0 and 1, so its average is exactly $\tfrac12$. The "230 V" printed on an appliance in Europe is an rms value; the peak is $230\sqrt2=325$ V. AC meters and household specifications use rms unless stated otherwise.

**Other waveforms.** The factor $1/\sqrt2$ is special to a sine. A square wave of amplitude $I_0$ has $I_{\text{rms}}=I_0$; a symmetric triangle wave has $I_0/\sqrt3$; a half-wave rectified sine has $I_{\text{rms}}=I_0/2$ (Example 2). In general just compute $\sqrt{\langle i^2\rangle}$.

---

## 3. Phasors

Adding sinusoids with different phases using trigonometric identities is tedious. A **phasor** turns the problem into vector addition.

Represent $i=I_0\sin(\omega t-\varphi)$ by an arrow of length $I_0$ that rotates counter-clockwise at angular speed $\omega$. The *projection* of the arrow onto the vertical axis at any moment is the instantaneous value. The arrow's angle with a reference direction is the phase. Because all quantities in one circuit rotate at the same $\omega$, their relative orientation is frozen and we can draw them as a static diagram "at $t=0$".

Rules:
1. Draw phasors with lengths equal to amplitudes (or all rms values, consistently).
2. A phasor that is *ahead* in phase is drawn rotated counter-clockwise from the reference.
3. The sum of two sinusoids of the same frequency is the sinusoid represented by the vector sum.

If two voltages with amplitudes $V_1,V_2$ differ in phase by $90^\circ$, the sum has amplitude $\sqrt{V_1^2+V_2^2}$ and phase $\arctan(V_2/V_1)$ from the first. That is the engine of everything that follows.

---

## 4. Pure R, L and C in an AC Circuit

Apply $v=V_0\sin\omega t$ to each element in turn.

### 4.1 Resistor
$$i=\frac vR=\frac{V_0}{R}\sin\omega t.$$
Current and voltage are **in phase**. The ratio $V_0/I_0=R$ is independent of frequency (for ideal resistors).

### 4.2 Inductor
For an ideal inductor $v = L\,di/dt$. Hence
$$\frac{di}{dt}=\frac{V_0}{L}\sin\omega t\ \Rightarrow\ i=-\frac{V_0}{\omega L}\cos\omega t=\frac{V_0}{\omega L}\sin\!\Big(\omega t-\frac\pi2\Big).$$
The current **lags the voltage by $90^\circ$**. The amplitude ratio defines the **inductive reactance**
$$\boxed{X_L=\omega L=2\pi fL}\qquad(\text{unit: ohm}).$$
*Why it works:* the faster the current changes, the larger the back-emf $L\,di/dt$ opposing it, so a higher frequency means more opposition. At $f=0$ (DC) an ideal inductor is a short circuit; at high $f$ it chokes the current.

### 4.3 Capacitor
Charge $q=Cv$, so $i=dq/dt=C\,dv/dt$:
$$i=\omega CV_0\cos\omega t=\frac{V_0}{1/\omega C}\sin\!\Big(\omega t+\frac\pi2\Big).$$
The current **leads the voltage by $90^\circ$**. The **capacitive reactance** is
$$\boxed{X_C=\frac1{\omega C}=\frac{1}{2\pi fC}.}$$
*Why it works:* a capacitor passes current only while its charge changes; a faster alternation means more charge shuttling per second. At DC ($f\to0$) $X_C\to\infty$: a capacitor blocks DC and passes high frequencies.

A mnemonic: **"CIVIL"**: in a **C**apacitor **I** leads **V**; in an inductor ($L$) **V** leads **I**.

| Element | Reactance/resistance | Phase of $i$ relative to $v$ | Frequency dependence |
|---|---|---|---|
| R | $R$ | 0 | none |
| L | $\omega L$ | lags by $90^\circ$ | grows with $f$ |
| C | $1/\omega C$ | leads by $90^\circ$ | falls with $f$ |

**Power in a pure L or C.** For an inductor, $p=vi=-\dfrac{V_0^2}{\omega L}\sin\omega t\cos\omega t=-\dfrac{V_0^2}{2\omega L}\sin2\omega t$, which averages to zero over a cycle. Energy flows into the field and then back to the source, with no net absorption. The same holds for an ideal capacitor.

---

## 5. The Series LCR Circuit

Connect $R$, $L$ and $C$ in series to $v=V_0\sin\omega t$. The same current flows through all three:
$$i=I_0\sin(\omega t-\varphi).$$

Kirchhoff's loop rule gives
$$L\frac{di}{dt}+Ri+\frac qC=V_0\sin\omega t. \tag{5.1}$$

**Phasor solution.** Take the current phasor as reference. The voltage phasors across the elements are:
- $V_R=I_0R$, in phase with $i$;
- $V_L=I_0X_L$, leading $i$ by $90^\circ$;
- $V_C=I_0X_C$, lagging $i$ by $90^\circ$.

$V_L$ and $V_C$ are opposite in direction, so their sum is $I_0(X_L-X_C)$ perpendicular to $V_R$. By Kirchhoff's rule the source voltage phasor is the vector sum:

$$V_0^2=V_R^2+(V_L-V_C)^2=I_0^2\left[R^2+(X_L-X_C)^2\right].$$

![Voltage phasor diagram for a series LCR circuit](assets/ch030-phasors-lcr.svg)

Define the **impedance**
$$\boxed{Z=\sqrt{R^2+\left(\omega L-\frac1{\omega C}\right)^2}},\qquad I_0=\frac{V_0}{Z}$$
and the phase angle
$$\boxed{\tan\varphi=\frac{X_L-X_C}{R}=\frac{\omega L-1/\omega C}{R}}$$
by which the *voltage leads the current* (so $i=I_0\sin(\omega t-\varphi)$).

- If $X_L>X_C$ (high frequency): $\varphi>0$, the circuit is **inductive**, current lags.
- If $X_C>X_L$ (low frequency): $\varphi<0$, the circuit is **capacitive**, current leads.
- If $X_L=X_C$: $\varphi=0$ and $Z=R$, **resonance**.

**Check by direct substitution.** Try $i=I_0\sin(\omega t-\varphi)$ in (5.1) with $q=-\dfrac{I_0}{\omega}\cos(\omega t-\varphi)$. The left side becomes $I_0[\,\omega L\cos(\omega t-\varphi)+R\sin(\omega t-\varphi)-\tfrac1{\omega C}\cos(\omega t-\varphi)]=I_0[R\sin\theta+(X_L-X_C)\cos\theta]$ with $\theta=\omega t-\varphi$. Writing this as $I_0Z\sin(\theta+\varphi)$ where $\cos\varphi=R/Z$, $\sin\varphi=(X_L-X_C)/Z$ gives $I_0Z\sin\omega t=V_0\sin\omega t$. ✓.

**Special cases.** Set $C\to\infty$ ($X_C=0$) to get the RL circuit: $Z=\sqrt{R^2+\omega^2L^2}$, $\tan\varphi=\omega L/R$. Set $L=0$ for the RC circuit: $Z=\sqrt{R^2+1/\omega^2C^2}$, $\tan\varphi=-1/\omega RC$.

**Note.** The individual voltages $V_L$ and $V_C$ can *exceed* the source voltage, since they partly cancel. This is not a violation of energy conservation: no energy is being created, it is stored and exchanged.

---

## 6. Resonance, Bandwidth and the Quality Factor

### 6.1 Resonance
$I_0=V_0/Z$ is largest when $Z$ is smallest, i.e. when $X_L=X_C$:
$$\omega_0L=\frac1{\omega_0C}\ \Rightarrow\ \boxed{\omega_0=\frac1{\sqrt{LC}},\quad f_0=\frac{1}{2\pi\sqrt{LC}}}.$$
At resonance $Z=R$, $I_0=V_0/R$, $\varphi=0$, and the source voltage and current are in phase (power factor 1). The voltages across L and C are equal and opposite:
$$V_{L}=V_{C}=\frac{V_0}{R}\,\omega_0L=Q\,V_0 .$$

*Physical picture:* at $\omega_0$ the source "pushes" in step with the natural LC oscillation (Section 9), like pushing a swing at its natural frequency. Energy that the source supplies only has to replace what the resistor dissipates.

![Resonance curves of a series LCR circuit for two values of Q](assets/ch030-resonance.svg)

### 6.2 Half-power points and bandwidth
Power is proportional to $I^2$, so the power falls to half its peak value when $I=I_{\max}/\sqrt2$, i.e. when $Z=\sqrt2R$, i.e. when $\lvert X_L-X_C\rvert=R$. So the half-power angular frequencies satisfy
$$\omega L-\frac1{\omega C}=\pm R.$$
Multiplying by $\omega/L$: $\omega^2\mp\dfrac RL\omega-\dfrac1{LC}=0$. The positive roots are
$$\omega_{2}=\frac{R}{2L}+\sqrt{\frac{R^2}{4L^2}+\omega_0^2},\qquad \omega_1=-\frac{R}{2L}+\sqrt{\frac{R^2}{4L^2}+\omega_0^2}.$$
Therefore
$$\boxed{\Delta\omega=\omega_2-\omega_1=\frac RL,\qquad \omega_1\omega_2=\omega_0^2.}$$
This is *exact*, with no small-$R$ approximation. In hertz, $\Delta f=R/2\pi L$.

### 6.3 Quality factor
The **quality factor** measures sharpness of resonance:
$$\boxed{Q=\frac{\omega_0}{\Delta\omega}=\frac{\omega_0L}{R}=\frac1{\omega_0CR}=\frac1R\sqrt{\frac LC}.}$$
A large $Q$ (small $R$) gives a narrow, tall resonance peak, which is what a radio tuner needs to select one station from its neighbours. A small $Q$ gives a broad response.

**Energy interpretation.** At resonance the peak energy stored is $U=\tfrac12LI_0^2$ (it swaps between inductor and capacitor), and the energy dissipated per cycle is $\tfrac12I_0^2R\,T=\tfrac12I_0^2R\,\dfrac{2\pi}{\omega_0}$. Then
$$2\pi\frac{U_{\text{stored}}}{\text{energy lost per cycle}}=2\pi\frac{\tfrac12LI_0^2}{\tfrac12I_0^2R\,2\pi/\omega_0}=\frac{\omega_0L}{R}=Q.$$
So $Q$ is also $2\pi$ times the stored-to-lost energy ratio per cycle. A high-$Q$ circuit loses only a tiny fraction of its energy each cycle. The same definition applies to any oscillator, such as a tuning fork or an atomic transition.

**Example (radio).** An AM tuner with $L=240\ \mu\text{H}$ is tuned to $f_0=1.0\ \text{MHz}$ with a variable capacitor. Then $C=1/(\omega_0^2L)=106\ \text{pF}$. With $Q=100$, $\Delta f=f_0/Q=10$ kHz, matching the spacing of AM stations.

---

## 7. Power in AC Circuits and the Power Factor

Let $v=V_0\sin\omega t$ and $i=I_0\sin(\omega t-\varphi)$. The instantaneous power delivered by the source is
$$p=vi=V_0I_0\sin\omega t\sin(\omega t-\varphi)=\tfrac12V_0I_0\big[\cos\varphi-\cos(2\omega t-\varphi)\big].$$
The second term oscillates at $2\omega$ and averages to zero. Hence
$$\boxed{P_{\text{av}}=\tfrac12V_0I_0\cos\varphi=V_{\text{rms}}I_{\text{rms}}\cos\varphi}$$
where $\cos\varphi$ is the **power factor**. From the phasor diagram, $\cos\varphi=R/Z$, so
$$P_{\text{av}}=I_{\text{rms}}^2R:$$
only the resistor dissipates power. Inductors and capacitors store and return energy.

- At $\varphi=0$ (pure resistor or resonance) the power factor is 1.
- At $\varphi=\pm90^\circ$ (pure L or C) it is 0: **wattless current**. The current is large but it does no net work.

Engineers define the *apparent power* $S=V_{\text{rms}}I_{\text{rms}}$ (volt-amperes), the real power $P=S\cos\varphi$ and the reactive power $Q_r=S\sin\varphi$ (VAR), with $S^2=P^2+Q_r^2$.

**Why the power factor matters.** To deliver a given real power $P$ at a given voltage, the line current is $I=P/(V\cos\varphi)$. A low power factor requires a larger current, and the heating loss in the cables grows as $I^2$. Factories with induction motors (inductive loads) therefore connect capacitors in parallel to supply the reactive current locally and raise the power factor toward 1 (Example 8).

---

## 8. Parallel Circuits (brief)

For elements in parallel, the *voltage* is common and the currents add as phasors. For a parallel combination of an ideal inductor and ideal capacitor,
$$I_0=V_0\left\lvert\omega C-\frac1{\omega L}\right\rvert .$$
At $\omega_0=1/\sqrt{LC}$ the two branch currents are equal and opposite (the inductor current lags by $90^\circ$ and the capacitor current leads by $90^\circ$), and the line current is zero: the parallel combination has *infinite* impedance. This "anti-resonance" or tank circuit is used to reject a chosen frequency; contrast it with the series circuit, which has minimum impedance at resonance.

---

## 9. Free LC Oscillations

Charge a capacitor $C$ to $q_0$ and connect it across an inductor $L$ (with no resistance and no source). Kirchhoff's rule gives $\dfrac qC+L\dfrac{di}{dt}=0$ and $i=\dfrac{dq}{dt}$ (the sign of $i$ is only a convention),

$$L\frac{d^2q}{dt^2}+\frac qC=0\ \Rightarrow\ \frac{d^2q}{dt^2}=-\omega_0^2q,\qquad \omega_0=\frac1{\sqrt{LC}}.$$

This is exactly simple harmonic motion. The solution is
$$q=q_0\cos\omega_0t,\qquad i=\frac{dq}{dt}=-\omega_0q_0\sin\omega_0t.$$

The energy is
$$U=\underbrace{\frac{q^2}{2C}}_{\text{electric}}+\underbrace{\tfrac12Li^2}_{\text{magnetic}}=\frac{q_0^2}{2C}\cos^2\omega_0t+\tfrac12L\omega_0^2q_0^2\sin^2\omega_0t=\frac{q_0^2}{2C}.$$
(using $L\omega_0^2=1/C$), constant in time. The analogy with a mass–spring system is complete:

| Mechanical | Electrical |
|---|---|
| displacement $x$ | charge $q$ |
| velocity $v$ | current $i$ |
| mass $m$ | inductance $L$ |
| spring constant $k$ | $1/C$ |
| kinetic energy $\tfrac12mv^2$ | $\tfrac12Li^2$ |
| potential energy $\tfrac12kx^2$ | $q^2/2C$ |
| damping constant $b$ | resistance $R$ |
| $\omega_0=\sqrt{k/m}$ | $\omega_0=1/\sqrt{LC}$ |

**Damped oscillations.** With a resistance $R$ in the loop, $L\ddot q+R\dot q+q/C=0$. For small $R$ the solution is
$$q=q_0e^{-Rt/2L}\cos\omega't,\qquad \omega'=\sqrt{\frac1{LC}-\frac{R^2}{4L^2}}.$$
The amplitude decays exponentially with time constant $2L/R$; the energy (proportional to amplitude²) decays with time constant $L/R$. If $R>2\sqrt{L/C}$ the circuit is overdamped and does not oscillate (Level C problem 4).

**Radio and radiation.** An LC circuit with a loop antenna radiates electromagnetic waves at $f_0$: this is the way early transmitters worked. See [Chapter 31](031-em-waves.md).

---

## 10. AC Sources and Non-sinusoidal Waveforms

Real mains is nearly sinusoidal, but rectifiers, dimmers and switching power supplies produce distorted waveforms. By Fourier's theorem any periodic waveform is a sum of sinusoids at $f,2f,3f,\ldots$ (harmonics). Because the average power of two different frequencies adds without cross terms ($\langle\sin\omega_1t\sin\omega_2t\rangle=0$), the rms value of the sum is
$$I_{\text{rms}}^2=I_{1,\text{rms}}^2+I_{2,\text{rms}}^2+\cdots$$
This is why harmonics heat transformers and neutral wires even when the fundamental current is small.

---

## 11. The Transformer

A transformer changes the amplitude of an alternating voltage. It consists of two coils (primary with $N_p$ turns and secondary with $N_s$ turns) wound on a common **laminated soft-iron core** that guides almost all the magnetic flux through both coils.

![An ideal transformer](assets/ch030-transformer.svg)

**Ideal transformer** (no flux leakage, no resistance, no losses). The primary is connected to an AC source. The varying flux $\Phi$ in the core induces an emf in each turn of both coils equal to $-d\Phi/dt$. Hence
$$v_p=-N_p\frac{d\Phi}{dt},\qquad v_s=-N_s\frac{d\Phi}{dt}\ \Rightarrow\ \boxed{\frac{V_s}{V_p}=\frac{N_s}{N_p}}.$$

Energy conservation (no losses): $V_pI_p=V_sI_s$, so
$$\frac{I_s}{I_p}=\frac{N_p}{N_s}.$$

- $N_s>N_p$: **step-up** transformer; voltage increases, current decreases.
- $N_s<N_p$: **step-down** transformer; voltage decreases, current increases.

A transformer cannot create energy: it raises the voltage only by lowering the current.

**Load reflected to the primary.** If the secondary is loaded by $R_L$, then $V_s=I_sR_L$ and, with $k=N_p/N_s$, the source "sees" an effective resistance
$$R_{\text{eff}}=\frac{V_p}{I_p}=\frac{kV_s}{I_s/k}=k^2R_L .$$
This is used for **impedance matching**, for example between an audio amplifier and a loudspeaker (Level C problem 5).

**Real transformers.** Efficiency is $\eta=P_{\text{out}}/P_{\text{in}}$ and is typically 95–99%. The losses and their remedies are:

| Loss | Cause | Reduction |
|---|---|---|
| Copper loss ($I^2R$) | resistance of windings | thick wire |
| Eddy-current loss | induced currents circulating in the core | laminated (insulated thin sheets) core |
| Hysteresis loss | repeated magnetisation reversal of the core | soft iron or silicon steel with narrow hysteresis loop |
| Flux leakage | not all flux links both coils | coils wound one over the other on a closed core |
| Humming (magnetostriction) | vibration of the core | tight clamping |

A DC voltage applied to the primary gives no steady changing flux and hence no secondary voltage (and may burn out the primary, whose resistance is low).

---

## 12. Power Transmission

A power station delivers power $P$ through lines of total resistance $R_\ell$. If the transmission voltage is $V$ and the power factor 1, the line current is $I=P/V$ and the power wasted as heat in the lines is
$$P_{\text{loss}}=I^2R_\ell=\frac{P^2R_\ell}{V^2}.$$
The fractional loss $P_{\text{loss}}/P=PR_\ell/V^2$ falls as $1/V^2$: **doubling the voltage cuts the loss to a quarter**. That is why a generator's output (about 20 kV) is stepped up to 132–765 kV for transmission, then stepped down at substations to 11 kV, and finally to 230 V (or 120 V) at the consumer.

*Why high voltage is not unlimited.* Higher voltages require bigger insulators, taller towers, and cause corona discharge, so the choice of voltage is an economic compromise.

Note that the voltage that matters in the loss formula is the *line* voltage, not the voltage drop along the wires, which is $IR_\ell$.

---

## Worked Examples

### Example 1 — Mains voltage

**Given:**
- $V_{\text{rms}} = 230\ \text{V}$
- $f = 50\ \text{Hz}$

**Find:**
- peak voltage $V_0$
- angular frequency $\omega$
- the equation for $v(t)$

**Solution:**

**Step 1 — Peak voltage.** The peak is $\sqrt2$ times the rms value.

$$V_0 = \sqrt2\,V_{\text{rms}} = 1.414 \times 230\ \text{V} = 325\ \text{V}$$

**Step 2 — Angular frequency and period.**

$$\omega = 2\pi f = 2\pi \times 50\ \text{s}^{-1} = 314\ \text{rad/s}$$

$$T = \frac1f = 20\ \text{ms}$$

**Check:** the instantaneous value reaches $\pm325$ V, more than the 230 V label, which is right since 230 V is an rms (heating-equivalent) value ✓

**Answer:** $V_0 = 325$ V, $\omega = 314$ rad/s, $v = 325\sin(314t)$ V.

### Example 2 — RMS of a half-wave rectified current (calculus)

**Given:**
- $i = I_0\sin\omega t$ for $0 < t < T/2$
- $i = 0$ for $T/2 < t < T$

**Find:** $I_{\text{rms}}$ and the mean current.

**Solution:**

**Step 1 — Mean square over one full period.** The current is zero in the second half-cycle.

$$\langle i^2\rangle = \frac1T\int_0^{T/2} I_0^2\sin^2\omega t\,dt$$

**Step 2 — Evaluate the integral.** Use $\int_0^{T/2}\sin^2\omega t\,dt = T/4$.

$$\langle i^2\rangle = \frac{I_0^2}{T}\cdot\frac T4 = \frac{I_0^2}{4}$$

**Step 3 — Take the square root.**

$$I_{\text{rms}} = \frac{I_0}{2}$$

**Step 4 — Mean value.**

$$\langle i\rangle = \frac1T\int_0^{T/2} I_0\sin\omega t\,dt = \frac{I_0}{\pi}$$

**Check:** $I_{\text{rms}} = 0.5I_0$ is less than the full-wave $0.707I_0$ since the current is zero half the time, and the mean square (0.25) is half of the full-wave value 0.5 ✓

**Answer:** $I_{\text{rms}} = I_0/2$, mean $= I_0/\pi$.

### Example 3 — A rotating-coil generator

**Given:**
- $N = 200$ turns
- $A = 0.050\ \text{m}^2$
- $B = 0.20\ \text{T}$
- $f = 50$ Hz

**Find:** peak and rms emf.

**Solution:**

**Step 1 — Angular speed.**

$$\omega = 2\pi \times 50 = 314.2\ \text{rad/s}$$

**Step 2 — Peak emf.**

$$\varepsilon_0 = NBA\omega = 200 \times 0.20\ \text{T} \times 0.050\ \text{m}^2 \times 314.2\ \text{s}^{-1} = 628\ \text{V}$$

**Step 3 — rms emf.**

$$\varepsilon_{\text{rms}} = \frac{628}{\sqrt2} = 444\ \text{V}$$

**Check units:** T·m²/s = Wb/s = V ✓

**Answer:** $\varepsilon_0 = 628$ V, $\varepsilon_{\text{rms}} = 444$ V.

### Example 4 — Inductor on AC

**Given:**
- $L = 0.10$ H
- $V_{\text{rms}} = 120$ V
- $f = 50$ Hz

**Find:** $X_L$, $I_{\text{rms}}$, $I_0$.

**Solution:**

**Step 1 — Inductive reactance.**

$$X_L = 2\pi fL = 2\pi(50)(0.10) = 31.4\ \Omega$$

**Step 2 — rms current.**

$$I_{\text{rms}} = \frac{V_{\text{rms}}}{X_L} = \frac{120\ \text{V}}{31.4\ \Omega} = 3.82\ \text{A}$$

**Step 3 — Peak current.**

$$I_0 = \sqrt2 \times 3.82 = 5.40\ \text{A}$$

**Check:** the current lags the voltage by $90^\circ$. An ideal coil on DC would draw unlimited current; a real coil's winding resistance limits it ✓

**Answer:** $X_L = 31.4\ \Omega$, $I_{\text{rms}} = 3.82$ A, $I_0 = 5.40$ A.

### Example 5 — Capacitor on AC

**Given:**
- $C = 20\ \mu\text{F}$
- $V_{\text{rms}} = 230$ V
- $f = 50$ Hz

**Find:** $X_C$ and $I_{\text{rms}}$.

**Solution:**

**Step 1 — Capacitive reactance.**

$$X_C = \frac{1}{2\pi(50)(20\times10^{-6})} = 159\ \Omega$$

**Step 2 — rms current.**

$$I_{\text{rms}} = \frac{230}{159} = 1.45\ \text{A}$$

**Check:** the current leads the voltage by $90^\circ$, so the average power is zero ✓

**Answer:** $X_C = 159\ \Omega$, $I_{\text{rms}} = 1.45$ A (leading).

### Example 6 — Series LCR circuit

**Given:**
- $R = 40\ \Omega$
- $L = 0.20$ H
- $C = 25\ \mu\text{F}$
- source: 230 V rms at 50 Hz

**Find:** $Z$, $I_{\text{rms}}$, $\varphi$, power.

**Solution:**

**Step 1 — Reactances.**

$$X_L = \omega L = 314.16 \times 0.20 = 62.8\ \Omega$$

$$X_C = \frac{1}{314.16 \times 25\times10^{-6}} = 127.3\ \Omega$$

$$X = X_L - X_C = -64.5\ \Omega$$

**Step 2 — Impedance.**

$$Z = \sqrt{40^2 + 64.5^2} = 75.9\ \Omega$$

**Step 3 — Current.**

$$I_{\text{rms}} = \frac{230}{75.9} = 3.03\ \text{A}$$

**Step 4 — Phase angle and power factor.** The net reactance is capacitive, so the current leads.

$$\tan\varphi = \frac{-64.5}{40} \quad\Rightarrow\quad \varphi = -58.2^\circ$$

$$\cos\varphi = \frac{40}{75.9} = 0.527$$

**Step 5 — Average power.**

$$P = I_{\text{rms}}^2R = (3.03)^2(40) = 367\ \text{W}$$

**Check:** $VI\cos\varphi = 230 \times 3.03 \times 0.527 = 367$ W ✓

**Answer:** $Z = 75.9\ \Omega$, $I_{\text{rms}} = 3.03$ A, $\varphi = -58.2^\circ$ (capacitive), $P = 367$ W.

### Example 7 — Resonance and Q

**Given:**
- $L = 0.20$ H
- $C = 25\ \mu\text{F}$
- $R = 40\ \Omega$
- source: 230 V rms

**Find:** $f_0$, $Q$, bandwidth $\Delta f$, current and inductor voltage at resonance.

**Solution:**

**Step 1 — Resonant frequency.**

$$f_0 = \frac{1}{2\pi\sqrt{0.20 \times 25\times10^{-6}}} = 71.2\ \text{Hz}$$

**Step 2 — Quality factor.** Here $\omega_0 = 447$ rad/s.

$$Q = \frac{\omega_0 L}{R} = \frac{(447\ \text{rad/s})(0.20\ \text{H})}{40\ \Omega} = 2.24$$

**Step 3 — Bandwidth.**

$$\Delta f = \frac{R}{2\pi L} = \frac{40}{2\pi \times 0.20} = 31.8\ \text{Hz}$$

**Step 4 — Current at resonance.** Only $R$ limits it.

$$I_{\text{rms}} = \frac{230}{40} = 5.75\ \text{A}$$

**Step 5 — Voltage across the inductor.**

$$V_{L,\text{rms}} = I_{\text{rms}}\,\omega_0 L = 5.75 \times 89.4 = 514\ \text{V}$$

**Check:** this is more than twice the supply and equals $QV = 2.24 \times 230 = 514$ V ✓

**Answer:** $f_0 = 71.2$ Hz, $Q = 2.24$, $\Delta f = 31.8$ Hz, $I = 5.75$ A, $V_L = 514$ V.

### Example 8 — Power-factor correction

**Given:**
- motor power $P = 2.00$ kW at 230 V rms, 50 Hz
- power factor 0.60 lagging

**Find:** the parallel capacitor $C$ that makes the power factor 1.

**Solution:**

**Step 1 — Phase angle.**

$$\tan\varphi = \frac{\sqrt{1-0.6^2}}{0.6} = 1.333$$

**Step 2 — Reactive power to cancel.**

$$Q_r = P\tan\varphi = 2000 \times 1.333 = 2667\ \text{VAR}$$

**Step 3 — Capacitance.** The capacitor must supply $Q_r = V_{\text{rms}}^2\omega C$.

$$C = \frac{2667}{(230)^2(314.16)} = 1.60\times10^{-4}\ \text{F} = 160\ \mu\text{F}$$

**Step 4 — Effect on line current.**

$$I_{\text{before}} = \frac{2000}{230 \times 0.6} = 14.5\ \text{A}$$

$$I_{\text{after}} = \frac{2000}{230} = 8.70\ \text{A}$$

**Check:** line loss falls by the factor $(8.70/14.5)^2 = 0.36$ ✓

**Answer:** $C = 160\ \mu\text{F}$; line current drops from 14.5 A to 8.70 A.

### Example 9 — LC oscillations

**Given:**
- $L = 5.0$ mH
- $C = 2.0\ \mu\text{F}$
- $q_0 = 40\ \mu\text{C}$

**Find:** $\omega_0$, $I_{\max}$, total energy, time for the capacitor to discharge first.

**Solution:**

**Step 1 — Angular frequency.**

$$\omega_0 = \frac{1}{\sqrt{(5\times10^{-3})(2\times10^{-6})}} = 1.0\times10^4\ \text{rad/s}$$

so $f = 1.59$ kHz.

**Step 2 — Maximum current.**

$$I_{\max} = \omega_0 q_0 = (10^4)(40\times10^{-6}) = 0.40\ \text{A}$$

**Step 3 — Total energy.**

$$U = \frac{q_0^2}{2C} = \frac{(40\times10^{-6})^2}{4\times10^{-6}} = 4.0\times10^{-4}\ \text{J}$$

**Step 4 — Time to first discharge.** This is a quarter period.

$$t = \frac T4 = \frac{\pi}{2\omega_0} = 0.157\ \text{ms}$$

**Check:** $\tfrac12 LI_{\max}^2 = \tfrac12(5\times10^{-3})(0.16) = 4.0\times10^{-4}$ J ✓

**Answer:** $\omega_0 = 1.0\times10^4$ rad/s, $I_{\max} = 0.40$ A, $U = 4.0\times10^{-4}$ J, $t = 0.157$ ms.

### Example 10 — Transformer

**Given:**
- output 12 V, 60 W from a 230 V supply
- efficiency 90%

**Find:** turns ratio, input power, primary current.

**Solution:**

**Step 1 — Turns ratio.**

$$\frac{N_s}{N_p} = \frac{12}{230} = 0.0522 \quad(\text{about } 1:19)$$

**Step 2 — Input power.**

$$P_{\text{in}} = \frac{60}{0.90} = 66.7\ \text{W}$$

**Step 3 — Primary current.**

$$I_p = \frac{66.7}{230} = 0.290\ \text{A}$$

**Step 4 — Secondary current and heat loss.**

$$I_s = \frac{60}{12} = 5.0\ \text{A}$$

$$P_{\text{heat}} = 66.7 - 60 = 6.7\ \text{W}$$

**Check:** $I_p/I_s = 0.290/5.0 = 0.058$, close to $N_s/N_p$ (the small difference is the 10% loss) ✓

**Answer:** $N_s/N_p = 0.0522$, $P_{\text{in}} = 66.7$ W, $I_p = 0.290$ A.

### Example 11 — Why transmit at high voltage?

**Given:**
- delivered power 100 kW at power factor 1
- line resistance $R = 5.0\ \Omega$

**Find:** the line loss at 2.0 kV and at 20 kV.

**Solution:**

**Step 1 — Transmission at 2.0 kV.**

$$I = \frac{100\ \text{kW}}{2.0\ \text{kV}} = 50\ \text{A}$$

$$P_{\text{loss}} = 50^2 \times 5 = 12.5\ \text{kW} \quad(12.5\%)$$

**Step 2 — Transmission at 20 kV.**

$$I = 5.0\ \text{A}$$

$$P_{\text{loss}} = 5.0^2 \times 5 = 125\ \text{W} \quad(0.125\%)$$

**Check:** ten times the voltage gives one hundred times less loss ✓

**Answer:** 12.5 kW at 2.0 kV; 125 W at 20 kV.

### Example 12 — Energy exchanged in an ideal inductor (calculus)

**Given:** $i = I_0\sin\omega t$ through an ideal inductor $L$.

**Find:** the instantaneous power and the stored energy.

**Solution:**

**Step 1 — Voltage across the inductor.**

$$v = L\frac{di}{dt} = \omega L I_0\cos\omega t$$

**Step 2 — Instantaneous power.**

$$p = vi = \omega L I_0^2\sin\omega t\cos\omega t = \tfrac12\omega L I_0^2\sin2\omega t$$

**Step 3 — Stored energy.**

$$U = \tfrac12 Li^2 = \tfrac12 L I_0^2\sin^2\omega t$$

**Step 4 — Consistency.** Verify that $dU/dt = Li\,di/dt = p$.

$$\frac{dU}{dt} = \tfrac12 L I_0^2 \cdot 2\sin\omega t\cos\omega t \cdot \omega = \tfrac12\omega L I_0^2\sin2\omega t$$

**Check:** this equals $p$ ✓

**Answer:** $p = \tfrac12\omega L I_0^2\sin2\omega t$; peak stored energy $\tfrac12 LI_0^2$; average power is zero.

---

## Common Mistakes
- Using the peak value where the rms value is required (or vice versa). Meters read rms; amplitudes are rms times $\sqrt2$.
- Thinking an AC ammeter reading zero means no current: the plain average of a sine is zero, but the rms is not.
- Adding $R$, $X_L$ and $X_C$ arithmetically instead of $Z=\sqrt{R^2+(X_L-X_C)^2}$.
- Adding the voltage drops $V_R+V_L+V_C$ arithmetically. They are phasors and are $90^\circ$ apart.
- Getting the sign of the phase wrong. In an inductor the current *lags*; in a capacitor it *leads*; $\varphi$ is the angle by which *voltage leads current*.
- Using $P=VI$ without $\cos\varphi$. Only $P=V_{\text{rms}}I_{\text{rms}}\cos\varphi$ gives the real power.
- Writing $f_0=1/(2\pi LC)$ or $\omega_0=1/LC$; the square root is essential.
- Thinking that a transformer raises power when it raises voltage. It raises voltage and *lowers* current by the same factor.
- Applying a transformer to DC.
- Confusing the transmission *line voltage* with the voltage drop in the wires when computing $I^2R_\ell$ losses.

---

## Practice Sets

### Level A — Basic

1. The peak value of an AC voltage is 311 V. Find its rms value.
2. A current is $i=8\sin(100\pi t)$ A. Find its frequency, period and rms value.
3. Find the inductive reactance of a 0.25 H coil at 400 Hz.
4. Find the capacitive reactance of a 4.7 μF capacitor at 1.0 kHz.
5. A series circuit has $R=30\ \Omega$ and $X_L=40\ \Omega$. Find $Z$, the phase angle, and the current from a 100 V rms source.
6. A transformer has 2000 turns in the primary and 100 in the secondary. Find the secondary voltage when the primary is connected to 240 V rms.
7. Find the resonance frequency of a series circuit with $L=10$ mH and $C=0.10\ \mu\text{F}$.
8. An rms current of 2.0 A flows through a 50 Ω resistor. Find the average power.
9. A circuit draws 4.0 A rms from a 200 V rms line and dissipates 400 W. Find its power factor.
10. Find the angular frequency and frequency of an LC circuit with $L=2.0$ mH and $C=50\ \mu\text{F}$.
11. A sinusoidal current has peak value 5.0 A. What is its mean value over a half cycle?
12. An electric heater rated at 2.0 kW is connected to a 230 V rms supply. Find the rms current and the resistance.

### Level B — Standard

1. An inductive coil has $R=60\ \Omega$ and $L=0.15$ H and is connected to 120 V rms, 50 Hz. Find $Z$, $I_{\text{rms}}$, the phase angle and the average power.
2. A series RC circuit has $R=100\ \Omega$, $C=30\ \mu\text{F}$, source 110 V rms at 60 Hz. Find $Z$, the phase angle, the current and the rms voltage across the capacitor.
3. A series LCR circuit has $R=10\ \Omega$, $L=50$ mH, $C=2.0\ \mu\text{F}$ and an rms supply of 20 V. At resonance, find $f_0$, $I_{\text{rms}}$, $Q$ and the rms voltage across the inductor.
4. A series resonant circuit with $f_0=1000$ Hz has a bandwidth $\Delta f=25$ Hz. Find $Q$, and the resistance if $L=40$ mH.
5. A motor draws 2.0 kW at 230 V rms, 50 Hz, with power factor 0.60 lagging. Calculate the parallel capacitance needed to correct the power factor to unity. Also find the reduction in line current.
6. An ideal step-down transformer converts 11 kV to 230 V for a load of 50 kW. Find the turns ratio and the primary and secondary currents.
7. 50 kW must be sent through a line of total resistance 0.80 Ω. Find the power lost at (a) 400 V and (b) 20 kV, assuming a power factor of 1.
8. An LC circuit has $L=0.50$ H, $C=8.0\ \mu\text{F}$; the capacitor is initially charged to 100 V. Find $\omega_0$, the maximum current and the first time at which the energy is shared equally between L and C.
9. In a series RL circuit the rms voltages across R and L are 80 V and 60 V. Find the supply rms voltage and the power factor.
10. A 500-turn rectangular coil of area 0.020 m² rotates at 1200 rev/min in a field of 0.15 T. Find the frequency, peak emf and rms emf.
11. A current alternates between +3.0 A and −1.0 A, spending equal time at each value (a square wave with offset). Find its mean and rms values.
12. A coil of resistance 5.0 Ω and inductance 40 mH is connected to 10 V DC and then to 10 V rms AC at 50 Hz. Find the current in each case.

### Level C — Challenge

1. For a series LCR circuit show that the two half-power frequencies satisfy $\omega_2-\omega_1=R/L$ and $\omega_1\omega_2=\omega_0^2$. Deduce an expression for the half-power bandwidth in terms of $Q$.
2. **Maximum power transfer.** A source of rms emf $E$ and internal impedance $Z_s=R_s+jX_s$ (i.e. $R_s$ in series with a reactance $X_s$) drives a load with resistance $R$ and reactance $X$. Show that the load power is maximum when $R=R_s$ and $X=-X_s$ and find $P_{\max}$.
3. Show that for a series LCR circuit at resonance, $Q=2\pi\times$ (peak stored energy) / (energy dissipated per cycle). Then find $Q$ for $L=0.10$ H, $C=1.0\ \mu\text{F}$, $R=2.0\ \Omega$ and the time in which the energy of free oscillations decays to $1/e$ of its initial value.
4. Show that $q=q_0e^{-Rt/2L}\big[\cos\omega't+\tfrac{R}{2L\omega'}\sin\omega't\big]$, with $\omega'^2=1/LC-R^2/4L^2$, solves $L\ddot q+R\dot q+q/C=0$ with $q(0)=q_0$ and $\dot q(0)=0$ (for $R\ll\omega'L$ this is the damped cosine quoted in Section 9). Find the condition for oscillation.
5. **Impedance matching.** An amplifier of effective output resistance 800 Ω drives an 8.0 Ω loudspeaker through an ideal transformer with turns ratio $N_p:N_s=k$. Find $k$ for maximum power to the speaker and the fraction of the total power generated by the source that is delivered to the speaker.
6. A series RL circuit is connected at $t=0$ to $v=V_0\sin\omega t$, with $i(0)=0$. Show that $i=\dfrac{V_0}{Z}\big[\sin(\omega t-\varphi)+\sin\varphi\,e^{-Rt/L}\big]$, $\tan\varphi=\omega L/R$. For $R\ll\omega L$ what is the maximum possible first peak, relative to the steady-state amplitude?
7. A high-pass RC filter has output across $R$ ($R=1.5\ \text{k}\Omega$, $C=0.10\ \mu\text{F}$). Show that $V_{\text{out}}/V_{\text{in}}=\dfrac{\omega RC}{\sqrt{1+\omega^2R^2C^2}}$, the cut-off frequency (gain $1/\sqrt2$) is $f_c=1/2\pi RC$, and find the gain at 100 Hz.
8. A generating station supplies power $P$ at power factor $\cos\varphi$ over a line of total resistance $R_\ell$. Find the minimum transmission voltage (rms) such that the line loses at most a fraction $\varepsilon$ of $P$. Evaluate for $P=200$ MW, $R_\ell=10\ \Omega$, $\varepsilon=2\%$, $\cos\varphi=0.9$.

---

## Chapter Summary
- A coil rotating in a uniform field generates $\varepsilon=NBA\omega\sin\omega t$.
- $I_{\text{rms}}=I_0/\sqrt2$ and $V_{\text{rms}}=V_0/\sqrt2$ for sinusoids; the plain mean over a cycle is zero. Heating depends on the rms value.
- Phasors are rotating vectors whose projections give instantaneous values; same-frequency quantities add as vectors.
- $R$: in phase. $L$: $X_L=\omega L$, current lags $90^\circ$. $C$: $X_C=1/\omega C$, current leads $90^\circ$.
- Series LCR: $Z=\sqrt{R^2+(X_L-X_C)^2}$, $\tan\varphi=(X_L-X_C)/R$.
- Resonance at $\omega_0=1/\sqrt{LC}$: $Z=R$, current maximum, $\varphi=0$. $Q=\omega_0L/R=\omega_0/\Delta\omega$, $\Delta\omega=R/L$.
- $P_{\text{av}}=V_{\text{rms}}I_{\text{rms}}\cos\varphi=I_{\text{rms}}^2R$; ideal L and C dissipate no power.
- LC circuit oscillates at $\omega_0$ like a mass on a spring; resistance gives damping with energy decay constant $L/R$.
- An ideal transformer: $V_s/V_p=N_s/N_p=I_p/I_s$; losses are copper, eddy, hysteresis, and flux leakage.
- Transmission loss $=P^2R_\ell/V^2$, so high-voltage transmission saves energy.

---

## Formula Sheet

| Quantity | Formula | Notes |
|---|---|---|
| Generator emf | $\varepsilon=NBA\omega\sin\omega t$ | $N$ turns, area $A$, field $B$ |
| rms (sine) | $I_{\text{rms}}=I_0/\sqrt2$ | same for $V$ |
| Half-cycle mean | $2I_0/\pi$ | |
| General rms | $\sqrt{\langle i^2\rangle}$ | |
| Reactances | $X_L=\omega L,\ X_C=1/\omega C$ | in ohms |
| Impedance | $Z=\sqrt{R^2+(X_L-X_C)^2}$ | series LCR |
| Phase | $\tan\varphi=(X_L-X_C)/R$ | $v$ leads $i$ by $\varphi$ |
| Resonance | $\omega_0=1/\sqrt{LC}$ | $f_0=\omega_0/2\pi$ |
| Bandwidth | $\Delta\omega=R/L$ | half-power points |
| Q factor | $Q=\omega_0L/R=\dfrac1R\sqrt{L/C}$ | $=\omega_0/\Delta\omega$ |
| Average power | $P=V_{\text{rms}}I_{\text{rms}}\cos\varphi$ | $\cos\varphi=R/Z$ |
| LC oscillator | $q=q_0\cos\omega_0t$ | $U=q_0^2/2C$ |
| Damped LCR | $\omega'=\sqrt{1/LC-R^2/4L^2}$ | energy decay time $L/R$ |
| Transformer | $V_s/V_p=N_s/N_p=I_p/I_s$ | ideal |
| Reflected load | $R_{\text{eff}}=(N_p/N_s)^2R_L$ | |
| Line loss | $P_{\text{loss}}=P^2R_\ell/V^2$ | pf = 1 |

---

## Answer Key

### Level A
1. $220$ V (219.9 V).
2. $f=50$ Hz, $T=20$ ms, $I_{\text{rms}}=5.66$ A.
3. $628\ \Omega$.
4. $33.9\ \Omega$.
5. $Z=50\ \Omega$, $\varphi=53.1^\circ$ (current lags), $I=2.0$ A.
6. $12$ V.
7. $5.03$ kHz.
8. $200$ W.
9. $\cos\varphi=400/(200\times4.0)=0.50$.
10. $\omega_0=3162\ \text{rad/s}$, $f_0=503$ Hz.
11. $2I_0/\pi=3.18$ A.
12. $I=8.70$ A; $R=26.5\ \Omega$.

### Level B
1. $X_L=47.1\ \Omega$, $Z=76.3\ \Omega$, $I=1.57$ A, $\varphi=38.1^\circ$ (lagging), $P=148$ W.
2. $X_C=88.4\ \Omega$, $Z=133.5\ \Omega$, $\varphi=-41.5^\circ$ (current leads), $I=0.824$ A, $V_C=72.9$ V.
3. $f_0=503$ Hz ($\omega_0=3162$ rad/s), $I=2.0$ A, $Q=15.8$, $V_L=QV=316$ V.
4. $Q=40$; $R=\omega_0L/Q=6.28\ \Omega$.
5. $C=160\ \mu\text{F}$; current falls from 14.5 A to 8.70 A (reduction of 5.8 A).
6. Turns ratio $N_p:N_s=47.8:1$; $I_p=4.55$ A, $I_s=217$ A.
7. (a) $I=125$ A, loss $=12.5$ kW (25%); (b) $I=2.5$ A, loss $=5.0$ W.
8. $\omega_0=500$ rad/s, $I_{\max}=0.40$ A, $t=\pi/(4\omega_0)=1.57$ ms.
9. $V=100$ V, $\cos\varphi=0.80$.
10. $f=20$ Hz, $\varepsilon_0=188$ V, $\varepsilon_{\text{rms}}=133$ V.
11. Mean $=1.0$ A, rms $=\sqrt5=2.24$ A.
12. DC: 2.0 A; AC: $X_L=12.57\ \Omega$, $Z=13.5\ \Omega$, $I=0.74$ A.

### Level C
- **C1.** $\lvert\omega L-1/\omega C\rvert=R$ gives $\omega_2-\omega_1=R/L$, $\omega_1\omega_2=\omega_0^2$, $\Delta\omega=\omega_0/Q$ (i.e. $\Delta f=f_0/Q$).
  - Set $\lvert\omega L-1/\omega C\rvert=R$.
  - Roots: $\omega_{1,2}=\mp R/2L+\sqrt{R^2/4L^2+\omega_0^2}$.
  - Difference $=R/L$ and product $=\omega_0^2$.
- **C2.** $R=R_s$, $X=-X_s$, $P_{\max}=E^2/(4R_s)$.
  - Total resistance $R_s+R$, total reactance $X_s+X$.
  - $P=\dfrac{E^2R}{(R_s+R)^2+(X_s+X)^2}$.
  - Best $X=-X_s$ (kills the second term in the denominator).
  - Then $dP/dR=0$ gives $R=R_s$.
- **C3.** $Q=158$, $\tau=L/R=0.050$ s.
  - Stored energy $\tfrac12LI_0^2$; lost per cycle $\tfrac12I_0^2R(2\pi/\omega_0)$; ratio gives $Q=\omega_0L/R$.
  - $\omega_0=1/\sqrt{0.10\times10^{-6}}=3162$ rad/s.
  - $Q=3162\times0.10/2.0=158$.
  - Energy decays as $e^{-Rt/L}$, so $\tau=L/R=0.050$ s.
- **C4.** Oscillation requires $R<2\sqrt{L/C}$.
  - Substituting $q=e^{-\gamma t}f(t)$ with $\gamma=R/2L$ gives $\ddot f+\omega'^2f=0$.
  - $\dot q(0)=0$ requires $-\gamma q_0+\omega'B=0$, so $B=\gamma q_0/\omega'$.
  - Then $\gamma/\omega'=R/2L\omega'$, matching the bracket as written ✓.
  - Oscillation requires $\omega'^2>0$.
- **C5.** $k=10$ ($N_p:N_s=10:1$); 50% of the total power reaches the speaker.
  - Reflected resistance $k^2\times8.0\ \Omega=800\ \Omega$ gives $k=10$.
  - At matching, the same current flows in source resistance and load.
  - So exactly 50% is delivered to the speaker (load power $E^2/4R_s$).
- **C6.** First peak approaches $2V_0/Z$ (twice the steady amplitude).
  - Particular solution $(V_0/Z)\sin(\omega t-\varphi)$ plus homogeneous $Ae^{-Rt/L}$.
  - $i(0)=0$ gives $A=(V_0/Z)\sin\varphi$.
  - For $R\ll\omega L$, $\varphi\to90^\circ$; at $t=\pi/\omega$, $i\approx(V_0/Z)[1+1]=2V_0/Z$ (switch-on transient).
- **C7.** $f_c=1.06$ kHz; gain at 100 Hz $=0.0938$.
  - Voltage divider: $V_R=iR$ with $i=V_{\text{in}}/\sqrt{R^2+1/\omega^2C^2}$.
  - $f_c=1/(2\pi\times1.5\times10^3\times10^{-7})=1.06$ kHz.
  - At 100 Hz, $\omega RC=0.0942$, so gain $=0.0938$.
- **C8.** $V_{\min}=\dfrac{1}{\cos\varphi}\sqrt{\dfrac{PR_\ell}{\varepsilon}}=351$ kV.
  - $P_{\text{loss}}=I^2R_\ell$ with $I=P/(V\cos\varphi)$.
  - Require $P^2R_\ell/(V^2\cos^2\varphi)\le\varepsilon P$.
  - $\sqrt{2\times10^8\times10/0.02}=316$ kV.
  - Divide by 0.9: $V_{\min}=351$ kV.
