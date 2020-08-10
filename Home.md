# Welcome to the ScaleP wiki! 

ScaleP is a collection of R functions for the scale-specific prediction of soil properties. The relation between the functions are visualized in Figure 1. Accordingly, three types can be distinguished:
1. PreProzessing functions enable mosaicing of BKG DEM files ([fMosaicBKG](https://github.com/terrasys/ScaleP/wiki/fMosaicBKG)) and converting of any raster files format to SAGA GRID format ([fSCMaP2Single](https://github.com/terrasys/ScaleP/wiki/fSCMaP2Single)) and the aggregation and converting of raster files to polygon shape files ([fGrid2Poly](https://github.com/terrasys/ScaleP/wiki/fGridPoly)).
2. Parametrization functions provide multi-scale terrain attributes ([fTerrA.R](https://github.com/terrasys/ScaleP/wiki/fTerrA)) and the coupling of raster files with polygon shape files ([fZonaSt](https://github.com/terrasys/ScaleP/wiki/fZonaSt)).
3. The actual maschine learning process chain starts with a recursive feature elemination procedure ([fRFE](https://github.com/terrasys/ScaleP/wiki/fRFE)). The prediction of soil classes and numeric soil parameters can be carried out by applying the functions fClasP.R and fNumP.R.


<figure>
<img src="https://github.com/terrasys/ScaleP/blob/master/input/workflow.png" width=75% />
<div<figcaption>Figure 1: Relations between ScaleP functions</figcaption></div>
</figure>

