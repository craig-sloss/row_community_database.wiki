# Processed Dataset -- census


## census.census_relationship

Description: This table identifies the city / region that each census Dissemination Area is in. Join this table to other census data to filter on municipality.

Source tables: unprocessed.census_relationship, various shapefiles not currently on BigQuery

Processing script: Pending merge

Interpretation of rows: Each row represents one census Dissemination Area

Interpretation of columns: 

* DAUID is the census Dissemination Area, as a string

* CSDNAME is the census subdivision name, as a string. This often corresponds to lower-tier municipalities

* CDNAME is the census division name, as a string. This often corresponds to upper-tier municipalities.

Known limitations:

## (documentation template)

Description:

Source tables: 

Processing script: Pending merge

Interpretation of rows:

Interpretation of columns:

Known limitations: