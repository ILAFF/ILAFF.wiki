Value objects represent a value with an associated error. They can take three forms:
* A ConcreteValue with explicit mean and standard deviation
* A BootstrapValue with a mean value and a set of bootstraps to allow the computation of an error
* A JackknifeValue with a mean value and a set of jackknife sub-ensembles to allow the computation of an error

Both the resampled value types (BootstrapValue and JackknifeValue) should track the ensemble information to aid in calculation of covariance.