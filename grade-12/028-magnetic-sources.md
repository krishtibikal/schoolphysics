# Chapter 28 — Sources of Magnetic Fields
*Grade 12*

## Learning Goals
By the end of this chapter you will be able to:
- State the Biot–Savart law and use it to derive the field of a straight wire (finite and infinite), a circular arc, a ring on its axis and a solenoid on its axis.
- State Ampère's law, choose an Amperian loop using symmetry, and apply it to a long wire (inside and outside), a solenoid, a toroid and a current sheet.
- Calculate the force per unit length between parallel currents and explain the SI definition of the ampere.
- Superpose fields from several sources, including planar loops and multiple wires.
- Explain Gauss's law for magnetism and the absence of magnetic monopoles.
- Distinguish diamagnetism, paramagnetism and ferromagnetism using $\chi$, $\mu_r$, $\vec M$, $\vec H$; interpret a hysteresis loop.
- Describe Earth's magnetic field (declination, inclination, horizontal component).
- Write the field of a magnetic dipole on its axis and on its equator and relate it to the field of a current loop.

## Key Terms
**Biot–Savart law**, **permeability of free space**, **Ampère's law**, **Amperian loop**, **solenoid**, **toroid**, **ampere**, **Gauss's law for magnetism**, **magnetic monopole**, **magnetisation**, **magnetic intensity $H$**, **susceptibility**, **relative permeability**, **diamagnetic**, **paramagnetic**, **ferromagnetic**, **domain**, **hysteresis**, **remanence**, **coercivity**, **Curie temperature**, **declination**, **inclination (dip)**, **magnetic dipole**.

---

## 1. From Currents to Fields

[Chapter 27](027-magnetic-force.md) described what a magnetic field does to moving charges. Now we ask where fields come from. Ørsted's discovery was that **electric currents produce magnetic fields**. Just as Coulomb's law gives the electric field of point charges, the **Biot–Savart law** gives the magnetic field of current elements; and just as Gauss's law is the shortcut for symmetric charge distributions, **Ampère's law** is the shortcut for symmetric currents.

![Magnetic field of a long straight wire](assets/ch028-wire-field.svg)

---

## 2. The Biot–Savart Law

A small element of wire $d\vec l$ carrying current $I$ (direction of the conventional current) produces at a point displaced by $\vec r$ from the element a field

$$d\vec B = \frac{\mu_0}{4\pi}\,\frac{I\,d\vec l\times\hat r}{r^2},\qquad dB=\frac{\mu_0}{4\pi}\frac{I\,dl\,\sin\theta}{r^2}, \tag{28.1}$$

where $\hat r=\vec r/r$ and $\theta$ is the angle between $d\vec l$ and $\vec r$. The constant

$$\mu_0 = 4\pi\times10^{-7}\ \text{T·m/A}=1.2566\times10^{-6}\ \text{T·m/A}$$

is the **permeability of free space**. Compare with Coulomb's law: $dB$ falls as $1/r^2$ but the direction is *perpendicular* to both $d\vec l$ and $\vec r$ (given by the right-hand rule: point the fingers along $d\vec l$, curl toward $\hat r$, thumb gives $d\vec B$). The total field is the vector sum (superposition):

$$\vec B=\frac{\mu_0 I}{4\pi}\int\frac{d\vec l\times\hat r}{r^2}.$$

Along the line of the current element itself ($\theta=0$) the field is zero. Note that $\mu_0\varepsilon_0=1/c^2$, a hint that electromagnetism and light are connected ([Chapter 31](031-em-waves.md)).

**A point charge** moving with velocity $\vec v$ is equivalent to $I\,d\vec l=q\vec v$, so $\vec B=\dfrac{\mu_0}{4\pi}\dfrac{q\vec v\times\hat r}{r^2}$ (valid for $v\ll c$).

### 2.1 Straight wire segment

![Geometry for a finite wire](assets/ch028-biot-savart.svg)

Let a straight wire lie along a line, and let $P$ be at perpendicular distance $a$ from it. Measure the position of an element by its distance $l$ along the wire from the foot of the perpendicular; $r^2=a^2+l^2$ and $\sin\theta=a/r$. Use the angle $\varphi$ between $\vec r$ and the perpendicular: $l=a\tan\varphi$, $dl=a\sec^2\varphi\,d\varphi$, $r=a\sec\varphi$, $\sin\theta=\cos\varphi$.

$$B=\frac{\mu_0I}{4\pi}\int\frac{\sin\theta\,dl}{r^2}=\frac{\mu_0I}{4\pi}\int_{-\varphi_1}^{\varphi_2}\frac{\cos\varphi\;a\sec^2\varphi\,d\varphi}{a^2\sec^2\varphi}=\frac{\mu_0I}{4\pi a}\int_{-\varphi_1}^{\varphi_2}\cos\varphi\,d\varphi,$$

so

$$\boxed{B=\frac{\mu_0 I}{4\pi a}\,(\sin\varphi_1+\sin\varphi_2)} \tag{28.2}$$

where $\varphi_1,\varphi_2$ are the angles subtended at $P$ by the two ends, measured from the perpendicular. For a **very long (infinite) wire**, $\varphi_1=\varphi_2=90^\circ$:

$$\boxed{B=\frac{\mu_0I}{2\pi a}} \tag{28.3}$$

with field lines forming circles around the wire (right-hand rule: thumb along $I$, fingers curl along $\vec B$). For a *semi-infinite* wire at a point opposite its end ($\varphi_1=0$, $\varphi_2=90^\circ$): $B=\mu_0I/(4\pi a)$, half the infinite value.

### 2.2 Circular arc

For a circular arc of radius $R$ subtending angle $\phi$ (radians) at the centre $C$, every element is perpendicular to the radius: $\theta=90^\circ$, $r=R$:

$$B_C=\frac{\mu_0I}{4\pi}\frac{\phi R}{R^2}=\frac{\mu_0I\phi}{4\pi R}. \tag{28.4}$$

For a full circle, $\phi=2\pi$ giving $\mu_0I/2R$; for a semicircle, $\mu_0I/4R$. Straight segments whose extension passes through $C$ contribute nothing ($d\vec l\parallel\hat r$).

### 2.3 Circular loop on its axis

A ring of radius $R$ carries $I$; $P$ lies on the axis a distance $x$ from the centre. Every element is perpendicular to the line from the element to $P$, so $dB=\dfrac{\mu_0 I\,dl}{4\pi(R^2+x^2)}$, directed perpendicular to that line. By symmetry the components perpendicular to the axis cancel; only the axial component survives, a fraction $R/\sqrt{R^2+x^2}$ of $dB$:

$$B_x=\oint dB\,\frac{R}{\sqrt{R^2+x^2}}=\frac{\mu_0I}{4\pi(R^2+x^2)}\cdot\frac{R}{\sqrt{R^2+x^2}}\cdot2\pi R,$$

$$\boxed{B_x=\frac{\mu_0IR^2}{2\,(R^2+x^2)^{3/2}}}\qquad\text{(N turns: multiply by }N). \tag{28.5}$$

At the centre $x=0$: $B=\mu_0I/2R$. Far away, $x\gg R$: $B\approx\dfrac{\mu_0IR^2}{2x^3}=\dfrac{\mu_0}{2\pi}\dfrac{\mu}{x^3}$ with $\mu=I\pi R^2$ the dipole moment: the *dipole* field, Section 8.

**Helmholtz coils.** Two identical coaxial coils of radius $R$ separated by $R$ give a very uniform field near the centre, because the first and second derivatives of $B$ vanish at the midpoint (Level C problem 6): $B=\left(\tfrac45\right)^{3/2}\dfrac{\mu_0NI}{R}$.

### 2.4 Solenoid on its axis

A solenoid has $n$ turns per metre, radius $R$, and carries $I$. Consider a thin slice $dx$ with current $nI\,dx$ (effectively a ring) at position $x$ from the field point. Using Eq. 28.5 with $\sin\alpha=R/\sqrt{R^2+x^2}$ where $\alpha$ is the angle at $P$:

$$dB=\frac{\mu_0nI\,R^2\,dx}{2(R^2+x^2)^{3/2}}.$$

Substituting $x=R\cot\alpha$, $dx=-R\csc^2\alpha\,d\alpha$, $(R^2+x^2)^{3/2}=R^3\csc^3\alpha$ gives $dB=\tfrac12\mu_0nI\sin\alpha\,d\alpha$ in magnitude, so integrating between the angles $\alpha_1,\alpha_2$ of the near and far ends:

$$B=\frac{\mu_0nI}{2}(\cos\alpha_1-\cos\alpha_2)\;\Big(\text{or }\tfrac{\mu_0nI}{2}(\cos\beta_1+\cos\beta_2)\text{ with angles from the axis at each end}\Big). \tag{28.6}$$

- **Infinitely long solenoid**, point inside: $\alpha_1\to0,\alpha_2\to\pi$: $B=\mu_0nI$.
- **At the end of a long solenoid**: $\alpha_1=0,\alpha_2=\pi/2$: $B=\tfrac12\mu_0nI$.
- **Midpoint of a finite solenoid** of length $L$: $B=\mu_0nI\,\dfrac{L}{\sqrt{L^2+4R^2}}$.

---

## 3. Ampère's Law

Take any closed path (an **Amperian loop**) and the current $I_{enc}$ that passes through any surface bounded by it:

$$\oint\vec B\cdot d\vec l=\mu_0I_{enc}, \tag{28.7}$$

with the sense of the loop and the direction of positive current related by the right-hand rule. Like Gauss's law it is *always true* (for steady currents), but is *useful* for finding $\vec B$ only when symmetry lets $B$ be pulled out of the integral. The procedure: (1) from the symmetry decide the direction and the dependence of $\vec B$; (2) choose a loop along which $B$ is constant and parallel to $d\vec l$ (or perpendicular, where it contributes nothing); (3) count $I_{enc}$ with signs; (4) solve for $B$.

### 3.1 Long straight wire (radius $R$, uniform current density)

By symmetry the field lines are circles. Choose a circle of radius $r$ centred on the wire. $\oint B\,dl=B(2\pi r)=\mu_0I_{enc}$.

- Outside, $r\ge R$: $I_{enc}=I$, $B=\dfrac{\mu_0I}{2\pi r}$ (as for a thin wire).
- Inside, $r<R$: $I_{enc}=I\dfrac{\pi r^2}{\pi R^2}$, so $B=\dfrac{\mu_0Ir}{2\pi R^2}$, rising linearly from zero at the axis to $\mu_0I/2\pi R$ at the surface, then falling as $1/r$.

### 3.2 Ideal solenoid

For an ideal long solenoid the field inside is uniform and axial, and the field outside is negligible. Take the rectangular Amperian loop of the figure, with length $L$ inside the solenoid along the axis and the return path outside (where $B\approx0$); the short sides are perpendicular to $\vec B$. The loop encloses $nL$ turns, each carrying $I$:

$$BL=\mu_0(nL)I\ \Rightarrow\ \boxed{B=\mu_0nI}. \tag{28.8}$$

![Ampère loop for a solenoid](assets/ch028-ampere.svg)

Remarkably the field is independent of position inside the solenoid, and independent of its radius. Inserting a core of relative permeability $\mu_r$ gives $B=\mu_r\mu_0nI$ (Section 7).

### 3.3 Toroid

A toroid is a solenoid bent into a doughnut with $N$ turns. By symmetry $\vec B$ is tangential (circles around the axis of symmetry). The circular loop of radius $r$ *inside* the core encloses $N$ turns: $B(2\pi r)=\mu_0NI$, so

$$B=\frac{\mu_0NI}{2\pi r}. \tag{28.9}$$

The field depends on $r$ (stronger at the inner edge). For a thin toroid of mean radius $r_0$ this is $\mu_0nI$ with $n=N/2\pi r_0$. Outside ($r$ less than the inner radius or greater than the outer radius) the enclosed net current is zero, so $B=0$.

### 3.4 Infinite current sheet

A plane carrying surface current density $K$ (A/m) in the $+y$ direction. Choose a rectangular loop straddling the sheet. By symmetry $\vec B$ is parallel to the plane and perpendicular to the current, opposite on the two sides: $2BL=\mu_0KL$, so $B=\tfrac12\mu_0K$ on each side, independent of distance. Two sheets with opposite currents give $B=\mu_0K$ between them and zero outside: it is the magnetic analogue of the parallel-plate capacitor and the same as the field of the solenoid.

---

## 4. Force Between Parallel Currents; the Ampere

Wire 1 carrying $I_1$ produces at the location of wire 2 (distance $d$) a field $B_1=\mu_0I_1/2\pi d$, directed perpendicular to wire 2. The force on a length $L$ of wire 2 is $F=I_2LB_1$, so

$$\boxed{\frac FL=\frac{\mu_0I_1I_2}{2\pi d}} \tag{28.10}$$

By Newton's third law wire 1 feels an equal and opposite force. **Parallel currents attract, antiparallel currents repel** (use the right-hand rule to confirm). (Compare: parallel *charges* repel, but parallel *currents* attract.)

![Force between two parallel currents](assets/ch028-parallel-wires.svg)

**Definition of the ampere.** Before 2019 the ampere was defined by this force: *one ampere is the constant current which, flowing in two infinitely long parallel wires of negligible cross-section 1 m apart in vacuum, produces a force of $2\times10^{-7}$ newton per metre of length.* Setting $I_1=I_2=1$ A and $d=1$ m in Eq. 28.10 gives $\mu_0/2\pi=2\times10^{-7}$ N/A², i.e. exactly $\mu_0=4\pi\times10^{-7}$. Since 2019 the ampere is defined by fixing the elementary charge $e=1.602176634\times10^{-19}$ C; $\mu_0$ is now measured to extremely high accuracy and is equal to $4\pi\times10^{-7}$ N/A² to within about $10^{-10}$ relative uncertainty.

A **pinch effect** occurs inside a current-carrying plasma or a thick conductor, whose parallel current filaments attract each other and compress the conductor radially. The Lorentz force on a solenoid's wire: adjacent turns attract and the winding experiences outward pressure $B^2/2\mu_0$ (Level C problem 5).

---

## 5. Gauss's Law for Magnetism

For any closed surface

$$\oint\vec B\cdot d\vec A=0. \tag{28.11}$$

The net magnetic flux out of any closed surface is zero: as many field lines enter as leave. This is equivalent to the statement that **there are no magnetic monopoles**: cut a bar magnet in half and you get two smaller magnets, each with N and S poles. Field lines are closed loops. The magnetic flux through an open surface is $\Phi_B=\int\vec B\cdot d\vec A$ (unit: weber, $1\ \text{Wb}=1\ \text{T·m}^2$). Monopoles are predicted by some grand unified theories (Dirac), and searches continue, but none has been found. Eq. 28.11 is the second of Maxwell's equations ([Chapter 29](029-induction.md) completes the set).

Application: the flux through the curved part of a closed surface equals minus the flux through its flat face. A uniform field $B$ through a circular opening of radius $r$ has flux $B\pi r^2$ through the opening; so the hemispherical bowl closing it has flux of the same magnitude and opposite sign.

---

## 6. Magnetic Dipoles and Their Fields

A current loop of moment $\vec\mu=NI\vec A$ produces at large distances the field of a **magnetic dipole**. On the axis ($r\gg$ loop size):

$$B_{axial}=\frac{\mu_0}{4\pi}\frac{2\mu}{r^3},\qquad B_{equatorial}=\frac{\mu_0}{4\pi}\frac{\mu}{r^3}\ \text{(antiparallel to }\vec\mu\text{)}, \tag{28.12}$$

(the axial field is exactly twice the equatorial one at equal distances), the exact analogue of the electric dipole field ([Chapter 21](021-electric-field.md)) with $p\to\mu$ and $1/4\pi\varepsilon_0\to\mu_0/4\pi$. Field lines leave the north pole of a bar magnet and re-enter at the south pole; seen from outside, a bar magnet or a short solenoid has the field of a dipole. Inside the magnet the lines continue from S to N so that they close on themselves. **A magnet is a collection of atomic current loops.**

---

## 7. Magnetic Materials

Matter responds to an applied field because atoms have magnetic moments (orbital and spin, [Chapter 27](027-magnetic-force.md) Section 9).

### 7.1 Definitions

The **magnetisation** $\vec M$ is the magnetic moment per unit volume. The **magnetic intensity** $\vec H$ is defined so that it depends only on free (conduction) currents: for a long solenoid filled with matter, $H=nI$. The total field is

$$\vec B=\mu_0(\vec H+\vec M). \tag{28.13}$$

For linear materials $\vec M=\chi\vec H$ where $\chi$ is the **magnetic susceptibility**, so $\vec B=\mu_0(1+\chi)\vec H=\mu_r\mu_0\vec H=\mu\vec H$, with **relative permeability** $\mu_r=1+\chi$. The solenoid and toroid formulas gain a factor $\mu_r$.

| Type | $\chi$ | Cause | Examples |
|---|---|---|---|
| Diamagnetic | small, negative ($\sim-10^{-5}$) | Induced moments opposing $\vec B$ (Lenz's law at atomic scale); present in all materials | Cu, Bi, Au, water, graphite |
| Paramagnetic | small, positive ($10^{-5}$ to $10^{-3}$) | Permanent atomic moments partly aligned by $\vec B$ against thermal agitation | Al, Pt, O₂, Mg |
| Ferromagnetic | large, positive, non-linear ($\mu_r\sim10^2$–$10^5$) | Exchange interaction aligns atomic moments in **domains** | Fe, Co, Ni, Gd, alloys |

**Diamagnetism.** A diamagnet is *repelled* from strong fields (a frog or a drop of water can be levitated in a field of about 16 T). Superconductors are perfect diamagnets ($\chi=-1$: the Meissner effect).

**Paramagnetism.** The aligned fraction is small at ordinary temperatures. **Curie's law**: $\chi=C/T$ (for modest fields): susceptibility inversely proportional to absolute temperature, since thermal motion competes with the alignment. A paramagnet is weakly attracted toward the strong-field region.

**Ferromagnetism.** In a ferromagnet atomic moments spontaneously align in regions (domains) of size $\sim1$–100 µm. In an unmagnetised sample the domains point randomly, so the net moment is zero. An applied field makes favourable domains grow by moving the walls and then rotates domains toward the field, until *saturation*. Above the **Curie temperature** (1043 K for Fe, 631 K for Ni, 1394 K for Co) thermal motion destroys the ordering and the material becomes paramagnetic.

### 7.2 Hysteresis

When $H$ is raised from zero then cycled, $B$ does not retrace its path (figure). The material's magnetisation depends on its history:

![Hysteresis loop](assets/ch028-hysteresis.svg)

- **Remanence** $B_r$: the field retained when $H$ returns to zero. (Permanent magnet.)
- **Coercivity** $H_c$: reverse $H$ needed to bring $B$ to zero.
- The **area** enclosed by the loop is the energy dissipated per unit volume per cycle (heat).

**Soft** magnetic materials (soft iron, silicon steel, ferrites) have narrow loops, low coercivity and are used in transformer cores and electromagnets (low loss; easily magnetised and demagnetised). **Hard** materials (steel, alnico, neodymium–iron–boron) have wide loops, high remanence and coercivity: permanent magnets, magnetic recording. A permanent magnet can be demagnetised by heating above $T_C$, by hammering or by an alternating decaying field.

### 7.3 Electromagnets

A solenoid with a soft-iron core multiplies $B$ by $\mu_r$ (hundreds to thousands), forming the electromagnet used in relays, cranes, loudspeakers and MRI.

---

## 8. Earth's Magnetic Field

Earth's field resembles that of a giant dipole tilted about $11^\circ$ from the rotation axis, of moment about $8\times10^{22}\ \text{A·m}^2$, generated by convection currents of molten iron in the outer core (the *geodynamo*). The geographic north pole is near the south pole of this dipole (hence the *north*-seeking pole of a compass needle points to it). Field strength is about $25$–$65\ \mu$T at the surface. At a given location three elements define the field:

- **Declination** $D$: angle between magnetic north and geographic north (horizontal plane).
- **Inclination (dip)** $\delta$: angle of $\vec B$ below the horizontal; $0^\circ$ at the magnetic equator, $90^\circ$ at the magnetic poles.
- **Horizontal component** $B_H=B\cos\delta$ (and vertical $B_V=B\sin\delta$), with $\tan\delta=B_V/B_H$.

The field reverses polarity at irregular intervals of several hundred thousand years (recorded in sea-floor rocks), and the magnetosphere shields us from the solar wind (the Van Allen belts and aurorae, [Chapter 27](027-magnetic-force.md)).

---

## Worked Examples

### Example 1 — Long straight wire

**Given:**
- $I=10$ A
- $r = 5.0$ cm

**Find:** $B$ at 5.0 cm.

**Solution:**

**Step 1 — Field of a long straight wire.**

$$B=\frac{\mu_0I}{2\pi r}=\frac{(2\times10^{-7})(10)}{0.05}=4.0\times10^{-5}\ \text{T}=40\ \mu\text{T}$$

**Check:** the coefficient is $\mu_0/2\pi=2\times10^{-7}$ T·m/A, and the result is comparable to Earth's field ✓

**Answer:** $B = 40\ \mu$T.

---

### Example 2 — Finite wire

**Given:**
- Straight wire 0.40 m long, $I = 6.0$ A
- Point 0.10 m from the midpoint, on the perpendicular bisector

**Find:** $B$.

**Solution:**

**Step 1 — Angle subtended at each end.**

$$\sin\varphi=\frac{0.20}{\sqrt{0.20^2+0.10^2}}=0.894$$

**Step 2 — Field.**

$$B=\frac{\mu_0I}{4\pi a}(2\sin\varphi)=\frac{(10^{-7})(6.0)}{0.10}(1.789)=1.07\times10^{-5}\ \text{T}$$

**Check:** less than the infinite-wire value of $12\ \mu$T ✓

**Answer:** $B = 10.7\ \mu$T.

---

### Example 3 — Ring

**Given:**
- Single circular loop, $R=0.10$ m, $I=5.0$ A

**Find:** $B$ at the centre and on the axis 0.20 m from the centre.

**Solution:**

**Step 1 — Centre.**

$$B=\frac{\mu_0I}{2R}=\frac{(4\pi\times10^{-7})(5.0)}{0.20}=3.14\times10^{-5}\ \text{T}$$

**Step 2 — On the axis.**

$$B=\frac{\mu_0IR^2}{2(R^2+x^2)^{3/2}}=\frac{(4\pi\times10^{-7})(5.0)(0.010)}{2(0.050)^{3/2}}=2.81\times10^{-6}\ \text{T}$$

**Check:** the dipole formula gives

$$\frac{\mu_0}{2\pi}\frac{I\pi R^2}{x^3}=3.9\ \mu\text{T}$$

This is higher than the exact value because $x=2R$ is not far enough for the dipole approximation to be accurate.

**Answer:** centre $3.14\times10^{-5}$ T; axis $2.8\ \mu$T.

---

### Example 4 — Semicircular loop

**Given:**
- Wire with two straight radial sections leading to a semicircle of radius $R=0.20$ m
- $I=8.0$ A

**Find:** $B$ at the centre $C$.

**Solution:**

**Step 1 — Straight sections.** They point toward $C$, so they contribute nothing.

**Step 2 — Semicircle.**

$$B=\frac{\mu_0I}{4R}=\frac{(4\pi\times10^{-7})(8.0)}{0.80}=1.26\times10^{-5}\ \text{T}$$

The direction follows from the right-hand rule.

**Answer:** $B = 1.26\times10^{-5}$ T.

---

### Example 5 — Square loop

**Given:**
- Square loop of side $0.20$ m, $I=4.0$ A

**Find:** $B$ at the centre.

**Solution:**

**Step 1 — One side.** Each side is a finite wire at $a=0.10$ m with $\varphi_1=\varphi_2=45^\circ$.

$$B_1=\frac{\mu_0I}{4\pi a}(2\sin45^\circ)=\frac{(10^{-7})(4.0)}{0.10}(1.414)=5.66\times10^{-6}\ \text{T}$$

**Step 2 — Four sides add in the same direction.**

$$B=4B_1=2.26\times10^{-5}\ \text{T}$$

**Answer:** $B = 2.26\times10^{-5}$ T.

---

### Example 6 — Solenoid

**Given:**
- 500 turns, length 0.25 m, $I=3.0$ A

**Find:** $B$ inside and at the end.

**Solution:**

**Step 1 — Turn density.**

$$n=\frac{500}{0.25}=2000\ \text{m}^{-1}$$

**Step 2 — Field inside.**

$$B=\mu_0nI=(4\pi\times10^{-7})(2000)(3.0)=7.54\times10^{-3}\ \text{T}=7.5\ \text{mT}$$

**Step 3 — At the end.** The field is half the interior value.

$$B_{end}\approx3.8\ \text{mT}$$

The solenoid counts as "long" if its length is much greater than its diameter.

**Answer:** $B_{inside} = 7.5$ mT, $B_{end}\approx3.8$ mT.

---

### Example 7 — Toroid

**Given:**
- $N=800$ turns, $I=2.0$ A
- Radius of the circle through the core $r=0.10$ m

**Find:** $B$.

**Solution:**

**Step 1 — Ampère's law.**

$$B=\frac{\mu_0NI}{2\pi r}=\frac{(2\times10^{-7})(800)(2.0)}{0.10}=3.2\times10^{-3}\ \text{T}$$

A point inside the hole of the toroid, or outside it, has $B=0$.

**Answer:** $B = 3.2\times10^{-3}$ T.

---

### Example 8 — Parallel wires and the ampere

**Given:**
- Two long parallel wires, 5.0 cm apart
- 20 A and 30 A in the same direction

**Find:** the force per metre and its nature.

**Solution:**

**Step 1 — Force per unit length.**

$$\frac FL=\frac{\mu_0I_1I_2}{2\pi d}=\frac{(4\pi\times10^{-7})(20)(30)}{2\pi(0.050)}=2.4\times10^{-3}\ \text{N/m}$$

The force is attractive. If the 30 A current is reversed it becomes repulsive.

**Check:** for 1 A each at 1 m the formula gives $2\times10^{-7}$ N/m ✓

**Answer:** $F/L = 2.4\times10^{-3}$ N/m, attractive.

---

### Example 9 — Thick wire (Ampère's law)

**Given:**
- Cylindrical wire of radius $R=1.0$ cm carrying a uniform current of 20 A

**Find:** $B$ at $r=0.50$ cm and at $r=2.0$ cm.

**Solution:**

**Step 1 — Inside ($r<R$).**

$$B=\frac{\mu_0Ir}{2\pi R^2}=\frac{(2\times10^{-7})(20)(0.0050)}{(0.010)^2}=2.0\times10^{-4}\ \text{T}$$

**Step 2 — Outside ($r>R$).**

$$B=\frac{\mu_0I}{2\pi r}=\frac{(2\times10^{-7})(20)}{0.020}=2.0\times10^{-4}\ \text{T}$$

**Check:** at $r=R$ both expressions give $4.0\times10^{-4}$ T, the peak value ✓

**Answer:** $B = 2.0\times10^{-4}$ T at both radii.

---

### Example 10 — Solenoid with an iron core

**Given:**
- $n=1000\ \text{m}^{-1}$, $I=0.50$ A
- Iron core, $\mu_r=1000$

**Find:** $H$ and $B$.

**Solution:**

**Step 1 — $H$ (unchanged by the core).**

$$H=nI=500\ \text{A/m}$$

**Step 2 — $B$ with the core.**

$$B=\mu_r\mu_0H=(1000)(4\pi\times10^{-7})(500)=0.63\ \text{T}$$

Without the core, $B=0.63$ mT.

**Step 3 — Magnetisation.**

$$M=\frac{B}{\mu_0}-H\approx5.0\times10^5\ \text{A/m}$$

**Answer:** $H = 500$ A/m, $B = 0.63$ T.

---

### Example 11 — Earth's field

**Given:**
- $B=50\ \mu$T, dip angle $60^\circ$

**Find:** the horizontal and vertical components.

**Solution:**

**Step 1 — Components.**

$$B_H=50\cos60^\circ=25\ \mu\text{T}$$

$$B_V=50\sin60^\circ=43\ \mu\text{T}$$

**Step 2 — Dip.** A compass sees only $B_H$ for its horizontal needle. A dip circle measures

$$\tan\delta=\frac{B_V}{B_H}=1.73$$

**Answer:** $B_H=25\ \mu$T, $B_V=43\ \mu$T.

---

### Example 12 — Dipole fields

**Given:**
- Bar magnet of moment $\mu=1.0\ \text{A·m}^2$
- $r = 0.50$ m

**Find:** the fields on the axis and on the equatorial line.

**Solution:**

**Step 1 — Axis.**

$$B_{axis}=\frac{\mu_0}{4\pi}\frac{2\mu}{r^3}=\frac{(10^{-7})(2.0)}{0.125}=1.6\times10^{-6}\ \text{T}$$

**Step 2 — Equatorial line** (antiparallel to $\vec\mu$).

$$B_{eq}=\frac{\mu_0}{4\pi}\frac{\mu}{r^3}=0.8\times10^{-6}\ \text{T}$$

**Check:** the ratio is 2 ✓. Compared with Earth's field of $50\ \mu$T, this magnet is a weak one.

**Answer:** $B_{axis}=1.6\ \mu$T, $B_{eq}=0.8\ \mu$T.

---

## Common Mistakes
- Forgetting that $\mu_0/2\pi=2\times10^{-7}$ but $\mu_0/4\pi=10^{-7}$: counting these factors incorrectly is the most common arithmetic error.
- Using $\mu_0nI$ near the end of a solenoid, or for a short solenoid (length not much larger than radius).
- Taking the field of a straight wire as $\mu_0I/4\pi a$ for a very long wire; the $1/4\pi$ form is only for a semi-infinite wire at its end, or per unit of $\sin\varphi$ in Eq. 28.2.
- Using the Biot–Savart direction incorrectly: $d\vec B$ is *perpendicular* to $d\vec l$ and $\hat r$.
- Counting a turn in Ampère's law with the wrong sign or forgetting that $I_{enc}$ counts all wires threading the loop.
- Using Ampère's law for a non-symmetric situation (e.g. a finite straight wire or a single loop) to find the field: it is valid but doesn't determine $B$.
- Believing that the field of an ideal toroid is uniform over its cross-section: it falls as $1/r$.
- Forgetting that the field *inside* a thick wire grows with $r$, not falls.
- Treating parallel currents as repelling because parallel charges repel.
- Describing diamagnetism as "no response": it is a weak *repulsive* response. Mixing up $\vec H$ (free currents) and $\vec B$.
- Calling the pole of a compass needle that points north the "north" pole of Earth's magnet: Earth's geographic north is near a magnetic *south* pole.

---

## Practice Sets

### Level A (Basic)
1. Find the field 3.0 cm from a long straight wire carrying 15 A.
2. At what distance from a 5.0 A long straight wire is the field $1.0\ \mu$T?
3. Find the field at the centre of a single circular loop of radius 5.0 cm carrying 2.0 A.
4. A solenoid has 1000 turns per metre and carries 2.0 A. Find the field inside.
5. A toroid has 500 turns and carries 1.5 A. Find the field at radius 8.0 cm in the core.
6. Find the force per unit length between two long parallel wires 2.0 cm apart carrying 10 A each in the same direction. Attract or repel?
7. If the currents in problem 6 are in opposite directions, what is the force per unit length and its nature?
8. State the SI definition (pre-2019) of the ampere in terms of force between wires.
9. Earth's field is 55 μT with a dip angle of $70^\circ$. Find the horizontal and vertical components.
10. A solenoid with a core of $\mu_r=500$ has $n=800\ \text{m}^{-1}$ and carries 0.20 A. Find $B$.
11. A long wire of radius 2.0 mm carries 8.0 A uniformly. Find $B$ at $r=1.0$ mm.
12. A magnetic dipole has moment $0.50\ \text{A·m}^2$. Find its axial field at 0.30 m.

### Level B (Standard)
1. Two long parallel wires 10 cm apart carry 10 A and 6.0 A in opposite directions. Find $B$ at the midpoint between them. What if the currents are in the same direction?
2. A coil of 20 turns, radius 5.0 cm, carries 0.50 A. Find $B$ on its axis at 12 cm from the centre.
3. A Helmholtz pair of $N=100$ turns per coil, $R=0.10$ m, carries 2.0 A. Find $B$ at the midpoint.
4. A wire forms two concentric semicircular arcs of radii 0.10 m and 0.20 m joined by straight radial segments, carrying 3.0 A. Find $B$ at the common centre (the currents on the two arcs flow in opposite senses).
5. An equilateral triangular loop of side 0.30 m carries 5.0 A. Find $B$ at its centre.
6. A 1.0 m wire carrying 5.0 A runs parallel to a long wire carrying 20 A, at a distance of 3.0 cm. Find the force on the 1.0 m wire.
7. A solenoid is 0.50 m long, with 400 turns, radius 2.0 cm and $I=2.0$ A. Find $B$ at the midpoint and at the centre of one end.
8. A coaxial cable has an inner conductor (radius 1 mm) carrying 10 A and an outer thin shell (radius 5 mm) returning it. Find $B$ at $r=3$ mm and at $r=8$ mm.
9. An iron toroid has $N=1000$ turns, mean radius 0.10 m, $I=0.20$ A and $B=1.2$ T. Find $H$ and $\mu_r$.
10. A paramagnetic salt has $\chi=1.9\times10^{-4}$ at 300 K. Find $\chi$ at 77 K, assuming Curie's law.
11. A uniform field $B=0.30$ T is perpendicular to the circular opening (radius 0.10 m) of a hemispherical bowl. Find the flux through the bowl's curved surface.
12. A bar magnet with $\mu=2.0\ \text{A·m}^2$: find the field on the axis and on the equatorial plane at 0.40 m.

### Level C (Challenge)
1. A flat spiral coil of $N$ turns has inner radius $a$ and outer radius $b$ and carries $I$. Show that the field at its centre is $\dfrac{\mu_0NI}{2(b-a)}\ln\dfrac ba$, and evaluate for $N=100$, $a=1.0$ cm, $b=3.0$ cm, $I=2.0$ A.
2. A hollow cylindrical conductor with inner radius $a$ and outer radius $b$ carries a uniform current $I$. Find $B(r)$ for $a<r<b$ and evaluate at $r=2.0$ cm for $a=1.0$ cm, $b=3.0$ cm, $I=30$ A.
3. A thin ring of radius $R=0.10$ m carrying total charge $Q=2.0\ \mu$C rotates at $\omega=100$ rad/s. Find $B$ at the centre.
4. Two infinite current sheets carry equal and opposite surface current densities $K=50$ A/m. Find $B$ between and outside the sheets, and the force per unit area on each.
5. Show that the wall of an ideal solenoid feels an outward pressure $B^2/2\mu_0$. Evaluate for $B=1.0$ T.
6. For two coaxial loops of radius $R$ with separation $d$, show that at the midpoint $d^2B/dx^2=0$ when $d=R$ (the Helmholtz condition).
7. In the Bohr model, an electron orbits the proton of a hydrogen atom with $r=5.29\times10^{-11}$ m and $v=2.19\times10^6$ m/s. Find the magnetic field at the nucleus due to the orbital motion.
8. An inner-radius 8.0 cm, outer-radius 12.0 cm toroid has $N=500$ turns carrying 2.0 A. Find $B$ at the inner and outer edges, and the total flux if the core has square cross-section.

---

## Chapter Summary
- Biot–Savart: $d\vec B=\dfrac{\mu_0}{4\pi}\dfrac{I\,d\vec l\times\hat r}{r^2}$, $\mu_0=4\pi\times10^{-7}$ T·m/A.
- Straight wire: $\dfrac{\mu_0I}{4\pi a}(\sin\varphi_1+\sin\varphi_2)$; infinite wire $\dfrac{\mu_0I}{2\pi a}$.
- Arc: $\dfrac{\mu_0I\phi}{4\pi R}$; ring on axis $\dfrac{\mu_0IR^2}{2(R^2+x^2)^{3/2}}$.
- Solenoid: $B=\mu_0nI$ inside, half at the ends, zero outside; toroid $\mu_0NI/2\pi r$.
- Ampère: $\oint\vec B\cdot d\vec l=\mu_0I_{enc}$; Gauss for magnetism: $\oint\vec B\cdot d\vec A=0$.
- Parallel currents: $F/L=\mu_0I_1I_2/2\pi d$, attract if parallel.
- Materials: $\vec B=\mu_0(\vec H+\vec M)$, $\mu_r=1+\chi$; dia ($\chi<0$), para ($\chi=C/T$), ferro (hysteresis, domains, Curie temperature).
- Dipole: axial $=2\times$ equatorial; Earth: $B_H=B\cos\delta$.

## Formula Sheet
| Quantity | Equation | Symbols |
|---|---|---|
| Biot–Savart | $d\vec B=\frac{\mu_0}{4\pi}\frac{I\,d\vec l\times\hat r}{r^2}$ | |
| Straight wire | $B=\frac{\mu_0I}{4\pi a}(\sin\varphi_1+\sin\varphi_2)$ | $a$ perpendicular distance |
| Infinite wire | $B=\frac{\mu_0I}{2\pi r}$ | |
| Wire interior | $B=\frac{\mu_0Ir}{2\pi R^2}$ | $r<R$ |
| Arc | $B=\frac{\mu_0I\phi}{4\pi R}$ | at the centre |
| Ring (axis) | $B=\frac{\mu_0NIR^2}{2(R^2+x^2)^{3/2}}$ | |
| Solenoid | $B=\mu_0nI$ | $n=N/L$ |
| Toroid | $B=\frac{\mu_0NI}{2\pi r}$ | |
| Sheet | $B=\frac{\mu_0K}{2}$ | $K$ A/m |
| Ampère | $\oint\vec B\cdot d\vec l=\mu_0I_{enc}$ | |
| Parallel wires | $\frac FL=\frac{\mu_0I_1I_2}{2\pi d}$ | |
| Gauss (magnetism) | $\oint\vec B\cdot d\vec A=0$ | |
| Magnetic materials | $B=\mu_0(H+M)=\mu_r\mu_0H$ | |
| Dipole fields | $\frac{\mu_0}{4\pi}\frac{2\mu}{r^3}$ (axis), $\frac{\mu_0}{4\pi}\frac{\mu}{r^3}$ (equator) | |

## Answer Key

### Level A
- **A1.** $1.0\times10^{-4}$ T
- **A2.** $1.0$ m
- **A3.** $2.5\times10^{-5}$ T
- **A4.** $2.5\times10^{-3}$ T
- **A5.** $1.9\times10^{-3}$ T
- **A6.** $1.0\times10^{-3}$ N/m, attractive
- **A7.** $1.0\times10^{-3}$ N/m, repulsive
- **A8.** One ampere produces a force of $2\times10^{-7}$ N per metre between two infinitely long parallel wires 1 m apart in vacuum
- **A9.** $B_H=18.8\ \mu$T; $B_V=51.7\ \mu$T
- **A10.** $0.10$ T
- **A11.** $4.0\times10^{-4}$ T
- **A12.** $3.7\times10^{-6}$ T

### Level B
- **B1.** Opposite currents: $64\ \mu$T; same direction: $16\ \mu$T (fields subtract)
- **B2.** $7.1\ \mu$T
- **B3.** $1.80$ mT
- **B4.** $4.7\ \mu$T
  - Formula: $\tfrac{\mu_0I}{4}(1/a-1/b)$
- **B5.** $30\ \mu$T
  - Three sides at $a=s/2\sqrt3=0.0866$ m, $\varphi=60^\circ$
- **B6.** $6.7\times10^{-4}$ N, attractive if currents are parallel
- **B7.** Midpoint: $2.00$ mT; end: $1.00$ mT
- **B8.** $r=3$ mm: $6.7\times10^{-4}$ T; $r=8$ mm: $0$
- **B9.** $H=318$ A/m; $\mu_r=3000$
- **B10.** $7.4\times10^{-4}$
- **B11.** Magnitude $9.4\times10^{-3}$ Wb
  - Opposite in sign to the flux through the opening
- **B12.** Axis: $6.25\times10^{-6}$ T; equator: $3.1\times10^{-6}$ T

### Level C
- **C1.** $\dfrac{\mu_0NI}{2(b-a)}\ln\dfrac ba=6.9\times10^{-3}$ T
  - Ring of $dN=N\,dr/(b-a)$ turns at radius $r$
  - $dB=\mu_0I\,dN/2r$; integrate from $a$ to $b$
- **C2.** $B=\dfrac{\mu_0I(r^2-a^2)}{2\pi r(b^2-a^2)}=1.1\times10^{-4}$ T
  - $I_{enc}=I\dfrac{r^2-a^2}{b^2-a^2}$
- **C3.** $B=\mu_0Q\omega/4\pi R=2.0\times10^{-10}$ T
  - $I=Q\omega/2\pi$
  - $B=\mu_0I/2R$
- **C4.** $B=\mu_0K=63\ \mu$T between; $0$ outside
  - Each sheet feels the average field $\mu_0K/2$ from the other
  - Pressure $=K\cdot\mu_0K/2=\mu_0K^2/2=1.6\times10^{-3}$ Pa (repulsive)
- **C5.** $B^2/2\mu_0=4.0\times10^5$ Pa $\approx4$ atm (at $B=1.0$ T)
  - Surface current sheet $K=nI$ lies between $B=0$ (outside) and $B=\mu_0K$ (inside)
  - It feels the average field $B/2$, so force per unit area is $K\cdot B/2=B^2/2\mu_0$
- **C6.** Second derivative is proportional to $d^2-R^2$, so it vanishes at $d=R$
  - $B(x)\propto[R^2+(x-d/2)^2]^{-3/2}+[R^2+(x+d/2)^2]^{-3/2}$
  - $\frac{d^2}{du^2}(R^2+u^2)^{-3/2}=3(4u^2-R^2)(R^2+u^2)^{-7/2}$ at $u=d/2$
- **C7.** $B=\dfrac{\mu_0}{4\pi}\dfrac{ev}{r^2}=12.5$ T
- **C8.** $B_{in}=\mu_0NI/2\pi r=2.5\times10^{-3}$ T at 8 cm; $1.67\times10^{-3}$ T at 12 cm
  - Flux $=\int B\,h\,dr=\dfrac{\mu_0NIh}{2\pi}\ln\dfrac{12}{8}$ with $h=0.04$ m
  - $\Phi=2\times10^{-7}(1000)(0.04)(0.4055)=3.2\times10^{-6}$ Wb
