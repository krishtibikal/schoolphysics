# Chapter 4 — Motion in a Plane and Projectiles
*Grade 11*

## Learning Goals
By the end of this chapter you will be able to:
- Describe two- and three-dimensional motion with position, velocity and acceleration vectors, and obtain them by differentiating or integrating component by component.
- Treat the components of motion along perpendicular axes independently, and solve constant-acceleration problems in a plane.
- Derive the equations of projectile motion: trajectory, time of flight, maximum height, range, and the impact velocity, including launches from elevated positions.
- Find the optimum launch angle, the complementary-angle result and the envelope ("safety parabola") of all trajectories of a given launch speed.
- Solve projectile problems on inclined planes using tilted axes and derive the maximum range up and down a slope.
- Apply relative velocity in two dimensions to river-boat, rain-and-man, aircraft-in-wind and closest-approach problems.
- Resolve acceleration into tangential and normal components and find the radius of curvature of a trajectory.
- Recognise the limits of the ideal-projectile model and the effects of air resistance.

## Key Terms
**position vector**, **displacement vector**, **velocity vector**, **acceleration vector**, **projectile**, **trajectory**, **time of flight**, **range**, **maximum height**, **angle of projection**, **envelope (safety parabola)**, **relative velocity**, **river–boat problem**, **rain–man problem**, **drift**, **tangential acceleration**, **normal (centripetal) acceleration**, **radius of curvature**.

---

## 1. Kinematics in Two and Three Dimensions

In [Chapter 3](003-kinematics-1d.md) the motion was along a line, and a sign told us the direction. In a plane or in space we use the vector tools of [Chapter 2](002-vectors.md).

**Position vector:** $\vec r(t) = x(t)\hat\imath + y(t)\hat\jmath + z(t)\hat k$.

**Displacement:** $\Delta\vec r = \vec r_2 - \vec r_1$.

**Average velocity:** $\vec v_{\text{avg}} = \Delta\vec r/\Delta t$, in the direction of the displacement.

**Instantaneous velocity:**
$$\vec v = \frac{d\vec r}{dt} = \frac{dx}{dt}\hat\imath + \frac{dy}{dt}\hat\jmath + \frac{dz}{dt}\hat k .$$
It is always **tangent to the path**. To see why, take two points close together on the path: the displacement between them is the chord, which becomes the tangent as the interval shrinks. The speed is $v = \lvert\vec v\rvert = \sqrt{v_x^2 + v_y^2 + v_z^2}$ and the direction of motion is given by $\tan\theta = v_y/v_x$ (be careful with quadrants).

**Acceleration:** $\vec a = \dfrac{d\vec v}{dt} = \dfrac{d^2\vec r}{dt^2}$. Acceleration points in the direction of the *change* of velocity: it can change the speed, the direction, or both.

**The principle of independence of components.** Because $\hat\imath$, $\hat\jmath$, $\hat k$ are constant, each Cartesian component of the equations is a separate one-dimensional problem:
$$a_x = \frac{dv_x}{dt},\quad v_x = \frac{dx}{dt};\qquad a_y = \frac{dv_y}{dt},\quad v_y = \frac{dy}{dt}.$$
They are linked only by the common time $t$. This is how Galileo analysed projectiles: the horizontal and vertical motions go on as if the other did not exist.

**Constant acceleration in a plane.** If $\vec a$ is constant,
$$\vec v = \vec v_0 + \vec at,\qquad\vec r = \vec r_0 + \vec v_0t + \tfrac12\vec at^2,\qquad v^2 = v_0^2 + 2\vec a\cdot\Delta\vec r.$$
These are the equations of Chapter 3 written as vectors (the last one follows by dotting $\vec v = \vec v_0 + \vec a t$ with itself and using $\Delta \vec r = \vec v_0 t + \frac12 \vec a t^2$).

## 2. Projectile Motion

A **projectile** is a body moving under gravity alone, with air resistance neglected. Near Earth's surface the acceleration is constant: $\vec a = -g\hat\jmath$ (with $y$ up). The components are independent:

| | Horizontal ($x$) | Vertical ($y$) |
|---|---|---|
| Acceleration | $a_x = 0$ | $a_y = -g$ |
| Velocity | $v_x = v_0\cos\theta$ (constant) | $v_y = v_0\sin\theta - gt$ |
| Position | $x = (v_0\cos\theta)t$ | $y = (v_0\sin\theta)t - \tfrac12gt^2$ |

Launched from the origin with speed $v_0$ at angle $\theta$ above the horizontal.

![Projectile motion](assets/ch004-projectile.svg)

### 2.1 Trajectory equation
Eliminate $t = x/(v_0\cos\theta)$:
$$y = x\tan\theta - \frac{g\,x^2}{2v_0^2\cos^2\theta}.$$
This is a **parabola**: the path is concave downward. Equivalently, using $1/\cos^2\theta = 1 + \tan^2\theta$,
$$y = x\tan\theta - \frac{gx^2}{2v_0^2}(1 + \tan^2\theta).$$
The second form is a quadratic in $\tan\theta$ — handy for finding the launch angles that reach a given point (see Section 4).

### 2.2 Time of flight, maximum height and range
**Time to the top:** $v_y = 0\Rightarrow t_{\text{top}} = \dfrac{v_0\sin\theta}{g}$.

**Maximum height:** substitute: $H = (v_0\sin\theta)t_{\text{top}} - \tfrac12gt_{\text{top}}^2 = \dfrac{v_0^2\sin^2\theta}{2g}$. (Alternatively, $0 = v_{0y}^2 - 2gH$.)

**Time of flight** (back to launch level): $y = 0\Rightarrow t(v_0\sin\theta - \tfrac12gt) = 0\Rightarrow$
$$T = \frac{2v_0\sin\theta}{g}\quad(= 2t_{\text{top}}).$$

**Range:** $R = v_0\cos\theta\cdot T = \dfrac{2v_0^2\sin\theta\cos\theta}{g}$, i.e.
$$\boxed{R = \frac{v_0^2\sin2\theta}{g}}$$

**Consequences.**
- For fixed $v_0$ the range is greatest when $\sin2\theta = 1$, i.e. $\theta = 45^\circ$, giving $R_{\max} = v_0^2/g$.
- **Complementary angles** ($\theta$ and $90^\circ - \theta$) give the same range, since $\sin2\theta = \sin(180^\circ - 2\theta)$. The steeper path has the longer flight time and greater height.
- The ratio of height to range: $H/R = \tfrac14\tan\theta$. Hence $H = R$ when $\tan\theta = 4$ ($\theta = 76^\circ$).
- Range is proportional to $v_0^2$: doubling the speed quadruples the range. On the Moon ($g/6$) a projectile goes six times farther.

*Why 45° and not something else?* The range is (horizontal speed) × (time of flight). A larger angle increases the flight time but decreases the horizontal speed. The product $\cos\theta\sin\theta$ balances at 45°.

### 2.3 Velocity at any time
$$v = \sqrt{v_x^2 + v_y^2},\qquad\tan\psi = \frac{v_y}{v_x}.$$
At the same height the speed is the same on the way up and on the way down, the direction is mirrored. The speed is minimal at the apex, $v_0\cos\theta$. When it lands at the launch level the speed equals $v_0$ and the angle is $\theta$ below the horizontal.

**Speed from energy (preview).** The speed at height $y$ is $v = \sqrt{v_0^2 - 2gy}$, independent of the launch angle: for the same launch speed, two balls thrown at different angles arrive at the same height with the same speed. This follows by eliminating time in the equations, since $v^2 = v_x^2 + v_y^2 = v_0^2\cos^2\theta + (v_0\sin\theta)^2 - 2g(v_0\sin\theta\,t - \tfrac12gt^2) = v_0^2 - 2gy$. It is a manifestation of energy conservation ([Chapter 8](008-work-energy.md)).

### 2.4 Horizontal launch from a height
Launch horizontally with $v_0$ from height $h$: $x = v_0t$, $y = h - \tfrac12gt^2$. Time to fall: $T = \sqrt{2h/g}$, independent of $v_0$ (a ball dropped and a ball thrown horizontally from the same height land together). Range $= v_0\sqrt{2h/g}$. Impact velocity: $v_x = v_0$, $v_y = -gT$, so $v = \sqrt{v_0^2 + 2gh}$ at an angle $\tan\psi = gT/v_0 = \sqrt{2gh}/v_0$ below the horizontal.

### 2.5 Launch from an elevated point, landing below (or above)
If the landing level differs from the launch level by $h$ (positive when the target is lower), solve $-h = v_0\sin\theta\,t - \tfrac12gt^2$ for $t$ (positive root) and then compute $x = v_0\cos\theta\,t$. The maximum range from height $h$ is attained at an angle *less than* $45^\circ$:
$$\tan\theta_{\text{opt}} = \frac{v_0}{\sqrt{v_0^2 + 2gh}},\qquad R_{\max} = \frac{v_0}{g}\sqrt{v_0^2 + 2gh}.$$
(Derived in Level C Problem 1.) Athletes in the shot put or long throw use release angles near $40^\circ$ for this reason.

### 2.6 Radius of curvature of the path
The acceleration $\vec g$ can be split into components along and perpendicular to the velocity. At the apex the velocity is horizontal and $\vec g$ is entirely normal, so the radius of curvature is $\rho = v^2/g = v_0^2\cos^2\theta/g$. This idea is generalised in Section 7.

### 2.7 The monkey and the hunter
A hunter aims a dart directly at a monkey hanging in a tree, and the monkey lets go at the instant the dart is fired. The dart hits the monkey (provided it reaches the monkey before reaching the ground). In the freely falling frame, both are unaccelerated: the dart moves in a straight line toward the monkey's initial position, and the monkey stays at rest in that frame. In equations: the line of sight direction fixes $y_{\text{dart}}$ and $y_{\text{monkey}}$ both to drop by $\tfrac12gt^2$ relative to their straight-line positions.

### 2.8 Air resistance (qualitative)
Real trajectories are not parabolas: air drag reduces the range, makes the descent steeper than the ascent, lowers the apex and brings the optimum angle below $45^\circ$ (about $35^\circ$–$40^\circ$ for a baseball). A cricket ball hit with $v_0 = 40$ m/s travels perhaps 25% less than the vacuum range. The ideal formulas are accurate for dense, slow, compact objects (a shot put) and poor for light, fast ones (a shuttlecock).

## 3. Projectiles on an Inclined Plane

For a projectile launched from a point on a slope of angle $\alpha$ it is convenient to tilt the axes: $x'$ along the incline and $y'$ perpendicular to it. Then gravity has components
$$g_{x'} = -g\sin\alpha,\qquad g_{y'} = -g\cos\alpha\quad(\text{for an up-slope direction}).$$
Both motions are uniformly accelerated, and landing on the incline means $y' = 0$.

![Projectile on an incline](assets/ch004-incline.svg)

Let the launch speed be $u$ at angle $\theta$ above the horizontal, with the slope rising at angle $\alpha$, so the launch angle to the incline is $\beta = \theta - \alpha$.

- $u_{x'} = u\cos\beta$, $u_{y'} = u\sin\beta$.
- Flight time: $y' = u\sin\beta\,T - \tfrac12g\cos\alpha\,T^2 = 0\Rightarrow T = \dfrac{2u\sin\beta}{g\cos\alpha}$.
- Range along the incline:
$$R = u\cos\beta\,T - \tfrac12g\sin\alpha\,T^2 = \frac{2u^2\sin\beta}{g\cos^2\alpha}\left[\cos\beta\cos\alpha - \sin\beta\sin\alpha\right] = \frac{2u^2\sin\beta\cos(\beta + \alpha)}{g\cos^2\alpha}.$$
Because $\beta + \alpha = \theta$ this is
$$R = \frac{2u^2\sin(\theta - \alpha)\cos\theta}{g\cos^2\alpha}.$$
Using $2\sin A\cos B = \sin(A + B) + \sin(A - B)$: $2\sin(\theta - \alpha)\cos\theta = \sin(2\theta - \alpha) - \sin\alpha$. This is largest when $2\theta - \alpha = 90^\circ$:
$$\theta_{\text{opt}} = 45^\circ + \frac\alpha2,\qquad R_{\max} = \frac{u^2(1 - \sin\alpha)}{g\cos^2\alpha} = \frac{u^2}{g(1 + \sin\alpha)}\quad(\text{up the slope}).$$
(The last step uses $\cos^2\alpha = (1 - \sin\alpha)(1 + \sin\alpha)$.) For a slope descending at angle $\alpha$ replace $\alpha\to-\alpha$: $R_{\max} = u^2/[g(1 - \sin\alpha)]$.

**Checks.** $\alpha = 0$: $R_{\max} = u^2/g$ ✓. For a vertical slope ($\alpha\to90^\circ$) up the slope: $R_{\max} = u^2/2g$, the maximum height of a vertical throw ✓. The optimum direction of launch bisects the angle between the slope and the vertical.

**Special case.** A ball launched perpendicular to the incline ($\beta = 90^\circ$) returns to the incline after $T = 2u/(g\cos\alpha)$ and, by the formula above, lands at $R = -\dfrac{2u^2\sin\alpha}{g\cos^2\alpha}$: the negative sign means *down* the slope, as it must.

---

## 4. Envelope of Trajectories: the Safety Parabola

Which points can be hit by a projectile fired with speed $v_0$ in all directions in a vertical plane? Write the trajectory equation in the form
$$\frac{gx^2}{2v_0^2}\tan^2\theta - x\tan\theta + \left(y + \frac{gx^2}{2v_0^2}\right) = 0.$$
For a given point $(x, y)$ this quadratic in $\tan\theta$ has real roots (a launch angle exists) only if its discriminant is non-negative:
$$x^2 - 4\cdot\frac{gx^2}{2v_0^2}\left(y + \frac{gx^2}{2v_0^2}\right)\ge0\quad\Longleftrightarrow\quad y\le\frac{v_0^2}{2g} - \frac{gx^2}{2v_0^2}.$$
The boundary,
$$y = \frac{v_0^2}{2g} - \frac{gx^2}{2v_0^2},$$
is the **envelope** or **safety parabola**: all trajectories of speed $v_0$ lie inside it and each touches it once. Targets inside can be hit by two angles; targets on the boundary by one; targets outside cannot be reached at this speed.

![Safety parabola](assets/ch004-envelope.svg)

The envelope meets the ground at $x = \pm v_0^2/g$ (the maximum range) and has height $v_0^2/2g$ (the highest a vertical shot goes).

**Minimum speed to hit a target at $(x, y)$.** Put the target on the boundary: $v_0^4 - 2gyv_0^2 - g^2x^2 = 0$, so $v_{\min}^2 = g\left(y + \sqrt{x^2 + y^2}\right)$. Notice $\sqrt{x^2 + y^2}$ is the distance $d$ to the target: $v_{\min}^2 = g(y + d)$.

## 5. Relative Velocity in Two Dimensions

Velocities add as vectors. If $\vec v_{P/Q}$ is the velocity of $P$ as measured by an observer attached to $Q$,
$$\vec v_{P/Q} = \vec v_{P/G} - \vec v_{Q/G}\qquad\text{or}\qquad\vec v_{P/G} = \vec v_{P/Q} + \vec v_{Q/G}.$$
(All velocities in the second form are "relative to the thing named second"; $G$ is the ground.) These formulas are valid for speeds much less than the speed of light; at high speeds they are replaced by the relativistic velocity addition of [Chapter 35](../grade-12/035-relativity.md).

**Relative acceleration.** If the observer moves with constant velocity (an inertial frame), $\vec a_{P/Q} = \vec a_P$: the acceleration is the same in all such frames. This is Galilean invariance, the basis of Newton's laws ([Chapter 5](005-newton-laws.md)).

### 5.1 River–boat problems
Let $\vec u$ be the velocity of the water relative to the ground and $\vec v$ (or $\vec v_{bw}$) the velocity of the boat relative to water. The boat's ground velocity is $\vec V = \vec v + \vec u$. Take $x$ along the current and $y$ across, with river width $d$. A boat whose speed in still water is $v$ is steered at angle $\phi$ from the perpendicular to the bank, tilted upstream:
$$V_y = v\cos\phi,\qquad V_x = u - v\sin\phi\ (\text{downstream positive}).$$
Crossing time $t = d/(v\cos\phi)$, and the downstream **drift** is $x = V_xt$.

- **Minimum time:** steer perpendicular to the bank ($\phi = 0$): $t_{\min} = d/v$. The drift is $ud/v$. The current does not affect the crossing time!
- **Shortest path (landing directly opposite),** possible only if $v > u$: $V_x = 0\Rightarrow\sin\phi = u/v$, $V = \sqrt{v^2 - u^2}$, $t = d/\sqrt{v^2 - u^2}$.
- **Minimum drift when $v < u$:** you cannot land opposite. Minimising $x = d(u - v\sin\phi)/(v\cos\phi)$ gives $\sin\phi = v/u$ (the boat's velocity relative to the water is perpendicular to the ground velocity) and
$$x_{\min} = \frac{d\sqrt{u^2 - v^2}}{v}.$$

![River crossing](assets/ch004-river.svg)

**Why the crossing time does not depend on the current:** the component of the velocity across the river is unaffected by the flow along it. Independence of components again.

### 5.2 Rain and the walking person
Rain falls vertically with speed $v_r$ relative to the ground. A person walks with velocity $\vec v_m$. The rain's velocity relative to the person is
$$\vec v_{rm} = \vec v_r - \vec v_m,$$
of magnitude $\sqrt{v_r^2 + v_m^2}$, tilted *toward the person's direction of motion* by $\varphi$ from the vertical: $\tan\varphi = v_m/v_r$. The umbrella must be held tilted by this angle forward, which is why you get wetter on the front when running.

![Rain as seen by a walking person](assets/ch004-rain.svg)

*Wind complicates it:* if the rain has a horizontal velocity $\vec w$ as well, use $\vec v_r = \vec w + \vec v_{\text{fall}}$ and subtract $\vec v_m$.

### 5.3 Aircraft in a wind
An airplane's ground velocity is the vector sum of its velocity relative to the air (airspeed and heading) and the wind velocity: $\vec v_{g} = \vec v_{a} + \vec w$. To fly along a prescribed track the pilot "crabs" into the wind: point the nose so that the cross-track component of $\vec v_a$ cancels the cross-track wind. The mathematics is the same as for the river crossing.

### 5.4 Closest approach
Two bodies with constant velocities: let $\vec r_0$ be the relative position (of B with respect to A) at $t = 0$ and $\vec w = \vec v_B - \vec v_A$ the relative velocity. Then $\vec r(t) = \vec r_0 + \vec wt$, and
$$\lvert\vec r\rvert^2 = r_0^2 + 2(\vec r_0\cdot\vec w)t + w^2t^2.$$
The minimum occurs at $t^* = -\dfrac{\vec r_0\cdot\vec w}{w^2}$ (if positive), where
$$d_{\min} = \frac{\lvert\vec r_0\times\vec w\rvert}{w}$$
(the perpendicular distance from the origin of the relative frame to the line of relative motion). A collision course has $d_{\min} = 0$: $\vec r_0\parallel\vec w$ with opposite sense. Seafarers use this rule: if the bearing to another ship stays constant while the distance decreases, you are on a collision course.

### 5.5 Relative motion of projectiles
Two projectiles launched at the same time under gravity alone have *relative acceleration zero*: $\vec a_{1/2} = \vec g - \vec g = 0$. In the frame of one, the other moves at a constant velocity in a straight line (relative velocity $\vec v_{01} - \vec v_{02}$), and the separation is $\lvert\vec v_{01} - \vec v_{02}\rvert t$. This reduces many hard problems to a straight-line motion; see Level C.

## 6. Uniform Circular Motion — a Preview

If a particle moves on a circle of radius $r$ at constant speed $v$, its velocity changes direction but not magnitude, so it accelerates toward the centre with $a_c = v^2/r$ ([Chapter 7](007-circular-motion.md)). The derivation by vectors is in Level C of [Chapter 2](002-vectors.md); the general idea appears below.

## 7. Tangential and Normal Acceleration

Write the velocity as $\vec v = v\hat t$ where $\hat t$ is the unit tangent. Differentiating,
$$\vec a = \frac{dv}{dt}\hat t + v\frac{d\hat t}{dt}.$$
The first term changes the speed (**tangential acceleration** $a_t = dv/dt$); the second changes the direction, and has magnitude $v\,d\psi/dt = v^2/\rho$ directed toward the centre of curvature (**normal acceleration** $a_n = v^2/\rho$), where $\rho$ is the **radius of curvature** and $\psi$ the angle of the tangent. Thus
$$a_t = \vec a\cdot\hat v,\qquad a_n = \sqrt{a^2 - a_t^2},\qquad\rho = \frac{v^2}{a_n}.$$
For a projectile, $a_t = -g\sin\psi$ ($\psi$ = angle of $\vec v$ above the horizontal) and $a_n = g\cos\psi$: the projectile slows going up (where $\psi > 0$), and speeds up coming down, and the curvature is the tightest at the apex.

---

## Worked Examples

### Example 1 — A projectile on level ground
**Given:**
- $v_0 = 25$ m/s at $\theta = 37^\circ$
- $g = 9.8$ m/s²

**Find:**
- time of flight $T$
- range $R$
- maximum height $H$

**Solution:**

**Step 1 — Resolve the initial velocity.**

$$v_{0x} = v_0\cos\theta = 25\cos37^\circ = 19.97\ \text{m/s}$$

$$v_{0y} = v_0\sin\theta = 25\sin37^\circ = 15.05\ \text{m/s}$$

**Step 2 — Time of flight (up and down take equal times).**

$$T = \frac{2v_{0y}}{g} = \frac{30.1}{9.8} = 3.07\ \text{s}$$

**Step 3 — Range (constant horizontal velocity).**

$$R = v_{0x}T = 19.97(3.07) = 61.3\ \text{m}$$

**Step 4 — Maximum height (where $v_y = 0$).**

$$H = \frac{v_{0y}^2}{2g} = \frac{226.4}{19.6} = 11.5\ \text{m}$$

**Check:** the level-ground range formula gives the same value.

$$R = \frac{v_0^2\sin2\theta}{g} = \frac{625\sin74^\circ}{9.8} = \frac{625(0.9613)}{9.8} = 61.3\ \text{m}\ ✓$$

**Answer:** $T = 3.07$ s, $R = 61.3$ m, $H = 11.5$ m.

### Example 2 — Horizontal launch from a cliff
**Given:**
- A stone is thrown horizontally at $v_0 = 15$ m/s
- Cliff height $h = 80$ m

**Find:**
- time to land
- horizontal distance
- impact velocity

**Solution:**

**Step 1 — Fall time (only vertical motion matters; initial $v_y = 0$).**

$$T = \sqrt{\frac{2h}{g}} = \sqrt{\frac{2(80)}{9.8}} = 4.04\ \text{s}$$

**Step 2 — Horizontal distance (constant $v_x$).**

$$x = v_0T = 15(4.04) = 60.6\ \text{m}$$

**Step 3 — Impact velocity components.**

$$v_y = -gT = -9.8(4.04) = -39.6\ \text{m/s}$$

$$v = \sqrt{15^2 + 39.6^2} = 42.3\ \text{m/s}$$

**Step 4 — Impact angle.**

$$\theta = \tan^{-1}\frac{39.6}{15} = 69.3^\circ\ \text{below the horizontal}$$

**Check by energy:**

$$v = \sqrt{v_0^2 + 2gh} = \sqrt{225 + 1568} = 42.3\ \text{m/s}\ ✓$$

**Answer:** $T = 4.04$ s, $x = 60.6$ m, $v = 42.3$ m/s at $69.3^\circ$ below the horizontal.

### Example 3 — Complementary angles
**Given:**
- $v_0 = 20$ m/s

**Find:**
- range at $30^\circ$ and at $60^\circ$
- maximum range

**Solution:**

**Step 1 — Range at $30^\circ$.**

$$R(30^\circ) = \frac{v_0^2\sin60^\circ}{g} = \frac{400(0.866)}{9.8} = 35.3\ \text{m}$$

**Step 2 — Range at $60^\circ$ (complementary angle, same range).**

$$R(60^\circ) = \frac{v_0^2\sin120^\circ}{g} = \frac{400(0.866)}{9.8} = 35.3\ \text{m}$$

**Step 3 — Maximum range (at $45^\circ$, where $\sin2\theta = 1$).**

$$R_{\max} = \frac{v_0^2}{g} = \frac{400}{9.8} = 40.8\ \text{m}$$

**Check:** the heights differ even though the ranges are equal.

$$H(30^\circ) = \frac{400(0.25)}{19.6} = 5.1\ \text{m}$$

$$H(60^\circ) = \frac{400(0.75)}{19.6} = 15.3\ \text{m}$$

The steeper one is three times higher ✓.

**Answer:** $R(30^\circ) = R(60^\circ) = 35.3$ m, $R_{\max} = 40.8$ m at $45^\circ$.

### Example 4 — Hitting a target
**Given:**
- A ball is kicked at $v_0 = 25$ m/s
- Goal at $R = 40$ m on level ground

**Find:** the possible launch angles.

**Solution:**

**Step 1 — Solve the range formula for $\sin2\theta$.**

$$\sin2\theta = \frac{gR}{v_0^2} = \frac{9.8(40)}{625} = 0.627$$

**Step 2 — Two angles satisfy this (supplementary values of $2\theta$).**

$$2\theta = 38.8^\circ\quad\text{or}\quad2\theta = 141.2^\circ$$

$$\theta = 19.4^\circ\quad\text{or}\quad\theta = 70.6^\circ$$

**Check:** the angles sum to $90^\circ$ ✓. The maximum range is

$$R_{\max} = \frac{625}{9.8} = 63.8\ \text{m} > 40\ \text{m}$$

so the target is reachable ✓.

**Answer:** $\theta = 19.4^\circ$ (flat kick) or $70.6^\circ$ (lob).

### Example 5 — Using the trajectory equation
**Given:**
- $v_0 = 20$ m/s at $\theta = 45^\circ$
- Horizontal distance $x = 30$ m

**Find:** the height $y$ at $x = 30$ m.

**Solution:**

**Step 1 — Use the trajectory equation (time eliminated).**

$$y = x\tan\theta - \frac{gx^2}{2v_0^2\cos^2\theta}$$

**Step 2 — Substitute.**

$$y = 30(1) - \frac{9.8(900)}{2(400)(0.5)} = 30 - 22.05 = 7.95\ \text{m}$$

**Check:** the range is $40.8$ m, so at $30$ m the ball is on its way down ✓. The height is also below the apex height:

$$H = \frac{v_0^2\sin^2\theta}{2g} = 10.2\ \text{m}\ ✓$$

**Answer:** $y = 7.95$ m.

### Example 6 — Launch from an elevated point
**Given:**
- Ball thrown from a balcony $h = 10$ m high
- $v_0 = 20$ m/s at $30^\circ$ above horizontal

**Find:**
- time to hit the ground
- horizontal distance
- speed at impact

**Solution:**

**Step 1 — Set the height to zero at landing.**

$$y = 10 + 10t - 4.9t^2 = 0$$

$$4.9t^2 - 10t - 10 = 0$$

**Step 2 — Take the positive root.**

$$t = \frac{10 + \sqrt{100 + 196}}{9.8} = 2.78\ \text{s}$$

**Step 3 — Horizontal distance.**

$$x = v_0\cos30^\circ\,t = 17.3(2.78) = 48.1\ \text{m}$$

**Step 4 — Impact velocity.**

$$v_x = 17.3\ \text{m/s}$$

$$v_y = 10 - 9.8(2.78) = -17.2\ \text{m/s}$$

$$v = \sqrt{17.3^2 + 17.2^2} = 24.4\ \text{m/s}$$

**Check by energy:**

$$\sqrt{v_0^2 + 2gh} = \sqrt{400 + 196} = 24.4\ \text{m/s}\ ✓$$

**Answer:** $t = 2.78$ s, $x = 48.1$ m, $v = 24.4$ m/s.

### Example 7 — River crossing
**Given:**
- River width $d = 200$ m
- Current $u = 3.0$ m/s
- Boat speed in still water $v = 5.0$ m/s

**Find:**
- (a) minimum crossing time and the drift
- (b) heading and time to land directly opposite

**Solution:**

**Part (a) — Minimum time: head straight across ($\phi = 0$).**

$$t = \frac{d}{v} = \frac{200}{5.0} = 40\ \text{s}$$

$$\text{drift} = ut = 3.0(40) = 120\ \text{m}$$

**Part (b) — Land directly opposite: cancel the current.**

$$\sin\phi = \frac{u}{v} = \frac{3}{5}\ \Rightarrow\ \phi = 36.9^\circ\ \text{upstream}$$

**Part (b) — ground speed across the river and crossing time.**

$$V = \sqrt{v^2 - u^2} = \sqrt{25 - 9} = 4.0\ \text{m/s}$$

$$t = \frac{d}{V} = \frac{200}{4.0} = 50\ \text{s}$$

**Check:** direct crossing takes longer (50 s vs 40 s) ✓.

**Answer:** (a) $t = 40$ s, drift $= 120$ m. (b) $\phi = 36.9^\circ$ upstream of the perpendicular, $t = 50$ s.

### Example 8 — The rain and the walker
**Given:**
- Rain falls vertically at $v_r = 4.0$ m/s
- Person walks at $v_m = 3.0$ m/s

**Find:** apparent speed and direction of the rain.

**Solution:**

**Step 1 — Rain velocity relative to the person is $\vec v_r - \vec v_m$.**

$$v_{rm} = \sqrt{v_r^2 + v_m^2} = \sqrt{4^2 + 3^2} = 5.0\ \text{m/s}$$

**Step 2 — Direction from the vertical.**

$$\varphi = \tan^{-1}\frac{v_m}{v_r} = \tan^{-1}\frac{3}{4} = 36.9^\circ$$

The rain seems to come toward the walker, tilted forward.

**Check:** the 3-4-5 triangle ✓.

**Answer:** $5.0$ m/s, $36.9^\circ$ from the vertical, tilted forward.

### Example 9 — Aircraft in crosswind
**Given:**
- Airspeed $200$ km/h, required track due north
- Wind toward the east at $50$ km/h

**Find:** the heading and ground speed.

**Solution:**

**Step 1 — Cancel the eastward wind with a westward component of airspeed.**

$$200\sin\phi = 50\ \Rightarrow\ \phi = 14.5^\circ\ \text{west of north}$$

**Step 2 — Ground speed is the remaining northward component.**

$$v_g = 200\cos\phi = \sqrt{200^2 - 50^2} = 193.6\ \text{km/h}$$

**Check:** the ground speed is less than the airspeed ✓.

**Answer:** heading $14.5^\circ$ west of north, ground speed $193.6$ km/h.

### Example 10 — Range up an incline
**Given:**
- $u = 20$ m/s at $\theta = 60^\circ$ above the horizontal
- Incline angle $\alpha = 30^\circ$

**Find:** the range along the incline, compared with the maximum.

**Solution:**

**Step 1 — Range along the incline.**

$$R = \frac{2u^2\sin(\theta - \alpha)\cos\theta}{g\cos^2\alpha}$$

$$R = \frac{2(400)\sin30^\circ\cos60^\circ}{9.8\cos^230^\circ} = \frac{200}{7.35} = 27.2\ \text{m}$$

**Step 2 — Compare with the optimum.** The optimal angle is $45^\circ + \alpha/2 = 60^\circ$, so this *is* the maximum.

$$R_{\max} = \frac{u^2}{g(1 + \sin30^\circ)} = \frac{400}{14.7} = 27.2\ \text{m}\ ✓$$

**Sanity check:** on level ground the maximum range is 40.8 m; going uphill reduces it ✓.

**Answer:** $R = 27.2$ m, equal to the maximum range up this incline.

### Example 11 — Calculus: tangential and normal acceleration
**Given:**
- $\vec r(t) = [6t\,\hat\imath + (8t - 4.9t^2)\hat\jmath]$ m
- $t = 0.50$ s

**Find:**
- speed
- $a_t$ and $a_n$
- radius of curvature $\rho$

**Solution:**

**Step 1 — Differentiate for velocity and acceleration.**

$$\vec v = [6\hat\imath + (8 - 9.8t)\hat\jmath]\ \text{m/s}$$

$$\vec a = -9.8\hat\jmath\ \text{m/s}^2$$

**Step 2 — Evaluate the velocity at $t = 0.50$ s.**

$$\vec v = (6.0, 3.1)\ \text{m/s}$$

$$v = 6.75\ \text{m/s}$$

**Step 3 — Tangential acceleration (component of $\vec a$ along $\hat v$).**

$$a_t = \vec a\cdot\hat v = \frac{(-9.8)(3.1)}{6.75} = -4.50\ \text{m/s}^2$$

**Step 4 — Normal acceleration.**

$$a_n = \sqrt{a^2 - a_t^2} = \sqrt{9.8^2 - 4.50^2} = 8.71\ \text{m/s}^2$$

**Step 5 — Radius of curvature.**

$$\rho = \frac{v^2}{a_n} = \frac{45.6}{8.71} = 5.24\ \text{m}$$

**Check:** the speed is decreasing (rising projectile), so $a_t < 0$ ✓. At the apex ($t = 0.816$ s), $a_t = 0$ and

$$\rho = \frac{36}{9.8} = 3.67\ \text{m}$$

which is the minimum (tightest curvature) ✓.

**Answer:** $v = 6.75$ m/s, $a_t = -4.50$ m/s², $a_n = 8.71$ m/s², $\rho = 5.24$ m.

### Example 12 — The monkey and hunter
**Given:**
- Dart fired from the origin directly at a monkey at $(d, h)$ with speed $v_0$
- The monkey drops at the instant of firing

**Find:** show that the dart hits the monkey.

**Solution:**

**Step 1 — Aim directly at the monkey.**

$$\tan\theta = \frac{h}{d}$$

**Step 2 — Write both motions.**

$$\text{Dart:}\quad x = v_0\cos\theta\,t,\qquad y = v_0\sin\theta\,t - \tfrac12gt^2$$

$$\text{Monkey:}\quad x = d,\qquad y = h - \tfrac12gt^2$$

**Step 3 — Time when the dart reaches $x = d$.**

$$t^* = \frac{d}{v_0\cos\theta}$$

**Step 4 — Dart's height at that time.**

$$y = v_0\sin\theta\,t^* - \tfrac12gt^{*2} = d\tan\theta - \tfrac12gt^{*2} = h - \tfrac12gt^{*2}$$

This equals the monkey's $y$ ✓.

**Check:** the vertical separation is zero at all times *while both are in the air* ✓. The hit happens if the monkey has not reached the ground:

$$\tfrac12gt^{*2}\le h$$

**Answer:** the dart and monkey are at the same point at $t^*$, so the dart hits.

### Example 13 — Closest approach
**Given:**
- Ship A at the origin moves east at $4.0$ m/s
- Ship B, 120 m east and 160 m south of A, moves north at $3.0$ m/s

**Find:**
- the closest approach distance
- when it occurs

**Solution:**

**Step 1 — Relative position and velocity of B with respect to A.**

$$\vec r_0 = (120, -160)\ \text{m}$$

$$\vec w = \vec v_B - \vec v_A = (-4, 3)\ \text{m/s},\qquad w = 5.0\ \text{m/s}$$

**Step 2 — Time of closest approach.**

$$t^* = -\frac{\vec r_0\cdot\vec w}{w^2} = -\frac{-480 - 480}{25} = 38.4\ \text{s}$$

**Step 3 — Minimum distance.**

$$d_{\min} = \frac{\lvert r_{0x}w_y - r_{0y}w_x\rvert}{w} = \frac{\lvert360 - 640\rvert}{5.0} = 56\ \text{m}$$

**Check:** direct evaluation of the separation at $t^*$.

$$\vec r(38.4) = (120 - 153.6,\ -160 + 115.2) = (-33.6, -44.8)\ \text{m}$$

Its magnitude is $56$ m ✓.

**Answer:** $d_{\min} = 56$ m at $t = 38.4$ s.

---

## Common Mistakes
- **Using $R = v_0^2\sin2\theta/g$ when launch and landing heights differ.** The formula applies only to level ground.
- **Putting $v_y = 0$ at the end of the flight** (it is zero only at the top).
- **Using the full $v_0$ in horizontal-range calculations** instead of $v_0\cos\theta$.
- **Mixing the angle measured from the horizontal with the angle from the vertical** (then sine and cosine swap).
- **Believing a heavier object follows a different trajectory** (without drag, mass does not matter).
- **Using $a = g$ in the horizontal direction** or applying the horizontal velocity to the vertical motion. The two components are independent.
- **Forgetting the downward direction:** after launching upward, $v_y$ at impact is negative; signs matter for the impact speed angle.
- **Relative velocity subtracted in the wrong order:** $\vec v_{P/Q} = \vec v_P - \vec v_Q$, not the reverse.
- **Thinking the current changes the crossing time** for a boat heading perpendicular to the banks.
- **Putting $g\cos\alpha$ along the slope on an incline** (it is $g\sin\alpha$; $g\cos\alpha$ is perpendicular).
- **Taking the tangent of the angle upside down** when finding the direction of the resultant.

---

## Practice Sets

### Level A — Basic
1. A ball is thrown horizontally at 20 m/s from a 45 m high cliff. Find the time to hit the ground and the horizontal distance.
2. A velocity has components $(3.0, 4.0)$ m/s. Find the speed and its direction from the $x$ axis.
3. A projectile is launched at 30 m/s at $30^\circ$ above horizontal. Find time of flight, range and maximum height.
4. A ball is thrown horizontally at 10 m/s. After 2.0 s find its speed and the angle of its velocity below the horizontal.
5. A boat with speed 4.0 m/s in still water heads perpendicular to the banks of a 100 m wide river flowing at 3.0 m/s. Find the crossing time, the drift and the resultant speed.
6. A projectile at $25^\circ$ has the same range as one at what other angle (same speed)?
7. What is the velocity and acceleration of a projectile at the top of its trajectory?
8. Find the maximum range of a projectile launched at 20 m/s.
9. A particle has $\vec r = (2t\,\hat\imath + 3t^2\hat\jmath)$ m. Find $\vec v$ and $\vec a$ at $t = 2.0$ s.
10. A plane flies east at 100 m/s relative to the air while a wind blows north at 20 m/s. Find its ground speed and direction.
11. Rain falls vertically at 5.0 m/s. A person walks at 5.0 m/s. At what angle to the vertical must the umbrella be tilted?
12. Two balls leave the same height; one is dropped, the other is thrown horizontally. Which lands first? Explain.

### Level B — Standard
1. A projectile is launched at 40 m/s, $30^\circ$ above the horizontal. Find the time of flight, range and maximum height.
2. A ball is kicked at 20 m/s at $40^\circ$ toward a 4.0 m high wall 18 m away. Does it clear the wall? By how much?
3. At what angles must a ball be launched at 25 m/s to land 40 m away at the same level?
4. A ball is thrown at 20 m/s at $30^\circ$ above horizontal from the edge of a 50 m cliff. Find the time of flight, the horizontal distance and the impact speed.
5. A river 120 m wide flows at 2.0 m/s. A boat has speed 5.0 m/s relative to the water. Find (a) the minimum crossing time and the drift, (b) the heading, ground speed and time to land directly opposite.
6. A river 90 m wide flows at 5.0 m/s; a swimmer has speed 3.0 m/s relative to the water. Find the minimum possible drift, the heading that gives it and the crossing time.
7. An aircraft with airspeed 250 km/h must travel due east to a city 600 km away. The wind blows from the south at 40 km/h (toward the north). Find the heading, ground speed and trip time.
8. A ball is launched at 30 m/s at $75^\circ$ above the horizontal up a $30^\circ$ incline. Find the range along the incline and the flight time.
9. A ball is thrown horizontally at 10 m/s from the top of a $30^\circ$ downward slope. How far down the slope does it land?
10. A projectile is launched at 20 m/s at $60^\circ$. At what time is its velocity perpendicular to the initial velocity? (Check that the projectile is still airborne.)
11. At $t = 0$ ship A is at the origin moving east at 4.0 m/s; ship B is at $(120, -160)$ m moving north at 3.0 m/s. Find the minimum separation and the time at which it occurs.
12. Find the radius of curvature of the path at the highest point of a projectile launched at 20 m/s at $60^\circ$.

### Level C — Challenge
1. A projectile is launched from a point at height $h$ above level ground with speed $v$ at angle $\theta$ above the horizontal. Show that the angle of maximum range is given by $\tan\theta = v/\sqrt{v^2 + 2gh}$ and that $R_{\max} = (v/g)\sqrt{v^2 + 2gh}$. Evaluate for $v = 10$ m/s, $h = 5.0$ m.
2. A gun fires shells at speed $v_0 = 20$ m/s in any direction in a vertical plane. (a) Derive the safety parabola. (b) Can a target at $(30\ \text{m}, 10\ \text{m})$ be hit? (c) Find the angles needed for a target at $(30\ \text{m}, 8.0\ \text{m})$.
3. Two stones are thrown simultaneously from the same point with equal speeds $v_0$ in opposite horizontal directions. At what time are their velocity vectors perpendicular? What is the separation at that moment?
4. A ball is launched at speed $u$ at angle $\theta$ to the horizontal up a slope of angle $\alpha$. Derive $R = 2u^2\sin(\theta - \alpha)\cos\theta/(g\cos^2\alpha)$, the angle of maximum range and $R_{\max}$. Evaluate $R_{\max}$ for $u = 20$ m/s up and down a $30^\circ$ slope.
5. Find the minimum launch speed needed to hit a target 40 m away horizontally and 30 m above the launch point; at what angle is this launch made?
6. A boat crosses a river of width $d$ heading always perpendicular to the banks at speed $v$ relative to the water. The current is $u(y) = 4u_0y(d - y)/d^2$ (zero at the banks, $u_0$ at the middle). Find the total downstream drift. Evaluate for $u_0 = 3.0$ m/s, $d = 120$ m, $v = 4.0$ m/s.
7. Show that for a projectile $a_t = -g\sin\psi$, $a_n = g\cos\psi$, where $\psi$ is the angle of velocity above the horizontal, and that the radius of curvature is $\rho = v^3/(g\,v_x)$. Evaluate $\rho$ at the apex for $v_0 = 20$ m/s, $\theta = 60^\circ$, and just after launch.
8. A balloon rises vertically at a constant 2.0 m/s and is blown horizontally by the wind at a constant 3.0 m/s. A stone is thrown from the balloon (relative to the balloon) at 10 m/s at $60^\circ$ above horizontal, in the direction of the wind, from a height of 100 m. Find the time of flight and the horizontal distance of landing from the point directly beneath the launch.

---

## Chapter Summary
- $\vec v = d\vec r/dt$ is tangent to the path; $\vec a = d\vec v/dt$ can change the speed and the direction. Cartesian components are independent.
- Projectile motion: $a_x = 0$, $a_y = -g$. Trajectory $y = x\tan\theta - gx^2/(2v_0^2\cos^2\theta)$ is a parabola.
- $T = 2v_0\sin\theta/g$, $H = v_0^2\sin^2\theta/2g$, $R = v_0^2\sin2\theta/g$ (level ground); $R_{\max} = v_0^2/g$ at $45^\circ$; complementary angles give the same range.
- Envelope of all trajectories: $y = v_0^2/2g - gx^2/2v_0^2$; minimum speed to reach $(x, y)$: $v^2 = g(y + \sqrt{x^2 + y^2})$.
- On an incline use tilted axes: $R = 2u^2\sin(\theta - \alpha)\cos\theta/(g\cos^2\alpha)$, $R_{\max} = u^2/[g(1 + \sin\alpha)]$ up the slope.
- Relative velocity: $\vec v_{P/Q} = \vec v_P - \vec v_Q$. River crossing: minimum time heading perpendicular ($d/v$); shortest path $\sin\phi = u/v$.
- Rain–man: $\tan\varphi = v_m/v_r$. Closest approach: $d_{\min} = \lvert\vec r_0\times\vec w\rvert/w$.
- Acceleration components: $a_t = dv/dt$, $a_n = v^2/\rho$.

## Formula Sheet
| Item | Equation |
|---|---|
| Velocity / acceleration | $\vec v = d\vec r/dt$, $\vec a = d\vec v/dt$ |
| Constant $\vec a$ | $\vec r = \vec r_0 + \vec v_0t + \tfrac12\vec at^2$ |
| Projectile components | $x = v_0\cos\theta\,t$; $y = v_0\sin\theta\,t - \tfrac12gt^2$ |
| Trajectory | $y = x\tan\theta - \dfrac{gx^2}{2v_0^2\cos^2\theta}$ |
| Time of flight | $T = 2v_0\sin\theta/g$ |
| Max height | $H = v_0^2\sin^2\theta/2g$ |
| Range | $R = v_0^2\sin2\theta/g$ |
| Horizontal launch | $T = \sqrt{2h/g}$ |
| Optimum from height | $\tan\theta = v/\sqrt{v^2 + 2gh}$ |
| Incline range | $R = 2u^2\sin(\theta - \alpha)\cos\theta/(g\cos^2\alpha)$ |
| Envelope | $y = v_0^2/2g - gx^2/2v_0^2$ |
| Relative velocity | $\vec v_{P/Q} = \vec v_P - \vec v_Q$ |
| River (min time) | $t = d/v$, drift $= ud/v$ |
| River (shortest path) | $\sin\phi = u/v$, $t = d/\sqrt{v^2 - u^2}$ |
| Rain | $\tan\varphi = v_m/v_r$ |
| Closest approach | $t^* = -\vec r_0\cdot\vec w/w^2$, $d_{\min} = \lvert\vec r_0\times\vec w\rvert/w$ |
| Normal acceleration | $a_n = v^2/\rho$ |

## Answer Key

### Level A
- **A1.** $t = \sqrt{2(45)/9.8} = 3.03$ s, $x = 60.6$ m
- **A2.** $5.0$ m/s at $53.1^\circ$ above $+x$
- **A3.** $T = 3.06$ s, $R = 79.5$ m, $H = 11.5$ m
- **A4.** $v_y = 19.6$ m/s, $v = 22.0$ m/s, $63^\circ$ below horizontal
- **A5.** $25$ s, $75$ m, $5.0$ m/s
- **A6.** $65^\circ$
- **A7.** $v = v_0\cos\theta$ horizontal, $a = 9.8$ m/s² downward
- **A8.** $v_0^2/g = 40.8$ m
- **A9.** $\vec v = (2, 12)$ m/s, $\vec a = (0, 6)$ m/s²
- **A10.** $\sqrt{100^2 + 20^2} = 102$ m/s, $11.3^\circ$ north of east
- **A11.** $45^\circ$ from the vertical, forward
- **A12.** They land together (vertical motions are identical)

### Level B
- **B1.** $T = 4.08$ s, $R = 141$ m, $H = 20.4$ m
- **B2.** At $x = 18$ m, $y = 15.10 - 6.76 = 8.3$ m, so it clears by 4.3 m
- **B3.** $19.4^\circ$ and $70.6^\circ$
- **B4.** $4.9t^2 - 10t - 50 = 0\Rightarrow t = 4.37$ s
  - $x = 75.7$ m
  - $v = \sqrt{400 + 980} = 37.1$ m/s
- **B5.**
  - (a) $t = 24$ s, drift $48$ m
  - (b) $\sin\phi = 0.40$, $\phi = 23.6^\circ$ upstream of perpendicular
  - ground speed $\sqrt{21} = 4.58$ m/s, $t = 26.2$ s
- **B6.** $x_{\min} = d\sqrt{u^2 - v^2}/v = 90(4)/3 = 120$ m
  - $\sin\phi = v/u = 0.60$ ($36.9^\circ$ upstream of perpendicular)
  - $t = d/(v\cos\phi) = 90/(3.0\times0.80) = 37.5$ s
- **B7.** $\sin\phi = 40/250\Rightarrow\phi = 9.2^\circ$ south of east (into the wind)
  - ground speed $= \sqrt{250^2 - 40^2} = 246.8$ km/h
  - $t = 2.43$ h
- **B8.** $\beta = 45^\circ$
  - $R = 2(900)\sin45^\circ\cos75^\circ/(9.8\cos^230^\circ) = 44.8$ m
  - $T = 2(30)\sin45^\circ/(9.8\cos30^\circ) = 5.0$ s
- **B9.** $\theta = 0$, $\alpha = -30^\circ$: $R = 2(100)\sin30^\circ/(9.8\cos^230^\circ) = 13.6$ m
  - Check: $t = 2(10)\tan30^\circ/9.8 = 1.18$ s, $x = 11.8$ m, $R = x/\cos30^\circ = 13.6$ m
- **B10.** $\vec v\cdot\vec v_0 = v_0^2 - gtv_0\sin\theta = 0\Rightarrow t = v_0/(g\sin\theta) = 2.36$ s
  - $T = 3.53$ s, so yes, it is still airborne
- **B11.** $56$ m at $t = 38.4$ s
- **B12.** $\rho = v_0^2\cos^2\theta/g = 400(0.25)/9.8 = 10.2$ m

### Level C
- **C1.** $\theta_{\text{opt}}$: $\tan\theta = v/\sqrt{v^2 + 2gh}$, $R_{\max} = (v/g)\sqrt{v^2 + 2gh}$; numbers: $R_{\max} = 14.4$ m at $\theta = 35.4^\circ$
  - Range: $R = v\cos\theta\,t$ with $t = [v\sin\theta + \sqrt{v^2\sin^2\theta + 2gh}]/g$; maximise by differentiating, or use the envelope
  - Envelope with target at $y = -h$: $-h = v^2/2g - gx^2/2v^2\Rightarrow x = (v/g)\sqrt{v^2 + 2gh}$
  - The envelope touches the trajectory where the quadratic has a double root, $\tan\theta = v^2/(gx) = v/\sqrt{v^2 + 2gh}$
  - Numbers: $R_{\max} = (10/9.8)\sqrt{100 + 98} = 14.4$ m
- **C2.** (a) safety parabola $y = v_0^2/2g - gx^2/2v_0^2$; (b) no; (c) $45.2^\circ$ or $59.8^\circ$
  - (a) The discriminant of the quadratic in $\tan\theta$ gives $y = v_0^2/2g - gx^2/2v_0^2$
  - (b) At $x = 30$: $y_{\max} = 20.41 - 11.03 = 9.38$ m $< 10$ m, so it cannot be hit
  - (c) $11.025\tan^2\theta - 30\tan\theta + 19.025 = 0\Rightarrow\tan\theta = 1.006$ or $1.715$
  - $\theta = 45.2^\circ$ or $59.8^\circ$
- **C3.** $t = v_0/g$; separation $2v_0^2/g$
  - $\vec v_1 = (v_0, -gt)$, $\vec v_2 = (-v_0, -gt)$
  - $\vec v_1\cdot\vec v_2 = -v_0^2 + g^2t^2 = 0\Rightarrow t = v_0/g$
  - Separation $= 2v_0t = 2v_0^2/g$ (the vertical positions are identical)
- **C4.** $\theta_{\text{opt}} = 45^\circ + \alpha/2$; $R_{\max}$ up $= 27.2$ m, down $= 81.6$ m
  - See Section 3 for the derivation
  - Up: $R_{\max} = u^2/[g(1 + \sin\alpha)] = 27.2$ m
  - Down: $R_{\max} = u^2/[g(1 - \sin\alpha)] = 81.6$ m
- **C5.** $v_{\min} = 28$ m/s at $\theta = 63.4^\circ$
  - $v_{\min}^2 = g(y + \sqrt{x^2 + y^2}) = 9.8(30 + 50) = 784$, so $v_{\min} = 28$ m/s
  - $\tan\theta = v^2/(gx) = 784/(9.8\times40) = 2.0$, so $\theta = 63.4^\circ$
  - Check: this bisects the angle between the target direction ($36.9^\circ$) and the vertical, $(36.9 + 90)/2 = 63.4^\circ$ ✓
- **C6.** drift $= 2u_0d/(3v) = 60$ m
  - $y = vt$ and $dx/dt = u(y)$
  - $x = \int_0^d u(y)\,dy/v = \dfrac{4u_0}{vd^2}\left(\dfrac{d^3}{2} - \dfrac{d^3}{3}\right) = \dfrac{2u_0d}{3v}$
  - $= 2(3.0)(120)/(3\times4.0) = 60$ m
- **C7.** $\rho = v^3/(gv_x)$; apex $10.2$ m, launch $81.6$ m
  - $\vec a = -g\hat\jmath$ and $\hat v = (\cos\psi, \sin\psi)$, so $a_t = -g\sin\psi$
  - $a_n = \sqrt{g^2 - a_t^2} = g\cos\psi$, so $\rho = v^2/(g\cos\psi) = v^3/(gv_x)$ since $v_x = v\cos\psi$
  - Apex: $\rho = v_x^2/g = 10.2$ m
  - Launch: $\rho = v_0^2/(g\cos60^\circ) = 400/4.9 = 81.6$ m
- **C8.** $t = 5.67$ s, horizontal distance $45.4$ m from the point directly beneath the launch
  - Ground-frame initial velocity: horizontal $3.0 + 10\cos60^\circ = 8.0$ m/s, vertical $2.0 + 10\sin60^\circ = 10.66$ m/s
  - $-100 = 10.66t - 4.9t^2\Rightarrow4.9t^2 - 10.66t - 100 = 0$
  - $t = [10.66 + \sqrt{113.7 + 1960}]/9.8 = 5.67$ s
  - Distance $= 8.0\times5.67 = 45.4$ m
