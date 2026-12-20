# Chapter 27 — Magnetic Field and Magnetic Force
*Grade 12*

## Learning Goals
By the end of this chapter you will be able to:
- Define the magnetic field $\vec B$ through the force on a moving charge, use the tesla, and sketch field lines.
- Apply the Lorentz force $\vec F = q(\vec E + \vec v\times\vec B)$ with the right-hand rule, and explain why the magnetic force does no work.
- Derive and use the radius, period and frequency of circular motion in a uniform field, and analyse helical motion and the $\vec E\times\vec B$ drift.
- Explain and calculate the operation of the velocity selector, Thomson e/m experiment, mass spectrometer and cyclotron.
- Derive the Hall voltage, use it to find carrier density and sign, and describe Hall probes.
- Derive the force on a current-carrying conductor, including curved wires, and the zero net force on a closed loop in a uniform field.
- Derive the torque on a current loop, $\vec\tau=\vec\mu\times\vec B$, and the potential energy $U=-\vec\mu\cdot\vec B$, and define the magnetic dipole moment.
- Explain the moving-coil galvanometer, its sensitivity and the role of a radial field.
- Relate orbital and spin magnetic moments to angular momentum, and solve problems with non-uniform fields using calculus.

## Key Terms
**magnetic field**, **tesla**, **gauss**, **magnetic field line**, **Lorentz force**, **cyclotron frequency**, **gyroradius**, **pitch**, **helical motion**, **velocity selector**, **mass spectrometer**, **cyclotron**, **Hall effect**, **Hall voltage**, **torque on a loop**, **magnetic dipole moment**, **moving-coil galvanometer**, **radial field**, **gyromagnetic ratio**, **Bohr magneton**.

---

## 1. Magnetic Fields

Lodestone (magnetite) attracts iron; a freely suspended needle of magnetised iron points roughly north–south. Till 1820 electricity and magnetism seemed unrelated. Then Hans Christian Ørsted noticed a compass needle deflect near a current-carrying wire: **moving charges create magnetic fields and experience magnetic forces**. Magnetism is not a separate kind of charge; it is what electric forces look like between moving charges (a point developed by special relativity, [Chapter 35](035-relativity.md)).

### 1.1 Defining $\vec B$

We define the **magnetic field** $\vec B$ at a point by what it does to a test charge $q$ moving with velocity $\vec v$. Experiments show:

1. A magnetic force appears only if the charge is *moving*; at rest there is none.
2. The force is proportional to $q$ and to the speed $v$.
3. The force is *perpendicular* to $\vec v$ (and also to $\vec B$). It vanishes when $\vec v$ is parallel (or antiparallel) to $\vec B$, and is maximal when $\vec v\perp\vec B$.

These facts are summarised by the vector cross product:

$$\vec F = q\,\vec v\times\vec B,\qquad F = qvB\sin\theta, \tag{27.1}$$

where $\theta$ is the angle between $\vec v$ and $\vec B$.

**Units.** The SI unit of $B$ is the **tesla** (T): $1\ \text{T} = 1\ \text{N}/(\text{A·m}) = 1\ \text{N·s}/(\text{C·m})$. A smaller unit is the gauss, $1\ \text{G}=10^{-4}$ T.

| Source | Typical $B$ |
|---|---|
| Interstellar space | $10^{-10}$ T |
| Earth's surface | about $5\times10^{-5}$ T (0.5 G) |
| Fridge magnet | $5\times10^{-3}$ T |
| Strong lab electromagnet | 1–2 T |
| MRI scanner | 1.5–3 T |
| Superconducting research magnet | 20–45 T |
| Surface of a neutron star | $10^{8}$ T (and up to $10^{11}$ T for magnetars) |

### 1.2 Field lines

**Magnetic field lines** are drawn so that the tangent at each point gives the direction of $\vec B$, and the spacing shows magnitude. Unlike electric field lines they have no beginning or end: they **form closed loops** (outside a bar magnet they run from N to S; inside, from S to N). This reflects the fact that no isolated magnetic poles (monopoles) have ever been found; Gauss's law for magnetism, $\oint\vec B\cdot d\vec A=0$, is developed in [Chapter 28](028-magnetic-sources.md). Field lines never cross. Remember that the force on a moving charge is *not along* the field lines; it is perpendicular to them.

**Notation.** A field or current out of the page is shown as $\odot$ (an arrowhead coming at you), into the page as $\otimes$ (the tail feathers).

---

## 2. The Lorentz Force

In a region with both electric and magnetic fields, the total electromagnetic force on a charge $q$ is the **Lorentz force**

$$\vec F = q\,(\vec E+\vec v\times\vec B). \tag{27.2}$$

**Right-hand rule.** Point the fingers of your right hand along $\vec v$, curl them toward $\vec B$ (through the smaller angle); the thumb gives the direction of $\vec v\times\vec B$. For a *positive* charge this is the force direction; for a *negative* charge (such as an electron) the force is opposite.

**Properties.**
- The magnetic force is *always perpendicular* to $\vec v$, therefore the power $\vec F\cdot\vec v = 0$. **A magnetic field never does work on a charged particle** and cannot change its kinetic energy or speed; it only changes direction.
- The force is zero if $\vec v\parallel\vec B$.
- Unit check: $[qvB] = \text{C·(m/s)·(N/(C·m/s))} = \text{N}$.

**Why it works.** Since $\vec F\perp\vec v$, the magnetic force acts as a pure *centripetal* force when $\vec v\perp\vec B$. We can see why a magnetic field is "not an energy source": the work in electric motors comes from the electrical source, and the field only mediates the transfer.

---

## 3. Motion of Charged Particles in a Uniform Magnetic Field

### 3.1 Velocity perpendicular to $\vec B$: circular motion

Let $\vec v\perp\vec B$. Then $F = qvB$ is directed perpendicular to $\vec v$ with constant magnitude and acts as centripetal force:

$$qvB = \frac{mv^2}{r}\ \Longrightarrow\ \boxed{r = \frac{mv}{qB} = \frac{p}{qB}}. \tag{27.3}$$

Angular speed, period and frequency follow from $\omega = v/r$:

$$\omega = \frac{qB}{m},\qquad T = \frac{2\pi m}{qB},\qquad f = \frac{qB}{2\pi m}. \tag{27.4}$$

**Key insight:** the period and frequency do **not** depend on the speed or the radius (as long as the speed is much smaller than $c$). Fast particles travel on bigger circles but take the same time. This is the basis of the cyclotron. The sense of rotation is determined by the sign of $q$: for $\vec B$ into the page, positive charges circulate counter-clockwise and negative charges clockwise. Also $p = qBr$ is how particle physicists measure momentum from track curvature.

![Circular and helical motion of a charged particle in a uniform magnetic field](assets/ch027-circle-helix.svg)

**Kinetic energy.** For a particle accelerated through potential difference $V$ from rest, $\tfrac12mv^2 = qV$, so $r = \dfrac{1}{B}\sqrt{\dfrac{2mV}{q}}$.

### 3.2 General case: helical motion

Resolve $\vec v$ into $\vec v_\parallel$ (along $\vec B$) and $\vec v_\perp$. The component along $\vec B$ feels no force and stays constant; in the perpendicular plane the particle circles with radius $r = mv_\perp/(qB)$. The superposition is a **helix** of radius $r$ and pitch (distance advanced per turn)

$$p = v_\parallel T = \frac{2\pi m v_\parallel}{qB}. \tag{27.5}$$

**Applications.** Charged particles from the Sun spiral along Earth's field lines toward the poles, exciting atmospheric gases (the **aurora**). In a **magnetic bottle** the field is stronger at the ends; as the particle approaches the stronger field its parallel velocity decreases and can reverse (a *magnetic mirror*), trapping plasma in fusion devices and in the Van Allen belts (Level C problem 4).

### 3.3 Crossed electric and magnetic fields

**Velocity selector.** Let $\vec E\perp\vec B$, and the charge move perpendicular to both. The electric force $qE$ and magnetic force $qvB$ oppose each other. The net force is zero when

$$v = \frac{E}{B}, \tag{27.6}$$

independent of charge and mass. Only particles with this speed pass straight through a slit; others are deflected.

**Thomson's e/m experiment (1897).** Electrons accelerated through voltage $V$ gain $\tfrac12mv^2=eV$. Adjust $E$ and $B$ so the beam is undeflected: $v=E/B$. Switch off $E$ and measure the circle radius (or the deflection) from $B$ alone: $e/m = v/(Br)$, or eliminating $v$, $e/m = 2V/(B^2r^2)$. J. J. Thomson found $e/m\approx1.76\times10^{11}$ C/kg for cathode rays, thousands of times greater than for the lightest ion: evidence for a much smaller particle, the electron.

**E×B drift (calculus).** A charge $q$ released from rest in perpendicular uniform $\vec E=E\hat y$ and $\vec B=B\hat z$ does not accelerate along $\vec E$ but traces a cycloid. Equations of motion with $\omega=qB/m$:
$$\frac{dv_x}{dt}=\omega v_y,\qquad \frac{dv_y}{dt}=\frac{qE}{m}-\omega v_x.$$
The solution with $v(0)=0$ is $v_x = \dfrac EB(1-\cos\omega t)$, $v_y=\dfrac EB\sin\omega t$, so the average drift velocity $E/B$ is along $\hat x$ (perpendicular to both fields), the same for all charges. (Level C problem 2.)

---

## 4. Applications

### 4.1 Mass spectrometer

A mass spectrometer separates ions by mass. Ions from a source are accelerated through $V$, pass through a velocity selector (to remove the energy spread), and enter a region of uniform field $B'$, where they follow semicircles of radius

$$r = \frac{mv}{qB'} = \frac1{B'}\sqrt{\frac{2mV}{q}}. \tag{27.7}$$

They strike a detector (formerly photographic plate) at distance $2r$ from the entrance slit; heavier ions land farther away. The mass is $m = qB'^2r^2/(2V)$ (with no selector) or $m=qB'r B/E$ with selector. Isotopes of the same element differ in $r$ by a factor $\sqrt{m_2/m_1}$; Aston (1919) discovered stable isotopes (such as neon-20 and neon-22) this way. Modern uses: radiocarbon dating, drug detection, protein mass measurement.

![Velocity selector followed by a mass-spectrometer deflection](assets/ch027-mass-spec.svg)

### 4.2 Cyclotron

Ernest Lawrence (1930) used the independence of the revolution period from speed to accelerate particles. Two hollow D-shaped electrodes (**dees**) sit in a vacuum in a uniform vertical $\vec B$. An alternating voltage of frequency $f = qB/2\pi m$ is applied across the gap. A particle injected at the centre crosses the gap while the field accelerates it, then moves on a semicircle inside a dee (where there is no electric field and it just circles); by the time it returns to the gap the voltage has reversed, so it is accelerated again. Each crossing adds $qV_0$, the radius grows, and the particle spirals out (figure).

![Cyclotron](assets/ch027-cyclotron.svg)

At the outer radius $R$ the speed is $v_{max}=qBR/m$, so

$$K_{max} = \frac{q^2B^2R^2}{2m},\qquad f = \frac{qB}{2\pi m}. \tag{27.8}$$

Notice that the final energy depends on $B$ and $R$ but *not* on the gap voltage (a smaller voltage just means more turns). Limits: at about 10% of $c$ the relativistic mass increase makes the revolution period lengthen ($T=2\pi\gamma m/qB$), so the particle falls out of step with the oscillator. Remedies: the **synchrocyclotron** (frequency lowered as the beam accelerates) and the **synchrotron** (increase $B$ and adjust $f$ together; used at CERN). Cyclotrons produce medical isotopes and proton beams for cancer therapy.

---

## 5. The Hall Effect

In 1879 Edwin Hall observed a transverse voltage across a current-carrying conductor in a perpendicular magnetic field.

![Hall effect in a conducting strip](assets/ch027-hall.svg)

**Derivation.** Consider a strip of width $w$ and thickness $t$ carrying current $I$ to the right, with $\vec B$ perpendicular to the strip face (into the page). The carriers (charge $q$, density $n$, drift speed $v_d$) feel a magnetic force $qv_dB$ toward one edge; they pile up there, leaving opposite charge on the other edge. This builds a transverse **Hall field** $E_H$ that opposes further sideways drift. Steady state: $qE_H = qv_dB$, so $E_H = v_dB$. The Hall voltage across the width $w$:

$$V_H = E_Hw = v_dBw.$$

Using $I = nqAv_d = nq(wt)v_d$, so $v_d = I/(nqwt)$:

$$\boxed{V_H = \frac{IB}{nqt}}\qquad\text{or}\qquad n = \frac{IB}{qtV_H}. \tag{27.9}$$

Note that $V_H$ depends on the thickness $t$ (the dimension along $\vec B$) and not on the width.

**What it tells us.**
- **Sign of carriers.** With $\vec I$ and $\vec B$ fixed, electrons and positive charges drift in opposite directions but are deflected to the *same* edge (the force $q\vec v\times\vec B$ has the same sign); the edge ends up charged with the carriers' sign, so the polarity of $V_H$ reveals the sign of the carriers. This showed that some metals (e.g. zinc, beryllium) and p-type semiconductors conduct by positive *holes*.
- **Carrier density.** In metals, $n$ is large, so $V_H$ is microvolts; in semiconductors $n$ is small, so $V_H$ is millivolts. Hall probes of doped semiconductors are therefore used to measure $B$ (gaussmeters), as position sensors in electric cars, in rotation sensors and in smartphone compasses.
- **Hall coefficient.** $R_H = 1/(nq)$ so $E_H = R_HJB$.
- **Quantum Hall effect.** At low temperature and high $B$ in a 2D electron layer, $V_H/I$ is quantised in units of $h/e^2$ (25.8 kΩ), now the standard of resistance.

---

## 6. Magnetic Force on a Current-Carrying Conductor

### 6.1 Straight wire in a uniform field

A wire segment of length $L$ and cross-section $A$ carries current $I$ in a field $\vec B$. There are $nAL$ carriers each with drift velocity $\vec v_d$, so the force on the segment is

$$\vec F = (nAL)\,q\vec v_d\times\vec B = I\,\vec L\times\vec B, \tag{27.10}$$

using $I\vec L = nAqv_d\vec L$ (here $\vec L$ is a vector along the conventional current direction). The magnitude is $F = BIL\sin\theta$. The force is transmitted to the wire since the carriers are bound to the lattice by the electric field of the lattice ions (the Hall field).

For a small element: $d\vec F = I\,d\vec l\times\vec B$, so for a curved wire

$$\vec F = I\int d\vec l\times\vec B.$$

### 6.2 Curved wire in a uniform field

If $\vec B$ is uniform, it comes out of the integral: $\vec F = I\left(\int d\vec l\right)\times\vec B = I\,\vec L_{AB}\times\vec B$, where $\vec L_{AB}$ is the straight vector from the start A to the end B of the wire. **The force on any curved wire in a uniform field equals the force on a straight wire joining its ends** carrying the same current.

*Example:* a semicircular wire of radius $R$ with both ends on the diameter (in a field perpendicular to its plane): $\lvert\vec L_{AB}\rvert=2R$, so $F=2IRB$.

**Closed loop.** If the loop is closed, $\oint d\vec l=0$, so **the net force on a closed current loop in a uniform field is zero**; but there may be a net torque (Section 7). In a non-uniform field, a net force exists (loops are attracted toward stronger fields if the moment is parallel to $\vec B$).

### 6.3 Non-uniform field (calculus)

If $B$ varies along a straight wire, integrate: $F=\int_0^L IB(x)\,dx$. For $B=B_0x/L$ (perpendicular to the wire), $F=IB_0L/2$, acting at $\tfrac23L$ from the zero-field end (the centroid of the triangular load).

### 6.4 Applications

A wire of mass per unit length $\lambda$ suspended horizontally in a perpendicular horizontal field floats when $BI=\lambda g$. Loudspeakers move a coil in a radial field; railguns accelerate a projectile bar through $F=BIL$; electromagnetic flow meters and pumps use $F=IL\times B$ on conducting fluids. The ampere's definition ([Chapter 28](028-magnetic-sources.md)) rests on the force between two parallel currents.

---

## 7. Torque on a Current Loop

Consider a rectangular loop with sides $a$ and $b$ carrying current $I$ in a uniform field $\vec B$. Let the loop be able to rotate about an axis through its centre parallel to side $b$, and let the angle between $\vec B$ and the loop's **area normal** $\hat n$ (direction given by the right-hand rule: fingers along the current, thumb along $\hat n$) be $\theta$.

![Forces on a current loop in a uniform field](assets/ch027-loop-torque.svg)

- The two sides of length $b$, parallel to the axis, are perpendicular to $\vec B$, so each feels $F = IbB$, in opposite directions: $\vec F$ and $-\vec F$.
- The two sides of length $a$ make angle $(90^\circ\mp\theta)$ with $\vec B$; their forces $IaB\cos\theta$ are equal and opposite and act along the same line (the axis direction), so they cancel and produce no torque.

The pair $\pm\vec F$ is a couple with arm $a\sin\theta$:

$$\tau = F\,a\sin\theta = (IbB)(a\sin\theta) = IAB\sin\theta,\qquad A=ab.$$

For $N$ turns, $\tau = NIAB\sin\theta$. The torque acts to turn $\hat n$ toward $\vec B$ (a loop tends to align its normal with the field). In vector form, with **magnetic dipole moment**

$$\vec\mu = NI\vec A\qquad(\text{units A·m}^2),$$

$$\vec\tau = \vec\mu\times\vec B,\qquad \tau=\mu B\sin\theta. \tag{27.11}$$

This result is true for a planar loop of *any* shape (by dividing it into thin rectangular loops).

**Potential energy.** The work done by the field as the loop turns from $\theta$ to $\theta-d\theta$ is $\tau\,d\theta$ so the potential energy is

$$U = -\vec\mu\cdot\vec B = -\mu B\cos\theta, \tag{27.12}$$

minimum ($-\mu B$) when aligned (stable equilibrium, $\theta=0$), maximum ($+\mu B$) when anti-aligned (unstable, $\theta=\pi$). The work an external agent must do to rotate it from $\theta=0$ to $\pi$ is $2\mu B$.

**Small oscillations.** A dipole of moment of inertia $J$ displaced by a small angle $\varphi$ from alignment has $J\ddot\varphi=-\mu B\varphi$, so it oscillates with $T = 2\pi\sqrt{J/(\mu B)}$: the compass needle and the method of measuring $B$ with a magnetometer.

**Non-uniform field.** The loop also feels a net force, $F_z = \mu_z\,dB_z/dz$ (aligned dipoles are pulled into stronger fields). This is the mechanism of the Stern–Gerlach experiment (Level C problem 8).

**DC motor.** A coil rotating in a field with a **split-ring commutator** that reverses the current every half turn so the torque always acts in the same sense.

---

## 8. The Moving-Coil Galvanometer

A rectangular coil of $N$ turns is suspended (or pivoted) between the poles of a permanent magnet, with a soft-iron cylinder at the centre. The pole pieces are concave so the field is **radial**, and the plane of the coil is always parallel to $\vec B$ for any deflection. Then the magnetic torque is

$$\tau_B = NIAB\quad(\text{independent of angle}).$$

The coil is restrained by a spring (hairspring) providing a restoring torque $\tau_s=\kappa\theta$ where $\kappa$ is the torsion constant. In equilibrium $NIAB=\kappa\theta$, so

$$\theta = \frac{NBA}{\kappa}\,I. \tag{27.13}$$

The deflection is *proportional to the current* (a linear scale; this is why the field is made radial). The ratio $\theta/I = NBA/\kappa$ is the **current sensitivity**. Increasing $N$, $B$, $A$ or using a weaker spring raises sensitivity. The **voltage sensitivity** is $\theta/V=\dfrac{NBA}{\kappa G}$, where $G$ is the coil resistance. Raising $N$ increases the current sensitivity but also $G$ (proportionally to $N$), so the voltage sensitivity of a given design does not necessarily improve. Damping (eddy currents in the aluminium coil frame) brings the pointer to rest quickly. Conversion to ammeter and voltmeter uses shunts and multipliers ([Chapter 26](026-dc-circuits.md)).

---

## 9. Magnetic Moments in Atoms

An electron in a circular orbit of radius $r$ with speed $v$ forms a tiny current loop: charge $e$ passes any point once per period $T=2\pi r/v$, so $I=ev/(2\pi r)$ and

$$\mu = IA = \frac{ev}{2\pi r}\pi r^2 = \frac{evr}2 = \frac{e}{2m}\,(mvr) = \frac{e}{2m}L,$$

where $L=mvr$ is the orbital angular momentum. As a vector, $\vec\mu = -\dfrac{e}{2m}\vec L$ (opposite for the electron's negative charge). The ratio $\mu/L = e/2m$ is the **gyromagnetic ratio**. With $L=\hbar$ (the Bohr model's lowest orbit) we get the **Bohr magneton**

$$\mu_B=\frac{e\hbar}{2m_e}=9.27\times10^{-24}\ \text{A·m}^2. \tag{27.14}$$

The electron also has intrinsic *spin* with magnetic moment about $\mu_B$ (twice as large per unit of angular momentum: $g\approx2$). These atomic moments underlie paramagnetism and ferromagnetism ([Chapter 28](028-magnetic-sources.md)).

---

## Worked Examples

### Example 1 — Force on a proton

**Given:**
- $v = 3.0\times10^6$ m/s at $\theta = 30^\circ$ to the field
- $B = 0.50$ T

**Find:** the force and the acceleration.

**Solution:**

**Step 1 — Magnetic force.**

$$F = qvB\sin\theta = (1.602\times10^{-19})(3.0\times10^6)(0.50)(0.50) = 1.2\times10^{-13}\ \text{N}$$

**Step 2 — Acceleration.**

$$a = \frac{F}{m} = \frac{1.2\times10^{-13}}{1.673\times10^{-27}} = 7.2\times10^{13}\ \text{m/s}^2$$

It is perpendicular to $\vec v$, so it changes direction only.

**Check:** a huge acceleration on a tiny mass; compare $F$ with the proton's weight, $1.6\times10^{-26}$ N ✓

**Answer:** $F = 1.2\times10^{-13}$ N, $a = 7.2\times10^{13}\ \text{m/s}^2$.

---

### Example 2 — Electron circular path

**Given:**
- Electron accelerated from rest through 500 V
- Enters $B=1.0$ mT perpendicular to its velocity

**Find:** $v$ and $r$.

**Solution:**

**Step 1 — Speed from the energy gained.**

$$v=\sqrt{\frac{2eV}{m}}=\sqrt{\frac{2(1.602\times10^{-19})(500)}{9.109\times10^{-31}}} = 1.33\times10^7\ \text{m/s}$$

**Step 2 — Radius.**

$$r = \frac{mv}{eB} = \frac{(9.109\times10^{-31})(1.326\times10^7)}{(1.602\times10^{-19})(1.0\times10^{-3})}=7.5\times10^{-2}\ \text{m}$$

**Check:**

$$r=\frac1B\sqrt{\frac{2mV}{e}} = 75\ \text{mm} ✓$$

The period is $T=2\pi m/(eB)=3.6\times10^{-8}$ s.

**Answer:** $v = 1.33\times10^7$ m/s, $r = 7.5$ cm.

---

### Example 3 — Helical motion

**Given:**
- Proton, $K = 2.0$ keV
- Angle $60^\circ$ to $B=0.20$ T

**Find:** the radius and the pitch.

**Solution:**

**Step 1 — Speed.**

$$v=\sqrt{\frac{2K}{m}}=\sqrt{\frac{2(2000)(1.602\times10^{-19})}{1.673\times10^{-27}}} = 6.19\times10^5\ \text{m/s}$$

**Step 2 — Resolve the velocity.**

$$v_\perp = v\sin60^\circ = 5.36\times10^5\ \text{m/s}$$

$$v_\parallel = v\cos60^\circ = 3.09\times10^5\ \text{m/s}$$

**Step 3 — Radius (from $v_\perp$).**

$$r = \frac{mv_\perp}{eB} = \frac{(1.673\times10^{-27})(5.36\times10^5)}{(1.602\times10^{-19})(0.20)} = 2.8\times10^{-2}\ \text{m}$$

**Step 4 — Pitch (advance along $B$ in one period).**

$$p=\frac{2\pi m v_\parallel}{eB} = 0.10\ \text{m}$$

**Answer:** $r = 2.8$ cm, pitch $= 0.10$ m.

---

### Example 4 — Velocity selector and mass spectrometer

**Given:**
- Singly charged neon ions (20 u and 22 u) accelerated through 1.0 kV
- Enter a field $B'=0.25$ T
- Optional selector: $E=2.0\times10^5$ V/m, $B=0.10$ T

**Find:** the radii and the spacing of the landing points.

**Solution:**

**Step 1 — Radius formula.**

$$r=\frac1{B'}\sqrt{\frac{2mV}{e}}$$

**Step 2 — 20 u ($m = 3.321\times10^{-26}$ kg).**

$$r_{20}=\frac{1}{0.25}\sqrt{\frac{2(3.321\times10^{-26})(1000)}{1.602\times10^{-19}}} = 8.14\times10^{-2}\ \text{m}$$

**Step 3 — 22 u.**

$$r_{22}=8.54\times10^{-2}\ \text{m}$$

**Step 4 — Separation of landing points (diameters).**

$$\Delta = 2(r_{22}-r_{20}) = 8.0\times10^{-3}\ \text{m}=8.0\ \text{mm}$$

**Check:**

$$\frac{r_{22}}{r_{20}}=\sqrt{\frac{22}{20}}=1.049 ✓$$

With the selector, $v=E/B=2.0\times10^6$ m/s.

**Answer:** $r_{20}=8.14$ cm, $r_{22}=8.54$ cm, separation $8.0$ mm.

---

### Example 5 — Cyclotron

**Given:**
- Protons, $B=1.5$ T, $R=0.50$ m

**Find:** the oscillator frequency, final speed, and energy.

**Solution:**

**Step 1 — Frequency.**

$$f = \frac{eB}{2\pi m} = \frac{(1.602\times10^{-19})(1.5)}{2\pi(1.673\times10^{-27})} = 2.29\times10^7\ \text{Hz}=22.9\ \text{MHz}$$

**Step 2 — Final speed.**

$$v=\frac{eBR}{m}=7.2\times10^7\ \text{m/s}$$

This is about $0.24c$, so relativistic corrections are already a few percent.

**Step 3 — Final energy.**

$$K = \tfrac12mv^2 = 4.3\times10^{-12}\ \text{J} = 27\ \text{MeV}$$

**Check:** with 50 kV per gap crossing, the number of turns is $27\ \text{MeV}/(2\times50\ \text{keV})\approx270$ ✓

**Answer:** $f = 22.9$ MHz, $v = 7.2\times10^7$ m/s, $K = 27$ MeV.

---

### Example 6 — Hall voltage

**Given:**
- Copper strip: $t=1.0$ mm, $I = 10$ A, $B=1.0$ T, $n=8.5\times10^{28}\ \text{m}^{-3}$
- Semiconductor strip: $n=5.0\times10^{21}\ \text{m}^{-3}$, $t=0.50$ mm, $I=2.0$ mA, $B=0.40$ T

**Find:** $V_H$ for each.

**Solution:**

**Step 1 — Copper.**

$$V_H = \frac{IB}{nqt}=\frac{(10)(1.0)}{(8.5\times10^{28})(1.602\times10^{-19})(1.0\times10^{-3})} = 7.3\times10^{-7}\ \text{V} = 0.73\ \mu\text{V}$$

**Step 2 — Semiconductor.**

$$V_H = \frac{(2.0\times10^{-3})(0.40)}{(5.0\times10^{21})(1.602\times10^{-19})(5.0\times10^{-4})} = 2.0\times10^{-3}\ \text{V}=2.0\ \text{mV}$$

**Check:** the metal Hall voltage is a million times smaller than the current's ohmic drop; semiconductors are much better sensors ✓

**Answer:** copper $0.73\ \mu$V; semiconductor $2.0$ mV.

---

### Example 7 — Force on wires (calculus)

**Part (a) — Given:** a straight wire 0.40 m long, $I = 5.0$ A, at $90^\circ$ to $B=0.30$ T.

**Solution:**

$$F = BIL = (0.30)(5.0)(0.40)=0.60\ \text{N}$$

**Part (b) — Given:** a semicircular wire, $R=0.10$ m, $I=5.0$ A, in $B=0.30$ T perpendicular to its plane.

**Find:** the force.

**Solution:**

**Step 1 — Force on an element** at polar angle $\phi$ (diameter along $x$). It is radial with magnitude

$$dF = IBR\,d\phi$$

**Step 2 — Keep only the component along the symmetry axis.** The component parallel to the diameter cancels by symmetry, leaving $IBR\sin\phi\,d\phi$.

**Step 3 — Integrate.**

$$F=IBR\int_0^\pi\sin\phi\,d\phi=2IBR=2(5.0)(0.30)(0.10)=0.30\ \text{N}$$

**Check:** this equals the force on the straight diameter (Section 6.2) ✓

**Answer:** (a) $0.60$ N; (b) $0.30$ N.

---

### Example 8 — Torque and energy

**Given:**
- $N=50$ turns, $4.0\ \text{cm}\times6.0\ \text{cm}$
- $I=2.0$ A, $B=0.80$ T
- Normal at $60^\circ$ to $\vec B$

**Find:** $\mu$, $\tau$, $U$.

**Solution:**

**Step 1 — Area and magnetic moment.**

$$A=2.4\times10^{-3}\ \text{m}^2$$

$$\mu=NIA=(50)(2.0)(2.4\times10^{-3})=0.24\ \text{A·m}^2$$

**Step 2 — Torque.**

$$\tau=\mu B\sin\theta=(0.24)(0.80)(0.866)=0.166\ \text{N·m}$$

**Step 3 — Potential energy.**

$$U=-\mu B\cos\theta=-(0.24)(0.80)(0.50)=-0.096\ \text{J}$$

**Answer:** $\mu = 0.24\ \text{A·m}^2$, $\tau = 0.166$ N·m, $U = -0.096$ J.

---

### Example 9 — Galvanometer

**Given:**
- $N=100$, $A=2.0\times10^{-4}\ \text{m}^2$, $B=0.20$ T
- $\kappa=1.0\times10^{-6}$ N·m/rad

**Find:** the current sensitivity and the current for 0.50 rad deflection.

**Solution:**

**Step 1 — Sensitivity.**

$$\frac{\theta}{I}=\frac{NBA}{\kappa} = \frac{(100)(0.20)(2.0\times10^{-4})}{1.0\times10^{-6}}=4.0\times10^3\ \text{rad/A}$$

**Step 2 — Current for 0.50 rad.**

$$I = \frac{0.50}{4000}=1.25\times10^{-4}\ \text{A} = 125\ \mu\text{A}$$

**Answer:** $4.0\times10^3$ rad/A; $I = 125\ \mu$A.

---

### Example 10 — Orbital moment of the hydrogen electron

**Given:**
- Bohr radius $r=5.29\times10^{-11}$ m
- Speed $2.19\times10^6$ m/s

**Find:** $\mu$, and compare with $\mu_B$.

**Solution:**

**Step 1 — Orbital moment.**

$$\mu = \frac{evr}{2}=\frac{(1.602\times10^{-19})(2.19\times10^6)(5.29\times10^{-11})}{2} = 9.28\times10^{-24}\ \text{A·m}^2$$

**Check:** this equals $\mu_B$, since $L=mvr=\hbar$ in the ground state of the Bohr model ✓

**Answer:** $\mu = 9.28\times10^{-24}\ \text{A·m}^2 = \mu_B$.

---

### Example 11 — Non-uniform field on a wire (calculus)

**Given:**
- Wire from $x=0$ to $L=0.50$ m, $I=4.0$ A
- Field perpendicular to the wire: $B=B_0x/L$, $B_0=0.60$ T

**Find:** the force and where it acts.

**Solution:**

**Step 1 — Total force.**

$$F=\int_0^L IB\,dx=\frac{IB_0}{L}\cdot\frac{L^2}{2}=\frac{IB_0L}{2}=\frac{(4.0)(0.60)(0.50)}{2}=0.60\ \text{N}$$

**Step 2 — Line of action (centre of the force distribution).**

$$\bar x=\frac{\int x\,B\,dx}{\int B\,dx}=\frac{\int_0^Lx^2dx}{\int_0^Lx\,dx}=\frac{L^3/3}{L^2/2}=\tfrac23L=0.33\ \text{m}$$

**Answer:** $F = 0.60$ N, acting at $0.33$ m from the $x=0$ end.

---

### Example 12 — Oscillating compass needle and E×B

**Part (a) — Given:**
- $\mu=0.20\ \text{A·m}^2$, $J=1.0\times10^{-7}\ \text{kg·m}^2$
- Earth's field $50\ \mu$T

**Find:** the oscillation period.

**Solution:**

$$T=2\pi\sqrt{\frac{J}{\mu B}}=2\pi\sqrt{\frac{10^{-7}}{0.20\times5.0\times10^{-5}}}=2\pi\sqrt{0.010}=0.63\ \text{s}$$

**Part (b) — Given:** electrons with $K=500$ eV ($v=1.326\times10^7$ m/s) pass undeflected in $E=4.0\times10^3$ V/m.

**Find:** $B$, and the orbit radius when $E$ is switched off.

**Solution:**

**Step 1 — Balance of forces.**

$$B=\frac Ev=3.0\times10^{-4}\ \text{T}$$

**Step 2 — Orbit with $E$ off.**

$$r=\frac{mv}{eB}=0.25\ \text{m}$$

**Answer:** (a) $T=0.63$ s; (b) $B=3.0\times10^{-4}$ T, $r=0.25$ m.

---

## Common Mistakes
- Using $F=qvB$ when $\vec v$ is not perpendicular to $\vec B$: the correct form is $qvB\sin\theta$.
- Forgetting that the force on a negative charge (electron) is opposite to the right-hand-rule result.
- Believing a magnetic field can speed up a particle. It cannot: it does no work.
- Drawing the force along the field line. It is perpendicular to both $\vec v$ and $\vec B$.
- Confusing the direction of conventional current with electron flow when using $I\vec L\times\vec B$.
- Mixing up the Hall polarity: for electrons and positive carriers the same current direction gives *opposite* polarity.
- In the cyclotron, thinking the final energy depends on the accelerating voltage; it depends on $B$ and $R$ (and the gap voltage only sets the number of turns).
- Using the radius formula $r=mv/qB$ with $v$ replaced by the full speed in helical motion; use $v_\perp$ only.
- Believing a closed loop in a uniform field has no torque as well as no force. Net force is zero but net torque is generally not.
- Forgetting the factor $N$ for multi-turn coils, or using $\sin\theta$ with $\theta$ measured to the *plane* instead of to the *normal* (that would give $\cos$).
- Misplacing units of $B$: the tesla, not the gauss, in SI formulas (1 G $=10^{-4}$ T).

---

## Practice Sets

### Level A (Basic)
1. A proton moves at $2.0\times10^6$ m/s perpendicular to a 0.10 T field. Find the magnetic force.
2. An electron moves east in a field pointing north. In which direction is the force (up, down, east, west)?
3. Find the radius of the path of an electron at $1.0\times10^7$ m/s in a $0.50$ mT field perpendicular to its velocity.
4. Find the period and angular frequency of a proton in a $1.0$ T field.
5. A $0.50$ m wire carrying $4.0$ A is perpendicular to a $0.20$ T field. Find the force.
6. A $2.0$ m wire carrying $3.0$ A makes $30^\circ$ with a $0.50$ T field. Find the force.
7. In a velocity selector $E=3000$ V/m and $B=0.020$ T. Find the selected speed.
8. A coil of 10 turns, area $0.020\ \text{m}^2$, carries $1.5$ A with its plane parallel to a $0.40$ T field. Find the torque.
9. Find the magnetic moment of a coil of 200 turns, radius 5.0 cm, carrying 0.30 A.
10. In a metal strip the drift speed is $2.0\times10^{-4}$ m/s, width 2.0 cm and $B=0.50$ T. Find the Hall voltage.
11. Find the cyclotron frequency of an electron in a 0.10 T field.
12. What work does a magnetic field do on a proton during one complete revolution in a circular path? Explain.

### Level B (Standard)
1. A proton is accelerated through 2.0 kV from rest and enters a $0.30$ T field perpendicularly. Find the radius.
2. An electron of kinetic energy 500 eV enters a 2.0 mT field at $40^\circ$ to the field. Find the radius and pitch of its helix.
3. Sodium ions Na⁺ (23 u) pass through a velocity selector with $E=5.0\times10^4$ V/m and $B=0.25$ T, then enter a field of $0.25$ T. Find the radius of the path.
4. A cyclotron for deuterons has $B=1.2$ T and a dee radius 0.60 m. Find the oscillator frequency and the maximum energy (in MeV). ($m_d=3.344\times10^{-27}$ kg.)
5. A semiconductor strip of thickness $0.20$ mm carrying $4.0$ mA in a field of $0.50$ T has Hall voltage $2.5$ mV. Find the carrier density.
6. A horizontal wire of length $20$ cm and mass $15$ g lies perpendicular to a horizontal $0.25$ T field. What current makes it float?
7. A wire bent into a right angle has sides $0.30$ m and $0.40$ m (joined at the right angle) and carries $2.0$ A in a $0.50$ T field perpendicular to the plane. Find the net force.
8. A rectangular loop $0.10\ \text{m}\times0.20$ m, 40 turns, $1.2$ A in a $0.50$ T field; its normal makes $30^\circ$ with the field. Find the torque, and the work needed to rotate it from $\theta=0$ to $\theta=180^\circ$.
9. A galvanometer coil has $N=50$, $A=3.0\times10^{-4}\ \text{m}^2$, $B=0.15$ T, $\kappa=4.5\times10^{-6}$ N·m/rad. Find the current sensitivity and the current for 0.50 rad.
10. In the Bohr model the electron has $r=5.3\times10^{-11}$ m and $v=2.19\times10^6$ m/s. Find its orbital magnetic moment and the ratio $\mu/L$.
11. A wire of length $0.50$ m along $x$ carries 4.0 A in a field $B=B_0x/L$ with $B_0=0.60$ T, perpendicular to the wire. Find the force and where it acts.
12. Electrons of kinetic energy 500 eV pass undeflected through crossed fields with $E=4.0\times10^3$ V/m. Find $B$, and the radius of their orbit when $E$ is switched off.

### Level C (Challenge)
1. A particle of charge $q$, mass $m$ and speed $v$ enters a region of uniform field $B$ (perpendicular to its velocity) with width $d$, moving perpendicular to the boundary. Show that it leaves deflected through $\alpha$, with $\sin\alpha=qBd/(mv)$. What if $d>mv/(qB)$?
2. A charge $q$ starts from rest in uniform perpendicular fields $\vec E=E\hat y$ and $\vec B=B\hat z$. Solve for $x(t)$ and $y(t)$, and find the maximum $y$ and the average drift speed.
3. A circular loop of radius $a$ carries current $I$ in a diverging field with axial symmetry; at the loop the radial component of the field is $B_r$. Find the net force. For $a=2.0$ cm, $I=5.0$ A and $B_r=0.50$ T find $F$ (and show that $F=\pi a^2I\,\lvert dB_z/dz\rvert$ when $B_r=\tfrac12a\lvert dB_z/dz\rvert$).
4. (Magnetic mirror) A particle in a slowly varying field has a constant $\mu=mv_\perp^2/2B$. If it starts in a field $B_0$ with its velocity making angle $\alpha_0$ to $\vec B$, find the field strength at which it reflects. Evaluate for $B_0=0.10$ T and $\alpha_0=30^\circ$.
5. A thin non-conducting disc of radius $R$ carries uniform surface charge density $\sigma$ and spins at angular speed $\omega$ about its axis. Find its magnetic moment in terms of $\sigma$, $\omega$, $R$. Evaluate for total charge $2.0\ \mu$C, $R=0.10$ m, $\omega=100$ rad/s.
6. A flexible conducting loop of length $L$ carries current $I$ in a uniform field $B$ perpendicular to its plane. Find the tension in the loop. Evaluate for $L=0.60$ m, $I=5.0$ A, $B=0.20$ T.
7. Protons are accelerated in a synchrocyclotron to 300 MeV. By what fraction must the oscillator frequency decrease (compared with the non-relativistic value $qB/2\pi m$)? ($m_pc^2=938.3$ MeV.)
8. (Stern–Gerlach) A beam of silver atoms of mass $1.79\times10^{-25}$ kg at speed 500 m/s passes through a region of length $0.040$ m in which $dB/dz=1.0\times10^3$ T/m. Each atom has a magnetic moment of $\pm\mu_B$ along $z$. Find the deflection of each beam on leaving, and the separation of the two beams.

---

## Chapter Summary
- $\vec F=q(\vec E+\vec v\times\vec B)$; the magnetic part is perpendicular to $\vec v$ and does no work.
- Uniform $\vec B$: $r=mv/(qB)$, $T=2\pi m/(qB)$ independent of speed; helix with pitch $2\pi mv_\parallel/(qB)$.
- Crossed fields: $v=E/B$ (selector); E×B drift $E/B$.
- Mass spectrometer: $r=\dfrac1{B}\sqrt{2mV/q}$; cyclotron $f=qB/2\pi m$, $K_{max}=q^2B^2R^2/2m$.
- Hall voltage $V_H=IB/(nqt)$; its sign identifies the carrier.
- Force on a wire: $\vec F=I\vec L\times\vec B$ (curved wire: use the chord); zero net force on a closed loop in a uniform field.
- Loop: $\vec\mu=NI\vec A$, $\vec\tau=\vec\mu\times\vec B$, $U=-\vec\mu\cdot\vec B$.
- Galvanometer: $\theta=NBAI/\kappa$ (radial field gives a linear scale).
- Orbital moment $\mu=(e/2m)L$; Bohr magneton $9.27\times10^{-24}$ A·m².

## Formula Sheet
| Quantity | Equation | Symbols |
|---|---|---|
| Lorentz force | $\vec F=q(\vec E+\vec v\times\vec B)$ | $q$ charge, $\vec v$ velocity |
| Magnetic force | $F=qvB\sin\theta$ | $\theta$ between $\vec v$, $\vec B$ |
| Radius | $r=mv/(qB)=p/(qB)$ | $v\perp B$ |
| Period, frequency | $T=2\pi m/(qB)$, $f=qB/(2\pi m)$ | |
| Pitch | $p=2\pi mv_\parallel/(qB)$ | |
| Selector | $v=E/B$ | |
| Spectrometer | $r=\frac1B\sqrt{2mV/q}$ | $V$ acceleration voltage |
| Cyclotron | $K_{max}=q^2B^2R^2/2m$ | $R$ dee radius |
| Hall | $V_H=IB/(nqt)$ | $t$ thickness along $B$ |
| Wire | $\vec F=I\vec L\times\vec B$ | $\vec L$ along current |
| Moment | $\vec\mu=NI\vec A$ | A·m² |
| Torque | $\vec\tau=\vec\mu\times\vec B$; $\tau=NIAB\sin\theta$ | |
| Energy | $U=-\vec\mu\cdot\vec B$ | |
| Galvanometer | $\theta=NBAI/\kappa$ | $\kappa$ torsion constant |
| Orbital moment | $\vec\mu=-(e/2m)\vec L$; $\mu_B=e\hbar/2m$ | |

## Answer Key

### Level A
- **A1.** $3.2\times10^{-14}$ N
- **A2.** Downward
  - For $\hat x$ = east, $\hat y$ = north: $\hat x\times\hat y=$ up; the electron gives down
- **A3.** $0.11$ m
- **A4.** $T=6.56\times10^{-8}$ s; $\omega=9.58\times10^7$ rad/s
- **A5.** $0.40$ N
- **A6.** $1.5$ N
- **A7.** $1.5\times10^{5}$ m/s
- **A8.** $0.12$ N·m
- **A9.** $0.47\ \text{A·m}^2$
- **A10.** $2.0\ \mu$V
- **A11.** $2.8\times10^9$ Hz
- **A12.** Zero
  - The force is always perpendicular to the velocity, so $W=\int\vec F\cdot d\vec s=0$
  - The speed is constant

### Level B
- **B1.** $2.2\times10^{-2}$ m
- **B2.** $v=1.33\times10^7$ m/s; $r=2.4\times10^{-2}$ m; pitch $=0.18$ m
- **B3.** $v=2.0\times10^5$ m/s; $r=0.19$ m
- **B4.** $f=9.15$ MHz; $K_{max}=1.99\times10^{-12}\text{ J}=12.4$ MeV
- **B5.** $n=2.5\times10^{22}\ \text{m}^{-3}$
- **B6.** $I=mg/(BL)=2.9$ A
- **B7.** $F=IB(0.50\ \text{m})=0.50$ N
  - This is the force on the straight chord of length 0.50 m
- **B8.** $\mu=0.96\ \text{A·m}^2$; $\tau=0.24$ N·m; $W=2\mu B=0.96$ J
- **B9.** $500$ rad/A; $1.0$ mA
- **B10.** $\mu=9.3\times10^{-24}\ \text{A·m}^2$; $\mu/L=e/2m=8.8\times10^{10}$ C/kg
- **B11.** $F=0.60$ N at $\tfrac23L=0.33$ m from the $x=0$ end
- **B12.** $B=3.0\times10^{-4}$ T; $r=0.25$ m

### Level C
- **C1.** $\sin\alpha=d/r=qBd/(mv)$
  - The circle's centre lies on the boundary line through the entry point
  - The particle exits when the lateral advance is $d=r\sin\alpha$
  - If $d>r$ it turns round and emerges from the entry face after a semicircle (reflected, deflection $180^\circ$)
- **C2.** Cycloid, with $\omega=qB/m$:
  - $x=\dfrac{E}{B\omega}(\omega t-\sin\omega t)$
  - $y=\dfrac E{B\omega}(1-\cos\omega t)$
  - $y_{max}=2E/(B\omega)=2mE/(qB^2)$; average drift $E/B$ along $x$
  - Start from $\dot v_x=\omega v_y$, $\dot v_y=qE/m-\omega v_x$
- **C3.** $F=2\pi aIB_r$ along the axis $=2\pi(0.020)(5.0)(0.50)=0.31$ N
  - $\nabla\cdot\vec B=0$ gives $B_r=-\tfrac a2\,dB_z/dz$
  - So $F=2\pi aI\cdot\tfrac a2\lvert dB_z/dz\rvert=\pi a^2I\lvert dB_z/dz\rvert$
- **C4.** $B_m=B_0/\sin^2\alpha_0=0.40$ T
  - $\mu$ invariance and energy conservation give $v_\perp^2/B=$ const
  - At the turning point $v_\perp=v$
- **C5.** $\mu=\pi\sigma\omega R^4/4=QR^2\omega/4=5.0\times10^{-7}\ \text{A·m}^2$
  - Ring of radius $r$: $dI=\sigma\omega r\,dr$
  - $d\mu=\pi r^2dI$; integrate, with $Q=\sigma\pi R^2$
- **C6.** $T=IBr=IBL/2\pi=0.095$ N
  - Balance an element $d\theta$: $IBr\,d\theta=2T\sin(d\theta/2)\approx T\,d\theta$
- **C7.** $f/f_0=1/\gamma=0.758$, a 24% decrease
  - $\gamma=1+K/mc^2=1.320$
- **C8.** Each beam deflects $\Delta z=1.7\times10^{-7}$ m; separation $=0.33\ \mu$m
  - $a=\mu_B(dB/dz)/m=52\ \text{m/s}^2$
  - $t=L/v=8.0\times10^{-5}$ s
  - $\Delta z=\tfrac12at^2$
