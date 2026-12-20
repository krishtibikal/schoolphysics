# Chapter 11 — Static Equilibrium and Elasticity
*Grade 11*

## Learning Goals
By the end of this chapter you will be able to:
- State and apply the two conditions for static equilibrium of a rigid body: zero net force and zero net torque about any point.
- Compute torque as a vector product and choose a pivot cleverly to eliminate unknown forces.
- Locate the centre of mass and centre of gravity of discrete and composite bodies, and use integrals for continuous ones.
- Solve classic statics problems: beams, hinged booms with cables, ladders with friction, and concurrent-force (cable) problems.
- Classify equilibrium as stable, unstable or neutral, and find the tipping angle of a body on a plane.
- Define stress and strain and explain the stress–strain curve (proportional limit, elastic limit, yield, ultimate strength, fracture).
- Use Young's modulus, the bulk modulus and the shear modulus, and Hooke's law for a wire or rod, including the "spring constant" $k=YA/L$.
- Derive and use the elastic potential energy stored in a deformed body, $U=\tfrac12 F\,\Delta L$ and the energy density $u=\tfrac12\sigma\varepsilon$.
- Handle non-uniform deformation (a rod under its own weight, a tapered wire, a rotating rod) with integrals.

## Key Terms
**static equilibrium**, **torque**, **lever arm**, **couple**, **centre of mass**, **centre of gravity**, **stable / unstable / neutral equilibrium**, **normal reaction**, **limiting friction**, **stress**, **tensile / compressive / shear stress**, **strain**, **Hooke's law**, **Young's modulus**, **bulk modulus**, **compressibility**, **shear modulus**, **proportional limit**, **elastic limit**, **yield point**, **ultimate tensile strength**, **elastic potential energy**, **energy density**, **safety factor**.

---

## 1. What Does "Equilibrium" Mean?
A bridge, a bookshelf and a standing person all share one property: they are **not accelerating**, neither translating nor rotating. Statics is the study of such bodies. Engineers use it to decide how thick a cable must be, how steep a ladder may lean, and how much a beam sags.

In [Chapter 5](../grade-11/005-newton-laws.md) a body was usually reduced to a point. A point has no orientation, so it cannot rotate. A **rigid body** has size and shape; forces applied at different places can tilt it without moving its centre. We therefore need a second condition, about rotation.

A rigid body is in **static equilibrium** when its centre of mass is at rest and it is not rotating. Newton's second law for translation and for rotation then gives two requirements:

$$\sum \vec F = \vec 0 \qquad\text{and}\qquad \sum \vec\tau = \vec 0 \ \text{(about any point)}$$

In a plane (the usual case) this is three scalar equations: $\sum F_x=0$, $\sum F_y=0$ and $\sum\tau_z=0$. A planar statics problem can therefore determine **three** unknown forces. If more than three unknowns appear, the problem is *statically indeterminate* and the elasticity of the body must be used (Section 8).

## 2. Torque
The **torque** of a force $\vec F$ applied at position $\vec r$ (measured from a chosen point $O$) is

$$\vec\tau = \vec r\times\vec F,\qquad \tau = rF\sin\phi = F\,d_\perp = r_\perp F$$

where $\phi$ is the angle between $\vec r$ and $\vec F$, and $d_\perp=r\sin\phi$ is the **lever arm**: the perpendicular distance from $O$ to the *line of action* of the force. Its SI unit is N·m (not joule, even though the dimensions agree; torque is not energy). By the right-hand rule a counter-clockwise tendency in the page is $+\hat z$; a clockwise tendency is $-\hat z$.

**Why it works.** A door is opened easily by pushing far from the hinge and perpendicular to the door. Pushing along the door (towards the hinge) does nothing: $\phi=0$ gives $\sin\phi=0$. The torque measures the *turning effectiveness* of the force.

**A couple** is a pair of equal and opposite forces with different lines of action, separated by perpendicular distance $d$. Its net force is zero, yet its torque is $Fd$ about *every* point. Proof: forces $\vec F$ at $\vec r_1$ and $-\vec F$ at $\vec r_2$ give $\vec\tau=(\vec r_1-\vec r_2)\times\vec F$, which is independent of the origin. Turning a steering wheel with two hands is a couple.

### 2.1 Choosing the pivot
If $\sum\vec F=0$ and the torque vanishes about one point $P$, it vanishes about **every** point. Proof: the torque about another point $Q$ is $\vec\tau_Q=\vec\tau_P+\vec{QP}\times\sum\vec F$, and the last term is zero. So we are free to choose the point that makes the algebra easiest: put it where as many unknown forces as possible act, because those forces then have zero lever arm and drop out.

## 3. Centre of Mass and Centre of Gravity
The **centre of mass** (CM) of particles $m_i$ at $\vec r_i$ and of a continuous body is

$$\vec r_{\rm cm}=\frac{\sum m_i\vec r_i}{\sum m_i},\qquad \vec r_{\rm cm}=\frac1M\int \vec r\,dm$$

The weights of all the elements add up to a single force $M\vec g$ and, in a uniform field, their total torque about *any* point equals the torque of $M\vec g$ acting at the CM. Indeed $\sum \vec r_i\times m_i\vec g=(\sum m_i\vec r_i)\times\vec g=M\vec r_{\rm cm}\times\vec g$. The point at which the weight may be taken to act is the **centre of gravity** (CG). In a uniform gravitational field CG and CM coincide; for the size of any laboratory object they do, to extreme accuracy.

Useful results: uniform rod – midpoint; rectangle – intersection of diagonals; triangle – one third of the median from the base; semicircular lamina – $4R/3\pi$ from the diameter; solid hemisphere – $3R/8$ from the flat face; solid cone – $h/4$ from the base.

**Composite bodies and holes.** Treat a hole as a body of *negative* mass. If a body of mass $M_1$ with CM at $\vec r_1$ has a piece $M_2$ at $\vec r_2$ removed, the remainder has

$$\vec r_{\rm cm}=\frac{M_1\vec r_1-M_2\vec r_2}{M_1-M_2}.$$

**Continuous example.** A thin rod of length $L$ with linear density $\lambda=\lambda_0 x/L$ has mass $M=\int_0^L\lambda\,dx=\lambda_0L/2$ and
$$x_{\rm cm}=\frac1M\int_0^L x\,\lambda_0\frac xL\,dx=\frac{2}{\lambda_0L}\cdot\frac{\lambda_0L^2}{3}=\frac{2L}{3}.$$

## 4. Solving Statics Problems: A Procedure
1. Isolate the body and draw a **free-body diagram** with every force at its true point of application (weight at the CG).
2. Choose axes and write $\sum F_x=0$, $\sum F_y=0$.
3. Choose a pivot that removes unknowns; write $\sum\tau=0$.
4. Solve; check the signs. A negative answer means the force points opposite to the assumed direction.
5. Check limiting cases (zero load, very long beam) and units.

**Reaction at a hinge** is unknown in both magnitude and direction: use two components. A **smooth surface** exerts only a normal force; a **rough** one also exerts friction, bounded by $f\le\mu N$. A **cable** can pull only along its length.

**Three-force rule.** A body held by exactly three non-parallel coplanar forces is in equilibrium only if their lines of action meet at one point (otherwise the net torque about the intersection of two of them is non-zero). This quickly gives the direction of a hinge force.

## 5. Beams, Booms and Ladders

### 5.1 Beam on two supports
A uniform beam of weight $W_b$ and length $L$ rests on supports, with extra loads. Taking torques about one support gives the other support's force directly (Worked Example 1).

### 5.2 Hinged boom with cable
A horizontal uniform boom of length $L$ hinged to a wall is held by a cable at angle $\alpha$ above the boom at its end, and carries a load $W$ at the end. Torques about the hinge:
$$T\sin\alpha\,L=W_b\frac L2+WL\;\Rightarrow\;T=\frac{W_b/2+W}{\sin\alpha}.$$
Note how $T\to\infty$ as $\alpha\to0$: a nearly horizontal cable is a very inefficient support, which is why you cannot make a clothesline perfectly straight with a load in the middle.

### 5.3 The ladder
A uniform ladder of length $L$ and weight $W$ leans at angle $\theta$ to the floor against a **smooth** vertical wall (Figure 1).

![Free-body diagram of a ladder leaning on a smooth wall](assets/ch011-ladder.svg)

*Figure 1. Forces on a ladder. The wall exerts only a horizontal normal force; the floor exerts a normal force and friction.*

- Vertical: $N_2=W$.
- Horizontal: $f=N_1$.
- Torque about the foot: $N_1L\sin\theta=W\frac L2\cos\theta\Rightarrow N_1=\dfrac{W}{2\tan\theta}$.

The friction required equals $N_1$, and it cannot exceed $\mu N_2=\mu W$. The ladder is safe if

$$\mu\ge\frac1{2\tan\theta}\quad\Longleftrightarrow\quad\tan\theta\ge\frac1{2\mu}.$$

If a person of weight $W_p$ stands a distance $s$ up the ladder, the torque equation becomes $N_1L\sin\theta=\left(\frac W2L+W_ps\right)\cos\theta$, so $N_1=\dfrac{W/2+W_ps/L}{\tan\theta}$, and the ladder slips when this exceeds $\mu(W+W_p)$. Notice that climbing makes slipping *more* likely: the wall is pushed harder and the required friction rises.

**Why is a ladder at 75° safer than at 45°?** A steeper ladder has a smaller horizontal thrust on the wall ($N_1\propto\cot\theta$), hence less friction is needed.

## 6. Stability of Equilibrium
Equilibrium can be classified by what happens after a small disturbance.

| Type | After a small displacement | Potential energy of CG | Example |
|---|---|---|---|
| Stable | Restoring torque/force returns the body | Minimum | Ball in a bowl; a cone resting on its base |
| Unstable | Body moves further away | Maximum | Pencil balanced on its tip |
| Neutral | Body stays in new position | Constant | Ball on a level table; cone on its side |

For a body resting on a horizontal surface, the body is stable against tipping as long as the vertical line through the CG lands **inside the base of support**. If the base has width $b$ and the CG is a height $h$ above the base, the body just tips when tilted about an edge by the **critical angle**

$$\tan\theta_c=\frac{b/2}{h}$$

(Figure 2). A **low** CG and a **wide** base increase stability: racing cars are low and wide; double-decker buses are tested by tilting them to about 28° with a full upper deck.

![Block upright and at the critical tipping angle](assets/ch011-stability.svg)

*Figure 2. The block tips when the vertical through the CG passes the pivot edge.*

On an incline of angle $\alpha$ the same criterion gives tipping when $\tan\alpha=(b/2)/h$, if the body does not slide first. It slides first if $\tan\alpha=\mu$ is reached sooner, i.e. if $\mu<b/2h$.

## 7. Elasticity: Stress and Strain
No real body is perfectly rigid. A wire stretches under a load and returns to its original length when the load is removed: that property is **elasticity**. We measure the deformation by **strain** and the internal forces by **stress**.

### 7.1 Definitions
**Normal (tensile or compressive) stress** is the force per unit area, perpendicular to a cross-section:
$$\sigma=\frac FA\qquad[\text{Pa}=\text{N/m}^2].$$
**Tensile strain** is the fractional change in length:
$$\varepsilon=\frac{\Delta L}{L}\qquad[\text{dimensionless}].$$
**Shear stress** is the tangential force per area, $\tau=F_\parallel/A$, and **shear strain** is the angle of distortion, $\gamma\approx\tan\gamma=\Delta x/h$. **Volume stress** is the pressure change $\Delta P$ and **volume strain** is $\Delta V/V$.

### 7.2 The stress–strain curve
Pulling a metal wire slowly and plotting stress versus strain gives the curve in Figure 3.

![Stress-strain curve for a ductile metal](assets/ch011-stress-strain.svg)

*Figure 3. Typical curve for a ductile metal. Only the straight portion obeys Hooke's law.*

- **O to P:** stress is proportional to strain (**Hooke's law**). P is the *proportional limit*.
- **P to E:** the wire is still elastic (it recovers fully) but the curve is no longer straight. E is the *elastic limit*.
- **Beyond E:** permanent deformation (*plastic* flow). At the **yield point** the wire stretches considerably for little extra stress.
- **U:** the **ultimate tensile strength**, the highest stress reached; afterwards the wire "necks" and breaks at F.

A **brittle** material (glass, cast iron) breaks soon after the elastic region; a **ductile** one (copper, mild steel) has a long plastic region; an **elastomer** (rubber) is elastic over large strains but its curve is non-linear and shows *hysteresis*: the loading and unloading curves differ, and the enclosed area is energy lost as heat.

### 7.3 Moduli of elasticity
In the linear region the ratio stress/strain is a constant of the material, a **modulus of elasticity**.

**Young's modulus**
$$Y=\frac{\text{tensile stress}}{\text{tensile strain}}=\frac{F/A}{\Delta L/L}=\frac{FL}{A\,\Delta L}.$$

**Bulk modulus** (for pressure increase $\Delta P$ and volume change $\Delta V$)
$$B=-\frac{\Delta P}{\Delta V/V}\qquad\Big(\text{differentially }B=-V\frac{dP}{dV}\Big)$$
The minus sign makes $B$ positive since $\Delta V<0$ when $\Delta P>0$. The **compressibility** is $\kappa=1/B$.

**Shear modulus** (rigidity)
$$G=\frac{\text{shear stress}}{\text{shear strain}}=\frac{F_\parallel/A}{\Delta x/h}.$$

| Material | $Y$ (×10¹⁰ Pa) | $G$ (×10¹⁰ Pa) | $B$ (×10¹⁰ Pa) |
|---|---|---|---|
| Steel | 20 | 8 | 16 |
| Copper | 11 | 4.2 | 14 |
| Aluminium | 7 | 2.5 | 7 |
| Glass | 6 | 2.5 | 4 |
| Water | – | 0 | 0.22 |

A liquid or gas cannot sustain static shear, so $G=0$ and no Young's modulus applies; only $B$ is defined. Surprisingly, steel is *stiffer* than rubber by a factor of about $10^4$, even though steel can be stretched far less: stiffness is stress per strain, not how far something can stretch.

For isotropic solids the three moduli are related; for example $Y=3B(1-2\nu)=2G(1+\nu)$, where $\nu$ is **Poisson's ratio**, the ratio of lateral contraction to longitudinal extension ($\nu\approx0.3$ for metals).

### 7.4 Hooke's law for a wire
Rearranging $Y=FL/(A\Delta L)$,
$$F=\frac{YA}{L}\,\Delta L=k\,\Delta L,\qquad k=\frac{YA}{L}.$$
A wire is a spring whose constant is directly proportional to the cross-sectional area and inversely proportional to the length. Two wires in parallel add their constants; wires in series add their compliances ($1/k$). Cutting a wire in half doubles its $k$.

**Why $Y$ does not depend on shape.** Doubling the length of a wire doubles the extension for the same stress (more atomic bonds in series); doubling the area halves the stress (more bonds in parallel). $\sigma/\varepsilon$ cancels both effects and reflects only the interatomic force law.

**Microscopic picture.** Atoms in a solid sit near the minimum of the interatomic potential $U(r)$. For small displacements $U\approx U_0+\tfrac12\kappa_b(r-r_0)^2$, i.e. each bond is a spring of constant $\kappa_b$, and $Y\sim\kappa_b/r_0$. This explains why Hooke's law holds only for small strain.

## 8. Elastic Potential Energy
Stretch a wire slowly from $0$ to $\Delta L$. The force at extension $x$ is $kx$, so the work done (stored as potential energy) is

$$U=\int_0^{\Delta L}kx\,dx=\tfrac12k(\Delta L)^2=\tfrac12F\,\Delta L.$$

It is the area under the $F$–$x$ graph, a triangle. Dividing by the volume $AL$,

$$u=\frac UV=\frac12\frac FA\frac{\Delta L}L=\tfrac12\sigma\varepsilon=\frac{\sigma^2}{2Y}=\tfrac12Y\varepsilon^2.$$

The **energy density** has the units J/m³, the same as pressure. For general (non-uniform) strain, the stored energy is $\int u\,dV$.

**A suddenly applied load.** If a mass $m$ is attached to an unstretched wire and released, it falls through $x$ before momentarily stopping where $mgx=\tfrac12kx^2$, so $x_{\max}=2mg/k$: **twice** the static extension $mg/k$. Suddenly applied loads therefore produce double the stress of the same load applied gradually. This is why a bridge cable must be tested for dynamic loads.

**Statically indeterminate systems.** If a load is carried by two wires of different material attached in parallel and both must extend by the same amount, then $F_1/k_1=F_2/k_2$ with $F_1+F_2=F$. Statics alone cannot give $F_1$ and $F_2$; the compatibility condition (equal extensions) does.

### 8.1 Non-uniform deformation: integrals
When stress varies along the body, apply Hooke's law to a thin slice of thickness $dx$ and integrate:
$$d(\Delta L)=\frac{F(x)\,dx}{Y\,A(x)},\qquad \Delta L=\int_0^L\frac{F(x)}{YA(x)}\,dx.$$
*Rod hanging under its own weight.* At a distance $x$ from the bottom, the section supports the weight of the rod below it, $F=\rho gAx$. Then
$$\Delta L=\int_0^L\frac{\rho gAx}{YA}\,dx=\frac{\rho gL^2}{2Y}=\frac{(mg/2)L}{AY}.$$
The elongation is that of a rod carrying *half* its weight as an end load. The maximum stress is at the top, $\rho gL$; the **breaking length** (rod hanging until it breaks) is $L_{\max}=\sigma_{\max}/(\rho g)$.

### 8.2 Safety factor
Real structures are designed so that the working stress is a fraction of the ultimate strength: $\sigma_{\rm design}=\sigma_{U}/n$ where $n$ (typically 3 to 10) is the **safety factor**. It covers dynamic loads, flaws and corrosion.

---

## Worked Examples

### Example 1 — Beam on two supports

**Given:**
- Uniform beam, $L = 6.0$ m, $m = 40$ kg, centre at $x = 3.0$ m
- Supports at $x = 0$ and $x = 5.0$ m
- Person of $60$ kg at $x = 4.0$ m

**Find:** support forces $N_1$ and $N_2$.

**Solution:**

**Step 1 — Torques about the left support.** This pivot removes $N_1$. Counter-clockwise is positive.

$$N_2(5.0) - (40)(9.8)(3.0) - (60)(9.8)(4.0) = 0$$

**Step 2 — Solve for $N_2$.**

$$N_2 = \frac{1176 + 2352}{5.0} = 705.6\ \text{N}$$

**Step 3 — Vertical balance gives $N_1$.**

$$N_1 = (100)(9.8) - 705.6 = 274.4\ \text{N}$$

**Check:** Take torques about the right support. The beam's weight acts $2.0$ m to its left and the person's $1.0$ m to its left, balancing $N_1$ at $5.0$ m.

$$5.0\,N_1 = (40)(9.8)(2.0) + (60)(9.8)(1.0) = 784 + 588 = 1372\ \text{N·m}$$

$$N_1 = 274.4\ \text{N}\ ✓$$

**Answer:** $N_1 = 274.4$ N, $N_2 = 705.6$ N.

### Example 2 — Ladder on a smooth wall

**Given:**
- Uniform ladder, $L = 5.0$ m, $m = 20$ kg
- $\theta = 60^\circ$ with the floor

**Find:**
- wall force
- floor forces
- minimum friction coefficient

**Solution:**

**Step 1 — Weight and floor normal force.**

$$W = (20)(9.8) = 196\ \text{N}\quad\Rightarrow\quad N_2 = 196\ \text{N}$$

**Step 2 — Wall force from torques about the foot.**

$$N_1 = \frac{W}{2\tan\theta} = \frac{196}{2(1.732)} = 56.6\ \text{N}$$

**Step 3 — Friction at the floor.** It must balance the wall's horizontal push.

$$f = N_1 = 56.6\ \text{N}$$

**Step 4 — Minimum friction coefficient.**

$$\mu_{\min} = \frac{f}{N_2} = 0.289 = \frac{1}{2\tan60^\circ}$$

**Check:** A $60^\circ$ ladder is steep, so a small $\mu$ suffices; at $\theta = 45^\circ$ we would need $\mu = 0.5$ ✓

**Answer:** $N_1 = 56.6$ N (wall), $N_2 = 196$ N and $f = 56.6$ N (floor), $\mu_{\min} = 0.289$.

### Example 3 — Climbing the ladder

**Given:**
- Ladder of Example 2 ($m = 20$ kg, $\theta = 60^\circ$)
- Man of $M = 80$ kg
- Floor $\mu = 0.40$

**Find:** how far along the ladder he can climb.

**Solution:**

**Step 1 — Wall force.** Let $x = s/L$ be the fraction climbed. Torque about the foot gives

$$N_1 = \frac{W/2 + W_px}{\tan\theta} = \frac{98 + 784x}{1.732}\ \text{N}$$

**Step 2 — Maximum friction.** The floor normal force supports both weights.

$$N_2 = (100)(9.8) = 980\ \text{N},\qquad f_{\max} = 0.40(980) = 392\ \text{N}$$

**Step 3 — Require $N_1 \le f_{\max}$.**

$$98 + 784x \le 678.9\quad\Rightarrow\quad x \le 0.741$$

**Step 4 — Distance along the ladder.**

$$s = 0.741(5.0) = 3.7\ \text{m}$$

**Check:** At $x = 0$, $N_1 = 56.6$ N, well below $392$ N ✓

**Answer:** He can climb $74\%$ of the length, $s = 3.7$ m.

### Example 4 — Hinged boom with load

**Given:**
- Uniform boom, $L = 3.0$ m, $50$ kg, hinged at a wall
- Cable from the end to the wall makes $30^\circ$ with the boom
- $100$ kg load hangs from the end

**Find:**
- tension $T$
- hinge force

**Solution:**

**Step 1 — Torques about the hinge.**

$$T\sin30^\circ\,(3.0) = (50)(9.8)(1.5) + (100)(9.8)(3.0)$$

$$1.5\,T = 735 + 2940 = 3675\quad\Rightarrow\quad T = 2450\ \text{N}$$

**Step 2 — Horizontal hinge force.** It balances the horizontal pull of the cable.

$$H_x = T\cos30^\circ = 2121.8\ \text{N}\ \text{(directed away from the wall)}$$

**Step 3 — Vertical hinge force.**

$$H_y = 1470 - T\sin30^\circ = 1470 - 1225 = 245\ \text{N upward}$$

**Step 4 — Magnitude and direction.**

$$H = \sqrt{2121.8^2 + 245^2} = 2136\ \text{N}$$

$$\phi = \arctan\frac{245}{2121.8} = 6.6^\circ\ \text{above the boom}$$

**Check:** The total weight is $1470$ N and the cable carries $1225$ N vertically, leaving $245$ N for the hinge ✓

**Answer:** $T = 2450$ N; hinge force $2136$ N at $6.6^\circ$ above the boom.

### Example 5 — Lamp on two cables

**Given:**
- $20$ kg lamp, weight $196$ N
- Cables at $30^\circ$ and $45^\circ$ above the horizontal, on opposite sides

**Find:** both tensions.

**Solution:**

**Step 1 — Horizontal balance.**

$$T_1\cos30^\circ = T_2\cos45^\circ\quad\Rightarrow\quad T_2 = 1.2247\,T_1$$

**Step 2 — Vertical balance.**

$$T_1\sin30^\circ + T_2\sin45^\circ = 196\ \text{N}$$

$$T_1(0.5 + 0.866) = 196$$

**Step 3 — Solve.**

$$T_1 = 143.5\ \text{N}$$

$$T_2 = 1.2247(143.5) = 175.7\ \text{N}$$

**Check:** The vertical parts add up: $71.7 + 124.2 = 196$ N ✓. The $45^\circ$ cable carries more of the weight ($124$ N versus $72$ N), as expected for the steeper support.

**Answer:** $T_1 = 143.5$ N, $T_2 = 175.7$ N.

### Example 6 — Centre of mass with a hole

**Given:**
- Uniform disc of radius $R$ and mass $M$
- Circular hole of radius $R/2$ centred at $R/2$ from the disc's centre

**Find:** the CM of the remainder.

**Solution:**

**Step 1 — Mass of the hole.** Mass is proportional to area, so the hole has $\tfrac14$ of the full disc's mass.

$$m_{hole} = \frac{M}{4}$$

**Step 2 — Treat the hole as negative mass.**

$$x_{\rm cm} = \frac{M(0) - (M/4)(R/2)}{M - M/4} = -\frac{R}{6}$$

**Check:** The CM moved away from the missing material ✓

**Answer:** $R/6$ from the centre, on the side opposite the hole.

### Example 7 — Stretching a steel wire

**Given:**
- Steel wire, $L = 2.0$ m, diameter $0.80$ mm, $Y = 2.0\times10^{11}$ Pa
- Supports a $10$ kg mass

**Find:**
- stress
- strain
- extension
- stored energy

**Solution:**

**Step 1 — Area and force.**

$$A = \pi(0.40\times10^{-3})^2 = 5.03\times10^{-7}\ \text{m}^2$$

$$F = mg = 98\ \text{N}$$

**Step 2 — Stress.**

$$\sigma = \frac FA = \frac{98}{5.03\times10^{-7}} = 1.95\times10^8\ \text{Pa}$$

**Step 3 — Strain and extension.**

$$\varepsilon = \frac{\sigma}{Y} = 9.75\times10^{-4}$$

$$\Delta L = \varepsilon L = 1.95\times10^{-3}\ \text{m} = 1.95\ \text{mm}$$

**Step 4 — Stored energy.**

$$U = \tfrac12F\Delta L = \tfrac12(98)(1.95\times10^{-3}) = 0.0955\ \text{J}$$

**Check:** The energy density is $u = \sigma^2/2Y = 9.5\times10^4$ J/m³. Times the volume $AL = 1.005\times10^{-6}$ m³ this gives $0.0955$ J ✓. The stress is below steel's typical yield ($\sim2.5\times10^8$ Pa), so Hooke's law applies.

**Answer:** $\sigma = 1.95\times10^8$ Pa, $\varepsilon = 9.75\times10^{-4}$, $\Delta L = 1.95$ mm, $U = 0.0955$ J.

### Example 8 — Suddenly applied load

**Given:**
- The wire of Example 7
- The $10$ kg mass is attached with the wire just unstretched, then released from rest

**Find:** the maximum extension.

**Solution:**

**Step 1 — Spring constant of the wire.**

$$k = \frac{YA}{L} = \frac{(2.0\times10^{11})(5.03\times10^{-7})}{2.0} = 5.03\times10^4\ \text{N/m}$$

**Step 2 — Static extension for comparison.**

$$\frac{mg}{k} = 1.95\ \text{mm}$$

**Step 3 — Energy conservation.** The mass stops momentarily where its lost potential energy equals the stored elastic energy.

$$mgx = \tfrac12kx^2\quad\Rightarrow\quad x_{\max} = \frac{2mg}{k} = 3.90\ \text{mm}$$

**Step 4 — Peak stress.**

$$\sigma_{\max} = 3.9\times10^8\ \text{Pa}\ \text{(above yield!)}$$

**Check:** The same mass lowered gently was safe, but dropping it may break the wire ✓

**Answer:** $x_{\max} = 3.90$ mm, twice the static extension, with peak stress $3.9\times10^8$ Pa.

### Example 9 — Rod hanging under its own weight (calculus)

**Given:**
- Steel rod, $\rho = 7800$ kg/m³, $Y = 2.0\times10^{11}$ Pa, $L = 100$ m, hanging from its top
- Ultimate stress $4.0\times10^8$ Pa

**Find:**
- elongation
- breaking length

**Solution:**

**Step 1 — Elongation.**

$$\Delta L = \frac{\rho gL^2}{2Y} = \frac{(7800)(9.8)(100)^2}{4.0\times10^{11}} = 1.91\times10^{-3}\ \text{m}$$

**Step 2 — Breaking length.** The maximum stress is at the top, $\rho gL$.

$$L_{\max} = \frac{\sigma_U}{\rho g} = \frac{4.0\times10^8}{7800\times9.8} = 5.2\times10^3\ \text{m}$$

**Check:** $100$ m of steel stretches by only about $2$ mm. A steel cable hanging alone would break only beyond $5$ km, which is why very deep mine hoists use tapered cables ✓

**Answer:** $\Delta L = 1.91$ mm; breaking length $\approx5.2$ km.

### Example 10 — Tapered wire (calculus)

**Given:**
- Wire of length $L$ with cross-section $A(x) = A_0(1 + x/L)$
- Constant tension $F$

**Find:** its elongation.

**Solution:**

**Step 1 — Integrate Hooke's law along the wire.**

$$\Delta L = \int_0^L\frac{F\,dx}{YA_0(1+x/L)}$$

**Step 2 — Evaluate.**

$$\Delta L = \frac{FL}{YA_0}\ln2 = 0.693\,\frac{FL}{YA_0}$$

**Check:** The result lies between $FL/2YA_0$ (all area $2A_0$) and $FL/YA_0$ (all area $A_0$) ✓

**Answer:** $\Delta L = 0.693\,FL/(YA_0)$.

### Example 11 — Tipping of a box

**Given:**
- Uniform tall crate, base width $0.60$ m, height $1.80$ m
- On a rough ramp

**Find:** the angle at which it tips (if $\mu$ is large).

**Solution:**

**Step 1 — CG height.** The CG is $0.90$ m above the base.

**Step 2 — Critical angle.**

$$\tan\alpha_c = \frac{b/2}{h} = \frac{0.30}{0.90} = \frac13\quad\Rightarrow\quad\alpha_c = 18.4^\circ$$

**Step 3 — Tip or slide?** It tips rather than slides provided $\mu > 1/3$.

**Check:** A squat crate $1.8$ m wide and $1.8$ m tall has $\tan\alpha = 0.90/0.90 = 1$, i.e. $45^\circ$ ✓

**Answer:** $\alpha_c = 18.4^\circ$ (it tips if $\mu > 1/3$).

### Example 12 — Pressure at depth (bulk modulus)

**Given:**
- Sea water, $\rho = 1025$ kg/m³, $B = 2.3\times10^9$ Pa
- Depth $4000$ m

**Find:** the fractional volume decrease.

**Solution:**

**Step 1 — Pressure increase.**

$$\Delta P = \rho gh = (1025)(9.8)(4000) = 4.02\times10^7\ \text{Pa}$$

**Step 2 — Fractional volume change.**

$$\frac{|\Delta V|}{V} = \frac{\Delta P}{B} = \frac{4.02\times10^7}{2.3\times10^9} = 1.7\times10^{-2}$$

**Check:** Water is nearly incompressible ($1.7\%$ for about $400$ atmospheres), so treating its density as constant is reasonable for most problems ✓

**Answer:** about $1.7\%$.

---

## Common Mistakes
- Computing a torque with the full distance $r$ rather than the perpendicular lever arm $r\sin\phi$.
- Forgetting that a hinge or a rough floor exerts a force of unknown direction; use two components, not just a vertical force.
- Assuming friction equals $\mu N$ at all times. It equals $\mu N$ only at the verge of slipping; otherwise $f\le\mu N$ and is whatever equilibrium demands.
- Placing the weight of an extended body at its end instead of its CG, or forgetting the weight of the beam or ladder itself.
- Using a different pivot for each equation but not noticing that the three equations must still be independent.
- Mixing up stress with force, or strain with extension. Strain has no units.
- Using the diameter instead of the radius in $A=\pi r^2$ (a 4× error in stress).
- Forgetting the factor $\tfrac12$ in elastic energy: $U=\tfrac12F\Delta L$, *not* $F\Delta L$.
- Applying $Y$ to a liquid or $B$ to a wire stretched in one direction; each modulus belongs to its own kind of deformation.
- Believing that a larger Young's modulus means a material stretches more. It means it stretches *less*.

---

## Practice Sets

### Level A — Basic
1. A 40 kg child sits 1.5 m from the pivot of a light seesaw. Where must a 25 kg child sit on the other side to balance it?
2. A uniform metre stick is pivoted at its 50 cm mark. A 300 g mass hangs at the 15 cm mark. What mass hung at the 90 cm mark balances the stick?
3. A rod of diameter 2.0 cm carries a tensile force of 4.0 kN. Find the stress.
4. A 1.5 m wire stretches by 0.60 mm. What is the strain?
5. A 3.0 m wire of cross-section 1.0 mm² extends by 0.30 mm under a 20 N load. Find its Young's modulus.
6. Find the force constant of a copper wire ($Y=1.1\times10^{11}$ Pa) of length 1.0 m and area $2.0\times10^{-6}$ m².
7. A liquid with $B=2.0\times10^9$ Pa is subjected to an extra pressure of $2.0\times10^6$ Pa. By what fraction does the volume decrease? By how much does 500 cm³ of it shrink?
8. A tangential force of 500 N acts on the face of area 0.050 m² of a slab with $G=2.0\times10^7$ Pa. Find the shear strain.
9. A 40 N force acts 0.25 m from a pivot at 30° to the line joining the pivot and the point of application. Find the torque.
10. A uniform pole of mass 5.0 kg and length 2.0 m is hinged to a wall horizontally and supported at its far end by a vertical cord. Find the cord tension.
11. Particles of mass 2 kg at (0, 0), 3 kg at (4, 0) and 5 kg at (2, 6) (positions in m). Find the CM.
12. Find the energy stored in a wire of force constant $5.0\times10^4$ N/m stretched by 1.0 mm.

### Level B — Standard
1. A uniform 6.0 m ladder of mass 15 kg leans against a smooth wall with its foot 2.0 m from the wall. Find the wall force and the minimum $\mu$ at the floor.
2. A uniform 8.0 m beam of mass 200 kg rests on supports at its ends. A 500 kg car is 2.0 m from the left end. Find both support forces.
3. A 4.0 m uniform beam of mass 30 kg is hinged at a wall. A cable attached 3.0 m from the hinge makes 40° with the beam and supports it horizontally. A 50 kg load hangs from the end. Find the tension.
4. A steel wire, length 2.5 m and diameter 1.0 mm ($Y=2.0\times10^{11}$ Pa), carries a 30 kg mass. Find the extension.
5. A steel wire ($Y_s=2.0\times10^{11}$ Pa) and a copper wire ($Y_c=1.1\times10^{11}$ Pa), of equal length and cross-section, are fixed side by side to a rigid beam and a rigid bar, and carry a total load of 6200 N while extending equally. Find the load on each.
6. Water has compressibility $4.6\times10^{-10}$ Pa⁻¹. When the pressure is raised by $1.0\times10^7$ Pa, find the fractional change in volume and the new density if the initial density is 1000 kg/m³.
7. A uniform box 0.40 m wide and 1.20 m tall stands on a rough incline. At what incline angle does it tip?
8. A 20 kg sign hangs symmetrically from two cables each at 40° above the horizontal. Find the tension in each.
9. A steel wire ($Y=2.0\times10^{11}$ Pa), 1.5 m long, area 2.0 mm², carries a 400 N load. Find the extension and the elastic energy stored.
10. A copper wire ($\rho=8900$ kg/m³, $Y=1.1\times10^{11}$ Pa) of length 50 m hangs from the top. Find its elongation under its own weight.
11. Two thin uniform rods are joined at right angles: one of length 0.80 m along the +$x$ axis and one of length 0.60 m along the +$y$ axis, both from the origin and of equal linear density. Find the CM.
12. A lift is to be supported by a steel cable whose ultimate strength is $4.0\times10^8$ Pa. For a load of 2000 kg and a safety factor of 5, find the cable's cross-sectional area and diameter.

### Level C — Challenge
1. A uniform ladder (mass $m$, length $L$) leans at angle $\theta$ against a smooth wall; the floor has coefficient $\mu$. A person of mass $M$ climbs. Find the maximum fraction of the length he can climb before the ladder slips.
2. The same ladder, but the wall is also rough with the same coefficient $\mu$, and no person is on the ladder. Find the minimum angle $\theta$ at which the ladder remains in equilibrium.
3. A uniform rod of mass $m$, length $L$, area $A$, Young's modulus $Y$ hangs from the ceiling with a mass $M$ attached to its lower end. Show that its elongation is $(M+m/2)gL/(AY)$.
4. A uniform steel rod (density $\rho$, Young's modulus $Y$, length $L$) rotates horizontally about a vertical axis through one end, at angular speed $\omega$. Find its elongation and the maximum $\omega$ if the stress must not exceed $\sigma_m$.
5. A rod of length $L$, cross-section $A$, Young's modulus $Y$ and thermal expansion coefficient $\alpha$ is clamped rigidly between two walls at temperature $T_0$ and then heated by $\Delta T$. Find the stress in the rod, and evaluate for steel ($\alpha=1.2\times10^{-5}$ K⁻¹, $Y=2.0\times10^{11}$ Pa, $\Delta T=50$ K).
6. Identical uniform bricks of length $\ell$ are stacked on a table so that each overhangs the one below as far as possible without toppling. Find the maximum total horizontal overhang of the top brick beyond the table edge for $n$ bricks, and evaluate for $n=4$.
7. A light rigid bar of length $d$ hangs horizontally from two vertical wires of equal length and area, attached at its ends, one steel ($Y_1$) and one aluminium ($Y_2$). Where must a load be hung for the bar to stay horizontal? Give the distance from the steel wire.
8. A 2.0 kg block falls from rest through $h=0.10$ m onto a collar at the end of a vertical wire of force constant $k=5.0\times10^4$ N/m, hanging down. Find the maximum extension.

---

## Chapter Summary
- Static equilibrium requires $\sum\vec F=0$ and $\sum\vec\tau=0$ about any point; choose the pivot to eliminate unknowns. Planar problems give three equations.
- Torque is $rF\sin\phi$; a couple has torque $Fd$ about every point.
- CM $=\sum m_i\vec r_i/M$; in a uniform field it coincides with the CG, where the weight may be taken to act. Holes act as negative masses.
- A ladder on a smooth wall requires $\mu\ge1/(2\tan\theta)$; a climbing person raises the requirement.
- A body stays upright if its CG lies above its base: $\tan\theta_c=(b/2)/h$.
- Stress is $F/A$; strain is $\Delta L/L$; Hooke's law holds below the proportional limit.
- $Y=\dfrac{FL}{A\Delta L}$, $B=-\Delta P/(\Delta V/V)$, $G=\dfrac{F/A}{\Delta x/h}$; a wire behaves as a spring with $k=YA/L$.
- Stored elastic energy $U=\tfrac12F\Delta L$, energy density $u=\tfrac12\sigma\varepsilon=\sigma^2/2Y$.
- Non-uniform cases are solved by integrating $d(\Delta L)=F\,dx/(YA)$ along the body.
- A suddenly applied load produces twice the static extension.

## Formula Sheet
| Quantity | Formula | Symbols |
|---|---|---|
| Equilibrium | $\sum\vec F=0,\ \sum\vec\tau=0$ | forces and torques |
| Torque | $\tau=rF\sin\phi=Fd_\perp$ | $d_\perp$ lever arm |
| Centre of mass | $\vec r_{\rm cm}=\frac1M\int\vec r\,dm$ | $M$ total mass |
| Ladder (smooth wall) | $N_1=\dfrac{W}{2\tan\theta},\ \mu\ge\dfrac1{2\tan\theta}$ | $\theta$ with floor |
| Tipping angle | $\tan\theta_c=\dfrac{b/2}{h}$ | $b$ base width, $h$ CG height |
| Stress | $\sigma=F/A$ | Pa |
| Strain | $\varepsilon=\Delta L/L$ | dimensionless |
| Young's modulus | $Y=\dfrac{FL}{A\Delta L}$ | Pa |
| Bulk modulus | $B=-\dfrac{\Delta P}{\Delta V/V}$ | $\kappa=1/B$ |
| Shear modulus | $G=\dfrac{F_\parallel/A}{\Delta x/h}$ | Pa |
| Wire spring constant | $k=\dfrac{YA}{L}$ | N/m |
| Elastic energy | $U=\tfrac12k(\Delta L)^2=\tfrac12F\Delta L$ | J |
| Energy density | $u=\tfrac12\sigma\varepsilon=\dfrac{\sigma^2}{2Y}$ | J/m³ |
| Rod under own weight | $\Delta L=\dfrac{\rho gL^2}{2Y}$ | $\rho$ density |
| General extension | $\Delta L=\int\dfrac{F(x)\,dx}{YA(x)}$ | varying $F$, $A$ |
| Isotropic relation | $Y=3B(1-2\nu)=2G(1+\nu)$ | $\nu$ Poisson's ratio |

## Answer Key

**Level A**
- **A1.** $2.4$ m
- **A2.** $262.5$ g, from $0.300(0.35) = m(0.40)$
- **A3.** $1.27\times10^7$ Pa
- **A4.** $4.0\times10^{-4}$
- **A5.** $2.0\times10^{11}$ Pa
- **A6.** $2.2\times10^5$ N/m
- **A7.** $1.0\times10^{-3}$ ($0.10\%$); $0.50$ cm³
- **A8.** $5.0\times10^{-4}$ (stress $10^4$ Pa)
- **A9.** $5.0$ N·m
- **A10.** $24.5$ N
- **A11.** $(2.2\ \text{m},\ 3.0\ \text{m})$
- **A12.** $0.025$ J

**Level B**
- **B1.** $N_1 = 26$ N, $\mu_{\min} = 0.177$
- **B2.** Left $4655$ N, right $2205$ N
- **B3.** $T = 1.32\times10^3$ N
- **B4.** $4.68$ mm
- **B5.** Steel $4000$ N, copper $2200$ N (shared in proportion to $Y$)
- **B6.** $4.6\times10^{-3}$; $1004.6$ kg/m³ (about $1005$)
- **B7.** $\tan\alpha = 1/3$, $\alpha = 18.4^\circ$
- **B8.** $152$ N each
- **B9.** $1.5$ mm; $0.30$ J
- **B10.** $0.99$ mm
- **B11.** $(0.229\ \text{m},\ 0.129\ \text{m})$
- **B12.** $A = 2.45\times10^{-4}$ m² ($245$ mm²); diameter $17.7$ mm

**Level C**
- **C1.** $x_{\max} = \dfrac{\mu(m+M)\tan\theta - m/2}{M}$ (capped at $1$)
  - Torque about the foot gives $N_1 = (m/2+Mx)g/\tan\theta$.
  - Slipping begins when $N_1 = \mu(m+M)g$.
- **C2.** $\tan\theta_{\min} = \dfrac{1-\mu^2}{2\mu}$
  - At limiting friction, floor friction $= N_1$ and $N_1 = \mu N_2$.
  - Wall friction $\mu N_1$ acts upward, so $N_2 = mg - \mu N_1$.
  - Torque about the foot: $N_1L\sin\theta + \mu N_1L\cos\theta = mg\tfrac L2\cos\theta$.
- **C3.** $\Delta L = \dfrac{(M+m/2)gL}{AY}$
  - Tension at distance $x$ from the bottom is $Mg + mgx/L$.
  - Integrate $dx/(AY)$ from $0$ to $L$.
- **C4.** $\Delta L = \dfrac{\rho\omega^2L^3}{3Y}$; $\omega_{\max} = \sqrt{\dfrac{2\sigma_m}{\rho L^2}}$
  - Tension at $r$ is $\tfrac12\rho A\omega^2(L^2-r^2)$.
  - Integrate $T/(AY)$ along the rod.
  - Maximum stress is at $r=0$: $\sigma = \rho\omega^2L^2/2$.
- **C5.** $\sigma = Y\alpha\Delta T$ (compressive); steel: $1.2\times10^8$ Pa
  - The thermal strain $\alpha\Delta T$ is cancelled by elastic compression.
- **C6.** $\dfrac{\ell}{2}\sum_{k=1}^n\dfrac1k$; for $n=4$: $\dfrac{25}{24}\ell \approx 1.04\ell$
  - The $k$-th brick from the top overhangs the next one by $\ell/2k$.
  - The CM of the stack above sits at the edge.
- **C7.** Distance from the steel wire $= d\,\dfrac{Y_2}{Y_1+Y_2}$
  - Equal extensions give tensions in the ratio $Y_1 : Y_2$.
  - Take torques about the steel end.
- **C8.** $x = \dfrac{mg + \sqrt{(mg)^2 + 2kmgh}}{k} = 9.26$ mm
  - Energy: $mg(h+x) = \tfrac12kx^2$
