A Timeseries is an ordered sequence of samples with some associated properties. A Timeseries can be contiguous or discontiguous in time, i.e., all samples might have been acquired with no interruptions or not. If they were acquired discontiguously, then the samples acquired in each of those time intervals are called [Segments](404). 

Look at the example below with three discontiguous Segments, where there were interruptions in the acquisition:

![contiguous_discontiguous_timeseries](https://user-images.githubusercontent.com/25588495/167453442-b23f7e5a-e177-4530-9f88-91c6820824bf.png)

### How to instantiate a Timeseries

Give a list of [Segment](404)(s), specify if they are ordered in time, and the properties enumerated below:

* Sampling Frequency (in Hertz, float)
* Units (in [Unit](https://github.com/jomy-kk/IT-PreEpiSeizures/wiki/%5BClass%5D-Unit)) [optional]
* Name (in str) [optional]

#### Example 1: Instantiate a contiguous Timeseries

```
ts = Timeseries([segment1, ], sampling_frequency=64.0, units=Unit.V)
```

#### Example 2: Instantiate a dicontiguous Timeseries

```
ts = Timeseries([segment1, segment2, ], ordered=True, sampling_frequency=64.0, units=Unit.V)
```

If the Segments are not timely ordered, give `ordered=False`:
```
ts = Timeseries([segment1, segment2, ], ordered=False, sampling_frequency=64.0, units=Unit.V)
```

> You don't need to worry about what a Segment is, since it is an internal class of Timeseries. In fact, once you instantiate a Timeseries there's no need to remember about its Segments again. So, in practice, you only need to understand Segments if you are instantiating your own Biosignals and need to provide the Timeseries directly; not when reading Biosignals from files or fetching from a Database. If that is the case, learn [how to instantiate a Segment](404).


### Getters and Setters

You can **get** the following properties:

* `initial_datetime` returns the timestamp of the first sample (in datetime)
* `final_datetime` returns the timestamp of the last sample (in datetime)
* `sampling_frequency` returns the sampling frequency in Hertz (in float)
* `units` returns the units in which samples should be interperted (in [Unit](https://github.com/jomy-kk/IT-PreEpiSeizures/wiki/%5BClass%5D-Unit))
* `name` returns the name of the Timeseries, if it was defined (in str)

You can also **set** `name` after instantiation.

To get the number of samples defined in all the domain of the Timeseries, use `len`. E.g.: `x = len(ts)`

### Indexing

#### One Sample

`x = ts['2022-01-01 12:00']` returns the sample acquired on the first of January 2022 at noon.

`x = ts[datetime(2022, 1, 1, 12)]` returns the same.

> Raises **Index Error** when the given timestamp is not defined, i.e., no sample was acquired at that timestamp.

#### Multiple Samples

`x = ts['2022-01-01 12:00', '2022-01-02 12:00', ...]` returns the sample acquired on the first and second of January 2022 at noon, in a tuple.

`x = ts[datetime(2022, 1, 1, 12), datetime(2022, 1, 2, 12), ...]` returns the same.

> Raises **Index Error** if a given timestamp is not defined, i.e., no sample was acquired at that timestamp.

#### Slices

`ts2 = ts1['2022-01-01 12:00' : '2022-01-01 13:30']` gets the slice of `ts1` from 12 AM to 1:30 PM, and stores it in `ts2`.

`ts2 = ts1[datetime(2022, 1, 1, 12) : datetime(2022, 1, 2, 13, 30)]` returns the same.

> Raises **Index Error** when the interval given is out of boundaries.

### Operations

#### Concatenation

`ts3 = ts1 + ts2` concatenates the beginning of `ts2` to the end of `ts1`, and stores it in `ts3`.

`ts1 += ts2` concatenates the beginning of `ts2` to the end of `ts1`, and stores it in `ts1`.

> Raises **Arithemetic Error** when the Timeseries do not have the same sampling frequency or units; or when the `ts1` comes before `ts2` (in time).

### Statistics

You can get some statistics of the timeseries by calling `timeseries1.x`, where 'x' is:

* `n_samples` gets the number of samples;
* `mean` gets the mean value;
* `variance` gets the variance value;
* `standard_deviation` gets the standard deviation.

