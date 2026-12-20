# Chapter 24 — Capacitors and Dielectrics
*Grade 12*

## Learning Goals
By the end of this chapter you will be able to:
- Define capacitance and calculate it for parallel-plate, spherical and cylindrical capacitors from Gauss's law and the potential difference.
- Combine capacitors in series and in parallel, and analyse mixed networks for charge, voltage and energy on each element.
- Derive and use the energy stored in a capacitor, $U=\tfrac12CV^2$, and the energy density of an electric field, $u=\tfrac12\varepsilon_0E^2$.
- Explain polarization, the dielectric constant $\kappa$, bound charge and the reduction of the field in a dielectric; predict how $C$, $Q$, $V$, $E$ and $U$ change when a dielectric is inserted with the battery connected or disconnected.
- Compute the capacitance of partially filled capacitors (layers in series, regions in parallel).
- Derive the charging and discharging of an RC circuit, interpret the time constant, and solve for charge, current, voltage and energy as functions of time.
- Analyse redistribution of charge when charged capacitors are connected, including energy loss.
- Calculate forces on the plates and on a dielectric slab from energy methods.

## Key Terms
**capacitor**, **capacitance**, **farad**, **dielectric**, **dielectric constant** ($\kappa$), **permittivity**, **polarization**, **bound charge**, **free charge**, **dielectric strength**, **energy density**, **series**, **parallel**, **time constant** ($\tau=RC$), **charging**, **discharging**, **redistribution**.

---

## 1. Capacitance

### 1.1 The idea
A **capacitor** is a pair of conductors (called plates) carrying equal and opposite charges $+Q$ and $-Q$. Connect it to a battery and charge flows until the potential difference between the plates equals the battery's voltage. The more charge it stores for a given voltage, the larger its **capacitance**:

$$\boxed{C=\frac{Q}{V}}\qquad[\text{farad, F}=\text{C/V}].$$

Here $Q$ is the magnitude of the charge on either plate and $V$ is the magnitude of the potential difference between them. Capacitance depends **only on geometry** (and on the material between the plates), not on $Q$ or $V$: if $Q$ doubles, so does $V$, since $E\propto Q$ by Gauss's law.

The farad is huge. Practical capacitors are in the microfarad ($10^{-6}$ F), nanofarad ($10^{-9}$ F) and picofarad ($10^{-12}$ F) range; "supercapacitors" reach hundreds of farads.

### 1.2 Method for computing $C$
1. Put charge $+Q$ on one conductor and $-Q$ on the other.
2. Use Gauss's law ([Chapter 22](022-gauss-law.md)) to find $\vec E$ between them.
3. Find $V=\int\vec E\cdot d\vec l$ from the positive to the negative plate ([Chapter 23](023-electric-potential.md)).
4. Then $C=Q/V$; $Q$ always cancels.

### 1.3 Isolated sphere
A single sphere of radius $R$ has $V=kQ/R$ relative to infinity, so $C=4\pi\varepsilon_0R$. The Earth ($R=6.37\times10^6$ m) has $C\approx7\times10^{-4}$ F, i.e. $0.7$ mF — less than a typical camera flash capacitor.

---

## 2. Geometries

### 2.1 Parallel plates
Two large parallel plates of area $A$, separation $d$ (with $d$ much smaller than the plate dimensions, so edge effects are negligible).

![Parallel plate capacitor](assets/ch024-parallel-plate.svg)

The surface charge density is $\sigma=Q/A$ and the field between the plates is uniform ($E=\sigma/\varepsilon_0$, from [Chapter 22](022-gauss-law.md), Section 6.2) and zero outside. Therefore

$$V=Ed=\frac{Qd}{\varepsilon_0A},\qquad\boxed{C=\frac{\varepsilon_0A}{d}}.$$

More area gives more room for charge; smaller $d$ means a smaller $V$ for the same charge. The unit of $\varepsilon_0$ may be written F/m: $\varepsilon_0=8.85\times10^{-12}$ F/m.

### 2.2 Spherical capacitor
Concentric spheres with radii $a<b$, charges $+Q$ (inner) and $-Q$ (outer). By Gauss's law, between them $E=kQ/r^2$ (the outer shell contributes nothing inside). Then

$$V=\int_a^b\frac{kQ}{r^2}dr=kQ\left(\frac1a-\frac1b\right)=kQ\frac{b-a}{ab},\qquad\boxed{C=4\pi\varepsilon_0\frac{ab}{b-a}}.$$

As $b\to\infty$: $C\to4\pi\varepsilon_0a$ (the isolated sphere). If the gap $b-a=d$ is small, $C\approx4\pi\varepsilon_0a^2/d=\varepsilon_0A/d$ with $A=4\pi a^2$ — the parallel-plate formula.

### 2.3 Cylindrical capacitor (coaxial cable)
Long coaxial cylinders of radii $a<b$ and length $L\gg b$, with charge $+Q$ on the inner cylinder. Gauss's law with $\lambda=Q/L$ gives $E=\lambda/2\pi\varepsilon_0s$ between them, so

$$V=\int_a^b\frac{\lambda}{2\pi\varepsilon_0s}ds=\frac{Q}{2\pi\varepsilon_0L}\ln\frac ba,\qquad\boxed{C=\frac{2\pi\varepsilon_0L}{\ln(b/a)}}.$$

The capacitance per unit length of a coaxial cable depends only on the ratio $b/a$. It is $2\pi\varepsilon_0/\ln(b/a)$, e.g. about $35$ pF/m for $b/a=5$.

### 2.4 Breakdown
Air breaks down at $E\approx3\times10^6$ V/m. This limits the voltage a capacitor can sustain ($V_{\max}=E_{\max}d$ for parallel plates) and the charge on a sphere: $Q_{\max}=4\pi\varepsilon_0R^2E_{\max}$. Filling the gap with a dielectric of higher strength allows closer spacing (Section 6).

---

## 3. Combinations of Capacitors

### 3.1 Parallel
Capacitors connected between the same two points have the **same voltage** $V$. The total charge is the sum:

$$Q=Q_1+Q_2+\cdots=(C_1+C_2+\cdots)V\ \Rightarrow\ \boxed{C_{\text{eq}}=C_1+C_2+\cdots}$$

Parallel combination = adding plate area.

### 3.2 Series
Capacitors connected end to end carry the **same charge** $Q$ (the isolated inner plates between two capacitors have zero net charge, so charge $+Q$ on one plate induces $-Q$ on its neighbour). The voltages add:

$$V=V_1+V_2+\cdots=Q\left(\frac1{C_1}+\frac1{C_2}+\cdots\right)\ \Rightarrow\ \boxed{\frac1{C_{\text{eq}}}=\frac1{C_1}+\frac1{C_2}+\cdots}$$

Series combination = adding the plate separations, so $C_{\text{eq}}$ is smaller than the smallest. For two: $C_{\text{eq}}=\dfrac{C_1C_2}{C_1+C_2}$. The voltage divides inversely with capacitance: $V_i\propto1/C_i$, so the smallest capacitor takes the largest voltage.

![Series and parallel](assets/ch024-series-parallel.svg)

### 3.3 Mixed networks
Reduce step by step: replace each series or parallel group by its equivalent, find the total $Q$ and $V$, then unfold backwards, applying "same $V$" (parallel) and "same $Q$" (series) to find each capacitor's charge and voltage. Bridge networks that are neither (like a Wheatstone arrangement) need Kirchhoff's rules on charge conservation at each isolated node.

---

## 4. Energy Stored in a Capacitor

### 4.1 Derivation
Charging is the process of moving charge from one plate to the other. When the plates already hold $\pm q$, the voltage is $v=q/C$, and transferring the next element $dq$ requires work $dW=v\,dq$:

$$U=\int_0^Q\frac qC\,dq=\frac{Q^2}{2C}.$$

$$\boxed{U=\frac{Q^2}{2C}=\tfrac12CV^2=\tfrac12QV}$$

The energy is recoverable: it can be delivered as a pulse of current (camera flash, defibrillator, railgun). The factor $\tfrac12$ is because on average the charge moves through half the final voltage.

*A battery of emf $\mathcal E$ supplies work $Q\mathcal E=C\mathcal E^2$ in charging, but only half, $\tfrac12C\mathcal E^2$, is stored; the other half is dissipated as heat in the resistance (Section 8).*

### 4.2 Energy density of the electric field
For a parallel-plate capacitor, $U=\tfrac12CV^2=\tfrac12\dfrac{\varepsilon_0A}{d}(Ed)^2=\tfrac12\varepsilon_0E^2(Ad)$. Since $Ad$ is the volume between the plates,

$$\boxed{u=\frac{U}{\text{volume}}=\tfrac12\varepsilon_0E^2}$$

This is the energy per unit volume stored *in the electric field itself*. It is valid for any electric field, in vacuum, whatever the source. Check with the spherical capacitor (Problem C1) and with the self-energy of a charged sphere ([Chapter 23](023-electric-potential.md)): integrating $u$ over the space outside a sphere of radius $R$ gives $\int_R^\infty\frac12\varepsilon_0\left(\frac{kQ}{r^2}\right)^24\pi r^2dr=\frac{kQ^2}{2R}$ ✓.

Energy density at air breakdown ($3\times10^6$ V/m): $u\approx40$ J/m³, tiny compared with chemical fuels ($\sim10^{10}$ J/m³) — one reason capacitors are used for fast power delivery and not for bulk storage.

### 4.3 Force between the plates
The charge on one plate sits in the field of the other, $E/2=\sigma/2\varepsilon_0$, so the attractive force is

$$F=Q\frac{\sigma}{2\varepsilon_0}=\frac{Q^2}{2\varepsilon_0A}=\tfrac12\varepsilon_0E^2A.$$

Check by energy: with $Q$ fixed, $U=\dfrac{Q^2d}{2\varepsilon_0A}$ and $F=\dfrac{dU}{dd}=\dfrac{Q^2}{2\varepsilon_0A}$ ✓. Generally, **$F=-dU/dx$ at constant $Q$** (isolated capacitor) or $F=+dU/dx$ at constant $V$ (battery connected; see Section 6.5).

---

## 5. Dielectrics

### 5.1 What is a dielectric?
A **dielectric** is an insulating material (glass, paper, plastic, ceramic, water, air). Slipping one between the plates *increases* the capacitance by a factor $\kappa$, the **dielectric constant** ($\kappa\ge1$; vacuum $=1$, air $\approx1.0006$, paper $\approx3.7$, glass $\approx5$–$10$, water $\approx80$, some ceramics $>10^3$):

$$C=\kappa C_0.$$

### 5.2 Why? Polarization
A dielectric has no free charges but its molecules respond to an external field:

- **Polar molecules** (water) have permanent dipole moments that tend to align with $\vec E$, against thermal agitation.
- **Non-polar molecules** acquire induced dipole moments as $\vec E$ pulls the electron cloud and nucleus apart.

![Dielectric polarization](assets/ch024-dielectric.svg)

Either way the material becomes **polarized**: inside, the dipoles' + and − ends cancel, but each surface acquires a thin layer of **bound charge** — negative on the side facing the positive plate and positive on the side facing the negative plate. These bound charges cannot flow, but produce a field $E_i$ *opposite* to the free-charge field $E_0=\sigma/\varepsilon_0$.

The net field inside is reduced:

$$E=E_0-E_i=\frac{E_0}{\kappa}.$$

### 5.3 Bound charge
With free surface density $\sigma$ and bound surface density $\sigma_b$, $E=(\sigma-\sigma_b)/\varepsilon_0$. Setting this equal to $E_0/\kappa=\sigma/\kappa\varepsilon_0$:

$$\boxed{\sigma_b=\sigma\left(1-\frac1\kappa\right)}$$

For $\kappa=1$ there is no bound charge; for a conductor $\kappa\to\infty$, $\sigma_b\to\sigma$ and $E\to0$ (a conductor slab completely cancels the field, so it acts as a perfect "dielectric").

### 5.4 Effects on a parallel-plate capacitor
With free charge $Q$ unchanged: $E=E_0/\kappa=\dfrac{Q}{\kappa\varepsilon_0A}$, so $V=Ed=\dfrac{V_0}{\kappa}$ and $C=\dfrac QV=\kappa C_0=\dfrac{\kappa\varepsilon_0A}{d}$.

It is convenient to define the **permittivity** $\varepsilon=\kappa\varepsilon_0$. All the formulas of electrostatics in the dielectric are those for vacuum with $\varepsilon_0\to\varepsilon$ (for free charges), e.g. the point-charge field in a uniform dielectric is $E=\dfrac{Q}{4\pi\varepsilon r^2}$ and the energy density is $u=\tfrac12\varepsilon E^2$.

**Other benefits:** a dielectric (i) allows a smaller $d$ without touching plates, supporting them mechanically; (ii) raises the maximum voltage since its **dielectric strength** (e.g., $\approx16\times10^6$ V/m for paper, $\approx10^7$ V/m for glass) is higher than air's.

---

## 6. Inserting a Dielectric: Two Cases

Let a capacitor $C_0$ be charged to $V_0$ and then a slab of constant $\kappa$ fill the gap.

### 6.1 Battery disconnected ($Q$ fixed)
| Quantity | Change |
|---|---|
| $Q$ | unchanged |
| $C$ | $\kappa C_0$ |
| $V$ | $V_0/\kappa$ |
| $E$ | $E_0/\kappa$ |
| $U=Q^2/2C$ | $U_0/\kappa$ (decreases) |

The energy decreases: the field pulls the slab *into* the capacitor, doing positive work $U_0-U$ on it. To pull it out you must supply this energy.

### 6.2 Battery connected ($V$ fixed)
| Quantity | Change |
|---|---|
| $V$ | unchanged |
| $C$ | $\kappa C_0$ |
| $Q=CV$ | $\kappa Q_0$ (increases; the battery supplies $\Delta Q=(\kappa-1)Q_0$) |
| $E=V/d$ | unchanged |
| $U=\tfrac12CV^2$ | $\kappa U_0$ (increases) |

The battery does work $\Delta Q\,V=(\kappa-1)C_0V^2$, half of which ($\tfrac12(\kappa-1)C_0V^2$) goes to the capacitor's energy; the other half is the mechanical work done by the field on the slab as it is pulled in.

### 6.3 Gauss's law with dielectrics (summary)
A Gaussian surface drawn around a plate encloses free charge $Q$ plus the bound charge on the dielectric face. The net $\oint\vec E\cdot d\vec A=(Q-Q_b)/\varepsilon_0$. For linear dielectrics this can be summarized as $\oint\kappa\vec E\cdot d\vec A=Q_{\text{free,enc}}/\varepsilon_0$. This is why $E=\sigma/\kappa\varepsilon_0$.

---

## 7. Partially Filled Capacitors

**Slab of thickness $t$ (full area, partial gap).** Regions of vacuum thickness $d-t$ and dielectric thickness $t$ are in **series** (the same $D=\sigma$ field flux passes through both; equivalently the same charge): $V=E_0(d-t)+\dfrac{E_0}{\kappa}t=\dfrac{\sigma}{\varepsilon_0}\left(d-t+\dfrac t\kappa\right)$, so

$$\boxed{C=\frac{\varepsilon_0A}{d-t+t/\kappa}}$$

It does not depend on where the slab sits in the gap. For a conducting slab ($\kappa\to\infty$) $C=\varepsilon_0A/(d-t)$: the slab just removes $t$ from the gap.

**Slab covering part of the area ($A_2$ of $A$).** The two regions have the same potential difference, so they are in **parallel**:

$$\boxed{C=\frac{\varepsilon_0(A_1+\kappa A_2)}{d}}$$

![Partly filled capacitors](assets/ch024-partial-fill.svg)

**Several layers** $(\kappa_i,t_i)$: $C=\dfrac{\varepsilon_0A}{\sum t_i/\kappa_i}$. **Non-uniform dielectric** $\kappa(x)$ across the gap: $\dfrac1C=\int_0^d\dfrac{dx}{\varepsilon_0\kappa(x)A}$ (Problem C3).

### 7.1 Force on a partly inserted dielectric
A slab of width $w$, inserted a distance $x$ into a capacitor of plate length $L$, gap $d$: $C(x)=\dfrac{\varepsilon_0w[L+(\kappa-1)x]}{d}$. At constant voltage the force pulling the slab in is $F=\tfrac12V^2\dfrac{dC}{dx}=\dfrac{\varepsilon_0w(\kappa-1)V^2}{2d}$, independent of $x$ (Problem C8). The same expression holds at fixed $Q$ (as $-dU/dx$ at constant $Q$).

---

## 8. RC Circuits

When a capacitor is charged or discharged through a resistor, the charge does not change instantly. [Chapter 25](025-current-electricity.md) treats current and resistance in depth; here we need only Ohm's law, $V_R=IR$, and Kirchhoff's loop rule.

### 8.1 Charging
A capacitor $C$ (initially uncharged) is connected in series with a resistor $R$ to a battery of emf $\mathcal E$. At time $t$, let $q$ be the charge on the capacitor and $I=dq/dt$ the current. The loop rule gives

$$\mathcal E-IR-\frac qC=0\ \Rightarrow\ R\frac{dq}{dt}=\mathcal E-\frac qC=\frac{C\mathcal E-q}{C}.$$

Separate variables:

$$\int_0^q\frac{dq'}{C\mathcal E-q'}=\int_0^t\frac{dt'}{RC}\ \Rightarrow\ -\ln\frac{C\mathcal E-q}{C\mathcal E}=\frac t{RC}.$$

$$\boxed{q(t)=C\mathcal E\left(1-e^{-t/\tau}\right),\qquad\tau=RC}$$

Differentiating:

$$\boxed{I(t)=\frac{\mathcal E}{R}e^{-t/\tau}},\qquad V_C=\mathcal E(1-e^{-t/\tau}),\qquad V_R=\mathcal Ee^{-t/\tau}.$$

![RC graphs](assets/ch024-rc-graphs.svg)

### 8.2 Discharging
A capacitor with initial charge $Q_0$ is connected across a resistor $R$. Now $-IR-q/C=0$ with $I=-dq/dt$ (the charge decreases):

$$\frac{dq}{dt}=-\frac q{RC}\ \Rightarrow\ \boxed{q(t)=Q_0e^{-t/\tau}},\quad I(t)=\frac{Q_0}{RC}e^{-t/\tau}=I_0e^{-t/\tau},\quad V_C=V_0e^{-t/\tau}.$$

### 8.3 The time constant
$\tau=RC$ has units of seconds ($\Omega\cdot\text{F}=\text{s}$). A larger resistance limits the current so charging takes longer; a larger capacitance holds more charge. After:

| time | charging: $q/q_\infty$ | discharging: $q/Q_0$ |
|---|---|---|
| $\tau$ | $63.2\%$ | $36.8\%$ |
| $2\tau$ | $86.5\%$ | $13.5\%$ |
| $3\tau$ | $95.0\%$ | $5.0\%$ |
| $5\tau$ | $99.3\%$ | $0.67\%$ |

Time to reach a fraction $f$ of the final charge when charging: $t=-\tau\ln(1-f)$; half-life of the discharging charge: $t_{1/2}=\tau\ln2=0.693\tau$.

At $t=0$ an uncharged capacitor acts like a **wire** (short circuit), so $I_0=\mathcal E/R$; at $t\to\infty$ it acts like an **open circuit** with $V_C=\mathcal E$ and $I=0$. These limits help solve complicated networks quickly.

### 8.4 Energy accounting
*Charging.* The battery supplies $\int\mathcal EI\,dt=\mathcal E\,Q_\infty=C\mathcal E^2$. The capacitor stores $\tfrac12C\mathcal E^2$. The resistor dissipates
$$\int_0^\infty I^2R\,dt=\frac{\mathcal E^2}{R}\int_0^\infty e^{-2t/RC}dt=\frac{\mathcal E^2}{R}\cdot\frac{RC}2=\tfrac12C\mathcal E^2,$$
independent of $R$! Half the battery's energy always goes into heat when charging from zero, whatever the resistance.

*Discharging.* All the stored energy $\tfrac12CV_0^2$ is converted to heat in $R$ (check: $\int_0^\infty I_0^2e^{-2t/\tau}R\,dt=\tfrac12I_0^2R\tau=\tfrac12CV_0^2$ ✓).

### 8.5 Several resistors
For a more complicated network with one capacitor, replace everything the capacitor sees by a Thévenin equivalent $\mathcal E_{\text{eq}}$ and $R_{\text{eq}}$; the same formulas apply with $\tau=R_{\text{eq}}C$. For several capacitors that charge through the same resistance, use $C_{\text{eq}}$.

---

## 9. Connecting Charged Capacitors

When capacitors are connected after being charged, charge flows until the voltages match. The final state is found from **charge conservation** (for the isolated plates) and the **common-voltage** condition.

**Parallel connection, same polarities** ($C_1$ at $V_1$, $C_2$ at $V_2$, + to +):
$$V_f=\frac{C_1V_1+C_2V_2}{C_1+C_2}.$$
**Opposite polarities** (+ to −): $V_f=\dfrac{C_1V_1-C_2V_2}{C_1+C_2}$ (sign tells the polarity).

**Energy is lost.** For the simplest case $C_2$ uncharged: $U_i=\tfrac12C_1V_1^2$, $U_f=\tfrac12(C_1+C_2)V_f^2=\dfrac{C_1}{C_1+C_2}U_i$. The fraction $C_2/(C_1+C_2)$ is dissipated in the connecting wires (as heat and radiation) irrespective of their resistance — the same half-loss mechanism as in charging.

---

## Worked Examples

### Example 1 — Parallel-plate capacitor

**Given:**
- Square plates $0.20$ m $\times$ $0.20$ m, so $A=0.040\ \text{m}^2$
- Gap $d=1.0$ mm
- Connected to $V=12$ V

**Find:** $C$, $Q$, $E$.

**Solution:**

**Step 1 — Capacitance.**

$$C=\frac{\varepsilon_0A}{d}=\frac{(8.85\times10^{-12})(0.040)}{1.0\times10^{-3}}=3.5\times10^{-10}\ \text{F}=354\ \text{pF}$$

**Step 2 — Charge.**

$$Q=CV=4.2\times10^{-9}\ \text{C}$$

**Step 3 — Field.**

$$E=\frac Vd=1.2\times10^4\ \text{V/m}$$

**Check:** $\sigma=Q/A=1.06\times10^{-7}$ C/m², and $\sigma/\varepsilon_0=1.2\times10^4$ V/m. ✓

**Answer:** $C=354$ pF, $Q=4.2\times10^{-9}$ C, $E=1.2\times10^4$ V/m.

### Example 2 — The Earth as a capacitor

**Given:** $R_E=6.37\times10^6$ m.

**Find:** its capacitance.

**Solution:**

**Step 1 — Isolated sphere.**

$$C=4\pi\varepsilon_0R=\frac{R}{k}=\frac{6.37\times10^6}{8.99\times10^9}=7.1\times10^{-4}\ \text{F}=0.71\ \text{mF}$$

**Meaning:** putting $1\ \mu$C on the Earth changes its potential by only $1.4$ mV, which is why Earth serves as a "ground".

**Answer:** $C=0.71$ mF.

### Example 3 — Spherical capacitor

**Given:**
- Inner radius $a=2.0$ cm, outer radius $b=4.0$ cm
- $V=1000$ V

**Find:**
- $C$
- the charge $Q$
- the maximum field

**Solution:**

**Step 1 — Capacitance.**

$$C=4\pi\varepsilon_0\frac{ab}{b-a}=\frac{(0.020)(0.040)}{(8.99\times10^9)(0.020)}=4.4\times10^{-12}\ \text{F}$$

**Step 2 — Charge.**

$$Q=CV=4.4\times10^{-9}\ \text{C}$$

**Step 3 — Maximum field.** It occurs at the inner surface.

$$E_{\max}=\frac{kQ}{a^2}=\frac{(8.99\times10^9)(4.45\times10^{-9})}{(0.020)^2}=1.0\times10^5\ \text{V/m}$$

**Check:** here $a=b/2$, so the field falls to $1/4$ of this at $r=b$. ✓

**Answer:** $C=4.4$ pF, $Q=4.4\times10^{-9}$ C, $E_{\max}=1.0\times10^5$ V/m.

### Example 4 — Coaxial cable

**Given:**
- Inner radius $a=1.0$ mm, outer radius $b=3.0$ mm
- Length $L=2.0$ m

**Find:** $C$.

**Solution:**

**Step 1 — Cylindrical capacitor.**

$$C=\frac{2\pi\varepsilon_0L}{\ln(b/a)}=\frac{2\pi(8.85\times10^{-12})(2.0)}{\ln3}=1.0\times10^{-10}\ \text{F}$$

**Answer:** $C=101$ pF.

### Example 5 — A mixed network

**Given:**
- $C_1=4.0\ \mu$F and $C_2=12\ \mu$F in series
- This pair in parallel with $C_3=5.0\ \mu$F
- Connected to $12$ V

**Find:** $C_{\text{eq}}$ and each charge and voltage.

**Solution:**

**Step 1 — Series pair.**

$$C_{12}=\frac{(4)(12)}{16}=3.0\ \mu\text{F}$$

**Step 2 — Add the parallel branch.**

$$C_{\text{eq}}=3.0+5.0=8.0\ \mu\text{F}$$

$$Q_{\text{tot}}=8.0\times12=96\ \mu\text{C}$$

**Step 3 — Branch $C_3$.** It has the full $12$ V.

$$Q_3=5.0\times12=60\ \mu\text{C}$$

**Step 4 — Series branch.** The same charge is on each of $C_1$ and $C_2$.

$$Q_{12}=3.0\times12=36\ \mu\text{C}$$

$$V_1=\frac{36}{4}=9.0\ \text{V},\qquad V_2=\frac{36}{12}=3.0\ \text{V}$$

**Check:** $V_1+V_2=12$ V ✓ and $36+60=96\ \mu$C ✓.

**Answer:** $C_{\text{eq}}=8.0\ \mu$F; $Q_1=Q_2=36\ \mu$C ($V_1=9.0$ V, $V_2=3.0$ V); $Q_3=60\ \mu$C ($V_3=12$ V).

### Example 6 — Energy stored

**Given:** a $100\ \mu$F capacitor at $12$ V, discharged in $1.0$ ms.

**Find:**
- the stored energy $U$
- the average power

**Solution:**

**Step 1 — Stored energy.**

$$U=\tfrac12CV^2=\tfrac12(100\times10^{-6})(144)=7.2\times10^{-3}\ \text{J}$$

**Step 2 — Average power.**

$$P=\frac Ut=\frac{7.2\times10^{-3}}{1.0\times10^{-3}}=7.2\ \text{W}$$

**Note:** a defibrillator capacitor of $\sim100\ \mu$F at $\sim3000$ V stores $450$ J.

**Answer:** $U=7.2\times10^{-3}$ J; $P=7.2$ W.

### Example 7 — Energy density at breakdown

**Given:** $E=3.0\times10^6$ V/m.

**Find:** the energy density $u$.

**Solution:**

**Step 1 — Energy density of a field.**

$$u=\tfrac12\varepsilon_0E^2=\tfrac12(8.85\times10^{-12})(3.0\times10^6)^2=40\ \text{J/m}^3$$

**Answer:** $u=40$ J/m³.

### Example 8 — Inserting a dielectric: disconnected versus connected

**Given:**
- The capacitor of Example 1 ($C_0=354$ pF) charged to $V_0=100$ V
- A slab with $\kappa=4$ fills the gap

**Find:** the final $V$ and $U$ with (a) the battery disconnected, (b) the battery connected.

**Solution:**

**Step 1 — Initial state.**

$$Q_0=C_0V_0=3.54\times10^{-8}\ \text{C}$$

$$U_0=\tfrac12Q_0V_0=1.77\times10^{-6}\ \text{J}$$

**Step 2 — (a) Battery disconnected ($Q$ fixed).** $C\to4C_0$, so $V$ and $U$ fall by $\kappa$.

$$V=\frac{V_0}{4}=25\ \text{V},\qquad U=\frac{U_0}{4}=4.4\times10^{-7}\ \text{J}$$

The field does $U_0-U=1.3\times10^{-6}$ J pulling the slab in.

**Step 3 — (b) Battery connected ($V$ fixed at $100$ V).** $Q$ and $U$ rise by $\kappa$.

$$Q=4Q_0=1.42\times10^{-7}\ \text{C},\qquad U=4U_0=7.1\times10^{-6}\ \text{J}$$

**Step 4 — (b) Energy accounting.** The battery supplies

$$\Delta Q\,V=(1.06\times10^{-7})(100)=1.06\times10^{-5}\ \text{J}$$

The capacitor's energy rises by $5.3\times10^{-6}$ J, and the other $5.3\times10^{-6}$ J appears as work done on the slab.

**Answer:**
- (a) $V=25$ V, $U=4.4\times10^{-7}$ J.
- (b) $V=100$ V, $U=7.1\times10^{-6}$ J.

### Example 9 — Bound charge

**Given:** the capacitor of Example 8(a) after the slab ($\kappa=4$) enters.

**Find:** the free and bound surface charge densities.

**Solution:**

**Step 1 — Free charge density.**

$$\sigma=\frac QA=\frac{3.54\times10^{-8}}{0.040}=8.85\times10^{-7}\ \text{C/m}^2$$

**Step 2 — Bound charge density.**

$$\sigma_b=\sigma\left(1-\frac1\kappa\right)=6.6\times10^{-7}\ \text{C/m}^2$$

**Check:** the field in the dielectric is

$$E=\frac{\sigma-\sigma_b}{\varepsilon_0}=\frac{2.2\times10^{-7}}{8.85\times10^{-12}}=2.5\times10^4\ \text{V/m}=\frac{E_0}{4}$$

so $V=Ed=25$ V. ✓

**Answer:** $\sigma=8.85\times10^{-7}$ C/m²; $\sigma_b=6.6\times10^{-7}$ C/m².

### Example 10 — Partially filled capacitor: slab in the gap

**Given:**
- $A=0.010$ m², $d=2.0$ mm
- A $\kappa=4$ slab of thickness $t=1.0$ mm

**Find:** $C$ before and after the slab is inserted.

**Solution:**

**Step 1 — Before.**

$$C_0=\frac{\varepsilon_0A}{d}=44\ \text{pF}$$

**Step 2 — After.** The slab and the air gap act as layers in series.

$$C=\frac{\varepsilon_0A}{d-t+t/\kappa}=\frac{(8.85\times10^{-12})(0.010)}{1.0\times10^{-3}+0.25\times10^{-3}}=70.8\ \text{pF}=1.6C_0$$

**Answer:** $C_0=44$ pF; $C=70.8$ pF.

### Example 11 — Side-by-side regions

**Given:** the capacitor of Example 10 ($C_0=44$ pF), but the slab ($\kappa=4$) fills the full gap over half the area.

**Find:** $C$.

**Solution:**

**Step 1 — Two regions in parallel.** Half the area is air and half is dielectric.

$$C=\frac{\varepsilon_0(A/2+4A/2)}{d}=2.5C_0$$

**Step 2 — Numerical value.**

$$C=2.5(44\ \text{pF})=1.1\times10^{-10}\ \text{F}=111\ \text{pF}$$

**Check:** the result lies between $C_0$ (no slab) and $4C_0$ (full), as expected. ✓

**Answer:** $C=111$ pF.

### Example 12 — RC charging

**Given:**
- $R=10$ k$\Omega$, $C=100\ \mu$F
- $\mathcal E=12$ V, initially uncharged

**Find:**
- the time constant $\tau$
- the time to reach $90\%$ of full charge
- $I$ and $q$ at $t=1.0$ s

**Solution:**

**Step 1 — Time constant.**

$$\tau=RC=1.0\ \text{s}$$

**Step 2 — Time to $90\%$.**

$$t_{90}=-\tau\ln0.10=2.3\ \text{s}$$

**Step 3 — Current at $t=1.0$ s.**

$$I_0=\frac{\mathcal E}{R}=1.2\ \text{mA}$$

$$I(1.0)=1.2\ \text{mA}\times e^{-1}=0.44\ \text{mA}$$

**Step 4 — Charge at $t=1.0$ s.**

$$q(1.0)=C\mathcal E(1-e^{-1})=(1.2\times10^{-3})(0.632)=7.6\times10^{-4}\ \text{C}$$

**Check:** $V_R+V_C=IR+q/C=4.4+7.6=12$ V. ✓

**Answer:** $\tau=1.0$ s; $t_{90}=2.3$ s; $I=0.44$ mA and $q=7.6\times10^{-4}$ C at $t=1.0$ s.

### Example 13 — RC discharging

**Given:**
- $C=50\ \mu$F charged to $400$ V
- Discharged through $R=20$ k$\Omega$

**Find:**
- the time constant $\tau$
- the time for $V$ to drop to $40$ V
- the heat dissipated

**Solution:**

**Step 1 — Time constant.**

$$\tau=(20\times10^3)(50\times10^{-6})=1.0\ \text{s}$$

**Step 2 — Time to reach $40$ V.**

$$40=400e^{-t/\tau}\ \Rightarrow\ t=\tau\ln10=2.3\ \text{s}$$

**Step 3 — Heat dissipated.** All the initial stored energy ends up in the resistor.

$$Q_{\text{heat}}=\tfrac12CV_0^2=\tfrac12(50\times10^{-6})(400)^2=4.0\ \text{J}$$

**Note:** the initial current is $400/20000=20$ mA.

**Answer:** $\tau=1.0$ s; $t=2.3$ s; heat $=4.0$ J.

### Example 14 — Redistribution

**Given:** a $6.0\ \mu$F capacitor charged to $100$ V is connected, + to +, with an uncharged $3.0\ \mu$F capacitor.

**Find:**
- the final voltage
- the energy lost

**Solution:**

**Step 1 — Conserve charge.**

$$Q=(6.0\ \mu\text{F})(100\ \text{V})=600\ \mu\text{C}$$

$$V_f=\frac{600}{9.0}=66.7\ \text{V}$$

**Step 2 — Energies.**

$$U_i=\tfrac12(6.0\times10^{-6})(100)^2=0.030\ \text{J}$$

$$U_f=\tfrac12(9.0\times10^{-6})(66.7)^2=0.020\ \text{J}$$

**Step 3 — Energy lost.**

$$\Delta U=0.030-0.020=0.010\ \text{J}$$

**Check:** $\dfrac{C_2}{C_1+C_2}U_i=\tfrac13U_i=0.010$ J. ✓

**Answer:** $V_f=66.7$ V; energy lost $=0.010$ J.

### Example 15 — Force between the plates

**Given:** the capacitor of Example 1 ($A=0.040\ \text{m}^2$, $d=1.0$ mm) at $1000$ V.

**Find:** the attraction between the plates.

**Solution:**

**Step 1 — Field.**

$$E=\frac Vd=10^6\ \text{V/m}$$

**Step 2 — Force.**

$$F=\tfrac12\varepsilon_0E^2A=\tfrac12(8.85\times10^{-12})(10^{12})(0.040)=0.18\ \text{N}$$

This is the weight of an 18 g mass, from "nothing" but an electric field.

**Answer:** $F=0.18$ N.

---

## Common Mistakes
- **Thinking $C$ depends on $Q$ or $V$.** It depends only on geometry and the dielectric. Doubling $V$ doubles $Q$.
- **Mixing up series and parallel rules.** Capacitors add in parallel (opposite to resistors); in series, add the reciprocals.
- **Assuming the voltage is the same across series capacitors.** In series, $Q$ is the same; $V_i=Q/C_i$.
- **Using $\tfrac12QV$ for energy with the battery's emf.** $\tfrac12C\mathcal E^2$ is the stored energy; the battery supplies $C\mathcal E^2$ in charging.
- **Forgetting whether the battery is connected** when inserting a dielectric or changing $d$: $V$ is fixed with the battery, $Q$ is fixed without.
- **Forgetting that $E$ (not $V$) between the plates is unchanged with the battery on.** With $V$ and $d$ fixed, $E=V/d$ stays the same, but with $Q$ fixed, $E$ drops by $\kappa$.
- **Adding capacitances of a slab in series incorrectly.** Layers (slab thickness $t$ in the gap) are in series; side-by-side regions are in parallel.
- **Believing a charged-capacitor discharge takes a finite time.** It's exponential; $5\tau$ gives 99%.
- **Believing the resistance determines the energy lost when charging.** The loss, $\tfrac12C\mathcal E^2$, is independent of $R$.
- **Sign errors in redistribution.** Connecting + to − subtracts the charges; losing the energy depends on the final voltage.

---

## Practice Sets

### Level A — Basic
1. Find the capacitance of parallel plates with $A=4.0\times10^{-4}$ m² and $d=0.50$ mm.
2. A $2.0\ \mu$F capacitor is connected to a $9.0$ V battery. How much charge does it store?
3. Find the energy stored in a $5.0\ \mu$F capacitor charged to $200$ V.
4. Find the equivalent capacitance of $6.0\ \mu$F and $3.0\ \mu$F in series.
5. Find the equivalent capacitance of $6.0\ \mu$F and $3.0\ \mu$F in parallel.
6. A $10\ \mu$F capacitor carries $50\ \mu$C. Find its voltage.
7. A charged isolated capacitor has its plate separation doubled. How do $C$, $V$ and $U$ change?
8. A battery stays connected while a $\kappa=3$ slab is inserted. How do $C$, $Q$, $V$ and $U$ change?
9. Find the time constant for $R=2.0$ M$\Omega$ and $C=5.0\ \mu$F.
10. What fraction of its final charge has a charging capacitor reached after $t=2\tau$?
11. Plates of area $0.010$ m² carry $\pm2.0$ nC. Find $E$ between them.
12. Find the energy density in a field of $2.0\times10^5$ V/m.

### Level B — Standard
1. A spherical capacitor has $a=3.0$ cm and $b=6.0$ cm. Find $C$, and the charge and the field at the inner surface when $V=900$ V.
2. A coaxial cable of length $5.0$ m has $a=0.50$ mm and $b=2.0$ mm. Find $C$.
3. $C_1=2.0\ \mu$F and $C_2=4.0\ \mu$F are in parallel, and this pair is in series with $C_3=3.0\ \mu$F across $24$ V. Find the charge and voltage on each.
4. A $4.0\ \mu$F capacitor charged to $50$ V is connected + to + with an uncharged $6.0\ \mu$F capacitor. Find the final voltage and the energy lost.
5. $3.0\ \mu$F and $6.0\ \mu$F capacitors are in series across $90$ V. Find the voltage across each.
6. A paper-insulated capacitor ($\kappa=3.7$) has plate area $0.20$ m² and thickness $0.10$ mm. Find $C$.
7. A $100$ pF capacitor charged to $500$ V is disconnected, and a $\kappa=5$ slab fills it. Find the new $V$, the energy change and the work done by the field on the slab.
8. Plates of area $0.050$ m² are $3.0$ mm apart; a $\kappa=3$ slab of thickness $2.0$ mm is inserted. Find $C$ with and without the slab.
9. A $0.20$ m $\times$ $0.20$ m capacitor with $d=1.0$ mm has half its area filled with $\kappa=4$ material (full gap). Find $C$.
10. A $20\ \mu$F capacitor is charged from a $9.0$ V battery through $50$ k$\Omega$. Find the time for the capacitor voltage to reach $6.0$ V and the current at that moment.
11. A $10\ \mu$F capacitor at $200$ V discharges through $100$ k$\Omega$. Find $V$ and the remaining energy after $3.0$ s.
12. Find the force between the plates of a $0.040$ m² air capacitor with $d=1.0$ mm at $1000$ V.

### Level C — Challenge
1. Show that the energy stored in the field of a spherical capacitor, $\int\tfrac12\varepsilon_0E^2dV$ between $a$ and $b$, equals $Q^2/2C$.
2. Show by integration that when a capacitor is charged from a battery through a resistor, the heat dissipated equals the energy stored. Why does it not depend on $R$?
3. A parallel-plate capacitor has a dielectric whose constant varies linearly, $\kappa(x)=1+x/d$, from the lower plate ($x=0$) to the upper plate ($x=d$). Find $C$.
4. Two plates of width $w$ and length $L$ are not parallel: the separation varies as $d(x)=d_0+\theta x$ along the length. Find $C$ for small $\theta$ (treat as parallel strips).
5. A coaxial capacitor has fixed outer radius $b$ and a maximum safe field $E_{\max}$. Find the inner radius $a$ that allows the maximum voltage, and that voltage.
6. A capacitor discharges through a resistor. At what time has half of its initial energy been dissipated?
7. A $4.0\ \mu$F capacitor at $100$ V is connected + to − with a $6.0\ \mu$F capacitor at $50$ V. Find the final voltage and the energy lost.
8. A dielectric slab ($\kappa=4$, width $w=0.10$ m) is partly inserted into a capacitor with gap $d=1.0$ mm at $500$ V. Find the force that pulls it in. Does it depend on how far it is inserted?

---

## Chapter Summary
- **Capacitance** $C=Q/V$ depends on geometry: parallel plates $\varepsilon_0A/d$; spheres $4\pi\varepsilon_0ab/(b-a)$; cylinders $2\pi\varepsilon_0L/\ln(b/a)$.
- **Parallel:** $C=\sum C_i$ (same $V$). **Series:** $1/C=\sum1/C_i$ (same $Q$).
- **Energy** $U=Q^2/2C=\tfrac12CV^2$, stored in the field with density $u=\tfrac12\varepsilon_0E^2$; force between plates $Q^2/2\varepsilon_0A$.
- **Dielectrics** polarize, creating bound charge $\sigma_b=\sigma(1-1/\kappa)$ that reduces $E$ to $E_0/\kappa$; $C\to\kappa C$.
- With **$Q$ fixed**, a dielectric lowers $V$ and $U$ by $\kappa$; with **$V$ fixed**, it raises $Q$ and $U$ by $\kappa$.
- **Partial fills:** layers in series, regions side by side in parallel.
- **RC circuits:** $q=C\mathcal E(1-e^{-t/\tau})$ (charging), $q=Q_0e^{-t/\tau}$ (discharging), $\tau=RC$. Charging dissipates $\tfrac12C\mathcal E^2$ in $R$, independent of $R$.
- **Redistribution** conserves charge, equalizes voltage, and always wastes energy.

## Formula Sheet
| Quantity | Formula |
|---|---|
| Capacitance | $C=Q/V$ |
| Parallel plates | $C=\varepsilon_0A/d$ |
| Spherical | $C=4\pi\varepsilon_0\dfrac{ab}{b-a}$ |
| Cylindrical | $C=\dfrac{2\pi\varepsilon_0L}{\ln(b/a)}$ |
| Isolated sphere | $C=4\pi\varepsilon_0R$ |
| Parallel | $C_{\text{eq}}=C_1+C_2+\cdots$ |
| Series | $1/C_{\text{eq}}=1/C_1+1/C_2+\cdots$ |
| Energy | $U=\tfrac12CV^2=\tfrac12QV=Q^2/2C$ |
| Energy density | $u=\tfrac12\varepsilon_0E^2$ (in a dielectric $\tfrac12\kappa\varepsilon_0E^2$) |
| Force between plates | $F=Q^2/2\varepsilon_0A=\tfrac12\varepsilon_0E^2A$ |
| Dielectric | $C=\kappa C_0$, $E=E_0/\kappa$, $V=V_0/\kappa$ ($Q$ fixed) |
| Bound charge | $\sigma_b=\sigma(1-1/\kappa)$ |
| Slab thickness $t$ | $C=\varepsilon_0A/(d-t+t/\kappa)$ |
| Partial area | $C=\varepsilon_0(A_1+\kappa A_2)/d$ |
| Time constant | $\tau=RC$ |
| Charging | $q=C\mathcal E(1-e^{-t/\tau})$, $I=(\mathcal E/R)e^{-t/\tau}$ |
| Discharging | $q=Q_0e^{-t/\tau}$, $I=(Q_0/RC)e^{-t/\tau}$ |
| Common voltage | $V_f=\dfrac{C_1V_1\pm C_2V_2}{C_1+C_2}$ |

## Answer Key

### Level A

- **A1.** $7.1$ pF
- **A2.** $18\ \mu$C
- **A3.** $0.10$ J
- **A4.** $2.0\ \mu$F
- **A5.** $9.0\ \mu$F
- **A6.** $5.0$ V
- **A7.** $C$ halves, $V$ doubles, $U$ doubles (the extra energy is the work done pulling the plates apart)
- **A8.** $C\to3C$, $Q\to3Q$, $V$ unchanged, $U\to3U$
- **A9.** $10$ s
- **A10.** $86\%$
- **A11.** $Q/\varepsilon_0A=2.3\times10^4$ V/m
- **A12.** $0.18$ J/m³

### Level B

- **B1.** $C=6.7$ pF; $Q=6.0$ nC; $E=kQ/a^2=6.0\times10^4$ V/m
- **B2.** $C=2\pi\varepsilon_0(5.0)/\ln4=2.0\times10^{-10}$ F
- **B3.** Parallel pair $6.0\ \mu$F in series with $3.0\ \mu$F: $C_{\text{eq}}=2.0\ \mu$F, $Q=48\ \mu$C.
  - $C_3$: $48\ \mu$C, $16$ V
  - Pair: $8.0$ V, so $Q_1=16\ \mu$C and $Q_2=32\ \mu$C
- **B4.** $V_f=200/10=20$ V
  - $U_i=5.0$ mJ, $U_f=2.0$ mJ
  - Lost $3.0$ mJ
- **B5.** $Q=2.0\ \mu\text{F}\times90=180\ \mu$C; $V_1=60$ V (across $3\ \mu$F), $V_2=30$ V
- **B6.** $6.5\times10^{-8}$ F ($65$ nF)
- **B7.** $V=100$ V
  - $U$ falls from $1.25\times10^{-5}$ J to $2.5\times10^{-6}$ J
  - Work by field $1.0\times10^{-5}$ J
- **B8.**
  - Without: $C_0=\varepsilon_0A/d=1.5\times10^{-10}$ F
  - With: $\dfrac{\varepsilon_0A}{1.0\times10^{-3}+0.667\times10^{-3}}=2.7\times10^{-10}$ F
- **B9.** $C=\varepsilon_0\left(0.02+4(0.02)\right)/d=8.9\times10^{-10}$ F
- **B10.** $\tau=1.0$ s
  - $t=-\ln(1-6/9)=1.1$ s
  - $I=\dfrac{9}{5\times10^4}e^{-1.1}=6.0\times10^{-5}$ A
- **B11.** $\tau=1.0$ s
  - $V=200e^{-3}=10$ V
  - $U=\tfrac12(10\times10^{-6})(9.96)^2=5.0\times10^{-4}$ J
- **B12.** $0.18$ N

### Level C

- **C1.** $\displaystyle\int_a^b\tfrac12\varepsilon_0\left(\dfrac{Q}{4\pi\varepsilon_0r^2}\right)^24\pi r^2dr=\dfrac{Q^2}{8\pi\varepsilon_0}\left(\dfrac1a-\dfrac1b\right)=\dfrac{Q^2}{2C}$ ✓
- **C2.** Dissipated $=\int_0^\infty I^2R\,dt=\tfrac12C\mathcal E^2$, equal to the stored energy.
  - $R$ cancels because $I^2R$ scales with $R$ but the charging time scales as $1/R$
- **C3.** $C=\dfrac{\varepsilon_0A}{d\ln2}=1.44\dfrac{\varepsilon_0A}{d}$
  - $\dfrac1C=\dfrac d{\varepsilon_0A}\int_0^1\dfrac{du}{1+u}=\dfrac{d\ln2}{\varepsilon_0A}$
- **C4.** $C=\dfrac{\varepsilon_0w}{\theta}\ln\!\left(1+\dfrac{\theta L}{d_0}\right)$
  - Reduces to $\varepsilon_0wL/d_0$ as $\theta\to0$
- **C5.** $a=b/e$, $V_{\max}=E_{\max}b/e$
  - $E_{\max}=V/[a\ln(b/a)]$, so $V=E_{\max}a\ln(b/a)$
  - $dV/da=0\Rightarrow\ln(b/a)=1$
- **C6.** $t=\tfrac12\tau\ln2=0.35\tau$
  - $U\propto q^2\propto e^{-2t/\tau}$
  - Half is dissipated when $U=U_0/2$
- **C7.** $V_f=(400-300)/10=10$ V; energy lost $0.027$ J
  - $U_i=0.0200+0.0075=0.0275$ J
  - $U_f=\tfrac12(10\ \mu\text{F})(10)^2=5.0\times10^{-4}$ J
- **C8.** $F=\dfrac{\varepsilon_0w(\kappa-1)V^2}{2d}=3.3\times10^{-4}$ N
  - Independent of insertion depth (for $0<x<L$) because $dC/dx$ is constant
