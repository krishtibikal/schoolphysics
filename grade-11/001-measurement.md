# Chapter 1 — Physical Quantities, Units and Measurement
*Grade 11*

## Learning Goals
By the end of this chapter you will be able to:
- Explain what a physical quantity is and why every measurement needs a number, a unit and an uncertainty.
- State the seven SI base units, their modern definitions, and use SI prefixes and scientific notation fluently.
- Convert units reliably using the "multiply by one" method, including compound units such as km/h and g/cm³.
- Find the dimensions of any physical quantity and use dimensional analysis to check equations, derive relations between quantities, and build dimensionless groups.
- Count significant figures and round results correctly for addition, subtraction, multiplication and division.
- Distinguish accuracy from precision, and systematic from random errors.
- Propagate uncertainties through sums, products, powers and general functions (using both the worst-case and the quadrature rule, and a calculus derivation).
- Read vernier calipers and a screw gauge, and extract exponents from log–log plots.
- Make order-of-magnitude (Fermi) estimates with confidence.

## Key Terms
**physical quantity**, **base quantity**, **derived quantity**, **SI**, **base unit**, **prefix**, **scientific notation**, **dimension**, **dimensional formula**, **dimensional homogeneity**, **dimensionless group**, **significant figures**, **accuracy**, **precision**, **systematic error**, **random error**, **absolute error**, **relative (fractional) error**, **percentage error**, **least count**, **zero error**, **standard deviation**, **order of magnitude**, **Fermi estimate**.

---

## 1. What Physics Measures

Physics is a quantitative science. When Galileo rolled balls down ramps, he did not merely say "the ball goes faster", he timed it and compared numbers. A **physical quantity** is any property of nature that can be measured: length, mass, time, temperature, charge, and so on. A complete statement of a measured quantity has three parts:

$$\text{measured value} = (\text{number}) \times (\text{unit}) \pm (\text{uncertainty})$$

For example, "the table is $1.200 \pm 0.002$ m long". The number alone ("1.200") is meaningless; the unit alone is incomplete; and a number without an uncertainty does not tell us how much to trust it.

Quantities fall into two classes:

- **Base (fundamental) quantities** are chosen by convention as the independent building blocks. We decide how to measure them directly.
- **Derived quantities** are defined through base quantities by equations: speed is length per time, force is mass times acceleration, and so on.

Why the distinction? To reduce the number of arbitrary standards. If we agree on seven standards, every other unit follows from them by physical law, which keeps equations free of awkward conversion constants.

## 2. The International System of Units (SI)

Different countries once used different units (the foot, the cubit, the *ser*, the *li*), so scientific results could not be compared. The metric system, born in France in the 1790s, was based on the decimal principle. Today the **Système International d'Unités (SI)** is used by scientists worldwide. Since 2019 all SI units are defined by fixing the exact numerical values of seven defining constants.

| Base quantity | Symbol of dimension | SI unit | Symbol | Defining idea (since 2019) |
|---|---|---|---|---|
| Length | L | metre | m | distance light travels in vacuum in 1/299 792 458 s |
| Mass | M | kilogram | kg | fixes Planck constant $h = 6.626\,070\,15\times10^{-34}$ J·s |
| Time | T | second | s | 9 192 631 770 periods of Cs-133 hyperfine radiation |
| Electric current | I | ampere | A | fixes elementary charge $e = 1.602\,176\,634\times10^{-19}$ C |
| Temperature | Θ | kelvin | K | fixes Boltzmann constant $k_B = 1.380\,649\times10^{-23}$ J/K |
| Amount of substance | N | mole | mol | exactly $6.022\,140\,76\times10^{23}$ entities |
| Luminous intensity | J | candela | cd | fixed luminous efficacy of 540 THz light |

Two supplementary angle units are treated as dimensionless: the **radian** (plane angle, rad) and the **steradian** (solid angle, sr).

**Why defining the metre through the speed of light?** Because the speed of light $c$ is a constant of nature, the same everywhere and for everyone. Defining $c = 299\,792\,458$ m/s exactly turns a clock (time measurement) into a ruler. Better clocks automatically give better rulers.

### Derived units with special names

| Quantity | Unit | Symbol | In base units |
|---|---|---|---|
| Frequency | hertz | Hz | s⁻¹ |
| Force | newton | N | kg·m·s⁻² |
| Pressure | pascal | Pa | kg·m⁻¹·s⁻² |
| Energy, work | joule | J | kg·m²·s⁻² |
| Power | watt | W | kg·m²·s⁻³ |
| Charge | coulomb | C | A·s |
| Potential difference | volt | V | kg·m²·s⁻³·A⁻¹ |
| Resistance | ohm | Ω | kg·m²·s⁻³·A⁻² |

### SI prefixes and scientific notation

Very large or small numbers are written as $a \times 10^n$ with $1 \le a < 10$. Prefixes abbreviate powers of ten.

| Prefix | Symbol | Factor | Prefix | Symbol | Factor |
|---|---|---|---|---|---|
| tera | T | $10^{12}$ | centi | c | $10^{-2}$ |
| giga | G | $10^{9}$ | milli | m | $10^{-3}$ |
| mega | M | $10^{6}$ | micro | µ | $10^{-6}$ |
| kilo | k | $10^{3}$ | nano | n | $10^{-9}$ |
| hecto | h | $10^{2}$ | pico | p | $10^{-12}$ |
| deca | da | $10^{1}$ | femto | f | $10^{-15}$ |

![Orders of magnitude of length](assets/ch001-scales.svg)

The universe spans more than forty orders of magnitude in length, from the nuclear scale ($\sim 10^{-15}$ m) to the observable universe ($\sim 10^{26}$ m). Physics is the attempt to find laws that work across all of it.

### Converting units: multiply by one

A conversion factor is a fraction equal to 1, such as $\dfrac{1000\ \text{m}}{1\ \text{km}}$. Multiply by it so that unwanted units cancel.

**Compound units.** Convert 54 km/h to m/s:

$$54\ \frac{\text{km}}{\text{h}} \times \frac{1000\ \text{m}}{1\ \text{km}} \times \frac{1\ \text{h}}{3600\ \text{s}} = 15\ \text{m/s}.$$

A useful shortcut: divide km/h by 3.6 to get m/s.

**Powers need care.** Since $1\ \text{cm} = 10^{-2}$ m, we have $1\ \text{cm}^3 = (10^{-2})^3\ \text{m}^3 = 10^{-6}\ \text{m}^3$. Therefore

$$1\ \frac{\text{g}}{\text{cm}^3} = \frac{10^{-3}\ \text{kg}}{10^{-6}\ \text{m}^3} = 10^3\ \frac{\text{kg}}{\text{m}^3}.$$

Water's density is therefore $1000$ kg/m³. Unit conversions are where many careless losses of marks (and one famous Mars orbiter, lost in 1999 through a pound-force/newton mix-up) occur.

## 3. Dimensions and Dimensional Analysis

The **dimension** of a quantity states how it is built from the base quantities, ignoring the units chosen. We write $[\,Q\,]$ for the dimensional formula of $Q$.

$$[\text{speed}] = \text{LT}^{-1},\quad [\text{acceleration}] = \text{LT}^{-2},\quad [\text{force}] = \text{MLT}^{-2},\quad [\text{energy}] = \text{ML}^2\text{T}^{-2}.$$

Why do dimensions matter? Because **a physical equation must be dimensionally homogeneous**: every term added or equated has the same dimensions, and arguments of functions such as $\sin$, $\exp$, $\ln$ are dimensionless. You cannot add 3 metres to 2 seconds, so no law can do it.

Dimensions of common quantities:

| Quantity | Dimensions | Quantity | Dimensions |
|---|---|---|---|
| Area | L² | Momentum | MLT⁻¹ |
| Volume | L³ | Pressure | ML⁻¹T⁻² |
| Density | ML⁻³ | Power | ML²T⁻³ |
| Frequency | T⁻¹ | Angular velocity | T⁻¹ |
| Torque | ML²T⁻² | Surface tension | MT⁻² |
| Viscosity $\eta$ | ML⁻¹T⁻¹ | Gravitational constant $G$ | M⁻¹L³T⁻² |

How to find $[G]$: from $F = Gm_1m_2/r^2$ we get $[G] = [F][r^2]/[m^2] = \text{MLT}^{-2}\,\text{L}^2/\text{M}^2 = \text{M}^{-1}\text{L}^3\text{T}^{-2}$.

### Three uses of dimensional analysis

1. **Checking** an equation for consistency (a quick test; it can prove an equation wrong, never fully right).
2. **Converting** units from one system to another.
3. **Deriving** the form of a relation when we know which quantities it depends on.

**Limitations.** (i) Pure numbers ($2$, $\pi$, $\tfrac12$) have no dimensions, so dimensional analysis cannot find them. (ii) It cannot handle relations with sums of different functions (e.g. $s = ut + \tfrac12 at^2$ involves a sum; each term can be checked but not derived). (iii) You must already know which quantities matter.

### The method of indices (Rayleigh's method)

Suppose a quantity $y$ depends on $a,b,c$. Assume $y = k\,a^{p}b^{q}c^{r}$ with $k$ a dimensionless constant. Equate dimensions on both sides, one base dimension at a time, and solve for $p,q,r$. Example 2 below does this for the pendulum.

### Buckingham Pi idea

If a problem involves $n$ quantities whose dimensions are built from $m$ base dimensions, the relation among them can be written using $n - m$ independent **dimensionless groups** $\Pi_1, \Pi_2, \dots$ Any physical law has the form $f(\Pi_1,\Pi_2,\dots) = 0$. Example: for water waves involving speed $v$, wavelength $\lambda$, gravity $g$, density $\rho$, surface tension $\sigma$ there are $n = 5$ quantities and $m = 3$ dimensions (M, L, T), so $2$ groups: $\Pi_1 = v^2/(g\lambda)$ and $\Pi_2 = \sigma/(\rho g \lambda^2)$. Hence $v^2 = g\lambda\,F(\sigma/\rho g\lambda^2)$ with $F$ unknown. One sees the power of the idea: from dimensions alone, a five-variable problem collapses into a relation between two numbers.

## 4. Significant Figures

A measurement made with a ruler marked in millimetres can be read to about a tenth of a millimetre by estimating between marks. The digits we trust, plus the first uncertain digit, are called **significant figures**. They record the precision of a number.

![Reading a ruler](assets/ch001-ruler.svg)

### Rules for counting

1. All non-zero digits are significant: 4.37 has 3.
2. Zeros between non-zero digits are significant: 2007 has 4.
3. Leading zeros are not significant (they only locate the decimal point): 0.00340 has 3 significant figures (3, 4, 0).
4. Trailing zeros after the decimal point are significant: 2.500 has 4.
5. Trailing zeros in a whole number without a decimal point are ambiguous: write $1.2\times10^3$ (2 s.f.) or $1.200\times10^3$ (4 s.f.) to be clear.
6. Exact numbers (counting numbers like "3 bottles", or definitions such as 100 cm = 1 m) have unlimited significant figures.

Changing units does not change the number of significant figures: 2.50 km = 2.50×10³ m, not 2500 m.

### Rules for calculations

- **Multiplication and division:** the result has as many significant figures as the *least precise factor* (fewest s.f.).
- **Addition and subtraction:** the result has as many *decimal places* as the term with the fewest decimal places.
- **Powers and roots:** keep as many s.f. as the base has.
- **Logarithms:** a number with $n$ s.f. gives a log with $n$ decimal places in the mantissa.
- **Round only at the end.** Carry two or three extra digits in intermediate steps to prevent accumulated rounding error.

*Why different rules for addition?* In addition, absolute uncertainties add; the one with the largest absolute uncertainty (fewest decimal places) dominates. In multiplication, *relative* uncertainties add, which is related to the number of significant figures. Section 6 makes this precise.

*Rounding.* Round half up (5 rounds up) in school work; the digit after the last retained digit decides.

**Catastrophic subtraction.** $1.253 - 1.249 = 0.004$ has only one significant figure, although both numbers have four. Subtracting nearly equal numbers destroys precision. Experimenters therefore avoid measuring a small quantity as the difference of two big ones.

## 5. Accuracy, Precision and Types of Error

- **Accuracy**: how close a measurement is to the true value.
- **Precision**: how close repeated measurements are to each other (the spread).

A scale that always reads 0.5 kg too heavy is precise but not accurate. Archery is a nice analogy: arrows tightly grouped but off-centre are precise but inaccurate.

### Systematic errors
These shift all readings in the same direction by a predictable cause: a **zero error** (a caliper that does not read zero when closed), a miscalibrated instrument, a clock that runs fast, or a flawed method (ignoring air resistance). They do not average out. They are reduced by calibration, correcting for the zero error, or improving the method.

### Random errors
These vary unpredictably from reading to reading: reaction time when using a stopwatch, fluctuations of the environment, reading a scale at slightly different angles (parallax). They can be reduced by repeating the measurement and averaging.

### Gross errors
Blunders: misreading a dial, recording a wrong number. They are avoided by care and by discarding outliers with justification.

### Least count
The **least count** (LC) is the smallest value an instrument can measure. For a metre rule, LC = 1 mm. A reading is then taken as uncertain by about $\pm$ LC (or half of it for analog scales).

- **Vernier calliper**: LC = value of 1 main-scale division − value of 1 vernier division. If $N$ vernier divisions equal $N-1$ main divisions, LC = (1 MSD)/$N$. For 1 MSD = 1 mm and $N = 10$: LC = 0.1 mm. Reading = MSR + (VSR × LC) − zero error.
- **Screw gauge** (micrometer): LC = pitch / number of circular divisions. If pitch = 0.5 mm and there are 50 divisions, LC = 0.01 mm. Reading = linear scale + (circular reading × LC) − zero error.
- **Zero error:** if the closed gauge reads $+0.03$ mm, subtract 0.03 mm from every reading; if it reads $-0.02$ mm, add 0.02 mm.

## 6. Errors and Uncertainty Propagation

### Repeated measurements
Suppose we measure $x$ a total of $N$ times, getting $x_1,\dots,x_N$. The best estimate of the true value is the **mean**

$$\bar{x} = \frac{1}{N}\sum_{i=1}^{N} x_i .$$

The **sample standard deviation** measures the spread of a single reading:

$$s = \sqrt{\frac{\sum_{i=1}^{N}(x_i-\bar{x})^2}{N-1}} ,$$

and the **uncertainty (standard error) of the mean** is

$$\sigma_{\bar x} = \frac{s}{\sqrt{N}} .$$

The factor $\sqrt N$ means that to cut uncertainty by a factor of 10, you need 100 times as many measurements — repeating is useful but has diminishing returns. In school practice you may also report the **mean absolute deviation** $\overline{\Delta x} = \frac1N\sum |x_i-\bar x|$ as the absolute error. The **relative error** is $\Delta x/\bar{x}$ and the **percentage error** is $100\,\Delta x/\bar x$ per cent.

### Combining uncertainties — worst-case (maximum) rule
Let $Z$ be computed from measured $A \pm \Delta A$ and $B \pm \Delta B$.

| Operation | Rule (maximum error) |
|---|---|
| $Z = A + B$ or $Z = A - B$ | $\Delta Z = \Delta A + \Delta B$ |
| $Z = AB$ or $Z = A/B$ | $\dfrac{\Delta Z}{Z} = \dfrac{\Delta A}{A} + \dfrac{\Delta B}{B}$ |
| $Z = A^n$ | $\dfrac{\Delta Z}{Z} = \lvert n\rvert\dfrac{\Delta A}{A}$ |
| $Z = A^p B^q C^r$ | $\dfrac{\Delta Z}{Z} = \lvert p\rvert\dfrac{\Delta A}{A} + \lvert q\rvert\dfrac{\Delta B}{B} + \lvert r\rvert\dfrac{\Delta C}{C}$ |

**Derivation for a product.** $Z = AB$. The largest possible value is $(A+\Delta A)(B+\Delta B) = AB + A\,\Delta B + B\,\Delta A + \Delta A\,\Delta B$. The last term is second-order small and is neglected. So $\Delta Z = A\,\Delta B + B\,\Delta A$. Dividing by $Z = AB$:

$$\frac{\Delta Z}{Z} = \frac{\Delta B}{B} + \frac{\Delta A}{A}.$$

**Derivation for a quotient.** $Z = A/B$. The largest value is $\dfrac{A+\Delta A}{B-\Delta B} = \dfrac{A}{B}\,\dfrac{1+\Delta A/A}{1-\Delta B/B}\approx \dfrac{A}{B}\left(1+\dfrac{\Delta A}{A}\right)\left(1+\dfrac{\Delta B}{B}\right)$, using $(1-\epsilon)^{-1}\approx 1+\epsilon$. Neglecting the product of small terms gives the same rule: relative errors *add* even for division.

**Why subtraction is dangerous.** For $Z = A - B$, $\Delta Z = \Delta A + \Delta B$ but $Z$ itself may be tiny, so $\Delta Z/Z$ is huge.

### General function (calculus rule)
For $Z = f(A)$, the change in $Z$ from a small change $\Delta A$ is, by the definition of the derivative,
$$\Delta Z \approx \left\lvert\frac{df}{dA}\right\rvert\Delta A .$$
For $Z = f(A, B, \dots)$ with several variables, use partial derivatives:

$$\Delta Z_{\max} = \left\lvert\frac{\partial f}{\partial A}\right\rvert\Delta A + \left\lvert\frac{\partial f}{\partial B}\right\rvert\Delta B + \cdots$$

Check with $Z = A^n$: $\Delta Z = nA^{n-1}\Delta A$, so $\Delta Z/Z = n\,\Delta A/A$. This agrees with the table.

### Quadrature rule (independent random errors)
If the errors in $A$ and $B$ are random and independent, they are unlikely to be at their extreme values simultaneously. The more realistic combination is the square-root-of-sum-of-squares:

$$\Delta Z = \sqrt{\left(\frac{\partial f}{\partial A}\Delta A\right)^2 + \left(\frac{\partial f}{\partial B}\Delta B\right)^2 + \cdots}$$

For products and quotients: $\dfrac{\Delta Z}{Z} = \sqrt{(p\,\Delta A/A)^2 + (q\,\Delta B/B)^2 + \cdots}$. This is always less than or equal to the worst-case sum. Example 6 compares the two. Unless a problem states otherwise, school syllabi expect the worst-case rule; university labs use quadrature.

### Significant figures of an uncertainty
Quote the uncertainty to one (at most two) significant figures, then round the value to the same decimal place. Write $9.80 \pm 0.04$ m/s², not $9.8008 \pm 0.0437$ m/s².

### Graphical analysis and power laws
If a quantity follows $y = kx^n$, then $\log y = \log k + n\log x$. Plotting $\log y$ against $\log x$ gives a straight line of slope $n$ and intercept $\log k$. This reveals exponents without guessing.

![Log-log plot](assets/ch001-loglog.svg)

For an exponential law $y = y_0e^{-x/\tau}$ plot $\ln y$ against $x$: slope $= -1/\tau$.

## 7. Estimation and Fermi Problems

Enrico Fermi was famous for getting reasonable answers to questions such as "how many piano tuners are there in Chicago?" with almost no data. The method:

1. Break the problem into factors you can estimate.
2. Estimate each to the nearest power of ten (or a factor of 2 or 3).
3. Multiply; errors above and below tend to cancel.
4. Sanity-check the answer against some known fact.

An **order of magnitude** is the power of ten nearest to the quantity: 3×10⁴ is of order 10⁴ and 8×10⁴ is of order 10⁵ (since $\log_{10}8 = 0.9$). Typical benchmarks worth remembering: a heartbeat $\approx 1$ s; a person's mass $\approx 70$ kg; the height of a door $\approx 2$ m; sound speed 340 m/s; Earth radius 6.4×10⁶ m; one year $\approx \pi\times10^7$ s (3.16×10⁷ s).

Estimates teach physical intuition: if an exact calculation gives 10⁻⁸ m/s for a person's walking speed, the estimate tells you immediately that you made a mistake.

---

## Worked Examples

### Example 1 — Compound unit conversion
**Given:**
- Speed $10.0$ m/s
- $1$ mile $= 1609$ m

**Find:** the speed in km/h and in miles per hour.

**Solution:**

**Step 1 — Convert to km/h (multiply by factors equal to one).**

$$10.0\ \frac{\text{m}}{\text{s}}\times\frac{1\ \text{km}}{1000\ \text{m}}\times\frac{3600\ \text{s}}{1\ \text{h}} = 36.0\ \text{km/h}$$

**Step 2 — Convert to mi/h.**

$$10.0\ \frac{\text{m}}{\text{s}}\times\frac{1\ \text{mile}}{1609\ \text{m}}\times\frac{3600\ \text{s}}{1\ \text{h}} = 22.4\ \text{mi/h}$$

**Sanity check:** $36$ km/h $= 10$ m/s by the 3.6 rule ✓. A mile is longer than a km, so the mi/h number must be smaller than the km/h number ✓.

**Answer:** $36.0$ km/h $= 22.4$ mi/h.

### Example 2 — Derive the pendulum period by dimensions
**Given:**
- The period $T$ of a simple pendulum might depend on its mass $m$, length $l$ and $g$

**Find:** the form of $T$.

**Solution:**

**Step 1 — Assume a power-law form.**

$$T = k\,m^{a}l^{b}g^{c}$$

**Step 2 — Write the dimensions of each quantity.**

- $[T] = \text{T}$
- $[m] = \text{M}$
- $[l] = \text{L}$
- $[g] = \text{LT}^{-2}$

**Step 3 — Substitute into the formula.**

$$\text{T}^1 = \text{M}^{a}\,\text{L}^{b}\,(\text{LT}^{-2})^{c} = \text{M}^{a}\text{L}^{b+c}\text{T}^{-2c}$$

**Step 4 — Equate exponents.**

- M: $a = 0$
- L: $b + c = 0$
- T: $-2c = 1\Rightarrow c = -\tfrac12$, so $b = +\tfrac12$

**Step 5 — Result.**

$$T = k\sqrt{\frac{l}{g}}$$

Dimensional analysis shows the period does not depend on the mass, and gives the dependence on $l$ and $g$. The constant $k = 2\pi$ requires dynamics (Chapter 14).

**Sanity check:** a longer pendulum swings slower ($T$ increases with $l$), and stronger gravity makes it faster ✓. With $l = 1.00$ m, $g = 9.8$ m/s² and $k = 2\pi$:

$$T = 2\pi\sqrt{\frac{1.00}{9.8}} = 2.01\ \text{s}$$

which is reasonable.

**Answer:** $T = k\sqrt{l/g}$, independent of $m$.

### Example 3 — Checking a formula
**Given:**
- Claim 1: wave speed in shallow water of depth $h$ is $v = \sqrt{gh}$
- Claim 2: $v = \sqrt{g/h}$

**Find:** which is dimensionally consistent.

**Solution:**

**Step 1 — Test $v = \sqrt{gh}$.**

$$[\sqrt{gh}] = (\text{LT}^{-2}\cdot\text{L})^{1/2} = (\text{L}^2\text{T}^{-2})^{1/2} = \text{LT}^{-1}\ ✓$$

**Step 2 — Test $v = \sqrt{g/h}$.**

$$[\sqrt{g/h}] = (\text{LT}^{-2}/\text{L})^{1/2} = \text{T}^{-1}\ ✗$$

That is a frequency, not a speed.

**Sanity check:** for $h = 4.0$ m,

$$v = \sqrt{9.8\times4.0} = 6.3\ \text{m/s}$$

which is plausible for a shallow wave.

**Answer:** $v = \sqrt{gh}$ passes the test (and is indeed the correct shallow-water speed).

### Example 4 — Significant figures in a calculation
**Given:**
- Rectangular plate: $l = 12.35$ cm, $w = 4.2$ cm

**Find:** the area and the perimeter, with correct significant figures.

**Solution:**

**Step 1 — Area.**

$$A = 12.35\times4.2 = 51.87\ \text{cm}^2$$

The least precise factor (4.2) has 2 s.f., so

$$A = 52\ \text{cm}^2$$

**Step 2 — Perimeter: add first.**

$$P = 2(12.35 + 4.2) = 2\times16.55\ \text{cm}$$

**Step 3 — Round the sum to one decimal place (limited by 4.2).** Round 16.55 to 16.6. The factor 2 is exact.

$$P = 2\times16.6 = 33.2\ \text{cm}$$

**Sanity check:** $12\times4\approx48$ is close to 52 ✓.

**Answer:** area $= 52\ \text{cm}^2$, perimeter $= 33.2$ cm.

### Example 5 — Maximum error in a density
**Given:**
- Solid cylinder: $m = 25.0 \pm 0.1$ g
- Diameter $d = 2.00\pm0.01$ cm
- Height $h = 8.00\pm0.05$ cm

**Find:** the density with maximum error.

**Solution:**

**Step 1 — Density formula.**

$$\rho = \frac{m}{\pi (d/2)^2h} = \frac{4m}{\pi d^2h}$$

**Step 2 — Central value.**

$$\rho = \frac{4(25.0\ \text{g})}{\pi (2.00\ \text{cm})^2(8.00\ \text{cm})} = 0.9947\ \text{g/cm}^3$$

**Step 3 — Relative errors (the diameter is squared, so its error counts twice).**

$$\frac{\Delta m}{m} = \frac{0.1}{25.0} = 0.0040$$

$$2\,\frac{\Delta d}{d} = 2\left(\frac{0.01}{2.00}\right) = 0.0100$$

$$\frac{\Delta h}{h} = \frac{0.05}{8.00} = 0.00625$$

**Step 4 — Add them (worst case) and convert to an absolute error.**

$$\frac{\Delta\rho}{\rho} = 0.0040 + 0.0100 + 0.00625 = 0.02025$$

$$\Delta\rho = 0.02025\times0.9947 = 0.0201\ \text{g/cm}^3$$

**Sanity check:** the density is nearly that of water ✓. The diameter contributes the largest share of error (half of the total), so it is the measurement to improve first ✓.

**Answer:** $\rho = (0.99 \pm 0.02)\ \text{g/cm}^3 = (990\pm20)\ \text{kg/m}^3$.

### Example 6 — Calculus-based error: $g$ from a pendulum
**Given:**
- $L = 1.000\pm0.002$ m
- $T = 2.007\pm0.004$ s
- $g = 4\pi^2L/T^2$

**Find:** $g$ with (a) worst-case and (b) quadrature uncertainty.

**Solution:**

**Step 1 — Central value.**

$$g = \frac{4\pi^2(1.000\ \text{m})}{(2.007\ \text{s})^2} = 9.801\ \text{m/s}^2$$

**Step 2 — Take logs and differentiate to get the error relation.**

$$\ln g = \ln4\pi^2 + \ln L - 2\ln T$$

$$\frac{dg}{g} = \frac{dL}{L} - 2\frac{dT}{T}$$

**Part (a) — Worst case (errors add).**

$$\frac{\Delta g}{g} = \frac{0.002}{1.000} + 2\,\frac{0.004}{2.007} = 0.0020 + 0.00399 = 0.00599$$

$$\Delta g = 0.059\ \text{m/s}^2$$

**Part (b) — Quadrature (independent random errors).**

$$\frac{\Delta g}{g} = \sqrt{0.0020^2 + 0.00399^2} = 0.00446$$

$$\Delta g = 0.044\ \text{m/s}^2$$

**Sanity check:** the quadrature result is smaller than the worst-case result, as it must be ✓. The time dominates the error since it appears squared.

**Answer:** $g = 9.80\pm0.06$ m/s² (worst case) or $9.80\pm0.04$ m/s² (quadrature). Both include the accepted 9.8 m/s².

### Example 7 — A Fermi estimate
**Given:**
- An 80-year life
- Resting heart rate about $70$ beats/min

**Find:** the total number of heartbeats.

**Solution:**

**Step 1 — Multiply the rate by the conversion factors.**

$$N \approx 70\ \frac{\text{beats}}{\text{min}}\times60\ \frac{\text{min}}{\text{h}}\times24\ \frac{\text{h}}{\text{day}}\times365.25\ \frac{\text{days}}{\text{yr}}\times80\ \text{yr}\approx 2.9\times10^{9}$$

So about three billion beats, i.e. order $10^{9}$.

**Sanity check:** a rough version agrees within 20%.

$$1\ \text{beat/s}\times\pi\times10^7\ \text{s/yr}\times80\ \text{yr}\approx 2.5\times10^9\ ✓$$

**Answer:** $N\approx2.9\times10^9$ heartbeats.

### Example 8 — Dimensional check of Stokes' law
**Given:**
- Viscous drag on a sphere: $F = 6\pi\eta r v$

**Find:** $[\eta]$ and its SI unit.

**Solution:**

**Step 1 — Solve for $\eta$ and insert dimensions.**

$$[\eta] = \frac{[F]}{[r][v]} = \frac{\text{MLT}^{-2}}{\text{L}\cdot\text{LT}^{-1}} = \text{ML}^{-1}\text{T}^{-1}$$

**Step 2 — SI unit.**

$$\text{kg·m}^{-1}\text{·s}^{-1} = \text{Pa·s}$$

The $6\pi$ is dimensionless and is not found by dimensions.

**Sanity check:** water has $\eta\approx10^{-3}$ Pa·s, which has these units ✓.

**Answer:** $[\eta] = \text{ML}^{-1}\text{T}^{-1}$, unit Pa·s.

### Example 9 — Planck length from fundamental constants
**Given:**
- $G$: $\text{M}^{-1}\text{L}^3\text{T}^{-2}$
- $c$: $\text{LT}^{-1}$
- $\hbar$: $\text{ML}^2\text{T}^{-1}$

**Find:** the combination with dimension of length.

**Solution:**

**Step 1 — Assume a product form.**

$$l = G^{a}c^{b}\hbar^{d}$$

**Step 2 — Equate exponents of each base dimension.**

- M: $-a + d = 0$
- L: $3a + b + 2d = 1$
- T: $-2a - b - d = 0$

**Step 3 — Solve.** From M, $d = a$. From T, $b = -3a$. Then L gives $3a - 3a + 2a = 1$, so

$$a = \tfrac12,\qquad d = \tfrac12,\qquad b = -\tfrac32$$

**Step 4 — Evaluate the Planck length.**

$$l_P = \sqrt{\frac{\hbar G}{c^3}} = \sqrt{\frac{(1.055\times10^{-34})(6.67\times10^{-11})}{(3.00\times10^8)^3}} = 1.6\times10^{-35}\ \text{m}$$

Dividing by $c$ gives a time, $5.4\times10^{-44}$ s.

**Sanity check:** this is an extremely small length, far below any nucleus ($10^{-15}$ m); it marks where quantum gravity must matter ✓. Units: $(\text{J·s})(\text{N·m}^2/\text{kg}^2)/(\text{m}^3/\text{s}^3)$ reduces to m² ✓.

**Answer:** $l_P = \sqrt{\hbar G/c^3} = 1.6\times10^{-35}$ m.

### Example 10 — Mean and uncertainty of repeated readings
**Given:**
- Five readings of a length: $2.31$, $2.35$, $2.33$, $2.36$, $2.30$ cm

**Find:**
- mean
- standard deviation
- uncertainty of the mean

**Solution:**

**Step 1 — Mean.**

$$\bar x = \frac{2.31+2.35+2.33+2.36+2.30}{5} = 2.33\ \text{cm}$$

**Step 2 — Deviations from the mean.**

$$-0.02,\ +0.02,\ 0.00,\ +0.03,\ -0.03\ \text{cm}$$

$$\sum(x_i - \bar x)^2 = (4 + 4 + 0 + 9 + 9)\times10^{-4} = 26\times10^{-4}\ \text{cm}^2$$

**Step 3 — Standard deviation (divide by $N - 1$).**

$$s = \sqrt{\frac{26\times10^{-4}}{4}} = 0.0255\ \text{cm}$$

**Step 4 — Uncertainty of the mean.**

$$\sigma_{\bar x} = \frac{s}{\sqrt5} = \frac{0.0255}{\sqrt5} = 0.011\ \text{cm}$$

**Sanity check:** the spread of the data is about 0.03 cm, so the mean uncertainty should be smaller ✓.

**Answer:** $(2.330\pm0.011)$ cm, i.e. $2.33\pm0.01$ cm.

### Example 11 — Finding the exponent from data
**Given:**
- Pendulum period $T$ measured for lengths $L$:
  - $(0.25\ \text{m},\ 1.00\ \text{s})$
  - $(1.00\ \text{m},\ 2.00\ \text{s})$
  - $(4.00\ \text{m},\ 4.00\ \text{s})$

**Find:** $n$ and $k$ in $T = kL^{n}$.

**Solution:**

**Step 1 — Take a ratio of two points to eliminate $k$.**

$$\frac{T_2}{T_1} = \left(\frac{L_2}{L_1}\right)^n\ \Rightarrow\ 2.00 = 4^{n}\ \Rightarrow\ n = \tfrac12$$

**Step 2 — Find $k$.**

$$k = \frac{T}{\sqrt L} = \frac{2.00\ \text{s}}{\sqrt{1.00\ \text{m}}} = 2.00\ \text{s/m}^{1/2}$$

**Check:** the 2nd and 3rd points give $4.00/2.00 = 2 = 4^{1/2}$ ✓. Theory gives

$$k = \frac{2\pi}{\sqrt g} = 2.007\ \text{s/m}^{1/2}\ ✓$$

**Answer:** $n = \tfrac12$, $k = 2.00\ \text{s/m}^{1/2}$.

### Example 12 — Lens formula uncertainty
**Given:**
- $u = 30.0\pm0.5$ cm
- $v = 20.0\pm0.5$ cm
- $\dfrac1f = \dfrac1u+\dfrac1v$

**Find:** $f$ and $\Delta f$.

**Solution:**

**Step 1 — Focal length.**

$$f = \frac{uv}{u+v} = \frac{600}{50.0} = 12.0\ \text{cm}$$

**Step 2 — Differentiate $1/f = 1/u + 1/v$.**

$$-\frac{\Delta f}{f^2} = -\frac{\Delta u}{u^2} - \frac{\Delta v}{v^2}$$

**Step 3 — Solve for $\Delta f$ (worst case, absolute values add).**

$$\Delta f = f^2\left(\frac{\Delta u}{u^2}+\frac{\Delta v}{v^2}\right)$$

$$\Delta f = (12.0)^2\left(\frac{0.5}{900} + \frac{0.5}{400}\right) = 144(0.000556+0.00125) = 0.26\ \text{cm}$$

(Never use shortcuts like $\Delta(1/f) = \Delta u/u$: the rule for $1/u + 1/v$ requires absolute errors of the reciprocals.)

**Answer:** $f = 12.0 \pm 0.3$ cm.

### Example 13 — Energy dimensions
**Given:**
- Kinetic energy $K = \tfrac12 mv^2$
- Potential energy $U = mgh$

**Find:**
- show that $K$ and $U$ have the same dimensions
- the dimension of $\sqrt{2gh}$

**Solution:**

**Step 1 — Dimensions of $K$.**

$$[K] = \text{M}(\text{LT}^{-1})^2 = \text{ML}^2\text{T}^{-2}$$

**Step 2 — Dimensions of $U$.**

$$[U] = \text{M}\cdot\text{LT}^{-2}\cdot\text{L} = \text{ML}^2\text{T}^{-2}\ ✓$$

**Step 3 — Set $K = U$ to get the speed.**

$$v = \sqrt{2gh},\qquad[\sqrt{gh}] = \text{LT}^{-1}\ ✓$$

This is a speed. For $h = 10$ m:

$$v = \sqrt{2(9.8)(10)} = 14\ \text{m/s}$$

**Answer:** $[K] = [U] = \text{ML}^2\text{T}^{-2}$; $\sqrt{2gh}$ has dimension $\text{LT}^{-1}$ ($14$ m/s for $h = 10$ m).

---

## Common Mistakes
- **Dropping units** in intermediate steps. Units are a free error-detection system; carry them everywhere.
- **Squaring/cubing a conversion factor incorrectly**: 1 m² = 10⁴ cm² (not 100 cm²), and 1 m³ = 10⁶ cm³.
- **Believing a calculator's digits.** Giving $\pi\times 2.5^2 = 19.6349541$ m² for a radius known to 2 s.f. is false precision; write 20 m².
- **Counting leading zeros** as significant, or assuming that "1200" has four s.f.
- **Rounding in the middle of a calculation** and then amplifying the rounding error.
- **Using the percentage error rules for sums.** In addition/subtraction *absolute* errors add; in multiplication/division *relative* errors add.
- **Subtracting errors** (e.g. in $A - B$): errors never cancel in the worst-case rule; they add.
- **Forgetting the exponent** in $Z = A^n$: relative error is $n\,\Delta A/A$, not $\Delta A/A$.
- **Using dimensional homogeneity as proof of correctness:** a dimensionally correct equation can still be wrong by a numerical factor or in form.
- **Ignoring zero error** of a vernier/screw gauge, or applying it with the wrong sign.
- **Confusing accuracy and precision.**

---

## Practice Sets

### Level A — Basic
1. Convert 90 km/h to m/s.
2. Convert a density of 1.0 g/cm³ to kg/m³ and the area 5.0 cm² to m².
3. Write 0.000 045 m in scientific notation and in micrometres.
4. Write the dimensional formulas of force, pressure and energy.
5. How many significant figures are in (a) 0.00340, (b) 1.200×10³, (c) 305.0, (d) 6.02×10²³?
6. A circle has radius 2.5 m. Find its area with the correct number of significant figures.
7. Add 12.11 m + 18.0 m + 1.013 m and report with the correct precision.
8. A length is $1.50\pm0.01$ m. Find the percentage error.
9. How long does light take to travel 1 astronomical unit, $1.50\times10^{11}$ m? Use $c = 3.00\times10^8$ m/s.
10. Is $v = u + at$ dimensionally consistent? Show the working.
11. Estimate the number of seconds in a year and express it in scientific notation.
12. A stopwatch gives 20.1, 20.3, 19.9, 20.2 s for the same event. Find the mean and the mean absolute deviation, and report the result.

### Level B — Standard
1. Using Coulomb's law $F = q_1q_2/(4\pi\varepsilon_0r^2)$ and $[q] = \text{IT}$, find the dimensions of $\varepsilon_0$.
2. A liquid drop oscillates with period $T$ depending on density $\rho$, radius $r$ and surface tension $\sigma$ ($[\sigma] = \text{MT}^{-2}$). Use the method of indices to find $T$ up to a constant.
3. In the van der Waals equation $(P + a/V^2)(V - b) = RT$ (take $V$ as volume), find the dimensions of $a$ and $b$.
4. A resistor: $V = 12.0\pm0.2$ V, $I = 2.50\pm0.05$ A. Find $R = V/I$ with the maximum error.
5. The radius of a sphere is $5.00\pm0.05$ cm. Find the volume and its maximum error.
6. $Z = a^2b^3/c$ with $a = 2.0\pm0.1$, $b = 3.0\pm0.1$, $c = 4.0\pm0.2$. Find $Z$ and the maximum error.
7. A screw gauge has pitch 0.5 mm and 50 circular divisions. It reads +0.03 mm when closed. For a wire the linear scale reads 3.5 mm and the 27th circular division coincides with the reference line. Find the diameter.
8. Express a light-year (distance in one year at $c = 3.00\times10^8$ m/s; use 1 year = 3.156×10⁷ s) in metres, and then in AU ($1\ \text{AU} = 1.496\times10^{11}$ m).
9. Estimate the number of breaths a person takes in an 80-year lifetime (15 breaths/min).
10. Speed of sound $v$ in a gas depends on pressure $p$ and density $\rho$. Show by dimensions that $v = k\sqrt{p/\rho}$.
11. Measured data: $L = 0.25, 1.00, 4.00$ m and $T = 1.00, 2.00, 4.00$ s. Show $T\propto L^{n}$ and find $n$ and the constant $k$.
12. Find the dimensions and SI unit of Planck's constant from $E = hf$.

### Level C — Challenge
1. **(Taylor–Sedov)** The radius $R$ of the blast wave of an explosion of energy $E$ in air of density $\rho$ depends only on $E$, $\rho$ and time $t$. Find $R(t)$ up to a constant; then deduce how the speed of the shock front $dR/dt$ depends on $R$.
2. A freely falling ball is dropped from $h = 1.200\pm0.002$ m and falls in $t = 0.495\pm0.005$ s. Find $g = 2h/t^2$ and its uncertainty by quadrature. Which measurement limits the result?
3. A planet of mass $M$ (the star) with orbital radius $a$ and period $T$ depends on $G$, $M$, $a$. Use dimensional analysis to show $T^2\propto a^3$ and find the form of $T$. What is $T$ if $a$ is doubled?
4. Estimate the total mass of Earth's atmosphere from the surface pressure $1.01\times10^5$ Pa, Earth's radius $6.37\times10^6$ m and $g = 9.8$ m/s².
5. You have $N$ independent measurements with standard deviation $s$ each. By what factor must you increase $N$ to improve the uncertainty of the mean by a factor of 10? If a systematic error of 0.2% remains, what is the lowest achievable total relative error if the single measurement has relative random error 2.0% and you take $N = 10\,000$?
6. A lens has $1/f = 1/u + 1/v$. Show that $\Delta f = f^2(\Delta u/u^2 + \Delta v/v^2)$ and evaluate for $u = 30.0\pm0.5$ cm, $v = 20.0\pm0.5$ cm. (This reproduces Example 12; then find the common error $\Delta u = \Delta v = \delta$ that would give $\Delta f/f = 1\%$.)
7. **(Capillary-gravity waves)** The wave speed $v$ depends on $\lambda$, $g$, $\rho$, $\sigma$. (a) Show that $v^2 = g\lambda F(\sigma/\rho g\lambda^2)$. (b) The exact result is $v^2 = \dfrac{g\lambda}{2\pi}+\dfrac{2\pi\sigma}{\rho\lambda}$. Find the minimum possible wave speed and the corresponding wavelength for water ($\sigma = 0.072$ N/m, $\rho = 1000$ kg/m³).
8. **(Planck units)** Show that the only combination of $G$, $c$, $\hbar$ with dimensions of mass is $m_P = \sqrt{\hbar c/G}$ (to within a dimensionless factor) and evaluate it. Express in kg. Then show that any other combination of these three constants of dimension time is $t_P = l_P/c$.

---

## Chapter Summary
- Every measurement = number × unit ± uncertainty. SI has seven base units, all now defined by fixed constants.
- Prefixes and scientific notation handle the huge range of scales; convert by multiplying by factors equal to one, taking care with powers.
- Dimensions ($\text{M, L, T, I, }\Theta$ ...) must match on both sides of any physical equation; dimensional analysis checks equations, converts units, and derives relations (Rayleigh's method, Buckingham Pi).
- Significant figures: products/quotients — fewest s.f.; sums/differences — fewest decimal places; round only at the end.
- Accuracy = closeness to truth; precision = closeness among readings. Systematic errors bias, random errors scatter.
- Worst-case rules: absolute errors add for $\pm$; relative errors add for $\times,\div$, with powers multiplying. Calculus form: $\Delta Z = \sum \lvert\partial f/\partial x_i\rvert\Delta x_i$. Quadrature for independent random errors.
- Standard error of the mean is $s/\sqrt N$.
- Log–log plots turn power laws into straight lines whose slope is the exponent.
- Fermi estimates give order-of-magnitude answers from simple factors; they are a physicist's sanity tool.

## Formula Sheet
| Item | Equation | Meaning |
|---|---|---|
| Percentage error | $100\,\Delta x/x$ | $\Delta x$ absolute error |
| Mean | $\bar x = \frac1N\sum x_i$ | $N$ readings |
| Standard deviation | $s = \sqrt{\sum(x_i-\bar x)^2/(N-1)}$ | spread of readings |
| Error of mean | $\sigma_{\bar x} = s/\sqrt N$ | |
| Sum/difference | $\Delta Z = \Delta A + \Delta B$ | worst case |
| Product/quotient | $\Delta Z/Z = \Delta A/A + \Delta B/B$ | worst case |
| Power | $\Delta Z/Z = \lvert n\rvert\,\Delta A/A$ | for $Z = A^n$ |
| General | $\Delta Z = \sum\lvert\partial f/\partial x_i\rvert\Delta x_i$ | worst case |
| Quadrature | $\Delta Z = \sqrt{\sum(\partial f/\partial x_i\,\Delta x_i)^2}$ | independent random errors |
| Vernier LC | $\text{LC} = 1\,\text{MSD} - 1\,\text{VSD}$ | |
| Screw gauge LC | $\text{pitch}/\text{number of divisions}$ | |
| Power-law slope | $\log y = \log k + n\log x$ | slope $=n$ |
| Dimensions | $[F] = \text{MLT}^{-2}$, $[E] = \text{ML}^2\text{T}^{-2}$, $[P] = \text{ML}^{-1}\text{T}^{-2}$ | |
| Conversion | 1 km/h = (1/3.6) m/s; 1 g/cm³ = 1000 kg/m³ | |

## Answer Key

### Level A
- **A1.** 25 m/s
- **A2.** 1000 kg/m³; $5.0\times10^{-4}$ m²
- **A3.** $4.5\times10^{-5}$ m $= 45\ \mu$m
- **A4.**
  - $[F] = \text{MLT}^{-2}$
  - $[p] = \text{ML}^{-1}\text{T}^{-2}$
  - $[E] = \text{ML}^{2}\text{T}^{-2}$
- **A5.** (a) 3; (b) 4; (c) 4; (d) 3
- **A6.** $\pi(2.5)^2 = 19.6$; report 20 m² (2 s.f.)
- **A7.** 31.123 → 31.1 m (limited by 18.0)
- **A8.** $0.01/1.50\times100 = 0.67\%$
- **A9.** $t = 1.50\times10^{11}/3.00\times10^8 = 500$ s (8.3 min)
- **A10.** Yes
  - $[v] = \text{LT}^{-1}$ and $[u] = \text{LT}^{-1}$
  - $[at] = \text{LT}^{-2}\cdot\text{T} = \text{LT}^{-1}$
- **A11.** $365.25\times24\times3600 = 3.16\times10^7$ s
- **A12.** mean $20.125\approx20.1$ s
  - deviations $0.025, 0.175, 0.225, 0.075$, mean $0.125$
  - result $20.1\pm0.1$ s

### Level B
- **B1.** $[\varepsilon_0] = [q^2]/([F][r^2]) = \text{M}^{-1}\text{L}^{-3}\text{T}^{4}\text{I}^{2}$
- **B2.** $T = k\sqrt{\rho r^3/\sigma}$
- **B3.** $[a] = \text{ML}^{5}\text{T}^{-2}$; $[b] = \text{L}^{3}$
- **B4.** $R = 4.80\ \Omega$
  - relative error $0.2/12.0 + 0.05/2.50 = 0.0367$
  - $\Delta R = 0.18\ \Omega$
  - $R = 4.80\pm0.18\ \Omega$ (≈ 4.8 ± 0.2 Ω)
- **B5.** $V = \tfrac43\pi(5.00)^3 = 523.6\ \text{cm}^3$
  - relative error $3\times1\% = 3\%$, so $\Delta V = 15.7$
  - $V = (524\pm16)\ \text{cm}^3$
- **B6.** $Z = 4.0\times27.0/4.0 = 27$
  - relative error $2(0.05)+3(0.0333)+0.05 = 0.25$
  - $Z = 27\pm7$
- **B7.** LC $=0.5/50 = 0.01$ mm
  - reading $3.5 + 0.27 = 3.77$ mm
  - subtract zero error $0.03$ → 3.74 mm
- **B8.** $9.47\times10^{15}$ m ($3.00\times10^8\times3.156\times10^7 = 9.468\times10^{15}$)
  - in AU: $/1.496\times10^{11} = 6.33\times10^4$ AU
- **B9.** $15\times60\times24\times365.25\times80 \approx 6.3\times10^8$, order $10^{9}$ (rounds to $6\times10^8$)
- **B10.** $v = kp^{a}\rho^{b}$
  - M: $a + b = 0$
  - L: $-a - 3b = 1$
  - T: $-2a = -1$, so $a = \tfrac12$, $b = -\tfrac12$
- **B11.** $n = 0.5$, $k = 2.0\ \text{s}\,\text{m}^{-1/2}$
- **B12.** $h = E/f$: $[h] = \text{ML}^2\text{T}^{-1}$; unit J·s = kg·m²·s⁻¹

### Level C
- **C1.** $R = k(Et^2/\rho)^{1/5}$; $\dot R\propto R^{-3/2}$
  - $R = E^{a}\rho^{b}t^{c}$: M: $a + b = 0$; L: $2a - 3b = 1$; T: $-2a + c = 0$
  - $a = \tfrac15$, $b = -\tfrac15$, $c = \tfrac25$
  - $\dot R = \tfrac25 R/t\propto t^{-3/5}\propto R^{-3/2}$
- **C2.** $g = 9.79$ m/s², $\Delta g = 0.20$ m/s²; the time measurement limits it
  - $\Delta g/g = \sqrt{(0.002/1.2)^2 + (2\times0.005/0.495)^2} = 0.0203$
  - Time contributes 2.0% versus 0.17% for height
- **C3.** $T = k\sqrt{a^3/(GM)}$; doubling $a$ multiplies $T$ by $2^{3/2} = 2.83$
  - Start from $T = kG^{a}M^{b}a_o^{c}$ and equate exponents
- **C4.** $M = 4\pi R^2 p/g = 5.27\times10^{18}$ kg (about $5\times10^{18}$ kg)
- **C5.** increase $N$ by a factor of 100; total error floors at about 0.2%
  - Random error of mean $= 2.0\%/\sqrt{10^4} = 0.02\%$
  - Total (quadrature): $\sqrt{0.02^2 + 0.2^2}\% = 0.201\%$
  - The systematic error is the floor
- **C6.** $\Delta f = 0.26$ cm, so $f = 12.0\pm0.3$ cm; $\delta = 0.23$ cm
  - For $\Delta u = \Delta v = \delta$: $\Delta f = 144\,(1/900 + 1/400)\,\delta = 0.52\,\delta$
  - $\Delta f/f = 0.01$ means $\Delta f = 0.12$ cm, so $\delta = 0.12/0.52 = 0.23$ cm
- **C7.** $v_{\min} = 0.23$ m/s at $\lambda = 1.7$ cm
  - (a) Two $\Pi$ groups: $v^2/g\lambda$ and $\sigma/\rho g\lambda^2$
  - (b) $v^2 = g/k + \sigma k/\rho$ with $k = 2\pi/\lambda$
  - Minimising: $k^2 = \rho g/\sigma$, $v_{\min} = (4g\sigma/\rho)^{1/4} = 0.23$ m/s
  - $\lambda = 2\pi\sqrt{\sigma/\rho g} = 2\pi\sqrt{7.35\times10^{-6}} = 1.7\times10^{-2}$ m
- **C8.** $m_P = \sqrt{\hbar c/G} = 2.18\times10^{-8}$ kg; $t_P = \sqrt{\hbar G/c^5} = 5.4\times10^{-44}$ s $= l_P/c$
  - Mass: $m = G^{a}c^{b}\hbar^{d}$ with M: $-a + d = 1$; L: $3a + b + 2d = 0$; T: $-2a - b - d = 0$
  - Solution: $a = -\tfrac12$, $b = \tfrac12$, $d = \tfrac12$
  - Time: the unique solution of the linear system gives $t_P = l_P/c$
