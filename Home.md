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
* Database: Postgresql
* ORM: SQLAlchemy


## Open Datasets
* Data sources from SF Data:
    * [Soft Story Properties](https://data.sfgov.org/Housing-and-Buildings/Soft-Story-Properties/beah-shgi/about_data)
    * [San Francisco Seismic Hazard Zones](https://data.sfgov.org/-/San-Francisco-Seismic-Hazard-Zones/re79-p8j5/about_data)
    * [Soil Liquefaction Hazard Zone](https://data.sfgov.org/Geographic-Locations-and-Boundaries/Soil-Liquefaction-Hazard-Zone/i4t7-35u3/about_data)
    * [Landslide Susceptibility Hazard Zones](https://data.sfgov.org/Public-Safety/Landslide-Susceptibility-Hazard-Zones/bna4-itif/about_data)
    * [Analysis Neighborhoods](https://data.sfgov.org/-/Analysis-Neighborhoods/j2bu-swwd/about_data) 

* Data sources from Conservation.ca.gov (State of CA Department of Conservation
    * [California Tsunami Maps](https://www.conservation.ca.gov/cgs/tsunami/maps)

## Onboarding References
* [Slack channel](https://app.slack.com/client/T0431NL8C/C079Z8M1TNE)
* [Project Definition Document](https://docs.google.com/document/d/1QJTAgNMkZlJd7JTGNvtOI8I_-XSd1kbUj5pJtvLD2_o/edit)
* [Kanban Board](https://github.com/orgs/sfbrigade/projects/13/views/8)
* [Eng Brainstorming Board](https://excalidraw.com/#room=021337e60c34957b91f9,IwCMK85uKlHFwT6h5Fg_pA)

