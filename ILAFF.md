The structure of an analysis in ILAFF is:

* Read in [configuration file]
* Ingest data from
  * Chroma
  * Cola
  * Other frameworks?
* This produces a [Correlator] object
* Subsample the [Correlator] object, producing
  * [Jackknife](Value) object
  * [Bootstrap](Value) object
* Construct or select a [Model]
* Perform a correlated or uncorrelated fit, returning a [Fit] object
  * May use a [custom fit]
* [Plot] some combination of fits and data

All steps take into account dimensional analysis through [Units].