## Open Datasets
* Data sources from SF Data:
    * [Soft Story Properties](https://data.sfgov.org/Housing-and-Buildings/Soft-Story-Properties/beah-shgi/about_data). API Documentation: https://dev.socrata.com/foundry/data.sfgov.org/beah-shgi
    * [San Francisco Seismic Hazard Zones](https://data.sfgov.org/-/San-Francisco-Seismic-Hazard-Zones/re79-p8j5/about_data). API Documentation: https://dev.socrata.com/foundry/data.sfgov.org/re79-p8j5
    * [Soil Liquefaction Hazard Zone](https://data.sfgov.org/Geographic-Locations-and-Boundaries/Soil-Liquefaction-Hazard-Zone/i4t7-35u3/about_data). API Documentation: https://dev.socrata.com/foundry/data.sfgov.org/i4t7-35u3
    * [Landslide Susceptibility Hazard Zones](https://data.sfgov.org/Public-Safety/Landslide-Susceptibility-Hazard-Zones/bna4-itif/about_data). API Documentation: https://dev.socrata.com/foundry/data.sfgov.org/bna4-itif
    * [Analysis Neighborhoods](https://data.sfgov.org/-/Analysis-Neighborhoods/j2bu-swwd/about_data). API Documentation: https://dev.socrata.com/foundry/data.sfgov.org/j2bu-swwd 
    * [Dataset Inventory](https://data.sfgov.org/-/Analysis-Neighborhoods/j2bu-swwd/about_data) for tracking updates


* Data sources from Conservation.ca.gov (State of CA Department of Conservation
    * [California Tsunami Maps](https://www.conservation.ca.gov/cgs/tsunami/maps)
    * To download the above mentioned Tsunami Dataset as a `.shp` file: [Tsunami Hazard Area (shapefiles)](https://www.conservation.ca.gov/cgs/Documents/Publications/Tsunami-Maps/CGS_Tsunami_Hazard_Area_for_Emergency_Planning.zip). Since this is only updated every several years, we can preprocess the geojson in our code one time (convert to geojson and crop to SF) or use an already preprocessed geojson.
    * Currently, this [API](https://services2.arcgis.com/zr3KAIbsRSUyARHG/ArcGIS/rest/services/CA_Tsunami_Hazard_Area/FeatureServer) is used to query the Tsunami dataset.


**Note**: Each DataSF dataset's primer page has a button "Send a Message to the Owner of this Dataset", which is not always functional. If you have dataset-related questions, please use [support@datasf.org](mailto:support@datasf.org).   