# Estimating the decoupling degree of subtropical marine stratocumulus decks from satellite

Zheng, Y., D. Rosenfeld, and Z. Li (2018). *Geophysical Research Letters*, 45(22), 12,560–12,568. https://doi.org/10.1029/2018GL078382

> Converted automatically from the published PDF (https://youtongzheng.github.io/files/papers/P07_2018_Zheng_GRL.pdf) for reading and for AI tools. Text and figures are complete; equations, tables, and special symbols may be garbled. Cite and check against the PDF.

---




# **<u>Geophysical Research Letters</u>** 


### **RESEARCH LETTER** 

##### 10.1029/2018GL078382 

###### **Key Points:** 

- A new satellite-based method for inferring the decoupling degree of Sc decks over subtropical oceans is proposed 

- This method is based on an empirically found relationship between the decoupling degree and the satellite-derived skewness of liquid water path 

- This method is not expected to be valid in regions where clouds are decoupled due to low-level warm advection to colder waters 

###### **Supporting Information:** 

- Supporting Information S1 

###### **Correspondence to:** 

Y. Zheng, zhengyoutong@gmail.com 

###### **Citation:** 

Zheng, Y., Rosenfeld, D., & Li, Z. (2018). Estimating the decoupling degree of subtropical marine stratocumulus decks from satellite. _Geophysical Research Letters_ , _45_ . https://doi.org/10.1029/ 2018GL078382 Received 20 APR 2018 Accepted 16 JUL 2018 Accepted article online 23 JUL 2018 

## Estimating the Decoupling Degree of Subtropical Marine Stratocumulus Decks From Satellite 


##### **Youtong Zheng**<sup>**1**</sup> **, Daniel Rosenfeld**<sup>**2**</sup> **, and Zhanqing Li**<sup>**1**</sup> 

1Earth System Science Interdisciplinary Center, University of Maryland, College Park, MD, USA, 2Institute of Earth Sciences, The Hebrew University of Jerusalem, Jerusalem, Israel 

**Abstracts** The decoupling degree of stratocumulus (Sc) decks is an important quantity dictating evolutions of Sc. In subtropical oceans, the Sc decoupling is a key intermediate process of the Sc-to-cumulus transitions, a persistent phenomenon that is not fully understood. This study introduces a new approach for estimating the degree of decoupling of subtropical Sc decks using passive satellite sensors. This method is limited to regions where Sc decks are advected over progressively warmer water. This is most common in the subtropics. The estimation concept is that decoupled Sc clouds under cold-advection conditions are fed by spreading of the tops of cumulus clouds that are coupled. The cumulus clouds constitute a much larger liquid water path over small areas, which is identified by a positive skewness of the liquid water path, a quantity measurable from high-resolution satellite data. The decoupling degree here is defined as the difference between the Sc cloud-base height and lifting condensation level that is the cumulus cloud-base height under cold-advection conditions. This concept and the satellite-based estimations are supported by ship measurements over the Northeast Pacific. One-year climatology of the satellite-inferred decoupling degree was generated over the same region, revealing a coherent pattern of offshore decoupling, consistent with previous theory and field-campaign observations. 

**Plain Language Summary** Our climate system is considerably sensitive to marine low clouds that reflect a great amount of incoming solar radiation and cool the earth. These marine clouds are intimately coupled with the underlying sea surfaces that feed moisture and energy to the clouds for sustaining them. The degree of the surface-cloud coupling (SCC) considerably influences the cloud properties, which in turn modulates the temperature of our climate system. Despite its significance to climate, the SCC degree has never been measured from satellite, the only observational tool that offers global coverage. This study addresses this long-lasting issue by developing an innovative method to estimate the SCC degree using satellite data. The validity of this method is demonstrated by validating the SCC degree estimated by this new method against _ground truth_ measurements over the Northeast Pacific. This method offers unprecedentedly new geophysical information, namely, the SCC degree that is crucial for the understanding of behavior of marine low clouds and its interactions with our climate system. This will eventually improve the accuracy with which future climate change is projected. 

#### **1. Introduction** 

> ©2018. The Authors. This is an open access article under the terms of the Creative Commons Attribution-NonCommercial-NoDerivs License, which permits use and distribution in any medium, provided the original work is properly cited, the use is non-commercial and no modifications or adaptations are made. 

Marine stratocumulus (Sc) is the most extensive and reflective cloud type, to which the climate system is sensitive (Hartmann et al., 1992; Stephens, 2005). They often occur, in a layer form, at the top of marine boundary layers (MBL) in which radiatively driven convective circulation well mixes the MBL and couples the clouds with the surface (Lilly, 1968; Wood, 2012; Zheng et al., 2016). The system is characterized by a vertically uniform distribution of moist-conserved quantities (e.g., equivalent potential temperature and total water mixing ratio) from the surface to the capping inversion bottom. The decoupling of the coupled surface-Sc system is a process by which the Sc decks are separated from the surface. The decoupling features a stratification of moist-conserved quantities, leading to a two-layer structure of MBL: a radiatively driven Sc-containing layer and a surface mixed layer. These two layers, each of which is well mixed, are separated by a stable layer. The decoupling could be driven by a number of factors that fall into two categories: (1) those reducing the proportional strength of radiatively driven turbulence relative to a certain depth of MBL and (2) those stabilizing the subcloud layer. The former is exemplified by the daytime insolation that heats the cloud layer and reduces the cloud-top radiative cooling to the extent that the generated turbulence is no longer vigorous enough for maintaining a well-mixed MBL. Similarly, if a Sc-capped MBL is deepened, usually by entrainment of free-tropospheric air, to an extent that even the strongest radiatively driven turbulence cannot mix 

ZHENG ET AL. 

1 

**Geophysical Research Letters** 

10.1029/2018GL078382 

through such a deep MBL, decoupling occurs (Bretherton & Wyant, 1997). The second decoupling regime is associated with the stabilization of subcloud layer. Processes such as precipitation (Nicholls, 1984) and horizontal warm temperature advection (Stevens et al., 1998) could induce such stabilization and decoupling. 

The decoupling degree of Sc decks has been considered as an important quantity dictating evolutions of Sc decks. In subtropical oceans, the decoupling marks the first stage for the transitions of coastal overcast Sc decks to downstream cumulus (Cu) clouds, a robust pattern of cloud climatology that fuels a large number of studies during the past decades (e.g., Albrecht et al., 1995; Bretherton & Wyant, 1997; Sandu & Stevens, 2011; Stevens, 2000). The decoupling observations are mostly limited to ship- or aircraft-borne measurements (Albrecht et al., 1995; Jones et al., 2011; Zuidema et al., 2009). Satellite observations remain scant. The first attempt was made by Wood and Bretherton (2004) who estimate the decoupling degree of Sctopped MBLs by assuming a certain MBL structure. Their estimations, however, lack systematic ground-based validations. In addition, their methodology relies heavily on reanalysis data (six out of nine inputs are from reanalysis) and therefore may not be considered as a satellite-based approach but a simple model that ingests satellite data as part of the input. With the presence of active satellite sensors, Luo et al. (2016) use the aerosol lidar backscattering from Cloud-Aerosol Lidar and Infrared Pathfinder Satellite Observations to infer the MBL top and the height of surface mixing layer, which combined to offer the decoupling degree of MBL. Their method, however, only works for cloud-free MBLs, whereas cloudy MBLs are of most interest. Also, a narrow swath of the Cloud-Aerosol Lidar and Infrared Pathfinder Satellite Observations considerably limits its spatial coverage. 

In this study, we introduce a new approach for estimating the degree of decoupling of Sc decks using passive satellite sensor data. This method is limited to regions where Sc decks are advected over progressively warmer sea surfaces, as typical to the subtropics. The only input for this method is the skewness of liquid water path (LWP). The concept for this method will be elaborated in the next section, followed by a case study and statistical analysis from the Marine Atmospheric Radiation Measurement (ARM) Global Energy and Water Cycle Experiment-Cloud System Study-Pacific Cross-section Intercomparison Investigation of Clouds (MAGIC) field campaign (Lewis & Teixeira, 2015) to illustrate its utility. A year-long climatology of the satellite-inferred decoupling degree of Sc decks over the Northeast Pacific will be presented to demonstrate the robustness of this method. Finally, we will discuss the applicability of this method to other regions, followed by a conclusion. 

#### **2. The Estimation Concept** 

The estimation concept is illustrated in Figure 1. In a well-mixed MBL (Figure 1a), the LWP follows a normal distribution (Wood & Hartmann, 2006). When the Sc decks become decoupled, a thermodynamic stratification occurs, which detaches the bases of Sc deck from the surface mixed layer whose depth is approximated by the lifting condensation level (LCL; red dashed lines). Under conditions of cold advection, such as in subtropics, such a two-layer structure of decoupling is unsteady. The progressively warmed sea surface offers thermodynamic settings conducive for the formation of Cu clouds that penetrate through the weakly stable layer, feeding moisture to the previously decoupled Sc decks (Figure 1b). These geometrically thicker Cu clouds contain more liquid water, rendering the probability density function (PDF) of LWP positively skewed (Figure 1b). Note that such a Cu-fed Sc regime, as a whole, could still be considered as coupled with the surfaces due to the Cu feeding (Martin et al., 1995; M. A. Miller & Albrecht, 1995). Such a cloud-surface coupling, however, is intermittent and local, and its strength is markedly weaker than that in well-mixed MBLs (Zheng et al., 2018). In the context of this study, we consider the decoupling degree as a system-wide integrated quantity. In this sense, while Cu clouds locally couple a certain fraction of the Sc system, the vast majority of the Sc decks still remain decoupled. As the MBL further deepens, Sc decks become increasingly decoupled from the surface (Bretherton & Wyant, 1997; Wood & Bretherton, 2004). This leads to deeper Cu clouds with larger LWP that feed the Sc decks, thus further skewing the LWP PDF (Figure 1c). 

Such an increase in LWP skewness with decoupling degree of Sc decks should be a gradual process. The decoupling degree could be quantified as the difference between the Sc base height ( _z_ b_sc) and LCL height ( _z_ LCL). The larger the difference is, the fewer and the deeper the Cu clouds are, and the more skewed the PDF of LWP is. Thus, the spectrum of the decoupling degree should match the spectrum of LWP skewness to a certain extent. One extreme situation is a deep MBL capped by strongly decoupled Sc where only a small 

ZHENG ET AL. 

2 

**Geophysical Research Letters** 

10.1029/2018GL078382 


![Figure on page 3](https://youtongzheng.github.io/files/papers/md/P07_2018_Zheng_GRL/p3-02.png)


**Figure 1.** Cartoons illustrating the linkages between the decoupling degree of stratocumulus decks and the skewness of LWP PDF for (a) coupled, (b) weakly coupled, and (c) strongly decoupled marine boundary layers. The dashed red lines mark the LCL. LCL = lifting condensation level; LWP = liquid water path; PDF = probability density function. 

population of deep cloud elements feeds the thin Sc anvils. The cumuli could be so vigorous to break up the Sc decks through efficient entrainment drying. Thin Sc anvils will be dissipated faster than the deep cloud elements, and thus, the LWP skewness should still remain large. Therefore, the decoupling-skewness relationship could hold even after the Sc decks start to break up. The relationship ceases when the Sc anvils are mostly dissipated and cumuliform clouds become dominant. 

#### **3. Data and Methodology** 

##### **3.1. Data** 

We use 6-month-long ship observations (2012–2013) made during the MAGIC field campaign. A commercial ship Horizon _Spirit_ that carries U.S. Department of Energy ARM Program Mobile Facility 2 instruments made round trips between Los Angeles, California, and Honolulu, Hawaii. Cloud base heights were measured from a ship-borne ceilometer. A Ka-band ARM Zenith Radar (KAZR), which detects hydrometeors in the atmospheric column, was used to characterize cloud boundaries and their evolutions. Vertical structures of MBL thermodynamics are from radiosondes launched four times per day. Inversion base height ( _zi_ ) were determined by finding the altitude where the temperature inversion is the strongest below 3 km. Standard surface meteorological measurements include the near-surface air temperature and relative humidity, which are used to compute the _z_ LCL based on Epsy’s formula (Bohren & Albrecht, 1998). 

Two sets of satellite LWP data sets are used: the Fifteenth Geostationary Operational Environmental Satellite (GOES-15) cloud product generated by National Aeronautics and Space Administration Langley center and the Aqua MODerate-resolution Imaging Spectroradiometer (MODIS) level-2 cloud optical and microphysical product (Platnick et al., 2017). The spatial resolutions are 4 and 1 km for GOES-15 and MODIS, respectively. LWP is calculated as LWP = <u>59</u><sup>ρw</sup><sup>_re_τ,whereρw,</sup><sup>_re_,andτrepresenttheliquidwaterdensity,cloudeffective</sup> radius at 3.7 μm, and cloud optical depth, respectively. A weakness of the LWP derived by this bispectral solar reflectance method is that the pixel-level LWP estimate becomes biased when a cloud field becomes more cumuliform-like (Lebsock & Su, 2014; D. J. Miller et al., 2016). However, the relative error from pixel to pixel, which plays a more important role in influencing the skewness, is likely to be much smaller. 

##### **3.2. Decoupling Measure** 

We use the difference between ceilometer-measured _z_ b_sc and _z_ LCL as a metric for decoupling: 

ZHENG ET AL. 

3 

**Geophysical Research Letters** 

10.1029/2018GL078382 

##### Δ _z_ sc ¼ _<u>z</u>_ b sc<sup>~~�~~</sup><sup>_<u>z</u>_</sup> LCL<sup>_;_</sup> 

where the overbar represents an average over a group of samples. This metric has been widely used to quantify the decoupling degree of subtropical Sc decks (Jones et al., 2011; Zheng et al., 2016; Zhou et al., 2015). The limitation of this metric is that it becomes less valid when the cloud fraction (CF) reduces to the degree that the ground-based samplings are no longer representative of the entire broken cloud fields. To overcome this limitation, McGibbon and Bretherton (2017) found that Sc cloud base, if present, could be well approximated by the LCL calculated using thermodynamic quantities at the height of 0.7 _zi_ , which is denoted as _z_ LCL0.7 _zi_ . This quantity, however, is only available during the times of sounding and may incur additional uncertainties due to sampling limitations of single-point radiosondes. To reconcile the respective limitations, we use the _z_ LCL0.7 _zi_ to calculate the Δ _z_ sc only when a full spectrum of CF is considered. In other conditions with CF _>_ 50%, which is the main focus of this study, we keep using the original metric. 

This study is targeted at stratiform Sc decks, but, as was discussed; decoupled Sc decks often coexist with Cu clouds underneath them. These Cu are hypothesized to be coupled (Figure 1). To test this hypothesis, we quantify the coupling state of the underlying Cu by comparing the cloud-base heights of Cu clouds ( _z_ b_cu) to the _z_ LCL. Here we use the lowest 5% of ceilometer-measured cloud base heights in a time window of ship measurements (e.g., 3 hr) to approximate the _z_ b_cu. The coupling state of the Cu clouds is thus defined as: 


<!-- Start of picture text -->
Δ z cu ¼  z b cu � z LCL :<br><!-- End of picture text -->

#### **4. Results** 

##### **4.1. A Case Study** 

We start with a case study to illustrate the underlying mechanism of Sc decoupling process and how it is related to LWP skewness. Figure 2a shows a height-time image of KAZR radar profiling vertical structures of Sc decks along the track of the _Spirit_ ship from 20 universal time coordinated, 3 August to 24 universal time coordinated, 5 August 2013. During this period, the ship moved offshore from near-coastal regions. Segments of daytime/night are marked by the white/gray shadings in Figure 2h. At the beginning, the Sc decks were coupled with the surfaces as seen from a close match between ceilometer-measured cloud bases (black points) and LCL (red points). The corresponding GOES scenes of LWP (Figures 2b and 2c) show extensive cloud sheets with certain degrees of cellular feature. At around 15 hr, decoupling starts to occur as seen from a gradual diverge of cloud bases from the LCL. In the meantime, Cu clouds emerge. They extend from the LCL to the bases of the decoupled Sc decks and penetrate into the capping inversion, elevating the cloud tops relative to the surroundings and increasing precipitation as indicated by columns of large values of KAZR backscatter (marked by the red arrows). Such a feature of Cu-fed Sc regimes is visible from the satellite scene (Figure 2d) that presents distinct cellular patterns: groups of high-LWP cloud cells surrounded by low-LWP ones. Six hours later, the insolation-induced reduction of convection accumulates to the extent that the Sc decks become considerably thinner, as seen from the radar image at ~30 hr. This behavior is also reflected in the satellite image (Figure 2e) showing considerably lower values of LWP and smaller Cu-feeding regions (LWP _>_ 300 g/m<sup>2</sup> ) than 6 hr ago. As the nighttime comes, the cloud top radiative cooling strengthens. On one hand, the enhanced convection increases the moisture supply via allowing more Cu clouds to develop for feeding the Sc decks. This is indicated by the radar image showing a more frequent occurrence of precipitation and also by the satellite image in the next morning (Figure 2f) showing larger fraction of clouds with high LWP values. On the other hand, the strong convection facilitates cloud-top entrainment, leading to a much deepened and more decoupled MBL. This eventually breaks up the Sc decks (Figure 2g). 

The entire decoupling process is accompanied with an overall trend of increased ship-measured decoupling degree Δ _z_ sc (black lines in Figure 2h) and increased skewness of GOES-derived LWP (SLWP, blue line in Figure 2h). Although the SLWP decreases after the Sc decks start to break up (after ~50 hr), which is not a common behavior as will be seen later, the value of SLWP still remains large relative to the coupled Sc. 

##### **4.2. Statistical Analysis** 

Figure 3a shows the SLWP, Δ _z_ sc, and Δ _z_ cu versus GOES-derived CF for a total of 151 selected cases (see supporting information S1 for case selection). Each case represents a 3-hr segment of ship observations. 

ZHENG ET AL. 

4 

**Geophysical Research Letters** 

10.1029/2018GL078382 


![Figure on page 5](https://youtongzheng.github.io/files/papers/md/P07_2018_Zheng_GRL/p5-02.png)


**Figure 2.** An example case of stratocumulus decks becoming decoupled. (a) Height-time plot of KAZR radar reflectivity starting at 20 universal time coordinated on 3 August and ending at 24 universal time coordinated on 5 August 2013. The black and red points mark the ceilometer-measured cloud-base height and calculated lifting condensation level, respectively. (b)–(g) show the 3 × 3° scenes of Geostationary Operational Environmental Satellite-derived LWP centered on ship locations at times indicated at the top of each figure. The 3-hr ship tracks are marked by thick red lines. (h) Temporal variations of _<u>z</u>_ bsc ~~�~~ _<u>z</u>_ LCL (solid black), _z_ LCL<sup>0</sup><sup>_:_7</sup><sup>_z_i</sup> � _z_ LCL , (dashed black), and skewness of LWP (solid blue) for 1.5 × 1.5° areas centered on ship locations. The white and gray shadings mark the segments of daytime and nighttime, respectively. KAZR = Ka-band Atmospheric Radiation Measurement Zenith Radar; LWP = liquid water path. 

First of all, the Δ _z_ cu (open blue rectangles) retains low values across the full spectrum of CF, indicating a ubiquitous presence of Cu clouds that are tightly coupled with the surface. We also plot, in the upper panel of Figure 3a, the ceilometer-measured CF of the coupled cloud bases (black bars) and its ratio (blue solid line) over total CF (gray bars) during a 3-hr segment. The coupled-cloud CF is determined as the percentage of cloud measurements with _z_ b_sc � _z_ LCL _<_ 0.2 km. In overcast conditions, the coupled-cloud CF (blue line) is not high ( _<_ 50%), which seems to be inconsistent with the intuition that a majority of clouds in overcast Sc should be coupled. This is because of the frequent occurrence of Cu-fed Sc (Klein & Hartmann, 1993) that often maintains extensive cloud cover despite the presence of highly decoupled Sc decks (Figure 1c). As the CF decreases, the coupled-cloud CF presents an overall decrease-then-increase trend. The initial decrease is associated with offshore decoupling. When decoupled Sc anvils dissipate, the coupled Cu clouds dominate, increasing the coupled-cloud CF. 

In addition, the reduction of CF is accompanied with a marked increase in Δ _z_ sc. This is consistent with the significant role of decoupling in breaking up the Sc decks. This trend ceases and remains flat after the CF decreases below ~50%. This threshold value corresponds to a typical CF value for open cells (Muhlbauer et al., 2014) in which these Sc are in fact the anvils. These anvils represent the most decoupled Sc. The SLWP shares a similar trend: it first increases with decreasing CF in high-CF conditions, and the increase ceases after the CF drops below ~50%. As was discussed in section 2, the SLWP as a predictor for the decoupling 

ZHENG ET AL. 

5 

**Geophysical Research Letters** 

10.1029/2018GL078382 


![Figure on page 6](https://youtongzheng.github.io/files/papers/md/P07_2018_Zheng_GRL/p6-02.png)


**Figure 3.** (a) Variations of GOES-derived SLWP for 1.5° × 1.5° satellite scenes centered on ship locations (red solid circle), ship-measured Δ _z_ sc (blue solid rectangle), and Δ _z_ cu (blue open rectangle) with the CF. Error bars represent the standard deviations in each bin. We did not plot error bars of Δ _z_ cu for clarity of presentation. The upper panel shows the ceilometermeasured CF of the coupled cloud bases (black bars) and its ratio (blue solid line) over total CF (gray bars) during a 3-hr segment. (b) Ship-measured Δ _z_ sc versus GOES-derived SLWP for cases with CF greater than 50%. Each case is color-coded by the CF. The open upward triangles mark the four MODerate-resolution Imaging Spectroradiometer cases. CF = cloud fraction; cu = cumulus; GOES = Geostationary Operational Environmental Satellite; LWP = liquid water path; sc = stratocumulus. 

should cease to be skillful after the Sc breakup proceeds to a certain extent. Here the CF of ~50% seems to be an appropriate threshold. In addition, after the CF decreases below 50%, both the surface-derived Δ _z_ sc and satellite-derived SLWP become technically more uncertain. The former is because of the greater difficulty in identifying _zi_ in weak-inversion conditions (Jones et al., 2011), and the latter is due to the insufficient number of pixels for establishing statistically robust distributions and the known problems of LWP retrieval for highly broken clouds. In either case, Sc clouds with CF _>_ 50% are most relevant for investigating the SLWP-Δ _z_ sc in the context of this study. As such, cases with CF _>_ 50% were extracted for further analysis. A direct comparison between the SLWP and Δ _z_ sc shows a remarkably tight relationship with correlation coefficient ( _R_ ) of 0.86, as shown in Figure 3b. The _y_ -intercept value of the best-fit line is close to zero, consistent with the idea that a Sc that is fully coupled with the surface follows a nonskewed PDF. There is a slight dependence of the relationship on the size of satellite scene when we vary the domain size from 0.5° × 0.5° to 2.5° × 2.5° (Table S1), but the sensitivity is weak in particular when it is greater than 1° × 1°. 

The statistically significant relationship makes SLWP a useful predictor for the extent to which Cu occurs below the Sc and thus the decoupling degree of the overlying Sc decks. As a sanity check, we use the GOES-derived SLWP to derive a 1-year climatology of the Sc decoupling degree over the Northeast Pacific Ocean (Figure 4) using the best-fit linear relationship, Δ _z_ sc = 0.15 × SLWP + 0.05, from Figure 3a. The well-known pattern of systematic offshore decoupling is robustly captured: a progressively increased degree of decoupling from nearcoastal regions equatorward to warm-sea surface temperature regions. This behavior is consistent with the _deepening-warming_ decoupling mechanism by Bretherton and Wyant (1997). 

#### **5. Discussion of the Applicability: A Fortuitous Relationship or Not?** 

The encouraging results above lead to two practical questions: (1) How is this method applied to the other passive satellite sensors and (2) Is it applicable to other subtropical oceans? The first question is motivated by the fact that the resolution the GOES-15 LWP data is 4 km, at least fourfold coarser than high-resolution satellite sensors onboard polar-orbiting satellite platforms (e.g., MODIS and Visible Infrared Imaging Radiometer Suite) that can provide much larger coverage. Thus, we survey LWP retrievals from the Aqua 

ZHENG ET AL. 

6 

**Geophysical Research Letters** 

10.1029/2018GL078382 


![Figure on page 7](https://youtongzheng.github.io/files/papers/md/P07_2018_Zheng_GRL/p7-02.png)


**Figure 4.** A climatology of the Geostationary Operational Environmental Satellite inferred Δ _z_ sc over the Northeast Pacific from October 2012 to October 2013. The black contours and arrows mark the climatological sea surface temperature (unit: Kelvin degree) and wind vectors derived from European Center for Medium Range Weather Forecasts ERA-Interim reanalysis, respectively. Estimations of Δ _z_ sc were only performed for regions with fraction of retrievals that meet criteria (solar zenith angle _<_ 70° and CF _>_ 50%) greater than 10%. 

MODIS cloud products (MYD06) with the horizontal resolution of ~1 km in nadir. The number of samples is significantly limited by the demand for a spatiotemporal match between the Aqua and the _Spirit_ ship. There are only four such cases, which are superimposed (marked by open upward triangles) in Figure 3b. These cases well fit the relationship. The high-resolution data can resolve finer cloud elements, which could make difference to either direction of tail in a LWP PDF, but its combined effect on the skewness is much less marked. To examine this idea, we perform a simple sensitivity test by degrading the 1-km MODIS data to 2- and 4-km for two representative cases (an overcast closed cell and an open cell). Little sensitivity is noticed (Figures S1 and S2). 

Regarding to the second question, there are two pieces of evidence supporting the potentially wide applicability of SLWP as an effective decoupling predictor over subtropical oceans. First, the central physical mechanism, upon which this method is established, is the advection of Sc decks over progressively warmer water. This is a coherent phenomenology over subtropical oceans where equatorward advections of air toward warmer sea surface temperature are a dominant pattern (Klein & Hartmann, 1993; Wood, 2012). It has been suggested (Sandu et al., 2010; Wood & Hartmann, 2006) that the decoupling mechanisms and the resultant transition in cloudiness are shared by four major subtropical oceans. 

Second, a key linkage in the chain that relates the SLWP with the decoupling degree is the occurrence of Cu feeding. Such a Cu-feeding phenomenon has been extensively observed (e.g., Albrecht et al., 1995; Klein et al., 1995; Martin et al., 1995) and simulated by large-eddy simulations (e.g., McGibbon & Bretherton, 2017; Sandu & Stevens, 2011; Stevens, 2000; Wyant et al., 1997). Deeper Cu clouds in Cu-fed Sc regimes cause stronger precipitation. A distinct downstream increase in precipitation from the west coasts of the major continents, the same pattern with the offshore decoupling, has been identified by spaceborne radar onboard the CloudSat satellite as a robust precipitation climatology (Lebsock & L’Ecuyer, 2011; Wood et al., 2012). This indirectly supports the prevalent occurrences of Cu feeding regimes in subtropics. 

#### **6. Conclusion** 

A new satellite-based approach for inferring the decoupling degree of subtropical Sc decks is proposed. The only input quantity is the skewness of satellite-derived LWP (SLWP) on a spatial scale of 100–200 km, which is intimately related with the decoupling degree. The concept for the inference is as follows: a more decoupled Sc deck allows for deeper but fewer Cu clouds that penetrate through weakly stable subcloud layers for 

ZHENG ET AL. 

7 

**Geophysical Research Letters** 

10.1029/2018GL078382 

feeding the Sc decks, leading to a more skewed distribution of LWP. Using ship-based measurements and GOES-derived LWP during the MAGIC field campaign over the Northeast Pacific, we have found a statistically significant linear relationship ( _R_ = 0.86) between the decoupling degree, defined by the difference between the mean cloud-base heights of Sc decks and LCL, and the GOES-derived SLWP for clouds with fractional coverage greater than 50%. This simple relationship was applied for generating a 1-year climatology of satelliteinferred decoupling degree over the Northeast Pacific. The climatology captures a robust pattern of an increasing degree of decoupling away from the coast of continent, which is consistent with previous theory and observations from field campaigns. This method is limited to conditions where low-level warm temperature advection is absent because advection of clouds over colder water stabilizes the MBL and prevents Cu convection (Goren et al., 2018). In middle or high latitude, the frequent occurrence of warm temperature advection may considerably limit the application of this method. To justify this hypothesis, more extensive validations are still needed. We plan to pursue this in future work. 

###### **Acknowledgments** 

The study was supported by the NOAA’s Joint Polar Satellite System (JPSS) program and National Weather Service (NWS) program (NA15NWS4680011) and Department of Energy (DOE) Atmospheric System Research program (DE-SC0018996). The second author is supported by the Joint NSFC-ISF Research Program (41561144004). The ground-based data are available from website of ARM Climate Research Facility (www.http://www.archive.arm. gov/data). The GOES-15 cloud parameters data are obtained from the NASA Langley Cloud and Radiation Research Group (satcorps.larc.nasa.gov). The MODIS data are available from LAADS Distributed Active Archive Center (ladsweb.modaps.eosdis.nasa. gov). The authors thank David Painemal for sharing the MODIS data although they are not eventually used in this study. 

#### **References** 

- Albrecht, B. A., Bretherton, C. S., Johnson, D., Schubert, W. H., & Frisch, A. S. (1995). The Atlantic stratocumulus transition experiment—ASTEX. _Bulletin of the American Meteorological Society_ , _76_ (6), 889–904. https://doi.org/10.1175/1520-0477(1995)076 _<_ 0889:TASTE _>_ 2.0.CO;2 

- Bohren, C. F., & Albrecht, B. A. (1998). _Atmospheric thermodynamics_ . Oxford, UK: Oxford University Press. 

- Bretherton, C. S., & Wyant, M. C. (1997). Moisture transport, lower-tropospheric stability, and decoupling of cloud-topped boundary layers. _Journal of the Atmospheric Sciences_ , _54_ (1), 148–167. https://doi.org/10.1175/1520-0469(1997)054 _<_ 0148:MTLTSA _>_ 2.0.CO;2 

- Goren, T., Rosenfeld, D., Sourdeval, O., & Quaas, J. (2018). Satellite observations of precipitating marine stratocumulus show greater cloud fraction for decoupled clouds in comparison to coupled clouds. _Geophysical Research Letters_ , _45_ (10), 5126–5134. https://doi.org/10.1029/ 

- 2018GL078122 

- Hartmann, D. L., Ockert-Bell, M. E., & Michelsen, M. L. (1992). The effect of cloud type on Earth’s energy balance: Global analysis. _Journal of Climate_ , _5_ (11), 1281–1304. https://doi.org/10.1175/1520-0442(1992)005 _<_ 1281:TEOCTO _>_ 2.0.CO;2 

- Jones, C., Bretherton, C., & Leon, D. (2011). Coupled vs. decoupled boundary layers in VOCALS-REx. _Atmospheric Chemistry and Physics_ , _11_ (14), 7143–7153. https://doi.org/10.5194/acp-11-7143-2011 

- Klein, S. A., & Hartmann, D. L. (1993). The seasonal cycle of low stratiform clouds. _Journal of Climate_ , _6_ (8), 1587–1606. https://doi.org/10.1175/ 1520-0442(1993)006 _<_ 1587:TSCOLS _>_ 2.0.CO;2 

- Klein, S. A., Hartmann, D. L., & Norris, J. R. (1995). On the relationships among low-cloud structure, sea surface temperature, and atmospheric circulation in the summertime Northeast Pacific. _Journal of Climate_ , _8_ (5), 1140–1155. https://doi.org/10.1175/1520-0442(1995)008 _<_ 1140: OTRALC _>_ 2.0.CO;2 

- Lebsock, M., & Su, H. (2014). Application of active spaceborne remote sensing for understanding biases between passive cloud water path retrievals. _Journal of Geophysical Research: Atmospheres_ , _119_ , 8962–8979. https://doi.org/10.1002/2014JD021568 

- Lebsock, M. D., & L’Ecuyer, T. S. (2011). The retrieval of warm rain from CloudSat. _Journal of Geophysical Research_ , _116_ , D20209. https://doi.org/ 10.1029/2011JD016076 

- Lewis, E., & Teixeira, J. (2015). Dispelling clouds of uncertainty, _Eos. Transactions American Geophysical Union_ (Online), _96_ (BNL--1075662015-JA). 

Lilly, D. K. (1968). Models of cloud-topped mixed layers under a strong inversion. _Quarterly Journal of the Royal Meteorological Society_ , _94_ (401), 292–309. https://doi.org/10.1002/qj.49709440106 

- Luo, T., Wang, Z., Zhang, D., & Chen, B. (2016). Marine boundary layer structure as observed by A-train satellites. _Atmospheric Chemistry and Physics_ , _16_ (9), 5891–5903. https://doi.org/10.5194/acp-16-5891-2016 

- Martin, G., Johnson, D., Rogers, D., Jonas, P., Minnis, P., & Hegg, D. (1995). Observations of the interaction between cumulus clouds and warm stratocumulus clouds in the marine boundary layer during ASTEX. _Journal of the Atmospheric Sciences_ , _52_ (16), 2902–2922. https://doi.org/ 10.1175/1520-0469(1995)052 _<_ 2902:OOTIBC _>_ 2.0.CO;2 

- McGibbon, J., & Bretherton, C. (2017). Skill of ship-following large-eddy simulations in reproducing MAGIC observations across the Northeast Pacific stratocumulus to cumulus transition region. _Journal of Advances in Modeling Earth Systems_ , _9_ , 810–831. https://doi.org/10.1002/ 2017MS000924 

- Miller, D. J., Zhang, Z., Ackerman, A. S., Platnick, S., & Baum, B. A. (2016). The impact of cloud vertical profile on liquid water path retrieval based on the bispectral method: A theoretical study based on large-eddy simulations of shallow marine boundary layer clouds. _Journal of Geophysical Research: Atmospheres_ , _121_ , 4122–4141. https://doi.org/10.1002/2015JD024322 

- Miller, M. A., & Albrecht, B. A. (1995). Surface-based observations of mesoscale cumulus–stratocumulus interaction during ASTEX. _Journal of the Atmospheric Sciences_ , _52_ (16), 2809–2826. https://doi.org/10.1175/1520-0469(1995)052 _<_ 2809:SBOOMC _>_ 2.0.CO;2 

- Muhlbauer, A., McCoy, I. L., & Wood, R. (2014). Climatology of stratocumulus cloud morphologies: Microphysical properties and radiative effects. _Atmospheric Chemistry and Physics_ , _14_ (13), 6695–6716. https://doi.org/10.5194/acp-14-6695-2014 

- Nicholls, S. (1984). The dynamics of stratocumulus: Aircraft observations and comparisons with a mixed layer model. _Quarterly Journal of the Royal Meteorological Society_ , _110_ (466), 783–820. https://doi.org/10.1002/qj.49711046603 

- Platnick, S., Meyer, K. G., King, M. D., Wind, G., Amarasinghe, N., Marchant, B., et al. (2017). The MODIS cloud optical and microphysical 

products: Collection 6 updates and examples from Terra and Aqua. _IEEE Transactions on Geoscience and Remote Sensing_ , _55_ (1), 502–525. https://doi.org/10.1109/TGRS.2016.2610522 

- Sandu, I., & Stevens, B. (2011). On the factors modulating the stratocumulus to cumulus transitions. _Journal of the Atmospheric Sciences_ , _68_ (9), 1865–1881. https://doi.org/10.1175/2011JAS3614.1 

- Sandu, I., Stevens, B., & Pincus, R. (2010). On the transitions in marine boundary layer cloudiness. _Atmospheric Chemistry and Physics_ , _10_ (5), 2377–2391. https://doi.org/10.5194/acp-10-2377-2010 

- Stephens, G. L. (2005). Cloud feedbacks in the climate system: A critical review. _Journal of Climate_ , _18_ (2), 237–273. https://doi.org/10.1175/ JCLI-3243.1 

- Stevens, B. (2000). Cloud transitions and decoupling in shear-free stratocumulus-topped boundary layers. _Geophysical Research Letters_ , _27_ (16), 2557–2560. https://doi.org/10.1029/1999GL011257 

ZHENG ET AL. 

8 

**Geophysical Research Letters** 

10.1029/2018GL078382 

- Stevens, B., Cotton, W. R., Feingold, G., & Moeng, C.-H. (1998). Large-eddy simulations of strongly precipitating, shallow, stratocumulustopped boundary layers. _Journal of the Atmospheric Sciences_ , _55_ (24), 3616–3638. https://doi.org/10.1175/1520-0469(1998)055 _<_ 3616: LESOSP _>_ 2.0.CO;2 

- Wood, R. (2012). Stratocumulus clouds. _Monthly Weather Review_ , _140_ (8), 2373–2423. https://doi.org/10.1175/MWR-D-11-00121.1 

- Wood, R., & Bretherton, C. S. (2004). Boundary layer depth, entrainment, and decoupling in the cloud-capped subtropical and tropical marine boundary layer. _Journal of Climate_ , _17_ (18), 3576–3588. https://doi.org/10.1175/1520-0442(2004)017 _<_ 3576:BLDEAD _>_ 2.0.CO;2 

- Wood, R., & Hartmann, D. L. (2006). Spatial variability of liquid water path in marine low cloud: The importance of mesoscale cellular convection. _Journal of Climate_ , _19_ (9), 1748–1764. https://doi.org/10.1175/JCLI3702.1 

- Wood, R., Leon, D., Lebsock, M., Snider, J., & Clarke, A. D. (2012). Precipitation driving of droplet concentration variability in marine low clouds. _Journal of Geophysical Research_ , _117_ , D19210. https://doi.org/10.1029/2012JD018305 

- Wyant, M. C., Bretherton, C. S., Rand, H. A., & Stevens, D. E. (1997). Numerical simulations and a conceptual model of the stratocumulus to trade cumulus transition. _Journal of the Atmospheric Sciences_ , _54_ (1), 168–192. https://doi.org/10.1175/1520-0469(1997)054 _<_ 0168: NSAACM _>_ 2.0.CO;2 

- Zheng, Y., Rosenfeld, D., & Li, Z. (2016). Quantifying cloud base updraft speeds of marine stratocumulus from cloud top radiative cooling. _Geophysical Research Letters_ , _43_ , 11,407–11,413. https://doi.org/10.1002/2016GL071185 

- Zheng, Y., Rosenfeld, D., & Li, Z. (2018). The relationships between cloud top radiative cooling rates, surface latent heat fluxes, and cloud-base heights in marine stratocumulus. _Journal of Geophysical Research: Atmospheres_ , _123_ . https://doi.org/10.1029/2018JD028579 

- Zhou, X., Kollias, P., & Lewis, E. R. (2015). Clouds, precipitation, and marine boundary layer structure during the MAGIC field campaign. _Journal of Climate_ , _28_ (6), 2420–2442. https://doi.org/10.1175/JCLI-D-14-00320.1 

- Zuidema, P., Painemal, D., De Szoeke, S., & Fairall, C. (2009). Stratocumulus cloud-top height estimates and their climatic implications. _Journal of Climate_ , _22_ (17), 4652–4666. https://doi.org/10.1175/2009JCLI2708.1 

ZHENG ET AL. 

9 

