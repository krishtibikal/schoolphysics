# Chapter 3 — Motion in a Straight Line
*Grade 11*

## Learning Goals
By the end of this chapter you will be able to:
- Describe motion with position, displacement, distance, speed, velocity and acceleration, using a sign convention along a chosen axis.
- Distinguish average from instantaneous quantities and define them with derivatives.
- Read and sketch position–time, velocity–time and acceleration–time graphs; interpret slopes and areas.
- Derive and apply the equations of motion for constant acceleration both algebraically and by integration.
- Solve free-fall problems, including symmetry of upward and downward motion, and the distance travelled in the $n$-th second.
- Solve multi-object problems: meeting, overtaking and chasing, using relative motion in one dimension.
- Treat variable acceleration by integrating $a(t)$, or by using $a = v\,dv/dx$ for $a(x)$ and separation of variables for $a(v)$.
- Analyse stopping distance, reaction time and motion with drag (terminal velocity).
- Check solutions using units, limiting cases and graphs.

## Key Terms
**kinematics**, **frame of reference**, **position**, **displacement**, **distance**, **average speed**, **average velocity**, **instantaneous velocity**, **acceleration**, **uniform acceleration**, **free fall**, **acceleration due to gravity** ($g$), **relative velocity**, **terminal velocity**, **reaction time**, **stopping distance**.

---

## 1. Describing Motion: Frames, Position and Displacement

**Kinematics** describes *how* things move without asking *why* (the "why" is dynamics, [Chapter 5](005-newton-laws.md)). To describe motion we need a **frame of reference**: an origin, axes, and a clock. A passenger on a train is at rest relative to the train but moving at 30 m/s relative to the ground. Motion is always motion *relative to something*.

In this chapter the motion is along a straight line. We choose a coordinate axis along the line, say $x$, with a positive direction. The **position** $x(t)$ is a signed number: $x = -3$ m means 3 m on the negative side of the origin.

The **displacement** over a time interval is
$$\Delta x = x_2 - x_1 .$$
It is a vector in one dimension (its sign gives direction) and depends only on the start and end points. The **distance** travelled is the total length of path, always non-negative, and is generally larger than $\lvert\Delta x\rvert$. A runner who completes a 400 m lap has distance 400 m and displacement 0.

The particle model: if the size of the object is much smaller than the distances involved, we treat it as a point. A train 200 m long moving between cities is a particle; the same train entering a tunnel of length 300 m is not.

## 2. Speed, Velocity and Acceleration

### Average speed and average velocity
$$\text{average speed} = \frac{\text{total distance}}{\text{total time}},\qquad v_{\text{avg}} = \frac{\Delta x}{\Delta t} = \frac{x_2 - x_1}{t_2 - t_1}.$$
Average speed is a scalar; average velocity is a signed quantity (vector). Average speed is always at least $\lvert v_{\text{avg}}\rvert$.

**Caution — equal distances vs equal times.** If a car covers the first half of the *distance* at $v_1$ and the second half at $v_2$, the average speed is the harmonic mean
$$v_{\text{avg}} = \frac{2L}{L/v_1 + L/v_2} = \frac{2v_1v_2}{v_1 + v_2},$$
which is smaller than the arithmetic mean $(v_1 + v_2)/2$ that applies to equal *times*. The slower speed is maintained for a longer time and counts more.

### Instantaneous velocity
Shrink the interval to zero:
$$v = \lim_{\Delta t\to0}\frac{\Delta x}{\Delta t} = \frac{dx}{dt}.$$
It is the slope of the tangent to the $x$–$t$ graph. **Speed** is the magnitude of the velocity, $\lvert v\rvert$, which is what a speedometer displays.

![x-t graph and slope](assets/ch003-xt-slope.svg)

### Acceleration
$$a_{\text{avg}} = \frac{\Delta v}{\Delta t},\qquad a = \frac{dv}{dt} = \frac{d^2x}{dt^2}.$$
Acceleration is the rate of change of velocity: the slope of the $v$–$t$ graph and the curvature of the $x$–$t$ graph. Its SI unit is m/s².

**Sign rules.** A positive $a$ does not mean speeding up. What matters is whether $a$ and $v$ have the *same* sign (speeding up) or *opposite* signs (slowing down).

| $v$ | $a$ | Motion |
|---|---|---|
| $+$ | $+$ | speeding up in $+x$ |
| $+$ | $-$ | slowing down (moving $+$) |
| $-$ | $-$ | speeding up in $-x$ |
| $-$ | $+$ | slowing down (moving $-$) |

At an instant of turning around, $v = 0$ but $a$ need not be zero. A ball at the top of its flight has $v = 0$ and $a = -g$.

## 3. Motion Graphs

Three graphs describe the same motion, and each is linked to the next by differentiation (going right) or integration (going left):

$$x(t)\ \xrightarrow{\ d/dt\ }\ v(t)\ \xrightarrow{\ d/dt\ }\ a(t),\qquad a(t)\ \xrightarrow{\ \int dt\ }\ v(t)\ \xrightarrow{\ \int dt\ }\ x(t).$$

- **Slope of $x$–$t$** = velocity. A straight line means constant velocity; a horizontal line means rest; a steeper line means faster.
- **Slope of $v$–$t$** = acceleration. **Curvature** of $x$–$t$ (concave up) means positive $a$.
- **Area under $v$–$t$** = displacement: $\Delta x = \int_{t_1}^{t_2}v\,dt$. Area above the axis is positive, below is negative. To get *distance*, add the absolute values of the areas.
- **Area under $a$–$t$** = change in velocity: $\Delta v = \int a\,dt$.

![Area under a v-t graph](assets/ch003-vt-area.svg)

*Why is the area the displacement?* Divide the time into thin intervals $dt$. During each, the velocity is almost constant, so the displacement is $v\,dt$, the area of a thin strip. Summing the strips is the integral.

For constant acceleration the three graphs have shapes: $a$ constant line, $v$ straight line, $x$ parabola:

![Three graphs for constant acceleration](assets/ch003-three-graphs.svg)

## 4. Equations of Motion for Constant Acceleration

Suppose $a$ is constant. Let $v_0$ and $x_0$ be the velocity and position at $t = 0$.

**Derivation by integration.**
$$\frac{dv}{dt} = a\ \Rightarrow\ v = v_0 + \int_0^t a\,dt' = v_0 + at .\qquad (1)$$
$$\frac{dx}{dt} = v_0 + at\ \Rightarrow\ x = x_0 + \int_0^t(v_0 + at')\,dt' = x_0 + v_0t + \tfrac12at^2.\qquad(2)$$

**Eliminating time.** From (1), $t = (v - v_0)/a$. Substituting into (2) with $\Delta x = x - x_0$:
$$\Delta x = v_0\frac{v - v_0}{a} + \frac{1}{2}a\frac{(v - v_0)^2}{a^2} = \frac{(v - v_0)(2v_0 + v - v_0)}{2a} = \frac{v^2 - v_0^2}{2a},$$
so
$$v^2 = v_0^2 + 2a\,\Delta x.\qquad(3)$$

**Average-velocity form.** Since $v$ is linear in $t$, the average velocity is the mean of the end velocities:
$$\Delta x = \frac{v_0 + v}{2}\,t.\qquad(4)$$
(This is the area of the trapezoid in the $v$–$t$ graph.) Finally, eliminating $v_0$ gives $\Delta x = vt - \tfrac12at^2$. (5)

| Equation | Missing variable |
|---|---|
| $v = v_0 + at$ | $\Delta x$ |
| $\Delta x = v_0t + \tfrac12at^2$ | $v$ |
| $v^2 = v_0^2 + 2a\Delta x$ | $t$ |
| $\Delta x = \tfrac12(v_0 + v)t$ | $a$ |
| $\Delta x = vt - \tfrac12at^2$ | $v_0$ |

**Strategy.** List the five quantities ($\Delta x, v_0, v, a, t$); identify the three known and the one wanted; pick the equation that omits the unneeded one. *These equations hold only for constant $a$* and only for a single phase of the motion; break a trip into phases if $a$ changes.

### Distance in the $n$-th second
The displacement during the $n$-th second (from $t = n-1$ to $t = n$ s) is
$$\Delta x_n = \left[v_0n + \tfrac12an^2\right] - \left[v_0(n-1) + \tfrac12a(n-1)^2\right] = v_0 + \tfrac12a(2n - 1).$$
For a start from rest the distances in successive equal intervals are in the ratio $1:3:5:7\dots$, a result Galileo found with inclined planes.

### Stopping distance
If a vehicle moving at $v_0$ brakes with constant deceleration $a$ (magnitude), then from (3) with $v = 0$:
$$d_{\text{brake}} = \frac{v_0^2}{2a}.$$
Doubling the speed *quadruples* the braking distance. Add the **reaction distance** $v_0t_r$ travelled at constant speed during the driver's reaction time $t_r$ (typically 0.5–1.0 s) to get the total stopping distance
$$d_{\text{stop}} = v_0t_r + \frac{v_0^2}{2a}.$$

## 5. Free Fall

Near Earth's surface, if air resistance is negligible, every object falls with the same downward acceleration $g\approx9.8$ m/s² (more precisely 9.78 m/s² at the equator and 9.83 m/s² at the poles). Galileo realised that heavy and light bodies fall together; the apparent difference in air is caused by drag. In 1971, on the Moon, astronaut David Scott dropped a hammer and a feather together and they hit the ground simultaneously.

Choose the $y$ axis **upward**. Then $a = -g$ at all times (rising, falling, or at the top), and
$$v = v_0 - gt,\qquad y = y_0 + v_0t - \tfrac12gt^2,\qquad v^2 = v_0^2 - 2g(y - y_0).$$

**Ball thrown upward at $v_0$** (from the ground):
- Time to the top: $v = 0\Rightarrow t_{\uparrow} = v_0/g$.
- Maximum height: $H = v_0^2/2g$.
- Time of flight back to launch height: $T = 2v_0/g$.
- Landing velocity: $-v_0$ (same speed, opposite direction), by the symmetry of the parabola.

![Free fall: v–t graph](assets/ch003-freefall-vt.svg)

**Why the motion is symmetric.** On the way up and down the acceleration is the same, and the energy argument ([Chapter 8](008-work-energy.md)) says that speed at a given height depends only on the height. So the time to go up to a height equals the time to come down from it.

**Falling from rest through height $h$:** $t = \sqrt{2h/g}$, $v = \sqrt{2gh}$. The fall depth is proportional to $t^2$.

**Two-solution problems.** A ball thrown upward passes a given height twice (going up and coming down); the quadratic for $t$ gives two roots. Both are physical when the point is below the apex.

**Reaction-time measurement.** A ruler dropped by a partner and caught after falling $d$ gives $t_r = \sqrt{2d/g}$; for $d = 20$ cm, $t_r = 0.20$ s.

## 6. Relative Motion in One Dimension

Velocities depend on the observer. If $x_{PQ}$ is the position of $P$ as measured by $Q$:
$$x_{PA} = x_{PB} + x_{BA}\quad\Rightarrow\quad v_{PA} = v_{PB} + v_{BA}.$$
In words, the velocity of $P$ relative to $A$ equals the velocity of $P$ relative to $B$ plus the velocity of $B$ relative to $A$. It is helpful to use the ground $G$ as the common reference:
$$v_{P/Q} = v_{P/G} - v_{Q/G}.$$

![Relative velocity of two trains](assets/ch003-relative.svg)

- **Head-on:** speeds add (35 m/s in the figure).
- **Same direction:** speeds subtract. A car at 25 m/s overtaking a truck at 20 m/s approaches it at only 5 m/s.
- The relative acceleration is $a_{P/Q} = a_P - a_Q$. If both accelerate at $g$ (two falling stones), the relative acceleration is zero, so the stones keep a constant relative velocity and a constant separation if released with the same velocity.

**Meeting and chasing problems.** Write $x_1(t)$ and $x_2(t)$ with a common origin and clock. "They meet" means $x_1 = x_2$; "overtake" is the same equation. Solve the resulting equation for $t$, and then check that the root makes sense (e.g. positive time, before any engine stops). The gap closes at a rate equal to the relative velocity. Draw a v–t graph of both objects: the area between the curves between two times is the change in separation.

**Relative-motion shortcut.** In the frame of one body moving with constant velocity, the other moves with its relative velocity, which turns a two-body problem into a one-body problem. Another example: in a frame falling freely, both stones move without acceleration (the "Galilean" free-fall frame, which is also the basis of the equivalence principle).

## 7. Variable Acceleration

When $a$ is not constant, the constant-acceleration equations fail, and we use calculus. The key is to ask: *what is $a$ a function of?*

### Case 1: $a = a(t)$
$$v(t) = v_0 + \int_0^ta(t')\,dt',\qquad x(t) = x_0 + \int_0^tv(t')\,dt'.$$
Example: $a = 12t - 6$ gives $v = v_0 + 6t^2 - 6t$.

### Case 2: $a = a(x)$ — use $a = v\,dv/dx$
By the chain rule,
$$a = \frac{dv}{dt} = \frac{dv}{dx}\frac{dx}{dt} = v\frac{dv}{dx}\quad\Rightarrow\quad\int v\,dv = \int a(x)\,dx\quad\Rightarrow\quad\tfrac12v^2 - \tfrac12v_0^2 = \int_{x_0}^{x}a(x')\,dx'.$$
For constant $a$ this reproduces $v^2 = v_0^2 + 2a\Delta x$. This is the first appearance of the work–energy theorem ([Chapter 8](008-work-energy.md)).

### Case 3: $a = a(v)$ — separate variables
$$\frac{dv}{dt} = a(v)\Rightarrow\int_{v_0}^{v}\frac{dv'}{a(v')} = t,\qquad\text{or}\qquad v\frac{dv}{dx} = a(v)\Rightarrow x = \int_{v_0}^{v}\frac{v'\,dv'}{a(v')}.$$

**Example — motion with linear drag.** A falling body with $a = g - kv$ ($k$ in s⁻¹). Separate variables: $\dfrac{dv}{g - kv} = dt$. Integrating from $0$ with $v(0) = 0$:
$$-\frac1k\ln\frac{g - kv}{g} = t\ \Rightarrow\ v = \frac gk\left(1 - e^{-kt}\right).$$
As $t\to\infty$, $v\to v_T = g/k$ — the **terminal velocity**, reached when $a = 0$. At small times $e^{-kt}\approx1 - kt$ so $v\approx gt$: free fall. The distance fallen is $y(t) = \int_0^tv\,dt' = \dfrac gk t - \dfrac{g}{k^2}(1 - e^{-kt})$. A skydiver with spread arms reaches $v_T\approx55$ m/s ($\approx 200$ km/h); with raindrops, which are small, $v_T$ is only a few m/s.

### Jerk
The rate of change of acceleration, $j = da/dt$, is called **jerk**. It matters to comfort in elevators and trains.

### Useful special results
- If $a\propto-x$ (a restoring force), the motion is simple harmonic ([Chapter 14](014-shm.md)).
- If $x(t) = A\sin\omega t$, then $v = A\omega\cos\omega t$ and $a = -\omega^2x$.

---

## Worked Examples

### Example 1 — Average speed and average velocity
**Given:**
- One lap of $400$ m
- Time $50$ s

**Find:**
- average speed
- average velocity

**Solution:**

**Step 1 — Average speed uses total path length.**

$$\bar s = \frac{400\ \text{m}}{50\ \text{s}} = 8.0\ \text{m/s}$$

**Step 2 — Average velocity uses displacement.** After a full lap the runner is back at the start, so $\Delta x = 0$.

$$\bar v = \frac{\Delta x}{\Delta t} = 0\ \text{m/s}$$

**Check:** speed $\ge$ magnitude of velocity ✓.

**Answer:** average speed $= 8.0$ m/s, average velocity $= 0$.

### Example 2 — Two halves of a trip
**Given:**
- First half of the distance at $40$ km/h
- Second half at $60$ km/h

**Find:** the average speed.

**Solution:**

**Step 1 — Let each half be $L$ and add the times.**

$$t = \frac{L}{40} + \frac{L}{60} = \frac{L(3 + 2)}{120} = \frac{L}{24}\ \text{h}$$

**Step 2 — Total distance over total time.**

$$v_{\text{avg}} = \frac{2L}{L/24} = 48\ \text{km/h}\quad(\text{not }50)$$

**Check:** the harmonic formula agrees.

$$\frac{2(40)(60)}{40 + 60} = 48\ \text{km/h}\ ✓$$

It lies between 40 and 60 and is nearer the slower speed ✓.

**Answer:** $v_{\text{avg}} = 48$ km/h.

### Example 3 — Constant acceleration
**Given:**
- $v_0 = 12$ m/s
- $a = 2.0$ m/s²
- $t = 5.0$ s

**Find:**
- final velocity $v$
- distance $\Delta x$

**Solution:**

**Step 1 — Final velocity.**

$$v = v_0 + at = 12 + (2.0)(5.0) = 22\ \text{m/s}$$

**Step 2 — Distance.**

$$\Delta x = v_0t + \tfrac12at^2 = (12)(5.0) + \tfrac12(2.0)(5.0)^2 = 60 + 25 = 85\ \text{m}$$

**Check with eq. (3):**

$$v^2 = 144 + 2(2.0)(85) = 484\ \text{m}^2/\text{s}^2\ \Rightarrow\ v = 22\ \text{m/s}\ ✓$$

Also, using the average velocity:

$$\bar vt = \frac{12 + 22}{2}(5.0) = 85\ \text{m}\ ✓$$

**Answer:** $v = 22$ m/s, $\Delta x = 85$ m.

### Example 4 — Stopping distance
**Given:**
- $v_0 = 25$ m/s
- Braking deceleration $a = 6.0$ m/s²
- Reaction time $t_r = 0.70$ s

**Find:**
- braking distance
- stopping time
- total stopping distance

**Solution:**

**Step 1 — Braking distance (final speed zero).**

$$d = \frac{v_0^2}{2a} = \frac{625}{12} = 52.1\ \text{m}$$

**Step 2 — Braking time.**

$$t = \frac{v_0}{a} = \frac{25}{6.0} = 4.17\ \text{s}$$

**Step 3 — Distance covered during the reaction time (constant speed).**

$$d_r = v_0t_r = (25)(0.70) = 17.5\ \text{m}$$

**Step 4 — Totals.**

$$d_{\text{total}} = 52.1 + 17.5 = 69.6\ \text{m}$$

$$t_{\text{total}} = 4.17 + 0.70 = 4.87\ \text{s}$$

**Sanity check:** at 50 m/s (double) the braking distance would be 208 m — four times. The reaction adds only a linear term ✓.

**Answer:** braking $52.1$ m in $4.17$ s; total $69.6$ m in $4.87$ s.

### Example 5 — The $n$-th second
**Given:**
- Starts from rest ($v_0 = 0$)
- $a = 2.0$ m/s²

**Find:** distance covered in the 5th second.

**Solution:**

**Step 1 — Use the $n$-th second formula with $n = 5$.**

$$\Delta x_5 = v_0 + \tfrac12a(2n - 1) = 0 + \tfrac12(2.0)(9) = 9.0\ \text{m}$$

**Check:** difference of positions at 5 s and 4 s.

$$x(5) - x(4) = \tfrac12(2)(25) - \tfrac12(2)(16) = 25 - 16 = 9\ \text{m}\ ✓$$

**Answer:** $9.0$ m.

### Example 6 — Dropping a stone from a cliff
**Given:**
- Stone dropped from rest from $h = 45$ m
- $g = 9.8$ m/s²

**Find:**
- time of fall
- impact speed

**Solution:**

**Step 1 — Time of fall.**

$$t = \sqrt{\frac{2h}{g}} = \sqrt{\frac{2(45)}{9.8}} = 3.03\ \text{s}$$

**Step 2 — Impact speed.**

$$v = gt = 9.8(3.03) = 29.7\ \text{m/s}$$

**Check:** by energy,

$$v = \sqrt{2gh} = \sqrt{2(9.8)(45)} = 29.7\ \text{m/s}\ ✓$$

That is about 107 km/h — plausible for a 45 m (15-storey) fall without air resistance.

**Answer:** $t = 3.03$ s, $v = 29.7$ m/s.

### Example 7 — Thrown ball: two passes through a height
**Given:**
- Ball thrown upward from the ground at $v_0 = 15$ m/s

**Find:**
- maximum height
- flight time
- when it is at $10$ m

**Solution:**

**Step 1 — Maximum height (where $v = 0$).**

$$H = \frac{v_0^2}{2g} = \frac{225}{19.6} = 11.5\ \text{m}$$

**Step 2 — Flight time (up and down are symmetric).**

$$T = \frac{2v_0}{g} = \frac{30}{9.8} = 3.06\ \text{s}$$

**Step 3 — Times at $y = 10$ m.**

$$10 = 15t - 4.9t^2\ \Rightarrow\ 4.9t^2 - 15t + 10 = 0$$

$$t = \frac{15\pm\sqrt{225 - 196}}{9.8} = \frac{15\pm5.39}{9.8}$$

$$t = 0.98\ \text{s}\quad\text{or}\quad t = 2.08\ \text{s}$$

**Sanity check:** the two times sum to $3.06$ s $= T$ ✓ (symmetry), and they are symmetric about $t = 1.53$ s, the time of the top ✓. Since $10 < 11.5$ m, two roots exist ✓.

**Answer:** $H = 11.5$ m, $T = 3.06$ s, at $10$ m at $t = 0.98$ s (rising) and $2.08$ s (falling).

### Example 8 — Meeting of two projectiles
**Given:**
- Stone 1 dropped from the top of an $80$ m tower
- Stone 2 thrown up from the foot at $40$ m/s at the same instant

**Find:** when and where they meet.

**Solution:**

**Step 1 — Positions (up positive, origin at the ground).**

$$y_1 = 80 - 4.9t^2$$

$$y_2 = 40t - 4.9t^2$$

**Step 2 — Set $y_1 = y_2$ (the $t^2$ terms cancel).**

$$80 = 40t\ \Rightarrow\ t = 2.0\ \text{s}$$

**Step 3 — Height of the meeting.**

$$y = 80 - 4.9(4) = 60.4\ \text{m}$$

**Insight:** in the freely-falling frame both stones are non-accelerating, so the 80 m gap closes at the relative speed 40 m/s.

$$t = \frac{80}{40} = 2.0\ \text{s}\ ✓$$

**Sanity check:** the thrown stone is still rising at $t = 2$ s, since $v_0/g = 4.1$ s ✓.

**Answer:** they meet at $t = 2.0$ s at a height of $60.4$ m.

### Example 9 — Calculus kinematics from $a(t)$
**Given:**
- $a(t) = 12t - 6$ (SI)
- $v(0) = -1$ m/s
- $x(0) = 2$ m

**Find:** $v$ and $x$ at $t = 3$ s.

**Solution:**

**Step 1 — Integrate $a$ to get $v(t)$.**

$$v = -1 + \int_0^t(12t' - 6)\,dt' = -1 + 6t^2 - 6t$$

**Step 2 — Integrate $v$ to get $x(t)$.**

$$x = 2 + \int_0^t(6t'^2 - 6t' - 1)\,dt' = 2 + 2t^3 - 3t^2 - t$$

**Step 3 — Evaluate at $t = 3$ s.**

$$v = -1 + 54 - 18 = 35\ \text{m/s}$$

$$x = 2 + 54 - 27 - 3 = 26\ \text{m}$$

**Check:** differentiate back.

$$\frac{dx}{dt} = 6t^2 - 6t - 1 = v\ ✓\qquad\frac{dv}{dt} = 12t - 6 = a\ ✓$$

**Answer:** $v = 35$ m/s, $x = 26$ m.

### Example 10 — Acceleration depending on position
**Given:**
- $a = -4x$ (SI, $x$ in m)
- $v = 3.0$ m/s at $x = 0$

**Find:**
- $v$ at $x = 0.50$ m
- the largest $x$ reached

**Solution:**

**Step 1 — Use $a = v\,dv/dx$ and integrate.**

$$v\,dv = -4x\,dx$$

$$\tfrac12v^2 - \tfrac12(9.0) = -2x^2\ \Rightarrow\ v^2 = 9.0 - 4x^2$$

**Step 2 — Speed at $x = 0.50$ m.**

$$v^2 = 9.0 - 1.0 = 8.0\ \Rightarrow\ v = 2.83\ \text{m/s}$$

**Step 3 — Turning point ($v = 0$).**

$$9.0 - 4x^2 = 0\ \Rightarrow\ x = 1.5\ \text{m}$$

**Check:** this is simple harmonic motion with $\omega = 2$ rad/s and amplitude $v_{\max}/\omega = 3.0/2 = 1.5$ m ✓.

**Answer:** $v = 2.83$ m/s at $x = 0.50$ m; $x_{\max} = 1.5$ m.

### Example 11 — Velocity-dependent acceleration (terminal velocity)
**Given:**
- $a = g - kv$ with $k = 0.50\ \text{s}^{-1}$
- Starts from rest

**Find:**
- terminal velocity
- $v$ at $t = 2.0$ s

**Solution:**

**Step 1 — Terminal velocity (where $a = 0$).**

$$v_T = \frac{g}{k} = \frac{9.8}{0.50} = 19.6\ \text{m/s}$$

**Step 2 — Speed at $t = 2.0$ s.**

$$v(t) = v_T\left(1 - e^{-kt}\right)$$

$$v(2.0) = 19.6\left(1 - e^{-1.0}\right) = 19.6(0.632) = 12.4\ \text{m/s}$$

**Check:** free fall alone would give $19.6$ m/s at 2 s; drag reduces it ✓. After one time constant $1/k = 2$ s the speed has reached 63% of $v_T$ ✓.

**Answer:** $v_T = 19.6$ m/s, $v(2.0\ \text{s}) = 12.4$ m/s.

### Example 12 — Passing time of two trains
**Given:**
- Train A moves east at $20$ m/s
- Train B (length $200$ m) moves west at $15$ m/s on a parallel track

**Find:**
- how long B takes to pass a window of A
- the time if B were travelling east at $15$ m/s

**Solution:**

**Case 1 — Head-on (opposite directions): speeds add.**

$$v_{\text{rel}} = 20 + 15 = 35\ \text{m/s}$$

$$t = \frac{200}{35} = 5.7\ \text{s}$$

**Case 2 — Same direction: speeds subtract.**

$$v_{\text{rel}} = 20 - 15 = 5\ \text{m/s}$$

$$t = \frac{200}{5} = 40\ \text{s}$$

**Sanity check:** the same-direction pass is much slower ✓.

**Answer:** $5.7$ s head-on, $40$ s same direction.

### Example 13 — Graph analysis
**Given:**
- Velocity rises uniformly from $0$ to $8.0$ m/s in $4.0$ s
- Stays constant for $6.0$ s
- Falls to zero in $2.0$ s

**Find:**
- total displacement
- average velocity

**Solution:**

**Step 1 — Displacement is the area under the $v$–$t$ graph, phase by phase.**

$$\text{Phase 1: }\tfrac12(8)(4) = 16\ \text{m}$$

$$\text{Phase 2: }(8)(6) = 48\ \text{m}$$

$$\text{Phase 3: }\tfrac12(8)(2) = 8\ \text{m}$$

**Step 2 — Total and average.**

$$\Delta x = 16 + 48 + 8 = 72\ \text{m}$$

$$v_{\text{avg}} = \frac{72}{12} = 6.0\ \text{m/s}$$

**Step 3 — Accelerations (slopes).**

- Phase 1: $+2.0$ m/s²
- Phase 2: $0$
- Phase 3: $-4.0$ m/s²

**Sanity check:** the average is less than the maximum 8.0 m/s ✓.

**Answer:** $\Delta x = 72$ m, $v_{\text{avg}} = 6.0$ m/s.

### Example 14 — A chase
**Given:**
- Speeding car at constant $30$ m/s passes a police car at rest
- Police car starts at that instant with $a = 3.0$ m/s²

**Find:**
- when and where the police catch up
- the police speed then

**Solution:**

**Step 1 — Write both positions.**

$$x_c = 30t$$

$$x_p = \tfrac12(3.0)t^2$$

**Step 2 — Set them equal.**

$$30t = 1.5t^2\ \Rightarrow\ t = 20\ \text{s}$$

(The root $t = 0$ is the start.)

**Step 3 — Position and police speed at catch-up.**

$$x = 30(20) = 600\ \text{m}$$

$$v_p = 3.0(20) = 60\ \text{m/s}$$

**Sanity check:** the police speed at catch-up is always twice the speeder's, since the police's average speed is half its final speed ✓.

**Answer:** $t = 20$ s, $x = 600$ m, police speed $60$ m/s.

---

## Common Mistakes
- **Treating $a = 9.8$ as negative "because it is slowing"** or flipping its sign midway through a flight. With up positive, $a = -g$ throughout.
- **Using constant-acceleration equations when $a$ varies,** or across phases with different accelerations.
- **Confusing velocity zero with acceleration zero** at the top of a throw.
- **Averaging speeds incorrectly:** $(v_1 + v_2)/2$ is right for equal times, not equal distances.
- **Reading velocity as the height of the $x$–$t$ graph** (it is the slope) or as the slope of a $v$–$t$ graph (that is acceleration).
- **Confusing distance and displacement** when the velocity changes sign; area under $v$–$t$ below the axis is negative displacement but positive distance.
- **Dropping the sign of $v_0$** for a ball thrown downward (then $v_0$ is negative if up is positive).
- **Choosing an inconsistent origin**, e.g. measuring one object from the tower top and another from the ground.
- **Accepting both roots of a quadratic without checking** (negative time, or after the object has landed).
- **Using km/h with m/s²** in one equation. Convert to SI first.

---

## Practice Sets

### Level A — Basic
1. A car travels 150 km in 2.5 h. Find its average speed in km/h and m/s.
2. A sprinter covers 100 m in 12.5 s. What is the average speed?
3. A car's velocity changes from 10 m/s to 30 m/s in 4.0 s. Find the average acceleration.
4. A car starts from rest with $a = 3.0$ m/s². Find its speed and distance after 6.0 s.
5. A stone is dropped from rest. Find its speed and the distance fallen after 2.0 s.
6. A ball is thrown vertically up at 14.7 m/s. Find the maximum height and the time to reach it.
7. A car moving at 20 m/s brakes uniformly to a stop in 4.0 s. Find the acceleration and the stopping distance.
8. A particle has $x(t) = 5 + 3t - t^2$ (SI). Find $v$ and $a$ at $t = 2$ s.
9. A body's velocity increases linearly from 0 to 6.0 m/s in 3.0 s, then decreases linearly to 0 in the next 3.0 s. Find the total displacement.
10. A person walks 40 m east and then 30 m west. Find the distance and the displacement.
11. A car moves at 72 km/h. How long will it take to cover 1.0 km?
12. What are the velocity and acceleration of a ball at the top of its flight?

### Level B — Standard
1. A car accelerates uniformly from 10 m/s to 30 m/s over 200 m. Find the acceleration and the time taken.
2. A body starting from rest covers 45 m in the 5th second. Find its acceleration and the distance covered in the first 10 s.
3. A driver at 30 m/s has reaction time 0.60 s and brakes at 7.5 m/s². Find the total stopping distance.
4. A ball is dropped from 80 m. Find the time of fall, the impact speed and the distance fallen in the last second.
5. A stone is thrown downward at 5.0 m/s from a 50 m bridge. Find the time to reach the water and the impact speed.
6. A balloon rises at 4.9 m/s. When it is 98 m above the ground a stone is released from it. Find the time for the stone to reach the ground and its speed on impact.
7. A car 4 m long at 25 m/s overtakes a 16 m truck at 20 m/s. It starts 10 m behind the truck and finishes 10 m ahead (bumper to bumper). Find the time to overtake.
8. A body's velocity goes uniformly from 8.0 m/s to $-4.0$ m/s in 6.0 s. Find $a$, the time at which it turns, the displacement and the distance travelled.
9. A particle has $a = 3t^2 - 2$ (SI), $v(0) = 1$ m/s, $x(0) = 0$. Find $v$ and $x$ at $t = 2$ s.
10. A car travels half the *time* at 40 km/h and the other half at 60 km/h; another car travels half the *distance* at 40 km/h and the other half at 60 km/h. Find both average speeds.
11. A ball thrown up passes a window sill at 6.0 m/s (going up). How far above the sill does it rise, and how long until it returns to the sill?
12. A body falling in a medium has $dv/dt = 9.8 - 0.40v$ from rest. Find $v_T$ and the time to reach $90\%$ of $v_T$.

### Level C — Challenge
1. A stone is dropped from rest from height $H$; simultaneously a second stone is thrown upward from the ground with speed $v_0$. Show that they meet at $t = H/v_0$, find the height of the meeting, and find the condition on $v_0$ so that they meet while the second stone is still rising.
2. A stone dropped into a well is heard to hit the water $T = 4.0$ s later. With the speed of sound $340$ m/s, find the depth of the well. (Why would ignoring the sound travel time be a significant error?)
3. A body decelerates with $a = -kv^2$ ($k>0$) from speed $v_0$ at $x = 0$, $t = 0$. Find $v(t)$, $x(t)$ and $v(x)$. Does it stop in finite time? Finite distance?
4. A train accelerates from rest at $a_1$, then immediately decelerates at $a_2$ to stop after covering a total distance $D$. Find the minimum time and the maximum speed. Evaluate for $D = 1.0$ km, $a_1 = 1.0$ m/s², $a_2 = 2.0$ m/s².
5. For $a = g - kv$ with $v(0) = 0$, find the distance fallen $y(t)$, and show that for $kt\ll1$ it is $y\approx\tfrac12gt^2 - \tfrac16gkt^3$.
6. A ball is released from the ceiling (height $h = 2.5$ m) of an elevator that is accelerating *upward* at $a = 1.2$ m/s². Find the time to hit the floor (a) in the elevator frame and (b) check via the ground frame.
7. A point moves along $+x$ with speed $v = \alpha\sqrt x$ ($\alpha$ a constant), starting from $x = 0$ at $t = 0$. Find $x(t)$, the acceleration, and the mean velocity over the first $s$ metres.
8. A car A travels at $v_A$ and sees a slower car B ahead at distance $d$, travelling at $v_B < v_A$. A brakes at constant deceleration $a$. Find the minimum $d$ for no collision. Evaluate for $v_A = 30$ m/s, $v_B = 20$ m/s, $a = 2.5$ m/s², and also for B at rest.

---

## Chapter Summary
- Motion is described relative to a frame; displacement is the change in position, distance is path length.
- $v = dx/dt$ (slope of $x$–$t$), $a = dv/dt$ (slope of $v$–$t$); displacement is the area under $v$–$t$, and the change in velocity is the area under $a$–$t$.
- Constant acceleration: $v = v_0 + at$; $\Delta x = v_0t + \tfrac12at^2$; $v^2 = v_0^2 + 2a\Delta x$; $\Delta x = \tfrac12(v_0 + v)t$.
- Distance in the $n$-th second: $v_0 + \tfrac12a(2n - 1)$; stopping distance $v_0t_r + v_0^2/2a$.
- Free fall: $a = -g$ always (up positive); symmetric flight; $H = v_0^2/2g$, $T = 2v_0/g$.
- Relative velocity: $v_{P/Q} = v_{P/G} - v_{Q/G}$; meeting means equal positions at the same time.
- Variable acceleration: integrate $a(t)$; use $a = v\,dv/dx$ for $a(x)$; separate variables for $a(v)$; linear drag gives terminal velocity $g/k$ and exponential approach.

## Formula Sheet
| Quantity | Equation |
|---|---|
| Average velocity | $v_{\text{avg}} = \Delta x/\Delta t$ |
| Instantaneous | $v = dx/dt$, $a = dv/dt = v\,dv/dx$ |
| Constant $a$ | $v = v_0 + at$ |
| | $x = x_0 + v_0t + \tfrac12at^2$ |
| | $v^2 = v_0^2 + 2a\Delta x$ |
| | $\Delta x = \tfrac12(v_0 + v)t$ |
| $n$-th second | $\Delta x_n = v_0 + \tfrac12a(2n - 1)$ |
| Free fall (up +) | $a = -g$; $H = v_0^2/2g$; $T = 2v_0/g$ |
| Stopping distance | $d = v_0t_r + v_0^2/2a$ |
| Equal distances | $v_{\text{avg}} = 2v_1v_2/(v_1 + v_2)$ |
| Relative velocity | $v_{P/Q} = v_P - v_Q$ |
| Variable $a(t)$ | $v = v_0 + \int a\,dt$, $x = x_0 + \int v\,dt$ |
| Variable $a(x)$ | $\tfrac12v^2 - \tfrac12v_0^2 = \int a\,dx$ |
| Linear drag | $v = (g/k)(1 - e^{-kt})$, $v_T = g/k$ |

## Answer Key

### Level A
- **A1.** $60$ km/h $= 16.7$ m/s
- **A2.** $8.0$ m/s
- **A3.** $5.0$ m/s²
- **A4.** $v = 18$ m/s, $x = 54$ m
- **A5.** $v = 19.6$ m/s, $y = 19.6$ m
- **A6.** $H = 11.0$ m, $t = 1.5$ s
- **A7.** $a = -5.0$ m/s², $d = 40$ m
- **A8.** $v = 3 - 2t = -1$ m/s, $a = -2$ m/s²
- **A9.** $18$ m
- **A10.** distance $70$ m, displacement $10$ m east
- **A11.** $20$ m/s, $50$ s
- **A12.** $v = 0$, $a = 9.8$ m/s² downward

### Level B
- **B1.** $a = (900 - 100)/(2\cdot200) = 2.0$ m/s², $t = 10$ s
- **B2.** $\tfrac12a(9) = 45\Rightarrow a = 10$ m/s²; $x(10) = \tfrac12(10)(100) = 500$ m
- **B3.** $18 + 900/15 = 18 + 60 = 78$ m
- **B4.** $t = 4.04$ s, $v = 39.6$ m/s, last second: $80 - 4.9(3.04)^2 = 34.7$ m
- **B5.** $4.9t^2 + 5t - 50 = 0\Rightarrow t = 2.72$ s; $v = 5 + 9.8(2.72) = 31.7$ m/s
- **B6.** $-98 = 4.9t - 4.9t^2\Rightarrow t^2 - t - 20 = 0$, so $t = 5.0$ s
  - $v = 4.9 - 49 = -44.1$ m/s (44.1 m/s downward)
- **B7.** relative distance $10 + 4 + 16 + 10 = 40$ m at relative speed $5$ m/s, so $8.0$ s
- **B8.** $a = -2.0$ m/s²
  - turns at $t = 4.0$ s
  - displacement $16 - 4 = 12$ m
  - distance $20$ m
- **B9.** $v = t^3 - 2t + 1 = 5$ m/s, $x = t^4/4 - t^2 + t = 2$ m
- **B10.** equal time: $50$ km/h; equal distance: $48$ km/h
- **B11.** $h = 36/19.6 = 1.84$ m; return after $2(6.0)/9.8 = 1.22$ s
- **B12.** $v_T = 24.5$ m/s, $t = \ln10/0.40 = 5.76$ s

### Level C
- **C1.** meet at $t = H/v_0$, height $H - gH^2/2v_0^2$, while rising if $v_0\ge\sqrt{gH}$
  - $y_1 = H - \tfrac12gt^2$ and $y_2 = v_0t - \tfrac12gt^2$ are equal at $t = H/v_0$
  - Height $= H - gH^2/2v_0^2$
  - Rising at the meeting if $H/v_0\le v_0/g$, i.e. $v_0\ge\sqrt{gH}$
- **C2.** depth $h = 70.5$ m
  - $t_1 + h/340 = 4.0$ with $h = 4.9t_1^2$
  - $0.01441t_1^2 + t_1 - 4 = 0\Rightarrow t_1 = 3.79$ s, $h = 70.5$ m
  - Ignoring sound gives $\tfrac12(9.8)(16) = 78.4$ m, an 11% error
- **C3.** $v = v_0/(1 + kv_0t)$, $x = (1/k)\ln(1 + kv_0t)$, $v = v_0e^{-kx}$; never stops in finite time or distance
  - $dv/dt = -kv^2\Rightarrow v = v_0/(1 + kv_0t)$
  - Integrating: $x = (1/k)\ln(1 + kv_0t)$
  - $v\,dv/dx = -kv^2\Rightarrow v = v_0e^{-kx}$
  - $v\to0$ only as $t\to\infty$, and $x\to\infty$ too (logarithmically), so it never stops completely
- **C4.** $v_m = 36.5$ m/s, $t = 54.8$ s
  - $D = \tfrac12v_m^2(1/a_1 + 1/a_2)\Rightarrow v_m = \sqrt{2Da_1a_2/(a_1 + a_2)}$
  - $t = v_m(1/a_1 + 1/a_2) = \sqrt{2D(1/a_1 + 1/a_2)}$
  - Numbers: $v_m = 36.5$ m/s, $t = 54.8$ s
- **C5.** $y = (g/k)t - (g/k^2)(1 - e^{-kt})\approx\tfrac12gt^2 - \tfrac16gkt^3$
  - Expand $e^{-kt} = 1 - kt + k^2t^2/2 - k^3t^3/6$
  - Substitute into $y$ and cancel terms
- **C6.** $t = 0.674$ s
  - (a) In the elevator frame the ball accelerates downward at $g + a = 11.0$ m/s² from rest: $t = \sqrt{2h/(g + a)} = \sqrt{5.0/11.0} = 0.674$ s
  - (b) Ground frame: floor $y_f = ut + \tfrac12at^2$, ball $y_b = h + ut - \tfrac12gt^2$
  - Equal when $h = \tfrac12(g + a)t^2$, the same result
- **C7.** $x = \alpha^2t^2/4$, $a = \alpha^2/2$ (constant), $\langle v\rangle = \alpha\sqrt s/2$
  - $dx/\sqrt x = \alpha\,dt\Rightarrow2\sqrt x = \alpha t$
  - Time to reach $s$: $2\sqrt s/\alpha$
  - $\langle v\rangle = s/t = \alpha\sqrt s/2$
- **C8.** $d_{\min} = (v_A - v_B)^2/2a = 20$ m; for B at rest $d = v_A^2/2a = 180$ m
  - Relative speed $v_A - v_B$ decelerates at $a$
  - $100/5 = 20$ m
  - B at rest: $900/5 = 180$ m
