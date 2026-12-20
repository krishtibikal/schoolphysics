# Chapter 41 — Olympiad-Style Problems II: Thermal, Electromagnetic, Optical and Modern Physics
*Grade 12 — Challenge*

## How to Attack Hard Problems

[Chapter 40](040-irodov-mechanics.md) trained habits on mechanical systems. The habits below are the same in spirit, but each branch of physics adds some of its own.

Use this guide as a checklist when a problem in thermodynamics, electromagnetism, optics, relativity, or quantum physics resists you.

**1. Identify the model and its range of validity.**

- Every problem sits inside an idealisation: ideal gas, steady current, thin lens, paraxial rays, point charge, non-relativistic motion.
- Say which one you use and when it would fail.
- The ideal-gas law fails near condensation.
- The lens equation fails for thick lenses.
- $\tfrac12mv^2$ fails above about $0.1c$.

**2. Dimensional analysis and natural units.**

- Check that every term has the right dimensions.
- Learn the natural scales:
  - Bohr radius $5\times10^{-11}\ \text{m}$
  - Rydberg energy $13.6\ \text{eV}$
  - electron rest energy $0.511\ \text{MeV}$
  - $hc=1240\ \text{eV·nm}$
  - $kT\approx0.025\ \text{eV}$ at room temperature
- Working in these units often replaces long calculations by quick ones, and exposes mistakes of many orders of magnitude.

**3. Limiting cases.**

- Take a component to zero or infinity: resistance to $0$ or $\infty$, a capacitor shorted or open, a lens becoming a flat plate, a speed much less than $c$.
- A circuit result that does not reduce to a trivial series or parallel combination in a limit is suspect.
- In relativity, the low-speed limit must reproduce Newtonian physics.
- In wave optics, $\lambda\to0$ must reproduce ray optics.

**4. Use symmetry to simplify.**

- Circuits: points of equal potential by symmetry can be connected. A cube of resistors becomes a series of three parallel groups.
- Electrostatics and magnetostatics: Gauss's and Ampère's laws turn integrals into algebra for planar, cylindrical, or spherical symmetry.
- Optics: reversibility of light paths gives equal pairs of conjugate positions.
- Thermodynamics: symmetric cycles often reduce to simple area calculations.

**5. Conservation laws and invariants.**

- Your most powerful tools are:
  - energy conservation (first law)
  - charge conservation (Kirchhoff's junction rule)
  - magnetic flux (Lenz's law)
  - momentum and energy in photon and particle collisions
  - the relativistic invariant $E^2-(pc)^2=(mc^2)^2$
- In relativity problems, *compute the invariant first*.
- It has the same value in every frame, so evaluate it in the simplest one, such as the centre-of-momentum frame.

**6. Superposition and linearity.**

- Linear systems (circuits, Maxwell's equations, wave optics, small oscillations) allow superposition.
- Break a hard configuration into two easy ones:
  - a sphere with a cavity is a full sphere plus a negative-charge sphere
  - a bridge circuit is a Thévenin source plus a load
  - an unknown current distribution is a difference of two simple ones

**7. Think in terms of equivalent circuits and effective models.**

- Replace complicated parts by simple equivalents: a Thévenin source, a time constant $\tau=RC$ or $L/R$, a thin lens with a combined power, a heat engine between two reservoirs.
- For repeating networks such as infinite ladders, require that adding one more stage does not change the answer.
- Self-similarity gives an algebraic equation.

**8. Calculus for continuous systems.**

- Charge distributions, non-uniform wires, variable-index media, radioactive chains, and processes where $P$ depends on $V$ all demand integration or differential equations.
- Slice the system into infinitesimal elements whose contribution you know, write the contribution, and sum.
- Always state the limits of integration.

**9. Signs, directions, and phases.**

- Many errors come from signs: the direction of induced emf (Lenz's law), the sign convention for lens and mirror formulas, which way heat flows, the sign of $\Delta S$.
- Decide on a convention, state it, and keep it.
- In AC problems, use phasors.
- In optics, use a consistent real-is-positive rule.

**10. Estimation and sanity checking.**

- Before computing, estimate the answer. An electron in a lab magnetic field does not orbit at $1\ \text{km}$ radius; a pendulum does not oscillate at megahertz.
- After computing, verify units, magnitude, limiting cases, and, whenever possible, a second method.
- Do not suppress a result that looks strange: sometimes it is the point of the problem (negative absolute temperatures and superluminal phase velocities exist and are not paradoxes).

**When stuck:**

- Simplify: set some parameters equal, or to a limit.
- Find an *invariant* or conserved quantity.
- Count unknowns and equations.
- Redraw the equivalent circuit or ray diagram from scratch.
- Work backward from the form of the answer using dimensions.

**Constants used in this chapter** (unless stated):

- $g=9.8\ \text{m/s}^2$
- $k=\dfrac1{4\pi\varepsilon_0}=9.0\times10^9\ \text{N·m}^2/\text{C}^2$
- $\varepsilon_0=8.854\times10^{-12}\ \text{F/m}$
- $\mu_0=4\pi\times10^{-7}\ \text{T·m/A}$
- $c=3.00\times10^8\ \text{m/s}$
- $e=1.602\times10^{-19}\ \text{C}$
- $m_e=9.109\times10^{-31}\ \text{kg}$
- $R=8.314\ \text{J/(mol·K)}$
- $hc=1239.8\ \text{eV·nm}$

---

## 1. Thermal Physics and Thermodynamics

### Worked Problems

### Problem 1.1 — A rectangular cycle

![Rectangular PV cycle](assets/ch041-pv-cycle.svg)

**Given:**

- $n$ moles of a monatomic ideal gas
- Cycle: $1\to2$ at constant volume, $2\to3$ at constant pressure, $3\to4$ at constant volume, $4\to1$ at constant pressure
- Corner values: $P$ from $P_0$ to $2P_0$, $V$ from $V_0$ to $2V_0$

**Find:**

- Efficiency of the cycle
- Comparison with a Carnot engine between the extreme temperatures

**Solution:**

**Step 1 — Net work is the enclosed area.**

$$W=(2P_0-P_0)(2V_0-V_0)=P_0V_0$$

**Step 2 — Heat enters on the two legs where temperature rises ($1\to2$ and $2\to3$).**

Isochoric leg $1\to2$:

$$Q_{12}=nC_V\Delta T=\tfrac32\,\Delta(PV)=\tfrac32(2P_0V_0-P_0V_0)=\tfrac32P_0V_0$$

Isobaric leg $2\to3$:

$$Q_{23}=nC_P\Delta T=\tfrac52P\,\Delta V=\tfrac52(2P_0)(V_0)=5P_0V_0$$

$$Q_{\text{in}}=6.5\,P_0V_0$$

**Step 3 — Efficiency.**

$$\eta=\frac{W}{Q_{\text{in}}}=\frac1{6.5}=0.154\ (15.4\%)$$

**Step 4 — Carnot comparison.** The extreme temperatures are at states 1 and 3.

$$T_{\min}=T_1=\frac{P_0V_0}{nR},\qquad T_{\max}=T_3=\frac{4P_0V_0}{nR}$$

$$\eta_{\text{Carnot}}=1-\tfrac14=75\%$$

**Check:** The legs $3\to4$ and $4\to1$ reject $\tfrac32(2P_0V_0)+\tfrac52(P_0V_0)=5.5P_0V_0$, so $Q_{\text{in}}-Q_{\text{out}}=P_0V_0=W$ ✓.

The cycle is far below Carnot because heat is absorbed over a wide range of temperatures, not at $T_{\max}$ only.

**Answer:** $\eta=15.4\%$, compared with $75\%$ for a Carnot engine.

### Problem 1.2 — A gas process with $P\propto V$

**Given:**

- $n=2$ mol of a monatomic ideal gas
- Process: $P=aV$ ($a$ constant)
- $T$ rises from $300\ \text{K}$ to $500\ \text{K}$

**Find:**

- Heat required
- Molar heat capacity of the process

**Solution:**

**Step 1 — First law in differential form.**

$$\mathrm dQ=nC_V\mathrm dT+P\,\mathrm dV$$

**Step 2 — Express $P\,\mathrm dV$ through $\mathrm dT$.** For $P=aV$ we have $PV=aV^2=nRT$.

$$2aV\,\mathrm dV=nR\,\mathrm dT$$

$$P\,\mathrm dV=aV\,\mathrm dV=\frac{nR}{2}\mathrm dT$$

**Step 3 — Molar heat capacity of the process.**

$$\mathrm dQ=n\left(C_V+\tfrac R2\right)\mathrm dT$$

$$C=C_V+\tfrac R2=\tfrac32R+\tfrac12R=2R$$

**Step 4 — Heat required.**

$$Q=nC\Delta T=2(2)(8.314)(200)=6.65\times10^3\ \text{J}$$

**Check:** The work is $\tfrac12nR\Delta T=1.66\ \text{kJ}$ and $\Delta U=\tfrac32nR\Delta T=4.99\ \text{kJ}$. Their sum is $6.65\ \text{kJ}$ ✓.

**Answer:** $C=2R$ and $Q=6.65\ \text{kJ}$.

### Problem 1.3 — Leaking gas

**Given:**

- Rigid vessel, $V=1.0\ \text{L}=1.0\times10^{-3}\ \text{m}^3$, nitrogen at $T=300\ \text{K}$
- Hole of area $A=1.0\times10^{-8}\ \text{m}^2$ into a vacuum

**Find:**

- Time constant $\tau$ of the pressure decay
- Half-life

**Solution:**

**Step 1 — Effusion rate.** For a small hole the molecular flux is $\tfrac14n\bar v$ per unit area, where $\bar v=\sqrt{8kT/\pi m}$ is the mean speed.

$$\frac{\mathrm dN}{\mathrm dt}=-\frac14\frac NV\bar vA$$

**Step 2 — Solve for exponential decay.**

$$N=N_0e^{-t/\tau},\qquad\tau=\frac{4V}{\bar vA}$$

**Step 3 — Mean speed of N$_2$.**

$$m=28\times1.661\times10^{-27}=4.65\times10^{-26}\ \text{kg}$$

$$\bar v=\sqrt{\frac{8(1.381\times10^{-23})(300)}{\pi(4.65\times10^{-26})}}=476\ \text{m/s}$$

**Step 4 — Time constant and half-life.**

$$\tau=\frac{4(1.0\times10^{-3})}{(476)(1.0\times10^{-8})}=840\ \text{s}$$

$$t_{1/2}=\tau\ln2=582\ \text{s}$$

**Check:** The pressure falls the same way since $T$ stays constant. Strictly the gas cools slightly (the faster molecules escape), but the effect is small in a thermally well-connected vessel. Also $\tau\propto\sqrt m$, so lighter gases leak faster, which is why helium escapes through tiny leaks ✓.

**Answer:** $\tau=840$ s and $t_{1/2}=582$ s (about 10 minutes).

### Problem 1.4 — Insulating a pipe

**Given:**

- Inner radius $r_1=2.0\ \text{cm}$ at $100^\circ\text{C}$
- Outer radius $r_2=5.0\ \text{cm}$ at $20^\circ\text{C}$
- Conductivity $k=0.050\ \text{W/(m·K)}$, length $L=10\ \text{m}$

**Find:** the heat loss $P$.

**Solution:**

**Step 1 — The heat current is the same through every cylindrical surface in steady state.**

$$P=-k(2\pi rL)\frac{\mathrm dT}{\mathrm dr}$$

$$\mathrm dT=-\frac{P}{2\pi kL}\frac{\mathrm dr}{r}$$

**Step 2 — Integrate from $r_1$ to $r_2$.**

$$T_1-T_2=\frac{P}{2\pi kL}\ln\frac{r_2}{r_1}$$

**Step 3 — Solve for $P$.**

$$P=\frac{2\pi kL(T_1-T_2)}{\ln(r_2/r_1)}=\frac{2\pi(0.050)(10)(80)}{\ln2.5}=274\ \text{W}$$

**Check:** For $r_2\to r_1$ the formula reduces to the planar result $kA\Delta T/\Delta r$ ✓.

The temperature profile is logarithmic, not linear: most of the drop occurs close to the pipe, where the area is small.

**Answer:** $P\approx274$ W.

### Problem 1.5 — Entropy of mixing

**Given:**

- $1.0\ \text{kg}$ of water at $80^\circ\text{C}$ mixed with $1.0\ \text{kg}$ at $20^\circ\text{C}$
- Insulated container, $c=4186\ \text{J/(kg·K)}$

**Find:**

- Final temperature
- Entropy produced

**Solution:**

**Step 1 — Final temperature.** Equal masses give the mean.

$$T_f=50^\circ\text{C}=323.15\ \text{K}$$

**Step 2 — Entropy change of each part.** Use a reversible path with the same endpoints: $\Delta S=mc\ln(T_f/T_i)$.

$$\Delta S=mc\left[\ln\frac{323.15}{353.15}+\ln\frac{323.15}{293.15}\right]$$

$$\Delta S=4186\,(-0.0887+0.0974)=+36.2\ \text{J/K}$$

**Step 3 — General form.**

$$\Delta S=mc\ln\frac{T_f^2}{T_1T_2}>0$$

**Check:** $\Delta S>0$ because $T_f$ (the arithmetic mean) exceeds the geometric mean $\sqrt{T_1T_2}$ ✓.

For interpretation, the lost opportunity to do work is $T_0\Delta S$ for a cold reservoir at $T_0=293\ \text{K}$, about $10.6\ \text{kJ}$.

**Answer:** $T_f=50^\circ\text{C}$ and $\Delta S=+36.2$ J/K.

### Problems to Solve

**1.6** One mole of a diatomic ideal gas at $300\ \text{K}$ is compressed from $20\ \text{L}$ to $5\ \text{L}$. Find the work done on the gas (a) isothermally; (b) adiabatically (and the final temperature).

**1.7** Assuming an isothermal atmosphere at $280\ \text{K}$ with mean molar mass $0.029\ \text{kg/mol}$, find the altitude at which the pressure falls to half.

**1.8** A freezer at $-10^\circ\text{C}$ rejects heat to a room at $25^\circ\text{C}$. What is the best possible coefficient of performance, and the minimum electrical power needed to extract heat at $500\ \text{W}$ from the inside?

**1.9** A black sphere in space at the Earth–Sun distance is heated by sunlight (solar constant $1361\ \text{W/m}^2$) and radiates as a black body ($\sigma=5.67\times10^{-8}\ \text{W/(m}^2\text{K}^4)$). Find its equilibrium temperature.

**1.10** At what temperature would the r.m.s. speed of hydrogen molecules ($m=2.016\ \text{u}$) equal Earth's escape speed ($11.2\ \text{km/s}$)? Why does hydrogen nevertheless escape at much lower temperatures?

**1.11** An Otto cycle with compression ratio $9$ and $\gamma=1.4$ has an efficiency $\eta=1-r^{1-\gamma}$. Find $\eta$; derive the formula from the cycle's adiabats and isochores.

---

## 2. Electrostatics

### Worked Problems

### Problem 2.1 — Oscillating on the axis of a ring

**Given:**

- Ring radius $R=5.0\ \text{cm}$, uniform charge $Q=2.0\ \text{nC}$
- Particle $m=1.0\ \text{mg}$, $q=-1.0\ \text{nC}$, displaced slightly along the axis and released

**Find:** the oscillation frequency.

**Solution:**

**Step 1 — Axial field of the ring, for small $z$.**

$$E_z=\frac{kQz}{(R^2+z^2)^{3/2}}\approx\frac{kQz}{R^3}\quad(z\ll R)$$

**Step 2 — Force on the negative charge is restoring.**

$$F_z=qE_z=-\frac{k\lvert q\rvert Qz}{R^3}$$

**Step 3 — Angular frequency.**

$$\omega^2=\frac{kQ\lvert q\rvert}{mR^3}=\frac{(9.0\times10^9)(2.0\times10^{-9})(1.0\times10^{-9})}{(1.0\times10^{-6})(0.05)^3}=144\ \text{s}^{-2}$$

$$\omega=12.0\ \text{rad/s},\qquad T=\frac{2\pi}{\omega}=0.52\ \text{s}$$

**Check:** A *positive* charge would be pushed away along the axis, so the equilibrium is stable only for axial motion of an opposite charge. In-plane displacements of the negative charge are unstable (Earnshaw's theorem): electrostatic forces alone cannot hold a charge in stable equilibrium ✓.

**Answer:** $\omega=12.0$ rad/s ($T=0.52$ s).

### Problem 2.2 — Charge near a grounded plane

**Given:**

- $q=1.0\ \text{nC}$ at $d=2.0\ \text{cm}$ from a large grounded conducting plane

**Find:**

- Force on the charge
- Work needed to remove it to infinity

**Solution:**

**Step 1 — Image charge.** The induced surface charge produces, outside the conductor, exactly the field of an image charge $-q$ at distance $d$ behind the plane. The force on $q$ is that from the image, at separation $2d$.

$$F=\frac{kq^2}{(2d)^2}=\frac{(9.0\times10^9)(1.0\times10^{-9})^2}{4(0.02)^2}=5.6\times10^{-6}\ \text{N},\ \text{toward the plane}$$

**Step 2 — Work against the force at distance $x$.** The force is $kq^2/4x^2$.

$$W=\int_d^\infty\frac{kq^2}{4x^2}\mathrm dx=\frac{kq^2}{4d}=\frac{9.0\times10^{-9}}{0.08}=1.1\times10^{-7}\ \text{J}$$

**Check:** This is *half* of $kq^2/2d$, the energy of two real charges $\pm q$ separated by $2d$, because no energy is stored in the half-space behind the plane ✓. This factor $\tfrac12$ is the standard trap in image problems.

**Answer:** $F=5.6\times10^{-6}$ N toward the plane; $W=1.1\times10^{-7}$ J.

### Problem 2.3 — A non-uniformly charged ball

**Given:**

- Insulating ball, $R=0.30\ \text{m}$
- $\rho=\rho_0(1-r/R)$, $\rho_0=2.0\ \mu\text{C/m}^3$

**Find:**

- Field inside, and where it is greatest
- Total charge

**Solution:**

**Step 1 — Charge inside radius $r$.**

$$Q(r)=\int_0^r4\pi\rho_0\left(1-\frac{r'}{R}\right)r'^2\mathrm dr'=4\pi\rho_0\left(\frac{r^3}{3}-\frac{r^4}{4R}\right)$$

**Step 2 — Gauss's law.**

$$E=\frac{Q(r)}{4\pi\varepsilon_0r^2}=\frac{\rho_0}{\varepsilon_0}\left(\frac r3-\frac{r^2}{4R}\right)$$

**Step 3 — Maximum of $E$.** Set $\mathrm dE/\mathrm dr=0$.

$$\frac13-\frac{r}{2R}=0\ \Rightarrow\ r=\tfrac23R=0.20\ \text{m}$$

$$E_{\max}=\frac{\rho_0R}{\varepsilon_0}\left(\frac29-\frac19\right)=\frac{\rho_0R}{9\varepsilon_0}=\frac{(2.0\times10^{-6})(0.30)}{9(8.854\times10^{-12})}=7.5\times10^3\ \text{V/m}$$

**Step 4 — Total charge.**

$$Q(R)=\frac{\pi\rho_0R^3}{3}=5.7\times10^{-8}\ \text{C}$$

**Check:** Outside, the field is that of a point charge. At the surface $E=\rho_0R/12\varepsilon_0=5.6\times10^3\ \text{V/m}$, less than the interior maximum ✓.

**Answer:** $E_{\max}=7.5\times10^3$ V/m at $r=0.20$ m; $Q=5.7\times10^{-8}$ C.

### Problem 2.4 — Pulling a dielectric slab

**Given:**

- Plate width $w=0.10\ \text{m}$, separation $d=2.0\ \text{mm}$, length $\ell$
- Potential $V=500\ \text{V}$ (battery connected)
- Slab $\kappa=4$ filling the gap, inserted a distance $x$

**Find:** the force drawing the slab in.

**Solution:**

**Step 1 — Capacitance as a function of $x$.**

$$C=\frac{\varepsilon_0w}{d}\left[(\ell-x)+\kappa x\right]$$

$$\frac{\mathrm dC}{\mathrm dx}=\frac{\varepsilon_0w(\kappa-1)}{d}$$

**Step 2 — Energy bookkeeping at constant $V$.** The battery does work $V^2\mathrm dC$ while the stored energy rises by $\tfrac12V^2\mathrm dC$. The mechanical work is the other half.

$$F=\frac12V^2\frac{\mathrm dC}{\mathrm dx}=\frac12(500)^2\frac{(8.854\times10^{-12})(0.10)(3)}{0.0020}=1.7\times10^{-4}\ \text{N}$$

**Check:** For $\kappa=1$ (no slab) the force vanishes ✓, and it grows in proportion to $\kappa-1$.

The force is independent of $x$ (edge effects aside). It is the same if the battery is disconnected, since $F=-\mathrm dU/\mathrm dx$ at constant charge gives the same magnitude.

**Answer:** $F=1.7\times10^{-4}$ N, independent of $x$.

### Problem 2.5 — An infinite capacitor ladder

**Given:**

- Infinite ladder of identical capacitors $C$
- Each stage: a shunt capacitor across the line and a series capacitor along it

**Find:** the equivalent capacitance between the input terminals.

**Solution:**

**Step 1 — Self-similarity.** Adding a stage changes nothing. The first shunt capacitor $C$ is in parallel with the series combination of $C$ and the rest of the ladder.

$$C_{\text{eq}}=C+\frac{C\,C_{\text{eq}}}{C+C_{\text{eq}}}$$

**Step 2 — Quadratic.**

$$C_{\text{eq}}^2-C\,C_{\text{eq}}-C^2=0$$

$$C_{\text{eq}}=\frac{1+\sqrt5}{2}\,C=1.618\,C$$

**Check:** The golden ratio is the fixed point of the recursion and the limit of the finite ladders: one shunt alone gives $C$, then $C+C/2=1.5C$, then $C+1.5C\cdot C/2.5C=1.6C$, then $1.615C$, and so on ✓.

**Answer:** $C_{\text{eq}}=\dfrac{1+\sqrt5}{2}C\approx1.618\,C$.

### Problems to Solve

**2.6** A dumbbell of two equal masses of $1.0\ \text{g}$ each, with charges $+1.0\ \text{nC}$ and $-1.0\ \text{nC}$ at the ends of a light rod of length $2.0\ \text{cm}$, is placed in a uniform field $E=5.0\times10^4\ \text{V/m}$. Find the angular frequency of small oscillations about the stable orientation.

**2.7** A conducting sphere of radius $5.0\ \text{cm}$ is concentric with a grounded conducting spherical shell of inner radius $8.0\ \text{cm}$. Find the capacitance of the system.

**2.8** A uniformly charged ball of radius $a$ and charge $e$ has electrostatic energy $\tfrac35ke^2/a$. Find $a$ if this energy equals the electron's rest energy $m_ec^2$.

**2.9** The plates of a parallel-plate capacitor are $6.0\ \text{mm}$ apart. A thin conducting slab of thickness $2.0\ \text{mm}$ is inserted parallel to the plates, not touching them. By what factor does the capacitance change?

**2.10** Two equal charges $q=2.0\ \mu\text{C}$, each of mass $m=10\ \text{g}$, are released from rest at a separation of $10\ \text{cm}$. Find the speed of each when they are very far apart.

**2.11** A thin rod of length $L=0.40\ \text{m}$ carries a uniform charge $Q=5.0\ \text{nC}$. Find the field at a point on its axis $a=0.10\ \text{m}$ beyond one end.

---

## 3. DC Circuits and Networks

### Worked Problems

### Problem 3.1 — Resistor cube

**Given:**

- Twelve identical resistors $R=12\ \Omega$ forming the edges of a cube

**Find:** the resistance between (a) opposite corners (body diagonal); (b) adjacent corners.

**Solution:**

**Step 1 — (a) Use symmetry.** With current entering at one corner, the three neighbouring vertices are at equal potential, as are the three vertices next to the far corner. Join each group.

**Step 2 — Series of three parallel groups.** Three resistors in parallel ($R/3$), then six ($R/6$), then three ($R/3$).

$$R_{\text{diag}}=\frac R3+\frac R6+\frac R3=\frac{5R}6=10\ \Omega$$

**Step 3 — (b) Superposition, first configuration.** Let $I$ enter at $A$ and leave equally ($I/7$) at each of the other seven vertices. By symmetry each edge at $A$ carries $I/3$, so for the adjacent vertex $B$:

$$V_A-V_B=\frac{IR}{3}$$

**Step 4 — Second configuration.** Reverse it: $I$ leaves at $B$ and $I/7$ enters at each of the other seven vertices. Again $V_A-V_B=IR/3$.

**Step 5 — Add the two.** The net current entering at $A$ is $I+I/7=8I/7$, and the net current leaving at $B$ is $8I/7$ (the other vertices cancel).

$$V_{AB}=\frac{2IR}{3}\ \Rightarrow\ R_{AB}=\frac{2IR/3}{8I/7}=\frac{7R}{12}=7\ \Omega$$

**Check:** The three pair types satisfy $7R/12<3R/4<5R/6$, increasing with the "distance" between the corners ✓ (the face-diagonal resistance is $3R/4$).

**Answer:** $R_{\text{diag}}=10\ \Omega$ and $R_{AB}=7\ \Omega$.

### Problem 3.2 — An infinite resistor ladder

![Infinite ladder with series 2R and shunt R](assets/ch041-ladder.svg)

**Given:**

- Infinite ladder, series resistors $2R$, shunt resistors $R$, $R=100\ \Omega$

**Find:**

- Input resistance
- Ratio of successive node voltages

**Solution:**

**Step 1 — Self-similarity.** The ladder looks identical after removing one stage.

$$R_{\text{eq}}=2R+\frac{R\,R_{\text{eq}}}{R+R_{\text{eq}}}$$

**Step 2 — Quadratic.**

$$R_{\text{eq}}^2-2R\,R_{\text{eq}}-2R^2=0$$

$$R_{\text{eq}}=(1+\sqrt3)R=273\ \Omega$$

**Step 3 — Load seen by one series resistor.**

$$R\parallel R_{\text{eq}}=\frac{(100)(273.2)}{373.2}=73.2\ \Omega$$

**Step 4 — Each stage is a divider** formed by the series $2R$ and this load.

$$\frac{V_{n+1}}{V_n}=\frac{R\parallel R_{\text{eq}}}{2R+R\parallel R_{\text{eq}}}=\frac{73.2}{273.2}=2-\sqrt3=0.268$$

Each stage cuts the voltage by a factor $3.73$, so after 10 stages it has fallen to $1.9\times10^{-6}$ of its input value.

**Check:** $R_{\text{eq}}=2R+R\parallel R_{\text{eq}}=200+73.2=273.2\ \Omega$ ✓.

**Answer:** $R_{\text{eq}}=273\ \Omega$ and $V_{n+1}/V_n=2-\sqrt3=0.268$.

### Problem 3.3 — Charging through a divider

**Given:**

- Battery $\varepsilon=12\ \text{V}$ in series with $R_1=4.0\ \text{k}\Omega$
- Capacitor $C=100\ \mu\text{F}$ with $R_2=2.0\ \text{k}\Omega$ across it

**Find:**

- Final capacitor voltage
- Time to reach $3.0\ \text{V}$

**Solution:**

**Step 1 — Thévenin equivalent seen by the capacitor.**

$$V_{\text{th}}=\frac{R_2}{R_1+R_2}\varepsilon=4.0\ \text{V}$$

$$R_{\text{th}}=R_1\parallel R_2=1.33\ \text{k}\Omega$$

**Step 2 — Charging law.**

$$v_C=V_{\text{th}}\left(1-e^{-t/\tau}\right),\qquad\tau=R_{\text{th}}C=0.133\ \text{s}$$

**Step 3 — Time to reach $3.0\ \text{V}$.** Then $1-e^{-t/\tau}=0.75$.

$$t=\tau\ln4=0.133\times1.386=0.185\ \text{s}$$

**Check:** At $t\to\infty$ the capacitor draws no current, so the voltage across $R_2$ is the divider output $4\ \text{V}$ ✓.

**Answer:** $V_{\text{final}}=4.0$ V; $t=0.185$ s.

### Problem 3.4 — An unbalanced bridge

![Wheatstone bridge with a meter](assets/ch041-bridge.svg)

**Given:**

- $12\ \text{V}$ battery (negligible resistance) between $A$ and $B$
- $AC=10\ \Omega$, $CB=20\ \Omega$, $AD=30\ \Omega$, $DB=30\ \Omega$
- $15\ \Omega$ meter connecting $C$ and $D$

**Find:** the meter current.

**Solution:**

**Step 1 — Thévenin voltage with the meter removed.** Measure potentials from $B$.

$$V_C=12\times\frac{20}{30}=8\ \text{V},\qquad V_D=12\times\frac{30}{60}=6\ \text{V}$$

$$V_{\text{th}}=V_C-V_D=2\ \text{V}$$

**Step 2 — Thévenin resistance (battery shorted).**

$$R_{\text{th}}=(10\parallel20)+(30\parallel30)=6.67+15=21.67\ \Omega$$

**Step 3 — Meter current.**

$$I=\frac{V_{\text{th}}}{R_{\text{th}}+R_m}=\frac{2}{21.67+15}=0.0545\ \text{A}=54.5\ \text{mA}$$

**Check:** A balanced bridge would need $10/20=30/30$, i.e. $V_C=V_D$. They differ, so a current flows. With meter resistance $\infty$ we would read $2\ \text{V}$ across it ✓.

**Answer:** $I=54.5$ mA, from $C$ to $D$.

### Problem 3.5 — Resistance of a tapered wire

**Given:**

- Truncated cone, $\rho=1.7\times10^{-8}\ \Omega\cdot\text{m}$, $L=0.50\ \text{m}$
- End radii $r_1=1.0\ \text{mm}$, $r_2=3.0\ \text{mm}$

**Find:** the end-to-end resistance.

**Solution:**

**Step 1 — Radius along the axis.**

$$r(x)=r_1+(r_2-r_1)\frac xL$$

**Step 2 — Integrate over discs of thickness $\mathrm dx$.**

$$R=\int_0^L\frac{\rho\,\mathrm dx}{\pi r^2}=\frac{\rho L}{\pi(r_2-r_1)}\left[\frac{1}{r_1}-\frac1{r_2}\right]=\frac{\rho L}{\pi r_1r_2}$$

**Step 3 — Numbers.**

$$R=\frac{(1.7\times10^{-8})(0.50)}{\pi(1.0\times10^{-3})(3.0\times10^{-3})}=9.0\times10^{-4}\ \Omega$$

**Check:** For $r_1=r_2=r$, $R=\rho L/\pi r^2$ ✓. The answer lies between the cylinder resistances $\rho L/\pi r_1^2=2.7\ \text{m}\Omega$ and $\rho L/\pi r_2^2=0.30\ \text{m}\Omega$; the exact $0.90\ \text{m}\Omega$ is the geometric-mean cylinder ✓.

This assumes uniform current density over each cross-section, valid for a slender taper.

**Answer:** $R=9.0\times10^{-4}\ \Omega=0.90\ \text{m}\Omega$.

### Problems to Solve

**3.6** Each edge of a regular tetrahedron is a resistor of $8.0\ \Omega$. Find the resistance between any two vertices.

**3.7** A voltmeter of resistance $10\ \text{k}\Omega$ is connected across a $500\ \Omega$ resistor. Find the resistance of the combination and the percentage by which it differs from $500\ \Omega$.

**3.8** Two batteries ($12\ \text{V}$, $0.50\ \Omega$ internal) and ($10\ \text{V}$, $0.25\ \Omega$ internal) are connected in parallel (like poles together) across a $2.0\ \Omega$ load. Find the terminal voltage and the load current.

**3.9** A $4.0\ \mu\text{F}$ capacitor charged to $100\ \text{V}$ is connected across an uncharged $6.0\ \mu\text{F}$ capacitor. Find the final voltage and the energy dissipated.

**3.10** A uniform resistive ring has total resistance $18\ \Omega$. Find the resistance between two points that divide the ring into arcs of $120^\circ$ and $240^\circ$.

**3.11** A light bulb rated $100\ \text{W}$ at $230\ \text{V}$ has a tungsten filament whose cold ($20^\circ\text{C}$) resistance is $40\ \Omega$. Estimate the filament temperature, assuming a constant temperature coefficient $\alpha=4.5\times10^{-3}\ \text{K}^{-1}$.

---

## 4. Magnetism and Induction

### Worked Problems

### Problem 4.1 — A rod falling along rails

**Given:**

- Rod $m=0.050\ \text{kg}$, length $\ell=0.30\ \text{m}$, frictionless vertical rails
- Resistance $R=0.50\ \Omega$ at the bottom (rod and rails otherwise resistanceless)
- Horizontal field $B=0.80\ \text{T}$ perpendicular to the plane of the rails

**Find:**

- Terminal speed
- Time constant

**Solution:**

**Step 1 — Motional emf, current and retarding force.** Lenz's law: the force opposes the motion.

$$\mathcal E=B\ell v,\qquad I=\frac{B\ell v}{R},\qquad F=BI\ell=\frac{B^2\ell^2v}{R}$$

**Step 2 — Newton's law.**

$$m\frac{\mathrm dv}{\mathrm dt}=mg-\frac{B^2\ell^2}{R}v\ \Rightarrow\ v=v_t\left(1-e^{-t/\tau}\right)$$

**Step 3 — Terminal speed.**

$$v_t=\frac{mgR}{B^2\ell^2}=\frac{(0.050)(9.8)(0.50)}{(0.64)(0.09)}=4.25\ \text{m/s}$$

**Step 4 — Time constant.**

$$\tau=\frac{mR}{B^2\ell^2}=0.434\ \text{s}$$

**Check (energy):** At terminal speed the gravitational power is $mgv_t=2.08\ \text{W}$. The electrical power is $I^2R=(B\ell v_t/R)^2R=2.08\ \text{W}$ ✓. All the gravitational work becomes heat.

**Answer:** $v_t=4.25$ m/s and $\tau=0.434$ s.

### Problem 4.2 — Crossed fields: a cycloid

![Cycloidal motion in crossed fields](assets/ch041-cycloid.svg)

**Given:**

- Electron released from rest in perpendicular uniform fields $E=500\ \text{V/m}$ and $B=2.0\ \text{mT}$

**Find:**

- The motion
- Drift speed
- Maximum displacement perpendicular to the drift

**Solution:**

**Step 1 — Go to the drift frame.** The drift velocity is perpendicular to both fields.

$$v_d=\frac EB=2.5\times10^5\ \text{m/s}$$

In that frame the electric field vanishes, $E'=E-v_dB=0$, so the electron moves on a circle in a pure magnetic field.

**Step 2 — Radius of the circle.** The electron was at rest in the lab, so its initial velocity in this frame is $-v_d$. Its speed is $v_d$.

$$r=\frac{mv_d}{eB}=\frac{mE}{eB^2}=\frac{(9.109\times10^{-31})(500)}{(1.602\times10^{-19})(4.0\times10^{-6})}=7.1\times10^{-4}\ \text{m}$$

**Step 3 — Back in the lab.** Circular rotation superposed on uniform drift gives a cycloid, touching its starting line at each cusp (speed zero there). The maximum excursion across the drift is the circle's diameter.

$$y_{\max}=2r=\frac{2mE}{eB^2}=1.4\ \text{mm}$$

The electron's first motion is along $-\mathbf E$ (the sketch shows a positive charge, which starts along $+\mathbf E$). The drift direction $\mathbf E\times\mathbf B/B^2$ is the same for either sign.

**Check (energy):** The magnetic force does no work, so the kinetic energy at the farthest point equals the work of the electric force. The top speed there is $2v_d$ (drift plus rotation add).

$$\tfrac12m(2v_d)^2=2mv_d^2=1.14\times10^{-19}\ \text{J}$$

$$eEy_{\max}=(1.602\times10^{-19})(500)(1.42\times10^{-3})=1.14\times10^{-19}\ \text{J}\ ✓$$

**Answer:** Cycloid with drift speed $2.5\times10^5$ m/s and $y_{\max}=1.4$ mm.

### Problem 4.3 — Helmholtz coils

**Given:**

- Two identical coaxial coils, $N=100$ turns each, radius $R=0.10\ \text{m}$
- Separation $R$, same current $I=2.0\ \text{A}$ in the same direction

**Find:**

- Show the field near the midpoint is unusually uniform
- Its value at the midpoint

**Solution:**

**Step 1 — On-axis field of one loop.**

$$B(z)=\frac{\mu_0NIR^2}{2(R^2+z^2)^{3/2}}$$

**Step 2 — Two coils at $\pm R/2$ from the midpoint** (coordinate $x$).

$$B(x)=\frac{\mu_0NIR^2}{2}\left[\frac1{\left(R^2+(x-R/2)^2\right)^{3/2}}+\frac1{\left(R^2+(x+R/2)^2\right)^{3/2}}\right]$$

**Step 3 — Uniformity.** By symmetry $B'(0)=0$ and $B'''(0)=0$. For one term $f(z)=(R^2+z^2)^{-3/2}$:

$$f''=-3(R^2+z^2)^{-5/2}+15z^2(R^2+z^2)^{-7/2}$$

This vanishes when $12z^2=3R^2$, i.e. at $z=\pm R/2$ ✓. So $B''(0)=0$ too, and the field varies only at order $x^4$.

**Step 4 — Field at the centre.**

$$B=2\cdot\frac{\mu_0NIR^2}{2\left(\tfrac54R^2\right)^{3/2}}=\left(\frac45\right)^{3/2}\frac{\mu_0NI}{R}$$

$$B=0.7155\times\frac{(4\pi\times10^{-7})(100)(2.0)}{0.10}=1.80\ \text{mT}$$

**Check:** This configuration, with spacing $d=R$, is the standard lab arrangement for a nearly uniform field over a central region ✓.

**Answer:** $B=1.80$ mT at the centre, with $B'=B''=B'''=0$ there.

### Problem 4.4 — Mutual inductance with a wire

**Given:**

- Square loop of side $a=10\ \text{cm}$ in the plane of a long straight wire
- Nearest side parallel to the wire at $b=5.0\ \text{cm}$
- $\mathrm dI/\mathrm dt=50\ \text{A/s}$

**Find:**

- Mutual inductance
- Induced emf

**Solution:**

**Step 1 — Flux through a strip $a\,\mathrm dr$.** The field at distance $r$ is $B=\mu_0I/2\pi r$.

$$\Phi=\int_b^{b+a}\frac{\mu_0I}{2\pi r}\,a\,\mathrm dr=\frac{\mu_0Ia}{2\pi}\ln\frac{b+a}{b}$$

**Step 2 — Mutual inductance.**

$$M=\frac\Phi I=\frac{\mu_0a}{2\pi}\ln\frac{b+a}b=(2\times10^{-7})(0.10)\ln3=2.2\times10^{-8}\ \text{H}$$

**Step 3 — Induced emf.**

$$\lvert\mathcal E\rvert=M\left\lvert\frac{\mathrm dI}{\mathrm dt}\right\rvert=(2.2\times10^{-8})(50)=1.1\ \mu\text{V}$$

**Check:** As $b\to\infty$, $\ln(1+a/b)\to a/b$, so $M\to\mu_0a^2/2\pi b$: the flux of a uniform field $\mu_0I/2\pi b$ through an area $a^2$ ✓.

**Answer:** $M=2.2\times10^{-8}$ H and $\lvert\mathcal E\rvert=1.1\ \mu$V.

### Problem 4.5 — Power into an inductor

**Given:**

- $\varepsilon=10\ \text{V}$ connected at $t=0$ to $R=20\ \Omega$ in series with $L=0.50\ \text{H}$

**Find:** when the power delivered to the inductor is greatest, and that power.

**Solution:**

**Step 1 — Current and its rate of change.**

$$I=\frac\varepsilon R\left(1-e^{-t/\tau}\right),\qquad\tau=\frac LR=0.025\ \text{s}$$

$$\frac{\mathrm dI}{\mathrm dt}=\frac\varepsilon Le^{-t/\tau}$$

**Step 2 — Power into the inductor.** Let $x=e^{-t/\tau}$.

$$P_L=LI\frac{\mathrm dI}{\mathrm dt}=\frac{\varepsilon^2}{R}\left(1-x\right)x$$

**Step 3 — Maximise.** The maximum is at $x=\tfrac12$.

$$t=\tau\ln2=0.0173\ \text{s}$$

$$P_{\max}=\frac{\varepsilon^2}{4R}=\frac{100}{80}=1.25\ \text{W}$$

**Check:** At early times $I\approx0$ and at late times $\mathrm dI/\mathrm dt\approx0$, so the power vanishes at both ends and an interior maximum is expected ✓. It equals a quarter of the final resistor power $\varepsilon^2/R=5\ \text{W}$.

**Answer:** $t=0.0173$ s and $P_{\max}=1.25$ W.

### Problems to Solve

**4.6** A proton moves in a circle of radius $0.30\ \text{m}$ in a cyclotron with $B=1.5\ \text{T}$. Find its kinetic energy (non-relativistic) and the orbital frequency.

**4.7** A rectangular coil with $50$ turns of dimensions $4.0\ \text{cm}\times6.0\ \text{cm}$ carries $2.0\ \text{A}$ in a uniform field $0.30\ \text{T}$. Find the maximum torque.

**4.8** A copper disc of radius $0.20\ \text{m}$ rotates at $20\ \text{rev/s}$ about its axis in a uniform axial field $B=0.50\ \text{T}$. Find the emf between the axle and the rim.

**4.9** A toroid has $N=500$ turns, a cross-sectional area of $4.0\ \text{cm}^2$ and a mean radius of $8.0\ \text{cm}$. Find its self-inductance.

**4.10** A circular loop of radius $5.0\ \text{cm}$ lies perpendicular to a field $B=(0.20\ \text{T})\sin(100t)$. Find the peak emf in the loop.

**4.11** A $0.10\ \text{mm}$ thick strip carries $5.0\ \text{A}$ in a field $0.80\ \text{T}$ perpendicular to its face. Assuming a free-electron density $8.5\times10^{28}\ \text{m}^{-3}$ (copper), find the Hall voltage.

---

## 5. Alternating Current

### Worked Problems

### Problem 5.1 — Resonance and bandwidth

**Given:**

- Series circuit: $R=20\ \Omega$, $L=50\ \text{mH}$, $C=2.0\ \mu\text{F}$

**Find:**

- Resonant frequency
- Quality factor
- Half-power bandwidth

**Solution:**

**Step 1 — Resonance occurs when $X_L=X_C$.**

$$\omega_0=\frac1{\sqrt{LC}}=\frac1{\sqrt{(0.050)(2.0\times10^{-6})}}=3162\ \text{rad/s}$$

$$f_0=\frac{\omega_0}{2\pi}=503\ \text{Hz}$$

**Step 2 — Quality factor.**

$$Q=\frac{\omega_0L}{R}=\frac{(3162)(0.050)}{20}=7.9$$

**Step 3 — Bandwidth.** The half-power points are where $\lvert X_L-X_C\rvert=R$. For high $Q$:

$$\Delta f=\frac{f_0}{Q}=63.7\ \text{Hz}$$

**Step 4 — Voltage magnification.** At resonance the inductor voltage is $Q$ times the source voltage.

$$V_L=7.9\,V_s$$

**Check:** The large voltages on $L$ and $C$ (each $Q$ times the supply) cancel in the series sum because they are $180^\circ$ out of phase ✓.

**Answer:** $f_0=503$ Hz, $Q=7.9$, $\Delta f=63.7$ Hz.

### Problem 5.2 — Power-factor correction

**Given:**

- Load: $P=2.0\ \text{kW}$ from $230\ \text{V}$, $50\ \text{Hz}$
- Power factor $0.70$ lagging

**Find:** the parallel capacitor that brings the power factor to $1$.

**Solution:**

**Step 1 — Reactive power of the load.** With $\cos\varphi=0.70$, $\tan\varphi=1.020$.

$$Q=P\tan\varphi=2040\ \text{VAr}$$

**Step 2 — The capacitor must supply this reactive power.**

$$Q=\omega CV^2$$

$$C=\frac{Q}{\omega V^2}=\frac{2040}{(314.2)(230)^2}=1.23\times10^{-4}\ \text{F}=123\ \mu\text{F}$$

**Check:** The supply current drops from $P/(V\cos\varphi)=12.4\ \text{A}$ to $P/V=8.7\ \text{A}$, which halves the line losses ($(8.7/12.4)^2\approx0.49$) ✓.

**Answer:** $C=123\ \mu$F.

### Problem 5.3 — Why transmit at high voltage

**Given:**

- $P=100\ \text{kW}$ sent through a line of total resistance $5.0\ \Omega$
- Compare $2.0\ \text{kV}$ with $20\ \text{kV}$

**Find:** the power lost in each case.

**Solution:**

**Step 1 — Relations.** The current is $I=P/V$ and the loss is $I^2R$.

**Step 2 — At $2\ \text{kV}$.**

$$I=50\ \text{A},\qquad\text{loss}=(50)^2(5)=12.5\ \text{kW}\ (12.5\%)$$

**Step 3 — At $20\ \text{kV}$.**

$$I=5\ \text{A},\qquad\text{loss}=(5)^2(5)=125\ \text{W}\ (0.125\%)$$

**Check:** The loss falls as $1/V^2$, a hundredfold for a tenfold voltage ✓. Transformers make the change of voltage possible: at constant power, ten times the voltage means one-tenth the current.

**Answer:** $12.5$ kW at $2$ kV versus $125$ W at $20$ kV.

### Problem 5.4 — RMS of a half-wave rectified current

**Given:**

- Diode passes only positive half-cycles of $i=I_0\sin\omega t$, $I_0=10\ \text{A}$

**Find:** the rms and average values.

**Solution:**

**Step 1 — Waveform.** The current is $I_0\sin\omega t$ for $0<\omega t<\pi$ and $0$ for $\pi<\omega t<2\pi$.

**Step 2 — RMS value.**

$$I_{\text{rms}}^2=\frac1{2\pi}\int_0^\pi I_0^2\sin^2\theta\,\mathrm d\theta=\frac{I_0^2}{2\pi}\cdot\frac\pi2=\frac{I_0^2}4$$

$$I_{\text{rms}}=\frac{I_0}2=5.0\ \text{A}$$

**Step 3 — Average value.**

$$I_{\text{avg}}=\frac1{2\pi}\int_0^\pi I_0\sin\theta\,\mathrm d\theta=\frac{I_0}\pi=3.18\ \text{A}$$

**Check:** A full sinusoid has $I_{\text{rms}}=I_0/\sqrt2=7.07\ \text{A}$. The half-wave has half the *mean square*: $25=50/2$ ✓. A heater in series with the diode dissipates half the power ✓.

**Answer:** $I_{\text{rms}}=5.0$ A and $I_{\text{avg}}=3.18$ A.

### Problem 5.5 — Anti-resonance of a lossy coil

**Given:**

- Coil $L=0.10\ \text{H}$ with internal resistance $r=10\ \Omega$, in parallel with $C=1.0\ \mu\text{F}$

**Find:**

- Frequency at which the combination is purely resistive
- Impedance at that frequency

**Solution:**

**Step 1 — Admittance.**

$$Y=\frac1{r+j\omega L}+j\omega C=\frac{r}{r^2+\omega^2L^2}+j\left[\omega C-\frac{\omega L}{r^2+\omega^2L^2}\right]$$

**Step 2 — Set the imaginary part to zero.**

$$C(r^2+\omega^2L^2)=L$$

$$\omega^2=\frac1{LC}-\frac{r^2}{L^2}=10^7-10^4\ \Rightarrow\ \omega=3161\ \text{rad/s}$$

**Step 3 — Impedance there.** At this frequency $r^2+\omega^2L^2=L/C$, so the real part of $Y$ is $rC/L$.

$$Z=\frac{L}{rC}=\frac{0.10}{(10)(1.0\times10^{-6})}=1.0\times10^4\ \Omega$$

**Check:** The impedance is *enormous* (10 kΩ) although the coil's resistance is only $10\ \Omega$. This is a tank circuit: the circulating current is $Q\approx31.6$ times the line current ✓.

**Answer:** $\omega=3161$ rad/s and $Z=1.0\times10^4\ \Omega$.

### Problems to Solve

**5.6** A coil of $R=30\ \Omega$ and $L=0.10\ \text{H}$ is connected to $120\ \text{V}$, $60\ \text{Hz}$. Find the current and its phase angle.

**5.7** A $10\ \mu\text{F}$ capacitor is on a $230\ \text{V}$, $50\ \text{Hz}$ supply. Find the reactance and the rms current.

**5.8** Series circuit: $R=10\ \Omega$, $L=0.20\ \text{H}$, $C=5.0\ \mu\text{F}$. Find the resonant frequency and Q.

**5.9** An ideal transformer steps $230\ \text{V}$ down to $12\ \text{V}$ with a $6.0\ \Omega$ resistive load. Find the turns ratio and the primary current.

**5.10** A voltage $v=10\ \text{V}+(5\ \text{V})\sin\omega t$ is applied to a $5.0\ \Omega$ resistor. Find the mean power.

**5.11** An LC circuit has $C=2.0\ \mu\text{F}$ charged to $100\ \text{V}$ and $L=0.50\ \text{H}$. Find the oscillation period, the peak current, and the total energy.

---

## 6. Geometrical and Wave Optics

### Worked Problems

### Problem 6.1 — Bessel's displacement method

![Two lens positions forming sharp images](assets/ch041-bessel.svg)

**Given:**

- Object–screen distance $D=100\ \text{cm}$
- Converging lens gives a sharp image at two positions $d=40\ \text{cm}$ apart

**Find:** the focal length.

**Solution:**

**Step 1 — Thin-lens relations.** With object distance $u$ and image distance $v$, $u+v=D$ and the lens equation gives:

$$uv=f(u+v)=fD$$

**Step 2 — The two positions are the two roots.** So $u$ and $v$ are roots of

$$x^2-Dx+fD=0$$

The two lens positions correspond to $u$ and $v$ interchanged (reversibility of light paths).

**Step 3 — Their difference.**

$$d=\lvert u_1-u_2\rvert=\sqrt{D^2-4fD}$$

**Step 4 — Solve for $f$.**

$$f=\frac{D^2-d^2}{4D}=\frac{10000-1600}{400}=21\ \text{cm}$$

**Check:** $d$ is real only if $D>4f$, which is the requirement for any real image on a screen ✓ ($100>84$).

Bessel's method avoids locating the lens centre or principal planes: only $D$ and $d$ matter, so it is accurate for thick lenses too.

**Answer:** $f=21$ cm.

### Problem 6.2 — A glass ball as a lens

**Given:**

- Solid glass sphere, $R=4.0\ \text{cm}$, $n=1.5$
- Parallel paraxial beam

**Find:** the image position.

**Solution:**

**Step 1 — Single-surface refraction formula.**

$$\frac{n_2}{v}-\frac{n_1}{u}=\frac{n_2-n_1}{R_s}$$

**Step 2 — Front surface** ($u=\infty$, $R_s=+R$).

$$\frac nv_1=\frac{n-1}{R}\ \Rightarrow\ v_1=\frac{nR}{n-1}=3R=12\ \text{cm}$$

**Step 3 — Object for the back surface.** This is a virtual object at distance

$$u_2=v_1-2R=R\frac{2-n}{n-1}=4\ \text{cm}$$

**Step 4 — Back surface** (glass to air, $R_s=-R$).

$$\frac1{v_2}-\frac n{u_2}=\frac{1-n}{-R}=\frac{n-1}R$$

$$v_2=\frac{R(2-n)}{2(n-1)}=2.0\ \text{cm}$$

This is beyond the back surface.

**Step 5 — Measure from the centre.**

$$v_2+R=\frac{nR}{2(n-1)}=6.0\ \text{cm}$$

**Check:** For $n=2$ the image is exactly on the back surface ($v_2=0$), a known property of "cat's-eye" retroreflector spheres ✓. For $n\to1$ the focal length diverges ✓.

**Answer:** The image is $2.0$ cm beyond the back surface ($6.0$ cm from the centre).

### Problem 6.3 — Young's slits with a film over one

**Given:**

- Slit separation $d=0.50\ \text{mm}$, screen at $D=2.0\ \text{m}$, $\lambda=600\ \text{nm}$
- Film $n=1.5$, $t=10\ \mu\text{m}$ over one slit

**Find:**

- Shift of the central fringe (distance and direction)
- Number of fringes

**Solution:**

**Step 1 — Extra optical path.**

$$(n-1)t=5.0\ \mu\text{m}$$

**Step 2 — Central fringe moves toward the covered slit** to compensate. The geometrical path difference at position $y$ is $yd/D$.

$$\frac{yd}{D}=(n-1)t\ \Rightarrow\ y=\frac{(n-1)tD}{d}=\frac{(5.0\times10^{-6})(2.0)}{5.0\times10^{-4}}=2.0\ \text{cm}$$

**Step 3 — Number of fringes.** The fringe spacing is $\lambda D/d=2.4\ \text{mm}$.

$$N=\frac{(n-1)t}{\lambda}=\frac{5.0\ \mu\text{m}}{0.60\ \mu\text{m}}=8.3$$

**Check:** $2.0\ \text{cm}/2.4\ \text{mm}=8.3$ ✓. Counting fringes that pass a reference point as a gas fills a cell on one path is a standard way to measure tiny refractive indices (a Rayleigh refractometer).

**Answer:** The central fringe moves $2.0$ cm toward the covered slit, i.e. $8.3$ fringes.

### Problem 6.4 — Newton's rings

**Given:**

- Plano-convex lens, $R=2.0\ \text{m}$, on a flat glass plate
- Sodium light, $\lambda=589\ \text{nm}$, viewed in reflection

**Find:**

- Radius of the tenth dark ring
- Effect of filling the gap with water ($n=1.33$)

**Solution:**

**Step 1 — Air gap at radius $r$** (from the sphere's sagitta).

$$t\approx\frac{r^2}{2R}$$

**Step 2 — Dark-ring condition.** One of the two reflections (at the glass plate) has a $\pi$ phase change, so dark rings occur when $2t=m\lambda$, $m=0,1,2,\dots$ (the centre is dark).

$$r_m^2=m\lambda R$$

**Step 3 — Tenth ring.**

$$r_{10}=\sqrt{10(589\times10^{-9})(2.0)}=3.43\times10^{-3}\ \text{m}=3.4\ \text{mm}$$

**Step 4 — With water.** The optical path is $2nt$, so $r_m^2=m\lambda R/n$. All radii shrink by $\sqrt n=1.15$.

$$r_{10}=2.97\ \text{mm}$$

**Check:** Rings crowd closer at larger radius since $r_m\propto\sqrt m$ ✓ (spacing $r_{m+1}-r_m\approx\sqrt{\lambda R}/2\sqrt m$).

**Answer:** $r_{10}=3.4$ mm in air and $2.97$ mm with water.

### Problem 6.5 — Optical fibre

**Given:**

- Step-index fibre, core $n_1=1.48$, cladding $n_2=1.46$
- Length $L=1.0\ \text{km}$

**Find:**

- Acceptance angle in air
- Maximum spread of travel times (modal dispersion)

**Solution:**

**Step 1 — Refraction at the entrance.** A ray entering at angle $\theta$ to the axis refracts to $\theta'$ inside.

$$\sin\theta=n_1\sin\theta'$$

**Step 2 — Guiding condition.** The angle of incidence at the core–cladding boundary is $90^\circ-\theta'$, which must exceed $\theta_c=\arcsin(n_2/n_1)$.

$$\cos\theta'\ge\frac{n_2}{n_1}\ \Rightarrow\ \sin\theta'\le\sqrt{1-\frac{n_2^2}{n_1^2}}$$

**Step 3 — Numerical aperture.**

$$NA=\sin\theta_{\max}=\sqrt{n_1^2-n_2^2}=\sqrt{2.1904-2.1316}=0.2425\ \Rightarrow\ \theta_{\max}=14.0^\circ$$

**Step 4 — Slowest ray.** It travels at the critical angle, with a path longer than the axial ray's by $1/\cos\theta'=n_1/n_2$.

$$\Delta t=\frac{n_1L}{c}\left(\frac{n_1}{n_2}-1\right)=\frac{(1.48)(1000)}{3.0\times10^8}(0.0137)=6.8\times10^{-8}\ \text{s}=68\ \text{ns}$$

**Check:** This pulse spreading limits the data rate to about $1/(2\Delta t)\sim7\ \text{Mbit/s}$ over a km, which is why single-mode fibres are used ✓.

**Answer:** $\theta_{\max}=14.0^\circ$ and $\Delta t=68$ ns over $1.0$ km.

### Problems to Solve

**6.6** A concave mirror of radius of curvature $60\ \text{cm}$ has an object $20\ \text{cm}$ from its pole. Find the image position, nature, and magnification.

**6.7** An astronomical telescope has an objective of focal length $80\ \text{cm}$ and an eyepiece of $4.0\ \text{cm}$. Find the angular magnification and the tube length for normal adjustment.

**6.8** Light of $500\ \text{nm}$ passes through a single slit of width $0.10\ \text{mm}$ onto a screen $2.0\ \text{m}$ away. Find the width of the central maximum.

**6.9** A grating has $600\ \text{lines/mm}$. For $500\ \text{nm}$ light find the highest order and the angles of all orders that appear.

**6.10** Find the minimum thickness of a magnesium fluoride coating ($n=1.38$) on glass ($n=1.5$) that minimises reflection at $550\ \text{nm}$ at normal incidence.

**6.11** A converging lens ($f_1=+10\ \text{cm}$) and a diverging lens ($f_2=-20\ \text{cm}$) are $5.0\ \text{cm}$ apart. Find the effective focal length of the combination.

---

## 7. Special Relativity

### Worked Problems

### Problem 7.1 — Cosmic-ray muons

**Given:**

- Production altitude $15\ \text{km}$, speed $0.994c$
- Mean proper lifetime $\tau=2.2\ \mu\text{s}$

**Find:** the fraction reaching sea level, with and without relativity.

**Solution:**

**Step 1 — Lorentz factor.**

$$\gamma=\frac1{\sqrt{1-0.994^2}}=9.14$$

**Step 2 — Mean decay length in the ground frame.**

$$\lambda=\gamma\beta c\tau=(9.14)(0.994)(3.00\times10^8)(2.2\times10^{-6})=6.0\times10^3\ \text{m}$$

**Step 3 — Surviving fraction with time dilation.**

$$e^{-15000/6000}=e^{-2.5}=0.082\ (\approx8\%)$$

**Step 4 — Without time dilation.** The decay length would be $\beta c\tau=656\ \text{m}$.

$$e^{-22.9}\approx10^{-10}$$

Practically none would reach the ground.

**Check (muon frame):** The atmosphere is length-contracted to $15\ \text{km}/9.14=1.64\ \text{km}$, which takes $5.5\ \mu\text{s}=2.5\tau$ to cross. This gives the same $e^{-2.5}$ ✓. Time dilation and length contraction are two descriptions of the same fact.

**Answer:** About $8\%$ reach sea level with relativity, versus $\sim10^{-10}$ without.

### Problem 7.2 — Closing speed and relative speed

**Given:**

- Earth frame: rocket A at $0.80c$ to the right, rocket B at $0.60c$ to the left

**Find:** the speed of B in A's frame.

**Solution:**

**Step 1 — Velocity addition in A's frame.** A moves at $u=0.80c$; B has $v=-0.60c$ in the Earth frame.

$$v'=\frac{v-u}{1-uv/c^2}=\frac{-0.60c-0.80c}{1-(0.80)(-0.60)}=\frac{-1.40c}{1.48}=-0.946c$$

**Check:** For $u,v\ll c$ this gives $v-u$ ✓. For $v=-c$, $v'=-c$ for any $u$ ✓.

**Answer:** B approaches A at $0.946c$ (the Newtonian answer would be $1.40c$).

### Problem 7.3 — Threshold for antiproton production

**Given:**

- Reaction $p+p\to p+p+p+\bar p$, target proton at rest

**Find:** the minimum kinetic energy of the beam proton.

**Solution:**

**Step 1 — Invariant at threshold.** All products are at rest in the CM frame, so $s=(4m)^2$.

$$s=\left(\frac{E_{\text{tot}}}{c^2}\right)^2-\left(\frac{\mathbf p_{\text{tot}}}{c}\right)^2=16m^2$$

**Step 2 — Evaluate $s$ in the lab.** Beam total energy $E$, target at rest.

$$s=\frac{(E+mc^2)^2-(pc)^2}{c^4}=\frac{E^2+2Emc^2+m^2c^4-p^2c^2}{c^4}=2m^2+\frac{2Em}{c^2}$$

**Step 3 — Solve.** Setting $s=16m^2$ gives $E=7mc^2$.

$$K=E-mc^2=6mc^2=6(938.3\ \text{MeV})=5.63\ \text{GeV}$$

**Check:** A collider with two equal beams needs only $E=2mc^2$ per beam ($K=mc^2$ each, $1.88\ \text{GeV}$ total) because the CM frame is the lab frame. That is why modern machines are colliders ✓.

**Answer:** $K_{\min}=6mc^2=5.63$ GeV.

### Problem 7.4 — Doppler shift of a galaxy

**Given:**

- Hydrogen line, rest wavelength $656.3\ \text{nm}$, observed at $700.0\ \text{nm}$

**Find:** the recession speed.

**Solution:**

**Step 1 — Relativistic Doppler formula for recession.**

$$\frac{\lambda_{\text{obs}}}{\lambda_0}=\sqrt{\frac{1+\beta}{1-\beta}}=\frac{700.0}{656.3}=1.0666$$

**Step 2 — Solve for $\beta$.**

$$\beta=\frac{1.0666^2-1}{1.0666^2+1}=\frac{0.1376}{2.1376}=0.0644$$

$$v=\beta c=1.93\times10^7\ \text{m/s}$$

**Check:** The non-relativistic estimate $\Delta\lambda/\lambda=0.0666$ gives $v=0.0666c=2.0\times10^7\ \text{m/s}$, about 3% too high ✓.

**Answer:** $v=1.93\times10^7$ m/s ($0.0644c$).

### Problem 7.5 — Pion decay

**Given:**

- Charged pion at rest ($M=139.57\ \text{MeV}/c^2$) decays to a muon ($m_\mu=105.66\ \text{MeV}/c^2$) and a massless neutrino

**Find:** the muon's kinetic energy and momentum.

**Solution:**

**Step 1 — Momentum conservation.**

$$p_\mu=p_\nu=\frac{E_\nu}{c}$$

**Step 2 — Energy conservation.** $E_\mu+E_\nu=M$ with $E_\mu^2=E_\nu^2+m_\mu^2$.

$$(M-E_\nu)^2=E_\nu^2+m_\mu^2$$

**Step 3 — Neutrino energy.**

$$E_\nu=\frac{M^2-m_\mu^2}{2M}=\frac{19480-11163}{279.1}=29.79\ \text{MeV}$$

**Step 4 — Muon.**

$$E_\mu=M-E_\nu=109.78\ \text{MeV}$$

$$K_\mu=E_\mu-m_\mu=4.12\ \text{MeV},\qquad p_\mu=29.79\ \text{MeV}/c$$

**Check:** $E_\mu^2-(p_\mu c)^2=109.78^2-29.79^2=12052-887=11165\ \text{MeV}^2$, matching $m_\mu^2=11163$ ✓.

**Answer:** $K_\mu=4.12$ MeV and $p_\mu=29.79$ MeV/$c$.

### Problems to Solve

**7.6** A traveller flies at $0.60c$ to a star $3.0\ \text{light-years}$ away (in the Earth frame) and back immediately. How much does each of the traveller and the stay-at-home twin age?

**7.7** A rod of proper length $2.0\ \text{m}$ makes an angle of $30^\circ$ with the $x$-axis in its rest frame. It moves at $0.80c$ along $x$. Find its length and angle in the lab frame.

**7.8** An electron has kinetic energy $5.0\ \text{MeV}$. Find its speed.

**7.9** The Sun radiates $3.83\times10^{26}\ \text{W}$. Find the rate of mass loss and the fraction of the Sun's mass ($1.99\times10^{30}\ \text{kg}$) radiated in $10^{10}\ \text{years}$.

**7.10** Light travels in water ($n=1.33$) flowing at $2.0\ \text{m/s}$ along the light's direction. Using relativistic velocity addition, find the increase in the light's speed relative to the lab.

**7.11** A police radar emits $24\ \text{GHz}$ and receives an echo from a car approaching at $30\ \text{m/s}$. Find the beat frequency between the emitted and the reflected waves.

---

## 8. Quantum, Atomic and Nuclear Physics

### Worked Problems

### Problem 8.1 — Photoelectric effect

**Given:**

- Ultraviolet light, $\lambda=250\ \text{nm}$
- Work function $\phi=4.3\ \text{eV}$

**Find:**

- Maximum kinetic energy
- Stopping potential
- Threshold wavelength

**Solution:**

**Step 1 — Photon energy.**

$$E=\frac{hc}{\lambda}=\frac{1239.8}{250}=4.96\ \text{eV}$$

**Step 2 — Einstein's equation.**

$$K_{\max}=E-\phi=4.96-4.3=0.66\ \text{eV}$$

$$V_s=0.66\ \text{V}$$

**Step 3 — Threshold wavelength.**

$$\lambda_0=\frac{hc}{\phi}=\frac{1239.8}{4.3}=288\ \text{nm}$$

**Check:** Doubling the intensity doubles the *number* of photoelectrons but leaves $V_s$ unchanged. Classical wave theory could not explain this ✓. Also $\lambda=250\ \text{nm}<\lambda_0$, as required.

**Answer:** $K_{\max}=0.66$ eV, $V_s=0.66$ V, $\lambda_0=288$ nm.

### Problem 8.2 — Muonic hydrogen

**Given:**

- Negative muon $m_\mu=206.77\,m_e$ bound to a proton $m_p=1836.15\,m_e$

**Find:** the ground-state radius and binding energy.

**Solution:**

**Step 1 — Reduced mass** (the Bohr model depends on it).

$$\mu=\frac{m_\mu m_p}{m_\mu+m_p}=\frac{(206.77)(1836.15)}{2042.92}m_e=185.84\,m_e$$

**Step 2 — Radius scales as $1/\mu$.**

$$a=\frac{a_0}{185.84}=\frac{5.292\times10^{-11}\ \text{m}}{185.84}=2.85\times10^{-13}\ \text{m}$$

**Step 3 — Energy scales as $\mu$.**

$$E=185.84\times13.6\ \text{eV}=2.53\ \text{keV}$$

**Check:** The orbit radius is $285\ \text{fm}$, only about $340$ times the proton's radius ($\sim0.84\ \text{fm}$) and $186$ times smaller than in ordinary hydrogen. The muon is close enough that its energy levels are measurably sensitive to the proton's size ✓.

**Answer:** $a=2.85\times10^{-13}$ m and $E=2.53$ keV.

### Problem 8.3 — Electron in a box

**Given:**

- Electron in a 1-D box of width $L=0.50\ \text{nm}$

**Find:**

- Ground-state energy
- Wavelength of the photon absorbed in $n=1\to2$

**Solution:**

**Step 1 — Standing de Broglie waves.** $L=n\lambda/2$, so $p_n=h/\lambda=nh/2L$.

$$E_n=\frac{p_n^2}{2m}=\frac{n^2h^2}{8mL^2}$$

**Step 2 — Ground state.**

$$E_1=\frac{(6.626\times10^{-34})^2}{8(9.109\times10^{-31})(0.50\times10^{-9})^2}=2.41\times10^{-19}\ \text{J}=1.50\ \text{eV}$$

**Step 3 — Transition $1\to2$.**

$$E_2-E_1=3E_1=4.51\ \text{eV}$$

$$\lambda=\frac{1239.8}{4.51}=275\ \text{nm}\ (\text{ultraviolet})$$

**Check:** Confinement to $0.5\ \text{nm}$ gives $p\sim h/2L\sim6.6\times10^{-25}\ \text{kg·m/s}$ and $K\sim p^2/2m\sim1\ \text{eV}$, the right order of magnitude ✓.

**Answer:** $E_1=1.50$ eV and $\lambda=275$ nm.

### Problem 8.4 — A radioactive chain

**Given:**

- Nuclide 1 (half-life $10\ \text{h}$) decays to nuclide 2 (half-life $2.0\ \text{h}$), which decays to a stable nuclide
- Initially only nuclide 1

**Find:** the time at which the number of nuclide 2 is greatest.

**Solution:**

**Step 1 — Decay constants.**

$$\lambda_1=\frac{\ln2}{10}=0.0693\ \text{h}^{-1},\qquad\lambda_2=\frac{\ln2}{2}=0.347\ \text{h}^{-1}$$

**Step 2 — Bateman solution.**

$$N_2(t)=N_1(0)\frac{\lambda_1}{\lambda_2-\lambda_1}\left(e^{-\lambda_1t}-e^{-\lambda_2t}\right)$$

**Step 3 — Maximum.** $\mathrm dN_2/\mathrm dt=0$ means $\lambda_1N_1=\lambda_2N_2$ (equal activities).

$$\lambda_1e^{-\lambda_1t}=\lambda_2e^{-\lambda_2t}$$

$$t_{\max}=\frac{\ln(\lambda_2/\lambda_1)}{\lambda_2-\lambda_1}=\frac{\ln5}{0.2773\ \text{h}^{-1}}=5.80\ \text{h}$$

**Check:** At the maximum the two activities are equal ✓. Later, the daughter's activity settles to a constant multiple $\lambda_2/(\lambda_2-\lambda_1)=1.25$ of the parent's and declines with the *parent's* half-life (transient equilibrium).

**Answer:** $t_{\max}=5.80$ h.

### Problem 8.5 — Deuterium–tritium fusion

**Given:**

- Atomic masses: $^2$H $=2.014102\ \text{u}$, $^3$H $=3.016049\ \text{u}$, $^4$He $=4.002603\ \text{u}$, $n=1.008665\ \text{u}$
- $1\ \text{u}=931.494\ \text{MeV}/c^2$
- Reaction: $\text{D}+\text{T}\to{}^4\text{He}+n$

**Find:**

- Energy released
- The neutron's share

**Solution:**

**Step 1 — Mass defect.**

$$\Delta m=(2.014102+3.016049)-(4.002603+1.008665)=0.018883\ \text{u}$$

**Step 2 — Energy released.** Atomic masses are right here: the electrons balance.

$$Q=0.018883\times931.494=17.59\ \text{MeV}$$

**Step 3 — Share the energy.** For a reaction starting at rest (non-relativistic), $p_\alpha=p_n$, so the energies split inversely to the masses.

$$K_n=Q\frac{m_\alpha}{m_\alpha+m_n}=17.59\times\frac{4.0026}{5.0113}=14.05\ \text{MeV}$$

$$K_\alpha=17.59-14.05=3.54\ \text{MeV}$$

**Check:** The fast neutron carries about 80% of the energy; this is the energy a fusion reactor extracts as heat in a surrounding blanket ✓.

**Answer:** $Q=17.59$ MeV, with $K_n=14.05$ MeV and $K_\alpha=3.54$ MeV.

### Problems to Solve

**8.6** X-rays of wavelength $0.0711\ \text{nm}$ are Compton scattered through $90^\circ$. Find the wavelength shift, the scattered wavelength, and the electron's kinetic energy.

**8.7** Find the shortest wavelength of the Balmer series of hydrogen.

**8.8** An electron is confined to a region of width $0.10\ \text{nm}$. Use $\Delta p\ge\hbar/2\Delta x$ to estimate the minimum kinetic energy ($\Delta p^2/2m$).

**8.9** Find the activity of $1.0\ \text{g}$ of $^{226}$Ra (half-life $1600\ \text{years}$).

**8.10** $^{56}$Fe has atomic mass $55.934936\ \text{u}$. Find its total binding energy and the binding energy per nucleon (use $m_H=1.007825\ \text{u}$, $m_n=1.008665\ \text{u}$).

**8.11** An X-ray tube operates at $40\ \text{kV}$. Find the shortest wavelength of the emitted continuous spectrum.

---

## Answer Key

### Section 1 — Thermal Physics

- **1.6** (a) $W=RT\ln4=3.46\ \text{kJ}$.
  - (b) $T_f=300(4)^{0.4}=522\ \text{K}$.
  - (b) $W=C_V\Delta T=\tfrac52R(222\ \text{K})=4.62\ \text{kJ}$.
  - *Hint:* for an adiabat, $TV^{\gamma-1}$ is constant.
- **1.7** $h=RT\ln2/(Mg)=5.7\ \text{km}$.
- **1.8** $\text{COP}=T_c/(T_h-T_c)=263/35=7.5$.
  - Minimum power: $P=500/7.5=66.5\ \text{W}$.
- **1.9** Balance $4\pi r^2\sigma T^4=\pi r^2S$.
  - $T=(S/4\sigma)^{1/4}=278\ \text{K}$.
- **1.10** $T=mv^2/3k\approx1.0\times10^4\ \text{K}$.
  - Hydrogen escapes at lower $T$ because the high-speed tail of the Maxwell distribution is occupied.
  - Escape also happens from the cold upper atmosphere over billions of years.
- **1.11** $\eta=1-9^{-0.4}=0.585$.
  - *Hint:* $Q_{\text{in}}$ and $Q_{\text{out}}$ are along isochores, so $\eta=1-T_1/T_2$.
  - *Hint:* the adiabats give $T_1/T_2=(V_2/V_1)^{\gamma-1}$.

### Section 2 — Electrostatics

- **2.6** $\omega=\sqrt{pE/I}=\sqrt5=2.24\ \text{rad/s}$.
  - $p=qd=2\times10^{-11}\ \text{C·m}$.
  - $I=2m(d/2)^2=2\times10^{-7}\ \text{kg·m}^2$.
- **2.7** $C=4\pi\varepsilon_0\dfrac{ab}{b-a}=14.8\ \text{pF}$.
- **2.8** $a=\dfrac{3ke^2}{5m_ec^2}=1.69\times10^{-15}\ \text{m}$.
- **2.9** $C'/C=6/4=1.5$.
  - *Hint:* the slab is a pair of capacitors in series with its thickness removed: $d_{\text{eff}}=4\ \text{mm}$.
- **2.10** $v=\sqrt{kq^2/(md)}=6.0\ \text{m/s}$ each.
  - *Hint:* total energy $kq^2/d=2\cdot\tfrac12mv^2$.
- **2.11** $E=\dfrac{kQ}{a(a+L)}=900\ \text{V/m}$ (along the rod's axis, away from the rod).
  - *Hint:* integrate $k\,\mathrm dq/x^2$.

### Section 3 — DC Circuits

- **3.6** $R/2=4.0\ \Omega$.
  - *Hint:* the other two vertices are at the same potential by symmetry, so the bridge resistor carries no current.
- **3.7** $500\parallel10\,000=476\ \Omega$.
  - This is a $4.8\%$ reduction.
- **3.8** $V=\dfrac{\varepsilon_1/r_1+\varepsilon_2/r_2}{1/r_1+1/r_2+1/R}=9.85\ \text{V}$.
  - $I=4.92\ \text{A}$.
  - *Hint:* Millman's theorem.
- **3.9** $V_f=40\ \text{V}$.
  - Energy lost $=\tfrac12\dfrac{C_1C_2}{C_1+C_2}V_0^2=12\ \text{mJ}$.
- **3.10** $4.0\ \Omega$ ($6\ \Omega\parallel12\ \Omega$).
- **3.11** $R_{\text{hot}}=V^2/P=529\ \Omega$.
  - $\Delta T=(R_{\text{hot}}/R_0-1)/\alpha\approx2.7\times10^3\ \text{K}$, so $T\approx2.7\times10^3\ ^\circ\text{C}$.
  - This is a rough estimate, since $\alpha$ is not constant.

### Section 4 — Magnetism and Induction

- **4.6** $v=eBr/m=4.31\times10^7\ \text{m/s}$ ($0.14c$).
  - $K=9.7\ \text{MeV}$.
  - $f=eB/2\pi m=22.9\ \text{MHz}$.
- **4.7** $\tau=NIAB=0.072\ \text{N·m}$.
- **4.8** $\mathcal E=\tfrac12B\omega R^2=1.26\ \text{V}$ ($\omega=126\ \text{rad/s}$).
- **4.9** $L=\mu_0N^2A/2\pi r=0.25\ \text{mH}$.
- **4.10** $\mathcal E_{\max}=A\omega B_0=\pi(0.05)^2(100)(0.20)=0.157\ \text{V}$.
- **4.11** $V_H=\dfrac{IB}{net}=2.9\ \mu\text{V}$.
  - *Hint:* $V_H=vBw$ with $I=nevwt$.

### Section 5 — AC

- **5.6** $X_L=37.7\ \Omega$ and $Z=48.2\ \Omega$.
  - $I=2.49\ \text{A}$.
  - The current lags by $51.5^\circ$.
- **5.7** $X_C=318\ \Omega$ and $I=0.723\ \text{A}$.
- **5.8** $f_0=159\ \text{Hz}$.
  - $Q=\omega_0L/R=20$.
- **5.9** Turns ratio $19.2:1$.
  - $P=24\ \text{W}$, $I_p=0.104\ \text{A}$.
- **5.10** $P=\dfrac{10^2+5^2/2}{5}=22.5\ \text{W}$.
  - *Hint:* the cross-term averages to zero.
- **5.11** $T=2\pi\sqrt{LC}=6.28\ \text{ms}$.
  - $I_{\max}=V\sqrt{C/L}=0.20\ \text{A}$.
  - $E=\tfrac12CV^2=10\ \text{mJ}$.

### Section 6 — Optics

- **6.6** $f=30\ \text{cm}$ and $v=-60\ \text{cm}$ (virtual, behind the mirror).
  - $m=+3$ (upright, magnified).
- **6.7** $M=f_o/f_e=20$.
  - Tube length $84\ \text{cm}$.
- **6.8** Width $=2\lambda L/a=2.0\ \text{cm}$.
- **6.9** $d=1.667\ \mu\text{m}$ and $m_{\max}=3$.
  - $\theta_1=17.5^\circ$, $\theta_2=36.9^\circ$, $\theta_3=64.2^\circ$.
- **6.10** $t=\lambda/(4n)=99.6\ \text{nm}$.
  - Both reflections have a $\pi$ shift since $1<1.38<1.5$.
- **6.11** $\dfrac1f=\dfrac1{f_1}+\dfrac1{f_2}-\dfrac d{f_1f_2}=0.075\ \text{cm}^{-1}$.
  - So $f=13.3\ \text{cm}$.

### Section 7 — Relativity

- **7.6** Traveller: $2\times3.0/(0.6\gamma)=8.0\ \text{yr}$ ($\gamma=1.25$).
  - Stay-at-home twin: $10\ \text{yr}$.
- **7.7** $L_x=2\cos30^\circ/\gamma=1.039\ \text{m}$ ($\gamma=1.667$) and $L_y=1.0\ \text{m}$.
  - $L=1.44\ \text{m}$ at $43.9^\circ$ to the $x$-axis.
- **7.8** $\gamma=1+5.0/0.511=10.78$.
  - $v=0.9957c$.
- **7.9** $\dot m=P/c^2=4.26\times10^9\ \text{kg/s}$.
  - Fraction $=\dot m\,t/M=6.8\times10^{-4}$ (0.068%).
- **7.10** $\Delta v=v(1-1/n^2)=2.0(0.435)=0.87\ \text{m/s}$ (Fresnel drag).
- **7.11** $\Delta f=2fv/c=4.8\ \text{kHz}$.

### Section 8 — Quantum and Nuclear

- **8.6** $\Delta\lambda=h/mc\,(1-\cos90^\circ)=2.43\ \text{pm}$.
  - $\lambda'=73.5\ \text{pm}$.
  - $K_e=hc(1/\lambda-1/\lambda')\approx0.58\ \text{keV}$.
- **8.7** $\lambda=364.6\ \text{nm}$ (series limit, $n\to\infty$ to $n=2$).
- **8.8** $\Delta p=5.27\times10^{-25}\ \text{kg·m/s}$.
  - $K\approx0.95\ \text{eV}$.
- **8.9** $N=2.67\times10^{21}$.
  - $\lambda=1.37\times10^{-11}\ \text{s}^{-1}$.
  - $A=3.7\times10^{10}\ \text{Bq}$ ($=1\ \text{Ci}$).
- **8.10** $\Delta m=26(1.007825)+30(1.008665)-55.934936=0.5285\ \text{u}$.
  - $B=492.3\ \text{MeV}$.
  - $B/A=8.79\ \text{MeV/nucleon}$.
- **8.11** $\lambda_{\min}=hc/eV=1239.8/40000=0.0310\ \text{nm}$ (Duane–Hunt law).
