IN PROGRESS - to be completed by @ianjonsen

# Introduction

* Rob Harcourt - IMOS ATF Facility Leader (<robert.harcourt@mq.edu.au>)
* Clive McMahon - IMOS ATF Animal Satellite Tagging Manager (<clive.mcmahon@utas.edu.au>)
***

The Australian Integrated Marine Observing System (IMOS) Animal Tracking Facility (ATF) deploys Argos Satellite data loggers on southern elephant and Weddell seals to track their movements and collect behavioural and physical ocean data throughout the ice-dominated regions of the Southern Ocean. The data loggers are Sea Mammal Research Unit (SMRU) SRDL-CTD's (Satellite Relay Data Logger - Conductivity, Temperature, Depth). The data are transmitted and collated in near real-time (24 h). The CTD profile data is subsequently subjected to a delayed-mode quality control process to account for sensor drift, etc... (approximately every 6-12 months).

# Why use this case?
The IMOS ATF data are publicly available (<https://portal.aodn.org.au/search>), free to use (with attribution), have been subject to some standardization and include at least minimal metadata. The Argos satellite-based locations are known to be error-prone, requiring model-based quality control. The IMOS-ATF is implementing a near real-time location quality control process, which appends "corrected" locations to the original machine-observed location data as well as to the behavioural and physical measurement events. 

These data are representative of a large portion of marine animal tracking data, making them appropriate for testing proposed DwC formats. The need for quality control, both in the location and physical measurements and in both near real-time and delayed-mode, poses an interesting challenge for DwC - possibly requiring a new basis of record class.

The data comprise:
* measurements from location sensors (Argos) and from other bio-logging sensors (conductivity, temperature, depth, wet/dry)
* measurements from bio-logging sensors are not taken simultaneously with the location data
* collectively, the measurements occupy 4 dimensions (3-D space and through time)
* deployment-, tag, animal-, and quality-control model/process-specific information
