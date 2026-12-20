# Chapter 7 — Circular Motion
*Grade 11*

## Learning Goals
By the end of this chapter you will be able to:
- Describe circular motion with angular position, angular velocity and period, and relate them to linear speed ($v=\omega r$).
- Derive the centripetal acceleration $a_c=v^2/r=\omega^2 r$ both geometrically and by differentiating the position vector.
- Analyse **non-uniform** circular motion by splitting the acceleration into radial (centripetal) and tangential components.
- Identify what physical force supplies the centripetal force in each situation (tension, gravity, friction, normal force) and write Newton's second law along the radial direction.
- Solve problems on flat and banked curves (with and without friction), the conical pendulum, and objects on turntables.
- Analyse motion in a vertical circle (string, rod, track), including the minimum speeds for completing the circle and the loop-the-loop.
- Find where a body leaves a curved surface by setting the normal force to zero.
- Explain the **centrifugal pseudo force** in a rotating frame, and apply it to the apparent weight on a rotating Earth and to artificial gravity.

## Key Terms
**angular displacement**, **angular velocity** ($\omega$), **angular acceleration** ($\alpha$), **period**, **frequency**, **centripetal acceleration**, **centripetal force**, **tangential acceleration**, **banking angle**, **conical pendulum**, **loop-the-loop**, **critical speed**, **centrifugal force (pseudo force)**, **rotating frame**, **Coriolis force**.

---

## 1. Describing Motion on a Circle
A particle moves on a circle of radius $r$. Its position is fixed by the angle $\theta$ measured from a reference line. Distance along the arc is $s = r\theta$ (with $\theta$ in **radians**, the only unit for which this is true).

**Angular velocity and period.** The rate at which the angle changes is the angular velocity:

$$\omega = \frac{d\theta}{dt}\quad(\text{rad/s}).$$

For uniform circular motion $\omega$ is constant, one revolution ($2\pi$ rad) takes the **period** $T$ and the **frequency** is $f = 1/T$ (Hz):

$$\omega = \frac{2\pi}{T} = 2\pi f.$$

Differentiating $s=r\theta$ with $r$ constant gives the speed

$$v = \frac{ds}{dt} = r\omega.$$

*Unit conversions:* $1\ \text{rev/min} = 2\pi/60\ \text{rad/s} = 0.1047$ rad/s. A disc spinning at $3000$ rpm has $\omega=314$ rad/s.

**Even at constant speed, the velocity changes.** Velocity is a vector; its *direction* keeps rotating. A change in velocity means acceleration, so a particle on a circle is accelerating even though its speed is constant.

![Velocity and acceleration in uniform circular motion](assets/ch007-centripetal.svg)

## 2. Centripetal Acceleration

### Derivation 1: geometry
In a short time $\Delta t$ the particle moves through angle $\Delta\theta$. The velocity vector, of constant magnitude $v$, rotates through the same angle. The change $\Delta\vec v$ is the base of an isosceles triangle with two sides of length $v$ and apex angle $\Delta\theta$, so for small $\Delta\theta$

$$\lvert\Delta\vec v\rvert \approx v\,\Delta\theta.$$

The direction of $\Delta\vec v$ is perpendicular to $\vec v$ and points toward the centre (as $\Delta\theta\to0$). Hence

$$a_c = \lim_{\Delta t\to0}\frac{\lvert\Delta\vec v\rvert}{\Delta t} = v\,\frac{d\theta}{dt} = v\omega = \frac{v^2}{r} = \omega^2 r.$$

### Derivation 2: vectors and calculus
Take the centre as origin: $\vec r(t) = r(\cos\omega t\,\hat\imath + \sin\omega t\,\hat\jmath)$. Then

$$\vec v = \frac{d\vec r}{dt} = r\omega(-\sin\omega t\,\hat\imath + \cos\omega t\,\hat\jmath),\qquad \vec a = \frac{d\vec v}{dt} = -r\omega^2(\cos\omega t\,\hat\imath+\sin\omega t\,\hat\jmath) = -\omega^2\vec r.$$

So $\vec a$ is *antiparallel to $\vec r$* (toward the centre) with magnitude $\omega^2 r$. Also $\vec v\cdot\vec r = 0$: the velocity is tangent to the circle.

### Centripetal force
Newton's second law says a net force is needed: $F_c = ma_c$,

$$\boxed{F_c = \frac{mv^2}{r} = m\omega^2 r = \frac{4\pi^2 mr}{T^2}.}$$

**"Centripetal force" is not a new force.** It is the name for the *net radial force toward the centre*, supplied by tension, gravity, friction, a normal force, or a combination. Never draw it as an extra arrow in a free-body diagram; draw the real forces and then say their radial sum equals $mv^2/r$.

| Situation | What supplies the centripetal force |
|---|---|
| Ball on a string (horizontal) | Tension |
| Planet around Sun | Gravity |
| Car on flat curve | Static friction from road |
| Car on banked curve | Horizontal component of $N$ (plus friction) |
| Rider on rotor wall | Normal force of wall |
| Electron in magnetic field | Magnetic force $qvB$ |
| Moon in orbit | Gravity |

> **Why it works.** If the string is cut, the ball flies off in a straight line tangent to the circle. That is Newton's first law: with no force the velocity is unchanged. The centripetal force is what keeps *bending* the path.

**Rules of thumb.** For a given speed, a tighter curve needs a bigger force ($F\propto1/r$); for a given radius, doubling the speed quadruples the force ($F\propto v^2$). This is why highway curves have posted speed limits and why accidents at high speed are so much worse.

## 3. Non-Uniform Circular Motion
If speed changes along the circle, there are two components of acceleration:

- **Radial (centripetal)**: $a_r = v^2/r$ toward the centre, changes the *direction* of $\vec v$.
- **Tangential**: $a_t = dv/dt = r\alpha$ along the velocity, changes the *magnitude* of $\vec v$, where $\alpha=d\omega/dt$ is the angular acceleration.

These are perpendicular, so

$$a = \sqrt{a_c^2 + a_t^2} = \sqrt{\frac{v^4}{r^2} + r^2\alpha^2},$$

and the angle $\beta$ between the total acceleration and the inward radius satisfies $\tan\beta = a_t/a_c$. Newton's second law is applied separately: $\sum F_{radial,in} = mv^2/r$ and $\sum F_{tangential} = m\,dv/dt$. If the tangential force (e.g., engine thrust or gravity along the path) is non-zero, the particle speeds up or slows down.

**Rotational kinematics analogy.** With constant $\alpha$: $\omega=\omega_0+\alpha t$, $\theta=\omega_0 t+\tfrac12\alpha t^2$, $\omega^2=\omega_0^2+2\alpha\theta$, exactly parallel to linear kinematics (see [Chapter 3](003-kinematics-1d.md) and [Chapter 10](010-rotation.md)).

## 4. Flat Curves and Turntables
On a flat road the only horizontal force on a car is static friction from the road (the tyres do not slide, so it is *static* friction). It points toward the centre of the curve and supplies the centripetal force:

$$f_s = \frac{mv^2}{r}\le\mu_s mg \;\Longrightarrow\; v\le\sqrt{\mu_s g r}.$$

The mass cancels: a truck and a scooter have the same limiting speed. If $v$ exceeds this, the car skids tangentially outward (not "thrown outward"; it simply continues straight while the road curves away). A coin on a turntable behaves similarly: it stays put while $m\omega^2r\le\mu_smg$, i.e. $\omega\le\sqrt{\mu_s g/r}$; coins farther from the centre slide off first.

**Wet roads.** If $\mu_s$ falls from $0.9$ to $0.4$, the maximum cornering speed drops by $\sqrt{0.4/0.9}=0.67$, i.e. to two-thirds. Drivers must slow by a third for the same curve.

## 5. Banked Curves

### Frictionless bank
Tilt the road by $\theta$ toward the centre. Forces on the car: weight $mg$ (down) and normal force $N$ (perpendicular to the road). The normal force has a horizontal component $N\sin\theta$ toward the centre:

$$N\sin\theta = \frac{mv^2}{r},\qquad N\cos\theta = mg \;\Rightarrow\; \boxed{\tan\theta = \frac{v^2}{rg}}.$$

![Forces on a car on a frictionless banked curve](assets/ch007-banked-road.svg)

The angle for which no friction is needed is the **design (ideal) angle** for speed $v_0=\sqrt{rg\tan\theta}$. Note the mass cancels again.

### Banked curve with friction
At the **maximum** speed the car is about to slide *up* the bank, so friction acts *down* the slope. Resolve horizontally (toward centre) and vertically:

$$N\sin\theta + \mu N\cos\theta = \frac{mv^2}{r},\qquad N\cos\theta - \mu N\sin\theta = mg.$$

Dividing:

$$v_{\max}^2 = rg\,\frac{\sin\theta+\mu\cos\theta}{\cos\theta-\mu\sin\theta} = rg\,\frac{\tan\theta+\mu}{1-\mu\tan\theta}.$$

At the **minimum** speed the car is about to slide *down*, friction acts up the slope, and the signs of $\mu$ flip:

$$v_{\min}^2 = rg\,\frac{\tan\theta-\mu}{1+\mu\tan\theta}\qquad(\text{valid if }\tan\theta>\mu;\ \text{otherwise }v_{\min}=0).$$

Both reduce to $rg\tan\theta$ when $\mu=0$. If $\mu\tan\theta\ge1$ there is no upper limit: the car can never slide up the bank (self-locking, compare [Chapter 6](006-friction-applications.md)).

**Real-world connections.** Velodromes, race tracks, railway curves (outer rail raised), and aeroplanes in a coordinated turn (the wings bank, so that lift $L$ provides $L\sin\theta = mv^2/r$ and $L\cos\theta=mg$, the same equation). A cyclist leaning at angle $\theta$ from the vertical on a flat road satisfies $\tan\theta = v^2/(rg)$ too: the ground's reaction (normal plus friction) acts along the line through the centre of mass.

## 6. The Conical Pendulum
A bob of mass $m$ on a string of length $L$ moves in a *horizontal* circle, the string making angle $\theta$ with the vertical. Radius: $r=L\sin\theta$.

![Conical pendulum](assets/ch007-conical-pendulum.svg)

$$\text{vertical: } T\cos\theta = mg;\qquad \text{horizontal: } T\sin\theta = m\omega^2 L\sin\theta.$$

From the second, $T = m\omega^2L$ (for $\theta\neq0$), and then

$$\cos\theta = \frac{g}{\omega^2L},\qquad \tan\theta=\frac{v^2}{rg},\qquad \boxed{T_{period}=2\pi\sqrt{\frac{L\cos\theta}{g}}.}$$

Insights: (i) the circular motion exists only if $\omega^2>g/L$; below that, the bob hangs at rest at $\theta=0$. (ii) As $\omega\to\infty$, $\theta\to90^\circ$ but never reaches it, because a string cannot exert a purely horizontal force against gravity. (iii) For small $\theta$, $T_{period}\approx2\pi\sqrt{L/g}$, the period of a simple pendulum (see [Chapter 14](014-shm.md) for the oscillation).

The same equations govern a particle on the inside of a smooth cone or funnel (problem C5) and a fairground "chair swing" ride.

## 7. Motion in a Vertical Circle
Now gravity changes the speed: the object is slowest at the top and fastest at the bottom. The motion is non-uniform, so use energy conservation for the speed and Newton's law for the forces.

![Forces at the top, side and bottom of a vertical circle](assets/ch007-vertical-circle.svg)

### Tension (or normal force) at general position
Let $\varphi$ be the angle from the *lowest* point, and $L$ the radius. The radial equation (toward the centre) is

$$T - mg\cos\varphi = \frac{mv^2}{L}.$$

Energy conservation from the bottom (speed $v_b$): $v^2 = v_b^2 - 2gL(1-\cos\varphi)$. Substituting,

$$T(\varphi) = \frac{mv_b^2}{L} + mg(3\cos\varphi - 2).$$

Special cases: bottom ($\varphi=0$): $T_b=\dfrac{mv_b^2}{L}+mg$; top ($\varphi=\pi$): $T_t=\dfrac{mv_b^2}{L}-5mg$. Therefore for *any* speed,

$$T_b - T_t = 6mg.$$

### Completing the circle with a string
A string can only pull. If $T$ would become negative, the string goes slack and the bob leaves the circle. The critical position is the top, where $T_t\ge0$:

$$T_t + mg = \frac{mv_t^2}{L}\ge mg \;\Rightarrow\; v_{t,\min}=\sqrt{gL},$$

and from energy conservation, $v_b^2 = v_t^2+4gL$:

$$\boxed{v_{b,\min}=\sqrt{5gL}.}$$

At this minimum the tension at the bottom is $6mg$.

### With a rigid rod (or a bead on a ring, or a tube)
A rod can push as well as pull, so the minimum speed at the top is $0$ (the object just balances there), and $v_{b,\min}=\sqrt{4gL}=2\sqrt{gL}$.

### Loop-the-loop on a track
A cart or marble on a track can lose contact like the string case (the track can only push). At the top of a loop of radius $R$, normal force $N$ and gravity both point down:

$$N + mg = \frac{mv^2}{R},\qquad v_{top}\ge\sqrt{gR}.$$

![Loop-the-loop track](assets/ch007-loop-the-loop.svg)

Starting from rest at height $h$ above the bottom (frictionless, point mass): $mgh = mg(2R)+\tfrac12 mv_{top}^2$. Setting $v_{top}^2=gR$:

$$h_{\min} = 2R + \tfrac12R = \boxed{2.5R.}$$

For a solid sphere that *rolls* without slipping, some energy goes into rotation (kinetic energy $=\tfrac7{10}mv^2$), so the required height is larger: $h_{\min}=2.7R$ (for radius of the ball much less than $R$), derived in [Chapter 10](010-rotation.md).

**Passenger forces.** At the top of a roller-coaster loop, a rider feels $N=m(v^2/R-g)$; at the bottom, $N=m(v^2/R+g)$. At the bottom of a loop the rider is pressed hard into the seat; at the top with $v^2=gR$ the rider feels weightless ($N=0$).

### Leaving a surface: sliding off a sphere
A small block slides from rest at the top of a smooth hemisphere of radius $R$. At angle $\theta$ from the vertical, energy gives $v^2=2gR(1-\cos\theta)$. Radial equation toward the centre: $mg\cos\theta - N = mv^2/R$:

$$N = mg\cos\theta - 2mg(1-\cos\theta) = mg(3\cos\theta-2).$$

The block leaves when $N=0$: $\cos\theta=\tfrac23$, $\theta=48.2^\circ$, at speed $v=\sqrt{2gR/3}$, with an angle independent of mass and radius. This is a standard "leaving the surface" problem: set $N=0$ at the departure point.

## 8. Rotating Frames and the Centrifugal Force
In an inertial frame, a passenger in a turning car continues in a straight line and the car door pushes inward on her. In the car's *rotating* frame, which is non-inertial, she seems to be pressed outward. To use $\sum\vec F=m\vec a$ in a frame rotating with angular velocity $\omega$, we must add **pseudo forces**:

- the **centrifugal force**, $\vec F_{cf}=m\omega^2\vec r$, radially outward for an object at distance $r$ from the axis;
- the **Coriolis force**, $\vec F_{Cor}=-2m\,\vec\omega\times\vec v'$, acting on objects moving with velocity $\vec v'$ relative to the rotating frame.

Pseudo forces have no reaction partner and no physical agent; they exist only in the non-inertial description. In the rotating frame an object at rest feels the real inward force plus the outward centrifugal force and is in "equilibrium": e.g. a conical pendulum in the frame rotating with the bob: $T\sin\theta = m\omega^2 L\sin\theta$ (radial balance with centrifugal force), the same equation as before.

**Coriolis effect.** The Coriolis force is perpendicular to velocity; it deflects winds in cyclones (anticlockwise in the northern hemisphere) and tends to rotate the plane of a Foucault pendulum. It does no work (it is $\perp\vec v'$). (See problem C7 for an explicit use.)

### Apparent weight on a rotating Earth
At latitude $\lambda$ a body moves on a circle of radius $R\cos\lambda$ with $\omega=7.29\times10^{-5}$ rad/s. The centripetal part of gravity is "used up" in this motion. At the equator,

$$g_{eff}=g-\omega^2R=g-(7.29\times10^{-5}\ \text{s}^{-1})^2(6.37\times10^6\ \text{m}) = g-0.0339\ \text{m/s}^2,$$

about $0.35\%$ smaller than $g$. (Another $0.3\%$-level difference between pole and equator arises because Earth bulges at the equator.) At the poles the effect vanishes. For latitude $\lambda$ the radial reduction is $\omega^2R\cos^2\lambda$.

### Artificial gravity
A rotating space station of radius $r$ gives an apparent gravity $\omega^2r$ at the rim. For $1g$ at $r=100$ m, $\omega=\sqrt{g/r}=0.313$ rad/s (period $20$ s, $3$ rpm). Because $a=\omega^2r$ varies with $r$, a $1.8$ m tall person feels $1.8\%$ less at the head than at the feet. Small stations spin faster, and the Coriolis force on moving heads makes people dizzy, so designers prefer large radii and rates under about $2$–$4$ rpm.

## 9. Problem-Solving Strategy
1. Draw the path; find the centre of the circle at that instant.
2. Draw the real forces on the body only (no "centripetal force" arrow).
3. Choose axes: one along the line toward the centre, one tangent.
4. Write $\sum F_{toward\ centre}=mv^2/r$ and $\sum F_{tangent}=m\,dv/dt$.
5. Use energy conservation to relate speeds at different points.
6. Check limiting conditions: $N\ge0$ or $T\ge0$ (contact is lost when they reach zero), $f\le\mu N$.

---

## Worked Examples

### Example 1 — The Moon

**Given:**
- $r = 3.84\times10^8$ m
- $T = 27.3$ days

**Find:** the Moon's speed and centripetal acceleration.

**Solution:**

**Step 1 — Period in seconds.**

$$T = 27.3\times86400 = 2.359\times10^6\ \text{s}$$

**Step 2 — Orbital speed.**

$$v = \frac{2\pi r}{T} = \frac{2\pi(3.84\times10^8)}{2.359\times10^6} = 1.02\times10^3\ \text{m/s}$$

**Step 3 — Centripetal acceleration.**

$$a_c = \frac{v^2}{r} = \frac{(1023)^2}{3.84\times10^8} = 2.72\times10^{-3}\ \text{m/s}^2$$

**Check:** Newton's calculation using the inverse-square law gives

$$g\left(\frac{R_E}{r}\right)^2 = 9.8\left(\frac{6.37\times10^6}{3.84\times10^8}\right)^2 = 2.7\times10^{-3}\ \text{m/s}^2\ ✓$$

This agreement supports the inverse-square law of gravitation.

**Answer:** $v = 1.02\times10^3$ m/s, $a_c = 2.72\times10^{-3}$ m/s².

### Example 2 — Centrifuge

**Given:**
- $3000$ rpm
- $r = 0.10$ m

**Find:** the acceleration in units of $g$.

**Solution:**

**Step 1 — Angular speed.**

$$\omega = 3000\times\frac{2\pi}{60} = 314\ \text{rad/s}$$

**Step 2 — Centripetal acceleration.**

$$a = \omega^2r = (314)^2(0.10) = 9.87\times10^3\ \text{m/s}^2$$

**Step 3 — In units of $g$.**

$$a = 1.01\times10^3\,g$$

**Answer:** $a = 9.87\times10^3$ m/s² $= 1.01\times10^3\,g$.

### Example 3 — Non-uniform motion

**Given:**
- $v = 15$ m/s, $r = 50$ m
- $a_t = 2.0$ m/s² along the path

**Find:** the total acceleration and its direction.

**Solution:**

**Step 1 — Centripetal component.**

$$a_c = \frac{15^2}{50} = 4.5\ \text{m/s}^2$$

**Step 2 — Total acceleration.**

$$a = \sqrt{a_c^2 + a_t^2} = \sqrt{4.5^2 + 2.0^2} = 4.92\ \text{m/s}^2$$

**Step 3 — Direction from the inward radius.**

$$\phi = \arctan\!\left(\frac{2.0}{4.5}\right) = 24.0^\circ\ \text{(tilted forward)}$$

**Check:** units m/s² ✓; the total acceleration is larger than either component ✓.

**Answer:** $a = 4.92$ m/s², $24.0^\circ$ forward of the inward radius.

### Example 4 — Speed as a function of time (calculus)

**Given:**
- Circle of radius $r = 12$ m
- $v = 3t$ (SI units)

**Find:** the time when $a_c = a_t$.

**Solution:**

**Step 1 — Tangential acceleration.**

$$a_t = \frac{dv}{dt} = 3\ \text{m/s}^2$$

**Step 2 — Centripetal acceleration.**

$$a_c = \frac{v^2}{r} = \frac{9t^2}{12} = 0.75t^2$$

**Step 3 — Set them equal.**

$$0.75t^2 = 3\ \Rightarrow\ t^2 = 4\ \Rightarrow\ t = 2.0\ \text{s}$$

**Step 4 — Speed and total acceleration then.**

$$v = 6.0\ \text{m/s}$$

$$a = 3\sqrt2 = 4.24\ \text{m/s}^2\ \text{at}\ 45^\circ\ \text{to the radius}$$

**Answer:** $t = 2.0$ s, where $v = 6.0$ m/s and $a = 4.24$ m/s².

### Example 5 — Banked curve with friction

**Given:**
- $r = 100$ m, $\theta = 15^\circ$
- $\mu_s = 0.40$

**Find:** the range of safe speeds.

**Solution:**

**Step 1 — Maximum speed.** With $\tan15^\circ = 0.2679$:

$$v_{\max}^2 = rg\,\frac{\tan\theta + \mu}{1 - \mu\tan\theta} = 980\times\frac{0.6679}{1 - 0.1072} = 980(0.7481) = 733\ \text{m}^2/\text{s}^2$$

$$v_{\max} = 27.1\ \text{m/s}\ (97.5\ \text{km/h})$$

**Step 2 — Minimum speed.** Here $\tan\theta - \mu = -0.132 < 0$, so there is no minimum.

A stopped car does not slide down because $\mu_s > \tan\theta$.

**Answer:** safe speeds from $0$ to $27.1$ m/s.

### Example 6 — Conical pendulum

**Given:**
- $m = 0.50$ kg, $L = 1.2$ m
- $\theta = 30^\circ$ to the vertical

**Find:** the period, tension and speed.

**Solution:**

**Step 1 — Period.**

$$T_{\text{period}} = 2\pi\sqrt{\frac{L\cos\theta}{g}} = 2\pi\sqrt{\frac{1.2(0.866)}{9.8}} = 2\pi(0.3257) = 2.05\ \text{s}$$

**Step 2 — Tension.** The vertical component balances the weight.

$$T = \frac{mg}{\cos\theta} = \frac{4.9}{0.866} = 5.66\ \text{N}$$

**Step 3 — Radius and speed.**

$$r = L\sin\theta = 0.60\ \text{m}$$

$$v = \frac{2\pi r}{T_{\text{period}}} = 1.84\ \text{m/s}$$

**Check:** the horizontal component supplies the centripetal force.

$$\frac{mv^2}{r} = \frac{0.5(3.39)}{0.6} = 2.83\ \text{N} = T\sin\theta = 5.66(0.5)\ ✓$$

**Answer:** period $2.05$ s, $T = 5.66$ N, $v = 1.84$ m/s.

### Example 7 — Whirling a ball in a vertical circle

**Given:**
- $m = 0.30$ kg, $L = 0.80$ m

**Find:** the minimum speeds at the top and bottom, and the tension at the bottom at that minimum.

**Solution:**

**Step 1 — Minimum speed at the top.** The tension is zero there.

$$v_{t,\min} = \sqrt{gL} = \sqrt{9.8(0.80)} = 2.80\ \text{m/s}$$

**Step 2 — Minimum speed at the bottom.** Use energy conservation.

$$v_{b,\min} = \sqrt{5gL} = 6.26\ \text{m/s}$$

**Step 3 — Tension at the bottom.**

$$T_b = \frac{mv_b^2}{L} + mg = \frac{0.30(39.2)}{0.80} + 2.94 = 14.7 + 2.94 = 17.6\ \text{N}$$

**Check:** $T_b = 6mg$, and

$$6mg = 6(0.30)(9.8) = 17.6\ \text{N}\ ✓$$

**Answer:** $v_{t,\min} = 2.80$ m/s, $v_{b,\min} = 6.26$ m/s, $T_b = 17.6$ N.

### Example 8 — Pilot in a loop

**Given:**
- $m = 70$ kg, $r = 500$ m
- $v = 100$ m/s (constant)

**Find:** the seat force at the top and bottom.

**Solution:**

**Step 1 — Centripetal acceleration.**

$$\frac{v^2}{r} = \frac{10^4}{500} = 20\ \text{m/s}^2$$

**Step 2 — Bottom.** The seat must support the weight and supply the centripetal force.

$$N = m\left(g + \frac{v^2}{r}\right) = 70(29.8) = 2086\ \text{N}\ (3.04\,g)$$

**Step 3 — Top.** The seat force points downward, toward the centre.

$$N = m\left(\frac{v^2}{r} - g\right) = 70(10.2) = 714\ \text{N}$$

**Check:** at the top $v^2/r > g$, so the plane is not in free fall and the pilot stays pressed into the seat. The minimum speed for $N = 0$ at the top is $\sqrt{gr} = 70$ m/s ✓.

**Answer:** bottom $2086$ N, top $714$ N.

### Example 9 — Leaving a sphere

**Given:**
- Smooth hemispherical dome, $R = 1.5$ m
- Block starts from rest at the top

**Find:** where it leaves the dome and its speed there.

**Solution:**

**Step 1 — Angle of departure.** The normal force vanishes when $\cos\theta = 2/3$.

$$\theta = 48.2^\circ$$

**Step 2 — Drop below the top.**

$$h = R(1 - \cos\theta) = 0.50\ \text{m}$$

**Step 3 — Speed from energy conservation.**

$$v = \sqrt{2g(0.50)} = \sqrt{9.8} = 3.13\ \text{m/s}$$

**Check:** $v^2 = 2gR/3 = 9.8\ \text{m}^2/\text{s}^2$, matching $\sqrt{2gR/3}$ ✓.

**Answer:** leaves at $\theta = 48.2^\circ$ from the vertical with $v = 3.13$ m/s.

### Example 10 — Weight at the equator

**Given:**
- $m = 70$ kg
- $\omega = 7.29\times10^{-5}$ rad/s, $R = 6.37\times10^6$ m

**Find:** the reduction of apparent weight at the equator.

**Solution:**

**Step 1 — Centripetal acceleration of the ground.**

$$\omega^2R = (7.29\times10^{-5})^2(6.37\times10^6) = 0.0339\ \text{m/s}^2$$

**Step 2 — Reduction in weight.**

$$\Delta W = m\omega^2R = 70(0.0339) = 2.4\ \text{N}$$

**Check:** this is about $0.35\%$ of $686$ N ✓.

**Answer:** $\Delta W = 2.4$ N.

### Example 11 — A turntable

**Given:**
- $r = 0.25$ m
- $\mu_s = 0.30$

**Find:** the maximum $\omega$ in rad/s and rpm.

**Solution:**

**Step 1 — Friction supplies the centripetal force.**

$$\mu_smg = m\omega^2r$$

**Step 2 — Maximum angular speed.**

$$\omega_{\max} = \sqrt{\frac{\mu_sg}{r}} = \sqrt{\frac{0.30(9.8)}{0.25}} = \sqrt{11.76} = 3.43\ \text{rad/s}$$

**Step 3 — Convert to rpm.**

$$\omega_{\max} = 3.43\times\frac{60}{2\pi} = 32.7\ \text{rpm}$$

**Answer:** $\omega_{\max} = 3.43$ rad/s $= 32.7$ rpm.

### Example 12 — Artificial gravity

**Given:**
- Habitat radius $r = 100$ m
- Point $1.8$ m above the floor

**Find:** the spin rate for $1g$ at the rim, and the difference in $g$ between the floor and a point 1.8 m above it.

**Solution:**

**Step 1 — Spin rate.**

$$\omega = \sqrt{\frac{g}{r}} = \sqrt{\frac{9.8}{100}} = 0.313\ \text{rad/s}$$

This is a period $T = 20.1$ s, or $2.99$ rpm.

**Step 2 — Acceleration 1.8 m above the floor.** There $r' = 98.2$ m.

$$\omega^2r' = 0.0980(98.2) = 9.62\ \text{m/s}^2$$

**Check:** this is a $1.8\%$ drop from $9.8$ m/s² ✓.

**Answer:** $\omega = 0.313$ rad/s ($2.99$ rpm); $g$ drops by $1.8\%$ over 1.8 m.

---

## Common Mistakes
- Drawing a "centripetal force" arrow on a free-body diagram in addition to the real forces.
- Using the centrifugal force in an inertial-frame equation (double counting): use *either* the inertial frame with $mv^2/r$ inward *or* the rotating frame with a pseudo force, never both.
- Saying the object is "thrown outward": when released it moves tangentially.
- Assuming zero acceleration because speed is constant; velocity direction changes.
- Using degrees where radians are needed in $v=r\omega$ and $a_t=r\alpha$.
- Using $N=mg$ at the top or bottom of a loop; the normal force is $m(v^2/r\pm g)$.
- Forgetting $T=0$ (or $N=0$) is the condition for the string to go slack or contact to be lost.
- Forgetting that on a banked road the normal force is *not* $mg$ ($N=mg/\cos\theta$ with no friction).
- Taking $v_{b,\min}=\sqrt{4gL}$ for a string; that is the rod case. For a string it is $\sqrt{5gL}$.
- Using friction $f=\mu N$ (kinetic) for a car that is not skidding: it is static friction, $f\le\mu_sN$.

---

## Practice Sets

### Level A — Basic
1. A car moves at $10$ m/s around a circle of radius $5.0$ m. Find its centripetal acceleration.
2. Convert $120$ rpm to rad/s and find the period.
3. A $0.40$ kg stone on a $0.60$ m string moves at $5.0$ m/s on a frictionless horizontal table. Find the tension.
4. A Ferris wheel of radius $10$ m takes $20$ s per revolution. Find the rider's speed and centripetal acceleration.
5. A $1200$ kg car goes at $15$ m/s around a flat curve of radius $50$ m. What friction force is needed?
6. Find the maximum speed on a flat curve of radius $30$ m with $\mu_s=0.60$.
7. Find the ideal banking angle for $20$ m/s on a curve of radius $100$ m.
8. A $7.26$ kg hammer moves in a circle of radius $2.0$ m at $25$ m/s. Find the force on the chain.
9. Find the angular speed of the Earth's rotation in rad/s.
10. Find the speed of a point on the equator due to Earth's rotation ($R=6.37\times10^6$ m).
11. A wheel of radius $0.30$ m has $\alpha=4.0$ rad/s². Find the tangential acceleration, and the centripetal acceleration when $\omega=5.0$ rad/s.
12. Find the speed of a satellite skimming Earth's surface ($R=6.4\times10^6$ m, $g=9.8$ m/s²).

### Level B — Standard
1. A $1000$ kg car crosses a circular hump of radius $40$ m at $10$ m/s. Find the normal force, and the speed at which it leaves the road.
2. The same car passes through a dip of radius $40$ m at $10$ m/s. Find the normal force.
3. A conical pendulum with $L=0.80$ m rotates with $\omega=5.0$ rad/s. Find the angle with the vertical, and the tension for a $0.20$ kg bob.
4. A curve of radius $60$ m is banked at $20^\circ$ with $\mu_s=0.30$. Find the maximum and minimum safe speeds.
5. A bucket of water is whirled in a vertical circle of radius $0.90$ m. Find the minimum speed at the top and the corresponding speed at the bottom.
6. In a rotor ride of radius $2.0$ m, $\mu_s=0.40$ between rider and wall. Find the minimum rpm for the floor to drop away safely.
7. A block on a turntable has $\mu_s=0.30$ at $0.25$ m. Find the maximum $\omega$.
8. A pilot of $80$ kg pulls out of a dive along a circular arc of radius $600$ m at $120$ m/s. Find the force from the seat at the bottom, in units of $g$.
9. A frictionless loop has $R=3.0$ m. Find (a) the minimum starting height from rest, (b) the speed at the bottom for that start, and (c) the normal force on a $0.20$ kg block at the top if started from $9.0$ m.
10. A particle moves on a circle of radius $2.0$ m with $\omega=4t$ (rad/s). Find the total acceleration at $t=1.5$ s.
11. Find the reduction in effective $g$ due to Earth's rotation at latitude $45^\circ$ (radial component only).
12. A cyclist rides at $8.0$ m/s around a flat circle of radius $15$ m. At what angle to the vertical must she lean?

### Level C — Challenge
1. A small block slides from rest down a smooth sphere of radius $R$ starting at the top. Show it leaves at $\cos\theta=\tfrac23$ from the vertical. How high above the ground (sphere resting on the ground) is the departure point?
2. A bead slides without friction on a vertical circular hoop of radius $R$ that rotates about its vertical diameter with constant $\omega$. Find the equilibrium positions, and the condition for a non-trivial one.
3. A particle moves along a circle of radius $R$ with speed proportional to the arc length $s$ travelled from a starting point, $v=bs$ with $b$ constant. Find $a_t$, $a_c$, the magnitude of $\vec a$, and the angle between $\vec a$ and $\vec v$ as functions of $s$.
4. A pendulum bob on a light string of length $L$ is released from the horizontal position. At what angle $\varphi$ from the downward vertical is the acceleration of the bob horizontal? Find the tension there.
5. A particle moves in a horizontal circle on the inside of a smooth cone (apex down, half-angle $\alpha$ from the vertical axis). Find its speed as a function of radius $r$, and evaluate for $\alpha=30^\circ$, $r=0.50$ m.
6. A ball on a string moves in a vertical circle. The tension at the top is exactly $mg$. Find the tension at the bottom and the ratio of the speeds $v_b/v_t$. Show also that $T_b-T_t=6mg$ for any speed.
7. A bead on a smooth horizontal rod rotates with the rod at constant $\omega$ about a vertical axis through one end. It is released from rest (relative to the rod) at $r_0$. Find $r(t)$ and the force the rod exerts on the bead.
8. A particle slides on the inside of a smooth vertical circular track of radius $R$ starting at the bottom with speed $v_0=\sqrt{3gR}$. Show that it leaves the track and find the angle, the speed there, and the maximum height reached above the bottom.

---

## Chapter Summary
- $v=\omega r$, $\omega=2\pi/T$; uniform circular motion has $a_c=v^2/r=\omega^2r$ toward the centre.
- Centripetal force is the *net inward radial force*, $mv^2/r$, not a separate force.
- In non-uniform motion, $a_t=dv/dt=r\alpha$ along the path, $a=\sqrt{a_c^2+a_t^2}$.
- Flat curve: $v_{\max}=\sqrt{\mu_sgr}$; frictionless banked curve: $\tan\theta=v^2/rg$; with friction, $v^2=rg(\tan\theta\pm\mu)/(1\mp\mu\tan\theta)$.
- Conical pendulum: $\cos\theta=g/\omega^2L$, period $2\pi\sqrt{L\cos\theta/g}$.
- Vertical circle with string: $v_{top}\ge\sqrt{gL}$, $v_{bottom}\ge\sqrt{5gL}$, $T_b-T_t=6mg$; rod: $v_{b}\ge2\sqrt{gL}$; loop-the-loop height $h=2.5R$.
- Contact is lost when $N=0$ (or $T=0$): sliding off a sphere at $\cos\theta=2/3$.
- In a rotating frame add the centrifugal force $m\omega^2r$ (outward) and the Coriolis force $-2m\vec\omega\times\vec v'$.

## Formula Sheet
| Quantity | Equation | Symbols |
|---|---|---|
| Angular velocity | $\omega=d\theta/dt=2\pi/T=2\pi f$ | rad/s |
| Linear speed | $v=r\omega$ | $r$ radius |
| Centripetal acceleration | $a_c=v^2/r=\omega^2r$ | toward centre |
| Centripetal force | $F_c=mv^2/r=m\omega^2r$ | net inward force |
| Tangential acceleration | $a_t=dv/dt=r\alpha$ | $\alpha$ rad/s² |
| Total acceleration | $a=\sqrt{a_c^2+a_t^2}$ | |
| Flat curve | $v_{\max}=\sqrt{\mu_sgr}$ | |
| Banked, no friction | $\tan\theta=v^2/rg$ | |
| Banked with friction | $v^2=rg\dfrac{\tan\theta\pm\mu}{1\mp\mu\tan\theta}$ | upper/lower sign: max/min |
| Conical pendulum | $\cos\theta=g/(\omega^2L)$, $T=m\omega^2L$ | |
| Vertical circle, string | $v_t\ge\sqrt{gL}$, $v_b\ge\sqrt{5gL}$ | |
| Tension, vertical circle | $T=mv_b^2/L+mg(3\cos\varphi-2)$ | $\varphi$ from bottom |
| Loop-the-loop height | $h_{\min}=2.5R$ | point mass |
| Leaving a sphere | $\cos\theta=2/3$ | from top |
| Centrifugal force | $F=m\omega^2r$ | rotating frame |

## Answer Key

### Level A
- **A1.** $20$ m/s²
- **A2.** $12.6$ rad/s; $T = 0.50$ s
- **A3.** $T = mv^2/r = 0.40(25)/0.60 = 16.7$ N
- **A4.** $v = 2\pi r/T = 3.14$ m/s; $a = 0.987$ m/s²
- **A5.** $f = mv^2/r = 1200(225)/50 = 5400$ N
- **A6.** $\sqrt{0.60(9.8)(30)} = 13.3$ m/s
- **A7.** $\theta = \arctan(400/980) = 22.2^\circ$
- **A8.** $F = 7.26(625)/2.0 = 2.27\times10^3$ N
- **A9.** $\omega = 2\pi/86164\ \text{s} \approx 7.29\times10^{-5}$ rad/s
- **A10.** $\omega R = 465$ m/s
- **A11.** $a_t = 1.2$ m/s²; $a_c = \omega^2r = 7.5$ m/s²
- **A12.** $v = \sqrt{gR} = 7.9\times10^3$ m/s

### Level B
- **B1.** $N = 7300$ N; leaves the road at $19.8$ m/s
  - $N = m(g - v^2/r) = 1000(9.8 - 2.5) = 7300$ N.
  - It leaves at $\sqrt{gr} = 19.8$ m/s.
- **B2.** $N = 1000(9.8 + 2.5) = 12\,300$ N
- **B3.** $\theta = 60.7^\circ$; $T = 4.0$ N
  - $\cos\theta = g/\omega^2L = 9.8/20 = 0.49$.
  - $T = m\omega^2L = 0.20(25)(0.80) = 4.0$ N.
- **B4.** $v_{\max} = 20.9$ m/s; $v_{\min} = 5.82$ m/s
- **B5.** $\sqrt{gL} = 2.97$ m/s at the top; $\sqrt{5gL} = 6.64$ m/s at the bottom
- **B6.** $\omega = \sqrt{g/(\mu r)} = 3.50$ rad/s $= 33.4$ rpm
- **B7.** $3.43$ rad/s
- **B8.** $N = 2704$ N $= 3.45$ times the weight
  - $N = m(g + v^2/r) = 80(9.8 + 24) = 2704$ N.
- **B9.**
  - (a) $h = 2.5R = 7.5$ m.
  - (b) $v = \sqrt{2g(7.5)} = 12.1$ m/s.
  - (c) $v_{\text{top}}^2 = 2g(9.0 - 6.0) = 58.8$, so $N = m(v^2/R - g) = 0.20(19.6 - 9.8) = 1.96$ N.
- **B10.** $a = 72.4$ m/s²
  - $\omega = 6.0$ rad/s and $\alpha = 4.0$ rad/s².
  - $a_c = 72$ m/s² and $a_t = 8.0$ m/s².
- **B11.** $\omega^2R\cos^2\lambda = 0.0339(0.5) = 0.0169$ m/s²
- **B12.** $\theta = 23.5^\circ$
  - $\tan\theta = v^2/rg = 64/147$.

### Level C
- **C1.** Departure height $\tfrac53R$ above the ground.
  - Energy and the radial equation give $N = mg(3\cos\theta - 2)$, so $N = 0$ at $\cos\theta = 2/3$.
  - With the sphere's centre at height $R$ above the ground, the height is $R(1 + \tfrac23) = \tfrac53R$.
- **C2.** Equilibria: $\varphi = 0$, $\varphi = \pi$, and $\cos\varphi = g/(\omega^2R)$ (exists only if $\omega^2 > g/R$).
  - With $\varphi$ measured from the bottom, the tangential component of the centrifugal force is $m\omega^2R\sin\varphi\cos\varphi$.
  - It is balanced against $mg\sin\varphi$, giving $\sin\varphi\,(\omega^2R\cos\varphi - g) = 0$.
  - When the non-trivial equilibrium exists, $\varphi = 0$ becomes unstable.
- **C3.** $a_t = b^2s$; $a_c = b^2s^2/R$; $a = b^2s\sqrt{1 + s^2/R^2}$; $\tan\beta = s/R$.
  - $a_t = dv/dt = b\,ds/dt = b^2s$.
  - The angle $\beta$ between $\vec a$ and $\vec v$ satisfies $\tan\beta = a_c/a_t = s/R$.
- **C4.** $\cos\varphi = 1/\sqrt3$ ($\varphi = 54.7^\circ$); $T = \sqrt3\,mg$.
  - $v^2 = 2gL\cos\varphi$, so $a_c = 2g\cos\varphi$ and $a_t = g\sin\varphi$.
  - The vertical components cancel when $a_c\cos\varphi = a_t\sin\varphi$, i.e. $2\cos^2\varphi = \sin^2\varphi$.
  - $T = mv^2/L + mg\cos\varphi = 3mg\cos\varphi = \sqrt3\,mg$.
- **C5.** $v = 2.91$ m/s
  - $N\sin\alpha = mg$ and $N\cos\alpha = mv^2/r$, so $v^2 = gr\cot\alpha$.
  - $v = \sqrt{9.8(0.5)(1.732)} = 2.91$ m/s.
- **C6.** $T_b = 7mg$; $v_b/v_t = \sqrt3$.
  - $v_t^2 = 2gr$ and $v_b^2 = v_t^2 + 4gr = 6gr$.
  - $T_b = mv_b^2/r + mg = 7mg$.
  - General: $T_b - T_t = m(v_b^2 - v_t^2)/r + 2mg = 4mg + 2mg = 6mg$.
- **C7.** $r = r_0\cosh\omega t$; $N = 2m\omega^2r_0\sinh\omega t$ (plus $mg$ vertically).
  - In the rotating frame $\ddot r = \omega^2r$.
  - The rod force perpendicular to the rod balances the Coriolis force: $N = 2m\omega\dot r$.
- **C8.** Leaves at $\cos\varphi = -\tfrac13$ ($\varphi = 109.5^\circ$) with $v = \sqrt{gR/3}$; maximum height $\tfrac{40}{27}R \approx 1.48R$.
  - $v^2 = gR(1 + 2\cos\varphi)$ and $N = mg(1 + 3\cos\varphi)$, with $\varphi$ from the bottom.
  - Then projectile motion: extra rise $\tfrac{4R}{27}$ above the departure point at height $\tfrac43R$.
