# Chapter 18 — Kinetic Theory of Gases
*Grade 11*

## Learning Goals
By the end of this chapter you will be able to:
- State and use Boyle's, Charles's, Gay-Lussac's and Avogadro's laws, and combine them into the ideal gas equation $pV=nRT=Nk_BT$.
- Derive the pressure of an ideal gas from molecular collisions with the walls and obtain $p=\tfrac13\rho\langle v^2\rangle$.
- Interpret temperature as a measure of the average translational kinetic energy, and compute rms speeds and internal energy.
- State the equipartition theorem, count degrees of freedom, and obtain $C_v$, $C_p$ and $\gamma$ for monatomic, diatomic and polyatomic gases; explain why some degrees of freedom are "frozen out".
- Derive $C_p-C_v=R$ and find the fraction of heat converted to work in isobaric heating.
- Calculate the mean free path and collision frequency of molecules.
- Use the Maxwell speed distribution: find $v_p$, $\bar v$ and $v_{\text{rms}}$ with the Gaussian-type integrals, and compute fractions of molecules in a speed range.
- Explain effusion, diffusion, Dalton's law, and how the speed distribution controls atmospheres and evaporation.
- Describe the limits of the ideal gas model and use the van der Waals equation.

## Key Terms
**ideal gas**, **Boyle's law**, **Charles's law**, **mole**, **Avogadro's number**, **Boltzmann constant**, **universal gas constant**, **kinetic theory**, **rms speed**, **equipartition theorem**, **degrees of freedom**, **molar heat capacity $C_v$, $C_p$**, **adiabatic index $\gamma$**, **mean free path**, **Maxwell speed distribution**, **most probable speed**, **effusion**, **Dalton's law**, **van der Waals equation**, **critical point**, **compressibility factor**.

---

## 18.1 The Ideal Gas Laws
### Experimental laws
For a fixed mass of gas at low density, three empirical relations were found between pressure $p$, volume $V$ and absolute temperature $T$:

- **Boyle's law** (1662): at constant $T$, $pV=\text{constant}$.
- **Charles's law**: at constant $p$, $V\propto T$ (volume extrapolates to zero at $-273.15$ °C).
- **Gay-Lussac's law**: at constant $V$, $p\propto T$.

Combining these gives $pV/T=\text{constant}$ for a fixed amount of gas. **Avogadro's law** (1811) adds that equal volumes of different gases at the same $p$ and $T$ contain equal numbers of molecules. So the constant must be proportional to the number of molecules $N$:
$$pV=Nk_BT=nRT,$$
where $n=N/N_A$ is the number of moles, $N_A=6.022\times10^{23}$ mol⁻¹ is Avogadro's number, $R=N_Ak_B=8.314$ J/(mol·K) is the universal gas constant and $k_B=1.381\times10^{-23}$ J/K is the Boltzmann constant.

![Pressure on the walls arising from molecular impacts](assets/ch018-box.svg)

**Useful forms.**
- With density $\rho=nM/V$ ($M$ the molar mass): $p=\dfrac{\rho RT}{M}$.
- With number density $n_V=N/V$: $p=n_Vk_BT$.
- At $0$ °C and $1$ atm ($101\,325$ Pa), one mole occupies $22.4$ L (22.41 L).
- Any two states of the same sample: $\dfrac{p_1V_1}{T_1}=\dfrac{p_2V_2}{T_2}$ (with $T$ in kelvin).

**What "ideal" means.** The model treats molecules as point particles with no intermolecular forces except brief elastic collisions. Real gases behave ideally when they are dilute (molecules far apart compared with their size) and hot (kinetic energy large compared with attractive energies). Dry air at room conditions is ideal to within about 0.1%.

---

## 18.2 Kinetic Theory: Where Does Pressure Come From?
**Assumptions.**
1. A gas consists of a very large number $N$ of identical molecules of mass $m$ in random motion.
2. The molecules are tiny compared with their separation, and exert no forces on each other except during elastic collisions.
3. Collisions with the walls are elastic.
4. The motion is isotropic: no direction is preferred.

### Derivation of the pressure
Consider a cube of side $L$ (the shape of the container does not matter in the end) with $N$ molecules. Pick one molecule with velocity $(v_x,v_y,v_z)$. When it strikes the wall perpendicular to $x$, its $x$-component reverses and the others are unchanged, so the momentum it delivers to the wall is
$$\Delta p_x=m v_x-(-mv_x)=2mv_x.$$
It then crosses the box and returns to the same wall after $\Delta t=2L/v_x$ (ignoring collisions with other molecules, which change nothing on average, since they only exchange velocities). The average force on that wall from this molecule is
$$F_1=\frac{\Delta p_x}{\Delta t}=\frac{2mv_x}{2L/v_x}=\frac{mv_x^2}{L}.$$
Summing over all $N$ molecules, with $\langle v_x^2\rangle$ the mean of $v_x^2$:
$$F=\frac mL\sum_iv_{ix}^2=\frac{Nm}{L}\langle v_x^2\rangle.$$
The pressure is force per area $L^2$:
$$p=\frac{F}{L^2}=\frac{Nm\langle v_x^2\rangle}{L^3}=\frac{N}{V}m\langle v_x^2\rangle.$$
Since the motion is isotropic, $\langle v_x^2\rangle=\langle v_y^2\rangle=\langle v_z^2\rangle$, and $v^2=v_x^2+v_y^2+v_z^2$ gives $\langle v_x^2\rangle=\tfrac13\langle v^2\rangle$. Therefore
$$\boxed{p=\frac13\frac NVm\langle v^2\rangle=\frac13\rho\langle v^2\rangle=\frac23\frac NV\left\langle\tfrac12mv^2\right\rangle}$$
The pressure is two-thirds of the translational kinetic energy per unit volume. *Why it works:* pressure is the steady average of enormous numbers of tiny impulses.

### Temperature and molecular kinetic energy
Comparing with $pV=Nk_BT$:
$$\frac23N\left\langle\tfrac12mv^2\right\rangle=Nk_BT\quad\Longrightarrow\quad\boxed{\left\langle\tfrac12mv^2\right\rangle=\tfrac32k_BT}$$
This is the molecular meaning of temperature: *absolute temperature is proportional to the average translational kinetic energy of a molecule.* Temperature is independent of the type of gas. Two gases at the same $T$ have the same mean kinetic energy per molecule; the lighter molecule is faster.

The **rms speed** is
$$v_{\text{rms}}=\sqrt{\langle v^2\rangle}=\sqrt{\frac{3k_BT}{m}}=\sqrt{\frac{3RT}{M}}.$$
(Dividing the molar quantities by $N_A$: $m=M/N_A$.) At $T=300$ K, $v_{\text{rms}}$ is $517$ m/s for N₂ and $1934$ m/s for H₂. This is the same order as the speed of sound, $v=\sqrt{\gamma RT/M}$, which is expected since sound is carried by molecular motion ($v/v_{\text{rms}}=\sqrt{\gamma/3}$).

### Internal energy of a monatomic gas
For a monatomic gas the only energy is translational, so the internal energy of $n$ moles is
$$U=N\cdot\tfrac32k_BT=\tfrac32nRT.$$
It depends only on temperature, not on volume: no intermolecular potential energy exists in the ideal model.

### Dalton's law of partial pressures
In a mixture of ideal gases the molecules of each species act independently, so each gas exerts the pressure it would exert alone in the whole volume. The total pressure is the sum of the partial pressures: $p=\sum n_iRT/V$.

### Diffusion and effusion
Molecules spread through each other (**diffusion**) and escape through a tiny hole (**effusion**). In effusion the rate of escape per unit hole area is $\tfrac14n_V\bar v$ (see Level C problem 3), and since $\bar v\propto1/\sqrt m$, the rates for two gases at the same $T$ and $p$ are in the ratio $\sqrt{M_2/M_1}$ (**Graham's law**). Hydrogen effuses four times faster than oxygen. This was used to enrich $^{235}$U (as UF₆) in the Manhattan Project.

---

## 18.3 Equipartition and Heat Capacities
### Degrees of freedom
A *degree of freedom* is an independent way a molecule can store energy (an independent coordinate or velocity component that appears quadratically in the energy).

- A **monatomic** atom has $3$ translational degrees of freedom.
- A **diatomic** molecule (dumbbell) has $3$ translational and $2$ rotational (rotation about the axis joining the atoms has negligible moment of inertia and is not excited at ordinary temperatures). At high temperature it also has vibration: one vibrational mode stores *both* kinetic and potential energy and so counts as $2$.
- A non-linear polyatomic molecule has $3$ translational and $3$ rotational.

**Equipartition theorem.** In thermal equilibrium at temperature $T$, every independent quadratic term in the energy of a molecule (each degree of freedom) has the average energy $\tfrac12k_BT$. For translation this follows from $\langle\tfrac12mv_x^2\rangle=\tfrac12k_BT$ derived above and its generalisation by statistical mechanics: collisions share energy equally among all modes.

For $f$ active degrees of freedom:
$$U=\frac f2nRT,\qquad C_v=\frac1n\left(\frac{dU}{dT}\right)_V=\frac f2R.$$

### $C_p$ and the Mayer relation
Heating a gas at constant volume does no work: $Q_V=\Delta U=nC_v\Delta T$. At constant pressure the gas also does work $W=p\Delta V=nR\Delta T$ by expanding. By the first law ([Chapter 19](../grade-11/019-thermodynamics.md)):
$$Q_p=\Delta U+W=nC_v\Delta T+nR\Delta T\equiv nC_p\Delta T,$$
$$\boxed{C_p-C_v=R}$$
($\Delta U=nC_v\Delta T$ for an ideal gas in *any* process, because $U$ depends only on $T$.) The adiabatic index is
$$\gamma=\frac{C_p}{C_v}=\frac{f+2}{f}.$$
Of the heat supplied at constant pressure, the fraction converted to work is $W/Q_p=R/C_p=2/(f+2)$: $40\%$ for a monatomic gas, $28.6\%$ for a diatomic gas.

| Gas type | $f$ | $C_v$ | $C_p$ | $\gamma$ |
|---|---|---|---|---|
| Monatomic (He, Ar) | 3 | $\tfrac32R=12.5$ | $\tfrac52R=20.8$ | $5/3=1.67$ |
| Diatomic (N₂, O₂, H₂), moderate $T$ | 5 | $\tfrac52R=20.8$ | $\tfrac72R=29.1$ | $7/5=1.40$ |
| Diatomic, vibrations excited | 7 | $\tfrac72R$ | $\tfrac92R$ | $9/7=1.29$ |
| Polyatomic non-linear (CH₄, H₂O) | 6 | $3R=24.9$ | $4R$ | $4/3=1.33$ |

(Values in J/(mol·K).) Measured values for noble gases agree extremely well. For diatomic gases the experiment gives 5 at room temperature, not 7, and the heat capacity of H₂ rises from $\tfrac32R$ at very low $T$ to $\tfrac52R$ near 100–200 K and $\tfrac72R$ above about 2000 K.

![Molar heat capacity of a diatomic gas](assets/ch018-cv.svg)

**Why degrees of freedom "freeze out".** Classical physics cannot explain this. Rotational and vibrational energies are *quantised*: the smallest step is much larger than $k_BT$ at low temperature, so collisions cannot excite that mode. Vibrational steps are much bigger than rotational steps (the quantum of vibrational energy in N₂ corresponds to about $3400$ K), so rotation switches on at around 100 K and vibration only near 2000 K. This failure of classical physics was a clue leading to quantum mechanics. For solids, $C_m\approx3R$ (three directions of kinetic and potential energy, $f=6$), the Dulong–Petit law ([Chapter 17](../grade-11/017-heat-temperature.md)).

---

## 18.4 Mean Free Path
Molecules in a gas collide repeatedly and travel in zig-zag paths. The **mean free path** $\lambda$ is the average distance between collisions.

**Derivation.** Treat molecules as spheres of diameter $d$. A molecule moving at average relative speed sweeps a cylinder of cross-section $\pi d^2$ (any centre within one diameter $d$ of its path collides). In a time $t$ the molecule travels $\bar vt$ and sweeps a volume $\pi d^2\bar vt$. If the *other* molecules were stationary, the number of collisions would be $n_V\pi d^2\bar vt$, so the free path would be $1/(n_V\pi d^2)$. Because the other molecules also move, the mean *relative* speed is larger than $\bar v$ by a factor $\sqrt2$ (for equal molecules with isotropic velocities), giving
$$\lambda=\frac{1}{\sqrt2\,\pi d^2n_V}=\frac{k_BT}{\sqrt2\,\pi d^2p},\qquad\text{collision frequency }z=\frac{\bar v}{\lambda}.$$

For air at $20$ °C and $1$ atm ($n_V=2.5\times10^{25}$ m⁻³, $d\approx3.7\times10^{-10}$ m): $\lambda\approx66$ nm, about 180 molecular diameters, and $z\approx7\times10^{9}$ s⁻¹. Important consequences:

- $\lambda\propto1/p$ at fixed $T$: at $1$ Pa, $\lambda\approx7$ mm; in a good vacuum the molecules travel to the walls without colliding with each other.
- At fixed $T$, $\lambda$ does not depend on $V$ explicitly, only on $n_V$.
- Mean free path is the key length that determines diffusion, thermal conductivity and viscosity of gases, and whether a fluid description is valid.

---

## 18.5 The Maxwell Speed Distribution
Not all molecules have the same speed; collisions constantly redistribute the energy. James Clerk Maxwell (1860) derived the distribution of speeds.

### Form of the distribution
Maxwell argued that the distributions of the velocity components in the three perpendicular directions must be independent and identical in form, and that the joint probability can depend only on the speed $v$ (isotropy). The only function with both properties is a Gaussian:
$$g(v_x)\propto e^{-mv_x^2/2k_BT},$$
whose width is fixed by $\langle\tfrac12mv_x^2\rangle=\tfrac12k_BT$. The probability that the velocity lies in the element $dv_xdv_ydv_z$ is then the product, and in velocity space the speeds between $v$ and $v+dv$ occupy a spherical shell of volume $4\pi v^2dv$. Hence the distribution of speeds is
$$\boxed{f(v)=4\pi\left(\frac{m}{2\pi k_BT}\right)^{3/2}v^2e^{-mv^2/2k_BT}}$$
with $f(v)\,dv$ the fraction of molecules with speed in $[v,v+dv]$, and $\int_0^\infty f\,dv=1$.

![Maxwell distribution at two temperatures](assets/ch018-maxwell.svg)

The factor $v^2$ makes $f(0)=0$, and the Boltzmann-like exponential factor $e^{-\text{KE}/k_BT}$ makes $f\to0$ at high speed. The distribution is asymmetric with a long tail. Raising $T$ moves the peak to higher speed, lowers it, and broadens the curve (the area stays $1$).

### Gaussian integrals needed
With $a=m/2k_BT$, and integrals from $0$ to $\infty$:
$$\int v^0e^{-av^2}dv=\frac12\sqrt{\frac\pi a},\quad\int v^2e^{-av^2}dv=\frac{\sqrt\pi}{4a^{3/2}},\quad\int v^3e^{-av^2}dv=\frac1{2a^2},\quad\int v^4e^{-av^2}dv=\frac{3\sqrt\pi}{8a^{5/2}}.$$
*Check of normalisation:* $\displaystyle4\pi\frac{a^{3/2}}{\pi^{3/2}}\cdot\frac{\sqrt\pi}{4a^{3/2}}=\frac{\pi\sqrt\pi}{\pi^{3/2}}=1$ ✓ (using $(m/2\pi k_BT)^{3/2}=(a/\pi)^{3/2}$).

### Characteristic speeds
- **Most probable speed** $v_p$: set $df/dv=0$: $2v-2av^3=0\Rightarrow v_p=1/\sqrt a=\sqrt{2k_BT/m}$.
- **Mean speed:** 
$$\bar v=\int_0^\infty vf\,dv=4\pi\left(\frac a\pi\right)^{3/2}\frac{1}{2a^2}=\frac{2}{\sqrt{\pi a}}=\sqrt{\frac{8k_BT}{\pi m}}.$$
- **rms speed:** 
$$\langle v^2\rangle=4\pi\left(\frac a\pi\right)^{3/2}\frac{3\sqrt\pi}{8a^{5/2}}=\frac{3}{2a}=\frac{3k_BT}{m}\ \Rightarrow\ v_{\text{rms}}=\sqrt{\frac{3k_BT}{m}}.$$
(The integral confirms the kinetic-theory result.)

$$v_p:\bar v:v_{\text{rms}}=\sqrt2:\sqrt{8/\pi}:\sqrt3=1:1.128:1.225.$$

For N₂ at 300 K these are $422$, $476$ and $517$ m/s.

### Fractions in a range
The fraction between $v_1$ and $v_2$ is $\int_{v_1}^{v_2}f\,dv$. In terms of $x=v/v_p$, the fraction with speed *below* $v$ is
$$F(x)=\operatorname{erf}(x)-\frac{2}{\sqrt\pi}xe^{-x^2}.$$
Then $F(1)=0.428$ (so $43\%$ of molecules are slower than $v_p$ and $57\%$ are faster), and the fraction faster than $2v_p$ is $1-F(2)=4.6\%$. The fraction faster than $3v_p$ is about $0.04\%$.

### Consequences
- **Evaporation:** only fast molecules in the tail escape the liquid surface, so the remaining liquid cools.
- **Reaction rates** rise steeply with $T$ because the high-energy tail grows rapidly (Arrhenius factor $e^{-E_a/k_BT}$).
- **Planetary atmospheres:** a planet keeps a gas if the escape speed is much greater than $v_{\text{rms}}$. A useful rule is $v_{\text{esc}}\gtrsim6v_{\text{rms}}$ to retain a gas over billions of years. For Earth ($v_{\text{esc}}=11.2$ km/s), H₂ at 300 K has $v_{\text{rms}}=1.9$ km/s (a ratio of 5.8) and escapes, while N₂ and O₂ stay; the Moon ($v_{\text{esc}}=2.4$ km/s) retains no atmosphere.
- **Atmosphere's height profile:** with the Boltzmann factor the density falls as $e^{-Mgh/RT}$ (Level C problem 4).

---

## 18.6 Real Gases: A First Look
Real molecules have finite volume and attract each other. At high pressure or low temperature the ideal gas law fails and eventually every gas liquefies.

### Van der Waals equation
Johannes van der Waals (1873) made two corrections:
1. Molecules occupy volume: the free volume is $V-nb$, where $b$ is about the volume per mole of the molecules.
2. Attraction between molecules reduces the force with which they hit the walls. The reduction is proportional to the number of pairs per unit volume, $\propto(n/V)^2$.

$$\boxed{\left(p+\frac{an^2}{V^2}\right)(V-nb)=nRT}$$

For CO₂: $a=0.364$ Pa·m⁶/mol², $b=4.27\times10^{-5}$ m³/mol.

![Isotherms of a van der Waals gas](assets/ch018-vdw.svg)

### Critical point
Above a critical temperature $T_c$, a gas cannot be liquefied by pressure alone; at $T=T_c$ the isotherm has an inflection point with horizontal tangent. Setting $\partial p/\partial V=0$ and $\partial^2p/\partial V^2=0$ gives
$$V_c=3nb,\qquad p_c=\frac{a}{27b^2},\qquad T_c=\frac{8a}{27Rb}.$$
Below $T_c$ the isotherm has a region of liquid–vapour coexistence at constant pressure (the vapour pressure).

### Compressibility factor
$Z=\dfrac{pV}{nRT}$ equals $1$ for an ideal gas. Attraction makes $Z<1$ at moderate pressure; at high pressure the finite molecular volume wins and $Z>1$. At the **Boyle temperature** $T_B=a/(Rb)$ the two effects cancel at low pressure and the gas behaves ideally over a wide range.

---

## Worked Examples

### Example 1 — Ideal gas law

**Given:**
- $V=2.0$ L $=2.0\times10^{-3}$ m³
- $p=1.0$ atm $=1.013\times10^5$ Pa
- $T=300$ K

**Find:** the number of moles and molecules.

**Solution:**

**Step 1 — Moles from the ideal gas law.**

$$n=\frac{pV}{RT}=\frac{(1.013\times10^5\ \text{Pa})(2.0\times10^{-3}\ \text{m}^3)}{(8.314\ \text{J/(mol·K)})(300\ \text{K})}=0.0812\ \text{mol}$$

**Step 2 — Number of molecules.**

$$N=nN_A=(0.0812)(6.022\times10^{23})=4.89\times10^{22}$$

**Check:** one mole at $300$ K and $1$ atm would occupy $24.6$ L, and $2.0/24.6=0.0813$. ✓

**Answer:** $n=0.0812$ mol, $N=4.89\times10^{22}$.

### Example 2 — Changing state

**Given:**
- Initial: $p_1=1.0$ atm, $V_1=2.0$ L, $T_1=300$ K
- Final: $V_2=0.50$ L, $T_2=400$ K

**Find:** the final pressure.

**Solution:**

**Step 1 — Combined gas law.** The amount of gas is fixed.

$$\frac{p_1V_1}{T_1}=\frac{p_2V_2}{T_2}$$

**Step 2 — Solve for $p_2$.**

$$p_2=p_1\frac{V_1}{V_2}\frac{T_2}{T_1}=(1.0\ \text{atm})\frac{2.0}{0.50}\frac{400}{300}=5.33\ \text{atm}=5.4\times10^5\ \text{Pa}$$

**Check:** compressing by a factor of 4 alone gives 4 atm; heating raises it by a further factor $4/3$. ✓

**Answer:** $p_2=5.33$ atm $=5.4\times10^5$ Pa.

### Example 3 — rms speeds

**Given:**
- N₂: $M=0.028$ kg/mol
- O₂: $M=0.032$ kg/mol
- $T=300$ K

**Find:** $v_{\text{rms}}$ for each gas and their ratio.

**Solution:**

**Step 1 — rms speed of N₂.**

$$v_{\text{rms}}=\sqrt{\frac{3RT}{M}}=\sqrt{\frac{3(8.314)(300)}{0.028}}=517\ \text{m/s}$$

**Step 2 — rms speed of O₂.**

$$v_{\text{rms}}=\sqrt{\frac{3(8.314)(300)}{0.032}}=484\ \text{m/s}$$

**Step 3 — Ratio.**

$$\frac{v_{\text{N}_2}}{v_{\text{O}_2}}=\sqrt{\frac{32}{28}}=1.069$$

**Check:** lighter molecules are faster, by the square root of the mass ratio. ✓

**Answer:** $517$ m/s (N₂), $484$ m/s (O₂), ratio $1.069$.

### Example 4 — Energy of helium

**Given:**
- One mole of He at $T=300$ K

**Find:** the mean kinetic energy per atom and the total internal energy.

**Solution:**

**Step 1 — Mean kinetic energy per atom.**

$$\left\langle\tfrac12mv^2\right\rangle=\tfrac32k_BT=\tfrac32(1.381\times10^{-23}\ \text{J/K})(300\ \text{K})=6.21\times10^{-21}\ \text{J}\ (0.039\ \text{eV})$$

**Step 2 — Internal energy of one mole.**

$$U=N_A\times6.21\times10^{-21}=\tfrac32RT=\tfrac32(8.314)(300)=3.74\times10^3\ \text{J}$$

**Check:** $0.039$ eV is much smaller than atomic excitation energies (eV), so helium atoms stay in the ground state, as the model assumes. ✓

**Answer:** $6.21\times10^{-21}$ J per atom; $U=3.74\times10^3$ J.

### Example 5 — Pressure from density and rms speed

**Given:**
- Air at $0$ °C: $\rho=1.29$ kg/m³
- $v_{\text{rms}}=485$ m/s

**Find:** the pressure.

**Solution:**

**Step 1 — Kinetic-theory pressure.**

$$p=\tfrac13\rho\langle v^2\rangle$$

**Step 2 — Substitute.**

$$p=\tfrac13(1.29\ \text{kg/m}^3)(485\ \text{m/s})^2=1.01\times10^5\ \text{Pa}$$

**Check:** this equals atmospheric pressure. ✓

**Answer:** $p=1.01\times10^5$ Pa.

### Example 6 — Heating at constant pressure

**Given:**
- $n=2.0$ mol of a diatomic gas ($f=5$)
- Heated by $\Delta T=50$ K at constant pressure

**Find:** $Q$, $\Delta U$ and the work done by the gas.

**Solution:**

**Step 1 — Heat added.** At constant pressure $C_p=\tfrac72R$.

$$Q=nC_p\Delta T=(2.0)\left(\tfrac72\times8.314\right)(50)=2.91\times10^3\ \text{J}$$

**Step 2 — Change in internal energy.** $C_v=\tfrac52R$.

$$\Delta U=nC_v\Delta T=(2.0)\left(\tfrac52\times8.314\right)(50)=2.08\times10^3\ \text{J}$$

**Step 3 — Work done by the gas.**

$$W=nR\Delta T=(2.0)(8.314)(50)=831\ \text{J}$$

**Check:** the first law holds.

$$\Delta U+W=2078+831=2909\ \text{J}=Q\ ✓$$

The work is $2/7=28.6\%$ of $Q$.

**Answer:** $Q=2.91\times10^3$ J, $\Delta U=2.08\times10^3$ J, $W=831$ J.

### Example 7 — Mean free path

**Given:**
- Air at $T=293$ K, molecular diameter $d=3.7\times10^{-10}$ m
- Pressures $1.0$ atm and $1.0\times10^{-3}$ Pa
- $\bar v=470$ m/s at $1$ atm

**Find:** $\lambda$ at both pressures, and the collision frequency at $1$ atm.

**Solution:**

**Step 1 — Number density at 1 atm.**

$$n_V=\frac{p}{k_BT}=\frac{1.013\times10^5}{(1.381\times10^{-23})(293)}=2.50\times10^{25}\ \text{m}^{-3}$$

**Step 2 — Mean free path at 1 atm.**

$$\lambda=\frac{1}{\sqrt2\pi d^2n_V}=\frac{1}{\sqrt2\pi(3.7\times10^{-10})^2(2.50\times10^{25})}=6.6\times10^{-8}\ \text{m}$$

**Step 3 — Mean free path at $10^{-3}$ Pa.** Since $\lambda\propto1/p$:

$$\lambda=6.6\times10^{-8}\times\frac{1.013\times10^5}{10^{-3}}=6.7\ \text{m}$$

**Step 4 — Collision frequency at 1 atm.**

$$z=\frac{\bar v}{\lambda}=\frac{470}{6.6\times10^{-8}}=7.1\times10^9\ \text{s}^{-1}$$

**Check:** in a typical vacuum chamber (size less than 1 m) the molecules hit the walls far more often than each other, which is the definition of a high vacuum. ✓

**Answer:** $\lambda=6.6\times10^{-8}$ m at 1 atm, $6.7$ m at $10^{-3}$ Pa; $z=7.1\times10^9$ s⁻¹.

### Example 8 — Maxwell speeds

**Given:**
- N₂ at $T=300$ K

**Find:** $v_p$, $\bar v$, $v_{\text{rms}}$.

**Solution:**

**Step 1 — Mass of one molecule.**

$$m=\frac{0.028}{6.022\times10^{23}}=4.65\times10^{-26}\ \text{kg}$$

**Step 2 — Most probable speed.**

$$v_p=\sqrt{\frac{2k_BT}{m}}=\sqrt{\frac{2(1.381\times10^{-23})(300)}{4.65\times10^{-26}}}=422\ \text{m/s}$$

**Step 3 — Mean speed.**

$$\bar v=1.128v_p=476\ \text{m/s}$$

**Step 4 — rms speed.**

$$v_{\text{rms}}=1.225v_p=517\ \text{m/s}$$

**Check:** $v_{\text{rms}}$ matches Example 3. ✓

**Answer:** $v_p=422$ m/s, $\bar v=476$ m/s, $v_{\text{rms}}=517$ m/s.

### Example 9 — Fraction of molecules

**Given:**
- The same gas as Example 8

**Find:** the fraction of molecules with speed less than $v_p$ and with speed above $2v_p$.

**Solution:**

**Step 1 — Cumulative fraction.** With $x=v/v_p$:

$$F(x)=\operatorname{erf}(x)-\frac{2}{\sqrt\pi}xe^{-x^2}$$

**Step 2 — Below $v_p$ ($x=1$).**

$$F(1)=0.8427-1.1284(0.3679)=0.428$$

**Step 3 — Above $2v_p$ ($x=2$).**

$$F(2)=0.9953-1.1284(2)(0.0183)=0.9540$$

So $1-F(2)=4.6\%$ exceed $2v_p$ (about $845$ m/s).

**Check:** the mean $\bar v>v_p$ because the tail is long, so slightly more than half of the molecules lie above $v_p$ ($57\%$). ✓

**Answer:** $42.8\%$ below $v_p$; $4.6\%$ above $2v_p$.

### Example 10 — Dalton's law

**Given:**
- $2.0$ mol of He and $3.0$ mol of N₂
- $V=10$ L $=10\times10^{-3}$ m³, $T=300$ K

**Find:** the partial and total pressures.

**Solution:**

**Step 1 — Partial pressure of He.**

$$p_{\text{He}}=\frac{n_{\text{He}}RT}{V}=\frac{(2.0)(8.314)(300)}{10\times10^{-3}}=4.99\times10^5\ \text{Pa}$$

**Step 2 — Partial pressure of N₂.**

$$p_{\text{N}_2}=\frac{(3.0)(8.314)(300)}{10\times10^{-3}}=7.48\times10^5\ \text{Pa}$$

**Step 3 — Total pressure.**

$$p=p_{\text{He}}+p_{\text{N}_2}=1.25\times10^6\ \text{Pa}\ (12.3\ \text{atm})$$

**Check:** $5RT/V=1.247\times10^6$ Pa ✓, and the partial pressures are in the mole ratio $2:3$.

**Answer:** $4.99\times10^5$ Pa (He), $7.48\times10^5$ Pa (N₂), total $1.25\times10^6$ Pa.

### Example 11 — Calculus: mean speed from the distribution

**Given:**
- $f(v)=4\pi(a/\pi)^{3/2}v^2e^{-av^2}$ with $a=m/2k_BT$

**Find:** $\bar v$.

**Solution:**

**Step 1 — Set up the mean.**

$$\bar v=\int_0^\infty vf(v)\,dv=4\pi\left(\frac a\pi\right)^{3/2}\int_0^\infty v^3e^{-av^2}dv$$

**Step 2 — Evaluate the integral.** Let $u=v^2$, $du=2v\,dv$.

$$\int_0^\infty v^3e^{-av^2}dv=\tfrac12\int_0^\infty ue^{-au}du=\tfrac12\cdot\frac1{a^2}=\frac1{2a^2}$$

**Step 3 — Combine.**

$$\bar v=4\pi\frac{a^{3/2}}{\pi^{3/2}}\frac{1}{2a^2}=\frac{2}{\sqrt{\pi a}}=\sqrt{\frac{8k_BT}{\pi m}}$$

**Check:** the dimensions are $\sqrt{\text{J/kg}}=$ m/s ✓. Numerically it exceeds $v_p=1/\sqrt a$ by $2/\sqrt\pi=1.128$ ✓.

**Answer:** $\bar v=\sqrt{8k_BT/\pi m}$.

### Example 12 — Van der Waals correction

**Given:**
- $n=1.00$ mol of CO₂ in $V=1.00$ L $=1.00\times10^{-3}$ m³ at $T=300$ K
- $nb=4.27\times10^{-5}$ m³, $an^2=0.364$ Pa·m⁶

**Find:** the pressure from the ideal and van der Waals equations.

**Solution:**

**Step 1 — Ideal gas.**

$$p=\frac{nRT}{V}=\frac{(8.314)(300)}{1.00\times10^{-3}}=2.49\times10^6\ \text{Pa}$$

**Step 2 — Van der Waals equation.**

$$p=\frac{nRT}{V-nb}-\frac{an^2}{V^2}$$

**Step 3 — Excluded-volume term and attraction term.**

$$\frac{nRT}{V-nb}=\frac{2494.2}{1.00\times10^{-3}-4.27\times10^{-5}}=2.605\times10^6\ \text{Pa}$$

$$\frac{an^2}{V^2}=\frac{0.364}{(1.00\times10^{-3})^2}=0.364\times10^6\ \text{Pa}$$

**Step 4 — Subtract.**

$$p=2.605\times10^6-0.364\times10^6=2.24\times10^6\ \text{Pa}$$

**Check:** the real pressure is $10\%$ below the ideal value, because the attraction ($a$-term) outweighs the excluded-volume correction at this density. ✓

**Answer:** ideal $2.49\times10^6$ Pa; van der Waals $2.24\times10^6$ Pa.

---

## Common Mistakes
- Using °C in the gas law; $T$ must be in kelvin, and $p$ and $V$ in consistent units (Pa and m³ with $R=8.314$).
- Confusing $R$ with $k_B$, or $n$ with $N$: $pV=nRT=Nk_BT$.
- Using $M$ in g/mol in $\sqrt{3RT/M}$; it must be in kg/mol.
- Saying all molecules have the same speed or that temperature is "the speed"; it is proportional to *mean kinetic energy*, and there is a distribution.
- Mixing $v_p$, $\bar v$ and $v_{\text{rms}}$; the ordering is $v_p<\bar v<v_{\text{rms}}$.
- Assuming $U=\tfrac32nRT$ for all gases; this holds only for monatomic gases. Use $U=\tfrac f2nRT$ in general.
- Forgetting $C_p=C_v+R$ is for *molar* quantities of an ideal gas; and $\Delta U=nC_v\Delta T$ holds for any process (not only constant volume).
- Counting vibration at room temperature for a diatomic gas; the standard is $f=5$.
- Expecting $\lambda$ to depend on the molecular speed; it depends on $n_V$ and $d$, though collision frequency depends on $T$.
- Applying the ideal gas law near condensation or at very high pressure.

---

## Practice Sets
Use $R=8.314$ J/(mol·K), $k_B=1.381\times10^{-23}$ J/K, $N_A=6.022\times10^{23}$ mol⁻¹, $1$ atm $=1.013\times10^5$ Pa.

### Level A — Basic
1. How many moles of an ideal gas are in $5.0$ L at $2.0$ atm and $300$ K?
2. What volume does one mole of ideal gas occupy at $0$ °C and $1$ atm?
3. A gas at $1.0$ atm is compressed isothermally from $3.0$ L to $1.0$ L. Find the final pressure.
4. A sealed rigid container of gas at $27$ °C has its pressure doubled by heating. Find the final temperature in °C.
5. Find the rms speed of O₂ ($M=0.032$ kg/mol) at $300$ K.
6. Find the average translational kinetic energy of a molecule at $300$ K.
7. Find the internal energy of $2.0$ mol of a monatomic ideal gas at $400$ K.
8. Give $C_v$ and $C_p$ for a diatomic gas at room temperature, in J/(mol·K).
9. State $\gamma$ for a monatomic ideal gas.
10. Estimate the number of molecules in $1.0$ cm³ of gas at $1.0$ atm and $293$ K.
11. What is the ratio of rms speeds of H₂ to O₂ at the same temperature?
12. A molecule travels at $460$ m/s on average with a mean free path of $68$ nm. How many collisions per second does it make?

### Level B — Standard
1. A cylinder contains $2.0$ L of gas at $1.0$ atm and $300$ K. It is compressed to $0.50$ L and heated to $400$ K. Find the final pressure in atm.
2. Find the density of air at $20$ °C and $1.0$ atm ($M=0.02897$ kg/mol).
3. At what temperature is the rms speed of H₂ ($M=2.0$ g/mol) equal to $2.0$ km/s?
4. A $10$ L vessel at $300$ K holds $2.0$ mol of He and $3.0$ mol of N₂. Find the partial pressures and total pressure.
5. $2.0$ mol of a diatomic ideal gas is heated by $50$ K at constant pressure. Find $Q$, $\Delta U$ and the work done by the gas.
6. For air at $293$ K ($d=3.7\times10^{-10}$ m), find the mean free path at $1.0$ Pa.
7. For a Maxwell gas, find the fraction of molecules with speeds below $v_p$ and the fraction with speeds above $2v_p$.
8. Find $v_p$, $\bar v$ and $v_{\text{rms}}$ for helium ($M=4.0$ g/mol) at $300$ K.
9. At what temperature would the rms speed of H₂ equal one-sixth of Earth's escape speed ($11.2$ km/s)?
10. A $2.0$ L vessel at $3.0$ atm is connected by a valve to a $3.0$ L vessel at $1.0$ atm, both at the same temperature. Find the final pressure after the valve is opened.
11. Using van der Waals, find the pressure of $1.0$ mol of CO₂ in $1.0$ L at $300$ K, and compare with the ideal value. ($a=0.364$ Pa·m⁶/mol², $b=4.27\times10^{-5}$ m³/mol)
12. Find the internal energy of $1.0$ mol of CO₂ at $300$ K treating it as a linear triatomic gas with vibrations frozen.

### Level C — Challenge
1. Use the Maxwell distribution and the integral $\int_0^\infty v^4e^{-av^2}dv=\dfrac{3\sqrt\pi}{8a^{5/2}}$ to show that $\langle\tfrac12mv^2\rangle=\tfrac32k_BT$.
2. A monatomic ideal gas is in a cube whose side shrinks very slowly (a moving wall, no heat flow). Considering one molecule bouncing between two opposite walls, show that $v_x\propto1/L$, and hence that $TV^{2/3}=\text{constant}$ when all three dimensions shrink equally. By what factor does $T$ rise if the volume is reduced to $1/8$?
3. A vessel of volume $V$ contains gas of number density $n_V$ and a small hole of area $a$ lets molecules escape. Assuming the flux through the hole is $\tfrac14n_V\bar v$ per unit area (without a net flow), show that the density decays as $n_V=n_0e^{-t/\tau}$ and find $\tau$. Evaluate for $V=1.0$ L, $a=1.0$ mm², N₂ at $300$ K. Also find the ratio of effusion rates for $^{235}$UF₆ ($M=349.03$ g/mol) and $^{238}$UF₆ ($M=352.04$ g/mol).
4. Derive the isothermal atmosphere: using hydrostatic balance $dp=-\rho g\,dh$ and the ideal gas law, show $p=p_0e^{-Mgh/RT}$. Find the scale height $RT/Mg$ for $T=288$ K and the altitude at which the pressure is halved.
5. Find how the collision frequency of molecules changes when the absolute temperature of a gas is quadrupled, (a) at constant volume and (b) at constant pressure.
6. A mixture contains $1.0$ mol of He and $2.0$ mol of H₂ (rigid rotor, $f=5$). Find the molar heat capacity $C_v$ of the mixture, $\gamma$, and the speed of sound at $300$ K.
7. A diatomic ideal gas ($f=5$) is heated at constant pressure. Show that the fraction of the heat converted to work is $2/(f+2)$. Find the same fraction for a monatomic gas.
8. Using the van der Waals equation, derive $V_c=3nb$, $p_c=a/(27b^2)$ and $T_c=8a/(27Rb)$ by requiring $\partial p/\partial V=0$ and $\partial^2p/\partial V^2=0$ at the critical point. Evaluate $T_c$ and $p_c$ for CO₂.

---

## Chapter Summary
- Ideal gas: $pV=nRT=Nk_BT$; Boyle, Charles, Gay-Lussac and Avogadro are special cases.
- Kinetic theory: $p=\tfrac13\rho\langle v^2\rangle$; $\langle\tfrac12mv^2\rangle=\tfrac32k_BT$; $v_{\text{rms}}=\sqrt{3k_BT/m}=\sqrt{3RT/M}$.
- Equipartition: $\tfrac12k_BT$ per degree of freedom; $U=\tfrac f2nRT$, $C_v=\tfrac f2R$, $C_p=C_v+R$, $\gamma=(f+2)/f$.
- Heat capacities: $f=3$ (monatomic), $5$ (diatomic at room temperature), $6$ (non-linear polyatomic); quantum effects freeze out modes at low $T$.
- Mean free path $\lambda=1/(\sqrt2\pi d^2n_V)$; collision frequency $\bar v/\lambda$.
- Maxwell distribution: $f(v)=4\pi(m/2\pi k_BT)^{3/2}v^2e^{-mv^2/2k_BT}$; $v_p:\bar v:v_{\text{rms}}=1:1.128:1.225$.
- Real gases: $(p+an^2/V^2)(V-nb)=nRT$; critical point $T_c=8a/27Rb$.

---

## Formula Sheet
| Quantity | Formula | Symbols |
|---|---|---|
| Ideal gas law | $pV=nRT=Nk_BT$ | $R=8.314$ J/(mol·K), $k_B=1.381\times10^{-23}$ J/K |
| Density form | $p=\rho RT/M$ | $M$ molar mass |
| Kinetic pressure | $p=\tfrac13\rho\langle v^2\rangle=\tfrac23n_V\langle KE\rangle$ | $n_V=N/V$ |
| Mean kinetic energy | $\langle\tfrac12mv^2\rangle=\tfrac32k_BT$ | |
| rms speed | $v_{\text{rms}}=\sqrt{3k_BT/m}=\sqrt{3RT/M}$ | |
| Internal energy | $U=\tfrac f2nRT$ | $f$ degrees of freedom |
| Heat capacities | $C_v=\tfrac f2R$, $C_p=C_v+R$, $\gamma=1+2/f$ | |
| Mean free path | $\lambda=\dfrac{k_BT}{\sqrt2\pi d^2p}$ | $d$ molecular diameter |
| Maxwell distribution | $f(v)=4\pi\left(\dfrac{m}{2\pi k_BT}\right)^{3/2}v^2e^{-mv^2/2k_BT}$ | |
| Most probable speed | $v_p=\sqrt{2k_BT/m}$ | |
| Mean speed | $\bar v=\sqrt{8k_BT/\pi m}$ | |
| Effusion flux | $\tfrac14n_V\bar v$ per unit area | Graham: rate $\propto M^{-1/2}$ |
| Dalton | $p=\sum p_i$, $p_i=n_iRT/V$ | |
| van der Waals | $(p+an^2/V^2)(V-nb)=nRT$ | $a,b$ constants |
| Critical point | $V_c=3nb$, $p_c=a/27b^2$, $T_c=8a/27Rb$ | |

---

## Answer Key

### Level A
1. $n=pV/RT=(2.026\times10^5)(5.0\times10^{-3})/(8.314\times300)=0.406$ mol.
2. $V=RT/p=22.4$ L.
3. $3.0$ atm.
4. $T_2=2\times300=600$ K $=327$ °C.
5. $484$ m/s.
6. $6.21\times10^{-21}$ J.
7. $U=\tfrac32(2.0)(8.314)(400)=9.98\times10^3$ J.
8. $C_v=\tfrac52R=20.8$ J/(mol·K); $C_p=\tfrac72R=29.1$ J/(mol·K).
9. $\gamma=5/3$.
10. $n_V=p/k_BT=2.5\times10^{25}$ m⁻³, so $2.5\times10^{19}$ molecules in $1$ cm³.
11. $\sqrt{32/2}=4$.
12. $z=460/(68\times10^{-9})=6.8\times10^9$ s⁻¹.

### Level B
1. $5.33$ atm.
2. $\rho=1.20$ kg/m³.
3. $T=Mv^2/3R=321$ K.
4. $p_{\text{He}}=4.99\times10^5$ Pa, $p_{\text{N}_2}=7.48\times10^5$ Pa, total $1.25\times10^6$ Pa.
5. $Q=2.91$ kJ, $\Delta U=2.08$ kJ, $W=0.83$ kJ.
6. $\lambda=6.7\times10^{-3}$ m (6.7 mm).
7. $42.8\%$ below $v_p$; $4.6\%$ above $2v_p$.
8. $v_p=1117$ m/s, $\bar v=1260$ m/s, $v_{\text{rms}}=1368$ m/s.
9. $T=M(v_{\text{esc}}/6)^2/(3R)=2.0\times10^{-3}(1867)^2/(24.94)=279$ K.
10. $p=(3.0\times2.0+1.0\times3.0)/5.0=1.8$ atm.
11. $p=2.24\times10^6$ Pa, about $10\%$ below $2.49\times10^6$ Pa.
12. $f=5$: $U=\tfrac52RT=6.24\times10^3$ J.

### Level C
- **C1.** $\langle\tfrac12mv^2\rangle=\tfrac32k_BT$
  - $\langle\tfrac12mv^2\rangle=\tfrac12m\cdot4\pi(a/\pi)^{3/2}\cdot\dfrac{3\sqrt\pi}{8a^{5/2}}=\dfrac{3m}{4a}$
  - With $a=m/2k_BT$: $\dfrac{3m}{4}\cdot\dfrac{2k_BT}{m}=\tfrac32k_BT$
- **C2.** $T\propto V^{-2/3}$; $T$ rises by a factor of 4
  - A wall moving inward at $u\ll v_x$ gives $+2u$ per bounce; bounce rate is $v_x/2L$ and $dL=-u\,dt$
  - So $dv_x/dL=-v_x/L$, i.e. $v_xL=\text{const}$
  - All three components scale as $1/L$, so $T\propto v^2\propto L^{-2}\propto V^{-2/3}$
  - $V\to V/8$ gives $L\to L/2$ and $T\to4T$
- **C3.** $\tau=8.4$ s; rate ratio $1.0043$
  - $V\,dn_V/dt=-\tfrac14n_V\bar va\Rightarrow n_V=n_0e^{-t/\tau}$
  - $\tau=4V/(\bar va)=4(10^{-3})/(476\times10^{-6})=8.4$ s
  - Rate ratio $=\sqrt{352.04/349.03}=1.0043$ (the lighter $^{235}$UF₆ effuses $0.43\%$ faster)
- **C4.** $H=8.43$ km; pressure halves at $h=5.85$ km
  - $dp=-(pM/RT)g\,dh\Rightarrow dp/p=-(Mg/RT)\,dh$
  - $p=p_0e^{-Mgh/RT}$
  - Scale height $H=RT/Mg=8.43$ km
  - Halving at $h=H\ln2=5.85$ km
- **C5.** (a) $z$ doubles; (b) $z$ halves
  - $z=\bar v/\lambda=\sqrt2\pi d^2n_V\bar v$
  - (a) $n_V$ fixed: $z\propto\sqrt T$
  - (b) $n_V\propto1/T$: $z\propto T^{-1/2}$
- **C6.** $C_v=\tfrac{13}{6}R=18.0$ J/(mol·K); $\gamma=1.46$; $v=1.17$ km/s
  - $C_v=\dfrac{1\cdot\tfrac32R+2\cdot\tfrac52R}{3}=\dfrac{13}{6}R=2.17R$
  - $C_p=\dfrac{19}{6}R$, so $\gamma=19/13=1.46$
  - $M_{\text{avg}}=(4.00+2\times2.016)/3=2.68$ g/mol
  - $v=\sqrt{\gamma RT/M}=1.17$ km/s
- **C7.** Fraction $=2/(f+2)$: $28.6\%$ (diatomic), $40\%$ (monatomic)
  - $Q_p=nC_p\Delta T$ and $W=nR\Delta T$
  - $W/Q_p=R/C_p=\dfrac{R}{(f/2+1)R}=\dfrac{2}{f+2}$
  - $f=5$: $2/7=28.6\%$; $f=3$: $2/5=40\%$
- **C8.** $V_c=3nb$, $p_c=a/27b^2$, $T_c=8a/27Rb$; CO₂: $T_c=304$ K, $p_c=7.4$ MPa (about 73 atm)
  - $p=\dfrac{nRT}{V-nb}-\dfrac{an^2}{V^2}$
  - $\partial p/\partial V=-\dfrac{nRT}{(V-nb)^2}+\dfrac{2an^2}{V^3}=0$
  - $\partial^2p/\partial V^2=\dfrac{2nRT}{(V-nb)^3}-\dfrac{6an^2}{V^4}=0$
  - Dividing: $\dfrac{V-nb}{2}=\dfrac V3\Rightarrow V_c=3nb$
  - Then $RT_c=\dfrac{8a}{27b}$ and $p_c=\dfrac{a}{27b^2}$
