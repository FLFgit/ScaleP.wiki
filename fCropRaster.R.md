Function to crop one- or multi.dimensional raster files

### Source
https://github.com/terrasys/ScaleP/blob/master/functions/fCropRaster.R

### Parameter
* RU.DIR -> Verzeichnis mit der Bezugseinheitendatei
* RU.SHP -> Name der Bezugseinheitendatei (Shape-Format)
* RASTER.DIR -> Verzeichnis mit Rasterdatei
* RASTER.GRD -> Name der Rasterdatei
* RASTER.FRM -> Dateiformat der Rasterdatei (*.tif, *.asc, *.sgrd)
* RASTER.EPSG EPSG-Code der Rasterdatei
* MULTI=FALSE -> ein- oder mehrdimensionale Rasterdatei
* EXTENT=FALSE -> Verwendung des Umfangs der Bezugseinheitendatei

### Result
* [RASTER.DIR][RASTER.GRD]_CROP.[RASTER.FRM] ->	Name der Ergbnisdatei
