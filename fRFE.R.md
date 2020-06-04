Function to [R]ecursive [F]eature [E]limination for the prediction of soil classes and numeric parameters

### Source
https://github.com/terrasys/ScaleP/blob/master/functions/fRFE.R

### Parameter
* RU.DIR -> directory containing reference unit (RU) file
* RU.SHP -> name of reference unit shape file
* TRAIN.DIR
* TRAIN.SHP
* OUT.DIR -> directory containing resulting files
* EPSG -> EPSG code of all data
* T.PM -> column name of target parameter in TRAIN.SHP
* PF.PM -> prefix of explaning attributes, which should be considered
* CLASS=TRUE -> option: classifiation is TRUE
* UPTRAIN=TRUE -> option: if CLASS=TRUE, UPTRAIN function is TRUE

### Result
* 