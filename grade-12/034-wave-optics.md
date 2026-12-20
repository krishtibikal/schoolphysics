# Chapter 34 — Wave Optics: Interference, Diffraction and Polarization
*Grade 12*

## Learning Goals
By the end of this chapter you will be able to:
- State Huygens' principle and use it to derive the laws of reflection and refraction.
- Explain coherence and the conditions for sustained interference.
- Derive and apply the fringe width in Young's double-slit experiment and the intensity distribution $I=I_0\cos^2(\delta/2)$.
- Analyse interference in thin films, including phase changes on reflection, anti-reflection coatings and wedge fringes.
- Derive the single-slit diffraction minima and the intensity pattern, and combine interference with diffraction.
- Use the diffraction grating equation and find the number of orders and the resolving power.
- Apply the Rayleigh criterion to estimate the resolution of the eye, telescopes and microscopes.
- Explain polarization, apply Malus' law and Brewster's law, and describe methods of producing polarized light.
- Describe the Michelson interferometer and use it to measure wavelength and small displacements.

## Key Terms
**wavefront**, **Huygens' principle**, **secondary wavelet**, **coherence**, **interference**, **constructive**, **destructive**, **path difference**, **phase difference**, **fringe width**, **thin film**, **diffraction**, **single slit**, **diffraction grating**, **order**, **resolving power**, **Rayleigh criterion**, **polarization**, **plane-polarized**, **polarizer**, **analyser**, **Malus' law**, **Brewster angle**, **birefringence**, **interferometer**

---

## 1. Huygens' Principle

In [Chapter 15](../grade-11/015-waves.md) we described waves in ropes and on water; light, an electromagnetic wave ([Chapter 31](031-em-waves.md)), behaves in the same way. A **wavefront** is a surface on which all points oscillate in phase. Rays ([Chapter 32](032-geometric-optics.md)) are lines perpendicular to wavefronts.

**Huygens' principle.** Every point on a wavefront may be regarded as a source of secondary spherical wavelets that spread out with the speed of the wave in the medium. The new wavefront a time $t$ later is the surface tangent to all these wavelets (the **envelope**).

In a uniform medium a plane wavefront stays plane and a spherical one stays spherical. At an interface the principle can be used to derive the laws of reflection and refraction, as follows.

### 1.1 Reflection
A plane wavefront $AB$ strikes a plane mirror at $A$ with an angle of incidence $i$ (the angle between the wavefront and the surface equals the angle between the ray and the normal). While the point $B$ travels to the mirror at $C$, a distance $BC=vt$, the wavelet from $A$ spreads in the same medium to a hemisphere of radius $AE=vt$. The reflected wavefront is the tangent from $C$ to this hemisphere. The right triangles $ABC$ and $AEC$ share the hypotenuse $AC$ and have $BC=AE$, so they are congruent and
$$\sin i=\dfrac{BC}{AC}=\dfrac{AE}{AC}=\sin r$$
Thus $i=r$, the law of reflection. The incident ray, reflected ray and normal lie in one plane.

### 1.2 Refraction
![Huygens construction for refraction](assets/ch034-huygens-refraction.svg)

Now the wave passes into a second medium in which its speed is $v_2$ (and $v_1$ in the first). In the time $t$ that $B$ reaches $C$, $BC=v_1t$, the wavelet from $A$ in the second medium has radius $AE=v_2t$. The refracted wavefront is the tangent from $C$ to the wavelet. From the triangles,
$$\sin i=\dfrac{BC}{AC}=\dfrac{v_1t}{AC},\qquad \sin r=\dfrac{AE}{AC}=\dfrac{v_2t}{AC}$$
Dividing,
$$\dfrac{\sin i}{\sin r}=\dfrac{v_1}{v_2}=\dfrac{n_2}{n_1}$$
which is Snell's law, with $n=c/v$ ([Chapter 32](032-geometric-optics.md)). This explains why light bends towards the normal on entering a slower medium. It also shows that the frequency is unchanged at the boundary (the waves along the boundary must match) so that $\lambda_2/\lambda_1=v_2/v_1=n_1/n_2$.

Newton's particle theory, by contrast, predicted that light travels faster in glass. Foucault's measurement in 1850 that light travels more slowly in water decided in favour of the wave theory.

### 1.3 Limits
Huygens' construction as stated does not explain why there is no backward wave, or the exact intensity variation. Kirchhoff and Fresnel completed the theory by adding the *phases* of the wavelets (superposition), which is what the following sections do.

---

## 2. Coherence and Interference

### 2.1 Superposition
When two waves of the same frequency overlap at a point with amplitudes $E_1$ and $E_2$ and a phase difference $\delta$, the resultant amplitude is obtained by the phasor addition ([Chapter 30](030-ac-circuits.md)). For equal amplitudes $E_0$,
$$E=2E_0\cos\dfrac\delta2$$
and since intensity is proportional to the amplitude squared,
$$I=4I_1\cos^2\dfrac\delta2$$
where $I_1$ is the intensity of one wave alone. The maximum is $I_{\max}=4I_1$ (not $2I_1$: energy is redistributed, not created) and the average over the pattern is $2I_1$, equal to the sum of the separate intensities.

The phase difference is related to the **path difference** $\Delta$ by
$$\delta=\dfrac{2\pi}\lambda\Delta$$
- **Constructive interference:** $\Delta=m\lambda$ (integer $m$), $\delta=2\pi m$.
- **Destructive interference:** $\Delta=\left(m+\tfrac12\right)\lambda$, $\delta=(2m+1)\pi$.

### 2.2 Coherence
Two sources are **coherent** if the phase difference between them stays constant in time. Ordinary light sources (lamps, the Sun) emit light in short wave trains lasting about $10^{-8}$ s from atoms that radiate independently, so the phase between two different bulbs changes randomly in times of $10^{-8}$ s and the interference pattern averages out to a uniform $2I_1$. We get a stable pattern only if the two beams come from the *same* source, divided by slits (division of wavefront, as in Young's experiment) or by partial reflection (division of amplitude, as in thin films and the Michelson interferometer). Lasers are highly coherent.

The **coherence length** is the length of a wave train, $L_c=\dfrac{\lambda^2}{\Delta\lambda}$, where $\Delta\lambda$ is the spread of wavelengths. For a typical discharge lamp $L_c$ is a few millimetres; for a good laser it can be hundreds of metres.

Other conditions for clear fringes: the two waves should have similar amplitudes and the same polarization.

---

## 3. Young's Double-Slit Experiment

In 1801 Thomas Young passed light through two narrow, closely spaced slits $S_1$ and $S_2$ (separation $d$), illuminated by a single narrow source or a plane wave (so that the slits act as coherent sources), and observed alternating bright and dark fringes on a screen a distance $D$ away.

![Double-slit geometry](assets/ch034-double-slit.svg)

### 3.1 Path difference and fringe positions
For a point $P$ on the screen at height $y$ from the central point $O$ and with $D\gg d$ and small $\theta$, the rays from $S_1$ and $S_2$ are nearly parallel and the path difference is
$$\Delta=S_2P-S_1P\approx d\sin\theta\approx d\tan\theta=\dfrac{dy}D$$
- Bright fringes: $\dfrac{dy_m}D=m\lambda$, so $y_m=\dfrac{m\lambda D}{d}$ ($m=0,\pm1,\pm2,\dots$).
- Dark fringes: $\dfrac{dy}D=\left(m+\tfrac12\right)\lambda$, so $y_m=\left(m+\tfrac12\right)\dfrac{\lambda D}d$.

The **fringe width** (separation of adjacent bright fringes, or adjacent dark ones) is
$$\boxed{\beta=\dfrac{\lambda D}d}$$
The fringes are equally spaced, and the central fringe $m=0$ is bright. Larger $\lambda$ or $D$, or a smaller $d$, spreads the fringes. In white light the central fringe is white and the others are coloured (violet inside, red outside) because $\beta\propto\lambda$. A measurement of $\beta$, $D$ and $d$ gives $\lambda$; this is how Young estimated the wavelengths of light.

The small-angle approximation fails when $d$ is comparable with $\lambda$, but in the usual set-up $\theta$ is below about 0.01 rad.

### 3.2 Intensity distribution
Combining $\delta=\dfrac{2\pi}\lambda d\sin\theta$ with Section 2.1,
$$I=I_{\max}\cos^2\left(\dfrac{\pi d\sin\theta}{\lambda}\right)=I_{\max}\cos^2\dfrac\delta2$$
With ideal narrow slits the fringes have equal brightness; with finite slit widths they are modulated by the single-slit pattern of Section 5.

### 3.3 Effects of changing the apparatus
- **Apparatus in a medium of index $n$:** $\lambda\to\lambda/n$, so $\beta\to\beta/n$ (the fringes crowd together).
- **A thin transparent sheet (thickness $t$, index $n$) over one slit:** the optical path of that beam increases by $(n-1)t$, so the whole pattern shifts towards the covered slit by $N$ fringes with
$$N=\dfrac{(n-1)t}\lambda$$
and a lateral shift $N\beta$.
- **Slit width:** the slits should be narrow so that diffraction spreads light over many fringes. Wide slits narrow the envelope.
- **Source size:** a wide source blurs the fringes (poor spatial coherence).

---

## 4. Thin-Film Interference

When light strikes a thin transparent film (oil on water, soap bubble, coating on a lens) part is reflected at the top surface and part at the bottom surface, and these two beams interfere. This is division of amplitude.

![Thin film interference](assets/ch034-thin-film.svg)

### 4.1 Phase change on reflection
A wave reflected at an interface with a medium of **higher** refractive index suffers a phase change of $\pi$ (equivalent to a half-wavelength path difference). Reflection at a boundary with a lower-index medium gives no phase change. (This is analogous to a pulse on a rope reflecting from a fixed end or a free end, [Chapter 15](../grade-11/015-waves.md).) Transmitted waves have no phase change.

### 4.2 Film conditions
For a film of thickness $t$ and index $n$ at near-normal incidence, the extra path travelled by the second beam is $2nt$ (twice the thickness, and the wavelength in the film is $\lambda/n$). At angle of refraction $r$ it is $2nt\cos r$.

- **If exactly one of the two reflections has a phase change** (for example, a soap film in air: air to film changes phase, film to air does not):
  - bright reflection: $2nt=\left(m+\tfrac12\right)\lambda$,
  - dark reflection: $2nt=m\lambda$.
- **If both or neither reflection has a phase change** (for example, an oil film on a glass of higher index than the oil, or an air film between glasses):
  - bright reflection: $2nt=m\lambda$,
  - dark reflection: $2nt=\left(m+\tfrac12\right)\lambda$.

In every case, transmitted light shows the complementary pattern (energy conservation).

Thin soap films appear coloured because each thickness removes (by destructive interference) a different wavelength from the reflected light. A very thin film ($t\ll\lambda$) in air looks black in reflection, since the path difference is nearly zero and the phase change $\pi$ gives destructive interference.

### 4.3 Anti-reflection coatings
A lens of glass ($n_g\approx1.5$) is coated with a film of index $n_f$ between 1 and $n_g$ (magnesium fluoride, $n=1.38$). Both reflections now have a phase change $\pi$, so destructive interference requires $2n_ft=\left(m+\tfrac12\right)\lambda$. The thinnest coating is
$$t=\dfrac{\lambda}{4n_f}$$
A quarter-wavelength coating for green light (about 550 nm) cancels reflection at that wavelength and leaves some reflection of red and blue, giving coated lenses their purple tint. It reduces reflection from about 4% to under 1%.

### 4.4 Wedge fringes and Newton's rings
For a thin air wedge between two glass plates meeting at a small angle $\theta_w$ the thickness grows linearly, and the reflected light shows straight, equally spaced dark fringes (the first at the contact line is dark because of the single phase change). The fringe spacing is
$$s=\dfrac\lambda{2\theta_w}$$
In **Newton's rings** a convex lens of radius of curvature $R$ rests on a flat glass plate. At radius $r$ from the contact point the air thickness is $t\approx r^2/2R$, so the dark rings (with the phase change) satisfy $2t=m\lambda$:
$$r_m^2=m\lambda R$$
The rings get closer together as $r$ increases ($r_m\propto\sqrt m$).

---

## 5. Single-Slit Diffraction

**Diffraction** is the bending and spreading of waves when they pass an obstacle or an aperture of size comparable with $\lambda$. It is a consequence of Huygens' principle: every point in the aperture acts as a source.

### 5.1 Minima
A plane wave falls on a slit of width $a$. On a distant screen (the **Fraunhofer** condition, or with a lens) the waves reaching a point at angle $\theta$ have path differences related to $a\sin\theta$. Divide the slit into two halves. Each point in the upper half has a partner in the lower half a distance $a/2$ away whose path difference is $\tfrac a2\sin\theta$. If
$$\dfrac a2\sin\theta=\dfrac\lambda2$$
the pairs cancel in pairs and the net intensity is zero. In general, dividing the slit into $2m$ equal parts gives
$$\boxed{a\sin\theta=m\lambda,\qquad m=\pm1,\pm2,\dots}$$
for the **minima**. The condition $a\sin\theta=m\lambda$ is for darkness, while for interference of two slits it is for brightness: do not mix them up.

### 5.2 Intensity pattern
The full calculation sums phasors for all points in the slit, giving
$$I=I_0\left(\dfrac{\sin\alpha}{\alpha}\right)^2,\qquad \alpha=\dfrac{\pi a\sin\theta}{\lambda}$$
The central maximum is at $\alpha=0$ with $I_0$; the zeros are at $\alpha=m\pi$, consistent with $a\sin\theta=m\lambda$. Secondary maxima occur close to $\alpha=1.43\pi,\ 2.46\pi,\dots$ (the solutions of $\tan\alpha=\alpha$) and have intensities of $4.7\%$, $1.6\%$, … of the central one.

![Single-slit envelope and double-slit fringes](assets/ch034-slit-patterns.svg)

### 5.3 Width of the central maximum
The central maximum extends between the first minima, $\sin\theta_1=\pm\lambda/a$. On a screen at distance $D$ its full width is
$$w=\dfrac{2\lambda D}a$$
It is twice as wide as each secondary maximum. A narrower slit gives *more* spreading. Diffraction is noticeable when $a\sim\lambda$; if $a\gg\lambda$ light travels in straight lines.

Sound waves ($\lambda\sim1$ m) diffract round doorways; light ($\lambda\sim5\times10^{-7}$ m) does not, so shadows have sharp edges.

### 5.4 Double slit with finite slits
Real double slits have width $a$ and separation $d$. The interference fringes $d\sin\theta=m\lambda$ are modulated by the diffraction envelope $\left(\sin\alpha/\alpha\right)^2$. When a bright fringe falls on a diffraction minimum, the order is **missing**: $d\sin\theta=m\lambda$ and $a\sin\theta=m'\lambda$ together give $m=m'd/a$. If $d=5a$ the 5th, 10th, … orders are missing and the central diffraction maximum contains $2\times4+1=9$ fringes.

### 5.5 Differences between interference and diffraction patterns
Young's fringes are equally bright and equally wide; single-slit fringes decrease rapidly in intensity and the central one is twice as wide as the others.

---

## 6. The Diffraction Grating

A **diffraction grating** is a large number $N$ of equally spaced parallel slits. Gratings of 300–1200 lines per millimetre are typical. The slit separation (**grating element**) is $d=1/(\text{lines per metre})$.

### 6.1 Grating equation
At normal incidence, light from neighbouring slits has path difference $d\sin\theta$. The rays all reinforce when
$$\boxed{d\sin\theta_m=m\lambda,\qquad m=0,\pm1,\pm2,\dots}$$
where $m$ is the **order**. For each wavelength there is a sharp principal maximum at each allowed angle. Between two principal maxima there are $N-1$ minima and $N-2$ weak subsidiary maxima, so as $N$ increases the maxima become very narrow and bright.

The maximum order is the largest integer for which $m\lambda/d\le1$, i.e. $m_{\max}\le d/\lambda$.

### 6.2 Spectra
Because $\sin\theta_m\propto\lambda$, a grating disperses white light into spectra: violet is deviated least and red most in each order (opposite to a prism's deviation, which is greatest for violet). The zeroth order is white. Higher orders may overlap: the red end of order $m$ overlaps the violet end of order $m+1$ when $m\lambda_r>(m+1)\lambda_v$.

For oblique incidence at angle $i$ the condition is $d(\sin\theta_m\pm\sin i)=m\lambda$.

### 6.3 Dispersive power and resolving power
The **angular dispersion** follows from differentiating the grating equation:
$$\dfrac{d\theta}{d\lambda}=\dfrac m{d\cos\theta}$$
The **resolving power** of the grating is the ability to separate two close wavelengths $\lambda$ and $\lambda+\Delta\lambda$:
$$R=\dfrac\lambda{\Delta\lambda}=mN$$
*Derivation.* The $m$th maximum of $\lambda$ is at $d\sin\theta=m\lambda$. The first minimum adjacent to it satisfies $Nd\sin\theta=(mN+1)\lambda$ (the total path difference across the whole grating has grown by one extra wavelength, so the contributions cancel in pairs). The maximum of $\lambda+\Delta\lambda$ falls on this minimum when $Nd\sin\theta=mN(\lambda+\Delta\lambda)$. Equating, $mN\Delta\lambda=\lambda$, so $\lambda/\Delta\lambda=mN$. $\blacksquare$

The resolving power depends on the *number of lines illuminated*, not on the spacing.

---

## 7. Resolving Power of Optical Instruments

### 7.1 Circular aperture
Light passing through a circular aperture of diameter $D$ forms a central bright disc (the **Airy disc**) surrounded by faint rings. The first dark ring is at the angle
$$\theta_1=1.22\dfrac\lambda D$$
(compare $\lambda/a$ for a slit; the factor 1.22 comes from the Bessel function for a circular aperture).

### 7.2 Rayleigh criterion
Two point sources are just **resolved** when the centre of the Airy disc of one lies on the first minimum of the other, i.e. when their angular separation is
$$\boxed{\theta_{\min}=1.22\dfrac\lambda D}$$
Better resolution needs larger aperture and shorter wavelength. For a microscope the minimum separation of two points is approximately $\dfrac{0.61\lambda}{n\sin\varphi}$ ($n\sin\varphi$ is the numerical aperture), so oil immersion and ultraviolet light improve resolution.

### 7.3 Applications
- *The eye:* pupil 3 mm, $\lambda=550$ nm: $\theta_{\min}\approx2.2\times10^{-4}$ rad, about $0.8$ arcminutes (close to the retinal limit).
- *Telescopes:* resolution depends on the mirror diameter. The Hubble telescope ($D=2.4$ m) resolves about $2.8\times10^{-7}$ rad. Large apertures also gather more light.
- *Magnification beyond the limit:* once two points are within the diffraction limit, no further magnification (empty magnification) can separate them.

---

## 8. Polarization

Light is a transverse wave ([Chapter 31](031-em-waves.md)): the electric field $\vec E$ oscillates perpendicular to the direction of travel. In ordinary (**unpolarized**) light the direction of $\vec E$ varies randomly among all directions perpendicular to the ray. In **plane-polarized** (linearly polarized) light it oscillates in one fixed plane. Polarization is evidence for the transverse nature of light, since longitudinal waves such as sound cannot be polarized.

### 8.1 Polarizers and Malus' law
A **polarizer** (a Polaroid sheet containing long aligned molecular chains) transmits only the component of $\vec E$ parallel to its transmission axis. Unpolarized light passing through an ideal polarizer is reduced to **half** its intensity and becomes plane polarized:
$$I=\dfrac12I_0$$
If plane-polarized light of amplitude $E_0$ and intensity $I_0$ is incident on an **analyser** whose axis makes an angle $\theta$ with the plane of polarization, the transmitted amplitude is $E_0\cos\theta$ and the intensity (proportional to the square of amplitude) is
$$\boxed{I=I_0\cos^2\theta}\qquad\text{(Malus' law)}$$
At $\theta=0$ everything passes; at $\theta=90^\circ$ (crossed polarizers) nothing does. Inserting a third polarizer at $45^\circ$ between crossed polarizers *restores* $12.5\%$ of the original unpolarized intensity ($\tfrac12\cdot\tfrac12\cdot\tfrac12$).

### 8.2 Polarization by reflection: Brewster's law
Light reflected from a dielectric surface is partially polarized, with the electric field mostly parallel to the surface. At one particular angle of incidence $\theta_B$, the **Brewster angle**, the reflected light is *completely* plane polarized (perpendicular to the plane of incidence). At that angle the reflected and refracted rays are perpendicular:
$$\theta_B+r=90^\circ$$
Applying Snell's law with $n_1=1$: $\sin\theta_B=n\sin r=n\sin(90^\circ-\theta_B)=n\cos\theta_B$, so
$$\boxed{\tan\theta_B=n}$$
(for light going from medium 1 to 2, $\tan\theta_B=n_2/n_1$). Physical reason: the reflected light is radiated by electrons oscillating in the glass along the direction of the refracted ray's electric field; an oscillating charge does not radiate along its axis, so when this axis points along the reflected direction there is no reflected component in the plane of incidence. Polarizing sunglasses block the glare from horizontal surfaces (water, roads), which is horizontally polarized, by using vertical transmission axes.

### 8.3 Other ways of producing polarized light
- **Dichroism** (selective absorption): Polaroid sheet.
- **Scattering:** skylight is partially polarized, being greatest at $90^\circ$ from the Sun. Bees navigate using it.
- **Birefringence:** crystals such as calcite split a ray into two rays polarized perpendicularly (ordinary and extraordinary rays) with different speeds.
- **Optical activity:** certain substances (sugar solutions) rotate the plane of polarization; a polarimeter measures concentration.
- **Photoelasticity and LCD screens:** stressed plastic between crossed polarizers shows coloured fringes; liquid crystal displays use electrically switched polarization rotation.

Polarization of electromagnetic waves is also used in radio aerials and 3-D cinema.

---

## 9. The Michelson Interferometer (Introduction)

Albert Michelson designed an interferometer in which light from an extended source is split by a half-silvered mirror (beam splitter) into two beams. These go to two perpendicular mirrors $M_1$ (fixed) and $M_2$ (movable by a micrometer screw) and are recombined, producing circular fringes (for parallel mirrors) in the eye or a detector. A compensating plate in one arm equalises the glass path.

The beams travel to and fro, so moving $M_2$ by a distance $\Delta d$ changes the path difference by $2\Delta d$. Each time $2\Delta d$ changes by $\lambda$ one bright fringe moves into the place of the next. If $N$ fringes pass a mark,
$$\boxed{\Delta d=\dfrac{N\lambda}2\qquad\text{or}\qquad\lambda=\dfrac{2\Delta d}N}$$
Uses:
- measurement of wavelengths and small distances to a fraction of $\lambda$;
- the refractive index of a gas: allow gas into a cell of length $\ell$ in one arm: $N=2(n-1)\ell/\lambda$;
- the **Michelson–Morley experiment** (1887), which found no change in the fringes when the apparatus was rotated, ruling out the "ether" and leading to relativity ([Chapter 35](035-relativity.md));
- LIGO uses a kilometre-scale Michelson interferometer to detect gravitational waves, sensing arm-length changes of $10^{-19}$ m.

The sodium doublet (589.0 nm and 589.6 nm) makes the fringes vanish and reappear as $M_2$ moves; successive disappearances are separated by $\Delta d=\lambda^2/(2\Delta\lambda)$.

---

## Worked Examples

### Example 1 — Wavelength in glass

**Given:**
- $\lambda = 600$ nm in air
- glass of $n = 1.5$

**Find:** speed, frequency and wavelength in glass.

**Solution:**

**Step 1 — Speed in glass.**

$$v = \frac cn = \frac{3.0\times10^8\ \text{m/s}}{1.5} = 2.0\times10^8\ \text{m/s}$$

**Step 2 — Frequency.** It is unchanged on entering the glass.

$$f = 5.0\times10^{14}\ \text{Hz}$$

**Step 3 — Wavelength.**

$$\lambda' = \frac{600\ \text{nm}}{1.5} = 400\ \text{nm}$$

**Answer:** $v = 2.0\times10^8$ m/s, $f = 5.0\times10^{14}$ Hz, $\lambda' = 400$ nm.

### Example 2 — Double-slit fringe width

**Given:**
- $\lambda = 600$ nm
- $d = 0.30$ mm
- $D = 1.5$ m

**Find:** the fringe width $\beta$.

**Solution:**

**Step 1 — Fringe-width formula.**

$$\beta = \frac{\lambda D}{d} = \frac{(600\times10^{-9}\ \text{m})(1.5\ \text{m})}{0.30\times10^{-3}\ \text{m}} = 3.0\times10^{-3}\ \text{m}$$

**Answer:** $\beta = 3.0$ mm.

### Example 3 — Positions of fringes

**Given:** the data of Example 2 ($\beta = 3.0$ mm).

**Find:** the 4th bright fringe and the 3rd dark fringe.

**Solution:**

**Step 1 — 4th bright fringe.**

$$y_4 = 4\beta = 12\ \text{mm}$$

**Step 2 — 3rd dark fringe.**

$$y = \left(2 + \tfrac12\right)\beta = 2.5 \times 3.0\ \text{mm} = 7.5\ \text{mm}$$

**Answer:** $y_4 = 12$ mm from the centre; 3rd dark fringe at $7.5$ mm.

### Example 4 — Sheet over a slit

**Given:**
- sheet with $n = 1.5$, $t = 6.0\ \mu\text{m}$ over one slit
- apparatus of Example 2

**Find:** the fringe shift.

**Solution:**

**Step 1 — Number of fringes shifted.**

$$N = \frac{(n-1)t}{\lambda} = \frac{0.5 \times 6.0\times10^{-6}\ \text{m}}{6.0\times10^{-7}\ \text{m}} = 5$$

**Step 2 — Shift on the screen.**

$$\Delta y = 5 \times 3.0\ \text{mm} = 15\ \text{mm}$$

**Answer:** the pattern shifts by 5 fringes ($15$ mm) towards the covered slit.

### Example 5 — Intensity in the double-slit pattern

**Given:** path difference $\lambda/4$.

**Find:** the intensity relative to $I_{\max}$.

**Solution:**

**Step 1 — Phase difference.**

$$\delta = \frac{2\pi}{\lambda}\cdot\frac\lambda4 = \frac\pi2$$

**Step 2 — Intensity.**

$$I = I_{\max}\cos^2\frac\pi4 = \frac{I_{\max}}2$$

**Answer:** $I = I_{\max}/2$.

### Example 6 — Thin soap film

**Given:**
- soap film $n = 1.33$, thickness 250 nm
- normal incidence in air

**Find:** the reflected colour.

**Solution:**

**Step 1 — Condition for brightness.** Only one reflection has a phase change, so bright wavelengths satisfy $2nt = \left(m+\tfrac12\right)\lambda$.

$$2nt = 2(1.33)(250\ \text{nm}) = 665\ \text{nm}$$

**Step 2 — Allowed wavelengths.**

$$\lambda = \frac{665}{m+\tfrac12}\ \text{nm}$$

- $m = 0$: 1330 nm (infrared)
- $m = 1$: 443 nm (violet-blue)
- $m = 2$: 266 nm (ultraviolet)

**Answer:** only 443 nm is visible; the film looks blue.

### Example 7 — Oil film

**Given:**
- oil $n = 1.45$, thickness 280 nm
- on water $n = 1.33$

**Find:** the reflected colour.

**Solution:**

**Step 1 — Phase changes.** Reflection at air–oil gains $\pi$; at oil–water (going to lower index) there is no change. So bright when $2nt = \left(m+\tfrac12\right)\lambda$.

$$2nt = 2(1.45)(280\ \text{nm}) = 812\ \text{nm}$$

**Step 2 — Allowed wavelengths.**

$$m = 1:\quad \lambda = \frac{812}{1.5} = 541\ \text{nm (green)}$$

$m = 0$ gives 1624 nm and $m = 2$ gives 325 nm, both invisible.

**Answer:** $\lambda = 541$ nm; the film looks green.

### Example 8 — Anti-reflection coating

**Given:**
- MgF$_2$ coating, $n = 1.38$, on glass
- $\lambda = 550$ nm to be suppressed

**Find:** the coating thickness.

**Solution:**

**Step 1 — Quarter-wave condition.**

$$t = \frac{\lambda}{4n_f} = \frac{550\ \text{nm}}{4(1.38)} = 99.6\ \text{nm}$$

**Answer:** $t \approx 100$ nm.

### Example 9 — Single-slit width of the central maximum

**Given:**
- $a = 0.10$ mm
- $\lambda = 500$ nm
- $D = 2.0$ m

**Find:** the width $w$ of the central maximum.

**Solution:**

**Step 1 — Width formula.**

$$w = \frac{2\lambda D}{a} = \frac{2(5.0\times10^{-7}\ \text{m})(2.0\ \text{m})}{1.0\times10^{-4}\ \text{m}} = 2.0\times10^{-2}\ \text{m}$$

**Answer:** $w = 20$ mm.

### Example 10 — Angles of minima

**Given:**
- $a = 2.0\ \mu\text{m}$
- $\lambda = 600$ nm

**Find:** the angles of the first two minima.

**Solution:**

**Step 1 — First minimum.**

$$\sin\theta_1 = \frac{0.60}{2.0} = 0.30 \quad\Rightarrow\quad \theta_1 = 17.5^\circ$$

**Step 2 — Second minimum.**

$$\sin\theta_2 = 0.60 \quad\Rightarrow\quad \theta_2 = 36.9^\circ$$

**Answer:** $\theta_1 = 17.5^\circ$, $\theta_2 = 36.9^\circ$.

### Example 11 — Grating orders

**Given:**
- 5000 lines per cm
- $\lambda = 589$ nm

**Find:** the number of orders and their angles.

**Solution:**

**Step 1 — Slit spacing.**

$$d = \frac{1\ \text{cm}}{5000} = 2.0\ \mu\text{m}$$

**Step 2 — Maximum order.**

$$m_{\max} \le \frac{2000}{589} = 3.4$$

so there are orders up to $m = 3$.

**Step 3 — Angles of the orders.**

$$\sin\theta_1 = 0.2945 \quad\Rightarrow\quad \theta_1 = 17.1^\circ$$

$$\sin\theta_2 = 0.589 \quad\Rightarrow\quad \theta_2 = 36.1^\circ$$

$$\sin\theta_3 = 0.8835 \quad\Rightarrow\quad \theta_3 = 62.1^\circ$$

**Step 4 — Total number of bright spots.**

$$2 \times 3 + 1 = 7$$

**Answer:** $\theta_1 = 17.1^\circ$, $\theta_2 = 36.1^\circ$, $\theta_3 = 62.1^\circ$; 7 bright spots.

### Example 12 — Resolving the sodium doublet

**Given:**
- $\lambda = 589.0$ nm and $589.6$ nm

**Find:** the resolving power and the number of lines needed.

**Solution:**

**Step 1 — Wavelength difference and mean.**

$$\Delta\lambda = 0.6\ \text{nm}, \qquad \lambda = 589.3\ \text{nm}$$

**Step 2 — Required resolving power.**

$$R = \frac{589.3}{0.6} = 982$$

**Step 3 — Lines needed.** Use $R = mN$.

- first order: $N \ge 982$
- second order: $N \ge 491$

**Answer:** $R = 982$; $N \ge 982$ in first order, $N \ge 491$ in second order.

### Example 13 — Rayleigh criterion for a telescope

**Given:**
- objective diameter $D = 0.20$ m
- $\lambda = 550$ nm

**Find:** the minimum resolvable angle.

**Solution:**

**Step 1 — Rayleigh criterion.**

$$\theta_{\min} = 1.22\frac{\lambda}{D} = 1.22\frac{5.5\times10^{-7}\ \text{m}}{0.20\ \text{m}} = 3.4\times10^{-6}\ \text{rad}$$

**Answer:** $\theta_{\min} = 3.4\times10^{-6}$ rad $= 0.69$ arcsecond.

### Example 14 — The eye

**Given:**
- pupil diameter 3.0 mm
- $\lambda = 550$ nm
- distance $L = 10$ m

**Find:** $\theta_{\min}$ and the smallest resolvable separation.

**Solution:**

**Step 1 — Minimum angle.**

$$\theta_{\min} = \frac{1.22(5.5\times10^{-7}\ \text{m})}{3.0\times10^{-3}\ \text{m}} = 2.2\times10^{-4}\ \text{rad}$$

**Step 2 — Separation at 10 m.**

$$s = \theta L = (2.2\times10^{-4})(10\ \text{m}) = 2.2\ \text{mm}$$

**Answer:** $\theta_{\min} = 2.2\times10^{-4}$ rad; two points 10 m away are resolved if separated by $2.2$ mm.

### Example 15 — Brewster angle

**Given:** glass $n = 1.5$ and water $n = 1.33$.

**Find:** the Brewster angle for each.

**Solution:**

**Step 1 — Glass.**

$$\theta_B = \tan^{-1}1.5 = 56.3^\circ$$

**Step 2 — Refracted angle in glass.**

$$90^\circ - 56.3^\circ = 33.7^\circ$$

**Step 3 — Water.**

$$\theta_B = \tan^{-1}1.33 = 53.1^\circ$$

**Answer:** glass $56.3^\circ$ (refracted angle $33.7^\circ$); water $53.1^\circ$.

### Example 16 — Malus' law with three polarizers

**Given:**
- unpolarized light of intensity $I_0$
- a polarizer (axis vertical) followed by an analyser at $30^\circ$
- also three polarizers at $0^\circ$, $45^\circ$, $90^\circ$

**Find:** the transmitted intensity in each case.

**Solution:**

**Step 1 — After the first polarizer.**

$$I_1 = \frac{I_0}2$$

**Step 2 — After the analyser at $30^\circ$.**

$$I_2 = \frac{I_0}2\cos^2 30^\circ = \frac{I_0}2(0.75) = 0.375\,I_0$$

**Step 3 — Three polarizers at $0^\circ, 45^\circ, 90^\circ$.**

$$I = \frac{I_0}2\cos^245^\circ\cos^245^\circ = \frac{I_0}8$$

**Answer:** $0.375\,I_0$ for two polarizers; $I_0/8$ for the three-polarizer sequence.

### Example 17 — Michelson interferometer

**Given:**
- 250 fringes pass a mark
- $\lambda = 500$ nm

**Find:** the displacement of the movable mirror.

**Solution:**

**Step 1 — Displacement.** Each fringe corresponds to a mirror movement of $\lambda/2$.

$$\Delta d = \frac{N\lambda}{2} = \frac{250(5.0\times10^{-7}\ \text{m})}{2} = 6.25\times10^{-5}\ \text{m}$$

**Answer:** $\Delta d = 62.5\ \mu\text{m}$.

---

## Common Mistakes
- Using $d\sin\theta=m\lambda$ for *dark* fringes of a single slit. For a single slit, $a\sin\theta=m\lambda$ gives minima; for a double slit or grating, $d\sin\theta=m\lambda$ gives maxima.
- Forgetting the phase change of $\pi$ at a reflection from a higher-index medium, and so reversing bright and dark fringes in thin films.
- Using the film thickness $t$ rather than the optical path $2nt$ (and forgetting that the wavelength in a medium is $\lambda/n$).
- Thinking the central fringe of a single slit has the same width as the others; it is twice as wide.
- Believing that interference destroys energy; it redistributes it. The maximum intensity of two equal coherent waves is $4I_1$, not $2I_1$.
- Using $\beta=\lambda D/d$ with the wrong units; convert slit separation to metres.
- Forgetting that unpolarized light loses half its intensity on passing the first polarizer before applying Malus' law.
- Saying two separate lamps interfere: they are not coherent.
- Confusing the order of the colours: in a grating spectrum red is deviated most; in a prism red is deviated least.
- Applying the Rayleigh formula $1.22\lambda/D$ to a slit (use $\lambda/a$) or without the factor 1.22 for circular apertures.

---

## Practice Sets

### Level A — Basic

1. Light of wavelength 600 nm in air enters glass of index 1.5. Find its speed and wavelength in the glass.
2. In a double-slit experiment $\lambda=500$ nm, $d=0.50$ mm and $D=1.0$ m. Find the fringe width.
3. Fringes of width 1.2 mm are seen with slit separation 0.50 mm and screen distance 1.0 m. Find the wavelength.
4. What is the path difference, in wavelengths, for the third dark fringe from the centre?
5. A slit of width 0.20 mm is illuminated with 600 nm light and the screen is 1.0 m away. Find the width of the central bright fringe.
6. A grating has 300 lines per mm. Find the angle of the first-order maximum for 600 nm light.
7. What is the highest order for 500 nm light with a grating of 600 lines per mm?
8. Find the Brewster angle for glass of index 1.6.
9. Plane-polarized light of intensity 100 W/m$^2$ falls on an analyser at $60^\circ$ to the plane of polarization. What intensity is transmitted?
10. Unpolarized light of intensity $I_0$ passes through an ideal polarizer. What is the transmitted intensity?
11. What is the thinnest anti-reflection coating of index 1.25 for light of wavelength 500 nm?
12. In a Michelson interferometer the mirror moves 0.050 mm and 200 fringes pass. Find $\lambda$.

### Level B — Standard

1. Young's slits with $\lambda=550$ nm, $d=0.25$ mm and $D=2.0$ m. Find the fringe width and the position of the 5th bright fringe.
2. Light containing wavelengths 600 nm and 450 nm illuminates a double slit with $d=0.30$ mm and $D=1.5$ m. Find the distance from the centre of the first point at which a bright fringe of one coincides with a bright fringe of the other.
3. A double-slit apparatus giving a fringe width of 3.0 mm in air is immersed in water ($n=1.33$). What is the new fringe width?
4. A thin sheet ($n=1.5$) over one slit shifts the central fringe by 7 fringe widths for $\lambda=600$ nm. Find its thickness.
5. At a point on the double-slit screen the path difference is $\lambda/6$. Find the intensity as a fraction of the maximum.
6. An oil film ($n=1.45$) of thickness 280 nm on water ($n=1.33$) is observed in reflection. Find the visible wavelength that is strongly reflected.
7. An air wedge is formed between two glass plates separated at one end by a wire of diameter 0.050 mm, 10 cm from the contact line. Find the fringe spacing for 600 nm light.
8. Light of wavelength 640 nm falls on a slit of width 0.080 mm; the screen is 1.5 m away. Find the distance from the centre to the first minimum, and the full width of the central maximum.
9. A grating has 4000 lines per cm. Find the angular width of the first-order visible spectrum (400–700 nm), and decide whether second- and third-order spectra overlap.
10. A grating 10 cm wide has 600 lines per mm. Find the smallest wavelength difference it can resolve near 600 nm in second order.
11. A car's headlights are 1.5 m apart. At what maximum distance can the eye (pupil 4.0 mm, $\lambda=550$ nm) resolve them?
12. Find the Brewster angle for light reflected from water ($n=1.33$) and show that the reflected and refracted rays are at right angles.

### Level C — Challenge

1. Use Huygens' principle to derive the law of refraction when light travels from a medium of speed $v_1$ to one of speed $v_2$.
2. Show that the first secondary maximum of single-slit diffraction occurs where $\tan\alpha=\alpha$ and that its relative intensity is about $4.7\%$.
3. A double slit has $d=0.20$ mm and $a=0.040$ mm. Which orders are missing and how many bright fringes lie within the central diffraction maximum?
4. A grating has $d=2.0\ \mu\text{m}$. How many bright spots (including the zeroth) can be seen with light of wavelength 600 nm at normal incidence?
5. In Newton's rings the lens has $R=1.0$ m and $\lambda=589$ nm. Find the radius of the 10th dark ring.
6. In a Michelson interferometer a thin plate (index 1.5) is placed in one arm and the fringes shift by 50 for $\lambda=500$ nm. Find its thickness. Then find how far the mirror must be moved for the sodium doublet fringes (589.0 and 589.6 nm) to go from one disappearance to the next.
7. A He-Ne laser ($\lambda=633$ nm) has a bandwidth $\Delta\lambda=0.002$ nm. Estimate its coherence length.
8. Find the minimum telescope aperture needed to resolve craters 100 m across on the Moon (distance $3.84\times10^8$ m) at $\lambda=550$ nm.

---

## Chapter Summary
- Huygens' principle (wavefronts as envelopes of secondary wavelets) gives $i=r$ and $\sin i/\sin r=v_1/v_2=n_2/n_1$.
- Interference needs coherent sources: $I=4I_1\cos^2(\delta/2)$ with $\delta=2\pi\Delta/\lambda$. Maxima at $\Delta=m\lambda$, minima at $(m+\tfrac12)\lambda$.
- Young's double slit: $\beta=\lambda D/d$; sheet over a slit shifts the pattern by $N=(n-1)t/\lambda$ fringes.
- Thin films: path $2nt\cos r$ plus a half-wave for reflection from a higher-index medium. Quarter-wave coating $t=\lambda/4n_f$. Newton's rings $r_m^2=m\lambda R$.
- Single slit minima $a\sin\theta=m\lambda$; $I=I_0(\sin\alpha/\alpha)^2$; central width $2\lambda D/a$.
- Grating: $d\sin\theta=m\lambda$, resolving power $R=mN$.
- Rayleigh criterion: $\theta_{\min}=1.22\lambda/D$.
- Polarization shows that light is transverse: Malus $I=I_0\cos^2\theta$; unpolarized light drops to half through a polarizer; Brewster $\tan\theta_B=n$.
- Michelson interferometer: $\lambda=2\Delta d/N$; used for the ether experiment and LIGO.

## Formula Sheet

| Quantity | Formula | Notes |
|---|---|---|
| Refraction (wave form) | $\dfrac{\sin i}{\sin r}=\dfrac{v_1}{v_2}$ | |
| Phase and path difference | $\delta=\dfrac{2\pi}\lambda\Delta$ | |
| Two-beam intensity | $I=4I_1\cos^2\dfrac\delta2$ | |
| Young's fringe width | $\beta=\dfrac{\lambda D}d$ | |
| Shift by a sheet | $N=\dfrac{(n-1)t}\lambda$ | |
| Coherence length | $L_c=\dfrac{\lambda^2}{\Delta\lambda}$ | |
| Thin film (one $\pi$ shift) | bright: $2nt=(m+\tfrac12)\lambda$ | dark: $2nt=m\lambda$ |
| Quarter-wave coating | $t=\dfrac{\lambda}{4n_f}$ | |
| Wedge fringe spacing | $s=\dfrac\lambda{2\theta_w}$ | |
| Newton's rings (dark) | $r_m^2=m\lambda R$ | |
| Single-slit minima | $a\sin\theta=m\lambda$ | $m\ne0$ |
| Single-slit intensity | $I=I_0\left(\dfrac{\sin\alpha}\alpha\right)^2$ | $\alpha=\dfrac{\pi a\sin\theta}\lambda$ |
| Central maximum width | $w=\dfrac{2\lambda D}a$ | |
| Grating equation | $d\sin\theta=m\lambda$ | |
| Grating resolving power | $R=\dfrac\lambda{\Delta\lambda}=mN$ | |
| Rayleigh criterion | $\theta_{\min}=1.22\dfrac\lambda D$ | circular aperture |
| Malus' law | $I=I_0\cos^2\theta$ | |
| Brewster's law | $\tan\theta_B=n$ | |
| Michelson | $\Delta d=\dfrac{N\lambda}2$ | |

---

## Answer Key

### Level A
1. $v=2.0\times10^8$ m/s; $\lambda=400$ nm.
2. $\beta=\dfrac{(5.0\times10^{-7})(1.0)}{5.0\times10^{-4}}=1.0\times10^{-3}$ m $=1.0$ mm.
3. $\lambda=\dfrac{\beta d}D=\dfrac{(1.2\times10^{-3})(5.0\times10^{-4})}{1.0}=6.0\times10^{-7}$ m $=600$ nm.
4. $\Delta=\left(2+\tfrac12\right)\lambda=2.5\lambda$.
5. $w=\dfrac{2(6.0\times10^{-7})(1.0)}{2.0\times10^{-4}}=6.0\times10^{-3}$ m $=6.0$ mm.
6. $d=\dfrac1{3.0\times10^5\ \text{m}^{-1}}=3.33\ \mu\text{m}$; $\sin\theta=\dfrac{0.600}{3.33}=0.18$; $\theta=10.4^\circ$.
7. $d=1.67\ \mu\text{m}$; $\dfrac d\lambda=3.3$, so $m_{\max}=3$.
8. $\tan^{-1}1.6=58.0^\circ$.
9. $I=100\cos^260^\circ=25$ W/m$^2$.
10. $I_0/2$.
11. $t=\dfrac{500}{4(1.25)}=100$ nm.
12. $\lambda=\dfrac{2\Delta d}N=\dfrac{2(5.0\times10^{-5})}{200}=5.0\times10^{-7}$ m $=500$ nm.

### Level B
1. $\beta=\dfrac{(5.5\times10^{-7})(2.0)}{2.5\times10^{-4}}=4.4$ mm; $y_5=5\beta=22$ mm.
2. Coincidence when $m(600)=n(450)$, smallest $m=3$, $n=4$, path difference $1800$ nm: $y=\dfrac{\Delta D}d=\dfrac{(1.8\times10^{-6})(1.5)}{3.0\times10^{-4}}=9.0$ mm.
3. $\beta'=3.0/1.33=2.26$ mm.
4. $t=\dfrac{N\lambda}{n-1}=\dfrac{7(6.0\times10^{-7})}{0.5}=8.4\ \mu\text{m}$.
5. $\delta=\dfrac{2\pi}6=60^\circ$; $I=I_{\max}\cos^2 30^\circ=0.75\,I_{\max}$.
6. As Example 7: $2nt=812$ nm, bright at $\lambda=812/1.5=541$ nm (green).
7. $\theta_w=\dfrac{5.0\times10^{-5}}{0.10}=5.0\times10^{-4}$ rad; $s=\dfrac{6.0\times10^{-7}}{2(5.0\times10^{-4})}=0.60$ mm.
8. $y_1=\dfrac{\lambda D}a=\dfrac{(6.4\times10^{-7})(1.5)}{8.0\times10^{-5}}=12$ mm; width $24$ mm.
9. $d=2.5\ \mu\text{m}$: first order violet $\sin\theta=0.16$ ($9.2^\circ$), red $\sin\theta=0.28$ ($16.3^\circ$); width $7.1^\circ$. Second-order red $\sin\theta=0.56$ ($34.1^\circ$) lies beyond third-order violet $\sin\theta=0.48$ ($28.7^\circ$), so second- and third-order spectra overlap.
10. $N=6\times10^4$; $R=mN=1.2\times10^5$; $\Delta\lambda=\dfrac{600}{1.2\times10^5}=0.005$ nm.
11. $\theta_{\min}=\dfrac{1.22(5.5\times10^{-7})}{4.0\times10^{-3}}=1.68\times10^{-4}$ rad; $L=\dfrac{1.5}{1.68\times10^{-4}}=8.9\times10^3$ m $\approx9$ km.
12. $\theta_B=\tan^{-1}1.33=53.1^\circ$; $r=\sin^{-1}\dfrac{\sin53.1^\circ}{1.33}=36.9^\circ$; $\theta_B+r=90^\circ$ ✓.

### Level C
- **C1.** $\sin i/\sin r=v_1/v_2$.
  - Use the wavefront figure: $BC=v_1t$ and $AE=v_2t$.
  - $\sin i=BC/AC$ and $\sin r=AE/AC$.
  - Dividing gives $\sin i/\sin r=v_1/v_2$.
- **C2.** $\tan\alpha=\alpha$; first root $\alpha=1.430\pi$, relative intensity $0.0472\approx4.7\%$.
  - Differentiate $\left(\dfrac{\sin\alpha}\alpha\right)^2$ and set $\dfrac{d}{d\alpha}=0$.
  - This gives $\sin\alpha\,(\alpha\cos\alpha-\sin\alpha)=0$.
  - The roots of $\sin\alpha=0$ are the minima, so the maxima satisfy $\tan\alpha=\alpha$.
  - At the first root, $\left(\dfrac{\sin\alpha}\alpha\right)^2=0.0472$.
- **C3.** Orders $\pm5,\pm10,\dots$ are missing; 9 fringes in the central maximum.
  - $d/a=5$.
  - The central diffraction maximum contains orders $0,\pm1,\pm2,\pm3,\pm4$.
- **C4.** 7 spots (orders $0,\pm1,\pm2,\pm3$).
  - $m\le\dfrac d\lambda=3.33$.
- **C5.** $r_{10}=2.4$ mm.
  - $r_{10}=\sqrt{10\lambda R}=\sqrt{10(5.89\times10^{-7})(1.0)}=2.43\times10^{-3}$ m.
- **C6.** $t=25\ \mu\text{m}$; doublet: $\Delta d=0.29$ mm.
  - $N=\dfrac{2(n-1)t}\lambda$, so $t=\dfrac{N\lambda}{2(n-1)}=\dfrac{50(5.0\times10^{-7})}{2(0.5)}=25\ \mu\text{m}$.
  - Doublet: $\Delta d=\dfrac{\lambda^2}{2\Delta\lambda}=\dfrac{(589.3\times10^{-9})^2}{2(0.6\times10^{-9})}=2.9\times10^{-4}$ m.
- **C7.** $L_c=0.20$ m.
  - $L_c=\dfrac{\lambda^2}{\Delta\lambda}=\dfrac{(633\times10^{-9})^2}{2\times10^{-12}}=0.20$ m.
- **C8.** $D=2.6$ m.
  - $\theta=\dfrac{100}{3.84\times10^8}=2.6\times10^{-7}$ rad.
  - $D=\dfrac{1.22(5.5\times10^{-7})}{2.6\times10^{-7}}=2.6$ m.
