# The Dark-Matter Effect in the Cosmic Fabric Model. II. The Field Theory and the Kinetics of the Law for Galaxies

**Document Metadata**

| | |
|---|---|
| **Store** | public-portfolio |
| **Publication** | Preprint, Zenodo, 2026 |
| **Published** | 2026-12-05 (Zenodo v2) |
| **DOI / URL** | https://doi.org/10.5281/zenodo.24533993 — concept DOI, cite this one for all versions; this version is 10.5281/zenodo.24876351 |
| **Licence** | CC BY 4.0 |
| **Cite as** | T. G. Tenev, "The dark-matter effect in the Cosmic Fabric Model. II. The field theory and the kinetics of the law for galaxies," Zenodo, preprint, 2026, doi: 10.5281/zenodo.24533993. |
| **Converted from** | research-workbench `cfm-dark-sector/cfm-dme-2.md`, commit `fb18da4f` (v40) — the Markdown from which the deposited PDF was built |

---

**T. G. Tenev**\*

\* Corresponding author: Tichomir G. Tenev, Ph.D., ticho@tenev.com

## Abstract

We complete the algebraic galaxy-scale boost law that Paper I derives from the renewal of a growing elastic space in the Cosmic Fabric Model, deriving its field theory and kinetics and computing its material constant for an example microstructure.
To explain the regularity that modified Newtonian dynamics (MOND) describes, such a law must hold beyond spherical symmetry and produce lensing from the same field.
Adding three identifications and no postulate, we homogenize the crimped microstructure into a strain-transmission tensor, derive a relaxation time and simulate avalanche kinetics on a lattice.
With each new layer taken as laid across the flux that the tensor transmits, the tensor's axis aligns with the field, a fixed point stable for a uniform axis.
Once aligned, the field equation, well posed wherever the tensor is bounded and positive, is that of the aquadratic-Lagrangian theory.
Lensing equals the dynamics at linear order, in static fields by Paper I and in changing fields by the same law on each slice, with the transverse momentum constraint left open.
Below the catchment length, a renewal event's range of sensing, the Solar System and wide binaries keep their own fields Newtonian, while MOND predicts anomalies.
In disks the full solution departs from the algebraic relation by 0.06 dex rms and fits the rotation curves worse by 1.7 to 2.0 standard deviations, as do MOND's interpolation functions solved in full.
Solved alike on the Newtonian field computed here, MOND's simple function fits better than the law by 2.7 standard deviations, and on the field tabulated with the rotation curves by 0.7.
These preferences fall below one standard deviation with stellar priors centered 20 percent higher, at the edge of their normalization's uncertainty.
There residual-slope tests still disfavor the full departure at about two standard deviations and a comparison with noiseless curves of the full solution at 3.3 to 3.8.
The equilibration time lies between an adopted $`10^3`$ yr, setting a floor of 58 pc on the catchment length, and a derived $`5.1\times10^4`$ yr.
Globular clusters with rich kinematics show no rise with the boost that an ambient-stretch coupling would give them, a slope of $`-0.20 \pm 0.08`$ against $`+1`$.
Ultra-faint dwarfs show dispersions an order of magnitude and more above the screened prediction, a surplus the law does not supply.
At a stand-in trigger scale a simulated unit, selected to match a scale of $`0.95\times10^{-10}\ \mathrm{m\ s^{-2}}`$, has a free volume of 0.188 and a divisor of 5.81, inside Paper I's 68 percent ranges, a consistency check only.
Composite mechanics and glass physics extend here to galaxy dynamics, whose acceleration scale rests on constants of the kinds measured in glasses.

## 1. Introduction

The rotation curves of disk galaxies follow a near-deterministic function of the visible baryons.
In the Spitzer Photometry and Accurate Rotation Curves (SPARC) database [1], thousands of measurements fall on one curve, the radial-acceleration relation [2], with an intrinsic scatter below 0.057 dex and no second parameter [3].
The intrinsic scatter is the spread of the points about the curve that their measurement errors do not explain, and its small size means that the baryons set the acceleration of each orbit almost point by point.
The central-density relation behaves alike [4].
The single acceleration scale, $`a_0 \approx 1.2\times10^{-10}\ \mathrm{m\ s^{-2}}`$, lies within tens of percent of $`cH_0/2\pi`$, where $`H_0`$ is the present expansion rate [5].
Modified Newtonian dynamics (MOND), proposed by Milgrom [6], describes this regularity without explaining it.
In its field theories, the aquadratic-Lagrangian theory (AQUAL) of Bekenstein and Milgrom [7] and the quasi-linear formulation of Milgrom (QUMOND) [8], the interpolation function and the scale enter as inputs.

The Cosmic Fabric Model treats space as a thin elastic solid, termed the fabric [9].
In its open-system form the fabric grows from a precursor through a two-way exchange, the renewal, whose small net is cosmic expansion [10].
Paper I [11] derives from the steady state of that renewal an algebraic law for galaxies, the renewal growth boost law.
A threshold drawn at each renewal event selects between the renewal's two modes, after athermal transformations in solids.
In one of the two modes, roughening, an event folds excess length into the fabric's material as a crimp, which lowers the conductivity of the static field, so circular orbits interpret it as extra mass.
In spherical symmetry the law has the deep-MOND exponent of $`-1/2`$ and an interpolation function equal to MOND's simple function with an exponential hardening.
Its scale relates to the de Sitter rate, the rate at which the fabric would grow if it held no matter, through two identifications, correspondences with behaviors that the laboratory measures in ordinary materials.
A system smaller than the catchment length, the range over which a renewal event senses the field, keeps its own field Newtonian.

The boost law's source is defined by the relation of mass to the fabric's material, as in Paper I.
Sessile mass is at rest in the fabric's material and thins as the fabric grows.
It moves with the expansion, as comoving matter does, and it has two parts, ordinary matter and a larger dark part, the dark sessile mass.
The cosmic proportion is the proportion of ordinary matter to dark sessile mass with which the fabric was formed.
It is one ratio throughout the fabric, and ordinary matter in that proportion is sessile.
Gathered mass is the part of the mass at a place in excess of the cosmic proportion, and it holds together while the fabric grows through it.
A body is a concentration of matter that exceeds the cosmic proportion and holds together against the fabric's growth.
A body's gathered mass is its matter in excess of the cosmic proportion, and where its stars and gas lie the gathered mass is nearly all of its mass, since the sessile mass there is negligible.
The law's source is gathered mass, the stars and the gas of bodies, while the dark sessile mass, uniform on the scales tested here, enters only through its mean density.
The law applies to bodies below a host halo mass of about $`10^{13}`$ solar masses, the mass threshold of Paper I's §2.2.

This paper is the second of four on the dark-matter effect in the Cosmic Fabric Model.
The first source is the boost that the renewal gives the field of gathered mass.
Paper I derives it as a law with one fitted constant and tests the law on rotation curves, and this paper completes the law into a field theory and derives its kinetics.
Paper III [12] limits the law to bodies by one rule and gives the radius at which a body's boost ends.
Paper IV [13] treats the second source, the unboosted field of sessile mass, on the cosmic web and beside the dark mass of groups and clusters.

Three needs remain after Paper I.
An algebraic law cannot hold exactly in a disk's midplane [14], so the boost law needs a well-posed field equation beyond spherical symmetry.
Weak lensing of isolated galaxies extends the relation by about two decades in acceleration [15, 16], so lensing must follow from the same field in changing fields as well as static ones.
The law's material constant, the free volume, follows in Paper I from the fitted scale, whereas a material theory should compute it.
Our review of MOND [17] also asks what suppresses the effect at high acceleration and what an account predicts for wide binaries, where MOND with the external-field effect predicts an anomaly.
Paper I supplies both, through the hardening and through the null of its screen.

We meet the three needs with three identifications of our own, the self-noise closure stated as a requirement, and no further postulate.
Homogenizing the crimped microstructure gives a transmission tensor whose axis, with a new layer laid across the transmitted flux, aligns with the field, a fixed point that is stable where the axis is uniform.
On that aligned state the field equation is exact AQUAL, with lensing equal to dynamics in changing fields.
The kinetics give a relaxation time, a kinetic window whose adopted fast edge places a floor of 58 pc on the catchment length, and a residence screen in small, fast systems.
A lattice simulation of one candidate unit, a rod of four sites, checks the free volume for consistency, since the unit was selected against a divisor window.
Papers I and II divide the boost law as mechanics divides statics from kinetics, Paper I treating the balance and this paper how fast a disturbed stretch returns to it.
Section 2 summarizes the model of Paper I, §§3 to 5 derive the field theory, the kinetics and the free volume of the example unit, §6 tests them, and §7 collects the results, open problems and falsification criteria.

## 2. The model of Paper I in brief

Paper I derives the boost law from three statements about the renewal around a body, which its §3 states.
A body's field guides the renewal, each event being guided with probability $`1 - e^{-x_s}`$, where $`x_s = g/(cH_{\rm dS})`$ is the field of the gathered mass in units of the de Sitter acceleration.
This form holds at the counting factor of unity that Paper I identifies.
A guided event smooths, re-laying a layer in alignment and removing its excess, whereas an unguided event roughens, adding a free volume $`\delta_{\text{fv}}`$ to its layer.
The excess lies along the field as folded material path that rulers and clocks do not register, since it displaces no point of the fabric.
It lowers the conductivity of the static field along the layers, so the boost equals one plus the mean excess.
Because the boosted field is the field that guides the renewal, the loop closes on it and yields the law.
Balancing per event the excess that roughening adds against that which smoothing removes gives the steady state, Paper I's Eq. (5):

$$\begin{aligned} (1 - \phi)\ \delta_{\text{fv}} &= \phi\ (\bar\ell' - 1) \\
\therefore\quad \bar\ell' - 1 &= \delta_{\text{fv}}\ \frac{\mathcal{U}}{\mathcal{G}(X)}, \qquad \frac{\mathcal{G}}{\mathcal{U}} = e^{\lambda X} - 1, \qquad \lambda = \ln(1+\delta_{\text{fv}}) \end{aligned} \quad (1)$$

where $`\phi = 1 - e^{-\lambda X}`$, with $`\lambda X = \kappa x_s`$, is the guided share, $`\bar\ell'`$ the stretch, $`\mathcal{G}`$ and $`\mathcal{U}`$ the rates of smoothing and roughening per renewal domain, the region that one event re-lays, and $`X = g/a_0`$ the drive in MOND's units.
The steady state, $`\nu = \bar\ell'`$, gives the boost law and its scale, Paper I's Eqs. (8) and (10):

$$\nu(X) = 1 + \frac{\delta_{\text{fv}}}{e^{\lambda X} - 1}, \qquad a_0 = \frac{cH_{\rm dS}}{\mathcal{D}}, \qquad \mathcal{D} = \frac{\kappa}{\ln(1+\delta_{\text{fv}})} \quad (2)$$

with $`\nu`$ the boost, $`\mu = 1/\nu`$ the interpolation function, $`H_{\rm dS} = \sqrt{\Omega_\Lambda}\ H_0`$ the de Sitter rate, $`\kappa`$ the counting factor and $`\mathcal{D}`$ the divisor.
The boost at a baryonic field $`Y = g_N/a_0`$ follows from solving $`Y = X\mu(X)`$, and the steady-state field equation, Paper I's Eqs. (6) and (12), is

$$\partial_i\big(C^{ij}\ \partial_j\Phi\big) = 4\pi G\hat\rho, \qquad C^{ij} = \bar\ell'^{-1}\ \hat n^i\hat n^j + \bar\ell'\ \big(\delta^{ij} - \hat n^i\hat n^j\big), \qquad \bar\ell' = \nu(\lvert\nabla\Phi\rvert/a_0) \quad (3)$$

with $`C^{ij}`$ the conductivity tensor, $`\Phi = -c^2\varepsilon`$ the lapse potential, $`\varepsilon`$ the actual strain, $`\hat n`$ the stretch axis and $`\hat\rho`$ the gathered mass per unit volume as rulers measure it.
The source equation beneath Eq. (3) is derived only outside a single spherical body [10], a limit that §7 states, and Appendix A.1 checks the tensor against the covariant inclusion postulate of Tenev and Horstemeyer [18].

Since no thermal bath exists, the agitation that drives roughening is the mechanism's own mechanical noise, and the self-noise closure requires it to supply the energy that the exchange with the precursor draws.
Section 5 derives from that closure the marginal identity, evaluating each event's misfit energy as an Eshelby inclusion [19], and with Paper I's $`\kappa = 1`$ Eq. (2) becomes the scale relation of its Eq. (11):

$$Z\ \delta_{\text{fv}}^2 = 2, \qquad Z = Z_1\ A, \qquad \mathcal{D}\ \ln(1+\delta_{\text{fv}}) = 1 \quad (4)$$

where $`Z_1 = (\varepsilon_u/\delta_{\text{fv}})^2`$ is the bare noise sum, one when a unit's expressed dilation $`\varepsilon_u`$ takes the full free volume, and $`A`$ is the avalanche amplification of the interface [20].
Paper I fits the algebraic relation to 153 SPARC rotation curves with one fitted constant, the scale, at $`(0.97 \pm 0.07)\times10^{-10}\ \mathrm{m\ s^{-2}}`$ with galaxy-clustered errors.
Equation (2) turns it into a free volume of 0.20 at $`H_0 = 67.4`$ km/s/Mpc and 0.18 at 73 km/s/Mpc, and derived quantities are evaluated at 0.19.
A two-constant fit gives a free volume of 0.30 while improving $`\chi^2`$ by only $`3.9 \pm 9.7`$, so the rotation curves do not separate the two.
At a free volume of 0.19 with $`Z_1 = 1`$ the marginal identity needs $`A \approx 55`$, and divisors are quoted relative to $`H_{\rm dS}`$, with $`\Omega_\Lambda = H_{\rm dS}^2/H_0^2 = 0.6847`$ taken from the flat fit of the standard model [21].

Paper I's §5.1 sums up the boost law's four postulates and nine identifications and the results that rest on each.
We add three identifications, on the direction of a new layer, the first laying of a layer in a renewal domain, and the free volume, which §§3.1, 4.1 and 5 state.
We grade each result by its model.
A result at transport strength is exact for the field conducted through the fabric averaged over many layers, but it is not shown for the discrete units themselves.
One at simulation strength holds in the lattice simulation of Appendix B.
A result is estimated when it rests on an illustration or an order of magnitude.
Table 1 lists the inputs that this paper adds, and Appendix C extends Paper I's notation with the recurring symbols.

We keep the terms and symbols that Paper I defines in its §§2.1 and 3 to 3.7.
Paper I's Appendix A gives the counting factor's menu of four values, 1/3, 2/3, 1 and 2.
The screen compares, by convention, a system's radius, for a stellar system its circularized half-light radius, with the catchment length.
The separate-lattice architecture, which Paper I's §3.1 cites as one realization that meets its requirements on the fabric's parts, makes the fabric one material of three sectors, which Figure 1 draws.
Its discrete orientational sector holds the template, the aligned arrangement in which neighboring units share one orientation, together with the template's packing errors.

![A cross-section of one example arrangement of the fabric's three sectors](https://figures.tgtenev.com/tenev2026-dark-matter-effect-ii/zenodo-v2/architecture-example.svg)

**Figure 1.** An example arrangement of the separate-lattice architecture: the shear continuum bearing the shear load, the orientational sector of discrete units, and the lattice of cells along whose links light travels.
Ticks mark the orientations of the template's units, uniform where aligned and mixed within a roughened patch bounded by walls across which neighboring units disagree.
The links of the amorphous lattice of cells span several units and cross the patch without bending, and a charged fault of that lattice is a particle of ordinary matter.
The shapes are illustrative.

**Table 1.** *The inputs that this paper adds to those of Paper I, with their status and value or form, followed in brackets by the section that states each.*

| Input | Status | Value or form<br>[Section] |
|---|---|---|
| direction of a new layer in a changing field | identified, and favored over the gradient rule by the inner residuals of 32 strongly boosted galaxies | across the flux<br>[§3.1, App. A] |
| lasting excess only where a layer stands | identified | no lasting excess until a smoothing lays the layer<br>[§4.1, App. B] |
| the free volume as the self-organized value of the marginal identity | identified, the identity following from the self-noise closure, a stated requirement | $`\delta_{\text{fv}} = \sqrt{2/Z}`$<br>[§5] |
| at least one renewal event per domain in each memory time | required by the self-noise closure | $`n = \varepsilon_e^\ast/b \geq 1`$<br>[§4.1] |
| remaining tensorial part of the spatial metric, gravitational waves included | attributed, not derived | elastic shear of the lattice of cells<br>[§3.3] |
| conditions on the architecture | stated, not derived | the units' natural volume uncoupled from static strain of the shear continuum; a statistically isotropic amorphous lattice of cells whose wave speeds stay at $`c`$<br>[§3.4] |
| rest frame of the fabric's material | adopted, whether the model meets the bounds on a preferred frame being open | the frame of the microwave background<br>[§3.5] |
| fast edge of the equilibration time | adopted, since no datum sets it from below | $`10^3`$ yr, a floor of 58 pc on the catchment length<br>[§§4.1 and 4.2] |
| locality ceiling of the catchment length | estimated from the point-by-point locality of the radial-acceleration relation | 3 kpc or below, which sets the slow edge of $`5.1\times10^4`$ yr<br>[§4.1] |
| unit of the example microstructure | a premise, the unit expressing its full free volume, with the shape selected against the divisor window of 5.70 to 6.19, which a scale of $`0.95\times10^{-10}\ \mathrm{m\ s^{-2}}`$ gives at 67.4 and 73 km/s/Mpc | $`Z_1 = 1`$; the rod of four sites<br>[§5, App. B] |
| trigger scale, delivery of energy and laying rule in the simulation | the trigger scale open, the delivery and the laying rule adopted | a stand-in of 0.01 of a primary event's kick energy; six equal kicks to the nearest neighbors, in place of the long-range Eshelby kicks, and random addition throughout the bulk<br>[§5, App. B] |

## 3. The field theory beyond spherical symmetry

Paper I solves Eq. (3) in spherical symmetry.
For other geometries we derive the transmission tensor from the crimped microstructure, obtain the field equation on the aligned state, and establish lensing in fields that change.
Sections 3.4 and 3.5 then state what the field theory requires of the separate-lattice architecture and where it places the fabric's rest frame.

### 3.1 The transmission tensor of the crimped microstructure

At transport strength, homogenization makes the coarse-grained operator of the crimped microstructure, the transmission tensor, equal to the uniaxial conductivity of Eq. (3), as Appendix A derives by path counting.
A layered laminate attains the two coefficients of Eq. (3), the Wiener bounds of homogenization [22], since series path lengths add along the normal and parallel cross-sections add across it.
By estimate the lattice of cells, which bears the waves, must stay uncrimped, since crimp there would refract light through angles of order one.
The tensor therefore reweights only the static readout of a crimped region, the operator of both metric potentials, while radiative waves cross the region at $`c`$ along the straight lattice of cells.

Because each layer keeps its own count of roughenings, the stored excess is uneven.
Under the scale-selective coupling of Paper I's §3.7 the stretch in the tensor is one plus the mean excess over a volume one catchment length across, which by Appendix B holds at least 6,050 domains.
Appendix A.2 estimates the residual variation of the field, at most 0.5 percent at the Sun and 1.3 percent at a boost of 30 for the largest domains that the avalanches allow.

The local axis $`\hat n`$ of a domain is the normal of the layer that its last smoothing laid.
In Paper I's static treatment the layers lie across the field sensed over one catchment length.
Where the stored axis and the gradient need not coincide, we adopt as an identification that each smoothing lays its new layer across the transmitted flux, $`C^{ij}\partial_j\Phi`$, whose divergence local matter alone sets.
Its material counterpart is rafting in nickel superalloys, whose precipitate plates lie across an applied tensile stress [23], as enclosed mass sets the flux here.
In uniaxial loading stress and strain are coaxial, so the material counterpart does not tell flux from gradient, while in any static aligned configuration axis, gradient and flux are collinear and both rules give the same fields.

Within the tightened kinetic window of Table 2, set by $`\ell_c \lesssim 200`$ pc, a domain keeps its axis between smoothings for 1,200 to 4,100 yr at the crossover field and $`2.7\times10^4`$ to $`9.3\times10^4`$ yr at a boost of 28.
The boost law gives a boost of 28 about 200 kpc from a galaxy of baryonic mass $`10^{10.57}\ M_\odot`$.
With $`T`$ the mean interval between smoothings, the axis pattern round a body moving at speed $`v`$ lags it by about $`2vT`$ times 0.85 to 0.92, at first order by Appendix A.3.
The lag stays local rather than growing with the halo, and round a lens of baryonic mass $`10^{10.57}\ M_\odot`$ moving at 300 km/s it is at most 0.03 percent of the radius between 100 kpc and 1 Mpc.
Among the 32 SPARC galaxies whose innermost point the law boosts by more than 5, moving at an estimated 515 to 694 km/s through the fabric, the lag stays below the radius at every innermost point.
It leaves 91 percent or more of the boost there at the central values of the kinetics and speeds, and at least 69 percent at the most exposed, at DDO 64.

Galaxy kinematics favor laying a new layer across the flux over laying it across the interior gradient of a freshly smoothed domain, which points partway between the field and the flux.
The gradient rule would turn the axes only partly toward a moving source at each smoothing, giving a lag of $`2vT\bar\ell'`$ times $`\tfrac12\ln(R_{\text{out}}/r)`$, which grows with the halo's outer radius.
At the same points that lag would exceed a tenth of the radius at 22 to 32 of the galaxies and the radius itself at 3 to 20.
The innermost residuals would then fall with the lag, whereas their slope on the predicted fall is $`0.14 \pm 0.20`$, against 1 for the gradient rule and 0 for the flux rule.
The gradient rule's central prediction is therefore excluded at three to four standard deviations in the frame of the microwave background, and Appendix A.5 gives the test's limits and its rerun with speeds relative to the local flow.

### 3.2 The aligned state and exact AQUAL

Where the layer axis is uniform, alignment with the field is a stable fixed point of the renewal under the flux rule.
One smoothing aligns the layer normal with the flux and removes a small angular perturbation, as Appendix A.3 shows.
Around a localized mass the axis pattern is radial rather than uniform, and stability against a rigid translation of the whole radial pattern remains open.
Beyond about two source radii, field and flux both bend toward the displaced axes.
On the aligned state the transmitted flux is $`\bar\ell'^{-1}\nabla\Phi`$, and Eq. (3) becomes Paper I's Eq. (13), exact AQUAL with Paper I's interpolation function, coarse-grained at the catchment length:

$$\nabla\cdot\big[\mu(\lvert\nabla\Phi\rvert/a_0)\ \nabla\Phi\big] = 4\pi G\hat\rho \quad (5)$$

This equation governs the lapse potential, and by Paper I's shared local law the potential of the spatial curvature obeys the same equation.
On the aligned state, where Eq. (3) reduces to Eq. (5), the conservation theorems of momentum and angular momentum of Bekenstein and Milgrom [7] apply.
Off alignment the stored axis depends on position and history, so a lagging axis pattern can exchange momentum with its source, an exchange that remains to be bounded.
The external-field effect operates literally, since the field of all the gathered mass around a system sets the drive.
The boost enters as a constitutive conductivity rather than a modified force, so the objection that algebraic force laws break conservative motion does not arise.
Standard elliptic regularity makes Eq. (3) well posed wherever the stretch is positive and bounded, as Appendix A verifies.
The equation of the scale-selective coupling is nonlocal, since it ties the field at each point to its average over the surrounding volume one catchment length across.
It is stated only in words, so its well-posedness and conservation laws remain to be written out.
A Newtonian observer who reads the boosted potential through the flat-space Poisson equation infers a phantom density,

$$4\pi G\ \rho_{\text{phantom}} = \partial_i\big[(\delta^{ij} - C^{ij})\ \partial_j\Phi\big] \quad (6)$$

which is the divergence of the conductivity deficit, since the transmitted flux itself has no divergence in vacuum.

### 3.3 Lensing and the optical equality

Matter and light share one physical metric in the Cosmic Fabric Model, so the theory belongs to the modified-gravity class.
Light deflection must come from the boosted potentials and not from added fields, as in the tensor-vector-scalar theory (TeVeS) and similar completions [24, 25].
Early scalar-field forms of relativistic AQUAL failed because their anomalous acceleration lay in a conformal scalar decoupled from null rays [5].
In areal coordinates the linearized metric with equal potentials reads

$$ds^2 = -(1 + 2\Phi_{\text{tot}}/c^2)\ c^2dt^2 + (1 + 2r\Phi_{\text{tot}}'/c^2)\ dr^2 + r^2 d\Omega^2 \quad (7)$$

with $`\Phi_{\text{tot}}`$ the boosted potential, so photons deflect by the full dynamical mass.
Paper I derives this optical equality for any static geometry at linear order, since both potentials share the tensor of Eq. (3) and their difference vanishes at infinity.
A pointwise map of the lapse strain onto the spatial metric would instead put $`1 - 2\Phi_{\text{tot}}/c^2`$ into $`g_{rr}`$, so that the deflection by the logarithmic potential of a flat rotation curve would depend on the arbitrary zero point of $`\Phi_{\text{tot}}`$.

In real galaxies the baryons move while the store trails within the relaxation time of §4.1.
The elliptic constraints of General Relativity hold on each slice [10], so we apply Paper I's local law slice by slice to the instantaneous tensor $`C^{ij}(t, \mathbf{x})`$, which keeps $`\Psi = \Phi`$ as the store lags.
The time derivative of the $`\Psi`$ constraint with matter continuity, $`\partial_t\hat\rho + \partial_i J^i = 0`$, then fixes the longitudinal part of the momentum constraint.
There the rate of change of the transmitted flux, $`\partial_t(C^{ij}\partial_j\Psi)`$, balances $`-4\pi G`$ times the longitudinal momentum density of matter.
The changing tensor sits inside the time derivative as a changing permittivity sits inside Maxwell's displacement current, so the phantom density of Eq. (6) carries a mass current like a bound polarization current.
The argument fixes only the curl-free part, and in a steadily rotating disk, where $`\partial_t(C^{ij}\partial_j\Psi) = 0`$, frame dragging follows the transverse constraint, which stays open with the cosmological terms and nonlinear order.

Gravitating matter bends the fabric into the fourth spatial dimension, and transverse bending alone gives the spatial scalar curvature, enough for the spatial metric at linear order around a single spherical mass and a spherical boosted halo.
We attribute the remaining tensorial freedom of the spatial metric, gravitational waves included, to elastic shear of the lattice of cells, which also holds the trace-free curvature that bending cannot supply in nonspherical geometries.
Where a boosted spherical potential departs from the Keplerian $`1/r`$ form, matching the lapse also needs an in-plane dilatation, which §7.3 takes up.
Each constraint departs from General Relativity only through the conductivity in its operator, with gathered mass the only source and no new wave modes.
At linear order lensing therefore follows the dynamics, as the weak-lensing radial-acceleration relation observed out to hundreds of kiloparsecs requires [15].
The crimped layers must also pass the strain that matter prescribes into the metric without attenuation, which holds by estimate where the strain is uniform across the folds, since it then scales folded paths and chords alike.

### 3.4 The architecture's datum energy, isotropy and wave speeds

The field theory places three demands on the separate-lattice architecture.
The shear modulus of the shear continuum saturates the causal bound, $`\mu_0 = u_0`$ [10, 26], which by an elasticity argument just short of a theorem rules out a network of bonds or struts in void as the bearer of shear.
Non-affine relaxation keeps a bond network below the affine bound, and isotropic tension does no work against a shear that keeps volume.
A homogenized network of tension elements reaches a shear modulus of one-tenth of its energy density when isotropic and about one-quarter when optimally oriented, so the fabric must be a composite.

First, the configurational energy of the orientational sector, the walls between misaligned units included, must be datum energy, which by the Datum Energy corollary produces no curvature and enters no wave speed but the shear continuum's [10].
For a hyperplate of thickness $`L`$, a few Planck lengths, $`\mu_0 = 3c^4/(4\pi G L^2)`$ [10] is about $`10^{112}\ \mathrm{J\ m^{-3}}`$, and each misaligned unit of volume $`v_u`$ carries a configurational energy of order $`\tfrac23\mu_0\delta_{\text{fv}}^2 v_u`$, its Eshelby misfit by Eq. (11).
The walls of a galactic halo then hold about $`10^{110}\ \mathrm{J\ m^{-3}}`$, which as gravitating energy would exceed the halo's apparent dark density, about $`10^{-4}\ \mathrm{J\ m^{-3}}`$, by 114 orders of magnitude and the dark-energy density, about $`5\times10^{-10}\ \mathrm{J\ m^{-3}}`$, by 119.
Wall energy as datum energy needs the natural volume of the units to have no static coupling to strain of the shear continuum, so a new roughening strains the continuum only transiently, through the exterior strain that §5 prices.
The standing stretch then has no self-gravity, and any other realization of the microstructure must meet the same condition.
By estimate the tightness of the rotation curves bounds any self-gravity of the stretch below a few percent of the field in the live regime, a cap still to be computed.

Second, rotating-resonator experiments bound the anisotropy of light's speed below $`10^{-18}`$ [27].
The shear continuum is a uniform condensate with no lattice axes, and waves, rulers and clocks do not couple to the template's grid.
The lattice of cells, on which the waves travel, must therefore be a statistically isotropic amorphous network, which the renewal does not enforce.
The only macroscopic anisotropy is the layer normal $`\hat n`$, which affects only the static conduction of the potentials near masses.
Third, light and gravitational waves both travel on the lattice of cells, and they match $`c`$ only if the cells' stiffness and inertia keep their wave speeds in step with the shear continuum's [10, Sec. 3.2].
The neutron-star merger GW170817 bounds the difference of the speeds of gravitational waves and light to between $`-3\times10^{-15}`$ and $`+7\times10^{-16}`$ [28], which excluded the relativistic MOND theories whose photons and gravitons couple to distinct metrics [29].
The ratio of the cells' stiffness to their inertia must then stay locked to $`c^2`$ whatever the roughening, a condition that this paper states, with the symmetries that keep propagation isotropic, without deriving them.
How the zero-frequency limit of the lattice's waves relates to the static conductivity of Eq. (3), which the material path of the orientational sector transmits, remains open.
It is also open how the lattice of cells carries shear waves at $`c`$ while the shear continuum bears the whole shear load, since a network in void cannot reach the causal bound.

### 3.5 The fabric's rest frame

A material medium has a rest frame, so a material model of space must meet the bounds that experiment sets on a preferred frame.
The fabric's material postulates hide its rest frame kinematically from rods, clocks and light, for which Tenev and Horstemeyer [30] derived the Lorentz transformations with rod contraction taken from the Michelson–Morley null, so optical isotropy [27] is an input.
Open-system accretion keeps the kinematic Lorentz invariance [10, Sec. 8.1], but the open-system model does not yet derive whether orbits around a moving body expose the fabric's frame [10, Sec. 10].
The parameters $`\alpha_1`$ and $`\alpha_2`$ of the parameterized post-Newtonian formalism measure such preferred-frame effects [31].
Lunar laser ranging bounds $`\lvert\alpha_1\rvert \lesssim 10^{-4}`$ [31], and pulsars bound the strong-field versions at 95 percent confidence to $`\hat\alpha_1 = -0.4^{+3.7}_{-3.1}\times10^{-5}`$ [32] and $`\lvert\hat\alpha_2\rvert < 1.6\times10^{-9}`$ [33], in the frame of the microwave background, where the Solar System moves at 369 km/s [32].
We place the fabric's rest frame there, after Tenev and Horstemeyer [30], and whether the model meets these bounds is open.
The renewal adds no preferred-frame anomaly below the catchment length, so the rest frame enters this paper only through its kinetics, in the speeds of the galaxies through the fabric and the residence times of small systems.

## 4. The kinetics of renewal

Time cancels from the static balance of Eq. (1).
Here we follow how fast a perturbed stretch returns to the steady state, which bounds the size of the systems that the boost law reaches and the time they must reside in it.

### 4.1 The relaxation time and the kinetic window

At a fixed comoving patch, roughening adds $`\delta_{\text{fv}}`$ at the rate $`\mathcal{U}`$, while smoothing removes a domain's whole excess at the rate $`\mathcal{G}(X)`$.
With the total renewal rate per domain, the gross exchange rate, written $`\Gamma = \mathcal{G} + \mathcal{U}`$, we define the equilibration time $`\tau_{\text{eq}}`$ as the time in which roughening at the full rate lays an excess of one on a layered domain:

$$\partial_t\ \bar\ell' = \delta_{\text{fv}}\ \mathcal{U} - \mathcal{G}(X)\ (\bar\ell' - 1), \qquad \tau_{\text{eq}} = \frac{1}{\Gamma\ \delta_{\text{fv}}} = \frac{b}{3H_{\rm dS}\ \delta_{\text{fv}}}, \qquad b = \frac{3H_{\rm dS}}{\Gamma} \quad (8)$$

Equation (8) holds wherever domains already have layer planes, as throughout a guided region.
At a fixed drive it relaxes $`\bar\ell' - 1`$ exponentially to $`\delta_{\text{fv}}\ \mathcal{U}/\mathcal{G}`$ at the rate $`\mathcal{G}(X)`$, so the steady state of Eq. (1) is a global attractor.
No term at the memory rate $`1/\tau_c`$ enters, since the net accretion does not respond to the orientational crimp, and independent threshold draws make the process Markovian.
The net-to-gross bias $`b`$ is the floor's expansion as a small fraction of the gross rate, and since $`\Gamma`$ cancels from Eq. (1), only screening and time-domain effects probe it.
A region that holds the steady state keeps it, and a disturbed region recovers it on the time of smoothing.

Two conditions bound the kinetic parameters.
Under the Background Datum postulate the interface's agitation comes only from the self-noise of renewal events.
It therefore needs at least one event per domain in each memory time $`\tau_c = \varepsilon_e^\ast/(3H_{\rm dS})`$ [10], with $`\varepsilon_e^\ast`$ the constitutive set point, so that $`n = \Gamma\tau_c = \varepsilon_e^\ast/b \geq 1`$.
By estimate, the point-by-point locality of the radial-acceleration relation requires $`\ell_c = c\ \tau_c \lesssim 3`$ kpc, which caps the memory time at 9,800 yr and the set point at $`1.7\times10^{-6}`$.
With Eq. (8) the two give

$$\tau_{\text{eq}} = \frac{b}{3H_{\rm dS}\ \delta_{\text{fv}}} \leq \frac{\tau_c}{\delta_{\text{fv}}}, \qquad \varepsilon_e^\ast \geq b = 3H_{\rm dS}\ \delta_{\text{fv}}\ \tau_{\text{eq}} \quad (9)$$

which puts the slow edge of the window at $`\tau_{\text{eq}} \leq 5.1\times10^4`$ yr.
No measurement bounds $`\tau_{\text{eq}}`$ from below, and we adopt a fast edge of $`10^3`$ yr, a round figure above the residence times of the Sun's $`a_0`$ shell and of the wide binaries in §4.2, all below $`10^3`$ yr.
At that edge Eq. (9) gives $`\varepsilon_e^\ast \geq 3.3\times10^{-8}`$ and a floor of 58 pc on the catchment length, on which the treatment of Reticulum II in §6.4 rests.
Without it the kinematics of the globular clusters set an estimated floor near 30 pc in Paper I.
Since the fast edge is adopted, a nonempty window checks only that the derived slow edge lies above it.
Paper I's ceiling of 200 pc from the dwarf spheroidals narrows the window to the tightened window of Table 2.
There each domain sees 1 to 3.4 renewal events per memory time and refreshes every $`10^2`$ to $`10^3`$ yr.

The relaxation is fast.
Since raising $`\bar\ell'`$ at a fixed baryonic field $`Y`$ raises the drive $`X = Y\bar\ell'`$, linearizing Eq. (8) with that feedback gives the relaxation rate

$$\frac{1}{\tau_{\text{rel}}} = \mathcal{G}(X) + X\ \mathcal{G}'(X)\ \frac{\nu - 1 + \delta_{\text{fv}}}{\nu} \quad (10)$$

where $`\mathcal{G}' = d\mathcal{G}/dX`$, and the term in $`\delta_{\text{fv}}`$ converts roughening into smoothing at a fixed gross rate.
Deep in the weak-field regime the feedback doubles the damping, $`\tau_{\text{rel}} \approx 1/(2\mathcal{G}) \propto 1/X`$, at the crossover, where $`\nu = 2`$, $`\tau_{\text{rel}} = 0.77\ \tau_{\text{eq}}`$, and at high acceleration $`\tau_{\text{rel}} \to 1/\mathcal{G}`$.

We adopt as an identification that an unguided domain keeps no lasting crimp until a first smoothing lays a coherent layer plane.
Its material counterparts are graphite [34] and swelling clays [35], which take up a guest between their layers and swell along the stacking axis alone, though crystals do not test the absence of accumulation without layers.
Unlayered fabric then builds its stretch more slowly, since the share $`p(t)`$ of layered domains grows as $`\partial_t\ p = \mathcal{G}\ (1 - p)`$ and multiplies the source of Eq. (8), so the buildup is $`1 - e^{-\mathcal{G}t}(1 + \mathcal{G}t)`$ at a constant drive.
Table 2 gives the times, which at 1 Mpc follow the drive as it rises with the boost, doubling the time at the final drive.
In the tightened window all lie orders of magnitude below the 0.1 to 1 Gyr of orbits and residence in halos.
At the broad window's slow edge the buildup at 1 Mpc takes up to $`6\times10^7`$ yr, within a factor of two of 0.1 Gyr.

**Table 2.** *The kinetic window and the times of the renewal at a free volume of 0.19 and $`H_0`$ = 67.4 km/s/Mpc, in the broad window and in the window tightened by the ceiling of 200 pc on the catchment length.*

| Quantity | Broad window | Tightened window |
|---|---|---|
| equilibration time $`\tau_{\text{eq}}`$ | $`10^3`$ to $`5.1\times10^4`$ yr | $`10^3`$ to $`3.4\times10^3`$ yr |
| set point $`\varepsilon_e^\ast`$ | $`3.3\times10^{-8}`$ to $`1.7\times10^{-6}`$ | $`3.3\times10^{-8}`$ to $`1.1\times10^{-7}`$ |
| memory time $`\tau_c`$ and catchment length $`\ell_c`$ | 190 to 9,800 yr; 58 pc to 3 kpc | 190 to 650 yr; 58 to 200 pc |
| relaxation time $`\tau_{\text{rel}}`$ at the crossover, at most | $`4.0\times10^4`$ yr | $`2.6\times10^3`$ yr, with a minimum near 770 yr at the fast edge |
| relaxation time in the outer limbs of rotation curves, $`X \sim 0.1`$, at most | $`2.9\times10^5`$ yr | $`2.0\times10^4`$ yr |
| time to 90 percent of the steady excess for unlayered fabric round an isolated galaxy of baryonic mass $`10^{10.57}\ M_\odot`$, at 20 kpc and at 1 Mpc | $`1.0\times10^4`$ to $`5.4\times10^5`$ yr; $`1.1\times10^6`$ to $`5.7\times10^7`$ yr | $`1.0`$ to $`3.6\times10^4`$ yr; $`1.1`$ to $`3.8\times10^6`$ yr |

### 4.2 The residence screen

Finite relaxation times add a partial residence screen inside Paper I's screen below the catchment length, which Figure 2 maps.
By the trajectory clause new fabric is laid at rest in the cosmological frame, which §3.5 places in the frame of the microwave background.
A compact body moving at speed $`v`$ therefore occupies its radius $`R`$ for a residence time $`t_{\text{res}} \sim 2R/v`$, and where $`t_{\text{res}} < \tau_{\text{rel}}`$ its stretch builds only partly, a kinetic departure from General Relativity's independence of frame.
At the Solar System's 370 km/s the Sun's $`a_0`$ shell, about 7,800 astronomical units in radius, resides for about 200 yr, and wide binaries $`10^4`$ astronomical units apart cross in about 130 yr.
Binaries as wide as 0.15 pc reside for under $`10^3`$ yr, below the adopted fast edge.
The Solar neighborhood sits in the Galaxy's guided field at $`X \approx 2`$, where layers stand and $`\tau_{\text{rel}} \approx 470`$ yr at the fast edge, 3.7 times a binary's crossing time.
Residence alone therefore caps the buildup round such a binary at $`1 - e^{-1/3.7} \approx 24`$ percent of the steady state, and at the Sun's crossover shell at 23 to 42 percent.

For systems moving at up to 600 km/s through drives above about 0.006, the residence screen lies inside the screen below the catchment length.
It acts only where $`R < v\ \tau_{\text{rel}}`$, whereas self-noise continuity, $`n \geq 1`$, requires $`\ell_c \geq c\ \delta_{\text{fv}}\ \tau_{\text{eq}}`$.
At $`X \geq 0.1`$, where $`\tau_{\text{rel}} \leq 6\ \tau_{\text{eq}}`$, a residence-screened system spans at most $`R/\ell_c \leq 6v/(c\ \delta_{\text{fv}})`$ of the catchment length, 3.9 to 6.3 percent at 370 to 600 km/s, or 7.8 to 12.6 pc in the tightened window.
For any speed below $`c\ \delta_{\text{fv}}/6 \approx 9{,}500`$ km/s, $`R/\ell_c < 1`$, and at 600 km/s that holds down to $`X \approx 0.006`$.
The residence kinetics therefore screen no territory beyond Paper I's screen, and the absence of MOND anomalies in the Solar System and wide binaries rests on the average over a catchment length, not on the adopted fast edge.

![The two screens as a map of residence time against system radius, with the catchment-length window from the adopted floor of 58 pc to 200 pc, the residence floor and the diagonal of the fastest motion through the fabric](https://figures.tgtenev.com/tenev2026-dark-matter-effect-ii/zenodo-v2/screening-map-nested.svg)

**Figure 2.** The screen below the catchment length and the residence screen, as residence time in the fabric's frame, taken as the microwave background's, against a system's radius.
Residence times divide twice the radius by the Solar System's 370 km/s, with bars for 230 to 600 km/s.
Dashed lines mark the window of the catchment length between the adopted floor of 58 pc, long-dashed, and the ceiling of 200 pc, short-dashed.
Systems to the left, screened by size, keep Newtonian internal fields by Paper I's spatial average, and the boost law acts on systems to the right.
Systems below the residence floor, the line at the fast edge of $`10^3`$ yr, also meet partial kinetic suppression.
The dotted diagonal marks residence at 600 km/s, about the Local Group's speed, below which the screened wedge lies under about 0.3 pc.
Globular clusters and ultra-faint dwarfs lie inside the screened zone, classical dwarf spheroidals lie beyond the window with boosted dynamics, and galaxy clusters, to which the law is not applied, are drawn for scale only.

## 5. The free volume computed for the example microstructure

The marginal identity of Eq. (4) follows from the self-noise closure under the Background Datum postulate, a requirement that is stated rather than derived.
Each roughening adds a volumetric misfit of one unit, an Eshelby inclusion [19] in the shear continuum, whose exterior energy density falls as $`r^{-6}`$, so its sum over the lattice converges.
In one memory time a domain undergoes $`\varepsilon_e^\ast/b`$ primary events, and with its avalanche each delivers $`Z`$ times the unit misfit energy per unit mass, $`\lvert K_0\rvert\delta_{\text{fv}}^2/(2\rho_0)`$, with $`K_0`$ the bulk modulus and $`\rho_0`$ the density.
The closure equates that agitation, $`Z\lvert K_0\rvert\delta_{\text{fv}}^2\varepsilon_e^\ast/(2\rho_0 b)`$, with the energy $`\lvert K_0\rvert\varepsilon_e^\ast/(\rho_0 b)`$ that the two-way exchange draws [10].
That demand follows from near-equilibrium kinetics of the exchange.
Under them the bias $`b`$ is the ratio of the potential drop that each unit of accreted mass descends, $`\lvert K_0\rvert\varepsilon_e^\ast/\rho_0`$ in the open-system model [10], to the agitation per unit mass.
The bias, the gross rate and the constants of the interface cancel, leaving $`Z\ \delta_{\text{fv}}^2 = 2`$ with no parameter.

Because $`K_0 = -\tfrac43\mu_0`$, an Eshelby sphere of dilation $`\varepsilon_u`$ and volume $`v_u`$ stores a negative interior bulk energy $`E_{\text{int}} = \tfrac12 K_0 \varepsilon_u^2 v_u`$ beside a positive exterior shear energy $`E_{\text{ext}} = \tfrac23\mu_0 \varepsilon_u^2 v_u`$:

$$E_{\text{int}} + E_{\text{ext}} = \tfrac16\ (3K_0 + 4\mu_0)\ \varepsilon_u^2 v_u = 0, \qquad Z_1 = \frac{2E_{\text{ext}}}{\lvert K_0\rvert\ \delta_{\text{fv}}^2\ v_u} = \Big(\frac{\varepsilon_u}{\delta_{\text{fv}}}\Big)^2 \quad (11)$$

The shear continuum alone offers no static restoring force against a volumetric misfit, and the unit's own stiffness pins its natural volume, so full pinning, $`\varepsilon_u = \delta_{\text{fv}}`$, gives the largest partition, $`Z_1 = 1`$.
Single events without amplification, $`Z \leq 1`$, would need $`\delta_{\text{fv}} \geq \sqrt{2} \approx 1.41`$, so the agitation must come from collective avalanches, $`A \gg 1`$ [20].
We identify the free volume with the self-organized marginal value $`\sqrt{2/Z}`$, which constrains it once $`A`$ is computed.
Its material counterpart is the free volume that marginally stable glasses trap [36], although no glass gives the marginal value itself.
Glasses trap about 0.018 in amorphous silicon [37] and about 0.20 in vitreous silica over quartz [38, 39], which Paper I sets beside the galaxies' free volume.

At simulation strength, the avalanche kinetics of Appendix B on a cubic template grid give the selected unit, a $`1\times1\times4`$ rod of four sites, a free volume of 0.188 and an amplification of 57.
They follow from the rod's raw packing error, $`\delta_0 = 0.282`$, and its activation constant, $`c_a = 0.75`$, at a stand-in trigger scale of 0.01 of a primary kick spread over six neighbors.
They reproduce Paper I's dilute slope of 0.92 and onset of 3.8.
Across $`H_0`$ = 67.4 to 73 km/s/Mpc the rod gives $`a_0 = (0.93\text{–}1.01)\times10^{-10}\ \mathrm{m\ s^{-2}}`$, bracketed by Paper I's $`(0.97 \pm 0.07)\times10^{-10}\ \mathrm{m\ s^{-2}}`$, and its divisor of 5.81 lies about 1 percent above the working 5.75.
Its free volume lies inside both of Paper I's 68 percent clustered intervals, while the stellar normalization adds a systematic of about 20 percent to the scale [2].
The rod was selected against the divisor window of 5.70 to 6.19, which holds the scale near $`0.95\times10^{-10}\ \mathrm{m\ s^{-2}}`$ at both Hubble constants, 0.3 to 0.4 clustered standard deviations below Paper I's fitted scale.
The agreement therefore shows that a simple unit consistent with the fitted scale exists, and it is not a prediction of $`a_0`$.
Appendix B gives the selection and its dependence on the unknown trigger scale.
Energy estimates also show that the self-noise in the tightened window, 55 to 190 misfit energies per domain, exceeds the ordering point of folds on layers, about 9.75 misfit energies, by 5.7 or more.
The incoherence premise of Paper I is therefore consistent with the estimated self-noise, as Appendix B details.

## 6. The observational tests

We compare the field equation, the kinetic bounds and the screens with galactic disks, the compact systems of the Milky Way and disturbed galaxies.

### 6.1 The disk departure

In a flattened disk exact AQUAL, Eq. (5), departs from the spherical algebraic relation, because the nonlinear conductivity responds to the vertical pull of the stellar and gas layers as well as the radial one.
As Brada and Milgrom [14] showed with exact fields for thin disks, the algebraic relation does not hold in the midplane, although standard fits of rotation curves, those to SPARC included, apply it.
Solving Eq. (5) for all 153 SPARC galaxies with finite thickness puts the midplane radial acceleration a mean of 0.03 dex below the algebraic relation, with an rms departure of 0.06 dex, at the refitted mass-to-light ratios.
The deficit reaches a median of 18 percent at low-field points where the disk's vertical pull exceeds its radial pull just outside the gas layer, mostly in gas-rich dwarfs, and QUMOND [8] behaves alike.

With the scale relation imposed, the full solution fits worse than the algebraic relation by $`\Delta\chi^2 = 246 \pm 143`$, or 1.7σ, on SPARC's tabulated Newtonian fields and by $`286 \pm 142`$, or 2.0σ, on self-consistent finite-thickness potentials, the model's own field.
The margins in standard deviations are the same at 73 km/s/Mpc.
Two-constant fits and fits of the empirical function on the full equation show comparable preferences of 1.6σ to 2.0σ, or 1.5σ to 1.8σ when coarse-grained over catchment lengths of 100 to 200 pc.
MOND's simple and standard functions solved alike lose 1.5σ to 1.8σ and 2.5σ.
The penalty disappears with catalog distances and inclinations, in the two-constant fits and in the fits of the empirical function, and for the empirical function it weakens under wider mass-to-light priors.
A regression of the residuals on the part of the offset between the full equation and the algebraic relation that no refit absorbs disfavors the full offset at 2.4σ to 2.7σ.
Against accelerations averaged over the gas layer's thickness it disfavors it at 2.8σ to 3.1σ, and the observed $`\Delta\chi^2`$ lies about 5σ from its value for noiseless curves made by the full solution.
With priors widened to 0.25 dex the regression against the gas-averaged accelerations gives 1.3σ to 1.9σ, and the distance from the full solution 3.4σ to 3.5σ.
Between that regression and the comparison of $`\chi^2`$, the curves show 0.1 to 0.45 of the empirical function's own departure at the narrow priors and 0.26 to 0.68 at the wide ones.

The full solution also changes the inference of the hardening.
In two-constant fits on it, coarse-grained or local, the free volume falls to $`\delta_{\text{fv}} \leq 0.005`$, which reduces Eq. (2) to MOND's simple function, and the algebraic relation on self-consistent fields does the same.
At the conventional stellar normalization the two-constant 0.30 therefore belongs to the algebraic relation on SPARC's tabulated potentials.
At the higher centers of Table 3 the relation's two-constant free volume on the model's own field rises as well, so it does not belong to those potentials alone.
The constrained fit moves much less, to 0.179 and 0.167 on SPARC's and the self-consistent fields at 67.4 km/s/Mpc, against 0.197 and 0.184 for the algebraic relation.
On the self-consistent fields MOND's simple function, solved alike with one fitted scale, fits better than the constrained law by $`39.3 \pm 14.7`$, or 2.7σ.
On SPARC's fields the simple and empirical functions lead by only $`10.8 \pm 16.2`$ and $`9.7 \pm 5.4`$, or 0.7σ and 1.8σ.
Imposing the scale relation on the full solution costs at least $`9.3 \pm 9.9`$, or 0.9σ, on SPARC's fields, poorly constrained over a bootstrap span of 0.003 to 0.15, since there the product $`\mathcal{D}\ln(1+\delta_{\text{fv}})`$ falls to about 0.02.
On the self-consistent fields it costs $`32.7 \pm 12.0`$, or 2.7σ, and the menu fits of Table 3 favor $`\kappa = 1/3`$ over $`\kappa = 1`$, since a smaller $`\kappa`$ suppresses the hardening.
Paper I's parameters and the rod's comparison of §5 rest on the algebraic relation on SPARC's fields.

The stellar mass-to-light priors are centered, as in Paper I, on 0.5 for disks and 0.7 for bulges, whose normalization is uncertain by 20 percent [2].
The full solution lowers the midplane field by a few percent, which larger stellar masses offset, so its fits depend on that normalization, and Table 3 gives them with both centers raised by 10 and 20 percent.
The higher centers weaken the tension without removing it, while the fit of record, the algebraic relation on SPARC's field, worsens there, as Paper I reports.
The vertical dispersions of the DiskMass Survey's disks disfavor higher stellar ratios, which strengthen the vertical field, since MOND already needs disks about half as thick as edge-on ones of equal scale length [40].

**Table 3.** *The disk fits with the centers of the stellar priors at the conventional values and raised by 10 and 20 percent. Each entry gives a margin in standard deviations, clustered by galaxy, except the two rows of the two-constant free volume.*

| Comparison | Conventional | 10 percent higher | 20 percent higher |
|---|---|---|---|
| full solution behind the algebraic relation, model's own field | 2.0σ | 1.4σ | 0.9σ |
| full solution behind the algebraic relation, SPARC's field | 1.7σ | 1.2σ | 0.7σ |
| MOND's simple function ahead of the boost law, both solved in full, model's own field | 2.7σ | 1.5σ | 0.4σ |
| the law ahead of MOND's simple function, full solution, SPARC's field | simple function ahead by 0.7σ | 0.4σ | 1.4σ |
| cost of the scale relation on the full solution, model's own field | 2.7σ | 1.7σ | 0.6σ, with the constrained $`\chi^2`$ falling by 94 and 154 at the two higher centers |
| two-constant free volume, full solution, SPARC's field | 0.005 or less | 0.15 | 0.23 |
| menu fits on the full solution, SPARC's field | $`\kappa = 1/3`$ by 0.8σ | $`\kappa = 1`$ by 0.3σ | $`\kappa = 1`$ by 1.2σ |
| menu's preference for $`\kappa = 1/3`$, model's own field | 2.8σ | 1.6σ | 0.5σ |
| two-constant free volume of the algebraic relation, model's own field | lowest of the grid | 0.17 | 0.37 |
| residual-slope tests of the empirical function against the full offset, global; against the gas-averaged accelerations | 2.4σ to 2.6σ; 2.8σ to 3.1σ | 2.0σ to 2.2σ; 2.6σ to 2.7σ | 1.9σ; 2.2σ to 2.3σ |
| reverse tests against the algebraic relation | 1.3σ to 2.3σ | 1.5σ to 2.4σ | 1.7σ to 2.5σ |
| observed $`\Delta\chi^2`$ from noiseless curves of the full solution; of the relation | 4.4σ to 5.0σ; 0.6σ to 1.1σ | 3.8σ to 4.4σ; 1.1σ to 1.6σ | 3.3σ to 3.8σ; 1.5σ to 2.1σ |
| the same against the gas-averaged accelerations alone | 4.8σ to 5.0σ | 4.2σ to 4.4σ | 3.7σ to 3.8σ |
| cost of the scale relation, fit of record | 0.4σ | 1.0σ | 1.5σ |

Modified-inertia theories avoid the departure, since they give the algebraic relation exactly for circular orbits [3, 14], but a modified-gravity theory that must bend light through Eq. (7) cannot evade its own Poisson operator.
The departure therefore stands as an empirical tension, weaker at higher stellar normalizations, and §7 names mechanisms within flattened disks that may resolve it.

### 6.2 The Solar System and the wide binaries

The Solar System lies orders of magnitude below the window of 58 to 200 pc, so its planetary dynamics stay Newtonian, and precision ephemerides exclude unscreened MOND tails [5, 41].
The exponential hardening of Eq. (2) would suppress planetary anomalies by itself, but the screen keeps the Sun's own field from setting the stretch inside the Solar System.
The ephemerides are therefore insensitive to the tail unless the screen fails, which criterion F-II.2 tests.

Wide binaries of the Solar neighborhood, about 0.01 to 0.15 pc apart with internal accelerations crossing $`a_0`$, discriminate most cleanly between the screened theory and MOND.
They lie far below $`\ell_c`$, so the model predicts Newtonian relative velocities.
Unscreened AQUAL and QUMOND with the Galaxy's external field predict a boost of about 20 percent in orbital speed, an effective $`G_{\text{eff}} \approx 1.4\text{–}1.5\ G`$.
Analyses of Gaia's third data release (DR3) clash, Chae [42] reporting a boost consistent with MOND and Banik et al. [43] and Cookson et al. [44] finding Newtonian gravity under strict quality cuts.
Chae and Yoon [45] argue that quality-selected subsamples still show the anomaly, at more than three standard deviations, in the form that realistic QUMOND orbits predict.
The debate turns on triple stars and error models, so the null stands as a prediction stated before the question is settled, criterion F-II.1.

### 6.3 The globular clusters

The globular clusters of the Milky Way test Paper I's scale-selective coupling against the isotropic form of the ambient-stretch coupling, in which the layer axes follow the cluster's own field.
The planetary ephemerides already exclude its anisotropic form, with the axes along the Galaxy's field, and Figure 3 shows the test.
Under the isotropic form the Galaxy's stretch rescales the effective gravitational constant of a cluster smaller than the catchment length, raising its dynamical mass-to-light ratio $`\Upsilon_{\text{dyn}}`$ by $`P = \nu(\bar X(\ell_c))/\nu_\odot`$ relative to a cluster at the Solar circle.
We call this effect ambient rescaling, with $`P`$ its factor.
Here $`\bar X(\ell_c)`$ sums the cluster's boundary field at $`\ell_c`$ and the Milky Way's point-mass field, on MOND's simple function at $`1.2\times10^{-10}\ \mathrm{m\ s^{-2}}`$, and Eq. (2) shifts $`P`$ by under 10 percent.
In outer-halo clusters $`P`$ reaches 4 to 11 across the window, visible only in velocity dispersions, since star-count masses such as those of Baumgardt and colleagues [46, 47] assume stellar-population ratios.

The 133 clusters with rich kinematics have proper motions or at least 50 radial velocities, a median of about 700 per cluster.
They include our per-star Jeans fit of remote NGC 2419 on the velocities that [46] compiles and the photometry of [48].
Although $`P`$ varies by factors of 3.2 to 6.2 with Galactocentric radius, the dynamical ratios show no upward trend.
At $`\ell_c = 58`$ pc a regression of $`\log\Upsilon_{\text{dyn}}`$ on $`\log P`$ gives a slope of $`-0.20 \pm 0.08`$, which rejects the slope of $`+1`$ that ambient rescaling predicts.
Profiled over the stellar ratio and the scatter, the flat slope of the scale-selective coupling, at $`\Upsilon_\star = 1.90`$, is favored by $`\Delta\ln\mathcal{L} = 60`$ to $`72`$ across $`\ell_c \in [58,\ 200]`$ pc, and the 35 clusters beyond 8 kpc favor it by 11 to 18.

Since $`P`$ correlates with radius, only a fivefold outward drop of the true stellar ratio could mask a slope of $`+1`$.
A free radial power law reduces $`\Delta\ln\mathcal{L}`$ to 13 to 15, but the metallicities of the Harris catalog [49] allow at most a decline of 1.4 to 1.75 from 0.7 to 96 kpc, and evaporation works the other way.
With radial gradients capped at that limit the preference stays at $`\Delta\ln\mathcal{L} = 32.5`$ to $`62.6`$, or 6.3 to 14.5 beyond 8 kpc, and a metallicity trend of that size may give the mild drift of $`-0.20 \pm 0.08`$, 2.5σ below flat.

The 21 remote clusters with tabulated dispersions other than NGC 2419, whose internal and Galactic fields lie below $`a_0`$, do not decide.
Pal 4 and Pal 14 match Newtonian expectations, while Crater, Pal 3, Pal 5, Pal 13 and Sagittarius II show dispersions 2.0 to 3.7 times above star-count predictions [47].
With one stellar value fitted they lean toward rescaling by $`\Delta\ln\mathcal{L} = 1.2`$ to 3.6, a lean that reverses if unresolved binaries add up to 1 km/s of jitter.
NGC 2419, whose radial dispersion profile has the Newtonian shape [48], would need a stellar ratio of 0.5 to 1.4 under rescaling at 58 to 200 pc, against the $`\Upsilon_{\text{dyn}} = 2.15`$ of our Newtonian Jeans fit.
The clusters therefore favor the scale-selective coupling strongly, and criterion F-II.4 is not triggered.

![The globular-cluster test on dynamical mass-to-light ratios at the adopted floor of 58 pc](https://figures.tgtenev.com/tenev2026-dark-matter-effect-ii/zenodo-v2/gc-test-58pc.svg)

**Figure 3.** Dynamical mass-to-light ratios of the Milky Way's globular clusters against the factor $`P`$ of ambient rescaling at $`\ell_c = 58`$ pc, with the flat locus of the scale-selective coupling.
(a) Remote outer-halo clusters: measured dispersion ratios as filled circles, our Jeans fit of NGC 2419 as a filled triangle and star-count ratios as gray diamonds.
Dotted segments join the star-count ratios of the five sparse clusters to their higher dispersion-based ratios, and large diamonds mark clusters with no measured dispersion.
The dashed line is the scale-selective coupling, flat at 2.16, the stellar ratio of 25 inner clusters of high acceleration, whose median $`P`$ is 0.69.
The rising solid line, $`3.15\ P`$, is the ambient-stretch coupling anchored on them, and the dotted line, $`1.8\ P`$, the same at a stellar value of 1.8.
(b) The 133 clusters with rich kinematics, open circles inside 15 kpc and filled beyond, with binned medians as open squares.
The slope of $`-0.20 \pm 0.08`$ favors the flat fit at 1.90, dashed, over the rising coupling, $`2.26\ P`$, solid.

### 6.4 The ultra-faint dwarfs

Segue 1 and Reticulum II, with circularized half-light radii near 21 pc [50] and 32 pc [51], lie below the floor of 58 pc, where the screen predicts Newtonian dynamics.
Their dispersions, $`3.7^{+1.4}_{-1.1}`$ km/s [52] and $`3.3 \pm 0.7`$ km/s [53], exceed the Newtonian baryonic values by over an order of magnitude, for dynamical mass-to-light ratios near 3,400 [52] and 470 [53].
A catchment length below Segue 1's 21 pc would unscreen Newtonian outer clusters such as Pal 14, at 23.6 to 27.6 pc [46].
A catchment length between Pal 14 and Reticulum II, at 32 pc, would break the floor of 58 pc that the adopted fast edge of $`10^3`$ yr sets, though observation alone does not forbid a shorter edge.
Whether their dispersions reflect equilibrium remains debated, with tides and binaries as caveats, though tides would need to inflate them ten- to thirtyfold.
Unscreened MOND falls short in Segue 1 under the Galactic field as well and assigns the excess to tidal heating, since ultra-faint dwarfs nearly fill their MOND tidal radii [5, 54].
The screened law makes no potential well at 30 pc, so the excess stays unexplained.
It is the main challenge to the screen, or to the uniformity that Paper I's §2.2 requires of the dark sessile mass, and it leaves the large-amplitude clause of F-II.4 open until their equilibrium is confirmed.

### 6.5 Disturbed galaxies

Perturbations of the stretch re-equilibrate within $`\tau_{\text{rel}} \lesssim 2.9\times10^5`$ yr, three orders of magnitude faster than the $`10^8`$ to $`10^9`$ yr of galactic dynamics and lopsidedness, so the model predicts no excess scatter at low acceleration in mildly disturbed disks.
SPARC's quality flag $`Q = 2`$ marks minor asymmetries or H I data of lower quality, and $`Q = 1`$ high-quality H I data or hybrid Hα and H I curves [1].
The median ratio of scatter below $`a_0`$ to scatter above it moves insignificantly, from 0.452 for $`Q = 1`$ to 0.648 for $`Q = 2`$, a rise that 12 percent of bootstrap resamplings erase or reverse.
Merging clusters lie above the mass threshold, outside the regime of single bodies, so the time-domain clause of F-II.3 rests on disturbed disks.

## 7. Discussion

### 7.1 The results against the data

The results of this paper stand against their tests as follows, each with the section that gives it.

*The rod's free volume.* Section 5 gives the simulated rod a marginal value of 0.188 with a divisor of 5.81, inside both 68 percent ranges that Paper I infers from the fitted scale.
The rod was selected against a window near the fitted divisor, and on the full field equation it lies inside only the range on SPARC's field at 67.4 km/s/Mpc.

*The scale relation on the full field equation.* Section 6.1 finds it undetermined on SPARC's mass models, where imposing it costs at least 0.9σ.
On the model's own field it costs 2.7σ at the conventional stellar normalization and 0.6σ with the stellar priors centered 20 percent higher.

*The disk departure.* In §6.1 the constrained fit prefers the algebraic relation to exact AQUAL by 1.7σ to 2.0σ at the conventional normalization, and the two-constant and empirical fits by 1.6σ to 2.0σ.
Catalog distances remove the preference in those two fits, and with the priors centered 20 percent higher the fits' preferences fall below 1σ, while the residual-slope tests stay at 1.9σ to 2.3σ.

*The kinetic window.* The equilibration time runs from an adopted $`10^3`$ yr to a derived $`5.1\times10^4`$ yr, as §4.1 derives, and SPARC's quality split in §6.5 shows no excess scatter of the kind that slow re-equilibration would leave.

*The globular clusters.* In §6.3 their ratios show no rise below the catchment length, with a slope of $`-0.20 \pm 0.08`$ against the $`+1`$ of ambient rescaling.
The slope lies 2.5σ below flat, a fall that their metallicity trend may supply.

*The ultra-faint dwarfs.* Their dispersions lie an order of magnitude and more above the Newtonian dynamics that the screen predicts, a surplus that §6.4 leaves unexplained.

Table 4 sets the small systems under this model beside MOND and the standard model.

**Table 4.** *The small systems under three accounts, each system named above its row.*

| This model | MOND with the external-field effect | The standard model |
|---|---|---|
| *The Solar System* | | |
| Newtonian, by the screen below the catchment length | an anomaly that the ephemerides exclude [5, 41], unless the interpolation tail is tuned | Newtonian |
| *Wide binaries* | | |
| Newtonian, a null, F-II.1 | a boost of about 20 percent in speed, contested in Gaia DR3 [42–45] | Newtonian |
| *The 133 rich globular clusters* | | |
| ratios with no rise, a slope of $`-0.20 \pm 0.08`$ | boosts of 1.02 to 2.13 with the QUMOND monopole and the Galaxy's flat rotation curve, a positive slope disfavored by $`\Delta\ln\mathcal{L} = 14`$ against flat; slopes of $`+0.09`$ to $`+0.27`$ and $`\Delta\ln\mathcal{L}`$ of 4.8 to 29.0 over five treatments of the external field, with tension in NGC 2419 [48] | baryon-only clusters, Newtonian |
| *Ultra-faint dwarfs* | | |
| dispersions unassigned | the excess assigned to tidal heating [5, 54] | dense subhalos of cold dark matter |
| *Five sparse outer clusters* | | |
| dispersions unassigned | boosts at their low internal and Galactic fields, not computed here | baryon-only clusters, with an excess that unresolved binaries may supply, as §6.3 tests |

### 7.2 The position among the completions

On the aligned state the static field equation is exact AQUAL above $`\ell_c`$, so the framework inherits AQUAL's galactic phenomenology [5], subject to the derivation of Eq. (3) for several sources.
That phenomenology includes the Faber–Jackson scaling of elliptical galaxies, strong lensing by galaxies through $`\Psi = \Phi`$, and the midplane departure of thin disks.
Within the MOND family the screen makes the Solar System a null by size rather than through a tail of the interpolation function.
Bekenstein's tensor-vector-scalar theory [24] adds vector and scalar fields whose distinct couplings to the metric GW170817 excluded [29].
The aether-scalar-tensor theory of Skordis and Złośnik [25] meets the bounds on wave speeds and fits the peaks of the microwave background through dust-like auxiliary fields.
Our material framework adds no propagating field, gets the optical equality at linear order from one identified local law, and offers no account of the microwave background of its own.

### 7.3 The open problems and the falsification criteria

Three tasks of the microstructure and four problems of the field equation remain open, and four criteria, F-II.1 to F-II.4, which continue Paper I's F-I.1 to F-I.5, would falsify this paper's results.

*The microstructure theory.* A theory of the microstructure must derive sector selectivity, the transmission tensor and the local law for both potentials.
From an explicit network it must derive the full transmission of strain, since a suppressed transmission would leave lensing at about half the dynamics.
It must derive the loose sign of roughening's error in general, with the deficit of natural density pinned in the shear continuum outweighing the orientational sector's own compaction, and the negative bulk modulus.
It must give a template without stiffness, the free volume pinned in a sector with no wave of its own, and a unit's exterior field and transient strain.
It must give an amorphous lattice of cells whose waves track the shear continuum's, the cells' inertia following their stiffness, and the relation of those waves at zero frequency to the static conductivity.
The transverse momentum constraint, the momentum that a lagging axis pattern exchanges with its source, the order-one factors of the ordering estimate of §5 and Appendix B and the stability of the aligned state complete the list.

*The microscopic model of a renewal event.* From the event's sensing it must give the signal's mediator, the catchment length and the threshold law with its mean, and the per-axis share as a theorem.
It must give the renewal of a domain as a whole with its size, the independence of neighboring thresholds and the scale selectivity.
It must store many roughenings on one layer, which the lattice simulation, with at most $`\delta_0 = 0.282`$ per site, does not represent.
In galactic outskirts each smoothing must lay its layer within $`0.2^\circ`$ to $`0.7^\circ`$ of the local flux, since a tilt $`\beta`$ raises the conductivity along the field to $`\cos^2\beta/\bar\ell' + \bar\ell'\sin^2\beta`$.
A tilt of that size trims by 10 percent the boosts of 90 and 28, which the law gives about 640 and 200 kpc from an isolated galaxy of baryonic mass $`10^{10.57}\ M_\odot`$.

*The avalanche and annealing kinetics.* A microscopic model of the units must compute the amplification and the trigger scale forward, with the efficiency, the bias and the total rate, for this and other microstructures.

*The field equation beyond one spherical body.* The membrane strain of the hyperplate's bend is quadratic in its slope, so bending strains do not superpose across a disk's baryons.
The spherical bending strain, $`r\Phi'/c^2`$, differs from the lapse strain, $`-\Phi/c^2`$, wherever the boost flattens a rotation curve.
The Poisson form outside combined and nonspherical sources therefore needs an in-plane dilatation where the potential is not Keplerian, from a gradient stiffness of the microstructure or by restating the readout through the constraints.
That stiffness, checked outside a disk, and the lensing of isolated galaxies beyond the rotation curves would decide it.
In spherical symmetry Eq. (3) amplifies alike all the gathered mass that a stretched region encloses, and the tests here probe only a galaxy's own stars and gas.
They do not test the exclusion of sessile mass from the source, as Paper I's §3.6 states.

*The exchange's deposit in the conductivity.* Round galaxies the exchange lays within $`\tau_c`$ a neutral strain of order $`10^{-6}`$, 1 or 3 times the field's volumetric strain by the coupling of the interface [10, Sec. 6.1].
Its share in the conductivity is of order $`\Phi/c^2`$ by estimate, and a computation in a galaxy and a cluster, with the exchange responding to the dilation or to the force, would settle it.

*The disk departure.* The mechanism must derive a correction for flattened systems, against the constrained fit's preference for the algebraic relation of 1.7σ to 2.0σ at the conventional stellar normalization.
Offsetting the departure would need a physical rise of the scale across the disks by 17 to 28 percent if sized by its rms of 0.06 dex, or 8 to 13 percent by its mean of 0.03 dex.
Both hold at the conventional normalization and priors of 0.10 dex, and the rise is larger where the vertical field exceeds the radial one.
Since the deep field scales as $`\sqrt{a_0}`$, that rise is in dex twice the part of the 0.06 dex departure that the curves do not show, about 55 to 90 percent of it.
It could come from the counting factor's geometry in oblate drives, from local shifts of the trigger scale, or from orbital crossing times across $`\ell_c`$.
An independent calibration of the stellar normalization and of the gas layer, the global measure free of distances and inclinations [55], and fits with external distances and mass-to-light ratios would decide it.

*The direction of a new layer.* A reason for laying the layer across the mean flux, the stability of a displaced arrangement and a test against the speeds themselves remain open.
A derivation and the transverse velocities of strongly boosted galaxies would decide them.

*F-II.1, the wide binaries.* A confirmed wide-binary anomaly of MOND's sign would rule out the screen below the catchment length.
The test is open and contested over contamination and multiple stars [42–45], and the model predicts a null.

*F-II.2, the ephemerides.* An ephemeris anomaly softer than quadratic would rule out the screening of the Sun's crossover shell with the hardening.
Such an anomaly is an excess whose fractional size falls more slowly than $`X^{-2}`$, as the $`1/X`$ tail of MOND's simple function does.
It is not triggered.

*F-II.3, the self-noise closure.* A free volume outside 0.17 to 0.21 from the simulated rod at a trigger scale computed forward would rule out the self-noise closure with the rod as its unit.
Trigger scales of 0.003 and 0.03 give 0.174 and 0.205, so the trigger-scale window of Appendix B tests the rod's selection and not the closure.
A calibration of the free volume outside that range and independent of the mass-to-light ratios would rule it out too, as would a pattern that persists beyond the window.
An example is a residual excess in dated disturbed galaxies that decays far slower than $`3\times10^5`$ yr.
The criterion is untested until the trigger scale is computed forward, and its time-domain clause rests on the disturbed galaxies of §6.5.

*F-II.4, the scale-selective coupling.* Globular-cluster ratios rising with the ambient stretch would rule out the scale-selective coupling.
At large amplitude, a boost of two or more in compact systems below the catchment length would rule out the coupling, the screen or the uniformity of the dark sessile mass.
The criterion is not triggered, with a slope of $`-0.20 \pm 0.08`$ against $`+1`$.
Five faint remote clusters stay open until velocities over several epochs separate binaries, and the ultra-faint dwarfs keep the large-amplitude clause open.

## 8. Conclusion

We have extended Paper I's law into a field theory beyond spherical symmetry, derived its kinetics and shown on a lattice that its material constant can self-organize.
The crimped layers homogenize into a uniaxial tensor, and with new layers laid across the transmitted flux the alignment with the field is a fixed point, stable for a uniform axis, on which the field equation is exact AQUAL.
The equation is well posed wherever its tensor is bounded and positive, while the nonlocal coupling and the superposition of sources remain open.
Paper I's shared law applied on each slice keeps lensing equal to dynamics in changing fields.
The inner rotation curves of strongly boosted galaxies exclude the central prediction of the gradient rule at three to four standard deviations, and at about three with speeds relative to the local flow.
In 153 SPARC disks exact AQUAL departs from the algebraic relation by 0.06 dex rms, a tension of 1.7σ to 2.0σ, with MOND's simple function preferred by 2.7σ on the model's own field.
These margins fall below one standard deviation with stellar priors centered 20 percent higher, at the edge of their normalization's uncertainty, while the residual-slope tests still disfavor the full offset at about 2σ.
The kinetics give an equilibration window from an adopted $`10^3`$ yr to a derived $`5.1\times10^4`$ yr and a floor of 58 pc on the catchment length below Paper I's ceiling of 200 pc.
At speeds up to 600 km/s and drives above about 0.006, a residence screen nests inside the spatial screen.
The spatial screen keeps the Solar System, wide binaries and the 133 rich globular clusters Newtonian, apart from MOND, while the dispersions of the ultra-faint dwarfs stay unexplained.
A simulated rod of four sites self-organizes to a free volume of 0.188 and a divisor of 5.81, so a simple discrete unit can hold the parameter that the rotation curves infer, without predicting the scale.

## Data and code availability

Every test reported here is scripted.
The modeling and analysis code and its data are archived on Zenodo [56], with an index that maps each result to its code, the simulations, the solutions of the field equation and the fit and reduction outputs.
The deposit redistributes the public SPARC dataset [57] under its CC BY 4.0 license.
The globular-cluster database [58], the database pages that the cluster tests read and the 2010 Harris catalog [49] are not redistributed, and the deposit records their sources, retrieval dates and checksums.
The data plotted in Figure 3 copy values from that database, so the deposit holds the code that computes them, and the galaxies' velocities for the test of §3.1, read from SIMBAD and VizieR, are recorded by their queries.

## Appendix A. The field theory's derivations

Circular-orbit geodesics and the empirical exclusion of a ruler stretch are derived in §3.4 and Appendix B of Paper I.

### A.1 The conductivity form and its checks

For three principal stretches $`\bar\ell'_1`$, $`\bar\ell'_2`$ and $`\bar\ell'_3`$ of the folded material path, the series and parallel path count of §A.2 along each principal axis gives the principal conductivities $`\bar\ell'_2\bar\ell'_3/\bar\ell'_1`$ and their cyclic permutations.
Arbitrary positive stretches could give any symmetric positive-definite tensor.
Laminate deposition, however, folds material path only along the layer normal $`\hat n`$ and leaves both transverse stretches at one, so one scalar stretch $`\bar\ell'`$ and one unit vector $`\hat n`$ fix $`C^{ij}`$.
Spherical symmetry sets $`\hat n = \hat r`$, and on the aligned state the transverse conductivity drops out of the flux.
On a material metric $`\bar g_{ij}`$ with principal values $`(\bar\ell'_a)^2`$, the covariant inclusion postulate of Tenev and Horstemeyer [18] becomes Eq. (3) through the Voss–Weyl identity, $`\bar\nabla_i V^i = \bar g^{-1/2}\ \partial_i(\sqrt{\bar g}\ V^i)`$, applied to $`V^i = \bar g^{ij}\partial_j\varepsilon`$.
Multiplying by $`\sqrt{\bar g}`$ gives the ruler density $`\hat\rho = \rho\sqrt{\bar g}`$ and $`C^{ij} = \sqrt{\bar g}\ \bar g^{ij}`$, the path-count tensor, and since the enclosed mass $`M = \int\hat\rho\ d^3x = \int\rho\ dV`$ is preserved the two forms are one equation.
Three limits check it.
As $`\bar\ell' \to 1`$, $`C^{ij} \to \delta^{ij}`$ and $`\hat\rho \to \rho`$, the Poisson equation.
With $`\hat\rho = 0`$ the vacuum solution $`\varepsilon \equiv 0`$ holds under any crimp, so the stretch never produces gravity of its own [18].
Integrated over a sphere, Eq. (3) gives $`\Phi' = \bar\ell'\ g_N`$, Paper I's orbital boost.

### A.2 The transmission tensor from the crimped microstructure

Under Paper I's incoherence premise roughening brings the material path to $`\bar\ell'`$ per unit ruler distance along $`\hat n`$, stored as crimp in the orientational sector without displacement or stress, so the ruler metric stays flat.
Coarse-grained over many domains, unfolded material conducts static strain with unit specific conductivity.
A slab of unit ruler area and thickness $`d`$ across $`\hat n`$ encloses material of volume $`\bar\ell' d`$.
Flux across the slab follows a path $`\bar\ell' d`$ long in series, so the axial conductivity is $`1/\bar\ell'`$, the harmonic mean and lower Wiener bound [22].
Flux along it crosses a material cross-section of $`\bar\ell'`$ in parallel, so the transverse conductivity is $`\bar\ell'`$, the arithmetic mean and upper bound.
Exact homogenization at transport strength therefore gives the $`C^{ij}`$ of Eq. (3), while $`\hat\rho`$ matches the photometric density and the lapse transfers directly, up to metric corrections of order $`10^{-6}`$.
The reduced axial conductivity comes from series path length and not from mechanical unbending of folds.
Unbending would distort the relation's shape in a way that the boost law's agreement with the empirical function to 0.009 dex rms disfavors for a large unbending compliance.

The scale-selective coupling averages $`C^{ij}`$ over regions one catchment length across, each holding at least $`N = 2A^2 \approx 6{,}050`$ independent domains by Appendix B.
By Paper I's Eq. (5) a layer's excess about its mean $`\nu - 1`$ has the variance $`(\nu - 1)(\nu - 1 + \delta_{\text{fv}})`$.
Independent domains add in quadrature to a fractional field rms between volumes of $`\sqrt{(\nu - 1)(\nu - 1 + \delta_{\text{fv}})}/(\nu\sqrt{N})`$, which at $`\delta_{\text{fv}} = 0.19`$ is at most 0.47 percent at the Solar circle and 1.25 percent at a boost of 30, toward $`1/\sqrt{N} \approx 1.3`$ percent.
Finer scales are screened and larger ones average, so 1.3 percent is the largest variation at any scale, under 0.006 dex of scatter, and reaching the bound of 0.057 dex would need $`N \lesssim 50`$.
Conduction on the scale of the layers would let flux detour round blocks of high excess, cutting a boost of 29.6 to 0.57 of itself.
The average over a catchment length instead suppresses detours to the square of the variation, $`\lesssim 2\times10^{-4}`$.
The homogenization rests on the incoherence premise, sector selectivity and the scale-selective coupling, closed by $`\bar\ell' = \nu(X)`$ and the relaxation of the axis of §A.3.

### A.3 Well-posedness and the stability of the alignment

The static acceleration $`-\nabla\Phi`$ is an exact gradient, so orbits are conservative.
With $`\bar\ell'`$ and $`\hat n`$ internal variables that evolve on renewal times, Eq. (3) is at each instant a linear elliptic equation for $`\Phi`$ with eigenvalues $`1/\bar\ell'`$ and $`\bar\ell'`$.
These are positive and bounded wherever the stretch is bounded, so uniform elliptic regularity gives existence and uniqueness.
In the static aligned limit of Eq. (5) the linearized eigenvalues, $`\mu > 0`$ and $`d(X\mu)/dX > 0`$, stay positive for all $`X > 0`$, so ellipticity holds outside isolated nulls of the field.
Away from alignment the stored axes channel the gradient, since a flux crossing $`\hat n`$ at an angle $`\chi`$ leaves the gradient at $`\arctan(\tan\chi/\bar\ell'^2)`$ from $`\hat n`$, only $`0.6^\circ`$ for $`\chi = 45^\circ`$ at $`\bar\ell' = 10`$.
In a uniform axis background round a point source the flux points radially, so one smoothing under the rule of §3.1 aligns $`\hat n`$ radially.
That is an exponentially stable fixed point, like the alignment with the conjugate force in continuum damage mechanics [59].
Stability against a rigid translation of a spherical pattern remains open, since both field and flux follow displaced axes beyond about 2 body radii, removing under 1 percent of the offset per smoothing.
For a sphere moving steadily at $`v`$, first-order theory under the flux rule gives a lag of $`(0.85\text{–}0.92) \times 2vT`$ that does not grow with radius, which full nonlinear relaxations confirm within 10 percent.
Across a freshly smoothed, uncrimped lamina, where $`C = 1`$, continuity of the normal flux and the tangential gradient tilts the interior gradient to $`\arctan(\tan\chi/\bar\ell')`$, so the gradient rule corrects only $`1/\bar\ell'`$ of a misalignment per smoothing.
Its trail grows as $`2vT\bar\ell'`$ times $`\tfrac12\ln(R_{\text{out}}/r)`$, the lag of §3.1, while a rule across the coarse-grained exterior gradient corrects only $`1/\bar\ell'^2`$ and its trail grows linearly with the halo.

### A.4 The spatial potential and fields that change

In static fields $`\Psi = \Phi`$ by the argument of Paper I's §3.4, which in spherical symmetry gives the metric of Eq. (7) for any profile of baryons and stretch.
When baryons move and $`C^{ij}(t, \mathbf{x})`$ evolves, Eq. (3) applied on each slice keeps $`\Psi = \Phi`$, and the time derivative of $`\partial_i(C^{ij}\partial_j\Psi) = 4\pi G\hat\rho`$ with continuity, $`\partial_t\hat\rho + \partial_i J^i = 0`$, gives $`\partial_i[\partial_t(C^{ij}\partial_j\Psi) + 4\pi G J^i] = 0`$.
That fixes the longitudinal momentum constraint, $`\partial_t(C^{ij}\partial_j\Psi)_L = -4\pi G J^i_L`$, which is linearized General Relativity when $`C^{ij} = \delta^{ij}`$.
In the phantom variables of Eq. (6) the anomalous mass is conserved through a polarization current $`-\partial_t P^i`$ with $`P^i = (\delta^{ij} - C^{ij})\partial_j\Phi/(4\pi G)`$, leaving only the transverse sector open.

### A.5 The limits of the test of the layer's direction

The test of §3.1 rests most on UGCA 444, DDO 64 and NGC 3109, whose innermost fields have errors of 0.23 to 0.64 dex.
In its least prediction the gradient rule is excluded only by the nine galaxies boosted by more than 10.
It tests the predicted pattern rather than the speeds, since no transverse velocity of these galaxies is measured and their speeds span a factor of only 1.35.
Inner rotation curves also hold systematic errors that the test does not model, and where a trail nears the radius the first-order lag is used beyond its range.
The speeds are those in the frame of the microwave background, mostly the Local Group's motion of 627 km/s, which each galaxy is taken to share.
Were the fabric's material to move with that local flow, a galaxy's speed through it would be its velocity relative to the Local Group.
We then take the line-of-sight part from the redshift and distance and 112 km/s for each transverse component, the rms line-of-sight part of the 14 galaxies with distances from the tip of the red giant branch.
The speeds are then 160 to 320 km/s, and the slope is $`-0.05 \pm 0.38`$, 2.8 standard deviations below the gradient rule's 1, or 3.2 with 200 km/s for each transverse component.
The nine galaxies boosted by more than 10 still exclude the rule's central prediction and disfavor its least at two standard deviations at most.
A test of the residuals' rank order over the 32 galaxies, which excludes the central prediction at about three standard deviations in the microwave background's frame, no longer does so with these speeds.

## Appendix B. The avalanche kinetics and the lattice simulation

In the material coordinates of the orientational sector the template's units occupy the sites of a cubic grid, distinct from the amorphous lattice of cells that bears the waves.
Each unit is a rigid, uncharged connected polycube with no wave of its own and with discrete cubic orientation labels, so aligned tiling is densest and mismatched labels form walls.
A shape fixes its number of labels and two inputs.
Its activation constant $`c_a`$ is the fresh vacant sites needed to turn it divided by its site count, and its raw packing error $`\delta_0`$ is the empty sites per occupied site after random sequential jamming in the bulk.
A roughening lays the units of its domain at random throughout the bulk in the same way.
The selection takes 59 shapes of up to 36 sites, those of a catalog of 62 whose avalanche loci cross the marginal identity.
Of them only the $`1\times1\times4`$ rod of four sites lands inside the divisor window of 5.70 to 6.19 under every definition of the turning hole.
It has 3 labels, leaves 22 percent of the sites vacant, $`\delta_0 = 0.282`$, and needs 3 fresh sites per rotation, $`c_a = 3/4`$.
The window's lower edge gives a scale of $`0.951\times10^{-10}\ \mathrm{m\ s^{-2}}`$ at 67.4 km/s/Mpc, and its upper edge $`0.948\times10^{-10}\ \mathrm{m\ s^{-2}}`$ at 73 km/s/Mpc.
Four other shapes enter under the cheapest reorientation, and others under the largest change or a plain mean.
Between the constrained fit's divisors of 5.57 and 5.98 the X pentomino, a plus of five sites with $`c_a = 2/5`$, enters as well, at 5.61 and $`\delta_{\text{fv}} = 0.195`$.

The kinetics rest on two premises, that roughening lays material loose and that avalanches anneal it.
In a mean-field model of $`N_{\text{s}}`$ sites holding local free volumes $`\delta_i`$, distinct from a layer's crimp, three rules act in turn, primary roughening, the free-volume activated triggering of Cohen and Turnbull [60] and partial compaction:

$$\delta_i \to \delta_0, \qquad p_{\text{trig}} = \min\lbrace 1,\ (E/E_{\text{trig}})\ e^{-c_a/\delta_j}\rbrace, \qquad \delta_j \to (1 - \eta_a)\ \delta_j \quad (12)$$

Each primary resets a random site to $`\delta_0`$ and radiates $`Z_1\delta_0^2`$, in units of $`\tfrac12\lvert K_0\rvert v_u`$, to receivers, and a kick $`E`$ at site $`j`$ triggers a repack that radiates $`Z_1\delta_j^2`$ onward and compacts $`\delta_j`$ by the efficiency $`\eta_a`$.
Here $`E_{\text{trig}}`$ is the trigger scale, $`Z_1`$ cancels from $`E/E_{\text{trig}}`$, and where no layer stands a re-laying adds nothing lasting to the crimp, by the identification of §4.1.
The primary and its secondary repacks, counted until quiescence, give the mean amplification $`A`$, with no tuned branching ratio.
Free-volume feedback tunes the branching ratio to $`1 - 1/A < 1`$, a mean-field attractor [20, 61, 62], and the injection $`\langle\delta_w\rangle - \bar\delta`$ balances the removal $`(A - 1)\eta_a\delta_{\text{emit}}`$:

$$A = 1 + \frac{\langle\delta_w\rangle - \bar\delta}{\eta_a\ \delta_{\text{emit}}} \quad (13)$$

with $`\langle\delta_w\rangle`$ the mean deposited free volume, $`\bar\delta`$ the standing mean and $`\delta_{\text{emit}}`$ the mean free volume of the compacted sites.
Over scans of $`5\times10^4`$ sites, $`\eta_a A \delta_{\text{emit}}^2`$ stays nearly constant over a decade in $`\eta_a`$, with $`A \propto 1/\eta_a`$.

Then 398 lattice runs place the kernel on a periodic $`16^3`$ cubic grid, checked from $`12^3`$ to $`32^3`$, with six nearest-neighbor kicks, a stand-in trigger scale $`E_{\text{trig}} = 0.01\ Z_1\delta_0^2/6`$ and 2 to 12 labels.
A unit matching its neighbors' plurality lays $`\delta_w = 0`$, otherwise $`\delta_0`$, and the inputs are the rod's raw packing error and three others.
The runs self-organize from every cold start, with dissipation holding the branching ratio below one [20, 61–63].
They obey Eq. (13), with a drift term for the slowly changing standing mean, to $`8\times10^{-6}`$, and match random-neighbor controls within 1.3 percent in $`A`$ and 0.001 in $`\delta_{\text{emit}}`$.
With $`\delta_{\text{fv}} = \delta_{\text{emit}}`$ at $`Z_1 = 1`$, the stationary locus crossed with $`A\ \delta_{\text{emit}}^2 = 2`$ maps $`(\delta_0, c_a)`$ to $`(\delta_{\text{fv}}, A, \eta_a)`$.
For the rod it gives $`\delta_{\text{fv}} = 0.188`$, $`A = 57`$, $`\eta_a = 1.0`$ percent and $`\mathcal{D} = 5.81`$, inside the window for $`E_{\text{trig}} \in [0.0033,\ 0.013]`$ under full turning-hole activation.
The divisor moves by about 7 percent per factor of three in $`E_{\text{trig}}`$, and between the constrained fit's divisors of 5.57 and 5.98 the rod stays inside for 0.006 to 0.018.
The simulated compaction efficiencies, 0.13 to 2.0 percent, resemble the small share of flow dilatation that metallic glasses keep [64, 65] and the sub-percent compaction per tap of granular packs [66].
One-signed annealing, $`\delta_{\text{emit}}/\delta_0 \in [0.60,\ 0.97]`$, disfavors a free volume equal to the raw $`\delta_0`$ and so supports the self-organized interpretation.
By estimate, the mean-field cutoff of $`2A^2`$ domains [61] must fit within a region one catchment length across, so such a region holds at least $`2A^2 \approx 6{,}050`$ to 6,500 domains.
Each, if as thick as wide, is at most $`0.055\ \ell_c`$ across, or 3.2 to 11 pc in the tightened window.
Whether long-range $`r^{-6}`$ Eshelby kicks give the mean-field cutoffs on the lattice remains open.

The self-noise also keeps neighboring domains from ordering, which preserves the incoherence premise.
In the conservative limit of aspect ratio one, a layer stacked in register or out of it has 6 or 12 neighbors, coupled by at most one misfit energy.
In three-dimensional Ising statistics of the folds, stacks with 12 neighbors order below a noise temperature of about 9.75 misfit energies, which Monte Carlo runs on a face-centered cubic lattice confirm, and stacks with 6 below about 4.5.
The ordering point spans 4.4 to 15.5 across the fold's symmetry, the number of neighbors and the fluctuation corrections, and couplings in proportion to the shared area lower it to about 1.6.
In the tightened window, with 1 to 3.4 events per memory time each amplified by $`Z \approx 55`$, the agitation is 55 to 190 misfit energies per domain.
That exceeds 9.75 by 5.7 at the slow edge and 19.5 at the fast edge with the largest set point, and by at least 3.6 across the widest range of the ordering point.
The margin rests on a noise temperature that counts each event once and an alignment energy bounded per pair, and the exact order-one factors belong to the microstructure theory.

## Appendix C. Notation

Table 5 adds the recurring symbols of this paper to the notation of Paper I's Table 2.

**Table 5.** *Notation.*

| Symbol | Meaning |
|---|---|
| $`\bar g_{ij}`$, $`\sqrt{\bar g}`$, $`\bar\nabla_i`$ | the metric of the covariant form of §A.1, with the squares of the principal stretches as its principal values, the root of its determinant and its covariant derivative |
| $`b`$, $`n`$ | the exchange's net-to-gross bias, $`3H_{\rm dS}/\Gamma`$, with $`\Gamma`$ the total renewal rate; the renewal events per domain within one memory time |
| $`\tau_{\text{eq}}`$, $`\tau_{\text{rel}}`$ | the equilibration time, Eq. (8); the pattern's relaxation time, Eq. (10) |
| $`Z_1 = (\varepsilon_u/\delta_{\text{fv}})^2`$, $`Z = Z_1 A`$ | the bare noise sum, with $`\varepsilon_u`$ the unit's expressed dilation; the delivered noise sum, with $`A`$ the amplification, the mean size of an avalanche |
| $`v_u`$ | a unit's volume |
| $`T`$ | the mean interval between smoothings, §3.1 |
| $`\delta_0`$, $`c_a`$ | a unit's raw packing error and its activation constant, Appendix B |
| $`\eta_a`$, $`E_{\text{trig}}`$ | the compaction efficiency of a repack; the trigger scale of a repack, Eq. (12) |
| $`\delta_i`$, $`\delta_w`$, $`\delta_{\text{emit}}`$ | a site's local free volume, the free volume a laid unit deposits and the mean free volume of the compacted sites, Eqs. (12) and (13) |
| $`t_{\text{res}}`$ | a system's residence time within its radius, §4.2 |
| $`N`$ | the independent domains in a region one catchment length across, §A.2 |
| $`P`$, $`\Upsilon_{\text{dyn}}`$, $`\Upsilon_\star`$ | the factor of ambient rescaling; a cluster's dynamical and stellar mass-to-light ratios, §6.3 |

## Acknowledgments

The author declares that no external funding was received for this study.
This work has made use of the SIMBAD database and of the VizieR catalogue access tool, both operated at CDS, Strasbourg, France.
In accordance with research-integrity guidelines on the use of artificial-intelligence tools, the author discloses the following use, which does not meet the criteria for authorship.
Claude, an artificial-intelligence model made by Anthropic, was used under the direction of the author to assist in the development and internal review of this work.
This assistance included working derivations and analyses under iterative direction, and implementing and running the lattice simulation of the avalanche kinetics and the tests against the SPARC and globular-cluster data.
It also included generating the figures and drafting and revising portions of the manuscript text.
The core physical thesis, the Cosmic Fabric Model, the postulates on which the series rests, and all research directions and decisions are the author's own or those of the author's coauthors of [9, 10, 18].
The author critically evaluated, tested and verified all AI-assisted derivations, analyses and text, made all research and editorial decisions, and maintains full ethical and legal accountability for the accuracy, originality and integrity of the presented work.


## References

[1] F. Lelli, S. S. McGaugh, and J. M. Schombert, "SPARC: Mass models for 175 disk galaxies with Spitzer photometry and accurate rotation curves," Astron. J., vol. 152, 157, 2016.

[2] S. S. McGaugh, F. Lelli, and J. M. Schombert, "Radial acceleration relation in rotationally supported galaxies," Phys. Rev. Lett., vol. 117, 201101, 2016.

[3] P. Li, F. Lelli, S. McGaugh, and J. Schombert, "Fitting the radial acceleration relation to individual SPARC galaxies," Astron. Astrophys., vol. 615, A3, 2018.

[4] F. Lelli, S. S. McGaugh, J. M. Schombert, and M. S. Pawlowski, "The relation between stellar and dynamical surface densities in the central regions of disk galaxies," Astrophys. J. Lett., vol. 827, L19, 2016.

[5] B. Famaey and S. S. McGaugh, "Modified Newtonian Dynamics (MOND): Observational phenomenology and relativistic extensions," Living Rev. Relativ., vol. 15, no. 10, 2012.

[6] M. Milgrom, "A modification of the Newtonian dynamics as a possible alternative to the hidden mass hypothesis," Astrophys. J., vol. 270, pp. 365–370, 1983.

[7] J. Bekenstein and M. Milgrom, "Does the missing mass problem signal the breakdown of Newtonian gravity?," Astrophys. J., vol. 286, pp. 7–14, 1984.

[8] M. Milgrom, "Quasi-linear formulation of MOND," Mon. Not. R. Astron. Soc., vol. 403, pp. 886–895, 2010.

[9] T. G. Tenev and M. F. Horstemeyer, "Mechanics of spacetime — A solid mechanics perspective on the theory of general relativity," Int. J. Mod. Phys. D, vol. 27, no. 8, 1850083, 2018.

[10] T. G. Tenev, C. B. Ward, T. F. Tenev, and M. F. Horstemeyer, "Stability of an elastic space with negative bulk modulus: Open-system growth, Friedmann expansion and a de Sitter floor," Zenodo preprint, version 5, 2026, doi: 10.5281/zenodo.21652255. Versions 1 and 2 have the earlier title "Emergent de Sitter expansion and closed topology from the Cosmic Fabric Model as an open thermodynamic system: Resolving the negative bulk modulus paradox."

[11] T. G. Tenev, "The dark-matter effect in the Cosmic Fabric Model. I. A derived law for galaxies with one fitted constant," Zenodo preprint, 2026, doi: 10.5281/zenodo.24533985.

[12] T. G. Tenev, "The dark-matter effect in the Cosmic Fabric Model. III. The outer limit of the law for galaxies," in preparation.

[13] T. G. Tenev, "The dark-matter effect in the Cosmic Fabric Model. IV. The dark mass of the cosmic web and of groups and clusters," in preparation.

[14] R. Brada and M. Milgrom, "Exact solutions and approximations of MOND fields of disc galaxies," Mon. Not. R. Astron. Soc., vol. 276, no. 2, pp. 453–459, 1995.

[15] M. M. Brouwer et al., "The weak lensing radial acceleration relation: Constraining modified gravity and cold dark matter theories with KiDS-1000," Astron. Astrophys., vol. 650, A113, 2021.

[16] T. Mistele, S. McGaugh, F. Lelli, J. Schombert, and P. Li, "Indefinitely flat circular velocities and the baryonic Tully–Fisher relation from weak lensing," Astrophys. J. Lett., vol. 969, L3, 2024.

[17] T. G. Tenev, "Modified Newtonian dynamics after four decades: The idea, the evidence, and the open questions," Zenodo preprint, 2026, doi: 10.5281/zenodo.21693735.

[18] T. G. Tenev and M. F. Horstemeyer, "Dark matter effect attributed to the inherent structure of cosmic space," Int. J. Mod. Phys. D, vol. 28, no. 8, art. 1950082, 2019.

[19] J. D. Eshelby, "The determination of the elastic field of an ellipsoidal inclusion, and related problems," Proc. R. Soc. London A, vol. 241, pp. 376–396, 1957.

[20] S. Zapperi, K. B. Lauritsen, and H. E. Stanley, "Self-organized branching processes: Mean-field theory for avalanches," Phys. Rev. Lett., vol. 75, pp. 4071–4074, 1995.

[21] Planck Collaboration, N. Aghanim et al., "Planck 2018 results. VI. Cosmological parameters," Astron. Astrophys., vol. 641, A6, 2020.

[22] G. W. Milton, *The Theory of Composites*. Cambridge Univ. Press, 2002.

[23] J. K. Tien and S. M. Copley, "The effect of uniaxial stress on the periodic morphology of coherent gamma prime precipitates in nickel-base superalloy crystals," Metall. Trans., vol. 2, pp. 215–219, 1971.

[24] J. D. Bekenstein, "Relativistic gravitation theory for the modified Newtonian dynamics paradigm," Phys. Rev. D, vol. 70, 083509, 2004.

[25] C. Skordis and T. Złośnik, "New relativistic theory for modified Newtonian dynamics," Phys. Rev. Lett., vol. 127, 161302, 2021.

[26] Ya. B. Zel'dovich, "The equation of state at ultrahigh densities and its relativistic limitations," Sov. Phys. JETP, vol. 14, pp. 1143–1147, 1962.

[27] M. Nagel, S. R. Parker, E. V. Kovalchuk, P. L. Stanwix, J. G. Hartnett, E. N. Ivanov, A. Peters, and M. E. Tobar, "Direct terrestrial test of Lorentz symmetry in electrodynamics to 10⁻¹⁸," Nat. Commun., vol. 6, 8174, 2015, doi: 10.1038/ncomms9174.

[28] LIGO Scientific Collaboration, Virgo Collaboration, Fermi Gamma-ray Burst Monitor, and INTEGRAL, B. P. Abbott et al., "Gravitational waves and gamma-rays from a binary neutron star merger: GW170817 and GRB 170817A," Astrophys. J. Lett., vol. 848, no. 2, L13, 2017, doi: 10.3847/2041-8213/aa920c.

[29] S. Boran, S. Desai, E. O. Kahya, and R. P. Woodard, "GW170817 falsifies dark matter emulators," Phys. Rev. D, vol. 97, no. 4, 041501, 2018, doi: 10.1103/PhysRevD.97.041501.

[30] T. G. Tenev and M. F. Horstemeyer, "Recovering the principle of relativity from the cosmic fabric model of space," Rep. Adv. Phys. Sci., vol. 2, no. 4, art. 1850011, 2018.

[31] C. M. Will, "The confrontation between general relativity and experiment," Living Rev. Relativ., vol. 17, no. 4, 2014, doi: 10.12942/lrr-2014-4.

[32] L. Shao and N. Wex, "New tests of local Lorentz invariance of gravity with small-eccentricity binary pulsars," Class. Quantum Grav., vol. 29, no. 21, 215018, 2012, doi: 10.1088/0264-9381/29/21/215018.

[33] L. Shao, R. N. Caballero, M. Kramer, N. Wex, D. J. Champion, and A. Jessner, "A new limit on local Lorentz invariance violation of gravity from solitary pulsars," Class. Quantum Grav., vol. 30, no. 16, 165019, 2013, doi: 10.1088/0264-9381/30/16/165019.

[34] M. S. Dresselhaus and G. Dresselhaus, "Intercalation compounds of graphite," Adv. Phys., vol. 30, no. 2, pp. 139–326, 1981, doi: 10.1080/00018738100101367.

[35] K. Norrish, "The swelling of montmorillonite," Discuss. Faraday Soc., vol. 18, pp. 120–134, 1954.

[36] M. Müller and M. Wyart, "Marginal stability in structural, spin, and electron glasses," Annu. Rev. Condens. Matter Phys., vol. 6, pp. 177–200, 2015.

[37] J. S. Custer, M. O. Thompson, D. C. Jacobson, J. M. Poate, S. Roorda, W. C. Sinke, and F. Spaepen, "Density of amorphous Si," Appl. Phys. Lett., vol. 64, no. 4, pp. 437–439, 1994, doi: 10.1063/1.111121.

[38] R. Brückner, "Properties and structure of vitreous silica. I," J. Non-Cryst. Solids, vol. 5, no. 2, pp. 123–175, 1970, doi: 10.1016/0022-3093(70)90190-0.

[39] J. W. Anthony, R. A. Bideaux, K. W. Bladh, and M. C. Nichols, Eds., "Quartz," in Handbook of Mineralogy, version 1.2, Mineral Data Publishing, 2001.

[40] G. W. Angus, G. Gentile, R. Swaters, B. Famaey, A. Diaferio, S. S. McGaugh, and K. J. van der Heyden, "Mass models of disc galaxies from the DiskMass Survey in modified Newtonian dynamics," Mon. Not. R. Astron. Soc., vol. 451, no. 4, pp. 3551–3580, 2015.

[41] E. V. Pitjeva and N. P. Pitjev, "Relativistic effects and dark matter in the Solar System from observations of planets and spacecraft," Mon. Not. R. Astron. Soc., vol. 432, pp. 3431–3437, 2013.

[42] K.-H. Chae, "Breakdown of the Newton–Einstein standard gravity at low acceleration in internal dynamics of wide binary stars," Astrophys. J., vol. 952, no. 2, art. 128, 2023.

[43] I. Banik, C. Pittordis, W. Sutherland, B. Famaey, R. Ibata, S. Mieske, and H. Zhao, "Strong constraints on the gravitational law from Gaia DR3 wide binaries," Mon. Not. R. Astron. Soc., vol. 527, no. 3, pp. 4573–4615, 2024.

[44] S. A. Cookson, I. Banik, K. El-Badry, W. Sutherland, Z. Penoyre, C. Pittordis, and C. J. Clarke, "A quality framework for testing gravity with wide binaries: no evidence for MOND," Mon. Not. R. Astron. Soc., vol. 547, no. 2, art. stag342, 2026 (arXiv:2602.24035).

[45] K.-H. Chae and Y. Yoon, "Revisiting data quality control and multiple-star modeling in wide binary gravity tests: confirmation of MOND-type gravitational anomaly at low acceleration," arXiv:2607.14450, 2026 (preprint).

[46] H. Baumgardt and M. Hilker, "A catalogue of masses, structural parameters, and velocity dispersion profiles of 112 Milky Way globular clusters," Mon. Not. R. Astron. Soc., vol. 478, pp. 1520–1557, 2018, with the maintained database at https://people.smp.uq.edu.au/HolgerBaumgardt/globular/, whose parameter table was retrieved on 17 July 2026.

[47] H. Baumgardt, M. Hilker, A. Sollima, and A. Bellini, "Mean proper motions, space orbits, and velocity dispersion profiles of Galactic globular clusters derived from Gaia DR2 data," Mon. Not. R. Astron. Soc., vol. 482, no. 4, pp. 5138–5155, 2019.

[48] R. Ibata et al., "The globular cluster NGC 2419: a crucible for theories of gravity," Astrophys. J., vol. 738, no. 2, art. 186, 2011.

[49] W. E. Harris, "A catalog of parameters for globular clusters in the Milky Way," Astron. J., vol. 112, p. 1487, 1996, 2010 edition (arXiv:1012.3224).

[50] N. F. Martin, J. T. A. de Jong, and H.-W. Rix, "A comprehensive maximum likelihood analysis of the structural properties of faint Milky Way satellites," Astrophys. J., vol. 684, no. 2, pp. 1075–1092, 2008, doi: 10.1086/590336.

[51] S. E. Koposov, V. Belokurov, G. Torrealba, and N. W. Evans, "Beasts of the Southern Wild: Discovery of nine ultra faint satellites in the vicinity of the Magellanic Clouds," Astrophys. J., vol. 805, no. 2, 130, 2015, doi: 10.1088/0004-637X/805/2/130.

[52] J. D. Simon et al., "A complete spectroscopic survey of the Milky Way satellite Segue 1: the darkest galaxy," Astrophys. J., vol. 733, 46, 2011.

[53] J. D. Simon et al., "Stellar kinematics and metallicities in the ultra-faint dwarf galaxy Reticulum II," Astrophys. J., vol. 808, 95, 2015.

[54] S. S. McGaugh and J. Wolf, "Local Group dwarf spheroidals: Correlated deviations from the baryonic Tully–Fisher relation," Astrophys. J., vol. 722, no. 1, pp. 248–261, 2010, doi: 10.1088/0004-637X/722/1/248.

[55] J. Petersen and F. Lelli, "A first attempt to differentiate between modified gravity and modified inertia with galaxy rotation curves," Astron. Astrophys., vol. 636, A56, 2020.

[56] T. G. Tenev, "Code and data for the dark-matter effect in the Cosmic Fabric Model, Papers I and II," Zenodo, software, version 1.0.4, 2026, doi: 10.5281/zenodo.24876653.

[57] F. Lelli, S. S. McGaugh, and J. M. Schombert, "SPARC Galaxy Rotation Curve," Zenodo, dataset, Nov. 2016, doi: 10.5281/zenodo.16284118, license CC BY 4.0. Accessed: Jul. 13, 2026.

[58] Baumgardt globular-cluster database, "combined fundamental-parameter table (combined_table.txt)," with the velocity-dispersion and parameter pages. [Online]. Available: https://people.smp.uq.edu.au/HolgerBaumgardt/globular/. Accessed: Jul. 17, 2026 (table) and Oct. 10, 2026 (pages).

[59] J. Lemaitre, *A Course on Damage Mechanics*, 2nd ed. Springer, 1996.

[60] M. H. Cohen and D. Turnbull, "Molecular transport in liquids and glasses," J. Chem. Phys., vol. 31, pp. 1164–1169, 1959.

[61] K. B. Lauritsen, S. Zapperi, and H. E. Stanley, "Self-organized branching processes: Avalanche models with dissipation," Phys. Rev. E, vol. 54, pp. 2483–2488, 1996.

[62] A. Vespignani and S. Zapperi, "How self-organized criticality works: A unified mean-field picture," Phys. Rev. E, vol. 57, pp. 6345–6362, 1998.

[63] T. G. Tenev, "Avalanches and self-organized criticality: The idea, the theory, and the evidence," Zenodo preprint, 2026, doi: 10.5281/zenodo.22151213.

[64] F. Spaepen, "A microscopic mechanism for steady state inhomogeneous flow in metallic glasses," Acta Metall., vol. 25, pp. 407–415, 1977.

[65] M. Heggen, F. Spaepen, and M. Feuerbacher, "Creation and annihilation of free volume during homogeneous flow of a metallic glass," J. Appl. Phys., vol. 97, no. 3, 033506, 2005, doi: 10.1063/1.1827344.

[66] J. B. Knight, C. G. Fandrich, C. N. Lau, H. M. Jaeger, and S. R. Nagel, "Density relaxation in a vibrated granular material," Phys. Rev. E, vol. 51, pp. 3957–3963, 1995.

