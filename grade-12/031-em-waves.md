# Chapter 31 — Electromagnetic Waves
*Grade 12*

## Learning Goals
By the end of this chapter you will be able to:
- Explain why Ampère's law is incomplete for a charging capacitor, and define the displacement current that fixes it.
- State Maxwell's four equations in integral form (in vacuum and with sources) and say in words what each one means.
- Derive the wave equation for $E$ and $B$ from Maxwell's equations, obtain $c=1/\sqrt{\mu_0\varepsilon_0}$, and describe the transverse nature of the waves.
- Prove that $E=cB$ for a plane wave, that the fields are in phase, and that the electric and magnetic energy densities are equal.
- Calculate energy flow with the Poynting vector, and the intensity $I=\tfrac12\varepsilon_0cE_0^2$.
- Calculate momentum and radiation pressure for absorbing and reflecting surfaces.
- Describe the electromagnetic spectrum, the sources and uses of each band, and how the wave speed changes in a medium.
- Describe plane-polarized and unpolarized light and use a polarizer at an introductory level.

## Key Terms
**displacement current**, **Maxwell's equations**, **Gauss's law (electric and magnetic)**, **Faraday's law**, **Ampère–Maxwell law**, **plane wave**, **transverse wave**, **speed of light $c$**, **wave equation**, **Poynting vector**, **intensity**, **energy density**, **radiation pressure**, **electromagnetic spectrum**, **refractive index**, **polarization**, **polarizer**.

---

## 1. Why a Wave Was Expected: Maxwell's Insight

By the 1860s the following laws had been established by experiment:
1. **Coulomb/Gauss:** electric charges produce electric fields.
2. **No magnetic monopoles:** magnetic field lines never begin or end.
3. **Faraday:** a changing magnetic flux induces an electric field (this is [electromagnetic induction](029-induction.md)).
4. **Ampère:** currents produce magnetic fields ([Chapter 28](028-magnetic-sources.md)).

Faraday's law says *a changing $B$ creates $E$*. Maxwell realised that Ampère's law, in its original form, was *inconsistent* in situations where the current is not steady, and that the cure was a term saying *a changing $E$ creates $B$*. With both terms present the equations allow a self-sustaining disturbance in which each field continually regenerates the other, a wave that can travel through empty space. When he calculated its speed from laboratory measurements of electric and magnetic constants, it came out equal to the measured speed of light. Light, he concluded, is an electromagnetic wave. Heinrich Hertz generated and detected radio waves in 1887, confirming the prediction.

---

## 2. The Displacement Current

### 2.1 The problem
Ampère's law in its steady-current form is
$$\oint\vec B\cdot d\vec l=\mu_0I_{\text{enc}},$$
where $I_{\text{enc}}$ is the current through *any* surface bounded by the loop. For steady currents every such surface gives the same $I_{\text{enc}}$. Now consider a capacitor being charged by a current $I$ (Figure 1). Take a circular loop $C$ around the wire.

![Two surfaces bounded by the same loop around a charging capacitor](assets/ch031-displacement.svg)

- Surface $S_1$, a flat disc, is pierced by the wire: $I_{\text{enc}}=I$.
- Surface $S_2$, a bag-shaped surface passing between the plates, is crossed by *no* conduction current: $I_{\text{enc}}=0$.

Both surfaces have the same boundary, yet Ampère's law would give two different answers for $\oint\vec B\cdot d\vec l$. Something is missing.

### 2.2 The remedy
Between the plates the electric flux changes with time. For plates of area $A$ carrying charge $Q$, the field is $E=Q/(\varepsilon_0A)$ and the flux is $\Phi_E=EA=Q/\varepsilon_0$. Differentiating,
$$\varepsilon_0\frac{d\Phi_E}{dt}=\frac{dQ}{dt}=I .$$
The changing electric flux in the gap has *exactly the same value* as the current in the wire. Maxwell defined the **displacement current**
$$\boxed{I_d=\varepsilon_0\frac{d\Phi_E}{dt}}$$
and modified Ampère's law to the **Ampère–Maxwell law**:
$$\boxed{\oint\vec B\cdot d\vec l=\mu_0\left(I_{\text{enc}}+\varepsilon_0\frac{d\Phi_E}{dt}\right)}.$$
Now surface $S_1$ gives $\mu_0I+0$ and $S_2$ gives $0+\mu_0I$. They agree.

**Why it works.** Displacement current is not a flow of charge; it is a changing electric field, which produces a magnetic field in the same way as a real current. The fields really exist: inside a charging parallel-plate capacitor of radius $R$, the magnetic field at radius $r\lt R$ is found by applying the law to a circle of radius $r$ coaxial with the plates. The flux through the circle is $E\pi r^2$ and $I_d=\varepsilon_0\pi r^2\,dE/dt$. Using $I=\varepsilon_0\pi R^2\,dE/dt$ (so that $I_d$ through the whole plate area equals $I$):
$$B(2\pi r)=\mu_0\varepsilon_0\pi r^2\frac{dE}{dt}\ \Rightarrow\ B=\frac{\mu_0I\,r}{2\pi R^2}\quad(r\lt R).$$
For $r>R$ it is exactly the field of a long wire carrying $I$: $B=\mu_0I/2\pi r$, the same as outside the wire, as it must be. The magnetic field is continuous at the plate edge.

---

## 3. Maxwell's Equations

Together with the Lorentz force $\vec F=q(\vec E+\vec v\times\vec B)$, the following four equations describe all of classical electromagnetism. In integral form:

| # | Name | Equation | Meaning |
|---|---|---|---|
| 1 | Gauss's law for $E$ | $\displaystyle\oint\vec E\cdot d\vec A=\frac{Q_{\text{enc}}}{\varepsilon_0}$ | charges are sources of $\vec E$ |
| 2 | Gauss's law for $B$ | $\displaystyle\oint\vec B\cdot d\vec A=0$ | no magnetic monopoles |
| 3 | Faraday's law | $\displaystyle\oint\vec E\cdot d\vec l=-\frac{d\Phi_B}{dt}$ | changing $B$ induces $E$ |
| 4 | Ampère–Maxwell | $\displaystyle\oint\vec B\cdot d\vec l=\mu_0I_{\text{enc}}+\mu_0\varepsilon_0\frac{d\Phi_E}{dt}$ | currents and changing $E$ make $B$ |

In empty space ($Q_{\text{enc}}=0$, $I_{\text{enc}}=0$), the equations are beautifully symmetric: the right-hand sides of (3) and (4) differ only by constants and a sign. A changing $E$ creates a $B$ that circulates around it; a changing $B$ creates an $E$ that circulates around it, and the sign difference (Lenz's law) is exactly what allows a stable travelling wave instead of a runaway.

**Qualitative consequences.**
- (1) and (2) imply that $E$ and $B$ of a wave are *transverse* in free space.
- (3) and (4) link the *time* variation of one field to the *space* variation (curl) of the other, which is the structure of a wave equation.
- Static fields are the special case where all time derivatives vanish.

In differential form ($\nabla\cdot\vec E=\rho/\varepsilon_0$, $\nabla\cdot\vec B=0$, $\nabla\times\vec E=-\partial\vec B/\partial t$, $\nabla\times\vec B=\mu_0\vec J+\mu_0\varepsilon_0\partial\vec E/\partial t$) these are the equations you will meet in university courses.

---

## 4. Derivation of the Electromagnetic Wave Equation

Consider a region of vacuum and look for a **plane wave** travelling in the $+x$ direction, with $\vec E=E_y(x,t)\,\hat y$ and $\vec B=B_z(x,t)\,\hat z$ depending only on $x$ and $t$. (The directions are consistent with the transversality demanded by laws 1 and 2: $\partial E_y/\partial y=0$ so $\nabla\cdot\vec E=0$.)

![Loops used to derive the wave equation](assets/ch031-loops.svg)

### Step 1: Faraday's law
Take a thin rectangle in the $xy$-plane of width $dx$ and height $h$. The circulation of $\vec E$ is nonzero only along the two vertical sides:
$$\oint\vec E\cdot d\vec l=E_y(x+dx,t)\,h-E_y(x,t)\,h=\frac{\partial E_y}{\partial x}\,h\,dx .$$
The flux through the loop is $B_zh\,dx$, so $-d\Phi_B/dt=-\dfrac{\partial B_z}{\partial t}h\,dx$. Hence
$$\boxed{\frac{\partial E_y}{\partial x}=-\frac{\partial B_z}{\partial t}}.\tag{4.1}$$

### Step 2: Ampère–Maxwell law
Take a thin rectangle in the $xz$-plane of width $dx$ and length $w$ along $z$. Its normal is along $y$ (right-hand rule, traversed so that the flux of $E_y$ is positive). Only the sides along $z$ contribute, and with the orientation chosen,
$$\oint\vec B\cdot d\vec l=B_z(x,t)\,w-B_z(x+dx,t)\,w=-\frac{\partial B_z}{\partial x}\,w\,dx .$$
The right side is $\mu_0\varepsilon_0\dfrac{d\Phi_E}{dt}=\mu_0\varepsilon_0\dfrac{\partial E_y}{\partial t}\,w\,dx$ (no conduction current). Hence
$$\boxed{-\frac{\partial B_z}{\partial x}=\mu_0\varepsilon_0\frac{\partial E_y}{\partial t}}.\tag{4.2}$$

### Step 3: Eliminate $B$
Differentiate (4.1) with respect to $x$ and (4.2) with respect to $t$:
$$\frac{\partial^2E_y}{\partial x^2}=-\frac{\partial^2B_z}{\partial x\,\partial t},\qquad -\frac{\partial^2B_z}{\partial t\,\partial x}=\mu_0\varepsilon_0\frac{\partial^2E_y}{\partial t^2}.$$
Since mixed partial derivatives commute,
$$\boxed{\frac{\partial^2E_y}{\partial x^2}=\mu_0\varepsilon_0\frac{\partial^2E_y}{\partial t^2}}.$$
Likewise, differentiating (4.1) in $t$ and (4.2) in $x$ gives the identical equation for $B_z$.

### Step 4: The speed
The standard one-dimensional wave equation is $\partial^2y/\partial x^2=(1/v^2)\,\partial^2y/\partial t^2$, whose solutions are $f(x\mp vt)$ ([Chapter 15](../grade-11/015-waves.md)). Comparing,
$$\boxed{c=\frac1{\sqrt{\mu_0\varepsilon_0}}}.$$
Numerically $\mu_0=4\pi\times10^{-7}\ \text{N/A}^2$ and $\varepsilon_0=8.854\times10^{-12}\ \text{C}^2/\text{N·m}^2$ give $c=2.998\times10^8\ \text{m/s}$. (Today $c$ is *defined* to be exactly $299\,792\,458$ m/s and the metre is derived from it.)

**Why it works.** The constants $\varepsilon_0$ and $\mu_0$ were measured in electrostatic and magnetostatic experiments with capacitors and magnets, which had nothing to do with light. That the combination $1/\sqrt{\mu_0\varepsilon_0}$ equals the speed of light was the great unification of electricity, magnetism and optics.

### Step 5: Harmonic solution and $E=cB$
A sinusoidal travelling solution is
$$E_y=E_0\sin(kx-\omega t),\qquad k=\frac{2\pi}\lambda,\ \omega=2\pi f,\ \omega=ck,\ c=f\lambda.$$
From (4.1): $\partial B_z/\partial t=-\partial E_y/\partial x=-kE_0\cos(kx-\omega t)$. Integrating over time,
$$B_z=\frac{k}{\omega}E_0\sin(kx-\omega t)=\frac{E_0}{c}\sin(kx-\omega t)=B_0\sin(kx-\omega t).$$
Therefore
$$\boxed{E=cB,\quad E_0=cB_0}$$
at every point and every instant, and the fields are *in phase*: they reach maxima and zeros together. (Check with (4.2): $-\partial B_z/\partial x=-kB_0\cos(\ldots)$ and $\mu_0\varepsilon_0\,\partial E_y/\partial t=-\omega E_0\cos(\ldots)/c^2$; equality requires $kB_0=\omega E_0/c^2$, i.e. $B_0=E_0/c$ ✓.)

![A linearly polarized plane electromagnetic wave](assets/ch031-em-wave.svg)

### Properties of electromagnetic waves
1. **Transverse:** $\vec E\perp\vec B\perp$ direction of propagation. The direction of travel is that of $\vec E\times\vec B$.
2. **Speed in vacuum:** $c$ for all frequencies and independent of the motion of the source or observer (the root of special relativity, [Chapter 35](035-relativity.md)).
3. **$E=cB$** and in phase.
4. **No medium needed.** The "luminiferous ether" of 19th-century physics turned out to be unnecessary.
5. **Carry energy and momentum.**
6. **In a medium** with permittivity $\varepsilon=\varepsilon_r\varepsilon_0$ and permeability $\mu=\mu_r\mu_0$ the speed becomes $v=1/\sqrt{\mu\varepsilon}=c/n$ with refractive index $n=\sqrt{\varepsilon_r\mu_r}$ (for most transparent materials $\mu_r\approx1$, so $n\approx\sqrt{\varepsilon_r}$, where $\varepsilon_r$ is evaluated at the light frequency). The frequency stays fixed, so the wavelength becomes $\lambda=\lambda_0/n$.

### How waves are produced
An electromagnetic wave is radiated by *accelerating* charges. A static charge has only an electric field; a steady current has a magnetic field, but neither radiates. An oscillating charge (as in a dipole antenna fed by an AC source, or an electron oscillating in an atom) produces changing $\vec E$ and $\vec B$ that detach and propagate outward. The radiation field falls as $1/r$ while the energy flux falls as $1/r^2$. A half-wave dipole antenna has length about $\lambda/2$ so the current surges at its resonance.

---

## 5. Energy in an Electromagnetic Wave: The Poynting Vector

### 5.1 Energy densities
Recall the energy density of an electric field, $u_E=\tfrac12\varepsilon_0E^2$ (Chapter 24) and of a magnetic field, $u_B=B^2/2\mu_0$ (Chapter 29). Using $B=E/c$ and $c^2=1/\mu_0\varepsilon_0$:
$$u_B=\frac{E^2}{2\mu_0c^2}=\frac{\varepsilon_0E^2}{2}=u_E.$$
So the energy in a plane wave is shared *equally* between the two fields:
$$u=u_E+u_B=\varepsilon_0E^2=\frac{B^2}{\mu_0}=\frac{EB}{\mu_0c}.$$

### 5.2 Energy flux
In time $dt$ the wave advances $c\,dt$, so the energy crossing area $A$ (perpendicular to the direction of travel) is that contained in a volume $A\,c\,dt$:
$$S=\frac{u\,A\,c\,dt}{A\,dt}=uc=\varepsilon_0cE^2=\frac{EB}{\mu_0}.$$
In vector form, the **Poynting vector**
$$\boxed{\vec S=\frac1{\mu_0}\vec E\times\vec B}$$
gives the direction and rate of energy flow (W/m²) at any point, for any electromagnetic field, not only plane waves.

### 5.3 Intensity
$S$ oscillates as $\sin^2(kx-\omega t)$ whose average is $\tfrac12$. The **intensity** (average power per unit area) is
$$\boxed{I=\langle S\rangle=\tfrac12\varepsilon_0cE_0^2=\frac{E_0B_0}{2\mu_0}=\frac{cB_0^2}{2\mu_0}=\varepsilon_0cE_{\text{rms}}^2}.$$
For a point source radiating total power $P$ equally in all directions, $I=P/4\pi r^2$ (the inverse-square law), and $E_0\propto1/r$.

The quantity $Z_0=\sqrt{\mu_0/\varepsilon_0}=377\ \Omega$ is called the *impedance of free space*, and $E_0/H_0=Z_0$ where $H_0=B_0/\mu_0$. Then $I=E_0^2/(2Z_0)$.

**Energy flows into a current-carrying wire.** Consider a straight resistive wire (radius $a$, length $\ell$, resistance $R$) carrying current $I$. Inside the wire $E=IR/\ell$ (along the wire), and at the surface $B=\mu_0I/2\pi a$ circles the wire. Then $\vec E\times\vec B$ points *radially inward*, with magnitude $S=EB/\mu_0=\dfrac{I^2R}{2\pi a\ell}$. Multiplying by the surface area $2\pi a\ell$ gives $I^2R$: the Joule heat is delivered to the wire through its side surface by the fields (Example 6).

---

## 6. Momentum and Radiation Pressure

Electromagnetic waves carry momentum. A wave segment containing energy $U$ carries momentum
$$p=\frac Uc.$$

**Heuristic derivation.** Let a wave fall on a conducting sheet that absorbs it completely. The electric field drives a current density in the sheet; an electron (charge $q$) moving with velocity $v$ along $\vec E$ feels a magnetic force of magnitude $qvB$ along the direction of propagation. The power absorbed by the electron from the field is $qvE$. The force along the propagation direction is therefore $qvB=(qvE)/c$, i.e. the force equals the absorbed power divided by $c$. Summed over all electrons, the force $F=P_{\text{abs}}/c$.

Thus for a beam of intensity $I$ falling normally on area $A$:
- **Perfect absorber:** $F=IA/c$, so the **radiation pressure** is $\boxed{p_{\text{rad}}=I/c}$.
- **Perfect reflector:** the momentum reverses, so $\boxed{p_{\text{rad}}=2I/c}$.
- **Oblique incidence at angle $\theta$ from the normal** (absorber): $p_{\text{rad}}=(I/c)\cos^2\theta$ (Level C problem 4).

The numbers are tiny: for sunlight at Earth $I=1361\ \text{W/m}^2$, so $p_{\text{rad}}=4.5\ \mu\text{Pa}$ (absorber). Yet radiation pressure is important for:
- comet tails pushed away from the Sun;
- the outward pressure in stars, balancing gravity in massive stars;
- solar sails;
- laser cooling and optical tweezers for atoms and microscopic particles;
- the balance for small dust grains in the Solar System.

---

## 7. The Electromagnetic Spectrum

All electromagnetic waves are the same phenomenon; they differ only in frequency and wavelength ($c=f\lambda$).

![The electromagnetic spectrum](assets/ch031-spectrum.svg)

| Band | Approximate wavelength | Frequency | Typical sources | Uses/effects |
|---|---|---|---|---|
| Radio | greater than 0.1 m | below 3 GHz | oscillating circuits, antennas | broadcasting, radar, communications |
| Microwave | 1 mm to 0.1 m | 3 GHz to 300 GHz | magnetron, klystron, Gunn diode | cooking, satellites, Wi-Fi, mobile phones |
| Infrared | 700 nm to 1 mm | 3×10¹¹ Hz to 4.3×10¹⁴ Hz | warm bodies, molecular vibration | heating, remote controls, thermal imaging |
| Visible | 400 nm to 700 nm | 4.3–7.5×10¹⁴ Hz | atoms, hot filaments, LEDs | vision, photosynthesis |
| Ultraviolet | 10 nm to 400 nm | 7.5×10¹⁴ Hz to 3×10¹⁶ Hz | hot objects, discharge lamps, Sun | sterilisation, fluorescence, vitamin D |
| X-rays | 0.01 nm to 10 nm | 3×10¹⁶ Hz to 3×10¹⁹ Hz | fast electrons stopping, inner-shell transitions | medical imaging, crystallography |
| Gamma rays | below 0.01 nm | above 3×10¹⁹ Hz | nuclear decay, particle processes | cancer therapy, sterilisation |

The boundaries are conventional and overlap. A useful anchor: visible light runs from violet (about 400 nm) to red (about 700 nm). Higher-frequency radiation interacts with matter more like particles (photons of energy $hf$, [Chapter 36](036-quantum-photons.md)); ionizing radiation (UV-C and beyond) can break chemical bonds.

---

## 8. Polarization (Introduction)

The electric field of a wave in free space is perpendicular to the direction of propagation but may point in any direction in that plane. Look at the wave of Section 4: $\vec E$ is always along $\hat y$ — it is **linearly (plane) polarized**, with the plane of polarization being the plane containing $\vec E$ and the direction of propagation.

- **Unpolarized light** (sunlight, bulbs) is a mixture of many waves with random, rapidly changing polarization directions (as many independent atoms emit).
- A **polarizer** (Polaroid sheet, with long aligned molecules that absorb the field component along their chains) transmits only the component of $\vec E$ along its *transmission axis*.
  - Unpolarized light through an ideal polarizer: intensity is halved, $I=I_0/2$ (because the average of $\cos^2$ over random angles is $\tfrac12$).
  - Plane-polarized light of intensity $I_0$ through a polarizer at angle $\theta$ to its plane: $I=I_0\cos^2\theta$ (Malus's law, derived in [Chapter 34](034-wave-optics.md): the transmitted amplitude is $E_0\cos\theta$ and intensity goes as amplitude squared).

Polarization shows directly that light is a *transverse* wave: longitudinal waves such as sound cannot be polarized. Other ways to polarize light (reflection, scattering, birefringence) and applications (sunglasses, LCD screens, stress analysis) are discussed in Chapter 34.

---

## Worked Examples

### Example 1 — The speed of light from $\mu_0$ and $\varepsilon_0$

**Given:**
- $\mu_0 = 4\pi\times10^{-7}\ \text{T·m/A}$
- $\varepsilon_0 = 8.854\times10^{-12}\ \text{F/m}$

**Find:** $c$.

**Solution:**

**Step 1 — Product $\mu_0\varepsilon_0$.**

$$\mu_0\varepsilon_0 = (1.2566\times10^{-6})(8.854\times10^{-12}) = 1.1127\times10^{-17}\ \text{s}^2/\text{m}^2$$

**Step 2 — Wave speed.**

$$c = \frac{1}{\sqrt{\mu_0\varepsilon_0}} = \frac{1}{\sqrt{1.1127\times10^{-17}}} = 2.998\times10^8\ \text{m/s}$$

**Check:** matches the measured speed of light ✓

**Answer:** $c = 2.998\times10^8$ m/s.

### Example 2 — Displacement current and the field in a charging capacitor

**Given:**
- plate radius $R = 5.0$ cm
- charging current $I = 2.0$ A

**Find:**
- $dE/dt$ between the plates
- $B$ at $r = 3.0$ cm from the axis

**Solution:**

**Step 1 — Plate area.**

$$A = \pi R^2 = 7.85\times10^{-3}\ \text{m}^2$$

**Step 2 — Rate of change of $E$.**

$$\frac{dE}{dt} = \frac{I}{\varepsilon_0A} = \frac{2.0\ \text{A}}{(8.854\times10^{-12})(7.85\times10^{-3})\ \text{F·m}} = 2.9\times10^{13}\ \text{V/(m·s)}$$

**Step 3 — Magnetic field inside the plates.** Use the Ampère–Maxwell law on a circle of radius $r < R$.

$$B = \frac{\mu_0Ir}{2\pi R^2} = \frac{(2\times10^{-7})(2.0)(0.030)}{(0.050)^2}\ \text{T} = 4.8\times10^{-6}\ \text{T}$$

**Check:** at $r = R$ this gives $\mu_0I/2\pi R = 8.0\ \mu\text{T}$, the same as the field just outside the plate edge ✓

**Answer:** $dE/dt = 2.9\times10^{13}$ V/(m·s), $B = 4.8\ \mu\text{T}$.

### Example 3 — A radio wave

**Given:**
- vacuum
- $f = 100$ MHz
- $E_0 = 30\ \text{V/m}$

**Find:** $\lambda$, $k$, $\omega$, $B_0$, $I$.

**Solution:**

**Step 1 — Wavelength.**

$$\lambda = \frac cf = \frac{3.0\times10^8}{10^8} = 3.0\ \text{m}$$

**Step 2 — Wave number and angular frequency.**

$$k = \frac{2\pi}{\lambda} = 2.09\ \text{rad/m}$$

$$\omega = 2\pi f = 6.28\times10^8\ \text{rad/s}$$

**Step 3 — Magnetic field amplitude.**

$$B_0 = \frac{E_0}{c} = \frac{30}{3\times10^8} = 1.0\times10^{-7}\ \text{T}$$

**Step 4 — Intensity.**

$$I = \tfrac12\varepsilon_0cE_0^2 = \tfrac12(8.854\times10^{-12})(3.0\times10^8)(900) = 1.2\ \text{W/m}^2$$

**Answer:** $\lambda = 3.0$ m, $k = 2.09$ rad/m, $\omega = 6.28\times10^8$ rad/s, $B_0 = 1.0\times10^{-7}$ T, $I = 1.2\ \text{W/m}^2$.

### Example 4 — Sunlight

**Given:** $I = 1360\ \text{W/m}^2$ at Earth.

**Find:**
- $E_0$ and $B_0$
- average energy density
- radiation pressure on an absorber and on a reflector

**Solution:**

**Step 1 — Electric field amplitude.**

$$E_0 = \sqrt{\frac{2I}{\varepsilon_0c}} = \sqrt{\frac{2(1360)}{(8.854\times10^{-12})(3.0\times10^8)}} = 1.01\times10^3\ \text{V/m}$$

**Step 2 — Magnetic field amplitude.**

$$B_0 = \frac{E_0}{c} = 3.4\ \mu\text{T}$$

**Step 3 — Average energy density.**

$$u = \frac Ic = 4.5\times10^{-6}\ \text{J/m}^3$$

**Step 4 — Radiation pressure.**

$$p_{\text{abs}} = \frac Ic = 4.5\ \mu\text{Pa}$$

$$p_{\text{refl}} = \frac{2I}{c} = 9.1\ \mu\text{Pa}$$

**Check:** sunlight's $E_0$ of a thousand volts per metre sounds large, but it oscillates at $10^{14}$ Hz and does no harm ✓

**Answer:** $E_0 = 1.01\times10^3$ V/m, $B_0 = 3.4\ \mu$T, $u = 4.5\times10^{-6}\ \text{J/m}^3$, $p_{\text{abs}} = 4.5\ \mu$Pa, $p_{\text{refl}} = 9.1\ \mu$Pa.

### Example 5 — Radio transmitter

**Given:**
- radiated power $P = 50$ kW, isotropic
- distance $r = 10$ km

**Find:** intensity and $E_0$.

**Solution:**

**Step 1 — Intensity.**

$$I = \frac{P}{4\pi r^2} = \frac{50\,000}{4\pi(10^4)^2} = 3.98\times10^{-5}\ \text{W/m}^2$$

**Step 2 — Electric field amplitude.**

$$E_0 = \sqrt{\frac{2I}{\varepsilon_0c}} = \sqrt{\frac{2(3.98\times10^{-5})}{2.66\times10^{-3}}} = 0.173\ \text{V/m}$$

**Step 3 — Magnetic field amplitude.**

$$B_0 = \frac{E_0}{c} = 5.8\times10^{-10}\ \text{T}$$

**Check:** a field of order 0.1 V/m is typical of a strong local signal ✓

**Answer:** $I = 3.98\times10^{-5}\ \text{W/m}^2$, $E_0 = 0.173$ V/m, $B_0 = 5.8\times10^{-10}$ T.

### Example 6 — Poynting vector in a resistive wire (calculus-flavoured)

**Given:**
- radius $a = 1.0$ mm, length $\ell = 2.0$ m
- current $I = 10$ A, resistance $R = 0.011\ \Omega$

**Find:** $S$ at the surface and the total power entering.

**Solution:**

**Step 1 — Electric field along the wire.**

$$E = \frac{IR}{\ell} = \frac{(10)(0.011)}{2.0} = 0.055\ \text{V/m}$$

**Step 2 — Magnetic field at the surface.**

$$B = \frac{\mu_0I}{2\pi a} = \frac{(2\times10^{-7})(10)}{10^{-3}} = 2.0\times10^{-3}\ \text{T}$$

**Step 3 — Poynting vector (radially inward).**

$$S = \frac{EB}{\mu_0} = \frac{(0.055)(2.0\times10^{-3})}{4\pi\times10^{-7}} = 87.5\ \text{W/m}^2$$

**Step 4 — Total power through the surface.**

$$A_{\text{surf}} = 2\pi a\ell = 1.257\times10^{-2}\ \text{m}^2$$

$$P = SA_{\text{surf}} = 1.10\ \text{W}$$

**Check:** $I^2R = (100)(0.011) = 1.1$ W ✓. In general the algebra works for any values:

$$S\,(2\pi a\ell) = \frac{IR}{\ell}\cdot\frac{I}{2\pi a}\cdot2\pi a\ell = I^2R$$

**Answer:** $S = 87.5\ \text{W/m}^2$ inward; power entering $= 1.1$ W.

### Example 7 — Light in glass

**Given:**
- $f = 5.0\times10^{14}$ Hz
- glass refractive index $n = 1.5$

**Find:** speed, wavelength and frequency in glass.

**Solution:**

**Step 1 — Vacuum wavelength.**

$$\lambda_0 = \frac cf = \frac{3.0\times10^8}{5.0\times10^{14}} = 600\ \text{nm}$$

**Step 2 — Speed in glass.**

$$v = \frac cn = 2.0\times10^8\ \text{m/s}$$

**Step 3 — Wavelength in glass.**

$$\lambda = \frac{\lambda_0}{n} = 400\ \text{nm}$$

**Step 4 — Frequency is unchanged.**

$$f = 5.0\times10^{14}\ \text{Hz}$$

**Check:** $v/\lambda = 2.0\times10^8/4.0\times10^{-7} = 5.0\times10^{14}$ Hz ✓

**Answer:** $v = 2.0\times10^8$ m/s, $\lambda = 400$ nm, $f = 5.0\times10^{14}$ Hz.

### Example 8 — Solar sail

**Given:**
- perfectly reflecting sail, area $A = 100\ \text{m}^2$
- $I = 1360\ \text{W/m}^2$ (at 1 AU)

**Find:** the force.

**Solution:**

**Step 1 — Force on a perfect reflector.**

$$F = \frac{2IA}{c} = \frac{2(1360)(100)}{3.0\times10^8} = 9.1\times10^{-4}\ \text{N}$$

**Step 2 — Interpretation.** The force is tiny, but it acts continually in vacuum. On a 10 kg craft:

$$a = \frac{9.1\times10^{-4}}{10} \approx 9\times10^{-5}\ \text{m/s}^2$$

$$\Delta v \approx 2.9\ \text{km/s per year}$$

**Answer:** $F = 9.1\times10^{-4}$ N.

### Example 9 — Direction of the magnetic field

**Given:**
- wave travelling in the $+x$ direction
- $\vec E = E_0\sin(kx-\omega t)\,\hat y$

**Find:** $\vec B$.

**Solution:**

**Step 1 — Use the propagation rule.** $\vec E\times\vec B$ must point along $+\hat x$.

**Step 2 — Choose the direction.** Since $\hat y\times\hat z = \hat x$, $\vec B$ is along $+\hat z$ when $E_y$ is positive.

$$\vec B = \frac{E_0}{c}\sin(kx-\omega t)\,\hat z$$

**Answer:** $\vec B = (E_0/c)\sin(kx-\omega t)\,\hat z$.

### Example 10 — Radiation pressure on a dust grain

**Given:**
- spherical, perfectly absorbing grain, $r = 1.0\ \mu\text{m}$, $\rho = 2000\ \text{kg/m}^3$
- $I = 1360\ \text{W/m}^2$ at 1 AU
- solar gravitational field at 1 AU: $g_\odot = 5.93\times10^{-3}\ \text{m/s}^2$

**Find:** compare the radiation force with gravity.

**Solution:**

**Step 1 — Radiation force.**

$$F_{\text{rad}} = \frac{I\pi r^2}{c} = \frac{(1360)\pi(10^{-6})^2}{3.0\times10^8} = 1.42\times10^{-17}\ \text{N}$$

**Step 2 — Mass of the grain.**

$$m = \tfrac43\pi r^3\rho = 8.38\times10^{-15}\ \text{kg}$$

**Step 3 — Gravitational force.**

$$F_g = mg_\odot = 4.97\times10^{-17}\ \text{N}$$

**Step 4 — Ratio.**

$$\frac{F_{\text{rad}}}{F_g} = 0.29$$

**Check:** because $F_{\text{rad}}\propto r^2$ and $F_g\propto r^3$, smaller grains feel relatively *more* radiation push (Level C problem 3) ✓

**Answer:** $F_{\text{rad}} = 1.42\times10^{-17}$ N, $F_g = 4.97\times10^{-17}$ N, ratio $= 0.29$.

### Example 11 — Travel time

**Given:**
- Earth–Moon distance $3.84\times10^8$ m
- Sun–Earth distance $1.496\times10^{11}$ m

**Find:** the radio-signal travel time in each case.

**Solution:**

**Step 1 — Earth to Moon.**

$$t = \frac{3.84\times10^8}{3.0\times10^8} = 1.28\ \text{s}$$

**Step 2 — Sun to Earth.**

$$t = \frac{1.496\times10^{11}}{3.0\times10^8} = 499\ \text{s} = 8.3\ \text{minutes}$$

**Answer:** (a) 1.28 s; (b) 499 s $= 8.3$ min.

### Example 12 — Derivation by calculus: a standing wave

**Given:** two equal waves travelling in opposite directions give $E_y = 2E_0\sin kx\cos\omega t$ (try verifying that this satisfies the wave equation).

**Find:** $B_z$ and the energy transport.

**Solution:**

**Step 1 — Faraday's law (4.1).**

$$\frac{\partial B_z}{\partial t} = -\frac{\partial E_y}{\partial x} = -2kE_0\cos kx\cos\omega t$$

**Step 2 — Integrate in time.**

$$B_z = -\frac{2kE_0}{\omega}\cos kx\sin\omega t = -\frac{2E_0}{c}\cos kx\sin\omega t$$

**Step 3 — Phase relation.** At fixed $x$, $E$ and $B$ are $90^\circ$ out of phase in time. $E$ is maximum where $B = 0$ (nodes of $B$ at antinodes of $E$).

**Step 4 — Energy transport.** The time-averaged Poynting vector is zero because $\cos\omega t\sin\omega t$ averages to zero.

**Check:** no net energy is transported; it simply sloshes between electric and magnetic forms, as in a microwave oven cavity or laser resonator ✓

**Answer:** $B_z = -(2E_0/c)\cos kx\sin\omega t$, and $\langle S\rangle = 0$.

---

## Common Mistakes
- Thinking that displacement current is a flow of charges across the gap. It is a changing electric flux; no charge crosses the gap of an ideal capacitor.
- Forgetting the factor $\tfrac12$ in $I=\tfrac12\varepsilon_0cE_0^2$ when using amplitudes (using $E_{\text{rms}}$ removes it).
- Writing $E=B/c$ instead of $E=cB$ (units: $E$ in V/m, $B$ in T; $c$ in m/s).
- Believing the electric and magnetic fields of a travelling wave are $90^\circ$ out of phase (as in a standing wave or circuits). In a travelling plane wave they are in phase.
- Using $I/c$ for a reflector's radiation pressure instead of $2I/c$, or forgetting that this is for normal incidence.
- Saying that the frequency of light changes in a medium. Frequency is constant; speed and wavelength change.
- Thinking light needs a medium, or that its speed depends on how fast the source moves.
- Treating sound as polarizable. Only transverse waves can be polarized.
- Confusing the Poynting vector direction: $\vec S\parallel\vec E\times\vec B$, not along $\vec E$ or $\vec B$.

---

## Practice Sets

### Level A — Basic

1. Find the wavelength of an FM radio station broadcasting at 91.1 MHz.
2. Find the frequency of green light of wavelength 550 nm in vacuum.
3. The electric field amplitude of a plane wave is 150 V/m. Find the amplitude of the magnetic field.
4. A radar pulse is sent from Earth to the Moon (distance $3.84\times10^8$ m) and reflected back. Find the round-trip time.
5. Find the intensity of a plane wave in vacuum whose electric field amplitude is 100 V/m.
6. For light of vacuum wavelength 600 nm, find the angular frequency $\omega$ and wave number $k$.
7. Sunlight of intensity 1000 W/m² is completely absorbed by a surface. Find the radiation pressure.
8. Name the region of the spectrum with wavelength 0.1 nm and state one use.
9. A plane wave has $\vec E$ along $+z$ and $\vec B$ along $+y$. In which direction does it travel?
10. A parallel-plate capacitor is being charged with a current of 0.50 A. What is the displacement current in the gap?
11. The electric field between plates of area 100 cm² changes at a rate of $1.0\times10^{12}$ V/(m·s). Find the displacement current.
12. Light of vacuum wavelength 600 nm enters glass of refractive index 1.5. Find its speed and wavelength in glass.

### Level B — Standard

1. A plane wave in vacuum has $E_0=45$ V/m and frequency 2.4 GHz. Find $\lambda$, $B_0$ and the intensity.
2. A 1.0 kW isotropic point source radiates in vacuum. At a distance of 5.0 m find the intensity, $E_0$ and $B_0$.
3. A perfectly reflecting mirror of area 25 m² faces the Sun squarely where the intensity is 1361 W/m². Find the force on it.
4. A laser delivers a 2.0 J pulse lasting 10 ns onto an absorbing target in a spot of area 1.0 mm². Find the intensity, the radiation pressure, and the momentum delivered.
5. A copper wire of radius 1.0 mm and length 2.0 m carries 10 A and has resistance 0.011 Ω. Find the Poynting vector magnitude at its surface and the total power flowing in. Confirm it equals $I^2R$.
6. An air-filled parallel-plate capacitor has plate area 50 cm² and spacing 1.0 mm. A voltage $V=100\sin(2\pi\times10^6t)$ V is applied. Find the peak displacement current.
7. Find the speed of light in a nonmagnetic medium of relative permittivity 4.0 (at the relevant frequency) and its refractive index.
8. A laser beam of power 10 mW is a thin cylinder of diameter 3.0 mm. Find the electromagnetic energy contained in a 1.0 m length of the beam.
9. Unpolarized light of intensity 80 W/m² passes through an ideal polarizer, then through a second ideal polarizer whose axis is at 60° to the first. Find the final intensity.
10. Treating the Earth as an absorbing disc of radius $6.37\times10^6$ m in sunlight of intensity 1361 W/m², find the radiation force on the Earth and compare with the Sun's gravitational pull ($3.5\times10^{22}$ N).
11. Find the length of a half-wave dipole antenna for 100 MHz FM broadcasting.
12. An electromagnetic wave in vacuum has $\vec E=60\sin(4.19\times10^{6}x-\omega t)\ \hat y$ V/m (SI units). Find $\omega$, $f$, $\lambda$, the spectral region, the amplitude and direction of $\vec B$.

### Level C — Challenge

1. For the standing wave $E_y=2E_0\sin kx\sin\omega t$ (with $\omega=ck$) in vacuum, find $B_z(x,t)$ from Faraday's law (assume there is no static magnetic field) and show the time average of the Poynting vector is zero everywhere.
2. **Energy flow into a capacitor.** A parallel-plate capacitor with circular plates of radius $R$ and gap $d\ll R$ is charged slowly so that $E(t)$ between the plates is uniform and increases. Find $B$ at the rim, the Poynting vector there, and show that the total electromagnetic energy flowing in through the cylindrical edge equals $dU/dt$ where $U=\tfrac12\varepsilon_0E^2\pi R^2d$.
3. **Blowout size.** A spherical, perfectly absorbing dust grain of density $\rho$ orbits a star of luminosity $L$ and mass $M$. Show that the ratio of radiation force to gravitational force does not depend on distance, and find the grain radius at which they balance. Evaluate for the Sun ($L=3.83\times10^{26}$ W, $M=1.99\times10^{30}$ kg) and $\rho=2000\ \text{kg/m}^3$.
4. A plane wave of intensity $I$ strikes a perfectly absorbing flat plate of area $A$ at angle of incidence $\theta$. Find the normal force and the tangential force on the plate.
5. A flat perfectly reflecting solar sail has mass-to-area ratio $\sigma=0.010\ \text{kg/m}^2$ (sail plus payload) and is oriented face-on to the Sun at 1 AU where $I=1361\ \text{W/m}^2$. Find the acceleration due to light pressure and, ignoring gravity, the speed gained in one year.
6. **Coaxial cable.** A long coaxial cable has inner radius $a$, outer radius $b$, a potential difference $V$ and carries current $I$ (out along the inner conductor, back along the outer). Find $\vec E$ and $\vec B$ in the gap, the Poynting vector, and show that the total power flowing along the cable is $VI$.
7. Show that the rms electric field at distance $r$ from an isotropic radiator of power $P$ in vacuum is $E_{\text{rms}}=\sqrt{30P}/r$ (SI units). Evaluate for a 10 kW transmitter at 20 km.
8. A circular parallel-plate capacitor of plate radius $R=5.0$ cm and gap $d=1.0$ mm is driven by $V=V_0\sin\omega t$ with $V_0=100$ V and $f=1.0$ MHz. Find $B(r,t)$ between the plates for $r<R$ and its amplitude at $r=R$.

---

## Chapter Summary
- Ampère's law needs the displacement current $I_d=\varepsilon_0\,d\Phi_E/dt$ to be consistent for time-varying fields; then a changing $E$ produces a $B$.
- Maxwell's equations: Gauss for $E$, Gauss for $B$, Faraday's law, and the Ampère–Maxwell law.
- Combining Faraday and Ampère–Maxwell gives $\partial_x^2E=\mu_0\varepsilon_0\,\partial_t^2E$: waves with $c=1/\sqrt{\mu_0\varepsilon_0}=3.00\times10^8$ m/s.
- Plane waves are transverse, $E=cB$ and in phase, $\vec S\parallel\vec E\times\vec B$, with $c=f\lambda$.
- Energy density $u=\varepsilon_0E^2$ (equal electric and magnetic parts); Poynting vector $\vec S=\vec E\times\vec B/\mu_0$; intensity $I=\tfrac12\varepsilon_0cE_0^2$.
- Momentum $p=U/c$; radiation pressure $I/c$ (absorber), $2I/c$ (reflector), both at normal incidence.
- The spectrum runs from radio to gamma rays; all travel at $c$ in vacuum. In a medium $v=c/n$, frequency unchanged.
- Light is a transverse wave; polarizers transmit a single field direction and unpolarized light is halved.

---

## Formula Sheet

| Quantity | Formula | Notes |
|---|---|---|
| Displacement current | $I_d=\varepsilon_0\,d\Phi_E/dt$ | |
| Ampère–Maxwell | $\oint\vec B\cdot d\vec l=\mu_0(I+\varepsilon_0\,d\Phi_E/dt)$ | |
| Faraday | $\oint\vec E\cdot d\vec l=-d\Phi_B/dt$ | |
| Gauss (E, B) | $\oint\vec E\cdot d\vec A=Q/\varepsilon_0$; $\oint\vec B\cdot d\vec A=0$ | |
| Wave equation | $\partial_x^2E=\mu_0\varepsilon_0\,\partial_t^2E$ | |
| Speed | $c=1/\sqrt{\mu_0\varepsilon_0}$; $v=c/n$, $n=\sqrt{\varepsilon_r\mu_r}$ | |
| Harmonic wave | $E=E_0\sin(kx-\omega t)$, $\omega=ck$ | $c=f\lambda$ |
| Field ratio | $E=cB$ | in phase |
| Energy density | $u=\varepsilon_0E^2=B^2/\mu_0$ | |
| Poynting vector | $\vec S=\vec E\times\vec B/\mu_0$ | W/m² |
| Intensity | $I=\tfrac12\varepsilon_0cE_0^2$ | $=\varepsilon_0cE_{\text{rms}}^2$ |
| Point source | $I=P/4\pi r^2$ | |
| Momentum | $p=U/c$ | |
| Radiation pressure | $I/c$ (absorber), $2I/c$ (reflector) | normal incidence |
| Impedance of free space | $Z_0=\sqrt{\mu_0/\varepsilon_0}=377\ \Omega$ | |

---

## Answer Key

### Level A
1. $3.29$ m.
2. $5.45\times10^{14}$ Hz.
3. $B_0=E_0/c=5.0\times10^{-7}$ T.
4. $2.56$ s.
5. $I=\tfrac12\varepsilon_0cE_0^2=13.3\ \text{W/m}^2$.
6. $\omega=2\pi c/\lambda=3.14\times10^{15}\ \text{rad/s}$; $k=2\pi/\lambda=1.05\times10^7\ \text{rad/m}$.
7. $I/c=3.3\times10^{-6}$ Pa.
8. X-rays; medical imaging or crystallography.
9. $\vec E\times\vec B=\hat z\times\hat y=-\hat x$: along $-x$.
10. $0.50$ A.
11. $I_d=\varepsilon_0A\,dE/dt=(8.854\times10^{-12})(0.010)(10^{12})=0.0885$ A.
12. $v=2.0\times10^8$ m/s; $\lambda=400$ nm.

### Level B
1. $\lambda=0.125$ m; $B_0=1.5\times10^{-7}$ T; $I=2.69\ \text{W/m}^2$.
2. $I=3.18\ \text{W/m}^2$; $E_0=49$ V/m; $B_0=1.6\times10^{-7}$ T.
3. $F=2IA/c=2.27\times10^{-4}$ N.
4. $I=2\times10^{14}\ \text{W/m}^2$; $p=I/c=6.7\times10^5$ Pa; momentum $=U/c=6.7\times10^{-9}$ kg·m/s.
5. $S=87.5\ \text{W/m}^2$ inward; power $1.1$ W $=I^2R$.
6. $C=\varepsilon_0A/d=4.43\times10^{-11}$ F; $I_{d,0}=\omega CV_0=(6.28\times10^6)(4.43\times10^{-11})(100)=0.0278$ A.
7. $n=2.0$, $v=1.5\times10^8$ m/s.
8. $U=P\cdot(1.0\ \text{m}/c)=(0.010)(3.3\times10^{-9})=3.3\times10^{-11}$ J.
9. First polarizer: 40 W/m²; second: $40\cos^2 60^\circ=10$ W/m².
10. $F=I\pi R_E^2/c=5.8\times10^{8}$ N, about $1.6\times10^{-14}$ of the gravitational force.
11. $\lambda=3.0$ m, so $\lambda/2=1.5$ m.
12. $k=4.19\times10^6$: $\lambda=1.50\ \mu\text{m}$ (infrared), $\omega=ck=1.26\times10^{15}$ rad/s, $f=2.0\times10^{14}$ Hz; $B_0=60/c=2.0\times10^{-7}$ T along $+\hat z$.

### Level C
- **C1.** $B_z=\dfrac{2E_0}{c}\cos kx\cos\omega t$; the time-averaged Poynting vector is zero.
  - Faraday: $\partial B_z/\partial t=-\partial E_y/\partial x=-2kE_0\cos kx\sin\omega t$.
  - Integrating (no static part) gives $B_z=\dfrac{2E_0}c\cos kx\cos\omega t$.
  - $S_x=E_yB_z/\mu_0\propto\sin kx\cos kx\sin\omega t\cos\omega t=\tfrac14\sin2kx\sin2\omega t$.
  - Its average over a period is zero.
- **C2.** $B=\tfrac12\mu_0\varepsilon_0R\dot E$, $S=\tfrac12\varepsilon_0ER\dot E$ inward; edge power $=dU/dt$ ✓.
  - Ampère–Maxwell on a circle of radius $R$: $B(2\pi R)=\mu_0\varepsilon_0\pi R^2\,\dot E$, so $B=\tfrac12\mu_0\varepsilon_0R\dot E$ (azimuthal).
  - $S=EB/\mu_0=\tfrac12\varepsilon_0ER\dot E$, directed radially inward ($\vec E\times\vec B$ with $\dot E>0$).
  - Power through the edge $=S\cdot2\pi Rd=\varepsilon_0E\dot E\,\pi R^2d$.
  - This equals $\dfrac d{dt}\big(\tfrac12\varepsilon_0E^2\pi R^2d\big)$ ✓.
- **C3.** $r=\dfrac{3L}{16\pi GMc\rho}=2.9\times10^{-7}$ m (about 0.3 μm); smaller grains are blown out.
  - $F_{\text{rad}}=\dfrac{L}{4\pi d^2c}\pi r^2$.
  - $F_g=\dfrac{GM}{d^2}\cdot\dfrac43\pi r^3\rho$.
  - Both $\propto1/d^2$, so the ratio is independent of distance.
  - Setting them equal gives the radius above.
- **C4.** Normal force $=IA\cos^2\theta/c$; tangential force $=IA\sin\theta\cos\theta/c$.
  - Power intercepted $=IA\cos\theta$.
  - Momentum per second $=IA\cos\theta/c$, along the beam.
  - Resolve normal and along the plate: pressure is $(I/c)\cos^2\theta$.
- **C5.** $a=9.1\times10^{-4}\ \text{m/s}^2$; $\Delta v=2.9\times10^4$ m/s in one year.
  - $a=\dfrac{2I}{c\sigma}=\dfrac{2(1361)}{(3.0\times10^8)(0.010)}=9.1\times10^{-4}\ \text{m/s}^2$.
  - One year $=3.16\times10^7$ s, so $\Delta v=2.9\times10^4$ m/s.
- **C6.** $S=\dfrac{VI}{2\pi r^2\ln(b/a)}$; total power $=VI$ ✓.
  - $E=\dfrac V{r\ln(b/a)}$ (radial).
  - $B=\dfrac{\mu_0I}{2\pi r}$ (azimuthal).
  - $S$ points along the cable.
  - $\int_a^bS\,2\pi r\,dr=\dfrac{VI}{\ln(b/a)}\int_a^b\dfrac{dr}r=VI$.
- **C7.** $E_{\text{rms}}=\sqrt{30P}/r$; for 10 kW at 20 km, $E_{\text{rms}}=2.7\times10^{-2}$ V/m.
  - $I=P/4\pi r^2=\varepsilon_0cE_{\text{rms}}^2$.
  - $E_{\text{rms}}^2=\dfrac{P}{4\pi r^2\varepsilon_0c}=\dfrac{PZ_0}{4\pi r^2}$, and $Z_0/4\pi\approx30\ \Omega$.
  - $E_{\text{rms}}=\sqrt{3\times10^5}/(2\times10^4)=2.7\times10^{-2}$ V/m.
- **C8.** $B=\dfrac{\mu_0\varepsilon_0r\omega V_0}{2d}\cos\omega t$; amplitude at $r=R$ is $1.7\times10^{-7}$ T.
  - $E=V/d$.
  - $B(2\pi r)=\mu_0\varepsilon_0\pi r^2\,\dot E$.
  - At $r=R$: $B_0=(1.11\times10^{-17})(0.05)(6.28\times10^{6})(100)/(2\times10^{-3})=1.7\times10^{-7}$ T.
