# normative_4MT
This repository contains analysis script and a part of data for establishing normative data of four mountains test (4MT), as a part of a manuscript 
Kim M., Zeng N, Newton C, Jiang W, Chan D, Burgess N. "Spatial memory assessment for early detection of Alzheimer’s disease: normative data, diagnostic performance and cross-population generalisability of the Four Mountains Test"

I used 3 datasets (PREVENT, EPAD, Shanghai) to derive regression-based demographically adjusted norms for 4MT task in healthy participantsd (40-90 years old) and measured temporal stability in the longitudinal dataset in EPAD.
EPAD data (Version.IMI) and PREVENT data should be requested at ADDI (Alzheimer’s Disease Data Initiative) workspace. Chinese data is available at the https://doi.org/10.5281/zenodo.25305860, and I also included it here ("Shanghai_4MT_withSCI_clean.csv") for convenience. Users should download the EPAD and PREVENT data, and runs "preprocessPreventEPADdadta.Rmd" to generate "data_all_20261007.csv" file. Then "analysisAll_20261230.Rmd" will read the curated data and do the main analysis. Each code chunk has a heading such as "[Fig 2A] visualise the effect of age on 4MT", "[Table 1] predicted score and percentile from GAMLSS or linear regression model". 

Contact: misun.kim@ucl.ac.uk
