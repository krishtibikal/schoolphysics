# Chapter 33 — Lenses and Optical Instruments
*Grade 12*

## Learning Goals
By the end of this chapter you will be able to:
- Derive the thin-lens formula $\dfrac1v-\dfrac1u=\dfrac1f$ from refraction at two spherical surfaces and use the Cartesian sign convention for lenses.
- Use the lens maker's equation, including the case of a lens immersed in a liquid.
- Find the image formed by lenses in contact and by two separated lenses; add lens powers in dioptres.
- Draw ray diagrams for converging and diverging lenses and calculate linear magnification.
- Describe spherical and chromatic aberration and how they are reduced (stops, aspheric surfaces, achromatic doublets).
- Explain how the human eye forms images, and correct myopia, hypermetropia, presbyopia and astigmatism with spectacle lenses.
- Calculate the magnifying power of a simple microscope, a compound microscope and refracting, reflecting and Galilean telescopes.
- Analyse the camera: focusing, f-number, exposure and depth of field.

## Key Terms
**thin lens**, **optical centre**, **principal focus**, **focal length**, **power (dioptre)**, **lens maker's equation**, **converging lens**, **diverging lens**, **linear magnification**, **angular magnification**, **spherical aberration**, **chromatic aberration**, **achromatic doublet**, **near point**, **far point**, **accommodation**, **myopia**, **hypermetropia**, **presbyopia**, **astigmatism**, **simple microscope**, **compound microscope**, **objective**, **eyepiece**, **refracting telescope**, **reflecting telescope**, **f-number**, **depth of field**

---

## 1. Thin Lenses and the Lens Formula

A **lens** is a piece of transparent material bounded by two curved surfaces, usually spherical. It is **thin** when its thickness is negligible compared with the radii of curvature and the object and image distances, so all distances can be measured from a single point, the **optical centre** $O$. A ray through $O$ passes straight through, undeviated, because the two surfaces there are parallel.

A lens thicker at the centre than at the edges (biconvex, plano-convex, concave meniscus) is **converging** in air. A lens thinner at the centre (biconcave, plano-concave, convex meniscus) is **diverging**. The converging effect arises because the glass bends rays towards the thicker part, in the same way as a prism ([Chapter 32](032-geometric-optics.md)).

![Image formation by a converging lens with the two principal rays](assets/ch033-thin-lens.svg)

### 1.1 Focal points
Rays parallel to the principal axis converge to (or appear to diverge from) the **second principal focus** $F'$. The distance $OF'$ is the **focal length** $f$. A thin lens has two principal foci, one on each side, at equal distances in a lens surrounded by the same medium on both sides. For a converging lens $f$ is positive and for a diverging lens $f$ is negative in the Cartesian convention (light travels in the $+x$ direction, distances are measured from $O$, so a real object has $u<0$).

### 1.2 Derivation of the lens formula
Consider a lens of refractive index $n$ in air, with surface radii $R_1$ (first surface) and $R_2$ (second surface). A point object $O_b$ is at distance $u$ from the lens. We use the single-surface formula derived in [Chapter 32 §7](032-geometric-optics.md):
$$\dfrac{n_2}{v}-\dfrac{n_1}{u}=\dfrac{n_2-n_1}{R}$$

**Surface 1** (air to glass: $n_1=1$, $n_2=n$) forms an intermediate image at $v_1$:
$$\dfrac{n}{v_1}-\dfrac1u=\dfrac{n-1}{R_1}$$

**Surface 2** (glass to air: $n_1=n$, $n_2=1$) treats the intermediate image as its object at distance $v_1$ (the lens is thin, so the distance between the surfaces is neglected):
$$\dfrac1v-\dfrac n{v_1}=\dfrac{1-n}{R_2}$$

Adding the two equations cancels the term $n/v_1$:
$$\dfrac1v-\dfrac1u=(n-1)\left(\dfrac1{R_1}-\dfrac1{R_2}\right)$$

When $u\to-\infty$ the image forms at $v=f$, so
$$\boxed{\dfrac1f=(n-1)\left(\dfrac1{R_1}-\dfrac1{R_2}\right)}\qquad\text{(lens maker's equation)}$$
$$\boxed{\dfrac1v-\dfrac1u=\dfrac1f}\qquad\text{(thin-lens formula)}$$

The radii follow the Cartesian convention: $R>0$ if the centre of curvature lies on the outgoing side (to the right). A biconvex lens has $R_1>0$ and $R_2<0$, so $f>0$ as expected. For a plano-convex lens with the curved face towards the light, $R_2=\infty$ and $f=R_1/(n-1)$.

### 1.3 Linear magnification
$$m=\dfrac{h_i}{h_o}=\dfrac vu$$
$m<0$ means an inverted image and $m>0$ an erect one. (For a lens $m=v/u$; for a mirror $m=-v/u$. The sign is different because the light goes through the lens rather than reflecting back.)

### 1.4 Ray diagrams
Three rays from the top of the object are easy to draw:
1. A ray parallel to the axis emerges through $F'$ (converging lens) or appears to come from $F'$ (diverging lens).
2. A ray through the optical centre goes straight on.
3. A ray passing through the first focus $F$ emerges parallel to the axis.

Where the rays meet (or appear to meet when traced backwards) is the image.

| Object position (converging lens) | Image | Nature | Size |
|---|---|---|---|
| At infinity | at $F'$ | real, inverted | point |
| Beyond $2f$ | between $F'$ and $2F'$ | real, inverted | diminished |
| At $2f$ | at $2F'$ | real, inverted | same size |
| Between $f$ and $2f$ | beyond $2F'$ | real, inverted | magnified |
| At $f$ | at infinity | | |
| Inside $f$ | same side as the object | virtual, erect | magnified |

A diverging lens always forms a virtual, erect, diminished image between the lens and the focus.

### 1.5 Power
The **power** of a lens is
$$P=\dfrac1f$$
with $f$ in metres. The unit is the **dioptre** (D), $1\ \text{D}=1\ \text{m}^{-1}$. A $+4$ D lens has $f=25$ cm; a $-2$ D lens has $f=-50$ cm. Opticians prescribe in dioptres because powers add, as the next section shows.

---

## 2. Lens in a Medium

If a lens of index $n_l$ is immersed in a medium of index $n_m$, repeating the derivation with $n_1=n_m$ and $n_2=n_l$ for the first surface and the reverse for the second gives
$$\dfrac1f=\left(\dfrac{n_l}{n_m}-1\right)\left(\dfrac1{R_1}-\dfrac1{R_2}\right)$$
Only the relative index $n_l/n_m$ matters. In a liquid of the same index the lens disappears ($f\to\infty$). If $n_m>n_l$ a biconvex lens becomes diverging. Divers see poorly in water because the cornea, whose power depends on the air-to-eye index step, loses almost all its power under water; a mask restores the air layer.

---

## 3. Combinations of Thin Lenses

### 3.1 Lenses in contact
A first lens makes an intermediate image at $v_1$ with $\dfrac1{v_1}-\dfrac1u=\dfrac1{f_1}$. This image is the object for the second lens (in contact, so same origin): $\dfrac1v-\dfrac1{v_1}=\dfrac1{f_2}$. Adding:
$$\dfrac1v-\dfrac1u=\dfrac1{f_1}+\dfrac1{f_2}$$
The combination behaves as a single lens with
$$\dfrac1f=\dfrac1{f_1}+\dfrac1{f_2}+\cdots,\qquad P=P_1+P_2+\cdots$$
The overall magnification is the product $m=m_1m_2$.

### 3.2 Separated lenses
For two thin lenses a distance $d$ apart we follow the image step by step: find $v_1$ for lens 1, then take $u_2=v_1-d$ and find $v_2$; the total magnification is $m_1m_2$.

For a single equivalent lens trace a ray parallel to the axis at height $h_1$. After lens 1 it is heading towards $F_1'$, with slope $-h_1/f_1$. It reaches lens 2 at height $h_2=h_1-d\,h_1/f_1=h_1(1-d/f_1)$. Lens 2 adds a slope change of $-h_2/f_2$, so the final slope is $-\dfrac{h_1}{f_1}-\dfrac{h_1(1-d/f_1)}{f_2}$. The equivalent power is minus the final slope divided by $h_1$:
$$\dfrac1f=\dfrac1{f_1}+\dfrac1{f_2}-\dfrac d{f_1f_2}$$
When $d=0$ this reduces to the contact formula. If $d=f_1+f_2$ then $1/f=0$: the system is **afocal** (a telescope).

---

## 4. Lens Aberrations (Introduction)

The formulas above assume paraxial rays and monochromatic light. Real lenses depart from this.

### 4.1 Spherical aberration
Rays far from the axis are bent too much and cross the axis closer to the lens than paraxial rays. A point image becomes a blur. Remedies: a stop (aperture) to admit only central rays (at the cost of brightness); using a plano-convex lens with the curved face towards a distant object; aspheric surfaces; combining a converging and a diverging lens.

### 4.2 Chromatic aberration
The refractive index depends on wavelength (dispersion), so blue light has a shorter focal length than red. The image of a white object has coloured fringes. For a thin lens, using $1/f=(n-1)K$ with $K=1/R_1-1/R_2$, the focal length for blue and red differ by
$$\dfrac{f_r-f_b}{f_y}\approx\omega,\qquad\omega=\dfrac{n_b-n_r}{n_y-1}$$
where $\omega$ is the **dispersive power** of the glass.

**Achromatic doublet.** Two thin lenses in contact, made of crown glass ($\omega_1$, converging) and flint glass ($\omega_2$, diverging), have a total power $P=P_1+P_2$. The change of $P$ with colour is $\omega_1P_1+\omega_2P_2$, so colour fringes vanish to first order when
$$\omega_1P_1+\omega_2P_2=0\quad\Longleftrightarrow\quad\dfrac{\omega_1}{f_1}+\dfrac{\omega_2}{f_2}=0$$
Because $\omega_1$ and $\omega_2$ are positive, $f_1$ and $f_2$ must have opposite signs: one lens converging, one diverging. For the combination to be converging, the converging (crown) lens must be the stronger one: $\lvert P_1\rvert>\lvert P_2\rvert$ since $\omega_1<\omega_2$.

### 4.3 Other aberrations
**Coma** gives comet-shaped blurs for off-axis points; **astigmatism** (of the lens) focuses rays in two perpendicular planes at different distances; **field curvature** makes the sharp image lie on a curved surface; **distortion** makes straight lines curve (barrel or pincushion). Camera lenses combine many elements to reduce all of these.

---

## 5. The Human Eye

The eye is a nearly spherical shell about 2.4 cm across. Light enters through the **cornea** (which does about two thirds of the refraction, power about $+43$ D), passes through the aqueous humour, the **pupil** (variable aperture, diameter about 2–8 mm set by the iris), and the crystalline lens (about $+15$ to $+19$ D), whose shape is changed by the ciliary muscles. A real inverted image falls on the **retina**, about 2.0 cm behind the effective lens, containing rods and cones; the brain interprets it as upright.

**Accommodation** is the change of the lens power to focus objects at different distances. The **far point** of a normal eye is at infinity (relaxed lens, total power about $+50$ D). The **near point**, the closest distance of clear vision, is about 25 cm for a young adult (taken as $D=25$ cm in magnification calculations); focusing there requires about $50+4=54$ D.

![Myopia and its correction by a diverging lens](assets/ch033-eye.svg)

### 5.1 Defects and their correction
**Myopia (short-sightedness).** The eyeball is too long or the lens too strong. Distant objects focus in front of the retina; the far point is finite. A **diverging** lens forms a virtual image of a distant object at the far point. If the lens is close to the eye and the far point is at distance $x_f$ then $u=-\infty$, $v=-x_f$ and
$$f=-x_f\qquad P=-\dfrac1{x_f}$$

**Hypermetropia (long-sightedness).** The eyeball is too short or the lens too weak; the near point is farther than 25 cm. A **converging** lens must produce, for an object at 25 cm, a virtual image at the near point $x_n$:
$$\dfrac1f=\dfrac1{v}-\dfrac1u=-\dfrac1{x_n}+\dfrac1{0.25\ \text{m}}$$

**Presbyopia** is the gradual loss of accommodation with age; the near point recedes. It is corrected by converging reading glasses, or bifocals with a different power for near and far.

**Astigmatism.** The cornea is not spherical, so it has a different curvature in different planes (like the side of a rugby ball). A line in one direction is sharp while a perpendicular line is blurred. A **cylindrical lens** (curved in one plane only) corrects it.

Spectacles are usually 1–2 cm in front of the eye; in precise problems the distances are measured from the lens, not the eye.

---

## 6. The Simple Microscope (Magnifying Glass)

The apparent size of an object depends on the angle it subtends at the eye. Without any aid, the largest comfortable angle is for an object at the near point: $\theta_0=h/D$, where $D=25$ cm. A **simple microscope** is a converging lens of short focal length $f$ held close to the eye, with the object inside the focal length. The **angular magnification** (magnifying power) is
$$M=\dfrac{\theta}{\theta_0}$$
where $\theta$ is the angle subtended by the image.

**Image at the near point.** Here $v=-D$ and $u$ from $\dfrac1v-\dfrac1u=\dfrac1f$ gives $\dfrac1{-u}=\dfrac1D+\dfrac1f$ (with $u$ negative). The image has height $h'=h\,D/(-u)$ and subtends $\theta=h'/D=h/(-u)$, so
$$M=\dfrac{h/(-u)}{h/D}=\dfrac D{-u}=D\left(\dfrac1D+\dfrac1f\right)=1+\dfrac Df$$

**Image at infinity** (relaxed eye). The object sits at $F$, $\theta=h/f$ and
$$M=\dfrac Df$$

The magnification is only about 3–10; much beyond that the single lens has too much aberration, and a compound microscope is used.

---

## 7. The Compound Microscope

A compound microscope uses two converging lenses. The **objective** (short $f_o$, about 0.5–2 cm) is close to the object, just beyond its focus, and forms a real, inverted, enlarged intermediate image $I_1$. The **eyepiece** (longer $f_e$, about 2–5 cm) acts as a simple microscope on $I_1$, which lies inside the focal length of the eyepiece, and forms the virtual final image.

![Compound microscope ray diagram](assets/ch033-microscope.svg)

The total magnification is the product
$$M=m_o\times M_e$$
where $m_o=v_o/u_o$ is the linear magnification of the objective (negative) and $M_e$ the angular magnification of the eyepiece:

- **Final image at the near point:** $M=\dfrac{v_o}{u_o}\left(1+\dfrac D{f_e}\right)$.
- **Final image at infinity:** $M=\dfrac{v_o}{u_o}\cdot\dfrac D{f_e}$.

When the object is placed almost at $F_o$, $u_o\approx-f_o$ and $v_o\approx L+f_o$ where $L$ is the distance between the second focus of the objective and the first focus of the eyepiece (the **tube length**). Then
$$M\approx-\dfrac{L}{f_o}\cdot\dfrac D{f_e}$$
The negative sign means the final image is inverted. A good microscope therefore uses short $f_o$, short $f_e$ and a long tube. The microscope's limit of resolution, set by diffraction, is discussed in [Chapter 34](034-wave-optics.md).

---

## 8. Telescopes

A telescope helps view distant objects. The object is at an effectively infinite distance, so the **angular magnification** $M=\beta/\alpha$ is used, where $\alpha$ is the angle subtended by the object at the unaided eye and $\beta$ the angle subtended by the final image at the eye.

### 8.1 Astronomical refracting telescope
A converging objective of large focal length $f_o$ and large diameter forms a real, inverted image of the distant object in its focal plane. A converging eyepiece of focal length $f_e$ views this image as a magnifier.

![Astronomical telescope in normal adjustment](assets/ch033-telescope.svg)

**Normal adjustment** (final image at infinity): the intermediate image lies at $F_o'=F_e$, so the lenses are separated by $L=f_o+f_e$. The object subtends $\alpha\approx h'/f_o$ and the final image $\beta\approx h'/f_e$:
$$M=\dfrac\beta\alpha=-\dfrac{f_o}{f_e}$$
The minus sign means the final image is inverted, which does not matter for stars.

**Final image at the near point:** $M=-\dfrac{f_o}{f_e}\left(1+\dfrac{f_e}D\right)$, and the lens separation becomes $f_o+u_e$ where $u_e$ is the eyepiece object distance.

The large aperture of the objective gathers more light (proportional to $D^2$) and, as shown in Chapter 34, gives better resolution.

### 8.2 Galilean telescope
A converging objective together with a **diverging** eyepiece, separated by $f_o-|f_e|$, gives an erect final image with $M=\dfrac{f_o}{|f_e|}$. It is short and used in opera glasses.

### 8.3 Reflecting telescopes
A large lens sags under its own weight, can be supported only at the edges, must be perfect throughout its volume and suffers chromatic aberration. A **mirror** is supported from behind, only the surface has to be perfect, and it has no chromatic aberration. All large research telescopes are reflectors.

- **Newtonian:** a paraboloidal concave primary mirror and a small plane mirror at $45^\circ$ near the focus that sends the light to an eyepiece at the side of the tube.
- **Cassegrain:** a concave primary and a small convex secondary mirror that reflects the light back through a hole in the primary. The secondary multiplies the focal length, so the tube is short but the effective focal length is long. For the primary focal length $f_p$ and a secondary mirror magnification $m_s$, the effective focal length is $f_p\,m_s$.

The angular magnification is $f_{\text{objective}}/f_e$ in all types.

---

## 9. The Camera

A camera lens forms a real, inverted image on a sensor or film. The lens-to-sensor distance $v$ is set by focusing: for a distant object $v\approx f$, and for nearer objects the lens is moved forward, $v=\dfrac{uf}{u+f}$ in magnitude. The image of an object of height $h$ at distance $|u|$ has height $h\dfrac{v}{|u|}$.

### 9.1 f-number and exposure
The **f-number** is
$$N=\dfrac fD$$
where $D$ is the diameter of the aperture. A setting "f/4" means $D=f/4$. The light collected is proportional to the aperture area $\propto D^2$, and so the image brightness (illuminance on the sensor) is proportional to $1/N^2$. For the same exposure
The exposure (total light per unit area) is proportional to $t/N^2$, so for the same exposure $t_2/N_2^2=t_1/N_1^2$ and $t\propto N^2$. The usual stops $f/1.4,\ 2,\ 2.8,\ 4,\ 5.6,\ 8,\ 11,\ 16$ differ by factors of $\sqrt2$ so that each step halves the light.

### 9.2 Depth of field
Because the sensor tolerates a small blur circle of diameter $c$, a range of object distances is acceptably sharp. Smaller apertures (larger $N$) give a larger depth of field. The **hyperfocal distance** is approximately
$$H\approx\dfrac{f^2}{Nc}+f$$
When focused at $H$, everything from $H/2$ to infinity is acceptably sharp.

---

## 10. Magnification Summary

| Quantity | Symbol | Meaning | Typical formula |
|---|---|---|---|
| Linear magnification | $m$ | image height / object height | $m=v/u$ |
| Angular magnification | $M$ | angle with the instrument / angle of the unaided eye | magnifier $1+D/f$ |
| Magnifier at infinity | $M$ | | $D/f$ |
| Compound microscope | $M$ | | $m_o(1+D/f_e)$ |
| Telescope (normal adj.) | $M$ | | $-f_o/f_e$ |

A telescope does not magnify objects; it increases the *angle* they subtend. A microscope increases the angle subtended by something small that can be brought close.

---

## Worked Examples

### Example 1 — Real image from a converging lens

**Given:**
- $f = +15$ cm
- object 40 cm in front of the lens ($u = -40$ cm)

**Find:** image distance and magnification.

**Solution:**

**Step 1 — Lens formula.**

$$\frac1v = \frac1f + \frac1u = \frac1{15\ \text{cm}} - \frac1{40\ \text{cm}} = \frac{8-3}{120\ \text{cm}} = \frac1{24\ \text{cm}}$$

$$v = +24\ \text{cm}\quad(\text{real, on the far side})$$

**Step 2 — Magnification.**

$$m = \frac vu = \frac{24}{-40} = -0.6$$

**Check:** the object is beyond $2f = 30$ cm, so the image should lie between $f$ and $2f$ and be diminished ✓

**Answer:** $v = +24$ cm (real), $m = -0.6$: inverted, 60% of the object height.

### Example 2 — Lens as a magnifier

**Given:**
- $f = +15$ cm
- object 10 cm from the lens ($u = -10$ cm)

**Find:** image and magnification.

**Solution:**

**Step 1 — Lens formula.**

$$\frac1v = \frac1{15} - \frac1{10} = \frac{2-3}{30} = -\frac1{30}\ \text{cm}^{-1}$$

$$v = -30\ \text{cm}\quad(\text{virtual, same side as the object})$$

**Step 2 — Magnification.**

$$m = \frac{-30}{-10} = +3$$

**Answer:** $v = -30$ cm (virtual), $m = +3$: erect and three times as large.

### Example 3 — Diverging lens

**Given:**
- $f = -20$ cm
- object 30 cm away ($u = -30$ cm)

**Find:** image position and magnification.

**Solution:**

**Step 1 — Lens formula.**

$$\frac1v = \frac1f + \frac1u = -\frac1{20} - \frac1{30} = -\frac5{60}$$

$$v = -12\ \text{cm}$$

**Step 2 — Magnification.**

$$m = \frac{-12}{-30} = +0.4$$

**Check:** the image is virtual, erect, diminished and lies between the lens and the focus ✓

**Answer:** $v = -12$ cm, $m = +0.4$.

### Example 4 — Lens maker's equation

**Given:**
- biconvex lens, $n = 1.5$
- $R_1 = +20$ cm, $R_2 = -30$ cm

**Find:** $f$ and the power.

**Solution:**

**Step 1 — Lens maker's equation.**

$$\frac1f = (1.5-1)\left(\frac1{20} + \frac1{30}\right)\text{cm}^{-1} = 0.5 \times \frac5{60}\ \text{cm}^{-1} = \frac1{24}\ \text{cm}^{-1}$$

$$f = 24\ \text{cm} = 0.24\ \text{m}$$

**Step 2 — Power.**

$$P = \frac1{0.24\ \text{m}} = 4.2\ \text{D}$$

**Answer:** $f = 24$ cm, $P = 4.2$ D.

### Example 5 — The same lens under water

**Given:**
- the lens of Example 4 ($n = 1.5$, $\tfrac1{R_1}-\tfrac1{R_2} = \tfrac1{12\ \text{cm}}$)
- surrounding medium $n_m = 1.33$

**Find:** the focal length $f_w$.

**Solution:**

**Step 1 — Lens maker's equation in a medium.**

$$\frac1{f_w} = \left(\frac{1.5}{1.33} - 1\right)\frac1{12\ \text{cm}} = \frac{0.1278}{12\ \text{cm}}$$

**Step 2 — Solve.**

$$f_w = \frac{12}{0.1278} = 94\ \text{cm}$$

**Check:** the focal length increases about 3.9 times, from 24 cm to 94 cm ✓

**Answer:** $f_w = 94$ cm.

### Example 6 — Lenses in contact

**Given:** a $+4.0$ D lens in contact with a $-1.5$ D lens.

**Find:** the combined power and focal length.

**Solution:**

**Step 1 — Add the powers.**

$$P = 4.0 - 1.5 = +2.5\ \text{D}$$

**Step 2 — Focal length.**

$$f = \frac1{2.5\ \text{D}} = 0.40\ \text{m}$$

**Answer:** $P = +2.5$ D, $f = 0.40$ m; the combination is converging.

### Example 7 — Two separated lenses

**Given:**
- $f_1 = +20$ cm, $f_2 = -50$ cm
- separation $d = 10$ cm

**Find:** the equivalent focal length.

**Solution:**

**Step 1 — Combination formula.**

$$\frac1f = \frac1{20} + \frac1{-50} - \frac{10}{(20)(-50)}$$

**Step 2 — Evaluate.**

$$\frac1f = 0.050 - 0.020 + 0.010 = 0.040\ \text{cm}^{-1}$$

$$f = 25\ \text{cm}$$

**Answer:** $f = 25$ cm.

### Example 8 — Step-by-step image through two lenses

**Given:**
- lens 1 ($f_1 = +10$ cm) at $x = 0$
- lens 2 ($f_2 = +15$ cm) at $x = 30$ cm
- object at $x = -20$ cm, height 2.0 cm

**Find:** the final image position, magnification and height.

**Solution:**

**Step 1 — Image from lens 1.**

$$\frac1{v_1} = \frac1{10} - \frac1{20} = \frac1{20}$$

$$v_1 = +20\ \text{cm}\ (x = 20\ \text{cm}), \qquad m_1 = \frac{20}{-20} = -1$$

**Step 2 — Object for lens 2.** The first image is at $x = 20$, which is 10 cm to the left of lens 2, so $u_2 = -10$ cm.

$$\frac1{v_2} = \frac1{15} - \frac1{10} = -\frac1{30}$$

$$v_2 = -30\ \text{cm}\ (\text{virtual, at } x = 0), \qquad m_2 = \frac{-30}{-10} = +3$$

**Step 3 — Total magnification.**

$$m = m_1m_2 = -3$$

**Step 4 — Image height.**

$$h' = 2.0 \times 3 = 6.0\ \text{cm}$$

**Answer:** final image virtual at $x = 0$, inverted, $m = -3$, $6.0$ cm tall.

### Example 9 — Correcting myopia

**Given:** a student cannot see clearly beyond 80 cm.

**Find:** the power of the corrective lens.

**Solution:**

**Step 1 — Required image.** Glasses worn very close to the eye must give a virtual image of a distant object at 80 cm.

$$f = -80\ \text{cm} = -0.80\ \text{m}$$

**Step 2 — Power.**

$$P = \frac1{-0.80\ \text{m}} = -1.25\ \text{D}$$

**Answer:** $P = -1.25$ D (diverging).

### Example 10 — Correcting hypermetropia

**Given:** near point 100 cm; the person wants to read at 25 cm.

**Find:** the power of the corrective lens.

**Solution:**

**Step 1 — Object and image distances.** The lens must make a virtual image at 100 cm from an object at 25 cm.

$$u = -25\ \text{cm}, \qquad v = -100\ \text{cm}$$

**Step 2 — Focal length.**

$$\frac1f = \frac1v - \frac1u = -\frac1{100} + \frac1{25} = \frac3{100}\ \text{cm}^{-1}$$

$$f = 33.3\ \text{cm}$$

**Step 3 — Power.**

$$P = +3.0\ \text{D}$$

**Answer:** $f = 33.3$ cm, $P = +3.0$ D (converging).

### Example 11 — Magnifying glass

**Given:**
- $f = 5.0$ cm
- near point $D = 25$ cm

**Find:** the magnification for the image at the near point and at infinity.

**Solution:**

**Step 1 — Image at the near point.**

$$M = 1 + \frac{25}{5.0} = 6.0$$

**Step 2 — Relaxed eye (image at infinity).**

$$M = \frac{25}{5.0} = 5.0$$

**Answer:** $M = 6.0$ (near point); $M = 5.0$ (relaxed eye).

### Example 12 — Compound microscope

**Given:**
- $f_o = 1.0$ cm, $f_e = 4.0$ cm
- object 1.1 cm from the objective
- final image at the near point ($D = 25$ cm)

**Find:** total magnification $M$ and the lens separation.

**Solution:**

**Step 1 — Objective image.** Here $u_o = -1.1$ cm.

$$\frac1{v_o} = \frac1{1.0} - \frac1{1.1} = \frac1{11}$$

$$v_o = 11\ \text{cm}, \qquad m_o = \frac{11}{-1.1} = -10$$

**Step 2 — Eyepiece magnification.**

$$M_e = 1 + \frac{25}{4.0} = 7.25$$

**Step 3 — Total magnification.**

$$M = -10 \times 7.25 = -72.5\quad(\text{inverted})$$

**Step 4 — Eyepiece object distance.** The final image is at $-25$ cm.

$$\frac1{-25} - \frac1{u_e} = \frac1{4.0}$$

$$\frac1{u_e} = -\frac1{25} - \frac14 = -0.29\ \text{cm}^{-1}$$

$$u_e = -3.45\ \text{cm}$$

**Step 5 — Separation.**

$$L = v_o + 3.45 = 14.4\ \text{cm}$$

**Answer:** $M = -72.5$, separation $= 14.4$ cm.

### Example 13 — Astronomical telescope

**Given:**
- $f_o = 100$ cm, $f_e = 2.5$ cm
- normal adjustment; the Moon subtends $0.52^\circ$

**Find:** magnification, tube length, apparent size of the Moon's image.

**Solution:**

**Step 1 — Magnification.**

$$M = -\frac{f_o}{f_e} = -\frac{100}{2.5} = -40$$

**Step 2 — Tube length.**

$$L = f_o + f_e = 100 + 2.5 = 102.5\ \text{cm}$$

**Step 3 — Angle subtended by the final image.**

$$\theta' = 40 \times 0.52^\circ = 20.8^\circ$$

**Answer:** $M = -40$, $L = 102.5$ cm, image subtends $20.8^\circ$.

### Example 14 — Camera exposure

**Given:**
- correct exposure $1/125$ s at f/2.8
- new aperture f/8

**Find:** the new exposure time.

**Solution:**

**Step 1 — Change in aperture area.** The area falls by the factor

$$\left(\frac{8}{2.8}\right)^2 = 8.16$$

**Step 2 — Compensate with time.** The time must increase by that factor.

$$t = \frac{8.16}{125}\ \text{s} = 0.065\ \text{s}$$

**Answer:** $t = 0.065$ s, about $1/15$ s.

### Example 15 — Focusing a camera

**Given:**
- $f = 50$ mm
- person 1.7 m tall standing 3.0 m from the lens

**Find:** image distance, lens shift and image height.

**Solution:**

**Step 1 — Image distance.**

$$v = \frac{(3000)(50)}{3000-50} = 50.85\ \text{mm}$$

**Step 2 — Lens shift.** The lens moves out of its infinity position by

$$v - f = 0.85\ \text{mm}$$

**Step 3 — Image height.**

$$h' = 1700\ \text{mm} \times \frac{50.85}{3000} = 28.8\ \text{mm}$$

**Answer:** $v = 50.85$ mm (lens moves 0.85 mm out), image height $= 28.8$ mm.

---

## Common Mistakes
- Using $m=-v/u$ (the mirror rule) for a lens. For a lens $m=v/u$ with the Cartesian convention.
- Forgetting that a real object has negative $u$ in the Cartesian convention; the formula $\dfrac1v-\dfrac1u=\dfrac1f$ gives wrong answers if $u$ is entered positive.
- Using $f$ in centimetres to compute power. Convert to metres: $P=1/f$ with $f$ in m gives dioptres.
- Adding focal lengths instead of powers for lenses in contact.
- Using $M=1+D/f$ when the image is at infinity (it should be $D/f$), or forgetting that these are angular, not linear, magnifications.
- Applying the lens maker's equation with the wrong sign for $R_2$ (a biconvex lens has $R_2<0$).
- Saying that a telescope magnifies by $f_e/f_o$; the magnification is $f_o/f_e$ (big objective, small eyepiece).
- Thinking the lens-to-image distance in a camera is always $f$; that holds only for distant objects.
- Forgetting that doubling the f-number reduces exposure by a factor of four, not two.
- Measuring spectacle distances from the eye when the lens is a few centimetres away, which gives an error of several percent in the prescription.

---

## Practice Sets

### Level A — Basic

1. An object is 30 cm from a converging lens of $f=10$ cm. Find the image distance and magnification.
2. A converging lens of focal length 12 cm is used with an object 8 cm away. Find the image position and magnification. Is the image real or virtual?
3. Find the powers of lenses with $f=+25$ cm and $f=-40$ cm.
4. A lens has a power of $+5$ D. What is its focal length in centimetres?
5. An equiconvex lens made of glass with $n=1.6$ has both radii of curvature equal to 15 cm. Find the focal length.
6. A plano-convex lens ($n=1.5$) has a curved face of radius 20 cm. Find its focal length.
7. Lenses of $+3$ D and $+2$ D are placed in contact. What are the power and focal length of the combination?
8. A myopic person has a far point at 50 cm. What power of spectacle lens is needed?
9. A magnifier has $f=2.5$ cm. Find its magnifying power when the image is (a) at the near point (25 cm) and (b) at infinity.
10. An astronomical telescope has $f_o=80$ cm and $f_e=2.0$ cm. Find its magnifying power and the length of the tube in normal adjustment.
11. A camera lens has focal length 100 mm and an aperture diameter of 25 mm. What is its f-number?
12. A photograph is correctly exposed at f/4 and 1/60 s. What exposure time is needed at f/8?

### Level B — Standard

1. A 4.0 cm tall object is 60 cm from a converging lens of $f=20$ cm. Find the image position, magnification and height.
2. A converging lens forms a real image three times the size of the object at a distance of 40 cm from the lens. Find the focal length.
3. A diverging lens with $f=-30$ cm is used with an object 60 cm away. Find the image position and magnification.
4. A lens has $n=1.52$, $R_1=+25$ cm and $R_2=-40$ cm. Find $f$ and $P$.
5. A glass lens ($n=1.5$) has $f=10$ cm in air. It is placed in a liquid of index 1.6. Find its new focal length and state whether it converges or diverges.
6. A converging lens of $f=10$ cm and another of $f=15$ cm are 30 cm apart. An object is 20 cm in front of the first. Find the position of the final image and the total magnification.
7. A far-sighted person has a near point of 75 cm. Find the power of reading glasses that enable reading at 25 cm.
8. A myopic person has a far point at 1.0 m from the eye. Glasses sit 2.0 cm from the eye. Find the power needed.
9. A compound microscope has $f_o=0.80$ cm and $f_e=2.5$ cm and the distance between the lenses is 16 cm. Find the magnifying power when the final image is at infinity.
10. A telescope has $f_o=60$ cm and $f_e=5.0$ cm. The final image is formed at the near point (25 cm). Find the magnifying power and the length of the telescope.
11. A camera of $f=50$ mm is focused on a subject 2.0 m away. How far does the lens move from its infinity position?
12. By how many stops (and what ratio of exposure time) does the setting change if the aperture is reduced from f/2 to f/5.6?

### Level C — Challenge

1. Derive the lens formula for a thin lens using two-surface refraction, and show that for lenses in contact $P=P_1+P_2$.
2. (Displacement method.) A real object and screen are 100 cm apart. A converging lens forms sharp images at two lens positions 40 cm apart. Show that $f=\dfrac{D^2-d^2}{4D}$ and calculate $f$.
3. An achromatic doublet of focal length 50 cm is made from a crown lens ($\omega_1=0.02$) and a flint lens ($\omega_2=0.04$). Find the focal length of each component.
4. A Cassegrain telescope has a concave primary of focal length 2.0 m. The convex secondary is 1.6 m from the primary and the final image is formed 20 cm behind the primary. Find the focal length of the secondary mirror and the effective focal length of the telescope.
5. A camera ($f=50$ mm, $N=8$, blur circle $c=0.03$ mm) is focused at the hyperfocal distance. Find $H$ and the nearest sharp distance.
6. An equiconvex glass lens ($n=1.5$, $R=20$ cm) has one face silvered. Find the focal length of the equivalent mirror.
7. The eye has an effective lens-to-retina distance of 2.0 cm. Find the range of power of the eye lens needed to focus from infinity to 25 cm.
8. A Galilean telescope has $f_o=60$ cm and $f_e=-5.0$ cm. Find the separation in normal adjustment and the magnification, and say whether the image is erect.

---

## Chapter Summary
- A thin lens obeys $\dfrac1v-\dfrac1u=\dfrac1f$ with $m=v/u$; the lens maker's equation is $\dfrac1f=(n-1)\left(\dfrac1{R_1}-\dfrac1{R_2}\right)$, derived by applying the spherical-surface formula twice.
- In a medium, replace $n$ by $n_l/n_m$.
- Power $P=1/f$ (dioptres); powers add for lenses in contact; for separated lenses $\dfrac1f=\dfrac1{f_1}+\dfrac1{f_2}-\dfrac d{f_1f_2}$.
- Spherical aberration is reduced by stops and aspheric surfaces; chromatic aberration by achromatic doublets with $\omega_1/f_1+\omega_2/f_2=0$.
- The normal eye has a far point at infinity and near point near 25 cm. Myopia is corrected with a diverging lens ($f=-x_f$); hypermetropia with a converging lens.
- Simple microscope: $M=1+D/f$ (near point), $D/f$ (infinity). Compound microscope: $M=m_o(1+D/f_e)$, or $\approx-\dfrac L{f_o}\dfrac D{f_e}$ at infinity.
- Refracting telescope: $M=-f_o/f_e$, length $f_o+f_e$. Reflectors (Newtonian, Cassegrain) avoid chromatic aberration. Galilean telescopes give an erect image.
- Camera: $N=f/D$, exposure $\propto t/N^2$, hyperfocal distance $H\approx f^2/(Nc)+f$.

## Formula Sheet

| Quantity | Formula | Notes |
|---|---|---|
| Thin-lens formula | $\dfrac1v-\dfrac1u=\dfrac1f$ | Cartesian convention |
| Linear magnification | $m=\dfrac vu$ | negative if inverted |
| Lens maker's equation | $\dfrac1f=(n-1)\left(\dfrac1{R_1}-\dfrac1{R_2}\right)$ | in air |
| Lens in a medium | $\dfrac1f=\left(\dfrac{n_l}{n_m}-1\right)\left(\dfrac1{R_1}-\dfrac1{R_2}\right)$ | |
| Power | $P=1/f$ | dioptres ($f$ in m) |
| Lenses in contact | $P=P_1+P_2$ | |
| Separated lenses | $\dfrac1f=\dfrac1{f_1}+\dfrac1{f_2}-\dfrac d{f_1f_2}$ | |
| Dispersive power | $\omega=\dfrac{n_b-n_r}{n_y-1}$ | |
| Achromatic doublet | $\dfrac{\omega_1}{f_1}+\dfrac{\omega_2}{f_2}=0$ | |
| Myopia | $f=-x_f$ | far point $x_f$ |
| Hypermetropia | $\dfrac1f=\dfrac1{25}-\dfrac1{x_n}$ | cm |
| Magnifier | $M=1+D/f$ or $D/f$ | near point or infinity |
| Compound microscope | $M=\dfrac{v_o}{u_o}\left(1+\dfrac D{f_e}\right)$ | near-point image |
| Microscope at infinity | $M\approx-\dfrac{L}{f_o}\dfrac D{f_e}$ | $L$ tube length |
| Refracting telescope | $M=-\dfrac{f_o}{f_e}$ | length $f_o+f_e$ |
| Galilean telescope | $M=\dfrac{f_o}{\lvert f_e\rvert}$ | length $f_o-\lvert f_e\rvert$ |
| f-number | $N=f/D$ | exposure $\propto t/N^2$ |
| Hyperfocal distance | $H\approx\dfrac{f^2}{Nc}+f$ | |

---

## Answer Key

### Level A
1. $\dfrac1v=\dfrac1{10}-\dfrac1{30}=\dfrac1{15}$, so $v=+15$ cm; $m=\dfrac{15}{-30}=-0.5$.
2. $\dfrac1v=\dfrac1{12}-\dfrac1{8}=-\dfrac1{24}$, so $v=-24$ cm (virtual); $m=+3$.
3. $+4.0$ D and $-2.5$ D.
4. $f=\dfrac1{5\ \text{D}}=0.20$ m $=20$ cm.
5. $\dfrac1f=0.6\times\dfrac2{15}=0.08\ \text{cm}^{-1}$; $f=12.5$ cm.
6. $f=\dfrac R{n-1}=\dfrac{20}{0.5}=40$ cm.
7. $P=5$ D; $f=20$ cm.
8. $f=-50$ cm so $P=-2.0$ D.
9. (a) $1+\dfrac{25}{2.5}=11$; (b) $\dfrac{25}{2.5}=10$.
10. $M=-\dfrac{80}{2.0}=-40$ (magnitude 40); length $=82$ cm.
11. $N=100/25=4$ (f/4).
12. $t=\left(\dfrac84\right)^2\times\dfrac1{60}=4\times\dfrac1{60}=\dfrac1{15}$ s.

### Level B
1. $\dfrac1v=\dfrac1{20}-\dfrac1{60}=\dfrac1{30}$, so $v=30$ cm; $m=\dfrac{30}{-60}=-0.5$; image height $-2.0$ cm (2.0 cm, inverted).
2. $m=-3$, $v=+40$ cm so $u=-13.3$ cm. $\dfrac1f=\dfrac1{40}+\dfrac1{13.3}=0.100$; $f=10$ cm.
3. $\dfrac1v=-\dfrac1{30}-\dfrac1{60}=-\dfrac1{20}$, $v=-20$ cm; $m=\dfrac{-20}{-60}=+\dfrac13$.
4. $\dfrac1f=0.52\left(\dfrac1{25}+\dfrac1{40}\right)=0.52\times0.065=0.0338\ \text{cm}^{-1}$; $f=29.6$ cm, $P=3.38$ D.
5. In air, $\dfrac1{10}=0.5K$, so $K=0.2\ \text{cm}^{-1}$. In the liquid $\dfrac1{f}=\left(\dfrac{1.5}{1.6}-1\right)0.2=-0.0125$; $f=-80$ cm: diverging.
6. $v_1=+20$ cm (10 cm in front of lens 2); $u_2=-10$ cm, $v_2=-30$ cm: a virtual image 30 cm to the left of lens 2; $m=(-1)(+3)=-3$.
7. $\dfrac1f=-\dfrac1{75}+\dfrac1{25}=\dfrac2{75}$; $f=37.5$ cm; $P=+2.67$ D.
8. The image must be 98 cm from the lens: $f=-98$ cm; $P=-1.02$ D.
9. $L=16-0.80-2.5=12.7$ cm; $M=-\dfrac{12.7\times25}{0.80\times2.5}=-159$.
10. $\dfrac1{u_e}=-\dfrac1{25}-\dfrac1{5}=-\dfrac6{25}$; $u_e=-4.17$ cm. $M=-\dfrac{60}{5}\left(1+\dfrac5{25}\right)=-14.4$. Length $=60+4.17=64.2$ cm.
11. $v=\dfrac{2000\times50}{2000-50}=51.28$ mm; extension $1.28$ mm.
12. $(5.6/2)^2=7.84\approx8=2^3$: three stops; time must be about 7.8 times longer.

### Level C
- **C1.** Combine the two surface equations; for contact the powers add.
  - Surface 1: $\dfrac n{v_1}-\dfrac1u=\dfrac{n-1}{R_1}$.
  - Surface 2: $\dfrac1v-\dfrac n{v_1}=\dfrac{1-n}{R_2}$.
  - Add them to get the lens formula.
  - For contact apply the lens formula twice and add: $\dfrac1v-\dfrac1u=\dfrac1{f_1}+\dfrac1{f_2}$.
- **C2.** $f=\dfrac{D^2-d^2}{4D}=21$ cm.
  - With $x=-u$: $x+v=D$ and $\dfrac1v+\dfrac1x=\dfrac1f$, giving $x^2-Dx+Df=0$.
  - $x=\dfrac{D\pm\sqrt{D^2-4Df}}2$, so the two positions differ by $d=\sqrt{D^2-4Df}$.
  - $f=\dfrac{D^2-d^2}{4D}=\dfrac{10000-1600}{400}=21$ cm.
- **C3.** $f_1=25$ cm (crown, $+4$ D), $f_2=-50$ cm (flint, $-2$ D).
  - Total $P=2.0$ D.
  - Achromatic condition: $\omega_1P_1+\omega_2P_2=0$, so $P_2=-\dfrac{\omega_1}{\omega_2}P_1=-0.5P_1$.
  - $P_1+P_2=0.5P_1=2$, so $P_1=+4$ D and $P_2=-2$ D.
- **C4.** $f_{\text{sec}}=-51.4$ cm (convex); effective focal length $=9.0$ m.
  - The primary alone would focus 200 cm behind it, 40 cm behind the secondary: a virtual object for the secondary.
  - The final image is 180 cm in front of the secondary (real).
  - $\dfrac1f=-\dfrac1{40}+\dfrac1{180}=-\dfrac7{360}$, so $f=-51.4$ cm.
  - Secondary magnification $=\dfrac{180}{40}=4.5$, so effective focal length $=2.0\times4.5=9.0$ m.
- **C5.** $H=10.5$ m; nearest sharp distance $=5.2$ m.
  - $H=\dfrac{50^2}{8\times0.03}+50=10.5\times10^3$ mm $=10.5$ m.
  - Nearest sharp distance is $H/2=5.2$ m.
- **C6.** $f=5$ cm (equivalent mirror).
  - Front surface power $(n-1)/R=0.5/0.20\ \text{m}=2.5$ D, crossed twice (in and out): $5.0$ D.
  - Silvered back face acts as a mirror in glass with power $2n/R=2(1.5)/0.20=15$ D.
  - Total $P=5+15=20$ D, so $f=5$ cm.
- **C7.** Range $50$–$54$ D.
  - Infinity: $P=1/0.020=50$ D.
  - 25 cm: $50+4=54$ D.
- **C8.** Separation $55$ cm; $M=+12$; image erect.
  - Separation $=60-5.0=55$ cm.
  - $M=+\dfrac{60}{5.0}=+12$.
  - A Galilean telescope gives an erect image.
