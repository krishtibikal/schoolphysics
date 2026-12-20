# Chapter 37 — Atomic Structure and Spectra
*Grade 12*

## Learning Goals
By the end of this chapter you will be able to:
- Describe the Thomson "plum-pudding" model and the Rutherford–Geiger–Marsden experiment, and use energy conservation to find the distance of closest approach and the impact-parameter relation.
- State Bohr's postulates and derive the radii, speeds and energies of hydrogen-like atoms.
- Calculate the wavelengths of the Lyman, Balmer, Paschen (and other) series using the Rydberg formula and energy levels, and identify the limits of each series.
- Apply the Bohr model to hydrogen-like ions, reduced-mass systems (positronium, muonic atoms) and use the correspondence principle.
- Describe the quantum-mechanical picture: quantum numbers $n,\ell,m_\ell,m_s$, orbitals, the Pauli exclusion principle and electron configurations.
- Explain the production of X-rays, the continuous spectrum and its short-wavelength limit, characteristic lines, and use Moseley's law.
- Explain stimulated emission, population inversion and the operation of a laser.
- Interpret the Franck–Hertz experiment as evidence for discrete atomic energy levels.

## Key Terms
**plum-pudding model**, **alpha scattering**, **nucleus**, **impact parameter**, **distance of closest approach**, **Bohr model**, **stationary state**, **ground state**, **excited state**, **Rydberg constant**, **spectral series**, **Lyman, Balmer, Paschen**, **ionization energy**, **principal, orbital, magnetic and spin quantum numbers**, **orbital**, **Pauli exclusion principle**, **electron configuration**, **bremsstrahlung**, **characteristic X-rays**, **Moseley's law**, **stimulated emission**, **population inversion**, **laser**, **Franck–Hertz experiment**.

---

## 1. Early Models of the Atom

By 1900 it was clear that atoms are electrically neutral, contain light, negatively charged electrons (Thomson, 1897: $e/m=1.76\times10^{11}$ C/kg), and have size about $10^{-10}$ m. Since the electrons have a tiny share of the mass ($m_e/m_H=1/1836$), most of the atom's mass must be associated with the positive charge.

### Thomson's model
J. J. Thomson proposed the **plum-pudding model**: a sphere of positive charge with radius $\sim10^{-10}$ m in which electrons are embedded like plums, vibrating about their equilibrium positions. A positive charge $Ze$ spread over a sphere of radius $R$ exerts a *maximum* field at the surface of $kZe/R^{2}$ and a smoothly varying one inside. An alpha particle (charge $+2e$, mass $6.6\times10^{-27}$ kg) with energy of several MeV passing through such an atom would be deflected by a very small angle, typically a fraction of a degree. After passing through many atoms in a foil the total deflection (a random walk) would still be small.

### The Rutherford (Geiger–Marsden) experiment
In 1909, Geiger and Marsden, under Rutherford's direction, directed $\alpha$ particles (about 5–8 MeV, from radium decay products) at a thin gold foil (about $10^{-7}$ m thick) and counted the scintillations on a zinc-sulfide screen as a function of scattering angle. Results:
- Most $\alpha$ particles passed through with little deflection.
- About 1 in 8000 was deflected by more than $90^\circ$, and a few were scattered nearly straight back.

Rutherford described the result as "almost as incredible as if you fired a 15-inch shell at a piece of tissue paper and it came back and hit you". A large deflection requires a very large force, which can be provided only if the positive charge is concentrated in a tiny region: the **nucleus**.

![Rutherford scattering](assets/ch037-rutherford.svg)

### Closest approach (energy conservation)
Consider an $\alpha$ particle of kinetic energy $K$ aimed directly at a nucleus of charge $Ze$ (heavy, so that it stays at rest). It stops momentarily at the distance of closest approach $d$, where all kinetic energy has become electric potential energy:
$$K=\frac{k(2e)(Ze)}{d}\quad\Longrightarrow\quad d=\frac{2kZe^{2}}{K},\qquad ke^{2}=1.44\ \text{MeV·fm}.$$

### Scattering angle and impact parameter
For an $\alpha$ particle aimed with **impact parameter** $b$ (the perpendicular distance from the nucleus to the initial line of motion), conservation of angular momentum and energy for the repulsive $1/r^{2}$ force give a hyperbolic orbit with
$$b=\frac d2\cot\frac\theta2 .$$
(Head-on: $b=0$, $\theta=180^\circ$. Large $b$: small $\theta$.) The probability of a large deflection is the chance of passing within a small area $\pi b^{2}$ of a nucleus. This yields the Rutherford scattering law: the number scattered into angle $\theta$ is proportional to
$$N(\theta)\propto\frac{Z^{2}}{K^{2}\sin^{4}(\theta/2)},$$
which matched the data perfectly for angles from a few degrees to $150^\circ$ and showed that the nucleus is smaller than $\sim3\times10^{-14}$ m (for 5 MeV $\alpha$ on gold the closest approach is 45 fm, and deviations from Rutherford's law only appear at higher energies when the $\alpha$ reaches the nuclear force range).

### What Rutherford's model cannot explain
A nuclear atom has electrons moving around the nucleus; but accelerating charges radiate (Maxwell). An electron in a circular orbit of radius $\sim10^{-10}$ m would radiate away its energy and spiral into the nucleus in about $10^{-11}$ s. Further, the model predicts a *continuous* spectrum, while real atoms emit only discrete wavelengths. Bohr resolved this in 1913.

---

## 2. Atomic Spectra

A heated or electrically excited gas emits light with a **line (emission) spectrum**, a set of sharp wavelengths characteristic of the element. A cool gas in front of a continuous source absorbs the same wavelengths and gives an **absorption spectrum**; the dark Fraunhofer lines in sunlight tell us the composition of the Sun's atmosphere.

Balmer (1885) found that the visible hydrogen lines have wavelengths fitting
$$\frac1\lambda=R\left(\frac1{2^{2}}-\frac1{n^{2}}\right),\quad n=3,4,5,\dots,\qquad R=1.097\times10^{7}\ \text{m}^{-1}.$$
Rydberg generalized this to
$$\boxed{\frac1\lambda=R\left(\frac1{n_f^{2}}-\frac1{n_i^{2}}\right),\qquad n_i\gt n_f}$$
with $R$ the **Rydberg constant**. The series are named after their discoverers.

| Series | $n_f$ | Region | Longest $\lambda$ | Series limit |
|---|---|---|---|---|
| Lyman | 1 | ultraviolet | 121.5 nm ($2\to1$) | 91.2 nm |
| Balmer | 2 | visible/near UV | 656.3 nm ($3\to2$) | 364.7 nm |
| Paschen | 3 | infrared | 1875 nm ($4\to3$) | 820.4 nm |
| Brackett | 4 | infrared | 4051 nm ($5\to4$) | 1459 nm |
| Pfund | 5 | far infrared | 7458 nm ($6\to5$) | 2279 nm |

The series limit is $\lambda=n_f^{2}/R$ (as $n_i\to\infty$). The four visible Balmer lines are $H_\alpha$ (656.3 nm, red), $H_\beta$ (486.2 nm, blue-green), $H_\gamma$ (434.1 nm) and $H_\delta$ (410.2 nm, violet). The problem: why do these simple integer patterns appear, and why does $1/\lambda$ appear as a *difference of two terms*? Bohr's model answers.

---

## 3. The Bohr Model of Hydrogen

### Postulates
1. An electron moves in certain circular orbits (**stationary states**) without radiating, under the Coulomb attraction of the nucleus, obeying Newton's laws.
2. Only those orbits are allowed in which the angular momentum is an integer multiple of $\hbar=h/2\pi$:
$$L=m_evr=n\hbar,\qquad n=1,2,3,\dots$$
3. An electron emits or absorbs a photon only when it jumps between two stationary states, with
$$hf=E_i-E_f.$$

(De Broglie later explained postulate 2: a standing electron wave must fit the orbit, $2\pi r=n\lambda=nh/(m_ev)$, i.e. $m_evr=n\hbar$.)

### Derivation for a hydrogen-like atom (nucleus charge $+Ze$)
Newton's second law with the Coulomb force providing the centripetal force:
$$\frac{m_ev^{2}}r=\frac{kZe^{2}}{r^{2}}\qquad(1)$$
Quantization: $m_evr=n\hbar$, so $v=n\hbar/(m_er)$. Substituting in (1):
$$\frac{m_e}{r}\frac{n^{2}\hbar^{2}}{m_e^{2}r^{2}}=\frac{kZe^{2}}{r^{2}}\;\Rightarrow\;\boxed{r_n=\frac{n^{2}\hbar^{2}}{m_ekZe^{2}}=\frac{n^{2}}Z a_0}$$
where the **Bohr radius** is
$$a_0=\frac{\hbar^{2}}{m_eke^{2}}=0.0529\ \text{nm}.$$
Speed: $v_n=\dfrac{n\hbar}{m_er_n}=\dfrac{kZe^{2}}{n\hbar}=\dfrac Zn\alpha c$, where the **fine-structure constant** $\alpha=ke^{2}/\hbar c=1/137.04$. For hydrogen in the ground state $v_1=2.19\times10^{6}$ m/s $=c/137$, so the non-relativistic treatment is justified.

Energy. Kinetic: $K=\tfrac12m_ev^{2}=\dfrac{kZe^{2}}{2r}$ (from (1)). Potential: $U=-\dfrac{kZe^{2}}r$. Total:
$$E=K+U=-\frac{kZe^{2}}{2r}=-\frac{kZe^{2}}{2}\cdot\frac{m_ekZe^{2}}{n^{2}\hbar^{2}}\;\Rightarrow\;\boxed{E_n=-\frac{m_ek^{2}Z^{2}e^{4}}{2\hbar^{2}n^{2}}=-13.6\ \text{eV}\,\frac{Z^{2}}{n^{2}}}$$
Notice $E=-K=U/2$ for bound orbits (virial theorem for a $1/r$ potential).

**Why it works.** Negative energy means a bound state: it takes $13.6\,Z^{2}/n^{2}$ eV to ionize an atom from level $n$. The ground state ($n=1$) has the lowest energy; the energies approach $0$ as $n\to\infty$ (ionization), and above zero the electron is free with a continuum of energies.

![Hydrogen energy levels](assets/ch037-levels.svg)

### Spectral lines
A transition from $n_i$ to $n_f$ emits a photon with
$$hf=E_{n_i}-E_{n_f}=13.6\ \text{eV}\,Z^{2}\left(\frac1{n_f^{2}}-\frac1{n_i^{2}}\right).$$
Therefore $\dfrac1\lambda=\dfrac{13.6\,Z^{2}\text{ eV}}{hc}\left(\dfrac1{n_f^{2}}-\dfrac1{n_i^{2}}\right)$. For hydrogen ($Z=1$) this has the Rydberg form with
$$R=\frac{m_ek^{2}e^{4}}{4\pi\hbar^{3}c}=1.097\times10^{7}\ \text{m}^{-1},\qquad hcR=13.6\ \text{eV}.$$
The theory predicted $R$ in terms of fundamental constants, which matched experiment to better than 0.1 %. A convenient shortcut uses $hc=1240$ eV·nm: $\lambda(\text{nm})=1240/\Delta E(\text{eV})$.

### Hydrogen-like ions and reduced mass
For He⁺ ($Z=2$), Li²⁺ ($Z=3$): $E_n=-13.6Z^{2}/n^{2}$ eV and $r_n=n^{2}a_0/Z$. Lines are shifted toward shorter wavelengths by $Z^{2}$. He⁺ lines with even $n_i$ nearly coincide with hydrogen lines, a historical clue in stellar spectra.

The nucleus is not infinitely heavy: both particles orbit their common centre of mass. Replace $m_e$ by the **reduced mass** $\mu=m_eM/(m_e+M)$ in all formulas. This accounts for the small differences between the Rydberg constants of hydrogen and deuterium (isotope shift, used by Urey to discover deuterium in 1931), and for exotic atoms: positronium ($e^{-}e^{+}$, $\mu=m_e/2$, so energies are half of hydrogen's: $E_1=-6.8$ eV) and muonic hydrogen ($\mu\approx186\,m_e$, ground state $-2.53$ keV, radius 284 fm).

### Correspondence principle
For large $n$, the frequency of the emitted photon in the transition $n\to n-1$ approaches the classical orbital frequency of the electron in level $n$ (Level C problem 3 and Example 11). Quantum results merge into classical ones when quantum numbers are large.

### Limitations of the Bohr model
- It works only for one-electron atoms; it fails for helium and heavier atoms.
- It does not predict line intensities, fine structure, or the splitting of lines in magnetic fields (Zeeman effect).
- It assumes orbits with definite radius and speed, contradicting the uncertainty principle; the ground state of hydrogen has *zero* orbital angular momentum in the true theory, not $\hbar$.
- It cannot explain chemical bonding.

Even so, it provided the first successful account of atomic energy levels and still gives the correct energies of hydrogen-like atoms.

---

## 4. The Quantum-Mechanical Atom

Schrödinger's equation ([Chapter 36](036-quantum-photons.md)) for the electron in the Coulomb potential $U=-kZe^{2}/r$ gives the same energies as Bohr for hydrogen, but with a richer description. The electron is described by a wave function $\psi(r,\theta,\phi)$, an **orbital**, and $|\psi|^{2}$ is the probability density; there are no definite orbits. Four **quantum numbers** specify a state:

| Symbol | Name | Allowed values | Determines |
|---|---|---|---|
| $n$ | principal | $1,2,3,\dots$ | energy (in hydrogen): $E_n=-13.6/n^{2}$ eV, size |
| $\ell$ | orbital | $0,1,\dots,n-1$ | magnitude of orbital angular momentum $L=\sqrt{\ell(\ell+1)}\,\hbar$, shape |
| $m_\ell$ | magnetic | $-\ell,\dots,+\ell$ ($2\ell+1$ values) | $z$-component $L_z=m_\ell\hbar$ |
| $m_s$ | spin | $\pm\tfrac12$ | $z$-component of spin $S_z=m_s\hbar$ |

Subshells are labeled by letter: $\ell=0,1,2,3$ are $s,p,d,f$. The $1s$ state is spherical; $2p$ has a dumbbell shape; $|\psi|^{2}$ has $n-1-\ell$ radial nodes.

**Counting states.** A shell $n$ contains $\sum_{\ell=0}^{n-1}(2\ell+1)=n^{2}$ orbitals; with two spin states, $2n^{2}$ electron states. So the K, L, M, N shells ($n=1,2,3,4$) hold at most $2,8,18,32$ electrons. A subshell $\ell$ holds $2(2\ell+1)$ electrons: $s$:2, $p$:6, $d$:10, $f$:14.

**Spin.** The electron has an intrinsic angular momentum (spin) of magnitude $\sqrt{s(s+1)}\hbar$ with $s=\tfrac12$, with a corresponding magnetic moment. Evidence: the Stern–Gerlach experiment (a beam of silver atoms splits into two) and the doublet structure of spectral lines.

**Selection rules.** Photon emission or absorption (electric dipole) changes $\ell$ by $\Delta\ell=\pm1$ and $m_\ell$ by $0,\pm1$. This is why $2s\to1s$ is forbidden (the $2s$ state is metastable, with lifetime about 0.1 s versus $10^{-9}$ s for allowed transitions) and is the reason metastable states exist for lasers.

**Zeeman effect.** In a magnetic field $B$ the energy of a state shifts by $\Delta E=m_\ell\mu_BB$ with the Bohr magneton $\mu_B=e\hbar/2m_e=9.27\times10^{-24}$ J/T, splitting lines into several components. (Orbital magnetic moment of a Bohr orbit: $\mu=IA=\tfrac12 evr=n\mu_B$.)

### The Pauli exclusion principle and the periodic table
**No two electrons in an atom can have the same set of four quantum numbers** $(n,\ell,m_\ell,m_s)$ (Pauli, 1925). Without it all electrons would drop to the $1s$ level and there would be no chemistry. Electrons fill the available states from the lowest energy upward (the *aufbau* order: $1s,2s,2p,3s,3p,4s,3d,4p,5s,\dots$), because in many-electron atoms the energy depends on $\ell$ as well as $n$ (the inner electrons *screen* the nuclear charge, and low-$\ell$ states penetrate closer to the nucleus). Examples:

| Element | $Z$ | Configuration |
|---|---|---|
| H | 1 | $1s^{1}$ |
| He | 2 | $1s^{2}$ (closed shell, inert) |
| C | 6 | $1s^{2}2s^{2}2p^{2}$ |
| Ne | 10 | $1s^{2}2s^{2}2p^{6}$ |
| Na | 11 | $[\text{Ne}]3s^{1}$ |
| Fe | 26 | $[\text{Ar}]4s^{2}3d^{6}$ |

Elements with the same number of outer electrons (the same column) have similar chemistry: Na, K (alkali metals; one $s$ electron) and the inert gases (filled shells).

---

## 5. X-Rays and Moseley's Law

**Production.** In an X-ray tube, electrons are accelerated through a potential difference $V$ (typically 10–150 kV) and strike a metal target (anode). The spectrum has two parts.

![X-ray spectrum](assets/ch037-xray.svg)

1. **Continuous spectrum (bremsstrahlung, "braking radiation").** The electrons are decelerated in the target and emit photons with a continuous range of energies up to the full kinetic energy $eV$. Therefore there is a sharp minimum wavelength (the Duane–Hunt limit)
$$eV=\frac{hc}{\lambda_{\min}}\;\Rightarrow\;\lambda_{\min}=\frac{hc}{eV}=\frac{1240\ \text{eV·nm}}{V\ (\text{volts})}.$$
It is independent of the target material, and it is the photoelectric effect run backwards ([Chapter 36](036-quantum-photons.md)).
2. **Characteristic lines.** If the bombarding electron knocks an electron out of an inner ($K$) shell of a target atom, an electron from a higher shell falls into the vacancy and emits an X-ray photon with the energy difference. $K_\alpha$ is the $n=2\to1$ transition and $K_\beta$ the $3\to1$ transition. They depend only on the target element, not on $V$ (as long as $V$ is large enough to remove the K electron).

### Moseley's law
Moseley (1913) measured $K_\alpha$ frequencies for many elements and found
$$\sqrt f=a(Z-1),\qquad f=\tfrac34cR\,(Z-1)^{2}.$$
**Derivation (Bohr model).** The electron dropping into the K shell sees the nucleus (charge $Ze$) screened by the one remaining K electron ($1s$), so the effective charge is $(Z-1)e$. Then
$$hf=13.6\ \text{eV}\,(Z-1)^{2}\left(1-\frac14\right)=10.2\ \text{eV}\,(Z-1)^{2}.$$
For copper ($Z=29$) $E_{K\alpha}=10.2\times28^{2}=8.0$ keV, $\lambda=0.155$ nm (observed 0.154 nm). Moseley's law showed that $Z$ (the nuclear charge) rather than atomic mass orders the periodic table, resolving anomalies (Co and Ni, Ar and K) and predicting missing elements (Z = 43, 61, 72, 75).

**Uses.** Medical radiography (the absorption of X-rays increases strongly with $Z$, so bone stands out against tissue), CT scanning, crystallography (X-ray wavelength is comparable to atomic spacing: Bragg's law $2d\sin\theta=n\lambda$), airport security, X-ray fluorescence.

---

## 6. Lasers

**LASER** stands for Light Amplification by Stimulated Emission of Radiation. There are three ways a photon of energy $hf=E_2-E_1$ can interact with an atom.

1. **Absorption:** an atom in state 1 absorbs a photon and moves to state 2.
2. **Spontaneous emission:** an atom in state 2 decays to 1 at random, emitting a photon in a random direction and phase. Lifetimes are typically $10^{-8}$ s.
3. **Stimulated emission (Einstein, 1917):** a passing photon of the matching energy induces an excited atom to emit a second photon with *identical frequency, phase, polarization and direction*. The light is amplified coherently.

Absorption and stimulated emission are equally likely per atom (Einstein coefficients $B_{12}=B_{21}$). So whether a medium amplifies or absorbs depends on which level has more atoms. In thermal equilibrium (Boltzmann distribution)
$$\frac{N_2}{N_1}=e^{-(E_2-E_1)/kT}\ll1,$$
so ordinary matter absorbs. A laser needs a **population inversion** ($N_2\gt N_1$), created by **pumping** (flash lamp, electrical discharge or another laser).

![Three-level laser](assets/ch037-laser.svg)

**Three-level scheme (ruby, 694.3 nm).** Atoms are pumped from the ground level $E_1$ to a broad band $E_3$, then decay quickly and without radiation to a long-lived (**metastable**) level $E_2$ (lifetime ms). Since $E_2$ empties slowly, atoms accumulate there until $N_2\gt N_1$. In a four-level system (He–Ne, Nd:YAG) the lower laser level empties fast, so inversion is easier.

**Optical cavity.** The medium sits between two mirrors, one partly transmitting. Photons travelling along the axis stimulate more photons and make many passes; those off-axis escape. Standing waves require $2L=m\lambda$, giving longitudinal modes spaced by $\Delta f=c/2L$.

**Properties:** highly monochromatic, coherent, directional (small divergence $\sim\lambda/D$) and intense. **Applications:** barcode scanners, optical fibre communications, surgery and eye correction, cutting and welding, holography, interferometry (LIGO), laser cooling of atoms, and fusion research.

---

## 7. The Franck–Hertz Experiment (1914)

Franck and Hertz showed directly that atomic energy levels exist by bombarding atoms with electrons rather than with light. In a tube containing mercury vapour at low pressure, electrons from a heated cathode are accelerated by a variable voltage $V$ toward a grid; beyond the grid a small retarding potential (about 0.5 V) sits in front of the collector plate.

- For $V$ less than 4.9 V, the electrons collide elastically with the heavy Hg atoms, losing almost no energy, and the collector current rises with $V$.
- At $V=4.9$ V an electron reaches the energy needed to excite Hg from its ground state to its first excited state. It then loses nearly all of its kinetic energy in an *inelastic* collision near the grid, cannot overcome the retarding potential, and the current **drops sharply**.
- The current rises again, then dips at $9.8$ V ($2\times4.9$, when electrons can excite an atom halfway and again near the grid), at $14.7$ V, and so on: the minima are separated by 4.9 V.

![Franck–Hertz curve](assets/ch037-franck-hertz.svg)

The Hg vapour glows in the ultraviolet at $\lambda=hc/(4.9\ \text{eV})=253$ nm (observed 254 nm) from the atoms relaxing back to the ground state, which confirmed that the 4.9 eV loss is a quantized atomic energy gap. Franck and Hertz received the 1925 Nobel Prize.

---

## Worked Examples

### Example 1 — Closest approach in Rutherford scattering

A 5.0 MeV $\alpha$ particle moves directly toward a gold nucleus ($Z=79$). Find the distance of closest approach and the impact parameter for a $60^\circ$ deflection.

**Given:**
- $K=5.0$ MeV
- $ke^{2}=1.44$ MeV·fm
- $Z=79$, $\theta=60^\circ$

**Find:**
- Closest approach $d$
- Impact parameter $b$

**Solution:**

**Step 1 — Closest approach (head-on).** All kinetic energy becomes Coulomb potential energy.

$$d=\frac{2Zke^{2}}{K}=\frac{2(79)(1.44\ \text{MeV·fm})}{5.0\ \text{MeV}}=45.5\ \text{fm}$$

**Step 2 — Impact parameter for $\theta=60^\circ$.**

$$b=\frac d2\cot\frac\theta2=\frac{45.5}{2}\cot30^\circ=22.75\times1.732=39.4\ \text{fm}$$

**Check:** The gold nuclear radius is about 7 fm, so the $\alpha$ stays well outside the nucleus and Coulomb scattering applies. Larger $b$ means smaller $\theta$, so a gentler deflection than head-on ✓.

**Answer:** $d=45.5$ fm, $b=39.4$ fm.

### Example 2 — Bohr orbits of hydrogen

Find for $n=1$ and $n=3$ the radius, speed, and for $n=1$ the orbital period and equivalent current.

**Given:**
- $a_0=0.0529$ nm
- $v_1=2.19\times10^{6}$ m/s

**Find:**
- $r_1$, $r_3$
- $v_1$, $v_3$
- $T_1$ and $I$ for $n=1$

**Solution:**

**Step 1 — Radii.** They scale as $n^{2}$.

$$r_n=n^{2}a_0$$

$$r_1=0.0529\ \text{nm},\qquad r_3=9(0.0529)=0.476\ \text{nm}$$

**Step 2 — Speeds.** They scale as $1/n$.

$$v_n=\frac{v_1}{n}\ \Rightarrow\ v_3=\frac{2.19\times10^{6}}{3}=7.3\times10^{5}\ \text{m/s}$$

**Step 3 — Period for $n=1$.**

$$T_1=\frac{2\pi r_1}{v_1}=\frac{2\pi(5.29\times10^{-11})}{2.19\times10^{6}}=1.52\times10^{-16}\ \text{s}$$

**Step 4 — Equivalent current.** One electron charge per period.

$$I=\frac{e}{T_1}=\frac{1.602\times10^{-19}}{1.52\times10^{-16}}=1.05\times10^{-3}\ \text{A}$$

**Check:** A milliampere current in a loop of radius 53 pm gives a field at the nucleus of

$$B=\frac{\mu_0I}{2r_1}=12.5\ \text{T}$$

a strong field, as expected on an atomic scale ✓.

**Answer:** $r_1=0.0529$ nm, $r_3=0.476$ nm, $v_3=7.3\times10^{5}$ m/s, $T_1=1.52\times10^{-16}$ s, $I=1.05$ mA.

### Example 3 — Hα line

Compute the wavelength of the Balmer $H_\alpha$ line ($3\to2$).

**Given:**
- $R=1.097\times10^{7}$ m⁻¹
- $n_i=3$, $n_f=2$

**Find:** wavelength $\lambda$.

**Solution:**

**Step 1 — Rydberg formula.**

$$\frac1\lambda=R\left(\frac14-\frac19\right)=(1.097\times10^{7})(0.13889)=1.5236\times10^{6}\ \text{m}^{-1}$$

$$\lambda=656.3\ \text{nm}$$

**Step 2 — Cross-check with energies.**

$$\Delta E=13.6\left(\frac14-\frac19\right)=1.89\ \text{eV}$$

$$\lambda=\frac{1240}{1.89}=656\ \text{nm}$$

**Check:** The line is red, as observed ✓.

**Answer:** $\lambda=656.3$ nm.

### Example 4 — Series limits

Find (a) the longest and shortest wavelengths of the Lyman series, (b) the shortest Balmer wavelength, and (c) the longest Paschen wavelength.

**Given:** $R=1.097\times10^{7}$ m⁻¹.

**Find:**
- Lyman: longest and shortest $\lambda$
- Balmer: shortest $\lambda$
- Paschen: longest $\lambda$

**Solution:**

**Step 1 — (a) Lyman, longest ($2\to1$).**

$$\frac1\lambda=R\left(\frac34\right)\ \Rightarrow\ \lambda=\frac{1}{0.75\times1.097\times10^{7}}=121.5\ \text{nm}$$

**Step 2 — (a) Lyman, shortest ($\infty\to1$).**

$$\lambda=\frac1R=91.2\ \text{nm}$$

**Step 3 — (b) Balmer limit ($\infty\to2$).**

$$\lambda=\frac4R=364.7\ \text{nm}$$

**Step 4 — (c) Paschen, longest ($4\to3$).**

$$\frac1\lambda=R\left(\frac19-\frac1{16}\right)=R(0.04861)\ \Rightarrow\ \lambda=1875\ \text{nm}$$

**Check:** Lyman is entirely ultraviolet (discovered in 1906–14), Balmer lies between 364.7 and 656.3 nm, and Paschen is infrared ✓.

**Answer:** Lyman $91.2$–$121.5$ nm; Balmer limit $364.7$ nm; Paschen longest $1875$ nm.

### Example 5 — Hydrogen-like ion

Find the $3\to2$ wavelength and the ionization energy of He⁺.

**Given:** $Z=2$.

**Find:**
- $\lambda_{3\to2}$
- Ionization energy from $n=1$

**Solution:**

**Step 1 — Transition energy.** Energies scale as $Z^{2}$.

$$\Delta E=13.6\times4\times\left(\frac14-\frac19\right)=54.4\times0.13889=7.56\ \text{eV}$$

**Step 2 — Wavelength.**

$$\lambda=\frac{1240}{7.56}=164\ \text{nm}$$

**Step 3 — Ionization energy.**

$$E_{\text{ion}}=13.6\times4=54.4\ \text{eV}$$

**Check:** $Z^{2}=4$ times the hydrogen $H_\alpha$ photon energy of 1.89 eV gives 7.56 eV (ultraviolet) ✓.

**Answer:** $\lambda=164$ nm, $E_{\text{ion}}=54.4$ eV.

### Example 6 — Excitation by electron collisions

Electrons of kinetic energy 12.8 eV pass through hydrogen gas in its ground state. Which spectral lines can be emitted?

**Given:** $K=12.8$ eV, hydrogen in $n=1$.

**Find:** the possible emission lines.

**Solution:**

**Step 1 — Excitation energies from $n=1$.** An electron can transfer up to its full energy.

| Level | Energy needed (eV) | Reachable? |
|---|---|---|
| $n=2$ | 10.2 | yes |
| $n=3$ | 12.09 | yes |
| $n=4$ | 12.75 | yes ($12.75\le12.8$) |
| $n=5$ | 13.06 | no |

**Step 2 — Possible transitions from $n\le4$.** Six lines:

- Lyman: $2\to1$ (121.5 nm), $3\to1$ (102.6 nm), $4\to1$ (97.2 nm)
- Balmer: $3\to2$ (656.3 nm), $4\to2$ (486.2 nm)
- Paschen: $4\to3$ (1875 nm)

**Check:** Ionization (13.6 eV) is not reached, so no free–bound continuum appears ✓.

**Answer:** Six lines, from $n=4$ down: $4\to3$, $4\to2$, $4\to1$, $3\to2$, $3\to1$, $2\to1$.

### Example 7 — Moseley and K-alpha of copper

Estimate $E_{K\alpha}$ and $\lambda$ for copper ($Z=29$) and for an X-ray tube at 30 kV find $\lambda_{\min}$.

**Given:**
- $Z=29$
- $V=30$ kV

**Find:**
- $E_{K\alpha}$ and $\lambda_{K\alpha}$
- $\lambda_{\min}$

**Solution:**

**Step 1 — Moseley's law.**

$$E=10.2(Z-1)^{2}=10.2\times784=7.997\ \text{keV}$$

**Step 2 — $K_\alpha$ wavelength.**

$$\lambda=\frac{1240}{7997}=0.155\ \text{nm}$$

**Step 3 — Short-wavelength cutoff.**

$$\lambda_{\min}=\frac{1240}{30\,000}=0.0413\ \text{nm}$$

**Check:** A 30 kV tube has electrons above 8 keV, so $K_\alpha$ lines appear on top of the continuum beginning at 0.0413 nm ✓.

**Answer:** $E_{K\alpha}=7.997$ keV, $\lambda=0.155$ nm, $\lambda_{\min}=0.0413$ nm.

### Example 8 — Photons in a laser pulse

A ruby laser emits a 0.50 J pulse of wavelength 694.3 nm lasting 20 ns. Find the photon energy, the number of photons and the peak power.

**Given:**
- $E_{\text{pulse}}=0.50$ J
- $\lambda=694.3$ nm
- $\Delta t=20$ ns

**Find:**
- Photon energy $E_\gamma$
- Number of photons $N$
- Peak power $P$

**Solution:**

**Step 1 — Photon energy.**

$$E_\gamma=\frac{1240}{694.3}=1.786\ \text{eV}=2.861\times10^{-19}\ \text{J}$$

**Step 2 — Number of photons.**

$$N=\frac{0.50}{2.861\times10^{-19}}=1.75\times10^{18}$$

**Step 3 — Peak power.**

$$P=\frac{0.50}{20\times10^{-9}}=2.5\times10^{7}\ \text{W}=25\ \text{MW}$$

**Check:** In thermal equilibrium at 300 K

$$\frac{N_2}{N_1}=e^{-1.786/0.02585}=10^{-30}$$

so there is *no* natural inversion, and pumping is essential ✓.

**Answer:** $E_\gamma=1.786$ eV, $N=1.75\times10^{18}$, $P=25$ MW.

### Example 9 — Franck–Hertz

In a mercury Franck–Hertz tube how many current minima appear for accelerating voltages up to 25 V, and what wavelength does the vapour emit?

**Given:**
- Excitation energy of Hg: 4.9 eV
- $V_{\max}=25$ V

**Find:**
- Number of minima
- Emitted wavelength

**Solution:**

**Step 1 — Minima at multiples of 4.9 V.**

$$4.9,\ 9.8,\ 14.7,\ 19.6,\ 24.5\ \text{V}$$

That is five minima.

**Step 2 — Emitted wavelength.**

$$\lambda=\frac{1240}{4.9}=253\ \text{nm}\ (\text{UV})$$

**Check:** UV is invisible, so a UV-sensitive detector is needed to see the glow ✓.

**Answer:** Five minima; $\lambda=253$ nm.

### Example 10 — Quantum numbers

(a) List all states with $n=2$. (b) Find the magnitude of the orbital angular momentum for $\ell=2$.

**Given:** $n=2$; $\ell=2$.

**Find:**
- Number and labels of $n=2$ states
- $|\vec L|$ for $\ell=2$

**Solution:**

**Step 1 — (a) Allowed orbitals for $n=2$.**

- $\ell=0$: $m_\ell=0$ (1 orbital)
- $\ell=1$: $m_\ell=-1,0,1$ (3 orbitals)

**Step 2 — (a) Include spin.** Two spin states each.

$$2(1+3)=8=2n^{2}\ \text{states}$$

**Step 3 — (b) Angular-momentum magnitude.**

$$L=\sqrt{\ell(\ell+1)}\,\hbar=\sqrt6\,(1.055\times10^{-34})=2.58\times10^{-34}\ \text{J·s}$$

**Check:** The allowed $L_z$ values for $\ell=2$ are $-2\hbar,\dots,2\hbar$; the maximum $2\hbar$ is less than $|L|=2.45\hbar$, so $\vec L$ can never point exactly along $z$ ✓.

**Answer:** (a) 8 states; (b) $L=2.58\times10^{-34}$ J·s.

### Example 11 — Calculus-flavoured: the correspondence principle

Compare the frequency of the photon emitted in the $n=100\to99$ transition of hydrogen with the classical orbital frequency of the electron at $n=100$.

**Given:**
- $v_n=v_1/n$, $r_n=n^{2}a_0$
- $n=100$

**Find:** $f_{\text{orb}}$ and $f_{\text{photon}}$.

**Solution:**

**Step 1 — Classical orbital frequency.**

$$f_{\text{orb}}=\frac{v}{2\pi r}=\frac{f_1}{n^{3}},\qquad f_1=\frac{v_1}{2\pi a_0}=6.58\times10^{15}\ \text{Hz}$$

$$f_{\text{orb}}(n=100)=6.58\times10^{9}\ \text{Hz}$$

**Step 2 — Photon energy.**

$$hf=13.6\ \text{eV}\left(\frac1{99^{2}}-\frac1{100^{2}}\right)=13.6\times2.030\times10^{-6}\ \text{eV}$$

$$f=\frac{13.606\ \text{eV}}{h}\times2.030\times10^{-6}=6.68\times10^{9}\ \text{Hz}$$

**Step 3 — Large-$n$ limit.**

$$\frac1{(n-1)^{2}}-\frac1{n^{2}}=\frac{2n-1}{n^{2}(n-1)^{2}}\to\frac2{n^{3}}$$

$$hf\to\frac{2(13.6)}{n^{3}}\ \Rightarrow\ f\to\frac{2hcR}{hn^{3}}=\frac{f_1}{n^{3}}$$

**Check:** The two frequencies differ by 1.5 % at $n=100$ and converge as $n\to\infty$ ✓.

**Answer:** $f_{\text{orb}}=6.58\times10^{9}$ Hz, $f_{\text{photon}}=6.68\times10^{9}$ Hz.

### Example 12 — Positronium

Find the ground-state energy of positronium (electron–positron pair) and the wavelength of its $2\to1$ line.

**Given:** $\mu=m_e/2$.

**Find:**
- $E_1$
- $\lambda_{2\to1}$

**Solution:**

**Step 1 — Energy scaling.** Energies scale with the reduced mass, here by $\tfrac12$.

$$E_n=-\frac{6.80}{n^{2}}\ \text{eV}\ \Rightarrow\ E_1=-6.80\ \text{eV}$$

**Step 2 — $2\to1$ transition.**

$$\Delta E_{2\to1}=6.80\times\frac34=5.10\ \text{eV}$$

$$\lambda=\frac{1240}{5.10}=243\ \text{nm}$$

**Check:** This is twice the Lyman-$\alpha$ wavelength of hydrogen ($2\times121.5=243$ nm) ✓.

**Answer:** $E_1=-6.80$ eV, $\lambda_{2\to1}=243$ nm.

---

## Common Mistakes
- Using the Bohr formula $E_n=-13.6/n^{2}$ for atoms with more than one electron, or forgetting the $Z^{2}$ factor for ions.
- Reversing the sign convention: $n_i\gt n_f$ for emission and $1/\lambda$ must be positive.
- Mixing up series: Lyman ends on $n=1$ (UV), Balmer on $n=2$ (visible), Paschen on $n=3$ (IR).
- Confusing the series limit ($n_i=\infty$) with the longest wavelength (smallest $\Delta n$).
- Taking the energy of the *nth orbit* as 13.6 eV$\times n^2$; energies *increase* (become less negative) with $n$ and orbit radii increase as $n^{2}$.
- Applying the formula $d=2kZe^{2}/K$ with $K$ in joules but $ke^{2}$ in MeV·fm: keep units consistent.
- Forgetting that $K_\alpha$ involves $(Z-1)$ rather than $Z$.
- Saying electrons "orbit" in definite paths in the quantum picture; orbitals are probability clouds.
- Thinking lasers are only "intense light": the essential feature is stimulated emission and population inversion.
- Counting electrons in a shell as $n^{2}$ rather than $2n^{2}$ (spin).
- In Franck–Hertz, thinking the current dips because electrons are absorbed rather than because they lose their energy in inelastic collisions and cannot overcome the retarding potential.

---

## Practice Sets

### Level A (basic)
1. Find the radius of the $n=2$ Bohr orbit in hydrogen and the energy of the $n=4$ level.
2. How much energy is needed to ionize a hydrogen atom from the $n=2$ state?
3. Find the wavelength of the $H_\beta$ line ($4\to2$).
4. Find the wavelength of the Lyman series limit.
5. A 4.0 MeV $\alpha$ particle is fired head-on at a gold nucleus ($Z=79$). Find the distance of closest approach.
6. What is the speed of the electron in the ground state of hydrogen, as a fraction of $c$?
7. Find the ionization energy of He⁺.
8. How many electrons can fill the $n=3$ shell? How many can occupy the $d$ subshell?
9. List the allowed values of $\ell$ for $n=4$, and the number of $m_\ell$ values for $\ell=3$.
10. Find the magnitude of the orbital angular momentum for $\ell=2$.
11. Use Moseley's law ($E=10.2(Z-1)^{2}$ eV) to find the $K_\alpha$ wavelength of copper.
12. Find the photon energy of a 694.3 nm ruby laser.

### Level B (standard)
1. A hydrogen atom is excited to $n=5$. (a) How many different spectral lines can be emitted as it returns to the ground state? (b) Find the longest and shortest wavelengths among them.
2. Electrons of kinetic energy 12.5 eV pass through hydrogen gas initially in the ground state. Which spectral lines are possible?
3. For the ground state of hydrogen, find the orbital period, the equivalent current, and the magnetic field produced at the nucleus.
4. Find the wavelength of the $3\to2$ line of He⁺ and the ground-state energy of Li²⁺.
5. Find the ground-state energy of positronium and the wavelength of its $2\to1$ transition.
6. A 7.7 MeV $\alpha$ particle and a 7.7 MeV proton are fired head-on at gold ($Z=79$). Find each distance of closest approach.
7. The $K_\alpha$ line of an unknown element has $\lambda=0.1659$ nm. Use Moseley's law ($E=10.2(Z-1)^{2}$ eV) to identify $Z$.
8. An X-ray tube operates at 40 kV. Find the minimum wavelength and the maximum photon energy.
9. A ruby laser pulse has energy 0.50 J and lasts 20 ns ($\lambda=694.3$ nm). Find the number of photons and the peak power.
10. At 300 K, what is the ratio of populations $N_2/N_1$ for levels separated by 1.786 eV? Explain what this means for laser operation.
11. In a mercury Franck–Hertz tube with accelerating voltage up to 15 V, how many current minima are seen, and at what voltages? What wavelength is emitted?
12. Write all possible sets of $(n,\ell,m_\ell,m_s)$ for the $2p$ subshell. Write the ground-state configuration of iron ($Z=26$).

### Level C (challenge)
1. Taking account of the finite proton and deuteron masses, find the Rydberg constants $R_H$ and $R_D$ (given $R_\infty=1.0974\times10^{7}$ m⁻¹, $m_p/m_e=1836$, $m_d/m_e=3670$) and the difference in $H_\alpha$ wavelengths for hydrogen and deuterium.
2. **Rutherford.** Derive the relation $b=\dfrac d2\cot\dfrac\theta2$ using conservation of energy and angular momentum for a repulsive Coulomb force, where $d=2kZe^{2}/K$. Use it to find the impact parameter at which a 5.0 MeV $\alpha$ is scattered by $90^\circ$ from gold.
3. **Correspondence.** Show that for large $n$ the frequency of the photon emitted in the Bohr transition $n\to n-1$ approaches the classical orbital frequency of the electron.
4. **Muonic hydrogen.** A muon (mass $207m_e$) is captured by a proton. Find the reduced mass, the Bohr radius and ground-state energy of muonic hydrogen.
5. **Recoil.** A hydrogen atom (mass $1.67\times10^{-27}$ kg) at rest absorbs a photon and is excited from $n=1$ to $n=2$. Find the recoil speed and the extra energy the photon needs to carry because of the recoil.
6. Moseley's law: the $K_\alpha$ wavelength for iron ($Z=26$) is 0.1937 nm. Use the law $\sqrt f\propto Z-1$ to find the atomic number of an element with $K_\alpha=0.1659$ nm.
7. A He–Ne laser cavity has length 30 cm and wavelength 633 nm. Find the mode spacing, the number of half-wavelengths that fit in the cavity, and the number of longitudinal modes in a gain width of 1.5 GHz.
8. In the Franck–Hertz experiment with hydrogen atoms (mass $M$) and electrons (mass $m$), show that the threshold kinetic energy for exciting an atom by an energy $\Delta E$ is $K_{\text{th}}=\Delta E(1+m/M)$, and compute it for $\Delta E=10.2$ eV.

---

## Chapter Summary
- Thomson's plum pudding could not account for Rutherford's large-angle $\alpha$ scattering; the atom has a tiny, dense, positively charged nucleus. Closest approach $d=2kZe^{2}/K$; $b=(d/2)\cot(\theta/2)$.
- Bohr's postulates: stationary orbits with $L=n\hbar$, radiation only in jumps $hf=E_i-E_f$.
- Hydrogen-like atoms: $r_n=n^{2}a_0/Z$, $v_n=Z\alpha c/n$, $E_n=-13.6Z^{2}/n^{2}$ eV; $E=-K=U/2$.
- Spectral series: $1/\lambda=R(1/n_f^{2}-1/n_i^{2})$: Lyman (UV), Balmer (visible), Paschen (IR); use $hc=1240$ eV·nm.
- The quantum atom is described by $n,\ell,m_\ell,m_s$; Pauli exclusion principle gives shell capacities $2n^{2}$ and the periodic table.
- X-rays: continuous spectrum with $\lambda_{\min}=hc/eV$ and characteristic lines; Moseley's law $\sqrt f\propto(Z-1)$.
- Lasers use stimulated emission and population inversion in a resonant cavity; the light is coherent, monochromatic and directional.
- Franck–Hertz: inelastic collisions at multiples of 4.9 V in mercury establish discrete atomic levels.

---

## Formula Sheet
| Quantity | Formula | Notes |
|---|---|---|
| Closest approach | $d=\dfrac{2kZe^{2}}K$ | $ke^{2}=1.44$ MeV·fm |
| Impact parameter | $b=\dfrac d2\cot\dfrac\theta2$ | |
| Bohr radius | $a_0=\dfrac{\hbar^{2}}{m_eke^{2}}=0.0529$ nm | |
| Orbit radius | $r_n=\dfrac{n^{2}}Za_0$ | |
| Orbit speed | $v_n=\dfrac Zn\alpha c$ | $\alpha=1/137$ |
| Energy | $E_n=-13.6\ \text{eV}\,\dfrac{Z^{2}}{n^{2}}$ | |
| Rydberg formula | $\dfrac1\lambda=R\left(\dfrac1{n_f^{2}}-\dfrac1{n_i^{2}}\right)$ | $R=1.097\times10^{7}$ m⁻¹ |
| Photon energy | $hf=E_i-E_f$ | |
| Angular momentum | $L=n\hbar$ (Bohr); $L=\sqrt{\ell(\ell+1)}\hbar$ (QM) | |
| Shell capacity | $2n^{2}$; subshell $2(2\ell+1)$ | |
| X-ray cutoff | $\lambda_{\min}=hc/eV$ | |
| Moseley | $f=\tfrac34cR(Z-1)^{2}$, $E_{K\alpha}=10.2(Z-1)^{2}$ eV | |
| Reduced mass | $\mu=\dfrac{mM}{m+M}$ | replaces $m_e$ |
| Population ratio | $N_2/N_1=e^{-\Delta E/kT}$ | |
| Cavity modes | $\Delta f=c/2L$ | |
| Bohr magneton | $\mu_B=\dfrac{e\hbar}{2m_e}=9.27\times10^{-24}$ J/T | |

---

## Answer Key

### Level A
- **A1.** $r_2=4a_0=0.212$ nm, $E_4=-0.85$ eV
- **A2.** $3.40$ eV
- **A3.** $486$ nm
- **A4.** $91.2$ nm
- **A5.** $d=2(79)(1.44)/4.0=56.9$ fm
- **A6.** $v/c=1/137=0.0073$ ($2.19\times10^{6}$ m/s)
- **A7.** $54.4$ eV
- **A8.** $18$ electrons in the $n=3$ shell; $10$ in the $d$ subshell
- **A9.** $\ell=0,1,2,3$; $m_\ell$ has $2\ell+1=7$ values
- **A10.** $\sqrt6\hbar=2.58\times10^{-34}$ J·s
- **A11.** $E=7.997$ keV, $\lambda=0.155$ nm
- **A12.** $1.786$ eV

### Level B
- **B1.** (a) $\binom52=10$ lines; (b) longest $5\to4$: $4051$ nm, shortest $5\to1$: $94.9$ nm
- **B2.** Lines: $3\to1$ (102.6 nm), $2\to1$ (121.5 nm), $3\to2$ (656.3 nm)
  - Reachable levels: $n=2$ (10.2 eV) and $n=3$ (12.09 eV)
  - $n=4$ needs 12.75 eV
- **B3.** $T=1.52\times10^{-16}$ s, $I=1.05$ mA, $B=\mu_0I/2r=12.5$ T
- **B4.** $\lambda=164$ nm; $E_1(\text{Li}^{2+})=-13.6\times9=-122.4$ eV
- **B5.** $-6.80$ eV; $5.10$ eV; $243$ nm
- **B6.** $\alpha$: $d=2(79)(1.44)/7.7=29.5$ fm; proton: $79(1.44)/7.7=14.8$ fm
- **B7.** $Z=28$ (nickel); $E=7473$ eV
  - $(Z-1)^{2}=732.7$
  - $Z-1=27.07$
- **B8.** $\lambda_{\min}=0.0310$ nm, $E_{\max}=40$ keV
- **B9.** $N=1.75\times10^{18}$, $P=25$ MW
- **B10.** $N_2/N_1=e^{-69.1}\approx10^{-30}$
  - Essentially all atoms are in the ground state
  - A population inversion must be created by pumping
- **B11.** Three minima: 4.9, 9.8, 14.7 V; $\lambda=253$ nm
- **B12.** $2p$: six states; Fe: $1s^{2}2s^{2}2p^{6}3s^{2}3p^{6}4s^{2}3d^{6}$
  - $n=2$, $\ell=1$
  - $m_\ell=-1,0,1$
  - $m_s=\pm\tfrac12$

### Level C
- **C1.** $\Delta\lambda=0.18$ nm
  - $R_H=R_\infty/(1+1/1836)=1.09678\times10^{7}$ m⁻¹
  - $R_D=R_\infty/(1+1/3670)=1.09707\times10^{7}$ m⁻¹
  - $\lambda_H=656.47$ nm, $\lambda_D=656.29$ nm
- **C2.** $b=\tfrac d2\cot(\theta/2)$; for $\theta=90^\circ$, $b=d/2=22.8$ fm
  - Energy: $\tfrac12mv_0^{2}=\tfrac12mv_\infty^{2}$ at infinity
  - Angular momentum $mv_0b$ is fixed
  - The hyperbola's asymptotes give $\tan(\theta/2)=kZ(2e)e/(mv_0^{2}b)=d/2b$
- **C3.** Both frequencies tend to $\dfrac{v_1}{2\pi a_0n^{3}}$
  - Bohr: $f=\dfrac{13.6Z^2\,\text{eV}}{h}\dfrac{2n-1}{n^{2}(n-1)^{2}}\to\dfrac{2(13.6)}{hn^{3}}$
  - Classical: $f=\dfrac{v}{2\pi r}=\dfrac{v_1/n}{2\pi a_0n^{2}}$
  - Check: $E_1=\tfrac12mv_1^{2}$ and $L=\hbar$ give $f_1=2|E_1|/h=v_1/2\pi a_0$
- **C4.** $\mu=186\,m_e$, $a=284$ fm, $E_1=-2.53$ keV
  - $\mu=207(1836)/(207+1836)\,m_e=186\,m_e$
  - $a=a_0/186=2.84\times10^{-4}$ nm
  - $E_1=-13.6\times186$ eV
- **C5.** $v=3.26$ m/s; extra energy $5.5\times10^{-8}$ eV (the photon needs $10.2000000554$ eV)
  - $v=hf/(Mc)\approx(10.2\ \text{eV})/(938\ \text{MeV})\times c$
  - Extra energy $=(hf)^{2}/2Mc^{2}$
- **C6.** $Z=28$ (Ni)
  - $\sqrt{\lambda_{\text{Fe}}/\lambda_X}=(Z_X-1)/(Z_{\text{Fe}}-1)=1.0805$
  - $Z_X-1=27.0$
- **C7.** Mode spacing $500$ MHz; $m=9.48\times10^{5}$; $3$ modes
  - $\Delta f=c/2L=500$ MHz
  - $m=2L/\lambda=9.48\times10^{5}$
  - $1.5\ \text{GHz}/500\ \text{MHz}=3$
- **C8.** $K=10.2056$ eV
  - Only the CM-frame kinetic energy, $\tfrac{M}{m+M}K$, can be converted
  - Set $\tfrac M{M+m}K=\Delta E$
  - $K=\Delta E(1+m/M)=10.2(1+5.45\times10^{-4})$
