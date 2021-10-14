# Welcome to the ScaleP wiki! 

ScaleP is a [collection of R functions](https://github.com/FLFgit/ScaleP/blob/master/callScaleP.R) for the scale-specific prediction of soil properties. The relation between the functions are visualized in Figure 1. Accordingly, three types can be distinguished:
1. PreProzessing functions comprise the mosaicing of [BKG DEM](https://gdz.bkg.bund.de/index.php/default/digitale-geodaten/digitale-gelandemodelle/digitales-gelandemodell-gitterweite-10-m-dgm10.html) files ([fMosaicBKG](https://github.com/FLFgit/ScaleP/wiki/fMosaicBKG)), the subsetting of raster files  ([fCropRaster](https://github.com/FLFgit/ScaleP/wiki/fCropRaster)) and the aggregation and converting of raster files to polygon shape files ([fGrid2Poly](https://github.com/FLFgit/ScaleP/wiki/fGrid2Poly)). MRS stands for multi-resolution segmentation [Benz et al. 2004](https://doi.org/10.1016/j.isprsjprs.2003.10.002), which can be applied to generate multi-hierachical reference units ([Möller et al. 2008](https://doi.org/10.1002/jpln.200625039), [Möller et al. 2012](https://doi.org/10.1016/j.catena.2011.08.002), [Möller & Volk 2015](https://doi.org/10.1016/j.geoderma.2015.02.003)]). The optional function [fFilter](https://github.com/FLFgit/ScaleP/wiki/fFilter) enables the column-specific filtering of segmentation results. 
2. Parametrization functions provide multi-scale terrain attributes ([fTerrA.R](https://github.com/FLFgit/ScaleP/wiki/fTerrA)) and enable the coupling of terrain attributes and SCMaP multi-temporal soil reflectance composites ([Rogge et al. 2018](https://doi.org/10.1016/j.rse.2017.11.004)) with polygon shape files ([fZonaTA](https://github.com/FLFgit/ScaleP/wiki/fZonaTA) | [fZonaRS](https://github.com/FLFgit/ScaleP/wiki/fZonaRS)).
3. The actual maschine learning process chain includes three functions:
   * Function ([fRFE](https://github.com/FLFgit/ScaleP/wiki/fRFE)) determines the best combination of explaining variables for the prediction of soil classes and numeric parameters by applying the [R]ecursive [F]eature [E]limination approach.
   * The actual prediction of soil classes and numeric soil parameters is realized by excecuting data mining algorithms, which are embedded within the functions [fClasP](https://github.com/FLFgit/ScaleP/wiki/fClasP) and [fNumP](https://github.com/FLFgit/ScaleP/wiki/fNumP). Function [fEvualate](https://github.com/FLFgit/ScaleP/wiki/fEvaluate) contains definitions of accuracy metrics for classifications. 


<figure>
<img src="https://github.com/terrasys/ScaleP/blob/master/input/WorkflowScaleP.png" width=75% />
<div<figcaption>Figure 1: Relations between ScaleP functions</figcaption></div>
</figure>

