Function to crop one- or multi.dimensional raster files

### Source
https://github.com/terrasys/ScaleP/blob/master/functions/fCropRaster.R

### Parameter
* RU.DIR -> directory with reference unit file
* RU.SHP -> reference unit file (shape format)
* RASTER.DIR -> directory with raster file
* RASTER.GRD -> name of raster file
* RASTER.FRM -> format of raster file (*.tif, *.asc, *.sgrd)
* RASTER.EPSG -> EPSG code of raster file
* MULTI=FALSE -> Option: one- or multi-dimensional raster file
* EXTENT=FALSE -> Option: using extent or mask for cropping

### Result
* [RASTER.DIR][RASTER.GRD]_CROP.[RASTER.FRM] ->	name of resulting raster file
