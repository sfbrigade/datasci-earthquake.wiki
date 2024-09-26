# Overview

## Project Description

A simple website to help a user determine if an SF address is in a series of seismic risk categories, and refer them to safety resources accordingly.

### Features
* A map of San Francisco showing seismic hazard zones, tsunami risk zones, and potentially showing soft story properties, landslide risk zones, and liquefaction risk zones.
* A search function where users can search a SF address and determine whether their address is a soft-story property, whether that property is compliant with SF regulations, and whether it is in one of the risk zones.
* Referral to safety resources.

## Tech Stack
* Frontend: Next.js
* Backend: FastAPI
* Database: SQLAlchemy


## Open Datasets
* Data sources from SF Data:
    * [Soft Story Properties](https://data.sfgov.org/Housing-and-Buildings/Soft-Story-Properties/beah-shgi/about_data)
    * [San Francisco Seismic Hazard Zones](https://data.sfgov.org/-/San-Francisco-Seismic-Hazard-Zones/re79-p8j5/about_data)
    * [Soil Liquefaction Hazard Zone](https://data.sfgov.org/Geographic-Locations-and-Boundaries/Soil-Liquefaction-Hazard-Zone/i4t7-35u3/about_data)
    * [Landslide Susceptibility Hazard Zones](https://data.sfgov.org/Public-Safety/Landslide-Susceptibility-Hazard-Zones/bna4-itif/about_data)
    * [Analysis Neighborhoods](https://data.sfgov.org/-/Analysis-Neighborhoods/j2bu-swwd/about_data) 

* Data sources from Conservation.ca.gov (State of CA Department of Conservation
    * [California Tsunami Maps](https://www.conservation.ca.gov/cgs/tsunami/maps)
