# Chapter 16 — Sound and the Doppler Effect
*Grade 11*

## Learning Goals
By the end of this chapter you will be able to:
- Describe sound as a longitudinal pressure wave and relate displacement, pressure and density variations in the wave.
- Derive and use the speed of sound in fluids, $v=\sqrt{B/\rho}$, and its ideal-gas form $v=\sqrt{\gamma RT/M}$; explain its temperature dependence.
- Define intensity, intensity level (decibels) and pressure amplitude, and convert between them; add sound levels from several sources.
- Find the resonant frequencies of strings, open pipes and closed pipes, including the effect of end correction.
- Explain beats and compute the beat frequency from two close frequencies.
- Derive the Doppler-effect formulas for a moving source, a moving observer, both moving, and a moving reflector, and handle wind.
- Describe shock waves and the Mach cone, and use $\sin\theta=v/v_s$.
- Explain the basic physics and uses of ultrasound, including echo ranging and Doppler blood-flow measurement.
- Solve multi-step problems that combine these ideas, using SI units consistently.

## Key Terms
**sound wave**, **longitudinal wave**, **compression**, **rarefaction**, **bulk modulus**, **speed of sound**, **intensity**, **intensity level (decibel)**, **threshold of hearing**, **pressure amplitude**, **displacement amplitude**, **fundamental**, **harmonic**, **overtone**, **open pipe**, **closed pipe**, **end correction**, **resonance**, **beats**, **beat frequency**, **Doppler effect**, **Mach number**, **shock wave**, **Mach cone**, **sonic boom**, **ultrasound**, **acoustic impedance**.

---

## 16.1 What Is Sound?
When a loudspeaker cone moves outward it pushes on the neighbouring air molecules, squeezing a thin layer of air into a slightly higher pressure. That layer expands, pushing on the next layer, and so on. A disturbance travels outward, but no air travels with it: each small parcel of air only oscillates back and forth about its own equilibrium position, along the direction in which the wave travels. This is a **longitudinal wave** (see [Chapter 15](../grade-11/015-waves.md)).

Regions where the air is squeezed together are **compressions** (pressure above atmospheric); regions where it is stretched apart are **rarefactions** (pressure below atmospheric). A *sound wave* in the audible range is a periodic sequence of compressions and rarefactions with frequency between about 20 Hz and 20 kHz.

![Sound wave as compressions and rarefactions with the pressure variation](assets/ch016-longitudinal.svg)

| Range | Frequency | Examples |
|---|---|---|
| Infrasound | less than 20 Hz | earthquakes, whales, wind turbines |
| Audible | 20 Hz – 20 kHz | speech, music |
| Ultrasound | more than 20 kHz | bats, medical imaging, sonar |

**Why sound needs a medium.** The wave is the transfer of a mechanical disturbance between neighbouring particles, so it cannot cross a vacuum. In a solid, both longitudinal and transverse sound waves exist; in a gas or liquid only longitudinal waves exist, because fluids cannot sustain a shear stress.

### Displacement and pressure are a quarter-cycle out of phase
Let a parcel originally at position $x$ be displaced by $s(x,t)$ along $x$. For a harmonic wave travelling in the $+x$ direction,

$$s(x,t)=s_m\cos(kx-\omega t)$$

where $s_m$ is the **displacement amplitude**, $k=2\pi/\lambda$ and $\omega=2\pi f$. A thin slab of air between $x$ and $x+\Delta x$ has volume $V=A\,\Delta x$. When displacements at its two faces differ, the slab's thickness changes by $\Delta(\Delta x)=s(x+\Delta x)-s(x)\approx\frac{\partial s}{\partial x}\Delta x$, so

$$\frac{\Delta V}{V}=\frac{\partial s}{\partial x}.$$

The bulk modulus $B$ of a fluid is defined by $\Delta p=-B\,\Delta V/V$ (a pressure rise compresses the volume). Hence the pressure variation is

$$\Delta p=-B\frac{\partial s}{\partial x}=Bk\,s_m\sin(kx-\omega t).$$

The pressure variation is a *sine* where the displacement is a *cosine*: it is $90^\circ$ out of phase. Pressure is greatest (a compression centre) where the displacement is zero and the neighbouring particles are crowding in on it; the pressure is zero where the displacement is largest. **Why it works:** pressure depends on the *gradient* of displacement (how squeezed the air is), not on displacement itself.

The maximum of $\Delta p$ is the **pressure amplitude**
$$\Delta p_m=Bk\,s_m.$$

---

## 16.2 The Speed of Sound
### Derivation of $v=\sqrt{B/\rho}$
Consider a long tube of cross-sectional area $A$ filled with fluid of density $\rho$ and pressure $p_0$. A piston at the left end is suddenly pushed with constant speed $u$ (small compared with $v$). A pressure pulse of excess pressure $\Delta p$ travels down the tube at speed $v$ (the wave speed).

After time $t$, the compressed region has length $vt$ and the fluid in it moves at the piston speed $u$. The piston has moved $ut$.

*Impulse–momentum for the compressed fluid.* The net force on it is $\Delta p\,A$. The mass of fluid set in motion is $\rho(vt)A$ and it gains speed $u$:
$$\Delta p\,A\,t=(\rho vtA)\,u\quad\Rightarrow\quad\Delta p=\rho vu.$$

*Compression of the fluid.* The original volume of the compressed fluid was $vtA$ and it has been squeezed by $utA$, so
$$\frac{\Delta V}{V}=-\frac{ut}{vt}=-\frac{u}{v}.$$

Using the definition of $B$:
$$B=-\frac{\Delta p}{\Delta V/V}=\frac{\rho vu}{u/v}=\rho v^2
\quad\Longrightarrow\quad v=\sqrt{\frac{B}{\rho}}.$$

For a solid rod the analogue is $v=\sqrt{Y/\rho}$ with Young's modulus $Y$ (see [Chapter 11](../grade-11/011-equilibrium-elasticity.md)). The general pattern from [Chapter 15](../grade-11/015-waves.md) is $v=\sqrt{\text{(elastic property)}/\text{(inertial property)}}$.

### Ideal gases
Sound oscillations are fast, so heat has no time to flow between compressed (warm) and rarefied (cool) regions: the process is **adiabatic**, not isothermal. For an adiabatic ideal gas $pV^\gamma=\text{constant}$, so $B=-V\,dp/dV=\gamma p$ (derived in [Chapter 19](../grade-11/019-thermodynamics.md)). With $\rho=pM/(RT)$ (from $pV=nRT$ and $\rho=nM/V$):

$$v=\sqrt{\frac{\gamma p}{\rho}}=\sqrt{\frac{\gamma RT}{M}}$$

where $T$ is the absolute temperature, $M$ the molar mass in kg/mol and $\gamma=C_p/C_v$ ($1.40$ for air). Newton, using the isothermal value $B=p$, obtained about $290$ m/s for air, noticeably too low; Laplace's correction by the factor $\sqrt\gamma$ restored agreement with experiment.

**Temperature dependence.** Since $v\propto\sqrt T$, writing $T=T_0+\theta$ with $\theta$ the Celsius change, for small changes
$$v\approx v_0\left(1+\frac{\theta}{2T_0}\right).$$
For air this is about $v\approx(331+0.6\,\theta)$ m/s with $\theta$ in °C. It does *not* depend on the pressure at fixed temperature (since $\rho\propto p$), and light molecules (small $M$) carry sound faster: helium gives about three times the speed in air.

| Medium | Speed of sound (m/s) |
|---|---|
| Air, 0 °C | 331 |
| Air, 20 °C | 343 |
| Helium, 20 °C | about 1010 |
| Water, 25 °C | about 1500 |
| Steel (rod) | about 5000 |
| Granite | about 6000 |

---

## 16.3 Intensity and the Decibel Scale
### Power and intensity
The **intensity** $I$ of a wave is the average power it carries per unit area perpendicular to its direction of travel:
$$I=\frac{P}{A}\quad[\text{W/m}^2].$$
For a point source radiating uniformly in all directions, the power spreads over a sphere of area $4\pi r^2$:
$$I=\frac{P}{4\pi r^2}\propto\frac{1}{r^2}.$$

### Intensity in terms of amplitude
Consider a plane wave in a tube of area $A$. A layer of fluid at $x$ experiences a force $F=\Delta p\,A$ from the wave and moves with velocity $\partial s/\partial t=\omega s_m\sin(kx-\omega t)$. The instantaneous power delivered is
$$P=F\frac{\partial s}{\partial t}=A\,(Bk s_m\sin\phi)(\omega s_m\sin\phi)=ABk\omega s_m^2\sin^2\phi,\qquad\phi=kx-\omega t.$$
The average of $\sin^2\phi$ is $1/2$, and $Bk\omega=\rho v^2\cdot(\omega/v)\cdot\omega=\rho v\omega^2$. Therefore
$$I=\frac{P_{\text{avg}}}{A}=\tfrac12\rho v\,\omega^2 s_m^2.$$
Using $\Delta p_m=\rho v\omega s_m$ (from $Bk=\rho v^2\cdot\omega/v$), we can eliminate $s_m$:
$$\boxed{I=\frac{(\Delta p_m)^2}{2\rho v}}$$
So the intensity is proportional to the *square* of the amplitude and to $f^2$ at fixed displacement amplitude. For a spherical wave, $I\propto1/r^2$ means $s_m\propto1/r$ and $\Delta p_m\propto1/r$.

### The decibel scale
The ear responds to an enormous range of intensities, from the threshold of hearing $I_0=1.0\times10^{-12}$ W/m² (at 1 kHz) to the pain threshold near $1$ W/m², a factor of $10^{12}$. Human perception of loudness is roughly logarithmic, so we define the **intensity level**
$$\beta=10\log_{10}\frac{I}{I_0}\quad\text{in decibels (dB)}.$$

- $I=I_0$ gives $\beta=0$ dB. 
- Multiplying $I$ by $10$ adds $10$ dB; multiplying by $2$ adds $10\log_{10}2\approx3.0$ dB.
- Since $I\propto1/r^2$, going from $r_1$ to $r_2$ from a point source changes the level by
$$\beta_2-\beta_1=-20\log_{10}\frac{r_2}{r_1}.$$
- The level difference between two sounds is $\beta_2-\beta_1=10\log_{10}(I_2/I_1)$, independent of $I_0$.

| Sound | Level (dB) | Intensity (W/m²) |
|---|---|---|
| Threshold of hearing | 0 | $10^{-12}$ |
| Whisper | 20 | $10^{-10}$ |
| Normal conversation | 60 | $10^{-6}$ |
| Heavy traffic | 80 | $10^{-4}$ |
| Rock concert | 110 | $10^{-1}$ |
| Pain threshold | 120 | 1 |

**Combining sources.** *Intensities* add (for incoherent sources); *decibels do not*. Two 70 dB sources have twice the intensity of one, so the level is $70+10\log_{10}2=73$ dB, not 140 dB.

---

## 16.4 Standing Sound Waves: Strings and Pipes
A wave confined to a region with reflecting boundaries produces **resonance** at frequencies for which the reflected waves reinforce. The result is a standing wave with fixed nodes and antinodes.

### Strings
A string of length $L$ fixed at both ends, with tension $T$ and linear mass density $\mu$, has wave speed $v=\sqrt{T/\mu}$. Both ends are displacement nodes, so $L=n\lambda_n/2$:
$$f_n=\frac{nv}{2L}=\frac{n}{2L}\sqrt{\frac{T}{\mu}},\qquad n=1,2,3,\dots$$
All harmonics are present. The string's vibration drives the instrument's body and air, producing sound of the same frequency, even though the sound wavelength in air differs from the string's wavelength.

### Open pipe (open at both ends)
At an open end the air is free to move, so there is a **displacement antinode** (and a pressure node, because the pressure there stays equal to atmospheric). Both ends are antinodes, so the pipe holds an integer number of half wavelengths:
$$L=n\frac{\lambda_n}{2}\quad\Longrightarrow\quad f_n=\frac{nv}{2L},\qquad n=1,2,3,\dots$$
Every harmonic is present.

### Closed pipe (one end closed)
At the closed end the air cannot move: a **displacement node** (pressure antinode). With a node at one end and an antinode at the other,
$$L=\frac{(2m-1)\lambda}{4}\quad\Longrightarrow\quad f_n=\frac{nv}{4L},\qquad n=1,3,5,\dots$$
Only *odd* harmonics are present. A closed pipe of length $L$ has a fundamental half that of an open pipe of the same length: it sounds an octave lower.

![Standing waves in open and closed pipes](assets/ch016-pipes.svg)

### End correction
The antinode at an open end actually lies slightly *outside* the pipe, because the air outside also moves and the wave is not abruptly terminated. The effective length is $L+e$ per open end, with $e\approx0.6\,r$ for a pipe of inner radius $r$. For a closed pipe $f_1=v/[4(L+e)]$. The resonance-tube experiment uses two successive resonances to eliminate $e$: since consecutive resonances differ in length by $\lambda/2$, $v=2f(L_2-L_1)$.

### Quality of sound
A musical note contains a fundamental plus overtones in definite amplitude ratios. The same pitch on a flute and a violin differ in this mix, called **timbre** or quality. **Pitch** corresponds to frequency, **loudness** to amplitude (intensity), and timbre to wave shape.

---

## 16.5 Beats
Two sound waves of slightly different frequencies $f_1$ and $f_2$ reach a listener. At a fixed position, take
$$s_1=s_m\cos2\pi f_1t,\qquad s_2=s_m\cos2\pi f_2t.$$
By the identity $\cos a+\cos b=2\cos\frac{a-b}{2}\cos\frac{a+b}{2}$,
$$s=s_1+s_2=\underbrace{2s_m\cos\!\big[\pi(f_1-f_2)t\big]}_{\text{slowly varying amplitude}}\cos\!\big[2\pi f_{\text{avg}}t\big],\qquad f_{\text{avg}}=\frac{f_1+f_2}{2}.$$
The tone is heard at the average frequency, with an amplitude that swells and fades. Loudness depends on amplitude *magnitude*, and $\lvert\cos\pi(f_1-f_2)t\rvert$ reaches a maximum twice per period of the cosine, so the **beat frequency** is
$$\boxed{f_{\text{beat}}=\lvert f_1-f_2\rvert}$$

![Beats between two close frequencies](assets/ch016-beats.svg)

**Uses.** Tuning an instrument against a reference fork: reduce the beat frequency to zero. The beat frequency tells you *how far* off you are but not *which way*; a small change (tightening a string) that increases or decreases the beat rate resolves the sign.

---

## 16.6 The Doppler Effect
A moving ambulance siren sounds higher as it approaches and lower as it recedes. This change in the observed frequency due to relative motion of source and/or observer is the **Doppler effect**. Let $v$ be the speed of sound relative to the *medium* (air), $f$ the source frequency, $v_s$ the source speed and $v_o$ the observer speed, both relative to the air.

![Wavefronts of a moving source](assets/ch016-doppler.svg)

### Moving source, stationary observer
The source emits wave crests every period $T=1/f$. During that time each crest travels $vT$ through the air, but the source also moves $v_sT$. For a source moving *toward* the observer, successive crests are emitted closer together by $v_sT$:
$$\lambda'=vT-v_sT=\frac{v-v_s}{f}.$$
The crests travel at speed $v$ relative to the air (and the observer is at rest in the air), so
$$f'=\frac{v}{\lambda'}=f\,\frac{v}{v-v_s}.$$
For a source moving *away*, $\lambda'=(v+v_s)/f$ and $f'=f\,v/(v+v_s)$.

### Moving observer, stationary source
The wavelength in the air is unchanged: $\lambda=v/f$. An observer moving *toward* the source meets crests at relative speed $v+v_o$, so
$$f'=\frac{v+v_o}{\lambda}=f\,\frac{v+v_o}{v}.$$
For an observer moving away, $f'=f(v-v_o)/v$.

### General formula (source and observer both moving)
Combining the two results gives one formula. The memory rule is: *choose the sign of each speed so that motion toward the other raises the frequency.*

$$\boxed{f'=f\,\frac{v\pm v_o}{v\mp v_s}}$$

Upper signs: observer moves toward the source (numerator $+$), and source moves toward the observer (denominator $-$). Lower signs for motion away.

Both motions are measured relative to the *air*. The formulas are not symmetric in $v_s$ and $v_o$: a moving source and a moving observer with the same relative speed give slightly different frequencies because the air itself is a preferred frame for sound.

The formulas assume the speeds lie along the line joining source and observer. If the velocity makes an angle $\varphi$ with that line, use the component $v\cos\varphi$.

### Reflection from a moving surface
A moving reflector (wall, car, blood cell) acts first as a *moving observer* and then as a *moving source*. If a stationary source of frequency $f$ sends sound to a reflector approaching at speed $u$:

1. Received by reflector: $f_1=f\,\dfrac{v+u}{v}$.
2. Re-emitted by the moving reflector (now a source moving toward the stationary detector): $f_2=f_1\dfrac{v}{v-u}$.

$$f_2=f\,\frac{v+u}{v-u}\approx f\left(1+\frac{2u}{v}\right)\quad(u\ll v).$$
The detector hears a beat of about $2uf/v$ between the direct and reflected waves.

### Wind
If the air moves, apply the formulas in the air's frame. A wind of speed $w$ blowing from source to observer makes the sound speed relative to the ground $v+w$, and relative to the air the velocities of source and observer are reduced by $w$. For a stationary source and observer the frequency is unchanged by wind (the crests arrive at the same rate), although the wavelength is changed.

### Limits
The formula for a source moving toward the observer fails as $v_s\to v$ ($f'\to\infty$): the crests pile up. For $v_s\geq v$ there is no formula of this kind; instead a shock wave appears.

---

## 16.7 Shock Waves and the Mach Cone
When a source moves faster than the wave speed ($v_s>v$), it outruns its own wavefronts. At time $t$ after emitting a wave from some point, the source is $v_st$ from that point while the wavefront is only a sphere of radius $vt$. The spheres emitted at all earlier times have a common envelope, a cone with the source at its apex. This is the **Mach cone**, the surface of the **shock wave**.

![Mach cone](assets/ch016-mach.svg)

From the right-angled triangle formed by the apex, the centre of a wavefront and a point where the wavefront touches the cone,
$$\sin\theta=\frac{vt}{v_st}=\frac{v}{v_s}=\frac{1}{M},\qquad M=\frac{v_s}{v}\ (\text{Mach number}).$$
$\theta$ is the half-angle of the cone. A faster source has a narrower cone.

The shock front carries a sudden rise and fall of pressure: a **sonic boom** is heard when the cone sweeps over the listener (not only at the moment the aircraft passes through Mach 1). Wakes of boats and the "crack" of a whip are the same phenomenon, with the Mach cone replaced by a $V$-shaped wake of water waves.

**Cherenkov radiation** is the electromagnetic analogue: a charged particle moving faster than the speed of light *in a medium* emits a cone of light, with $\cos\theta=c/(nv_s)$ (see optics and modern-physics chapters).

---

## 16.8 Ultrasound
**Ultrasound** is sound above 20 kHz; medical imaging uses 1–20 MHz.

- **Echo ranging (sonar, ultrasound imaging):** a pulse is emitted and the echo delay $\Delta t$ gives the distance $d=v\Delta t/2$. Bats and dolphins use this naturally.
- **Resolution:** details smaller than about one wavelength are not resolved. Higher frequency gives shorter wavelength and better resolution, but is absorbed more strongly, so deep organs need lower frequencies.
- **Reflection at boundaries.** The *acoustic impedance* of a medium is $Z=\rho v$. At normal incidence the fraction of intensity reflected at a boundary between media with $Z_1$ and $Z_2$ is
$$R=\left(\frac{Z_2-Z_1}{Z_2+Z_1}\right)^2.$$
Air–skin has a huge impedance mismatch (nearly 99.9% reflected), which is why a gel is used between the probe and skin.
- **Doppler ultrasound.** Blood cells moving at speed $u$ at angle $\varphi$ to the beam shift the frequency of the reflected sound by $\Delta f\approx\dfrac{2fu\cos\varphi}{v}$, used to measure blood-flow speed.
- **Other uses:** industrial flaw detection, cleaning baths, lithotripsy (breaking kidney stones), distance sensors.

---

## Worked Examples

### Example 1 — Speed of sound in air

**Given:**
- $T=20\,^\circ\text{C}=293.15$ K
- $\gamma=1.40$
- $M=0.02897$ kg/mol
- $R=8.314$ J/(mol·K)

**Find:** $v$.

**Solution:**

**Step 1 — Use the ideal-gas sound speed.**

$$v=\sqrt{\frac{\gamma RT}{M}}$$

**Step 2 — Substitute.**

$$v=\sqrt{\frac{1.40\times8.314\ \text{J/(mol·K)}\times293.15\ \text{K}}{0.02897\ \text{kg/mol}}}$$

$$v=\sqrt{1.178\times10^5\ \text{m}^2/\text{s}^2}=343\ \text{m/s}$$

**Check:** this matches the standard 343 m/s, and the linear rule $331+0.6\times20=343$ m/s agrees. ✓

**Answer:** $v=343$ m/s.

### Example 2 — Intensity from a point source

**Given:**
- Isotropic speaker, acoustic power $P=50$ W
- Distance $r=10$ m

**Find:** the intensity $I$ and the sound level $\beta$ at $r=10$ m.

**Solution:**

**Step 1 — Intensity.** The power spreads over a sphere of area $4\pi r^2$.

$$I=\frac{P}{4\pi r^2}=\frac{50\ \text{W}}{4\pi(10\ \text{m})^2}=0.0398\ \text{W/m}^2$$

**Step 2 — Sound level.**

$$\beta=10\log_{10}\frac{I}{10^{-12}}=10\log_{10}\frac{0.0398}{10^{-12}}$$

$$\beta=10\log_{10}(3.98\times10^{10})=106\ \text{dB}$$

**Check:** this is loud, as expected next to a 50 W acoustic source (real speakers are only a few per cent efficient). ✓

**Answer:** $I=0.0398$ W/m², $\beta=106$ dB.

### Example 3 — Decibels and distance

**Given:**
- Siren: $\beta_1=80$ dB at $r_1=2.0$ m
- $r_2=50$ m
- No absorption or reflections

**Find:** the level at 50 m.

**Solution:**

**Step 1 — Level change with distance.** Intensity follows the inverse-square law.

$$\beta_2=\beta_1-20\log_{10}\frac{r_2}{r_1}$$

**Step 2 — Substitute.**

$$\beta_2=80-20\log_{10}25=80-20(1.398)=52\ \text{dB}$$

**Check:** the distance is 25 times larger, so intensity falls by $25^2=625$.

$$10\log_{10}625=28\ \text{dB},\qquad 80-28=52\ \text{dB}\ ✓$$

**Answer:** $\beta_2=52$ dB.

### Example 4 — Adding sound levels

**Given:**
- Five identical machines, each giving 70 dB at a certain point

**Find:** the total level.

**Solution:**

**Step 1 — Intensity of one machine.**

$$I_1=10^{-12}\times10^{7}=10^{-5}\ \text{W/m}^2$$

**Step 2 — Total intensity.** Intensities add.

$$I=5\times10^{-5}\ \text{W/m}^2$$

**Step 3 — Total level.**

$$\beta=10\log_{10}\frac{5\times10^{-5}}{10^{-12}}=10\log_{10}(5\times10^{7})=77\ \text{dB}$$

**Check:**

$$70+10\log_{10}5=70+7.0=77\ \text{dB}\ ✓$$

**Answer:** $\beta=77$ dB.

### Example 5 — Pressure and displacement amplitude

**Given:**
- $f=1000$ Hz, $I=1.0\times10^{-6}$ W/m²
- Air: $\rho=1.204$ kg/m³, $v=343$ m/s

**Find:** the pressure amplitude $\Delta p_m$ and displacement amplitude $s_m$.

**Solution:**

**Step 1 — Pressure amplitude.**

$$\Delta p_m=\sqrt{2\rho vI}=\sqrt{2(1.204\ \text{kg/m}^3)(343\ \text{m/s})(1.0\times10^{-6}\ \text{W/m}^2)}=0.0287\ \text{Pa}$$

**Step 2 — Displacement amplitude.**

$$s_m=\frac{\Delta p_m}{\rho v\omega}=\frac{0.0287\ \text{Pa}}{(1.204\ \text{kg/m}^3)(343\ \text{m/s})(2\pi\times1000\ \text{s}^{-1})}$$

$$s_m=1.1\times10^{-8}\ \text{m}$$

**Check:** a 60 dB tone displaces air by only about 11 nm, tiny compared with a wavelength of 0.34 m. The pressure change is only $3\times10^{-7}$ of atmospheric pressure, so the ear is astonishingly sensitive. ✓

**Answer:** $\Delta p_m=0.0287$ Pa, $s_m=1.1\times10^{-8}$ m.

### Example 6 — Open pipe

**Given:**
- Open pipe, $L=0.600$ m
- $v=343$ m/s

**Find:** the first three resonant frequencies.

**Solution:**

**Step 1 — Resonance condition.** An open pipe supports all harmonics.

$$f_n=\frac{nv}{2L}=n\times\frac{343\ \text{m/s}}{1.20\ \text{m}}$$

**Step 2 — First three harmonics.**

$$f_1=285.8\ \text{Hz},\qquad f_2=571.7\ \text{Hz},\qquad f_3=857.5\ \text{Hz}$$

**Check:** the ratio $1:2:3$ is correct. The fundamental wavelength is $\lambda=2L=1.20$ m, and $285.8\times1.20=343$ m/s. ✓

**Answer:** $285.8$, $571.7$, $857.5$ Hz.

### Example 7 — Closed pipe and resonance tube

**Given:**
- Closed pipe, $L=0.600$ m
- Resonance tube with a 400 Hz fork; successive resonances at air-column lengths $0.200$ m and $0.620$ m

**Find:**
- (a) the closed pipe's frequencies
- (b) $v$ and the end correction in the tube experiment

**Solution:**

**Step 1 — Closed pipe (odd harmonics only).**

$$f_n=\frac{nv}{4L}=n(143)\ \text{Hz},\quad n\ \text{odd}$$

$$f=142.9,\ 428.8,\ 714.6\ \text{Hz}$$

**Step 2 — Wavelength from the tube.** Successive resonances differ by $\lambda/2$.

$$\frac\lambda2=0.620-0.200=0.420\ \text{m}\quad\Rightarrow\quad\lambda=0.840\ \text{m}$$

**Step 3 — Speed of sound.**

$$v=f\lambda=400\ \text{Hz}\times0.840\ \text{m}=336\ \text{m/s}$$

**Step 4 — End correction.** The first resonance satisfies $L_1+e=\lambda/4$.

$$e=0.210-0.200=0.010\ \text{m}$$

**Check:** $e\approx0.6r$ gives $r\approx1.7$ cm, a reasonable tube. The air was probably colder than 20 °C ($336$ m/s corresponds to about 8 °C). ✓

**Answer:** (a) $142.9$, $428.8$, $714.6$ Hz; (b) $v=336$ m/s, $e=0.010$ m.

### Example 8 — Beats and tuning

**Given:**
- 440 Hz fork and a guitar string give 3 beats per second
- After tightening the string slightly, 5 beats per second

**Find:** the original string frequency.

**Solution:**

**Step 1 — Two candidates.**

$$f=440\pm3\ \text{Hz}\quad\Rightarrow\quad 437\ \text{Hz or }443\ \text{Hz}$$

**Step 2 — Effect of tightening.** Tightening raises the frequency, since $f\propto\sqrt T$.

- If the string were at 437 Hz, rising toward 440 Hz would *reduce* the beat rate.
- The beat rate increased, so the string was **443 Hz**, moving further away to 445 Hz.

**Check:** an increase from 3 to 5 beats/s means the frequency rose by 2 Hz, consistent. ✓

**Answer:** $f=443$ Hz.

### Example 9 — Doppler, moving source

**Given:**
- Siren $f=500$ Hz on an ambulance moving at $v_s=30$ m/s
- Stationary observer, $v=343$ m/s

**Find:** the frequencies heard while approaching and receding.

**Solution:**

**Step 1 — Approaching.**

$$f_{\text{approach}}=500\times\frac{343}{343-30}=548\ \text{Hz}$$

**Step 2 — Receding.**

$$f_{\text{recede}}=500\times\frac{343}{343+30}=500\times\frac{343}{373}=460\ \text{Hz}$$

**Check:** the shift is asymmetric (+48 Hz and −40 Hz), as expected from the formula. The drop in pitch is 88 Hz, about a whole tone and a half. ✓

**Answer:** $548$ Hz approaching, $460$ Hz receding.

### Example 10 — Source and observer both moving; and a reflector

**Given:**
- (a) 1000 Hz horn on a car moving at 20 m/s toward a cyclist moving at 10 m/s toward the car
- (b) A bat emits 40.0 kHz while flying at $u=15$ m/s straight toward a flat wall
- $v=343$ m/s

**Find:**
- (a) the frequency the cyclist hears
- (b) the frequency of the echo the bat hears

**Solution:**

**Part (a) — Both approach each other.**

$$f'=1000\times\frac{343+10}{343-20}=1000\times\frac{353}{323}=1093\ \text{Hz}$$

**Part (b), Step 1 — Frequency received by the wall.** The wall is stationary and the *source* approaches.

$$f_1=f\,\frac{v}{v-u}$$

**Part (b), Step 2 — Frequency heard by the bat.** The bat is an observer approaching the wall.

$$f_2=f_1\,\frac{v+u}{v}$$

**Part (b), Step 3 — Combine and evaluate.**

$$f_2=40.0\times\frac{343+15}{343-15}=40.0\times\frac{358}{328}=43.66\ \text{kHz}$$

**Part (b), Step 4 — Shift.**

$$\Delta f=3.66\ \text{kHz}$$

**Check:** the approximation $2uf/v=2(15)(40)/343=3.50$ kHz is close to the exact 3.66 kHz. ✓

**Answer:** (a) $1093$ Hz; (b) $43.66$ kHz (shift $3.66$ kHz).

### Example 11 — Mach cone and sonic boom

**Given:**
- Jet at height $h=8000$ m flying horizontally at $v_s=2v$
- Speed of sound $v=300$ m/s

**Find:** the cone angle and the horizontal distance $x$ by which the plane is ahead of the listener when the boom is heard.

**Solution:**

**Step 1 — Cone angle.**

$$\sin\theta=\frac{v}{v_s}=\frac12\quad\Rightarrow\quad\theta=30^\circ$$

**Step 2 — Distance ahead.** The listener is on the cone surface, which trails the plane at angle $\theta$ from its path.

$$\tan\theta=\frac hx$$

$$x=\frac{h}{\tan30^\circ}=\frac{8000\ \text{m}}{0.577}=1.39\times10^4\ \text{m}$$

**Check:** the boom arrives when the plane is already 13.9 km past the point overhead, i.e. a time later of

$$\frac{x}{v_s}=\frac{13.9\ \text{km}}{600\ \text{m/s}}=23\ \text{s}$$

The shock front travels the perpendicular distance $h\cos\theta=6.9$ km at 300 m/s in 23 s, matching. ✓

**Answer:** $\theta=30^\circ$, $x=1.39\times10^4$ m.

### Example 12 — Calculus: spherical wave with absorption

**Given:**
- Isotropic source of power $P$
- Medium absorbs intensity at rate $\alpha$: $\dfrac{dI}{dr}=-\dfrac{2I}{r}-\alpha I$

**Find:** $I(r)$.

**Solution:**

**Step 1 — Separate variables.**

$$\frac{dI}{I}=-\left(\frac2r+\alpha\right)dr$$

**Step 2 — Integrate.**

$$\ln I=-2\ln r-\alpha r+C\quad\Rightarrow\quad I=\frac{K}{r^2}e^{-\alpha r}$$

**Step 3 — Fix the constant.** Close to the source absorption is negligible, so $I\to P/(4\pi r^2)$, giving $K=P/4\pi$.

$$I(r)=\frac{P}{4\pi r^2}e^{-\alpha r}$$

**Check:** when $\alpha=0$ this reduces to the inverse-square law. Numerically, with $P=2.0$ W and $\alpha=0.010$ m⁻¹, the level falls to 60 dB ($I=10^{-6}$ W/m²) at $r\approx170$ m instead of 564 m without absorption. ✓

**Answer:** $I(r)=\dfrac{P}{4\pi r^2}e^{-\alpha r}$.

---

## Common Mistakes
- Adding decibels directly: two 60 dB sources do not give 120 dB; add *intensities* (63 dB).
- Using $\beta=10\log_{10}(I/I_0)$ with $I$ in the wrong units or $I_0$ forgotten. Level *differences* need only intensity ratios.
- Mixing up the Doppler signs. Think physically: approaching raises $f'$, so the numerator should be larger or the denominator smaller.
- Treating the source speed and observer speed as relative to each other rather than relative to the air.
- Forgetting that the reflector problem needs *two* Doppler shifts (receive, then re-emit).
- Using $\sin\theta=v_s/v$ for the Mach cone; it is $\sin\theta=v/v_s$ and requires $v_s>v$.
- Closed-pipe error: using $f=nv/2L$ with all $n$, or forgetting that the pipe supports only odd harmonics and has a fundamental $v/4L$.
- Using the speed of sound in air at 0 °C regardless of temperature; use $v\propto\sqrt T$ (kelvin!).
- Thinking the speed of sound depends on frequency or on loudness; in a given gas it depends only on $T$ and composition.
- Saying beats occur at the average frequency. The *tone* is at the average; the *loudness* beats at $\lvert f_1-f_2\rvert$.

---

## Practice Sets
Use $v=343$ m/s, $\rho_{\text{air}}=1.204$ kg/m³ and $I_0=10^{-12}$ W/m² unless stated.

### Level A — Basic
1. Using $v=331+0.6\,\theta$ m/s, find the speed of sound in air at 30 °C.
2. You shout at a cliff and hear the echo 2.4 s later. How far away is the cliff?
3. Lightning is seen, and thunder is heard 6.0 s later. How far away was the strike?
4. A 256 Hz tuning fork is sounded in air. Find its wavelength.
5. A sound has intensity 0.020 W/m². What is its level in dB?
6. A sound has level 60 dB. What is its intensity?
7. A 100 W isotropic source: find the intensity at 5.0 m.
8. An open pipe is 0.85 m long. What is its fundamental frequency?
9. A closed pipe is 0.50 m long. What is its fundamental frequency?
10. A 512 Hz fork and a 508 Hz fork are sounded together. How many beats per second?
11. A 700 Hz siren moves toward you at 25 m/s. What frequency do you hear?
12. A plane flies at Mach 1.5. Find the half-angle of its Mach cone.

### Level B — Standard
1. Find the speed of sound in helium ($\gamma=5/3$, $M=4.00\times10^{-3}$ kg/mol) at 20 °C. Compare to air.
2. A siren reads 80 dB at 2.0 m. Find its level at 50 m (point source, no absorption).
3. Five machines, each producing 70 dB at a location, run together. What is the total level?
4. Find the pressure amplitude of an 85 dB sound in air.
5. A guitar string 0.65 m long has tension 60 N and linear density 1.2 g/m. Find its fundamental frequency.
6. An open pipe resonates at its third harmonic at 1200 Hz. How long is it?
7. A closed pipe has two consecutive resonances at 300 Hz and 500 Hz. Find the fundamental and the pipe length.
8. A guitarist plays a string against a 440 Hz fork and hears 3 beats/s. After tightening, she hears 5 beats/s. What was the string's initial frequency? (Compare Example 8, but derive it yourself.)
9. A stationary 600 Hz source; an observer walks toward it at 5.0 m/s. Find the observed frequency.
10. A 400 Hz source moves at 20 m/s toward an observer who moves away from it at 10 m/s along the same line (the observer is ahead of the source and moving in the same direction as the source). Find the frequency heard.
11. A 40.0 kHz ultrasonic transmitter is aimed at a wall approaching at 3.0 m/s. Find the frequency of the reflected sound as measured at the transmitter, and the shift.
12. A supersonic jet at altitude 8.0 km flies at Mach 2 (sound speed 300 m/s). How far beyond your location (horizontally) is the jet when you hear the boom? (Take your position directly beneath its path.)

### Level C — Challenge
1. A point source radiates sound of power $P$. Show that the displacement amplitude at distance $r$ is $s_m=\dfrac{1}{2\pi f r}\sqrt{\dfrac{P}{2\pi\rho v}}$. Evaluate $s_m$ at 3.0 m for $P=0.10$ W, $f=500$ Hz in air.
2. In a resonance-tube experiment with a 512 Hz fork, successive resonances are at air-column lengths 16.0 cm and 48.7 cm (in air at some temperature). Find the speed of sound, the temperature (assume $v=331\sqrt{T/273}$), and the end correction.
3. An organ pipe (open–open) is tuned to 440 Hz at 20 °C. If the room warms to 30 °C, find the new frequency (neglect the pipe's thermal expansion). Show that for small changes $\Delta f/f\approx\frac12\Delta T/T$.
4. A source of frequency $f$ moves with speed $u$ toward a stationary observer while a wind of speed $w$ blows from the source towards the observer. Show that the observed frequency is $f\dfrac{v+w}{v+w-u}$ and evaluate it for $f=500$ Hz, $u=30$ m/s, $w=10$ m/s.
5. A small speaker of frequency $f$ is whirled in a horizontal circle of radius $R$ with angular speed $\omega$, with $\omega R=0.20\,v$. A distant observer in the plane of the circle hears the frequency vary between a maximum and a minimum. Find their ratio. (Neglect the observer's own motion.)
6. A source of frequency $f_0=1000$ Hz moves at $u=5.0$ m/s straight toward a large wall. A stationary listener stands behind the source, on the line joining source and wall. Find the beat frequency between the sound he hears directly from the source and the sound reflected by the wall (assume the reflected sound reaches him unaltered in frequency by his position).
7. Starting from $v=\sqrt{B/\rho}$, show that for an ideal gas $v=\sqrt{\gamma RT/M}$ using adiabatic bulk modulus $B=\gamma p$. Compute the value Newton would have found with the isothermal $B=p$ at 20 °C, $p=1.013\times10^5$ Pa.
8. An isotropic source of power 2.0 W is in a medium where intensity is absorbed as $I=\dfrac{P}{4\pi r^2}e^{-\alpha r}$ with $\alpha=0.010\ \text{m}^{-1}$. Find the distance at which the level is 60 dB, and compare with the lossless distance. (You will need to solve numerically.)

---

## Chapter Summary
- Sound is a longitudinal pressure wave; pressure variation lags displacement by $90^\circ$; $\Delta p_m=\rho v\omega s_m$.
- $v=\sqrt{B/\rho}$; for gases $v=\sqrt{\gamma RT/M}$, proportional to $\sqrt T$.
- Intensity $I=P/A=\Delta p_m^2/(2\rho v)=\tfrac12\rho v\omega^2s_m^2$; for a point source $I\propto1/r^2$.
- Level $\beta=10\log_{10}(I/I_0)$ dB; add intensities, not decibels.
- Strings and open pipes: $f_n=nv/2L$ ($n=1,2,3,\dots$). Closed pipes: $f_n=nv/4L$ (odd $n$ only). End correction $e\approx0.6r$.
- Beats: $f_{\text{beat}}=\lvert f_1-f_2\rvert$.
- Doppler effect: $f'=f\dfrac{v\pm v_o}{v\mp v_s}$; reflector: $f'=f\dfrac{v+u}{v-u}$.
- Shock waves arise when $v_s>v$; $\sin\theta=v/v_s=1/M$.
- Ultrasound is used for ranging, imaging and flow measurement; reflection depends on impedance $Z=\rho v$.

---

## Formula Sheet
| Quantity | Formula | Symbols |
|---|---|---|
| Speed of sound (fluid) | $v=\sqrt{B/\rho}$ | $B$ bulk modulus, $\rho$ density |
| Speed (ideal gas) | $v=\sqrt{\gamma RT/M}$ | $T$ kelvin, $M$ kg/mol |
| Air (approximate) | $v\approx331+0.6\,\theta$ m/s | $\theta$ in °C |
| Displacement wave | $s=s_m\cos(kx-\omega t)$ | $k=2\pi/\lambda$ |
| Pressure wave | $\Delta p=\Delta p_m\sin(kx-\omega t)$, $\Delta p_m=\rho v\omega s_m$ | $\Delta p_m$ pressure amplitude |
| Intensity | $I=P/A=\Delta p_m^2/(2\rho v)=\tfrac12\rho v\omega^2s_m^2$ | W/m² |
| Point source | $I=P/(4\pi r^2)$ | $r$ distance |
| Level | $\beta=10\log_{10}(I/I_0)$ | $I_0=10^{-12}$ W/m² |
| Level change with distance | $\beta_2-\beta_1=-20\log_{10}(r_2/r_1)$ | |
| String / open pipe | $f_n=nv/2L$ | $n=1,2,3,\dots$ |
| Closed pipe | $f_n=nv/4L$ | $n=1,3,5,\dots$ |
| Beats | $f_b=\lvert f_1-f_2\rvert$ | |
| Doppler | $f'=f(v\pm v_o)/(v\mp v_s)$ | upper sign: approaching |
| Reflection from moving wall | $f'=f(v+u)/(v-u)$ | $u$ wall speed |
| Mach cone | $\sin\theta=v/v_s$ | $M=v_s/v$ |
| Impedance reflection | $R=\big[(Z_2-Z_1)/(Z_2+Z_1)\big]^2$ | $Z=\rho v$ |

---

## Answer Key

### Level A
1. 349 m/s.
2. $d=vt/2=343\times2.4/2=412$ m.
3. $343\times6.0=2.06$ km (light delay is negligible).
4. $\lambda=343/256=1.34$ m.
5. $\beta=10\log_{10}(0.020/10^{-12})=103$ dB.
6. $I=10^{-6}$ W/m².
7. $100/(4\pi\cdot25)=0.318$ W/m².
8. $f_1=343/(2\times0.85)=202$ Hz.
9. $f_1=343/(4\times0.50)=171.5$ Hz.
10. 4 beats/s.
11. $700\times343/318=755$ Hz.
12. $\theta=\sin^{-1}(1/1.5)=41.8^\circ$.

### Level B
1. $v=1008$ m/s (about 2.9 times air's 343 m/s).
2. 52 dB.
3. 77 dB.
4. $I=3.16\times10^{-4}$ W/m², $\Delta p_m=0.511$ Pa.
5. $v=\sqrt{60/0.0012}=223.6$ m/s; $f_1=223.6/1.30=172$ Hz.
6. $L=3v/2f=0.429$ m.
7. $f_1=100$ Hz (since $500-300=2f_1$); $L=v/4f_1=0.858$ m.
8. 443 Hz.
9. $600\times348/343=608.7$ Hz.
10. $400\times(343-10)/(343-20)=412.4$ Hz.
11. $f'=40.0\times346/340=40.706$ kHz; shift 706 Hz.
12. $\sin\theta=1/2$, so $x=h/\tan30^\circ=13.9$ km.

### Level C
- **C1.** $s_m=6.6\times10^{-7}$ m
  - $I=P/4\pi r^2=\tfrac12\rho v\omega^2s_m^2$, so $s_m=\dfrac{1}{\omega r}\sqrt{\dfrac{P}{2\pi\rho v}}$
  - With $\omega=2\pi f$ this gives the stated form
  - $\sqrt{0.10/(2\pi\cdot1.204\cdot343)}=6.2\times10^{-3}$
  - Divide by $2\pi(500)(3.0)=9425$: $s_m=6.6\times10^{-7}$ m
- **C2.** $v=335$ m/s, $T\approx279.7$ K ($\approx6.5$ °C), $e=0.0035$ m
  - $\lambda/2=0.487-0.160=0.327$ m, so $\lambda=0.654$ m
  - $v=512\times0.654=335$ m/s
  - $T=273(335/331)^2=279.7$ K
  - $e=\lambda/4-0.160=0.1635-0.160=0.0035$ m
- **C3.** $f'=447.4$ Hz; $\Delta f/f\approx\tfrac12\Delta T/T=1.7\%$
  - $f'=440\sqrt{303.15/293.15}=447.4$ Hz
  - $f\propto\sqrt T\Rightarrow df/f=\tfrac12dT/T$
  - $\tfrac12(10/293)=1.7\%$
- **C4.** $f'=f\dfrac{v+w}{v+w-u}=546$ Hz
  - In the air's frame the source moves at $u-w$ toward the observer
  - The wind carries the observer backward relative to the air, so he moves at $w$ toward the source
  - $f'=f(v+w)/(v-(u-w))=f(v+w)/(v+w-u)$
  - $500\times353/323=546$ Hz
- **C5.** Ratio $=1.5$
  - Maximum (source moving toward observer): $f_{\max}=fv/(v-\omega R)$
  - Minimum (moving away): $f_{\min}=fv/(v+\omega R)$
  - Ratio $=(v+\omega R)/(v-\omega R)=1.2/0.8=1.5$
- **C6.** $f_b\approx29$ Hz
  - Direct (source moving away): $f_d=f_0v/(v+u)$
  - Reflected (wall stationary, source approaching): $f_r=f_0v/(v-u)$
  - $f_b=f_r-f_d=\dfrac{2f_0vu}{v^2-u^2}=29.2$ Hz
- **C7.** Newton's isothermal value is $v=290$ m/s
  - $B=-V\,dp/dV$ with $pV^\gamma=\text{const}\Rightarrow dp/dV=-\gamma p/V\Rightarrow B=\gamma p$
  - $\rho=pM/RT\Rightarrow v=\sqrt{\gamma RT/M}$
  - Isothermal: $v=\sqrt{p/\rho}=\sqrt{1.013\times10^5/1.204}=290$ m/s, lower by the factor $\sqrt{1.4}$
- **C8.** $r\approx170$ m with absorption; $564$ m lossless
  - Solve $2e^{-0.01r}/(4\pi r^2)=10^{-6}$ numerically: $r\approx170$ m
  - Lossless: $r=\sqrt{2/(4\pi\times10^{-6})}=564$ m
