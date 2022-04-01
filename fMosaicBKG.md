Function for mosaicing of [BKG DEM tiles](https://gdz.bkg.bund.de/index.php/default/digitales-gelandemodell-gitterweite-10-m-dgm10.html)

### Source
https://github.com/FLFgit/ScaleP/blob/master/functions/fMosaicBKG.R

### Parameter
* RASTER.DIR -> directory with zipped BKG DEM tiles
* VECTOR.FILE -> name of test site shape file  
* VECTOR.GRID -> name of shape file representing BKG DEM tiles
* MOSAIC.DIR -> directory with resulting mosaic
* MOSAIC.NAME -> mosaic name
* AGGREGATE -> aggregration factor
* RASTER.FRM -> raster format (asc, tif)
* EXTENT = TRUE -> extent of vector file should be derived
* EXTENT.NAME -> if EXTENT = TRUE then indicate name of resulting EXTENT shape file

### Result
* [MOSAIC.DIR][MOSAIC.NAME].[RASTER.FRM] -> mosaic result (EPSG 25832)
* [MOSAIC.DIR][EXTENT.NAME].[shp] -> shape file of EXTENT shape file (EPSG 25832)
 