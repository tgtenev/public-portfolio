# The Dark-Matter Effect in the Cosmic Fabric Model. I. A Derived Law for Galaxies with One Fitted Constant

**Document Metadata**

| | |
|---|---|
| **Store** | public-portfolio |
| **Publication** | Preprint, Zenodo, 2026 |
| **Published** | 2026-12-05 (Zenodo v2) |
| **DOI / URL** | https://doi.org/10.5281/zenodo.24533985 — concept DOI, cite this one for all versions; this version is 10.5281/zenodo.24876345 |
| **Licence** | CC BY 4.0 |
| **Cite as** | T. G. Tenev, "The dark-matter effect in the Cosmic Fabric Model. I. A derived law for galaxies with one fitted constant," Zenodo, preprint, 2026, doi: 10.5281/zenodo.24533985. |
| **Converted from** | research-workbench `cfm-dark-sector/cfm-dme-1.md`, commit `fb18da4f` (v56) — the Markdown from which the deposited PDF was built |

---

**T. G. Tenev**\*

\* Corresponding author: Tichomir G. Tenev, Ph.D., ticho@tenev.com

## Abstract

We derive the galactic boost law of the dark-matter effect from the steady state of renewal in the Cosmic Fabric Model and test its algebraic form on rotation curves.
In galaxies the effect follows the baryons with one acceleration scale, near $`cH_0/2\pi`$, which modified Newtonian dynamics (MOND) introduces empirically alongside a chosen interpolation function.
In the model's open-system form, space is an elastic solid that grows by a two-way exchange with a precursor, the renewal, whose net is the expansion.
Under one new postulate, modeled on athermal transformations in solids, a renewal event re-lays a layer in alignment when the strain contrast across the catchment length, its range of sensing, exceeds a threshold drawn afresh from an exponential law.
Other events trap a free volume.
The law also rests on three inherited postulates, requirements on the fabric's parts and nine identifications with laboratory behaviors of ordinary materials.
Because the share of aligning events is proportional to the field in weak fields, the law has the deep-MOND exponent of $`-1/2`$, and its one-parameter interpolation function reduces to MOND's simple function as the free volume tends to zero.
The lapse potential $`\Phi`$, which governs clocks and slow orbits, and the potential $`\Psi`$ of the spatial curvature, which light also follows, take the same boost, so lensing matches the dynamics at linear order.
Given two identifications, the scale is the de Sitter acceleration, $`cH_{\rm dS}`$, times the logarithm of one plus the free volume, independent of the exchange's set point, so the law has one fitted constant, like MOND's simple function.
The set point instead determines the catchment length, about 30 to 200 pc by the data, and a smaller system keeps its own field Newtonian, so the model predicts a null result in wide binaries.
The law's algebraic form leads MOND's simple function on the SPARC rotation curves by 1.6 standard deviations.
In disk galaxies the algebraic form approximates the law's field equation, whose full solution is left to Paper II.
The fitted scale of $`0.97\times10^{-10}\ \mathrm{m\ s^{-2}}`$, about $`cH_0/7`$, implies a free volume of about 0.19, which the curves do not measure independently.
Disks at redshift 0.6 to 2.5 favor a scale frozen in time over one that tracks the expansion rate, at a $`\chi^2`$ of 156 against 413.
At catalog distances, the empirical function of the radial-acceleration relation fits better than the algebraic form, by up to 3.0 standard deviations.
The galactic acceleration scale becomes a property of a material comparable in free volume with glasses.

## 1. Introduction

In the outskirts of disk galaxies, stars and gas orbit faster than the gravity of the visible matter allows, so their orbits imply up to ten times the visible mass.
Four decades of rotation-curve work, culminating in the Spitzer Photometry and Accurate Rotation Curves (SPARC) database [1], show that this dark-matter effect (DMe) is a near-deterministic function of the visible baryons.
Thousands of measurements fall on one curve, the radial-acceleration relation [2], with an intrinsic scatter below 0.057 dex [3], and McGaugh, Lelli, and Schombert [2] fitted its transition scale to 2,693 points of 153 galaxies at $`g_\dagger = (1.20 \pm 0.02_{\rm rand} \pm 0.24_{\rm sys})\times10^{-10}\ \mathrm{m\ s^{-2}}`$.
Its deep limb is the baryonic Tully–Fisher relation, of logarithmic slope 4 and intrinsic scatter $`0.10 \pm 0.02`$ dex [4], below the minimum of about 0.15 dex that halo-to-halo differences produce in a standard model treatment [5].
An intrinsic scatter is the spread of the points about the curve that their measurement errors do not explain.
Its small size means that the baryons set the acceleration of each orbit, and with it the gravitating mass that the orbit implies, almost point by point.
Fits that let the scale vary find no second parameter [3], as in the central-density relation [6], and weak lensing extends the relation two orders of magnitude lower in acceleration [7].
The scale, $`a_0 \approx 1.2\times10^{-10}\ \mathrm{m\ s^{-2}}`$, matches $`cH_0/2\pi`$ within tens of percent [8], where $`H_0`$ is the present expansion rate, and that nearness most demands an explanation.

Modified Newtonian dynamics (MOND), proposed by Milgrom [9], describes this regularity without explaining it, since its interpolation function is chosen from a menu and its scale fitted.
Four accounts propose an origin for it [10–15], whereas the field theories of the regularity [16, 17] and MOND's relativistic completions [18, 19] take the function and the scale as inputs.
Our review of MOND [20] asks an explanation to produce the scale and its coincidence with the expansion rate, the deep exponent, the tightness of the relation and the suppression of the effect at high acceleration.
It must also predict something that neither MOND nor the standard model does.
In the aquadratic-Lagrangian theory (AQUAL) of Bekenstein and Milgrom [16] a uniform external field alters a system's internal dynamics, which Newtonian gravity with dark matter does not allow, and analyses of Gaia's wide binaries conflict [21, 22].

We propose that within galaxies the DMe is a gravitational boost arising from the constitutive properties of space, which also set the floor of its expansion and the range over which it responds to a system's field.
We adopt the open-system form [23] of the Cosmic Fabric Model, which treats space as a thin elastic solid, the fabric [24].
In that form cosmic expansion is the fabric's growth, the small net of a much faster two-way exchange with a bulk precursor, which we call the fabric's renewal.
A renewal event re-lays its layer in alignment when the field's strain contrast across the catchment length, its range of sensing, exceeds a threshold drawn at the event, and otherwise it traps a free volume.
Around a galaxy's baryons the renewal therefore holds a balance that maintains a radial stretch of the material, which orbits interpret as extra mass.
From that balance we derive the renewal growth boost law, MOND's simple function with an exponential hardening, and its field equation.
Two identifications, correspondences with behaviors that the laboratory measures in ordinary materials, relate the law's acceleration scale to the de Sitter rate, $`H_{\rm dS}`$.
The de Sitter rate is the rate at which the fabric would grow if it held no matter, the floor that its growth approaches as matter thins.
Systems smaller than the catchment length keep their own fields Newtonian.

Beyond galaxies, the DMe appears as the field of a gravitating mass laid out in the pattern of cosmic structure, rather than as a boost set by the local field.
We therefore distinguish two states of mass by their relation to the fabric's material.
Sessile mass is at rest in the fabric's material and thins as the fabric grows.
It moves with the expansion, as comoving matter does, and it has two parts, ordinary matter and a larger dark part, the dark sessile mass.
The cosmic proportion is the proportion of ordinary matter to dark sessile mass with which the fabric was formed.
It is one ratio throughout the fabric, and ordinary matter in that proportion is sessile.
Gathered mass is the part of the mass at a place in excess of the cosmic proportion, and it holds together while the fabric grows through it.
A body is a concentration of matter that exceeds the cosmic proportion and holds together against the fabric's growth.
A body's gathered mass is its matter in excess of the cosmic proportion, and where its stars and gas lie the gathered mass is nearly all of its mass, since the sessile mass there is negligible.
Bodies range from planetary systems and star clusters to galaxies and the small groups of galaxies below the mass threshold of §2.2, and a galaxy that formed by infall gathered its excess by moving through the material.
The effect then has two sources, one for each state of mass.
Above the mass threshold, groups and clusters hold a further component of open nature, as Figure 1 maps.

This paper is the first of four on the dark-matter effect in the Cosmic Fabric Model.
The first source is the boost that the renewal gives the field of gathered mass.
This paper derives it as a law with one fitted constant and tests the law on rotation curves, and Paper II [25] completes the law into a field theory and derives its kinetics.
For an example microstructure Paper II also checks the free volume, the one material parameter that the law adds to the open-system model, against a simulated unit.
Paper III [26] limits the law to bodies by one rule and gives the radius at which a body's boost ends.
Paper IV [27] treats the second source, the unboosted field of sessile mass, on the cosmic web and beside the dark mass of groups and clusters.

The paper builds on the model of Tenev and Horstemeyer [24], on their 2019 treatment of the dark-matter effect [28], and on the open-system model [23], and it adds one postulate, the Threshold Renewal postulate.
Section 2 reviews the background and the scope of the boost law, §3 derives the law and the screen, and §4 tests the law on the SPARC rotation curves and on disks at high redshift.
Section 5 discusses the place of the law among earlier accounts, its relativistic status, its inputs, its open problems and its falsification criteria.

![The map of where the law acts on the plane of a system's mass against the distance from its center, out to 100 kpc, with the window of the catchment length, the screened region below it and the mass threshold above](https://figures.tgtenev.com/tenev2026-dark-matter-effect-i/zenodo-v2/fig01-map-paper1.svg)

**Figure 1.** Where the boost law acts, mapped on the plane of a system's mass against the distance from its center.
Inside a body the law boosts the body's field, whereas systems smaller than the catchment length, the range over which a renewal event senses the field, keep their own fields Newtonian.
The darker band marks the range of about 30 to 200 pc in which the data place the catchment length.
Above a conventionally inferred host halo mass of about $`10^{13}`$ solar masses, drawn as the dashed line within the band of its uncertainty, the law is not applied.
There, in groups and clusters of galaxies and in the cores of clusters, a component of open nature supplies the excess.
The map ends at 100 kpc, near the largest radius of the rotation curves, and leaves out the dark sessile mass, uniform on these scales.

## 2. Background

### 2.1 The fabric as a growing elastic solid

The Cosmic Fabric Model treats three-dimensional space as a thin elastic solid, termed the fabric, that bends into a four-dimensional hyperspace [24].
Matter enters as inclusions whose strain encodes the spacetime metric.
Solid mechanics then recovers the scalar spatial curvature of General Relativity [24] and the linearized Schwarzschild metric of a single spherical body [29], from which follow the gravitational redshift, the deflection of light and the Shapiro time delay.
Although a material medium has a rest frame, the material postulates of the fabric hide it kinematically from rods, clocks and light, for which Tenev and Horstemeyer [30] derived the Lorentz transformations.
From the 2019 treatment of the dark-matter effect by Tenev and Horstemeyer [28] we retain only the lapse and geodesic equations and the covariant form of the inclusion postulate.

Tenev et al. [23] treat the fabric as an open thermodynamic system, immersed in a precursor fluid that fills the four-dimensional space and from which it solidifies continuously.
The exchange runs across the fabric's two faces along the fourth dimension and reaches every point of the thin fabric.
The fabric's bending energy must depend on its intrinsic curvature alone, so that only bends that curve space are observable and the fourth dimension stays hidden, which requires the P-wave modulus to vanish, $`M_{\text{P}} = 0`$ [23, Secs. 2.1 and 2.2].
The fabric therefore supports no longitudinal wave, and its bulk modulus is negative, $`K_0 = -\tfrac43\mu_0`$, with $`\mu_0`$ the shear modulus.
Open-system growth converts the instability of this state into steady growth, whose departures of the residual strain are argued to self-correct, although a formal proof remains open.
Grown volume relaxes at a derived rate, $`1/\tau_c`$, the inverse of the configurational memory time $`\tau_c`$ [23, Sec. 6.2].

Whatever matter the fabric holds, the constants of the interface set the floor of the fractional volumetric growth rate at $`3H_{\rm dS} = \lvert K_0\rvert\ \varepsilon_e^\ast/\zeta`$, the floor relation, where $`\varepsilon_e^\ast`$ is the constitutive set point, written $`\varepsilon_{\text{res}}^\ast`$ in [23].
The set point is the residual strain that the exchange maintains without matter.
The effective bulk viscosity, $`\zeta`$, emerges from an assumed linear two-way exchange law [23, Sec. 3.1].
At $`H_0`$ = 67.4 km/s/Mpc and the de Sitter rate of §3.5 the acceleration $`cH_{\rm dS}`$ is $`5.4\times10^{-10}\ \mathrm{m\ s^{-2}}`$, and $`5.9\times10^{-10}\ \mathrm{m\ s^{-2}}`$ at 73 km/s/Mpc, both of the order of Milgrom's scale.
The open-system model does not set the exchange's gross rate, which cancels from the steady state of §3.3 and otherwise enters through the viscosity $`\zeta`$ and the kinetics of Paper II.
Matter of mean density $`\bar\rho`$, the dark sessile mass of §2.2 included, raises the expansion rate above the floor through the Friedmann constraint:

$$H^2 = H_{\rm dS}^2 + \frac{8\pi G}{3}\ \bar\rho \quad (1)$$

where the curvature term of the fabric, a closed shell in the working geometry of [23], is neglected.
Equation (1) then has the form of the standard model's Friedmann equation in flat space, with the floor in the place of a cosmological constant.
We therefore take $`\Omega_\Lambda`$ as the floor's share of the present rate squared, $`H_{\rm dS}^2/H_0^2`$, rather than as a density of dark energy, and §3.5 takes its value from the flat fit of the standard model.
The floor of the expansion rate, $`H_{\rm dS}`$, is derived from the growth balance, while its equality with the constraint's constant term and the constraint's energy of motion belong to the postulate stated next [23, Secs. 3.3 and 5.2].

The Background Datum postulate of Tenev et al. [23] designates the fabric's homogeneous configuration in the embedding hyperspace as the dynamical datum of the theory, the reference state relative to which the deviations that gravitate are defined.
The datum has energy but no momentum density and meets no resistance to motion along its normal.
The postulate expresses one idea of the open-system model, that inertia, like gravity, emerges within the fabric [23, Sec. 3.2], so momentum, heat and gravitating energy belong to the deviations that move within it and not to the datum.
Three of the postulate's clauses and corollaries enter the model, the first two under names of our own:

1. *The trajectory clause* denies inertia to the fabric's placement and bends, so matter cannot couple inertially to the fabric's bulk motion.
The planetary ephemerides [31] select this specification [23, Sec. 9.3].
2. *The athermal clause*, the postulate's corollary of Configurational Thermodynamics, asserts that the precursor, the interface and the bulk motion of the fabric involve no temperature, heat or bath.
The strain contrast that guides the renewal and the agitation behind the fabric's roughening, the renewal that lays material out of alignment, then involve configurational quantities alone.
3. *The Datum Energy corollary* establishes that the energy that growth lays in the datum produces no curvature.

Observations exclude the Inherent Structure Hypothesis of Tenev and Horstemeyer [28], which attributed the dark-matter effect to a static curvature of space around galaxies that matter does not cause, as Appendix B shows.
The curvature of the closed shell gives only a fractional field excess of order $`\lvert\Omega_k\rvert\ (H_0 r/c)^2`$ at a distance $`r`$ from a mass, below $`10^{-7}`$ within 1 Mpc even for $`\lvert\Omega_k\rvert = 1`$.
By the trajectory clause the only local signature of expansion is the tidal term of the floor, $`g(r) = -Gm(r)/r^2 + H_{\rm dS}^2\ r`$.
Neither can give the radially growing excess of flat rotation curves, so we look for the effect's origin in the rate of the expansion, through the renewal, rather than in the geometry of the fabric.

### 2.2 The scope of the boost law

The effect takes a different form in each of four classes of system, and Table 1 compares these forms with the Newtonian field of the baryons and with MOND's algebraic law, evaluated with its simple interpolation function.
In an algebraic law the boosted acceleration at a point follows from the Newtonian acceleration of the baryons there, $`g_N`$, as $`g = \nu(g_N/a_0)\ g_N`$ with an interpolation function $`\nu`$.
In a field law it follows from a field equation, such as the modified Poisson equation of AQUAL, whose operator acts on the potential around the point, and in spherical symmetry the two coincide.
Near the scale the simple function boosts more than MOND's standard function and the empirical function of the radial-acceleration relation, and far below it all three agree, so the comparisons below hold for each of them.

**Table 1.** *The four classes, with the dark-matter effect that each shows beyond the Newtonian field of its baryons, and MOND's algebraic law with its simple interpolation function against the data.*
*Where values are computed in the series, they come from Paper II [25] for the small systems and, for the groups, the cluster cores and the web, from a computation that the code deposit of the data statement holds.*
*The citations give the data behind each entry.*

| Class | Effect beyond the baryons' Newtonian field | MOND's law against the data |
|---|---|---|
| *Small systems*<br>compact systems in the Galaxy, from about one astronomical unit to about 100 pc, at or below the catchment length of 30 to 200 pc | no effect observed, except in the ultra-faint dwarfs Segue 1 and Reticulum II, whose dispersions lie an order of magnitude above the Newtonian value [32, 33], and in wide binaries, where it is contested [21, 22] | MOND predicts boosts of 1.02 to 2.13 in the globular clusters [34, 35], which their mass-to-light ratios do not show; wide binaries contested [21, 22] |
| *Galaxies*<br>one bound system with a single dominant center, from 0.2 kpc to about 1 Mpc | orbits that imply up to ten times the visible mass in the outskirts, as a function of the baryons' Newtonian field | residuals of 0.06 dex or less after per-galaxy fits [3] about the empirical function of the radial-acceleration relation, which lies within 0.02 dex of the simple function; lensing on the same curve to accelerations a hundred times lower [7] |
| *Groups and clusters*<br>bound aggregates of galaxies in hot gas, with cores of 0.1 to 1 Mpc | a surplus over the baryons in the lensing of groups [36–38] and in the hydrostatic field of cluster cores [39] | short of the groups' lensing inside 0.3 Mpc and of the cores' field; lensing peaks on the galaxies in mergers [40, 41] |
| *Large-scale structure*<br>the unbound web beyond groups, at wavelengths of 13 to 500 Mpc/h | a lensing surplus over the baryons, constant to about 10 percent in scale and redshift [42–45] | above the measured lensing [42, 45] |

At equal fields the classes show different amounts of the effect.
MOND's law falls short in cluster cores at total fields where the transition zones of disk galaxies fit the relation.
It overshoots the lensing of the web, where it gives the boost of a galaxy's outskirts at the same baryonic field.
Against the Newtonian field of the baryons every departure is a surplus, whereas against MOND's law the clusters show more than it gives and the web shows less.

The boost law of §3 sets the boost by the local field as MOND's law does, and its interpolation function lies close to the simple function.
The four papers of this series therefore apply it to bodies only, and not above the mass threshold, a conventionally inferred host halo mass of about $`10^{13}`$ solar masses, which this paper takes from the data.
The dark sessile mass must remain uniform on galactic scales, since a part of it clustered within a galaxy would add a field that the baryons do not trace, which the tight scatter of the rotation curves constrains [3].
With the component above the mass threshold it holds 0.27 of the critical density, the matter density of the standard fits less that of the baryons [46], which enters Eq. (1).
With ordinary matter in the cosmic proportion, sessile mass has a mean density of about $`2.7\times10^{-27}\ \mathrm{kg\ m^{-3}}`$, negligible beside a body's stars and gas, since within Neptune's orbit it amounts to about $`10^{12}`$ kg, or $`5\times10^{-19}`$ of the Sun's mass.
Across the universe the order reverses, since the dark sessile mass holds about five times the 0.049 of the critical density that all ordinary matter holds [46], and gathered mass is only a part of the ordinary matter.
None of this paper's conclusions depends on the nature of the dark sessile mass, since the law's source is gathered mass, the stars and gas of bodies, and the dark sessile mass enters only through its mean density.
Papers III and IV take up its nature and the part of the effect that it produces beyond bodies.

## 3. The renewal growth boost law

The open-system model supplies two constitutive scales.
One is the de Sitter rate, $`H_{\rm dS}`$, which sets the floor of the fabric's growth and thus of its global expansion.
The other is the memory time, $`\tau_c = \zeta/\lvert K_0\rvert`$, written $`\tau_\zeta`$ in [23].
Through the floor relation of §2.1 the memory time equals $`\varepsilon_e^\ast/(3H_{\rm dS})`$, so the memory time and the set point represent one degree of freedom.

The boost law follows from three statements about the renewal around a body, on guidance, the store of excess and its readout, which we state here in brief and take up one by one in the subsections that follow:

1. A body's field guides the renewal.
Each renewal event is guided with probability $`1 - e^{-x_s}`$, where $`x_s = g/(cH_{\rm dS})`$ is the field of the gathered mass in units of the de Sitter acceleration, the total field for the sources of this paper.
This form holds at the counting factor of unity that §3.2 identifies.
2. A guided event smooths, re-laying its region of the material in alignment and removing its excess, whereas an unguided event roughens, adding a free volume $`\delta_{\text{fv}}`$ to that region.
By an identification of §3.3 the region is a layer, so each layer holds an excess of $`\delta_{\text{fv}}`$ times the number of roughening events since its last smoothing.
3. The excess lies along the field as folded material path that rulers and clocks do not register, since it displaces no point of the fabric, and it is observed only through the boost.
It lowers the conductivity of the static field along the stack of layers, so a given mass holds a steeper gradient, and the boost equals one plus the mean excess.

Since the field that guides the renewal is the field that the excess sets through the boost, the statements form a closed loop, which Figure 2 draws with the inputs and the output of the renewal.
The boost law, $`\nu = 1 + \delta_{\text{fv}}/(e^{x_s} - 1)`$, is the steady state of that loop, the boost at which the excess returns the field that sets the guided share, and §3.5 shows that it is unique at each baryonic field.

![A loop of four boxes, the total field, guidance, the store of excess and the readout, fed by the baryons, the expansion and the free volume, with orbits responding to the total field](https://figures.tgtenev.com/tenev2026-dark-matter-effect-i/zenodo-v2/renewal-process-tc.svg)

**Figure 2.** The renewal around a body as a loop of the three statements of §3, numbered as on the boxes, with its inputs and its output.
The field of the gathered mass, $`g`$, sets the drive, $`x_s = g/(cH_{\rm dS})`$, in units that the expansion sets.
The drive sets the guided share, $`\phi`$, of Eq. (4), which with the free volume sets the mean excess of the layers, $`\delta_{\text{fv}}(1 - \phi)/\phi`$, by Eq. (5).
The stretch, $`\bar\ell'`$, the material path per unit distance along the field, equals one plus the mean excess.
It lowers the conductivity along the field to $`1/\bar\ell'`$, Eq. (6), so the baryons' field, $`g_N`$, is boosted by $`\nu = \bar\ell'`$.
The boost law of Eq. (8) is the loop's steady state, and orbits respond to the total field.

Statements 1 and 2 make up one new postulate, the Threshold Renewal postulate, which §§3.2 and 3.3 state in full.
Statement 3 rests on identifications and on three inherited postulates, the Background Datum postulate of Tenev et al. [23] and the inclusion and lapse postulates of Tenev and Horstemeyer [24].
Their further postulate, that space is a thin elastic solid, this series takes as the model itself.
Nine identifications enter, each making an element of the fabric correspond to a behavior of ordinary materials that laboratory measurements establish, its material counterpart, which gives the element its physical meaning and our ground for adopting it.
No identification is derived, since the laboratory measures the material counterpart rather than the fabric, and §5.1 states which results rest on each.
Because the athermal clause denies the interface a temperature, a heat and a bath, each concept borrowed from materials science is defined in the fabric's own terms.
As in the statics of loaded structures, we evaluate the steady state without detailing how a disturbed region returns to it, which Paper II derives, and Appendix E gives the notation.

### 3.1 The requirements on the fabric's microstructure

The derivation rests on a few properties of the fabric's material, stated here as requirements, while a theory of the microstructure that derives them remains future work.
The fabric must be one material with the following parts, called sectors:

1. *A shear-bearing sector* that bears the whole shear load.
Its shear modulus, $`\mu_0`$, equals its rest energy density, $`u_0`$, at the datum, as in [23], and in every state differing from it only in the second sector's arrangement, so its transverse waves travel at $`c`$.
No configuration of it is denser than its uniform saturated state.
2. *A sector of discrete units* whose densest state is the template, the aligned arrangement in which neighboring units share one orientation.
Misaligned units hold a larger natural volume, whose excess, the free volume, displaces no point of the fabric, so rulers and clocks do not register it directly.
The packing of the units has no stiffness against strain or shear.
With the boundaries between misaligned units included, its configurational energy is datum energy.
3. *A sector that the renewal does not re-lay*, on which light and gravitational waves travel and whose charged faults are ordinary matter.
Its spacing exceeds the template's units by a factor of several, so its links span the folds that roughening lays into the template rather than following them.
The uniform growth adds to it by a process separate from the exchange that lays material, so the exchange's deposit around a static field adds nothing to it.

The density requirements of the first two sectors are the premises of the loose packing of roughening in §3.3.
Because the second sector's configurational energy is datum energy, the standing pattern of free volume produces no field of its own, by the Datum Energy corollary of the open-system model.
It changes only how the field of matter passes through the material, as §3.4 shows.
Paper II [25] supports the requirements, since by an argument just short of a theorem a fabric that saturates the causal bound must be a composite.
Folds laid into the lattice on which light travels would also turn rays through angles of order one, so light needs a sector that the renewal does not re-lay.
The separate-lattice architecture of Paper II meets the requirements with three components of the fabric's microstructure, the shear continuum, the orientational sector and the lattice of cells, the network on whose links light travels.
Their material counterparts are the matrix of a composite [47], the boundaries between misoriented grains of a polycrystal [48] and the artificial photon on the links of a frustrated magnet [49].
No ordinary material combines all three, and we name the sectors by their forms in this example, though the results below need only the stated requirements.

### 3.2 The first statement: guidance of the renewal by a drawn threshold

The Threshold Renewal postulate consists of the first two of the three statements of §3, statement 1 on guidance and statement 2 on the two modes of an event.
Statement 3, the readout of §3.4, is not part of the postulate, since it rests on identifications and inherited postulates, and the three statements together give the boost law.
Under statement 1, each renewal event compares the strain contrast across one catchment length with a threshold drawn afresh from an exponential law, and it is guided when the contrast exceeds the threshold.

A renewal event senses the strain that gathered mass imposes, which for every source of the boost law in this paper is the actual strain, $`\varepsilon`$, the strain that rulers and clocks measure.
The strain of sessile mass stays out of the drive, since the fabric was formed holding matter in the cosmic proportion and only a departure from that proportion strains its material, as Paper III [26] postulates.
We state the exclusion as a matter of principle, since Papers III and IV meet sessile mass that is not uniform, while within a galaxy it is uniform and the exclusion changes none of this paper's numbers.
The neutral strain, $`\varepsilon_n`$, is the strain at which the fabric would hold no stress, that of the natural configuration of Tenev et al. [23], in which the exchange lays new material.
Their difference, the elastic strain $`\varepsilon_e = \varepsilon - \varepsilon_n`$, drives the exchange.
Around a static field the actual strain stays at the value that the mass prescribes, while the exchange, laying more material where the actual volume exceeds the natural volume, brings the neutral strain to it [23, Sec. 6.1].
The imposed elastic strain therefore decays at the rate $`1/\tau_c`$, as the stress of a bolt held at a fixed length relaxes, and not as a member under a fixed load creeps.
Izabel [50] interprets the anomaly that MOND describes as a creep of an elastic space under the sustained load of matter, a long-term softening that raises the gravitational constant by a creep coefficient inferred from MOND's formula.
Here the imposed strain relaxes instead, and the boost is the steady state of the renewal, not a softening of the fabric.
The actual strain keeps its gradient, so the field, $`g = c^2\lvert\nabla\varepsilon\rvert`$ by the lapse potential of §3.4, sets the contrast that an event senses.

We identify the catchment length with $`\ell_c = c\ \tau_c`$, the distance that a signal at speed $`c`$ covers within the memory time, a time that matter leaves unchanged.
Its material counterpart is anelastic relaxation, a memory of strain that decays on a relaxation time [51].
Fed at speed $`c`$, a detector with such a memory integrates the signals that arrive within one memory time of travel, and we call that distance a telegraph length.
The signal's mediator remains unnamed here, an open problem of the microscopic model of a renewal event that several mechanisms could answer, and its speed is taken as that of transverse waves in the shear continuum.

The contrast is, by convention, the change in $`\varepsilon`$ across a window one catchment length long, centered on the event and laid along the gradient, $`\Delta\varepsilon_{\ell_c} = \lvert\nabla\varepsilon\rvert\ \ell_c`$, with $`\lvert\nabla\varepsilon\rvert`$ averaged along that length.
In an inverse-square field the average departs from the local gradient at a distance $`r`$ by a fraction $`(\ell_c/r)^2/4`$, under one percent beyond 1 kpc for the catchment length of at most 200 pc of §3.7.

We measure the contrast in units of the per-axis share of the set point, $`\varepsilon_e^\ast/3`$, and call the contrast in that unit the drive, the dimensionless measure of the field on which the share of guided events depends,

$$x_s = \frac{\Delta\varepsilon_{\ell_c}}{\varepsilon_e^\ast/3} = \frac{\lvert\nabla\varepsilon\rvert\ c\ \varepsilon_e^\ast/(3H_{\rm dS})}{\varepsilon_e^\ast/3} = \frac{c\ \lvert\nabla\varepsilon\rvert}{H_{\rm dS}} \quad (2)$$

Every constant of the growth interface cancels through the set point, leaving only the rate that defines it, $`H_{\rm dS}`$.
The drive is thus proportional to the field, $`x_s = g/(cH_{\rm dS})`$, so any field that it singles out, such as the scale of the boost law, equals $`cH_{\rm dS}`$ times a pure number.

Under statement 1, the threshold $`\theta`$ of an event is a strain drawn from the exponential law

$$p(\theta) = \frac{1}{\bar\theta}\ e^{-\theta/\bar\theta}, \qquad \bar\theta = \frac{\varepsilon_e^\ast}{3\kappa} \quad (3)$$

where $`\bar\theta`$ is the mean threshold and the counting factor, $`\kappa`$, is the per-axis share of the set point divided by the mean threshold.

We adopt as an identification that the mean threshold equals the per-axis share of the constitutive set point, so that $`\kappa = 1`$.
The mean threshold derives from the strain scale of the background renewal, which the homogeneous fabric undergoes without a field.
We identify that scale with the set point rather than with the larger residual strain, $`\varepsilon_e^\ast H/H_{\rm dS}`$, that the exchange holds when matter raises the expansion rate $`H`$ above its floor.
Its material counterpart is a constant of the medium, as in the athermal transformation of steels [52], and in Eq. (2) the mean threshold takes the part of the thermal energy in the supersaturation of crystal growth, $`\Delta\mu/k_BT`$.
By the floor relation the per-axis share, $`\varepsilon_e^\ast/3 = H_{\rm dS}\tau_c`$, is the strain that the floor adds along one axis in one memory time.
The contrast is the strain that the field spans along one axis over one telegraph length, so an event compares one axis with one axis over one memory time.
The strain $`\varepsilon`$ is volumetric, the strain on which the lapse depends, and outside a spherical body the fabric's solution puts the whole of it on the radius, in the bend [29].
A threshold with an independent strain scale would add a fitted constant and break the cancellation of the set point.
The counting factor therefore takes one of the values that the geometry of the comparison allows, which Appendix A gives with the fits at each.

The guided share, $`\phi`$, is the probability that the threshold of an event lies below the contrast, so that the event is guided,

$$\phi = \int_0^{\Delta\varepsilon_{\ell_c}} p(\theta)\ d\theta = 1 - e^{-\kappa x_s} \quad (4)$$

Because every event draws its threshold independently, $`\phi`$ is also the share of renewal events in a region, at one instant, that smooth, and no rate or elapsed time enters it.
Without a field every event roughens at the rate set by the reservoir, as in the background renewal, whose excess is uniform and defines no axis.
The exponential form of Eq. (3) arises when an event is guided by any one of many independent triggers that lie at random along the axis of strain, with a mean spacing $`\bar\theta`$.
The number of triggers below the contrast then follows a Poisson distribution of mean $`\kappa x_s`$, and Eq. (4) is the probability that it is not zero.
The threshold, the strain of the first trigger, then follows Eq. (3), as the wait for the first event of a Poisson process does.
Many microscopic processes give such independent triggers, so the threshold law admits many realizations of a renewal event and commits to none of them.
It is also the only continuous law without memory and the least informative for a positive threshold of given mean, and §5.1 gives its precedents in materials.
With no heat bath, the agitation that each loosely laid event delivers to its neighbors drives the rates, and Paper II's self-noise closure requires it to sustain the exchange.
The origin of the threshold law and of its mean belongs, with the signal's mediator, to the microscopic model of a renewal event, which further requirements on the microstructure will narrow among its possible realizations.

### 3.3 The second statement: the excess that roughening lays on a layer

We call the region that one renewal event re-lays its renewal domain, or domain.
Under statement 2 a guided event smooths, re-laying its domain in alignment with the template and removing all of its excess.
An unguided event roughens, laying the domain without alignment and adding the free volume per roughening event, $`\delta_{\text{fv}}`$, a fraction of a unit's natural volume.
By the requirements of §3.1 roughening packs a domain loosely, since neither the shear continuum nor the template has a state denser than its ordered one.

Alongside the postulate we adopt sector selectivity as an identification, by which a renewal event re-lays only the orientational sector, after damage mechanics, in which damage degrades some responses of a material and leaves others intact [53].
It exempts the shear continuum as well as the lattice of cells.
The excess therefore enters neither the fabric's shear nor the lattice of cells, which holds matter, light and gravitational waves.
We also identify a renewal domain as a layer across the field, renewing as a whole and holding its excess along its normal.
Its material counterparts are a martensite plate formed in one rapid event [54], the rafts of a nickel superalloy [55] and a layered crystal swelling along its stacking axis alone [56, 57].
A smoothing lays the layer across the local field, and where the transmitted flux of §3.4 and the gradient differ in direction, Paper II identifies the layer as laid across the flux.

We call length measured along the material, folds included, the material path.
A roughening event adds $`\delta_{\text{fv}}`$ to its layer along its normal, so a layer holds one plus its excess of material path for each unit of its thickness.
The excess accumulates across re-layings, as the large boosts of galaxy outskirts require.
Over a volume one catchment length across, the material path per unit distance along the field equals one plus the mean excess of the layers there, and we call it the radial eigenstretch, $`\bar\ell'`$, or simply the stretch.
Section 3.4 shows how the stretch acts on the field, and §3.7 gives the reason for averaging it over that volume.

In the steady state, which the rule of the two modes leaves unchanged, the number $`k`$ of roughening events since a layer's last smoothing follows a geometric distribution.
Among the events in a region at one instant, the share $`1 - \phi`$ adds $`\delta_{\text{fv}}`$ each while the share $`\phi`$ removes the mean excess, and the two cancel:

$$\begin{gathered} P(k) = \phi\ (1 - \phi)^k, \qquad \langle k\rangle = \frac{1 - \phi}{\phi} \\
(1 - \phi)\ \delta_{\text{fv}} = \phi\ (\bar\ell' - 1) \quad\Longrightarrow\quad \bar\ell' - 1 = \delta_{\text{fv}}\ \frac{\mathcal{U}}{\mathcal{G}}, \qquad \frac{\mathcal{G}}{\mathcal{U}} = \frac{\phi}{1 - \phi} = e^{\kappa x_s} - 1 \end{gathered} \quad (5)$$

Here $`\mathcal{G}`$ and $`\mathcal{U}`$ are the numbers of smoothing and roughening events per domain per unit time, and only their ratio enters, while their sum, $`\Gamma = \mathcal{G} + \mathcal{U}`$, set by the reservoir, cancels, so the steady state needs no clock.
The balance assumes that a smoothing has laid every domain as a layer, as holds wherever the field guides the renewal.
As the drive vanishes the mean excess grows without bound, an outer limit of the boost law that Paper III [26] treats.
The excess is natural volume of the orientational sector and not an elastic strain.
The net flux of the exchange responds only to elastic strain, which it relaxes at the rate $`1/\tau_c`$ [23], so the excess changes only at renewal events.
A region that holds the steady state keeps it, and at a given drive the balance, linear in the excess, has one solution.
Figure 3 draws the steady state around a galaxy's baryons.
Glasses [58] and the voids of irradiated metals [59] motivate the store, since in both, disordering events leave an excess volume that persists until an ordering process, such as annealing, removes it.

![Layers of the material laid across the field around a body, thin where just smoothed and drawn thicker where roughening has added excess, above strips that give the guided share and the mean excess along a line through the body](https://figures.tgtenev.com/tenev2026-dark-matter-effect-i/zenodo-v2/renewal-layers-tc.svg)

**Figure 3.** The steady state of the renewal around a galaxy's baryons, from Eq. (5) at a free volume of 0.19, with their field taken as that of a point mass.
Each stroke is a layer laid across the field, blue where just smoothed and vermilion where roughened since, drawn thicker the more excess it holds.
The thickness stands for material path folded below the spacing of the cells, which displaces no point of the fabric, so rulers and light register no bumps.
Clocks and bodies in free fall register none either, since the stretch acts on the field only through its mean over a volume one catchment length across, which holds thousands of layers.
The dashed ring marks the crossover radius $`r_0`$, where the total field equals the scale $`a_0`$ of §3.5, at 0.5 to 17 kpc for $`10^8`$ to $`10^{11}`$ solar masses of baryons.
In the strips below, along the horizontal line through the body, the guided share falls outward to 0.16 at $`r_0`$, where the mean excess reaches one.
The pattern shows one instant, and the layers are drawn far larger than their true size.

### 3.4 The third statement: the excess as a conductivity of the lapse

The incoherence premise, which we adopt as an identification, holds that a roughening event misaligns each unit of its layer at random, independently of its neighbors.
No contrast above the threshold aligns them, and the material counterpart is an untextured polycrystal, whose independently oriented grains expand isotropically in sum [47, 48].
The bends of the units then add up to no coherent displacement, and since random bends leave a net strain quadratic in their slope, roughening cannot buckle the cells.
The excess is folded within the orientational sector below the cell spacing, and we call that folded material path the crimp.
The crimp is an eigenstrain of the material path in the sense of Mura [60], one that neither displaces nor stresses the material, since it stays folded below the cell spacing in a sector without stiffness.

Rulers and clocks, made of matter whose charged faults belong to the lattice of cells, measure distances between points rather than lengths along the folded path.
The two differ only by the crimp, and only their ratio along the field, the stretch, enters the boost law, as a coefficient of the conductivity derived below.
No metric of the material path enters beyond this ratio, and the distances in the equations are those that rulers measure.
Around a body the crimp lies radially, so a sphere of radius $`r`$, as rulers measure it, keeps its area $`4\pi r^2`$, while a radial distance $`\Delta r`$ contains $`\bar\ell'\Delta r`$ of material path.

The inclusion postulate of Tenev and Horstemeyer [24] states that matter of density $`\rho`$ prescribes the strain $`\varepsilon`$, and their lapse postulate gives clock rates as $`d\tau/dt = (1 + \varepsilon)^{-1}`$.
Without a stretch the source equation, $`\nabla^2\varepsilon = -4\pi G\rho/c^2`$, gives the Newtonian potential $`\Phi_N = -c^2\varepsilon`$.
In the open-system model the static field of a single body is the bend of the fabric, and the lapse depends on the bend's volumetric strain [23, Sec. 3.2].
Clocks respond to the lapse potential $`\Phi = -c^2\varepsilon`$, and light also to the potential $`\Psi`$ of the spatial metric $`(1 - 2\Psi/c^2)\ \delta_{ij}`$.
At linear order both obey Gauss laws of the same form and source, the inclusion postulate, $`\nabla^2\Phi = 4\pi G\rho`$, and the Hamiltonian constraint, $`\nabla^2\Psi = 4\pi G\rho`$.

We take the static field of gathered mass, by identification, to be transmitted through one local law of the material for both potentials, relating the field at each element to that at adjacent elements.
Its material counterpart is an inclusion whose misfit the matrix passes from element to element [60].
The local law keeps its flat form where the material is unfolded, so the material transmits the field with unit conductivity along its path.
Counting paths gives the conductivity of the crimped material along and across the layers' normal, a unit axis $`\hat n`$.
Along $`\hat n`$ the flux crosses $`\bar\ell'`$ of material path per unit distance in series, so the conductivity is $`1/\bar\ell'`$.
Across $`\hat n`$ the paths keep their length and a unit cross-section holds $`\bar\ell'`$ of material in parallel, so the conductivity is $`\bar\ell'`$.
Paper II derives this count for a slab, taken over a volume one catchment length across, where §3.7 identifies the stretch as acting, so the layers enter through their mean excess.
The flux of each potential therefore obeys the uniaxial conductivity equation,

$$\partial_i\big(C^{ij}\ \partial_j\Phi\big) = \partial_i\big(C^{ij}\ \partial_j\Psi\big) = 4\pi G\hat\rho, \qquad C^{ij} = \bar\ell'^{-1}\ \hat n^i\hat n^j + \bar\ell'\ \big(\delta^{ij} - \hat n^i\hat n^j\big) \quad (6)$$

where $`\hat\rho`$ is the gathered mass per unit volume as rulers measure it, the density measured by photometry.
The stretch reweights the differential operator while leaving the matter source unchanged.
We call $`C^{ij}`$ the conductivity because Eq. (6) takes the form of steady conduction, even though nothing in the fabric conducts heat or charge.
We call this view, in which the stretch enters $`C^{ij}`$ rather than the measuring instruments, the conductivity interpretation.
Its material counterpart is a laminate, which conducts at the harmonic mean of its layers along its stacking axis and at the arithmetic mean across it.
These are the two coefficients of Eq. (6) and the two Wiener bounds reviewed by Milton [47].

Because the path count depends only on the material path and not on the potential, the two equations of Eq. (6) differ by $`\partial_i[C^{ij}\partial_j(\Psi - \Phi)] = 0`$.
Since $`C^{ij}`$ is positive definite, the only solution vanishing far from the body is $`\Psi = \Phi`$.
The potentials are therefore equal for any conductivity and in any static geometry, with the stretch entering the spatial metric at order $`\Phi/c^2`$ through the flux, as the bend of a mass does.
Light responds to the spatial metric as strongly as to the lapse, while slow orbits respond to the lapse alone, so lensing and orbits infer equal masses, the optical equality, at linear order in static fields.
The stretch thus acts on time as much as on space, since it deepens the lapse, which slows clocks, as much as the potential of the spatial curvature.
Light keeps its local speed, $`c`$, since it travels on the lattice of cells, which the crimp does not enter.
Appendix B excludes the alternative, a stretch of the radial metric that rulers would measure, through which the conductivity interpretation and the local law are identifications supported by elimination.

The excess varies from layer to layer, and at the Sun's position in the Galaxy three layers in ten hold none while the mean excess is 0.44.
The field nonetheless shows no jump between layers, since under the scale-selective coupling of §3.7 the stretch acts on it only through its mean over a volume one catchment length across.
By Paper II's estimate such a volume holds at least 6,050 domains, so the field varies among such volumes by a fractional rms of at most 0.5 percent at the Sun and 1.3 percent at a boost of 30.
The variation is a graininess of the field on the scale of the catchment length, 30 to 200 pc, and it averages away over larger regions.
A wide binary $`10^4`$ astronomical units across meets an almost uniform field, changing across it by less than $`10^{-3}`$ of the pair's internal acceleration.
Since by Paper II the renewal redraws the pattern many times over an orbit of some $`10^8`$ yr, the variation adds less than 0.006 dex to the scatter of the relation, whose intrinsic scatter lies below 0.057 dex [3].

Written on the metric of the material path, stretched by $`\bar\ell'`$ along $`\hat n`$, the covariant inclusion postulate of Tenev and Horstemeyer [28] gives the equation for $`\Phi`$ in Eq. (6) exactly, as Paper II's Appendix A.1 shows.
The open-system model derives the source equation beneath Eq. (6) only outside a single spherical body [23, Sec. 3.2], so for combined sources, such as a galaxy's stars and gas, the equation rests on the postulate alone.

In spherical symmetry the axis is radial, and Eq. (6) reduces to a local relation between the stretch at a radius and the boost there, which we call the readout.
Gauss's law over a spherical shell of radius $`r`$ sets the transmitted flux by the enclosed mass $`M`$:

$$\begin{gathered} 4\pi r^2\ \bar\ell'^{-1}\ \Phi' = 4\pi G M \\
\therefore\quad \Phi' = \frac{G M\ \bar\ell'}{r^2} = \bar\ell'\ g_N, \qquad v^2 = r\ \Phi' = \frac{G M\ \bar\ell'}{r} \end{gathered} \quad (7)$$

which is exact apart from the weak-field approximation.
Because the mass sets the flux rather than the gradient of the lapse, the stretch equals the boost, $`\nu = g/g_N`$, the ratio of the total acceleration $`g = \Phi'`$ to the baryons' Newtonian acceleration, $`g_N`$.
The boost's inverse, $`\mu = 1/\nu`$, is MOND's interpolation function.
For the metric $`ds^2 = -(1 + 2\Phi/c^2)\ c^2dt^2 + B\ dr^2 + r^2 d\Omega^2`$ the radial geodesic equation [28] of a circular orbit balances the clock term against the centripetal term, and their common factor $`1/B`$ cancels.
The Doppler speed therefore satisfies $`v^2 = r\ \Phi'`$ up to lapse corrections of order $`\Phi/c^2`$, whatever $`B`$, so a Newtonian observer infers an unseen mass $`(\bar\ell' - 1)\ M`$.
Since neither radial nor transverse distances are stretched, the abscissa of a rotation curve tracks the true radius, and the boost resides in the Doppler velocity alone.

### 3.5 The law and its acceleration scale

The boost law relates the total field to the baryons' field through the balance of Eq. (5) and the readout of Eq. (7).
In MOND's units the drive is $`X = g/a_0`$, proportional to $`x_s`$, and the scale $`a_0`$ is the crossover field, defined, as in MOND's simple function, by a steady excess of one and a boost of 2.
Because the excess equals one at $`X = 1`$, the exponent of Eq. (5) is $`\kappa\ x_s = \lambda X`$ with $`\lambda = \ln(1+\delta_{\text{fv}})`$, and we call $`\mathcal{G}/\mathcal{U} = e^{\lambda X} - 1`$ the guidance law, linear in the drive where the guided share is small and hardening exponentially as it saturates.
The guided share at the crossover is $`\delta_{\text{fv}}/(1 + \delta_{\text{fv}})`$, or 0.16 at a free volume of 0.19, the value at which we evaluate derived quantities.

The boost law sets the stretch at each point by the drive there, $`\bar\ell' = \nu(X)`$, so the stretch depends neither on its values at neighboring points nor on how the region reached the steady state.
With the guidance law, Eq. (5) gives the boost as an algebraic function of the drive,

$$\nu(X) = 1 + \frac{\delta_{\text{fv}}}{e^{\lambda X} - 1}, \qquad \mu(X) = \frac{e^{\lambda X} - 1}{e^{\lambda X} - 1 + \delta_{\text{fv}}} \quad (8)$$

the simple interpolation family in total-field form.
The family becomes MOND's simple function as the free volume tends to zero, whereas the fitted value of about 0.19 adds an exponential hardening.
Because $`X = Y\nu`$, where $`Y = g_N/a_0`$ is the baryons' field in the same units, the boost at a given baryonic field follows from solving $`Y = X\mu(X)`$, which has a unique solution since $`X\mu(X)`$ rises monotonically with $`X`$.

The deep-MOND exponent follows from the threshold law.
Its probability density, $`p(\theta)`$ of Eq. (3), which we call the threshold density, is finite at zero, so the guided share is proportional to the drive in weak fields.
As a corollary of the postulate, renewal does not tell one body's field from another's, since each event compares the strain contrast that all the gathered mass imposes against its threshold.
By a second corollary, renewal couples to the boosted field rather than to a counterfactual field of the baryons alone, so the steady state closes on $`X`$ itself.
Where the guided share is small the guidance law is linear, $`\mathcal{G}/\mathcal{U} \approx \lambda X`$, giving $`\nu - 1 = 1/(sX)`$ with the dilute slope $`s = \lambda/\delta_{\text{fv}}`$, an exponent of $`-1`$ in the mechanism's own argument.
The radial-acceleration relation is plotted against the baryonic field, $`Y = X/\nu`$, and deep in the weak-field regime, where $`\nu \gg 1`$, substituting $`X = Y\nu`$ into $`\nu \approx 1/(sX)`$ yields $`\nu^2 = 1/(sY)`$ and

$$\nu = (sY)^{-1/2} \quad (Y \ll 1) \qquad\Longrightarrow\qquad g = \sqrt{a_0\ g_N/s} \quad (9)$$

which recovers the deep limb with exponent $`-1/2`$ exactly and with it the baryonic Tully–Fisher relation $`v^4 = (a_0/s)\ GM`$.
The deep normalization is therefore $`a_0/s`$, the scale divided by the dilute slope, whereas the crossover defines $`a_0`$.
A threshold density that vanished at zero as a power of the threshold, $`p(\theta) \propto \theta^{m-1}`$, would give $`\mathcal{G}/\mathcal{U} \propto X^m`$ in weak fields and a deep exponent of $`-m/(1+m)`$.
The measured exponent $`-1/2`$ therefore encodes $`m = 1`$, a threshold density that is finite at zero.

With the exponential threshold law the interpolation function is a one-parameter family.
Near the crossover it lies close to MOND's simple function, $`\nu(X) = 1 + 1/X`$, and equals it at $`X = 1`$.
At small $`X`$ it has the dilute slope $`s`$, 0.92 at a free volume of 0.19, and at large $`X`$ it hardens toward Newtonian dynamics at an onset $`X_{\text{onset}} = \xi_\ast/\lambda`$.
We call the fields below the hardening the live regime.
By the convention adopted for the onset, $`\xi_\ast \approx 0.657`$ is the root of $`e^{\xi_\ast} - 1 = \sqrt2\ \xi_\ast`$, where the guidance law reaches $`\sqrt2`$ times its linear extrapolation, which puts the onset at $`X = 3.8`$ at a free volume of 0.19.
Appendix C shows that the curve's shape depends little on the form of the threshold law, though only the exponential law relates the scale to the free volume in the clean form of Eq. (10).

The acceleration scale is the crossover field, which the guidance law places at $`X = 1`$.
In physical units it equals the floor's acceleration divided by a divisor, $`\mathcal{D}`$,

$$a_0 = \frac{cH_{\rm dS}}{\mathcal{D}}, \qquad \mathcal{D} = \frac{\kappa}{\ln(1+\delta_{\text{fv}})} \quad (10)$$

which contains no free constant beyond the free volume once the counting factor, the ratio of two strains, is set.
The telegraph length makes the drive $`x_s = g/(cH_{\rm dS})`$, and the mean threshold gives $`\kappa = 1`$, which also rests on the convention that the contrast spans one catchment length, so the scale is $`a_0 = cH_{\rm dS}\ln(1+\delta_{\text{fv}})`$.
Its one material constant, the free volume, sets how far below the floor's acceleration the scale lies, as well as the dilute slope and the onset.
The free volume is therefore the one material parameter that the boost law adds to the open-system model.

The scale thus rests on two identifications that tie it to the de Sitter rate, from which the unknown set point cancels, so it tracks that rate and stays frozen in cosmic time.
Its coincidence with the expansion rate becomes two expressions of one material rate.
Through Eq. (10) any scale corresponds to some free volume, so the relation explains the coincidence only insofar as the required free volume is plausible for a material.
The rotation curves imply about 0.19 without measuring it independently, as §4.2 shows.
Since Eq. (1) equates the floor to the cosmological-constant rate, $`H_{\rm dS} = c\sqrt{\Lambda/3}`$, the coincidence between $`a_0`$ and $`\Lambda`$ that Famaey and McGaugh [8] highlight is structural as well.
A mean threshold that tracked the present residual strain would make the scale evolve as $`cH(z)/\mathcal{D}`$, 21 percent above the frozen scale today.
The free volume would absorb that difference, so only the evolution is testable, which §4.3 tests.

We evaluate the divisor with $`H_{\rm dS} = \sqrt{\Omega_\Lambda}\ H_0`$ and $`\Omega_\Lambda = 0.6847`$ from the Planck 2018 fit [46], so $`\sqrt{\Omega_\Lambda} = 0.8275`$ and $`H_0 = 1.2085\ H_{\rm dS}`$, with $`H_0`$ from 67.4 km/s/Mpc in that fit to 73 km/s/Mpc on the local distance ladder [61].
Our primary fits impose the scale relation, so the boost law has one fitted constant, the scale, which sets the free volume, and for $`\kappa = 1`$ the relation ties the expansion floor to the free volume inferred in galaxies:

$$\mathcal{D}\ \ln(1+\delta_{\text{fv}}) = 1, \qquad \mathcal{D} = cH_{\rm dS}/a_0 \quad (11)$$

The relation applies to the scale of the guidance law, whose crossover, $`\mathcal{G} = \delta_{\text{fv}}\ \mathcal{U}`$, defines $`a_0`$, and so it holds for a scale fitted with Eq. (8) and not with a different interpolation function.

### 3.6 The field equation of the steady state

Setting the stretch to its steady-state value at the local total field closes the conductivity equation of Eq. (6) into the field equation of the steady state,

$$\partial_i\big(C^{ij}\ \partial_j\Phi\big) = 4\pi G\hat\rho, \qquad \bar\ell' = \nu(\lvert\nabla\Phi\rvert/a_0) \quad (12)$$

The closure uses the field of the gathered mass, which the interface cannot tell apart body by body, and the stretch amplifies it while exerting no force of its own.
The rotation curves test the amplification on a galaxy's own stars and gas.
They do not test the exclusion of sessile mass from the source, such as diffuse gas at rest in the fabric inside a galaxy's stretched region, which Paper III [26] treats.
Equation (12) holds above the catchment length, where the averaged field matches the local one, and in spherical symmetry it gives exactly the algebraic relation, $`g = \bar\ell'\ g_N`$ with $`\bar\ell' = \nu(g/a_0)`$.
Our fits test that relation and apply it to disks as an approximation, an input of the paper.

Beyond spherical symmetry, wherever the layer normal aligns with the field, the flux runs along that normal and only the axial coefficient acts.
Because $`1/\bar\ell' = \mu`$, Eq. (12) then reduces to exact AQUAL [16] with the model's interpolation function,

$$\nabla\cdot\big[\mu(\lvert\nabla\Phi\rvert/a_0)\ \nabla\Phi\big] = 4\pi G\hat\rho \quad (13)$$

once layer alignment, an identification, is adopted.
Its material counterpart is rafting in nickel superalloys, whose precipitates coarsen under tension into plates across the stress axis [55].
Paper II shows that, with each new layer laid across the transmitted flux, the layers' aligned state is a fixed point of the renewal, stable for a uniform axis.

### 3.7 The Newtonian screen below the catchment length

Because the drive is a strain contrast across one catchment length, the boost law responds to the field averaged over that length rather than to finer structure.
Along a line from the edge of a body of size $`R \ll \ell_c`$, the body's own field averages down to a fraction of order $`R/\ell_c`$ of its edge value.
Averaged over a volume one catchment length across, as the scale-selective coupling below requires, Gauss's law reduces it to at most a fraction of order $`(R/\ell_c)^2`$.
The guidance of the renewal around such a compact system is thus governed by the ambient field, and the system develops no stretch pattern of its own.

We further identify the field coupling as scale-selective: the stretch acts on the field averaged over a volume one catchment length across, through its own mean over that volume, while field structure on finer scales couples to nothing.
The coupling gives the loop of Figure 2 one resolution in both directions, since the renewal senses the field only over a catchment length and so sets the stretch only as a mean over such a volume.
One of its material counterparts is a nanocrystalline ferromagnet, whose grains finer than the exchange length act on the magnetization through their mean anisotropy [62].
The other is the anomalous skin effect of a pure metal, whose current follows the field averaged over a mean free path [63, 64].
As a split of the stored gravitational energy, the coupling places a soft AQUAL term on the volume-averaged field and bare Newtonian stiffness on the remainder.
The split is translationally invariant, as conservation of momentum requires.
Its field equation is nonlocal, since the coupling relates the field at each point to its average over a surrounding volume one catchment length across, and this series does not write that equation out.

Under this coupling a system smaller than the catchment length moves in the ambient field plus its own unboosted Newtonian field.
The alternative, an ambient-stretch coupling, would let the conductivity of Eq. (6) act on the system's internal field.
With the layers round the Sun aligned with the Milky Way's field, the Sun's own field toward the Galactic center would fall to 0.69 of its transverse field, which the planetary ephemerides rule out.
With the axis following the system's own field instead, the ambient stretch would rescale its dynamics uniformly, a form that the velocities of globular clusters disfavor in Paper II.
The screen gives the field equation a short-distance cutoff absent from AQUAL, so the model behaves as AQUAL above the catchment length and as Newtonian gravity in a uniform external field below it.

Observational bounds bracket the catchment length, $`\ell_c = c\ \varepsilon_e^\ast/(3H_{\rm dS})`$, because the open-system model does not yet derive the set point.
Classical dwarf spheroidal galaxies, with half-light radii of 0.2 to 1 kpc, follow the boost law [8], so $`\ell_c \lesssim 200`$ pc.
Globular clusters, traced to tens of parsecs, show none of the boosts of 1.02 to 2.13 that MOND predicts, so the catchment length exceeds them.
The window of roughly 30 to 200 pc is an estimate, and Paper II's kinetics place a floor of 58 pc inside it at the adopted fast edge of the equilibration time, $`10^3`$ yr.

The Sun's crossover shell, where solar gravity drops to $`a_0`$, has a radius near 0.038 pc, and wide binaries of the Solar neighborhood span 0.01 to 0.15 pc.
Across the window both lie below the catchment length by factors of about 200 to 20,000.
Even at 30 pc a wide binary $`10^4`$ astronomical units across keeps only about $`2\times10^{-3}`$ of its internal field in a line average from its edge and at most $`3\times10^{-6}`$ in a volume average.
The Milky Way's field at the Sun, about $`2\times10^{-10}\ \mathrm{m\ s^{-2}}`$, therefore governs the renewal throughout the Solar neighborhood, and the model predicts a null boost in wide binaries, where current Gaia analyses conflict [21, 22].

The ultra-faint dwarfs Segue 1 and Reticulum II, with half-light radii of about 21 and 32 pc [65, 66], have velocity dispersions an order of magnitude above Newtonian expectations [32, 33].
The screen predicts Newtonian dynamics for both and leaves their dispersions unexplained, as Paper II's §6.4 details.
Since the catchment length is a constant of the medium, a value below Segue 1's 21 pc would unscreen it but also globular clusters of similar size whose dynamics are Newtonian, such as Palomar 14 [34, 35].

## 4. The boost law in galaxies: the rotation curves

### 4.1 The sample and the fit

Our primary test uses the SPARC database of Lelli, McGaugh, and Schombert [1], 175 disk galaxies with homogeneous 3.6 μm surface photometry.
The standard quality cuts, which remove the lowest quality flag, $`Q = 3`$, and face-on inclinations below $`30^\circ`$, leave 153 galaxies with 3,168 velocity points, of which our fits use the 3,165 with positive net baryonic acceleration.
Throughout this section "the law" means the boost law's algebraic relation, $`g = \nu(g_N/a_0)\ g_N`$, evaluated on SPARC's published mass models.
For thin disks it approximates the AQUAL field equation rather than solving it, as Brada and Milgrom [67] showed, and it approximates Eq. (13) in the same way.

At each radial point $`R`$ the predicted circular speed is $`V_{\text{pred}} = \sqrt{\nu(g_{\text{bar}}/a_0)\ g_{\text{bar}}\ R}`$, with the published baryonic decomposition $`g_{\text{bar}} = g_{\text{gas}} + \Upsilon_d\ g_{\text{disk}} + \Upsilon_b\ g_{\text{bulge}}`$.
For a total-field law such as Eq. (8), $`\nu(g_{\text{bar}}/a_0)`$ is evaluated at the drive $`X`$ that solves $`Y = X\mu(X)`$.
Each point is weighted by $`1/\sigma_{\text{pt}}^2`$, where $`\sigma_{\text{pt}}^2 = \sigma_V^2 + (0.05\ V_{\text{obs}})^2`$ combines the reported velocity uncertainty with a five-percent floor.
On a smooth model of the SPARC disks the drive averaged over one catchment length matches the local field to within one percent at all but 70 of the 2,859 points beyond 1 kpc.
At those 70 the departure is at most 4.2 percent.
Inside 1 kpc lie 309 of the 3,168 points across 111 galaxies, with 124 inside 0.5 kpc, where the departure has a median of about 5 percent for a catchment length of 200 pc.
We use the local field there as well.

Each galaxy enters the global objective through a profile likelihood over its stellar mass-to-light ratios, the disk ratio $`\Upsilon_d`$ and, for the 31 bulged galaxies, the bulge ratio $`\Upsilon_b`$.
Their lognormal priors have a width of 0.10 dex [3] and centers of 0.5 and 0.7 $`M_\odot/L_\odot`$ at 3.6 μm.
Following Li, Lelli, McGaugh, and Schombert [3], the distance factor, $`f = D/D_{\text{cat}}`$, and the inclination, $`i`$, are nuisance parameters under Gaussian priors around their catalog values.
They enter through one combined factor $`q`$, in Eqs. (D1) and (D2) of Appendix D.
The constrained fit steps along the scale relation $`a_0 = cH_{\rm dS}\ln(1+\delta_{\text{fv}})`$, refitting every galaxy's nuisance parameters at each step.
In the two-constant fit that tests Eq. (11) in §4.2, $`a_0`$ is optimized freely at each trial value of $`\delta_{\text{fv}}`$.
Imposing Eq. (11) leaves the boost law with a single global parameter, $`a_0`$, as each competing function has, so every $`\Delta\chi^2`$ between interpolation functions compares models with equal numbers of free parameters.
Each $`\Delta\chi^2`$ is the competing function's $`\chi^2`$ minus that of Eq. (8), so positive values favor our law.

Statistical uncertainties are the parabolic half-widths at $`\Delta\chi^2 = 1`$.
Points within a galaxy correlate strongly, so we compute galaxy-clustered uncertainties from 2,000 bootstrap resamplings of the 153 galaxies, which are two to three times as wide, and all significances below use them unless noted.
Appendix D gives the procedure in full, the sixteen variants of the analysis that check its robustness and the dependence of the fitted scale on the regression objective.

### 4.2 The fits to the SPARC rotation curves

The first test is of the shape of the interpolation function.
Because Eq. (8) reduces to MOND's simple function, $`\nu(Y) = 1/2 + (1/4 + 1/Y)^{1/2}`$, as $`\delta_{\text{fv}} \to 0`$, comparing the two with one fitted global constant each isolates the exponential hardening at high acceleration.
Our constrained law achieves $`\chi^2 = 4323.2`$, against 4350.3 for the simple function, a lead of $`\Delta\chi^2 = +27.1 \pm 17.2`$, or 1.6σ, so the rotation curves alone do not distinguish the two shapes decisively.
With catalog distances and inclinations fixed the lead grows to $`+63 \pm 26`$, or 2.4σ.
Against the empirical function that McGaugh, Lelli, and Schombert [2] fitted to the radial-acceleration relation, $`\nu(Y) = 1/(1 - e^{-\sqrt{Y}})`$, our law leads by an insignificant $`\Delta\chi^2 = +3.5 \pm 6.7`$, or 0.5σ, the two curves agreeing to 0.009 dex rms across the data.
In all eight variants of Appendix D that fix catalog distances, however, the empirical function outperforms our law by 8.9 to 58.4 in $`\chi^2`$, or 1.0σ to 3.0σ.
MOND's steeper standard function, $`\mu(X) = X/\sqrt{1+X^2}`$, trails our law by $`\Delta\chi^2 = +168 \pm 77`$, or 2.2σ, a secondary comparison, since the rotation curves already preferred the simple function [8, 68, 69].
The residual scatter about our constrained law is 0.110 dex, matching the observational uncertainties, as Figure 4 shows.

![The radial-acceleration relation of the SPARC galaxies against the law and MOND's simple function, with binned residuals](https://figures.tgtenev.com/tenev2026-dark-matter-effect-i/zenodo-v2/boost-law-rar-tied.svg)

**Figure 4.** The radial-acceleration relation of the 153 SPARC galaxies against the renewal growth boost law and MOND's simple function.
Upper panel: the 3,165 measurements in gray, our constrained law in solid blue and the simple function in dashed orange, at their best-fit scales of $`0.97\times10^{-10}`$ and $`1.08\times10^{-10}\ \mathrm{m\ s^{-2}}`$.
The black dashed line marks Newtonian gravity and the black dotted line the deep-MOND asymptote $`g_{\text{obs}} = \sqrt{a_0\ g_{\text{bar}}}`$, above which our law sits by a factor $`s^{-1/2} \approx 1.05`$ in the deep limit, where $`s`$ is the dilute slope of Eq. (9).
Lower panel: mean logarithmic residuals in bins of $`g_{\text{bar}}`$ 0.25 dex wide, largest in the highest bin, at 0.066 dex for our law and 0.074 dex for the simple function.

The constrained minimum of Figure 5(a) lies at

$$\begin{gathered} a_0 = (0.97 \pm 0.07)\times10^{-10}\ \mathrm{m\ s^{-2}} \\
\delta_{\text{fv}} = 0.197 \pm 0.016\ \text{at}\ 67.4\ \text{km/s/Mpc}, \quad 0.182 \pm 0.015\ \text{at}\ 73\ \text{km/s/Mpc} \end{gathered} \quad (14)$$

with galaxy-clustered uncertainties.
That scale is about $`cH_0/7`$, namely $`cH_0/6.7`$ at 67.4 km/s/Mpc and $`cH_0/7.2`$ at 73 km/s/Mpc.
The 68 percent clustered intervals of $`\delta_{\text{fv}}`$ span 0.180 to 0.213 and 0.167 to 0.197 at the two Hubble constants, with unclustered half-widths of 0.006 and 0.005.
Widening the stellar priors to 0.25 dex shifts $`\delta_{\text{fv}}`$ by less than 0.001.
Among laboratory glasses, which behave as marginal solids [58] akin to Paper II's model of the fabric's interface, vitreous silica traps a free volume of about 0.20.
That value is the glass's excess volume over quartz as a fraction of the volume of quartz, from densities of 2.20 and $`2.65\ \mathrm{g\ cm^{-3}}`$ [70, 71], as $`\delta_{\text{fv}}`$ is a fraction of a unit's natural volume.
Our 0.197 at 67.4 km/s/Mpc lies within 0.5σ of it.
Across the sixteen treatments $`\delta_{\text{fv}}`$ ranges from 0.15 with catalog distances fixed to 0.24 with mass-to-light ratios pinned, and our law outperforms the simple function in fifteen of them.
We evaluate illustrative derived quantities at $`\delta_{\text{fv}} = 0.19`$, within 0.01 of the best fit at both Hubble constants and 1.4 in $`\chi^2`$ above the minimum at 67.4 km/s/Mpc.
At the constrained best fit the deep normalization $`a_0/s`$, which governs the baryonic Tully–Fisher relation, equals $`1.07\times10^{-10}\ \mathrm{m\ s^{-2}}`$.
Deep in the weak-field regime below $`g_{\text{bar}} = 10^{-11}\ \mathrm{m\ s^{-2}}`$, with stellar mass-to-light ratios pinned to 0.5 and 0.7 and distances at catalog values, the algebraic relation matches the binned normalization of the radial-acceleration relation to within 1 percent.

Paper II solves the field equation, Eq. (13), in full for disks of finite thickness and compares that solution with the fits reported here.

These fits depend on the normalization of the stellar mass-to-light ratios, uncertain by about 20 percent [2].
With the centers of both priors raised 10 and 20 percent, the algebraic relation's $`\chi^2`$ on SPARC's field rises by 5 and 34, and its lead over the simple function grows to $`44.5 \pm 17.9`$ and $`60.6 \pm 18.7`$, or 2.5σ and 3.2σ.
There the two-constant fit improves on the constrained one by $`14.3 \pm 15.0`$ and $`28.2 \pm 18.7`$, or 1.0σ and 1.5σ, its free volume rising from 0.30 to 0.38 and 0.46.
The free volume inferred through the scale relation moves by less than 0.002.
The scale, the free volume and the comparisons reported here therefore characterize the algebraic relation applied to SPARC's mass models.

![Chi-squared against the free volume for the constrained fit and the two-constant fit, and the onset region](https://figures.tgtenev.com/tenev2026-dark-matter-effect-i/zenodo-v2/boost-law-valley-onset-tied.svg)

**Figure 5.** The constrained and two-constant fits across the free volume, and the onset of the hardening.
(a) Total $`\chi^2`$ against $`\delta_{\text{fv}}`$ for the constrained fits imposing Eq. (11) at $`H_0 = 67.4`$ and $`73`$ km/s/Mpc, in solid and dashed blue, with the minimum at 0.197 filled.
The two-constant fit is in black dashes, with its shallow minimum at 0.295 open.
An axis tick marks 0.19, the value at which we evaluate derived quantities.
(b) The excess boost $`\nu - 1`$ against the drive $`X = g/a_0`$ at high acceleration, for our law at $`\delta_{\text{fv}} = 0.19`$ in blue and a square-root form with a fitted onset in orange.

A square-root guidance law, $`\mathcal{G}/\mathcal{U} = \delta_{\text{fv}}\ X\sqrt{1 + (X/X_{\text{sat}})^2}`$, with its onset $`X_{\text{sat}}`$ fitted beside $`a_0`$, improves $`\chi^2`$ by only $`9.1 \pm 8.8`$, or 1.0σ.
Its fitted onset, $`X_{\text{sat}} = 3.3 \pm 0.9`$, lies 0.5σ from our law's predicted 3.8, as Figure 5(b) shows.
With the centers of the stellar priors raised 10 and 20 percent, the fitted onsets of $`2.7 \pm 0.7`$ and $`2.3 \pm 0.5`$ lie 1.4σ and 2.7σ below it.

The scale relation of Eq. (11) is tested directly by freeing $`\delta_{\text{fv}}`$ and $`a_0`$ together, as Figure 6 shows, so that the data could in principle reject the theoretical locus.
The two-constant minimum lies at $`\delta_{\text{fv}} = 0.295`$ and $`a_0 = 0.92\times10^{-10}\ \mathrm{m\ s^{-2}}`$ with $`\chi^2 = 4319.2`$, an improvement on the constrained fit of only $`3.9 \pm 9.7`$, or 0.4σ, at 67.4 km/s/Mpc and $`5.1 \pm 10.7`$ at 73 km/s/Mpc.
As the broad valley of Figure 5(a) shows, the rotation curves alone cannot separate $`\delta_{\text{fv}} = 0.30`$ from $`0.19`$.
At the unconstrained minimum the product $`\mathcal{D}\ln(1+\delta_{\text{fv}})`$ equals $`1.52 \pm 0.60`$ at 67.4 km/s/Mpc and $`1.64 \pm 0.65`$ at 73 km/s/Mpc, within 0.9σ and 1.0σ of the value of unity that Eq. (11) requires.
It spans 0.3 to 2.9 across the sixteen variants.
Read as a measurement of the counting factor, the product lies between the menu values 1 and 2, at 0.9σ and 0.8σ from them.
A statistical mixture of windows one and two catchment lengths long could give an intermediate value, but it would add an arbitrary weighting and alter the guidance law without empirical ground.
Appendix A fits the boost law at each value of the menu, which the rotation curves leave undecided, and we retain $`\kappa = 1`$ by the identification of §3.2.

![The two-constant fit in the plane of the free volume and the scale, with the scale-relation curves and the constrained best fits](https://figures.tgtenev.com/tenev2026-dark-matter-effect-i/zenodo-v2/boost-law-tie.svg)

**Figure 6.** The scale relation, Eq. (11), against the two-constant fit in the plane of the free volume and the scale.
Shaded contours enclose the statistical $`\Delta\chi^2 = 2.3`$ and $`6.2`$ regions around the unconstrained best fit, the open black circle, reconstructed from parabolic profiles and joined by the dotted ridge of the valley.
Galaxy-clustered uncertainties are two to three times as wide.
The solid and dashed blue curves trace the relation at $`\kappa = 1`$ for $`H_0 = 67.4`$ and $`73`$ km/s/Mpc, with filled and open circles at their constrained best fits and a shaded band for the 68 percent clustered interval at 67.4 km/s/Mpc.
The dashed vermilion curve and filled circle show the relation and the constrained best fit at $`\kappa = 1/3`$.

### 4.3 The scale at high redshift

The scale of Eq. (10) is tied to the de Sitter rate, so the boost law predicts that it stays frozen in cosmic time.
A mean threshold that tracked the present residual strain would instead make the scale grow with the expansion rate, as §3.5 notes.
Disks at high redshift tell the two apart, since the expansion rate was twice today's at redshift 1.2 and almost four times at redshift 2.5.
The test uses the RC100 sample of Nestor Shachar et al. [72], 100 massive disk galaxies at redshift 0.6 to 2.5, of which 33 lie at redshift 0.6 to 1.2 and 67 beyond.
By the halo masses that RC100 tabulates from a stellar-to-halo relation, $`10^{11.35}`$ to $`10^{12.8}`$ solar masses, all lie below the mass threshold of §2.2.
The stellar-to-halo mass relation of Moster, Naab, and White [73] places 5 of the 33 and 16 of the 67 above it, and the tests use every disk.
That relation matches the abundance of galaxies to that of the halos of the standard model, and it serves here only to estimate halo masses, with no part in MOND or in this model.

At the effective radius, which holds half of a disk's light, the measured velocity sets the total field.
At a free volume of 0.19 and a scale of $`0.976\times10^{-10}\ \mathrm{m\ s^{-2}}`$, between the constrained fits at the two Hubble constants, Eq. (8) then gives the baryons' share of the squared circular velocity, $`\mu(X)`$, from the kinematics alone.
The test compares that share with the share in RC100's mass models.
These fit the baryonic mass to the same kinematics beside a halo of the standard form, under a prior centered on the stellar mass plus the gas of scaling relations.
The comparison has two parameters, a common shift of the baryonic masses and an index $`n`$ of the scale in the expansion rate, $`a_0 \propto H(z)^n`$.
A frozen scale has an index of zero, and a scale that tracks the expansion rate has an index of one.
Two other decompositions replace RC100's share by that of a thin or a thick exponential disk with a bulge, built from RC100's tabulated masses.
With RC100's decomposition and the masses as given, a tracking scale gives a $`\chi^2`$ of 413 against 156 for the frozen scale, and the thin and thick disks disfavor it by 64 and 47.
The exclusion rests on the 67 disks beyond redshift 1.2, where the tracking scale costs 252 against 4 in the 33 below, since only beyond redshift 1.2 does the expansion rate exceed twice today's.
Without the 21 disks above the mass threshold it still costs 165, 46 and 32 in the three decompositions.
With the masses as given the fitted index is 0.03, with a bootstrap range of −0.08 to 0.14 between the 16th and 84th percentiles.
The data therefore tie the scale to the de Sitter rate rather than to the expansion rate at each epoch, as Figure 7 shows.
For the model this supports the identification that sets the mean threshold by the constitutive set point rather than by the present residual strain.

![The baryons' share at the effective radius of the 100 RC100 disks, measured over the share that the law gives, against redshift, with the predictions of a frozen and a tracking scale](https://figures.tgtenev.com/tenev2026-dark-matter-effect-i/zenodo-v2/high-z-frozen-scale.svg)

**Figure 7.** The baryons' share of the squared circular velocity at the effective radius of each RC100 disk, as RC100's decomposition measures it, over the share that the boost law gives from the kinematics, in dex, against redshift.
The gray points are the disks with their errors, and the black squares their weighted means in bins of redshift.
The blue line is the law with its scale frozen, which predicts zero, and the vermilion line joins the means that a scale tracking the expansion rate, $`H(z)`$, predicts for the same disks.
The dotted line divides the 33 disks at redshift 0.6 to 1.2 from the 67 beyond.
The squares lie close to the frozen scale, a little below it, and well above the tracking scale at the higher redshifts.

The frozen scale leaves a small offset of one sign at every redshift.
The dark-matter fractions within the effective radius, one minus the baryons' share, lie 0.07 to 0.08 above the law's in the 33 disks, at 2.7 to 3.6 standard errors.
In the 67 they lie 0.05 to 0.08 above it, at 2.6 to 4.6, across the three decompositions.
In this comparison each decomposition keeps RC100's measured fraction and changes only the baryonic field from which the law predicts its own.
The Tully–Fisher velocities of the KMOS3D survey at redshift 0.9 lie 0.07 to 0.09 dex above the law's [74].
In the disks of the MSA-3D survey at redshift 0.5 to 1.7 the dark-matter fraction exceeds the law's by 0.20 ± 0.03 against that paper's decomposition [75].
In RC100's decomposition the offset over the whole sample equals a common shift of the baryonic masses by 0.03 dex in the weighted fit and 0.06 dex in the mean.
RC100 gives those masses a median error of 0.11 dex.
In the 33 disks the two values are 0.04 and 0.10 dex, while over the whole sample the baryons' shares in the thin and thick disks show no offset from the law's.
Local disks show no such offset at the same fields, since the effective radii of most of RC100's disks lie at baryonic fields of $`10^{-10.1}`$ to $`10^{-9.3}\ \mathrm{m\ s^{-2}}`$, where the binned residuals of Figure 4 stay within 0.014 dex.
Since the sample's disks are both massive and distant, it cannot separate an effect of mass from one of redshift, and in RC100's decomposition the offset lies within the errors of the baryonic masses.
Falsifier F-I.2 of §5.4 is therefore not triggered.

With both parameters free the fit prefers a scale that falls as the expansion rate rises, an index of −0.80 with a shift of 0.07 dex, at a $`\chi^2`$ of 132 against 147 with the shift alone.
The index's bootstrap range is −1.30 to −0.49, so with the shift free the frozen scale is not the best fit, by 15 in $`\chi^2`$ for one added parameter.
The thin and thick disks take −1.20 and −1.15, gaining 4.9 and 4.4, and with the masses as given they take −0.53, between −0.88 and −0.24, and −0.15, between −0.42 and 0.07.
In RC100's own decomposition the preference appears only when the masses shift as well, and there the 33 disks at lower redshift prefer a positive index, 0.43, with the masses as given.
No identification of the series gives a scale that falls with redshift, so that preference stays an open item, which curves fitted under the boost law would settle.

The boost law's derived and predicted quantities stand against the data of §§4.2 and 4.3 as follows, and the data falsify none of them.
The margins are in standard deviations clustered by galaxy.

*The deep exponent.* Because the threshold density is finite at zero, the boost falls as $`(g_N/a_0)^{-1/2}`$ in weak fields.
That gives the slope of 1/2 of the radial-acceleration relation there and the slope of 4 of the baryonic Tully–Fisher relation, as MOND's law and every law with its deep limit do.

*The interpolation function.* With one fitted constant for each function the law leads MOND's simple function by 1.6σ, the empirical function by 0.5σ and MOND's standard function by 2.2σ, which does not decide the shape.
With catalog distances and inclinations held fixed it leads the simple function by 2.4σ, while the empirical function leads it by up to 3.0σ.

*The onset of the hardening.* The predicted onset, $`X_{\text{onset}} = 0.657/\lambda`$, or 3.8 at a free volume of 0.19, lies 0.5σ from the $`3.3 \pm 0.9`$ that a square-root guidance law fits.
With the centers of the stellar priors 20 percent higher it lies 2.7σ above that law's fit.

*The counting factor and the divisor.* Fitting the free volume and the scale together lowers $`\chi^2`$ by only $`3.9 \pm 9.7`$, or 0.4σ, at a product $`\mathcal{D}\ln(1+\delta_{\text{fv}})`$ of $`1.52 \pm 0.60`$ where the scale relation requires 1.
Across the menu of Appendix A no value differs from $`\kappa = 1`$ by 3σ at the conventional centers of the stellar priors, and with those centers 20 percent higher the fit of record disfavors $`\kappa = 1/3`$ at 3.0σ.

*The free volume.* The fitted scale implies $`0.197 \pm 0.016`$ at 67.4 km/s/Mpc, within 0.5σ of the free volume of vitreous silica over quartz, about 0.20, and $`0.182 \pm 0.015`$ at 73 km/s/Mpc, 1.5σ below it.
The rotation curves do not tell it from the 0.30 of the two-constant fit.

*A scale frozen in cosmic time.* The disks at redshift 0.6 to 2.5 favor the frozen scale over one that tracks the expansion rate.
In RC100's decomposition of the baryons the frozen scale gives a $`\chi^2`$ of 156 against 413, and decompositions into a thin or a thick disk disfavor the tracking scale by 64 and 47.
They fit an index of the scale in $`H(z)`$ of 0.03, where a frozen scale has 0 and a tracking one 1.
Their dark-matter fractions lie 0.05 to 0.08 above the law's, at 2.6 to 4.6 standard errors, and 0.20 ± 0.03 above it in MSA-3D.
In RC100's decomposition that offset equals a shift of the baryonic masses by 0.03 to 0.10 dex.
A scale that falls with redshift, which RC100's decomposition prefers by 15 in $`\chi^2`$ when the masses shift as well, stays open.

## 5. Discussion

### 5.1 The claims, their inputs and their limits

We claim a physical derivation of the boost law, with its deep exponent, its shape, a scale tied to the de Sitter floor through two identifications and the screen below the catchment length.
Across the rotation curves the renewal's boost suffices without a second source.

Beside one fitted constant, the acceleration scale, the boost law rests on four postulates, three inherited and one new, on the requirements of §3.1 and on nine identifications, each stated in §3 with its material counterpart.
It also uses ten imported results, four estimates and six adopted values or conventions.
Eight of the imported results come from the open-system model [23], as §§2.1 and 3.1 to 3.4 state.
The other two are the radial geodesic equation of Tenev and Horstemeyer [28] and the return to the steady state after a disturbance, which Paper II derives.
The estimates give the lower and upper bounds of the catchment length, about 30 and 200 pc, the dilution of a compact system's field below it and the drive's match to the local field beyond 1 kpc.
The adopted values and conventions are the de Sitter rate, the imposed scale relation, the algebraic relation in disks, the fit conventions of §4.1, the contrast across one catchment length and the onset's convention.

Every result rests on the postulates, the requirements and five identifications that give the readout of §3.4 and the optical equality: sector selectivity, the layer, the incoherence premise, the local law and the conductivity interpretation.
Lensing's exclusion of a ruler stretch in Appendix B supports the last two by elimination.
The other four identifications support particular results.
The catchment length and the mean threshold give the scale, the catchment length also sets the length of the screen, and the mean threshold holds the scale constant in time.
The scale-selective coupling gives the screen, the null in wide binaries and the mean over the layers of §3.4.
The data select it, the planets against the anisotropic alternative and the globular clusters of Paper II against its isotropic form.
The alignment of the layers gives the field equation beyond spherical symmetry, Eq. (13).

Statement 1 of the postulate has analogs in ordinary materials.
Koistinen and Marburger [52] found that the athermal martensitic transformation of steels converts a fraction $`1 - e^{-0.011\ \Delta T}`$ at an undercooling $`\Delta T`$ in kelvin, whatever the time held, as the guided share depends on the drive alone.
In elastoplastic models of amorphous solids a block yields above a local threshold, and some models redraw it after each yield [76].
Soft glassy rheology draws the new yield energy from a law with an exponential tail [77], and at the wall of a bead pack large forces are exponentially rare [78].
The material analogs differ from the fabric in how they are driven and what they store, since steels transform once on cooling and glasses yield under applied shear.
No laboratory solid renews its volume by exchange with a higher-dimensional fluid, so the analogs motivate the mechanisms one by one and the postulate that unites them remains a postulate.
The material counterparts match their elements only in part, those of the mean threshold being thermal or energetic scales rather than dimensionless strains, so the per-axis factor of 1/3 rests on the geometry of the comparison alone.
Superalloy rafts and martensite plates form under applied stress or undercooling rather than a nonlocal contrast, and at the wall of a bead pack the exponential law governs contact forces rather than thresholds.
No material combines both averages of the scale-selective coupling at one length in a static field.

The following limitations qualify the conclusions.
The scale, the free volume and the comparisons characterize the algebraic relation on SPARC's mass models, an approximation in disks to the field equation, whose full solution Paper II tests.
With distances held at their catalog values the empirical function fits better than Eq. (8).
With one parameter apiece the rotation curves separate the shape of Eq. (8) from neither the simple nor the empirical function, nor the free volume from $`a_0`$.
The screen leaves the dispersions of Segue 1 and Reticulum II unexplained.
The optical equality, by which lensing and orbits infer the same mass, holds at linear order in static fields and rests on the identification of the static field as one local law of the material.
It is not derived for lenses that move, whose changing fields Paper II takes up, nor for the perturbations of the expanding background, which the growth of structure and the integrated Sachs–Wolfe effect test.
Nothing is derived here for structure beyond bodies, and the readout and the scale rest on seven of the nine identifications, none of them proved.
At redshift 0.6 to 2.5 the disks' dark-matter fractions lie 0.05 to 0.08 above the boost law's, at 2.6 to 4.6 standard errors.
When the fit also shifts their baryonic masses, the disks prefer a scale that falls as the expansion rate rises, which no identification of the series gives, so the preference is open.

### 5.2 The relativistic status

Because the conductivity of Eq. (6) reweights the operator identically for both potentials, orbits and light respond to the same boosted potential, $`\Psi = \Phi`$, as the agreement of weak lensing and rotation curves around isolated galaxies requires [7, 79].
Boosting the lapse alone fails, since photons would take half the anomalous acceleration of stars and lensing would fall short of dynamical masses by 0.20 dex at $`g_{\text{bar}} = 10^{-11}\ \mathrm{m\ s^{-2}}`$ and by 0.29 dex at $`10^{-13}\ \mathrm{m\ s^{-2}}`$.
In General Relativity's terms that lapse-only change is a stress without energy density, with a radial pressure near $`c^2`$ times the apparent dark density in the deep regime, whereas the crimp has neither displacement nor stress.
Counting path length along the folds rather than flux across the layers would inflate lensing masses to $`\nu^2`$ times the baryonic mass or stretch radial distances by factors of order one.
Moving bodies need a time-derivative flux term in the momentum constraint, as Maxwell's displacement current, which Paper II develops.

Light and gravitational waves travel on the lattice of cells, the sector of the fabric's microstructure that the renewal does not re-lay, so the crimp does not change their speeds.
Whether those speeds agree with each other as closely as the measurements require, and whether orbits around a moving body reveal the fabric's rest frame, are questions of the field theory, which Paper II takes up.

### 5.3 The position among accounts of the regularity

Four proposals seek the origin of the regularity that MOND describes, the one curve, with one acceleration scale, on which the total acceleration follows the acceleration of the baryons.
They are vacuum inertia [10], emergent entropic gravity [11], dipolar gravitational polarization [12–14] and superfluid dark matter [15].
The first two relate the scale to cosmology and the last two take it from observation, and the list below sets each beside this paper, as its source states it, with the scales at $`H_0`$ = 67.4 and 73 km/s/Mpc:

- **Vacuum effect, Milgrom [10].**
  - *Assumes, and leaves free:* inertia produced by the vacuum in de Sitter space, with the mechanism and general motions left open.
  - *Deep regime and interpolation:* the exponent for linear motion, and no function for circular orbits.
  - *Scale and its origin:* $`2cH_{\rm dS}`$, from the cosmological constant, 9.0 to 9.8 times MOND's measured $`1.2\times10^{-10}\ \mathrm{m\ s^{-2}}`$, a ratio that the source does not evaluate.
  - *Small systems and lensing:* neither treated.
- **Emergent gravity, Verlinde [11].**
  - *Assumes, and leaves free:* an elastic dark-energy medium with glassy memory, with no adjustable parameter and the cosmological evolution open.
  - *Deep regime and interpolation:* the exponent from the elastic energy of the residual strain, and no law but a relation for a point mass.
  - *Scale and its origin:* $`a_M = cH_0/6`$, from the de Sitter horizon, 1.09 and $`1.18\times10^{-10}\ \mathrm{m\ s^{-2}}`$.
  - *Small systems and lensing:* an estimate for isolated spherical systems, with lensing not computed for galaxies.
- **Gravitational polarization, Blanchet [12] and Blanchet and Le Tiec [13, 14].**
  - *Assumes, and leaves free:* a medium of gravitational dipoles with an internal potential $`W`$, left free as phenomenological.
  - *Deep regime and interpolation:* MOND's exponent and function, through $`W`$.
  - *Scale and its origin:* taken from observation, while the naturalness of $`W`$ makes $`\Lambda`$ of order $`a_0^2/c^4`$.
  - *Small systems and lensing:* small systems left open, and lensing as in General Relativity in the MOND potential.
- **Superfluid dark matter, Berezhiani and Khoury [15].**
  - *Assumes, and leaves free:* axion-like particles near 1 eV that condense in galaxies, with their mass, couplings, finite-temperature terms and lensing coefficient free.
  - *Deep regime and interpolation:* a chosen 3/2 power in the phonon action, giving MOND inside a transition radius.
  - *Scale and its origin:* taken from observation.
  - *Small systems and lensing:* Newtonian near the Sun, with lensing through a further coupling.
- **Renewal with a drawn threshold, this paper.**
  - *Assumes, and leaves free:* a growing elastic space renewed by exchange [23] and the Threshold Renewal postulate, with the scale fitted and the catchment length bounded by data.
  - *Deep regime and interpolation:* the exponent from a threshold density finite at zero, and a one-parameter family, Eq. (8).
  - *Scale and its origin:* $`cH_{\rm dS}\ln(1+\delta_{\text{fv}})`$, Eq. (10), fitted at $`0.97\times10^{-10}\ \mathrm{m\ s^{-2}}`$.
  - *Small systems and lensing:* Newtonian below 30 to 200 pc, with a null in the wide binaries, and lensing equal to dynamics.

In this framework the boost is kinetic, and the threshold density finite at zero contrast that sets the deep exponent plays the role of the chosen 3/2 power of superfluid dark matter.
Any threshold law with such a density gives the same exponent.
The form of the threshold law and its mean are the two choices that might seem tailored to MOND.
The shape of the curve depends little on the form, as Appendix C shows, and the exponential law sets only the hardening and the logarithm of Eq. (10), which the rotation curves test weakly.
The mean sets $`\kappa = 1`$ from a menu that they leave undecided.
Condensed matter warns that a finite density at zero load cannot be taken for granted.
In driven elastoplastic models the distribution of local distances to yield vanishes as a power law near zero [76], which would steepen the deep exponent beyond the measured $`-1/2`$.
The postulate avoids that depletion because each event draws a fresh threshold for one comparison, as soft glassy rheology draws a fresh trap depth after each hop [77].

Three features distinguish the work from earlier proposals, the one-parameter family of Eq. (8), the scale of Eq. (10), from which the unknown set point cancels, and the screen.
Verlinde's [11] relation $`a_M = cH_0/6`$, by contrast, lies 1.6σ to 2.7σ above our constrained scales of $`(0.973 \pm 0.074)`$ and $`(0.981 \pm 0.075)\times10^{-10}\ \mathrm{m\ s^{-2}}`$ at 67.4 and 73 km/s/Mpc, and 0.5σ to 1.6σ above the $`1.05\times10^{-10}\ \mathrm{m\ s^{-2}}`$ of the empirical function fitted under the same priors.
The averaging over a catchment length of 30 to 200 pc screens compact systems, a cutoff absent from AQUAL [16] and from the quasi-linear formulation [17], and so predicts Newtonian wide binaries.
Section 5.4 states how tests could falsify the first two, though no criterion yet tests the onset of the hardening, and Paper II states the tests of the screen.

The model realizes the external-field effect literally, since the renewal senses the gradient of all the gathered mass around it.
On the aligned state of §3.6 it reduces to AQUAL and inherits AQUAL's successes and challenges [8], with $`\mu = 1/\bar\ell'`$ the series conductivity of folded layers where Blanchet [12] reads it as a permittivity.
Modified-inertia formulations of MOND yield the algebraic relation exactly for circular orbits [80], but they leave the potential unmodified and make no defined prediction for lensing.
In the standard model the relation must emerge from galaxy formation and feedback in halos of cold dark matter, and simulations reproduce its locus [81, 82] while its small scatter and universal scale remain a challenge [4, 8].
Models that tie $`a_0`$ to the instantaneous expansion rate predict $`a_0(z) \propto H(z)`$ [83].
Ciocan et al. [84] find a scale of $`2.38\times10^{-10}\ \mathrm{m\ s^{-2}}`$ near redshift one, about twice the local value and close to what a scale that tracks the expansion rate gives there.
Vărăşteanu et al. [85] find no evolution in their own sample below redshift 0.1, and they trace the rise that appears with SPARC as the local anchor to the different selection of the two samples.
The disks of §4.3 exclude a tracking scale, so the results conflict, and the conflict may lie in how each study models the baryons.
The disks' dark-matter fractions lie 0.05 to 0.08 above the boost law's, a tension that in RC100's decomposition a shift of the baryonic masses by 0.03 to 0.10 dex removes.
Milgrom [86] showed that a modification that is scale-invariant at weak fields inherits the exponent of $`-1/2`$ by symmetry.
The kinetic balance supplies what that symmetry leaves open, the shape of the transition and a scale tied to $`cH_{\rm dS}`$.

### 5.4 The open problems and the falsification criteria

Paper II names three theoretical tasks, a theory of the three-sector composite, a microscopic model of a renewal event and the kinetics of avalanches and annealing at the marginal interface.
Together they must derive the layers, the alignment beyond a uniform axis and the threshold law.
Paper II also treats moving bodies and the field equation beyond one spherical body, and Paper IV the ground of the mass threshold of about $`10^{13}`$ solar masses, which this paper takes from the data.
The open problems and the falsification criteria of the boost law, F-I.1 to F-I.5, follow, while Paper II states the criteria of the screen, F-II.1, F-II.2 and F-II.4, and of the self-noise closure, F-II.3.

*The scale relation.* Equation (11), $`\mathcal{D}\ln(1+\delta_{\text{fv}}) = 1`$, is imposed in the fits, and the two-constant fit measures the product at 1.5, with a bootstrap 68 percent range of 1.0 to 2.1.
Mass-to-light ratios determined outside the rotation curves, or the Tully–Fisher relation of gas-rich dwarfs, would decide it.

*The data comparison's limits.* SPARC's correlated residuals and the algebraic relation in place of the full field equation limit the comparison.
So do the stellar normalization, on which the menu's ranking depends, and the free volume's dependence on the treatment of mass-to-light ratios and distances.
Fits with distances and ratios from outside the rotation curves would lift those limits.

*The mass that a body's stretch amplifies.* Whether sessile mass inside a body's stretched region, such as diffuse gas at rest in the fabric, stays out of the boost is untested.
The lensing of isolated galaxies beyond the rotation curves, and of the cosmic web, would decide it.

*The stretch's own gravity.* Any field of the standing stretch needs a cap, null for the example microstructure, which a computation on the galaxy scale would give.

*The lower bound of the catchment length.* The data give a lower bound from the dynamics of the compact systems alone, and velocities over several epochs for the remote globular clusters would sharpen it.

*The law at redshift 0.6 to 2.5.* The disks' dark-matter fractions lie 0.05 to 0.08 above the law's at 2.6 to 4.6 standard errors, and 0.20 ± 0.03 above it in MSA-3D.
The disks also prefer a scale that falls with redshift when the baryonic masses shift as well, and the RC100 curves fitted under the law with the baryonic masses free would decide both.

*The expanding background.* The expansion's terms in both constraints remain to be derived, with the growth of structure and the integrated Sachs–Wolfe effect.
The measured growth of structure and the correlation of the microwave background with large-scale structure would test them.

*F-I.1, the transition.* A non-analyticity in the relation's transition would rule out the smooth kinetic crossover.
It is not triggered, since the binned residuals of Figure 4 show no break across the transition.

*F-I.2, the scale's constancy.* A confirmed redshift drift of $`a_0`$ would rule out the scale's constancy.
It is not triggered by a scale that tracks the expansion rate, which §4.3 disfavors on RC100's disks, while the falling scale that those disks prefer with the masses shifted, and the rise that [84] reports, stay open.

*F-I.3, the scale relation.* With mass-to-light ratios calibrated outside the rotation curves, a two-constant fit that excludes the scale relation at 3σ would rule out the two identifications beneath the scale.
It is untested, since no calibration outside the rotation curves yet reaches the precision that the test needs.

*F-I.4, the loose sign.* A shear continuum with a state denser than its uniform saturated one, or an orientational sector with a state denser than the template, would rule out the loose packing of §3.3 in general.
The criterion bears on the microstructure theory, and the sign is derived for the example microstructure and open for microstructures in general.

*F-I.5, the deep limb.* A baryonic Tully–Fisher slope other than 4 in gas-rich dwarfs would rule out the deep limb, $`v^4 = (a_0/s)\ GM`$.
It is not triggered.

## 6. Conclusion

In the open-system Cosmic Fabric Model a growing elastic space produces the galactic dark-matter effect as a steady pattern that continuous renewal maintains.
We have derived the renewal growth boost law from four postulates, the Threshold Renewal postulate among them, from requirements on a three-sector fabric and from nine identifications with behaviors of ordinary materials.
Because renewal events align in proportion to the field at weak accelerations, the law has the deep exponent of $`-1/2`$, and its interpolation function is MOND's simple function with an exponential hardening whose onset the free volume sets.
Through two identifications the scale is tied to the de Sitter floor, $`cH_{\rm dS}`$, with the set point canceling.
The set point instead governs the catchment length of 30 to 200 pc, below which a compact body's own field stays Newtonian.
Because the excess enters the operator as a conductivity for both potentials, lensing matches orbital dynamics at linear order.

Under the scale relation the boost law has one fitted constant, and on 153 SPARC galaxies, with the algebraic relation and profiled distances and inclinations, it leads MOND's simple function by 1.6σ and matches the empirical function within 0.5σ.
The fitted scale of $`(0.97 \pm 0.07)\times10^{-10}\ \mathrm{m\ s^{-2}}`$ implies a free volume near 0.19, close to the 0.20 of vitreous silica over quartz, which the rotation curves do not measure independently of $`a_0`$.
Disks at redshift 0.6 to 2.5 favor the frozen scale over one that tracks the expansion rate, while their dark-matter fractions lie 0.05 to 0.08 above the law's.
These fits characterize the algebraic relation, an approximation to the field equation in disks, which Paper II solves in full, and with catalog distances the empirical function fits better.
The identifications beneath the readout and the scale await derivation, and stellar mass-to-light ratios calibrated outside the rotation curves are the next decisive test.

## Data and code availability

The modeling and analysis code and its data are deposited on Zenodo [87].
The deposit holds the fit outputs across all sixteen systematic treatments, a second implementation of the fit machinery that reproduces the fit, and the data plotted in Figures 4 to 6.
It also holds the fits with the stellar mass-to-light priors centered 10 and 20 percent higher, which §4.2 quotes.
It holds the computation behind Table 1's entries for the groups, the cluster cores and the web, on the Planck 2018 background, with the sources of the public data it reads.
It holds the tests of the scale at high redshift of §4.3, whose code also gives the points of Figure 7, with the sources and checksums of the tables that they read [72, 75, 88, 89].
The archive includes the public SPARC dataset [90] redistributed under its CC BY 4.0 license.

## Appendix A. The menu of the counting factor

The counting factor of Eq. (3) is restricted to the values that the geometry of the comparison allows, since a fitted value would add a constant to the boost law.
A mean threshold equal to the whole set point would weigh the strain of the field's one axis against a dilation spread over all three, and it gives $`\kappa = 1/3`$.
A window reaching one catchment length to each side of the event spans two catchment lengths and doubles the contrast, an effective counting factor of 2, or of 2/3 with the whole set point.
From the menu of $`\kappa = 1/3`$, 2/3, 1 and 2 we identify $`\kappa = 1`$, which matches the axis and the memory time of the contrast to those of the threshold, as §3.2 states.

The boost law is fitted at each value of the menu under Eq. (10) in four setups, the algebraic relation and the full solution of the disk field equation, each on SPARC's Newtonian field and on the model's own field.
The algebraic relation on SPARC's field is the fit of record.
Because the fitted $`a_0`$ sets the ratio $`\ln(1+\delta_{\text{fv}})/\kappa`$, a lower $`\kappa`$ lowers the inferred free volume and moves the hardening onset to higher accelerations.
On the fit of record, $`\kappa = 1/3`$, 2/3, 1 and 2 give $`\delta_{\text{fv}} = 0.066`$, 0.132, 0.197 and 0.386, with the onset at $`X = 10.3`$, 5.3, 3.7 and 2.0.
At $`\kappa = 2`$ the fit of record improves negligibly, by $`0.8 \pm 14.8`$ in $`\chi^2`$, whereas the other three setups degrade by up to 42, or 1.5σ to 2.9σ, relative to $`\kappa = 1`$.
Its free volume of 0.30 to 0.39 is 1.5 to 2 times that of vitreous silica.
At $`\kappa = 1/3`$ and 2/3 the fit of record worsens by 16 and 7 in $`\chi^2`$, or 1.4σ and 1.2σ, relative to $`\kappa = 1`$, whereas the other three setups improve by up to 27 and 14, or 0.7σ to 2.9σ.
Off the fit of record those setups rank the menu monotonically from $`\kappa = 1/3`$, the best, to $`\kappa = 2`$, the worst, though none differs from $`\kappa = 1`$ by 3σ.
Smaller values gain wherever a setup favors delaying the hardening, as the full disk field equation favors MOND's unhardened simple function.
Varying $`\kappa`$ therefore probes the sensitivity to the hardening rather than the threshold's geometry, and the rotation curves leave the four values undecided.
The ranking also depends on the stellar normalization.
With the centers of the stellar mass-to-light priors 20 percent higher, the fit of record disfavors $`\kappa = 1/3`$ against $`\kappa = 1`$ by $`37.7 \pm 12.4`$, or 3.0σ.
The algebraic relation on the model's own field and the full solution on SPARC's field then favor $`\kappa = 1`$ as well, by 1.3σ and 1.2σ.
The full solution on the model's own field still favors $`\kappa = 1/3`$, by 0.5σ.
We retain $`\kappa = 1`$ by the identification of §3.2 and set aside $`\kappa = 2`$ for its large free volume.

## Appendix B. The excluded stretch of the radial metric

Observations of light exclude the alternative to the conductivity interpretation of §3.4, a physical stretch of the radial metric that rulers would measure.
For a radial stretch $`\bar\ell'`$ of a few, the size of the boosts in galaxy outskirts, such a metric stretch would deflect a passing light ray through a radian or more.
That exceeds the arcsecond deflection produced by a galaxy by roughly five orders of magnitude.
Such a stretch would also affect slow orbits only at order $`(v/c)^2`$, so light would show a large boost that stars would not feel.
The static spatial curvature around galaxies of the Inherent Structure Hypothesis [28], independent of local matter, fails in the same way at the strain of order one that flat rotation curves need.
Around isolated galaxies, weak lensing instead extends to larger radii the same radial-acceleration relation traced by rotation curves [7, 79], so light and stars meet boosts of the same size.
Excluding a ruler stretch leaves the conductivity interpretation, which remains an identification because the exclusion removes one alternative rather than every conceivable one.
Taking the static field as a local law of the material is, like the conductivity interpretation, an identification supported through elimination by this exclusion.

## Appendix C. The form of the threshold law

The balance of Eq. (5) admits any threshold distribution, and the exponential form of the postulate selects the guidance law.
The curve's shape depends only weakly on that form.
With a half-normal threshold law of the same mean and the scale evaluated at its own crossover field, the total field at any baryonic field departs from Eq. (8) by at most 0.017 dex.
Over baryonic fields from $`10^{-3}`$ to 10 times the scale, a uniform threshold law departs by at most 0.035 dex.
At a free volume of 0.19, however, the crossover falls at a drive $`x_s`$ of 0.174, 0.25 and 0.32 for the exponential, half-normal and uniform laws.
Only the exponential law therefore relates the scale to the free volume in the clean form of Eq. (10).

## Appendix D. The fit procedure and its variants

Rescaling the distance scales the luminosity as $`D^2`$ and the radius as $`D`$, which leaves $`g_{\text{bar}}`$ unchanged point by point while it scales $`V_{\text{pred}}`$ as $`\sqrt f`$.
Rescaling the inclination scales $`V_{\text{obs}}`$, $`\sigma_V`$ and the five-percent floor alike by $`\sin i_{\text{cat}}/\sin i`$.
Both geometric nuisances therefore enter the velocity residual through one combined factor $`q`$:

$$\chi^2_{\text{pt}} = \big(V_{\text{obs}} - q\ V_{\text{pred}}\big)^2/\sigma_{\text{pt}}^2, \qquad q = \sqrt{f}\ \frac{\sin i}{\sin i_{\text{cat}}} \quad (D1)$$

which reduces each galaxy to a profile optimization over $`\Upsilon_d`$ and $`q`$, with $`\Upsilon_b`$ when present.
At each trial value of $`q`$ the galaxy's $`\chi^2`$ includes the least prior penalty with which $`q`$ splits into $`f`$ and $`i`$:

$$\chi^2_{\text{prior}}(q) = \min_{i}\Big[\Big(\frac{f - 1}{\sigma_f}\Big)^2 + \Big(\frac{i - i_{\text{cat}}}{\sigma_i}\Big)^2\Big], \qquad f = \Big(\frac{q\ \sin i_{\text{cat}}}{\sin i}\Big)^2 \quad (D2)$$

where $`\sigma_f`$ and $`\sigma_i`$ are the catalog uncertainties on distance and inclination.
A golden-section search bounded within four catalog standard deviations finds the minimum.
Across the sample the median fitted shifts under the interpolation functions of record, $`f = 0.985`$ to 1.002 and $`\Delta i = -0.15^\circ`$ to $`-0.10^\circ`$, lie well inside their priors.
The optimization of each galaxy begins with a coarse grid, refines every local minimum and iterates until successive passes improve the objective by less than $`10^{-7}`$.
Once the summed profiles converge across trial values of the scale, a parabola in $`\log a_0`$ gives the best-fit scale for each interpolation function.
The constrained fit samples free volumes from 0.05 to 0.45 in steps of 0.01 and interpolates its minimum along the scale relation with a three-point parabola.
The square-root form and the two-constant fit each add one constant to the boost law.
An analytic sandwich estimator agrees with the bootstrap widths of the clustered uncertainties to within 5 percent on the primary margins and 20 percent elsewhere.

Sixteen variants of the analysis check its robustness at $`H_0 = 67.4`$ and $`73`$ km/s/Mpc, combining four treatments of the stellar mass-to-light ratios with two choices each for the geometric nuisances and the inclination cut:

1. Three treatments keep the standard priors of 0.10 dex, lock $`\Upsilon_b = 1.4\ \Upsilon_d`$, or widen both priors to 0.25 dex, and the fourth pins both ratios within 0.01 dex to the stellar-population values of McGaugh, Lelli, and Schombert [2].
2. Distances and inclinations are profiled under their priors or held at their catalog values.
3. The sample is the full set of 153 galaxies or the subset inclined at $`45^\circ`$ or more.

The fitted $`a_0`$ shifts with the regression objective.
With mass-to-light ratios pinned and catalog distances and inclinations held, as McGaugh, Lelli, and Schombert [2] had them, their empirical function fits at $`a_0 = 0.96\times10^{-10}\ \mathrm{m\ s^{-2}}`$ in our pipeline, against their published $`1.20\times10^{-10}\ \mathrm{m\ s^{-2}}`$.
We minimize velocity residuals with a five-percent floor across all 3,168 points, whereas they fitted the relation after cutting points with velocity errors above ten percent.
On the same galaxies, with and without that cut, switching between a velocity and a logarithmic objective moves the fitted scale between $`0.96`$ and $`1.34\times10^{-10}\ \mathrm{m\ s^{-2}}`$, which brackets the published value.
Through Eq. (10), $`a_0 = 1.20\times10^{-10}\ \mathrm{m\ s^{-2}}`$ corresponds to $`\delta_{\text{fv}} = 0.25`$ at $`H_0 = 67.4`$ km/s/Mpc.

## Appendix E. Notation

Table 2 collects the main symbols, each defined in the text where it first appears.

**Table 2.** *Notation.*
*A bar on $`\ell`$ marks length along the material's path, folds included, which rulers do not measure, and with an argument $`\mu`$ is the interpolation function, while $`\mu_0`$ is the shear modulus.*

| Symbol | Meaning |
|---|---|
| $`g_N`$, $`g`$ | the baryons' Newtonian acceleration; the total acceleration |
| $`g_{\text{bar}}`$, $`g_{\text{obs}}`$ | $`g_N`$ and $`g`$ on a rotation curve, from the baryonic decomposition and from the observed speed as $`V_{\text{obs}}^2/R`$ |
| $`Y = g_N/a_0`$, $`X = g/a_0`$ | the two accelerations in units of $`a_0`$; $`X`$ is the drive in MOND's units |
| $`\nu = g/g_N`$, $`\mu = 1/\nu`$ | the boost and its inverse, MOND's interpolation functions |
| $`\bar\ell' = d\bar\ell/dr`$ | the radial eigenstretch, or stretch, material path $`\bar\ell`$ per unit of the radius $`r`$, one plus the mean excess of the layers; $`\nu = \bar\ell'`$ in the steady state |
| $`\delta_{\text{fv}}`$ | the free volume per roughening event, or the free volume, as a fraction of a unit's natural volume |
| $`H`$, $`H_0`$, $`H_{\rm dS}`$ | the expansion rate, its present value and the de Sitter rate $`\sqrt{\Omega_\Lambda}\ H_0`$ |
| $`K_0 = -\tfrac43\mu_0`$, $`\mu_0 = u_0`$, $`\zeta`$ | the fabric's bulk modulus, its shear modulus, equal to the rest energy density, and its effective bulk viscosity |
| $`\varepsilon`$, $`\varepsilon_n`$, $`\varepsilon_e = \varepsilon - \varepsilon_n`$ | the actual strain, which rulers and clocks measure, with $`c^2\lvert\nabla\varepsilon\rvert = g`$; the neutral strain, at which the fabric would hold no stress; the elastic strain |
| $`x_s = c\ \lvert\nabla\varepsilon\rvert/H_{\rm dS}`$ | the drive, the strain contrast across one catchment length over the per-axis share of the set point, Eq. (2) |
| $`\varepsilon_e^\ast`$ | the constitutive set point, the residual strain without matter, with per-axis share $`\varepsilon_e^\ast/3`$ |
| $`\theta`$, $`\bar\theta = \varepsilon_e^\ast/(3\kappa)`$ | the threshold of a renewal event, drawn from the threshold law of Eq. (3); the mean threshold |
| $`\tau_c = \zeta/\lvert K_0\rvert`$, $`\ell_c = c\ \tau_c`$ | the configurational memory time; the catchment length, the range over which a renewal event senses the field |
| $`\kappa`$ | the counting factor, the per-axis share of the set point over the mean threshold |
| $`\lambda = \ln(1+\delta_{\text{fv}})`$, $`\mathcal{D} = \kappa/\lambda`$ | the constant of the guidance law; the divisor, with $`a_0 = cH_{\rm dS}/\mathcal{D}`$ |
| $`s = \lambda/\delta_{\text{fv}}`$ | the dilute slope, with $`\nu - 1 \approx 1/(sX)`$ at small $`X`$ |
| $`\mathcal{G}`$, $`\mathcal{U}`$, $`\Gamma = \mathcal{G} + \mathcal{U}`$ | the rates of smoothing and of roughening events per domain, with $`\mathcal{G} = \delta_{\text{fv}}\ \mathcal{U}`$ at $`X = 1`$; their sum, which the reservoir sets and which cancels from the steady state |
| $`\phi = 1 - e^{-\lambda X}`$ | the guided share, the probability that a renewal event is guided, Eq. (4) |
| $`\Phi_N`$, $`\Phi = -c^2\varepsilon`$, $`\Psi`$ | the Newtonian potential, the lapse potential and the potential of the spatial curvature |
| $`C^{ij}`$, $`\hat n`$, $`\hat\rho`$ | the conductivity of Eq. (6), the unit normal of the layers and the gathered mass per unit volume as rulers measure it |
| $`a_0`$, $`X_{\text{onset}} = \xi_\ast/\lambda`$ | the acceleration scale, the total field at which the boost is 2; the onset of the hardening, with $`\xi_\ast \approx 0.657`$ |
| $`\Delta\varepsilon_{\ell_c}`$ | the strain contrast across one catchment length |

## Acknowledgments

The author declares that no external funding was received for this study.
In accordance with research-integrity guidelines on the use of artificial-intelligence tools, the author discloses the following use, which does not meet the criteria for authorship.
Claude, an artificial-intelligence model made by Anthropic, was used under the direction of the author to assist in the development and internal review of this work.
This assistance included working derivations and analyses under iterative direction, implementing and running the model fits and statistical tests against the SPARC data, generating the figures, and drafting and revising portions of the manuscript text.
The core physical thesis, the Cosmic Fabric Model, the Threshold Renewal postulate, and all research directions and decisions are the author's own or those of the author's coauthors of [23, 24].
The author critically evaluated, tested and verified all AI-assisted derivations, analyses and text, made all research and editorial decisions, and maintains full ethical and legal accountability for the accuracy, originality and integrity of the presented work.


## References

[1] F. Lelli, S. S. McGaugh, and J. M. Schombert, "SPARC: Mass models for 175 disk galaxies with Spitzer photometry and accurate rotation curves," Astron. J., vol. 152, 157, 2016.

[2] S. S. McGaugh, F. Lelli, and J. M. Schombert, "Radial acceleration relation in rotationally supported galaxies," Phys. Rev. Lett., vol. 117, 201101, 2016.

[3] P. Li, F. Lelli, S. McGaugh, and J. Schombert, "Fitting the radial acceleration relation to individual SPARC galaxies," Astron. Astrophys., vol. 615, A3, 2018.

[4] F. Lelli, S. S. McGaugh, and J. M. Schombert, "The small scatter of the baryonic Tully–Fisher relation," Astrophys. J. Lett., vol. 816, L14, 2016.

[5] A. A. Dutton, "The baryonic Tully–Fisher relation and galactic outflows," Mon. Not. R. Astron. Soc., vol. 424, pp. 3123–3128, 2012.

[6] F. Lelli, S. S. McGaugh, J. M. Schombert, and M. S. Pawlowski, "The relation between stellar and dynamical surface densities in the central regions of disk galaxies," Astrophys. J. Lett., vol. 827, L19, 2016.

[7] M. M. Brouwer et al., "The weak lensing radial acceleration relation: Constraining modified gravity and cold dark matter theories with KiDS-1000," Astron. Astrophys., vol. 650, A113, 2021.

[8] B. Famaey and S. S. McGaugh, "Modified Newtonian Dynamics (MOND): Observational phenomenology and relativistic extensions," Living Rev. Relativ., vol. 15, no. 10, 2012.

[9] M. Milgrom, "A modification of the Newtonian dynamics as a possible alternative to the hidden mass hypothesis," Astrophys. J., vol. 270, pp. 365–370, 1983.

[10] M. Milgrom, "The modified dynamics as a vacuum effect," Phys. Lett. A, vol. 253, pp. 273–279, 1999, doi: 10.1016/S0375-9601(99)00077-8, arXiv:astro-ph/9805346.

[11] E. Verlinde, "Emergent gravity and the dark universe," SciPost Phys., vol. 2, 016, 2017, doi: 10.21468/SciPostPhys.2.3.016.

[12] L. Blanchet, "Gravitational polarization and the phenomenology of MOND," Class. Quantum Grav., vol. 24, pp. 3529–3539, 2007, doi: 10.1088/0264-9381/24/14/001, arXiv:astro-ph/0605637.

[13] L. Blanchet and A. Le Tiec, "Model of dark matter and dark energy based on gravitational polarization," Phys. Rev. D, vol. 78, 024031, 2008, doi: 10.1103/PhysRevD.78.024031, arXiv:0804.3518.

[14] L. Blanchet and A. Le Tiec, "Dipolar dark matter and dark energy," Phys. Rev. D, vol. 80, 023524, 2009, doi: 10.1103/PhysRevD.80.023524, arXiv:0901.3114.

[15] L. Berezhiani and J. Khoury, "Theory of dark matter superfluidity," Phys. Rev. D, vol. 92, 103510, 2015, doi: 10.1103/PhysRevD.92.103510, arXiv:1507.01019.

[16] J. Bekenstein and M. Milgrom, "Does the missing mass problem signal the breakdown of Newtonian gravity?," Astrophys. J., vol. 286, pp. 7–14, 1984.

[17] M. Milgrom, "Quasi-linear formulation of MOND," Mon. Not. R. Astron. Soc., vol. 403, pp. 886–895, 2010.

[18] J. D. Bekenstein, "Relativistic gravitation theory for the modified Newtonian dynamics paradigm," Phys. Rev. D, vol. 70, 083509, 2004.

[19] C. Skordis and T. Złośnik, "New relativistic theory for modified Newtonian dynamics," Phys. Rev. Lett., vol. 127, 161302, 2021.

[20] T. G. Tenev, "Modified Newtonian dynamics after four decades: The idea, the evidence, and the open questions," Zenodo preprint, 2026, doi: 10.5281/zenodo.21693735.

[21] K.-H. Chae, "Breakdown of the Newton–Einstein standard gravity at low acceleration in internal dynamics of wide binary stars," Astrophys. J., vol. 952, no. 2, art. 128, 2023.

[22] I. Banik, C. Pittordis, W. Sutherland, B. Famaey, R. Ibata, S. Mieske, and H. Zhao, "Strong constraints on the gravitational law from Gaia DR3 wide binaries," Mon. Not. R. Astron. Soc., vol. 527, no. 3, pp. 4573–4615, 2024.

[23] T. G. Tenev, C. B. Ward, T. F. Tenev, and M. F. Horstemeyer, "Stability of an elastic space with negative bulk modulus: Open-system growth, Friedmann expansion and a de Sitter floor," Zenodo preprint, version 5, 2026, doi: 10.5281/zenodo.21652255. Versions 1 and 2 have the earlier title "Emergent de Sitter expansion and closed topology from the Cosmic Fabric Model as an open thermodynamic system: Resolving the negative bulk modulus paradox."

[24] T. G. Tenev and M. F. Horstemeyer, "Mechanics of spacetime — A solid mechanics perspective on the theory of general relativity," Int. J. Mod. Phys. D, vol. 27, no. 8, 1850083, 2018.

[25] T. G. Tenev, "The dark-matter effect in the Cosmic Fabric Model. II. The field theory and the kinetics of the law for galaxies," Zenodo preprint, 2026, doi: 10.5281/zenodo.24533993.

[26] T. G. Tenev, "The dark-matter effect in the Cosmic Fabric Model. III. The outer limit of the law for galaxies," in preparation.

[27] T. G. Tenev, "The dark-matter effect in the Cosmic Fabric Model. IV. The dark mass of the cosmic web and of groups and clusters," in preparation.

[28] T. G. Tenev and M. F. Horstemeyer, "Dark matter effect attributed to the inherent structure of cosmic space," Int. J. Mod. Phys. D, vol. 28, no. 8, art. 1950082, 2019.

[29] T. G. Tenev and M. F. Horstemeyer, "The spacetime metric of a spherically symmetric deformation of space derived from the cosmic fabric model of gravity," Int. J. Mod. Phys. D, vol. 28, no. 8, art. 1950096, 2019, doi: 10.1142/S0218271819500962.

[30] T. G. Tenev and M. F. Horstemeyer, "Recovering the principle of relativity from the cosmic fabric model of space," Rep. Adv. Phys. Sci., vol. 2, no. 4, art. 1850011, 2018.

[31] E. V. Pitjeva and N. P. Pitjev, "Relativistic effects and dark matter in the Solar System from observations of planets and spacecraft," Mon. Not. R. Astron. Soc., vol. 432, pp. 3431–3437, 2013.

[32] J. D. Simon et al., "A complete spectroscopic survey of the Milky Way satellite Segue 1: the darkest galaxy," Astrophys. J., vol. 733, 46, 2011.

[33] J. D. Simon et al., "Stellar kinematics and metallicities in the ultra-faint dwarf galaxy Reticulum II," Astrophys. J., vol. 808, 95, 2015.

[34] H. Baumgardt and M. Hilker, "A catalogue of masses, structural parameters, and velocity dispersion profiles of 112 Milky Way globular clusters," Mon. Not. R. Astron. Soc., vol. 478, pp. 1520–1557, 2018, with the maintained database at https://people.smp.uq.edu.au/HolgerBaumgardt/globular/, whose parameter table was retrieved on 17 July 2026.

[35] H. Baumgardt, M. Hilker, A. Sollima, and A. Bellini, "Mean proper motions, space orbits, and velocity dispersion profiles of Galactic globular clusters derived from Gaia DR2 data," Mon. Not. R. Astron. Soc., vol. 482, no. 4, pp. 5138–5155, 2019.

[36] A. S. G. Robotham, P. Norberg, S. P. Driver, et al., "Galaxy and Mass Assembly (GAMA): the GAMA galaxy group catalogue (G3Cv1)," Mon. Not. R. Astron. Soc., vol. 416, pp. 2640–2668, 2011, doi: 10.1111/j.1365-2966.2011.19217.x.

[37] B. Giblin, C. Heymans, M. Asgari, et al., "KiDS-1000 catalogue: Weak gravitational lensing shear measurements," Astron. Astrophys., vol. 645, A105, 2021 (arXiv:2007.01845).

[38] L. Lovisari, T. H. Reiprich, and G. Schellenberger, "Scaling properties of a complete X-ray selected galaxy group sample," Astron. Astrophys., vol. 573, A118, 2015 (arXiv:1409.3845).

[39] A. Vikhlinin, A. Kravtsov, W. Forman, C. Jones, M. Markevitch, S. S. Murray, and L. Van Speybroeck, "Chandra sample of nearby relaxed galaxy clusters: Mass, gas fraction, and mass–temperature relation," Astrophys. J., vol. 640, no. 2, pp. 691–709, 2006, doi: 10.1086/500288 (arXiv:astro-ph/0507092).

[40] D. Clowe et al., "A direct empirical proof of the existence of dark matter," Astrophys. J. Lett., vol. 648, L109, 2006.

[41] D. Harvey, R. Massey, T. Kitching, A. Taylor, and E. Tittley, "The nongravitational interactions of dark matter in colliding galaxy clusters," Science, vol. 347, pp. 1462–1465, 2015.

[42] Planck Collaboration, N. Aghanim et al., "Planck 2018 results. VIII. Gravitational lensing," Astron. Astrophys., vol. 641, A8, 2020.

[43] F. J. Qu et al., "The Atacama Cosmology Telescope: A measurement of the DR6 CMB lensing power spectrum and its implications for structure growth," Astrophys. J., vol. 962, 112, 2024.

[44] M. S. Madhavacheril et al., "The Atacama Cosmology Telescope: DR6 gravitational lensing map and cosmological parameters," Astrophys. J., vol. 962, 113, 2024.

[45] M. Asgari et al., "KiDS-1000 cosmology: Cosmic shear constraints and comparison between two point statistics," Astron. Astrophys., vol. 645, A104, 2021 (arXiv:2007.15633).

[46] Planck Collaboration, N. Aghanim et al., "Planck 2018 results. VI. Cosmological parameters," Astron. Astrophys., vol. 641, A6, 2020.

[47] G. W. Milton, *The Theory of Composites*. Cambridge Univ. Press, 2002.

[48] A. P. Sutton and R. W. Balluffi, *Interfaces in Crystalline Materials*. Clarendon Press, 1995.

[49] M. Hermele, M. P. A. Fisher, and L. Balents, "Pyrochlore photons: The U(1) spin liquid in a S = 1/2 three-dimensional frustrated magnet," Phys. Rev. B, vol. 69, no. 6, 064404, 2004.

[50] D. Izabel, "Analogy of spacetime as an elastic medium – Estimation of a creep coefficient of space from space data via the MOND theory and the gravitational lensing effect – the ball cluster – and via time data from the GPS effect – comparison, discussion and implication of the results for dark matter and Einstein's field equation," Int. J. Mod. Phys. D, vol. 34, no. 2, art. 2450070, 2025, doi: 10.1142/S0218271824500706.

[51] A. S. Nowick and B. S. Berry, *Anelastic Relaxation in Crystalline Solids*. Academic Press, 1972.

[52] D. P. Koistinen and R. E. Marburger, "A general equation prescribing the extent of the austenite-martensite transformation in pure iron-carbon alloys and plain carbon steels," Acta Metall., vol. 7, pp. 59–60, 1959, doi: 10.1016/0001-6160(59)90170-1.

[53] J. Lemaitre, *A Course on Damage Mechanics*, 2nd ed. Springer, 1996.

[54] Z. Nishiyama, *Martensitic Transformation*, M. E. Fine, M. Meshii, and C. M. Wayman, Eds. New York: Academic Press, 1978.

[55] J. K. Tien and S. M. Copley, "The effect of uniaxial stress on the periodic morphology of coherent gamma prime precipitates in nickel-base superalloy crystals," Metall. Trans., vol. 2, pp. 215–219, 1971.

[56] M. S. Dresselhaus and G. Dresselhaus, "Intercalation compounds of graphite," Adv. Phys., vol. 30, no. 2, pp. 139–326, 1981, doi: 10.1080/00018738100101367.

[57] K. Norrish, "The swelling of montmorillonite," Discuss. Faraday Soc., vol. 18, pp. 120–134, 1954.

[58] M. Müller and M. Wyart, "Marginal stability in structural, spin, and electron glasses," Annu. Rev. Condens. Matter Phys., vol. 6, pp. 177–200, 2015.

[59] A. D. Brailsford and R. Bullough, "The rate theory of swelling due to void growth in irradiated metals," J. Nucl. Mater., vol. 44, pp. 121–135, 1972.

[60] T. Mura, *Micromechanics of Defects in Solids*, 2nd ed. Martinus Nijhoff, 1987.

[61] A. G. Riess et al., "A comprehensive measurement of the local value of the Hubble constant with 1 km/s/Mpc uncertainty from the Hubble Space Telescope and the SH0ES team," Astrophys. J. Lett., vol. 934, L7, 2022.

[62] G. Herzer, "Grain size dependence of coercivity and permeability in nanocrystalline ferromagnets," IEEE Trans. Magn., vol. 26, no. 5, pp. 1397–1402, 1990, doi: 10.1109/20.104389.

[63] G. E. H. Reuter and E. H. Sondheimer, "The theory of the anomalous skin effect in metals," Proc. R. Soc. London A, vol. 195, no. 1042, pp. 336–364, 1948, doi: 10.1098/rspa.1948.0123.

[64] R. G. Chambers, "The anomalous skin effect," Proc. R. Soc. London A, vol. 215, no. 1123, pp. 481–497, 1952, doi: 10.1098/rspa.1952.0226.

[65] N. F. Martin, J. T. A. de Jong, and H.-W. Rix, "A comprehensive maximum likelihood analysis of the structural properties of faint Milky Way satellites," Astrophys. J., vol. 684, no. 2, pp. 1075–1092, 2008, doi: 10.1086/590336.

[66] S. E. Koposov, V. Belokurov, G. Torrealba, and N. W. Evans, "Beasts of the Southern Wild: Discovery of nine ultra faint satellites in the vicinity of the Magellanic Clouds," Astrophys. J., vol. 805, no. 2, 130, 2015, doi: 10.1088/0004-637X/805/2/130.

[67] R. Brada and M. Milgrom, "Exact solutions and approximations of MOND fields of disc galaxies," Mon. Not. R. Astron. Soc., vol. 276, no. 2, pp. 453–459, 1995.

[68] B. Famaey and J. Binney, "Modified Newtonian dynamics in the Milky Way," Mon. Not. R. Astron. Soc., vol. 363, pp. 603–608, 2005, doi: 10.1111/j.1365-2966.2005.09474.x, arXiv:astro-ph/0506723.

[69] R. H. Sanders and E. Noordermeer, "Confrontation of Modified Newtonian Dynamics with the rotation curves of early-type disc galaxies," Mon. Not. R. Astron. Soc., vol. 379, pp. 702–710, 2007, doi: 10.1111/j.1365-2966.2007.11981.x, arXiv:astro-ph/0703352.

[70] R. Brückner, "Properties and structure of vitreous silica. I," J. Non-Cryst. Solids, vol. 5, no. 2, pp. 123–175, 1970, doi: 10.1016/0022-3093(70)90190-0.

[71] J. W. Anthony, R. A. Bideaux, K. W. Bladh, and M. C. Nichols, Eds., "Quartz," in Handbook of Mineralogy, version 1.2, Mineral Data Publishing, 2001.

[72] A. Nestor Shachar et al., "RC100: Rotation curves of 100 massive star-forming galaxies at z = 0.6–2.5 reveal little dark matter on galactic scales," Astrophys. J., vol. 944, 78, 2023 (arXiv:2209.12199).

[73] B. P. Moster, T. Naab, and S. D. M. White, "Galactic star formation and accretion histories from matching galaxies to dark matter haloes," Mon. Not. R. Astron. Soc., vol. 428, no. 4, pp. 3121–3138, 2013.

[74] H. Übler et al., "The evolution of the Tully–Fisher relation between z ~ 2.3 and z ~ 0.9 with KMOS3D," Astrophys. J., vol. 842, 121, 2017 (arXiv:1703.04321).

[75] J. M. Espejo Salcedo et al., "MSA-3D: Rotation curves and dark matter fractions at z ~ 0.5–1.7 with JWST/NIRSpec," arXiv:2606.27853, 2026 (submitted to Astron. Astrophys.).

[76] A. Nicolas, E. E. Ferrero, K. Martens, and J.-L. Barrat, "Deformation and flow of amorphous solids: Insights from elastoplastic models," Rev. Mod. Phys., vol. 90, 045006, 2018, doi: 10.1103/RevModPhys.90.045006.

[77] P. Sollich, F. Lequeux, P. Hébraud, and M. E. Cates, "Rheology of soft glassy materials," Phys. Rev. Lett., vol. 78, pp. 2020–2023, 1997, doi: 10.1103/PhysRevLett.78.2020.

[78] C.-h. Liu, S. R. Nagel, D. A. Schecter, S. N. Coppersmith, S. Majumdar, O. Narayan, and T. A. Witten, "Force fluctuations in bead packs," Science, vol. 269, no. 5223, pp. 513–515, 1995, doi: 10.1126/science.269.5223.513.

[79] T. Mistele, S. McGaugh, F. Lelli, J. Schombert, and P. Li, "Indefinitely flat circular velocities and the baryonic Tully–Fisher relation from weak lensing," Astrophys. J. Lett., vol. 969, L3, 2024.

[80] M. Milgrom, "Dynamics with a non-standard inertia–acceleration relation: An alternative to dark matter," Ann. Phys., vol. 229, pp. 384–415, 1994, doi: 10.1006/aphy.1994.1012, arXiv:astro-ph/9303012.

[81] A. D. Ludlow et al., "Mass-discrepancy acceleration relation: A natural outcome of galaxy formation in cold dark matter halos," Phys. Rev. Lett., vol. 118, no. 16, 161103, 2017, doi: 10.1103/PhysRevLett.118.161103.

[82] B. W. Keller and J. W. Wadsley, "ΛCDM is consistent with SPARC radial acceleration relation," Astrophys. J. Lett., vol. 835, L17, 2017, doi: 10.3847/2041-8213/835/1/L17.

[83] M. H. P. M. van Putten, "Evidence for galaxy dynamics tracing background cosmology below the de Sitter scale of acceleration," Astrophys. J., vol. 848, 28, 2017.

[84] B. I. Ciocan, N. F. Bouché, J. Fensch, D. Krajnović, J. Freundlich, H. Desmond, B. Famaey, and R. Techi, "MUSE-DARK III: The evolution of the radial acceleration relation at intermediate redshifts," Astron. Astrophys., vol. 709, L16, 2026 (arXiv:2604.22613).

[85] A. A. Vărăşteanu et al., "MIGHTEE-HI/LADUMA: Investigating the link between baryons and dynamics with 130 resolved H I-selected galaxies," arXiv:2608.03576, 2026 (preprint).

[86] M. Milgrom, "The MOND limit from spacetime scale invariance," Astrophys. J., vol. 698, pp. 1630–1638, 2009.

[87] T. G. Tenev, "Code and data for the dark-matter effect in the Cosmic Fabric Model, Papers I and II," Zenodo, software, version 1.0.4, 2026, doi: 10.5281/zenodo.24876653.

[88] H. Übler et al., "Table E1 of 'The evolution of the Tully–Fisher relation between z ~ 2.3 and z ~ 0.9 with KMOS3D'," VizieR catalogue J/ApJ/842/121/table3, CfA mirror. [Online]. Available: https://vizier.cfa.harvard.edu/viz-bin/asu-tsv?-source=J/ApJ/842/121/table3. Accessed: Nov. 7, 2026.

[89] E. Wisnioski et al., "The KMOS3D survey: data release and final survey paper," Astrophys. J., vol. 886, no. 2, art. 124, 2019, doi: 10.3847/1538-4357/ab4db8; Table 5 as the VizieR catalogue J/ApJ/886/124.

[90] F. Lelli, S. S. McGaugh, and J. M. Schombert, "SPARC Galaxy Rotation Curve," Zenodo, dataset, Nov. 2016, doi: 10.5281/zenodo.16284118, license CC BY 4.0. Accessed: Jul. 13, 2026.

