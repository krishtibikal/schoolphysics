# Chapter 12 — Gravitation and Orbital Motion
*Grade 11*

## Learning Goals
By the end of this chapter you will be able to:
- State Newton's law of universal gravitation and use it for point masses and spherical bodies.
- Explain how the acceleration due to gravity varies with height, depth and latitude, including the effect of Earth's rotation.
- Define gravitational field strength and gravitational potential, and relate them by $g=-dV/dr$.
- Prove the shell theorem and use it to find the field and potential inside and outside spherical bodies.
- Derive and apply escape speed, orbital speed, orbital period and the energy of a satellite, including binding energy.
- State Kepler's three laws, derive the second from angular momentum conservation and the third for circular and elliptical orbits.
- Analyse geostationary orbits, orbit transfers (Hohmann), and the effect of drag on a satellite.
- Use the vis-viva equation for elliptical orbits and solve two-body problems with a common centre of mass.

## Key Terms
**universal gravitation**, **gravitational constant $G$**, **gravitational field**, **gravitational potential**, **potential energy**, **shell theorem**, **escape speed**, **orbital speed**, **binding energy**, **Kepler's laws**, **semi-major axis**, **perihelion / aphelion**, **areal velocity**, **geostationary orbit**, **polar orbit**, **vis-viva equation**, **Hohmann transfer**, **weightlessness**, **barycentre**, **Schwarzschild radius**.

---

## 1. The Law of Universal Gravitation

### 1.1 From apple to Moon
Newton's great insight was that the force that makes an apple fall is the same one that keeps the Moon in orbit. The Moon is about $60R_E$ from Earth's centre. If gravity falls off as $1/r^2$, its acceleration there should be $g/60^2=9.8/3600=2.7\times10^{-3}$ m/s². The Moon's centripetal acceleration is $4\pi^2r/T^2=4\pi^2(3.84\times10^8)/(2.36\times10^6)^2=2.72\times10^{-3}$ m/s². The two numbers agree, and the inverse-square law was confirmed.

### 1.2 Statement
Every two point masses attract each other along the line joining them with a force

$$F=\frac{Gm_1m_2}{r^2},\qquad G=6.674\times10^{-11}\ \text{N·m²/kg²}$$

In vector form, the force on $m_1$ due to $m_2$ is $\vec F_{12}=+\dfrac{Gm_1m_2}{r^2}\hat r_{12}$, where $\hat r_{12}$ is the unit vector pointing from $m_1$ **toward** $m_2$: the force on each body always points toward the other.

Properties:
- The forces are a Newton's-third-law pair: equal in magnitude, opposite in direction, on different bodies.
- They are central and conservative, so a potential energy exists.
- They are extremely weak: two 1 kg masses 1 m apart attract with only $6.7\times10^{-11}$ N. Gravity matters only when one of the masses is astronomical.
- The force on one mass due to many is the vector sum (superposition).
- The "mass" here is the *gravitational* mass. It equals the *inertial* mass to extremely high precision (Eötvös experiments to $10^{-13}$), which is why all bodies fall with the same acceleration; this equivalence is the starting point of general relativity.

### 1.3 Measuring $G$: the Cavendish experiment
Two small lead spheres on a light horizontal rod hang from a fine torsion fibre; two large lead spheres are brought close. The gravitational attraction twists the fibre through a tiny angle, measured with a light beam. Since the torsion constant is known from the oscillation period, $G$ follows. The experiment (1798) also "weighed the Earth": once $G$ is known, $g=GM_E/R_E^2$ gives $M_E=gR_E^2/G=5.97\times10^{24}$ kg.

### 1.4 Spheres act as point masses
Newton showed (Section 4) that a spherically symmetric body attracts outside bodies as if all its mass were at its centre. We use this constantly: Earth, Sun and planets act as point masses.

## 2. Acceleration Due to Gravity

### 2.1 At the surface
At Earth's surface, equating weight to the gravitational force,

$$mg=\frac{GM_EM}{R_E^2}\;\Rightarrow\;g=\frac{GM_E}{R_E^2}=\frac{(6.674\times10^{-11})(5.97\times10^{24})}{(6.371\times10^6)^2}=9.82\ \text{m/s}^2.$$

Using the mean density $\rho$ of Earth, $M=\tfrac43\pi R^3\rho$ and $g=\tfrac43\pi G\rho R$. So for a given density, $g$ is proportional to the planet's radius. (The measured $g$ is 9.8 m/s² since Earth rotates and is not a perfect sphere.)

### 2.2 Variation with height
At a height $h$ above the surface, $r=R+h$:
$$g_h=\frac{GM}{(R+h)^2}=g\left(1+\frac hR\right)^{-2}.$$
For $h\ll R$, the binomial expansion gives $g_h\approx g\left(1-\dfrac{2h}{R}\right)$. At $h=R$, $g_h=g/4$; at the ISS altitude, $g$ is still 89% of its surface value: astronauts are weightless because they are in free fall, not because gravity is absent.

### 2.3 Variation with depth
Inside a uniform solid sphere, the shell theorem tells us that only the mass at smaller radius counts. At depth $d$ the radius is $r=R-d$ and the enclosed mass is $M(r/R)^3$, so
$$g_d=\frac{GM(r/R)^3}{r^2}=\frac{GMr}{R^3}=g\left(1-\frac dR\right).$$
So $g$ falls linearly to zero at the centre. (Real Earth is denser at its core, so $g$ actually rises slightly to about 10.7 m/s² at the core–mantle boundary before falling.) Figure 1 shows both regions.

![Field strength inside and outside a uniform sphere](assets/ch012-g-profile.svg)

*Figure 1. $g$ rises linearly inside a uniform sphere, peaks at the surface, and falls as $1/r^2$ outside.*

### 2.4 Variation with latitude: rotation and shape
Two effects make $g$ latitude dependent.

**Rotation.** A body at latitude $\lambda$ moves in a circle of radius $R\cos\lambda$ at angular velocity $\omega=2\pi/T=7.29\times10^{-5}$ rad/s. A centripetal acceleration $\omega^2R\cos\lambda$ toward the axis is required. Its component along the line to Earth's centre is $\omega^2R\cos^2\lambda$. The effective (apparent) gravitational acceleration is

$$g'\approx g-\omega^2R\cos^2\lambda.$$

At the equator, $\omega^2R=0.0339$ m/s² (0.35% of $g$); at the poles, it is 0. Note that a spring balance shows $mg'$, while a free-falling body has acceleration $g'$ as well.

**Shape.** Rotation also flattens Earth into an oblate spheroid: the equatorial radius (6378 km) exceeds the polar one (6357 km) by 21 km. Poles are closer to the centre, which adds a further 0.017 m/s². Hence $g\approx9.780$ m/s² at the equator and 9.832 m/s² at the poles. If Earth spun about 17 times faster ($T\approx84$ min), objects on the equator would be weightless.

### 2.5 Other worlds
| Body | Mass (kg) | Radius (m) | Surface $g$ (m/s²) | Escape speed (km/s) |
|---|---|---|---|---|
| Earth | $5.97\times10^{24}$ | $6.37\times10^6$ | 9.8 | 11.2 |
| Moon | $7.35\times10^{22}$ | $1.74\times10^6$ | 1.62 | 2.38 |
| Mars | $6.42\times10^{23}$ | $3.39\times10^6$ | 3.7 | 5.0 |
| Jupiter | $1.90\times10^{27}$ | $6.99\times10^7$ | 25.9 | 59.5 |

## 3. Gravitational Field and Potential

### 3.1 Field strength
The **gravitational field strength** at a point is the force per unit mass on a small test mass:
$$\vec g=\frac{\vec F}{m}=-\frac{GM}{r^2}\hat r.$$
Units: N/kg = m/s². Field lines point toward the mass; their spacing shows the strength. Fields add as vectors.

### 3.2 Potential energy
The work done by gravity when a mass $m$ moves from $r_1$ to $r_2$ (radially) is $\int_{r_1}^{r_2}\left(-\frac{GMm}{r^2}\right)dr=GMm\left(\frac1{r_2}-\frac1{r_1}\right)$. Because the force is conservative, we define the potential energy $U$ with $W_{\rm grav}=-\Delta U$. Choosing $U\to0$ at infinity,

$$U(r)=-\frac{GMm}{r}.$$

It is **negative** because gravity is attractive: energy must be supplied to pull the mass out. Near the surface, $U(R+h)-U(R)=GMm\left(\frac1R-\frac1{R+h}\right)=\frac{GMmh}{R(R+h)}\approx mgh$, recovering the familiar $mgh$ for $h\ll R$.

### 3.3 Potential
The **gravitational potential** is potential energy per unit mass:
$$V(r)=\frac Um=-\frac{GM}{r},\qquad g=-\frac{dV}{dr}.$$
Units: J/kg. In three dimensions $\vec g=-\nabla V$. On Earth's surface $V=-GM/R=-6.26\times10^7$ J/kg. The work done by an external agent in moving $m$ between two points slowly is $m\,\Delta V$.

Equipotentials are spheres around a point mass; the field is perpendicular to them everywhere.

## 4. The Shell Theorem
**Claim.** A thin uniform spherical shell of mass $M$ and radius $R$ (a) attracts a particle outside it as if all its mass were at the centre, and (b) exerts no net force on a particle inside it.

**Proof (via the potential).** Place the particle at distance $r$ from the centre. Slice the shell into rings at polar angle $\theta$ measured from the axis through the particle. With surface density $\sigma=M/4\pi R^2$, a ring has mass $dm=\sigma(2\pi R\sin\theta)(R\,d\theta)$ and all its points are at the same distance $s$ from the particle, where
$$s^2=R^2+r^2-2Rr\cos\theta\;\Rightarrow\;s\,ds=Rr\sin\theta\,d\theta.$$
The potential at the particle from this ring is $dV=-G\,dm/s=-G\sigma2\pi R^2\sin\theta\,d\theta/s=-\dfrac{2\pi G\sigma R}{r}\,ds$. Integrating over $s$:

- **Outside** ($r>R$): $s$ runs from $r-R$ to $r+R$, so $\int ds=2R$ and
$$V=-\frac{2\pi G\sigma R}{r}(2R)=-\frac{4\pi R^2\sigma G}{r}=-\frac{GM}{r}.$$
This is the potential of a point mass at the centre; hence so is the field.
- **Inside** ($r<R$): $s$ runs from $R-r$ to $R+r$, so $\int ds=2r$ and
$$V=-\frac{2\pi G\sigma R}{r}(2r)=-\frac{GM}{R}=\text{constant}.$$
A constant potential means zero field: $g=-dV/dr=0$. $\blacksquare$

A solid sphere with spherically symmetric density is a set of nested shells, giving:

| Region | Field $g(r)$ | Potential $V(r)$ |
|---|---|---|
| Outside, $r\ge R$ | $\dfrac{GM}{r^2}$ | $-\dfrac{GM}{r}$ |
| Inside, uniform density, $r\le R$ | $\dfrac{GMr}{R^3}$ | $-\dfrac{GM(3R^2-r^2)}{2R^3}$ |

The potential at the centre of a uniform sphere is $-\tfrac32GM/R$, and the inside formula joins the outside one smoothly at $r=R$. *Check the inside potential:* $-dV/dr=-\dfrac{GM}{2R^3}\cdot2r$ gives the magnitude $GMr/R^3$ ✓ (directed inward).

**A tunnel through Earth.** Inside a uniform Earth, $F=-(GMm/R^3)r$: a linear restoring force, hence simple harmonic motion (Chapter 14) with $\omega^2=GM/R^3=g/R$ and period $T=2\pi\sqrt{R/g}=84.4$ min. Remarkably, the period is the same for *any* straight tunnel (not only through the centre) and equals the period of a satellite skimming the surface.

## 5. Escape Speed, Orbits and Energy

### 5.1 Escape speed
A projectile launched from the surface with speed $v_e$ just reaches infinity with zero speed, total energy $E=0$:
$$\tfrac12mv_e^2-\frac{GMm}{R}=0\;\Rightarrow\;v_e=\sqrt{\frac{2GM}{R}}=\sqrt{2gR}.$$
For Earth, $v_e=\sqrt{2(9.8)(6.37\times10^6)}=1.12\times10^4$ m/s. It does not depend on the mass of the projectile or the direction of launch (ignoring air and obstacles). Escape speed is $\sqrt2$ times the speed of a surface-grazing circular orbit. A gas molecule leaves a planet's atmosphere when its speed exceeds $v_e$; the Moon has none because $v_e$ is low, and Earth lacks hydrogen because light molecules are fast ($v_{\rm rms}\propto1/\sqrt m$).

**General statement.** At distance $r$ the escape speed is $\sqrt{2GM/r}$. If the launch speed is $v_0$, the maximum height is found from $\tfrac12v_0^2-GM/R=-GM/(R+h)$.

**Black holes.** If $R$ is so small that $v_e$ reaches $c$, light cannot escape: $R_s=2GM/c^2$ (the Schwarzschild radius). For the Sun, $R_s=2.95$ km; for Earth, 8.9 mm. (The correct treatment needs general relativity, but the Newtonian estimate gives the right radius.)

### 5.2 Circular orbits
A satellite in a circular orbit of radius $r$ has gravity as its centripetal force:
$$\frac{GMm}{r^2}=\frac{mv^2}{r}\;\Rightarrow\;v=\sqrt{\frac{GM}{r}}.$$
The period is
$$T=\frac{2\pi r}{v}=2\pi\sqrt{\frac{r^3}{GM}},$$
which already contains Kepler's third law $T^2\propto r^3$. Neither depends on the satellite's mass. A larger orbit means a **lower** speed and longer period. A satellite just above the surface has $v=\sqrt{gR}=7.9$ km/s and $T=2\pi\sqrt{R/g}=84.4$ min.

**Weightlessness.** In orbit, gravity supplies the centripetal force; the astronaut and spacecraft fall together, so there is no normal force: *apparent* weightlessness. True weight (gravitational force) remains.

### 5.3 Energy of a circular orbit
$$K=\tfrac12mv^2=\frac{GMm}{2r},\qquad U=-\frac{GMm}{r},\qquad E=K+U=-\frac{GMm}{2r}.$$
So $E=-K=U/2$ (Figure 2). The total energy is negative: the satellite is *bound*.

![Kinetic, potential and total energy of a circular orbit](assets/ch012-orbit-energy.svg)

*Figure 2. $K$, $U$ and $E$ of a satellite as functions of orbital radius.*

**Binding energy.** The energy that must be added to free the satellite is
$$E_b=-E=\frac{GMm}{2r}.$$

**Launch energy.** To place a mass $m$ in a circular orbit of radius $r$, starting from rest on the surface (ignoring rotation), the minimum energy is
$$\Delta E=-\frac{GMm}{2r}+\frac{GMm}{R}=GMm\left(\frac1R-\frac1{2r}\right).$$
For a very low orbit ($r\approx R$), $\Delta E\approx GMm/2R=\tfrac12mgR$, which is entirely the orbital kinetic energy: reaching orbit is mostly a matter of acquiring speed, not height (Example 9).

**Drag paradox.** Air drag removes energy, so $E$ becomes more negative, and $r$ decreases. Since $K=-E$, the kinetic energy and speed *increase* as the satellite spirals inward. Drag makes the satellite speed up.

### 5.4 Satellite types
- **Low Earth orbit** (200–2000 km): $T\approx90$–$127$ min; Earth imaging, ISS.
- **Polar orbit:** passes over both poles; as Earth rotates beneath, the satellite scans the whole planet.
- **Geostationary:** see Section 6.4.
- **Sun-synchronous:** a slightly retrograde polar orbit whose plane precesses once a year, keeping a constant solar angle.

## 6. Kepler's Laws

### 6.1 Statements
Johannes Kepler (c. 1609–1619), analysing Tycho Brahe's data on Mars, found:
1. **Law of orbits.** Each planet moves in an ellipse with the Sun at one focus.
2. **Law of areas.** The line from the Sun to a planet sweeps out equal areas in equal times.
3. **Law of periods.** $T^2\propto a^3$, where $a$ is the semi-major axis.

### 6.2 Second law from angular momentum
The gravitational force is central, so its torque about the Sun is zero and the angular momentum $L=mr^2\dot\theta$ is constant. In a time $dt$ the radius vector sweeps an area $dA=\tfrac12r(r\,d\theta)$, so
$$\frac{dA}{dt}=\tfrac12r^2\dot\theta=\frac{L}{2m}=\text{constant}.$$
Consequence: at perihelion ($r_p$ small) the planet moves fastest, $v_pr_p=v_ar_a$. The law holds for *any* central force, not just inverse-square; the first and third laws are specific to $1/r^2$.

![Ellipse with equal-area sectors](assets/ch012-kepler.svg)

*Figure 3. Kepler's laws: the shaded sectors have equal area and are swept in equal times.*

### 6.3 Third law
**Circular orbit.** From $T=2\pi\sqrt{r^3/GM}$,
$$T^2=\frac{4\pi^2}{GM}r^3.$$
The constant depends only on the central body. For the Sun, $T^2/a^3=2.97\times10^{-19}$ s²/m³, which is 1 yr²/AU³ in solar units.

**Ellipse.** The result holds with $r\to a$. A neat proof: the area of the ellipse is $\pi ab$, swept at the constant rate $L/2m$, so $T=\pi ab\cdot\dfrac{2m}{L}=\dfrac{2\pi mab}{L}$. For an inverse-square force the orbit $r=\ell/(1+e\cos\theta)$ has semi-latus rectum $\ell=b^2/a=L^2/(GMm^2)$. Then
$$T^2=\frac{4\pi^2m^2a^2b^2}{L^2}=\frac{4\pi^2m^2a^3}{L^2}\cdot\frac{L^2}{GMm^2}=\frac{4\pi^2a^3}{GM}\ \checkmark$$

**Two-body correction.** For two comparable masses orbiting their common centre of mass, $T^2=\dfrac{4\pi^2a^3}{G(M_1+M_2)}$ with $a$ the separation (Level C 8).

### 6.4 Geostationary satellites
A satellite that stays above one point on the equator must orbit in the equatorial plane, in the same sense as Earth's rotation, with $T$ equal to the sidereal day, $86\,164$ s. Then
$$r=\left(\frac{GMT^2}{4\pi^2}\right)^{1/3}=\left(\frac{(3.98\times10^{14})(86164)^2}{4\pi^2}\right)^{1/3}=4.22\times10^7\ \text{m}.$$
Altitude $=r-R_E=3.58\times10^7$ m $=35\,800$ km; speed $=2\pi r/T=3.07$ km/s. At that height, a signal takes about 0.12 s to reach the ground: the delay in satellite phone calls. Only one radius works.

### 6.5 Elliptical orbits and vis-viva
For an elliptical orbit of semi-major axis $a$, the total energy is
$$E=-\frac{GMm}{2a}.$$
(Justification: at the apsides $r_p=a(1-e)$, $r_a=a(1+e)$; conserving $E$ and $L$ between them yields $E=-GMm/(r_p+r_a)=-GMm/2a$; see Level C 5.) Since $E=\tfrac12mv^2-GMm/r$, the speed at distance $r$ is
$$v^2=GM\left(\frac2r-\frac1a\right)\qquad\text{(vis-viva equation).}$$
It contains the circular case ($r=a$) and parabolic escape ($a\to\infty$, $v=\sqrt{2GM/r}$). The orbit type depends on the energy: $E<0$ ellipse (circle as special case), $E=0$ parabola, $E>0$ hyperbola.

### 6.6 Changing orbits: the Hohmann transfer
To move from a circular orbit of radius $r_1$ to a larger one $r_2$ cheaply, fire along the velocity at $r_1$ to enter an ellipse with $r_1$ as perigee and $r_2$ as apogee ($a=(r_1+r_2)/2$), then fire again at apogee to circularise. By vis-viva the two velocity changes are
$$\Delta v_1=\sqrt{\frac{GM}{r_1}}\left(\sqrt{\frac{2r_2}{r_1+r_2}}-1\right),\qquad\Delta v_2=\sqrt{\frac{GM}{r_2}}\left(1-\sqrt{\frac{2r_1}{r_1+r_2}}\right).$$
The transfer takes half the period of the ellipse. Interplanetary probes use gravity assists: passing a moving planet changes the probe's heliocentric speed with no fuel, as in an elastic collision with a much heavier moving body.

---

## Worked Examples

(Use $G=6.674\times10^{-11}$ N·m²/kg², $M_E=5.97\times10^{24}$ kg, $R_E=6.371\times10^6$ m, so $GM_E=3.98\times10^{14}$ m³/s².)

### Example 1 — Earth–Moon force

**Given:**
- $M_E = 5.97\times10^{24}$ kg
- $M_m = 7.35\times10^{22}$ kg
- $r = 3.84\times10^8$ m

**Find:** the gravitational force $F$.

**Solution:**

**Step 1 — Apply the law of universal gravitation.**

$$F = \frac{GM_EM_m}{r^2}$$

**Step 2 — Substitute.**

$$F = \frac{(6.674\times10^{-11})(5.97\times10^{24})(7.35\times10^{22})}{(3.84\times10^8)^2} = 1.99\times10^{20}\ \text{N}$$

**Check:** The Moon's mass times its centripetal acceleration gives the same force ✓

$$(7.35\times10^{22})(2.7\times10^{-3}) = 2.0\times10^{20}\ \text{N}$$

**Answer:** $F = 1.99\times10^{20}$ N.

### Example 2 — $g$ at the ISS

**Given:** $h = 400$ km, so $r = R_E + h = 6.771\times10^6$ m.

**Find:** $g_h$.

**Solution:**

**Step 1 — Exact value.**

$$g_h = \frac{GM}{r^2} = \frac{3.98\times10^{14}}{(6.771\times10^6)^2} = 8.69\ \text{m/s}^2$$

**Step 2 — Approximation for comparison.**

$$g_h \approx g\left(1 - \frac{2h}{R}\right) = 9.8(1 - 0.1256) = 8.57\ \text{m/s}^2$$

The approximation is slightly low because $h/R$ ($6\%$) is not very small.

**Check:** $8.69/9.8 = 89\%$ of the surface value, so weightlessness comes from free fall, not from lack of gravity ✓

**Answer:** $g_h = 8.69$ m/s².

### Example 3 — Depth

**Given:**
- Mine $3.0$ km deep
- Uniform density assumed

**Find:**
- $g$ at the bottom of the mine
- depth at which $g$ drops by $1\%$

**Solution:**

**Step 1 — Use $g_d = g(1 - d/R)$ at $3.0$ km.**

$$g_d = 9.8\left(1 - \frac{3000}{6.371\times10^6}\right) = 9.8(1 - 4.7\times10^{-4}) = 9.795\ \text{m/s}^2$$

**Step 2 — Depth for a $1\%$ drop.**

$$d = 0.01R = 63.7\ \text{km}$$

**Check:** Going $3$ km down reduces $g$ by only $0.05\%$, undetectable in daily life ✓

**Answer:** $g = 9.795$ m/s² at $3.0$ km; $d = 63.7$ km for a $1\%$ drop.

### Example 4 — Rotation

**Given:**
- $T = 86\,164$ s
- $R = 6.371\times10^6$ m
- Person of mass $70$ kg

**Find:**
- reduction in $g$ at the equator and at $45^\circ$ N
- apparent-weight change of the person at the equator

**Solution:**

**Step 1 — Angular speed of Earth.**

$$\omega = \frac{2\pi}{86164} = 7.29\times10^{-5}\ \text{rad/s}$$

**Step 2 — Reduction at the equator.**

$$\omega^2R = (7.29\times10^{-5})^2(6.371\times10^6) = 0.0339\ \text{m/s}^2$$

**Step 3 — Reduction at $45^\circ$.** Use $\omega^2R\cos^2\lambda$.

$$0.0339\cos^245^\circ = 0.0169\ \text{m/s}^2$$

**Step 4 — Weight change at the equator.**

$$\Delta W = (70)(0.0339) = 2.4\ \text{N}$$

**Check:** $0.0339/9.8 = 0.35\%$ of $g$ at the equator, small as expected ✓

**Answer:** $0.0339$ m/s² at the equator, $0.0169$ m/s² at $45^\circ$; the person weighs $2.4$ N less at the equator.

### Example 5 — Escape speeds

**Given:** Earth and Moon data ($GM_E = 3.98\times10^{14}$ m³/s², $R_m = 1.737\times10^6$ m).

**Find:** the escape speed $v_e$ for each.

**Solution:**

**Step 1 — Earth.**

$$v_{e,E} = \sqrt{\frac{2GM_E}{R_E}} = \sqrt{\frac{2(3.98\times10^{14})}{6.371\times10^6}} = 1.12\times10^4\ \text{m/s}$$

**Step 2 — Moon's $GM$.**

$$GM_m = (6.674\times10^{-11})(7.35\times10^{22}) = 4.90\times10^{12}\ \text{m}^3/\text{s}^2$$

**Step 3 — Moon.**

$$v_{e,m} = \sqrt{\frac{2(4.90\times10^{12})}{1.737\times10^6}} = 2.38\times10^3\ \text{m/s}$$

**Check:** $v_{e,E} = \sqrt2\times7.9$ km/s, the surface-grazing orbit speed times $\sqrt2$ ✓

**Answer:** Earth $11.2$ km/s, Moon $2.38$ km/s.

### Example 6 — The ISS orbit

**Given:** $r = 6.771\times10^6$ m.

**Find:** orbital speed $v$ and period $T$.

**Solution:**

**Step 1 — Orbital speed.** Gravity supplies the centripetal force.

$$v = \sqrt{\frac{GM}{r}} = \sqrt{\frac{3.98\times10^{14}}{6.771\times10^6}} = 7.67\times10^3\ \text{m/s}$$

**Step 2 — Period.**

$$T = \frac{2\pi r}{v} = \frac{2\pi(6.771\times10^6)}{7.67\times10^3} = 5.55\times10^3\ \text{s} = 92.4\ \text{min}$$

**Check:** The station circles Earth $1440/92.4 = 15.6$ times a day, as observed ✓

**Answer:** $v = 7.67$ km/s, $T = 92.4$ min.

### Example 7 — Geostationary orbit

**Given:** Period equal to the sidereal day, $T = 86\,164$ s.

**Find:** radius, altitude and speed.

**Solution:**

**Step 1 — Radius from Kepler's third law.**

$$r^3 = \frac{GMT^2}{4\pi^2} = \frac{(3.98\times10^{14})(86164)^2}{39.48} = 7.49\times10^{22}\ \text{m}^3$$

$$r = 4.22\times10^7\ \text{m}$$

**Step 2 — Altitude.**

$$h = r - R_E = 3.58\times10^7\ \text{m}$$

**Step 3 — Speed.**

$$v = \frac{2\pi r}{T} = 3.07\times10^3\ \text{m/s}$$

**Check:** The Moon, at $3.84\times10^8$ m, has $T = 27.3$ d. Scaling with $T\propto r^{3/2}$:

$$27.3\left(\frac{4.22\times10^7}{3.84\times10^8}\right)^{1.5} = 1.0\ \text{d}\ ✓$$

**Answer:** $r = 4.22\times10^7$ m, altitude $3.58\times10^7$ m, $v = 3.07$ km/s.

### Example 8 — Kepler's third law

**Given:**
- Mars: $a = 1.524$ AU
- A comet with $T = 76$ yr

**Find:**
- Mars's period
- the comet's semi-major axis

**Solution:**

**Step 1 — Use $T^2 = a^3$ in AU and years.**

**Step 2 — Mars.**

$$T = 1.524^{3/2} = 1.88\ \text{yr}$$

**Step 3 — Comet.**

$$a = 76^{2/3} = 17.9\ \text{AU}$$

**Check:** The Mars year is $687$ days $= 1.88$ yr ✓

**Answer:** Mars $T = 1.88$ yr; comet $a = 17.9$ AU.

### Example 9 — Cost of reaching orbit

**Given:**
- $m = 1000$ kg
- Circular orbit at $400$ km, $r = 6.771\times10^6$ m

**Find:** the minimum energy required.

**Solution:**

**Step 1 — Launch energy.**

$$\Delta E = GMm\left(\frac1R - \frac1{2r}\right)$$

**Step 2 — Substitute.**

$$\Delta E = (3.98\times10^{14})(1000)\left(\frac{1}{6.371\times10^6} - \frac{1}{1.3542\times10^7}\right) = 3.31\times10^{10}\ \text{J}$$

**Step 3 — Kinetic energy in orbit.**

$$K = \tfrac12(1000)(7670)^2 = 2.94\times10^{10}\ \text{J}$$

**Check:** The potential-energy change alone is small ✓

$$GMm\left(\frac1R - \frac1r\right) = 3.7\times10^9\ \text{J}$$

Reaching speed, not height, is the hard part of spaceflight.

**Answer:** $\Delta E = 3.31\times10^{10}$ J, of which $2.94\times10^{10}$ J is orbital kinetic energy.

### Example 10 — Elliptical orbit

**Given:**
- Earth satellite with perigee altitude $300$ km and apogee altitude $3000$ km
- $r_p = 6.671\times10^6$ m, $r_a = 9.371\times10^6$ m

**Find:** $v_p$, $v_a$ and $T$.

**Solution:**

**Step 1 — Semi-major axis.**

$$a = \frac{r_p + r_a}{2} = 8.021\times10^6\ \text{m}$$

**Step 2 — Perigee speed from vis-viva.**

$$v_p^2 = GM\left(\frac{2}{r_p} - \frac1a\right) = 3.98\times10^{14}(2.998\times10^{-7} - 1.247\times10^{-7}) = 6.97\times10^7\ \text{m}^2/\text{s}^2$$

$$v_p = 8.35\times10^3\ \text{m/s}$$

**Step 3 — Apogee speed from angular momentum.**

$$v_a = \frac{v_pr_p}{r_a} = 5.95\times10^3\ \text{m/s}$$

**Step 4 — Period.**

$$T = 2\pi\sqrt{\frac{a^3}{GM}} = 2\pi\sqrt{\frac{(8.021\times10^6)^3}{3.98\times10^{14}}} = 7.15\times10^3\ \text{s} = 119\ \text{min}$$

**Check:** The period lies between the $90$ min of a low orbit and the longer period of a larger one ✓

**Answer:** $v_p = 8.35$ km/s, $v_a = 5.95$ km/s, $T = 119$ min.

### Example 11 — Falling through the Earth (calculus)

**Given:** A frictionless straight tunnel through a uniform Earth.

**Find:**
- the period
- the speed at the centre

**Solution:**

**Step 1 — Force inside the Earth.** It is linear in displacement.

$$F = -\frac{GMm}{R^3}x = -m\frac gR\,x\quad\Rightarrow\quad \ddot x = -\frac gR\,x$$

**Step 2 — Angular frequency and period.**

$$\omega = \sqrt{\frac gR} = \sqrt{\frac{9.8}{6.371\times10^6}} = 1.24\times10^{-3}\ \text{rad/s}$$

$$T = \frac{2\pi}{\omega} = 5.07\times10^3\ \text{s} = 84.4\ \text{min}$$

**Step 3 — Speed at the centre.** Use energy conservation with the potential inside the sphere.

$$\tfrac12v^2 = V(R) - V(0) = \frac{3GM}{2R} - \frac{GM}{R} = \frac{GM}{2R}$$

$$v_{\max} = \sqrt{\frac{GM}{R}} = 7.9\ \text{km/s}$$

**Check:** $v_{\max} = \omega R = 7.9$ km/s, the circular-orbit speed ✓

**Answer:** $T = 84.4$ min, $v_{\max} = 7.9$ km/s.

### Example 12 — The neutral point

**Given:**
- $M_E/M_m = 81.2$
- Separation $D = 3.84\times10^8$ m

**Find:** the point on the line between them where the net field is zero.

**Solution:**

**Step 1 — Equate the two field strengths.** Let $d$ be the distance from Earth.

$$\frac{GM_E}{d^2} = \frac{GM_m}{(D-d)^2}$$

**Step 2 — Take the square root.**

$$\frac{d}{D-d} = \sqrt{81.2} = 9.01$$

**Step 3 — Solve for $d$.**

$$d = \frac{9.01}{10.01}D = 3.46\times10^8\ \text{m}$$

**Check:** That is about $90\%$ of the way to the Moon, i.e. $3.8\times10^7$ m from the Moon, as expected for a body $81$ times lighter ✓

**Answer:** $d = 3.46\times10^8$ m from Earth.

### Example 13 — Binding energy of a space station

**Given:**
- $m = 4.2\times10^5$ kg
- $r = 6.771\times10^6$ m

**Find:** the binding energy $E_b$.

**Solution:**

**Step 1 — Use $E_b = GMm/2r$.**

$$E_b = \frac{(3.98\times10^{14})(4.2\times10^5)}{2(6.771\times10^6)} = 1.23\times10^{13}\ \text{J}$$

**Check:** This equals the orbital kinetic energy at $7.67$ km/s ✓

$$\tfrac12mv^2 = \tfrac12(4.2\times10^5)(7670)^2 = 1.24\times10^{13}\ \text{J}$$

It is about $3.4$ GWh of energy.

**Answer:** $E_b = 1.23\times10^{13}$ J.

---

## Common Mistakes
- Using $mgh$ at large heights. $mgh$ is valid only for $h\ll R$; otherwise use $-GMm/r$.
- Using $r$ as the altitude. In every formula $r$ is measured from the **centre** of the body.
- Forgetting that the potential energy is negative; the total energy of a bound orbit is $-GMm/2r$, not $+GMm/2r$.
- Concluding that astronauts are weightless because gravity is zero. It is 89% of its surface value at the ISS.
- Thinking a satellite that loses energy slows down. A lower circular orbit has a higher speed.
- Believing $g$ increases inside Earth. For uniform density, $g$ decreases linearly with depth.
- Applying the inside-shell result to the whole solid sphere; for a solid sphere, the shells below the point still attract it.
- Confusing $G$ with $g$; $G$ is a universal constant, $g$ is a local field strength.
- Using Kepler's third law with mixed units; in AU and years, $T^2=a^3$ exactly.
- Taking the satellite's mass into the orbital period or speed. They are independent of $m$.

---

## Practice Sets

### Level A — Basic
1. Find the gravitational force between two 100 kg spheres whose centres are 0.50 m apart.
2. Mars has mass $6.42\times10^{23}$ kg and radius $3.39\times10^6$ m. Find $g$ on its surface.
3. Find the weight of a 60 kg person on the Moon's surface ($g_m=1.63$ m/s², use $GM_m=4.90\times10^{12}$ m³/s², $R_m=1.737\times10^6$ m to compute it).
4. What is $g$ at a height equal to Earth's radius above the surface, in terms of the surface value?
5. At what height above Earth does $g$ fall by 1% from its surface value?
6. If the radius of a planet is halved with the same mass, by what factor does the escape speed change?
7. Find the orbital speed of a satellite 600 km above Earth.
8. Find the period (in hours) of a satellite with orbital radius $2R_E$.
9. A planet has an orbital period of 8 years. How far is it from the Sun, in AU?
10. Find the gravitational potential at Earth's surface.
11. How much work is needed to lift a 1000 kg object from Earth's surface to infinity (ignore atmosphere and rotation)?
12. If a planet's orbital radius is doubled, by what factor does its period change?

### Level B — Standard
1. By how much does rotation reduce the effective $g$ at latitude 45°?
2. Assuming uniform density, at what depth is $g$ half its surface value?
3. A planet has twice Earth's radius and the same surface $g$. Find its mass and mean density in terms of Earth's.
4. Two stars have masses $4M$ and $M$ a distance $d$ apart. Where on the line between them is the net field zero?
5. For a 500 kg satellite orbiting at $1.0\times10^7$ m from Earth's centre, find $K$, $U$ and $E$.
6. Mars rotates once in 88 642 s and $GM_{\rm Mars}=4.28\times10^{13}$ m³/s². Find the radius of an areostationary orbit.
7. A satellite is at perigee $r_p=7.0\times10^6$ m with speed 8.5 km/s. Find the semi-major axis and the apogee distance.
8. Two identical stars of mass $2.0\times10^{30}$ kg each, separated by $1.0\times10^{11}$ m, orbit their common centre. Find the period.
9. Compare the speeds of circular orbits at altitudes of 300 km and 400 km. What does drag do to the speed?
10. An object is released from rest at a height $R_E$ above Earth's surface. With what speed does it strike (neglect air)?
11. Earth orbits the Sun with period $3.156\times10^7$ s at radius $1.496\times10^{11}$ m. Find the Sun's mass.
12. Find the escape speed from the Sun at Earth's distance, and compare it with Earth's orbital speed.

### Level C — Challenge
1. For a uniform solid sphere (mass $M$, radius $R$) derive the field and potential at radius $r<R$ and find the potential at the centre. Evaluate for Earth.
2. A satellite in a 400 km circular orbit is moved to a geostationary orbit by a Hohmann transfer. Find the two velocity changes, the total, and the transfer time. (Use $r_{\rm geo}=4.216\times10^7$ m.)
3. A mass is released from rest at distance $r_0$ from a point mass $M$. Show that it reaches $M$ after a time $t=\dfrac\pi2\sqrt{\dfrac{r_0^3}{2GM}}$. Evaluate for the Moon if it were suddenly stopped in its orbit about Earth (neglect Earth's size).
4. A rocket is fired vertically from Earth's surface with speed $v_0<v_e$. Find the maximum height in terms of $v_0$ and $v_e$. For what $v_0$ is $h_{\max}=R$?
5. For an orbit with perigee $r_p$ and apogee $r_a$, use conservation of energy and angular momentum to prove $E=-\dfrac{GMm}{r_p+r_a}$ and find $L$.
6. Find the field on the axis of a thin uniform ring (mass $M$, radius $a$) at distance $x$ from its centre. At what $x$ is the field maximum, and what is that maximum?
7. A thin uniform rod of mass $M$ and length $L$ lies along a line; a point mass $m$ lies on the extension of the rod at distance $d$ from its nearer end. Find the force.
8. Show that two masses $M_1$ and $M_2$ in circular orbits about their common centre of mass have $T^2=4\pi^2D^3/[G(M_1+M_2)]$. For the Earth–Moon system ($D=3.84\times10^8$ m) find the distance of the barycentre from Earth's centre and the period.

---

## Chapter Summary
- $F=Gm_1m_2/r^2$; spheres act as point masses; $g=GM/R^2$.
- $g$ varies as $g(1-2h/R)$ with height (small $h$), $g(1-d/R)$ with depth (uniform density), and $g-\omega^2R\cos^2\lambda$ with latitude due to rotation (plus a shape effect).
- Field $\vec g=-GM\hat r/r^2$; potential energy $U=-GMm/r$; potential $V=-GM/r$; $g=-dV/dr$.
- Shell theorem: no field inside a shell; outside, the shell acts as a point mass. Inside a uniform solid sphere, $g\propto r$.
- Escape speed $v_e=\sqrt{2GM/R}$; circular orbit $v=\sqrt{GM/r}$, $T=2\pi\sqrt{r^3/GM}$.
- Orbital energy $E=-GMm/2r=-K=U/2$; the binding energy is $GMm/2r$. Drag speeds a satellite up.
- Kepler: ellipses; equal areas ($dA/dt=L/2m$); $T^2=4\pi^2a^3/GM$.
- Vis-viva: $v^2=GM(2/r-1/a)$ with $E=-GMm/2a$.
- Geostationary: equatorial, $T=24$ h, $r=4.22\times10^7$ m.
- Hohmann transfer: the energy-efficient two-burn orbit change.

## Formula Sheet
| Quantity | Formula | Symbols |
|---|---|---|
| Gravitation | $F=\dfrac{Gm_1m_2}{r^2}$ | $G=6.674\times10^{-11}$ N·m²/kg² |
| Surface gravity | $g=\dfrac{GM}{R^2}=\tfrac43\pi G\rho R$ | $\rho$ mean density |
| Height | $g_h=\dfrac{g}{(1+h/R)^2}\approx g\left(1-\dfrac{2h}R\right)$ | $h\ll R$ for approximation |
| Depth | $g_d=g\left(1-\dfrac dR\right)$ | uniform density |
| Rotation | $g'=g-\omega^2R\cos^2\lambda$ | $\lambda$ latitude |
| Field | $g=\dfrac{GM}{r^2}$ | $r$ from the centre |
| Potential energy | $U=-\dfrac{GMm}{r}$ | $U(\infty)=0$ |
| Potential | $V=-\dfrac{GM}{r},\ g=-\dfrac{dV}{dr}$ | J/kg |
| Inside a uniform sphere | $g=\dfrac{GMr}{R^3},\ V=-\dfrac{GM(3R^2-r^2)}{2R^3}$ | $r\le R$ |
| Escape speed | $v_e=\sqrt{\dfrac{2GM}{R}}$ | |
| Orbital speed | $v=\sqrt{\dfrac{GM}{r}}$ | circular |
| Period | $T=2\pi\sqrt{\dfrac{r^3}{GM}}$ | |
| Orbital energy | $E=-\dfrac{GMm}{2a}$ | $a=r$ for circle |
| Vis-viva | $v^2=GM\left(\dfrac2r-\dfrac1a\right)$ | |
| Areal velocity | $\dfrac{dA}{dt}=\dfrac{L}{2m}$ | |
| Kepler III | $T^2=\dfrac{4\pi^2a^3}{GM}$ | $G(M_1+M_2)$ for two bodies |
| Schwarzschild radius | $R_s=\dfrac{2GM}{c^2}$ | |

## Answer Key

**Level A**
- **A1.** $2.67\times10^{-6}$ N
- **A2.** $3.73$ m/s²
- **A3.** $97.5$ N (using $g_m = 1.626$ m/s²)
- **A4.** $g/4 = 2.45$ m/s²
- **A5.** About $32$ km (exact: $h = R(1/\sqrt{0.99}-1) = 32.1$ km)
- **A6.** Increases by $\sqrt2$, to $15.8$ km/s
- **A7.** $7.56$ km/s
- **A8.** $1.43\times10^4$ s $= 3.98$ h
- **A9.** $4$ AU
- **A10.** $-6.26\times10^7$ J/kg
- **A11.** $6.25\times10^{10}$ J
- **A12.** Multiplied by $2^{3/2} = 2.83$

**Level B**
- **B1.** $0.017$ m/s²
- **B2.** $R/2 = 3185$ km
- **B3.** $4M_E$; half of Earth's mean density
- **B4.** $2d/3$ from the $4M$ star
- **B5.** $K = +9.96\times10^9$ J, $U = -1.99\times10^{10}$ J, $E = -9.96\times10^9$ J
- **B6.** $2.04\times10^7$ m
- **B7.** $a = 9.60\times10^6$ m; $r_a = 1.22\times10^7$ m
- **B8.** $1.22\times10^7$ s $= 0.385$ yr ($141$ days)
- **B9.** $7728$ m/s at $300$ km, $7671$ m/s at $400$ km; drag lowers the orbit and increases the speed (by about $57$ m/s per $100$ km)
- **B10.** $\sqrt{GM/R} = 7.9$ km/s
- **B11.** $1.99\times10^{30}$ kg
- **B12.** $42.1$ km/s versus $29.8$ km/s; ratio $\sqrt2$

**Level C**
- **C1.** $g = GMr/R^3$; $V = -GM(3R^2-r^2)/2R^3$; $V(0) = -3GM/2R = -9.4\times10^7$ J/kg for Earth
  - Integrate $g$ inward from $R$ and add $V(R) = -GM/R$.
- **C2.** $\Delta v_1 = 2.40$ km/s, $\Delta v_2 = 1.46$ km/s, total $3.86$ km/s; transfer time $5.29$ h
  - Use the formulas of Section 6.6 with $a = (r_1+r_2)/2$.
- **C3.** $t = 4.85$ days
  - The radial fall is half of a degenerate ellipse with $a = r_0/2$.
  - So it takes $T/2 = \pi\sqrt{a^3/GM}$.
  - Or integrate $dt = dr/\sqrt{2GM(1/r-1/r_0)}$ with $r = r_0\cos^2u$.
- **C4.** $h = R\dfrac{v_0^2}{v_e^2-v_0^2}$; $h = R$ when $v_0 = v_e/\sqrt2 = \sqrt{GM/R} = 7.9$ km/s
  - Energy: $\tfrac12v_0^2 - GM/R = -GM/(R+h)$
- **C5.** $E = -\dfrac{GMm}{r_p+r_a}$ and $L = m\sqrt{\dfrac{2GMr_pr_a}{r_p+r_a}}$
  - $v_pr_p = v_ar_a$
  - $\tfrac12v_p^2 - GM/r_p = \tfrac12v_a^2 - GM/r_a$
  - These give $v_p^2 = 2GMr_a/[r_p(r_p+r_a)]$.
- **C6.** $g = \dfrac{GMx}{(a^2+x^2)^{3/2}}$ toward the centre; maximum at $x = a/\sqrt2$, equal to $\dfrac{2GM}{3\sqrt3\,a^2}$
  - Only the axial components survive.
  - Set $dg/dx = 0$.
- **C7.** $F = \dfrac{GMm}{d(d+L)}$
  - Integrate $\dfrac{G(M/L)m\,dx}{x^2}$ from $d$ to $d+L$.
- **C8.** Barycentre $4.67\times10^6$ m from Earth's centre (inside Earth, radius $6.37\times10^6$ m); $T = 2.35\times10^6$ s $= 27.2$ days
  - $r_1 = M_2D/(M_1+M_2)$
  - Both bodies need the same $\omega$.
  - $GM_2/D^2 = \omega^2r_1$
