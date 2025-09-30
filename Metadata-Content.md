# Basic metadata requirements

Where these concepts are stored is dependent on the file structure used for the data

## Spatial
- Coordinate Reference System (CRS)
- Coordinates pair (or geometry)
- Accuracy (if available)
- Upper and lower Depth of Sample (if available)
- Upper and lower Depth of Layer/Horizon (if available)
- Feature of interest (crop, land (site), profile, layer)
  - we'd need to create a codelist for such FoI types

## Measurements
- Observed Property (ideally with URI)
- Measurement Procedure (ideally with URI)
- Unit of Measurement (UoM)
- Sampling date
- Measurement date

## Data in individual fields
- when multiple concepts are lumped (e.g. upper and lower horizon depth), please create a column for each concept, no micro-encodings

# Goal
Provide recommendations for structure for a few basic file types:
- earth observation
- soil maps (predicted data)
- observation data:
   - monitoring network (time series)
   - field surveys for soil mapping
   - (long term) field experiments 

## File Type 1
Split of Spatial and Measurements

### Spatial contains


