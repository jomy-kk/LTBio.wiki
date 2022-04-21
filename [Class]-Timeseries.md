A Timeseries is an ordered sequence of samples with some associated properties. Properties such as the units at which the samples were measured or the sampling frequency.

### How to instantiate a Timeseries

Give an array of samples and the properties enumerated below. 

### Properties

* Sampling Frequency (in Hz)
* Units (in Unit)
* Initial Datetime (in Datetime)
* Name (in str) -- optional

### Getters and Setters

You can only reset the name after instantiation. Units and sampling frequency are get-only.

### Operations

#### Concatenation

`timeseries3 = timeseries1 + timeseries2` concatenates the beginning of `timeseries2` to the end of `timeseries1`, and stores it in `timeseries3`.

`timeseries1 += timeseries2` concatenates the beginning of `timeseries2` to the end of `timeseries1`, and stores it in `timeseries1`.

#### Slicing

`timeseries2 = timeseries1['2022-01-01 12:00' : '2022-01-01 13:30']` gets the slice of `timeseries1` from 12 AM to 1:30 PM, and stores it in `timeseries2`.

`timeseries1.trim('2022-01-01 12:00', '2022-01-01 13:30')` achieves the same result, but changes the original object `timeseries1`.

### Statistics

You can get some statistics of the timeseries by calling `timeseries1.x`, where 'x' is:

* `n_samples` gets the number of samples;
* `mean` gets the mean value;
* `variance` gets the variance value;
* `standard_deviation` gets the standard deviation.

