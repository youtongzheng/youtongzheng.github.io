# Sub-cloud turbulence explains cloud-base updrafts for shallow cumulus ensembles: First observational evidence

Zheng, Y., D. Rosenfeld, and Z. Li (2021). *Geophysical Research Letters*, 48(6), e2020GL091881. https://doi.org/10.1029/2020GL091881

> Converted automatically from the published PDF (https://youtongzheng.github.io/files/papers/P20_2021_Zheng_GRL.pdf) for reading and for AI tools. Text and figures are complete; equations, tables, and special symbols may be garbled. Cite and check against the PDF.

---




## **RESEARCH LETTER** 10.1029/2020GL091881 

#### **Key Points:** 

- Doppler Lidar observations show sub-cloud turbulence explains half of the variance in cloud-base updrafts for shallow cumulus ensembles 

- The relationship has weak diurnal variation except in the early morning and late afternoon 

- We develop a new approach of observing ensemble-averaged quantities from Lidar measurements made at a fixed point 

#### **Supporting Information:** 

- Supporting Information S1 

#### **Correspondence to:** 

Y. Zheng, zhengyoutong@gmail.com 

#### **Citation:** 

Zheng, Y., Rosenfeld, D., & Li, Z. (2021). Sub-cloud turbulence explains cloud-base updrafts for shallow cumulus ensembles: First observational evidence. _Geophysical Research Letters_ , _48_ , e2020GL091881. https://doi. org/10.1029/2020GL091881 

Received 27 NOV 2020 Accepted 16 FEB 2021 

# **Sub-Cloud Turbulence Explains Cloud-Base Updrafts for Shallow Cumulus Ensembles: First Observational Evidence** 

**Youtong Zheng**<sup>**1**</sup> **, Daniel Rosenfeld**<sup>**2**</sup> **, and Zhanqing Li**<sup>**1**</sup> 

1Earth System Science Interdisciplinary Center, University of Maryland, College Park, MD, USA, 2Institute of Earth Science, Hebrew University of Jerusalem, Jerusalem, Israel 

**Abstract** Sub-cloud turbulent kinetic energy has been used to parameterize the cloud-base updraft velocity ( _wb_ ) in cumulus parameterizations. The validity of this idea has never been proved in observations. Instead, it was challenged by recent Doppler Lidar observations showing a poor correlation between the two. We argue that the low correlation is likely caused by the difficulty of a fixed-point Lidar to measure ensemble properties of cumulus fields. Taking advantage of the stationarity and ergodicity of early afternoon convection, we developed a Lidar sampling methodology to measure _wb_ of a shallow cumulus (ShCu) ensemble (not a single ShCu). By analyzing 128 ShCu ensembles over the Southern Great Plains, we show that the ensemble properties of sub-cloud turbulence explain nearly half of the variability in ensemble-mean _wb_ , demonstrating the ability of sub-cloud turbulence to dictate _wb_ . The derived empirical formulas will be useful for developing cumulus parameterizations and satellite inference of _wb_ . 

**Plain Language Summary** Low-lying puffy clouds, commonly seen in the early afternoon, form from rising air parcels that stem from near the surface. For this reason, it is natural to think that if an air parcel rises fast below the cloud, it remains fast at the cloud base. This hypothesis has been demonstrated in high-resolution computer models but has never been found in real-world observations. This study fills this gap. We use a Doppler Lidar, an instrument measures vertical motions of air based on the Doppler effect, to study the relationship for 128 shallow cloud fields over the Southern Great Plains. We demonstrate that the more energetic the airs are below the clouds, the faster the clouds are rising. 

## **1. Introduction** 

Cloud-base updraft velocity ( _wb_ ) is a crucially important variable as it influences various aspects of cumulus clouds (Rogers & Yau, 1996). The _wb_ modulates the aerosol cloud-mediated effect by governing the supersaturation near cloud bases (Rosenfeld, 2014; Twomey, 1959). In polluted conditions, cloud droplet size and number concentration are more sensitive to _wb_ than aerosol concentration and size (Reutter et al., 2009). Moreover, _wb_ dictates lateral entrainment of cumulus that remains an unresolved bottleneck for climate modeling (Donner, O'Brien, Rieger, Vogel, & Cooke, 2016). 

Despite its importance, current cumulus parameterization schemes rarely express _wb_ explicitly (Donner et al., 2016). Most schemes parameterize the cloud-base mass flux ( _Mb_ ) without specifying the _wb_ . For example, Arakawa and Schubert (1974) determine the _Mb_ by adjusting the cloud work function toward a value maintaining an equilibrium between the large-scale forcing and the convection. Krishnamurti et al. (1983) determine _Mb_ under the assumption that convection must balance the column integrated vertical advection of moisture. Kain and Fritsch (1993) and Grell (1993) parameterize _Mb_ by requesting the convection to remove the large-scale instability over the convective time scale. 

> © 2021. American Geophysical Union. All Rights Reserved. 

The earliest effort that explicitly represents the _wb_ in _Mb_ closure is Brown (1979) who approximates the _wb_ using the environmental vertical velocity from the surrounding nine points at lower tropospheric levels. This scheme is physically flawed by the fact that the air masses that initiate cumulus clouds are convective in nature. This issue is addressed by Neggers et al. (2009) and Fletcher and Bretherton (2010) (FB10) who argued that the _wb_ could be dictated by the sub-cloud turbulent intensity. FB10 used a set of cloud-resolving simulations to empirically derive the following formula to represent the _wb_ : 

1 of 10 

ZHENG ET AL. 

**Geophysical Research Letters** 

10.1029/2020GL091881 


<!-- Start of picture text -->
wb  0.28  TKE 1/2 ML  0.64, (1)<br><!-- End of picture text -->

in which the TKEML is the turbulent kinetic energy averaged horizontally and vertically in the sub-cloud mixed layer. FB10 shows that such a boundary-layer-based mass flux closure scheme outperforms several commonly used schemes for three cumulus cases. 

Still lacking is observational evidence of the ability of TKEML to explain the _wb_ . As quoted by Donner et al. (2016) “ _… parameterizations that do provide vertical velocities have been subject to limited evaluation against what have until recently been scant observations_ .” The only observational pursuit to evaluate Equation 1 is from Lareau et al. (2018) who analyzed Doppler lidar observations of ∼1,500 individual shallow cumulus (ShCu) over the Southern Great Plains (SGP), finding that sub-cloud vertical velocity variance (a proxy for TKEML) explains only a few percent of the _wb_ variability. This led them to cast doubt upon the relationship. They argue that sub-cloud updrafts must work against negative buoyancy near the top of the mixed layer to generate _wb_ , and such a penetrative nature of the convection deteriorates their correlations. 

Given the contrasting results, it is imperative to answer the question of whether or not sub-cloud turbulence explains the _wb_ . This is not only important for cumulus parameterizations but also crucial for advancing other pursuits in the field of cumulus dynamics. First, theoretical inquiries of cumulus dynamics often rely on the assumption of a tight coupling between the sub-cloud turbulence and _wb_ . For example, in one-dimensional bulk models of boundary layer clouds, a key variable is the Deardoff velocity scale, _w*_ , which dictates the sub-cloud turbulence intensity (Betts, 1973; Neggers et al., 2006; Stevens, 2006; Zheng, 2019). Linking the _w*_ with the _wb_ is the basis for several important coupling processes between the cloud and sub-cloud layers (Neggers et al., 2006; van Stratum et al., 2014; Zheng et al., 2020). Second, recently emerging new satellite remote sensing methodologies of retrieving _wb_ (Zheng & Rosenfeld, 2015; Zheng et al., 2015, 2016) have offered great insights into the aerosol indirect effect and climate change (Grosvenor et al., 2018; Li et al., 2017; Rosenfeld et al., 2016, 2019; Seinfeld et al., 2016). These studies infer the _wb_ via quantifying the TKEML or its equivalents. Evaluating if the TKEML explains the _wb_ is essential to evaluate the physical validity of these techniques. 

To that end, this study examines the relationship between the _wb_ and sub-cloud turbulence for ShCu using DL observations over the SGP. We focus on _wb_ of ShCu ensembles, not single ShCu, because the former is more relevant to cumulus parameterization. We show that ensemble-averaged _wb_ and sub-cloud turbulence are highly correlated with statistical significance (correlation coefficient greater than 0.7). Evaluating the relationship on ensembles but not on individual ShCu might explain the disparities with the previous finding (Lareau et al., 2018). The next session discusses the difference between the ensemble-mean _wb_ and the _wb_ of single cumuli. It lays the foundation for developing the sampling strategy of ShCu ensembles. Section 3 introduces the observational data and methodology. Section 4 shows the results, followed by discussions. The last section presents the concluding remarks. 

## **2.** **_w_** _b_ **of Cumulus Ensembles** 

Distinguishing between the ensemble and individual ShCu is necessary. The concept of cumulus ensemble is a fundamental building block for all cumulus parameterizations (Arakawa & Schubert, 1974). A cumulus ensemble on spatial scales of several tens of kilometers is composed of individual cumulus with a wide range of distributions in size and age. Since the individual cumulus clouds are at different stages of their lifetime, their physical properties differ considerably even if the surface and large-scale forcing are uniform. 

The difference could be illustrated by Figure 1 showing a ShCu ensemble simulated by the Weather Research and Forecasting (WRF) in the Large-Eddy Simulation (LES) Atmospheric Radiation Measurements (ARM) Symbiotic Simulation and Observation (LASSO) project (Text S1) (Gustafson et al., 2020). The surface fluxes and large-scale forcing are uniform over the 14.4 × 14.4 km domain with a horizontal grid size of 100 m. The vertical velocity field at the cloud-base level shows a distinctive pattern with strong updrafts within clouds surrounding by shells of downdrafts (Figure 1a). We can see a rough correspondence between the vertical velocity field at the cloud-base level (Figure 1a) and the TKEML (Figure 1b): regions with larger TKEML typically have stronger updrafts near cloud bases. Such a correspondence, however, breaks down 

2 of 10 

ZHENG ET AL. 

**Geophysical Research Letters** 

10.1029/2020GL091881 


![Figure on page 3](https://youtongzheng.github.io/files/papers/md/P20_2021_Zheng_GRL/p3-03.png)


**Figure 1.** Examples of the different length scales of spatial variability of _wb_ and TKEML using WRF-simulated ShCu on 21 UTC, June 6, 2015. (a) Spatial distribution of vertical velocity at the cloud-base level with maximum cloud coverage. Black contours mark the cloudy regions with liquid water content greater than 0.01 g/m<sup>3</sup> . (b) The same scene but the color shading is the TKEML. (c) Scatter plot of cloud-base vertical velocity versus TKEML, with each point representing mean over individual cumuli. The size of a point is proportional to the size of cumuli. The data are obtained from the first phase of LASSO project. The TKEML is computed as 0.5 _u_  2 _v_  2  _w_  2 averaged below the cloud base, in which the perturbation quantities are defined as deviations from domain   average at each level at instantaneous times. LASSO, Large-Eddy Simulation (LES) Atmospheric Radiation Measurements (ARM) Symbiotic Simulation and Observation; TKEML, turbulent kinetic energy averaged horizontally and vertically in the sub-cloud mixed layer; WRF, Weather Research and Forecasting. 

on the length scale of a single ShCu. For example, the vertical velocity field shows strong updrafts within individual clouds surrounding by shells of downdrafts whereas the TKEML variability across the cloud edges is considerably more uniform. This is not surprising since both updrafts and downdrafts contribute to the vertical mixing, jointly regulating the TKEML. As a result, their covariation on the length scale of individual ShCu tends to be noisy, which is confirmed by Figure 1c that compares the two quantities averaged over individual ShCu. The degree of scattering is likely to increase substantially when the synoptic and surface forcings are allowed to change. 

Measuring the ensemble-mean _wb_ from a surface-based DL, however, is challenging. The DL at a fixed location samples a line of cloud elements along the direction of horizontal winds. In order to sample an adequate amount of individual cumuli to constitute an ensemble, the sampling time window must be at least several hours. For example, for the wind speed of 5 m/s, a 2-h sampling window corresponds to a distance of ∼36 km, comparable to the spatial scale of a continental ShCu ensemble. However, ShCu experiences distinctive diurnal variations over the continent. Within the 2-h sampling period, the ShCu ensemble may evolve, leading to sampling uncertainties. Fortunately, a convective boundary layer often experiences a quasi-steady state (Lensky & Rosenfeld, 2006; Moeng, 1984; Stull, 2012). In atmospheric science, whether a dynamical system can be considered quasi-steady depends on the difference between the characteristic time scale of the system and the time scale of external forcing. For a typical convective boundary layer over the continent, the surface forcing time scale is on the order of a few hours (defined as half of the period when the surface heat fluxes remain positive) whereas the time scale for shallow convective circulations is several tens of minutes (i.e., the convective time scale) (Figure S1a). Such a time scale separation allows the mixed layer to remain in a quasi-steady state in which changes in turbulent properties are negligible compared with the turbulence production and dissipation terms (Stull, 2012). This quasi-steady assumption is particularly valid in the early afternoon when the surface fluxes reach their plateau and their time derivatives minimize (Figure S1b). As such, focusing on early afternoon ShCu can reduce the uncertainty of sampling due to temporal evolution. 

In summary, to measure the _wb_ of ShCu ensembles from surface-mounted DL, the sampling window must be at least a few hours to sample enough amount of individual ShCu. Moreover, an ideal sampling period is the early afternoon when the boundary layer is close to stationarity. 

3 of 10 

ZHENG ET AL. 

**Geophysical Research Letters** 

10.1029/2020GL091881 


![Figure on page 4](https://youtongzheng.github.io/files/papers/md/P20_2021_Zheng_GRL/p4-03.png)


**Figure 2.** An example case of the shallow cumulus field on June 10, 2012, over the SGP. (a) MODIS image centered on the SGP site (red star) at ∼20:30 UTC. The red solid line marks the rough direction and travel distance of the mean horizontal wind during the 19–21 UTC. (b) Height-time plot of Doppler lidar image of vertical velocity during a two-hour window from 19 to 21 UTC. The black dots mark the cloud-base heights measured by a ceilometer. The blue rectangle marks a smaller window shown in the (c). Navy contours mark the cloudy regions defined as groups of pixels with reflectivity greater than 10<sup>−4.6</sup> m<sup>−1</sup> sr<sup>−1</sup> . MODIS, Moderate Resolution Imaging Spectroradiometer. 

## **3. Data and Methodology** 

We use observations from the Department of Energy's Atmospheric Radiation Measurement (ARM) SGP observatory. The key instrument used in this study is the DL. The DL measures vertical velocity with ∼1 s temporal and 30 m vertical grid spacing. The transmitted wavelength is 1.5 µm. In addition to DL, we also use data from radiosondes, a ceilometer, a Ka-band cloud radar (KAZR), and ARM instruments measuring surface meteorological variables routinely. 

### **3.1. An Example Case** 

To illustrate the sampling principle of ShCu ensembles, Figure 2a shows a MODIS satellite imagery of a ShCu field over the SGP at 20:30 UTC on June 10, 2012. The wind is southeasterly at a speed of ∼9 m/s, corresponding to a horizontal distance of ∼70 km over the two hours (the red solid line in Figure 2a). One can see a few dozens of single cumuli drifting over the SGP site along the wind direction. Figure 2b shows a time-height plot of the DL from 19 to 21 UTC, corresponding to 13–15 local standard time (LST). Black dots mark the cloud-base heights ( _zb_ ) measured by the ceilometer. To count how many individual cumuli are sampled during this period, we use the DL reflectivity to identify single cumuli. Figure 2c shows the zoomed-in window near cloud bases during the 19:48–20:00 UTC. The navy contours encompass pixels with DL reflectivity greater than 10<sup>−4.6</sup> m<sup>−1</sup> sr<sup>−1</sup> , a threshold that defines cloudy pixels (Lareau et al., 2018). Based on the reflectivity threshold, a total of 84 individual clouds are identified during the 2-h period. The majority of them have a duration shorter than 4 s, which seems too short to constitute a single cloud. Thus, we congregate clouds with gaps <20 s, reducing the cloud population to 29, with 12 of them lasting longer than 30 s. 

### **3.2. Computing the** **_w_** _b_ 

We select “cloud-base” DL pixels through two steps. First, to exclude the decoupled cloud elements and elevated cloud sides, pixels with cloud bases higher than lifting condensation level (LCL) by 30% are removed. Second, for the remaining coupled clouds, we select pixels within three gates below the cloud base (∼100 m) and cloudy pixels above the cloud base. These pixels are defined as “cloud-base” pixels. Because of the strong signal attenuation, the DL only penetrates <100 m into the clouds. Therefore, the cloudy pixels are mostly concentrated near several tens of meters above the cloud base. Figure S2 shows a comparison of 

4 of 10 

ZHENG ET AL. 

**Geophysical Research Letters** 

10.1029/2020GL091881 


the vertical velocity probability density function (PDF) between the two sub-groups of “cloud-base” pixels. Their PDF distributions are overall similar, suggesting that it is tenable to combine them as “cloud-base” pixels. 

To compute the ensemble-mean _wb_ , we average the selected vertical velocities in two ways. The first is to simply average the vertical velocities above a threshold: _~~w~~_  _N wi i_ /  _N_ , in which the _i Ni_ represents the frequency of occurrence of positive vertical velocity _wi_ that is greater than a critical value ( _wcrit_ ). This is the common way for cloud-base mass fluxes study. The second way of averaging is weighted by volume: _~~w~~_ **vol**  _N wi i_ 2 /  _Niwi_ . The volume-averaged updraft speed has been considered as more relevant to the understanding of aerosol cloud-mediated effects because it gives more weight to the larger vertical velocities that generate clouds with greater volume (Rosenfeld et al., 2014, 2016; Zheng et al., 2015). 

### **3.3. Other Quantities** 

> 2  2  2 Ideally, the TKEML should be computed as 0.5 _u_  _v_  _w_ averaged below the cloud base. However, the   DL can only measure the vertical component, 0.5 _w_ <sup>2</sup> , denoted as TKE<sup>w</sup> ML<sup>. In this study, we use the TKEw</sup> ML to approximate the TKEML, motivated by the fact that TKE<sup>w</sup> ML<sup>dominates the TKE</sup> ML<sup>in typical convective</sup> boundary layers (Stull, 2012). The potential contributions from horizontal components of TKEML will be taken into account in our analyses in Section 3. 

We used the surface temperature and moisture measured from the ARM Surface Meteorology Systems to compute the LCL using the exact analytical formula of Romps (2017). As described in the example case, we used the threshold of DL reflectivity to identify single cumuli. To compute the chord length of individual cumuli, we used the DL product of horizontal wind speed near cloud-base, which is derived from a velocity azimuth display algorithm (Teschke & Lehmann, 2017). The multiplication of cloud-base horizontal wind speed and individual cloud duration yields the cloud chord length. 

### **3.4. Case Selection** 

A total of 128 ShCu days were selected between 2011 and 2014. The selection criterion is in principle similar to previous studies (Lareau et al., 2018; Zhang & Klein, 2013), which involves both objective and subjective criteria. The objective criteria include three steps: (1) the cloud-base height (defined as the mean of the lowest quartile within the 2-h period) has to be within 30% of LCL to ensure coupling, (2) the KAZR reflectivity cannot exceed 0 dBZ between the surface and cloud base to ensure no considerable precipitation, and (3) the cloud duration cannot exceed 30 min to exclude stratiform clouds. Besides, we examine imageries from KAZR and thirteenth Geostationary Operational Environmental Satellite to ensure ShCu-like characteristics. This is the best we can do since a completely objective method for selecting ShCu remains missing, although the emerging new technique of machine learning is promising to address this issue in the near future (Rasp et al., 2019). 

Based on these criteria, we obtain 32 ShCu days per year, similar to the 28 ShCu days per year in Zhang and Klein (2013) and Lareau et al. (2018), suggesting that there is no marked sampling difference between this study and previous ones. Figure S3 shows the statistics of these selected ShCu ensembles. On average, each ensemble is composed of ∼20 individual ShCu, with half lasting longer than 30 s. The majority of the ensembles have the maximum cloud chord length shorter than 5 km, consistent with prior knowledge. 

## **4. Results** 

Figure 3 shows the scatter plots of _wb_ (a) and _wbvol_ (b) versus (TKEwM<sup>)1/2 for different</sup><sup>_w_</sup> _crit_<sup>. Overall, the</sup> (TKE<sup>w</sup> M<sup>)1/2 is a good predictor of cloud-base updrafts, explaining∼50% of their variances. Note that the</sup> degree of scattering is still noticeable, but given the instrument error of the DL (∼0.1 m/s) and potential sampling errors due to the assumption of stationarity, such degrees of correlation are good enough for demonstrating the physical validness. To our knowledge, this is the first observational evidence supporting the ability of the sub-cloud turbulence to dictate cloud-base updrafts that was only found in high-resolution models (Fletcher & Bretherton, 2010; Grant & Brown, 1999; van Stratum et al., 2014). Such good correla- 

5 of 10 

ZHENG ET AL. 

**Geophysical Research Letters** 

10.1029/2020GL091881 


![Figure on page 6](https://youtongzheng.github.io/files/papers/md/P20_2021_Zheng_GRL/p6-03.png)


**Figure 3.** Scatter plots of _<u>wb</u>_ (a) and _wbvol_ (b) versus (TKEwM<sup>)1/2 for</sup><sup>_w_</sup> _cri_<sup>= 0, 0.1, and 0.5 m/s. Each point represents a ShCu ensemble mean. The blue solid line</sup> marks Equation 1, the empirical formula developed in Fletcher and Bretherton (2010). 

tions suggest a continuity of vertical momentum between the sub-cloud layer and cloud base, despite the in-between weakly stable layer (i.e., cloud-base transition layer) (Neggers et al., 2007; Stevens, 2007). Indeed, the stability of the transition layer interacts with the convective circulation, a manifestation of the dynamical coupling between the sub-cloud and cloud layers, to reach an equilibrium that maintains the mass conservation (Fletcher & Bretherton, 2010; Neggers et al., 2006). In this regard, the transition layer property should not be considered an external forcing that alters the coupling between the sub-cloud and cloud-base dynamics, but an internal parameter that responds to the circulation. 

Both _<u>wb</u>_ and _wbvol_ increase with the _wcrit_ , but the _wbvol_ shows much weaker sensitivity primarily because the _wbvol_ gives more weight to the larger vertical velocities. The intercepts also increase with _wcrit_ , which is an artificial consequence of using non-zero _wcrit_ . Physically speaking, a zero TKE<sup>w</sup> M<sup>should lead to zero cloud-</sup> base updraft speed. Therefore, we will focus our subsequent discussions on the slopes that bear more physical meaning than intercepts. 

To compare our results with that from FB10, we visualize Equation 1 in Figure 3a (light blue curve). FB10 uses the _wcrit_ of 0.5 m/s. Our empirical estimate (the red line) shows a stronger sensitivity of _<u>wb</u>_ to the subcloud turbulence than FB10 by more than a factor of 3. What causes the difference? One possible reason is that we used the TKE<sup>w</sup> M<sup>that does not include the horizontal components of the TKE, leading to smaller val-</sup> ues of TKE and, thus, a steeper slope. Another more likely reason is that the horizontal grid spacing of the model used by FB10 are too coarse (1 km) to accurately simulate the vertical velocities. For instance, modeled vertical velocities decrease with the model grid spacing by a power law of −2/3 (Donner et al., 2016; Rauscher et al., 2016). The underestimated _wb_ due to coarse grid spacing may flatten the slope of _<u>wb</u>_ versus (TKEML)<sup>1/2</sup> in FB10. 

6 of 10 

ZHENG ET AL. 

**Geophysical Research Letters** 

10.1029/2020GL091881 


To understand which factor is responsible, we use the LES data of 18 ShCu days from the LASSO project (Text S1). The LASSO horizontal grid spacing is 100 m, 10 times finer than that used in FB10. With the model output of three-dimensional winds, we are able to diagnose the full components of TKEML so that we can conduct an “apple-to-apple” comparison between the LASSO and FB10. As shown by the green lines in Figure 3a, LASSO models (WRF and System for Atmospheric Modeling, SAM) show slopes steeper than the FB10 by more than a factor of 3 (see Figure S4 for their scatter plots with statistical details). This confirms that the flatter slope of FB10 is likely caused by the coarse model grid spacing. The comparison between the LASSO and DL, which is not the focus of this study, is discussed in the supplementary material (Text S2). Its key message is that the cloud-base vertical velocities simulated by the LASSO models are biased toward updrafts due to misrepresented model physics such as lateral mixing (Endo et al., 2019), leading to a steeper slope than the DL. 

We have tabulated the empirical formulas for _<u>wb</u>_ and _wbvol_ for different _wcrit_ (Table S1) so that readers can use what suits their research interests. 

## **5. Discussions** 

### **5.1. Cloud Center Versus Edge** 

For any vertically pointed instruments, the sampling is off the cloud center, leading to a bias toward edges of clouds (e.g., Romps & Vogelmann, 2017). How does the off-center sampling influence the results? To answer it, we divide the sampled cloud-base DL pixels into two categories: those closer to the center of individual cloud chords than the edges are categorized as “center” pixels whereas others are “edge” pixels. Comparing the results from these two groups (Figure S5) shows that sampling the “center” pixels yields a relationship with a higher _R_ , a steeper slope, and an intercept closer to the origin than that sampling the “edge” pixels. This makes physical sense because cloud edges are more influenced by the subsiding shells and lateral mixing (e.g., Heus & Jonker, 2008), both deteriorating the relationship. Despite the difference, the sensitivity of the result to this potential bias is not significant (even the relationship for the “edge” pixels has an _R_ of 0.65). This suggests that our ensemble-based sampling methodology allows for a statistically robust characterization of the ensemble-mean cloud-base updraft speed. 

### **5.2. Diurnal Dependence** 

Given that all cases are in the early afternoon, one may ask how the observed relationship is representative of the other times of a diurnal cycle. To address this question, we use the LASSO data to examine its diurnal dependence. We chose the _wcrit_ = 0 m/s for determining the _<u>wb</u>_ because, as noted above, using an ad-hoc _wcrit_ , say 0.5 m/s, leads to a markedly positive _<u>wb</u>_ for zero (TKE<sup>w</sup> M<sup>)1/2. By using</sup><sup>_w_</sup> _cri_<sup>= 0 m/s, we can force the</sup> best-fit line through the origin through the least-square algorithm, freeing us from the unphysical meaning of positive intercepts. Figures 4a and 4b show the scatter plots of the _<u>wb</u>_ versus (TKE<sup>w</sup> M<sup>)1/2 in different local</sup> times simulated by WRF and SAM, respectively. Both models show notably significant correlations between the two quantities in different phases of a diurnal cycle, confirming the ability of (TKE<sup>w</sup> M<sup>)1/2 to explain the</sup> variability of _<u>wb</u>_ . More importantly, the slope of the relationship varies little with local time, except in the early morning and late afternoon (Figures 4c and 4d). In the early morning, the stronger capping inversion weakens the speeds of rising thermals when they penetrating into the inversion, leading to smaller _<u>wb</u>_ for given sub-cloud turbulence (Figure S1c). Such a stabilization effect becomes less influential as the convection kicks up, which lessens the inversion strength. In the late afternoon, as the solar insolation weakens, the surface fluxes decrease considerably whereas the boundary layer remains deep (Figure S1d). This leads to a decoupling between the ShCu and the surface (Stull, 2012), which may explain the flatter slope between _<u>wb</u>_ and (TKE<sup>w</sup> M<sup>)1/2 in the late afternoon.</sup> 

In summary, the diurnal dependence of the coupling between the _wb_ and sub-cloud turbulence is small, except in the early morning and late afternoon when the strong capping inversion and cloud-surface decoupling may lead to flatter slopes, respectively. 

7 of 10 

ZHENG ET AL. 

**Geophysical Research Letters** 

10.1029/2020GL091881 


![Figure on page 8](https://youtongzheng.github.io/files/papers/md/P20_2021_Zheng_GRL/p8-03.png)


**Figure 4.** Scatter plots of _wb_ ( _wcrit_ = 0 m/s) versus the (TKE<sup>w</sup> M<sup>)1/2 grouped by the local standard time, simulated by</sup> WRF (a) and SAM (b). Each group of points corresponds to a best-fit linear regression line forced through zero. The slopes of the best-fit lines are plotted in (c) and (d) for WRF and SAM, respectively. 

## **6. Conclusion** 

This study examines the relationship between the sub-cloud turbulence and cloud base updrafts using Doppler lidar (DL) observations of 128 shallow cumulus (ShCu) ensembles over the Southern Great Plains. We proposed a new DL sampling method that allows measuring the cloud-base updrafts for an ensemble, instead of individual, ShCu. Specifically, we take advantage of the stationarity and ergodicity of ShCu-topped boundary layers in the early afternoon when the temporal change in the surface forcing is minimum. For each ShCu case, we selected a 2-h window of DL that includes an average amount of ∼20 individual cumuli with varying sizes, constituting an ensemble. This allows us to compute the ensemble-averaged quantities from DL measurements made at a fixed point. By analyzing the 128 ShCu ensembles, we found that the vertical velocity variance explains ∼50% variability of ensemble-mean cloud-base updrafts, thus supporting the widely held hypothesis and practice of using the sub-cloud turbulent kinetic energy to parameterize the cloud-base updrafts in some state-of-the-art mass flux closure schemes of convection parameterization (Bretherton et al., 2004; Fletcher & Bretherton, 2010; Neggers et al., 2009). To our knowledge, this is the first observational evidence that demonstrates the ability of sub-cloud turbulence intensity to dictate the cloud-base updrafts. 

With the observational data, we derived empirical relationships between the square-root of sub-cloud turbulent kinetic energy and ensemble-mean cloud-base updraft speeds that are computed for different thresholds of vertical velocity and by different averaging schemes. Although all the 128 cases were sampled in the early afternoon, the diurnal variation of the relationship is weak (except in the early morning and late afternoon), as shown by the LES simulations of 18 ShCu cases over the SGP. These empirical formulas are 

8 of 10 

ZHENG ET AL. 

**Geophysical Research Letters** 

10.1029/2020GL091881 


useful for the developments of cumulus parameterizations, theoretical studies of ShCu dynamics, and satellite-based inference of cloud-base updrafts. 

## **Data Availability Statement** 

The ground-based data in this study are available from the website of ARM Climate Research Facility (www. archive.arm.gov/data). The LASSO data are available from https://adc.arm.gov/lassobrowser. We thank the LASSO staff for maintaining the data in a user-friendly way. We thank two anonymous reviewers whose comments improved the manuscript. 

#### **Acknowledgments** 

This study is supported by the Department of Energy (DOE) Atmospheric System Research program (DE-SC0018996). 

## **References** 

Arakawa, A., & Schubert, W. H. (1974). Interaction of a cumulus cloud ensemble with the large-scale environment, Part I. _Journal of Atmospheric Sciences_ , _31_ (3), 674–701. https://doi.org/10.1175/1520-0469(1974)031<0674:ioacce>2.0.co;2 

Betts, A. K. (1973). Non-precipitating cumulus convection and its parameterization. _Quarterly Journal of the Royal Meteorological Society_ , _99_ (419), 178–196. https://doi.org/10.1002/qj.49709941915 

Bretherton, C. S., McCaa, J. R., & Grenier, H. (2004). A new parameterization for shallow cumulus convection and its application to marine subtropical cloud-topped boundary layers. Part I: Description and 1D results. _Monthly Weather Review_ , _132_ (4), 864–882. https://doi.org /10.1175/1520-0493(2004)132<0864:anpfsc>2.0.co;2 

Brown, J. M. (1979). Mesoscale unsaturated downdrafts driven by rainfall evaporation: A numerical study. _Journal of the Atmospheric Sciences_ , _36_ (2), 313–338. https://doi.org/10.1175/1520-0469(1979)036<0313:muddbr>2.0.co;2 

Donner, L. J., O'Brien, T. A., Rieger, D., Vogel, B., & Cooke, W. F. (2016). Are atmospheric updrafts a key to unlocking climate forcing and sensitivity? _Atmospheric Chemistry and Physics_ , _16_ (20), 12983–12992. https://doi.org/10.5194/acp-16-12983-2016 

Fletcher, J. K., & Bretherton, C. S. (2010). Evaluating boundary layer-based mass flux closures using cloud-resolving model simulations of deep convection. _Journal of the Atmospheric Sciences_ , _67_ (7), 2212–2225. https://doi.org/10.1175/2010jas3328.1 

Grant, A. L. M., & Brown, A. R. (1999). A similarity hypothesis for shallow-cumulus transports. _Quarterly Journal of the Royal Meteorological Society_ , _125_ (558), 1913–1936. https://doi.org/10.1002/qj.49712555802 

Grell, G. A. (1993). Prognostic evaluation of assumptions used by cumulus parameterizations. _Monthly Weather Review_ , _121_ (3), 764–787. https://doi.org/10.1175/1520-0493(1993)121<0764:peoaub>2.0.co;2 

Grosvenor, D. P., Sourdeval, O., Zuidema, P., Ackerman, A., Alexandrov, M. D., Bennartz, R., et al. (2018). Remote sensing of droplet number concentration in warm clouds: A review of the current state of knowledge and perspectives. _Reviews of Geophysics_ , _56_ (2), 409–453. https://doi.org/10.1029/2017rg000593 

Gustafson, W. I., Jr, Vogelmann, A. M., Li, Z., Cheng, X., Dumas, K. K., Endo, S., et al. (2020). The large-eddy simulation (LES) atmospheric radiation measurement (ARM) symbiotic simulation and observation (LASSO) activity for continental shallow convection. _Bulletin of the American Meteorological Society_ , _101_ (4), E462–E479. https://doi.org/10.1175/bams-d-19-0065.1 

Heus, T., & Jonker, H. J. J. (2008). Subsiding shells around shallow cumulus clouds. _Journal of the Atmospheric Sciences_ , _65_ (3), 1003–1018. https://doi.org/10.1175/2007jas2322.1 

Kain, J. S., & Fritsch, J. M. (1993). Convective parameterization for mesoscale models: The Kain-Fritsch scheme. In _The representation of cumulus convection in numerical models_ (pp. 165–170). Springer. Retrieved from https://link.springer.com/ chapter/10.1007/978-1-935704-13-3_16 

Krishnamurti, T. N., Low-Nam, S., & Pasch, R. (1983). Cumulus parameterization and rainfall rates II. _Monthly Weather Review_ , _111_ (4), 815–828. https://doi.org/10.1175/1520-0493(1983)111<0815:cparri>2.0.co;2 

Lareau, N. P., Zhang, Y., & Klein, S. A. (2018). Observed boundary layer controls on shallow cumulus at the ARM Southern Great Plains site. _Journal of the Atmospheric Sciences_ , _75_ (7), 2235–2255. https://doi.org/10.1175/jas-d-17-0244.1 

Lensky, I., & Rosenfeld, D. (2006). _The time-space exchangeability of satellite retrieved relations between cloud top temperature and particle effective radius_ . Retrieved from https://acp.copernicus.org/articles/6/2887/2006/ 

Li, Z., Rosenfeld, D., & Fan, J. (2017). _Aerosols and their impact on radiation, clouds, precipitation & severe weather events_ . Retrieved from http://environmentalscience.oxfordre.com/view/10.1093/acrefore/9780199389414.001.0001/acrefore-9780199389414-e-126 

Moeng, C.-H. (1984). A large-eddy-simulation model for the study of planetary boundary-layer turbulence. _Journal of the Atmospheric Sciences_ , _41_ (13), 2052–2062. https://doi.org/10.1175/1520-0469(1984)041<2052:alesmf>2.0.co;2 

Neggers, R., Stevens, B., & Neelin, J. D. (2006). A simple equilibrium model for shallow-cumulus-topped mixed layers. _Theoretical and Computational Fluid Dynamics_ , _20_ (5–6), 305–322. https://doi.org/10.1007/s00162-006-0030-1 

Neggers, R. A. J., Köhler, M., & Beljaars, A. C. M. (2009). A dual mass flux framework for boundary layer convection. Part I: Transport. _Journal of the Atmospheric Sciences_ , _66_ (6), 1465–1487. https://doi.org/10.1175/2008jas2635.1 

Neggers, R. A. J., Stevens, B., & Neelin, J. D. (2007). Variance scaling in shallow-cumulus-topped mixed layers. _Quarterly Journal of the Royal Meteorological Society_ , _133_ (628), 1629–1641. https://doi.org/10.1002/qj.105 

Rasp, S., Schulz, H., Bony, S., & Stevens, B. (2019). _Combining crowd-sourcing and deep learning to explore the meso-scale organization of shallow convection_ . Retrieved from https://arxiv.org/abs/1906.01906 

Rauscher, S. A., O’Brien, T. A., Piani, C., Coppola, E., Giorgi, F., Collins, W. D., & Lawston, P. M. (2016). A multimodel intercomparison of reso- 

lution effects on precipitation: Simulations and theory. _Climate Dynamics_ , _47_ (7), 2205–2218. https://doi.org/10.1007/s00382-015-2959-5 

Reutter, P., Su, H., Trentmann, J., Simmel, M., Rose, D., Gunthe, S. S., et al. (2009). Aerosol- and updraft-limited regimes of cloud droplet formation: influence of particle number, size and hygroscopicity on the activation of cloud condensation nuclei (CCN). _Atmospheric Chemistry and Physics_ , _9_ (18), 7067–7080. https://doi.org/10.5194/acp-9-7067-2009 

Rogers, R., & Yau, M. K. (1996). _A short course in cloud physics_ . Elsevier. Retrieved from https://www.elsevier.com/ books/a-short-course-in-cloud-physics/yau/978-0-08-057094-5 

- Romps, D. M. (2017). Exact expression for the lifting condensation level. _Journal of the Atmospheric Sciences_ , _74_ (12), 3891–3900. https:// doi.org/10.1175/jas-d-17-0102.1 

9 of 10 

ZHENG ET AL. 

**Geophysical Research Letters** 

10.1029/2020GL091881 


Romps, D. M., & Vogelmann, A. M. (2017). Methods for estimating 2D cloud size distributions from 1D observations. _Journal of the Atmospheric Sciences_ , _74_ (10), 3405–3417. https://doi.org/10.1175/jas-d-17-0105.1 

Rosenfeld, D. (2014). Climate effects of aerosol-cloud interactions. _Science_ , _1247490_ (379), 343. https://doi.org/10.1126/science.1247490 Rosenfeld, D., Fischman, B., Zheng, Y., Goren, T., & Giguzin, D. (2014). Combined satellite and radar retrievals of drop concentration and CCN at convective cloud base. _Geophysical Research Letters_ , _41_ (9), 3259–3265. https://doi.org/10.1002/2014gl059453 

Rosenfeld, D., Zheng, Y., Hashimshoni, E., Pöhlker, M. L., Jefferson, A., Pöhlker, C., et al. (2016). Satellite retrieval of cloud condensation nuclei concentrations by using clouds as CCN chambers. In _Proceedings of the national academy of sciences_ . 201514044. https://doi. org/10.1073/pnas.1514044113 

Rosenfeld, D., Zhu, Y., Wang, M., Zheng, Y., Goren, T., & Yu, S. (2019). Aerosol-driven droplet concentrations dominate coverage and water of oceanic low-level clouds. _Science_ , _363_ (6427), eaav0566. https://doi.org/10.1126/science.aav0566 

Seinfeld, J. H., Bretherton, C., Carslaw, K. S., Coe, H., DeMott, P. J., Dunlea, E. J., et al. (2016). Improving our fundamental understanding of the role of aerosol−cloud interactions in the climate system. _Proceedings of the National Academy of Sciences of the USA_ , _113_ (21), 5781–5790. https://doi.org/10.1073/pnas.1514043113 

Stevens, B. (2006). Bulk boundary-layer concepts for simplified models of tropical dynamics. _Theoretical and Computational Fluid Dynamics_ , _20_ (5–6), 279–304. https://doi.org/10.1007/s00162-006-0032-z 

- Stevens, B. (2007). On the growth of layers of nonprecipitating cumulus convection. _Journal of the Atmospheric Sciences_ , _64_ (8), 2916–2931. https://doi.org/10.1175/jas3983.1 

Stull, R. B. (2012). _An Introduction to Boundary Layer Meteorology_ (Vol. 13). Springer Science & Business Media. Retrieved from https:// www.springer.com/gp/book/9789027727688#otherversion=9789027727695 

- Teschke, G., & Lehmann, V. (2017). Mean wind vector estimation using the velocity-azimuth display (VAD) method: an explicit algebraic solution. _Atmospheric Measurement Techniques_ , _10_ (9), 3265. https://doi.org/10.5194/amt-10-3265-2017 

- Twomey, S. (1959). The nuclei of natural cloud formation part II: The supersaturation in natural clouds and the variation of cloud droplet concentration. _Geofisica pura e applicata_ , _43_ (1), 243–249. https://doi.org/10.1007/bf01993560 

- van Stratum, B. J. H., Vilá-Guerau de Arellano, J., van Heerwaarden, C. C., & Ouwersloot, H. G. (2014). Subcloud-layer feedbacks driven by the mass flux of shallow cumulus convection over land. _Journal of the Atmospheric Sciences_ , _71_ (3), 881–895. https://doi.org/10.1175/ jas-d-13-0192.1 

Zhang, Y., & Klein, S. A. (2013). Factors controlling the vertical extent of fair-weather shallow cumulus clouds over land: Investigation of diurnal-cycle observations collected at the ARM Southern Great Plains site. _Journal of the Atmospheric Sciences_ , _70_ (4), 1297–1315. https://doi.org/10.1175/jas-d-12-0131.1 

- Zheng, Y. (2019). Theoretical understanding of the linear relationship between convective updrafts and cloud-base height for shallow cumulus clouds. Part I: Maritime conditions. _Journal of the Atmospheric Sciences_ , _76_ (8), 2539–2558. https://doi.org/10.1175/JAS-D-18-0323.1 

- Zheng, Y., & Rosenfeld, D. (2015). Linear relation between convective cloud base height and updrafts and application to satellite retrievals. _Geophysical Research Letters_ , _42_ (15), 6485–6491. https://doi.org/10.1002/2015gl064809 

- Zheng, Y., Rosenfeld, D., & Li, Z. (2015). Satellite inference of thermals and cloud-base updraft speeds based on retrieved surface and cloud-base temperatures. _Journal of the Atmospheric Sciences_ , _72_ (6), 2411–2428. https://doi.org/10.1175/jas-d-14-0283.1 

- Zheng, Y., Rosenfeld, D., & Li, Z. (2016). Quantifying cloud base updraft speeds of marine stratocumulus from cloud top radiative cooling. _Geophysical Research Letters_ , _43_ (21). https://doi.org/10.1002/2016gl071185 

- Zheng, Y., Sakradzija, M., Lee, S.-S., & Li, Z. (2020). Theoretical understanding of the linear relationship between convective updrafts and cloud-base height for shallow cumulus clouds. Part II: Continental conditions. _Journal of the Atmospheric Sciences_ , _77_ (4), 1313–1328. https://doi.org/10.1175/jas-d-19-0301.1 

## **References From the Supplementary Material** 

Donner, L. J., O'Brien, T. A., Rieger, D., Vogel, B., & Cooke, W. F. (2016). Are atmospheric updrafts a key to unlocking climate forcing and sensitivity? _Atmospheric Chemistry and Physics_ , _16_ (20), 12983–12992. https://doi.org/10.5194/acp-16-12983-2016 

Endo, S., Zhang, D., Vogelmann, A. M., Kollias, P., Lamer, K., Oue, M., et al. (2019). Reconciling differences between large-eddy simulations and Doppler lidar observations of continental shallow cumulus cloud-base vertical velocity. _Geophysical Research Letters_ , _46_ (20), 11539–11547. https://doi.org/10.1029/2019GL084893 

Guo, H., Liu, Y., Daum, P. H., Senum, G. I., & Tao, W.-K. (2008). Characteristics of vertical velocity in marine stratocumulus: comparison of 

large eddy simulations with observations. _Environmental Research Letters_ , _3_ (4), 045020. https://doi.org/10.1088/1748-9326/3/4/045020 Gustafson, W. I., Jr, Vogelmann, A. M., Li, Z., Cheng, X., Dumas, K. K., Endo, S., et al. (2020). The large-eddy simulation (LES) atmospheric radiation measurement (ARM) symbiotic simulation and observation (LASSO) activity for continental shallow convection. _Bulletin of the American Meteorological Society_ , _101_ (4), E462–E479. https://doi.org/10.1175/bams-d-19-0065.1 

Gustafson, W. I., Vogelmann, A. M., Cheng, X., Endo, S., Krishna, B., Li, Z., et al. (2017). _Recommendations for the implementation of the LASSO workflow_ . Retrieved from https://www.arm.gov/publications/programdocs/doe-sc-arm-17-031.pdf 

Khairoutdinov, M. F., & Randall, D. A. (2003). Cloud resolving modeling of the ARM summer 1997 IOP: Model formulation, results, uncertainties, and sensitivities. _Journal of the Atmospheric Sciences_ , _60_ (4), 607–625. https://doi.org/10.1175/1520-0469(2003)060%3C0607 :CRMOTA%3E2.0.CO;2 

Morrison, H., Curry, J., & Khvorostyanov, V. (2005). A new double-moment microphysics parameterization for application in cloud and climate models. Part I: Description. _Journal of the Atmospheric Sciences_ , _62_ (6), 1665–1677. https://doi.org/10.1175/JAS3446.1 

Skamarock, W. C., Klemp, J. B., Dudhia, J., Gill, D. O., Barker, D. M., Duda, M. G., et al. (2008). A description of the advanced research WRF version 3. In _Paper presented at the NCAR tech. Note NCAR/TN-475+ STR_ . https://doi.org/10.5065/D68S4MVH 

10 of 10 

ZHENG ET AL. 

