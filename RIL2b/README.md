# RIL2b: Sustainability Performance of Wheat Cultivation (HORTA)

This folder belongs to sub-lab 2b of the ScaleAgData Crop Management RI Lab. The sub-lab is led by HORTA SRL (Italy).

The work of the sub-lab was built into grano.net®, the Decision Support System for wheat that HORTA owns and operates as a commercial product. The functionality developed in the project is part of grano.net® and runs on HORTA's infrastructure, so its source code is not published in this repository. This README describes what was done and where to find it.



## Work done in ScaleAgData

grano.net® existed before the project, with its models for phenology, nitrogen balance and fertilization, water balance, diseases, yield and grain quality, and with its network of in-situ weather stations. The project added the following:

* **Variable-rate nitrogen fertilization:** A new function uses satellite NDVI to check whether the variability within a field justifies variable-rate application. It then divides the field into three to seven management zones, depending on the spreading equipment, and produces a downloadable prescription map with the nitrogen dose for each zone.
* **Sustainability indicators for the monitored parcels:.** HORTA's existing set of environmental indicators, grouped into six domains (air, biodiversity, energy, human health, soil and water), was calculated for ten monitored wheat parcels in each season, after the 2024 and 2025 harvests.
* **Regional maps of model outputs:** The grano.net® models (crop phenology, nitrogen demand, diseases, abiotic stresses, yield and grain protein) were run on a 10 x 10 km grid over the eastern part of Emilia-Romagna for the 2023-24 and 2024-25 seasons. The results are shown in an interactive grid map.
* **Satellite data in the yield model:** The project tested whether satellite vegetation indices improve the grano.net® yield forecasts. The improvement was clear only when the crop canopy had been heavily damaged during the season, for example after flooding or damage by wild animals.

The pilots ran on commercial wheat fields in the provinces of Bologna, Ravenna, Ferrara and Forlì-Cesena (Italy) in the 2023-24 and 2024-25 seasons.



## Where to find the service

grano.net® is available to wheat growers, technicians and agronomists through a commercial subscription. The variable-rate fertilization functionality is reached through the grano.net® interface.

* Product page: https://www.horta-srl.it/en/grano-net/
* Access and subscriptions: *\[v.manstretta@horta-srl.com]*



## Data

Example data from the sub-lab (in-situ weather series, soil data, farm logs and sustainability indicators) are available in the ScaleAgData data catalogue at https://scaleagdata.nextgeoss.eu/scaleagdata-rils/scaleagdata/60 

Access to grano.net® model outputs and sustainability indicators beyond this example data requires an agreement with HORTA.



## Documentation

* Demonstrator documentation of sub-lab 2b, in ScaleAgData deliverable D5.4 Deployment and Evaluation Report v2
* RIL2b - Sustainability Performance Policy Paper: https://scaleagdata.eu/sites/scaleagdata/files/downloads/policy%20paper%20-%20scaleagdata%20-%20crop%20management%20ril2b%201.pdf



## Contact

Valentina Manstretta, HORTA SRL *\[v.manstretta@horta-srl.com]*



## Licence

grano.net® is a registered trademark of HORTA SRL. The software, including the functionality developed in the project, is proprietary to HORTA and is not distributed in this repository.

