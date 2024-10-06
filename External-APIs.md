## SFData API endpoints:
* [Soft Story Properties](https://data.sfgov.org/Housing-and-Buildings/Soft-Story-Properties/beah-shgi/about_data#) : [https://data.sfgov.org/resource/beah-shgi.geojson](https://data.sfgov.org/resource/beah-shgi.geojson)
API Documentation: [https://dev.socrata.com/foundry/data.sfgov.org/beah-shgi](https://dev.socrata.com/foundry/data.sfgov.org/beah-shgi)
* [Seismic Hazard Zones](https://data.sfgov.org/-/San-Francisco-Seismic-Hazard-Zones/re79-p8j5/about_data) : [https://data.sfgov.org/resource/re79-p8j5.geojson](https://data.sfgov.org/resource/re79-p8j5.geojson)
API Documentation: [https://dev.socrata.com/foundry/data.sfgov.org/re79-p8j5](https://dev.socrata.com/foundry/data.sfgov.org/re79-p8j5)
* [Landslide Susceptibility Hazard Zones](https://data.sfgov.org/Public-Safety/Landslide-Susceptibility-Hazard-Zones/bna4-itif/about_data) : [https://data.sfgov.org/resource/bna4-itif.geojson](https://data.sfgov.org/resource/bna4-itif.geojson)
API Documentation: [https://dev.socrata.com/foundry/data.sfgov.org/bna4-itif](https://dev.socrata.com/foundry/data.sfgov.org/bna4-itif)
* [Soil Liquefaction Hazard Zones](https://data.sfgov.org/Geographic-Locations-and-Boundaries/Soil-Liquefaction-Hazard-Zone/i4t7-35u3/about_data) : [https://data.sfgov.org/resource/i4t7-35u3.geojson](https://data.sfgov.org/resource/i4t7-35u3.geojson)
API Documentation: [https://dev.socrata.com/foundry/data.sfgov.org/i4t7-35u3](https://dev.socrata.com/foundry/data.sfgov.org/i4t7-35u3)
* [Analysis Neighborhoods](https://data.sfgov.org/-/Analysis-Neighborhoods/j2bu-swwd/about_data) : https://data.sfgov.org/resource/j2bu-swwd.geojson
API Documentation: [https://dev.socrata.com/foundry/data.sfgov.org/j2bu-swwd](https://dev.socrata.com/foundry/data.sfgov.org/j2bu-swwd)



## CA Tsunami Data
* This does not come from an API, it comes from the following link: [Tsunami Hazard Area (shapefiles)](https://www.conservation.ca.gov/cgs/Documents/Publications/Tsunami-Maps/CGS_Tsunami_Hazard_Area_for_Emergency_Planning.zip) 
The .shp file is converted into a geojson. Since this is only updated every several years we can preprocess the geojson in our code one time (convert to geojson and crop to SF) or use an already preprocessed geojson. 

## OpenCage
* API Documentation: [https://opencagedata.com/api](https://opencagedata.com/api)
* We are temporarily using a personal API key and will need an app-wide key. In process of obtaining this via app email address.

## TBD: 
* Confirm with Chase that we are using most up to date tsunami data
* Request app API key for OpenCage using app email 

