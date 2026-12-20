# Chapter 38 — Nuclear Physics
*Grade 12*

## Learning Goals
By the end of this chapter you will be able to:
- Describe nuclear composition and notation, and use $R=R_0A^{1/3}$ to find nuclear sizes and the (constant) nuclear density.
- Calculate mass defect and binding energy, and interpret the binding-energy-per-nucleon curve.
- Write and balance equations for $\alpha$, $\beta^-$, $\beta^+$, electron-capture and $\gamma$ decay, and compute decay Q-values and particle energies.
- Derive the exponential decay law and use half-life, decay constant, mean life and activity (Bq, Ci) quantitatively.
- Analyse successive decays, including transient and secular equilibrium and the time of maximum daughter population.
- Explain fission, chain reactions, reactor control and fusion, and estimate the energy released.
- Apply radiometric dating, and compute Q-values and thresholds of nuclear reactions.

## Key Terms
**nucleon**, **nuclide**, **isotope**, **strong nuclear force**, **mass defect**, **binding energy**, **binding energy per nucleon**, **unified atomic mass unit**, **radioactivity**, **alpha, beta, gamma decay**, **neutrino**, **decay constant**, **half-life**, **mean life**, **activity**, **becquerel, curie**, **secular equilibrium**, **fission**, **chain reaction**, **multiplication factor**, **moderator**, **control rod**, **fusion**, **Coulomb barrier**, **radiometric dating**, **Q-value**, **threshold energy**.

---

## 1. The Nucleus: Composition and Size

A nucleus contains $Z$ protons and $N$ neutrons, collectively **nucleons**; $A=Z+N$ is the mass number. A nuclide is written ${}^{A}_{Z}\text{X}$. **Isotopes** share $Z$ but differ in $N$ (for example ${}^{12}\text{C}$ and ${}^{14}\text{C}$).

Masses are measured in **unified atomic mass units**: $1\ \text{u}=\tfrac1{12}m({}^{12}\text{C atom})=1.6605\times10^{-27}$ kg, with
$$1\ \text{u}\,c^{2}=931.494\ \text{MeV}.$$
Useful rest energies: $m_pc^{2}=938.27$ MeV, $m_nc^{2}=939.57$ MeV, $m_ec^{2}=0.511$ MeV.

### Size
Rutherford-type scattering (Chapter 37) and electron-scattering experiments show that the nuclear radius follows
$$\boxed{R=R_0A^{1/3}},\qquad R_0\approx1.2\ \text{fm},\quad 1\ \text{fm}=10^{-15}\ \text{m}.$$
Hence the volume $\frac43\pi R^{3}=\frac43\pi R_0^{3}A$ is proportional to $A$: each nucleon takes up the same volume, as in a liquid drop. The nuclear density is therefore the same for all nuclei:
$$\rho=\frac{Am_u}{\frac43\pi R_0^{3}A}=\frac{3m_u}{4\pi R_0^{3}}\approx2.3\times10^{17}\ \text{kg/m}^{3},$$
about $10^{14}$ times the density of water. A teaspoon of such matter would weigh over a billion tonnes.

### The strong force
Protons repel each other electrically, yet nuclei are stable. A different interaction, the **strong nuclear force**, binds nucleons. It is attractive, charge independent (acts equally between $pp$, $nn$, $pn$), much stronger than the Coulomb force at about 1 fm, and **short ranged**: it falls to nearly zero beyond about 2–3 fm. Because of the short range, each nucleon attracts only its immediate neighbours, which is why the binding energy per nucleon saturates at about 8 MeV and $R\propto A^{1/3}$. The long-range Coulomb repulsion acts between all protons, so heavy nuclei need extra neutrons.

![Valley of stability](assets/ch038-nz.svg)

Stable light nuclei have $N\approx Z$; for heavy nuclei $N/Z$ rises to about 1.5. Nuclides off the valley of stability decay toward it.

---

## 2. Mass Defect and Binding Energy

The mass of a bound nucleus is less than the sum of the masses of its separated nucleons. The **mass defect** is
$$\Delta m=Zm_p+Nm_n-m_{\text{nucleus}}.$$
Using atomic masses (which include $Z$ electrons on both sides) it is more convenient to write
$$\boxed{\Delta m=Zm({}^{1}\text{H})+Nm_n-m({}^{A}_{Z}\text{X})},$$
because the electron masses cancel (binding energy of electrons is negligible here). The **binding energy** is the energy required to separate the nucleus completely into free nucleons:
$$\boxed{E_B=\Delta m\,c^{2}=\Delta m\,[\text{u}]\times931.494\ \text{MeV}}.$$
This is Einstein's mass–energy equivalence (Chapter 35): the energy released when the nucleus formed left the system, taking its mass with it.

### The binding energy per nucleon curve

![Binding energy per nucleon](assets/ch038-bea.svg)

Features of $E_B/A$ versus $A$:
- It rises steeply for light nuclei, with pronounced peaks at ${}^{4}\text{He}$ (7.07 MeV), ${}^{12}\text{C}$ and ${}^{16}\text{O}$: these are especially tightly bound "$\alpha$-particle" nuclei.
- It is nearly flat (about 8–8.8 MeV) for $A$ between 12 and 240.
- It peaks near ${}^{56}\text{Fe}$ and ${}^{62}\text{Ni}$ at about 8.8 MeV, the most tightly bound nuclei.
- It drops slowly for heavy nuclei (7.57 MeV for ${}^{238}\text{U}$) because Coulomb repulsion between many protons builds up.

Moving up the curve releases energy. Therefore **fusion** of light nuclei (left of iron) and **fission** of heavy nuclei (right of iron) are both exothermic. The energy released equals the increase in total binding energy.

### Semi-empirical picture
A nucleus behaves like a charged liquid drop. The binding energy has a volume term (proportional to $A$, from the saturated short-range force), a surface term (nucleons at the surface have fewer neighbours, $\propto A^{2/3}$), a Coulomb term (proportional to $Z^{2}/A^{1/3}$), an asymmetry term (penalising $N\ne Z$) and a pairing term (even–even nuclei are the most stable). This "Bethe–Weizsäcker" formula explains the shape of the curve and the valley of stability.

---

## 3. Radioactivity

Radioactive nuclei are unstable and spontaneously change into other nuclei (Becquerel, 1896; the Curies). Three types of radiation were identified by their behaviour in magnetic fields and their penetration:

| Radiation | Particle | Charge | Typical penetration |
|---|---|---|---|
| $\alpha$ | ${}^{4}_{2}\text{He}$ nucleus | $+2e$ | stopped by paper or a few cm of air |
| $\beta^-$ | electron | $-e$ | stopped by a few mm of aluminium |
| $\beta^+$ | positron | $+e$ | stopped by a few mm of aluminium; annihilates to give two 0.511 MeV photons |
| $\gamma$ | photon | 0 | needs cm of lead to attenuate strongly |

Every nuclear decay conserves charge, nucleon number ($A$), energy, momentum and angular momentum.

### Alpha decay
$${}^{A}_{Z}\text{X}\to{}^{A-4}_{Z-2}\text{Y}+{}^{4}_{2}\text{He}.$$
Example: ${}^{238}_{92}\text{U}\to{}^{234}_{90}\text{Th}+{}^{4}_{2}\text{He}$. The **Q-value** is the energy released (as kinetic energy of products):
$$Q=\left[m_{\text{parent}}-m_{\text{daughter}}-m_\alpha\right]c^{2}$$
using atomic masses (electrons cancel). Since the parent decays at rest, momentum conservation gives equal and opposite momenta $p$. Non-relativistically $K=p^{2}/2m$, so $K_\alpha/K_Y=m_Y/m_\alpha$ and
$$\boxed{K_\alpha=Q\,\frac{m_Y}{m_Y+m_\alpha}\approx Q\frac{A-4}{A}}.$$
The light $\alpha$ takes nearly all the energy. $\alpha$ particles are emitted with discrete energies of 4–9 MeV, even though the nuclear barrier they must overcome is higher than this; they escape by **quantum tunnelling** (Chapter 36), which explains why the half-life changes by many orders of magnitude (from $10^{-7}$ s to $10^{10}$ yr) for small changes in $Q$ (Geiger–Nuttall law).

### Beta decay
In $\beta^-$ decay a neutron turns into a proton:
$$n\to p+e^-+\bar\nu_e,\qquad {}^{A}_{Z}\text{X}\to{}^{A}_{Z+1}\text{Y}+e^-+\bar\nu_e.$$
In $\beta^+$ decay a proton turns into a neutron:
$$p\to n+e^++\nu_e,\qquad {}^{A}_{Z}\text{X}\to{}^{A}_{Z-1}\text{Y}+e^++\nu_e.$$
In **electron capture**, an inner-shell electron is absorbed: $p+e^-\to n+\nu_e$.

Electrons in $\beta$ decay have a **continuous** energy spectrum from 0 up to a maximum $K_{\max}=Q$. This puzzled physicists until Pauli (1930) proposed that a third, nearly massless neutral particle, the **neutrino**, carries off the missing energy and momentum. The energy released is shared among the electron, the antineutrino and the (very heavy) daughter, and the daughter recoil is negligible.

With atomic masses, for $\beta^-$ decay
$$Q_{\beta^-}=\left[m({}^{A}_{Z}\text{X})-m({}^{A}_{Z+1}\text{Y})\right]c^{2},$$
(the extra electron mass is accounted for automatically), and for $\beta^+$ decay
$$Q_{\beta^+}=\left[m({}^{A}_{Z}\text{X})-m({}^{A}_{Z-1}\text{Y})-2m_e\right]c^{2}.$$

### Gamma decay
After $\alpha$ or $\beta$ decay the daughter is often left in an excited nuclear state. It drops to a lower state by emitting a high-energy photon:
$${}^{A}\text{X}^{*}\to{}^{A}\text{X}+\gamma.$$
Nuclear level spacings are keV–MeV, so $\gamma$ photons have wavelengths of about $10^{-12}$ m. $A$ and $Z$ do not change. The photon energy is slightly smaller than the level difference because of nuclear recoil.

---

## 4. The Law of Radioactive Decay

Radioactive decay is a random quantum process: it is impossible to tell when a particular nucleus will decay, but each nucleus has the same fixed probability per unit time $\lambda$, called the **decay constant**, that does not depend on temperature, pressure, chemical state or the age of the nucleus.

### Derivation
In a short time $dt$ each nucleus decays with probability $\lambda\,dt$. For $N$ undecayed nuclei, the number decaying is
$$dN=-\lambda N\,dt\quad\Longrightarrow\quad\frac{dN}{N}=-\lambda\,dt.$$
Integrating from $N_0$ at $t=0$ to $N$ at $t$,
$$\ln\frac N{N_0}=-\lambda t\quad\Longrightarrow\quad\boxed{N=N_0e^{-\lambda t}}.$$

![Exponential decay](assets/ch038-decay.svg)

### Half-life
The **half-life** $T_{1/2}$ is the time for $N$ to fall to $N_0/2$:
$$\frac12=e^{-\lambda T_{1/2}}\quad\Longrightarrow\quad\boxed{T_{1/2}=\frac{\ln2}{\lambda}=\frac{0.693}{\lambda}}.$$
After $n$ half-lives a fraction $(\tfrac12)^n$ remains, so $N=N_0\,2^{-t/T_{1/2}}$. The half-life is independent of the starting amount.

### Mean life
The **mean (average) life** is the average lifetime of the nuclei. The number decaying between $t$ and $t+dt$ is $\lambda N\,dt=\lambda N_0e^{-\lambda t}dt$, each having lived $t$, so
$$\tau=\frac1{N_0}\int_0^\infty t\,\lambda N_0e^{-\lambda t}\,dt=\lambda\int_0^\infty te^{-\lambda t}dt=\frac1\lambda.$$
Hence
$$\boxed{\tau=\frac1\lambda=\frac{T_{1/2}}{\ln2}=1.443\,T_{1/2}}.$$
Geometrically, the tangent to the $N(t)$ curve at $t=0$ meets the time axis at $t=\tau$. After one mean life, $N=N_0/e=0.368N_0$.

### Activity
The **activity** is the number of decays per second:
$$\boxed{A=-\frac{dN}{dt}=\lambda N=A_0e^{-\lambda t}}.$$
The SI unit is the **becquerel** (1 Bq = 1 decay/s). An older unit is the **curie**: $1\ \text{Ci}=3.7\times10^{10}$ Bq (about the activity of 1 g of radium-226). Activity decays with the same law and half-life as $N$. Note that $A=\lambda N$ lets you find the number of nuclei from a measured activity.

Counts are random (Poisson): a total of $n$ counts has an uncertainty of about $\sqrt n$, so the fractional error is $1/\sqrt n$.

### Combined decay channels
If a nucleus can decay by several independent routes with constants $\lambda_1,\lambda_2,\dots$, the total decay constant is $\lambda=\lambda_1+\lambda_2+\cdots$ and the branching fraction for route $i$ is $\lambda_i/\lambda$.

---

## 5. Successive Decays and Equilibrium

Often the daughter is also radioactive: $1\to2\to3$ (stable). Let $N_1$ and $N_2$ be the numbers of parent and daughter nuclei with decay constants $\lambda_1,\lambda_2$ and initially $N_2=0$. Then
$$\frac{dN_1}{dt}=-\lambda_1N_1,\qquad\frac{dN_2}{dt}=\lambda_1N_1-\lambda_2N_2.$$
With $N_1=N_{10}e^{-\lambda_1t}$, the second equation is first-order linear, and its solution satisfying $N_2(0)=0$ is
$$\boxed{N_2(t)=\frac{\lambda_1N_{10}}{\lambda_2-\lambda_1}\left(e^{-\lambda_1t}-e^{-\lambda_2t}\right)}.$$
(One can check by substitution.) The daughter population rises from zero, reaches a maximum, then falls. Setting $dN_2/dt=0$ gives $\lambda_1N_1=\lambda_2N_2$ (the daughter's activity equals the parent's) at
$$\boxed{t_{\max}=\frac{\ln(\lambda_2/\lambda_1)}{\lambda_2-\lambda_1}}.$$

![Parent and daughter](assets/ch038-successive.svg)

### Equilibrium
- **Transient equilibrium** ($\lambda_2\gt\lambda_1$, but of the same order): after a long time $e^{-\lambda_2t}\to0$ and $N_2/N_1\to\lambda_1/(\lambda_2-\lambda_1)$; the two activities have a constant ratio $A_2/A_1=\lambda_2/(\lambda_2-\lambda_1)$.
- **Secular equilibrium** ($\lambda_2\gg\lambda_1$, parent very long-lived): the daughter reaches $\lambda_1N_1=\lambda_2N_2$, so
$$\frac{N_2}{N_1}=\frac{\lambda_1}{\lambda_2}=\frac{T_{1}}{T_{2}},\qquad A_2\approx A_1.$$
Long-lived radium-226 together with its short-lived radon daughter is an example. In a natural decay chain such as the uranium series, all members in secular equilibrium have equal activity.

### Constant production
If nuclei of a radioactive species are produced at a constant rate $q$ (for example, by neutron bombardment in a reactor, or by cosmic rays producing ${}^{14}\text{C}$), then $dN/dt=q-\lambda N$, giving
$$N=\frac q\lambda\left(1-e^{-\lambda t}\right),$$
approaching the saturation value $q/\lambda$ (at which activity $=q$) with time constant $\tau$.

---

## 6. Nuclear Fission

**Fission** is the splitting of a heavy nucleus into two medium-mass fragments. After absorbing a slow (thermal) neutron, ${}^{235}\text{U}$ forms an excited ${}^{236}\text{U}^*$ that deforms like a liquid drop and splits, for example
$${}^{235}_{92}\text{U}+n\to{}^{141}_{56}\text{Ba}+{}^{92}_{36}\text{Kr}+3n+\text{energy}.$$

### Energy release
From the curve, $E_B/A\approx7.6$ MeV for $A=235$ and about 8.5 MeV for $A\approx120$. The gain per nucleon is about 0.9 MeV, so
$$Q\approx0.9\times235\approx200\ \text{MeV per fission}.$$
About 165 MeV appears as the kinetic energy of the fragments; the rest is carried by neutrons, $\gamma$ rays, $\beta$ particles and neutrinos. Per unit mass this is about $2.5$ million times more than burning coal.

### Chain reaction
Each fission releases 2–3 neutrons (average 2.4 for ${}^{235}\text{U}$) which may cause further fissions. The **multiplication factor** $k$ is the average number of neutrons from one fission that cause another fission. 
- $k\lt1$: subcritical, the reaction dies out.
- $k=1$: critical, a steady self-sustaining chain (a reactor).
- $k\gt1$: supercritical, the rate grows exponentially (a bomb if uncontrolled).

### Reactor design
- **Fuel**: uranium enriched to 3–5% ${}^{235}\text{U}$ (natural uranium has 0.72%).
- **Moderator** (water, heavy water, graphite): fission neutrons are fast ($\sim2$ MeV), but ${}^{235}\text{U}$ is much more likely to capture slow thermal neutrons (about 0.025 eV). The moderator slows neutrons by elastic collisions with light nuclei. In a head-on elastic collision with a nucleus of mass number $A$, the neutron's fractional energy loss is up to $4A/(A+1)^2$ (100% for hydrogen).
- **Control rods** (boron or cadmium) absorb neutrons; moving them in or out keeps $k=1$. A small fraction of neutrons (about 0.65%) are *delayed*, emitted seconds after fission, and this lengthens the time scale on which $k$ changes so that control by rods is possible.
- **Coolant** carries the heat to a heat exchanger to produce steam for a turbine; **shielding** and a containment building stop radiation.
- Waste includes long-lived fission products and transuranic elements that must be stored for thousands of years.

---

## 7. Nuclear Fusion

**Fusion** joins light nuclei, and releases energy because the products lie closer to the iron peak of the curve. The energy released per unit mass is greater than for fission.

### Stars
In the Sun, hydrogen burns to helium by the proton–proton chain. The net result is
$$4\,{}^{1}\text{H}\to{}^{4}\text{He}+2e^++2\nu_e+26.7\ \text{MeV},$$
a mass loss of 0.7% of the hydrogen mass. The Sun converts about $4\times10^{9}$ kg of mass into energy each second.

### Terrestrial fusion
The easiest reaction is deuterium–tritium:
$${}^{2}\text{H}+{}^{3}\text{H}\to{}^{4}\text{He}+n+17.6\ \text{MeV}.$$

### The Coulomb barrier
For two nuclei to fuse they must approach to within about $2R\approx3$ fm. For two deuterons the repulsive energy at that distance is
$$U=\frac{ke^{2}}{2R}\approx\frac{1.44\ \text{MeV·fm}}{3\ \text{fm}}\approx0.5\ \text{MeV}.$$
Equating this to thermal energy $\tfrac32k_BT$ would need $T\sim10^{9}$–$10^{10}$ K. In practice fusion occurs at $10^{7}$–$10^{8}$ K because particles in the high-energy tail of the Maxwell distribution can **tunnel** through the barrier. Maintaining such a plasma requires magnetic confinement (tokamaks) or inertial confinement (lasers), with the Lawson criterion requiring a sufficient product of density and confinement time.

---

## 8. Radiometric Dating

If a sample starts with $N_0$ radioactive nuclei and has $N$ now, its age is
$$t=\frac1\lambda\ln\frac{N_0}{N}=\frac{T_{1/2}}{\ln2}\ln\frac{N_0}N.$$

**Radiocarbon dating.** Cosmic-ray neutrons make ${}^{14}\text{C}$ in the upper atmosphere (${}^{14}\text{N}+n\to{}^{14}\text{C}+p$). Living organisms exchange carbon with the air, so their ${}^{14}\text{C}/{}^{12}\text{C}$ ratio equals the atmospheric value (about $1.2\times10^{-12}$; activity 0.23 Bq per gram of carbon). After death the exchange stops and the ${}^{14}\text{C}$ decays with $T_{1/2}=5730$ yr. Measuring the ratio, or the activity per gram, gives the age (useful up to about 50 000 yr).

**Uranium–lead dating.** For rocks, ${}^{238}\text{U}$ ($T_{1/2}=4.47\times10^{9}$ yr) decays to stable ${}^{206}\text{Pb}$. If a rock initially had no lead, $N_{\text{Pb}}=N_U(e^{\lambda t}-1)$, so $t=\frac1\lambda\ln\!\left(1+\frac{N_{\text{Pb}}}{N_U}\right)$. This puts the age of the oldest Earth rocks at about 4 billion years.

---

## 9. Nuclear Reactions and Q-values

In a reaction $a+X\to Y+b$ the **Q-value** is the energy released:
$$Q=\left[m_a+m_X-m_Y-m_b\right]c^{2}=K_{\text{final}}-K_{\text{initial}}.$$
- $Q\gt0$: **exothermic**; $Q\lt0$: **endothermic**.
- Conservation of charge and nucleon number: the sums of $Z$ and of $A$ are the same on both sides.

Example (first artificial transmutation, Rutherford 1919): ${}^{14}\text{N}+\alpha\to{}^{17}\text{O}+p$.

### Threshold energy
For $Q\lt0$ an incident particle (mass $m_a$, kinetic energy $K$) striking a target at rest must have kinetic energy above a threshold, because some energy stays as kinetic energy of the centre of mass. The threshold (non-relativistic) is
$$\boxed{K_{\text{th}}=\lvert Q\rvert\left(1+\frac{m_a}{m_X}\right)}.$$
Compare: for the same projectile hitting the target, the centre-of-mass kinetic energy is only $K\,m_X/(m_a+m_X)$, and this must equal $\lvert Q\rvert$ at threshold.

---

## Worked Examples

### Example 1 — Nuclear radius and density

**Given:**
- ${}^{64}\text{Cu}$, $A=64$
- $R_0=1.2$ fm, $m_u=1.6605\times10^{-27}$ kg

**Find:** radius and density.

**Solution:**

**Step 1 — Nuclear radius.**

$$R=R_0A^{1/3}=1.2\times64^{1/3}=1.2\times4=4.8\ \text{fm}$$

**Step 2 — Mass and volume.**

$$M=64\times1.6605\times10^{-27}=1.063\times10^{-25}\ \text{kg}$$

$$V=\frac43\pi(4.8\times10^{-15})^{3}=4.63\times10^{-43}\ \text{m}^3$$

**Step 3 — Density.**

$$\rho=\frac{M}{V}=\frac{1.063\times10^{-25}}{4.63\times10^{-43}}=2.3\times10^{17}\ \text{kg/m}^3$$

**Check:** This matches the universal value $3m_u/4\pi R_0^{3}$, independent of $A$ ✓.

**Answer:** $R=4.8$ fm, $\rho=2.3\times10^{17}$ kg/m³.

### Example 2 — Binding energy of helium-4

**Given:**
- $m({}^{1}\text{H})=1.007825$ u
- $m_n=1.008665$ u
- $m({}^{4}\text{He})=4.002603$ u

**Find:** $E_B$ and $E_B/A$.

**Solution:**

**Step 1 — Mass defect.** Use atomic masses so the electrons cancel.

$$\Delta m=2(1.007825)+2(1.008665)-4.002603=4.032980-4.002603=0.030377\ \text{u}$$

**Step 2 — Binding energy.**

$$E_B=0.030377\times931.494=28.30\ \text{MeV}$$

**Step 3 — Per nucleon.**

$$\frac{E_B}{A}=\frac{28.30}{4}=7.07\ \text{MeV}$$

**Check:** This matches the peak at ${}^{4}\text{He}$ on the curve, a bit lower than the 8.8 MeV of iron ✓.

**Answer:** $E_B=28.30$ MeV, $E_B/A=7.07$ MeV.

### Example 3 — Alpha decay of uranium-238

**Given:**
- $m({}^{238}\text{U})=238.050788$ u
- $m({}^{234}\text{Th})=234.043601$ u
- $m_\alpha=m({}^{4}\text{He})=4.002603$ u

**Find:** $Q$ and the kinetic energy of the $\alpha$.

**Solution:**

**Step 1 — Mass difference.**

$$\Delta m=238.050788-234.043601-4.002603=0.004584\ \text{u}$$

**Step 2 — Decay energy.**

$$Q=0.004584\times931.494=4.270\ \text{MeV}$$

**Step 3 — Share of the energy.** Momentum conservation gives the lighter $\alpha$ the larger share.

$$K_\alpha=Q\,\frac{234}{238}=4.270\times0.9832=4.198\ \text{MeV}$$

**Check:** The measured $\alpha$ energy of ${}^{238}\text{U}$ is 4.20 MeV; the thorium recoil gets $0.07$ MeV ✓.

**Answer:** $Q=4.270$ MeV, $K_\alpha=4.198$ MeV.

### Example 4 — Beta decay of carbon-14

**Given:**
- $m({}^{14}\text{C})=14.003242$ u
- $m({}^{14}\text{N})=14.003074$ u

**Find:** maximum electron kinetic energy.

**Solution:**

**Step 1 — Decay.** The process is

$${}^{14}\text{C}\to{}^{14}\text{N}+e^-+\bar\nu_e$$

**Step 2 — $Q$-value.** Atomic masses already include the electron.

$$Q=(14.003242-14.003074)\times931.494=0.000168\times931.494=0.156\ \text{MeV}$$

**Check:** The measured endpoint of the ${}^{14}\text{C}$ $\beta$ spectrum is 156 keV; the average electron energy is only about 50 keV, the rest goes to the antineutrino ✓.

**Answer:** $K_{e,\max}=0.156$ MeV.

### Example 5 — Cobalt-60 fraction remaining

**Given:**
- $T_{1/2}=5.27$ yr
- $t=10$ yr

**Find:** the fraction $N/N_0$.

**Solution:**

**Step 1 — Half-life form of the decay law.**

$$\frac N{N_0}=2^{-t/T}=2^{-10/5.27}=2^{-1.898}=0.268$$

**Check:** 10 yr is nearly two half-lives, so the result is slightly more than $\tfrac14$ ✓.

**Answer:** About 27 % remains.

### Example 6 — Activity of 1 g of radium-226

**Given:**
- $T_{1/2}=1600$ yr
- $M=226$ g/mol
- Sample mass 1.00 g

**Find:** the activity.

**Solution:**

**Step 1 — Number of nuclei.**

$$N=\frac{1.00}{226}(6.022\times10^{23})=2.66\times10^{21}$$

**Step 2 — Half-life in seconds.**

$$T_{1/2}=1600\times3.156\times10^{7}=5.05\times10^{10}\ \text{s}$$

**Step 3 — Decay constant.**

$$\lambda=\frac{0.693}{5.05\times10^{10}}=1.373\times10^{-11}\ \text{s}^{-1}$$

**Step 4 — Activity.**

$$A=\lambda N=3.66\times10^{10}\ \text{Bq}$$

**Check:** This is 0.99 Ci, consistent with the original definition of the curie ✓.

**Answer:** $A=3.66\times10^{10}$ Bq.

### Example 7 — Time for 90% to decay

**Given:** 90 % decayed, so $N/N_0=0.10$.

**Find:** $t$ in units of $T_{1/2}$.

**Solution:**

**Step 1 — Solve the decay law.**

$$0.10=2^{-t/T}$$

$$\frac tT=\frac{\ln10}{\ln2}=3.32$$

**Check:** 3 half-lives leaves 12.5 % and 4 leaves 6.25 %, so 3.32 is correct ✓.

**Answer:** $t=3.32\,T_{1/2}$.

### Example 8 — Maximum of a daughter population

**Given:**
- $\lambda_1=0.10\ \text{h}^{-1}$
- $\lambda_2=0.40\ \text{h}^{-1}$
- Only parent present initially

**Find:**
- The time when $N_2$ is maximum
- $N_2/N_{10}$ at that time

**Solution:**

**Step 1 — Time of maximum.**

$$t_{\max}=\frac{\ln(\lambda_2/\lambda_1)}{\lambda_2-\lambda_1}=\frac{\ln(0.40/0.10)}{0.40-0.10}=\frac{1.386}{0.30}=4.62\ \text{h}$$

**Step 2 — Parent population then.**

$$\frac{N_1}{N_{10}}=e^{-0.462}=0.630$$

**Step 3 — Daughter population.** At the maximum $\lambda_1N_1=\lambda_2N_2$.

$$\frac{N_2}{N_{10}}=0.630\times\frac{\lambda_1}{\lambda_2}=0.630\times0.25=0.158$$

**Check (full formula):**

$$\frac{0.1}{0.3}\left(e^{-0.462}-e^{-1.848}\right)=0.3333(0.630-0.1575)=0.158\ ✓$$

The daughter peaks when its activity equals the parent's.

**Answer:** $t_{\max}=4.62$ h, $N_2/N_{10}=0.158$.

### Example 9 — Radiocarbon dating

**Given:**
- $T_{1/2}=5730$ yr
- Activity per gram: (a) 0.25, (b) 0.60 of the living value

**Find:** the ages.

**Solution:**

**Step 1 — Mean life.**

$$\tau=\frac{5730}{0.6931}=8267\ \text{yr}$$

**Step 2 — (a) Fraction 0.25.**

$$t=\tau\ln4=8267\times1.386=11\,460\ \text{yr}\ (\text{exactly two half-lives})$$

**Step 3 — (b) Fraction 0.60.**

$$t=\tau\ln\frac1{0.60}=8267\times0.5108=4223\ \text{yr}$$

**Check:** A fraction between 1/2 and 1 gives an age under one half-life (5730 yr) ✓.

**Answer:** (a) $11\,460$ yr, (b) $4223$ yr.

### Example 10 — Energy of 1 kg of uranium-235

**Given:**
- 200 MeV per fission
- $1\ \text{t TNT}=4.184\times10^{9}$ J

**Find:** energy from fissioning 1.00 kg of ${}^{235}\text{U}$, in joules and in tonnes of TNT.

**Solution:**

**Step 1 — Number of nuclei.**

$$N=\frac{1000}{235}(6.022\times10^{23})=2.56\times10^{24}$$

**Step 2 — Energy per fission.**

$$200\times1.602\times10^{-13}=3.20\times10^{-11}\ \text{J}$$

**Step 3 — Total energy.**

$$E=2.56\times10^{24}\times3.20\times10^{-11}=8.2\times10^{13}\ \text{J}$$

**Step 4 — TNT equivalent.**

$$\frac{8.2\times10^{13}}{4.184\times10^{9}}=19\,600\ \text{t TNT}\approx20\ \text{kt}$$

**Check:** The Hiroshima bomb (about 15 kt) fissioned under 1 kg of uranium, which is correct ✓.

**Answer:** $E=8.2\times10^{13}$ J $\approx20$ kt TNT.

### Example 11 — Deuterium–tritium fusion

**Given:**
- $m({}^{2}\text{H})=2.014102$ u
- $m({}^{3}\text{H})=3.016049$ u
- $m({}^{4}\text{He})=4.002603$ u
- $m_n=1.008665$ u

**Find:** $Q$ and the energy of the neutron.

**Solution:**

**Step 1 — Mass defect.**

$$\Delta m=2.014102+3.016049-4.002603-1.008665=0.018883\ \text{u}$$

**Step 2 — Energy released.**

$$Q=0.018883\times931.494=17.59\ \text{MeV}$$

**Step 3 — Neutron share.** With reactants at rest, momentum conservation gives $K_n/K_\alpha=m_\alpha/m_n$.

$$K_n=Q\,\frac{4.0026}{4.0026+1.0087}=17.59\times0.7987=14.05\ \text{MeV}$$

**Check:** The 14 MeV neutron is the well-known product of D–T fusion. Energy per unit mass is $17.6/5.03=3.5$ MeV/u, about four times that of fission ($200/236=0.85$ MeV/u) ✓.

**Answer:** $Q=17.59$ MeV, $K_n=14.05$ MeV.

### Example 12 — Threshold of the first transmutation

**Given:**
- ${}^{14}\text{N}(\alpha,p){}^{17}\text{O}$
- $m({}^{14}\text{N})=14.003074$ u
- $m({}^{4}\text{He})=4.002603$ u
- $m({}^{1}\text{H})=1.007825$ u
- $m({}^{17}\text{O})=16.999132$ u

**Find:** $Q$ and the threshold energy of the $\alpha$.

**Solution:**

**Step 1 — $Q$-value.**

$$Q=(14.003074+4.002603-1.007825-16.999132)\times931.494=-0.001280\times931.494=-1.19\ \text{MeV}$$

**Step 2 — Threshold energy.** The nitrogen recoil raises the threshold above $|Q|$.

$$K_{\text{th}}=|Q|\left(1+\frac{m_\alpha}{m_N}\right)=1.19\left(1+\frac{4.0026}{14.0031}\right)=1.19\times1.286=1.53\ \text{MeV}$$

**Check:** The 5–8 MeV $\alpha$ particles Rutherford used exceed the threshold, so the reaction goes ✓.

**Answer:** $Q=-1.19$ MeV, $K_{\text{th}}=1.53$ MeV.

---

## Common Mistakes

1. **Using the mass of the nucleus plus electrons inconsistently.** Use either all atomic masses (with $m({}^{1}\text{H})$ for protons) or all nuclear masses. Mixing double-counts electron masses.
2. **Forgetting that $1\ \text{u}=931.494$ MeV/$c^{2}$** and treating a mass in u as an energy.
3. **Saying "binding energy is energy that is stored in the nucleus."** It is the energy needed to take the nucleus apart; the *mass defect* is the mass that was lost when it formed.
4. **Thinking half-life means all is gone after two half-lives.** After 2 half-lives 25% remains, not 0.
5. **Mixing the units of $\lambda$ and $t$.** If $\lambda$ is in $\text{s}^{-1}$, $t$ must be in seconds.
6. **Confusing mean life with half-life.** $\tau=1.44T_{1/2}$, and after $\tau$ the amount left is 37%.
7. **Believing that decay can be sped up by heating or chemical change.** $\lambda$ is a nuclear property and is almost completely unaffected (electron capture is a tiny exception).
8. **Assuming the $\beta$ electron has a single energy.** It has a continuous spectrum; $Q$ is only the maximum.
9. **Splitting the $\alpha$-decay energy equally between products.** Momentum is shared equally, energy is shared in inverse proportion to mass.
10. **Ignoring the recoil when finding the threshold of an endothermic reaction.** The threshold exceeds $|Q|$.

---

## Practice Problems

Use: $1\ \text{u}=931.494$ MeV$/c^2$, $R_0=1.2$ fm, $N_A=6.022\times10^{23}$ mol$^{-1}$, $1\ \text{yr}=3.156\times10^{7}$ s, $1\ \text{MeV}=1.602\times10^{-13}$ J, $1\ \text{Ci}=3.7\times10^{10}$ Bq, $m_u=1.6605\times10^{-27}$ kg.

### Level A

1. Find the radius of an aluminium-27 nucleus.
2. By what factor is the radius of ${}^{238}\text{U}$ bigger than that of ${}^{4}\text{He}$?
3. Iodine-131 has a half-life of 8.0 days. What fraction of a sample remains after 24 days?
4. Calculate the decay constant of ${}^{14}\text{C}$ (half-life 5730 yr) in $\text{yr}^{-1}$ and in $\text{s}^{-1}$.
5. A radioactive isotope has a half-life of 10 min. What is its mean life?
6. Identify the daughter nuclide in each decay: (a) $\alpha$ decay of ${}^{226}_{88}\text{Ra}$; (b) $\beta^-$ decay of ${}^{14}_{6}\text{C}$; (c) $\beta^+$ decay of ${}^{22}_{11}\text{Na}$.
7. Convert an activity of 5.0 mCi to becquerel.
8. A sample of 100 g of a radioactive isotope has a half-life of 2 h. How much remains after 6 h?
9. How much energy, in joules, is released in one fission releasing 200 MeV?
10. Find $Q$ for ${}^{2}\text{H}+{}^{2}\text{H}\to{}^{3}\text{He}+n$ given masses 2.014102 u, 3.016029 u and 1.008665 u.
11. Find the mass defect and binding energy per nucleon of ${}^{16}\text{O}$ (mass 15.994915 u).
12. A source of activity $1.0\times10^{6}$ Bq has a half-life of 1.0 h. How many radioactive nuclei does it contain?

### Level B

1. Find the total binding energy and binding energy per nucleon of ${}^{56}\text{Fe}$, mass 55.934936 u ($Z=26$).
2. Calculate the energy needed to remove a neutron from ${}^{4}\text{He}$, leaving ${}^{3}\text{He}$ (3.016029 u).
3. ${}^{226}\text{Ra}$ (226.025410 u) decays by $\alpha$ emission to ${}^{222}\text{Rn}$ (222.017578 u). Find $Q$ and the energy of the $\alpha$ particle.
4. The count rate from a sample falls from 800 s$^{-1}$ to 100 s$^{-1}$ in 24 min. What is its half-life?
5. Calculate the activity of 1.0 $\mu$g of ${}^{32}\text{P}$ (half-life 14.3 days, molar mass 32 g/mol).
6. A source with activity $2.0\times10^{5}$ Bq has a count rate that falls to $2.5\times10^{4}$ Bq in 6.0 h. Find its half-life and decay constant.
7. A bone has 12.5% of the ${}^{14}\text{C}$ activity of living bone. How old is it?
8. A reactor produces 3000 MW of thermal power from fission at 200 MeV each. How many fissions occur per second, and what mass of ${}^{235}\text{U}$ is consumed per day?
9. The reaction ${}^{7}\text{Li}+{}^{1}\text{H}\to2\,{}^{4}\text{He}$ (masses 7.016004, 1.007825 and 4.002603 u) was the first reaction induced by accelerated particles. Calculate $Q$ and the energy of each $\alpha$ if the proton is at rest.
10. In a head-on elastic collision a neutron strikes a stationary deuteron. What fraction of its kinetic energy is lost?
11. The Sun radiates $3.85\times10^{26}$ W, with each He nucleus formed releasing 26.7 MeV. Find the number of fusion events per second and the mass converted to energy per second.
12. In a sample of ${}^{226}\text{Ra}$ ($T_{1/2}=1600$ yr) in secular equilibrium with ${}^{222}\text{Rn}$ ($T_{1/2}=3.82$ d), find the ratio $N_{\text{Rn}}/N_{\text{Ra}}$.

### Level C

1. Prove that the mean lifetime of nuclei with decay constant $\lambda$ is $1/\lambda$, and show that the fraction of nuclei that survive longer than $\tau$ is $1/e$.
2. A reactor produces a radioactive isotope with half-life 10 min at the constant rate of $1.0\times10^{6}$ nuclei/s. Find the number of nuclei in the sample at long times and the time needed for the activity to reach 90% of its saturation value.
3. Estimate the energy released when ${}^{235}\text{U}$ undergoes fission into two equal nuclei, using binding energies per nucleon of 7.6 MeV for $A=235$ and 8.5 MeV for $A=118$.
4. Two deuterons are approximately touching when their centres are separated by $2R$. Calculate the Coulomb energy at this distance and estimate the temperature for which $\tfrac32k_BT$ equals it. Why does fusion in the Sun occur at only $1.5\times10^{7}$ K?
5. ${}^{210}\text{Po}$ ($T_{1/2}=138.4$ d) emits $\alpha$ particles of 5.30 MeV. Find the power from the $\alpha$ kinetic energy of 1.00 g.
6. A sample contains two isotopes with half-lives 1 h and 4 h, each with initial activity 1000 Bq. Find the total activity after 4 h, and the time at which the total activity falls to 1000 Bq.
7. Tritium (${}^{3}\text{H}$, 3.016049 u) decays by $\beta^-$ to ${}^{3}\text{He}$ (3.016029 u). Find the maximum energy of the electron, and the energy of the antineutrino when the electron has 5.0 keV (ignore recoil).
8. For the chain $1\to2\to3$ with $\lambda_1\ne\lambda_2$ and $N_2(0)=0$, derive $t_{\max}$ for the daughter and show that at this time $N_2/N_1=\lambda_1/\lambda_2$.

---

## Chapter Summary

- Nuclear radius $R=1.2A^{1/3}$ fm; the density is constant at about $2.3\times10^{17}$ kg/m$^3$.
- The mass defect gives the binding energy $E_B=\Delta m\,c^{2}$. $E_B/A$ peaks at about 8.8 MeV near iron, so fusion of light nuclei and fission of heavy nuclei release energy.
- $\alpha$ decay emits ${}^{4}\text{He}$ with energy $K_\alpha\approx Q(A-4)/A$; $\beta$ decay has a continuous spectrum because of the neutrino; $\gamma$ decay is a transition between nuclear levels.
- $N=N_0e^{-\lambda t}$, $T_{1/2}=0.693/\lambda$, $\tau=1/\lambda$, $A=\lambda N$.
- A daughter population peaks at $t_{\max}=\ln(\lambda_2/\lambda_1)/(\lambda_2-\lambda_1)$; in secular equilibrium $\lambda_1N_1=\lambda_2N_2$.
- Fission releases about 200 MeV per nucleus; a reactor keeps $k=1$ with a moderator and control rods.
- Fusion D–T gives 17.6 MeV, but requires temperatures high enough to overcome the Coulomb barrier.
- Radiometric dating uses $t=\frac1\lambda\ln(N_0/N)$.
- Reaction Q-values come from mass differences; endothermic reactions require $K_{\text{th}}=|Q|(1+m_a/m_X)$.

---

## Formula Sheet

| Quantity | Formula |
|---|---|
| Nuclear radius | $R=R_0A^{1/3}$, $R_0=1.2$ fm |
| Nuclear density | $\rho=3m_u/4\pi R_0^{3}=2.3\times10^{17}$ kg/m$^3$ |
| Mass defect | $\Delta m=Zm_H+Nm_n-m_{\text{atom}}$ |
| Binding energy | $E_B=\Delta m\,c^{2}$, $1\ \text{u}=931.494$ MeV |
| Q-value | $Q=(m_{\text{initial}}-m_{\text{final}})c^{2}$ |
| $\alpha$ energy | $K_\alpha=Q\,m_Y/(m_Y+m_\alpha)$ |
| Decay law | $N=N_0e^{-\lambda t}=N_02^{-t/T_{1/2}}$ |
| Half-life | $T_{1/2}=\ln2/\lambda$ |
| Mean life | $\tau=1/\lambda=1.443T_{1/2}$ |
| Activity | $A=\lambda N=A_0e^{-\lambda t}$ |
| Daughter population | $N_2=\frac{\lambda_1N_{10}}{\lambda_2-\lambda_1}(e^{-\lambda_1t}-e^{-\lambda_2t})$ |
| Maximum of daughter | $t_{\max}=\ln(\lambda_2/\lambda_1)/(\lambda_2-\lambda_1)$ |
| Secular equilibrium | $N_2/N_1=\lambda_1/\lambda_2$ |
| Constant production | $N=(q/\lambda)(1-e^{-\lambda t})$ |
| Age | $t=\frac1\lambda\ln(N_0/N)$ |
| Threshold | $K_{\text{th}}=\lvert Q\rvert(1+m_a/m_X)$ |
| Curie | $1\ \text{Ci}=3.7\times10^{10}$ Bq |

---

## Answer Key

### Level A
- **A1.** $R=1.2\times27^{1/3}=3.6$ fm
- **A2.** $(238/4)^{1/3}=3.90$
- **A3.** 24 days is 3 half-lives: $\tfrac18=12.5\%$
- **A4.** $\lambda=0.693/5730=1.21\times10^{-4}\ \text{yr}^{-1}=3.83\times10^{-12}\ \text{s}^{-1}$
- **A5.** $\tau=10/0.693=14.4$ min
- **A6.** (a) ${}^{222}_{86}\text{Rn}$; (b) ${}^{14}_{7}\text{N}$; (c) ${}^{22}_{10}\text{Ne}$
- **A7.** $5.0\times10^{-3}\times3.7\times10^{10}=1.85\times10^{8}$ Bq
- **A8.** Three half-lives: $100/8=12.5$ g
- **A9.** $200\times1.602\times10^{-13}=3.2\times10^{-11}$ J
- **A10.** $Q=3.27$ MeV
  - $\Delta m=4.028204-4.024694=0.003510$ u
- **A11.** $E_B=127.6$ MeV, $E_B/A=7.98$ MeV
  - $\Delta m=8(1.007825)+8(1.008665)-15.994915=0.137005$ u
- **A12.** $N=A/\lambda=5.2\times10^{9}$
  - $\lambda=0.693/3600=1.925\times10^{-4}\ \text{s}^{-1}$

### Level B
- **B1.** $E_B=492.3$ MeV, $E_B/A=8.79$ MeV
  - $\Delta m=26(1.007825)+30(1.008665)-55.934936=0.528464$ u
- **B2.** $20.6$ MeV
  - $\Delta m=3.016029+1.008665-4.002603=0.022091$ u
- **B3.** $Q=4.871$ MeV, $K_\alpha=4.871\times222/226=4.785$ MeV
  - $\Delta m=0.005229$ u
- **B4.** $T_{1/2}=8.0$ min
  - $800\to100$ is 3 half-lives
- **B5.** $A=1.06\times10^{10}$ Bq
  - $N=\frac{10^{-6}}{32}(6.022\times10^{23})=1.88\times10^{16}$
  - $\lambda=0.693/(14.3\times86400)=5.61\times10^{-7}\ \text{s}^{-1}$
- **B6.** $T_{1/2}=2.0$ h, $\lambda=9.6\times10^{-5}\ \text{s}^{-1}$
  - 3 half-lives in 6.0 h
  - $\lambda=0.693/7200$
- **B7.** $3\times5730=17\,190$ yr (3 half-lives)
- **B8.** $3.16$ kg per day
  - Fissions per second $=3.0\times10^{9}/3.204\times10^{-11}=9.36\times10^{19}\ \text{s}^{-1}$
  - Per day: $8.09\times10^{24}$, i.e. 13.4 mol
- **B9.** $Q=17.35$ MeV; each $\alpha$ gets 8.67 MeV
  - $\Delta m=7.016004+1.007825-8.005206=0.018623$ u
  - Equal and opposite momenta give equal energies
- **B10.** $\dfrac{4A}{(A+1)^2}=\dfrac{8}{9}=0.89$: up to 89 % (head-on)
- **B11.** $P/E=9.0\times10^{37}\ \text{s}^{-1}$, $m=4.3\times10^{9}$ kg/s
  - $P/E=3.85\times10^{26}/(26.7\times1.602\times10^{-13})$
  - $m=P/c^2$
- **B12.** $N_{\text{Rn}}/N_{\text{Ra}}=T_{\text{Rn}}/T_{\text{Ra}}=3.82/(1600\times365.25)=6.5\times10^{-6}$

### Level C
- **C1.** $\tau=1/\lambda$; fraction surviving beyond $\tau$ is $e^{-1}=0.368$
  - $\tau=\lambda\int_0^\infty te^{-\lambda t}dt=1/\lambda$ (integrate by parts)
  - Surviving beyond $\tau$: $e^{-\lambda\tau}=e^{-1}$
  - Hint: $\int te^{-\lambda t}dt=-te^{-\lambda t}/\lambda-e^{-\lambda t}/\lambda^2$
- **C2.** $N_{\text{sat}}=8.7\times10^{8}$; 90 % of saturation at $t=3.32T_{1/2}=33$ min
  - $\lambda=0.693/600=1.155\times10^{-3}\ \text{s}^{-1}$
  - Saturation: $N=q/\lambda$
  - Hint: activity $=\lambda N=q(1-e^{-\lambda t})$, so $1-e^{-\lambda t}=0.9$
- **C3.** $E\approx235\times(8.5-7.6)=211$ MeV, about 200 MeV
  - Hint: gain in total binding energy
- **C4.** $T=2U/3k_B=3.7\times10^{9}$ K
  - $R=1.2\times2^{1/3}=1.51$ fm
  - $U=1.44/3.02=0.48$ MeV
  - Fusion occurs at far lower temperatures through the Maxwell tail and quantum tunnelling
  - Hint: $k_B=8.617\times10^{-5}$ eV/K
- **C5.** $P=141$ W
  - $N=\frac1{210}(6.022\times10^{23})=2.87\times10^{21}$
  - $\lambda=5.80\times10^{-8}\ \text{s}^{-1}$
  - $A=1.66\times10^{14}$ Bq
  - $P=A\times5.30\times1.602\times10^{-13}$ (hint: $P=A\,K_\alpha$)
- **C6.** After 4 h: $562.5$ Bq; equal activity when $t=1.86$ h
  - After 4 h: $1000/16+500=562.5$ Bq
  - Set $x=2^{-t/4}$; need $x^{4}+x=1$, so $x=0.7245$
  - Hint: $2^{-t}=(2^{-t/4})^{4}$
- **C7.** $Q=18.6$ keV; $E_{\bar\nu}=13.6$ keV when $K_e=5.0$ keV
  - $Q=(3.016049-3.016029)\times931.494=0.0186$ MeV
  - Hint: $K_e+E_{\bar\nu}=Q$
- **C8.** $t_{\max}=\ln(\lambda_2/\lambda_1)/(\lambda_2-\lambda_1)$
  - $dN_2/dt=0$ gives $\lambda_1N_1=\lambda_2N_2$, so $N_2/N_1=\lambda_1/\lambda_2$
  - Substituting $N_1=N_{10}e^{-\lambda_1t}$ and the formula for $N_2$: $\lambda_2(e^{-\lambda_1t}-e^{-\lambda_2t})=(\lambda_2-\lambda_1)e^{-\lambda_1t}$
  - So $\lambda_2e^{-\lambda_2t}=\lambda_1e^{-\lambda_1t}$, i.e. $e^{(\lambda_2-\lambda_1)t}=\lambda_2/\lambda_1$
  - Hint: differentiate $N_2(t)$
