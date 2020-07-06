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

## 06/07/2020
* Note Taker [Ryan](https://github.com/RJaBi)
* We resolved the names of Value, Scale, Unit in [Issue 9](https://github.com/ILAFF/ILAFF/issues/9)
* Discussed [measurementJack](https://github.com/ILAFF/ILAFF/pull/20) class.
  * Ryan's first attempt at a class to hold correlator/effective mass info.
  * This class assumes that you already have the jackknife subensembles and means
  * Made the minor tweaks to make this suitable for a pull request
* Discussed briefly the ufuncs for quantity and other Quantity improvements (powers of floats instead of ints, etc)

* Major Questions for next time
  * Is Monday still a good day for meetings?
  * Do we want to enforce 100% test coverage for merges into master - [related issue](https://github.com/ILAFF/ILAFF/issues/6)
  * What do we want the 'class' structure for analysis look like?
      * i.e. Where and when do we calculate and store jackknifes? Separate classes as suggested by measurementJack's existence or otherwise.
***