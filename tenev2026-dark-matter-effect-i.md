# The Dark-Matter Effect in the Cosmic Fabric Model. I. A Derived Renewal Law for Galaxies, Its Field Theory, and Small-Scale Screening

**Document Metadata**

| | |
|---|---|
| **Store** | public-portfolio |
| **Publication** | Preprint, Zenodo, 2026 |
| **Published** | 2026-12-18 (Zenodo v3) |
| **DOI / URL** | https://doi.org/10.5281/zenodo.24533985 — concept DOI, cite this one for all versions; this version is 10.5281/zenodo.25400254 |
| **Licence** | CC BY 4.0 |
| **Cite as** | T. G. Tenev, "The dark-matter effect in the Cosmic Fabric Model. I. A derived renewal law for galaxies, its field theory, and small-scale screening," Zenodo, preprint, 2026, doi: 10.5281/zenodo.24533985. |
| **Converted from** | research-workbench `cfm-dark-sector/cfm-dme-1.md`, commit `f1faf4a2` (v66) — the Markdown from which the deposited PDF was built |

---

**T. G. Tenev**\*

\* Corresponding author: Tichomir G. Tenev, Ph.D., ticho@tenev.com

## Abstract

From the renewal of space in the Cosmic Fabric Model, we derive a galactic boost law for the dark-matter effect, its field theory, and its small-scale screen, and test them across rotation curves, high-redshift disks, and compact systems.
Modified Newtonian dynamics (MOND) describes how galactic dynamics tracks baryons through one empirical acceleration scale near $`cH_0/2\pi`$ and a chosen interpolation function, yet leaves open the physical origin of both and why galactic gravity reflects the expansion rate.
In the model's open-system form, space is an elastic solid maintained by a two-way exchange with a precursor, the renewal, whose small net is cosmic expansion.
Under one new postulate modeled on athermal transformations in solids, a renewal event re-lays its layer in alignment whenever the strain contrast across one catchment length exceeds an exponentially drawn threshold; unaligned events trap a free volume folded along the field.
Because the aligning fraction grows linearly in weak fields, this kinetic balance yields the exact deep-MOND exponent of $`-1/2`$ and a one-parameter interpolation family reducing to MOND's simple function as the free volume vanishes.
On aligned layers the coarse-grained field equation is exact aquadratic-Lagrangian dynamics, and because one local law transmits both metric potentials, lensing matches dynamical mass at linear order.
Two identifications eliminate the interfacial set point, tying a time-frozen acceleration scale, $`a_0 = cH_{\rm dS}\ln(1+\delta_{\text{fv}})`$, to the de Sitter floor $`H_{\rm dS}`$ with one fitted constant.
On SPARC rotation curves, the algebraic law matches the empirical radial-acceleration function (within 0.5σ under standard priors, while catalog-distance fits favor that function by up to 3.0σ) and leads MOND's simple function by 1.6σ at $`a_0 = (0.97 \pm 0.07)\times10^{-10}\ \mathrm{m\ s^{-2}}`$ (about $`cH_0/7`$).
This scale sets the free volume at $`0.197 \pm 0.016`$ at $`H_0 = 67.4`$ km/s/Mpc (beside vitreous silica's 0.20), and unconstrained two-parameter fits meet this relation within 0.9σ.
Disks at redshifts 0.6 to 2.5 favor a frozen scale over one tracking $`H(z)`$ ($`\chi^2 = 156`$ versus $`413`$).
Observation brackets the catchment length at about 30 to 200 pc.
Smaller systems keep their own fields Newtonian, a null prediction for wide binaries, while globular clusters favor this screen over an ambient-stretch coupling ($`\Delta\ln\mathcal{L} = 60`$ to $`72`$).
Open tests include: the 0.06 dex rms midplane suppression generic to modified-gravity operators (the full solution trailing algebraic fits by 1.7σ to 2.0σ and full simple-function fits by up to 2.7σ, below 1σ if stellar mass-to-light ratios rise 20 percent, with about 2σ residual-slope tension), and screened ultra-faint dwarfs' dispersions, unexplained by the law if in equilibrium.

## 1. Introduction

In the outskirts of disk galaxies, stars and gas orbit faster than the Newtonian gravity of the visible matter permits, implying dynamical masses typically up to ten times the visible mass.
Four decades of rotation-curve work, culminating in the Spitzer Photometry and Accurate Rotation Curves (SPARC) database [1], establish that this dark-matter effect is a near-deterministic function of the visible baryons alone.
Thousands of orbital measurements fall onto a single curve, the radial-acceleration relation [2], whose intrinsic scatter (the spread unexplained by measurement error) lies below 0.057 dex [3].
Across 2,693 points in 153 galaxies, McGaugh, Lelli, and Schombert [2] fitted its transition scale at $`g_\dagger = (1.20 \pm 0.02_{\rm rand} \pm 0.24_{\rm sys})\times10^{-10}\ \mathrm{m\ s^{-2}}`$.
Its low-acceleration limb is the baryonic Tully–Fisher relation, with logarithmic slope 4 and intrinsic scatter $`0.10 \pm 0.02`$ dex [4], tighter than the minimum floor of about 0.15 dex produced by halo-to-halo variance in a standard-model treatment [5].
So small a scatter implies that the baryons set the acceleration of each orbit almost point by point: per-galaxy fits that let the scale vary find no second structural parameter [3], a directness mirrored in the central-density relation [6].
Weak lensing extends the same relation two orders of magnitude lower in acceleration [7, 8], and its characteristic scale, $`a_0 \approx 1.2\times10^{-10}\ \mathrm{m\ s^{-2}}`$, matches $`cH_0/2\pi`$ within tens of percent [9], where $`H_0`$ is the present expansion rate.
That coincidence most demands a physical explanation.

Modified Newtonian dynamics (MOND), proposed by Milgrom [10], codifies this regularity phenomenologically without explaining its origin, since its interpolation function is chosen from a menu and its scale is fitted to observation.
Four accounts propose a physical mechanism for it [11–16], whereas MOND's relativistic completions [17, 18] and its nonrelativistic field theories take both the interpolation function and the scale as external inputs.
Those field theories are the aquadratic-Lagrangian theory (AQUAL) of Bekenstein and Milgrom [19] and the quasi-linear formulation of Milgrom (QUMOND) [20].
As examined in our review of MOND [21], a physical explanation must derive the acceleration scale and its coincidence with the cosmic expansion rate, the exact deep-MOND exponent, the point-by-point tightness of the relation, and the suppression of anomalies at high acceleration, while risking concrete predictions that neither MOND nor the standard model makes.
In AQUAL, a uniform external field alters a bound system's internal dynamics, which Newtonian gravity with dark matter forbids, and analyses of Gaia's wide binaries currently clash over that effect [22, 23].
A complete account must also extend beyond spherical symmetry, because an algebraic relation cannot hold exactly in a flattened disk's midplane [24], and it must produce gravitational lensing from the same field that governs orbits.

We propose that within galaxies the dark-matter effect is a constitutive gravitational boost of space itself, governed by the same material properties that set the floor of cosmic expansion and the spatial range over which space responds to a system's field.
We adopt the open-system formulation [25] of the Cosmic Fabric Model, in which three-dimensional space is a thin elastic solid, the fabric [26], whose expansion is the small net residual of a much faster two-way exchange with a bulk precursor: the fabric's renewal.
A renewal event re-lays its layer in ordered alignment whenever the field's strain contrast across the catchment length (its range of sensing) exceeds a threshold drawn at the event; otherwise it traps a discrete free volume.
Around a galaxy's baryons, trapped free volume accumulates as folded material path along the field, creating a radial path stretch that steepens the potential gradient and appears to orbiting stars as extra mass.
From this steady kinetic balance we derive the renewal growth boost law (MOND's simple function tempered by an exponential high-field hardening) together with its field equation: exact AQUAL dynamics on the aligned state of the layers.
Two constitutive identifications with laboratory behaviors of ordinary solids relate the law's scale directly to the de Sitter rate $`H_{\rm dS}`$, the rate at which the fabric would grow if it held no matter and the floor that cosmic expansion approaches as matter thins.
Systems smaller than the catchment length retain unboosted Newtonian internal fields, while renewal kinetics bound how rapidly a disturbed region returns to the steady balance.
Figure 1 places the astronomical systems that test the law against the screen below the catchment length and a nested, partial residence screen.

Table 1 compares the observed dark-matter effect across four classes of astronomical system against both the Newtonian field of visible baryons and MOND's algebraic law under its simple interpolation function.
In an algebraic law, the boosted acceleration at each point follows directly from the local Newtonian baryonic acceleration $`g_N`$ as $`g = \nu(g_N/a_0)\ g_N`$ with interpolation function $`\nu`$.
In a field law, it follows from a partial differential equation such as the modified Poisson equation of AQUAL, whose nonlinear operator acts on the potential across space, and in spherical symmetry the two laws coincide.
Near $`a_0`$ the simple function boosts more than MOND's standard function and the empirical function of the radial-acceleration relation, whereas deep below $`a_0`$ all three converge, so the comparisons of Table 1 hold across all three forms.

**Table 1.** *The four classes, with the dark-matter effect that each shows beyond the Newtonian field of its baryons, and MOND's algebraic law with its simple interpolation function against the data.*
*Values for the small systems come from §5.4, and those for the groups, the cluster cores and the web from a computation that the code deposit of the data statement holds with the sources of the data it reads.*

| Class | Effect beyond the baryons' Newtonian field | MOND's law against the data |
|---|---|---|
| *Small systems*<br>compact systems in the Galaxy, from about one astronomical unit to about 100 pc, at or below the catchment length of 30 to 200 pc | no effect observed, except in the ultra-faint dwarfs Segue 1 and Reticulum II, whose dispersions lie an order of magnitude above the Newtonian value [27, 28], and in wide binaries, where it is contested [22, 23] | MOND predicts boosts of 1.02 to 2.13 in the globular clusters of [29, 30], which their mass-to-light ratios do not show; wide binaries contested [22, 23] |
| *Galaxies*<br>one bound system with a single dominant center, from 0.2 kpc to about 1 Mpc | orbits that imply typically up to ten times the visible mass in the outskirts, as a function of the baryons' Newtonian field | residuals of 0.06 dex or less after per-galaxy fits [3] about the empirical function of the radial-acceleration relation, which lies within 0.02 dex of the simple function; lensing on the same curve to accelerations a hundred times lower [7] |
| *Groups and clusters*<br>bound aggregates of galaxies in hot gas, with cores of 0.1 to 1 Mpc | a surplus over the baryons in the lensing of groups and in the hydrostatic field of cluster cores [31], which Paper II [32] treats | short of the groups' lensing inside 0.3 Mpc and of the cores' field; lensing peaks on the galaxies in mergers [33] |
| *Large-scale structure*<br>the unbound web beyond groups, at wavelengths of 13 to 500 Mpc/h | a lensing surplus over the baryons [34, 35], which the standard model fits with one ratio of dark matter to baryons to about 10 percent and which Paper II treats | above the measured lensing [34, 35] |

Measured against the Newtonian field of the baryons, every departure in Table 1 is a surplus; measured against MOND's universal law, however, the four classes diverge sharply.
At accelerations where disk galaxies follow the law closely, cluster cores exhibit far more gravity than MOND gives while the cosmic web exhibits substantially less.
Because our boost law is likewise driven by the local field with an interpolation function close to the simple one, the two papers of this series apply it strictly to *bodies*, the bound concentrations of matter defined in §2.1.
Neither paper applies the boost law above a conventionally inferred host halo mass threshold near $`10^{13}`$ solar masses, which Paper II [32] selects from observation.

![Where the boost law acts and its two screens, as residence time in the fabric's frame against system radius, with the window of the catchment length, the residence floor and the classes of system along the strip of their speeds](https://figures.tgtenev.com/tenev2026-dark-matter-effect-i/zenodo-v3/fig01-map-screens.svg)

**Figure 1.** Where the boost law acts, mapped on the plane of a system's residence time in the fabric's frame against its radius.
Inside a body the law boosts the body's field, whereas systems smaller than the catchment length, the range over which a renewal event senses the field, keep their own fields Newtonian.
The darker band marks the range of about 30 to 200 pc in which the data place the catchment length.
The dashed line inside it marks the floor of 58 pc that the adopted fast edge of the kinetics sets (§4.1).
A system's residence time is the time it takes to cross its own diameter at its speed through the frame of the fabric's material.
The blue strip spans speeds of 230 to 600 km/s, which cover either frame of §3.4, up to about the Local Group's speed in the frame of the microwave background.
Systems below the residence floor, the line at the fast edge of $`10^3`$ yr, also meet a second, partial screen (§4.1), which the strip reaches only below about 0.3 pc, inside the screen by size.
Ovals span the radii of each class at those speeds, for a stellar system its half-light radius and for a wide binary half its separation.
For the globular clusters [29, 30] and the SPARC galaxies [1] they span the middle 80 percent of the catalogs, and for the ultra-faint dwarfs the radii of Segue 1 and Reticulum II [83, 84].
The dot marks the Sun's crossover shell at 370 km/s, the Solar System's speed in the frame of the microwave background.
The law is not applied above a conventionally inferred host halo mass of about $`10^{13}`$ solar masses, a cut in mass that this plane does not show.
There, in groups and clusters of galaxies and in the cores of clusters, a component of open nature supplies the excess.
The map ends at 100 kpc, near the largest radius of the rotation curves, and leaves out the dark sessile mass of §2.1, uniform on these scales.

This paper is the first of two on the dark-matter effect in the Cosmic Fabric Model.
It derives the first source of the effect, the boost that renewal gives the gravitational field of a body's gathered mass, as a physical law with one fitted constant, completes that law into a field theory with explicit relaxation kinetics, and tests it across galaxies and compact stellar systems.
Paper II [32] confines the boost law to bound bodies by one rule, determines the radius at which a body's boost ends, and treats the second source of the effect: the unboosted field of comoving mass at rest in the fabric across the cosmic web, alongside the dark mass of groups and clusters.
Building on the elastic spacetime model of Tenev and Horstemeyer [26], their 2019 study of the dark-matter effect [36], and the open-system formulation [25], the present derivation adds one new postulate: the Threshold Renewal postulate.
Section 2 reviews the open-system background and the fabric's composite architecture; §3 and §4 derive the boost law, its field theory, its kinetics, and its screens; §5 tests these predictions against galactic and sub-galactic observations; and §6 compares competing physical accounts and collects the open derivations and falsification criteria.

## 2. Open-system background and the separate-lattice architecture

### 2.1 Open-system growth, the de Sitter floor and gathered mass

In the Cosmic Fabric Model, three-dimensional space is a thin elastic solid, the fabric, curved within a four-dimensional hyperspace [26], and matter enters as inclusions whose induced strain encodes the spacetime metric.
Continuum solid mechanics recovers the spatial scalar curvature of General Relativity [26] and the linearized Schwarzschild metric outside a spherical body [37], reproducing gravitational redshift, light deflection, and Shapiro time delay.
Although a material medium possesses a rest frame, the fabric's constitutive postulates conceal that frame kinematically from internal rods, clocks, and light rays, yielding Lorentz transformations between inertial observers [38].
From the 2019 study of the dark-matter effect [36], we retain solely the lapse and geodesic equations and the covariant form of the inclusion postulate.

Tenev et al. [25] formulate the fabric as an open thermodynamic system immersed in a four-dimensional precursor fluid, solidifying continuously across its two faces so that material exchange reaches every point of three-dimensional space.
Keeping the fourth dimension dynamically hidden requires the fabric's bending energy to depend purely on intrinsic curvature, forcing its longitudinal P-wave modulus to vanish, $`M_{\text{P}} = 0`$ [25, Secs. 2.1 and 2.2].
Such a medium supports no longitudinal wave and has a negative bulk modulus, $`K_0 = -\tfrac43\mu_0`$, where $`\mu_0`$ is the shear modulus.
A closed solid with $`K_0 < 0`$ would be mechanically unstable because a uniform volume change lowers its elastic energy, whereas an open solid continually accreted from a fluid converts that static instability into steady volumetric growth.
Departures from its steady residual strain are argued to self-correct dynamically (while a formal proof remains future work), and grown volume relaxes at the derived rate $`1/\tau_c`$, the inverse of the configurational memory time $`\tau_c`$ [25, Sec. 6.2].

Regardless of the matter content within the fabric, the constants of the growth interface set a floor to its fractional volumetric growth rate at $`3H_{\rm dS} = \lvert K_0\rvert\ \varepsilon_e^\ast/\zeta`$, which we call the floor relation.
Here $`\varepsilon_e^\ast`$ is the constitutive set point (the steady residual dilation maintained without matter, written $`\varepsilon_{\text{res}}^\ast`$ in [25]), and $`\zeta`$ is the effective bulk viscosity emerging from an assumed linear two-way interfacial exchange law [25, Sec. 3.1].
At the de Sitter rate of §3.2, the characteristic acceleration $`cH_{\rm dS}`$ equals $`5.4\times10^{-10}\ \mathrm{m\ s^{-2}}`$ for $`H_0 = 67.4`$ km/s/Mpc and $`5.9\times10^{-10}\ \mathrm{m\ s^{-2}}`$ for $`H_0 = 73`$ km/s/Mpc, landing on the order of Milgrom's galactic scale.
Nothing in the open-system model sets the gross two-way exchange rate, which cancels out of the steady boost state in §3.1 and enters elsewhere solely through $`\zeta`$ and the time-dependent kinetics of §4.1.
Matter of mean cosmic density $`\bar\rho`$ (including the dark sessile mass defined below) raises the expansion rate $`H`$ above the floor through the Friedmann constraint:

$$H^2 = H_{\rm dS}^2 + \frac{8\pi G}{3}\ \bar\rho \quad (1)$$

with the tiny spatial-curvature term of the closed hypershell, the working geometry of [25], neglected.
Equation (1) matches the flat-space Friedmann equation of standard cosmology with the constitutive floor $`H_{\rm dS}^2`$ taking the place of a cosmological constant; accordingly, we take $`\Omega_\Lambda = H_{\rm dS}^2/H_0^2`$ as the floor's share of the squared present rate rather than as a dark-energy fluid density.
While interfacial kinetics derive the floor rate mechanically, identifying $`H_{\rm dS}^2`$ with the Friedmann constraint's constant term and specifying the constraint's kinetic energy belong to the Background Datum postulate [25, Secs. 3.3 and 5.2].

The Background Datum postulate of Tenev et al. [25] designates the fabric's homogeneous expanding configuration in hyperspace as the dynamical datum of the theory: the reference state relative to which gravitating deviations are defined.
This datum has energy without momentum density and encounters zero resistance to motion along its hyperspace normal.
Because inertia and gravity both emerge internally within the fabric [25, Sec. 3.2], momentum, heat, and gravitating energy attach exclusively to deviations moving within the fabric rather than to the datum itself.
Three provisions of this postulate enter our derivation (naming the first two for convenience):

1. *The trajectory clause* denies inertia to the fabric's bulk placement and bends, ensuring that matter cannot couple inertially to the fabric's bulk motion, a specification selected observationally by precision planetary ephemerides [25, Sec. 9.3; 39].
2. *The athermal clause* (the postulate's Configurational Thermodynamics corollary) establishes that the precursor, the growth interface, and bulk hyperspace motion involve no temperature, heat, or thermal bath.
Consequently, both the strain contrast guiding renewal and the agitation driving roughening (renewal events laying material out of alignment) involve configurational quantities alone.
3. *The Datum Energy corollary* establishes that energy deposited into the datum by growth generates zero spacetime curvature.

Neither static geometry nor the local kinematics of uniform expansion can generate the radially growing excess of flat galactic rotation curves.
Gravitational lensing rules out the Inherent Structure Hypothesis of Tenev and Horstemeyer [36], which attributed galactic boosts to a static curvature of space around galaxies that matter does not cause.
At the order-unity strain required to flatten rotation curves, any static distortion of the spatial metric measurable by rulers deflects passing light rays by a radian or more, exceeding observed arcsecond galaxy deflections by about five orders of magnitude.
Global curvature of the closed hypershell produces only a fractional force correction of order $`\lvert\Omega_k\rvert\ (H_0 r/c)^2`$ at radius $`r`$, below $`10^{-7}`$ inside 1 Mpc even if $`\lvert\Omega_k\rvert = 1`$.
By the trajectory clause, the sole local dynamical signature of uniform expansion is the de Sitter tidal term, $`g(r) = -Gm(r)/r^2 + H_{\rm dS}^2\ r`$.
We therefore look for the galactic anomaly's origin not in static geometry, but in the active process of expansion: interfacial renewal.

Beyond individual galaxies, the dark-matter effect appears instead as the Newtonian field of a gravitating mass arranged across the pattern of cosmic structure, rather than as a boost set by the local field.
We therefore distinguish two states of mass by their relation to the fabric's material.
Sessile mass is at rest in the fabric's material and thins as the fabric grows.
It moves with the expansion, as comoving matter does, and comprises two parts: ordinary matter and a larger dark part, the *dark sessile mass*.
The cosmic proportion is the proportion of ordinary matter to dark sessile mass with which the fabric was formed.
It is one ratio throughout the fabric, and ordinary matter standing in that proportion is sessile.
Gathered mass is the part of the mass at a place in excess of the cosmic proportion, and it holds together while the fabric grows through it.
A body is a concentration of matter that exceeds the cosmic proportion and holds together against the fabric's growth.
Bodies range from planetary systems and star clusters to galaxies and small galaxy groups below the $`10^{13}\ M_\odot`$ mass threshold, and a galaxy formed by gravitational infall gathered its excess by sweeping inward through the fabric's material.
Within the stars and gas of a body, gathered mass accounts for essentially all local mass because comoving sessile mass there is negligible.
Each state of mass supplies one source of the dark-matter effect, while above the mass threshold groups and clusters hold a further component of open nature.

Dark sessile mass must remain uniform across galactic scales, because any clumping inside a galaxy would inject a field untraced by visible baryons, which the tight scatter of rotation curves constrains [3].
Together with the component above the mass threshold, dark sessile mass accounts for 0.26 of the critical density, the cold-matter fraction of the Planck 2018 fit [40], entering Eq. (1) alongside 0.0014 from neutrinos.
Combined with comoving ordinary matter in the cosmic proportion, total sessile mass has a mean cosmic density near $`2.7\times10^{-27}\ \mathrm{kg\ m^{-3}}`$, amounting inside Neptune's orbit to roughly $`10^{12}`$ kg, or $`5\times10^{-19}`$ of a solar mass.
Across the universe as a whole the order reverses, since dark sessile mass (with that component) holds roughly five times the 0.049 critical-density share of all ordinary matter [40], of which gathered mass is only a fraction.
Because the boost law's source is purely gathered mass (the stars and gas of bodies), none of this paper's conclusions depends on the microscopic nature of dark sessile mass, which enters here solely through $`\bar\rho`$ in Eq. (1) and is examined in Paper II.

### 2.2 The requirements on the microstructure and the separate-lattice architecture

Our derivation rests on three macroscopic requirements on the fabric's composite material (leaving a first-principles theory of the microstructure to future work).
Because the medium must simultaneously support transverse shear at the causal bound $`c`$, store excess packing volume that rulers and clocks do not register directly, and propagate light along paths undisturbed by local renewal folds, one composite material requires three functional sectors:

1. *A shear-bearing sector* carrying the entire macroscopic shear load.
Its shear modulus $`\mu_0`$ equals its rest energy density $`u_0`$ both at the datum [25] and in every state differing solely in the second sector's packing, ensuring transverse wave propagation at speed $`c`$.
No configuration of this sector is denser than its uniform saturated state.
2. *A sector of discrete units* whose densest state is the *template*, the aligned arrangement in which neighboring units share a common orientation.
Misaligned units occupy a larger natural volume whose excess, the *free volume*, displaces no coordinate point of the fabric, so rulers and clocks do not register it directly.
Its packing has zero stiffness against macroscopic strain or shear, and all configurational energy of its misaligned units and domain walls is datum energy.
3. *A sector untouched by renewal*, along whose links light and gravitational waves propagate and whose charged faults constitute ordinary matter.
Its link spacing spans several template units, bridging straight across folds laid into the template by roughening rather than following them.
Uniform cosmic growth adds to this network through a bulk process distinct from the two-way renewal exchange, so steady renewal around a static field adds nothing to it.

Two essential properties follow directly from these requirements.
From the maximum-density conditions of the first two sectors follows the positive, loose-packing sign of roughening in §3.1.
And because the second sector's configurational energy is datum energy, a standing halo of trapped free volume generates zero gravitational field of its own under the Datum Energy corollary, modifying solely how matter's field conducts through the medium.
Placing configurational energy in the datum requires the units' natural volume to have zero static coupling to shear-continuum strain, so that a fresh roughening strains the continuum only transiently via the exterior Eshelby misfit evaluated in §4.2.
Without static coupling, standing path stretch has zero self-gravity, a condition any microstructural realization must satisfy; by estimate, rotation-curve tightness bounds any residual halo self-gravity below a few percent of the boosted field, a bound awaiting exact calculation.

Elasticity independently compels this composite form by an argument just short of a theorem.
A network of discrete bonds or struts in void cannot saturate the causal shear bound $`\mu_0 = u_0`$ [25, 41]: non-affine relaxation keeps any discrete network below its affine bound, and because isotropic tension performs zero work against volume-preserving shear, a homogenized network of tension elements reaches a shear modulus of only $`u_0/10`$ when isotropic and roughly $`u_0/4`$ when optimally oriented.
Furthermore, folds laid directly into the wave-carrying lattice would deflect light rays through order-unity angles, requiring an unrenewed wave sector.
Our *separate-lattice architecture* satisfies all three requirements through three concrete components: the *shear continuum*, the *orientational sector* (holding the aligned template and its packing errors), and the *lattice of cells* on whose links light travels (Figure 2).
Their material counterparts, behaviors that the laboratory measures, are the matrix of a composite [42], grain boundaries between misoriented crystals of a polycrystal [43], and emergent photons on the links of a frustrated spin-liquid magnet [44].
Although no single laboratory solid unites all three, we name the sectors after this example realization while relying mathematically solely on the three stated requirements.

![A cross-section of one example arrangement of the fabric's three sectors](https://figures.tgtenev.com/tenev2026-dark-matter-effect-i/zenodo-v3/architecture-example.svg)

**Figure 2.** An example arrangement of the separate-lattice architecture: the shear continuum bearing the shear load, the orientational sector of discrete units, and the lattice of cells along whose links light travels.
Ticks mark the orientations of the template's units, uniform where aligned and mixed within a roughened patch bounded by walls across which neighboring units disagree.
Links of the amorphous lattice of cells span several units and cross the patch without bending, and a charged fault of that lattice is a particle of ordinary matter.
The shapes are illustrative.

## 3. The threshold-renewal boost law and its field theory

Consider a region of the fabric surrounding a galaxy.
Interfacial renewal re-lays its domains continually, and each event either restores the aligned template packing of its layer or leaves that layer looser by a discrete free volume.
A strong gravitational field guides most events into alignment, whereas a weak field allows trapped free volume to accumulate.
Accumulated free volume lengthens the folded material path along the field; a potential flux forced to cross more material path per unit physical distance develops a steeper spatial gradient, which orbiting stars register as extra enclosed mass.
Because that steepened total field in turn governs the guided fraction of renewal events, the medium settles rapidly into a local steady state.
The galactic boost law is that steady state.

Two constitutive scales of the open-system model [25] govern this steady state: the de Sitter floor $`H_{\rm dS}`$ and the configurational memory time $`\tau_c = \zeta/\lvert K_0\rvert`$ (written $`\tau_\zeta`$ in [25]).
By the floor relation of §2.1, $`\tau_c = \varepsilon_e^\ast/(3H_{\rm dS})`$, so the memory time and the interfacial set point $`\varepsilon_e^\ast`$ represent a single constitutive degree of freedom.
Three physical statements about renewal around a bound body determine the law, developed in turn across the subsections below:

1. *Field-guided alignment.* A body's gravitational field guides local renewal: each event aligns with probability $`1 - e^{-x_s}`$, where $`x_s = g/(cH_{\rm dS})`$ is the total field of gathered mass in units of the de Sitter acceleration (at the unit counting factor $`\kappa = 1`$ identified in §3.1).
2. *Layer-wise reset versus excess storage.* A guided event *smooths*, re-laying its domain in alignment and erasing its stored excess, whereas an unguided event *roughens*, adding a discrete free volume $`\delta_{\text{fv}}`$ to that domain.
Identified as a transverse layer in §3.1, each domain holds an excess equal to $`\delta_{\text{fv}}`$ times the number of roughening events since its last smoothing.
3. *Reduced series conductivity along folded path.* Stored excess folds along the field without displacing fabric coordinates, remaining invisible to rulers and clocks while lowering static field conductivity along the stack of layers, so a given mass maintains a steeper potential gradient and produces an acceleration boost equal to one plus the mean layer excess.

Because the total field guiding renewal is the very field boosted by the stored excess, Statements 1–3 form a closed feedback loop (Figure 3) whose unique steady state is the boost law, $`\nu = 1 + \delta_{\text{fv}}/(e^{x_s} - 1)`$.

![A loop of four boxes, the total field, guidance, the store of excess and the readout, fed by the baryons, the expansion and the free volume, with orbits responding to the total field](https://figures.tgtenev.com/tenev2026-dark-matter-effect-i/zenodo-v3/renewal-process-tc.svg)

**Figure 3.** The renewal around a body as a loop of the three statements of §3, numbered as on the boxes, with its inputs and its output.
The field of the gathered mass, $`g`$, sets the drive, $`x_s = g/(cH_{\rm dS})`$, in units that the expansion sets.
The drive sets the guided share, $`\phi`$, of Eq. (4), which with the free volume sets the mean excess of the layers, $`\delta_{\text{fv}}(1 - \phi)/\phi`$, by Eq. (5).
The stretch, $`\bar\ell'`$, equals one plus the mean excess and lowers the conductivity along the field to $`1/\bar\ell'`$, Eq. (6), so the baryons' field, $`g_N`$, is boosted by $`\nu = \bar\ell'`$.
The boost law of Eq. (8) is the loop's steady state, and orbits respond to the total field.

Statements 1 and 2 constitute our one new postulate, the Threshold Renewal postulate.
Statement 3 rests on constitutive identifications combined with three inherited postulates of the elastic Cosmic Fabric Model: the Background Datum postulate of Tenev et al. [25] and the inclusion and lapse postulates of Tenev and Horstemeyer [26].
Their further postulate, that space is a thin elastic solid, this series takes as the model itself.
Across §3 and §4, twelve constitutive identifications (ten in §3 and two in §4, synthesized in §6.1) link unresolved microstructural responses of the fabric to established laboratory behaviors of ordinary solids, their material counterparts, which give each identification its physical meaning and our ground for adopting it.
No identification is derived, since the laboratory measures the material counterpart rather than the fabric.
Just as continuum mechanics specifies constitutive laws above an atomic lattice, each identification defines an element of the model in the fabric's own configurational variables under the athermal clause.
Following the statics of loaded structures, §3.1–§3.4 determine the steady-state balance and field equations first, and §4.1 then derives the relaxation kinetics returning a disturbed region to the steady state.

### 3.1 Guidance by a drawn threshold and the store of excess

With no heat bath to consult, a renewal event must determine solely from the surrounding strain field whether to restore template alignment.
It senses the strain imposed by gathered mass, which for every source in this paper is the actual strain $`\varepsilon`$ measured by rulers and clocks.
We assume that comoving sessile mass stays out of the drive: because the fabric formed holding matter in the cosmic proportion, only departures from that proportion strain its material.
Within an individual galaxy sessile mass is uniform, so this exclusion alters none of this paper's numerical results (nor can galactic rotation curves, which trace a galaxy's own stars and gas, test whether sessile mass inside a stretched region, such as diffuse gas at rest in the fabric, stays unboosted).
Paper II [32] grounds the same exclusion in an explicit identification when treating non-uniform sessile structure beyond bound bodies, and builds that treatment on it.

Why does a static gravitational strain persist to guide renewal in an open medium that continually relaxes elastic stress?
Beside the actual strain $`\varepsilon`$ stands the neutral strain $`\varepsilon_n`$, that of the stress-free natural configuration of Tenev et al. [25], in which the exchange deposits new material, and net interfacial accretion is driven solely by their difference, the elastic strain $`\varepsilon_e = \varepsilon - \varepsilon_n`$.
Around a static mass, the inclusion holds the actual strain $`\varepsilon`$ fixed while preferential accretion where actual volume exceeds natural volume brings $`\varepsilon_n`$ up to match it [25, Sec. 6.1].
Imposed elastic stress therefore relaxes at the rate $`1/\tau_c`$ like the tension of a bolt held at fixed length, rather than creeping continually under gravitational load as Izabel [45] interprets MOND.
Yet the spatial gradient of the actual strain remains fixed at $`\lvert\nabla\varepsilon\rvert = g/c^2`$ (§3.2), standing in place to guide ongoing renewal events.

Over what distance does a single renewal event sample this standing gradient?
We identify the catchment length with the telegraph length $`\ell_c = c\ \tau_c`$, the distance traveled by a signal at speed $`c`$, taken as the speed of transverse waves in the shear continuum, during one matter-independent memory time $`\tau_c`$.
Its material counterpart is anelastic relaxation, a strain memory decaying over a characteristic relaxation time [46]: fed at speed $`c`$, a local sensor with memory time $`\tau_c`$ integrates strain signals arriving from within a radius $`c\ \tau_c`$ (leaving the specific microscopic signal mediator, an open problem, to an event-level model that several mechanisms could realize).

By convention, the sensed strain contrast is the change in $`\varepsilon`$ across a window one catchment length long centered on the event and aligned with the gradient, $`\Delta\varepsilon_{\ell_c} = \lvert\nabla\varepsilon\rvert\ \ell_c`$, with $`\lvert\nabla\varepsilon\rvert`$ averaged along that window.
In an inverse-square field at radius $`r`$, the window average differs from the local gradient by a fraction $`(\ell_c/r)^2/4`$, under one percent beyond 1 kpc for any catchment length up to 200 pc.
Measuring this contrast in units of the per-axis share of the set point, $`\varepsilon_e^\ast/3`$, defines the dimensionless drive $`x_s`$, and substituting $`\tau_c = \varepsilon_e^\ast/(3H_{\rm dS})`$ yields an exact cancellation:

$$x_s = \frac{\Delta\varepsilon_{\ell_c}}{\varepsilon_e^\ast/3} = \frac{\lvert\nabla\varepsilon\rvert\ c\ \varepsilon_e^\ast/(3H_{\rm dS})}{\varepsilon_e^\ast/3} = \frac{c\ \lvert\nabla\varepsilon\rvert}{H_{\rm dS}} \quad (2)$$

Every constant of the growth interface cancels out through the set point $`\varepsilon_e^\ast`$, leaving solely the de Sitter expansion floor $`H_{\rm dS}`$.
Because $`c^2\lvert\nabla\varepsilon\rvert = g`$, the drive is simply $`x_s = g/(cH_{\rm dS})`$: any characteristic field singled out by renewal, such as the scale of the boost law, automatically equals $`cH_{\rm dS}`$ times a pure number.
An event is guided into alignment whenever $`\Delta\varepsilon_{\ell_c}`$ exceeds its threshold $`\theta`$, a strain drawn independently from the exponential distribution

$$p(\theta) = \frac{1}{\bar\theta}\ e^{-\theta/\bar\theta}, \qquad \bar\theta = \frac{\varepsilon_e^\ast}{3\kappa} \quad (3)$$

where $`\bar\theta`$ is the mean threshold and the counting factor $`\kappa`$ is the ratio of the per-axis set point $`\varepsilon_e^\ast/3`$ to $`\bar\theta`$.

We adopt by constitutive identification that the mean threshold equals the per-axis share of the matter-free constitutive set point, setting $`\kappa = 1`$, rather than tracking the larger instantaneous residual strain $`\varepsilon_e^\ast H/H_{\rm dS}`$ present when matter elevates $`H`$ above $`H_{\rm dS}`$.
The mean threshold thus has the strain scale of the background renewal, which the homogeneous fabric undergoes without a field.
Its material counterpart is an intrinsic transformation constant of the medium, as in the athermal martensitic transformation of steels [47], with $`\bar\theta`$ playing the normalizing role that thermal energy plays in crystal-growth supersaturation $`\Delta\mu/(k_B T)`$.
Geometrically, $`\kappa = 1`$ compares one axis over one memory time against one axis over one memory time.
By the floor relation, $`\varepsilon_e^\ast/3 = H_{\rm dS}\tau_c`$ is the strain added by the expansion floor along one axis in one memory time, while $`\Delta\varepsilon_{\ell_c}`$ is the strain spanned by the field along one radial axis across one telegraph length (since outside a spherical body the fabric's bend places the entire volumetric lapse strain $`\varepsilon`$ onto the radial coordinate [37]).
Introducing an unrelated threshold scale would add a free parameter and break the set-point cancellation, so $`\kappa`$ is restricted to the discrete values permitted by comparison geometry.
Setting $`\bar\theta`$ to the full three-axis dilation $`\varepsilon_e^\ast`$ against a single radial field axis gives $`\kappa = 1/3`$, whereas extending the sampling window one catchment length to each side of the event doubles the contrast to give an effective $`\kappa = 2`$ (or $`2/3`$ with the three-axis set point).
From that four-value geometric menu, $`\kappa = 1`$ matches both the axis count and the memory time on each side of the comparison.

The guided share $`\phi`$ is the probability that an event's drawn threshold falls below the local contrast:

$$\phi = \int_0^{\Delta\varepsilon_{\ell_c}} p(\theta)\ d\theta = 1 - e^{-\kappa x_s} \quad (4)$$

Because every event draws $`\theta`$ independently, $`\phi`$ is also the instantaneous fraction of renewal events in a local region that smooth, with no dependence on gross rate or elapsed time; in zero field, every event roughens isotropically at the reservoir-set rate of the background renewal, whose excess is uniform.
An exponential threshold distribution arises generically whenever alignment is triggered by the first among many independent micro-triggers distributed randomly along the strain axis with mean spacing $`\bar\theta`$: the count of triggers below $`\Delta\varepsilon_{\ell_c}`$ is then Poisson-distributed with mean $`\kappa x_s`$, Eq. (4) is the probability that at least one trigger fires, and the strain of the first trigger obeys Eq. (3).
Many microscopic trigger processes share this Poisson waiting law, the unique memoryless continuous distribution and the maximum-entropy law for a positive threshold of fixed mean (with material precedents reviewed in §6.1).
The threshold law therefore commits to no single microscopic realization.
With no heat bath, the mechanical agitation that each loosely laid event delivers to its neighbors drives the rates, and the self-noise closure of §4.2 requires that agitation to sustain the exchange.
Deriving the threshold distribution, its mean, and the signal mediator belongs to the future microscopic model of a renewal event, which further requirements on the microstructure will narrow among its possible realizations.

We call the region re-laid in a single event a *renewal domain*.
A smoothing event lays its domain in template alignment and removes all stored excess; a roughening event lays it unaligned, adding a free volume $`\delta_{\text{fv}} > 0`$ that is a fraction of a unit's natural volume (guaranteed loose by the maximum-density requirements of §2.2).
Alongside the postulate, we adopt *sector selectivity* by identification after continuum damage mechanics, where micro-damage degrades specific material responses while leaving others intact [48]: renewal re-lays solely the orientational sector, exempting the shear continuum and the lattice of cells that holds matter, light and gravitational waves.
We likewise identify a renewal domain as a *layer* oriented transverse to the local field (and, by the identification of §3.3, transverse to the transmitted flux where flux and gradient differ in direction), renewing as a coherent unit and storing its excess strictly along its layer normal.
Its material counterparts are martensite plates formed in single rapid events [49], stress-aligned precipitate rafts in nickel superalloys [50], and layered intercalation crystals swelling exclusively along their stacking axis [51, 52].

Denote arc length measured along the orientational sector, folds included, as the *material path*.
Each roughening adds $`\delta_{\text{fv}}`$ along the layer normal, and the excess accumulates across successive re-layings, as required by the large boosts of galactic outskirts, so a layer roughened $`k`$ times since its last smoothing holds $`1 + k\delta_{\text{fv}}`$ of material path per unit thickness.
Averaged over a volume one catchment length across, the material path per unit physical distance along the field defines the radial eigenstretch $`\bar\ell'`$ (or simply the *stretch*), equal to one plus the mean excess of the layers within that volume.

In steady state, the roughening count $`k`$ since a layer's last smoothing follows a geometric distribution, and free-volume creation by the unguided share $`1 - \phi`$ balances excess removal by the guided share $`\phi`$:

$$\begin{gathered} P(k) = \phi\ (1 - \phi)^k, \qquad \langle k\rangle = \frac{1 - \phi}{\phi} \\
(1 - \phi)\ \delta_{\text{fv}} = \phi\ (\bar\ell' - 1) \quad\Longrightarrow\quad \bar\ell' - 1 = \delta_{\text{fv}}\ \frac{\mathcal{U}}{\mathcal{G}}, \qquad \frac{\mathcal{G}}{\mathcal{U}} = \frac{\phi}{1 - \phi} = e^{\kappa x_s} - 1 \end{gathered} \quad (5)$$

Here $`\mathcal{G}`$ and $`\mathcal{U}`$ are the smoothing and roughening rates per domain, and only their ratio enters while their reservoir-set sum $`\Gamma = \mathcal{G} + \mathcal{U}`$ cancels out, so the steady state requires no internal clock.
Equation (5) assumes that prior smoothing has established layer planes, as holds throughout any guided halo (as $`x_s \to 0`$ the mean excess grows without bound, an outer limit of the boost law treated in Paper II).
Because trapped free volume is stress-free natural volume of the orientational sector, whereas net interfacial flux responds exclusively to elastic strain and relaxes it at rate $`1/\tau_c`$ [25], stored excess changes only at renewal events.
A region that holds the steady state keeps it, and at any fixed drive this linear balance admits a unique steady state.
The store is motivated by structural glasses [53] and void-swelling metals under irradiation [54], where disordering events trap excess volume that persists until an ordering reset, such as annealing, removes it.
Figure 4 depicts this steady layer architecture around a galaxy's baryons.

![Layers of the material laid across the field around a body, thin where just smoothed and drawn thicker where roughening has added excess, above strips that give the guided share and the mean excess along a line through the body](https://figures.tgtenev.com/tenev2026-dark-matter-effect-i/zenodo-v3/renewal-layers-tc.svg)

**Figure 4.** The steady state of the renewal around a galaxy's baryons, from Eq. (5) at a free volume of 0.19, with their field taken as that of a point mass.
Each stroke is a layer laid across the field, blue where just smoothed and vermilion where roughened since, drawn thicker the more excess it holds.
The thickness stands for material path folded below the spacing of the cells, which displaces no point of the fabric, so rulers and light register no bumps.
Clocks and bodies in free fall register none either, since the stretch acts on the field only through its mean over a volume one catchment length across, which holds thousands of layers.
The dashed ring marks the crossover radius $`r_0`$, where the total field equals the scale $`a_0`$ of §3.2, at 0.5 to 17 kpc for $`10^8`$ to $`10^{11}`$ solar masses of baryons.
In the strips below, along the horizontal line through the body, the guided share falls outward to 0.16 at $`r_0`$, where the mean excess reaches one.
The pattern shows one instant, and the layers are drawn far larger than their true size.

### 3.2 The conductivity of the folded layers, the law and its acceleration scale

Folded excess alters gravity purely through how the medium conducts static metric potentials, and path counting across the laminate determines that conduction.
We adopt the *incoherence premise* by identification: lacking a supra-threshold contrast to align units, each roughening event misaligns individual units of its layer randomly and independently.
Its material counterpart is an untextured polycrystal, whose randomly oriented grains expand without coherent directional distortion [42, 43].
Random unit tilts sum to zero coherent displacement and leave net geometric strain quadratic in local slope, preventing roughening from buckling the lattice of cells.
We call this excess path folded within the orientational sector below the cell spacing *crimp*: a stress-free, displacement-free eigenstrain of the material path in the sense of Mura [55], since its sector has no stiffness.

Physical rulers and clocks, built from matter faults on the lattice of cells, measure distances between lattice points rather than arc lengths along the folded orientational path.
Around a spherical body where crimp folds radially, a shell of ruler radius $`r`$ retains its area $`4\pi r^2`$, while a radial interval $`\Delta r`$ encloses $`\bar\ell'\Delta r`$ of material path.
Thus every spatial coordinate in our equations is true ruler distance, and $`\bar\ell'`$ enters solely through the conductivity tensor derived next.

Under the inclusion postulate of Tenev and Horstemeyer [26], matter density $`\rho`$ prescribes volumetric strain $`\varepsilon`$, and under their lapse postulate clocks run at $`d\tau/dt = (1 + \varepsilon)^{-1}`$, giving in unfolded space $`\nabla^2\varepsilon = -4\pi G\rho/c^2`$ and the Newtonian potential $`\Phi_N = -c^2\varepsilon`$.
In the open-system hyperplate, the static field of a single body is a transverse bend whose volumetric strain sets the clock lapse [25, Sec. 3.2].
Slow orbits respond to the lapse potential $`\Phi = -c^2\varepsilon`$, whereas light responds equally to $`\Phi`$ and to the spatial curvature potential $`\Psi`$ of the linearized spatial metric $`(1 - 2\Psi/c^2)\ \delta_{ij}`$.
At linear order in unfolded space, both obey identical Gauss laws: the inclusion postulate $`\nabla^2\Phi = 4\pi G\rho`$ and the Hamiltonian constraint $`\nabla^2\Psi = 4\pi G\rho`$.

By constitutive identification, modeled on local misfit transmission across an elastic matrix [55], both static potentials $`\Phi`$ and $`\Psi`$ of gathered mass are transmitted through one local material transmission law with unit specific conductivity along unfolded path.
Folded layers alter conductivity in opposite directions along and across the unit layer normal $`\hat n`$:
* Flux parallel to $`\hat n`$ must traverse $`\bar\ell'`$ of folded material path per unit ruler distance in series, like electrical current crossing series resistors, so the axial conductivity falls to the harmonic mean $`1/\bar\ell'`$.
* Flux perpendicular to $`\hat n`$ traverses unit path length across $`\bar\ell'`$ of parallel material cross-section, so the transverse conductivity rises to the arithmetic mean $`\bar\ell'`$.

These harmonic and arithmetic laminate means are the two Wiener bounds of composite theory that Milton [42] reviews, placing both metric potentials under the uniaxial conductivity equation:

$$\partial_i\big(C^{ij}\ \partial_j\Phi\big) = \partial_i\big(C^{ij}\ \partial_j\Psi\big) = 4\pi G\hat\rho, \qquad C^{ij} = \bar\ell'^{-1}\ \hat n^i\hat n^j + \bar\ell'\ \big(\delta^{ij} - \hat n^i\hat n^j\big) \quad (6)$$

where $`\hat\rho`$ is the gathered mass per unit ruler volume measured by photometry.
In this *conductivity interpretation*, whose material counterpart is the laminate, folded path reweights the differential operator while leaving matter sources and measuring rods untouched (and while Eq. (6) takes the form of steady conduction, no heat or charge flows).

We further identify the field-stretch coupling as *scale-selective*: the tensor $`C^{ij}`$ acts on the potential field averaged over a volume one catchment length across, $`\ell_c^3`$, via the volume-averaged stretch $`\bar\ell'`$, whereas field structure below the catchment length couples to bare Newtonian stiffness.
The feedback loop of Figure 3 thus shares a single spatial resolution $`\ell_c`$ in both directions, since the renewal senses the field only over a catchment length and so sets the stretch only as a mean over such a volume.
The coupling's material counterparts are nanocrystalline ferromagnets, where grains finer than the magnetic exchange length act on magnetization solely through their volume-averaged anisotropy [56], and the anomalous skin effect in pure metals, where current follows the electric field averaged over one mean free path [57, 58].
Splitting gravitational field energy into a soft AQUAL functional on the $`\ell_c`$-averaged field plus bare Newtonian stiffness on sub-$`\ell_c`$ residuals preserves the translational invariance that global momentum conservation requires (writing out the explicit nonlocal operator remains future formal work).
On the stretched material-path metric, the covariant inclusion postulate of Tenev and Horstemeyer [36] yields the $`\Phi`$ equation of Eq. (6) identically (Appendix A.1); because the open-system model [25, Sec. 3.2] derives the Poisson source from bending only outside a single sphere, applying Eq. (6) to combined sources, such as a galaxy's stars and gas, rests on the inclusion postulate alone.

In spherical symmetry ($`\hat n = \hat r`$), Gauss's law over a shell of radius $`r`$ enclosing mass $`M`$ reduces Eq. (6) immediately to a local *readout*:

$$\begin{gathered} 4\pi r^2\ \bar\ell'^{-1}\ \Phi' = 4\pi G M \\
\therefore\quad \Phi' = \frac{G M\ \bar\ell'}{r^2} = \bar\ell'\ g_N, \qquad v^2 = r\ \Phi' = \frac{G M\ \bar\ell'}{r} \end{gathered} \quad (7)$$

exact within the weak-field regime.
Because enclosed mass sets the radial flux $`\bar\ell'^{-1}\Phi'`$ rather than the gradient $`\Phi'`$, the stretch equals the gravitational boost $`\nu \equiv g/g_N = 1/\mu`$, where $`\mu`$ is MOND's interpolation function.
For any spherical metric $`ds^2 = -(1 + 2\Phi/c^2)\ c^2dt^2 + B\ dr^2 + r^2 d\Omega^2`$, the radial geodesic equation for circular orbits [36] cancels the common factor $`1/B`$ between the clock-lapse and centripetal terms, setting Doppler circular speeds at $`v^2 = r\ \Phi'`$ up to $`\mathcal{O}(\Phi/c^2)`$ whatever $`B`$.
A Newtonian observer therefore infers an unseen halo mass $`(\bar\ell' - 1)\ M`$, while rotation-curve radii measure true undistorted distances and the boost resides in the Doppler velocity alone.

Combining Eq. (5) and Eq. (7) determines the relation between total field $`g`$ and baryonic field $`g_N`$.
In MOND's units, define the dimensionless drive $`X \equiv g/a_0`$ by setting $`a_0`$ to the crossover field where steady excess equals unity and $`\nu(1) = 2`$ (matching MOND's simple function at $`X = 1`$).
Setting $`\bar\ell' - 1 = 1`$ at $`X = 1`$ in Eq. (5) gives $`\kappa x_s = \lambda X`$ with $`\lambda \equiv \ln(1+\delta_{\text{fv}})`$, defining the *guidance law* $`\mathcal{G}/\mathcal{U} = e^{\lambda X} - 1`$ (at crossover, the guided share is $`\delta_{\text{fv}}/(1+\delta_{\text{fv}}) \approx 0.16`$ at our illustrative evaluation value $`\delta_{\text{fv}} = 0.19`$).
Because $`\bar\ell' = \nu(X)`$ depends solely on the local drive $`X`$ independent of history, the boost takes the algebraic total-field form

$$\nu(X) = 1 + \frac{\delta_{\text{fv}}}{e^{\lambda X} - 1}, \qquad \mu(X) = \frac{e^{\lambda X} - 1}{e^{\lambda X} - 1 + \delta_{\text{fv}}} \quad (8)$$

defining a one-parameter interpolation family that reduces to MOND's simple function $`\nu(X) = 1 + 1/X`$ as $`\delta_{\text{fv}} \to 0`$, while the fitted value of about 0.19 adds exponential hardening at high acceleration.
Given the dimensionless baryonic field $`Y \equiv g_N/a_0`$, solving $`Y = X\mu(X)`$ determines $`X`$ uniquely because $`X\mu(X)`$ increases monotonically with $`X`$.

The exact deep-MOND exponent follows directly from threshold statistics at zero strain.
By two immediate corollaries of the postulate, renewal compares the strain contrast of all gathered mass against each event's threshold without telling one body's field from another's, and closes self-consistently on the *boosted* field $`X`$ rather than on a counterfactual bare baryonic field $`Y`$.
Because the threshold density $`p(\theta)`$ in Eq. (3) is finite at $`\theta = 0`$, the guidance law is linear at weak drives, $`\mathcal{G}/\mathcal{U} \approx \lambda X`$, yielding $`\nu - 1 \approx 1/(sX)`$ with dilute slope $`s \equiv \lambda/\delta_{\text{fv}}`$ ($`0.92`$ at $`\delta_{\text{fv}} = 0.19`$): an exponent of $`-1`$ in the native drive $`X`$.
Since radial-acceleration relations are plotted against the baryonic field, substituting $`X = Y\nu`$ deep in the weak-field regime ($`\nu \gg 1`$) turns $`\nu \approx 1/(sX)`$ into $`\nu^2 = 1/(sY)`$, giving

$$\nu = (sY)^{-1/2} \quad (Y \ll 1) \qquad\Longrightarrow\qquad g = \sqrt{a_0\ g_N/s} \quad (9)$$

recovering the exact $`-1/2`$ deep-MOND exponent and the slope-4 baryonic Tully–Fisher relation $`v^4 = (a_0/s)\ GM`$ (normalized by $`a_0/s`$, whereas crossover defines $`a_0`$).
Had the threshold density vanished at zero as $`p(\theta) \propto \theta^{m-1}`$, weak-field guidance would scale as $`X^m`$ and produce a deep exponent $`-m/(1+m)`$; the measured $`-1/2`$ exponent therefore encodes $`m = 1`$, a non-vanishing threshold density at zero load.

Near crossover Eq. (8) tracks MOND's simple function closely (matching it at $`X = 1`$), while at strong fields it hardens exponentially toward Newtonian gravity above an onset $`X_{\text{onset}} = \xi_\ast/\lambda`$ (defined by convention at the root $`\xi_\ast \approx 0.657`$ of $`e^{\xi_\ast} - 1 = \sqrt2\ \xi_\ast`$, where the guidance law reaches $`\sqrt2`$ times its linear extrapolation, giving $`X_{\text{onset}} = 3.78`$ at $`\delta_{\text{fv}} = 0.19`$).
Replacing the exponential law with a half-normal or uniform threshold distribution of equal mean shifts predicted fields by at most 0.017 or 0.035 dex, but displaces the crossover drive from 0.174 to 0.25 or 0.32 at $`\delta_{\text{fv}} = 0.19`$ and forfeits the clean logarithmic divisor below.

In physical units, equating $`\kappa x_s`$ to $`\lambda X`$ at $`X = 1`$ sets the crossover acceleration scale $`a_0`$ directly equal to the de Sitter floor's acceleration divided by a dimensionless divisor $`\mathcal{D}`$:

$$a_0 = \frac{cH_{\rm dS}}{\mathcal{D}}, \qquad \mathcal{D} = \frac{\kappa}{\ln(1+\delta_{\text{fv}})} \quad (10)$$

With $`x_s = g/(cH_{\rm dS})`$ from the telegraph length and $`\kappa = 1`$ from the one-axis set-point threshold (under the one-$`\ell_c`$ contrast convention), Eq. (10) becomes $`a_0 = cH_{\rm dS}\ln(1+\delta_{\text{fv}})`$, making the free volume $`\delta_{\text{fv}}`$ the sole material parameter added to the open-system model.
The free volume sets how far below the floor's acceleration the scale lies, as well as the dilute slope and the onset.

Two constitutive identifications thus anchor $`a_0`$ directly to the de Sitter floor.
Because the unknown interfacial set point cancels identically between the telegraph length and the one-axis mean threshold, Milgrom's galactic scale and the cosmic expansion floor emerge as two manifestations of a single material rate.
That cancellation accounts simultaneously for the coincidence $`a_0 \sim cH_0/2\pi`$, for the constancy of $`a_0`$ across cosmic time, and, through Eq. (1), for the $`a_0 \sim c^2\sqrt{\Lambda/3}`$ link highlighted by Famaey and McGaugh [9].
At the same time, Eq. (10) subjects this link to two concrete physical tests.
First, although Eq. (10) mathematically maps any ratio $`a_0/(cH_{\rm dS})`$ onto some free volume, the implied $`\delta_{\text{fv}}`$ must take a value physically natural to disordered solids.
SPARC rotation curves set $`\delta_{\text{fv}} \approx 0.19`$ through Eq. (11), beside the 0.20 excess volume of vitreous silica over quartz (§4.2), and freeing $`a_0`$ and $`\delta_{\text{fv}}`$ independently in the algebraic relation on SPARC's mass models confirms consistency with Eq. (11) within 0.9σ at 67.4 km/s/Mpc and 1.0σ at 73 km/s/Mpc (§5.1).
Second, $`a_0`$ must stay frozen in cosmic time rather than tracking the instantaneous residual strain as $`cH(z)/\mathcal{D}`$ (which would sit 21 percent higher today, a constant factor absorbed by $`\delta_{\text{fv}}`$ at $`z = 0`$, but evolve strongly with redshift, as §5.3 tests).

We evaluate $`\mathcal{D}`$ with $`H_{\rm dS} = \sqrt{\Omega_\Lambda}\ H_0`$ using $`\Omega_\Lambda = 0.6847`$ from Planck 2018 [40] ($`\sqrt{\Omega_\Lambda} = 0.8275`$, $`H_0 = 1.2085\ H_{\rm dS}`$), spanning $`H_0 = 67.4`$ km/s/Mpc [40] to $`73`$ km/s/Mpc on the local distance ladder [59].
Our primary fits impose the $`\kappa = 1`$ scale relation so that the boost law has a single fitted constant $`a_0`$, which sets the free volume, and the relation ties the cosmic expansion floor to galactic free volume:

$$\mathcal{D}\ \ln(1+\delta_{\text{fv}}) = 1, \qquad \mathcal{D} = cH_{\rm dS}/a_0 \quad (11)$$

Because $`a_0`$ is defined specifically by the crossover $`\mathcal{G} = \delta_{\text{fv}}\mathcal{U}`$ of Eq. (8), Eq. (11) applies strictly to scales fitted with Eq. (8) rather than with alternative interpolation functions.

### 3.3 The field equation beyond spherical symmetry and exact AQUAL

Substituting the steady-state stretch $`\bar\ell' = \nu(\lvert\nabla\Phi\rvert/a_0)`$ into Eq. (6) closes the three-dimensional static field equation above the catchment length, where the averaged field matches the local one:

$$\partial_i\big(C^{ij}\ \partial_j\Phi\big) = 4\pi G\hat\rho, \qquad \bar\ell' = \nu(\lvert\nabla\Phi\rvert/a_0) \quad (12)$$

Driven by the combined field of all gathered mass (which the growth interface cannot separate body by body), $`C^{ij}`$ amplifies static gradients passively without exerting self-force, and in spherical symmetry Eq. (12) reduces identically to the algebraic relation $`g = \bar\ell' g_N`$ with $`\bar\ell' = \nu(g/a_0)`$.
Continuum homogenization across many crimped layers yields $`C^{ij}`$, by the path count of §3.2, as the exact coarse-grained transmission tensor (Appendix A.1; discrete unit-level homogenization remains future work), reweighting only the static readout of both metric potentials while electromagnetic and gravitational waves cross the straight lattice of cells at speed $`c`$.

Each domain's local axis $`\hat n`$ is the normal of the layer laid by its most recent smoothing, and in the static treatment of §3.1 the layers lie across the field sensed over one catchment length.
Where stored layer normals and the potential gradient need not align, we adopt the *flux rule* by identification: each smoothing lays its fresh layer perpendicular to the transmitted gravitational flux $`C^{ij}\partial_j\Phi`$, whose divergence is set purely by enclosed local matter.
Its material counterpart is precipitate rafting in nickel superalloys, where coherent plates align under tension transverse to the stress axis [50].
In uniaxial laboratory loading stress and strain are coaxial, so the counterpart does not tell flux from gradient, whereas in any static aligned configuration here normal, gradient, and flux are collinear and flux and gradient rules yield identical static fields.

Wherever the layer normal aligns with the field gradient, flux runs purely along $`\hat n`$ and only the axial series conductivity $`1/\bar\ell' = \mu`$ acts.
Adopting *layer alignment*, an identification on the same superalloy counterpart, reduces Eq. (12) directly to the exact AQUAL field equation [19] with the model's derived interpolation function, coarse-grained at the catchment length:

$$\nabla\cdot\big[\mu(\lvert\nabla\Phi\rvert/a_0)\ \nabla\Phi\big] = 4\pi G\hat\rho \quad (13)$$

with the spatial curvature potential $`\Psi`$ obeying the identical equation via the shared local law.
Under the flux rule, the aligned state is an exponentially stable fixed point in a uniform axis background: one smoothing snaps $`\hat n`$ onto the radial flux and erases small angular perturbations (Appendix A.2).
Global stability against a rigid translation of an entire radial halo pattern remains open, since beyond roughly two source radii both field and flux bend along the displaced axes.

On the aligned state, the global linear and angular momentum conservation theorems of Bekenstein and Milgrom [19] hold (off alignment, a lagging history-dependent axis pattern around a moving source can exchange momentum with that source at a level awaiting formal bounding).
The nonlocal equation of the scale-selective coupling is stated only in words, so its well-posedness and explicit conservation laws remain to be written out.
Because the drive responds to total gathered gravity, AQUAL's external-field effect operates literally, and formulating the boost through a constitutive conductivity avoids the non-conservative pathologies of algebraic force laws.
Standard elliptic regularity guarantees existence and uniqueness for Eq. (12) wherever $`\bar\ell'`$ is positive and bounded (Appendix A.2), while a Newtonian observer reading $`\Phi`$ through the flat Poisson equation infers a phantom dark-matter density given by the divergence of the conductivity deficit, since the transmitted flux itself has no divergence in vacuum:

$$4\pi G\ \rho_{\text{phantom}} = \partial_i\big[(\delta^{ij} - C^{ij})\ \partial_j\Phi\big] \quad (14)$$

### 3.4 Optical equality in static and changing fields, and the fabric's rest frame

Because laminate path counting depends strictly on material path geometry rather than on which potential traverses it, subtracting the two equations in Eq. (6) gives $`\partial_i[C^{ij}\partial_j(\Psi - \Phi)] = 0`$.
Positive-definiteness of $`C^{ij}`$ with vanishing boundary conditions far from the body enforces $`\Psi = \Phi`$ uniquely across every static geometry and conductivity profile.
Thus folded stretch, entering through the flux as the bend of a mass does, deepens the spatial curvature potential $`\Psi`$ at $`\mathcal{O}(\Phi/c^2)`$ by the same amount as the clock lapse $`\Phi`$.
Slow orbits (responding to $`\Phi`$) and light rays (responding equally to $`\Phi`$ and $`\Psi`$ while maintaining local speed $`c`$ on the unrenewed lattice of cells) therefore measure equal dynamical masses, the *optical equality*, at linear order in static fields.
In areal coordinates, the linearized spherical metric reads

$$ds^2 = -(1 + 2\Phi_{\text{tot}}/c^2)\ c^2dt^2 + (1 + 2r\Phi_{\text{tot}}'/c^2)\ dr^2 + r^2 d\Omega^2 \quad (15)$$

with $`\Phi_{\text{tot}}`$ the boosted potential, placing the model in the metric modified-gravity class.
Photons deflect by the full dynamical mass through a single physical metric shared by matter and light rather than through auxiliary vector or scalar fields as in the tensor-vector-scalar theory (TeVeS) and related completions [17, 18] (whereas early conformal-scalar AQUAL extensions failed because null rays decouple from conformal rescalings [9]).

Four alternative geometric couplings fail against light:
1. *Physical ruler stretch:* Stretching ruler-measured radial distances by order unity to flatten rotation curves would deflect light rays by a radian or more (§2.1) while affecting slow orbits only at $`\mathcal{O}(v^2/c^2)`$, contradicting weak lensing around isolated galaxies, which extends the rotation-curve relation to larger radii [7, 8] so that light and stars meet boosts of the same size.
2. *Arc-length rather than flux counting:* Scaling deflection by folded path length rather than series flux resistance would inflate lensing masses to $`\nu^2`$ times the baryonic mass or stretch radial distances by factors of order unity.
3. *Lapse-only boosting:* Boosting $`\Phi`$ while leaving $`\Psi`$ Newtonian would halve anomalous light deflection, leaving lensing masses short of dynamical masses by 0.20 dex at $`g_{\text{bar}} = 10^{-11}\ \mathrm{m\ s^{-2}}`$ and 0.29 dex at $`10^{-13}\ \mathrm{m\ s^{-2}}`$ (corresponding in General Relativity to a vacuum radial stress without energy density, near $`\rho_{\text{phantom}} c^2`$ in the deep regime, whereas crimp has neither displacement nor stress).
4. *Pointwise metric substitution:* Inserting $`1 - 2\Phi_{\text{tot}}/c^2`$ directly into $`g_{rr}`$ would make light deflection by the logarithmic potential of a flat rotation curve depend unphysically on the arbitrary zero point of $`\Phi_{\text{tot}}`$.

Eliminating these alternatives leaves the conductivity interpretation and shared local law (which remain constitutive identifications rather than exhaustive uniqueness proofs).

In real galaxies, baryons move while the stored stretch trails behind over the short relaxation time of §4.1.
Because the elliptic constraints of General Relativity hold instantaneously on each spatial slice [25], applying Eq. (6) slice by slice to the instantaneous tensor $`C^{ij}(t, \mathbf{x})`$ preserves $`\Psi = \Phi`$ even as the store lags.
Differentiating the $`\Psi`$ constraint in time and invoking matter continuity, $`\partial_t\hat\rho + \partial_i J^i = 0`$, sets the longitudinal part of the momentum constraint automatically (Appendix A.3).
There the rate of change of transmitted flux, $`\partial_t(C^{ij}\partial_j\Psi)`$, balances $`-4\pi G`$ times the longitudinal matter momentum density, with $`\partial_t C^{ij}`$ sitting inside the time derivative just as a changing permittivity sits inside Maxwell's displacement current, so the phantom density of Eq. (14) tracks mass currents like a bound polarization current.
In a steadily rotating axisymmetric disk where $`\partial_t(C^{ij}\partial_j\Psi) = 0`$, frame dragging is governed instead by the transverse momentum constraint, which stays open alongside cosmological background terms and nonlinear orders.

Transverse bending into the fourth dimension supplies spatial scalar curvature, sufficing for the linearized spatial metric around a single spherical mass and a spherical boosted halo.
We attribute the remaining trace-free tensorial freedom of the spatial metric, including gravitational waves and nonspherical shears, to elastic shear of the lattice of cells, so each constraint departs from General Relativity solely through $`C^{ij}`$ in its operator with gathered mass as the sole source and zero extra wave modes.
At linear order lensing therefore follows the dynamics, as the weak-lensing radial-acceleration relation observed out to hundreds of kiloparsecs requires [7].
This requires unattenuated transfer of matter-prescribed strain across crimped layers, which holds by estimate wherever macroscopic strain is uniform across the folds, since it then scales folded paths and chords alike.

Precision wave experiments impose two strict symmetry conditions on the lattice of cells, stated here as requirements without microstructural derivation.
First, rotating-resonator experiments bound optical speed anisotropy below $`10^{-18}`$ [60]: because the shear continuum is a uniform condensate without lattice axes, and waves, rulers, and clocks decouple from the template grid, the lattice of cells must form a statistically isotropic amorphous network.
Nothing in the renewal enforces that isotropy, and the layer normal $`\hat n`$, the only macroscopic anisotropy, affects solely static potential conduction near masses.
Second, light and gravitational waves both travel on the lattice of cells and match $`c`$ only if the cells' stiffness and inertia keep their wave speeds in step with the shear continuum's [25, Sec. 3.2].
The binary neutron-star merger GW170817 bounds the fractional speed difference between gravitational waves and light to between $`-3\times10^{-15}`$ and $`+7\times10^{-16}`$ [61], requiring the ratio of the cells' stiffness to inertia to stay locked to $`c^2`$ regardless of orientational roughening.
This leaves open how zero-frequency waves of the lattice of cells match onto static orientational conductivity and how the lattice of cells transmits shear waves at $`c`$, since the shear continuum bears the whole shear load and a network in void cannot reach the causal bound.

Finally, because any material medium defines a rest frame, it must respect experimental bounds on preferred-frame effects.
The Lorentz transformations derived by Tenev and Horstemeyer [38] conceal the rest frame kinematically from rods, clocks, and light (taking optical isotropy [60], the Michelson–Morley null, as an input for rod contraction), and open-system accretion preserves that kinematic invariance [25, Sec. 8.1].
Whether post-Newtonian orbital dynamics around a moving body exposes the fabric's frame remains an open derivation [25, Sec. 10], and the parameterized post-Newtonian coefficients $`\alpha_1`$ and $`\alpha_2`$ measure such effects [62].
Lunar laser ranging bounds $`\lvert\alpha_1\rvert \lesssim 10^{-4}`$ [62], while binary and solitary pulsars bound the strong-field equivalents (95 percent confidence) to $`\hat\alpha_1 = -0.4^{+3.7}_{-3.1}\times10^{-5}`$ [63] and $`\lvert\hat\alpha_2\rvert < 1.6\times10^{-9}`$ [64] relative to the cosmic microwave background frame (through which the Solar System moves at 369 km/s [63]).
Because comoving sessile mass rests in the fabric's material, however, the material's local rest frame tracks the growing-mode large-scale flow of matter (Paper II), departing from the microwave-background frame at first order by a few hundred km/s on 100 Mpc scales.
Whether the model meets these bounds in either frame therefore stays open until the orbits around a moving body are derived.
Because screening removes renewal boosts below the catchment length $`\ell_c`$, renewal injects no preferred-frame anomaly into Solar System or pulsar orbits; the rest frame enters this paper solely through renewal kinetics, setting galaxy translation speeds in §5.2 (evaluated in both frames) and small-system residence times in §4.1.

## 4. Renewal kinetics, small-scale screening and self-noise closure

### 4.1 The screen below the catchment length, the relaxation kinetics and the residence screen

Because the renewal drive integrates strain contrast across one catchment length $`\ell_c`$ and scale-selective coupling acts on the $`\ell_c^3`$ volume-averaged field, the boost law is naturally blind to gravitational structure much smaller than $`\ell_c`$.
For a compact body of radius $`R \ll \ell_c`$ (comparing $`\ell_c`$ by convention against circularized half-light radius for stellar systems), a line average from its edge dilutes its internal field to $`\mathcal{O}(R/\ell_c)`$ of its boundary value, while Gauss's law over an $`\ell_c^3`$ volume dilutes it to at most $`\mathcal{O}((R/\ell_c)^2)`$.
Around any such compact system, the host galaxy's ambient field governs renewal: the compact body develops no radial stretch halo of its own and obeys bare Newtonian internal dynamics superposed on the ambient host field.

An *ambient-stretch coupling*, which would allow the host's local conductivity tensor $`C^{ij}`$ in Eq. (6) to act directly on internal fields below the catchment length, fails observationally in both of its geometric forms:
* *Fixed Galactic layer axis:* Keeping layers around the Sun aligned with the Milky Way's radial pull would reduce solar gravity toward the Galactic center to 0.69 of its transverse value, ruled out by planetary ephemerides.
* *Self-wrapping layer axis:* Letting layer normals wrap around the compact system's own field while inheriting the host's ambient stretch magnitude would rescale the system's internal gravitational constant uniformly, a prediction tested and rejected by Galactic globular clusters in §5.4.

The screen below the catchment length thus provides a physical short-distance cutoff absent from standard AQUAL: gravity is AQUAL above $`\ell_c`$ and Newtonian in a uniform external field below $`\ell_c`$.
Because the open-system model does not yet compute $`\varepsilon_e^\ast`$ ab initio, observations bracket $`\ell_c = c\varepsilon_e^\ast/(3H_{\rm dS})`$: classical dwarf spheroidal galaxies ($`R_{1/2} \approx 0.2`$ to 1 kpc) follow the boost law [9], requiring $`\ell_c \lesssim 200`$ pc, whereas Galactic globular clusters (traced to tens of parsecs) show none of MOND's predicted 1.02 to 2.13 boosts, placing $`\ell_c`$ above ~30 pc.
Renewal kinetics place a 58 pc floor inside this ~30 to 200 pc estimate window.

While time canceled out of the static balance in Eq. (5), renewal kinetics determine how rapidly a perturbed halo returns to steady state, bounding both the spatial window of the catchment length and minimum residence times.
On a fixed comoving patch with established layer planes, as throughout a guided region, roughening adds $`\delta_{\text{fv}}`$ at rate $`\mathcal{U}`$ while smoothing erases the domain's entire excess at rate $`\mathcal{G}(X)`$.
With gross renewal rate $`\Gamma = \mathcal{G} + \mathcal{U}`$, define the *equilibration time* $`\tau_{\text{eq}} \equiv 1/(\Gamma\delta_{\text{fv}})`$ (the time in which roughening at full rate $`\Gamma`$ lays unit excess) and the net-to-gross expansion bias $`b \equiv 3H_{\rm dS}/\Gamma`$:

$$\partial_t\ \bar\ell' = \delta_{\text{fv}}\ \mathcal{U} - \mathcal{G}(X)\ (\bar\ell' - 1), \qquad \tau_{\text{eq}} = \frac{1}{\Gamma\ \delta_{\text{fv}}} = \frac{b}{3H_{\rm dS}\ \delta_{\text{fv}}}, \qquad b = \frac{3H_{\rm dS}}{\Gamma} \quad (16)$$

At fixed drive $`X`$, Eq. (16) relaxes $`\bar\ell' - 1`$ exponentially to $`\delta_{\text{fv}}\mathcal{U}/\mathcal{G}`$ at rate $`\mathcal{G}(X)`$, making the steady state a global attractor of a process that independent threshold draws make Markovian (with no $`1/\tau_c`$ accretion term because stress-free orientational crimp drives zero net interfacial flux; because $`\Gamma`$ cancels from Eq. (5), only screening and time-domain phenomena probe $`b`$).

Two physical conditions bracket the kinetic parameters:
1. Under the Background Datum postulate, interfacial agitation arises purely from the mechanical self-noise of renewal events, requiring at least one event per domain per memory time $`\tau_c = \varepsilon_e^\ast/(3H_{\rm dS})`$ [25]: $`n \equiv \Gamma\tau_c = \varepsilon_e^\ast/b \geq 1`$.
2. Point-by-point locality of the radial-acceleration relation requires $`\ell_c = c\tau_c \lesssim 3`$ kpc by estimate, capping $`\tau_c \le 9{,}800`$ yr and $`\varepsilon_e^\ast \le 1.7\times10^{-6}`$.

Combining these bounds with Eq. (16) gives

$$\tau_{\text{eq}} = \frac{b}{3H_{\rm dS}\ \delta_{\text{fv}}} \leq \frac{\tau_c}{\delta_{\text{fv}}}, \qquad \varepsilon_e^\ast \geq b = 3H_{\rm dS}\ \delta_{\text{fv}}\ \tau_{\text{eq}} \quad (17)$$

setting the slow edge of the broad kinetic window at $`\tau_{\text{eq}} \le 5.1\times10^4`$ yr.
No observation bounds $`\tau_{\text{eq}}`$ from below; we adopt a fast edge of $`10^3`$ yr (a round figure exceeding the sub-$`10^3`$ yr residence times of wide binaries and the Sun's $`a_0`$ shell by the estimate below).
Via Eq. (17) it gives $`\varepsilon_e^\ast \ge 3.3\times10^{-8}`$ and a 58 pc floor on $`\ell_c`$, and since the fast edge is adopted, an open kinetic window checks only that the derived slow edge lies above it.
Applying the 200 pc dwarf-spheroidal ceiling defines the *tightened window* of Table 2, in which each domain undergoes 1 to 3.4 renewal events per memory time and refreshes every $`10^2`$ to $`10^3`$ yr.

Relaxation is accelerated by closed-loop feedback: raising $`\bar\ell'`$ at fixed baryonic field $`Y`$ raises the total drive $`X = Y\bar\ell'`$ and accelerates the smoothing rate $`\mathcal{G}(X)`$ that removes excess.
Linearizing Eq. (16) with $`X = Y\bar\ell'`$ yields the closed-loop relaxation rate

$$\frac{1}{\tau_{\text{rel}}} = \mathcal{G}(X) + X\ \mathcal{G}'(X)\ \frac{\nu - 1 + \delta_{\text{fv}}}{\nu} \quad (18)$$

where $`\mathcal{G}' = d\mathcal{G}/dX`$ and the $`\delta_{\text{fv}}`$ term reflects conversion of roughening into smoothing at fixed $`\Gamma`$.
Feedback doubles damping in the deep-MOND limit ($`\tau_{\text{rel}} \approx 1/(2\mathcal{G}) \propto 1/X`$), gives $`\tau_{\text{rel}} = 0.77\ \tau_{\text{eq}}`$ at crossover ($`\nu = 2`$), and lets $`\tau_{\text{rel}}`$ approach $`1/\mathcal{G}`$ at high acceleration.

For initially unlayered fabric, we adopt *layered buildup* by identification (its material counterparts are graphite intercalation [51] and swelling clays [52], which expand strictly along the stacking axis of established layers, though crystals do not test zero unlayered accumulation): unguided domains retain no lasting crimp until a first smoothing establishes a coherent layer plane.
The layered domain fraction $`p(t)`$ then grows as $`\partial_t p = \mathcal{G}(1 - p)`$ and multiplies the roughening source in Eq. (16), giving the buildup profile $`1 - e^{-\mathcal{G}t}(1 + \mathcal{G}t)`$ at constant drive (at 1 Mpc the times are roughly double those at the constant final drive, as self-consistent boosting raises the drive from its bare initial value).
As Table 2 shows, all tightened-window relaxation and buildup times lie orders of magnitude below the 0.1 to 1 Gyr timescales of galactic orbits and residence in halos (while at the broad window's slow edge the buildup at 1 Mpc reaches 90 percent in at most $`5.8\times10^7`$ yr, within a factor of two of 0.1 Gyr).

**Table 2.** *The kinetic window and the times of the renewal at a free volume of 0.19 and $`H_0`$ = 67.4 km/s/Mpc, in the broad window and in the window tightened by the ceiling of 200 pc on the catchment length.*

| Quantity | Broad window | Tightened window |
|---|---|---|
| equilibration time $`\tau_{\text{eq}}`$ | $`10^3`$ to $`5.1\times10^4`$ yr | $`10^3`$ to $`3.4\times10^3`$ yr |
| set point $`\varepsilon_e^\ast`$ | $`3.3\times10^{-8}`$ to $`1.7\times10^{-6}`$ | $`3.3\times10^{-8}`$ to $`1.1\times10^{-7}`$ |
| memory time $`\tau_c`$ and catchment length $`\ell_c`$ | 190 to 9,800 yr; 58 pc to 3 kpc | 190 to 650 yr; 58 to 200 pc |
| relaxation time $`\tau_{\text{rel}}`$ at the crossover, at most | $`4.0\times10^4`$ yr | $`2.6\times10^3`$ yr, with a minimum near 770 yr at the fast edge |
| relaxation time in the outer limbs of rotation curves, $`X \sim 0.1`$, at most | $`2.9\times10^5`$ yr | $`2.0\times10^4`$ yr |
| time to 90 percent of the steady excess for unlayered fabric round an isolated galaxy of baryonic mass $`10^{10.57}\ M_\odot`$, at 20 kpc and at 1 Mpc | $`1.1\times10^4`$ to $`5.5\times10^5`$ yr; $`1.1\times10^6`$ to $`5.8\times10^7`$ yr | $`1.1`$ to $`3.7\times10^4`$ yr; $`1.1`$ to $`3.8\times10^6`$ yr |

Finite relaxation times create a second, partial *residence screen* set by how long a moving system occupies a given patch of fabric (mapped in Figure 1).
Under the trajectory clause, new material is laid at rest in the fabric's material frame, so a body of radius $`R`$ moving at speed $`v`$ resides in its own diameter for $`t_{\text{res}} \sim 2R/v`$, building only partial stretch whenever $`t_{\text{res}} < \tau_{\text{rel}}`$ (a kinetic departure from relativistic frame independence).
At 370 km/s (the Solar System's speed relative to the microwave background, one of the two frames of §3.4), the Sun's $`a_0`$ shell, about 7,800 astronomical units (AU) in radius, resides for ~200 yr, a $`10^4`$ AU wide binary crosses in ~130 yr, and binaries out to 0.15 pc reside for under $`10^3`$ yr.
In the Solar neighborhood's standing Galactic layers ($`X \approx 2`$, giving $`\tau_{\text{rel}} \approx 470`$ yr at the fast edge, 3.7 times the binary crossing time), residence kinetics alone would cap buildup around a $`10^4`$ AU binary at $`1 - e^{-1/3.7} \approx 24`$ percent of steady state, and at 23 to 42 percent at the Sun's crossover shell.

For systems moving at up to 600 km/s through drives above ~0.006, however, the residence screen nests *inside* the screen below the catchment length.
Residence screening acts only where $`R < v\tau_{\text{rel}}`$, whereas self-noise continuity ($`n \ge 1`$) enforces $`\ell_c \ge c\delta_{\text{fv}}\tau_{\text{eq}}`$.
At $`X \ge 0.1`$ (where $`\tau_{\text{rel}} \le 6\tau_{\text{eq}}`$), any residence-screened system spans at most $`R/\ell_c \le 6v/(c\delta_{\text{fv}})`$: just 3.9 to 6.3 percent of $`\ell_c`$ at 370 to 600 km/s (7.8 to 12.6 pc in the tightened window), remaining below $`R/\ell_c = 1`$ for all speeds under $`c\delta_{\text{fv}}/6 \approx 9{,}500`$ km/s (and down to $`X \approx 0.006`$ at 600 km/s).
Residence kinetics therefore screen no parameter space beyond the screen below the catchment length in either candidate frame of §3.4: Newtonian behavior in the Solar System and wide binaries rests on spatial averaging across $`\ell_c`$, independent of the adopted $`10^3`$ yr fast edge.

### 4.2 Athermal self-noise closure and the disorder margin

Without a thermal bath, the agitation driving unguided roughening must come from the mechanical noise of renewal events themselves, and that self-noise must simultaneously supply the exact configurational power drawn by two-way exchange with the precursor.
Stated as a constitutive closure requirement rather than derived, this energy balance, our self-noise closure, cancels every interfacial rate and modulus to yield a parameter-free identity.
Each unit roughening introduces a volumetric misfit, an Eshelby inclusion [65] in the shear continuum whose exterior energy density falls off as $`r^{-6}`$, ensuring a convergent lattice sum.
Within one memory time $`\tau_c`$, a domain experiences $`\varepsilon_e^\ast/b`$ primary events, and together with its triggered avalanche each event delivers $`Z`$ times the unit misfit energy per unit mass, $`\lvert K_0\rvert\delta_{\text{fv}}^2/(2\rho_0)`$ (with $`\rho_0`$ the fabric density).
Under near-equilibrium exchange kinetics, where the bias $`b`$ equals the ratio of the specific potential drop $`\lvert K_0\rvert\varepsilon_e^\ast/\rho_0`$ descended by accreted mass [25] to the specific agitation energy, equating the domain agitation $`Z\lvert K_0\rvert\delta_{\text{fv}}^2\varepsilon_e^\ast/(2\rho_0 b)`$ to the exchange draw $`\lvert K_0\rvert\varepsilon_e^\ast/(\rho_0 b)`$ cancels $`b`$, $`\Gamma`$, $`\varepsilon_e^\ast`$, and $`\lvert K_0\rvert`$ identically.

Because $`K_0 = -\tfrac43\mu_0`$, an Eshelby sphere of dilation $`\varepsilon_u`$ and volume $`v_u`$ stores negative interior bulk energy $`E_{\text{int}} = \tfrac12 K_0 \varepsilon_u^2 v_u`$ matched by positive exterior shear energy $`E_{\text{ext}} = \tfrac23\mu_0 \varepsilon_u^2 v_u`$, and the closure reads

$$\begin{gathered} E_{\text{int}} + E_{\text{ext}} = \tfrac16\ (3K_0 + 4\mu_0)\ \varepsilon_u^2 v_u = 0, \qquad Z_1 = \frac{2E_{\text{ext}}}{\lvert K_0\rvert\ \delta_{\text{fv}}^2\ v_u} = \Big(\frac{\varepsilon_u}{\delta_{\text{fv}}}\Big)^2 \\
Z\ \delta_{\text{fv}}^2 = 2, \qquad Z = Z_1\ A \end{gathered} \quad (19)$$

where $`Z_1`$ is the bare single-unit partition factor (reaching its largest value, $`Z_1 = 1`$, under full pinning $`\varepsilon_u = \delta_{\text{fv}}`$, since the shear continuum offers zero static bulk resistance against volumetric misfit and the unit's own stiffness pins its natural volume) and $`A`$ is the avalanche amplification of the interface, the mean avalanche size [66].
Unamplified single events ($`Z \le 1`$) would require $`\delta_{\text{fv}} \ge \sqrt{2} \approx 1.41`$; athermal renewal must therefore operate via collective avalanches ($`A \gg 1`$) [66].
At the rotation-curve free volume $`\delta_{\text{fv}} \approx 0.19`$ with $`Z_1 = 1`$, Eq. (19) requires $`A \approx 55`$, a cascade of roughly fifty-five unit misfits per primary trigger.

The sheer scale of this misfit energy demonstrates why §2.2 requires all orientational configurational energy to reside in the non-gravitating datum.
For a hyperplate thickness $`L`$ of a few Planck lengths, $`\mu_0 = 3c^4/(4\pi G L^2)`$ [25] is about $`10^{112}\ \mathrm{J\ m^{-3}}`$, and misaligned units store configurational energy of order $`\tfrac23\mu_0\delta_{\text{fv}}^2 \sim 10^{110}\ \mathrm{J\ m^{-3}}`$ across galactic halo domain walls, which as gravitating energy would exceed a halo's apparent dark-matter density ($`\sim 10^{-4}\ \mathrm{J\ m^{-3}}`$) by 114 orders of magnitude and the cosmic dark-energy scale ($`\sim 5\times10^{-10}\ \mathrm{J\ m^{-3}}`$) by 119 orders of magnitude.

We identify $`\delta_{\text{fv}}`$ constitutively with this self-organized *marginal free volume* $`\sqrt{2/Z}`$, which constrains $`\delta_{\text{fv}}`$ once $`A`$ is computed.
Its material counterpart is the free volume that marginally stable structural glasses trap [53] (though no laboratory glass gives the marginal value itself).
In laboratory disordered solids, amorphous silicon traps ~0.018 free volume [67], whereas vitreous silica traps 0.20 relative to crystalline quartz, reckoned as excess volume divided by quartz's volume from densities of $`2.20`$ and $`2.65\ \mathrm{g\ cm^{-3}}`$ [68, 69], matching our definition of $`\delta_{\text{fv}}`$.
Flowing metallic glasses likewise settle onto steady free-volume plateaus where flow-induced creation balances annihilation [70, 71], and vibrated granular packs compact by small steps toward steady densities [72]; deriving $`A`$ and $`\delta_{\text{fv}}`$ ab initio requires a forward avalanche-and-annealing model on an explicit unit microstructure, which future work on the microstructure must supply (§6.2).

An amplification $`A \approx 55`$ delivers two quantitative consistency checks depending solely on $`Z`$:
1. *Smooth coarse-grained halos and suppressed flux detours:* By estimate, fitting the mean-field self-organized branching cutoff of $`2A^2`$ domains [73] within a volume one catchment length across places at least $`N = 2A^2 \approx 6{,}050`$ independent domains per $`\ell_c^3`$ cube (bounding equiaxed domains below $`0.055\ \ell_c`$, or 3.2 to 11 pc in the tightened window).
At the Solar circle three in ten layers hold zero excess around a mean of 0.44, with single-layer variance $`(\nu - 1)(\nu - 1 + \delta_{\text{fv}})`$ from Eq. (5).
Although excess varies strongly layer by layer, quadrature averaging across $`N`$ independent domains limits the fractional field rms between volumes one catchment length across to $`\sqrt{(\nu - 1)(\nu - 1 + \delta_{\text{fv}})}/(\nu\sqrt{N})`$: at a free volume of 0.19, at most 0.47 percent at the Solar circle and 1.25 percent at $`\nu = 30`$.
That rms approaches $`1/\sqrt{N} \approx 1.3`$ percent asymptotically, the peak graininess at any scale, since smaller scales are screened and larger scales average down.
Redrawn many times per $`10^8`$ yr orbit, this stochasticity adds under 0.006 dex to radial-acceleration scatter (breaching the 0.057 dex empirical bound [3] would require $`N \lesssim 50`$) and varies across a $`10^4`$ AU wide binary by less than $`10^{-3}`$ of its internal acceleration.
Unaveraged domain-scale conduction would let flux detour around high-excess blocks and cut a $`\nu = 29.6`$ boost to 0.57 of itself, while the average over a catchment length suppresses these lateral flux detours down to the squared rms, $`\lesssim 2\times10^{-4}`$.
2. *Disorder safety margin preserving incoherence:* Self-noise also keeps neighboring domains from ordering, which preserves the incoherence premise of §3.2.
In the conservative unit-aspect limit, a stacked domain couples to 6 (in-register) or 12 (close-packed) neighbors by at most one misfit energy.
In three-dimensional Ising fold statistics, 12-neighbor face-centered-cubic stacks order spontaneously only below a noise temperature of ~9.75 misfit energies (confirmed by Monte Carlo runs).
Across the tightened window ($`1`$ to $`3.4`$ events per $`\tau_c`$, each amplified by $`Z \approx 55`$), self-noise agitation maintains 55 to 190 misfit energies per domain.
That agitation exceeds 9.75 by factors of 5.7 at the slow edge and 19.5 at the fast edge with maximum set point, and the margin stays at least 3.6 across the neighbor counts, fold symmetries, and fluctuation corrections that move the ordering point.
This margin rests on a noise temperature that counts each event once and an alignment energy bounded per pair, and exact order-unity coupling factors belong to the microstructure theory.

## 5. Observational tests on galactic and sub-galactic scales

### 5.1 The SPARC rotation curves: the algebraic relation and the full disk solution

Galactic rotation curves provide the most direct test of the boost law, because the circular orbital speed at each radius measures the total gravitational field while surface photometry and 21 cm gas maps measure the Newtonian field of the visible baryons.
Our primary test uses the SPARC database of Lelli, McGaugh, and Schombert [1], comprising 175 disk galaxies with homogeneous 3.6 μm surface photometry.
Applying SPARC's standard quality cuts, excluding the lowest quality flag ($`Q = 3`$) and nearly face-on inclinations below $`30^\circ`$, retains 153 galaxies containing 3,168 velocity points.
A radial point enters the fit objective wherever its net baryonic acceleration is positive at the trial mass-to-light ratios, leaving 3,165 active points at the best fit.
We test the theory in two distinct forms: the one-dimensional algebraic relation, $`g = \nu(g_N/a_0)\ g_N`$, evaluated on SPARC's published mass models, and the full three-dimensional solution of Eq. (13) across each finite-thickness disk, which the algebraic relation, exact in spherical symmetry, only approximates.
Until we turn to the full disk solution below, "our law" refers to the algebraic relation.

At each radial point $`R`$, the predicted circular speed is $`V_{\text{pred}} = \sqrt{\nu(g_{\text{bar}}/a_0)\ g_{\text{bar}}\ R}`$, built from SPARC's published baryonic decomposition $`g_{\text{bar}} = g_{\text{gas}} + \Upsilon_d\ g_{\text{disk}} + \Upsilon_b\ g_{\text{bulge}}`$.
For a total-field law such as Eq. (8), $`\nu`$ is evaluated at the drive $`X`$ solving $`Y = X\mu(X)`$ for $`Y = g_{\text{bar}}/a_0`$.
Each point has inverse-variance weight $`1/\sigma_{\text{pt}}^2`$, where $`\sigma_{\text{pt}}^2 = \sigma_V^2 + (0.05\ V_{\text{obs}})^2`$ combines the reported velocity uncertainty with a five-percent floor.
Evaluating the drive on smooth disk models built with MOND's simple function at the fitted scale tests point-by-point locality: averaged over one catchment length, the drive matches the local field within one percent at all but 70 of the 2,859 points beyond 1 kpc, departing by at most 4.2 percent at those 70.
Inside 1 kpc lie 309 of the 3,168 points across 111 galaxies, with 124 inside 0.5 kpc, where the median departure is roughly 5 percent for $`\ell_c = 200`$ pc; we evaluate the local field there as well.

Each galaxy enters the global objective via a profile likelihood over its stellar mass-to-light ratios: the disk ratio $`\Upsilon_d`$ and, for the 31 bulged galaxies, the bulge ratio $`\Upsilon_b`$, constrained by lognormal priors of width 0.10 dex [3] centered at 0.5 and 0.7 $`M_\odot/L_\odot`$ at 3.6 μm.
Following Li, Lelli, McGaugh, and Schombert [3], the distance factor $`f = D/D_{\text{cat}}`$ and inclination $`i`$ act as nuisance parameters under Gaussian priors centered on their catalog values, entering the velocity residual through one combined geometric factor $`q`$ (Eqs. B1 and B2).
Our primary constrained fit steps along the scale relation $`a_0 = cH_{\rm dS}\ln(1+\delta_{\text{fv}})`$, refitting every galaxy's nuisance parameters at each step, whereas our unconstrained two-constant fit tests Eq. (11) by optimizing $`a_0`$ freely at each trial $`\delta_{\text{fv}}`$.
Imposing Eq. (11) leaves the boost law with a single global free parameter, $`a_0`$, matching each competing interpolation function so that every $`\Delta\chi^2`$ between interpolation functions compares models of identical global parameter count.
We define $`\Delta\chi^2`$ as the competing function's $`\chi^2`$ minus that of Eq. (8), so positive values favor our law, with unclustered statistical uncertainty given by the parabolic half-width at $`\Delta\chi^2 = 1`$.
Because residuals within an individual galaxy correlate strongly, we compute galaxy-clustered uncertainties from 2,000 bootstrap resamplings of the 153 galaxies; these are two to three times wider than unclustered errors and underlie every significance quoted below unless noted otherwise.
Appendix B details the optimization pipeline, sixteen systematic variants checking robustness, and how fitted scales shift with the choice of regression objective.

Our first test isolates the functional shape of the transition.
Because Eq. (8) reduces continuously to MOND's simple function, $`\nu(Y) = 1/2 + (1/4 + 1/Y)^{1/2}`$, as $`\delta_{\text{fv}} \to 0`$, comparing the two with one global parameter each directly tests the exponential hardening at high acceleration.
Our constrained law achieves $`\chi^2 = 4323.2`$ against $`4350.3`$ for the simple function ($`\Delta\chi^2 = +27.1 \pm 17.2`$, or 1.6σ, rising to $`+63 \pm 26`$, or 2.4σ, when catalog distances and inclinations are held fixed), leaving the two shapes below a decisive 3σ separation on rotation curves alone, and outperforms the simple function in fifteen of the sixteen systematic variants.
Against the empirical curve fitted directly to the radial-acceleration relation by McGaugh, Lelli, and Schombert [2], $`\nu(Y) = 1/(1 - e^{-\sqrt{Y}})`$, our derived law agrees to 0.009 dex rms across the dataset, leading by an insignificant $`+3.5 \pm 6.7`$ (0.5σ) under standard priors.
Across the eight variants of Appendix B that hold catalog distances fixed, however, the empirical curve fits better by 8.9 to 58.4 in $`\chi^2`$ (1.0σ to 3.0σ).
MOND's steeper standard function, $`\mu(X) = X/\sqrt{1+X^2}`$, trails our law by 2.2σ ($`+168 \pm 77`$), a secondary comparison consistent with established rotation-curve preferences for shallower transitions [9].
Total logarithmic residual scatter around our constrained law is 0.110 dex, matching the observational error budget (Figure 5).

![The radial-acceleration relation of the SPARC galaxies against the law and MOND's simple function, with binned residuals](https://figures.tgtenev.com/tenev2026-dark-matter-effect-i/zenodo-v3/boost-law-rar-tied.svg)

**Figure 5.** The radial-acceleration relation of the 153 SPARC galaxies against the renewal growth boost law and MOND's simple function.
Upper panel: the 3,165 measurements in gray, our constrained law in solid blue and the simple function in dashed orange, at their best-fit scales of $`0.97\times10^{-10}`$ and $`1.08\times10^{-10}\ \mathrm{m\ s^{-2}}`$.
A black dashed line marks Newtonian gravity and a black dotted line the deep-MOND asymptote $`g_{\text{obs}} = \sqrt{a_0\ g_{\text{bar}}}`$, above which our law sits by a factor $`s^{-1/2} \approx 1.05`$ in the deep limit, where $`s`$ is the dilute slope of Eq. (9).
Lower panel: mean logarithmic residuals in bins of $`g_{\text{bar}}`$ 0.25 dex wide, largest in the highest bin, at 0.066 dex for our law and 0.074 dex for the simple function.

With galaxy-clustered uncertainties, the constrained minimum in Figure 6(a) gives

$$\begin{gathered} a_0 = (0.97 \pm 0.07)\times10^{-10}\ \mathrm{m\ s^{-2}} \\
\delta_{\text{fv}} = 0.197 \pm 0.016\ \text{at}\ 67.4\ \text{km/s/Mpc}, \quad 0.182 \pm 0.015\ \text{at}\ 73\ \text{km/s/Mpc} \end{gathered} \quad (20)$$

corresponding to $`a_0 \approx cH_0/7`$ ($`cH_0/6.7`$ at 67.4 km/s/Mpc and $`cH_0/7.2`$ at 73 km/s/Mpc).
Clustered 68 percent confidence intervals on $`\delta_{\text{fv}}`$ span 0.180 to 0.213 and 0.167 to 0.197 at the two Hubble constants (unclustered parabolic half-widths are 0.006 and 0.005, and widening stellar priors to 0.25 dex shifts $`\delta_{\text{fv}}`$ by under 0.001).
At 67.4 km/s/Mpc this free volume sits within 0.5σ of the 0.20 excess volume of vitreous silica over quartz (§4.2), and at 73 km/s/Mpc sits 1.3σ to 1.5σ below it; across all sixteen systematic variants $`\delta_{\text{fv}}`$ spans 0.15 (catalog distances fixed) to 0.24 (mass-to-light ratios pinned).
We therefore evaluate illustrative derived quantities at $`\delta_{\text{fv}} = 0.19`$, lying within 0.01 of both Hubble-constant best fits and just 1.4 in $`\chi^2`$ above the 67.4 km/s/Mpc minimum.
At the constrained best fit, the deep normalization $`a_0/s`$ governing the baryonic Tully–Fisher relation equals $`1.07\times10^{-10}\ \mathrm{m\ s^{-2}}`$, and below $`g_{\text{bar}} = 10^{-11}\ \mathrm{m\ s^{-2}}`$ (with mass-to-light ratios pinned to 0.5 and 0.7 and distances fixed to catalog values) the algebraic law matches the binned normalization of the radial-acceleration relation within 1 percent.

![Chi-squared against the free volume for the constrained fit and the two-constant fit, and the onset region](https://figures.tgtenev.com/tenev2026-dark-matter-effect-i/zenodo-v3/boost-law-valley-onset-tied.svg)

**Figure 6.** The constrained and two-constant fits across the free volume, and the onset of the hardening.
(a) Total $`\chi^2`$ against $`\delta_{\text{fv}}`$ for the constrained fits imposing Eq. (11) at $`H_0 = 67.4`$ and $`73`$ km/s/Mpc, in solid and dashed blue, with the minimum at 0.197 filled.
Black dashes trace the two-constant fit, with its shallow minimum at 0.295 open.
An axis tick marks 0.19, the value at which we evaluate derived quantities.
(b) The excess boost $`\nu - 1`$ against the drive $`X = g/a_0`$ at high acceleration, for our law at $`\delta_{\text{fv}} = 0.19`$ in blue and a square-root form with a fitted onset in orange.

A two-parameter square-root guidance law, $`\mathcal{G}/\mathcal{U} = \delta_{\text{fv}}\ X\sqrt{1 + (X/X_{\text{sat}})^2}`$, tests the high-field hardening onset; it improves $`\chi^2`$ by only $`9.1 \pm 8.8`$ (1.0σ) and yields a fitted onset $`X_{\text{sat}} = 3.30 \pm 0.95`$, consistent within 0.5σ with our law's prediction of 3.78 at $`\delta_{\text{fv}} = 0.19`$ (Figure 6(b); raising the stellar prior centers by 10 and 20 percent shifts $`X_{\text{sat}}`$ to $`2.73 \pm 0.74`$ and $`2.31 \pm 0.55`$, or 1.4σ and 2.7σ below 3.78).

Freeing $`\delta_{\text{fv}}`$ and $`a_0`$ simultaneously tests the scale relation of Eq. (11) directly without imposing it, so that the data could in principle reject the theoretical locus (Figure 7).
The unconstrained minimum sits at $`\delta_{\text{fv}} = 0.295`$ and $`a_0 = 0.92\times10^{-10}\ \mathrm{m\ s^{-2}}`$ ($`\chi^2 = 4319.2`$), improving on the one-parameter constrained fit by just $`3.9 \pm 9.7`$ (0.4σ) at 67.4 km/s/Mpc and $`5.1 \pm 10.7`$ at 73 km/s/Mpc across the shallow valley of Figure 6(a).
The valley therefore cannot separate $`\delta_{\text{fv}} = 0.30`$ from $`0.19`$.
At that unconstrained minimum, the scale-relation product $`\mathcal{D}\ln(1+\delta_{\text{fv}})`$ equals $`1.52 \pm 0.60`$ at 67.4 km/s/Mpc and $`1.64 \pm 0.65`$ at 73 km/s/Mpc, consistent within 0.9σ and 1.0σ with the predicted value of unity in Eq. (11) (spanning 0.3 to 2.9 across the sixteen variants).
Read directly as an empirical measurement of the geometric counting factor $`\kappa`$, this product lands midway between the discrete menu values 1 and 2 (0.9σ and 0.8σ from each).
Weighting windows of one and two catchment lengths in a statistical mixture could produce intermediate values, but we introduce no ad hoc mixture, since it would alter the guidance law without empirical ground.

![The two-constant fit in the plane of the free volume and the scale, with the scale-relation curves and the constrained best fits](https://figures.tgtenev.com/tenev2026-dark-matter-effect-i/zenodo-v3/boost-law-tie.svg)

**Figure 7.** The scale relation, Eq. (11), against the two-constant fit in the plane of the free volume and the scale.
Shaded contours enclose the statistical $`\Delta\chi^2 = 2.3`$ and $`6.2`$ regions around the unconstrained best fit, the open black circle, reconstructed from parabolic profiles and joined by the dotted ridge of the valley.
Galaxy-clustered uncertainties are two to three times as wide.
Solid and dashed blue curves trace the relation at $`\kappa = 1`$ for $`H_0 = 67.4`$ and $`73`$ km/s/Mpc, with filled and open circles at their constrained best fits and a shaded band for the 68 percent clustered interval at 67.4 km/s/Mpc.
A dashed vermilion curve and filled circle show the relation and the constrained best fit at $`\kappa = 1/3`$.

Beyond spherical symmetry, flattened galactic disks expose a fundamental structural distinction between modified-inertia rules and metric modified-gravity field theories.
Modified-inertia proposals enforce the algebraic relation $`g = \nu(g_N/a_0)\ g_N`$ exactly on circular midplane orbits [3, 24], whereas any conservative modified-gravity theory that must govern orbits and bend light through a single physical metric via Eq. (15) must obey its three-dimensional nonlinear Poisson operator.
As Brada and Milgrom [24] demonstrated with exact fields for thin disks in AQUAL (and as holds equally in QUMOND [20]), the vertical gravity that flattened stellar and gas layers exert alongside radial gravity breaks the algebraic relation in the midplane.
Because the nonlinear conductivity in Eq. (13) responds to the magnitude of the total gradient, $`\lvert\nabla\Phi\rvert`$, vertical pulls stiffen the medium toward its Newtonian limit and lower the radial midplane boost relative to the algebraic approximation routinely applied in rotation-curve fits, those to SPARC included.
Solving Eq. (13) in full across all 153 finite-thickness SPARC galaxies places the midplane radial acceleration a mean of 0.03 dex (0.06 dex rms) below the algebraic relation at refitted mass-to-light ratios, reaching a median 18 percent deficit at low-acceleration radii where vertical fields just outside the gas layer exceed radial ones, mostly in gas-rich dwarfs.

At conventional stellar mass-to-light normalizations, SPARC rotation curves favor the one-dimensional algebraic approximation over the three-dimensional modified-gravity disk operator across all tested interpolation functions:
* With Eq. (11) imposed, our full three-dimensional solution trails the algebraic relation by 1.7σ on SPARC's tabulated Newtonian fields ($`\Delta\chi^2 = 246 \pm 143`$) and by 2.0σ on self-consistent finite-thickness baryonic potentials, the model's own field ($`286 \pm 142`$, with identical σ-margins at 73 km/s/Mpc).
* Unconstrained two-constant fits and the empirical radial-acceleration function solved on the full operator show a comparable 1.6σ to 2.0σ algebraic preference (1.5σ to 1.8σ when coarse-grained over $`\ell_c = 100`$ to 200 pc).
MOND's simple and standard functions solved in three dimensions likewise lose 1.5σ to 1.8σ and 2.5σ against their algebraic forms.
In the two-constant and empirical-function fits the global penalty vanishes when distances and inclinations are held at catalog values, and for the empirical function it weakens under wider mass-to-light priors.
* Direct residual-slope regressions against the component of the three-dimensional offset unabsorbed by nuisance refits disfavor the full operator offset at 2.4σ to 2.6σ for the empirical function and 2.5σ to 2.7σ for the two-constant fit (2.8σ to 3.1σ for the empirical function against accelerations averaged vertically across the gas layer).
The gas-averaged and global tests place the observed $`\Delta\chi^2`$ at 4.4σ to 5.0σ from its value for synthetic noiseless curves generated by the full three-dimensional operator.
At 0.25 dex priors, the gas-averaged slope regression disfavors the full offset at 1.3σ to 1.9σ, and the observed $`\Delta\chi^2`$ lies 3.4σ to 3.5σ from its value for the full operator's noiseless curves.
Empirically, between the gas-averaged slope regression and the comparison of $`\chi^2`$, the data exhibit 0.1 to 0.45 of the empirical function's own full three-dimensional departure at 0.10 dex priors and 0.26 to 0.68 at 0.25 dex priors.

Combining the three-dimensional operator, which trims midplane fields by several percent, with conventional stellar priors also removes the rotation curves' call for high-field exponential hardening in unconstrained fits.
In two-constant fits on the full disk solution (local or coarse-grained), $`\delta_{\text{fv}}`$ slides to the scan's lower boundary of 0.03, with $`\chi^2`$ still edging downward at probes down to 0.004, reducing Eq. (8) toward MOND's simple function.
The algebraic relation on self-consistent potentials likewise settles to 0.03 with $`\chi^2`$ flat within 0.2 below it, showing that at conventional stellar priors the unconstrained 0.30 minimum belongs specifically to the algebraic relation on SPARC's tabulated potentials.
Under the scale relation of Eq. (11), however, constrained full-disk fits move much less, to $`\delta_{\text{fv}} = 0.179`$ (SPARC fields) and $`0.167`$ (self-consistent fields) at 67.4 km/s/Mpc, beside $`0.197`$ and $`0.184`$ for the algebraic form.
With both solved in three dimensions at conventional stellar priors, MOND's simple function leads the constrained boost law by 2.7σ ($`39.3 \pm 14.7`$) on self-consistent fields, whereas on SPARC's fields the simple and empirical functions lead by only 0.7σ ($`10.8 \pm 16.2`$) and 1.8σ ($`9.7 \pm 5.4`$).
Imposing Eq. (11) on the full solution costs at least 0.9σ ($`9.3 \pm 9.9`$, poorly constrained, where unconstrained $`\mathcal{D}\ln(1+\delta_{\text{fv}}) \approx 0.02`$) on SPARC's fields and 2.7σ ($`32.7 \pm 12.0`$) on self-consistent fields.
Accordingly, the baseline parameters of Eq. (20), like the comparisons that precede the disk analysis, characterize the algebraic relation evaluated on SPARC's published mass models.

Both the three-dimensional disk margin and the hardening preference depend directly on the absolute calibration of 3.6 μm stellar mass-to-light ratios, which has a ~20 percent systematic uncertainty [2].
Table 3 tracks the disk margins as the stellar prior centers are raised by 10 and 20 percent.
Raising stellar mass-to-light centers by 20 percent offsets the midplane boost reduction of the three-dimensional operator, weakening the algebraic preference without removing it.
On self-consistent potentials the constrained full-disk $`\chi^2`$ drops by 154, bringing the full operator within 0.9σ of the algebraic relation (0.7σ on SPARC's fields), reducing MOND's simple-function lead on self-consistent fields to an insignificant 0.4σ (while the law's full solution takes a 1.4σ lead on SPARC's fields), and lowering the cost of Eq. (11) to 0.6σ.
The same centers lift unconstrained $`\delta_{\text{fv}}`$ off the boundary to 0.23 on the full SPARC-field solution and 0.37 on the self-consistent algebraic fit, so at these centers a hardened unconstrained minimum no longer belongs to SPARC's tabulated potentials alone.
(On the baseline algebraic SPARC-field fit, 20 percent higher stellar priors raise $`\chi^2`$ by 34, widen our law's lead over the simple function to 3.2σ at $`60.6 \pm 18.7`$, shift constrained $`\delta_{\text{fv}}`$ by under 0.002, and lift unconstrained $`\delta_{\text{fv}}`$ to 0.46, where the two-constant fit improves on the constrained one by 1.5σ or $`28.2 \pm 18.7`$.)
Residual-slope tests at +20 percent priors still disfavor the full three-dimensional offset at 1.9σ to 2.3σ (with observed $`\Delta\chi^2`$ standing 3.3σ to 3.8σ from synthetic full-operator curves).
Vertical stellar velocity dispersions in the DiskMass Survey independently disfavor higher stellar masses, which strengthen the vertical field, because MOND already requires disk scale heights roughly half those of edge-on counterparts of equal scale length [74].
The midplane departure thus stands as an empirical tension, weaker at higher stellar normalizations, and as an empirical discriminator for three-dimensional metric modified gravity.
A correction for flattened disks, such as an oblate-drive geometric correction (§6.2), or external stellar and gas-thickness calibrations would decide it.

**Table 3.** *The disk fits with the centers of the stellar priors at the conventional values and raised by 10 and 20 percent. Each entry gives a margin in standard deviations, clustered by galaxy.*

| Comparison | Conventional | 10 percent higher | 20 percent higher |
|---|---|---|---|
| full solution behind the algebraic relation, model's own field | 2.0σ | 1.4σ | 0.9σ |
| full solution behind the algebraic relation, SPARC's field | 1.7σ | 1.2σ | 0.7σ |
| MOND's simple function ahead of the boost law, both solved in full, model's own field | 2.7σ | 1.5σ | 0.4σ |
| the law ahead of MOND's simple function, full solution, SPARC's field | simple function ahead by 0.7σ | 0.4σ | 1.4σ |
| cost of the scale relation on the full solution, model's own field | 2.7σ | 1.7σ | 0.6σ, with the constrained $`\chi^2`$ falling by 94 and 154 at the two higher centers |
| preference for $`\kappa = 1/3`$ over $`\kappa = 1`$ on the full solution, model's own field | 2.8σ | 1.6σ | 0.5σ |
| residual-slope tests of the empirical function against the full offset, global; against the gas-averaged accelerations | 2.4σ to 2.6σ; 2.8σ to 3.1σ | 2.0σ to 2.2σ; 2.6σ to 2.7σ | 1.9σ; 2.2σ to 2.3σ |
| observed $`\Delta\chi^2`$ from its value for noiseless curves of the full solution | 4.4σ to 5.0σ | 3.8σ to 4.4σ | 3.3σ to 3.8σ |
| observed $`\Delta\chi^2`$ from its value for noiseless curves of the algebraic relation | 0.6σ to 1.1σ | 1.1σ to 1.6σ | 1.5σ to 2.1σ |

Finally, stepping across our discrete geometric menu of counting factors under Eq. (10) on the baseline algebraic fit gives $`\delta_{\text{fv}} = 0.066`$, $`0.132`$, $`0.197`$, and $`0.386`$ for $`\kappa = 1/3`$, $`2/3`$, $`1`$, and $`2`$, worsening $`\chi^2`$ by 16 (1.4σ) and 7 (1.2σ) at $`\kappa = 1/3`$ and $`2/3`$ and improving it negligibly by $`0.8 \pm 14.8`$ at $`\kappa = 2`$.
At conventional stellar priors no menu value departs from $`\kappa = 1`$ by 3σ across any of the four setups (algebraic or full solution on SPARC or self-consistent fields).
Because smaller $`\kappa`$ delays high-field hardening, the three non-baseline setups rank $`\kappa = 1/3`$ first to $`\kappa = 2`$ last (reaching a 2.8σ preference for $`\kappa = 1/3`$ over $`\kappa = 1`$ on the self-consistent full solution).
Raising the stellar priors by 20 percent reverses the preference between $`\kappa = 1/3`$ and $`\kappa = 1`$ in the baseline fit, which then disfavors $`\kappa = 1/3`$ at 3.0σ, and in two of the three other setups, while the third, the self-consistent full solution, still favors $`\kappa = 1/3`$, by 0.5σ.
We retain $`\kappa = 1`$ on the one-axis geometric identification of §3.1 and set $`\kappa = 2`$ aside because its implied free volume of 0.30 to 0.39 reaches 1.5 to 2 times that of vitreous silica.

### 5.2 The direction of a new layer and disturbed galaxies

When a gravitating body moves through the fabric, the orientation rule governing freshly smoothed layers becomes observationally testable, because laying new layers across a stale direction leaves the stored axis pattern trailing behind the moving mass.
Within the tightened kinetic window of Table 2, an individual domain retains its layer normal between smoothings for 1,200 to 4,100 yr at the crossover field and for $`2.7\times10^4`$ to $`9.3\times10^4`$ yr at a boost of 28 (reached roughly 190 kpc from a galaxy of baryonic mass $`10^{10.57}\ M_\odot`$).
With $`T`$ denoting the mean interval between smoothings, first-order perturbation theory around a body moving steadily at speed $`v`$ (Appendix A.2) shows that under the *flux rule* the axis pattern lags by a purely local offset of $`(0.85\text{–}0.92)\times 2vT`$ that never grows with halo size.
This lag amounts to at most 0.03 percent of the radius between 100 kpc and 1 Mpc for a lens of baryonic mass $`10^{10.57}\ M_\odot`$ moving at 300 km/s.
Under an alternative *gradient rule* (laying each new layer perpendicular to the interior potential gradient of a freshly smoothed lamina, which points partway between the exterior gradient and the flux), each smoothing corrects only $`1/\bar\ell'`$ of a misalignment, producing a logarithmic lag $`2vT\bar\ell' \times \tfrac12\ln(R_{\text{out}}/r)`$ that grows with the halo's outer boundary $`R_{\text{out}}`$ and suppresses inner boosts in strongly boosted galaxies.

Thirty-two SPARC galaxies whose innermost measured point has a predicted boost above 5 test the flux rule directly against the gradient rule in both frames of §3.4:
* *Local matter-flow frame:* Taking each galaxy's speed relative to the Local Group (160 to 320 km/s by the estimate of Appendix B.2), regressing the innermost residuals against the gradient rule's predicted deficit yields a slope of $`-0.05 \pm 0.38`$ (where the gradient rule predicts $`1`$ and the flux rule predicts $`0`$).
That excludes the gradient rule's central prediction at 2.8σ (or 3.2σ using 200 km/s per transverse velocity component; a rank-order test is unrestrictive at local-flow speeds, and the gradient rule's least prediction, the smallest over its kinetic window, geometric factor and direction, is disfavored at up to 2σ).
* *Cosmic microwave background frame:* Including the Local Group's 627 km/s bulk motion places galaxy speeds at 515 to 694 km/s and yields a residual slope of $`0.14 \pm 0.20`$, excluding the gradient rule's central prediction at 3σ to 4σ (with rank-order tests likewise excluding it near 3σ).

Even at microwave-background speeds, the flux rule keeps the spatial lag smaller than the innermost measured radius in every galaxy (retaining at least 91 percent of the steady boost at central parameters and at least 69 percent in the most exposed dwarf, DDO 64).
At those speeds the gradient rule's lag would instead exceed 10 percent of the radius in 22 to 32 galaxies and exceed the radius itself in 3 to 20.
Inner galaxy kinematics thus favor laying fresh layers across the transmitted gravitational flux.

Because the stretch relaxes rapidly ($`\tau_{\text{rel}} \lesssim 2.9\times10^5`$ yr even at the broad window's slow edge, three orders of magnitude shorter than $`10^8`$ to $`10^9`$ yr dynamical and lopsidedness timescales), the model further predicts zero excess low-acceleration scatter in mildly disturbed disks.
Comparing high-symmetry SPARC disks ($`Q = 1`$, high-quality H I or hybrid Hα/H I curves) against mildly asymmetric disks or disks with lower-quality H I data ($`Q = 2`$) [1] tests this stability.
The median ratio of low-acceleration scatter ($`g_{\text{bar}} < a_0`$) to high-acceleration scatter ($`g_{\text{bar}} > a_0`$) around MOND's simple function shifts only from 0.452 to 0.648, an insignificant change erased or reversed in 12 percent of bootstrap resamplings.

### 5.3 The constancy of the scale with redshift

Anchoring $`a_0`$ to the de Sitter floor in Eq. (10) requires the acceleration scale to remain frozen across cosmic time, whereas a threshold tracking the instantaneous residual strain would force $`a_0(z)`$ to grow proportionally with the Hubble rate $`H(z)`$, roughly twice today's value at $`z = 1.2`$ and nearly four times today's at $`z = 2.5`$.
We test this prediction on the RC100 sample of Nestor Shachar et al. [75], comprising 100 massive star-forming disks spanning $`0.6 \le z \le 2.5`$ (33 disks at $`0.6 \le z \le 1.2`$ and 67 beyond $`z = 1.2`$).
All 100 disks lie below the $`10^{13}\ M_\odot`$ host-halo mass threshold under the halo masses that RC100 tabulates from a stellar-to-halo relation ($`10^{11.35}`$ to $`10^{12.8}\ M_\odot`$), while the relation of Moster, Naab, and White [76] places 5 of the lower-redshift and 16 of the higher-redshift disks above $`10^{13}\ M_\odot`$; we test both the full 100-disk sample and the 79-disk subsample.

At each disk's effective half-light radius, the measured circular speed sets the total acceleration $`g`$, from which Eq. (8) (evaluated at $`\delta_{\text{fv}} = 0.19`$ and $`a_0 = 0.976\times10^{-10}\ \mathrm{m\ s^{-2}}`$, between the two Hubble-constant constrained fits) predicts the baryonic share of squared circular speed, $`\mu(X)`$, purely from kinematics.
We compare $`\mu(X)`$ against RC100's kinematic mass-model baryon fractions (fitted alongside standard halos under priors centered on photometric stellar mass plus scaling-relation gas) and against two direct structural reconstructions built from RC100's tabulated masses (thin and thick exponential disks plus bulges), parameterizing scale evolution as $`a_0(z) = a_0(0)\ [H(z)/H_0]^n`$ alongside an optional common baryonic mass shift.

With baryonic masses held at their published values, RC100 disks favor the time-frozen scale ($`n = 0`$) over expansion-tracking evolution ($`n = 1`$):
* On RC100's decomposition, the frozen scale achieves $`\chi^2 = 156`$ against $`413`$ for a tracking scale ($`\Delta\chi^2 = 257`$), while the thin- and thick-disk reconstructions disfavor $`n = 1`$ by $`\Delta\chi^2 = 64`$ and $`47`$ (retaining penalties of 165, 46, and 32 in the three decompositions after excluding the 21 Moster-threshold disks).
* As expected physically, leverage comes overwhelmingly from the 67 disks at $`z > 1.2`$ where $`H(z) > 2H_0`$ ($`\Delta\chi^2 = 252`$ there versus $`4`$ across the 33 lower-redshift disks).
* Fitting the evolution index freely with published masses yields $`n = 0.03`$ (bootstrap 16th–84th percentile interval $`-0.08`$ to $`+0.14`$), consistent with no expansion-rate tracking (Figure 8) and supporting the identification that sets the mean renewal threshold by the matter-free constitutive set point rather than by the instantaneous residual strain.

![The baryons' share at the effective radius of the 100 RC100 disks, measured over the share that the law gives, against redshift, with the predictions of a frozen and a tracking scale](https://figures.tgtenev.com/tenev2026-dark-matter-effect-i/zenodo-v3/high-z-frozen-scale.svg)

**Figure 8.** The baryons' share of the squared circular velocity at the effective radius of each RC100 disk, as RC100's decomposition measures it, over the share that the boost law gives from the kinematics, in dex, against redshift.
Gray points are the disks with their errors, and black squares their weighted means in bins of redshift.
A blue line shows the law with its scale frozen, which predicts zero, and a vermilion line joins the means that a scale tracking the expansion rate, $`H(z)`$, predicts for the same disks.
A dotted line divides the 33 disks at redshift 0.6 to 1.2 from the 67 beyond.
Squares lie close to the frozen scale, a little below it, and well above the tracking scale at the higher redshifts.

Two high-redshift residuals remain open for direct rotation-curve refits.
First, at frozen $`a_0`$, RC100's inferred dark-matter fractions within the effective radius ($`1 - \mu`$) sit above our law's prediction across all three decompositions: by 0.07 to 0.08 in the 33 lower-redshift disks (2.7 to 3.6 standard errors) and by 0.05 to 0.08 in the 67 higher-redshift disks (2.6 to 4.6 standard errors).
Each decomposition keeps RC100's measured fraction and changes only the baryonic field from which the law predicts its own.
The offset echoes a 0.07 to 0.09 dex excess of KMOS3D's Tully–Fisher velocities at $`z \approx 0.9`$ over the law's [77] and a $`0.20 \pm 0.03`$ dark-fraction excess over the law's in JWST MSA-3D disks at $`z = 0.5`$ to $`1.7`$, against that survey's own decomposition [78].
Local SPARC residuals, by contrast, stay within 0.014 dex in the bins of Figure 5 at the matching baryonic fields of $`10^{-10.1}`$ to $`10^{-9.3}\ \mathrm{m\ s^{-2}}`$, where most of RC100's effective radii lie, so massive high-redshift samples cannot yet separate an effect of mass from one of redshift.
On RC100's decomposition, however, absorbing this offset requires a common baryonic mass shift of just 0.03 dex weighted (0.06 dex mean; 0.04 and 0.10 dex in the lower-redshift subset), within RC100's 0.11 dex median baryonic mass uncertainty (and the thin- and thick-disk baryon shares show no whole-sample offset), leaving falsification criterion F-I.2 of Table 4 untriggered.
Second, freeing both $`n`$ and a common mass shift simultaneously yields a preference for a scale *decreasing* with redshift ($`n = -0.80`$, bootstrap range $`-1.30`$ to $`-0.49`$, at a 0.07 dex mass shift, lowering $`\chi^2`$ from 147 to 132 for one extra parameter), so with the shift free the frozen scale is not the best fit.
Thin and thick disks give $`n = -1.20`$ and $`-1.15`$ for $`\Delta\chi^2 = 4.9`$ and $`4.4`$, or $`-0.53`$ [$`-0.88`$ to $`-0.24`$] and $`-0.15`$ [$`-0.42`$ to $`+0.07`$] without mass shifts.
In RC100's own decomposition the preference appears only when the masses shift as well, and there the 33 lower-redshift disks alone prefer $`n = +0.43`$ at published masses.
Because no identification of the model produces a falling scale at early epochs, fitting full high-redshift rotation curves directly under Eq. (8) with free per-galaxy baryonic masses is the clean next step, which would settle this preference and the offset alike.

### 5.4 Compact systems: the Solar System, wide binaries, globular clusters and ultra-faint dwarfs

Below the catchment length $`\ell_c`$, scale-selective coupling predicts Newtonian internal gravity, and four classes of Galactic compact system test this screen:

*The Solar System.* Planetary orbits lie orders of magnitude below $`\ell_c`$, keeping internal Solar System dynamics Newtonian in agreement with precision ephemerides that rule out unscreened MOND tails [9, 39].
While exponential hardening in Eq. (8) independently suppresses high-field residuals, the screen below the catchment length prevents the Sun's field from generating an internal stretch halo (rendering planetary orbits insensitive to the functional tail unless the screen itself failed, tested by F-I.7).

*Wide binary stars.* Both the Sun's crossover shell ($`r_0 \approx 0.038`$ pc, where solar gravity drops to $`a_0`$) and Solar-neighborhood wide binaries (separations 0.01 to 0.15 pc, where internal accelerations cross $`a_0`$) lie 200 to 20,000 times below the window of 30 to 200 pc for the catchment length.
Even at $`\ell_c = 30`$ pc, a $`10^4`$ AU binary retains only $`\sim 2\times10^{-3}`$ of its internal field in a line average from its edge and at most $`3\times10^{-6}`$ in a volume average.
Renewal throughout the Solar neighborhood is therefore governed by the Milky Way's ambient field ($`\sim 2\times10^{-10}\ \mathrm{m\ s^{-2}}`$ at the Sun), and the model stakes a *null prediction*: Newtonian relative velocities, contrasting sharply with the ~20 percent speed boost ($`G_{\text{eff}} \approx 1.4\text{–}1.5\ G`$) predicted by unscreened AQUAL and QUMOND under the Galactic external field.
Current analyses of Gaia's third data release (DR3) clash sharply: Chae [22] reports a boost consistent with MOND and Chae and Yoon [80] argue for a >3σ QUMOND-like boost even in quality-filtered subsamples, while Banik et al. [23] and Cookson et al. [79] find Newtonian gravity under tight quality cuts.
This makes wide binaries a live test (criterion F-I.6) turning on triple-star contamination and astrometric error modeling, and the null stands as a prediction stated before the question is settled.

*Galactic globular clusters.* Milky Way globular clusters provide a test of scale-selective coupling against *ambient rescaling*, the isotropic form of the ambient-stretch coupling (§4.1), in which the layer normals inside a cluster smaller than the catchment length wrap around the cluster's own field while inheriting the host Galaxy's stretch.
The inherited stretch rescales the cluster's effective gravitational constant, raising its dynamical mass-to-light ratio $`\Upsilon_{\text{dyn}}`$ relative to the Solar circle by $`P = \nu(\bar X(\ell_c))/\nu_\odot`$.
We evaluate $`\bar X(\ell_c)`$ as the sum of the cluster's boundary field at $`\ell_c`$ and the Milky Way's point-mass field, on MOND's simple function at $`1.2\times10^{-10}\ \mathrm{m\ s^{-2}}`$, and Eq. (8) at $`\delta_{\text{fv}} = 0.19`$ in its place shifts $`P`$ by up to about 7 percent.
Across outer-halo clusters $`P`$ climbs to 4–11 over the window (probed only via kinematic velocity dispersions rather than star-count mass models [29, 30] that assume stellar-population mass-to-light ratios).
Across 133 kinematically rich clusters from Baumgardt and colleagues [29, 30] having proper motions or at least 50 radial velocities (median ~700 velocities and proper motions per cluster, with remote NGC 2419 entering through our per-star Newtonian Jeans fit using velocities compiled in [29] and photometry from [81]), $`\Upsilon_{\text{dyn}}`$ shows no upward trend across factors of 3.2 to 6.2 in $`P`$ (Figure 9(b)):
* At $`\ell_c = 58`$ pc, regressing $`\log\Upsilon_{\text{dyn}}`$ on $`\log P`$ yields a slope of $`-0.20 \pm 0.08`$, rejecting the $`+1`$ slope of ambient rescaling.
* Profiled over stellar mass-to-light ratio ($`\Upsilon_\star = 1.90`$) and intrinsic scatter, the flat locus of the scale-selective coupling beats ambient rescaling by $`\Delta\ln\mathcal{L} = 60`$ to $`72`$ across $`\ell_c \in [58, 200]`$ pc, from the floor that the adopted fast edge sets to the ceiling of the catchment length ($`11`$ to $`18`$ across the 35 clusters beyond 8 kpc).
It likewise beats unscreened QUMOND boosts of 1.02 to 2.13, computed with its monopole and the Galaxy's flat rotation curve, and their positive slope by $`\Delta\ln\mathcal{L} = 14`$ (and five MOND external-field prescriptions giving slopes of $`+0.09`$ to $`+0.27`$ by $`\Delta\ln\mathcal{L} = 4.8`$ to $`29.0`$, alongside MOND's tension in NGC 2419 [81]).
* Since $`P`$ correlates with Galactocentric radius, masking a $`+1`$ rescaling slope astrophysically would require a fivefold outward drop in true stellar mass-to-light ratio (a free radial power law still leaves $`\Delta\ln\mathcal{L} = 13`$ to $`15`$), whereas Harris-catalog metallicities [82] permit at most a 1.4 to 1.75 decline from 0.7 to 96 kpc (and two-body evaporation acts in the opposite direction).
Capping radial gradients at the metallicity bound preserves $`\Delta\ln\mathcal{L} = 32.5`$ to $`62.6`$ ($`6.3`$ to $`14.5`$ beyond 8 kpc), while a metallicity trend of that size may give the mild $`-0.20 \pm 0.08`$ negative drift, 2.5σ below flat.

Among 21 remote outer-halo clusters with tabulated dispersions besides NGC 2419 (Figure 9(a)), whose internal and Galactic fields lie below $`a_0`$, Pal 4 and Pal 14 are Newtonian while five sparse systems (Crater, Pal 3, Pal 5, Pal 13, Sagittarius II) show dispersions 2.0 to 3.7 times star-count expectations [30].
With one stellar value fitted, the 21 clusters' slight $`\Delta\ln\mathcal{L} = 1.2`$ to $`3.6`$ lean toward rescaling reverses under ≤1 km/s of unresolved binary jitter, so they do not decide.
NGC 2419 displays a Newtonian radial dispersion profile [81] at the $`\Upsilon_{\text{dyn}} = 2.15`$ of our Newtonian Jeans fit (requiring a low $`\Upsilon_\star = 0.5`$ to $`1.4`$ under ambient rescaling at 58 to 200 pc).
Globular clusters thus strongly favor the scale-selective coupling and leave the first clause of F-I.9 untriggered.

![The globular-cluster test on dynamical mass-to-light ratios at the 58 pc floor that the adopted fast edge sets](https://figures.tgtenev.com/tenev2026-dark-matter-effect-i/zenodo-v3/gc-test-58pc.svg)

**Figure 9.** Dynamical mass-to-light ratios of the Milky Way's globular clusters against the factor $`P`$ of ambient rescaling at $`\ell_c = 58`$ pc, with the flat locus of the scale-selective coupling.
(a) Remote outer-halo clusters: measured dispersion ratios as filled circles, our Jeans fit of NGC 2419 as a filled triangle and star-count ratios as gray diamonds.
Dotted segments join the star-count ratios of the five sparse clusters to their higher dispersion-based ratios, and large diamonds mark clusters with no measured dispersion.
A dashed line marks the scale-selective coupling, flat at 2.16, the stellar ratio of 25 inner clusters of high acceleration, whose median $`P`$ is 0.69.
A rising solid line, $`3.15\ P`$, is the ambient-stretch coupling anchored on them, and a dotted line, $`1.8\ P`$, the same at a stellar value of 1.8.
(b) The 133 clusters with rich kinematics, open circles inside 15 kpc and filled beyond, with binned medians as open squares.
Their slope of $`-0.20 \pm 0.08`$ favors the flat fit at 1.90, dashed, over the rising coupling, $`2.26\ P`$, solid.

*Ultra-faint dwarf galaxies.* Ultra-faint dwarfs pose the sharpest empirical challenge to the screen below the catchment length.
Segue 1 and Reticulum II have circularized half-light radii near 21 pc [83] and 32 pc [84], below the 58 pc kinetic floor where the screen predicts Newtonian dynamics, yet exhibit velocity dispersions of $`3.7^{+1.4}_{-1.1}`$ km/s [27] and $`3.3 \pm 0.7`$ km/s [28], exceeding Newtonian baryonic values by over an order of magnitude ($`\Upsilon_{\text{dyn}} \approx 3{,}400`$ [27] and $`470`$ [28]).
Lowering $`\ell_c`$ cannot resolve this discrepancy: $`\ell_c`$ is a universal medium constant.
Dropping $`\ell_c`$ below Segue 1's 21 pc would unscreen Newtonian outer globular clusters of matching size such as Pal 14 (23.6 to 27.6 pc [29]), and placing $`\ell_c`$ between Pal 14 and Reticulum II (32 pc) would breach the 58 pc floor set by the adopted $`10^3`$ yr fast kinetic edge (even if observation alone permits a faster edge).
While standard cosmology places ultra-faint dwarfs inside dense cold-dark-matter subhalos, unscreened MOND, like our screened law, falls short in Segue 1 under the Galactic external field and invokes tidal heating, since ultra-faint dwarfs nearly fill their MOND tidal radii [9, 85].
Because our screened law generates zero dark potential well at 30 pc, these dispersions remain unexplained unless inflated by over an order of magnitude through tidal disruption or binary orbital motion.
They stand as the primary empirical challenge to either the screen below the catchment length or the galactic-scale uniformity required of dark sessile mass (§2.1), and they hold the large-amplitude clause of F-I.9 open pending multi-epoch radial-velocity confirmation of dynamical equilibrium.

## 6. Synthesis and discussion

### 6.1 Parameter economy and comparison with other physical accounts

From a single steady kinetic balance, threshold renewal derives the galactic boost law's exact $`-1/2`$ deep-MOND exponent, its transition shape, a time-frozen acceleration scale tied to the de Sitter floor through two identifications, its nonlinear field equation, which is AQUAL on the aligned state and gives linear-order optical equality, and small-scale Newtonian screening below the catchment length.
Across galactic rotation curves, this renewal boost accounts for the dark-matter effect without invoking a second dark source.

The theory achieves this explanatory reach with a single fitted constant, the acceleration scale $`a_0`$, which sets the free volume at $`\delta_{\text{fv}} \approx 0.19`$ through Eq. (11).
It is built on a transparent three-tier hierarchy of physical premises:

*Foundational core.* Four postulates govern the system: the Threshold Renewal postulate introduced here alongside the inherited Background Datum [25], inclusion, and lapse postulates [26] of the Cosmic Fabric Model, operating within the stated requirements of the three-sector composite architecture and its parameter-free self-noise closure (§2.2, §4.2).
Five universal constitutive identifications underpin every result: sector selectivity, layer-wise domain renewal, the incoherence premise, a shared local transmission law for both metric potentials, and the conductivity interpretation (with gravitational lensing's exclusion of physical ruler stretch supporting the last two by elimination in §3.4).

*Regime-specific identifications.* Seven targeted identifications govern specific physical regimes, and observations select or favor several of them.
Identifying the catchment length with the telegraph length $`c\tau_c`$ and setting the mean threshold to the per-axis share of the constitutive set point ($`\kappa = 1`$) cancel the unknown set point out of $`a_0`$ and freeze the scale across cosmic time, which high-redshift disks support (§5.3).
Scale-selective field coupling yields the Newtonian screen below the catchment length and the wide-binary null prediction; planetary ephemerides select it over anisotropic ambient stretch (§4.1), while Galactic globular clusters strongly select it over isotropic ambient rescaling (§5.4).
Beyond spherical symmetry, layer alignment yields exact AQUAL dynamics, and the flux rule, favored over gradient alignment by the inner kinematics of moving galaxies (§5.2), makes the aligned state an exponentially stable fixed point in a uniform axis background.
Finally, layered buildup governs the buildup times of unlayered fabric (§4.1), and marginal free-volume organization links $`\delta_{\text{fv}}`$ directly to interfacial avalanche amplification (§4.2).

*Modeling baselines, conventions, and consistency bounds.* As a matter of principle that leaves all galactic numbers unchanged here (and is grounded by identification in Paper II), the law assumes that the strain of sessile mass stays out of the renewal drive.
Our empirical evaluations adopt the Planck 2018 de Sitter rate, the scale relation and algebraic form imposed in baseline rotation-curve fits, a round $`10^3`$ yr fast kinetic edge, and the $`10^{13}\ M_\odot`$ host-halo mass threshold that Paper II selects.
They also rest on explicit analytical conventions (a one-$`\ell_c`$ contrast window, the $`\sqrt{2}`$ hardening-onset mark, and half-light-radius screening comparisons).
The remaining inputs are consistency estimates (bracketing $`\ell_c`$, sub-$`\ell_c`$ field dilution, the drive's match to the local field beyond 1 kpc, a 3 kpc locality ceiling on $`\ell_c`$, a bound on standing-stretch self-gravity, unattenuated strain transfer across folds, and fitting the $`2A^2`$ mean-field avalanche cutoff within an $`\ell_c^3`$ volume).

Statement 1 of the Threshold Renewal postulate draws directly on established athermal mechanics in disordered and transforming solids.
Because no laboratory solid grows by two-way exchange with a four-dimensional fluid, each material counterpart realizes an individual constitutive mechanism rather than the composite fabric as a whole, and the postulate that unites them remains a postulate.
The mechanisms are thermal undercooling in martensitic steels [47], local shear yielding in amorphous solids above a threshold that some elastoplastic models redraw after each yield [86], a new yield energy drawn from an exponential tail in soft glassy rheology [87], uniaxial stress rafting in superalloys [50], and exponential contact-force tails at bead-pack walls [88].
Each matches only in part, since steels transform once on cooling, glasses yield under applied shear, superalloy rafts and martensite plates form under applied stress or undercooling rather than a nonlocal contrast, and at a bead pack's wall the exponential law governs forces rather than thresholds.
This leaves the $`1/3`$ per-axis factor rooted purely in three-dimensional strain geometry rather than thermal energetics, since the mean threshold's counterparts are thermal or energetic scales and not dimensionless strains.
No single laboratory solid combines both averages of the scale-selective coupling at one length in a static field.
Condensed-matter physics illuminates both rate-independent threshold guidance and the condition behind the $`-1/2`$ deep-MOND exponent.
In Koistinen and Marburger's law for martensitic steel [47], the transformed fraction $`1 - e^{-0.011\ \Delta T}`$ depends solely on undercooling $`\Delta T`$ (in kelvin) independent of hold time, just as the guided share $`\phi`$ depends solely on the dimensionless drive.
Equally instructive is condensed-matter rheology's warning about zero-load threshold depletion: in driven elastoplastic models of amorphous solids [86], persistent shear depletes blocks near instability so that the distribution of local distances to yield vanishes as a power law near zero, a depletion that in Eq. (9) would steepen the deep-MOND exponent past the measured $`-1/2`$.
Threshold renewal avoids zero-load depletion because continuous exchange re-lays fresh domains and draws an independent threshold for each comparison, just as soft glassy rheology draws a fresh trap depth after each activated hop [87].
Any threshold density finite at zero contrast guarantees the exact $`-1/2`$ deep exponent; neither the exponential tail nor the geometric choice of $`\kappa`$ is fine-tuned to manufacture MOND, since the exponential tail governs only high-field hardening and the logarithmic divisor of Eq. (10), while rotation curves leave the discrete menu of $`\kappa`$ open (§5.1).

Comparing threshold renewal against the four prior physical accounts of the galactic acceleration regularity highlights how each handles the scale, the functional shape, lensing, and small systems:
* *Vacuum and horizon accounts:* Milgrom's vacuum-inertia proposal [11] attributes inertia to quantum vacuum radiation in de Sitter space (leaving general nonlinear motions and the microscopic mechanism open, yielding the deep exponent for linear acceleration without a circular-orbit interpolation function, and treating neither small systems nor lensing).
Evaluated at $`H_0 = 67.4`$ and $`73`$ km/s/Mpc, its nominal scale $`2cH_{\rm dS}`$ is 9.0 to 9.8 times the empirical $`1.2\times10^{-10}\ \mathrm{m\ s^{-2}}`$, a ratio that the source does not evaluate.
Verlinde's emergent gravity [12] models dark energy as an elastic medium with glassy memory and zero adjustable parameters and draws the exponent from the elastic energy of the residual strain (leaving cosmological evolution and galaxy lensing calculations open, and deriving a point-mass relation rather than a law, with an estimate for isolated spherical systems).
Its horizon scale $`a_M = cH_0/6`$ ($`1.09`$ and $`1.18\times10^{-10}\ \mathrm{m\ s^{-2}}`$ at the two Hubble constants) sits 1.6σ to 2.7σ above our constrained scales of $`(0.973 \pm 0.074)`$ and $`(0.981 \pm 0.075)\times10^{-10}\ \mathrm{m\ s^{-2}}`$ (and 0.5σ to 1.6σ above the $`1.05\times10^{-10}\ \mathrm{m\ s^{-2}}`$ empirical-function fit under matching priors).
While Milgrom [89] proved that any weak-field scale-invariant modification inherits the $`-1/2`$ exponent by symmetry, renewal kinetics supply what scale symmetry alone leaves undetermined: the full transition curve and the quantitative tie to $`cH_{\rm dS}`$.
* *Dark-medium accounts:* Both take the scale from observation.
Gravitational polarization (Blanchet [13]; Blanchet and Le Tiec [14, 15]) reproduces AQUAL dynamics and general-relativistic lensing in the MOND potential by embedding dipolar dark particles governed by a free phenomenological internal potential $`W`$ (whose naturalness links $`\Lambda \sim a_0^2/c^4`$, leaving small systems open).
Superfluid dark matter (Berezhiani and Khoury [16]) condenses ~1 eV axion-like particles in galactic halos (leaving particle mass, self-couplings, finite-temperature corrections, and an explicit photon-lensing coupling free) and inserts a chosen $`3/2`$ fractional power into its phonon Lagrangian to produce MOND inside halo cores, Newtonian dynamics near the Sun and lensing through a further coupling.
In threshold renewal, a non-vanishing zero-contrast threshold density replaces that postulated $`3/2`$ action power, and the boost is a kinetic boost of space itself rather than the response of a particle condensate.
Renewal also sets the one-parameter curve of Eq. (8) and the set-point-free scale of Eq. (10), and it introduces a screen below a catchment length of 30 to 200 pc, absent from standard AQUAL [19] and QUMOND [20].
No criterion in Table 4 yet tests the onset of the high-field hardening.

On aligned layers our model reduces directly to AQUAL (reading $`\mu = 1/\bar\ell'`$ as series laminate conductivity where Blanchet [13] reads gravitational permittivity), inheriting AQUAL's successes and challenges [9] across elliptical-galaxy Faber–Jackson scaling and strong galaxy lensing ($`\Psi = \Phi`$) alongside its three-dimensional thin-disk midplane suppression (pending multi-source derivation of Eq. (12)), while screening the Solar System by spatial size rather than interpolation-tail tuning.
Modified-inertia proposals [90] evade disk midplane suppression at the cost of leaving the gravitational potential unmodified and light deflection undefined.
Unlike Bekenstein's TeVeS [17] (whose multi-field metric couplings were ruled out by GW170817 [91]) or Skordis and Złośnik's aether-scalar-tensor theory [18] (which satisfies wave-speed bounds and fits microwave-background peaks via auxiliary dust-like fields), our composite fabric introduces zero extra propagating fields, and it recovers linear-order optical equality from one shared, identified local constitutive law rather than through added fields.
This paper makes no claim on the microwave background.
Within standard cold-dark-matter cosmology, hydrodynamical simulations reproduce the mean locus of the radial-acceleration relation through baryonic feedback [92, 93], while reproducing its small intrinsic scatter and universal acceleration scale remains a challenge [4, 9].

Finally, empirical studies of $`a_0(z)`$ evolution, where phenomenological $`H(z)`$-coupled models predict $`a_0(z) \propto H(z)`$ [94], bear on our high-redshift test in §5.3.
Ciocan et al. [95] report $`a_0 \approx 2.38\times10^{-10}\ \mathrm{m\ s^{-2}}`$ near $`z \approx 1`$, about twice the local value and close to what a tracking scale gives there, while Vărăşteanu et al. [96] find no evolution below $`z = 0.1`$ within a uniform H I survey and trace apparent rises relative to SPARC to cross-sample selection biases.
At $`0.6 \le z \le 1.2`$ RC100 separates frozen and tracking scales by only $`\Delta\chi^2 = 4`$ before excluding $`H(z)`$ tracking at $`z > 1.2`$, so the conflict with Ciocan et al. is weak and may lie in baryonic decomposition differences near $`z \sim 1`$.

### 6.2 Research directions and the falsification criteria

Three foundational derivations and four empirical tests define the forward research program, while ten explicit criteria in Table 4 test and potentially falsify the theory.

*Composite mechanics of the three sectors.* A microstructural theory of the composite fabric must derive sector selectivity, the coarse-grained transmission tensor $`C^{ij}`$, and the shared local law for $`\Phi`$ and $`\Psi`$ from an explicit lattice network, proving unattenuated transfer of matter-induced strain across crimped layers (since suppressed transfer would drop lensing toward half the dynamical mass).
It must derive the loose-packing sign of roughening from first principles (showing that natural-density deficits pinned in the shear continuum outweigh any orientational compaction), together with $`K_0 = -\tfrac43\mu_0`$, a zero-stiffness orientational template, free volume pinned in a sector without independent wave modes, a unit's exterior Eshelby field and transient strain, and a rigorous upper bound on standing-stretch self-gravity.
On the amorphous lattice of cells, it must lock electromagnetic and gravitational wave speeds to the shear continuum's $`c`$ (keeping cell inertia proportional to stiffness across roughening states) and connect the lattice's zero-frequency modes to static orientational conductivity.
It must also determine the transverse momentum constraint, off-alignment momentum exchange around moving sources, and the exact order-unity coupling factors of the Ising disorder margin.

*The microscopic renewal event.* An event-level theory must identify the strain-signal mediator, derive the telegraph length and exponential threshold distribution (turning the $`\kappa = 1`$ per-axis mean into a theorem), and establish coherent whole-domain renewal, domain size, threshold independence, scale selectivity, and multi-event crimp accumulation.
It must likewise derive flux-normal layer deposition, test global stability against rigid halo translations, and account for the sub-degree alignment precision required in deep galactic outskirts.
There a layer tilt $`\beta`$ raises the conductivity along the field to $`\cos^2\beta/\bar\ell' + \bar\ell'\sin^2\beta`$, requiring smoothings to align within $`0.2^\circ`$ to $`0.7^\circ`$ of local flux so as not to trim by more than 10 percent the boosts of 90 and 28 predicted ~620 and ~190 kpc from an isolated galaxy of baryonic mass $`10^{10.57}\ M_\odot`$.
Forward calculation of the avalanche amplification $`A`$ (alongside efficiency, bias $`b`$, and gross rate $`\Gamma`$) on an explicit unit model would then predict $`\delta_{\text{fv}}`$ ab initio via Eq. (19), converting the fitted 0.19 into a prediction.

*The field equation beyond one spherical body.* Extending the hyperplate bending derivation of Poisson's equation past a single spherical mass requires resolving nonlinear superposition: because membrane bending strain is quadratic in transverse slope, bending strains do not superpose linearly across a galactic disk, and spherical bending strain $`r\Phi'/c^2`$ diverges from lapse strain $`-\Phi/c^2`$ wherever rotation curves flatten.
Recovering the multi-source linear source operator therefore requires an in-plane dilatation where potentials depart from Keplerian falloff, either from a gradient stiffness of the microstructure (testable outside flattened disks and via outer weak lensing of isolated galaxies) or by formulating the readout directly through the relativistic slice constraints.
Around galaxies, interfacial relaxation within $`\tau_c`$ also deposits a neutral strain $`\varepsilon_n \sim 10^{-6}`$ (1 or 3 times the volumetric lapse strain depending on interfacial coupling [25, Sec. 6.1]) whose conductivity contribution is $`\mathcal{O}(\Phi/c^2)`$ by estimate, to be settled by explicit galaxy and cluster solutions with the exchange responding to the dilation or to the force.
Completing the relativistic field theory also requires deriving cosmological expansion terms in both slice constraints (testable against structure growth and integrated Sachs–Wolfe correlations), writing out the explicit nonlocal sub-$`\ell_c`$ operator with its well-posedness and conservation laws, and deriving post-Newtonian orbits around moving bodies in the local matter-flow frame to test the bounds on the preferred-frame parameters $`\alpha_1`$ and $`\alpha_2`$.

*Decisive empirical observations.* Four targeted measurements would resolve the open empirical tensions identified in §5:
1. *Flattened disks and the scale relation:* Offsetting the part of the three-dimensional midplane suppression unshown by current SPARC curves would require a physical oblate-disk rise in $`a_0`$ of 17 to 28 percent (sized by the 0.06 dex rms departure, or 8 to 13 percent sized by the 0.03 dex mean, since deep fields scale as $`\sqrt{a_0}`$).
That unshown part is 55 to 90 percent of the full operator departure, and all these figures hold at the conventional stellar normalization and 0.10 dex priors.
The rise would be larger where vertical fields exceed radial ones, potentially arising from oblate counting-factor geometry, local threshold shifts, or orbital crossing times across $`\ell_c`$.
External calibrations of 3.6 μm stellar mass-to-light ratios and flaring gas scale heights independent of rotation curves, paired with distance- and inclination-free dimensionless disk diagnostics [97] and fits with external distances, would adjudicate the three-dimensional disk operator.
Such calibrations, or gas-rich dwarf Tully–Fisher anchors, would also narrow the unconstrained scale-relation product $`\mathcal{D}\ln(1+\delta_{\text{fv}}) = 1.5 \pm 0.6`$ (a clustered uncertainty, with a bootstrap 68 percent interval of 1.0 to 2.1), a measurement whose limits SPARC's correlated residuals and the treatment of mass-to-light ratios and distances set.
2. *High-redshift rotation curves:* Fitting full spatially resolved RC100 rotation curves directly under Eq. (8) with free baryonic masses would decide both the 0.05 to 0.08 dark-fraction offset at $`z = 0.6\text{–}2.5`$ and the falling scale that these disks prefer when the masses shift.
3. *Sub-screen equilibrium kinematics:* Multi-epoch radial-velocity monitoring of Segue 1, Reticulum II, and the five high-dispersion remote globular clusters would separate binary jitter and tidal disruption from true dynamical equilibrium, deciding whether ultra-faint dwarfs challenge the screen below the catchment length or the uniformity of dark sessile mass and tightening the lower bound that the compact systems alone place on $`\ell_c`$.
4. *The outer limit of the law and cosmic-web lensing:* Galaxy-galaxy weak lensing of isolated galaxies beyond rotation-curve radii and cosmic-shear measurements would test the outer limit of the boost law, which Paper II [32] treats, and the exclusion of sessile mass from the drive, on which Paper II builds its treatment of the mass beyond bodies.

**Table 4.** *The falsification criteria of the boost law, its screen and its kinetics, with the part of the model that each would rule out and its status.*

| Criterion | Finding, and the part of the model it would rule out | Status |
|---|---|---|
| F-I.1 | a non-analyticity in the transition of the radial-acceleration relation, which would rule out the smooth kinetic crossover | not triggered, since the binned residuals of Figure 5 show no break across the transition |
| F-I.2 | a confirmed redshift drift of $`a_0`$, which would rule out the scale's constancy | not triggered by a scale that tracks the expansion rate, which §5.3 disfavors on RC100's disks; the falling scale that those disks prefer with the masses shifted, and the rise that Ciocan et al. [95] report, stay open |
| F-I.3 | a two-constant fit with mass-to-light ratios calibrated outside the rotation curves that excludes the scale relation at 3σ, which would rule out the two identifications beneath the scale | untested, since no calibration outside the rotation curves yet reaches the precision that the test needs |
| F-I.4 | a shear continuum with a state denser than its uniform saturated one, or an orientational sector with a state denser than the template, which would rule out the loose packing of roughening in general | a criterion on the microstructure theory; the sign rests on the density requirements of §2.2, which that theory must derive |
| F-I.5 | a baryonic Tully–Fisher slope other than 4 in gas-rich dwarfs, which would rule out the deep limb, $`v^4 = (a_0/s)\ GM`$ | not triggered |
| F-I.6 | a confirmed wide-binary anomaly of MOND's sign, which would rule out the screen below the catchment length | open and contested over contamination and multiple stars [22, 23, 79, 80]; the model predicts a null |
| F-I.7 | an ephemeris anomaly softer than quadratic, an excess whose fractional size falls more slowly than $`X^{-2}`$, as the $`1/X`$ tail of MOND's simple function does, which would rule out the screening of the Sun's crossover shell with the hardening | not triggered |
| F-I.8 | a residual excess in dated disturbed galaxies that decays far slower than $`3\times10^5`$ yr, which would rule out the kinetic window that the self-noise closure bounds. A calibration of the free volume outside 0.17 to 0.21, independent of the mass-to-light ratios, would rule out the scale relation at the fitted scale, and with it the amplification of about 55 | untested; the time-domain clause rests on disturbed disks, since merging clusters lie above the mass threshold, and SPARC's quality split of §5.2 shows no excess scatter |
| F-I.9 | globular-cluster ratios rising with the ambient stretch, which would rule out the scale-selective coupling. At large amplitude, a boost of two or more in a compact system below the catchment length, confirmed to be in equilibrium, would rule out the coupling, the screen or the uniformity of the dark sessile mass | the first clause not triggered, with a slope of $`-0.20 \pm 0.08`$ against $`+1`$, and five faint remote clusters open until velocities over several epochs separate binaries. Segue 1 and Reticulum II meet the large-amplitude clause on their face, and it stays open until their equilibrium is confirmed |
| F-I.10 | a confirmed systematic mismatch, at linear order inside a body's boosted region, between the masses that galaxy-scale lensing and orbits infer, $`\Psi \neq \Phi`$, which would rule out the shared local law and the conductivity interpretation | not triggered, since weak lensing round isolated galaxies extends the radial-acceleration relation of the rotation curves to accelerations about a hundred times lower [7, 8]; Paper II [32] treats where a body's boost ends |

### 6.3 Conclusion

In the open-system Cosmic Fabric Model, a continuously growing elastic space produces the galactic dark-matter effect as a steady constitutive pattern maintained by interfacial renewal.
From four postulates, adding the Threshold Renewal postulate to the three inherited postulates of the fabric, together with requirements on a three-sector composite architecture and twelve constitutive identifications with laboratory behaviors of ordinary solids, we have derived the renewal growth boost law, its nonlinear field theory, and its relaxation kinetics.
Because aligning renewal events occur in linear proportion to weak gravitational fields, the law yields the exact $`-1/2`$ deep-MOND exponent and a one-parameter transition curve equal to MOND's simple function tempered by an exponential high-field hardening that the free volume sets.
Two constitutive identifications eliminate the unknown interfacial set point to tie the frozen acceleration scale directly to the de Sitter expansion floor, while the set point itself governs the spatial catchment length below which compact systems retain bare Newtonian internal gravity.
On aligned layers the folded material path yields exact AQUAL dynamics, with one local transmission law guaranteeing equal lensing and dynamical masses at linear order across both static and time-varying fields.

Empirical tests support the law's core predictions and bound it.
On the 153 SPARC rotation curves, the one-parameter algebraic relation agrees with the empirical radial-acceleration function to 0.009 dex rms and leads MOND's simple function by 1.6σ at $`a_0 = 0.97\times10^{-10}\ \mathrm{m\ s^{-2}}`$ (about $`cH_0/7`$), setting a glass-like free volume near 0.19 through the scale relation, which unconstrained two-parameter fits meet within 0.9σ to 1.0σ.
At redshifts 0.6 to 2.5, RC100 disks favor the predicted time-frozen scale over $`H(z)`$ tracking ($`\chi^2 = 156`$ versus $`413`$), leaving a 0.05 to 0.08 dark-fraction offset, which, in RC100's own decomposition, a common baryonic mass shift within the 0.11 dex median mass uncertainty absorbs.
With the masses shifted freely, these disks prefer a scale that falls with redshift.
Within the Milky Way, 133 globular clusters rule out isotropic ambient rescaling ($`\Delta\ln\mathcal{L} = 60`$ to $`72`$) in favor of the scale-selective coupling, and the model predicts a Newtonian null in Gaia's wide binaries, the screen's open test.
Two further regimes remain open.
In flattened disks, the 0.06 dex rms midplane suppression inherent to three-dimensional modified-gravity Poisson operators leaves the full solution trailing the algebraic form by 1.7σ to 2.0σ, and MOND's simple function, both solved in full, by up to 2.7σ at conventional stellar priors.
The penalty drops below 1σ globally at 20 percent higher stellar normalizations, while 1.9σ to 2.3σ of residual-slope tension remains and the algebraic $`\chi^2`$ rises.
Below the 58 pc kinetic floor, the high velocity dispersions of ultra-faint dwarfs, the main challenge to the screen, await multi-epoch confirmation of equilibrium.
External calibrations of stellar mass-to-light ratios independent of rotation curves, paired with a forward microstructural derivation of the avalanche amplification $`A \approx 55`$, are the next decisive steps.

## Data and code availability

Every test reported here is scripted.
The modeling and analysis code and its data are deposited on Zenodo [98], with an index that maps each result to its code, the solutions of the field equation and the fit and reduction outputs.
It holds the fit outputs across all sixteen systematic treatments and with the stellar priors centered 10 and 20 percent higher.
It also holds a second implementation of the fit machinery, which reproduces the fit, and the data plotted in Figures 5 to 7.
It holds the computation behind Table 1's entries for the groups, the cluster cores and the web, on the Planck 2018 background, with the sources of the public data it reads.
It holds the tests of the scale at high redshift, whose code also gives the points of Figure 8, with the sources and checksums of the tables of RC100 [75], MSA-3D [78] and KMOS3D [77, 99] that they read.
It redistributes the public SPARC dataset of Lelli, McGaugh, and Schombert [1] under its CC BY 4.0 license.
The globular-cluster database of Baumgardt and colleagues [29, 30] and the 2010 Harris catalog [82] are not redistributed, and the deposit records their sources, retrieval dates and checksums.
Since the data plotted in Figure 9 copy values from that database, the deposit holds the code that computes them, and the galaxies' velocities for the test of §5.2, read from SIMBAD and VizieR, are recorded by their queries.

## Acknowledgments

The author declares that no external funding was received for this study.
This work has made use of the SIMBAD database and of the VizieR catalogue access tool, both operated at CDS, Strasbourg, France.
In accordance with research-integrity guidelines on the use of artificial-intelligence tools, the author discloses the following use, which does not meet the criteria for authorship.
Claude, an artificial-intelligence model made by Anthropic, was used under the direction of the author to assist in the development and internal review of this work.
This assistance included working derivations and analyses under iterative direction, implementing and running the model fits and the tests against the SPARC, high-redshift and globular-cluster data, and generating the figures.
It also included drafting and revising portions of the manuscript text.
The core physical thesis, the Cosmic Fabric Model, the Threshold Renewal postulate, and all research directions and decisions are the author's own or those of the author's coauthors of [25, 26, 36].
The author critically evaluated, tested and verified all AI-assisted derivations, analyses and text, made all research and editorial decisions, and maintains full ethical and legal accountability for the accuracy, originality and integrity of the presented work.

## Appendix A. The field theory's derivations

### A.1 The conductivity tensor, its covariant form and its homogenization

For three general principal stretches $`\bar\ell'_1`$, $`\bar\ell'_2`$, and $`\bar\ell'_3`$ of the folded material path, series and parallel path counting (§3.2) along each principal axis yields principal conductivities $`\bar\ell'_2\bar\ell'_3/\bar\ell'_1`$ and cyclic permutations; arbitrary positive stretches could generate any symmetric positive-definite tensor.
Layer-wise deposition, however, folds material path solely along the layer normal $`\hat n`$ while leaving both transverse stretches at unity, setting $`C^{ij}`$ entirely through one scalar stretch $`\bar\ell'`$ and one unit normal $`\hat n`$.
Evaluated on a material metric $`\bar g_{ij}`$ with principal eigenvalues $`(\bar\ell'_a)^2`$, the covariant inclusion postulate of Tenev and Horstemeyer [36] reduces directly to Eq. (6) via the Voss–Weyl divergence identity, $`\bar\nabla_i V^i = \bar g^{-1/2}\ \partial_i(\sqrt{\bar g}\ V^i)`$, applied to $`V^i = \bar g^{ij}\partial_j\varepsilon`$.
Multiplying through by $`\sqrt{\bar g}`$ identifies the ruler density $`\hat\rho = \rho\sqrt{\bar g}`$ and the path-count conductivity tensor $`C^{ij} = \sqrt{\bar g}\ \bar g^{ij}`$; because enclosed mass $`M = \int\hat\rho\ d^3x = \int\rho\ dV`$ is invariant, the two formulations are mathematically identical.

Continuum homogenization across the crimped microstructure yields the exact same tensor.
Under the incoherence premise, roughening increases material path along $`\hat n`$ to $`\bar\ell'`$ per unit ruler distance, stored as stress-free, displacement-free crimp within the orientational sector so the ruler metric stays flat.
Coarse-grained over many domains, unfolded material conducts static strain with unit specific conductivity, and a slab of unit ruler area and thickness $`d`$ along $`\hat n`$ encloses material path volume $`\bar\ell' d`$:
* Flux crossing the slab normal to the layers traverses path length $`\bar\ell' d`$ in series, giving axial conductivity $`1/\bar\ell'`$ (the harmonic mean and lower Wiener bound [42]).
* Flux running parallel to the layers traverses unit ruler length across a parallel material cross-section of $`\bar\ell'`$, giving transverse conductivity $`\bar\ell'`$ (the arithmetic mean and upper Wiener bound).

Photometric ruler density $`\hat\rho`$ enters unchanged and clock lapse transfers directly up to $`\mathcal{O}(10^{-6})`$ metric corrections.
Reduced axial conductivity thus stems purely from series path length rather than mechanical unbending of folds (substantial unbending compliance would distort the transition curve away from the 0.009 dex rms match of Eq. (8) to the empirical radial-acceleration function).
This homogenization rests on the incoherence premise, sector selectivity, and scale-selective coupling, closed by $`\bar\ell' = \nu(X)`$ and the axis relaxation of Appendix A.2 (with the variation of the averaged tensor between volumes at most 1.3 percent in §4.2).

Three physical limits verify Eq. (6): as $`\bar\ell' \to 1`$, $`C^{ij} \to \delta^{ij}`$ and $`\hat\rho \to \rho`$, recovering Poisson's equation; in vacuum ($`\hat\rho = 0`$), $`\varepsilon \equiv 0`$ solves Eq. (6) for any crimp distribution, confirming zero stretch self-gravity [36]; and over a sphere ($`\hat n = \hat r`$, where transverse terms drop out on the aligned state), Gauss's law yields $`\Phi' = \bar\ell'\ g_N`$, recovering Eq. (7).

### A.2 Well-posedness and the stability of the alignment

Because static acceleration $`-\nabla\Phi`$ is an exact gradient, test-particle orbits are conservative.
Treating $`\bar\ell'`$ and $`\hat n`$ as internal state variables evolving on renewal timescales renders Eq. (12) at each instant a linear elliptic partial differential equation for $`\Phi`$ with eigenvalues $`1/\bar\ell'`$ and $`\bar\ell'`$, positive and bounded wherever $`\bar\ell'`$ is bounded so uniform elliptic regularity guarantees existence and uniqueness.
In the static aligned limit of Eq. (13), the linearized operator eigenvalues $`\mu > 0`$ and $`d(X\mu)/dX > 0`$ remain strictly positive for all $`X > 0`$, ensuring ellipticity everywhere outside isolated field nulls.

Off alignment, stored layer axes strongly channel the potential gradient: flux crossing $`\hat n`$ at angle $`\chi`$ tilts the potential gradient to $`\arctan(\tan\chi/\bar\ell'^2)`$ from $`\hat n`$, just $`0.6^\circ`$ for $`\chi = 45^\circ`$ at $`\bar\ell' = 10`$.
In a uniform axis background surrounding a point mass, gravitational flux points radially, so a single smoothing under the flux rule (§3.3) snaps $`\hat n`$ onto $`\hat r`$, making radial alignment an exponentially stable fixed point analogous to conjugate-force alignment in continuum damage mechanics [48].
Global stability against rigid translation of an entire radial pattern remains open, as both field and flux bend along displaced axes beyond ~2 body radii, erasing under 1 percent of the offset per smoothing.
Around a sphere translating steadily at speed $`v`$, first-order perturbation theory under the flux rule yields a spatial lag of $`(0.85\text{–}0.92) \times 2vT`$ that does not grow with radius, confirmed within 10 percent outside the body by full nonlinear relaxations.
Across a freshly smoothed uncrimped lamina ($`C = 1`$), continuity of normal flux and tangential gradient tilts the interior gradient to $`\arctan(\tan\chi/\bar\ell')`$; consequently, an interior gradient rule corrects only $`1/\bar\ell'`$ of a misalignment per smoothing and accumulates a logarithmic trail $`2vT\bar\ell' \times \tfrac12\ln(R_{\text{out}}/r)`$ (§5.2), while an exterior coarse-grained gradient rule corrects only $`1/\bar\ell'^2`$ and trails linearly with halo radius.

### A.3 The spatial potential and fields that change

In static fields $`\Psi = \Phi`$ holds identically (§3.4), yielding the linearized spherical metric of Eq. (15) for any baryon and stretch profile.
When baryons move and $`C^{ij}(t, \mathbf{x})`$ evolves, applying Eq. (6) instantaneously on each spatial slice preserves $`\Psi = \Phi`$, and differentiating $`\partial_i(C^{ij}\partial_j\Psi) = 4\pi G\hat\rho`$ in time alongside matter continuity $`\partial_t\hat\rho + \partial_i J^i = 0`$ gives $`\partial_i[\partial_t(C^{ij}\partial_j\Psi) + 4\pi G J^i] = 0`$.
This sets the longitudinal momentum constraint directly as $`\partial_t(C^{ij}\partial_j\Psi)_L = -4\pi G J^i_L`$, reducing to linearized General Relativity when $`C^{ij} = \delta^{ij}`$.
In the phantom dark-matter representation of Eq. (14), anomalous mass conservation is maintained automatically by a bound polarization current $`-\partial_t P^i`$ with $`P^i = (\delta^{ij} - C^{ij})\partial_j\Phi/(4\pi G)`$, leaving solely the transverse curl part open.

## Appendix B. The fits to the rotation curves and the test of the layer's direction

### B.1 The profile likelihood and the variants of the fit

Rescaling galaxy distance by $`f = D/D_{\text{cat}}`$ scales luminosity as $`D^2`$ and radius as $`D`$, leaving $`g_{\text{bar}}`$ invariant point by point while scaling $`V_{\text{pred}}`$ by $`\sqrt f`$; rescaling inclination scales $`V_{\text{obs}}`$, $`\sigma_V`$, and the five-percent velocity floor identically by $`\sin i_{\text{cat}}/\sin i`$.
Both geometric nuisance parameters therefore enter the velocity residual through a single combined factor $`q`$:

$$\chi^2_{\text{pt}} = \big(V_{\text{obs}} - q\ V_{\text{pred}}\big)^2/\sigma_{\text{pt}}^2, \qquad q = \sqrt{f}\ \frac{\sin i}{\sin i_{\text{cat}}} \quad (B1)$$

reducing each galaxy's inner fit to a profile optimization over $`\Upsilon_d`$ and $`q`$ (plus $`\Upsilon_b`$ when a bulge is present).
At each trial $`q`$, the galaxy objective adds the minimum prior penalty required to partition $`q`$ between $`f`$ and $`i`$:

$$\chi^2_{\text{prior}}(q) = \min_{i}\Big[\Big(\frac{f - 1}{\sigma_f}\Big)^2 + \Big(\frac{i - i_{\text{cat}}}{\sigma_i}\Big)^2\Big], \qquad f = \Big(\frac{q\ \sin i_{\text{cat}}}{\sin i}\Big)^2 \quad (B2)$$

where $`\sigma_f`$ and $`\sigma_i`$ are the catalog distance and inclination uncertainties, with the minimum found by a golden-section search bounded within four catalog standard deviations (across the 153 galaxies, median fitted shifts under baseline functions stay well inside priors at $`f = 0.985`$ to $`1.002`$ and $`\Delta i = -0.15^\circ`$ to $`-0.10^\circ`$).
Per-galaxy optimization starts from a coarse grid, refines every local minimum, and iterates until successive passes change the objective by under $`10^{-7}`$.
Once summed galaxy profiles converge across trial scales, parabolic interpolation in $`\log a_0`$ gives the best-fit scale for each interpolation function; our constrained fit steps $`\delta_{\text{fv}}`$ from 0.05 to 0.45 in increments of 0.01 and locates the minimum along Eq. (11) via a three-point parabola.
Square-root and unconstrained two-constant fits each add one global parameter (two-constant full-disk scans step $`\delta_{\text{fv}}`$ down to a lower stop of 0.03 with sub-stop probes at 0.015, 0.008, and 0.004).
Every fit drops points with non-positive trial $`g_{\text{bar}}`$, which leaves 3,165 of 3,168 points at the best fit.
An analytic sandwich covariance estimator matches our bootstrap clustered uncertainties, from 2,000 resamplings of the 153 galaxies, within 5 percent on primary margins and within 20 percent elsewhere.

Sixteen systematic analysis variants test robustness at both $`H_0 = 67.4`$ and $`73`$ km/s/Mpc by crossing four stellar mass-to-light treatments with two geometric-nuisance choices and two inclination cuts:

1. *Stellar mass-to-light priors:* standard independent 0.10 dex priors, locked bulge-to-disk ratio $`\Upsilon_b = 1.4\ \Upsilon_d`$, widened 0.25 dex priors, or ratios pinned within 0.01 dex to the population-synthesis values ($`0.5`$ and $`0.7\ M_\odot/L_\odot`$) of McGaugh, Lelli, and Schombert [2].
2. *Geometric nuisances:* distances and inclinations profiled under their catalog priors or held fixed at catalog values.
3. *Inclination cut:* all 153 quality-cut galaxies ($`i \ge 30^\circ`$) or the high-inclination subset ($`i \ge 45^\circ`$).

Fitted acceleration scales shift systematically with the choice of regression objective.
With mass-to-light ratios pinned and catalog distances and inclinations held fixed as in McGaugh, Lelli, and Schombert [2], their empirical function fits at $`a_0 = 0.96\times10^{-10}\ \mathrm{m\ s^{-2}}`$ in our velocity-residual pipeline (which retains all quality-cut points with a 5 percent floor), compared against their published $`1.20\times10^{-10}\ \mathrm{m\ s^{-2}}`$ fitted in logarithmic acceleration space after cutting points with velocity errors above 10 percent.
Across identical galaxies with and without that 10 percent error cut, switching between linear-velocity and logarithmic-acceleration objectives shifts the fitted scale between $`0.96`$ and $`1.34\times10^{-10}\ \mathrm{m\ s^{-2}}`$, bracketing the published value (via Eq. (10), $`a_0 = 1.20\times10^{-10}\ \mathrm{m\ s^{-2}}`$ corresponds to $`\delta_{\text{fv}} = 0.25`$ at $`H_0 = 67.4`$ km/s/Mpc).

### B.2 The limits of the test of the layer's direction

Leverage in the orientation test of §5.2 comes primarily from UGCA 444, DDO 64, and NGC 3109, whose innermost acceleration points have uncertainties of 0.23 to 0.64 dex (alongside unmodeled inner rotation-curve systematics and linear-order lag extrapolation where gradient-rule trails approach the measurement radius).
In the microwave-background frame, where total speeds vary across the sample by a factor of only 1.35 and transverse proper motions are unmeasured, the test probes the radial lag pattern rather than galaxy-to-galaxy speed differences, and only the nine galaxies boosted by more than 10 exclude the gradient rule's least prediction.
In the local matter-flow frame, line-of-sight speeds relative to the Local Group follow from redshift and distance, while each unmeasured transverse component is set to 112 km/s (the rms line-of-sight speed of the 14 sample galaxies having tip-of-the-red-giant-branch distances).
At those speeds, the nine galaxies boosted above 10 still exclude the gradient rule's central prediction while disfavoring its least prediction at up to 2σ.

## References

[1] F. Lelli, S. S. McGaugh, and J. M. Schombert, "SPARC: Mass models for 175 disk galaxies with Spitzer photometry and accurate rotation curves," Astron. J., vol. 152, 157, 2016.

[2] S. S. McGaugh, F. Lelli, and J. M. Schombert, "Radial acceleration relation in rotationally supported galaxies," Phys. Rev. Lett., vol. 117, 201101, 2016.

[3] P. Li, F. Lelli, S. McGaugh, and J. Schombert, "Fitting the radial acceleration relation to individual SPARC galaxies," Astron. Astrophys., vol. 615, A3, 2018.

[4] F. Lelli, S. S. McGaugh, and J. M. Schombert, "The small scatter of the baryonic Tully–Fisher relation," Astrophys. J. Lett., vol. 816, L14, 2016.

[5] A. A. Dutton, "The baryonic Tully–Fisher relation and galactic outflows," Mon. Not. R. Astron. Soc., vol. 424, pp. 3123–3128, 2012.

[6] F. Lelli, S. S. McGaugh, J. M. Schombert, and M. S. Pawlowski, "The relation between stellar and dynamical surface densities in the central regions of disk galaxies," Astrophys. J. Lett., vol. 827, L19, 2016.

[7] M. M. Brouwer et al., "The weak lensing radial acceleration relation: Constraining modified gravity and cold dark matter theories with KiDS-1000," Astron. Astrophys., vol. 650, A113, 2021.

[8] T. Mistele, S. McGaugh, F. Lelli, J. Schombert, and P. Li, "Indefinitely flat circular velocities and the baryonic Tully–Fisher relation from weak lensing," Astrophys. J. Lett., vol. 969, L3, 2024.

[9] B. Famaey and S. S. McGaugh, "Modified Newtonian Dynamics (MOND): Observational phenomenology and relativistic extensions," Living Rev. Relativ., vol. 15, no. 10, 2012.

[10] M. Milgrom, "A modification of the Newtonian dynamics as a possible alternative to the hidden mass hypothesis," Astrophys. J., vol. 270, pp. 365–370, 1983.

[11] M. Milgrom, "The modified dynamics as a vacuum effect," Phys. Lett. A, vol. 253, pp. 273–279, 1999, doi: 10.1016/S0375-9601(99)00077-8, arXiv:astro-ph/9805346.

[12] E. Verlinde, "Emergent gravity and the dark universe," SciPost Phys., vol. 2, 016, 2017, doi: 10.21468/SciPostPhys.2.3.016.

[13] L. Blanchet, "Gravitational polarization and the phenomenology of MOND," Class. Quantum Grav., vol. 24, pp. 3529–3539, 2007, doi: 10.1088/0264-9381/24/14/001, arXiv:astro-ph/0605637.

[14] L. Blanchet and A. Le Tiec, "Model of dark matter and dark energy based on gravitational polarization," Phys. Rev. D, vol. 78, 024031, 2008, doi: 10.1103/PhysRevD.78.024031, arXiv:0804.3518.

[15] L. Blanchet and A. Le Tiec, "Dipolar dark matter and dark energy," Phys. Rev. D, vol. 80, 023524, 2009, doi: 10.1103/PhysRevD.80.023524, arXiv:0901.3114.

[16] L. Berezhiani and J. Khoury, "Theory of dark matter superfluidity," Phys. Rev. D, vol. 92, 103510, 2015, doi: 10.1103/PhysRevD.92.103510, arXiv:1507.01019.

[17] J. D. Bekenstein, "Relativistic gravitation theory for the modified Newtonian dynamics paradigm," Phys. Rev. D, vol. 70, 083509, 2004.

[18] C. Skordis and T. Złośnik, "New relativistic theory for modified Newtonian dynamics," Phys. Rev. Lett., vol. 127, 161302, 2021.

[19] J. Bekenstein and M. Milgrom, "Does the missing mass problem signal the breakdown of Newtonian gravity?," Astrophys. J., vol. 286, pp. 7–14, 1984.

[20] M. Milgrom, "Quasi-linear formulation of MOND," Mon. Not. R. Astron. Soc., vol. 403, pp. 886–895, 2010.

[21] T. G. Tenev, "Modified Newtonian dynamics after four decades: The idea, the evidence, and the open questions," Zenodo preprint, 2026, doi: 10.5281/zenodo.21693735.

[22] K.-H. Chae, "Breakdown of the Newton–Einstein standard gravity at low acceleration in internal dynamics of wide binary stars," Astrophys. J., vol. 952, no. 2, art. 128, 2023.

[23] I. Banik, C. Pittordis, W. Sutherland, B. Famaey, R. Ibata, S. Mieske, and H. Zhao, "Strong constraints on the gravitational law from Gaia DR3 wide binaries," Mon. Not. R. Astron. Soc., vol. 527, no. 3, pp. 4573–4615, 2024.

[24] R. Brada and M. Milgrom, "Exact solutions and approximations of MOND fields of disc galaxies," Mon. Not. R. Astron. Soc., vol. 276, no. 2, pp. 453–459, 1995.

[25] T. G. Tenev, C. B. Ward, T. F. Tenev, and M. F. Horstemeyer, "Stability of an elastic space with negative bulk modulus: Open-system growth, Friedmann expansion and a de Sitter floor," Zenodo preprint, version 5, 2026, doi: 10.5281/zenodo.21652255. Versions 1 and 2 have the earlier title "Emergent de Sitter expansion and closed topology from the Cosmic Fabric Model as an open thermodynamic system: Resolving the negative bulk modulus paradox."

[26] T. G. Tenev and M. F. Horstemeyer, "Mechanics of spacetime — A solid mechanics perspective on the theory of general relativity," Int. J. Mod. Phys. D, vol. 27, no. 8, 1850083, 2018.

[27] J. D. Simon et al., "A complete spectroscopic survey of the Milky Way satellite Segue 1: the darkest galaxy," Astrophys. J., vol. 733, 46, 2011.

[28] J. D. Simon et al., "Stellar kinematics and metallicities in the ultra-faint dwarf galaxy Reticulum II," Astrophys. J., vol. 808, 95, 2015.

[29] H. Baumgardt and M. Hilker, "A catalogue of masses, structural parameters, and velocity dispersion profiles of 112 Milky Way globular clusters," Mon. Not. R. Astron. Soc., vol. 478, pp. 1520–1557, 2018, with the maintained database at https://people.smp.uq.edu.au/HolgerBaumgardt/globular/, whose parameter table was retrieved on 17 July 2026.

[30] H. Baumgardt, M. Hilker, A. Sollima, and A. Bellini, "Mean proper motions, space orbits, and velocity dispersion profiles of Galactic globular clusters derived from Gaia DR2 data," Mon. Not. R. Astron. Soc., vol. 482, no. 4, pp. 5138–5155, 2019.

[31] A. Vikhlinin, A. Kravtsov, W. Forman, C. Jones, M. Markevitch, S. S. Murray, and L. Van Speybroeck, "Chandra sample of nearby relaxed galaxy clusters: Mass, gas fraction, and mass–temperature relation," Astrophys. J., vol. 640, no. 2, pp. 691–709, 2006, doi: 10.1086/500288 (arXiv:astro-ph/0507092).

[32] T. G. Tenev, "The dark-matter effect in the Cosmic Fabric Model. II. The outer limit of the law for galaxies and the dark mass beyond it," Zenodo preprint, version 1, 2026, doi: 10.5281/zenodo.25400261.

[33] D. Clowe et al., "A direct empirical proof of the existence of dark matter," Astrophys. J. Lett., vol. 648, L109, 2006.

[34] Planck Collaboration, N. Aghanim et al., "Planck 2018 results. VIII. Gravitational lensing," Astron. Astrophys., vol. 641, A8, 2020.

[35] M. Asgari et al., "KiDS-1000 cosmology: Cosmic shear constraints and comparison between two point statistics," Astron. Astrophys., vol. 645, A104, 2021, doi: 10.1051/0004-6361/202039070 (arXiv:2007.15633).

[36] T. G. Tenev and M. F. Horstemeyer, "Dark matter effect attributed to the inherent structure of cosmic space," Int. J. Mod. Phys. D, vol. 28, no. 6, art. 1950082, 2019.

[37] T. G. Tenev and M. F. Horstemeyer, "The spacetime metric of a spherically symmetric deformation of space derived from the cosmic fabric model of gravity," Int. J. Mod. Phys. D, vol. 28, no. 8, art. 1950096, 2019, doi: 10.1142/S0218271819500962.

[38] T. G. Tenev and M. F. Horstemeyer, "Recovering the principle of relativity from the cosmic fabric model of space," Rep. Adv. Phys. Sci., vol. 2, no. 4, art. 1850011, 2018.

[39] E. V. Pitjeva and N. P. Pitjev, "Relativistic effects and dark matter in the Solar System from observations of planets and spacecraft," Mon. Not. R. Astron. Soc., vol. 432, pp. 3431–3437, 2013.

[40] Planck Collaboration, N. Aghanim et al., "Planck 2018 results. VI. Cosmological parameters," Astron. Astrophys., vol. 641, A6, 2020.

[41] Ya. B. Zel'dovich, "The equation of state at ultrahigh densities and its relativistic limitations," Sov. Phys. JETP, vol. 14, pp. 1143–1147, 1962.

[42] G. W. Milton, *The Theory of Composites*. Cambridge Univ. Press, 2002.

[43] A. P. Sutton and R. W. Balluffi, *Interfaces in Crystalline Materials*. Clarendon Press, 1995.

[44] M. Hermele, M. P. A. Fisher, and L. Balents, "Pyrochlore photons: The U(1) spin liquid in a S = 1/2 three-dimensional frustrated magnet," Phys. Rev. B, vol. 69, no. 6, 064404, 2004.

[45] D. Izabel, "Analogy of spacetime as an elastic medium – Estimation of a creep coefficient of space from space data via the MOND theory and the gravitational lensing effect – the ball cluster – and via time data from the GPS effect – comparison, discussion and implication of the results for dark matter and Einstein's field equation," Int. J. Mod. Phys. D, vol. 34, no. 2, art. 2450070, 2025, doi: 10.1142/S0218271824500706.

[46] A. S. Nowick and B. S. Berry, *Anelastic Relaxation in Crystalline Solids*. Academic Press, 1972.

[47] D. P. Koistinen and R. E. Marburger, "A general equation prescribing the extent of the austenite-martensite transformation in pure iron-carbon alloys and plain carbon steels," Acta Metall., vol. 7, pp. 59–60, 1959, doi: 10.1016/0001-6160(59)90170-1.

[48] J. Lemaitre, *A Course on Damage Mechanics*, 2nd ed. Springer, 1996.

[49] Z. Nishiyama, *Martensitic Transformation*, M. E. Fine, M. Meshii, and C. M. Wayman, Eds. New York: Academic Press, 1978.

[50] J. K. Tien and S. M. Copley, "The effect of uniaxial stress on the periodic morphology of coherent gamma prime precipitates in nickel-base superalloy crystals," Metall. Trans., vol. 2, pp. 215–219, 1971.

[51] M. S. Dresselhaus and G. Dresselhaus, "Intercalation compounds of graphite," Adv. Phys., vol. 30, no. 2, pp. 139–326, 1981, doi: 10.1080/00018738100101367.

[52] K. Norrish, "The swelling of montmorillonite," Discuss. Faraday Soc., vol. 18, pp. 120–134, 1954.

[53] M. Müller and M. Wyart, "Marginal stability in structural, spin, and electron glasses," Annu. Rev. Condens. Matter Phys., vol. 6, pp. 177–200, 2015.

[54] A. D. Brailsford and R. Bullough, "The rate theory of swelling due to void growth in irradiated metals," J. Nucl. Mater., vol. 44, pp. 121–135, 1972.

[55] T. Mura, *Micromechanics of Defects in Solids*, 2nd ed. Martinus Nijhoff, 1987.

[56] G. Herzer, "Grain size dependence of coercivity and permeability in nanocrystalline ferromagnets," IEEE Trans. Magn., vol. 26, no. 5, pp. 1397–1402, 1990, doi: 10.1109/20.104389.

[57] G. E. H. Reuter and E. H. Sondheimer, "The theory of the anomalous skin effect in metals," Proc. R. Soc. London A, vol. 195, no. 1042, pp. 336–364, 1948, doi: 10.1098/rspa.1948.0123.

[58] R. G. Chambers, "The anomalous skin effect," Proc. R. Soc. London A, vol. 215, no. 1123, pp. 481–497, 1952, doi: 10.1098/rspa.1952.0226.

[59] A. G. Riess et al., "A comprehensive measurement of the local value of the Hubble constant with 1 km/s/Mpc uncertainty from the Hubble Space Telescope and the SH0ES team," Astrophys. J. Lett., vol. 934, L7, 2022.

[60] M. Nagel, S. R. Parker, E. V. Kovalchuk, P. L. Stanwix, J. G. Hartnett, E. N. Ivanov, A. Peters, and M. E. Tobar, "Direct terrestrial test of Lorentz symmetry in electrodynamics to 10⁻¹⁸," Nat. Commun., vol. 6, 8174, 2015, doi: 10.1038/ncomms9174.

[61] LIGO Scientific Collaboration, Virgo Collaboration, Fermi Gamma-ray Burst Monitor, and INTEGRAL, B. P. Abbott et al., "Gravitational waves and gamma-rays from a binary neutron star merger: GW170817 and GRB 170817A," Astrophys. J. Lett., vol. 848, no. 2, L13, 2017, doi: 10.3847/2041-8213/aa920c.

[62] C. M. Will, "The confrontation between general relativity and experiment," Living Rev. Relativ., vol. 17, no. 4, 2014, doi: 10.12942/lrr-2014-4.

[63] L. Shao and N. Wex, "New tests of local Lorentz invariance of gravity with small-eccentricity binary pulsars," Class. Quantum Grav., vol. 29, no. 21, 215018, 2012, doi: 10.1088/0264-9381/29/21/215018.

[64] L. Shao, R. N. Caballero, M. Kramer, N. Wex, D. J. Champion, and A. Jessner, "A new limit on local Lorentz invariance violation of gravity from solitary pulsars," Class. Quantum Grav., vol. 30, no. 16, 165019, 2013, doi: 10.1088/0264-9381/30/16/165019.

[65] J. D. Eshelby, "The determination of the elastic field of an ellipsoidal inclusion, and related problems," Proc. R. Soc. London A, vol. 241, pp. 376–396, 1957.

[66] S. Zapperi, K. B. Lauritsen, and H. E. Stanley, "Self-organized branching processes: Mean-field theory for avalanches," Phys. Rev. Lett., vol. 75, pp. 4071–4074, 1995.

[67] J. S. Custer, M. O. Thompson, D. C. Jacobson, J. M. Poate, S. Roorda, W. C. Sinke, and F. Spaepen, "Density of amorphous Si," Appl. Phys. Lett., vol. 64, no. 4, pp. 437–439, 1994, doi: 10.1063/1.111121.

[68] R. Brückner, "Properties and structure of vitreous silica. I," J. Non-Cryst. Solids, vol. 5, no. 2, pp. 123–175, 1970, doi: 10.1016/0022-3093(70)90190-0.

[69] J. W. Anthony, R. A. Bideaux, K. W. Bladh, and M. C. Nichols, Eds., "Quartz," in Handbook of Mineralogy, version 1.2, Mineral Data Publishing, 2001.

[70] F. Spaepen, "A microscopic mechanism for steady state inhomogeneous flow in metallic glasses," Acta Metall., vol. 25, pp. 407–415, 1977.

[71] M. Heggen, F. Spaepen, and M. Feuerbacher, "Creation and annihilation of free volume during homogeneous flow of a metallic glass," J. Appl. Phys., vol. 97, no. 3, 033506, 2005, doi: 10.1063/1.1827344.

[72] J. B. Knight, C. G. Fandrich, C. N. Lau, H. M. Jaeger, and S. R. Nagel, "Density relaxation in a vibrated granular material," Phys. Rev. E, vol. 51, pp. 3957–3963, 1995.

[73] K. B. Lauritsen, S. Zapperi, and H. E. Stanley, "Self-organized branching processes: Avalanche models with dissipation," Phys. Rev. E, vol. 54, pp. 2483–2488, 1996.

[74] G. W. Angus, G. Gentile, R. Swaters, B. Famaey, A. Diaferio, S. S. McGaugh, and K. J. van der Heyden, "Mass models of disc galaxies from the DiskMass Survey in modified Newtonian dynamics," Mon. Not. R. Astron. Soc., vol. 451, no. 4, pp. 3551–3580, 2015.

[75] A. Nestor Shachar et al., "RC100: Rotation curves of 100 massive star-forming galaxies at z = 0.6–2.5 reveal little dark matter on galactic scales," Astrophys. J., vol. 944, 78, 2023 (arXiv:2209.12199).

[76] B. P. Moster, T. Naab, and S. D. M. White, "Galactic star formation and accretion histories from matching galaxies to dark matter haloes," Mon. Not. R. Astron. Soc., vol. 428, no. 4, pp. 3121–3138, 2013.

[77] H. Übler et al., "The evolution of the Tully–Fisher relation between z ~ 2.3 and z ~ 0.9 with KMOS3D," Astrophys. J., vol. 842, 121, 2017 (arXiv:1703.04321).

[78] J. M. Espejo Salcedo et al., "MSA-3D: Rotation curves and dark matter fractions at z ~ 0.5–1.7 with JWST/NIRSpec," arXiv:2606.27853, 2026 (submitted to Astron. Astrophys.).

[79] S. A. Cookson, I. Banik, K. El-Badry, W. Sutherland, Z. Penoyre, C. Pittordis, and C. J. Clarke, "A quality framework for testing gravity with wide binaries: no evidence for MOND," Mon. Not. R. Astron. Soc., vol. 547, no. 2, art. stag342, 2026 (arXiv:2602.24035).

[80] K.-H. Chae and Y. Yoon, "Revisiting data quality control and multiple-star modeling in wide binary gravity tests: confirmation of MOND-type gravitational anomaly at low acceleration," arXiv:2607.14450, 2026 (preprint).

[81] R. Ibata et al., "The globular cluster NGC 2419: a crucible for theories of gravity," Astrophys. J., vol. 738, no. 2, art. 186, 2011.

[82] W. E. Harris, "A catalog of parameters for globular clusters in the Milky Way," Astron. J., vol. 112, p. 1487, 1996, 2010 edition (arXiv:1012.3224).

[83] N. F. Martin, J. T. A. de Jong, and H.-W. Rix, "A comprehensive maximum likelihood analysis of the structural properties of faint Milky Way satellites," Astrophys. J., vol. 684, no. 2, pp. 1075–1092, 2008, doi: 10.1086/590336.

[84] S. E. Koposov, V. Belokurov, G. Torrealba, and N. W. Evans, "Beasts of the Southern Wild: Discovery of nine ultra faint satellites in the vicinity of the Magellanic Clouds," Astrophys. J., vol. 805, no. 2, 130, 2015, doi: 10.1088/0004-637X/805/2/130.

[85] S. S. McGaugh and J. Wolf, "Local Group dwarf spheroidals: Correlated deviations from the baryonic Tully–Fisher relation," Astrophys. J., vol. 722, no. 1, pp. 248–261, 2010, doi: 10.1088/0004-637X/722/1/248.

[86] A. Nicolas, E. E. Ferrero, K. Martens, and J.-L. Barrat, "Deformation and flow of amorphous solids: Insights from elastoplastic models," Rev. Mod. Phys., vol. 90, 045006, 2018, doi: 10.1103/RevModPhys.90.045006.

[87] P. Sollich, F. Lequeux, P. Hébraud, and M. E. Cates, "Rheology of soft glassy materials," Phys. Rev. Lett., vol. 78, pp. 2020–2023, 1997, doi: 10.1103/PhysRevLett.78.2020.

[88] C.-h. Liu, S. R. Nagel, D. A. Schecter, S. N. Coppersmith, S. Majumdar, O. Narayan, and T. A. Witten, "Force fluctuations in bead packs," Science, vol. 269, no. 5223, pp. 513–515, 1995, doi: 10.1126/science.269.5223.513.

[89] M. Milgrom, "The MOND limit from spacetime scale invariance," Astrophys. J., vol. 698, pp. 1630–1638, 2009.

[90] M. Milgrom, "Dynamics with a non-standard inertia–acceleration relation: An alternative to dark matter," Ann. Phys., vol. 229, pp. 384–415, 1994, doi: 10.1006/aphy.1994.1012, arXiv:astro-ph/9303012.

[91] S. Boran, S. Desai, E. O. Kahya, and R. P. Woodard, "GW170817 falsifies dark matter emulators," Phys. Rev. D, vol. 97, no. 4, 041501, 2018, doi: 10.1103/PhysRevD.97.041501.

[92] A. D. Ludlow et al., "Mass-discrepancy acceleration relation: A natural outcome of galaxy formation in cold dark matter halos," Phys. Rev. Lett., vol. 118, no. 16, 161103, 2017, doi: 10.1103/PhysRevLett.118.161103.

[93] B. W. Keller and J. W. Wadsley, "ΛCDM is consistent with SPARC radial acceleration relation," Astrophys. J. Lett., vol. 835, L17, 2017, doi: 10.3847/2041-8213/835/1/L17.

[94] M. H. P. M. van Putten, "Evidence for galaxy dynamics tracing background cosmology below the de Sitter scale of acceleration," Astrophys. J., vol. 848, 28, 2017.

[95] B. I. Ciocan, N. F. Bouché, J. Fensch, D. Krajnović, J. Freundlich, H. Desmond, B. Famaey, and R. Techi, "MUSE-DARK III: The evolution of the radial acceleration relation at intermediate redshifts," Astron. Astrophys., vol. 709, L16, 2026 (arXiv:2604.22613).

[96] A. A. Vărăşteanu et al., "MIGHTEE-HI/LADUMA: Investigating the link between baryons and dynamics with 130 resolved H I-selected galaxies," arXiv:2608.03576, 2026 (preprint).

[97] J. Petersen and F. Lelli, "A first attempt to differentiate between modified gravity and modified inertia with galaxy rotation curves," Astron. Astrophys., vol. 636, A56, 2020.

[98] T. G. Tenev, "Code and data for the dark-matter effect in the Cosmic Fabric Model, Papers I and II," Zenodo, software, version 1.0.6, 2026, doi: 10.5281/zenodo.25392931.

[99] E. Wisnioski et al., "The KMOS3D survey: data release and final survey paper," Astrophys. J., vol. 886, no. 2, art. 124, 2019, doi: 10.3847/1538-4357/ab4db8; Table 5 as the VizieR catalogue J/ApJ/886/124.
