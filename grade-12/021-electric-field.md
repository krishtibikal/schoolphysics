# Chapter 21 — The Electric Field
*Grade 12*

## Learning Goals
By the end of this chapter you will be able to:
- Define the electric field $\vec E=\vec F/q_0$ and explain why it is useful to think of fields rather than action at a distance.
- Find the field of point charges and of discrete charge systems by superposition, including the location of zero-field points.
- Draw and interpret electric field lines and state the rules they obey.
- Derive and use the field of an electric dipole on its axis and on its equatorial line, and the torque, energy and net force on a dipole in an external field.
- Calculate the field of continuous charge distributions by integration: finite and infinite lines, arcs, rings, discs and infinite planes.
- Analyse the motion of charged particles in uniform fields (acceleration, deflection, equilibrium), including oil-drop and cathode-ray-tube situations.
- Use symmetry to simplify field integrals, and check results against limiting cases.
- Describe the idea of a field as a physical entity that carries momentum and energy and transmits interactions at finite speed.

## Key Terms
**electric field**, **test charge**, **field lines**, **uniform field**, **superposition of fields**, **electric dipole**, **dipole moment** $\vec p$, **torque on a dipole**, **polarizability**, **linear / surface charge density**, **infinite plane**, **parallel-plate field**, **deflection**, **terminal speed**, **Millikan experiment**.

---

## 1. From Action at a Distance to the Field

Coulomb's law of [Chapter 20](020-electric-charge.md) says that two charges exert forces on each other across empty space. But how does charge $A$ "know" that charge $B$ is there? Newton himself was uneasy with such action at a distance. Michael Faraday's answer (1830s) was to say that **a charge modifies the space around it**, creating a *field*; a second charge responds to the field present at its own location, not directly to the first charge.

This changes the problem into two simpler steps:
1. **Source → field:** the charges present determine the field $\vec E(\vec r)$ at every point.
2. **Field → force:** any charge $q$ placed at a point experiences $\vec F=q\vec E$ there.

The field idea is not mere bookkeeping. If charge $B$ is suddenly moved, charge $A$ does not feel the change instantaneously; the disturbance travels outward at the speed of light. Fields carry energy and momentum — the light from a lamp is nothing but an electromagnetic field travelling through space. (This idea is developed in the electromagnetic waves chapter.)

### 1.1 Definition
Place a small **test charge** $q_0$ at a point and measure the force $\vec F$ on it. The **electric field** at that point is

$$\boxed{\vec E=\frac{\vec F}{q_0}}\qquad[\text{N/C}=\text{V/m}].$$

The test charge is taken small enough that it does not disturb the sources (formally, $E=\lim_{q_0\to0}F/q_0$). Reading the definition backward: **the force on a charge $q$ in a field $\vec E$ is**

$$\vec F=q\vec E.$$

The force is along $\vec E$ for a positive charge and opposite to $\vec E$ for a negative charge. The field is a **vector field**: it has a magnitude and direction at every point in space. The unit N/C is equivalent to V/m ([Chapter 23](023-electric-potential.md)).

*Typical field strengths.*

| Situation | $E$ (N/C) |
|---|---|
| Inside a household wire | $10^{-2}$ |
| Radio waves at a receiver | $10^{-1}$ |
| Fine-weather atmosphere at ground | $\approx 100$ |
| Under a thundercloud | $10^{4}$ |
| Dielectric breakdown of air | $3\times10^{6}$ |
| At the electron in a hydrogen atom | $5\times10^{11}$ |

---

## 2. Field of a Point Charge and Superposition

### 2.1 Point charge
Put a test charge $q_0$ at distance $r$ from a point charge $q$. Coulomb's law gives a force of magnitude $kqq_0/r^2$, so

$$\boxed{\vec E=\frac{kq}{r^2}\hat r=\frac{1}{4\pi\varepsilon_0}\frac{q}{r^2}\hat r}$$

where $\hat r$ is the unit vector pointing *away from* the source charge. The field points away from a positive charge and toward a negative one. Its magnitude falls as $1/r^2$.

### 2.2 Superposition of fields
Because the force obeys superposition, so does the field:

$$\vec E=\sum_i\vec E_i=\sum_i\frac{kq_i}{r_i^2}\hat r_i,$$

where $r_i$ is the distance from the point of interest to charge $q_i$ and $\hat r_i$ points from $q_i$ to the field point. Always:
- find the *magnitude* of each contribution, determine its direction from the sign of the charge,
- resolve into components and add.

### 2.3 Points of zero field
For two point charges $q_1$ and $q_2$ on a line:
- If they have the **same sign**, the zero lies **between** them (fields oppose there), closer to the smaller charge.
- If they have **opposite signs**, the zero lies **outside** the pair, on the side of the *smaller* magnitude charge, since the two fields oppose there and the nearer, weaker charge can match the farther, stronger one.

A single such point is found by equating magnitudes: $q_1/r_1^2=q_2/r_2^2$, with $r_1$ and $r_2$ related by the geometry.

---

## 3. Electric Field Lines

Faraday visualized fields with **lines of force**. A field line is a curve whose *tangent* at each point gives the direction of $\vec E$ there.

![Electric field lines of a point charge, a dipole, and two equal charges](assets/ch021-field-lines.svg)

**Rules for drawing field lines.**
1. Lines start on positive charges (or at infinity) and end on negative charges (or at infinity).
2. The number of lines leaving or entering a charge is proportional to the magnitude of the charge.
3. The lines are drawn so that the number per unit area perpendicular to the lines is proportional to $E$: **crowded lines mean a strong field**.
4. **Two field lines never cross**, because $\vec E$ has a single direction at each point.
5. Lines are perpendicular to the surface of a conductor in equilibrium ([Chapter 22](022-gauss-law.md)).
6. Far from a system with net charge, the lines look like those of a single point charge of that net value.

**Why the line density tells $E$.** Around a point charge, $N$ lines spread over a sphere of area $4\pi r^2$, so the density is $N/4\pi r^2\propto1/r^2$ — exactly the behaviour of $E$. This works only because of the inverse-square law; in a world where the force fell as $1/r^3$ the line picture would fail. This idea is made precise by Gauss's law.

**Reading the figure.** For the dipole, field lines leave the positive charge and curve around to enter the negative one; the field is strongest in the gap between them, where lines crowd. For two equal positive charges there is a point midway where the field is zero (lines from both sides avoid it).

**A warning.** Field lines are not the paths of charged particles. A particle released from rest on a *curved* line starts to move along it, but with inertia it leaves the line when the line bends. The force direction is tangent to the line; the velocity is not.

---

## 4. The Electric Dipole

An **electric dipole** consists of two equal and opposite charges $+q$ and $-q$ separated by a small distance $2a$. Dipoles are everywhere: a water molecule has its positive centre displaced from its negative centre, and every neutral atom in an electric field becomes a tiny induced dipole.

**Dipole moment.** The vector

$$\vec p=q\,\vec\ell,\qquad \lvert\vec p\rvert=q(2a)$$

points from the negative to the positive charge. Units: C·m. (A water molecule: $p=6.2\times10^{-30}$ C·m.)

![Dipole geometry](assets/ch021-dipole.svg)

### 4.1 Field on the axis
Let $P$ be on the axis (the line through the charges), distance $r$ from the centre, on the side of $+q$. The charges are at distances $r-a$ and $r+a$.

$$E_{\text{axis}}=\frac{kq}{(r-a)^2}-\frac{kq}{(r+a)^2}=kq\,\frac{(r+a)^2-(r-a)^2}{(r^2-a^2)^2}=\frac{4kqra}{(r^2-a^2)^2}.$$

With $p=2qa$ this is $E=\dfrac{2kpr}{(r^2-a^2)^2}$, directed along $\vec p$. For $r\gg a$, $(r^2-a^2)^2\approx r^4$:

$$\boxed{E_{\text{axis}}\approx\frac{2kp}{r^3}=\frac{1}{4\pi\varepsilon_0}\frac{2p}{r^3}}\quad\text{(along }\vec p).$$

### 4.2 Field on the equatorial (perpendicular bisector) line
At a point $Q$ on the perpendicular bisector, distance $r$ from the centre, each charge is at distance $s=\sqrt{r^2+a^2}$. The magnitudes are equal: $E_\pm=kq/s^2$. The components perpendicular to the line (parallel to the axis of the dipole) add; the components along the bisector cancel by symmetry.

Each field makes an angle with the dipole axis whose cosine is $a/s$, so

$$E_{\text{eq}}=2\frac{kq}{s^2}\frac as=\frac{kp}{(r^2+a^2)^{3/2}}\approx\boxed{\frac{kp}{r^3}}\quad\text{(opposite to }\vec p).$$

**Comparison.** On the axis the field is twice as large as at the same distance on the bisector, and the two have opposite directions relative to $\vec p$. Both fall off as $1/r^3$, *faster* than the $1/r^2$ of a single charge, because the two nearly equal and opposite fields almost cancel at large distance.

### 4.3 Dipole in a uniform external field
Place a dipole in a uniform field $\vec E$ with $\vec p$ at angle $\theta$ to $\vec E$.

![Dipole in a uniform field](assets/ch021-dipole-torque.svg)

**Net force:** $+q\vec E+(-q)\vec E=0$. A uniform field exerts no net force on a dipole.

**Torque.** The two forces form a couple. Each has magnitude $qE$ and the perpendicular distance between their lines is $2a\sin\theta$:

$$\tau=qE(2a\sin\theta)=pE\sin\theta\quad\Longrightarrow\quad\vec\tau=\vec p\times\vec E.$$

The torque acts to rotate $\vec p$ toward $\vec E$ (reducing $\theta$).

**Potential energy.** Let the potential energy be zero at $\theta=90^\circ$. The work done by the field as the dipole turns from $\theta$ to $90^\circ$ is $\int\tau\,d\theta$, so the energy at $\theta$ is the *external* work needed to turn it from $90^\circ$ to $\theta$:

$$U(\theta)=\int_{90^\circ}^{\theta}pE\sin\theta'\,d\theta'=-pE\cos\theta\quad\Longrightarrow\quad\boxed{U=-\vec p\cdot\vec E}.$$

- Stable equilibrium: $\theta=0$ ($U=-pE$, minimum).
- Unstable equilibrium: $\theta=180^\circ$ ($U=+pE$, maximum).
- Work to rotate from $0$ to $180^\circ$: $W=2pE$.

**Small oscillations.** For small $\theta$, $\tau\approx-pE\theta$ (restoring). With moment of inertia $I$ about the centre, $I\ddot\theta=-pE\theta$, simple harmonic motion with

$$\omega=\sqrt{\frac{pE}{I}},\qquad T=2\pi\sqrt{\frac{I}{pE}}.$$

**Non-uniform field.** If $\vec E$ varies, the two charges feel slightly different fields. For a dipole aligned with the field along $x$, the net force is $F_x=q[E(x+a)-E(x-a)]\approx p\,\dfrac{dE}{dx}$: *a dipole is pulled toward regions of stronger field*. This is the mechanism by which a charged comb picks up neutral paper: the induced dipole is attracted to the stronger field near the comb, whatever the comb's sign.

**Induced dipoles.** A neutral atom in a field $E$ acquires a dipole moment $p=\alpha E$ ($\alpha$ is its **polarizability**). Near a point charge $Q$ the attractive force is $F=p\,\lvert dE/dr\rvert=\alpha E\cdot 2kQ/r^3=2\alpha k^2Q^2/r^5$, falling off very quickly with distance.

---

## 5. Continuous Charge Distributions

For a charge distribution too fine to count, divide it into infinitesimal elements $dq$, each behaving like a point charge, and sum their fields:

$$\vec E=\int\frac{k\,dq}{r^2}\hat r,\qquad dq=\lambda\,d\ell\ \text{(line)},\ \ \sigma\,dA\ \text{(surface)},\ \ \rho\,dV\ \text{(volume)}.$$

**Strategy.**
1. Sketch the distribution and the field point; choose coordinates that exploit symmetry.
2. Write $dq$ and the distance $r$ from $dq$ to the field point, in terms of a single integration variable.
3. Decide which components cancel by symmetry; integrate only the surviving components.
4. Check limits (far away, it must reduce to $kQ/r^2$).

### 5.1 Ring of charge, on its axis
A ring of radius $R$ carries total charge $Q$ uniformly. Find $\vec E$ at distance $z$ along the axis.

![Ring of charge](assets/ch021-ring.svg)

An element $dq$ is at distance $s=\sqrt{R^2+z^2}$ from $P$. Its field has magnitude $dE=k\,dq/s^2$. The component along the axis is $dE\cos\alpha$ with $\cos\alpha=z/s$. The perpendicular components cancel between diametrically opposite elements. Since $s$ and $\cos\alpha$ are the same for every element,

$$E_z=\int\frac{k\,dq}{s^2}\frac zs=\frac{kz}{s^3}\int dq=\boxed{\frac{kQz}{(R^2+z^2)^{3/2}}}.$$

*Checks.* At the centre ($z=0$) the field is zero, as symmetry demands. For $z\gg R$ it tends to $kQ/z^2$. The field is **maximum** where $dE/dz=0$:
$$\frac{d}{dz}\frac{z}{(R^2+z^2)^{3/2}}=\frac{R^2-2z^2}{(R^2+z^2)^{5/2}}=0\Rightarrow z=\frac{R}{\sqrt2},\qquad E_{\max}=\frac{2}{3\sqrt3}\frac{kQ}{R^2}\approx0.385\frac{kQ}{R^2}.$$

### 5.2 Uniformly charged disc, on its axis
A disc of radius $R$ with surface density $\sigma$. Treat it as concentric rings. A ring of radius $x$ and width $dx$ has charge $dq=\sigma(2\pi x\,dx)$ and, by the ring formula, produces

$$dE=\frac{k\,\sigma2\pi x\,dx\,z}{(x^2+z^2)^{3/2}}.$$

Integrate from $x=0$ to $R$ (take $z>0$); the antiderivative of $x(x^2+z^2)^{-3/2}$ is $-(x^2+z^2)^{-1/2}$:

$$E=2\pi k\sigma z\left[-\frac{1}{\sqrt{x^2+z^2}}\right]_0^R=2\pi k\sigma\left(1-\frac{z}{\sqrt{z^2+R^2}}\right).$$

Using $2\pi k=\dfrac{1}{2\varepsilon_0}$:

$$\boxed{E=\frac{\sigma}{2\varepsilon_0}\left(1-\frac{z}{\sqrt{z^2+R^2}}\right)}$$

along the axis, away from the disc if $\sigma>0$.

*Limits.*
- $z\ll R$ (very near the disc, or $R\to\infty$): $E\to\dfrac{\sigma}{2\varepsilon_0}$ — **the field of an infinite plane sheet**, independent of the distance.
- $z\gg R$: expand $z/\sqrt{z^2+R^2}=(1+R^2/z^2)^{-1/2}\approx1-\dfrac{R^2}{2z^2}$, so $E\approx\dfrac{\sigma}{2\varepsilon_0}\dfrac{R^2}{2z^2}=\dfrac{k(\sigma\pi R^2)}{z^2}=\dfrac{kQ}{z^2}$. ✓ Point charge.

### 5.3 Infinite plane sheet
For an infinite plane with uniform surface density $\sigma$:

$$\boxed{E=\frac{\sigma}{2\varepsilon_0}}$$

directed perpendicular to the sheet, away if $\sigma>0$, *the same at all distances*. (The result is obtained as the $R\to\infty$ limit above; the same result follows from Gauss's law in [Chapter 22](022-gauss-law.md).) Real planes are only "infinite" when the distance to them is much smaller than their size and the distance to the edges.

**Two parallel plates** with equal and opposite charge densities $\pm\sigma$: between the plates the fields of the two sheets point the same way and add; outside they cancel:

$$E_{\text{between}}=\frac{\sigma}{\varepsilon_0},\qquad E_{\text{outside}}=0.$$

This is the uniform field used in capacitors, and in experiments with charged particles.

### 5.4 Straight line charge (finite rod)
A rod of uniform linear density $\lambda$ lies along the $y$-axis. Find the field at a point $P$ at perpendicular distance $a$ from the rod.

![Line charge](assets/ch021-rod.svg)

Let the element $dq=\lambda\,dy$ be at height $y$ above the foot of the perpendicular from $P$. Its distance from $P$ is $s=\sqrt{a^2+y^2}$. Introduce the angle $\theta$ between the line to the element and the perpendicular from $P$, so that $y=a\tan\theta$, $dy=a\sec^2\theta\,d\theta$, $s=a\sec\theta$. The field element has components

$$dE_\perp=\frac{k\lambda\,dy}{s^2}\cos\theta=\frac{k\lambda}{a}\cos\theta\,d\theta,\qquad dE_y=-\frac{k\lambda\,dy}{s^2}\sin\theta=-\frac{k\lambda}{a}\sin\theta\,d\theta.$$

Integrating from $\theta=-\theta_1$ (lower end) to $\theta=+\theta_2$ (upper end):

$$E_\perp=\frac{k\lambda}{a}(\sin\theta_1+\sin\theta_2),\qquad E_y=\frac{k\lambda}{a}(\cos\theta_2-\cos\theta_1).$$

$E_\perp$ is directed away from the rod (for $\lambda>0$); $E_y$ is the component along the rod (positive toward the upper end) and is directed away from the longer part of the rod.

For a point on the perpendicular bisector the angles are equal ($\theta_1=\theta_2$) and $E_y=0$. For an **infinitely long line** $\theta_1=\theta_2=90^\circ$:

$$\boxed{E=\frac{2k\lambda}{a}=\frac{\lambda}{2\pi\varepsilon_0a}}\quad\text{(perpendicular to the line)}.$$

For a **semi-infinite** rod seen from a point on the perpendicular through its end: $\theta_1=0,\ \theta_2=90^\circ$, so $E_\perp=k\lambda/a$ and $\lvert E_y\rvert=k\lambda/a$: the field makes $45^\circ$ with the rod.

### 5.5 Circular arc: field at the centre
An arc of radius $R$ subtending angle $2\phi$ symmetric about the $x$-axis, uniform $\lambda$. An element $dq=\lambda R\,d\theta$ at angle $\theta$ produces at the centre a field of magnitude $k\lambda R\,d\theta/R^2$, directed away from the element. By symmetry only the $x$-component survives:

$$E=\frac{k\lambda}{R}\int_{-\phi}^{\phi}\cos\theta\,d\theta=\frac{2k\lambda}{R}\sin\phi.$$

For a **semicircle** ($\phi=90^\circ$): $E=2k\lambda/R$. For a full ring ($\phi=\pi$): $E=0$ ✓. For a tiny arc ($\phi$ small): $E\approx2k\lambda R\phi/R^2=kq/R^2$, where $q=\lambda\,2R\phi$ ✓.

### 5.6 Non-uniform distributions
If $\lambda$ (or $\sigma$) depends on position, simply keep it inside the integral. For example, for $\lambda=\alpha x$ on a rod from $x=a$ to $x=a+L$, the field at the origin along the rod is $E=k\alpha\int_a^{a+L}\frac{x\,dx}{x^2}=k\alpha\ln\frac{a+L}{a}$ (Example 9).

---

## 6. Motion of a Charged Particle in an Electric Field

A particle of charge $q$ and mass $m$ in a field $\vec E$ has acceleration $\vec a=q\vec E/m$ (plus gravity, if relevant). For an electron in $E=10^4$ N/C, $a=eE/m=1.76\times10^{15}\ \text{m/s}^2\approx10^{14}g$, so gravity can be ignored for electrons and ions; for heavy charged grains and oil drops gravity matters.

**Uniform field: projectile-like motion.** The equations are the kinematics of [Chapter 4](../grade-11/004-kinematics-2d.md) with $g$ replaced by $qE/m$.

### 6.1 Particle accelerated from rest
Starting from rest, after time $t$: $v=at=\dfrac{qE}{m}t$, and after distance $d$: $v^2=2ad=\dfrac{2qEd}{m}$. The work done by the field is $qEd=\tfrac12mv^2$. Energy methods are developed in [Chapter 23](023-electric-potential.md).

### 6.2 Deflection between parallel plates
A charged particle enters with speed $v_0$ perpendicular to a uniform field $E$ between plates of length $L$.

![Charged particle deflection](assets/ch021-deflection.svg)

- Time between the plates: $t=L/v_0$ (horizontal velocity is constant).
- Transverse acceleration: $a=qE/m$ (along or against $\vec E$ depending on the sign of $q$).
- Transverse displacement at exit: $y=\dfrac12at^2=\dfrac{qEL^2}{2mv_0^2}$.
- Transverse velocity at exit: $v_y=at=\dfrac{qEL}{mv_0}$.
- Deflection angle: $\tan\theta=\dfrac{v_y}{v_0}=\dfrac{qEL}{mv_0^2}$.

After leaving the plates the particle moves in a straight line, which, traced backwards, appears to come from the midpoint of the plates (since $y=\tfrac12L\tan\theta$). A screen at distance $D$ beyond the plates is hit at $y_{\text{screen}}=y+D\tan\theta=\tan\theta\,(D+L/2)$. In a **cathode-ray tube**, two such pairs of plates (horizontal and vertical) steer the electron beam; the deflection is proportional to the plate field, which is why an oscilloscope displays the applied voltage.

### 6.3 General launch in a uniform field
A particle launched at angle $\alpha$ to a field-free direction $x$ with the force along $-y$: $a=qE/m$ (downward) gives a parabolic path with maximum height $H=v_0^2\sin^2\alpha/2a$ and range $R=v_0^2\sin2\alpha/a$.

### 6.4 Equilibrium and the Millikan experiment
A tiny oil droplet of mass $m$ and charge $-ne$ is balanced between horizontal plates when the electric force equals the weight:

$$neE=mg\ \Rightarrow\ ne=\frac{mg}{E}.$$

Millikan measured $m$ (from the drop's terminal speed in air) and the balancing field, and found that the charge was always a whole multiple of $1.6\times10^{-19}$ C — the first direct evidence that charge is quantized.

Another standard equilibrium: a small ball of charge $q$ hanging on a thread in a horizontal field $E$ settles at angle $\theta$ with $\tan\theta=qE/mg$.

### 6.5 Ink-jet printing and electrostatic precipitators
An ink-jet printer charges tiny ink drops and steers them with the deflecting plates above, so the drop lands in the position determined by its charge. A precipitator charges smoke particles, which are pulled by an electric field onto collecting plates. Both are applications of $\vec F=q\vec E$.

---

## 7. The Field as a Physical Entity

Fields store energy. In [Chapter 24](024-capacitors.md) we find that a region with field $E$ contains energy per unit volume $u=\tfrac12\varepsilon_0E^2$. When charges move, the change of field spreads at speed $c=3.00\times10^8$ m/s. And, as shown in later chapters, a changing electric field creates a magnetic field and vice versa — an electromagnetic wave is a self-sustaining pattern of such fields that can exist far from any charge. The field is therefore not just a trick for calculating forces: it is as real as the charges that produce it.

---

## Worked Examples

### Example 1 — Field of a point charge

**Given:**
- $q=+5.0$ nC
- $r=0.30$ m

**Find:**
- the field $E$ at $r$
- the force on an electron placed there

**Solution:**

**Step 1 — Field of a point charge.**

$$E=\frac{kq}{r^2}=\frac{(8.99\times10^9\ \text{N·m²/C²})(5.0\times10^{-9}\ \text{C})}{(0.30\ \text{m})^2}=499\ \text{N/C}$$

The field points away from $q$.

**Step 2 — Force on the electron.** For a negative charge the force is opposite to $\vec E$, i.e. toward $q$.

$$F=eE=(1.602\times10^{-19}\ \text{C})(499\ \text{N/C})=8.0\times10^{-17}\ \text{N}$$

**Check:** $E$ falls to 125 N/C at $0.60$ m (inverse square). The force on an electron is tiny in newtons but gives $a=8.8\times10^{13}\ \text{m/s}^2$. ✓

**Answer:** $E=499$ N/C away from $q$; $F=8.0\times10^{-17}$ N toward $q$.

### Example 2 — Point of zero field

**Given:**
- $+4.0\ \mu\text{C}$ and $-1.0\ \mu\text{C}$
- Separation $0.60$ m

**Find:** the point on the line joining them where $E=0$.

**Solution:**

**Step 1 — Locate the region.** The zero must be outside the pair, on the side of the smaller charge ($-1.0\ \mu\text{C}$). Let it be a distance $x$ beyond the $-1.0\ \mu\text{C}$ charge.

**Step 2 — Equate the field magnitudes.**

$$\frac{k(4.0\ \mu\text{C})}{(x+0.60)^2}=\frac{k(1.0\ \mu\text{C})}{x^2}$$

$$\frac{x+0.60}{x}=2$$

$$x=0.60\ \text{m}$$

So the zero is $0.60$ m beyond the negative charge ($1.20$ m from the positive one).

**Check:** at this point the two fields are equal and opposite.

$$E_+=\frac{k(4.0\ \mu\text{C})}{(1.20\ \text{m})^2}=k(2.78\ \mu\text{C/m}^2)$$

$$E_-=\frac{k(1.0\ \mu\text{C})}{(0.60\ \text{m})^2}=k(2.78\ \mu\text{C/m}^2)\ \checkmark$$

**Answer:** $E=0$ at $0.60$ m beyond the $-1.0\ \mu\text{C}$ charge.

### Example 3 — An electron in a uniform field

**Given:**
- $E=2.0\times10^3$ N/C
- Electron released from rest
- $t=5.0$ ns

**Find:**
- the acceleration
- the speed after $5.0$ ns
- the comparison with $g$

**Solution:**

**Step 1 — Acceleration.**

$$a=\frac{eE}{m_e}=\frac{(1.602\times10^{-19})(2.0\times10^3)}{9.109\times10^{-31}}\ \text{m/s}^2=3.5\times10^{14}\ \text{m/s}^2$$

**Step 2 — Speed.**

$$v=at=(3.5\times10^{14})(5.0\times10^{-9})\ \text{m/s}=1.8\times10^6\ \text{m/s}$$

**Step 3 — Compare with gravity.** The electron's weight is utterly negligible.

$$\frac{a}{g}=3.6\times10^{13}$$

**Check:** $1.8\times10^6$ m/s is $0.6\%$ of $c$, so the non-relativistic treatment is fine. ✓

**Answer:** $a=3.5\times10^{14}$ m/s², $v=1.8\times10^6$ m/s, $a/g=3.6\times10^{13}$.

### Example 4 — Dipole fields

**Given:**
- Charges $\pm2.0$ nC
- Separation $2a=4.0$ mm
- $r=0.30$ m

**Find:**
- the dipole moment $p$
- $E$ on the axis at $r$
- $E$ on the equatorial line at $r$

**Solution:**

**Step 1 — Dipole moment.**

$$p=q(2a)=(2.0\times10^{-9})(4.0\times10^{-3})=8.0\times10^{-12}\ \text{C·m}$$

**Step 2 — Field on the axis.**

$$E=\frac{2kp}{r^3}=\frac{2(8.99\times10^9)(8.0\times10^{-12})}{(0.30)^3}=\frac{0.1438}{0.027}=5.3\ \text{N/C}$$

The direction is along $\vec p$.

**Step 3 — Field on the equatorial line.**

$$E=\frac{kp}{r^3}=2.7\ \text{N/C}$$

The direction is antiparallel to $\vec p$.

**Check:** the axis value is twice the equatorial value. ✓ The exact axial field is

$$kq\left[\frac1{(r-a)^2}-\frac1{(r+a)^2}\right]=5.328\ \text{N/C}$$

The dipole formula gives $5.327$ N/C, accurate to $0.01\%$ because $a/r=0.0067$.

**Answer:** $p=8.0\times10^{-12}$ C·m; $E_{\text{axis}}=5.3$ N/C along $\vec p$; $E_{\text{eq}}=2.7$ N/C opposite to $\vec p$.

### Example 5 — Torque and energy of a dipole

**Given:**
- Water molecule: $p=6.2\times10^{-30}$ C·m
- Field $E=1.0\times10^5$ N/C

**Find:**
- the maximum torque
- the range of potential energy
- the work to rotate it by $180^\circ$ from alignment

**Solution:**

**Step 1 — Maximum torque.** It occurs at $\theta=90^\circ$.

$$\tau_{\max}=pE=(6.2\times10^{-30})(1.0\times10^{5})=6.2\times10^{-25}\ \text{N·m}$$

**Step 2 — Potential energy range.** $U=-pE\cos\theta$, so

$$U_{\min}=-pE=-6.2\times10^{-25}\ \text{J}\quad(\theta=0)$$

$$U_{\max}=+pE=+6.2\times10^{-25}\ \text{J}\quad(\theta=180^\circ)$$

**Step 3 — Work to flip from alignment.**

$$W=2pE=1.2\times10^{-24}\ \text{J}$$

**Check:** room-temperature thermal energy is $kT=4\times10^{-21}$ J, about 3000 times more than $pE$. This explains why even strong fields only partially align water molecules at ordinary temperatures. ✓

**Answer:** $\tau_{\max}=6.2\times10^{-25}$ N·m; $U$ from $-6.2\times10^{-25}$ J to $+6.2\times10^{-25}$ J; $W=1.2\times10^{-24}$ J.

### Example 6 — Oscillating dipole

**Given:**
- Charges $\pm5.0$ nC on the ends of a light rod of length $4.0$ cm
- Mass $2.0$ g at each end
- $E=5.0\times10^3$ N/C

**Find:** the period of small oscillations about equilibrium.

**Solution:**

**Step 1 — Dipole moment and energy scale.**

$$p=(5.0\times10^{-9})(0.040)=2.0\times10^{-10}\ \text{C·m}$$

$$pE=1.0\times10^{-6}\ \text{J}$$

**Step 2 — Moment of inertia about the centre.**

$$I=2m\left(\frac\ell2\right)^2=2(2.0\times10^{-3})(0.020)^2=1.6\times10^{-6}\ \text{kg·m}^2$$

**Step 3 — Angular frequency and period.** For small angles $\tau\approx-pE\theta$, which is simple harmonic.

$$\omega=\sqrt{\frac{pE}{I}}=\sqrt{\frac{1.0\times10^{-6}}{1.6\times10^{-6}}}\ \text{rad/s}=0.79\ \text{rad/s}$$

$$T=\frac{2\pi}{\omega}=7.9\ \text{s}$$

**Answer:** $T=7.9$ s.

### Example 7 — Ring of charge

**Given:**
- $Q=8.0\ \mu\text{C}$, $R=0.12$ m
- $z=0.16$ m on the axis

**Find:** $E$.

**Solution:**

**Step 1 — Geometry.**

$$R^2+z^2=0.0144+0.0256=0.0400\ \text{m}^2$$

$$(R^2+z^2)^{3/2}=0.0080\ \text{m}^3$$

**Step 2 — Axial field of a ring.**

$$E=\frac{kQz}{(R^2+z^2)^{3/2}}=\frac{(8.99\times10^9)(8.0\times10^{-6})(0.16)}{0.0080}\ \text{N/C}=1.4\times10^6\ \text{N/C}$$

**Check:** the point-charge value would be $kQ/z^2=2.8\times10^6$ N/C. The ring's is half as big, which is reasonable: the ring's charge is spread to distances up to $0.2$ m and the field components partly cancel. ✓

**Answer:** $E=1.4\times10^6$ N/C along the axis, away from the ring.

### Example 8 — Disc and the infinite-plane approximation

**Given:**
- Disc radius $R=0.10$ m
- $\sigma=2.0\ \mu\text{C/m}^2$
- Axis point $z=0.050$ m

**Find:** $E$, and the comparison with the infinite plane.

**Solution:**

**Step 1 — Infinite-plane field.**

$$\frac{\sigma}{2\varepsilon_0}=\frac{2.0\times10^{-6}}{2(8.85\times10^{-12})}=1.13\times10^5\ \text{N/C}$$

**Step 2 — Geometric factor for the disc.**

$$1-\frac{z}{\sqrt{z^2+R^2}}=1-\frac{0.050}{\sqrt{0.0125}}=0.553$$

**Step 3 — Disc field.**

$$E=\frac{\sigma}{2\varepsilon_0}\left(1-\frac{z}{\sqrt{z^2+R^2}}\right)=(1.13\times10^5)(0.553)=6.2\times10^4\ \text{N/C}$$

**Comparison:** the infinite-plane value ($1.13\times10^5$ N/C) overestimates by $80\%$ here because $z=R/2$ is not small compared with $R$. At $z=0.01$ m the disc gives $0.90\times1.13\times10^5$ N/C, within $10\%$ of the plane.

**Answer:** $E=6.2\times10^4$ N/C.

### Example 9 — Calculus: non-uniform rod

**Given:**
- Rod along the $x$-axis from $x=0.10$ m to $x=0.50$ m
- $\lambda=\alpha x$, with $\alpha=3.0\ \mu\text{C/m}^2$

**Find:** the field at the origin.

**Solution:**

**Step 1 — Field of one element.** An element $dx$ carries $dq=\alpha x\,dx$. It produces a field at the origin pointing in $-x$ (away from the positive charge).

$$dE=\frac{k\alpha x\,dx}{x^2}=\frac{k\alpha\,dx}{x}$$

**Step 2 — Integrate.**

$$E=k\alpha\int_{0.10}^{0.50}\frac{dx}{x}=k\alpha\ln5$$

$$E=(8.99\times10^9)(3.0\times10^{-6})(1.609)\ \text{N/C}=4.3\times10^4\ \text{N/C}$$

**Check:** $\alpha$ in C/m² times $k$ in N·m²/C² (and a dimensionless logarithm) gives N/C. ✓ The total charge is

$$\frac{\alpha(0.50^2-0.10^2)}{2}=0.36\ \mu\text{C}$$

so the field is plausible.

**Answer:** $E=4.3\times10^4$ N/C, pointing in $-x$.

### Example 10 — Deflection of an electron beam

**Given:**
- $v_0=2.0\times10^7$ m/s, perpendicular to the field
- $E=1.0\times10^4$ N/C over a length $L=4.0$ cm

**Find:** the deflection $y$ and the angle $\theta$ at exit.

**Solution:**

**Step 1 — Time in the field.**

$$t=\frac{L}{v_0}=\frac{0.040}{2.0\times10^7}=2.0\times10^{-9}\ \text{s}$$

**Step 2 — Acceleration.**

$$a=\frac{eE}{m}=1.76\times10^{15}\ \text{m/s}^2$$

**Step 3 — Deflection.**

$$y=\tfrac12at^2=\tfrac12(1.76\times10^{15})(2.0\times10^{-9})^2=3.5\times10^{-3}\ \text{m}$$

**Step 4 — Exit angle.**

$$v_y=at=3.5\times10^6\ \text{m/s}$$

$$\tan\theta=\frac{v_y}{v_0}=0.176\ \Rightarrow\ \theta=10^\circ$$

**Check:** $y=\tfrac12L\tan\theta=0.02(0.176)=3.5$ mm. ✓

**Answer:** $y=3.5$ mm, $\theta=10^\circ$.

### Example 11 — Oil-drop balance

**Given:**
- Oil drop of radius $1.0\ \mu\text{m}$, density $900\ \text{kg/m}^3$
- Two excess electrons
- Held motionless

**Find:** the field required.

**Solution:**

**Step 1 — Mass of the drop.**

$$m=\tfrac43\pi r^3\rho=\tfrac43\pi(1.0\times10^{-6})^3(900)=3.77\times10^{-15}\ \text{kg}$$

**Step 2 — Balance weight and electric force.** Here $q=-2e$ and $2eE=mg$.

$$E=\frac{mg}{2e}=\frac{(3.77\times10^{-15})(9.8)}{2(1.602\times10^{-19})}=1.2\times10^5\ \text{N/C}$$

The field is directed downward, so the force on the negative drop is upward.

**Answer:** $E=1.2\times10^5$ N/C, downward.

### Example 12 — Semicircular arc

**Given:**
- $q=3.0\ \mu\text{C}$ spread uniformly on a semicircular wire
- $R=0.50$ m

**Find:** $E$ at the centre.

**Solution:**

**Step 1 — Linear density and field.** With $\lambda=q/\pi R$, the field at the centre of a semicircle is $2k\lambda/R$.

$$E=\frac{2k\lambda}{R}=\frac{2kq}{\pi R^2}$$

**Step 2 — Substitute.**

$$E=\frac{2(8.99\times10^9)(3.0\times10^{-6})}{\pi(0.50)^2}=6.9\times10^4\ \text{N/C}$$

The field points away from the midpoint of the arc (for $q>0$).

**Check:** a point charge $3\ \mu\text{C}$ at $0.5$ m would give $1.08\times10^5$ N/C. The arc gives $2/\pi=64\%$ of that, since the charge is spread around and components partly cancel. ✓

**Answer:** $E=6.9\times10^4$ N/C, away from the arc's midpoint.

---

## Common Mistakes
- **Adding magnitudes instead of vectors** when finding the field of several charges.
- **Using the wrong direction** for the field of a negative charge (it points *toward* the charge).
- **Confusing the field with the force:** the field exists whether or not a test charge is there; the force on a *negative* charge is opposite to $\vec E$.
- **Treating field lines as particle trajectories.** Velocity need not follow the line; only acceleration is tangent to it.
- **Drawing crossing field lines** or lines that start/stop in empty space.
- **Forgetting to cancel perpendicular components** by symmetry in ring and arc problems, or including them incorrectly.
- **Using the infinite-plane value $\sigma/2\varepsilon_0$ when the point is not close to the plane** relative to its size.
- **Using the dipole formulas ($2kp/r^3$, $kp/r^3$) at distances comparable to the dipole size** — they hold only for $r\gg a$.
- **Mixing up the axial and equatorial dipole fields**, or forgetting the direction: axis is along $\vec p$, equatorial is opposite $\vec p$.
- **Saying a uniform field exerts a force on a dipole.** It exerts a torque, but no net force.
- **Ignoring gravity** for heavy charged particles (oil drops, pith balls), or including it for electrons.

---

## Practice Sets

### Level A — Basic
1. Find the electric field at $0.50$ m from a point charge of $+2.0\ \mu\text{C}$.
2. An electron is in a field of $500$ N/C. Find the force and the acceleration.
3. A $3.0\ \mu\text{C}$ charge is in a uniform field of $4000$ N/C. What is the force on it?
4. A point charge $q=1.0$ nC. Find the field at $1.0$ m and at $3.0$ m.
5. Charges $+1.0\ \mu\text{C}$ and $+9.0\ \mu\text{C}$ are $0.80$ m apart. Where on the line between them is the field zero?
6. Sketch field lines for (a) a negative point charge; (b) two equal and opposite charges; (c) two equal negative charges. State where the field is strongest/zero.
7. Two charges $\pm3.0$ nC are $2.0$ cm apart. What is the dipole moment, and which way does it point?
8. A dipole with $p=6.0\times10^{-11}$ C·m is perpendicular to a field of $2.0\times10^4$ N/C. Find the torque.
9. A proton is in a field of $1.0\times10^4$ N/C. Find its acceleration and the time to reach $1.0\times10^5$ m/s from rest.
10. Explain why the field at the centre of a uniformly charged ring is zero though the ring is charged.
11. An electron is released from rest in $E=3.0\times10^3$ N/C. What speed does it reach after $2.0$ ns?
12. Find the field at the midpoint between charges $+4.0\ \mu\text{C}$ and $-4.0\ \mu\text{C}$ placed $0.20$ m apart.

### Level B — Standard
1. Three equal charges $+3.0\ \mu\text{C}$ occupy three corners of a square of side $0.20$ m. Find the field at the fourth corner.
2. Charges $\pm1.0$ nC are $2.0$ cm apart. Find the field on the axis at $0.50$ m from the centre exactly, and compare with $2kp/r^3$.
3. A dipole of moment $8.0\times10^{-12}$ C·m: find the field on the equatorial line at $0.30$ m, and its direction relative to $\vec p$.
4. A ring of radius $5.0$ cm carries $4.0\ \mu\text{C}$. Where on the axis is the field greatest, and what is its maximum value?
5. A disc of radius $0.10$ m has surface charge $5.0\ \mu\text{C/m}^2$. Find the field on the axis at $0.10$ m and compare with the infinite plane value.
6. Find the field at $0.10$ m from a long straight wire with linear charge density $2.0$ nC/m.
7. An electron enters with $3.0\times10^7$ m/s perpendicular to a field of $5.0\times10^3$ N/C over $5.0$ cm. Find its deflection on leaving the field.
8. A dipole with $p=2.0\times10^{-9}$ C·m and $I=5.0\times10^{-6}$ kg·m² is in a field of $1.0\times10^4$ N/C. Find its small-oscillation period.
9. An oil drop of mass $1.0\times10^{-14}$ kg with three excess electrons is held at rest. Find the field.
10. A ball of mass $2.0$ g and charge $+5.0\ \mu\text{C}$ hangs from a thread in a horizontal field; the thread makes $20^\circ$ with the vertical. Find $E$.
11. A semi-infinite rod ($\lambda=4.0$ nC/m) ends at the foot of the perpendicular to a point $0.20$ m away. Find the magnitude and direction of $\vec E$ there.
12. $5.0\ \mu\text{C}$ is spread uniformly over a semicircular wire of radius $0.30$ m. Find $E$ at the centre.

### Level C — Challenge
1. Show that the exact axial dipole field is $E=\dfrac{2kpr}{(r^2-a^2)^2}$, and find by what percentage the formula $2kp/r^3$ is in error at $r=5a$.
2. A thin hemispherical shell of radius $R$ carries uniform surface charge $\sigma$. Find $\vec E$ at the centre of curvature (use rings).
3. An infinite plane with uniform charge $\sigma$ has a circular hole of radius $R$. (a) Show that the field on the axis of the hole is $E=\dfrac{\sigma z}{2\varepsilon_0\sqrt{z^2+R^2}}$. (b) A particle of mass $m$ and charge $-q$ is released near the centre of the hole on the axis, at small $z$. Find the period of its oscillations.
4. A rod of length $L$ and uniform linear density $\lambda$ lies along the $y$-axis from $y=0$ to $y=L$. Find both components of $\vec E$ at the point $(a,0)$ (the point on the perpendicular through the rod's end), and the angle that $\vec E$ makes with the perpendicular to the rod.
5. A particle of charge $q$ and mass $m$ is launched with speed $v_0$ at angle $\alpha$ above the $x$-axis into a region of uniform field $E$ directed along $-y$ (ignore gravity). Find the maximum height and the range.
6. A neutral atom of polarizability $\alpha$ (induced moment $p=\alpha E$) is at distance $r$ from a point charge $Q$. Find the force on it and show that it is attractive and independent of the sign of $Q$.
7. A uniformly charged sphere of charge density $\rho$ has a spherical cavity (empty) in it. Using the result that inside a uniformly charged sphere $\vec E=\rho\vec r/3\varepsilon_0$ (where $\vec r$ is measured from the centre) and superposition, show that the field in the cavity is uniform and find it.
8. A ring of radius $R$ has the linear charge density $\lambda=\lambda_0\cos\varphi$ ($\varphi$ measured from the $x$-axis). Find $\vec E$ at the centre.

---

## Chapter Summary
- The **electric field** $\vec E=\vec F/q_0$ is the force per unit test charge; $\vec F=q\vec E$.
- A point charge has $E=kq/r^2$, radial; fields superpose as vectors.
- **Field lines** begin on positive and end on negative charge, never cross, and their density represents $E$.
- A **dipole** has moment $\vec p=q\vec\ell$; far away, $E_{\text{axis}}=2kp/r^3$ and $E_{\text{eq}}=kp/r^3$ (opposite to $\vec p$).
- In a uniform field a dipole feels torque $\vec\tau=\vec p\times\vec E$ and has energy $U=-\vec p\cdot\vec E$, no net force; in a non-uniform field it is pulled toward larger $E$.
- Continuous distributions: ring $kQz/(R^2+z^2)^{3/2}$; disc $\tfrac{\sigma}{2\varepsilon_0}(1-z/\sqrt{z^2+R^2})$; infinite plane $\sigma/2\varepsilon_0$; infinite line $2k\lambda/a$; arc $2k\lambda\sin\phi/R$.
- Charged particles in a uniform field move with constant acceleration $qE/m$ (parabolic paths); equilibrium requires $qE=mg$ (oil drop).

## Formula Sheet
| Quantity | Formula |
|---|---|
| Field definition | $\vec E=\vec F/q_0$, $\vec F=q\vec E$ |
| Point charge | $E=\dfrac{kq}{r^2}$ |
| Superposition | $\vec E=\sum\vec E_i$ or $\int\dfrac{k\,dq}{r^2}\hat r$ |
| Dipole moment | $p=q(2a)$, $\vec p$ from $-$ to $+$ |
| Dipole, axis | $E=\dfrac{2kpr}{(r^2-a^2)^2}\approx\dfrac{2kp}{r^3}$ |
| Dipole, equator | $E=\dfrac{kp}{(r^2+a^2)^{3/2}}\approx\dfrac{kp}{r^3}$ |
| Torque on dipole | $\vec\tau=\vec p\times\vec E$, $\tau=pE\sin\theta$ |
| Energy of dipole | $U=-\vec p\cdot\vec E$ |
| Dipole oscillations | $T=2\pi\sqrt{I/pE}$ |
| Force, non-uniform field | $F_x\approx p\,dE/dx$ (aligned) |
| Ring axis | $E=\dfrac{kQz}{(R^2+z^2)^{3/2}}$ |
| Disc axis | $E=\dfrac{\sigma}{2\varepsilon_0}\left(1-\dfrac{z}{\sqrt{z^2+R^2}}\right)$ |
| Infinite plane | $E=\dfrac{\sigma}{2\varepsilon_0}$ |
| Two plates | $E=\dfrac\sigma{\varepsilon_0}$ between, $0$ outside |
| Infinite line | $E=\dfrac{2k\lambda}{a}$ |
| Finite rod | $E_\perp=\dfrac{k\lambda}{a}(\sin\theta_1+\sin\theta_2)$ |
| Arc at centre | $E=\dfrac{2k\lambda}{R}\sin\phi$ |
| Deflection | $y=\dfrac{qEL^2}{2mv_0^2}$, $\tan\theta=\dfrac{qEL}{mv_0^2}$ |
| Oil drop | $neE=mg$ |

## Answer Key

### Level A

- **A1.** $7.2\times10^4$ N/C, directed away from the charge
- **A2.** $F=8.0\times10^{-17}$ N (opposite to $\vec E$); $a=8.8\times10^{13}$ m/s²
- **A3.** $1.2\times10^{-2}$ N
- **A4.** $9.0$ N/C at $1.0$ m; $1.0$ N/C at $3.0$ m
- **A5.** $0.20$ m from the $+1.0\ \mu\text{C}$ charge
- **A6.**
  - (a) lines radially inward
  - (b) lines run from $+$ to $-$, strongest between the charges, never zero on the axis between
  - (c) lines leave to infinity, field zero at the midpoint
- **A7.** $p=6.0\times10^{-11}$ C·m, from the negative to the positive charge
- **A8.** $\tau=pE=1.2\times10^{-6}$ N·m
- **A9.** $a=9.6\times10^{11}$ m/s²; $t=1.0\times10^{-7}$ s
- **A10.** Contributions from opposite elements cancel by symmetry.
- **A11.** $1.1\times10^6$ m/s
- **A12.** $7.2\times10^6$ N/C, directed toward the negative charge

### Level B

- **B1.** $E=\dfrac{kq}{a^2}\left(\sqrt2+\tfrac12\right)=1.29\times10^6$ N/C, along the diagonal away from the opposite corner
- **B2.** Exact $2.879$ N/C; $2kp/r^3=2.877$ N/C (ratio $1.0008$)
- **B3.** $2.7$ N/C, antiparallel to $\vec p$
- **B4.** $z=R/\sqrt2=3.5$ cm; $E_{\max}=5.5\times10^6$ N/C
- **B5.** $8.3\times10^4$ N/C; infinite plane: $2.8\times10^5$ N/C
- **B6.** $3.6\times10^2$ N/C ($360$ N/C), perpendicular to the wire
- **B7.** $1.2$ mm (toward the positive plate)
- **B8.** $\omega=2.0$ rad/s, $T=3.1$ s
- **B9.** $2.0\times10^5$ N/C; field directed downward, so the force on the negative drop is upward
- **B10.** $1.4\times10^3$ N/C
- **B11.** $E_\perp=\lvert E_y\rvert=k\lambda/a=180$ N/C
  - Magnitude $254$ N/C at $45^\circ$ to the rod, pointing away from the rod
- **B12.** $3.2\times10^5$ N/C

### Level C

- **C1.** $E_{\text{exact}}/E_{\text{approx}}=(1-a^2/r^2)^{-2}=1.085$ at $r=5a$
  - Algebra in Section 4.1
  - The formula underestimates by $\approx8\%$ (about $7.8\%$ of the exact value)
- **C2.** $E=\dfrac{\sigma}{4\varepsilon_0}$, directed along the axis away from the shell, toward the open side.
  - A ring at polar angle $\theta$ gives $dE=2\pi k\sigma\sin\theta\cos\theta\,d\theta$
  - Integrate from $0$ to $\pi/2$
- **C3.** (b) $T=2\pi\sqrt{\dfrac{2\varepsilon_0mR}{q\sigma}}$
  - (a) Plane minus disc: $\dfrac{\sigma}{2\varepsilon_0}-\dfrac\sigma{2\varepsilon_0}\left(1-\dfrac{z}{\sqrt{z^2+R^2}}\right)=\dfrac{\sigma z}{2\varepsilon_0\sqrt{z^2+R^2}}$
  - (b) For small $z$, $E\approx\dfrac{\sigma z}{2\varepsilon_0R}$
  - The force on $-q$ is restoring, giving the period above
- **C4.** $E_x=\dfrac{k\lambda L}{a\sqrt{a^2+L^2}}$ (perpendicular), $E_y=-\dfrac{k\lambda}{a}\left(1-\dfrac{a}{\sqrt{a^2+L^2}}\right)$ (parallel, away from the rod)
  - The angle from the perpendicular is $\tfrac12\arctan(L/a)$
  - It tends to $45^\circ$ as $L\to\infty$
- **C5.** $H=\dfrac{mv_0^2\sin^2\alpha}{2qE}$, $R=\dfrac{mv_0^2\sin2\alpha}{qE}$
- **C6.** $F=p\,\lvert dE/dr\rvert=\dfrac{2\alpha k^2Q^2}{r^5}$ toward $Q$
  - It depends on $Q^2$, so it is attractive for either sign
- **C7.** $\vec E_{\text{cavity}}=\dfrac{\rho\vec r_1}{3\varepsilon_0}-\dfrac{\rho\vec r_2}{3\varepsilon_0}=\dfrac{\rho\,\vec d}{3\varepsilon_0}$, uniform
  - $\vec d$ points from the centre of the sphere to the centre of the cavity ($\vec r_1-\vec r_2=\vec d$)
- **C8.** $E=\dfrac{\pi k\lambda_0}{R}=\dfrac{\lambda_0}{4\varepsilon_0R}$ in the $-x$ direction (for $\lambda_0>0$)
  - Only the $x$-component survives
  - $\int_0^{2\pi}\cos^2\varphi\,d\varphi=\pi$
