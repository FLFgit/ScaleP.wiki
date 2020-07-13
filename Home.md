# Welcome to the ScaleP wiki! 

ScaleP is a collection of R functions for the scale-specific prediction of soil properties. The relation between the functions are visualized in Figure 1. Accordingly, three types can be distinguished:
1. PreProzessing functions enable mosaicing of BKG DEM files ([fMosaicBKG.R](https://github.com/terrasys/ScaleP/wiki/fMosaicBKG.R)), the cropping and masking of raster files ([fCropRaster.R](https://github.com/terrasys/ScaleP/wiki/fCropRaster.R)), the aggregation and converting of raster files to polygon shape files ([fGrid2Poly.R](https://github.com/terrasys/ScaleP/wiki/fGridPoly.R)) and converting of any raster files format to SAGA GRID format ([fSCMaP2SAGA.R](https://github.com/terrasys/ScaleP/wiki/fSCMaP2SAGA.R)).
2. Parametrization functions provide multi-scale terrain attributes ([fTerrA.R](https://github.com/terrasys/ScaleP/wiki/fTerrA.R)) and the coupling of raster files with polygon shape files ([fZonaSt.R](https://github.com/terrasys/ScaleP/wiki/fZonaSt.R)).
3. The actual maschine learning process chain starts with a recursive feature elemination procedure ([fRFE.R](https://github.com/terrasys/ScaleP/wiki/fRFE.R)). The prediction of soil classes and numeric soil parameters can be carried out by applying the functions fClasP.R and fNumP.R.


<figure>
<img src="https://github.com/terrasys/ScaleP/blob/master/input/workflow.png" width=75% />
<div<figcaption>Figure 1: Relations between ScaleP functions</figcaption></div>
</figure>

