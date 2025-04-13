Gist of creating a bounding box for San Francisco and checking that all soft-story property coordinates are inside it.  https://gist.github.com/AdamFinkle/6d373db6b7c0c90a522c32928d94bca3

### Current ETL workflow

![etl](https://github.com/user-attachments/assets/d9f9e9cd-99a7-45cf-986d-b9e4375ce602)

The ETL on the live site is triggered weekly by the `etl_to_neon` GitHub Actions workflow. It can also be triggered manually.

On your local machine, the ETL runs every time the backend container starts and, once that container is started, can be manually run with `docker exec -it datasci-earthquake-backend-1 python backend/etl/soft_story_properties_data_handler.py`.  Another option is to execute startup.sh if you want to re-load all the tables.

**Note**: During this process, rows are compared by primary keys, and only new data is loaded into the database. However, this approach does not account for cases where existing data has changed.

See the ETL code in the `backend/etl` folder. 

### GIS-Related Transformations
#### Geometry Simplification
Handling large and complex geometries, such as MultiPolygons, can lead to performance bottlenecks in the application, e.g. API timeout errors. 
Geometry simplification reduces the complexity of the shapes while maintaining their overall structure and spatial fidelity.

**What Does a Tolerance of 0.00001 Mean?**

The simplification tolerance controls how aggressively the geometry is simplified:

A tolerance of 0.00001 degrees corresponds to approximately 1.11 meters at the equator (in latitude/longitude coordinates).

Any vertex within this threshold is removed or adjusted to create a less detailed, smoother geometry.

#### Choice of spatial reference system (SRID)
SRID 4326 refers to the WGS 84 spatial reference system, which is a globally-recognized standard for geographic coordinates (latitude and longitude). It is the default system used by most geospatial applications, APIs (e.g., Mapbox, Google Maps), and datasets. DataSF also [uses](https://datasf.gitbook.io/draft-publishing-standards/data-structure-and-formats/formats/location-coordinates) SRID 4326.

Note that the Tsunami Dataset originally uses SRID 3857 but is converted to 4326 in the ETL workflow. 

#### Why Use SRID 4326?

Global Compatibility: Most external GIS systems, APIs, and data sources (e.g., OpenStreetMap, Mapbox, or DataSF) use WGS 84 as their reference system.

Ease of Integration: Using SRID 4326 ensures seamless integration with external services and tools that require latitude/longitude coordinates.

Visualization Standards: Most mapping platforms render geographic data assuming it is in SRID 4326.

Spatial Querying: Geometries in SRID 4326 allow for accurate distance calculations and proximity searches in tools like PostGIS.


### Tracking updates
Currently, we call external APIs once a week. The source data itself doesn't change often but the metadata is updated regularly. Some datasets have timestamps (such as `data_as_of`) that allow us to track updates. However, the Liquefaction and Tsunami datasets don't have such fields. 
According to a DataSF data scientist, the Soft Story Properties dataset is updated daily by doing drop and replace from the source database in the department of building inspections - so there's no way to know what data has changed without doing a row by row comparison.

DataSF and Conservation.ca.gov don't offer a feature that allows the public to subscribe to updates. When the source data changes, 'Data Last Updated' field on the dataset primer page changes as well. We could use web scraping to detect updates.

There is another option to track updates. The [Inventory](https://data.sfgov.org/City-Management-and-Ethics/Dataset-inventory/y8fp-fbf5) dataset shows when each dataset was last updated. The `data_last_changed_dt` field contains the same timestamp as the primer page info, with the caveat that the dataset inventory is updated once a day, so there is a 24-hour lag.    