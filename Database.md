For **local** development, we use PostgreSQL running in a Docker container with the following setup:

- **Data Persistence**: Configured to use a Docker volume to retain database files between container restarts.

- **Initialization Script**: Executes `backend/database/init_db.py` script to create tables and scripts in `backend/etl` folder to load the data upon build.

- **Geospatial Support**: PostGIS extension installed for spatial data handling.

- **Networking**: Exposed on the default PostgreSQL port (5432) and linked to the backend container within the Docker network.

### GIS-Related Dataset Choices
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



### [Database Tables](./Database-Tables)
Note that not all database tables are currently used. Tables `neighborhoods` and `addresses` can potentially be used in the future. The data in the tables `landslide_zones` and `seismic_hazard_zones` doesn't seem to be complete - we are waiting for the DataSF updates.  
 
![er diagram](https://github.com/user-attachments/assets/837d1291-359c-446a-b7db-a1d018a11b3b)
