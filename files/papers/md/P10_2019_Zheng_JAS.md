# Theoretical understanding of the linear relationship between convective updrafts and cloud-base height for shallow cumulus clouds. Part I: Maritime conditions

Zheng, Y. (2019). *Journal of the Atmospheric Sciences*, 76(8), 2539–2558. https://doi.org/10.1175/JAS-D-18-0323.1

> Converted automatically from the published PDF (https://youtongzheng.github.io/files/papers/P10_2019_Zheng_JAS.pdf) for reading and for AI tools. Text and figures are complete; equations, tables, and special symbols may be garbled. Cite and check against the PDF.

---

2539 

AUGUST 2019 

Z H E N G 

# Theoretical Understanding of the Linear Relationship between Convective Updrafts and Cloud-Base Height for Shallow Cumulus Clouds. Part I: Maritime Conditions 

## YOUTONG ZHENG 

Earth System Science Interdisciplinary Center, University of Maryland, College Park, College Park, Maryland 

(Manuscript received 2 November 2018, in final form 22 May 2019) 

### ABSTRACT 

Zheng and Rosenfeld found linear relationships between the convective updrafts and cloud-base height zb using ground-based observations over both land and ocean. The empirical relationships allow for a novel satellite remote sensing technique of inferring the cloud-base updrafts and cloud condensation nuclei concentration, both of which are important for understanding aerosol–cloud–climate interactions but have been notoriously difficult to retrieve from space. In Part I of a two-part study, a theoretical framework is established for understanding this empirical relationship over the ocean. Part II deals with continental cumulus clouds. Using the bulk concept of mixed-layer (ML) model for shallow cumulus, I found that this relationship arises from the conservation law of energetics that requires the radiative flux divergence of an ML to balance surface buoyancy flux. Given a certain ML radiative cooling rate per unit mass Q, a deeper ML (higher zb) undergoes more radiative cooling and requires stronger surface buoyancy flux to balance it, leading to stronger updrafts. The rate with which the updrafts vary with zb is modulated by Q. The cooling rate Q manifests strong resilience to external large-scale forcing that spans a wide range of climatology, allowing the slope of the updrafts–zb relationship to remain nearly invariant. This causes the relationship to manifest linearity. The physical mechanism underlying the resilience of Q to large-scale forcing, such as free-tropospheric moisture and sea surface temperature, is investigated through the lens of the radiative transfer theory (two-stream Schwarzschild equations) and an ML model for shallow cumulus. 

## 1. Introduction 

Shallow cumulus clouds play an important role in Earth’s radiation budget (Hartmann et al. 1992; Rossow and Schiffer 1999). They are sustained by convective updrafts that feed moisture and cloud condensation nuclei (CCN) to the clouds. Convective updraft speed has received attention not commensurate with its critical significance in understanding the aerosol–cloud interactions and their climatic effects (Rosenfeld 2014; Rosenfeld et al. 2014b; Donner et al. 2016; Seinfeld et al. 2016). A key reason for the underexploration of convective updrafts is the notorious difficulty of measuring them. Without sufficient observations, numerical modeling of updrafts remains poorly constrained (Donner et al. 2016). It is even suggested that the low fidelity of atmospheric models in simulating the updrafts gives rise to the large uncertainties with which the climate forcing and sensitivity are estimated (Donner et al. 2016). 

Corresponding author: Youtong Zheng, zhengyoutong@ gmail.com 

Recent progresses in satellite-based inference of convective updrafts (Zheng and Rosenfeld 2015; Zheng et al. 2015, 2016) attempt to remedy, if not fill, this observational gap. The key idea of these techniques is that, instead of directly measuring the updrafts that proves to be expensive and limited in temporal and spatial coverage, we can infer them by quantifying the convective energy that propels the updrafts. The convective energy is estimated from physical variables that are easier to obtain such as surface temperatures (Zheng et al. 2015), cloud-base height (Zheng and Rosenfeld 2015), and cloud-top radiative cooling for stratocumulus (Zheng et al. 2016). These energy-quantification methods inevitably rely, to a varying degree, on empirically determined parameters and relationships. Among these relationships, the most intriguing and perhaps promising one is the linear relationship between the updrafts and cloud-base heights (Zheng and Rosenfeld 2015) because of its simplicity and validity over both land and ocean. Moreover, with emerging satellite imagers with highresolution infrared channels [e.g., Visible Infrared Imaging Radiometer Suite (VIIRS) onboard the Suomi 

DOI: 10.1175/JAS-D-18-0323.1 

� 2019 American Meteorological Society. For information regarding reuse of this content and general copyright information, consult the AMS Copyright Policy (www.ametsoc.org/PUBSReuseLicenses). 

2540 

VOLUME 76 

J O U R N A L O F T H E A T M O S P H E R I C S C I E N C E S 

NPP satellite], it has become possible to retrieve the convective cloud-base temperature and height zb with high accuracy (Zhu et al. 2014). With the zb, the updrafts– zb linear relationship allows the updrafts to be inferred (Zheng and Rosenfeld 2015). This concept of updrafts remote sensing has been applied to a new method of satellite retrieval of CCN concentration by using natural clouds as CCN chambers (Rennó et al. 2013; Rosenfeld et al. 2014a, 2016). 

This updrafts–zb relationship has been applied universally regardless of the underlying surface type: land or ocean (e.g., Rosenfeld et al. 2016, 2019; Yue et al. 2019). Experimental data show that the relationship of cloudbase updrafts versus zb is ;20% steeper over land than that over the ocean, but the scatter of the samples, in particular over land, is too large for such a difference to achieve statistical significance (Zheng and Rosenfeld 2015). Is the statistical indifference physical? Or are there unnoticed influential factors that regulate updrafts without affecting zb, or vice versa, causing a more scattered relationship over land? In either case, a well-established theoretical framework that elucidates the physical mechanisms behind the relations are still lacking, which motivates the current study. This paper, as Part I of a two-part study, focuses on shallow cumulus over the ocean. Part II deals with continental clouds. It makes physical sense to distinguish between cumulus clouds in maritime and continental conditions because the ocean has a much larger thermal inertia. Marine boundary layers are typically considered as quasi-steady systems whereas continental boundary layers are more unsteady and more strongly forced by the surface sensible heat fluxes that change rapidly at a diurnal scale. Marine clouds might be an appropriate starting point for studying this problem because equilibrium assumption markedly simplifies the analytic treatment of the system. Moreover, this study uses the Deardorff convective velocity scale w* (Deardorff 1970) to approximate the strength of updrafts; w* has been shown to be a good approximation of convective updrafts (Fig. 4a in van Stratum et al. 2014), but only when the surface fluxes are stationary (van Driel and Jonker 2010). Under nonstationary surface forcing, such as in decay phase of a continental cumulus diurnal cycle, w* becomes less valid (Nieuwstadt and Brost 1986; Sorbjan 1997). Therefore, as a first step, I take advantage of the near-equilibrium nature of marine boundary layers so as to establish a heuristic conceptual framework, based on which the more complicated conditions over land will be investigated in Part II. Here, three scientific questions are of particular interest: 

- 1) Why is there a positive correlation between the updrafts and cloud-base heights over the ocean? 

- 2) Why does the relationship appear linear? 

- 3) How sensitive is the relationship to external largescale forcing? 

While the first question has been touched upon in previous studies including our own (Golaz et al. 2001; Williams and Stanfill 2002; Stevens 2007; Zheng and Rosenfeld 2015), the other two remain unexploited. An existing theoretical idea from Williams and Stanfill (2002, hereafter WS02) stresses the role of Bowen ratio that controls both parameters. Specifically, over a dry surface with large Bowen ratio, the lifting condensation level, as a good proxy for zb, is higher. Under the same degree of solar insolation, higher Bowen ratio corresponds to stronger surface sensible heat fluxes that drive more strongly buoyant boundary layer parcels. As will be shown later, this mechanism can be important over land surface, but not so over ocean. 

Figure 1 illustrates the schematic diagram of a conceptual model (Neggers et al. 2006) used in this study for addressing these questions. This conceptual model is an inheritance from traditional bulk mixed-layer (ML) models (Lilly 1968; Betts 1973; Stevens 2006; Tennekes and Driedonks 1981). The ML (or subcloud layer) is considered as a bulk of thermodynamically nonstratified fluid that is warmed by surface fluxes and entrainment and cooled by the longwave radiation. A unique aspect of this ML model is that it allows mutual interactions between the ML and cumulus clouds that cap the ML: cumulus mass fluxes can shallow the ML while the energetics and moisture content of the ML modulate the cumulus mass fluxes and cloud fractional coverage, respectively. An important consequence of the interactions is that the base of the cumulus always finds itself adjacent to the top of the ML in an equilibrium state [see Neggers et al. (2006) for details]. The proxy between zb and ML depth h allows zb to be linked with the other properties of the ML (e.g., energetics), as will be shown in the next section. 

In the next section, I will derive an analytical relationship between the w* and zb. Based on the derived simple formula, we can gain a preliminary understanding of the first two scientific questions. Then I examine the ML radiative cooling rate, a parameter that is central for understanding this relationship, by analytically exploring its dependence on internal parameters of the ML system and on external forcing. Finally, I couple the formula of radiative cooling with the shallow-cumulus-topped ML model (Neggers et al. 2006) to address the second and third scientific questions. Finally, the ‘‘Bowen ratio argument’’ from WS02 is revisited, followed by conclusions in the end. 

## 2. The theoretical framework 

The Deardorff convective velocity scale (Deardorff 1970) is defined as 

2541 

AUGUST 2019 

Z H E N G 


![Figure on page 3](https://youtongzheng.github.io/files/papers/md/P10_2019_Zheng_JAS/p3-03.png)


FIG. 1. A cartoon illustrating physical processes to be considered in the analytic mixedlayer model. 


<!-- Start of picture text -->
gh<br>w* 5 [w 0 u 0 y ] s , (1)<br>�uy �1/3<br><!-- End of picture text -->

cooling (Bretherton 1993; Nuijens and Stevens 2012; Schalkwijk et al. 2013). Integrating both sides from the surface to the ML top gives 

where g is the acceleration of gravity, h is the ML height, <u>uy is the</u> ML mean virtual potential temperature, and [w<sup>0</sup> u<sup>0</sup> y<sup>]</sup> s<sup>istheverticalkineticheatfluxnearthesurface.</sup> As discussed in the introduction, in an equilibrium shallow-cumulus-topped ML, it is tenable to use the h as a proxy for zb (Betts 1973). The dependence of w* on zb (Betts 1973). The dependence of w* onb (Betts 1973). The dependence of w* on (Betts 1973). The dependence of w* onBetts 1973). The dependence of w* on). The dependence of w* on w* on on the h could be expanded by the chain rule: h could be expanded by the chain rule: could be expanded by the chain rule: 


<!-- Start of picture text -->
[w 0 u 0 y ] h 2 [w 0 u 0 y ] s 5 2h Q  d rad , (4)<br><!-- End of picture text -->


![Figure on page 3](https://youtongzheng.github.io/files/papers/md/P10_2019_Zheng_JAS/p3-09.png)


<!-- Start of picture text -->
discussed in the introduction, in an equilibrium where the Q d rad represents the vertically averaged Qrad,<br>shallow-cumulus-topped ML, it is tenable to use the h and for clarity we use the Q instead through the rest of<br>as a proxy for zb (Betts 1973). The dependence of w* on zb (Betts 1973). The dependence of w* onb (Betts 1973). The dependence of w* on (Betts 1973). The dependence of w* onBetts 1973). The dependence of w* on). The dependence of w* on w* on on the manuscript. The [w 0 u 0 y ] h is typically a certain fraction,<br>the h could be expanded by the chain rule: h could be expanded by the chain rule: could be expanded by the chain rule: a, of [w 0 u 0 y ] s (Ball 1960; Betts 1973; Stevens 2007). Ex-<br>periments and large-eddy simulations show that a 5<br>dw* ›w* ›w* ›[w 0 u 0 y ] s ›w* ›uy 20.2 is a common reference. With [w 0 u 0 y ] h 5 a[w 0 u 0 y ] s ,<br>dh 5 ›h 1 ›[w 0 u 0 y ] s ›h 1 ›uy ›h . (2) Eq. (4) becomes<br><!-- End of picture text -->


<!-- Start of picture text -->
Q<br>[w 0 u 0 y ] s 5 1 2 a h . (5)<br><!-- End of picture text -->

Here we focus on the first two terms on the right-hand side because the third term is at least one magnitude smaller than the other two (see appendix A for detail derivation). The first term on the right-hand side represents the direct dependence of updrafts on the h (lh). According to Eq. (1), everything else equal, the equilibrium updrafts are stronger in a deeper ML. Physically speaking, if we consider a well-mixed state as an equilibrium state maintained by the exchanges between the turbulent kinetic energy and mean flow potential energy, a deeper ML contains a greater amount of air mass, which requires greater turbulence energy to maintain a well-mixed state. 

Equation (5) indicates that given fixed entrainment efficiency and Q, a deeper ML is associated with stronger surface buoyancy fluxes. This makes physical sense because a deeper ML undergoes stronger radiative cooling, which requires stronger surface buoyancy fluxes to balance it. 

Combining Eq. (5) with Eq. (1), we obtain the lh and lSBF: 


<!-- Start of picture text -->
lh 5 lSBF 5 1 g Q h 21/3 . (6)<br>3 �uy 1 2 a�1/3<br><!-- End of picture text -->

The second term represents the dependence of updrafts on the h through the feedback <u>of the surface</u> buoyancy fluxes lSBF. To determine the ›[w<sup>0</sup> u<sup>0</sup> y<sup>]</sup> s<sup>/›h, we</sup> use the budget equation of uy for a steady-state ML (duy/dt 5 0): 

It is interesting that these two terms are identical. More importantly, there is a dependence of lh and lSBF on h, suggesting that the response of w* to h is not strictly linear. Figure 2 shows the variations of dw*/dh and its components with the h for given values of a 5 20.2 and Q 5 2Kday<sup>21</sup> . A considerable degree of sublinearity is noticed when the h is low. As h increases, dw*/dh drops by a decreasing degree. Within a reasonable range of h (300–1000m) for typical maritime cumulus clouds, dw*/dh varies rather little (0.6–0.9ms<sup>21</sup> km<sup>21</sup> ). Such a limited variation of dw*/dh allows the relationship to appear linear. 


<!-- Start of picture text -->
›w 0 u 0 y 5 2Qrad , (3)<br>›z<br><!-- End of picture text -->

where Qrad is the radiative cooling rate (positive for cooling). Here, we assume that the convergence of buoyancy fluxes, to a zero order, balance the radiative 

2542 

VOLUME 76 

J O U R N A L O F T H E A T M O S P H E R I C S C I E N C E S 


![Figure on page 4](https://youtongzheng.github.io/files/papers/md/P10_2019_Zheng_JAS/p4-03.png)


FIG. 2. Variations of the dw*/dh (ltot) and its components (lh and lSBF) with the mixed-layer height h. The lu is ignored in ltot because of its smaller magnitude. The shaded region marked the normal range of h for typical maritime boundary layers. 

To fully understand the linearity, a critical question has to be asked: Is it tenable to consider Q and a as given? Figure 3 shows dw*/dh as a function of h for different values of Q and a. Both parameters influence dw*/dh. At a given h, a higher Q corresponds to stronger updrafts because a stronger cooling requires stronger surface buoyancy fluxes to balance it. If the entrainment efficiency is higher (smaller a), less surface buoyancy fluxes 

are required because the enhanced entrainment warming counteracts a certain fraction of radiative cooling. 

In the remainder of this manuscript, we focus on Q and its role in influencing the linearity. We choose Q over a for the following three reasons. First, as suggested by Fig. 3, dw*/dh is markedly more sensitive to Q than to a under the same degree of perturbation (650%). Second, compared with a that proves resistant to analytical treatment, Q could be understood via basic radiative transfer equations. Third, while the analytical exploration of the radiative cooling for Earth’s atmosphere as a whole is common (Doherty and Newell 1984; Weaver and Ramanathan 1995; Takahashi 2009; Robinson and Catling 2012; Beucler and Cronin 2016; Cronin and Jansen 2016), studies of this kind with a focus on the lower atmosphere (or ML) remain scant. Very often, an empirical value (e.g., 2 K day<sup>21</sup> ) of Q is specified in ML models (Neggers et al. 2006; Stevens 2006, 2007) and LES (Nuijens and Stevens 2012; Sakradzija and Hohenegger 2017). The physical reasons for fixing Q and for selecting this specific value of 2 K day<sup>21</sup> , however, are lacking in direct evidence. By arbitrarily specifying a wide range of Q, a recent study stresses the significant role of Q in modulating the dynamics of ML (Naumann et al. 2017). However, as a feedback, how Q responds to changes in internal (e.g., h and moisture loading) and external (e.g., free-tropospheric moisture) parameters of the ML system is certainly important. In the next section, I will use analytic radiative transfer formulas to understand the mechanism of ML radiative cooling rate, which will be used, in combination with an ML model, to quantify the sensitivity of Q to changes in internal and external parameters. 


![Figure on page 4](https://youtongzheng.github.io/files/papers/md/P10_2019_Zheng_JAS/p4-08.png)


FIG. 3. Variations of lh (or equally lSBF) with the mixed-layer height h for different values of (a) Q and (b) a. 

2543 

AUGUST 2019 

Z H E N G 


![Figure on page 5](https://youtongzheng.github.io/files/papers/md/P10_2019_Zheng_JAS/p5-03.png)


FIG. 4. Vertical profiles of (a) temperature and water vapor mixing ratio in (b) linear and (c) log scales. The lines and the open circles stand for the fitted profile and the aircraft measurements during the BOMEX field experiment, respectively. The two dashed gray lines mark the altitudes of 800 hPa and the ML top. 

## 3. Analytic understanding of the mixed-layer radiative cooling 

The main objective in this section is to establish an intuition-based understanding of the ML radiative cooling rate. This is the reason why, instead of relying on full-radiation code, we use analytic formulas that are heuristic and analytically more tractable. It is particularly necessary for the longwave radiative cooling, to understand which is more nontrivial than its shortwave counterpart. The analytic calculations will be validated against those from full-radiation code. 

## a. Temperature and moisture profile 

A typical atmospheric sounding associated with shallow cumulus clouds is characterized by a wellmixed subcloud layer, a shallow transition layer near the cloud base, a conditionally unstable cloudy layer topped by an inversion layer, and a free-atmosphere (FA) layer. An accurate specification of this structure complicates the algebra, which defeats the heuristic purpose. Our strategy is to prescribe atmospheric profiles that are simple enough for heuristic understanding without losing an authentic representation of the real atmosphere. Figure 4 shows an example of the specified temperature and water vapor mixing ratio profiles for a shallow cumulus case during the Barbados Oceanographic and Meteorological Experiment (BOMEX) field campaign (Holland and Rasmusson 1973; Siebesma et al. 2003). The open circles mark the aircraft measurements. We fit the profiles by considering the atmosphere as a two-layer structure: a wellmixed subcloud layer with constant water vapor mixing 

ratio and potential temperature and an FA with the mixing ratio and temperature distributed in power-law form: 


![Figure on page 5](https://youtongzheng.github.io/files/papers/md/P10_2019_Zheng_JAS/p5-10.png)


<!-- Start of picture text -->
8>>>>> p , for p . ph<br>�ps�Rd/cp<br>T(p) 5 Ts 3 <>>>>> ph p , for p # ph , (7a)<br>: �ps �Rd/cp �ph�RdG/g<br>8> rML , for p . ph<br>r(p) 5 <> (rML 1 Dr) p , for p # ph , (7b)<br>: �ph�n<br><!-- End of picture text -->

where T, r, and p are temperature, water vapor mixing ratio, and pressure, respectively, subscripts s and h represent the properties at the surface and the ML top, respectively; G 5 6.5 K km<sup>21</sup> is the lapse rate of the FA potential temperature; and n stands for the rate with which the FA moisture decreases with the altitude. The temperature first decreases with height adiabatically and then in power law in the FA. Here we ignore the temperature inversion, which may lead to a slight underestimation of the FA temperature, as is shown in the Fig. 4a. Given that the temperature profile is much less influential in thermal radiative cooling than the water vapor (Mapes and Zuidema 1996), this simplification is tenable. 

The water vapor mixing ratio profile is specified in a similar way, but we account for a moist inversion Dr at the top of the ML. This is necessary because the longwave radiative cooling rate is most sensitive to the vertical gradient of thermal transmission that is largely 

2544 

VOLUME 76 

J O U R N A L O F T H E A T M O S P H E R I C S C I E N C E S 

controlled by moisture loading. The value of Dr is parameterized by an empirical relationship: 


<!-- Start of picture text -->
Dr 5 Cr 3 [rML 2 r(p 5 800 hPa)], (8)<br><!-- End of picture text -->

where the Cr is the coefficient representing the efficiency of transporting free-tropospheric air downward through the cloud layer to the ML top. We use the empirical value of 0.1 determined by Neggers et al. (2006). This parameterization allows the n to be uniquely determined if the ph, rML, and r at 800 hPa (r800) are given. 

The simplified two-layer structure of r does not account for the cloud layer that lies between the ML and FA. This may cause an underestimation of r for the atmosphere just overlying the ML top (as visible in Figs. 4b and 4c). The radiative consequence of this simplification will be discussed in section 4b in which Q of the idealized cases will be compared with the realworld cases. Moreover, for simplicity, we do not consider the clouds themselves as effective emitters because the cloud amount of shallow cumulus (,30%) is not adequately large for markedly influencing the ML radiative budget as far as the domain-integrated radiative cooling is concerned. In principle, the cloud layer, on one hand, warms the ML by greenhouse effects, and, on the other hand, cools the ML by blocking the incoming solar radiation. As a result, the combined effect is at most moderate because of the counteraction. 

## b. Radiative transfer theory 

We consider a plane-parallel atmosphere with water vapor as the only absorber and emitter. A gray atmosphere is assumed so that there is no dependence of thermal absorption on wavelength. We use the average water vapor absorption coefficient kLW 5 0.1m<sup>2</sup> kg<sup>21</sup> (Beucler and Cronin 2016). The profile of optical thickness t could be described by 


<!-- Start of picture text -->
dp<br>t(p) 5 D K(p ) (9)<br>ðp0 g ,<br><!-- End of picture text -->

where D 5 5/3 is the diffusivity factor that accounts for the hemisphere-integrated radiances, and K( p) is the absorption coefficient for the atmosphere. Since the water vapor is the only absorber, K(p) 5 kLWr(p). Following Beucler and Cronin (2016), we multiply the K( p) by p/ps to account for the pressure broadening of water vapor. 

The ML longwave radiative fluxes divergence DFLW could be written as 


<!-- Start of picture text -->
DFLW 5 F[(th) 2 FY(th) 2 [F[(ts) 2 FY(ts)], (10)<br><!-- End of picture text -->

where the F[ and FY represent the upward and downward radiative fluxes, respectively. To calculate the radiative fluxes, we start with the two-stream Schwarzschild equations: 


<!-- Start of picture text -->
dF[<br>dt 5 F[ 2 sT 4 , (11a)<br><!-- End of picture text -->


<!-- Start of picture text -->
dFY<br>dt 5 2(FY 2 sT 4), (11b)<br><!-- End of picture text -->

in which the s is the Boltzmann constant. With the boundary condition of F[(t 5 ts) 5 sT<sup>4</sup> , we integrate the Eq. (11a) from t<sup>0</sup> 5 t to t<sup>0</sup> 5 ts and obtain the F[ profile. Likewise, the downward radiative fluxes profile could be obtained by integrating the Eq. (11b) from t<sup>0</sup> 5 0 to t<sup>0</sup> 5 t with the boundary condition of FY(t 5 0) 5 0. The readers can refer to Robinson and Catling (2012) for detailed derivation. With the derived profiles of F[ and FY, DFLW scaled by sTs<sup>4is expressed as</sup> 


![Figure on page 6](https://youtongzheng.github.io/files/papers/md/P10_2019_Zheng_JAS/p6-17.png)


<!-- Start of picture text -->
DFLW 5<br>dt 0 BML(t 0 )e 2(ts2t0) 2 [1 2 e 2(ts2th) ]<br>sTs 4 ðttsh<br>1<br>dt 0 BML(t 0 )e 2(t02th) (1 2 e 2th )<br>ðttsh<br>2<br>dt 0 BFA(t 0 )e 2(th2t0) [1 2 e 2(ts2th) ]<br>ðt0h<br>1 dt 0 BML(t 0 )e 2t0 , (12)<br>ðttsh<br><!-- End of picture text -->

where the B(t) 5 sT(t)<sup>4</sup> /sTs<sup>4</sup> and the subscripts ‘‘FA’’ and ‘‘ML’’ represent the free atmosphere and mixed layer, respectively. See appendix B for detailed derivation of Eq. (12). The physical meanings of the three terms on the right-hand side in sequence are 

1) exchange of radiative energy with the surface, 2) exchange of radiative energy with FA, and 

3) cooling to space. 

The first term and second term warms and cools the ML, respectively, because of the warmer-and-moister surface and colder-and-drier FA. This counteracting effect leaves the ‘‘cooling to space’’ term the dominant factor regulating the cooling rate, which is commonly called the cooling-to-space approximation (Mapes and Zuidema 1996; Petty 2006). This approximation, if tenable, can help simplify the equation, allowing us to understand the longwave radiative cooling process in a more intuitive way. We will further test this idea in the 

2545 

AUGUST 2019 

Z H E N G 


![Figure on page 7](https://youtongzheng.github.io/files/papers/md/P10_2019_Zheng_JAS/p7-03.png)


FIG. 5. Vertical profiles of specified (a) temperature, (b) water vapor mixing ratio, and (c) thermal optical thickness. The gray dashed line marks the ML height h. 

next section under reasonable thermodynamic settings typical of shallow cumulus regimes. 

## c. Analytical exploration 

## 1) VARIED FREE-ATMOSPHERE MOISTURE 

We use the analytic equations from section 3b to explore the sensitivity of DFLW to different thermodynamic settings of the atmosphere. An appropriate starting point is to examine the effect of FA moisture loading that has been widely regarded as the dominant factor controlling DFLW (Mapes and Zuidema 1996; Wood 2012; Stevens et al. 2017). To isolate the radiative role of FA moisture, we fix the ML mixing ratio and ML height. By varying the r800 from 1 to 9gkg<sup>21</sup> (Fig. 5b), we generate a series of atmospheric soundings spanning a spectrum of FA opaqueness (Fig. 5c). The sensitivity of the analytically computed DFLW to the FA moisture is shown in Fig. 6a in which we use the FA precipitable water to characterize the moisture burden. A considerable degree of sensitivity is noted. The ML air cools more significantly when FA is drier. Analysis of each component in Eq. (12) shows a dominant role of cooling-to-space term in controlling the cooling. A drier FA allows for a more exposure of the ML air to cold space, enhancing DFLW. The ‘‘exchange with the free atmosphere’’ term also causes cooling, the intensity of which increases with the FA moisture burden. Physically, the ML air loses more energy to FA as the FA moisture burden increases. The rate with which the cooling increases with the FA moisture is much less dramatic than the decreasing rate of the cooling-to-space term. 

To validate the analytic calculations, we use the Santa Barbara Discreet Ordinate Radiative Transfer (DISORT) Atmospheric Radiative Transfer (SBDART) model 

(Ricchiazzi et al. 1998) to calculate DFLW. The greenhouse gas loadings are set to their default values with CO2 concentration of 380 ppv. There are 65 vertical levels with grid intervals of 50 m in the lowest 1800 m, 500 m between 1800 and 15 000 m, and 3000 m for altitudes greater than 15 000 m. 


![Figure on page 7](https://youtongzheng.github.io/files/papers/md/P10_2019_Zheng_JAS/p7-11.png)


FIG. 6. Variations of (a) DFLW and (b) its components with the freeatmospheric precipitable water. 

2546 

VOLUME 76 

J O U R N A L O F T H E A T M O S P H E R I C S C I E N C E S 


![Figure on page 8](https://youtongzheng.github.io/files/papers/md/P10_2019_Zheng_JAS/p8-03.png)


FIG. 7. DFLW calculated analytically and by the SBDART fullradiation code as a function of the free-tropospheric precipitable water. 

Comparison between the analytic solutions (filled circles) and the full-radiation calculations (plus signs) shows qualitatively consistent but quantitatively distinct results (Fig. 7). The analytic calculation significantly overestimates DFLW when the FA is dry. Such an overestimation is largely due to the fact that the gray-atmosphere assumption becomes increasingly less valid as the FA moisture drops. When the FA water vapor loading is low, ignoring the wavelength dependence (e.g., strongly absorbing water vapor bands) leads to an extremely transparent FA. Such a behavior is not realistic because in the real atmosphere the existence of the strong-absorption band of water vapor, along with the greenhouse gases, buffers the dryness-induced transparency. To examine this idea, we, by following Beucler and Cronin (2016), consider an atmosphere with two absorption bands of water vapor: a strong-absorption band (kLW 5 1m<sup>2</sup> kg<sup>21</sup> )andaweak-absorptionband(kLW 5 0.02m<sup>2</sup> kg<sup>21</sup> ). Assuming that the two bands occupy half of the water 

vapor absorption spectrum, the total DFLW is simply an average of DFLW for the two bands. Compared with the single-band calculation, the two-band calculation (open circles in Fig. 7) shows a result more consistent with the fullradiation computation despite a systematic overestimation of DFLW by ;10Wm<sup>22</sup> . Such an overestimation may arise from the warming effects of greenhouse gases that are not accounted for in the analytic equations. The strongabsorption band prevents the ML from cooling too dramatically as the FA dries. This allows for a relatively short variation of QLW (2–3.5Kday<sup>21</sup> ) across the wide spectrum of FA moisture burden. As will be shown later, the dynamical impacts of the FA moisture on the entrainment process further limit the variation of QLW. 

## 2) VARIED ML MOISTURE AND DEPTH 

In addition to FA moisture that is considered as an external variable of an ML system, the internal parameters such as rML and h should also influence QLW. These two parameters typically covary. For example, an increase in SST, via enhancing the entrainment rate, can both deepen and desiccate the ML (Bretherton and Wyant 1997). When an ML is topped by cumulus clouds, the proxy between h and LCL, as an emergent constraint, requires h to decrease with increase in rML (Betts 1976; Albrecht et al. 1979; Schalkwijk et al. 2013). Therefore, a prototype question that is helpful for understanding real-world cumulus-topped MLs is, How is QLW regulated by the covarying rML and h? To that end, we vary rML and h using the analytic formula of LCL as a function of humidity (Romps 2017) while maintaining other parameters (including uML 5 298 K and r800 5 5 g kg<sup>21</sup> ) unchanged (Fig. 8a). By so doing, two sources of complexity emerge. First, the ML precipitable water 


![Figure on page 8](https://youtongzheng.github.io/files/papers/md/P10_2019_Zheng_JAS/p8-09.png)


FIG. 8. Vertical profiles of specified (a) temperature, (b) water vapor mixing ratio, and (c) thermal optical thickness. The dashed lines mark the ML top height h. 

2547 

AUGUST 2019 

Z H E N G 


![Figure on page 9](https://youtongzheng.github.io/files/papers/md/P10_2019_Zheng_JAS/p9-03.png)


FIG. 9. Variations of h (black), ML precipitable water (red), FA precipitable water (blue), and total precipitable water (green) as a function of rML. 

(or the opaqueness of the ML) decreases markedly with an increase in rML because the ML becomes shallower (Fig. 9). The total precipitable water of the atmosphere, however, remains nearly invariant (Fig. 9). This invariance allows the FA precipitable water to increases with rML (Fig. 9). This means that despite r800 is held constant, the FA moisture loading still changes. Second, since h varies, the variations of DFLW and QLW can no longer be considered simultaneously because of their dependence on h via QLW 5 DFLW/cprh. 

Figure 10a shows that as rML increases, DFLW and QLW decreases and increases, respectively. It is nontrivial to explain these relationships with the full version of Eq. (12). A simplification is needed. By examining the contributions of the three components, we found that the cooling-to-space approximation is a good proxy for the net radiative cooling. The exchanges of heat with the surface and with the FA warm and cool the ML air, respectively, by a comparable degree. Such a cancellation renders the cooling-tospace term dominant in determining DFLW and QLW. To examine the universality of the cooling-to-space approximation, we systematically compare the cooling-tospace components DFLW<sup>CTSand QCTS</sup> LW<sup>with the full-equation</sup> results for all the cases (Fig. 11). The agreements are excellent. 

Having confirmed the validity of the cooling-to-space approximation, we further simplify Eq. (12): 


<!-- Start of picture text -->
DFLW ’ DFLW CTS<br>sTs 4 sTs 4<br>5 dt 0 B(t 0 )e 2t0 ’ DtML(rML, h)B(dtML)e 2^ tML ,<br>ðttsh<br>(13)<br><!-- End of picture text -->


![Figure on page 9](https://youtongzheng.github.io/files/papers/md/P10_2019_Zheng_JAS/p9-09.png)


FIG. 10. (a) DFLW (black) and QLW (gray) calculated by two-band analytic formulas and full-radiation code as a function of ML water vapor mixing ratio rML. (b) The components of two-band analytic computations of DFLW as a function of rML. 

where the DtML 5 ts 2 th, and tdML represents the vertically averaged optical depth in the ML. Physically, the DtML and e<sup>2^</sup> tML represent the emitter amount in the ML and the exposure of the ML air to space, respectively. Either greater emitter amount or greater exposure to the space causes stronger radiative cooling. With this simplified framework, it becomes straightforward to understand why DFLW decreases with rML. By increasing the rML, the ML precipitable water and DtML decrease (Fig. 8c). Since the ts remains nearly invariant (Fig. 8c), tdML increases. Decreased DtML and increased tdML correspond to less emitter amount and less exposure to space, leading to lower DFLW. 

Such a simple formula could also be used to understand QLW. The QLW is of more interest here because it directly determines the slope of the relationship between the updrafts and h (Fig. 2). The approximate expression for QLW could be derived by dividing both sides of the Eq. (13) by cprh: 

2548 

VOLUME 76 

J O U R N A L O F T H E A T M O S P H E R I C S C I E N C E S 


![Figure on page 10](https://youtongzheng.github.io/files/papers/md/P10_2019_Zheng_JAS/p10-03.png)


FIG. 11. Comparisons between the cooling-to-space component of analytic (a) DFLW and (b) QLW and those from the full equation. The RMSE stands for the root-mean-square error. 


<!-- Start of picture text -->
Q CTS LW 5 DtML(rML, h) B (tdML)e 2^ tML<br>sTs 4 cprh<br>1<br>5 cpr d tML(rML)B( t d ML)e 2^ tML . (14)<br><!-- End of picture text -->

The emitter amount term on the right-hand side of Eq. (14) now becomes independent of h. This means that increase in rML will increase the emitter amount per unit air mass, increasing QLW. Both the full-radiation and two-band analytic calculation shows that the degree with which QLW increases with the emitter mount outweighs the decrease of QLW with the decrease in the radiative exposure, leading to a net increase in QLW with the rML. 

## 3) A SIMPLE ANALYTIC EXPRESSION FOR ML RADIATIVE COOLING RATE 

The validity of the analytic two-band radiative transfer formulas and the cooling-to-space approximation allow us to develop a simple formula that parameterizes the ML radiative cooling rate. We compare the analytic Q<sup>CTS</sup> LW<sup>withtheSBDART-computedQLWinFig.12a.</sup> They correlate with each other very well despite a systematic overestimation of 1.56 6 0.33 K day<sup>21</sup> for Q<sup>CTS</sup> LW primarily due to neglecting the warming effect of the greenhouse gases. We simply subtract the analytic Q<sup>CTS</sup> LW by 1.56 K to roughly account for this effect. 

To gain a full description of Q, the shortwave component QSW is needed. We employ the parameterization of Mapes and Zuidema (1996): QSW 5 2(1/p)QLW. To 

validate the parameterized QSW, we run the SBDART code in a solar zenith angle of arccos(p/4) rad, which is the equatorial equinox value. The simulated shortwave fluxes are multiplied by 4/p<sup>2</sup> (Beucler and Cronin 2016) to account for the diurnal cycle and the zenith angle. The parameterized QSW is correlated well with the SBDART calculation (Fig. 12b). With QLW and QSW, the net radiative cooling could be expressed simply as 


<!-- Start of picture text -->
1 Q CTS LW (k LW 5 0:02) 1 QCTS LW (k LW 5 1)<br>Q 5 1 2<br>� p� " 2<br>2 1:56 . (15)<br>#<br><!-- End of picture text -->

Validation of the Q calculated by Eq. (15) against the full-radiation calculation shows an excellent agreement (Fig. 12c). 

## 4. Mixed-layer model coupled with radiation 

The atmospheric sounding is continuously shaped by vertical replacement of air parcels at different levels. In a typical ML, changes in the moisture of the overlying FA air modify the buoyancy jump at the top of the ML, influencing the entrainment process and the consequent changes in the moisture and mass budget of the ML. To account for this dynamic process, we use the bulk model for shallow-cumulus-topped ML developed by 

2549 

AUGUST 2019 

Z H E N G 


![Figure on page 11](https://youtongzheng.github.io/files/papers/md/P10_2019_Zheng_JAS/p11-03.png)


FIG. 12. Comparisons between the (a) cooling-to-space component of QLW and the SBDART QLW, (b) parameterized QSW and the SBDART QSW, and (c) parameterized Q and SBDART Q. 

Neggers et al. (2006) and couple it with the above-derived analytic formula for Q. Here, we give a brief description of the ML model. The model has three prognostic equations for h, rML, and uML, constrained by conservations of mass, moisture, and enthalpy, respectively: 


<!-- Start of picture text -->
›h<br>›t 5 E 1 w 2 M , (16a)<br><!-- End of picture text -->


<!-- Start of picture text -->
›rML<br>h adv , (16b)<br>›t 5 FLH 1 EDr 1 F r<br><!-- End of picture text -->


<!-- Start of picture text -->
›uML<br>h 5 FSH 1 EDu 2 hQ 1 Fadv u , (16c)<br>›t<br><!-- End of picture text -->

where the E, w, and M are the entrainment flux, largescale vertical velocity, and the mass fluxes of cumulus convection. The Fadv<sup>uandF</sup> adv<sup>rtermsarehorizontalad-</sup> vection of uML and rML, respectively. The FSH and FLH terms are the surface fluxes of sensible heat and water vapor mixing ratio, respectively. They are parameterized by 


<!-- Start of picture text -->
FSH 5 0:0012V(us 2 uML), (17a)<br><!-- End of picture text -->


<!-- Start of picture text -->
FLH 5 aLH0:0012V(rs 2 rML), (17b)<br><!-- End of picture text -->

in which the V is the surface wind speed and 0.0012 is the typical value of bulk transfer coefficient for the ocean surface (Garratt 1977; Stull 2012). Following Hansen and Back (2015), I insert an evaporative conductance parameter aLH in Eq. (17b) to alter the surface Bowen ratio. The value of aLH is initially set to 1. 

The entrainment velocity E is parameterized by buoyancy fluxes at the ML top divided by the vertical jump of uy: 


<!-- Start of picture text -->
E 5  2 [w 0 u 0 y ] h 5 a[w 0 u 0 y ] s . (18)<br>Duy Duy<br><!-- End of picture text -->

Equation (18) suggests that the FA moisture, via its effect the Duy, can modulate the entrainment rate. The value of Duy is dependent on Dr and Du by Duy 5 Du 1 0:61(rMLDu 1 uDr 1 DuDr) (Stull 2012). A drier FA is associated with a more negative Dr, a smaller Duy, and stronger entrainment. 

The cumulus mass fluxes are parameterized by 


<!-- Start of picture text -->
M ’ a c w*, (19)<br><!-- End of picture text -->

where the a<sup>c</sup> is the cloud fraction of the active growing cloud elements, commonly known as cloud-core area fraction. The a<sup>c</sup> is parameterized by 


<!-- Start of picture text -->
rML 2 rh sat<br>a c 5 0:5 1 0:36 arctan 1:55 , (20)<br>� s r h �<br><!-- End of picture text -->

where rh<sup>sat</sup> and s<sup>r</sup> h<sup>represent the saturation mixing ratio</sup> and the r variance at h, respectively. In parentheses (rML 2 rh<sup>sat)/sr</sup> h<sup>standsforthemoisturedeficitnormal-</sup> ized by the moisture variance. A zero moisture deficit means a half-cloudy boundary layer (a<sup>c</sup> 5 0:5) in which the cloud-production updrafts are balanced by the cloud-suppression downdrafts for maintaining mass balance. For shallow cumulus, the value of a<sup>c</sup> is typically several percent (Stevens 2006). The s<sup>r</sup> h<sup>isex-</sup> pressed as 


<!-- Start of picture text -->
[w 0 r 0 ]s Duyr<br>(s r h )2 5  2 (21)<br>w * Duyz h ,<br><!-- End of picture text -->

2550 

VOLUME 76 

J O U R N A L O F T H E A T M O S P H E R I C S C I E N C E S 

TABLE 1. Parameters of the BOMEX case used for solving the ML model. 

|V(m s<sup>21</sup>)|SST (K)|D(s<sup>21</sup>)|r800(g kg<sup>21</sup>)|u800(K)|ps(hPa)|F<sup>r</sup><br>adv <sup>(g kg21 day21)</sup>|F<sup>u</sup><br>adv <sup>(K day21)</sup>|
|---|---|---|---|---|---|---|---|
|8.75|300.4|4.3310<sup>26</sup>|4.0|308|1015|21.2|0|


where Duyz is the depth of the transition layer at the h and is assumed as 100 m for simplicity. 

## a. Case study 

We start with a case study to gain a preliminary understanding of how the radiative cooling is interacted with other components of the coupled system. The selected case is a shallow cumulus case during BOMEX. The parameters of boundary forcing for this case are shown in Table 1. The values are identical to those used in Neggers et al. (2006) but the major difference is that unlike specifying a constant Q of 2 K day<sup>21</sup> , we relax Q, via Eq. (15), as a function of the internal parameters of this coupled model. 

Figure 13 shows the temporal evolution of system parameters of the model. An equilibrium state is 

achieved around 3 days after the initial time. The equilibrium values of the Q-sensitive parameters are ;600 m for h and ;16 g kg<sup>21</sup> for rML, which are in good agreements with the LES results (Siebesma et al. 2003). The equilibrium value of Q is 2.2 K day<sup>21</sup> , which is very close to the 2 K day<sup>21</sup> used in Neggers et al. (2006). 

## 1) PERTURBING FREE-TROPOSPHERIC MOISTURE 

We perturb r800 by 62 g kg<sup>21</sup> at 120 h when the model has reached an equilibrium state (Fig. 13). The objective is to examine how the Q responds to the FA moisture when the entrainment feedbacks are accounted for. With a drier FA, Q increases immediately because of the greater exposure of ML air to the space. Such a response is transitional. Under a drier FA, the entrainment becomes stronger because of the reduced Duy. Physically, 


![Figure on page 12](https://youtongzheng.github.io/files/papers/md/P10_2019_Zheng_JAS/p12-12.png)


FIG. 13. Temporal variations of various parameters in the simulation of the BOMEX case. The blue and red dashed lines represent the simulated results with r800 being perturbed by 22 and 2 g kg<sup>21</sup> , respectively, at 120 h. 

2551 

AUGUST 2019 

Z H E N G 


![Figure on page 13](https://youtongzheng.github.io/files/papers/md/P10_2019_Zheng_JAS/p13-03.png)


FIG. 14. Cartoon illustrating the resilience of ML radiative cooling to FA moisture. The orange spiral arrows and red arrows represent the radiative fluxes and the entrainment, respectively. 

drier air parcels are heavier and thus are more likely to be entrained into the ML. The suddenly enhanced entrainment deepens the ML significantly within a couple of hours. As a negative feedback, when the ML becomes deeper, the absolute temperature at h becomes lower, leading to higher relative humidity at h and higher a<sup>c</sup> (Ek and Mahrt 1994). Increasing the value of a<sup>c</sup> enhances M to mitigate the rapid growth of the ML. Meanwhile, the entrainment desiccates the ML. This, on one hand, reduces E by enhancing the buoyancy jump (increase Duv), and, on the other, reduces M by suppressing the cumulus formation (reduce a<sup>c</sup> ). Finally, the entrainment will balance the combined effect of cumulus mass fluxes and large-scale subsidence, allowing the system to reach a new equilibrium with a drier ML. As was discussed in section 3, a drier ML causes a decrease in Q, which offsets the originally increased Q. Consequently, Q is close to the original value with only ;0.1 K day<sup>21</sup> difference. Moistening the FA shows similar processes with an opposite direction. 

The mechanism of how Q responds to the perturbation in FA moisture is illustrated in Fig. 14. Desiccating the FA, on one hand, enhances Q via increasing the exposure of ML air to space, and, on the other, weakens Q via enhancing the entrainment drying and decreasing the emitter amount in the ML. At the beginning, the exposure-enhanced radiative effect dominates (middle). Then the ventilation process gradually desiccates the ML, offsetting the initially enhanced Q (right). Eventually, Q responds insensitively to the perturbation of FA moisture. In a nutshell, the entrainment feedback adapts the ML system to maintain a relatively invariant 

moisture gradient between the ML and the FA, limiting the Q variance. 

## 2) PERTURBING SST 

Perturbing the SST by 61 K shows that Q is more sensitive to the SST than the FA moisture (Fig. 15). The system responds to the varied SST in a same way as the idealized cases of varying rML discussed in section 3. Increasing the SST enhances the entrainment by increasing the surface buoyancy fluxes and reducing the equilibrium Duy. This leads to a deeper and drier ML. A drier ML undergoes less radiative cooling because of less emitted amount. However, as the ML deepens, the ML top erodes into a drier atmosphere so that the total moisture burden of the FA decreases, leading to a greater radiative exposure of the ML. This partially offsets the decreasing trend of Q. The degree of the offset, however, is not adequate to fully counteract the decrease in Q, leaving Q to decrease by ;0.3 K day<sup>21</sup> with 1-K increase in SST. 

## b. Composite analysis 

To explore the possible range of the Q for shallowcumulus-topped MLs, we conduct an ensemble of runs by varying SST from 295 to 303 K and r800 from 1 to 7 g kg<sup>21</sup> . The ML is quite insensitive to large-scale subsidence (h varies by only tens of meters as a response to a doubling of D), so we fix it for simplicity. As a reference, we also conduct a companion ensemble of runs in which Q is calculated by full-radiation code. Because running the SBDART model is more computationally expensive than the analytic calculation, Q is updated every 20 h, instead of every time step. 

2552 

VOLUME 76 

J O U R N A L O F T H E A T M O S P H E R I C S C I E N C E S 


![Figure on page 14](https://youtongzheng.github.io/files/papers/md/P10_2019_Zheng_JAS/p14-03.png)


FIG. 15. As in Fig. 13, but the SST is perturbed by 21 and 11 K. 

Figure 16a shows the analytic Q (shading) on a twodimensional parameter space of SST (abscissa) and r800 (ordinate). The modeled h (black contours) and E (cm s<sup>21</sup> , red contours) are superimposed on the plot. The sensitivity of Q to r800 experiences a distinct regime shift from a weak-sensitivity regime in highSST condition to strong-sensitivity regime in lowSST condition. The boundary of such a regime shift agrees well with the contours of E. As illustrated in Fig. 15, entrainment is the key process that mitigates the radiative impacts of moisture change in FA on Q. When the entrainment becomes too weak (,1cms<sup>21</sup> ) to effectively mitigate the direct radiative effect, the response of Q to the FA moisture becomes sensitive. 

The entrainment rate also regulates how Q responds to SST. As was discussed, decrease in SST strengthens Q via moistening the ML, which is manifest in the large portion of the parameter space in Fig. 16a. Such an effect, however, tends to saturate in weak-entrainment (low SST) situations because of the bounding effect arising from the concave dependence of E ; 1/Duy. As a result, the Planck function starts to dominate the 

variation of Q. Additional reduction in SST reduces the Planck function, weakening Q. 

The above-described results of Q as a function of SST and FT moisture are consistent with those from simulations in which Q is computed from full-radiation code (Fig. 16b). This further confirms the usage of using Eq. (15) as a simple conceptual framework to understand the radiative cooling process. 

Figure 16b shows a range of Q from 1 to 4.5Kday<sup>21</sup> . Not all these values are realistic for shallow-cumulustopped MLs. For example, under a given FA potential temperature, low-SST is associated with a strong temperature inversion that traps a great amount of moisture within the ML. This allows for the formation of layered stratocumulus (Sc) clouds (Wood and Bretherton 2006). The extensive Sc layer will, on one hand, undergo substantially stronger radiative cooling at cloud tops (Wood 2012; Zheng et al. 2016), and, on the other hand, generate stronger turbulent eddies to entrain more FA air to prevent the ML from becoming unrealistically shallow (,300m). Neither of the two processes (cloud-generated radiative cooling and turbulence) is accounted for in our ML model. In addition, at the high-SST extreme with a 

2553 

AUGUST 2019 

Z H E N G 


![Figure on page 15](https://youtongzheng.github.io/files/papers/md/P10_2019_Zheng_JAS/p15-03.png)


FIG. 16. The radiative cooling rate Q as a function of SST and the FA moisture. The Q is calculated by (a) Eq. (15) and (b) SBDART radiative transfer model. The black and red contours represent the modeled ML height h (m) and entrainment rate E (cm s<sup>21</sup> ), respectively. 

weak temperature inversion, clouds could develop considerably in the vertical to form deep convective clouds (DCCs). The rigorously growing DCCs will extract a considerable amount of air mass out of the subcloud ML to prevent it from growing unrealistically deep (.1000m). Apparently, the cloud cover parameterization in the shallow cumulus bulk model [Eq. (20)] is not applicable to deep convection. 

The requirement to maintain a shallow cumulus regime further limits the variation of Q. Within a reasonable range of h (300–1000m) for typical shallow-cumulustopped MLs, Q 5 2.01 6 0.33Kday<sup>21</sup> , in which the two values represent the average and the standard deviation, respectively. Such a short variation of Q allows the relationship between w* and zb to appear linear according to the discussion in section 2. This analytically based idea is confirmed by the results from the ML model in Fig. 17 showing the scatterplot of w* versus h for the modeled cases. A strong degree of linearity is manifested for a common range of h. 

For comparison, the best-fit curve of the relationship between the cloud-base updrafts wb and zb from the observations in Zheng and Rosenfeld (2015) is also superimposed on Fig. 16 (red dashed line). The observations are from the Marine Atmospheric Radiation Measurement (ARM) Global Energy and Water Cycle Experiment–Cloud System Study–Pacific Cross-Section Intercomparison (GPCI) Investigation of Clouds (MAGIC) field campaign. The zb is measured by the ship-based ceilometer. The wb is volume-weighted average of positive vertical velocity measured by W-band 

Doppler radar at the cloud bases. To make sense of the comparison, it is necessary to build a bridge between wb and w*. A numerical counterpart of the radar-measured wb is the cloud-core updrafts speed, the mean of the pixel-level vertical velocity greater than a certain threshold value (Siebesma et al. 2003; van Stratum et al. 2014). LES simulations show that wb agrees well with 


![Figure on page 15](https://youtongzheng.github.io/files/papers/md/P10_2019_Zheng_JAS/p15-09.png)


FIG. 17. Plot of w* vs h for the cases simulated by the ML model. RSD stands for the residual standard deviation. The dashed red line marks the best-fit line between the observed relationship between cloud-base updrafts and zb during MAGIC in Zheng and Rosenfeld (2015). 

2554 

VOLUME 76 

J O U R N A L O F T H E A T M O S P H E R I C S C I E N C E S 

w* for shallow cumulus (van Stratum et al. 2014). In principle, wb is smaller than w* because when thermals approach the ML top (cloud bases) the updrafts are weakened by the entrainment, viscous drag, and the dilution with the environmental air. In Zheng and Rosenfeld (2015), Doppler radar samples cloudy pixels 100–200 m above the cloud bases so that the in-cloud latent heating may accelerate the rising parcels. As a result, the values of the observed wb can be comparable to w*. 

In addition to the absolute value of updrafts, the slope of the relationship is perhaps of more interest because it is conceptually related with Q. Based on the results in section 2, a greater Q causes a steeper slope of the w*–zb relation. Since the MAGIC observations show a flatter slope than that from the ML model, it is natural to hypothesize that Q for the MAGIC cases is systematically lower than the BOMEX cases. This hypothesis is physically reasonable for the following two reasons. First, because the MAGIC field campaign was located in the subtropical northeast Pacific where the sea surface is colder than the BOMEX-situated Barbados region. Based on the statistics of the 34 shallow cumulus cases selected during the MAGIC (Zheng and Rosenfeld 2015), the SST varies from 290 to 298 K, which is systematically lower than the modeled BOMEX cases whose SST ranges from 295 to 303 K. For the same relative humidity, the absolute humidity is lower over colder sea surface. With less emitter amount, Q is lower. Second, recalling the section 3a, we specified the moisture profile by assuming a power-law decrease of moisture with altitude for atmosphere above the ML top. In the real world, the existence of a cloud layer at the top of the ML buffers the dramatic decrease of moisture, thus reducing Q via decreasing the radiative exposure. To test this hypothesis, we calculate Q for MAGIC cases using radiosonde observations of the 34 cumulus cases as input for the SBDART radiative transfer model. A lower value of 1.45 6 0.22 K day<sup>21</sup> is obtained, consistent with our hypothesis. 

## 5. Revisiting the ‘‘Bowen ratio argument’’ 

A question that we can ask is how the above findings relate with WS02’s argument that Bowen ratio links the updrafts with zb. Up until now, the Bowen ratio has been virtually invariant because the evaporative conductance parameters aLH have been fixed as 1 [Eq. (17b)]. Although changes in entrainment rate alter the surface thermal and moisture gradients that perturb the instantaneous Bowen ratio, the characteristic property of the sea surface in partitioning surface energy fluxes remains unchanged. 


![Figure on page 16](https://youtongzheng.github.io/files/papers/md/P10_2019_Zheng_JAS/p16-07.png)


FIG. 18. Temporal evolutions of (a) h, (b) Qh and SBF, and (c) w* in the simulation of the BOMEX case with aLH perturbed by 60.4 at t 5 120 h. BReq is the Bowen ratio (FSH/FLH) in the equilibrium at t 5 240 h. 

To understand this question, I take the BOMEX case and perturb aLH at 120 h when the system has reached an equilibrium (Fig. 18). I run nine simulations by perturbing aLH by 20.4;0.4 with an increment of 0.1. The SST is adjusted to ensure that the total input of energy from the ocean into the atmosphere (FSH 1 FLH) remains fixed. Note that the instantaneous Bowen ratio is still free to vary after the perturbation because of the chanes in temperature and moisture gradients near surface, but the equilibrium Bowen ratio BReq) is controlled by aLH. 

Figure 18 shows that the systems reach new equilibria ;1 day after the perturbations. Initially, a decrease in aLH (increase in Bowen ratio) causes an immediate increase in w* (short dashed line in Fig. 18c). Given a fixed FSH 1 FLH, a higher Bowen ratio leads to stronger SBF (red in Fig. 18b) and updrafts (Fig. 18c), which deepen the ML (Fig. 18a). This is essentially the argument from WS02. By extracting the w* and h values a half hour after the perturbations (t 5 120.5 h) from the nine simulations and comparing them, a positive w*–h correlation with steep slope is noted (blue in Fig. 19). The system at t 5 120.5 h, however, is not an energetically balanced system because the rate of enthalpy input into the ML is much larger than the radiative energy loss rate (Fig. 18b). The energy surplus drives the ML to deepen 

2555 

AUGUST 2019 

Z H E N G 


![Figure on page 17](https://youtongzheng.github.io/files/papers/md/P10_2019_Zheng_JAS/p17-03.png)


FIG. 19. Plot of w* vs h at t 5 120.5 (blue), 124 (red), and 240 h (black) for the BOMEX case simulations with aLH perturbed by 20.4 to 10.4 with an increment of 0.1 at t 5 120 h (nine simulations). The dashed line is the fitted line of w* vs h from Fig. 17. 

further. The ML deepening, on one hand, enhances the ML radiative flux divergence and, on the other hand, weakens the initially large surface buoyancy fluxes through the entrainment warming (Fig. 18b). Eventually, the system reaches a new equilibrium with balanced energetics (the SBF is not exactly equivalent to Qh because of the contributions from entrainment and moisture advection terms). In equilibrium (t 5 240 h), the slope of the w*–h relationship is markedly flatter than those in transient phases (Fig. 19). 

The experiments reveal two prototypes of w*–h relationships: one driven by Bowen ratio (blue in Fig. 19) and one driven by conservation of energetics (black in Fig. 19). The former and latter operate at transient and equilibrium periods, respectively. Initially, the Bowen ratio mechanism (WS02) is responsible for the w*–h relationship. Then, the imbalance between the ML radiative cooling and surface fluxes warming, via entrainment feedback, drives the ML deepening and turbulence weakening of the system to reach a new equilibrium state. In the new equilibrium, the slope of the w*–h relationship (black in Fig. 19) fit well with the w*–h relationship (dashed line) from Fig. 17 in which the Bowen ratio remains virtually unchanged (aLH is fixed as 1). This suggests that the equilibrium w*–h relationship is independent of Bowen ratio. Although in these specific experiments perturbations in aLH cause variations in h and w*, changes in other influential factors such as free-tropospheric moisture and SST can also drive the 

energy-constrained covariability of h and w* so that the equilibrium w*–h relationship holds (e.g., Fig. 17). 

Observations show that the slope of the updrafts–zb relationship is steeper over land than over ocean (Zheng and Rosenfeld 2015). Because a marine boundary layer is closer to equilibrium state than that over land, the theoretical idea presented here is qualitatively consistent with the observations. 

## 6. Discussion and conclusions 

This study synthesizes radiative transfer and boundary layer theory to establish a theoretical framework for understanding the empirical linear relationship between the convective updrafts and cloud-base height for marine shallow cumulus (Zheng and Rosenfeld 2015). The answers to the three questions posed in the introduction are provided: 

- d The conservation of energetics for mixed layer (ML) requires that the divergence of radiative fluxes (cooling effect) must balance the surface buoyancy fluxes (warming effect) for maintaining an equilibrium state. As such, given a certain radiative cooling rate per unit mass Q (K day<sup>21</sup> ), a deeper ML (higher cloud base) experiences larger radiative flux divergence, which requires stronger surface buoyancy fluxes to balance it, leading to stronger updrafts. 

- d The response of updrafts to cloud-base height zb manifests linearity. The linearity arises from a limited variation of Q that, as an important regulator of the slope of the updrafts–zb relationship, is resilient to a wide range of changes in the internal and external parameters. 

- d Because of the resilience of Q, the updrafts–zb relationship is insensitive to changes in large-scale environment. The resilience of Q stems from three sources: 

- 1) As the most important absorber in the atmosphere, the water vapor remains strongly absorptive in some wavelengths (e.g., at 6.3 and .15 mm) even when the water vapor concentration is low. This prevents the vertical gradient of atmospheric transmission, the most important determinant of longwave cooling rate, from becoming too large under dry free atmosphere (Fig. 7). 

- 2) The radiative control of free-tropospheric moisture on Q is largely compensated by its effect on the local entrainment process that regulates the ML moisture budget and the subsequent radiative cooling. Specifically, a drier free atmosphere, on one hand, increases Q by increasing the exposure of the ML air to the cold space, and, on the other hand, decreases Q by entraining drier free-tropospheric air to desiccate the ML. Eventually, Q responds insensitively to the free-tropospheric moisture. 

2556 

VOLUME 76 

J O U R N A L O F T H E A T M O S P H E R I C S C I E N C E S 

- 3) Changes in SST can markedly influence the depth and moisture level of an ML, thus changing Q. However, under a certain free-atmosphere potential temperature, changes in SST considerably influence the temperature inversion capping the ML. The shallow cumulus clouds will transition to stratocumulus or deep convective clouds if the temperature inversion becomes too strong or too weak, respectively. Thus, the requirement to maintain the shallow cumulus regime further limits the Q variation. 

How the theory relates with the ‘‘Bowen ratio argument’’ by WS02, is discussed. From WS02, under the same radiative forcing of the sea surface, a larger Bowen ratio strengthens the updrafts and deepens the ML. This mechanism, however, does not require the system to be energetically balanced. By increasing the Bowen ratio in an equilibrium cumulus-topped ML model, I found that the WS02’s mechanism initially governs the updrafts–zb relationship. However, the imbalance between the ML radiative cooling and the surface warming causes a turbulent energy surplus that drives the system to evolve toward a new equilibrium state in which the updrafts–zb relationship is controlled by the conservation of energy. In a nutshell, the Bowen ratio governs the transient updrafts–zb relationship while the conservation of energetics governs the equilibrium relationship. This finding has significant implications for understanding the relationship over land where the shallow clouds never reach equilibrium states. In that circumstance, the Bowen ratio and the radiative forcing of the surface should play a much more important role. I leave the detailed theoretical analysis of the continental shallow cumulus clouds to Part II of this work. 

Acknowledgments. The study was supported by the Department of Energy (DOE) Atmospheric System Research program (DE-SC0018996). The author thanks Zhanqing Li and Daniel Rosenfeld for helpful discussions. I thank Earle Williams and two other anonymous reviewers for their constructive comments that markedly improve the manuscript. 

## APPENDIX A 

## Derivation of luy 


<!-- Start of picture text -->
1 gh 2 Q ›uy ›uy<br>luy 5 3 �1 2 a�1/3uy 24/3 ›h 5  2 h ›uy uy . (A2)<br>lh 1 g Q h 21/3 uy ›h 5  2 ›h<br>3 � uy 1 2 a � 1/3 h<br><!-- End of picture text -->

For tropical and subtropical marine MLs, h ranges from 300 to 1000 m with mean value of ;600 m. So ›h/h ; 10<sup>21</sup> . The ›uy/uy ; 10<sup>22</sup> is typically one magnitude smaller than ›h/h. As a result, luv is smaller than lh (and lSBF) by one order of magnitude. 

## APPENDIX B 

## Derivation of Eq. (12) 

Based on the derivation of Robinson and Catling (2012), the formulas for F[ and FY scaled by sTs<sup>4at the ML are</sup> 


<!-- Start of picture text -->
F[<br>5 e 2(ts2t) 1 dt 0 BML(t 0 )e 2(t02t) , (B1a)<br>sTs 4 ðtts<br><!-- End of picture text -->


<!-- Start of picture text -->
FY 5<br>dt 0 BFA(t 0 )e 2(t2t0) 1 dt 0 BML(t 0 )e 2(t2t0) .<br>sTs 4 ðt0h ðtth (B1b)<br><!-- End of picture text -->

At t 5 ts and t 5 th, substituting Eqs. (B1) into Eq. (10) yields 


<!-- Start of picture text -->
DFLW<br>5 2[1 2 e 2(ts2th) ]<br>sTs 4<br><!-- End of picture text -->


<!-- Start of picture text -->
2<br>dt 0 BFA(t 0 )e 2(th2t0) [1 2 e 2(ts2th) ]<br>ðt0h<br>1<br>dt 0 BML(t 0 )e 2(t02th) 1 dt 0 BML(t 0 )e 2(ts2t0) .<br>ðttsh ðttsh<br>(B2)<br><!-- End of picture text -->

The three terms on the right-hand side of Eq. (B2) stand for the radiative warming from the surface, radiative warming from the FA, and the emission of ML air, respectively. To obtain the ‘‘cooling to space’’ term, we add on the right-hand side two terms that are identical in absolute values but in opposite signs: Ð ttsh<sup>dt0BML(t0)e2t0</sup> and 2Ð ttsh<sup>dt0BML(t0)e2t0.Aftersomeorganizations,the</sup> latter one will be canceled, yielding the Eq. (12). 

With Eqs. (1) and (5), we obtain 


<!-- Start of picture text -->
››uwy* 5 13 �g1h 2 2 Q a�1/3uy 24/3 . (A1)<br><!-- End of picture text -->

Equations (A1) and (6) allow us to derive the ratio between luy and lh: 

### REFERENCES 

- Albrecht, B. A., A. K. Betts, W. H. Schubert, and S. K. Cox, 1979: Model of the thermodynamic structure of the trade-wind boundary layer: Part I. Theoretical formulation and sensitivity tests. J. Atmos. Sci., 36, 73–89, https://doi.org/10.1175/15200469(1979)036,0073:MOTTSO.2.0.CO;2. 

2557 

AUGUST 2019 

Z H E N G 

- Ball, F., 1960: Control of inversion height by surface heating. Quart. J. Roy. Meteor. Soc., 86, 483–494, https://doi.org/10.1002/ qj.49708637005. 

- Betts, A. K., 1973: Non-precipitating cumulus convection and its parameterization. Quart. J. Roy. Meteor. Soc., 99, 178–196, https://doi.org/10.1002/qj.49709941915. 

- ——, 1976: Modeling subcloud layer structure and interaction with a shallow cumulus layer. J. Atmos. Sci., 33, 2363– 2382, https://doi.org/10.1175/1520-0469(1976)033,2363: MSLSAI.2.0.CO;2. 

- Beucler, T., and T. W. Cronin, 2016: Moisture-radiative cooling instability. J. Adv. Model. Earth Syst., 8, 1620–1640, https:// doi.org/10.1002/2016MS000763. 

- Bretherton, C. S., 1993: Understanding Albrecht’s model of trade cumulus cloud fields. J. Atmos. Sci., 50, 2264–2283, https://doi.org/ 10.1175/1520-0469(1993)050,2264:UAMOTC.2.0.CO;2. 

- ——, and M. C. Wyant, 1997: Moisture transport, lowertropospheric stability, and decoupling of cloud-topped boundary layers. J. Atmos. Sci., 54, 148–167, https://doi.org/ 10.1175/1520-0469(1997)054,0148:MTLTSA.2.0.CO;2. 

- Cronin, T. W., and M. F. Jansen, 2016: Analytic radiative-advective equilibrium as a model for high-latitude climate. Geophys. Res. Lett., 43, 449–457, https://doi.org/10.1002/2015GL067172. 

- Deardorff, J. W., 1970: Convective velocity and temperature scales for the unstable planetary boundary layer and for Rayleigh convection. J. Atmos. Sci., 27, 1211–1213, https://doi.org/ 10.1175/1520-0469(1970)027,1211:CVATSF.2.0.CO;2. 

- Doherty, G. M., and R. E. Newell, 1984: Radiative effects of changing atmospheric water vapour. Tellus, 36B, 149–162, https://doi.org/10.3402/tellusb.v36i3.14885. 

- Donner, L. J., T. A. O’Brien, D. Rieger, B. Vogel, and W. F. Cooke, 2016: Are atmospheric updrafts a key to unlocking climate forcing and sensitivity? Atmos. Chem. Phys., 16, 12 983–12 992, https://doi.org/10.5194/acp-16-12983-2016. 

- Ek, M., and L. Mahrt, 1994: Daytime evolution of relative humidity at the boundary layer top. Mon. Wea. Rev., 122, 2709–2721, https:// doi.org/10.1175/1520-0493(1994)122,2709:DEORHA.2.0.CO;2. 

- Garratt, J., 1977: Review of drag coefficients over oceans and continents. Mon. Wea. Rev., 105, 915–929, https://doi.org/ 10.1175/1520-0493(1977)105,0915:RODCOO.2.0.CO;2. 

- Golaz, J.-C., H. Jiang, and W. R. Cotton, 2001: A large-eddy simu- 

   - lation study of cumulus clouds over land and sensitivity to soil moisture. Atmos. Res., 59, 373–392, https://doi.org/10.1016/ S0169-8095(01)00113-2. 

- Hansen, Z. R., and L. E. Back, 2015: Higher surface Bowen ratios ineffective at increasing updraft intensity. Geophys. Res. Lett., 42, 10 503–10 511, https://doi.org/10.1002/2015GL066878. 

- Hartmann, D. L., M. E. Ockert-Bell, and M. L. Michelsen, 1992: The effect of cloud type on Earth’s energy balance: Global analysis. J. Climate, 5, 1281–1304, https://doi.org/10.1175/15200442(1992)005,1281:TEOCTO.2.0.CO;2. 

- Holland, J. Z., and E. M. Rasmusson, 1973: Measurements of the atmospheric mass, energy, and momentum budgets over a 500-kilometer square of tropical ocean. Mon. Wea. Rev., 101, 44–55, https://doi.org/10.1175/1520-0493(1973)101,0044: MOTAME.2.3.CO;2. 

- Lilly, D. K., 1968: Models of cloud-topped mixed layers under a strong inversion. Quart. J. Roy. Meteor. Soc., 94, 292–309, https://doi.org/10.1002/qj.49709440106. 

- Mapes, B. E., and P. Zuidema, 1996: Radiative–dynamical consequences of dry tongues in the tropical troposphere. J. Atmos. Sci., 53, 620–638, https://doi.org/10.1175/1520-0469(1996) 053,0620:RDCODT.2.0.CO;2. 

- Naumann, A. K., B. Stevens, C. Hohenegger, and J. P. Mellado, 2017: A conceptual model of a shallow circulation induced by prescribed low-level radiative cooling. J. Atmos. Sci., 74, 3129– 3144, https://doi.org/10.1175/JAS-D-17-0030.1. 

- Neggers, R., B. Stevens, and J. D. Neelin, 2006: A simple equilibrium model for shallow-cumulus-topped mixed layers. Theor. Comput. Fluid Dyn., 20, 305–322, https://doi.org/10.1007/s00162-006-0030-1. 

- Nieuwstadt, F. T. M., and R. A. Brost, 1986: The decay of convective turbulence. J. Atmos. Sci., 43, 532–546, https://doi.org/ 10.1175/1520-0469(1986)043,0532:TDOCT.2.0.CO;2. 

- Nuijens, L., and B. Stevens, 2012: The influence of wind speed on shallow marine cumulus convection. J. Atmos. Sci., 69, 168– 184, https://doi.org/10.1175/JAS-D-11-02.1. 

- Petty, G. W., 2006: A First Course in Atmospheric Radiation. Sundog Publishing, 459 pp. 

- Rennó, N. O., and Coauthors, 2013: CHASER: An innovative satellite mission concept to measure the effects of aerosols on clouds and climate. Bull. Amer. Meteor. Soc., 94, 685–694, https://doi.org/10.1175/BAMS-D-11-00239.1. 

- Ricchiazzi, P., S. Yang, C. Gautier, and D. Sowle, 1998: SBDART: A research and teaching software tool for plane-parallel radiative transfer in the Earth’s atmosphere. Bull. Amer. Meteor. Soc., 79, 2101–2114, https://doi.org/10.1175/1520-0477(1998)079,2101: SARATS.2.0.CO;2. 

- Robinson, T. D., and D. C. Catling, 2012: An analytic radiativeconvective model for planetary atmospheres. Astrophys. J., 757, 104, https://doi.org/10.1088/0004-637X/757/1/104. 

- Romps, D. M., 2017: Exact expression for the lifting condensation level. J. Atmos. Sci., 74, 3891–3900, https://doi.org/10.1175/ JAS-D-17-0102.1. 

- Rosenfeld, D., 2014: Climate effects of aerosol-cloud interactions. Science, 343, 379–380, https://doi.org/10.1126/science.1247490. 

- ——, B. Fischman, Y. Zheng, T. Goren, and D. Giguzin, 2014a: Combined satellite and radar retrievals of drop concentration and CCN at convective cloud base. Geophys. Res. Lett., 41, 3259–3265, https://doi.org/10.1002/2014GL059453. 

- ——, and Coauthors, 2014b: Global observations of aerosol-cloudprecipitation-climate interactions. Rev. Geophys., 52, 750–808, https://doi.org/10.1002/2013RG000441. 

- ——, and Coauthors, 2016: Satellite retrieval of cloud condensation nuclei concentrations by using clouds as CCN chambers. Proc. Natl. Acad. Sci. USA, 113, 5828–5834, https://doi.org/ 10.1073/pnas.1514044113. 

- ——, Y. Zhu, M. Wang, Y. Zheng, T. Goren, and S. Yu, 2019: Aerosol-driven droplet concentrations dominate coverage and water of oceanic low-level clouds. Science, 363, eaav0566, https://doi.org/10.1126/science.aav0566. 

- Rossow, W. B., and R. A. Schiffer, 1999: Advances in understanding clouds from ISCCP. Bull. Amer. Meteor. Soc., 80, 2261–2288, https://doi.org/10.1175/1520-0477(1999)080,2261: AIUCFI.2.0.CO;2. 

- Sakradzija, M., and C. Hohenegger, 2017: What determines the distribution of shallow convective mass flux through a cloud base? J. Atmos. Sci., 74, 2615–2632, https://doi.org/10.1175/JASD-16-0326.1. 

- Schalkwijk, J., H. J. Jonker, and A. P. Siebesma, 2013: Simple solutions to steady-state cumulus regimes in the convective boundary layer. J. Atmos. Sci., 70, 3656–3672, https://doi.org/ 10.1175/JAS-D-12-0312.1. 

- Seinfeld, J. H., and Coauthors, 2016: Improving our fundamental understanding of the role of aerosol–cloud interactions in the climate system. Proc. Natl. Acad. Sci. USA, 113, 5781–5790, https://doi.org/10.1073/pnas.1514043113. 

2558 

VOLUME 76 

J O U R N A L O F T H E A T M O S P H E R I C S C I E N C E S 

- Siebesma, A. P., and Coauthors, 2003: A large eddy simulation intercomparison study of shallow cumulus convection. J. Atmos. Sci., 60, 1201–1219, https://doi.org/10.1175/1520-0469(2003) 60,1201:ALESIS.2.0.CO;2. 

- Sorbjan, Z., 1997: Decay of convective turbulence revisited. Bound.-Layer Meteor., 82, 503–517, https://doi.org/10.1023/A: 1000231524314. 

- Stevens, B., 2006: Bulk boundary-layer concepts for simplified models of tropical dynamics. Theor. Comput. Fluid Dyn., 20, 279–304, https://doi.org/10.1007/s00162-006-0032-z. 

- ——, 2007: On the growth of layers of nonprecipitating cumulus convection. J. Atmos. Sci., 64, 2916–2931, https://doi.org/ 10.1175/JAS3983.1. 

- ——, H. Brogniez, C. Kiemle, J.-L. Lacour, C. Crevoisier, and J. Kiliani, 2017: Structure and dynamical influence of water vapor in the lower tropical troposphere. Shallow Clouds, Water Vapor, Circulation, and Climate Sensitivity, Springer, 199–225. 

- Stull, R. B., 2012: An Introduction to Boundary Layer Meteorology. Vol. 13. Springer, 670 pp. 

- Takahashi, K., 2009: Radiative constraints on the hydrological cycle in an idealized radiative–convective equilibrium model. J. Atmos. Sci., 66, 77–91, https://doi.org/10.1175/2008JAS2797.1. 

- Tennekes, H., and A. G. M. Driedonks, 1981: Basic entrainment equations for the atmospheric boundary layer. Bound.-Layer Meteor., 20, 515–531, https://doi.org/10.1007/BF00122299. 

- van Driel, R., and H. J. Jonker, 2010: Convective boundary layers driven by nonstationary surface heat fluxes. J. Atmos. Sci., 68, 727–738, https://doi.org/10.1175/2010JAS3643.1. 

- van Stratum, B. J., J. Vilá-Guerau de Arellano, C. C. van Heerwaarden, and H. G. Ouwersloot, 2014: Subcloud-layer feedbacks driven by the mass flux of shallow cumulus convection over land. J. Atmos. Sci., 71, 881–895, https://doi.org/ 10.1175/JAS-D-13-0192.1. 

- Weaver, C., and V. Ramanathan, 1995: Deductions from a simple climate model: Factors governing surface temperature and atmospheric thermal structure. J. Geophys. Res., 100, 11 585– 11 591, https://doi.org/10.1029/95JD00770. 

- Williams, E., and S. Stanfill, 2002: The physical origin of the land– ocean contrast in lightning activity. C. R. Phys., 3, 1277–1292, https://doi.org/10.1016/S1631-0705(02)01407-X. 

- Wood, R., 2012: Stratocumulus clouds. Mon. Wea. Rev., 140, 2373– 2423, https://doi.org/10.1175/MWR-D-11-00121.1. 

- ——, and C. S. Bretherton, 2006: On the relationship between stratiform low cloud cover and lower-tropospheric stability. J. Climate, 19, 6425–6432, https://doi.org/10.1175/JCLI3988.1. 

- Yue, Z., and Coauthors, 2019: Automated Mapping of Convective Clouds (AMCC) thermodynamical, microphysical, and CCN properties from SNPP/VIIRS satellite data. J. Appl. Meteor. Climatol., 58, 887–902, https://doi.org/10.1175/ JAMC-D-18-0144.1. 

- Zheng, Y., and D. Rosenfeld, 2015: Linear relation between convective cloud base height and updrafts and application to satellite retrievals. Geophys. Res. Lett., 42, 6485–6491, https:// doi.org/10.1002/2015GL064809. 

- ——, ——, and Z. Li, 2015: Satellite inference of thermals and cloud-base updraft speeds based on retrieved surface and cloud-base temperatures. J. Atmos. Sci., 72, 2411–2428, https:// doi.org/10.1175/JAS-D-14-0283.1. 

- ——, ——, and ——, 2016: Quantifying cloud base updraft speeds of marine stratocumulus from cloud top radiative cooling. Geophys. Res. Lett., 43, 11 407–11 413, https://doi.org/10.1002/ 2016GL071185. 

- Zhu, Y., D. Rosenfeld, X. Yu, G. Liu, J. Dai, and X. Xu, 2014: Satellite retrieval of convective cloud base temperature based on the NPP/VIIRS imager. Geophys. Res. Lett., 41, 1308–1313, https://doi.org/10.1002/2013GL058970. 

