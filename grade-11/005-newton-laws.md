# Chapter 5 — Newton's Laws of Motion
*Grade 11*

## Learning Goals
By the end of this chapter you will be able to:
- State Newton's three laws precisely and explain the role of inertia, force and interaction pairs.
- Distinguish contact forces (normal, tension, friction) from long-range forces (gravity) and identify them in a situation.
- Draw correct free-body diagrams and choose coordinate axes that simplify the problem.
- Write $\sum\vec F = m\vec a$ component by component and solve for accelerations and forces.
- Analyse strings, pulleys, the Atwood machine, connected bodies and blocks on inclines, using constraint relations.
- Explain apparent weight in an accelerating elevator.
- Use the momentum form $\vec F = d\vec p/dt$ and apply it to impulse and to simple variable-mass systems (rocket thrust, conveyor belt).
- Distinguish inertial from non-inertial frames and use pseudo (fictitious) forces correctly.
- Solve problems with time- or velocity-dependent forces by integration.

## Key Terms
**inertia**, **force**, **net force**, **Newton's first, second and third laws**, **inertial frame**, **mass**, **weight**, **normal force**, **tension**, **free-body diagram**, **action–reaction pair**, **constraint**, **Atwood machine**, **apparent weight**, **linear momentum**, **impulse**, **thrust**, **non-inertial frame**, **pseudo force**.

---

## 1. Force, Inertia and the First Law

Before Galileo, it was believed that a force is needed to keep a body moving. Galileo's thought experiment (a ball rolling down one incline and up another rises to nearly the same height, however gentle the second slope) led to the opposite view: *a body continues to move at constant velocity unless something acts on it.* Friction and air resistance are the "somethings" that make everyday objects stop.

**Newton's first law (law of inertia).** Every body continues in its state of rest, or of uniform motion in a straight line, unless acted on by a net external force.

- **Inertia** is the tendency of a body to resist a change of its velocity. Its measure is the (inertial) **mass** $m$, a scalar in kilograms.
- The law defines **inertial frames**: frames in which a body with no force on it moves with constant velocity. Any frame moving with constant velocity relative to an inertial frame is also inertial. The Earth's surface is, for most purposes, a good approximation (see Section 9).
- "No net force" does **not** mean "no forces": a book at rest on a table has gravity and the normal force acting, which cancel.

### Force as a vector
A **force** is an interaction that can change the state of motion of a body (or deform it). It is a vector with magnitude (SI unit: newton, $1\ \text{N} = 1\ \text{kg·m/s}^2$) and direction. Forces obey the **superposition principle**: several forces on one body act as their vector sum, the **net force**
$$\vec F_{\text{net}} = \sum_i\vec F_i .$$

## 2. The Second Law

**Newton's second law.** The acceleration of a body is directly proportional to the net force on it and inversely proportional to its mass, and has the direction of the net force:
$$\boxed{\sum\vec F = m\vec a}$$
In components, $\sum F_x = ma_x$, $\sum F_y = ma_y$, $\sum F_z = ma_z$.

Remarks:
- The law holds for the **net** force on one chosen body (the "system"). Forces that the body exerts on others do not appear.
- It is valid in inertial frames, and for speeds much less than $c$ and constant mass. The more general form is $\vec F = d\vec p/dt$ (Section 8).
- Mass is a property of the body; **weight** $W = mg$ is the gravitational force on it and depends on location. An astronaut has the same mass on the Moon but one sixth of the weight.
- Mass and acceleration: if $F$ is doubled, $a$ doubles; if $m$ is doubled, $a$ halves. One newton accelerates a 1 kg mass at 1 m/s².

**Equilibrium.** If $\sum\vec F = 0$, then $\vec a = 0$: the body is at rest or in uniform motion. Static equilibrium problems are used to find unknown forces (tensions in cables, etc.).

### Types of forces
| Force | Origin | Direction |
|---|---|---|
| Weight $\vec W = m\vec g$ | gravitational attraction by the Earth | toward Earth's centre |
| Normal force $\vec N$ | a surface pressing back (contact) | perpendicular to the surface |
| Tension $\vec T$ | pulling by a rope, string or rod | along the rope, away from the body |
| Friction $\vec f$ | rough surfaces in contact ([Chapter 6](006-friction-applications.md)) | along the surface, opposing relative slipping |
| Spring force | stretched or compressed spring ($F = -kx$, [Chapter 14](014-shm.md)) | toward the natural length |
| Electromagnetic | charges and currents | see Grade 12 |

At the microscopic level all contact forces are electromagnetic. A rope or table is a very stiff spring: it deforms by a negligible amount, producing whatever force is needed to prevent further deformation.

## 3. The Third Law

**Newton's third law.** When body A exerts a force on body B, then B exerts on A a force equal in magnitude and opposite in direction:
$$\vec F_{AB} = -\vec F_{BA}.$$

Essential points:
1. The two forces act on **different bodies**, so they never cancel in a single free-body diagram.
2. They are the **same kind** of force, and appear and vanish together (a gravitational pair, a contact pair).
3. The law holds regardless of whether the bodies accelerate.

*Example of a common confusion.* A book on a table: the weight (Earth pulls book) and the normal force (table pushes book) are **not** a third-law pair: they act on the same body, and are of different types. The third-law partner of the book's weight is the pull of the book on the Earth; the partner of the table's push on the book is the book's push on the table.

*Why can a horse pull a cart?* If the cart pulls back on the horse with an equal force, why does the system move? The two forces act on different bodies. The horse accelerates because the ground pushes forward on its hooves (a friction force) with more than the cart pulls back. The motion of each body is decided by the forces on *that* body.

## 4. Free-Body Diagrams and Problem-Solving Method

A **free-body diagram** (FBD) shows one body, isolated, with *only the forces acting on it* drawn as arrows from the body (or from a dot representing it).

![Free-body diagram of a block](assets/ch005-fbd.svg)

**Method.**
1. Choose the body (or bodies) to analyse. For connected bodies draw a separate FBD for each.
2. Draw all forces **on** the body: weight; every contact force (normal, tension, friction); applied forces. Do not draw forces the body exerts on others, and do not draw $m\vec a$ as a force.
3. Pick axes. Place one along the direction of the (expected) acceleration; on an incline, along and perpendicular to the surface.
4. Resolve forces into components and write $\sum F = ma$ for each axis.
5. Add **constraint equations** (for example, "the rope is inextensible, so the two blocks have the same acceleration magnitude").
6. Solve algebraically first, substitute numbers last, and check the units and limiting cases.

### 4.1 The normal force
The normal force is not always equal to $mg$: it adjusts to prevent penetration into the surface. On a horizontal surface with a vertical applied force $F_y$: $N = mg - F_y$ (if $F_y$ is upward). On an incline at angle $\theta$ with no other perpendicular force, $N = mg\cos\theta$.

### 4.2 Ideal strings and pulleys
We idealise a rope as **massless and inextensible**, and a pulley as **massless and frictionless**. Then:
- The tension is the same at all points of a rope that passes over such a pulley, so a pulley changes the direction of a force without changing its magnitude.
- The two ends have accelerations of the same magnitude (inextensibility).
- A massless rope with a net force on it would have infinite acceleration, so the net force on any massless element must be zero: the tension is the same at both ends of a massless rope that is straight.
- Real ropes of mass $\mu$ per length need $T$ to vary along their length (Problem B10).

## 5. Connected Bodies, Atwood Machine and Inclines

### 5.1 Blocks in contact
Two blocks $m_1$ and $m_2$ on a smooth surface, pushed by a force $F$ on $m_1$: the common acceleration is $a = F/(m_1 + m_2)$, and the contact force on $m_2$ is $N_{12} = m_2a = \dfrac{m_2}{m_1 + m_2}F$. The contact force is less than $F$ since it only needs to accelerate $m_2$.

### 5.2 Atwood machine
Two masses $m_1 > m_2$ hang from a rope over a fixed pulley.

![Atwood machine](assets/ch005-atwood.svg)

For $m_1$ (positive downward): $m_1g - T = m_1a$. For $m_2$ (positive upward): $T - m_2g = m_2a$. Adding,
$$a = \frac{m_1 - m_2}{m_1 + m_2}g,\qquad T = \frac{2m_1m_2}{m_1 + m_2}g.$$
*Checks:* $m_1 = m_2$ gives $a = 0$ and $T = mg$ ✓. $m_2\to0$ gives $a\to g$ and $T\to0$ (free fall) ✓. $T$ is between $m_2g$ and $m_1g$ ✓. The reading of a scale holding the pulley is $2T < (m_1 + m_2)g$ whenever the masses accelerate.

### 5.3 Table and hanging mass
$m_1$ on a smooth horizontal table, joined by a rope over a pulley at the edge to a hanging mass $m_2$: $T = m_1a$ and $m_2g - T = m_2a$, so
$$a = \frac{m_2}{m_1 + m_2}g,\qquad T = \frac{m_1m_2}{m_1 + m_2}g.$$

### 5.4 Block on an inclined plane
For a block of mass $m$ on a frictionless incline at angle $\theta$:

![Forces on a block on an incline](assets/ch005-incline-fbd.svg)

- Along the slope: $mg\sin\theta = ma\Rightarrow a = g\sin\theta$ (down the slope).
- Perpendicular to the slope: $N = mg\cos\theta$.

The acceleration does not depend on mass. For $\theta = 0$, $a = 0$; for $\theta = 90^\circ$, $a = g$ (free fall) ✓. With a rope to a hanging mass $m_2$ over a pulley at the top (positive when $m_2$ descends):
$$a = \frac{m_2 - m_1\sin\theta}{m_1 + m_2}g.$$

### 5.5 Movable pulleys and constraints
If a pulley itself moves, relate the accelerations by the **length of the rope**. For a massless movable pulley carrying a mass $M$ and supported by a rope passing under it, with the free end attached to $m$, the rope length gives $a_m = -2a_M$ (the free end moves twice as far), and the pulley's net force must vanish: $2T = Mg + Ma_M$ (see Problem C8). A systematic way: write the total length of the rope as a sum of vertical distances, set its time derivative to zero twice.

## 6. Apparent Weight in an Elevator

A person on a scale in an elevator accelerating with $a$ (upward positive). The scale reads the normal force $N$:
$$N - mg = ma\ \Rightarrow\ \boxed{N = m(g + a)}.$$

![Apparent weight in an elevator](assets/ch005-elevator.svg)

- Rest or constant velocity ($a = 0$): $N = mg$.
- Accelerating up (or decelerating while moving down): $N > mg$, you feel heavier.
- Accelerating down: $N = m(g - a) < mg$, you feel lighter.
- Free fall ($a = -g$): $N = 0$: **weightlessness**. Astronauts in orbit are in free fall around the Earth; they are not beyond gravity (g is $\approx 8.7$ m/s² at the altitude of the ISS).

Only the *acceleration* matters, not the velocity.

## 7. Impulse and the Momentum Form

The **linear momentum** is $\vec p = m\vec v$. Newton's own statement of the second law was
$$\vec F_{\text{net}} = \frac{d\vec p}{dt}.$$
For constant mass this reduces to $m\vec a$. The momentum form is more general (it holds for variable mass and, with the correct definition of $\vec p$, in relativity).

**Impulse.** Integrating, $\vec J = \int\vec F\,dt = \Delta\vec p$ (the **impulse–momentum theorem**). With a constant average force, $\vec J = \vec F_{\text{avg}}\Delta t$. A force acting briefly (a bat hitting a ball) can be large though the impulse is moderate. Increasing the stopping time (bending the knees when landing, an airbag) reduces the average force for the same $\Delta p$.

Impulse in more detail is the subject of [Chapter 9](009-momentum-collisions.md); the third law applied to two interacting bodies gives conservation of their total momentum there.

### 7.1 Variable-mass systems: a first look
When mass enters or leaves, apply $F = dp/dt$ with great care: choose a system with *fixed* identity of particles, and compute its momentum change.

**Rocket.** A rocket of mass $m$ ejects exhaust at a rate $\mu = -dm/dt$ with speed $u$ **relative to the rocket**. The exhaust gains momentum $\mu u$ per second backwards, so the rocket receives the forward thrust
$$F_{\text{thrust}} = u\mu = u\left\lvert\frac{dm}{dt}\right\rvert .$$
With gravity: $m\,dv/dt = u\mu - mg$. In free space ($g = 0$) with $m = m_0 - \mu t$ integration gives the **rocket equation**
$$v = u\ln\frac{m_0}{m}.$$
To get a speed larger than the exhaust speed you need a mass ratio above $e$; the exponential is why rockets are mostly fuel. (For the derivation of $v = u\ln(m_0/m)$ see Problem C3.)

**Conveyor belt.** Material is dropped onto a belt moving at a constant speed $v$ at a rate $\mu = dm/dt$. The material is accelerated from rest to $v$, so the belt must supply the force $F = v\,dm/dt = \mu v$ (Problem C7).

*Warning:* never apply $F = m\,dv/dt$ with the whole current mass of the system when the mass changes; use $dp/dt$ with a proper choice of system.

## 8. Non-inertial Frames and Pseudo Forces

Newton's laws hold only in inertial frames. What does an observer in an **accelerating frame** see? Suppose a frame $S'$ accelerates with acceleration $\vec A$ relative to an inertial frame $S$. A particle has $\vec a'= \vec a - \vec A$ in $S'$. Multiplying by $m$:
$$m\vec a' = \vec F - m\vec A .$$
The laws of motion keep their form in $S'$ if we add to the real forces a **pseudo (fictitious) force**
$$\boxed{\vec F_{\text{pseudo}} = -m\vec A}.$$
It points opposite to the frame's acceleration, is proportional to the mass (like gravity), and has *no* reaction partner: nothing exerts it. A force that appears only because we describe motion from an accelerated frame is not a real interaction.

![Pendulum in an accelerating car](assets/ch005-pseudo.svg)

**Everyday examples.**
- When a bus accelerates forward you feel pushed backward. In the ground frame nothing pushes you: your body tends to keep its velocity, while the bus is accelerated.
- In a lift accelerating up with $a$, objects behave as if gravity were $g + a$: the **effective gravity** is $\vec g_{\text{eff}} = \vec g - \vec A$. Experiments in an Atwood machine, a pendulum or a falling ball inside the lift are all described by replacing $g$ with $g_{\text{eff}}$ (Problem C1).
- A pendulum hanging in a car accelerating at $A$ tilts at $\tan\theta = A/g$, and its period is $2\pi\sqrt{L/g_{\text{eff}}}$ with $g_{\text{eff}} = \sqrt{g^2 + A^2}$.
- On a rotating frame there is the **centrifugal force** $m\omega^2r$ outward (see [Chapter 7](007-circular-motion.md)) and the Coriolis force.

**Choice of viewpoint.** Any problem can be solved in the inertial frame without any pseudo forces. Pseudo forces are a convenience: in the accelerated frame a body at rest is in equilibrium, and the problem is a statics problem.

## 9. Is the Earth an Inertial Frame?
The Earth rotates and orbits the Sun, so it is not exactly inertial. The centripetal acceleration at the equator from rotation is $\omega^2R = (7.29\times10^{-5})^2(6.37\times10^6)\ \text{m/s}^2 = 0.034$ m/s² — only 0.35% of $g$. That is why the measured $g$ is a little smaller at the equator than at the poles. The Coriolis effect matters for long-range projectiles and weather systems, but not for laboratory experiments.

## 10. Forces that Depend on Time or Velocity
When the force is not constant, $\vec a = \vec F/m$ becomes a differential equation, solved by integration (the calculus of [Chapter 3](003-kinematics-1d.md)):
- $F = F(t)$: $v = v_0 + \dfrac1m\int F\,dt$, $x = x_0 + \int v\,dt$.
- $F = F(x)$: use $v\,dv/dx = F/m$, i.e. $\tfrac12mv^2 = \int F\,dx + \text{const.}$ (the work–energy theorem, [Chapter 8](008-work-energy.md)).
- $F = F(v)$: for example linear drag $F = -kv$: $m\,dv/dt = -kv\Rightarrow v = v_0e^{-kt/m}$. The distance travelled before stopping is $mv_0/k$, finite although the time is infinite. With gravity, a falling body reaches a **terminal speed** $v_t = mg/k$ at which the drag balances the weight.

---

## Worked Examples

### Example 1 — Net force and acceleration

**Given:**
- $m = 2.0$ kg
- Forces: 6.0 N east and 8.0 N north

**Find:** the acceleration.

**Solution:**

**Step 1 — Combine the perpendicular forces.**

$$F_{\text{net}} = \sqrt{6^2 + 8^2} = 10\ \text{N}$$

$$\theta = \tan^{-1}\!\left(\frac{8}{6}\right) = 53.1^\circ\ \text{north of east}$$

**Step 2 — Apply the second law.**

$$a = \frac{F}{m} = \frac{10}{2.0} = 5.0\ \text{m/s}^2$$

**Check:** the acceleration has the direction of the net force ✓; units N/kg = m/s² ✓.

**Answer:** $a = 5.0$ m/s² at $53.1^\circ$ north of east.

### Example 2 — Weight versus mass

**Given:**
- $m = 70$ kg
- $g_E = 9.8$ m/s², $g_M = 1.62$ m/s²

**Find:** the weight on Earth and on the Moon.

**Solution:**

**Step 1 — Weight on Earth.**

$$W_E = mg_E = 70(9.8) = 686\ \text{N}$$

**Step 2 — Weight on the Moon.** The mass does not change, only $g$ does.

$$W_M = mg_M = 70(1.62) = 113\ \text{N}$$

**Check:** the ratio $1.62/9.8 \approx 1/6$ ✓.

**Answer:** $W_E = 686$ N, $W_M = 113$ N; the mass is still 70 kg.

### Example 3 — Apparent weight in an elevator

**Given:**
- $m = 70$ kg
- $a = 2.0$ m/s²

**Find:** the scale reading if the acceleration is (a) upward, (b) downward, (c) the cable breaks.

**Solution:**

**Step 1 — (a) Accelerating upward.** The scale reads $N = m(g + a)$.

$$N = 70(9.8 + 2.0) = 826\ \text{N}$$

**Step 2 — (b) Accelerating downward.**

$$N = m(g - a) = 70(9.8 - 2.0) = 546\ \text{N}$$

**Step 3 — (c) Free fall.** Now $a = g$ downward.

$$N = 0$$

**Check:** the rest reading $686$ N lies between the two readings ✓.

**Answer:** (a) 826 N, (b) 546 N, (c) 0.

### Example 4 — Atwood machine

**Given:**
- $m_1 = 5.0$ kg, $m_2 = 3.0$ kg

**Find:** the acceleration and the tension.

**Solution:**

**Step 1 — Acceleration.**

$$a = \frac{m_1 - m_2}{m_1 + m_2}\,g = \frac{5 - 3}{5 + 3}(9.8) = 2.45\ \text{m/s}^2$$

**Step 2 — Tension.**

$$T = \frac{2m_1m_2}{m_1 + m_2}\,g = \frac{2(5)(3)}{8}(9.8) = 36.75\ \text{N}$$

**Check:** from $m_2$,

$$T = m_2(g + a) = 3(12.25) = 36.75\ \text{N}\ ✓$$

From $m_1$,

$$T = m_1(g - a) = 5(7.35) = 36.75\ \text{N}\ ✓$$

**Answer:** $a = 2.45$ m/s², $T = 36.75$ N.

### Example 5 — Table and hanging mass

**Given:**
- $m_1 = 4.0$ kg on a smooth table
- $m_2 = 2.0$ kg hanging, joined by a string over a pulley

**Find:** the acceleration and the tension.

**Solution:**

**Step 1 — Acceleration.**

$$a = \frac{m_2}{m_1 + m_2}\,g = \frac{2.0}{6.0}(9.8) = 3.27\ \text{m/s}^2$$

**Step 2 — Tension.** Only $T$ accelerates the block on the table.

$$T = m_1a = 4.0(3.27) = 13.1\ \text{N}$$

**Check:** for the hanging block,

$$T = m_2(g - a) = 2(9.8 - 3.27) = 13.1\ \text{N}\ ✓$$

Also $T < m_2g = 19.6$ N ✓.

**Answer:** $a = 3.27$ m/s², $T = 13.1$ N.

### Example 6 — Frictionless incline

**Given:**
- $m = 2.0$ kg
- $\theta = 30^\circ$, frictionless

**Find:** the acceleration and the normal force.

**Solution:**

**Step 1 — Along the slope.**

$$a = g\sin30^\circ = 4.9\ \text{m/s}^2$$

**Step 2 — Perpendicular to the slope.**

$$N = mg\cos30^\circ = 2.0(9.8)(0.866) = 17.0\ \text{N}$$

**Check:** $N < mg = 19.6$ N ✓.

**Answer:** $a = 4.9$ m/s² down the slope, $N = 17.0$ N.

### Example 7 — Incline with a hanging mass

**Given:**
- $m_1 = 5.0$ kg on a $30^\circ$ frictionless incline
- $m_2 = 3.0$ kg hanging over a pulley at the top

**Find:** the acceleration and the tension.

**Solution:**

**Step 1 — Acceleration.** Take positive when $m_2$ descends.

$$a = \frac{m_2 - m_1\sin30^\circ}{m_1 + m_2}\,g = \frac{3 - 2.5}{8}(9.8) = 0.61\ \text{m/s}^2$$

The hanging block descends.

**Step 2 — Tension.**

$$T = m_2(g - a) = 3.0(9.8 - 0.6125) = 27.6\ \text{N}$$

**Check:** for $m_1$,

$$T - m_1g\sin30^\circ = 27.56 - 24.5 = 3.06 = 5(0.6125)\ \text{N}\ ✓$$

**Answer:** $a = 0.61$ m/s², $T = 27.6$ N.

### Example 8 — Three blocks pulled by a force

**Given:**
- Blocks of 2.0 kg, 3.0 kg and 5.0 kg on a smooth table, joined in a line by light strings
- A 50 N force pulls the 5.0 kg block

**Find:** the acceleration and the two tensions (string between 5 and 3 is $T_2$; between 3 and 2 is $T_1$).

**Solution:**

**Step 1 — Acceleration of the whole system.**

$$a = \frac{50}{2 + 3 + 5} = 5.0\ \text{m/s}^2$$

**Step 2 — Tension $T_2$.** This string pulls the 3.0 kg and 2.0 kg blocks.

$$T_2 = (3 + 2)(5.0) = 25\ \text{N}$$

**Step 3 — Tension $T_1$.** The last string pulls only the 2.0 kg block.

$$T_1 = 2(5.0) = 10\ \text{N}$$

**Check:** for the 5.0 kg block,

$$50 - 25 = 25 = 5(5.0)\ ✓$$

For the 3.0 kg block,

$$25 - 10 = 15 = 3(5.0)\ ✓$$

**Answer:** $a = 5.0$ m/s², $T_2 = 25$ N, $T_1 = 10$ N.

### Example 9 — Pendulum in an accelerating car

**Given:**
- $m = 0.50$ kg
- $A = 3.0$ m/s²

**Find:** the angle of the string to the vertical and the tension.

**Solution:**

**Step 1 — Equations in the car frame.**

$$T\cos\theta = mg$$

$$T\sin\theta = mA$$

**Step 2 — Angle.**

$$\tan\theta = \frac{A}{g} = \frac{3.0}{9.8}\ \Rightarrow\ \theta = 17.0^\circ$$

The bob is displaced backward.

**Step 3 — Tension.**

$$T = m\sqrt{g^2 + A^2} = 0.50(10.25) = 5.1\ \text{N}$$

**Check (ground frame):** the horizontal component of $T$ gives the acceleration.

$$\frac{T\sin\theta}{m} = 3.0\ \text{m/s}^2\ ✓$$

**Answer:** $\theta = 17.0^\circ$ (backward), $T = 5.1$ N.

### Example 10 — Elevator cable tension

**Given:**
- $m = 800$ kg
- $a = 1.5$ m/s² upward

**Find:** the cable tension.

**Solution:**

**Step 1 — Newton's second law.**

$$T - mg = ma$$

**Step 2 — Solve for $T$.**

$$T = m(g + a) = 800(9.8 + 1.5) = 9040\ \text{N}$$

**Check:** this is larger than the weight, $mg = 7840$ N ✓.

**Answer:** $T = 9040$ N.

### Example 11 — Rocket thrust

**Given:**
- $m = 1000$ kg
- $\lvert dm/dt\rvert = 10$ kg/s
- $u = 2000$ m/s relative to the rocket

**Find:** the thrust and the initial acceleration near the Earth.

**Solution:**

**Step 1 — Thrust.**

$$F = u\left\lvert\frac{dm}{dt}\right\rvert = 2000(10) = 2.0\times10^4\ \text{N}$$

**Step 2 — Initial acceleration.**

$$a = \frac{F}{m} - g = 20 - 9.8 = 10.2\ \text{m/s}^2$$

**Check:** thrust (20 kN) exceeds the weight (9.8 kN), so the rocket lifts off ✓.

**Answer:** $F = 2.0\times10^4$ N, $a = 10.2$ m/s² upward.

### Example 12 — Contact force between two blocks

**Given:**
- 6.0 kg and 4.0 kg blocks touching on a smooth table
- A 20 N force pushes the 6.0 kg block toward the 4.0 kg block

**Find:** the acceleration and the contact force.

**Solution:**

**Step 1 — Acceleration of the pair.**

$$a = \frac{20}{10} = 2.0\ \text{m/s}^2$$

**Step 2 — Contact force.** It is the only horizontal force on the 4.0 kg block.

$$N_{12} = 4.0(2.0) = 8.0\ \text{N}$$

**Check:** on the 6.0 kg block,

$$20 - 8 = 12 = 6(2.0)\ ✓$$

**Answer:** $a = 2.0$ m/s², contact force $= 8.0$ N.

### Example 13 — Impulse

**Given:**
- $m = 0.15$ kg, $v = 20$ m/s
- Stopped in $\Delta t = 0.010$ s

**Find:** the average force.

**Solution:**

**Step 1 — Impulse–momentum theorem.**

$$F = \frac{\Delta p}{\Delta t} = \frac{0.15(20)}{0.010} = 300\ \text{N}$$

**Check:** this is about 200 times the ball's weight, hence the padding: lengthening $\Delta t$ lowers $F$ ✓.

**Answer:** $F = 300$ N.

### Example 14 — Atwood machine inside an accelerating elevator

**Given:**
- The Atwood machine of Example 4 ($5.0$ kg, $3.0$ kg)
- Elevator accelerating upward at $A = 2.0$ m/s²

**Find:** the acceleration of the masses relative to the elevator and the tension.

**Solution:**

**Step 1 — Effective gravity in the elevator frame.**

$$g_{\text{eff}} = g + A = 11.8\ \text{m/s}^2$$

**Step 2 — Acceleration.**

$$a = \frac{2}{8}(11.8) = 2.95\ \text{m/s}^2$$

**Step 3 — Tension.**

$$T = \frac{30}{8}(11.8) = 44.25\ \text{N}$$

**Check (ground frame):** the 3 kg block accelerates upward at $2.0 + 2.95 = 4.95$ m/s².

$$T - 3(9.8) = 44.25 - 29.4 = 14.85 = 3(4.95)\ ✓$$

**Answer:** $a = 2.95$ m/s² relative to the elevator, $T = 44.25$ N.

---

## Common Mistakes
- **Drawing $ma$ as a force on the FBD.** $m\vec a$ is the result of the net force, not an extra force.
- **Treating weight and the normal force as a third-law pair.** They act on the same body; the third-law partner of the normal force is the force the body exerts on the surface.
- **Assuming $N = mg$ always** (false on inclines, in elevators, or with vertical applied forces).
- **Including forces the body exerts on others** in its own FBD.
- **Thinking that a force is needed to keep a body moving at constant velocity.** A net force is needed only to change the velocity.
- **Assuming the tension equals the weight of the hanging mass** in an accelerating system.
- **Mixing sign conventions** between connected bodies; define positive direction consistently along the rope.
- **Confusing mass and weight**; the scale in an elevator measures the normal force, not the mass.
- **Using pseudo forces in an inertial frame** (or forgetting to remove them when going back to the ground frame), and giving them reaction partners.
- **Applying $F = m\,dv/dt$ to variable-mass systems** without care; use $dp/dt$ with a fixed system.

---

## Practice Sets

### Level A — Basic
1. What acceleration does a 3.0 kg object have under a net force of 12 N?
2. A net force accelerates a 5.0 kg block at 2.0 m/s². Find the force.
3. What is the weight of a 60 kg person on Earth?
4. A 1000 kg car goes from rest to 20 m/s in 8.0 s with constant acceleration. Find the net force.
5. Two perpendicular forces of 3.0 N and 4.0 N act on a 1.0 kg mass. Find the acceleration.
6. When you stand on the floor, the Earth pulls you down. Identify the third-law partner of this force.
7. A hockey puck slides at constant velocity on frictionless ice. What is the net force?
8. A scale in an elevator moving upward at a constant 3.0 m/s reads what for a 50 kg person?
9. An Atwood machine has masses of 6.0 kg and 2.0 kg. Find $a$ and $T$.
10. A 10 kg block slides on a frictionless $30^\circ$ incline. Find its acceleration.
11. A 2.0 kg object hangs at rest from a rope. Find the tension.
12. A 2.0 kg object has momentum of 10 kg·m/s and it increases to 30 kg·m/s in 4.0 s. Find the average force.

### Level B — Standard
1. A 70 kg person stands on a scale in an elevator accelerating downward at 1.5 m/s². What does it read?
2. An elevator of mass 1200 kg accelerates upward at 2.0 m/s². Find the cable tension.
3. A 3.0 kg block on a smooth table is attached over a pulley to a hanging 1.0 kg block. Find $a$ and $T$.
4. Atwood machine with 4.0 kg and 6.0 kg. Find $a$ and $T$.
5. A horizontal force pushes a 5.0 kg block so that it stays at rest on a frictionless $37^\circ$ incline. Find the force.
6. A 6.0 kg and a 4.0 kg block are in contact on a smooth floor; a 30 N force pushes the first. Find $a$ and the contact force.
7. A pendulum hangs in a train accelerating at 2.0 m/s². Find its angle to the vertical.
8. A box rests on the flat bed of a truck, with static friction coefficient 0.40. What is the maximum acceleration of the truck for which the box does not slide? (Friction opposes sliding: $f_{\max} = \mu_sN$.)
9. Blocks of 1.0, 2.0 and 3.0 kg are connected by light strings on a smooth table in that order, and a 12 N force pulls the 3.0 kg block. Find $a$ and each tension.
10. A uniform rope of mass 5.0 kg and length 2.0 m lies on a smooth table and is pulled with a 30 N force at one end. Find the tension at the midpoint.
11. A rocket of initial mass $2.0\times10^4$ kg burns fuel at 50 kg/s with exhaust speed 3000 m/s. Compute the thrust and decide whether it lifts off.
12. A 0.15 kg ball approaching at 30 m/s is hit back at 30 m/s, and the contact lasts 5.0 ms. Find the average force.

### Level C — Challenge
1. An Atwood machine with 5.0 kg and 3.0 kg masses is in an elevator accelerating *downward* at 2.0 m/s². Find the acceleration relative to the elevator and the tension. What happens if the elevator is in free fall?
2. A uniform chain of length $L$ and mass $M$ lies on a smooth table with a length $x$ hanging over the edge. Show that $\ddot x = gx/L$, and find the speed when the last link leaves the table if it begins with $x_0 = 0.50$ m of a 2.0 m chain hanging (use $v\,dv/dx$).
3. Starting from $F = dp/dt$ applied to the rocket and its ejected gas, derive $v = u\ln(m_0/m)$ in the absence of gravity. What is the speed gained if the mass is reduced to one quarter and $u = 2500$ m/s?
4. A block of mass $m = 1.0$ kg lies on a frictionless wedge of mass $M = 4.0$ kg with angle $30^\circ$. What horizontal force on the wedge keeps the block from sliding on it (no relative motion), and what is the acceleration?
5. A 2.0 kg particle starts from rest at the origin under the force $F = 6t$ N along $x$. Find $v(t)$, $x(t)$ and the values at $t = 2.0$ s.
6. A 2.0 kg object moves with initial speed 10 m/s against drag $F = -kv$ with $k = 0.50$ kg/s (no other forces). Find $v(t)$, the time to halve the speed, and the distance travelled before stopping.
7. Sand falls at 50 kg/s onto a horizontal belt moving at 2.0 m/s. Find the extra force needed to keep the belt at constant speed, the power delivered, and the rate at which kinetic energy of the sand increases. Where does the rest go?
8. A mass $M = 4.0$ kg hangs from a massless movable pulley; the rope runs over a fixed pulley, and its free end holds $m = 1.0$ kg. Find the acceleration of $M$ and the tension.

---

## Chapter Summary
- First law: no net force $\Rightarrow$ constant velocity; defines inertial frames. Second law: $\sum\vec F = m\vec a = d\vec p/dt$. Third law: forces come in equal and opposite pairs acting on *different* bodies.
- Draw an FBD for each body, resolve forces along convenient axes, write $\sum F = ma$, add constraint equations.
- Atwood: $a = \dfrac{m_1 - m_2}{m_1 + m_2}g$, $T = \dfrac{2m_1m_2}{m_1 + m_2}g$. Incline: $a = g\sin\theta$, $N = mg\cos\theta$.
- Elevator: scale reads $N = m(g + a)$; free fall gives weightlessness.
- Impulse: $\vec J = \Delta\vec p$. Rocket thrust $u\lvert dm/dt\rvert$; $v = u\ln(m_0/m)$.
- In a frame accelerating at $\vec A$, add the pseudo force $-m\vec A$ (no reaction partner); effective gravity $\vec g - \vec A$.

## Formula Sheet
| Item | Equation |
|---|---|
| Second law | $\sum\vec F = m\vec a = d\vec p/dt$ |
| Weight | $W = mg$ |
| Impulse | $\vec J = \int\vec F\,dt = \Delta\vec p$ |
| Atwood acceleration | $a = (m_1 - m_2)g/(m_1 + m_2)$ |
| Atwood tension | $T = 2m_1m_2g/(m_1 + m_2)$ |
| Table + hanging mass | $a = m_2g/(m_1 + m_2)$ |
| Incline | $a = g\sin\theta$, $N = mg\cos\theta$ |
| Apparent weight | $N = m(g + a)$ |
| Rocket thrust | $F = u\lvert dm/dt\rvert$ |
| Rocket equation | $v = u\ln(m_0/m)$ |
| Pseudo force | $\vec F_{\text{pseudo}} = -m\vec A$ |
| Linear drag | $v = v_0e^{-kt/m}$, $v_t = mg/k$ |

## Answer Key

### Level A
- **A1.** $4.0$ m/s²
- **A2.** $10$ N
- **A3.** $588$ N
- **A4.** $a = 2.5$ m/s², $F = 2500$ N
- **A5.** $5.0$ m/s²
- **A6.** The pull of the person on the Earth (equal, upward).
- **A7.** Zero.
- **A8.** $490$ N (constant velocity means $a = 0$).
- **A9.** $a = 4.9$ m/s², $T = 29.4$ N
- **A10.** $4.9$ m/s² down the slope.
- **A11.** $19.6$ N
- **A12.** $\Delta p/\Delta t = 20/4.0 = 5.0$ N

### Level B
- **B1.** $70(9.8 - 1.5) = 581$ N
- **B2.** $1200(11.8) = 14\,160$ N
- **B3.** $a = g/4 = 2.45$ m/s², $T = 3(2.45) = 7.35$ N
- **B4.** $a = 0.2(9.8) = 1.96$ m/s², $T = 2(24)(9.8)/10 = 47.0$ N
- **B5.** $F = mg\tan37^\circ = 5(9.8)(0.754) = 36.9$ N
  - The horizontal component $F\cos\theta$ balances $mg\sin\theta$.
- **B6.** $a = 3.0$ m/s², contact force $= 4.0(3.0) = 12$ N
- **B7.** $\tan\theta = 2.0/9.8\Rightarrow\theta = 11.5^\circ$ (backward)
- **B8.** $a = 3.9$ m/s²
  - Friction provides the box's acceleration: $\mu_smg = ma$.
  - $a = 0.40(9.8) = 3.9$ m/s².
- **B9.** $a = 12/6 = 2.0$ m/s²
  - Tension behind the 3 kg block: $(1 + 2)(2.0) = 6.0$ N.
  - Between the 1 kg and 2 kg blocks: $1(2.0) = 2.0$ N.
- **B10.** $a = 30/5 = 6.0$ m/s², $T = 15$ N
  - The half beyond the midpoint has mass 2.5 kg.
  - $T = 2.5(6.0) = 15$ N.
- **B11.** The rocket does not lift off.
  - Thrust $= 3000(50) = 1.5\times10^5$ N.
  - Weight $= 2.0\times10^4(9.8) = 1.96\times10^5$ N.
  - Thrust is smaller than the weight, so the rocket stays on the pad.
- **B12.** $F = 0.15(60)/0.0050 = 1800$ N

### Level C
- **C1.** $a = 1.95$ m/s², $T = 29.25$ N; in free fall $a = 0$, $T = 0$.
  - $g_{\text{eff}} = 9.8 - 2.0 = 7.8$ m/s².
  - $a = \dfrac28(7.8) = 1.95$ m/s² and $T = \dfrac{30}{8}(7.8) = 29.25$ N.
  - In free fall $g_{\text{eff}} = 0$, so the masses float relative to the elevator.
- **C2.** $v = 4.29$ m/s
  - The hanging part has mass $Mx/L$ and the whole chain accelerates: $M\ddot x = (Mx/L)g$, so $\ddot x = gx/L$.
  - With $\ddot x = v\,dv/dx$: $\tfrac12v^2 = \dfrac{g}{2L}(L^2 - x_0^2)$.
  - $v = \sqrt{(9.8/2.0)(4 - 0.25)} = 4.29$ m/s.
- **C3.** $v = u\ln(m_0/m)$; for $m = m_0/4$, $v = 3470$ m/s.
  - In time $dt$ the rocket (mass $m$, speed $v$) ejects $dm_e = -dm$ at speed $v - u$.
  - Momentum conservation: $mv = (m + dm)(v + dv) + (-dm)(v - u)$.
  - To first order, $m\,dv = -u\,dm$; integrating gives $v = u\ln(m_0/m)$.
  - $v = 2500\ln4 = 3470$ m/s.
- **C4.** $a = 5.66$ m/s², $F = 28.3$ N
  - Block at rest in the wedge frame: $N\sin\theta = ma$ and $N\cos\theta = mg$.
  - $a = g\tan\theta = 9.8(0.577) = 5.66$ m/s².
  - The force pushes the whole system: $F = (M + m)a = 5.0(5.66) = 28.3$ N.
- **C5.** $v = 3t^2/2$, $x = t^3/2$; at $t = 2.0$ s, $v = 6.0$ m/s and $x = 4.0$ m.
  - $a = 3t$.
  - $v = \tfrac32t^2$ and $x = \tfrac12t^3$.
- **C6.** $v = 10e^{-0.25t}$ m/s; $t_{1/2} = 2.77$ s; stopping distance $40$ m.
  - $t_{1/2} = (m/k)\ln2 = 4.0(0.693) = 2.77$ s.
  - Stopping distance $mv_0/k = 2(10)/0.5 = 40$ m.
- **C7.** $F = 100$ N, power $= 200$ W, KE gain rate $= 100$ W.
  - $F = \mu v = 50(2.0) = 100$ N.
  - Power $= Fv = 200$ W.
  - KE gain rate $= \tfrac12\mu v^2 = 100$ W.
  - The other 100 W is dissipated as heat by friction as the sand slides on the belt before reaching belt speed.
- **C8.** $M$ accelerates downward at 2.45 m/s²; $m$ upward at 4.9 m/s²; $T = 14.7$ N.
  - Constraint: $a_m = -2a_M$ (up positive for both).
  - Pulley: $2T - Mg = Ma_M$. Free mass: $T - mg = ma_m = -2ma_M$.
  - $a_M = (2m - M)g/(M + 4m) = -2.45$ m/s².
  - $T = m(g + 4.9) = 14.7$ N.
  - Check: $2T - Mg = 29.4 - 39.2 = -9.8 = 4(-2.45)$ ✓.
