## Measurements at 1 point, 1 date : 

### Soil characteristics - Greece (eco2adapt)
`https://entrepot.recherche.data.gouv.fr/dataset.xhtml?persistentId=doi:10.57745/QJNQVN`

**Evaluation:** Poor, no spatial info, no procedural info

**Contents:**
- [Excel Data File](https://entrepot.recherche.data.gouv.fr/file.xhtml?persistentId=doi:10.57745/0PRNR4&version=1.0)
  - No spatial information
  - Depth info in Excel
  - Contains conversion factors for specific properties
  - UoM as additional row under ObsProps
  - No procedural information
- [Metadata file](https://entrepot.recherche.data.gouv.fr/api/datasets/export?exporter=dataverse_json&persistentId=doi%3A10.57745/QJNQVN)
  - Only administrative info, responsibles



## Measurements at multiple points (x,y are there), 1 date : 

### Large variability of soil microbial diversity and functions in an over 20-year old Eucalyptus grandis plantation
`https://dataverse.cirad.fr/dataset.xhtml?persistentId=doi:10.18167/DVN1/QN22CM `

**Evaluation: **Poor, only relative spatial information, no real coordinates. UoM difficult as mixing in Property. Does include procedure

**Contents:**
- [Excel Data File](https://dataverse.cirad.fr/file.xhtml?fileId=27893&version=1.0#)
  - readme tab contains all columns with description, UoM and methodology
    - includes depth information for all locations
    - Site location is not provided in readme, only name of site "Itatinga Experimental Station, University of São Paulo"
    - spatial information provided in m, but no information on the origin
    - issues with UoM as usually includes compound, should be shifted to ObsProp.
      - Not UoM "mg C g-1 soil DW h-1", ObsProp "Glucose-induced respiration rate"
      - Should be UoM "mg g-1 h-1", ObsProp "Glucose-induced respiration rate as C in soil DW"
  - data file: fairly normal
    - one column includes %, other just provide a fraction, though UoM same  
- [Metadata file](https://dataverse.cirad.fr/api/datasets/export?exporter=dataverse_json&persistentId=doi%3A10.18167/DVN1/QN22CM)
  - in addition to administrative metadata, quite a bit of descriptive content. 
  - Includes keywords, partially even from AgroVoc.


### Dataset of soil and cacao leaf samples collected in all regions of Côte d'Ivoire
`https://dataverse.cirad.fr/dataset.xhtml?persistentId=doi:10.18167/DVN1/PWM9WW `

**Evaluation: **Good!

**Contents:**
- CIV_Cacao_sols Nguessan.txt - metadata
  - Contains ObsProp, UoM and method for all columns
- CIV_Cacao_sols Nguessan.xlsx - data
  - coordinates seem to be WGS84 (or related)
  - some values are colored (red or green), unclear what this means

### Soil characteristics - Finland (eco2adapt)
`https://entrepot.recherche.data.gouv.fr/dataset.xhtml?persistentId=doi:10.57745/USNIMD` 
- same as Greek monitoring (eco2adapt)

**Evaluation: **Poor, no spatial info, no procedural info

**Contents:**
- [dataset](https://entrepot.recherche.data.gouv.fr/dataset.xhtml?persistentId=doi:10.57745/USNIMD)
  - many values include "<", e.g. "< 1"
- [metadata](https://entrepot.recherche.data.gouv.fr/api/datasets/export?exporter=dataverse_json&persistentId=doi%3A10.57745/USNIMD)
  - administrative data full stop

## Measurements at different times, at 1 point (no spatial info) : 
### Soil 4-m profile data
`https://zenodo.org/records/14524990 `

Evaluation: Poor, no spatial info, no procedural info

- [dataset](https://zenodo.org/records/14524990/files/data.xls?download=1)
  - no spatial information, only sample ID
  - ObsProps explained for first table, other tables without explaination
- No additional metadata provided


## Measurements at multiple points and multiple times (will we have this situation in the Mission Soil projects ? I can investigate during MS week the 5-6 nevember) : 
### https://entrepot.recherche.data.gouv.fr/dataset.xhtml?persistentId=doi:10.57745/TVAHUQ 
Long term monitoring of near surface soil temperature i

Evaluation: Excellent!!! Only issue is that some bits are nested in further files, some in french

- [data](https://entrepot.recherche.data.gouv.fr/dataset.xhtml?persistentId=doi:10.57745/TVAHUQ#)
  - additional metadata file in data, includes valuable information, e.g. CRS
    - links to further [metadata files](https://nextcloud.osug.fr/index.php/s/kKqTtPyRMXYQRS3), includes 
      - measurement design
      - information on the sensor model
      - accuracy
      - UoM is hidden, but there 
  - file with spatial information of all locations (CRS described above)
  - Data file clean, ID, Timestamp, Value
    - 
- [metadata](https://entrepot.recherche.data.gouv.fr/api/datasets/export?exporter=dataverse_json&persistentId=doi%3A10.57745/TVAHUQ)
  - mostly administrative, but does include keywords, more than others




### https://entrepot.recherche.data.gouv.fr/dataset.xhtml?persistentId=doi:10.57745/JOZ1NA 

## Measurements with no spatial and temporal information (located in the article probably): 
### https://dataverse.cirad.fr/dataset.xhtml?persistentId=doi:10.18167/DVN1/CUII08 
### https://dataverse.cirad.fr/dataset.xhtml?persistentId=doi:10.18167/DVN1/C7WTZB&version=2.0 
### https://dataverse.cirad.fr/dataset.xhtml?persistentId=doi:10.18167/DVN1/L9SQVO&version=3.0 
### https://dataverse.cirad.fr/dataset.xhtml?persistentId=doi:10.18167/DVN1/TU9DRY&version=1.1 
### https://dataverse.cirad.fr/dataset.xhtml?persistentId=doi:10.18167/DVN1/IJOA5J&version=2.1 
### https://entrepot.recherche.data.gouv.fr/dataset.xhtml?persistentId=doi:10.57745/DPAL0I&version=1.0 
### https://entrepot.recherche.data.gouv.fr/dataset.xhtml?persistentId=doi:10.57745/DPAL0I R
