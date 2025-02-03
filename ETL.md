Gist of creating a bounding box for San Francisco and checking that all soft-story property coordinates are inside it.  https://gist.github.com/AdamFinkle/6d373db6b7c0c90a522c32928d94bca3

### Current ETL workflow

![etl](https://github.com/user-attachments/assets/d9f9e9cd-99a7-45cf-986d-b9e4375ce602)

The ETL is triggered weekly by the `etl_to_neon` GitHub Actions workflow. It can also be triggered manually. 

**Note**: During this process, rows are compared by primary keys, and only new data is loaded into the database. However, this approach does not account for cases where existing data has changed.

See the ETL code in the `backend/etl` folder. 

### Tracking updates
Currently, we call external APIs once a week. The source data itself doesn't change often but the metadata is updated regularly. Some datasets have timestamps (such as `data_as_of`) that allow us to track updates. However, the Liquefaction and Tsunami datasets don't have such fields. 
According to a DataSF data scientist, the Soft Story Properties dataset is updated daily by doing drop and replace from the source database in the department of building inspections - so there's no way to know what data has changed without doing a row by row comparison.

DataSF and Conservation.ca.gov don't offer a feature that allows the public to subscribe to updates. When the source data changes, 'Data Last Updated' field on the dataset primer page changes as well. We could use web scraping to detect updates.

There is another option to track updates. The [Inventory](https://data.sfgov.org/City-Management-and-Ethics/Dataset-inventory/y8fp-fbf5) dataset shows when each dataset was last updated. The `data_last_changed_dt` field contains the same timestamp as the primer page info, with the caveat that the dataset inventory is updated once a day, so there is a 24-hour lag.    