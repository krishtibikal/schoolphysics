# Chapter 25 — Current, Resistance and Ohm's Law
*Grade 12*

## Learning Goals
By the end of this chapter you will be able to:
- Define electric current and current density, and relate them to the drift velocity of charge carriers: $I = nAev_d$ and $\vec J = nq\vec v_d$.
- Explain why electrons drift slowly yet a lamp lights instantly, and estimate drift speeds, collision times and mean free paths.
- State Ohm's law in its macroscopic form $V = IR$ and its microscopic form $\vec J = \sigma\vec E$, and recognise when a device is non-ohmic.
- Derive $R = \rho L/A$ and use it, including for non-uniform conductors by integration.
- Describe the temperature dependence of resistivity for metals, semiconductors and superconductors, and use $\rho = \rho_0[1+\alpha(T-T_0)]$.
- Derive $\sigma = ne^2\tau/m$ from the Drude model of conduction and interpret it.
- Calculate electrical power and energy, Joule heating, and cost of electrical energy.
- Analyse a real source with an EMF and an internal resistance, including terminal voltage and efficiency.
- Read a resistor colour code and describe the behaviour of diodes, thermistors, filament lamps and superconductors.

## Key Terms
**electric current**, **current density**, **drift velocity**, **mobility**, **Ohm's law**, **resistance**, **resistivity**, **conductivity**, **temperature coefficient of resistivity**, **Drude model**, **relaxation (collision) time**, **mean free path**, **Joule heating**, **electromotive force (EMF)**, **internal resistance**, **terminal voltage**, **non-ohmic**, **thermistor**, **superconductor**, **critical temperature**.

---

## 1. What Is an Electric Current?

In earlier chapters charges sat still: electrostatics ([Chapter 20](020-electric-charge.md) onward, and [Chapter 23](023-electric-potential.md) for potential). A conductor in electrostatic equilibrium has $\vec E = 0$ inside. The moment we connect the two ends of a wire to a **battery** (a device that maintains a potential difference), an electric field is set up inside the wire, the free charges are no longer in equilibrium, and they move. A net flow of charge is an **electric current**.

**Definition.** If a net charge $\Delta Q$ passes through a cross-section of a conductor in time $\Delta t$, the average current is $I_{av} = \Delta Q/\Delta t$; the instantaneous current is

$$I = \frac{dQ}{dt}.$$

The SI unit is the **ampere** (A), $1\ \text{A} = 1\ \text{C/s}$. (The ampere is one of the seven base SI units; we will see its definition in [Chapter 28](028-magnetic-sources.md).)

**Conventional current.** Historically (Franklin) current was defined as the flow of *positive* charge. In metals the actual carriers are electrons, which move opposite to the conventional current. Both pictures give identical circuit behaviour; we always draw current from the positive terminal through the external circuit to the negative terminal. Current is a **scalar** (it has a sign relative to a chosen direction along the wire, but it does not obey vector addition: currents merely add algebraically at a junction).

If $I$ is constant, $Q = It$. For time-varying current,

$$Q = \int_{t_1}^{t_2} I\,dt.$$

Because $e = 1.602\times10^{-19}$ C, a current of 1 A corresponds to $1/(1.602\times10^{-19}) = 6.24\times10^{18}$ electrons per second.

**Charge carriers.** Different conductors have different carriers: electrons in metals, both electrons and holes in semiconductors, positive and negative ions in electrolytes and plasmas. In all cases $I$ counts the net charge transfer, so positive carriers moving right and negative carriers moving left both contribute positive current to the right.

---

## 2. Drift Velocity

Inside a copper wire there are about $8.5\times10^{28}$ free electrons per cubic metre (roughly one per atom). Without an applied field they move randomly with the **Fermi speed** (about $1.6\times10^6$ m/s for copper — a quantum effect, much larger than any thermal estimate would suggest), changing direction at every collision with lattice ions and impurities. Their average velocity is zero, so there is no net current.

Apply a field $\vec E$. Each electron receives an acceleration $-e\vec E/m$ between collisions, so the random motion acquires a small systematic **drift** opposite to $\vec E$. The average velocity is the **drift velocity** $v_d$.

![Drift of electrons in a wire and the charge crossing a plane](assets/ch025-drift.svg)

### 2.1 Current in terms of drift speed

Let a conductor of cross-section $A$ contain $n$ carriers per unit volume, each of charge $q$, all drifting with speed $v_d$. In time $\Delta t$ every carrier that is within a distance $v_d\Delta t$ upstream of a chosen plane crosses it. These carriers fill a volume $Av_d\Delta t$, and contain $nAv_d\Delta t$ carriers. Therefore

$$\Delta Q = nqAv_d\,\Delta t \quad\Longrightarrow\quad I = nqAv_d. \tag{25.1}$$

For electrons $q = -e$, but we quote magnitude: $I = nAev_d$.

### 2.2 Current density

The current per unit area, a vector pointing along the conventional-current direction, is the **current density**

$$\vec J = nq\vec v_d, \qquad J = \frac{I}{A}\ \ (\text{uniform case}). \tag{25.2}$$

Its SI unit is A/m². For a non-uniform distribution, the current through any surface $S$ is the flux of $\vec J$:

$$I = \int_S \vec J\cdot d\vec A. \tag{25.3}$$

Conservation of charge in continuous form: net current out of a closed surface equals the rate of decrease of enclosed charge. In steady state $\oint \vec J\cdot d\vec A = 0$, which is why current is the same at every cross-section of a wire (and gives Kirchhoff's junction rule, [Chapter 26](026-dc-circuits.md)).

### 2.3 How slow is "slow"?

**Why it works.** The drift speed is tiny. For $I = 10$ A in a copper wire of cross-section $2.0\ \text{mm}^2$,

$$v_d = \frac{I}{nAe} = \frac{10}{(8.5\times10^{28})(2.0\times10^{-6})(1.602\times10^{-19})} = 3.7\times10^{-4}\ \text{m/s}.$$

That is a fraction of a millimetre per second; it would take about 45 minutes for an electron to crawl a metre. Why then does a lamp light immediately when we flick the switch? Because the *electric field* — the signal — propagates along the wire at a speed close to $c$ (actually at a speed set by the wire and its insulation, typically 50–99% of $c$), and it drives *all* the free electrons throughout the circuit simultaneously, like turning on a water pipe that is already full. The electrons in the filament start moving at once, and it is the energy carried by the fields, not the electrons themselves, that flows.

### 2.4 Mobility

Experimentally $v_d$ is proportional to $E$ for modest fields. The proportionality constant is the **mobility**

$$\mu = \frac{v_d}{E}\qquad(\text{units: } \text{m}^2/(\text{V·s})). \tag{25.4}$$

Mobility is positive by convention; it tells how readily carriers respond to a field. For copper $\mu \approx 4.4\times10^{-3}\ \text{m}^2/(\text{V·s})$. In semiconductors, with far fewer carriers, mobilities are larger (silicon electrons: about $0.14\ \text{m}^2/(\text{V·s})$) and the carrier density is variable.

---

## 3. Ohm's Law, Resistance and Resistivity

### 3.1 Macroscopic form

Georg Ohm (1827) found that for many conductors (especially metals at constant temperature) the current is proportional to the potential difference across them:

$$V = IR. \tag{25.5}$$

The constant $R$ is the **resistance**; its unit is the **ohm**, $1\ \Omega = 1\ \text{V/A}$. A conductor obeying (25.5) with $R$ independent of $V$ and $I$ is **ohmic**; its $V$–$I$ graph is a straight line through the origin. It is important to see that Ohm's law is not a fundamental law like Gauss's law; it is an *empirical property of certain materials*, and the definition $R = V/I$ applies to any device (ohmic or not), giving the resistance at a given operating point.

### 3.2 Microscopic form

Consider a uniform cylinder of length $L$ and cross-section $A$ with a uniform field $E$ along its length. Then $V = EL$ and $I = JA$. The resistance is $R = V/I = EL/(JA)$. For an ohmic material $J \propto E$:

$$\vec J = \sigma\vec E \quad\Longleftrightarrow\quad \vec E = \rho\vec J,\qquad \rho = \frac1\sigma. \tag{25.6}$$

Here $\sigma$ is the **conductivity** (S/m, where $1\ \text{S} = 1\ \Omega^{-1}$) and $\rho$ the **resistivity** ($\Omega\cdot$m). Substituting $E = \rho J$ into $R = EL/(JA)$ gives

$$\boxed{R = \frac{\rho L}{A}}. \tag{25.7}$$

Resistance depends on the *shape* (length, area) and on the *material* (resistivity). Doubling the length doubles $R$ (more obstacles in series); doubling the cross-section halves $R$ (more parallel channels).

| Material | $\rho$ at 20 °C ($\Omega\cdot$m) | $\alpha$ (K⁻¹) |
|---|---|---|
| Silver | $1.59\times10^{-8}$ | $3.8\times10^{-3}$ |
| Copper | $1.68\times10^{-8}$ | $3.9\times10^{-3}$ |
| Aluminium | $2.65\times10^{-8}$ | $3.9\times10^{-3}$ |
| Tungsten | $5.6\times10^{-8}$ | $4.5\times10^{-3}$ |
| Nichrome | $1.1\times10^{-6}$ | $0.4\times10^{-3}$ |
| Silicon (pure) | about $2.3\times10^{3}$ | about $-75\times10^{-3}$ |
| Glass | $10^{10}$ – $10^{14}$ | — |

### 3.3 Non-uniform conductors

When the cross-section or resistivity varies along the current path, slice the conductor into thin elements of length $dx$, each with resistance $dR = \rho\,dx/A(x)$, and add them in series:

$$R = \int \frac{\rho(x)}{A(x)}\,dx. \tag{25.8}$$

For radial flow between concentric cylinders or spheres, the current passes through *ever larger* areas; integrate $dR = \rho\,dr/A(r)$ over $r$ (see Examples and Level C).

### 3.4 Shape-dependence: stretching a wire

If a wire of fixed volume $V_0 = AL$ is stretched so that $L \to kL$, then $A \to A/k$, so $R = \rho L/A \to k^2R$. Doubling the length quadruples the resistance. A 1% increase in length gives a 2% increase in resistance (for small changes: $\Delta R/R \approx 2\Delta L/L$).

---

## 4. Temperature Dependence of Resistivity

### 4.1 Metals

In a metal, as temperature rises, lattice ions vibrate more violently and scatter electrons more frequently. Resistivity increases. Over moderate ranges it is nearly linear:

$$\rho(T) = \rho_0\bigl[1+\alpha(T-T_0)\bigr], \tag{25.9}$$

where $\rho_0$ is the resistivity at reference temperature $T_0$ (usually 20 °C or 0 °C), and $\alpha$ is the **temperature coefficient of resistivity**. Since $R\propto\rho$ (dimensions change little by comparison),

$$R(T) = R_0\bigl[1+\alpha(T-T_0)\bigr].$$

Formally $\alpha = \dfrac{1}{\rho_0}\dfrac{d\rho}{dT}$. Metals have $\alpha\sim+4\times10^{-3}\ \text{K}^{-1}$, so resistance rises by about 0.4% per kelvin. Alloys such as **constantan** and **manganin** have $\alpha\approx0$ and are used for precision resistors and standard resistances; **platinum** has a very reproducible $\alpha$ and is used in resistance thermometers.

Note that Eq. (25.9) is an approximation; for large temperature ranges, quote a higher-order polynomial or use $R_2/R_1 = (1+\alpha T_2)/(1+\alpha T_1)$ when $\alpha$ is defined at $0\,^\circ$C.

### 4.2 Semiconductors

A pure semiconductor has few free carriers at low temperature, but thermal energy excites electrons across the energy gap; $n$ increases roughly exponentially with $T$. The increase in $n$ far outweighs the reduced scattering time, so **resistivity falls with temperature**: $\alpha$ is negative. Devices exploiting this are **NTC thermistors** (negative temperature coefficient), with $R\propto e^{B/T}$.

### 4.3 Superconductors

In 1911 Kamerlingh Onnes cooled mercury below 4.2 K and found its resistance dropped abruptly to zero (below the detection limit). Below a **critical temperature** $T_c$ a superconductor has *exactly* zero DC resistance: a current set up in a superconducting ring circulates for years without decay. Key facts:

- Conventional superconductors: Nb ($T_c = 9.3$ K), Pb (7.2 K), Hg (4.2 K), Nb₃Sn (18 K). High-$T_c$ ceramics (YBCO) operate at about 90 K, above the boiling point of liquid nitrogen (77 K).
- Superconductivity is destroyed by a magnetic field above a **critical field** $B_c$ or by a current above a critical current.
- Superconductors expel magnetic field from their interior (the **Meissner effect**), which is why a magnet can levitate above one. This is more than "perfect conductivity".
- Explained by BCS theory (1957): electrons form **Cooper pairs** through lattice interactions and condense into a state with an energy gap.
- Applications: MRI magnets, particle-accelerator magnets (LHC), SQUID magnetometers, maglev trains.

![Resistivity versus temperature for a metal, a semiconductor and a superconductor](assets/ch025-rho-T.svg)

---

## 5. Microscopic Model of Conduction (Drude Model)

Paul Drude (1900) pictured the free electrons of a metal as a classical gas bouncing among fixed ions. Though the quantum picture refines it (the electrons follow Fermi–Dirac statistics and scatter from lattice vibrations and defects, not from every ion), the Drude derivation gives the right form of Ohm's law and a useful order-of-magnitude estimate.

**Assumptions.** (1) Between collisions an electron moves under the force $-e\vec E$ only. (2) A collision randomises its velocity: the electron emerges with zero average drift velocity. (3) The average time between collisions is the **relaxation time** $\tau$.

**Derivation.** Immediately after a collision the drift contribution is zero; during the next time $t$ the electron gains velocity $-e\vec Et/m$. Averaging over the time since the last collision (the mean of that time is $\tau$) gives

$$\vec v_d = -\frac{e\vec E\tau}{m}. \tag{25.10}$$

(A more careful treatment of the exponential distribution of free times gives the same result.) So the mobility is $\mu = e\tau/m$. The current density $\vec J = -ne\vec v_d = \dfrac{ne^2\tau}{m}\vec E$, which is Ohm's law (25.6) with

$$\boxed{\sigma = \frac{ne^2\tau}{m},\qquad \rho = \frac{m}{ne^2\tau}}. \tag{25.11}$$

**Interpretation.** Conductivity rises with more carriers ($n$), and with longer free time ($\tau$). Raising temperature shortens $\tau$ (more scattering) so metals' $\rho$ increases.

**Numbers for copper.** Using $\rho = 1.68\times10^{-8}\ \Omega\cdot$m and $n = 8.5\times10^{28}\ \text{m}^{-3}$:

$$\tau = \frac{m}{ne^2\rho} = \frac{9.11\times10^{-31}}{(8.5\times10^{28})(1.602\times10^{-19})^2(1.68\times10^{-8})} = 2.5\times10^{-14}\ \text{s}.$$

With the Fermi speed $v_F\approx1.6\times10^6$ m/s, the mean free path is $\ell = v_F\tau\approx4\times10^{-8}$ m = 40 nm, about 150 lattice spacings — far longer than the classical Drude estimate would give with thermal speeds. This is one of the triumphs of quantum theory: electrons pass through a *perfect* lattice without scattering; only deviations (vibrations, impurities) scatter them.

**Failures and extensions.** Drude's model predicts the Wiedemann–Franz law approximately but fails on heat capacity. It also fits time-varying fields: Eq. (25.11) becomes complex, $\sigma(\omega) = \sigma_0/(1+i\omega\tau)$ (Level C problem 8), explaining why metals are good conductors up to infrared frequencies, and why they reflect light.

---

## 6. Electrical Energy and Power

A charge $dq$ moving through a potential drop $V$ loses potential energy $dU = V\,dq$. In time $dt$, $dq = I\,dt$, so the power delivered to a circuit element (rate of electrical energy conversion) is

$$P = \frac{dU}{dt} = VI. \tag{25.12}$$

Units: V·A = (J/C)(C/s) = W. For an ohmic resistor, using $V = IR$:

$$P = VI = I^2R = \frac{V^2}{R}. \tag{25.13}$$

This energy appears as thermal energy in the resistor: **Joule heating** (James Joule, 1841). Microscopically, electrons gain kinetic energy from the field between collisions and transfer it to the lattice at collisions. In a uniform wire the power per unit volume is $p = \vec J\cdot\vec E = \rho J^2 = \sigma E^2$.

**Which formula?** Use $P = I^2R$ when the same current flows through different resistors (series), $P = V^2/R$ when the same voltage appears across them (parallel); a device rated "100 W, 230 V" has $R = V^2/P = 529\ \Omega$ *when hot*.

**Energy and cost.** Utilities bill in **kilowatt-hours**: $1\ \text{kWh} = 3.6\times10^6$ J. Energy is $E = Pt$.

**Not all power is Joule heating.** For a motor, a charging battery or an LED, $VI$ is the *total* electrical power; only part appears as heat. Equation $P = I^2R$ applies only to the resistive part.

**Heating of wires.** Wires have fixed ratings because $P/L = I^2\rho/A$ must be dissipated through their surface. Fuses are short thin wires made of a low-melting alloy: when $I$ exceeds the rating, $I^2R$ heating melts the fuse and breaks the circuit.

---

## 7. EMF and Internal Resistance

### 7.1 Electromotive force

A battery or generator must do work on charges to push them from low to high potential *inside* the source. The **electromotive force (EMF)** $\mathcal{E}$ is the work done per unit charge by the non-electrostatic (chemical, mechanical, ...) agency:

$$\mathcal{E} = \frac{dW_{nc}}{dq}\qquad(\text{volts}). \tag{25.14}$$

It is not a force; the name is historical. The EMF equals the terminal voltage in the ideal case of **open circuit** (no current).

### 7.2 Internal resistance

Real sources have internal resistance $r$ (electrolyte resistance, electrodes). A real battery is modelled as an ideal EMF $\mathcal{E}$ in series with a resistor $r$. When current $I$ flows out of the positive terminal, there is a drop $Ir$ inside, so the **terminal voltage** is

$$V_{ab} = \mathcal{E} - Ir. \tag{25.15}$$

Connect it to an external resistor $R$. Then $V_{ab} = IR$ and

$$I = \frac{\mathcal{E}}{R+r}. \tag{25.16}$$

![A real battery modelled as an EMF with internal resistance driving a load](assets/ch025-internal-r.svg)

**Short circuit:** $R\to0$ gives $I_{sc} = \mathcal{E}/r$; a car battery (about 12 V, $r\sim5$ mΩ) can deliver hundreds of amperes — dangerous.

**Charging.** If current is forced *into* the positive terminal (battery being charged), $V_{ab} = \mathcal{E} + Ir$, so charging voltage exceeds EMF.

**Power balance.** Multiply (25.15) by $I$:

$$\underbrace{\mathcal{E}I}_{\text{chemical power}} = \underbrace{I^2r}_{\text{lost inside}} + \underbrace{I^2R}_{\text{delivered to load}}.$$

The **efficiency** of the source is $\eta = P_{out}/P_{total} = \dfrac{R}{R+r}$.

**Maximum power transfer.** The power in the load is $P = \dfrac{\mathcal{E}^2R}{(R+r)^2}$. Setting $dP/dR = 0$: $(R+r)^2 - 2R(R+r) = 0 \Rightarrow R = r$, so $P_{max} = \mathcal{E}^2/4r$ at $\eta = 50\%$. (We revisit this in [Chapter 26](026-dc-circuits.md).)

**Measuring $\mathcal{E}$ and $r$.** Plot terminal voltage $V$ against $I$ for several loads: $V = \mathcal{E} - rI$ is a straight line with intercept $\mathcal{E}$ and gradient $-r$.

---

## 8. Resistor Colour Code

Carbon-film and metal-film resistors carry coloured bands. For a four-band resistor: first two bands are significant digits, third is the multiplier (power of 10), fourth is the tolerance.

| Colour | Digit | Multiplier | Tolerance |
|---|---|---|---|
| Black | 0 | $10^0$ | — |
| Brown | 1 | $10^1$ | ±1% |
| Red | 2 | $10^2$ | ±2% |
| Orange | 3 | $10^3$ | — |
| Yellow | 4 | $10^4$ | — |
| Green | 5 | $10^5$ | ±0.5% |
| Blue | 6 | $10^6$ | ±0.25% |
| Violet | 7 | $10^7$ | ±0.1% |
| Grey | 8 | $10^8$ | ±0.05% |
| White | 9 | $10^9$ | — |
| Gold | — | $10^{-1}$ | ±5% |
| Silver | — | $10^{-2}$ | ±10% |
| (none) | — | — | ±20% |

Five-band resistors use three significant digits, then multiplier and tolerance. Example: yellow–violet–red–gold = $47\times10^2 = 4.7\ \text{k}\Omega\pm5\%$. A mnemonic: **B**ig **B**oys **R**ace **O**ver **Y**ellow **G**ates **B**ut **V**ery **G**enerally **W**in.

---

## 9. Non-Ohmic Devices

A device is **non-ohmic** if its $V$–$I$ graph is not a straight line through the origin. Then one must distinguish the *static* resistance $V/I$ from the *dynamic* (differential) resistance $dV/dI$.

![V–I characteristics of ohmic and non-ohmic devices](assets/ch025-vi-curves.svg)

- **Filament lamp.** As $I$ rises the filament heats to about 2500–3000 K; the resistance of tungsten rises by a factor of about 10–13 between cold and hot, so the graph bends toward the $V$-axis. At switch-on the cold resistance is low, causing a large *inrush current* — which is why bulbs usually blow at the moment of switching on.
- **Semiconductor diode.** Conducts easily in the forward direction after about 0.6 V (silicon) and negligibly in reverse. The ideal (Shockley) form is $I = I_s(e^{eV/k_BT} - 1)$.
- **NTC thermistor.** $R$ falls steeply with temperature; used as temperature sensors and in-rush limiters.
- **LDR (light-dependent resistor).** $R$ falls when light creates extra carriers.
- **Electrolytes** with electrodes obey Ohm's law only approximately, and gas discharges (neon tubes) show negative differential resistance.
- **Superconductors** have $R=0$ below $T_c$ (but non-linear above critical current).

---

## Worked Examples

### Example 1 — Charge and electron count

**Given:**
- $I = 2.5$ A
- $t = 4.0$ min $= 240$ s

**Find:** the charge and the number of electrons.

**Solution:**

**Step 1 — Charge from current.**

$$Q = It = (2.5\ \text{A})(240\ \text{s}) = 600\ \text{C}$$

**Step 2 — Divide by the electron charge.**

$$N = \frac{Q}{e} = \frac{600}{1.602\times10^{-19}} = 3.75\times10^{21}\ \text{electrons}$$

**Check:** 1 A is $6.24\times10^{18}$ e/s, and $2.5\times240\times6.24\times10^{18} = 3.74\times10^{21}$ ✓

**Answer:** $Q = 600$ C, $N = 3.75\times10^{21}$ electrons.

---

### Example 2 — Drift speed in copper

**Given:**
- $I = 10$ A
- $A = 2.0\ \text{mm}^2 = 2.0\times10^{-6}\ \text{m}^2$
- $n = 8.5\times10^{28}\ \text{m}^{-3}$

**Find:** $v_d$ and the time to drift 1.0 m.

**Solution:**

**Step 1 — Drift speed from $I = nAev_d$.**

$$v_d = \frac{I}{nAe} = \frac{10}{(8.5\times10^{28})(2.0\times10^{-6})(1.602\times10^{-19})}$$

$$v_d = \frac{10}{2.72\times10^{4}} = 3.7\times10^{-4}\ \text{m/s}$$

**Step 2 — Time to drift 1.0 m.**

$$t = \frac{1.0}{3.7\times10^{-4}} = 2.7\times10^3\ \text{s} \approx 45\ \text{min}$$

**Check:** this is tiny compared with the thermal speed $\sim10^5$ m/s, as expected ✓

**Answer:** $v_d = 3.7\times10^{-4}$ m/s; about 45 min per metre.

---

### Example 3 — Resistance of a wire

**Given:**
- Copper, $\rho = 1.68\times10^{-8}\ \Omega\cdot$m
- $L = 50$ m
- Diameter $= 0.50$ mm
- Current $= 2.0$ A

**Find:** $R$ and the voltage needed for 2.0 A.

**Solution:**

**Step 1 — Cross-sectional area.**

$$A = \pi(0.25\times10^{-3})^2 = 1.963\times10^{-7}\ \text{m}^2$$

**Step 2 — Resistance.**

$$R = \frac{\rho L}{A} = \frac{(1.68\times10^{-8})(50)}{1.963\times10^{-7}} = 4.28\ \Omega$$

**Step 3 — Voltage.**

$$V = IR = (2.0)(4.28) = 8.6\ \text{V}$$

**Check:** a thin, long wire, so a few ohms is reasonable ✓

**Answer:** $R = 4.28\ \Omega$, $V = 8.6$ V.

---

### Example 4 — Stretching

**Given:**
- $R = 8.0\ \Omega$
- Wire drawn uniformly to 1.5 times its length (volume constant)

**Find:** the new resistance $R'$.

**Solution:**

**Step 1 — At constant volume, $R\propto L^2$.**

$$R' = (1.5)^2(8.0) = 18\ \Omega$$

**Check:** length ×1.5 and area ÷1.5 each raise $R$ by 1.5, so the total factor is 2.25 ✓

**Answer:** $R' = 18\ \Omega$.

---

### Example 5 — Filament temperature

**Given:**
- Tungsten, $\alpha = 4.5\times10^{-3}\ \text{K}^{-1}$
- $R_0 = 40\ \Omega$ at 20 °C
- Rating "100 W, 230 V" gives the hot resistance

**Find:** the operating temperature (assuming linear $\alpha$).

**Solution:**

**Step 1 — Hot resistance from the rating.**

$$R_{hot} = \frac{V^2}{P} = \frac{230^2}{100} = 529\ \Omega$$

**Step 2 — Temperature rise from $R = R_0(1+\alpha\Delta T)$.**

$$\frac{R_{hot}}{R_0} = 1+\alpha\Delta T$$

$$\Delta T = \frac{13.2-1}{4.5\times10^{-3}} = 2.7\times10^3\ \text{K}$$

So $T\approx2.7\times10^3\ ^\circ$C.

**Check:**
- Real tungsten filaments run at ≈2800 K. $\alpha$ actually decreases at high $T$, so the linear estimate is rough but right in order of magnitude ✓
- Cold current $230/40 = 5.75$ A, about 13 times the running current of $0.43$ A.

**Answer:** $T\approx2.7\times10^3\ ^\circ$C.

---

### Example 6 — Collision time (Drude)

**Find:** the collision time $\tau$ for copper, the mobility, and the drift speed at $E = 0.1$ V/m.

**Solution:**

**Step 1 — Collision time from (25.11).**

$$\tau = \frac{m}{ne^2\rho} = \frac{9.11\times10^{-31}}{(8.5\times10^{28})(2.566\times10^{-38})(1.68\times10^{-8})} = 2.5\times10^{-14}\ \text{s}$$

**Step 2 — Mobility.**

$$\mu = \frac{e\tau}{m} = \frac{(1.602\times10^{-19})(2.49\times10^{-14})}{9.11\times10^{-31}} = 4.4\times10^{-3}\ \text{m}^2/(\text{V·s})$$

**Step 3 — Drift speed at $E = 0.1$ V/m.**

$$v_d = \mu E = 4.4\times10^{-4}\ \text{m/s}$$

**Check:** consistent with the magnitude in Example 2 ✓

**Answer:** $\tau = 2.5\times10^{-14}$ s, $\mu = 4.4\times10^{-3}\ \text{m}^2/(\text{V·s})$, $v_d = 4.4\times10^{-4}$ m/s.

---

### Example 7 — Heater and cost

**Given:**
- 2000 W heater rated for 230 V
- Cost \$0.15 per kWh, 5 h of use

**Find:**
- Current and resistance
- Power at 200 V
- Cost of 5 h

**Solution:**

**Step 1 — Current at rated voltage.**

$$I = \frac{P}{V} = \frac{2000}{230} = 8.70\ \text{A}$$

**Step 2 — Resistance.**

$$R = \frac{V^2}{P} = 26.5\ \Omega$$

**Step 3 — Power at 200 V (resistance unchanged).**

$$P = \frac{200^2}{26.45} = 1.51\times10^3\ \text{W}$$

**Step 4 — Energy and cost at rated power.**

$$E = 2.0\ \text{kW}\times5\ \text{h} = 10\ \text{kWh}$$

$$\text{cost} = 10\times0.15 = \$1.50$$

**Answer:** $I = 8.70$ A, $R = 26.5\ \Omega$, $P_{200\,\text{V}} = 1.51$ kW, cost \$1.50.

---

### Example 8 — Kettle efficiency

**Given:**
- $m = 1.0$ kg water, 20 °C to 100 °C
- Kettle 1500 W, 80% efficient
- $c = 4186$ J/(kg·K)

**Find:** the heating time.

**Solution:**

**Step 1 — Heat required.**

$$Q = mc\Delta T = (1.0)(4186)(80) = 3.35\times10^5\ \text{J}$$

**Step 2 — Useful power.**

$$P = 0.80\times1500 = 1200\ \text{W}$$

**Step 3 — Time.**

$$t = \frac{Q}{P} = \frac{3.35\times10^5}{1200} = 279\ \text{s}$$

**Answer:** $t = 279$ s ≈ 4.7 min.

---

### Example 9 — Battery with internal resistance

**Given:**
- $\mathcal{E} = 12$ V
- $r = 0.50\ \Omega$
- $R = 5.5\ \Omega$

**Find:** $I$, terminal voltage, load power, efficiency, short-circuit current.

**Solution:**

**Step 1 — Current.**

$$I = \frac{12}{5.5+0.5} = 2.0\ \text{A}$$

**Step 2 — Terminal voltage.**

$$V = \mathcal{E}-Ir = 12 - 1.0 = 11.0\ \text{V}$$

**Step 3 — Powers and efficiency.**

$$P_R = I^2R = 22\ \text{W}$$

$$P_{total} = \mathcal{E}I = 24\ \text{W}$$

$$\eta = \frac{22}{24} = 91.7\%$$

**Step 4 — Short-circuit current.**

$$I_{sc} = \frac{12}{0.5} = 24\ \text{A}$$

**Check:**
- $IR = 11.0$ V matches the terminal voltage ✓
- $\eta = R/(R+r)$ gives the same 91.7% ✓

**Answer:** $I = 2.0$ A, $V = 11.0$ V, $P_R = 22$ W, $\eta = 91.7\%$, $I_{sc} = 24$ A.

---

### Example 10 — Colour code

**Given:** bands brown–black–orange–gold.

**Find:** the resistance value and range.

**Solution:**

**Step 1 — Read the bands.**
- Digits: 1, 0
- Multiplier: $10^3$
- Tolerance: ±5%

**Step 2 — Value.**

$$R = 10\times10^3 = 10\ \text{k}\Omega$$

**Step 3 — Range.** ±5% gives between 9.5 kΩ and 10.5 kΩ.

**Answer:** $10\ \text{k}\Omega \pm 5\%$.

---

### Example 11 — Calculus: resistance of a tapered conductor

**Given:**
- Solid truncated cone of length $L$, radius $a$ at one end and $b$ at the other
- Resistivity $\rho$; current along the axis
- Numbers: $L = 1.0$ m, $a = 1.0$ mm, $b = 3.0$ mm, $\rho = 1.7\times10^{-8}\ \Omega\cdot$m

**Find:** $R$ in general, then numerically.

**Solution:**

**Step 1 — Radius and slice resistance.**

$$r(x) = a + \frac{(b-a)x}{L}$$

$$dR = \frac{\rho\,dx}{\pi r^2}$$

**Step 2 — Integrate along the length.**

$$R = \frac{\rho}{\pi}\int_0^L\frac{dx}{[a+(b-a)x/L]^2}$$

The substitution $r = a+(b-a)x/L$ gives $dx = L\,dr/(b-a)$ and $\int dr/r^2 = 1/a-1/b$ between the limits $a$ and $b$.

$$R = \frac{\rho L}{\pi(b-a)}\left(\frac1a - \frac1b\right) = \frac{\rho L}{\pi ab}$$

**Step 3 — Numbers.**

$$R = \frac{(1.7\times10^{-8})(1.0)}{\pi(1.0\times10^{-3})(3.0\times10^{-3})} = 1.8\times10^{-3}\ \Omega$$

**Check:**
- For $a=b$ it gives $\rho L/\pi a^2$ ✓
- The result is the geometric mean of the end areas: $R = \rho L/\sqrt{A_aA_b}$.

**Answer:** $R = \rho L/(\pi ab) = 1.8\times10^{-3}\ \Omega$.

---

### Example 12 — Calculus: non-uniform current density

**Given:**
- Wire radius $a = 1.0$ mm
- $J = J_0\,r/a$ with $J_0 = 3.0\times10^6\ \text{A/m}^2$ (as can occur at high frequency)

**Find:** the total current.

**Solution:**

**Step 1 — Use rings of area $dA = 2\pi r\,dr$.**

$$I = \int_0^a J_0\frac{r}{a}\,2\pi r\,dr$$

**Step 2 — Integrate.**

$$I = \frac{2\pi J_0}{a}\cdot\frac{a^3}{3} = \frac{2}{3}\pi a^2J_0$$

**Step 3 — Numbers.**

$$I = \frac23\pi(1.0\times10^{-6})(3.0\times10^6) = 6.3\ \text{A}$$

**Check:** this is $2/3$ of the uniform-$J_0$ value ($\pi a^2 J_0 = 9.4$ A), less than the maximum, as expected ✓

**Answer:** $I = 6.3$ A.

---

## Common Mistakes
- Thinking electrons travel at the speed of light along a wire. The *field* travels fast; the electrons drift at about $10^{-4}$ m/s.
- Believing $V=IR$ is a universal law. It describes ohmic conductors only; $R=V/I$ is just a definition otherwise.
- Using $P=V^2/R$ for a hot lamp with its cold resistance (or vice versa).
- Saying resistance "is a property of the material." Resistivity is; resistance depends on $L$ and $A$ too.
- Forgetting that stretching a wire changes both $L$ and $A$; $R\propto L^2$ at constant volume.
- Confusing EMF with terminal voltage: $V = \mathcal{E}-Ir$ only equals $\mathcal{E}$ when $I=0$. (When charging, $V=\mathcal{E}+Ir$.)
- Using area in mm² or cm² without converting to m² (1 mm² $=10^{-6}\ \text{m}^2$).
- Applying $I^2R$ to a motor or battery being charged as if all the electrical power turns into heat.
- Reading the colour code from the wrong end (the tolerance band — gold or silver — is on the right).
- Treating current as a vector that obeys vector addition; only its sign along the wire matters. (Current *density* is the vector.)

---

## Practice Sets

### Level A (Basic)
1. A steady current of 3.0 A flows for 2.0 min. How much charge passes any cross-section?
2. How many electrons pass a point each second in a 1.0 mA current?
3. A 48 Ω resistor is connected across a 12 V battery. Find the current.
4. Find the resistance of a copper wire ($\rho = 1.7\times10^{-8}\ \Omega\cdot$m) 2.0 m long and 1.0 mm² in cross-section.
5. A wire's length and radius are both doubled. By what factor does its resistance change?
6. A 60 W bulb runs at 120 V. Find its current and (hot) resistance.
7. How much does it cost to run a 1.5 kW heater for 4.0 h at \$0.12 per kWh?
8. Find the value and tolerance of a resistor with bands red, violet, yellow, silver.
9. A 9.0 V battery with internal resistance 1.0 Ω drives an 8.0 Ω load. Find the current and the terminal voltage.
10. A copper coil has 10.0 Ω at 20 °C ($\alpha = 3.9\times10^{-3}\ \text{K}^{-1}$). Find its resistance at 70 °C.
11. A current of 5.0 A flows in a wire of cross-section 2.5 mm². Find the current density.
12. With $n = 8.5\times10^{28}\ \text{m}^{-3}$ and $J = 2.0\times10^{6}\ \text{A/m}^2$, find the drift speed.

### Level B (Standard)
1. A 3.0 A current flows in a copper wire of cross-section 1.5 mm². How long does an electron take to drift 1.0 m? ($n = 8.5\times10^{28}\ \text{m}^{-3}$.)
2. A wire is stretched to three times its original length at constant volume. What happens to its resistance?
3. Wire A has length $L$ and diameter $d$; wire B, of the same material, has length $2L$ and diameter $2d$. Find $R_B/R_A$.
4. A platinum thermometer has $R = 100\ \Omega$ at 0 °C and $\alpha = 3.85\times10^{-3}\ \text{K}^{-1}$. Find $R$ at 250 °C, and the temperature at which $R = 138.5\ \Omega$.
5. A 2.2 kW kettle that is 90% efficient heats 1.5 kg of water from 15 °C to 100 °C. Find the time. ($c = 4186$ J/(kg·K).)
6. A battery has open-circuit voltage 12.0 V and terminal voltage 11.4 V when 3.0 A is drawn. Find its internal resistance and the load resistance.
7. A 60 A·h battery of EMF 12 V delivers 2.0 A. How long can it run, and how much energy does it store?
8. A 100 W and a 60 W bulb, both rated for 230 V, are connected in series across 230 V. Find the power in each (assume fixed resistances).
9. The conductivity of copper is $5.95\times10^{7}$ S/m and $n=8.5\times10^{28}\ \text{m}^{-3}$. Find the electron mobility.
10. A 5.0 A current flows through a copper wire of diameter 1.0 mm. Find the electric field inside it. ($\rho=1.68\times10^{-8}\ \Omega\cdot$m.)
11. A 12 V, 36 W lamp has a tungsten filament of cold resistance 0.30 Ω at 20 °C. Estimate the operating temperature ($\alpha = 4.5\times10^{-3}\ \text{K}^{-1}$) and the switch-on current.
12. In a wire of radius $a=1.0$ mm, $J = J_0r/a$ with $J_0=3.0\times10^6\ \text{A/m}^2$. Find the total current. (Part of the effect seen at high frequency.)

### Level C (Challenge)
1. A cylindrical shell of resistive material (resistivity $\rho$, length $L$, inner radius $a$, outer radius $b$) carries current radially from the inner to the outer surface. Find its resistance.
2. The space between the plates of a parallel-plate capacitor is filled with a slightly conducting dielectric (relative permittivity $\kappa$, resistivity $\rho$). Show that the leakage resistance $R$ and capacitance $C$ satisfy $RC=\kappa\varepsilon_0\rho$ regardless of geometry. Evaluate for $\kappa=5$, $\rho=10^{11}\ \Omega\cdot$m.
3. A heating coil has $R=R_0(1+\alpha\Delta T)$ and is held at constant voltage $V$. It loses heat at $k\Delta T$. Find the steady $\Delta T$, then evaluate for $V=12$ V, $R_0=2.0\ \Omega$, $\alpha=4.0\times10^{-3}\ \text{K}^{-1}$, $k=0.50$ W/K.
4. (Tolman–Stewart) A metal rod of length $L$ moving at speed $v_0$ is brought to rest uniformly (deceleration $a$) and its ends are connected through a circuit of total resistance $R$. Because electrons have inertia, a current flows. Find the total charge that passes round the circuit.
5. A hemispherical electrode of radius $a$ is buried flush with the surface of soil of resistivity $\rho$, and current flows radially into the ground. Find the ground resistance, and evaluate it for $\rho=100\ \Omega\cdot$m, $a=0.50$ m.
6. The region between two concentric conducting spheres (radii $a<b$) is filled with a medium of resistivity $\rho$. Find the resistance between the spheres, and its limit as $b\to\infty$.
7. A long bare wire of radius $r$ and resistivity $\rho$ carries current $I$ and loses heat from its surface at rate $h$ per unit area per kelvin. Find the steady temperature rise, and evaluate for $I=20$ A, $r=1.0$ mm, $\rho=1.7\times10^{-8}\ \Omega\cdot$m, $h=10\ \text{W}/(\text{m}^2\text{K})$.
8. In the Drude model an electron obeys $m\,\dot v = -eE - mv/\tau$. For $E=E_0e^{i\omega t}$ find the complex conductivity $\sigma(\omega)$ and the frequency at which $\lvert\sigma\rvert = \sigma_0/\sqrt2$.

---

## Chapter Summary
- Current $I=dQ/dt$; $I=nqAv_d$; current density $\vec J=nq\vec v_d$ and $I=\int\vec J\cdot d\vec A$.
- Drift speeds are of order $10^{-4}$ m/s; the signal travels at nearly $c$.
- Ohm's law: $V=IR$ (macroscopic), $\vec J=\sigma\vec E$ (microscopic); $R=\rho L/A$, with integration for non-uniform shapes.
- Metals: $\rho$ rises with $T$ approximately linearly; semiconductors: $\rho$ falls; superconductors: $\rho=0$ below $T_c$.
- Drude: $\sigma=ne^2\tau/m$, $\mu=e\tau/m$.
- Power $P=VI=I^2R=V^2/R$; Joule heating; energy bought in kWh $=3.6$ MJ.
- Real source: $V=\mathcal{E}-Ir$; $I=\mathcal{E}/(R+r)$; maximum load power at $R=r$ with 50% efficiency.
- Colour code: digit, digit, multiplier, tolerance.
- Non-ohmic devices: lamp, diode, thermistor, LDR.

## Formula Sheet
| Quantity | Equation | Symbols |
|---|---|---|
| Current | $I=dQ/dt$ | $Q$ charge, $t$ time |
| Drift | $I=nqAv_d$ | $n$ carrier density, $A$ area |
| Current density | $\vec J=nq\vec v_d$; $I=\int\vec J\cdot d\vec A$ | A/m² |
| Mobility | $\mu=v_d/E$ | m²/(V·s) |
| Ohm (macro) | $V=IR$ | $R$ in Ω |
| Ohm (micro) | $\vec J=\sigma\vec E$, $\rho=1/\sigma$ | $\sigma$ in S/m |
| Resistance | $R=\rho L/A$; $R=\int\rho\,dx/A$ | |
| Temperature | $\rho=\rho_0[1+\alpha(T-T_0)]$ | $\alpha$ in K⁻¹ |
| Drude | $\sigma=ne^2\tau/m$; $\mu=e\tau/m$ | $\tau$ relaxation time |
| Power | $P=VI=I^2R=V^2/R$; $p=\rho J^2$ | |
| Energy | $E=Pt$; 1 kWh $=3.6\times10^6$ J | |
| Real source | $V=\mathcal{E}-Ir$; $I=\mathcal{E}/(R+r)$ | $r$ internal resistance |
| Efficiency | $\eta=R/(R+r)$; $P_{max}=\mathcal{E}^2/4r$ | |

## Answer Key

### Level A
- **A1.** 360 C
- **A2.** $6.2\times10^{15}$ electrons/s
- **A3.** 0.25 A
- **A4.** 0.034 Ω
- **A5.** Halves ($R\to R/2$)
- **A6.** 0.50 A; 240 Ω
- **A7.** 6.0 kWh, \$0.72
- **A8.** $27\times10^4=270\ \text{k}\Omega$, ±10%
- **A9.** 1.0 A; 8.0 V
- **A10.** 11.95 Ω (≈12.0 Ω)
- **A11.** $2.0\times10^{6}\ \text{A/m}^2$
- **A12.** $1.5\times10^{-4}$ m/s

### Level B
- **B1.** $t\approx6.8\times10^3$ s ≈ 1.9 h
  - $v_d=1.47\times10^{-4}$ m/s
- **B2.** Increases by a factor 9
- **B3.** $R_B/R_A=2/4=1/2$
- **B4.** 196 Ω; 100 °C
- **B5.** $t=270$ s (4.5 min)
  - $Q=5.34\times10^5$ J
  - $P_{eff}=1980$ W
- **B6.** $r=0.20\ \Omega$; $R=3.8\ \Omega$
- **B7.** 30 h; $2.6\times10^6$ J (2.6 MJ, 0.72 kWh)
- **B8.** $P_{100}=14.1$ W, $P_{60}=23.4$ W (the dimmer bulb is brighter)
  - $R_1=529\ \Omega$, $R_2=882\ \Omega$
  - $I=0.163$ A
- **B9.** $4.4\times10^{-3}\ \text{m}^2/(\text{V·s})$
- **B10.** $E=\rho J=0.107$ V/m
  - $J=6.37\times10^6\ \text{A/m}^2$
- **B11.** About $2.7\times10^3\ ^\circ$C; switch-on current 40 A (hot: 3.0 A)
  - $R_{hot}=V^2/P=4.0\ \Omega$
  - $\Delta T=(13.3-1)/(4.5\times10^{-3})=2.7\times10^3$ K
  - Switch-on current $12/0.30=40$ A
- **B12.** $I=\tfrac23\pi a^2J_0=6.3$ A

### Level C
- **C1.** $R=\dfrac{\rho}{2\pi L}\ln\dfrac ba$
  - $dR=\rho\,dr/(2\pi rL)$
  - Integrate from $a$ to $b$
- **C2.** $RC=\kappa\varepsilon_0\rho = 4.4$ s
  - $R=\rho d/A$ and $C=\kappa\varepsilon_0A/d$, so the geometry cancels
  - Holds for any electrode shape: $\vec J=\vec E/\rho$ and $\vec D=\kappa\varepsilon_0\vec E$ have the same field lines
  - Numerically $5(8.85\times10^{-12})(10^{11})=4.4$ s
- **C3.** $\Delta T=\dfrac{-1+\sqrt{1+4\alpha V^2/(kR_0)}}{2\alpha}=102$ K
  - Steady state: $V^2/[R_0(1+\alpha\Delta T)]=k\Delta T$
  - Rearrange: $\alpha k R_0\Delta T^2+kR_0\Delta T-V^2=0$
  - Solve the quadratic and substitute the numbers
- **C4.** $Q=\dfrac{mLv_0}{eR}$
  - The lattice force on the electrons is $ma$ (backwards)
  - Equivalent field $E=ma/e$, so EMF $=mLa/e$
  - $I=mLa/(eR)$
  - Integrate using $\int a\,dt=v_0$
- **C5.** $R=\dfrac{\rho}{2\pi a}=31.8\ \Omega$
  - Hemispherical shells: $dR=\rho\,dr/(2\pi r^2)$
- **C6.** $R=\dfrac{\rho}{4\pi}\left(\dfrac1a-\dfrac1b\right)$
  - As $b\to\infty$, $R\to\rho/4\pi a$ (finite)
- **C7.** $\Delta T=\dfrac{I^2\rho}{2\pi^2r^3h}\approx34$ K
  - Per unit length, heat generated is $I^2\rho/\pi r^2$
  - Loss is $2\pi rh\Delta T$; equate the two
- **C8.** $\sigma(\omega)=\dfrac{\sigma_0}{1+i\omega\tau}$ with $\sigma_0=ne^2\tau/m$
  - Try $v=v_0e^{i\omega t}$, so $(i\omega+1/\tau)v=-eE/m$
  - $\lvert\sigma\rvert=\sigma_0/\sqrt2$ at $\omega=1/\tau$ (≈$4\times10^{13}$ rad/s for copper)
