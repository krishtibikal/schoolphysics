# Chapter 6 — Friction and Its Applications
*Grade 11*

## Learning Goals
By the end of this chapter you will be able to:
- Explain the origin of friction as a contact force with a normal part $N$ and a tangential part $f$, and describe the microscopic picture of "cold welding" of asperities.
- Distinguish **static**, **kinetic** and **rolling** friction, state their laws, and decide which one applies in a given situation.
- Use $f_s \le \mu_s N$ correctly (an inequality) and $f_k = \mu_k N$ (an equality), and read a friction-versus-applied-force graph.
- Derive and use the **angle of repose** and the **angle of friction**, and analyse blocks on inclines (sliding up, sliding down, pushed or pulled by an external force).
- Find the minimum force needed to drag a body when the force is applied at an angle, and show that the optimum angle satisfies $\tan\theta = \mu$.
- Solve connected-body problems (pulleys, tables, stacked blocks) with friction, including the condition for relative slipping.
- Model fluid drag (linear and quadratic), derive velocity–time laws by integration, and find the **terminal velocity**.
- Obtain the ideal banking angle for a road and see how friction extends the safe speed range (a preview of [Chapter 7](007-circular-motion.md)).

## Key Terms
**normal force**, **contact force**, **static friction**, **limiting (maximum) static friction**, **kinetic friction**, **coefficient of friction** ($\mu_s$, $\mu_k$), **rolling friction**, **angle of friction**, **angle of repose**, **drag force**, **terminal velocity**, **time constant**, **banking**, **self-locking**.

---

## 1. What Is Friction?
Slide a book across a desk and it slows down and stops. Newton's first law says something must be pushing backwards on it. That "something" is **friction**: the component of the contact force between two surfaces that is *parallel* to the surfaces and opposes (or prevents) their relative sliding.

A contact force really has two perpendicular parts:

- the **normal force** $N$, perpendicular to the surface, which prevents the bodies from interpenetrating;
- the **frictional force** $f$, tangent to the surface, which resists sliding.

Friction is not a nuisance only. Without it you could not walk, a car could not accelerate or turn, nails and screws would slide out, and knots would untie. With it, machines waste energy as heat and parts wear out. Engineers spend as much effort increasing friction (tyres, brakes, climbing shoes) as reducing it (lubricants, bearings).

### The microscopic picture
Even a polished steel surface is rough at the scale of micrometres. When two surfaces are pressed together, only the tips of the bumps (**asperities**) touch, so the *real* contact area is a tiny fraction of the apparent area. At these tips the pressure is so high that the metal deforms plastically and the atoms of the two surfaces bond locally ("cold welds"). To slide the surfaces, these tiny junctions must be sheared or broken.

Doubling the normal load doubles the number (and size) of junctions, so the real contact area, and therefore the shear force needed, is roughly proportional to $N$. This explains the central empirical law:

$$f \propto N,$$

and also why, to a good approximation, friction does **not** depend on the apparent contact area: a brick lying on its large face or on its small face has the same friction, because the real contact area is set by the load, not by the geometry.

### Amontons–Coulomb laws (empirical)
1. Friction is proportional to the normal force.
2. Friction is nearly independent of the apparent area of contact.
3. Kinetic friction is nearly independent of the sliding speed (over moderate speeds).
4. Kinetic friction is usually somewhat smaller than the maximum static friction.

These are *models*, good to 10–20 % for dry surfaces, not fundamental laws. Rubber on a road, adhesive tape, or very smooth clean metals violate them.

| Surfaces (dry) | $\mu_s$ | $\mu_k$ |
|---|---|---|
| Steel on steel | 0.74 | 0.57 |
| Wood on wood | 0.5 | 0.3 |
| Rubber on dry concrete | 1.0 | 0.8 |
| Rubber on wet concrete | 0.7 | 0.5 |
| Rubber on ice | 0.15 | 0.1 |
| Teflon on steel | 0.04 | 0.04 |

(Typical textbook values; real values vary widely with surface condition.)

---

## 2. Static Friction: A Self-Adjusting Force
Push gently on a heavy crate. It does not move. Newton's second law gives $\vec F_{net}=0$, so friction must exactly cancel your push. Push twice as hard and friction doubles. Static friction is **not** a fixed number: it adjusts itself to whatever value is needed to prevent sliding, up to a maximum.

$$0 \le f_s \le f_{s,\max} = \mu_s N.$$

$\mu_s$ is the **coefficient of static friction**; it is dimensionless. The equality $f_s = \mu_s N$ holds only at the verge of slipping (**limiting friction**). In every other static case, you must find $f_s$ from equilibrium ($\sum \vec F = 0$), and *then* check that it does not exceed $\mu_s N$.

> **Why it works.** Static friction is a *constraint* force, like tension in a string or the normal force: it takes whatever value keeps the bodies from moving relative to each other, until the surfaces can no longer supply it.

Static friction is what accelerates you when you walk: your foot pushes backward on the ground, the ground pushes forward on you with static friction, because the sole is momentarily at rest relative to the ground. A car's tyres likewise rely on static friction for accelerating, braking and turning as long as they do not skid.

## 3. Kinetic Friction
Once the surfaces slide, the friction force has a roughly constant magnitude

$$f_k = \mu_k N,$$

directed opposite to the **relative velocity** of the surfaces. Normally $\mu_k < \mu_s$, which is why you must push a little harder to start a crate moving than to keep it moving.

![Friction force versus applied force](assets/ch006-friction-graph.svg)

The graph shows the whole story. For small applied forces $f = F$ (a straight line of slope 1). At $F = \mu_s N$ the body begins to slide, and the friction force drops to the smaller constant $\mu_k N$. Notice that the friction force is *not* simply $\mu N$ for all $F$.

**Direction rules.** Friction opposes *relative sliding* (or the *tendency* to slide), not necessarily "the motion." When you stand on a conveyor belt that accelerates forward, static friction on you points forward, in the direction of motion, and it is what accelerates you.

## 4. Rolling Friction
A wheel rolling on a surface experiences far less resistance than a block sliding on it. Wheel and surface both deform slightly, so the contact is not a single point but a small patch, and the normal force is shifted a distance $d$ ahead of the centre, exerting a torque that opposes rolling.

For a wheel of radius $R$ with load $N$, balancing torques about the centre at constant speed gives $F R = N d$, so

$$F_{roll} = \frac{d}{R}N = \mu_r N,\qquad \mu_r = \frac{d}{R}.$$

Typical $\mu_r$: steel wheel on rail $\approx 0.001$; bicycle tyre $\approx 0.005$; car tyre on road $\approx 0.015$; soft sand $\approx 0.3$. Since $\mu_r \ll \mu_k$, replacing sliding by rolling (ball bearings, wheels) greatly reduces resistance. For a *rolling without slipping* wheel, the friction at the contact point is static and does no work; the resistance comes from deformation.

## 5. Angle of Friction and Angle of Repose

### Angle of friction
The contact force from a surface is $\vec R = \vec N + \vec f$. Its magnitude is $\sqrt{N^2+f^2}$ and it makes an angle $\lambda$ with the normal where $\tan\lambda = f/N$. At the limit of slipping,

$$\tan\lambda_{\max} = \frac{f_{s,\max}}{N} = \mu_s.$$

$\lambda_{\max}=\arctan\mu_s$ is the **angle of friction**. As long as the total contact force lies inside a cone of half-angle $\lambda_{\max}$ about the normal (the **friction cone**), the body does not slip.

### Angle of repose
Place a block on a plane and tilt the plane slowly by an angle $\theta$. Along the incline $f_s = mg\sin\theta$, and perpendicular $N = mg\cos\theta$. Slipping begins when $f_s = \mu_s N$:

$$mg\sin\theta_r = \mu_s mg\cos\theta_r \quad\Longrightarrow\quad \boxed{\tan\theta_r = \mu_s}.$$

The **angle of repose** equals the angle of friction. Notice that the mass has cancelled: all blocks of the same two materials begin to slide at the same angle. This is a quick way to measure $\mu_s$ with a protractor. Granular piles (sand, grain) naturally form cones at their angle of repose, about $30^\circ$–$35^\circ$ for dry sand.

![Forces on a block on an incline](assets/ch006-incline-fbd.svg)

## 6. Blocks on Inclines
**Method.** Choose axes along and perpendicular to the incline. Resolve only the weight ($mg\sin\theta$ along the slope down, $mg\cos\theta$ into the slope). Then

$$N = mg\cos\theta \;(\text{no other perpendicular force}),\qquad f = \mu N.$$

**Sliding down.** With kinetic friction acting *up* the slope:

$$ma = mg\sin\theta - \mu_k mg\cos\theta \;\Rightarrow\; a_{down} = g(\sin\theta - \mu_k\cos\theta).$$

The block accelerates down only if $\tan\theta > \mu_s$ to start with (and continues to accelerate if $\tan\theta>\mu_k$). If $\mu_k < \tan\theta < \mu_s$ it will stay put unless nudged, then accelerate.

**Sliding up** (e.g., after a push). Friction now acts *down* the slope, so the deceleration is

$$a_{up} = g(\sin\theta + \mu_k\cos\theta)\quad (\text{decelerating}),$$

and the distance travelled up from speed $v_0$ is $d = v_0^2/(2 a_{up})$. If the block then slides back, it does so with $a_{down}$, which is smaller. The return speed is therefore *less* than the launch speed, a signature of energy dissipation.

**Pushing a block up at constant speed.** With a force $F$ parallel to the incline, $F = mg\sin\theta + \mu_k mg\cos\theta$; to ease the block down at constant speed, $F = mg\sin\theta-\mu_k mg\cos\theta$ (may be negative, meaning you must hold it back).

### Force applied at an angle to the incline or horizontal
If an applied force has a component perpendicular to the surface, $N$ changes. Pulling on a sled with a rope at angle $\theta$ above the horizontal lifts partly on the sled and reduces $N$:

$$N = mg - F\sin\theta.$$

Pushing at the same angle below the horizontal increases $N$ to $mg + F\sin\theta$. For the sled moving at constant speed (just-sliding),

$$F\cos\theta = \mu(mg - F\sin\theta) \;\Rightarrow\; F(\theta) = \frac{\mu mg}{\cos\theta + \mu\sin\theta}.$$

**Optimum angle.** $F$ is least when the denominator $D(\theta) = \cos\theta + \mu\sin\theta$ is greatest. Setting $dD/d\theta = -\sin\theta + \mu\cos\theta = 0$ gives

$$\tan\theta_{opt} = \mu, \qquad D_{\max} = \sqrt{1+\mu^2},\qquad F_{\min} = \frac{\mu mg}{\sqrt{1+\mu^2}}.$$

(Check: $D=\sqrt{1+\mu^2}\cos(\theta-\lambda)$ with $\tan\lambda=\mu$, whose maximum is $\sqrt{1+\mu^2}$ at $\theta=\lambda$.) Geometrically, the best direction to pull is along the edge of the friction cone, at the angle of friction above the horizontal. For $\mu = 0.4$ the best pull angle is $21.8^\circ$, saving about 7 % of the force needed horizontally.

**Self-locking.** If you *push* a block up an incline with a horizontal force, the required force is $F = mg\,\dfrac{\sin\theta+\mu\cos\theta}{\cos\theta - \mu\sin\theta}$, which diverges when $\tan\theta = 1/\mu$. Beyond that angle no horizontal push, however large, will move the block up. This is the principle of the wedge, the jack screw, and cam-lock devices; see problem C2.

## 7. Connected Bodies
For bodies joined by light, inextensible strings over ideal pulleys: (i) tension is the same throughout the string; (ii) accelerations have equal magnitudes along the string; (iii) draw a separate free-body diagram for each body and write $\sum F = ma$ along its direction of motion.

**Block on a table plus hanging mass** (kinetic friction on $m_1$, hanging mass $m_2$):

$$m_2 g - T = m_2 a,\qquad T - \mu_k m_1 g = m_1 a \;\Rightarrow\; a = \frac{m_2 - \mu_k m_1}{m_1+m_2}\,g,\quad T = \frac{m_1m_2(1+\mu_k)}{m_1+m_2}\,g.$$

The system starts moving only if $m_2 > \mu_s m_1$.

![Block on an incline connected over a pulley](assets/ch006-connected-bodies.svg)

**Incline plus hanging mass** (as in the figure): if $m_2$ moves down and $m_1$ moves up the incline,

$$a = \frac{m_2 g - m_1 g(\sin\theta + \mu_k\cos\theta)}{m_1+m_2}.$$

If the result is negative, the assumed direction is wrong (friction reverses) or the system is simply at rest; always check the sign of the net driving force against $\mu_s$.

**Stacked blocks.** A block of mass $m$ rides on a bigger block $M$. The only horizontal force on $m$ is static friction from $M$, so the largest acceleration $m$ can have without slipping is

$$a_{\max} = \mu_s g.$$

If the pair accelerates together, the largest force that can be applied to $M$ (frictionless floor) is $F_{\max} = (M+m)\mu_s g$. Beyond it, $m$ slips backward relative to $M$ (see problem C7).

## 8. Fluid Drag and Terminal Velocity
Objects moving through a fluid feel a drag force opposing the velocity. Two common models:

- **Linear (viscous) drag**, valid at low speeds (small spheres in oil): $\vec F_d = -b\vec v$ ($b$ in kg/s).
- **Quadratic drag**, valid at high Reynolds numbers (a skydiver, cars, balls): $F_d = k v^2$, with $k = \tfrac12 C_d\rho A$ ($C_d$ is the drag coefficient, $\rho$ the fluid density, $A$ the frontal area).

### Terminal velocity
Drop an object. At first $v=0$ and drag is zero, so $a = g$. As $v$ grows, drag grows, so $a$ decreases until drag balances the weight (less buoyancy), after which $v$ is constant: the **terminal velocity**.

$$\text{linear: } bv_t = mg \Rightarrow v_t = \frac{mg}{b};\qquad \text{quadratic: } kv_t^2 = mg \Rightarrow v_t = \sqrt{\frac{mg}{k}}.$$

![Speed versus time with drag](assets/ch006-terminal-velocity.svg)

### Linear drag: full solution
Newton's law for a fall (downward positive): $m\,\dfrac{dv}{dt} = mg - bv$. Separate variables:

$$\int_0^v \frac{dv'}{g - (b/m)v'} = \int_0^t dt' \;\Rightarrow\; -\frac{m}{b}\ln\!\left(\frac{g-(b/m)v}{g}\right)=t.$$

Writing $\tau = m/b$ and $v_t = g\tau$:

$$\boxed{v(t) = v_t\left(1 - e^{-t/\tau}\right)},\qquad y(t) = v_t\left[t - \tau\left(1-e^{-t/\tau}\right)\right].$$

The **time constant** $\tau=m/b$ is the time to reach $63\%$ of $v_t$. At $t\ll\tau$, $v\approx gt$ (free fall); at $t\gg\tau$, $v\to v_t$. The slope at $t=0$ equals $g$, as drawn in the figure.

### Quadratic drag: full solution
$m\,dv/dt = mg - kv^2$, i.e. $dv/dt = g(1 - v^2/v_t^2)$. Separating,

$$\int_0^v\frac{dv'}{1 - v'^2/v_t^2} = gt \;\Rightarrow\; v_t\,\operatorname{artanh}\!\frac{v}{v_t} = gt,$$

$$\boxed{v(t) = v_t\tanh\!\left(\frac{gt}{v_t}\right).}$$

(Verify: $\dfrac{d}{dt}v_t\tanh(gt/v_t) = g\,\mathrm{sech}^2 = g(1-\tanh^2)=g(1-v^2/v_t^2)$.) For a skydiver of mass $80$ kg with $k = 0.25$ kg/m, $v_t = 56$ m/s ($200$ km/h); opening a parachute raises $k$ by a factor of order 100 and lowers $v_t$ by a factor of 10.

**Physical note.** Terminal velocity depends on shape and orientation (a skydiver in a spread-eagle posture has $v_t\approx 55$ m/s; in a head-down dive $v_t\approx 90$ m/s), and a heavy ball falls faster than a light one of equal size because $v_t\propto\sqrt m$.

## 9. Banked Roads: A First Look
On a flat curve, only friction supplies the centripetal force $mv^2/r$:

$$\mu_s mg \ge \frac{mv^2}{r}\;\Rightarrow\; v_{\max}=\sqrt{\mu_s g r}.$$

Banking the road at angle $\theta$ tilts the normal force so that part of it points toward the centre of the curve. For a frictionless banked road, horizontal: $N\sin\theta = mv^2/r$; vertical: $N\cos\theta = mg$. Dividing gives

$$\tan\theta = \frac{v^2}{rg}.$$

At this "design speed" no friction is needed. At lower speeds friction acts up the slope; at higher speeds, down the slope. With friction the speed range is

$$v_{\max,\min}^2 = rg\,\frac{\tan\theta \pm \mu_s}{1 \mp \mu_s\tan\theta},$$

derived in [Chapter 7](007-circular-motion.md). Notice again the denominator $1-\mu_s\tan\theta$: if $\tan\theta\ge 1/\mu_s$ a car can never slide *up* the bank, however fast it goes, which is the self-locking phenomenon met earlier.

---

## Worked Examples

### Example 1 — Static or kinetic?

**Given:**
- $m = 40$ kg
- $\mu_s = 0.50$, $\mu_k = 0.35$
- Horizontal push (a) $150$ N, (b) $250$ N

**Find:** the friction force $f$ and acceleration $a$ in each case.

**Solution:**

**Step 1 — Normal force.**

$$N = mg = 40(9.8) = 392\ \text{N}$$

**Step 2 — Maximum static friction.** This is the most static friction can supply.

$$f_{s,\max} = \mu_sN = 0.50(392) = 196\ \text{N}$$

**Step 3 — (a) Push of 150 N.** Since $150\ \text{N} < 196\ \text{N}$, the crate does not move and static friction balances the push.

$$f = 150\ \text{N},\qquad a = 0$$

**Step 4 — (b) Push of 250 N.** Since $250\ \text{N} > 196\ \text{N}$, the crate slides and kinetic friction acts.

$$f_k = \mu_kN = 0.35(392) = 137.2\ \text{N}$$

$$a = \frac{250 - 137.2}{40} = 2.82\ \text{m/s}^2$$

**Check:** in (a), using $\mu_sN = 196$ N as the friction would be wrong; it is the *maximum* possible, not the actual value ✓.

**Answer:** (a) $f = 150$ N, $a = 0$; (b) $f = 137.2$ N, $a = 2.82$ m/s².

### Example 2 — Angle of repose

**Given:**
- Sliding begins at $\theta_r = 30.1^\circ$
- Polished board: $\mu_s = 0.20$

**Find:** $\mu_s$ for the first board, and the sliding angle for the polished board.

**Solution:**

**Step 1 — Coefficient from the angle.**

$$\mu_s = \tan\theta_r = \tan30.1^\circ = 0.58$$

**Step 2 — Angle for the polished board.**

$$\theta_r = \arctan(0.20) = 11.3^\circ$$

**Check:** a smoother surface slips at a smaller angle, as expected; $\mu_s$ is independent of the mass of grain ✓.

**Answer:** $\mu_s = 0.58$; sliding begins at $11.3^\circ$ on the polished board.

### Example 3 — Sliding down a rough incline

**Given:**
- $\theta = 30^\circ$, $\mu_k = 0.20$
- Starts from rest, slides $s = 5.0$ m

**Find:** the acceleration, and the speed and time after sliding 5.0 m.

**Solution:**

**Step 1 — Acceleration down the slope.**

$$a = g(\sin30^\circ - \mu_k\cos30^\circ) = 9.8(0.5 - 0.20\times0.866) = 9.8(0.3268) = 3.20\ \text{m/s}^2$$

**Step 2 — Speed after 5.0 m.**

$$v = \sqrt{2as} = \sqrt{2(3.20)(5.0)} = 5.66\ \text{m/s}$$

**Step 3 — Time.**

$$t = \sqrt{\frac{2s}{a}} = \sqrt{\frac{2(5.0)}{3.20}} = 1.77\ \text{s}$$

**Check:** the frictionless acceleration would be $g\sin30^\circ = 4.9$ m/s², so friction reduces it to $3.20$ m/s². Also

$$v = at = 3.20(1.77) = 5.66\ \text{m/s}\ ✓$$

**Answer:** $a = 3.20$ m/s², $v = 5.66$ m/s, $t = 1.77$ s.

### Example 4 — Best angle to pull a crate

**Given:**
- $m = 20$ kg, $\mu_k = 0.40$
- Constant speed, pulled by a rope at angle $\theta$

**Find:** the best angle, the minimum force, and the comparison with a horizontal pull.

**Solution:**

**Step 1 — Best angle.**

$$\tan\theta = \mu_k = 0.40\ \Rightarrow\ \theta = 21.8^\circ$$

**Step 2 — Minimum force.**

$$F_{\min} = \frac{\mu mg}{\sqrt{1 + \mu^2}} = \frac{0.40(20)(9.8)}{\sqrt{1.16}} = \frac{78.4}{1.077} = 72.8\ \text{N}$$

**Step 3 — Horizontal pull for comparison.**

$$F = \mu mg = 78.4\ \text{N}$$

The saving is $78.4 - 72.8 = 5.6$ N ($7\%$).

**Check:** the normal force is

$$N = mg - F\sin\theta = 196 - 72.8(0.371) = 169\ \text{N}$$

and friction balances the horizontal component:

$$\mu N = 67.6\ \text{N} = F\cos\theta = 72.8(0.928) = 67.6\ \text{N}\ ✓$$

**Answer:** $\theta = 21.8^\circ$, $F_{\min} = 72.8$ N (versus $78.4$ N horizontally).

### Example 5 — Pushing up an incline

**Given:**
- $m = 10$ kg, $\theta = 25^\circ$, $\mu_k = 0.30$
- Constant speed, force parallel to the incline

**Find:** the force to push the block up, and the force needed to lower it at constant speed.

**Solution:**

**Step 1 — Pushing up.** Friction and gravity both act down the slope.

$$F = mg(\sin\theta + \mu\cos\theta) = 98(0.4226 + 0.30\times0.9063) = 98(0.6945) = 68.1\ \text{N}$$

**Step 2 — Lowering at constant speed.** Friction now acts up the slope.

$$F = mg(\sin\theta - \mu\cos\theta) = 98(0.4226 - 0.2719) = 14.8\ \text{N}$$

This force is directed *up* the slope.

**Step 3 — Why a force is needed.** Because $\mu_k = 0.30 < \tan25^\circ = 0.47$, gravity beats friction and the block would otherwise accelerate.

**Check:** the up-slope push ($68.1$ N) exceeds the holding force ($14.8$ N) because friction adds to gravity going up and subtracts from it going down ✓.

**Answer:** $F_{\text{up}} = 68.1$ N; $F_{\text{down}} = 14.8$ N (up the slope).

### Example 6 — Block and hanging mass

**Given:**
- $m_1 = 4.0$ kg on a table, $\mu_k = 0.25$
- $m_2 = 3.0$ kg hanging over a pulley

**Find:** $a$ and $T$.

**Solution:**

**Step 1 — Check that it starts moving.** $m_2 = 3.0$ kg exceeds $\mu_sm_1$ if $\mu_s < 0.75$, which holds.

**Step 2 — Acceleration.**

$$a = \frac{m_2 - \mu_km_1}{m_1 + m_2}\,g = \frac{3.0 - 0.25(4.0)}{7.0}(9.8) = \frac{2.0}{7.0}(9.8) = 2.8\ \text{m/s}^2$$

**Step 3 — Tension from the hanging block.**

$$T = m_2(g - a) = 3.0(9.8 - 2.8) = 21\ \text{N}$$

**Check:** on $m_1$,

$$T - \mu_km_1g = 21 - 9.8 = 11.2\ \text{N} = m_1a = 4.0(2.8) = 11.2\ \text{N}\ ✓$$

Also $T$ (21 N) lies between $0$ and the hanging weight $29.4$ N ✓.

**Answer:** $a = 2.8$ m/s², $T = 21$ N.

### Example 7 — Do the stacked blocks slip?

**Given:**
- Upper block 2.0 kg on lower block 8.0 kg
- $\mu_s = 0.40$ between them; frictionless floor

**Find:** the largest horizontal force on the lower block for which they move together.

**Solution:**

**Step 1 — Maximum common acceleration.** Static friction alone accelerates the upper block.

$$a_{\max} = \mu_sg = 0.40(9.8) = 3.92\ \text{m/s}^2$$

**Step 2 — Force on the whole stack.**

$$F_{\max} = (2.0 + 8.0)(3.92) = 39.2\ \text{N}$$

**Check:** the upper block needs

$$f = 2.0(3.92) = 7.84\ \text{N} = \mu_smg = 0.40(19.6)\ ✓$$

**Answer:** $F_{\max} = 39.2$ N.

### Example 8 — Skydiver (quadratic drag)

**Given:**
- $m = 80$ kg
- $k = 0.25$ kg/m

**Find:** the terminal speed $v_t$ and the time to reach $90\%$ of it.

**Solution:**

**Step 1 — Terminal speed.**

$$v_t = \sqrt{\frac{mg}{k}} = \sqrt{\frac{784}{0.25}} = \sqrt{3136} = 56\ \text{m/s}$$

**Step 2 — Condition for 90%.** Use $v = v_t\tanh(gt/v_t)$.

$$\tanh\!\left(\frac{gt}{v_t}\right) = 0.90\ \Rightarrow\ \frac{gt}{v_t} = \operatorname{artanh}(0.9) = \tfrac12\ln19 = 1.472$$

**Step 3 — Time.**

$$t = \frac{1.472(56)}{9.8} = 8.4\ \text{s}$$

**Check:** without drag she would reach $50.4$ m/s in $5.1$ s; drag slows the approach, so $8.4$ s is longer, as expected ✓.

**Answer:** $v_t = 56$ m/s, $t = 8.4$ s.

### Example 9 — Sphere in oil (calculus, linear drag)

**Given:**
- $m = 0.050$ kg
- $b = 0.40$ kg/s
- $t = 0.50$ s

**Find:** $\tau$, $v_t$, and the distance fallen in 0.50 s.

**Solution:**

**Step 1 — Time constant.**

$$\tau = \frac{m}{b} = \frac{0.050}{0.40} = 0.125\ \text{s}$$

**Step 2 — Terminal speed.**

$$v_t = g\tau = 1.225\ \text{m/s}$$

**Step 3 — Distance fallen.**

$$y = v_t\left[t - \tau\left(1 - e^{-t/\tau}\right)\right]$$

$$y = 1.225\left[0.50 - 0.125(1 - e^{-4})\right] = 1.225(0.50 - 0.1227) = 0.462\ \text{m}$$

**Check:** free fall would give $\tfrac12gt^2 = 1.225$ m and the terminal-speed bound is $v_tt = 0.61$ m. The value $0.462$ m lies below both ✓.

**Answer:** $\tau = 0.125$ s, $v_t = 1.225$ m/s, $y = 0.462$ m.

### Example 10 — Braking distance

**Given:**
- $v = 25$ m/s
- $\mu_s = 0.80$ (dry), $0.20$ (icy)
- Braking on the verge of skidding

**Find:** the stopping distance in each case.

**Solution:**

**Step 1 — Maximum deceleration and distance formula.**

$$a = \mu g,\qquad d = \frac{v^2}{2\mu g}$$

**Step 2 — Dry road.**

$$d = \frac{625}{2(0.80)(9.8)} = 39.9\ \text{m}$$

**Step 3 — Icy road.**

$$d = \frac{625}{2(0.20)(9.8)} = 159\ \text{m}$$

**Check:** the distance is inversely proportional to $\mu$ ($\times4$ for $\mu$ divided by 4) and independent of the car's mass ✓.

**Answer:** $d = 39.9$ m (dry), $159$ m (icy).

### Example 11 — Design speed of a banked curve

**Given:**
- $r = 80$ m
- $v = 20$ m/s, no friction needed

**Find:** the banking angle.

**Solution:**

**Step 1 — Banking condition.**

$$\tan\theta = \frac{v^2}{rg} = \frac{400}{80(9.8)} = 0.510$$

**Step 2 — Angle.**

$$\theta = 27.0^\circ$$

**Check:** a flat road with $\mu_s = 0.7$ would limit the speed to

$$v = \sqrt{0.7(9.8)(80)} = 23.4\ \text{m/s}$$

The bank helps because the normal force now has a horizontal component ✓.

**Answer:** $\theta = 27.0^\circ$.

### Example 12 — Holding a block against a wall

**Given:**
- $m = 2.0$ kg
- $\mu_s = 0.50$
- Horizontal pressing force $F$

**Find:** the minimum $F$.

**Solution:**

**Step 1 — Vertical balance.**

$$f = mg$$

**Step 2 — Horizontal balance.**

$$N = F$$

**Step 3 — Friction condition.** Static friction must satisfy $f \le \mu_sN$.

$$mg \le \mu_sF\ \Rightarrow\ F \ge \frac{mg}{\mu_s} = \frac{19.6}{0.50} = 39.2\ \text{N}$$

**Check:** with $F = 39.2$ N, $\mu_sN = 0.50(39.2) = 19.6\ \text{N} = mg$ ✓.

**Answer:** $F_{\min} = 39.2$ N.

---

## Common Mistakes
- Using $f = \mu N$ for static friction in all cases. It is only the *maximum*; the actual value follows from equilibrium.
- Assuming $N = mg$ always. On inclines $N=mg\cos\theta$; with angled pulls or pushes, $N$ changes; in an accelerating lift, $N$ changes.
- Drawing friction in the wrong direction. It opposes relative sliding (or its tendency), which may be *along* the body's motion (a crate on an accelerating truck).
- Using $\mu_s$ while the body slides, or $\mu_k$ before it slides.
- Believing friction depends on contact area or on speed (for ordinary dry sliding).
- Forgetting that the mass cancels in problems like the angle of repose, or in braking distance.
- Using the same acceleration for bodies that slip on each other (stacked blocks).
- Treating tension as equal to the hanging weight; it equals the weight only if $a=0$.
- Mixing up linear and quadratic drag formulas; $v_t=mg/b$ versus $v_t=\sqrt{mg/k}$.
- Forgetting buoyancy in terminal velocity when the fluid is dense (e.g., a sphere in glycerin).

---

## Practice Sets

### Level A — Basic (use $g = 9.8$ m/s²)
1. A $12$ kg box rests on the floor. Find $N$, and $N$ if someone also pushes down on it with $30$ N.
2. $\mu_s = 0.60$ for a $25$ kg block on a horizontal surface. Find the maximum static friction.
3. For the same block, $\mu_k = 0.30$. Find the sliding friction.
4. A $5.0$ kg block with $\mu_s = 0.50$ is pushed with $20$ N horizontally. Does it move? What is $f$?
5. A $10$ kg block ($\mu_k=0.20$) is pulled horizontally with $50$ N. Find its acceleration.
6. A block just begins sliding when a plane is tilted to $\theta=\arctan 0.75$. Find the angle in degrees and $\mu_s$.
7. A car at $20$ m/s brakes at the limit with $\mu=0.70$. Find the stopping distance.
8. A $6.0$ kg block rests on a $20^\circ$ incline. What static friction acts on it?
9. A block slides at constant speed down a $15^\circ$ incline. Find $\mu_k$.
10. A wheelbarrow and its load total $100$ kg; $\mu_r=0.012$. Find the rolling resistance.
11. A $2.0$ kg block is pulled by $10$ N horizontally; $\mu_k=0.30$. Find $a$.
12. Find the fastest speed on a flat curve of radius $40$ m with $\mu_s=0.50$.

### Level B — Standard
1. A $15$ kg sled is pulled by a rope with $60$ N at $30^\circ$ above the horizontal; $\mu_k=0.25$. Find the acceleration.
2. The same sled is *pushed* by $60$ N at $30^\circ$ *below* the horizontal. Find the acceleration.
3. A block is launched up a $37^\circ$ incline at $8.0$ m/s; $\mu_k=0.15$. (a) How far up does it go? (b) If it slides back, with what speed does it return to the start?
4. A $5.0$ kg and a $3.0$ kg block are connected by a string on a table ($\mu_k=0.20$ for both). A horizontal $40$ N pulls the $5.0$ kg block (string pulls the $3.0$ kg block behind). Find $a$ and $T$.
5. A $6.0$ kg block on a $30^\circ$ incline ($\mu_k=0.20$) is connected over a pulley at the top to a $5.0$ kg hanging mass. Find $a$ and $T$.
6. A $3.0$ kg block rests on a $6.0$ kg block; $\mu_s=0.30$ between them; the floor is frictionless. Find the maximum horizontal force on the lower block for no slipping.
7. A crate sits on a flatbed truck with $\mu_s=0.40$. What is the least time for the truck to accelerate from rest to $20$ m/s without the crate slipping?
8. A parachutist system ($75$ kg) has terminal speed $5.0$ m/s with $F_d=kv^2$. Find $k$.
9. A sphere in glycerin has $\tau=0.040$ s and $v_t=0.30$ m/s (linear drag). Find its speed after $0.10$ s.
10. Find the ideal banking angle for a curve of radius $100$ m at $25$ m/s.
11. A block on a $40^\circ$ incline has $\mu_s = 0.50$ and $\mu_k=0.30$. Does it slide? Find its acceleration.
12. A $0.50$ kg book rests on a table with $\mu_s = 0.4$. What is the greatest horizontal force you can apply before it slips? By what factor does this limit change if a second $0.50$ kg book is stacked on top and you push the lower one (assume the top one does not slide on it)?

### Level C — Challenge
1. A body of mass $m$ is dragged on a rough horizontal surface by a force at angle $\theta$ above the horizontal. Show $F_{\min}=\mu mg/\sqrt{1+\mu^2}$ and find the optimum angle. Then find the angle above which $N$ would be zero for a given $F$.
2. A block (mass $m$, coefficient $\mu$) is on an incline at angle $\theta$. A *horizontal* force $F$ pushes the block into the incline. Find the minimum $F$ needed to hold it from sliding down (for $\tan\theta>\mu$), and the minimum $F$ to start it moving up. For what $\theta$ is it impossible to move up?
3. A rope wraps through angle $\varphi$ around a rough fixed cylinder (coefficient $\mu$). If it is on the point of slipping, show that $T_2 = T_1e^{\mu\varphi}$. Evaluate $T_2/T_1$ for $1.5$ turns and $\mu=0.30$.
4. A uniform chain of length $L$ lies on a rough table ($\mu$ between chain and table) with a length $\ell$ hanging over the edge. Find the least $\ell$ for which the chain starts to slide.
5. A block starts from rest at the top of an incline of angle $\theta$ whose friction coefficient increases linearly down the slope: $\mu = \alpha x$ ($x$ measured from the top). Find the distance it slides, and its maximum speed.
6. A ball is thrown vertically upward with speed $v_0$ in air with quadratic drag $kv^2$; terminal speed $v_t$. Show that the maximum height is $H = \dfrac{v_t^2}{2g}\ln\!\left(1+\dfrac{v_0^2}{v_t^2}\right)$.
7. A block of mass $m$ slides with initial velocity $v_0$ along a long plank of mass $M=2m$ on a frictionless floor; $\mu_k$ between block and plank. Find the final common speed, the time to stop sliding, and the distance slid on the plank.
8. A motorcyclist rides inside a vertical cylindrical "wall of death" of radius $R=5.0$ m with $\mu_s=0.50$ between tyres and wall. Find the minimum speed to avoid sliding down.

---

## Chapter Summary
- Friction is the tangential contact force opposing relative sliding; its magnitude arises from microscopic junctions and is proportional to the normal force.
- Static friction is self-adjusting: $0\le f_s\le\mu_sN$. Kinetic friction is $f_k=\mu_kN$, with $\mu_k<\mu_s$ typically.
- Rolling friction $f=\mu_rN$ with $\mu_r=d/R\ll\mu_k$.
- Angle of repose: $\tan\theta_r=\mu_s$; the contact force lies within the friction cone of half-angle $\arctan\mu_s$.
- On an incline: $a=g(\sin\theta\mp\mu_k\cos\theta)$ for down/up respectively.
- Pulling at angle $\theta$: $F=\mu mg/(\cos\theta+\mu\sin\theta)$, minimum at $\tan\theta=\mu$.
- Connected bodies: separate free-body diagrams, same $T$ and $a$; check slipping conditions.
- Drag: linear $v=v_t(1-e^{-t/\tau})$; quadratic $v=v_t\tanh(gt/v_t)$; $v_t=mg/b$ or $\sqrt{mg/k}$.
- Banked frictionless curve: $\tan\theta=v^2/rg$.

## Formula Sheet
| Quantity | Equation | Symbols |
|---|---|---|
| Static friction | $f_s\le\mu_sN$ | $\mu_s$ static coefficient |
| Kinetic friction | $f_k=\mu_kN$ | $\mu_k$ kinetic coefficient |
| Rolling resistance | $f=\mu_rN,\ \mu_r=d/R$ | $d$ offset of normal force, $R$ radius |
| Angle of repose | $\tan\theta_r=\mu_s$ | $\theta_r$ angle of repose |
| Incline, down | $a=g(\sin\theta-\mu_k\cos\theta)$ | |
| Incline, up | $a=g(\sin\theta+\mu_k\cos\theta)$ (decel.) | |
| Pull at angle | $F=\dfrac{\mu mg}{\cos\theta+\mu\sin\theta}$ | $F_{\min}=\mu mg/\sqrt{1+\mu^2}$ |
| Table + hanging | $a=\dfrac{m_2-\mu_km_1}{m_1+m_2}g$ | |
| Max stacked accel. | $a_{\max}=\mu_sg$ | |
| Linear drag | $v=v_t(1-e^{-t/\tau})$, $\tau=m/b$, $v_t=mg/b$ | |
| Quadratic drag | $v=v_t\tanh(gt/v_t)$, $v_t=\sqrt{mg/k}$ | $k=\tfrac12C_d\rho A$ |
| Flat curve | $v_{\max}=\sqrt{\mu_sgr}$ | |
| Banked (no friction) | $\tan\theta=v^2/rg$ | |
| Braking distance | $d=v^2/(2\mu g)$ | |

## Answer Key

### Level A
- **A1.** $117.6$ N; $147.6$ N
- **A2.** $147$ N
- **A3.** $73.5$ N
- **A4.** No motion; $f = 20$ N
  - Max static friction $= 24.5$ N, which exceeds the push.
- **A5.** $3.04$ m/s²
- **A6.** $36.9^\circ$; $\mu_s = 0.75$
- **A7.** $29.2$ m
- **A8.** $20.1$ N (up the slope)
- **A9.** $\mu_k = \tan15^\circ = 0.268$
- **A10.** $11.8$ N
- **A11.** $2.06$ m/s²
- **A12.** $14$ m/s

### Level B
- **B1.** $a = 1.51$ m/s²
  - $N = 147 - 30 = 117$ N.
  - $a = (51.96 - 29.25)/15 = 1.51$ m/s².
- **B2.** $a = 0.514$ m/s²
  - $N = 177$ N.
  - $a = (51.96 - 44.25)/15 = 0.514$ m/s².
- **B3.**
  - (a) Up: $a = g(\sin37^\circ + 0.15\cos37^\circ) = 7.07$ m/s²; $d = 4.53$ m.
  - (b) Down: $a = 4.72$ m/s²; $v = 6.54$ m/s.
  - Part (b) assumes it slides back, which needs $\mu_s < \tan37^\circ = 0.75$.
- **B4.** $a = 3.04$ m/s², $T = 15.0$ N
- **B5.** $a = 0.856$ m/s², $T = 44.7$ N
- **B6.** $26.5$ N
  - $(9.0)(0.30)(9.8) = 26.46$ N.
- **B7.** $a_{\max} = 3.92$ m/s²; $t = 5.10$ s
- **B8.** $k = mg/v_t^2 = 735/25 = 29.4$ kg/m
- **B9.** $v = 0.30(1 - e^{-2.5}) = 0.275$ m/s
- **B10.** $\tan\theta = 625/980 \Rightarrow \theta = 32.5^\circ$
- **B11.** It slides; $a = 4.05$ m/s²
  - $\tan40^\circ = 0.84 > 0.50$.
  - $a = g(\sin40^\circ - 0.30\cos40^\circ) = 4.05$ m/s².
- **B12.** Single book: max $= \mu_smg = 1.96$ N; stacked: $3.92$ N (factor of $2$)
  - Stacked, $N$ doubles, so the limit becomes $0.4(1.0\times9.8) = 3.92$ N.

### Level C
- **C1.** $\tan\theta = \mu$, $F_{\min} = \mu mg/\sqrt{1+\mu^2}$; $N = 0$ when $\sin\theta = mg/F$.
  - Maximise $\cos\theta + \mu\sin\theta$.
  - $N = 0$ when $F\sin\theta = mg$.
- **C2.** Hold: $F = mg\dfrac{\sin\theta - \mu\cos\theta}{\cos\theta + \mu\sin\theta}$; move up: $F = mg\dfrac{\sin\theta + \mu\cos\theta}{\cos\theta - \mu\sin\theta}$.
  - Impossible to move up when $\tan\theta \ge 1/\mu$ (self-locking).
  - Method: along the slope $F\cos\theta \pm f = mg\sin\theta$.
  - Perpendicular: $N = mg\cos\theta + F\sin\theta$.
- **C3.** $T_2 = T_1e^{\mu\varphi}$; for $\varphi = 3\pi$, $e^{0.9\pi} = 16.9$.
  - An element $d\varphi$ presses with normal force $T\,d\varphi$.
  - So $dT = \mu T\,d\varphi$.
- **C4.** $\ell = \mu L/(1+\mu)$
  - Hanging weight $\ell\lambda g$ equals max friction $\mu(L - \ell)\lambda g$.
- **C5.** Slides $x = 2\tan\theta/\alpha$; $v_{\max} = \sqrt{g\sin\theta\tan\theta/\alpha}$.
  - $mg\sin\theta - \alpha x\,mg\cos\theta = m\,v\,dv/dx$.
  - Integrate: $v^2/2 = g\sin\theta\,x - \tfrac12\alpha g\cos\theta\,x^2$.
  - Stops at $x = 2\tan\theta/\alpha$; maximum speed at $x = \tan\theta/\alpha$.
- **C6.** $H = \dfrac{v_t^2}{2g}\ln\!\left(1 + \dfrac{v_0^2}{v_t^2}\right)$
  - Going up: $v\,dv/dy = -g(1 + v^2/v_t^2)$.
  - $\displaystyle\int_0^{v_0}\dfrac{v\,dv}{1 + v^2/v_t^2} = \dfrac{v_t^2}{2}\ln(1 + v_0^2/v_t^2) = gH$.
- **C7.** $v = v_0/3$; $t = \dfrac{2v_0}{3\mu g}$; slide distance $= \dfrac{v_0^2}{3\mu g}$.
  - Momentum conservation: $mv_0 = (m + 2m)v$.
  - Relative deceleration is $\mu g(1 + \tfrac12)$.
- **C8.** $v \ge 9.9$ m/s
  - $N = mv^2/R$ (horizontal) and $\mu_sN \ge mg$.
  - $v \ge \sqrt{gR/\mu_s} = \sqrt{9.8(5.0)/0.50} = 9.9$ m/s.
