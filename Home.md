# BEACON (Back-country Environment Awareness for Conditions, Outlooks, and Notice)

BEACON is an application used to collect, manage, and present weather data in an easily digestible format for use by individuals looking for an additional tool for their back-country travel. Using historical and current weather information, such as precipitation, wind speeds, and cloud coverage, can help make critical decisions in back-country travel. While historical information does exist, it can be difficult to find or use as a tool. BEACON hopes to bridge the gap of data collection and presentation to help make it easier for individuals to manage their time and trip planning. Let's face it, traveling in the back-country can be dangerous. There are numerous decisions that need to be made, but only a limited amount of hours to make those decisions. BEACON can give you some precious time back with your trip planning by doing the weather *dirty work* and being your weather condition memory.

## *Data Sources*
Data collected for BEACON is obtained from:
* National Water and Climate Center (NWCC) Air and Water Database (AWDB). Data are obtained using the API from [nrcs.usda.gov](https://www.wcc.nrcs.usda.gov/ns/awdbWebService).

## *Planning*
### **Data Collection**
- [X] Get Station Metadata
- [X] Get Station Elements
- [ ] Get Station Data
- [ ] Get Station Forecasts
### **Data Ingestion**
- [ ] Create Weather Database
- [ ] Create Database Seeds
- [ ] Create dbt Project
### **Data Presentation**
- [ ] Create BEACON Site
- [ ] Create Metabase Reports
- [ ] Create Metabase Dashboards
- [ ] Connect BEACON and Metabase
### **Data Generation**
- [ ] Develop Machine Learning Plan
- [ ] Create Machine Learning Models for BEACON Data
- [ ] Implement Models into BEACON
### **BEACON Automation**
- [ ] Develop *Offline* Solution
- [ ] Transfer BEACON to On-Prem or Cloud Environment