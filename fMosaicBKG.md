Function for mosasicing of [BKG DEM tiles](https://gdz.bkg.bund.de/index.php/default/digitales-gelandemodell-gitterweite-10-m-dgm10.html)

### Source
https://github.com/terrasys/ScaleP/blob/master/functions/fMosaicBKG.R

### Parameter
* RASTER.DIR -> directory with zipped BKG DEM tiles
* VECTOR.FILE -> name of test site shape file  
* VECTOR.GRID -> name of shape file representing BKG DEM tiles
* MOSAIC.DIR -> directory with resulting mosaic
* RASTER.EPSG -> EPSG code of BGK DEM tiles
* MOSAIC.NAME -> mosaic name
* AGGREGATE -> aggregration factor
* RASTER.FRM -> raster format (asc, tif)

### Result
* [MOSAIC.DIR][MOSAIC.NAME].[RASTER.FRM] -> mosaic result