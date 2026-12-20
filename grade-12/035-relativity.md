# Chapter 35 — Special Relativity
*Grade 12*

## Learning Goals
By the end of this chapter you will be able to:
- State Einstein's two postulates and explain why they force us to give up absolute time and absolute simultaneity.
- Derive and apply time dilation, length contraction and the relativity of simultaneity.
- Derive the Lorentz transformation and use it to relate the coordinates of events in two inertial frames.
- Derive and apply the relativistic velocity-addition rule and the relativistic Doppler effect.
- Use relativistic momentum, total energy and kinetic energy, including the invariant relation $E^2=(pc)^2+(mc^2)^2$, in collisions and decays.
- Interpret $E=mc^2$ and compute thresholds, binding energies and energy releases from mass changes.
- Use the spacetime interval and spacetime diagrams to classify pairs of events as timelike, lightlike or spacelike.
- Resolve the twin paradox and other apparent paradoxes by careful bookkeeping of events.

## Key Terms
**inertial frame**, **postulates of relativity**, **event**, **proper time**, **proper length**, **time dilation**, **length contraction**, **relativity of simultaneity**, **Lorentz factor** $\gamma$, **Lorentz transformation**, **velocity addition**, **relativistic momentum**, **rest energy**, **total energy**, **invariant**, **spacetime interval**, **light cone**, **worldline**, **rapidity**, **relativistic Doppler effect**, **twin paradox**.

---

## 1. Why Relativity? The Crisis of the Ether

Newtonian mechanics has a relativity principle of its own, due to Galileo: the laws of mechanics look the same in every frame moving at constant velocity. If a frame $S'$ moves at velocity $v$ relative to $S$ along $x$, the Galilean transformation says
$$x'=x-vt,\qquad t'=t,\qquad u'=u-v.$$
Maxwell's equations ([Chapter 31](031-em-waves.md)) predict that light waves move at $c=1/\sqrt{\mu_0\varepsilon_0}\approx 3.00\times10^{8}$ m/s. In the Galilean picture that cannot be true in every frame: a runner chasing a light pulse at $0.9c$ should see it creep away at $0.1c$. Nineteenth-century physicists therefore assumed light travels through a medium, the "ether", and that Maxwell's equations hold only in the frame of the ether.

The experiment of Michelson and Morley (1887) tried to detect Earth's motion through the ether by comparing round-trip light times along perpendicular arms. They found no effect. Every attempt since, from stellar aberration to modern optical-cavity experiments, has agreed. In 1905 Einstein took the null result at face value and made it a principle.

### The two postulates
1. **Principle of relativity.** The laws of physics are the same in all inertial frames.
2. **Constancy of the speed of light.** The speed of light in vacuum has the same value $c$ in every inertial frame, independent of the motion of the source or the observer.

Postulate 2 is deeply strange: if a flash of light moves at $c$ in your frame, it also moves at $c$ in the frame of a spaceship chasing the flash. The only way out is that *lengths and times are not the same in different frames*. Everything else in this chapter, including $E=mc^2$, follows from these two statements and some algebra.

> **Why it works.** The two postulates are consistent because the Galilean transformation is replaced by the Lorentz transformation (Section 5). The Galilean rules are the limit $v\ll c$, which is why everyday experience never showed the discrepancy.

**Events and frames.** An *event* is something that happens at a definite place and time, e.g. a flash at $(x,y,z,t)$. A *frame* is a set of rulers and synchronized clocks. Two observers disagree about the coordinates of events, but they agree whether two things coincide *at the same point and the same time*: if two particles collide in one frame, they collide in all frames.

---

## 2. The Relativity of Simultaneity

Imagine a long train moving at speed $v$ along a straight track. A passenger M′ stands exactly at the midpoint. Two lightning flashes strike the front and rear ends. In the train frame the flashes are simultaneous if their light pulses reach M′ at the same moment (M′ is equidistant from both ends and light moves at $c$ both ways in the train frame).

Now take the ground frame. The pulses still arrive at M′ at the *same event*. But in the ground frame M′ is moving toward the front pulse and away from the rear pulse. For both pulses to meet M′ simultaneously, the rear pulse must have started *earlier*, since it has to catch up with a receding observer.

![Relativity of simultaneity](assets/ch035-simultaneity.svg)

Events simultaneous in one frame are not simultaneous in another, if they are separated along the direction of relative motion. The quantitative statement (derived in Section 5) is
$$\Delta t'=\gamma\left(\Delta t-\frac{v\,\Delta x}{c^{2}}\right).$$
If $\Delta t=0$ then $\Delta t'=-\gamma v\Delta x/c^2\neq 0$. **Time order of two events can flip only if the events could not be connected by a light signal**; for such events nothing is violated because no cause-and-effect link exists (Section 10).

---

## 3. Time Dilation

### Light-clock derivation
Build a clock from two parallel mirrors a distance $L$ apart, with a light pulse bouncing between them. One round trip is one "tick". In the clock's own rest frame the pulse goes up and down, so
$$\Delta t_0=\frac{2L}{c}.$$
This is the **proper time**, the time between two events that occur at the *same place* in some frame, as measured by a single clock there.

Now view the same clock in a frame where it moves sideways at speed $v$. During one tick the clock moves a horizontal distance $v\Delta t$, so the light follows a slanted path. Each half of the path has length $\sqrt{L^{2}+(v\Delta t/2)^{2}}$ and light moves at $c$ (postulate 2), so
$$\left(\frac{c\Delta t}{2}\right)^{2}=L^{2}+\left(\frac{v\Delta t}{2}\right)^{2}.$$
Substituting $L=c\Delta t_0/2$,
$$c^2\Delta t^2-v^2\Delta t^2=c^2\Delta t_0^{2}\;\Rightarrow\;\Delta t=\frac{\Delta t_0}{\sqrt{1-v^{2}/c^{2}}}=\gamma\,\Delta t_0 .$$

![Light clock](assets/ch035-light-clock.svg)

The **Lorentz factor** is
$$\gamma=\frac{1}{\sqrt{1-\beta^{2}}},\qquad \beta=\frac{v}{c}.$$
It is always at least 1 and grows without bound as $v\to c$:

| $v/c$ | 0.1 | 0.5 | 0.6 | 0.8 | 0.9 | 0.99 | 0.999 |
|---|---|---|---|---|---|---|---|
| $\gamma$ | 1.005 | 1.155 | 1.250 | 1.667 | 2.294 | 7.089 | 22.37 |

![Lorentz factor graph](assets/ch035-gamma.svg)

**Why it works.** A moving clock runs slow *as seen from* the frame in which it moves. Nothing is wrong with the clock; it is the geometry of space and time. The effect is symmetric: each of two inertial observers sees the other's clock running slow. This is consistent because each uses *their own* synchronized clocks to compare, and (by Section 2) the other's clocks are not synchronized in their frame.

**Experimental evidence.**
- Cosmic-ray muons (proper mean life $2.20\ \mu$s) created about 15 km up reach the ground in large numbers. Without dilation they would travel only $c\tau\approx 660$ m on average.
- Atomic clocks flown on airplanes (Hafele–Keating, 1971) and GPS satellites (whose clocks need corrections of tens of microseconds per day, combining special- and general-relativistic effects) confirm the formula.
- Accelerator particles with large $\gamma$ live much longer in the lab than at rest.

---

## 4. Length Contraction

An observer in a frame where a rod is at rest measures its **proper length** $L_0$. A second observer, moving at speed $v$ along the rod, measures its length by noting where its two ends are *at the same time in their frame*.

**Derivation.** Let the second frame's observer travel along a rod of proper length $L_0$. In the rod's rest frame, the traveller takes $t_{\text{rod}}=L_0/v$ to go from one end to the other. This is a time between two events at different places in the rod frame, so it is *not* proper time. The traveller's own clock is at the same place for both events (it is with the traveller), so it records the proper time $\Delta t_0=t_{\text{rod}}/\gamma$. In the traveller's frame the rod moves at $v$ and passes in time $\Delta t_0$, so its length is
$$L=v\,\Delta t_0=\frac{v L_0/v}{\gamma}=\frac{L_0}{\gamma}.$$

$$\boxed{L=\frac{L_0}{\gamma}=L_0\sqrt{1-v^{2}/c^{2}}}$$

- Contraction occurs only **along the direction of motion**; perpendicular dimensions are unchanged.
- It is also symmetric: each observer sees the other's rulers shortened.
- A cube moving along an axis is *measured* to be a shortened box; what a camera photographs is also affected by light-travel times (the object appears rotated rather than squashed).

**Muon revisited.** In the muon's frame the atmosphere is contracted by $\gamma$, so the muon can cross it in a few microseconds. In the Earth frame the muon's clock is slow. Both pictures predict the same survival fraction, a good consistency check (Example 1).

---

## 5. The Lorentz Transformation

Let $S'$ move at velocity $v$ along $+x$ relative to $S$; the axes are parallel and the origins coincide at $t=t'=0$. We look for a linear transformation (linear, because uniform motion must map to uniform motion)
$$x'=\gamma(x-vt),$$
the factor $\gamma$ being the same in the inverse transformation by the principle of relativity (with $v\to -v$):
$$x=\gamma(x'+vt').$$

**Derivation.** A flash emitted at the common origin at $t=t'=0$ spreads as a sphere at speed $c$ in both frames. Along $x$: $x=ct$ and $x'=ct'$. Substitute into $x'=\gamma(x-vt)$ and $x=\gamma(x'+vt')$:
$$ct'=\gamma(c-v)t,\qquad ct=\gamma(c+v)t'.$$
Multiply the two equations: $c^{2}tt'=\gamma^{2}(c^{2}-v^{2})tt'$, hence
$$\gamma=\frac{1}{\sqrt{1-v^{2}/c^{2}}}.$$
Now eliminate $x$ from $x=\gamma(x'+vt')$ using $x'=\gamma(x-vt)$:
$$x=\gamma^{2}(x-vt)+\gamma vt'\;\Rightarrow\;t'=\frac{x-\gamma^{2}(x-vt)}{\gamma v}=\gamma\left(t-\frac{vx}{c^{2}}\right),$$
using $1-\gamma^{2}=-\gamma^{2}v^{2}/c^{2}$.

$$\boxed{x'=\gamma(x-vt),\quad y'=y,\quad z'=z,\quad t'=\gamma\!\left(t-\frac{vx}{c^{2}}\right)}$$
$$\boxed{x=\gamma(x'+vt'),\qquad t=\gamma\!\left(t'+\frac{vx'}{c^{2}}\right)}$$

For differences between two events, replace each coordinate by its difference.

**Recovering the earlier results.**
- *Time dilation:* a clock at rest in $S'$ at fixed $x'$: $\Delta t=\gamma(\Delta t'+v\Delta x'/c^{2})=\gamma\Delta t'$.
- *Length contraction:* a rod at rest in $S'$ has $\Delta x'=L_0$. Measure its ends in $S$ simultaneously ($\Delta t=0$): $\Delta x'=\gamma(\Delta x-v\cdot 0)$, so $\Delta x=L_0/\gamma$.
- *Simultaneity:* if $\Delta t=0$ then $\Delta t'=-\gamma v\Delta x/c^{2}$.
- *Galilean limit:* for $v\ll c$, $\gamma\to 1$ and $vx/c^{2}\to 0$.

### Velocity addition
A particle moves with velocity $u$ along $x$ in $S$. Take differentials of the Lorentz transformation:
$$dx'=\gamma(dx-v\,dt),\qquad dt'=\gamma\left(dt-\frac{v\,dx}{c^{2}}\right).$$
Dividing, with $u=dx/dt$ and $u'=dx'/dt'$,
$$\boxed{u'=\frac{u-v}{1-uv/c^{2}},\qquad u=\frac{u'+v}{1+u'v/c^{2}}}$$

**Why it works.** If $u=c$ then $u'=(c-v)/(1-v/c)=c$ exactly. A light pulse has speed $c$ in every frame. Also, if $u'<c$ and $v<c$ then $u<c$: **no combination of subluminal speeds reaches $c$.**

**Rapidity (optional).** Define $\beta=\tanh\phi$. Then $\gamma=\cosh\phi$, $\gamma\beta=\sinh\phi$, and the velocity-addition formula becomes $\phi=\phi_1+\phi_2$ by the identity $\tanh(a+b)=\dfrac{\tanh a+\tanh b}{1+\tanh a\tanh b}$. Rapidities add just like Galilean velocities do.

For velocity components perpendicular to the motion, $u'_y=u_y/[\gamma(1-vu_x/c^2)]$; the perpendicular speed changes because time changes, even though $y$ does not.

---

## 6. Relativistic Doppler Effect

A source at rest in its own frame emits pulses with period $T_0$ (proper period). In the observer's frame the source moves directly **away** at speed $v$.
- Successive pulses are emitted $\gamma T_0$ apart (time dilation).
- Between emissions the source moves a further distance $v\gamma T_0$, which light takes $v\gamma T_0/c$ extra to cross.

So the observed period is
$$T=\gamma T_0(1+\beta)=T_0\sqrt{\frac{1+\beta}{1-\beta}}.$$
In terms of frequency and wavelength,
$$\boxed{f_{\text{obs}}=f_0\sqrt{\frac{1-\beta}{1+\beta}}\ \ (\text{receding}),\qquad f_{\text{obs}}=f_0\sqrt{\frac{1+\beta}{1-\beta}}\ \ (\text{approaching})}$$
$$\lambda_{\text{obs}}=\lambda_0\sqrt{\frac{1+\beta}{1-\beta}}\ \ (\text{receding}).$$

Unlike sound, the formula depends only on the *relative* velocity (no medium). For $v\ll c$ it reduces to $f\approx f_0(1\mp v/c)$, matching the classical result. For motion perpendicular to the line of sight in the observer's frame, $f=f_0/\gamma$ — a purely relativistic **transverse Doppler shift** that is a direct test of time dilation. Astronomers define redshift $z=(\lambda_{\text{obs}}-\lambda_0)/\lambda_0$.

---

## 7. Relativistic Momentum and Energy

### Why momentum must change
If momentum were $mv$, conservation of momentum in one frame would be violated in another frame whose coordinates are related by the Lorentz transformation. The fix is to define
$$\boxed{\vec p=\gamma m\vec v},$$
where $m$ is the (invariant) **rest mass**. This reduces to $mv$ at low speed and makes $\vec p$ conserved in all frames. Newton's second law keeps its form $\vec F=d\vec p/dt$, but $\vec F\neq m\vec a$ in general. As $v\to c$, $p\to\infty$, which is why no finite force can accelerate a massive particle to $c$.

### Energy
The relativistic **work–energy theorem**: the kinetic energy $K$ is the work done by the net force along the path. For 1D motion from rest, using $F=dp/dt$,
$$K=\int F\,dx=\int\frac{dp}{dt}\,dx=\int v\,dp.$$
Integrate by parts, $\int v\,dp=pv-\int p\,dv$, with $p=\gamma mv$:
$$K=\gamma mv^{2}-m\int_0^v\frac{v\,dv}{\sqrt{1-v^{2}/c^{2}}}=\gamma mv^{2}+mc^{2}\sqrt{1-v^{2}/c^{2}}-mc^{2}.$$
Since $\gamma mv^{2}+mc^{2}/\gamma=\gamma mc^{2}(\beta^{2}+1-\beta^{2})=\gamma mc^{2}$,
$$\boxed{K=(\gamma-1)mc^{2}}.$$
Rearranged, $\gamma mc^{2}=mc^{2}+K$. We define
$$\text{rest energy: }E_0=mc^{2},\qquad\text{total energy: }E=\gamma mc^{2}=K+mc^{2}.$$

**Low-speed check.** Expand $\gamma\approx 1+\tfrac12\beta^{2}+\tfrac38\beta^{4}$: $K\approx\tfrac12mv^{2}+\tfrac38mv^{4}/c^{2}$. At $v=0.1c$ the exact $K$ is only 0.76 % bigger than $\tfrac12mv^{2}$.

### The energy–momentum relation
From $E=\gamma mc^{2}$ and $pc=\gamma\beta mc^{2}$:
$$E^{2}-(pc)^{2}=\gamma^{2}m^{2}c^{4}(1-\beta^{2})=m^{2}c^{4}.$$
$$\boxed{E^{2}=(pc)^{2}+(mc^{2})^{2}},\qquad \frac{v}{c}=\frac{pc}{E}.$$
Useful consequences:
- $pc=\sqrt{K^{2}+2Kmc^{2}}$.
- A massless particle ($m=0$) has $E=pc$ and must move at $v=c$; a photon has $E=hf$ and $p=hf/c=h/\lambda$ ([Chapter 36](036-quantum-photons.md)).
- Energy units: the electron-volt. $m_ec^{2}=0.511$ MeV, $m_pc^{2}=938.3$ MeV, and momentum is conveniently quoted in MeV/$c$.

### Mass–energy equivalence
The rest energy $E_0=mc^{2}$ is the energy locked in mass. When a system's internal energy changes by $\Delta E_{\text{int}}$, its mass changes by $\Delta m=\Delta E_{\text{int}}/c^{2}$. Energy released in chemical reactions changes mass by about one part in $10^{9}$ (unmeasurable); in nuclear reactions by about one part in $10^{3}$ ([Chapter 38](038-nuclei.md)). The Sun converts about $4\times10^{9}$ kg of mass to radiation each second. Particle–antiparticle annihilation converts the entire rest mass to energy.

**Conservation of mass is replaced by conservation of energy**: total energy $E=\sum\gamma_i m_ic^{2}$ and total momentum $\vec P=\sum\gamma_im_i\vec v_i$ are conserved in an isolated system. The *rest mass of a system* is not the sum of constituent rest masses.

---

## 8. Invariants and Four-Vector Thinking

An **invariant** has the same value in all inertial frames.

| Quantity | Invariant combination |
|---|---|
| Spacetime interval | $(\Delta s)^{2}=(c\Delta t)^{2}-(\Delta x)^{2}-(\Delta y)^{2}-(\Delta z)^{2}$ |
| Energy–momentum | $E^{2}-(pc)^{2}=m^{2}c^{4}$ |
| Speed of light | $c$ |
| Charge | $q$ |
| Proper time and proper length | by definition |

**Invariance of the interval.** In $S$ and $S'$ we have $c\Delta t'=\gamma(c\Delta t-\beta\Delta x)$ and $\Delta x'=\gamma(\Delta x-\beta c\Delta t)$, so
$$(c\Delta t')^{2}-(\Delta x')^{2}=\gamma^{2}\left[(c\Delta t)^{2}(1-\beta^{2})-(\Delta x)^{2}(1-\beta^{2})\right]=(c\Delta t)^{2}-(\Delta x)^{2}.$$

The pair $(ct,x)$ transforms like $(E/c,\,p)$: the same algebra shows that for a system the combination $E_{\text{tot}}^{2}-(P_{\text{tot}}c)^{2}$ is invariant. This is the tool for threshold problems: compute the invariant $s=E_{\text{tot}}^{2}-(P_{\text{tot}}c)^{2}$ in the lab and in the centre-of-momentum (CM) frame, where $P=0$ and $\sqrt{s}$ is the total energy available for making new particles.

**Threshold (fixed target).** A projectile of mass $m_1$, total energy $E_1$ hits a stationary target of mass $m_2$. Then $s=(m_1^{2}+m_2^{2})c^{4}+2E_1m_2c^{2}$. At threshold all products are at rest in the CM frame, so $\sqrt{s}=\sum M_{\text{products}}c^{2}$ (Examples 7 and 11).

---

## 9. Spacetime Diagrams and the Interval

Plot $ct$ vertically and $x$ horizontally. Light rays are lines at 45°. A particle traces a **worldline** whose slope always has magnitude steeper than 45° (speed less than $c$). The light cone through an event $O$ separates the diagram into regions:

![Light cone](assets/ch035-spacetime.svg)

For two events separated by $(\Delta t,\Delta x)$:
- **Timelike** $(c\Delta t)^{2}\gt(\Delta x)^{2}$: $(\Delta s)^{2}\gt0$. One can travel between the events at less than $c$; there is a frame in which they happen at the same place, and the proper time is $\Delta\tau=\Delta s/c$. Their time order is the same in all frames, so cause can precede effect.
- **Lightlike** $(\Delta s)^{2}=0$: connected by a light signal.
- **Spacelike** $(c\Delta t)^{2}\lt(\Delta x)^{2}$: no signal can connect them; there is a frame in which they are simultaneous, and the proper distance is $\sqrt{-(\Delta s)^{2}}$. Their time order depends on the frame.

**Proper time along a worldline** is $d\tau=dt\sqrt{1-v(t)^{2}/c^{2}}$, so $\Delta\tau=\int\sqrt{1-v^{2}/c^{2}}\,dt$. The proper time measured by a clock is the length of its worldline, and between two events a straight worldline gives the *longest* proper time.

The $x'$ and $ct'$ axes of a moving frame are tilted symmetrically about the 45° line (the angle $\theta$ satisfies $\tan\theta=\beta$). The line of simultaneity in $S'$ is parallel to the $x'$ axis, which is why simultaneity is relative.

---

## 10. Causality and the Cosmic Speed Limit

Suppose a signal could travel at $u\gt c$. In frame $S'$, a signal sent from the origin that arrives at $\Delta x=u\Delta t$ would have $\Delta t'=\gamma\Delta t(1-vu/c^{2})$, negative if $v\gt c^{2}/u$. Then the effect would precede the cause in $S'$, producing paradoxes (a message that prevents its own sending). Relativity therefore forbids signals faster than $c$. Things that appear to move faster than $c$ (a laser-spot sweeping across the Moon, shadows, the phase velocity of waves) carry no information.

---

## 11. The Twin Paradox

Twin A stays on Earth. Twin B travels to a star 4 light-years away at $0.8c$ and returns at the same speed. A's clock records $t=8\,\text{ly}/0.8c=10$ yr. B's clock records, by time dilation, $10\,\text{yr}/\gamma=10/1.667=6$ yr.

*Why is it not symmetric?* Twin A stays in one inertial frame. Twin B must **change frames** (accelerate) at the turnaround. Looking at B's frames: on the outward leg, B regards A's clock as slow; but when B turns around, the line of simultaneity swings, and B's reckoning of what the Earth clock reads *jumps* forward during the turn. After the jump, the totals agree: A ages 10 yr, B 6 yr.

![Twin paradox](assets/ch035-twins.svg)

The cleanest viewpoint is geometric: **proper time is path length in spacetime** with Minkowski signs. B's bent path has less proper time than A's straight path. The experiment has been done with clocks and with unstable particles in storage rings (muons circling in a ring live longer by the factor $\gamma$).

---

## 12. Relativity and Everyday Technology

- **GPS.** Satellite clocks run slow by about $7\ \mu$s per day from their speed ($\approx3.9$ km/s) and fast by about $45\ \mu$s per day from weaker gravity (general relativity): net $+38\ \mu$s per day, which would accumulate to kilometres of position error per day without correction.
- **Particle accelerators.** Beam physics is entirely relativistic. At the LHC a proton has $\gamma\approx7000$.
- **Nuclear power and stellar fusion** (E = mc² applied to mass defect).
- **PET scanners** use electron–positron annihilation to two 511 keV photons.

---

## Worked Examples

### Example 1 — Cosmic-ray muons

Muons are created at altitude 15 km and move straight down at $v=0.995c$. Their proper mean life is $\tau_0=2.20\ \mu$s. What fraction reach the ground (a) ignoring and (b) including relativity?

**Given:**
- $h=15\,000$ m
- $v=0.995c=2.985\times10^{8}$ m/s
- $\tau_0=2.20\times10^{-6}$ s

**Find:** survival fraction $N/N_0$ without and with relativity.

**Solution:**

**Step 1 — Lab-frame flight time.**

$$t=\frac{h}{v}=\frac{15\,000}{2.985\times10^{8}}=5.025\times10^{-5}\ \text{s}=50.3\ \mu\text{s}$$

**Step 2 — (a) Without time dilation.** Decay uses the lab time directly.

$$\frac{N}{N_0}=e^{-t/\tau_0}=e^{-50.25/2.20}=e^{-22.8}\approx1.2\times10^{-10}$$

**Step 3 — (b) Including relativity.** First find the Lorentz factor.

$$\gamma=\frac{1}{\sqrt{1-0.995^{2}}}=10.01$$

The muon's own clock records the proper time.

$$t_0=\frac{t}{\gamma}=5.02\ \mu\text{s}$$

$$\frac{N}{N_0}=e^{-5.02/2.20}=e^{-2.28}=0.102$$

**Check:** About 10 % survive, matching observation; relativity changes the answer by nine orders of magnitude. In the muon frame the 15 km is contracted to $15\,000/10.01=1.50$ km, travelled in $1.50\ \text{km}/(0.995c)=5.02\ \mu$s — the same ✓.

**Answer:** (a) $N/N_0\approx1.2\times10^{-10}$; (b) $N/N_0\approx0.10$.

### Example 2 — Length contraction

A spaceship has proper length 120 m and passes Earth at $0.80c$. Find its length in the Earth frame and the time it takes to pass a marker.

**Given:**
- $L_0=120$ m
- $v=0.80c=2.40\times10^{8}$ m/s

**Find:**
- Contracted length $L$
- Passing time $t$

**Solution:**

**Step 1 — Lorentz factor.**

$$\gamma=\frac{1}{\sqrt{1-0.64}}=1.667$$

**Step 2 — Contracted length in the Earth frame.**

$$L=\frac{L_0}{\gamma}=\frac{120}{1.667}=72\ \text{m}$$

**Step 3 — Time to pass the marker.**

$$t=\frac{L}{v}=\frac{72}{2.40\times10^{8}}=3.0\times10^{-7}\ \text{s}$$

**Check (ship frame):** The marker moves at $0.8c$ past a 120 m ship, so the ship-frame time is the proper time of the marker's passage.

$$t_0=\frac{120}{2.40\times10^{8}}=5.0\times10^{-7}\ \text{s}$$

$$t=\frac{t_0}{\gamma}=3.0\times10^{-7}\ \text{s}\ ✓$$

**Answer:** $L=72$ m, $t=3.0\times10^{-7}$ s.

### Example 3 — Lorentz transformation of an event

Frame $S'$ moves at $v=0.60c$ relative to $S$. An event occurs at $x=600$ m, $t=3.0\ \mu$s in $S$. Find $(x',t')$.

**Given:**
- $\gamma=1.25$
- $v=1.80\times10^{8}$ m/s
- $x=600$ m, $t=3.0\ \mu$s

**Find:** $x'$ and $t'$.

**Solution:**

**Step 1 — Distance moved by the frame.**

$$vt=(1.80\times10^{8})(3.0\times10^{-6})=540\ \text{m}$$

**Step 2 — Transform the position.**

$$x'=\gamma(x-vt)=1.25(600-540)=75\ \text{m}$$

**Step 3 — Transform the time.** First the simultaneity correction.

$$\frac{vx}{c^{2}}=\frac{(1.80\times10^{8})(600)}{9.0\times10^{16}}=1.2\times10^{-6}\ \text{s}$$

$$t'=\gamma\left(t-\frac{vx}{c^{2}}\right)=1.25(3.0-1.2)\times10^{-6}=2.25\times10^{-6}\ \text{s}$$

**Check:** The interval must be invariant.

$$(ct)^2-x^2=900^2-600^2=450\,000\ \text{m}^2$$

$$(ct')^2-x'^2=675^2-75^2=450\,000\ \text{m}^2\ ✓$$

**Answer:** $x'=75$ m, $t'=2.25\ \mu$s.

### Example 4 — Velocity addition

Two spaceships leave Earth in the same direction. Ship A moves at $0.80c$, and ship B at $0.70c$ relative to A. What is B's speed relative to Earth?

**Given:**
- $v_A=0.80c$ (A relative to Earth)
- $u'=0.70c$ (B relative to A)

**Find:** $u$, B's speed relative to Earth.

**Solution:**

**Step 1 — Relativistic velocity addition.**

$$u=\frac{u'+v}{1+u'v/c^{2}}=\frac{0.70c+0.80c}{1+0.70\times0.80}=\frac{1.50c}{1.56}=0.962c$$

**Check:** Galilean addition gives $1.5c$, which is impossible. The relativistic result is below $c$ and above $0.80c$ ✓.

**Answer:** $u=0.962c$.

### Example 5 — Energy and momentum of an electron

An electron has kinetic energy 2.00 MeV. Find $\gamma$, $pc$ and $v$.

**Given:**
- $K=2.00$ MeV
- $mc^{2}=0.511$ MeV

**Find:** $\gamma$, $pc$, $v$.

**Solution:**

**Step 1 — Lorentz factor from kinetic energy.**

$$\gamma=1+\frac{K}{mc^{2}}=1+\frac{2.00}{0.511}=4.914$$

**Step 2 — Momentum from the energy–momentum relation.**

$$pc=\sqrt{K^{2}+2Kmc^{2}}=\sqrt{4.00+2.044}=2.458\ \text{MeV}$$

**Step 3 — Speed.** Use total energy $E=K+mc^2$.

$$E=2.511\ \text{MeV}$$

$$\frac{v}{c}=\frac{pc}{E}=\frac{2.458}{2.511}=0.979$$

**Check:** $\gamma=1/\sqrt{1-0.979^{2}}=4.9$ ✓. The Newtonian guess $K=\tfrac12mv^{2}$ would give $v=\sqrt{2K/m}=2.8c$, which is impossible.

**Answer:** $\gamma=4.91$, $pc=2.46$ MeV, $v=0.979c$.

### Example 6 — Mass converted to energy (calculus-based power)

The Sun radiates $P=3.8\times10^{26}$ W. How much mass does it lose each second, and how long until it loses 0.1 % of its mass $M=2.0\times10^{30}$ kg (radiation only)?

**Given:**
- $P=3.8\times10^{26}$ W
- $M=2.0\times10^{30}$ kg
- Mass loss to reach: $0.1\,\%$ of $M=2.0\times10^{27}$ kg

**Find:**
- Mass loss rate $dm/dt$
- Time to lose 0.1 % of $M$

**Solution:**

**Step 1 — Mass loss rate.** Energy radiated equals mass lost times $c^2$.

$$\frac{dm}{dt}=\frac{P}{c^{2}}=\frac{3.8\times10^{26}}{9.0\times10^{16}}=4.2\times10^{9}\ \text{kg/s}$$

**Step 2 — Time to lose $2.0\times10^{27}$ kg.**

$$t=\frac{2.0\times10^{27}}{4.2\times10^{9}}=4.7\times10^{17}\ \text{s}=1.5\times10^{10}\ \text{yr}$$

**Check:** A staggering $4\times10^{9}$ kg per second is still a tiny fraction of $M$. The Sun's lifetime is limited by the fusion fuel (about 0.07 % of mass converted in hydrogen burning), consistent in order of magnitude ✓.

**Answer:** $dm/dt=4.2\times10^{9}$ kg/s; $t=4.7\times10^{17}$ s $\approx1.5\times10^{10}$ yr.

### Example 7 — Threshold for antiproton production

In $p+p\to p+p+p+\bar p$ one proton (kinetic energy $K$) hits a stationary proton. Find $K_{\text{th}}$.

**Given:**
- Proton rest energy $mc^{2}=938.3$ MeV
- Products at threshold: four particles of mass $m$ at rest in the CM frame

**Find:** threshold kinetic energy $K_{\text{th}}$.

**Solution:**

**Step 1 — Lab-frame energy and momentum.** The total energy and the beam momentum are

$$E_{\text{tot}}=K+2mc^{2}$$

$$p_1c=\sqrt{K^{2}+2Kmc^{2}}$$

**Step 2 — Invariant $s$.** Use $s=E_{\text{tot}}^{2}-(pc)^{2}$ and expand.

$$(K+2mc^{2})^{2}=K^{2}+4Kmc^{2}+4m^{2}c^{4}$$

$$s=(K^{2}+4Kmc^{2}+4m^{2}c^{4})-(K^{2}+2Kmc^{2})=2Kmc^{2}+4m^{2}c^{4}$$

**Step 3 — Threshold condition.** At threshold $\sqrt s=4mc^{2}$.

$$2Kmc^{2}+4m^{2}c^{4}=16m^{2}c^{4}$$

$$2Kmc^{2}=12m^{2}c^{4}$$

$$K_{\text{th}}=6mc^{2}=5630\ \text{MeV}=5.63\ \text{GeV}$$

**Check:** The naive guess $2mc^{2}$ (just the rest energy of the new pair) is wrong because momentum must be conserved, so the products carry kinetic energy; the true threshold is 3 times higher ✓.

**Answer:** $K_{\text{th}}=6mc^{2}=5.63$ GeV.

### Example 8 — Relativistic Doppler shift

The $H\alpha$ line (656.3 nm) from a distant galaxy is observed at 721.9 nm. Find the recession speed.

**Given:**
- $\lambda_0=656.3$ nm
- $\lambda_{\text{obs}}=721.9$ nm

**Find:** recession speed $v$.

**Solution:**

**Step 1 — Wavelength ratio.**

$$\frac{\lambda_{\text{obs}}}{\lambda_0}=\frac{721.9}{656.3}=1.100=\sqrt{\frac{1+\beta}{1-\beta}}$$

**Step 2 — Solve for $\beta$.** Square both sides first.

$$\frac{1+\beta}{1-\beta}=1.21$$

$$\beta=\frac{1.21-1}{1.21+1}=0.0950$$

**Step 3 — Speed.**

$$v=0.0950c=2.85\times10^{7}\ \text{m/s}$$

**Check:** The classical formula $z=v/c$ would give $v=0.100c$, a 5 % error — the size of the relativistic correction at this redshift ✓.

**Answer:** $v=0.0950c=2.85\times10^{7}$ m/s.

### Example 9 — Twin journey

A ship travels to a star that is 8.0 ly away (in the Earth frame) at $0.60c$ and returns at once. How much does each twin age?

**Given:**
- Distance (Earth frame) $=8.0$ ly each way
- $v=0.60c$, so $\gamma=1.25$

**Find:** elapsed time for the Earth twin and the ship twin.

**Solution:**

**Step 1 — Earth twin.**

$$t=\frac{2(8.0)}{0.60}=26.7\ \text{yr}$$

**Step 2 — Ship twin.** The ship's clock runs slow by $\gamma$.

$$t_0=\frac{t}{\gamma}=\frac{26.7}{1.25}=21.3\ \text{yr}$$

**Check (via contraction):** In the ship's frame the distance is $8.0/1.25=6.4$ ly each way, and $2(6.4)/0.60=21.3$ yr ✓.

**Answer:** Earth twin $26.7$ yr, ship twin $21.3$ yr.

### Example 10 — Spacetime interval

Two events have $\Delta t=5.0\ \mu$s and $\Delta x=900$ m. Classify them and find the proper time. At what speed is a frame in which they occur at the same place?

**Given:**
- $\Delta t=5.0\ \mu$s
- $\Delta x=900$ m

**Find:**
- Type of separation and proper time
- Speed of the frame in which they are co-located

**Solution:**

**Step 1 — Interval.**

$$c\Delta t=1500\ \text{m}$$

$$(\Delta s)^{2}=1500^{2}-900^{2}=1200^{2}\ \text{m}^2$$

$$\Delta s=1200\ \text{m}\quad(\text{timelike})$$

**Step 2 — Proper time.**

$$\Delta\tau=\frac{\Delta s}{c}=\frac{1200}{3.0\times10^{8}}=4.0\ \mu\text{s}$$

**Step 3 — Frame in which they are co-located.**

$$v=\frac{\Delta x}{\Delta t}=\frac{900}{5.0\times10^{-6}}=1.8\times10^{8}\ \text{m/s}=0.60c$$

**Check:** With $\gamma=1.25$, $\Delta t'=5.0/1.25=4.0\ \mu$s, equal to $\Delta\tau$ ✓.

**Answer:** Timelike, $\Delta\tau=4.0\ \mu$s, frame speed $v=0.60c$.

### Example 11 — Calculus: work to change speed

How much work is needed to accelerate an electron from $0.60c$ to $0.80c$?

**Given:**
- $v_1=0.60c$, $\gamma_1=1.250$
- $v_2=0.80c$, $\gamma_2=1.667$
- $mc^{2}=0.511$ MeV

**Find:** work $W$.

**Solution:**

**Step 1 — Work equals change in kinetic energy.**

$$W=\Delta K=(\gamma_2-\gamma_1)mc^{2}=(1.667-1.250)(0.511)\ \text{MeV}=0.213\ \text{MeV}$$

**Check:** The Newtonian estimate is too small.

$$\tfrac12m(v_2^{2}-v_1^{2})=\tfrac12(0.511)(0.64-0.36)=0.143\ \text{MeV}$$

This is 33 % too small, because $K$ grows faster than $v^{2}$ ✓.

**Answer:** $W=0.213$ MeV.

### Example 12 — Two-body collision, composite mass

A particle of mass $m$ moving at $0.60c$ collides with an identical particle at rest and they stick together. Find the speed and rest mass of the result.

**Given:**
- Moving particle: mass $m$, $v=0.60c$, $\gamma=1.25$
- Target: mass $m$ at rest

**Find:**
- Speed of the composite
- Rest mass $M$ of the composite

**Solution:**

**Step 1 — Conserved energy.**

$$E=(\gamma+1)mc^{2}=2.25\,mc^{2}$$

**Step 2 — Conserved momentum.**

$$P=\gamma\beta mc=0.75\,mc$$

**Step 3 — Speed of the composite.**

$$\frac{v}{c}=\frac{Pc}{E}=\frac{0.75}{2.25}=\frac13$$

**Step 4 — Rest mass.**

$$Mc^{2}=\sqrt{E^{2}-(Pc)^{2}}=mc^{2}\sqrt{5.0625-0.5625}=2.121\,mc^{2}$$

**Check:** $M=2.121m$ is larger than $2m$: kinetic energy has been converted into rest mass. Classical collisions conserve mass; relativistic ones conserve energy ✓.

**Answer:** $v=c/3$, $M=2.121\,m$.

---

## Common Mistakes
- Treating time dilation as an effect on a clock's mechanism. It is about the geometry of space and time and is symmetric between inertial observers.
- Using $\Delta t=\gamma\Delta t_0$ with a $\Delta t_0$ that is not a proper time. The proper time is the interval between two events at the *same location* in one frame, measured by one clock.
- Applying length contraction to the wrong length: $L_0$ is measured in the frame where the object is at rest.
- Forgetting that perpendicular lengths do not contract.
- Using $K=\tfrac12mv^{2}$ at speeds near $c$, or using $E=mc^{2}$ for a moving particle (that is rest energy; the total is $\gamma mc^{2}$).
- Adding velocities as $u+v$ at relativistic speeds; always use the Einstein rule.
- Assuming that "relativistic mass" increases. Modern usage keeps $m$ invariant and puts the speed dependence in $\gamma$ in $E$ and $p$.
- Forgetting that simultaneity is relative when asking "what is the length of a moving object?".
- Dropping $c$ factors: $E=pc$ for photons, but $E=p$ only in units where $c=1$.
- Claiming the twin paradox shows a contradiction: the two twins are not equivalent because only one changes inertial frame.

---

## Practice Sets

### Level A (basic)
1. Compute $\gamma$ for $v=0.60c$, $0.80c$ and $0.99c$.
2. A clock moving at $0.60c$ ticks a proper interval of 10 s. How long is that interval in the lab frame?
3. A rod has proper length 2.0 m and moves lengthwise at $0.80c$. Find its length in the lab.
4. A ship travels to a star 12 ly away at $0.96c$. How long does the trip take according to the ship's crew?
5. Two particles approach with speeds $0.50c$ each relative to the lab, along the same line from opposite directions. What is the speed of one relative to the other?
6. An electron moves at $0.60c$. Find its total energy and kinetic energy in MeV.
7. How much energy is released when 1.0 g of mass is converted completely to energy?
8. A proton moves at $0.80c$. Find its momentum in MeV/$c$ and in kg·m/s ($m_p=1.673\times10^{-27}$ kg).
9. A source emitting 500 nm light recedes at $0.60c$. What wavelength is observed?
10. Two events have $\Delta t=2.0\ \mu$s and $\Delta x=300$ m. Find the interval $\Delta s$ and the proper time.
11. At what speed is $\gamma=2$?
12. At what speed does the kinetic energy of a particle equal half its rest energy?

### Level B (standard)
1. Cosmic-ray muons (proper mean life $2.20\ \mu$s) are produced 15 km up and travel at $0.995c$. What fraction reach the ground (a) with and (b) without relativity?
2. In frame $S$, event A is at the origin and event B at $x=1200$ m, $t=2.0\ \mu$s. Find $\Delta x'$ and $\Delta t'$ in a frame moving at $0.80c$ along $+x$. Does the time order change?
3. A ship moving at $0.90c$ fires a probe at $0.50c$ relative to the ship, (a) forward and (b) backward. Find the probe's speed relative to Earth in each case.
4. Two rockets approach each other, each at $0.80c$ relative to Earth. Find their relative speed.
5. An electron is accelerated through 1.0 MV. Find its $\gamma$, $v/c$ and momentum $pc$ in MeV.
6. A proton has kinetic energy 1.0 GeV. Find $\gamma$, $v/c$ and $pc$. ($m_pc^{2}=0.938$ GeV.)
7. A particle of mass $M$ at rest decays into two identical particles each of mass $M/5$. Find their speed.
8. In a galaxy's spectrum the 656.3 nm line appears at 721.9 nm. What is its recession speed?
9. Find the threshold kinetic energy of a proton hitting a stationary proton to produce a neutral pion in $p+p\to p+p+\pi^{0}$ ($m_\pi c^{2}=135$ MeV, $m_pc^{2}=938.3$ MeV).
10. How much work is needed to accelerate an electron from $0.60c$ to $0.80c$?
11. A stick of length 1.0 m is at 30° to its direction of motion in its rest frame. It moves along $x$ at $0.80c$ relative to the lab. Find its length and angle in the lab.
12. A ship travels to a star 8.0 ly away at $0.60c$ and returns at the same speed. Find the elapsed time for the Earth twin and the ship twin.

### Level C (challenge)
1. **Rapidity.** Show that if $\beta=\tanh\phi$ then relativistic velocity addition is equivalent to $\phi=\phi_1+\phi_2$. Then use this to show that $N$ successive boosts, each of speed $\beta_0$ relative to the previous frame, give a final speed $\tanh(N\,\text{artanh}\,\beta_0)$.
2. **Ladder and barn.** A ladder of proper length 10 m moves at $0.80c$ through a barn of proper length 6.0 m with doors at both ends. In the barn frame the ladder fits entirely inside at one instant. In the ladder frame, find the time between the events "front of the ladder reaches the rear door" and "rear of the ladder passes the front door", and say which comes first.
3. **Photon rocket.** A rocket of initial mass $m_0$ expels photons in one direction (all of its fuel turns into light). Show that when it reaches speed $\beta c$ (starting at rest) its rest mass is $m=m_0\sqrt{(1-\beta)/(1+\beta)}$. What mass ratio $m_0/m$ is needed for $\beta=0.60$?
4. **Constant force.** A particle of mass $m$ starts at rest and feels a constant force $F$ along $x$. (a) Show $v(t)=\dfrac{Ft/m}{\sqrt{1+(Ft/mc)^{2}}}$ and the distance $x(t)=\dfrac{mc^{2}}{F}\left[\sqrt{1+(Ft/mc)^{2}}-1\right]$. (b) For $F=mg$ with $g=9.8$ m/s², how many years of Earth-frame time are needed to reach $0.99c$?
5. **Pion decay.** A $\pi^{+}$ of rest energy 139.6 MeV decays at rest into a muon (105.7 MeV) and a neutrino (massless). Find the muon's total energy and kinetic energy in general and numerically.
6. **Moving mirror.** Light of frequency $f$ reflects from a mirror receding at speed $\beta c$ along the beam. Show that the reflected frequency is $f'=f\dfrac{1-\beta}{1+\beta}$. Evaluate for $\beta=0.50$.
7. **Collision with a stationary mass.** A particle of mass $m$ and speed $0.60c$ hits an identical particle at rest. Find the invariant $s$ and rest mass $M$ of the pair, and compare with the head-on collision of two such particles each moving at $0.60c$ in opposite directions in the lab. (Both stick together.)
8. **Spacelike separation.** Two events satisfy $\Delta x=900$ m and $\Delta t=1.0\ \mu$s in frame $S$. (a) Find the speed of the frame in which they are simultaneous, and their separation there. (b) For what range of speeds does the time order reverse?

---

## Chapter Summary
- Postulates: laws of physics identical in all inertial frames; speed of light $c$ is invariant.
- Simultaneity is relative; the Galilean transformation fails at high speed.
- Time dilation $\Delta t=\gamma\Delta t_0$ (proper time is between co-located events); length contraction $L=L_0/\gamma$ along the motion.
- Lorentz transformation: $x'=\gamma(x-vt)$, $t'=\gamma(t-vx/c^{2})$; the interval $(c\Delta t)^2-(\Delta x)^2$ is invariant.
- Velocity addition $u=(u'+v)/(1+u'v/c^{2})$ never exceeds $c$.
- Doppler: $f=f_0\sqrt{(1\mp\beta)/(1\pm\beta)}$.
- Momentum $p=\gamma mv$, energy $E=\gamma mc^{2}$, $K=(\gamma-1)mc^{2}$, $E^{2}=(pc)^{2}+(mc^{2})^{2}$.
- Mass and energy are equivalent: $\Delta E=\Delta m\,c^{2}$; conserved quantities are total energy and momentum.
- Spacetime diagrams classify intervals as timelike, lightlike or spacelike; causality is preserved.
- The twin paradox is resolved by noting the travelling twin changes inertial frames; proper time is maximal along a straight worldline.

---

## Formula Sheet
| Quantity | Formula | Notes |
|---|---|---|
| Lorentz factor | $\gamma=1/\sqrt{1-v^{2}/c^{2}}$ | $\beta=v/c$ |
| Time dilation | $\Delta t=\gamma\Delta t_0$ | $\Delta t_0$ proper time |
| Length contraction | $L=L_0/\gamma$ | $L_0$ proper length |
| Lorentz transformation | $x'=\gamma(x-vt)$, $t'=\gamma(t-vx/c^{2})$ | $y'=y,\ z'=z$ |
| Inverse | $x=\gamma(x'+vt')$, $t=\gamma(t'+vx'/c^{2})$ | |
| Velocity addition | $u=\dfrac{u'+v}{1+u'v/c^{2}}$ | |
| Doppler (source receding) | $f=f_0\sqrt{\dfrac{1-\beta}{1+\beta}}$ | approach: swap signs |
| Momentum | $p=\gamma mv$ | |
| Total energy | $E=\gamma mc^{2}$ | |
| Kinetic energy | $K=(\gamma-1)mc^{2}$ | |
| Energy–momentum | $E^{2}=(pc)^{2}+(mc^{2})^{2}$ | $v/c=pc/E$ |
| Interval | $\Delta s^{2}=c^{2}\Delta t^{2}-\Delta x^{2}$ | invariant |
| Proper time | $d\tau=dt\sqrt{1-v^{2}/c^{2}}$ | |
| Mass–energy | $\Delta E=\Delta m\,c^{2}$ | |
| Threshold | $\sqrt{s}=\sum M_{\text{products}}c^{2}$ | $s=E^{2}-(Pc)^{2}$ |
| Rapidity | $\beta=\tanh\phi$ | additive |

---

## Answer Key

### Level A
- **A1.** $\gamma=1.25$, $1.667$, $7.09$
- **A2.** $12.5$ s
- **A3.** $1.2$ m
- **A4.** $3.5$ yr (lab time $12.5$ yr, $\gamma=3.571$)
- **A5.** $0.80c$
- **A6.** $E=0.639$ MeV, $K=0.128$ MeV
- **A7.** $9.0\times10^{13}$ J
- **A8.** $1.25\times10^{3}$ MeV/$c$ ($\gamma\beta mc^{2}=1.333\times938.3$) and $6.69\times10^{-19}$ kg·m/s
- **A9.** $1000$ nm
- **A10.** Timelike; proper time $1.73\ \mu$s
  - $c\Delta t=600$ m
  - $\Delta s=\sqrt{600^{2}-300^{2}}=520$ m
- **A11.** $0.866c$
- **A12.** $\gamma=1.5$, $v=0.745c$

### Level B
- **B1.** (a) $0.10$ (about 10 %); (b) $1.2\times10^{-10}$
- **B2.** $\Delta x'=1200$ m, $\Delta t'=-2.0\ \mu$s. Yes: B now precedes A (spacelike separation).
- **B3.** (a) $0.966c$; (b) $0.727c$
- **B4.** $0.976c$
- **B5.** $\gamma=2.96$, $v/c=0.941$, $pc=1.42$ MeV
- **B6.** $\gamma=2.066$, $v/c=0.875$, $pc=1.70$ GeV
- **B7.** $v=0.917c$ ($\gamma=2.5$)
- **B8.** $0.095c=2.85\times10^{7}$ m/s
- **B9.** $K_{\text{th}}=2m_\pi c^{2}+m_\pi^{2}c^{2}/(2m_p)=279.7$ MeV
- **B10.** $0.213$ MeV
- **B11.** $L=0.721$ m at $43.9^{\circ}$ to the motion
  - $L_x=0.866\ \text{m}/1.667=0.520$ m
  - $L_y=0.50$ m
- **B12.** Earth: $26.7$ yr; ship: $21.3$ yr

### Level C
- **C1.** $\beta_N=\tanh(N\,\text{artanh}\,\beta_0)\lt1$ for all $N$
  - With $\beta_i=\tanh\phi_i$: $u=\dfrac{\beta_1+\beta_2}{1+\beta_1\beta_2}=\tanh(\phi_1+\phi_2)$
  - Velocity addition is the $\tanh(a+b)$ identity, so rapidities add
  - $N$ equal boosts add rapidities to $N\phi_0$
- **C2.** B (front hits rear door) occurs $26.7$ ns **before** A (rear passes front door) in the ladder frame
  - Barn frame: A and B are simultaneous with $\Delta x=6.0$ m
  - $\Delta t'=-\gamma v\Delta x/c^{2}=-1.667(0.80)(6.0)/c=-8.0\ \text{m}/c=-26.7$ ns
  - Check: $\Delta x'=\gamma\Delta x=10$ m ✓
- **C3.** $m_0/m=2$ for $\beta=0.6$; in general $m=m_0\sqrt{(1-\beta)/(1+\beta)}$
  - Energy: $m_0c^{2}=\gamma mc^{2}+E_\gamma$
  - Momentum (all light emitted backward): $\gamma m\beta c=E_\gamma/c$
  - So $m_0=\gamma m(1+\beta)=m\sqrt{(1+\beta)/(1-\beta)}$
- **C4.** (b) $t=2.15\times10^{8}$ s $=6.8$ yr
  - $dp/dt=F\Rightarrow p=Ft=\gamma mv$, so $v=p/\sqrt{m^{2}+p^{2}/c^{2}}$
  - $x=\int v\,dt$ with $E=\sqrt{(pc)^2+m^2c^4}$ gives $x=(E-mc^{2})/F$
  - For $0.99c$: $Ft=\gamma\beta mc=7.018\,mc$, so $t=7.018c/g$
- **C5.** $E_\mu=\dfrac{(M^{2}+m^{2})c^{2}}{2M}=109.8$ MeV; $K_\mu=E_\mu-m_\mu c^2=4.12$ MeV
  - Conserve energy and momentum
  - $p_\mu=E_\nu/c$
- **C6.** $f'=f\,\dfrac{1-\beta}{1+\beta}=f/3$ for $\beta=0.5$
  - Mirror frame: incoming frequency is $f\sqrt{(1-\beta)/(1+\beta)}$ (mirror receding)
  - Reflection preserves it in the mirror frame
  - Transform back (source again receding): another factor $\sqrt{(1-\beta)/(1+\beta)}$
- **C7.** Stationary target: $M=2.121m$ (composite moves at $c/3$); head-on: $M=2.5m$ at rest
  - Stationary target: $s=2m^{2}c^{4}(1+\gamma)=4.5\,m^{2}c^{4}$
  - Head-on in the lab: $P=0$, $E=2\gamma mc^{2}$, so $M=2.5m$
  - Head-on gives larger rest mass: with a stationary target part of the kinetic energy stays as motion of the composite
- **C8.** (a) $v=c/3$, separation $849$ m; (b) order reverses for $v\gt c/3$ (up to $c$) along $+x$
  - $v=c^{2}\Delta t/\Delta x=c(300/900)=c/3$
  - Separation $\sqrt{900^{2}-300^{2}}=849$ m
  - $\Delta t'=\gamma(\Delta t-v\Delta x/c^{2})\lt0$ when $v\gt c^{2}\Delta t/\Delta x$
