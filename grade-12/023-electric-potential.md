# Chapter 23 — Electric Potential and Potential Energy
*Grade 12*

## Learning Goals
By the end of this chapter you will be able to:
- Show that the electrostatic force is conservative and define electric potential energy $U$ and electric potential $V$.
- Compute potential differences from a known field using $\Delta V=-\int\vec E\cdot d\vec l$, and recover the field from the potential using $\vec E=-\nabla V$.
- Find the potential of point charges, dipoles, rings, discs, rods, spherical shells and uniformly charged balls, by superposition and by integration.
- Sketch and interpret equipotential surfaces and their relation to field lines.
- Calculate the electric potential energy of a system of point charges and the work needed to assemble it, including the self-energy of a sphere.
- Use energy conservation to solve motion of charged particles, including closest-approach and acceleration problems.
- Use the electron-volt as a unit of energy.
- Explain why a conductor is an equipotential, how charge shares between connected conductors, and how $\sigma$ depends on curvature.

## Key Terms
**electric potential energy**, **electric potential**, **potential difference (voltage)**, **volt**, **conservative field**, **equipotential surface**, **potential gradient**, **superposition of potentials**, **electron-volt**, **reference point (zero of potential)**, **dipole potential**, **self-energy**, **grounding**.

---

## 1. From Force to Potential Energy

### 1.1 The electrostatic force is conservative
Recall from [Chapter 8](../grade-11/008-work-energy.md) that a force is conservative if the work it does between two points does not depend on the path. Consider first a uniform field $\vec E$ and a charge $q$ moved from $A$ to $B$ along any path. The force is $q\vec E$ and the work done by the field is

$$W_{A\to B}=\int_A^Bq\vec E\cdot d\vec l=q\vec E\cdot(\vec r_B-\vec r_A),$$

because $\vec E$ is constant. Only the displacement matters, not the path.

![Path independence](assets/ch023-path-independence.svg)

For a **point charge** $Q$ at the origin, the field is radial, $\vec E=\dfrac{kQ}{r^2}\hat r$. Along any small step $d\vec l$, only the radial part of the displacement, $dr$, contributes: $\vec E\cdot d\vec l=\dfrac{kQ}{r^2}dr$. Hence

$$W_{A\to B}=q\int_{r_A}^{r_B}\frac{kQ}{r^2}\,dr=kQq\left(\frac1{r_A}-\frac1{r_B}\right),$$

which depends only on the end points. Every electrostatic field can be built by superposing point-charge fields, so **any static electric field is conservative**:

$$\oint\vec E\cdot d\vec l=0\quad\text{around every closed loop.}$$

(This fails for induced electric fields from changing magnetic fields, which come later in the course.)

### 1.2 Potential energy
Because the work is path independent, we define the **electric potential energy** $U$ so that the work done by the electric field is minus its change:

$$W_{A\to B}^{\text{by field}}=-\Delta U=U_A-U_B.$$

Only differences in $U$ have meaning; to assign a number to $U$ we choose a reference configuration. For point charges the natural choice is $U=0$ at infinite separation.

**Point charges.** Using the work above with $r_A\to\infty$ and $r_B=r$, the potential energy of charges $q_1$ and $q_2$ a distance $r$ apart is

$$\boxed{U=\frac{kq_1q_2}{r}}$$

- Like charges ($q_1q_2>0$): $U>0$ and decreases as they separate (they repel).
- Opposite charges: $U<0$ — a bound system; you must supply energy to pull them apart.

Compare with gravity: $U_g=-GMm/r$. The sign is reversed because gravity is always attractive.

### 1.3 Energy conservation
For a charge moving in electrostatic fields with no other forces,

$$K+U=\text{const},\qquad \tfrac12mv_A^2+U_A=\tfrac12mv_B^2+U_B.$$

If an external agent moves the charge slowly (no change in $K$), the work done by the agent is $W_{\text{ext}}=+\Delta U$.

---

## 2. Electric Potential

### 2.1 Definition
The potential energy depends on the test charge $q$. Dividing it out gives a property of the field itself, the **electric potential**:

$$V=\frac{U}{q},\qquad \Delta V=V_B-V_A=\frac{\Delta U}{q}=-\int_A^B\vec E\cdot d\vec l.$$

The SI unit is the **volt**: $1\ \text{V}=1\ \text{J/C}$. The potential difference $\Delta V$ is also called **voltage**. Equivalent field unit: $1\ \text{N/C}=1\ \text{V/m}$.

**Physical meaning.** $V_B-V_A$ is the work *per unit charge* that an external agent must do to carry a charge slowly from $A$ to $B$. Equivalently, a positive charge released in a field moves toward **lower** potential; the field does positive work on it as it goes "downhill".

**Potential is a scalar.** Unlike $\vec E$, potentials add as ordinary numbers — a big simplification for problems with several charges.

### 2.2 Uniform field
For $\vec E$ uniform and a displacement $d$ **along** the field direction (from $A$ to $B$): $\Delta V=-Ed$. So $V$ falls by $Ed$ as we move a distance $d$ along $\vec E$:

$$V_A-V_B=Ed\ \ (\text{B is downstream}).$$

Between parallel plates separated by $d$ with potential difference $V$, $E=V/d$.

### 2.3 A point charge
Taking $V(\infty)=0$:

$$\boxed{V=\frac{kq}{r}}$$

positive near $+q$, negative near $-q$. For a collection of point charges,

$$V=k\sum_i\frac{q_i}{r_i}.$$

### 2.4 Zero of potential
The zero is arbitrary — only differences matter. We choose $V=0$ at infinity when charges are confined to a finite region; for an infinite line or infinite plane, charge extends to infinity, so we choose a convenient finite reference (for example, $V=0$ on the plane, or on a grounded conductor, i.e. at Earth's potential).

---

## 3. Finding $V$ and $\vec E$ from Each Other

### 3.1 $V$ from $\vec E$
$$V(\vec r)=V_{\text{ref}}-\int_{\text{ref}}^{\vec r}\vec E\cdot d\vec l.$$
Pick the easiest path: radial or along symmetry directions.

### 3.2 $\vec E$ from $V$: the gradient
Between two nearby points, $dV=-\vec E\cdot d\vec l$. Going a distance $dx$ in the $x$-direction: $dV=-E_x\,dx$, so $E_x=-\partial V/\partial x$ and similarly for $y$, $z$:

$$\boxed{\vec E=-\nabla V=-\left(\frac{\partial V}{\partial x}\hat i+\frac{\partial V}{\partial y}\hat j+\frac{\partial V}{\partial z}\hat k\right)}$$

In a symmetric (radial) case, $E_r=-dV/dr$. The field points in the direction in which $V$ decreases fastest, and its magnitude equals the steepness of that decrease:

- Where $V$ is constant, the field component along that direction is zero.
- Where equipotentials are closely spaced, the field is strong.

**Examples.**
- Point charge: $V=kq/r\Rightarrow E_r=-\dfrac{d}{dr}\left(\dfrac{kq}r\right)=\dfrac{kq}{r^2}$ ✓.
- Uniform field: $V=-E_0x\Rightarrow E_x=E_0$ ✓.

**Warning.** Never differentiate $V$ at a single point from a potential value; you need $V$ as a function of position (at least in the neighbourhood). For example, $V=0$ at a point does not imply $E=0$ there (the midpoint of a dipole has $V=0$ but $E\ne0$).

---

## 4. Equipotential Surfaces

An **equipotential surface** is a surface on which $V$ is constant.

- **No work** is done moving a charge along an equipotential, since $\Delta V=0$.
- Therefore $\vec E$ is **perpendicular** to the equipotential at every point (the component of $\vec E$ along the surface must vanish).
- $\vec E$ points from higher to lower potential.
- Equipotentials never cross (V would have two values at a point).
- Spacing: if neighbouring surfaces differ by a fixed $\Delta V$, the spacing is $\Delta l\approx\Delta V/E$; closely spaced surfaces mark strong fields.

![Dipole equipotentials](assets/ch023-dipole-equipotentials.svg)

**Shapes.** Point charge: concentric spheres. Uniform field: parallel planes perpendicular to $\vec E$. Dipole: the plane midway between the charges is the $V=0$ surface, with the nested surfaces curving around each charge (above). Conductor: its surface is an equipotential (Section 9).

---

## 5. Potentials of Continuous Charge Distributions

The recipe: split the distribution into elements $dq$, each acting like a point charge, and sum the scalar contributions:

$$V=k\int\frac{dq}{r},\qquad dq=\lambda\,d\ell\ \text{or}\ \sigma\,dA\ \text{or}\ \rho\,dV.$$

Since $V$ is a scalar there are no components, so these integrals are usually simpler than the corresponding $\vec E$ integrals of [Chapter 21](021-electric-field.md).

### 5.1 Ring on its axis
Ring radius $R$, charge $Q$. Every element is at distance $\sqrt{x^2+R^2}$ from the axis point:

$$V(x)=\frac{kQ}{\sqrt{x^2+R^2}}.$$

Then $E_x=-\dfrac{dV}{dx}=\dfrac{kQx}{(x^2+R^2)^{3/2}}$, recovering the result of Chapter 21 in one differentiation. At the centre, $V=kQ/R$ but $E=0$.

### 5.2 Disc on its axis
Disc radius $R$, uniform $\sigma$. Sum rings of radius $s$ and charge $dq=\sigma2\pi s\,ds$:

$$V(x)=\int_0^R\frac{k\sigma2\pi s\,ds}{\sqrt{x^2+s^2}}=2\pi k\sigma\left[\sqrt{x^2+s^2}\right]_0^R=\frac{\sigma}{2\varepsilon_0}\left(\sqrt{x^2+R^2}-x\right)\ \ (x>0).$$

For $x\gg R$: $\sqrt{x^2+R^2}-x\approx R^2/2x$, so $V\to\dfrac{\sigma\pi R^2}{4\pi\varepsilon_0x}=\dfrac{kQ}{x}$ ✓. And $E_x=-dV/dx=\dfrac{\sigma}{2\varepsilon_0}\left(1-\dfrac{x}{\sqrt{x^2+R^2}}\right)$, matching Chapter 21. For $R\to\infty$ it gives the plane-sheet field $\sigma/2\varepsilon_0$: $V$ decreases linearly with distance.

### 5.3 Finite rod
Rod of length $L$, uniform $\lambda$, at perpendicular distance $y$ from its midpoint. With $x$ measured along the rod from the centre,

$$V=k\lambda\int_{-L/2}^{L/2}\frac{dx}{\sqrt{x^2+y^2}}=2k\lambda\,\sinh^{-1}\!\frac{L}{2y}=2k\lambda\ln\left(\frac{L/2+\sqrt{L^2/4+y^2}}{y}\right).$$

For $L\gg y$ it grows logarithmically: $V\approx 2k\lambda\ln(L/y)$. For an *infinite* line the integral diverges (we cannot set $V(\infty)=0$) but differences are fine:

$$V_a-V_b=\int_a^b\frac{\lambda}{2\pi\varepsilon_0s}ds=\frac{\lambda}{2\pi\varepsilon_0}\ln\frac ba=2k\lambda\ln\frac ba.$$

### 5.4 Thin spherical shell and solid ball
Use $E$ from Gauss's law ([Chapter 22](022-gauss-law.md)) and integrate inward from infinity.

**Shell** (charge $Q$, radius $R$):
$$V(r)=\begin{cases}kQ/r,&r\ge R\\[2pt]kQ/R,&r\le R\ (\text{constant, since }E=0\text{ inside}).\end{cases}$$

**Uniformly charged ball** (charge $Q$, radius $R$): for $r\ge R$, $V=kQ/r$. For $r\le R$:
$$V(r)=\frac{kQ}{R}+\int_r^R\frac{kQr'}{R^3}dr'=\frac{kQ}{R}+\frac{kQ}{2R^3}(R^2-r^2)=\frac{kQ}{2R}\left(3-\frac{r^2}{R^2}\right).$$
At the centre $V=\tfrac32kQ/R$; at the surface $kQ/R$.

![Potential and field for a uniformly charged ball](assets/ch023-ball-potential.svg)

Note that $V$ is **continuous everywhere**, while $E$ may jump (across a surface charge) — a potential with a jump would mean infinite field.

### 5.5 The electric dipole
Charges $+q$ at $z=+a/2$ and $-q$ at $z=-a/2$ ($p=qa$). At a point with distances $r_\pm$ and $r\gg a$,

$$V=kq\left(\frac1{r_+}-\frac1{r_-}\right),\qquad r_\pm\approx r\mp\frac a2\cos\theta\ \Rightarrow\ \frac1{r_+}-\frac1{r_-}\approx\frac{a\cos\theta}{r^2},$$

$$\boxed{V=\frac{kp\cos\theta}{r^2}}$$

The dipole potential falls as $1/r^2$ (faster than a monopole $1/r$, because the two charges nearly cancel). On the axis ($\theta=0$): $V=kp/r^2$, $E=-dV/dr=2kp/r^3$ ✓ (Chapter 21). On the equatorial plane $\theta=90^\circ$: $V=0$ though $E=kp/r^3\neq0$. The gradient in polar form gives $E_r=-\partial V/\partial r=2kp\cos\theta/r^3$ and $E_\theta=-\frac1r\partial V/\partial\theta=kp\sin\theta/r^3$ (Problem C5).

---

## 6. Electric Potential Energy of Charge Systems

### 6.1 Pairs rule
The potential energy of a system of point charges is the work needed to assemble it from infinitely separated charges. Bring in the charges one at a time; the work to bring in a charge is $q\times$(potential of those already in place). The sum is, for each **pair** counted once,

$$\boxed{U=k\sum_{i<j}\frac{q_iq_j}{r_{ij}}=\frac12\sum_iq_iV_i}$$

where $V_i$ is the potential at $q_i$ due to all the *others*. For three charges: $U=k\left(\dfrac{q_1q_2}{r_{12}}+\dfrac{q_1q_3}{r_{13}}+\dfrac{q_2q_3}{r_{23}}\right)$.

Signs matter: a negative total means the arrangement is bound (it takes energy to separate the charges).

### 6.2 Charged conducting sphere and uniform ball: self-energy
Build a charged shell of radius $R$ by adding shells of charge $dq$ one at a time. When the charge already present is $q$, the potential at the surface is $kq/R$, so $dU=(kq/R)dq$ and

$$U_{\text{shell}}=\int_0^Q\frac{kq}{R}dq=\frac{kQ^2}{2R}=\frac12QV.$$

For a uniformly charged **solid ball**, build by layers: a ball of radius $r$ holds $q=Q(r/R)^3$; adding a shell of thickness $dr$ with charge $dq=3Qr^2dr/R^3$ costs $dU=\dfrac{kq}{r}dq$:

$$U_{\text{ball}}=\int_0^R\frac{k\,Q r^3/R^3}{r}\cdot\frac{3Qr^2}{R^3}dr=\frac{3kQ^2}{R^6}\int_0^Rr^4dr=\frac{3kQ^2}{5R}.$$

The same energies are obtained by integrating the field energy density $u=\tfrac12\varepsilon_0E^2$ over all space (the energy is stored in the field; see [Chapter 24](024-capacitors.md)). The self-energy of a *point* charge would be infinite — the classical "electron radius" problem of Problem C4.

### 6.3 Energy to move a charge among fixed charges
The work needed to move $q$ from $A$ to $B$ in the field of fixed charges is $q(V_B-V_A)$, regardless of path. The fixed charges' mutual energy does not change.

---

## 7. The Electron-Volt

In atomic and nuclear physics the joule is huge. The **electron-volt** is the energy gained by a charge $e$ moving through a potential difference of $1\ \text{V}$:

$$1\ \text{eV}=(1.602\times10^{-19}\ \text{C})(1\ \text{V})=1.602\times10^{-19}\ \text{J}.$$

Common multiples: keV, MeV, GeV. A particle of charge $ne$ accelerated from rest through $\Delta V$ gains kinetic energy $ne\Delta V$ (in eV: $n\Delta V$). For a non-relativistic particle,

$$v=\sqrt{\frac{2q\Delta V}{m}}.$$

For electrons: $v=5.93\times10^5\sqrt{\Delta V}$ m/s (with $\Delta V$ in volts). Typical scales: chemical bond energies $\sim1$–10 eV; the hydrogen ground-state binding energy 13.6 eV; X-ray photons $10^4$ eV; the LHC protons $\sim10^{13}$ eV.

*Note:* the eV is an energy, not a unit of potential. The product (charge)(voltage) is the energy.

---

## 8. Motion of Charges: Energy Methods

- **Acceleration through a voltage.** $qV=\tfrac12mv^2$ (Example 6).
- **Closest approach.** A positive particle heading for a fixed positive charge slows down; at the closest distance $r_{\min}$ it stops momentarily: $\tfrac12mv_0^2=kQq/r_{\min}$ (Example 13).
- **Two free charges.** Both move; use conservation of momentum and energy together (Problem C7).
- **Retarding potential.** A particle with kinetic energy $K$ is stopped by a potential barrier $V_s=K/q$ (Problem B7).
- **Force from potential energy.** $F_x=-dU/dx$ — an equilibrium is where $dU/dx=0$, and it is stable if $d^2U/dx^2>0$.

---

## 9. Conductors and Potential

In electrostatic equilibrium, $\vec E=0$ inside a conductor and $\vec E_\parallel=0$ on its surface ([Chapter 22](022-gauss-law.md)). Hence the potential difference between any two points of the conductor is $-\int\vec E\cdot d\vec l=0$:

**A conductor in electrostatic equilibrium is an equipotential volume, and its surface is an equipotential surface.**

Consequences:
- **Isolated charged sphere** of radius $R$ and charge $Q$: $V=kQ/R$, so $Q=4\pi\varepsilon_0RV$ (the capacitance $C=4\pi\varepsilon_0R$ appears in Chapter 24).
- **Shells and cavities.** For the conducting shells of Chapter 22 (inner $+Q$, shell net $Q_s$) integrate $E$ region by region (Problem B5).
- **Grounding.** Connecting a conductor to Earth fixes its potential at $V\approx0$; charge flows until this is so.
- **Connected conductors.** Two conductors joined by a wire reach the same potential; charge flows until $V_1=V_2$. For widely separated spheres of radii $R_1$ and $R_2$:

$$\frac{kQ_1}{R_1}=\frac{kQ_2}{R_2}\ \Rightarrow\ \frac{Q_1}{Q_2}=\frac{R_1}{R_2},\qquad\frac{\sigma_1}{\sigma_2}=\frac{R_2}{R_1}.$$

![Two connected spheres](assets/ch023-connected-spheres.svg)

The surface charge density — and thus the surface field $E=\sigma/\varepsilon_0$ — is larger on the smaller sphere. Sharp points have tiny radii of curvature, huge fields and corona discharge: the physics of lightning rods (Chapter 22). Connecting charged conductors dissipates energy as heat and light in the wire; the final energy is less than the initial one (Problem C6).

- **Charge placed inside a hollow conductor** — the potential of the shell is the same as if the charge were at its centre: see Example 11.

---

## Worked Examples

### Example 1 — Voltage across a uniform field

**Given:**
- Parallel plates $d=3.0$ mm apart
- Uniform $E=2000$ N/C between them
- Charge $q=+5.0$ nC

**Find:**
- the potential difference
- the work to carry $q$ from the low-potential to the high-potential plate

**Solution:**

**Step 1 — Potential difference.**

$$\Delta V=Ed=(2000)(3.0\times10^{-3})=6.0\ \text{V}$$

**Step 2 — Work by an external agent.**

$$W=q\Delta V=(5.0\times10^{-9})(6.0)=3.0\times10^{-8}\ \text{J}$$

The field itself does $-3.0\times10^{-8}$ J.

**Answer:** $\Delta V=6.0$ V; $W=3.0\times10^{-8}$ J.

### Example 2 — Potential and energy of point charges

**Given:**
- $Q=3.0$ nC
- $r=0.10$ m
- Test charge $2.0$ nC brought in from infinity

**Find:**
- $V$ at $r$
- the work required

**Solution:**

**Step 1 — Potential of a point charge.**

$$V=\frac{kQ}{r}=\frac{(8.99\times10^9)(3.0\times10^{-9})}{0.10}=2.7\times10^2\ \text{V}$$

**Step 2 — Work to bring in the charge.** It is positive because repulsion must be overcome.

$$W=qV=(2.0\times10^{-9})(270)=5.4\times10^{-7}\ \text{J}$$

**Answer:** $V=2.7\times10^2$ V; $W=5.4\times10^{-7}$ J.

### Example 3 — Superposition: zeros of V

**Given:**
- $+4.0$ nC at $x=0$
- $-2.0$ nC at $x=0.30$ m

**Find:**
- the points on the $x$-axis where $V=0$
- $V$ at $x=0.15$ m

**Solution:**

**Step 1 — Zero between the charges ($0<x<0.30$).**

$$\frac4x=\frac2{0.30-x}\ \Rightarrow\ x=0.20\ \text{m}$$

**Step 2 — Zero beyond the negative charge ($x>0.30$).**

$$\frac4x=\frac2{x-0.30}\ \Rightarrow\ x=0.60\ \text{m}$$

To the left of the origin no zero exists: the larger charge is nearer.

**Step 3 — Potential at $x=0.15$ m.**

$$V=k\left(\frac{4.0\times10^{-9}}{0.15}-\frac{2.0\times10^{-9}}{0.15}\right)=1.2\times10^2\ \text{V}$$

**Note:** at $V=0$ the field is not zero.

**Answer:** $V=0$ at $x=0.20$ m and $x=0.60$ m; $V(0.15\ \text{m})=1.2\times10^2$ V.

### Example 4 — Energy of three charges

**Given:**
- Charges $+2.0$, $-3.0$, $+4.0$ nC at the corners of an equilateral triangle
- Side $0.10$ m

**Find:** the potential energy.

**Solution:**

**Step 1 — Sum over the three pairs.** Every pair is $0.10$ m apart.

$$U=\frac{k}{0.10}\left[(2)(-3)+(2)(4)+(-3)(4)\right]\times10^{-18}$$

**Step 2 — Evaluate.**

$$U=\frac{8.99\times10^9}{0.10}(-10\times10^{-18})=-9.0\times10^{-7}\ \text{J}$$

**Check:** the sign is negative, meaning net binding. ✓

**Answer:** $U=-9.0\times10^{-7}$ J.

### Example 5 — Energy of a square array

**Given:**
- Four $+2.0$ nC charges at the corners of a square
- Side $0.10$ m

**Find:** the energy to assemble the array.

**Solution:**

**Step 1 — Count the pairs.** There are four sides at $0.10$ m and two diagonals at $0.1414$ m.

**Step 2 — Sum the pair energies.**

$$U=kq^2\left(\frac4{0.10}+\frac2{0.1414}\right)$$

$$U=(8.99\times10^9)(4.0\times10^{-18})(54.1)=1.9\times10^{-6}\ \text{J}$$

**Answer:** $U=1.9\times10^{-6}$ J.

### Example 6 — Electron gun

**Given:** an electron accelerated from rest through $500$ V.

**Find:** its speed.

**Solution:**

**Step 1 — Energy conservation.**

$$eV=\tfrac12mv^2$$

**Step 2 — Solve for $v$.**

$$v=\sqrt{\frac{2(1.602\times10^{-19})(500)}{9.109\times10^{-31}}}=1.3\times10^7\ \text{m/s}$$

**Check:** $v\approx0.044c$, so the non-relativistic formula is adequate. The kinetic energy is $500$ eV $=8.0\times10^{-17}$ J. ✓

**Answer:** $v=1.3\times10^7$ m/s.

### Example 7 — Ring: $V$, then $E$ from the gradient

**Given:**
- Ring of radius $R=0.10$ m with $Q=5.0$ nC
- $x=0.20$ m on the axis

**Find:** $V$ at $x$, and $E$ there via $E=-dV/dx$.

**Solution:**

**Step 1 — Potential on the axis.**

$$V=\frac{kQ}{\sqrt{x^2+R^2}}=\frac{(8.99\times10^9)(5.0\times10^{-9})}{\sqrt{0.05}}=2.0\times10^2\ \text{V}$$

**Step 2 — Field from the gradient.** Differentiating $V$ gives

$$E_x=-\frac{dV}{dx}=\frac{kQx}{(x^2+R^2)^{3/2}}$$

$$E_x=\frac{(8.99\times10^9)(5.0\times10^{-9})(0.20)}{(0.05)^{3/2}}=8.0\times10^2\ \text{N/C}$$

The field is along the axis, away from the ring.

**Check:** the point-charge estimate $kQ/x^2=1.1\times10^3$ N/C is of the right order (the point is only $2R$ away). ✓

**Answer:** $V=2.0\times10^2$ V; $E=8.0\times10^2$ N/C.

### Example 8 — Disc: $V$ and $E$ on the axis

**Given:**
- $\sigma=4.0\ \mu\text{C/m}^2$, $R=0.10$ m
- $x=0.050$ m

**Find:** $V$ and $E$ on the axis.

**Solution:**

**Step 1 — Potential.**

$$V=\frac{\sigma}{2\varepsilon_0}\left(\sqrt{x^2+R^2}-x\right)=\frac{4.0\times10^{-6}}{2(8.85\times10^{-12})}(0.1118-0.0500)$$

$$V=1.4\times10^4\ \text{V}$$

**Step 2 — Field.**

$$E=\frac{\sigma}{2\varepsilon_0}\left(1-\frac{x}{\sqrt{x^2+R^2}}\right)=(2.26\times10^5)(1-0.447)=1.25\times10^5\ \text{N/C}$$

**Check:** the infinite-sheet value is $2.26\times10^5$ N/C; ours is smaller, as it should be. ✓

**Answer:** $V=1.4\times10^4$ V; $E=1.25\times10^5$ N/C.

### Example 9 — A uniformly charged ball

**Given:** $Q=6.0\ \mu\text{C}$, $R=0.20$ m.

**Find:** $V$ at the centre, at $r=0.10$ m, and at the surface.

**Solution:**

**Step 1 — Surface.**

$$V(R)=\frac{kQ}{R}=2.7\times10^5\ \text{V}$$

**Step 2 — Centre.**

$$V(0)=\tfrac32\frac{kQ}{R}=4.05\times10^5\ \text{V}$$

**Step 3 — At $r=0.10$ m.**

$$V=\frac{kQ}{2R}\left(3-\tfrac14\right)=1.35\times10^5(2.75)=3.7\times10^5\ \text{V}$$

**Check:** the difference from the centre to the surface, $1.35\times10^5$ V, equals

$$\int_0^R E\,dr=\frac{kQ}{2R}\ \checkmark$$

**Answer:** $V(0)=4.05\times10^5$ V; $V(0.10\ \text{m})=3.7\times10^5$ V; $V(R)=2.7\times10^5$ V.

### Example 10 — A charged rod

**Given:**
- Rod of length $L=0.40$ m with $\lambda=5.0$ nC/m
- Point on the perpendicular bisector, $y=0.10$ m from the midpoint

**Find:** $V$ at that point.

**Solution:**

**Step 1 — Integrate over the rod.**

$$V=2k\lambda\sinh^{-1}\frac{L}{2y}$$

**Step 2 — Substitute.**

$$V=2(8.99\times10^9)(5.0\times10^{-9})\sinh^{-1}(2.0)=89.9\times1.444=1.3\times10^2\ \text{V}$$

**Answer:** $V=1.3\times10^2$ V.

### Example 11 — Potential of a conducting shell system

**Given:** the system of Chapter 22 Example 5:
- inner conducting sphere ($a=2.0$ cm, $+3.0$ nC)
- thick conducting shell ($b=4.0$ cm, $c=5.0$ cm) of net charge $-6.0$ nC
- $V(\infty)=0$

**Find:** the potential of the shell and of the inner sphere.

**Solution:**

**Step 1 — Shell potential.** Outside the shell the net enclosed charge is $-3.0$ nC. The whole shell, including its inner surface, is at this potential.

$$V_{\text{shell}}=\frac{k(-3.0\times10^{-9})}{0.050}=-5.4\times10^2\ \text{V}$$

**Step 2 — Potential drop between $a$ and $b$.** Here $E=kq/r^2$ with $q=3.0$ nC.

$$V_{\text{inner}}-V_{\text{shell}}=kq\left(\frac1a-\frac1b\right)$$

$$V_{\text{inner}}-V_{\text{shell}}=(8.99\times10^9)(3.0\times10^{-9})(50-25)=6.7\times10^2\ \text{V}$$

**Step 3 — Inner sphere.**

$$V_{\text{inner}}=-5.4\times10^2+6.7\times10^2=1.3\times10^2\ \text{V}$$

**Check:** the inner sphere is at the higher potential, as it carries positive charge and the field points outward from it. ✓

**Answer:** $V_{\text{shell}}=-5.4\times10^2$ V; $V_{\text{inner}}=1.3\times10^2$ V.

### Example 12 — Getting $\vec E$ from $V$

**Given:** $V(x,y)=3x^2y$ (volts, with $x$, $y$ in metres), at $(1.0,2.0)$ m.

**Find:** $\vec E$ at that point.

**Solution:**

**Step 1 — Take the negative gradient.**

$$E_x=-\frac{\partial V}{\partial x}=-6xy=-12\ \text{V/m}$$

$$E_y=-\frac{\partial V}{\partial y}=-3x^2=-3.0\ \text{V/m}$$

**Step 2 — Magnitude.**

$$\lvert\vec E\rvert=\sqrt{12^2+3.0^2}=12.4\ \text{V/m}$$

The field points down and to the left.

**Check:** $V$ rises with $x$ and $y$ here, and $\vec E$ points toward decreasing $V$. ✓

**Answer:** $\vec E=(-12,\,-3.0)$ V/m, $\lvert\vec E\rvert=12.4$ V/m.

### Example 13 — Closest approach

**Given:**
- Alpha particle ($q=2e$), kinetic energy $5.0$ MeV
- Aimed head-on at a gold nucleus ($Z=79$, assumed fixed)

**Find:** the closest approach $r_{\min}$.

**Solution:**

**Step 1 — Energy conservation.** All the kinetic energy becomes electric potential energy.

$$\frac{k(2e)(79e)}{r_{\min}}=5.0\ \text{MeV}=5.0\times10^6\ e\,\text{V}$$

**Step 2 — Solve for $r_{\min}$.**

$$r_{\min}=\frac{k(158)e}{5.0\times10^6}=\frac{(8.99\times10^9)(158)(1.602\times10^{-19})}{5.0\times10^6}$$

$$r_{\min}=4.6\times10^{-14}\ \text{m}=46\ \text{fm}$$

**Check:** this is much smaller than an atom ($\sim10^{-10}$ m) but bigger than the gold nucleus ($\sim7$ fm); this analysis led Rutherford to the nuclear atom. ✓

**Answer:** $r_{\min}=46$ fm.

### Example 14 — Two connected spheres

**Given:**
- Conducting sphere of radius $R_1=5.0$ cm carrying $3.0$ nC
- Connected by a long thin wire to a distant neutral sphere of radius $R_2=10$ cm

**Find:**
- the final charges
- the common potential
- the ratio of surface charge densities

**Solution:**

**Step 1 — Final charges.** The total is $3.0$ nC and $V_1=V_2$, so $Q_1/Q_2=R_1/R_2=1/2$.

$$Q_1=1.0\ \text{nC},\qquad Q_2=2.0\ \text{nC}$$

**Step 2 — Common potential.**

$$V=\frac{k(3.0\times10^{-9})}{0.15}=1.8\times10^2\ \text{V}$$

**Step 3 — Surface charge densities.**

$$\frac{\sigma_1}{\sigma_2}=\frac{R_2}{R_1}=2$$

**Step 4 — Energy.** Initially $V=kQ/R=540$ V.

$$U_i=\tfrac12(3.0\times10^{-9})(540)=8.1\times10^{-7}\ \text{J}$$

$$U_f=\tfrac12(3.0\times10^{-9})(180)=2.7\times10^{-7}\ \text{J}$$

The difference is dissipated in the wire.

**Answer:** $Q_1=1.0$ nC, $Q_2=2.0$ nC; $V=1.8\times10^2$ V; $\sigma_1/\sigma_2=2$.

### Example 15 — Self-energy

**Given:** $Q=6.0\ \mu\text{C}$ on a ball of radius $R=0.20$ m.

**Find:** the energy for
- (a) a conducting sphere (surface charge)
- (b) a uniformly charged insulating ball

**Solution:**

**Step 1 — (a) Conducting sphere.**

$$U=\frac{kQ^2}{2R}=\frac{(8.99\times10^9)(6.0\times10^{-6})^2}{0.40}=0.81\ \text{J}$$

**Step 2 — (b) Insulating ball.**

$$U=\frac{3kQ^2}{5R}=0.97\ \text{J}$$

**Check:** the ball has more energy: its charge is, on average, closer together. ✓

**Answer:** (a) $0.81$ J; (b) $0.97$ J.

---

## Common Mistakes
- **Confusing potential and potential energy.** $V=U/q$; potential energy of a system is not the potential at a point.
- **Treating $V=0$ as $E=0$** (or vice versa). Between two like charges there is a point with $E=0$ but $V\ne0$; the midpoint of a dipole has $V=0$ but $E\neq0$.
- **Adding potentials as vectors.** $V$ is a scalar; include signs, not directions.
- **Dropping signs in $U=kq_1q_2/r$.** Use signed charges; negative $U$ means bound.
- **Double counting pairs** when calculating the energy of $N$ charges. There are $N(N-1)/2$ pairs.
- **Moving the wrong way along the field.** $V$ *decreases* along $\vec E$; a positive charge loses potential energy going with the field, while an electron gains it.
- **Forgetting that the eV is an energy.** $1$ eV $=1.602\times10^{-19}$ J; kinetic energy in eV is the charge times the voltage.
- **Using $E=V/d$ when the field is not uniform** (for example between concentric spheres). In general $\Delta V=-\int\vec E\cdot d\vec l$.
- **Using $V(r)=kQ/r$ inside a shell or ball.** Inside a shell $V$ is constant; inside a ball it is quadratic.
- **Assuming charges on joined conductors are equal.** It is the potentials that are equal, not the charges.

---

## Practice Sets

### Level A — Basic
1. A $2.0\ \mu\text{C}$ charge is moved through a potential difference of $150$ V. How much energy is exchanged?
2. Find the potential at $0.50$ m from a $5.0$ nC point charge.
3. An electron is accelerated from rest through $200$ V. Find its kinetic energy in joules and its speed.
4. A uniform field $800$ N/C points in $+x$. What is the potential difference over $0.25$ m along the field?
5. Find the potential energy of a $+2.0$ nC and a $-3.0$ nC charge $5.0$ cm apart.
6. A proton is accelerated from rest through $1000$ V. Find its speed.
7. Find the potential of a conducting sphere of radius $0.10$ m with $2.0\ \mu\text{C}$.
8. Two plates $4.0$ mm apart are connected to a $12$ V battery. What is the field between them?
9. Express $5.0$ keV in joules.
10. How much work does the electric field do when a charge moves along an equipotential surface?
11. Four $+2.0$ nC charges sit at the corners of a square of side $0.20$ m. Find $V$ at the centre.
12. Charges $+3.0$ nC and $-3.0$ nC are $0.10$ m apart. Find $V$ and $E$ at the midpoint.

### Level B — Standard
1. Charges $+2.0$, $-4.0$, $+2.0$ nC are placed at $x=0$, $0.10$ and $0.20$ m. Find the potential energy.
2. A ring of radius $0.060$ m carries $8.0$ nC. Find $V$ at the centre and at $x=0.080$ m on the axis; how much work must be done to bring a $3.0$ nC charge from far away to the centre?
3. For $V=4xy$ (SI units), find $\vec E$ at $(1.0,2.0)$ m. In which direction does a positive charge accelerate there?
4. A disc of radius $0.050$ m has $\sigma=2.0\ \mu\text{C/m}^2$. Find $V$ at its centre and at $x=0.050$ m on the axis.
5. Take the concentric conductors of Chapter 22 Problem B3: sphere $a=1.0$ cm with $+2.0$ nC inside a shell ($b=3.0$ cm, $c=4.0$ cm) with net $+1.0$ nC. Find the potential of the shell and of the sphere.
6. A $2.0$ MeV proton is fired head-on at a fixed lead nucleus ($Z=82$). Find the distance of closest approach.
7. An electron has speed $4.0\times10^6$ m/s. What retarding potential difference stops it?
8. Two conducting spheres ($R_1=3.0$ cm, $R_2=6.0$ cm) are joined by a long wire and carry $9.0$ nC in total. Find the charges, the potential, and the surface fields.
9. Find the energy of a conducting sphere (radius $0.10$ m) with $2.0\ \mu\text{C}$, and the potential it is at.
10. A water molecule has dipole moment $p=6.2\times10^{-30}$ C·m. Find the potential on the axis at $0.20$ nm, and at $60^\circ$ to the axis at the same distance (treat as a point dipole).
11. A long wire has $\lambda=5.0$ nC/m. Find the potential difference between points $0.10$ m and $0.50$ m from it.
12. Four charges $+q,-q,+q,-q$ alternate round the corners of a square of side $0.10$ m with $q=2.0$ nC. Find the total potential energy.

### Level C — Challenge
1. Derive the potential on the axis of a uniformly charged ring and use $E=-dV/dx$ to obtain the field. Find the position on the axis where $E$ is maximum.
2. Show that the potential at the centre of a uniformly charged ball is $\tfrac32kQ/R$ by integrating $V=\int k\,dq/r$ over shells.
3. A long solid cylinder of radius $R$ has uniform volume charge density $\rho$. Find the potential difference between its axis and its surface, and evaluate it for $R=2.0$ cm and $\rho=1.0\ \mu\text{C/m}^3$.
4. Assume the energy of a uniformly charged ball of charge $e$ equals $mc^2$ for an electron. Estimate the radius $R$ (use $c=3.0\times10^8$ m/s).
5. Starting from $V=kp\cos\theta/r^2$, find $E_r$ and $E_\theta$ for a dipole and check them on the axis and equator.
6. A conducting sphere $R_1$ at potential $V_0$ is joined by a thin wire to a distant uncharged sphere $R_2$. Find the final potential and the fraction of the initial energy dissipated.
7. Two identical small spheres, each of mass $1.0$ g and charge $2.0$ nC, are released from rest $5.0$ cm apart. Find their final speeds (far apart).
8. Show that a potential $V(r)=V_0e^{-r/a}$ (a screened Coulomb potential) in a region gives $E_r=V_0e^{-r/a}/a$; find the force on a charge $q$, and the work done moving it from $r=a$ to $r=3a$.

---

## Chapter Summary
- Electrostatic fields are conservative: $\oint\vec E\cdot d\vec l=0$. Potential energy: $U=kq_1q_2/r$ for point charges.
- Potential: $V=U/q$; $\Delta V=-\int\vec E\cdot d\vec l$; units V = J/C = (N/C)·m.
- Point charge $V=kq/r$; potentials of several sources add as scalars; continuous sources: $V=k\int dq/r$.
- $\vec E=-\nabla V$: the field points downhill and is perpendicular to equipotentials; $V$ is continuous even where $E$ jumps.
- Ring $V=kQ/\sqrt{x^2+R^2}$; disc $V=\frac{\sigma}{2\varepsilon_0}(\sqrt{x^2+R^2}-x)$; shell $kQ/R$ inside; ball $\frac{kQ}{2R}(3-r^2/R^2)$ inside; dipole $kp\cos\theta/r^2$.
- Assembly energy $U=k\sum_{i<j}q_iq_j/r_{ij}=\frac12\sum q_iV_i$; sphere self-energies $kQ^2/2R$ (shell) and $3kQ^2/5R$ (ball).
- $1$ eV $=1.602\times10^{-19}$ J. Energy conservation solves acceleration and closest-approach problems.
- Conductors in equilibrium are equipotentials; connected conductors share $V$, and charge density is highest where the radius of curvature is smallest.

## Formula Sheet
| Quantity | Formula |
|---|---|
| Potential difference | $\Delta V=V_B-V_A=-\int_A^B\vec E\cdot d\vec l=\Delta U/q$ |
| Uniform field | $\Delta V=-Ed$ along the field, $E=V/d$ |
| Pair potential energy | $U=kq_1q_2/r$ |
| Point-charge potential | $V=kq/r$ |
| Several charges | $V=k\sum q_i/r_i$ |
| Continuous charge | $V=k\int dq/r$ |
| Field from potential | $\vec E=-\nabla V$, $E_r=-dV/dr$ |
| Ring (axis) | $V=kQ/\sqrt{x^2+R^2}$ |
| Disc (axis) | $V=\frac{\sigma}{2\varepsilon_0}\left(\sqrt{x^2+R^2}-x\right)$ |
| Rod (bisector) | $V=2k\lambda\sinh^{-1}(L/2y)$ |
| Infinite line | $V_a-V_b=2k\lambda\ln(b/a)$ |
| Shell | $V=kQ/r$ ($r\ge R$), $kQ/R$ ($r\le R$) |
| Uniform ball ($r\le R$) | $V=\frac{kQ}{2R}\left(3-r^2/R^2\right)$ |
| Dipole | $V=kp\cos\theta/r^2$ |
| System energy | $U=k\sum_{i<j}q_iq_j/r_{ij}=\tfrac12\sum q_iV_i$ |
| Self-energy | shell $kQ^2/2R$; ball $3kQ^2/5R$ |
| Electron-volt | $1\ \text{eV}=1.602\times10^{-19}$ J |
| Accelerated charge | $qV=\tfrac12mv^2$ |
| Joined spheres | $Q_1/Q_2=R_1/R_2$, $\sigma_1/\sigma_2=R_2/R_1$ |

## Answer Key

### Level A

- **A1.** $3.0\times10^{-4}$ J
- **A2.** $90$ V
- **A3.** $3.2\times10^{-17}$ J (200 eV); $8.4\times10^6$ m/s
- **A4.** $200$ V ($V$ drops by $200$ V going along $+x$)
- **A5.** $-1.1\times10^{-6}$ J
- **A6.** $4.4\times10^5$ m/s
- **A7.** $1.8\times10^5$ V
- **A8.** $3.0\times10^3$ V/m
- **A9.** $8.0\times10^{-16}$ J
- **A10.** Zero
- **A11.** $4kq/r=509$ V (with $r=0.141$ m)
- **A12.** $V=0$; $E=2kq/(0.05)^2=2.2\times10^4$ N/C (toward the negative charge)

### Level B

- **B1.** $-1.26\times10^{-6}$ J
- **B2.**
  - $V_{\text{centre}}=1.2\times10^3$ V
  - At $x=0.080$ m: $7.2\times10^2$ V
  - Work $=3.6\times10^{-6}$ J
- **B3.** $\vec E=(-4y,-4x)=(-8.0,-4.0)$ V/m
  - The charge accelerates toward $-x,-y$ (direction $\approx 207^\circ$ from $+x$)
- **B4.** Centre: $\sigma R/2\varepsilon_0=5.6\times10^3$ V; at $x=0.050$ m: $2.3\times10^3$ V
- **B5.**
  - $V_{\text{shell}}=k(3.0\text{ nC})/0.04=6.7\times10^2$ V
  - $V_{\text{sphere}}=V_{\text{shell}}+k(2.0\text{ nC})(1/0.01-1/0.03)=6.7\times10^2+1.2\times10^3=1.9\times10^3$ V
- **B6.** $r_{\min}=ke(82)/(2.0\times10^6\text{ V})=5.9\times10^{-14}$ m
- **B7.** $45$ V
- **B8.**
  - $Q_1=3.0$ nC, $Q_2=6.0$ nC
  - $V=899$ V
  - $E_1=3.0\times10^4$ V/m, $E_2=1.5\times10^4$ V/m
- **B9.** $U=0.18$ J; $V=1.8\times10^5$ V
- **B10.** $1.4$ V on axis; $0.70$ V at $60^\circ$
- **B11.** $2k\lambda\ln5=145$ V (the nearer point is at the higher potential for $\lambda>0$)
- **B12.** $-9.3\times10^{-7}$ J

### Level C

- **C1.** $V=kQ/\sqrt{x^2+R^2}$ and $E=kQx/(x^2+R^2)^{3/2}$.
  - $dE/dx=0\Rightarrow x=R/\sqrt2$
  - $E_{\max}=\dfrac{2kQ}{3\sqrt3R^2}$
- **C2.** $V(0)=\tfrac32kQ/R$
  - Shell of radius $r'$, thickness $dr'$, charge $dq=3Qr'^2dr'/R^3$
  - Its potential at the centre is $k\,dq/r'$
  - Integrate from $0$ to $R$: $\tfrac{3kQ}{R^3}\cdot\tfrac{R^2}{2}=\tfrac32kQ/R$
- **C3.** $V(0)-V(R)=\int_0^R\dfrac{\rho s}{2\varepsilon_0}ds=\dfrac{\rho R^2}{4\varepsilon_0}=11$ V
- **C4.** $R=\dfrac{3ke^2}{5mc^2}=1.7\times10^{-15}$ m
  - From $\tfrac{3ke^2}{5R}=mc^2$
  - The "classical electron radius" is of this order
- **C5.** $E_r=2kp\cos\theta/r^3$, $E_\theta=kp\sin\theta/r^3$
  - Axis: $E=2kp/r^3$ ✓
  - Equator: $E_\theta=kp/r^3$ (antiparallel to $\vec p$) ✓
- **C6.** $V_f=V_0R_1/(R_1+R_2)$; energy fraction lost $=R_2/(R_1+R_2)$
  - Charge is shared in proportion to radius
- **C7.** $v=q\sqrt{k/(md)}=2.7\times10^{-2}$ m/s each, in opposite directions
  - Equal masses: each has $\tfrac12mv^2=\tfrac12kq^2/d$
- **C8.** $E_r=-dV/dr=V_0e^{-r/a}/a$; force $qE_r$ outward; $W=q[V(a)-V(3a)]=qV_0(e^{-1}-e^{-3})=0.32\,qV_0$
