The structure of an analysis in ILAFF is:

* Read in [configuration file](Configuration-File)
  * (Noting that functions can alternatively be called from a script as well)
* Ingest data from
  * Chroma
  * Cola
  * Other frameworks?
* This produces a [Correlator](Correlator) object
* Subsample the [Correlator](Correlator) object, producing
  * [Jackknife](Value) object
  * [Bootstrap](Value) object
* Perform numerical manipulation of data in [Correlator](Correlator) object (multiply by numerical factors, take ratios, numerically integrate etc)
* Construct or select a [Model](Model)
* Perform a correlated or uncorrelated fit, returning a [Fit](Fit) object
  * May use a [custom fit](Custom-Fit)
* [Plot](Plot) some combination of fits and data

All steps take into account dimensional analysis through [Units](Units).