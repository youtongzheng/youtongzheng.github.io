# Can general circulation models (GCMs) represent cloud liquid water path adjustments to aerosol–cloud interactions?

Mülmenstädt, J., A. S. Ackerman, A. M. Fridlind, M. Huang, P.-L. Ma, N. Mahfouz, et al. (including Y. Zheng) (2024). *Atmospheric Chemistry and Physics*, 24(23), 13633–13652. https://doi.org/10.5194/acp-24-13633-2024

> Converted automatically from the published PDF (https://youtongzheng.github.io/files/papers/P39_2024_Mulmenstadt_ACP.pdf) for reading and for AI tools. Text and figures are complete; equations, tables, and special symbols may be garbled. Cite and check against the PDF.

---

Atmos. Chem. Phys., 24, 13633–13652, 2024 https://doi.org/10.5194/acp-24-13633-2024 © Author(s) 2024. This work is distributed under the Creative Commons Attribution 4.0 License. 


# **Can general circulation models (GCMs) represent cloud liquid water path adjustments to aerosol–cloud interactions?** 

**Johannes Mülmenstädt**<sup>1</sup> **, Andrew S. Ackerman**<sup>2</sup> **, Ann M. Fridlind**<sup>2</sup> **, Meng Huang**<sup>1</sup> **, Po-Lun Ma**<sup>1</sup> **, Naser Mahfouz**<sup>1</sup> **, Susanne E. Bauer**<sup>2</sup> **, Susannah M. Burrows**<sup>1</sup> **, Matthew W. Christensen**<sup>1</sup> **, Sudhakar Dipu**<sup>3</sup> **, Andrew Gettelman**<sup>1</sup> **, L. Ruby Leung**<sup>1</sup> **, Florian Tornow**<sup>4,2</sup> **, Johannes Quaas**<sup>3</sup> **, Adam** 

**C. Varble**<sup>1</sup> **, Hailong Wang**<sup>1</sup> **, Kai Zhang**<sup>1</sup> **, and Youtong Zheng**<sup>5,6</sup> 

1Atmospheric, Climate and Earth Sciences Division, Pacific Northwest 

National Laboratory, Richland, WA, USA 

2NASA Goddard Institute for Space Studies, New York, NY, USA 

3Leipzig Institute for Meteorology, Leipzig University, Leipzig, Germany 

4Columbia University Center for Climate System Research, New York, NY, USA 

5Atmospheric and Oceanic Science Program, Princeton University, Princeton, NJ, USA 

6Department of Earth and Atmospheric Science, University of Houston, Houston, TX, USA 

**Correspondence:** Johannes Mülmenstädt (johannes.muelmenstaedt@pnnl.gov) 

Received: 27 March 2024 – Discussion started: 28 March 2024 

Revised: 4 September 2024 – Accepted: 14 September 2024 – Published: 11 December 2024 

**Abstract.** General circulation models (GCMs), unlike other lines of evidence, indicate that anthropogenic aerosols cause a global-mean increase in cloud liquid water path ( _L_ ) and thus a negative adjustment to radiative forcing of the climate by aerosol–cloud interactions. In part 1 of this series of papers, we showed that this is true even in models that reproduce the negative correlation observed in present-day internal variability in _L_ and cloud droplet number concentration ( _N_ d). We studied several possible confounding mechanisms that could explain the noncausal cloud–aerosol correlations in GCMs and that possibly contaminate observational estimates of radiative adjustments. Here, we perform single-column and full-atmosphere GCM experiments to investigate the causal model-physics mechanisms underlying the model radiative adjustment estimate. We find that both aerosol–cloud interaction mechanisms thought to be operating in real clouds – precipitation suppression and entrainment evaporation enhancement – are active in GCMs and behave qualitatively in agreement with physical process understanding. However, the modeled entrainment enhancement has a negligible global-mean effect. This raises the question of whether the GCM estimate is incorrect due to parametric or base-state representation errors or whether the process understanding gleaned from a limited set of canonical cloud cases is insufficiently representative of the diversity of clouds in the real climate. Regardless, even at limited resolution, the GCM physics appears able to parameterize the small-scale microphysics–turbulence interplay responsible for the entrainment enhancement mechanism. We suggest ways to resolve tension between current and future (storm-resolving) global modeling systems and other lines of evidence in synthesis climate projections. 

Published by Copernicus Publications on behalf of the European Geosciences Union. 

J. Mülmenstädt et al.: Can GCMs represent cloud adjustments to aerosol–cloud interactions? 

13634 

## **1 Introduction** 

Increased aerosol concentration modifies cloud properties by increasing cloud droplet number, which initially makes clouds more reflective. When the aerosol concentration increase is due to an agent external to the climate system such as anthropogenic emissions, this cloud-brightening aerosol– cloud interaction (ACI) exerts a negative radiative forcing (RFaci) on the climate. However, clouds then adjust to the cloud droplet number ( _N_ d) perturbation by changing their liquid water path ( _L_ ) and cloud coverage; this enhancement or weakening of the instantaneous RFaci is called the radiative adjustment due to _L_ (RA _L_ ) or cloud fraction (RA _f_ ). 

General circulation models (GCMs) have long disagreed with other lines of evidence on the sign of RA _L_ , predicting that anthropogenic aerosols increase _L_ when observational and large-eddy simulation (LES) estimates predict that _L_ decreases (Bellouin et al., 2020). Recently, Christensen et al. (2023), Varble et al. (2023), and Mülmenstädt et al. (2024b) showed that several Coupled Model Intercomparison sixthgeneration GCMs from the Coupled Model Intercomparison Project 6 (CMIP6) generation (Eyring et al., 2016) produce negative correlations between cloud droplet number concentration, _N_ d, and _L_ in present-day internal variability. This is welcome news because the inability of GCMs to match observations was interpreted as GCMs’ inability to represent enhanced cloud-top entrainment of dry air at high _N_ d values. Enhanced entrainment is the dominant RA _L_ mechanism according to assessments based on multiple lines of evidence. 

However, even GCMs that produce negative _N_ d– _L_ correlations in the present day still predict an _L_ increase in response to anthropogenic aerosol emissions. In other words, the causal response of the model climate to secular changes in aerosols has the opposite sign to the correlation in presentday internal variability. This is concerning for the negative correlation in observations is one pillar on which the sign of RA _L_ rests in assessments based on multiple lines of evidence. Part 1 of this series of papers (Mülmenstädt et al., 2024b) offered several hypotheses for confounders that could produce a noncausal negative correlation between _N_ d and _L_ . 

In this paper, we return to entrainment-mediated evaporation of clouds as an adjustment mechanism and the question of whether this mechanism is represented in GCMs. If so, then GCMs would also agree with the second pillar on which our multiline assessment of RA _L_ rests: LES of cloud turbulence–microphysics interactions that shows a causal mechanism by which an increased droplet number results in increased entrainment drying of stratocumulus (Sc) clouds (Ackerman et al., 2004; Bretherton et al., 2007). We show that a broadly similar causal mechanism appears to exist in GCMs. This is also concerning because the GCM results suggest that the well-understood and exhaustively LESmodeled RA _L_ in subtropical stratocumulus clouds may not be representative of the global-mean RA _L_ . 

The results of Mülmenstädt et al. (2024b) and this paper, taken together, complicate the Bellouin et al. (2020) picture of reduced _L_ in response to anthropogenic aerosol. It is possible that the known weaknesses of the tools at our disposal (observations, process modeling, and global modeling) are causing us to misunderstand the sign of RA _L_ . We conclude with recommendations for using the complementary strengths of our toolset to increase the robustness of multiline assessments of ACI adjustments. 

## **2 Data and methods** 

The hypothesis that our methods are designed to test is that a causal connection exists between _N_ d and _L_ in GCM physics that proceeds via enhanced cloud-top entrainment. Thus, we focus on causal and mechanism-denial experiments in singlecolumn and three-dimensional (3D) atmosphere runs to elucidate the causal link between _N_ d and _L_ and on diagnostics of cloud-top entrainment to ascertain that enhanced entrainment is involved in RA _L_ . 

## 2.1 Models 

We use two of the three CMIP6-era models analyzed by Mülmenstädt et al. (2024b) that produce an inverted-V-shaped _N_ d– _L_ correlation: the US Department of Energy Exascale Earth System Model (E3SM) and NASA Goddard Institute for Space Studies (GISS) ModelE3. These models have different turbulence schemes; as entrainment-mediated ACI mechanisms must involve at least the turbulence and microphysics parameterizations, it was desirable to include model diversity in this study. ModelE3 and E3SM are used in single-column mode (Sects. 2.3 and 3.2). E3SM is also used in 3D atmosphere runs (Sects. 2.4, 3.1, and 3.3). 

In part 1, we used E3SMv1; here, we use E3SMv2 (Golaz et al., 2022) instead because it is significantly more efficient at archiving the large, high-frequency fields required for the entrainment diagnostics. E3SMv2 differs from v1 largely in the parametric tuning (Ma et al., 2022) rather than in changes to the physics formulation. The _N_ d– _L_ relationship documented in E3SMv1 persists in E3SMv2 for Sc clouds (Fig. S1). 

In part 1, we used a ModelE3 parameter tuning derived from machine learning; here, we use the default tuning from the ModelE3 development team, which produces a very similar _N_ d– _L_ relationship but does not produce the oscillations in surface precipitation at the lowest _N_ d values that result from an assertive subgrid-scale multiplier tuning of autoconversion in nonturbulent layers. 

## 2.2 Cloud selection 

As the process understanding of entrainment-mediated RA _L_ is based chiefly on a small number of canonical subsidence Sc cases, our main focus is on understanding this cloud type 

Atmos. Chem. Phys., 24, 13633–13652, 2024 

https://doi.org/10.5194/acp-24-13633-2024 

J. Mülmenstädt et al.: Can GCMs represent cloud adjustments to aerosol–cloud interactions? 

13635 

in the GCMs as well. Thus, while the eventual goal is to understand the full spectrum of clouds that occur in the real atmosphere, for now we apply a restrictive set of criteria to maximize the similarity between model clouds and Sc: 

- warm (cloud-top temperature warmer than freezing and zero ice water path) and overcast (cloud fraction of _f >_ 0 _._ 9) columns, 

- in locations where the dynamic–thermodynamic criteria of Medeiros and Stevens (2011) – with pressure vertical velocity, _ω_ , at 700 and 500 hPa ( _ω_ 700 hPa _>_ 10hPad<sup>−1</sup> and _ω_ 500 hPa _>_ 10hPad<sup>−1</sup> ) and lower tropospheric stability (potential temperature difference of _θ_ 700 hPa − _θ_ 1000 hPa _>_ 18 _._ 55 K) – are met at least 30 % of the time in the annual mean (see part 1), 

- during Sc season (northeastern Pacific: Jun–Aug; southeastern Pacific and southeastern Atlantic: Oct–Feb), and 

- with an inversion between model levels 10 and 15 from the surface (approximately 750–1400 m). 

We also remove cases where the parameterized convection is triggered as this introduces transport through the planetary boundary-layer (PBL) top that is not considered in the entrainment diagnostics (Sect. 2.5). In the single-column experiments (Sect. 2.3), the convection scheme does not trigger in either ModelE3 or E3SM. In E3SM, the “shallow” convection parameterization is part of the Cloud Layers Unified By Binormals (CLUBB; Golaz et al., 2002; Larson, 2022) cloud macrophysics and turbulence scheme, which does not produce nonlocal (i.e., across multiple vertical levels in one time step) transport through the PBL top. The “deep” convection scheme in E3SM (Zhang and Mcfarlane, 1995; Xie et al., 2019) occasionally triggers in the 3D atmosphere run even in the stratocumulus-like conditions we select for; these columns make up 2 _._ 0 % of the total and are removed from the analysis. The occurrence of deep convection is rare enough that we do not attempt to analyze its effect on time steps after the removed deep-convective time step. 

These cloud requirements reduce the complication that the cloud sample may comprise different cloud regimes governed by different ACI mechanisms (Mülmenstädt and Feingold, 2018), ensure validity of the cloud-top entrainment diagnostics, and avoid difficulties in the interpretation of cloudtop entrainment in partly cloudy model columns. 

## 2.3 Single-column model experiments 

We use an extensively studied, idealized subsidence Sc-like case specification to construct single-column experiments that are designed to investigate the mechanisms underlying the response of entrainment and _L_ to _N_ d in GCM physics. 

## 2.3.1 DYCOMS-II RF02 case description 

The initial conditions and forcings for the single-column models (SCMs) follow the specifications of Ackerman et al. (2009) for an intercomparison of lightly drizzling Sc. This setup is based on measurements during research flight 2 (RF02) of the second Dynamics and Chemistry of Marine Stratocumulus (DYCOMS-II) field study off the California coast (Stevens et al., 2003; vanZanten et al., 2005) obtained by horizontally averaging a notably heterogeneous field of somewhat heavily drizzling open cells within barely drizzling closed cells. With regard to the sensitivity of cloud thickness to entrainment in this case, the inversion is sufficiently strong and the overlying air sufficiently dry that the cloud is not close to the regime of cloud deepening through entrainment from Randall (1984), and thus entrainment is expected to thin the cloud layer as found in the LES intercomparison. (As a side note, we note that there is a sign error in Eq. 3 of Ackerman et al., 2009, specifying the total moisture profile above the inversion: the difference in the innermost brackets should be _zi_ − _z_ rather than _z_ − _zi_ as written.) 

The Wyant et al. (2007) SCM intercomparison study used nearly the same setup as Ackerman et al. (2009), and both studies found that including drizzle and cloud droplet sedimentation generally slowed entrainment and enhanced domain-mean liquid water path among a variety of models. Like the previous LES intercomparison of nocturnal Sc by Stevens (2005), the idealized setup ignored horizontal advective tendencies of cooling and drying associated with the large-scale flow for subtropical Sc decks as well as any solar radiation, consistent with the approximately 5 h of aircraft sampling nocturnal boundary-layer air along an approximately Lagrangian trajectory. These and other simplifications, such as constant subsidence and turbulent surface fluxes, are consistent with the 6 h simulation duration for the DYCOMS-II RF02 intercomparisons. 

## 2.3.2 GISS ModelE3 SCM description 

The GISS ModelE3 SCM is a single-column version of the ModelE3 GCM that includes a number of updates to the column moist physics as summarized in Cesana et al. (2021) and described in more detail by Cesana et al. (2019); unpublished manuscripts will document the model-physics parameterizations more completely and also discuss the machine learning approach to tuning the atmospheric model. In SCM mode, the resolved advection is neglected, and vertical advection is treated by multiplying the vertical wind by the local gradient of all prognostic variables as done for LES with periodic lateral boundary conditions (e.g., Stevens, 2005; Ackerman et al., 2009) to avoid complications associated with representing a divergent flow in a 1D framework. The ModelE3 SCM allows for a number of specified forcings to override the native model parameterizations, which for this case consists of the following: (1) the radiative trans- 

Atmos. Chem. Phys., 24, 13633–13652, 2024 

https://doi.org/10.5194/acp-24-13633-2024 

J. Mülmenstädt et al.: Can GCMs represent cloud adjustments to aerosol–cloud interactions? 

13636 

fer uses a Beer’s law treatment that computes cloud-top cooling and cloud-base warming from the respective cumulative water paths downward from above and upward from below, (2) geostrophic wind forcing is computed as in the LES framework using a fixed profile of geostrophic wind and the prescribed latitude, and (3) surface drag is computed using a fixed friction speed. 

For the ModelE3 SCM simulations here, we depart from the DYCOMS-II RF02 LES intercomparison specification in two ways. For the sake of simplicity, instead of a bimodal cloud condensation nuclei (CCN) distribution, we specify a single lognormal mode of ammonium bisulfate with a geometric mean radius of 60 nm and a geometric standard deviation of 1.7. We also extend the duration of the simulations to 24 h to check whether the clouds reach a steady state in each model; the latter half (hours 12.5–24) is not further analyzed. 

Appendix A compares the SCM behavior against LES and assesses variations in the SCM setup that differ from those used for the E3SM SCM. 

## 2.3.3 E3SM SCM description 

The E3SM SCM is described in Bogenschutz et al. (2020). DYCOMS-II RF02 is part of the standard E3SM SCM case library. The main differences compared with the ModelE3 SCM are as follows. Since E3SMv2, the SCM has used the same vertical advection scheme as the 3D model. The idealizations active in the baseline experiment are prescribed surface heat fluxes, prescribed geostrophic wind, prescribed profile of divergence, and prescribed bimodal aerosol profile as in the ModelE3 setup. Prescribing the surface wind stress or friction velocity, _u_ ∗, is not supported in the E3SM SCM; during spin-up, the SCM stabilizes to _u_ ∗ ≈ 0 _._ 4 m s<sup>−1</sup> , which is substantially higher than the DYCOMS-II RF02 case specification ( _u_ ∗ = 0 _._ 25 m s<sup>−1</sup> ). 

Differences in model configuration in sensitivity experiments and _N_ d susceptibility scans are described in the discussion of those experiments. 

warm-cloud over-ocean mean, calculated using present-day (PI) and preindustrial (PD) values, is log _L_ PD − log _L_ PI = 2 _._ 0×10<sup>−3</sup> in this configuration compared with 3 _._ 2×10<sup>−2</sup> in the default configuration. This indicates that switching off the precipitation suppression mechanism eliminates the strong negative RA _L_ of the default model configuration but does not expose a strong positive RA _L_ in its stead. The _N_ d– _L_ correlation becomes more negative in Sc clouds when precipitation suppression is turned off (Fig. S2) compared with when precipitation suppression is active. 

## 2.5 Entrainment diagnostics 

As the causal ACI mechanism hypothesized to lead to RA _L >_ 0 is enhanced entrainment with increasing _N_ d, we make it a focus of this paper to understand how entrainment behaves in the models. To this end, we use an entrainment diagnostic that calculates the mixing between the free troposphere (FT) and well-mixed boundary layer as a residual term in the mixed-layer budgets of water and temperature. Note that we do not include budget terms for nonlocal transport through the PBL top by parameterized convection schemes. This limits the applicability of the diagnostics to strictly stratocumulus-topped boundary layers (excluding, e.g., the stratocumulus-to-cumulus transition), which the subsidence-based and stability-based regional selection (Sect. 2.2) is intended to enforce. 

Let _q_ v and _q_ l be water vapor and liquid mixing ratio and _θ_ and _T_ potential temperature and temperature. In adiabatic expansion and condensation, the total water mixing ratio of 


<!-- Start of picture text -->
q t =  q v +  q l (1)<br><!-- End of picture text -->

and liquid water potential temperature, _θ_ l, are conserved; we approximate 

## 2.4 3D GCM configuration 

The models analyzed in part 1 produced RA _L <_ 0 in the default model configuration, presumably because of precipitation suppression. To disentangle the opposing RA _L_ of precipitation suppression and a potential entrainment mechanism (RA _L >_ 0), we turn off the precipitation suppression in E3SM by setting the exponent on _N_ d in the autoconversion parameterization to zero, removing the explicit _N_ d dependence of the autoconversion process. To maintain a climate state similar to the default model, we increase the autoconversion scale factor (Mahfouz et al., 2024). This is equivalent to presenting autoconversion with a globally constant _N_ d ≈ 50 cm<sup>−3</sup> and results in present-day top-ofatmosphere radiative flux and cloud radiative effect changes of _<_ 1 W m<sup>−2</sup> compared with the default configuration. The 


<!-- Start of picture text -->
θ l =  θ  − L v Tθ q l , (2)<br>c p<br><!-- End of picture text -->

with _L_ v being the latent heat of the evaporation of water (which, for simplicity, we take as temperature-independent using its value at 273 K) and _c_ p the isobaric specific heat of dry air. Budget equations for _θ_ l, _q_ t, and total mass, vertically integrated over the PBL, involve fluxes of water, dry air, and heat across the boundaries of the PBL (Lilly, 1968; Stevens, 2002; Caldwell et al., 2005; Kalmus et al., 2014; Mellado, 2017). Crucially for our purposes, this includes the entrainment flux into the boundary layer. We express the budget equations following Kalmus et al. (2014) but modify the notation to highlight the similarity with source and sink terms 

Atmos. Chem. Phys., 24, 13633–13652, 2024 

https://doi.org/10.5194/acp-24-13633-2024 

J. Mülmenstädt et al.: Can GCMs represent cloud adjustments to aerosol–cloud interactions? 

13637 

in a prognostic equation in Lagrangian form: 


![Figure on page 5](https://youtongzheng.github.io/files/papers/md/P39_2024_Mulmenstadt_ACP/p5-03.png)


<!-- Start of picture text -->
h D ˆ ( ρθ l) = − �F + L v R + SH +  Eθ ( θ l + −⟨ θ l⟩) , (3)<br>Dt ˆ c p c p c p<br>D ˆ ( ρq t)<br>h = − R  + LH +  Eq ( q t + −⟨ q t⟩) , (4)<br>Dt ˆ L v<br>ρ | z = h � ∂h∂t +  v  · ∇ H h � =  Eh  − ω/g, (5)<br><!-- End of picture text -->

where _ρ_ is the density, _�F_ the radiative cooling, _R_ the precipitation mass flux at the surface, LH and SH the latent and sensible heat fluxes at the surface, _h_ the PBL geometric depth, **_v_** the wind vector, _ω_ = _Dp/Dt_ the large-scale pressure velocity, and _g_ the gravitational acceleration. The operator ∇H is the horizontal gradient. Quantities with a superscript plus (i.e., _q_ t<sup>+</sup> and _θ_ l<sup>+</sup> in Eqs. 3–4) are evaluated just above the inversion. Quantities in angular brackets (⟨ _A_ ⟩) are mass-weighted vertical averages of a quantity ( _A_ ), evaluated at a model-level midpoint _k_ between the lowermost atmosphere level, _k_ sfc, and the uppermost level below the inversion, _k_ pbl: 


<!-- Start of picture text -->
k pbl<br>1<br>⟨ A ⟩= � ρk�zkAk. (6)<br>⟨ ρ ⟩ h<br>k = k sfc<br><!-- End of picture text -->

The PBL-averaged material derivative of a 3D quantity _A_ is defined as 


<!-- Start of picture text -->
D ˆ ( ρA ) = ⟨ ρ ⟩ ∂ ⟨ A ⟩ + ⟨ ρ v  · ∇H A ⟩+ ⟨ ρ ⟩( A | z = h −<br>Dt ˆ ∂t<br>−⟨ A ⟩) v  · ∇H h. (7)<br><!-- End of picture text -->

The PBL-averaged material derivative differs from the conventional material derivative in two ways. First, vertical advection is absent as the motion of the boundary between PBL and free troposphere does not affect the within-PBL average. Second, the final term in Eq. (7) accounts for the horizontal advection of the PBL top; the _A_ | _z_ = _h_ − notation indicates the field is to be evaluated just below the inversion. 

Each of the budgets of _θ_ l, _q_ t, and _h_ (Eqs. 3–5) can be solved for an entrainment mass flux to get _Eθ_ , _Eq_ , and _Eh_ , respectively. Physically, the following applies: 


<!-- Start of picture text -->
Eθ =  Eq =  Eh. (8)<br><!-- End of picture text -->

However, models do not necessarily respect this equality. Therefore, we retain the freedom to diagnose _Eθ_ , _Eq_ , and _Eh_ separately; in the following, we use the degree of equality between these fluxes as a criterion for model fidelity to the physical system. 

## **3 Results** 

In Sect. 3.1, we describe the effective entrainment in the Sc regime in E3SM according to the entrainment diagnostics introduced in Sect. 2.5. We analyze which properties of the atmospheric column influence the entrainment. To perform an 

unambiguous demonstration of a causal effect of increased aerosol on entrainment and PBL drying, we then turn to SCM analysis in ModelE3 and E3SM in Sect. 3.2. We return to the 3D atmosphere in a model configuration without precipitation suppression in Sect. 3.3 to search for evidence of a causal mechanism leading to reduced _L_ in response to anthropogenic aerosols. 

## 3.1 GCM effective entrainment 

In a numerical model, the spatial discretization can potentially alter the behavior of the PBL in a qualitative way. The physical Sc-topped PBL entrains free-tropospheric air by _O_ (1m)-scale turbulent exchange through a sharp buoyancy barrier (Wood, 2012, and references therein). In the model, the static stability due to thermodynamic jumps across the inversion at PBL top is less localized and weaker due to the finite vertical resolution. Depending on the model resolution, the resolved-scale advection scheme, and the turbulence parameterization, vertical mixing across the poorly resolved inversion may be too strong. This can occur because the stability reported to the turbulence scheme is underestimated or because fluctuations in the resolved-scale vertical velocity mix the air masses instead of moving the boundary between them. Collectively, we term these behaviors model artifacts. The problem with model artifacts in mixing is that the effect of such mixing on the PBL temperature and humidity need not have the correct susceptibility to the multitude of anthropogenic perturbations – forcing by and adjustments to both aerosol and greenhouse-gas forcings as well as feedback mechanisms in response to anthropogenic global warming – that are hypothesized to influence cloud-top entrainment by changing the atmospheric state ( _N_ d, temperature, and humidity in the PBL and FT and FT emissivity). 

Therefore, our task is to determine whether the mixing in the model behaves more like physical entrainment or more like artificial mixing. If we calculate _Eθ_ , _Eq_ , and _Eh_ in Eqs. (3)–(5) as residuals, then they describe the mixing between PBL and FT, including both entrainment and model artifacts. We then apply three criteria that help us make that determination: 

1. In the real atmosphere, _Eθ_ = _Eq_ = _Eh_ all describe the same entrainment mass flux that comes about due to turbulent processes at the boundary-layer top. In a numerical model, however, the equality of the entrainment fluxes is not a given. For one, models treat _θ_ l and _q_ t differently, for example, to ensure nonnegative definite _q_ t. For another, the length scales at which entrainment occurs reach below 1 m, far beyond the resolved dynamics of most types of models. Mixing between the boundary layer and FT in a model, therefore, results from a combination of resolved advection and parameterizations. Having multiple independent measures of the entrainment mass flux affords us the ability to ask both whether 

Atmos. Chem. Phys., 24, 13633–13652, 2024 

https://doi.org/10.5194/acp-24-13633-2024 

J. Mülmenstädt et al.: Can GCMs represent cloud adjustments to aerosol–cloud interactions? 

13638 

the model-diagnosed entrainment estimates are consistent and whether they are physical. Consistent fluxes are highly correlated, with _Eq_ , _Eθ_ , and _Eh_ close to a 1 : 1 regression slope. (In an Eulerian model, _Eh_ is difficult to diagnose when the advective tendency of _h_ over a model time step is small compared to the vertical resolution, which is the case in GCMs. We restrict our analysis to _Eq_ and _Eθ_ .) 

2. Even if the diagnosed entrainment fluxes are consistent, however, they can still be unphysical. That is, the mass flux could be detraining air out of the boundary layer instead of entraining it into the boundary layer. 

3. Finally, the dependence of the entrainment flux on atmospheric conditions can indicate that the wrong mechanisms are at work in the model. For example, a strong dependence of entrainment on the FT vertical velocity would indicate overly strong vertical advection through the capping inversion. 

Thus, we propose three measures of the realism of the entrainment representation in a model: the joint distribution of _Eθ_ and _Eq_ , the sign of the mass flux, and the dependence of the entrainment flux on the atmospheric state. 

Under Sc conditions (as defined in Sect. 2.2), E3SM produces vertical profiles of _q_ t and _θ_ l consistent with a fairly well-mixed PBL capped by a fairly sharp thermodynamic jump. Figure 1 shows composite vertical profiles stratified by PBL depth. 

The effective entrainment qualitatively agrees very well with physical understanding of the Sc-topped PBL. The fluxes derived from the separate budgets agree well with each other, yielding a close relationship with a slope of near 1 (see joint probability in Fig. 2). Furthermore, the sign of the fluxes is consistent with physical entrainment from the FT into the PBL ( _E >_ 0; see the marginal cumulative distribution functions in Fig. 2) rather than showing a distribution including both positive and negative values, which would be consistent with numerical diffusion. The instantaneous entrainment also qualitatively responds in the expected way to instantaneous variability (as opposed to climatological spatial variability, seasonal temporal variability, etc.) in properties of the atmospheric column (Fig. 3). Entrainment increases with surface heat fluxes and cloud-top radiative cooling, consistent with increased turbulence production leading to increased entrainment; decreases with the magnitude of the _θ_ l jump at the inversion, consistent with a stronger buoyancy barrier suppressing entrainment (the negative _q_ t jump, which reduces the buoyancy barrier, is strongly correlated with the positive _θ_ l jump); and is independent of the instantaneous grid-scale vertical velocity, consistent with large-scale subsidence moving the boundary between air masses (i.e., the FT and the PBL) rather than mixing them. 

In summary, the entrainment behavior of the GCM, according to the criteria tested for, appears free of numerical 

artifacts that are due to coarse model resolution. While not exhaustive (e.g., the effect of mixing on the model levels above the inversion is not examined), these entrainment diagnostics allow us to compare the GCM physics to the foundational LES modeling studies on Sc entrainment (e.g., Ackerman et al., 2004; Bretherton et al., 2007; Ackerman et al., 2009), which diagnose entrainment from the entrainment velocity, i.e., the PBL mass budget. We next focus on the effects of anthropogenic perturbations on the modeled entrainment and on how the parameterized model physics affects those entrainment responses. 

## 3.2 Entrainment ACI mechanism in single-column runs 

Figure 3 shows that entrainment depends on numerous properties of the atmospheric column. This creates a bewildering web of possible causal and covariability effects by which entrainment internal variability could be correlated with aerosol internal variability in 3D atmosphere runs. SCM runs, in contrast, provide a clean way to diagnose cause and effect in GCM column physics, which is a reason they are widely used during model development. First, the SCM allows us to hold any combination of boundary conditions on a single column fixed. Thus, we can switch off any effects mediated by the grid-scale horizontal circulation. These effects include synoptic-scale confounders of the type discussed by Mülmenstädt et al. (2024b). Second, and relatedly, we are free to explore the effects of model physics on ACI without having to retune the model to the global-mean energy balance. Thus, we avoid the difficult problem of whether to attribute changes in model behavior to the physics changes under investigation versus the nuisance changes required to restore the energy balance that might also affect the ACI behavior (e.g., Golaz et al., 2011; Mülmenstädt et al., 2020, 2021). 

A welcome side effect (and a raison d’être) of SCM use is that the experiment setup closely matches the LES runs that inform so much of our process understanding. Like Ackerman et al. (2004), Bretherton et al. (2007), and Hoffmann et al. (2020), we can focus on well-understood subtropicalsubsidence-region Sc and vary one boundary condition – the aerosol concentration – at a time (and, if desired, one model-physics mechanism at a time). This does not address the question of whether the model results are representative of the global-mean effective radiative forcing, which is best addressed with global runs, but it answers the question of whether LES and GCM column physics respond similarly to perturbations around an as-near-as-possible identical base state. 

The E3SM SCM uses the two-mode prescribed aerosol concentration profile specified for RF02 (Wyant et al., 2007), while the ModelE3 SCM uses a single accumulation mode aerosol size distribution as described above. We then modify the amplitude of this profile to elucidate the causal effect of _N_ d change on _L_ . In the ModelE3 SCM, we scan the aerosol number concentration _N_ a = 

Atmos. Chem. Phys., 24, 13633–13652, 2024 

https://doi.org/10.5194/acp-24-13633-2024 

J. Mülmenstädt et al.: Can GCMs represent cloud adjustments to aerosol–cloud interactions? 

13639 


![Figure on page 7](https://youtongzheng.github.io/files/papers/md/P39_2024_Mulmenstadt_ACP/p7-02.png)


**Figure 1.** Composite vertical profiles in E3SM Sc conditions as defined in Sect. 2.2. To enable the plotting of a cloud cover profile, the _f >_ 0 _._ 9 requirement is not applied. Model-level differences are used as the vertical coordinate to avoid artificially smearing the vertical gradients through remapping to a pressure or geometric height coordinate; model thickness varies with height and surface pressure but averages approximately 80 m in the profiles shown. The lowest level in the column at which the temperature increases with altitude is identified as the PBL top, with the corresponding level number, _k_ pbl. The vertical coordinate is the model level referenced to the PBL top, _k_ − _k_ pbl (positive downward). Profiles are stratified by the PBL depth, measured as the difference between the PBL-top model level and the lowermost model level _k_ sfc. (In E3SMv2, _k_ sfc = 72.) Profiles of _q_ t and _θ_ l are shown as differences _�q_ t and _�θ_ l with respect to the mass-weighted vertical mean over the PBL. 

{20 _,_ 30 _,_ 40 _,_ 60 _,_ 80 _,_ 120 _,_ 160 _,_ 320 _,_ 640} cm<sup>−3</sup> . In the E3SM SCM, we scale the prescribed aerosol concentration up and down by a factor of 8: _N_ a = _N_ a0 × {1 _/_ 8 _,_ 1 _/_ 4 _,_ 1 _/_ 2 _,_ 1 _,_ 2 _,_ 4 _,_ 8}. Prescribing aerosol eliminates ACI mechanisms in which clouds affect the aerosol state, such as potential effects of aerosol scavenging on the _N_ d– _L_ relationship (McCoy et al., 2020). This simplifies the attribution of _L_ responses to _N_ d perturbations by removing one class of processes from consideration. 

Figures 4 and 5 show the ModelE3 and E3SM SCM time series. In both models, the PBL deepens, indicating entrainment in excess of the subsidence rate; the PBL in both models also deepens by a similar amount when native longwave radiative transfer is used (see Appendix). With the exception of a short duration before and after steps in the discretized PBL depth in E3SM, both models maintain an overcast cloud; the loss of cloud cover in E3SM’s SCM when the PBL top jumps by a model level is clearly a model artifact, so these periods are excluded from further analysis by requiring _f >_ 0 _._ 9 as in the 3D model analysis both here and in part 1. Furthermore, the discrete PBL depth increases are associated with discontinuities in the entrainment diagnostics: a dependence of _E_ on how long the top model level of the PBL has been subject to entrainment in E3SM and a reversion to a constant _E_ once the PBL has deepened in ModelE3. We may 

be mitigating the E3SM artifact by averaging over two full deepening cycles, effectively averaging over the dependence of _E_ on position in the deepening cycle. We attempt to mitigate the ModelE3 artifact by only averaging _E_ until the first PBL deepening occurs. This choice is subjective, and we note that the other obvious choice, which is to average the entrainment over the same time period (hours 2–12) as the other variables, produces no clear relationship between _E_ and _N_ d. However, the problem with this averaging method is that earlier deepening in the more entraining cases means that these cases spend more time in the apparent low-entrainment state that characterizes the entrainment-diagnostics artifact, which most strongly lowers the average apparent entrainment in the highest-entrainment cases. On balance, it appears to us that the averaging method we choose better summarizes the behavior of ModelE3 – namely, that the greater magnitude of the entrainment flux with increasing _N_ d is consistent with the earlier deepening. 

As expected, varying the aerosol concentration strongly affects the droplet concentration. From this response, the two SCMs then diverge in the details of their behavior, but they reach the same behavioral endpoint at sufficiently large _N_ d: enhanced entrainment leading to a loss of _L_ as _N_ d increases. In ModelE3, _L_ after spin-up starts out with a monotonically increasing _N_ d dependence; after spin-up, the low- _N_ d runs ex- 

Atmos. Chem. Phys., 24, 13633–13652, 2024 

https://doi.org/10.5194/acp-24-13633-2024 

J. Mülmenstädt et al.: Can GCMs represent cloud adjustments to aerosol–cloud interactions? 

13640 


![Figure on page 8](https://youtongzheng.github.io/files/papers/md/P39_2024_Mulmenstadt_ACP/p8-02.png)


**Figure 2.** Physical consistency checks on _Eq_ and _Eθ_ . The central panel shows the joint probability density, _P_ ( _Eq ,Eθ_ ), along with a mean _Eq_ smoothed by locally estimated scatterplot smoothing (LOESS) as a function of _Eθ_ (blue line) and dashed gray 1 : 1 line. The outer panels show the marginal cumulative distributions of _Eq_ and _Eθ_ . 

perience an increase in _L_ , while the high- _N_ d runs experience a decrease, leading to a time-average _L_ that first increases with _N_ d and then decreases (Figs. 4 and 6). The increasingly negative _L_ tendency as a function of _N_ d accompanies an increasingly strong entrainment warming and drying (Fig. 6). The increase in entrainment with increasing _N_ d competes with a decrease in precipitation (Fig. 4). ModelE3 with native longwave radiation, however, maintains a 3 times greater _L_ after 24 h duration (see Appendix). 

In E3SM, _L_ after spin-up has a monotonically decreasing relationship with _N_ d, which remains true at each point in time throughout the runs. As all runs experience fairly rapid _L_ loss with time, time averages only show weak dependence on _N_ d (Fig. S3). We can instead quantify susceptibilities by scanning across the different aerosol experiments at each time step; this is shown for _L_ in Fig. 7 and for _E_ in Fig. 8. Precipitation in E3SM largely ceases after the first time step even though drizzle was measured in the DYCOMS-II RF02 observations. In ModelE3 with native LW radiation, precipitation experiences sharp peaks with a periodicity similar to PBL depth increases. 

Whether the effect of varying the aerosol concentration on _L_ is expected depends on our Bayesian prior. The agreement on RA _L <_ 0 across CMIP5-era GCMs (Gryspeerdt et al., 2020), which persists in the newer-generation models examined in part 1, and the absence of enhanced entrainment physics in some GCMs (e.g., Salzmann et al., 2010) have led 

to the notion that GCMs may be structurally incapable of representing the enhanced entrainment mechanism known from LES (e.g., Zhou and Penner, 2017). This thinking is in tension with a long line of parameterization work (e.g., Randall et al., 1985; Lock et al., 2000; Bretherton and Park, 2008; Guo et al., 2011; Karset et al., 2020), indicating that it may well be possible to represent this mechanism in GCMs either through direct parameterization or as emergent behavior. If our expectation is based on the LES-based process understanding, then we would predict the causal effect of _N_ d to be a decrease in _L_ . The surprising result is that the SCM sides with the LES (see Appendix) rather than the 3D GCM with which the SCM shares its model physics. Recall that the E3SM 3D GCM run, in contrast to the E3SM SCM run, showed negligible response of climatological _L_ to the anthropogenic _N_ d increase (Sect. 2.4). 

While the SCM behavior is consistent with our mechanistic understanding of entrainment-mediated drying, we need to point out several caveats. First, the details of what entrainment-mediated drying entails are different in the two models as discussed above, and we find in Sect. 3.3 that the behavior in the 3D E3SM run is more consistent with the ModelE3 SCM than with the E3SM SCM. Second, the E3SM SCM entrainment fluxes reach the equivalent of several centimeters per second in entrainment velocity, which is significantly stronger than the fluxes that LES or the ModelE3 SCM produces for this case and stronger than the fluxes that the E3SM 3D run produces for Sc on average. Third, if the E3SM physics had not serendipitously produced very low precipitation rates, the decrease in _L_ with increasing _N_ d would probably have been overwhelmed by the precipitation suppression signal. None of these caveats negate the finding that the GCM physics appears capable of producing entrainment-mediated _L_ loss qualitatively consistent with LES findings, and significant intermodel diversity is to be expected in SCM studies (Zhu et al., 2005; Wyant et al., 2007). They do, however, indicate that there is ample further process investigation to be performed in future work. 

We conduct several additional E3SM SCM experiments with perturbed physics. These experiments further test that the causal effect of aerosols on _L_ in SCM mode not only has the same sign as in LES but also proceeds via the same physical mechanisms and show that the entrainment-mediated drying can be tuned to agree quantitatively with LES. 

- _Sedimentation–entrainment feedback is the source of entrainment enhancement_ . Size-dependent sedimentation is one of the processes by which higher- _N_ d clouds lose liquid relative to lower- _N_ d clouds in LES (Bretherton et al., 2007) under sufficiently dry overlying air (Ackerman et al., 2004). The Gettelman et al. (2015) microphysics parameterizes size-dependent sedimentation. Guo et al. (2011) showed through process denial experiments that _L_ loss only occurs when this process is included in the SCM version of the Geophys- 

Atmos. Chem. Phys., 24, 13633–13652, 2024 

https://doi.org/10.5194/acp-24-13633-2024 

J. Mülmenstädt et al.: Can GCMs represent cloud adjustments to aerosol–cloud interactions? 

13641 


![Figure on page 9](https://youtongzheng.github.io/files/papers/md/P39_2024_Mulmenstadt_ACP/p9-02.png)


**Figure 3.** Dependence of entrainment on column properties: surface latent and sensible heat flux, LH and SH; radiative cooling, _�F_ (cooling is positive); thermodynamic jumps across the inversion, _�θ_ l and _�q_ t; and pressure vertical velocity at the PBL top, _ω_ PBL. 

ical Fluid Dynamics Laboratory (GFDL) AM3 model. This is true in the E3SM SCM as well; Fig. 9 shows that _∂_ log _L/∂_ log _N_ d, which is negative when the sizedependent sedimentation is active, becomes ≈ 0 when we switch off the sedimentation flux and thus its size dependence. 

- _Parameter tuning can move the GCMs toward quantitative agreement with LES on susceptibility_ . The ModelE3 SCM closely replicates LES of the RF02 case (Appendix A). While the E3SM SCM behaves significantly differently than LES in that it is non-precipitating for most of the run, it does appear that its entrainmentmediated _L_ susceptibility can be moved closer to LES estimates by appropriate parameter choices. Figure 9 also shows that increasing the size-dependent sedimentation by a factor of 2 makes _∂_ log _L/∂_ log _N_ d more negative. Quantitatively, this brings the E3SM SCM closer to quantitative agreement with LES (−0 _._ 35 ≤ _∂_ log _L/∂_ log _N_ d ≤−0 _._ 22; Ackerman et al., 2004, Table S1 in the Supplement). It may be possible to achieve quantitative agreement by combining the sedimentation tuning factor with similar tuning factors in the turbu- 

lence parameterization. This would not be an outlandish model tuning, considering that it may be taking the role of an enhancement factor (Covert et al., 2022) compensating for the coarse vertical discretization, _O_ (100m), compared to the process scale, _O_ (1m). 

- _The liquid water path reduction could also have an important shortwave absorption component_ . The DYCOMS-II RF02 SCM specification calls for a nocturnal simulation, i.e., without shortwave radiative effects. In the E3SM SCM, we perform a sensitivity test with shortwave radiative effects in which the sun rises at 12 h (not shown); this simulation is less entraining overall, deepening only once, and is only able to sustain its cloud cover for ≈ 18 h. During the daytime portion (hours 12–18), this configuration’s _∂_ log _L/∂_ log _N_ d is more negative than that of the LW-only simulation. The absorption of shortwave radiation at cloud top exerts a warming effect that increases with _N_ d (Stephens, 1978; Hoffmann et al., 2020). The behavior of the SCM run with shortwave radiation is consistent with this _N_ d- dependent cloud-top heating. Cloud-top heating counteracts longwave cloud-top cooling, reducing the en- 

Atmos. Chem. Phys., 24, 13633–13652, 2024 

https://doi.org/10.5194/acp-24-13633-2024 

J. Mülmenstädt et al.: Can GCMs represent cloud adjustments to aerosol–cloud interactions? 

13642 


![Figure on page 10](https://youtongzheng.github.io/files/papers/md/P39_2024_Mulmenstadt_ACP/p10-02.png)


**Figure 4.** GISS ModelE3 SCM time series of PBL height (height of lowest model level with inverted temperature lapse), _h_ ; cloud cover, _f_ ; mean droplet number, _N_ d; entrainment, _E_ ; liquid water path, _L_ ; and surface precipitation rate, _R_ , for the DYCOMS-II RF02 experiment. Prescribed aerosol concentration varies between _N_ a = 20 and 640 cm<sup>−3</sup> . 

trainment. Shortwave heating increases with increasing _N_ d and decreasing _L_ . 

## 3.3 Entrainment ACI mechanism in 3D model runs 

If the entrainment-mediated adjustment of _L_ is evident in the SCMs, what becomes of it in the full 3D model atmosphere? From Mülmenstädt et al. (2024b), we know that RA _L <_ 0; that is, _L_ under PD emissions is greater than _L_ under PI emissions, opposite in sign to what is expected from the entrainment-mediated mechanisms and from the SCM. To understand why this happens, we use diagnostics targeted at entrainment mechanisms and perform model experiments designed to isolate entrainment mechanisms. 


![Figure on page 10](https://youtongzheng.github.io/files/papers/md/P39_2024_Mulmenstadt_ACP/p10-07.png)


**Figure 5.** E3SM SCM time series for the DYCOMS-II RF02 setup as in Fig. 4. Prescribed aerosol concentration is varied by a factor of 8 above and below its default value. 

## 3.3.1 Indications of entrainment mechanisms in PD correlations 

Figure 10a shows cloud-top entrainment into the Sc PBL as a function of _N_ d and _L_ . Two things are readily apparent in this figure. First, entrainment has a strong dependence on _L_ . Entrainment is expected to increase with _L_ based on the ability of the cloud to generate turbulence, which depends on the availability of liquid water for evaporation and cloud-top radiative cooling. The _L_ values at which entrainment turns on are in reasonable agreement with recent LES (Hoffmann et al., 2020) and observational (Zhang and Feingold, 2023) results. Zhang and Feingold (2023), reporting on MODIS retrievals, state that 50 g m<sup>−2</sup> is the threshold for efficient radiative cooling. Hoffmann et al. (2020), reporting on LES experiments, are less explicit, but, depending on the choice of entrainment parameterization and for their LWP∞ = 60 g m<sup>−2</sup> simulation, their Fig. 4 shows a sharp turn-on that saturates between approximately 20 and 40 g m<sup>−2</sup> . 

Second, at a given _L_ , entrainment increases with _N_ d. This is shown quantitatively in Fig. 11: in all three Sc regions (see Sect. 2.2), the entrainment susceptibility, _∂_ log _E/∂_ log _N_ d| _L_ , is higher than 0 except at low _L_ , and the cloud water loss 

Atmos. Chem. Phys., 24, 13633–13652, 2024 

https://doi.org/10.5194/acp-24-13633-2024 

J. Mülmenstädt et al.: Can GCMs represent cloud adjustments to aerosol–cloud interactions? 

13643 


![Figure on page 11](https://youtongzheng.github.io/files/papers/md/P39_2024_Mulmenstadt_ACP/p11-02.png)


**Figure 6.** GISS SCM _N_ d relationships. State variables are averaged over the time period from 2–12 h; error bars indicate the standard deviation. The tendency, _∂L/∂t_ , is calculated by linear regression over overcast conditions ( _f >_ 0 _._ 9) between the end of spin-up (hour 2) and hour 12; error bars indicate the standard error in the regression slope. In the thermodynamic jumps, we use the shorthand _θ_ ˆl = ⟨ _θ_ l⟩ and _q_ ˆt = ⟨ _q_ t⟩. 


![Figure on page 11](https://youtongzheng.github.io/files/papers/md/P39_2024_Mulmenstadt_ACP/p11-04.png)


**Figure 7.** E3SM SCM _∂_ log _L/∂_ log _N_ d. Susceptibilities are calculated at every time step from the _δ_ log _L_ and _δ_ log _N_ d in the perturbed-aerosol experiment relative to the default-aerosol experiment. The plot shows the density distribution of _∂_ log _L/∂_ log _N_ d over all time steps from the end of the spin-up period (2 h) to 12 h, excluding periods when the cloud fraction drops below 0.9. Horizontal black lines across the density plots indicate the median. 


![Figure on page 11](https://youtongzheng.github.io/files/papers/md/P39_2024_Mulmenstadt_ACP/p11-06.png)


**Figure 8.** E3SM SCM _∂_ log _E/∂_ log _N_ d as in Fig. 7 but showing the susceptibility of cloud-top entrainment. 

increases (the Eulerian tendency, _∂L/∂t_ , becomes more negative) with increasing _N_ d. 

The main conclusion from these plots is that the model produces greater entrainment in response to higher _N_ d in Sc clouds with high-enough _L_ to support strong entrainment. In other words, there appears to be mechanistic agreement between the model physics and process understanding of RA _L_ via entrainment enhanced by increased droplet number. Further support for this conclusion comes from the instantaneous 

Atmos. Chem. Phys., 24, 13633–13652, 2024 

https://doi.org/10.5194/acp-24-13633-2024 

J. Mülmenstädt et al.: Can GCMs represent cloud adjustments to aerosol–cloud interactions? 

13644 


![Figure on page 12](https://youtongzheng.github.io/files/papers/md/P39_2024_Mulmenstadt_ACP/p12-02.png)


**Figure 9.** E3SM SCM _∂_ log _L/∂_ log _N_ d variation with sizedependent sedimentation as in Fig. 7 but with a varying scale factor applied to the sedimentation flux, _Q_ sed. 

_L_ tendency, _∂L/∂t_ . The regression slope, _∂_<sup>2</sup> _L/∂N_ d _∂t_ | _L_ , is predominantly negative except at low _L_ . In other words, clouds with a positive entrainment susceptibility also exhibit a negative liquid water tendency, the magnitude of which increases with _N_ d, confirming that there is a relationship between entrainment susceptibility and cloud water loss (presumably to drying). 

There is reason to be cautious, however. We have tested whether the known negative _N_ d– _L_ correlation occurs in conjunction with positive _N_ d– _E_ and negative _N_ d– _∂L/∂t_ correlations, consistent with an entrainment drying adjustment to an _N_ d increase. This peels away one layer of confounding between _N_ d and _L_ , increasing our confidence that there is a mechanistic link between _N_ d, _E_ , and _L_ . However, it is possible that the relationships of _E_ and _∂L/∂t_ with _N_ d are themselves confounded, just as the regression between _N_ d and _L_ was found to be a result of covariability by Mülmenstädt et al. (2024b). 

- 3.3.2 Absence of entrainment-mediated adjustment in PI and PD emissions experiments 

In the Sc regime, there are hints of behavior in accordance with process understanding (e.g., Randall, 1984; Ackerman et al., 2004): _L_ decreases in response to the anthropogenic _N_ d increase when the relative humidity (RH) in the FT (diagnosed from the first model level above the inversion) is the lowest, as shown in Fig. 12. However, there are multiple reasons these results should be treated with caution until they can be confirmed in longer model runs. First, the dependence on FT RH is not robust across Sc regions. While northeast Pacific (NEP) and southeast Pacific (SEP) Sc regions show 

negative _L_ susceptibility to anthropogenic _N_ d at low FT RH and positive _L_ susceptibility at high FT RH (with _L_ decrease overall), the southeast Atlantic (SEA) Sc region shows no clear pattern. Furthermore, the NEP and SEP behavior requires us to select only the completely overcast condition (cloud fraction of _f_ = 1 rather than the default _f >_ 0 _._ 9 requirement we use elsewhere; this reduces the data sample from approximately 3 _._ 7 × 10<sup>5</sup> to 1 _._ 2 × 10<sup>5</sup> columns). Otherwise, the _L_ susceptibility has no clear sign or FT RH dependence across regions. A final puzzling observation is that the entrainment mass flux, entrainment temperature flux, and entrainment moisture flux are all virtually unchanged between PD and PI emissions. On balance, the conservative interpretation of these results is that any potential _L_ reduction signal in response to anthropogenic aerosol is small enough to require far longer model runs to detect. 

In the global mean, _L_ is virtually unchanged when emissions are changed from PI to PD in our E3SM configuration with deactivated precipitation suppression. (The reader may recall from Sect. 2.4 that the global-mean warm, overcast cloud is _�_ log _L_ = 2 _._ 0×10<sup>−3</sup> .) Thus, even if an entrainmentdrying ACI mechanism is represented in the model (as the evidence from the SCM experiments in Sect. 3.2 and the PD statistics in Sect. 3.3.1 suggests), the model considers that mechanism’s global effect to be negligible. 

One possible explanation as to why the positive susceptibility of _E_ to _N_ d seen in PD internal variability does not lead to a decrease in _L_ is that entrainment susceptibility may beget its own demise (Zhu et al., 2005; Wood, 2012). (We reiterate, as throughout, that another possible explanation for relationships seen in internal variability is confounding.) It is true that _E_ appears to increase with _N_ d at given _L_ (Fig. 10a). However, _L_ is not fixed during the temporal evolution of a cloud; as long as the cloud remains surface-coupled, closed-cell Sc, increased entrainment leads to loss of _L_ . But at lower _L_ , entrainment is weaker. Eventually, entrainment may even decrease _L_ to a low-enough value that the cloud is protected from further entrainment drying (Hoffmann et al., 2020; Zhang et al., 2022). Cloud aggregate statistics are consistent with this interpretation, where the _E_ susceptibility to _N_ d at fixed _L_ is positive (Fig. 10a), but the overall susceptibility of _E_ on _N_ d still becomes negative at sufficiently high _N_ d (Fig. 10b) due to the strong negative correlation between _L_ and _N_ d. If such a negative feedback mechanism is at play, it would be an example of buffering in the cloud system (Stevens and Feingold, 2009): an initial cloud loss process being shut off by the change in cloud state due to that process. 

## **4 Discussion, conclusions, and recommendations** 

We have documented two surprising behaviors from GCMs. The first is that GCMs can produce negative _N_ d– _L_ PD correlations that do not predict RA _L_ (Mülmenstädt et al., 

Atmos. Chem. Phys., 24, 13633–13652, 2024 

https://doi.org/10.5194/acp-24-13633-2024 

J. Mülmenstädt et al.: Can GCMs represent cloud adjustments to aerosol–cloud interactions? 

13645 


![Figure on page 13](https://youtongzheng.github.io/files/papers/md/P39_2024_Mulmenstadt_ACP/p13-02.png)


**Figure 10.** E3SM 3D atmosphere entrainment, _E_ . Panel **(a)** shows the dependence on _L_ and _N_ d; only boxes with _n >_ 25 points are included. Contours of the density, _P_ ( _N_ d, _L_ ), are overlaid. Panel **(b)** shows the dependence of _E_ on _N_ d when the _L_ -dependent entrainment, _E_ ( _N_ d, _L_ ), is integrated over the _L_ distribution; error bars indicate the standard error. 

2024b). In terms of mechanistic understanding, the simplest explanation is that the correlation is due to confounding rather than a causal relationship involving the entrainmentmediated mechanisms suggested by process scale modeling. 

This is where models had a second surprise in store: there is actually a causal negative relationship between aerosol and _L_ . The evidence for this causal relationship comes from SCM studies, where, like Guo et al. (2011), we find that increased aerosol, while holding all other boundary conditions fixed, leads to liquid water loss at sufficiently high _N_ d. Furthermore, this loss appears to be due to increased entrainment, or at least it occurs in conjunction with increased entrainment when the aerosol boundary condition is increased. At face value, this would seem to indicate excellent mechanistic agreement with LES-based process understanding that enhanced entrainment drying reduces _L_ . Also, 3D atmosphere runs show evidence for entrainment-mediated liquid water loss in correlations between entrainment and _N_ d. 

However, like Karset et al. (2020), we find that a secular _N_ d increase caused by anthropogenic emissions leads, at best, to a very weak decrease in _L_ unlike what would be expected from the SCM idealized case study or the relationships found in PD internal variability (increased _E_ and increasingly negative _∂L/∂t_ when _N_ d increases). This may be a manifestation of buffering of the cloud system against perturbations; a candidate for the buffering mechanism is that 


![Figure on page 13](https://youtongzheng.github.io/files/papers/md/P39_2024_Mulmenstadt_ACP/p13-07.png)


**Figure 11.** Susceptibility of entrainment and _∂L/∂t_ to _N_ d. Susceptibility to _N_ d is calculated as linear regression slope of log _E_ and _∂L/∂t_ against log _N_ d over instantaneous PD statistics within each _L_ bin. 

enhanced entrainment leads to sufficient liquid water loss to shut off entrainment driven by cloud-top radiative cooling, protecting the clouds from further liquid loss. 

Summarizing the findings from parts 1 and 2 of this series of papers, we come to the following conclusions. First, negative relationships between _N_ d and _L_ observed in PD internal variability are not necessarily indicative of a causal reduction in _L_ and thus not necessarily predictive of decreased _L_ when _N_ d increases due to anthropogenic emissions in GCMs. Second, causal negative relationships between _N_ d and _L_ in LES are not necessarily representative of the more diverse ensemble of clouds in the global-mean RA _L_ . Thus, the disagreement on the sign of RA _L_ between global models and other lines of evidence (Bellouin et al., 2020) may not be solely due to a deficiency in the GCM physics; it could also be due to known deficiencies in the other lines of evidence. 

Casting doubt on whether we even know the sign of RA _L_ is a highly unsatisfactory state of affairs. Answering the following six questions would provide a potential remedy: 

- **What complexity is required?** Many different processes are at play, and it is not clear which ones are represented in the models studied here through either parameterization or emerging from the interplay of physics and dynamics. There is certainly value in (and models are suited to) studying how the climate response depends on the processes included in the model. But trying to include all known or hypothesized processes 

Atmos. Chem. Phys., 24, 13633–13652, 2024 

https://doi.org/10.5194/acp-24-13633-2024 

J. Mülmenstädt et al.: Can GCMs represent cloud adjustments to aerosol–cloud interactions? 

13646 


![Figure on page 14](https://youtongzheng.github.io/files/papers/md/P39_2024_Mulmenstadt_ACP/p14-02.png)


**Figure 12.** E3SM 3D atmosphere, _d_ log _L/d_ log _N_ d, stratified by free-tropospheric relative humidity quartiles. The susceptibility is calculated from the differences, _�_ log _L_ and _�_ log _N_ d, between PD and PI emission runs averaged over each RH bin in each Sc region. Dashed lines indicate the regional Sc _d_ log _L/d_ log _N_ d mean integrated over free-tropospheric relative humidity. 

could fall into the trap of amassing a zoo of _n_ th indirect effects (Stevens and Feingold, 2009; Mülmenstädt and Feingold, 2018). Instead of making the model overly elaborate with redundant and competing parameterizations (Proske et al., 2023), the approach leading to the lowest climate projection uncertainty may lie in finding the minimal set of parameterizations that allow for the model to reproduce physical process understanding of the sensitivities that matter for the climate problem: sensitivities to those boundary conditions that change with aerosol and greenhouse-gas effective radiative forcing (ERF) or with global warming. Evident qualitative differences in the E3SM and ModelE3 SCM behaviors compared with one LES and the challenges of wellconstraining LES with observations are reminders that the representation of basic microphysical and turbulent processes still afford ample opportunity for tighter constraints. 

- **What resolution is required?** GCM resolution can offer, at best, a cartoon version of the mechanisms at play in real clouds. But cartoon does not have to be a pejorative; it is the simplest representation of reality that can convey the author’s intent (wit; satire; heuristic simplification; or, when applied metaphorically to models, predictive skill for a different climate state). As noted in the previous paragraph, there is value in simplicity. There is a trade-off between resolution and simplicity, however; the coarser the resolution, the greater the reliance on the parameterized physics and the longer the list of phenomena that need to be parameterized. Can the climate effect of entrainment be adequately captured by bulk entrainment throughout the GCM grid box, or is the mesoscale variability, in the form of the cloud-top 

circulation engulfing free-tropospheric air (e.g., Yamaguchi and Randall, 2012; Zhou and Bretherton, 2019), essential for a correct projection of the entrainment response to anthropogenic perturbations? (And, in that case, are kilometer-scale storm-resolving global models able to represent these features by beginning to resolve the mesoscale dynamics of large Sc cells?) How far this trade-off between resolution and parameterization can be pushed determines the minimal resolution required for reliable climate projections. Terai et al. (2020) and other studies already provide hints at the answer. An important additional piece of information that can be obtained from the entrainment diagnostics presented here is how entrainment behavior changes, qualitatively and quantitatively, as model resolution is coarsened from LES (or, ideally, direct numerical simulation of the cloud-top turbulence; Mellado et al., 2018) to global storm-resolving models to 10–100 km scale GCMs. 

- **How do base-state and process errors affect modeled climate responses?** Our results show that entrainment and its susceptibility are strong functions of _L_ and _N_ d. The climate response may also be a function of the model’s FT RH, which appears biased high in E3SMv2. Dependence on base state (Christensen et al., 2023; Varble et al., 2023) and competing processes (Mülmenstädt et al., 2020, 2021) in models necessitates careful evaluation of the base-state _N_ d and _L_ , paying close attention to issues of definition and aggregation (Elsaesser et al., 2017; Feingold et al., 2022; Varble et al., 2023). Better constraints on the base state alone can run into equifinality problems (von Bertalanffy, 1950; Beven and Freer, 2001; Lee et al., 2016; Regayre et al., 2018; Mülmenstädt and Feingold, 2018) that negate a direct reduction in climate projection uncertainty (Lee et al., 2016; Regayre et al., 2018; Mülmenstädt et al., 2020, 2021; Zelinka et al., 2022). In the case of entrainment, however, the apparent strong dependence of the process representation on base-state errors may yield a significant payoff in tighter constraints on climate projections when the base state is improved. 

- **What observational constraints on the entrainment process are available?** Along with vital advances in teasing causality out of observations of cloud _N_ d and _L_ (Fons et al., 2023), the biggest step forward along the observational track would be better constraints on the entrainment process itself. One possibility may be to diagnose subadiabaticity (Merk et al., 2016; Varble et al., 2023) as an indicator of the cloud liquid loss. This would only provide a time-integrated measure of the loss processes and, as such, would require disentangling entrainment drying from precipitation. 

Atmos. Chem. Phys., 24, 13633–13652, 2024 

https://doi.org/10.5194/acp-24-13633-2024 

J. Mülmenstädt et al.: Can GCMs represent cloud adjustments to aerosol–cloud interactions? 

13647 

- **How representative are susceptibilities derived in small ensembles of individual cases?** Given the difficulty of placing observational constraints on entrainment, the most convincing evidence for entrainmentmediated RA _L_ continues to come from LES studies. Large ensembles of LES cases (e.g., Gustafson Jr. et al., 2020; Glassmeier et al., 2019) are vital to provide resilience against the possibility that the wellstudied, often idealized canonical subsidence Sc conditions may not be representative of the global-mean role that cloud-top entrainment plays in effective radiative forcing of the climate by aerosol–cloud interactions (ERFaci). These LES ensembles will be particularly valuable if they span the initial-value and boundaryvalue problem aspects of the climate response (i.e., sample the vast variability in meteorology encountered by Sc clouds in the climate) and if they provide cloud life cycle evolution (Kazil et al., 2021) that can be validated against cloud life cycle observations (Christensen et al., 2020) sufficiently to ensure LES adequacy for purpose, given differing results in multi-LES studies (e.g., Ackerman et al., 2009). The same point on the importance of large ensembles holds for SCM studies: the differences between E3SM and ModelE3 SCM of the DYCOMS-II RF02 case, as well as the differences between the high-entrainment E3SM SCM and moderateentrainment E3SM 3D runs, illustrate the need for a set of SCM test cases that better approximate the diversity of meteorological conditions encountered in the climate. A way forward would be to perform the suite of SCM causal aerosol perturbation experiments and mechanism denial experiments from Sect. 3.2 on an ensemble of single-column cloud cases from a 3D run using the SCM ability to replay the forcing of the column by the 3D atmosphere (Bogenschutz et al., 2020). 

- **Was precipitation suppression the bigger problem all along?** According to our results, and consistent with Karset et al. (2020), cloud-top entrainment, even when represented in the model physics, only appears to play a small role in the global-mean RA _L_ . If this GCM finding reflects reality, focusing on the precipitation-mediated component of RA _L_ takes on renewed importance. 

Recognizing that the ACI climate problem is, at its core, a multiscale physics problem is crucial, as is recognizing that no single line of evidence is capable of putting our knowledge of RA _L_ on solid footing (Mülmenstädt and Feingold, 2018). The above research questions are a sketch of a multiscale modeling and observations roadmap. Simultaneously, by accounting for the multiscale nature of the problem, they would put us on a path of reliable climate projections beyond the global energy budget (e.g., projecting regional hydrologic extremes due to the spatial heterogeneity of ERFaci) by ensuring that global modeling systems correctly represent both 

the spatial pattern of ERF and the response of the circulation at all scales to this forcing (Mülmenstädt and Wilcox, 2021). 

## **Appendix A: Tracing DYCOMS-II RF02 model behavior from LES to SCM** 

The SCM setup here is based on the Ackerman et al. (2009) intercomparison of LESs, which is in turn based on airborne observations of a nocturnal marine Sc deck during the DYCOMS-II project (Stevens et al., 2003; vanZanten et al., 2005) following an approximate Lagrangian trajectory over 5 h (to paraphrase the description of Wyant et al., 2007). The purpose of this appendix is to connect LES of the case to the SCM setups and results in this study. 

A representative LES in that study was the Distributed Hydrodynamic Aerosol and Radiative Modeling Application (DHARMA) model, run here with two-moment cloud microphysics (Tornow et al., 2021) and with a vertical grid spacing of _δz_ = 5 to 200 m above the original inversion to avoid a positive feedback between entrainment and grid spacing that arises on the grid specified by Ackerman et al. (2009), which was designed to accommodate simulations of 6 h in duration instead of the 24 h used here. 

The ModelE3 SCM is run here following the specifications of Ackerman et al. (2009), with one departure being that aerosols are treated as a monomodal lognormal distribution with a fixed-number mixing ratio (corresponding to 60 cm<sup>−3</sup> at 900 hPa and 10 °C) instead of the bimodal size distribution specified by Ackerman et al. (2009), which produces comparable _N_ d values to the LES, as seen in Fig. A1. 

The LES and ModelE3 SCM model setups also both depart from the Ackerman et al. (2009) specification of cloud water sedimentation and instead use the treatment in their (similar) native microphysics schemes of cloud water sedimentation (assuming a gamma distribution with a relative dispersion of 0.3, per Geoffroy et al., 2010, in the SCM and with a relative dispersion of 0.2 in the LES). 

Given that this case was used for the development and default tuning of the ModelE3 SCM, it is not a surprise that the SCM results match the LES reasonably well, with the greatest differences being (1) modestly slower entrainment and, thus, deepening of the marine boundary layer (MBL) in the SCM and (2) about a factor of 2 less drizzle reaching the surface for most of the duration. While the formulations of the SCM and LES are different and such differences are to be expected, we note that a narrowing of the assumed droplet size distribution to match that in the LES has little impact and does not deepen the MBL more over the 24 h duration (not shown). We also note that the stronger drizzle for the LES is not explained by its assumption of a narrower raindrop size distribution, which on its own would instead be expected to result in weaker drizzle at the surface. 

As briefly noted in the main text, the SCM setup used for the E3SM further departs from the Ackerman et al. (2009) 

Atmos. Chem. Phys., 24, 13633–13652, 2024 

https://doi.org/10.5194/acp-24-13633-2024 

J. Mülmenstädt et al.: Can GCMs represent cloud adjustments to aerosol–cloud interactions? 

13648 


![Figure on page 16](https://youtongzheng.github.io/files/papers/md/P39_2024_Mulmenstadt_ACP/p16-02.png)


**Figure A1.** Evolution of domain-mean scalar diagnostics during 24 h simulations from DHARMA LES (solid blue line) and ModelE3 SCM using Beer’s law parameterization of longwave radiative cooling per Ackerman et al. (2009) (short-dashed red line) and the ModelE3 native LW radiative transfer (long-dashed green line). The panels at the top depict domain-mean inversion height (location of maximum gradient in potential temperature below 5 km in altitude), stratiform cloud cover (fraction of columns with an opacity of at least 2.5 in the LES), cloud droplet concentration (average weighted by cloud water mixing ratio), liquid water path, and surface precipitation rate. 

specification and the ModelE3 SCM setup here in a number of ways, among them by (1) not using the specified surface stress, (2) not adopting the specified Beer’s law parameterization of longwave flux divergence, and (3) not applying the local subsidence rate to vertical gradients using first-order upwinding to avoid complications with divergent flow but instead treating the specified divergence using the dynamic core. While we are unable to even begin to match departure (3), we are able to consider departures (1) and (2) with the ModelE3 SCM. For (1), we adopted the equilibrated surface stress from the E3SM results, which has had very little impact on the results (not shown). For (2), we used the ModelE3 native longwave radiation scheme employing the ModelE3 SCM standard machinery to patch in the McClatchey et al. (1972) standard atmosphere above the 1.5 km top of the initial sounding provided by Ackerman et al. (2009). As 


![Figure on page 16](https://youtongzheng.github.io/files/papers/md/P39_2024_Mulmenstadt_ACP/p16-05.png)


**Figure A2.** Domain-mean _L_ versus _N_ d (vertical average weighted by the cloud water mixing ratio) for the DHARMA LES (solid blue line) and two ModelE3 SCM configurations: the default tuning (short-dashed red line) analyzed in this study and the machine learning tuning, Tun1 (long-dashed green line), used in part 1. The outputs are averaged over hours 2–12, and Beer’s law parameterization of longwave flux divergence is used for the LES and SCM. 

seen in Fig. A1, doing so results in appreciably faster entrainment, which better matches the E3SM SCM results (Fig. 2) that also deepens by about 350 m over the 24 h duration. 

The inverted-V relationship between _L_ and _N_ d is evident in the LES and ModelE3 SCM results (Fig. A2). The match to the LES results is not a surprise for the default tuning as such a comparison was considered in the ModelE3 model development phase. However, the decent match of Tun1, a product of the machine learning tuning of the parent GCM, results partly from skill in limiting the range of parameters that the machine learning explored and partly from luck as some parameter combinations devised by the machine learning did not result in such a good match to the LES result in these terms (not shown). 

**Code and data availability.** The model output is available at https://doi.org/10.5281/zenodo.14286196 (Mülmenstädt et al., 2024a). The analysis code is available at https://doi.org/10.5281/zenodo.14286145 (Mülmenstädt, 2024). 

**Supplement.** The supplement related to this article is available online at: https://doi.org/10.5194/acp-24-13633-2024-supplement. 

Atmos. Chem. Phys., 24, 13633–13652, 2024 

https://doi.org/10.5194/acp-24-13633-2024 

J. Mülmenstädt et al.: Can GCMs represent cloud adjustments to aerosol–cloud interactions? 

13649 

**Author contributions.** All authors contributed to the experiment design, model runs, data analysis, or manuscript writing. 

**Competing interests.** At least one of the (co-)authors is a member of the editorial board of _Atmospheric Chemistry and Physics_ . 

**Disclaimer.** Publisher’s note: Copernicus Publications remains neutral with regard to jurisdictional claims made in the text, published maps, institutional affiliations, or any other geographical representation in this paper. While Copernicus Publications makes every effort to include appropriate place names, the final responsibility lies with the authors. 

**Acknowledgements.** Bjorn Stevens’s suggestion to use budget equations to characterize models’ entrainment behavior provided the spark for this work. We thank Christopher Bretherton, YaoSheng Chen, Leo Donner, Graham Feingold, Tom Goren, Ed Gryspeerdt, Peter Kalmus, Jan Kazil, Adrian Lock, Roger Marchand, Daniel McCoy, Isabel McCoy, Roberto Mechoso, Brian Medeiros, Juan-Pedro Mellado, Yi Ming, Prasanth Prabhakaran, Phil Rasch, Christina Sackmann, Yunpeng Shan, Philip Stier, Shuaiqi Tang, João Teixeira, Chris Terai, Yoko Tsushima, Hui Wan, Rob Wood, Heng Xiao, Tak Yamaguchi, Mark Zelinka, Jianhao Zhang, Xiaoli Zhou, and four reviewers for comments and discussion. This work arises from the 2020 US Climate Modeling Summit held virtually and chaired by Gavin Schmidt and Susanne Bauer. 

**Financial support.** Johannes Mülmenstädt was supported by the Office of Science, US Department of Energy (DOE) Biological and Environmental Research, as part of the Earth System Model Development (ESMD) program area and used resources of the National Energy Research Scientific Computing Center (NERSC), a US DOE Office of Science User Facility located at Lawrence Berkeley National Laboratory (contract no. DE-AC02-05CH11231). The entrainment diagnostics were developed under the EAGLES project funded by the US DOE ESMD program area. Andrew S. Ackerman, Ann M. Fridlind, Florian Tornow, and Susanne E. Bauer were supported by the NASA Modeling, Analysis, and Prediction Program, and their computational resources were provided by the NASA Center for Climate Simulation (NCCS) at the Goddard Space Flight Center. The Pacific Northwest National Laboratory (PNNL) is operated for the DOE by the Battelle Memorial Institute (contract no. DE-AC05-76RLO1830). 

**Review statement.** This paper was edited by Guy Dagan and reviewed by four anonymous referees. 

## **References** 

- Ackerman, A., Kirkpatrick, M., Stevens, D., and Toon, O.: The impact of humidity above stratiform clouds on indirect aerosol climate forcing, Nature, 432, 1014–1017, https://doi.org/10.1038/nature03174, 2004. 

- Ackerman, A. S., vanZanten, M. C., Stevens, B., SavicJovcic, V., Bretherton, C. S., Chlond, A., Golaz, J.-C., Jiang, H., Khairoutdinov, M., Krueger, S. K., Lewellen, D. C., Lock, A., Moeng, C.-H., Nakamura, K., Petters, M. D., Snider, J. R., Weinbrecht, S., and Zulauf, M.: Largeeddy simulations of a drizzling, stratocumulus-topped marine boundary layer, Mon. Weather Rev., 137, 1083–1110, https://doi.org/10.1175/2008MWR2582.1, 2009. 

- Bellouin, N., Quaas, J., Gryspeerdt, E., Kinne, S., Stier, P., WatsonParris, D., Boucher, O., Carslaw, K. S., Christensen, M., Daniau, A.-L., Dufresne, J.-L., Feingold, G., Fiedler, S., Forster, P., Gettelman, A., Haywood, J. M., Lohmann, U., Malavelle, F., Mauritsen, T., McCoy, D. T., Myhre, G., Mülmenstädt, J., Neubauer, D., Possner, A., Rugenstein, M., Sato, Y., Schulz, M., Schwartz, S. E., Sourdeval, O., Storelvmo, T., Toll, V., Winker, D., and Stevens, B.: Bounding global aerosol radiative forcing of climate change, Rev. Geophys., 58, e2019RG000660, https://doi.org/10.1029/2019RG000660, 2020. 

- Beven, K. and Freer, J.: Equifinality, data assimilation, and uncertainty estimation in mechanistic modelling of complex environmental systems using the GLUE methodology, J. Hydrol., 249, 11–29, https://doi.org/10.1016/S0022-1694(01)00421-8, 2001. 

- Bogenschutz, P. A., Tang, S., Caldwell, P. M., Xie, S., Lin, W., and Chen, Y.-S.: The E3SM version 1 single-column model, Geosci. Model Dev., 13, 4443–4458, https://doi.org/10.5194/gmd-134443-2020, 2020. 

- Bretherton, C. S. and Park, S.: A new bulk shallow-cumulus model and implications for penetrative entrainment feedback on updraft buoyancy, J. Atmos. Sci., 65, 2174–2193, https://doi.org/10.1175/2007JAS2242.1, 2008. 

- Bretherton, C. S., Blossey, P. N., and Uchida, J.: Cloud droplet sedimentation, entrainment efficiency, and subtropical stratocumulus albedo, Geophys. Res. Lett., 34, L03813, https://doi.org/10.1029/2006GL027648, 2007. 

- Caldwell, P., Bretherton, C. S., and Wood, R.: Mixed-layer budget analysis of the diurnal cycle of entrainment in Southeast Pacific stratocumulus, J. Atmos. Sci., 62, 3775–3791, https://doi.org/10.1175/JAS3561.1, 2005. 

- Cesana, G., Del Genio, A. D., Ackerman, A. S., Kelley, M., Elsaesser, G., Fridlind, A. M., Cheng, Y., and Yao, M.-S.: Evaluating models’ response of tropical low clouds to SST forcings using CALIPSO observations, Atmos. Chem. Phys., 19, 2813– 2832, https://doi.org/10.5194/acp-19-2813-2019, 2019. 

- Cesana, Gregory, V., Ackerman, A. S., Fridlind, A. M., Silber, I., and Kelley, M.: Snow reconciles observed and simulated phase partitioning and increases cloud feedback, Geophys. Res. Lett., 48, e2021GL094876, https://doi.org/10.1029/2021GL094876, 2021. 

- Christensen, M. W., Jones, W. K., and Stier, P.: Aerosols enhance cloud lifetime and brightness along the stratus-tocumulus transition, P. Nat. Acad. Sci. USA, 117, 17591–17598, https://doi.org/10.1073/pnas.1921231117, 2020. 

- Christensen, M. W., Ma, P.-L., Wu, P., Varble, A. C., Mülmenstädt, J., and Fast, J. D.: Evaluation of aerosol–cloud interactions in E3SM using a Lagrangian framework, Atmos. Chem. Phys., 23, 2789–2812, https://doi.org/10.5194/acp-23-2789-2023, 2023. 

- Covert, J. A., Mechem, D. B., and Zhang, Z.: Subgrid-scale horizontal and vertical variation of cloud water in stratocumulus clouds: a case study based on LES and comparisons 

Atmos. Chem. Phys., 24, 13633–13652, 2024 

https://doi.org/10.5194/acp-24-13633-2024 

J. Mülmenstädt et al.: Can GCMs represent cloud adjustments to aerosol–cloud interactions? 

13650 

- with in situ observations, Atmos. Chem. Phys., 22, 1159–1174, https://doi.org/10.5194/acp-22-1159-2022, 2022. 

- Elsaesser, G. S., O’Dell, C. W., Lebsock, M. D., Bennartz, R., Greenwald, T. J., and Wentz, F. J.: The Multisensor Advanced Climatology of Liquid Water Path (MAC-LWP), J. Climate, 30, 10193–10210, https://doi.org/10.1175/JCLI-D-16-0902.1, 2017. 

- Eyring, V., Bony, S., Meehl, G. A., Senior, C. A., Stevens, B., Stouffer, R. J., and Taylor, K. E.: Overview of the Coupled Model Intercomparison Project Phase 6 (CMIP6) experimental design and organization, Geosci. Model Dev., 9, 1937–1958, https://doi.org/10.5194/gmd-9-1937-2016, 2016. 

- Feingold, G., Goren, T., and Yamaguchi, T.: Quantifying albedo susceptibility biases in shallow clouds, Atmos. Chem. Phys., 22, 3303–3319, https://doi.org/10.5194/acp-22-3303-2022, 2022. 

- Fons, E., Runge, J., Neubauer, D., and Lohmann, U.: Stratocumulus adjustments to aerosol perturbations disentangled with a causal approach, npj Clim. Atmos. Sci., 6, 130, https://doi.org/10.1038/s41612-023-00452-w, 2023. 

- Geoffroy, O., Brenguier, J.-L., and Burnet, F.: Parametric representation of the cloud droplet spectra for LES warm bulk microphysical schemes, Atmos. Chem. Phys., 10, 4835–4848, https://doi.org/10.5194/acp-10-4835-2010, 2010. 

- Gettelman, A., Morrison, H., Santos, S., Bogenschutz, P., and Caldwell, P. M.: Advanced two-moment bulk microphysics for global models. Part II: Global model solutions and aerosol–cloud interactions, J. Climate, 28, 1288–1307, https://doi.org/10.1175/JCLI-D-14-00103.1, 2015. 

- Glassmeier, F., Hoffmann, F., Johnson, J. S., Yamaguchi, T., Carslaw, K. S., and Feingold, G.: An emulator approach to stratocumulus susceptibility, Atmos. Chem. Phys., 19, 10191– 10203, https://doi.org/10.5194/acp-19-10191-2019, 2019. 

- Golaz, J. C., Larson, V. E., and Cotton, W. R.: A PDF-based model for boundary layer clouds. Part I: Method and model description, J. Atmos. Sci., 59, 3540–3551, https://doi.org/10.1175/15200469(2002)059<3540:APBMFB>2.0.CO;2, 2002. 

- Golaz, J.-C., Salzmann, M., Donner, L. J., Horowitz, L. W., Ming, Y., and Zhao, M.: Sensitivity of the aerosol indirect effect to subgrid variability in the cloud parameterization of the GDFL atmosphere general circulation model AM3, J. Climate, 24, 3145– 3160, https://doi.org/10.1175/2010JCLI3945.1, 2011. 

- Golaz, J.-C., Van Roekel, L. P., Zheng, X., Roberts, A. F., Wolfe, J. D., Lin, W., Bradley, A. M., Tang, Q., Maltrud, M. E., Forsyth, R. M., Zhang, C., Zhou, T., Zhang, K., Zender, C. S., Wu, M., Wang, H., Turner, A. K., Singh, B., Richter, J. H., Qin, Y., Petersen, M. R., Mametjanov, A., Ma, P.-L., Larson, V. E., Krishna, J., Keen, N. D., Jeffery, N., Hunke, E. C., Hannah, W. M., Guba, O., Griffin, B. M., Feng, Y., Engwirda, D., Di Vittorio, A. V., Dang, C., Conlon, L. M., Chen, C.-C.-J., Brunke, M. A., Bisht, G., Benedict, J. J., Asay-Davis, X. S., Zhang, Y., Zhang, M., Zeng, X., Xie, S., Wolfram, P. J., Vo, T., Veneziani, M., Tesfa, T. K., Sreepathi, S., Salinger, A. G., Eyre, J. E. J. R., Prather, M. J., Mahajan, S., Li, Q., Jones, P. W., Jacob, R. L., Huebler, G. W., Huang, X., Hillman, B. R., Harrop, B. E., Foucar, J. G., Fang, Y., Comeau, D. S., Caldwell, P. M., Bartoletti, T., Balaguru, K., Taylor, M. A., McCoy, R. B., Leung, L. R., and Bader, D. C.: The DOE E3SM model version 2: Overview of the physical model and initial model evaluation, J. Adv. Model. Earth Syst., 14, e2022MS003156, https://doi.org/10.1029/2022MS003156, 2022. 

- Gryspeerdt, E., Mülmenstädt, J., Gettelman, A., Malavelle, F. F., Morrison, H., Neubauer, D., Partridge, D. G., Stier, P., Takemura, T., Wang, H., Wang, M., and Zhang, K.: Surprising similarities in model and observational aerosol radiative forcing estimates, Atmos. Chem. Phys., 20, 613–623, https://doi.org/10.5194/acp20-613-2020, 2020. 

- Guo, H., Golaz, J.-C., and Donner, L. J.: Aerosol effects on stratocumulus water paths in a PDF-based parameterization, Geophys. Res. Lett., 38, L17808, https://doi.org/10.1029/2011GL048611, 2011. 

- Gustafson Jr., W. I., Vogelmann, A. M., Li, Z., Cheng, X., Dumas, K. K., Endo, S., Johnson, K. L., Krishna, B., Toto, T., and Xiao, H.: The Large-Eddy Simulation (LES) Atmospheric Radiation Measurement (ARM) Symbiotic Simulation and Observation (LASSO) activity for continental shallow convection, B. Am. Meteorol. Soc., 101, E462–E479, https://doi.org/10.1175/BAMS-D-19-0065.1, 2020. 

- Hoffmann, F., Glassmeier, F., Yamaguchi, T., and Feingold, G.: Liquid water path steady states in stratocumulus: Insights from process-level emulation and mixed-layer theory, J. Atmos. Sci., 77, 2203–2215, https://doi.org/10.1175/JAS-D-19-0241.1, 2020. 

- Kalmus, P., Lebsock, M., and Teixeira, J.: Observational boundary layer energy and water budgets of the stratocumulus-to-cumulus transition, J. Climate, 27, 9155– 9170, https://doi.org/10.1175/JCLI-D-14-00242.1, 2014. 

- Karset, I. H. H., Gettelman, A., Storelvmo, T., Alterskjaer, K., and Berntsen, T. K.: Exploring impacts of size-dependent evaporation and entrainment in a global model, J. Geophys. Res., 125, e2019JD031817, https://doi.org/10.1029/2019JD031817, 2020. 

- Kazil, J., Christensen, M. W., Abel, S. J., Yamaguchi, T., and Feingold, G.: Realism of Lagrangian large eddy simulations driven by reanalysis meteorology: Tracking a pocket of open cells under a biomass burning aerosol layer, J. Adv. Model. Earth Syst., 13, e2021MS002664, https://doi.org/10.1029/2021MS002664, 2021. 

- Larson, V. E.: CLUBB-SILHS: A parameterization of subgrid variability in the atmosphere, arXiv [preprint], https://doi.org/10.48550/arXiv.1711.03675, 2022. 

- Lee, L. A., Reddington, C. L., and Carslaw, K. S.: On the relationship between aerosol model uncertainty and radiative forcing uncertainty, P. Natl. Acad. Sci. USA, 113, 5820–5827, https://doi.org/10.1073/pnas.1507050113, 2016. 

- Lilly, D.: Models of cloud-topped mixed layers under a strong inversion, Quart. J. Roy. Meteorol. Soc., 94, 292–309, https://doi.org/10.1002/qj.49709440106, 1968. 

- Lock, A. P., Brown, A. R., Bush, M. R., Martin, G. M., and Smith, R. N. B.: A new boundary layer mixing scheme. Part I: Scheme description and single-column model tests, Mon. Weather Rev., 128, 3187–3199, https://doi.org/10.1175/15200493(2000)128<3187:ANBLMS>2.0.CO;2, 2000. 

- Ma, P.-L., Harrop, B. E., Larson, V. E., Neale, R. B., Gettelman, A., Morrison, H., Wang, H., Zhang, K., Klein, S. A., Zelinka, M. D., Zhang, Y., Qian, Y., Yoon, J.-H., Jones, C. R., Huang, M., Tai, S.-L., Singh, B., Bogenschutz, P. A., Zheng, X., Lin, W., Quaas, J., Chepfer, H., Brunke, M. A., Zeng, X., Mülmenstädt, J., Hagos, S., Zhang, Z., Song, H., Liu, X., Pritchard, M. S., Wan, H., Wang, J., Tang, Q., Caldwell, P. M., Fan, J., Berg, L. K., Fast, J. D., Taylor, M. A., Golaz, J.-C., Xie, S., Rasch, P. J., and Leung, L. R.: Better calibration of cloud parameteriza- 

Atmos. Chem. Phys., 24, 13633–13652, 2024 

https://doi.org/10.5194/acp-24-13633-2024 

J. Mülmenstädt et al.: Can GCMs represent cloud adjustments to aerosol–cloud interactions? 

13651 

tions and subgrid effects increases the fidelity of the E3SM Atmosphere Model version 1, Geosci. Model Dev., 15, 2881–2916, https://doi.org/10.5194/gmd-15-2881-2022, 2022. 

- Mahfouz, N., Mülmenstädt, J., and Burrows, S.: Present-day correlations are insufficient to predict cloud albedo change by anthropogenic aerosols in E3SM v2, Atmos. Chem. Phys., 24, 7253– 7260, https://doi.org/10.5194/acp-24-7253-2024, 2024. 

- McCoy, D. T., Field, P., Gordon, H., Elsaesser, G. S., and Grosvenor, D. P.: Untangling causality in midlatitude aerosol– cloud adjustments, Atmos. Chem. Phys., 20, 4085–4103, https://doi.org/10.5194/acp-20-4085-2020, 2020. 

- Medeiros, B. and Stevens, B.: Revealing differences in GCM representations of low clouds, Clim. Dynam., 36, 385–399, https://doi.org/10.1007/s00382-009-0694-5, 2011. 

- Mellado, J. P.: Cloud-top entrainment in stratocumulus clouds, Ann. Rev. Fluid Mech., 49, 145–169, https://doi.org/10.1146/annurevfluid-010816-060231, 2017. 

- Mellado, J. P., Bretherton, C. S., Stevens, B., and Wyant, M. C.: DNS and LES for simulating stratocumulus: Better together, J. Adv. Model. Earth Syst., 10, 1421–1438, https://doi.org/10.1029/2018MS001312, 2018. 

- Merk, D., Deneke, H., Pospichal, B., and Seifert, P.: Investigation of the adiabatic assumption for estimating cloud micro- and macrophysical properties from satellite and ground observations, Atmos. Chem. Phys., 16, 933–952, https://doi.org/10.5194/acp-16933-2016, 2016. 

- Mülmenstädt, J.: jmuelmen/egusphere-2024-778: jmuelmen/egusphere-2024-778_ACP_accepted (jmuelmen/egusphere-2024-778_ACP_accepted), Zenodo [code], https://doi.org/10.5281/zenodo.14286145, 2024. 

- Mülmenstädt, J. and Feingold, G.: The radiative forcing of aerosol–cloud interactions in liquid clouds: Wrestling and embracing uncertainty, Curr. Clim. Change Rep., 4, 23–40, https://doi.org/10.1007/s40641-018-0089-y, 2018. 

- Mülmenstädt, J. and Wilcox, L. J.: The fall and rise of the global climate model, J. Adv. Model. Earth Syst., 13, e2021MS002781, https://doi.org/10.1029/2021MS002781, 2021. 

- Mülmenstädt, J., Nam, C., Salzmann, M., Kretzschmar, J., L’Ecuyer, T. S., Lohmann, U., Ma, P.-L., Myhre, G., Neubauer, D., Stier, P., Suzuki, K., Wang, M., and Quaas, J.: Reducing the aerosol forcing uncertainty using observational constraints on warm rain processes, Sci. Adv., 6, eaaz6433, https://doi.org/10.1126/sciadv.aaz6433, 2020. 

- Mülmenstädt, J., Salzmann, M., Kay, J. E., Zelinka, M. D., Ma, P.-L., Nam, C., Kretzschmar, J., Hörnig, S., and Quaas, J.: An underestimated negative cloud feedback from cloud lifetime changes, Nat. Clim. Chang., 11, 508–513, https://doi.org/10.1038/s41558-021-01038-1, 2021. 

- Mülmenstädt, J., Ackerman, A., Fridlind, A., and Mahfouz, N.: Model summary files for https://doi.org/10.5194/egusphere-2024-778, Zenodo [data set], https://doi.org/10.5281/zenodo.14286196, 2024a. 

- Mülmenstädt, J., Gryspeerdt, E., Dipu, S., Quaas, J., Ackerman, A. S., Fridlind, A. M., Tornow, F., Bauer, S. E., Gettelman, A., Ming, Y., Zheng, Y., Ma, P.-L., Wang, H., Zhang, K., Christensen, M. W., Varble, A. C., Leung, L. R., Liu, X., Neubauer, D., Partridge, D. G., Stier, P., and Takemura, T.: General circulation models simulate negative liquid water path–droplet number correlations, but anthropogenic aerosols still increase sim- 

ulated liquid water path, Atmos. Chem. Phys., 24, 7331–7345, https://doi.org/10.5194/acp-24-7331-2024, 2024b. 

- Proske, U., Ferrachat, S., Klampt, S., Abeling, M., and Lohmann, U.: Addressing complexity in global aerosol climate model cloud microphysics, J. Adv. Model. Earth Syst., 15, e2022MS003571, https://doi.org/10.1029/2022MS003571, 2023. 

- Randall, D.: Stratocumulus cloud deepening through entrainment, Tellus A, 36, 446–457, https://doi.org/10.3402/tellusa.v36i5.11646, 1984. 

- Randall, D., Abeles, J., and Corsetti, T.: Seasonal simulations of the planetary boundary-layer and boundarylayer stratocumulus clouds with a general-circulation model, J. Atmos. Sci., 42, 641–676, https://doi.org/10.1175/15200469(1985)042<0641:SSOTPB>2.0.CO;2, 1985. 

- Regayre, L. A., Johnson, J. S., Yoshioka, M., Pringle, K. J., Sexton, D. M. H., Booth, B. B. B., Lee, L. A., Bellouin, N., and Carslaw, K. S.: Aerosol and physical atmosphere model parameters are both important sources of uncertainty in aerosol ERF, Atmos. Chem. Phys., 18, 9975–10006, https://doi.org/10.5194/acp18-9975-2018, 2018. 

- Salzmann, M., Ming, Y., Golaz, J.-C., Ginoux, P. A., Morrison, H., Gettelman, A., Krämer, M., and Donner, L. J.: Two-moment bulk stratiform cloud microphysics in the GFDL AM3 GCM: Description, evaluation, and sensitivity tests, Atmos. Chem. Phys., 10, 8037–8064, https://doi.org/10.5194/acp-10-8037-2010, 2010. 

- Stephens, G.: Radiation profiles in extended water clouds. I: Theory, J. Atmos. Sci., 35, 2111–2122, https://doi.org/10.1175/15200469(1978)035<2111:RPIEWC>2.0.CO;2, 1978. 

- Stevens, B.: Entrainment in stratocumulus-topped mixed layers, Q. J. Roy. Meteorol. Soc., 128, 2663–2690, https://doi.org/10.1256/qj.01.202, 2002. 

- Stevens, B.: Atmospheric moist convection, Annu. Rev. Earth Planet. Sci., 33, 605–643, https://doi.org/10.1146/annurev.earth.33.092203.122658, 2005. 

- Stevens, B. and Feingold, G.: Untangling aerosol effects on clouds and precipitation in a buffered system, Nature, 461, 607–613, https://doi.org/10.1038/nature08281, 2009. 

- Stevens, B., Lenschow, D. H., Vali, G., Gerber, H., Bandy, A., Blomquist, B., Brenguier, J. L., Bretherton, C. S., Burnet, F., Campos, T., Chai, S., Faloona, I., Friesen, D., Haimov, S., Laursen, K., Lilly, D. K., Loehrer, S. M., Malinowski, S. P., Morley, B., Petters, M. D., Rogers, D. C., Russell, L., SavicJovac, V., Snider, J. R., Straub, D., Szumowski, M. J., Takagi, H., Thornton, D. C., Tschudi, M., Twohy, C., Wetzel, M., and van Zanten, M. C.: Dynamics and Chemistry of Marine Stratocumulus—DYCOMS-II, B. Am. Meteorol. Soc., 84, 579– 593, https://doi.org/10.1175/BAMS-84-5-579, 2003. 

- Terai, C. R., Pritchard, M. S., Blossey, P., and Bretherton, C. S.: The impact of resolving subkilometer processes on aerosolcloud interactions of low-level clouds in global model simulations, J. Adv. Model. Earth Syst., 12, e2020MS002274, https://doi.org/10.1029/2020MS002274, 2020. 

- Tornow, F., Ackerman, A. S., and Fridlind, A. M.: Preconditioning of overcast-to-broken cloud transitions by riming in marine cold air outbreaks, Atmos. Chem. Phys., 21, 12049–12067, https://doi.org/10.5194/acp-21-12049-2021, 2021. 

- vanZanten, M. C., Stevens, B., Vali, G., and Lenschow, D. H.: Observations of drizzle in nocturnal marine stratocumulus, J. 

Atmos. Chem. Phys., 24, 13633–13652, 2024 

https://doi.org/10.5194/acp-24-13633-2024 

J. Mülmenstädt et al.: Can GCMs represent cloud adjustments to aerosol–cloud interactions? 

13652 

- Atmos. Sci., 62, 88–106, https://doi.org/10.1175/JAS-3355.1, 2005. 

- Varble, A. C., Ma, P.-L., Christensen, M. W., Mülmenstädt, J., Tang, S., and Fast, J.: Evaluation of liquid cloud albedo susceptibility in E3SM using coupled eastern North Atlantic surface and satellite retrievals, Atmos. Chem. Phys., 23, 13523–13553, https://doi.org/10.5194/acp-23-13523-2023, 2023. 

- von Bertalanffy, L.: The theory of open systems in physics and biology, Science, 111, 23–29, https://doi.org/10.1126/science.111.2872.23, 1950. 

- Wood, R.: Stratocumulus clouds, Mon. Weather Rev., 140, 2373– 2423, https://doi.org/10.1175/MWR-D-11-00121.1, 2012. 

- Wyant, M. C., Bretherton, C. S., Chlond, A., Griffin, B. M., Kitagawa, H., Lappen, C.-L., Larson, V. E., Lock, A., Park, S., de Roode, S. R., Uchida, J., Zhao, M., and Ackerman, A. S.: A single-column model intercomparison of a heavily drizzling stratocumulus-topped boundary layer, J. Geophys. Res., 112, D24204, https://doi.org/10.1029/2007JD008536, 2007. 

- Xie, S., Wang, Y.-C., Lin, W., Ma, H.-Y., Tang, Q., Tang, S., Zheng, X., Golaz, J.-C., Zhang, G. J., and Zhang, M.: Improved diurnal cycle of precipitation in E3SM with a revised convective triggering function, J. Adv. Model. Earth Syst., 11, 2290–2310, https://doi.org/10.1029/2019MS001702, 2019. 

- Yamaguchi, T. and Randall, D. A.: Cooling of entrained parcels in a large-eddy simulation, J. Atmos. Sci., 69, 1118–1136, https://doi.org/10.1175/JAS-D-11-080.1, 2012. 

   - Zhang, G. and Mcfarlane, N.: Sensitivity of climate simulations to the parameterization of cumulus convection in the Canadian Climate Center general-circulation model, Atmos. Ocean, 33, 407– 446, https://doi.org/10.1080/07055900.1995.9649539, 1995. 

   - Zhang, J. and Feingold, G.: Distinct regional meteorological influences on low-cloud albedo susceptibility over global marine stratocumulus regions, Atmos. Chem. Phys., 23, 1073–1090, https://doi.org/10.5194/acp-23-1073-2023, 2023. 

   - Zhang, J., Zhou, X., Goren, T., and Feingold, G.: Albedo susceptibility of northeastern Pacific stratocumulus: The role of covarying meteorological conditions, Atmos. Chem. Phys., 22, 861– 880, https://doi.org/10.5194/acp-22-861-2022, 2022. 

   - Zhou, C. and Penner, J. E.: Why do general circulation models overestimate the aerosol cloud lifetime effect? A case study comparing CAM5 and a CRM, Atmos. Chem. Phys., 17, 21–29, https://doi.org/10.5194/acp-17-21-2017, 2017. 

   - Zhou, X. and Bretherton, C. S.: Simulation of mesoscale cellular convection in marine stratocumulus: 2. Nondrizzling conditions, J. Adv. Model. Earth Syst., 11, 3–18, https://doi.org/10.1029/2018MS001448, 2019. 

   - Zhu, P., Bretherton, C. S., Köhler, M., Cheng, A. N., Chlond, A., Geng, Q. Z., Austin, P., Golaz, J. C., Lenderink, G., Lock, A., and Stevens, B.: Intercomparison and interpretation of singlecolumn model simulations of a nocturnal stratocumulus-topped marine boundary layer, Mon. Weather Rev., 133, 2741–2758, https://doi.org/10.1175/MWR2997.1, 2005. 

- Zelinka, M. D., Klein, S. A., Qin, Y., and Myers, T. A.: Evaluating climate models’ cloud feedbacks against expert judgment, J. Geophys. Res., 127, e2021JD035198, https://doi.org/10.1029/2021JD035198, 2022. 

Atmos. Chem. Phys., 24, 13633–13652, 2024 

https://doi.org/10.5194/acp-24-13633-2024 

