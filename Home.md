# Welcome to the ScaleP wiki! 

ScaleP is a collection of R functions for the scale-specific prediction of soil properties. The relation between the functions are visualized in Figure 1. Accordingly, three types can be distinguished:
1. PreProzessing functions comprise the mosaicing of [BKG DEM](https://gdz.bkg.bund.de/index.php/default/digitale-geodaten/digitale-gelandemodelle/digitales-gelandemodell-gitterweite-10-m-dgm10.html) files ([fMosaicBKG](https://github.com/terrasys/ScaleP/wiki/fMosaicBKG)), the subsetting of raster files  ([fCropRaster](https://github.com/terrasys/ScaleP/wiki/fCropRaster)) and the aggregation and converting of raster files to polygon shape files ([fGrid2Poly](https://github.com/terrasys/ScaleP/wiki/fGrid2Poly)). MRS stands for multi-resolution segmentation [Benz et al. 2004](https://doi.org/10.1016/j.isprsjprs.2003.10.002), which can be applied to generate multi-hierachical reference units ([Möller et al. 2008](https://doi.org/10.1002/jpln.200625039), [Möller et al. 2012](https://doi.org/10.1016/j.catena.2011.08.002), [Möller & Volk 2015](https://doi.org/10.1016/j.geoderma.2015.02.003)]). The optional function [fFilterRU](https://github.com/terrasys/ScaleP/wiki/fFilterRU) enables the column-specific filtering of segmentation results. 
2. Parametrization functions provide multi-scale terrain attributes ([fTerrA.R](https://github.com/terrasys/ScaleP/wiki/fTerrA)) and the coupling of raster files with polygon shape files ([fZonaSt](https://github.com/terrasys/ScaleP/wiki/fZonaSt)). Polygon shape files can result from the vectorization of raster files ([fGrid2Poly](https://github.com/terrasys/ScaleP/wiki/fGrid2Poly)) or from a multi-resolution segmentation procedure (MRS). The latter integrates terrain attributes and SCMaP bands and generates multi-hierarchical object structures ([Möller & Volk 2015](https://doi.org/10.1016/j.geoderma.2015.02.003)).
3. The actual maschine learning process chain starts with a recursive feature elimination procedure ([fRFE](https://github.com/terrasys/ScaleP/wiki/fRFE)). The prediction of soil classes and numeric soil parameters can be carried out by applying the functions fClasP.R and fNumP.oR.


<figure>
<img src="https://github.com/terrasys/ScaleP/blob/master/input/Workflow_ScaleP.png" width=75% />
<div<figcaption>Figure 1: Relations between ScaleP functions</figcaption></div>
</figure>

