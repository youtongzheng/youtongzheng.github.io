# Climatology of cloud-top radiative cooling in marine shallow clouds

Zheng, Y., Y. Zhu, D. Rosenfeld, and Z. Li (2021). *Geophysical Research Letters*, 48(19), e2021GL094676. https://doi.org/10.1029/2021GL094676

> Converted automatically from the published PDF (https://youtongzheng.github.io/files/papers/P22_2021_Zheng_GRL.pdf) for reading and for AI tools. Text and figures are complete; equations, tables, and special symbols may be garbled. Cite and check against the PDF.

---




## **RESEARCH LETTER** 10.1029/2021GL094676 

#### **Key Points:** 

- A one-year's worth of global marine shallow single-layer cloud top radiative cooling (CTRC) is derived from satellite and reanalysis data 

- Spatial and seasonal variations of CTRC are largely reflections of changes in free-tropospheric humidity and cloud top temperature 

- A neural network model for the CTRC was trained, which substantially speeds up the retrieval while maintaining good accuracy 

#### **Supporting Information:** 

Supporting Information may be found in the online version of this article. 

#### **Correspondence to:** 

Y. Zheng, zhengyoutong@gmail.com 

#### **Citation:** 

Zheng, Y., Zhu, Y., Rosenfeld, D., & Li, Z. (2021). Climatology of cloud-top radiative cooling in marine shallow clouds. _Geophysical Research Letters_ , _48_ , e2021GL094676. https://doi. org/10.1029/2021GL094676 

Received 29 JUN 2021 Accepted 21 SEP 2021 

# **Climatology of Cloud-Top Radiative Cooling in Marine Shallow Clouds** 

### **Youtong Zheng**<sup>**1,2**</sup> **, Yannian Zhu**<sup>**3**</sup> **, Daniel Rosenfeld**<sup>**3,4**</sup> **, and Zhanqing Li**<sup>**1**</sup> 

1Earth System Science Interdisciplinary Center, University of Maryland, College Park, MD, USA, 2Now at Geophysical Fluid Dynamics Laboratory/Program in Atmospheric and Oceanic Sciences, Princeton University, Princeton, NJ, USA, 3Nanjing University, Nanjing, China, 4Hebrew University of Jerusalem, Jerusalem, Israel 

**Abstract** A one-year’s worth of near-global marine shallow single-layer cloud top radiative cooling (CTRC) is derived from a radiative transfer model with inputs from the satellite cloud retrievals and reanalysis sounding. The mean cloud top radiative flux divergence is 61 Wm<sup>−2</sup> , decomposed into the longwave and shortwave components of 73 and −11 W m<sup>−2</sup> , respectively. Equatorward of 30°N/S, the CTRC is largely a reflection of free-atmospheric specific humidity distribution: a dry atmosphere enhances CTRC by reducing downward thermal radiation. Consequently, the cooling minimizes in the “wet” tropics and maximizes in the “dry” eastern subtropics. Poleward of 30°N/S, the CTRC decreases slightly due to the colder clouds that emit less effectively. The CTRC exhibits distinctive seasonal cycles with stronger cooling in the winter and has amplitudes of order 10–20 Wm<sup>−2</sup> in stratocumulus-rich regions. The datasets were used to train a machine-learning model that substantially speeds up the retrieval. 

**Plain Language Summary** Marine low-lying clouds cool by emitting thermal radiation. The cooling is known as cloud top radiative cooling (CTRC). A change in CTRC can influence the properties of marine clouds via many avenues, ranging from altering the vertical motions of the clouds to changing the clouds' ability to reflect sunlight. Despite the importance of CTRC to the climate system, its climatological characteristics, namely how it varies with space and time, remain unknown. This work fills this knowledge gap. We generate the product of the CTRC over the global ocean using a novel satellite methodology developed in our previous work. Analyses of the data show that the spatial and temporal distributions of the CTRC are largely reflections of the atmospheric humidity: the drier the atmosphere, the stronger the cooling. As a result, the CTRC is weakest in the wet tropics and strongest in the dry eastern subtropical oceans, such as the west of California coast. We also use the CTRC data to train a machine-learning algorithm that can substantially speed up the calculation of CTRC. 

## **1. Introduction** 

Marine shallow clouds (MSC) are crucially important to the Earth’s climate because they affect both energy and water cycles. MSC cloudiness is dominated by stratocumulus decks sustained by the convection driven by cloud top radiative cooling (CTRC). An increase in CTRC destabilizes the stratocumulus-topped boundary layer, driving more intense convective circulation that substantially alter the cloud and radiative properties via many avenues (Austin et al., 1995; Bretherton & Wyant, 1997; Bretherton et al., 2007; Caldwell et al., 2005; Deardorff, 1976; Lilly, 1968; Nicholls, 1984; Stevens, 2002; Zheng et al., 2016, 2018; Zhou & Bretherton, 2019). These influences make the CTRC a crucial player in understanding the low cloud feedback, a major source of uncertainty for climate projections (Bony & Dufresne, 2005). For example, as the planet warms, the CTRC will weaken due to the enhanced down-welling thermal radiation in a more opaque atmosphere. The reduced CTRC, via weakening the boundary layer convection, thins the stratocumulus decks, leading to positive low cloud feedback. Representations of CTRC in the global climate models (GCMs) are poor because the cooling typically concentrates near the top several tens of meters of the cloud layer, which the GCMs cannot resolve. An improved representation of CTRC in a modern higher-order turbulence closure scheme in GCMs (Larson et al., 2012) can markedly improve the GCM simulations of low clouds (Guo et al., 2019). 

> © 2021. American Geophysical Union. All Rights Reserved. 

Despite the fundamental importance of CTRC, its observations have been scarce. Typical approaches are direct observations of radiative fluxes from aircraft (Bretherton, Wood, et al., 2010) or tethered balloon (Slingo 

1 of 10 

ZHENG ET AL. 

**Geophysical Research Letters** 

10.1029/2021GL094676 


et al., 1982) and indirect calculations with a radiative transfer model (RTM) with inputs from field campaign measurements (Ghate et al., 2014; Nicholls & Leighton, 1986; Wood, 2005; Zheng et al., 2016). The ensuing CTRC data are inherently highly limited in spatial and temporal coverage. Active satellite sensors have been used to estimate the radiative fluxes in the cloudy atmosphere using a RTM (Haynes et al., 2013; L'Ecuyer et al., 2008), but the vertical resolution is too coarse (240 m) to resolve the CTRC that takes place chiefly near the upper several tens of meters in MSC. A systematic analysis of the CTRC climatology over the global ocean is still lacking. 

This study aims to fill the knowledge gap of CTRC climatology. This work builds upon our previous work by Zheng et al. (2019) who proposed a new remote sensing approach for retrieving the CTRC with passive satellite data. This new methodology calculates the CTRC using an RTM with inputs from satellite-derived cloud properties and reanalysis sounding corrected by satellite-retrieved cloud top temperature. Here we used the method to generate a full year of MSC CTRC product from the Moderate Resolution Imaging Spectroradiometer (MODIS) onboard the National Aeronautics and Space Administration Aqua and Terra satellites. The data were used in two ways: studying the CTRC climatology and training a machine learning model to speed up the retrieval. 

The paper is organized as follows: Section 2 introduces satellite data and the algorithm of CTRC retrieval. Section 3 provides a theoretical background of the environmental dependence of CTRC, paving the ground for the subsequent analyses. Section 4 analyzes the climatology of CTRC in terms of spatial and temporal variabilities. Section 5 shows the machine learning of CTRC and its evaluations, followed by the conclusion in Section 6. 

## **2. Data and Methodology** 

### **2.1. Data** 

Cloud properties are obtained from the MODIS Terra/Aqua Level-1 (MxD06) and Level-2 (MxD06_L2) cloud product collection 6.1 (Platnick et al., 2015) over the global ocean in 2014. Each MODIS swath was divided into multiple 110 by 110 km scenes (∼1° by 1° at the equator). The criteria for scene selection are the same as our previous works (Cao et al., 2021; Rosenfeld et al., 2019). Scenes with single-layer liquid water clouds with cloud geometrical thickness thinner than 800 m were selected. In each scene, the retrieved cloud optical depth, cloud droplet effective radius, and cloud top temperature are averaged over cloudy pixels. Scenes poleward of 65°N or S are excluded to avoid the known problems of cloud retrievals for high solar zenith angle (Grosvenor & Wood, 2014). A total of ∼6 million valid scenes were collected. 

Vertical profiles of temperature and humidity are obtained from the National Centers for Environmental Prediction reanalysis data (Kalnay et al., 1996). The sea surface temperature ( _Ts_ ) data are from the National Oceanic and Atmospheric Administration (Reynolds et al., 2007). The reanalysis and _Ts_ data are interpolated into the geospatial center and time of each satellite scene. 

### **2.2. Retrieval Algorithm** 

We provide a high-level introduction of this algorithm to elucidate the fundamental concepts (Zheng et al., 2019). The retrieval relies on an RTM, namely the Santa Barbara DISORT Atmospheric RTM (Ricchiazzi et al., 1998) (see Text S1), with inputs from satellite-retrieved cloud parameters in combination with the reanalysis sounding (Table S1). The key merit of this algorithm is the revision of the original reanalysis profiles. It is well known that reanalysis data fail to capture the sharp inversion layer topping MSC. This causes large errors in the simulated radiative fluxes across the cloud top that are particularly sensitive to temperature inversion. We tackled this challenge by revising the reanalysis sounding in a physically coherent way. We use the satellite-retrieved cloud top temperature to reconstruct the inversion-layer sounding by assuming a 100% relative humidity in the cloud layer (see Zheng et al., 2019 for detail). 

With inputs from the revised sounding and satellite-retrieved cloud parameters, the RTM outputs the vertical profiles of radiative fluxes. We quantify the CTRC using the divergence of net radiative flux across the cloud top, denoted as _ΔF_ . The upper boundary for _ΔF_ is 100 m above the cloud top and the lower boundary is the height of the grid in the cloud layer where the radiative cooling shifts to radiative warming as one 

2 of 10 

ZHENG ET AL. 

**Geophysical Research Letters** 

10.1029/2021GL094676 


goes down to the cloud base (there is typically radiative warming layer near the cloud base). The _ΔF_ has longwave (LW) and shortwave (SW) components ( _ΔF_ LW and _ΔF_ SW). 

The retrieval error of this algorithm is ∼10% according to a systematic evaluation against the “ground truth” _ΔF_ in the northeast Pacific (Zheng et al., 2019). Such a good performance benefits from the fact that the most determinant inputs for the _ΔF_ correspond to (perhaps serendipitously) those that are better constrained by observations than other inputs. For example, the retrieved _ΔF_ is insensitive to the below-cloud sounding, but highly sensitive to the above-cloud sounding. Fortunately, sounding from space-borne infrared sounders (assimilated by the reanalysis) typically performs best for above-cloud free troposphere where the weighting function maximizes (Chazette et al., 2014; Susskind et al., 1998). 

Because Terra/Aqua satellites have fixed overpasses time of approximately 1,030 and 1,330 h local solar time, the simulated SW fluxes are biased toward the local time of observations when the incoming solar insolation is substantially larger than the daily means. To mitigate such diurnal bias, we follow L'Ecuyer et al. (2008) to correct the instantaneous SW flux by multiplying it by a correcting factor defined as the ratio of the average top-of-atmosphere insolation for the scene’s latitude and Julian day to the instantaneous top-of-atmosphere insolation. Figure S1 shows the probability density function (PDF) of the instantaneous _ΔF_ SW (red) and corrected daily mean _ΔF_ SW (green). The daily mean _ΔF_ SW is considerably smaller and more narrowly distributed than the instantaneous _ΔF_ SW, consistent with expectation. In the remainder of the manuscript, the _ΔF_ SW refers to the daily mean _ΔF_ SW unless otherwise noted. 

Note that the _ΔF_ represents cooling averaged over cloudy pixels of a satellite scene and there is no contribution from the cloud-free area. In other words, the cloudiness does not directly influence the _ΔF_ . This is important to keep in mind because some studies refer to the CTRC as the average of all pixels, both clear and cloudy (Bretherton, Uchida, & Blossey, 2010; Vial et al., 2016). Such an all-sky CTRC is not our focus although it will be discussed in Section 4.3. 

Aerosols are not included in the calculations because of the lack of aerosol vertical information from passive sensors. We consider it an insignificant issue, motivated by previous research showing the limited radiative role of aerosols compared with the influence of atmospheric thermodynamics (Haynes et al., 2013; Henderson et al., 2013). 

## **3. Conceptual Background: What Determines the CTRC?** 

To assist with interpreting the climatology analysis, we briefly discuss what drives the changes in _ΔF_ SW and _ΔF_ LW using simple illustrative formulas. The _ΔF_ LW for a single-layer cloud can be approximated as: 


<!-- Start of picture text -->
 F LW   c Tc 4   a Ta 4, (1)<br><!-- End of picture text -->

where _ɛ_ , _σ_ , and _T_ are the emissivity, the Stefan-Boltzmann constant, and emission temperature, respectively. The subscripts “ _c_ ” and “ _a_ ” stand for the cloud and the above-cloud atmosphere, respectively. The _ΔF_ LW is typically positive, meaning a divergence of radiative flux and thus a cooling. For analytical convenience, we re-arrange the Equation 1: 


<!-- Start of picture text -->
 F LW   Tc 4   c   a TTca 44  , (2)<br><!-- End of picture text -->


<!-- Start of picture text -->
For SW, we use the Schwarzschild equation to derive an illustrative formula for   F SW :<br> F SW  S  e  a  1  e  c , (3)<br> <br><!-- End of picture text -->

where _S_ stands for the incoming SW radiative flux at the top of the atmosphere, which is negative.  is a bulk measure of a layer’s ability to absorb SW energy (i.e., SW optical depth). In a clear atmosphere, its primary contribution is primarily from the water vapor whereas in a cloudy layer both cloud droplets and water vapor contribute (Li & Moreau, 1996). 

Equations 2 and 3 show several important CTRC-controlling factors. The first is the optical thickness of the free atmosphere. For LW, an optically thicker free atmosphere enhances the emissivity (  _a_ ), thereby increasing the downward radiative flux. This decreases the cooling. In the atmosphere, water vapor is the most important absorber so a more humid atmosphere favors weaker cloud top LW cooling. As evident in 

3 of 10 

ZHENG ET AL. 

**Geophysical Research Letters** 

10.1029/2021GL094676 


Equation 2, the  _a_ is coupled with the _Ta_ 4 / _Tc_ 4 that can be considered a rough measure of the atmospheric stability. In our study regions (65°S–65°N), the variability of _Ta_ 4 / _Tc_ 4 is on order of ∼10% (Figure S2), whereas the humidity-driven change in  _a_ is generally much larger (e.g., Beucler & Cronin, 2016; Zheng, 2019). This makes the atmospheric opacity a more dominant factor than the _Ta_ 4 / _Tc_ 4 . For SW, a humid free atmosphere absorbs more incoming solar radiation (a smaller _e_  _a_ ), leaving less energy for the cloud to absorb (Davies et al., 1984). So humid atmosphere weakens cloud absorption of SW radiation. This compensates for the reduced LW cooling. 

The second CTRC-controlling factor is the cloud top temperature (i.e., _Tc_ ). Colder clouds emit less effectively. Because of the low altitudes of MSC, the ratio between the _Tc_ and the sea surface temperature ( _Ts_ ) is close to 1 and has little spatial variability (Figure S3). Thus, for the convenience of intuitive understanding, one can consider the _Tc_ and _Ts_ as the same. This assumption holds for most problems of interest here. 

The third factor is the cloud liquid water path (LWP). In the LW, the  _c_ increases with the LWP (Pinnick et al., 1979) so that the LW cooling is larger for thicker clouds (Zheng et al., 2016, 2019). The degree of dependence is large for thin clouds with LWP < 50 g m<sup>−3</sup> and saturates afterward (Kazil et al., 2017). In the SW, the solar absorption also increases with the LWP (Stephens, 1978). A large LWP typically corresponds to a more humid layer, thereby enhancing the solar absorption due to the high concentration of water vapor. As a result, the  _F_ SW generally increases with LWP. This, again, leads to a cancellation for the net CTRC. The cloud droplet effective radius also alters CTRC but its contribution is much smaller (Zheng et al., 2019). 

The last influential factor is _S_ . All else being equal, more solar insolation causes stronger SW heating. The _S_ is highly correlated with the _Ts_ (thus _Tc_ ) in nature. Climatologically speaking, more solar insolation corresponds to warmer sea surfaces to maintain radiative balance. This holds in both spatial (zonal-mean meridional distribution) and temporal (seasonal cycle) senses. 

In summary, to the first order, the CTRC variation can be explained from four factors: the free-atmospheric humidity, _Tc_ , LWP, and _S_ . 

## **4. Result** 

The CTRC product shows that the _ΔF_ , _ΔF_ LW, and _ΔF_ SW have means of 61 W m<sup>−2</sup> , 73 W m<sup>−2</sup> , and −11 W m<sup>−2</sup> , respectively (Figure S1). The _ΔF_ PDF is similar to that of _ΔF_ LW, but with weaker cooling and less variability due to the compensation by _ΔF_ SW. Below we analyze the CTRC climatology in terms of spatial (Section 4.1) and temporal (Section 4.2) variations. 

### **4.1. Annual Mean** 

Figures 1a–1c show the annual-mean _ΔF_ and its LW and SW components. The _ΔF, ΔF_ LW, and _ΔF_ SW share a similar spatial pattern: the weakest cooling (or heating) in the tropics, regional peaks in the eastern subtropics adjacent to the major continents, and modest cooling/heating in the extra-tropics. Such a spatial pattern can be well explained by the free atmospheric humidity in equatorward of ∼30°N/S where the variability of _Tc_ is relatively small (Figure 1f). The specific humidity at 700 hPa ( _q700_ ) (Figure 1d) highly resembles the three CTRC variables in terms of the spatial pattern. This is consistent with the theoretical argument that drier free atmosphere enhances the cloud top LW cooling by weakening the down-welling thermal radiation (Figure 1b) and strengthens the cloud top SW heating by increasing the exposure of clouds to solar insolation (Figure 1c). The greater SW heating compensates for the greater LW cooling, but because the magnitude of the _ΔF_ SW is considerably smaller than the _ΔF_ LW, the net effect, _ΔF_ , follows the _ΔF_ LW. 

In the extra-tropics, the control of free-tropospheric humidity on the CTRC is outweighed by the influence of _Tc_ . Poleward of ∼30°N/S, the _q700_ only slightly decreases toward the poles whereas the meridional gradient of _Tc_ is significantly larger. The cold clouds in the extra-tropics weakens the _ΔF_ . As a result, the peaks of _ΔF_ does not concentrate in the extratropical oceans where the _q_ 700 is lowest but locate in the eastern subtropical basins where both the dry free atmosphere and the moderate _Tc_ favor the strong LW cooling. 

The LWP contributes little. Over most regions, the climatological LWP is large enough (>50 gm<sup>−3</sup> ) that the sensitivity of _ΔF_ LW to the LWP already saturates (Kazil et al., 2017; Zheng et al., 2016). The most illustrative 

4 of 10 

ZHENG ET AL. 

**Geophysical Research Letters** 

10.1029/2021GL094676 


![Figure on page 5](https://youtongzheng.github.io/files/papers/md/P22_2021_Zheng_GRL/p5-03.png)


**Figure 1.** Global distribution of annually averaged cloud top radiative cooling (a), its longwave (LW) (b) and shortwave (SW) components (c), specific humidity at 700 hPa (d), liquid water path (e), Marine shallow cloud (MSC)-top temperature (f), and neural-network-calculated cloud top radiative cooling (g) and its LW (h) and SW components (i). In (a), black rectangles mark regions with persistent low clouds and the locations are adopted from Klein and Hartmann (1993), with slight modifications of limiting regions within 55°N/S to avoid seasonal sampling bias. 

example is the tropical eastern Pacific Ocean where there is a band of high LWP. The local LWP peak is caused by the relatively strong convective activities that also moisten the free atmosphere, leading to large _q_ 700. The two factors oppositely change the _ΔF_ . The pattern of _ΔF_ and its components still follows the _q_ 700 whose influences dominate over the LWP. There are some footprints of LWP on the local variability of _ΔF_ LW and _ΔF_ SW such as the scattered blobs and bands of red colors near ∼60°S, but the overall spatial pattern of the _ΔF_ is controlled by the free-tropospheric humidity and _Tc_ . 


![Figure on page 5](https://youtongzheng.github.io/files/papers/md/P22_2021_Zheng_GRL/p5-06.png)


The roles of _q_ 700 and _Tc_ can be more clearly seen from the zonal-mean meridional distributions (Figure 2). Equatorward of ∼30°N/S, annual-mean CTRC monotonically increases with the latitude (Figure 2a), consistent with the _q_ 700 variation (Figure 2c). The _Tc_ also decreases with the latitude, but the decreasing rate is not rapid enough to counteract the enhancing effect of decreased _q_ 700 on the CTRC. Poleward of ∼30°N/S, the _Tc_ drops more rapidly toward the poles, whereas the _q_ 700 decreases less rapidly. As a result, the CTRC no longer has a strong dependence on latitude. 

### **4.2. Seasonal Cycle** 

The seasonal cycle manifests as the change in temperature. The temperature influences the _ΔF_ both directly (via _σTc4_ ) and indirectly (via _q_ 700 under the constraint of Clausius-Clapeyron physics), with the former opposing the latter. The vapor effect dominates, suggested by Figure 2. The _ΔF_ is stronger in the winter because of the low specific humidity (favoring the strong cooling) despite the lower temperature (not favoring strong cooling). The determinant control of atmospheric humidity is more clearly seen by the seasonally varying _ΔF_ being in phase with the _q_ 700 (Figure 2c), both shifting with the seasonal movement of the solar insolation. 

**Figure 2.** Zonal-mean meridional variations of cloud top radiative cooling (a), cloud top temperature (b), and specific humidity at 700 hPa (c) for the annual mean (blue) and boreal summer (orange) and winter months (green). 

5 of 10 

ZHENG ET AL. 

**Geophysical Research Letters** 

10.1029/2021GL094676 


![Figure on page 6](https://youtongzheng.github.io/files/papers/md/P22_2021_Zheng_GRL/p6-03.png)


**Figure 3.** Seasonal cycle of cloud top radiative cooling for selected regions marked in Figure 1g (a). The numbers shown in the legend are the amplitudes of the seasonal cycle. (b–i) show the specific humidity profiles of the boreal summer and winter months for the eight selected regions. The plus symbols mark the cloud tops. 

We further look at specific regions with frequent occurrence of stratocumulus decks: Northeast pacific (NEP), Northeast Atlantic (NEA), North Pacific (NP), North Atlantic (NA), Southeast Pacific (SEP), Southeast Atlantic (SEA), Southeast Indian Ocean (SEI), and Southern Ocean (SO). The locations of these regions are marked by rectangles in Figure 1a. Figure 3 shows the seasonal cycles of _ΔF_ , along with the specific humidity profiles in boreal summer (June, July, and August) and winter (December, January, and February), for these regions. All regions show distinctive seasonal cycles with stronger cooling in the winter when the atmosphere is drier. The magnitudes are smallest over the subtropical Pacific oceans (NEP, 10 Wm<sup>−2</sup> , and SEP, 11 Wm<sup>−2</sup> ) and largest over northern mid-latitudes (NP, 20 Wm<sup>−2</sup> , and NA, 22 Wm<sup>−2</sup> ). There are two reasons for the larger amplitudes in the northern mid-latitudes. First, the temperature and thus _q_ experience more distinctive seasonal cycles in the mid-latitudes than the subtropics. Second, the response of LW cooling to the humidity of the overlying atmosphere is non-linear. The increase of the CTRC with the atmospheric desiccation is more rapid in a dry atmosphere than in a humid atmosphere (Zheng, 2019). The mid-latitudes are drier than the subtropics. Note that the cloud top height is another influential factor for the CTRC because for a given humidity profile the total water vapor path in the free troposphere is necessarily decreased if the clouds are higher, which enhances the cooling. In the northern mid-latitudes, cloud tops are higher in the summer probably due to the relatively stronger convection propelled by warmer sea surface (Figures 3d and 3e). This enhances the summertime CTRC, somewhat damping the humidity-driven seasonal cycle. 

6 of 10 

ZHENG ET AL. 

**Geophysical Research Letters** 

10.1029/2021GL094676 


Interestingly, the SO experiences a markedly smaller degree of seasonal cycle (15 Wm<sup>−2</sup> ) than its counterparts in the northern hemisphere (NA and NP). The moisture profiles of SO (Figure 3i) show only a slight increase in the moisture in the austral summer. This seems consistent with previous studies documenting a lack of seasonal cycle for SO MSC properties (Huang et al., 2012; Muhlbauer et al., 2014). Note that samples are selected for the single-layer MSC only. In mid-latitudes, such a cloud regime typically occurs in the cold sector of mid-latitude cyclones, causing a sampling bias toward these regions. This sampling bias may be responsible for the lack of seasonal variation. To confirm this idea, needed is investigating the complex coupling between the low clouds, atmospheric thermodynamics, and synoptic dynamics, which is beyond the scope of this study. 

### **4.3. All-Sky CTRC** 

The _ΔF_ spatial distribution resembles that of the cloudiness of marine stratocumulus (Figure 4a in Wood, 2012): the cloudiness peaks in the eastern subtropics, minimizes in the tropics and western sides of the major ocean basins, and has moderate values in the extra-tropics. This resemblance is expected because the convective circulation in the stratocumulus is primarily driven by the CTRC. Without sufficiently strong CTRC, the stratocumulus decks cannot last long. From a more mechanistic perspective, general circulation sets up conditions that favor both the formation of stratocumulus decks and strong CTRC. For example, the tropical general circulation sets up statically stable lower troposphere in the subtropics, favoring the occurrence of persistent stratocumuli (Klein & Hartmann, 1993; Wood, 2012). Moreover, the general circulation dries out the subtropics via transporting moisture to the tropics where most of the moisture is lost to precipitation. The dryness in the subtropics leads to strong CTRC. 

The rough correspondence between CTRC and MSC cloudiness can be used to explain the spatial pattern of all-sky CTRC (Figure S4), computed as the multiplication of the two. There is a substantial contrast between the eastern subtropics and the tropics. The all-sky CTRC in eastern subtropics and mid-latitudes remain as large as >50 Wm<sup>−2</sup> due to the large cloud coverage (annual mean of 40–60%) whereas tropical oceans have all-sky CTRC of only a few W m<sup>−2</sup> largely caused by the small shallow cloud coverage. 

## **5. Machine Learning the CTRC** 

The major limitation of this CTRC retrieval algorithm is its reliance on running an RTM that is computationally expensive. To address this issue, we propose to use machine learning. Machine learning has been widely used in radiative transfer modeling (e.g., Krasnopolsky et al., 2010; Ukkonen et al., 2020). Among the machine learning algorithms, the artificial neural network (NN) is of particular interest because of its advantage of low computational cost: once it is trained, it is computationally efficient. This strength makes it suited to our needs. 

The NN used in this study is based on the Python library Keras from TensorFlow (see Text S2 for detail). Table S1 lists the input and output variables. We use half of the MODIS data (∼3 million) for training and the remaining half for validation. It takes the trained model less than 10 s to computes the CTRC for ∼3 million validation data points. As a comparison, the original algorithm based on the RTM requires more than a half year on a single regular Central Processing Unit. 

Figures 4a–4c shows the validations of the NN-predicted CTRC variables. The agreements are overall excellent. There is a certain degree of scattering but the number of scattered samples is small (yellowish area). Most cases concentrate near the one-to-one line. The major source of error stems from the discretization of the RTM, which can induce random fluctuations when extracting the _ΔF_ from the profiles of radiative fluxes. This is particularly so for geometrically shallow clouds whose depth is comparable to the model vertical grid size of 50 m. Such randomness may reduce the NN learning accuracy given the deterministic nature of the NN. This can be demonstrated by the better performance of the NN for the LW cloud radiative effect (Figure 4d), a parameter that is height-independent. The performance is slightly poorer for _ΔF_ SW than _ΔF_ LW, consistent with a more complex radiation physics in the SW. As expected, the NN-predicted global CTRC climatology well agrees with the “truth” one (Figures 1g–1i) despite a slight overestimation of CTRC in the hemispheric winter when the atmosphere is the driest (Figure S5). 

7 of 10 

ZHENG ET AL. 

**Geophysical Research Letters** 

10.1029/2021GL094676 


![Figure on page 8](https://youtongzheng.github.io/files/papers/md/P22_2021_Zheng_GRL/p8-03.png)


**Figure 4.** Validation of the neural network prediction against the “truth” from MOIDS retrieval for the instantaneous cloud top radiative cooling (a), its longwave (LW) (b) and shortwave (SW) components (c), and the LW cloud radiative effect (d). 

## **6. Conclusion** 

We generate a one-year climatology of CTRC and its longwave and shortwave components for global (except poleward of 65°N/S) MSCs using a RTM with inputs of cloud properties from MODIS in combination with reanalysis sounding revised by MODIS-retrieved cloud top temperature. The CTRC retrieval algorithm was developed in our previous study (Zheng et al., 2019). Analyses of the spatial and temporal distributions of the CTRC yield the following findings: 

1.  The global mean cloud top radiative flux divergence ( _ΔF_ ) is −61 W m<sup>−2</sup> , decomposed into the LW cooling of −73 W m<sup>−2</sup> and SW heating of 11 W m<sup>−2</sup> . The _ΔF_ is largely a reflection of the LW cooling. 

2.  The _ΔF_ has a strong latitudinal dependence with a cooling minimum in the tropics. The cooling increases with the latitude until ∼30°N or S. The increase in cooling is primarily driven by the increasing dryness of the free atmosphere that reduces the down-welling LW flux. The cooling peaks in the subtropical eastern ocean under the downward branches of the Hadley circulation. Poleward of 30°N or S, the cooling decreases slightly, primarily due to the colder temperature that weakens the cloud’s outgoing thermal emission. 

3.  The CTRC exhibits distinctive seasonal cycles, with amplitudes of the order 10–20 W m<sup>−2</sup> . The cooling maximizes during the winter when the atmospheric specific humidity is low, which favors the cooling. 

4.  The CTRC spatial patterns resemble the marine stratocumulus cloudiness. The resemblance leads to a substantial contrast in all-sky CTRC (cloudiness multiplying the CTRC) between the eastern subtropics and the tropics, with the latter having values of only a few W m<sup>−2</sup> . 

Finally, we examine the potential of machine learning in speeding up the CTRC retrieval. Trained by the half-year’s worth of CTRC datasets with a sample size of ∼3 million and validated against the other half, the NN model exhibits a satisfactory performance with the absolute retrieval error of ∼6%. The NN model speeds up the radiative-transfer-model-based retrieval by the order of million times. This will enable generations of much larger CTRC datasets, useful for future more comprehensive research. 

8 of 10 

ZHENG ET AL. 

**Geophysical Research Letters** 

10.1029/2021GL094676 


## **Data Availability Statement** 

The MODIS data are from the NASA Goddard Space Flight Center's Level-1 and Atmosphere Archive & Distribution System Distributed Active Archive Center (https://ladsweb.modaps.eosdis.nasa.gov/missions-and-measurements/science-domain/modis-L0L1/). NCEP reanalysis data are collected from the NCAR Research Data Archive (https://rda.ucar.edu/datasets/ds083.2/). NOAA sea surface temperature data are obtained from the NOAA Physical Sciences Laboratory Data Archive (https://psl.noaa.gov/data/gridded/data.noaa.oisst.v2.highres.html). The CTRC data are available at https://zenodo.org/record/5218655. The code used to reproduce the results and the neural network model are available at https://zenodo.org/ record/5218625. 

#### **Acknowledgments** 

This study is supported by the Department of Energy (DOE) Atmospheric System Research program (DE-SC0018996). The authors thank two anonymous reviewers for their constructive comments. 

## **References** 

Austin, P. H., Siems, S., & Wang, Y. (1995). Constraints on droplet growth in radiatively cooled stratocumulus clouds. _Journal of Geophysical Research: Atmospheres_ , _100_ (D7), 14231–14242. https://doi.org/10.1029/95jd01268 

Beucler, T., & Cronin, T. W. (2016). Moisture-radiative cooling instability. _Journal of Advances in Modeling Earth Systems_ , _8_ (4), 1620–1640. https://doi.org/10.1002/2016ms000763 

Bony, S., & Dufresne, J. L. (2005). Marine boundary layer clouds at the heart of tropical cloud feedback uncertainties in climate models. _Geophysical Research Letters_ , _32_ (20), L20806. https://doi.org/10.1029/2005gl023851 Bretherton, C. S., Blossey, P. N., & Uchida, J. (2007). Cloud droplet sedimentation, entrainment efficiency, and subtropical stratocumulus albedo. _Geophysical Research Letters_ , _34_ (3), L03813. https://doi.org/10.1029/2006gl027648 

Bretherton, C. S., Uchida, J., & Blossey, P. N. (2010). Slow manifolds and multiple equilibria in stratocumulus-capped boundary layers. _Journal of Advances in Modeling Earth Systems_ , _2_ , 14. https://doi.org/10.3894/james.2010.2.14 

Bretherton, C. S., Wood, R., George, R., Leon, D., Allen, G., & Zheng, X. (2010). Southeast Pacific stratocumulus clouds, precipitation and boundary layer structure sampled along 20 S during VOCALS-REx. _Atmospheric Chemistry and Physics_ , _10_ (21), 10639–10654. https:// doi.org/10.5194/acp-10-10639-2010 

Bretherton, C. S., & Wyant, M. C. (1997). Moisture transport, lower-tropospheric stability, and decoupling of cloud-topped boundary layers. _Journal of the Atmospheric Sciences_ , _54_ (1), 148–167. https://doi.org/10.1175/1520-0469(1997)054<0148:mtltsa>2.0.co;2 

Caldwell, P., Bretherton, C. S., & Wood, R. (2005). Mixed-layer budget analysis of the diurnal cycle of entrainment in southeast Pacific stratocumulus. _Journal of the Atmospheric Sciences_ , _62_ (10), 3775–3791. https://doi.org/10.1175/jas3561.1 

Cao, Y., Wang, M., Rosenfeld, D., Zhu, Y., Liang, Y., Liu, Z., & Bai, H. (2021). Strong aerosol effects on cloud amount based on long-term satellite observations over the east coast of the United States. _Geophysical Research Letters_ , _48_ (6), e2020GL091275. 

Chazette, P., Marnas, F., Totems, J., & Shang, X. (2014). Comparison of IASI water vapor retrieval with H2O-Raman lidar in the framework of the Mediterranean HyMeX and ChArMEx programs. _Atmospheric Chemistry and Physics_ , _14_ (18), 9583–9596. https://doi.org/10.5194/ acp-14-9583-2014 

Davies, R., Ridgway, W. L., & Kim, K.-E. (1984). Spectral absorption of solar radiation in cloudy atmospheres: A 20 cm<sup>−1</sup> model. _Journal of Atmospheric Sciences_ , _41_ (13), 2126–2137. https://doi.org/10.1175/1520-0469(1984)041<2126:saosri>2.0.co;2 Deardorff, J. (1976). On the entrainment rate of a stratocumulus-topped mixed layer. _Quarterly Journal of the Royal Meteorological Society_ , _102_ (433), 563–582. https://doi.org/10.1002/qj.49710243306 Ghate, V. P., Albrecht, B. A., Miller, M. A., Brewer, A., & Fairall, C. W. (2014). Turbulence and radiation in stratocumulus-topped marine boundary layers: A case study from VOCALS-REx. _Journal of Applied Meteorology and Climatology_ , _53_ (1), 117–135. https://doi. org/10.1175/jamc-d-12-0225.1 

Grosvenor, D., & Wood, R. (2014). The effect of solar zenith angle on MODIS cloud optical and microphysical retrievals within marine liquid water clouds. _Atmospheric Chemistry and Physics_ , _14_ (14), 7291–7321. https://doi.org/10.5194/acp-14-7291-2014 

Guo, Z., Wang, M., Larson, V. E., & Zhou, T. (2019). A cloud top radiative cooling model coupled with CLUBB in the community atmosphere model: Description and simulation of low clouds. _Journal of Advances in Modeling Earth Systems_ , _11_ (4), 979–997. https://doi. org/10.1029/2018ms001505 

Haynes, J. M., Haar, T. H. V., L'Ecuyer, T., & Henderson, D. (2013). Radiative heating characteristics of Earth's cloudy atmosphere from vertically resolved active sensors. _Geophysical Research Letters_ , _40_ (3), 624–630. https://doi.org/10.1002/grl.50145 

Henderson, D. S., L’Ecuyer, T., Stephens, G., Partain, P., & Sekiguchi, M. (2013). A multisensor perspective on the radiative impacts of clouds and aerosols. _Journal of Applied Meteorology and Climatology_ , _52_ (4), 853–871. https://doi.org/10.1175/jamc-d-12-025.1 

Huang, Y., Siems, S. T., Manton, M. J., Hande, L. B., & Haynes, J. M. (2012). The structure of low-altitude clouds over the Southern Ocean as seen by CloudSat. _Journal of Climate_ , _25_ (7), 2535–2546. https://doi.org/10.1175/jcli-d-11-00131.1 

Kalnay, E., Kanamitsu, M., Kistler, R., Collins, W., Deaven, D., & Gandin, L. (1996). The NCEP/NCAR 40-year reanalysis project. _Bulletin of the American Meteorological Society_ , _77_ (3), 437–472. https://doi.org/10.1175/1520-0477(1996)077<0437:tnyrp>2.0.co;2 

Kazil, J., Yamaguchi, T., & Feingold, G. (2017). Mesoscale organization, entrainment, and the properties of a closed-cell stratocumulus cloud. _Journal of Advances in Modeling Earth Systems_ , _9_ (5), 2214–2229. https://doi.org/10.1002/2017ms001072 

Klein, S. A., & Hartmann, D. L. (1993). The seasonal cycle of low stratiform clouds. _Journal of Climate_ , _6_ (8), 1587–1606. https://doi.org/1 0.1175/1520-0442(1993)006<1587:tscols>2.0.co;2 

Krasnopolsky, V., Fox-Rabinovitz, M., Hou, Y., Lord, S., & Belochitski, A. (2010). Accurate and fast neural network emulations of model radiation for the NCEP coupled climate forecast system: Climate simulations and seasonal predictions. _Monthly Weather Review_ , _138_ (5), 1822–1842. https://doi.org/10.1175/2009mwr3149.1 

Larson, V. E., Schanen, D. P., Wang, M., Ovchinnikov, M., & Ghan, S. (2012). PDF parameterization of boundary layer clouds in models with horizontal grid spacings from 2 to 16 km. _Monthly Weather Review_ , _140_ (1), 285–306. https://doi.org/10.1175/mwr-d-10-05059.1 L'Ecuyer, T. S., Wood, N. B., Haladay, T., Stephens, G. L., & Stackhouse, P. W., Jr. (2008). Impact of clouds on atmospheric heating based on the R04 CloudSat fluxes and heating rates data set. _Journal of Geophysical Research_ , _113_ (D8), D00A15. https://doi.org/10.1029/2008jd009951 

Li, Z., & Moreau, L. (1996). Alteration of atmospheric solar absorption by clouds: Simulation and observation. _Journal of Applied Meteorology and Climatology_ , _35_ (5), 653–670. https://doi.org/10.1175/1520-0450(1996)035<0653:aoasab>2.0.co;2 

9 of 10 

ZHENG ET AL. 

**Geophysical Research Letters** 

10.1029/2021GL094676 


Lilly, D. K. (1968). Models of cloud-topped mixed layers under a strong inversion. _Quarterly Journal of the Royal Meteorological Society_ , _94_ (401), 292–309. https://doi.org/10.1002/qj.49709440106 

Muhlbauer, A., McCoy, I. L., & Wood, R. (2014). Climatology of stratocumulus cloud morphologies: Microphysical properties and radiative effects. _Atmospheric Chemistry and Physics_ , _14_ (13), 6695–6716. https://doi.org/10.5194/acp-14-6695-2014 

Nicholls, S. (1984). The dynamics of stratocumulus: Aircraft observations and comparisons with a mixed layer model. _Quarterly Journal of the Royal Meteorological Society_ , _110_ (466), 783–820. https://doi.org/10.1002/qj.49711046603 

Nicholls, S., & Leighton, J. (1986). An observational study of the structure of stratiform cloud sheets: Part I. Structure. _Quarterly Journal of the Royal Meteorological Society_ , _112_ (472), 431–460. https://doi.org/10.1002/qj.49711247209 Pinnick, R., Jennings, S., Chýlek, P., & Auvermann, H. (1979). Verification of a linear relation between IR extinction, absorption and liquid water content of fogs. _Journal of Atmospheric Sciences_ , _36_ (8), 1577–1586. https://doi.org/10.1175/1520-0469(1979)036<1577:v oalrb>2.0.co;2 

Platnick, S., King, M. D., Meyer, K. G., Wind, G., Amarasinghe, N., Marchant, B., et al. (2015). MODIS cloud optical properties: User guide for the collection 6 level-2 MOD06/MYD06 product and associated Level-3 Datasets. _Version_ , _1_ , 145. 

Reynolds, R. W., Smith, T. M., Liu, C., Chelton, D. B., Casey, K. S., & Schlax, M. G. (2007). Daily high-resolution-blended analyses for sea surface temperature. _Journal of Climate_ , _20_ (22), 5473–5496. https://doi.org/10.1175/2007jcli1824.1 Ricchiazzi, P., Yang, S., Gautier, C., & Sowle, D. (1998). SBDART: A research and teaching software tool for plane-parallel radiative transfer in the Earth's atmosphere. _Bulletin of the American Meteorological Society_ , _79_ (10), 2101–2114. https://doi.org/10.1175/1520-0477(1998 )079<2101:sarats>2.0.co;2 

Rosenfeld, D., Zhu, Y., Wang, M., Zheng, Y., Goren, T., & Yu, S. (2019). Aerosol-driven droplet concentrations dominate coverage and water of oceanic low-level clouds. _Science_ , _363_ (6427). 

Slingo, A., Brown, R., & Wrench, C. (1982). A field study of nocturnal stratocumulus; III. High resolution radiative and microphysical observations. _Quarterly Journal of the Royal Meteorological Society_ , _108_ (455), 145–165. https://doi.org/10.1002/qj.49710845509 Stephens, G. (1978). Radiation profiles in extended water clouds. I: Theory. _Journal of the Atmospheric Sciences_ , _35_ (11), 2111–2122. https:// doi.org/10.1175/1520-0469(1978)035<2111:rpiewc>2.0.co;2 Stevens, B. (2002). Entrainment in stratocumulus-topped mixed layers. _Quarterly Journal of the Royal Meteorological Society_ , _128_ (586), 2663–2690. https://doi.org/10.1256/qj.01.202 

Susskind, J., Barnet, C., & Blaisdell, J. (1998). Determination of atmospheric and surface parameters from simulated AIRS/AMSU/ HSB sounding data: Retrieval and cloud clearing methodology. _Advances in Space Research_ , _21_ (3), 369–384. https://doi.org/10.1016/ s0273-1177(97)00916-2 

Ukkonen, P., Pincus, R., Hogan, R. J., Pagh Nielsen, K., & Kaas, E. (2020). Accelerating radiation computations for dynamical models with targeted machine learning and code optimization. _Journal of Advances in Modeling Earth Systems_ , _12_ (12), e2020MS002226. https://doi. org/10.1029/2020ms002226 

Vial, J., Bony, S., Dufresne, J. L., & Roehrig, R. (2016). Coupling between lower-tropospheric convective mixing and low-level clouds: Physical mechanisms and dependence on convection scheme. _Journal of Advances in Modeling Earth Systems_ , _8_ (4), 1892–1911. https:// doi.org/10.1002/2016ms000740 

Wood, R. (2005). Drizzle in stratiform boundary layer clouds. Part I: Vertical and horizontal structure. _Journal of the Atmospheric Sciences_ , _62_ (9), 3011–3033. https://doi.org/10.1175/jas3529.1 

Wood, R. (2012). Stratocumulus clouds. _Monthly Weather Review_ , _140_ (8), 2373–2423. https://doi.org/10.1175/mwr-d-11-00121.1 

Zheng, Y. (2019). Theoretical understanding of the linear relationship between convective updrafts and cloud-base height for shallow cumulus clouds. Part I: Maritime conditions. _Journal of the Atmospheric Sciences_ , _77_ . https://doi.org/10.1175/jas-d-18-0323.1 Zheng, Y., Rosenfeld, D., & Li, Z. (2016). Quantifying cloud base updraft speeds of marine stratocumulus from cloud top radiative cooling. _Geophysical Research Letters_ , _43_ (21), 11407–11413. https://doi.org/10.1002/2016gl071185 

Zheng, Y., Rosenfeld, D., & Li, Z. (2018). The relationships between cloud top radiative cooling rates, surface latent heat fluxes, and cloud-base heights in marine stratocumulus. _Journal of Geophysical Research: Atmospheres_ , _123_ (20), 11678–11690. https://doi. org/10.1029/2018jd028579 

Zheng, Y., Rosenfeld, D., Zhu, Y., & Li, Z. (2019). Satellite-based estimation of cloud top radiative cooling rate for marine stratocumulus. _Geophysical Research Letters_ , _46_ (8), 4485–4494. https://doi.org/10.1029/2019gl082094 

Zhou, X., & Bretherton, C. S. (2019). Simulation of mesoscale cellular convection in marine stratocumulus: 2. Nondrizzling conditions. _Journal of Advances in Modeling Earth Systems_ , _11_ (1), 3–18. https://doi.org/10.1029/2018ms001448 

10 of 10 

ZHENG ET AL. 

