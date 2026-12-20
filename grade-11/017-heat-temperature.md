# Chapter 17 — Temperature, Heat and Calorimetry
*Grade 11*

## Learning Goals
By the end of this chapter you will be able to:
- Explain the zeroth law of thermodynamics and define temperature operationally; convert among the Celsius, Fahrenheit and Kelvin scales.
- Describe a constant-volume gas thermometer and the meaning of absolute zero and the triple point of water.
- Calculate linear, area and volume thermal expansion, thermal stress, and the effect of expansion on clocks, gaps and liquids.
- Distinguish temperature, heat and internal energy; use specific heat capacity and molar heat capacity, including temperature-dependent values with an integral.
- Use latent heats of fusion and vaporization to analyse phase changes and read a heating curve.
- Solve calorimetry problems by the method of mixtures, including cases where only part of the ice melts.
- Apply Fourier's law of conduction, thermal resistance in series and parallel, and the radial formula for a cylindrical shell.
- Describe convection and apply the Stefan–Boltzmann law, Wien's displacement law and Kirchhoff's law of radiation.
- Derive and apply Newton's law of cooling and relate it to radiative cooling for small temperature differences.

## Key Terms
**temperature**, **thermal equilibrium**, **zeroth law**, **Celsius**, **Fahrenheit**, **Kelvin**, **absolute zero**, **triple point**, **thermal expansion**, **coefficient of linear expansion**, **coefficient of volume expansion**, **thermal stress**, **heat**, **internal energy**, **specific heat capacity**, **molar heat capacity**, **latent heat**, **calorimetry**, **conduction**, **thermal conductivity**, **thermal resistance**, **convection**, **radiation**, **emissivity**, **blackbody**, **Stefan–Boltzmann law**, **Wien's law**, **Newton's law of cooling**, **time constant**.

---

## 17.1 Temperature and the Zeroth Law
We have a sense of "hot" and "cold" through touch, but touch is unreliable: a metal rail at 5 °C feels colder than wood at the same temperature because metal conducts heat from the hand faster. Physics needs an objective definition.

**Thermal equilibrium.** When two bodies are placed in thermal contact, energy flows between them until their macroscopic properties stop changing. They are then in thermal equilibrium.

**Zeroth law of thermodynamics.** If body A is in thermal equilibrium with body C, and body B is in thermal equilibrium with C, then A and B are in thermal equilibrium with each other.

This simple statement is what makes a thermometer possible. C is the thermometer: if it gives the same reading when placed in contact with A and with B, then A and B have the same **temperature**, and no net heat flows when they touch. Temperature is the property that determines whether heat will flow: it flows from the higher to the lower temperature.

### Temperature scales
A scale needs a thermometric property (the length of a mercury column, the resistance of a wire, the pressure of a gas) and two fixed points.

| Scale | Ice point | Steam point (1 atm) | Degree size |
|---|---|---|---|
| Celsius (°C) | 0 | 100 | 1/100 of range |
| Fahrenheit (°F) | 32 | 212 | 1/180 of range |
| Kelvin (K) | 273.15 | 373.15 | same as Celsius |

Conversions:
$$T_F=\tfrac95T_C+32,\qquad T_C=\tfrac59(T_F-32),\qquad T=T_C+273.15\ \text{K}.$$
Temperature *differences* satisfy $\Delta T(\text{K})=\Delta T(^\circ\text{C})$ and $\Delta T(^\circ\text{F})=\tfrac95\Delta T(^\circ\text{C})$. The two scales agree at $-40$ (set $\tfrac95T+32=T$).

### The constant-volume gas thermometer and absolute zero
Different thermometers disagree slightly with each other away from the fixed points, but gas thermometers at low density agree very closely whatever the gas. In a constant-volume gas thermometer, a bulb of gas has its volume held fixed and its pressure $p$ measured. Pressure is found to be a linear function of temperature, and extrapolating the line to zero pressure always gives about $-273.15$ °C, whatever the gas. This is **absolute zero**, the zero of the Kelvin scale. The scale is fixed by one point, the **triple point of water** (the unique state in which ice, liquid and vapour coexist) defined as exactly $273.16$ K (at 611.66 Pa):
$$T=273.16\ \text{K}\times\frac{p}{p_{\text{tp}}}\qquad(\text{dilute gas, constant volume}).$$
(Since 2019 the kelvin is defined by fixing the Boltzmann constant $k_B$, but the triple-point value is still the working reference.) We will see in [Chapter 18](../grade-11/018-kinetic-theory.md) that $T$ is proportional to the average translational kinetic energy of the molecules, so $T=0$ means the minimum energy, and $T<0$ K is impossible in the usual sense.

---

## 17.2 Thermal Expansion
Almost all substances expand when heated. On the atomic scale, atoms in a solid vibrate about equilibrium positions; the interatomic potential energy curve is not symmetric (it is steeper at small separation than at large), so as the vibrations increase in amplitude the mean separation increases.

![Thermal expansion of a rod, a plate with a hole, and a bimetallic strip](assets/ch017-expansion.svg)

### Linear expansion
For a modest temperature change $\Delta T$, the change in length is proportional to both $\Delta T$ and the original length $L_0$:
$$\Delta L=\alpha L_0\,\Delta T\qquad\Longleftrightarrow\qquad L=L_0(1+\alpha\Delta T).$$
The **coefficient of linear expansion** $\alpha$ has units K⁻¹. More precisely, $\alpha=\dfrac1L\dfrac{dL}{dT}$, and when $\alpha$ varies with temperature one integrates: $\ln(L/L_0)=\int\alpha\,dT$.

| Material | $\alpha$ ($10^{-6}$ K⁻¹) |
|---|---|
| Aluminium | 24 |
| Brass | 19 |
| Copper | 17 |
| Steel | 12 |
| Glass (ordinary) | 9 |
| Pyrex | 3.3 |
| Invar (Fe–Ni) | about 1 |

### Area and volume expansion
Every linear dimension of a uniform solid grows by the same fraction. This also applies to *holes*: a hole in a plate expands exactly as if it were made of the same material. For a rectangular plate $a\times b$:
$$A=ab\to a(1+\alpha\Delta T)\,b(1+\alpha\Delta T)=A_0\left[1+2\alpha\Delta T+(\alpha\Delta T)^2\right]\approx A_0(1+2\alpha\Delta T).$$
Since $\alpha\Delta T\ll1$, the squared term is negligible: $\Delta A=2\alpha A_0\Delta T$. In the same way, for a box,
$$V=V_0(1+\alpha\Delta T)^3\approx V_0(1+3\alpha\Delta T),\qquad\Delta V=\beta V_0\Delta T,\qquad\beta=3\alpha.$$
$\beta$ is the **coefficient of volume expansion** for an isotropic solid. Liquids have $\beta$ about ten times larger than solids (for mercury $1.8\times10^{-4}$ K⁻¹, for ethanol $1.1\times10^{-3}$ K⁻¹). Because density $\rho=m/V$, $\Delta\rho/\rho\approx-\beta\Delta T$.

**Anomalous expansion of water.** Between $0$ °C and $4$ °C, water *contracts* on heating, reaching maximum density at $3.98$ °C. As a lake cools in winter, the $4$ °C water sinks, and then colder water floats and freezes at the surface, so aquatic life survives under the ice.

### Thermal stress
If expansion is prevented, the material develops internal stress. For a rod of length $L$ held between rigid walls and heated by $\Delta T$, it "wants" to expand by $\alpha L\Delta T$ but is compressed back by the same amount. Strain $=-\alpha\Delta T$ and by Hooke's law (see [Chapter 11](../grade-11/011-equilibrium-elasticity.md)):
$$\frac FA=Y\alpha\Delta T.$$
The force is independent of the length. This is why bridges have expansion joints and railway tracks have gaps or are welded and pre-stressed.

### Applications and consequences
- **Bimetallic strip:** two metals riveted together bend when heated; the metal with larger $\alpha$ lies on the outside of the curve. Used in thermostats and old-fashioned indicator lights.
- **Pendulum clocks:** the period is $T=2\pi\sqrt{L/g}$, so $\Delta T/T=\tfrac12\Delta L/L=\tfrac12\alpha\Delta\theta$. Warming makes a clock lose time. Invar and compensated pendulums avoid this.
- **Liquid in a container:** the apparent expansion of a liquid in a flask is $\beta_{\text{liquid}}-\beta_{\text{container}}$.
- **Glass:** Pyrex (small $\alpha$) survives sudden heating, while ordinary glass cracks due to non-uniform expansion.

---

## 17.3 Heat, Internal Energy and Specific Heat
**Internal energy** $U$ is the total microscopic energy (kinetic and potential) of the molecules of a system. **Heat** $Q$ is the energy transferred between a system and its surroundings *because of a temperature difference*, not an amount stored in a body. A cup of tea has internal energy, not "heat". Temperature, heat and internal energy are three distinct ideas: temperature measures the *intensity*, internal energy the *content*, heat the *transfer*.

Heat is measured in joules. The historic unit, the calorie, is the heat needed to raise 1 g of water by 1 °C; Joule's paddle-wheel experiment showed heat and work are equivalent: $1\ \text{cal}=4.186$ J.

### Heat capacity
The heat needed to produce a temperature change $\Delta T$ is proportional to the mass of material:
$$Q=mc\,\Delta T$$
where $c$ is the **specific heat capacity** (J/(kg·K)). For a body, $C=mc$ is the **heat capacity** (J/K). For amounts in moles, $Q=nC_m\Delta T$ with **molar heat capacity** $C_m$ (J/(mol·K)).

In differential form, $dQ=mc(T)\,dT$, so if $c$ depends on $T$,
$$Q=m\int_{T_1}^{T_2}c(T)\,dT.$$

| Substance | $c$ (J/(kg·K)) |
|---|---|
| Water | 4186 |
| Ice | 2090 |
| Steam | 2010 |
| Aluminium | 900 |
| Glass | 840 |
| Iron/steel | 450 |
| Copper | 385 |
| Lead | 130 |

Water has an unusually high specific heat, which is why oceans moderate climates and why water is used as a coolant. For gases the heat capacity depends on whether the volume or pressure is held constant; see [Chapter 18](../grade-11/018-kinetic-theory.md). For many solids at room temperature, $C_m\approx3R=24.9$ J/(mol·K) (the **Dulong–Petit law**), consistent with equipartition. At low temperatures $C_m\propto T^3$ (Debye law).

---

## 17.4 Phase Changes and Latent Heat
During melting or boiling, heat is absorbed with *no change in temperature*; the energy goes into breaking the molecular bonds (raising potential energy), not into kinetic energy.

$$Q=mL$$

- $L_f$ = latent heat of fusion: water $3.34\times10^5$ J/kg.
- $L_v$ = latent heat of vaporization: water $2.26\times10^6$ J/kg.

$L_v$ is much greater than $L_f$ because vaporization must completely separate molecules, whereas melting only loosens the lattice. Steam at $100$ °C burns far more severely than water at the same temperature: as it condenses, it releases $L_v$ onto the skin.

**Sublimation** (solid to gas, such as dry ice) also occurs, and **evaporation** can proceed below the boiling point, from the surface only, and cools the remaining liquid (the basis of sweating).

![Heating curve of water](assets/ch017-heating-curve.svg)

*Heating 1.0 kg of ice from −20 °C to steam at 120 °C:* total $Q=41.8+334+418.6+2260+40.2=3095$ kJ; nearly three-quarters of the total goes into boiling.

---

## 17.5 Calorimetry
**Calorimetry** is the measurement of heat exchange, based on conservation of energy. In an isolated system with no work or heat loss,
$$\sum Q=0\quad\Longleftrightarrow\quad\text{heat lost by hot bodies}=\text{heat gained by cold bodies}.$$
*Method of mixtures:* write $Q=mc(T_f-T_i)$ for every body (negative for the ones that cool), include the calorimeter's own heat capacity $m_{\text{cal}}c_{\text{cal}}$, include $mL$ terms for each phase change that occurs, and set the sum to zero.

**Strategy when ice or steam is involved.** Do not assume the final temperature. First compare the heat available when all hot materials cool to the phase-change temperature with the heat needed for the phase change. This tells you whether the ice melts completely, whether some steam survives, and thus what the final state (and temperature) must be: $0$ °C with ice remaining, $0$ °C all liquid, or above $0$ °C.

**Why specific heat is measured this way.** A hot sample of unknown metal dropped into water at known temperature gives $c$ from the energy balance, as in the examples below.

---

## 17.6 Heat Transfer
Heat can flow by three mechanisms.

### Conduction
In conduction, energy passes through matter by collisions of neighbouring particles (and by free electrons in metals), without bulk movement of the material. For a slab of thickness $L$ and area $A$ with faces at temperatures $T_h$ and $T_c$, the rate of heat flow in steady state is
$$H=\frac{dQ}{dt}=kA\frac{T_h-T_c}{L}.$$
$k$ is the **thermal conductivity** (W/(m·K)). In differential form (**Fourier's law**): $H=-kA\dfrac{dT}{dx}$; heat flows down the temperature gradient.

| Material | $k$ (W/(m·K)) |
|---|---|
| Copper | 385 |
| Aluminium | 205 |
| Steel | 50 |
| Concrete / glass | about 1 |
| Brick | 0.8 |
| Water | 0.6 |
| Wood | 0.15 |
| Still air | 0.026 |
| Foam insulation | 0.03–0.04 |

Metals conduct best because free electrons carry energy as well as lattice vibrations (the Wiedemann–Franz law links $k$ to electrical conductivity). Insulators such as foam and wool work mostly by trapping still air.

**Thermal resistance.** Rearranging, $H=(T_h-T_c)/R$ with
$$R=\frac{L}{kA}\quad(\text{K/W}).$$
This is the exact analogue of Ohm's law, with $H\leftrightarrow I$, $\Delta T\leftrightarrow V$ and $R=L/(kA)\leftrightarrow\rho L/A$. Hence *series* and *parallel* rules carry over.

![Conduction through a composite wall](assets/ch017-conduction.svg)

*Series (layers one after another, same $H$):* $R=R_1+R_2+\cdots$. The interface temperature follows from $T_i=T_h-HR_1$. In steady state the same heat flows through each layer, since otherwise energy would accumulate.

*Parallel (side by side, same $\Delta T$):* $H=H_1+H_2+\cdots$, so conductances add: $1/R=1/R_1+1/R_2+\cdots$. A window in a wall dominates the heat loss because of its far smaller $R$.

**Radial conduction (calculus).** For a long cylindrical shell of inner radius $a$, outer radius $b$, length $\ell$, at temperatures $T_a>T_b$, the area through which heat flows changes with radius, $A=2\pi r\ell$. Steady flow means $H$ is the same through every cylinder of radius $r$:
$$H=-k(2\pi r\ell)\frac{dT}{dr}\ \Rightarrow\ dT=-\frac{H}{2\pi k\ell}\frac{dr}{r}.$$
Integrating from $a$ to $b$,
$$T_a-T_b=\frac{H}{2\pi k\ell}\ln\frac ba\quad\Longrightarrow\quad H=\frac{2\pi k\ell\,(T_a-T_b)}{\ln(b/a)}.$$
The temperature drops logarithmically with $r$, with the steepest gradient near the hot inner surface. Therefore adding insulation to a *thin* pipe has diminishing returns.

### Convection
Convection is heat transfer by bulk movement of a fluid. Heated fluid expands, becomes less dense and rises (buoyancy, [Chapter 13](../grade-11/013-fluids.md)), while cooler fluid sinks, setting up a circulating current. This *natural convection* drives sea breezes, weather and the circulation in the oceans and in the Earth's mantle. *Forced convection* uses a pump or fan. An empirical expression for the rate of heat loss from a surface in a fluid is
$$H=hA\,(T_s-T_f)$$
where $h$ is the convective heat transfer coefficient (about 5–25 W/(m²·K) for natural convection in air, many times larger for flowing water). Windchill is forced convection reducing the effective insulation of the air layer around the body.

### Radiation
Every body emits electromagnetic waves because of the thermal motion of its charges, and transfers energy even through a vacuum (sunlight). The total power radiated from a surface of area $A$ at absolute temperature $T$ is
$$P=\varepsilon\sigma AT^4\qquad(\textbf{Stefan–Boltzmann law})$$
with $\sigma=5.67\times10^{-8}$ W/(m²·K⁴) and **emissivity** $0\leq\varepsilon\leq1$. A **blackbody** ($\varepsilon=1$) absorbs all radiation falling on it and is also the best emitter. Because a body at temperature $T$ also absorbs radiation from its surroundings at $T_s$, the *net* power radiated is
$$P_{\text{net}}=\varepsilon\sigma A\left(T^4-T_s^4\right).$$
**Kirchhoff's law:** for a body in thermal equilibrium, emissivity equals absorptivity at each wavelength: good absorbers are good emitters; shiny surfaces are poor at both. This is why vacuum flasks are silvered and survival blankets are shiny.

**Spectrum and Wien's law.** The radiated power is spread over wavelengths with a characteristic hump, whose peak shifts to shorter wavelengths as $T$ rises:
$$\lambda_{\max}T=b=2.898\times10^{-3}\ \text{m·K}.$$
The Sun ($T\approx5800$ K) peaks near $500$ nm (green-yellow) in the visible; a human body (310 K) peaks near $9.3\ \mu$m in the infrared, which is why thermal cameras use infrared. Explaining this spectrum led Planck to quantisation of energy (see the modern-physics chapters).

![Blackbody spectra at three temperatures](assets/ch017-blackbody.svg)

**Equilibrium temperature of a planet.** A planet of radius $R$ at distance where sunlight intensity is $S$ absorbs $(1-A)S\pi R^2$ ($A$ = albedo, the reflected fraction) and radiates $4\pi R^2\sigma T^4$. Balancing gives
$$T=\left[\frac{(1-A)S}{4\sigma}\right]^{1/4},$$
about $255$ K for the Earth (with $S=1361$ W/m², $A=0.30$). The actual mean surface temperature, near $288$ K, is higher because of the greenhouse effect.

---

## 17.7 Newton's Law of Cooling
A hot body in cooler surroundings at $T_s$ loses heat by convection and conduction at a rate roughly proportional to the temperature difference:
$$\frac{dQ}{dt}=-hA(T-T_s).$$
Since $dQ=mc\,dT$,
$$mc\frac{dT}{dt}=-hA(T-T_s)\quad\Longrightarrow\quad\frac{dT}{dt}=-k\,(T-T_s),\qquad k=\frac{hA}{mc}.$$
Let $\theta=T-T_s$. Then $d\theta/dt=-k\theta$, whose solution (separate variables: $d\theta/\theta=-k\,dt$) is
$$\boxed{T(t)=T_s+(T_0-T_s)\,e^{-kt}}$$
with time constant $\tau=1/k$. The difference from the surroundings decays exponentially, and the *rate* of cooling is greatest at the start. The tangent at $t=0$ meets $T=T_s$ at $t=\tau$.

![Newton's law of cooling](assets/ch017-cooling.svg)

**Why it applies to radiation too.** For small differences, $T^4-T_s^4\approx4T_s^3(T-T_s)$, so the radiative loss is also proportional to $T-T_s$, with an effective coefficient $h_r=4\varepsilon\sigma T_s^3$ (about $6$ W/(m²·K) near room temperature). For large differences radiation obeys the fourth-power law instead, and the cooling is not exponential.

A useful consequence: the time for a *difference* to halve is $t_{1/2}=\ln2/k$, independent of the starting temperature.

---

## Worked Examples

### Example 1 — Scale conversions

**Given:**
- Normal body temperature $98.6$ °F

**Find:** the temperature in °C and in kelvin.

**Solution:**

**Step 1 — Fahrenheit to Celsius.**

$$T_C=\tfrac59(98.6-32)=\tfrac59(66.6)=37.0\ ^\circ\text{C}$$

**Step 2 — Celsius to kelvin.**

$$T=37.0+273.15=310.15\ \text{K}$$

**Check:** the commonly quoted values are $37$ °C and $310$ K. ✓

**Answer:** $37.0$ °C, $310.15$ K.

### Example 2 — Railway gap

**Given:**
- Steel rails, $L_0=30$ m, laid at $10$ °C
- Maximum temperature $50$ °C
- $\alpha=1.2\times10^{-5}$ K⁻¹

**Find:** the minimum gap.

**Solution:**

**Step 1 — Temperature rise.**

$$\Delta T=50-10=40\ \text{K}$$

**Step 2 — Linear expansion.**

$$\Delta L=\alpha L_0\Delta T=(1.2\times10^{-5}\ \text{K}^{-1})(30\ \text{m})(40\ \text{K})=0.0144\ \text{m}=14.4\ \text{mm}$$

**Check:** a fractional change of $4.8\times10^{-4}$ is small, so the linear approximation is excellent. ✓

**Answer:** gap $\ge14.4$ mm.

### Example 3 — Thermal stress

**Given:**
- Steel beam with ends rigidly clamped, heated by $\Delta T=50$ K
- $Y=2.0\times10^{11}$ Pa
- $\alpha=1.2\times10^{-5}$ K⁻¹

**Find:** the stress.

**Solution:**

**Step 1 — Stress that cancels the free expansion.**

$$\frac FA=Y\alpha\Delta T$$

**Step 2 — Substitute.**

$$\frac FA=(2.0\times10^{11}\ \text{Pa})(1.2\times10^{-5}\ \text{K}^{-1})(50\ \text{K})=1.2\times10^{8}\ \text{Pa}=120\ \text{MPa}$$

**Check:** steel yields at about $250$ MPa or more, so this is a large fraction of its elastic limit; real structures need expansion joints. ✓

**Answer:** stress $=120$ MPa.

### Example 4 — Overflowing flask

**Given:**
- Glass flask, $V_0=250$ cm³, $\alpha_g=9\times10^{-6}$ K⁻¹
- Filled to the brim with mercury, $\beta_{\text{Hg}}=1.82\times10^{-4}$ K⁻¹
- Heated by $30$ K

**Find:** the volume of mercury that overflows.

**Solution:**

**Step 1 — Volume expansion coefficient of glass.**

$$\beta_g=3\alpha_g=2.7\times10^{-5}\ \text{K}^{-1}$$

**Step 2 — Overflow.** It is the difference of the two expansions.

$$\Delta V=V_0(\beta_{\text{Hg}}-\beta_g)\Delta T$$

$$\Delta V=(250\ \text{cm}^3)(1.82\times10^{-4}-2.7\times10^{-5})\ \text{K}^{-1}(30\ \text{K})=1.16\ \text{cm}^3$$

**Check:** the mercury expands by $1.37$ cm³ and the flask by $0.20$ cm³; the difference is $1.16$ cm³. ✓

**Answer:** $1.16$ cm³ overflows.

### Example 5 — Clock error

**Given:**
- Brass pendulum clock, $\alpha=19\times10^{-6}$ K⁻¹
- Correct at $20$ °C, moved to $40$ °C

**Find:** the time lost per day.

**Solution:**

**Step 1 — Fractional change in period.** $T\propto\sqrt L$, so the fractional change is half that of the length.

$$\frac{\Delta T_{\text{period}}}{T}=\frac12\alpha\Delta\theta=\frac12(19\times10^{-6})(20)=1.9\times10^{-4}$$

**Step 2 — Loss per day.**

$$(86400\ \text{s})(1.9\times10^{-4})=16.4\ \text{s}$$

**Check:** a longer pendulum has a longer period, so the clock runs slow, as found. ✓

**Answer:** about $16.4$ s lost per day.

### Example 6 — Specific heat of a metal

**Given:**
- $0.150$ kg of metal at $100$ °C
- Dropped into $0.200$ kg of water at $20$ °C (insulated container, ignore the container)
- Final temperature $25$ °C

**Find:** $c_{\text{metal}}$.

**Solution:**

**Step 1 — Heat lost = heat gained.**

$$m_mc_m(100-25)=m_wc_w(25-20)$$

**Step 2 — Solve for $c_m$.**

$$c_m=\frac{(0.200\ \text{kg})(4186\ \text{J/(kg·K)})(5\ \text{K})}{(0.150\ \text{kg})(75\ \text{K})}=372\ \text{J/(kg·K)}$$

**Check:** this is close to copper (385 J/(kg·K)), so it is plausible. ✓

**Answer:** $c_{\text{metal}}=372$ J/(kg·K).

### Example 7 — Ice to steam

**Given:**
- $m=0.100$ kg of ice at $-10$ °C
- Converted to steam at $100$ °C

**Find:** the heat required.

**Solution:**

**Step 1 — Warm the ice to 0 °C.**

$$Q_1=mc_{\text{ice}}\Delta T=(0.100)(2090)(10)=2090\ \text{J}$$

**Step 2 — Melt the ice.**

$$Q_2=mL_f=(0.100)(3.34\times10^5)=33\,400\ \text{J}$$

**Step 3 — Warm the water to 100 °C.**

$$Q_3=mc_w\Delta T=(0.100)(4186)(100)=41\,860\ \text{J}$$

**Step 4 — Vaporise the water.**

$$Q_4=mL_v=(0.100)(2.26\times10^6)=226\,000\ \text{J}$$

**Step 5 — Total.**

$$Q=Q_1+Q_2+Q_3+Q_4=3.03\times10^5\ \text{J}$$

**Check:** about three-quarters of the total is the vaporisation step, consistent with the heating curve. ✓

**Answer:** $Q=3.03\times10^5$ J.

### Example 8 — Ice that only partly melts?

**Given:**
- $0.050$ kg of ice at $0$ °C
- Added to $0.300$ kg of water at $25$ °C (no losses)

**Find:** the final state.

**Solution:**

**Step 1 — Heat released as the water cools to 0 °C.**

$$Q_{\text{avail}}=0.300\times4186\times25=31\,395\ \text{J}$$

**Step 2 — Heat needed to melt all the ice.**

$$Q_{\text{melt}}=0.050\times3.34\times10^5=16\,700\ \text{J}$$

**Step 3 — Compare.** The water has enough heat, so all the ice melts and the final temperature is above $0$ °C. The remaining heat is

$$31\,395-16\,700=14\,695\ \text{J}$$

**Step 4 — Warm all $0.350$ kg of water.**

$$T_f=\frac{14\,695\ \text{J}}{(0.350\ \text{kg})(4186\ \text{J/(kg·K)})}=10.0\ ^\circ\text{C}$$

**Check:** direct energy balance.

$$\text{Lost}=0.3(4186)(25-10)=18\,837\ \text{J}$$

$$\text{Gained}=16\,700+0.05(4186)(10)=18\,793\ \text{J}\ ✓\ \text{(rounding)}$$

**Answer:** all the ice melts; $T_f=10.0$ °C.

### Example 9 — Composite wall

**Given:**
- Brick: $k_1=0.80$ W/(m·K), $L_1=0.20$ m
- Foam: $k_2=0.040$ W/(m·K), $L_2=0.10$ m
- Area $A=10$ m²
- Inside $20$ K warmer than outside

**Find:** the heat loss and the temperature drop across the brick.

**Solution:**

**Step 1 — Thermal resistance of each layer.**

$$R_1=\frac{L_1}{k_1A}=\frac{0.20}{0.80\times10}=0.025\ \text{K/W}$$

$$R_2=\frac{L_2}{k_2A}=\frac{0.10}{0.040\times10}=0.25\ \text{K/W}$$

**Step 2 — Heat flow.** Resistances in series add.

$$H=\frac{\Delta T}{R_1+R_2}=\frac{20\ \text{K}}{0.275\ \text{K/W}}=72.7\ \text{W}$$

**Step 3 — Temperature drop across the brick.**

$$\Delta T_{\text{brick}}=HR_1=1.8\ \text{K}$$

**Check:** the foam, with ten times the resistance, takes $18.2$ K of the $20$ K drop. ✓

**Answer:** $H=72.7$ W, $\Delta T_{\text{brick}}=1.8$ K.

### Example 10 — Temperature of the Sun

**Given:**
- Luminosity $P=3.85\times10^{26}$ W
- Radius $R=6.96\times10^8$ m
- Treat the Sun as a blackbody

**Find:** the surface temperature and peak wavelength.

**Solution:**

**Step 1 — Stefan–Boltzmann law.**

$$P=4\pi R^2\sigma T^4\quad\Rightarrow\quad T=\left(\frac{P}{4\pi R^2\sigma}\right)^{1/4}$$

**Step 2 — Substitute.**

$$T=\left(\frac{3.85\times10^{26}}{4\pi(6.96\times10^8)^2(5.67\times10^{-8})}\right)^{1/4}\ \text{K}=5.78\times10^3\ \text{K}$$

**Step 3 — Wien's law.**

$$\lambda_{\max}=\frac{2.898\times10^{-3}\ \text{m·K}}{5.78\times10^3\ \text{K}}=5.0\times10^{-7}\ \text{m}=500\ \text{nm}$$

**Check:** this agrees with the Sun's peak in the visible green region. ✓

**Answer:** $T=5.78\times10^3$ K, $\lambda_{\max}=500$ nm.

### Example 11 — Cooling coffee

**Given:**
- Coffee cools from $90$ °C to $70$ °C in $5.0$ min
- Room temperature $T_s=20$ °C

**Find:** the time to reach $50$ °C (measured from the start).

**Solution:**

**Step 1 — Newton's law of cooling.**

$$T-T_s=(T_0-T_s)e^{-kt}$$

**Step 2 — Find $k$ from the first interval.**

$$\frac{50}{70}=e^{-5k}\quad\Rightarrow\quad k=\frac{\ln1.4}{5.0\ \text{min}}=0.0673\ \text{min}^{-1}$$

**Step 3 — Time to reach $50$ °C.**

$$\frac{30}{70}=e^{-kt}$$

$$t=\frac{\ln(70/30)}{0.0673}=12.6\ \text{min}$$

**Check:** the second $20$ K drop (70 to 50 °C) takes $7.6$ min, longer than the first (5 min), because cooling slows as the temperature difference decreases. ✓

**Answer:** $t=12.6$ min.

### Example 12 — Calculus: pipe insulation

**Given:**
- Steam pipe of outer radius $a=1.0$ cm, insulated ($k=0.040$ W/(m·K)) to outer radius $b=3.0$ cm
- Pipe surface at $100$ °C, outer surface at $40$ °C
- Length $\ell=10$ m

**Find:** the heat loss.

**Solution:**

**Step 1 — Radial conduction through a cylindrical shell.**

$$H=\frac{2\pi k\ell\,\Delta T}{\ln(b/a)}$$

**Step 2 — Substitute.**

$$H=\frac{2\pi(0.040)(10)(60)}{\ln3}\ \text{W}=137\ \text{W}$$

**Check:** compare with a flat slab of the same thickness $2$ cm and area $2\pi(0.02)(10)$.

$$H=\frac{0.04(1.26)(60)}{0.02}=151\ \text{W}$$

This is close to the cylinder result, as expected when $b/a$ is not large. ✓

**Answer:** $H=137$ W.

---

## Common Mistakes
- Using °C in the Stefan–Boltzmann law or in $\lambda_{\max}T=b$; use kelvin.
- Confusing temperature with heat, or saying a body "contains heat".
- Applying $Q=mc\Delta T$ across a phase change; each stage needs its own term, with $mL$ at constant temperature.
- Assuming ice always melts completely, or that the final temperature is above $0$ °C, without checking the energy budget.
- Using $\Delta V=3\alpha V_0\Delta T$ for a *liquid* with a solid's $\alpha$; use $\beta$ and subtract the container's expansion.
- Forgetting that a hole expands, or that the area coefficient is $2\alpha$ (not $\alpha^2$).
- Treating thermal resistances in parallel as if they added directly; conductances (reciprocals) add.
- In calorimetry, forgetting the container's heat capacity or getting signs wrong. Set $\Delta T=T_f-T_i$ for every body and sum to zero.
- Applying Newton's law with total temperature $T$ instead of $T-T_s$.
- Using Newton's law of cooling when the temperature difference is large and radiation dominates.

---

## Practice Sets
Use $c_w=4186$ J/(kg·K), $L_f=3.34\times10^5$ J/kg, $L_v=2.26\times10^6$ J/kg, $c_{\text{ice}}=2090$ J/(kg·K), $\sigma=5.67\times10^{-8}$ W/(m²·K⁴), $b=2.898\times10^{-3}$ m·K unless stated.

### Level A — Basic
1. Convert $300$ K to °C and °F.
2. At what temperature do the Celsius and Fahrenheit readings coincide?
3. A steel bridge span is $100$ m long. By how much does it lengthen for a rise of $35$ K? ($\alpha=1.2\times10^{-5}$ K⁻¹)
4. A copper sheet $0.50$ m by $0.40$ m is heated by $80$ K. Find the increase in area. ($\alpha=1.7\times10^{-5}$ K⁻¹)
5. How much heat is needed to heat $2.0$ kg of water from $20$ °C to $80$ °C?
6. How much heat is needed to melt $0.50$ kg of ice at $0$ °C?
7. How much heat is released when $0.20$ kg of steam condenses to water at $100$ °C?
8. A $1.0$ kW heater warms $1.5$ kg of water from $20$ °C to $100$ °C. How long does it take (no losses)?
9. A wall of conductivity $0.80$ W/(m·K), area $12$ m² and thickness $0.25$ m has a $15$ K temperature difference across it. Find the heat flow.
10. What power does a blackbody of area $1.0$ m² radiate at $500$ K?
11. A star's spectrum peaks at $580$ nm. Find its surface temperature.
12. An object's temperature excess over its surroundings halves in $10$ min. Find the cooling constant $k$ in Newton's law.

### Level B — Standard
1. A brass pendulum clock ($\alpha=19\times10^{-6}$ K⁻¹) runs correctly at $20$ °C. How many seconds per day does it lose at $35$ °C?
2. A steel rod ($Y=2.0\times10^{11}$ Pa, $\alpha=1.2\times10^{-5}$ K⁻¹) is clamped at both ends and heated by $40$ K. Find the stress and, for $A=2.0$ cm², the force on the clamps.
3. Rails of length $12$ m are laid at $10$ °C and may reach $45$ °C. What gap is needed between them? ($\alpha=1.2\times10^{-5}$ K⁻¹)
4. $0.30$ kg of unknown metal at $95$ °C is dropped into $0.25$ kg of water at $20$ °C in an aluminium calorimeter cup of mass $0.10$ kg ($c=900$ J/(kg·K)). The final temperature is $30$ °C. Find $c$ of the metal.
5. $30$ g of ice at $-10$ °C is dropped into $0.25$ kg of water at $30$ °C. Find the final temperature.
6. $10$ g of steam at $100$ °C is bubbled into $0.20$ kg of water at $15$ °C. Find the final temperature.
7. A copper rod ($k=385$ W/(m·K)) and a steel rod ($k=50$ W/(m·K)), each $0.50$ m long with cross-section $2.0\times10^{-4}$ m², are joined end to end. The free ends are held at $100$ °C (copper) and $0$ °C (steel). Find the heat flow and the junction temperature.
8. A wall of $8.0$ m² (brick-like, $k=0.50$ W/(m·K), thickness $0.20$ m) contains a single-glazed window of $2.0$ m² ($k=0.80$ W/(m·K), thickness $5.0$ mm). The inside is $20$ K warmer than the outside. Find the total heat loss.
9. A person with skin area $1.8$ m², emissivity $0.97$ and skin temperature $33$ °C stands in a room at $20$ °C. Find the net radiated power.
10. Find the wavelength at which the Earth's surface ($288$ K) radiates most strongly.
11. Tea at $80$ °C cools to $60$ °C in $6.0$ min in a $20$ °C room. How long from the start until it reaches $40$ °C?
12. A $50$ L steel fuel tank is filled with gasoline ($\beta=9.5\times10^{-4}$ K⁻¹) at $10$ °C and left in the sun until it reaches $30$ °C. Ignoring the tank's expansion, how much gasoline overflows?

### Level C — Challenge
1. Two rods, one of steel ($\alpha=12\times10^{-6}$ K⁻¹) and one of brass ($\alpha=19\times10^{-6}$ K⁻¹), are arranged so that the *difference* of their lengths is a constant $0.10$ m at all temperatures. Find their lengths at the starting temperature.
2. The molar heat capacity of a crystal at low temperature is $C_m=aT^3$ with $a=2.0\times10^{-5}$ J/(mol·K⁴). Find the heat needed to warm $1.0$ mol from $2.0$ K to $10.0$ K.
3. A solid sphere of radius $R$, density $\rho$ and specific heat $c$, with emissivity $\varepsilon$, is at initial temperature $T_0$ in empty space (surroundings at 0 K). Find $T(t)$ and the time to cool to $T_0/2$. Evaluate for copper ($\rho=8960$ kg/m³, $c=385$ J/(kg·K)), $R=1.0$ cm, $\varepsilon=1$, $T_0=1000$ K.
4. A pipe carries steam at $150$ °C; it has outer radius $2.5$ cm and is wrapped in insulation of $k=0.050$ W/(m·K) out to radius $7.5$ cm; the outer surface is at $30$ °C. Find the heat loss over $20$ m, and the radius at which the temperature is $90$ °C.
5. Ice grows on a still lake whose air temperature is $-10$ °C and whose water is at $0$ °C. Let the ice thickness be $y$. Show that $y^2=2k\Delta Tt/(\rho_iL_f)$ and find the time to freeze $10$ cm. ($k=2.2$ W/(m·K), $\rho_i=917$ kg/m³; ignore the heat capacity of the ice and the air resistance.)
6. For a planet with albedo $A$, an atmosphere is modelled as a single thin layer that is transparent to sunlight and perfectly absorbing to infrared, and re-radiates equally up and down. Show that the surface temperature is $2^{1/4}$ times the no-atmosphere value, and evaluate it for the Earth ($255$ K without an atmosphere).
7. A rod of length $L$ and area $A$ has conductivity $k=k_0(1+bT)$ ($T$ in °C). Its ends are held at $T_1$ and $T_2$. Show that in steady state $H=\dfrac{k_0A}{L}\left[(T_1-T_2)+\dfrac b2(T_1^2-T_2^2)\right]$, and evaluate it for $k_0=50$ W/(m·K), $b=0.0020$ °C⁻¹, $A=1.0\times10^{-4}$ m², $L=0.50$ m, $T_1=100$ °C, $T_2=0$ °C.
8. Two identical blocks, each of heat capacity $C=500$ J/K, are connected by a thermal link of resistance $R=2.0$ K/W; the rest of the world is insulated away. Show that their temperature difference decays exponentially with time constant $\tau=RC/2$, and find the time for the difference to fall to $10\%$ of its initial value.

---

## Chapter Summary
- Temperature determines the direction of heat flow (zeroth law). $T(\text{K})=T(^\circ\text{C})+273.15$.
- Thermal expansion: $\Delta L=\alpha L_0\Delta T$, $\Delta A=2\alpha A_0\Delta T$, $\Delta V=\beta V_0\Delta T$ with $\beta=3\alpha$. Constrained expansion causes stress $Y\alpha\Delta T$.
- Heat is energy in transit: $Q=mc\Delta T$, $Q=mL$ for phase change at constant temperature.
- Calorimetry: heat lost equals heat gained; check phase changes before choosing the final state.
- Conduction: $H=kA\Delta T/L$, $R=L/kA$; series add resistances, parallel add conductances; cylinder $H=2\pi k\ell\Delta T/\ln(b/a)$.
- Convection moves energy with the fluid; $H=hA\Delta T$ is an empirical model.
- Radiation: $P=\varepsilon\sigma AT^4$, $P_{\text{net}}=\varepsilon\sigma A(T^4-T_s^4)$, $\lambda_{\max}T=2.898\times10^{-3}$ m·K.
- Newton's law of cooling: $T=T_s+(T_0-T_s)e^{-kt}$.

---

## Formula Sheet
| Quantity | Formula | Symbols |
|---|---|---|
| Fahrenheit/Celsius | $T_F=\tfrac95T_C+32$ | |
| Kelvin | $T=T_C+273.15$ | |
| Gas thermometer | $T=273.16\,p/p_{\text{tp}}$ | constant volume |
| Linear expansion | $\Delta L=\alpha L_0\Delta T$ | $\alpha$ (K⁻¹) |
| Area expansion | $\Delta A=2\alpha A_0\Delta T$ | |
| Volume expansion | $\Delta V=\beta V_0\Delta T$, $\beta=3\alpha$ | |
| Thermal stress | $F/A=Y\alpha\Delta T$ | $Y$ Young's modulus |
| Heat | $Q=mc\Delta T$, $Q=nC_m\Delta T$ | $c$ specific heat |
| Variable $c$ | $Q=m\int c\,dT$ | |
| Latent heat | $Q=mL$ | $L_f$, $L_v$ |
| Calorimetry | $\sum Q=0$ | |
| Conduction | $H=kA(T_h-T_c)/L$ | $k$ conductivity |
| Thermal resistance | $R=L/(kA)$; series $\sum R$; parallel $\sum1/R$ | |
| Cylinder | $H=2\pi k\ell(T_a-T_b)/\ln(b/a)$ | $a,b$ radii |
| Convection | $H=hA(T_s-T_f)$ | $h$ coefficient |
| Stefan–Boltzmann | $P=\varepsilon\sigma AT^4$ | $\sigma=5.67\times10^{-8}$ |
| Net radiation | $P=\varepsilon\sigma A(T^4-T_s^4)$ | |
| Wien | $\lambda_{\max}T=2.898\times10^{-3}$ m·K | |
| Newton's cooling | $T=T_s+(T_0-T_s)e^{-kt}$, $k=hA/(mc)$ | $\tau=1/k$ |
| Planet equilibrium | $T=[(1-A)S/4\sigma]^{1/4}$ | $A$ albedo, $S$ solar constant |

---

## Answer Key

### Level A
1. $26.9$ °C; $80.3$ °F.
2. $-40$ (both scales).
3. $\Delta L=(1.2\times10^{-5})(100)(35)=0.042$ m $=4.2$ cm.
4. $\Delta A=2\alpha A_0\Delta T=2(1.7\times10^{-5})(0.20)(80)=5.4\times10^{-4}$ m².
5. $Q=2.0\times4186\times60=5.02\times10^5$ J.
6. $1.67\times10^5$ J.
7. $4.52\times10^5$ J.
8. $t=1.5\times4186\times80/1000=502$ s (about 8.4 min).
9. $H=(0.80)(12)(15)/0.25=576$ W.
10. $P=(5.67\times10^{-8})(500)^4=3.54\times10^3$ W.
11. $T=2.898\times10^{-3}/580\times10^{-9}=5.0\times10^3$ K.
12. $k=\ln2/10=0.069$ min⁻¹.

### Level B
1. $\tfrac12(19\times10^{-6})(15)(86400)=12.3$ s lost per day.
2. $\sigma=9.6\times10^7$ Pa (96 MPa); $F=1.92\times10^4$ N.
3. $\Delta L=(1.2\times10^{-5})(12)(35)=5.0$ mm.
4. $c=\dfrac{(0.25\times4186+0.10\times900)(10)}{0.30\times65}=583$ J/(kg·K).
5. Heat released by the water cooling to $0$ °C: $31\,395$ J; ice needs $627+10\,020$ J; remainder warms $0.28$ kg: $T_f=17.7$ °C.
6. $22\,600+41.86(100-T)=837.2(T-15)\Rightarrow T=44.8$ °C.
7. $R_{Cu}=6.49$ K/W, $R_{St}=50.0$ K/W; $H=100/56.5=1.77$ W; $T_{\text{junction}}=88.5$ °C.
8. Parallel: $H=20(0.50\times8.0/0.20+0.80\times2.0/0.005)=20(20+320)=6.8$ kW.
9. $P=0.97(5.67\times10^{-8})(1.8)(306.15^4-293.15^4)=139$ W.
10. $\lambda=2.898\times10^{-3}/288=10.1\ \mu$m.
11. $k=\ln(60/40)/6=0.0676$ min⁻¹; $t=\ln(60/20)/k=16.3$ min.
12. $\Delta V=50(9.5\times10^{-4})(20)=0.95$ L.

### Level C
- **C1.** $L_b=0.171$ m (brass, shorter), $L_s=0.271$ m (steel)
  - Equal expansions: $L_s\alpha_s=L_b\alpha_b$
  - Constant difference: $L_s-L_b=0.10$ m
  - $L_b=0.10\times12/7=0.171$ m, so $L_s=0.271$ m
- **C2.** $Q=0.050$ J
  - $Q=\int C_m\,dT=\tfrac a4(T_2^4-T_1^4)$
  - $Q=5.0\times10^{-6}(10\,000-16)=0.050$ J
- **C3.** $t=473$ s
  - $mc\,dT/dt=-\varepsilon\sigma4\pi R^2T^4$ with $m=\tfrac43\pi R^3\rho$
  - $dT/dt=-\dfrac{3\varepsilon\sigma}{\rho cR}T^4$
  - Integrate: $T^{-3}-T_0^{-3}=\dfrac{9\varepsilon\sigma t}{\rho cR}$
  - At $T_0/2$: $t=\dfrac{7\rho cR}{9\varepsilon\sigma T_0^3}=473$ s
- **C4.** $H=686$ W; $T=90$ °C at $r=4.3$ cm
  - $H=2\pi k\ell\Delta T/\ln(b/a)=2\pi(0.050)(20)(120)/\ln3=686$ W
  - $T(r)=T_a-\dfrac{T_a-T_b}{\ln(b/a)}\ln(r/a)$
  - $T=90$ when $\ln(r/a)=\tfrac12\ln3$, i.e. $r=a\sqrt3=4.3$ cm
- **C5.** $t\approx6.96\times10^4$ s $\approx19.3$ h
  - Heat conducted through the ice freezes water: $\rho_iL_f\,dy/dt=k\Delta T/y$
  - Integrate $y\,dy$: $y^2=2k\Delta Tt/(\rho_iL_f)=1.44\times10^{-7}t$ (m²/s)
  - $y=0.10$ m gives $t=6.96\times10^4$ s
- **C6.** $T_s=2^{1/4}T_e=303$ K
  - No atmosphere: $\sigma T_e^4=$ absorbed flux
  - Layer balance: $2\sigma T_a^4=\sigma T_s^4$
  - Top-of-atmosphere balance: $\sigma T_a^4=\sigma T_e^4$
  - So $T_s^4=2T_e^4$
- **C7.** $H=1.10$ W
  - $H$ is constant: $H=-k_0A(1+bT)\,dT/dx$
  - Integrate $x$ from $0$ to $L$: $HL=k_0A[(T_1-T_2)+\tfrac b2(T_1^2-T_2^2)]$
  - Value: $0.010\times110=1.10$ W
- **C8.** $\tau=RC/2=500$ s; $t=1.15\times10^3$ s (about 19 min)
  - $C\dot T_1=-(T_1-T_2)/R$ and $C\dot T_2=+(T_1-T_2)/R$
  - So $\dot{(\Delta T)}=-2\Delta T/(RC)$
  - $t=\tau\ln10=1.15\times10^3$ s
