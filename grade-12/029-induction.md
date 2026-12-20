# Chapter 29 — Electromagnetic Induction
*Grade 12*

## Learning Goals
By the end of this chapter you will be able to:
- Define magnetic flux and apply Faraday's law, $\varepsilon=-N\,d\Phi/dt$, with calculus when $B$, $A$ or the angle vary with time.
- Use Lenz's law to find the direction of an induced current and relate it to conservation of energy.
- Derive and use motional emf, including a sliding rod on rails (with the exponential approach to terminal velocity) and a rotating rod or disc.
- Explain induced (non-conservative) electric fields and calculate them for a solenoid.
- Describe eddy currents, their uses (braking, induction heating) and their suppression (laminations).
- Define and calculate self-inductance and mutual inductance for common geometries.
- Calculate the energy stored in an inductor and in a magnetic field.
- Derive the rise and decay of current in an LR circuit and use the time constant.
- Describe the AC generator and the ideal transformer, including power transmission.
- State Maxwell's displacement current and the four Maxwell equations.

## Key Terms
**magnetic flux**, **weber**, **Faraday's law**, **Lenz's law**, **induced emf**, **motional emf**, **induced electric field**, **eddy current**, **self-inductance**, **henry**, **mutual inductance**, **time constant**, **back emf**, **generator**, **transformer**, **displacement current**, **Maxwell's equations**.

---

## 1. Magnetic Flux

The **magnetic flux** through a surface is the surface integral of the normal component of $\vec B$:

$$\Phi_B=\int\vec B\cdot d\vec A,\qquad \Phi_B=BA\cos\theta\ \text{(uniform field, flat surface)}, \tag{29.1}$$

where $\theta$ is the angle between $\vec B$ and the **normal** to the surface. The unit is the **weber**: $1\ \text{Wb}=1\ \text{T·m}^2$. Flux is a count of field lines passing through the surface: it is largest when the surface faces the field ($\theta=0$), and zero when the surface is parallel to the field ($\theta=90^\circ$). For a closed surface the net flux is zero (Gauss's law for magnetism, [Chapter 28](028-magnetic-sources.md)).

A loop's flux can change in three ways: the field strength $B$ changes, the area $A$ changes, or the orientation $\theta$ changes. Any one of them induces an emf.

---

## 2. Faraday's Law

In 1831 Michael Faraday (and independently Joseph Henry) discovered that a changing magnetic flux through a circuit induces an emf in it. For a loop:

$$\boxed{\varepsilon=-\frac{d\Phi_B}{dt}}\qquad\text{and for }N\text{ identical turns,}\quad \varepsilon=-N\frac{d\Phi_B}{dt}. \tag{29.2}$$

The magnitude of the emf equals the rate of change of the flux; the minus sign (Lenz's law) is about direction. If the circuit has resistance $R$, the induced current is $I=\varepsilon/R$ and the charge transported is

$$\Delta Q=\int I\,dt=\frac{N\,\Delta\Phi}{R}, \tag{29.3}$$

independent of how quickly the change happens (used in *search coils* and flux meters to measure fields).

**Experiments.** (a) A bar magnet pushed into a coil deflects a galvanometer; pulling it out reverses the deflection; a stationary magnet gives nothing. (b) Turning a current on or off in a primary coil induces a transient emf in a nearby secondary. (c) A loop rotating in a field produces an alternating emf. In every case what matters is $d\Phi/dt$.

---

## 3. Lenz's Law

**Lenz's law:** *the induced current flows in the direction such that its own magnetic field opposes the change in flux that produced it.*

**Procedure.** (1) Decide the direction of the original field through the loop. (2) Decide whether the flux in that direction is increasing or decreasing. (3) If increasing, the induced field points *opposite*; if decreasing, the induced field points in the *same* direction. (4) Use the right-hand rule to find the current direction that gives that induced field.

![Lenz's law with an approaching magnet](assets/ch029-lenz.svg)

**Energy.** Lenz's law is conservation of energy. If the induced current *aided* the change, the magnet would be pulled in faster and faster, producing both kinetic energy and electrical energy from nothing. Instead the opposing force means that the *work done by the agent* moving the magnet is converted to electrical energy and then to heat in the circuit. Moving the magnet more quickly requires more force and gives a larger emf but the same total energy dissipated *per unit of charge moved*.

---

## 4. Motional emf

### 4.1 A rod moving in a uniform field

A straight conductor of length $l$ moves with velocity $\vec v$ perpendicular to both itself and a uniform field $\vec B$. The free electrons in the rod are carried along with velocity $\vec v$ and feel the magnetic force $q\vec v\times\vec B$, which pushes them along the rod; charge accumulates at the ends until an electric field $E$ balances it: $qE=qvB$. The potential difference across the rod (open circuit) is then $E\,l$:

$$\varepsilon=Blv. \tag{29.4}$$

The same result follows from Faraday's law. Take the rails of the figure: the area of the loop is $A=lx$ and $d\Phi/dt=B\,l\,dx/dt=Blv$. When the rod is part of a closed circuit of resistance $R$, a current $I=Blv/R$ flows, and the rod experiences a force $F=BIl$ opposing the motion (Lenz): the external agent must supply the mechanical power $P=Fv=B^2l^2v^2/R$, equal to the electrical power $I^2R$ dissipated.

![Sliding rod on rails](assets/ch029-rod-rails.svg)

If the rod's velocity is at angle $\theta$ to the plane perpendicular to $\vec B$, replace $v$ by the component perpendicular to $\vec B$ and to the rod: $\varepsilon=Blv\sin\theta$ in general ($\varepsilon=\oint(\vec v\times\vec B)\cdot d\vec l$).

### 4.2 Rod on rails with no external force (calculus)

Rod of mass $m$ launched with speed $v_0$ and left to coast on rails connected through resistance $R$. Newton's second law:

$$m\frac{dv}{dt}=-BIl=-\frac{B^2l^2}{R}v\ \Longrightarrow\ v=v_0e^{-t/\tau},\quad\tau=\frac{mR}{B^2l^2}. \tag{29.5}$$

The distance travelled before stopping is $\int_0^\infty v\,dt=v_0\tau=\dfrac{mRv_0}{B^2l^2}$ (finite). The total energy dissipated, $\int I^2R\,dt$, equals the initial kinetic energy $\tfrac12mv_0^2$ ✓.

### 4.3 Falling rod: terminal velocity

If the rails are vertical and the rod of mass $m$ falls under gravity, $m\,dv/dt=mg-B^2l^2v/R$, with terminal velocity $v_t=\dfrac{mgR}{B^2l^2}$ (when the magnetic force balances weight; then all the gravitational power goes into heat).

### 4.4 Rotating rod and the Faraday disc

A rod of length $l$ rotating about one end at angular speed $\omega$ in a field perpendicular to its plane: the element at distance $r$ moves at $v=\omega r$, so $d\varepsilon=B\omega r\,dr$ and

$$\varepsilon=\int_0^lB\omega r\,dr=\tfrac12B\omega l^2. \tag{29.6}$$

A conducting disc of radius $R$ spinning in a perpendicular field is the same thing: Faraday's homopolar generator gives a steady DC emf $\tfrac12B\omega R^2$ between axis and rim. By contrast with the rail example, the area swept per unit time is $\tfrac12\omega l^2$ and $\varepsilon=B\,dA/dt$ ✓.

---

## 5. Induced Electric Fields

If the loop is stationary and $B$ changes (e.g. a transformer), no magnetic force acts on the charges at rest; the force that drives the current must be an *electric field*. A changing magnetic flux produces an **induced electric field** $\vec E$ whose line integral around any loop is the emf:

$$\oint\vec E\cdot d\vec l=-\frac{d\Phi_B}{dt}. \tag{29.7}$$

This is the general form of Faraday's law (a Maxwell equation). Properties of the induced field:
- It is **non-conservative**: $\oint\vec E\cdot d\vec l\neq0$, so there is no potential function, and the lines of $\vec E$ are closed loops (unlike electrostatic fields, which start on positive charges and end on negative ones, [Chapter 21](021-electric-field.md)).
- It exists in empty space even if there is no conductor; the conductor just allows a current to flow.

**Solenoid example.** Inside a long solenoid of radius $R$, $B(t)$ is uniform and axial. By symmetry the induced field lines are circles centred on the axis. For a circle of radius $r<R$: $E(2\pi r)=-\pi r^2\,dB/dt$, so

$$E=\frac r2\left|\frac{dB}{dt}\right|\ (r<R),\qquad E=\frac{R^2}{2r}\left|\frac{dB}{dt}\right|\ (r>R). \tag{29.8}$$

Remarkably the field is nonzero *outside* where $B=0$. A direction check: when $B$ (out of the page, say) increases, $\vec E$ circulates clockwise (Lenz). Betatron accelerators use this field to accelerate electrons.

---

## 6. Eddy Currents

When a bulk piece of conductor moves through a field or is in a changing flux, induced emfs drive circulating currents (**eddy currents**) through the metal. By Lenz's law they oppose the cause.

**Uses.** *Electromagnetic braking* (trains, roller coasters, exercise bikes): a metal plate moving through a magnetic field feels a drag force proportional to speed. *Induction cooktops and furnaces*: an AC field induces large eddy currents in pans and metals, heating them with no contact. *Metal detectors* and damping in meters.

**Demonstration.** A magnet falling inside a copper or aluminium tube falls very slowly as eddy currents in the tube resist its motion (a terminal velocity like that in Section 4.3). A plate swinging between the poles of a magnet (Waltenhofen's pendulum) stops quickly; if the plate is slotted the eddy currents are interrupted and it swings more freely.

**Losses.** In transformer cores and motors the eddy currents waste energy as heat ($P\propto f^2B^2t^2/\rho$ for thin laminations of thickness $t$). The core is therefore made of thin **laminations** insulated from each other, or of ferrite, which suppress the circulating paths.

---

## 7. Self-Inductance

A changing current in a coil changes the flux through the coil itself and induces an emf in it. For a coil with $N$ turns, the flux linkage $N\Phi$ is proportional to the current $I$:

$$N\Phi=LI,\qquad L=\frac{N\Phi}{I}. \tag{29.9}$$

$L$ is the **self-inductance**, depending only on geometry (and core material). Unit: **henry** (H), $1\ \text{H}=1\ \text{V·s/A}=1\ \text{Wb/A}$. Faraday's law then gives the **self-induced emf**

$$\varepsilon=-L\frac{dI}{dt}, \tag{29.10}$$

which opposes the *change* in current (not the current itself) — an inductor resists changes like inertia in mechanics: the analogy $L\leftrightarrow m$, $I\leftrightarrow v$, $V\leftrightarrow F$.

**Solenoid.** With $B=\mu_0nI$, $\Phi=BA$ and $N=nl$:

$$L=\frac{\mu_0N^2A}{l}=\mu_0n^2Al. \tag{29.11}$$

A core of relative permeability $\mu_r$ multiplies $L$ by $\mu_r$.

**Toroid.** Rectangular cross-section, inner radius $a$, outer radius $b$, height $h$: $\Phi=\int_a^b\dfrac{\mu_0NI}{2\pi r}h\,dr=\dfrac{\mu_0NIh}{2\pi}\ln\dfrac ba$, so $L=\dfrac{\mu_0N^2h}{2\pi}\ln\dfrac ba$. For small cross-section area $A$ and mean radius $r_0$: $L\approx\mu_0N^2A/(2\pi r_0)$.

**Coaxial cable.** Per unit length, $L/l=\dfrac{\mu_0}{2\pi}\ln\dfrac ba$ (Level C problem 4).

**Combinations** (no mutual coupling): series, $L=L_1+L_2$; parallel, $1/L=1/L_1+1/L_2$.

---

## 8. Mutual Inductance

If coil 1 carries current $I_1$ producing a flux $\Phi_{21}$ through each turn of coil 2, the **mutual inductance** is

$$M=\frac{N_2\Phi_{21}}{I_1}=\frac{N_1\Phi_{12}}{I_2}, \tag{29.12}$$

(the two expressions are always equal: Neumann's reciprocity theorem), and the emf induced in coil 2 is $\varepsilon_2=-M\,dI_1/dt$. Example: a short coil of $N_2$ turns and area $A$ wound around the middle of a long solenoid (with $n_1$ turns per metre): $M=\mu_0n_1N_2A$. The coupling coefficient $k=M/\sqrt{L_1L_2}$ lies between 0 and 1. Two coils in series with their fluxes adding have $L=L_1+L_2+2M$ (opposing: $L_1+L_2-2M$).

---

## 9. Energy Stored in an Inductor

To increase the current in an inductor from $i$ to $i+di$ against the self-induced emf the source must do work $dW=L\,i\,di$; therefore

$$U=\int_0^ILi\,di=\tfrac12LI^2. \tag{29.13}$$

For a solenoid, $L=\mu_0n^2Al$, $I=B/\mu_0n$: $U=\tfrac12\mu_0n^2Al\dfrac{B^2}{\mu_0^2n^2}=\dfrac{B^2}{2\mu_0}Al$, so the **magnetic energy density** is

$$u_B=\frac{B^2}{2\mu_0}, \tag{29.14}$$

which is true for any magnetic field (compare $u_E=\tfrac12\varepsilon_0E^2$ for electric fields). The energy of an inductor is stored in the field, which is why it can produce a spark when a circuit carrying a large current is suddenly interrupted (an automobile ignition coil uses this).

---

## 10. LR Circuits

### 10.1 Growth of current

A battery $\varepsilon$ is connected at $t=0$ to a resistor $R$ and inductor $L$ in series. Kirchhoff's loop rule:

$$\varepsilon-IR-L\frac{dI}{dt}=0.$$

Separate variables: $\dfrac{dI}{\varepsilon/R-I}=\dfrac{R}{L}dt$. Integrate from $I=0$ at $t=0$:

$$-\ln\left(1-\frac{IR}{\varepsilon}\right)=\frac{R}{L}t\ \Longrightarrow\ \boxed{I(t)=\frac\varepsilon R\left(1-e^{-t/\tau}\right)},\qquad\tau=\frac LR. \tag{29.15}$$

![LR growth and decay](assets/ch029-lr-curves.svg)

At $t=0$ the inductor behaves as an *open circuit* ($I=0$, $V_L=\varepsilon$, with $dI/dt=\varepsilon/L$) and at $t\gg\tau$ as a *short circuit* (wire; $V_L=0$). Voltages: $V_R=\varepsilon(1-e^{-t/\tau})$, $V_L=\varepsilon e^{-t/\tau}$. After one time constant the current has reached 63% of its final value, after $5\tau$ more than 99%.

### 10.2 Decay of current

If the battery is removed (switch thrown so that the coil discharges through $R$), $L\,dI/dt+IR=0$:

$$I(t)=I_0e^{-t/\tau}. \tag{29.16}$$

The energy $\tfrac12LI_0^2$ stored in the field is dissipated as heat in $R$: $\int_0^\infty I_0^2e^{-2t/\tau}R\,dt=\tfrac12I_0^2R\tau=\tfrac12LI_0^2$ ✓. Opening a switch abruptly in an inductive circuit makes $dI/dt$ huge, so a large emf $L\,dI/dt$ appears across the switch gap (arcing; hence the freewheel diodes across relay coils).

**Energy bookkeeping for the growth.** Power from the battery $\varepsilon I$ = power in resistor $I^2R$ + rate of growth of the stored energy $LI\,dI/dt$. At steady state, the entire battery output goes to heat.

---

## 11. The AC Generator

A coil of $N$ turns and area $A$ rotates at angular speed $\omega$ about an axis perpendicular to a uniform field $B$. If $\theta=\omega t$ is the angle between the normal and $\vec B$:

$$\Phi=NBA\cos\omega t,\qquad\varepsilon=-\frac{d\Phi}{dt}=NBA\omega\sin\omega t=\varepsilon_0\sin\omega t. \tag{29.17}$$

![AC generator output](assets/ch029-generator.svg)

The emf is a sinusoid of peak value $\varepsilon_0=NBA\omega$ ($\omega=2\pi f$), maximum when the plane of the coil is parallel to $\vec B$ (flux zero, but changing fastest). The rms value is $\varepsilon_0/\sqrt2$ ([Chapter 30](030-ac-circuits.md)). Slip rings deliver the AC to the external circuit; a split-ring commutator gives a (pulsating) DC instead.

**Motor and back emf.** A DC motor is a generator running in reverse. While it spins, it generates a **back emf** opposing the supply, so the armature current is $I=(V-\varepsilon_{back})/R$; the current is large when the motor starts or stalls and smaller at speed (which is why lights dim when a refrigerator starts).

---

## 12. The Transformer

Two coils, with $N_1$ (primary) and $N_2$ (secondary) turns, are wound on a common laminated iron core which guides practically all of the flux $\Phi$ through both. The same flux passes through each turn, so

$$V_1=N_1\frac{d\Phi}{dt},\quad V_2=N_2\frac{d\Phi}{dt}\ \Longrightarrow\ \frac{V_2}{V_1}=\frac{N_2}{N_1}. \tag{29.18}$$

![Ideal transformer](assets/ch029-transformer.svg)

A **step-up** transformer has $N_2>N_1$ ($V_2>V_1$); a **step-down** has $N_2<N_1$. For an ideal (lossless) transformer power in equals power out, $V_1I_1=V_2I_2$:

$$\frac{I_1}{I_2}=\frac{N_2}{N_1}. \tag{29.19}$$

A load $R_L$ on the secondary appears from the primary as $R_L(N_1/N_2)^2$ (impedance matching). Transformers work only with changing currents (AC); DC gives no induced emf.

**Power transmission.** To send power $P$ along a line of resistance $R_{line}$ the current is $I=P/V$ and the loss is $I^2R_{line}=P^2R_{line}/V^2$, so raising the line voltage by a factor of 100 cuts the loss by $10^4$. Hence generation at kilovolts, transmission at hundreds of kilovolts, and step-down near consumers.

**Real transformers** lose some energy through resistance of the windings ("copper losses"), eddy currents and hysteresis in the core ("iron losses"), and leakage flux, with efficiencies of 95–99%.

---

## 13. Maxwell's Displacement Current

Ampère's law $\oint\vec B\cdot d\vec l=\mu_0I_{enc}$ has a problem. A capacitor being charged by current $I$ has no conduction current between its plates. Choose an Amperian loop around the wire: the flat surface bounded by it, cutting the wire, has $I_{enc}=I$; a bulging surface passing *between the capacitor plates* has $I_{enc}=0$. Both surfaces have the same boundary, but different answers!

Maxwell (1861) resolved the contradiction by noting that between the plates the electric flux $\Phi_E=EA=Q/\varepsilon_0$ is changing, with

$$\varepsilon_0\frac{d\Phi_E}{dt}=\frac{dQ}{dt}=I.$$

He defined the **displacement current** $I_d=\varepsilon_0\,d\Phi_E/dt$, and generalised Ampère's law to the **Ampère–Maxwell law**:

$$\oint\vec B\cdot d\vec l=\mu_0\left(I_{enc}+\varepsilon_0\frac{d\Phi_E}{dt}\right). \tag{29.20}$$

A changing electric field creates a magnetic field, just as a changing magnetic field creates an electric field (Faraday). Both fields can sustain each other in empty space as a wave travelling at $c=1/\sqrt{\mu_0\varepsilon_0}$: Maxwell's prediction of electromagnetic waves, confirmed by Hertz in 1887 ([Chapter 31](031-em-waves.md)).

**Maxwell's equations** (in vacuum, differential forms omitted):

| Law | Equation |
|---|---|
| Gauss (electric) | $\oint\vec E\cdot d\vec A=Q_{enc}/\varepsilon_0$ |
| Gauss (magnetic) | $\oint\vec B\cdot d\vec A=0$ |
| Faraday | $\oint\vec E\cdot d\vec l=-d\Phi_B/dt$ |
| Ampère–Maxwell | $\oint\vec B\cdot d\vec l=\mu_0I_{enc}+\mu_0\varepsilon_0\,d\Phi_E/dt$ |

together with the Lorentz force $\vec F=q(\vec E+\vec v\times\vec B)$, they summarise all of classical electromagnetism. Between circular capacitor plates of radius $R$ the displacement current density is uniform, so the field at distance $r<R$ from the axis is $B=\dfrac{\mu_0I\,r}{2\pi R^2}$ and for $r>R$, $B=\dfrac{\mu_0I}{2\pi r}$ — the same as around the wire.

---

## Worked Examples

### Example 1 — Changing field

**Given:**
- $N=200$ turns, area $0.010\ \text{m}^2$, perpendicular to the field
- $B$ rises uniformly from 0 to 0.50 T in 0.10 s

**Find:** the emf.

**Solution:**

**Step 1 — Faraday's law.**

$$\varepsilon=\frac{N\,A\,\Delta B}{\Delta t}=\frac{(200)(0.010)(0.50)}{0.10}=10\ \text{V}$$

**Answer:** $\varepsilon = 10$ V.

---

### Example 2 — Time-varying field (calculus)

**Given:**
- Circular loop of radius 5.0 cm
- $B=0.50t^2$ T (perpendicular), $t$ in seconds

**Find:** the emf at $t=2.0$ s.

**Solution:**

**Step 1 — Flux.**

$$\Phi=BA=0.50t^2\,\pi(0.050)^2$$

**Step 2 — Differentiate.**

$$\varepsilon=\frac{d\Phi}{dt}=\pi(0.0025)(1.0\,t)=7.85\times10^{-3}\,t\ \text{V}$$

**Step 3 — Evaluate at $t=2.0$ s.**

$$\varepsilon=15.7\ \text{mV}$$

The direction opposes the increase in flux (Lenz).

**Answer:** $\varepsilon = 15.7$ mV.

---

### Example 3 — Sliding rod

**Given:**
- Rod $l=0.50$ m moving at $v=4.0$ m/s perpendicular to $B=0.30$ T
- Rails closed through $R=2.0\ \Omega$

**Find:** emf, current, force, power.

**Solution:**

**Step 1 — Motional emf.**

$$\varepsilon=Blv=(0.30)(0.50)(4.0)=0.60\ \text{V}$$

**Step 2 — Current.**

$$I=\frac{\varepsilon}{R}=0.30\ \text{A}$$

**Step 3 — Magnetic force on the rod.**

$$F=BIl=(0.30)(0.30)(0.50)=0.045\ \text{N}$$

**Step 4 — Power.**

$$P=Fv=0.18\ \text{W}$$

**Check:** $I^2R=(0.30)^2(2.0)=0.18$ W ✓

**Answer:** $\varepsilon=0.60$ V, $I=0.30$ A, $F=0.045$ N, $P=0.18$ W.

---

### Example 4 — Coasting rod (calculus)

**Given:**
- $m=0.20$ kg, $l=0.50$ m, $B=1.0$ T, $R=1.0\ \Omega$
- $v_0=5.0$ m/s

**Find:** $\tau$, the stopping distance, and $v$ at $t=1.0$ s.

**Solution:**

**Step 1 — Time constant.**

$$B^2l^2=0.25$$

$$\tau=\frac{mR}{B^2l^2}=0.80\ \text{s}$$

**Step 2 — Stopping distance.**

$$x=v_0\tau=4.0\ \text{m}$$

**Step 3 — Speed at $t=1.0$ s.**

$$v(1.0)=5.0e^{-1/0.8}=1.43\ \text{m/s}$$

**Answer:** $\tau=0.80$ s, distance $4.0$ m, $v(1.0\ \text{s})=1.43$ m/s.

---

### Example 5 — Rotating rod

**Given:**
- $l=1.0$ m, $\omega=10$ rad/s about one end
- $B=0.10$ T

**Find:** the emf between the ends.

**Solution:**

**Step 1 — Emf of a rotating rod.**

$$\varepsilon=\tfrac12B\omega l^2=\tfrac12(0.10)(10)(1.0)^2=0.50\ \text{V}$$

**Answer:** $\varepsilon = 0.50$ V.

---

### Example 6 — Terminal velocity

**Given:**
- Rod $m=0.050$ kg, $l=0.40$ m on vertical frictionless rails
- Rails joined at the bottom through $R=0.10\ \Omega$
- Horizontal $B=0.50$ T

**Find:** the terminal speed.

**Solution:**

**Step 1 — At terminal speed the magnetic force balances the weight.**

$$v_t=\frac{mgR}{B^2l^2}=\frac{(0.050)(9.8)(0.10)}{(0.25)(0.16)}=1.2\ \text{m/s}$$

**Step 2 — Current at that speed.**

$$I=\frac{Blv}{R}=\frac{0.50(0.40)(1.225)}{0.10}=2.45\ \text{A}$$

**Answer:** $v_t = 1.2$ m/s (with $I=2.45$ A).

---

### Example 7 — Induced electric field

**Given:**
- Solenoid radius $R=5.0$ cm
- $dB/dt=0.20$ T/s

**Find:** $E$ at $r=3.0$ cm and $r=10$ cm.

**Solution:**

**Step 1 — Inside ($r<R$).**

$$E=\frac r2\frac{dB}{dt}=\tfrac12(0.030)(0.20)=3.0\times10^{-3}\ \text{V/m}$$

**Step 2 — Outside ($r>R$).**

$$E=\frac{R^2}{2r}\frac{dB}{dt}=\frac{(0.050)^2}{2(0.10)}(0.20)=2.5\times10^{-3}\ \text{V/m}$$

**Answer:** $3.0\times10^{-3}$ V/m inside, $2.5\times10^{-3}$ V/m outside.

---

### Example 8 — Self-inductance and energy

**Given:**
- Solenoid: $N=500$, $l=0.25$ m, radius 2.0 cm
- $I=2.0$ A

**Find:** $L$ and $U$.

**Solution:**

**Step 1 — Cross-sectional area.**

$$A=\pi(0.020)^2=1.257\times10^{-3}\ \text{m}^2$$

**Step 2 — Inductance.**

$$L=\frac{\mu_0N^2A}{l}=\frac{(4\pi\times10^{-7})(250\,000)(1.257\times10^{-3})}{0.25}=1.58\times10^{-3}\ \text{H}=1.6\ \text{mH}$$

**Step 3 — Stored energy.**

$$U=\tfrac12LI^2=3.2\times10^{-3}\ \text{J}$$

**Check:** with $B=\mu_0nI=5.03$ mT,

$$u_BAl=\frac{B^2}{2\mu_0}Al=3.2\ \text{mJ} ✓$$

**Answer:** $L=1.6$ mH, $U=3.2$ mJ.

---

### Example 9 — Mutual inductance

**Given:**
- 100-turn coil of radius 2.0 cm wound around the centre of a long solenoid
- $n_1=2000\ \text{m}^{-1}$; solenoid current changes at 50 A/s

**Find:** $M$ and the emf in the coil.

**Solution:**

**Step 1 — Mutual inductance.**

$$M=\mu_0n_1N_2A=(4\pi\times10^{-7})(2000)(100)(1.257\times10^{-3})=3.16\times10^{-4}\ \text{H}$$

**Step 2 — Induced emf.**

$$\varepsilon=M\frac{dI}{dt}=15.8\ \text{mV}$$

**Answer:** $M=3.16\times10^{-4}$ H, $\varepsilon=15.8$ mV.

---

### Example 10 — LR growth

**Given:**
- $L=0.50$ H, $R=10\ \Omega$, $\varepsilon=12$ V

**Find:** $\tau$, $I(\tau)$, $I(0.10\ \text{s})$, the initial $dI/dt$, and the final energy.

**Solution:**

**Step 1 — Time constant and final current.**

$$\tau=\frac LR=0.050\ \text{s}$$

$$I_\infty=\frac{\varepsilon}{R}=1.2\ \text{A}$$

**Step 2 — Current at $t=\tau$ and $t=0.10$ s.**

$$I(\tau)=1.2(1-e^{-1})=0.76\ \text{A}$$

$$I(0.10)=1.2(1-e^{-2})=1.04\ \text{A}$$

**Step 3 — Initial rate of rise.**

$$\left(\frac{dI}{dt}\right)_0=\frac{\varepsilon}{L}=24\ \text{A/s}$$

**Step 4 — Final energy.**

$$U=\tfrac12(0.50)(1.2)^2=0.36\ \text{J}$$

**Answer:** $\tau=0.050$ s, $I(\tau)=0.76$ A, $I(0.10\ \text{s})=1.04$ A, $(dI/dt)_0=24$ A/s, $U=0.36$ J.

---

### Example 11 — LR decay

**Given:** the circuit of Example 10 after a long time; the battery is then bypassed so the current decays through the same $R$ and $L$.

**Find:** the time to fall to 10% and the total heat.

**Solution:**

**Step 1 — Decay law.**

$$I=1.2e^{-t/0.05}$$

**Step 2 — Time to 10%.**

$$t=\tau\ln10=0.115\ \text{s}$$

**Step 3 — Total heat equals the stored energy.**

$$Q=\tfrac12LI_0^2=0.36\ \text{J}$$

**Answer:** $t=0.115$ s, $Q=0.36$ J.

---

### Example 12 — Generator

**Given:**
- $N=100$, $A=0.050\ \text{m}^2$, $B=0.20$ T
- $f=50$ Hz

**Find:** peak and rms emf.

**Solution:**

**Step 1 — Angular frequency.**

$$\omega=2\pi(50)=314\ \text{rad/s}$$

**Step 2 — Peak emf.**

$$\varepsilon_0=NBA\omega=(100)(0.20)(0.050)(314)=314\ \text{V}$$

**Step 3 — rms emf.**

$$\varepsilon_{rms}=\frac{314}{\sqrt2}=222\ \text{V}$$

**Answer:** $\varepsilon_0=314$ V, $\varepsilon_{rms}=222$ V.

---

### Example 13 — Transformer

**Given:**
- Step-down transformer, 230 V to 12 V
- Primary 1150 turns; secondary load draws 2.0 A

**Find:** $N_2$ and $I_1$.

**Solution:**

**Step 1 — Secondary turns.**

$$N_2=N_1\frac{V_2}{V_1}=1150\left(\frac{12}{230}\right)=60$$

**Step 2 — Primary current (ideal transformer).**

$$I_1=I_2\frac{V_2}{V_1}=2.0\left(\frac{12}{230}\right)=0.104\ \text{A}$$

**Answer:** $N_2=60$, $I_1=0.104$ A.

---

### Example 14 — Displacement current

**Given:**
- Circular parallel-plate capacitor, radius $R=5.0$ cm, charged by a 2.0 A current

**Find:** $B$ at $r=3.0$ cm (between the plates) and at $r=8.0$ cm.

**Solution:**

**Step 1 — Inside the plates ($r<R$).**

$$B=\frac{\mu_0Ir}{2\pi R^2}=\frac{(2\times10^{-7})(2.0)(0.030)}{(0.050)^2}=4.8\times10^{-6}\ \text{T}$$

**Step 2 — Outside ($r=8$ cm).**

$$B=\frac{\mu_0I}{2\pi r}=5.0\times10^{-6}\ \text{T}$$

**Answer:** $4.8\times10^{-6}$ T at 3.0 cm; $5.0\times10^{-6}$ T at 8.0 cm.

---

## Common Mistakes
- Using $\sin\theta$ instead of $\cos\theta$ in $\Phi=BA\cos\theta$ (the angle is to the *normal*).
- Forgetting the factor $N$ for multi-turn coils.
- Thinking the induced field opposes the *original* field. It opposes the *change* in flux: if the flux is decreasing, the induced field points the *same* way as the original.
- Believing that no flux means no emf: it is $d\Phi/dt$ that matters (a generator's emf is largest when the flux is zero).
- Forgetting the magnetic force $BIl$ on a moving rod when working out how much external force is needed.
- Applying $\varepsilon=Blv$ when the velocity is not perpendicular to $\vec B$ and the rod.
- Believing that an inductor opposes the *current*; it opposes the *change* of current.
- Using the time-constant formula for the RC circuit ($RC$) in an LR circuit ($L/R$), or applying $e^{-t/\tau}$ to the wrong quantity (the growth of current is $1-e^{-t/\tau}$).
- Applying the transformer formula to a DC supply; or thinking a transformer creates power (it trades voltage for current).
- Treating the induced electric field as conservative (it has no potential).
- Forgetting that the voltage across an ideal inductor at $t=0^+$ equals the full emf in the LR circuit.
- Calculating charge flow $\Delta Q=N\Delta\Phi/R$ with the *rate* of change rather than total change.

---

## Practice Sets

### Level A (Basic)
1. Find the flux through a 0.20 m × 0.20 m loop in a 0.50 T field when the normal makes $60^\circ$ with the field.
2. A 50-turn coil experiences a flux change of 0.020 Wb in 0.40 s. Find the average emf.
3. A 0.30 m rod moves at 2.0 m/s perpendicular to a 0.40 T field. Find the emf across its ends.
4. The north pole of a magnet is moved toward a coil, as in the figure of Section 3. Which face of the coil becomes a north pole?
5. In problem 3 the rod is on rails forming a circuit of resistance 0.60 Ω. Find the current and the magnetic force on the rod.
6. A coil has $L=0.20$ H and the current changes at 5.0 A/s. Find the self-induced emf.
7. Find the energy in a 50 mH inductor carrying 2.0 A.
8. Find the time constant of an LR circuit with $L=0.10$ H and $R=20\ \Omega$.
9. A generator has 200 turns of area 0.020 m² in a 0.30 T field rotating at 60 Hz. Find the peak emf.
10. A transformer has 1200 primary turns and 120 secondary turns. The primary voltage is 240 V. Find the secondary voltage.
11. In problem 10 the secondary drives a 6.0 Ω resistor. Find the secondary and (ideal) primary currents.
12. Find the self-inductance of a solenoid with 1000 turns, length 0.50 m, area $2.0\times10^{-4}\ \text{m}^2$.

### Level B (Standard)
1. A loop of area $0.010\ \text{m}^2$ lies perpendicular to $B=0.20\sin(100\pi t)$ T. Find the maximum emf.
2. A rod of 0.50 m slides at 3.0 m/s on rails in $B=0.80$ T, with $R=4.0\ \Omega$. Find $\varepsilon$, $I$, the force to keep it moving uniformly and the power. Verify that $Fv=I^2R$.
3. A copper disc of radius 0.20 m spins at 20 revolutions per second in a field of 0.50 T perpendicular to it. Find the emf between axis and rim.
4. A rod of 0.020 kg slides down vertical rails 0.50 m apart in a 0.40 T horizontal field; the circuit resistance is 0.20 Ω. Find the terminal speed.
5. A rod ($m=0.10$ kg, $l=0.40$ m, $B=0.50$ T, $R=0.50\ \Omega$) is projected at 6.0 m/s along rails. Find $\tau$, the speed after 1.0 s and the distance travelled before stopping.
6. An LR circuit has $\varepsilon=24$ V, $R=12\ \Omega$, $L=0.60$ H. Find $I$ and $V_L$ at $t=0.10$ s.
7. For the circuit in problem 6, find the time for the current to reach half its final value.
8. For the circuit in problem 6, find the final stored energy and the power delivered by the battery in steady state.
9. A long solenoid has $n=2000\ \text{m}^{-1}$. A coil of 100 turns and area $1.0\times10^{-3}\ \text{m}^2$ surrounds it. Find $M$ and the emf if $dI/dt=50$ A/s.
10. A plant delivers 10 kW at 400 V; a transformer raises the voltage to 20 kV for a line of 10 Ω resistance. Find the line current and power loss with and without the transformer.
11. Inside a solenoid of radius 5.0 cm, $B$ changes at 0.50 T/s. Find the induced field at 2.0 cm and at 10 cm from the axis.
12. A circular parallel-plate capacitor of radius 4.0 cm has a field changing at $1.0\times10^{12}$ V/(m·s). Find the displacement current.

### Level C (Challenge)
1. A rectangular loop (0.20 m parallel to a long straight wire, 0.10 m perpendicular to it) has its near side 0.050 m from the wire. Find the mutual inductance, and the emf if the wire's current of 10 A drops to zero in 0.010 s.
2. A rod ($m=0.10$ kg, $l=0.40$ m) on horizontal rails in $B=0.50$ T is connected to a battery $\varepsilon=6.0$ V in series with $R=2.0\ \Omega$. Find the initial current and acceleration, the terminal speed and the time constant of the approach.
3. Derive the inductance of a toroid of rectangular cross-section and evaluate for $N=500$, $a=8.0$ cm, $b=12$ cm, $h=4.0$ cm.
4. Find the inductance per unit length of a coaxial cable with inner radius 1.0 mm and outer radius 4.0 mm.
5. Two inductors $L_1=2.0$ H and $L_2=3.0$ H have coupling coefficient $k=0.50$. Find the total inductance in series aiding and in series opposing.
6. A thin ring (radius 5.0 cm, resistance $1.0\ \text{m}\Omega$, inductance 0.10 μH) is placed in a field increasing at 2.0 T/s. Find the steady induced current and the time constant. Solve the equation $L\,dI/dt+IR=-d\Phi/dt$.
7. Show that Maxwell's correction makes the field outside the plates of a circular capacitor equal to that of the wire. Find $B$ at $r=8.0$ cm when the charging current is 2.0 A.
8. Find the magnetic energy density in a 1.0 T field and the electric field strength that stores the same energy density.

---

## Chapter Summary
- Flux $\Phi=\int\vec B\cdot d\vec A$; Faraday: $\varepsilon=-N\,d\Phi/dt$; Lenz: the induced current opposes the change.
- Motional emf $Blv$; rotating rod $\tfrac12B\omega l^2$; sliding rod: $\tau=mR/B^2l^2$, $v_t=mgR/B^2l^2$.
- Induced $\vec E$ is non-conservative: $\oint\vec E\cdot d\vec l=-d\Phi/dt$; in a solenoid $E=\tfrac r2\,dB/dt$ inside.
- Eddy currents: braking and heating; laminations reduce losses.
- Inductance: $\varepsilon=-L\,dI/dt$; $L=\mu_0N^2A/l$; $U=\tfrac12LI^2$, $u_B=B^2/2\mu_0$.
- LR: $I=\frac\varepsilon R(1-e^{-t/\tau})$, decay $I_0e^{-t/\tau}$, $\tau=L/R$.
- Generator $\varepsilon=NBA\omega\sin\omega t$; transformer $V_2/V_1=N_2/N_1=I_1/I_2$.
- Displacement current $\varepsilon_0\,d\Phi_E/dt$ completes Maxwell's four equations.

## Formula Sheet
| Quantity | Equation | Symbols |
|---|---|---|
| Flux | $\Phi=BA\cos\theta$ | Wb |
| Faraday | $\varepsilon=-N\,d\Phi/dt$ | |
| Charge | $\Delta Q=N\Delta\Phi/R$ | |
| Motional emf | $\varepsilon=Blv$ | |
| Rotating rod | $\varepsilon=\tfrac12B\omega l^2$ | |
| Induced $E$ (solenoid) | $\frac r2\left\lvert\frac{dB}{dt}\right\rvert$, $\frac{R^2}{2r}\left\lvert\frac{dB}{dt}\right\rvert$ | inside, outside |
| Self-induction | $\varepsilon=-L\,dI/dt$ | H |
| Solenoid | $L=\mu_0N^2A/l$ | |
| Mutual | $\varepsilon_2=-M\,dI_1/dt$ | |
| Energy | $U=\tfrac12LI^2$; $u_B=B^2/2\mu_0$ | |
| LR growth | $I=\frac\varepsilon R(1-e^{-t/\tau})$ | $\tau=L/R$ |
| LR decay | $I=I_0e^{-t/\tau}$ | |
| Generator | $\varepsilon=NBA\omega\sin\omega t$ | |
| Transformer | $\frac{V_2}{V_1}=\frac{N_2}{N_1}=\frac{I_1}{I_2}$ | ideal |
| Displacement current | $I_d=\varepsilon_0\,d\Phi_E/dt$ | |

## Answer Key

### Level A
- **A1.** $0.010$ Wb
- **A2.** $2.5$ V
- **A3.** $0.24$ V
- **A4.** The face toward the magnet becomes a north pole
  - The coil repels the approaching N pole
  - The induced current is counter-clockwise as seen from the magnet
- **A5.** $I=0.40$ A
  - $F=BIl=(0.40)(0.40)(0.30)=0.048$ N, opposing the motion
- **A6.** $1.0$ V
- **A7.** $0.10$ J
- **A8.** $5.0$ ms
- **A9.** $\omega=377$ rad/s; $\varepsilon_0=452$ V
- **A10.** $24$ V
- **A11.** $I_2=4.0$ A; $I_1=0.40$ A
- **A12.** $5.0\times10^{-4}$ H

### Level B
- **B1.** $\varepsilon_{max}=A(0.20)(100\pi)=0.63$ V
- **B2.** $\varepsilon=1.2$ V; $I=0.30$ A; $F=0.12$ N; $P=0.36$ W
  - $Fv=0.36$ W $=I^2R$ ✓
- **B3.** $\omega=126$ rad/s; $\varepsilon=\tfrac12B\omega R^2=1.26$ V
- **B4.** $v_t=mgR/(B^2l^2)=(0.020)(9.8)(0.20)/(0.16\times0.25)=0.98$ m/s
- **B5.** $\tau=mR/(B^2l^2)=1.25$ s
  - $v(1.0)=6.0e^{-0.8}=2.7$ m/s
  - Distance $=7.5$ m
- **B6.** $\tau=0.050$ s; $I=2.0(1-e^{-2})=1.73$ A; $V_L=24e^{-2}=3.25$ V
- **B7.** $t=\tau\ln2=0.035$ s
- **B8.** $U=\tfrac12(0.60)(2.0)^2=1.2$ J
  - $P=\varepsilon I=48$ W (all dissipated in $R$)
- **B9.** $M=\mu_0nN_2A=2.5\times10^{-4}$ H; $\varepsilon=12.6$ mV
- **B10.** With transformer: $I=0.50$ A, loss $2.5$ W
  - Without: $I=25$ A, loss $6.25$ kW
- **B11.** Inside: $E=\tfrac r2\dot B=5.0\times10^{-3}$ V/m
  - Outside: $\dfrac{R^2}{2r}\dot B=6.25\times10^{-3}$ V/m
- **B12.** $I_d=\varepsilon_0A\,dE/dt=(8.85\times10^{-12})(\pi\times0.0016)(10^{12})=0.045$ A

### Level C
- **C1.** $M=\dfrac{\mu_0a}{2\pi}\ln3=4.4\times10^{-8}$ H; $\varepsilon=M\,\Delta I/\Delta t=44\ \mu$V
  - Flux: $\Phi=\dfrac{\mu_0Ia}{2\pi}\ln\dfrac{d+b}{d}$
- **C2.** $I_0=3.0$ A; $F_0=BI_0l=0.60$ N; $a_0=6.0\ \text{m/s}^2$
  - $v_t=\varepsilon/Bl=30$ m/s; $\tau=mR/B^2l^2=5.0$ s
  - Start from $m\,\dot v=Bl(\varepsilon-Blv)/R$
- **C3.** $L=\dfrac{\mu_0N^2h}{2\pi}\ln\dfrac ba=8.1\times10^{-4}$ H
- **C4.** $L/l=\dfrac{\mu_0}{2\pi}\ln\dfrac ba=2.8\times10^{-7}$ H/m
  - Flux per unit length between conductors: $\int_a^b\frac{\mu_0I}{2\pi r}dr$
- **C5.** $M=k\sqrt{L_1L_2}=1.22$ H
  - Aiding: $7.4$ H
  - Opposing: $2.6$ H
- **C6.** Steady $I=15.7$ A; $\tau=L/R=1.0\times10^{-4}$ s
  - $L\dot I+IR=-\pi a^2\dot B$ gives $I=\dfrac{\pi a^2\dot B}{R}(1-e^{-t/\tau})$ in magnitude
  - Steady value: $(7.85\times10^{-3})(2.0)/(10^{-3})=15.7$ A
- **C7.** $B=\mu_0I/2\pi r=5.0\times10^{-6}$ T
  - For $r>R$ the Ampère–Maxwell law gives $B(2\pi r)=\mu_0I_d$ with $I_d=I$
- **C8.** $u_B=3.98\times10^5\ \text{J/m}^3$
  - $\tfrac12\varepsilon_0E^2=u_B$ gives $E=cB=3.0\times10^8$ V/m
