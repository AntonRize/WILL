# Local β and the relational shift Q in R.O.M.: briefing for cross-checking

Dec 19, 2026 · @Anton Rize

## Purpose and requested checks

In R.O.M. the kinematic projection β takes two values: one counted by the reference clock and one counted by the local clock. Using the local value inside the composition of τ removes the cross term κ²β², makes the total relational shift Q the exact complement of τ, and changes several predictions.

This briefing is written for an AI that already knows WILL RG Part I and R.O.M. All symbols are those of these two documents unless a symbol is marked as new. Please check every step independently. For each error you find, name the step and quote the sentence that contains it.

Requested checks:

1. The algebra of the composition of τ and of the identity τ² + Q² = 1.
2. The agreement of the local β with the orbital speed read by a static observer in General Relativity.
3. The second-order precession coefficient of General Relativity and the Mercury numbers.
4. Whether reading the light time t\_d with the local clock is consistent with every R.O.M. relation that uses t\_d.
5. Any result in Part I or R.O.M. that the local composition breaks and that is missing from the list of affected formulas below.

## Frames and clocks

Three clocks count one shared process, the orbit.

- **Reference frame.** This is the frame that takes the readings. Its clock runs at one second per second by definition. Every setup has exactly one reference frame. A frame at infinity is never used, because it is not operational.
- **Local frame.** This is a frame at the radius r of the test object, at rest relative to the central body. It does not orbit.
- **Object frame.** This is the clock carried by the orbiting object.

For one orbit, the three clocks count:

```latex
\text{reference: } T \qquad \text{local: } \kappa_X\,T \qquad \text{object: } \tau\,T
```

T is the orbital period counted by the reference clock (R.O.M.: “orbital period according to telescope clock”). κ\_X = √(1 − κ²) is the potential phase projection, and τ is the relational spacetime phase factor of the object (both R.O.M.).

## The light time t\_d is counted by the local clock

R.O.M. defines t\_d as the light radius of the system. Operationally, t\_d is obtained by sending a light signal along the orbit at radius r, counting one lap on the local clock, and dividing by 2π. No other frame can make this measurement.

Length is not an operational reading. A radius is a light time multiplied by c, so only time units differ between frames, and lengths follow.

The local frame reads c for light on the ring. The reason is that the light and the local clock both run slower by the same factor κ\_X when the reference clock counts them. The reference clock counts the same light lap as 2π t\_d / κ\_X.

Check: with t\_d counted by the local clock and T counted by the reference clock, R.O.M.’s expression for the horizon scale is exact in General Relativity for circular orbits at every radius:

```latex
R_s = 8\pi^2\,c\,\frac{t_d^{\,3}}{T^2}
```

## One value of κ, two values of β

The potential projection κ has a single value. It is itself the comparison between the local clock and the reference clock, so there is no second frame in which to read it again. Each frame reads the same redshift, in opposite orientation.

The kinematic projection β has two values, because its period can be counted by either clock.

The **reference β** is R.O.M.’s β. Its light time is counted by the local clock and its period by the reference clock:

```latex
\beta = \frac{2\pi\, t_d}{T}
```

The **local β** (new symbol β\_loc) counts both the light time and the period with the local clock. A new symbol is needed because R.O.M.’s β mixes the two clocks, and no existing symbol is a speed read entirely in the local frame:

```latex
\beta_{loc} = \frac{2\pi\, t_d}{\kappa_X\, T} = \frac{\beta}{\kappa_X}
```

The Closure theorem of Part I, κ² = 2β², holds with the reference β. Inserting Closure gives the local β at any radius:

```latex
\beta_{loc}^2 = \frac{\kappa^2}{2\,\kappa_X^2} = \frac{R_s}{2\,(r - R_s)}
```

This expression is equal to the squared orbital speed of a circular orbit read by a static observer at the same radius in General Relativity, at every radius.

At the photon sphere, κ² = 2/3 and β² = 1/3. The local β there is equal to 1. The local frame therefore reads the circular orbit at the photon sphere as moving at the speed of light. The reference β of 1/√3 is not a contradiction with General Relativity. It is the same motion with the period counted by the reference clock, which counts more seconds per orbit than the local clock.

## Composition of τ with the local β

The object’s clock rate relative to the reference clock is the product of two rates. The first is the local clock rate relative to the reference clock, which is κ\_X. The second is the object’s clock rate relative to the local clock. The local frame counts both the light time and the period of the motion, so the speed it reads is β\_loc, and the second factor is √(1 − β\_loc²):

```latex
\tau = \kappa_X \sqrt{1 - \beta_{loc}^2}
```

Squaring and substituting β\_loc = β / κ\_X gives:

```latex
\tau^2 = \kappa_X^2 \left(1 - \frac{\beta^2}{\kappa_X^2}\right) = \kappa_X^2 - \beta^2 = 1 - \kappa^2 - \beta^2
```

Part I (Operational Measurability theorem) and R.O.M. (global block) both write the composition with the reference β:

```latex
\tau^2 = \kappa_X^2\,\beta_Y^2 = (1-\kappa^2)(1-\beta^2) = 1 - (\kappa^2+\beta^2) + \kappa^2\beta^2
```

The two compositions differ by the cross term κ²β². The product form of Part I survives unchanged if the kinematic phase β\_Y is read with the local projection, so that the transverse Doppler factor is 1 + z\_β = 1 / √(1 − β\_loc²).

Check against General Relativity: for a circular orbit with Closure, κ² = R\_s / r and β² = R\_s / (2r). The local composition gives τ² = 1 − 3R\_s / (2r), which is equal to the squared rate of a circular-orbit clock in the Schwarzschild solution, at every radius. The old composition exceeds it by κ²β² = R\_s² / (2r²). In the weak field this term is negligible: for GPS satellites it is of order 10⁻²⁰, so the GPS check of Part I is unaffected.

## The relational shift Q is the complement of τ

R.O.M. defines the total relational shift with the reference β:

```latex
Q = \sqrt{\kappa^2 + \beta^2}
```

With the local composition of τ, Q and τ lie on one unit circle for any κ and β. The identity does not need Closure:

```latex
Q^2 + \tau^2 = (\kappa^2 + \beta^2) + (1 - \kappa^2 - \beta^2) = 1
```

It follows that Q is equal to the complement τ\_Y, and τ is equal to the complement Q\_Y:

```latex
Q = \tau_Y \qquad Q_Y = \tau
```

Q\_Y is used in the critical-surfaces table of Part I, in the ISCO entry “Q² = Q\_Y² = 1/2”. I did not find its definition in the documents. Here it is read as Q\_Y² = 1 − Q², which is what that entry implies.

Q must keep the reference β. If β\_loc is put inside Q, the identity fails by the term β²κ² / κ\_X².

**Physical meaning.** 1 − Q² is the squared rate of the object’s clock against the reference clock, so Q² is the deficit of that squared rate below 1. The unit circle Q = 1 is the state in which the object’s clock stops counting against the reference clock (τ = 0). Two states reach it:

1. A static object at the horizon, with β = 0 and κ² = 1.
2. The Closure orbit at the photon sphere, with κ² = 2/3 and β² = 1/3.

The condition Q < 1 in the Total Relational Shift section therefore means that the object’s clock still counts.

**Weights.** Under Closure the Total Relational Shift section gives the weights Ω\_pot = κ²/Q² = 2/3 and Ω\_kin = β²/Q² = 1/3. Because Q² is now equal to τ\_Y² with no cross term, these weights split the clock deficit τ\_Y² exactly, at every radius, for circular orbits.

## Agreement with the Schwarzschild section of R.O.M., and one symbol with two meanings

R.O.M. already contains the local composition. Its reduction of the Schwarzschild interval (section on the Schwarzschild metric, after the local phase variables) states:

```latex
\frac{dr}{c\,dt} = \kappa_{Xo}^2\,\beta_R \qquad \frac{r\,d\phi}{c\,dt} = \kappa_{Xo}\,\beta_T \qquad \tau_o^2 = \kappa_{Xo}^2\,(1 - \beta_R^2 - \beta_T^2)
```

In these lines dt is counted by the reference clock, so β\_R and β\_T are speeds read by the local frame. For a circular orbit, β\_R = 0 and β\_T = β\_loc, and the line reduces to τ² = κ\_X²(1 − β\_loc²). This is the local composition. In local values, the full line is:

```latex
1 - \tau_o^2 = \kappa_o^2 + \kappa_{Xo}^2\,(\beta_R^2 + \beta_T^2)
```

The same line in reference values is the Schwarzschild interval itself:

```latex
1 - \tau_o^2 = \kappa_o^2 + \left(\frac{r\,d\phi}{c\,dt}\right)^2 + \frac{1}{\kappa_{Xo}^2}\left(\frac{dr}{c\,dt}\right)^2
```

**The conflict.** The local phase variables of R.O.M. define the transverse projection as “β\_T = r\_o ω\_o / c”. The angular frequency there comes from T, which R.O.M. calls the “orbital period according to telescope clock”. That makes this β\_T a reference value; this is my reading, not a statement in the text. The Schwarzschild section writes “r dφ/(c dt) = κ\_Xo β\_T”, which makes β\_T a local value. Both lines cannot hold for one symbol unless κ\_Xo = 1.

The division of labour that removes the conflict is:

1. The orbit algebra uses the reference β. This covers Closure, vis-viva, eccentricity and the period law. Closure is exact in General Relativity for circular orbits only with the reference β, and R\_s = 8π²c t\_d³/T² is exact only with it.
2. The composition of τ uses the local β. Every R.O.M. formula that builds τ from the reference β inherits the cross term.

## Effects on predictions

### Perihelion precession

The R.O.M. Precession Law is Δφ = 2π τ\_Y² / e\_Y², with e\_Y² = 1 − e². With the old composition, τ\_Y² = 3β² − 2β⁴. With the local composition, τ\_Y² = Q² = 3β², and the law becomes:

```latex
\Delta\varphi = \frac{2\pi Q^2}{1-e^2} = \frac{6\pi\beta^2}{1-e^2} = \frac{3\pi R_s}{a\,(1-e^2)}
```

The last step uses β² = R\_s / (2a) from Closure. This is exactly the first-order term of General Relativity. The term −π R\_s² / (a²(1 − e²)), which came from −2β⁴, is gone. The form 2πQ²/(1 − e²) was the author’s first derived precession law, later set aside.

The precession law now has no second-order term. The second-order term of General Relativity for a test body, per radial period (periastron to periastron), is:

```latex
\Delta\varphi_{GR}^{(2)} = \frac{3\pi}{8}\,(18 + e^2)\left(\frac{R_s}{a(1-e^2)}\right)^2
```

Here a is the mean of the periastron and apastron Schwarzschild radii. I checked this coefficient by numerically integrating the exact Schwarzschild orbit at e = 0, 0.2 and 0.6; it matched to about 2 parts in 10⁹. The GR comparison section of R.O.M. prints the coefficient as (3π/4)(18 − e²). That value is about twice too large, and the sign of e² is reversed.

If precession is counted per 360° of orbital angle instead of per radial period, the GR second-order coefficient becomes (3π/8)(6 + e²). The precession law must state which cycle it counts.

The second-order comparison assumes that RG’s a is equal to the mean of the Schwarzschild coordinate radii. For circular orbits this is exact, because the Schwarzschild radius is circumference / 2π, which is what one local light lap measures. For eccentric orbits it is an assumption.

**Mercury.** Inputs from the R.O.M. Mercury section: semi-major axis a = 5.7909050 × 10¹⁰ m, eccentricity e = 0.20563593, orbital period T = 87.9691 days, and Schwarzschild radius of the Sun R\_s = 2953.25 m. Each term in radians per orbit is multiplied by 36525 / 87.9691 orbits per century and by 206264.806 arcseconds per radian.

| Term | Equation | Value (arcsec per century) |
| --- | --- | --- |
| First order, RG and GR | 3π R\_s / (a(1 − e²)) | 42.98078411 |
| Old RG second order | −π R\_s² / (a²(1 − e²)) | −7.3065 × 10⁻⁷ |
| GR second order, per radial period | (3π/8)(18 + e²) X² | +5.1617 × 10⁻⁶ |
| GR second order, per 360° | (3π/8)(6 + e²) X² | +1.7286 × 10⁻⁶ |
| RG − GR, old composition | old minus GR per radial period | −5.8924 × 10⁻⁶ |
| RG − GR, local composition, per radial period | −(3π/8)(18 + e²) X² | −5.1617 × 10⁻⁶ |
| RG − GR, local composition, per 360° | −(3π/8)(6 + e²) X² | −1.7286 × 10⁻⁶ |

In the table, X = R\_s / (a(1 − e²)). All differences are of order 10⁻⁶ arcseconds per century, far below what Solar System data resolve.

**Double Pulsar.** In PSR J0737−3039A/B the GR second-order term is 4.39 × 10⁻⁴ degrees per year. The measured advance is 16.899323(13) degrees per year, so the term is about 34 times the measurement uncertainty ([Kramer et al. 2021](https://arxiv.org/abs/2112.06795)). It is not a decisive test, because the masses are fitted from the advance itself. Removing the term shifts the fitted total R\_s by 3.9 × 10⁻⁵ relative, and the predicted orbital decay by 6.4 × 10⁻⁵ relative. The published ratio of observed to predicted decay is 0.999963(63), so the shift is the size of its uncertainty. The Lense–Thirring contribution, −4.83 × 10⁻⁴ degrees per year, is of the same size and is itself a modelled input.

### Innermost stable circular orbit

The critical-surfaces table of Part I gives the ISCO as Q² = Q\_Y² = 1/2. With Q\_Y = τ, this means τ² = 1/2: the orbiting clock counts 1/√2 ≈ 0.7071 seconds per reference second. Under Closure, Q² = 3β² = 1/2 gives β² = 1/6, κ² = 1/3, and r = 3R\_s. General Relativity places the ISCO at r = 3R\_s, where the circular-orbit clock rate is exactly 1/√2. The local composition reproduces this. The old composition gives τ² = 5/9 there, which contradicts Q\_Y² = 1/2.

At the ISCO, β\_loc = 1/2 exactly: β\_loc² = (1/6) / (2/3) = 1/4.

RG has not derived why the orbit becomes unstable there. The following is a translation of General Relativity into RG symbols, not an RG derivation. In GR the squared ratio of the radial oscillation rate to the orbital rate is:

```latex
\left(\frac{\omega_r}{\omega_\phi}\right)^2 = \tau^2 - \tau_Y^2 = Q_Y^2 - Q^2 = 1 - 6\beta^2
```

It is zero at the ISCO. The near-circular GR precession per radial period is 2π(1/√(Q\_Y² − Q²) − 1), which diverges at the ISCO. The RG law 2πQ² gives π there. Near the ISCO the two theories therefore make strongly different predictions.

### Photon sphere

At κ² = 2/3 and β² = 1/3, the local composition gives τ = 0, Q = 1 and β\_loc = 1. The clock on a light orbit stops, as it must. The old composition gave τ² = 2/9 there: a clock moving at the local speed of light that still counted.

### States inside the photon sphere

Under Closure, τ² = 1 − 3κ²/2. For κ² > 2/3 this is negative, so no circular Closure orbit with a counting clock exists inside the photon sphere.

The Dynamic Event Horizon section of R.O.M. uses the state κ² = 1 with Closure (β² = 1/2). With the old composition it obtains τ = 0, τ\_Y = 1 and a precession of 2π per orbit for e = 0. With the local composition that state has τ² = −1/2 and Q² = 3/2, so the derivation no longer holds. The limit τ\_Y = Q = 1, with a precession of 2π per circular orbit, is now reached at the photon sphere.

The remark after the R.O.M. precession law states that the cross term κ²β² “distinguishes RG from a mere approximation”. With the local composition this term is absent.

### R.O.M. formulas that built τ from the reference β

| Formula | Old form | Form with local composition (circular orbit) |
| --- | --- | --- |
| Global τ (R.O.M. global block; Part I Operational Measurability) | (1 − κ²)(1 − β²) | 1 − κ² − β² |
| Complement τ\_Y | √(3β² − 2β⁴) | Q = √3 β |
| Precession law and precession per phase radian Ω\_φ | (3β² − 2β⁴) / e\_Y² | 3β² / e\_Y² |
| Inversion of τ for β | β = √(3 − √(1 + 8τ²)) / 2 | β² = (1 − τ²) / 3 |
| Balance Point formula and the κ, β, R\_s entries built on it | R\_s = (a/2)(3 − √(1 + 8τ²)) | R\_s = 2a(1 − τ²) / 3 |
| R\_s from the combined shift Z\_sys | t\_d c − t\_d c / (Z\_sys²(1 − (2π t\_d/T)²)) | c t\_d (1 − Z\_sys⁻² − (2π t\_d/T)²) |
| True phase O from τ\_o | inversion through √(β⁴ + 4τ\_o²) | to be rederived |
| Node factors τ\_A, τ\_D and Z\_sys(−ω\_i), Z\_sys(π − ω\_i) | products of old factors | to be rederived with the radial term |
| Dynamic Event Horizon section | τ = 0 at κ² = 1 | no real τ at κ² = 1 |
| GR comparison coefficient | (3π/4)(18 − e²) | (3π/8)(18 + e²) |

The R\_s relation from Z\_sys in the new form follows from the identity τ² = 1 − κ² − β² alone, with τ = 1 / Z\_sys, β = 2π t\_d / T and a = c t\_d. It needs no Closure.

For eccentric orbits the Balance Point identity breaks at second order. At the balance point, R.O.M.’s orbit algebra gives κ\_o = κ, β\_o = β and a radial projection β\_R = βe. The local composition then gives:

```latex
\tau^2(B_a) = 1 - 3\beta^2 - \frac{2\beta^4 e^2}{1 - 2\beta^2}
```

The extra term is β\_R² κ² / κ\_X². It comes from the 1/κ\_X² factor on the radial motion. The measured τ at the balance point is therefore equal to the global τ only for e = 0. This step uses R.O.M.’s reference eccentric algebra, which has not itself been checked against General Relativity beyond first order.

### Gravitational waves

The LIGO analyses use a source β. Near merger κ\_X is far from 1, so whether that β is the reference or the local value changes the result. This has not yet been checked.

## Orbital decay: paused, with its setup recorded

The derivation of binary-pulsar orbital decay is paused. What follows records where it stands.

**Direction of time.** β\_loc is a ratio of a light time to a period. Running the orbit backwards leaves it unchanged, so β\_loc alone cannot select a shrinking orbit over a growing one. A direction needs a process that differs between past and future, and the candidate is the finite light-travel time between the two bodies.

**Proposed mechanism.** At periastron each star’s local clock runs slower by the factor κ\_X, so its local speed is larger than its reference speed by 1/κ\_X. The proposal is that this boost sets the size of the decay, and that running the orbit backwards makes it grow. My assessment is that the boost can set the size and the light delay must set the direction.

Two results from the literature constrain any delay mechanism. Laplace (1805) showed that a plain delayed pull makes orbits unstable unless the pull propagates at a speed of at least 7 × 10⁶ c. Carlip (2000) showed that in General Relativity this aberration is almost exactly cancelled by velocity-dependent terms, and that the cancellation is required by conservation laws and by the quadrupole nature of the radiation. RG would need its own reason for that cancellation. The Energy Symmetry Law and the four balance points are candidates.

**Setup agreed so far.**

1. The orbit is treated untilted. Every effect caused by the observer’s line of sight is removed before the analysis.
2. The one direct operational reading is T₀, the orbital period counted by the reference clock at the start.
3. The later period T₁ is the quantity to predict. It is never an input.
4. Every further input (eccentricity, precession per orbit, variation of the pulsar’s clock) must be anchored to a stated reading. Without an anchor it is a free fitting parameter.
5. From R\_s = cβ³T / π (R.O.M.), T is proportional to β⁻³ at fixed R\_s, so the fractional change per orbit is 1 − T₁/T₀ = (β₀⁻³ − β₁⁻³) / β₀⁻³. For PSR B1913+16 the intrinsic value is 2.398(4) × 10⁻¹² ([Weisberg & Huang 2016](https://arxiv.org/abs/1606.02744)).

The premise still needs a check: R.O.M.’s laws are test-body laws, while PSR B1913+16 is a pair of comparable neutron stars. The published eccentricity and clock-variation amplitude are also defined through the shapes of the timing formula, and the Galactic correction to the decay uses a model of the Galaxy.

## Open questions

1. Why is Closure exact with the two-clock β (local light time over reference period) and not with β\_loc? One hypothesis is that Closure relates readings that cross from the local frame to the reference frame.
2. How does RG derive the instability at the ISCO? At present the ISCO is only identified, by τ² = τ\_Y² = 1/2.
3. For a pair of bodies, is κ in Q one body’s projection or the total? Q² = 3β² uses the total, κ\_tot² = 2β², so the pair shares one Q.
4. Does the precession law for eccentric orbits follow from the local composition at every phase, or only from the circular values at the semi-major axis? This has not been derived.
5. Which cycle does the precession law count: periastron to periastron, or 360° of orbital angle?
6. Which β, reference or local, enters the gravitational-wave relations?
7. What sets the direction and the cancellation in orbital decay?
8. Where is Q\_Y defined? It is used in Part I but I did not find its definition.
9. How should the symbol β\_T be split so that the local phase variables and the Schwarzschild section agree?

## References

- A. Rize, [WILL RG Part I and R.O.M. (GitHub repository AntonRize/WILL)](https://github.com/AntonRize/WILL); R.O.M. quotations are from the current draft.
- M. Kramer et al., [Strong-field gravity tests with the double pulsar](https://arxiv.org/abs/2112.06795), Physical Review X 11, 041050 (2021).
- J. M. Weisberg and Y. Huang, [Relativistic measurements from timing the binary pulsar PSR B1913+16](https://arxiv.org/abs/1606.02744), Astrophysical Journal 829, 55 (2016).
- S. Carlip, [Aberration and the speed of gravity](https://arxiv.org/abs/gr-qc/9909087), Physics Letters A 267, 81 (2000).
- P.-S. Laplace, Traité de mécanique céleste, volume 4 (1805).
