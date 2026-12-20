# Chapter 26 — DC Circuits and Kirchhoff's Rules
*Grade 12*

## Learning Goals
By the end of this chapter you will be able to:
- Derive and use the rules for resistors and capacitors in series and parallel, and reduce series–parallel networks.
- State Kirchhoff's junction and loop rules, justify them from conservation of charge and energy, and solve multi-loop circuits.
- Analyse the Wheatstone bridge, the meter bridge and the potentiometer, and explain why a null method is accurate.
- Convert a galvanometer into an ammeter or voltmeter and calculate the loading error of real meters.
- Use symmetry, equipotential nodes, recursive (self-similar) reasoning and the delta–star transformation to find equivalent resistance of complicated networks.
- Derive the charging and discharging transients of an RC circuit, including the energy balance.
- Prove the maximum power transfer theorem and apply it, with the efficiency trade-off.
- Choose the best arrangement of identical cells (series, parallel, grid) for a given load.

## Key Terms
**series**, **parallel**, **equivalent resistance**, **junction (node)**, **branch**, **loop**, **Kirchhoff's junction rule**, **Kirchhoff's loop rule**, **Wheatstone bridge**, **meter bridge**, **potentiometer**, **galvanometer**, **shunt**, **multiplier**, **delta–star transformation**, **time constant**, **transient**, **maximum power transfer**, **Thevenin equivalent**.

---

## 1. Series and Parallel Combinations

A **circuit** is a closed conducting path containing sources and loads. Most practical networks are built from two basic connections.

### 1.1 Resistors in series

Resistors are in **series** when the *same current* passes through each, one after another. If $I$ flows through $R_1,R_2,\dots$ the potential drops add:

$$V = IR_1 + IR_2 + \cdots = I(R_1+R_2+\cdots)\quad\Longrightarrow\quad R_{s} = R_1+R_2+\cdots+R_n. \tag{26.1}$$

The equivalent resistance exceeds the largest resistance. The voltage divides in proportion to resistance (**voltage divider**):

$$V_k = V\,\frac{R_k}{R_1+\cdots+R_n}. \tag{26.2}$$

### 1.2 Resistors in parallel

Resistors are in **parallel** when they are connected between the *same two nodes*, so the same voltage $V$ is across each. Charge conservation at the node gives $I = I_1+I_2+\cdots = V/R_1+V/R_2+\cdots$, so

$$\frac1{R_p} = \frac1{R_1}+\frac1{R_2}+\cdots+\frac1{R_n}. \tag{26.3}$$

The equivalent resistance is smaller than the smallest. For two resistors $R_p = \dfrac{R_1R_2}{R_1+R_2}$ (product over sum). Current divides *inversely* with resistance (**current divider**): $I_k = I\dfrac{R_p}{R_k}$; for two branches $I_1 = I\dfrac{R_2}{R_1+R_2}$. In terms of conductance $G=1/R$, parallel conductances add.

**Why it works.** Adding a branch in parallel offers an additional path, so more total current flows at the same voltage: resistance drops. Adding in series lengthens a single path, so it rises. This is the same reasoning as $R=\rho L/A$: series is like adding length, parallel like adding area.

**Household wiring** is parallel: each appliance sees the full mains voltage and works independently; switching on more devices draws more current from the supply (which is why fuses and circuit breakers are placed in series with the supply).

### 1.3 Capacitors (reminder from [Chapter 24](024-capacitors.md))

Capacitors combine in the *opposite* manner: in parallel $C_p=\sum C_k$ (areas add) and in series $1/C_s=\sum 1/C_k$ (plate separations add). Note that capacitors in series hold the *same charge*, in parallel the *same voltage* — the exact analogue of "same current" and "same voltage" for resistors.

### 1.4 Reducing a network step by step

1. Find a pair of resistors that are clearly in series or parallel and replace them with their equivalent.
2. Redraw and repeat until a single resistance remains.
3. Work back: find the total current, then the voltages across and the currents through the earlier combinations.

Power adds simply: the total power supplied by the source equals the sum of $I_k^2R_k$ over all resistors (energy conservation).

---

## 2. Kirchhoff's Rules

Many circuits (with two or more sources, or bridges) cannot be reduced by series–parallel rules. Gustav Kirchhoff (1845) gave two general rules.

![Two-loop circuit used to illustrate the rules](assets/ch026-kirchhoff.svg)

### 2.1 Junction rule (current law, KCL)

At any junction, the algebraic sum of currents is zero:

$$\sum I_{in} = \sum I_{out}. \tag{26.4}$$

*Justification:* in steady state, charge does not accumulate at a node ($\oint\vec J\cdot d\vec A=0$, [Chapter 25](025-current-electricity.md)).

### 2.2 Loop rule (voltage law, KVL)

Around any closed loop, the algebraic sum of potential changes is zero:

$$\sum \Delta V = 0. \tag{26.5}$$

*Justification:* the electrostatic field (and the steady field in a circuit) is conservative: $\oint\vec E\cdot d\vec l=0$, so a charge that returns to its starting point has the same potential energy. (If the magnetic flux through the loop changes, the rule is modified; see [Chapter 29](029-induction.md).)

### 2.3 Sign conventions

Choose a direction for each branch current (any direction; a negative answer just means the opposite). Traverse a loop in a chosen sense:

| Element, traversed... | Change in potential |
|---|---|
| through a resistor, *with* the current | $-IR$ |
| through a resistor, *against* the current | $+IR$ |
| through a source from $-$ to $+$ terminal | $+\mathcal{E}$ |
| through a source from $+$ to $-$ terminal | $-\mathcal{E}$ |

(Real source internal resistance $r$ is treated as an extra resistor in series.)

### 2.4 Strategy

1. Label every branch current; mark the direction arbitrarily.
2. Write the junction rule at $(N-1)$ of $N$ nodes (the last is redundant).
3. Write loop equations for independent loops (each new loop must include a branch not in earlier loops), until the number of equations equals the number of unknown currents.
4. Solve. A negative current means the actual direction is opposite to the assumed one.
5. Check with a loop you did not use, or with power conservation: $\sum\mathcal{E}I = \sum I^2R$.

### 2.5 Node-voltage shortcut

For circuits with two nodes joined by several branches (as in the figure), let node $b$ be the reference. Each branch current into node $a$ is $(\mathcal{E}_k-V_a)/R_k$ and the junction rule gives directly

$$V_a = \frac{\sum_k \mathcal{E}_k/R_k}{\sum_k 1/R_k}\qquad(\text{Millman's theorem}). \tag{26.6}$$

For a branch with no source, $\mathcal{E}_k=0$ but its conductance still counts in the denominator.

---

## 3. The Wheatstone Bridge

Four resistors $P,Q,R,S$ are connected in a diamond, with a battery across one diagonal (A–C) and a galvanometer across the other (B–D).

![Wheatstone bridge](assets/ch026-wheatstone.svg)

**Balance condition.** Suppose the galvanometer current is zero. Then points B and D are at the same potential, and the same current $I_1$ flows through $P$ and $R$ (no current diverted at B), and $I_2$ through $Q$ and $S$. Equal potential drops from A to B and A to D give $I_1P = I_2Q$; from B to C and D to C: $I_1R = I_2S$. Dividing,

$$\boxed{\frac PQ = \frac RS}. \tag{26.7}$$

This holds regardless of the battery EMF and the galvanometer resistance. Because the instrument is only used to detect *zero* current, its calibration does not matter; the accuracy depends on the known resistors. This is a **null method**.

**Unknown resistance.** If $P,Q$ are known ratio arms and $R$ is a calibrated variable resistance, the unknown $S = RQ/P$.

**Sensitivity.** The bridge is most sensitive when all four arms are of similar size and the galvanometer resistance matches the bridge's Thevenin resistance. For a small imbalance see Level C problem 3.

### 3.1 Meter bridge (slide-wire bridge)

A practical Wheatstone bridge uses a uniform wire AC, 100 cm long, as the ratio arms: a known resistance $R$ is in the left gap, an unknown $X$ in the right gap, and a sliding jockey touches the wire at D. At balance with the jockey at distance $l$ from the left end:

$$\frac{R}{X} = \frac{\rho\,l/A}{\rho(100-l)/A} = \frac{l}{100-l}\quad\Longrightarrow\quad X = R\,\frac{100-l}{l}. \tag{26.8}$$

(The wire resistances are proportional to lengths because the wire is uniform.) *Best accuracy* when $l\approx50$ cm, because the fractional error in $X$ from an error $\Delta l$ is $\Delta X/X = \Delta l/[l(100-l)/100]$, which is smallest when $l(100-l)$ is maximum. **End corrections** (resistance of the copper strips) are eliminated by interchanging $R$ and $X$ and averaging. Do not hold the jockey down long, to avoid heating the wire and changing its resistance.

---

## 4. The Potentiometer

A **potentiometer** is a long uniform wire (say 10 m, in several folds) carrying a steady current from a driver cell with a series rheostat. Since $I$ is the same along the wire, the potential drop is proportional to length: a uniform **potential gradient**

$$k = \frac{IR_w}{L} = \frac{V_{wire}}{L}\quad(\text{V/m}). \tag{26.9}$$

A cell of EMF $\mathcal{E}$ is connected through a galvanometer so that its positive terminal goes to the end where the driver's positive is connected. The jockey slides until the galvanometer shows no deflection, at length $l$: at that point no current flows from the cell, so its terminal voltage equals its EMF:

$$\mathcal{E} = kl. \tag{26.10}$$

**Why a potentiometer beats a voltmeter.** A voltmeter draws current and measures $\mathcal{E}-Ir$ rather than $\mathcal{E}$. At the null point of a potentiometer no current is drawn, so it effectively has infinite resistance.

**Comparing EMFs.** With the same $k$, $\mathcal{E}_1/\mathcal{E}_2 = l_1/l_2$.

**Internal resistance.** Find the null length $l_1$ for the open cell (EMF). Now connect a resistor $R$ across the cell and find the null $l_2$ for its terminal voltage $V = kl_2$. With $V = \mathcal{E}R/(R+r)$,

$$\frac{\mathcal{E}}{V} = \frac{l_1}{l_2} = \frac{R+r}{R}\ \Longrightarrow\ r = R\,\frac{l_1-l_2}{l_2}. \tag{26.11}$$

**Sensitivity** improves by lowering $k$ (a smaller gradient means a given error in $l$ corresponds to a smaller error in $\mathcal{E}$), by lengthening the wire, and by reducing driver current with a bigger series resistance. The EMF measured must be less than the total voltage across the wire.

---

## 5. Ammeters and Voltmeters

A **moving-coil galvanometer** (see [Chapter 27](027-magnetic-force.md)) deflects fully when a current $I_g$ (typically 50 μA to a few mA) flows through its coil of resistance $G$. Alone it can only measure tiny currents or voltages ($I_gG$ is of order 0.1 V).

### 5.1 Converting to an ammeter

An ammeter must be placed *in series* with the circuit and must disturb it as little as possible, so it needs *very low resistance*. Connect a small **shunt** resistance $S$ in parallel with the galvanometer. For full-scale current $I$, the galvanometer takes $I_g$ and the shunt takes $I-I_g$, with equal voltage:

$$I_gG = (I-I_g)S\ \Longrightarrow\ S = \frac{I_gG}{I-I_g}. \tag{26.12}$$

The ammeter's resistance is $R_A = \dfrac{GS}{G+S}\approx S$ — far smaller than $G$. An *ideal* ammeter has $R_A=0$.

### 5.2 Converting to a voltmeter

A voltmeter is connected *in parallel* with the component, and must draw very little current, so it needs *very high resistance*. Add a **multiplier** resistor $R_m$ in series with the galvanometer. For full-scale voltage $V$:

$$V = I_g(G+R_m)\ \Longrightarrow\ R_m = \frac V{I_g}-G. \tag{26.13}$$

The voltmeter's resistance is $R_V = G+R_m = V/I_g$. An *ideal* voltmeter has $R_V=\infty$. The ratio $R_V/V=1/I_g$ (ohms per volt) is a measure of quality.

### 5.3 Loading error

Real meters disturb the circuit. A voltmeter of finite resistance across a resistor $R$ replaces $R$ by $RR_V/(R+R_V)$ and lowers the voltage; an ammeter in a branch adds $R_A$. When measuring $R=V/I$ with both meters, the choice of connection matters (Level C problem 7).

**Ohmmeter** (qualitative): a galvanometer in series with a battery and a variable resistor. Shorted leads give full-scale deflection (zero ohm) and open leads give zero deflection (infinite ohms), so the scale is non-linear and reversed.

---

## 6. Equivalent Resistance of Difficult Networks

Many networks that look hard collapse if you spot structure.

### 6.1 Symmetry and equipotential points

If a network is symmetric about the entry–exit axis, points that are mirror images are at the same potential, so any resistor joining them carries no current and can be removed (or the nodes can be merged, since they are at equal potential). Typical clues: balanced bridges, cubes, tetrahedra.

**Wire cube (each edge $R$).** Inject current $I$ at corner A and take it out at the opposite corner. By symmetry the three neighbours of A are equipotential, as are the next three. The current splits $I/3$ per edge from A; each neighbour then splits between two edges: $I/6$ per edge; and $I/6$ per edge into the last corner:

First stage voltage drop is $(I/3)R$; second stage (each of 6 edges carries $I/6$) drop is $(I/6)R$; third stage (6 edges, each carrying $I/6$) drop is $(I/6)R$, since the six edges between the two levels are in parallel with $I/6$ each. Therefore

$$R_{AB(\text{opposite})} = \frac R3+\frac R6+\frac R6 = \frac56R. \tag{26.14}$$

Other pairs follow similarly. For adjacent corners, a quick route is Foster's theorem: for a network of equal resistors, the sum of the effective resistances across all edges equals $(N-1)R$; the cube has $N=8$ nodes and 12 equivalent edges, so each edge has $R_{eff}=7R/12$. (The face-diagonal value is $\tfrac34R$.)

### 6.2 Infinite and self-similar networks

If removing one repeated section leaves an identical network, then the equivalent resistance $x$ obeys a self-consistency equation. For the ladder of the figure (series arm $R$, shunt arm $R$):

$$x = R + \frac{Rx}{R+x}\ \Longrightarrow\ x^2 - Rx - R^2 = 0\ \Longrightarrow\ x=\frac{1+\sqrt5}{2}R\approx1.618R. \tag{26.15}$$

The negative root is rejected. The golden ratio appears! Since adding sections only adds resistance, the sequence of finite ladders converges to this value.

![Infinite ladder network](assets/ch026-ladder.svg)

### 6.3 Delta–star transformation

A group of three resistors forming a triangle (**delta**) between nodes A, B, C can be replaced by three resistors meeting at a central node (**star**) without changing anything outside, provided the resistance between each pair of terminals is the same.

![Delta and star networks](assets/ch026-delta-star.svg)

**Derivation.** Equate resistances between each pair, with the third terminal floating. With $\Sigma = R_{AB}+R_{BC}+R_{CA}$:

$$R_A+R_B = \frac{R_{AB}(R_{BC}+R_{CA})}{\Sigma},\quad R_B+R_C = \frac{R_{BC}(R_{AB}+R_{CA})}{\Sigma},\quad R_A+R_C = \frac{R_{CA}(R_{AB}+R_{BC})}{\Sigma}.$$

Adding all three and halving: $R_A+R_B+R_C = \dfrac{R_{AB}R_{BC}+R_{BC}R_{CA}+R_{CA}R_{AB}}{\Sigma}$. Subtracting the second equation gives

$$R_A=\frac{R_{AB}R_{CA}}{\Sigma},\quad R_B=\frac{R_{AB}R_{BC}}{\Sigma},\quad R_C=\frac{R_{BC}R_{CA}}{\Sigma}. \tag{26.16}$$

*Rule:* each star resistor equals the product of the two delta resistors touching that node divided by the sum of all three. Conversely (star to delta): $R_{AB} = \dfrac{R_AR_B+R_BR_C+R_CR_A}{R_C}$, and so on. For equal arms, $R_Y = R_\Delta/3$.

This lets one solve an *unbalanced* bridge as a series–parallel circuit (Worked Example 9).

---

## 7. RC Circuits: Charging and Discharging

When a capacitor is charged or discharged through a resistor, current and voltages change with time. These **transients** are exponential.

![Charging and discharging of a capacitor](assets/ch026-rc-curves.svg)

### 7.1 Charging

A resistor $R$, an uncharged capacitor $C$ and a battery $\mathcal{E}$ are joined in series at $t=0$. Apply the loop rule with instantaneous charge $q$ and current $I = dq/dt$:

$$\mathcal{E} - IR - \frac qC = 0\ \Longrightarrow\ R\frac{dq}{dt} = \mathcal{E}-\frac qC = \frac{C\mathcal{E}-q}{C}.$$

Separate variables and integrate from $q=0$ at $t=0$:

$$\int_0^q\frac{dq'}{C\mathcal{E}-q'} = \int_0^t\frac{dt'}{RC}\ \Longrightarrow\ -\ln\frac{C\mathcal{E}-q}{C\mathcal{E}} = \frac t{RC}.$$

$$q(t)=C\mathcal{E}\bigl(1-e^{-t/\tau}\bigr),\qquad \tau = RC. \tag{26.17}$$

Then $V_C = \mathcal{E}(1-e^{-t/\tau})$ and $I = \dfrac{dq}{dt} = \dfrac{\mathcal{E}}{R}e^{-t/\tau}$, $V_R = \mathcal{E}e^{-t/\tau}$.

**Time constant.** $\tau=RC$ (units: $\Omega\cdot\text{F}=\text{s}$) is the time for the capacitor to reach $1-1/e=63.2\%$ of its final charge (or the current to fall to $1/e=36.8\%$). After $2\tau$: 86.5%; $3\tau$: 95.0%; $5\tau$: 99.3%; reaching 90% takes $\tau\ln10=2.30\tau$; half-way takes $0.693\tau$.

**Behaviour at the extremes.** At $t=0$ the uncharged capacitor acts like a *short circuit* (a wire): $I_0=\mathcal{E}/R$. At $t\to\infty$ it acts like an *open circuit* with $V_C=\mathcal{E}$ and zero current. These two limits solve many circuit problems without any differential equations.

### 7.2 Discharging

A capacitor holding $Q_0$ is connected across $R$ (no battery): $IR + q/C=0$ with $I = -dq/dt$ (the charge decreases),

$$\frac{dq}{dt} = -\frac{q}{RC}\ \Longrightarrow\ q(t) = Q_0e^{-t/\tau},\quad I(t) = \frac{Q_0}{RC}e^{-t/\tau}. \tag{26.18}$$

### 7.3 Energy

During charging the battery delivers $\int\mathcal{E}I\,dt = \mathcal{E}Q = C\mathcal{E}^2$. Energy stored finally is $\tfrac12C\mathcal{E}^2$. The heat in the resistor:

$$\int_0^\infty I^2R\,dt = \frac{\mathcal{E}^2}{R}\int_0^\infty e^{-2t/RC}\,dt = \frac{\mathcal{E}^2}{R}\cdot\frac{RC}2 = \tfrac12C\mathcal{E}^2.$$

Exactly **half** the battery's energy is dissipated regardless of the value of $R$ (a smaller $R$ just makes it dissipate faster). Applications: timers, camera flashes, pacemakers, debouncing of switches, filters ([Chapter 30](030-ac-circuits.md)).

### 7.4 Circuits with more than one resistor

Use the **Thevenin trick**: replace everything the capacitor sees by an equivalent source $\mathcal{E}_{th}$ in series with $R_{th}$, and then $V_C$ approaches $\mathcal{E}_{th}$ with time constant $\tau=R_{th}C$. (Level C problem 5.)

---

## 8. Maximum Power Transfer

A source ($\mathcal{E}$, $r$) feeds a variable load $R$. Power in the load:

$$P = I^2R = \frac{\mathcal{E}^2R}{(R+r)^2}. \tag{26.19}$$

Differentiate:

$$\frac{dP}{dR} = \mathcal{E}^2\frac{(R+r)^2 - 2R(R+r)}{(R+r)^4} = \mathcal{E}^2\frac{r-R}{(R+r)^3}.$$

This is zero at $R=r$, positive for $R<r$ and negative for $R>r$, so it is a maximum:

$$P_{max}=\frac{\mathcal{E}^2}{4r},\qquad \eta = \frac{R}{R+r}=50\%. \tag{26.20}$$

**Interpretation.** Maximum power transfer occurs when the load *matches* the source resistance. For $R\ll r$ the current is large but the load voltage is tiny; for $R\gg r$ the voltage is nearly $\mathcal{E}$ but the current is tiny. For *power stations*, the goal is high efficiency, not maximum power, so loads are made very large compared with $r$ (low loss). For *signal* circuits (amplifier to loudspeaker, antenna to receiver) matching is desirable. Any linear network seen from two terminals behaves as an equivalent source (Thevenin's theorem), so the same result applies to it: the load absorbs the maximum power when $R_{load}=R_{th}$.

---

## 9. Combinations of Cells

Identical cells ($\mathcal{E}$, $r$ each) can be combined to drive a load $R$.

| Arrangement | Equivalent EMF | Equivalent resistance |
|---|---|---|
| $n$ in series | $n\mathcal{E}$ | $nr$ |
| $m$ in parallel | $\mathcal{E}$ | $r/m$ |
| $m$ rows of $n$ in series (grid, $N=mn$ cells) | $n\mathcal{E}$ | $nr/m$ |

(Parallel combination is used only for identical cells — otherwise currents circulate between them.) For the grid, the current in the load is

$$I = \frac{n\mathcal{E}}{R+nr/m} = \frac{mn\,\mathcal{E}}{mR+nr}. \tag{26.21}$$

For a *fixed total number of cells* $N=mn$, the numerator is fixed at $N\mathcal{E}$, so $I$ is maximum when the denominator $mR+nr$ is minimum. Since the product $(mR)(nr)=NRr$ is constant, the sum is smallest (AM–GM) when $mR=nr$, that is

$$R = \frac{nr}{m}\qquad(\text{external resistance equals total internal resistance}). \tag{26.22}$$

This is the maximum-power-transfer result again. For a very large $R$ connect all in series; for very small $R$, all in parallel.

---

## Worked Examples

### Example 1 — Series–parallel reduction

**Given:**
- 24 V battery (negligible $r$)
- $4\ \Omega$ in series with a parallel pair of $6\ \Omega$ and $12\ \Omega$

**Find:** the total current and each branch current.

**Solution:**

**Step 1 — Reduce the parallel pair.**

$$R_p = \frac{(6)(12)}{18} = 4\ \Omega$$

**Step 2 — Total resistance and current.**

$$R_{tot} = 4+4 = 8\ \Omega$$

$$I = \frac{24}{8} = 3.0\ \text{A}$$

**Step 3 — Voltage across the pair, then branch currents.**

$$V_p = 3.0\times4 = 12\ \text{V}$$

$$I_6 = \frac{12}{6} = 2.0\ \text{A}$$

$$I_{12} = \frac{12}{12} = 1.0\ \text{A}$$

**Check:**
- Branch currents sum to $3.0$ A ✓
- Total $I^2R = 9\times4 + 4\times6+1\times12 = 36+24+12 = 72$ W, and $\mathcal{E}I = 24\times3 = 72$ W ✓

**Answer:** $I = 3.0$ A, $I_6 = 2.0$ A, $I_{12} = 1.0$ A.

---

### Example 2 — Kirchhoff's rules (two-loop)

**Given (figure):**
- $\mathcal{E}_1=12$ V with $R_1=2\ \Omega$ in the left branch
- $\mathcal{E}_2=6$ V with $R_2=3\ \Omega$ in the right branch
- $R_3=6\ \Omega$ between the nodes

**Find:** the three currents.

**Solution:**

**Step 1 — Choose directions.** Take $I_1$ and $I_2$ up through the left and right branches into node $a$, and $I_3$ down through $R_3$.

**Step 2 — Junction rule.**

$$I_1+I_2=I_3$$

**Step 3 — Loop equations.** Loop 1 ($\mathcal{E}_1$ up, $R_1$, $R_3$ back) and loop 2:

$$12 - 2I_1 - 6I_3 = 0$$

$$6-3I_2-6I_3=0$$

**Step 4 — Substitute $I_3=I_1+I_2$.**

$$12 = 8I_1+6I_2$$

$$6 = 6I_1+9I_2$$

**Step 5 — Solve.** Multiply the first by 3 and the second by 2, then subtract.

$$36 = 24I_1+18I_2$$

$$12 = 12I_1+18I_2$$

$$24 = 12I_1 \Rightarrow I_1=2.0\ \text{A}$$

$$I_2 = \frac{6-12}{9} = -0.667\ \text{A}$$

$$I_3 = 1.33\ \text{A}$$

The negative sign means $\mathcal{E}_2$ is *being charged* (current enters its positive terminal).

**Check (Millman):**

$$V_a = \frac{12/2+6/3}{1/2+1/3+1/6} = \frac{8}{1} = 8.0\ \text{V}, \qquad I_3 = \frac{8}{6}=1.33\ \text{A} ✓$$

Power: supplied $\mathcal{E}_1I_1 = 24$ W and $\mathcal{E}_2I_2 = -4$ W (absorbed), net $20$ W. Losses: $2(4)+3(0.444)+6(1.78)=8+1.33+10.67=20$ W ✓

**Answer:** $I_1 = 2.0$ A, $I_2 = -0.667$ A, $I_3 = 1.33$ A.

---

### Example 3 — Meter bridge

**Given:**
- $R=15\ \Omega$ in the left gap
- Balance at $l=40.0$ cm

**Find:** $X$ and the effect of a 1 mm error in $l$.

**Solution:**

**Step 1 — Unknown resistance.**

$$X = \frac{R(100-l)}{l} = \frac{15(60.0)}{40.0} = 22.5\ \Omega$$

**Step 2 — Effect of a 1 mm error ($l=40.1$ cm).**

$$X = \frac{15(59.9)}{40.1} = 22.41\ \Omega$$

The change is $0.09\ \Omega$ (0.4%).

**Answer:** $X = 22.5\ \Omega$; a 1 mm error changes it by $0.09\ \Omega$ (0.4%).

---

### Example 4 — Potentiometer

**Given:**
- Wire 10.0 m long, resistance $20\ \Omega$
- Driver 3.0 V (negligible $r$) with a $10\ \Omega$ rheostat in series
- Cell balances at 4.50 m; with $9.0\ \Omega$ across the cell it balances at 4.00 m

**Find:** $k$, $\mathcal{E}$, $r$.

**Solution:**

**Step 1 — Potential gradient.**

$$I = \frac{3.0}{20+10} = 0.10\ \text{A}$$

$$V_{wire} = 0.10\times20 = 2.0\ \text{V}$$

$$k = \frac{2.0}{10.0} = 0.20\ \text{V/m}$$

**Step 2 — EMF and terminal voltage.**

$$\mathcal{E} = 0.20\times4.50 = 0.90\ \text{V}$$

$$V = 0.20\times4.00 = 0.80\ \text{V}$$

**Step 3 — Internal resistance.**

$$r = \frac{R(l_1-l_2)}{l_2} = \frac{9.0(0.50)}{4.00} = 1.125\ \Omega$$

**Check:** $I = 0.80/9.0 = 0.0889$ A and $\mathcal{E}-Ir = 0.90-0.10 = 0.80$ V ✓

**Answer:** $k = 0.20$ V/m, $\mathcal{E} = 0.90$ V, $r = 1.125\ \Omega$.

---

### Example 5 — Meter conversion

**Given:**
- Galvanometer: $G=50\ \Omega$, full-scale $I_g=2.0$ mA

**Find:** the shunt for 0–5.0 A and the multiplier for 0–10 V.

**Solution:**

**Step 1 — Shunt for the ammeter.**

$$S = \frac{I_gG}{I-I_g} = \frac{(2.0\times10^{-3})(50)}{5.0-0.002} = \frac{0.100}{4.998} = 0.0200\ \Omega$$

**Step 2 — Series multiplier for the voltmeter.**

$$R_m = \frac{V}{I_g}-G = \frac{10}{2.0\times10^{-3}}-50 = 4950\ \Omega$$

**Check:**
- Ammeter resistance $\approx0.020\ \Omega$ (tiny) ✓
- Voltmeter total $5000\ \Omega$ ($500\ \Omega$/V) ✓

**Answer:** $S = 0.0200\ \Omega$, $R_m = 4950\ \Omega$.

---

### Example 6 — Voltmeter loading

**Given:**
- Two $10\ \text{k}\Omega$ resistors in series across 12 V
- A $10\ \text{k}\Omega$ voltmeter across one of them

**Find:** the reading versus the true value.

**Solution:**

**Step 1 — True voltage.**

$$V_{true} = 6.0\ \text{V}$$

**Step 2 — With the meter connected.**

$$R_p = 5\ \text{k}\Omega, \qquad R_{tot} = 15\ \text{k}\Omega$$

$$V_{read} = 12\times\frac{5}{15} = 4.0\ \text{V}$$

**Check:** a meter should have resistance much larger than the circuit resistances. A $10\ \text{M}\Omega$ meter would read 6.0 V to three significant figures ✓

**Answer:** the meter reads 4.0 V, which is 33% low.

---

### Example 7 — Infinite ladder

**Given:** series arms $R=10\ \Omega$ and shunt arms $R=10\ \Omega$.

**Find:** the resistance between A and B and the ratio of successive shunt voltages.

**Solution:**

**Step 1 — Self-similarity.** Adding one section leaves the ladder unchanged, which gives the total resistance.

$$x=\frac{1+\sqrt5}{2}(10) = 16.18\ \Omega$$

**Step 2 — Voltage division per section.**

$$\frac{x}{R+x}=\frac{16.18}{26.18}=0.618$$

Voltages across successive shunts form a geometric sequence of ratio 0.618.

**Answer:** $R_{AB} = 16.18\ \Omega$; voltage ratio $0.618$.

---

### Example 8 — Wire cube

**Given:** a cube with $12\ \Omega$ edges.

**Find:** the resistance between opposite corners and between adjacent corners.

**Solution:**

**Step 1 — Opposite corners (Eq. 26.14).**

$$R_{eq} = \tfrac56(12) = 10\ \Omega$$

**Step 2 — Adjacent corners.**

$$R_{eq} = \tfrac7{12}(12) = 7\ \Omega$$

**Answer:** $10\ \Omega$ (opposite), $7\ \Omega$ (adjacent).

---

### Example 9 — Delta–star on an unbalanced bridge

**Given:**
- $R_{AB}=10$, $R_{AD}=30$, $R_{BC}=20$, $R_{DC}=40$, $R_{BD}=50\ \Omega$
- 20 V battery across A and C

**Find:** the total current.

**Solution:**

**Step 1 — Convert the delta A–B–D to a star with centre O.** Here $\Sigma=10+30+50=90\ \Omega$.

$$R_A=\frac{10\times30}{90}=3.33\ \Omega$$

$$R_B = \frac{10\times50}{90}=5.56\ \Omega$$

$$R_D=\frac{30\times50}{90}=16.67\ \Omega$$

**Step 2 — Add the arms to C.**

$$R_{B\text{-branch}} = 5.56+20 = 25.56\ \Omega$$

$$R_{D\text{-branch}} = 16.67+40=56.67\ \Omega$$

**Step 3 — Combine in parallel, then add series $R_A$.**

$$R_{par} = \frac{25.56\times56.67}{82.22}=17.62\ \Omega$$

$$R_{tot}=3.33+17.62 = 20.95\ \Omega\quad (=775/37\ \text{exactly})$$

**Step 4 — Current.**

$$I=\frac{20}{20.95}=0.955\ \text{A}$$

**Check:** Kirchhoff gives $V_B=13.16$ V and $V_D=11.87$ V, so

$$I = \frac{20-13.16}{10}+\frac{20-11.87}{30}=0.684+0.271=0.955\ \text{A} ✓$$

**Answer:** $I = 0.955$ A.

---

### Example 10 — RC charging

**Given:**
- $R=2.0\ \text{M}\Omega$, $C=5.0\ \mu\text{F}$, $\mathcal{E}=12$ V

**Find:** $\tau$, $V_C$ at $t=10$ s, the initial current, and the time to reach 90%.

**Solution:**

**Step 1 — Time constant.**

$$\tau=RC=(2.0\times10^6)(5.0\times10^{-6}) = 10\ \text{s}$$

**Step 2 — Capacitor voltage at $t=10$ s.**

$$V_C(10)=12(1-e^{-1})=7.58\ \text{V}$$

**Step 3 — Initial current.**

$$I_0 = \frac{12}{2.0\times10^6}=6.0\ \mu\text{A}$$

**Step 4 — Time to 90%.**

$$t_{90} = \tau\ln10 = 23\ \text{s}$$

**Answer:** $\tau = 10$ s, $V_C(10) = 7.58$ V, $I_0 = 6.0\ \mu$A, $t_{90} = 23$ s.

---

### Example 11 — Energy in RC (calculus)

**Given:** the same circuit as Example 10.

**Find:** the energy delivered by the battery, stored, and dissipated.

**Solution:**

**Step 1 — Battery energy.**

$$W_{bat}=\mathcal{E}Q=\mathcal{E}\cdot C\mathcal{E}=(5.0\times10^{-6})(144)=720\ \mu\text{J}$$

**Step 2 — Stored energy.**

$$U=\tfrac12C\mathcal{E}^2=360\ \mu\text{J}$$

**Step 3 — Dissipated energy.**

$$W_R=\int_0^\infty I^2R\,dt = 360\ \mu\text{J}\quad\text{(half)}$$

**Check:**

$$\int_0^\infty (6.0\times10^{-6})^2 e^{-t/5}(2.0\times10^6)\,dt = (3.6\times10^{-11})(2\times10^6)(5\ \text{s}) = 3.6\times10^{-4}\ \text{J} ✓$$

**Answer:** battery $720\ \mu$J, stored $360\ \mu$J, dissipated $360\ \mu$J.

---

### Example 12 — Maximum power and cell grid

**Part (a) — Given:** a 12 V source with $r=2.0\ \Omega$ drives a variable load.

**Find:** the maximum power, and the power at $R=8.0\ \Omega$.

**Solution:**

**Step 1 — Maximum power occurs at $R=r=2.0\ \Omega$.**

$$P_{max}=\frac{12^2}{4\times2.0}=18\ \text{W}$$

**Step 2 — At $R=8.0\ \Omega$.**

$$P = \frac{144\times8}{100}=11.5\ \text{W}$$

**Part (b) — Given:** twelve cells ($1.5$ V, $0.50\ \Omega$ each) drive $R=1.5\ \Omega$.

**Find:** the best arrangement and the current.

**Step 3 — Maximum current needs $nr/m=R$.**

$$\frac nm=3,\qquad nm=12\ \Rightarrow\ n=6,\ m=2$$

**Step 4 — Current.**

$$I = \frac{(6)(1.5)}{1.5+3\times0.5}=\frac{9.0}{3.0}=3.0\ \text{A}$$

**Check:**

| Arrangement | Current |
|---|---|
| 12 in series | $18/(1.5+6)=2.4$ A |
| 4 in series × 3 rows | $6/(1.5+0.667)=2.77$ A |
| 6 in series × 2 rows | $3.0$ A (best) |

**Answer:** (a) $P_{max}=18$ W, $11.5$ W at $8.0\ \Omega$; (b) 6 in series, 2 rows, $I=3.0$ A.

---

## Common Mistakes
- Treating two resistors as in parallel merely because they look parallel in the drawing: they must connect between the *same two nodes*.
- Forgetting that the parallel formula gives $1/R_p$: remember to invert at the end.
- Wrong signs in the loop rule: passing through a resistor against the assumed current is a *rise*, and a source traversed from $+$ to $-$ is a *drop*.
- Writing more junction equations than needed, or two loop equations that are not independent.
- Assuming a battery always supplies current out of its positive terminal; in multi-source circuits a cell can be charged.
- Using the formula $P=V^2/R$ with the wrong voltage (battery EMF instead of the voltage across that resistor).
- Believing the null-balance of a bridge depends on the battery EMF; it does not, only on the resistance ratios.
- Placing an ammeter in parallel or a voltmeter in series; the first shorts the element, the second blocks the current.
- Using the cold capacitor as a break at $t=0$; at $t=0^+$ an uncharged capacitor acts as a wire.
- Confusing "maximum power in the load" with "maximum efficiency". At $R=r$ half the power is wasted in the source.
- Connecting unlike cells in parallel; a circulating current flows and drains the stronger cell.

---

## Practice Sets

### Level A (Basic)
1. Find the equivalent resistance of $2\ \Omega$, $3\ \Omega$ and $6\ \Omega$ resistors in parallel.
2. $4\ \Omega$, $6\ \Omega$ and $10\ \Omega$ resistors are in series across 40 V. Find the equivalent resistance and the current.
3. A 12 V battery is connected across $6\ \Omega$ and $3\ \Omega$ in parallel. Find the total current and the current in each.
4. At a junction, currents of 5 A and 3 A flow in; 6 A flows out along one wire. What flows along the third wire?
5. $1\ \text{k}\Omega$ and $2\ \text{k}\Omega$ resistors in series are connected to 9 V. Find the voltage across the $2\ \text{k}\Omega$ resistor.
6. A Wheatstone bridge has $P=10\ \Omega$, $Q=20\ \Omega$, $R=15\ \Omega$. Find $S$ for balance.
7. A galvanometer ($G=100\ \Omega$, full-scale 1.0 mA) is to be made a 0–5 V voltmeter. Find the series resistance.
8. Find the time constant of $100\ \text{k}\Omega$ and $47\ \mu$F.
9. How many time constants for a charging capacitor to reach 90% of its final charge?
10. Four identical cells, $1.5$ V and $0.20\ \Omega$ each, are connected in series. Find the EMF and internal resistance.
11. The same four cells are instead connected in parallel. Find the EMF and internal resistance.
12. $4\ \Omega$ and $12\ \Omega$ resistors in series are connected to 12 V. Find the power dissipated in each.

### Level B (Standard)
1. A 26 V battery feeds a $6\ \Omega$ resistor in series with the parallel combination of $4\ \Omega$ and ($3\ \Omega+5\ \Omega$ in series). Find the current in each element.
2. In a two-loop circuit $\mathcal{E}_1=10$ V ($R_1=1\ \Omega$), $\mathcal{E}_2=4$ V ($R_2=2\ \Omega$) are in separate branches and $R_3=4\ \Omega$ is in the third branch between the same two nodes (like the figure, same polarity). Find all currents, and state which cell is charging.
3. A meter bridge has $R=10.0\ \Omega$ in the left gap and balances at 45.0 cm. Find the unknown resistance in the right gap. What would be the balance point if the two resistors were interchanged?
4. A potentiometer wire is 5.00 m long, $10.0\ \Omega$, driven by 4.0 V with a $10\ \Omega$ resistor in series. Find the potential gradient and the balance length for a 1.50 V cell.
5. A galvanometer ($G=40\ \Omega$, $I_g=5.0$ mA) is to be an ammeter reading 0–2.0 A. Find the shunt and the resistance of the ammeter.
6. Two $50\ \text{k}\Omega$ resistors in series are connected across 10 V. A voltmeter of resistance $100\ \text{k}\Omega$ is connected across one of them. What does it read? What is the percentage error?
7. Twelve identical $6\ \Omega$ resistors form the edges of a cube. Find the equivalent resistance between opposite corners and between adjacent corners (use $\tfrac7{12}R$).
8. An infinite ladder has series arms of $3\ \Omega$ and shunt arms of $6\ \Omega$. Find the resistance between the input terminals.
9. A delta has $R_{AB}=30\ \Omega$, $R_{BC}=60\ \Omega$, $R_{CA}=90\ \Omega$. Find the equivalent star resistors.
10. A $2.0\ \mu\text{F}$ capacitor charged to 100 V discharges through $5.0\ \text{M}\Omega$. How long until the voltage is 20 V? How much heat is produced in total?
11. A battery ($\mathcal{E}=9.0$ V, $r=1.5\ \Omega$) powers a variable resistor. Find the maximum power and the power when $R=6.0\ \Omega$.
12. You have 24 cells ($1.5$ V, $1.0\ \Omega$ each) and a load of $6.0\ \Omega$. Find the arrangement of series chains in parallel that gives the maximum current, and that current.

### Level C (Challenge)
1. For the infinite ladder of Example 7 (all arms $R$) find the ratio of successive shunt voltages and the ratio of successive series-arm currents, and the total resistance for $R=10\ \Omega$.
2. An infinite square grid is made of identical resistors $R$. Find the resistance between two adjacent nodes. (Use symmetry and superposition.)
3. In a Wheatstone bridge all four arms equal $R$, except one that is $R+\delta$ ($\delta\ll R$). The battery EMF is $\mathcal{E}$ and the galvanometer has resistance $G$. Find the galvanometer current to first order in $\delta$ and evaluate for $\mathcal{E}=6.0$ V, $R=100\ \Omega$, $G=50\ \Omega$, $\delta=1.0\ \Omega$.
4. A capacitor $C_1$ charged to $V_0$ is connected through a resistor $R$ to an uncharged capacitor $C_2$. Find the time constant, the final voltage, and the total heat produced. Evaluate the heat for $C_1=C_2=4.0\ \mu$F and $V_0=100$ V.
5. A source $\mathcal{E}$ is connected through $R_1$ to a capacitor $C$ that has a leak resistor $R_2$ in parallel with it. Find the final capacitor voltage and the time constant. Evaluate for $\mathcal{E}=10$ V, $R_1=2.0\ \text{k}\Omega$, $R_2=3.0\ \text{k}\Omega$, $C=10\ \mu$F.
6. A source of EMF $\mathcal{E}$ and internal resistance $r$ delivers the same power to two different loads $R_1$ and $R_2$. Prove $R_1R_2=r^2$. If $r=4.0\ \Omega$ and $R_1=1.0\ \Omega$ find $R_2$.
7. To measure an unknown resistance $R$ with an ammeter (resistance $R_A$) and a voltmeter ($R_V$) there are two connections: (i) voltmeter across $R$ only; (ii) voltmeter across $R$ and the ammeter. Find the approximate fractional error of each for $R\ll R_V$, $R_A\ll R$, and the value of $R$ for which both errors are equal. Evaluate for $R_A=0.50\ \Omega$, $R_V=20\ \text{k}\Omega$.
8. A constant current source $I$ feeds a capacitor $C$ with a leak resistor $R$ in parallel. If the capacitor is initially uncharged, find $V(t)$. Evaluate the final voltage and the time to reach 90% for $I=2.0$ mA, $R=5.0\ \text{k}\Omega$, $C=20\ \mu$F.

---

## Chapter Summary
- Series: $R=\sum R_k$, same current; parallel: $1/R=\sum1/R_k$, same voltage. Capacitors are the reverse.
- Kirchhoff: $\sum I=0$ at nodes (charge conservation); $\sum\Delta V=0$ round loops (energy conservation).
- Wheatstone balance $P/Q=R/S$; meter bridge $X=R(100-l)/l$; potentiometer $\mathcal{E}=kl$, $r=R(l_1-l_2)/l_2$.
- Ammeter: shunt $S=I_gG/(I-I_g)$, low resistance, in series. Voltmeter: $R_m=V/I_g-G$, high resistance, in parallel.
- Symmetry, equipotential nodes, self-similar recursion and delta–star simplify networks.
- RC: $q=C\mathcal{E}(1-e^{-t/RC})$, discharge $q=Q_0e^{-t/RC}$; half the battery energy is dissipated while charging.
- Maximum load power at $R=r$: $P_{max}=\mathcal{E}^2/4r$, efficiency 50%.
- For $N=mn$ cells, maximum current when $R=nr/m$.

## Formula Sheet
| Quantity | Equation | Notes |
|---|---|---|
| Series | $R_s=\sum R_k$ | same $I$ |
| Parallel | $1/R_p=\sum1/R_k$ | same $V$ |
| Divider | $V_k=VR_k/\sum R$; $I_1=IR_2/(R_1+R_2)$ | |
| Junction rule | $\sum I_{in}=\sum I_{out}$ | |
| Loop rule | $\sum\Delta V=0$ | |
| Millman | $V_a=\sum(\mathcal{E}_k/R_k)/\sum(1/R_k)$ | two-node circuits |
| Wheatstone | $P/Q=R/S$ | balance |
| Meter bridge | $X=R(100-l)/l$ | $l$ in cm |
| Potentiometer | $\mathcal{E}=kl$; $r=R(l_1-l_2)/l_2$ | $k$ V/m |
| Shunt | $S=I_gG/(I-I_g)$ | ammeter |
| Multiplier | $R_m=V/I_g-G$ | voltmeter |
| Delta to star | $R_A=R_{AB}R_{CA}/\Sigma$ etc. | $\Sigma$ = sum of delta |
| Star to delta | $R_{AB}=(R_AR_B+R_BR_C+R_CR_A)/R_C$ | |
| RC charge | $q=C\mathcal{E}(1-e^{-t/\tau})$, $\tau=RC$ | |
| RC discharge | $q=Q_0e^{-t/\tau}$ | |
| Max power | $P_{max}=\mathcal{E}^2/4r$ at $R=r$ | $\eta=50\%$ |
| Cell grid | $I=n\mathcal{E}/(R+nr/m)$ | max at $R=nr/m$ |

## Answer Key

### Level A
- **A1.** $1.0\ \Omega$
- **A2.** $20\ \Omega$; $2.0$ A
- **A3.** $R_p=2\ \Omega$; $I=6.0$ A; $2.0$ A in $6\ \Omega$, $4.0$ A in $3\ \Omega$
- **A4.** 2 A flows out along the third wire
- **A5.** 6.0 V
- **A6.** $S=30\ \Omega$ ($P/Q=R/S$)
- **A7.** $4900\ \Omega$
- **A8.** $4.7$ s
- **A9.** $\ln10=2.3$ time constants
- **A10.** 6.0 V; $0.80\ \Omega$
- **A11.** 1.5 V; $0.050\ \Omega$
- **A12.** $I=0.75$ A; $P_4=2.25$ W; $P_{12}=6.75$ W

### Level B
- **B1.** Currents:
  - $I=3.0$ A in the $6\ \Omega$ resistor
  - 8.0 V across the parallel part
  - 2.0 A in the $4\ \Omega$ resistor
  - 1.0 A in each of the $3\ \Omega$ and $5\ \Omega$ resistors
- **B2.** $V_a=48/7=6.86$ V
  - $I_1=3.14$ A, $I_2=-1.43$ A, $I_3=1.71$ A
  - Cell 2 is being charged
- **B3.** $X=10(55)/45=12.2\ \Omega$; after interchange $l'=55.0$ cm
- **B4.** $I=0.20$ A, $k=0.40$ V/m; $l=3.75$ m
- **B5.** $S=0.1003\ \Omega$; $R_A\approx0.100\ \Omega$
- **B6.** 4.0 V instead of 5.0 V; 20% low
- **B7.** $5\ \Omega$ (opposite: $\tfrac56\times6$); $3.5\ \Omega$ (adjacent)
- **B8.** $6\ \Omega$
  - $x=3+6x/(6+x)\Rightarrow x^2-3x-18=0$
- **B9.** $R_A=15\ \Omega$, $R_B=10\ \Omega$, $R_C=30\ \Omega$
- **B10.** $\tau=10$ s, $t=10\ln5=16$ s; heat $=\tfrac12CV^2=10$ mJ
- **B11.** $P_{max}=81/6=13.5$ W (at $R=1.5\ \Omega$)
  - At $R=6.0\ \Omega$: $I=1.2$ A, $P=8.64$ W
- **B12.** $n=12$ cells in series, $m=2$ rows: $I=18/(6+6)=1.5$ A
  - All other divisors of 24 give less

### Level C
- **C1.** Ratio of voltages and currents $=1/\phi=(\sqrt5-1)/2=0.618$; $R_{eq}=16.2\ \Omega$
  - $x/(R+x)$ divides the voltage across each stage
- **C2.** $R/2$
  - Inject $I$ at A: it spreads equally, $I/4$ per resistor
  - Withdraw $I$ at B: again $I/4$ per resistor
  - By superposition resistor AB carries $I/4+I/4=I/2$, so $V_{AB}=IR/2$
- **C3.** $I_g\approx\dfrac{\mathcal{E}\delta}{4R(R+G)}\approx1.0\times10^{-4}$ A $=0.10$ mA (exact $0.099$ mA)
  - Thevenin: $V_{th}\approx\mathcal{E}\delta/4R$
  - $R_{th}\approx R$, in series with $G$
- **C4.** $\tau=R\dfrac{C_1C_2}{C_1+C_2}$; final $V=\dfrac{C_1V_0}{C_1+C_2}$; heat $=\tfrac12\dfrac{C_1C_2}{C_1+C_2}V_0^2$
  - Numerically $C_{eff}=2\ \mu$F
  - Heat $=\tfrac12(2.0\times10^{-6})(10^4)=10$ mJ (independent of $R$)
- **C5.** $V_\infty=\mathcal{E}R_2/(R_1+R_2)=6.0$ V; $\tau=C\,\dfrac{R_1R_2}{R_1+R_2}=12$ ms
  - Use the Thevenin equivalent seen by $C$
- **C6.** $R_2=16\ \Omega$
  - Equal powers: $R_1(R_2+r)^2=R_2(R_1+r)^2$
  - This gives $(R_2-R_1)(R_1R_2-r^2)=0$, so $R_1R_2=r^2$
- **C7.** (i) error $\approx-R/R_V$ (reads low); (ii) error $\approx+R_A/R$ (reads high)
  - Equal when $R=\sqrt{R_AR_V}=100\ \Omega$
  - For smaller $R$ use (i), for larger use (ii)
- **C8.** $V(t)=IR(1-e^{-t/RC})$
  - $V_\infty=10$ V, $\tau=0.10$ s, $t_{90}=0.23$ s
  - Start from $C\,dV/dt = I - V/R$
