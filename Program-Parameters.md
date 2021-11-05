## 01_parameters_program.R

<br>


* **dirinput** : specifies the directory where the CMD instance is located.

* **gap_allowed_thisdatasource** : states that you want to consider consecutive observation periods as continuous even if they have a gap; as a default, this number is 1.

* **datasources_prescriptions** : the data sources present in this list has prescriptions instead of dispensations

``` 
dirinput <- "C:/YourPath/ConcePTIONAlgorithmPregnancies/CDMInstances/" 
gap_allowed_thisdatasource <- ifelse(thisdatasource == "DatasourceName", GapAllowed (int, default = 1), 1) 
datasources_prescriptions <- c("DatasourceName") 
```

<

