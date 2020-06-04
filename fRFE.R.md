Function to [R]ecursive [F]eature [E]limination for the prediction of soil classes and numeric parameters

### Source
https://github.com/terrasys/ScaleP/blob/master/functions/fRFE.R

### Parameter
* RU.DIR -> directory containing reference unit (RU) file
* RU.SHP -> name of reference unit shape file
* SAMPLE.DIR -> directory containing sample data set
* SAMPLE.SHP -> name of sample data set
* PART -> proportion of training and test data set [0...1]
* OUT.DIR -> directory containing resulting files
* EPSG -> EPSG code of all data
* T.PM -> column name of target parameter in TRAIN.SHP
* PF.PM -> prefix of explaning attributes, which should be considered
* CLASS=TRUE -> option: classifiation is TRUE
* UPTRAIN=TRUE -> option: if CLASS=TRUE, UPTRAIN function is TRUE

### Result
* [SAMPLE.SHP]_[T.PM]_RFE_BestVariables.txt -> list of best performing variables
* [SAMPLE.SHP]_[T.PM]_RFE_OA.txt -> model overall accuracy
* [SAMPLE.SHP]_[T.PM]_RFE_IMP.csv -> variable importance of best performing variables
* [SAMPLE.SHP]_[T.PM]_RFE_ACC.csv -> variable-specific accuracy metrics
* [SAMPLE.SHP]_[T.PM]_RFE.pdf -> plot of variable-specific accuracy metrics

#### Numeric prediction
* [SAMPLE.SHP]_[T.PM]_DP.pdf  -> density end ECDF plots of training and test data sets

#### Classification
* [SAMPLE.SHP]_[T.PM]_BP.pdf -> barplot of class proportions for test and training data
* [SAMPLE.SHP]_[T.PM]_RFE_CV.csv -> confusion matrix