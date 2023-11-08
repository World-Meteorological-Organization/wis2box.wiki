# Overview

wis2box 1.0 requires initial support and stability for WIS 2.0 architecture
and critical workflows.

# Critical path functionality

- [ ] WIS Node requirements
  - [ ] MQTT broker
  - [ ] HTTP accessible data and metadata access
  - [ ] Standards implementation
    - [ ] WTH
    - [ ] WNM
    - [ ] WCMP2
- [ ] User interfaces
  - [ ] Station metadata management (publication + climate) 
  - [ ] Discovery metadata management (in collaboration with Synoptic)
  - [ ] Monitoring
  - [ ] manual data entry (TBD re: workflow)
- [ ] Climate data management (optional installation) [wis2box data management roadmap](https://github.com/wmo-im/wis2box-dm/wiki/Roadmap) 
  - [ ] Data entry (from pipelines, not manual)
  - [ ] User interfaces (?)
  - [ ] QC
  - [ ] Persistence / archive (incoming data, processed data, metadata)
- [ ] OGC APIs
  - [ ] data
  - [ ] metadata
  - [ ] notifications
- [ ] Variety of data pipelines
  - [ ] ARGO in collaboration with OceanOps
  - [ ] GRIB data in collaboration with (NOAA?)
  - [ ] NetCDF Saildrone/gliders
  - [ ] NetCDF Operational Weather Radar 
  - [ ] NetCDF/BUFR UAS (BUFR to BUFR, BUFR to NetCDF) in collaboration with ECMWF for NetCDF to BUFR converter
  - [ ] WaterML 2.0 in collaboration with Lincoln Institute (WaterML to WaterML, csv to WaterML) (+API) (+UI)
  - [ ] TC tracks (BUFR to BUFR) (+API) (?UI)
  - [ ] Synop (synop to BUFR, csv to BUFR, BUFR to BUFR) (+API) (+UI) (+manual data entry)
  - [ ] DAYCLI (csv to BUFR, JSON to BUFR) (+API) 
  - [ ] TEMP (LAND fixed and mobile, SHIP) (BUFR to BUFR) (+API)
  - [ ] BUOY (BUFR to BUFR) (+API)
  - [ ] SHIP (BUFR to BUFR) (+API)
  - [ ] SNOW (BUFR to BUFR, csv to BUFR) in collaboration with Synoptic
- [ ] Documentation (user guide, reference)
- [ ] Subscribing to and access/download WIS 2.0 data from Global Broker/Global Cache
- [ ] Access control
- [ ] Monitoring
- [ ] Kubernetes implementation