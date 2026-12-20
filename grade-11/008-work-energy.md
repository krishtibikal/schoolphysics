# Chapter 8 — Work, Energy and Power
*Grade 11*

## Learning Goals
By the end of this chapter you will be able to:
- Define **work** as a scalar product, $W=\vec F\cdot\vec d$, and compute it for constant forces at any angle, including its sign.
- Calculate the work done by a **variable force** as the area under an $F$–$x$ graph and as the line integral $\int\vec F\cdot d\vec r$ (springs, gravity, position-dependent forces).
- Derive the **work–energy theorem** $W_{net}=\Delta K$ in one and three dimensions and apply it to motion with friction and drag.
- Distinguish **conservative** from **non-conservative** forces and define potential energy for gravity (near the surface and at large distances) and for springs.
- Obtain a force from a potential energy, $F=-dU/dx$ (and $\vec F=-\nabla U$), and test whether a given force field is conservative.
- State and use **conservation of mechanical energy** and its extension $W_{nc}=\Delta(K+U)$.
- Define **power**, $P=dW/dt=\vec F\cdot\vec v$, and efficiency; solve problems with constant and variable power.
- Read a potential-energy curve $U(x)$: find equilibrium points and their stability, turning points, bound and unbound motion, and small-oscillation behaviour.

## Key Terms
**work**, **joule**, **scalar (dot) product**, **kinetic energy**, **work–energy theorem**, **conservative force**, **non-conservative force**, **potential energy**, **elastic potential energy**, **gravitational potential energy**, **mechanical energy**, **conservation of energy**, **power**, **watt**, **efficiency**, **equilibrium** (stable, unstable, neutral), **turning point**, **potential well**, **escape speed**.

---

## 1. Work Done by a Constant Force
Everyday language says you "work" when you hold a heavy box. Physics is stricter: **work is energy transferred to or from a body by a force acting through a displacement.** Holding a box motionless transfers no energy to it (though your muscles tire, because they are continually contracting internally).

For a constant force $\vec F$ acting while the point of application undergoes a straight-line displacement $\vec d$,

$$\boxed{W=\vec F\cdot\vec d = Fd\cos\theta,}$$

where $\theta$ is the angle between $\vec F$ and $\vec d$. Only the component of force *along* the displacement does work: $W=(F\cos\theta)\,d$.

![Work of a constant force at angle theta](assets/ch008-work-angle.svg)

**The SI unit** is the **joule**: $1\ \text{J}=1\ \text{N}\cdot\text{m}=1\ \text{kg}\cdot\text{m}^2/\text{s}^2$. Work is a scalar but can be positive, negative or zero:

| Angle | Work | Meaning |
|---|---|---|
| $0\le\theta<90^\circ$ | positive | force adds energy to the body |
| $\theta=90^\circ$ | zero | force perpendicular to motion (normal force, centripetal force, magnetic force) |
| $90^\circ<\theta\le180^\circ$ | negative | force removes energy (friction, braking, gravity on the way up) |

**Important points.**
- The *net* work equals the work of the net force, or the sum of the works of the individual forces: $W_{net}=\vec F_{net}\cdot\vec d=\sum W_i$.
- Work depends on the frame of reference through $\vec d$ (a passenger carries a bag at constant speed: zero work in the train frame, but nonzero in the ground frame if there is a net horizontal force).
- A normal force on a block sliding on a *stationary* surface does no work; neither does the centripetal force in uniform circular motion.

Using components, $\vec F\cdot\vec d=F_xd_x+F_yd_y+F_zd_z$ (see [Chapter 2](002-vectors.md)).

## 2. Work Done by a Variable Force
When the force changes along the path, divide the path into tiny steps $dx$ so short that $F$ is nearly constant. The small work is $dW=F\,dx$, and the total is the sum:

$$\boxed{W=\int_{x_1}^{x_2}F(x)\,dx}$$

Geometrically, $W$ is the **area under the $F$–$x$ graph** (areas below the axis count negative).

![Work as the area under an F–x graph](assets/ch008-work-area.svg)

In three dimensions, along a path from $A$ to $B$: $W=\int_A^B\vec F\cdot d\vec r=\int(F_xdx+F_ydy+F_zdz)$.

### Spring force
An ideal spring obeys **Hooke's law** $F_{spring}=-kx$ ($x$ measured from natural length, $k$ the stiffness in N/m). The work done by *you* stretching the spring slowly from $0$ to $x$ is

$$W=\int_0^x kx'\,dx'=\tfrac12kx^2,$$

(the area of a triangle with base $x$ and height $kx$). The work done by the *spring* is the negative of this. From $x_1$ to $x_2$: $W_{you}=\tfrac12k(x_2^2-x_1^2)$. Note the work to stretch from $0.1$ to $0.2$ m is $3\times$ that from $0$ to $0.1$ m, not equal.

### Gravity near the surface
$\vec F=-mg\hat\jmath$. For a displacement with vertical change $\Delta y$ the work by gravity is $W_g=-mg\,\Delta y$, independent of the horizontal motion and of the path.

### Gravity at large distances
Newton's law: $F=-GMm/r^2$ (toward the centre). Moving outward from $r_1$ to $r_2$:

$$W_g=\int_{r_1}^{r_2}\left(-\frac{GMm}{r^2}\right)dr=GMm\left(\frac1{r_2}-\frac1{r_1}\right).$$

For $r_2>r_1$ this is negative: gravity does negative work on an outward-moving body.

## 3. Kinetic Energy and the Work–Energy Theorem

### One dimension
Let a net force $F$ act on a body of mass $m$, moving along $x$. Use $a=dv/dt=v\,dv/dx$ (chain rule):

$$W_{net}=\int_{x_1}^{x_2}F\,dx=\int_{x_1}^{x_2}m\frac{dv}{dt}\,dx=\int_{v_1}^{v_2}m\,v\,dv=\tfrac12mv_2^2-\tfrac12mv_1^2.$$

### Three dimensions
$\vec F_{net}\cdot d\vec r=m\dfrac{d\vec v}{dt}\cdot\vec v\,dt=m\,\vec v\cdot d\vec v=d\left(\tfrac12mv^2\right)$, since $d(\vec v\cdot\vec v)=2\vec v\cdot d\vec v$. Integrating along the path gives the same result.

$$\boxed{W_{net}=\Delta K,\qquad K=\tfrac12mv^2.}$$

**Kinetic energy** $K=\tfrac12mv^2$ is the energy of motion. It is a scalar, never negative, and has the same units as work.

> **Why it works.** The theorem is not a new law; it is Newton's second law integrated over distance. (Integrating over *time* instead gives the impulse–momentum theorem of [Chapter 9](009-momentum-collisions.md).) The work-energy theorem is often easier than Newton's second law because it needs only the speeds at the ends, not the acceleration in between, and works with curved paths and variable forces.

**Physical consequences.** Kinetic energy grows as $v^2$: doubling the speed requires four times the work and, for a car braking with constant force, four times the stopping distance ($W=Fd=\tfrac12mv^2\Rightarrow d=mv^2/2F$). This is why road-safety agencies target speed so strongly.

**Frame dependence.** $K$ depends on the observer's frame, since $v$ does. Work–energy statements are valid in any *inertial* frame as long as $\vec d$ and $v$ are measured in the same frame.

## 4. Conservative and Non-Conservative Forces
A force is **conservative** if the work it does in moving a body between two points is independent of the path, equivalently, if the work it does around any closed loop is zero.

- **Conservative:** gravity, the spring force, electrostatic force, any central force depending only on distance.
- **Non-conservative:** kinetic friction, air drag, the tension from a motor, muscle forces. Friction does negative work $-f_kd$ along a path of length $d$, which depends on the path *length*; the energy goes to thermal energy of both surfaces.

**Test for conservative forces (2-D).** The force $\vec F=(F_x,F_y)$ is conservative (on a simply connected region) if $\dfrac{\partial F_x}{\partial y}=\dfrac{\partial F_y}{\partial x}$. In 3-D, $\nabla\times\vec F=0$.

### Why path independence matters
Suppose a block is raised from the floor to a shelf of height $h$, either directly or via a long ramp. Gravity's work is $-mgh$ in both cases. If friction is present, the long ramp costs more work because friction's work depends on the path length.

## 5. Potential Energy
For a conservative force we define the **potential energy** function $U$ by

$$\Delta U=U_B-U_A=-W_{cons}(A\to B)=-\int_A^B\vec F\cdot d\vec r.$$

It is the *stored* ability to do work, and only differences are physical (the zero of $U$ can be chosen at will).

### Gravitational potential energy (near Earth)
Raising a mass by $h$ requires an external force $mg$ (at constant speed), doing $mgh$. Therefore

$$U_g=mgy\quad(\text{zero at }y=0).$$

### Elastic potential energy
$$U_s=\tfrac12kx^2\quad(\text{zero at natural length}).$$

### Gravitational potential energy (general)
$U(r)=-\int_\infty^r\left(-\dfrac{GMm}{r'^2}\right)dr'$ with $U(\infty)=0$. Evaluating,

$$U(r)=-\frac{GMm}{r}.$$

(Near the surface, $U(R+h)-U(R)=GMm\left(\dfrac1R-\dfrac1{R+h}\right)\approx\dfrac{GMm}{R^2}h=mgh$ for $h\ll R$, consistent with $mgh$.)

### Force from potential energy
Since $dU=-\vec F\cdot d\vec r$,

$$\boxed{F_x=-\frac{dU}{dx}},\qquad \vec F=-\nabla U=-\left(\frac{\partial U}{\partial x},\frac{\partial U}{\partial y},\frac{\partial U}{\partial z}\right).$$

The force points toward decreasing $U$, "downhill," and its magnitude is the steepness of the $U$ curve. Check: $U=\tfrac12kx^2\Rightarrow F=-kx$ ✓; $U=mgy\Rightarrow F_y=-mg$ ✓; $U=-GMm/r\Rightarrow F=-GMm/r^2$ ✓ (attractive).

## 6. Conservation of Mechanical Energy
Combine $W_{net}=\Delta K$ with $W_{cons}=-\Delta U$. If *only* conservative forces do work (or other forces do none),

$$\Delta K+\Delta U=0\quad\Longleftrightarrow\quad E=K+U=\text{constant}.$$

When non-conservative forces also act (friction, an engine, a hand), the **generalised** statement is

$$W_{nc}=\Delta K+\Delta U=\Delta E_{mech}.$$

For kinetic friction, $W_{nc}=-f_kd$ and the mechanical energy lost appears as thermal energy: $Q=f_kd$ ($d$ is the total sliding distance, or the relative sliding distance when both bodies move).

![Exchange of kinetic and potential energy at fixed total energy](assets/ch008-energy-exchange.svg)

**Strategy.** (i) Pick two states (start and finish). (ii) Choose the zero of $U$. (iii) Write $K_i+U_i+W_{nc}=K_f+U_f$. (iv) Solve. Energy methods give *speeds* directly; use forces for tensions, normal forces and accelerations.

**Examples of the exchange.** A pendulum bob has maximum $K$ at the bottom and $K=0$ at the extremes; a bouncing ball converts $K\to$ elastic energy of the ball $\to K$; a roller coaster converts height to speed, independent of the track shape (frictionless). The **speed at a given height depends only on the drop in height**: $v=\sqrt{2g\Delta h}$.

**Energy and the law of conservation.** In the broadest sense, total energy (including thermal, chemical, nuclear, etc.) is conserved in an isolated system; "loss" of mechanical energy means conversion to other forms. The conservation law traces to the time-invariance of the laws of physics (Noether's theorem), a deep result met in advanced mechanics.

## 7. Power
**Power** is the rate of doing work (or transferring energy).

$$P_{avg}=\frac{\Delta W}{\Delta t},\qquad P=\frac{dW}{dt}=\vec F\cdot\vec v.$$

Derivation: $dW=\vec F\cdot d\vec r$ and $d\vec r=\vec v\,dt$. The SI unit is the **watt**: $1\ \text{W}=1\ \text{J/s}$. Others: $1\ \text{hp}=746$ W; $1\ \text{kWh}=3.6\times10^6$ J (a unit of energy, not power).

**Efficiency** $\eta=P_{out}/P_{in}\le1$ ($=W_{useful}/E_{input}$).

**Applications.** A car moving at constant speed on level ground needs engine power $P=F_{drag}v$; since air drag grows as $v^2$, the power required grows as $v^3$ (doubling the speed needs $8\times$ the power). Climbing a slope at speed $v$ adds $mgv\sin\theta$. A constant-power engine accelerates the car with $F=P/v$, decreasing with speed (problem in Example 10).

## 8. Equilibrium and Potential-Energy Curves
A graph of $U(x)$ is a "landscape" for a particle in 1-D, and the force is minus the slope.

![Potential energy curve with equilibrium points and turning points](assets/ch008-potential-well.svg)

**Equilibrium** occurs where $F=-dU/dx=0$, i.e. where the $U$-curve has zero slope:

| Condition | Type | Behaviour |
|---|---|---|
| $U'=0,\ U''>0$ | stable (minimum) | small displacement gives a restoring force |
| $U'=0,\ U''<0$ | unstable (maximum) | small displacement grows |
| $U'=0,\ U''=0$ (flat) | neutral | no net force nearby (e.g. ball on flat table) |

**Turning points** are where $E=U(x)$, so that $K=E-U=0$. Motion is allowed only where $E\ge U$ (the **classically allowed region**), and the particle bounces between turning points if it is in a potential well ("bound" motion). If $E$ exceeds all barriers on one side, the particle escapes to infinity ("unbound").

**Speed from the curve.** $v(x)=\sqrt{2[E-U(x)]/m}$: fastest at the bottom of the well.

**Small oscillations.** Near a stable equilibrium $x_0$, Taylor expansion gives $U(x)\approx U(x_0)+\tfrac12U''(x_0)(x-x_0)^2$, so $F\approx-U''(x_0)(x-x_0)$: a spring with effective stiffness $k_{eff}=U''(x_0)$ and angular frequency $\omega=\sqrt{U''(x_0)/m}$ (see [Chapter 14](014-shm.md)). This is why *almost every* stable oscillation behaves like a spring for small amplitudes.

### Escape speed
The least launch speed from radius $R$ for which the particle reaches $r\to\infty$ with zero speed: $E=0$, so $\tfrac12mv_e^2-GMm/R=0$:

$$v_e=\sqrt{\frac{2GM}{R}}=\sqrt{2gR}.$$

For Earth: $v_e=\sqrt{2\times9.8\times6.37\times10^6}\ \text{m/s}=1.12\times10^4$ m/s ($11.2$ km/s). See [Chapter 12](012-gravitation.md).

### Molecular potentials
The interaction of two neutral atoms is well described by $U(r)=U_0[(a/r)^{12}-2(a/r)^6]$ (Lennard-Jones). Its minimum, at $r=a$, represents the equilibrium bond length; the depth $U_0$ is the bond energy. The steep repulsion at small $r$ is due to overlap of electron clouds; the weak attraction at larger $r$ is due to van der Waals forces.

---

## Worked Examples

### Example 1 — Pulling at an angle

**Given:**
- $d = 20$ m, $F = 50$ N at $30^\circ$ above the horizontal
- Friction $f = 20$ N

**Find:** the work done by the person, by friction, and the net work.

**Solution:**

**Step 1 — Work by the rope.** Only the component along the displacement counts.

$$W_{\text{rope}} = Fd\cos30^\circ = 50(20)(0.866) = 866\ \text{J}$$

**Step 2 — Work by friction.** Friction is antiparallel to $\vec d$.

$$W_f = -fd = -20(20) = -400\ \text{J}$$

**Step 3 — Normal force and weight.** Both are perpendicular to the displacement.

$$W_N = W_g = 0$$

**Step 4 — Net work.**

$$W_{\text{net}} = 866 - 400 = 466\ \text{J} = \Delta K$$

**Check:** the sled gains kinetic energy since $W_{\text{net}} > 0$ ✓.

**Answer:** $W_{\text{rope}} = 866$ J, $W_f = -400$ J, $W_{\text{net}} = 466$ J.

### Example 2 — Variable force (calculus)

**Given:**
- $F = 3x^2 + 2x$ (N, $x$ in m)
- $x$ from $1$ m to $4$ m

**Find:** the work done.

**Solution:**

**Step 1 — Integrate the force.**

$$W = \int_1^4(3x^2 + 2x)\,dx = \left[x^3 + x^2\right]_1^4$$

**Step 2 — Evaluate.**

$$W = (64 + 16) - (1 + 1) = 78\ \text{J}$$

**Check:** at $x = 1$, $F = 5$ N; at $x = 4$, $F = 56$ N. An average force of about $26$ N over $3$ m gives $78$ J ✓.

**Answer:** $W = 78$ J.

### Example 3 — Spring work

**Given:**
- $k = 200$ N/m
- Stretched from $x_1 = 0.10$ m to $x_2 = 0.15$ m

**Find:** the work done by the applied force.

**Solution:**

**Step 1 — Change in spring energy.**

$$W = \tfrac12k\left(x_2^2 - x_1^2\right)$$

**Step 2 — Substitute.**

$$W = 100(0.0225 - 0.0100) = 1.25\ \text{J}$$

**Answer:** $W = 1.25$ J.

### Example 4 — Work–energy and braking

**Given:**
- $m = 1200$ kg
- Case 1: speeds up from $20$ m/s to $30$ m/s
- Case 2: a $6000$ N braking force stops it from $25$ m/s

**Find:** the work by the engine force in case 1, and the stopping distance in case 2.

**Solution:**

**Step 1 — Case 1: work–energy theorem.**

$$W = \tfrac12m\left(v_2^2 - v_1^2\right) = 600(900 - 400) = 3.0\times10^5\ \text{J}$$

**Step 2 — Case 2: braking work equals the kinetic energy lost.**

$$Fd = \tfrac12mv^2$$

**Step 3 — Solve for the distance.**

$$d = \frac{600(625)}{6000} = 62.5\ \text{m}$$

**Check:** braking from $50$ m/s would need $4\times$ the distance, i.e. $250$ m ✓.

**Answer:** $W = 3.0\times10^5$ J; $d = 62.5$ m.

### Example 5 — Path independence

**Given:**
- $m = 5.0$ kg raised $h = 2.0$ m
- Path 1: lifted vertically
- Path 2: slid slowly up a frictionless $30^\circ$ ramp of length $4.0$ m

**Find:** compare the work on the two paths.

**Solution:**

**Step 1 — Work by gravity.** It is the same on both paths.

$$W_g = -mgh = -98\ \text{J}$$

**Step 2 — Applied work.** There is no change in $K$ (slow motion), so the applied work cancels gravity.

$$W_{\text{applied}} = +98\ \text{J}$$

**Step 3 — Ramp path.** The force needed is only

$$F = mg\sin30^\circ = 24.5\ \text{N}$$

but it acts over $4.0$ m:

$$W = 24.5(4.0) = 98\ \text{J}\ ✓$$

**Check:** the ramp reduces the *force*, not the *work* (the idea of a machine) ✓.

**Answer:** $W_{\text{applied}} = 98$ J on both paths.

### Example 6 — Pendulum

**Given:**
- $L = 1.5$ m
- Released from rest at $60^\circ$ from the vertical

**Find:** the speed at the lowest point.

**Solution:**

**Step 1 — Height drop.**

$$h = L(1 - \cos60^\circ) = 0.75\ \text{m}$$

**Step 2 — Energy conservation.** Tension does no work because it is perpendicular to the motion.

$$v = \sqrt{2gh} = \sqrt{2(9.8)(0.75)} = \sqrt{14.7} = 3.83\ \text{m/s}$$

**Answer:** $v = 3.83$ m/s.

### Example 7 — Block with friction on an incline and flat

**Given:**
- $m = 2.0$ kg, starts from rest
- $5.0$ m long $37^\circ$ incline, then a horizontal floor
- $\mu_k = 0.25$ on both

**Find:** the speed at the bottom and how far it slides on the floor.

**Solution:**

**Step 1 — Height of the incline.**

$$h = 5.0\sin37^\circ = 3.01\ \text{m}$$

**Step 2 — Friction work on the slope.**

$$f = \mu mg\cos37^\circ = 0.25(19.6)(0.799) = 3.91\ \text{N}$$

$$W_f = -3.91(5.0) = -19.6\ \text{J}$$

**Step 3 — Speed at the bottom.**

$$\tfrac12mv^2 = mgh + W_f = 59.0 - 19.6 = 39.4\ \text{J}$$

$$v = \sqrt{39.4} = 6.28\ \text{m/s}$$

**Step 4 — Distance on the floor.**

$$f = \mu mg = 4.9\ \text{N}$$

$$d = \frac{39.4}{4.9} = 8.04\ \text{m}$$

**Check:** all the original $59.0$ J has gone to heat.

$$19.6 + 4.9(8.04) = 59.0\ \text{J}\ ✓$$

**Answer:** $v = 6.28$ m/s, $d = 8.04$ m.

### Example 8 — Spring launch

**Given:**
- $m = 0.20$ kg
- $k = 800$ N/m, compressed $x = 0.10$ m, vertical spring

**Find:** the height above the release point that the ball reaches.

**Solution:**

**Step 1 — Stored spring energy.**

$$\tfrac12kx^2 = \tfrac12(800)(0.010) = 4.0\ \text{J}$$

**Step 2 — Convert to gravitational energy.** The ball is at rest at both ends, and $H$ is measured from the release position.

$$mgH = 4.0\ \text{J}$$

**Step 3 — Solve for $H$.**

$$H = \frac{4.0}{0.20(9.8)} = 2.04\ \text{m}$$

**Answer:** $H = 2.04$ m.

### Example 9 — Power on a hill

**Given:**
- $m = 1500$ kg, $v = 20$ m/s (steady)
- $5^\circ$ hill, resistive force $500$ N

**Find:** the engine power.

**Solution:**

**Step 1 — Driving force.** At constant speed it balances resistance plus the weight component.

$$F = 500 + mg\sin5^\circ = 500 + 1500(9.8)(0.0872) = 500 + 1281 = 1781\ \text{N}$$

**Step 2 — Power.**

$$P = Fv = 1781(20) = 3.56\times10^4\ \text{W} = 35.6\ \text{kW}\ (\approx48\ \text{hp})$$

**Answer:** $P = 35.6$ kW.

### Example 10 — Constant-power start (calculus)

**Given:**
- $m = 1000$ kg, from rest
- $P = 40$ kW (constant), no resistance

**Find:** $v(t)$, $v$ at $t = 10$ s, and the distance covered.

**Solution:**

**Step 1 — Power equals the rate of change of kinetic energy.**

$$P = \frac{d}{dt}\left(\tfrac12mv^2\right) = 40000\ \text{W}\ \Rightarrow\ \tfrac12mv^2 = Pt$$

**Step 2 — Speed as a function of time.**

$$v = \sqrt{\frac{2Pt}{m}} = \sqrt{80t}\ \ \text{(SI)}$$

**Step 3 — Speed at 10 s.**

$$v = \sqrt{800} = 28.3\ \text{m/s}$$

**Step 4 — Distance.**

$$x = \int_0^{10}\sqrt{80t}\,dt = \sqrt{80}\cdot\tfrac23t^{3/2}$$

$$x = 8.944\times\tfrac23\times31.62 = 188.6\ \text{m}$$

**Check:** the average speed is $188.6/10 = 18.9$ m/s, which is $\tfrac23$ of the final speed (for constant acceleration it would be $\tfrac12$). The car accelerates hardest at the start, since $F = P/v$ is large at low speed ✓.

**Answer:** $v = \sqrt{80t}$ m/s, $v(10\ \text{s}) = 28.3$ m/s, $x = 188.6$ m.

### Example 11 — Equilibrium from $U(x)$

**Given:**
- $U(x) = \tfrac13x^3 - 4x$ (J, $x$ in m)
- A particle with $E = 0$ in the well

**Find:** the equilibria and their stability, and the turning points.

**Solution:**

**Step 1 — Force.**

$$F = -U' = -(x^2 - 4)$$

**Step 2 — Equilibria.**

$$F = 0\ \Rightarrow\ x = \pm2\ \text{m}$$

**Step 3 — Stability.** Use $U'' = 2x$.

- $x = +2$ m: $U'' = 4 > 0$, **stable**, $U = -5.33$ J.
- $x = -2$ m: $U'' = -4 < 0$, **unstable**, $U = +5.33$ J.

**Step 4 — Turning points for $E = 0$.**

$$\tfrac13x^3 - 4x = 0\ \Rightarrow\ x = 0\ \text{or}\ x^2 = 12\ \Rightarrow\ x = \pm3.46\ \text{m}$$

In the well, motion is between $x = 0$ and $x = 3.46$ m.

**Step 5 — Small oscillations about $x = 2$.**

$$\omega = \sqrt{\frac{U''}{m}} = \sqrt{\frac{4}{m}}$$

**Answer:** stable at $x = +2$ m, unstable at $x = -2$ m; turning points $x = 0$ and $3.46$ m.

### Example 12 — Escape speed

**Given:**
- $M = 7.35\times10^{22}$ kg
- $R = 1.74\times10^6$ m
- $G = 6.67\times10^{-11}$ N·m²/kg²

**Find:** the escape speed from the Moon.

**Solution:**

**Step 1 — Escape condition.** The total energy is zero.

$$v_e = \sqrt{\frac{2GM}{R}}$$

**Step 2 — Substitute.**

$$v_e = \sqrt{\frac{2(6.67\times10^{-11})(7.35\times10^{22})}{1.74\times10^6}} = 2.37\times10^3\ \text{m/s}$$

**Check:** this is much smaller than Earth's $11.2$ km/s, consistent with the Moon's weaker gravity; this is why the Moon retains virtually no atmosphere ✓.

**Answer:** $v_e = 2.37\times10^3$ m/s.

### Example 13 — Is the force conservative?

**Given:**
- $\vec F = (y,\ x)$
- $\vec F = (-y,\ x)$

**Find:** which force is conservative.

**Solution:**

**Step 1 — Test $\vec F = (y,\ x)$.**

$$\frac{\partial F_x}{\partial y} = 1 = \frac{\partial F_y}{\partial x}$$

It is conservative, with potential

$$U = -xy$$

Check: $-\partial U/\partial x = y$ ✓.

**Step 2 — Test $\vec F = (-y,\ x)$.**

$$\frac{\partial F_x}{\partial y} = -1 \ne \frac{\partial F_y}{\partial x} = +1$$

It is non-conservative: it circulates (a swirl).

**Step 3 — Work around a unit circle.**

$$\oint\vec F\cdot d\vec r = 2\pi \ne 0$$

**Answer:** $(y,\ x)$ is conservative with $U = -xy$; $(-y,\ x)$ is not.

---

## Common Mistakes
- Using $W=Fd$ when the force is not parallel to $d$; always include $\cos\theta$.
- Forgetting the sign: friction and gravity (going up) do *negative* work.
- Double counting: including both $W_g$ and $U_g$ in the same energy equation.
- Taking $K=\tfrac12mv^2$ with $v$ of the wrong frame, or treating $\Delta K$ as $\tfrac12m(\Delta v)^2$.
- Applying conservation of mechanical energy when friction or a motor does work.
- Using $mgh$ for large distances (use $-GMm/r$), or using $U=\tfrac12kx^2$ with $x$ measured from the wrong reference.
- Confusing power with energy (kWh is energy), or using $P=Fv$ with $F$ not parallel to $v$ (use $\vec F\cdot\vec v$).
- Thinking a lower $U$ always means lower force; the force is the *slope* of $U$.
- Claiming that holding an object does work on it.
- Treating the centripetal force or the normal force as doing work in circular motion on a fixed surface.

---

## Practice Sets

### Level A — Basic
1. A $20$ N force pushes a crate $5.0$ m in its own direction. Find the work.
2. A $40$ N force acts at $60^\circ$ to the displacement of $10$ m. Find the work.
3. How much work is done lifting a $3.0$ kg box $2.0$ m at constant speed?
4. Find the kinetic energy of a $1000$ kg car moving at $72$ km/h.
5. A spring with $k=500$ N/m is stretched $0.20$ m. Find the stored energy.
6. A $2.0$ kg stone is dropped from $5.0$ m. Find its speed on impact.
7. How much work changes a $4.0$ kg body's speed from $5.0$ m/s to $10$ m/s?
8. A motor lifts a $100$ kg load $10$ m in $20$ s at constant speed. Find the power.
9. An engine delivering $15$ kW drives a vehicle at $25$ m/s. Find the driving force.
10. A motor takes $2000$ W and delivers $1500$ W of mechanical power. Find the efficiency.
11. A $15$ N friction force acts over $8.0$ m. Find the work done by friction.
12. A $800$ W heater runs for $2.0$ hours. Find the energy in kWh and joules.

### Level B — Standard
1. A force $F=6x-x^2$ N acts from $x=0$ to $x=5$ m. Find the work.
2. Find the work to stretch a spring ($k=400$ N/m) from $0.05$ m to $0.15$ m.
3. A $3.0$ kg block slides $4.0$ m from rest down a $30^\circ$ incline with $\mu_k=0.20$. Find its final speed.
4. A $20$ g bullet at $300$ m/s stops in $0.12$ m of wood. Find the average force.
5. A ball is thrown at $15$ m/s (in any direction) from a $25$ m cliff. Find its speed on reaching the ground (ignore drag).
6. A $0.50$ kg pendulum bob on a $1.0$ m string is released from the horizontal. Find its speed and the tension at the bottom.
7. A car's drag force is $0.60v^2$ (N, $v$ in m/s). What top speed does a $30$ kW engine give (level road, ignore other resistance)?
8. Water falls $50$ m at $1000$ kg/s through a turbine of efficiency $80\%$. Find the electrical power.
9. For $U(x)=\tfrac14x^4-\tfrac12x^2$ (J, m), find the equilibrium points and classify them.
10. A $2.0$ kg block on a frictionless table moving at $3.0$ m/s compresses a spring ($k=300$ N/m). Find the maximum compression.
11. A $500$ kg roller-coaster car passes the top of a $30$ m hill at $2.0$ m/s. Find its speed at a point $5.0$ m above the ground (frictionless).
12. Find the escape speed from the Moon ($M=7.35\times10^{22}$ kg, $R=1.74\times10^6$ m), $G=6.67\times10^{-11}$ N·m²/kg².

### Level C — Challenge
1. A uniform chain of length $L$ and mass $m$ lies on a smooth horizontal table with a length $\ell_0$ hanging over the edge at rest. It is released. Find its speed when the last link leaves the table.
2. A uniform chain of mass $m$ and length $L$ lies coiled on a table; one end is lifted slowly until the chain hangs vertically with its lower end just off the table. How much work is done?
3. Two atoms interact via $U(r)=U_0[(a/r)^{12}-2(a/r)^6]$. Find the equilibrium separation, the force constant $U''$ there, and the angular frequency of small oscillations of a relative mass (reduced mass $\mu$).
4. Show that $\vec F=(2xy,\ x^2)$ is conservative, find $U$, and compute the work from $(0,0)$ to $(1,2)$.
5. For a circular orbit of radius $r$ around mass $M$, show $K=-E=-U/2$. Find the minimum energy needed to raise a satellite of mass $m$ from rest on Earth's surface (ignoring rotation) to a circular orbit of radius $2R$.
6. A block of mass $m$ is dropped from a height $h$ above a vertical light spring of constant $k$ (measured from the top of the uncompressed spring). Find the maximum compression.
7. A block on a rough horizontal surface ($\mu_k$) is attached to a spring ($k$), stretched by $x_0$ and released from rest. Show the amplitude decreases by $2\mu_kmg/k$ each half-cycle, and find how many half-cycles occur if $x_0=10.0\,\mu_kmg/k$ (assume the final stop is by friction when $|x|\le\mu_smg/k$ with $\mu_s=\mu_k$).
8. A block of mass $m$ is pulled slowly up a rough hill of arbitrary smooth shape (coefficient $\mu$) by a force always tangent to the path. Show that the work done is $mgh+\mu mg\,x_h$ where $h$ is the height gained and $x_h$ the horizontal distance. Evaluate for $m=10$ kg, $h=5.0$ m, $x_h=40$ m, $\mu=0.20$.

---

## Chapter Summary
- Work: $W=\vec F\cdot\vec d$; for variable force $W=\int\vec F\cdot d\vec r$, the area under $F$–$x$.
- Work–energy theorem: $W_{net}=\Delta K$ with $K=\tfrac12mv^2$ (Newton's second law integrated over distance).
- Conservative force: path-independent work, $\oint\vec F\cdot d\vec r=0$; $\Delta U=-W_{cons}$, $\vec F=-\nabla U$.
- $U_g=mgy$, $U_s=\tfrac12kx^2$, $U=-GMm/r$ (zero at infinity).
- $E=K+U$ is conserved if only conservative forces do work; in general $W_{nc}=\Delta E$; friction produces heat $f_kd$.
- Power: $P=dW/dt=\vec F\cdot\vec v$; efficiency $\eta=P_{out}/P_{in}$.
- $U(x)$ curves: equilibrium at $U'=0$; stable if $U''>0$; turning points at $E=U$; small oscillations $\omega=\sqrt{U''/m}$.
- Escape speed $v_e=\sqrt{2GM/R}$.

## Formula Sheet
| Quantity | Equation | Symbols |
|---|---|---|
| Work (constant force) | $W=Fd\cos\theta=\vec F\cdot\vec d$ | $\theta$ between $\vec F$, $\vec d$ |
| Work (variable) | $W=\int F\,dx$ | |
| Spring force / energy | $F=-kx$, $U=\tfrac12kx^2$ | $k$ stiffness |
| Kinetic energy | $K=\tfrac12mv^2$ | |
| Work–energy theorem | $W_{net}=\Delta K$ | |
| Gravity (surface) | $U=mgh$ | |
| Gravity (general) | $U=-GMm/r$ | $G=6.67\times10^{-11}$ |
| Force from $U$ | $F_x=-dU/dx$, $\vec F=-\nabla U$ | |
| Energy conservation | $K_i+U_i+W_{nc}=K_f+U_f$ | |
| Heat from friction | $Q=f_kd$ | |
| Power | $P=dW/dt=\vec F\cdot\vec v$ | W |
| Efficiency | $\eta=P_{out}/P_{in}$ | |
| Equilibrium | $U'=0$; stable if $U''>0$ | |
| Small oscillation | $\omega=\sqrt{U''(x_0)/m}$ | |
| Escape speed | $v_e=\sqrt{2GM/R}$ | |

## Answer Key

### Level A
- **A1.** $100$ J
- **A2.** $200$ J
- **A3.** $58.8$ J
- **A4.** $2.0\times10^5$ J ($v = 20$ m/s)
- **A5.** $10$ J
- **A6.** $9.9$ m/s
- **A7.** $150$ J
- **A8.** $490$ W
- **A9.** $600$ N
- **A10.** $75\%$
- **A11.** $-120$ J
- **A12.** $1.6$ kWh $= 5.76\times10^6$ J

### Level B
- **B1.** $\displaystyle\int_0^5(6x - x^2)\,dx = 75 - 41.7 = 33.3$ J
- **B2.** $\tfrac12(400)(0.0225 - 0.0025) = 4.0$ J
- **B3.** $v = 5.06$ m/s
  - $a = g(\sin30^\circ - 0.20\cos30^\circ) = 3.20$ m/s².
  - $v = \sqrt{2(3.20)(4.0)} = 5.06$ m/s.
- **B4.** $F = \tfrac12mv^2/d = 900/0.12 = 7500$ N
- **B5.** $v = \sqrt{15^2 + 2(9.8)(25)} = 26.7$ m/s
- **B6.** $v = \sqrt{2gL} = 4.43$ m/s; $T = 3mg = 14.7$ N
- **B7.** $v = 36.8$ m/s
  - $P = 0.60v^3$.
  - $v = (30000/0.60)^{1/3} = 36.8$ m/s.
- **B8.** $0.80(1000)(9.8)(50) = 3.92\times10^5$ W $= 392$ kW
- **B9.** Equilibria at $x = 0, \pm1$.
  - $U' = x^3 - x = 0$.
  - $U'' = 3x^2 - 1$: $x = 0$ unstable ($-1$); $x = \pm1$ stable ($+2$).
- **B10.** $x = v\sqrt{m/k} = 3.0\sqrt{2.0/300} = 0.245$ m
- **B11.** $v = \sqrt{4.0 + 2(9.8)(25)} = 22.2$ m/s
- **B12.** $2.37\times10^3$ m/s

### Level C
- **C1.** $v = \sqrt{g(L^2 - \ell_0^2)/L}$
  - Energy: $\tfrac12mv^2 = \dfrac{mg}{2L}(L^2 - \ell_0^2)$.
  - The centre of mass of the hanging part drops from $\ell_0/2$ to $L/2$ below the table.
- **C2.** $W = \Delta U = mgL/2$
  - The centre of mass rises $L/2$.
- **C3.** $r = a$; $U(a) = -U_0$; $U''(a) = 72U_0/a^2$; $\omega = \sqrt{72U_0/(\mu a^2)}$
  - $dU/dr = 0$ gives $r = a$.
- **C4.** $U = -x^2y$; $W = 2$ J
  - $\partial F_x/\partial y = 2x = \partial F_y/\partial x$ ✓.
  - $W = -\Delta U = +x^2y\big|_{(1,2)} = 2$ J.
- **C5.** $K = GMm/2r$, $U = -2K$, $E = -K$; $\Delta E = \tfrac34mgR$
  - From $mv^2/r = GMm/r^2$: $K = GMm/2r$.
  - Initial $E = -GMm/R$; final $E = -GMm/4R$.
  - $\Delta E = \tfrac34GMm/R = \tfrac34mgR$ (for $m = 1$ kg: $4.7\times10^7$ J).
- **C6.** $x = \dfrac{mg + \sqrt{m^2g^2 + 2kmgh}}{k}$
  - Energy: $mg(h + x) = \tfrac12kx^2$.
- **C7.** The block stops after $5$ half-cycles at the origin.
  - $\tfrac12kx_0^2 - \tfrac12kx_1^2 = \mu_kmg(x_0 + x_1)$, so $x_0 - x_1 = 2\mu_kmg/k$.
  - With $x_0 = 10\,\mu_kmg/k$ the amplitudes are $10, 8, 6, 4, 2, 0$ (units of $\mu_kmg/k$).
- **C8.** $W = 1274$ J
  - $dW_f = \mu N\,ds$ with $N = mg\cos\theta$ (slow motion) and $ds\cos\theta = dx$, so $W_f = \mu mgx_h$.
  - $W = mgh + \mu mgx_h = 10(9.8)(5.0) + 0.20(10)(9.8)(40) = 490 + 784 = 1274$ J.
