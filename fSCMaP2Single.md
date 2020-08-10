Function to convert multi-dimensional SCMaP file to single SAGA GRID files

### Source
https://github.com/terrasys/ScaleP/blob/master/functions/fSCMaP2Single.R

### Parameter
* SCMaP.DIR -> directory containing SCMaP file
* SCMaP.FILE -> name of SCMaP file
* SCMaP.PF -> prefix of coverted SAGA GRID files
* SCMaP.FRM -> format of SCMaP raster file
* OUT.DIR -> directory with result
* EXTENT = TRUE -> optional export of an extent shape file

### Result
* SCMAP[1-X].sgrd  -> raster files representing single SCMaP bands