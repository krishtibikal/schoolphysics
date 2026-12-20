# Chapter 2 — Vectors and Mathematical Tools for Physics
*Grade 11*

## Learning Goals
By the end of this chapter you will be able to:
- Distinguish scalars from vectors and represent vectors as arrows, in components and with unit vectors.
- Add and subtract vectors graphically, by components, and with the law of cosines.
- Resolve a vector into perpendicular components in 2D and 3D, find its magnitude, direction angle and direction cosines.
- Compute the scalar (dot) product and use it for angles, projections and work-type quantities.
- Compute the vector (cross) product, apply the right-hand rule, and use it for areas, torques and volumes (scalar triple product).
- Differentiate and integrate the functions that appear in mechanics (polynomials, trigonometric and exponential functions) and interpret derivatives as slopes and integrals as areas.
- Differentiate and integrate vector-valued functions of time component by component.
- Use the small-angle, binomial and Taylor approximations correctly and know their range of validity.
- Check vector equations for consistency (every term a vector) and avoid illegal operations.

## Key Terms
**scalar**, **vector**, **magnitude**, **resultant**, **component**, **unit vector** ($\hat\imath,\hat\jmath,\hat k$), **direction cosines**, **position vector**, **displacement**, **scalar (dot) product**, **vector (cross) product**, **right-hand rule**, **scalar triple product**, **derivative**, **integral**, **differential**, **chain rule**, **small-angle approximation**, **binomial approximation**, **Taylor series**.

---

## 1. Scalars and Vectors

Some quantities are completely described by a number and a unit: the mass of a block (3.0 kg), the temperature of a room (293 K), the time elapsed (12 s). These are **scalars**. Others need a direction as well. If someone says "walk 5 km", you cannot tell where you will end up; if they say "walk 5 km north", you can. Quantities with both magnitude and direction that combine by the rules of this chapter are **vectors**.

| Scalars | Vectors |
|---|---|
| distance, speed, mass, time, energy, power, temperature, charge, density | displacement, velocity, acceleration, force, momentum, torque, electric field |

*Why the rules matter.* Not everything with a direction is a vector. Electric current has a direction along a wire but obeys ordinary addition at a junction, so it is a scalar. A finite rotation about different axes does not commute (rotate a book 90° about x then 90° about y; reverse the order, and the book ends up differently), so a finite rotation is not a vector, even though a tiny rotation is. A genuine vector must add by the parallelogram law.

**Notation.** In print a vector is bold ($\mathbf{A}$) or has an arrow ($\vec A$). Its magnitude is $A = \lvert\vec A\rvert$. Two vectors are equal if they have the same magnitude and direction, regardless of where they are drawn: a vector can be moved parallel to itself without changing it.

**Special vectors.** The **negative** $-\vec A$ has the same magnitude and opposite direction. The **zero vector** $\vec 0$ has zero magnitude and no definite direction. Multiplying by a scalar $s$ gives $s\vec A$, of magnitude $\lvert s\rvert A$, parallel to $\vec A$ if $s > 0$ and antiparallel if $s < 0$.

## 2. Adding and Subtracting Vectors

### Graphical methods
**Head-to-tail (triangle) method.** Draw $\vec A$; then draw $\vec B$ starting from the head of $\vec A$. The resultant $\vec R = \vec A + \vec B$ runs from the tail of $\vec A$ to the head of $\vec B$. For many vectors, chain them all (polygon method). **Parallelogram method:** draw both from a common point and complete the parallelogram; the diagonal from that point is the resultant.

![Vector addition](assets/ch002-addition.svg)

Properties: $\vec A + \vec B = \vec B + \vec A$ (commutative); $(\vec A + \vec B) + \vec C = \vec A + (\vec B + \vec C)$ (associative); $s(\vec A + \vec B) = s\vec A + s\vec B$ (distributive). Subtraction is addition of the negative: $\vec A - \vec B = \vec A + (-\vec B)$. Geometrically, $\vec A - \vec B$ is the vector pointing *from the head of $\vec B$ to the head of $\vec A$* when both start at the same point; this is how relative velocity is found ([Chapter 4](004-kinematics-2d.md)).

### Magnitude of the resultant (law of cosines)
Let $\varphi$ be the angle between $\vec A$ and $\vec B$ when drawn tail-to-tail. In the triangle formed by head-to-tail placement, the interior angle opposite the resultant is $180^\circ - \varphi$. The law of cosines gives
$$R^2 = A^2 + B^2 - 2AB\cos(180^\circ - \varphi) = A^2 + B^2 + 2AB\cos\varphi .$$
The direction: the angle $\alpha$ of $\vec R$ from $\vec A$ satisfies
$$\tan\alpha = \frac{B\sin\varphi}{A + B\cos\varphi}.$$
(Place $\vec A$ along $x$; then $R_x = A + B\cos\varphi$, $R_y = B\sin\varphi$.)

**Special cases.** $\varphi = 0^\circ$: $R = A + B$ (maximum). $\varphi = 180^\circ$: $R = \lvert A - B\rvert$ (minimum). $\varphi = 90^\circ$: $R = \sqrt{A^2 + B^2}$. So $\lvert A - B\rvert \le R \le A + B$ (the **triangle inequality**): the length of a side of a triangle cannot exceed the sum of the other two. For the difference, $\lvert\vec A - \vec B\rvert^2 = A^2 + B^2 - 2AB\cos\varphi$.

## 3. Components and Unit Vectors

Graphical addition is intuitive but imprecise. The workhorse is the **component method**.

Choose perpendicular axes. A vector $\vec A$ making angle $\theta$ with the $+x$ axis has components
$$A_x = A\cos\theta,\qquad A_y = A\sin\theta,$$
and conversely
$$A = \sqrt{A_x^2 + A_y^2},\qquad \tan\theta = \frac{A_y}{A_x}.$$

![Components of a vector](assets/ch002-components.svg)

Components are **signed numbers** (they can be negative). Be careful with $\theta = \tan^{-1}(A_y/A_x)$: a calculator returns an angle between $-90^\circ$ and $90^\circ$, so when $A_x < 0$ you must add $180^\circ$ (inspect the quadrant using the signs of both components, or use the two-argument arctangent).

**Unit vectors.** A unit vector has magnitude 1 and carries only direction; it has no units. The Cartesian ones are $\hat\imath,\hat\jmath,\hat k$ along $x, y, z$. Any vector is
$$\vec A = A_x\hat\imath + A_y\hat\jmath + A_z\hat k .$$
The unit vector along $\vec A$ is $\hat A = \vec A/A$.

**Why components work.** Components make vector operations into arithmetic. Adding: $\vec A + \vec B = (A_x + B_x)\hat\imath + (A_y + B_y)\hat\jmath + (A_z + B_z)\hat k$. Scaling multiplies each component. This is why we can reduce a two-dimensional problem to two independent one-dimensional problems (the key to Chapter 4).

**Three dimensions.** The magnitude is $A = \sqrt{A_x^2 + A_y^2 + A_z^2}$ (the Pythagoras theorem applied twice). The **direction cosines** are the cosines of the angles $\alpha,\beta,\gamma$ the vector makes with the three axes:
$$\cos\alpha = \frac{A_x}{A},\ \cos\beta = \frac{A_y}{A},\ \cos\gamma = \frac{A_z}{A},\qquad \cos^2\alpha + \cos^2\beta + \cos^2\gamma = 1 .$$

**Position and displacement.** The position vector of a point $P(x,y,z)$ from the origin is $\vec r = x\hat\imath + y\hat\jmath + z\hat k$. The displacement from $P_1$ to $P_2$ is $\Delta\vec r = \vec r_2 - \vec r_1$, which depends only on the endpoints and not on the origin.

**Choosing axes.** Nature does not care which axes we choose, so we choose them to make the arithmetic easy: for a block on an incline, put $x$ along the slope. The magnitude and direction of a physical vector do not depend on the axes; only its components do.

## 4. The Scalar (Dot) Product

The **dot product** of $\vec A$ and $\vec B$ is the scalar
$$\vec A\cdot\vec B = AB\cos\theta,$$
where $\theta$ ($0\le\theta\le180^\circ$) is the angle between them when placed tail-to-tail. It measures "how much one vector goes along the other". The geometric meaning: $B\cos\theta$ is the component of $\vec B$ along $\vec A$, so $\vec A\cdot\vec B = A\times(\text{component of }\vec B\text{ along }\vec A)$.

**Properties.**
- Commutative: $\vec A\cdot\vec B = \vec B\cdot\vec A$.
- Distributive: $\vec A\cdot(\vec B + \vec C) = \vec A\cdot\vec B + \vec A\cdot\vec C$.
- $\vec A\cdot\vec A = A^2$.
- $\vec A\cdot\vec B = 0$ for nonzero vectors iff they are perpendicular.
- $\hat\imath\cdot\hat\imath = \hat\jmath\cdot\hat\jmath = \hat k\cdot\hat k = 1$, and $\hat\imath\cdot\hat\jmath = \hat\jmath\cdot\hat k = \hat k\cdot\hat\imath = 0$.

**Component form.** Expanding the product with these rules,
$$\vec A\cdot\vec B = A_xB_x + A_yB_y + A_zB_z .$$
This is the most useful form in practice: no angle is needed. And the angle follows from
$$\cos\theta = \frac{A_xB_x + A_yB_y + A_zB_z}{AB}.$$

**Projection.** The scalar projection of $\vec A$ on $\vec B$ is $\vec A\cdot\hat B$; the vector projection is $(\vec A\cdot\hat B)\hat B$.

**Where it appears in physics.** Work is the dot product of force and displacement, $W = \vec F\cdot\Delta\vec r$ ([Chapter 8](008-work-energy.md)), and power is $P = \vec F\cdot\vec v$. Magnetic and electric flux are dot products, too. The dot product is also what makes an equation like $\vec F\cdot\vec v$ independent of the choice of axes.

**Law of cosines from dot products.** $\lvert\vec A + \vec B\rvert^2 = (\vec A + \vec B)\cdot(\vec A + \vec B) = A^2 + B^2 + 2\vec A\cdot\vec B$, which reproduces $R^2 = A^2 + B^2 + 2AB\cos\varphi$. The derivation is shorter than the geometry argument.

## 5. The Vector (Cross) Product

The **cross product** of $\vec A$ and $\vec B$ is a *vector*, $\vec C = \vec A\times\vec B$, with
- magnitude $C = AB\sin\theta$ ($\theta$ = angle between them, $0\le\theta\le180^\circ$), the area of the parallelogram they span;
- direction perpendicular to the plane of $\vec A$ and $\vec B$, given by the **right-hand rule**: curl the fingers of the right hand from $\vec A$ toward $\vec B$ through the smaller angle; the thumb points along $\vec A\times\vec B$.

![Right-hand rule](assets/ch002-cross.svg)

**Properties.**
- Anticommutative: $\vec A\times\vec B = -\vec B\times\vec A$. Order matters!
- Distributive: $\vec A\times(\vec B + \vec C) = \vec A\times\vec B + \vec A\times\vec C$.
- $\vec A\times\vec A = \vec 0$; parallel vectors give zero.
- $\hat\imath\times\hat\jmath = \hat k$, $\hat\jmath\times\hat k = \hat\imath$, $\hat k\times\hat\imath = \hat\jmath$ (cyclic order), and the reverse order gives a minus sign.

**Component (determinant) form.** Using these rules,
$$\vec A\times\vec B = (A_yB_z - A_zB_y)\hat\imath + (A_zB_x - A_xB_z)\hat\jmath + (A_xB_y - A_yB_x)\hat k = \begin{vmatrix}\hat\imath&\hat\jmath&\hat k\\A_x&A_y&A_z\\B_x&B_y&B_z\end{vmatrix}.$$
A check on any cross product: the result must be perpendicular to both factors, i.e. $(\vec A\times\vec B)\cdot\vec A = 0$.

**Lagrange's identity.** $\lvert\vec A\times\vec B\rvert^2 + (\vec A\cdot\vec B)^2 = A^2B^2$, because $A^2B^2\sin^2\theta + A^2B^2\cos^2\theta = A^2B^2$.

**Where it appears in physics.** Torque $\vec\tau = \vec r\times\vec F$ and angular momentum $\vec L = \vec r\times\vec p$ ([Chapter 10](010-rotation.md)), the magnetic force $\vec F = q\vec v\times\vec B$ ([Chapter 27](../grade-12/027-magnetic-force.md)), and the relation $\vec v = \vec\omega\times\vec r$ for rotation.

**Why the right-hand rule?** It is a convention, a choice of "handedness" that is then used consistently. The cross product is really a *pseudovector*: it flips relative to a true vector under mirror reflection, which is why only physical laws with consistent conventions agree.

### Triple products
The **scalar triple product** is
$$\vec A\cdot(\vec B\times\vec C) = \begin{vmatrix}A_x&A_y&A_z\\B_x&B_y&B_z\\C_x&C_y&C_z\end{vmatrix},$$
and its absolute value is the volume of the parallelepiped on $\vec A,\vec B,\vec C$. Cyclic permutations leave it unchanged. It vanishes iff the three vectors are coplanar. The **vector triple product** obeys the "BAC–CAB" rule:
$$\vec A\times(\vec B\times\vec C) = \vec B(\vec A\cdot\vec C) - \vec C(\vec A\cdot\vec B).$$

## 6. Calculus Primer for Physics

The laws of mechanics are stated as rates of change, so a modest amount of calculus is indispensable. This section collects exactly what is needed. (It is a toolbox; full proofs belong to a calculus course.)

### 6.1 The derivative
Given a function $f(t)$, the **derivative** is the instantaneous rate of change:
$$\frac{df}{dt} = \lim_{\Delta t\to0}\frac{f(t + \Delta t) - f(t)}{\Delta t}.$$
Geometrically it is the **slope of the tangent line** to the graph of $f$ at $t$. Physically, if $x(t)$ is position, $v = dx/dt$ is velocity and $a = dv/dt = d^2x/dt^2$ is acceleration.

**Example derivation.** For $f = t^2$: $\dfrac{(t+h)^2 - t^2}{h} = \dfrac{2th + h^2}{h} = 2t + h\to2t$. In general $\dfrac{d}{dt}t^n = nt^{n-1}$.

| Function $f(t)$ | Derivative $f'(t)$ |
|---|---|
| constant $c$ | 0 |
| $t^n$ | $nt^{n-1}$ |
| $\sin\omega t$ | $\omega\cos\omega t$ |
| $\cos\omega t$ | $-\omega\sin\omega t$ |
| $e^{kt}$ | $ke^{kt}$ |
| $\ln t$ | $1/t$ |
| $\tan t$ | $\sec^2 t$ |

**Rules.**
- Constant multiple and sum: $(cf + g)' = cf' + g'$.
- Product rule: $(fg)' = f'g + fg'$.
- Quotient rule: $(f/g)' = (f'g - fg')/g^2$.
- Chain rule: if $y = f(u)$ and $u = u(t)$, then $\dfrac{dy}{dt} = \dfrac{dy}{du}\dfrac{du}{dt}$. Example: $\dfrac{d}{dt}\sin(\omega t + \phi) = \omega\cos(\omega t + \phi)$.

The chain rule has a very physical use: $a = \dfrac{dv}{dt} = \dfrac{dv}{dx}\dfrac{dx}{dt} = v\dfrac{dv}{dx}$.

**Maxima and minima.** At a maximum or minimum of a smooth function, the tangent is horizontal, $f' = 0$. If $f'' < 0$ it is a maximum; if $f'' > 0$ a minimum. This is how we find, for example, the launch angle for greatest range.

**Differentials.** Treat $df = f'(t)\,dt$ as "a tiny change in $f$ for a tiny change in $t$". This is the basis of the error propagation of [Chapter 1](001-measurement.md) and of the integration methods below.

**Partial derivatives.** If $f$ depends on several variables, $\partial f/\partial x$ differentiates with respect to $x$ treating the others as constants. For example, if $f = x^2y^3$ then $\partial f/\partial x = 2xy^3$ and $\partial f/\partial y = 3x^2y^2$.

### 6.2 The integral
The **definite integral** is the limit of a sum of many thin slices:
$$\int_a^b f(t)\,dt = \lim_{N\to\infty}\sum_{i=1}^N f(t_i)\,\Delta t .$$
It is the **signed area under the graph** of $f$ between $a$ and $b$. The **Fundamental Theorem of Calculus** links the two ideas: if $F' = f$ ($F$ is an antiderivative), then
$$\int_a^b f(t)\,dt = F(b) - F(a).$$
Integration undoes differentiation. In mechanics: velocity $v(t) = v_0 + \int_0^t a\,dt'$ and position $x(t) = x_0 + \int_0^t v\,dt'$.

*Why the sum of slices equals an antiderivative.* The area $A(t)$ under $f$ up to $t$ increases by $f(t)\Delta t$ when $t$ increases by $\Delta t$ (a thin strip), so $dA/dt = f$.

| $f(t)$ | $\int f\,dt$ (plus a constant) |
|---|---|
| $t^n$ ($n\ne-1$) | $\dfrac{t^{n+1}}{n+1}$ |
| $1/t$ | $\ln\lvert t\rvert$ |
| $\sin\omega t$ | $-\dfrac{1}{\omega}\cos\omega t$ |
| $\cos\omega t$ | $\dfrac{1}{\omega}\sin\omega t$ |
| $e^{kt}$ | $\dfrac{1}{k}e^{kt}$ |

Rules: linearity, and **substitution** (the reverse of the chain rule). Example: $\int\cos(3t)\,dt = \tfrac13\sin3t$.

**Separation of variables.** An equation such as $dv/dt = -kv$ can be rearranged to $dv/v = -k\,dt$ and each side integrated: $\ln v = -kt + C$, so $v = v_0e^{-kt}$. This single trick solves many of the problems of Chapters 3 and 5.

**Integration of a vector function** is done component by component:
$$\int\vec A(t)\,dt = \hat\imath\int A_x\,dt + \hat\jmath\int A_y\,dt + \hat k\int A_z\,dt.$$
Likewise $\dfrac{d\vec A}{dt} = \dfrac{dA_x}{dt}\hat\imath + \dfrac{dA_y}{dt}\hat\jmath + \dfrac{dA_z}{dt}\hat k$ for Cartesian unit vectors, which do not change with time. Product rules: $\dfrac{d}{dt}(\vec A\cdot\vec B) = \dot{\vec A}\cdot\vec B + \vec A\cdot\dot{\vec B}$ and $\dfrac{d}{dt}(\vec A\times\vec B) = \dot{\vec A}\times\vec B + \vec A\times\dot{\vec B}$. A useful corollary: if $\lvert\vec A\rvert$ is constant, then $\vec A\cdot\dot{\vec A} = 0$ (since $\frac{d}{dt}A^2 = 2\vec A\cdot\dot{\vec A} = 0$); the rate of change of a constant-length vector is perpendicular to it. This is the heart of circular motion ([Chapter 7](007-circular-motion.md)).

### 6.3 Small-angle and series approximations
Many physical situations (pendulums, optics, tides, oscillations) involve a small quantity, and then complicated functions can be replaced by simple ones. A **Taylor series** expresses a smooth function near $0$ as a polynomial:
$$\sin\theta = \theta - \frac{\theta^3}{6} + \cdots,\qquad \cos\theta = 1 - \frac{\theta^2}{2} + \cdots,\qquad \tan\theta = \theta + \frac{\theta^3}{3} + \cdots,$$
$$e^{x} = 1 + x + \frac{x^2}{2} + \cdots,\qquad \ln(1 + x) = x - \frac{x^2}{2} + \cdots,\qquad (1 + x)^n = 1 + nx + \frac{n(n-1)}{2}x^2 + \cdots$$
For $\lvert x\rvert\ll1$ keep only the leading terms. These are the **small-angle approximations** (with $\theta$ in radians!):
$$\sin\theta\approx\tan\theta\approx\theta,\qquad\cos\theta\approx1 - \tfrac12\theta^2,$$
and the **binomial approximation** $(1 + x)^n\approx1 + nx$.

![Small-angle approximation](assets/ch002-smallangle.svg)

*Why radians?* The arc length is $s = r\theta$ only if $\theta$ is in radians; for a small angle the arc, the chord and the vertical side of the right triangle are all nearly equal to $r\theta$, so $\sin\theta = \text{opposite}/r\approx\theta$. This geometric picture is a quick check.

*Accuracy.* The first neglected term of $\sin\theta$ is $\theta^3/6$. The relative error is about $\theta^2/6$: for $\theta = 0.1$ rad ($5.7^\circ$) it is 0.17%; for $\theta = 0.2$ rad ($11.5^\circ$) it is 0.66%.

**Using approximations well.** (i) State the small parameter ($d\ll r$, $\theta\ll1$). (ii) Expand to the lowest nonvanishing order. (iii) Check numerically.

## 7. Dimensional and Vector Consistency Checks

An equation in physics has to be a *vector equation with vectors on both sides* (or a scalar equation with scalars on both sides). Some operations are meaningless: you cannot add a scalar to a vector, divide by a vector, or take the dot product of a vector with a scalar. Always ask: is this a scalar or a vector? For example $\vec F\cdot\vec d$ (scalar), $\vec r\times\vec F$ (vector), $\lvert\vec v\rvert\,\hat v$ (vector), $\vec A\cdot\vec B\cdot\vec C$ (meaningless).

---

## Worked Examples

### Example 1 — Components of a force
**Given:**
- $F = 50$ N at $37^\circ$ above the $+x$ axis

**Find:** $F_x$ and $F_y$.

**Solution:**

**Step 1 — Horizontal component (adjacent to the angle: cosine).**

$$F_x = F\cos37^\circ = 50(0.7986) = 39.9\ \text{N}$$

**Step 2 — Vertical component (opposite the angle: sine).**

$$F_y = F\sin37^\circ = 50(0.6018) = 30.1\ \text{N}$$

**Check:** the components rebuild the magnitude.

$$\sqrt{39.9^2 + 30.1^2} = \sqrt{1592 + 906} = 50.0\ \text{N}\ ✓$$

(The "3-4-5" angle $37^\circ$ gives approximately $40$ and $30$.)

**Answer:** $F_x = 39.9$ N, $F_y = 30.1$ N.

### Example 2 — Journey of three displacements
**Given:**
- $3.0$ km east
- then $4.0$ km at $60^\circ$ north of east
- then $2.0$ km south

**Find:** the resultant displacement.

**Solution:**

**Step 1 — Choose axes: $x$ east, $y$ north. Write each leg in components.**

$$\vec d_1 = (3.0,\ 0)\ \text{km}$$

$$\vec d_2 = (4.0\cos60^\circ,\ 4.0\sin60^\circ) = (2.0,\ 3.46)\ \text{km}$$

$$\vec d_3 = (0,\ -2.0)\ \text{km}$$

**Step 2 — Add component by component.**

$$R_x = 3.0 + 2.0 + 0 = 5.0\ \text{km}$$

$$R_y = 0 + 3.46 - 2.0 = 1.46\ \text{km}$$

**Step 3 — Magnitude and direction.**

$$R = \sqrt{5.0^2 + 1.46^2} = 5.2\ \text{km}$$

$$\theta = \tan^{-1}\frac{1.46}{5.0} = 16^\circ\ \text{north of east}$$

**Check:** the total path is $9.0$ km and the displacement magnitude must be less than that: $5.2 < 9.0$ ✓.

**Answer:** $R = 5.2$ km at $16^\circ$ north of east.

### Example 3 — Two forces at an angle
**Given:**
- Forces $6$ N and $8$ N
- Angle between them $60^\circ$

**Find:** the resultant (magnitude and direction).

**Solution:**

**Step 1 — Law of cosines for the magnitude.**

$$R^2 = 6^2 + 8^2 + 2(6)(8)\cos60^\circ = 36 + 64 + 48 = 148\ \text{N}^2$$

$$R = 12.2\ \text{N}$$

**Step 2 — Angle from the 6 N force.**

$$\tan\alpha = \frac{8\sin60^\circ}{6 + 8\cos60^\circ} = \frac{6.93}{10.0} = 0.693$$

$$\alpha = 34.7^\circ$$

**Check:** $R$ lies between $\lvert8 - 6\rvert = 2$ N and $14$ N ✓. The angle between the forces is acute, so $R$ must exceed the perpendicular-case value $\sqrt{6^2 + 8^2} = 10$ N, and $12.2 > 10$ ✓.

**Answer:** $R = 12.2$ N at $34.7^\circ$ from the 6 N force.

### Example 4 — Unit vector and direction cosines
**Given:**
- $\vec A = 2\hat\imath - 3\hat\jmath + 6\hat k$

**Find:**
- magnitude $A$
- unit vector $\hat A$
- direction angles

**Solution:**

**Step 1 — Magnitude.**

$$A = \sqrt{4 + 9 + 36} = 7$$

**Step 2 — Unit vector.**

$$\hat A = \frac{2\hat\imath - 3\hat\jmath + 6\hat k}{7}$$

**Step 3 — Direction cosines.**

$$\cos\alpha = \frac27 = 0.286,\qquad\cos\beta = -\frac37 = -0.429,\qquad\cos\gamma = \frac67 = 0.857$$

**Step 4 — Direction angles.**

$$\alpha = 73.4^\circ,\qquad\beta = 115.4^\circ,\qquad\gamma = 31.0^\circ$$

**Check:** the squares of the direction cosines sum to 1.

$$\left(\tfrac27\right)^2 + \left(\tfrac37\right)^2 + \left(\tfrac67\right)^2 = \frac{4 + 9 + 36}{49} = 1\ ✓$$

**Answer:** $A = 7$, $\hat A = (2, -3, 6)/7$, angles $73.4^\circ$, $115.4^\circ$, $31.0^\circ$.

### Example 5 — Angle between vectors
**Given:**
- $\vec A = \hat\imath + 2\hat\jmath + 3\hat k$
- $\vec B = 3\hat\imath - \hat\jmath + 2\hat k$

**Find:** the angle between them.

**Solution:**

**Step 1 — Dot product.**

$$\vec A\cdot\vec B = (1)(3) + (2)(-1) + (3)(2) = 7$$

**Step 2 — Magnitudes.**

$$A = B = \sqrt{14}$$

**Step 3 — Angle.**

$$\cos\theta = \frac{\vec A\cdot\vec B}{AB} = \frac{7}{14} = 0.5\ \Rightarrow\ \theta = 60^\circ$$

**Answer:** $\theta = 60^\circ$.

### Example 6 — Work as a dot product
**Given:**
- $\vec F = (4\hat\imath - 2\hat\jmath + 5\hat k)$ N (constant)
- $\Delta\vec r = (3\hat\imath + 2\hat\jmath + \hat k)$ m

**Find:** the work done.

**Solution:**

**Step 1 — Work is the dot product of force and displacement.**

$$W = \vec F\cdot\Delta\vec r = (4)(3) + (-2)(2) + (5)(1) = 12 - 4 + 5 = 13\ \text{N·m} = 13\ \text{J}$$

**Check:** units N·m = J ✓. The angle between $\vec F$ and $\Delta\vec r$:

$$\cos\theta = \frac{13}{\sqrt{45}\sqrt{14}} = 0.518\ \Rightarrow\ \theta = 58.8^\circ$$

It is acute, so the work is positive ✓.

**Answer:** $W = 13$ J.

### Example 7 — Cross product and area
**Given:**
- $\vec A = 2\hat\imath - \hat\jmath + 3\hat k$
- $\vec B = \hat\imath + 4\hat\jmath - 2\hat k$

**Find:**
- $\vec A\times\vec B$
- the area of the triangle formed by them

**Solution:**

**Step 1 — Cross product by components.**

$$\vec A\times\vec B = [(-1)(-2) - (3)(4)]\hat\imath + [(3)(1) - (2)(-2)]\hat\jmath + [(2)(4) - (-1)(1)]\hat k$$

$$\vec A\times\vec B = -10\hat\imath + 7\hat\jmath + 9\hat k$$

**Step 2 — Magnitude (area of the parallelogram).**

$$\lvert\vec A\times\vec B\rvert = \sqrt{100 + 49 + 81} = \sqrt{230} = 15.2$$

**Step 3 — Triangle area is half the parallelogram.**

$$\text{Area} = \tfrac12(15.2) = 7.58\ \text{(square units)}$$

**Check:** the result must be perpendicular to both vectors.

$$(\vec A\times\vec B)\cdot\vec A = -20 - 7 + 27 = 0\ ✓$$

$$(\vec A\times\vec B)\cdot\vec B = -10 + 28 - 18 = 0\ ✓$$

**Answer:** $\vec A\times\vec B = -10\hat\imath + 7\hat\jmath + 9\hat k$, area $= 7.58$.

### Example 8 — Torque
**Given:**
- $\vec F = 20\hat k$ N
- Applied at $\vec r = (0.5\hat\imath + 0.3\hat\jmath)$ m

**Find:** the torque about the origin.

**Solution:**

**Step 1 — Torque is $\vec r\times\vec F$.**

$$\vec\tau = [(0.3)(20) - 0]\hat\imath + [0 - (0.5)(20)]\hat\jmath + 0\hat k = (6\hat\imath - 10\hat\jmath)\ \text{N·m}$$

**Step 2 — Magnitude.**

$$\tau = \sqrt{36 + 100} = 11.7\ \text{N·m}$$

**Check:** $\vec\tau\perp\vec r$ since $3 - 3 = 0$ ✓, and $\vec\tau\perp\vec F$ ✓. Because $\vec r\perp\vec F$, the magnitude equals $rF$:

$$0.583\times20 = 11.7\ \text{N·m}\ ✓$$

**Answer:** $\vec\tau = (6\hat\imath - 10\hat\jmath)$ N·m, $\tau = 11.7$ N·m.

### Example 9 — Calculus kinematics (derivative)
**Given:**
- $x(t) = 3t^3 - 2t^2 + 5$ (SI units)

**Find:** $v$ and $a$ at $t = 2$ s.

**Solution:**

**Step 1 — Differentiate for velocity.**

$$v = \frac{dx}{dt} = 9t^2 - 4t$$

**Step 2 — Differentiate again for acceleration.**

$$a = \frac{dv}{dt} = 18t - 4$$

**Step 3 — Evaluate at $t = 2$ s.**

$$v = 36 - 8 = 28\ \text{m/s}$$

$$a = 36 - 4 = 32\ \text{m/s}^2$$

**Check:** the units of $9t^2$ are m/s, so the coefficient 9 has units m/s³ ✓.

**Answer:** $v = 28$ m/s, $a = 32$ m/s².

### Example 10 — Integral as area
**Given:**
- $v(t) = 4t - t^2$ (m/s)
- $0\le t\le3$ s

**Find:**
- displacement
- average velocity

**Solution:**

**Step 1 — Displacement is the integral of velocity.**

$$\Delta x = \int_0^3(4t - t^2)\,dt = \left[2t^2 - \frac{t^3}{3}\right]_0^3 = 18 - 9 = 9\ \text{m}$$

**Step 2 — Average velocity.**

$$\bar v = \frac{9}{3} = 3\ \text{m/s}$$

**Check:** $v$ rises from 0 to a peak of $4$ m/s at $t = 2$ s, then falls to $3$ m/s, so an average of $3$ m/s is plausible ✓.

**Answer:** $\Delta x = 9$ m, $\bar v = 3$ m/s.

### Example 11 — Small-angle approximation: the Moon's angular size
**Given:**
- Moon's diameter $D = 3474$ km
- Distance $d = 384\,400$ km

**Find:** the angle it subtends.

**Solution:**

**Step 1 — Exact relation.**

$$\tan\frac\theta2 = \frac{D}{2d}$$

**Step 2 — For a tiny angle, $\tan x\approx x$, so $\theta\approx D/d$.**

$$\theta\approx\frac{3474}{384\,400} = 9.04\times10^{-3}\ \text{rad} = 0.518^\circ$$

This is about 31 arcminutes.

**Check:** the Sun has nearly the same angular size, which is why total solar eclipses are possible. The relative approximation error is of order $\theta^2/12\sim10^{-5}$ — utterly negligible ✓.

**Answer:** $\theta\approx9.04\times10^{-3}$ rad $= 0.518^\circ$.

### Example 12 — Binomial approximation: gravity at altitude
**Given:**
- $g = 9.8$ m/s² at the surface
- $g(h) = g(1 + h/R)^{-2}$ with $R = 6371$ km
- $h = 10$ km

**Find:** $g$ at $h = 10$ km.

**Solution:**

**Step 1 — Check that the ratio is small.**

$$\frac hR = \frac{10}{6371} = 1.57\times10^{-3}\ll1$$

**Step 2 — Apply the binomial approximation $(1 + x)^n\approx1 + nx$.**

$$\left(1 + \frac hR\right)^{-2}\approx1 - \frac{2h}{R} = 1 - 3.14\times10^{-3}$$

**Step 3 — Multiply.**

$$g(h)\approx9.8(0.99686) = 9.769\ \text{m/s}^2$$

**Check:** the exact value is

$$\frac{9.8}{(1.001570)^2} = 9.7692\ \text{m/s}^2\ ✓$$

This is a drop of about 0.3% at airliner height.

**Answer:** $g\approx9.769$ m/s².

### Example 13 — Vector calculus: velocity from position
**Given:**
- $\vec r(t) = (2t\,\hat\imath + (t^2 - 3t)\hat\jmath)$ m

**Find:**
- $\vec v$, $\vec a$ and the speed at $t = 1$ s
- the time when the velocity is purely in the $x$ direction

**Solution:**

**Step 1 — Differentiate position for velocity.**

$$\vec v = \frac{d\vec r}{dt} = [2\hat\imath + (2t - 3)\hat\jmath]\ \text{m/s}$$

**Step 2 — Differentiate again for acceleration.**

$$\vec a = 2\hat\jmath\ \text{m/s}^2$$

**Step 3 — Evaluate at $t = 1$ s.**

$$\vec v = (2\hat\imath - \hat\jmath)\ \text{m/s}$$

$$\text{speed} = \sqrt{4 + 1} = 2.24\ \text{m/s}$$

**Step 4 — Purely horizontal velocity requires $v_y = 0$.**

$$2t - 3 = 0\ \Rightarrow\ t = 1.5\ \text{s},\qquad\vec v = 2\hat\imath\ \text{m/s}$$

**Check:** $\vec a$ is constant and upward in $y$, so the $y$-motion is a parabola with minimum $y$ at $t = 1.5$ s ✓.

**Answer:** $\vec v = (2, -1)$ m/s, $\vec a = (0, 2)$ m/s², speed $2.24$ m/s; $v_y = 0$ at $t = 1.5$ s.

### Example 14 — Separation of variables
**Given:**
- $dv/dt = -kv$ with $k = 0.50\ \text{s}^{-1}$
- $v(0) = 8.0$ m/s

**Find:** $v(t)$ and the speed at $t = 2.0$ s.

**Solution:**

**Step 1 — Separate variables.**

$$\frac{dv}{v} = -k\,dt$$

**Step 2 — Integrate from $v_0$ to $v$.**

$$\ln\frac{v}{v_0} = -kt\ \Rightarrow\ v = v_0e^{-kt}$$

**Step 3 — Evaluate at $t = 2.0$ s.**

$$v = 8.0\,e^{-0.50(2.0)} = 8.0(0.368) = 2.9\ \text{m/s}$$

**Check:** $kt$ is dimensionless ✓; the speed decreases monotonically ✓.

**Answer:** $v(t) = 8.0\,e^{-0.50t}$ m/s, so $v(2.0\ \text{s}) = 2.9$ m/s.

---

## Common Mistakes
- **Adding magnitudes** of vectors instead of components: $\lvert\vec A + \vec B\rvert = A + B$ only when parallel.
- **Mixing sin and cos** in components: $A\cos\theta$ is the component *adjacent* to the angle $\theta$. Always sketch and label the angle.
- **Losing the sign** of a component, or using $\tan^{-1}$ without checking the quadrant.
- **Using degrees in series or calculus formulas.** $\sin\theta\approx\theta$ and $d(\sin\theta)/d\theta = \cos\theta$ hold only in radians. Set the calculator mode.
- **Confusing the two products:** the dot product gives a scalar and equals zero for perpendicular vectors; the cross product gives a vector and equals zero for parallel vectors.
- **Cross product order:** $\vec A\times\vec B = -\vec B\times\vec A$; reversing the order flips the direction.
- **Dividing by a vector** or writing $\vec A\cdot\vec B\cdot\vec C$; neither is defined.
- **Treating $\vec A - \vec B$ as $A - B$:** the magnitude is $\sqrt{A^2 + B^2 - 2AB\cos\theta}$.
- **Forgetting the chain rule,** e.g. differentiating $\sin(3t)$ as $\cos(3t)$ instead of $3\cos3t$.
- **Dropping the constant of integration** (or initial conditions). Definite integrals avoid this issue; indefinite integrals need $x_0$, $v_0$.
- **Using a small-angle approximation at large angles:** 30° ($0.52$ rad) is already off by almost 5% for $\sin\theta\approx\theta$.

---

## Practice Sets

### Level A — Basic
1. Find the horizontal and vertical components of a velocity of 20 m/s directed $30^\circ$ above the horizontal.
2. Find the magnitude and direction (measured from $+x$) of $\vec A = -3\hat\imath + 4\hat\jmath$.
3. Add $\vec A = 2\hat\imath + 3\hat\jmath$ and $\vec B = -\hat\imath + 5\hat\jmath$.
4. Find $\vec A\cdot\vec B$ for $\vec A = \hat\imath + 2\hat\jmath + 3\hat k$, $\vec B = 4\hat\imath - 5\hat\jmath + 6\hat k$.
5. Find $\vec A\times\vec B$ for $\vec A = \hat\imath + 2\hat\jmath$, $\vec B = 3\hat\imath + \hat\jmath$.
6. Find the unit vector along $3\hat\imath + 4\hat\jmath + 12\hat k$.
7. A person walks 6 km north and then 8 km east. Find the magnitude and direction of the displacement and the total distance.
8. Differentiate $f(t) = 5t^4 - 3t + 2$.
9. Evaluate $\int_0^2(3t^2 + 2)\,dt$.
10. Estimate $\sin3^\circ$ using the small-angle approximation.
11. Find the angle between $\hat\imath$ and $\hat\imath + \hat\jmath$.
12. Which of the following are vectors: mass, velocity, speed, force, energy, torque, temperature?

### Level B — Standard
1. Three forces act on a particle: $10$ N along $0^\circ$, $15$ N along $120^\circ$ and $8$ N along $240^\circ$ (angles from $+x$). Find the resultant force.
2. Find $\vec C$ such that $\vec A + \vec B + \vec C = 0$ for $\vec A = 2\hat\imath - \hat\jmath$, $\vec B = -5\hat\imath + 3\hat\jmath$.
3. Find the angle between $\vec A = 2\hat\imath - \hat\jmath + 2\hat k$ and $\vec B = \hat\imath + 2\hat\jmath + 2\hat k$.
4. Find the scalar and vector projections of $\vec A = 3\hat\imath + 4\hat\jmath$ on $\vec B = \hat\imath + \hat\jmath + \hat k$.
5. Find the area of the triangle with vertices $(0,0,0)$, $(2,0,1)$, $(1,3,0)$.
6. A force $(3\hat\imath + 4\hat\jmath)$ N acts at $(2\hat\imath - \hat\jmath)$ m. Find the torque about the origin.
7. A person walks 100 m at $30^\circ$ north of east, then 60 m at $45^\circ$ west of north. Find the net displacement (magnitude and direction from east).
8. A particle has $v(t) = 3t^2 - 12t + 9$ (SI). Find the times when $v = 0$, the acceleration at these times, and the displacement over $0\le t\le3$ s.
9. Find the maximum of $f(x) = xe^{-x}$ for $x > 0$.
10. For a pendulum of amplitude $10^\circ$, find the percentage error in using $\sin\theta\approx\theta$.
11. Use the binomial approximation to estimate (a) $\sqrt{1.06}$, (b) $(1.05)^{-2}$, (c) $(0.98)^5$ and compare with the exact values.
12. For $x = A\sin(\omega t + \phi)$ with $A = 0.20$ m, $\omega = 5.0$ rad/s, find $v$, $a$ in terms of $x$, and the maximum speed and acceleration.

### Level C — Challenge
1. Prove Lagrange's identity $\lvert\vec A\times\vec B\rvert^2 + (\vec A\cdot\vec B)^2 = A^2B^2$, and use it to find $\lvert\vec A\times\vec B\rvert$ if $A = 3$, $B = 4$, $\vec A\cdot\vec B = 6$.
2. Verify $\vec A\times(\vec B\times\vec C) = \vec B(\vec A\cdot\vec C) - \vec C(\vec A\cdot\vec B)$ for $\vec A = (1,2,0)$, $\vec B = (0,1,3)$, $\vec C = (2,0,1)$.
3. Two vectors of magnitudes 3 and 5 have a resultant of magnitude 7. Find the angle between them and the magnitude of their difference. Then show that if $\lvert\vec A\rvert = \lvert\vec B\rvert$, the vectors $\vec A + \vec B$ and $\vec A - \vec B$ are perpendicular.
4. Find the volume of the parallelepiped spanned by $\vec a = (1,2,3)$, $\vec b = (0,1,4)$, $\vec c = (5,6,0)$. What would a zero volume imply?
5. A particle moves with $\vec r = R(\cos\omega t\,\hat\imath + \sin\omega t\,\hat\jmath)$. Find $\vec v$ and $\vec a$, show that $\vec v\perp\vec r$, and that $\vec a = -\omega^2\vec r$ and $a = v^2/R$. Then show in general that if $\lvert\vec r\rvert$ is constant, $\vec r\cdot\vec v = 0$.
6. (**Binomial / tidal-style**) For $d\ll r$ show that $\dfrac{1}{(r - d/2)^2} - \dfrac{1}{(r + d/2)^2}\approx\dfrac{2d}{r^3}$. If $r = 3.84\times10^8$ m and $d = 1.27\times10^7$ m (Earth's diameter), find the percentage by which the Moon's pull on the near side of Earth exceeds that on the far side (relative to the pull at the centre). 
7. (**Optimisation**) A block of mass $m$ is dragged along a rough horizontal floor by a force $F$ at an angle $\theta$ above the horizontal. Balancing forces for constant velocity with friction coefficient $\mu$: $F\cos\theta = \mu(mg - F\sin\theta)$. Find the angle that minimises $F$ and the minimum force.
8. (**Exponential decay of speed**) A body moving in a viscous fluid satisfies $dv/dt = -v/\tau$ with $v(0) = v_0$. (a) Find $v(t)$ and $x(t)$. (b) Using $a = v\,dv/dx$, show that $v = v_0 - x/\tau$. (c) Find the total distance it can ever travel.

---

## Chapter Summary
- Vectors have magnitude and direction and add by the parallelogram (head-to-tail) rule; scalars add arithmetically.
- Components: $A_x = A\cos\theta$, $A_y = A\sin\theta$; $A = \sqrt{A_x^2 + A_y^2 + A_z^2}$. Add vectors component by component.
- Resultant of two vectors at angle $\varphi$: $R^2 = A^2 + B^2 + 2AB\cos\varphi$.
- Dot product: $\vec A\cdot\vec B = AB\cos\theta = A_xB_x + A_yB_y + A_zB_z$ (scalar; projection, work, angle).
- Cross product: $\lvert\vec A\times\vec B\rvert = AB\sin\theta$, direction by the right-hand rule, determinant form (vector; area, torque).
- Scalar triple product gives volume; BAC–CAB rule for the vector triple product.
- Derivative = slope = rate of change; integral = area = accumulated change. Rules: power, product, chain. Vector functions are differentiated and integrated component by component.
- For a constant-length vector, $\vec A\cdot d\vec A/dt = 0$.
- Small angles (in radians): $\sin\theta\approx\tan\theta\approx\theta$, $\cos\theta\approx1 - \theta^2/2$; binomial: $(1 + x)^n\approx1 + nx$.

## Formula Sheet
| Item | Equation |
|---|---|
| Components | $A_x = A\cos\theta,\ A_y = A\sin\theta$; $A = \sqrt{A_x^2 + A_y^2}$, $\tan\theta = A_y/A_x$ |
| Unit vector | $\hat A = \vec A/A$ |
| Direction cosines | $\cos^2\alpha + \cos^2\beta + \cos^2\gamma = 1$ |
| Resultant | $R^2 = A^2 + B^2 + 2AB\cos\varphi$ |
| Dot product | $\vec A\cdot\vec B = AB\cos\theta = \sum A_iB_i$ |
| Cross product | $\lvert\vec A\times\vec B\rvert = AB\sin\theta$; $\vec A\times\vec B = \det[\hat\imath\hat\jmath\hat k;\ A;\ B]$ |
| Triple products | $\vec A\cdot(\vec B\times\vec C) = $ volume; $\vec A\times(\vec B\times\vec C) = \vec B(\vec A\cdot\vec C) - \vec C(\vec A\cdot\vec B)$ |
| Derivative | $f' = \lim_{\Delta t\to0}\Delta f/\Delta t$; $(t^n)' = nt^{n-1}$; $(\sin\omega t)' = \omega\cos\omega t$; $(e^{kt})' = ke^{kt}$ |
| Chain / product | $\dfrac{dy}{dt} = \dfrac{dy}{du}\dfrac{du}{dt}$; $(fg)' = f'g + fg'$ |
| Integral | $\int t^n\,dt = \frac{t^{n+1}}{n+1}$; $\int_a^bf\,dt = F(b) - F(a)$ |
| Small angle | $\sin\theta\approx\tan\theta\approx\theta$, $\cos\theta\approx1 - \theta^2/2$ |
| Binomial | $(1 + x)^n\approx1 + nx$ for $\lvert x\rvert\ll1$ |

## Answer Key

### Level A
- **A1.** $v_x = 20\cos30^\circ = 17.3$ m/s, $v_y = 20\sin30^\circ = 10.0$ m/s
- **A2.** $A = 5$, angle $= 180^\circ - 53.1^\circ = 126.9^\circ$ from $+x$
- **A3.** $\hat\imath + 8\hat\jmath$
- **A4.** $4 - 10 + 18 = 12$
- **A5.** $\vec A\times\vec B = [(1)(1) - (2)(3)]\hat k = -5\hat k$
- **A6.** $(3\hat\imath + 4\hat\jmath + 12\hat k)/13$
- **A7.** $10$ km at $53.1^\circ$ east of north; distance $14$ km
- **A8.** $20t^3 - 3$
- **A9.** $[t^3 + 2t]_0^2 = 8 + 4 = 12$
- **A10.** $3^\circ = 0.0524$ rad, so $\sin3^\circ\approx0.0524$ (true value 0.05234)
- **A11.** $45^\circ$
- **A12.** velocity, force, torque

### Level B
- **B1.** $R_x = 10 - 7.5 - 4 = -1.5$ N, $R_y = 12.99 - 6.93 = 6.06$ N
  - $R = 6.24$ N at $103.9^\circ$ from $+x$
- **B2.** $\vec C = 3\hat\imath - 2\hat\jmath$
- **B3.** $\vec A\cdot\vec B = 2 - 2 + 4 = 4$, $A = B = 3$
  - $\cos\theta = 4/9$, $\theta = 63.6^\circ$
- **B4.** $\vec A\cdot\vec B = 7$
  - scalar projection $= 7/\sqrt3 = 4.04$
  - vector projection $= \tfrac73(\hat\imath + \hat\jmath + \hat k)$
- **B5.** $\vec a\times\vec b = (-3, 1, 6)$
  - magnitude $\sqrt{46} = 6.78$
  - area $= 3.39$
- **B6.** $\tau_z = xF_y - yF_x = (2)(4) - (-1)(3) = 11$ N·m, along $+\hat k$
- **B7.** $\vec d_1 = (86.6, 50)$ m, $\vec d_2 = (-42.4, 42.4)$ m
  - sum $(44.2, 92.4)$ m
  - $102$ m at $64.4^\circ$ north of east
- **B8.** $3(t - 1)(t - 3) = 0$: $t = 1$ s and $3$ s
  - $a = 6t - 12$: $-6$ m/s² and $+6$ m/s²
  - $\Delta x = [t^3 - 6t^2 + 9t]_0^3 = 27 - 54 + 27 = 0$ m
- **B9.** $f' = e^{-x}(1 - x) = 0\Rightarrow x = 1$
  - $f_{\max} = 1/e = 0.368$ ($f'' < 0$)
- **B10.** $10^\circ = 0.17453$ rad, $\sin10^\circ = 0.17365$; error $= 0.51\%$
- **B11.**
  - (a) $1.03$ (exact $1.0296$)
  - (b) $1 - 0.10 = 0.90$ (exact $0.9070$)
  - (c) $1 - 0.10 = 0.90$ (exact $0.9039$)
- **B12.** $v = A\omega\cos(\omega t + \phi)$, $a = -\omega^2x$
  - $v_{\max} = 1.0$ m/s
  - $a_{\max} = \omega^2A = 5.0$ m/s²

### Level C
- **C1.** $\lvert\vec A\times\vec B\rvert = 6\sqrt3 = 10.4$
  - $\lvert\vec A\times\vec B\rvert^2 = A^2B^2\sin^2\theta = A^2B^2 - (AB\cos\theta)^2$
  - With the data: $144 - 36 = 108$
- **C2.** both sides equal $(-4, 2, 4)$ ✓
  - $\vec B\times\vec C = (1, 6, -2)$, so LHS $= (-4, 2, 4)$
  - $\vec B(\vec A\cdot\vec C) = 2(0,1,3) = (0,2,6)$
  - $\vec C(\vec A\cdot\vec B) = 2(2,0,1) = (4,0,2)$
  - Difference $(-4, 2, 4)$ ✓
- **C3.** $\varphi = 60^\circ$, $\lvert\vec A - \vec B\rvert = 4.36$
  - $49 = 9 + 25 + 30\cos\varphi\Rightarrow\cos\varphi = 0.5$
  - $\lvert\vec A - \vec B\rvert^2 = 34 - 15 = 19$
  - $(\vec A + \vec B)\cdot(\vec A - \vec B) = A^2 - B^2 = 0$
- **C4.** volume $= 1$; zero volume means the vectors are coplanar
  - $\vec b\times\vec c = (-24, 20, -5)$
  - $\vec a\cdot(\vec b\times\vec c) = -24 + 40 - 15 = 1$
- **C5.** $\vec v = R\omega(-\sin\omega t\,\hat\imath + \cos\omega t\,\hat\jmath)$, $\vec a = -\omega^2\vec r$, $a = v^2/R$
  - $\vec r\cdot\vec v = 0$
  - $a = R\omega^2 = (R\omega)^2/R = v^2/R$
  - In general, $\frac{d}{dt}(\vec r\cdot\vec r) = 2\vec r\cdot\vec v = 0$
- **C6.** $6.6\%$
  - $(1 - \tfrac{d}{2r})^{-2}\approx1 + d/r$ and $(1 + \tfrac{d}{2r})^{-2}\approx1 - d/r$
  - Difference $\frac{1}{r^2}(2d/r)$
  - Relative to the central pull $1/r^2$: $2d/r = 2(1.27\times10^7)/(3.84\times10^8) = 0.066$
- **C7.** $\theta = \tan^{-1}\mu$, $F_{\min} = \mu mg/\sqrt{1 + \mu^2}$
  - $F = \mu mg/(\cos\theta + \mu\sin\theta)$
  - The denominator is largest when $\tan\theta = \mu$
- **C8.** (a) $v = v_0e^{-t/\tau}$, $x = v_0\tau(1 - e^{-t/\tau})$; (b) $v = v_0 - x/\tau$; (c) $v_0\tau$
  - (b) $v\,dv/dx = -v/\tau\Rightarrow dv = -dx/\tau$, so $v = v_0 - x/\tau$
  - (c) $v\to0$ at $x = v_0\tau$, the same as $x(\infty)$
