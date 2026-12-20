# Chapter 15 — Mechanical Waves
*Grade 11*

## Learning Goals
By the end of this chapter you will be able to:
- Distinguish transverse and longitudinal waves and describe a wave by its amplitude, wavelength, frequency, period and speed.
- Write a travelling harmonic wave $y=A\sin(kx\mp\omega t)$ and interpret $k$, $\omega$ and the direction of travel.
- Derive the wave equation and the speed $v=\sqrt{T/\mu}$ of a wave on a string.
- Calculate the energy and power carried by a wave, and relate intensity to amplitude.
- Apply the superposition principle to interference, using path difference and phase difference.
- Derive standing waves and find the normal modes of strings fixed at both ends or at one end.
- Determine the phase change and the reflected and transmitted amplitudes at a boundary.
- Explain beats and compute the beat frequency.

## Key Terms
**wave pulse**, **transverse wave**, **longitudinal wave**, **wavelength**, **wave number**, **angular frequency**, **wave speed**, **wave equation**, **linear mass density**, **intensity**, **superposition principle**, **interference**, **path difference**, **standing wave**, **node**, **antinode**, **harmonic**, **normal mode**, **phase change**, **beats**.

---

## 1. Describing Waves

### 1.1 What a wave is
A **mechanical wave** is a disturbance that travels through a medium while the particles of the medium only oscillate about their equilibrium positions. A wave transfers **energy and momentum, not matter**. It needs a medium with inertia (to carry kinetic energy) and an elastic restoring force (to carry potential energy).

![Transverse and longitudinal waves](assets/ch015-wave-types.svg)

*Figure 1. In a transverse wave the particles move at right angles to the direction of travel; in a longitudinal wave they move parallel to it.*

- **Transverse waves**: particle motion is perpendicular to the direction of propagation (waves on a string, electromagnetic waves). They need the medium to resist shear, so they travel in solids and on stretched strings, not in the bulk of a gas or liquid.
- **Longitudinal waves**: particle motion is parallel to propagation, producing alternating **compressions** (high density) and **rarefactions** (low density). Sound is the main example (Chapter 16); they travel in solids, liquids and gases.

### 1.2 Wave quantities
For a periodic wave:
- **Wavelength** $\lambda$: the distance over which the pattern repeats.
- **Period** $T$ and **frequency** $f=1/T$: set by the source.
- **Wave speed** $v$: the speed at which the pattern moves; set by the **medium**.
Since the pattern advances one wavelength in one period,
$$\boxed{v=f\lambda=\frac{\omega}{k}}$$
with **angular frequency** $\omega=2\pi f$ and **wave number** $k=2\pi/\lambda$. When a wave enters a different medium, $f$ stays the same and $\lambda=v/f$ changes.

### 1.3 The travelling-wave function
Suppose a pulse of fixed shape travels along $+x$ at speed $v$. If its shape at $t=0$ is $y=f(x)$, then at time $t$ it has moved $vt$ to the right, so
$$y(x,t)=f(x-vt).$$
A wave travelling toward $-x$ is $y=f(x+vt)$. For a **harmonic wave** (source undergoing SHM):
$$\boxed{y(x,t)=A\sin(kx-\omega t+\varphi)}\quad(+x),\qquad y=A\sin(kx+\omega t+\varphi)\quad(-x).$$
The sign between $kx$ and $\omega t$ gives the direction: opposite signs mean travel in $+x$. The point of constant phase $kx-\omega t=$ const moves with $dx/dt=\omega/k=v$.

Two different velocities appear and must not be confused:
- the **wave velocity** $v=\omega/k$ (constant, set by the medium), and
- the **particle velocity** $\partial y/\partial t=-\omega A\cos(kx-\omega t)$, whose maximum is $\omega A$ (changes with position and time).

### 1.4 The wave equation
Differentiate $y=f(x-vt)$ twice: $\partial^2y/\partial x^2=f''$ and $\partial^2y/\partial t^2=v^2f''$. Hence every travelling wave satisfies
$$\boxed{\frac{\partial^2y}{\partial x^2}=\frac1{v^2}\frac{\partial^2y}{\partial t^2}}$$
The equation is **linear**: a sum of solutions is again a solution, which is the mathematical origin of the superposition principle.

---

## 2. Waves on a String

### 2.1 Speed of a transverse wave
Consider a string under tension $T$ with **linear mass density** $\mu=m/L$ (kg/m). Take a small element between $x$ and $x+dx$ in a wave of small slope (Figure 2).

![A small element of a string](assets/ch015-string-element.svg)

*Figure 2. Tension acts along the string at both ends of the element; the vertical components give a net force.*

The vertical component of the tension at the right end is $T\sin\theta_2\approx T\,(\partial y/\partial x)_{x+dx}$ and at the left end is $T\sin\theta_1\approx T\,(\partial y/\partial x)_x$ (small angles). The net vertical force is
$$T\left[\left(\frac{\partial y}{\partial x}\right)_{x+dx}-\left(\frac{\partial y}{\partial x}\right)_x\right]=T\frac{\partial^2y}{\partial x^2}dx.$$
The mass of the element is $\mu\,dx$. Newton's second law gives
$$\mu\,dx\frac{\partial^2y}{\partial t^2}=T\frac{\partial^2y}{\partial x^2}dx\;\Rightarrow\;\frac{\partial^2y}{\partial x^2}=\frac\mu T\frac{\partial^2y}{\partial t^2}.$$
Comparing with the wave equation:
$$\boxed{v=\sqrt{\frac T\mu}}$$
The speed depends on the **tension** (the restoring influence) and the **mass per length** (the inertia), and *not* on the frequency or amplitude. Quadrupling the tension doubles the speed. A general pattern: $v=\sqrt{\text{restoring property}/\text{inertial property}}$. For sound in a fluid, $v=\sqrt{B/\rho}$ (bulk modulus over density); in a solid rod, $v=\sqrt{Y/\rho}$.

A quick dimensional check: $[T/\mu]=(\mathrm{kg\,m\,s^{-2}})/(\mathrm{kg\,m^{-1}})=\mathrm{m^2\,s^{-2}}$ ✓.

### 2.2 Energy and power
Each element oscillates in SHM with amplitude $A$ and angular frequency $\omega$, so its total energy is $\tfrac12(\mu\,dx)\omega^2A^2$ (kinetic plus elastic energy; for a travelling wave they are equal at every instant). The **energy per unit length** is
$$\frac{dE}{dx}=\tfrac12\mu\omega^2A^2.$$
The wave advances at speed $v$, so the power transmitted past a point is $P=v\,dE/dx$:
$$\boxed{P=\tfrac12\mu\omega^2A^2v=\tfrac12\sqrt{\mu T}\,\omega^2A^2}$$
Key points: $P\propto A^2$ and $P\propto\omega^2$ (doubling the amplitude or the frequency quadruples the power). The factor $\sqrt{\mu T}=Z$ is the **impedance** of the string.

For waves spreading in three dimensions, the **intensity** $I$ (power per unit area) obeys $I\propto A^2$. From a point source of power $P$ in an isotropic medium, $I=P/4\pi r^2$, so the amplitude falls as $1/r$.

---

## 3. Superposition and Interference

### 3.1 The principle
When two or more waves overlap in a linear medium, the resulting displacement is the **sum** of the individual displacements:
$$y=y_1+y_2+\cdots$$
After passing through each other the waves emerge unchanged. This is true for small amplitudes (the linear regime).

### 3.2 Interference of two harmonic waves
Two waves of equal frequency, with amplitudes $A_1$ and $A_2$ and a **phase difference** $\delta$ at the point of observation, give a resultant of the same frequency with amplitude
$$A=\sqrt{A_1^2+A_2^2+2A_1A_2\cos\delta}$$
(the phasor addition of Chapter 14). For two sources oscillating in phase, the phase difference at a point is set by the **path difference** $\Delta r=r_2-r_1$:
$$\delta=\frac{2\pi}{\lambda}\Delta r.$$
- **Constructive interference** ($\delta=2\pi m$): $\Delta r=m\lambda$, $A=A_1+A_2$.
- **Destructive interference** ($\delta=(2m+1)\pi$): $\Delta r=(m+\tfrac12)\lambda$, $A=\lvert A_1-A_2\rvert$.
Since $I\propto A^2$, equal waves give $4I_0$ at the maxima ($A=2A_1$) and $0$ at the minima. Energy is not destroyed; it is redistributed from the minima to the maxima.

A pair of **coherent** sources (constant phase relation, same frequency) is needed for a stable interference pattern.

---

## 4. Reflection and Transmission

### 4.1 Boundary conditions
At a junction between two strings (light string 1, heavy string 2, same tension $T$; speeds $v_1$, $v_2$) two conditions hold at the joint: the **displacement is continuous**, and the **slope is continuous** (otherwise the massless knot would feel an infinite net force). For an incident pulse $f(t-x/v_1)$ arriving from the left at $x=0$, with reflected $g(t+x/v_1)$ and transmitted $h(t-x/v_2)$:
$$f+g=h,\qquad -\frac{f'}{v_1}+\frac{g'}{v_1}=-\frac{h'}{v_2}.$$
Solving these gives the amplitude ratios
$$\boxed{\frac{y_r}{y_i}=\frac{v_2-v_1}{v_2+v_1},\qquad\frac{y_t}{y_i}=\frac{2v_2}{v_1+v_2}}$$
- If $v_2<v_1$ (the second string is heavier), the reflected pulse is **inverted** (phase change of $\pi$) and the transmitted pulse is upright with smaller speed.
- If $v_2>v_1$ (lighter), the reflection is **upright**.
- A **fixed end** ($v_2\to0$, an infinitely heavy string): $y_r/y_i=-1$ — total reflection with inversion.
- A **free end** ($v_2\to\infty$, a massless ring on a frictionless rod): $y_r/y_i=+1$ — total reflection, no inversion.

Energy check: reflected power fraction $=(y_r/y_i)^2$ and transmitted fraction $=(Z_2/Z_1)(y_t/y_i)^2$; they add to one.

### 4.2 Reflection of other waves
The same principles hold for other waves: a sound wave reflects from a closed end of a pipe without a pressure inversion, and from an open end with a phase reversal of pressure (Chapter 16).

---

## 5. Standing Waves

### 5.1 Formation
When a wave and its reflection (equal amplitude, travelling in opposite directions) overlap,
$$y=A\sin(kx-\omega t)+A\sin(kx+\omega t)=\boxed{2A\sin kx\cos\omega t}.$$
Every point oscillates in SHM at the same $\omega$, in phase or antiphase, with an amplitude $2A\lvert\sin kx\rvert$ that varies with position; nothing travels along the string.
- **Nodes** (zero amplitude) at $kx=n\pi$, i.e. $x=n\lambda/2$.
- **Antinodes** (amplitude $2A$) at $kx=(n+\tfrac12)\pi$, i.e. $x=(n+\tfrac12)\lambda/2$.
- Adjacent nodes (or antinodes) are separated by $\lambda/2$.
- Between two successive nodes all points move in phase; points on opposite sides of a node move in antiphase.
- There is no net energy flow: the energy sloshes between kinetic (at the moment the string is straight) and elastic (at maximum displacement).

### 5.2 Normal modes of a string fixed at both ends
Fixed ends must be nodes, so $kL=n\pi$, so
$$\lambda_n=\frac{2L}{n},\qquad\boxed{f_n=n\frac{v}{2L}=nf_1,\quad n=1,2,3,\dots}$$
The set of **harmonics** are multiples of the fundamental $f_1=v/2L=\frac1{2L}\sqrt{T/\mu}$. These explain how a guitarist changes pitch: shortening $L$ raises $f_1$; tightening raises $T$; thicker strings have larger $\mu$ and lower pitch. A real vibration is a superposition of modes, and the mix of harmonics determines the **timbre**.

![Standing wave modes on a string](assets/ch015-standing-modes.svg)

*Figure 3. The first three modes of a string fixed at both ends (solid and dashed curves are the extreme displacements).*

### 5.3 String with one free end
A node at the fixed end and an antinode at the free end require $L=(2n-1)\lambda/4$:
$$f_n=(2n-1)\frac{v}{4L},\qquad n=1,2,3,\dots$$
Only **odd** harmonics occur. The same pattern holds for a pipe closed at one end (displacement node at the closed end, antinode at the open end); a pipe open at both ends behaves like a string with antinodes at both ends, and has $f_n=nv/2L$ for all integers $n$.

### 5.4 Resonance and energy
If a string is driven at one of its normal-mode frequencies, the amplitude builds up to a large value (Chapter 14): energy supplied by the driver in each cycle balances the energy dissipated. Standing waves in musical instruments, microwave ovens and laser cavities are all examples.

---

## 6. Beats

When two waves of nearly equal frequencies $f_1$ and $f_2$ and equal amplitude overlap at a point, the resultant displacement is
$$y=A\cos2\pi f_1t+A\cos2\pi f_2t=2A\cos\!\big(\pi(f_1-f_2)t\big)\cos\!\big(2\pi\bar ft\big),\qquad\bar f=\frac{f_1+f_2}{2}.$$
This is an oscillation at the **mean frequency** $\bar f$ with a slowly varying envelope $2A\cos\pi(f_1-f_2)t$. Loudness (or intensity) is greatest each time the envelope reaches a maximum or minimum of its magnitude, which happens twice per envelope cycle, so the **beat frequency** is
$$\boxed{f_{\rm beat}=\lvert f_1-f_2\rvert}$$

![Beats](assets/ch015-beats.svg)

*Figure 4. Two waves of slightly different frequency add to give a sound that swells and fades.*

Beats provide a precise method of tuning: two strings are in tune when the beats vanish. Beats are developed further in Chapter 16 in connection with sound.

---

## Worked Examples

### Example 1 — Interpreting a wave equation
**Given:**
- $y=0.030\sin(20x-300t)$ (metres, seconds)

**Find:** $A$, $\lambda$, $f$, $T$, $v$, the direction of travel and the maximum particle speed.

**Solution:**

**Step 1 — Read off $A$, $k$ and $\omega$.**

$$A=0.030\ \text{m},\qquad k=20\ \text{rad/m},\qquad \omega=300\ \text{rad/s}$$

**Step 2 — Wavelength.**

$$\lambda=\frac{2\pi}{k}=\frac{2\pi}{20}=0.314\ \text{m}$$

**Step 3 — Frequency and period.**

$$f=\frac{\omega}{2\pi}=47.7\ \text{Hz}$$

$$T=\frac1f=0.0209\ \text{s}$$

**Step 4 — Wave speed and direction.** The signs of $kx$ and $\omega t$ are opposite, so the wave travels towards $+x$.

$$v=\frac{\omega}{k}=\frac{300}{20}=15\ \text{m/s}$$

**Step 5 — Maximum particle speed.**

$$v_{p,\max}=\omega A=300(0.030)=9.0\ \text{m/s}$$

**Check:**

$$v=f\lambda=47.7(0.314)=15.0\ \text{m/s}\ ✓$$

The particle speed (9 m/s) is not the wave speed (15 m/s).

**Answer:** $A=0.030$ m, $\lambda=0.314$ m, $f=47.7$ Hz, $T=0.0209$ s, $v=15$ m/s towards $+x$, $v_{p,\max}=9.0$ m/s.

### Example 2 — Speed on a string
**Given:**
- $\mu=0.020$ kg/m
- Tension $=80$ N
- Length $=5.0$ m

**Find:** the wave speed and the time for a pulse to travel the length.

**Solution:**

**Step 1 — Wave speed on the string.**

$$v=\sqrt{\frac T\mu}=\sqrt{\frac{80}{0.020}}=\sqrt{4000}=63.2\ \text{m/s}$$

**Step 2 — Travel time.**

$$t=\frac Lv=\frac{5.0}{63.2}=0.079\ \text{s}$$

**Answer:** $v=63.2$ m/s, $t=0.079$ s.

### Example 3 — Power of a wave
**Given:**
- The string of Example 2 ($\mu=0.020$ kg/m, $v=63.2$ m/s)
- $f=100$ Hz, $A=2.0$ mm

**Find:** the average power, and the effect of doubling the amplitude.

**Solution:**

**Step 1 — Angular frequency.**

$$\omega=2\pi(100)=628.3\ \text{rad/s}$$

**Step 2 — Average power.**

$$P=\tfrac12\mu\omega^2A^2v=\tfrac12(0.020)(628.3)^2(0.0020)^2(63.2)=1.0\ \text{W}$$

**Step 3 — Doubling the amplitude.** Since $P\propto A^2$, the power is multiplied by 4.

$$P'\approx4.0\ \text{W}$$

**Check:** the energy per metre is

$$\tfrac12\mu\omega^2A^2=0.0158\ \text{J/m}$$

and $0.0158\times63.2=1.0$ W ✓.

**Answer:** $P=1.0$ W; doubling $A$ gives about $4.0$ W.

### Example 4 — Wavelength of sound
**Given:**
- Frequency $440$ Hz
- $v_{\rm air}=343$ m/s, $v_{\rm water}=1480$ m/s

**Find:** the wavelengths.

**Solution:**

**Step 1 — Wavelength in air.**

$$\lambda=\frac vf=\frac{343}{440}=0.780\ \text{m}$$

**Step 2 — Wavelength in water.**

$$\lambda=\frac{1480}{440}=3.36\ \text{m}$$

**Check:** the frequency is the same in both media (it is fixed by the source); only the wavelength changes with the speed. ✓

**Answer:** $\lambda_{\rm air}=0.780$ m, $\lambda_{\rm water}=3.36$ m.

### Example 5 — Harmonics of a string
**Given:**
- $L=0.65$ m, fixed at both ends
- $v=429$ m/s

**Find:** the first three harmonics and their wavelengths.

**Solution:**

**Step 1 — Fundamental frequency.**

$$f_1=\frac{v}{2L}=\frac{429}{1.30}=330\ \text{Hz}$$

**Step 2 — Higher harmonics.** $f_n=nf_1$.

$$f_2=660\ \text{Hz},\qquad f_3=990\ \text{Hz}$$

**Step 3 — Wavelengths.** Use $\lambda_n=2L/n$.

- $\lambda_1=1.30$ m
- $\lambda_2=0.65$ m
- $\lambda_3=0.433$ m

**Check:**

$$f_1\lambda_1=330(1.30)=429\ \text{m/s}\ ✓$$

**Answer:** $330$, $660$, $990$ Hz with $\lambda=1.30$, $0.65$, $0.433$ m.

### Example 6 — Reflection at a junction
**Given:**
- Pulse on a string with $\mu_1=0.010$ kg/m meets a joint with $\mu_2=0.040$ kg/m
- Same tension in both strings

**Find:** the reflected and transmitted amplitude ratios and the energy fractions.

**Solution:**

**Step 1 — Speed ratio.** Since $v\propto1/\sqrt\mu$:

$$\frac{v_2}{v_1}=\sqrt{\frac{0.010}{0.040}}=0.5$$

**Step 2 — Reflected amplitude.** The negative sign means the pulse is inverted.

$$\frac{y_r}{y_i}=\frac{0.5-1}{0.5+1}=-\frac13$$

**Step 3 — Transmitted amplitude.**

$$\frac{y_t}{y_i}=\frac{2(0.5)}{1.5}=\frac23$$

**Step 4 — Impedance ratio.**

$$\frac{Z_2}{Z_1}=\sqrt{\frac{\mu_2}{\mu_1}}=2$$

**Step 5 — Energy fractions.**

$$\text{Reflected}=\left(\tfrac13\right)^2=\tfrac19,\qquad \text{Transmitted}=2\left(\tfrac23\right)^2=\tfrac89$$

**Check:** $\tfrac19+\tfrac89=1$ ✓

**Answer:** $y_r/y_i=-1/3$, $y_t/y_i=2/3$; $1/9$ of the energy is reflected and $8/9$ transmitted.

### Example 7 — Standing wave from its equation
**Given:**
- $y=0.010\sin(4\pi x)\cos(200\pi t)$ (metres, seconds)

**Find:** the wavelength, the speed of the component waves, node positions and the amplitude of the travelling waves.

**Solution:**

**Step 1 — Wavelength.** Here $k=4\pi$.

$$\lambda=\frac{2\pi}{k}=0.50\ \text{m}$$

**Step 2 — Speed of the component waves.** Here $\omega=200\pi$.

$$v=\frac{\omega}{k}=\frac{200\pi}{4\pi}=50\ \text{m/s}$$

**Step 3 — Nodes and antinodes.** Nodes occur where $\sin4\pi x=0$.

$$x=0,\ 0.25,\ 0.50,\ \dots\ \text{m}$$

Antinodes lie midway between them.

$$x=0.125,\ 0.375,\ \dots\ \text{m}$$

**Step 4 — Travelling-wave amplitude.** The antinode amplitude is $2A=0.010$ m.

$$A=0.0050\ \text{m}$$

**Answer:** $\lambda=0.50$ m, $v=50$ m/s, nodes every $0.25$ m from $x=0$, each travelling wave has $A=0.0050$ m.

### Example 8 — Two-source interference
**Given:**
- Two loudspeakers emit the same 686 Hz tone in phase ($v=343$ m/s)
- Listener is 3.00 m from one and 4.25 m from the other

**Find:** whether the interference is constructive or destructive.

**Solution:**

**Step 1 — Wavelength.**

$$\lambda=\frac{343}{686}=0.500\ \text{m}$$

**Step 2 — Path difference in wavelengths.**

$$\Delta r=4.25-3.00=1.25\ \text{m}=2.5\lambda$$

**Step 3 — Classify.** A half-integer number of wavelengths means **destructive** interference.

**Check:** at a position 3.00 m and 3.50 m away, $\Delta r=0.50\ \text{m}=\lambda$ would be constructive. ✓

**Answer:** destructive interference.

### Example 9 — Pipes
**Given:**
- Pipe length $0.50$ m
- $v=343$ m/s

**Find:** the first three resonant frequencies if the pipe is (a) open at both ends, (b) closed at one end.

**Solution:**

**Step 1 — Open at both ends.**

$$f_n=\frac{nv}{2L}=343n\ \text{Hz}$$

- $343$ Hz
- $686$ Hz
- $1029$ Hz

**Step 2 — Closed at one end.**

$$f_n=\frac{(2n-1)v}{4L}=171.5(2n-1)\ \text{Hz}$$

- $171.5$ Hz
- $514.5$ Hz
- $857.5$ Hz

**Check:** the closed pipe sounds an octave lower and lacks even harmonics. ✓

**Answer:** (a) 343, 686, 1029 Hz; (b) 171.5, 514.5, 857.5 Hz.

### Example 10 — Beats
**Given:**
- Two tuning forks, 440 Hz and 444 Hz, sounded together

**Find:** the beat frequency, the pitch heard and the time between loud peaks.

**Solution:**

**Step 1 — Beat frequency.**

$$f_{\rm beat}=\lvert444-440\rvert=4\ \text{Hz}$$

**Step 2 — Pitch heard.** The pitch is the mean frequency.

$$f=\frac{440+444}{2}=442\ \text{Hz}$$

**Step 3 — Time between loud peaks.**

$$\frac{1}{f_{\rm beat}}=\frac14=0.25\ \text{s}$$

**Answer:** 4 Hz beats, pitch 442 Hz, peaks 0.25 s apart.

### Example 11 — Phase from path difference
**Given:**
- Two in-phase sources of equal amplitude $A$
- $\lambda=0.50$ m
- Path difference $\Delta r=0.125$ m

**Find:** the phase difference and the resultant amplitude.

**Solution:**

**Step 1 — Phase difference.**

$$\delta=\frac{2\pi}{\lambda}\Delta r=\frac{2\pi(0.125)}{0.50}=\frac\pi2$$

**Step 2 — Resultant amplitude.**

$$A_{\rm res}=\sqrt{A^2+A^2+2A^2\cos90^\circ}=\sqrt2\,A$$

**Step 3 — Intensity.** $I\propto A^2$, so the intensity is twice that of one source.

**Check:** this lies between 4 times (constructive) and 0 (destructive). ✓

**Answer:** $\delta=\pi/2$, $A_{\rm res}=\sqrt2A$.

### Example 12 — Intensity from a point source
**Given:**
- Point source radiating $P=40$ W isotropically

**Find:** the intensity at 2.0 m and at 4.0 m, and the amplitude ratio.

**Solution:**

**Step 1 — Intensity at 2.0 m.**

$$I=\frac{P}{4\pi r^2}=\frac{40}{4\pi(4)}=0.796\ \text{W/m}^2$$

**Step 2 — Intensity at 4.0 m.**

$$I=\frac{40}{4\pi(16)}=0.199\ \text{W/m}^2$$

**Step 3 — Amplitude ratio.** Since $I\propto A^2$, a quarter of the intensity means half the amplitude.

$$\frac{A_{4}}{A_{2}}=\frac12$$

**Answer:** $0.796$ W/m² at 2.0 m, $0.199$ W/m² at 4.0 m; doubling the distance halves the amplitude.

---

## Common Mistakes
1. **Confusing wave speed with particle speed.** The wave speed is $\omega/k$; the particle speed is $\partial y/\partial t$ and varies from $0$ to $\omega A$.
2. **Changing the speed by changing the frequency.** The speed on a string is set by $T$ and $\mu$; increasing $f$ shortens $\lambda$.
3. **Forgetting the direction rule.** $\sin(kx-\omega t)$ travels toward $+x$; $\sin(kx+\omega t)$ toward $-x$.
4. **Treating the frequency as changing at a boundary.** $f$ is constant; $v$ and $\lambda$ change.
5. **Doubling the amplitude to double the power.** $P\propto A^2$, so the power quadruples.
6. **Mixing up node and antinode positions** at fixed and free ends, and so using the wrong mode formula for strings or pipes.
7. **Using $\lambda=L/n$ for fixed-fixed strings.** The correct relation is $\lambda=2L/n$.
8. **Expecting energy to vanish at destructive interference.** It is redistributed to the regions of constructive interference.
9. **Counting beats incorrectly.** The beat frequency is $\lvert f_1-f_2\rvert$, not half of it, and not the mean frequency.

---

## Practice Sets

### Level A — Basic
1. For $y=0.020\sin(5x-100t)$ (SI units) find $A$, $\lambda$, $f$ and the wave speed, and state the direction.
2. Find the wavelength of a 256 Hz sound wave in air ($343$ m/s).
3. A wave has $f=50$ Hz and $\lambda=0.80$ m. Find its speed.
4. A string has tension 100 N and linear density 0.025 kg/m. Find the wave speed.
5. What phase change occurs when a pulse reflects (a) from a fixed end, (b) from a free end?
6. A string of length 0.80 m, fixed at both ends, carries waves at 240 m/s. Find the first three harmonic frequencies.
7. Two tuning forks, 440 Hz and 445 Hz, sound together. Find the beat frequency.
8. A wave on a string with $\mu=0.050$ kg/m travels at 20 m/s with amplitude 2.0 cm and frequency 10 Hz. Find the average power.
9. Two waves of amplitudes 3 mm and 4 mm interfere. Find the largest and smallest possible resultant amplitudes.
10. Two in-phase sources have $\lambda=1.0$ m. A point is 1.5 m farther from one source than from the other. Is the interference constructive or destructive, and what is the phase difference?
11. Find the wavelength range of audible sound (20 Hz to 20 kHz) in air at 343 m/s.
12. A standing wave has $\lambda=0.60$ m. What is the distance between adjacent nodes?

### Level B — Standard
1. A wave is $y=0.050\sin(4x+200t)$ (SI). Find its direction, wave speed, the maximum particle speed and the maximum particle acceleration.
2. A wire of mass 0.10 kg and length 2.0 m is under tension 50 N. Find the wave speed and the time for a pulse to travel its length.
3. A guitar string has $\mu=0.40$ g/m and length 0.60 m. What tension gives a fundamental of 400 Hz?
4. A string sounds 200 Hz. By what factor must the tension increase to raise the frequency to 220 Hz?
5. A string with $\mu=0.010$ kg/m and $T=100$ N carries a wave of amplitude 3.0 mm and frequency 200 Hz. Find the power.
6. Two in-phase speakers emit 686 Hz. A point is 3.0 m from one and 4.25 m from the other (speed 343 m/s). What does the observer hear?
7. A standing wave is $y=0.010\sin(4\pi x)\cos(200\pi t)$. Find the positions of the first three nodes and the wave speed.
8. A string of length 1.2 m, fixed at both ends, vibrates in its third harmonic at 150 Hz. Find the wave speed and wavelength.
9. For a pipe 0.50 m long ($v=343$ m/s), give the fundamental and first two overtones for open and closed pipes.
10. A 512 Hz fork gives 4 beats per second with an unknown fork. When the unknown fork is loaded with a little wax (lowering its frequency), the beat frequency drops to 2 Hz. Find the unknown frequency.
11. A pulse on a string of $\mu_1=0.010$ kg/m meets a heavier string $\mu_2=0.040$ kg/m (same tension). Find the reflected and transmitted amplitude ratios.
12. A 40 W point source radiates isotropically. Find the intensity at 2.0 m and 4.0 m.

### Level C — Challenge
1. Show that $y=f(x-vt)$ satisfies the wave equation, and that for $y=A\sin(kx-\omega t)$ the wave speed is $\omega/k$.
2. A uniform rope of length $L=10$ m hangs from a ceiling. A pulse sent up from the bottom travels at $v=\sqrt{gx}$, where $x$ is the distance from the bottom. Find the time to reach the top.
3. Show that the power on a string can be written $P=\tfrac12Z\omega^2A^2$ with $Z=\sqrt{\mu T}$, and evaluate it for $\mu=0.010$ kg/m, $T=100$ N, $A=3.0$ mm, $f=200$ Hz.
4. A string of length 0.60 m is fixed at one end and free at the other; $v=120$ m/s. Find its three lowest frequencies.
5. Show that the sum of $y_1=A\sin(kx-\omega t)$ and $y_2=A\sin(kx+\omega t)$ is a standing wave, and find the positions of the antinodes.
6. Two in-phase sources 2.0 m apart emit waves of wavelength 0.50 m. Find the positions between the sources (measured from the first) where the interference is destructive.
7. A string of length 0.60 m, clamped at both ends, resonates at 420 Hz and 525 Hz with no resonant frequency between. Find the fundamental frequency, the harmonic numbers and the wave speed.
8. Two waves of equal amplitude $A$ at 440 Hz and 443 Hz are superposed. Write the resultant, find the interval between loud maxima and the minimum amplitude.

---

## Chapter Summary
- Waves transport energy without net transport of matter; $v=f\lambda=\omega/k$, with $v$ set by the medium and $f$ by the source.
- A travelling harmonic wave is $y=A\sin(kx\mp\omega t)$; every travelling wave satisfies $\partial_x^2y=v^{-2}\partial_t^2y$.
- On a string $v=\sqrt{T/\mu}$; the power carried is $P=\tfrac12\mu\omega^2A^2v$, so $P\propto A^2\omega^2$.
- Waves obey superposition; two waves interfere with $\delta=2\pi\Delta r/\lambda$ — constructive for $\Delta r=m\lambda$, destructive for $(m+\tfrac12)\lambda$.
- At a boundary, $y_r/y_i=(v_2-v_1)/(v_2+v_1)$ and $y_t/y_i=2v_2/(v_1+v_2)$: fixed end inverts the pulse, free end does not.
- Standing waves, $y=2A\sin kx\cos\omega t$, have nodes and antinodes $\lambda/2$ apart. Strings fixed at both ends: $f_n=nv/2L$; one end free: $f_n=(2n-1)v/4L$.
- Beats: $f_{\rm beat}=\lvert f_1-f_2\rvert$, with perceived pitch $(f_1+f_2)/2$.

## Formula Sheet
| Quantity | Formula |
|---|---|
| Wave speed | $v=f\lambda=\omega/k$ |
| Harmonic wave | $y=A\sin(kx-\omega t+\varphi)$ |
| Wave equation | $\partial^2y/\partial x^2=(1/v^2)\,\partial^2y/\partial t^2$ |
| Speed on string | $v=\sqrt{T/\mu}$ |
| Power on string | $P=\tfrac12\mu\omega^2A^2v$ |
| Intensity (point source) | $I=P/4\pi r^2$ |
| Phase and path difference | $\delta=2\pi\Delta r/\lambda$ |
| Resultant amplitude | $A=\sqrt{A_1^2+A_2^2+2A_1A_2\cos\delta}$ |
| Reflected / transmitted | $y_r/y_i=(v_2-v_1)/(v_2+v_1)$, $y_t/y_i=2v_2/(v_1+v_2)$ |
| Standing wave | $y=2A\sin kx\cos\omega t$ |
| Fixed–fixed string | $f_n=nv/2L$ |
| Fixed–free string | $f_n=(2n-1)v/4L$ |
| Beat frequency | $f_{\rm beat}=\lvert f_1-f_2\rvert$ |

## Answer Key

### Level A
1. $A=0.020$ m, $\lambda=2\pi/5=1.26$ m, $f=100/2\pi=15.9$ Hz, $v=\omega/k=20$ m/s, towards $+x$.
2. $\lambda=1.34$ m.
3. $v=40$ m/s.
4. $v=\sqrt{4000}=63.2$ m/s.
5. (a) $\pi$ (inversion); (b) $0$ (no inversion).
6. $150$, $300$, $450$ Hz.
7. $5$ Hz.
8. $P=\tfrac12\mu\omega^2A^2v=0.79$ W.
9. Maximum $7$ mm; minimum $1$ mm.
10. $\Delta r=1.5\lambda$, so destructive; $\delta=3\pi$.
11. $17.2$ m (20 Hz) down to $17$ mm (20 kHz).
12. $0.30$ m.

### Level B
1. Towards $-x$; $v=\omega/k=50$ m/s; $v_{p,\max}=\omega A=10$ m/s; $a_{p,\max}=\omega^2A=2000$ m/s².
2. $\mu=0.050$ kg/m, $v=\sqrt{1000}=31.6$ m/s, $t=0.063$ s.
3. $v=2Lf=480$ m/s, $T=\mu v^2=92$ N.
4. $f\propto\sqrt T$: $T$ increases by $(220/200)^2=1.21$ (21 %).
5. $v=100$ m/s; $P=\tfrac12(0.010)(1257)^2(0.003)^2(100)=7.1$ W.
6. $\lambda=0.50$ m; $\Delta r=1.25$ m $=2.5\lambda$: destructive (quiet).
7. Nodes at $x=0,\,0.25,\,0.50$ m; $v=50$ m/s.
8. $f_1=50$ Hz, $v=2Lf_1=120$ m/s; $\lambda_3=2L/3=0.80$ m.
9. Open: 343, 686, 1029 Hz. Closed: 171.5, 514.5, 857.5 Hz.
10. The unknown was $516$ Hz.
11. $y_r/y_i=-1/3$, $y_t/y_i=2/3$.
12. $0.796$ W/m² and $0.199$ W/m².

### Level C
- **C1.** $\partial_x^2y=f''$ and $\partial_t^2y=v^2f''$, so the wave equation holds
  - For $y=f(x-vt)$: $\partial_x^2y=f''$
  - And $\partial_t^2y=v^2f''$
  - $kx-\omega t=k(x-vt)$ with $v=\omega/k$
- **C2.** $t=2\sqrt{L/g}=2.02$ s
  - $dt=dx/\sqrt{gx}$
  - $t=\int_0^L dx/\sqrt{gx}=2\sqrt{L/g}$
- **C3.** $Z=1.0$ kg/s; $P=7.1$ W
  - $P=\tfrac12\mu v\,\omega^2A^2$ and $\mu v=\sqrt{\mu T}=Z$
  - $P=\tfrac12(1.0)(1257)^2(0.003)^2=7.1$ W
- **C4.** $f_n=50,\,150,\,250$ Hz
  - Fixed–free: $f_n=(2n-1)v/4L$
- **C5.** $y=2A\sin kx\cos\omega t$; antinodes at $x=(2n+1)\lambda/4$
  - Use $\sin(a+b)+\sin(a-b)=2\sin a\cos b$
  - Antinodes where $\lvert\sin kx\rvert=1$
- **C6.** $x=0.125,0.375,0.625,0.875,1.125,1.375,1.625,1.875$ m (eight points, spaced $\lambda/2$)
  - A point at $x$ has $\Delta r=\lvert2x-2.0\rvert$
  - Destructive: $\Delta r=0.25,0.75,1.25,1.75$ m
- **C7.** $f_1=105$ Hz, harmonics 4 and 5, $v=126$ m/s
  - Adjacent harmonics differ by $f_1$: $525-420=105$ Hz
  - $420=4f_1$ and $525=5f_1$
  - $v=2Lf_1=126$ m/s
- **C8.** Maxima every $0.333$ s; minimum amplitude is zero
  - $y=2A\cos(2\pi\cdot1.5\,t)\cos(2\pi\cdot441.5\,t)$
  - Beat frequency $3$ Hz, so maxima every $1/3=0.333$ s
