# Chapter 40 — Olympiad-Style Problems I: Mechanics and Waves
*Grade 12 — Challenge*

## How to Attack Hard Problems

A challenge problem is not a textbook exercise with the difficulty turned up. It is a puzzle in which the physics is usually familiar, but the *route* from the statement to the answer is not marked.

The skills that carry you along that route can be trained, and they are the same in mechanics, electricity, optics, or nuclear physics. This chapter and [Chapter 41](041-irodov-electro-optics-modern.md) practise them. Read this guide once now and again after you have struggled with a few problems.

### The ten habits

1. **Read, draw, and name things.**
   - Draw a large, clean diagram. Mark every given quantity and give a symbol to every unknown.
   - Decide what is *constant* and what *changes*.
   - Many failures are really failures to picture the situation: Is the string taut? Is the sphere rolling or sliding? Is the process reversible?

2. **Work symbolically.**
   - Carry letters through the whole calculation and substitute numbers only at the end.
   - A symbolic result can be checked in many ways (see below); a decimal cannot.
   - It also exposes cancellations: masses often drop out, which is itself a clue that you are on the right track.

3. **Dimensional analysis.**
   - Every term you add must have the same units. Before you trust a formula, check its dimensions.
   - It can also *derive* results. If the period of a drop's oscillation depends only on surface tension $\gamma$, density $\rho$, and radius $r$, the only combination with units of time is $\sqrt{\rho r^3/\gamma}$.
   - Use it to guess the form of an answer, then compute only the dimensionless constant.

4. **Limiting cases.**
   - Test your answer where you already know the result: let a mass go to zero or infinity, an angle go to $0$ or $90^\circ$, a friction coefficient go to zero, a ratio of sizes go to $1$.
   - If a wedge becomes infinitely heavy, it must not move; if a pulley becomes massless, the tensions on both sides must be equal.
   - An answer that fails a limit is wrong, and the way it fails often points to the error.

5. **Symmetry.**
   - Symmetry reduces work dramatically. In a symmetric circuit, points at equal potential can be joined or separated at will.
   - With spherical symmetry in a gravitational or electrostatic field, Gauss's law replaces an integral.
   - In a collision of identical bodies, the centre-of-mass frame often makes the motion mirror-symmetric.
   - Ask: "What would be the same if I exchanged these two things?"

6. **Conservation laws first.**
   - Energy, momentum, angular momentum, charge, and (in relativity and nuclear physics) four-momentum skip over the detailed forces.
   - Match the law to what you know and want:
     - time not asked for → think energy;
     - collision instantaneous → think momentum;
     - force line passes through a fixed point → think angular momentum about that point.
   - Remember which laws *fail*: mechanical energy is not conserved in a perfectly inelastic collision or with friction, and momentum is not conserved if an external impulse acts, such as a hinge or a wall.

7. **Choose coordinates and frames cleverly.**
   - Block on an incline: axes along and perpendicular to the slope.
   - Projectile on a slope: tilt the axes so that "gravity" has two components.
   - Collision: use the centre-of-mass frame.
   - Rotating system: use the frame where the motion becomes static, but then include the fictitious forces.
   - The right frame can turn a differential equation into algebra.

8. **Estimation and orders of magnitude.**
   - Ask whether the answer is plausible *before* you compute. A tennis ball does not reach $10^5\ \text{m/s}$; a person does not generate $10^6$ W.
   - A rough estimate such as "about $\tfrac12 mv^2$ with $v\sim 10\ \text{m/s}$" builds the habit of knowing roughly what you expect.
   - Round numbers early to see magnitudes and keep full precision for the final calculation.

9. **Use calculus when the system is continuous.**
   - For a variable force, a distributed mass, or a quantity that changes smoothly, slice the object into elements $\mathrm{d}m$, write the contribution of one slice, and integrate.
   - For variable-mass systems (rockets, falling chains) always write Newton's second law as $\mathrm{d}p/\mathrm{d}t$ for a *well-defined* system, never "$m\,\mathrm{d}v/\mathrm{d}t$" blindly.

10. **Check, then reflect.**
    - After you obtain a result, check units, signs, limiting cases, and whether a second, independent route agrees (for example, energy and force methods).
    - Then ask what you learned that can be reused. Keep a notebook of "tricks that worked."

### When you are stuck

- Try a simpler version (fewer bodies, no friction, a special angle).
- Solve a numeric special case.
- Consider the situation just after it starts and long afterwards.
- Write every equation you know involving the unknowns and count equations against unknowns.
- Take a break and return with a fresh diagram.

### How this chapter works

Throughout this chapter, $g=9.8\ \text{m/s}^2$ unless stated.

Each section contains fully worked problems followed by problems for you to solve; answers with hints are in the **Answer Key**. Struggle with an unworked problem for at least twenty minutes before you look at its hint.

---

## 1. Kinematics

### Worked Problems

#### Problem 1.1 — The farthest shot up a slope

**Given:**
- Stone launched with speed $v$ from the foot of a plane inclined at angle $\alpha$
- $v=20\ \text{m/s}$, $\alpha=30^\circ$

**Find:**
- the launch angle $\beta$ (to the plane) that gives the greatest range *up* the slope
- that range

![Projectile launched up an incline](assets/ch040-incline-range.svg)

**Solution:**

**Step 1 — Choose axes and write the motion.** Use axes along the incline ($x$) and perpendicular to it ($y$), with launch angle $\beta$ measured from the plane.

$$v_x=v\cos\beta,\qquad v_y=v\sin\beta$$

$$a_x=-g\sin\alpha,\qquad a_y=-g\cos\alpha$$

**Step 2 — Time of flight.** The stone returns to the plane when $y=0$.

$$t=\frac{2v\sin\beta}{g\cos\alpha}$$

**Step 3 — Range along the slope.** Substitute $t$ into $x$.

$$R=v\cos\beta\,t-\tfrac12 g\sin\alpha\,t^2$$

$$R=\frac{2v^2\sin\beta\,[\cos\beta\cos\alpha-\sin\beta\sin\alpha]}{g\cos^2\alpha}=\frac{2v^2\sin\beta\cos(\beta+\alpha)}{g\cos^2\alpha}$$

**Step 4 — Turn the product into a sum.** Use $2\sin\beta\cos(\beta+\alpha)=\sin(2\beta+\alpha)-\sin\alpha$.

$$R=\frac{v^2\,[\sin(2\beta+\alpha)-\sin\alpha]}{g\cos^2\alpha}$$

**Step 5 — Maximise.** The maximum occurs when $\sin(2\beta+\alpha)=1$.

$$2\beta+\alpha=90^\circ\ \Rightarrow\ \beta=45^\circ-\frac{\alpha}{2}$$

The launch direction bisects the angle between the vertical and the plane.

$$R_{\max}=\frac{v^2(1-\sin\alpha)}{g\cos^2\alpha}=\frac{v^2}{g(1+\sin\alpha)}$$

**Step 6 — Numbers.**

$$R_{\max}=\frac{400}{9.8\times1.5}=27.2\ \text{m}$$

$$\beta=45^\circ-15^\circ=30^\circ$$

**Check:**
- For $\alpha=0$, $R=v^2/g$ at $45^\circ$ ✓
- For $\alpha\to90^\circ$ the "slope" is a vertical wall and $R\to v^2/2g$, the maximum height ✓

**Answer:** $\beta=45^\circ-\alpha/2=30^\circ$, $R_{\max}=v^2/[g(1+\sin\alpha)]=27.2$ m.

---

#### Problem 1.2 — The slowest throw that reaches

**Given:**
- Target at horizontal distance $x=60\ \text{m}$ and height $y=20\ \text{m}$ above the launch point

**Find:** the minimum launch speed.

**Solution:**

**Step 1 — Trajectory equation.** Write $y$ in terms of $\tan\theta$.

$$y=x\tan\theta-\frac{gx^2}{2v^2}(1+\tan^2\theta)$$

**Step 2 — Quadratic in $u=\tan\theta$.** Rearrange.

$$\frac{gx^2}{2v^2}u^2-xu+\left(y+\frac{gx^2}{2v^2}\right)=0$$

**Step 3 — Real angle requires a non-negative discriminant.**

$$x^2-\frac{2gx^2}{v^2}\left(y+\frac{gx^2}{2v^2}\right)\ge0$$

$$v^4-2gy\,v^2-g^2x^2\ge0$$

**Step 4 — Solve for the speed.**

$$v^2\ge g\left(y+\sqrt{x^2+y^2}\right)$$

$$v_{\min}=\sqrt{g\left(y+\sqrt{x^2+y^2}\right)}=\sqrt{9.8\,(20+63.25)}=28.6\ \text{m/s}$$

**Check:**
- For $y=0$: $v_{\min}^2=gx$, the standard range formula at $45^\circ$ ✓
- At the minimum speed the two roots $u$ merge, so there is a *single* launch angle, with $\tan\theta=v^2/(gx)$ ✓

**Answer:** $v_{\min}=28.6$ m/s.

---

#### Problem 1.3 — A block hauled by a rope over a pulley

**Given:**
- Pulley at height $h=4\ \text{m}$ above the floor
- Rope pulled in at constant speed $u=2\ \text{m/s}$
- Block at $x=3\ \text{m}$ from the point below the pulley

**Find:**
- the block's speed
- the block's acceleration

![Block pulled by a rope over a pulley](assets/ch040-rope-pulley.svg)

**Solution:**

**Step 1 — Geometry.** The rope from block to pulley has length $l$, and it is being shortened at rate $u$.

$$l^2=x^2+h^2,\qquad \dot l=-u$$

**Step 2 — Differentiate to find the speed.**

$$l\,\dot l=x\,\dot x\ \Rightarrow\ \dot x=-\frac{l}{x}\,u$$

The block's speed is $v=u\,l/x=u/\cos\theta$, where $\theta$ is the rope's angle to the floor.

**Step 3 — Numbers for the speed.** At $x=3$ m, $l=5$ m.

$$v=2\times\tfrac53=3.33\ \text{m/s}$$

This is *faster* than the rope.

**Step 4 — Acceleration.** Differentiate $v=ul/x$ with $\dot l=-u$ and $\dot x=-v$.

$$\frac{\mathrm dv}{\mathrm dt}=u\,\frac{\dot l\,x-l\,\dot x}{x^2}=u\,\frac{-ux+lv}{x^2}$$

Using $v=ul/x$:

$$\frac{\mathrm dv}{\mathrm dt}=\frac{u^2(l^2-x^2)}{x^3}=\frac{u^2h^2}{x^3}$$

**Step 5 — Numbers for the acceleration.**

$$a=\frac{4\times16}{27}=2.37\ \text{m/s}^2$$

It is directed toward the pulley's base (the block speeds up).

**Check:**
- For $h\to0$: $v=u$ and $a=0$ ✓
- As $x\to0$, $v\to\infty$ and $a\to\infty$. The model fails there: a real rope cannot be pulled at constant speed when the block must jump instantly — an unphysical limit worth noticing.

**Answer:** $v=3.33$ m/s, $a=2.37$ m/s² toward the pulley's base.

---

#### Problem 1.4 — Quadratic drag on a coasting boat

**Given:**
- $a=-kv^2$, with $k=0.05\ \text{m}^{-1}$
- $v_0=20\ \text{m/s}$, final speed $v=5\ \text{m/s}$

**Find:**
- the distance travelled
- the time taken

**Solution:**

**Step 1 — Distance.** Write the acceleration as $v\,\mathrm dv/\mathrm dx$ and separate variables.

$$v\frac{\mathrm dv}{\mathrm dx}=-kv^2\ \Rightarrow\ \frac{\mathrm dv}{v}=-k\,\mathrm dx\ \Rightarrow\ v=v_0e^{-kx}$$

$$x=\frac1k\ln\frac{v_0}{v}=\frac{\ln4}{0.05\ \text{m}^{-1}}=27.7\ \text{m}$$

**Step 2 — Time.** Separate variables in $\mathrm dv/\mathrm dt=-kv^2$.

$$\frac{\mathrm dv}{v^2}=-k\,\mathrm dt\ \Rightarrow\ \frac1v-\frac1{v_0}=kt$$

$$t=\frac1k\left(\frac1v-\frac1{v_0}\right)=\frac{0.2-0.05}{0.05}=3.0\ \text{s}$$

**Check:** The speed is $v=v_0/(1+kv_0t)$, so $x=\frac1k\ln(1+kv_0t)$. At $t=3$ s this gives $20\ln 4=27.7$ m ✓. The boat never quite stops, but its distance grows only logarithmically with time.

**Answer:** $x=27.7$ m, $t=3.0$ s.

---

#### Problem 1.5 — Meeting on a rotating chase

**Given:**
- Four ants at the corners of a square of side $a$
- Each moves at constant speed $v$ directly toward the ant on its left (counterclockwise neighbour)
- Example values: $a=1.2\ \text{m}$, $v=3\ \text{cm/s}$

**Find:**
- the time until they meet
- the length of each ant's path

**Solution:**

**Step 1 — Use symmetry.** The ants always form a square that shrinks and rotates about the centre.

**Step 2 — Rate of approach.** The target ant moves at right angles to the line joining the two ants. So the side $s$ shrinks at the full speed of the chaser, minus zero for the target's component along that line.

$$\dot s=-v$$

**Step 3 — Time to meet.**

$$t=\frac{a}{v}$$

**Step 4 — Path length.**

$$vt=a$$

This equals the original side, even though the path is a spiral.

**Step 5 — Numbers.**

$$t=\frac{1.2}{0.03}=40\ \text{s}$$

**Check:** The relative-velocity viewpoint avoids solving the spiral $r(\theta)$ (a logarithmic spiral), though one can verify it ✓.

**Answer:** $t=a/v$ ($=40$ s for the given numbers), path length $=a$.

### Problems to Solve

**1.6** A ball is thrown from the top of a cliff of height $h=20\ \text{m}$ with speed $v=15\ \text{m/s}$ at the angle that maximises horizontal range on level ground below. Find the greatest possible horizontal range.

**1.7** Two stones are thrown simultaneously from the same point, one horizontally to the right at $6\ \text{m/s}$ and one horizontally to the left at $24\ \text{m/s}$. After what time are their velocity vectors perpendicular?

**1.8** A boat's speed relative to still water is $u=3\ \text{m/s}$; a river of width $w=120\ \text{m}$ flows at $v=5\ \text{m/s}$ ($u<v$). The boatman chooses a heading to make the drift downstream as small as possible. Find the minimum drift.

**1.9** A wheel of radius $R=0.35\ \text{m}$ rolls without slipping on level ground. Find the radius of curvature of the path of the point at the top of the wheel.

**1.10** A ball is dropped from $h=2\ \text{m}$ and bounces repeatedly, each rebound speed being $e=0.8$ of the impact speed. Find the total time until it stops, and the total distance travelled.

**1.11** A particle moves with $x=ct$, $y=\alpha t^2$, where $c=3\ \text{m/s}$ and $\alpha=2\ \text{m/s}^2$. At $t=0.5\ \text{s}$ find the tangential and normal components of acceleration.

---

## 2. Dynamics: Forces, Constraints, and Friction

### Worked Problems

#### Problem 2.1 — A block on a free wedge

**Given:**
- Wedge mass $M=3\ \text{kg}$ on a frictionless floor, incline angle $\alpha=30^\circ$
- Block mass $m=1\ \text{kg}$ on the frictionless face

**Find:**
- the acceleration $A$ of the wedge
- the acceleration $a_{\text{rel}}$ of the block relative to the wedge

![Block on a movable wedge](assets/ch040-wedge-block.svg)

**Solution:**

**Step 1 — Set up in the wedge's frame.** Let the wedge accelerate horizontally with $A$ (away from the block's side). The block feels gravity, the normal force $N$, and a fictitious force $mA$ opposite to $A$.

**Step 2 — Perpendicular to the incline.**

$$N=m g\cos\alpha-mA\sin\alpha$$

**Step 3 — The wedge (inertial frame).** The horizontal component of the normal force the block exerts on it gives $MA=N\sin\alpha$.

$$MA=(mg\cos\alpha-mA\sin\alpha)\sin\alpha$$

$$A=\frac{mg\sin\alpha\cos\alpha}{M+m\sin^2\alpha}$$

**Step 4 — Along the incline, in the wedge's frame.**

$$ma_{\text{rel}}=mg\sin\alpha+mA\cos\alpha$$

$$a_{\text{rel}}=g\sin\alpha+A\cos\alpha=\frac{(M+m)\,g\sin\alpha}{M+m\sin^2\alpha}$$

**Step 5 — Numbers.**

$$A=\frac{1(9.8)(0.5)(0.866)}{3+0.25}=1.31\ \text{m/s}^2$$

$$a_{\text{rel}}=\frac{4(9.8)(0.5)}{3.25}=6.03\ \text{m/s}^2$$

**Check:**
- $M\to\infty$: $A\to0$, $a_{\text{rel}}\to g\sin\alpha$ ✓
- $\alpha\to90^\circ$: $A\to0$, $a_{\text{rel}}\to g$ — the block just falls ✓
- Total horizontal momentum is zero: the wedge moves one way, the block's horizontal velocity the other ✓

**Answer:** $A=1.31$ m/s², $a_{\text{rel}}=6.03$ m/s².

---

#### Problem 2.2 — The sliding chain

**Given:**
- Uniform chain of length $L=1.5\ \text{m}$ on a smooth horizontal table
- Length $x_0=0.3\ \text{m}$ initially hanging over the edge, released from rest

**Find:** the speed of the chain when the last link leaves the table.

**Solution:**

**Step 1 — Equation of motion.** Let $x$ be the hanging length and $\lambda$ the mass per unit length. The weight of the hanging part drives the whole chain (mass $\lambda L$).

$$\lambda L\,\ddot x=\lambda g x\ \Rightarrow\ \ddot x=\frac{g}{L}x$$

**Step 2 — Integrate.** Multiply by $\dot x$ and integrate. This is equivalent to energy conservation with $U=-\lambda g x^2/2$ for the hanging portion.

$$\tfrac12\dot x^2=\frac{g}{2L}(x^2-x_0^2)$$

**Step 3 — Speed at $x=L$.**

$$v^2=\frac{g(L^2-x_0^2)}{L}$$

**Step 4 — Numbers.**

$$v^2=\frac{9.8(2.25-0.09)}{1.5}=14.1\ \text{m}^2/\text{s}^2$$

$$v=3.76\ \text{m/s}$$

**Check:**
- If the chain started fully hanging ($x_0=L$), $v=0$ — nothing to move ✓
- If $x_0\to0$, the chain never starts (unstable equilibrium). The growth $x=x_0\cosh\sqrt{g/L}\,t$ takes a long time, but the final speed is $\sqrt{gL}$ ✓

**Answer:** $v=3.76$ m/s.

---

#### Problem 2.3 — Banked curve with friction

**Given:**
- Radius $r=60\ \text{m}$, banking $\alpha=15^\circ$
- Tyre–road coefficient $\mu=0.2$

**Find:** the greatest and least speeds for taking the curve without sliding.

**Solution:**

**Step 1 — Maximum speed: friction points down the slope.** Radial (horizontal) and vertical equations, with friction $\mu N$:

$$N\sin\alpha+\mu N\cos\alpha=\frac{mv^2}{r}$$

$$N\cos\alpha-\mu N\sin\alpha=mg$$

**Step 2 — Divide the equations.**

$$v_{\max}^2=rg\,\frac{\tan\alpha+\mu}{1-\mu\tan\alpha}$$

**Step 3 — Minimum speed.** Reverse the friction direction.

$$v_{\min}^2=rg\,\frac{\tan\alpha-\mu}{1+\mu\tan\alpha}$$

**Step 4 — Numbers.** With $\tan15^\circ=0.2679$ and $rg=588$:

$$v_{\max}^2=588\times\frac{0.4679}{0.9464}=290.7\ \Rightarrow\ v_{\max}=17.1\ \text{m/s}$$

$$v_{\min}^2=588\times\frac{0.0679}{1.0536}=37.9\ \Rightarrow\ v_{\min}=6.16\ \text{m/s}$$

**Check:**
- For $\mu=0$ both reduce to $\sqrt{rg\tan\alpha}$ ✓
- If $\mu\ge\tan\alpha$, $v_{\min}$ is imaginary: friction alone can hold the car at rest, so the minimum is zero. Here $\mu=0.2<\tan\alpha=0.268$, so it is not.

**Answer:** $v_{\max}=17.1$ m/s, $v_{\min}=6.16$ m/s.

---

#### Problem 2.4 — Falling with quadratic drag

**Given:**
- Air resistance $F=cv^2$
- Terminal speed $v_t=30\ \text{m/s}$

**Find:**
- the time to reach $0.9v_t$
- the distance fallen in that time

**Solution:**

**Step 1 — Equation of motion.** With $v_t^2=mg/c$:

$$\dot v=g\left(1-\frac{v^2}{v_t^2}\right)$$

**Step 2 — Integrate for the time.**

$$\int\frac{\mathrm dv}{1-v^2/v_t^2}=gt\ \Rightarrow\ \frac{v_t}{g}\,\text{artanh}\frac{v}{v_t}=t$$

So $v=v_t\tanh(gt/v_t)$.

**Step 3 — Time to $0.9v_t$.** Here $\text{artanh}\,0.9=1.472$.

$$t=\frac{30}{9.8}(1.472)=4.51\ \text{s}$$

**Step 4 — Distance.** Use $v\,\mathrm dv/\mathrm dx=g(1-v^2/v_t^2)$.

$$x=\int_0^{v}\frac{v'\,\mathrm dv'}{g\,(1-v'^2/v_t^2)}=-\frac{v_t^2}{2g}\ln\left(1-\frac{v^2}{v_t^2}\right)$$

$$x=\frac{900}{19.6}\ln\frac{1}{0.19}=76.3\ \text{m}$$

**Check:** Without drag the body would reach $27\ \text{m/s}$ in $2.76\ \text{s}$ after falling only $37.2\ \text{m}$. Drag lengthens both the time and the distance, as expected ✓.

**Answer:** $t=4.51$ s, $x=76.3$ m.

---

#### Problem 2.5 — Rope around a post (capstan)

**Given:**
- Rope wraps $n=2$ full turns ($\phi=4\pi$) around a rough post
- $\mu=0.3$
- Tension on the load side $5000\ \text{N}$

**Find:** the smallest pull on the other end that holds the load.

**Solution:**

**Step 1 — Small element.** Take an element subtending $\mathrm d\phi$, with tension $T$ on one side and $T+\mathrm dT$ on the other. The normal force is $T\,\mathrm d\phi$ to first order, and friction at the point of slipping is $\mu T\,\mathrm d\phi$.

$$\mathrm dT=\mu T\,\mathrm d\phi\ \Rightarrow\ T_2=T_1e^{\mu\phi}$$

**Step 2 — Exponential factor.**

$$e^{\mu\phi}=e^{0.3\times12.566}=e^{3.77}=43.4$$

**Step 3 — Holding force.**

$$T_1=\frac{5000}{43.4}=115\ \text{N}$$

**Check:** The exponential dependence on the number of turns is why sailors can hold a large ship with a light hand force ✓.

**Answer:** about $115$ N.

### Problems to Solve

**2.6** A block of mass $m=2\ \text{kg}$ rests on a plank of mass $M=4\ \text{kg}$ lying on a frictionless floor; the friction coefficient between block and plank is $\mu=0.3$. What is the largest horizontal force on the block for which the two move together?

**2.7** A small bead rides inside a smooth hemispherical bowl of radius $R=0.5\ \text{m}$ rotating about its vertical axis at $\omega=10\ \text{rad/s}$. Find the angle (from the vertical downward) at which the bead remains at rest relative to the bowl.

**2.8** A uniform rope of mass $m=3\ \text{kg}$ and length $L=2\ \text{m}$ rotates horizontally at $\omega=5\ \text{rad/s}$ about a vertical axis through one end. Find the tension at a distance $r=0.5\ \text{m}$ from the axis.

**2.9** A box of mass $25\ \text{kg}$ is dragged along a rough floor ($\mu=0.4$) by a rope at an adjustable angle. Find the minimum force needed to move it and the corresponding rope angle.

**2.10** A uniform ladder leans against a rough wall (friction coefficient $\mu_w=0.2$) and rests on a rough floor ($\mu_f=0.5$). Find the smallest angle to the horizontal at which it does not slip.

**2.11** Masses $m_1=3\ \text{kg}$ and $m_2=5\ \text{kg}$ lie on the two smooth faces of a fixed wedge with face angles $30^\circ$ and $60^\circ$, joined by a light rope over the apex pulley. Find the acceleration and the tension.

---

## 3. Energy and Momentum

### Worked Problems

#### Problem 3.1 — Rocket against gravity

**Given:**
- Exhaust speed relative to rocket $u=2500\ \text{m/s}$
- Burn time $60\ \text{s}$, mass ratio $m_0/m=8$
- Vertical flight from rest, constant $g$

**Find:** the speed at burnout.

**Solution:**

**Step 1 — Momentum balance.** Take the rocket plus the gas ejected in time $\mathrm dt$ as the system. Its momentum change equals the impulse of gravity. Here $\mathrm dm<0$ is the change of the rocket's mass, and the ejected gas (mass $-\mathrm dm$) moves $u$ backward relative to the rocket.

$$m\,\mathrm dv=-u\,\mathrm dm-mg\,\mathrm dt$$

**Step 2 — Divide by $m$.**

$$\mathrm dv=-u\,\frac{\mathrm dm}{m}-g\,\mathrm dt$$

**Step 3 — Integrate.**

$$v=u\ln\frac{m_0}{m}-gt=2500\ln8-9.8(60)$$

$$v=5199-588=4611\ \text{m/s}$$

**Check:** The first term is the free-space (Tsiolkovsky) speed; the second is the *gravity loss*. Longer burns waste more: for the same mass ratio, a burn of $120$ s loses $1176$ m/s. Rockets thus want a high thrust-to-weight ratio ✓.

**Answer:** $v=4611$ m/s ($\approx4.6$ km/s).

---

#### Problem 3.2 — Maximum deflection in an elastic collision

**Given:**
- Particle $m_1$ collides elastically with a stationary particle $m_2<m_1$
- Example: $m_1=5m$, $m_2=3m$

**Find:**
- show that $m_1$ cannot be deflected by more than $\theta_{\max}$ with $\sin\theta_{\max}=m_2/m_1$
- compute $\theta_{\max}$

**Solution:**

**Step 1 — Centre-of-mass velocity.** In the lab, let the initial velocity be $\mathbf v$.

$$\mathbf V=\frac{m_1}{m_1+m_2}\mathbf v$$

**Step 2 — Speed of $m_1$ in the CM frame.** The elastic collision merely rotates this velocity, keeping its magnitude.

$$u=\frac{m_2}{m_1+m_2}v$$

**Step 3 — Final lab velocity.** Add the CM velocity back.

$$\mathbf v_1'=\mathbf V+\mathbf u'$$

Here $\mathbf u'$ can point in *any* direction with length $u$, so $\mathbf v_1'$ lies on a circle of radius $u$ centred at the tip of $\mathbf V$.

**Step 4 — Tangent condition.** If $u<V$ (equivalently $m_2<m_1$) the origin lies outside this circle, so $\mathbf v_1'$ sweeps only a cone. The largest angle between $\mathbf v_1'$ and $\mathbf V$ occurs when $\mathbf v_1'$ is tangent to the circle.

$$\sin\theta_{\max}=\frac uV=\frac{m_2}{m_1}$$

**Step 5 — Numbers.**

$$\theta_{\max}=\arcsin0.6=36.9^\circ$$

**Check:**
- For $m_2=m_1$ it gives $90^\circ$ (billiard-ball collisions) ✓
- For $m_2\to0$ there is no deflection ✓

**Answer:** $\sin\theta_{\max}=m_2/m_1$, so $\theta_{\max}=36.9^\circ$.

---

#### Problem 3.3 — Where a particle leaves a sphere

**Given:**
- Smooth sphere of radius $R=2\ \text{m}$
- Particle at the top with horizontal speed $v_0=1.5\ \text{m/s}$

**Find:** the angle from the vertical at which it leaves the surface.

**Solution:**

**Step 1 — Energy at angle $\theta$ from the top.**

$$v^2=v_0^2+2gR(1-\cos\theta)$$

**Step 2 — Radial equation.**

$$mg\cos\theta-N=\frac{mv^2}{R}$$

**Step 3 — Leaving condition $N=0$.**

$$g\cos\theta=\frac{v_0^2}{R}+2g(1-\cos\theta)$$

$$\cos\theta=\frac13\left(2+\frac{v_0^2}{gR}\right)$$

**Step 4 — Numbers.** Here $v_0^2/(gR)=2.25/19.6=0.115$.

$$\cos\theta=0.705\ \Rightarrow\ \theta=45.2^\circ$$

**Check:**
- For $v_0=0$ one recovers the classic $\cos\theta=2/3$ ($48.2^\circ$) ✓
- If $v_0^2\ge gR$ the formula gives $\cos\theta\ge1$: it leaves immediately ✓

**Answer:** $\theta=45.2^\circ$ from the vertical.

---

#### Problem 3.4 — Sand on a conveyor belt

**Given:**
- Sand falls vertically onto a horizontal belt moving at $v=1.5\ \text{m/s}$
- Loading rate $\dot m=40\ \text{kg/s}$

**Find:**
- the extra motor force
- the motor power
- the rate of increase of kinetic energy
- the rate of heating

**Solution:**

**Step 1 — Force.** Each second $40$ kg is accelerated from rest horizontally to $v$.

$$F=\dot m\,v=40(1.5)=60\ \text{N}$$

**Step 2 — Motor power.**

$$P=Fv=\dot mv^2=90\ \text{W}$$

**Step 3 — Kinetic-energy gain rate.**

$$\frac{\mathrm dK}{\mathrm dt}=\tfrac12\dot mv^2=45\ \text{W}$$

**Step 4 — Heating rate.** The remaining power is dissipated by sliding friction between belt and sand until the sand reaches belt speed.

$$P-\frac{\mathrm dK}{\mathrm dt}=45\ \text{W}$$

**Check:** The *half* is independent of the friction coefficient or the details — a general result for a body accelerated to the speed of its driver by a dissipative contact ✓.

**Answer:** $F=60$ N, $P=90$ W, $\mathrm dK/\mathrm dt=45$ W, heating $=45$ W.

---

#### Problem 3.5 — Chain dropped onto a table

**Given:**
- Chain of linear density $\lambda=0.5\ \text{kg/m}$
- Released from rest hanging vertically, lower end just touching a table
- Landed length $x=0.8\ \text{m}$

**Find:** the force on the table at that moment.

**Solution:**

**Step 1 — Speed of the falling part.** The unlanded part is in free fall, so each link arrives at

$$v=\sqrt{2gx}$$

**Step 2 — Two contributions to the force.** The *weight* of the landed pile is

$$N_1=\lambda gx$$

The momentum stopped per second is

$$N_2=\dot m\,v=(\lambda v)(v)=\lambda v^2=2\lambda gx$$

**Step 3 — Total.**

$$N=3\lambda gx=3(0.5)(9.8)(0.8)=11.8\ \text{N}$$

**Check:** The force is *three times* the weight on the table. Energy is dissipated by the inelastic landing of each link ✓.

**Answer:** $N=11.8$ N.

### Problems to Solve

**3.6** A rocket in free space has exhaust speed $u=3000\ \text{m/s}$. What mass ratio $m_0/m$ is needed to reach $9000\ \text{m/s}$ from rest?

**3.7** A neutron of energy $2\ \text{MeV}$ is slowed by head-on elastic collisions with stationary carbon nuclei ($A=12$). Estimate the minimum number of collisions needed to reach $0.025\ \text{eV}$.

**3.8** A bead slides without friction inside a vertical circular loop of radius $R=0.8\ \text{m}$ with a loose track that it can leave. Released from rest at height $h$, it leaves the loop at the point $30^\circ$ above the horizontal diameter. Find $h$ (above the lowest point).

**3.9** A block of mass $m_1=2\ \text{kg}$ moving at $5\ \text{m/s}$ on a frictionless table hits a spring of constant $k=600\ \text{N/m}$ attached to a stationary block $m_2=3\ \text{kg}$. Find the maximum compression.

**3.10** A raindrop falls through still mist, sweeping up mist droplets so that its radius grows. Assuming the drop remains spherical and the mist is stationary and uniform, show that its acceleration is constant and find it (gravity only, starting from zero size).

**3.11** A shell is fired and would have range $R_0=120\ \text{m}$. At the top of its trajectory it explodes into two equal parts; one piece has zero velocity just afterwards and falls vertically. Where does the other piece land?

---

## 4. Rotation and Rigid-Body Dynamics

### Worked Problems

#### Problem 4.1 — Where to hit the cue ball

**Given:**
- Uniform solid sphere of radius $R$ on a horizontal table
- Horizontal impulse $J$ along a line at height $h$ above the table
- Billiard ball: $R=2.86\ \text{cm}$

**Find:** the height $h$ at which it begins rolling without slipping at once.

**Solution:**

**Step 1 — Linear impulse.**

$$mv=J$$

**Step 2 — Angular impulse about the centre.** A hit above the centre drives forward spin. With $I=\tfrac25mR^2$:

$$I\omega=J(h-R)$$

**Step 3 — Rolling condition $v=\omega R$.**

$$\frac Jm=\frac{J(h-R)R}{\tfrac25mR^2}$$

**Step 4 — Solve.**

$$h-R=\tfrac25R\ \Rightarrow\ h=\tfrac75R$$

**Step 5 — Numbers.**

$$h=\tfrac75(2.86)=4.00\ \text{cm}$$

This is $1.14$ cm above the centre.

**Check:** Striking at the centre ($h=R$) leaves pure sliding; striking above $7R/5$ gives excess spin (it will slip forward then slow) ✓.

**Answer:** $h=7R/5=4.00$ cm above the table.

---

#### Problem 4.2 — The falling hinged rod

**Given:**
- Uniform rod, length $L$, mass $m$, hinged at its lower end
- Released from the vertical

**Find:**
- the angle $\theta$ from the vertical at which the hinge-force component *along* the rod vanishes
- the perpendicular component there

![Hinged rod falling](assets/ch040-rod-hinge.svg)

**Solution:**

**Step 1 — Angular speed from energy.** About the hinge $I=\tfrac13mL^2$.

$$mg\frac L2(1-\cos\theta)=\tfrac12I\omega^2\ \Rightarrow\ \omega^2=\frac{3g(1-\cos\theta)}{L}$$

**Step 2 — Angular acceleration from torque.**

$$mg\frac L2\sin\theta=I\alpha\ \Rightarrow\ \alpha=\frac{3g\sin\theta}{2L}$$

**Step 3 — Acceleration of the centre of mass.** It moves on a circle of radius $L/2$.

$$a_r=\frac{\omega^2L}{2}=\tfrac32g(1-\cos\theta)\quad(\text{toward the hinge})$$

$$a_t=\frac{\alpha L}{2}=\tfrac34g\sin\theta$$

**Step 4 — Force along the rod.** Take $R_r$ as the hinge force along the rod (outward from the hinge positive).

$$mg\cos\theta-R_r=ma_r\ \Rightarrow\ R_r=mg\left(\tfrac52\cos\theta-\tfrac32\right)$$

**Step 5 — Where it vanishes.**

$$\cos\theta=\tfrac35\ \Rightarrow\ \theta=53.1^\circ$$

**Step 6 — Perpendicular component.**

$$mg\sin\theta-R_t=ma_t\ \Rightarrow\ R_t=\tfrac14mg\sin\theta$$

$$R_t(53.1^\circ)=0.2\,mg$$

**Check:** Beyond $53.1^\circ$ the hinge must *pull* along the rod ($R_r<0$). If the "hinge" were a mere support, as for a pencil standing on a table, the foot would be pulled off the table ✓.

**Answer:** $\theta=53.1^\circ$ ($\cos\theta=3/5$), $R_t=0.2\,mg$.

---

#### Problem 4.3 — Walking inward on a turntable

**Given:**
- Platform $I_p=200\ \text{kg·m}^2$, rotating at $\omega_1=1.2\ \text{rad/s}$
- Child of mass $40\ \text{kg}$ walks from $r=2\ \text{m}$ to $r=0.5\ \text{m}$

**Find:**
- the final angular speed
- the work done by the child

**Solution:**

**Step 1 — Moments of inertia.**

$$I_1=200+40(2)^2=360\ \text{kg·m}^2$$

$$I_2=200+40(0.5)^2=210\ \text{kg·m}^2$$

**Step 2 — Angular momentum is conserved.** There is no external torque about the axis.

$$\omega_2=\omega_1\frac{I_1}{I_2}=1.2\times\frac{360}{210}=2.06\ \text{rad/s}$$

**Step 3 — Work equals the change in kinetic energy.**

$$W=\tfrac12(210)(2.057)^2-\tfrac12(360)(1.2)^2$$

$$W=444.3-259.2=185\ \text{J}$$

**Check:** The child does positive work against the "centrifugal" force, which is the reason for the energy gain. The platform's speed-up comes from angular-momentum conservation, not from an outside torque ✓.

**Answer:** $\omega_2=2.06$ rad/s, $W=185$ J.

---

#### Problem 4.4 — Slide then roll

**Given:**
- Uniform solid sphere ($R$, $m$) projected along a rough floor with $v_0=3.5\ \text{m/s}$, no spin
- $\mu=0.2$

**Find:**
- the speed when rolling begins
- the time required
- the fraction of kinetic energy lost

**Solution:**

**Step 1 — Linear deceleration.**

$$\dot v=-\mu g$$

**Step 2 — Angular acceleration.** Friction exerts torque $\mu mgR$ about the centre.

$$I\dot\omega=\mu mgR\ \Rightarrow\ \dot\omega=\frac{5\mu g}{2R}$$

**Step 3 — Rolling begins when $v=\omega R$.**

$$v_0-\mu gt=\frac{5}{2}\mu gt$$

$$t=\frac{2v_0}{7\mu g}=\frac{2(3.5)}{7(0.2)(9.8)}=0.510\ \text{s}$$

**Step 4 — Speed.**

$$v=\frac57v_0=2.5\ \text{m/s}$$

**Step 5 — Shortcut check by angular momentum about a point on the floor.** Friction has no torque about it.

$$mv_0R=mvR+\tfrac25mR^2\omega=\tfrac75mvR\ \Rightarrow\ v=\tfrac57v_0\ ✓$$

**Step 6 — Energy lost.** The final kinetic energy is

$$K_f=\tfrac12\cdot\tfrac75mv^2=\tfrac7{10}m\cdot\tfrac{25}{49}v_0^2=\tfrac5{14}mv_0^2$$

and the initial one is $K_0=\tfrac12mv_0^2$, so

$$\frac{K_0-K_f}{K_0}=1-\frac{5/14}{1/2}=\frac27=28.6\%$$

**Answer:** $v=2.5$ m/s, $t=0.510$ s, $28.6\%$ of the kinetic energy is lost.

### Problems to Solve

**4.5** A thin hoop and a uniform solid sphere roll without slipping from rest down the same $30^\circ$ incline. Find the ratio of their times, $t_{\text{hoop}}/t_{\text{sphere}}$.

**4.6** Disc 1 ($I_1=0.5\ \text{kg·m}^2$) spins at $40\ \text{rad/s}$ and is dropped coaxially onto disc 2 ($I_2=1.5\ \text{kg·m}^2$) at rest; they stick together. Find the final angular speed and the energy lost.

**4.7** A uniform ladder of length $L$ slides down a smooth wall and floor, starting from rest almost vertical. At what height above the floor does its top lose contact with the wall? Evaluate for $L=3.6\ \text{m}$.

**4.8** An Atwood machine has a pulley of mass $M=2\ \text{kg}$ (a uniform disc), with $m_1=3\ \text{kg}$ and $m_2=1\ \text{kg}$ hanging. Find $a$ and both tensions (no slipping).

**4.9** A wheel of mass $0.8\ \text{kg}$, moment of inertia $2.0\times10^{-3}\ \text{kg·m}^2$, spins at $1800$ rpm on a horizontal axle supported at one end, the wheel's centre $0.12\ \text{m}$ from the pivot. Find the precession angular velocity.

**4.10** A uniform rod of length $L=0.9\ \text{m}$ hangs from a frictionless pivot at its top. Where along the rod should a horizontal impulse be applied so that the pivot exerts no impulse?

---

## 5. Gravitation and Orbits

### Worked Problems

#### Problem 5.1 — Falling through a tunnel

**Given:**
- Earth as a uniform sphere, $R=6.371\times10^6\ \text{m}$
- Frictionless straight tunnel between two points, not necessarily through the centre

**Find:**
- show that a capsule oscillates harmonically
- the period

**Solution:**

**Step 1 — Field inside a uniform sphere.** The enclosed mass is proportional to $r^3$, so the field is $\propto M(r)/r^2\propto r$.

$$g(r)=\frac{gr}{R}\quad(\text{directed to the centre})$$

**Step 2 — Geometry.** Let the tunnel pass at perpendicular distance $d$ from the centre, with the capsule at position $s$ along the tunnel from the closest point.

$$r^2=s^2+d^2$$

**Step 3 — Force along the tunnel.**

$$F_s=-m\frac{g}{R}r\cdot\frac sr=-\frac{mg}{R}s$$

This is a Hooke's-law force with $\omega^2=g/R$. The perpendicular component is balanced by the tunnel wall.

**Step 4 — Period.**

$$T=2\pi\sqrt{\frac Rg}=2\pi\sqrt{\frac{6.371\times10^6}{9.8}}=5066\ \text{s}=84.4\ \text{min}$$

It is independent of the tunnel's position.

**Check:** This is also the period of a low circular orbit: the same $84$ minutes ✓.

**Answer:** Simple harmonic motion with $T=2\pi\sqrt{R/g}=84.4$ min.

---

#### Problem 5.2 — Hohmann transfer to geostationary orbit

**Given:**
- Initial circular orbit at $300\ \text{km}$ altitude: $r_1=6.671\times10^6\ \text{m}$
- Geostationary orbit: $r_2=4.216\times10^7\ \text{m}$
- Elliptical transfer orbit tangent to both
- $GM=3.986\times10^{14}\ \text{m}^3/\text{s}^2$

**Find:**
- the two burns $\Delta v_1$, $\Delta v_2$
- the transfer time

![Hohmann transfer ellipse between two circular orbits](assets/ch040-hohmann.svg)

**Solution:**

**Step 1 — Transfer ellipse.** Its semi-major axis is

$$a=\frac{r_1+r_2}{2}=2.442\times10^7\ \text{m}$$

The vis-viva equation $v^2=GM\left(\dfrac2r-\dfrac1a\right)$ gives the speeds.

**Step 2 — First burn at $r_1$.**

$$v_1=\sqrt{GM/r_1}=7.730\ \text{km/s}\quad(\text{circular})$$

$$v_p=\sqrt{GM(2/r_1-1/a)}=10.158\ \text{km/s}\quad(\text{ellipse, perigee})$$

$$\Delta v_1=v_p-v_1=2.428\ \text{km/s}$$

**Step 3 — Second burn at $r_2$.**

$$v_a=\sqrt{GM(2/r_2-1/a)}=1.607\ \text{km/s}\quad(\text{ellipse, apogee})$$

$$v_2=\sqrt{GM/r_2}=3.075\ \text{km/s}\quad(\text{circular})$$

$$\Delta v_2=v_2-v_a=1.468\ \text{km/s}$$

**Step 4 — Total.**

$$\Delta v=\Delta v_1+\Delta v_2=3.895\ \text{km/s}$$

**Step 5 — Transfer time.** It is half the ellipse's period.

$$t=\pi\sqrt{\frac{a^3}{GM}}=\pi\sqrt{\frac{(2.442\times10^7)^3}{3.986\times10^{14}}}=1.90\times10^4\ \text{s}=5.27\ \text{h}$$

**Check:** Both burns are *prograde*, though the satellite ends up *slower*. Raising the orbit means gaining potential energy faster than kinetic energy is lost ✓.

**Answer:** $\Delta v_1=2.428$ km/s, $\Delta v_2=1.468$ km/s (total $3.895$ km/s), $t=5.27$ h.

---

#### Problem 5.3 — Comet speeds

**Given:**
- Perihelion $r_p=0.6\ \text{AU}=8.976\times10^{10}\ \text{m}$, aphelion $r_a=3.4\ \text{AU}=5.086\times10^{11}\ \text{m}$
- $1\ \text{AU}=1.496\times10^{11}\ \text{m}$, $GM_\odot=1.327\times10^{20}\ \text{m}^3/\text{s}^2$

**Find:**
- the speed at perihelion and at aphelion
- the period

**Solution:**

**Step 1 — Conservation laws.**

$$r_pv_p=r_av_a$$

$$\tfrac12v_p^2-\dfrac{GM}{r_p}=\tfrac12v_a^2-\dfrac{GM}{r_a}$$

**Step 2 — Eliminate $v_a=v_pr_p/r_a$.**

$$\tfrac12v_p^2\left(1-\frac{r_p^2}{r_a^2}\right)=GM\left(\frac1{r_p}-\frac1{r_a}\right)$$

$$v_p=\sqrt{\frac{2GM\,r_a}{r_p(r_a+r_p)}}$$

**Step 3 — Numbers.**

$$v_p=50.1\ \text{km/s}$$

$$v_a=v_p\,\frac{0.6}{3.4}=8.85\ \text{km/s}$$

**Step 4 — Period.** The semi-major axis is $a=2.0\ \text{AU}$. Kepler's third law (years, AU) gives

$$T=a^{3/2}=2^{3/2}=2.83\ \text{yr}$$

**Check:** $v_p\cdot r_p=4.50\times10^{15}\ \text{m}^2/\text{s}$ and $v_a\cdot r_a=4.50\times10^{15}\ \text{m}^2/\text{s}$ ✓.

**Answer:** $v_p=50.1$ km/s, $v_a=8.85$ km/s, $T=2.83$ yr.

---

#### Problem 5.4 — Self-energy of a planet

**Given:**
- Uniform sphere of mass $M$ and radius $R$
- For Earth: $M=5.972\times10^{24}\ \text{kg}$, $R=6.371\times10^6\ \text{m}$

**Find:** the gravitational binding energy (the work to disperse it to infinity).

**Solution:**

**Step 1 — Build by shells.** When the radius is $r$, the mass is $m(r)=\tfrac43\pi\rho r^3$. A shell $\mathrm dm=4\pi\rho r^2\,\mathrm dr$ brought from infinity releases energy $G\,m(r)\,\mathrm dm/r$.

$$U=-\int_0^R\frac{G\,\tfrac43\pi\rho r^3\cdot4\pi\rho r^2}{r}\,\mathrm dr=-\frac{16\pi^2G\rho^2}{3}\cdot\frac{R^5}{5}$$

**Step 2 — Express with $M$.** Since $M=\tfrac43\pi\rho R^3$, we have $\rho^2=\dfrac{9M^2}{16\pi^2R^6}$.

$$U=-\frac{3GM^2}{5R}$$

**Step 3 — Earth.**

$$U=-\dfrac{3(6.674\times10^{-11})(5.972\times10^{24})^2}{5(6.371\times10^6)}=-2.24\times10^{32}\ \text{J}$$

**Check:** This is about $4\times10^{11}$ times the world's annual energy consumption ($\sim6\times10^{20}\ \text{J}$) ✓.

**Answer:** $U=-3GM^2/(5R)=-2.24\times10^{32}$ J for Earth.

### Problems to Solve

**5.5** An asteroid is a uniform sphere of radius $5\ \text{km}$ and density $3000\ \text{kg/m}^3$. Find the surface gravity and the escape speed.

**5.6** Find the radius and altitude of a geostationary orbit (sidereal day $86164\ \text{s}$).

**5.7** Two stars with masses $M$ and $3M$ ($M=2\times10^{30}\ \text{kg}$) orbit their centre of mass at separation $d=1\times10^{11}\ \text{m}$. Find the orbital period and the radius of each star's orbit in terms of $d$.

**5.8** Estimate the difference between the Moon's gravitational acceleration on the near and far sides of the Earth, $\Delta g\approx2GM_mR/d^3$, using $M_m=7.35\times10^{22}\ \text{kg}$, $d=3.844\times10^8\ \text{m}$.

**5.9** If the Moon were suddenly stopped in its orbit, how long would it take to fall into Earth, treated as a point mass? Use the degenerate-ellipse argument ($r_0=3.844\times10^8\ \text{m}$). Also find the speed at the centre of a uniform-density Earth for an object dropped through a tunnel from the surface.

**5.10** A uniform sphere of radius $R=1000\ \text{km}$ and density $5000\ \text{kg/m}^3$ has a spherical cavity whose centre is displaced $d=400\ \text{km}$ from the sphere's centre. Find the gravitational field inside the cavity.

---

## 6. Fluids

### Worked Problems

#### Problem 6.1 — Draining a tank

**Given:**
- Cylindrical tank, cross-section $A=0.5\ \text{m}^2$, filled to depth $H=1.8\ \text{m}$
- Hole at the bottom of area $a=2.0\ \text{cm}^2$
- Ideal fluid

**Find:** the time to empty.

**Solution:**

**Step 1 — Torricelli's law.** The exit speed at depth $y$ is

$$v=\sqrt{2gy}$$

**Step 2 — Volume conservation.**

$$-A\dot y=a\sqrt{2gy}$$

**Step 3 — Separate and integrate.**

$$\int_H^0\frac{\mathrm dy}{\sqrt y}=-\frac aA\sqrt{2g}\,t\ \Rightarrow\ 2\sqrt H=\frac aA\sqrt{2g}\,t$$

**Step 4 — Solve for $t$.**

$$t=\frac Aa\sqrt{\frac{2H}{g}}=2500\sqrt{\frac{3.6}{9.8}}=2500(0.606)=1.52\times10^3\ \text{s}$$

**Check:**
- The result is exactly *twice* the time to drain at the initial rate, $t_0=AH/(a\sqrt{2gH})$, because the average speed is half the initial one ✓
- The approximation $A\gg a$ justifies neglecting the surface speed ✓

**Answer:** $t=1.52\times10^3$ s ($\approx25$ min).

---

#### Problem 6.2 — Spinning bucket

**Given:**
- Cylinder of radius $R=0.10\ \text{m}$ containing water
- Spun at $120$ rpm about its axis

**Find:**
- the shape of the free surface
- the height difference between the wall and the axis

**Solution:**

**Step 1 — Pressure gradients in the rotating frame.**

$$\partial_rp=\rho\omega^2r,\qquad \partial_zp=-\rho g$$

**Step 2 — Surface shape.** The surface has constant pressure, so $\mathrm dp=0$.

$$\rho\omega^2r\,\mathrm dr=\rho g\,\mathrm dz\ \Rightarrow\ z=\frac{\omega^2r^2}{2g}\quad(\text{a paraboloid})$$

**Step 3 — Angular speed.**

$$\omega=120\times\frac{2\pi}{60}=12.57\ \text{rad/s}$$

**Step 4 — Height difference.**

$$\Delta z=\frac{\omega^2R^2}{2g}=\frac{157.9\times0.01}{19.6}=0.0806\ \text{m}=8.1\ \text{cm}$$

**Check:** Liquid-mirror telescopes exploit exactly this: a rotating pool of mercury is a perfect parabolic mirror ✓.

**Answer:** $z=\omega^2r^2/2g$ (paraboloid), $\Delta z=8.1$ cm.

---

#### Problem 6.3 — Force and torque on a dam

**Given:**
- Vertical rectangular dam, width $w=50\ \text{m}$
- Water depth $H=12\ \text{m}$

**Find:**
- the total horizontal force
- the torque about the base

**Solution:**

**Step 1 — Pressure.** The gauge pressure at height $y$ above the base is $\rho g(H-y)$.

**Step 2 — Total force.** Integrate over strips $\mathrm dy$.

$$F=\int_0^H\rho g(H-y)w\,\mathrm dy=\tfrac12\rho gwH^2$$

$$F=\tfrac12(1000)(9.8)(50)(144)=3.53\times10^7\ \text{N}$$

**Step 3 — Torque about the base.**

$$\tau=\int_0^H\rho g(H-y)w\,y\,\mathrm dy=\frac{\rho gwH^3}{6}=\frac{FH}{3}=1.41\times10^8\ \text{N·m}$$

**Step 4 — Line of action.** It is at $H/3=4\ \text{m}$ above the base.

**Check:** Doubling the depth multiplies the force by 4 and the torque by 8 — hence the thick base of dams ✓.

**Answer:** $F=3.53\times10^7$ N, $\tau=1.41\times10^8$ N·m.

---

#### Problem 6.4 — Bobbing block

**Given:**
- Cubical block, side $a=0.20\ \text{m}$, density $600\ \text{kg/m}^3$
- Floats in water; pushed down slightly
- Neglect water motion and drag

**Find:** the oscillation period.

**Solution:**

**Step 1 — Floating depth.**

$$h=\frac{600}{1000}(0.20)=0.12\ \text{m}$$

**Step 2 — Restoring force.** A downward displacement $x$ adds buoyant force $\rho_wgAx$, which is restoring. With $m=\rho_bAa$:

$$m\ddot x=-\rho_wgAx\ \Rightarrow\ \omega^2=\frac{\rho_wg}{\rho_ba}=\frac gh$$

**Step 3 — Period.**

$$T=2\pi\sqrt{\frac hg}=2\pi\sqrt{\frac{0.12}{9.8}}=0.695\ \text{s}$$

**Check:** A very light block ($h\to0$) oscillates fast; the period depends only on the submerged depth, not on the size otherwise ✓.

**Answer:** $T=0.695$ s.

---

#### Problem 6.5 — Venturi meter

**Given:**
- Water in a pipe narrowing from diameter $10\ \text{cm}$ to $5\ \text{cm}$
- Mercury manometer ($\rho_{\text{Hg}}=13600\ \text{kg/m}^3$) reads $\Delta h=8.0\ \text{cm}$

**Find:** the flow rate.

![Venturi meter with a mercury manometer](assets/ch040-venturi.svg)

**Solution:**

**Step 1 — Pressure difference.** It supports the *excess* of mercury over water.

$$\Delta P=(\rho_{\text{Hg}}-\rho)g\,\Delta h=12600(9.8)(0.08)=9878\ \text{Pa}$$

**Step 2 — Continuity.**

$$v_1=v_2\frac{A_2}{A_1}=\frac{v_2}{4}$$

**Step 3 — Bernoulli.**

$$\Delta P=\tfrac12\rho(v_2^2-v_1^2)=\tfrac12\rho v_2^2\left(1-\tfrac1{16}\right)$$

$$v_2=\sqrt{\frac{2\Delta P\cdot16}{15\rho}}=\sqrt{\frac{2(9878)(16)}{15(1000)}}=4.59\ \text{m/s}$$

**Step 4 — Flow rate.**

$$Q=A_2v_2=\pi(0.025)^2(4.59)=9.0\times10^{-3}\ \text{m}^3/\text{s}$$

**Answer:** $Q=9.0\times10^{-3}$ m³/s (9.0 L/s).

### Problems to Solve

**6.6** Sea ice has density $917\ \text{kg/m}^3$ and seawater $1025\ \text{kg/m}^3$. What fraction of an iceberg's volume is above water?

**6.7** Water in a U-tube of uniform bore has total column length $L=0.5\ \text{m}$. Find the period of small oscillations of the liquid.

**6.8** A tank of depth $H=1.6\ \text{m}$ stands on level ground and is kept full. A small hole at height $h$ above the ground produces a horizontal jet. Find the $h$ that maximises the horizontal range, and that range. Show that holes at $h$ and $H-h$ give the same range.

**6.9** Find the terminal speed of a steel ball ($r=2.0\ \text{mm}$, $\rho=7800\ \text{kg/m}^3$) in glycerine ($\rho=1260\ \text{kg/m}^3$, $\eta=1.4\ \text{Pa·s}$) using Stokes' law, and check the Reynolds number.

**6.10** Water ($\gamma=0.0728\ \text{N/m}$, zero contact angle) rises in a glass capillary of radius $0.50\ \text{mm}$. Find the height.

**6.11** An open tank on a cart accelerates horizontally at $3\ \text{m/s}^2$. Find the angle of the water surface.

---

## 7. Oscillations

### Worked Problems

#### Problem 7.1 — Large-amplitude pendulum

**Given:** Simple pendulum with amplitude $\theta_0=0.5\ \text{rad}$.

**Find:** the fractional excess of its period over the small-angle value.

**Solution:**

**Step 1 — Energy conservation.**

$$\tfrac12L^2\dot\theta^2=gL(\cos\theta-\cos\theta_0)$$

**Step 2 — Period integral.**

$$T=4\sqrt{\frac Lg}\int_0^{\pi/2}\frac{\mathrm d\phi}{\sqrt{1-k^2\sin^2\phi}},\qquad k=\sin\frac{\theta_0}{2}$$

**Step 3 — Expand the integrand.** Use $(1-k^2\sin^2\phi)^{-1/2}\approx1+\tfrac12k^2\sin^2\phi$ and $\int_0^{\pi/2}\sin^2\phi\,\mathrm d\phi=\pi/4$.

$$T\approx2\pi\sqrt{\frac Lg}\left(1+\frac{k^2}4\right)\approx T_0\left(1+\frac{\theta_0^2}{16}\right)$$

**Step 4 — Numbers.**

$$\frac{\theta_0^2}{16}=\frac{0.25}{16}=0.0156$$

**Check:** The exact elliptic-integral value is $1.59\%$ ✓.

**Answer:** The period is longer by about $1.6\%$.

---

#### Problem 7.2 — Coupled oscillators

**Given:**
- Two equal masses $m=0.5\ \text{kg}$, each tied to a wall by a spring $k=40\ \text{N/m}$
- Joined to each other by a spring $k'=10\ \text{N/m}$
- One mass pulled aside and released

**Find:**
- the normal-mode frequencies
- the beat period

**Solution:**

**Step 1 — Equations of motion.**

$$m\ddot x_1=-kx_1-k'(x_1-x_2)$$

$$m\ddot x_2=-kx_2-k'(x_2-x_1)$$

**Step 2 — In-phase mode.** Add the equations, with $q_+=x_1+x_2$.

$$m\ddot q_+=-kq_+\ \Rightarrow\ \omega_1=\sqrt{k/m}=8.94\ \text{rad/s}$$

**Step 3 — Antiphase mode.** Subtract them, with $q_-=x_1-x_2$.

$$m\ddot q_-=-(k+2k')q_-\ \Rightarrow\ \omega_2=\sqrt{\frac{k+2k'}{m}}=\sqrt{120}=10.95\ \text{rad/s}$$

**Step 4 — Beats.** Releasing one mass excites both modes equally.

$$x_1\propto\cos\omega_1t+\cos\omega_2t=2\cos\frac{\omega_2-\omega_1}2t\cos\frac{\omega_2+\omega_1}2t$$

**Step 5 — Beat period.** The energy swaps between the masses with period

$$T_{\text{beat}}=\frac{2\pi}{\omega_2-\omega_1}=\frac{2\pi}{2.010}=3.13\ \text{s}$$

**Answer:** $\omega_1=8.94$ rad/s (in phase), $\omega_2=10.95$ rad/s (antiphase), $T_{\text{beat}}=3.13$ s.

---

#### Problem 7.3 — Damped oscillator and Q

**Given:**
- $m=0.2\ \text{kg}$, $k=80\ \text{N/m}$
- Damping $F=-bv$ with $b=0.4\ \text{kg/s}$

**Find:**
- the damped frequency
- the quality factor $Q$
- the time for the *energy* to halve

**Solution:**

**Step 1 — Natural frequency and damping rate.**

$$\omega_0=\sqrt{k/m}=20\ \text{rad/s},\qquad \gamma=\frac{b}{2m}=1\ \text{s}^{-1}$$

**Step 2 — Damped frequency.** The solution is $x=Ae^{-\gamma t}\cos\omega't$.

$$\omega'=\sqrt{\omega_0^2-\gamma^2}=\sqrt{400-1}=19.97\ \text{rad/s}$$

**Step 3 — Quality factor.**

$$Q=\frac{\omega_0}{2\gamma}=\frac{m\omega_0}{b}=10$$

**Step 4 — Energy half-life.** The energy is proportional to amplitude squared.

$$E\propto e^{-2\gamma t}=e^{-bt/m}=e^{-2t}$$

$$t_{1/2}=\frac{\ln2}{2}=0.347\ \text{s}$$

**Check:** Over one period $T=0.315\ \text{s}$ the energy falls by the fraction $1-e^{-2\gamma T}=1-e^{-2\pi/Q}\approx47\%$. A high-$Q$ oscillator loses about $2\pi/Q$ of its energy per cycle ✓.

**Answer:** $\omega'=19.97$ rad/s, $Q=10$, $t_{1/2}=0.347$ s.

---

#### Problem 7.4 — Fastest physical pendulum

**Given:**
- Uniform rod of length $L=1.0\ \text{m}$
- Pivoted at a distance $d$ from its centre

**Find:**
- the pivot position giving the shortest period
- that period

**Solution:**

**Step 1 — Moment of inertia about the pivot.**

$$I=\frac{mL^2}{12}+md^2$$

**Step 2 — Period.** The restoring torque is $mgd\sin\theta$.

$$T=2\pi\sqrt{\frac{I}{mgd}}=2\pi\sqrt{\frac{L^2/12+d^2}{gd}}$$

**Step 3 — Minimise.** Let $f(d)=\dfrac{L^2}{12d}+d$.

$$f'=-\frac{L^2}{12d^2}+1=0\ \Rightarrow\ d=\frac{L}{\sqrt{12}}=0.289\ \text{m}$$

**Step 4 — Minimum period.**

$$T_{\min}=2\pi\sqrt{\frac{2d}{g}}=2\pi\sqrt{\frac{2(0.2887)}{9.8}}=1.525\ \text{s}$$

**Check:** At this point the equivalent simple-pendulum length is $I/(md)=2d=0.577\ \text{m}$. The minimum equals a simple pendulum whose length is twice the radius of gyration $k=L/\sqrt{12}$ ✓.

**Answer:** $d=L/\sqrt{12}=0.289$ m, $T_{\min}=1.525$ s.

### Problems to Solve

**7.5** A $0.5\ \text{kg}$ block is released from rest $0.4\ \text{m}$ above a vertical spring ($k=200\ \text{N/m}$) and sticks to its top (no bounce). Find the maximum compression of the spring.

**7.6** Find the period of a pendulum of length $L=1.0\ \text{m}$ in a car accelerating horizontally at $4\ \text{m/s}^2$ (small oscillations about the new equilibrium).

**7.7** A thin hoop of radius $0.5\ \text{m}$ hangs on a nail and oscillates in its own plane. Find the period of small oscillations.

**7.8** A block $m=0.4\ \text{kg}$ on a spring ($k=50\ \text{N/m}$) slides on a rough table ($\mu=0.1$), released from rest at $x=0.10\ \text{m}$. How many half-cycles does it make before stopping, and where does it stop?

**7.9** The block of Problem 7.3 ($m=0.2\ \text{kg}$, $k=80\ \text{N/m}$, $b=0.5\ \text{kg/s}$) is driven by $F_0\cos\omega t$ with $F_0=2\ \text{N}$ at resonance. Find the steady amplitude.

**7.10** Two masses $1\ \text{kg}$ and $3\ \text{kg}$ joined by a spring ($k=300\ \text{N/m}$) lie on a frictionless table. Find the oscillation frequency of the relative motion.

---

## 8. Waves and Sound

### Worked Problems

#### Problem 8.1 — A string and a bucket of water

**Given:**
- String fixed at both ends, tension supplied by a $4\ \text{kg}$ body of density $8000\ \text{kg/m}^3$
- Fundamental in air: $150\ \text{Hz}$

**Find:** the new fundamental when the body is lowered fully into water.

**Solution:**

**Step 1 — Frequency scaling.**

$$f=\frac1{2L}\sqrt{T/\mu}\propto\sqrt T$$

**Step 2 — Tension in water.** In air $T=mg$. In water the buoyant force is $\rho_wVg$ with $V=m/\rho_b$.

$$T'=mg\left(1-\frac{\rho_w}{\rho_b}\right)=mg(1-0.125)=0.875\,mg$$

**Step 3 — New frequency.**

$$f'=150\sqrt{0.875}=140.3\ \text{Hz}$$

**Check:** The mass value cancels, so only the density ratio matters ✓.

**Answer:** $f'=140.3$ Hz.

---

#### Problem 8.2 — Echo and beats from a moving car

**Given:**
- Car at $u=20\ \text{m/s}$ toward a wall, horn $f=500\ \text{Hz}$
- $c=343\ \text{m/s}$

**Find:**
- the echo frequency heard by the driver
- the beat frequency with the horn

**Solution:**

**Step 1 — Wall receives (moving source).**

$$f_w=f\frac{c}{c-u}=500\times\frac{343}{323}=531.0\ \text{Hz}$$

**Step 2 — Driver receives (moving observer, stationary re-emitting source).**

$$f'=f_w\,\frac{c+u}{c}=500\,\frac{c+u}{c-u}=500\times\frac{363}{323}=561.9\ \text{Hz}$$

**Step 3 — Beat frequency.**

$$f_{\text{beat}}=561.9-500=61.9\ \text{Hz}$$

**Check:** For $u\ll c$: $f'\approx f(1+2u/c)=500(1.1166)=558.3\ \text{Hz}$. The exact $561.9\ \text{Hz}$ differs by the second-order term ✓.

**Answer:** $f'=561.9$ Hz, beat frequency $61.9$ Hz.

---

#### Problem 8.3 — Two loudspeakers on a line

**Given:**
- Two identical in-phase speakers $4.0\ \text{m}$ apart, emitting $686\ \text{Hz}$
- $c=343\ \text{m/s}$

**Find:** the number of points of maximum and minimum amplitude *strictly between* them along the line joining them.

**Solution:**

**Step 1 — Wavelength.**

$$\lambda=\frac{343}{686}=0.5\ \text{m}$$

**Step 2 — Path difference.** At a point $x$ from the first speaker:

$$\Delta=|(4-x)-x|=|4-2x|$$

As $x$ goes from $0$ to $4$, the signed difference ranges from $-4$ to $+4$.

**Step 3 — Maxima.** Constructive interference needs $\Delta=n\lambda$ with $|n\lambda|<4$, so $|n|<8$.

$$n=-7,\dots,7\ \Rightarrow\ \mathbf{15\ maxima}$$

These are antinodes of the standing wave, spaced $\lambda/2=0.25\ \text{m}$.

**Step 4 — Minima.** Destructive interference needs $\Delta=(n+\tfrac12)\lambda$ with $|\Delta|<4$.

$$n+\tfrac12\in\{-7.5,\dots,7.5\}\ \Rightarrow\ \mathbf{16\ minima}$$

**Check:** Nodes and antinodes alternate. The two speaker positions themselves have $\Delta=\pm8\lambda$ (maxima, excluded), so the sequence is max, node, ..., node, max. With 15 interior maxima there are $14$ nodes between them plus $2$ outer ones $=16$ ✓.

**Answer:** 15 maxima and 16 minima.

---

#### Problem 8.4 — Resonance tube with end correction

**Given:**
- Tube closed at one end, $500\ \text{Hz}$ fork
- Resonances at air-column lengths $L_1=0.17\ \text{m}$ and $L_2=0.52\ \text{m}$

**Find:**
- the speed of sound
- the end correction

**Solution:**

**Step 1 — Wavelength.** Successive resonances of a closed tube differ by half a wavelength, $L_2-L_1=\lambda/2$.

$$\lambda=2(0.52-0.17)=0.70\ \text{m}$$

**Step 2 — Speed of sound.**

$$c=f\lambda=500\times0.70=350\ \text{m/s}$$

**Step 3 — End correction.** The first resonance satisfies $L_1+e=\lambda/4$.

$$e=0.175-0.17=0.005\ \text{m}=5\ \text{mm}$$

This is about $0.3\times$ the tube radius.

**Check:** Using only the two lengths avoids the unknown end correction. Using one length and assuming $e=0$ would give $c=4fL_1=340\ \text{m/s}$, a 3% error ✓.

**Answer:** $c=350$ m/s, $e=5$ mm.

---

#### Problem 8.5 — A pulse on a hanging rope

**Given:**
- Uniform rope of length $L=10\ \text{m}$ hanging from a ceiling
- Transverse pulse sent from the bottom to the top

**Find:** the transit time.

**Solution:**

**Step 1 — Tension.** At height $y$ above the free end, $T=\mu gy$.

**Step 2 — Wave speed.**

$$v=\sqrt{T/\mu}=\sqrt{gy}$$

**Step 3 — Transit time.**

$$t=\int_0^L\frac{\mathrm dy}{\sqrt{gy}}=\frac{2\sqrt L}{\sqrt g}=2\sqrt{\frac{10}{9.8}}=2.02\ \text{s}$$

**Check:** Free fall from rest over $L$ takes $\sqrt{2L/g}=1.43\ \text{s}$. The pulse time is $\sqrt2$ times that, since $2\sqrt{L/g}=\sqrt2\sqrt{2L/g}$. The wave speed is zero at the free end, so the pulse starts slowly ✓.

**Answer:** $t=2\sqrt{L/g}=2.02$ s.

### Problems to Solve

**8.6** A point source at a distance of $10\ \text{m}$ produces a sound level of $70\ \text{dB}$ (reference $10^{-12}\ \text{W/m}^2$). Find (a) its acoustic power; (b) the distance at which the level is $50\ \text{dB}$.

**8.7** A $600\ \text{Hz}$ source moves in a circle at speed $20\ \text{m/s}$ (radius $5\ \text{m}$). A distant stationary observer hears the sound. Find the maximum and minimum frequencies ($c=343\ \text{m/s}$).

**8.8** A string of linear density $1\ \text{g/m}$ is joined to a string of $4\ \text{g/m}$ under the same tension. A wave travels from the light string into the heavy string. Find the amplitude reflection and transmission coefficients and the fraction of power reflected.

**8.9** A jet flies at $680\ \text{m/s}$ ($c=340\ \text{m/s}$) horizontally at altitude $8.0\ \text{km}$. After it passes directly overhead, how long until the shock wave reaches the observer?

**8.10** Deep-water waves have $v=\sqrt{g\lambda/2\pi}$. Find the phase and group speeds for $\lambda=2.0\ \text{m}$.

**8.11** A guitar string of length $0.60\ \text{m}$ has fundamental $330\ \text{Hz}$. Where from one end must a finger press it to give $440\ \text{Hz}$?

---

## Answer Key

### Section 1 — Kinematics

- **1.6** $R=\dfrac vg\sqrt{v^2+2gh}=38.0\ \text{m}$
  - The optimal angle satisfies $\tan\theta=v/\sqrt{v^2+2gh}$.
  - Or use the envelope of trajectories.
- **1.7** $t=\sqrt{v_1v_2}/g=1.22\ \text{s}$
  - Set $\mathbf v_1\cdot\mathbf v_2=-v_1v_2+g^2t^2=0$.
- **1.8** $160\ \text{m}$
  - The velocity vector $\mathbf u$ rotates on a circle of radius $u$ whose tip is on the end of $\mathbf v$.
  - The resultant is steepest when it is tangent to the circle.
  - $\text{drift}=w\sqrt{v^2-u^2}/u$.
- **1.9** $\rho=4R=1.4\ \text{m}$
  - The top point moves at $2v$.
  - Its acceleration in the centre's frame is $v^2/R$ toward the centre.
  - $\rho=(2v)^2/a_n$.
- **1.10** $t=\sqrt{2h/g}\,\dfrac{1+e}{1-e}=5.75\ \text{s}$; distance $h\dfrac{1+e^2}{1-e^2}=9.11\ \text{m}$
  - Sum the geometric series.
- **1.11** $a_n=3.33\ \text{m/s}^2$, $a_t=2.22\ \text{m/s}^2$
  - $\mathbf a=(0,2\alpha)$.
  - $a_t=\mathbf a\cdot\mathbf v/v$ with $v=3.61\ \text{m/s}$.
  - $a_n=\sqrt{a^2-a_t^2}$.

### Section 2 — Dynamics

- **2.6** $F=\mu mg\,\dfrac{m+M}{M}=8.82\ \text{N}$
  - The plank's maximum acceleration is $\mu mg/M$.
- **2.7** $\cos\theta=g/(\omega^2R)=0.196$, so $\theta=78.7^\circ$
  - Radial: $N\sin\theta=m\omega^2R\sin\theta$.
  - Vertical: $N\cos\theta=mg$.
- **2.8** $T=\dfrac{m\omega^2(L^2-r^2)}{2L}=70.3\ \text{N}$
  - Integrate $\mathrm dT=-\lambda\omega^2r\,\mathrm dr$ with $T(L)=0$.
- **2.9** $F_{\min}=\dfrac{\mu mg}{\sqrt{1+\mu^2}}=91.0\ \text{N}$ at $\tan\phi=\mu$, i.e. $21.8^\circ$ above the horizontal
  - Maximise $\cos\phi+\mu\sin\phi$.
- **2.10** $\tan\theta=\dfrac{1-\mu_f\mu_w}{2\mu_f}=0.9$, so $\theta=42.0^\circ$
  - Take torques about the foot.
  - Include the vertical friction component at the wall.
- **2.11** $a=\dfrac{g(m_2\sin60^\circ-m_1\sin30^\circ)}{m_1+m_2}=3.47\ \text{m/s}^2$; $T=25.1\ \text{N}$
  - The heavier block descends.
  - $T=m_1(g\sin30^\circ+a)$.

### Section 3 — Energy and Momentum

- **3.6** $e^3=20.1$
  - $\Delta v=u\ln(m_0/m)$.
- **3.7** $\approx55$ collisions
  - Each head-on collision multiplies the energy by $((A-1)/(A+1))^2=0.716$.
  - $n=\ln(8\times10^7)/\ln(1/0.716)=54.5$.
- **3.8** $h=R(1+\tfrac32\sin30^\circ)=1.4\ \text{m}$
  - At the departure point $N=0$ gives $v^2=gR\sin30^\circ$.
  - Add energy conservation.
- **3.9** $x=v\sqrt{\mu_r/k}=0.224\ \text{m}$ with $\mu_r=m_1m_2/(m_1+m_2)=1.2\ \text{kg}$
  - At maximum compression the blocks share a velocity.
- **3.10** $a=g/7=1.4\ \text{m/s}^2$
  - $\mathrm d(mv)/\mathrm dt=mg$.
  - $\dot m\propto r^2v$ implies $r\propto x$ (distance), $m\propto x^3$.
  - Try $x=\tfrac12at^2$.
- **3.11** $180\ \text{m}$ from the launch point
  - The explosion is at $R_0/2$.
  - Momentum conservation gives the other piece twice the horizontal speed.
  - It falls for the same time $R_0/(2v_x)$, travelling $R_0$ further.

### Section 4 — Rotation

- **4.5** $t_{\text{hoop}}/t_{\text{sphere}}=\sqrt{2/1.4}=1.195$
  - $a=g\sin\alpha/(1+I/mR^2)$ with $I/mR^2=1$ and $2/5$.
- **4.6** $\omega=10\ \text{rad/s}$, energy lost $300\ \text{J}$
  - $L$ is conserved.
- **4.7** $2L/3=2.4\ \text{m}$
  - While in contact, the centre moves on a circle of radius $L/2$ about the wall–floor corner.
  - $K=\tfrac12\cdot\tfrac{mL^2}{3}\dot\varphi^2$ (instantaneous axis at the corner); energy gives $\dot\varphi^2$.
  - The wall force is $m\ddot x_{\text{cm}}$ with $x_{\text{cm}}=\tfrac L2\sin\varphi$.
  - It vanishes at $\sin\varphi=\tfrac23\sin\varphi_0$.
- **4.8** $a=3.92\ \text{m/s}^2$, $T_1=17.6\ \text{N}$, $T_2=13.7\ \text{N}$
  - $a=(m_1-m_2)g/(m_1+m_2+M/2)$.
- **4.9** $\Omega=mgr/(I\omega)=2.50\ \text{rad/s}$ ($\omega=188.5\ \text{rad/s}$)
- **4.10** $x=2L/3=0.60\ \text{m}$ from the pivot (centre of percussion)
  - Require the net impulse to give the centre velocity $\omega L/2$, with $I\omega=Jx$.

### Section 5 — Gravitation

- **5.5** $g=\tfrac43\pi G\rho R=4.19\times10^{-3}\ \text{m/s}^2$; $v_{\text{esc}}=\sqrt{2gR}=6.48\ \text{m/s}$
- **5.6** $r=4.216\times10^7\ \text{m}$; altitude $35\,790\ \text{km}$
  - $r^3=GMT^2/4\pi^2$.
- **5.7** $T=2\pi\sqrt{d^3/(G\cdot4M)}=8.6\times10^6\ \text{s}\ (99.5\ \text{days})$; radii $3d/4$ (for $M$) and $d/4$ (for $3M$)
- **5.8** $\Delta g\approx1.1\times10^{-6}\ \text{m/s}^2$
- **5.9** $t=\dfrac{\pi}{2\sqrt2}\sqrt{\dfrac{r_0^3}{GM}}\approx4.85\ \text{days}$; central speed in the tunnel $\sqrt{gR}=7.9\ \text{km/s}$
  - Radial fall is a degenerate ellipse with $a=r_0/2$.
  - It takes half the period of that ellipse.
- **5.10** Uniform field $\tfrac43\pi G\rho d=0.559\ \text{m/s}^2$ directed from the cavity centre toward the sphere's centre
  - Superpose a full sphere and a negative-mass sphere.

### Section 6 — Fluids

- **6.6** $1-917/1025=0.105$ (10.5%)
- **6.7** $T=2\pi\sqrt{L/2g}=1.00\ \text{s}$
- **6.8** $h=H/2=0.8\ \text{m}$; range $2\sqrt{h(H-h)}=1.6\ \text{m}$
  - The range $2\sqrt{h(H-h)}$ is symmetric under $h\to H-h$.
- **6.9** $v=\dfrac{2r^2g(\rho_s-\rho_f)}{9\eta}=0.0407\ \text{m/s}$; $Re\approx0.15$, so Stokes' law applies
- **6.10** $h=2\gamma/(\rho gr)=2.97\ \text{cm}$
- **6.11** $\tan\theta=a/g$, so $\theta=17.0^\circ$ (higher at the rear)

### Section 7 — Oscillations

- **7.5** $x=0.167\ \text{m}$
  - Energy: $mg(h+x)=\tfrac12kx^2$.
- **7.6** $T=2\pi\sqrt{L/\sqrt{g^2+a^2}}=1.93\ \text{s}$
- **7.7** $T=2\pi\sqrt{2R/g}=2.01\ \text{s}$
  - $I=2mR^2$ about the nail, $d=R$.
- **7.8** Six half-cycles; it stops $5.9\ \text{mm}$ from equilibrium on the starting side
  - The amplitude drops by $2\mu mg/k=0.0157\ \text{m}$ per half-cycle.
  - Motion stops once the amplitude is below $\mu mg/k=7.84\ \text{mm}$.
- **7.9** $A=F_0/(b\omega_0)=0.20\ \text{m}$
- **7.10** $\omega=\sqrt{k/\mu_r}=20\ \text{rad/s}$ ($\mu_r=0.75\ \text{kg}$), $f=3.18\ \text{Hz}$

### Section 8 — Waves

- **8.6** (a) $P=0.0126\ \text{W}$; (b) $100\ \text{m}$
  - A $20\ \text{dB}$ drop is a factor $10$ in distance for spherical spreading.
- **8.7** $f_{\max}=600\dfrac{343}{343-20}=637\ \text{Hz}$; $f_{\min}=600\dfrac{343}{343+20}=567\ \text{Hz}$
- **8.8** $r=\dfrac{Z_1-Z_2}{Z_1+Z_2}=-\tfrac13$ (inverted), $t=\tfrac23$; power fraction reflected $\tfrac19$
  - $Z=\sqrt{T\mu}$.
- **8.9** $t=h/(v\tan\theta)$ with $\sin\theta=c/v$, giving $20.4\ \text{s}$
- **8.10** $v_{\text{phase}}=1.77\ \text{m/s}$; $v_{\text{group}}=0.883\ \text{m/s}$ (half)
- **8.11** $L'=0.60\times330/440=0.45\ \text{m}$: press $0.45\ \text{m}$ from the bridge end (i.e. $0.15\ \text{m}$ from the other end of the string)
  - $f\propto1/L$.
