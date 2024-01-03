On Jupiter, ammonia – in addition to water – forms clouds, precipitates, and evaporates. The main clouds we see are made of ammonia ice, with ‘coloring agents’ that provide sometimes vivid hues. Where ammonia is and isn’t provides a powerful tracer of weather processes on Jupiter, making it important to understand the planet and others like it. Most measurements of ammonia are made using large astronomical facilities or spacecraft with sophisticated computer models. However, because of competition for observing time at large telescope facilities and the limited views of spacecraft, professional observations may only occur a few times a year or only cover part of Jupiter. We show here that limited but useful measurements of ammonia can be made with small telescopes and equipment available to many amateur astronomers. By comparing images that show absorption due to ammonia and methane gases, we can determine the variation in the amount of ammonia above Jupiter’s cloud tops. We’ve compared our small telescope measurements to those from large professional telescopes and found similar results on the distribution of ammonia. Our observation method means that non-professional observers can fill observational gaps and provide context for professional observing campaigns.

Welcome to the Jupiter_NH3_Analysis_P3 wiki!

These pages document the code I've developed to support ammonia band (645 nm) absorption observations in Jupiter's atmosphere. There are other repositories with relevant and supporting code, but this embodies the main analytical code base.

The repository has been upgraded to Python 3, but retains a few older Python 2 algorithms for reference. Main codes include:
* **AmmoniaMaps_P3.py** - Produces maps NH3 absorption observations along with supporting direct observation and derived maps within 45 degrees of the equator and central meridian. Estimated NH3 absorption equivalent width contours are overplotted. It also can correct for the mean zonal curvature due to limb effects based on a given latitude band. It also plots the meridional profile and zonal profiles for the central 45 deg. If multiple observing sessions are run, the average profiles are computed. Compute profiles are compared to other absorption and abundance profiles from the literature. Finally, scatter plots are made showing the NUV, CH4, and reflectivity versus the NH3 equivalent width.
* **AmmoniaTest_P3.py** - Produces two double plots. First, the top plot created shows of the Jovian albedo overlaid with the CH4 cross section and a fit estimating the continuum albedo. The bottom plot shows the narrowband filters used in Jupiter atmospheric analysis and convolved with the Jovian albedo and the continuum albedo estimate. Second, the top plot shows the albedos of the Galilean satellites and the bottom plot shows those albedos convolved with the narrowband filters.
* **CH4_EW_Map_Test_P3.py** - This was a first test at retrieving the EW of 889 nm CH4 absorption
* ComputeNetRateJupiter_P3.py
* Dahl_rates_of_change_P3.py
* Hill_Montoya_Instrument_Comparison.py
* NH3_Filter_Library_P3.py
* PhotLibJup_P3.py
* Photometry_P3.py
* ProfileComparison_P3.py
* Profiles_P3.py
* **Retrieve_Jup_Atm_P3.py** - This code uses the 889CH4 in-band and 940nm continuum reference band to estimate cloud height with a simple reflecting layer model. That cloud height is then used with the NH3 645 nm absorption EW to compute the mean NH3 abundance along that line of sight. The code is currently non-quantitative and has many shortcomings, including the non-linearity of the 889 nm absorption due to the saturation of the band.
* mu_mu0.py
* plot_TEXES_Groups_P3.py
