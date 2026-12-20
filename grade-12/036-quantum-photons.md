# Chapter 36 — Photons, the Photoelectric Effect and Matter Waves
*Grade 12*

## Learning Goals
By the end of this chapter you will be able to:
- Explain the ultraviolet catastrophe, state Planck's quantum hypothesis and use Wien's law and the Stefan–Boltzmann law for blackbodies.
- Describe the photoelectric effect, explain why the wave model fails, and use Einstein's equation $K_{\max}=hf-\phi$ with stopping potential, threshold frequency and work function; read and plot the standard graphs.
- Use the photon's energy $E=hf$ and momentum $p=h/\lambda$ (including radiation pressure).
- Derive the Compton shift $\Delta\lambda=(h/m_ec)(1-\cos\theta)$ and apply it.
- Use the de Broglie relation $\lambda=h/p$ and explain electron diffraction (Davisson–Germer).
- State the Heisenberg uncertainty principle and use it for estimates.
- Interpret a wave function and its probability density, and solve the infinite square well (particle in a box), including normalization.
- Explain wave–particle duality and complementarity at a conceptual level.

## Key Terms
**blackbody**, **Planck's constant** $h$, **quantum**, **Wien's displacement law**, **Stefan–Boltzmann law**, **photon**, **photoelectric effect**, **work function**, **threshold frequency**, **stopping potential**, **Compton effect**, **Compton wavelength**, **de Broglie wavelength**, **wave–particle duality**, **uncertainty principle**, **wave function**, **probability density**, **normalization**, **particle in a box**, **zero-point energy**.

---

## 1. Blackbody Radiation and the Birth of the Quantum

A **blackbody** absorbs all radiation falling on it. When hot it emits a continuous spectrum whose shape depends *only on temperature*, not on the material: the glowing interior of a furnace, a star, or a tiny hole in a hot cavity are all good approximations. The sequence of colours of heated iron (dull red, orange, yellow-white) is blackbody behaviour.

### Experimental laws
- **Stefan–Boltzmann law:** total power radiated per unit area is $P/A=\sigma T^{4}$ (for a blackbody; multiply by emissivity $e$ for other surfaces), with $\sigma=5.67\times10^{-8}$ W·m⁻²·K⁻⁴. For a sphere of radius $R$, $P=4\pi R^{2}\sigma T^{4}$.
- **Wien's displacement law:** the wavelength of peak emission satisfies $\lambda_{\max}T=2.898\times10^{-3}$ m·K. Doubling $T$ halves $\lambda_{\max}$.

For the Sun ($T\approx5800$ K) $\lambda_{\max}=500$ nm; the human eye evolved to be most sensitive there. Skin ($\approx305$ K) peaks near $9.5\ \mu$m (infrared).

![Blackbody spectra](assets/ch036-blackbody.svg)

### The ultraviolet catastrophe
Classical physics (equipartition, with each standing wave mode in the cavity having average energy $kT$) gave the Rayleigh–Jeans law, spectral energy density $u(\lambda)=8\pi kT/\lambda^{4}$. It matches experiment at long wavelengths, but grows without limit as $\lambda\to0$: the total radiated energy would be infinite. Nature does not do this.

### Planck's hypothesis (1900)
Planck assumed that the oscillators in the cavity walls can only have energies that are integer multiples of $hf$,
$$E_n=nhf,\qquad n=0,1,2,\dots,\qquad h=6.626\times10^{-34}\ \text{J·s}.$$
At temperature $T$ the probability of energy $E_n$ is proportional to the Boltzmann factor $e^{-E_n/kT}$. With $x=e^{-hf/kT}$ the average energy per mode is
$$\langle E\rangle=\frac{\sum_{n}nhf\,x^{n}}{\sum_{n}x^{n}}=\frac{hf\,x/(1-x)^{2}}{1/(1-x)}=\frac{hf\,x}{1-x}=\frac{hf}{e^{hf/kT}-1}.$$
Multiplying by the number of modes per unit volume per wavelength, $8\pi/\lambda^{4}$, gives **Planck's law**
$$u(\lambda)=\frac{8\pi hc}{\lambda^{5}}\,\frac{1}{e^{hc/\lambda kT}-1}.$$

**Why it works.**
- If $hf\ll kT$ (long wavelength) then $e^{hf/kT}-1\approx hf/kT$ and $\langle E\rangle\to kT$: the Rayleigh–Jeans law is recovered.
- If $hf\gg kT$ (short wavelength) then $\langle E\rangle\to hf\,e^{-hf/kT}\to0$: high-energy modes are "frozen out" because the energy quantum is too large for the thermal energy $kT$ to excite. This removes the catastrophe.
- Maximizing $u(\lambda)$ gives Wien's law with $\lambda_{\max}T=hc/(4.965\,k)=2.898\times10^{-3}$ m·K, and integrating over all wavelengths gives $\sigma=2\pi^{5}k^{4}/(15h^{3}c^{2})$, in perfect agreement with experiment. The constant $h$ is fitted from the data.

Planck regarded quantization as a property of the wall oscillators. It was Einstein (1905) who proposed that the radiation itself is quantized.

---

## 2. The Photoelectric Effect

When light shines on a clean metal surface in vacuum, electrons are ejected (**photoelectrons**). Experiments (Hertz, Lenard, Millikan) with a phototube — a metal emitter and a collector in an evacuated tube — find:

1. **Threshold frequency.** Below a minimum frequency $f_0$ characteristic of the metal, *no* electrons are emitted regardless of how intense the light is.
2. **Instantaneous emission.** Electrons are emitted with no measurable delay (less than $10^{-9}$ s), even for very dim light above $f_0$.
3. **Intensity affects the number, not the energy.** The photocurrent (number of electrons per second) is proportional to intensity; the maximum kinetic energy of the electrons does not depend on intensity.
4. **Frequency affects the energy.** The maximum kinetic energy increases linearly with frequency.

### Why the wave picture fails
A classical wave spreads its energy over the whole wavefront, so a dim wave should need a long time to deliver enough energy to one electron and the electron energy should depend on intensity; and any frequency should work given enough intensity. All four observations contradict this.

### Einstein's photon explanation
Light of frequency $f$ is made of **photons**, each of energy $E=hf$. An electron absorbs one whole photon (all or none). To leave the metal it must supply the **work function** $\phi$ (the minimum energy to escape, a property of the material). Energy conservation for the most energetic electrons (those at the top of the occupied levels, which lose no energy on the way out):
$$\boxed{K_{\max}=hf-\phi}$$
- Threshold: $K_{\max}=0$ gives $f_0=\phi/h$, i.e. $\lambda_0=hc/\phi$.
- **Stopping potential** $V_0$: the reverse voltage at which even the fastest electron is stopped: $eV_0=K_{\max}$. So
$$eV_0=hf-\phi\quad\Longrightarrow\quad V_0=\frac hef-\frac\phi e.$$

![Stopping potential versus frequency](assets/ch036-stopping-potential.svg)

A plot of $V_0$ against $f$ is a **straight line** whose slope is $h/e$ (the same for every metal), whose $f$-intercept is $f_0=\phi/h$ and whose $V_0$-intercept is $-\phi/e$. Different metals give *parallel* lines. Millikan's careful measurements (1914–16) confirmed this and gave $h$ with about 0.5 % accuracy, even though he had set out to disprove Einstein.

![Photocurrent versus voltage](assets/ch036-pe-iv.svg)

At large positive collector voltage all emitted electrons are collected and the current saturates at a value proportional to intensity. As the voltage is made negative, current falls to zero at $-V_0$; a brighter beam of the same frequency has a larger saturation current but the same $V_0$.

### Useful numbers
In energy units of electron-volts, $hc=1240$ eV·nm (more precisely $1239.84$ eV·nm), so a photon of wavelength $\lambda$ (nm) has $E=1240/\lambda$ eV. Typical work functions: Cs 2.1 eV, Na 2.3 eV, Zn 4.3 eV, Cu 4.7 eV, Pt 5.6 eV.

### Applications
Photocells and phototubes, light meters, night-vision image intensifiers, photomultiplier tubes and digital camera sensors (the internal photoelectric effect, [Chapter 39](039-semiconductors.md)).

---

## 3. Photons: Energy, Momentum and Radiation Pressure

Photons are massless and move at $c$, so (from [Chapter 35](035-relativity.md)) $E=pc$ and
$$E=hf=\frac{hc}{\lambda},\qquad p=\frac Ec=\frac hf\cdot\frac fc=\frac h\lambda=\hbar k,$$
with $\hbar=h/2\pi=1.055\times10^{-34}$ J·s and $k=2\pi/\lambda$.

**Photon number.** A beam of power $P$ and wavelength $\lambda$ carries $N=P/(hf)=P\lambda/(hc)$ photons per second.

**Radiation pressure.** Light of intensity $I$ hitting a surface perpendicularly delivers momentum at rate $I A/c$ per area $A$. For a perfect absorber, force $F=IA/c$ and pressure $I/c$. For a perfect reflector the momentum change per photon is $2p$, so pressure is $2I/c$. Sunlight at Earth ($I=1.36$ kW/m²) gives $4.5\ \mu$Pa on a black surface; the effect drives comet tails and is exploited by solar sails.

---

## 4. The Compton Effect

In 1923 Compton scattered X-rays from electrons in graphite and found that the scattered radiation contained a second, **longer** wavelength that depends on the scattering angle $\theta$ but not on the target material or the incident wavelength. A classical wave would scatter without changing wavelength. The photon picture explains it as a *collision* of a photon with an electron that is effectively free and at rest (the X-ray photon energy of tens of keV is far larger than the few-eV binding energy).

### Derivation
A photon of wavelength $\lambda$ (energy $hc/\lambda$, momentum $h/\lambda$) strikes an electron at rest and scatters at angle $\theta$ with wavelength $\lambda'$. The electron recoils with momentum $p$ at angle $\phi$ and total energy $E_e$.

![Compton scattering geometry](assets/ch036-compton.svg)

Conservation of energy (relativistic):
$$\frac{hc}{\lambda}+m_ec^{2}=\frac{hc}{\lambda'}+E_e.$$
Conservation of momentum components:
$$\frac h\lambda=\frac h{\lambda'}\cos\theta+p\cos\phi,\qquad 0=\frac h{\lambda'}\sin\theta-p\sin\phi.$$
Eliminate $\phi$ by squaring and adding: $p^{2}=\dfrac{h^{2}}{\lambda^{2}}+\dfrac{h^{2}}{\lambda'^{2}}-\dfrac{2h^{2}}{\lambda\lambda'}\cos\theta$.

From energy conservation, $E_e=m_ec^{2}+hc\left(\dfrac1\lambda-\dfrac1{\lambda'}\right)$ and the relativistic relation $E_e^{2}=p^{2}c^{2}+m_e^{2}c^{4}$:
$$\left[m_ec^{2}+hc\left(\frac1\lambda-\frac1{\lambda'}\right)\right]^{2}=m_e^{2}c^{4}+h^{2}c^{2}\left(\frac1{\lambda^{2}}+\frac1{\lambda'^{2}}-\frac{2\cos\theta}{\lambda\lambda'}\right).$$
Expand the left side: $m_e^{2}c^{4}+2m_ec^{3}h\left(\frac1\lambda-\frac1{\lambda'}\right)+h^{2}c^{2}\left(\frac1{\lambda^{2}}+\frac1{\lambda'^{2}}-\frac2{\lambda\lambda'}\right)$. Cancel common terms:
$$2m_ec^{3}h\,\frac{\lambda'-\lambda}{\lambda\lambda'}=\frac{2h^{2}c^{2}}{\lambda\lambda'}(1-\cos\theta)\;\Rightarrow\;\boxed{\Delta\lambda=\lambda'-\lambda=\frac{h}{m_ec}(1-\cos\theta)}$$

The **Compton wavelength** of the electron is
$$\lambda_C=\frac h{m_ec}=2.426\times10^{-12}\ \text{m}=2.426\ \text{pm}.$$
- The shift ranges from 0 (forward, $\theta=0$) to $2\lambda_C=4.85$ pm (backscatter, $\theta=180^\circ$).
- It is independent of $\lambda$, so it is only noticeable for X-rays and gamma rays; for visible light ($\lambda\sim500$ nm) the fractional shift is about $10^{-5}$ and never seen.
- The unshifted line in the data comes from photons scattering off electrons tightly bound to the whole atom (effective mass thousands of times larger, so $\Delta\lambda\to0$).
- Recoil electron kinetic energy: $K=hc(1/\lambda-1/\lambda')$. A free electron cannot *absorb* a photon at all (Level C problem 4); this is why the photoelectric effect needs a bound electron.

---

## 5. Wave–Particle Duality of Light

Interference and diffraction ([Chapter 34](034-wave-optics.md)) demonstrate wave behaviour; the photoelectric and Compton effects demonstrate particle behaviour. Light is neither a classical wave nor a classical particle: it propagates as a wave (amplitude determining where photons are likely to be detected) and is absorbed and emitted as quanta.

In a double-slit experiment performed with very dim light, individual photons are detected at single points, but over many photons the fringe pattern builds up. The intensity pattern is proportional to the squared amplitude, which gives the *probability* that a photon is detected at each place. If one tries to find which slit the photon passed through, the fringes vanish: the wave and particle aspects are **complementary** (Bohr).

---

## 6. Matter Waves: de Broglie's Hypothesis

In 1924 Louis de Broglie argued that since light has both wave and particle properties, so should matter. A particle with momentum $p$ has an associated wave of wavelength
$$\boxed{\lambda=\frac hp},\qquad \text{(and frequency } f=E/h).$$
For a non-relativistic particle of kinetic energy $K$, $p=\sqrt{2mK}$, so $\lambda=h/\sqrt{2mK}$.

**Electron accelerated through potential difference $V$** ($K=eV$):
$$\lambda=\frac h{\sqrt{2m_eeV}}=\frac{1.226\ \text{nm}}{\sqrt{V/(1\ \text{V})}}.$$
At 100 V, $\lambda=0.123$ nm, comparable to atomic spacings, so crystals diffract electrons. At high energies use $pc=\sqrt{K^{2}+2Kmc^{2}}$.

**Why macroscopic objects show no wave behaviour.** A 0.145 kg baseball at 40 m/s has $\lambda=h/mv=1.1\times10^{-34}$ m, far smaller than any aperture, so diffraction is immeasurable.

**Group and phase velocity.** The wave function of a particle is a wave packet. Its *group* velocity equals the particle velocity ($v_g=d\omega/dk=pc^{2}/E=v$), while the phase velocity is $c^{2}/v\gt c$ and carries no information.

### Davisson–Germer experiment (1927)
Davisson and Germer fired electrons at a nickel crystal. At an accelerating voltage of 54 V they found a strong peak in the scattered current at a scattering angle $\phi=50^\circ$. Treat the surface atoms as a diffraction grating of spacing $d=0.215$ nm: constructive interference for $d\sin\phi=n\lambda$ gives for $n=1$
$$\lambda=0.215\sin50^\circ=0.165\ \text{nm},$$
and de Broglie's formula gives $\lambda=1.226/\sqrt{54}=0.167$ nm. The 1 % agreement confirmed matter waves. G. P. Thomson independently observed electron diffraction rings from thin metal foils. Today neutron diffraction, electron microscopes (resolution limited by $\lambda\sim$ pm rather than the several hundred nm of visible light) and even interference of large molecules (such as C₆₀) rely on the same physics.

**Bohr's quantization from standing waves** ([Chapter 37](037-atoms.md)): an electron wave fitting an orbit requires $2\pi r=n\lambda=nh/p$, i.e. $L=pr=n\hbar$.

---

## 7. The Heisenberg Uncertainty Principle

If a particle is described by a wave, it cannot have both a precisely defined position and a precisely defined momentum. A wave packet confined to a region of width $\Delta x$ must be built from waves of a range of wavelengths, so $p=h/\lambda$ has spread $\Delta p$. The quantitative statements (with $\Delta$ the standard deviation):
$$\boxed{\Delta x\,\Delta p_x\ge\frac\hbar2},\qquad\Delta E\,\Delta t\ge\frac\hbar2.$$
Rough estimates often use $\Delta x\Delta p\sim\hbar$ or $h$. Note this is not about the clumsiness of measuring devices; it is a property of waves, built into nature.

**Consequences and uses**
- *Atoms cannot collapse:* squeezing an electron into radius $r$ gives it momentum of order $\hbar/r$ and kinetic energy $\hbar^{2}/2mr^{2}$; this competes with the Coulomb energy $-ke^{2}/r$. Minimizing the sum $E(r)=\hbar^{2}/(2mr^{2})-ke^{2}/r$ gives $r=\hbar^{2}/(mke^{2})=a_0=0.0529$ nm and $E=-13.6$ eV, the hydrogen ground state.
- *Electrons are not in nuclei:* an electron confined to $\Delta x\approx5$ fm would have $pc\gtrsim\hbar c/(2\Delta x)\approx20$ MeV, far more than beta-decay energies (about 1 MeV).
- *Natural linewidth:* an excited state with lifetime $\Delta t$ has energy uncertainty $\Delta E\gtrsim\hbar/(2\Delta t)$, so short-lived states give broad lines.
- *Zero-point energy:* a confined particle can never be at rest (Section 9).

---

## 8. The Wave Function and Probability

Matter waves are described by a **wave function** $\Psi(x,t)$ (Schrödinger, 1926). It is not directly measurable, but its squared magnitude is:
$$|\Psi(x,t)|^{2}\,dx=\text{probability of finding the particle between }x\text{ and }x+dx.$$
$|\Psi|^{2}$ is the probability *density* (units 1/length in 1D). Since the particle must be somewhere, $\Psi$ is **normalized**:
$$\int_{-\infty}^{\infty}|\Psi|^{2}\,dx=1.$$
The **Schrödinger equation** for a particle of mass $m$ in a potential $U(x)$ is
$$i\hbar\frac{\partial\Psi}{\partial t}=-\frac{\hbar^{2}}{2m}\frac{\partial^{2}\Psi}{\partial x^{2}}+U(x)\Psi.$$
For states of definite energy, $\Psi(x,t)=\psi(x)e^{-iEt/\hbar}$ and the time-independent equation is
$$-\frac{\hbar^{2}}{2m}\frac{d^{2}\psi}{dx^{2}}+U(x)\psi=E\psi.$$
For such a *stationary state* $|\Psi|^{2}=|\psi|^{2}$ does not depend on time. Physical solutions must be continuous, finite and (where the potential is finite) have continuous slope.

The probability of finding the particle in $[a,b]$ is $\int_a^b|\psi|^{2}dx$. The average (**expectation value**) of a quantity $g(x)$ is $\langle g\rangle=\int g(x)|\psi|^{2}dx$.

---

## 9. Particle in a One-Dimensional Box

A particle of mass $m$ is confined to $0\lt x\lt L$ by infinitely high walls: $U=0$ inside and $\infty$ outside. Inside, the equation is $\psi''=-k^{2}\psi$ with $k=\sqrt{2mE}/\hbar$, so $\psi=A\sin kx+B\cos kx$. The wave function must vanish at the walls (it is zero outside and must be continuous): $\psi(0)=0\Rightarrow B=0$; $\psi(L)=0\Rightarrow\sin kL=0\Rightarrow k_n=n\pi/L$.

$$\boxed{\psi_n=\sqrt{\frac2L}\sin\frac{n\pi x}L,\qquad E_n=\frac{\hbar^{2}k_n^{2}}{2m}=\frac{n^{2}h^{2}}{8mL^{2}},\ \ n=1,2,3,\dots}$$

![Particle in a box](assets/ch036-box.svg)

**Normalization.** $\int_0^LA^{2}\sin^{2}(n\pi x/L)dx=A^{2}L/2=1\Rightarrow A=\sqrt{2/L}$.

**Standing waves.** The condition $L=n\lambda/2$ is the same as for a string clamped at both ends; with $\lambda=h/p$ this gives $p=nh/2L$ and $E=p^{2}/2m=n^{2}h^{2}/8mL^{2}$, a quick way to remember the result.

**Features**
- Energy is **quantized**: levels grow as $n^{2}$, and the spacing grows with $n$.
- **Zero-point energy:** the lowest state has $E_1=h^{2}/8mL^{2}\gt0$. Confinement makes the particle have momentum uncertainty and hence motion.
- Levels depend on $1/L^{2}$: squeezing the box raises the energies. For an electron, $E_1=0.376\ \text{eV·nm}^{2}/L^{2}$ (with $L$ in nm).
- The probability density $|\psi_n|^{2}=(2/L)\sin^{2}(n\pi x/L)$ has $n-1$ interior nodes, with $n=1$ peaked in the middle. For large $n$ the distribution becomes uniform, approaching the classical result (**correspondence principle**).
- Transitions between levels emit photons with $hf=E_n-E_{n'}$, a model for conjugated molecules, quantum dots and nuclei (very roughly).

The infinite well is a first look at the idea that bound states of any potential have discrete energies, which leads to the structure of the atom ([Chapter 37](037-atoms.md)).

---

## Worked Examples

### Example 1 — Wien and Stefan laws

A star has a surface temperature of 5800 K and radius $7.0\times10^{8}$ m. Find $\lambda_{\max}$ and its total radiated power.

**Given:**
- $T=5800$ K
- $R=7.0\times10^{8}$ m
- $b=2.898\times10^{-3}$ m·K, $\sigma=5.67\times10^{-8}$ W/m²K⁴

**Find:**
- Peak wavelength $\lambda_{\max}$
- Total power $P$

**Solution:**

**Step 1 — Wien's displacement law.**

$$\lambda_{\max}=\frac{b}{T}=\frac{2.898\times10^{-3}}{5800}=4.997\times10^{-7}\ \text{m}=500\ \text{nm}$$

**Step 2 — Surface area and $T^4$.**

$$4\pi R^{2}=4\pi(7.0\times10^{8})^{2}=6.16\times10^{18}\ \text{m}^2$$

$$T^{4}=(5800)^{4}=1.132\times10^{15}\ \text{K}^4$$

**Step 3 — Stefan–Boltzmann law.**

$$P=4\pi R^{2}\sigma T^{4}=(6.16\times10^{18})(5.67\times10^{-8})(1.132\times10^{15})=3.95\times10^{26}\ \text{W}$$

**Check:** The Sun's luminosity is $3.8\times10^{26}$ W ✓.

**Answer:** $\lambda_{\max}=500$ nm, $P=3.95\times10^{26}$ W.

### Example 2 — Photons per second from a laser

A 2.0 mW He–Ne laser emits 633 nm light. Find the energy per photon and the photon rate.

**Given:**
- $P=2.0\times10^{-3}$ W
- $\lambda=633$ nm

**Find:**
- Energy per photon $E$
- Photon rate $N$

**Solution:**

**Step 1 — Energy per photon.**

$$E=\frac{hc}{\lambda}=\frac{1240\ \text{eV·nm}}{633\ \text{nm}}=1.959\ \text{eV}$$

$$E=1.959\times1.602\times10^{-19}=3.14\times10^{-19}\ \text{J}$$

**Step 2 — Photon rate.** Power divided by energy per photon.

$$N=\frac{P}{E}=\frac{2.0\times10^{-3}}{3.14\times10^{-19}}=6.4\times10^{15}\ \text{photons/s}$$

**Check:** A few $10^{15}$ per second for a milliwatt-level beam is typical ✓.

**Answer:** $E=1.96$ eV $=3.14\times10^{-19}$ J, $N=6.4\times10^{15}$ photons/s.

### Example 3 — Photoelectric effect on sodium

Sodium has $\phi=2.28$ eV. Light of wavelength 400 nm falls on it. Find (a) $K_{\max}$, (b) the stopping potential, (c) the threshold wavelength, (d) the maximum speed.

**Given:**
- $\phi=2.28$ eV
- $\lambda=400$ nm

**Find:**
- $K_{\max}$
- $V_0$
- $\lambda_0$
- $v_{\max}$

**Solution:**

**Step 1 — (a) Photon energy and $K_{\max}$.**

$$E=\frac{1240}{400}=3.10\ \text{eV}$$

$$K_{\max}=E-\phi=3.10-2.28=0.82\ \text{eV}$$

**Step 2 — (b) Stopping potential.**

$$V_0=\frac{K_{\max}}{e}=0.82\ \text{V}$$

**Step 3 — (c) Threshold wavelength.**

$$\lambda_0=\frac{1240}{\phi}=\frac{1240}{2.28}=544\ \text{nm}$$

**Step 4 — (d) Maximum speed.** Convert to joules first.

$$K=0.82\times1.602\times10^{-19}=1.31\times10^{-19}\ \text{J}$$

$$v=\sqrt{\frac{2K}{m}}=\sqrt{\frac{2(1.31\times10^{-19})}{9.109\times10^{-31}}}=5.4\times10^{5}\ \text{m/s}$$

**Check:** $v\ll c$, so the non-relativistic formula is valid; a 400 nm photon is shorter than $\lambda_0$, so emission occurs ✓.

**Answer:** $K_{\max}=0.82$ eV, $V_0=0.82$ V, $\lambda_0=544$ nm, $v=5.4\times10^{5}$ m/s.

### Example 4 — Determining Planck's constant

For a metal, stopping potentials are 1.85 V for $\lambda=300$ nm and 0.82 V for $\lambda=400$ nm. Find $h$ and $\phi$.

**Given:**
- $V_{0,1}=1.85$ V at $\lambda_1=300$ nm
- $V_{0,2}=0.82$ V at $\lambda_2=400$ nm

**Find:** $h$ and $\phi$.

**Solution:**

**Step 1 — Frequencies.**

$$f_1=\frac{c}{\lambda_1}=\frac{3.00\times10^{8}}{300\times10^{-9}}=1.000\times10^{15}\ \text{Hz}$$

$$f_2=\frac{3.00\times10^{8}}{400\times10^{-9}}=7.50\times10^{14}\ \text{Hz}$$

**Step 2 — Slope of $V_0$ versus $f$.** The slope equals $h/e$.

$$\frac{h}{e}=\frac{\Delta V_0}{\Delta f}=\frac{1.85-0.82}{2.50\times10^{14}}=4.12\times10^{-15}\ \text{V·s}$$

$$h=(1.602\times10^{-19})(4.12\times10^{-15})=6.60\times10^{-34}\ \text{J·s}$$

**Step 3 — Work function.**

$$\phi=hf_1-eV_{0,1}=(6.60\times10^{-34})(1.000\times10^{15})-(1.602\times10^{-19})(1.85)$$

$$\phi=6.60\times10^{-19}-2.96\times10^{-19}=3.64\times10^{-19}\ \text{J}=2.27\ \text{eV}$$

**Check:** $h$ is within 0.4 % of the accepted value, and $\phi$ matches sodium-like values ✓.

**Answer:** $h=6.60\times10^{-34}$ J·s, $\phi=2.27$ eV.

### Example 5 — Radiation pressure and photon momentum

A 1.0 kW/m² beam strikes a 2.0 m² panel perpendicularly. Find the force if the panel (a) absorbs, (b) reflects completely. Also find the momentum of a 500 nm photon.

**Given:**
- $I=1000$ W/m²
- $A=2.0$ m²
- $\lambda=500$ nm

**Find:**
- Force for absorption and for reflection
- Photon momentum $p$

**Solution:**

**Step 1 — (a) Absorbing panel.**

$$F=\frac{IA}{c}=\frac{(1000)(2.0)}{3.00\times10^{8}}=6.7\times10^{-6}\ \text{N}$$

**Step 2 — (b) Reflecting panel.** The momentum change is doubled.

$$F=\frac{2IA}{c}=1.3\times10^{-5}\ \text{N}$$

**Step 3 — Photon momentum.**

$$p=\frac{h}{\lambda}=\frac{6.626\times10^{-34}}{500\times10^{-9}}=1.33\times10^{-27}\ \text{kg·m/s}$$

**Check:** The force is only a few micronewtons, explaining why light pressure is hard to notice ✓.

**Answer:** (a) $6.7\ \mu$N, (b) $13\ \mu$N, $p=1.33\times10^{-27}$ kg·m/s.

### Example 6 — Compton scattering

X-rays of wavelength 0.0710 nm scatter from free electrons at $\theta=90^\circ$. Find (a) $\lambda'$, (b) the electron's kinetic energy, (c) the electron's recoil angle.

**Given:**
- $\lambda=0.0710$ nm
- $\theta=90^\circ$
- $\lambda_C=0.002426$ nm

**Find:**
- $\lambda'$
- Electron kinetic energy $K$
- Recoil angle $\phi$

**Solution:**

**Step 1 — (a) Compton shift.**

$$\Delta\lambda=\lambda_C(1-\cos90^\circ)=0.002426\ \text{nm}$$

$$\lambda'=0.0710+0.002426=0.07343\ \text{nm}$$

**Step 2 — (b) Electron kinetic energy.** It equals the photon's energy loss.

$$K=hc\left(\frac1\lambda-\frac1{\lambda'}\right)=1240\ \text{eV·nm}\times(14.085-13.618)\ \text{nm}^{-1}\approx577\ \text{eV}$$

Directly:

$$K=\frac{1240}{0.0710}-\frac{1240}{0.07343}=17\,465-16\,889=577\ \text{eV}$$

**Step 3 — (c) Recoil angle.** Momentum conservation in each direction gives

$$p\cos\phi=\frac h\lambda,\qquad p\sin\phi=\frac h{\lambda'}$$

$$\tan\phi=\frac{\lambda}{\lambda'}=\frac{0.0710}{0.07343}=0.967\ \Rightarrow\ \phi=44.0^\circ$$

**Check:** The electron recoils at a bit under $45^\circ$ because the photon momentum is slightly reduced; the photon loses only 3.3 % of its energy, consistent with $K\ll hf$ ✓.

**Answer:** $\lambda'=0.07343$ nm, $K=577$ eV, $\phi=44.0^\circ$.

### Example 7 — de Broglie wavelengths

Find $\lambda$ for (a) an electron accelerated through 150 V, (b) a 0.145 kg baseball at 40 m/s.

**Given:**
- Electron: $V=150$ V
- Baseball: $m=0.145$ kg, $v=40$ m/s

**Find:** $\lambda$ in each case.

**Solution:**

**Step 1 — (a) Electron.**

$$\lambda=\frac{1.226}{\sqrt{V}}\ \text{nm}=\frac{1.226}{\sqrt{150}}\ \text{nm}=0.1001\ \text{nm}$$

**Step 2 — (b) Baseball.**

$$\lambda=\frac{h}{mv}=\frac{6.626\times10^{-34}}{0.145\times40}=1.14\times10^{-34}\ \text{m}$$

**Check:** The electron wavelength is of atomic size (diffraction visible); the baseball's is about $10^{19}$ times smaller than a nucleus, so it never shows wave effects ✓.

**Answer:** (a) $0.100$ nm, (b) $1.14\times10^{-34}$ m.

### Example 8 — Davisson–Germer

For electrons accelerated through 54 V, find the de Broglie wavelength and the first-order diffraction angle from nickel surface rows of spacing $d=0.215$ nm.

**Given:**
- $V=54$ V
- $d=0.215$ nm, order $n=1$

**Find:** $\lambda$ and diffraction angle $\phi$.

**Solution:**

**Step 1 — Wavelength.**

$$\lambda=\frac{1.226}{\sqrt{54}}=0.1668\ \text{nm}$$

**Step 2 — First-order maximum.**

$$\sin\phi=\frac{\lambda}{d}=\frac{0.1668}{0.215}=0.776$$

$$\phi=50.9^\circ$$

**Check:** The observed angle is $50^\circ$ ✓. Small differences arise because the real crystal lattice has an inner potential.

**Answer:** $\lambda=0.167$ nm, $\phi=50.9^\circ$.

### Example 9 — Uncertainty principle (estimate)

An electron is confined to a region of width $\Delta x=0.10$ nm (an atom). Estimate the minimum momentum uncertainty and corresponding kinetic energy.

**Given:** $\Delta x=0.10$ nm.

**Find:** minimum $\Delta p$ and the corresponding $K$.

**Solution:**

**Step 1 — Momentum uncertainty.**

$$\Delta p\ge\frac{\hbar}{2\Delta x}=\frac{1.055\times10^{-34}}{2\times10^{-10}}=5.27\times10^{-25}\ \text{kg·m/s}$$

**Step 2 — Kinetic energy scale.**

$$K\sim\frac{\Delta p^{2}}{2m}=\frac{(5.27\times10^{-25})^{2}}{2\times9.109\times10^{-31}}=1.52\times10^{-19}\ \text{J}=0.95\ \text{eV}$$

**Check:** An eV-scale energy is the right order of magnitude for atomic energies ✓.

**Answer:** $\Delta p\ge5.27\times10^{-25}$ kg·m/s, $K\sim0.95$ eV.

### Example 10 — Particle in a box

An electron is confined in a box of width $L=0.50$ nm. Find (a) $E_1$, (b) the wavelength of the photon emitted in the $n=2\to1$ transition, (c) the wavelength for $n=3\to1$.

**Given:** $L=0.50$ nm.

**Find:**
- $E_1$
- $\lambda_{2\to1}$
- $\lambda_{3\to1}$

**Solution:**

**Step 1 — (a) Ground-state energy.**

$$E_1=\frac{h^{2}}{8m_eL^{2}}=\frac{(6.626\times10^{-34})^{2}}{8(9.109\times10^{-31})(0.50\times10^{-9})^{2}}=2.41\times10^{-19}\ \text{J}=1.50\ \text{eV}$$

**Step 2 — (b) $2\to1$ transition.** Since $E_n=n^2E_1$, the gap is $3E_1$.

$$E_2-E_1=3E_1=4.51\ \text{eV}$$

$$\lambda=\frac{1240}{4.51}=275\ \text{nm}$$

**Step 3 — (c) $3\to1$ transition.**

$$E_3-E_1=8E_1=12.03\ \text{eV}$$

$$\lambda=\frac{1240}{12.03}=103\ \text{nm}$$

**Check:** These are ultraviolet photons, as expected for an eV-scale spacing ✓.

**Answer:** $E_1=1.50$ eV, $\lambda_{2\to1}=275$ nm, $\lambda_{3\to1}=103$ nm.

### Example 11 — Calculus: probabilities in a box

A particle is in the ground state of a box of width $L$. Find the probability to find it in the left third, $0\le x\le L/3$, and in the middle third.

**Given:** $\psi_1=\sqrt{2/L}\,\sin(\pi x/L)$, so $|\psi_1|^2=\dfrac2L\sin^{2}\dfrac{\pi x}{L}$.

**Find:**
- $P$ for $0\le x\le L/3$
- $P$ for $L/3\le x\le 2L/3$

**Solution:**

**Step 1 — Left third.** Integrate the probability density.

$$P=\int_0^{L/3}\frac2L\sin^{2}\frac{\pi x}L\,dx=\left[\frac xL-\frac{\sin(2\pi x/L)}{2\pi}\right]_0^{L/3}$$

$$P=\frac13-\frac{\sin(2\pi/3)}{2\pi}=0.3333-0.1378=0.196$$

**Step 2 — Middle third.**

$$P=\left[\frac xL-\frac{\sin(2\pi x/L)}{2\pi}\right]_{L/3}^{2L/3}=\frac13-\frac{\sin(4\pi/3)-\sin(2\pi/3)}{2\pi}$$

$$P=0.3333+0.2757=0.609$$

**Check:** $0.196+0.609+0.196=1.001$ ✓ (rounding); the middle third is favoured over a classical $1/3$.

**Answer:** Left third $0.196$; middle third $0.609$.

### Example 12 — Heisenberg and the nucleus

Estimate the minimum kinetic energy of an electron confined within a nucleus of radius $5$ fm.

**Given:**
- $\Delta x\approx5$ fm
- $\hbar c=197.3$ MeV·fm
- $m_ec^{2}=0.511$ MeV

**Find:** minimum kinetic energy $K$.

**Solution:**

**Step 1 — Minimum momentum.**

$$pc\gtrsim\frac{\hbar c}{2\Delta x}=\frac{197.3\ \text{MeV·fm}}{10\ \text{fm}}=19.7\ \text{MeV}$$

**Step 2 — Kinetic energy.** Because $pc\gg m_ec^{2}$, use the relativistic form.

$$K=\sqrt{(pc)^{2}+(mc^{2})^{2}}-mc^{2}=19.2\ \text{MeV}$$

**Check:** Beta-decay electrons have energies below a few MeV, so they cannot have been in the nucleus before decay; they are created in the decay ✓.

**Answer:** $K\approx19.2$ MeV.

---

## Common Mistakes
- Believing that a brighter light of a below-threshold frequency will eventually eject electrons. Only frequency (photon energy) matters for whether emission occurs.
- Confusing the stopping potential $V_0$ with the work function: $eV_0=hf-\phi$.
- Mixing units: use $hc=1240$ eV·nm consistently; do not mix J and eV.
- Applying $\lambda=h/mv$ at relativistic speeds; use $p=\gamma mv$, or $pc=\sqrt{K^2+2Kmc^2}$.
- Forgetting that the Compton shift depends only on the angle, not on the incident wavelength, and that it applies to a *free* (or loosely bound) electron.
- Writing $\Delta x\Delta p\ge h$ as exact; the precise statement uses $\hbar/2$ with standard deviations.
- Thinking the wave function is a physical wave in space: $|\psi|^{2}$ gives probabilities.
- Forgetting $\psi(0)=\psi(L)=0$ in the box, which fixes $\sin$ and $k_n=n\pi/L$, and omitting $n=0$ (it gives $\psi\equiv0$).
- Treating the zero-point energy as zero: the lowest level of a bound particle is never zero.
- Using $\sigma T^{4}$ with $T$ in Celsius; use kelvin.

---

## Practice Sets

### Level A (basic)
1. Find the energy, in eV and in J, of a photon of wavelength 550 nm.
2. A 2.0 mW laser has wavelength 633 nm. How many photons does it emit per second?
3. A star's spectrum peaks at 290 nm. Estimate its surface temperature.
4. A metal has work function 2.3 eV. Find its threshold frequency and threshold wavelength.
5. Light with photons of energy 3.5 eV falls on a metal with $\phi=2.2$ eV. Find $K_{\max}$ and the stopping potential.
6. 300 nm light strikes a metal with $\phi=2.5$ eV. Find $K_{\max}$ (in eV) and the maximum speed of the electrons.
7. Find the momentum of a 500 nm photon.
8. Find the de Broglie wavelength of an electron accelerated through 100 V.
9. Find the de Broglie wavelength of a 1.0 g bead moving at 1.0 m/s.
10. Find the Compton shift for $\theta=90^\circ$.
11. An electron is in the $n=1$ level of a box of width 1.0 nm. Find $E_1$ in eV.
12. An electron is localized to $\Delta x=1.0\times10^{-10}$ m. Find the minimum velocity uncertainty $\Delta v$ (use $\Delta x\Delta p\ge\hbar/2$).

### Level B (standard)
1. In a photoelectric experiment the stopping potentials are 1.85 V at $\lambda=300$ nm and 0.82 V at $\lambda=400$ nm. Find $h$ and the work function (in eV).
2. A 5.0 mW beam of 400 nm light falls on a photocathode of quantum efficiency 0.10 % (one electron per 1000 photons). Find the photocurrent.
3. A perfectly absorbing 2.0 m² panel faces light of intensity 1.0 kW/m². Find the force. Repeat for a perfect reflector.
4. X-rays of 0.0710 nm scatter from free electrons at $90^\circ$. Find $\lambda'$, the electron's kinetic energy and the electron's recoil angle.
5. A 100 keV X-ray photon Compton-scatters at $180^\circ$ from a free electron. Find the energy of the scattered photon and the electron's kinetic energy.
6. Find the de Broglie wavelength of a thermal neutron with kinetic energy 0.025 eV ($m_n=1.675\times10^{-27}$ kg), and of a proton with kinetic energy 1.0 eV.
7. A 50 keV electron beam is used in an electron microscope. Find the de Broglie wavelength relativistically, and compare with the non-relativistic value.
8. Electrons accelerated through 100 V strike a crystal surface whose atom rows are 0.215 nm apart. Find the first-order diffraction angle.
9. Estimate the minimum kinetic energy of an electron confined within a nucleus of radius 5 fm. What does the result imply about electrons in nuclei?
10. For an electron in a 0.50 nm infinite well, compute $E_1$, and the wavelengths for $2\to1$ and $3\to1$ transitions.
11. For the ground state of a particle in a box, find the probability of finding the particle in the middle third of the box.
12. Find the total power emitted by a spherical blackbody of radius $7.0\times10^{8}$ m at 5800 K.

### Level C (challenge)
1. Show that Planck's average oscillator energy $\langle E\rangle=hf/(e^{hf/kT}-1)$ reduces to $kT$ when $hf\ll kT$, and find $\langle E\rangle/kT$ for $hf=kT$ and $hf=3kT$.
2. An isolated metal sphere of radius $R=1.0$ cm, initially neutral, is illuminated by ultraviolet light of wavelength 200 nm ($\phi=4.3$ eV). Find the final potential, the charge on the sphere and the number of electrons emitted.
3. Show that the Compton recoil kinetic energy is maximum at $\theta=180^\circ$ and equals $hf\,\dfrac{2\alpha}{1+2\alpha}$ with $\alpha=hf/m_ec^{2}$. Evaluate for $hf=100$ keV.
4. Prove that a free electron at rest cannot completely absorb a photon (the photoelectric effect cannot happen on a free electron), using conservation of energy and momentum.
5. Find the kinetic energy at which an electron's de Broglie wavelength equals its Compton wavelength $h/m_ec$, and the kinetic energy of a proton with the same de Broglie wavelength as a 100 eV electron.
6. For a relativistic free particle show that the group velocity of its matter wave is $v_g=d\omega/dk=pc^{2}/E=v$ and the phase velocity is $v_p=c^{2}/v$.
7. For the $n=1$ state of a box of width $L$, compute $\langle x\rangle$, $\langle x^{2}\rangle$, $\Delta x$, and $\Delta p$ (using $\langle p\rangle=0$ and $\langle p^{2}\rangle=2mE_1$). Show $\Delta x\Delta p\gt\hbar/2$.
8. Use $\Delta x\Delta p\sim\hbar$ for a quantum particle of mass $m$ in a harmonic well $U=\tfrac12m\omega^{2}x^{2}$ to estimate the ground-state energy; show that $E_{\min}=\hbar\omega/2$ results if one uses $\Delta x\Delta p=\hbar/2$ with $\langle x^2\rangle=\Delta x^2$, $\langle p^2\rangle=\Delta p^2$.

---

## Chapter Summary
- Blackbody radiation is described by Planck's law; Wien's law $\lambda_{\max}T=2.898\times10^{-3}$ m·K and Stefan's law $P=\sigma AT^{4}$ follow. Planck's quantum $E=hf$ resolved the ultraviolet catastrophe.
- Photoelectric effect: $K_{\max}=hf-\phi=eV_0$; threshold $f_0=\phi/h$; intensity changes current only; $V_0$-versus-$f$ is a line of slope $h/e$.
- Photons: $E=hf$, $p=h/\lambda$, $E=pc$; radiation pressure $I/c$ (absorption), $2I/c$ (reflection).
- Compton: $\Delta\lambda=\lambda_C(1-\cos\theta)$, $\lambda_C=h/m_ec=2.43$ pm, derived from relativistic energy and momentum conservation.
- de Broglie: $\lambda=h/p$; confirmed by Davisson–Germer and G. P. Thomson.
- Uncertainty: $\Delta x\Delta p\ge\hbar/2$; $\Delta E\Delta t\ge\hbar/2$.
- $|\psi|^{2}$ is a probability density; wave functions are normalized and obey the Schrödinger equation.
- Particle in a box: $\psi_n=\sqrt{2/L}\sin(n\pi x/L)$, $E_n=n^{2}h^{2}/8mL^{2}$, with non-zero zero-point energy.

---

## Formula Sheet
| Quantity | Formula | Symbols |
|---|---|---|
| Photon energy | $E=hf=hc/\lambda$ | $hc=1240$ eV·nm |
| Photon momentum | $p=h/\lambda=E/c$ | |
| Wien's law | $\lambda_{\max}T=2.898\times10^{-3}$ m·K | |
| Stefan–Boltzmann | $P=e\sigma AT^{4}$ | $\sigma=5.67\times10^{-8}$ |
| Planck's law | $u(\lambda)=\dfrac{8\pi hc}{\lambda^{5}}\dfrac1{e^{hc/\lambda kT}-1}$ | |
| Photoelectric | $K_{\max}=hf-\phi=eV_0$ | $f_0=\phi/h$ |
| Radiation pressure | $I/c$ (absorb), $2I/c$ (reflect) | |
| Compton shift | $\Delta\lambda=\dfrac h{m_ec}(1-\cos\theta)$ | $\lambda_C=2.426$ pm |
| de Broglie | $\lambda=h/p=h/\sqrt{2mK}$ | electron: $1.226/\sqrt V$ nm |
| Uncertainty | $\Delta x\Delta p\ge\hbar/2$, $\Delta E\Delta t\ge\hbar/2$ | |
| Normalization | $\int\lvert\psi\rvert^{2}dx=1$ | |
| Schrödinger (time-ind.) | $-\dfrac{\hbar^{2}}{2m}\psi''+U\psi=E\psi$ | |
| Box | $\psi_n=\sqrt{2/L}\sin(n\pi x/L)$, $E_n=\dfrac{n^{2}h^{2}}{8mL^{2}}$ | |

---

## Answer Key

### Level A
- **A1.** $2.25$ eV $=3.61\times10^{-19}$ J
- **A2.** $6.4\times10^{15}$ photons/s
- **A3.** $T=2.898\times10^{-3}/(290\times10^{-9})\approx1.0\times10^{4}$ K
- **A4.** $f_0=5.56\times10^{14}$ Hz, $\lambda_0=539$ nm
- **A5.** $K_{\max}=1.3$ eV, $V_0=1.3$ V
- **A6.** $E=4.13$ eV, $K_{\max}=1.63$ eV, $v=7.6\times10^{5}$ m/s
- **A7.** $1.33\times10^{-27}$ kg·m/s
- **A8.** $0.123$ nm
- **A9.** $6.6\times10^{-31}$ m
- **A10.** $2.43$ pm
- **A11.** $0.376$ eV
- **A12.** $\Delta v\ge5.8\times10^{5}$ m/s

### Level B
- **B1.** $h=6.60\times10^{-34}$ J·s, $\phi\approx2.27$ eV
- **B2.** $1.0\times10^{13}$ electrons/s, $I\approx1.6\ \mu$A
- **B3.** $6.7\ \mu$N absorbing; $13\ \mu$N reflecting
- **B4.** $\lambda'=0.07343$ nm, $K=577$ eV, $\phi=44.0^\circ$
- **B5.** Photon $71.9$ keV; electron $28.1$ keV
  - $\lambda=0.01240$ nm
  - $\Delta\lambda=0.004852$ nm
  - $\lambda'=0.01725$ nm
- **B6.** Neutron $0.181$ nm; proton $0.0286$ nm
- **B7.** Relativistic $5.36$ pm (with $pc=231.5$ keV); non-relativistic $5.48$ pm (2 % high)
- **B8.** $\lambda=0.1227$ nm, $\sin\phi=0.5707$, $\phi=34.8^\circ$
- **B9.** $pc\gtrsim19.7$ MeV, $K\approx19.2$ MeV
  - Far above observed beta-decay energies, so electrons cannot be confined in nuclei
- **B10.** $E_1=1.50$ eV; $2\to1$: 275 nm; $3\to1$: 103 nm
- **B11.** $0.609$
- **B12.** $3.95\times10^{26}$ W

### Level C
- **C1.** $\langle E\rangle/kT=0.582$ for $hf=kT$; $0.157$ for $hf=3kT$
  - For $x=hf/kT\ll1$, $e^{x}-1\approx x$, so $\langle E\rangle=kT$
  - $hf=kT$: $1/(e-1)=0.582$
  - $hf=3kT$: $3/(e^{3}-1)=0.157$
- **C2.** $V=1.9$ V, $Q=2.1\times10^{-12}$ C, $N=1.3\times10^{7}$ electrons
  - The sphere charges until $eV=hf-\phi$, with $hf=6.20$ eV
  - $Q=4\pi\varepsilon_0RV$
  - $N=Q/e$
- **C3.** $K_{\max}=hf\,\dfrac{2\alpha}{1+2\alpha}$; for 100 keV, $\alpha=0.1957$ and $K=28.1$ keV
  - $\Delta\lambda$ is maximal at $180^\circ$, so $K=hc(1/\lambda-1/\lambda')$ is maximal with $\lambda'=\lambda+2\lambda_C$
  - $K=hf\dfrac{2\lambda_C}{\lambda+2\lambda_C}$
  - Use $\lambda_C/\lambda=\alpha$
- **C4.** Only $\beta=0$ satisfies both conservation laws, so $hf=0$ — impossible
  - Energy: $hf+mc^{2}=\gamma mc^{2}$
  - Momentum: $hf/c=\gamma mv$
  - Dividing: $\gamma-1=\gamma\beta\Rightarrow\gamma(1-\beta)=1\Rightarrow\sqrt{(1-\beta)/(1+\beta)}=1$
  - A third body (nucleus/lattice) is needed to absorb momentum
- **C5.** $K=0.212$ MeV for the electron; $K_p=0.0545$ eV for the proton
  - $p=mc$ gives $K=(\sqrt2-1)mc^{2}=0.212$ MeV
  - Equal wavelength means equal momentum: $K_p=K_em_e/m_p=100/1836$ eV
- **C6.** $v_g=v$ and $v_p=c^{2}/v$
  - $\omega=E/\hbar$, $k=p/\hbar$
  - $d\omega/dk=dE/dp=pc^{2}/E=v$ (from $E^{2}=p^{2}c^{2}+m^{2}c^{4}$)
  - $v_p=\omega/k=E/p=c^{2}/v$
- **C7.** $\Delta x\Delta p=0.568\hbar\gt\hbar/2$ ✓
  - $\langle x\rangle=L/2$
  - $\langle x^{2}\rangle=L^{2}\left(\tfrac13-\tfrac1{2\pi^{2}}\right)$
  - $\Delta x=L\sqrt{1/12-1/(2\pi^{2})}=0.181L$
  - $\Delta p=\sqrt{2mE_1}=\pi\hbar/L$
- **C8.** $E_{\min}=\hbar\omega/2$
  - $E=\Delta p^{2}/2m+\tfrac12m\omega^{2}\Delta x^{2}$ with $\Delta p=\hbar/(2\Delta x)$
  - $E=\hbar^{2}/(8m\Delta x^{2})+\tfrac12m\omega^{2}\Delta x^{2}$
  - Set $dE/d(\Delta x^{2})=0$: $\Delta x^{2}=\hbar/(2m\omega)$
  - $E_{\min}=\hbar\omega/4+\hbar\omega/4=\hbar\omega/2$
