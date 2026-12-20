# Chapter 13 — Fluid Mechanics
*Grade 11*

## Learning Goals
By the end of this chapter you will be able to:
- Define density and pressure, and derive $P=P_0+\rho gh$ for a fluid at rest.
- State and apply Pascal's principle to hydraulic machines and use manometers and barometers.
- Calculate the force and torque of a fluid on a dam or a window using integration.
- Derive Archimedes' principle and solve floating, sinking and apparent-weight problems.
- Explain streamlines, laminar flow and the equation of continuity.
- Derive Bernoulli's equation from the work–energy theorem and apply it to Torricelli's law, Venturi meters, Pitot tubes, siphons and lift.
- Describe viscosity, derive the terminal velocity from Stokes' law, and use Poiseuille's law.
- Use the Reynolds number to distinguish laminar and turbulent flow.
- Explain surface tension, surface energy, excess pressure in drops and bubbles, contact angle, and capillary rise.

## Key Terms
**density**, **specific gravity**, **pressure**, **gauge pressure**, **Pascal's principle**, **manometer**, **barometer**, **buoyant force**, **Archimedes' principle**, **ideal fluid**, **streamline**, **equation of continuity**, **Bernoulli's equation**, **viscosity**, **Stokes' law**, **terminal velocity**, **Poiseuille's law**, **Reynolds number**, **laminar / turbulent flow**, **surface tension**, **surface energy**, **angle of contact**, **capillarity**.

---

## 1. Fluids at Rest

### 1.1 Density and pressure
A **fluid** is a substance that flows: it cannot sustain a static shear stress, so it takes the shape of its container. Liquids and gases are fluids. The **density** of a material is
$$\rho=\frac mV\qquad[\text{kg/m}^3].$$
Water has $\rho=1000$ kg/m³ at 4 °C, sea water 1025, mercury 13 600, air 1.2 at sea level. The **relative density** (specific gravity) is $\rho/\rho_{\rm water}$.

A fluid at rest exerts a force on any surface in contact with it, always **perpendicular** to the surface (if it had a tangential component the fluid would flow). The **pressure** is the normal force per unit area,
$$P=\frac{dF_\perp}{dA}\qquad[\text{Pa}=\text{N/m}^2].$$
It is a scalar: at a point in a fluid it has the same value in all directions. Common units: 1 atm $=1.013\times10^5$ Pa $=760$ mmHg $=1.013$ bar.

### 1.2 Pressure versus depth
Consider a thin horizontal slab of fluid of area $A$, thickness $dy$ (Figure 1). It is in equilibrium. The pressure on its lower face (at height $y$) is $P$ (pushing up), on its upper face $P+dP$ (pushing down), and its weight is $\rho gA\,dy$. Taking $y$ upward:

$$PA-(P+dP)A-\rho gA\,dy=0\;\Rightarrow\;\frac{dP}{dy}=-\rho g.$$

For an incompressible fluid ($\rho$ constant), integrating from the surface (pressure $P_0$) down to depth $h$:

$$\boxed{P=P_0+\rho gh}$$

![Pressure at depth in a fluid](assets/ch013-pressure-depth.svg)

*Figure 1. Pressure acts equally in every direction and depends only on depth.*

Consequences:
- The pressure depends only on the **depth**, not on the shape or amount of fluid: in connected vessels of any shape (the *hydrostatic paradox*), the liquid stands at the same level.
- All points at the same depth in a connected fluid of one kind are at the same pressure.
- **Gauge pressure** is $P-P_{\rm atm}=\rho gh$; **absolute pressure** includes the atmosphere. A tyre gauge reads gauge pressure.
- Water pressure increases by about 1 atm for every 10 m of depth.

**Compressible fluids.** For an ideal gas at constant temperature, $\rho=PM/RT$ and $dP/dy=-\rho g$ give $P=P_0e^{-Mgy/RT}$: pressure decays exponentially with a scale height of about 8 km in the atmosphere.

### 1.3 Pascal's principle
A change of pressure applied to an enclosed incompressible fluid is transmitted undiminished to every point of the fluid and to the container walls. It follows from $P=P_0+\rho gh$: raising $P_0$ raises $P$ everywhere by the same amount.

**Hydraulic lift.** A small piston of area $A_1$ pushed with force $F_1$ raises the pressure by $F_1/A_1$. This acts on a large piston of area $A_2$:
$$\frac{F_1}{A_1}=\frac{F_2}{A_2}\;\Rightarrow\;F_2=F_1\frac{A_2}{A_1}.$$
The force is multiplied, but **energy is conserved**: the fluid volume is conserved, $A_1d_1=A_2d_2$, so $d_2=d_1A_1/A_2$, and the work $F_1d_1=F_2d_2$. Brakes, jacks and excavators all use this.

### 1.4 Measuring pressure
**Barometer.** A tube filled with mercury is inverted in a mercury dish. The column stands at height $h$ with a vacuum above, so $P_{\rm atm}=\rho_{\rm Hg}gh$. With $h=0.760$ m: $P=(13\,600)(9.8)(0.760)=1.013\times10^5$ Pa. A water barometer would be 10.3 m tall.

**Open-tube manometer.** A U-tube containing liquid is connected to the vessel on one side and open to the air on the other; the gauge pressure is $\rho gh$ where $h$ is the difference in levels. For two immiscible liquids in a U-tube, equate the pressures at the interface level: $\rho_1h_1=\rho_2h_2$.

### 1.5 Force on a submerged surface
The pressure varies with depth, so the force on a vertical wall is found by integration. For a dam of width $w$ holding water to depth $H$, a strip of height $dy$ at depth $y$ has force $dF=\rho gy\,w\,dy$ (gauge pressure; atmosphere acts on both sides):
$$F=\int_0^H\rho gyw\,dy=\tfrac12\rho gwH^2.$$
This equals the average pressure ($\tfrac12\rho gH$) times the area $wH$. The torque about the base is
$$\tau=\int_0^H\rho gyw(H-y)\,dy=\frac{\rho gwH^3}{6},$$
so the equivalent point of action (the *centre of pressure*) is at height $\tau/F=H/3$ above the base. This is why dams are thick at the bottom.

### 1.6 Fluids in non-inertial frames
In a container accelerating horizontally with acceleration $a$, the pressure gradient must supply the acceleration: $dP/dx=-\rho a$ (horizontal) and $dP/dy=-\rho g$ (vertical). The free surface is an isobar, so it tilts at
$$\tan\theta=\frac ag.$$
In a cylinder rotating at angular velocity $\omega$, $dP/dr=\rho\omega^2r$ gives a paraboloidal surface $y=\omega^2r^2/2g$ (Level C 2). Both effects are the "effective gravity" $\vec g_{\rm eff}=\vec g-\vec a$.

## 2. Buoyancy and Archimedes' Principle

### 2.1 Derivation
Mentally replace a submerged body by a body of fluid of the same shape. That fluid is in equilibrium, so the net force of the surrounding fluid on it equals its weight and acts upward through its centre of mass. The surrounding fluid does not "know" what is inside; therefore it exerts the same force on the real body. This gives **Archimedes' principle**:

> A body wholly or partially immersed in a fluid experiences an upward buoyant force equal to the weight of the fluid it displaces.
$$B=\rho_{\rm fluid}V_{\rm sub}\,g.$$

The line of action passes through the **centre of buoyancy**, the centroid of the displaced volume. For a cylinder, a direct check: pressure forces on the sides cancel; the net force from top and bottom is $(P_{\rm bottom}-P_{\rm top})A=\rho gh_{\rm cyl}A=\rho gV$ ✓.

### 2.2 Sinking and floating
Compare the density of the body $\rho_b$ to that of the fluid $\rho_f$:
- $\rho_b>\rho_f$: sinks (net force down $=(\rho_b-\rho_f)Vg$).
- $\rho_b=\rho_f$: neutrally buoyant (fish, submarines).
- $\rho_b<\rho_f$: floats with a submerged fraction
$$\frac{V_{\rm sub}}{V}=\frac{\rho_b}{\rho_f}.$$
(Because $B=\rho_fV_{\rm sub}g=\rho_bVg$.) Ice ($917$ kg/m³) floats in sea water with 89.5% of its volume submerged, hence "the tip of the iceberg". Steel ships float because their *average* density, including the enclosed air, is below that of water.

**Apparent weight.** A submerged body weighs $W_{\rm app}=W-B$. Archimedes' crown problem: weigh the object in air and in water. Then $\dfrac{W}{W-W_{\rm app}}=\dfrac{\rho_b}{\rho_f}$, giving the density directly.

**Lighter-than-air craft.** A balloon of volume $V$ lifts a total load $(\rho_{\rm air}-\rho_{\rm gas})V$ (envelope and payload).

**Stability of floating bodies.** A floating body is stable against tilting if the *metacentre* (the point where the vertical through the shifted centre of buoyancy meets the body's axis) lies above the centre of gravity. Ships have low centres of gravity (ballast), and a wide beam increases the metacentric height.

**Bobbing.** If a body of uniform cross-section $A$ floats and is pushed down by $x$, the extra buoyancy is $\rho_fgAx$: a restoring force $-kx$ with $k=\rho_fgA$. It oscillates simple-harmonically (Level C 8; [Chapter 14](../grade-11/014-shm.md)).

## 3. Fluids in Motion

### 3.1 Ideal fluid and streamlines
The motion of real fluids is complicated, so we first idealise: an **ideal fluid** is (1) *incompressible* (constant density), (2) *non-viscous* (no internal friction), (3) in *steady* (time-independent), (4) *irrotational* flow. In steady flow each fluid particle follows a **streamline**; the velocity at a point is tangent to the streamline, and streamlines never cross. A bundle of streamlines forms a *tube of flow*; no fluid crosses its walls.

### 3.2 Equation of continuity
In steady flow of an incompressible fluid through a tube whose cross-section changes from $A_1$ to $A_2$, the mass entering per second equals that leaving:
$$\rho A_1v_1=\rho A_2v_2\;\Rightarrow\;\boxed{A_1v_1=A_2v_2=Q}$$
where $Q$ is the **volume flow rate** (m³/s). The fluid speeds up in a narrow region; streamlines crowd together. (For compressible gases, use $\rho Av=$ constant.) A thumb over the end of a hose creates a fast jet by this rule.

### 3.3 Bernoulli's equation
Apply the work–energy theorem to the fluid in a tube of flow (Figure 2). In time $dt$ the fluid at the lower, wide end (area $A_1$, height $y_1$, pressure $P_1$, speed $v_1$) moves a distance $v_1dt$, while the fluid at the other end (area $A_2$, height $y_2$) moves $v_2dt$. The same volume $dV=A_1v_1dt=A_2v_2dt$ and mass $dm=\rho\,dV$ have effectively been transferred from region 1 to region 2.

- Work done by pressure forces: $P_1A_1(v_1dt)-P_2A_2(v_2dt)=(P_1-P_2)dV$.
- Change of kinetic energy: $\tfrac12dm(v_2^2-v_1^2)$.
- Change of gravitational potential energy: $dm\,g(y_2-y_1)$.

Work–energy: $(P_1-P_2)dV=\tfrac12\rho\,dV(v_2^2-v_1^2)+\rho g\,dV(y_2-y_1)$. Dividing by $dV$:

$$\boxed{P_1+\tfrac12\rho v_1^2+\rho gy_1=P_2+\tfrac12\rho v_2^2+\rho gy_2}$$

or $P+\tfrac12\rho v^2+\rho gy=$ constant along a streamline. Each term has units of pressure (J/m³): the *static pressure*, the *dynamic pressure* and the *hydrostatic pressure*. Dividing by $\rho g$ gives the head form: pressure head + velocity head + elevation = constant.

**Check.** For a fluid at rest, $v=0$ and we obtain $P_1-P_2=\rho g(y_2-y_1)$, i.e. $P=P_0+\rho gh$ ✓. The equation is just energy conservation per unit volume; it is violated by viscosity, turbulence and compressibility effects.

![Venturi tube showing pressure drop at the narrow throat](assets/ch013-venturi.svg)

*Figure 2. In the narrow throat, the speed is larger and the pressure is lower; the manometer columns show the pressure difference.*

### 3.4 Applications of Bernoulli's equation

**Torricelli's theorem.** A large open tank has a hole a depth $h$ below the free surface. Apply Bernoulli between the surface (point 1: $P_0$, $v_1\approx0$) and the jet (point 2: $P_0$, $v$):
$$P_0+\rho gh=P_0+\tfrac12\rho v^2\;\Rightarrow\;v=\sqrt{2gh}.$$
The jet leaves with the speed of a body falling freely through $h$. If the hole is a height $y$ above the ground, the water lands a range $R=v\sqrt{2y/g}=2\sqrt{hy}$ away; since $h+y=H$ is fixed, $R$ is maximum at $h=y=H/2$, where $R=H$.

**Draining time.** If the tank has area $A$ and the hole area $a\ll A$, the level obeys $A\,\dfrac{dh}{dt}=-a\sqrt{2gh}$. Separating variables: $t=\dfrac Aa\sqrt{\dfrac2g}\left(\sqrt{H}-\sqrt{h}\right)$, and emptying completely takes $t=\dfrac Aa\sqrt{\dfrac{2H}{g}}$.

**Venturi meter.** A horizontal pipe narrows from $A_1$ to $A_2$. Continuity gives $v_2=v_1A_1/A_2$ and Bernoulli gives
$$P_1-P_2=\tfrac12\rho(v_2^2-v_1^2)=\tfrac12\rho v_1^2\left(\frac{A_1^2}{A_2^2}-1\right).$$
Measuring $P_1-P_2$ (manometer) gives the speed and the flow rate $Q=A_1v_1$.

**Pitot tube.** A tube facing the flow brings the fluid to rest (a *stagnation point*); the pressure there is $P+\tfrac12\rho v^2$. Comparing it to the static pressure $P$ gives $v=\sqrt{2\Delta P/\rho}$. It is the airspeed indicator of aeroplanes.

**Siphon.** A tube filled with liquid carries liquid over the rim of a tank and down to an outlet a height $d$ below the surface level. Bernoulli gives an exit speed $\sqrt{2gd}$. The pressure at the top of the loop is lowest; it must stay above the vapour pressure, so the crest cannot exceed about 10 m for water.

**Lift on a wing.** A wing's shape and tilt make the air above it move faster than the air below; Bernoulli's equation gives a lower pressure on top and a net upward force. (Equivalently, the wing deflects air downward and by Newton's third law gets pushed upward; the two descriptions are consistent.) Spinning balls curve for the same reason (Magnus effect). An atomiser and a Bunsen burner work because fast flow lowers the pressure and draws liquid or air in.

**Why does a roof sometimes lift in a storm?** The air above moves fast, so the pressure above is lower than the still air inside, giving a net upward force $\Delta P\cdot A$ that may reach tonnes.

## 4. Viscosity

### 4.1 Definition
Real fluids resist relative motion of their layers. Imagine a fluid between a fixed plate and a parallel plate of area $A$ a distance $d$ away moving at speed $v$. The layers in contact with the plates move with them (the *no-slip condition*), and the speed varies linearly in between. The force needed to keep the plate moving is proportional to $A$ and to the velocity gradient:
$$F=\eta A\frac{v}{d}\qquad\Big(\text{generally }F=\eta A\frac{dv}{dy}\Big).$$
The coefficient $\eta$ is the **viscosity**, units Pa·s (also "poiseuille"; 1 poise $=0.1$ Pa·s). Typical values: water $1.0\times10^{-3}$ Pa·s (20 °C), air $1.8\times10^{-5}$, olive oil 0.08, glycerine about 1.0, honey about 10. Liquids become *less* viscous when heated; gases *more* viscous.

### 4.2 Stokes' law and terminal velocity
A sphere of radius $r$ moving slowly through a fluid of viscosity $\eta$ at speed $v$ experiences a drag
$$F_d=6\pi\eta rv.$$
(Stokes' law is valid for small Reynolds number, $\mathrm{Re}\ll1$.) A sphere of density $\rho_s$ falling in a fluid of density $\sigma$ experiences (Figure 3) weight $\tfrac43\pi r^3\rho_sg$ down, buoyancy $\tfrac43\pi r^3\sigma g$ up, and drag up. As $v$ increases, the drag rises until the forces balance and the acceleration is zero:
$$\tfrac43\pi r^3(\rho_s-\sigma)g=6\pi\eta rv_t\;\Rightarrow\;\boxed{v_t=\frac{2r^2(\rho_s-\sigma)g}{9\eta}}$$

![Falling sphere: forces and velocity versus time](assets/ch013-terminal-velocity.svg)

*Figure 3. A sphere in a viscous fluid approaches terminal velocity exponentially.*

Since $v_t\propto r^2$, large drops fall much faster than fine droplets, which is why mist and clouds hang in the air. Neglecting added mass, Newton's second law $m\dot v=(m-m_f)g-6\pi\eta rv$ gives
$$v(t)=v_t\left(1-e^{-t/\tau}\right),\qquad\tau=\frac{m}{6\pi\eta r}=\frac{2r^2\rho_s}{9\eta}.$$
Millikan used the terminal speeds of oil drops (with and without an electric field) to measure the electron's charge. A falling-ball viscometer measures $\eta$ from $v_t$.

### 4.3 Poiseuille's law
For steady laminar flow through a circular tube of radius $R$ and length $L$ under pressure difference $\Delta P$, consider a coaxial fluid cylinder of radius $r$. The pressure force $\Delta P\,\pi r^2$ is balanced by the viscous force at its surface, $-\eta\,2\pi rL\,dv/dr$:
$$\Delta P\,\pi r^2=-\eta(2\pi rL)\frac{dv}{dr}\;\Rightarrow\;\frac{dv}{dr}=-\frac{\Delta P}{2\eta L}r.$$
With $v(R)=0$ (no slip): $v(r)=\dfrac{\Delta P}{4\eta L}(R^2-r^2)$, a parabolic profile with centre speed $v_{\max}=\Delta PR^2/4\eta L$. The volume flow rate sums the flow through rings of area $2\pi r\,dr$:
$$Q=\int_0^Rv(r)\,2\pi r\,dr=\frac{2\pi\Delta P}{4\eta L}\int_0^R(R^2-r^2)r\,dr=\frac{\pi\Delta P}{2\eta L}\cdot\frac{R^4}{4},$$
so
$$\boxed{Q=\frac{\pi R^4\Delta P}{8\eta L}}$$
The average speed is $Q/\pi R^2=v_{\max}/2$. The *fourth power* of the radius is the key insight: halving a pipe's radius cuts the flow by a factor of 16. Blood vessels (and clogged arteries) control flow strongly this way; to restore flow through a narrowed artery the heart must raise $\Delta P$ sharply. The analogy to Ohm's law gives a *fluid resistance* $R_f=8\eta L/\pi R^4$, with $\Delta P=QR_f$.

### 4.4 Reynolds number
Flow stays smooth (**laminar**) at low speed but becomes chaotic (**turbulent**) at high speed. The dimensionless **Reynolds number** compares inertial to viscous forces:
$$\mathrm{Re}=\frac{\rho vD}{\eta}$$
where $D$ is the characteristic length (pipe diameter). For pipe flow: $\mathrm{Re}<2000$ is laminar, $2000<\mathrm{Re}<4000$ is transitional and $\mathrm{Re}>4000$ is turbulent. Turbulence strongly increases drag and mixing. For a small sphere Stokes' law applies when $\mathrm{Re}\ll1$; for a car, $\mathrm{Re}\sim10^6$ and the drag is quadratic: $F\approx\tfrac12C_d\rho Av^2$.

## 5. Surface Tension

### 5.1 Molecular origin
A molecule inside a liquid is attracted equally in all directions by its neighbours; a molecule at the surface is pulled inward by those below it. To bring a molecule to the surface requires work, so the surface behaves like a stretched elastic membrane. This explains spherical droplets, insects walking on water, and the formation of bubbles.

### 5.2 Definition
The **surface tension** $S$ (or $\gamma$) is the force per unit length acting perpendicular to a line drawn on the surface and tangent to it:
$$S=\frac FL\qquad[\text{N/m}].$$
Equivalently, it is the **surface energy** per unit area, $S=W/\Delta A=\Delta E/\Delta A$ [J/m²]. *Proof:* pulling a film's movable wire (length $\ell$) by $dx$ with force $F=S\ell$ per surface increases the area by $\ell\,dx$, so $dW=S\ell\,dx=S\,dA$. A soap film has two surfaces, so $F=2S\ell$.

Values at 20 °C: water $0.072$ N/m; soap solution about $0.025$; mercury $0.465$; ethanol $0.022$. $S$ decreases with temperature and falls to zero at the critical point; detergents lower $S$ for water.

### 5.3 Excess pressure in drops and bubbles
For a spherical drop of radius $R$, imagine increasing the radius by $dR$. Work done by the excess pressure $\Delta P$: $\Delta P\,4\pi R^2\,dR$. Increase of surface energy: $S\,d(4\pi R^2)=8\pi RS\,dR$. Equating:
$$\Delta P=\frac{2S}{R}\ \text{(liquid drop or bubble in a liquid, one surface)}$$
For a soap bubble there are two surfaces, so $\Delta P=\dfrac{4S}{R}$. Smaller bubbles have higher internal pressure: if two bubbles are connected, the smaller one empties into the larger.

**Surface energy and splitting.** Splitting a drop of radius $R$ into $n$ droplets of radius $r$ (volume conservation: $nr^3=R^3$) increases the area from $4\pi R^2$ to $4\pi nr^2$, so the energy needed is $\Delta E=4\pi S(nr^2-R^2)$. When droplets coalesce, this energy is released as heat.

### 5.4 Angle of contact and capillarity
When a liquid surface meets a solid, the angle $\theta$ measured through the liquid between the solid surface and the tangent to the liquid surface is the **angle of contact**. If $\theta<90^\circ$ (water on clean glass, $\theta\approx0$), the liquid *wets* the surface and the meniscus is concave; if $\theta>90^\circ$ (mercury on glass, $\theta\approx140^\circ$), the meniscus is convex.

**Capillary rise.** In a narrow tube of radius $r$, the surface tension acts along the circle of contact, $2\pi r$, at angle $\theta$ to the wall, giving an upward force $2\pi rS\cos\theta$. It supports the weight of the raised liquid (neglecting the small meniscus volume), $\pi r^2h\rho g$:
$$2\pi rS\cos\theta=\pi r^2h\rho g\;\Rightarrow\;\boxed{h=\frac{2S\cos\theta}{\rho gr}}$$
(Jurin's law). For water in a 0.50 mm tube, $h=2.9$ cm. For mercury, $\cos\theta<0$, so $h$ is negative: a depression. The result also follows from pressure: the curved meniscus of radius $r/\cos\theta$ has a pressure drop $2S/R_{\rm men}=2S\cos\theta/r$ across it, which is balanced by $\rho gh$.

![Capillary rise in a narrow tube](assets/ch013-capillary.svg)

*Figure 4. Capillary rise: $h\propto1/r$.*

Capillarity brings water up plant stems and through soil and paper towels. Soap or detergent reduces $S$ and lets water penetrate fabrics.

---

## Worked Examples

### Example 1 — Pressure at depth

**Given:**
- Diver at $10$ m depth in fresh water
- $P_0 = 1.013\times10^5$ Pa

**Find:** the absolute and gauge pressures.

**Solution:**

**Step 1 — Pressure added by the water.**

$$\rho gh = (1000)(9.8)(10) = 9.8\times10^4\ \text{Pa}$$

**Step 2 — Absolute pressure.**

$$P = P_0 + \rho gh = 1.013\times10^5 + 9.8\times10^4 = 1.99\times10^5\ \text{Pa} \approx 2\ \text{atm}$$

**Step 3 — Gauge pressure.**

$$P_{gauge} = \rho gh = 9.8\times10^4\ \text{Pa}$$

**Check:** $10$ m of water adds about one atmosphere ✓

**Answer:** $P = 1.99\times10^5$ Pa (about $2$ atm); gauge pressure $9.8\times10^4$ Pa.

### Example 2 — Hydraulic lift

**Given:**
- Piston radii $2.0$ cm and $20$ cm
- $F_1 = 100$ N applied through $d_1 = 0.50$ m

**Find:**
- $F_2$
- distance $d_2$

**Solution:**

**Step 1 — Area ratio.**

$$\frac{A_2}{A_1} = \left(\frac{20}{2.0}\right)^2 = 100$$

**Step 2 — Output force.** Pressure is transmitted undiminished.

$$F_2 = 100(100) = 1.0\times10^4\ \text{N}$$

**Step 3 — Output distance.** The same volume of fluid moves.

$$d_2 = \frac{d_1}{100} = 5.0\times10^{-3}\ \text{m}$$

**Check:** Work in equals work out ✓

$$100(0.50) = 50\ \text{J},\qquad 10^4(5.0\times10^{-3}) = 50\ \text{J}$$

**Answer:** $F_2 = 1.0\times10^4$ N, $d_2 = 5.0$ mm.

### Example 3 — U-tube with oil and water

**Given:**
- Water in one arm stands $0.100$ m above the interface
- Oil (immiscible) in the other arm stands $0.125$ m above the interface

**Find:** $\rho_{\rm oil}$.

**Solution:**

**Step 1 — Equal pressure at the interface level.**

$$\rho_{\rm oil}g(0.125) = \rho_wg(0.100)$$

**Step 2 — Solve.**

$$\rho_{\rm oil} = 1000\times\frac{0.100}{0.125} = 800\ \text{kg/m}^3$$

**Check:** Oil is less dense than water, so a taller column is needed ✓

**Answer:** $\rho_{\rm oil} = 800$ kg/m³.

### Example 4 — Force on a dam (calculus)

**Given:**
- Water depth $H = 20$ m
- Dam width $w = 100$ m

**Find:**
- total force
- height at which it effectively acts

**Solution:**

**Step 1 — Total force.** Integrate the pressure $\rho gy$ over the wall.

$$F = \tfrac12\rho gwH^2 = \tfrac12(1000)(9.8)(100)(20)^2 = 1.96\times10^8\ \text{N}$$

**Step 2 — Line of action.** The torque about the base is $\rho gwH^3/6$, so

$$\bar y = \frac{\rho gwH^3/6}{\rho gwH^2/2} = \frac H3 = 6.7\ \text{m above the base}$$

**Check:** It is lower than the midpoint because the pressure is greatest at the bottom ✓

**Answer:** $F = 1.96\times10^8$ N, acting $6.7$ m above the base.

### Example 5 — Iceberg

**Given:**
- $\rho_{\rm ice} = 917$ kg/m³
- $\rho_{\rm sea} = 1025$ kg/m³

**Find:** the fraction of the volume above the surface.

**Solution:**

**Step 1 — Floating condition.** The submerged fraction equals the density ratio.

$$\frac{V_{\rm sub}}{V} = \frac{\rho_{\rm ice}}{\rho_{\rm sea}} = \frac{917}{1025} = 0.895$$

**Step 2 — Fraction above.**

$$1 - 0.895 = 0.105$$

**Check:** A floating object whose density is just below that of the fluid shows only a small fraction ✓

**Answer:** about $10.5\%$ is above the surface.

### Example 6 — Apparent weight

**Given:**
- Weight in air $4.90$ N
- Weight fully submerged in water $4.20$ N

**Find:**
- volume
- density

**Solution:**

**Step 1 — Buoyant force.**

$$B = 4.90 - 4.20 = 0.70\ \text{N}$$

**Step 2 — Volume.** The object is fully submerged.

$$V = \frac{B}{\rho_wg} = \frac{0.70}{1000\times9.8} = 7.1\times10^{-5}\ \text{m}^3$$

**Step 3 — Mass and density.**

$$m = \frac{4.90}{9.8} = 0.50\ \text{kg}$$

$$\rho = \frac{0.50}{7.1\times10^{-5}} = 7.0\times10^3\ \text{kg/m}^3$$

**Check:** $W/B = 4.90/0.70 = 7$, so $\rho_b/\rho_w = 7$ ✓ (an iron-like metal).

**Answer:** $V = 7.1\times10^{-5}$ m³, $\rho = 7.0\times10^3$ kg/m³.

### Example 7 — Continuity and Bernoulli

**Given:**
- Water at $v_1 = 1.0$ m/s in a horizontal pipe of radius $5.0$ cm
- The pipe narrows to radius $2.0$ cm

**Find:**
- $v_2$
- $P_1 - P_2$

**Solution:**

**Step 1 — Continuity.**

$$v_2 = v_1\frac{A_1}{A_2} = 1.0\left(\frac{5.0}{2.0}\right)^2 = 6.25\ \text{m/s}$$

**Step 2 — Bernoulli (horizontal pipe).**

$$P_1 - P_2 = \tfrac12\rho(v_2^2 - v_1^2) = \tfrac12(1000)(39.06 - 1.00) = 1.9\times10^4\ \text{Pa}$$

**Check:** The pressure is lower in the fast section ✓, and the change is about $0.19$ atm.

**Answer:** $v_2 = 6.25$ m/s, $P_1 - P_2 = 1.9\times10^4$ Pa.

### Example 8 — Torricelli and range

**Given:**
- Hole $h = 1.2$ m below the surface
- Hole $y = 0.40$ m above the ground

**Find:**
- exit speed
- horizontal range

**Solution:**

**Step 1 — Exit speed (Torricelli).**

$$v = \sqrt{2gh} = \sqrt{2(9.8)(1.2)} = 4.85\ \text{m/s}$$

**Step 2 — Fall time.**

$$t = \sqrt{\frac{2y}{g}} = \sqrt{\frac{2(0.40)}{9.8}} = 0.286\ \text{s}$$

**Step 3 — Range.**

$$x = vt = 1.39\ \text{m}$$

**Check:** The same result follows from $2\sqrt{hy} = 2\sqrt{(1.2)(0.40)} = 1.39$ m ✓. The maximum possible range for this tank ($H = 1.6$ m) is $1.6$ m, at $h = 0.8$ m, so $1.39$ m is plausible.

**Answer:** $v = 4.85$ m/s, range $= 1.39$ m.

### Example 9 — Draining time (calculus)

**Given:**
- Tank area $A = 0.50$ m², filled to $H = 2.0$ m
- Hole area $a = 1.0\ \text{cm}^2 = 1.0\times10^{-4}$ m²

**Find:** the emptying time.

**Solution:**

**Step 1 — Draining-time formula.** It follows from $A\,dh/dt = -a\sqrt{2gh}$.

$$t = \frac Aa\sqrt{\frac{2H}{g}}$$

**Step 2 — Substitute.**

$$t = \frac{0.50}{1.0\times10^{-4}}\sqrt{\frac{2(2.0)}{9.8}} = 5000(0.639) = 3.2\times10^3\ \text{s} \approx 53\ \text{min}$$

**Check:** The initial flow speed is $\sqrt{2gH} = 6.3$ m/s, which would drain $1.0$ m³ in $1/(6.3\times10^{-4}) = 1600$ s. The speed falls as the level drops, doubling the time ✓

**Answer:** $t = 3.2\times10^3$ s $\approx 53$ min.

### Example 10 — Terminal velocity

**Given:**
- Steel ball, $r = 1.0$ mm, $\rho_s = 7800$ kg/m³
- Glycerine, $\sigma = 1260$ kg/m³, $\eta = 1.0$ Pa·s

**Find:**
- terminal speed $v_t$
- Reynolds number

**Solution:**

**Step 1 — Stokes terminal speed.**

$$v_t = \frac{2r^2(\rho_s - \sigma)g}{9\eta} = \frac{2(1.0\times10^{-3})^2(7800-1260)(9.8)}{9(1.0)} = 1.42\times10^{-2}\ \text{m/s}$$

**Step 2 — Reynolds number.**

$$\mathrm{Re} = \frac{\sigma v_t(2r)}{\eta} = \frac{(1260)(1.42\times10^{-2})(2.0\times10^{-3})}{1.0} = 0.036$$

**Check:** $\mathrm{Re}\ll1$, so Stokes' law is valid ✓

**Answer:** $v_t = 1.42\times10^{-2}$ m/s, $\mathrm{Re} = 0.036$.

### Example 11 — Poiseuille flow

**Given:**
- Water, $\eta = 1.0\times10^{-3}$ Pa·s
- Tube radius $R = 1.0$ mm, length $L = 0.50$ m
- $\Delta P = 2.0\times10^3$ Pa

**Find:**
- flow rate $Q$
- whether the flow is laminar

**Solution:**

**Step 1 — Flow rate.**

$$Q = \frac{\pi R^4\Delta P}{8\eta L} = \frac{\pi(1.0\times10^{-3})^4(2.0\times10^3)}{8(1.0\times10^{-3})(0.50)} = 1.57\times10^{-6}\ \text{m}^3/\text{s}$$

**Step 2 — Mean speed.**

$$\bar v = \frac{Q}{\pi R^2} = 0.50\ \text{m/s}$$

**Step 3 — Reynolds number.**

$$\mathrm{Re} = \frac{(1000)(0.50)(2.0\times10^{-3})}{1.0\times10^{-3}} = 1000$$

**Check:** $\mathrm{Re} < 2000$, so the flow is laminar and Poiseuille's law applies ✓. Halving the radius would reduce $Q$ to $Q/16$.

**Answer:** $Q = 1.57\times10^{-6}$ m³/s; the flow is laminar.

### Example 12 — Capillary rise

**Given:**
- Water, $S = 0.072$ N/m, $\theta = 0$
- Tube radius $r = 0.50$ mm

**Find:** the rise $h$.

**Solution:**

**Step 1 — Jurin's law.**

$$h = \frac{2S\cos\theta}{\rho gr} = \frac{2(0.072)}{(1000)(9.8)(5.0\times10^{-4})} = 2.9\times10^{-2}\ \text{m}$$

**Check:** A tube of radius $1$ mm gives half as much, $1.5$ cm ✓

**Answer:** $h = 2.9$ cm.

### Example 13 — Bubble pressure and surface energy

**Given:**
- (a) Soap bubble of radius $1.0$ cm, $S = 0.025$ N/m
- (b) Water drop of radius $R = 1.0$ mm splitting into $1000$ equal droplets, $S = 0.072$ N/m

**Find:**
- (a) excess pressure
- (b) energy needed

**Solution:**

**Step 1 — (a) Soap bubble.** It has two surfaces.

$$\Delta P = \frac{4S}{R} = \frac{4(0.025)}{0.010} = 10\ \text{Pa}$$

**Step 2 — (b) Droplet radius.** Volume conservation gives $r = R/10$.

**Step 3 — (b) Increase in area.** The total area becomes $1000\cdot4\pi r^2 = 10\cdot4\pi R^2$.

$$\Delta A = 9(4\pi R^2) = 9(1.257\times10^{-5}) = 1.13\times10^{-4}\ \text{m}^2$$

**Step 4 — (b) Energy.**

$$\Delta E = S\,\Delta A = (0.072)(1.13\times10^{-4}) = 8.1\times10^{-6}\ \text{J}$$

**Check:** These energies are tiny, but over huge surface areas (as in mist) they add up ✓

**Answer:** (a) $\Delta P = 10$ Pa; (b) $\Delta E = 8.1\times10^{-6}$ J.

---

## Common Mistakes
- Using the total volume of an object rather than the **submerged** volume in $B=\rho_fVg$.
- Thinking that the pressure at a point depends on the width or total volume of the container; it depends only on depth.
- Mixing gauge and absolute pressure, especially when using Bernoulli's equation (be consistent, though differences are fine).
- Applying Bernoulli's equation across a pump, a turbulent region or a viscous boundary, or between different streamlines in rotational flow.
- Believing the pressure in a faster fluid is higher. At the same height, faster means *lower* pressure.
- Using the diameter in $A=\pi r^2$ or Stokes' law (use the radius), or forgetting that Stokes' law has $6\pi\eta rv$, not $6\pi\eta Dv$.
- Forgetting that a soap bubble has **two** surfaces ($4S/R$, not $2S/R$), and that a soap film pulling a wire has force $2S\ell$.
- Using Stokes' law at high Reynolds number; it holds only for $\mathrm{Re}\ll1$.
- Forgetting the buoyancy correction ($\rho_s-\sigma$) in terminal velocity.
- Assuming $h=2S/\rho gr$ for mercury; it requires $\cos\theta$, which is negative for mercury, giving a depression.

---

## Practice Sets

### Level A — Basic
1. Find the gauge pressure at a depth of 50 m in sea water ($\rho=1025$ kg/m³).
2. Atmospheric pressure is $1.013\times10^5$ Pa. What force does it exert on a table top of area 1.5 m²?
3. How tall would a water barometer be at standard pressure?
4. A hydraulic press has pistons of areas $2.0\times10^{-3}$ m² and 0.20 m². What force on the large piston results from 300 N on the small piston?
5. A cube of side 10 cm has a mass of 2.4 kg. Find its density and say whether it floats in water.
6. A wood block of density 600 kg/m³ floats in water. What fraction of it is submerged?
7. Water of speed 2.0 m/s flows in a pipe of radius 3.0 cm that narrows to radius 1.0 cm. Find the speed in the narrow part.
8. A hole is 5.0 m below the surface of an open tank. Find the speed of efflux.
9. If the radius of a sphere falling at terminal velocity in a viscous fluid is doubled (same material), by what factor does $v_t$ change?
10. A wire of length 0.10 m is pulled on a soap film (two surfaces) with $S=0.025$ N/m. Find the force needed.
11. Find the height to which water ($S=0.072$ N/m, $\theta=0$) rises in a capillary tube of radius 1.0 mm.
12. Water flows at 0.050 m/s in a pipe of diameter 2.0 cm ($\eta=1.0\times10^{-3}$ Pa·s). Find the Reynolds number. Is the flow laminar?

### Level B — Standard
1. A rectangular window 0.50 m wide and 0.30 m tall has its top edge 2.0 m below the surface of an aquarium. Find the net (gauge) force of the water on it.
2. A block of density 800 kg/m³ with dimensions 0.20 m × 0.20 m × 0.10 m floats in water. What mass must be placed on top so that it is just fully submerged?
3. A steel cube (7800 kg/m³) floats in mercury (13 600 kg/m³). What fraction of its volume is submerged?
4. A helium balloon of volume 10 m³ is in air of density 1.2 kg/m³ (helium 0.18 kg/m³). If the envelope has mass 2.0 kg, what payload can it lift?
5. In a horizontal pipe, water flows at 2.0 m/s at a pressure of $3.0\times10^5$ Pa. It passes to a section whose area is one quarter as large. Find the speed and pressure there.
6. A water tank is 30 m above a tap. Find the gauge pressure at the tap (static) and the speed of the water when the tap is open (ignore friction).
7. A siphon discharges water at an outlet 0.80 m below the level of the surface of the tank. Find the exit speed.
8. A Venturi meter has pipe areas of $5.0\times10^{-3}$ m² and $2.0\times10^{-3}$ m². The pressure difference is 4.0 kPa. Find the speed in the wide section and the flow rate (water).
9. An aircraft Pitot tube registers a pressure difference of 300 Pa in air ($\rho=1.2$ kg/m³). Find the airspeed.
10. Find the terminal speed of a water droplet of radius 10 µm falling in air ($\eta=1.8\times10^{-5}$ Pa·s). Neglect the buoyancy of air.
11. Find the excess pressure inside a water drop of radius 0.50 mm.
12. Mercury ($S=0.465$ N/m, $\theta=140^\circ$, $\rho=13\,600$ kg/m³) is placed in a glass capillary of radius 1.0 mm. Find the depression of the mercury level.

### Level C — Challenge
1. A dam holds water to a depth $H$ and has width $w$. Show that the force is $\tfrac12\rho gwH^2$ and acts at $H/3$ above the base. Evaluate the force and the torque about the base for $H=30$ m, $w=200$ m.
2. A cylinder of radius 0.10 m containing water rotates about its vertical axis at constant angular velocity. Show that the surface is a paraboloid $y=\omega^2r^2/2g$ and find $\omega$ if the water at the wall stands 5.0 cm higher than at the axis.
3. A U-tube with a horizontal base of length $L$ is filled with liquid and accelerated horizontally with acceleration $a$ in the direction along the base. Find the difference in liquid levels between the two arms.
4. A tank of cross-section $A$ has an orifice of area $a\ll A$ at its base. (a) Find the time for the level to fall from $H$ to $H/2$. (b) If water is supplied at a constant volume rate $Q$ the level stabilises; find the equilibrium height.
5. A sphere of mass $m$ and radius $r$ is dropped into a viscous fluid. Neglecting buoyancy and added mass, find $v(t)$ and the time constant. Evaluate $\tau$ for a steel ball of radius 1.0 mm in glycerine ($\eta=1.0$ Pa·s; $\rho_s=7800$ kg/m³).
6. Derive Poiseuille's law, giving the velocity profile, $v_{\max}$ and $Q$. How much more pressure is required to maintain the same flow if an artery's radius is reduced by 20%?
7. Two soap bubbles of radii $r_1$ and $r_2$ merge into a single bubble of radius $R$ at constant temperature, in an atmosphere of pressure $P_0$. Find the relation for $R$. What does it reduce to if (a) $P_0\gg S/r$ and (b) $P_0\to0$?
8. A uniform cylinder of density $\rho_c$ and length $L$ floats upright in a fluid of density $\rho$. Show that small vertical displacements are simple harmonic and find the period. Evaluate for a wooden cylinder ($\rho_c=600$ kg/m³, $L=0.20$ m) in water.

---

## Chapter Summary
- Pressure $P=F_\perp/A$; in a static fluid $P=P_0+\rho gh$, the same at the same depth.
- Pascal's principle: pressure changes are transmitted undiminished; hydraulic machines multiply force but not energy.
- Force on a dam: $\tfrac12\rho gwH^2$ at $H/3$ above the base.
- Archimedes: $B=\rho_fV_{\rm sub}g$; a floating body has $V_{\rm sub}/V=\rho_b/\rho_f$.
- Continuity: $A_1v_1=A_2v_2$. Bernoulli: $P+\tfrac12\rho v^2+\rho gy=$ const.
- Applications: Torricelli $v=\sqrt{2gh}$, Venturi, Pitot, siphon, lift.
- Viscosity: $F=\eta Av/d$. Stokes: $F=6\pi\eta rv$; $v_t=2r^2(\rho_s-\sigma)g/9\eta$. Poiseuille: $Q=\pi R^4\Delta P/8\eta L$.
- $\mathrm{Re}=\rho vD/\eta$: below 2000 laminar, above 4000 turbulent in pipes.
- Surface tension: $S=F/L=E/A$; $\Delta P=2S/R$ (drop), $4S/R$ (soap bubble); capillary rise $h=2S\cos\theta/\rho gr$.

## Formula Sheet
| Quantity | Formula | Symbols |
|---|---|---|
| Density | $\rho=m/V$ | kg/m³ |
| Pressure | $P=F_\perp/A$ | Pa |
| Hydrostatic | $P=P_0+\rho gh$ | $h$ depth |
| Hydraulic lift | $F_2/F_1=A_2/A_1$ | |
| Dam | $F=\tfrac12\rho gwH^2$ at $H/3$ | $w$ width, $H$ depth |
| Buoyancy | $B=\rho_fV_{\rm sub}g$ | |
| Floating | $V_{\rm sub}/V=\rho_b/\rho_f$ | |
| Continuity | $A_1v_1=A_2v_2$ | $Q=Av$ |
| Bernoulli | $P+\tfrac12\rho v^2+\rho gy=\text{const}$ | |
| Torricelli | $v=\sqrt{2gh}$ | |
| Venturi | $P_1-P_2=\tfrac12\rho v_1^2(A_1^2/A_2^2-1)$ | |
| Pitot | $v=\sqrt{2\Delta P/\rho}$ | |
| Viscous force | $F=\eta Av/d$ | $\eta$ in Pa·s |
| Stokes drag | $F=6\pi\eta rv$ | $\mathrm{Re}\ll1$ |
| Terminal speed | $v_t=\dfrac{2r^2(\rho_s-\sigma)g}{9\eta}$ | |
| Poiseuille | $Q=\dfrac{\pi R^4\Delta P}{8\eta L}$ | |
| Reynolds number | $\mathrm{Re}=\dfrac{\rho vD}{\eta}$ | |
| Surface tension | $S=F/L=E/A$ | N/m |
| Excess pressure | $\Delta P=2S/R$ (drop), $4S/R$ (bubble) | |
| Capillary rise | $h=\dfrac{2S\cos\theta}{\rho gr}$ | $\theta$ contact angle |

## Answer Key

**Level A**
- **A1.** $5.0\times10^5$ Pa
- **A2.** $1.52\times10^5$ N
- **A3.** $10.3$ m
- **A4.** $3.0\times10^4$ N
- **A5.** $2400$ kg/m³; no, it sinks
- **A6.** $0.60$
- **A7.** $18$ m/s
- **A8.** $9.9$ m/s
- **A9.** $v_t$ increases by a factor of $4$
- **A10.** $5.0\times10^{-3}$ N
- **A11.** $1.5$ cm
- **A12.** $\mathrm{Re} = 1000$; laminar

**Level B**
- **B1.** $3.2\times10^3$ N (centre depth $2.15$ m, area $0.15$ m²)
- **B2.** $0.80$ kg
- **B3.** $0.574$
- **B4.** $8.2$ kg
- **B5.** $8.0$ m/s; $2.7\times10^5$ Pa
- **B6.** $2.9\times10^5$ Pa; $24$ m/s
- **B7.** $4.0$ m/s
- **B8.** $1.23$ m/s; $6.2\times10^{-3}$ m³/s
- **B9.** $22$ m/s
- **B10.** $1.2\times10^{-2}$ m/s
- **B11.** $288$ Pa
- **B12.** $5.3$ mm

**Level C**
- **C1.** $F = \tfrac12\rho gwH^2 = 8.8\times10^8$ N; torque $= F\cdot H/3 = 8.8\times10^9$ N·m
  - Integrate $\rho gyw\,dy$ and $\rho gyw(H-y)\,dy$.
- **C2.** $\omega = 9.9$ rad/s
  - $dP/dr = \rho\omega^2r$
  - The surface is an isobar, so $dy/dr = \omega^2r/g$.
- **C3.** $\Delta h = aL/g$ (the arm at the rear of the motion is higher)
  - The pressure gradient along the base is $\rho a$.
  - Compare the pressures at the bottoms of the two arms.
- **C4.** (a) $t = \dfrac Aa\sqrt{\dfrac2g}\left(\sqrt H - \sqrt{H/2}\right) = 0.293\,\dfrac Aa\sqrt{\dfrac{2H}{g}}$; (b) $h_{\rm eq} = \dfrac{Q^2}{2ga^2}$
  - $A\,dh/dt = Q - a\sqrt{2gh}$
  - The steady state is where this is zero.
- **C5.** $v = v_t(1 - e^{-t/\tau})$ with $v_t = mg/6\pi\eta r$ and $\tau = m/6\pi\eta r = 2r^2\rho_s/9\eta$; $\tau = 1.7\times10^{-3}$ s
  - Solve $m\,dv/dt = mg - 6\pi\eta rv$.
- **C6.** $v(r) = \dfrac{\Delta P}{4\eta L}(R^2 - r^2)$, $v_{\max} = \dfrac{\Delta PR^2}{4\eta L}$, $Q = \dfrac{\pi R^4\Delta P}{8\eta L}$
  - Balance forces on a coaxial cylinder and integrate.
  - With $R\to0.8R$, $\Delta P\propto R^{-4}$, so the pressure must increase by $1/0.8^4 = 2.44$ times ($144\%$ more).
- **C7.** $P_0(R^3 - r_1^3 - r_2^3) + 4S(R^2 - r_1^2 - r_2^2) = 0$
  - (a) $R^3 = r_1^3 + r_2^3$
  - (b) $R^2 = r_1^2 + r_2^2$
  - Apply $PV = $ const (isothermal) to the total gas, with inner pressures $P_0 + 4S/r$.
- **C8.** $T = 2\pi\sqrt{\dfrac{\rho_cL}{\rho g}}$; $T = 0.70$ s
  - Extra buoyancy is $\rho gAx$, acting on mass $\rho_cAL$.
