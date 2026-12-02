# Stability of an Elastic Space with Negative Bulk Modulus: Open-System Growth, Friedmann Expansion and a de Sitter Floor

**Document Metadata**

| | |
|---|---|
| **Store** | public-portfolio |
| **Publication** | Preprint, Zenodo, 2026 |
| **Published** | 2026-07-28 (Zenodo v1); this version 2026-12-02 (Zenodo v5) |
| **DOI / URL** | https://doi.org/10.5281/zenodo.21652255 — concept DOI, cite this one for all versions; this version is 10.5281/zenodo.24763217 |
| **Licence** | CC BY 4.0 |
| **Earlier title** | Versions 1 and 2 were titled "Emergent de Sitter Expansion and Closed Topology from the Cosmic Fabric Model as an Open Thermodynamic System: Resolving the Negative Bulk Modulus Paradox" |
| **Cite as** | T. G. Tenev, C. B. Ward, T. F. Tenev, and M. F. Horstemeyer, "Stability of an elastic space with negative bulk modulus: open-system growth, Friedmann expansion and a de Sitter floor," Zenodo, preprint, 2026, doi: 10.5281/zenodo.21652255. |
| **Converted from** | research-workbench `expanding-cfm/expanding-cfm.md`, commit `16503e7` (v40) — the Markdown from which the deposited PDF was built |

---

**T. G. Tenev[1]\*, C. B. Ward[2], T. F. Tenev[1], M. F. Horstemeyer[2]**

[1] Independent Researcher
[2] School of Engineering, Liberty University, Lynchburg, VA 24515, USA

\* **Corresponding Author:** Tichomir G. Tenev, Ph.D.
Email: ticho@tenev.com | Tel: +1 (650) 704-3401

**Abstract** This paper answers Green's 1838 objection to an elastic space without longitudinal waves, the instability of its negative bulk modulus, by treating space as an open system that persists only through continual replenishment from outside itself.
The Cosmic Fabric Model, in which space is a thin elastic hyperplate in a four-dimensional bulk, needs that answer, since its unobservable fourth dimension requires a vanishing P-wave modulus.
The method combines finite-growth kinematics, a linear exchange law at a phase boundary with a precursor fluid, and one new postulate, the Background Datum.
Under it the fabric's placement in the bulk and its bends lack inertia and obey General Relativity's Hamiltonian and momentum constraints.
Rather than being repaired, the instability drives a steady expansion, while accretion keeps the solid at its natural density.
The interface kinetics set the Friedmann constraint's constant term, an exact de Sitter floor above which matter raises the expansion rate with the local gravitational constant.
In the ideal-reservoir limit the floor's equation of state is exactly $`w = -1`$, with no adjustable parameter.
Without replenishment the thinning fabric would raise the gravitational constant by about $`2\times10^{-10}`$ per year, which planetary ephemerides exclude by more than three orders of magnitude.
The same data bound any shortfall of replenishment below about $`4\times10^{-4}`$.
The fabric's embedding in flat four-dimensional space requires a curvature parameter $`\Omega_k \leq 0`$.
For engineering mechanics, the result shows how replenishment across a phase boundary holds a negative-stiffness solid at a fixed material state without stiff surroundings.

**Keywords** Cosmic Fabric Model; negative bulk modulus; open-system thermodynamics; finite-growth mechanics; Friedmann constraint; dark energy

## 1. Introduction

The Cosmic Fabric Model (CFM) [1] describes gravity with continuum mechanics by postulating that physical space behaves as an elastic material.
The model treats the physical universe as the mid-hypersurface of a four-dimensional (4D) hyperplate that is broad in the three ordinary spatial dimensions but thin along a fourth transverse spatial dimension [1].
The original formulation and its 2019 extension [2] established a correspondence between General Relativity and solid mechanics for the scalar curvature of space and for the field of one spherical body.

The elastodynamic approach to spacetime developed here builds on prior work connecting gravitation to vacuum elasticity, thermodynamics, and condensed-matter physics.
Sakharov [3] proposed that General Relativity could emerge from the elasticity of the vacuum driven by quantum fluctuations.
Jacobson [4] later derived Einstein's field equations as a thermodynamic equation of state.
Condensed-matter analogs such as the superfluid-helium models of Volovik [5], the World Crystal hypothesis of Kleinert [6], and recent quantized elastic-medium frameworks of Izabel [7] have mapped Lorentz invariance and gravity to lattice and fluid dynamics.

Advancing the CFM requires moving from a mathematical correspondence to an open-system thermodynamic framework to resolve a physical paradox.
For the hyperplate to reproduce the geometry of physical space and to keep its 4D thickness unobservable at the macroscopic scale, the fabric must have no stiffness against compression waves.
This requirement dictates a vanishing P-wave modulus, $`M = 0`$, corresponding to a Poisson ratio of exactly unity, $`\nu=1`$ [1].
The fabric's volume is then anti-restoring, with a negative bulk modulus, $`K_0 < 0`$, as the paragraphs below show.

In the original work, we cited synthetic, complex fibrous structures, such as compressive dilatant and stretch-densifying materials, to show that such a Poisson ratio is feasible [1].
Each such material attains this Poisson ratio under one sign of volumetric loading only, the dilatant class in compression and the stretch-densifying class in extension.
An isotropic vacuum that sustains general, three-dimensional gravitational strain requires a different physical foundation.

The requirement that $`M = 0`$ poses a thermodynamic problem.
The fabric bears the shear load and its shear modulus sets the speed of its transverse waves, so the shear modulus must be positive, $`\mu > 0`$.
Because the bulk modulus is $`K = M - \frac{4}{3}\mu`$, setting $`M = 0`$ forces the intrinsic bulk modulus of the vacuum to be negative, $`K_0 < 0`$.
In the continuum mechanics of closed systems, a negative bulk modulus signals a thermodynamic instability, an unbounded volumetric expansion or implosion under a hydrostatic perturbation.
Resolving it without geometric constraints that would break the correspondence with General Relativity requires an updated physical framework.

The condition and its difficulty predate the CFM.
In the elastic theories of light, Green [8] required the longitudinal wave of the aether to be infinitely fast, because a medium in which that wave vanished would be unstable.
Kelvin [9] defended the opposite choice in 1888, setting the P-wave modulus to zero so that $`K = -\tfrac{4}{3}\mu`$, and he called the resulting equilibrium labile.
He held it stable with a rigid containing vessel and with restoring forces of third order in the strain, and Section 2.2 shows that neither means is available to a fabric that constitutes space.
Hehl and Kiefer [10] have since found Lamé constants that satisfy the same condition in General Relativity's DeWitt metric, interpreted as an elasticity tensor.
A recent survey of material theories of space [11] lists Green's objection among the requirements that a modern construction must answer.

We address this paradox, and with it Green's objection, by treating the hyperplate, whose mid-hypersurface is three-dimensional (3D) space, as an open thermodynamic system rather than a closed equilibrium system.
A continuous solid-liquid phase boundary with the surrounding 4D precursor fluid maintains it.
Instead of viewing the negative bulk modulus as a defect, we treat it as the intrinsic state of the fabric.
The fabric is then an energetic solid, a material whose unstrained configuration is not an energy minimum with respect to volumetric deformation.
Ongoing solidification replenishes the fabric from the precursor fluid, so the material state stays fixed while the volume grows.
The fabric is therefore not self-sustaining, since in isolation it would thin as it grows, and it persists at a fixed state only through continual exchange with a reservoir that lies outside physical space.
The rate of growth obeys the Friedmann constraint of General Relativity, the equation that sets the square of the expansion rate by the density of the universe's content.
The constraint's energy of motion, its term in the square of the expansion rate, is negative for a change of volume, as the bulk modulus is.
The phase transition sets the constraint's constant term, which plays the role of the cosmological constant.
That term is the square of the floor rate $`H_{\text{dS}}`$, the steady rate at which the fabric grows without matter.
By resolving this paradox, we establish a continuum basis for the universe's accelerated expansion.

This work makes three contributions.
First, an open system resolves the negative bulk modulus paradox without repairing the instability.
Green's objection is therefore accepted rather than evaded, since the instability remains and the open system makes it drive the growth while the Friedmann constraint sets its rate.
Accretion keeps the fabric at its natural density, and the interface kinetics set the constant term of the expansion's Friedmann constraint, an exact de Sitter floor set by material constants, as Section 3 states.
Given the Background Datum postulate, and with the constant term belonging to the fabric, Sections 2.2 and 7.2 show the open system to be necessary by exhausting the elastic and closed-system alternatives.
The measured constancy of the gravitational constant, which Equation 5 ties to the fabric's stiffness, confirms that necessity, since it excludes a fabric without replenishment by more than three orders of magnitude.

Second, the Background Datum postulate separates the fabric's configuration in the bulk, which holds energy but no momentum density, from the deviations that move within the fabric, to which inertia is confined.
General Relativity's constraints, not the fabric's elasticity, then govern the uniform expansion and every bend of the fabric's shape, and the expansion obeys the Friedmann constraint with the gravitational constant of local gravity.
Inertia does not apply to the fabric's motion in the bulk, namely the motion of its placement and of its bends normal to itself.
Observation requires this, since an inertial bend would make a moving body's inertia exceed its gravitational mass, as Section 5.2 shows.
Within the fabric, only the curl-free part of the material's motion, which moves in step with the bends, lacks inertia.
A fabric that holds matter cannot avoid curl-free slip, a motion of its material tangent to itself relative to the reservoir.
Because the reservoir exchanges momentum only with motion that has inertia, that slip exerts no lateral force that would reveal the fabric's rest frame.

Third, the total energy of the fabric and its reservoir is conserved, since every flow of energy in the growth crosses the open boundary between them.
The replenishment that holds the floor fixed makes the framework a mechanistic realization of the cosmological constant, as Section 7.3 shows.

The framework rests on a short list of assumptions, of which three are postulates inherited from the original formulation [1].
The fabric is an elastic thin hyperplate, whose correspondence with General Relativity requires $`M = 0`$ and which sets the vanishing coupling $`\alpha = 0`$ and the stiffness contrast across the thickness.
Under the inclusion postulate, matter-energy fields are inclusions that prescribe volumetric strain, and under the lapse-rate postulate the lapse rate of proper time follows the shear-wave speed.
The present paper adds one postulate, the Background Datum of Section 3.2, which gives the fabric's configuration in the bulk an energy but no momentum density and makes its motion obey General Relativity's Hamiltonian and momentum constraints.
These are the four of Einstein's field equations that contain no second time derivative, and they relate the geometry, rate of strain and content of space at each instant.
Two further assumptions are stated where they enter.
The reservoir is ideal and static, of unbounded capacity and fixed state and with no flow of its own.
The interface exchanges material in both directions, by attachment and detachment, with no threshold between them.
Its net flux is then the near-equilibrium residual of two gross rates, linear in the driving potential by the flux–force law of Onsager [12], as Section 3.1 states.
The exchange's blindness to the static dilatation of inclusions is derived rather than assumed.
The constraints hold the field of a static mass, and the exchange re-lays the fabric's natural configuration, its stress-free grown state, to match it within one relaxation time.
After that the field neither drives growth nor relaxes, as Section 6.1 shows.
Beyond these postulates and assumptions, the exclusion of alternatives forces every other step of the argument.

The framework's principal prediction concerns the equation of state of the expansion's constant term.
In the standard model each component of the content has an equation of state $`w = p/(\rho c^2)`$, the ratio of its pressure to its energy density, which sets how its density changes as the universe expands.
Matter has $`w = 0`$ and dilutes with the volume, radiation has $`w = 1/3`$, and the cosmological constant $`\Lambda`$ has $`w = -1`$, so its density does not dilute at all.
The dark-energy component of a fit to the expansion history is characterized by its $`w`$.
Whether that value is exactly $`-1`$ or departs from it and evolves decides whether the component is $`\Lambda`$ or a dynamical field.
The floor gives $`w = -1`$ exactly in the ideal-reservoir limit, with no adjustable parameter.
Section 9.3 collects the framework's three falsifiability commitments.
The derivations are worked on a closed hyperspherical shell, the geometry that growth from a finite seed favors.
Closure is a choice rather than a result, and none of the results above depends on it, as Section 4.1 states.
Embedding in flat four-dimensional space, which the original formulation [1] assumes, nevertheless excludes a fabric of uniform negative curvature, as Section 4.1 shows.

The paper presents its results before their grounds.
Sections 2 and 3 state the results, from the paradox of the negative bulk modulus to the open-system resolution, with the equations and the postulate that each step requires.
Section 4 sets out the working geometry.
Sections 5 to 8 then give the derivations and grounds behind those results for the fabric, the interface, the reservoir and the shell in turn.
Section 9 compares the framework with observation and the standard cosmological model.
Section 10 discusses its limitations and open problems before concluding, and two appendices give the longer derivations.

## 2. The Negative Bulk Modulus Paradox

### 2.1 Elastic Constraints

Before evaluating the thermodynamic mechanisms required to resolve the fabric's instability, we state the constraints on its elastic moduli.
We model the cosmic hyperplate as a thin layer of a transversely isotropic 4D continuum.
To map its macroscopic deformation, we use a generalized Voigt notation in which the index $`4`$ denotes the transverse direction along the thin dimension $`L`$.
The 4D symmetric strain vector $`[\varepsilon]`$ is ordered as follows, and the 4D material stiffness tensor $`[C]`$ is characterized by independent elastic parameters:

$$
\begin{split}
[\varepsilon] &= [\varepsilon_{11}, \varepsilon_{22}, \varepsilon_{33}, \varepsilon_{44}, 2\varepsilon_{23}, 2\varepsilon_{13}, 2\varepsilon_{12}, 2\varepsilon_{14}, 2\varepsilon_{24}, 2\varepsilon_{34}]^T \\
[C] &=
\begin{bmatrix} \lambda+2\mu & \lambda & \lambda & \alpha & 0 & 0 & 0 & 0 & 0 & 0 \\
\lambda & \lambda+2\mu & \lambda & \alpha & 0 & 0 & 0 & 0 & 0 & 0 \\
\lambda & \lambda & \lambda+2\mu & \alpha & 0 & 0 & 0 & 0 & 0 & 0 \\
\alpha & \alpha & \alpha & \gamma & 0 & 0 & 0 & 0 & 0 & 0 \\
0 & 0 & 0 & 0 & \mu & 0 & 0 & 0 & 0 & 0 \\
0 & 0 & 0 & 0 & 0 & \mu & 0 & 0 & 0 & 0 \\
0 & 0 & 0 & 0 & 0 & 0 & \mu & 0 & 0 & 0 \\
0 & 0 & 0 & 0 & 0 & 0 & 0 & \beta & 0 & 0 \\
0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & \beta & 0 \\
0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & \beta \\
\end{bmatrix} \quad (1)
\end{split}
$$

In this matrix, $`\gamma`$ represents the transverse normal stiffness, and $`\beta`$ denotes the out-of-plane transverse shear moduli.
In this transversely isotropic context, the P-wave modulus is $`M = \lambda + 2\mu`$, the Poisson ratio is $`\nu = \frac{\lambda}{2(\lambda + \mu)}`$, and the bulk modulus is $`K = M - \frac{4}{3}\mu`$.
To suppress longitudinal pressure waves and preserve the invisibility of the fourth dimension under bending, the P-wave modulus must vanish, $`M = 0`$, which implies a Poisson ratio of exactly unity:

$$
\begin{split}
M = \lambda + 2\mu = 0, \quad \nu = \frac{\lambda}{2(\lambda+\mu)} = 1 \quad (2)
\end{split}
$$

The total volumetric strain $`\varepsilon`$ is the local trace of the 3D spatial strain tensor [1]:

$$
\begin{split}
\varepsilon = \varepsilon_{11} + \varepsilon_{22} + \varepsilon_{33} \quad (3)
\end{split}
$$

Throughout this work, we distinguish two independent regimes of volumetric deformation.
The first is the static, localized expansive strain, $`\varepsilon_{\text{loc}}`$, that local matter inclusions induce, as in the original formulation [1].
The second is the homogeneous, global dilation driven by cosmic expansion.
For the global mode, we adopt in Section 3.1 the multiplicative kinematics of finite-growth mechanics [13, 14, 15].
They resolve the cosmic dilation into a stress-free growth Jacobian, $`J_g`$, tracking the volume created by accretion, and a small residual elastic dilation, $`\varepsilon_{\text{res}}`$, that alone generates stress.
Throughout, $`\varepsilon_{\text{res}}`$ denotes the instantaneous value of this residual dilation, a dynamical variable.
Its steady-state value without matter, under the balance of Section 3.2, is written $`\varepsilon_{\text{res}}^\ast`$ and is a constitutive constant of the interface.
The inclusion strain $`\varepsilon_{\text{loc}}`$ follows from the local spatial metric [1].
This local dilation weakens the reference shear modulus $`\mu_0`$:

$$
\begin{split}
\mu = (1+\varepsilon_{\text{loc}})^{-3}\mu_{0} \quad (4)
\end{split}
$$

This relationship belongs to the elastic description that corresponds to General Relativity for the scalar curvature of space and for the field of one spherical body [1, 2].
The vacuum values of the 3D moduli, namely Young's modulus $`Y_0`$, the shear modulus $`\mu_0`$ and the bulk modulus $`K_0`$, are defined as:

$$
\begin{split}
Y_0 = \frac{3c^4}{\pi G L^2}, \quad \mu_0 = \frac{3c^4}{4\pi G L^2}, \quad K_0 = -\frac{c^4}{\pi G L^2} \quad (5)
\end{split}
$$

Because $`M = 0`$ sets the relation between the moduli, the vacuum is intrinsically unstable:

$$
\begin{split}
K_0 = -\frac{4}{3}\mu_0 < 0 \quad (6)
\end{split}
$$

The first postulate of the original formulation [1] makes each three-dimensional hypersurface of the fabric an isotropic elastic body obeying Hooke's law in its own strains.
In the notation of Equation 1, that postulate sets the cross-dimensional coupling parameter $`\alpha`$ to zero:

$$
\begin{split}
\alpha = 0 \quad (7)
\end{split}
$$

The condition is therefore inherited, and the invisibility of the fourth dimension under volumetric deformation requires it.
Any non-zero $`\alpha`$ would couple uniform 3D dilation to a change in the hyperplate's transverse thickness and so render the fourth dimension mechanically observable from within the continuum.
It would likewise permit transverse disturbances to drive observable 3D dilation.
Transversely isotropic materials with $`\alpha \neq 0`$ are mechanically admissible and stable whenever the stiffness matrix is positive definite.
Neither stability nor symmetry therefore forces the vanishing coupling, which is instead a defining material property of the cosmic fabric.
With $`\alpha = 0`$, moreover, the in-plane block of Equation 1 reduces exactly to isotropic three-dimensional elasticity, so the isotropic definitions of $`\nu`$ and $`K`$ used above apply without correction.

Furthermore, we require that the 4D transverse stiffness and interdimensional shear dominate the 3D intrinsic shear stiffness, $`\gamma \gg \mu_0 > 0`$ and $`\beta \gg \mu_0 > 0`$.
The requirement is the four-dimensional form of the Kirchhoff–Love assumption of the original formulation [1] that material normals stay normal through bending.
These parameters remain finite but are treated as asymptotically large, a shielding of the fourth dimension rather than an empirical tuning.
The stiffness contrast enforces a thin-plate limit that suppresses the 4D mechanical degrees of freedom, so transverse perturbations cannot draw energy out of the 3D continuum, and Lorentz covariance within the fabric is preserved.
Because the ratios $`\gamma/\mu_0`$ and $`\beta/\mu_0`$ are decoupled from spatial length scales, their large magnitude does not perturb the weak-field correspondence with General Relativity.

Throughout this paper, $`\mu`$ and $`\nu`$ denote the shear modulus and the Poisson ratio, and $`\lambda`$ denotes the Lamé constant of Equation 1.
The calligraphic $`\mathcal{K}`$, introduced in Section 3.1, denotes the kinetic mobility of the phase interface and is distinct from the bulk modulus $`K`$.
The rate of strain $`K_{ij}`$ of Section 3.2 follows General Relativity's notation for the extrinsic curvature and is distinct from both.
Appendix B writes the shell's extrinsic curvature in the bulk as $`b_{ij}`$.
The coefficient $`\lambda_K`$ of the squared trace of the rate of strain, introduced in Section 5.2, is distinct from the Lamé constant.
The symbol $`w = p/(\rho c^2)`$ denotes the equation of state of a component, defined in Section 1, and in particular that of the expansion's constant term.
The symbol $`h`$ denotes the shell's normal displacement in Sections 4.2 and 8.2 and in Appendix B. Its ratio to the shell's radius, $`\Xi = h/R`$, is the fractional amplitude of a bend.
Finally, the operator $`\delta`$ applied to a quantity, as in $`\delta\varepsilon_{\text{res}}`$ or $`\delta K_{ij}`$, denotes a small perturbation of that quantity.

### 2.2 The Limits of Elasticity

Elasticity alone cannot resolve the $`K_0 < 0`$ instability while maintaining the $`M=0`$ condition.
Any static geometric boundary constraints or competing elastic restoring forces would alter the effective moduli, violating the $`\nu=1`$ requirement and breaking the model's correspondence with General Relativity.
Therefore, provided that the material constants do not drift and that the constant term belongs to the fabric, a resolution requires an open system.

That necessity rests first on premises that are not adjustable modeling choices.
The CFM's defining requirements are inherited from the original formulation [1].
They are the invisibility of the fourth dimension at the continuum scale and the correspondence with General Relativity for the scalar curvature of space and the field of one body.
Invisibility requires the cross-dimensional coupling to vanish under uniform scaling (Equation 7) and the P-wave modulus to vanish under bending (Equation 2), since only then does the bending energy depend on the intrinsic curvature alone [1].
With the positive shear modulus that Section 1 requires, the negative bulk modulus then follows algebraically (Equation 6).
Relaxing any of these requirements therefore compromises the model's premises rather than adjusting a parameter.

Given these premises, elasticity cannot arrest the instability, and we show this by exhausting the known stabilization mechanisms.
First, constraint stabilization is unavailable.
Lakes and Drugan [16] argued that a stiff surrounding structure can stabilize a negative-stiffness phase.
The only stiff structure in the model is the transverse one, with moduli $`\gamma`$ and $`\beta`$, which the invisibility condition $`\alpha = 0`$ decouples from 3D dilation.
Conversely, any cross-coupling strong enough to stabilize would render the thickness response observable and shift the effective in-plane moduli away from $`\nu = 1`$, so the transverse structure either leaves the dilation unstabilized or violates a defining requirement.
Second, strain-gradient and nonlocal regularizations [17] stabilize only finite-wavelength perturbations, and the homogeneous dilational mode has no gradients and is untouched.
Third, nonlinear stiffening of $`K(\varepsilon)`$ would arrest the instability at a static post-buckled equilibrium whose moduli no longer satisfy $`\nu = 1`$, contradicting both the correspondence with General Relativity and the observed ongoing expansion.
Kelvin [9] held the labile aether stable by the first and third of these means, a rigid containing vessel and restoring forces of third order in the strain.
Fourth, inertia does not arrest the dilation, since an inertial term would set only the time scale of the runaway and would supply no restoring force.
Moreover, the Background Datum postulate stated in Section 3.2 gives the fabric's collective motion no inertia against the bulk.
The postulate's constraint, whose geometric energy of motion ties the rate to the content's energy, restores nothing either.
Under that constraint alone the fabric would thin as it grows, and its moduli would drift with its energy density by order one per e-fold.
The constraint would also admit no steady growth without a constant term.

The conclusion also rests on two further premises.
The material constants must not drift, since Equation 5 ties the gravitational constant to the shear modulus.
The constant term must also belong to the fabric rather than enter as an external cosmological constant, since this paper sets out to obtain it from the interface's kinetics.
Under them the fabric must be an open system: some mechanism outside it must replenish it and supply that constant term, and that mechanism's dissipation sets the residual strain.

## 3. The Open-System Resolution

### 3.1 Open-System Accretion and Phase Transition Kinetics

To resolve the instability established in Section 2.1, we treat the fabric as an open system and introduce an accretion model.
The 4D embedding space functions as a fluid reservoir, while the physical 3D universe is an embedded solid-state hyperplate (Figure 1).
As the hyperplate expands in three dimensions, its negative bulk modulus offers no resistance to the dilation, which lowers the density of the fabric.
This expansion draws the surrounding 4D fluid across the interface at the fabric's two faces, where it solidifies into the lower-energy 3D crystalline state.
Because this liquid-to-solid transformation expands rather than contracts, we call it *expansive solidification*.
Water, which expands by roughly 9% on freezing, shows that solidification need not contract, although its expansion arises from directional bonding rather than from an anti-restoring bulk modulus.

Rather than depositing as distinct outer layers that would thicken the hyperplate into a solid 4D ball, the 4D precursor fluid is drawn interstitially into the expanding 3D lattice.
This interstitial accretion continuously generates new 3D volume while maintaining the local rest-mass density of the fabric, $`\rho_0`$.
The transverse 4D thickness of the shell remains constant, and that constancy is a balance that the two-way exchange stated below maintains, not a given.
Attachment and detachment proceed at both faces of the hyperplate, and the two channels of the solid, in the plane and along the fourth axis, respond oppositely to a departure from the natural density and thickness.
In the plane, the anti-restoring bulk modulus, $`K_0 < 0`$, lowers the free energy of the solid as it dilates, so attachment runs ahead of detachment and the net flow creates three-dimensional volume.
Along the fourth axis, the positive transverse stiffness $`\gamma`$ raises the energy of any material that attaches beyond the natural thickness, so detachment runs ahead of attachment there until the excess is gone.
A site thinned by detachment draws attachment for the same reason.
The thickness is therefore the fixed point of the transverse exchange, and the three-dimensional volume is the drift of the in-plane exchange.
Because $`\alpha = 0`$ neither channel responds to the other: a dilation of the plate does not thin it, and re-laid material joins at the thickness of its neighbors.
A departure of the thickness relaxes on the time scale of the gross turnover.
That time is far shorter than the growth time, because growth is the small biased difference of the two directional fluxes.

![Cross-section of the hypershell within the static 4D precursor-fluid reservoir, with an inset magnifying attachment and detachment at its two faces.](https://figures.tgtenev.com/tenev2026-emergent-de-sitter/fig01-hypershell-exchange.svg)

**Figure 1.** *Cross-section of the hypershell, the closed three-dimensional fabric, within the static reservoir of four-dimensional precursor fluid.
The closed shape is the working geometry of Section 4, and the exchange at the faces does not depend on it.
The same fluid fills the concave side, and the center of expansion lies in the bulk, off the fabric.
The shell moves outward at the speed $`\dot R = HR`$ while its volume grows at the specific rate $`3H`$, and its motion displaces no fluid.
The inset magnifies both faces, where attachment and detachment proceed at a gross rate far above the net accretion, the small excess of attachment at the outer face over detachment at the inner face.
New material, drawn as open circles, joins the lattice interstitially, so the density stays at $`\rho_0`$ and the thickness at $`L`$.
The interface kinetics act as a bulk viscosity $`\zeta`$ whose stress balances that of the residual strain, while the Friedmann constraint sets the rate.*

We describe the mass accretion rate per unit current volume, $`\dot{\rho}_{\text{acc}}`$, driven by the difference in specific free energy between the two phases, $`\Delta \Phi = \Phi_{\text{fluid}} - \Phi_{\text{solid}}`$:

$$
\begin{split}
\dot\rho_{\text{acc}} = \mathcal{K} \Delta \Phi \quad (8)
\end{split}
$$

where $`\mathcal{K}`$ is the kinetic mobility.
The driving potential $`\Delta \Phi`$ is the transformation driving force of single-component phase-change thermodynamics, which solidification theory commonly expresses as a chemical-potential difference and which we take per unit mass.
The mobility $`\mathcal{K}`$ is the coefficient of a flux–force law, not a state variable of the material.

Physically, Equation 8 is a near-equilibrium reduction of a two-way exchange, the attachment of precursor fluid to the lattice and the detachment of solid back into the fluid.
The driving potential $`\Delta\Phi`$ sets the ratio of the two rates, which equals one at equilibrium.
When $`\Delta\Phi`$ is small the net rate is linear in it and proportional to the gross rate at which either process runs.
Onsager [12] showed this for a reaction whose forward and reverse transitions balance at equilibrium.
A linear relation between a flux and its driving force is the simplest kinetic law of irreversible thermodynamics, which Abeyaratne and Knowles [18] set out for moving phase boundaries.
Its coefficient, here $`\mathcal{K}`$, is of Onsager type and cannot be negative, as the dissipation derived below confirms.
The reduction has been derived explicitly for crystal growth.
In the stochastic-hopping model of Patrone, Einstein and Margetis [19], the averaged flux into a step is proportional to the departure of the adjacent density of mobile atoms from its equilibrium value.
The coefficient of that flux is the kinetic coefficient of a step in the modern form [20] of the Burton–Cabrera–Frank [21] theory, and $`\mathcal{K}`$ is its macroscopic counterpart.
The precedent concerns the form of the law rather than its origin.
In crystal growth thermal agitation drives the individual events.
The fabric's interface has no temperature, as the Configurational Thermodynamics corollary of Section 5.1 states, and must therefore generate its own agitation.

Equation 8 is accordingly the residual of a much larger two-way turnover rather than a one-way deposition.
The paper assumes that both processes actually occur at the interface, with no threshold between them, rather than invoking them only to justify the form of Equation 8.
Later results rest on this assumption, among them the fixed thickness of the fabric and the continual re-laying of the fabric's arrangement by the gross turnover.
Section 6.2 returns to the decomposition once the steady state is established.

To describe how this accretion generates space, we adopt the multiplicative kinematics of finite-growth, or morphoelastic, mechanics [13, 14, 15].
The Jacobian $`J \equiv \det \mathbf{F} = V/V_{\text{ref}}`$, the determinant of the deformation gradient $`\mathbf{F}`$ relative to the nucleated reference configuration, measures the local change of volume as the ratio of current to reference volume.
Finite-growth theory splits the deformation gradient multiplicatively into a growth part and an elastic part, $`\mathbf{F} = \mathbf{F}_e\ \mathbf{F}_g`$.
The Jacobian factors correspondingly into a stress-free growth Jacobian, $`J_g = \det \mathbf{F}_g`$, which measures the volume created by accretion, and an elastic Jacobian, $`J_e = \det \mathbf{F}_e`$, which measures the recoverable elastic dilation:

$$
\begin{split}
J \equiv \frac{V}{V_{\text{ref}}} = J_e J_g, \quad J_e = 1 + \varepsilon_{\text{res}} \quad (9)
\end{split}
$$

The growth part alone maps the reference configuration to the stress-free, grown configuration, which we call the fabric's natural configuration, and the elastic part maps it to the actual configuration that rulers measure.
The growth Jacobian $`J_g`$ is stress-free by construction, because accreted material joins the lattice at the natural rest-mass density $`\rho_0`$.
The residual elastic dilation $`\varepsilon_{\text{res}}`$ measures the deformation of the current material away from its own stress-free state and is the sole source of elastic stress.
Because each unit of accreted mass creates stress-free volume at the natural density, mass conservation across the open interface sets the growth rate to leading order in $`\varepsilon_{\text{res}}`$:

$$
\begin{split}
\frac{d}{dt} \ln J_g = \frac{\dot\rho_{\text{acc}}}{\rho_0} \quad (10)
\end{split}
$$

Sustaining solidification at a finite rate requires holding the interface out of equilibrium, with the free-energy difference, $`\Delta \Phi`$, as the driving potential and the inverse of the finite mobility, $`1/\mathcal{K}`$, as the resistance.
The power dissipated by the transition per unit volume is the product of the specific potential drop and the mass flux, $`\Delta \Phi \  \dot{\rho}_{\text{acc}}`$.
Expressing this power as a stress acting through the volumetric growth rate, $`\Delta \Phi \  \dot{\rho}_{\text{acc}} = \sigma_{\text{diss}} \  d(\ln J_g)/dt`$ by Equation 10, identifies the dissipative stress conjugate to growth as $`\sigma_{\text{diss}} = \rho_0 \Delta \Phi`$.
That stress is the energy dissipated per unit volume and per unit of logarithmic growth in maintaining the interfacial disequilibrium.
Combining Equations 8 and 10 then gives $`\Delta \Phi = (\rho_0/\mathcal{K}) \  d(\ln J_g)/dt`$, so the kinetic mobility maps to an effective macroscopic bulk viscosity:

$$
\begin{split}
\sigma_{\text{diss}} = \zeta \frac{d}{dt} \ln J_g, \quad \zeta \equiv \frac{\rho_0^2}{\mathcal{K}} \quad (11)
\end{split}
$$

Because $`\mathcal{K} > 0`$ implies $`\zeta > 0`$, the associated dissipation rate satisfies $`\zeta \  (d \ln J_g / dt)^2 \geq 0`$, so the kinetic law is consistent with the second law of thermodynamics.
We treat the interface kinetics as linear, consistent with the linear-response regime of continuum phase-boundary theory [18].
While phase transitions can exhibit nonlinear drag under high interface velocities, the interfacial disequilibrium of the present expansion is small enough for the linear approximation to describe its macroscopic behavior.

### 3.2 The Governing Balance and the Background Datum

The negative intrinsic bulk modulus, $`K_0 = -|K_0|`$, renders the stress-free state unstable.
Any dilation of the nucleated solid generates a volumetric stress $`K_0 \varepsilon_{\text{res}}`$, negative for dilation and hence pressure-like rather than restoring, so the bulk modulus offers no resistance to further dilation.
In a closed system nothing replenishes the fabric, so it thins as it grows and its moduli drift, as Section 2.2 shows.
In the open system, dilation of the lattice lowers its density and draws in the precursor fluid.
The interface kinetics of Section 3.1 then convert elastic dilation into stress-free grown volume at a finite rate.
Stress equilibrium of the fabric, in which the elastic driving stress balances the dissipative interface stress, $`K_0 \varepsilon_{\text{res}} + \sigma_{\text{diss}} = 0`$, yields the governing balance:

$$
\begin{split}
\zeta \frac{d}{dt} \ln J_g = |K_0| \ \varepsilon_{\text{res}} \quad (12)
\end{split}
$$

The balance has no inertial term.
This is not an overdamped approximation, which neglects a small inertial term, but an exact property of the uniform growth, which has no inertia at all.
We adopt this absence of inertia as a postulate of the open-system framework, alongside the three postulates of the original formulation [1].
The first of those postulates casts physical space as an elastic hyperplate and thereby makes gravity an emergent property of the fabric.
The present postulate extends the same emergence to inertia, which attaches to the material's motion within the fabric rather than to the fabric's placement in the bulk.

Under the **Background Datum postulate**, the fabric's homogeneous configuration in the embedding space is the dynamical datum of the theory.
It comprises the uniform density $`\rho_0`$, the residual strain and the configuration's trajectory through the embedding space.
The datum holds energy but no momentum density, and no inertia or dissipation against the embedding space resists its motion normal to itself, however accelerated.
Motion of the configuration along that trajectory is evolution of the datum itself.
A bend of the configuration's shape has no inertia either.
On each slice, the fabric's configuration at one instant, the fabric obeys General Relativity's Hamiltonian and momentum constraints, with the energy and momentum of the deviations as their source.
These constraints, rather than the fabric's elasticity, govern every bend.
The irrotational part of the material's displacement has no inertia of its own, so it has no equation of motion of its own.
It moves in step with the bend instead, at a rate set by the momentum constraint, which ties the fabric's rate of strain to the momentum of its content.
Where the momentum constraint leaves that motion undetermined, as it does for the localized field of a single spherical body in flat space, nothing acts on it.
The material then keeps the place in which it was laid, and the field is the bend alone.
The bend's dilatation outside such a body then follows from the Hamiltonian constraint.
The exterior form of the inclusion postulate, a Poisson equation for the volumetric strain with the mass density as its source, is therefore a consequence of that constraint.
Outside such a body the lapse is set by the bend's own volumetric strain, as the lapse-rate postulate states.
For the uniform expansion, the Hamiltonian constraint becomes the Friedmann constraint, whose energy of motion is that of General Relativity, $`(c^2/16\pi G)[K_{ij}K_{ij} - (K_{kk})^2]`$ in the rate of strain $`K_{ij}`$, with the $`G`$ that governs the deviations.
The first-order interface kinetics of Section 3.1 set its constant term.
That energy of motion is negative for a change of volume and is not an inertia against the embedding space.
Inertia is an emergent property confined to the fabric.
It attaches exclusively to the deviations that move within the fabric, namely the material's divergence-free motion, its transverse waves included, and the mass-energy inclusions.
Deviation dynamics is defined relative to the co-moving, co-accelerating datum frame, and the static fields that inclusions hold are set on each slice and follow them at once.
Motion of the material tangent to the fabric, relative to the reservoir, is slip.
The reservoir exchanges momentum only with motion that has inertia, so any tangential traction it exerts acts on the divergence-free part of a slip, and an irrotational slip exerts none.

The term *datum* is used in its engineering and geodesy sense, a reference relative to which position and deviation are defined and which is not itself an object of measurement.
It has no connotation of "data."
The postulate designates the homogeneous background as the reference entity of the dynamics rather than one of the deviations that it governs.

The terms *slice* and *constraint* come from the Hamiltonian, or 3+1, formulation of General Relativity of Arnowitt, Deser and Misner [22].
That formulation divides spacetime into a sequence of three-dimensional spaces, one for each instant of time, and each such space is a *slice*.
Einstein's field equations then separate into two groups.
The evolution equations contain second time derivatives, and their transverse part describes gravitational waves.
The four *constraints* contain no second time derivative, so they hold on every slice as relations among the slice's geometry, its rate of strain and its content, rather than as laws of motion.
The Hamiltonian constraint balances the energy of motion of space, written in its rate of strain $`K_{ij}`$, against the energy density of the content and the intrinsic curvature of the slice.
Its uniform part is the Friedmann constraint, Equation 14.
The three components of the momentum constraint tie the divergence of the rate of strain, less the gradient of its trace, to the content's momentum density.

The constraints complement the fabric's elasticity rather than contradict it.
Any motion of the material splits into an irrotational, or curl-free, part, which dilates or compresses without swirling, and a divergence-free part, which swirls without compressing.
On the closed shell the split is unique.
At $`M = 0`$ the elastic force of a displacement $`\mathbf{u}`$ is the curl $`-\mu_0\nabla\times\nabla\times\mathbf{u}`$, so elasticity exerts no force on the irrotational part and supplies no law for its motion.
Elasticity would also make a bend with inertia unstable, as Appendix B shows.
The uniform dilation, the bends and the irrotational motion have no inertia, so their law of motion reduces to a balance on each slice, and the constraints state that balance.
With no rate of strain, the Hamiltonian constraint ties the scalar curvature of the slice to the energy density of the content, the correspondence that the fabric's static elasticity already gives [1, 2].
Only the constraints' terms in the rate of strain are therefore new, and Section 5.2 states their footing.

At linear order around static content, the metric has two potentials, that of the lapse in its time part and that of the slice's curvature in its spatial part.
The Hamiltonian constraint is a Poisson equation for the second, and the inclusion postulate, through the lapse-rate postulate, is the same equation for the first, outside a single body as a consequence of the constraint.
Each has $`4\pi G`$ times the content's mass density as its source, so the two potentials of the bend obey Gauss laws of one form.
The pair is unchanged when the two potentials are exchanged, and its one solution that vanishes far from the content has them equal, so lensing and slow orbits give the same mass, as in General Relativity.
The static field is thus one flux, which both potentials describe.
The momentum constraint ties the rate of change of that flux to the longitudinal part of the content's momentum density, as the Ampère–Maxwell law ties the displacement current to the current of charge.
The content therefore remains the only source of both constraints.

The postulate also requires an interpretation of the transverse wave-speed relation $`c = \sqrt{\mu_0/\rho_0}`$ in which $`\rho_0`$ plays no bulk-inertial role.
Relativistic continuum mechanics supports that interpretation in any case, because in a relativistic medium wave speeds are ratios of elastic moduli to the energy density per $`c^2`$, not to a Newtonian rest-mass density [23, 24].
The denominator is strictly the energy density plus pressure, and for the fabric the pressure is the residual stress, smaller than the energy density by a factor of order $`\varepsilon_{\text{res}}`$, and we neglect it at that order.
We write $`u_0 \equiv \rho_0 c^2`$ for the fabric's rest energy density, reserving the italic $`u`$ for energy densities.
The kinetic coefficient of the deviation wave equation is then the intrinsic quantity $`u_0/c^2`$, a property of in-fabric dynamics with no reference to motion through the bulk.
The wave-speed relation becomes the constitutive statement that the shear modulus equals the energy density, $`\mu_0 = u_0`$.
This is a principled condition rather than a tuning.
For any relativistic medium, causality bounds the rigidity by $`\mu \leq u + p`$, which is $`\mu \leq u`$ at that order, since the shear-wave speed can be at most $`c`$.
The condition therefore states that the fabric is *maximally rigid*, as stiff as causality permits, and transverse waves then propagate at $`c`$.
The wave equation of the original formulation [1] for the material's transverse waves is unchanged, with $`\rho_0 \equiv u_0/c^2`$ kept as notation for the rest energy density in units of mass.

The postulate has two corollaries.
Under the first, Configurational Thermodynamics, the precursor and the interface have no temperature, and under the second, Datum Energy, the energy that growth lays produces no curvature.
Section 5 states both.
It also gives the grounds of the postulate's clauses on the energy of motion and on slip, and consequences that use the floor derived below and the working geometry of Section 4.

### 3.3 The de Sitter Floor and the Friedmann Constraint

Equation 12 describes a self-regulating growth process.
The expansion continuously regenerates elastic dilation, which the anti-restoring bulk modulus does not resist, while accretion continuously consumes it by converting it into created volume.
Without matter, the two rates balance at a small, steady residual strain $`\varepsilon_{\text{res}}^\ast`$, which the present macroscopic formulation treats as a constitutive constant of the interface.
Determining $`\varepsilon_{\text{res}}^\ast`$ from the underlying solidification kinetics is left to future work.
Because accretion restores the rest-mass density to $`\rho_0`$ at all times, the material state stays fixed.
The moduli do not drift as the universe grows, since the identity $`\mu_0 = u_0`$ of Section 3.2 ties them to the energy density.
The effective viscosity $`\zeta`$ does not drift either.
We treat the reservoir as ideal, of unbounded capacity and fixed state, the configurational counterpart of a thermodynamic bath.
The coefficients of Equation 12 are therefore constant in time.
With the expansion rate defined through the growth of created volume, $`3H = d(\ln J_g)/dt`$, the steady state of the matter-free fabric grows at the rate

$$
\begin{split}
3H_{\text{dS}} = \frac{|K_0| \ \varepsilon_{\text{res}}^\ast}{\zeta} \quad (13)
\end{split}
$$

so that the created volume grows exponentially, $`J_g(t) \propto e^{3 H_{\text{dS}} t}`$, an exact de Sitter expansion [25].
We write $`H_{\text{dS}}`$ for this rate, the floor of the expansion, to distinguish it from today's rate $`H_0`$, which matter raises above the floor.
The Background Datum postulate identifies the square of the floor with the constant term of its constraint.
With the content's mean density $`\bar\rho`$ and, on the closed shell of Section 4, the shell's radius $`R`$, the constraint then reads

$$
\begin{split}
H^2 = H_{\text{dS}}^2 + \frac{8\pi G}{3}\ \bar\rho - \frac{c^2}{R^2} \quad (14)
\end{split}
$$

With matter present, Equation 14 sets the rate and Equation 12 sets the residual strain, $`\varepsilon_{\text{res}} = \varepsilon_{\text{res}}^\ast H/H_{\text{dS}}`$.
This holds whenever the relaxation time of the in-plane exchange, $`\tau_\zeta`$, defined in Section 6.2, is short against the Hubble time.
Observation determines the material combination $`|K_0| \varepsilon_{\text{res}}^\ast / \zeta`$ through the late-time floor of the expansion rate rather than through $`H_0`$ itself.
On the closed shell the curvature term keeps the matter-free rate slightly below $`H_{\text{dS}}`$, so the floor is the rate's late-time asymptote rather than a strict lower bound.
Today the difference in $`H^2`$ is $`|\Omega_k|\ H_0^2`$, and Section 4.3 bounds $`|\Omega_k| \lesssim 10^{-3}`$.
Because the curvature term belongs to the working geometry, a flat fabric has none, and no result of this section depends on it.
The content's mean density holds whatever the constraint counts as mass.

The full expansion history, with its radiation and matter eras and the transition to the floor, follows from the constraint of Equation 14.
Matter does not act on the rate through the material constants.
The weakening of the moduli by inclusions, which Equation 4 describes, is a deviation from the datum.
The floor of Equation 13 depends only on the material constants that appear in it, as the next paragraph states.
Were it otherwise, a denser past would have weaker moduli and a lower floor, the opposite of a matter era.
The constraint instead has General Relativity's energy of motion, so matter raises the rate through the gravitational constant and decelerates the expansion, as in the standard model.
Its form is part of the Background Datum postulate, and Section 5.2 sets out three grounds for it.
This form extends to motion the invisibility of the fourth dimension and shares the tensorial structure of the fabric's elasticity at $`M = 0`$.
Among energies of motion that weight the squared trace differently, it is also the only one under which the expansion and local gravity weigh matter alike.
Its derivation from the fabric's microstructure remains open, and none of the results below depends on that derivation.

The identification of the floor with the constant term also settles which changes reach that term, since the floor depends only on the constants of Equation 13.
Accretion holds the modulus $`|K_0|`$ and the density $`\rho_0`$ at their natural values.
The floor can therefore move only through the constant $`\varepsilon_{\text{res}}^\ast`$ and the mobility $`\mathcal{K}`$, which a change of the interface or of the reservoir's state can alter.
A disturbance that acts through the fabric's strain or motion, such as matter, a slip, an asphericity or a traction, alters the interfacial disequilibrium at a rate that the constraint has already set.
Such a disturbance shifts only the residual strain.

The growth variable $`\ln J_g`$ tracks the created volume and holds no stress, while the elastic strain is $`\varepsilon_{\text{res}}^\ast`$ without matter and $`\varepsilon_{\text{res}}^\ast H/H_{\text{dS}}`$ with matter present.
Accretion converts dilation into stress-free grown volume as fast as the expansion produces it.
The small-strain elastic framework of the original formulation [1] therefore remains valid while that strain is small, even as the created volume grows without bound.
That holds whenever the relaxation time of Equation 19 is short against the Hubble time, and not at early epochs, when the rate far exceeds the floor.
The process begins with only an infinitesimal seed perturbation.
Because the material constants $`|K_0|`$, $`\varepsilon_{\text{res}}^\ast`$ and $`\zeta`$ alone set the floor, it is independent of that initial condition, which sets only the onset time.
Without matter, Equations 10 and 13 make the mass accretion rate per unit current volume constant, $`\dot{\rho}_{\text{acc}} = 3 H_{\text{dS}} \rho_0`$.
With matter present it is $`3H\rho_0`$, the same for every region whose content is the same.

The floor of the expansion rate thus emerges from the interface's thermodynamics, through the identification that the Background Datum postulate makes, rather than as an external or arbitrary cosmological constant [26].

## 4. The Working Geometry

### 4.1 The Choice of a Closed Shell

The curvature term of Equation 14 requires a geometry for the fabric, and this section states the one on which the derivations are worked.
The geometric setting is inherited from the original formulation [1]: the fabric is a smooth three-dimensional hypersurface embedded in a flat four-dimensional Euclidean space, the continuum idealization already underlying Equations 1–7.
To this we add one further physical assumption: the precursor fluid is *static*, at rest in some global frame of the embedding space, with no bulk flow, shear, or rotation.
Section 7.1 examines the status of this assumption and the observable consequences of relaxing it.

Neither the postulate's constraints nor the isotropy of the expansion selects the geometry.
A flat plate that expands uniformly is consistent with both.
Its slip against the static fluid is the gradient of $`H|\mathbf{x}|^2/2`$, with $`\mathbf{x}`$ the position relative to its center, so the slip is curl-free and exerts no traction under the postulate.
A bounded cap with a free rim likewise expands on its interior exactly as a closed shell does, since the constraints preserve its shape and its slip exerts no traction.
The results of Sections 2 and 3 therefore hold on each of these geometries.

The geometric setting itself excludes one class of geometry, a slice of negative curvature or open universe in the usual terminology, whatever the fabric's formation.
The spatial curvature of the uniform fabric is that of a hypersurface of flat four-dimensional space.
By the Gauss equation, the curvature of the plane through two principal directions at a point is the product of their principal curvatures, $`\kappa_i\kappa_j`$.
A homogeneous and isotropic slice gives every plane through a point the same curvature $`S`$, so that

$$
\begin{split}
\kappa_1\kappa_2 = \kappa_1\kappa_3 = \kappa_2\kappa_3 = S \qquad \Rightarrow \qquad \kappa_1^2 = \frac{(\kappa_1\kappa_2)(\kappa_1\kappa_3)}{\kappa_2\kappa_3} = S \quad (15)
\end{split}
$$

A negative $`S`$ is therefore impossible, even in a small patch.
Cartan [27] showed more generally that a real manifold of $`p`$ dimensions whose constant curvature is below that of the surrounding space requires a space of at least $`2p - 1`$ dimensions, five for a three-dimensional slice.
A uniform fabric is therefore flat or closed, $`\Omega_k \leq 0`$.

The fabric's origin favors closure.
The process begins from a finite seed, since a first-order phase transition nucleates finite patches, and Section 3.3 shows that the floor does not depend on that initial condition.
A fabric grown at a finite rate is therefore bounded at every moment since its nucleation, so an unbounded configuration such as a flat plate cannot arise from it.
The rim of a growing patch is the most favorable attachment site of a solidifying phase, so an active rim advances fastest and brings the patch toward closure.
A single patch that closes its rim forms a topological three-sphere, and the derivations below are worked on this closed shell, which Figure 1 draws.
Closure is favored rather than forced.
It depends on the state in which the fabric nucleates and on the kinetics of its formation, which this paper does not model.
A cap whose rim has stopped advancing or lies beyond the observable universe is therefore not excluded here.

### 4.2 The Hypershell and Its Interior

The constraints of the Background Datum postulate preserve the shape with which the fabric nucleates rather than select one.
With uniform content every fabric element creates volume at a common specific rate, $`3H_0`$ today, as Section 3.3 describes.
A common rate of volume creation does not by itself select a shape, since at $`M = 0`$ a curl-free displacement exerts no elastic force and the fabric can redistribute its volume at no cost.
On a closed shell, a bend is a slight departure from the round shape, and its fractional amplitude $`\Xi = h/R`$ is the bend's depth $`h`$ in units of the radius.
The irrotational displacement moves in step with the bend, and the constraints give the amplitude the rate $`\dot\Xi = |\Omega_k|\ H\Xi`$, as Appendix B derives.
A bend absent at nucleation therefore stays absent, and a congenital bend, one present since nucleation, keeps its fractional amplitude, which takes $`1.5\times10^{13}`$ years or more to change by one e-fold within the flatness bound of Section 4.3.
A fabric that nucleates round stays round, with the rate of strain $`H g_{ij}`$, uniform and isotropic, so its expansion is self-similar, a homothety about the shell's center.
Conversely, if the expansion followed Equation 14 from nucleation onward, a fabric that is round today to within the isotropy bound of about $`10^{-5}`$ that Section 8.2 states was round to the same level when it nucleated.
Section 10 draws this inference.

For a fabric that is uniform and round, the closed configuration is therefore a centrosymmetric hyperspherical shell, which we call the *hypershell*.
Three-dimensional space is then a closed expanding spherical shell within the radially symmetric fluid reservoir.
The geometric center of expansion lies off the fabric entirely, at the center of the shell within the 4D bulk.

The hypershell's topology requires defining the thermodynamic state of the enclosed 4D volume.
The steady floor needs a *constant* boundary condition on the shell's inner face, since a time-varying state of the fluid there would vary the interface's constants and with them the floor of Equation 13.
Accretion by transmutation in place, in which the interface consumes the adjacent static fluid where it stands, meets this condition without any seal, since the shell's motion displaces no fluid.
The shell's outer face attaches the fluid it sweeps and its inner face returns that fluid by detachment, less the share the shell accretes, so both faces are in contact with the same static fluid of the ideal reservoir.
The interior therefore needs neither a void nor a separately enclosed body of fluid.

### 4.3 Curvature, Radius and Causality

To compare with observation, we evaluate the physical radius of curvature $`R`$ of the hypershell.
In standard cosmological solutions, a pure de Sitter metric is a spacetime of constant curvature whose spatial curvature depends on the choice of slicing.
The closed slicing, with positive spatial curvature, is the natural description for the shell geometry considered here.
In this slicing the cosmological event horizon tends to $`c/H_{\text{dS}}`$ as the expansion approaches its floor, and distances below are measured in units of today's Hubble radius, $`R_H = c/H_0`$ [25].
Numerical values take $`H_0 = 67.4\ \mathrm{km\ s^{-1}\ Mpc^{-1}}`$ and $`\Omega_m = 0.315`$ from the microwave background [28], so that the floor of a flat fit is $`H_{\text{dS}} = \sqrt{\Omega_\Lambda}\ H_0 = 0.8275\ H_0`$ with $`\Omega_\Lambda = 0.6847`$.

With the shell's radius in Hubble radii, its curvature parameter is $`\Omega_k = -(R_H/R)^2`$, and the empirical flatness constraint bounds the radius.
The combined baryon-acoustic-oscillation and microwave-background analysis of the Dark Energy Spectroscopic Instrument (DESI) [29] gives $`\Omega_k = (2.3 \pm 1.1)\times10^{-3}`$, whose closed side reaches $`\Omega_k \approx -10^{-3}`$ at three standard deviations.
A closed shell therefore has $`|\Omega_k| \lesssim 10^{-3}`$, and $`R \gtrsim 31.6 R_H`$.
Its antipodal distance, $`\pi R`$, then exceeds some thirty-fold the distance of the surface of last scattering, about 3.2 Hubble radii in the standard model [30], whose expansion history Equation 14 reproduces.
The closed geometry therefore does not wrap within the observable universe, and the local causal structure of the 3D hypersurface is preserved.

The closed shell of the working geometry has $`\Omega_k < 0`$, and a detection near the $`10^{-3}`$ level would measure its radius directly.
A result consistent with flatness would only raise the bound on that radius.
A significant measurement of $`\Omega_k > 0`$ would falsify the inherited geometric setting and not only the closed shell.
Section 9.3 compares that condition with the present measurement.

The radius bound implies that the shell moves outward through the bulk at $`\dot{R} = H_0 R \gtrsim 31.6\ c`$ today.
Under the Background Datum postulate the steady accretion is indifferent to this speed, since the interface consumes static fluid in place and no shock can form.
Causality within the fabric remains bounded by the 3D elastic wave speed of the hyperplate, as the original formulation [1] established, and the accretion introduces no faster in-plane signal.
With $`\alpha = 0`$ the fluid's fast bulk modes cannot drive observable in-plane dilation, and their only in-fabric effect is the drag they exert on deviations at the interface.
Fluid-borne signals that act on those deviations, such as the reservoir's traction on the divergence-free part of a slip, whose law Section 7.1 leaves open, must outrun the shell if they are to remain active.
The reservoir's signal speed, $`c_f`$, must then exceed the shell's, $`c_f > \dot R \gtrsim 31.6\ c`$.

Finally, the elastic-gravitational correspondence of the original formulation [1] was established on a flat reference plate.
On the hypershell, curvature corrections to that derivation enter at order $`(R_H/R)^2 \lesssim 10^{-3}`$ given the flatness bound above, and are therefore negligible for present purposes.
The exact re-derivation on the closed geometry is deferred to future work.

The sections that follow give the grounds of the results of Sections 2 and 3, and the consequences that the working geometry adds.

## 5. The Fabric: Grounds and Consequences of the Background Datum

### 5.1 Configurational Thermodynamics and Datum Energy

Two corollaries follow from the Background Datum postulate of Section 3.2, one for the thermal description of the precursor and the interface, and one for the energy that growth lays.

Under the **Configurational Thermodynamics corollary**, only energy and strain are dynamical variables outside the fabric, since the postulate confines inertia to the deviations that move within the fabric.
Because momentum and kinetic energy belong only to motion that has inertia, the postulate also excludes a kinetic interpretation of thermal behavior.
Temperature as mean microscopic kinetic energy, heat as its exchange and any bath defined by either are alike undefined for the precursor, the interface, and the fabric's bulk motion through both.
Only the configurational description remains meaningful there: geometry, configurational or strain energy and its conjugate stresses, and entropy in its state-counting rather than kinetic sense.
Ordinary thermodynamics already draws the same split between configurational and vibrational contributions.
The datum's energy of motion is geometric rather than a kinetic energy of mass, a term of the constraints rather than of moving parts, so it defines no temperature either.

The **Datum Energy corollary** defines datum energy as the energy that the growth lays in the datum, in every channel.
That includes the rest energy $`u_0`$ of the part of the fabric that bears the shear load and the configurational energy of whatever overlay the exchange maintains in the fabric.
The overlay comprises the arrangement classified below and any further configurational structure that the exchange maintains.
It also includes whatever residual strain the exchange holds, uniform or not, whether the local rate or a disturbance of the interface sets it.
The energy that produces curvature is that of the deviations from the maintained state, the fabric's natural configuration together with that residual strain, and the maintained state itself is the reference for that energy.
The spatial metric and the energy of motion depend instead on the strain measured with rulers, the strain of the fabric's actual configuration, which the constraints govern.
It includes the growth that the constraints admit, so the uniform growth appears in them as the expansion.
A local excess of growth does not appear, as Section 6.2 shows.
A change of the maintained state, whether laid by growth or re-laid by the turnover, is a change of the reference and not a deviation from it.
Datum energy therefore produces no curvature, and the exchange alone supplies and returns it.
Apart from the rest energy $`u_0`$, which sets the transverse wave speed through $`\mu_0 = u_0`$, it enters no wave speed either.
The identity $`\mu_0 = u_0`$ of Section 3.2 counts the energy of the part that bears the shear load alone.
A changed natural configuration does alter how the fabric transmits a static field through it, but that alteration lies outside the present work and is not a source term.

### 5.2 The Energy of Motion, the Absence of Inertia and the Clause on Slip

The Background Datum postulate sets the form of the constraints' energy of motion, one form for the uniform mode and the bends alike.
This section explains why that form is natural, a postulate on the footing of $`\alpha = 0`$ that three grounds support.
First, the form extends to motion the invisibility of the fourth dimension that sets $`M = 0`$ and $`\alpha = 0`$.
Second, the form has the tensorial structure of the fabric's elasticity tensor at $`M = 0`$, applied to the rate of strain instead of the strain.
The momentum constraint accordingly applies the operator of the elastic force to the rate of strain.
With no momentum density it therefore keeps the in-plane elastic force of the actual configuration's strain constant in time, as the momentum constraint of Appendix B shows.
At $`M = 0`$ the Lamé constant is $`\lambda = -2\mu_0`$, so the elastic energy density of a strain $`\varepsilon_{ij}`$ takes the same form:

$$
\begin{split}
u_{\text{el}} = \tfrac{1}{2}\lambda(\varepsilon_{kk})^2 + \mu_0\ \varepsilon_{ij}\varepsilon_{ij} = \mu_0\left[\varepsilon_{ij}\varepsilon_{ij} - (\varepsilon_{kk})^2\right] \quad (16)
\end{split}
$$

Its squared trace enters with unit weight, as in the energy of motion.
Hehl and Kiefer [10] compare the DeWitt metric, which contracts the rate of strain in General Relativity's energy of motion, with an elasticity tensor.
Its Lamé constants, $`\lambda = -1`$ and $`\mu = \tfrac{1}{2}`$, satisfy the same condition, $`\lambda + 2\mu = 0`$.
A uniaxial rate then costs no energy, a change of shape costs energy, and a change of volume releases it, as the corresponding strains do in Equation 16.

Third, the expansion must weigh matter as local gravity does.
When the energy of motion is written as $`K_{ij}K_{ij} - \lambda_K(K_{kk})^2`$, with a trace coefficient $`\lambda_K`$ distinct from the Lamé constant $`\lambda`$ of Equation 1, the postulate sets $`\lambda_K = 1`$ for every mode.
With any other value the growth would obey a Friedmann equation with the gravitational constant $`2G/(3\lambda_K - 1)`$ in place of $`G`$ [31].
A comparison of the expansion with local gravity would then reveal the fabric's slicing, which the fourth dimension defines.
The coefficient $`c^2/16\pi G`$ belongs to the postulate as well, and because one set of constraints governs every mode, the uniform mode shares the form and the coefficient of the deviations.
The postulate sets the form and the coefficient at the rates that observations of the expansion reach.
At higher rates the data do not test it, and a departure there lies outside this paper.
Neither an inertia nor a dissipation can give the form, since each gives the rate of strain a non-negative quadratic energy, while this one is negative for a change of volume.
The energy of motion is therefore geometric, and although it gives the shell's radius a canonical momentum, the datum has no momentum density.

On any geometry of the fabric, observation requires that the bends have no inertia.
A body of mass $`m`$ and Schwarzschild radius $`r_s`$ bends the fabric with the slope $`\sqrt{r_s/r}`$ at a distance $`r \gg r_s`$ [2].
A body moving at the speed $`v`$ therefore changes the bend at the rate $`-v\cos\theta\sqrt{r_s/r}`$, with $`\theta`$ measured from its direction of motion.
If the bend had the material's inertia, $`\rho_0 = 3c^2/(4\pi G L^2)`$ by Equation 5 and the identity $`\mu_0 = u_0`$, the kinetic energy of that motion within a radius $`r_{\max}`$ would be

$$
\begin{split}
T = \tfrac{1}{2}\rho_0 v^2 \int \frac{r_s}{r}\ \cos^2\theta\ dV = \tfrac{1}{2} m v^2 \left(\frac{r_{\max}}{L}\right)^2 \quad (17)
\end{split}
$$

For a thickness near the Planck length the factor is about $`4\times10^{69}`$ within 1 m and $`9\times10^{91}`$ within 1 AU, so every moving body would be heavier inertially than gravitationally by those factors.
The bends must therefore have no inertia, and on the closed shell two further arguments support the postulate, one for the bends and one for the trajectory.
An inertial bend would be unstable under elasticity alone, as Section 8.2 states.
An inertial trajectory through the bulk would give every planet the same perihelion drift, which the ephemerides exclude, as Section 9.3 states.

The postulate's last clause extends the same reasoning to slip.
A traction transfers momentum, and the irrotational, or curl-free, part of the material's motion, which the momentum constraint determines with the bend, has no momentum density to receive or give.
The reservoir's traction therefore acts on the divergence-free motion alone: the fabric's transverse waves, the relaxation of shear structure frozen into it during formation and any rotation.
Section 7.2 reasons in the same way when it excludes radiation drag on the homogeneous mode, a transfer of momentum without mass.
The clause matters because a fabric that holds matter cannot avoid curl-free slip.
A flat fabric slips against the static fluid at $`H|\mathbf{x}|`$ about its center, as Section 4.1 states.
On the closed shell the uniform growth does not slip, but the static fields of matter do.
The shell moves outward at a speed $`\dot R`$ of at least $`31.6\ c`$, as the radius bound of Section 4.3 implies.
A static field moves with it and keeps its shape, so the field's tilted face slips against the reservoir at about $`\dot R`$ times its slope.
Held at zero slip, the field would instead reshape at the rate $`\dot R`$ times its curvature, by one e-fold in 31 hours or less at 1 AU from the Sun.
The constraints would also give it only the fraction $`1/(1 + \dot R^2/c^2)`$, about $`10^{-3}`$ or less, of the curvature that its source produces in General Relativity, as Appendix B shows.

### 5.3 The Microstructure Class

The maximal rigidity of Section 3.2 also constrains the fabric's microstructure.
Saturating the causal bound $`\mu \leq u`$ requires every unit of the fabric's cohesive energy to bear shear affinely.
Architecturally open networks cannot do so, since their directional constraints hold volume that bears no shear and admit soft rigid-unit modes.
The fabric's configurational arrangement is therefore of the dense, central-force-dominated class.
Whether the exclusion extends to every architecture of discrete elements in void, leaving a structureless component whose stress state is the saturation itself to bear the shear load, is left to future work.

### 5.4 Five Consequences and the Momentum Balance

The postulate has five consequences.

1. Equation 12 is exactly first order in time rather than an approximation, as are the kinetic relations of continuum phase-transformation theory [18], in which the transformation coordinate has no inertia. With the rate set by the postulate's constraint, Equation 12 determines the residual strain. In the original formulation [1] the background was static, so the question of its momentum never arose, and the expanding extension forces the choice.
2. Accretion proceeds by transmutation in place, with the interface consuming the adjacent static fluid where it stands. No force is required to bring accreted mass onto the background's accelerating trajectory. Motion with the datum is not a dynamical state to be maintained but the reference from which dynamics is measured. The background expansion requires no bulk flow of the reservoir.
3. The background's bulk trajectory is unobservable from within. Its velocity and its acceleration through the bulk, both normal to the fabric, leave no dynamical imprint on the fabric's contents beyond General Relativity's tidal term. Across a bound system of size $`r`$ that term is an acceleration of order $`H_{\text{dS}}^2\ r`$, with $`H_{\text{dS}}`$ the floor of Equation 13. This extends to the accelerated trajectory the kinematic hiding of the fabric's rest frame that Tenev and Horstemeyer [32] derived. It parallels the equivalence principle, since the local inertial frames of the theory are, by postulate, the frames that move with the datum. The trajectory itself is not arbitrary. The constraint of the postulate and the interface kinetics of Section 3.1 determine it, and the postulate states only that inertia references it. The rate of strain is observable instead, the rate at which distances measured within the fabric grow as new fabric forms between bodies at rest in it. On the round shell that rate is $`H = \dot R/R`$. The constraints' energy of motion depends on the rate of strain alone, so the expansion has an energy of motion while the speed through the bulk has none. Motion tangent to the fabric relative to the reservoir is slip, and only its divergence-free part, such as a rotation, meets the reservoir's traction. Section 7.1 shows that part to be observable.
4. The resulting division of modes parallels that of General Relativity. The scalar part of the geometry obeys only the first-order constraints at every wavelength, its uniform part being the Friedmann constraint, and only the fabric's transverse excitations obey second-order wave equations. The postulate extends to momentum and inertia the principle that governs gravitation in Section 7.3, where the uniform background is the reference from which gravitating strain is measured and only deviations gravitate.
5. The same reasoning settles the reservoir's thermal status. Since the postulate confines momentum and kinetic energy to the deviations within the fabric, the precursor supports no bath and no temperature, and any fluctuation available to the interface kinetics must be generated by the accretion itself. Section 10 asks whether the energy that misfits deliver can sustain such agitation.

Under the postulate the background's momentum balance holds identically, deviations included, since co-evolution with the datum is force-free by construction.
The deviations' own evolution relative to the datum remains dynamical, but none of it re-enters the kinetic balance of Equation 12 at a significant level.
Bends of the shell, which the constraints govern, contribute no first-order term at their fractional amplitude $`\Xi`$.
Their second-order elastic imprint is $`\sim \mu_0 \Xi^2 \lesssim 10^{-10}\ \mu_0`$ at the isotropy bound $`\Xi \lesssim 10^{-5}`$ of Section 8.2.
Equations 12 and 13 therefore stand without correction in the absence of matter.
The deviations' energy enters instead through the constraint of the postulate, and in this way matter raises the rate above the floor, as Equation 14 states.
The deviations' own dynamics, such as any response of the interface kinetics to inclusion strain fields beyond the bounded transient of Section 6.1, is left to later work.

## 6. The Interface's Structure and Stability

### 6.1 Internal State Variables and the Static Dilatation

Equations 8 to 11 complete the structure of the growth model in the sense of internal state variable theory [33, 34].
The kinematic, strain-like internal state variable is the accumulated growth $`\ln J_g`$, an inelastic, history-dependent variable and the counterpart of the plastic strain of viscoplasticity, and Equation 10 states its evolution.
Its conjugate thermodynamic force is the dissipative stress $`\sigma_{\text{diss}} = \rho_0 \Delta \Phi`$ identified in Section 3.1, and the mobility $`\mathcal{K}`$, equivalently the viscosity $`\zeta`$, is the kinetic coefficient connecting the force to the rate.
The balance of Section 3.2 sets $`\sigma_{\text{diss}} = |K_0| \varepsilon_{\text{res}}`$, so the driving force is proportional to the residual elastic strain.
The growth element is thus of Maxwell type: an anti-restoring elastic spring in series with a viscous dashpot, with the spring sustaining, rather than relaxing, the steady flow through the dashpot.

The accretion flux responds, through $`\Delta \Phi`$, to the density deficit of the elastic dilation, the excess of the fabric's actual volume over its natural volume.
The static dilatation that matter induces enters it only transiently.
The field of an inclusion is a bend of the fabric, whose membrane strain holds the field's curvature.
Only its volumetric strain, $`\varepsilon_{\text{loc}}`$, is the dilatation of a displacement field.
The strain itself is not compatible, and at $`M = 0`$ it exerts the in-plane force $`3K_0\nabla\varepsilon_{\text{loc}} = -4\mu_0\nabla\varepsilon_{\text{loc}}`$, directed away from the mass, in every gauge.
The constraints hold the field, with the mass's density as their source, and the material has no law of motion that the force could drive.
The exchange responds instead.
Where the fabric's actual volume exceeds its natural volume the interface lays more, so the natural configuration follows the field with the relaxation time $`\tau_\zeta`$ of Section 6.2.
The deposit it lays is $`\varepsilon_{\text{loc}}`$ where the exchange responds to the dilation, as Equation 12 does, and $`3\varepsilon_{\text{loc}}`$ where it responds to the force.
After that the field's elastic dilation vanishes where the exchange responds to the dilation, and its force vanishes where it responds to the force.
In either case the exchange is blind to the field.
The field itself is unchanged, since the constraints hold it and the deposit is datum energy.
A static field therefore drives a bounded transient and no sustained growth, and the exchange does not relax it.
The transient is about $`10^{-8}`$ at 1 AU from the Sun and $`10^{-6}`$ in a galaxy, and it is invisible to clocks and to light.
A body that moves through the fabric is followed with the lag $`v\tau_\zeta`$.
The Sun moves at 220 km/s about the Galaxy and at 370 km/s relative to the microwave background.
For either motion that lag exceeds the planets' distances for any relaxation time above a year, so the solar system's field is never re-laid at those distances.
A galaxy's field, which its bodies cross in millions of years, is re-laid in full.
The reason is that $`\tau_\zeta`$, a fraction $`\varepsilon_{\text{res}}^\ast/3`$ of the floor's Hubble time by Equation 19, is far shorter than that crossing time for any residual strain below about $`10^{-4}`$.
The exchange's blindness to static fields is thus the steady state of its own kinetics rather than an assumption.

At $`M = 0`$ elasticity exerts no force on the irrotational part of a displacement, as Section 3.2 states.
This has an energetic counterpart for a localized misfit, of the kind that a defect or an incomplete accretion event would leave.
In the classical center-of-dilatation problem of Eshelby [35], a dilation $`e`$ of a spherical region of volume $`V`$ stores energy both inside the region and in the shear field around it:

$$
\begin{split}
E_{\text{int}} + E_{\text{ext}} = \tfrac{1}{2}K_0 e^2 V + \tfrac{2}{3}\mu_0 e^2 V = \tfrac{1}{6}\left(3K_0 + 4\mu_0\right) e^2 V \quad (18)
\end{split}
$$

At the signed modulus of Equation 6 this sum vanishes, since $`3K_0 + 4\mu_0 = 3M = 0`$, so the material exerts no force on a misfit's volume.
The classical partition of a misfit's energy rests on a balance between the region's bulk stiffness and the shear stiffness around it, and that balance therefore does not exist in the fabric.
The division of that energy between the misfit and its surroundings depends on what holds the misfit, which lies outside the continuum treated here.

### 6.2 The Relaxation Time and the Stability of Uniform Growth

Two quantities of the interface accompany the balance of Equation 12.
First, the relaxation time of the in-plane exchange, $`\tau_\zeta`$, is

$$
\begin{split}
\tau_\zeta \equiv \frac{\zeta}{|K_0|} = \frac{\varepsilon_{\text{res}}^\ast}{3H_{\text{dS}}} \quad (19)
\end{split}
$$

It measures how quickly the kinetics that sustain the steady state erase a departure of the residual strain from the value that the rate requires, as the next paragraph discusses.
Second, as Section 3.1 assumes, the gross turnover rate of the interface, attachment and detachment combined, greatly exceeds the net rate of accretion, its small biased residual.
Neither quantity is a further constant of the steady state of Equation 13, which $`|K_0|`$, $`\varepsilon_{\text{res}}^\ast`$ and $`\zeta`$ alone set, since the relaxation time is the ratio $`\zeta/|K_0|`$ of two of them.
The gross turnover rate enters the steady state only through the mobility $`\mathcal{K}`$, which sets $`\zeta`$.
The relaxation time sets the time scale of the re-laying of static fields in Section 6.1 and of the misfit's relaxation below, and the gross turnover rate matters once the interface's microphysical turnover is studied.
The turnover re-lays the configurational overlay, the arrangement of the microstructure class and any further configurational structure that the exchange maintains, far faster than the fabric grows.

The balance also determines how a uniform state of the fabric, once present, evolves.
Perturbations of the residual strain, $`\delta\varepsilon_{\text{res}}`$, are self-correcting.
A region strained above the balance point maintains a larger interfacial driving potential $`\Delta\Phi`$, so accretion consumes its excess dilation faster and returns it toward that point.
A region below it is re-dilated by the expansion, which its anti-restoring modulus does not resist.
The balance point is the strain at which accretion keeps pace with the local rate, which the constraint of Equation 14 sets from the mean content of regions larger than the Hubble radius.
Without matter, it is $`\varepsilon_{\text{res}}^\ast`$ everywhere, and every element grows at the floor $`H_{\text{dS}}`$ of Equation 13.
With matter present the residual strain follows the rate, $`\varepsilon_{\text{res}} = \varepsilon_{\text{res}}^\ast H/H_{\text{dS}}`$, and a uniform rate requires uniform mean content on those scales.
This restoring behavior follows from the signs of the kinetics, and its formal demonstration belongs with the microphysical determination of $`\varepsilon_{\text{res}}^\ast`$ deferred in Section 3.3.
The self-correction acts on the elastic factor of the multiplicative split of Equation 9.
Section 6.1 shows that a static field drives only a bounded transient of it and is not relaxed by the exchange.

Perturbations of the accumulated growth, $`\delta(\ln J_g)`$, are the same self-correction seen from the natural configuration.
Let growth lay a non-uniform stress-free dilation, $`\vartheta`$, into the fabric.
At $`M = 0`$ this growth misfit exerts the force density $`|K_0|\nabla\vartheta`$ on the fabric, while the elastic force of any displacement $`\mathbf{u}`$ is a curl, $`-\mu_0\nabla\times\nabla\times\mathbf{u}`$.
The divergence of a curl vanishes, so a curl can balance the gradient only if $`\nabla^2\vartheta = 0`$, which no localized growth pattern satisfies.
Grown volume therefore has no state of equilibrium in the plane, already in flat space, and it is not frozen in place.
A bend of the shell cannot take it up either, because the constraints govern every bend and the misfit has no density to enter them, so the actual configuration does not change.
The region that has grown more then holds more natural volume than its place admits, so its elastic dilation falls by $`\vartheta`$.
The balance of Equation 12 therefore lays less there.
The misfit relaxes at the rate $`1/\tau_\zeta`$ of Equation 19, at every wavelength.
No growth perturbation grows, and the stability of this section covers both state variables, derived for the growth misfit and argued from the signs of the kinetics for the residual strain.
Congenital structure in the volume that the exchange lays therefore persists only in the shell's shape, as a bend, with the bound of about $`10^{-5}`$ that Section 8.2 states.
A structure that the growth lays once and that the exchange does not lay again lies outside this result.
Shear structure frozen in at formation is a separate matter, since it belongs to the divergence-free motion on which the reservoir's traction acts, as Section 5.2 states.

## 7. The Reservoir and the Exchange

### 7.1 The Static Reservoir and the Tangential Coupling

The frame of the static reservoir that Section 4.1 assumes is determined only in part.
A material point of the homothetically expanding hypersphere at position $`\mathbf{x}`$ relative to its center moves with velocity $`\mathbf{v} = H_0 \mathbf{x}`$, normal to the fabric everywhere.
A superposed rigid drift of the configuration relative to the static fluid adds at every point the tangential part of a uniform velocity.
That part is curl-free and exerts no traction, while the normal part alters only the residual strain.
The motion of the shell's center relative to the reservoir is therefore unobservable.
A rigid rotation of the configuration is divergence-free, by contrast, and the reservoir's traction resists it as it resists any inertial motion.

The static reservoir is therefore exposed to observation, though only through part of the reservoir's motion.
A uniform bulk velocity of the reservoir relative to the shell's center is the same relative motion as a drift of the shell, so it is unobservable as well.
Internal velocity structure of the reservoir, such as shear, rotation or inflow, exerts traction through the divergence-free part of its tangential component.
That traction would act on the fabric as a lateral force with a directional pattern on the sky, distinct in origin from the kinematic dipole of observer motion.
The observed isotropy of the microwave background, at the $`10^{-5}`$ level, bounds that traction.
Turning that bound into a tolerance on the reservoir's departure from its static state requires the law of the tangential coupling, which the last paragraph of this section leaves open.

The division of motion on which this test rests is not peculiar to the postulate.
The fabric's elasticity already draws it, since curl-free and divergence-free motions propagate in an isotropic solid as longitudinal and transverse waves, and at $`M = 0`$ only the transverse waves have a restoring force.
General Relativity draws it as well, since its constraints determine the longitudinal part of the geometry and only the transverse part radiates.
The postulate adds only that the reservoir's traction follows the same division.
That clause does not follow from ordinary fluid mechanics, in which a viscous fluid also drags a body in irrotational motion.
It stands as part of the postulate, exposed to the observational test just described.

The accretion of Section 3.1 specifies the dilational coupling between fabric and fluid.
The Background Datum postulate confines the tangential coupling to the fabric's divergence-free motion, which comprises its transverse waves, the relaxation of any shear structure frozen into it and any rotation.
No result of this paper depends on the law of that coupling, and we leave it open.
One condition bounds it: if light's field loads the fluid at the faces, the fluid must not damp it, since light propagates undamped across the observable universe.
Whether light's field loads the faces at all remains open, as Section 10 records.

### 7.2 Alternatives to Accretion and the Replenishment Fraction

Accretion is not the only channel that could regularize the instability at the level of Equation 12, and we set aside three alternatives.
An intrinsic bulk viscosity of the fabric, a bare material constant in place of the derived coefficient of Equation 11, would damp the dilation with no reservoir at all.
Nothing would then replenish the density, so dilution would weaken the moduli and the drive by order one per e-fold.
No steady rate or state results, and it forfeits the reservoir on which the nucleation origin and the energy conservation of Section 7.3 rest.
Radiation of the dilation's work into the precursor fluid, a drag of magnitude $`\zeta_{\text{rad}} \sim \rho_f c_f L`$ set by the fluid's density $`\rho_f`$ and wave speed $`c_f`$, would retain the reservoir.
It would let the fluid act on the homogeneous mode by a transfer of momentum without mass, which the Background Datum postulate excludes.
A phase front that consumes static fluid in place displaces none, so neither the uniform dilation nor a bend radiates, and acoustic drag is left to the fluid-borne signals of Section 4.3.
An external tensile traction on a conventional material with a positive bulk modulus would also expand it.
That drive postulates an unobserved mechanism in the bulk and cannot give the steady, viscosity-limited rate of a de Sitter floor without tuning.
With a positive shear modulus it also has $`M > 0`$, which the invisibility of the fourth dimension excludes.
The drive of the open system is instead internal, the vacuum's native elastodynamics balanced by the phase-boundary kinetics.

Suppose that the postulate is relaxed to admit that transfer, so that accretion and radiation damping compete.
The replenishment fraction $`\chi \in [0, 1]`$, the share of new volume whose rest mass solidification supplies, parametrizes the competition.
The density then evolves as $`\dot{\rho}/\rho = -3(1-\chi)H`$, and the moduli drift with it.
The equation of state of the floor consequently departs from $`-1`$ by order $`(1-\chi)`$.
The coefficient follows from how the floor scales with the density.
With the moduli proportional to the density by the maximal-rigidity identity $`\mu_0 = \rho_0 c^2`$, Equation 13 gives $`H_{\text{dS}} \propto \rho_0^{s-1}`$.
Here $`s`$ is the sum of the logarithmic derivatives of the set point $`\varepsilon_{\text{res}}^\ast`$ and the mobility $`\mathcal{K}`$ with respect to the density, which only the interface's microphysics gives.
The departure is then $`1 + w = 2(s - 1)(1 - \chi)`$, of order $`(1 - \chi)`$ unless $`s`$ is large.
The endpoints are the open-system model of Section 3, $`\chi = 1`$ with $`w = -1`$ exactly, and the purely radiative variant, $`\chi = 0`$, closed to mass exchange and strongly drifting.
Full replenishment is the attractor of the coupled kinetics.
Accretion responds to the accumulated density deficit while radiation drag responds only to the instantaneous rate, so any shortfall deepens the deficit until solidification erases it.
Sustaining $`\chi < 1`$ would require suppressing mass transfer altogether, $`\mathcal{K} = 0`$, at an interface in contact and out of equilibrium, while a reservoir of drifting state acts on the floor through the interface's constants instead.

Observation bounds any deficit, whatever its cause.
Equation 5 ties the gravitational constant to the shear modulus, which moves with the density, so a fabric that dilutes at a fixed thickness makes $`G`$ grow at the rate $`3(1 - \chi)H`$.
The planetary ephemerides of Pitjeva and Pitjev [36] bound that growth below $`7.8\times10^{-14}`$ per year at 95 percent probability, and with it $`1 - \chi`$ below about $`4\times10^{-4}`$.
A fabric closed to mass exchange would make $`G`$ grow at $`3H_0`$, about $`2\times10^{-10}`$ per year, three orders of magnitude above the bound.
A replenishment deficit could therefore account for a departure of $`w`$ from $`-1`$ of order $`10^{-3}`$ at most, unless the exponent $`s`$ is large.
A larger departure would measure a drift of the interface's constants, through a settling interface or a reservoir of drifting state, as Section 9.3 discusses.
Such a drift keeps the Background Datum postulate, whereas a replenishment deficit sustained by radiation drag requires the postulate to admit momentum transfer without mass.

### 7.3 Energy Conservation of the Fabric and Its Reservoir

Showing that the open system conserves the energy of the fabric and its reservoir requires stating every flow of energy between them.
Conservation is meant in the ordinary sense of the First Law of Thermodynamics, applied to the fabric and its reservoir jointly.
By the Configurational Thermodynamics corollary of Section 5.1, every flow below is purely configurational, an exchange of rest mass-energy and configurational energy.
Dissipation means the irreversible degradation of the transformation's driving free energy, with the accompanying entropy production understood in the state-counting sense, rather than the release of heat.
At the steady state of Equation 13, the growth rate is $`d(\ln J_g)/dt = 3H_{\text{dS}}`$ and the mass accretion rate per unit current volume is $`\dot{\rho}_{\text{acc}} = 3H_{\text{dS}} \rho_0`$.
With matter present the same flows hold with $`H`$ in place of $`H_{\text{dS}}`$ and the residual strain $`\varepsilon_{\text{res}}^\ast H/H_{\text{dS}}`$ in place of $`\varepsilon_{\text{res}}^\ast`$.
Three energy flows, each taken per unit current volume and time, make up the balance.

The conservation also rests on the symmetry that Noether's theorem assigns to it, the invariance of the laws under a translation in time.
In General Relativity the expanding metric admits no timelike Killing vector, so the theorem assigns no conserved energy to matter and geometry together, and the energy of radiation in a comoving volume falls as the universe expands.
Here the reservoir restores the symmetry.
It is static and of fixed state, and the interface's law has no explicit dependence on time.
The laws of the fabric and its reservoir are therefore invariant under translation in the time of the reservoir's frame.
That invariance rests on the assumption of a static reservoir, which Section 7.1 examines.
The energy that the balance below conserves is the charge of that symmetry.
Dissipation within the fabric does not break it, because the joint system is autonomous: the degraded configurational energy crosses the interface into the reservoir, whose fixed state absorbs it, as the second flow below states.
The expansion therefore conserves energy for the same reason that a crystal growing from a bath does.
The bath, not the crystal, supplies the time-translation symmetry.

First, the fabric's rest mass-energy density is maintained at $`\rho_0 c^2`$ while its volume grows.
The fabric gains energy at the rate $`3H_{\text{dS}} \rho_0 c^2`$, supplied entirely by the mass flux solidifying across the phase boundary.
Second, the transformation dissipates.
Each unit of accreted mass descends the specific potential drop $`\Delta \Phi = |K_0| \varepsilon_{\text{res}}^\ast/\rho_0`$, so configurational energy is degraded at the constant rate

$$
\begin{split}
\dot\rho_{\text{acc}}\ \Delta \Phi = \zeta\ (3H_{\text{dS}})^2 = 3 H_{\text{dS}}\ |K_0|\ \varepsilon_{\text{res}}^\ast \quad (20)
\end{split}
$$

That is the flow that ordinary solidification would dissipate as heat, the irreversible share of the heat it releases, and here it has no kinetic-thermal channel to enter.
This dissipation and the bulk-viscous dissipation of Equation 11 are one and the same energy flow, since the dissipative stress is the mechanical expression of the interfacial disequilibrium.
The fabric's transverse wave speed equals the speed of light [1], and this equality is the maximal-rigidity condition $`\mu_0 = u_0 = \rho_0 c^2`$ of Section 3.2.
The specific potential drop is therefore a small constant fraction of the rest energy, $`\Delta \Phi / c^2 = \frac{4}{3} \varepsilon_{\text{res}}^\ast`$.
Third, the elastic energy density of the residual strain, $`\frac{1}{2} K_0 \varepsilon_{\text{res}}^{\ast 2}`$, is negative for the energetic solid, whose elastic energy decreases under dilation.
It is constant in time and of second order in $`\varepsilon_{\text{res}}^\ast`$, so it contributes only negligibly as new volume is created.

The energy balance therefore holds to first order in $`\varepsilon_{\text{res}}^\ast`$.
The reservoir delivers $`3H_{\text{dS}} \rho_0 (c^2 + \Delta \Phi)`$ per unit current volume and time.
Of this, $`3H_{\text{dS}} \rho_0 c^2`$ becomes the rest mass-energy of new fabric, and $`3H_{\text{dS}} \rho_0 \Delta \Phi`$ is returned to the reservoir as dissipated configurational energy, absorbed on the fluid side of the interface.
With the reservoir ideal, as Section 3.3 assumes, the total energy of fabric plus reservoir is conserved by construction, with every term traceable to a flux across the open interface.
Absorption on the fluid side does not conflict with the transverse stiffness shielding of Section 2.1: the shielding confines the elastic wave modes of the hyperplate, whereas this absorption belongs to the interfacial transformation itself.
A small fraction of the dissipated flow might instead be delivered into the deviations that move within the fabric, where by the Background Datum postulate kinetic energy is defined and a fluctuation background is meaningful.
That possibility bears on whether the interface can generate its own agitation, a question that Section 10 poses for later work.

The constraint of Equation 14 is not part of this balance.
Its energy of motion is geometric, and its constant term is a rate that the interface kinetics set rather than an energy that the reservoir delivers.
At each moment the constraint balances the energy of motion against the content's energy and the constant term, as the Friedmann constraint of General Relativity does.
The energy balance of this section therefore concerns the fabric's own energy, which produces no curvature.

The Datum Energy corollary also explains why the fabric's own rest density does not act as a gravitational source.
With $`\mu_0 = \rho_0 c^2`$, Equation 5 gives $`\rho_0 = 3c^2/(4\pi G L^2)`$, which for a hyperplate thickness near the Planck length is of the order of the Planck density.
In the CFM, however, gravitation is the deformation of the fabric induced by inclusions.
Only departures from the uniform reference state, the localized strains $`\varepsilon_{\text{loc}}`$ of Equation 4, enter the correspondence with General Relativity [1, 2].
The uniform fabric defines the datum, the reference from which gravitating strain is measured, and its only curvature is that of the closed shell.
Its energy density is the medium, not a source within the medium.
The cosmological constant problem therefore does not arise in the model in the form familiar from semiclassical gravity [37], in which all vacuum energy gravitates.

The open system is thus a mechanistic realization of the cosmological constant rather than an alternative to it.
In the standard model with a cosmological constant, the simplest of the standard dark-energy models [38], dark energy maintains a constant energy density as the universe expands.
In an expanding metric, however, global energy is not conserved in general [39].
In the open system the replenishment holds the material constants fixed, so the floor of Equation 13, and with it the constraint's constant term, does not change as the volume grows.
The CFM thus obtains the non-diluting behavior of $`\Lambda`$ from an explicit, conserved flux across an open thermodynamic boundary, with the value of the floor tied to material kinetics through Equation 13.
The conserved quantity is the energy of the fabric and its reservoir rather than the global energy of General Relativity, since the constraint of Equation 14 lies outside that balance.

The residual stress of the steady state, $`|K_0| \varepsilon_{\text{res}}^\ast`$, is not itself the model's counterpart of dark energy.
It is the mechanical drive of the accretion, and as part of the uniform background it is gravitationally inert.
Observation determines only the ratio $`|K_0| \varepsilon_{\text{res}}^\ast / \zeta`$ of Equation 13, and the dark-energy density of a standard fit, $`3 H_{\text{dS}}^2 c^2 / (8 \pi G)`$, is that ratio re-expressed rather than the stress.
The equation of state $`w = -1`$ likewise follows from the full replenishment that Section 7.2 discusses rather than from the stress.

## 8. The Shell's Kinematics and Shape

### 8.1 Lorentz Invariance and Slip

The expansion must preserve Lorentz invariance.
The CFM already has a rest frame, that of the fabric itself.
The earlier derivation of Tenev and Horstemeyer [32] obtains the Lorentz transformations for rods, clocks and light from the fabric's material postulates, with the contraction of rods taken from the Michelson–Morley experiment.
The rest frame is thereby hidden kinematically, in the Lorentz–Poincaré sense, since it exists but no measurement with rods, clocks or light reveals it.
Hiding it also in the fields of moving bodies is not derived here.
The expansion must therefore avoid not a preferred frame as such but observable, position-dependent lateral forcing at the phase boundary, which would break the kinematic invariance that Tenev and Horstemeyer [32] derive.
We accordingly examine the boundary velocities relative to the 4D embedding space.

Under the Background Datum postulate the examination is short, since the reservoir exerts traction only on divergence-free slip.
A flat plate expanding through the static fluid, with the kinematics of the stretching-sheet problem of fluid dynamics [40], would slip against it at $`H|\mathbf{x}|`$ about its center, as Section 4.1 states.
That slip is curl-free, so it exerts no traction, and the disequilibrium it makes alters only the residual strain, itself datum energy.
On the closed shell the uniform growth does not slip at all, since the homothety moves every material point along the shell's normal, as Section 7.1 states.
The static field of an inclusion tilts the fabric, and its tilted face slips at about $`\dot R`$ times its slope, at least 1,300 km/s at 1 AU from the Sun, as Section 5.2 describes.
That slip is the gradient of the field's height, so it exerts no traction either.
Lateral forcing would arise only from a divergence-free slip, such as a rotation of the fabric relative to the fluid, which Section 7.1 shows to be observable.
The kinematic invariance of Tenev and Horstemeyer [32] therefore holds on the shell and near masses alike.
Whether the slip alters the interface's growth rate belongs to the response of the interface kinetics to inclusions that Section 10 lists.

### 8.2 Bends of the Shell

The closed shell keeps its shape, as Section 4.2 states, because it has no bend modes of its own.
The constraints, not the fabric's elasticity, govern its shape on each slice.
With uniform content they keep a congenital departure from the round shape at an almost constant fractional amplitude and admit none that was absent at nucleation, as Appendix B shows.
Observation requires that bends have no inertia, on the grounds that Section 5.2 gives.
The stability of the shell requires it as well, as Appendix B derives.
Under elasticity alone the normal displacement of an inertial bend, $`h`$, would couple to the hoop strain, the stretch $`h/R`$ that it imposes in every tangent direction of a shell of radius $`R`$.
With a negative bulk modulus that coupling would make every bend mode grow, at the rate $`(2c/R)\sqrt{\ell + 3}`$ for the mode of harmonic degree $`\ell`$, about $`2c\sqrt{k/R}`$ for a bend of wavenumber $`k \gg 1/R`$.
At the smallest radius that Section 4.3 admits, $`31.6\ R_H`$, every bend shorter than about 3.6 Gpc would grow faster than the expansion, and a bend of wavelength 1 AU would grow by one e-fold in about 500 years.
An exchange that absorbed the bend's dilation would only freeze it, as a stress-free bulge whose curvature no matter supplies, and that curvature would deflect light where orbits reveal no mass.
The same appendix shows that the momentum constraint determines the irrotational part of the material's displacement with the bend.

An asphericity of the shell slips against the static reservoir, because under the constraints its material moves with the homothety, but the slip is curl-free and exerts no traction.
With matter present an asphericity acts instead as a curvature perturbation, which dilutes the content unevenly and seeds density contrast, as Appendix B shows.
The observed isotropy of the universe bounds it at about $`10^{-5}`$ through that gravitational imprint.

## 9. Evaluation Against Observation

### 9.1 Homogeneity and the Cosmological Principle

The standard cosmological model relies on the Friedmann–Lemaître–Robertson–Walker metric and on the Cosmological Principle, which requires the universe to be homogeneous and isotropic on large scales [25].
The framework's expansion law has a different footing.
Without matter, the balance of Equation 12, a local constitutive statement obeyed pointwise by every fabric element rather than a global metric solution, gives every element the same steady growth.
With matter present the constraint of the Background Datum postulate raises the rate of each region larger than the Hubble radius with that region's mean content, as it would for a separate universe.
That rate is measured in the region's own proper time, and a uniform rate on those scales therefore requires uniform mean content, as Section 6.2 states.

The derivation takes the fabric itself to be uniform in two senses.
Its constitutive properties are uniform, the standard idealization of any continuum theory, and its deformation state is maximally symmetric, which on the working geometry is also round.
The second is taken from the observed isotropy rather than assumed for the state in which the fabric nucleated.
Homogeneity of the fabric's deformation state therefore enters as an observed property of the fabric rather than as a standing assumption about the matter distribution.
Because the constraints preserve the fabric's shape rather than select it, that property also bears on the fabric's origin, as Section 10 discusses.
A quasi-uniform state leaves the derivation intact, since every element still obeys the same local law and the energy balance of Section 7.3 holds regardless.
A non-uniform content yields a perturbed geometry, as in the perturbed metrics of standard practice.

### 9.2 The Expansion History and Steady-State Cosmology

The present work addresses the mechanism of late-time acceleration.
The matter-free fabric's expansion is exactly de Sitter and the observed expansion is not.
Its present deceleration parameter $`q_0 = -\ddot R R/\dot R^2`$ is about $`-0.53`$ in the standard fit, against $`q = -1`$ for de Sitter expansion.
The difference arises because matter still decelerates the growth.
The two are compatible as they are in the standard model, whose $`\Lambda`$ component is itself exactly de Sitter.
The mechanism derived here supplies the counterpart of that component, the non-diluting, $`w = -1`$ part of the expansion, and the radiation and matter eras follow from the constraint of Equation 14, as Section 3.3 states.
Beyond the matter content, the framework admits two deviation channels of its own.
The first is an offset of $`w`$ from $`-1`$ through a replenishment deficit, which the constancy of the gravitational constant holds to order $`10^{-3}`$ unless the exponent $`s`$ is large.
The second is a slow drift of the floor if the interface's settling after formation has a long tail.
Sections 9.3 and 10 discuss both.

Because the model keeps the fabric at its natural density, $`\rho_0`$, by continuous creation, it resembles in one respect the steady-state cosmology of Bondi, Gold, and Hoyle [41, 42].
Steady-state cosmology held the *matter* density constant through continuous matter creation, predicting a universe without cosmic evolution.
It was refuted by the counts of radio sources of Ryle and Clarke [43] and by the cosmic microwave background that Penzias and Wilson [44] detected, which demonstrated that the matter content evolves.
The CFM creates *fabric*, space itself, at the mass rate per unit volume $`3H\rho_0`$ of Section 3.3, constant in the absence of matter.
The matter content meanwhile dilutes and evolves exactly as in standard cosmology.
The observations that eliminated steady-state cosmology constrain the matter content, which the present framework leaves conventional.

Measured against the standard model with a cosmological constant, the framework reproduces the expansion history.
Equation 13 sets the floor $`H_{\text{dS}}`$ by the interface's constants, but its value is not derived.
That value requires the steady residual strain without matter, $`\varepsilon_{\text{res}}^\ast`$, and the mobility $`\mathcal{K}`$, neither of which an observation independent of the expansion reaches, and the hyperplate's thickness, which the present work does not determine.
The framework therefore has the same single constant as the $`\Lambda`$ component, and it shares that component's equation of state, $`w = -1`$.
Its content beyond the standard model is the mechanism behind that constant.
The mechanism attributes any departure of $`w`$ from $`-1`$ either to a replenishment deficit, which the constancy of the gravitational constant bounds, or to a drift of the interface's constants, as Section 7.2 shows.
The inherited embedding also excludes a negatively curved geometry, which the standard model admits, as Section 4.1 shows.
Section 10 discusses a galactic acceleration scale that the same floor would set.

### 9.3 Falsifiability

The framework makes three commitments that observation can refute or measure.
The closed shell itself is not among them, since it is a choice of working geometry rather than a result, as Section 4.1 states.
The third commitment, $`\Omega_k \leq 0`$, is weaker than closure, which would give $`\Omega_k < 0`$, and the inherited setting forces it.

First, as Section 7.2 shows, the equation of state of the floor is exactly $`w = -1`$, without evolution, in the ideal-reservoir limit.
Combined with microwave-background and supernova data, the DESI baryon-acoustic-oscillation analysis prefers an evolving equation of state at 2.8 to 4.2 standard deviations [29].
A robust detection of $`w \neq -1`$ would falsify the ideal-reservoir model with a settled interface.
Within the framework such a deviation would measure a drift of the interface's constants, through a reservoir of drifting state or a floor still settling from the formation epoch, as Sections 7.2 and 10 discuss.
A replenishment deficit could not supply it, because the constancy of the gravitational constant holds $`1 - \chi`$ below about $`4\times10^{-4}`$, as Section 7.2 shows.
The exception is a large exponent $`s`$ in that section's relation, whose value only the interface's microphysics gives.

Second, the solar system and gravitational waves test the Background Datum postulate itself.
Because neither the configuration's trajectory through the bulk nor its bends have inertia, the expansion's acceleration leaves no inertial imprint on bound systems.
On the closed shell, the alternative interpretation, in which deviations retain inertia against the bulk, would tilt the force that holds each mass in the fabric and moves it with the accelerating background.
The tilted force has an in-plane component proportional to the local embedding slope.
This component adds to the field of every gravitating body an unscreened attractive term $`\propto (R/R_H)\ cH_0\sqrt{r_s/r}`$, where $`r_s`$ is the body's Schwarzschild radius.
Applied to the Sun, the term's $`r^{-1/2}`$ form predicts a perihelion-precession rate that is the same for every planet, $`\frac{3}{2\sqrt{2}}\ |q_0|\ (R/R_H)\ H_0 \approx 0.008\ (R/R_H)`$ $`\mathrm{mas\ yr^{-1}}`$, with $`q_0`$ the present deceleration parameter given in Section 9.2.
Appendix A derives this rate.
Modern ephemerides bound unmodeled precession rates at the $`4\times10^{-4}`$ $`\mathrm{mas\ yr^{-1}}`$ level for Mars [36].
The bound excludes that interpretation by a factor of about 600 at the smallest radius that Section 4.3 admits, $`31.6\ R_H`$, and by more at any larger radius.
It thereby selects the postulate's clause that defines deviation dynamics relative to the co-moving, co-accelerating datum frame.
Conversely, a robust future detection of a universal, planet-independent anomalous perihelion drift would falsify the postulate in its present form.
On any geometry, observation already requires the bends to have no inertia, since an inertial bend would make every moving body heavier inertially than gravitationally by about $`(r/L)^2`$, as Section 5.2 shows.
The postulate's constraints are testable as well.
They leave the geometry no scalar mode of its own, so a gravitational wave with a scalar, breathing polarization would falsify the postulate as stated.
The tests of the third catalog of the LIGO, Virgo and KAGRA collaborations [45] find no evidence for polarization modes beyond those of General Relativity.

Third, the spatial curvature is not negative.
A hypersurface of flat four-dimensional space cannot have uniform negative curvature, even locally, so the inherited setting requires $`\Omega_k \leq 0`$, as Section 4.1 shows.
A significant measurement of $`\Omega_k > 0`$ would falsify that setting.
The combined baryon-acoustic-oscillation and microwave-background analysis of DESI [29] finds $`\Omega_k = (2.3 \pm 1.1)\times10^{-3}`$, about two standard deviations on the side of negative curvature, which its authors do not count as a significant preference for curvature.

## 10. Discussion and Conclusion

In this work, we extended the Cosmic Fabric Model to an open-system thermodynamic framework to resolve the instability of the negative bulk modulus, $`K_0 < 0`$, that the vacuum's vanishing P-wave modulus requires.
That instability is the one that Green [8] raised against a medium without longitudinal waves, and the open system answers it as a recent survey of material theories of space [11] requires of a modern construction.
It does so without repairing the instability, since the medium persists at a fixed material state through continual replenishment from outside itself rather than through any stiffness of its own.
By modeling the 4D embedding space as a reservoir of a precursor fluid, we showed that the continuous accretion of this fluid keeps the hyperplate at its natural density as it grows.
The interface kinetics act as an effective bulk viscosity and hold a small residual elastic strain.
The Background Datum postulate identifies the square of their steady rate with the constant term of General Relativity's Friedmann constraint, which governs the expansion.
The matter-free fabric's expansion is then exactly de Sitter, and matter raises the rate above that floor with the gravitational constant.
This thermodynamic treatment gives a mechanical account of the accelerated expansion that conserves the total energy of the fabric and its reservoir.
The Background Datum postulate confines inertia to the deviations that move within the fabric, as observation requires.
Since the reservoir exchanges momentum only with motion that has inertia, the curl-free slip of the fabric and of matter's static fields against it exerts no traction.

Two derivations remain open.
The first is the constraint for moving and newly made matter, which the correspondence with General Relativity gives for static matter and the Background Datum postulate of Section 3.2 extends.
The second is the microphysical basis of the constraints' energy of motion, whose form the postulate sets and through which matter decelerates the expansion.
Four questions also remain open.
Two concern the residual strain, its microphysical value $`\varepsilon_{\text{res}}^\ast`$ and the formal proof that its perturbations self-correct.
The others are whether light's field loads the reservoir at the faces and the law of the reservoir's tangential coupling.
The dynamics of the deviations poses two further problems.
The first is any response of the interface kinetics to the strain fields of inclusions beyond the bounded transient of Section 6.1, such as a dependence on the strain gradient or on the slip of their tilted faces.
The second is the relaxation of a departure of the residual strain on the time $`\tau_\zeta`$ of Section 6.2, whose observable is yet to be identified, since the residual strain's energy is datum energy.

Four calculations are likewise left to later work.
The correspondence with General Relativity was derived on a flat reference plate, and its re-derivation on the closed shell, where corrections enter at order $`(R_H/R)^2`$, is deferred.
The hiding of the fabric's rest frame is derived for rods, clocks and light but not for the fields of moving bodies.
The divergence-free part of those fields slips against the reservoir with the traction that Section 7.1 leaves open.
The scaling of the set point $`\varepsilon_{\text{res}}^\ast`$ and the mobility $`\mathcal{K}`$ with the fabric's density, the exponent $`s`$ of Section 7.2 that sets how a replenishment deficit moves $`w`$ from $`-1`$, is left to the interface's microphysics.
The formation epoch, with the settling law of the interface's constants, is left to later work.
Its kinetics also decide whether the fabric closes, so the closed shell on which the derivations are worked remains a choice that the fabric's origin favors.

Although the formation epoch lies outside this paper, the results above support two inferences about it.
First, the fabric had a beginning.
The observed content outweighs the curvature term of Equation 14 at every past epoch, so the rate in the past exceeded the floor.
Run backward, the growth then shrinks the volume of a bounded fabric, such as the closed shell, by more than a factor $`e`$ within every interval $`1/(3H_{\text{dS}})`$.
Within a finite past time its extent would fall to its own thickness, where its description as a thin hyperplate ends, so the growth that this paper describes began at a finite time.
Second, the fabric within the observable universe nucleated in a uniform state, as a single patch of uniform curvature, a spherical cap or a closed sphere alike, round to the level of the observed isotropy.
Whether it closed at nucleation or grew to closure belongs to the formation epoch left above.
The constraints preserve the fabric's shape rather than select it, and on the closed shell a bend takes $`1.5\times10^{13}`$ years or more to change its fractional amplitude by one e-fold, as Section 4.2 shows.
The present roundness is accordingly congenital, present since nucleation rather than produced by the growth.
A fabric nucleated in several patches would instead have grown into separate shells, unobservable from one another, or into shells joined along junctions.
A junction within the observable universe would be an extended defect of the fabric, and none has been observed.
Uniform nucleation thus follows from observation rather than from an assumption of the framework.

Once the fabric has formed, the open system reproduces the standard model at the scale of the continuum.
In the ideal-reservoir limit every new element joins the fabric in the same state, and the floor takes the place of the standard model's $`\Lambda`$ component, as Section 9.2 states.
Beneath that uniform history, the gross turnover of Section 3.1 re-lays material at every point of space at a rate far above the net growth.
The fabric's continuum state stays fixed, while the arrangement that the exchange maintains is continually renewed from a supply outside physical space.
Where that arrangement matters, at the scale of galaxies and at the scale of inclusions, the openness can become observable, and the next three paragraphs take up these two scales.

Under the Background Datum postulate the background's acceleration exerts no force on inclusions beyond General Relativity's tidal term.
Any galactic-scale departure from General Relativity must therefore arise from the fabric's response, and the interface supplies a natural channel.
An inclusion's far-field strain gradient is the local Newtonian field divided by $`c^2`$, $`|\nabla\varepsilon_{\text{loc}}| = g_N/c^2`$.
Apart from the inverse of the thickness $`L`$, which is unobservable at macroscopic scales, the floor of the homogeneous growth supplies the background's only inverse length that material constants set, $`H_{\text{dS}}/c`$.
Any dependence of the interface kinetics on the strain gradient therefore transitions at an acceleration set by the universal scale $`cH_{\text{dS}} \approx 5.4 \times 10^{-10}\ \mathrm{m\ s^{-2}}`$.
That scale lies within an order of magnitude of the empirical acceleration scale of Modified Newtonian Dynamics [46], about $`1.2\times10^{-10}\ \mathrm{m\ s^{-2}}`$ [47].
As Section 6.1 shows, the net exchange becomes blind to a static field once it has re-laid the natural configuration to match it.
Such a dependence therefore adds no sustained growth keyed to the static field.
It could set only the configurational state of the material that the turnover re-lays, which alters how the fabric transmits a static field.
Any such change acts through the two Gauss laws of Section 3.2, and it keeps lensing and dynamics in step only if it acts on both alike.

An earlier paper [48] attributed the dark-matter effect to a static structure of space around galaxies, acting through the rate of clocks.
Modeling the interface kinetics explicitly, with the dependence on the strain gradient that the previous paragraph describes, could instead derive the effect from the fabric's response and test it against rotation curves.

The vanishing energy of a volumetric misfit at the signed modulus $`K_0 = -\tfrac{4}{3}\mu_0`$, which Section 6.1 shows, is a first step toward modeling discrete mass-energy as defects.
Whether the energy a misfit delivers to the surrounding fabric can sustain the self-generated agitation posed in Section 5.4 is a quantitative question for later work on the dynamics of the deviations.
That work must also decide whether one such defect triggers a cascade of further re-layings, an avalanche, in the fabric around it.

A further question is whether the coefficients hold the same values in every epoch.
The moduli and the energy density can change only together, through the identities $`K_0 = -\tfrac{4}{3}\mu_0`$ and $`\mu_0 = u_0`$, which preserve $`\nu = 1`$ and the transverse wave speed $`c`$ in every epoch.
The mobility $`\mathcal{K}`$ and the constant $`\varepsilon_{\text{res}}^\ast`$ are instead internal parameters of the interface, and nothing forbids their slow relaxation as a freshly formed interface settles toward its mature state.
Through $`3H_{\text{dS}} = |K_0|\ \varepsilon_{\text{res}}^\ast\ \mathcal{K}/\rho_0^2`$, such settling would appear as a floor still approaching its mature value.
Any such drift is a residual channel.
It is not the primary account of why $`q_0 \approx -0.53`$ in the standard fit differs from the de Sitter value of $`-1`$, a difference that the matter content produces through Equation 14.
Separating the two requires fits of the expansion history that resolve their different time dependence.

The resolution also has a counterpart in engineering mechanics.
A stiff surrounding structure can stabilize a phase of negative stiffness, as Lakes and Drugan [16] argued.
The open system instead keeps a solid with a negative bulk modulus at a fixed material state while it grows, by replenishing it across a phase boundary.
Its growth element is a Maxwell model whose anti-restoring spring sustains rather than relaxes the flow through the dashpot, as Section 6.1 states.
The first-order form of that balance rests on the Background Datum postulate.
In a laboratory realization the inertia that the postulate removes from the fabric's placement in the bulk would be present, and the balance would acquire an inertial term.

## Appendix A. The Universal Perihelion Drift

This appendix derives the perihelion drift that the second commitment of Section 9.3 attributes to the alternative interpretation, in which deviations retain inertia against the bulk.
The derivation is worked on the closed shell of Section 4.
The shell's radius grows as $`\dot R = HR`$, so its acceleration through the bulk is $`\ddot R = -qH^2R`$, with $`q`$ the deceleration parameter.
Today this acceleration has the magnitude

$$
\begin{split}
a_{\text{bulk}} = |q_0|\ H_0^2\ R = |q_0|\ \frac{R}{R_H}\ cH_0 \quad (A.1)
\end{split}
$$

Under the alternative interpretation, a body that follows this acceleration needs a force normal to the fabric, and the force that holds the body in the fabric supplies it.
The Sun's inclusion bends the fabric with the slope $`\sqrt{r_s/r}`$ at a distance $`r`$ much larger than its Schwarzschild radius $`r_s`$ [2].
That force tilts with the fabric, and its in-plane component pulls the body toward the Sun with the acceleration

$$
\begin{split}
\delta f = a_{\text{bulk}}\ \sqrt{\frac{r_s}{r}} = A\ r^{-1/2}, \qquad A = a_{\text{bulk}}\ \sqrt{r_s} \quad (A.2)
\end{split}
$$

For a nearly circular orbit of radius $`a`$ under a central attraction $`f(r)`$, the apsidal angle is $`\pi\ [3 + d\ln f/d\ln r]^{-1/2}`$.
Adding $`\delta f`$ to the Sun's attraction, $`GM_\odot/r^2`$, gives the total attraction the logarithmic slope $`-2 + \tfrac{3}{2}x`$ at $`r = a`$, where $`x = A\ a^{3/2}/GM_\odot`$ is much smaller than one.
The perihelion then regresses by $`\tfrac{3}{2}\pi x`$ per orbit.
Dividing by the orbital period, $`P_{\text{orb}} = 2\pi a^{3/2}/\sqrt{GM_\odot}`$, and using $`r_s = 2GM_\odot/c^2`$ removes both the radius and the Sun's mass.
The rate of change of the longitude of perihelion, $`\dot\varpi`$, then has the magnitude

$$
\begin{split}
|\dot\varpi| = \frac{3}{4}\ \frac{A}{\sqrt{GM_\odot}} = \frac{3}{2\sqrt{2}}\ \frac{a_{\text{bulk}}}{c} = \frac{3}{2\sqrt{2}}\ |q_0|\ \frac{R}{R_H}\ H_0 \quad (A.3)
\end{split}
$$

The drift is the same for every planet, because the fractional perturbation $`x`$ and the orbital period both grow as the $`3/2`$ power of the orbital radius.
With $`q_0 \approx -0.53`$ it is about $`0.008\ (R/R_H)`$ $`\mathrm{mas\ yr^{-1}}`$, the value that Section 9.3 compares with the ephemerides.

## Appendix B. Bends of the Shell, With Inertia and Under the Constraints

This appendix derives two results on bends of the shell, one for a bend with inertia and one for a bend under the constraints.
A deviation of the shell of radius $`R`$ consists of a normal displacement $`h`$ and a tangential displacement $`\nabla\psi + \boldsymbol{\xi}`$, with $`\boldsymbol{\xi}`$ divergence-free.
A normal displacement stretches every tangent direction of the shell by $`h/R`$, so the membrane strain is

$$
\begin{split}
\varepsilon_{ij} = \nabla_i\nabla_j\psi + \tfrac{1}{2}(\nabla_i \xi_j + \nabla_j \xi_i) + \frac{h}{R}\ g_{ij} \quad (B.1)
\end{split}
$$

The divergence-free part has a traceless strain, so its energy, $`\mu_0\ \varepsilon_{ij}\varepsilon_{ij}`$, is never negative, and it decouples from the scalar part.
The energy density of the scalar part, $`\tfrac{1}{2}\lambda(\varepsilon_{kk})^2 + \mu_0\ \varepsilon_{ij}\varepsilon_{ij}`$ with $`\lambda = -2\mu_0`$, is integrated over the shell with the identity

$$
\begin{split}
\int \nabla_i\nabla_j\psi\ \nabla_i\nabla_j\psi\ dV = \int (\nabla^2\psi)^2\ dV - \frac{2}{R^2}\int |\nabla\psi|^2\ dV \quad (B.2)
\end{split}
$$

which holds on a three-sphere of radius $`R`$, whose Ricci tensor is $`2g_{ij}/R^2`$.
For a harmonic with $`\nabla^2\psi = -k^2\psi`$, where $`k^2 = \ell(\ell+2)/R^2`$, and with the tangential amplitude $`\varphi = k\psi`$, the energy per unit volume is

$$
\begin{split}
W = \frac{\mu_0}{R^2}\left(-6h^2 + 4kR\ h\varphi - 2\varphi^2\right) = -\tfrac{2}{3}\mu_0\ e_{\text{v}}^2 + \tfrac{2}{3}\mu_0\ \frac{(\ell-1)(\ell+3)}{R^2}\ \varphi^2 \quad (B.3)
\end{split}
$$

where $`e_{\text{v}} = 3h/R - k\varphi`$ is the elastic dilation.
The first term holds the negative bulk modulus, and the second, the shear energy, holds the tangential amplitude alone.

The first result is the instability that an inertial bend would have.
Since $`1 + k^2R^2 = (\ell + 1)^2`$, the form's eigenvalues are $`-2(\ell + 3)\mu_0/R^2`$ and $`2(\ell - 1)\mu_0/R^2`$.
The first is negative for every $`\ell`$, and the second vanishes at $`\ell = 1`$, the rigid translation of the shell.
If both motions had the deviations' inertia $`u_0/c^2 = \mu_0/c^2`$ of Section 3.2, the unstable combination of bend and tangential flow would grow at the rate $`\omega`$ given by

$$
\begin{split}
\omega^2 = \frac{4c^2}{R^2}(\ell + 3) \approx \frac{4c^2k}{R} \quad (B.4)
\end{split}
$$

where the approximation holds for $`kR \gg 1`$, and the uniform shell adds no prestress because the balance of Equation 12 holds.
At $`R = 31.6\ R_H`$ the rate exceeds $`H_0`$ for $`\ell \ge 247`$, that is, for wavelengths shorter than about 3.6 Gpc.
Bending does not change this result.
The shear modulus sets the coefficient of the bending energy, but its form at $`M = 0`$ restores nothing at short wavelength.
The strain varies linearly through the thickness $`L`$, and at $`\lambda = -2\mu_0`$ the bending energy density is $`(\mu_0 L^2/12)[\delta b_{ij}\delta b_{ij} - (\delta b_{kk})^2]`$, where $`\delta b_{ij}`$ is the change of the shell's extrinsic curvature in the bulk.
In flat space the quadratic part of this energy integrates to zero at every wavenumber, and on the shell it contributes curvature terms smaller than the membrane energy by a factor of order $`L^2k/R`$.

The second result is the evolution that the constraints give a bend instead.
Relative to the uniform rate of strain $`H g_{ij}`$, a deviation with the fractional amplitude $`\Xi = h/R`$ adds the rate of strain $`\delta K_{ij} = \nabla_i\nabla_j\dot\psi + \dot\Xi\ g_{ij}`$, with the rates taken in the frame that expands with the shell.
The irrotational motion has no momentum density, so with uniform content the momentum constraint is $`\nabla_j\delta K_{ij} - \nabla_i\delta K_{kk} = 0`$.
On the three-sphere $`\nabla_j\nabla_j\nabla_i\dot\psi = \nabla_i\nabla^2\dot\psi + (2/R^2)\nabla_i\dot\psi`$, so the constraint reduces to $`\nabla_i(2\dot\psi/R^2 - 2\dot\Xi) = 0`$ and determines the irrotational displacement with the bend at every degree:

$$
\begin{split}
\dot\psi = R^2\ \dot\Xi \quad (B.5)
\end{split}
$$

At $`\ell = 1`$ the rate of strain then vanishes, since $`\nabla_i\nabla_j Y = -(Y/R^2)\ g_{ij}`$ for a harmonic $`Y`$ of that degree.
An $`\ell = 1`$ motion is therefore a rigid translation of the shell, which changes neither its shape nor its curvature, and the combination that elasticity would amplify at $`\ell = 1`$ does not arise.
For $`\ell \ge 2`$ the bend changes the shell's intrinsic scalar curvature by $`\delta\mathcal{R} = 4(\ell - 1)(\ell + 3)\ \Xi/R^2`$ and the trace of the rate of strain by $`\delta K_{kk} = -(\ell - 1)(\ell + 3)\ \dot\Xi`$.
The Hamiltonian constraint with uniform content, $`\delta\mathcal{R} + (4H/c^2)\ \delta K_{kk} = 0`$, then gives

$$
\begin{split}
\dot\Xi = \frac{c^2}{HR^2}\ \Xi = |\Omega_k|\ H\ \Xi \quad (B.6)
\end{split}
$$

A bend absent at nucleation therefore stays absent.
A congenital bend's fractional amplitude stays almost constant, growing at $`10^{-3}\ H`$ or less, one e-fold in about $`1.5\times10^{13}`$ years at $`R = 31.6\ R_H`$.
Its material moves with the homothety to within the fraction $`|\Omega_k|`$, so the bend slips against the static reservoir at $`(1 + |\Omega_k|)\ \dot R`$ times its slope.
That slip, the tangential part of the homothety together with the irrotational motion $`\nabla\dot\psi`$, is the gradient of a function on the shell, so under the Background Datum postulate it exerts no traction.

Zero slip, which the static fields of matter exclude, would require instead $`\dot\psi = -HR^2\Xi`$, and the momentum constraint would then give $`\dot\Xi = -H\Xi`$.
The material would move along the normal at a speed $`v_\perp`$, so its rate of strain would be $`K_{ij} = v_\perp b_{ij}`$, where $`b_{ij}`$ is the shell's extrinsic curvature in the bulk.
By the Gauss equation the intrinsic scalar curvature is $`\mathcal{R} = (b_{kk})^2 - b_{ij}b_{ij}`$, so the Hamiltonian constraint with the content's density $`\rho`$ would read

$$
\begin{split}
\mathcal{R}\left(1 + \frac{v_\perp^2}{c^2}\right) = \frac{16\pi G}{c^2}\ \rho + \frac{6H_{\text{dS}}^2}{c^2} \quad (B.7)
\end{split}
$$

For the round shell, with $`v_\perp = \dot R`$ and $`\mathcal{R} = 6/R^2`$, this is Equation 14.
For a bend of degree $`\ell \ge 2`$ with uniform content it gives

$$
\begin{split}
4(\ell - 1)(\ell + 3)\left(\frac{1}{R^2} + \frac{H^2}{c^2}\right)\Xi = 0 \quad (B.8)
\end{split}
$$

No such bend can exist.
By Equation B.7, a static field held at zero slip would keep only the fraction $`1/(1 + \dot R^2/c^2)`$ of the curvature that its source produces in General Relativity, $`1.0\times10^{-3}`$ at $`R = 31.6\ R_H`$.

With matter present a congenital bend is not inert.
Matter at rest in the fabric dilutes at the local rate, so its density contrast, $`\delta\rho/\bar\rho`$, changes at the rate $`-\delta K_{kk}`$, and

$$
\begin{split}
\frac{d}{dt}\frac{\delta\rho}{\bar\rho} = (\ell - 1)(\ell + 3)\ |\Omega_k|\ H\ \Xi = \left[(kR_H)^2 - 3|\Omega_k|\right] H\ \Xi \quad (B.9)
\end{split}
$$

In terms of the wavenumber the bend changes the intrinsic curvature by $`\delta\mathcal{R} = 4(k^2 - 3/R^2)\ \Xi`$, as a curvature perturbation of amplitude $`\Xi`$ does in the standard model.
The contrast then grows with the scaling, $`(kR_H)^2 H\Xi`$, with which such a perturbation seeds structure, so the observed isotropy bounds the amplitude at about $`10^{-5}`$.
The numbers of Section 8.2 take $`R = 31.6\ R_H`$.

## Acknowledgments

In accordance with the research-integrity guidelines of the Committee on Publication Ethics, the authors disclose the following uses of artificial-intelligence (AI) tools, neither of which meets the criteria for authorship.
Gemini 1.5 Pro, a Google model, was used during the initial compilation of the manuscript as a language-editing and structural aid.
Claude, an Anthropic model, was used, under the direction of the corresponding author, to conduct technical reviews of the drafts and to assist in their revision.
This assistance included identifying an inconsistency in an earlier, kinematic formulation of the expansion law and proposing the finite-growth reformulation that the paper adopts.
It also included drafting portions of the derivations, analyses and text throughout the paper, and the scripts that check them, under iterative direction.
The core physical thesis, the Cosmic Fabric Model, and the open-system thermodynamic framework are the authors' own.
The human authors critically evaluated, tested, and verified all AI-assisted derivations and text and made all research and editorial decisions.
They maintain full ethical and legal accountability for the accuracy, originality, and integrity of the presented work.

## Declarations

### Funding

The authors declare that no external funding was received for this study.

### Conflict of interest

The authors have no relevant financial or non-financial interests to disclose.

### Data availability

No datasets were generated or analyzed during the current study.
The observational values that the paper uses are taken from the publications it cites.

## References

[1] T. G. Tenev and M. F. Horstemeyer, *Int. J. Mod. Phys. D* **27**, 1850083 (2018).

[2] T. G. Tenev and M. F. Horstemeyer, *Int. J. Mod. Phys. D* **28**, 1950096 (2019).

[3] A. D. Sakharov, *Sov. Phys. Dokl.* **12**, 1040 (1968).

[4] T. Jacobson, *Phys. Rev. Lett.* **75**, 1260 (1995).

[5] G. E. Volovik, *The Universe in a Helium Droplet* (Oxford University Press, 2003).

[6] H. Kleinert, *Gauge Fields in Condensed Matter* (Vol. 2: Stresses and Defects) (World Scientific, 1989).

[7] D. Izabel, *Time and Space* **1**, 5 (2025).

[8] G. Green, *Trans. Camb. Philos. Soc.* **7**, 1 (1838).

[9] W. Thomson (Lord Kelvin), *Philos. Mag.* **26**, 414 (1888).

[10] F. W. Hehl and C. Kiefer, *Gen. Relativ. Gravit.* **50**, 8 (2018).

[11] T. G. Tenev, "The aether lineage: material theories of space, their failure modes, and their transferable results," Zenodo preprint (2026), doi:10.5281/zenodo.22101597.

[12] L. Onsager, *Phys. Rev.* **37**, 405 (1931).

[13] E. K. Rodriguez, A. Hoger and A. D. McCulloch, *J. Biomech.* **27**, 455 (1994).

[14] A. Goriely, *The Mathematics and Mechanics of Biological Growth* (Springer, 2017).

[15] D. Ambrosi *et al.*, *J. Mech. Phys. Solids* **59**, 863 (2011).

[16] R. S. Lakes and W. J. Drugan, *J. Mech. Phys. Solids* **50**, 979 (2002).

[17] R. D. Mindlin, *Arch. Ration. Mech. Anal.* **16**, 51 (1964).

[18] R. Abeyaratne and J. K. Knowles, *Evolution of Phase Transitions: A Continuum Theory* (Cambridge University Press, 2006).

[19] P. N. Patrone, T. L. Einstein and D. Margetis, *Surf. Sci.* **625**, 37 (2014).

[20] M. Uwaha, *Prog. Cryst. Growth Charact. Mater.* **62**, 58 (2016).

[21] W. K. Burton, N. Cabrera and F. C. Frank, *Philos. Trans. R. Soc. Lond. A* **243**, 299 (1951).

[22] R. Arnowitt, S. Deser and C. W. Misner, *Gen. Relativ. Gravit.* **40**, 1997 (2008).

[23] B. Carter and H. Quintana, *Proc. R. Soc. Lond. A* **331**, 57 (1972).

[24] M. Karlovini and L. Samuelsson, *Class. Quantum Grav.* **20**, 3613 (2003).

[25] B. Ryden, *Introduction to Cosmology* (2nd ed., Cambridge University Press, 2017), pp. 144–149.

[26] A. Einstein, *Sitzungsber. K. Preuss. Akad. Wiss.* **1917**, 142 (1917).

[27] É. Cartan, *Bull. Soc. Math. France* **47**, 125 (1919); **48**, 132 (1920).

[28] Planck Collaboration, *Astron. Astrophys.* **641**, A6 (2020).

[29] DESI Collaboration, *Phys. Rev. D* **112**, 083515 (2025).

[30] T. M. Davis and C. H. Lineweaver, *Publ. Astron. Soc. Aust.* **21**, 97 (2004).

[31] E. Kiritsis and G. Kofinas, *Nucl. Phys. B* **821**, 467 (2009).

[32] T. G. Tenev and M. F. Horstemeyer, *Rep. Adv. Phys. Sci.* **2**, 1850011 (2018).

[33] D. J. Bammann, M. L. Chiesa, M. F. Horstemeyer and L. I. Weingarten, in *Structural Crashworthiness and Failure*, edited by N. Jones and T. Wierzbicki (Elsevier Applied Science, 1993), pp. 1–54.

[34] M. F. Horstemeyer, *Integrated Computational Materials Engineering (ICME) for Metals: Using Multiscale Modeling to Invigorate Engineering Design with Science* (John Wiley & Sons, 2012).

[35] J. D. Eshelby, *Proc. R. Soc. Lond. A* **241**, 376 (1957).

[36] E. V. Pitjeva and N. P. Pitjev, *Mon. Not. R. Astron. Soc.* **432**, 3431 (2013).

[37] S. Weinberg, *Rev. Mod. Phys.* **61**, 1 (1989).

[38] P. J. E. Peebles and B. Ratra, *Rev. Mod. Phys.* **75**, 559 (2003).

[39] S. M. Carroll, *Spacetime and Geometry: An Introduction to General Relativity* (Addison-Wesley, 2004).

[40] S. Nadeem, S. T. Hussain and C. Lee, *Braz. J. Chem. Eng.* **30**, 619 (2013).

[41] H. Bondi and T. Gold, *Mon. Not. R. Astron. Soc.* **108**, 252 (1948).

[42] F. Hoyle, *Mon. Not. R. Astron. Soc.* **108**, 372 (1948).

[43] M. Ryle and R. W. Clarke, *Mon. Not. R. Astron. Soc.* **122**, 349 (1961).

[44] A. A. Penzias and R. W. Wilson, *Astrophys. J.* **142**, 419 (1965).

[45] LIGO Scientific, Virgo and KAGRA Collaborations, *Phys. Rev. D* **112**, 084080 (2025).

[46] M. Milgrom, *Astrophys. J.* **270**, 365 (1983).

[47] B. Famaey and S. S. McGaugh, *Living Rev. Relativ.* **15**, 10 (2012).

[48] T. G. Tenev and M. F. Horstemeyer, *Int. J. Mod. Phys. D* **28**, 1950082 (2019).
