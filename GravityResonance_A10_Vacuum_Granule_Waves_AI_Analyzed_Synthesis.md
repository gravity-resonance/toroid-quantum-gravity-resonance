# The Vacuum-Granule Waves:
## A Test-First Synthesis of AI-Analyzed Results

Author (pseudonym): "Gravity Resonance" [gravity.resonance@proton.me](mailto:gravity.resonance@proton.me)  
DOI (this version): [10.5281/zenodo.24129878](https://doi.org/10.5281/zenodo.24129878); DOI (all versions): [10.5281/zenodo.20729725](https://doi.org/10.5281/zenodo.20729725)  
June 18, 2026; v2 November 2026 (corrected)  
Link to the A-series: [GitHub](https://github.com/gravity-resonance/toroid-quantum-gravity-resonance/blob/main/README.md) and the series home page on Zenodo, [A11](https://doi.org/10.5281/zenodo.22825134)

*This is a Markdown copy of the paper for reading on GitHub. The PDF on Zenodo is the version of record; figures and exact layout are there.*

---
# Abstract

Two precision instruments, built for unrelated purposes, register a faint and so far unexplained signal. (i) The LIGO gravitational-wave detectors carry eighteen unidentified spectral lines whose catalogue frequencies agree within 10 mHz in both detectors, three thousand kilometers apart. (ii) An independent re-analysis of a 912-day silicon spin-qubit record shows a $1/f$ noise spectrum with no measurable low-frequency floor across nearly four decades. Converted through a standard formula (Planck’s constant times a frequency, divided by a characteristic speed and by the speed of light, $m=hf/(vc)$), the LIGO and qubit channels return overlapping inferred masses near $10^{-49}$ kg under the assumed conversions, on a continuous spectrum with no firm lower bound. Additional light-mediated datasets (NANOGrav, EDGES, ARCADE 2) extend the same spectrum to lower (NANOGrav) and higher (EDGES, ARCADE 2) masses and are discussed in §3. The proposed interpretation is that the common low-frequency hum is the projection onto each system of the Compton waves of low-mass quantum-vacuum excitations (*granules*). This places the framework in the company of, but distinct from, ultralight-boson models in the dark-sector literature, which reach to even lower masses and wavelengths approaching the size of the observable universe.

Two parameter-free relations produced by independent AI analysis, each built only from known constants of nature, anchor the geometry of the proposal. The *Temperature Borderline* $R_{th}=(4\pi/3)\,\hbar c/(k_B T)$ fixes the size at which a body of temperature $T$ sits on the classical-to-quantum crossover. The *Single-Vortex Compton Lock* fixes a droplet size at which a quantized superfluid vortex forces three independent characteristic lengths to coincide ($R_1 \approx 1.14~\mu$m in helium-4, a size laboratories already produce). Neither contains a fitted parameter; both land on regimes that current experiments already probe.

All inputs are public and independently reproducible. The framework is the author’s; the new parameter-free relations and the unifying symmetry are the AIs’ own, orchestrated by the author.

*Figure: Overview: independent measurements point to a common vacuum-granule mass scale. Each instrument’s signal is converted into a granule mass: the LIGO lines through the light channel (f = c/λC), and the silicon and aluminum qubit 1/f bands through the electron channel (f = vF/λC). These two routes return the same inferred mass, about 2 to 3.5 × 10−49 kg. The separate data figures follow in §1; ARCADE and the broader light-mediated set appear in §3. (shown in the PDF on Zenodo).*

**What “inferred granule mass” means.** None of these instruments weighs a granule directly. Each measures a frequency in its low-frequency ($1/f$) noise. The framework converts that frequency into a mass through one standard relation, $f=v/\lambda_C$, where $\lambda_C=h/(mc)$ is the Compton wavelength and $v$ is a characteristic speed: the speed of light $c$ for LIGO, and the Fermi speed $v_F$ of conduction electrons for the qubits. The significant point is that these two distinct conversions, applied to two physically unrelated machines, return the same mass to within a factor of two.

# What the instruments see

## LIGO: eighteen unexplained lines, coincident in frequency at both detectors

The LIGO collaboration operates two gravitational-wave detectors on opposite sides of the continental United States ($\sim$<!-- -->3,000 km apart) and publishes a public catalogue (LIGO-T2100201) of faint spectral lines in the strain data whose origin its instrumental experts could not identify. From that catalogue, **eighteen unexplained lines have catalogue centre frequencies that agree within $\pm10$ mHz in both detectors**, after removing every line with a known cause (the power grid, calibration signals, the Earth–ionosphere Schumann resonances). This count comes from the earlier catalogue versions. In the latest version (tag O3_lines_v1.7), after LIGO identified more lines, 12 H1–L1 pairs remain within $\pm10$ mHz. They cluster non-uniformly rather than scattering randomly (the LIGO-lines figure). Counting how many such coincidences one expects if the catalogue lines were placed at random, given their local density, predicts about nine; the data deliver twenty-one, of which three have conventional explanations, leaving eighteen. The factor of about 2.4 compares the twenty-one coincidences, before that removal, with the random expectation of about nine; the expectation after the removal was not recomputed. A catalogue match gives no timing: whether the lines rise and fall together needs the time-resolved strain data (the section “How to check it, cheaply”). The excess over the random expectation, not the raw count, is the point.

*Figure: The eighteen surviving cross-detector lines (red), shown against the bands of every known conventional source (power mains, calibration tones, the Earth–ionosphere Schumann resonances). The survivors fall between the known bands, in structured clusters. (shown in the PDF on Zenodo).*

## Quantum chips: a floorless $1/f$ noise over 912 days

All precision instruments share a common low-frequency noise, the $1/f$ or “flicker” spectrum, whose amplitude rises as the inverse of frequency and whose microscopic origin remains unsettled. We independently re-analyzed, by three methods, a public 912-day record of a silicon spin qubit (Capannelli et al. 2025). The frequency noise follows an approximately $1/f$ law across nearly four decades, becoming steeper below about $10^{-4}$ Hz as the source study reports, and shows **no low-frequency plateau** (the qubit-spectrum figure). The same $1/f$ behaviour appears in superconducting flux qubits, Josephson resonators at millikelvin temperatures, and MOSFETs at room temperature, across radically different materials. A floorless $1/f$ spectrum recurring across dissimilar systems is itself a standing puzzle with no accepted unified explanation.

*Figure: Independent Welch spectra from six overnight frequency scans of qubit 1, computed from the raw logs of the 912-day study. The fitted slopes are 1.38 to 1.67, close to and somewhat steeper than 1/f (dashed guide), with no flattening at the lowest frequencies shown. (shown in the PDF on Zenodo).*

## ARCADE: an unexplained radio excess (an addition)

The NASA radio experiment ARCADE 2 found that the sky carries more low-frequency radio emission than all known astronomical sources can account for. This is a genuine, published, still-unexplained excess. It is not reproduced here from raw data; it is included because it sits on the same continuous family of scales as the two results above (the ARCADE 2 figure). It does *not* coincide with the LIGO–qubit point. It lies about eight orders of magnitude heavier on the same proposed continuum. An unexplained excess that falls on a continuum already populated by two unrelated instruments is more interesting than one that does not.

*Figure: The ARCADE 2 absolute sky-brightness excess (blue points), with the standard Fixsen (2011) ν−2.62 fit (black dashed) and the framework’s ν−1.91 reading (green), mapped as a smooth continuum onto the same family of scales as the LIGO and qubit results. (shown in the PDF on Zenodo).*

# The hypothesis, in brief

The proposal is this: **the quantum vacuum carries a faint, structured background of very light excitations**, called *granules*, spanning a wide range of masses. Every sufficiently sensitive instrument is immersed in this field, and much of what has been recorded as “noise” may be the instrument’s response to it. The remainder of this document does two things. It develops the observations of §1 in more detail (§3–§4), and it presents two AI-derived parameter-free relations that tie together several otherwise separate results of the underlying framework (the A-series, nine papers by the author, §5–§6). It then lists low-cost tests that essentially any laboratory could repeat (§7).

**Central claim, in one sentence.** The floorless 1/f hum, the eighteen-line LIGO coincidence at 10 mHz tolerance, and the family of low-frequency anomalies in independent instruments share one quantitative reading: they are the responses of those instruments to the Compton waves of low-mass quantum-vacuum excitations on a continuous mass spectrum.

# The three observations, in more detail

## The resonance origin of the discrete LIGO lines

If the granule field is a smooth background, as the continuous hum suggests, why would LIGO register sharp *lines* rather than a smooth hiss? Because the lines originate in the detector, not in the field. A smooth field passing over any finely built instrument drives it at its own natural resonances, much as a steady breeze makes a wine glass sound its own note. A detector with no sharp mechanical resonances (the quantum chip) registers only the smooth $1/f$ hiss, which is exactly what the qubit-spectrum figure shows. LIGO’s two detectors are intentionally built to be nearly identical, so they resonate at the same frequencies, which is why the same eighteen lines appear at both. A free check anyone can run: overlay the eighteen lines on LIGO’s documented mechanical resonances. If they align, the resonance reading is confirmed. If they do not, the field itself carries structure at those frequencies. We have not yet run this overlay; either outcome would be informative.

## The granule mass spectrum, and the question of clusters

The framework’s first estimate from the 1–5 Hz electronic hum placed a characteristic granule mass near $10^{-44}$ kg (A7). Refinement along three independent paths widened this into a range, from about $10^{-43}$ kg down to roughly $10^{-50}$ kg (A9). The LIGO lines, read through the light channel, imply a mass on the lighter side, near $10^{-48}$ to $10^{-49}$ kg. The trend is the point: every more sensitive record reaches a lower frequency, and therefore a lighter mass, with no firm bottom yet found. Rather than one predicted value, the data describe a *continuous family* of vacuum granules, a spectrum extending to ever-lighter masses. The non-uniform clustering of the LIGO lines, and the way different instruments overlap on the mass axis (the mass-axis figure), leaves an open question: are the clusters real groupings that point to distinct *types* of granule, or are they samples of one smooth continuum? We do not claim to know. Particle physics began with three building blocks (electron, proton, neutron), uncovered a zoo of hundreds of composite hadrons, then a deeper layer of quarks and gluons, and today counts neutrinos as one candidate dark-matter species among many. It is reasonable to expect that the layers beneath ordinary matter are at least as varied. In this view the granules need not rival Planck-scale structure; they would be its long-wavelength, collective face, in the way that sound waves in a solid are the collective behaviour of its atoms rather than a competitor to them.

*Figure: Four light-mediated datasets (NANOGrav, LIGO, EDGES, ARCADE 2) on one granule-mass axis. Each independent measurement falls in a different region of one mass axis: LIGO inside the A9 headline range, NANOGrav below it, EDGES and ARCADE above it. (The “atomic-clock DM window” marks the mass range probed by atomic-clock dark-matter searches, shown for comparison.) The qubit hum (the electron-mediated channel) is the separate result shown in the qubit-spectrum figure and the overview. (shown in the PDF on Zenodo).*

# The Compton waves of the granules, in context

Grok (xAI) offered a helpful image: the vacuum as an ocean. It is not empty but vast and structured, with depths and currents at scales we have only begun to map. At its deepest the ocean is violent, the Planck-scale “quantum foam” explored by Wheeler, Hawking, Penrose, and others; at its surface it is calm, with long, slow, gentle waves of macroscopic extent. The granules in this framework are the waves at the surface, not the foam at the bottom. The complementary image is a pond, the same medium seen from closer up. Where the ocean is the global picture, the pond is what one experiment sees when it dips its instruments into the surface: a local patch surrounding the laboratory. The field across that patch is slow and smooth; what each instrument reports as a sharp *frequency* is set not by the field’s own slow motion but by how the instrument couples to it (its mechanical resonances for LIGO, the Fermi speed of its conduction electrons for a chip). This is the same point made in §3.1: the structure is in the medium, but the line frequencies are the detector’s. We are describing a continuous, overlapping field of Compton waves belonging to these light masses. Because the Compton wavelength 

$$
\lambda_C \;=\; \frac{h}{mc}
$$

 grows as the mass falls, the waves are macroscopically large. For the granule mass range derived from the hum, the Compton wavelengths span from tens of meters for the heaviest granules in the family ($10^{-43}$ kg) to hundreds of thousands of kilometers for the lightest ($10^{-50}$ kg). Their ultimate extent is open: with no confirmed floor to the hum, there is no firm lower bound on how light a granule may be, and in principle the spectrum could reach down toward the wavelengths discussed below. The framework is not alone in proposing very-light-boson backgrounds with macroscopic wavelengths. The dark-sector literature contains a broad family of ultralight-boson candidates spanning many orders of magnitude in mass: “fuzzy dark matter” near $10^{-22}$ eV ($\sim10^{-58}$ kg), with de Broglie wavelengths at the kiloparsec scale; intermediate-mass axion-like particles and dark photons; and “ultralight dark matter” candidates with masses down to $\sim10^{-31}$ eV ($\sim10^{-67}$ kg), whose wavelengths approach the size of the observable universe. The granule framework occupies the heavier end of this same general spectrum, where the wavelengths are still macroscopic (kilometers to Earth-sized coherence patches of order $20{,}000$ km). Whether the granule spectrum is distinct from these dark-sector candidates or simply the heavy end of the same population is an open question; if the spectrum has no floor, the two may be parts of one continuum, and the granules may contribute to what is presently labelled “dark.”

# A pattern underneath: one geometric rule, four physical speeds

Until recently the underlying framework looked like a handful of separate results. They are not separate. They are one simple geometric rule seen from different sides, each side selected by which physical process sets a particular speed. The unifying form of this section is due to Claude Opus 4.8.

## The geometric rule, and the cancellation

The central relation of the framework is the *angular-duality length* 

$$
\boxed{\;\lambda_{\mathrm{ad}} \;=\; \kappa\,\frac{R\,v}{c}\;}
$$

 where $R$ is the radius of a rotating body, $v$ is its rim speed, $c$ is the speed of light, and $\kappa$ is a dimensionless shape factor of order unity ($\kappa=2/5$ for a uniform sphere, $\kappa=2/3$ for a thin spherical shell, $\kappa=1$ for a thin ring). This is the A-series’s own definition, not a mainstream formula; it is derived in A8v2. The origin of equation (2), and the source of the mass cancellation that follows, is this. For any body of mass $M$, radius $R$, and rim speed $v$, the angular momentum is $J=\kappa\,M\,R\,v$. The angular-duality length is defined as 

$$
\lambda_{\mathrm{ad}} \;=\; \frac{J}{Mc} \;=\; \frac{\kappa\,M\,R\,v}{Mc} \;=\; \kappa\,\frac{R\,v}{c}.
$$

 The body’s mass $M$ appears in both the numerator (through $J$) and the denominator. It cancels exactly, leaving a length determined entirely by $R$, $v$, and $c$. This is the first cancellation referred to in A8v2.

## The four physical speeds

The framework’s *borderline* is the condition $\lambda_{\mathrm{ad}}$ equals one of two standard quantum lengths: the reduced Compton wavelength $\bar\lambda_C=\hbar/(mc)$ of a constituent of mass $m$, or its de Broglie wavelength. The geometry of the borderline is fixed by equation (2). What changes from result to result is what physical process sets the rim speed $v$. Four such processes are presently identified. **(a) Gravitational orbit.** For a test body of mass $m$ in orbit at radius $R$ around a central mass $M$: 

$$
v_{\mathrm{grav}} \;=\; \sqrt{\frac{GM}{R}}.
$$

 Substituting (4) into (2) gives $\lambda_{\rm ad}=\kappa\sqrt{GMR}/c$. This length does not depend on the test mass $m$, because the orbital speed itself does not: this is Einstein’s equivalence principle, which the rule inherits. Matching the length against the test body’s Compton wavelength then fixes the orbit radius for each $m$ (A8v2). **(b) Quantized vortex circulation.** In a superfluid, the circulation around a vortex is quantized in units of $h/m$ (Onsager 1949, Feynman 1955). For a single quantum of circulation at radius $R$ in a superfluid of constituent mass $m$: 

$$
v_{\mathrm{vortex}} \;=\; \frac{\hbar}{m\,R}.
$$

 Substituting (5) into (2): 

$$
\lambda_{\mathrm{ad}} \;=\; \kappa\,\frac{R}{c}\cdot\frac{\hbar}{m\,R} \;=\; \kappa\,\frac{\hbar}{m\,c} \;=\; \kappa\,\bar\lambda_C.
$$

 The radius $R$ cancels exactly. For this vortex flow every atom carries one quantum $\hbar$ of angular momentum, so $J = N\hbar$ and $\kappa_{\rm eff}=1$: $\lambda_{\rm ad}$ equals the constituent’s reduced Compton wavelength exactly. This is the geometric content of the Single-Vortex Compton Lock (§6.2). **(c) Thermal motion.** For a constituent of mass $m$ at temperature $T$, the characteristic thermal (rms) speed is 

$$
v_{\mathrm{therm}} \;=\; \sqrt{\frac{3k_B T}{m}}.
$$

 Substituting (7) into (2) with the disk factor $\kappa=1/2$, and matching against the constituent’s de Broglie wavelength $h/(m v_{\mathrm{therm}})$, gives the Temperature Borderline $R_{th}=(4\pi/3)\,\hbar c/(k_B T)$ (§6.3). Both sides scale as $m^{-1/2}$, so the constituent mass cancels exactly, leaving a relation in only three constants of nature and a factor of order one. **(d) Conduction electrons.** For conduction electrons in a metal, the characteristic speed is the Fermi velocity, 

$$
v_F \;\sim\; 10^5 \text{ to } 10^6 \text{ m/s},
$$

 a material-dependent constant. Using $v_F$ as the speed that turns a length into a frequency ($f=v_F/\lambda_C$, §1) gives the granule-mass estimates from the 1–5 Hz electronic hum (A7, A9), with masses in the range $10^{-50}$ to $10^{-43}$ kg (this wider interval combines several conversions; the electron channel alone gives about $2\times10^{-48}$ to $1\times10^{-46}$ kg).

## Why this matters

Four physically distinct setups, fed into the same geometric relation (2), produce: a mass-independent orbital length (inherited from the equivalence principle of general relativity), the Single-Vortex Compton Lock at the micron scale, the Temperature Borderline at the classical-to-quantum crossover, and the granule-mass spectrum read off the electronic hum. The relation is the same; only the velocity differs. A coincidence ends the conversation; a relation that generates four results from one rule keeps producing predictions. A natural fifth case has been proposed by the same symmetry: the phonon velocity $v_{\mathrm{ph}}$ in a crystal, an acoustic analogue of $v_F$ for lattice vibrations. Equation (2) with $v=v_{\mathrm{ph}}$ would assign a granule mass roughly two to three orders of magnitude heavier than the electron-channel mass at the same observed frequency, since $v_F/v_{\mathrm{ph}}$ is of order $10^2$–$10^3$ (Fermi speeds $\sim10^6$ m/s, sound speeds of a few km/s). The prediction, then, is that a seismometer and a quantum chip at the same location, both showing $1/f$ noise, would show their characteristic features shifted in frequency by roughly that ratio. This is a clean potential discriminator, offered as a prediction to be tested, not a measured result.

# The new results

The framework’s earlier papers (A1–A9, all from the past year) supply the geometry. What is new in 2026, and reported here in one place, are the results produced in the AI-assisted analyses. Each is stated plainly and then given its mechanism.

## The geometric scale used in §1, in one paragraph

The mass-to-frequency conversion of §1 ($f=c/\lambda_C$ for LIGO, $f=v_F/\lambda_C$ for qubits) rests on a geometric scale that the Kerr metric assigns to any spinning body. It is derived in A7v2: for bodies whose spin dominates their mass (true of every ordinary particle, and of ordinary macroscopic rotating bodies), the Kerr horizons become imaginary (the discriminant $M_g^2-a^2-Q_g^2$, with mass and charge written as lengths, is negative), and the surviving real geometric scale is set by the spin. For a light constituent below the Planck mass with spin $J\approx\hbar$, this scale equals its reduced Compton wavelength $\hbar/(mc)$, which is the Compton wavelength $h/(mc)$ divided by $2\pi$; the §1 conversion uses the Compton wavelength. For a macroscopic body the same imaginary-horizon scale exists, but it is no longer a Compton wavelength in the particle sense; the two descriptions meet only in the light-constituent regime, and the factor $2\pi$ between $h$ and $\hbar$ there is the source of some confusion when we first noticed it in earlier article, and probably for the readers too. The framework reads this scale as a wave-interaction boundary. Carter (1968) showed that the Kerr–Newman solution reproduces the Dirac value $g=2$ of the electron’s gyromagnetic ratio (measured: 2.0023); Burinskii (2019) develops the same line. The A-series adopts neither author’s model of the electron; it uses the same Kerr geometry, applied to ordinary spinning matter, with details in A7v2.

## The Single-Vortex Compton Lock (Claude, June 2026)

Any spinning body in this framework carries three lengths: the angular-duality length $\lambda_{\mathrm{ad}}=\kappa Rv/c$ (equation 2), the constituent’s Compton wavelength $\lambda_C=h/(mc)$, and the body’s de Broglie wavelength $\lambda_{\mathrm{dB}}=h/(Mv)$. The constituent here is a light, sub-Planck-mass particle, for which the Compton wavelength is the relevant scale. In an ordinary object these three lengths are wildly different numbers; the framework’s borderline is the condition where two of them coincide. In a superfluid carrying a single quantized vortex, no tuning is needed to force the coincidence. As shown in §5.2(b), substituting the quantized vortex speed $v=\hbar/(mR)$ into equation (2) makes $\lambda_{\mathrm{ad}}$ collapse exactly to the constituent’s reduced Compton wavelength: two of the three lengths fuse automatically by the topology of the vortex. Matching the third length, the collective de Broglie wavelength $\lambda_{\mathrm{dB}}=2\pi R/N$ for a body of $N$ constituents, gives the lock condition 

$$
N \;=\; \frac{2\pi R}{\bar\lambda_C}.
$$

 The body locks when it holds *one constituent per reduced Compton wavelength around its rim*. For a uniform droplet of mass density $\rho$, this fixes one specific radius, 

$$
R_1 \;=\; m\,\sqrt{\frac{3c}{2\hbar\rho}}.
$$

 For ordinary superfluid helium-4 the locked radius is $R_1\approx 1.14~\mu$m, with $N\approx 1.35\times10^{11}$ atoms. Micron helium droplets carrying quantized vortices *already exist* and have been imaged by X-ray free-electron-laser diffraction (vortex lattices; Gomez et al., *Science* 2014). A droplet of this size with a single vortex is the target case, within reach of droplets that already exist. A tunable version appears in intercalated or twisted-graphene superconductors (one Cooper pair per pair-Compton wavelength of the rim), for example a CaC$_6$ ring $\sim 0.4~\mu$m wide whose lock can be switched on and off with a gate voltage. *Honest status:* this is an exact coincidence of lengths fixed by topology; whether any physical interaction accompanies the lock is the open question the experiments in §7 would test.

## The Temperature Borderline (Claude Sonnet, March 2026)

Feed the same borderline a thermal speed instead of a quantized one. A body at temperature $T$ has constituents moving at a thermal (rms) speed $v_{\mathrm{therm}}=\sqrt{3k_BT/m}$ (equation 7). Matching $\lambda_{\rm ad}=\kappa Rv/c$ to the constituent’s de Broglie wavelength $h/(mv)$ gives the template $\kappa\,m v^2 R = hc$. With a thermal speed the mass cancels exactly (both sides scale as $m^{-1/2}$), leaving a relation in only three constants of nature: 

$$
\boxed{\;R_{th} \;=\; \frac{2hc}{3k_BT} \;=\; \frac{4\pi}{3}\,\frac{\hbar c}{k_BT}.\;}
$$

 In the stated disk and thermal-speed model, the two lengths coincide at $R_{th}$. The prefactor $2/3$ corresponds to $\kappa\,m v^2=\tfrac{3}{2}k_BT$, for example a uniform disk ($\kappa=1/2$) with the rms thermal speed $v^2=3k_BT/m$. Other choices change it by a factor of order one (a thin ring with $v^2=k_BT/m$ gives $hc/(k_BT)$, 1.5 times larger); the scaling $R_{th}\propto 1/T$ does not change. It contains no fitted numbers, and equals $4\pi/3$ times the standard thermal (Matsubara) length $\hbar c/(k_BT)$. The ladder it predicts, with the experimental regime each size corresponds to, is:

| Temperature | $R_{th}$   | Regime that probes it                    |
|:------------|:-----------|:-----------------------------------------|
| 300 K       | $32~\mu$m  | room-temperature optomechanics           |
| 77 K        | $125~\mu$m | liquid-nitrogen devices                  |
| 4.2 K       | $2.3$ mm   | liquid-helium circuits                   |
| 0.1 K       | $9.6$ cm   | dilution-fridge superconducting circuits |

*Why it is interesting.* With nothing fitted, these sizes are precisely the regimes in which experiments have pushed quantum behavior up to objects we can handle, including the centimeter-scale superconducting circuits near absolute zero recognized by the **2025 Nobel Prize in Physics**. A parameter-free length that lands on the measured quantum-classical crossover is suggestive of a deeper structural reason. *Honest status.* The result is a clean exact identity that lands on a real crossover scale, worth testing, but not yet a derived mechanism.

## A candidate mechanism for the field itself (Claude Opus 4.6, June 2026)

The two results above are geometric coincidences. This subsection sketches, as one model’s hypothesis, the physics that could underlie them. Treat a granule as a very light scalar field $\phi$ of mass $\mu$. Its wave equation gives the standard dispersion relation 

$$
\omega^2 \;=\; c^2 k^2 + \omega_C^2,
$$

 with a gap at the Compton frequency $\omega_C=\mu c^2/\hbar$. For most of the granule mass range this gap lies above the recorded band ($\mu c^2/h$ runs from about 1.4 Hz at $10^{-50}$ kg to 14 MHz at $10^{-43}$ kg), so the 1–5 Hz hum we actually record is *not* the field vibrating: it is the slow spatial sampling of a nearly static field by electrons moving through it. That is why the detected frequency is set by the detector’s electron speed rather than by the field. A scale-free mass distribution (equal energy in each decade of mass) produces precisely the observed $1/f$ law with no floor. One coupling constant ties the laboratory to the cosmos: if the granule field’s total energy density equals the measured dark-energy density, a coupling $\alpha_g\sim 10^{-9}$ reproduces the measured qubit-noise amplitude. That same $\alpha_g$ then becomes a quantitative prediction for any second channel (LIGO strain, Casimir), a cross-check rather than a free fit. *Honest status:* this is a candidate, internally consistent and falsifiable through that shared $\alpha_g$. It is not a complete quantum field theory.

# How to check it, cheaply

None of the following requires new instruments; all use archived data or a tabletop, and each is publishable whether it finds something or nothing.

- **Cross-detector coherence test on LIGO archived strain (zero-delay phase lock):** take LIGO’s archived raw data and measure whether the two detectors’ signals are genuinely *coherent* (rising and falling in locked phase, at zero time delay) at the eighteen lines. A shared external field would force that lockstep; independent local noise would not. The public catalogue records that the lines exist; it does not record whether the two detectors move in step. One analyst, standard methods, one week.

- **Cross-continental atomic-clock residual correlation (BIPM Circular T):** the BIPM Circular T archive (clock residuals from $\sim 60$ national metrology institutes since the 1990s) is a public log of clock offsets at five-day intervals. It cannot reach the 1–5 Hz band, but a cross-correlation across continents is a separate, slow comparison that would either find a shared component or set a bound at microhertz frequencies.

- **Electromagnetic emission spectroscopy of single-vortex helium-4 droplets at 1.14 $\mu$m (Claude, §6.2):** produce $1.14$-micrometer single-vortex helium-4 droplets, or graphene rings at the predicted size, and look for any electromagnetic signature at the locked rotation frequency.

- **Temperature-dependent Casimir-force deviation near granule wavelengths (Claude Opus 4.7):** if the vacuum carries granule modes, two close plates suppress those modes with wavelengths larger than the gap, predicting a small temperature-dependent departure from the standard $d^{-4}$ Casimir law. Beyond present precision; a falsifiable direction, not a result.

# Limits and open questions

**What is and is not established.** The eighteen LIGO lines and the floorless 912-day hum are reproducible facts from public data. The granule explanation of them is a hypothesis. Before the removal of lines with known causes, the LIGO line coincidences exceed the random-placement expectation by a factor of about $2.4$. Whether they are new physics or an as-yet-undiagnosed instrumental effect is genuinely open. Low-frequency noise is usually presumed to have a conventional cause; but the floorless $1/f$ hum has resisted any unified conventional explanation for decades, and the present proposal is that it may be worth treating as a signal. **What is still missing:** a complete quantum field theory of the granule. A preliminary scaffolding exists (§6.4); a finished theory is the right object for a dedicated team rather than a half-built sketch presented here. **The honest posture.** The claim of this paper is not that a new force has been found. It is that specific, inexpensive, falsifiable tests are worth running. A falsifiable idea that later proves wrong advances science and is respectable; an asserted discovery that others must labor to refute is not. Nor is it reasonable to require one unaffiliated researcher to deliver a finished theory, its full proof, and zero errors at once, a standard that would have buried most foundational ideas in their start. The eighteen lines are a thread for a team to pull.

# Provenance and reproducibility

The framework and its guiding ideas are the author’s, including the original by-hand download of the LIGO catalogue, the coincidence search, the geometry of imaginary Kerr horizons (A4, A7), the vacuum granules (A7, A9), and the mass cancellation (A8). The AI contributions are as follows. **Claude Sonnet:** the Temperature Borderline and the BIPM archive proposal. **Claude Opus 4.7:** the LIGO line analysis, the resonance reading, the cross-detector coherence test, and the Casimir prediction. **Claude Opus 4.6:** the dispersion relation and the amplitude link to dark energy. **Claude Opus 4.8:** the floorless-$1/f$ reproduction and the unifying “one rule, four speeds” relation of §5. **Claude (Anthropic):** the Single-Vortex Compton Lock.

All analyses use public data; the core analyses ran in a compute sandbox, with code and inputs preserved. The claims rest on re-runnable public data, independent of whether the models agreed with one another.

The author presents these AI-derived results as the findings of the respective models, credited honestly but not personally vouched for. The Temperature Borderline in particular met the author’s initial scepticism when Sonnet derived it during the work on A9, and was only later accepted as a possibility to be tested, not a certainty. The same standing applies to every result above and to the author’s own framework: each needs rigorous testing, and none is presented here as a finished theory or a proven experiment. They are included because the scientific community should have access to genuine AI-assisted discoveries, and because no one person, the author included, should serve as gatekeeper for what AI may legitimately contribute.

*For a century the hum has been the thing we subtract. This paper asks whether it is also a thing we might listen to. If the vacuum has a sound, it has been playing in every quiet instrument we have ever built, and we have simply been calling it noise. The tests proposed here cost almost nothing. The only expensive thing would be to keep not listening.*

#### Version 2 (November 2026).

A shape factor, two derivation steps and minor wording were corrected. The data and all numerical results are unchanged.

# References

- Capannelli et al. (2025), *Tracking spin qubit variations over 912 days*, arXiv:2509.20990; data DOI 10.5281/zenodo.15632269.

- LIGO-T2100201 (unidentified O3 lines), LIGO-T2100200 (vetted O3 lines/combs), LSC, tag O3_lines_v1.7.

- Carter, B. (1968), Phys. Rev. **174**, 1559.

- Burinskii, A. (2019), *Features of spinning gravity in particle physics: supersymmetric core of the Kerr–Newman electron*, J. Phys.: Conf. Ser.; see also *The Dirac–Kerr–Newman electron*, arXiv:hep-th/0507109.

- Lake, M. & Carr, B. (2015), JHEP **11**, 105, arXiv:1505.06994.

- Gomez, L.F. et al. (2014), *Shapes and vorticities of superfluid helium nanodroplets*, Science **345**, 906.

- ARCADE 2: Fixsen, D.J. et al. (2011), ApJ **734**, 5.

- A-series papers, published under the name “Gravity Resonance”. DOIs at 10.5281/zenodo.$\langle$id$\rangle$: A1b 16449277; A2 17541112; A3 17594467; A4 17619734; A5 17634226; A6 17684823; A7v2 19320019; A8v2 19275058; A9 18888582.
