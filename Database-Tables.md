## QuakeSafe Database Tables
* Quotes in description denotes text used by data source e.g. SFData

### soft_story_properties
Data of the Soft Story table from SFData. SFData points' precision is different from the MapBox points' precision. The MapBox standard is prioritized, however, if an address can't be resolved by MapBox, the original SFData coordinates are used.  

| Column Name      | Data Type                      | Constraints       | Description                                                |
|------------------|--------------------------------|-------------------|------------------------------------------------------------|
| identifier       | integer                        | Primary Key       | Autoincremented                                                           |
| block            | varchar                        |                   | "Assessor block number"                                               |
| lot              | varchar                        |                   | "Assessor lot number"                                                  |
| parcel_number    | varchar                        |                   | "Full assessor parcel number (block + lot)"                                              |
| property_address | varchar                        | Not Null          | "The address of the property, excluding city and state" e.g. 1031 HYDE ST.                                            |
| address          | varchar                        | Not Null          | "Full address of the property, including city and state" e.g 1031 HYDE ST, SAN FRANCISCO CA                                                    |
| tier             | integer                        |                   | "Properties identified under Mandatory Soft Story Program have been divided into four tiers" representing different types of buildings (e.g. Tier 2 "Buildings containing 15 or more dwelling units, except for buildings assigned to Tier I or Tier IV".                                       |
| status           | varchar                        |                   | Current compliance status.                                             |
| bos_district     | integer                        |                   | "Board of Supervisors district number"                              |
| point            | geometry(point, 4326)          |                   | "Latitude and longitude for mapping on the platform", property point geometry.                               |
| sfdata_as_of     | timestamp                      |                   | Timestamp of data collection by SFData.                               |
| sfdata_loaded_at | timestamp                      |                   | Timestamp of data load by SFData.                                     |
| update_timestamp | timestamp                      |                   | Timestamp of data load on our database.                                                           |
| point_source     | varchar                        |                   | Source of coordinates: either sfdata or mapbox.    

---

### seismic_hazard_zones
All data of the Seismic Hazard table from SFData. 

| Column Name      | Data Type                      | Constraints       | Description                                                |
|------------------|--------------------------------|-------------------|------------------------------------------------------------|
| identifier       | integer                        | Primary Key       |                                                            |
| geometry         | geometry(multipolygon, 4326)   |                   | Defines seismic hazard areas as multipolygon geometries.    |
| update_timestamp | timestamp                      |                   | Timestamp of data load on our database.                                                           |


---

### tsunami_zones
Data of the Tsunami Hazard table from conservation.ca.gov for County of San Francisco. 


| Column Name      | Data Type                      | Constraints       | Description                                                |
|------------------|--------------------------------|-------------------|------------------------------------------------------------|
| identifier       | integer                        | Primary Key       |                                                            |
| evacuate         | varchar                        | Not Null          | Evacuation status (Yes or No).                             |
| county           | varchar                        | Not Null          | County name (Always San Francisco)                         |
| global_id        | varchar                        | Not Null          |                                                            |
| shape_length     | float                          |                   |                                                            |
| shape_area       | float                          |                   |                                                            |
| geometry         | geometry(multipolygon, 4326)   | Not Null          | Multipolygon of tsunami risk area. Data ingested as Multipolygons with SRID 3857 but transformed to SRID 4326.        |
| update_timestamp | timestamp                      |                   | Timestamp of data load on our database.                                                           |


---

### liquefaction_zones
All data of the Soil Liquefaction Hazard Zone table from SFData. 
| Column Name      | Data Type                      | Constraints       | Description                                                |
|------------------|--------------------------------|-------------------|------------------------------------------------------------|
| identifier       | varchar                        | Primary Key       | Composed of length, area and liquefaction susceptibility.                                                           |
| geometry         | geometry(multipolygon, 4326)   | Not Null          | Defines liquefaction zones as multipolygon geometries.     |
| liq              | varchar                        |                   | Susceptibility level - High (H) or Very High (VH).                                       |
| shape_length     | float                          |                   | "Polygon length"                                                           |
| shape_area       | float                          |                   | "Polygon area"                                                           |
| update_timestamp | timestamp                      |                   |  Timestamp of data load on our database.                                                          |


---

### landslide_zones
All data of the Landslide Susceptibility Hazards Zones table from SFData. 
| Column Name      | Data Type                      | Constraints       | Description                                                |
|------------------|--------------------------------|-------------------|------------------------------------------------------------|
| identifier       | integer                        | Primary Key       |                                                            |
| the_geom         | geometry(multipolygon, 4326)   |                   | Defines landslide zones as multipolygon geometries.         |
| gridcode         | integer                        |                   | "Value used for visualization"                                                           |
| sum_shape        | float                          |                   | "Total sum of polygon shape"                                                           |
| shape_length       | float                          |                   | "planar length of the poly"                                                           |
| created_us       | string                          |                   | "user created data"                                                           |
| created_da       | timestamp                          |                   | "The date the value for this column was created"                                                           |
| last_edited       | string                          |                   | "The date the value for this column was edited"                                                           |
| last_edi_1       | timestamp                          |                   | "Duplicate of the date the value for this column was edited"                                                           |
| shape_Le_1       | float                          |                   | "Duplicate of planar length of the poly"                                                           |
| shape_area       | float                          |                   |  "Planar area of the poly"                                                          |
| update_timestamp | timestamp                      |                   | Timestamp of data load on our database.                                                           |


---

### neighborhoods

| Column Name      | Data Type                      | Constraints       | Description                                                |
|------------------|--------------------------------|-------------------|------------------------------------------------------------|
| identifier       | integer                        | Primary Key       |                                                            |
| neighborhood            | varchar                        |                   | Neighborhood name.                                          |
| geometry         | geometry(multipolygon, 4326)   |                   | Defines neighborhood boundaries as multipolygon. geometries. |
| update_timestamp | timestamp                      |                   | Timestamp of data load on our database.                                                           |

