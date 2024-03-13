The following tables are located in row-community-database.unprocessed

## census_relationship

Description: Lookup table defining correspondence between various levels of census geography

Original source: https://www12.statcan.gc.ca/census-recensement/alternative_alternatif.cfm?l=eng&dispext=zip&teng=2021_98260004.zip&k=%20%20%20%20%202173&loc=//www12.statcan.gc.ca/census-recensement/2021/geo/sip-pis/dguid-idugd/files-fichiers/2021_98260004.zip

Processing script: Pending merge

Material modifications from source: None

Metadata link: https://www150.statcan.gc.ca/n1/en/pub/98-26-0003/982600032021001-eng.pdf?st=12u5SkQM

Known limitations: None

## census2021

Description: Download census dataset fron StatCan and uploading unprocessed dataset to BigQuery

Original source: https://www12.statcan.gc.ca/census-recensement/2021/dp-pd/prof/details/download-telecharger/comp/GetFile.cfm?Lang=E&FILETYPE=CSV&GEONO=006_Ontario

Processing script: 

Material modifications from source: 
1. Kept specific columns:'DGUID','GEO_LEVEL','GEO_NAME', 'CHARACTERISTIC_NAME', 'C1_COUNT_TOTAL','C10_RATE_TOTAL'
2. Filtered to GEO_LEVEL' is equal 'Dissemination area'

Metadata link:

Known limitations: N/A


## (documentation template)

Description:

Original source:

Processing script:

Material modifications from source:

Metadata link:

Known limitations:
