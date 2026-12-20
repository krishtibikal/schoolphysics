# Chapter 39 — Semiconductors and Digital Logic
*Grade 12*

## Learning Goals
By the end of this chapter you will be able to:
- Explain energy bands and use the band gap to classify conductors, semiconductors and insulators.
- Describe intrinsic semiconductors, electron–hole pairs and the temperature dependence of $n_i$, and compute conductivity from carrier densities and mobilities.
- Explain n-type and p-type doping and apply the mass-action law $np=n_i^{2}$.
- Describe the p–n junction: depletion region, built-in potential, forward and reverse bias, and the diode equation.
- Analyse diode circuits: half-wave, full-wave and bridge rectifiers, filter capacitors and ripple, and Zener voltage regulators.
- Explain the operation and uses of LEDs, photodiodes and solar cells, with energy-gap/wavelength calculations.
- Analyse a bipolar junction transistor (BJT) as a switch and as an amplifier using $\alpha$, $\beta$ and load lines.
- Use logic gates (AND, OR, NOT, NAND, NOR, XOR), truth tables, Boolean identities and De Morgan's laws, and build circuits from NAND gates.

## Key Terms
**energy band**, **valence band**, **conduction band**, **band gap**, **intrinsic semiconductor**, **hole**, **doping**, **donor, acceptor**, **n-type, p-type**, **majority and minority carriers**, **mobility**, **mass-action law**, **p–n junction**, **depletion region**, **built-in potential**, **forward and reverse bias**, **rectifier**, **ripple**, **Zener diode**, **LED**, **photodiode**, **solar cell**, **transistor**, **emitter, base, collector**, **current gain $\beta$**, **cutoff, active, saturation**, **logic gate**, **truth table**, **Boolean algebra**, **De Morgan's laws**, **universal gate**.

---

## 1. Energy Bands in Solids

In an isolated atom electrons occupy discrete levels. When $\sim10^{23}$ atoms form a crystal, the interactions between neighbouring atoms split every level into $\sim10^{23}$ closely spaced levels, forming **bands** separated by **gaps** where no states exist. At 0 K electrons fill the lowest states, with at most two per state (Pauli principle, Chapter 37). The two bands that matter are:
- the **valence band**: the highest band filled with electrons at 0 K (the bonding electrons);
- the **conduction band**: the next band above, empty at 0 K.

The **band gap** $E_g$ is the energy between the top of the valence band and the bottom of the conduction band.

![Energy bands](assets/ch039-bands.svg)

- **Conductors (metals):** a band is partly filled, or the valence and conduction bands overlap. Electrons can gain tiny amounts of energy from an electric field and move; conductivity is large ($\sim10^{7}$ S/m) and decreases slightly with temperature (more lattice scattering).
- **Insulators:** $E_g\gtrsim5$ eV (diamond 5.5 eV). At 300 K the thermal energy is $k_BT=0.026$ eV, far too small, so the conduction band is practically empty. $\sigma\sim10^{-12}$ S/m or less.
- **Semiconductors:** $E_g\sim1$ eV (Si 1.12 eV, Ge 0.67 eV, GaAs 1.42 eV). A small fraction of electrons is thermally excited across the gap, and $\sigma$ is intermediate and *increases* rapidly with temperature.

### Electrons and holes
When an electron is excited from the valence to the conduction band it leaves behind an empty state, a **hole**. Other valence electrons can move into this vacancy, so the hole moves in the opposite direction. We treat a hole as a positive charge carrier $+e$ with an effective mass. Carriers are always created in **electron–hole pairs** in a pure crystal. In an applied field $E$, the carriers drift with speed
$$v_d=\mu E,$$
where $\mu$ is the **mobility** (SI: m$^2$/V·s). For Si at 300 K: $\mu_n\approx0.14$ m$^2$/V·s for electrons and $\mu_p\approx0.048$ m$^2$/V·s for holes.

---

## 2. Intrinsic and Extrinsic Semiconductors

### Intrinsic semiconductors
In a pure crystal, the electron density $n$ equals the hole density $p$, both equal to the **intrinsic concentration** $n_i$. Statistical mechanics gives
$$\boxed{n_i\propto T^{3/2}\,e^{-E_g/2k_BT}}.$$
The exponential dominates: $n_i$ for Si is $1.5\times10^{16}$ m$^{-3}$ at 300 K, only 1 free electron per $3\times10^{12}$ atoms. It rises by about 28 times when the temperature increases from 300 K to 350 K (see Example 1). Hence semiconductors have a **negative temperature coefficient of resistance**.

The conductivity is
$$\boxed{\sigma=e(n\mu_n+p\mu_p)},\qquad\text{intrinsic: }\sigma=en_i(\mu_n+\mu_p).$$
(Derived from $J=nev_n+pev_p=e(n\mu_n+p\mu_p)E$.)

### Doping
Intrinsic conductivity is small and unstable. Adding a small number of impurity atoms ($\sim1$ per $10^{6}$–$10^{9}$ host atoms) greatly increases the conductivity; this is **doping**, producing **extrinsic** semiconductors.

- **n-type:** replace a silicon atom (4 valence electrons) with a Group 15 atom (P, As, Sb; 5 valence electrons). Four electrons form bonds; the fifth is weakly bound (about 0.05 eV below the conduction band) and is easily excited into the conduction band at room temperature. The impurity is a **donor** and becomes a fixed positive ion. Majority carriers are electrons; minority carriers are holes.
- **p-type:** replace a Si atom with a Group 13 atom (B, Al, Ga; 3 valence electrons). A bond has a missing electron, which a nearby valence electron can fill, creating a mobile hole. The impurity is an **acceptor** and becomes a fixed negative ion. Majority carriers are holes.

Both types are electrically neutral overall: doping adds carriers, not net charge.

### The mass-action law
In thermal equilibrium the product of the electron and hole densities is constant at a given temperature:
$$\boxed{np=n_i^{2}}.$$
In n-type material with donor density $N_D\gg n_i$: $n\approx N_D$ and $p\approx n_i^{2}/N_D$. For p-type with acceptors $N_A$: $p\approx N_A$, $n\approx n_i^{2}/N_A$. The general charge-neutrality condition $n+N_A=p+N_D$ gives, for donor-doped material,
$$n=\frac{N_D}2+\sqrt{\left(\frac{N_D}2\right)^{2}+n_i^{2}}.$$
For example, $N_D=10^{22}$ m$^{-3}$ in Si has $n=10^{22}$ and $p=(1.5\times10^{16})^{2}/10^{22}=2.3\times10^{10}$ m$^{-3}$: dopants raise the conductivity by a factor of about $10^{6}$.

---

## 3. The p–n Junction

Joining p-type and n-type material in one crystal creates a **p–n junction**.

![p-n junction](assets/ch039-pn.svg)

### Formation of the depletion region
Initially, electrons are far more numerous on the n side and holes on the p side. By **diffusion**, electrons cross into the p side and holes into the n side, where they recombine. This leaves behind uncompensated fixed ions near the junction: positive donor ions on the n side and negative acceptor ions on the p side. This region, with almost no mobile carriers, is the **depletion region** (width $W\sim0.1$–$1\ \mu$m). The fixed charges produce an electric field pointing from n to p, which drives a **drift current** of minority carriers opposing diffusion. In equilibrium the drift current exactly cancels the diffusion current and the net current is zero.

The potential difference across the depletion region is the **built-in (contact) potential**
$$\boxed{V_0=\frac{k_BT}{e}\ln\frac{N_AN_D}{n_i^{2}}}$$
which is about 0.6–0.8 V for silicon (a voltmeter cannot measure it directly because contact potentials at the metal leads cancel it). It also determines the width, for a junction with an abrupt change of doping:
$$W=\sqrt{\frac{2\varepsilon(V_0-V)}{e}\left(\frac1{N_A}+\frac1{N_D}\right)},$$
where $V$ is the applied forward bias (negative for reverse bias) and $\varepsilon=\varepsilon_r\varepsilon_0$ ($\varepsilon_r=11.7$ for Si). The depletion region extends further into the lightly doped side.

### Forward bias
Connecting the **p side to the positive terminal** and the n side to the negative terminal reduces the barrier to $V_0-V$ and narrows the depletion region. Majority carriers flood across, and the current rises exponentially.

### Reverse bias
Connecting the p side to the negative terminal increases the barrier to $V_0+V$ and widens the depletion region. Only a tiny **reverse saturation current** $I_0$ (minority carriers, nA–$\mu$A, strongly temperature dependent) flows.

### The diode equation
Ideal junction (Shockley):
$$\boxed{I=I_0\left(e^{eV/k_BT}-1\right)},\qquad\frac{k_BT}{e}=25.85\ \text{mV at 300 K}.$$
For forward bias with $V\gg k_BT/e$, $I\approx I_0e^{eV/k_BT}$: increasing $V$ by $\frac{k_BT}e\ln10=59.5$ mV multiplies the current by 10. In practice the forward current becomes noticeable above the "knee" at about **0.7 V (Si)**, 0.3 V (Ge), 1.2–3 V (LEDs). For reverse bias, $I\approx-I_0$.

![Diode I-V characteristic](assets/ch039-iv.svg)

The dynamic (small-signal) resistance at forward current $I$ is $r_d=\dfrac{dV}{dI}=\dfrac{k_BT}{eI}=\dfrac{25.85\ \text{mV}}I$ (about 2.6 Ω at 10 mA).

### Large reverse voltage: breakdown
At a sufficiently large reverse voltage $-V_Z$ the current rises sharply: **Zener breakdown** (tunnelling in heavily doped junctions, $V_Z\lesssim5$ V) or **avalanche breakdown** (impact ionization at higher fields, $V_Z\gtrsim7$ V). For a Zener diode, the voltage stays nearly constant at $V_Z$ over a wide range of current, which makes it a voltage reference.

### Diode circuits: model
For circuit analysis it is common to treat a silicon diode as an *ideal switch with a forward drop*: closed with $V_D=0.7$ V when forward-biased and open when reverse-biased.

---

## 4. Rectification

A **rectifier** converts alternating current to unidirectional current using the one-way property of diodes.

![Rectifier waveforms](assets/ch039-rectifier.svg)

### Half-wave rectifier
A single diode in series with the load passes only the positive half-cycles. For an input $V_p\sin\omega t$, the output is a series of half-sine pulses with
$$V_{dc}=\frac{V_p}\pi\ (\approx0.318V_p),\qquad V_{rms}=\frac{V_p}2,$$
(minus the diode drop, $V_{dc}=(V_p-0.7)/\pi$). The output frequency equals the input frequency $f$.

### Full-wave rectifier
A centre-tapped transformer with two diodes, or four diodes in a **bridge**, uses both half-cycles, so the output is $\lvert V_p\sin\omega t\rvert$:
$$V_{dc}=\frac{2V_p}\pi\ (\approx0.637V_p),\qquad V_{rms}=\frac{V_p}{\sqrt2}.$$
The output frequency is $2f$. In the bridge, two diodes conduct in each half-cycle, so the drop is 1.4 V. Each diode must withstand a reverse voltage of at least $V_p$ (the **peak inverse voltage**).

### Smoothing with a capacitor
Adding a **filter capacitor** $C$ across the load gives a nearly steady output: the capacitor charges to $V_p$ at each peak and discharges through the load $R_L$ between peaks. For a discharge time of about $T_r\approx1/f_r$ (where $f_r$ is the ripple frequency; $f$ for half-wave, $2f$ for full-wave) with load current $I$ approximately constant, the **ripple** (peak-to-peak) is
$$\boxed{\Delta V=\frac{I}{f_rC}}.$$
(From $\Delta V=\Delta Q/C=I\Delta t/C$.) The ripple is halved by full-wave rectification, and falls with larger $C$ and smaller load current. The output is about $V_p-\Delta V/2$.

---

## 5. The Zener Voltage Regulator

A Zener diode connected in reverse across the load, with series resistor $R_s$, holds the output nearly at $V_Z$ as the supply voltage and the load vary.

$$I_{\text{total}}=\frac{V_{in}-V_Z}{R_s}=I_Z+I_L,\qquad I_L=\frac{V_Z}{R_L}.$$
If the load current rises, the Zener current $I_Z$ falls by the same amount; as long as $I_Z$ stays between its minimum (a few mA, to remain in breakdown) and a maximum set by its power rating, $P_Z=V_ZI_Z\le P_{\max}$, the output stays at $V_Z$. With no load the Zener carries the full current, which sets the maximum permissible supply voltage and the minimum $R_s$. The regulator fails when $R_L$ becomes so small that $I_L$ approaches $I_{\text{total}}$.

---

## 6. Optoelectronic Devices

### Light-emitting diode (LED)
In a forward-biased junction made of a direct-gap material (GaAs, GaAsP, GaN), electrons injected into the p region and holes injected into the n region recombine. In a direct-gap semiconductor each recombination emits a photon of energy about $E_g$:
$$\lambda\approx\frac{hc}{E_g}=\frac{1240\ \text{eV·nm}}{E_g}.$$
A red LED has $E_g\approx1.9$ eV (650 nm), blue $\approx2.7$ eV (460 nm), infrared (GaAs) $\approx1.4$ eV. The forward drop is slightly above $E_g/e$, and the current must be limited with a series resistor $R=(V_s-V_f)/I$.

### Photodiode
A **photodiode** operates in reverse bias. A photon with $hf\ge E_g$ absorbed in or near the depletion region creates an electron–hole pair, which the junction field sweeps apart; this gives a current proportional to the light intensity (the reverse current increases). The cutoff wavelength is $\lambda_c=hc/E_g$, for example 1107 nm for Si. Photodiodes are used in light detectors, optical communications and remote controls.

### Solar cell
A **solar cell** is a p–n junction with a large area, operated with no external bias. Absorbed photons create pairs in the depletion region; the junction field separates them, pushing electrons to the n side and holes to the p side, thereby generating an open-circuit voltage (0.5–0.7 V for silicon) and a short-circuit current proportional to the light intensity. A cell is a *source* (the current is out of the p terminal), whereas a photodiode is a *sensor*. Photons with energy below $E_g$ are not absorbed, and for photons above $E_g$ the excess energy is lost as heat, which limits the efficiency of a single-junction silicon cell to about 30% (typical commercial cells 18–22%). Cells are connected in series to raise the voltage and in parallel to raise the current.

---

## 7. The Bipolar Junction Transistor

A **transistor** consists of three layers of doped semiconductor forming two junctions. In an **n-p-n** transistor a thin, lightly doped p-type **base** is between an n-type **emitter** (heavily doped) and an n-type **collector**.

![BJT circuit](assets/ch039-bjt.svg)

In the normal **active** mode the base–emitter junction is forward-biased and the base–collector junction is reverse-biased. Emitter electrons are injected into the base; because the base is thin and lightly doped, most (more than 99%) reach the collector and a small fraction recombine in the base. The currents satisfy
$$I_E=I_B+I_C.$$
The **current gain** in the common-emitter configuration is
$$\boxed{\beta=\frac{I_C}{I_B}\quad(\text{typically }50\text{–}300)},\qquad\alpha=\frac{I_C}{I_E}=\frac{\beta}{\beta+1},\qquad\beta=\frac\alpha{1-\alpha}.$$
A small base current controls a much larger collector current.

### Operating regions
| Region | Base–emitter | Base–collector | Behaviour |
|---|---|---|---|
| Cutoff | reverse or less than 0.7 V | reverse | $I_C\approx0$: switch OFF |
| Active | forward ($V_{BE}\approx0.7$ V) | reverse | $I_C=\beta I_B$: amplifier |
| Saturation | forward | forward | $V_{CE}\approx0.2$ V: switch ON; $I_C\lt\beta I_B$ |

### Transistor as a switch
With emitter grounded, collector resistor $R_C$ and supply $V_{CC}$, the output voltage $V_{out}=V_{CE}=V_{CC}-I_CR_C$.
- *Input low* ($V_{BE}\lt0.7$ V): $I_B=0$, $I_C=0$, $V_{out}=V_{CC}$ (HIGH).
- *Input high*: if $I_B$ is large enough that $\beta I_B\gt I_{C,\text{sat}}=\dfrac{V_{CC}-V_{CE,\text{sat}}}{R_C}$, the transistor saturates and $V_{out}\approx0.2$ V (LOW).
So the circuit is an **inverter (NOT gate)**: this is the basis of digital logic. The base current is $I_B=(V_{in}-0.7)/R_B$.

### Transistor as an amplifier
Biased in the active region, a small change $\Delta I_B$ gives $\Delta I_C=\beta\Delta I_B$. A small signal $v_{in}$ at the base produces a collector voltage swing $v_{out}=-\beta i_bR_C$. If the small-signal input resistance of the base–emitter junction is $r_\pi=v_{be}/i_b$, then
$$\boxed{A_v=\frac{v_{out}}{v_{in}}=-\frac{\beta R_C}{r_\pi}}.$$
The negative sign means a $180^\circ$ phase shift. Here $r_\pi=\beta\,V_T/I_C$ with $V_T=k_BT/e=25.85$ mV, so $A_v=-I_CR_C/V_T=-g_mR_C$ with transconductance $g_m=I_C/V_T$. The power gain arises because the output power is taken from the supply $V_{CC}$.

---

## 8. Digital Logic Gates

A digital circuit uses two voltage levels, **1 (HIGH, e.g. 5 V)** and **0 (LOW, 0 V)**. A **logic gate** produces an output according to the inputs. The behaviour is shown by a **truth table**, with Boolean expressions using $+$ for OR, $\cdot$ for AND and $A'$ (or $\bar A$) for NOT.

![Logic gates](assets/ch039-gates.svg)

| A | B | AND | OR | NAND | NOR | XOR |
|---|---|---|---|---|---|---|
| 0 | 0 | 0 | 0 | 1 | 1 | 0 |
| 0 | 1 | 0 | 1 | 1 | 0 | 1 |
| 1 | 0 | 0 | 1 | 1 | 0 | 1 |
| 1 | 1 | 1 | 1 | 0 | 0 | 0 |

NOT: $A=0\to1$, $A=1\to0$.

- **AND** $Y=A\cdot B$: output 1 only if both inputs are 1.
- **OR** $Y=A+B$: output 1 if at least one input is 1.
- **NOT** $Y=A'$: inverts.
- **NAND** $Y=(AB)'$: AND followed by NOT; output 0 only when both are 1.
- **NOR** $Y=(A+B)'$: OR followed by NOT; output 1 only when both are 0.
- **XOR** $Y=A\oplus B=AB'+A'B$: output 1 if the inputs differ ("odd parity"). **XNOR** $=(A\oplus B)'=AB+A'B'$ is 1 if the inputs are equal.

### Boolean algebra
| Identity | AND form | OR form |
|---|---|---|
| Identity | $A\cdot1=A$ | $A+0=A$ |
| Null | $A\cdot0=0$ | $A+1=1$ |
| Idempotent | $A\cdot A=A$ | $A+A=A$ |
| Complement | $A\cdot A'=0$ | $A+A'=1$ |
| Double negation | $(A')'=A$ | |
| Commutative | $AB=BA$ | $A+B=B+A$ |
| Associative | $(AB)C=A(BC)$ | $(A+B)+C=A+(B+C)$ |
| Distributive | $A(B+C)=AB+AC$ | $A+BC=(A+B)(A+C)$ |
| Absorption | $A(A+B)=A$ | $A+AB=A$ |
| Useful | | $A+A'B=A+B$ |

### De Morgan's laws
$$\boxed{(A+B)'=A'\cdot B',\qquad(A\cdot B)'=A'+B'}.$$
In words: complementing a sum gives the product of complements, and vice versa. Proof by truth table: for $(A\cdot B)'$ and $A'+B'$ both give $1,1,1,0$ for $(AB)=00,01,10,11$.

### Universal gates
NAND and NOR are **universal**: any Boolean function can be built using only NAND gates (or only NOR gates).
- NOT: $A'=(A\cdot A)'$ (tie both inputs together).
- AND: $A\cdot B=((AB)')'$ (NAND followed by a NOT-connected NAND).
- OR: $A+B=(A'\cdot B')'$ (De Morgan): invert each input and then NAND.
- XOR from four NAND gates: let $N_1=(AB)'$; then $Y=\big((A\cdot N_1)'\cdot(B\cdot N_1)'\big)'=A\oplus B$.

Since NAND needs fewer transistors, integrated circuits use mostly NAND (or NOR) gates, which are also used to build adders, memory (flip-flops) and processors. A half-adder adds two bits with $\text{Sum}=A\oplus B$ and $\text{Carry}=A\cdot B$.

---

## Worked Examples

### Example 1 — Intrinsic carriers versus temperature

**Given:**
- Si, $E_g=1.12$ eV
- $k_B=8.617\times10^{-5}$ eV/K
- $n_i\propto T^{3/2}e^{-E_g/2k_BT}$

**Find:** the ratio $n_i(350\ \text{K})/n_i(300\ \text{K})$.

**Solution:**

**Step 1 — Write the ratio.**

$$\frac{n_i(350)}{n_i(300)}=\left(\frac{350}{300}\right)^{3/2}\exp\!\left[-\frac{E_g}{2k_B}\left(\frac1{350}-\frac1{300}\right)\right]$$

**Step 2 — Power-law factor.**

$$\left(\frac{350}{300}\right)^{1.5}=1.260$$

**Step 3 — Exponent.**

$$\frac{E_g}{2k_B}=\frac{1.12}{2(8.617\times10^{-5})}=6499\ \text{K}$$

$$\frac1{350}-\frac1{300}=-4.762\times10^{-4}\ \text{K}^{-1}$$

$$\text{exponent}=6499\times4.762\times10^{-4}=3.095\ \Rightarrow\ e^{3.095}=22.1$$

**Step 4 — Combine.**

$$\text{ratio}=1.260\times22.1=27.8$$

**Check:** A 17 % rise of $T$ makes $n_i$ almost 28 times larger because the exponential factor dominates ✓.

**Answer:** $n_i(350)/n_i(300)\approx27.8$.

### Example 2 — Conductivity of n-type silicon

**Given:**
- $n=1.0\times10^{22}$ m⁻³
- $\mu_n=0.14$ m²/V·s
- Holes negligible

**Find:** $\sigma$ and $\rho$.

**Solution:**

**Step 1 — Conductivity.**

$$\sigma=en\mu_n=(1.602\times10^{-19})(10^{22})(0.14)=224\ \text{S/m}$$

**Step 2 — Resistivity.**

$$\rho=\frac1\sigma=4.5\times10^{-3}\ \Omega\cdot\text{m}$$

**Check:** The intrinsic value is about $4\times10^{-4}$ S/m (Level B 2): doping increased conductivity by $5\times10^{5}$ ✓.

**Answer:** $\sigma=224$ S/m, $\rho=4.5\times10^{-3}$ Ω·m.

### Example 3 — Carriers in doped silicon

**Given:**
- $N_D=2.0\times10^{22}$ m⁻³ of phosphorus
- $T=300$ K, $n_i=1.5\times10^{16}$ m⁻³

**Find:** $n$ and $p$.

**Solution:**

**Step 1 — Electron density.** Since $N_D\gg n_i$,

$$n\approx N_D=2.0\times10^{22}\ \text{m}^{-3}$$

**Step 2 — Hole density from mass action.**

$$p=\frac{n_i^{2}}{n}=\frac{2.25\times10^{32}}{2.0\times10^{22}}=1.1\times10^{10}\ \text{m}^{-3}$$

**Check:** Electrons outnumber holes by $\sim10^{12}$: the material is n-type with a negligible number of holes ✓.

**Answer:** $n=2.0\times10^{22}$ m⁻³, $p=1.1\times10^{10}$ m⁻³.

### Example 4 — Built-in potential

**Given:**
- Symmetric junction, $N_A=N_D=10^{22}$ m⁻³
- $T=300$ K, $k_BT/e=25.85$ mV
- $n_i=1.5\times10^{16}$ m⁻³

**Find:** $V_0$.

**Solution:**

**Step 1 — Formula and substitution.**

$$V_0=\frac{k_BT}{e}\ln\frac{N_AN_D}{n_i^{2}}=0.02585\ln\frac{10^{22}\cdot10^{22}}{(1.5\times10^{16})^{2}}$$

**Step 2 — Evaluate.**

$$V_0=0.02585\ln\!\left(4.44\times10^{11}\right)=0.02585(26.82)=0.693\ \text{V}$$

**Check:** The value lies within 0.6–0.8 V and below $E_g/e=1.12$ V, as it must (it approaches $E_g/e$ only for extreme doping) ✓.

**Answer:** $V_0=0.693$ V.

### Example 5 — Forward-biased diode circuit

**Given:**
- 12 V supply
- $R=330\ \Omega$
- Si diode (0.7 V drop)

**Find:** the current and power in the resistor.

**Solution:**

**Step 1 — Current.**

$$I=\frac{12-0.7}{330}=34.2\ \text{mA}$$

**Step 2 — Resistor power.**

$$P_R=I^{2}R=(0.0342)^{2}(330)=0.386\ \text{W}$$

**Check:** The power in the diode is $0.7\times0.0342=24$ mW; the total $0.41$ W equals $12\ \text{V}\times34.2\ \text{mA}$ ✓.

**Answer:** $I=34.2$ mA, $P_R=0.386$ W.

### Example 6 — Half-wave rectifier

**Given:**
- Transformer secondary 12 V rms
- Half-wave rectifier with a Si diode

**Find:** the peak voltage and the average (dc) output.

**Solution:**

**Step 1 — Peak of the secondary.**

$$V_p=12\sqrt2=16.97\ \text{V}$$

**Step 2 — Peak output.** Subtract the diode drop.

$$V_{\text{out,peak}}=16.97-0.7=16.27\ \text{V}$$

**Step 3 — Average output.**

$$V_{dc}=\frac{16.27}{\pi}=5.18\ \text{V}$$

**Check:** $V_{dc}$ is about one third of the peak, as expected for half-wave rectification ✓.

**Answer:** $V_{\text{out,peak}}=16.27$ V, $V_{dc}=5.18$ V.

### Example 7 — Ripple of a filtered full-wave rectifier

**Given:**
- 50 Hz mains, full-wave rectifier
- $I=0.20$ A
- $C=2200\ \mu$F

**Find:**
- The ripple $\Delta V$
- The capacitor needed for 0.2 V ripple

**Solution:**

**Step 1 — Ripple frequency.**

$$f_r=2f=100\ \text{Hz}$$

**Step 2 — Ripple voltage.**

$$\Delta V=\frac{I}{f_rC}=\frac{0.20}{100\times2200\times10^{-6}}=0.909\ \text{V}$$

**Step 3 — Capacitor for 0.2 V ripple.**

$$C=\frac{I}{f_r\,\Delta V}=\frac{0.20}{100\times0.2}=0.010\ \text{F}=10\,000\ \mu\text{F}$$

**Check:** Halving the ripple requires doubling $C$; the half-wave circuit would have twice the ripple (1.8 V) ✓.

**Answer:** $\Delta V=0.909$ V; $C=10\,000\ \mu$F.

### Example 8 — Zener regulator

**Given:**
- $V_{in}=15$ V
- $V_Z=9.1$ V
- $R_s=220\ \Omega$
- $R_L=1.0$ kΩ

**Find:** $I_L$, $I_Z$ and the power dissipated in the Zener.

**Solution:**

**Step 1 — Total current through $R_s$.**

$$I_{\text{total}}=\frac{15-9.1}{220}=26.8\ \text{mA}$$

**Step 2 — Load current.**

$$I_L=\frac{9.1}{1000}=9.1\ \text{mA}$$

**Step 3 — Zener current.**

$$I_Z=26.8-9.1=17.7\ \text{mA}$$

**Step 4 — Zener power.**

$$P_Z=V_ZI_Z=9.1\times0.0177=0.161\ \text{W}$$

**Check:** If the load is removed, $I_Z=26.8$ mA and $P_Z=244$ mW, so a 400 mW Zener is acceptable; a 250 mW one would be at its limit ✓.

**Answer:** $I_L=9.1$ mA, $I_Z=17.7$ mA, $P_Z=0.161$ W.

### Example 9 — LED current-limiting resistor and colour

**Given:**
- Red LED, $V_f=1.9$ V
- Operating current 15 mA
- 5.0 V supply
- Take $E_g=V_f\,e$

**Find:**
- Resistor $R$
- Actual current with a standard 220 Ω resistor
- Wavelength

**Solution:**

**Step 1 — Required resistor.**

$$R=\frac{5.0-1.9}{0.015}=207\ \Omega\ \to\ \text{use }220\ \Omega$$

**Step 2 — Actual current.**

$$I=\frac{3.1}{220}=14.1\ \text{mA}$$

**Step 3 — Wavelength.**

$$\lambda=\frac{1240}{1.9}=653\ \text{nm (red)}$$

**Check:** The LED is within its rating (the actual current is slightly less than 15 mA), and the wavelength lies in the red region (620–750 nm) ✓.

**Answer:** $R=207\ \Omega$ (use 220 Ω), $I=14.1$ mA, $\lambda=653$ nm.

### Example 10 — Photodiode cutoff wavelength

**Given:** silicon photodiode, $E_g=1.12$ eV.

**Find:** the longest wavelength it can detect, and whether it can detect 850 nm and 1550 nm.

**Solution:**

**Step 1 — Cutoff wavelength.**

$$\lambda_c=\frac{1240}{1.12}=1107\ \text{nm}$$

**Step 2 — 850 nm.** It is shorter than the cutoff, so it is detected.

**Step 3 — 1550 nm.** Its photon energy is below the gap, so it is not detected.

$$E=\frac{1240}{1550}=0.80\ \text{eV}\lt E_g$$

**Check:** This is why optical-fibre systems at 1550 nm use InGaAs photodiodes (smaller gap) rather than silicon ✓.

**Answer:** $\lambda_c=1107$ nm; 850 nm detected, 1550 nm not.

### Example 11 — Transistor as a switch

**Given:**
- $\beta=100$
- $V_{CC}=10$ V, $R_C=2.0$ kΩ, $R_B=100$ kΩ
- $V_{in}=10$ V, $V_{BE}=0.7$ V, $V_{CE,\text{sat}}=0.2$ V

**Find:** whether the transistor saturates and the output voltage.

**Solution:**

**Step 1 — Base current and the current it could drive.**

$$I_B=\frac{10-0.7}{100\ \text{k}\Omega}=93\ \mu\text{A}$$

$$\beta I_B=9.3\ \text{mA}$$

**Step 2 — Maximum collector current in saturation.**

$$I_{C,\text{sat}}=\frac{10-0.2}{2000}=4.9\ \text{mA}$$

**Step 3 — Compare.** Since $\beta I_B=9.3\ \text{mA}\gt4.9$ mA, the transistor is saturated.

$$V_{out}=0.2\ \text{V},\qquad I_C=4.9\ \text{mA}$$

**Check:** In saturation $I_C\lt\beta I_B$ ✓. The output is LOW for a HIGH input: a NOT gate.

**Answer:** Saturated; $V_{out}=0.2$ V, $I_C=4.9$ mA.

### Example 12 — Voltage gain of a common-emitter amplifier

**Given:**
- $\beta=100$
- $R_C=3.0$ kΩ
- $r_\pi=2.5$ kΩ
- Input signal 10 mV peak

**Find:**
- Gain $A_v$ and output amplitude
- Quiescent $I_C$ (from $r_\pi=\beta V_T/I_C$)

**Solution:**

**Step 1 — Voltage gain.**

$$A_v=-\frac{\beta R_C}{r_\pi}=-\frac{100\times3000}{2500}=-120$$

**Step 2 — Output amplitude.**

$$v_{out}=120\times10\ \text{mV}=1.2\ \text{V peak (inverted)}$$

**Step 3 — Quiescent collector current.**

$$I_C=\frac{\beta V_T}{r_\pi}=\frac{100(0.02585)}{2500}=1.03\ \text{mA}$$

**Check:** The DC drop across $R_C$ is $1.03\ \text{mA}\times3\ \text{k}\Omega=3.1$ V, which is larger than the 1.2 V swing, so the output does not clip if $V_{CC}$ is several volts higher ✓.

**Answer:** $A_v=-120$, $v_{out}=1.2$ V peak, $I_C=1.03$ mA.

### Example 13 — Boolean simplification

**Given:** $Y=AB+AB'+A'B$.

**Find:** the simplest form.

**Solution:**

**Step 1 — Combine the first two terms.**

$$AB+AB'=A(B+B')=A$$

**Step 2 — Remaining expression.**

$$Y=A+A'B$$

**Step 3 — Distributive law.**

$$A+A'B=(A+A')(A+B)=A+B$$

$$Y=A+B$$

**Check:** The truth table of $Y$ is $0,1,1,1$ for $AB=00,01,10,11$: the OR table ✓.

**Answer:** $Y=A+B$.

### Example 14 — XOR from NAND gates

**Given:** four NAND gates with

- $N_1=(AB)'$
- $N_2=(AN_1)'$
- $N_3=(BN_1)'$
- $Y=(N_2N_3)'$

**Find:** the truth table of $Y$.

**Solution:**

**Step 1 — Evaluate every row.**

| A | B | $N_1$ | $N_2$ | $N_3$ | $Y$ |
|---|---|---|---|---|---|
| 0 | 0 | 1 | 1 | 1 | 0 |
| 0 | 1 | 1 | 1 | 0 | 1 |
| 1 | 0 | 1 | 0 | 1 | 1 |
| 1 | 1 | 0 | 1 | 1 | 0 |

**Check:** The output column is $0,1,1,0$: XOR. Algebraically,

$$Y=AN_1+BN_1=N_1(A+B)=(AB)'(A+B)=A\oplus B\ ✓$$

**Answer:** $Y=A\oplus B$ (XOR).

---

## Common Mistakes

1. **Thinking that p-type material has a net positive charge.** Both p-type and n-type materials are electrically neutral; the mobile carriers are balanced by fixed ions.
2. **Saying that current in a p–n junction cannot flow in reverse.** A small reverse saturation current always flows, and a large reverse voltage causes breakdown.
3. **Mixing up the polarity.** Forward bias is p side positive. The arrow of the diode symbol points from p to n in the direction of conventional current.
4. **Forgetting the diode drop** (0.7 V for Si) in rectifier and regulator calculations, or applying it once in a bridge rectifier, where two diodes conduct (1.4 V).
5. **Using the rms voltage for the peak.** $V_p=\sqrt2V_{rms}$; the capacitor charges to the peak.
6. **Believing that semiconductors behave like metals when heated.** Heating increases the number of carriers exponentially, so the resistance falls.
7. **Using $I_C=\beta I_B$ in saturation.** In saturation $I_C$ is limited by the external circuit: $I_C\approx(V_{CC}-0.2)/R_C\lt\beta I_B$.
8. **Confusing $\alpha$ and $\beta$.** $\alpha=I_C/I_E\lt1$ (about 0.99); $\beta=I_C/I_B\gg1$.
9. **Reading NAND as "not AND for each input"** and forgetting De Morgan: $(AB)'=A'+B'$, not $A'B'$.
10. **Saying that an LED requires no resistor.** The exponential I–V curve means a tiny increase of voltage produces a huge current; always use a series resistor.

---

## Practice Problems

Use $k_B=8.617\times10^{-5}$ eV/K, $k_BT/e=25.85$ mV at 300 K, $e=1.602\times10^{-19}$ C, $hc=1240$ eV·nm, and for silicon at 300 K: $n_i=1.5\times10^{16}$ m$^{-3}$, $\mu_n=0.14$, $\mu_p=0.048$ m$^2$/V·s, $E_g=1.12$ eV, $\varepsilon_r=11.7$, $\varepsilon_0=8.854\times10^{-12}$ F/m. Take a Si diode drop of 0.7 V.

### Level A

1. Germanium has $E_g=0.67$ eV. What is the longest wavelength of light that can create an electron–hole pair?
2. Can green light of wavelength 550 nm excite electrons across the gap in silicon? Find the photon energy.
3. Silicon is doped with $10^{22}$ m$^{-3}$ of phosphorus. Is it n- or p-type? Find the electron and hole densities.
4. State whether boron and arsenic produce p-type or n-type silicon, and name the majority carrier for each.
5. A silicon diode is in series with a 470 Ω resistor and a 9.0 V battery (forward). Find the current.
6. Find the peak voltage of a 6.0 V rms alternating source.
7. What is the output frequency of (a) a half-wave and (b) a full-wave rectifier fed from 50 Hz mains?
8. A 5.1 V Zener with $R_s=470\ \Omega$ is supplied from 12 V and has no load. Find $I_Z$ and $P_Z$.
9. Find the photon energy emitted by an LED of wavelength 470 nm.
10. A transistor has $\beta=150$ and base current 40 $\mu$A. Find $I_C$, $I_E$ and $\alpha$.
11. Write the truth table of a two-input NOR gate. For which input is the output 1?
12. Use De Morgan's law to write $(A+B)'$ as a product, and verify for $A=1$, $B=0$.

### Level B

1. Find the factor by which $n_i$ of germanium ($E_g=0.67$ eV) changes between 300 K and 400 K.
2. Calculate the conductivity and resistivity of intrinsic silicon at 300 K.
3. A p-type Si sample has $N_A=5\times10^{21}$ m$^{-3}$. Find its conductivity and compare it with the intrinsic value.
4. A silicon junction has $N_A=10^{23}$ m$^{-3}$ and $N_D=10^{22}$ m$^{-3}$. Find the built-in potential and the depletion width with no bias.
5. A diode has $I_0=1.0\times10^{-12}$ A at 300 K. Find $I$ at $V=0.60$ V, and the voltage needed for $I=10$ mA.
6. A bridge rectifier is supplied from a 230 V rms mains through a 20:1 step-down transformer. Find the peak dc output (with silicon diodes) and the peak inverse voltage across each diode.
7. A 50 Hz full-wave rectifier supplies a 0.50 A load. What capacitor limits the ripple to 0.50 V peak-to-peak?
8. A 6.8 V Zener with $R_s=100\ \Omega$ is supplied from 12 V. If the minimum Zener current is 5 mA, find the smallest load resistance that can be regulated.
9. A solar panel has 60 cells in series, each giving 0.6 V at 6.9 A in full sun. Find its output voltage and power. How much power would 10 m$^2$ of panels with 18% efficiency produce in 1000 W/m$^2$?
10. For $V_{CC}=12$ V, $R_C=1.5$ k$\Omega$, $\beta=80$ and a 5 V input, find the largest $R_B$ that ensures saturation ($V_{CE,\text{sat}}=0.2$ V).
11. A transistor has $I_B=20\ \mu$A and $I_E=2.02$ mA. Find $I_C$, $\beta$ and $\alpha$.
12. Simplify $Y=(A+B)(A+C)$ using Boolean algebra, and give the truth-table check for $A=0$, $B=C=1$.

### Level C

1. A silicon sample is doped with $N_D=10^{16}$ m$^{-3}$ at a temperature where $n_i=1.5\times10^{16}$ m$^{-3}$. Use the exact charge-neutrality formula to find $n$ and $p$ (in m$^{-3}$), and comment on whether the sample is truly n-type.
2. Show that at constant current the forward voltage of a diode changes with temperature at a rate $\dfrac{dV}{dT}=\dfrac{V-E_g/e-3k_BT/e}{T}$ (take $I_0\propto T^{3}e^{-E_g/k_BT}$), and evaluate it for $V=0.65$ V at 300 K.
3. A silicon photodiode of area 4 cm$^2$ receives monochromatic light of wavelength 600 nm with intensity 100 W/m$^2$. If every photon produces one electron, find the photocurrent. What fraction of the photon energy is wasted as heat?
4. A transistor amplifier is biased at $I_C=1.0$ mA with $R_C=5.0$ k$\Omega$. Show that the voltage gain is $-I_CR_C/V_T$ and evaluate it.
5. Prove that NOR is a universal gate by constructing NOT, OR and AND from NOR gates only.
6. A full adder adds bits $A$, $B$ and a carry-in $C_{in}$ with $\text{Sum}=A\oplus B\oplus C_{in}$ and $C_{out}=AB+C_{in}(A\oplus B)$. Find the output for $A=B=C_{in}=1$ and for $A=1,B=0,C_{in}=1$.
7. A 9.1 V Zener has a maximum power rating of 1.0 W. It is supplied from 20 V through $R_s$ and may operate with no load. Find the minimum safe $R_s$.
8. In the n-type silicon of Example 2 ($n=10^{22}$ m$^{-3}$, $\mu_n=0.14$ m$^2$/V·s) a field of 100 V/m is applied. Find the electron drift speed and the current density. What current flows in a 1 mm$^2$ cross-section?

---

## Chapter Summary

- Bands: metals have partially filled or overlapping bands; insulators have $E_g\gtrsim5$ eV; semiconductors have $E_g\sim1$ eV and conduct by electrons and holes.
- $n_i\propto T^{3/2}e^{-E_g/2k_BT}$; $\sigma=e(n\mu_n+p\mu_p)$; doping gives n-type (donors) or p-type (acceptors); $np=n_i^{2}$.
- A p–n junction has a depletion region and built-in potential $V_0=\frac{k_BT}e\ln\frac{N_AN_D}{n_i^{2}}$; $I=I_0(e^{eV/k_BT}-1)$; Si drops about 0.7 V when conducting.
- Half-wave: $V_{dc}=V_p/\pi$; full-wave: $2V_p/\pi$; the filter ripple is $\Delta V=I/(f_rC)$.
- A Zener diode holds a constant reverse voltage and regulates against changes in supply and load.
- LEDs emit photons with $\lambda\approx hc/E_g$; photodiodes and solar cells absorb photons with $hf\ge E_g$.
- BJT: $I_E=I_B+I_C$, $\beta=I_C/I_B$, $\alpha=\beta/(1+\beta)$; saturated switch = NOT gate; amplifier gain $A_v=-\beta R_C/r_\pi$.
- Logic: AND, OR, NOT, NAND, NOR, XOR; De Morgan $(A+B)'=A'B'$, $(AB)'=A'+B'$; NAND and NOR are universal.

---

## Formula Sheet

| Quantity | Formula |
|---|---|
| Intrinsic carriers | $n_i\propto T^{3/2}e^{-E_g/2k_BT}$ |
| Conductivity | $\sigma=e(n\mu_n+p\mu_p)$ |
| Drift speed | $v_d=\mu E$ |
| Mass action | $np=n_i^{2}$ |
| Neutrality (n-type) | $n=\frac{N_D}2+\sqrt{(N_D/2)^{2}+n_i^{2}}$ |
| Built-in potential | $V_0=\frac{k_BT}e\ln\frac{N_AN_D}{n_i^{2}}$ |
| Depletion width | $W=\sqrt{\frac{2\varepsilon(V_0-V)}e(\frac1{N_A}+\frac1{N_D})}$ |
| Diode equation | $I=I_0(e^{eV/k_BT}-1)$ |
| Dynamic resistance | $r_d=k_BT/(eI)$ |
| Half-wave, full-wave | $V_{dc}=V_p/\pi$, $V_{dc}=2V_p/\pi$ |
| Ripple | $\Delta V=I/(f_rC)$ |
| Zener currents | $I_s=(V_{in}-V_Z)/R_s=I_Z+I_L$ |
| LED / photodiode wavelength | $\lambda=hc/E_g=1240/E_g\ (\text{nm},\ \text{eV})$ |
| BJT currents | $I_E=I_B+I_C$, $\beta=I_C/I_B$, $\alpha=\beta/(1+\beta)$ |
| Switch saturation | $I_{C,\text{sat}}=(V_{CC}-V_{CE,\text{sat}})/R_C$ |
| Amplifier gain | $A_v=-\beta R_C/r_\pi=-g_mR_C$, $g_m=I_C/V_T$ |
| De Morgan | $(A+B)'=A'B'$, $(AB)'=A'+B'$ |
| XOR | $A\oplus B=AB'+A'B$ |

---

## Answer Key

### Level A
- **A1.** $\lambda=1240/0.67=1851$ nm (infrared)
- **A2.** $E=1240/550=2.25$ eV, which exceeds 1.12 eV, so yes
- **A3.** n-type (phosphorus is a donor)
  - $n\approx10^{22}$ m⁻³
  - $p=n_i^{2}/n=2.3\times10^{10}$ m⁻³
- **A4.** Boron: p-type, holes; arsenic: n-type, electrons
- **A5.** $I=(9.0-0.7)/470=17.7$ mA
- **A6.** $V_p=6.0\sqrt2=8.49$ V
- **A7.** (a) 50 Hz; (b) 100 Hz
- **A8.** $I_Z=(12-5.1)/470=14.7$ mA, $P_Z=5.1\times0.0147=75$ mW
- **A9.** $E=1240/470=2.64$ eV
- **A10.** $I_C=150\times40\ \mu\text{A}=6.0$ mA, $I_E=6.04$ mA, $\alpha=150/151=0.993$
- **A11.** NOR: $00\to1$, $01\to0$, $10\to0$, $11\to0$; output is 1 only for $A=B=0$
- **A12.** $(A+B)'=A'\cdot B'$; for $A=1,B=0$: LHS $=(1)'=0$, RHS $=0\cdot1=0$ ✓

### Level B
- **B1.** Ratio $\approx39$
  - $(400/300)^{1.5}\exp\!\left[\frac{0.67}{2(8.617\times10^{-5})}\left(\frac1{300}-\frac1{400}\right)\right]=1.540\times25.5$
  - The exponent is $3889\times8.33\times10^{-4}=3.24$
- **B2.** $\sigma=4.4\times10^{-4}$ S/m, $\rho=2.3\times10^{3}\ \Omega\cdot$m
  - $\sigma=1.602\times10^{-19}\times1.5\times10^{16}\times0.183$
- **B3.** $\sigma=ep\mu_p=1.602\times10^{-19}\times5\times10^{21}\times0.048=38$ S/m, about 87 000 times the intrinsic value
- **B4.** $V_0=0.753$ V, $W=0.33\ \mu$m
  - $V_0=0.02585\ln\frac{10^{45}}{2.25\times10^{32}}=0.02585(29.12)$
  - $W=\sqrt{\frac{2(1.036\times10^{-10})(0.753)}{1.602\times10^{-19}}(1.1\times10^{-22})}=3.3\times10^{-7}$ m
- **B5.** $I=12$ mA; $V=0.595$ V for 10 mA
  - $I=10^{-12}(e^{0.6/0.02585}-1)=10^{-12}(1.2\times10^{10})$
  - For $10$ mA: $V=0.02585\ln(10^{10})$
- **B6.** Peak dc output $14.9$ V, PIV $\approx16.3$ V
  - $V_{rms}=11.5$ V, $V_p=16.26$ V
  - Peak dc output $16.26-1.4=14.9$ V
  - PIV $\approx V_p=16.3$ V
- **B7.** $C=10$ mF
  - $f_r=100$ Hz
  - $C=\dfrac{0.50}{100\times0.50}=0.010$ F
- **B8.** $R_{L,\min}=145\ \Omega$
  - $I_{\text{total}}=(12-6.8)/100=52$ mA
  - $I_{L,\max}=52-5=47$ mA
  - $R_{L,\min}=6.8/0.047$
- **B9.** $V=36$ V, $P=250$ W; for 10 m² at 18 %: $P=1800$ W
  - $V=60\times0.6=36$ V
  - $P=36\times6.9=250$ W
  - $P=0.18\times1000\times10=1800$ W
- **B10.** $R_B=43.7$ kΩ (use a smaller value, e.g. 33 kΩ, for firm saturation)
  - $I_{C,\text{sat}}=11.8/1500=7.87$ mA
  - $I_B=7.87/80=98\ \mu$A
  - $R_B=(5-0.7)/98\ \mu\text{A}$
- **B11.** $I_C=2.00$ mA, $\beta=100$, $\alpha=0.990$
  - $I_C=I_E-I_B$
  - $\beta=2.00\ \text{mA}/20\ \mu\text{A}$
  - $\alpha=2.00/2.02$
- **B12.** $(A+B)(A+C)=A+BC$ (distributive law)
  - Check $A=0,B=C=1$: LHS $=(1)(1)=1$, RHS $=0+1=1$ ✓

### Level C
- **C1.** $n=2.08\times10^{16}$ m⁻³, $p=1.08\times10^{16}$ m⁻³
  - $n=5\times10^{15}+\sqrt{(5\times10^{15})^{2}+(1.5\times10^{16})^{2}}$
  - $p=n_i^{2}/n$
  - Holes are more than half as numerous as electrons: the temperature is so high that the material approaches intrinsic
  - Hint: $n-p=N_D$
- **C2.** $\dfrac{dV}{dT}=-1.8$ mV/K at $V=0.65$ V
  - $I=I_0e^{eV/k_BT}$ with $I_0\propto T^{3}e^{-E_g/k_BT}$
  - At fixed $I$: $\ln I=\text{const}+3\ln T-\frac{E_g}{k_BT}+\frac{eV}{k_BT}$
  - Setting $d/dT=0$: $\frac{dV}{dT}=\frac{V-E_g/e-3k_BT/e}{T}$
  - For $V=0.65$ V: $\frac{0.65-1.12-0.0776}{300}=-1.8$ mV/K
  - Hint: differentiate $\ln I$ with respect to $T$
- **C3.** $I=19$ mA; fraction lost to heat $=46\%$
  - $P=100\times4\times10^{-4}=0.040$ W
  - $E_\gamma=1240/600=2.067$ eV $=3.31\times10^{-19}$ J
  - Photon rate $=1.21\times10^{17}$ s⁻¹
  - $I=1.21\times10^{17}\times1.602\times10^{-19}=19$ mA
  - Each electron uses at most 1.12 eV, so $(2.07-1.12)/2.07=46\%$ is lost
  - Hint: current $=e\times$ photon rate
- **C4.** $A_v=-193$
  - $A_v=-\beta R_C/r_\pi$ with $r_\pi=\beta V_T/I_C$ gives $A_v=-I_CR_C/V_T$
  - $A_v=-(1.0\times10^{-3})(5000)/0.02585$
  - Hint: $g_m=I_C/V_T=38.7$ mS
- **C5.** Build NOT, OR and AND from NOR gates alone
  - NOT: $A'=(A+A)'$ (tie inputs)
  - OR: $A+B=((A+B)')'$, i.e. NOR followed by a NOR-wired NOT
  - AND: $AB=(A'+B')'$, i.e. invert each input with a NOR-NOT, then NOR them
  - Hint: De Morgan
- **C6.** For $1,1,1$: Sum $=1$, $C_{out}=1$; for $1,0,1$: Sum $=0$, $C_{out}=1$
  - $1\oplus1\oplus1=1$; $C_{out}=1+1\cdot0=1$
  - $1\oplus0\oplus1=0$; $C_{out}=0+1\cdot1=1$
  - Hint: binary $1+1+1=11_2$ and $1+0+1=10_2$
- **C7.** $R_s\ge99\ \Omega$ (use 120 Ω or more for margin)
  - $I_{\max}=P/V_Z=1.0/9.1=0.110$ A
  - $R_s\ge(20-9.1)/0.110$
  - Hint: with no load all current flows through the Zener
- **C8.** $v_d=14$ m/s, $J=2.24\times10^{4}$ A/m², $I=22$ mA
  - $v_d=\mu E=0.14\times100$
  - $J=\sigma E=224\times100$
  - $I=J\,A=2.24\times10^{4}\times10^{-6}$
  - Hint: $J=nev_d$ gives the same result
