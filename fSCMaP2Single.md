Function to convert multi-dimensional SCMaP file to single raster files

### Source
https://github.com/terrasys/ScaleP/blob/master/functions/fSCMaP2Single.R

### Parameter
* SCMaP.DIR -> directory containing SCMaP file
* SCMaP.FILE -> name of SCMaP file
* SCMaP.PF -> prefix of coverted raster files
* SCMaP.FRM -> format of SCMaP raster file
* OUT.DIR -> directory with result
* EXTENT = TRUE -> optional export of an extent shape file
* RECSALE = TRUE -> rescale pixel values between 0 and 1
* OUT.FRM -> determine output format (".sgrd" = SAGA GRID, ".asc" = ESRI asc, ".tif" = GeoTiff)

### Result
* [SCMaP.PF][1-X].[OUT.FRM]  -> raster files representing single SCMaP bands