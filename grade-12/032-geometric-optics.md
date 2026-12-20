# Chapter 32 — Reflection, Refraction and Geometric Optics
*Grade 12*

## Learning Goals
By the end of this chapter you will be able to:
- Describe the ray model of light and state when it is valid.
- Apply the laws of reflection; locate images in plane mirrors, find the number of images between inclined mirrors, and the effect of rotating a mirror.
- Derive the mirror formula for spherical mirrors (paraxial approximation), use the Cartesian sign convention, and construct ray diagrams.
- State and apply Snell's law; derive it from Fermat's principle using calculus.
- Analyse refraction through a slab, apparent depth, total internal reflection, the critical angle and optical fibres (numerical aperture and acceptance angle).
- Analyse a prism: deviation, minimum deviation and the prism formula for $n$, thin prisms, dispersion, and achromatic combinations.
- Derive and use the formula for refraction at a single spherical surface.
- Explain natural phenomena: rainbows, mirages, atmospheric refraction.
- Recognise spherical aberration and the limits of paraxial optics.

## Key Terms
**ray**, **wavefront**, **law of reflection**, **plane mirror**, **virtual image**, **real image**, **pole**, **centre of curvature**, **principal axis**, **focal length**, **paraxial rays**, **sign convention**, **magnification**, **refractive index**, **Snell's law**, **Fermat's principle**, **critical angle**, **total internal reflection**, **numerical aperture**, **prism**, **angle of deviation**, **minimum deviation**, **dispersion**, **dispersive power**, **apparent depth**, **mirage**.

---

## 1. Light Rays and the Limits of Geometric Optics

Light is an electromagnetic wave ([Chapter 31](031-em-waves.md)), but when the objects and apertures it meets are much larger than its wavelength ($\lambda\approx0.4$–$0.7\ \mu\text{m}$), its wave nature is hidden and it appears to travel in straight lines called **rays**. A ray is the direction of energy flow and is perpendicular to the wavefronts. **Geometric (ray) optics** studies the paths of such rays when they reflect from surfaces and refract through transparent media. It fails when apertures shrink to a few wavelengths: then diffraction (Chapter 34) blurs the shadow edges and sets a fundamental limit on image sharpness.

Basic rules of ray optics:
1. In a uniform medium light travels in straight lines.
2. Rays are independent: crossing rays do not disturb each other.
3. Rays are reversible: if a ray travels from A to B along a path, a ray sent from B follows the same path back.

Images: when rays from a point $O$ actually converge to a point $I$ we get a **real image** (it can be caught on a screen). When rays only appear to diverge from $I$ it is a **virtual image** (seen in a plane mirror, for instance; it cannot be caught on a screen but the eye can still see it).

---

## 2. Reflection

### 2.1 Laws of reflection
At a smooth surface (specular reflection):
1. The incident ray, the reflected ray and the normal at the point of incidence lie in the same plane.
2. The angle of incidence equals the angle of reflection: $\theta_i=\theta_r$, both measured from the normal.

A rough surface scatters light in all directions (diffuse reflection), even though each tiny element obeys the same law.

### 2.2 Plane mirror
A plane mirror forms a virtual image that is the same size, upright and as far behind the mirror as the object is in front. *Proof:* two rays from a point object $O$ reflect so that, extended backwards, they meet at $I$; the two congruent right triangles formed (mirror-surface point, object, image) show $OP=PI$. The image is **laterally inverted** (left–right swapped, not up–down).

Consequences:
- **Minimum mirror height.** To see your full height you need a mirror at least half your height, with the top edge halfway between your eyes and the top of your head. The result is independent of your distance to the mirror.
- **Rotation of the mirror.** If a mirror rotates by $\theta$ about an axis in its plane, with the incident ray fixed, the reflected ray rotates by $2\theta$. (The normal turns by $\theta$, so the angle of incidence changes by $\theta$ and the angle between incident and reflected rays changes by $2\theta$.) This is the principle of the mirror galvanometer and optical levers.
- **Two mirrors inclined at angle $\theta$:** if $360^\circ/\theta$ is an integer $N$, the number of images of an object placed anywhere between them is $N-1$. For $\theta=90^\circ$ there are 3 images; at $60^\circ$, 5; for parallel mirrors the number is infinite.

---

## 3. Spherical Mirrors

A spherical mirror is a small part of a sphere. If the reflecting surface is the inside of the sphere it is **concave** (converging); if it is the outside, **convex** (diverging).

Terminology (Figure 1):
- **Pole** $P$: centre of the mirror surface.
- **Centre of curvature** $C$ and **radius of curvature** $R$: of the sphere.
- **Principal axis**: the line through $P$ and $C$.
- **Principal focus** $F$: the point where rays parallel and close to the axis converge (concave) or appear to diverge from (convex).
- **Focal length** $f$ = distance $PF$.

![Concave mirror ray diagram: object beyond C](assets/ch032-concave-mirror.svg)

### 3.1 The relation $f=R/2$
Consider a ray parallel to the axis hitting the mirror at $M$, at small height $h$. The normal at $M$ is the radius $CM$. If $\beta$ is the angle $MCP$, the angle of incidence is $\beta$ and the reflected ray makes angle $2\beta$ with the axis, meeting it at $F$. For small $\beta$ (paraxial approximation), $\sin\beta\approx\tan\beta\approx\beta$, so $PC=R\approx h/\beta$ and $PF\approx h/2\beta$. Thus
$$\boxed{f=\frac R2}.$$

### 3.2 Derivation of the mirror formula
For a concave mirror, let a point object $O$ on the axis be at distance $OP$ and its image $I$ at distance $PI$ (both in front of the mirror). A ray $OM$ strikes the mirror at $M$ at small height $h$; let $\alpha=\angle MOP$, $\beta=\angle MCP$ and $\gamma=\angle MIP$. The ray reflects with angle of incidence $\theta$ equal to the angle of reflection.

Since $\beta$ is the exterior angle of triangle $OMC$: $\beta=\alpha+\theta$. And $\gamma$ is the exterior angle of triangle $CMI$: $\gamma=\beta+\theta$. Eliminating $\theta$:
$$\alpha+\gamma=2\beta.$$
In the paraxial limit $\alpha\approx h/OP$, $\beta\approx h/R$ and $\gamma\approx h/PI$, so
$$\frac1{OP}+\frac1{PI}=\frac2R=\frac1f.$$
Because the result is independent of $h$, *all* paraxial rays from $O$ pass through $I$, so a sharp point image forms.

### 3.3 Cartesian sign convention
To use one formula for all cases we adopt the **new Cartesian convention**:
- Take the pole $P$ as origin; the principal axis as $x$-axis; the incident light travels in the $+x$ direction.
- Distances measured in the direction of incident light are positive; against it are negative.
- Heights above the axis are positive, below negative.

For a mirror, the object is in front, so the object distance $u$ is negative. For a concave mirror, $f$ and $R$ are negative; for a convex mirror, positive. The **mirror formula** is
$$\boxed{\frac1v+\frac1u=\frac1f=\frac2R}$$
and the **lateral magnification**
$$\boxed{m=\frac{h'}{h}=-\frac vu}.$$
Positive $m$ means upright (virtual); negative $m$ means inverted (real). $\lvert m\rvert>1$ means enlarged.

### 3.4 Images in spherical mirrors

| Object position (concave) | Image position | Nature | Size |
|---|---|---|---|
| At infinity | at $F$ | real, inverted | point-like |
| Beyond $C$ | between $F$ and $C$ | real, inverted | diminished |
| At $C$ | at $C$ | real, inverted | same size |
| Between $F$ and $C$ | beyond $C$ | real, inverted | magnified |
| At $F$ | at infinity | — | — |
| Between $F$ and $P$ | behind the mirror | virtual, upright | magnified |

A **convex** mirror always forms a virtual, upright, diminished image between $P$ and $F$, whatever the object position. That is why it is used for rear-view mirrors and shop security mirrors: it gives a wide field of view.

Uses of concave mirrors: shaving/make-up mirrors (object inside $F$), dentists' mirrors, headlamps and torches (source at $F$ to produce a parallel beam), solar cookers and telescope objectives.

### 3.5 Ray diagram rules
Three convenient rays from the top of the object:
1. A ray parallel to the axis reflects through $F$.
2. A ray through $F$ reflects parallel to the axis.
3. A ray through $C$ hits the mirror normally and reflects back along itself.

Where two of these meet (or appear to meet) is the image of the tip.

### 3.6 Spherical aberration and the parabolic mirror
Rays far from the axis (large $h$) do not focus at the same point as paraxial rays: this is **spherical aberration** and it blurs images. It can be reduced by stopping down the aperture or by using a **parabolic** mirror, which focuses *all* rays parallel to its axis exactly at one point (Level C problem 1). Large reflecting telescopes and satellite dishes use parabolic surfaces.

---

## 4. Refraction

When light crosses the boundary between two transparent media, its speed changes and generally its direction changes too. This is **refraction**. The frequency stays the same (the wave must be continuous at the boundary), and since $v=f\lambda$ the wavelength changes in proportion to the speed.

The **absolute refractive index** of a medium is $n=c/v$, where $v$ is the speed of light in it. Air: 1.0003; water: 1.33; glass: 1.5–1.9; diamond: 2.42.

### 4.1 Snell's law
At the boundary between medium 1 ($n_1$) and medium 2 ($n_2$):
1. The incident ray, refracted ray and normal are coplanar.
2. $\boxed{n_1\sin\theta_1=n_2\sin\theta_2}$

Light bends *towards* the normal when entering a medium of higher $n$ and *away* from the normal when entering a medium of lower $n$. The ray paths are reversible.

**Derivation from wavefronts.** A plane wavefront with speed $v_1$ in medium 1 meets the boundary at angle $\theta_1$. During the time $\Delta t$ in which one end of the wavefront travels $v_1\Delta t$ in medium 1, the other end travels $v_2\Delta t$ in medium 2. The wavefront edge on the boundary has length $\ell$; then $\sin\theta_1=v_1\Delta t/\ell$ and $\sin\theta_2=v_2\Delta t/\ell$. Dividing, $\sin\theta_1/\sin\theta_2=v_1/v_2=n_2/n_1$. (See also Chapter 34, Huygens' principle.)

### 4.2 Fermat's principle
**Fermat's principle:** the path actually taken by light between two points is the one for which the travel time is stationary (usually a minimum). It contains reflection and refraction as consequences; see Example 12 for a calculus derivation of Snell's law. It also explains why light follows a curved path in a medium with a varying refractive index.

![Refraction and total internal reflection](assets/ch032-snell-tir.svg)

### 4.3 Refraction through a parallel-sided slab
A ray passing through a slab of thickness $t$ emerges parallel to its original direction (both refractions give equal and opposite bending), but is **displaced laterally** by
$$d=\frac{t\sin(\theta_1-\theta_2)}{\cos\theta_2}.$$
*Derivation:* the ray inside travels a path $t/\cos\theta_2$. The perpendicular distance between the original line and the emergent line is this path times $\sin(\theta_1-\theta_2)$.

### 4.4 Apparent depth
An object under water looks closer to the surface. Consider a point $O$ at real depth $d$ below a water surface ($n$). A ray from $O$ making a small angle $\theta_1$ to the normal emerges in air at $\theta_2$ with $n\sin\theta_1=\sin\theta_2$. The eye extends the emergent ray backward to an apparent point $I$ at apparent depth $d'$. For a horizontal offset $x$ at the surface, $\tan\theta_1=x/d$ and $\tan\theta_2=x/d'$. For nearly vertical viewing (small angles) $\tan\approx\sin$, so $n\,\dfrac xd\approx\dfrac x{d'}$, giving
$$\boxed{d'=\frac dn}.$$
Real depth/apparent depth $=n$. For layers of thickness $t_i$ and index $n_i$ the apparent depth below the top surface is $\sum t_i/n_i$. (Looking *down* at an object in a denser medium it seems raised; seen from below, a bird above the water appears higher.)

---

## 5. Total Internal Reflection

When light goes from a denser medium ($n_2$) to a less dense one ($n_1<n_2$), the refracted ray bends away from the normal. As the angle of incidence increases there comes a value, the **critical angle** $\theta_c$, at which the refracted ray grazes the surface ($\theta_1=90^\circ$):
$$\boxed{\sin\theta_c=\frac{n_1}{n_2}}\qquad(\text{for glass–air, }\sin\theta_c=1/n).$$
For incidence angles larger than $\theta_c$ there is no refracted ray: all the light is reflected. This is **total internal reflection (TIR)** (conditions: light travels from denser to rarer medium and $\theta>\theta_c$).

Critical angles: water–air $48.8^\circ$; crown glass ($n=1.5$) $41.8^\circ$; diamond $24.4^\circ$. The small critical angle of diamond means that light entering a well-cut diamond suffers repeated TIR and emerges mostly from the top, giving its brilliance.

**Applications:**
- **Right-angle prisms** ($45^\circ$ in glass, $\theta_c=41.8^\circ$) reflect light with no loss (binoculars, periscopes).
- **Optical fibres.**
- **Mirages** and sparkle of air bubbles under water.
- Retroreflectors on bicycles and cars.

### 5.1 Optical fibres
An optical fibre has a core of index $n_1$ surrounded by a cladding of lower index $n_2$. Light entering the end of the fibre at an angle $\theta_0$ to the axis (from air) refracts to angle $\theta_r$ with $\sin\theta_0=n_1\sin\theta_r$ and strikes the core–cladding boundary at angle $90^\circ-\theta_r$. For TIR we need $\sin(90^\circ-\theta_r)=\cos\theta_r\ge n_2/n_1$. The limiting case gives the largest acceptance angle:
$$\sin\theta_{0,\max}=n_1\sin\theta_r=n_1\sqrt{1-\frac{n_2^2}{n_1^2}}=\sqrt{n_1^2-n_2^2}.$$
The quantity $\text{NA}=\sqrt{n_1^2-n_2^2}$ is the **numerical aperture**; the acceptance cone has half-angle $\theta_{0,\max}=\sin^{-1}(\text{NA})$ (if $\text{NA}>1$, all incident angles are accepted).

Fibres carry telephone, internet and TV signals as infrared pulses with very low loss (0.2 dB/km). In **step-index multimode fibres** rays at different angles take different times, spreading pulses (modal dispersion, Level C problem 5); **single-mode fibres** with very thin cores avoid this. Bundles of fibres are used in medical endoscopes.

---

## 6. Prisms and Dispersion

### 6.1 Deviation by a prism
A prism with apex angle $A$ bends a ray towards its base. A ray enters the first face at angle $i$, refracts to $r_1$, strikes the second face at $r_2$ and emerges at angle $e$. Geometry gives:
- $r_1+r_2=A$ (the two normals and the faces form a quadrilateral).
- The total deviation $D=(i-r_1)+(e-r_2)=\boxed{i+e-A}$.

![Deviation of a ray by a prism](assets/ch032-prism.svg)

Plotting $D$ against $i$ gives a curve with a minimum. At the **minimum deviation** $D_m$, $i=e$ and $r_1=r_2=A/2$, so the ray inside is parallel to the base. 

*Proof that $D$ is minimum at $i=e$.* From Snell's law $\sin i=n\sin r_1$ and $\sin e=n\sin r_2$; with $r_1+r_2=A$ we have $dr_2=-dr_1$. Differentiate: $\cos i\,di=n\cos r_1dr_1$ and $\cos e\,de=n\cos r_2\,dr_2=-n\cos r_2\,dr_1$. So
$$\frac{de}{di}=-\frac{\cos i\cos r_2}{\cos e\cos r_1}.$$
$D=i+e-A$ is stationary when $dD/di=1+de/di=0$, i.e. $\cos i\cos r_2=\cos e\cos r_1$. Squaring and substituting $\cos^2i=1-n^2\sin^2r_1$ and $\cos^2e=1-n^2\sin^2r_2$:
$(1-n^2\sin^2r_1)(1-\sin^2r_2)=(1-n^2\sin^2r_2)(1-\sin^2r_1)$, which simplifies to $(n^2-1)(\sin^2r_2-\sin^2r_1)=0$, so $r_1=r_2$ and hence $i=e$.

At minimum deviation $i=(A+D_m)/2$ and $r=A/2$, so
$$\boxed{n=\frac{\sin\frac{A+D_m}2}{\sin\frac A2}}.$$
This is the standard laboratory method of measuring the refractive index of glass or liquids.

**Thin prism** (small $A$, small angles): $\sin\approx$ angle, $D\approx(n-1)A$, independent of the angle of incidence for rays near normal incidence.

**Limit on the prism angle.** For a ray to emerge at all, $r_2$ must be less than the critical angle $\theta_c$. Since $r_1+r_2=A$ and $r_1$ cannot exceed $\theta_c$ (the case of grazing incidence, $i=90^\circ$), the smallest possible $r_2$ is $A-\theta_c$. This must be less than $\theta_c$, so a ray can pass only if $A<2\theta_c$ (Level C problem 3).

### 6.2 Dispersion
$n$ depends on wavelength: in glass, blue is slowed more than red, so $n_{\text{violet}}>n_{\text{red}}$ (**normal dispersion**). Empirically $n\approx a+b/\lambda^2$ (Cauchy's formula). A prism therefore spreads white light into a spectrum: violet deviated most, red least. 

Quantities (thin prism, $A$ small):
- **Angular dispersion:** $\delta_v-\delta_r=(n_v-n_r)A$.
- **Mean deviation:** $\delta_y=(n_y-1)A$ (for yellow).
- **Dispersive power:** $\displaystyle\omega=\frac{n_v-n_r}{n_y-1}$, a property of the material (typically 0.02–0.03 for crown glass, higher for flint).

**Combination of prisms.**
- *Deviation without dispersion (achromatic prism):* place two thin prisms of angles $A$, $A'$ (different glasses, inverted relative to each other) so that the dispersions cancel, $(n_v-n_r)A=(n_v'-n_r')A'$. The net deviation $(n_y-1)A-(n_y'-1)A'$ is then still nonzero.
- *Dispersion without deviation (direct-vision prism):* choose $(n_y-1)A=(n_y'-1)A'$ so the mean deviations cancel; the colours remain spread.

The same idea is used in achromatic lenses ([Chapter 33](033-lenses-instruments.md)).

### 6.3 The rainbow
A rainbow is sunlight dispersed by raindrops, each ray refracting into a spherical drop, reflecting once from the back surface, and refracting out. For a given incidence angle $i$ and refraction $r$ the total deviation is $D=180^\circ+2i-4r$. Many rays leave with a deviation near the *minimum*, concentrating light in a narrow direction (the "rainbow angle"). Setting $dD/di=0$ gives $\cos^2i=(n^2-1)/3$ (Level C problem 7), which for water ($n=1.333$) gives $i=59.4^\circ$ and the bow at $42.1^\circ$ from the anti-solar direction. Because $n$ is larger for violet, violet bends more and appears on the inside (about $40.6^\circ$) and red on the outside ($42.4^\circ$). The fainter secondary bow (two internal reflections) has reversed colours.

### 6.4 Other natural phenomena
- **Mirages.** On a hot road the air next to the ground is hotter and so less dense (lower $n$). Rays coming from the sky and heading steeply down gradually bend away from the normal in successive layers and can be totally internally reflected (Level B problem 12), so the eye sees an inverted image of the sky that looks like a pool of water. A *superior mirage* arises over cold water when warm air lies above cold dense air and objects appear raised and sometimes inverted.
- **Atmospheric refraction.** Since air gets denser downwards, light from a star bends towards the vertical, and objects at the horizon appear higher than they are. The Sun is visible for about two minutes beyond the geometric sunset, and the setting Sun looks flattened. Twinkling is caused by turbulent fluctuations in $n$.

---

## 7. Refraction at a Single Spherical Surface

Consider a spherical surface of radius $R$ separating medium 1 ($n_1$) from medium 2 ($n_2$), with the centre of curvature $C$ in medium 2 (a surface convex towards the incoming light). A point object $O$ in medium 1 on the axis forms an image $I$ in medium 2.

![Refraction at a spherical surface](assets/ch032-spherical-surface.svg)

A paraxial ray $OM$ hits the surface at height $h$. Let $\alpha=\angle MOP$, $\beta=\angle MCP$, $\gamma=\angle MIP$ and let $i$, $r$ be the angles of incidence and refraction at $M$ (measured against the normal $CM$).

- Exterior angle of triangle $OMC$: $i=\alpha+\beta$.
- Exterior angle of triangle $MCI$ (with $I$ beyond $C$ as drawn, but the result is general): $\beta=r+\gamma$, so $r=\beta-\gamma$.
- Paraxial Snell: $n_1i=n_2r$, thus $n_1(\alpha+\beta)=n_2(\beta-\gamma)$, or
$$n_1\alpha+n_2\gamma=(n_2-n_1)\beta.$$
With $\alpha=h/\lvert OP\rvert$, $\beta=h/R$, $\gamma=h/PI$ and the Cartesian convention (object distance $u<0$):
$$\boxed{\frac{n_2}{v}-\frac{n_1}{u}=\frac{n_2-n_1}{R}}$$
The lateral magnification is
$$m=\frac{n_1v}{n_2u}.$$
Signs: $R$ is positive if $C$ is on the outgoing side (right) of the surface. A flat surface has $R\to\infty$: $v=\dfrac{n_2}{n_1}u$, which reproduces the apparent-depth result.

Setting $u\to-\infty$ gives the second focal length $f_2=\dfrac{n_2R}{n_2-n_1}$ and $v\to\infty$ gives $f_1=-\dfrac{n_1R}{n_2-n_1}$. Applying this equation to two surfaces in succession gives the lens maker's formula of [Chapter 33](033-lenses-instruments.md).

---

## Worked Examples

### Example 1 — Two inclined mirrors, and a rotating mirror

**Given:**
- (a) two plane mirrors meeting at $60^\circ$
- (b) a fixed ray strikes a plane mirror that rotates by $15^\circ$ about an axis in its plane

**Find:**
- (a) the number of images
- (b) the rotation of the reflected ray

**Solution:**

**Step 1 — (a) Number of images.** Use $N = 360^\circ/\theta$ images-plus-one for mirrors at angle $\theta$.

$$N = \frac{360^\circ}{60^\circ} = 6$$

$$\text{images} = N - 1 = 5$$

**Step 2 — (b) Rotating mirror.** Rotating a mirror by $\alpha$ turns the reflected ray by $2\alpha$.

$$\Delta = 2 \times 15^\circ = 30^\circ$$

**Answer:** (a) 5 images; (b) the reflected ray rotates by $30^\circ$.

### Example 2 — Concave mirror, real image

**Given:**
- concave mirror, $R = 40$ cm
- object 30 cm in front of the pole

**Find:** image position and magnification.

**Solution:**

**Step 1 — Apply the sign convention.**

$$f = \frac R2 = -20\ \text{cm}, \qquad u = -30\ \text{cm}$$

**Step 2 — Mirror formula.**

$$\frac1v = \frac1f - \frac1u = -\frac1{20} + \frac1{30} = -\frac1{60}$$

$$v = -60\ \text{cm}\quad(\text{real, in front})$$

**Step 3 — Magnification.**

$$m = -\frac vu = -\frac{-60}{-30} = -2$$

**Check:** the object is between $F$ (20 cm) and $C$ (40 cm), so the image should be beyond $C$, real, inverted and magnified ✓

**Answer:** $v = -60$ cm (real), $m = -2$: inverted and twice the size.

### Example 3 — Concave mirror, virtual image

**Given:**
- same mirror ($f = -20$ cm)
- object 10 cm from the pole ($u = -10$ cm)

**Find:** image position and magnification.

**Solution:**

**Step 1 — Mirror formula.**

$$\frac1v = -\frac1{20} + \frac1{10} = \frac1{20}$$

$$v = +20\ \text{cm}\quad(20\ \text{cm behind the mirror, virtual})$$

**Step 2 — Magnification.**

$$m = -\frac{20}{-10} = +2$$

**Check:** the object is inside $F$, so the image is upright and enlarged (shaving-mirror use) ✓

**Answer:** $v = +20$ cm (virtual), $m = +2$.

### Example 4 — Convex mirror

**Given:**
- convex mirror, $R = +50$ cm ($f = +25$ cm)
- object 50 cm in front ($u = -50$ cm)

**Find:** image position and magnification.

**Solution:**

**Step 1 — Mirror formula.**

$$\frac1v = \frac1{25} - \frac1{-50} = \frac1{25} + \frac1{50} = \frac3{50}$$

$$v = +16.7\ \text{cm}$$

**Step 2 — Magnification.**

$$m = -\frac{16.7}{-50} = +0.333$$

**Check:** virtual, upright, one-third the size, lying between $P$ and $F$ ✓

**Answer:** $v = +16.7$ cm (virtual), $m = +0.333$.

### Example 5 — Snell's law

**Given:**
- light in air strikes glass, $n = 1.52$
- angle of incidence $40^\circ$

**Find:** angle of refraction and speed in glass.

**Solution:**

**Step 1 — Snell's law.**

$$\sin\theta_2 = \frac{\sin40^\circ}{1.52} = \frac{0.6428}{1.52} = 0.4229$$

$$\theta_2 = 25.0^\circ$$

**Step 2 — Speed in glass.**

$$v = \frac{c}{1.52} = 1.97\times10^8\ \text{m/s}$$

**Check:** the ray bends toward the normal, as expected on entering a denser medium ✓

**Answer:** $\theta_2 = 25.0^\circ$, $v = 1.97\times10^8$ m/s.

### Example 6 — Lateral shift through a slab

**Given:**
- glass slab, $n = 1.5$, thickness $t = 6.0$ cm
- $\theta_1 = 45^\circ$

**Find:** the lateral shift $d$.

**Solution:**

**Step 1 — Refraction angle.**

$$\sin\theta_2 = \frac{0.7071}{1.5} = 0.4714$$

$$\theta_2 = 28.1^\circ$$

**Step 2 — Lateral shift.**

$$d = \frac{t\sin(\theta_1-\theta_2)}{\cos\theta_2} = \frac{6.0\sin16.9^\circ}{\cos28.1^\circ} = \frac{6.0(0.2907)}{0.8819} = 1.97\ \text{cm}$$

**Check:** $d < t\sin\theta_1 = 4.2$ cm ✓

**Answer:** $d = 1.97$ cm.

### Example 7 — Apparent depth

**Given:**
- fish at depth 2.4 m in water ($n = 1.33$), viewed from above
- second case: 0.5 m of oil ($n = 1.47$) floating on 2.0 m of water

**Find:** the apparent depth in each case.

**Solution:**

**Step 1 — Fish in water.**

$$d' = \frac{2.4}{1.33} = 1.80\ \text{m}$$

**Step 2 — Coin under oil and water.** Add the apparent depth of each layer.

$$d' = \frac{0.5}{1.47} + \frac{2.0}{1.33} = 0.34 + 1.50 = 1.84\ \text{m}$$

**Answer:** the fish appears 1.80 m deep; the coin appears 1.84 m below the surface.

### Example 8 — Critical angle and fibre

**Given:**
- glass to air, $n = 1.5$
- fibre core $n_1 = 1.48$, cladding $n_2 = 1.46$

**Find:**
- the critical angle for glass–air
- the numerical aperture and acceptance half-angle of the fibre
- the critical angle at the core–cladding boundary

**Solution:**

**Step 1 — Glass–air critical angle.**

$$\sin\theta_c = \frac{1}{1.5} = 0.667 \quad\Rightarrow\quad \theta_c = 41.8^\circ$$

**Step 2 — Numerical aperture.**

$$\text{NA} = \sqrt{1.48^2 - 1.46^2} = \sqrt{0.0588} = 0.2425$$

**Step 3 — Acceptance half-angle.**

$$\theta_{\max} = \sin^{-1}0.2425 = 14.0^\circ$$

**Step 4 — Core–cladding critical angle.**

$$\theta_c = \sin^{-1}\frac{1.46}{1.48} = 80.6^\circ$$

**Answer:** $41.8^\circ$ (glass–air); $\text{NA} = 0.2425$, acceptance half-angle $14.0^\circ$; core–cladding critical angle $80.6^\circ$.

### Example 9 — Prism at minimum deviation

**Given:**
- prism apex angle $A = 60^\circ$, $n = 1.50$
- also a thin $5^\circ$ prism of the same glass

**Find:** $D_m$ for the $60^\circ$ prism and $D$ for the thin prism.

**Solution:**

**Step 1 — Prism formula.**

$$\sin\frac{A+D_m}{2} = 1.5\sin30^\circ = 0.75$$

**Step 2 — Solve for $D_m$.**

$$\frac{A+D_m}{2} = 48.59^\circ$$

$$D_m = 2(48.59^\circ) - 60^\circ = 37.2^\circ$$

**Step 3 — Thin prism.**

$$D = (n-1)A = 0.5 \times 5^\circ = 2.5^\circ$$

**Answer:** $D_m = 37.2^\circ$; thin-prism $D = 2.5^\circ$.

### Example 10 — Dispersion

**Given:**
- $60^\circ$ prism, $n_r = 1.514$, $n_v = 1.532$
- thin $8^\circ$ prism of the same glass, $n_y = 1.52$

**Find:**
- the angular spread of red and violet at minimum deviation
- the angular dispersion and dispersive power of the thin prism

**Solution:**

**Step 1 — Minimum deviation for red.**

$$D_r = 2\sin^{-1}(1.514\sin30^\circ) - 60^\circ = 38.4^\circ$$

**Step 2 — Minimum deviation for violet.**

$$D_v = 2\sin^{-1}(1.532\sin30^\circ) - 60^\circ = 40.0^\circ$$

**Step 3 — Angular spread.**

$$D_v - D_r = 1.6^\circ$$

**Step 4 — Thin prism dispersion.**

$$(n_v - n_r)A = (1.532-1.514)(8^\circ) = 0.144^\circ$$

**Step 5 — Dispersive power.**

$$\omega = \frac{n_v - n_r}{n_y - 1} = \frac{0.018}{0.52} = 0.035$$

**Answer:** spread $= 1.6^\circ$; thin-prism dispersion $= 0.144^\circ$; $\omega = 0.035$.

### Example 11 — Refraction at a spherical surface

**Given:**
- point object in air 30 cm from the vertex of a convex glass surface
- $n = 1.5$, $R = +10$ cm, $u = -30$ cm

**Find:** image position and magnification.

**Solution:**

**Step 1 — Surface equation.**

$$\frac{1.5}{v} - \frac{1}{-30} = \frac{1.5-1}{10}$$

**Step 2 — Solve for $v$.**

$$\frac{1.5}{v} = 0.0500 - 0.0333 = 0.01667$$

$$v = +90\ \text{cm}$$

**Step 3 — Magnification.**

$$m = \frac{n_1v}{n_2u} = \frac{1(90)}{1.5(-30)} = -2$$

**Answer:** a real image 90 cm inside the glass; $m = -2$ (inverted and doubled).

### Example 12 — Snell's law from Fermat's principle (calculus)

**Given:**
- $A$ in medium 1 (speed $v_1$) at perpendicular distance $a$ above a flat boundary
- $B$ in medium 2 (speed $v_2$) at perpendicular distance $b$ below it
- horizontal separation $d$; the ray crosses the boundary at horizontal distance $x$ from $A$

**Find:** the path of least time.

**Solution:**

**Step 1 — Travel time.**

$$T(x) = \frac{\sqrt{a^2+x^2}}{v_1} + \frac{\sqrt{b^2+(d-x)^2}}{v_2}$$

**Step 2 — Minimise.** Set $dT/dx = 0$.

$$\frac{x}{v_1\sqrt{a^2+x^2}} - \frac{d-x}{v_2\sqrt{b^2+(d-x)^2}} = 0$$

**Step 3 — Identify the angles from the normal.**

$$\frac{x}{\sqrt{a^2+x^2}} = \sin\theta_1, \qquad \frac{d-x}{\sqrt{b^2+(d-x)^2}} = \sin\theta_2$$

**Step 4 — Combine.**

$$\frac{\sin\theta_1}{v_1} = \frac{\sin\theta_2}{v_2} \quad\Rightarrow\quad n_1\sin\theta_1 = n_2\sin\theta_2$$

**Check:** the second derivative $d^2T/dx^2 > 0$ confirms a minimum time ✓

**Answer:** $n_1\sin\theta_1 = n_2\sin\theta_2$ (Snell's law).

### Example 13 — Prism with non-minimum deviation

**Given:**
- $A = 60^\circ$, $n = 1.50$
- angle of incidence $i = 50^\circ$

**Find:** the deviation $D$.

**Solution:**

**Step 1 — First refraction.**

$$\sin r_1 = \frac{\sin50^\circ}{1.5} = 0.5107 \quad\Rightarrow\quad r_1 = 30.7^\circ$$

**Step 2 — Second face.**

$$r_2 = A - r_1 = 60^\circ - 30.7^\circ = 29.3^\circ$$

**Step 3 — Emergence angle.**

$$\sin e = 1.5\sin29.3^\circ = 0.7340 \quad\Rightarrow\quad e = 47.2^\circ$$

**Step 4 — Deviation.**

$$D = i + e - A = 50^\circ + 47.2^\circ - 60^\circ = 37.2^\circ$$

**Check:** this is essentially the minimum ($37.18^\circ$), a sign of the flatness of the minimum ✓

**Answer:** $D = 37.2^\circ$.

---

## Common Mistakes
- Mixing sign conventions: use one convention throughout. With the Cartesian convention real objects have $u<0$ and a concave mirror has $f<0$.
- Measuring angles from the surface rather than from the normal.
- Believing that a plane mirror reverses top and bottom (it swaps front and back; left–right inversion is a consequence of how *you* turn around).
- Using $f=R/2$ for a spherical *refracting surface* (it is for mirrors only).
- Applying total internal reflection when light goes from a less dense to a denser medium (it is impossible), or forgetting the condition $\theta>\theta_c$.
- Stating that the frequency of light changes in refraction. Only speed and wavelength change.
- Using $d'=d/n$ for large viewing angles: it is a near-normal (paraxial) result.
- Taking the minimum deviation formula $n=\sin\frac{A+D}{2}/\sin\frac A2$ with a deviation that is not the minimum.
- Treating the focus of a spherical mirror as sharp for wide beams: spherical aberration.
- Forgetting that $D=(n-1)A$ holds only for thin prisms (small angles).

---

## Practice Sets

### Level A — Basic

1. A ray strikes a plane mirror at an angle of incidence of $35^\circ$. What is the angle between the incident and reflected rays?
2. What is the minimum height of a plane mirror in which a 1.8 m tall person can see their whole body?
3. A concave mirror has radius of curvature 30 cm. What is its focal length?
4. An object is placed 20 cm in front of a concave mirror of focal length 15 cm. Find the image distance and the magnification.
5. Light in air hits water ($n=1.33$) at $30^\circ$. Find the angle of refraction.
6. Find the speed of light in diamond ($n=2.42$).
7. Find the critical angle for a medium of refractive index 1.6 surrounded by air.
8. A coin is at the bottom of a pool 1.0 m deep (real depth). How deep does it appear when viewed from directly above? ($n=1.33$)
9. A thin prism of angle $6^\circ$ and $n=1.5$ deviates a ray by what angle?
10. A convex mirror has $f=+10$ cm. An object is 30 cm in front of it. Find the image distance and the magnification.
11. How many images are formed by two plane mirrors at $90^\circ$ to each other?
12. How long does light take to pass through a glass plate ($n=1.5$) 2.0 cm thick at normal incidence?

### Level B — Standard

1. A concave mirror produces a real image three times the size of an object, on a screen 80 cm from the mirror. Find the object distance and the focal length.
2. A convex shop mirror has a radius of curvature 1.0 m. A car is 8.0 m from the mirror. Find the image position and magnification.
3. A concave shaving mirror gives an upright image 2.5 times the size of a face placed 20 cm in front of it. Find the focal length and radius of curvature.
4. Light in air strikes the water surface ($n=1.33$) at $55^\circ$. Find the angle of refraction and the angle between the reflected and refracted rays.
5. A glass slab ($n=1.5$) of thickness 8.0 cm is traversed by a ray at $60^\circ$ incidence. Find the lateral displacement of the ray.
6. A tank holds 2.0 m of water ($n=1.33$) under 0.50 m of oil ($n=1.47$). Find the apparent depth of the bottom as seen from above. Also find the apparent depth of a 3.0 m deep pool of water alone.
7. An optical fibre has core index 1.50 and cladding index 1.45. Find the critical angle at the core–cladding boundary, the numerical aperture and the acceptance half-angle in air.
8. A $60^\circ$ prism has refractive index 1.62. Find its angle of minimum deviation.
9. A ray strikes a $30^\circ$ prism of $n=1.5$ normally at its first face. Find the angle of deviation.
10. A glass rod ($n=1.5$) has its end ground into a convex hemisphere of radius 4.0 cm. A point object on the axis is 20 cm in front of the end (in air). Find the image position and magnification.
11. A small fish is in a spherical bowl of radius 20 cm filled with water ($n=1.33$) at a distance of 10 cm from the nearest point of the wall (ignore the thin glass). Find where an observer looking along the axis through that nearest wall sees it, and the magnification.
12. On a desert road the air near the ground has $n=1.000270$ and the air a little higher has $n=1.000290$. Find the smallest angle of incidence (from the vertical) at the boundary at which a downward ray is totally internally reflected.

### Level C — Challenge

1. A parabolic mirror has the profile $y=x^2/4f$ with the axis along $y$. Show that a ray travelling parallel to the axis, striking at any $x$, reflects through the point $(0,f)$.
2. For a spherical mirror show **Newton's relation** $xx'=f^2$, where $x$ and $x'$ are the object and image distances from the focus. A concave mirror forms a real image twice as large as the object, and the object and image are 30 cm apart. Find the focal length.
3. (a) Derive $n=\sin\frac{A+D_m}2/\sin\frac A2$ for a prism. (b) Show that no ray can pass through a prism of apex angle $A$ and index $n$ unless $A<2\sin^{-1}(1/n)$ and find the maximum $A$ for $n=1.5$.
4. **Lifeguard problem.** A lifeguard is on a beach 40 m from the water line, and a swimmer is 30 m into the water, 100 m along the shore from the lifeguard's perpendicular. The lifeguard runs at 6.0 m/s on sand and swims at 1.5 m/s. By minimising the total time, find where she should enter the water and the minimum time. Show that the path obeys a Snell-type law.
5. A step-index fibre has core $n_1=1.48$ and cladding $n_2=1.46$ and length 1.0 km. Find the difference in arrival times between an axial ray and the ray travelling at the largest angle that is still guided. Estimate the maximum pulse rate if pulses must be separated by at least $2\Delta t$.
6. A solid glass sphere of radius $R$ and refractive index $n$ is illuminated by a thin parallel beam along a diameter. (a) For what $n$ does the paraxial light focus exactly at the back surface of the sphere? (b) For $n=1.5$, find the position of the final image relative to the rear vertex.
7. **Rainbow angle.** A ray enters a spherical water drop with angle of incidence $i$, reflects once inside and leaves. (a) Show the total deviation is $D=180^\circ+2i-4r$. (b) Show that $D$ is a minimum when $\cos^2i=(n^2-1)/3$. (c) Compute the corresponding rainbow angle $180^\circ-D$ for red ($n=1.331$) and violet ($n=1.343$).
8. In a medium whose refractive index varies with height, $n=n(y)$, show that a ray initially horizontal follows a path with curvature $\kappa=\dfrac1n\dfrac{dn}{dy}$ at that point (bending towards higher $n$). What refractive-index gradient would make a horizontal ray follow the curvature of the Earth ($R_E=6371$ km) with $n\approx1$?

---

## Chapter Summary
- Ray optics is valid when objects and apertures are much larger than $\lambda$. Rays are reversible.
- Reflection: $\theta_i=\theta_r$. Plane mirror image: virtual, same size, as far behind as the object is in front. Rotating the mirror by $\theta$ turns the reflected ray by $2\theta$.
- Spherical mirror: $f=R/2$, $\dfrac1v+\dfrac1u=\dfrac1f$, $m=-v/u$ (Cartesian convention).
- Refraction: $n=c/v$, $n_1\sin\theta_1=n_2\sin\theta_2$; derived from Fermat's principle or wavefronts. Frequency unchanged; $\lambda=\lambda_0/n$.
- Slab shift $d=t\sin(\theta_1-\theta_2)/\cos\theta_2$; apparent depth $d'=d/n$.
- TIR for $n_2>n_1$ and $\theta>\theta_c=\sin^{-1}(n_1/n_2)$. Fibres: $\text{NA}=\sqrt{n_1^2-n_2^2}$.
- Prism: $D=i+e-A$; $n=\sin\frac{A+D_m}2/\sin\frac A2$; thin prism $D=(n-1)A$. Dispersion arises because $n$ depends on $\lambda$; dispersive power $\omega=(n_v-n_r)/(n_y-1)$.
- Refraction at a spherical surface: $\dfrac{n_2}v-\dfrac{n_1}u=\dfrac{n_2-n_1}R$.
- Natural optics: rainbows (minimum deviation near $138^\circ$, i.e. $42^\circ$), mirages, atmospheric refraction.

---

## Formula Sheet

| Quantity | Formula | Notes |
|---|---|---|
| Law of reflection | $\theta_i=\theta_r$ | from the normal |
| Rotating mirror | reflected ray turns by $2\theta$ | |
| Images, two mirrors at $\theta$ | $N=360^\circ/\theta-1$ | if $360^\circ/\theta$ is an integer |
| Focal length of a mirror | $f=R/2$ | paraxial |
| Mirror formula | $\dfrac1v+\dfrac1u=\dfrac1f$ | Cartesian convention |
| Magnification (mirror) | $m=-v/u$ | |
| Refractive index | $n=c/v$ | |
| Snell's law | $n_1\sin\theta_1=n_2\sin\theta_2$ | |
| Slab shift | $d=t\sin(\theta_1-\theta_2)/\cos\theta_2$ | |
| Apparent depth | $d'=d/n$ | near-normal viewing |
| Critical angle | $\sin\theta_c=n_1/n_2$ | $n_2>n_1$ |
| Numerical aperture | $\sqrt{n_1^2-n_2^2}$ | fibre |
| Prism deviation | $D=i+e-A$ | $r_1+r_2=A$ |
| Prism formula | $n=\dfrac{\sin\frac{A+D_m}2}{\sin\frac A2}$ | min. deviation |
| Thin prism | $D=(n-1)A$ | |
| Dispersive power | $\omega=\dfrac{n_v-n_r}{n_y-1}$ | |
| Spherical refraction | $\dfrac{n_2}v-\dfrac{n_1}u=\dfrac{n_2-n_1}R$ | $m=\dfrac{n_1v}{n_2u}$ |

---

## Answer Key

### Level A
1. $70^\circ$.
2. $0.90$ m.
3. $-15$ cm (concave; magnitude 15 cm).
4. $1/v=-1/15+1/20$, $v=-60$ cm (real); $m=-3$.
5. $\sin\theta_2=0.5/1.33$, $\theta_2=22.1^\circ$.
6. $1.24\times10^8$ m/s.
7. $\theta_c=\sin^{-1}(1/1.6)=38.7^\circ$.
8. $0.75$ m.
9. $(n-1)A=3^\circ$.
10. $v=+7.5$ cm (virtual, behind); $m=+0.25$.
11. 3.
12. $t=nd/c=1.0\times10^{-10}$ s.

### Level B
1. $m=-3$, $v=-80$ cm so $u=-26.7$ cm; $f=-20$ cm (concave, $\lvert f\rvert=20$ cm).
2. $f=+0.50$ m, $u=-8.0$ m: $v=+0.47$ m (behind mirror, virtual); $m=+0.059$.
3. $m=+2.5$, $u=-20$: $v=+50$ cm; $1/f=1/50-1/20$, $f=-33.3$ cm; $R=-66.7$ cm (concave, magnitude 66.7 cm).
4. $\theta_2=38.0^\circ$; angle between reflected and refracted $=180^\circ-55^\circ-38.0^\circ=87.0^\circ$.
5. $\theta_2=35.3^\circ$; $d=8\sin24.7^\circ/\cos35.3^\circ=4.10$ cm.
6. $0.50/1.47+2.0/1.33=1.84$ m; 3.0 m pool: $2.26$ m.
7. $\theta_c=75.2^\circ$; $\text{NA}=0.384$; half-angle $22.6^\circ$.
8. $\sin\frac{A+D_m}2=1.62\times0.5=0.81$, so $\frac{A+D_m}2=54.1^\circ$, $D_m=48.2^\circ$.
9. $r_1=0$, $r_2=30^\circ$, $\sin e=0.75$, $e=48.6^\circ$; $D=e-A=18.6^\circ$.
10. $\dfrac{1.5}v-\dfrac1{-20}=\dfrac{0.5}{4}$ gives $v=+20$ cm (inside the glass, real); $m=\dfrac{1(20)}{1.5(-20)}=-0.667$.
11. Light goes water to air; $R=-20$ cm (centre on the incident side): $\dfrac1v-\dfrac{1.33}{-10}=\dfrac{1-1.33}{-20}$, so $\dfrac1v=0.0165-0.133=-0.1165$, $v=-8.6$ cm (virtual, 8.6 cm behind the wall); $m=\dfrac{1.33(-8.58)}{1(-10)}=+1.14$.
12. $\sin\theta_c=1.000270/1.000290=0.99998$, $\theta_c=89.64^\circ$ (within $0.36^\circ$ of grazing).

### Level C
- **C1.** All parallel rays reflect through $(0,f)$.
  - Surface normal direction is $(-x/2f,\,1)$.
  - Incoming direction $(0,-1)$ reflects via $d'=d-2(d\cdot\hat n)\hat n$, giving direction $\propto\big(-x/f,\;1-x^2/4f^2\big)$.
  - Start at $(x,\,x^2/4f)$; reaching $x=0$ requires parameter $t=f$.
  - Then $y=x^2/4f+f(1-x^2/4f^2)=f$ for all $x$.
- **C2.** $f=20$ cm ($R=40$ cm).
  - With $u=-(f+x)$, $v=-(f+x')$: $\dfrac{1}{f+x}+\dfrac1{f+x'}=\dfrac1f$ gives $xx'=f^2$ (or use similar triangles at the focus).
  - For $m=-2$: $v=2u$, so separation $=\lvert v\rvert-\lvert u\rvert=\lvert u\rvert=30$ cm.
  - So $\lvert u\rvert=30$, $\lvert v\rvert=60$.
  - $f=\dfrac{30\cdot60}{90}=20$ cm.
- **C3.** (a) $n=\sin\frac{A+D_m}2/\sin\frac A2$; (b) $A_{\max}=83.6^\circ$ for $n=1.5$.
  - (a) At minimum deviation $r_1=r_2=A/2$ and $i=(A+D_m)/2$; apply Snell.
  - (b) The ray must exit: $r_2<\theta_c$.
  - Any incident ray has $r_1\le\theta_c$ (grazing incidence gives $r_1=\theta_c$), so $r_2=A-r_1\ge A-\theta_c$.
  - The best case needs $A-\theta_c<\theta_c$, i.e. $A<2\theta_c$.
  - For $n=1.5$: $A_{\max}=2\times41.8^\circ=83.6^\circ$.
- **C4.** $x=92.9$ m, $T_{\min}=37.4$ s; $\sin\theta_1/\sin\theta_2=v_1/v_2=4$.
  - $T(x)=\sqrt{40^2+x^2}/6+\sqrt{30^2+(100-x)^2}/1.5$.
  - $dT/dx=0$ gives $\sin\theta_1/\sin\theta_2=v_1/v_2=4$.
  - Numerically $x=92.9$ m: she runs diagonally and enters near the point opposite the swimmer, since swimming is slow.
  - $T_{\min}=37.4$ s; $\sin\theta_1=0.9185$, $\sin\theta_2=0.2296$.
- **C5.** $\Delta t=68$ ns; maximum pulse rate $\approx7.4\times10^6$ pulses/s.
  - Axial ray: $t_1=Ln_1/c$.
  - Steepest guided ray makes angle $90^\circ-\theta_c$ with the axis; path length $L/\sin\theta_c=Ln_1/n_2$, so $t_2=Ln_1^2/(cn_2)$.
  - $\Delta t=\dfrac{Ln_1}c\left(\dfrac{n_1}{n_2}-1\right)=\dfrac{1000(1.48)}{3\times10^8}(0.0137)=6.8\times10^{-8}$ s.
  - Max pulse rate $\approx1/(2\Delta t)=7.4\times10^6$ pulses/s.
- **C6.** (a) $n=2$; (b) the image lies $R/2$ beyond the rear vertex.
  - First surface (object at infinity): $v_1=\dfrac{nR}{n-1}$.
  - (a) Back vertex at $2R$: $n/(n-1)=2$, so $n=2$.
  - (b) For $n=1.5$: $v_1=3R$, so the second-surface object is virtual, $u=+R$ beyond the back vertex.
  - With $n_1=1.5$, $n_2=1$, $R_2=-R$: $\dfrac1v-\dfrac{1.5}{R}=\dfrac{1-1.5}{-R}=\dfrac{0.5}R$.
  - So $v=R/2$.
- **C7.** (c) Red: rainbow angle $42.4^\circ$; violet: $40.6^\circ$.
  - (a) Two refractions each deviate by $(i-r)$; the internal reflection deviates by $180^\circ-2r$.
  - Total: $2(i-r)+180^\circ-2r=180^\circ+2i-4r$.
  - (b) $\dfrac{dD}{di}=2-4\dfrac{dr}{di}=0$ with $\cos i=n\cos r\,\dfrac{dr}{di}$ gives $n\cos r=2\cos i$.
  - Then $n^2-\sin^2i=4\cos^2i$, i.e. $\cos^2i=(n^2-1)/3$.
  - (c) Red: $i=59.5^\circ$, rainbow angle $42.4^\circ$; violet: $i=58.8^\circ$, rainbow angle $40.6^\circ$.
- **C8.** $\kappa=\dfrac1n\dfrac{dn}{dy}$; $dn/dy=-1.6\times10^{-7}\ \text{m}^{-1}$ for a ray following the Earth.
  - Let $\phi$ be the ray angle above the horizontal; Snell for a layered medium: $n(y)\cos\phi=$ constant.
  - Differentiating along the ray: $n'\sin\phi\cos\phi=n\sin\phi\,\dfrac{d\phi}{ds}$, so $\dfrac{d\phi}{ds}=\dfrac{n'}n\cos\phi$.
  - At $\phi=0$: $\kappa=\dfrac1n\dfrac{dn}{dy}$ (bending toward larger $n$).
  - To follow the Earth: $\lvert dn/dy\rvert=n/R_E\approx1/(6.371\times10^6\ \text{m})=1.6\times10^{-7}\ \text{m}^{-1}$.
  - The ray bends toward higher $n$, so it curves downward if $n$ increases downward: $dn/dy=-1.6\times10^{-7}\ \text{m}^{-1}$.
