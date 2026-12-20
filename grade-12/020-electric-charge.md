# Chapter 20 — Electric Charge and Coulomb's Law
*Grade 12*

## Learning Goals
By the end of this chapter you will be able to:
- Describe electric charge as a fundamental property of matter, state the two kinds of charge and the rule for forces between them.
- Explain **quantization** of charge ($q=ne$) and the **conservation** of charge, and use both to analyse charge transfer and sharing.
- Distinguish conductors, insulators, semiconductors and electrolytes in terms of mobile charge carriers.
- Explain charging by friction, conduction and induction, and the attraction of neutral objects by polarization.
- State and apply **Coulomb's law** in scalar and vector form, including the role of $\varepsilon_0$ and of the medium.
- Use the **principle of superposition** to find the net force on a charge from several others, in one and two dimensions.
- Define linear, surface and volume charge densities and use integration to find forces due to continuous distributions.
- Compare the electric and gravitational forces quantitatively, and solve equilibrium and small-oscillation problems involving Coulomb forces.

## Key Terms
**electric charge**, **positive / negative charge**, **elementary charge** $e$, **quantization**, **conservation of charge**, **conductor**, **insulator**, **semiconductor**, **charging by friction / conduction / induction**, **polarization**, **grounding**, **electroscope**, **Coulomb's law**, **permittivity of free space** $\varepsilon_0$, **Coulomb constant** $k$, **superposition principle**, **point charge**, **linear / surface / volume charge density**, **relative permittivity** $\varepsilon_r$.

---

## 1. What Is Electric Charge?

Rub a plastic ruler on dry hair on a cold day, and it picks up bits of paper. Pull a woollen jumper over your head in the dark and you may see tiny sparks. These everyday effects were known to the ancient Greeks, who noticed that amber (Greek *elektron*) rubbed with fur attracts feathers. Only in the 1700s did experimenters such as Charles du Fay and Benjamin Franklin sort out the essential facts, which we now state as a handful of experimental rules.

**Rule 1 — There are two kinds of charge.** If you rub a glass rod with silk, and hang the rod from a thread, a second glass rod rubbed the same way is *repelled* by it. A plastic rod rubbed with fur, however, is *attracted* to the glass rod. By Franklin's convention the charge on the glass (rubbed with silk) is called **positive**, and the charge on the plastic (rubbed with fur) is called **negative**. Nothing deeper is meant by the names; they only record that the two kinds cancel when combined.

**Rule 2 — Like charges repel, unlike charges attract.**

**Rule 3 — Charge is carried by matter.** Atoms contain a tiny, massive, positively charged nucleus (protons and neutrons) surrounded by a cloud of light, negatively charged electrons. A **proton** has charge $+e$, an **electron** has charge $-e$, and a **neutron** has no charge. A neutral atom has equal numbers of protons and electrons.

**Rule 4 — Only electrons move (in solids).** In everyday charging, the nuclei are locked in place inside the solid. What gets transferred is electrons: a body with an excess of electrons is negatively charged; a body with a deficit of electrons is positively charged. "Charging a rod positively" really means *removing* electrons from it.

> Physical insight: net charge is a *tiny* imbalance on top of a huge neutral background. A copper cent contains about $10^{23}$ electrons and an equal number of protons. Even a violent static spark involves less than one part in $10^{10}$ of them.

The SI unit of charge is the **coulomb (C)**. It is defined through current: one coulomb is the charge that flows past a point in one second when the current is one ampere ($1\ \text{C}=1\ \text{A·s}$). Because the coulomb is a large unit, static-electricity problems use

$$1\ \mu\text{C}=10^{-6}\ \text{C},\qquad 1\ \text{nC}=10^{-9}\ \text{C},\qquad 1\ \text{pC}=10^{-12}\ \text{C}.$$

---

## 2. Quantization of Charge

Millikan's oil-drop experiment (1909) showed that the charge on any isolated body is always an integer multiple of a smallest unit, the **elementary charge**:

$$q=\pm ne,\qquad n=0,1,2,\dots,\qquad e=1.602\times10^{-19}\ \text{C}.$$

This property is called **quantization of charge**. It means that a charge of $3.2\times10^{-19}$ C can exist (it is $2e$) but a charge of $2.4\times10^{-19}$ C cannot (it is $1.5e$).

Why do we not notice the graininess? Because $e$ is minuscule. A charge of $1\ \mu\text{C}$ corresponds to

$$n=\frac{q}{e}=\frac{1\times10^{-6}\ \text{C}}{1.602\times10^{-19}\ \text{C}}=6.24\times10^{12}\ \text{electrons},$$

so the discrete steps are far too fine to see in ordinary measurements, just as the discreteness of water molecules is invisible in a glass of water.

**Quarks.** Protons and neutrons are made of quarks carrying charges of $\pm\tfrac13e$ and $\pm\tfrac23e$ (an up quark has $+\tfrac23e$, a down quark $-\tfrac13e$; a proton is uud, a neutron is udd). Quarks are never found isolated, so *free* charges are always integer multiples of $e$.

| Particle | Charge | Mass (kg) |
|---|---|---|
| electron | $-e=-1.602\times10^{-19}$ C | $9.109\times10^{-31}$ |
| proton | $+e$ | $1.673\times10^{-27}$ |
| neutron | $0$ | $1.675\times10^{-27}$ |

---

## 3. Conservation of Charge

**Law.** In an isolated system the algebraic sum of all charges is constant. Charge is never created or destroyed; it is only transferred from one body to another, or created in equal and opposite pairs.

Examples:
- When you rub glass with silk, the glass loses electrons and the silk gains exactly the same number. The glass has $+Q$, the silk $-Q$; the total stays zero.
- **Pair production**: a high-energy photon near a nucleus can become an electron ($-e$) and a positron ($+e$). The net charge before (zero) and after ($-e+e=0$) is the same.
- **Beta decay**: a neutron ($0$) becomes a proton ($+e$), an electron ($-e$) and an antineutrino ($0$). Charge is conserved: $0=+e-e+0$.

Conservation is a bookkeeping law with no known exception, and in a deep sense it is tied to a symmetry of nature (gauge invariance), as you will see in more advanced courses.

**Charge sharing.** When two identical conducting spheres carrying charges $q_1$ and $q_2$ touch and are separated, the total $q_1+q_2$ is conserved and, by symmetry, divides equally:

$$q_1'=q_2'=\frac{q_1+q_2}{2}.$$

(If the spheres are not identical the charge divides in proportion to their capacitances — for spheres, to their radii; see [Chapter 24](024-capacitors.md).)

---

## 4. Conductors and Insulators

Materials differ enormously in how freely charge can move through them.

- **Conductors** (metals, graphite, salt water, the human body): contain **mobile charge carriers**. In a metal, each atom gives up one or more outer electrons to a "sea" of free electrons that wanders through the fixed lattice of positive ions. Charge placed on a conductor spreads over it quickly.
- **Insulators** (glass, plastic, rubber, dry wood, air, pure water): electrons are bound to their atoms. Charge placed on one spot stays there, which is why a rubbed rod charges only where it was rubbed.
- **Semiconductors** (silicon, germanium): carriers are few at low temperature, but their number can be controlled by temperature, light and **doping** with impurities. They are the basis of all modern electronics.
- **Electrolytes and plasmas**: carriers are positive and negative **ions** that move through the liquid or gas.

The distinction is one of degree: the resistivity of copper is about $10^{-8}\ \Omega\text{·m}$, while that of glass is about $10^{12}\ \Omega\text{·m}$ — a ratio of $10^{20}$. Details are in [Chapter 25](025-current-electricity.md).

**Grounding.** The Earth is a gigantic conductor that can supply or accept an essentially unlimited number of electrons. Connecting a body to the ground by a conducting path (a wire, a finger) lets its net charge flow away, so its charge becomes zero (or is determined by nearby charges, as in induction).

---

## 5. Ways of Charging

### 5.1 Charging by friction
Rubbing two different insulators together transfers electrons from one to the other. The direction depends on the materials; the **triboelectric series** ranks them. Glass and fur tend to lose electrons (become positive), while amber, rubber, polyester and PVC tend to gain them (become negative). The microscopic mechanism is complicated (it involves surface contact and bond-breaking), but the *result* — equal and opposite charges on the two bodies — follows from conservation.

### 5.2 Charging by conduction (contact)
Touching a charged body to a neutral conductor lets charge flow to it. The two end up with charge of the **same sign**. A charged metal ball touched to an identical neutral ball shares its charge equally ($q\to q/2$ each).

### 5.3 Charging by induction
A body can be charged **without touching it**, and without the charging body losing any charge:

![Charging a sphere by induction](assets/ch020-induction.svg)

1. A negatively charged rod is brought near (not touching) an isolated neutral conducting sphere. The free electrons in the sphere are repelled to the far side, leaving the near side positive. The sphere as a whole is still neutral.
2. While the rod is held in place, the sphere is connected to the ground. Electrons are repelled further, flowing from the sphere to the Earth.
3. The ground connection is removed *first*, and then the rod. The sphere is left with a net positive charge, spread over its surface.

The result has the sign **opposite** to the inducing rod. In the same way, a positive rod would pull electrons up from the ground and leave the sphere negative.

### 5.4 Polarization: why neutral things are attracted
A charged comb attracts neutral bits of paper. In a *conductor* the free charges separate (as in step 1 above). In an *insulator* the electron cloud of each atom or molecule is only slightly shifted, or polar molecules turn partly into alignment, so one face of the object acquires a small net charge of one sign and the opposite face the other. The face nearer the comb carries the *opposite* charge. Since force falls with distance, the attraction to the near face exceeds the repulsion from the far face, so there is a net attraction. This is **polarization**, and it is explored further in the dielectrics section of [Chapter 24](024-capacitors.md).

### 5.5 The gold-leaf electroscope
A metal rod ends in two thin gold leaves inside a glass case. Charge on the knob spreads along the rod to the leaves, which carry the same sign and repel, spreading apart. The leaf divergence indicates (roughly) the magnitude of charge. To find the **sign** of an unknown charge, first charge the electroscope with a known sign; then a charge of the *same* sign brought near the knob drives more electrons toward the leaves and increases the divergence, while opposite charge decreases it. Note that *attraction* alone is not a proof of charge (a neutral object is also attracted); only *repulsion* proves charge of the same sign.

---

## 6. Coulomb's Law

### 6.1 The experimental result
In 1785 Charles-Augustin de Coulomb used a **torsion balance** to measure the force between small charged spheres. A light rod hung from a fine fibre carried a charged ball at one end; a second fixed charged ball was placed near it, and the twist of the fibre measured the force. He found:

1. The force acts along the line joining the two charges.
2. Its magnitude is proportional to the product of the charges: $F\propto q_1q_2$.
3. It is inversely proportional to the square of the separation: $F\propto 1/r^2$.

Combining these,

$$\boxed{F=k\frac{\lvert q_1q_2\rvert}{r^2}},\qquad k=\frac{1}{4\pi\varepsilon_0}=8.99\times10^{9}\ \text{N·m²/C²}\ (\approx 9\times10^9).$$

The constant $\varepsilon_0=8.85\times10^{-12}\ \text{C²/(N·m²)}$ is the **permittivity of free space**. The factor $4\pi$ is deliberately put into $k$ so that later laws (Gauss's law, Maxwell's equations) take a simpler form: it "uses up" the $4\pi$ from the surface area of a sphere.

![Coulomb forces between like and unlike charges](assets/ch020-coulomb-forces.svg)

### 6.2 What the law says (and does not say)
- **Newton's third law holds**: the force on $q_1$ due to $q_2$ and the force on $q_2$ due to $q_1$ are equal in magnitude and opposite in direction.
- The law is stated for **point charges** — bodies whose size is much smaller than their separation. It also holds *exactly* for two **uniformly charged spheres** (or spheres whose charge distribution has spherical symmetry) when $r$ is the distance between their centres, by the shell theorem of [Chapter 22](022-gauss-law.md).
- Forces are **vectors**. The magnitude formula gives only the size; the direction is repulsive for like charges and attractive for unlike ones.

![Force versus separation](assets/ch020-inverse-square.svg)

### 6.3 Vector form
Let $\vec r_1$ and $\vec r_2$ be the position vectors of charges $q_1$ and $q_2$. The force on $q_2$ due to $q_1$ is

$$\vec F_{12}=k\frac{q_1q_2}{r^2}\,\hat r,\qquad \vec r=\vec r_2-\vec r_1,\quad r=\lvert\vec r\rvert,\quad \hat r=\frac{\vec r}{r}.$$

Here $\hat r$ points *from* $q_1$ *toward* $q_2$. If $q_1q_2>0$ (like charges), the force on $q_2$ is along $+\hat r$, directly away from $q_1$ (repulsion). If $q_1q_2<0$ the force points toward $q_1$ (attraction). By Newton's third law, $\vec F_{21}=-\vec F_{12}$. The sign of the product therefore carries the direction automatically — a good habit is to compute magnitudes and fix directions by the rule "like repel, unlike attract", then resolve into components.

### 6.4 Coulomb's law in a medium
In a material such as oil or water the force between the same charges is *reduced* by the **relative permittivity** (dielectric constant) $\varepsilon_r=\kappa$:

$$F_{\text{medium}}=\frac{1}{4\pi\varepsilon_0\varepsilon_r}\frac{\lvert q_1q_2\rvert}{r^2}=\frac{F_{\text{vacuum}}}{\varepsilon_r}.$$

The reduction occurs because the molecules of the medium polarize and partly screen the charges (Chapter 24). For air $\varepsilon_r\approx1.0006$, so we use the vacuum value; for water $\varepsilon_r\approx80$, which is why salts dissolve: the attraction between $\text{Na}^+$ and $\text{Cl}^-$ ions falls to 1/80 of its vacuum value.

### 6.5 Size of the Coulomb force
Two $1\ \text{C}$ charges $1\ \text{m}$ apart would exert $9\times10^9$ N on each other — about the weight of a million tonnes. This shows that a coulomb is a *huge* amount of charge for static situations; and that matter is held together by enormous electric forces, with only tiny imbalances possible.

---

## 7. The Superposition Principle

Experiment shows that the force between two charges is not changed by the presence of other charges. Hence the **net force on a charge $q$ due to several others is the vector sum of the individual Coulomb forces**:

$$\vec F_{\text{net}}=\sum_{i}\vec F_i=\sum_i k\frac{q\,q_i}{r_i^2}\,\hat r_i.$$

This is the **principle of superposition**. It is a property of the electric force (and, as we will see, of the field), and it fails only at the extreme field strengths of quantum electrodynamics.

**Procedure for superposition problems.**
1. Sketch the charges and mark the charge on which the force is required.
2. For each other charge compute the **magnitude** $kq q_i/r_i^2$ and draw the force vector (away for like, toward for unlike).
3. Choose axes and resolve each force into components.
4. Add the components, then recombine: $F=\sqrt{F_x^2+F_y^2}$ and $\tan\theta=F_y/F_x$.
5. Use symmetry to cancel components wherever possible.

![Superposition of two forces at a test charge](assets/ch020-superposition.svg)

---

## 8. Continuous Charge Distributions

When a body carries a very large number of charges spread over its extent, we describe it by a **charge density**:

| Distribution | Symbol | Definition | Unit |
|---|---|---|---|
| line (wire, rod, ring) | $\lambda$ | $\lambda=\dfrac{dq}{d\ell}$ | C/m |
| surface (plate, sphere surface) | $\sigma$ | $\sigma=\dfrac{dq}{dA}$ | C/m² |
| volume (charged ball) | $\rho$ | $\rho=\dfrac{dq}{dV}$ | C/m³ |

For **uniform** distributions, $\lambda=Q/L$, $\sigma=Q/A$, $\rho=Q/V$. For non-uniform ones the total charge is found by integration, e.g. $Q=\int\lambda\,d\ell$ along the line or $Q=\int\rho\,dV$ through the volume.

**Method for the force from a continuous distribution.**
1. Divide the distribution into small elements $dq$ (using $dq=\lambda\,dx$, etc.) that can be treated as point charges.
2. Write the force $d\vec F$ on the test charge due to $dq$.
3. Use symmetry to eliminate cancelling components.
4. Integrate the surviving components over the distribution.

*Force on a point charge on the axis of a rod.* A rod of length $L$ and total charge $Q$ (uniform, $\lambda=Q/L$) lies along the $x$-axis from $x=d$ to $x=d+L$. A point charge $q$ sits at the origin. An element $dx$ at position $x$ has charge $dq=\lambda\,dx$ and exerts a force of magnitude $dF=kq\lambda\,dx/x^2$, all along the same line. Integrating,

$$F=kq\lambda\int_{d}^{d+L}\frac{dx}{x^2}=kq\lambda\left[-\frac1x\right]_d^{d+L}=kq\lambda\left(\frac1d-\frac1{d+L}\right)=\frac{kqQ}{d(d+L)}.$$

Check: for $L\ll d$ this becomes $kqQ/d^2$, the point-charge result — as it must.

---

## 9. Electric Force versus Gravitational Force

Newton's law of gravitation, $F_g=Gm_1m_2/r^2$, has exactly the same inverse-square form as Coulomb's law. The two forces differ in fundamental ways:

| | Gravity | Electricity |
|---|---|---|
| Source | mass | charge |
| Sign | always attractive | attractive or repulsive |
| Constant | $G=6.67\times10^{-11}$ N·m²/kg² | $k=8.99\times10^{9}$ N·m²/C² |
| Shielding | cannot be shielded | can be screened by conductors, dielectrics |
| Relative strength | extremely weak | extremely strong |

**Hydrogen atom comparison.** For the electron and proton at the Bohr radius $r=5.29\times10^{-11}$ m,

$$\frac{F_e}{F_g}=\frac{ke^2}{Gm_em_p}=\frac{(8.99\times10^9)(1.602\times10^{-19})^2}{(6.674\times10^{-11})(9.109\times10^{-31})(1.673\times10^{-27})}\approx2.3\times10^{39}.$$

The distance cancels, since both laws fall as $1/r^2$. Gravity dominates the Universe on large scales only because large bodies are *electrically neutral*: positive and negative charges cancel almost perfectly, whereas masses always add.

---

## Worked Examples

### Example 1 — Counting electrons

**Given:**
- Charge on the balloon: $q = -2.4\ \mu\text{C}$
- $e = 1.602\times10^{-19}$ C, $m_e = 9.109\times10^{-31}$ kg

**Find:**
- the number of excess electrons
- the mass added

**Solution:**

**Step 1 — Number of electrons.** Charge is quantized, so divide the magnitude by $e$.

$$n=\frac{\lvert q\rvert}{e}$$

$$n=\frac{2.4\times10^{-6}\ \text{C}}{1.602\times10^{-19}\ \text{C}}=1.5\times10^{13}$$

**Step 2 — Mass added.** Each excess electron contributes $m_e$.

$$\Delta m=nm_e=(1.5\times10^{13})(9.109\times10^{-31}\ \text{kg})=1.4\times10^{-17}\ \text{kg}$$

**Check:** a huge number of electrons, but a negligible mass. The charge is detectable; the mass is not. ✓

**Answer:** $n=1.5\times10^{13}$ electrons; $\Delta m=1.4\times10^{-17}$ kg.

### Example 2 — Basic Coulomb force

**Given:**
- $q_1=+2.0\ \mu\text{C}$, $q_2=+2.0\ \mu\text{C}$
- $r=3.0\ \text{cm}=0.030$ m

**Find:** the force on each charge.

**Solution:**

**Step 1 — Apply Coulomb's law.** Use magnitudes, then decide direction from the signs.

$$F=\frac{kq_1q_2}{r^2}$$

$$F=\frac{(8.99\times10^9\ \text{N·m²/C²})(2.0\times10^{-6}\ \text{C})^2}{(0.030\ \text{m})^2}$$

$$F=\frac{3.60\times10^{-2}}{9.0\times10^{-4}}\ \text{N}=40\ \text{N}$$

**Step 2 — Direction.** Both charges are positive, so the force is repulsive: 40 N on each, directed away from the other charge.

**Check:** 40 N is the weight of a 4 kg mass. That is a big force from microcoulomb charges at 3 cm, but consistent with the huge value of $k$. ✓

**Answer:** $F=40$ N on each, repulsive.

### Example 3 — The hydrogen atom

**Given:**
- Separation: $r=5.29\times10^{-11}$ m
- $e=1.602\times10^{-19}$ C, $m_e=9.109\times10^{-31}$ kg, $m_p=1.673\times10^{-27}$ kg

**Find:**
- the electric force
- the gravitational force

**Solution:**

**Step 1 — Electric force.**

$$F_e=\frac{ke^2}{r^2}=\frac{(8.99\times10^9)(1.602\times10^{-19})^2}{(5.29\times10^{-11})^2}$$

$$F_e=\frac{2.307\times10^{-28}}{2.798\times10^{-21}}\ \text{N}=8.24\times10^{-8}\ \text{N}$$

**Step 2 — Gravitational force.**

$$F_g=\frac{Gm_em_p}{r^2}=\frac{(6.674\times10^{-11})(9.109\times10^{-31})(1.673\times10^{-27})}{(5.29\times10^{-11})^2}$$

$$F_g=3.63\times10^{-47}\ \text{N}$$

**Step 3 — Ratio.**

$$\frac{F_e}{F_g}=2.27\times10^{39}$$

**Check:** agrees with the distance-independent value in Section 9. Gravity is completely negligible in atoms. ✓

**Answer:** $F_e=8.24\times10^{-8}$ N, $F_g=3.63\times10^{-47}$ N, $F_e/F_g=2.27\times10^{39}$.

### Example 4 — Superposition in two dimensions

**Given:**
- $A$: $+2.0\ \mu\text{C}$ at $(0,0)$
- $B$: $-2.0\ \mu\text{C}$ at $(0.30\ \text{m},0)$
- Test charge $q=+1.0\ \mu\text{C}$ at $P=(0.15\ \text{m},0.20\ \text{m})$

**Find:** the net force on $q$.

**Solution:**

**Step 1 — Distances.** $P$ is equally far from $A$ and $B$.

$$r_A=r_B=\sqrt{0.15^2+0.20^2}\ \text{m}=0.25\ \text{m}$$

**Step 2 — Magnitude of each force.**

$$F=\frac{(8.99\times10^9)(2.0\times10^{-6})(1.0\times10^{-6})}{(0.25)^2}\ \text{N}=0.288\ \text{N}$$

**Step 3 — Force from $A$.** $A$ repels $q$, along the direction from $A$ to $P$, with $\cos\theta=0.15/0.25=0.60$ and $\sin\theta=0.20/0.25=0.80$.

$$\vec F_A=0.288(0.60,\,0.80)\ \text{N}=(0.173,\,0.230)\ \text{N}$$

**Step 4 — Force from $B$.** $B$ attracts $q$, toward $B$, i.e. along $(+0.15,-0.20)/0.25$.

$$\vec F_B=0.288(0.60,\,-0.80)\ \text{N}=(0.173,\,-0.230)\ \text{N}$$

**Step 5 — Add the vectors.**

$$\vec F_{\text{net}}=(0.345\ \text{N})\,\hat x$$

**Check:** the $y$-components cancel by symmetry; the force points along $+x$, from the positive toward the negative charge, as one expects. ✓

**Answer:** $\vec F_{\text{net}}=0.345$ N along $+x$.

### Example 5 — Three charges in a line

**Given:**
- $+4.0\ \mu\text{C}$ at $x=0$
- $+1.0\ \mu\text{C}$ at $x=0.30$ m
- $-2.0\ \mu\text{C}$ at $x=0.10$ m

**Find:** the net force on the $-2.0\ \mu\text{C}$ charge.

**Solution:**

**Step 1 — Force from the $+4.0\ \mu\text{C}$ charge.** Here $r=0.10$ m and the force is attractive, toward $-x$.

$$F_1=\frac{(8.99\times10^9)(4.0\times10^{-6})(2.0\times10^{-6})}{(0.10)^2}\ \text{N}=7.19\ \text{N}$$

**Step 2 — Force from the $+1.0\ \mu\text{C}$ charge.** Here $r=0.20$ m and the force is attractive, toward $+x$.

$$F_2=\frac{(8.99\times10^9)(1.0\times10^{-6})(2.0\times10^{-6})}{(0.20)^2}\ \text{N}=0.45\ \text{N}$$

**Step 3 — Combine.** The forces oppose, so subtract.

$$F_{\text{net}}=7.19-0.45=6.74\ \text{N}$$

**Answer:** $F_{\text{net}}=6.74$ N toward $-x$.

### Example 6 — Equilibrium of a third charge

**Given:** fixed charges $+q$ and $+4q$ a distance $d$ apart.

**Find:**
- where a third charge must be placed so that all three are in equilibrium
- the value of that charge

**Solution:**

**Step 1 — Position.** The third charge must lie between the two (any outside point would see both forces in the same direction). Let it be a distance $x$ from $+q$ and set the two forces on it equal.

$$\frac{kq\,q_3}{x^2}=\frac{k(4q)q_3}{(d-x)^2}$$

$$d-x=2x\ \Rightarrow\ x=\frac d3$$

**Step 2 — Charge.** The charge $+q$ is repelled by $+4q$ with force $k\,q(4q)/d^2$, pointing away from $+4q$. To stay in equilibrium it must be pulled toward $+4q$ by $q_3$, so $q_3$ is negative.

$$\frac{kq\lvert q_3\rvert}{(d/3)^2}=\frac{4kq^2}{d^2}$$

$$\lvert q_3\rvert=\frac{4q}{9}$$

**Check on the $+4q$ charge:** it is repelled by $+q$ with $4kq^2/d^2$ and attracted by $q_3$ (at distance $2d/3$) with

$$\frac{k(4q)(4q/9)}{(2d/3)^2}=\frac{4kq^2}{d^2}$$

The forces balance. ✓ (The equilibrium is *unstable*: Earnshaw's theorem forbids a stable static arrangement of point charges under Coulomb forces alone.)

**Answer:** $q_3=-\tfrac49 q$, placed at $d/3$ from $+q$.

### Example 7 — Two charged pith balls

**Given:**
- Two identical spheres, $m=1.0$ g each, on threads $L=1.0$ m from the same point
- Each carries $q=20$ nC

**Find:** the separation $x$.

**Solution:**

**Step 1 — Equilibrium of one sphere.** With $\theta$ the thread angle to the vertical:

$$T\cos\theta=mg,\qquad T\sin\theta=F_e$$

$$\tan\theta=\frac{F_e}{mg}$$

**Step 2 — Geometry and small angles.** The separation is $x=2L\sin\theta$ and $F_e=kq^2/x^2$. For small $\theta$, $\tan\theta\approx\sin\theta=x/2L$.

$$\frac{x}{2L}=\frac{kq^2}{mg\,x^2}$$

**Step 3 — Solve for $x$.**

$$x^3=\frac{2kq^2L}{mg}=\frac{2(8.99\times10^9)(20\times10^{-9})^2(1.0)}{(1.0\times10^{-3})(9.8)}\ \text{m}^3$$

$$x^3=7.34\times10^{-4}\ \text{m}^3$$

$$x=0.090\ \text{m}$$

**Check:** $\theta=\arcsin(0.045)\approx2.6^\circ$, so the small-angle approximation is justified. ✓

**Answer:** $x=0.090$ m.

### Example 8 — Charge sharing between spheres (conservation)

**Given:**
- Two identical conducting spheres with $+7.0\ \mu\text{C}$ and $-3.0\ \mu\text{C}$
- Centre separation $0.30$ m

**Find:** the force before, and after they are touched and returned to the same separation.

**Solution:**

**Step 1 — Before touching.**

$$F=\frac{(8.99\times10^9)(7.0\times10^{-6})(3.0\times10^{-6})}{(0.30)^2}\ \text{N}=2.1\ \text{N}\ \text{(attractive)}$$

**Step 2 — Charge after touching.** Total charge is conserved and shared equally by identical spheres.

$$q_{\text{total}}=+4.0\ \mu\text{C}\ \Rightarrow\ q'=+2.0\ \mu\text{C}\ \text{each}$$

**Step 3 — After touching.**

$$F'=\frac{(8.99\times10^9)(2.0\times10^{-6})^2}{(0.30)^2}\ \text{N}=0.40\ \text{N}\ \text{(repulsive)}$$

**Check:** the force changed from attractive to repulsive, and shrank, because the product of charges fell from $21$ to $4$ ($\mu\text{C}^2$). ✓

**Answer:** $F=2.1$ N attractive before; $F'=0.40$ N repulsive after.

### Example 9 — Calculus: force from a charged rod

**Given:**
- Rod: $L=0.40$ m, uniform $Q=+6.0\ \mu\text{C}$
- Point charge $q=+2.0$ nC on the line of the rod, $d=0.10$ m from its nearer end

**Find:** the force on $q$.

**Solution:**

**Step 1 — Use the integral result of Section 8.**

$$F=\frac{kqQ}{d(d+L)}$$

**Step 2 — Substitute.**

$$F=\frac{(8.99\times10^9)(2.0\times10^{-9})(6.0\times10^{-6})}{(0.10)(0.50)}\ \text{N}=2.2\times10^{-3}\ \text{N}$$

The force is directed away from the rod.

**Check:** if all the charge were at the near end the force would be $kqQ/d^2=1.1\times10^{-2}$ N; at the far end $kqQ/(d+L)^2=4.3\times10^{-4}$ N. Our answer lies between them. ✓

**Answer:** $F=2.2\times10^{-3}$ N, directed away from the rod.

### Example 10 — Force on the axis of a ring; small oscillations

**Given:**
- Ring of radius $R$ with uniform charge $Q$
- Point charge $q$ on the axis at distance $z$ from the centre

**Find:**
- the force on $q$
- the period of small axial oscillations of a charge $-q$ (mass $m$)

**Solution:**

**Step 1 — Force from one element.** An element $dQ$ is at distance $\sqrt{R^2+z^2}$ from the point.

$$dF=\frac{kq\,dQ}{R^2+z^2}$$

**Step 2 — Use symmetry.** Radial components cancel in pairs; the axial component carries the factor $\cos\alpha=z/\sqrt{R^2+z^2}$. Summing over the ring ($\int dQ=Q$):

$$F_z=\frac{kqQ\,z}{(R^2+z^2)^{3/2}}$$

**Step 3 — Small displacement of $-q$.** For $z\ll R$, $(R^2+z^2)^{3/2}\approx R^3$ and the force is attractive toward the centre.

$$F_z\approx-\frac{kqQ}{R^3}z$$

**Step 4 — Oscillation.** This is a Hooke's-law force with $K=kqQ/R^3$.

$$\omega=\sqrt{\frac{kqQ}{mR^3}}$$

$$T=2\pi\sqrt{\frac{mR^3}{kqQ}}$$

**Check (numerical):** take $R=0.10$ m, $Q=5.0\ \mu\text{C}$, $q=2.0$ nC, $m=1.0\times10^{-6}$ kg.

$$\omega=\sqrt{\frac{(8.99\times10^9)(5.0\times10^{-6})(2.0\times10^{-9})}{(1.0\times10^{-6})(10^{-3})}}=\sqrt{8.99\times10^{4}}\ \text{s}^{-1}=300\ \text{rad/s}$$

$$T=\frac{2\pi}{\omega}=21\ \text{ms}\ \checkmark$$

**Answer:** $F_z=\dfrac{kqQz}{(R^2+z^2)^{3/2}}$; $T=2\pi\sqrt{\dfrac{mR^3}{kqQ}}$.

### Example 11 — Which split maximizes the force?

**Given:**
- Total charge $Q$ divided as $q$ and $Q-q$
- Fixed separation $r$
- Numerical case: $Q=10\ \mu\text{C}$, $r=1.0$ m

**Find:** $q$ for maximum repulsion, and the maximum force.

**Solution:**

**Step 1 — Force as a function of $q$.**

$$F(q)=\frac{k\,q(Q-q)}{r^2}$$

**Step 2 — Maximize.**

$$\frac{dF}{dq}=\frac{k}{r^2}(Q-2q)=0\ \Rightarrow\ q=\frac Q2$$

The second derivative $-2k/r^2<0$ confirms a maximum.

**Step 3 — Maximum force.**

$$F_{\max}=\frac{kQ^2}{4r^2}=\frac{(8.99\times10^9)(10\times10^{-6})^2}{4(1.0)^2}\ \text{N}=0.22\ \text{N}$$

**Check:** equal sharing gives the largest product for a fixed sum (the AM–GM inequality). ✓

**Answer:** $q=Q/2$; $F_{\max}=0.22$ N.

### Example 12 — Droplets merging

**Given:** $n$ identical spherical droplets, each of radius $r$ and charge $q$, merge into one drop; $n=1000$.

**Find:** the surface charge density ratio $\sigma'/\sigma$.

**Solution:**

**Step 1 — Conserve charge.**

$$Q=nq$$

**Step 2 — Conserve volume.**

$$\tfrac43\pi R^3=n\tfrac43\pi r^3\ \Rightarrow\ R=n^{1/3}r$$

**Step 3 — Ratio of surface charge densities.**

$$\frac{\sigma'}{\sigma}=\frac{Q/4\pi R^2}{q/4\pi r^2}=\frac{n}{n^{2/3}}=n^{1/3}=10$$

**Check:** the surface area fell by a factor of $n^{1/3}$ relative to the total charge, so the density rises tenfold. ✓

**Answer:** $\sigma'/\sigma=n^{1/3}=10$.

---

## Common Mistakes
- **Using $F=kq_1q_2/r^2$ with signs and then misreading the sign as direction.** A negative result means attraction, not a force "in the negative $x$ direction". Decide direction by the physical picture.
- **Using centimetres, microcoulombs or nanocoulombs without converting** to metres and coulombs.
- **Forgetting that force is a vector** and adding magnitudes of forces that point in different directions.
- **Assuming the force on $q_1$ is bigger when $q_1$ is the larger charge.** Newton's third law: the forces are always equal in magnitude.
- **Measuring $r$ to the wrong place** — it is the distance between the charges (centres of spheres), not the gap between surfaces.
- **Treating induced charge as transferred charge.** In induction the rod loses nothing; the sphere gets charge from the ground, with sign opposite to the rod.
- **Saying "attraction proves the object is charged".** A neutral object is attracted by polarization; only repulsion proves charge.
- **Thinking a coulomb is a typical static charge.** Static charges are in the nC–μC range.
- **Assuming all charge shared equally.** Equal sharing holds only for identical conductors; otherwise charge divides in proportion to capacitance.
- **Using Coulomb's law for non-point charges as if $r$ were unambiguous** — for extended bodies you must integrate, unless the distribution is spherical.

---

## Practice Sets

### Level A — Basic
1. A rod has $5.0\times10^{13}$ excess electrons. What is its charge?
2. How many excess electrons are on a body with charge $-3.2\ \mu\text{C}$?
3. Find the force between charges of $3.0\ \mu\text{C}$ and $5.0\ \mu\text{C}$ separated by $0.30$ m in air.
4. The force between two point charges is $F$. Find the new force if (a) the distance is tripled; (b) the distance is halved and one charge is tripled.
5. Two equal charges $0.10$ m apart repel with a force of $0.90$ N. Find the charge on each.
6. A glass rod loses $2.0\times10^{10}$ electrons when rubbed with silk. What are the charges on the rod and on the silk?
7. Spheres of identical size carry $+6.0\ \mu\text{C}$ and $-2.0\ \mu\text{C}$. They are touched together and separated. Find the final charge on each.
8. A $-1.0\ \mu\text{C}$ charge is at $x=0.10$ m between fixed charges $+2.0\ \mu\text{C}$ at $x=0$ and $+2.0\ \mu\text{C}$ at $x=0.40$ m. Find the net force on it.
9. Show that the ratio of the electric to the gravitational force between two protons is independent of their separation and evaluate it.
10. Explain why a charged comb attracts small neutral pieces of paper.
11. A thin spherical shell of radius $0.10$ m carries $2.0\ \mu\text{C}$ uniformly. Find the surface charge density.
12. A $0.50$ m rod carries $4.0\ \mu\text{C}$ uniformly. Find the linear charge density.

### Level B — Standard
1. Four equal charges $q=+2.0\ \mu\text{C}$ sit at the corners of a square of side $0.20$ m. Find the net force on one of them.
2. Charges of $+9.0\ \mu\text{C}$ and $+1.0\ \mu\text{C}$ are $0.40$ m apart. At what point on the line joining them would a third charge feel zero net force?
3. Two charges $+Q=+3.0\ \mu\text{C}$ are at $(\pm0.20\ \text{m},0)$. Find the force on a $+1.0\ \mu\text{C}$ charge at $(0,0.15\ \text{m})$.
4. Two identical spheres of mass $0.50$ g hang from the same point on $0.80$ m threads and each thread makes $10^\circ$ with the vertical. Find the charge on each sphere.
5. A rod of length $0.40$ m with charge $6.0\ \mu\text{C}$ lies along the $x$-axis. A charge of $2.0$ nC is on the axis $0.10$ m beyond one end. Find the force (verify the integral).
6. An electron moves in a circular orbit of radius $5.3\times10^{-11}$ m around a proton. Find its speed (the Coulomb force supplies the centripetal force).
7. A total charge of $10\ \mu\text{C}$ is split between two spheres $1.0$ m apart. What is the maximum possible repulsion, and how is the charge divided?
8. Two identical spheres with charges $+7.0\ \mu\text{C}$ and $-3.0\ \mu\text{C}$ are $0.30$ m apart. Find the force, and the force after touching and being returned to the same separation.
9. A ring of radius $0.10$ m has uniform charge $+5.0\ \mu\text{C}$. Find the force on a charge $-2.0$ nC on the axis $0.05$ m from the centre, and the angular frequency of small axial oscillations of this charge if its mass is $1.0\times10^{-6}$ kg.
10. What equal charges would have to be placed on the Earth and the Moon so that the electrical repulsion cancels their gravitational attraction? ($M_E=5.97\times10^{24}$ kg, $M_M=7.35\times10^{22}$ kg.)
11. Estimate the total charge of the electrons in $1.00$ g of copper ($M=63.5$ g/mol, 29 electrons per atom, $N_A=6.02\times10^{23}$ mol⁻¹).
12. Charges $+4.0\ \mu\text{C}$ at $x=0$ and $+1.0\ \mu\text{C}$ at $x=0.30$ m, and $-2.0\ \mu\text{C}$ at $x=0.10$ m. Find the net force on the $-2.0\ \mu\text{C}$ charge.

### Level C — Challenge
1. Two identical small balls, each of mass $m$, hang from a common point on insulating threads of length $l$. Each carries charge $q$ and the angle is small. Because of leakage, each ball loses charge at a constant rate $dq/dt=-\alpha$. Find the speed $v$ with which the balls approach each other, as a function of their separation $x$.
2. Four equal charges $+Q$ sit at the corners of a square of side $a$. What charge $-q$ at the centre makes the system of five charges stay at rest (all in equilibrium)?
3. A ring of radius $R$ carries charge $Q$. (a) At what position $z$ on the axis is the force on a charge $q$ greatest? (b) What is that maximum force?
4. A thin wire bent into a semicircle of radius $R$ carries a uniform total charge $q$. Find the force on a point charge $Q$ at the centre of curvature.
5. A bead of mass $m$ and charge $-q$ is free to slide on a smooth horizontal wire along the perpendicular bisector (the $y$-axis) of two fixed charges $+Q$ at $(\pm a,0)$. Show that for small displacements $y$ the bead oscillates simply harmonically and find the period.
6. Charges $+Q$ and $-4Q$ are fixed distance $d$ apart. A third charge is placed so that all three are in equilibrium. Find its position and value.
7. Use integration to show that the force on a point charge $q$ at perpendicular distance $a$ from an infinitely long uniform line charge $\lambda$ is $F=2k\lambda q/a=\lambda q/(2\pi\varepsilon_0a)$.
8. A thin rod of length $L$ carries uniform charge $q$. A point charge $Q$ is placed on the perpendicular bisector of a rod (length $L$, charge $q$ uniform) at distance $h$. Find the force on $Q$.

---

## Chapter Summary
- There are two kinds of charge; like repel, unlike attract.
- Charge is **quantized** in units of $e=1.602\times10^{-19}$ C and **conserved** in every known process.
- Conductors have free carriers; insulators do not. Charging is by friction, conduction or induction; neutral objects are attracted by polarization.
- **Coulomb's law**: $F=kq_1q_2/r^2$ along the line of centres, $k=1/4\pi\varepsilon_0=8.99\times10^9$ N·m²/C²; reduced by $\varepsilon_r$ in a medium.
- Forces from several charges add as vectors (**superposition**).
- Continuous distributions are handled with densities $\lambda,\sigma,\rho$ and integration, using symmetry to cancel components.
- The electric force is about $10^{39}$ times stronger than gravity between an electron and a proton.

## Formula Sheet
| Quantity | Formula | Notes |
|---|---|---|
| Quantization | $q=\pm ne$ | $e=1.602\times10^{-19}$ C |
| Coulomb's law | $F=k\dfrac{\lvert q_1q_2\rvert}{r^2}$ | $k=\dfrac1{4\pi\varepsilon_0}=8.99\times10^9$ N·m²/C² |
| Vector form | $\vec F_{12}=k\dfrac{q_1q_2}{r^2}\hat r$ | $\hat r$ from $q_1$ to $q_2$ |
| In a medium | $F=\dfrac{kq_1q_2}{\varepsilon_rr^2}$ | $\varepsilon_r\ge1$ |
| Superposition | $\vec F=\sum\vec F_i$ | vector sum |
| Densities | $\lambda=dq/d\ell$, $\sigma=dq/dA$, $\rho=dq/dV$ | C/m, C/m², C/m³ |
| Rod, on axis | $F=\dfrac{kqQ}{d(d+L)}$ | $d$ from near end |
| Ring axis | $F=\dfrac{kqQz}{(R^2+z^2)^{3/2}}$ | along axis |
| Gravity ratio | $\dfrac{ke^2}{Gm_em_p}\approx2.3\times10^{39}$ | |
| Charge sharing | $q'=\dfrac{q_1+q_2}2$ | identical conductors |

## Answer Key

### Level A

- **A1.** $-8.0\times10^{-6}$ C ($-8.01\ \mu\text{C}$)
- **A2.** $2.0\times10^{13}$ electrons
- **A3.** $1.5$ N (repulsive)
- **A4.** (a) $F/9$; (b) $12F$
- **A5.** $1.0\times10^{-6}$ C
- **A6.** rod $+3.2\times10^{-9}$ C; silk $-3.2\times10^{-9}$ C
- **A7.** $+2.0\ \mu\text{C}$ each
- **A8.** $1.6$ N toward $-x$ (toward the $x=0$ charge)
- **A9.** $ke^2/(Gm_p^2)\approx1.2\times10^{36}$
- **A10.** The comb polarizes each paper piece: the near face acquires opposite charge, and the closer opposite charge pulls harder than the farther like charge pushes.
- **A11.** $\sigma=Q/4\pi R^2=1.6\times10^{-5}$ C/m²
- **A12.** $\lambda=8.0\times10^{-6}$ C/m

### Level B

- **B1.** Net force $=1.72$ N, directed away from the centre along the diagonal.
  - $kq^2/a^2=0.899$ N
  - Net $=0.899(\sqrt2+\tfrac12)=1.72$ N
- **B2.** $0.30$ m from the $+9.0\ \mu\text{C}$ charge ($0.10$ m from the $+1.0\ \mu\text{C}$)
- **B3.** $F=0.52$ N along $+y$
  - $F=\dfrac{2kQqy}{(y^2+a^2)^{3/2}}$
- **B4.** $q=8.6\times10^{-8}$ C ($86$ nC)
- **B5.** $2.2\times10^{-3}$ N away from the rod
- **B6.** $v=\sqrt{ke^2/(m r)}=2.2\times10^{6}$ m/s
- **B7.** $q=Q/2=5\ \mu\text{C}$ each; $F_{\max}=0.22$ N
- **B8.** $2.1$ N attractive; $0.40$ N repulsive
- **B9.** $3.2\times10^{-3}$ N toward the centre; $\omega=3.0\times10^2$ rad/s
- **B10.** $q=\sqrt{GM_EM_M/k}=5.7\times10^{13}$ C each
- **B11.** $N=2.75\times10^{23}$ electrons, charge $-4.4\times10^4$ C
- **B12.** $6.7$ N toward $-x$

### Level C

- **C1.** $v=\dfrac{2\alpha}{3}\sqrt{\dfrac{2kl}{mgx}}$, with $k=1/4\pi\varepsilon_0$.
  - Equilibrium (small angle): $x^3=\dfrac{2kq^2l}{mg}$
  - So $q=x^{3/2}\sqrt{\dfrac{mg}{2kl}}$
  - Differentiating: $\dfrac{dx}{dt}=\dfrac{2x}{3q}\dfrac{dq}{dt}$
- **C2.** $q=\dfrac{(2\sqrt2+1)}{4}Q\approx0.957Q$
  - Outward force on a corner: $\dfrac{kQ^2}{a^2}(\sqrt2+\tfrac12)$
  - Balanced by the pull of the central charge (distance $a/\sqrt2$): $\dfrac{2kQq}{a^2}$
- **C3.** (a) $z=R/\sqrt2$; (b) $F_{\max}=\dfrac{2kqQ}{3\sqrt3R^2}\approx0.385\dfrac{kqQ}{R^2}$
  - Maximize $z/(R^2+z^2)^{3/2}$
- **C4.** $F=\dfrac{2kqQ}{\pi R^2}$, directed away from the midpoint of the arc if $qQ>0$ (along the symmetry axis).
  - $dq=(q/\pi R)R\,d\theta$
  - Only components along the axis survive
  - $\int_{-\pi/2}^{\pi/2}\cos\theta\,d\theta=2$
- **C5.** $F_y\approx-\dfrac{2kQq}{a^3}y$, so $T=2\pi\sqrt{\dfrac{ma^3}{2kQq}}$
  - Expand $y/(y^2+a^2)^{3/2}$ for $y\ll a$
- **C6.** Third charge $-4Q$ at distance $d$ from $+Q$ on the side away from the other $-4Q$ (positions $-d,0,d$ for $-4Q,+Q,-4Q$).
  - Zero force on the third charge needs $x+d=2x$
  - Equilibrium of $+Q$ then fixes $\lvert q\rvert=4Q$, negative
- **C7.** $F=\dfrac{2kq\lambda}{a}$
  - Element $dy$ at height $y$: $dF=kq\lambda\,dy/(a^2+y^2)$
  - Only the component along $a$ survives: $\cos\theta=a/\sqrt{a^2+y^2}$
  - With $y=a\tan\theta$: $F=\dfrac{kq\lambda}{a}\int_{-\pi/2}^{\pi/2}\cos\theta\,d\theta=\dfrac{2kq\lambda}{a}$
- **C8.** $F=\dfrac{2kqQ}{h\sqrt{L^2+4h^2}}$ perpendicular to the rod, away if $qQ>0$.
  - Use $\int\dfrac{dx}{(h^2+x^2)^{3/2}}=\dfrac{x}{h^2\sqrt{h^2+x^2}}$ over $-L/2$ to $L/2$
  - $\lambda=q/L$
