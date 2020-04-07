# Object Serie
Time series include a series of numerical values.

## Principle of representation
The Serie object is composed of the following arguments :
* **Nom :** Character string
* **Len :** Number of values in the series (integer)
* **Serie :** The successive numerical values of the series (dynamic array of real). The most recent value is with 0 index.

## Creation and update functions
* **constructor :** Several creation modes are possible
    * Empty series
    * Series of a given length with values at 0
    * Series of a given length with the values initialized to a given value
    * Series of a given length with the values initialized by distribution between a starting point and an ending point
    * Series created by copying from another series

* **operators :** The operators +, -, += and * are overloaded to combine the values of series of the same length. An additional operation (operator | overloaded) makes it possible to group two series. The assignment (operator = overloaded) is used to copy one series to another. The values of the series are directly accessible (operator []).

* **update :** The functions are as follows:
    * **complete()**: Add a new value in the list
    * **refresh()**: Add a new value in the list and delete the oldest
    * **sousSerie()**: Generation of a series consisting of an extract from a series
    * **init()**: same as constructor
    * **copie()**: same as copy constructor
    * **setNom()**: name setter
    * **setSerie()**: setter of the list of values
    
* **getters :** The functions are as follows:
    * **len()**: number of values in the series
    * **getNom()**: name of the series
    * **serie()**: list of values in the series    

## Functions for analyzing a series
### Statistical values of a series
* **moyenne()**: average value of the series
* **ecartType()**: standard deviation of the series
### Characterization of two series
* **ecDiff()**: average value of the differences (absolute value) between the two series
* **etDiff()**: square root of the mean of the squares of the differences between the two series
### Other
* **pr()**: display of the series
* **json()**: display of the series with Json structure
* **autoCorrelation()**: coming soon

## Transformation functions of a series
### filtered series functions
* **ecretage()**: New series with application of a minimum, maximum threshold for each value
* **lisSpline()**: Generation of a smoothed series by cubic spline of the series
* **lisSA()**: Generation of a smoothed series by simple moving-average filter
* **lisSG()**: Generation of a smoothed series by moving-average Savitzky-Golay filter
* **lisGA()**: Generation of a smoothed series by moving-average gaussian filter
* **lisWA()**: Generation of a smoothed series by weighted-moving-average filter
* **lisES()**: Generation of a smoothed series by exponential smoothing filter
### reduced series functions
* **regPol()**: Generation of a reduced series by polynomial regression of the series
### extended series functions
* **intPol()**: Generation of an extended series by polynomial interpolation of the series
* **intLin()**: Generation of an extended series by linear interpolation of the series
* **intCont()**: Generation of missing terms of a series by cubic polynomial interpolation of the series
* **intSpline()**: Generation of an extended series by cubic spline of interpolation of the series
### Conversion functions
* **codage()**: Transformation of the series into a series of bits by coding each value of the series
* **decodage()**: Transformation of a series of bits into a series of values by decoding each value of the series
* **normalisation()**: Generation of a standardized series (values between -0.5 and +0.5)
* **denormalisation()**: Generation of a denormalized series (inverse function of normalisation)
* **conversion()**: Conversion of a value between a mini and a maxi in an integer between 0 and 2\*\*bits
* **conversionb()**: Conversion of an integer between 0 and 2\*\*bits to a value between a mini and a maxi
* **codbin()**: Conversion of an integer between 0 and 2\*\*bits in a Serie of values 0 or 1 (lenght : bits)
* **decbin()**: Conversion of a Serie of values 0 or 1 in an integer

## Use
See the examples given on the use of the Serie object.
