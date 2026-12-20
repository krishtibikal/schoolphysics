# Chapter 19 — Laws of Thermodynamics and Heat Engines

*Grade 11*

## Learning Goals

By the end of this chapter you will be able to:

- State the zeroth, first and second laws of thermodynamics and explain what each one tells us about nature.
- Compute work as the area under a curve on a pV diagram, including for a cycle.
- Apply the first law, $\Delta U = Q - W$, to isobaric, isochoric, isothermal and adiabatic processes of an ideal gas.
- Derive $W = nRT\ln(V_f/V_i)$ for an isothermal process and $pV^\gamma=\text{const}$ for an adiabatic one.
- Calculate the efficiency of a heat engine, including the Otto and Carnot cycles.
- Compute the coefficient of performance of refrigerators and heat pumps.
- Define entropy through $dS = dQ_{rev}/T$ and compute entropy changes for heating, phase changes, mixing and free expansion.
- Explain the Kelvin–Planck and Clausius statements and show that they are equivalent.

## Key Terms

**System, surroundings** — the part of the universe under study and everything else.
**State function** — a quantity (such as $U$, $T$, $p$, $V$, $S$) that depends only on the present state, not on how it was reached.
**Internal energy** $U$ — total microscopic energy of the system.
**Adiabatic process** — one with no heat exchange, $Q = 0$.
**Isothermal / isobaric / isochoric** — constant $T$ / constant $p$ / constant $V$.
**Heat engine** — a device that converts heat into work by running a cycle.
**Thermal efficiency** — $\eta = W/Q_h$.
**Coefficient of performance (COP)** — useful heat transfer divided by work input for a refrigerator or heat pump.
**Entropy** $S$ — a state function measuring the unavailability of energy; it never decreases for an isolated system.
**Reversible process** — an idealised process that can be undone with no net change anywhere in the universe.

## 19.1 Thermal equilibrium and the zeroth law

If body A is in thermal equilibrium with body C, and body B is in thermal equilibrium with C, then A and B are in thermal equilibrium with each other. This is the **zeroth law**. It is why a thermometer works: C is the thermometer, and "equal readings" means "equal temperature". Temperature is therefore a well-defined property that decides the direction of heat flow, as in [Chapter 17](../grade-11/017-heat-temperature.md).

## 19.2 Work done by a gas and the pV diagram

When a gas expands against a piston of area $A$ by a small distance $dx$, the force it exerts is $pA$ and the work it does is $dW = pA\,dx = p\,dV$. For a finite change,

$$W = \int_{V_i}^{V_f} p\,dV.$$

On a pV diagram this is the **area under the path**. Three consequences follow.

1. $W>0$ for expansion, $W<0$ for compression, $W=0$ at constant volume.
2. $W$ depends on the *path*, not only on the end points. Two different paths between the same states enclose different areas.
3. For a closed cycle the net work equals the **area enclosed**: positive if the loop is traversed clockwise, negative if anticlockwise.

![Four basic processes starting from one state on a pV diagram](assets/ch019-processes.svg)

For a constant pressure, $W = p\,(V_f - V_i)$. As a unit check: $\text{Pa}\cdot\text{m}^3 = \text{N/m}^2\cdot\text{m}^3 = \text{J}$.

## 19.3 The first law

Energy conservation for a thermodynamic system reads

$$\Delta U = Q - W,$$

where $Q$ is heat **added to** the system and $W$ is work done **by** the system. In differential form $dU = dQ - dW$. (Some books write $\Delta U = Q + W_{on}$; the physics is identical, only the sign convention for $W$ differs.)

$U$ is a state function; $Q$ and $W$ are not. Over a full cycle $\Delta U = 0$, so $Q_{net} = W_{net}$.

For an ideal gas, $U$ depends only on temperature ([Chapter 18](../grade-11/018-kinetic-theory.md)):

$$\Delta U = nC_V\,\Delta T \quad\text{for every process},$$

with $C_V = \tfrac32R$ (monatomic) or $\tfrac52R$ (diatomic at room temperature), and $C_p = C_V + R$.

## 19.4 The four processes of an ideal gas

### Isochoric ($V$ constant)

No volume change, so $W = 0$ and $Q = \Delta U = nC_V\Delta T$.

### Isobaric ($p$ constant)

$W = p\Delta V = nR\Delta T$, $Q = nC_p\Delta T$, and $\Delta U = nC_V\Delta T$. Check: $Q - W = n(C_p - R)\Delta T = nC_V\Delta T$ ✓. This is the origin of $C_p = C_V + R$.

### Isothermal ($T$ constant)

$\Delta U = 0$, so $Q = W$. With $p = nRT/V$,

$$W = \int_{V_i}^{V_f}\frac{nRT}{V}\,dV = nRT\ln\frac{V_f}{V_i} = nRT\ln\frac{p_i}{p_f}.$$

All heat absorbed becomes work. (This does not violate the second law, since the gas ends in a different state.)

### Adiabatic ($Q = 0$)

Now $\Delta U = -W$: the gas does work at the expense of internal energy, so it cools when expanding. To find the path, start from $dU = -p\,dV$ with $dU = nC_V\,dT$ and $p = nRT/V$:

$$nC_V\,dT = -\frac{nRT}{V}\,dV \;\Rightarrow\; \frac{dT}{T} = -\frac{R}{C_V}\frac{dV}{V}.$$

Since $R/C_V = C_p/C_V - 1 = \gamma - 1$, integrating gives $\ln T = -(\gamma-1)\ln V + \text{const}$, i.e.

$$TV^{\gamma-1} = \text{const},\qquad pV^{\gamma} = \text{const},\qquad T^{\gamma}p^{1-\gamma} = \text{const},$$

where $\gamma = C_p/C_V$ ($5/3$ monatomic, $7/5$ diatomic). The work is

$$W = \int p\,dV = \int_{V_i}^{V_f}\frac{p_iV_i^{\gamma}}{V^{\gamma}}\,dV = \frac{p_iV_i - p_fV_f}{\gamma - 1} = nC_V(T_i - T_f).$$

![An adiabat is steeper than an isotherm through the same point](assets/ch019-adiabat.svg)

Why is the adiabat steeper? Differentiating $pV=\text{const}$ gives $dp/dV = -p/V$; differentiating $pV^\gamma=\text{const}$ gives $dp/dV = -\gamma p/V$. At any common point the adiabat's slope is $\gamma$ times larger in magnitude. Physically, during adiabatic expansion the pressure falls both because the volume grows *and* because the gas cools.

### Adiabatic bulk modulus and sound

For an adiabatic process, $B = -V\,dp/dV = \gamma p$. This is the result used in [Chapter 16](../grade-11/016-sound.md) to obtain $v = \sqrt{\gamma p/\rho}$ for sound in a gas.

### Free expansion

If a gas rushes into a vacuum inside an insulated container, $Q = 0$ and $W = 0$, so $\Delta U = 0$ and, for an ideal gas, $T$ is unchanged. This process is **irreversible** and cannot be drawn as a path on a pV diagram, since the intermediate states are not equilibrium states.

## 19.5 Heat engines and efficiency

A heat engine takes heat $Q_h$ from a hot reservoir, converts part of it to work $W$ and rejects heat $Q_c$ to a cold reservoir. Over one cycle $\Delta U = 0$, so

$$W = Q_h - Q_c,\qquad \eta = \frac{W}{Q_h} = 1 - \frac{Q_c}{Q_h}.$$

![Heat engine energy flow](assets/ch019-engine.svg)

Here $Q_h$ and $Q_c$ are positive magnitudes. Efficiency is always below 1 for a real engine, and the second law says it is never 1.

### The Otto cycle

The petrol engine is modelled by two adiabats and two isochores. Compression ratio $r = V_1/V_2$. Heat enters at constant volume (combustion) and leaves at constant volume (exhaust). Using $TV^{\gamma-1} = \text{const}$ on the adiabats, the efficiency simplifies to

$$\eta_{Otto} = 1 - \frac{1}{r^{\gamma-1}}.$$

Higher compression ratios give better efficiency, but real petrol engines are limited by pre-ignition ("knock").

### The Carnot cycle

The Carnot cycle consists of: (a→b) isothermal expansion at $T_h$ absorbing $Q_h$; (b→c) adiabatic expansion down to $T_c$; (c→d) isothermal compression at $T_c$ rejecting $Q_c$; (d→a) adiabatic compression back to $T_h$.

![The Carnot cycle on a pV diagram](assets/ch019-carnot.svg)

For an ideal-gas working substance, $Q_h = nRT_h\ln(V_b/V_a)$ and $Q_c = nRT_c\ln(V_c/V_d)$. The adiabats give $T_hV_b^{\gamma-1} = T_cV_c^{\gamma-1}$ and $T_hV_a^{\gamma-1} = T_cV_d^{\gamma-1}$. Dividing, $V_b/V_a = V_c/V_d$, so the logarithms are equal and

$$\frac{Q_c}{Q_h} = \frac{T_c}{T_h},\qquad \eta_{Carnot} = 1 - \frac{T_c}{T_h}.$$

Here temperatures are in kelvin. **Carnot's theorem:** no engine operating between two given reservoirs is more efficient than a reversible one, and all reversible engines between the same reservoirs have the same efficiency. Real engines fall short because of friction, finite-speed heat transfer and other irreversibilities.

## 19.6 Refrigerators and heat pumps

Running an engine backwards gives a refrigerator: work $W$ is put in, heat $Q_c$ is extracted from the cold space and $Q_h = Q_c + W$ is delivered to the hot surroundings.

$$\text{COP}_{fridge} = \frac{Q_c}{W},\qquad \text{COP}_{pump} = \frac{Q_h}{W} = \text{COP}_{fridge}+1.$$

For a reversible (Carnot) device,

$$\text{COP}_{fridge,max} = \frac{T_c}{T_h - T_c},\qquad \text{COP}_{pump,max} = \frac{T_h}{T_h - T_c}.$$

Unlike efficiency, a COP can exceed 1, because the device *moves* heat instead of creating it. The smaller the temperature difference, the better the COP.

## 19.7 The second law: Kelvin–Planck and Clausius

**Kelvin–Planck statement.** No cyclic device can take heat from a single reservoir and convert it entirely into work.

**Clausius statement.** No cyclic device can transfer heat from a colder body to a hotter body with no other effect (no work input).

Both express the same fact, and each implies the other.

*Proof that violating Clausius violates Kelvin–Planck.* Suppose a "Clausius violator" moves heat $Q_c$ from the cold to the hot reservoir with no work. Attach an ordinary engine that takes $Q_h$ from the hot reservoir, does work $W$ and rejects exactly $Q_c$ to the cold reservoir. The cold reservoir is now unchanged; the hot reservoir has lost $Q_h - Q_c = W$ and nothing else has changed except that work $W$ was produced. That is a cyclic device converting heat from one reservoir entirely into work, a Kelvin–Planck violation.

*Proof of the converse.* Suppose a "Kelvin–Planck violator" turns heat $Q$ from the hot reservoir wholly into work $W=Q$. Use that work to drive a refrigerator that takes $Q_c$ from the cold reservoir and delivers $Q_c + W$ to the hot one. The net effect: $Q_c$ is transferred from cold to hot with no net work, a Clausius violation. ∎

## 19.8 Entropy

For a reversible process the quantity $dQ_{rev}/T$ is the exact differential of a state function, **entropy**:

$$dS = \frac{dQ_{rev}}{T},\qquad \Delta S = \int_i^f\frac{dQ_{rev}}{T}.$$

Its unit is J/K. Because $S$ is a state function, to compute $\Delta S$ for an irreversible process you invent *any* reversible path between the same end states.

**Useful results.**

- Heating a substance with constant specific heat: $\Delta S = mc\ln(T_f/T_i)$.
- Phase change at temperature $T$: $\Delta S = mL/T$.
- Ideal gas: $\Delta S = nC_V\ln(T_f/T_i) + nR\ln(V_f/V_i)$.
- Heat reservoir at fixed $T$ receiving $Q$: $\Delta S = Q/T$.

**Second law (entropy form).** For any process, $\Delta S_{universe} \ge 0$, with equality only for reversible processes. For the Carnot cycle, $Q_h/T_h = Q_c/T_c$, so the entropy of the reservoirs changes by $-Q_h/T_h + Q_c/T_c = 0$.

On a T–S diagram, the area under a reversible path is the heat: $Q = \int T\,dS$. For a Carnot cycle the diagram is a rectangle and its area is the net work, $W = (T_h - T_c)\Delta S$.

![Carnot cycle on a T–S diagram](assets/ch019-ts.svg)

Microscopically, entropy counts the number of ways the energy can be arranged among the molecules. A gas freely expanding into twice the volume has each molecule able to be in either half, so the number of microstates grows enormously, and entropy rises by $nR\ln 2$.

## Worked Examples

### Example 1 — Isothermal expansion

**Given:**
- $n = 2.00\ \text{mol}$ of ideal gas at $T = 300\ \text{K}$
- Volume doubles

**Find:** $W$, $Q$, $\Delta U$.

**Solution:**

**Step 1 — Work in an isothermal expansion.**

$$W = nRT\ln\frac{V_f}{V_i} = (2.00\ \text{mol})(8.314\ \text{J/(mol·K)})(300\ \text{K})\ln 2$$

$$W = 4988\ \text{J}\times0.6931 = 3.46\times10^{3}\ \text{J}$$

**Step 2 — Internal energy.** Since $\Delta T = 0$:

$$\Delta U = 0$$

**Step 3 — Heat.** From the first law, $Q = W + \Delta U$.

$$Q = W = 3.46\ \text{kJ}\ \text{(absorbed)}$$

**Check:** an expanding gas does positive work, and the heat must flow in ✓.

**Answer:** $W = 3.46$ kJ, $Q = 3.46$ kJ, $\Delta U = 0$.

### Example 2 — Adiabatic compression

**Given:**
- $n = 1.00\ \text{mol}$ monatomic gas, $\gamma = 5/3$
- $T_i = 300\ \text{K}$
- Volume halved adiabatically

**Find:** $T_f$, $W$, pressure ratio.

**Solution:**

**Step 1 — Final temperature.**

$$T_f = T_i\left(\frac{V_i}{V_f}\right)^{\gamma-1} = (300\ \text{K})(2)^{2/3} = 476\ \text{K}$$

**Step 2 — Change in internal energy.**

$$\Delta U = nC_V\Delta T = (1.00)(\tfrac32)(8.314)(176.2\ \text{K}) = 2.20\times10^{3}\ \text{J}$$

**Step 3 — Work.** Because $Q=0$, $W = -\Delta U$.

$$W = -2.20\ \text{kJ}$$

Work is done *on* the gas.

**Step 4 — Pressure ratio.**

$$\frac{p_f}{p_i} = \left(\frac{V_i}{V_f}\right)^{\gamma} = 2^{5/3} = 3.17$$

**Check:** a plain isothermal halving would only give a ratio of 2, so the adiabatic case is higher ✓.

**Answer:** $T_f = 476$ K, $W = -2.20$ kJ, $p_f/p_i = 3.17$.

### Example 3 — Isobaric heating

**Given:**
- $n = 2.00\ \text{mol}$ diatomic gas
- Heated from $300\ \text{K}$ to $400\ \text{K}$ at constant pressure

**Find:** $Q$, $\Delta U$, $W$.

**Solution:**

**Step 1 — Heat.** At constant pressure $C_p=\tfrac72R$.

$$Q = nC_p\Delta T = (2.00)(\tfrac72)(8.314)(100) = 5.82\times10^{3}\ \text{J}$$

**Step 2 — Internal energy.** $C_V=\tfrac52R$.

$$\Delta U = nC_V\Delta T = (2.00)(\tfrac52)(8.314)(100) = 4.16\times10^{3}\ \text{J}$$

**Step 3 — Work.**

$$W = nR\Delta T = (2.00)(8.314)(100) = 1.66\times10^{3}\ \text{J}$$

**Check:**

$$Q - W = 5.82 - 1.66 = 4.16\ \text{kJ} = \Delta U\ ✓$$

**Answer:** $Q = 5.82$ kJ, $\Delta U = 4.16$ kJ, $W = 1.66$ kJ.

### Example 4 — Work around a cycle

**Given:** a gas goes around the loop
- A ($2.0\times10^{5}$ Pa, $0.010$ m³)
- → B ($2.0\times10^{5}$ Pa, $0.030$ m³)
- → C ($1.0\times10^{5}$ Pa, $0.030$ m³)
- → D ($1.0\times10^{5}$ Pa, $0.010$ m³)
- → A

**Find:** the net work.

**Solution:**

**Step 1 — Expansion A→B at constant pressure.**

$$W_{AB} = (2.0\times10^{5}\ \text{Pa})(0.020\ \text{m}^3) = 4000\ \text{J}$$

**Step 2 — Constant-volume legs.**

$$W_{BC} = 0,\qquad W_{DA} = 0$$

**Step 3 — Compression C→D at constant pressure.**

$$W_{CD} = (1.0\times10^{5}\ \text{Pa})(-0.020\ \text{m}^3) = -2000\ \text{J}$$

**Step 4 — Net work.**

$$W = 4000 + 0 - 2000 + 0 = 2000\ \text{J}$$

**Check:** the enclosed area is $(1.0\times10^{5})(0.020) = 2000\ \text{J}$ and the loop is clockwise ✓.

**Answer:** $W_{\text{net}} = +2000$ J.

### Example 5 — Otto cycle

**Given:**
- Compression ratio $r = 8$
- $\gamma = 1.4$

**Find:** the efficiency $\eta$.

**Solution:**

**Step 1 — Otto efficiency.**

$$\eta = 1 - r^{1-\gamma} = 1 - 8^{-0.4}$$

**Step 2 — Evaluate.**

$$\eta = 1 - 0.4353 = 0.565\ (56.5\ \%)$$

**Check:** it is lower than the Carnot value for any realistic combustion temperature range, as it must be; real engines reach only about 25–35 % ✓.

**Answer:** $\eta = 56.5\ \%$.

### Example 6 — Carnot engine

**Given:**
- $T_h = 500\ \text{K}$, $T_c = 300\ \text{K}$
- $Q_h = 2000\ \text{J}$ per cycle

**Find:** $\eta$, $W$, $Q_c$.

**Solution:**

**Step 1 — Efficiency.**

$$\eta = 1 - \frac{300}{500} = 0.40$$

**Step 2 — Work per cycle.**

$$W = \eta Q_h = 0.40\times2000\ \text{J} = 800\ \text{J}$$

**Step 3 — Heat rejected.**

$$Q_c = Q_h - W = 1200\ \text{J}$$

**Check:** $Q_c/Q_h = 0.6 = T_c/T_h$ ✓.

**Answer:** $\eta = 0.40$, $W = 800$ J, $Q_c = 1200$ J.

### Example 7 — Refrigerator

**Given:**
- Freezer at $T_c=260\ \text{K}$ in a kitchen at $T_h=295\ \text{K}$
- Heat must be removed at $\dot Q_c=500\ \text{W}$

**Find:** the minimum electrical power.

**Solution:**

**Step 1 — Maximum coefficient of performance.**

$$\text{COP}_{max} = \frac{T_c}{T_h - T_c} = \frac{260}{35} = 7.43$$

**Step 2 — Minimum power.**

$$P_{min} = \frac{\dot Q_c}{\text{COP}} = \frac{500\ \text{W}}{7.43} = 67.3\ \text{W}$$

**Check:** a real unit needs more than this ✓.

**Answer:** $P_{min} = 67.3$ W.

### Example 8 — Entropy of melting

**Given:**
- $m = 0.500\ \text{kg}$ of ice melting at $273.15\ \text{K}$
- $L_f = 3.34\times10^{5}\ \text{J/kg}$

**Find:** $\Delta S$.

**Solution:**

**Step 1 — Heat absorbed.**

$$Q = mL_f = 1.67\times10^{5}\ \text{J}$$

**Step 2 — Entropy change at constant temperature.**

$$\Delta S = \frac{Q}{T} = \frac{1.67\times10^{5}\ \text{J}}{273.15\ \text{K}} = 611\ \text{J/K}$$

**Check:** positive, as the liquid is more disordered ✓.

**Answer:** $\Delta S = 611$ J/K.

### Example 9 — Entropy of heating

**Given:**
- $m = 2.00\ \text{kg}$ of water heated from $20\,^\circ\text{C}$ to $60\,^\circ\text{C}$
- $c = 4186\ \text{J/(kg·K)}$

**Find:** $\Delta S$.

**Solution:**

**Step 1 — Entropy change on heating.** Use absolute temperatures in the logarithm.

$$\Delta S = mc\ln\frac{T_f}{T_i} = (2.00)(4186)\ln\frac{333.15}{293.15}$$

**Step 2 — Evaluate.**

$$\Delta S = 8372\times0.1279 = 1.07\times10^{3}\ \text{J/K}$$

**Answer:** $\Delta S = 1.07\times10^{3}$ J/K.

### Example 10 — Heat conduction is irreversible

**Given:**
- $1000\ \text{J}$ flows from a reservoir at $400\ \text{K}$ to one at $300\ \text{K}$

**Find:** $\Delta S_{universe}$.

**Solution:**

**Step 1 — Entropy change of each reservoir.**

$$\Delta S_{hot} = -\frac{1000\ \text{J}}{400\ \text{K}} = -2.50\ \text{J/K}$$

$$\Delta S_{cold} = +\frac{1000\ \text{J}}{300\ \text{K}} = +3.33\ \text{J/K}$$

**Step 2 — Total.**

$$\Delta S_{universe} = -2.50 + 3.33 = +0.833\ \text{J/K}$$

**Check:** positive, so the process is irreversible and allowed; the reverse is forbidden by the second law (Clausius) ✓.

**Answer:** $\Delta S_{universe} = +0.833$ J/K.

### Example 11 — Free expansion

**Given:**
- $n = 1.00\ \text{mol}$ of ideal gas expands freely to twice its volume

**Find:** $\Delta S_{gas}$.

**Solution:**

**Step 1 — Choose a reversible path.** $T$ is unchanged, so use a reversible isothermal path between the same end states.

**Step 2 — Entropy change of the gas.**

$$\Delta S = nR\ln 2 = (1.00)(8.314)(0.693) = 5.76\ \text{J/K}$$

**Step 3 — Surroundings.** They do not change ($Q = 0$), so

$$\Delta S_{universe} = +5.76\ \text{J/K}$$

**Answer:** $\Delta S_{gas} = 5.76$ J/K.

### Example 12 — Speed of sound, adiabatic

**Given:**
- Air at $p = 1.013\times10^{5}\ \text{Pa}$
- $\rho = 1.204\ \text{kg/m}^3$
- $\gamma = 1.4$

**Find:** $v$.

**Solution:**

**Step 1 — Adiabatic sound speed.**

$$v = \sqrt{\frac{\gamma p}{\rho}} = \sqrt{\frac{(1.4)(1.013\times10^{5})}{1.204}} = 343\ \text{m/s}$$

**Check:** using the isothermal value $B = p$ would give $290\ \text{m/s}$, which disagrees with experiment. Sound compressions are too fast for heat to flow, so they are adiabatic ✓.

**Answer:** $v = 343$ m/s.

### Example 13 — Calculus: a non-standard path

**Given:**
- $n = 1.00\ \text{mol}$ of monatomic gas
- Path $p = kV$ from $(p_0, V_0)$ to $2V_0$

**Find:** $W$, $\Delta U$, $Q$ in terms of $p_0V_0$.

**Solution:**

**Step 1 — Constant of the path.**

$$k = \frac{p_0}{V_0}$$

**Step 2 — Work.**

$$W = \int_{V_0}^{2V_0} kV\,dV = \tfrac12k(4V_0^2 - V_0^2) = \tfrac32p_0V_0$$

**Step 3 — Temperature change.** From $pV = nRT$ with $p = kV$, $T\propto V^2$, so $T_f = 4T_0$.

$$\Delta T = 3T_0 = \frac{3p_0V_0}{nR}$$

**Step 4 — Internal energy.**

$$\Delta U = \tfrac32nR\Delta T = \tfrac92p_0V_0$$

**Step 5 — Heat.**

$$Q = \Delta U + W = 6p_0V_0$$

**Check:** the effective molar heat capacity is

$$\frac{Q}{n\Delta T} = \frac{6p_0V_0}{3p_0V_0/R} = 2R$$

a sensible value between $C_V$ and $C_p$-type numbers ✓.

**Answer:** $W = \tfrac32p_0V_0$, $\Delta U = \tfrac92p_0V_0$, $Q = 6p_0V_0$.

## Common Mistakes

1. **Using Celsius in $\eta = 1 - T_c/T_h$, COP or $\ln(T_f/T_i)$.** Always convert to kelvin.
2. **Sign errors in the first law.** With $\Delta U = Q - W$, $W$ is work done *by* the gas. Compression gives negative $W$.
3. **Assuming $\Delta U = 0$ for every process.** It is zero only for isothermal ideal-gas processes and complete cycles.
4. **Using $\Delta U = nC_p\Delta T$ in an isobaric process.** $\Delta U$ always uses $C_V$; $C_p$ is for the heat $Q$.
5. **Applying $pV = \text{const}$ to an adiabatic process.** Use $pV^\gamma = \text{const}$.
6. **Taking $Q_c$ as negative in $\eta = 1 - Q_c/Q_h$.** In that formula both are magnitudes.
7. **Thinking the area under the curve is the cycle work.** For a closed loop, only the *enclosed* area counts.
8. **Believing entropy of the system can never decrease.** It is the *universe* total that cannot decrease; a refrigerator lowers the entropy of its interior.
9. **Computing $\Delta S$ for an irreversible process as $Q/T$.** Use a reversible path with the same end states.
10. **Believing a COP above 1 violates energy conservation.** The device moves heat; it does not create it.

## Practice Sets

### Level A

1. State the zeroth law and explain why it justifies using a thermometer.
2. $1.00\ \text{mol}$ of ideal gas at $400\ \text{K}$ expands isothermally from $2.0\ \text{L}$ to $6.0\ \text{L}$. Find $W$.
3. A gas absorbs $500\ \text{J}$ of heat and does $200\ \text{J}$ of work. Find $\Delta U$.
4. $3.00\ \text{mol}$ of monatomic gas is heated at constant volume from $300\ \text{K}$ to $450\ \text{K}$. Find $Q$.
5. A gas at $2.0\times10^{5}\ \text{Pa}$ expands from $1.0\ \text{L}$ to $4.0\ \text{L}$ at constant pressure. Find $W$.
6. An engine absorbs $800\ \text{J}$ and rejects $500\ \text{J}$ each cycle. Find $W$ and $\eta$.
7. Find the Carnot efficiency for reservoirs at $600\ \text{K}$ and $300\ \text{K}$.
8. A refrigerator with COP $= 4.0$ removes $400\ \text{J}$ from the cold space per cycle. Find $W$ and $Q_h$.
9. Find the maximum COP of a heat pump that heats a house at $20\,^\circ\text{C}$ from outside air at $0\,^\circ\text{C}$.
10. Find the entropy change when $1.00\ \text{kg}$ of ice melts at $0\,^\circ\text{C}$.
11. A gas goes A($1.0\times10^{5}$ Pa, $0.010\ \text{m}^3$) → B($3.0\times10^{5}$ Pa, $0.010\ \text{m}^3$) → C($1.0\times10^{5}$ Pa, $0.030\ \text{m}^3$) → A, with B→C a straight line. Find the net work and its sign.
12. Can an engine be built that converts heat from one reservoir entirely to work in a repeating cycle? Explain.

### Level B

1. $1.0\ \text{L}$ of diatomic gas at $300\ \text{K}$ expands adiabatically to $10\ \text{L}$. Find $T_f$.
2. For the gas in B1, the initial pressure is $1.0\times10^{5}\ \text{Pa}$. Find the work done by the gas.
3. Find the Otto efficiency for $r = 9.5$ and $\gamma = 1.4$.
4. A Carnot engine works between $800\ \text{K}$ and $300\ \text{K}$ and delivers $50\ \text{kW}$. Find the heat input and rejection rates.
5. For the rectangular cycle of Example 4 with a monatomic gas, find the heat absorbed per cycle and the efficiency. (Heat enters on AB and DA.)
6. $1.0\ \text{kg}$ of water at $80\,^\circ\text{C}$ is mixed with $1.0\ \text{kg}$ at $20\,^\circ\text{C}$ (final $50\,^\circ\text{C}$). Find $\Delta S_{total}$ for the water.
7. $2.0\ \text{mol}$ of diatomic gas is heated at constant volume from $300\ \text{K}$ to $600\ \text{K}$. Find $\Delta S$.
8. A real refrigerator achieves 60 % of the Carnot COP between $268\ \text{K}$ and $298\ \text{K}$. Find its COP and the power needed to remove $300\ \text{W}$.
9. Compute the speed of sound in air using $B = p$ and using $B=\gamma p$, for $p = 1.013\times10^{5}\ \text{Pa}$, $\rho = 1.204\ \text{kg/m}^3$.
10. Show that at any common point the adiabat has slope $\gamma$ times that of the isotherm.
11. An engine with reservoirs at $500\ \text{K}$ and $300\ \text{K}$ takes $1000\ \text{J}$ and has $\eta = 0.30$. Find $\Delta S_{universe}$ per cycle.
12. $0.20\ \text{mol}$ of ideal gas at $300\ \text{K}$ is compressed isothermally from $5.0\ \text{L}$ to $1.0\ \text{L}$. Find $Q$ and state its direction.

### Level C

1. Show that $W = nC_V(T_i - T_f)$ for an adiabatic process equals $(p_iV_i - p_fV_f)/(\gamma - 1)$.
2. For a polytropic process $pV^n = \text{const}$ show that the molar heat capacity is $C = C_V + R/(1-n)$. Evaluate for a monatomic gas with $n = 2$.
3. Using the two adiabats of a Carnot cycle, derive $Q_h/Q_c = T_h/T_c$ for an ideal gas (follow the steps in 19.5).
4. A block of water of mass $1.0\ \text{kg}$ at $80\,^\circ\text{C}$ is used as the hot source for a reversible engine whose cold reservoir is the surroundings at $20\,^\circ\text{C}$. The block cools to $20\,^\circ\text{C}$. Find the maximum work. (Use $\Delta S_{universe} = 0$.)
5. An Otto engine with $r = 8$, $\gamma = 1.4$ takes in $1.00\ \text{mol}$ of diatomic gas at $300\ \text{K}$ and receives $8000\ \text{J}$ of heat at constant volume. Find the peak temperature and net work.
6. An engine extracts maximum power when its efficiency is $1 - \sqrt{T_c/T_h}$. Evaluate for $T_h = 800\ \text{K}$, $T_c = 300\ \text{K}$ and compare with Carnot.
7. Prove that if a Kelvin–Planck violator existed, a Clausius violator could be built from it and a refrigerator.
8. A reversible engine runs between reservoirs with $\Delta S = 2.0\ \text{J/K}$ taken from the hot reservoir per cycle, at $T_h = 500\ \text{K}$ and $T_c = 300\ \text{K}$. Use the T–S diagram to find the net work.

## Chapter Summary

- Zeroth law: thermal equilibrium is transitive, so temperature exists.
- Work by a gas: $W = \int p\,dV$, the area under the curve on a pV diagram; the enclosed area gives cycle work.
- First law: $\Delta U = Q - W$; for an ideal gas $\Delta U = nC_V\Delta T$ for every process.
- Isothermal: $W = Q = nRT\ln(V_f/V_i)$. Adiabatic: $pV^\gamma$, $TV^{\gamma-1}$ constant, $W = (p_iV_i - p_fV_f)/(\gamma-1)$. Isobaric: $Q = nC_p\Delta T$. Isochoric: $Q = nC_V\Delta T$.
- Engines: $\eta = W/Q_h = 1 - Q_c/Q_h$; Otto $\eta = 1 - r^{1-\gamma}$; Carnot $\eta = 1 - T_c/T_h$, the upper limit.
- Refrigerators and pumps: $\text{COP} = Q_c/W$ and $Q_h/W$, with Carnot limits $T_c/(T_h-T_c)$ and $T_h/(T_h-T_c)$.
- Second law: Kelvin–Planck and Clausius (equivalent); $\Delta S_{universe}\ge0$.
- Entropy: $dS = dQ_{rev}/T$; $\Delta S = mc\ln(T_f/T_i)$, $mL/T$, $nC_V\ln(T_f/T_i)+nR\ln(V_f/V_i)$.

## Formula Sheet

| Quantity | Formula |
|---|---|
| Work by gas | $W = \int p\,dV$ |
| First law | $\Delta U = Q - W$ |
| Ideal-gas internal energy | $\Delta U = nC_V\Delta T$ |
| Molar heat capacities | $C_p = C_V + R$, $\gamma = C_p/C_V$ |
| Isothermal work | $W = nRT\ln(V_f/V_i)$ |
| Adiabatic relations | $pV^\gamma = \text{const}$, $TV^{\gamma-1} = \text{const}$ |
| Adiabatic work | $W = (p_iV_i - p_fV_f)/(\gamma-1)$ |
| Isobaric | $W = p\Delta V$, $Q = nC_p\Delta T$ |
| Efficiency | $\eta = W/Q_h = 1 - Q_c/Q_h$ |
| Otto efficiency | $\eta = 1 - r^{1-\gamma}$ |
| Carnot efficiency | $\eta = 1 - T_c/T_h$ |
| COP (fridge, pump) | $Q_c/W$, $Q_h/W$ |
| Carnot COP | $T_c/(T_h-T_c)$, $T_h/(T_h-T_c)$ |
| Entropy | $dS = dQ_{rev}/T$ |
| Entropy of an ideal gas | $\Delta S = nC_V\ln(T_f/T_i) + nR\ln(V_f/V_i)$ |
| Adiabatic bulk modulus | $B = \gamma p$ |

## Answer Key

### Level A

1. If A and B are each in equilibrium with C they are in equilibrium with each other; so a thermometer (C) reading the same for both shows equal temperatures.
2. $W = RT\ln 3 = (8.314)(400)(1.0986) = 3.65\times10^{3}\ \text{J}$.
3. $\Delta U = 500 - 200 = 300\ \text{J}$.
4. $Q = \tfrac32(3.00)(8.314)(150) = 5.61\times10^{3}\ \text{J}$.
5. $W = (2.0\times10^{5})(3.0\times10^{-3}) = 600\ \text{J}$.
6. $W = 300\ \text{J}$, $\eta = 0.375$.
7. $\eta = 0.50$.
8. $W = 100\ \text{J}$, $Q_h = 500\ \text{J}$.
9. $T_h/(T_h - T_c) = 293.15/20 = 14.7$.
10. $\Delta S = 3.34\times10^{5}/273.15 = 1.22\times10^{3}\ \text{J/K}$.
11. Triangle area $= \tfrac12(2.0\times10^{5}\ \text{Pa})(0.020\ \text{m}^3) = 2000\ \text{J}$; clockwise, so $W = +2000\ \text{J}$.
12. No. It would violate the Kelvin–Planck statement; some heat must be rejected to a colder reservoir.

### Level B

1. $T_f = 300(1/10)^{0.4} = 300\times0.398 = 119\ \text{K}$.
2. $p_f = (1.0\times10^{5})(0.1)^{1.4} = 3.98\times10^{3}\ \text{Pa}$; $W = (100 - 39.8)/0.4 = 150\ \text{J}$.
3. $\eta = 1 - 9.5^{-0.4} = 0.594$.
4. $\eta = 0.625$; $Q_h = 50/0.625 = 80\ \text{kW}$; $Q_c = 30\ \text{kW}$.
5. $Q_{AB} = \tfrac52(2.0\times10^{5})(0.020) = 10000\ \text{J}$; $Q_{DA} = \tfrac32(0.010)(1.0\times10^{5}) = 1500\ \text{J}$; $Q_{in} = 11500\ \text{J}$; $\eta = 2000/11500 = 0.174$.
6. $\Delta S = 4186[\ln(323.15/353.15) + \ln(323.15/293.15)] = +36.2\ \text{J/K}$.
7. $\Delta S = (2.0)(\tfrac52)(8.314)\ln2 = 28.8\ \text{J/K}$.
8. $\text{COP}_{max} = 268.15/30 = 8.94$; real $= 5.36$; $P = 300/5.36 = 56\ \text{W}$.
9. $\sqrt{101300/1.204} = 290\ \text{m/s}$ (isothermal); $\sqrt{1.4\times101300/1.204} = 343\ \text{m/s}$ (adiabatic, correct).
10. Isotherm: $dp/dV = -p/V$. Adiabat: $dp/dV = -\gamma p/V$. Ratio $\gamma$.
11. $W = 300\ \text{J}$, $Q_c = 700\ \text{J}$; $\Delta S = 700/300 - 1000/500 = +0.333\ \text{J/K}$.
12. $Q = nRT\ln(1/5) = (0.20)(8.314)(300)(-1.609) = -803\ \text{J}$: heat flows *out* of the gas.

### Level C

- **C1.** $W=(p_iV_i-p_fV_f)/(\gamma-1)$
  - $W=-\Delta U=nC_V(T_i-T_f)$
  - $C_V=R/(\gamma-1)$, so $W=nR(T_i-T_f)/(\gamma-1)$
  - Use $pV=nRT$: $W=(p_iV_i-p_fV_f)/(\gamma-1)$
- **C2.** $C=C_V+R/(1-n)$; monatomic, $n=2$: $C=\tfrac12R=4.16$ J/(mol·K)
  - For $pV^n=\text{const}$: $W=nR(T_i-T_f)/(n-1)$ (exponent $n$ in place of $\gamma$)
  - $Q=\Delta U+W=n\Delta T[C_V+R/(1-n)]$
  - $C_V=\tfrac32R$ and exponent 2: $C=\tfrac32R-R=\tfrac12R$
- **C3.** $Q_h/Q_c=T_h/T_c$
  - The adiabats give $V_b/V_a=V_c/V_d$
  - So $\ln(V_b/V_a)=\ln(V_c/V_d)$
  - Dividing the isothermal heats gives $Q_h/Q_c=T_h/T_c$
- **C4.** $W_{max}\approx2.3\times10^{4}$ J (about 9 % of the $251$ kJ released)
  - $W_{max}=C(T_1-T_0)-CT_0\ln(T_1/T_0)$ with $C=4186$ J/K
  - $=2.512\times10^{5}-2.285\times10^{5}\approx2.3\times10^{4}$ J
- **C5.** $T_3=1074$ K; $W=4.52\times10^{3}$ J
  - $T_2=300\times8^{0.4}=689$ K
  - $T_3=689+8000/20.79=1074$ K
  - $W=\eta Q_h=0.5647\times8000=4.52\times10^{3}$ J
- **C6.** $\eta=0.388$, much less than Carnot's $0.625$
  - $\eta=1-\sqrt{300/800}=1-\sqrt{0.375}=0.388$
- **C7.** A Kelvin–Planck violator implies a Clausius violator
  - A K–P violator gives $W=Q$ from the hot reservoir
  - Using $W$ to run a refrigerator moves $Q_c$ from cold to hot with no net input
  - That is a Clausius violator
- **C8.** $W=400$ J
  - $Q_h=T_h\Delta S=1000$ J
  - $Q_c=T_c\Delta S=600$ J
  - $W=(500-300)(2.0)=400$ J
