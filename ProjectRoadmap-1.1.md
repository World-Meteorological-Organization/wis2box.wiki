# Overview

wis2box features for 1.1 release.

# Critical path functionality

- [ ] Climate data management (optional installation) [wis2box data management roadmap](https://github.com/wmo-im/wis2box-dm/wiki/Roadmap) (post 1.0)
  - [ ] raw data storage
  - [ ] Data entry (from pipelines, not manual)
  - [ ] User interfaces (?)
  - [ ] QC
  - [ ] Persistence / archive (incoming data, processed data, metadata)
- [ ] Variety of data pipelines
  - [ ] DAYCLI (csv to BUFR, JSON to BUFR) (+API)
  - [ ] GRIB data in collaboration with (CMA)
  - [ ] ARGO in collaboration with OceanOps
  - [ ] NetCDF generic pipeline (via cf-checker) (P1)
  - [ ] NetCDF Saildrone/gliders
  - [ ] NetCDF Operational Weather Radar
  - [ ] NetCDF/BUFR UAS (BUFR to BUFR, BUFR to NetCDF) in collaboration with ECMWF for NetCDF to BUFR converter
  - [ ] WaterML 2.0 in collaboration with Lincoln Institute (WaterML to WaterML, csv to WaterML) (+API) (+UI)
- [ ] Data acquisition and processing (not a WIS2 node function, need to be available as an optional component and as an independent application)
  - [ ] Subscribing to and access/download WIS 2.0 data from Global Broker/Global Cache
  - [ ] data conversion and publication through API (GDAL support for BUFR)
- [ ] Kubernetes implementation