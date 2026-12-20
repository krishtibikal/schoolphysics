# Chapter 9 — Momentum, Impulse and Collisions
*Grade 11*

## Learning Goals
By the end of this chapter you will be able to:
- Define **linear momentum** $\vec p=m\vec v$ and write Newton's second law in the general form $\vec F=d\vec p/dt$.
- Define **impulse** $\vec J=\int\vec F\,dt$, prove the impulse–momentum theorem, and use force–time graphs and average forces.
- State and derive the **conservation of linear momentum** for an isolated system from Newton's third law, and apply it to recoil, explosions and sticky collisions.
- Locate the **centre of mass** of discrete and continuous bodies (with integrals), and show that $\vec F_{ext}=M\vec a_{cm}$.
- Classify collisions as elastic, inelastic and perfectly inelastic, and solve one-dimensional collisions using momentum, energy and the **coefficient of restitution**.
- Derive the kinetic-energy loss in terms of the reduced mass and $e$, and the condition for maximum energy transfer.
- Solve two-dimensional collisions using component equations, including the $90^\circ$ rule for equal masses.
- Derive the **rocket equation** and treat other variable-mass systems (conveyor belt, falling chain); analyse the **ballistic pendulum**.

## Key Terms
**linear momentum**, **impulse**, **impulse–momentum theorem**, **isolated system**, **conservation of momentum**, **centre of mass**, **centre-of-mass frame**, **elastic collision**, **inelastic collision**, **perfectly inelastic collision**, **coefficient of restitution**, **reduced mass**, **line of impact**, **variable-mass system**, **thrust**, **exhaust speed**, **ballistic pendulum**.

---

## 1. Momentum and Newton's Second Law
A tennis ball and a truck can both move at $10$ m/s, but stopping the truck is much harder. Speed alone does not measure "quantity of motion"; mass matters too. Newton defined the **momentum**

$$\vec p=m\vec v\quad(\text{kg}\cdot\text{m/s}\ \text{or N}\cdot\text{s}).$$

Momentum is a vector. Newton's own statement of the second law was that the net force equals the rate of change of momentum:

$$\boxed{\vec F_{net}=\frac{d\vec p}{dt}.}$$

For constant mass, $d(m\vec v)/dt=m\,d\vec v/dt=m\vec a$, the familiar form. The momentum form is more general because it also applies when the mass changes (rockets, Section 9) and in relativity.

**Relation to kinetic energy.** $K=\tfrac12mv^2=p^2/2m$. Two bodies with equal momentum can have very different kinetic energies: for equal $p$, the lighter one has more $K$. A bullet and a bowling ball with the same momentum stop in the same time under the same force; the bullet has far more energy.

## 2. Impulse
Rearranging $\vec F=d\vec p/dt$ over a time interval from $t_1$ to $t_2$:

$$\boxed{\vec J\equiv\int_{t_1}^{t_2}\vec F\,dt=\Delta\vec p=\vec p_2-\vec p_1.}$$

This is the **impulse–momentum theorem**. The impulse $\vec J$ (unit N·s $=$ kg·m/s) is the area under the $F$–$t$ graph.

![Impulse as the area under a force–time graph](assets/ch009-impulse-area.svg)

The **average force** over the collision time is $\vec F_{avg}=\vec J/\Delta t$, so

$$F_{avg}\,\Delta t=\Delta p.$$

For a fixed momentum change, *a longer contact time means a smaller force*. That is the physics behind airbags, crumple zones, padded helmets, catching a fast ball by letting your hands "give", and bending knees upon landing. A baseball bat does the reverse: the contact is short, so the force is huge ($10^4$ N).

**Collisions are short.** During a collision the internal contact forces are enormous compared with ordinary external forces (gravity, friction). Over the very short collision time, the impulse of those external forces is negligible. This **impulse approximation** justifies momentum conservation across a collision even for objects on a rough table or under gravity.

**Rebound.** If a ball of mass $m$ hits a wall at speed $v$ and returns at speed $v'$ in the opposite direction, $|J|=m(v+v')$, larger than the impulse for stopping it ($mv$). Take care with signs: choose a positive direction and keep it.

## 3. Conservation of Momentum
Consider two bodies exerting forces on each other. By Newton's third law, $\vec F_{12}=-\vec F_{21}$, so in any short interval the impulses are equal and opposite, and

$$\Delta\vec p_1+\Delta\vec p_2=0.$$

For a system of many particles, the internal forces cancel in pairs, leaving

$$\frac{d\vec P}{dt}=\vec F_{ext},\qquad \vec P=\sum_im_i\vec v_i.$$

**Law of conservation of momentum.** If the net *external* force on a system is zero (an **isolated system**), the total momentum $\vec P$ is constant:

$$\boxed{\sum m_i\vec v_i\ (\text{before})=\sum m_i\vec v_i'\ (\text{after}).}$$

Properties:
- It is a **vector** law; each component is conserved separately. A component is conserved if the external force has no component in that direction (e.g., the horizontal momentum of a projectile that explodes in mid-air).
- It holds whatever the nature of the internal forces (contact, gravitational, electromagnetic), and even if mechanical energy is not conserved.
- Choose the system so that the important forces are internal.

**Recoil.** A gun (mass $M$) fires a bullet ($m$) with velocity $v$: $0=mv+MV\Rightarrow V=-mv/M$. The gun's recoil speed is small because $M\gg m$, but the *momenta* are equal and opposite. The kinetic energies are not: $K_{gun}/K_{bullet}=m/M$, so almost all the energy goes to the light projectile.

**Explosions.** A body at rest explodes into two pieces: the pieces move off in opposite directions with equal momenta. Kinetic energy increases (from stored chemical energy) but momentum is unchanged.

## 4. Centre of Mass
For a system of particles, the **centre of mass** (CM) is the mass-weighted average position:

$$\vec r_{cm}=\frac{\sum m_i\vec r_i}{M},\qquad M=\sum m_i.$$

For a continuous body, replace the sum by an integral:

$$\vec r_{cm}=\frac1M\int\vec r\,dm.$$

The CM is where the body balances; in a uniform gravitational field it coincides with the centre of gravity.

### Motion of the centre of mass
Differentiate: $M\vec v_{cm}=\sum m_i\vec v_i=\vec P$. Differentiate again and use Newton's laws for each particle:

$$\boxed{\vec F_{ext}=M\vec a_{cm}.}$$

The CM moves as if all the mass were concentrated there and all the external forces acted on it, **no matter how complicated the internal motion**. A firework shell exploding in flight: the fragments scatter, but the CM keeps moving along the original parabola (ignoring air resistance). A diver tumbling in the air: the CM follows a parabola, while the body rotates about it.

![Collision in one dimension](assets/ch009-collision-1d.svg)

### Examples of CM positions (uniform bodies)
| Body | CM position |
|---|---|
| Uniform rod, length $L$ | $L/2$ from either end |
| Triangle (lamina) | $h/3$ from base ($h$ = height), the centroid |
| Semicircular wire, radius $R$ | $2R/\pi$ from the centre, on the symmetry axis |
| Semicircular disc | $4R/3\pi$ from the centre |
| Solid hemisphere | $3R/8$ from the centre |
| Hollow hemisphere | $R/2$ from the centre |
| Solid cone/pyramid | $h/4$ from the base |

**Integral recipe.** Choose a mass element $dm$ in terms of the coordinate: for a rod with linear density $\lambda(x)$, $dm=\lambda\,dx$; for a lamina, $dm=\sigma\,dA$. Then $x_{cm}=\int x\,dm/\int dm$. See Examples 10 and 11.

**Tricks.** (i) Use symmetry: the CM lies on any axis or plane of symmetry. (ii) *Composite bodies*: treat each piece as a point mass at its own CM. (iii) *Cut-outs*: treat a hole as a body of *negative* mass.

### Centre-of-mass frame and internal kinetic energy
For two bodies, in the frame moving with the CM the total momentum is zero. The total kinetic energy splits as

$$K=\tfrac12Mv_{cm}^2+K_{rel},\qquad K_{rel}=\tfrac12\mu v_{rel}^2,\quad\mu=\frac{m_1m_2}{m_1+m_2},$$

where $\mu$ is the **reduced mass** and $v_{rel}=\lvert\vec v_1-\vec v_2\rvert$. The CM kinetic energy can never be converted to internal energy by internal forces; only $K_{rel}$ is available for deformation, heat or sound in a collision.

## 5. Collisions: Types
A **collision** is a brief, strong interaction between bodies. Momentum is conserved (isolated system, impulse approximation). Kinetic energy may or may not be.

| Type | Kinetic energy | Examples |
|---|---|---|
| **Elastic** | conserved | billiard balls (nearly), gas molecules, atomic scattering |
| **Inelastic** | decreases (some to heat/sound/deformation) | most real collisions, a rubber ball |
| **Perfectly (completely) inelastic** | maximum loss consistent with momentum: bodies move together | bullet embedding in wood, clay balls sticking |
| **Superelastic** (explosive) | increases | explosions, a spring released |

### Coefficient of restitution
For a collision along a line, define

$$\boxed{e=\frac{v_2'-v_1'}{v_1-v_2}=\frac{\text{speed of separation}}{\text{speed of approach}}\quad(0\le e\le1).}$$

$e=1$ elastic; $e=0$ perfectly inelastic; $0<e<1$ inelastic. $e$ depends on the materials: steel on steel $\approx0.9$; a rubber ball on concrete $\approx0.8$; a tennis ball $\approx0.7$–$0.75$; clay $\approx0$.

**Ball dropped on the floor.** Impact speed $v=\sqrt{2gh}$, rebound speed $v'=ev$, so the rebound height is $h'=e^2h$, giving $e=\sqrt{h'/h}$. After $n$ bounces $h_n=e^{2n}h$.

## 6. One-Dimensional Collisions

### Perfectly inelastic
Bodies stick together: $m_1v_1+m_2v_2=(m_1+m_2)V$,

$$V=\frac{m_1v_1+m_2v_2}{m_1+m_2}=v_{cm}.$$

Kinetic energy lost: $\Delta K=K_f-K_i=-\tfrac12\mu(v_1-v_2)^2$ (all of $K_{rel}$ is lost).

### Elastic, head-on
Two equations: momentum and energy,

$$m_1(v_1-v_1')=m_2(v_2'-v_2),\qquad m_1(v_1^2-v_1'^2)=m_2(v_2'^2-v_2^2).$$

Dividing the second by the first (assuming the velocities change):

$$v_1+v_1'=v_2+v_2'\quad\Longleftrightarrow\quad v_2'-v_1'=v_1-v_2.$$

In an elastic collision the *relative velocity reverses*. Solving with momentum conservation:

$$\boxed{v_1'=\frac{m_1-m_2}{m_1+m_2}v_1+\frac{2m_2}{m_1+m_2}v_2,\qquad v_2'=\frac{2m_1}{m_1+m_2}v_1+\frac{m_2-m_1}{m_1+m_2}v_2.}$$

**Special cases.**
- *Equal masses:* $v_1'=v_2$, $v_2'=v_1$. The velocities are exchanged (Newton's cradle).
- *Target initially at rest* ($v_2=0$): $v_1'=\dfrac{m_1-m_2}{m_1+m_2}v_1$, $v_2'=\dfrac{2m_1}{m_1+m_2}v_1$.
  - $m_1\ll m_2$: $v_1'\approx-v_1$ (ball bounces off a wall) and $v_2'\approx0$.
  - $m_1\gg m_2$: $v_1'\approx v_1$, $v_2'\approx2v_1$ (a truck hits a ping-pong ball: it flies off at twice the truck's speed).
- *Heavy wall of infinite mass:* speed unchanged, direction reversed.

### General $e$
Using momentum and $v_2'-v_1'=e(v_1-v_2)$:

$$v_1'=\frac{m_1v_1+m_2v_2-em_2(v_1-v_2)}{m_1+m_2},\qquad v_2'=\frac{m_1v_1+m_2v_2+em_1(v_1-v_2)}{m_1+m_2}.$$

**Kinetic-energy loss.** In the CM frame, relative speed is $v_{rel}$ before and $ev_{rel}$ after; the CM contribution doesn't change, so

$$\boxed{\Delta K=-\tfrac12\mu(1-e^2)(v_1-v_2)^2.}$$

For $e=1$ no loss; for $e=0$ the full $\tfrac12\mu v_{rel}^2$ is lost.

### Maximum energy transfer
With the target initially at rest and an elastic collision, the fraction of kinetic energy given to the target is

$$\frac{K_2'}{K_1}=\frac{\tfrac12m_2v_2'^2}{\tfrac12m_1v_1^2}=\frac{4m_1m_2}{(m_1+m_2)^2},$$

which is maximal ($=1$) for $m_1=m_2$. This is why moderators in nuclear reactors use light nuclei (hydrogen in water, carbon) to slow neutrons efficiently: for neutron on $^{12}$C the fraction is $48/169=28\%$ per head-on collision.

## 7. Two-Dimensional Collisions
In a 2-D collision (e.g. a glancing billiard shot), momentum is conserved as a vector, so for each axis:

$$m_1v_{1x}+m_2v_{2x}=m_1v_{1x}'+m_2v_{2x}',\qquad m_1v_{1y}+m_2v_{2y}=m_1v_{1y}'+m_2v_{2y}'.$$

That gives two equations for four unknown final components, so one additional piece of information is needed: the direction of one ball, or the energy condition (elastic).

**The line of impact** is the line joining the centres at contact. For smooth bodies the impulse is along that line, so the velocity components *perpendicular* to it are unchanged.

### Equal masses, elastic, target at rest
Momentum: $\vec v_1=\vec v_1'+\vec v_2'$. Energy: $v_1^2=v_1'^2+v_2'^2$. Squaring the first and comparing, $2\vec v_1'\cdot\vec v_2'=0$, so

$$\vec v_1'\perp\vec v_2'.$$

The balls leave at $90^\circ$ to each other (unless head-on, where one stops).

![Elastic collision of equal masses in 2-D](assets/ch009-2d-collision.svg)

### Perfectly inelastic 2-D
Bodies stick: $\vec V=(\sum m_i\vec v_i)/M$. Compute $V_x$, $V_y$ and combine.

## 8. Ballistic Pendulum
A ballistic pendulum measures a bullet's speed. A bullet of mass $m$ and speed $v$ embeds in a block of mass $M$ hanging on strings; the block swings up by height $h$.

![Ballistic pendulum](assets/ch009-ballistic-pendulum.svg)

**Stage 1 — collision** (very short; momentum is conserved but energy is not):

$$mv=(m+M)V$$

**Stage 2 — swing** (energy is conserved):

$$\tfrac12(m+M)V^2=(m+M)gh\quad\Rightarrow\quad V=\sqrt{2gh}$$

$$\boxed{v=\frac{m+M}{m}\sqrt{2gh}.}$$

The fraction of kinetic energy retained after the collision is $m/(m+M)$, which is tiny for $M\gg m$; most of the bullet's energy turns into heat and deformation. One cannot use energy conservation from the bullet's arrival to the top; it applies only after the collision.

## 9. Variable-Mass Systems and Rockets
Newton's law $\vec F=m\vec a$ applies to systems of *constant* mass. If the mass changes, apply $\vec F_{ext}=d\vec P/dt$ to a fixed collection of particles.

### The rocket equation
A rocket of mass $m$ moves with velocity $v$. In time $dt$ it ejects exhaust of mass $-dm$ ($dm<0$, since the rocket loses mass) at speed $u$ *relative to the rocket*, so the exhaust has velocity $v-u$ in the original frame. With no external forces, momentum before $=$ after:

$$mv=(m+dm)(v+dv)+(-dm)(v-u).$$

Expand and drop the second-order term $dm\,dv$:

$$mv=mv+m\,dv+v\,dm-v\,dm+u\,dm$$

This simplifies to

$$m\,dv=-u\,dm.$$

Integrate from the initial mass $m_0$ to $m$:

$$\boxed{\Delta v=u\ln\frac{m_0}{m}.}$$

**Insights.**
- The velocity gain depends on the exhaust speed and the *mass ratio* logarithmically, so doubling $\Delta v$ requires squaring the mass ratio. That is why rockets are mostly fuel and why they are built in stages.
- **Thrust** (force on the rocket from the exhaust): $F_{thrust}=u\left\lvert\dfrac{dm}{dt}\right\rvert$.
- With gravity (vertical launch, constant $g$ and constant burn rate): $m\,dv/dt=-u\,dm/dt-mg$, so $v=u\ln(m_0/m)-gt$. Liftoff needs $u\lvert dm/dt\rvert>m_0g$.
- Typical chemical rockets have $u\approx2$–$4.5$ km/s; low-Earth orbit needs $\Delta v\approx9.4$ km/s including losses, hence multiple stages.

### Conveyor belt
Mass is dropped onto a belt moving at constant velocity $v$ at a rate $dm/dt$. The belt must supply $F=v\,dm/dt$ to give the new material momentum. The power the motor supplies is $Fv=v^2\,dm/dt$, but the kinetic energy of the sand grows at only $\tfrac12v^2\,dm/dt$; the other half is dissipated as heat by friction between the sand and the belt while it speeds up.

### Falling chain
A chain falling onto a scale exerts a force $\lambda gy+\lambda v^2$ at the moment when a length $y$ has landed: the weight of the pile plus the momentum rate of the arriving links. With $v^2=2gy$ (free fall from rest), $F=3\lambda gy=3\,(\text{weight of pile})$ (see problem C4).

---

## Worked Examples

### Example 1 — Baseball

**Given:**
- $m = 0.145$ kg
- Incoming speed $40$ m/s, outgoing speed $50$ m/s (opposite direction)
- Contact time $\Delta t = 1.2$ ms

**Find:**
- impulse $J$
- average force $F_{avg}$

**Solution:**

**Step 1 — Momenta.** Take the outgoing direction as positive.

$$p_1 = -0.145\times40 = -5.80\ \text{N·s}$$

$$p_2 = +0.145\times50 = +7.25\ \text{N·s}$$

**Step 2 — Impulse.** Impulse equals the change in momentum.

$$J = p_2 - p_1 = 7.25-(-5.80) = 13.05\ \text{N·s}$$

**Step 3 — Average force.**

$$F_{avg} = \frac{J}{\Delta t} = \frac{13.05}{0.0012} = 1.09\times10^4\ \text{N}$$

**Check:** The ball's weight is $1.42$ N, so the force is about $750\times$ its weight, typical of bat–ball contact ✓

**Answer:** $J = 13.05$ N·s, $F_{avg} = 1.09\times10^4$ N.

### Example 2 — Force varying with time (calculus)

**Given:**
- $F = F_0\sin(\pi t/\tau)$ for $0\le t\le\tau$
- $F_0 = 600$ N, $\tau = 0.020$ s
- $m = 0.200$ kg, initially at rest

**Find:**
- impulse $J$
- final speed $v$

**Solution:**

**Step 1 — Integrate the force over time.**

$$J = \int_0^\tau F_0\sin\!\left(\frac{\pi t}{\tau}\right)dt = \frac{F_0\tau}{\pi}\Big[-\cos\frac{\pi t}{\tau}\Big]_0^\tau = \frac{2F_0\tau}{\pi}$$

**Step 2 — Substitute numbers.**

$$J = \frac{2\times600\times0.020}{\pi} = 7.64\ \text{N·s}$$

**Step 3 — Final speed.** The ball starts from rest, so $J = mv$.

$$v = \frac{J}{m} = \frac{7.64}{0.200} = 38.2\ \text{m/s}$$

**Check:** $F_{avg} = J/\tau = 382$ N $=\tfrac2\pi F_0 = 0.637F_0$ ✓ (the average of a half-sine).

**Answer:** $J = 7.64$ N·s, $v = 38.2$ m/s.

### Example 3 — Recoil

**Given:**
- Gun $M = 4.0$ kg
- Bullet $m = 0.020$ kg, $v = 500$ m/s

**Find:**
- recoil speed of the gun
- ratio of kinetic energies

**Solution:**

**Step 1 — Recoil speed.** The gun and bullet start at rest, so total momentum stays zero.

$$0 = mv + MV$$

$$V = -\frac{mv}{M} = -\frac{0.020\times500}{4.0} = -2.5\ \text{m/s}$$

**Step 2 — Kinetic-energy ratio.**

$$\frac{K_{gun}}{K_{bullet}} = \frac{m}{M} = \frac{0.020}{4.0} = 0.005$$

**Check:** $K_{bullet} = 2500$ J and $K_{gun} = 12.5$ J, and $12.5/2500 = 0.005$ ✓

**Answer:** Recoil speed $2.5$ m/s (backward); $K_{gun}/K_{bullet} = 0.005$.

### Example 4 — Elastic head-on

**Given:**
- $m_1 = 3.0$ kg at $v_1 = +4.0$ m/s
- $m_2 = 1.0$ kg at $v_2 = -2.0$ m/s (moving toward $m_1$)
- Elastic collision

**Find:** final velocities $v_1'$ and $v_2'$.

**Solution:**

**Step 1 — Choose a direction.** Take the $3.0$ kg block's direction as positive, so $v_2$ is negative.

**Step 2 — Final velocity of block 1.**

$$v_1' = \frac{(m_1-m_2)v_1 + 2m_2v_2}{m_1+m_2} = \frac{(3-1)(4.0)+2(1)(-2.0)}{4} = \frac{8-4}{4} = 1.0\ \text{m/s}$$

**Step 3 — Final velocity of block 2.**

$$v_2' = \frac{2m_1v_1 + (m_2-m_1)v_2}{m_1+m_2} = \frac{2(3)(4.0)+(1-3)(-2.0)}{4} = \frac{24+4}{4} = 7.0\ \text{m/s}$$

**Check:**
- Momentum: $12-2=10$ before and $3+7=10$ after ✓
- Energy: $24+2=26$ J before and $1.5+24.5=26$ J after ✓
- Relative speed: $6.0$ m/s before and $6.0$ m/s after ✓

**Answer:** $v_1' = 1.0$ m/s, $v_2' = 7.0$ m/s.

### Example 5 — Car crash

**Given:**
- $m_1 = 1500$ kg at $20$ m/s
- $m_2 = 1000$ kg at rest
- The cars lock together

**Find:**
- common speed $V$
- energy lost

**Solution:**

**Step 1 — Common speed.** Momentum is conserved in a perfectly inelastic collision.

$$V = \frac{m_1v_1}{m_1+m_2} = \frac{1500\times20}{2500} = 12\ \text{m/s}$$

**Step 2 — Kinetic energies before and after.**

$$K_i = \tfrac12(1500)(20)^2 = 3.0\times10^5\ \text{J}$$

$$K_f = \tfrac12(2500)(12)^2 = 1.8\times10^5\ \text{J}$$

**Step 3 — Energy lost.**

$$\Delta K = 3.0\times10^5 - 1.8\times10^5 = 1.2\times10^5\ \text{J}\quad(40\%)$$

**Check:** With $\mu = \dfrac{1500\times1000}{2500} = 600$ kg, the loss is $\tfrac12\mu v^2$.

$$\tfrac12\times600\times20^2 = 1.2\times10^5\ \text{J}\ ✓$$

**Answer:** $V = 12$ m/s; energy lost $1.2\times10^5$ J ($40\%$).

### Example 6 — Bouncing ball

**Given:**
- Dropped from $h = 2.0$ m
- Rebounds to $h' = 1.4$ m

**Find:**
- coefficient of restitution $e$
- height after three bounces

**Solution:**

**Step 1 — Restitution.** Since $h' = e^2h$:

$$e = \sqrt{\frac{h'}{h}} = \sqrt{\frac{1.4}{2.0}} = 0.837$$

**Step 2 — Height after three bounces.** Each bounce multiplies the height by $e^2 = 0.70$.

$$h_3 = h\,e^{6} = 2.0\times(0.70)^3 = 0.686\ \text{m}$$

**Check:** $0.70^3 = 0.343$ and $2.0\times0.343 = 0.686$ ✓

**Answer:** $e = 0.837$, $h_3 = 0.686$ m.

### Example 7 — Equal-mass 2-D collision

**Given:**
- $m_1 = m_2 = 1.0$ kg
- $v_1 = 5.0$ m/s, target at rest
- Elastic; ball 1 leaves at $30^\circ$ to its original direction

**Find:**
- final speeds
- direction of ball 2

**Solution:**

**Step 1 — Direction of ball 2.** For equal masses in an elastic collision with a stationary target, the outgoing velocities are perpendicular (the $90^\circ$ rule).

$$\theta_2 = 90^\circ - 30^\circ = 60^\circ\ \text{(on the other side)}$$

**Step 2 — Final speeds.** Each speed is the component of $\vec v_1$ along its own direction.

$$v_1' = 5.0\cos30^\circ = 4.33\ \text{m/s}$$

$$v_2' = 5.0\sin30^\circ = 2.50\ \text{m/s}$$

**Check:**
- Energy: $4.33^2+2.50^2 = 18.75+6.25 = 25 = 5.0^2$ ✓
- Momentum along the original line: $4.33\cos30^\circ+2.50\cos60^\circ = 3.75+1.25 = 5.0$ ✓
- Transverse momentum: $4.33\sin30^\circ-2.50\sin60^\circ = 2.165-2.165 = 0$ ✓

**Answer:** $v_1' = 4.33$ m/s, $v_2' = 2.50$ m/s, ball 2 at $60^\circ$ on the opposite side of the original line.

### Example 8 — Ballistic pendulum

**Given:**
- Bullet $m = 10$ g $= 0.010$ kg
- Block $M = 2.0$ kg
- Swing height $h = 0.12$ m

**Find:**
- bullet speed $v$
- fraction of energy retained after impact

**Solution:**

**Step 1 — Speed just after impact.** Energy is conserved during the swing.

$$V = \sqrt{2gh} = \sqrt{2\times9.8\times0.12} = 1.534\ \text{m/s}$$

**Step 2 — Bullet speed.** Momentum is conserved during the collision.

$$v = \frac{m+M}{m}\,V = \frac{2.010}{0.010}\times1.534 = 308\ \text{m/s}$$

**Step 3 — Energy retained.**

$$\frac{K_f}{K_i} = \frac{m}{m+M} = \frac{0.010}{2.010} = 0.50\%$$

**Check:** $\tfrac12(2.01)(1.534)^2 = 2.37$ J and $\tfrac12(0.010)(308)^2 = 474$ J, and $2.37/474 = 0.50\%$ ✓

**Answer:** $v = 308$ m/s; $0.50\%$ of the energy is retained.

### Example 9 — Rocket

**Given:**
- $m_0 = 500$ kg, $300$ kg of fuel burned in $60$ s (final mass $200$ kg)
- Exhaust speed $u = 2000$ m/s
- $g = 9.8$ m/s²

**Find:**
- $\Delta v$ in space
- thrust
- $v$ for a vertical launch

**Solution:**

**Step 1 — Velocity gain in space.**

$$\Delta v = u\ln\frac{m_0}{m} = 2000\ln\frac{500}{200} = 2000\times0.9163 = 1833\ \text{m/s}$$

**Step 2 — Burn rate and thrust.**

$$\left|\frac{dm}{dt}\right| = \frac{300}{60} = 5.0\ \text{kg/s}$$

$$F_{thrust} = u\left|\frac{dm}{dt}\right| = 2000\times5.0 = 10\,000\ \text{N}$$

**Step 3 — Liftoff condition.** Compare thrust with the initial weight.

$$m_0g = 500\times9.8 = 4900\ \text{N} < 10\,000\ \text{N}$$

So the rocket lifts off.

**Step 4 — Vertical launch.** Ignore the variation of $g$.

$$v = \Delta v - gt = 1833 - 9.8\times60 = 1245\ \text{m/s}$$

**Check:** The initial acceleration is positive ✓

$$a_0 = \frac{10000-4900}{500} = 10.2\ \text{m/s}^2$$

**Answer:** $\Delta v = 1833$ m/s, thrust $= 10\,000$ N, $v = 1245$ m/s at burnout.

### Example 10 — CM of a non-uniform rod (calculus)

**Given:**
- Rod of length $L$ with linear density $\lambda = kx$ ($x$ measured from one end)
- $L = 1.5$ m

**Find:** the centre of mass $x_{cm}$.

**Solution:**

**Step 1 — Total mass.**

$$M = \int_0^L kx\,dx = \tfrac12kL^2$$

**Step 2 — First moment.**

$$\int x\,dm = \int_0^L kx^2\,dx = \tfrac13kL^3$$

**Step 3 — Centre of mass.**

$$x_{cm} = \frac{kL^3/3}{kL^2/2} = \frac{2L}{3}$$

**Step 4 — Numbers.**

$$x_{cm} = \frac{2(1.5)}{3} = 1.0\ \text{m}$$

**Check:** The CM lies toward the denser end, beyond the midpoint $L/2 = 0.75$ m ✓

**Answer:** $x_{cm} = 2L/3 = 1.0$ m from the light end.

### Example 11 — CM of a semicircular wire (calculus)

**Given:** A uniform thin wire bent into a semicircle of radius $R$ ($R = 0.30$ m).

**Find:** the centre-of-mass position $y_{cm}$.

**Solution:**

**Step 1 — Set up.** Put the centre at the origin and let $\theta$ run from $0$ to $\pi$.

$$dm = \lambda R\,d\theta,\qquad y = R\sin\theta,\qquad M = \lambda\pi R$$

**Step 2 — Integrate.**

$$y_{cm} = \frac{1}{\lambda\pi R}\int_0^\pi R\sin\theta\,(\lambda R\,d\theta) = \frac{R}{\pi}\big[-\cos\theta\big]_0^\pi = \frac{2R}{\pi}$$

**Step 3 — Numbers.**

$$y_{cm} = \frac{2(0.30)}{\pi} = 0.19\ \text{m}$$

**Check:** $2/\pi = 0.64 < 1$ ✓. The CM is inside the "bowl", not on the wire itself.

**Answer:** $y_{cm} = 2R/\pi = 0.19$ m from the centre.

### Example 12 — Person on a boat

**Given:**
- Person $m = 70$ kg, boat $M = 140$ kg
- Boat length $4.0$ m, initially at rest in still water (no drag)

**Find:** how far the boat moves when she walks to the other end.

**Solution:**

**Step 1 — Use the fixed centre of mass.** There is no external horizontal force, so the CM stays put. Let the person move $\Delta x$ and the boat $\Delta X$ relative to the water.

$$m\Delta x + M\Delta X = 0$$

**Step 2 — Relative displacement.**

$$\Delta x - \Delta X = 4.0\ \text{m}$$

**Step 3 — Solve for the boat.**

$$\Delta X = -\frac{m}{m+M}(4.0) = -\frac{70}{210}(4.0) = -1.33\ \text{m}$$

**Step 4 — Person's displacement.**

$$\Delta x = 4.0 - 1.33 = 2.67\ \text{m}$$

**Check:** $70(2.67) = 140(1.33) = 187$ kg·m, so the mass-weighted displacements cancel ✓

**Answer:** The boat moves $1.33$ m opposite to her walk; she moves $2.67$ m relative to the water.

### Example 13 — Sand on a conveyor belt

**Given:**
- Sand dropped at $dm/dt = 20$ kg/s
- Belt speed $v = 2.0$ m/s

**Find:**
- force on the belt
- motor power
- power going into kinetic energy

**Solution:**

**Step 1 — Force on the belt.** The belt must supply the momentum given to the new sand.

$$F = v\frac{dm}{dt} = 2.0\times20 = 40\ \text{N}$$

**Step 2 — Motor power.**

$$P = Fv = 40\times2.0 = 80\ \text{W}$$

**Step 3 — Rate of gain of kinetic energy.**

$$\frac{dK}{dt} = \tfrac12\frac{dm}{dt}v^2 = \tfrac12(20)(2.0)^2 = 40\ \text{W}$$

**Check:** The other $80-40 = 40$ W is dissipated as heat by friction as the sand slides and speeds up ✓

**Answer:** $F = 40$ N, $P = 80$ W, $dK/dt = 40$ W.

---

## Common Mistakes
- Forgetting that momentum is a vector: mixing up signs in one dimension (a rebounding ball has a *change* of $m(v+v')$, not $m(v-v')$).
- Using conservation of kinetic energy for all collisions; it holds only for elastic ones. Momentum holds for all (isolated) collisions.
- Using conservation of momentum with a net external force (e.g., during the swing of a ballistic pendulum, where gravity and string tension act).
- Applying energy conservation to the bullet–block collision itself in the ballistic pendulum.
- Writing $F=m\,dv/dt$ for a variable-mass body; start from $F_{ext}=dP/dt$ for a well-defined system.
- Confusing $e=(v_2'-v_1')/(v_1-v_2)$ (a ratio of relative speeds) with the ratio of final to initial speed of one body.
- Forgetting the target's recoil: even a "fixed" wall absorbs momentum, though negligible energy.
- Taking the centre of mass of a hollow body (semicircular wire, hemispherical shell) to be at the same place as for a solid one.
- Assuming that the impulse equals the force; $J$ is a force *times time*.
- Using a relative exhaust speed $u$ incorrectly: $u$ is relative to the rocket, not the ground.

---

## Practice Sets

### Level A — Basic
1. Find the momentum of a $1500$ kg car moving at $20$ m/s.
2. A $0.15$ kg ball is accelerated from rest to $30$ m/s. Find the impulse.
3. A $50$ N force acts for $0.20$ s. Find the impulse.
4. A $2.0$ kg block at $3.0$ m/s collides with a stationary $1.0$ kg block and they stick. Find the speed afterward.
5. Skaters of mass $60$ kg and $40$ kg push apart from rest. The $60$ kg skater moves at $2.0$ m/s. Find the other's speed.
6. Find the CM of a $2$ kg mass at $x=0$ and a $6$ kg mass at $x=4$ m.
7. A $0.5$ kg ball hits a wall at $10$ m/s and rebounds at $8.0$ m/s. Find the impulse and the average force if contact lasts $0.010$ s.
8. A $5.0$ kg rifle fires a $0.010$ kg bullet at $600$ m/s. Find the recoil speed of the rifle.
9. Two bodies approach at $5.0$ m/s and separate at $3.0$ m/s. Find $e$.
10. A $4000$ kg truck at $10$ m/s hits a stationary $1000$ kg car and they move together. Find the speed.
11. A rocket expels gas at $3000$ m/s at $4.0$ kg/s. Find the thrust.
12. A $2.0$ kg bag is dropped vertically onto a $4.0$ kg cart moving at $3.0$ m/s horizontally (frictionless). Find the new speed.

### Level B — Standard
1. A $4.0$ kg block at $5.0$ m/s collides elastically with a stationary $1.0$ kg block. Find both final velocities.
2. Two $2.0$ kg carts, one at $+3.0$ m/s and one at $-1.0$ m/s, collide elastically head-on. Find final velocities.
3. A $2.0$ kg block at $6.0$ m/s hits a stationary $4.0$ kg block with $e=0.50$. Find the final velocities and the kinetic energy lost.
4. An $8.0$ g bullet hits a $1.5$ kg ballistic-pendulum block and the block rises $0.20$ m. Find the bullet's speed.
5. A $3.0$ kg object moving east at $4.0$ m/s collides and sticks with a $2.0$ kg object moving north at $5.0$ m/s. Find the final speed and direction.
6. A rocket needs $\Delta v=3000$ m/s with exhaust speed $2500$ m/s. Find the mass ratio and the fraction of initial mass that is fuel.
7. Masses of $1$, $2$ and $3$ kg are at $(0,0)$, $(2,0)$ and $(0,3)$ m. Find the CM.
8. A $0.060$ kg tennis ball hits a wall perpendicularly at $12$ m/s, rebounds with $e=0.80$, and the contact lasts $5.0$ ms. Find the average force.
9. A $60$ kg person walks $3.0$ m from one end to the other of a $120$ kg canoe at rest in still water. How far does the canoe move?
10. A hose sends $2.0$ kg/s of water at $25$ m/s horizontally into a wall. Find the force on the wall if (a) the water stops, (b) it rebounds with the same speed.
11. A $60$ kg skater on frictionless ice throws a $2.0$ kg ball at $10$ m/s. Find her recoil speed.
12. A $2.0$ kg block at $6.0$ m/s collides and sticks with a stationary $3.0$ kg block. Find the energy lost, and as a percentage.

### Level C — Challenge
1. A particle of mass $m_1$ scatters elastically from a stationary particle of mass $m_2<m_1$. Show that the maximum deflection angle of the incident particle satisfies $\sin\theta_{max}=m_2/m_1$.
2. Show that in a head-on elastic collision with the target at rest, the fraction of kinetic energy transferred is $4m_1m_2/(m_1+m_2)^2$. Evaluate for a neutron on a $^{12}$C nucleus ($m_2/m_1=12$) and on a proton ($m_2/m_1=1$).
3. A rocket launched vertically has initial mass $m_0$, burns fuel at a constant rate $\mu$ and exhaust speed $u$ relative to the rocket. Find $v(t)$ (assume constant $g$) and the condition for liftoff.
4. A uniform chain of mass $m$ and length $L$ is held with its lower end just touching a scale, then released. Find the scale reading when a length $y$ has landed.
5. Two blocks of masses $m_1$, $m_2$ joined by a spring $k$ lie on a frictionless table. $m_1$ is given a speed $v_0$ toward the spring while $m_2$ is at rest. Find the maximum compression and the speed of the CM.
6. A ball is dropped from height $h$ and bounces with restitution $e$ on a horizontal floor. Find the total distance travelled and the total time until it comes to rest.
7. A disc of radius $R$ moving with speed $v$ collides elastically with an identical stationary smooth disc, the line of motion of the first being displaced by an impact parameter $b$ from the centre of the second. Find the speeds after the collision and the deflection angle of the first.
8. A projectile is launched at $50$ m/s at $60^\circ$ above the horizontal. At the top of its path it explodes into two equal fragments; one falls vertically down from rest (relative to the ground). Find where the other fragment lands (ground level, $g=9.8$ m/s²).

---

## Chapter Summary
- $\vec p=m\vec v$; $\vec F_{net}=d\vec p/dt$; impulse $\vec J=\int\vec F\,dt=\Delta\vec p$ (area under $F$–$t$).
- For an isolated system, total momentum is conserved (vector, component-wise), even when $K$ is not.
- $\vec r_{cm}=\sum m_i\vec r_i/M$ (or $\int\vec r\,dm/M$); $\vec F_{ext}=M\vec a_{cm}$.
- Elastic collisions conserve $K$ and reverse the relative velocity; $e=$ speed of separation / speed of approach.
- 1-D elastic: $v_1'=\frac{m_1-m_2}{m_1+m_2}v_1+\frac{2m_2}{m_1+m_2}v_2$; loss in any collision $\Delta K=-\tfrac12\mu(1-e^2)v_{rel}^2$.
- Equal masses, elastic, target at rest in 2-D: the outgoing velocities are perpendicular.
- Ballistic pendulum: $v=\frac{m+M}{m}\sqrt{2gh}$.
- Rocket: $m\,dv=-u\,dm$, $\Delta v=u\ln(m_0/m)$, thrust $=u\lvert dm/dt\rvert$.

## Formula Sheet
| Quantity | Equation | Symbols |
|---|---|---|
| Momentum | $\vec p=m\vec v$, $K=p^2/2m$ | |
| Second law | $\vec F=d\vec p/dt$ | |
| Impulse | $\vec J=\int\vec F\,dt=\Delta\vec p=\vec F_{avg}\Delta t$ | N·s |
| Conservation | $\sum m_i\vec v_i=\sum m_i\vec v_i'$ | isolated system |
| Centre of mass | $\vec r_{cm}=\frac1M\sum m_i\vec r_i=\frac1M\int\vec r\,dm$ | |
| CM motion | $\vec F_{ext}=M\vec a_{cm}$ | |
| Restitution | $e=(v_2'-v_1')/(v_1-v_2)$ | $0\le e\le1$ |
| Elastic 1-D | $v_1'=\frac{(m_1-m_2)v_1+2m_2v_2}{m_1+m_2}$ | |
| Perfectly inelastic | $V=\frac{m_1v_1+m_2v_2}{m_1+m_2}$ | |
| Energy loss | $\Delta K=-\tfrac12\mu(1-e^2)(v_1-v_2)^2$ | $\mu=\frac{m_1m_2}{m_1+m_2}$ |
| Energy transfer | $\frac{K_2'}{K_1}=\frac{4m_1m_2}{(m_1+m_2)^2}$ | target at rest, elastic |
| Ballistic pendulum | $v=\frac{m+M}{m}\sqrt{2gh}$ | |
| Rocket | $\Delta v=u\ln(m_0/m)$; $F=u\lvert dm/dt\rvert$ | $u$ exhaust speed |
| Rocket with gravity | $v=u\ln(m_0/m)-gt$ | |
| Bounce | $h'=e^2h$ | |

## Answer Key

**Level A**
- **A1.** $3.0\times10^4$ kg·m/s
- **A2.** $4.5$ N·s
- **A3.** $10$ N·s
- **A4.** $2.0$ m/s
- **A5.** $3.0$ m/s
- **A6.** $x_{cm} = 3.0$ m
- **A7.** $J = 0.5(10+8) = 9.0$ N·s, $F_{avg} = 900$ N
- **A8.** $1.2$ m/s
- **A9.** $e = 3.0/5.0 = 0.60$
- **A10.** $8.0$ m/s
- **A11.** $12\,000$ N
- **A12.** $2.0$ m/s

**Level B**
- **B1.** $v_1' = 3.0$ m/s, $v_2' = 8.0$ m/s
- **B2.** They exchange velocities: $-1.0$ m/s and $+3.0$ m/s
- **B3.** $v_1' = 0$, $v_2' = 3.0$ m/s; loss $= 36-18 = 18$ J
- **B4.** $v = \dfrac{1.508}{0.008}\sqrt{2\times9.8\times0.20} = 373$ m/s
- **B5.** $p_x = 12$, $p_y = 10$ kg·m/s, so $V = \sqrt{12^2+10^2}/5 = 3.12$ m/s at $39.8^\circ$ north of east
- **B6.** $m_0/m = e^{1.2} = 3.32$; fuel fraction $= 1-1/3.32 = 0.70$
- **B7.** $x_{cm} = 4/6 = 0.667$ m, $y_{cm} = 9/6 = 1.50$ m
- **B8.** $\Delta v = 12+9.6 = 21.6$ m/s, $F = 0.060\times21.6/0.0050 = 259$ N
- **B9.** The canoe moves $1.0$ m opposite to the walker
- **B10.** (a) $\dot mv = 50$ N; (b) $100$ N
- **B11.** $V = 2.0\times10/60 = 0.33$ m/s
- **B12.** $V = 2.4$ m/s; $K_i = 36$ J, $K_f = 14.4$ J; loss $21.6$ J ($60\%$)

**Level C**
- **C1.** $\sin\theta_{max} = m_2/m_1$
  - In the CM frame the incident velocity rotates by $\Theta$ without changing magnitude.
  - Transform back by adding $v_{cm}$.
  - The lab angle is largest when $\vec v_1'$ is tangent to the circle of radius $m_2v/(m_1+m_2)$ about $v_{cm}$.
  - $\sin\theta_{max} = \dfrac{m_2v/(m_1+m_2)}{m_1v/(m_1+m_2)} = \dfrac{m_2}{m_1}$
- **C2.** Carbon $48/169 = 0.284$; proton $1.0$ (all the energy is transferred)
  - $v_2' = \dfrac{2m_1}{m_1+m_2}v_1$
  - $\dfrac{K_2'}{K_1} = \dfrac{m_2}{m_1}\cdot\dfrac{4m_1^2}{(m_1+m_2)^2} = \dfrac{4m_1m_2}{(m_1+m_2)^2}$
- **C3.** $v = -u\ln(1-\mu t/m_0) - gt$; liftoff when $\mu u > m_0g$
  - $m = m_0-\mu t$
- **C4.** $F = 3mgy/L$
  - $F = \lambda gy+\lambda v^2$
  - $v^2 = 2gy$, so $F = \lambda gy+2\lambda gy = 3\lambda gy$
- **C5.** $x_{max} = v_0\sqrt{\mu/k}$ with $\mu = m_1m_2/(m_1+m_2)$; $v_{cm} = m_1v_0/(m_1+m_2)$
  - At maximum compression, only the CM kinetic energy remains.
  - In the CM frame: $\tfrac12\mu v_0^2 = \tfrac12kx^2$
- **C6.** $D = h\dfrac{1+e^2}{1-e^2}$, $T = t_0\dfrac{1+e}{1-e}$ with $t_0 = \sqrt{2h/g}$
  - Distance: first fall $h$, then up-and-down trips $2e^2h, 2e^4h, \dots$
  - $D = h + 2h\dfrac{e^2}{1-e^2}$
  - Time: $t_0$, then $2et_0, 2e^2t_0, \dots$
- **C7.** Target speed $v_2' = v\cos\varphi$; incident disc $v_1' = v\sin\varphi$; deflection $\theta = 90^\circ-\varphi$, where $\sin\varphi = b/2R$
  - At contact the line of centres makes angle $\varphi$ with the incident direction.
  - The velocity component along the line of centres is exchanged.
  - The perpendicular component stays with the incident disc.
- **C8.** The second fragment lands $x_2 = \tfrac32R = 331$ m from the launch point
  - $R = v^2\sin2\theta/g = 220.9$ m
  - The explosion is at the top, at $R/2 = 110.5$ m.
  - Equal fragments, and the CM still lands at $R$, so $x_1+x_2 = 2R$.
  - With $x_1 = R/2$: $x_2 = \tfrac32R$.
