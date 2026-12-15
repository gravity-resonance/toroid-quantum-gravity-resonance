# Kerr Geometry and the Angular-Duality Wavelength:
## Mass Cancellation and Borderline Resonance from Nanoparticle to Galaxy
*Updated and Extended (Version 5)*

Author (pseudonym): "Gravity Resonance" [gravity.resonance@proton.me](mailto:gravity.resonance@proton.me)  
DOI (this version): [10.5281/zenodo.24680395](https://doi.org/10.5281/zenodo.24680395); DOI (all versions): [10.5281/zenodo.18006564](https://doi.org/10.5281/zenodo.18006564)  
December 21, 2025 (revised December 2026)  
Link to the A-series: [GitHub](https://github.com/gravity-resonance/toroid-quantum-gravity-resonance/blob/main/README.md) and the series home page on Zenodo, [A11](https://doi.org/10.5281/zenodo.22825134)

*This is a Markdown copy of the paper for reading on GitHub. The PDF on Zenodo is the version of record; figures and exact layout are there.*

---
# Abstract

The Kerr spin length $a = J/(Mc)$, introduced in 1963 as a parameter of rotating spacetimes, is defined here for any system carrying angular momentum, whether collapsed or not. Here we examine what follows when this length is taken seriously for ordinary rotating matter across all scales.

For circular orbital motion, $J = MvR$, so 

$$
a = \frac{vR}{c}.
$$

 The mass cancels exactly. We call this the **Mass Cancellation Theorem**: the angular-duality wavelength $\lambda_{\rm ad} \equiv vR/c$ depends only on geometry and motion, not on the test mass. Every body moving on the same orbit, with the same radius and speed, from a small rotor to a planet, shares this rotational length scale.

In Kerr’s horizon formula, almost any non-collapsed rotating body satisfies $a \gg M_g \equiv GM/c^2$ (stars such as the Sun, with $a \approx 0.2\,M_g$, are exceptions), placing it in the regime where the horizon roots become complex. The magnitude of the imaginary part is $\sqrt{a^2 - M_g^2} \approx a$, and $|r_\pm| = a$ exactly, providing a geometric scale although no horizon forms.

De Broglie’s matter wavelength $\lambda_{\rm dB} = h/(Mv)$ shares the same dimensional structure as $\lambda_{\rm ad}$ but is a distinct quantity, equal only on the exceptional borderline $Jv = hc$. New calculations in this version show that for tungsten nanoparticles (10–200 nm radius) and graphene nanodisks this borderline is reached at laboratory velocities of approximately 0.06–36 m/s (disk approximation). Optically levitated rotors already reach the electron’s value, $\lambda_{\rm ad} \approx 2\times10^{-13}$ m. A test at this self-match, where a rotor’s length equals that of its own electrons, needs no new equipment.

Extending the $a$ parameter to ordinary rotating matter, rather than restricting it to collapsed objects, follows the precedent set by Carter (1968), whose Kerr–Newman treatment of the electron with mass, charge and spin reproduces the Dirac value $g = 2$ (measured: 2.0023), and by Burinskii’s Dirac–Kerr–Newman program placing the electron’s ring structure at the Compton scale. Both treatments operate in the super-extremal regime ($a \gg M_g$) with complex-valued horizon roots. The extension considered here is scope-limited to the $a$ parameter itself; no claim is made about the full higher-multipole structure of the Kerr metric, which by no-hair is specific to black holes.

The present work derives and interprets $\lambda_{\rm ad}$ on its own geometric terms, while keeping the deep dimensional kinship with de Broglie clearly visible.

# Why this note exists

Louis de Broglie proposed in 1924 that matter is wave-like, with wavelength \[1\] 

$$
\lambda_{\rm dB} = \frac{h}{p} = \frac{h}{Mv}.
$$

 In 1963, Roy Kerr found the exact rotating vacuum solution of Einstein’s equations \[2\], characterised by 

$$
a = \frac{J}{Mc}.
$$

 Both $\lambda_{\rm dB}$ and $a$ carry the same dimensional structure: action divided by momentum yields a length. The search for resonance and coupling between the de Broglie wavelength and Kerr rotational features motivated the A-series starting from A3 onward. The two quantities are not equal in general. The present work asks what $a$ implies on its own geometric terms for ordinary rotating matter at every scale. The borderline where they coincide is discussed later.

# From Kerr spin length to angular-duality scale

The Kerr solution introduces 

$$
a = \frac{J}{Mc},
$$

 defined for any system carrying angular momentum, independent of gravitational collapse.

We treat $a$ explicitly as a geometric rotational scale and define 

$$
\lambda_{\rm ad} \equiv \frac{J}{Mc},
$$

 calling it the **angular-duality wavelength**.

# Mass Cancellation Theorem

## Motivation and significance

The significance of the Kerr parameter is not only that it has the dimensions of length. For an extended rotating body, its angular momentum can be written in the form 

$$
J = \kappa MRv,
$$

 where $R$ is a characteristic radius, $v$ is a characteristic rotational speed, and $\kappa$ is a dimensionless factor determined by the distribution of mass within the rotating system. Substitution into the Kerr parameter gives 

$$
a = \frac{J}{Mc} = \frac{\kappa MRv}{Mc} = \kappa\,\frac{Rv}{c}.
$$

 The mass $M$ therefore cancels exactly. Once the characteristic size $R$ and rotational speed $v$ are specified, the Kerr rotational length is independent of the total mass of the rotating system.

Two systems with the same mass-distribution factor $\kappa$, the same radius and the same characteristic rotational speed therefore have the same value of $a$, regardless of how much mass they contain.

The cancellation is an algebraic consequence of the Kerr definition combined with the ordinary relation between angular momentum, mass, size, and rotational speed. It does not, by itself, imply a new interaction or a departure from established physics. In the standard Kerr solution, $a$ is interpreted as the spin parameter of a rotating black hole. The extension considered here treats the same mass-cancelled length as physically meaningful for any rotating system, whether or not it possesses a horizon.

This cancellation echoes a familiar structural feature: mass dropping out of the mathematics, as it does in Einstein’s equivalence principle. The two are physically distinct: the equivalence principle governs how gravity acts on objects, while the present cancellation concerns the definition of a rotational length attached to a body. But they belong to the same algebraic family, in which a physical quantity turns out to be independent of the mass of the body carrying it. This is a feature the framework shares with, rather than borrows from, the equivalence principle.

For comparison, a quantum particle of mass $m$ has the reduced Compton wavelength 

$$
\bar{\lambda}_{C} = \frac{\hbar}{mc}.
$$

 The two quantities arise from very different physical descriptions: $a$ is a rotational length associated with angular momentum in the relativistic description, whereas $\bar{\lambda}_{C}$ is a quantum length associated with the particle mass.

The central question explored in the present framework is whether there are physical conditions under which these apparently different length scales are forced to coincide, and if so, whether any measurable physical response accompanies the coincidence.

## Statement and proofs

**Theorem.** For ordinary orbital motion (with $J = MvR$) the angular-duality wavelength satisfies 

$$
\lambda_{\rm ad} = \frac{vR}{c}
$$

 and is independent of the inertial mass. For rigid-body rotation, the same length appears multiplied by a dimensionless shape factor $\kappa$ (with $\kappa = 1$ for a thin ring, $\kappa = 1/2$ for a uniform disk, $\kappa = 2/5$ for a uniform sphere); the mass still cancels.

#### Proof (orbital).

For a body of mass $M$ in a circular orbit of radius $R$ at tangential velocity $v$, the angular momentum is $J = MvR$. Substitution gives 

$$
\lambda_{\rm ad} = \frac{MvR}{Mc} = \frac{vR}{c}.
$$

 The mass cancels exactly.

#### Proof (rigid spin).

For a body with angular speed $\omega$ and moment of inertia $I = \kappa M R^2$, 

$$
\lambda_{\rm ad} = \frac{I\omega}{Mc} = \frac{\kappa R^2\omega}{c} = \kappa\,\frac{Rv}{c}.
$$

 Again the mass cancels; the only difference from the orbital case is the shape factor $\kappa$.

## Electron and proton (intrinsic spin)

For spin-$\tfrac12$ particles, the quantum-mechanical magnitude of angular momentum is 

$$
|J| = \hbar\sqrt{s(s+1)} = \hbar\sqrt{3}/2.
$$

 As an order-of-magnitude lower bound one may use the commonly cited approximation $J \approx \hbar/2$ (the z-projection): 

$$
\begin{aligned}
\lambda^{(e)}_{\rm ad} &\approx \frac{\hbar/2}{m_e c} \approx 2\times10^{-13}\,\text{m}
\quad\bigl(\text{full magnitude: }3\times10^{-13}\,\text{m}\bigr),\\
\lambda^{(p)}_{\rm ad} &\approx \frac{\hbar/2}{m_p c} \approx 1\times10^{-16}\,\text{m}
\quad\bigl(\text{full magnitude: }2\times10^{-16}\,\text{m}\bigr).
\end{aligned}
$$

 These are illustrative only; a rigorous quantum treatment of the Kerr scale in the particle regime lies outside the present scope and constitutes an open problem in quantum-gravity phenomenology.

#### Electron versus proton: what the precedent covers.

The length coincidence $\lambda_{\rm ad} \approx \bar\lambda_C$ at the Compton scale (up to a factor of order one) holds for both the electron and the proton by the same kinematic identity, and extends across the granule spectrum of A9 if a granule is assigned a specified angular momentum. The stronger structural match, the reproduction of the Dirac value $g = 2$ from the Kerr–Newman geometry, is specific to the electron, as demonstrated by Carter (1968) and developed in detail in Burinskii’s Dirac–Kerr–Newman program. The proton’s anomalous magnetic moment ($g_p \approx 5.58$) reflects its compositeness (three valence quarks bound by gluons) and does not follow the simple Kerr–Newman pattern. The proton therefore participates in the length coincidence but not in the structural identity. The electron is the peer-reviewed precedent that licenses the super-extremal complex-regime treatment; the proton and other spin-carrying particles extend the length coincidence as pattern.

## Precedent in the literature for the elementary-particle case

The structural coincidence $|a| = \bar\lambda_C/2 = \lambda_C/(4\pi)$ for spinning elementary particles (using the spin projection $J=\hbar/2$) has peer-reviewed precedent. Carter \[3\] showed that the Kerr–Newman geometry carrying the electron’s mass, charge, and spin reproduces the Dirac value $g = 2$ of its gyromagnetic ratio (measured: 2.0023). Burinskii’s Dirac–Kerr–Newman electron program \[4\] places the electron’s ring structure at the Compton scale and develops the same correspondence in detail. The A-series derives the universality of the rotational Kerr scale from the macroscopic regime first; the electron case appears as a consistency check with established work, not as a primary claim about particle structure.

## Laboratory rotor

For the 1 g DNA-origami hydrogel ring studied in companion paper A2 ($R = 8$ mm, $v = 0.45$ m/s), treated as a thin ring ($\kappa = 1$): 

$$
\lambda_{\rm ad} = \frac{Rv}{c} = \frac{8\times10^{-3}\times0.45}{3\times10^8} \approx 1.2\times10^{-11}\,\text{m}.
$$

 A2 explores a different resonance condition ($\lambda_{\rm dB} = R_s$) and should be read independently.

## Levitated rotors and a test at the self-match

#### Levitated rotors.

Optically levitated particles spin much faster than motor-driven rotors. A silica nanoparticle about 150 nm across was spun to 5.2 GHz in vacuum by Ahn et al. (2020) \[11\], a rim speed near 2450 m/s. A vaterite sphere 4.4 $\mu$m across rotated stably at 5 MHz in the experiment of Arita, Mazilu and Dholakia (2013) \[12\], a rim speed near 69 m/s. With the sphere factor $\kappa = 2/5$ the two give 

$$
\lambda_{\rm ad} \approx 2.5\times10^{-13}\,\text{m}
\qquad\text{and}\qquad
\lambda_{\rm ad} \approx 2.0\times10^{-13}\,\text{m},
$$

 close to the electron value $\hbar/(2m_e c) = 1.93\times10^{-13}$ m given above. The two bodies differ by a factor of 30 in size and 1000 in spin rate. Only the product $Rv$ sets the length.

#### A test at the self-match.

Such a rotor is made of electrons and nuclei. When its $\lambda_{\rm ad}$ equals that of its own electrons, $1.93\times10^{-13}$ m, the whole body carries the same angular momentum per unit mass as each of its electrons. This is one concrete case of the question raised in the section “Motivation and significance”: a condition under which a rotational length and a Compton-scale length coincide. For a uniform sphere spinning at rate $f$, $\lambda_{\rm ad} = (4\pi/5)\,fR^2/c$. The electron match therefore falls near 4.1 GHz for the 150 nm rotor and near 4.8 MHz for the 4.4 $\mu$m sphere. The proton value, $1.05\times10^{-16}$ m, is reached near 2.2 MHz and 2.6 kHz. Rotation is known to couple to the spins inside a body: Barnett (1915) magnetized iron by rotating it, and Einstein and de Haas (1915) rotated it by magnetizing it \[13, 14\]. Standard physics predicts that this coupling grows smoothly with the spin rate, with no special point at the match frequencies. If the Kerr length marks a resonance, a spin-up record that passes through these frequencies may show a small change there in the spin-up rate, the damping, the heating or the scattered light. The match frequency scales as $1/R^2$, so the particle radius must be known to about 10%. The test needs no new equipment.

#### A magnet at rest.

The aligned electron spins of a magnet already give the body a Kerr length without any rotation: about $1.1\hbar$ per atom in iron, so $\lambda_{\rm ad} = J/(Mc) \approx 4\times10^{-18}$ m. Ahrens and Vinante (2025) inferred this intrinsic angular momentum of a non-spinning levitated magnet from its gyroscopic motion \[9\].

#### A superconducting ring.

A thin superconducting ring gives a further case. Spun at $\Omega_1=\hbar/(2m_eR^2)$, it has $\lambda_{\rm ad}=R^2\Omega_1/c$, equal to the electron value $\hbar/(2m_ec)$, and its London moment carries exactly one flux quantum. Rotating superconducting rings have been measured on this scale: Tate and co-workers (1989) found the flux through a spinning niobium ring to vanish at rotation rates evenly spaced by very nearly $\Omega_1$ \[15\]. This case is developed in A16 \[16\]. Since $\Omega_1$ grows as $1/R^2$, it is 9 Hz for $R = 1$ mm, 92 kHz for 10 $\mu$m and 9 MHz for 1 $\mu$m, rates that levitated rotors reach. A small levitated superconducting ring would pass through many such steps with no bearing. The flux steps need a ring with a hole; a solid sphere has a London moment but no flux quantization.

## Earth and Galaxy

For Earth’s orbital motion about the Sun: 

$$
\lambda^{(\odot)}_{\rm ad} = \frac{v_{\rm orb}R_{\rm orb}}{c} \approx 1.5\times10^7\,\text{m}.
$$

#### Note on the gravitational case.

For gravitational orbital motion, $v = \sqrt{GM_{\rm central}/R}$, so 

$$
\lambda_{\rm ad} = \frac{Rv}{c} = \frac{\sqrt{GM_{\rm central}R}}{c},
$$

 and the mass-independence follows from two sources simultaneously: the algebraic cancellation of the orbiting body’s mass $M$ (this section’s theorem), and the equivalence of inertial and gravitational mass, which makes the orbital velocity $v$ itself independent of the orbiting body’s composition. In this respect the gravitational-orbit case inherits mass-independence from the equivalence principle in addition to the algebraic cancellation. A motor-driven laboratory rotor, by contrast, exhibits the algebraic cancellation alone; there the mass-independence of $\lambda_{\rm ad}$ is purely kinematic. The gravitational case therefore compounds two distinct sources of mass-independence, and the Earth value is reproduced above without invoking any new physics beyond the equivalence principle. For galactic rotation (Milky Way, representative values $v_{\rm gal} \sim 220\,\text{km/s}$, galactic radii in the range 8–15 kpc): 

$$
\lambda^{(\rm Gal)}_{\rm ad} = \frac{v_{\rm gal}R_{\rm gal}}{c} \sim (1.8\text{--}3.4)\times10^{17}\,\text{m} \approx 20\text{--}36\,\text{light-years},
$$

 a macroscopic length attached purely to rotation. The precise value depends on which portion of the galactic disk is sampled; the range is noted without claiming a unique value.

#### Notes on scope.

The quantum/particle estimations are illustrative, left for possible refinement in a dedicated future article or by a specialized team.

#### Interpretation.

The theorem implies that, for any given orbit (the same radius and speed), the angular-duality wavelength $\lambda_{\rm ad}$ is the same for all participants (up to the shape factor $\kappa$ for rigid-body cases).

Consider a pebble resting on a shore: visibly still, its crystalline structure a silent record of eons of geological rotation. The sea wave rolling over it, the seagull turning above, the mountain at the horizon, the asteroid crossing overhead, the spacecraft in orbit, the planet beneath: each participates in different rotations at different scales, yet each shares the same angular-duality wavelength $\lambda_{\rm ad} = \kappa vR/c$ for whatever rotation it belongs to, with contributions from orbital, planetary, and galactic motion overlaid without contradiction.

# Comparison with quantum length scales

Placing $\lambda_{\rm ad}$ alongside familiar quantum lengths: 

$$
\begin{aligned}
\lambda_C &= \frac{h}{Mc} && \text{(Compton)}, \\
\lambda_{\rm dB} &= \frac{h}{Mv} && \text{(de Broglie)}, \\
\lambda_{\rm ad} &= \kappa\,\frac{vR}{c} && \text{(angular duality; }\kappa=1\text{ orbital, }\tfrac{1}{2}\text{ disk, }\tfrac{2}{5}\text{ sphere)}.
\end{aligned}
$$

 The structural similarity between de Broglie’s matter wave $\lambda_{\rm dB} = h/(Mv)$ and the Kerr spin parameter $a = J/(Mc)$ was noticed during the preparation of this paper (A8). Earlier papers in the A-series compared the de Broglie wavelength to the Schwarzschild radius (in A1–A2; Lake and Carr studied the related crossing of the Compton wavelength and the Schwarzschild radius \[10\]) and later to features of the Kerr horizon (in A3–A7) in the search for resonance and coupling conditions. The direct dimensional parallel between the two expressions was not explicitly highlighted until now.

# A borderline relation: when the two scales coincide

$\lambda_{\rm dB}$ and $\lambda_{\rm ad}$ are not equal in general. Forcing equality at a special point, 

$$
\lambda_{\rm dB} = \lambda_{\rm ad} \quad \Rightarrow \quad Jv = hc,
$$

 one obtains a borderline in $(J, v)$ parameter space rather than a universal identity.

This exceptional condition, the matching between the Kerr rotational scale and the de Broglie wavelength, was explored across the A-series and provides a concrete point where the geometric rotational scale can intersect with quantum wave behavior. Using $\lambda_{\rm ad} = \kappa Rv/c$ and $\lambda_{\rm dB} = h/(Mv)$, the borderline velocity is 

$$
v^* = \sqrt{\frac{hc}{\kappa\,mR}}.
$$

 For the nanoparticle table below, we use $\kappa = 1/2$ for graphene nanodisks (the uniform-disk shape factor from $I = (1/2)MR^2$). For tungsten nanospheres, the correct uniform-sphere shape factor is $\kappa = 2/5$ (from $I = (2/5)MR^2$), which would give velocities approximately 12% higher than the tabulated values (multiplied by $\sqrt{5/4} \approx 1.118$). The tungsten entries below retain $\kappa = 1/2$ for tabular consistency and should be understood as carrying a shape-factor uncertainty of order 10%. With $\kappa = 1/2$, the borderline velocity becomes 

$$
\boxed{\,v^* = \sqrt{\frac{2hc}{mR}}\,}\qquad (\kappa = 1/2\text{, disk approximation}).
$$

 Here $v$ is the rim speed, so $h/(Mv)$ is a rotational comparison length, as defined in A12; it is not the translational matter wavelength of the particle’s centre of mass, which can be at rest while the rim moves. The simpler orbital convention ($\kappa = 1$, used in the planetary and galactic examples above) would give $v^* = \sqrt{hc/(mR)}$, smaller by a factor of $\sqrt{2}$.

# Scale estimates and borderline table

The table below evaluates the borderline velocity $v^*$ for tungsten nanoparticles and graphene nanodisks under the disk approximation ($\kappa = 1/2$).

| Material          |  $R$   |      $m$ (kg)       | $v^*$ (m/s) | $\lambda_{\rm eq}$ (m) |
|:------------------|:------:|:-------------------:|:-----------:|:----------------------:|
| Tungsten sphere   | 10 nm  | $8.1\times10^{-20}$ |    22.2     |  $3.7\times10^{-16}$   |
| Tungsten sphere   | 35 nm  | $3.5\times10^{-18}$ |    1.81     |  $1.1\times10^{-16}$   |
| Tungsten sphere   | 100 nm | $8.1\times10^{-17}$ |    0.222    |  $3.7\times10^{-17}$   |
| Tungsten sphere   | 200 nm | $6.5\times10^{-16}$ |    0.056    |  $1.9\times10^{-17}$   |
| Graphene nanodisk | 50 nm  | $6.0\times10^{-21}$ |    36.5     |  $3.0\times10^{-15}$   |
| Graphene nanodisk | 100 nm | $2.4\times10^{-20}$ |    12.9     |  $2.2\times10^{-15}$   |

Borderline velocity $v^*$ at which $\lambda_{\rm dB} = \lambda_{\rm ad}$ for selected nanomaterials, computed with the disk approximation $\kappa = 1/2$ (formula $v^* = \sqrt{2hc/(mR)}$).

In all cases the borderline velocities are laboratory-accessible with existing nanomechanical and optical-trapping techniques.

A levitated rotor separates the two speeds: its spin fixes $J$, and the motion of its centre of mass fixes $v$ in $\lambda_{\rm dB} = h/(Mv)$. For the 150 nm silica rotor of the section “Levitated rotors and a test at the self-match”, spinning at 5.2 GHz, the borderline $Jv = hc$ is met at a centre-of-mass speed of about 0.7 mm/s (silica density 2.2 g/cm$^3$), where both lengths equal $2.5\times10^{-13}$ m.

# Complex Kerr roots as a physical signal

The Kerr horizon radii are 

$$
r_\pm = \frac{GM}{c^2} \pm
  \sqrt{\!\left(\frac{GM}{c^2}\right)^{\!2} - \left(\frac{J}{Mc}\right)^{\!2}}.
$$

 Defining $M_g \equiv GM/c^2$ and $a \equiv J/(Mc)$, this is $r_\pm = M_g \pm \sqrt{M_g^2 - a^2}$.

#### Ordinary matter.

For the examples with $|a| > M_g$, so the discriminant $M_g^2 - a^2$ becomes negative and the square root imaginary: 

$$
\sqrt{M_g^2 - a^2} = i\sqrt{a^2 - M_g^2}.
$$

 The Kerr horizon roots therefore take the complex form 

$$
r_\pm = M_g \pm i\sqrt{a^2 - M_g^2} \approx M_g \pm ia
$$

 in the limit $a \gg M_g$, which is the generic situation for ordinary rotating bodies whose $a$ is many orders of magnitude larger than their gravitational radius $M_g$. This is not an approximation of general relativity; it is its direct algebraic outcome for ordinary rotating matter.

There is no contradiction between “complex roots” and “real geometric scale.” A complex number has real and imaginary components, each of which is itself a real number; the magnitude of the imaginary component is $\sqrt{a^2 - M_g^2} \approx a$, a real number. This real magnitude provides a geometric length attached to the rotating body, a length present in the mathematics whether or not the roots themselves are real.

The classical horizon (a two-dimensional surface at real radius $r_+$) exists only when the discriminant is non-negative, i.e., when $M_g \geq a$. This is the real-root regime of the Kerr formula. For most ordinary rotating matter, the horizon does not close as a classical surface; the Kerr geometry does not disappear, but its scale information is carried by the magnitude of the imaginary component rather than by real-valued roots. The complex-root regime is not the failure of the Kerr solution for ordinary matter but its natural continuation into the geometric domain outside the collapsed limit. The mathematics is unchanged; what changes is the interpretive convention that discards complex-valued solutions as unphysical.

The imaginary unit in Kerr’s solution has a long history. Newman and Janis (1965) obtained the Kerr metric from Schwarzschild’s by a complex shift, and Newman (2002) showed that a charge on such a complex world line acquires spin and the electron’s gyromagnetic ratio, $g = 2$ \[5, 6\]. The size of that complex shift is the Kerr length $a$ itself, the same length that appears as the imaginary part of $r_\pm$ above. In Penrose’s twistor theory complex structures are likewise built into space-time, and a massless particle with spin corresponds to a light ray displaced into the complex \[7, 8\]. This is how complex numbers already work in quantum mechanics: the amplitude is complex, and what is measured, its squared modulus, is real. The A-series likewise compares the real modulus $|r_\pm| = a$ with experiment.

#### Physical content.

The geometry does not disappear when the roots become complex. The Kerr solution retains a real, measurable scale via the magnitude of the imaginary component: 

$$
|\operatorname{Im}\,r_\pm| \simeq a = \lambda_{\rm ad}.
$$

 **Rotation generates a real geometric scale even when no classical horizon exists.** The complex value signals a change of regime in the Kerr formula, not the absence of physics. A material body with the same mass and angular momentum can have a different exterior field (for example a different quadrupole moment), so the Kerr polynomial supplies a comparison scale, not the field of the body itself. Whether the change of regime corresponds to an extended or evanescent structure in real matter is the open question. The masses involved remain positive and ordinary. What changes is not the mass but its geometric regime: rotation dominates gravitational self-compression. This is genuinely not covered by current textbooks; it is an open domain, not a closed one. The interpretive convention that discards complex-valued solutions as unphysical has been overturned repeatedly in the history of physics. Dirac’s negative-energy solutions of the relativistic wave equation appeared unphysical until they predicted the positron, subsequently confirmed by Anderson (1932). Einstein initially dismissed the Friedmann–Lemaitre expanding-universe solutions of his own equations, vindicated by Hubble’s observations (1929). The cosmological constant that Einstein removed as “his greatest blunder” was resurrected as dark energy (Perlmutter, Riess, Schmidt 1998). Black holes themselves were long doubted, from Einstein’s 1939 argument against them into the 1960s, and then confirmed everywhere, from stellar-mass X-ray binaries to supermassive quiescent centers. In all these cases sustained skepticism was not a refutation; only measurement settled the question.

A discriminating counter-case exists: tachyonic imaginary mass, once explored as a candidate for superluminal particles, is now understood as a signal of instability in the underlying field, not a physical particle. The distinction between imaginary quantities that encode instability and those that encode genuinely new physical regimes must be settled empirically. The complex-root Kerr regime proposed here for ordinary rotating matter fits neither the tachyonic-instability pattern nor the standard-real-horizon pattern; its status as a candidate for a new physical regime is a matter for experiment, not convention.

To declare a mathematical result of general relativity “non-physical” because it surpasses current interpretive frameworks is not a scientific position; it is a statement about the limits of the framework, not the limits of nature. Wheeler (geometrodynamics and foam), Hawking (baby universes and radiation from event horizons), Penrose (cosmic censorship framed as an open conjecture), and Thorne (with Morris and Yurtsever, traversable wormholes and time-machine spacetimes as physically serious solutions of general relativity) all insisted that the full solution space of general relativity must be kept open. \[17, 18, 19, 20, 22\] These authors applied black-hole and wormhole metrics to quantum-scale phenomena (Hawking radiation from event horizons, black-hole thermodynamics at the microscopic level, wormhole contributions to quantum amplitudes, quantum foam at the Planck scale), treating rigorous GR solutions as legitimate objects of quantum-scale investigation. The present work does not dispute their program; it applies the same methodological principle: taking a Kerr length seriously for ordinary rotating matter, which is a strictly less exotic move than treating wormholes as physical. Neither Penrose’s cosmic censorship conjecture nor Hawking’s chronology protection conjecture \[21\] has ever been proved as a theorem; they are conjectures introduced to exclude inconvenient solutions, and the exclusion remains a hypothesis. The peer-reviewed precedent that licenses the specific move made here is the Kerr–Newman electron of Carter (1968) and Burinskii, which already sits in the super-extremal complex-horizon regime and is treated as a legitimate physical object at the Compton scale.

The present result is simply that solution, applied without truncation to ordinary rotating matter. A field of genuine research awaits in this unexplored regime.

#### Connection to spacetime foam.

Wheeler introduced “spacetime foam” to describe regimes where classical geometric notions break down. \[17\] Hawking and Penrose showed that rotation and curvature, when dominant, push geometry beyond classical surfaces. The complex Kerr roots for ordinary rotators may point to a similar transition: whether a vacuum-supported structure with scale $J/(Mc)$ exists, without new fields or modifications to Einstein’s equations, is the question this paper raises.

# A cautious note on “dark” phenomenology

As $\lambda_{\rm ad} = \kappa vR/c$ does not depend on mass, large-scale rotation defines a shared geometric scale for all participants in it. A conservative question follows: can ubiquitous rotational structure contribute additional effective stresses in galactic dynamics or cosmic expansion, in the broad category where dark matter and dark energy are currently introduced phenomenologically? No claim is made. The observation is only that rotation supplies a mass-independent length spanning many orders of magnitude, motivating investigation of whether such scales enter effective large-scale descriptions. This remains an open question for future theoretical work.

# Conclusion

The Kerr spin length $a = J/(Mc)$ reduces, for ordinary orbital and rigid-body rotation, to $\lambda_{\rm ad} = \kappa vR/c$, a scale independent of test mass, with shape factor $\kappa$ depending on the body’s moment of inertia ($\kappa = 1$ for orbital and ring, $\tfrac{1}{2}$ for uniform disk, $\tfrac{2}{5}$ for uniform sphere). In Kerr’s horizon formula, ordinary rotators generically enter the complex-root regime; $|\operatorname{Im}\,r_\pm| \simeq a = \lambda_{\rm ad}$, and $|r_\pm| = a$ exactly. Rotation therefore defines a universal geometric length at every scale, from electron spin to galactic motion, without new physics.

De Broglie’s matter wavelength and the angular-duality wavelength share dimensional structure and an exceptional borderline of equality ($Jv = hc$), but are distinct quantities with distinct physical origins. New calculations confirm that for tungsten nanoparticles of 10–200 nm radius, the borderline is reached at velocities of 0.06–22 m/s in the disk approximation of the table (0.06–25 m/s for uniform spheres), accessible with existing nanomechanical tools. Levitated rotors already reach the electron’s value of $\lambda_{\rm ad}$, and the section “Levitated rotors and a test at the self-match” proposes a test at this self-match.

The relationship between de Broglie wavelength and Kerr rotational scales explored across the A-series forms a coherent geometric program, from the de Broglie–Schwarzschild matching of the early papers through the vacuum granule spectrum of A9. Equality holds only on the exceptional borderline discussed above, not as a universal identity. Kepler imagined the universe as a harmony of motions contributing to a greater order. What emerges here is not a single privileged scale but a layered hierarchy of rotational structures: atomic, planetary, stellar, and galactic, all coexisting without contradiction. Each system samples the rotational geometry written by larger motions while imprinting its own.

St. Augustine stood at the sea, watching a child pour water into a small hole in the sand, trying to empty the ocean into it. He understood then that some things are larger than the vessel we bring to them. The vacuum has not yet been emptied into our equations. We have not seen the sub-Planck domain; we did not see the Big Bang itself with the largest telescopes ever built. To assert that everything physically meaningful has already been measured and understood is not scientific humility; it is its inversion. Nature keeps the full solution space; so should we.

#### Version 5 (November 2026).

Wording and references were corrected, and the scope of several statements was made precise. All numbers are unchanged. In December 2026 this version was extended in place: levitated rotors and a test at the self-match were added (the section “Levitated rotors and a test at the self-match”), with a note on the borderline, and the wording follows the later papers of the series. A pointer to the superconducting-ring case of A16 was added. Newman and Janis (1965), Newman (2002) and Penrose’s twistor papers were added as precedents for the complex shift. A comparison with quantum amplitudes, the scaling of $\Omega_1$ for small levitated rings, a magnet at rest as a case of the self-match picture, and Lake and Carr’s Compton–Schwarzschild work were added.

# References

1.  L. de Broglie, “Recherches sur la théorie des quanta” (PhD thesis, Paris, 1924).

2.  R. P. Kerr, “Gravitational field of a spinning mass as an example of algebraically special metrics,” *Phys. Rev. Lett.* **11**, 237 (1963).

3.  B. Carter, “Global structure of the Kerr family of gravitational fields,” *Phys. Rev.* **174**, 1559 (1968).

4.  A. Burinskii, “The Dirac–Kerr–Newman electron,” *Grav. Cosmol.* **14**, 109–122 (2008). arXiv: [hep-th/0507109](https://arxiv.org/abs/hep-th/0507109).

5.  E. T. Newman and A. I. Janis, “Note on the Kerr spinning-particle metric,” *J. Math. Phys.* **6**, 915 (1965). [doi:10.1063/1.1704350](https://doi.org/10.1063/1.1704350)

6.  E. T. Newman, “Classical, geometric origin of magnetic moments, spin-angular momentum, and the Dirac gyromagnetic ratio,” *Phys. Rev. D* **65**, 104005 (2002). [doi:10.1103/PhysRevD.65.104005](https://doi.org/10.1103/PhysRevD.65.104005)

7.  R. Penrose, “Twistor algebra,” *J. Math. Phys.* **8**, 345 (1967). [doi:10.1063/1.1705200](https://doi.org/10.1063/1.1705200)

8.  R. Penrose and M. A. H. MacCallum, “Twistor theory: an approach to the quantisation of fields and space-time,” *Phys. Rep.* **6**, 241 (1973). [doi:10.1016/0370-1573(73)90008-2](https://doi.org/10.1016/0370-1573(73)90008-2)

9.  F. Ahrens and A. Vinante, “Observation of gyroscopic coupling in a non-spinning levitated ferromagnet,” arXiv:[2504.13744](https://arxiv.org/abs/2504.13744) (2025). [doi:10.1103/hdh6-r1gy](https://doi.org/10.1103/hdh6-r1gy)

10. M. J. Lake and B. Carr, “The Compton–Schwarzschild correspondence from extended de Broglie relations,” *J. High Energy Phys.* **2015**(11), 105 (2015). [doi:10.1007/JHEP11(2015)105](https://doi.org/10.1007/JHEP11(2015)105)

11. J. Ahn, Z. Xu, J. Bang et al., “Ultrasensitive torque detection with an optically levitated nanorotor,” *Nature Nanotechnol.* **15**, 89–93 (2020). [doi:10.1038/s41565-019-0605-9](https://doi.org/10.1038/s41565-019-0605-9)

12. Y. Arita, M. Mazilu and K. Dholakia, “Laser-induced rotation and cooling of a trapped microgyroscope in vacuum,” *Nature Commun.* **4**, 2374 (2013). [doi:10.1038/ncomms3374](https://doi.org/10.1038/ncomms3374)

13. S. J. Barnett, “Magnetization by rotation,” *Phys. Rev.* **6**, 239–270 (1915). [doi:10.1103/PhysRev.6.239](https://doi.org/10.1103/PhysRev.6.239)

14. A. Einstein and W. J. de Haas, “Experimenteller Nachweis der Ampèreschen Molekularströme,” *Verh. Dtsch. Phys. Ges.* **17**, 152–170 (1915).

15. J. Tate, B. Cabrera, S. B. Felch and J. T. Anderson, “Precise determination of the Cooper-pair mass,” *Phys. Rev. Lett.* **62**, 845 (1989). [doi:10.1103/PhysRevLett.62.845](https://doi.org/10.1103/PhysRevLett.62.845)

16. Gravity Resonance, *The Compton Slide in Superconducting Rings (A16)*, Zenodo, 2026. DOI:[10.5281/zenodo.24220766](https://doi.org/10.5281/zenodo.24220766).

17. J. A. Wheeler, “On the Nature of Quantum Geometrodynamics,” *Annals of Physics* **2**, 604–614 (1957).

18. R. Penrose, “Gravitational Collapse: The Role of General Relativity,” *Riv. Nuovo Cim.* **1**, 252 (1969).

19. S. W. Hawking and G. F. R. Ellis, *The Large Scale Structure of Space-Time* (Cambridge University Press, 1973).

20. S. W. Hawking, “Black hole explosions?” *Nature* **248**, 30 (1974). [doi:10.1038/248030a0](https://doi.org/10.1038/248030a0)

21. S. W. Hawking, “Chronology protection conjecture,” *Phys. Rev. D* **46**, 603 (1992). [doi:10.1103/PhysRevD.46.603](https://doi.org/10.1103/PhysRevD.46.603)

22. M. S. Morris, K. S. Thorne, and U. Yurtsever, “Wormholes, time machines, and the weak energy condition,” *Phys. Rev. Lett.* **61**, 1446 (1988).

23. Gravity Resonance, *The Quantum Vacuum Granule: Three Complementary Mass Scales from the 1–5 Hz Universal Hum (A9)*, Zenodo, 2026. DOI:[10.5281/zenodo.18888581](https://doi.org/10.5281/zenodo.18888581).  
    Full A-series repository: <https://zenodo.org/records/18888581>
