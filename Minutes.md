### Minutes
***
## 22/06/2020
* Note Taker [Ryan](https://github.com/RJaBi)
* Use wiki page on ILAFF 

* 'measurement/correlator' class
  * Need to be able to handle multiple 'independent' variable
    * Some quantities will be a measurement on an ensemble
    * Other's will be a set of measurements on an ensemble
      * i.e. bunch of data points for a set of variables, then a model defines a relationship for the datapoints for (a subset) of those variables, so can then do, i.e. $chi^2$ minimisation on the difference between model and data
  * Would like it to return a 'measurement' class object for future use.
* No distinction between parameters/variables. Just numbers with optional dimensions and optional subsamples
* The value object currently inherits equal comparator from attrs/dataclasses
  * Would also like it to be able to be something without a unit - i.e. just a float
  * New rename/function to describe the lattice spacing/scale
  * Finn to upload today's example pseudo/code with a couple more comments

* Taking suggestions for names for Value, Scale and Unit classes
***