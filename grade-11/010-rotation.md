# Chapter 10 — Rotation of Rigid Bodies
*Grade 11*

## Learning Goals
By the end of this chapter you will be able to:
- Describe rotation about a fixed axis with angular displacement, velocity and acceleration, and use the constant-$\alpha$ equations.
- Relate angular and linear quantities: $v=\omega r$, $a_t=\alpha r$, $a_c=\omega^2r$.
- Define **torque** $\vec\tau=\vec r\times\vec F$ and write Newton's second law for rotation, $\tau_{net}=I\alpha$.
- Define the **moment of inertia** $I=\sum m_ir_i^2=\int r^2\,dm$; compute it by integration for a rod, ring, disc and sphere.
- Apply the **parallel-axis** and **perpendicular-axis** theorems.
- Use rotational kinetic energy $\tfrac12I\omega^2$, rotational work $\tau\,d\theta$ and power $P=\tau\omega$.
- Analyse **rolling without slipping**, including motion down an incline and the loop-the-loop height of a rolling sphere.
- Use **angular momentum** $\vec L=I\vec\omega$ and its conservation, $\vec\tau=d\vec L/dt$, and explain the precession of a gyroscope.

## Key Terms
**angular displacement**, **angular velocity**, **angular acceleration**, **torque**, **moment arm**, **moment of inertia**, **radius of gyration**, **parallel-axis theorem**, **perpendicular-axis theorem**, **rotational kinetic energy**, **rolling without slipping**, **instantaneous axis**, **angular momentum**, **precession**, **gyroscope**.

---

## 1. Rotational Kinematics
A **rigid body** is one whose particles keep fixed distances from each other. In rotation about a fixed axis, every particle moves in a circle about the axis with the *same* angular velocity. This makes the angle $\theta$ (in radians) the natural coordinate, in the same way that $x$ is for straight-line motion ([Chapter 3](003-kinematics-1d.md)).

$$\omega=\frac{d\theta}{dt},\qquad\alpha=\frac{d\omega}{dt}=\frac{d^2\theta}{dt^2}.$$

Units: rad, rad/s, rad/s². One revolution $=2\pi$ rad; $1\ \text{rpm}=2\pi/60\ \text{rad/s}$. The sign of $\omega$ is positive for counter-clockwise rotation by convention.

### Constant angular acceleration
Every equation of Chapter 3 carries over by the substitutions $x\to\theta$, $v\to\omega$, $a\to\alpha$:

| Linear | Rotational |
|---|---|
| $v=v_0+at$ | $\omega=\omega_0+\alpha t$ |
| $x-x_0=v_0t+\tfrac12at^2$ | $\theta-\theta_0=\omega_0t+\tfrac12\alpha t^2$ |
| $v^2=v_0^2+2a\Delta x$ | $\omega^2=\omega_0^2+2\alpha\Delta\theta$ |
| $\Delta x=\tfrac12(v_0+v)t$ | $\Delta\theta=\tfrac12(\omega_0+\omega)t$ |

### Linking rotation with linear motion
A point at distance $r$ from the axis travels an arc $s=r\theta$. Differentiating:

$$\boxed{v=\omega r,\qquad a_t=\alpha r,\qquad a_c=\frac{v^2}{r}=\omega^2r.}$$

$a_t$ is the tangential acceleration (changing speed) and $a_c$ is the centripetal acceleration (changing direction, see [Chapter 7](007-circular-motion.md)). The total acceleration is $\sqrt{a_t^2+a_c^2}$.

## 2. Torque
A force produces rotation about an axis only if its line of action does not pass through the axis. The **torque** about a point $O$ is

$$\vec\tau=\vec r\times\vec F,\qquad\lvert\tau\rvert=rF\sin\theta=F\,r_\perp=F_\perp r,$$

where $\vec r$ points from $O$ to the point of application and $r_\perp=r\sin\theta$ is the **moment arm** (the perpendicular distance from $O$ to the line of action). The unit is N·m (not joule, even though the dimensions are the same: torque is a vector, work a scalar).

![Torque as force times moment arm](assets/ch010-torque.svg)

The direction follows the right-hand rule: curl the fingers from $\vec r$ toward $\vec F$; the thumb gives the direction of $\vec\tau$ (along the axis). For rotation about a fixed axis, we simply give each torque a sign (counter-clockwise positive) and add them.

**Static equilibrium** needs $\sum\vec F=0$ *and* $\sum\vec\tau=0$ about any point ([Chapter 11](011-equilibrium-elasticity.md)). The weight of an extended body acts at its centre of mass, so its torque is $Mg\,x_{cm}$.

## 3. Newton's Second Law for Rotation
Take a particle $m_i$ at distance $r_i$ in a rigid body, acted on by a tangential force component $F_{t,i}$: $F_{t,i}=m_ia_{t,i}=m_ir_i\alpha$. Multiply by $r_i$ and sum (internal torques cancel in pairs):

$$\sum_i\tau_i=\Big(\sum_im_ir_i^2\Big)\alpha.$$

$$\boxed{\tau_{net}=I\alpha,\qquad I=\sum m_ir_i^2=\int r^2\,dm.}$$

$I$ is the **moment of inertia** (kg·m²), the rotational analogue of mass: it measures how hard it is to change the rotation of the body. Unlike mass, it depends on the axis chosen and on how the mass is distributed. Mass far from the axis counts more (as $r^2$). The **radius of gyration** $k$ is defined by $I=Mk^2$.

## 4. Moment of Inertia
### Integration examples
**(a) Thin uniform rod about an axis through its centre, perpendicular to the rod.** With $dm=(M/L)\,dx$:

$$I_{cm}=\int_{-L/2}^{L/2}x^2\frac ML\,dx=\frac ML\cdot\frac{2}{3}\left(\frac L2\right)^3=\frac{ML^2}{12}.$$

About an end: $I=\dfrac ML\int_0^Lx^2\,dx=\dfrac{ML^2}{3}$.

**(b) Thin ring (hoop) about its axis.** All the mass is at distance $R$: $I=\int R^2\,dm=MR^2$.

**(c) Uniform disc (solid cylinder) about its axis.** Divide into rings of radius $r$ and width $dr$. The area of a ring is $2\pi r\,dr$; the surface density is $\sigma=M/\pi R^2$, so $dm=\sigma\,2\pi r\,dr$:

$$I=\int_0^Rr^2\,\sigma2\pi r\,dr=2\pi\sigma\frac{R^4}{4}=\frac{M}{\pi R^2}\cdot\frac{\pi R^4}{2}=\frac12MR^2.$$

**(d) Solid sphere about a diameter.** Slice into discs of radius $\rho=\sqrt{R^2-z^2}$ and thickness $dz$, density $\rho_0=3M/4\pi R^3$. A disc has $dm=\rho_0\pi\rho^2\,dz$ and $dI=\tfrac12\rho^2\,dm=\tfrac12\rho_0\pi(R^2-z^2)^2dz$:

$$I=\tfrac12\rho_0\pi\int_{-R}^{R}(R^2-z^2)^2dz=\tfrac12\rho_0\pi\cdot\frac{16R^5}{15}=\frac{8\pi\rho_0R^5}{15}=\frac25MR^2.$$

**(e) Thin spherical shell** (problem C1): $\tfrac23MR^2$.

| Body (axis) | $I$ |
|---|---|
| Point mass at distance $r$ | $mr^2$ |
| Hoop or thin cylindrical shell (axis of symmetry) | $MR^2$ |
| Solid disc or cylinder (axis of symmetry) | $\tfrac12MR^2$ |
| Hollow sphere (diameter) | $\tfrac23MR^2$ |
| Solid sphere (diameter) | $\tfrac25MR^2$ |
| Rod, axis through centre $\perp$ rod | $\tfrac1{12}ML^2$ |
| Rod, axis through end $\perp$ rod | $\tfrac13ML^2$ |
| Rectangular plate $a\times b$, axis $\perp$ through centre | $\tfrac1{12}M(a^2+b^2)$ |

### Parallel-axis theorem
If $I_{cm}$ is the moment of inertia about an axis through the CM, the moment about any *parallel* axis at distance $d$ is

$$\boxed{I=I_{cm}+Md^2.}$$

*Proof.* Put the origin at the CM. For a particle at $(x,y)$ relative to it, the parallel axis passes through $(a,b)$ with $a^2+b^2=d^2$.

$$I=\sum m\big[(x-a)^2+(y-b)^2\big]=\sum m(x^2+y^2)-2a\sum mx-2b\sum my+d^2\sum m$$

The middle terms vanish because $\sum mx=\sum my=0$ at the CM, leaving $I_{cm}+Md^2$. $\blacksquare$

The CM axis always gives the *smallest* $I$ of all parallel axes. Check: rod, $I_{end}=\tfrac1{12}ML^2+M(L/2)^2=\tfrac13ML^2$ ✓.

![Parallel-axis theorem applied to a rod](assets/ch010-parallel-axis.svg)

### Perpendicular-axis theorem (flat bodies only)
For a planar lamina lying in the $xy$-plane, the moment of inertia about the $z$-axis (perpendicular to the plane) equals the sum of the moments about two perpendicular axes in the plane:

$$I_z=I_x+I_y.$$

*Proof.* $I_z=\sum m(x^2+y^2)=\sum my^2+\sum mx^2=I_x+I_y$. $\blacksquare$

*Application.* For a disc, by symmetry $I_x=I_y$, so $I_{diam}=\tfrac12I_z=\tfrac14MR^2$. For a ring: $\tfrac12MR^2$.

## 5. Rotational Work, Energy and Power
A tangential force $F$ at radius $r$ moves its point through $ds=r\,d\theta$, doing work $dW=F\,ds=\tau\,d\theta$:

$$W=\int\tau\,d\theta\quad\Rightarrow\quad W=\tau\Delta\theta\ (\text{constant }\tau),\qquad P=\frac{dW}{dt}=\tau\omega.$$

The kinetic energy of a rotating rigid body is

$$K_{rot}=\sum\tfrac12m_iv_i^2=\sum\tfrac12m_ir_i^2\omega^2=\tfrac12I\omega^2.$$

**Work–energy theorem for rotation:** $W_{net}=\Delta(\tfrac12I\omega^2)$. Indeed, $\tau\,d\theta=I\alpha\,d\theta=I\omega\,d\omega$. Conservation of mechanical energy ([Chapter 8](008-work-energy.md)) then includes rotational kinetic energy.

| Translation | Rotation |
|---|---|
| $m$ | $I$ |
| $v$ | $\omega$ |
| $F$ | $\tau$ |
| $p=mv$ | $L=I\omega$ |
| $K=\tfrac12mv^2$ | $K=\tfrac12I\omega^2$ |
| $F=ma$ | $\tau=I\alpha$ |
| $P=Fv$ | $P=\tau\omega$ |

## 6. Combined Rotation and Translation: Rolling
The motion of a rigid body in general is a translation of its centre of mass plus a rotation about the centre of mass:

$$K=\tfrac12Mv_{cm}^2+\tfrac12I_{cm}\omega^2,\qquad\vec F_{ext}=M\vec a_{cm},\quad\tau_{cm}=I_{cm}\alpha.$$

### Rolling without slipping
A wheel rolls without slipping when the contact point is momentarily at rest relative to the ground. Then in one revolution, the centre advances $2\pi R$:

$$\boxed{v_{cm}=\omega R,\qquad a_{cm}=\alpha R.}$$

The velocity of any point is $\vec v_{cm}+\vec\omega\times\vec r$. At the top it is $2v_{cm}$; at the contact point it is zero. So rolling is equivalent to **pure rotation about the instantaneous axis through the contact point**, with $K=\tfrac12I_P\omega^2$, $I_P=I_{cm}+MR^2$.

![Velocity of points on a rolling wheel](assets/ch010-rolling.svg)

Writing $I_{cm}=cMR^2$ ($c=1$ hoop, $\tfrac12$ disc, $\tfrac25$ solid sphere, $\tfrac23$ shell):

$$K=\tfrac12Mv^2(1+c).$$

The static friction at the contact point does *no work* (the contact point is at rest), so mechanical energy is conserved in rolling without slipping on a surface. Friction is needed, however, to supply the torque that makes the ball spin.

### Rolling down an incline
Take a body of mass $M$, $I_{cm}=cMR^2$, rolling down an incline of angle $\theta$.
- Along the incline: $Mg\sin\theta-f=Ma$.
- Rotation about the CM: $fR=I_{cm}\alpha=cMR^2(a/R)\Rightarrow f=cMa$.

$$\boxed{a=\frac{g\sin\theta}{1+c},\qquad f=\frac{c}{1+c}Mg\sin\theta.}$$

For no slipping, $f\le\mu_sN=\mu_sMg\cos\theta$, so $\mu_s\ge\dfrac{c}{1+c}\tan\theta$. All bodies with the same $c$ roll with the *same* acceleration, whatever their mass or size. The body with the smaller $c$ wins the race: solid sphere ($c=0.4$) $>$ solid cylinder ($0.5$) $>$ hollow sphere ($0.667$) $>$ hoop ($1$). By energy: $Mgh=\tfrac12Mv^2(1+c)\Rightarrow v=\sqrt{\dfrac{2gh}{1+c}}$. Compare a frictionless slide, $v=\sqrt{2gh}$, where no energy goes into rotation.

### Rolling sphere in a loop-the-loop
In [Chapter 7](007-circular-motion.md) we found that a *sliding* object just completes a loop of radius $R$ if $v_{top}^2=gR$ and starts from $h=2.5R$. For a solid sphere of radius $r\ll R$ rolling without slipping, the top condition is the same, $v_{top}^2=gR$, but now $K=\tfrac12mv^2(1+\tfrac25)=0.7mv^2$:

$$mgh=mg(2R)+0.7\,mv_{top}^2=2mgR+0.7\,mgR\quad\Longrightarrow\quad\boxed{h=2.7R.}$$

(More exactly, $h=2.7R-1.7r$ for a sphere of radius $r$ whose centre follows a circle of radius $R-r$.) The extra $0.2R$ goes into the spin.

## 7. Angular Momentum
For a particle, $\vec L=\vec r\times\vec p$. For a rigid body rotating about a fixed (symmetry) axis,

$$L=\sum m_ir_i^2\omega=I\omega.$$

Differentiating $\vec L=\vec r\times\vec p$ and using $\vec F=d\vec p/dt$ (the term $\vec v\times m\vec v=0$):

$$\boxed{\vec\tau_{net}=\frac{d\vec L}{dt}.}$$

For constant $I$ this reduces to $\tau=I\alpha$, but the general form also holds if $I$ changes.

### Conservation of angular momentum
If $\vec\tau_{net}=0$, then $\vec L$ is constant: $I_1\omega_1=I_2\omega_2$. This holds for internal rearrangements. A figure skater pulls in her arms, reducing $I$; $\omega$ increases. A diver tucks to somersault faster. A cat twists in mid-air. Note that kinetic energy is *not* conserved: $K=L^2/2I$ rises as $I$ drops, the extra energy being work done by the skater's muscles.

**Collisions.** When a rotating object is struck, or two objects couple (a person jumping onto a turntable), angular momentum about the axis is conserved even if energy is not. A particle of mass $m$ moving with speed $v$ and perpendicular distance $b$ from the axis has $L=mvb$ about the axis, even though it does not move in a circle.

**Kepler's second law** ([Chapter 12](012-gravitation.md)) is angular-momentum conservation under a central force: the force on a planet gives no torque about the Sun.

## 8. Gyroscope and Precession
A spinning wheel has angular momentum $\vec L=I\omega\hat s$ along its spin axis. Suppose the axle is supported at one end (the pivot) and the wheel is at a distance $r$ from it, so the weight $M g$ gives a horizontal torque $\tau=Mgr$ about the pivot, perpendicular to $\vec L$ (and to the vertical).

![Gyroscope precession](assets/ch010-gyroscope.svg)

From $d\vec L=\vec\tau\,dt$, the change in $\vec L$ is *perpendicular* to $\vec L$. The magnitude of $\vec L$ is unchanged; only its direction rotates, in the horizontal plane. The axle therefore does not fall but sweeps round horizontally: **precession**. In a time $dt$, the angle swept is $d\phi=dL/L=\tau\,dt/L$:

$$\boxed{\Omega=\frac{d\phi}{dt}=\frac{\tau}{L}=\frac{Mgr}{I\omega}.}$$

Faster spin gives *slower* precession. This is valid when $\omega\gg\Omega$. The same physics explains the stability of a spinning top, the bicycle's self-steering, gyrocompasses, and the 26 000-year precession of the Earth's axis caused by the torque from the Sun and Moon on the equatorial bulge.

---

## Worked Examples

### Example 1 — Constant angular acceleration

**Given:**
- Starts from rest, $\alpha = 4.0$ rad/s²
- $t = 5.0$ s

**Find:**
- $\omega$
- angle turned
- number of revolutions

**Solution:**

**Step 1 — Final angular velocity.**

$$\omega = \alpha t = 4.0\times5.0 = 20\ \text{rad/s}$$

**Step 2 — Angle turned.** Starting from rest, $\omega_0 = 0$.

$$\theta = \tfrac12\alpha t^2 = \tfrac12(4.0)(5.0)^2 = 50\ \text{rad}$$

**Step 3 — Revolutions.**

$$N = \frac{50}{2\pi} = 7.96\ \text{rev}$$

**Check:** $\theta = \tfrac12\omega t = \tfrac12(20)(5.0) = 50$ rad ✓

**Answer:** $\omega = 20$ rad/s, $\theta = 50$ rad $= 7.96$ rev.

### Example 2 — Wheel slowing

**Given:**
- $120$ rpm initially, brought to rest
- Turns through $8.0$ revolutions

**Find:**
- $\alpha$
- time $t$

**Solution:**

**Step 1 — Convert to SI.**

$$\omega_0 = 120\times\frac{2\pi}{60} = 12.57\ \text{rad/s}$$

$$\Delta\theta = 8.0\times2\pi = 50.27\ \text{rad}$$

**Step 2 — Angular acceleration.** Use $\omega^2 = \omega_0^2 + 2\alpha\Delta\theta$ with $\omega = 0$.

$$\alpha = -\frac{\omega_0^2}{2\Delta\theta} = -\frac{(12.57)^2}{2\times50.27} = -1.57\ \text{rad/s}^2$$

**Step 3 — Time to stop.**

$$t = \frac{\omega_0}{|\alpha|} = \frac{12.57}{1.57} = 8.0\ \text{s}$$

**Check:** $\Delta\theta = \tfrac12\omega_0t = \tfrac12(12.57)(8.0) = 50.3$ rad ✓

**Answer:** $\alpha = -1.57$ rad/s², $t = 8.0$ s.

### Example 3 — Torque from an oblique force

**Given:**
- Wrench length $r = 0.25$ m
- $F = 80$ N at $60^\circ$ to the handle

**Find:** the torque $\tau$.

**Solution:**

**Step 1 — Use $\tau = rF\sin\theta$.** Only the component perpendicular to the handle produces torque.

$$\tau = rF\sin\theta = 0.25\times80\times\sin60^\circ = 17.3\ \text{N·m}$$

**Check:** $F_\perp = 80\sin60^\circ = 69.3$ N, and $0.25\times69.3 = 17.3$ N·m ✓

**Answer:** $\tau = 17.3$ N·m.

### Example 4 — Atwood machine with a massive pulley

**Given:**
- $m_1 = 5.0$ kg, $m_2 = 3.0$ kg
- Uniform disc pulley $M = 2.0$ kg, $R = 0.10$ m
- The string does not slip

**Find:**
- acceleration $a$
- tensions $T_1$, $T_2$

**Solution:**

**Step 1 — Newton's second law for each mass.** Take $m_1$ moving down.

$$m_1g - T_1 = m_1a$$

$$T_2 - m_2g = m_2a$$

**Step 2 — Rotation of the pulley.** The net torque equals $I\alpha$ with $\alpha = a/R$.

$$(T_1-T_2)R = \tfrac12MR^2\cdot\frac aR\quad\Rightarrow\quad T_1 - T_2 = \tfrac12Ma$$

**Step 3 — Add the three equations.**

$$(m_1-m_2)g = \left(m_1+m_2+\tfrac12M\right)a$$

$$a = \frac{2.0\times9.8}{5+3+1} = 2.18\ \text{m/s}^2$$

**Step 4 — Tensions.**

$$T_1 = 5.0(9.8-2.18) = 38.1\ \text{N}$$

$$T_2 = 3.0(9.8+2.18) = 35.9\ \text{N}$$

**Check:**
- $T_1 - T_2 = 2.2$ N and $\tfrac12Ma = \tfrac12(2.0)(2.18) = 2.18$ N ✓
- With a massless pulley $a$ would be $2.45$ m/s², larger, as expected ✓

**Answer:** $a = 2.18$ m/s², $T_1 = 38.1$ N, $T_2 = 35.9$ N.

### Example 5 — Moment of inertia checks

**Given:**
- (a) Rod, $1.2$ kg, $0.80$ m, axis at one end
- (b) Disc, $3.0$ kg, $0.20$ m radius, axis through its centre
- (c) Solid sphere, $5.0$ kg, $0.10$ m radius, axis through a diameter and axis along a tangent

**Find:** $I$ in each case.

**Solution:**

**Step 1 — (a) Rod about its end.**

$$I = \tfrac13ML^2 = \tfrac13(1.2)(0.80)^2 = 0.256\ \text{kg·m}^2$$

**Step 2 — (b) Disc about its axis.**

$$I = \tfrac12MR^2 = \tfrac12(3.0)(0.20)^2 = 0.060\ \text{kg·m}^2$$

**Step 3 — (c) Sphere about a diameter.**

$$I_{cm} = \tfrac25MR^2 = \tfrac25(5.0)(0.10)^2 = 0.020\ \text{kg·m}^2$$

**Step 4 — (c) Sphere about a tangent.** Use the parallel-axis theorem with $d = R$.

$$I = I_{cm} + MR^2 = 0.020 + 5.0(0.010) = 0.070\ \text{kg·m}^2$$

**Check:** $\tfrac25MR^2 + MR^2 = \tfrac75MR^2 = \tfrac75(5.0)(0.010) = 0.070$ ✓

**Answer:** (a) $0.256$ kg·m², (b) $0.060$ kg·m², (c) $0.020$ kg·m² (diameter) and $0.070$ kg·m² (tangent).

### Example 6 — I of a rod with non-uniform density (calculus)

**Given:** Rod of length $L$ with $\lambda = kx$ ($x$ measured from the pivot end).

**Find:** $I$ about the end where $x = 0$, in terms of $M$ and $L$.

**Solution:**

**Step 1 — Total mass.**

$$M = \int_0^Lkx\,dx = \tfrac12kL^2$$

**Step 2 — Moment of inertia.**

$$I = \int_0^Lx^2\,(kx\,dx) = \tfrac14kL^4$$

**Step 3 — Express in terms of $M$.** Substitute $k = 2M/L^2$.

$$I = \tfrac14\cdot\frac{2M}{L^2}L^4 = \tfrac12ML^2$$

**Check:** This is larger than $\tfrac13ML^2$ for a uniform rod, because more mass lies far from the axis ✓

**Answer:** $I = \tfrac12ML^2$.

### Example 7 — Parallel-axis: disc with an off-centre axis

**Given:**
- Uniform disc $M = 2.0$ kg, $R = 0.30$ m
- Axis perpendicular to the disc, through the rim

**Find:** $I$.

**Solution:**

**Step 1 — Apply the parallel-axis theorem with $d = R$.**

$$I = I_{cm} + MR^2 = \tfrac12MR^2 + MR^2 = \tfrac32MR^2$$

**Step 2 — Substitute.**

$$I = \tfrac32(2.0)(0.30)^2 = 0.27\ \text{kg·m}^2$$

**Check:** $I$ is three times the centre-axis value $0.090$ kg·m² ✓

**Answer:** $I = 0.27$ kg·m².

### Example 8 — Rolling down an incline

**Given:**
- Solid cylinder, $c = \tfrac12$, incline $\theta = 30^\circ$
- Rolling without slipping
- Compare with a solid sphere, $c = \tfrac25$

**Find:**
- acceleration $a$
- friction required
- minimum $\mu_s$

**Solution:**

**Step 1 — Cylinder acceleration.**

$$a = \frac{g\sin\theta}{1+c} = \frac{9.8\times0.5}{1.5} = 3.27\ \text{m/s}^2$$

**Step 2 — Friction force (per unit mass).**

$$f = \frac{c}{1+c}Mg\sin\theta = \tfrac13Mg\sin\theta = 1.63M\ \text{N}$$

**Step 3 — Minimum static friction coefficient.**

$$\mu_s \ge \frac{c}{1+c}\tan\theta = \tfrac13\tan30^\circ = 0.192$$

**Step 4 — Solid sphere for comparison.**

$$a = \frac{4.9}{1.4} = 3.50\ \text{m/s}^2$$

$$\mu_s \ge \tfrac27\tan30^\circ = 0.165$$

**Check:** A frictionless sliding block has $a = g\sin\theta = 4.9$ m/s², larger than both, since nothing goes into spin ✓

**Answer:** Cylinder: $a = 3.27$ m/s², $f = \tfrac13Mg\sin\theta$, $\mu_s \ge 0.192$. Sphere: $a = 3.50$ m/s², $\mu_s \ge 0.165$ (the sphere is faster).

### Example 9 — Race to the bottom

**Given:**
- Solid sphere, solid disc and hoop, equal radii
- Start from rest at height $h = 2.0$ m

**Find:** the speed of each at the bottom.

**Solution:**

**Step 1 — Energy conservation.** Potential energy becomes translational plus rotational kinetic energy.

$$v = \sqrt{\frac{2gh}{1+c}},\qquad 2gh = 39.2\ \text{m}^2/\text{s}^2$$

**Step 2 — Solid sphere ($c = 0.4$).**

$$v = \sqrt{39.2/1.4} = 5.29\ \text{m/s}$$

**Step 3 — Solid disc ($c = 0.5$).**

$$v = \sqrt{39.2/1.5} = 5.11\ \text{m/s}$$

**Step 4 — Hoop ($c = 1$).**

$$v = \sqrt{39.2/2} = 4.43\ \text{m/s}$$

**Check:** A frictionless block would reach $\sqrt{39.2} = 6.26$ m/s, faster than all three ✓

**Answer:** Sphere $5.29$ m/s, disc $5.11$ m/s, hoop $4.43$ m/s.

### Example 10 — Loop-the-loop with a rolling sphere

**Given:**
- Solid sphere ($r\ll R$)
- Loop radius $R = 0.50$ m

**Find:**
- minimum starting height $h$
- comparison with a sliding block

**Solution:**

**Step 1 — Condition at the top.** The sphere just stays on the track.

$$v_{top}^2 = gR = 4.9\ \text{m}^2/\text{s}^2$$

**Step 2 — Energy conservation.** Rolling kinetic energy is $0.7\,mv^2$.

$$mgh = 2mgR + 0.7\,mv_{top}^2 = 2.7\,mgR$$

**Step 3 — Starting height.**

$$h = 2.7R = 2.7\times0.50 = 1.35\ \text{m}$$

**Step 4 — Sliding block for comparison.**

$$h = 2.5R = 1.25\ \text{m}$$

**Check:** $mgh = m(9.8)(1.35) = 13.2m$ J and $2mgR + 0.7mv^2 = 9.8m + 3.43m = 13.2m$ J ✓

**Answer:** $h = 1.35$ m for the rolling sphere, versus $1.25$ m for a sliding block.

### Example 11 — Skater

**Given:**
- $I_1 = 3.0$ kg·m², $1.0$ rev/s
- $I_2 = 1.0$ kg·m² after pulling in her arms

**Find:**
- new $\omega$
- change in kinetic energy

**Solution:**

**Step 1 — Initial angular velocity.**

$$\omega_1 = 2\pi\ \text{rad/s}$$

**Step 2 — Conserve angular momentum.**

$$\omega_2 = \frac{I_1\omega_1}{I_2} = 3(2\pi) = 18.85\ \text{rad/s} = 3.0\ \text{rev/s}$$

**Step 3 — Kinetic energies.**

$$K_1 = \tfrac12(3.0)(6.28)^2 = 59.2\ \text{J}$$

$$K_2 = \tfrac12(1.0)(18.85)^2 = 177.7\ \text{J}$$

**Step 4 — Work done by the skater.**

$$\Delta K = 177.7 - 59.2 \approx 118\ \text{J}$$

**Check:** $K$ rises by a factor $3$, matching $K = L^2/2I$ with $I$ down by $3$ ✓

**Answer:** $\omega_2 = 18.85$ rad/s ($3.0$ rev/s); the skater does $118$ J of work.

### Example 12 — Person stepping on a turntable

**Given:**
- Turntable $I = 120$ kg·m², $\omega = 2.0$ rad/s
- Person $m = 40$ kg steps on at $r = 2.0$ m, initially at rest

**Find:**
- new $\omega$
- energy lost

**Solution:**

**Step 1 — New moment of inertia.**

$$I' = 120 + 40(2.0)^2 = 280\ \text{kg·m}^2$$

**Step 2 — Conserve angular momentum.**

$$\omega' = \frac{120\times2.0}{280} = 0.857\ \text{rad/s}$$

**Step 3 — Kinetic energies.**

$$K_i = \tfrac12(120)(2.0)^2 = 240\ \text{J}$$

$$K_f = \tfrac12(280)(0.857)^2 = 103\ \text{J}$$

**Step 4 — Energy lost.**

$$\Delta K = 240 - 103 = 137\ \text{J}\ \text{(friction)}$$

**Check:** The fraction retained is $120/280 = 0.43$, and $103/240 = 0.43$ ✓

**Answer:** $\omega' = 0.857$ rad/s; $137$ J is lost.

### Example 13 — Bullet into a pivoted rod

**Given:**
- Uniform rod $M = 2.0$ kg, $L = 1.0$ m, frictionless pivot at the top
- Bullet $m = 0.020$ kg at $300$ m/s hits the lower end and embeds

**Find:** $\omega$ just after impact.

**Solution:**

**Step 1 — Moment of inertia of the system about the pivot.**

$$I = \tfrac13ML^2 + mL^2 = 0.667 + 0.020 = 0.687\ \text{kg·m}^2$$

**Step 2 — Conserve angular momentum about the pivot.**

$$mvL = I\omega$$

$$\omega = \frac{0.020\times300\times1.0}{0.687} = 8.74\ \text{rad/s}$$

**Check:** $K = \tfrac12I\omega^2 = 26.2$ J, a tiny fraction of the bullet's $900$ J (the rest goes to heat and deformation) ✓

**Answer:** $\omega = 8.74$ rad/s.

### Example 14 — Gyroscope precession

**Given:**
- $M = 0.50$ kg, $I = 2.0\times10^{-3}$ kg·m²
- Spin $3000$ rpm
- CM is $r = 0.10$ m from the pivot

**Find:** the precession rate $\Omega$.

**Solution:**

**Step 1 — Spin rate in rad/s.**

$$\omega = 3000\times\frac{2\pi}{60} = 314\ \text{rad/s}$$

**Step 2 — Precession rate.**

$$\Omega = \frac{Mgr}{I\omega} = \frac{0.50\times9.8\times0.10}{(2.0\times10^{-3})(314)} = \frac{0.49}{0.628} = 0.78\ \text{rad/s}$$

**Check:** $\omega\gg\Omega$ ✓, and the period is $2\pi/0.78 = 8.1$ s.

**Answer:** $\Omega = 0.78$ rad/s (one precession in $8.1$ s).

### Example 15 — Motor power

**Given:**
- $\tau = 50$ N·m
- $1500$ rpm

**Find:** the power $P$.

**Solution:**

**Step 1 — Angular velocity.**

$$\omega = 1500\times\frac{2\pi}{60} = 157\ \text{rad/s}$$

**Step 2 — Power.**

$$P = \tau\omega = 50\times157 = 7.85\times10^3\ \text{W}$$

**Check:** $7.85\times10^3$ W $\approx 7.9$ kW ✓

**Answer:** $P = 7.9$ kW.

---

## Common Mistakes
- Using degrees or rpm in $v=\omega r$, $K=\tfrac12I\omega^2$ or $s=r\theta$; convert to radians and rad/s first.
- Using $\sin\theta$ instead of the correct angle between $\vec r$ and $\vec F$, or using the full force instead of the perpendicular component.
- Using $I$ about the wrong axis: a table value is valid *only* for the stated axis. Use the parallel-axis theorem to shift, and only from the CM axis.
- Applying the perpendicular-axis theorem to a three-dimensional body (it holds only for flat laminae).
- Forgetting the pulley's inertia ($T_1\ne T_2$ when the pulley has mass).
- Saying that friction "does work" in rolling without slipping, or that rolling bodies lose energy to friction. Static friction does no work, and $K=\tfrac12Mv^2+\tfrac12I\omega^2$.
- Taking $v=\omega R$ for a wheel that *slips* (skidding or spinning).
- Conserving angular momentum about an axis when there is an external torque about it (e.g., a pivot force whose line does not pass through the chosen axis; choose the axis through the pivot).
- Assuming that kinetic energy is conserved when angular momentum is (skater, turntable).
- Thinking that a gyroscope "defies gravity": gravity still gives a torque, which makes $\vec L$ turn.

---

## Practice Sets

### Level A — Basic
1. Convert $120$ rpm to rad/s.
2. A wheel accelerates uniformly from rest to $30$ rad/s in $6.0$ s. Find $\alpha$ and the angle turned.
3. A wheel of radius $0.35$ m spins at $20$ rad/s. Find the speed and centripetal acceleration of a point on its rim.
4. A $30$ N force acts perpendicular to a lever arm $0.40$ m long. Find the torque.
5. Masses of $2.0$ kg and $3.0$ kg are at $0.50$ m and $1.0$ m from an axis. Find $I$.
6. Find $I$ of a $4.0$ kg disc of radius $0.25$ m about its axis.
7. A torque of $10$ N·m acts on a body with $I=2.5$ kg·m². Find $\alpha$.
8. Find the kinetic energy of the disc in problem 6 when $\omega=10$ rad/s.
9. Find the angular momentum of the disc in problem 6 at $10$ rad/s.
10. A $2.0$ kg hoop of radius $0.50$ m spins at $8.0$ rad/s. Find $K$.
11. Find $I$ for a $3.0$ kg rod, $2.0$ m long, about one end.
12. A wheel of radius $0.30$ m rolls without slipping at $6.0$ m/s. Find $\omega$.

### Level B — Standard
1. In an Atwood machine, $m_1=4.0$ kg and $m_2=2.0$ kg hang over a $2.0$ kg disc pulley. Find $a$.
2. A solid cylinder rolls down a $37^\circ$ incline ($\sin37^\circ=0.60$). Find $a$.
3. A solid sphere is released from rest at a height of $1.5$ m and rolls down without slipping. Find its speed at the bottom.
4. A skater has $I=2.4$ kg·m² and spins at $1.5$ rev/s. After pulling in her arms $I=0.80$ kg·m². Find the new rate.
5. A uniform rod of mass $0.90$ kg and length $1.2$ m, pivoted at one end, is released from horizontal. Find $\omega$ and the tip speed at the lowest point.
6. Find $I$ of a $2.0$ kg ring of radius $0.40$ m about an axis through the rim perpendicular to its plane.
7. A flywheel with $I=5.0$ kg·m² turning at $300$ rpm is stopped in $10$ s by a constant braking torque. Find the torque.
8. A merry-go-round ($I=200$ kg·m², $1.5$ rad/s) receives a $25$ kg child who jumps on at $r=2.0$ m (initially at rest). Find the new $\omega$.
9. A $2.0$ kg solid cylinder rolls at $3.0$ m/s on level ground. Find the translational, rotational and total kinetic energy.
10. Compare $a$ for a hoop and a disc rolling down a $30^\circ$ incline.
11. A door ($15$ kg, $0.90$ m wide) is pushed at its free edge by a $20$ N force perpendicular to it. Treat it as a uniform rod about its hinge. Find $\alpha$.
12. A motor delivers $40$ N·m at $1200$ rpm. Find the power.

### Level C — Challenge
1. Show by integration that a thin spherical shell has $I=\tfrac23MR^2$ about a diameter.
2. Prove the perpendicular-axis theorem and deduce $I_{diam}$ for a disc and for a ring.
3. A uniform cylinder rolls without slipping down an incline. Show that $f=\tfrac13Mg\sin\theta$, and that the required condition is $\mu_s\ge\tfrac13\tan\theta$.
4. A uniform rod of mass $M$ and length $L$ is released from horizontal while pivoted at one end. Find the initial angular acceleration, the initial acceleration of the CM, and the vertical force exerted by the pivot at that instant.
5. Show that a solid *cylinder* of small radius needs $h=2.75R$ to loop a loop of radius $R$, and a thin hoop $h=3R$. Why does the hoop need a higher start?
6. A bowling ball (solid sphere, $v_0=7.0$ m/s) is thrown without spin onto a lane. It slides, then rolls. Find the final speed. (Use $\mu_k$ friction and angular-momentum conservation about the contact line.)
7. A star of radius $7.0\times10^8$ m rotates with period $25$ days. It collapses into a uniform sphere of radius $1.0\times10^4$ m. Find the new period (assume conservation of angular momentum and no mass loss).
8. For Example 13 but with a $100$ m/s bullet, find the maximum angle through which the rod swings.

---

## Chapter Summary
- Rotation about a fixed axis: $\omega=d\theta/dt$, $\alpha=d\omega/dt$; $v=\omega r$, $a_t=\alpha r$, $a_c=\omega^2r$; the constant-$\alpha$ equations mirror those of linear motion.
- Torque $\vec\tau=\vec r\times\vec F$, $\tau=rF\sin\theta$; $\tau_{net}=I\alpha$ with $I=\int r^2\,dm$.
- $I$: ring $MR^2$, disc $\tfrac12MR^2$, solid sphere $\tfrac25MR^2$, shell $\tfrac23MR^2$, rod $\tfrac1{12}ML^2$ (centre) or $\tfrac13ML^2$ (end).
- Parallel axis $I=I_{cm}+Md^2$; perpendicular axis (laminae) $I_z=I_x+I_y$.
- $K_{rot}=\tfrac12I\omega^2$, $W=\int\tau\,d\theta$, $P=\tau\omega$.
- Rolling without slipping: $v=\omega R$, $K=\tfrac12Mv^2(1+c)$, $a=g\sin\theta/(1+c)$; a rolling solid sphere needs $h=2.7R$ for a loop.
- $\vec L=I\vec\omega$, $\vec\tau=d\vec L/dt$; conserved when $\tau_{net}=0$.
- Gyroscope: $\Omega=Mgr/(I\omega)$, directed perpendicular to both the spin and the torque.

## Formula Sheet
| Quantity | Equation | Symbols |
|---|---|---|
| Angular velocity/acceleration | $\omega=d\theta/dt$, $\alpha=d\omega/dt$ | rad/s, rad/s² |
| Constant $\alpha$ | $\omega=\omega_0+\alpha t$; $\theta=\omega_0t+\tfrac12\alpha t^2$; $\omega^2=\omega_0^2+2\alpha\theta$ | |
| Linear link | $v=\omega r$; $a_t=\alpha r$; $a_c=\omega^2r$ | |
| Torque | $\vec\tau=\vec r\times\vec F$; $\tau=rF\sin\theta$ | N·m |
| Rotational 2nd law | $\tau_{net}=I\alpha$ | |
| Moment of inertia | $I=\sum m_ir_i^2=\int r^2dm$ | kg·m² |
| Parallel axis | $I=I_{cm}+Md^2$ | |
| Perpendicular axis | $I_z=I_x+I_y$ | flat bodies |
| Rotational KE | $K=\tfrac12I\omega^2$ | |
| Work, power | $W=\int\tau d\theta$; $P=\tau\omega$ | |
| Rolling | $v=\omega R$; $K=\tfrac12Mv^2+\tfrac12I\omega^2$ | |
| Incline, rolling | $a=\dfrac{g\sin\theta}{1+I/MR^2}$ | |
| Angular momentum | $L=I\omega$; $\vec\tau=d\vec L/dt$ | |
| Conservation | $I_1\omega_1=I_2\omega_2$ | $\tau_{net}=0$ |
| Precession | $\Omega=\dfrac{Mgr}{I\omega}$ | $\omega\gg\Omega$ |

## Answer Key

**Level A**
- **A1.** $12.6$ rad/s
- **A2.** $\alpha = 5.0$ rad/s², $\theta = \tfrac12(5.0)(36) = 90$ rad
- **A3.** $v = 7.0$ m/s, $a_c = 140$ m/s²
- **A4.** $12$ N·m
- **A5.** $2.0(0.25)+3.0(1.0) = 3.5$ kg·m²
- **A6.** $0.125$ kg·m²
- **A7.** $4.0$ rad/s²
- **A8.** $6.25$ J
- **A9.** $1.25$ kg·m²/s
- **A10.** $I = 0.50$ kg·m², $K = 16$ J
- **A11.** $\tfrac13(3.0)(4.0) = 4.0$ kg·m²
- **A12.** $20$ rad/s

**Level B**
- **B1.** $a = \dfrac{(4-2)(9.8)}{4+2+1} = 2.8$ m/s²
- **B2.** $a = \tfrac23g\sin\theta = \tfrac23(9.8)(0.60) = 3.92$ m/s²
- **B3.** $v = \sqrt{2(9.8)(1.5)/1.4} = 4.58$ m/s
- **B4.** $1.5\times2.4/0.80 = 4.5$ rev/s
- **B5.** $\omega = 4.95$ rad/s, $v = \omega L = 5.94$ m/s
  - Energy: $\tfrac12\left(\tfrac13ML^2\right)\omega^2 = Mg\tfrac L2$
  - So $\omega = \sqrt{3g/L}$
- **B6.** $I = MR^2+MR^2 = 2MR^2 = 0.64$ kg·m²
- **B7.** $\tau = I\alpha = 15.7$ N·m
  - $\omega_0 = 31.4$ rad/s
  - $\alpha = 3.14$ rad/s²
- **B8.** $\omega' = 1.0$ rad/s
  - $I' = 200+25(4) = 300$ kg·m²
- **B9.** $K_{trans} = 9.0$ J, $K_{rot} = 4.5$ J, total $13.5$ J
  - $K_{trans} = \tfrac12(2.0)(9.0)$
  - $K_{rot} = \tfrac12\left(\tfrac12MR^2\right)(v/R)^2 = \tfrac14Mv^2$
- **B10.** Hoop: $\tfrac12g\sin\theta = 2.45$ m/s²; disc: $3.27$ m/s²
- **B11.** $\alpha = 4.44$ rad/s²
  - $I = \tfrac13(15)(0.81) = 4.05$ kg·m²
  - $\tau = 20\times0.90 = 18$ N·m
- **B12.** $\omega = 126$ rad/s, $P = 5.03\times10^3$ W

**Level C**
- **C1.** $I = \tfrac23MR^2$
  - Slice into rings at polar angle $\theta$: $dm = \sigma2\pi R^2\sin\theta\,d\theta$, at distance $R\sin\theta$ from the axis.
  - $I = \sigma2\pi R^4\int_0^\pi\sin^3\theta\,d\theta = \sigma2\pi R^4\cdot\tfrac43$
  - $= \tfrac23(4\pi R^2\sigma)R^2 = \tfrac23MR^2$
- **C2.** Disc $I_{diam} = \tfrac14MR^2$; ring $I_{diam} = \tfrac12MR^2$
  - $I_z = I_x+I_y$ (proved in Section 4).
  - By symmetry $I_x = I_y = \tfrac12I_z$.
- **C3.** $f = \tfrac13Mg\sin\theta$ and $\mu_s \ge \tfrac13\tan\theta$
  - $f = cMa$ with $c = \tfrac12$
  - $a = \tfrac23g\sin\theta$
  - $f \le \mu_sMg\cos\theta$
- **C4.** $\alpha = \dfrac{3g}{2L}$, $a_{cm} = \dfrac{3g}{4}$ downward, pivot force $N = \dfrac{Mg}{4}$ upward
  - $\alpha = \dfrac{Mg(L/2)}{ML^2/3}$
  - $a_{cm} = \alpha\dfrac L2$
  - $Mg - N = Ma_{cm}$
- **C5.** Cylinder $h = 2.75R$; hoop $h = 3R$
  - At the top, $v^2 = gR$.
  - Cylinder: $K = \tfrac34mv^2$, so $mgh = 2mgR+\tfrac34mgR$.
  - Hoop: $K = mv^2$.
  - The hoop locks more of its energy into rotation, so it needs a higher start.
- **C6.** $v = \tfrac57v_0 = 5.0$ m/s
  - Conserve angular momentum about the contact line: $mv_0R = mvR+\tfrac25mR^2(v/R)$
  - So $v_0 = \tfrac75v$.
- **C7.** $T_2 = 4.4\times10^{-4}$ s (about $0.44$ ms)
  - $T_2 = T_1(R_2/R_1)^2$
  - $= 25\times86400\times(1.0\times10^4/7.0\times10^8)^2$
- **C8.** $\phi = 44.9^\circ$
  - $\omega = mvL/I = 2.91$ rad/s
  - $K = 2.91$ J
  - $\left(Mg\tfrac L2+mgL\right)(1-\cos\phi) = K$
  - $1-\cos\phi = 2.91/9.996 = 0.291$, so $\cos\phi = 0.709$
