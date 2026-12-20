# Chapter 22 — Gauss's Law
*Grade 12*

## Learning Goals
By the end of this chapter you will be able to:
- Define electric flux through a surface and compute it for uniform and simple non-uniform fields.
- State Gauss's law and explain, with the solid-angle argument, why it follows from Coulomb's inverse-square law.
- Choose a Gaussian surface that matches the symmetry of a charge distribution (spherical, cylindrical, planar) and use it to find $\vec E$.
- Find the field of a uniformly charged sphere (inside and outside), spherical shells, lines, cylinders, plane sheets and slabs.
- Handle non-uniform charge densities such as $\rho(r)$ by integrating to find the enclosed charge.
- Explain the properties of conductors in electrostatic equilibrium: $E=0$ inside, charge only on the surface, $E_\perp=\sigma/\varepsilon_0$ at the surface, and the electrostatic pressure.
- Explain shielding, the Faraday cage, the field in a cavity, and why sharp points discharge.
- Derive Coulomb's law from Gauss's law for a sphere, and use the same method for gravity (shell theorem).

## Key Terms
**electric flux**, **area vector**, **closed surface**, **Gaussian surface**, **Gauss's law**, **enclosed charge**, **solid angle**, **symmetry** (spherical, cylindrical, planar), **electrostatic equilibrium**, **shielding**, **Faraday cage**, **induced surface charge**, **electrostatic pressure**, **corona discharge**, **shell theorem**.

---

## 1. Electric Flux

### 1.1 The idea
Imagine the electric field as a flow, like water streaming through a wire hoop. The amount of water that passes through the hoop depends on the speed of the flow, the size of the hoop, and how the hoop is tilted. The **electric flux** $\Phi_E$ is the analogous measure for the electric field (nothing physically flows; it is a geometric quantity measuring how many field lines pierce a surface).

### 1.2 Definition
For a **flat** surface of area $A$ in a **uniform** field $\vec E$, define the **area vector** $\vec A$ with magnitude $A$, directed along the normal to the surface. If $\theta$ is the angle between $\vec E$ and $\vec A$:

$$\Phi_E=\vec E\cdot\vec A=EA\cos\theta\qquad[\text{N·m²/C}].$$

![Flux through a tilted surface](assets/ch022-flux.svg)

- $\theta=0$ (field perpendicular to the surface): flux is greatest, $EA$.
- $\theta=90^\circ$ (field parallel to the surface): zero flux.
- $\theta>90^\circ$: negative flux (field lines pass through the surface in the direction opposite to $\vec A$).

For a **curved** surface or a non-uniform field, divide the surface into small patches $d\vec A$, small enough to be flat and to have uniform $\vec E$, and add:

$$\Phi_E=\int\vec E\cdot d\vec A.$$

### 1.3 Closed surfaces and the sign convention
For a **closed surface** (one that encloses a volume, like a sphere or a box), the area vector $d\vec A$ is taken by convention to point **outward**. Then

$$\Phi_E=\oint\vec E\cdot d\vec A$$

is positive where field lines leave the volume and negative where they enter. The net flux is therefore (outward lines) minus (inward lines).

### 1.4 Simple examples
- *Uniform field through a closed box:* every line that enters also leaves, so $\Phi_E=0$.
- *Point charge $q$ at the centre of a sphere of radius $r$:* $E=kq/r^2$ is radial and uniform over the sphere, so $\Phi_E=E(4\pi r^2)=kq(4\pi)=q/\varepsilon_0$.

The last result does not depend on $r$: the flux through any concentric sphere is the same, because the field falls as $1/r^2$ while the area grows as $r^2$. This is the seed of Gauss's law.

---

## 2. Gauss's Law

### 2.1 Statement
$$\boxed{\oint\vec E\cdot d\vec A=\frac{Q_{\text{enc}}}{\varepsilon_0}}$$

**The net electric flux through any closed surface equals the net charge enclosed by the surface divided by $\varepsilon_0$.**

Some remarks:
- $\vec E$ on the left is the **total** field at each point of the surface, produced by *all* charges, inside and outside. But the *net flux* depends only on the **enclosed** charge $Q_{\text{enc}}$ (the algebraic sum).
- Charges outside the surface contribute equal inflow and outflow, so they do not change the net flux.
- The shape of the surface and the location of the charges inside it are irrelevant to the flux.
- Gauss's law is always true. It is only *useful for calculating $E$* when the symmetry allows $E$ to be pulled out of the integral.

### 2.2 Derivation from Coulomb's law
**Step 1: a point charge and a sphere.** Done above: $\Phi=q/\varepsilon_0$.

**Step 2: a point charge and an arbitrary closed surface.** Place the charge $q$ at the origin. Consider a narrow cone from the origin with solid angle $d\Omega$. It cuts a patch of area $dA$ on the surface, at distance $r$, whose normal makes angle $\theta$ with the radial direction.

![Solid angle argument](assets/ch022-solid-angle.svg)

The projected area perpendicular to the radius is $dA\cos\theta$, and by definition of solid angle

$$d\Omega=\frac{dA\cos\theta}{r^2}.$$

The flux through the patch is

$$d\Phi=\vec E\cdot d\vec A=\frac{kq}{r^2}dA\cos\theta=kq\,d\Omega.$$

The flux through a patch depends only on the solid angle it subtends and not on its distance or tilt. Adding over the entire surface, which subtends $4\pi$ steradians around an interior point,

$$\Phi=kq\cdot4\pi=\frac{q}{\varepsilon_0}.$$

If the charge is **outside**, a narrow cone intersects the surface an even number of times — entering (negative flux) and leaving (positive flux) with exactly the same $d\Omega$. So the contributions cancel in pairs and $\Phi=0$.

**Step 3: many charges.** By superposition the total field is the sum of the fields of the individual charges, so the fluxes add. Charges inside contribute $q_i/\varepsilon_0$ each; those outside contribute zero. Hence $\Phi=Q_{\text{enc}}/\varepsilon_0$. $\blacksquare$

**Why does it depend on the inverse square?** The step $d\Phi=kq\,d\Omega$ relies on $E\propto1/r^2$ exactly. A force law $1/r^{2.01}$ would give a flux that changes with the size of the surface. Gauss's law and Coulomb's law are therefore two statements of the same physics; Gauss's law is the more general (it also holds for moving charges and time-varying fields), and it is one of Maxwell's four equations.

### 2.3 Differential form (preview)
Letting the surface shrink to an infinitesimal volume with charge density $\rho$ gives the local statement $\nabla\cdot\vec E=\rho/\varepsilon_0$, "field lines diverge from charges". A numerical illustration is in Problem C7.

### 2.4 Flux examples with a point charge
- A charge $q$ at the centre of a cube: by symmetry each of the 6 faces has flux $q/6\varepsilon_0$.
- A charge $q$ at a *corner* of a cube: imagine 8 cubes sharing that corner; each gets $\tfrac18$ of the total $q/\varepsilon_0$. The three faces touching the corner have zero flux (the field is parallel to them); the other three share $q/8\varepsilon_0$ equally: $q/24\varepsilon_0$ each.
- A charge $q$ at distance $h$ above the centre of a disc of radius $R$ (flux through the disc): the disc subtends the solid angle $\Omega=2\pi(1-\cos\alpha)$ with $\tan\alpha=R/h$, so $\Phi=\dfrac{q\Omega}{4\pi\varepsilon_0}=\dfrac{q}{2\varepsilon_0}\left(1-\dfrac{h}{\sqrt{h^2+R^2}}\right)$.

---

## 3. Using Gauss's Law: the Method

Gauss's law gives $E$ directly only when the symmetry of the charge distribution lets us choose a **Gaussian surface** on which:
(a) $\vec E$ is either **parallel** to $d\vec A$ with **constant magnitude**, or
(b) $\vec E$ is **perpendicular** to $d\vec A$ (zero flux), or
(c) $E=0$.

**Procedure.**
1. Identify the symmetry (spherical, cylindrical, planar) and argue from it the *direction* of $\vec E$ and which variables it depends on.
2. Choose a Gaussian surface through the point of interest that respects that symmetry. It need not be a real physical surface.
3. Evaluate $\oint\vec E\cdot d\vec A$ (typically $E\times$ area).
4. Find $Q_{\text{enc}}$, using $\rho\,dV$ integrals if the density is non-uniform.
5. Solve for $E$.

![Gaussian surfaces for common symmetries](assets/ch022-gaussian-surfaces.svg)

**Common choices:**

| Symmetry | Examples | Gaussian surface | Flux |
|---|---|---|---|
| Spherical | point charge, charged ball, shells | concentric sphere radius $r$ | $E\,4\pi r^2$ |
| Cylindrical | long wire, cylinder, coaxial cable | coaxial closed cylinder, radius $r$, length $L$ | $E\,2\pi rL$ (ends: zero) |
| Planar | large plate, sheets, slabs | "pillbox" straddling the plane, end area $A$ | $2EA$ (symmetric) or $EA$ |

---

## 4. Spherical Symmetry

### 4.1 Coulomb's law from Gauss's law
For a point charge $q$, symmetry says $\vec E$ is radial and depends only on $r$. With a sphere of radius $r$:

$$E(4\pi r^2)=\frac{q}{\varepsilon_0}\ \Rightarrow\ E=\frac{1}{4\pi\varepsilon_0}\frac{q}{r^2}.$$

This recovers Coulomb's law from the flux law and symmetry — which explains the $4\pi$ in the definition of $\varepsilon_0$.

### 4.2 Thin spherical shell (surface charge $Q$, radius $R$)
- **Outside** ($r>R$): the Gaussian sphere encloses $Q$: $E=\dfrac{kQ}{r^2}$ — the shell acts like a point charge at its centre.
- **Inside** ($r<R$): the enclosed charge is zero, so $E=0$. The field inside a uniformly charged shell vanishes (a **shell theorem**).

The field jumps by $\sigma/\varepsilon_0$ across the shell, where $\sigma=Q/4\pi R^2$: $E(R^+)=kQ/R^2=\sigma/\varepsilon_0$. This discontinuity is a general feature of a charged surface.

### 4.3 Uniformly charged solid sphere (insulator, total charge $Q$, radius $R$, density $\rho=3Q/4\pi R^3$)
- **Outside** ($r\ge R$): $E=\dfrac{kQ}{r^2}$.
- **Inside** ($r<R$): the enclosed charge is $Q_{\text{enc}}=\rho\dfrac43\pi r^3=Q\dfrac{r^3}{R^3}$, so

$$E(4\pi r^2)=\frac{\rho\frac43\pi r^3}{\varepsilon_0}\ \Rightarrow\ \boxed{E=\frac{\rho r}{3\varepsilon_0}=\frac{kQr}{R^3}}.$$

The field grows linearly with $r$ inside, reaching its maximum $kQ/R^2$ at the surface, then falls as $1/r^2$.

![Field of a uniformly charged ball and a thin shell](assets/ch022-sphere-graph.svg)

### 4.4 Non-uniform spherical distributions
When $\rho=\rho(r)$ the enclosed charge is found by summing thin shells of volume $4\pi r'^2dr'$:

$$Q_{\text{enc}}(r)=\int_0^r\rho(r')\,4\pi r'^2\,dr',\qquad E(r)=\frac{Q_{\text{enc}}(r)}{4\pi\varepsilon_0r^2}.$$

For example, $\rho=Ar$ gives $Q_{\text{enc}}=\pi Ar^4$ and $E=Ar^2/4\varepsilon_0$ (Example 8). A distribution $\rho=\rho_0R/r$ gives a *constant* field (Problem C1).

### 4.5 Concentric shells
Apply Gauss's law radius by radius: $E(r)=kQ_{\text{enc}}(r)/r^2$, where $Q_{\text{enc}}$ counts all charge at radius less than $r$. Field discontinuities occur at each charged surface, with jump $\Delta E=\sigma/\varepsilon_0$.

---

## 5. Cylindrical Symmetry

### 5.1 Infinite line of charge
For an infinite line with $\lambda$ (C/m), symmetry gives $\vec E$ radial (away from the line) depending only on the distance $s$. Use a coaxial cylinder of radius $s$ and length $L$. The flat ends have $\vec E\perp d\vec A$: zero flux. The curved wall has flux $E(2\pi sL)$. With $Q_{\text{enc}}=\lambda L$:

$$E\,(2\pi sL)=\frac{\lambda L}{\varepsilon_0}\ \Rightarrow\ \boxed{E=\frac{\lambda}{2\pi\varepsilon_0s}=\frac{2k\lambda}{s}}.$$

This matches the integral of [Chapter 21](021-electric-field.md) — but in two lines.

### 5.2 Uniformly charged infinite cylinder (radius $R$, density $\rho$)
- Inside ($s<R$): $Q_{\text{enc}}=\rho\pi s^2L$, so $E=\dfrac{\rho s}{2\varepsilon_0}$.
- Outside ($s>R$): $Q_{\text{enc}}=\rho\pi R^2L=\lambda L$ with $\lambda=\rho\pi R^2$; $E=\dfrac{\rho R^2}{2\varepsilon_0s}=\dfrac{\lambda}{2\pi\varepsilon_0s}$.

### 5.3 Coaxial cable
A long inner conductor of radius $a$ with charge $+\lambda$ per unit length, surrounded by a coaxial conducting shell (inner radius $b$) carrying $-\lambda$ per unit length. For $a<s<b$: $E=\lambda/2\pi\varepsilon_0s$. For $s>$ outer radius: $E=0$ (net enclosed charge zero). The field is confined between the conductors — the cable is self-shielding.

---

## 6. Planar Symmetry

### 6.1 Infinite sheet
For a sheet with $\sigma$, symmetry gives $\vec E$ perpendicular to the sheet, equal in magnitude and opposite in direction on the two sides. Use a pillbox with end caps of area $A$ at distance $x$ on each side: flux $=2EA$ (the curved side has zero flux). With $Q_{\text{enc}}=\sigma A$,

$$2EA=\frac{\sigma A}{\varepsilon_0}\ \Rightarrow\ \boxed{E=\frac{\sigma}{2\varepsilon_0}}.$$

The field does not depend on distance — consistent with the disc integral of Chapter 21.

### 6.2 Superposition of sheets
Fields from several sheets add vectorially. For two parallel sheets with $+\sigma$ and $-\sigma$: between them $E=\sigma/\varepsilon_0$ (same direction), outside $E=0$.

For two sheets with arbitrary $\sigma_1$ and $\sigma_2$: outside, $E=\dfrac{\sigma_1+\sigma_2}{2\varepsilon_0}$; between them, $E=\dfrac{\sigma_1-\sigma_2}{2\varepsilon_0}$ (directed away from sheet 1 if $\sigma_1>\sigma_2$).

### 6.3 Thick slab (insulating, thickness $2d$, density $\rho$)
Place $x=0$ at the middle. For $\lvert x\rvert<d$ the pillbox symmetric about the midplane encloses charge $\rho(2x)A$: $2EA=\rho(2x)A/\varepsilon_0$, so $E=\rho x/\varepsilon_0$ (pointing away from the midplane for $\rho>0$). For $\lvert x\rvert>d$, $E=\rho d/\varepsilon_0$, a constant — the field of an infinite sheet of $\sigma=2\rho d$.

---

## 7. Conductors in Electrostatic Equilibrium

A conductor has free charges that move in response to any field. In **electrostatic equilibrium** (no net motion of charge) the following hold:

1. **The field inside the bulk of the conductor is zero.** If it were not, free charges would feel a force and move. (When a conductor is placed in an external field, the free charges redistribute until their own field cancels the external one inside.)
2. **Any net charge resides entirely on the surface.** Take a Gaussian surface just inside the conducting surface: $E=0$ on it, so $Q_{\text{enc}}=0$. The excess charge must therefore be on the outer surface. (For a conductor with a cavity, see below.)
3. **The field at the surface is perpendicular to the surface.** A tangential component would drive surface currents.
4. **The field just outside is $E=\sigma/\varepsilon_0$.** Use a small pillbox with one end inside the conductor ($E=0$) and one end just outside with area $A$: flux $=EA$, enclosed charge $=\sigma A$, so
$$\boxed{E_{\text{surface}}=\frac{\sigma}{\varepsilon_0}}\quad(\text{perpendicular to the surface}).$$
5. **The whole conductor is an equipotential** (Chapter 23): since $E=0$ inside and $E_\parallel=0$ on the surface, no work is needed to move a charge within the metal.

**Why is the surface field $\sigma/\varepsilon_0$ and not $\sigma/2\varepsilon_0$?** The sheet of surface charge near the point produces $\sigma/2\varepsilon_0$ on each side, pointing away on both sides. The rest of the charges (and any external sources) produce a field $\sigma/2\varepsilon_0$ everywhere near the point, directed outward, such that inside it cancels the sheet's inward-pointing $\sigma/2\varepsilon_0$ and outside it adds to the sheet's outward $\sigma/2\varepsilon_0$.

**Electrostatic pressure.** The force on a patch $dA$ of surface charge is the charge times the field produced by *everything else*, which is $\sigma/2\varepsilon_0$ (the average of $0$ inside and $\sigma/\varepsilon_0$ outside). So the outward force per unit area is

$$P=\sigma\frac{\sigma}{2\varepsilon_0}=\frac{\sigma^2}{2\varepsilon_0}=\frac12\varepsilon_0E^2,$$

independent of the sign of $\sigma$. A charged soap bubble expands because of this pressure, and the two halves of a charged conducting sphere repel each other (Problem C6).

### 7.1 Conductors with cavities and shielding

![Conductor with a charge in a cavity](assets/ch022-conductor-cavity.svg)

- **Empty cavity.** A Gaussian surface in the metal surrounding the cavity has $E=0$, so $Q_{\text{enc}}=0$; with no charge inside the cavity, the inner surface has no charge at all and the field inside the cavity is zero. So the interior of a hollow conductor is shielded from external fields and charges. This is a **Faraday cage**; it is why you are safe in a car during a lightning strike, and why sensitive electronics are put in metal boxes or why coaxial cables have braided shields.
- **Charge $q$ in a cavity.** The Gaussian surface in the metal gives $Q_{\text{enc}}=0$, so the inner surface carries induced charge $-q$ (arranged non-uniformly to cancel the field in the metal). If the conductor is neutral overall, the outer surface carries $+q$ (conservation), distributed so as to make $E=0$ inside the metal; for a spherical outer surface, the *outer* charge is uniform no matter where $q$ is inside, because the metal and cavity screen it. Outside the conductor, the field is $kq/r^2$ from the centre, as if the charge were at the centre of the sphere.
- **Faraday's ice-pail experiment.** A charge lowered into a hollow metal can induces equal charge on the outside; touching the charge to the inside wall neutralizes the inner surface and leaves the can with charge $q$ on the outside. It demonstrates conservation of charge and the exact $1/r^2$ law. (Cavendish and Maxwell used a similar test: any deviation from $1/r^2$ would produce charge inside a shielded cavity. Modern tests limit the exponent to $2\pm10^{-16}$.)

### 7.2 Sharp points
Charge on a conductor concentrates where the curvature is greatest. Two spheres of radii $R_1$ and $R_2$ joined by a long wire have the same potential, $kQ_1/R_1=kQ_2/R_2$ (Chapter 23), so

$$\frac{\sigma_1}{\sigma_2}=\frac{Q_1/4\pi R_1^2}{Q_2/4\pi R_2^2}=\frac{R_2}{R_1}.$$

The smaller sphere has the higher surface charge density, hence stronger surface field $E=\sigma/\varepsilon_0$. At sharp points the field can exceed the breakdown strength of air ($\approx3\times10^6$ V/m), ionizing the air: this is **corona discharge** (St Elmo's fire), and it explains why a **lightning rod** is pointed and why high-voltage equipment is made with smooth, rounded surfaces.

---

## 8. Shell Theorems and the Gravitational Analogy

Newton's law of gravitation is also inverse-square, so there is a "Gauss's law for gravity": $\oint\vec g\cdot d\vec A=-4\pi GM_{\text{enc}}$. The same arguments give:

1. A uniform spherical shell attracts outside bodies as if all its mass were at the centre.
2. The net gravitational force inside a uniform shell is zero.
3. Inside a uniform solid sphere of radius $R$ and density $\rho$, at radius $r$: $g(r)=\dfrac43\pi G\rho r=g_s\dfrac rR$, increasing linearly from the centre (compare $E=\rho r/3\varepsilon_0$).

These facts, which Newton needed ingenious geometry to prove, follow in three lines from Gauss's law (see [Chapter 12](../grade-11/012-gravitation.md)).

---

## Worked Examples

### Example 1 — Flux through a tilted plate

**Given:**
- Uniform field $E=500$ N/C
- Plate area $A=0.20\ \text{m}^2$
- The normal makes $60^\circ$ with $\vec E$

**Find:** the flux through the plate.

**Solution:**

**Step 1 — Flux through a flat surface in a uniform field.**

$$\Phi=EA\cos\theta$$

$$\Phi=(500\ \text{N/C})(0.20\ \text{m}^2)\cos60^\circ=50\ \text{N·m}^2/\text{C}$$

**Check:** if the plate faced the field directly the flux would be $100$ N·m²/C; at $60^\circ$ it is half. If rotated to $90^\circ$ it would be zero. ✓

**Answer:** $\Phi=50\ \text{N·m}^2/\text{C}$.

### Example 2 — A point charge and a cube

**Given:** $q=2.0\ \mu\text{C}$ and a cube.

**Find:** the flux through the cube's surface and through each face if $q$ is
- (a) at the centre
- (b) at a corner

**Solution:**

**Step 1 — (a) Total flux with $q$ at the centre.** All of the flux from $q$ passes through the closed surface.

$$\Phi_{\text{total}}=\frac{q}{\varepsilon_0}=\frac{2.0\times10^{-6}\ \text{C}}{8.85\times10^{-12}\ \text{C²/N·m²}}=2.26\times10^5\ \text{N·m²/C}$$

**Step 2 — (a) Flux per face.** By symmetry the six faces share it equally.

$$\Phi_{\text{face}}=\frac{\Phi_{\text{total}}}{6}=3.8\times10^4\ \text{N·m²/C}$$

**Step 3 — (b) Total flux with $q$ at a corner.** Only $1/8$ of the field lines go into the cube.

$$\Phi_{\text{total}}=\frac{q}{8\varepsilon_0}=2.8\times10^4\ \text{N·m²/C}$$

**Step 4 — (b) Flux per face.** The three faces meeting at the corner have zero flux (the field lies in their planes). The three far faces share the flux equally.

$$\Phi_{\text{far face}}=\frac{q}{24\varepsilon_0}=9.4\times10^3\ \text{N·m²/C}$$

**Answer:**
- (a) $\Phi_{\text{total}}=2.26\times10^5$ N·m²/C; each face $3.8\times10^4$ N·m²/C.
- (b) $\Phi_{\text{total}}=2.8\times10^4$ N·m²/C; three faces at the corner $0$; each far face $9.4\times10^3$ N·m²/C.

### Example 3 — Enclosed charge from flux data

**Given:**
- Outward flux over part of a closed surface: $4.4\times10^5$ N·m²/C
- Inward flux over the rest: $1.5\times10^5$ N·m²/C

**Find:** the enclosed charge.

**Solution:**

**Step 1 — Net flux.** Outward flux counts positive, inward negative.

$$\Phi_{\text{net}}=(4.4-1.5)\times10^5=2.9\times10^5\ \text{N·m²/C}$$

**Step 2 — Gauss's law.**

$$Q_{\text{enc}}=\varepsilon_0\Phi=(8.85\times10^{-12})(2.9\times10^5)\ \text{C}=2.6\times10^{-6}\ \text{C}$$

**Check:** net outward flux means net positive charge. ✓

**Answer:** $Q_{\text{enc}}=2.6\times10^{-6}$ C.

### Example 4 — Field of a uniformly charged ball

**Given:**
- Insulating sphere, $Q=6.0\ \mu\text{C}$, $R=0.20$ m
- $r=0.10$ m, $0.20$ m, $0.40$ m

**Find:** $E$ at each radius.

**Solution:**

**Step 1 — Inside ($r=0.10$ m).** Only the charge within radius $r$ counts, giving $E\propto r$.

$$E=\frac{kQr}{R^3}=\frac{(8.99\times10^9)(6.0\times10^{-6})(0.10)}{(0.20)^3}=6.7\times10^5\ \text{N/C}$$

**Step 2 — At the surface ($r=R$).**

$$E=\frac{kQ}{R^2}=\frac{(8.99\times10^9)(6.0\times10^{-6})}{(0.20)^2}=1.35\times10^6\ \text{N/C}$$

**Step 3 — Outside ($r=0.40$ m).** The ball acts like a point charge.

$$E=\frac{kQ}{r^2}=3.4\times10^5\ \text{N/C}$$

**Check:** the inside value at $R/2$ is half the surface value ✓; at $2R$ the outside value is a quarter ✓.

**Answer:** $E=6.7\times10^5$ N/C at $0.10$ m; $1.35\times10^6$ N/C at $0.20$ m; $3.4\times10^5$ N/C at $0.40$ m.

### Example 5 — Concentric conducting shells

**Given:**
- Conducting sphere (radius $a=2.0$ cm) with $+3.0$ nC at the centre
- Thick conducting shell: inner radius $b=4.0$ cm, outer radius $c=5.0$ cm, net charge $-6.0$ nC

**Find:**
- the charge on each surface
- $E$ at $r=3$ cm and $r=10$ cm

**Solution:**

**Step 1 — Inner surface of the shell.** Inside the shell metal $E=0$, so a Gaussian surface in the metal encloses zero charge.

$$q_{\text{inner}}=-3.0\ \text{nC}$$

**Step 2 — Outer surface of the shell.** The shell's total is $-6.0$ nC.

$$q_{\text{outer}}=-6.0-(-3.0)=-3.0\ \text{nC}$$

$$\sigma_{\text{outer}}=\frac{-3.0\times10^{-9}}{4\pi(0.050)^2}=-9.5\times10^{-8}\ \text{C/m}^2$$

**Step 3 — Field at $r=3.0$ cm.** Only the inner sphere's charge is enclosed.

$$E=\frac{(8.99\times10^9)(3.0\times10^{-9})}{(0.030)^2}=3.0\times10^4\ \text{N/C (outward)}$$

**Step 4 — Field at $r=10$ cm.** The enclosed charge is $+3.0-6.0=-3.0$ nC.

$$E=\frac{(8.99\times10^9)(3.0\times10^{-9})}{(0.10)^2}=2.7\times10^3\ \text{N/C (inward)}$$

**Answer:** inner surface $-3.0$ nC, outer surface $-3.0$ nC ($\sigma=-9.5\times10^{-8}$ C/m²); $E(3\text{ cm})=3.0\times10^4$ N/C outward; $E(10\text{ cm})=2.7\times10^3$ N/C inward.

### Example 6 — Coaxial cable

**Given:**
- Inner wire with $\lambda=+5.0$ nC/m
- Coaxial shield with $-5.0$ nC/m

**Find:** $E$ at $s=1.0$ cm from the axis (between the conductors) and outside the shield.

**Solution:**

**Step 1 — Between the conductors.** Only the inner wire is enclosed.

$$E=\frac{2k\lambda}{s}=\frac{2(8.99\times10^9)(5.0\times10^{-9})}{0.010}=9.0\times10^3\ \text{N/C}$$

The field is radial, outward.

**Step 2 — Outside the shield.** The net enclosed charge per length is zero, so $E=0$.

**Check:** the cable carries no field to the outside world. ✓

**Answer:** $E=9.0\times10^3$ N/C radially outward between the conductors; $E=0$ outside.

### Example 7 — Thick slab

**Given:**
- Infinite insulating slab, thickness $10$ cm ($d=5.0$ cm)
- $\rho=2.0\ \mu\text{C/m}^3$

**Find:** $E$ at $2.0$ cm and at $10$ cm from the midplane.

**Solution:**

**Step 1 — Inside ($x=2.0$ cm).**

$$E=\frac{\rho x}{\varepsilon_0}=\frac{(2.0\times10^{-6})(0.020)}{8.85\times10^{-12}}=4.5\times10^3\ \text{N/C}$$

**Step 2 — Outside ($x=10$ cm).** The field is independent of distance.

$$E=\frac{\rho d}{\varepsilon_0}=\frac{(2.0\times10^{-6})(0.050)}{8.85\times10^{-12}}=1.1\times10^4\ \text{N/C}$$

**Check:** at $x=d$ the inside formula also gives $1.1\times10^4$ N/C, so the field is continuous. ✓

**Answer:** $E=4.5\times10^3$ N/C at $2.0$ cm; $E=1.1\times10^4$ N/C at $10$ cm.

### Example 8 — Calculus: non-uniform ball

**Given:**
- Sphere of radius $R=0.10$ m
- $\rho=Ar$, with $A=5.0\times10^{-4}\ \text{C/m}^4$

**Find:**
- $E(r)$ inside and outside
- the total charge
- $E(R)$

**Solution:**

**Step 1 — Enclosed charge.** Integrate shells of volume $4\pi r'^2dr'$.

$$Q_{\text{enc}}(r)=\int_0^r Ar'\,4\pi r'^2\,dr'=4\pi A\frac{r^4}{4}=\pi Ar^4$$

**Step 2 — Field inside.**

$$E=\frac{\pi Ar^4}{4\pi\varepsilon_0r^2}=\frac{Ar^2}{4\varepsilon_0}$$

**Step 3 — Total charge and field outside.**

$$Q=\pi AR^4=\pi(5.0\times10^{-4})(0.10)^4=1.6\times10^{-7}\ \text{C}$$

$$E=\frac{kQ}{r^2}\quad(r>R)$$

**Step 4 — Field at the surface.**

$$E(R)=\frac{AR^2}{4\varepsilon_0}=\frac{(5.0\times10^{-4})(0.010)}{4(8.85\times10^{-12})}=1.4\times10^5\ \text{N/C}$$

**Check:** from the outside formula,

$$\frac{kQ}{R^2}=\frac{(8.99\times10^9)(1.57\times10^{-7})}{0.01}=1.41\times10^5\ \text{N/C}\ \checkmark$$

**Answer:** $E=Ar^2/4\varepsilon_0$ inside; $E=kQ/r^2$ outside; $Q=1.6\times10^{-7}$ C; $E(R)=1.4\times10^5$ N/C.

### Example 9 — Charge density and force on a conductor surface

**Given:** field just outside a conductor $E=1.2\times10^5$ N/C.

**Find:**
- the surface charge density $\sigma$
- the electrostatic pressure

**Solution:**

**Step 1 — Surface charge density.**

$$\sigma=\varepsilon_0E=(8.85\times10^{-12})(1.2\times10^5)=1.06\times10^{-6}\ \text{C/m}^2$$

**Step 2 — Electrostatic pressure.**

$$P=\tfrac12\varepsilon_0E^2=\tfrac12(8.85\times10^{-12})(1.2\times10^5)^2=6.4\times10^{-2}\ \text{N/m}^2$$

**Check:** this is tiny compared with atmospheric pressure ($10^5$ Pa). Even at the air-breakdown field $3\times10^6$ N/C it is only $40$ Pa. ✓

**Answer:** $\sigma=1.06\times10^{-6}$ C/m²; $P=6.4\times10^{-2}$ N/m².

### Example 10 — Charge in a cavity

**Given:**
- Neutral conducting spherical shell (inner radius $a$, outer radius $b=0.10$ m)
- A $+4.0$ nC charge placed off-centre inside its cavity
- An additional $+1.0$ nC given to the shell

**Find:** the charge on each surface, and $E$ at $r=0.30$ m.

**Solution:**

**Step 1 — Inner surface.** It must cancel the cavity charge, and is non-uniform.

$$q_{\text{inner}}=-4.0\ \text{nC}$$

**Step 2 — Outer surface.** It carries the shell's own charge plus the induced $+4.0$ nC, spread uniformly.

$$q_{\text{outer}}=+1.0+4.0=+5.0\ \text{nC}$$

**Step 3 — Field outside.**

$$E=\frac{kQ_{\text{tot}}}{r^2}=\frac{(8.99\times10^9)(5.0\times10^{-9})}{(0.30)^2}=5.0\times10^2\ \text{N/C}$$

The position of the interior charge is irrelevant to the field outside.

**Answer:** inner $-4.0$ nC, outer $+5.0$ nC; $E=5.0\times10^2$ N/C (radially outward) at $0.30$ m.

### Example 11 — Gravity inside the Earth

**Given:**
- Uniform Earth, radius $R=6371$ km
- $g_s=9.8\ \text{m/s}^2$

**Find:**
- $g$ at $r=R/2$
- the period of a frictionless tunnel oscillation

**Solution:**

**Step 1 — Gauss's law for gravity.** Only the mass inside radius $r$ matters.

$$g(r)=\frac{g_sr}{R}$$

$$g(R/2)=4.9\ \text{m/s}^2$$

**Step 2 — Motion in a tunnel along a diameter.** The restoring acceleration is proportional to displacement, so the motion is SHM.

$$\ddot r=-\frac{g_s}{R}\,r$$

**Step 3 — Period.**

$$T=2\pi\sqrt{\frac{R}{g_s}}=2\pi\sqrt{\frac{6.371\times10^6\ \text{m}}{9.8\ \text{m/s}^2}}=5.07\times10^3\ \text{s}=84\ \text{min}$$

**Check:** this equals the orbital period of a satellite skimming the surface, a pleasing coincidence explained by the same $1/r^2$ field. ✓

**Answer:** $g(R/2)=4.9$ m/s²; $T=84$ min.

### Example 12 — Spherical cavity in a conductor shell: induced surface density

**Given:**
- Point charge $-6.0$ nC at the centre of a neutral conducting shell
- Inner radius $2.0$ cm, outer radius $3.0$ cm

**Find:** the surface charge densities, and $E$ at $10$ cm.

**Solution:**

**Step 1 — Inner surface.** It carries $+6.0$ nC to cancel the central charge.

$$\sigma_{\text{in}}=\frac{6.0\times10^{-9}}{4\pi(0.020)^2}=1.2\times10^{-6}\ \text{C/m}^2$$

**Step 2 — Outer surface.** The shell is neutral overall, so it carries $-6.0$ nC.

$$\sigma_{\text{out}}=-\frac{6.0\times10^{-9}}{4\pi(0.030)^2}=-5.3\times10^{-7}\ \text{C/m}^2$$

**Step 3 — Field at $0.10$ m.** The enclosed charge is $-6.0$ nC.

$$E=\frac{(8.99\times10^9)(-6.0\times10^{-9})}{(0.10)^2}=-5.4\times10^3\ \text{N/C}$$

The negative sign means $5.4\times10^3$ N/C pointing inward.

**Answer:** $\sigma_{\text{in}}=1.2\times10^{-6}$ C/m²; $\sigma_{\text{out}}=-5.3\times10^{-7}$ C/m²; $E=5.4\times10^3$ N/C inward.

---

## Common Mistakes
- **Using Gauss's law to compute $E$ when there is no symmetry.** The law is true but unhelpful; choose a surface only when $E$ is constant (or zero) on it.
- **Thinking that the flux depends on charges outside the surface.** Outside charges contribute zero *net* flux, though they contribute to $\vec E$ at the surface.
- **Concluding $E=0$ from $\Phi=0$.** Zero net flux does not mean zero field (an uncharged box in a uniform field has $\Phi=0$ but $E\ne0$).
- **Using $\sigma/2\varepsilon_0$ for a conductor's surface.** For a conductor the surface field is $\sigma/\varepsilon_0$; for a non-conducting sheet it is $\sigma/2\varepsilon_0$ on each side. Know which situation you have.
- **Using $Q_{\text{total}}$ inside a solid ball.** For $r<R$ use only $Q_{\text{enc}}\propto r^3$.
- **Forgetting the flat ends of a cylinder** — they carry zero flux for an infinite line, but you must state why.
- **Mixing up shell types**: a conducting shell with charge on its outer surface vs. an insulating shell/ball with volume charge.
- **Saying the charge on a conductor distributes uniformly.** It is uniform only for a sphere (isolated); otherwise it concentrates at points.
- **Putting the induced charge on the wrong cavity surface.** A charge $+q$ in a cavity induces $-q$ on the inner surface and $+q$ on the outer (for a neutral conductor).
- **Applying a field of an infinite plane to a finite plate** at distances large compared with its size.

---

## Practice Sets

### Level A — Basic
1. A square of side $0.30$ m is in a uniform field of $200$ N/C that makes $30^\circ$ with the plane of the square. Find the flux through it.
2. A closed surface encloses a charge of $5.0$ nC. What is the net flux?
3. The net flux through a closed surface is $-2.0\times10^3$ N·m²/C. How much charge is enclosed?
4. A $+q$ charge is at the centre of a sphere of radius $R$. How does the flux change if the radius is doubled?
5. A cube has a $3.0\ \mu\text{C}$ charge at its centre. Find the flux through one face.
6. An electric dipole lies inside a closed surface. What is the net flux through the surface?
7. A $2.0\ \mu\text{C}$ charge is spread uniformly over a sphere's surface. Find $E$ at $0.50$ m from its centre, and inside.
8. An infinite non-conducting sheet carries $3.0\ \mu\text{C/m}^2$. Find $E$ near the sheet.
9. Two parallel large plates carry $\pm2.0\ \mu\text{C/m}^2$. Find $E$ between them and outside.
10. The field just outside a conductor is $5.0\times10^5$ N/C. Find the surface charge density.
11. A long wire has $\lambda=4.0$ nC/m. Find $E$ at $0.20$ m from it.
12. A conducting sphere of radius $0.15$ m has a surface field of $3.0\times10^5$ N/C. What charge does it carry?

### Level B — Standard
1. An insulating ball of radius $0.10$ m carries uniform $\rho=3.0\ \mu\text{C/m}^3$. Find $E$ at $r=0.05$ m and $r=0.20$ m.
2. A long cylinder of radius $2.0$ cm carries uniform $\rho=1.0\ \mu\text{C/m}^3$. Find $E$ at $s=4.0$ cm.
3. A conducting sphere ($a=1.0$ cm, $+2.0$ nC) is inside a concentric conducting shell ($b=3.0$ cm, $c=4.0$ cm) of net charge $+1.0$ nC. Find the charge on each surface and $E$ at $r=2.0$ cm, $3.5$ cm and $6.0$ cm.
4. A large flat conducting plate carries a total of $4.0\ \mu\text{C/m}^2$ spread over its two faces. Find the field on either side.
5. A hemisphere of radius $0.10$ m has its flat face perpendicular to a uniform field of $300$ N/C. Find the magnitude of the flux through its curved surface.
6. A point charge of $5.0\ \mu\text{C}$ sits at the centre of one face of a cube (on the face itself). Find the total flux through the cube's surface (counting the face it sits on as zero flux). Then, given that the far face subtends a fraction $0.064$ of the full $4\pi$ solid angle, find the flux through the far face and through each of the four side faces.
7. A ball of radius $R=5.0$ cm has $\rho=\rho_0(1-r/R)$ with $\rho_0=6.0\ \mu\text{C/m}^3$. Find $E(r)$ inside, the radius at which $E$ is maximum, and $E_{\max}$.
8. A conducting sphere of radius $0.10$ m has $2.0\ \mu\text{C}$. Find $\sigma$ and the electrostatic pressure at its surface.
9. A $-6.0$ nC charge is in the cavity of a neutral conducting shell (inner radius $2.0$ cm, outer radius $3.0$ cm). Find the outer surface charge density and the field at $0.10$ m.
10. A point charge $q=2.0$ nC lies $0.10$ m above the centre of a circular disc of radius $0.10$ m. Find the flux through the disc.
11. An insulating spherical shell with inner radius $0.10$ m and outer radius $0.20$ m has uniform $\rho=2.0\ \mu\text{C/m}^3$. Find $E$ at $r=0.15$ m.
12. At what depth below Earth's surface is $g$ equal to $80\%$ of its surface value, assuming constant density? ($R_E=6371$ km.)

### Level C — Challenge
1. A sphere of radius $R$ has $\rho=\rho_0R/r$ for $r\le R$. Find $E(r)$ inside and outside. Show the field inside is uniform in magnitude.
2. In a region the field is $\vec E=Ar^2\hat r$ (spherical coordinates, $A$ constant). Find the charge density $\rho(r)$ and the charge within a sphere of radius $R$.
3. Three parallel infinite sheets have $+\sigma$, $-2\sigma$, $+\sigma$ and are spaced $d$ apart in that order. Find $E$ in each of the four regions.
4. The hydrogen atom in its ground state has a proton at the centre and an electron cloud $\rho(r)=-\dfrac{e}{\pi a_0^3}e^{-2r/a_0}$. Find $Q_{\text{enc}}(r)$ and $E(r)$.
5. An infinitely long cylinder of radius $R$ with uniform charge density $\rho$ has a parallel cylindrical hole of radius $a$ whose axis is displaced by $\vec d$ from the axis of the cylinder. Show the field inside the hole is uniform and find it.
6. (a) Show that the force pushing apart the two halves of a conducting sphere of radius $R$ with charge $Q$ is $F=Q^2/(32\pi\varepsilon_0R^2)$. (b) A soap bubble of radius $R$ and film surface tension $\gamma$ (two surfaces) has an internal pressure excess $4\gamma/R$ over the outside. What charge $Q$ makes the net pressure difference zero?
7. In a certain region the field is $\vec E=(\alpha x,\ \beta y,\ 0)$. Find the net flux through a cube of side $L$ with a corner at the origin and edges along the axes, and the charge density.
8. A tunnel is dug through the Earth (uniform density) along a chord at distance $h$ from the centre. A frictionless particle is dropped into one end. Show its motion is SHM and find the period. Compare with a diametral tunnel.

---

## Chapter Summary
- **Flux** $\Phi_E=\int\vec E\cdot d\vec A$; for a closed surface $d\vec A$ points outward.
- **Gauss's law**: $\oint\vec E\cdot d\vec A=Q_{\text{enc}}/\varepsilon_0$ — a consequence of the inverse-square law, true for every closed surface; only enclosed charge matters.
- To use it for finding $E$, choose a Gaussian surface adapted to spherical, cylindrical or planar symmetry.
- Spherical: shell $E=kQ/r^2$ outside, $0$ inside; solid ball $E=\rho r/3\varepsilon_0$ inside; non-uniform $\rho(r)$ via $Q_{\text{enc}}=\int\rho\,4\pi r^2dr$.
- Cylindrical: $E=\lambda/2\pi\varepsilon_0s$. Planar: $E=\sigma/2\varepsilon_0$.
- Conductors in equilibrium: $E=0$ inside, charge only on the outer surface (plus induced charge on cavity walls), $E_\perp=\sigma/\varepsilon_0$ just outside, pressure $\sigma^2/2\varepsilon_0$.
- Hollow conductors shield their cavities (Faraday cage); charge concentrates at sharp points, causing corona discharge.
- The same method gives Coulomb's law and the shell theorems for gravity.

## Formula Sheet
| Quantity | Formula |
|---|---|
| Flux (uniform) | $\Phi_E=\vec E\cdot\vec A=EA\cos\theta$ |
| Flux (general) | $\Phi_E=\int\vec E\cdot d\vec A$ |
| Gauss's law | $\oint\vec E\cdot d\vec A=Q_{\text{enc}}/\varepsilon_0$ |
| Enclosed charge | $Q_{\text{enc}}=\int\rho\,dV=\int\sigma\,dA=\int\lambda\,d\ell$ |
| Point charge/shell, $r\ge R$ | $E=\dfrac{kQ}{r^2}$ |
| Ball, $r\le R$ | $E=\dfrac{\rho r}{3\varepsilon_0}=\dfrac{kQr}{R^3}$ |
| Line / cylinder, $s\ge R$ | $E=\dfrac{\lambda}{2\pi\varepsilon_0s}$ |
| Cylinder, $s\le R$ | $E=\dfrac{\rho s}{2\varepsilon_0}$ |
| Plane sheet | $E=\dfrac{\sigma}{2\varepsilon_0}$ |
| Two plates | $E=\dfrac{\sigma}{\varepsilon_0}$ between, $0$ outside |
| Slab (half-thickness $d$) | $E=\dfrac{\rho x}{\varepsilon_0}$ ($x<d$), $\dfrac{\rho d}{\varepsilon_0}$ ($x>d$) |
| Conductor surface | $E=\dfrac{\sigma}{\varepsilon_0}$ |
| Electrostatic pressure | $P=\dfrac{\sigma^2}{2\varepsilon_0}=\dfrac12\varepsilon_0E^2$ |
| Flux of point charge through disc | $\Phi=\dfrac{q}{2\varepsilon_0}\left(1-\dfrac{h}{\sqrt{h^2+R^2}}\right)$ |
| Gravity inside uniform sphere | $g=g_sr/R$ |

## Answer Key

### Level A

- **A1.** $9.0$ N·m²/C ($200\times0.09\times\sin30^\circ$)
- **A2.** $5.0\times10^{-9}/8.85\times10^{-12}=565$ N·m²/C
- **A3.** $-1.8\times10^{-8}$ C
- **A4.** No change ($q/\varepsilon_0$)
- **A5.** $q/6\varepsilon_0=5.6\times10^4$ N·m²/C
- **A6.** Zero (net charge zero)
- **A7.** $7.2\times10^4$ N/C outside; $0$ inside
- **A8.** $1.7\times10^5$ N/C
- **A9.** $2.3\times10^5$ N/C between; $0$ outside
- **A10.** $4.4\times10^{-6}$ C/m²
- **A11.** $3.6\times10^2$ N/C
- **A12.** $Q=ER^2/k=7.5\times10^{-7}$ C

### Level B

- **B1.** $5.6\times10^3$ N/C at $0.05$ m; $2.8\times10^3$ N/C at $0.20$ m ($Q=1.26\times10^{-8}$ C)
- **B2.** $565$ N/C ($=\rho R^2/2\varepsilon_0s$)
- **B3.**
  - Charges: inner sphere $+2.0$ nC; inner shell surface $-2.0$ nC; outer shell surface $+3.0$ nC
  - $E(2\text{ cm})=4.5\times10^4$ N/C
  - $E(3.5\text{ cm})=0$
  - $E(6\text{ cm})=7.5\times10^3$ N/C
- **B4.** Each face has $\sigma=2.0\ \mu\text{C/m}^2$, so $E=\sigma/\varepsilon_0=2.3\times10^5$ N/C on either side
- **B5.** $\pi R^2E=9.4$ N·m²/C
- **B6.**
  - Total $q/2\varepsilon_0=2.8\times10^5$ N·m²/C
  - Far face $0.064\,q/\varepsilon_0=3.6\times10^4$ N·m²/C
  - Each side face $(2.83\times10^5-3.6\times10^4)/4=6.2\times10^4$ N·m²/C
- **B7.** $E=\dfrac{\rho_0}{\varepsilon_0}\left(\dfrac r3-\dfrac{r^2}{4R}\right)$; maximum at $r=2R/3=3.3$ cm; $E_{\max}=\rho_0R/9\varepsilon_0=3.8\times10^3$ N/C
- **B8.** $\sigma=1.6\times10^{-5}$ C/m²; $P=14$ N/m²
- **B9.** $\sigma_{\text{out}}=-5.3\times10^{-7}$ C/m²; $E=5.4\times10^3$ N/C, inward
- **B10.** $33$ N·m²/C
- **B11.** $8.0\times10^3$ N/C
- **B12.** $0.20R=1.27\times10^3$ km

### Level C

- **C1.** Inside: $E=\rho_0R/2\varepsilon_0$ (constant magnitude, radial) for $r\le R$; outside: $E=\rho_0R^3/2\varepsilon_0r^2$.
  - $Q_{\text{enc}}=2\pi\rho_0Rr^2$
- **C2.** $\rho=\dfrac{\varepsilon_0}{r^2}\dfrac{d}{dr}(r^2E)=4\varepsilon_0Ar$; $Q=4\pi\varepsilon_0AR^4$
  - Check with Gauss: $E\,4\pi R^2=4\pi AR^4$ ✓
- **C3.** Take $+x$ to the right:
  - $x<0$: $0$
  - between sheets 1 and 2: $\sigma/\varepsilon_0$ (toward $+x$)
  - between sheets 2 and 3: $\sigma/\varepsilon_0$ toward $-x$
  - beyond sheet 3: $0$
- **C4.** $Q_{\text{enc}}=e\,e^{-2r/a_0}\left(1+\dfrac{2r}{a_0}+\dfrac{2r^2}{a_0^2}\right)$; $E=\dfrac{kQ_{\text{enc}}}{r^2}$
  - Tends to $ke/r^2$ as $r\to0$
  - Falls exponentially for $r\gg a_0$
- **C5.** $\vec E=\dfrac{\rho}{2\varepsilon_0}\vec d$, uniform, with $\vec d$ from the axis of the cylinder to the axis of the hole.
  - Superpose the full cylinder ($\rho s/2\varepsilon_0$, radial)
  - and a cylinder of density $-\rho$ filling the hole
- **C6.** (b) $Q=4\pi R^2\sqrt{8\varepsilon_0\gamma/R}=8\pi\sqrt{2\varepsilon_0\gamma R^3}$
  - (a) Pressure $\sigma^2/2\varepsilon_0$ times the projected area $\pi R^2$
  - (b) Set $\sigma^2/2\varepsilon_0=4\gamma/R$
- **C7.** Flux $=(\alpha+\beta)L^3$; $Q=\varepsilon_0(\alpha+\beta)L^3$; $\rho=\varepsilon_0(\alpha+\beta)$
  - Uniform, since the divergence of $\vec E$ is $\alpha+\beta$
- **C8.** SHM with $T=2\pi\sqrt{R/g_s}=84$ min, independent of $h$ — same as the diametral tunnel.
  - Force component along the tunnel is $-(g_s/R)x$, with $x$ measured along the chord from its midpoint
  - The perpendicular component is balanced by the normal force
