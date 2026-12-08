# RIL2c: Early Pest Detection (WODR & PSNC)

RIL2c is part of the Crop Management Research and Innovation Lab within the ScaleAgData project. It is implemented jointly by the Wielkopolska Agricultural Advisory Centre in Poznań (WODR) and the Poznań Supercomputing and Networking Center (PSNC).

The main objective of RIL2c is to improve the efficiency of pest monitoring through the integration of multiple agricultural data sources, the extended use of mathematical models, and the application of artificial intelligence to support agricultural advisors in assessing plant health conditions and planning field observations.

## 1. Integration with the existing eDWIN platform

The solutions developed within ScaleAgData have been directly integrated into eDWIN, an existing agricultural decision support platform operating in Poland and used by both farmers and agricultural advisors.

Prior to the project, the platform already provided:

- A nationwide pest monitoring system.
- Access to data from a network of agrometeorological stations.
- Mathematical models supporting pest and disease risk assessment.
- Farm management tools.
- Mechanisms for notifying farmers about potential threats to crop production.

The work carried out within ScaleAgData extends the existing capabilities of the platform, making use of its data resources, business logic, technical infrastructure and the established network of agricultural advisory services in Poland.

**The functionality developed within RIL2c is not a standalone application. It is an integral part of the broader eDWIN ecosystem and relies on its existing services, databases, authentication and authorisation mechanisms, and pest monitoring workflows.**

Consequently, extracting and deploying the developed functionality as an independent application would require reproducing a substantial part of the existing eDWIN infrastructure. The solution is therefore demonstrated within the operational environment of the eDWIN platform and its integrated eODR system.

This document describes the work carried out within ScaleAgData, the functional architecture of the solution, and how the developed components are used in practice.

## 2. Pest monitoring dashboard

One of the main outcomes of the project is the development of a pest monitoring dashboard available to agricultural advisors.

The dashboard enables the collection and analysis of information related to a selected geographical location and crop. Agricultural advisors can create multiple dashboards corresponding to different geographical areas and crops within their area of responsibility.

The system uses the selected geographical location to spatially associate relevant information from multiple data sources and presents it within a single interface.

![Dashboard creation](images/dashboard-creation.png)

*Figure 1. Creation of a monitoring dashboard by defining a geographical location and crop.*

![Pest monitoring dashboard](images/dashboard-overview.png)

*Figure 2. Overview of the pest monitoring dashboard.*

### 2.1. Integration of data sources

The dashboard integrates five main groups of data:

**Pest monitoring data**

Information collected from nearby pest monitoring locations, including current and historical field observations, recorded pest and disease occurrences, and assessments of crop infestation or disease severity. These data provide an overview of plant health conditions in the surrounding area.

**Satellite data (NDVI)**

Information on vegetation condition and its changes over time. NDVI data provide an additional source of information for identifying potential anomalies in crop development and selecting areas requiring further field investigation.

**Mathematical models**

Outputs from mathematical models available within the eDWIN platform, supporting the assessment of pest and disease risk. The dashboard presents model results calculated using both measured weather data from nearby agrometeorological stations and interpolated weather data corresponding to the selected dashboard location.

**Farm data**

Information collected from nearby agricultural parcels managed by farmers using the Virtual Farm service of the eDWIN platform. Data recorded by farmers provide an additional source of information complementing observations carried out by agricultural advisors.

**Phenological data**

Information collected from nearby phenological observation stations, allowing the current development stage of crops to be considered when assessing plant health conditions and potential threats.

Each data source is presented in a dedicated section of the dashboard. At the same time, the collected information serves as input for the automated analysis mechanism based on artificial intelligence.

### 2.2. Integration of interpolated weather data

An important element of the collaboration between WODR and PSNC within ScaleAgData is the integration of a weather data interpolation service with the existing mathematical modelling framework of the eDWIN platform.

Previously, mathematical models used measurements collected from physical agrometeorological stations. As a result, their spatial applicability was directly related to the distribution of the existing measurement infrastructure.

The interpolation service developed by PSNC enables the retrieval of estimated weather data for a selected geographical location. These data are subsequently used as input for the existing mathematical models available within eDWIN.

The dashboard supports the presentation of model outputs calculated using two different types of input data:

- Actual measurements collected from nearby agrometeorological stations.
- Interpolated weather data corresponding to the geographical location of the dashboard.

This integration extends the spatial applicability of existing mathematical models without requiring the installation of additional physical weather stations.

![Mathematical model outputs](images/weather-models.png)

*Figure 3. Mathematical model outputs based on measured and interpolated weather data.*

## 3. Automated data analysis using LLM

Within the project, an integration mechanism was developed between the eDWIN platform and a Large Language Model (LLM) hosted on PSNC's computing infrastructure.

The system collects information available in the individual dashboard sections, prepares a structured input dataset and submits it to the LLM service together with instructions defining the scope of the analysis.

The language model generates a natural-language summary covering:

- Current plant health conditions in the analysed area.
- Pest and disease occurrences recorded in nearby locations.
- Potential threats indicated by mathematical models.
- Relevant information derived from satellite and phenological data.
- Potential threats requiring additional field investigation.

The generated summary is presented directly within the dashboard alongside the underlying data.

Mathematical models are responsible for calculating pest and disease risk indicators, while the LLM supports the synthesis and interpretation of information collected from multiple sources.

This approach provides agricultural advisors with both access to individual data sources and a consolidated assessment supporting the identification of monitoring priorities and the selection of locations requiring additional field observations.

![LLM integration](images/llm-integration.png)

*Figure 4. Communication between the eDWIN platform and the LLM service hosted on PSNC infrastructure.*

![LLM-generated summary](images/llm-summary.png)

*Figure 5. Example of an automatically generated plant health assessment presented within the monitoring dashboard.*

## 4. Ad hoc pest monitoring

Prior to the project, pest monitoring within the eDWIN platform was primarily based on monitoring locations defined at the beginning of each growing season. Agricultural advisors carried out regular field observations within this predefined network of monitoring locations.

Within ScaleAgData, the existing monitoring system was extended to support ad hoc observations that are independent of previously defined monitoring locations.

Agricultural advisors can carry out field observations at any geographical location, recording the location, monitored crop, pest or disease, and observation results.

Ad hoc monitoring is a functional extension of the pest monitoring dashboard. Based on the collected data and the LLM-generated assessment, agricultural advisors can identify areas with an increased risk of pest or disease occurrence and carry out additional field observations in those locations.

The results of ad hoc observations are incorporated into the existing eDWIN pest monitoring system, becoming an additional source of information for subsequent dashboard analyses, AI-generated summaries and farmer notification mechanisms.

As a result, pest monitoring is no longer limited to predefined locations and can respond more dynamically to changing plant health conditions.

The combination of data-driven risk assessment and flexible field observations is intended to improve monitoring efficiency, support earlier pest detection and enhance the effectiveness of warnings provided to farmers.

![Ad hoc monitoring form](images/adhoc-monitoring-form.jpg)

*Figure 6. Interface for recording ad hoc pest monitoring observations.*

![Ad hoc monitoring map](images/adhoc-monitoring-map.png)

*Figure 7. Presentation of ad hoc monitoring observations on the eDWIN pest monitoring map.*

## 5. Automated notifications and monitoring reports

Two complementary mechanisms for periodic data processing and information distribution were developed within the project.

Both mechanisms use existing eDWIN data resources and the LLM service hosted on PSNC infrastructure. However, they differ in their geographical scope, input data and target recipients.

### 5.1. Weekly dashboard summaries

Once a week, the system automatically collects updated information for the dashboards created by agricultural advisors.

For each dashboard, information from all available data sources is aggregated and submitted to the LLM service to generate a summary of the current situation.

The generated summaries are distributed to users through automated notifications, providing agricultural advisors with an overview of current conditions in their areas of interest without requiring them to manually review each dashboard.

The notifications support the planning of upcoming monitoring activities, particularly the selection of geographical locations and pests or diseases requiring additional field observations.

![Weekly dashboard notification](images/dashboard-notification.png)

*Figure 8. Example of a weekly notification generated for a pest monitoring dashboard.*

### 5.2. Weekly regional monitoring reports

The second notification mechanism operates independently of individual user-created dashboards and covers pest monitoring at the regional level (voivodeship).

Once a week, the system aggregates data from all pest monitoring observations recorded within a given voivodeship, including observations from both predefined monitoring locations and ad hoc monitoring activities.

The collected information is submitted to the LLM service, which generates a consolidated regional assessment covering:

- Monitored crops.
- Recorded pest and disease occurrences.
- The most significant threats identified through field observations.
- Areas and issues requiring further monitoring.

The generated report is automatically distributed to all personnel involved in pest monitoring activities within the respective voivodeship, including agricultural advisors and monitoring coordinators.

This mechanism facilitates information exchange and coordination between agricultural advisors, providing them with a regional overview extending beyond their individual areas of responsibility.

![Regional monitoring report](images/regional-report.png)

*Figure 9. Example of an automatically generated weekly regional pest monitoring report.*

## 6. Functional architecture and data flow

The components developed within RIL2c form an integrated pest monitoring support process consisting of the following functional layers:

| Layer | Functionality |
|---|---|
| Data sources | Pest monitoring observations, weather stations, satellite data, phenological data and farm data. |
| Data processing | Data integration within eDWIN, weather data interpolation and mathematical model calculations. |
| AI analysis | Preparation of input data and generation of summaries using the LLM hosted on PSNC infrastructure. |
| User interface | Pest monitoring dashboards available to agricultural advisors. |
| Field observations | Regular pest monitoring and ad hoc monitoring activities. |
| Information distribution | Weekly dashboard summaries and regional monitoring reports. |

![RIL2c system architecture](images/system-architecture.png)

*Figure 10. Functional architecture of RIL2c, including eDWIN components, PSNC services and data flows between them.*

An important characteristic of the solution is the feedback loop between data analysis and field monitoring. Information collected within the dashboards supports the selection of locations for additional field observations, while newly collected observations are incorporated into the eDWIN platform and used in subsequent analyses.

The scalability of the solution is primarily achieved through the use of the existing nationwide eDWIN infrastructure, weather data interpolation, and the automation of data analysis and information distribution processes.

This approach is intended to improve the efficiency and spatial coverage of pest monitoring and enhance farmer warning mechanisms without requiring a proportional increase in the number of permanent monitoring locations.

## 7. Access to the solution

The functionality developed within RIL2c is an integral part of the eDWIN platform and is available to agricultural advisors through the existing agricultural advisory information systems.

The components responsible for weather data interpolation and LLM-based analysis operate on PSNC infrastructure and are integrated with the eDWIN platform.

- eDWIN platform: *[https://edwin.gov.pl]*
- eODR system: *[https://edwin.eodr.pl]*
- Virtual Farm System *[https://wg.edwin.pcss.pl]*

## 8. Data and documentation

The solution uses both data collected through existing eDWIN services and data generated or provided by components developed within ScaleAgData.

Access to individual datasets depends on their source, nature and applicable data access policies.

Related documentation:

- ScaleAgData – D5.4 Deployment and Evaluation Report v2.
- RIL2c demonstrator documentation.

## 9. Source code and licence

The components developed by WODR and PSNC within ScaleAgData are embedded in the existing eDWIN codebase and are closely integrated with other parts of the platform.

Their extraction and independent deployment would require reproducing a substantial part of the existing software infrastructure, data resources and integration mechanisms of the eDWIN platform.

Consequently, the RIL2c repository serves primarily as a documentation resource for the functionality integrated into eDWIN, describing the scope of the work carried out, the operation of the developed components and their functional architecture.

*[Information regarding the availability and licensing of components developed by PSNC to be provided.]*

## 10. Contact

**WODR – Wielkopolska Agricultural Advisory Centre in Poznań**

*[Adam Fojud, adam.fojud@wodr.poznan.pl]*

**PSNC – Poznań Supercomputing and Networking Center**

*[Mateusz Krzyżanek, mkrzyzanek@man.poznan.pl]*
