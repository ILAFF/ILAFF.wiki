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

## 18/08/2020
* Note Taker [Ryan](https://github.com/RJaBi)
* Discussed the numpy changes referenced in [Issue 22](https://github.com/ILAFF/ILAFF/issues/22), [Issue 17](https://github.com/ILAFF/ILAFF/issues/17)
  * Finn is making good progress on this
  * Needs documentation
* Discussed measurement/correlator class
  * How do we handle i.e. multiple independent variables for (single) dependent variable
  * Notation on what we call stuff in this class.
  * Decided, yes single dependent variable
  * Mapping of some description for the independent variable
     * Dictionary? Broadcast?
  * How do we get this to play nicely with a symbolic algebra fitter?
     * Do a separate wrapper class with predefined variables such as time, enabling a time fit
     * Prewrapped (simpler) version of the interface to provide a simpler interface -i.e. correlator object (wrapper on measurement object)
  * Want the jackknife/mean to be functions/method - which are pure, i.e. give new object
* **Really key to have a simple layer - i.e. load correlator, take effective mass, plot - in few, easy to understand lines.**
* But also want to enable people to do the complicated, multi-dimensional fits, etc - i.e. use measurement object?

* How is the symbolic algebra/automatic diff. going to work? Strings.
  * Python shenanigans.
* Plotting wrappers - around i.e. the correlator - but think about this later.
* Keen on using the [resample](https://github.com/resample-project/resample) package - Don't rewrite yet another jackknifing function
  * Need to have a look at how this package once they do the 1.0.0 update
***

## 01/09/20
* Note Taker [Ryan](https://github.com/RJaBi)
* Mostly discussed how resample works and got a numpy array of jackknife means from their generator object
* Ryan showed his extremely work in progress measurement class.
* Ryan to get jackknife errors working on his branch (measurementJack)
* Rob to look at measurementJack, have a look at bootstrap
* Finn is keen to get numpy-integration branch into master
  * Needs more test cases for all of them - 1 for each method at least - Everyone should have a go at this. - Particularly Rob
  * A couple more methods to be added - 1 is einsum (einstein notation matrix operations), 2) 'blocks'
  * Missing methods from standard np ndarray - i.e. array.shape rather than np.shape(array)
  * Docs
* Finn wants ergonomic fitting - we should define this by example
  * Arbitrary functions with an arbitrary cost
  * Simple to do simple things.

***

## 29/09/20
* Note Taker [Ryan](https://github.com/RJaBi)
* Discussed the tests for Quantity/Units. Rob is making good progress
* Complex numbers are allowed to be dimensionfull
* Discussing feature/fitting - xarray
  * How does it do fitting.
  * Lambda functions of i.e. ratios of correlators - also could pre-process the ratio into the Dataset
  * xarray tries really hard to strip units of 'coords'. This is undesired behaviour. Think behaving correctly but causes coords to behave differently than the other axes.
    * Unknown how bad of an effect this will have long time.
  * Currently can't have different units for things on multiple ensembles
    * Solution for now is to just make them all same lattice unit - or convert physical
    * Later solution may be to re-implement Dataset
  * Use mask on Dataset to select time window using xarray API -> isel? or indexing with dictionary as key
* Need to work on documentation