The structure of an analysis in ILAFF is:

* Read in [configuration file](Configuration-File)
* Ingest data from
  * Chroma
  * Cola
  * Other frameworks?
* This produces a [Correlator](correlator) object
* Subsample the [Correlator](correlator) object, producing
  * [Jackknife](Value) object
  * [Bootstrap](Value) object
* Construct or select a [Model](Model)
* Perform a correlated or uncorrelated fit, returning a [Fit](Fit) object
  * May use a [custom fit](Custom-Fit)
* [Plot](Plot) some combination of fits and data

All steps take into account dimensional analysis through [Units](Units).