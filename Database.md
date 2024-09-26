[Initial database schema](https://dbdiagram.io/d/datasci-earthquake-66da051deef7e08f0ed5c582)

## QuakeSafe Data Tables

### neighborhoods

| Column Name      | Data Type                      | Constraints       | Description                                                |
|------------------|--------------------------------|-------------------|------------------------------------------------------------|
| identifier       | integer                        | Primary Key       |                                                            |
| neighborhood            | varchar                        |                   | Neighborhood name.                                          |
| geometry         | geometry(multipolygon, 4326)   |                   | Defines neighborhood boundaries as multipolygon geometries. |
| update_timestamp | timestamp                      |                   | Timestamp of data load on our database.                                                           |


---


### seismic_hazard_zones

| Column Name      | Data Type                      | Constraints       | Description                                                |
|------------------|--------------------------------|-------------------|------------------------------------------------------------|
| identifier       | integer                        | Primary Key       |                                                            |
| the_geom         | geometry(multipolygon, 4326)   |                   | Defines seismic hazard areas as multipolygon geometries.    |
| update_timestamp | timestamp                      |                   | Timestamp of data load on our database.                                                           |


---


### liquefaction_zones

| Column Name      | Data Type                      | Constraints       | Description                                                |
|------------------|--------------------------------|-------------------|------------------------------------------------------------|
| identifier       | integer                        | Primary Key       |                                                            |
| the_geom         | geometry(multipolygon, 4326)   |                   | Defines liquefaction zones as multipolygon geometries.      |
| susceptibility   | varchar                        |                   | Susceptibility level.                                       |
| shape_length     | float                          |                   |                                                            |
| shape_area       | float                          |                   |                                                            |
| update_timestamp | timestamp                      |                   |  Timestamp of data load on our database.                                                          |


---

### landslide_zones

| Column Name      | Data Type                      | Constraints       | Description                                                |
|------------------|--------------------------------|-------------------|------------------------------------------------------------|
| identifier       | integer                        | Primary Key       |                                                            |
| the_geom         | geometry(multipolygon, 4326)   |                   | Defines landslide zones as multipolygon geometries.         |
| gridcode         | integer                        |                   |                                                            |
| sum_shape        | float                          |                   |                                                            |
| shape_leng       | float                          |                   |                                                            |
| shape_Le_1       | float                          |                   |                                                            |
| shape_area       | float                          |                   |                                                            |
| update_timestamp | timestamp                      |                   | Timestamp of data load on our database.                                                           |


---

### tsunami_zones

| Column Name      | Data Type                      | Constraints       | Description                                                |
|------------------|--------------------------------|-------------------|------------------------------------------------------------|
| identifier       | integer                        | Primary Key       |                                                            |
| evacuate         | varchar                        |                   | Evacuation status.                                          |
| county           | varchar                        |                   | County name.                                                |
| gis_link         | varchar                        |                   | GIS link.                                                   |
| kmz_link         | varchar                        |                   | KMZ link.                                                   |
| map_link         | varchar                        |                   | Map link.                                                   |
| label            | varchar                        |                   | Label.                                                      |
| shape_leng       | float                          |                   |                                                            |
| shape_area       | float                          |                   |                                                            |
| geometry         | geometry(multipolygon, 4326)   |                   | Data ingested as PolygonZ but stored as MultiPolygon.       |
| update_timestamp | timestamp                      |                   | Timestamp of data load on our database.                                                           |


---

### soft_story_properties

| Column Name      | Data Type                      | Constraints       | Description                                                |
|------------------|--------------------------------|-------------------|------------------------------------------------------------|
| identifier       | integer                        | Primary Key       |                                                            |
| block            | varchar                        |                   | Block number.                                               |
| lot              | varchar                        |                   | Lot number.                                                 |
| parcel_number    | varchar                        |                   | Parcel number.                                              |
| property_address | varchar                        |                   | Property address.                                           |
| address          | varchar                        |                   | Address.                                                    |
| tier             | integer                        |                   | Tier classification.                                        |
| status           | varchar                        |                   | Current status.                                             |
| bos_district     | integer                        |                   | Board of Supervisors district.                              |
| point            | geometry(point, 4326)          |                   | Property point geometry.                                    |
| sfdata_as_of     | timestamp                      |                   | Timestamp of data collection by SFData.                               |
| sfdata_loaded_at | timestamp                      |                   | Timestamp of data load by SFData.                                     |
| update_timestamp | timestamp                      |                   | Timestamp of data load on our database.                                                           |


---
