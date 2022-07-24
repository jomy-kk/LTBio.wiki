With the goal of abstracting programming technicalities in mind, we have developed a framework to manage all your long-term biosignals and to deal with all the analysis process for you. The days of infinite debugging of data structures and np.shape errors are officially over! 🥳

**New to LongTermBiosignals? <a href="Get Started">Get started here</a>.**


# 📑 API Reference

The LTBio framework is divided into 7 packages to facilitate navigation:

* biosignals
* clinical
* processing
* features
* ml
* decision
* pipeline

It works just like a grocery store with 7 sections, so you grab whatever you need from each of them to conduct your analysis.

## ⏦ biosignals


### Timeseries

__________

#### Initializer

```
Timeseries(samples, initial_datetime, sampling_frequency, units = None, name = None)
```

Instantiates a Timeseries with a contiguous sequence of samples.

Parameters:
        
* `samples` _(ndarray | list | tuple)_ :
The samples to store, without interruptions.

* `initial_datetime` _(datetime)_:
The date and time of the first sample.

* `sampling_frequency` _(float | Frequency)_:
The frequency at which the samples where sampled.

* `units` _(Unit)_:
The physical units of the variable measured.

* `name` _(str)_:
A symbolic name for the Timeseries. It is mentioned in plots, reports, error messages, etc.

__________

#### Alternative Initializer

```
Timeseries.withDiscontiguousSegments(segments_by_time, sampling_frequency, units = None, name = None)
```

Instantiates a Timeseries with discontiguous sequences of samples.

Parameters:

* `segments_by_time` _( dict [ datetime, ndarray | list | tuple ] )_:
The sequence of samples to store as separate Segments, in the format { datetime: [, ... ], ... }.

* `initial_datetime` _(datetime)_:
The date and time of the first sample.

* `sampling_frequency` _(float | Frequency)_:
The frequency at which the samples where sampled.

* `units` _(Unit)_:
The physical units of the variable measured.

* `name` _(str)_:
A symbolic name for the Timeseries. It is mentioned in plots, reports, error messages, etc.

__________

#### Properties

Read only:

* `samples` _(ndarray)_:
Contiguous or discontiguous sequence of samples.

* `sampling_frequency` _(float)_:
The frequency at which the samples were acquired, in Hz.

* `units` _(Unit)_:
The physical unit at which the samples should be interpreted.

* `events` _(tuple[Event])_:
The events timely associated to the Timeseries.

* `initial_datetime` _(datetime)_:
The date and time of the first sample.

* `final_datetime` _(datetime)_:
The date and time of the last sample.

* `duration` _(timedelta)_:
The total time of acquired samples, excluding interruptions.

* `domain` _(tuple[DateTimeRange])_:
The intervals of date and time in which the Timeseries is defined, i.e., samples were acquired.

* `is_equally_segmented` _(bool)_:
The logic value stating if each interval in the domain has the same duration.

* `segment_duration` _(timedelta)_:
Duration of all segments, if is_equally_segmented is True.

Read and Write:

* `name` _(str)_:
The name of the Timeseries, if any.

__________

#### append

```
append(initial_datetime, samples)
```
Appends a new sequence of samples in a separate Segment.

Parameters:

* `initial_datetime` _(datetime)_: The date and time of the first sample in `samples`.
* `samples` _(ndarray | list | tuple)_: The sequence of samples to add as a separate Segment.

Returns: `None`

Raises:
* `AssertionError`: If the given `initial_datetime` comes before the date and time of the last sample in the timeseries.

__________

#### associate

```
associate(events)
```

Timely associates an Event with the Timeseries. Events have names that serve as keys. If keys are given,
i.e. if `events` is a `dict`, then the Event names are override.

Parameters:

* `events` _(Event | Collection[Event] | Dict[str, Event])_: One or multiple Event objects..

Returns: `None`

Raises:
* `ValueError`: If an Event of `events` is outside of the timeseries' domain.
* `NameError`: If an Event of `events` has name already associated with another Event. Cannot have two Events with the same name.

__________

#### dissociate

```
dissociate(event_name)
```

Removes any association the Timeseries has with an Event with the given name.

Parameters:

* `event_name` _(str)_: The name of the Event to dissociate.

Returns: `None`

Raises:
* `NameError`: If there's no Event named `event_name` associated to the Timeseries.

__________

#### to_array

```
to_array()
```

Converts Timeseries to numpy.ndarray, only if it contains just one Segment.

Returns: 

`samples` _(ndarray)_: An array with the Timeseries' samples.

Raises:
* `AssertionError`: If it contains more than one Segment.

__________

### Event

```
Event(name, onset)
Event(name, offset)
Event(name, onset, offset)
```

Parameters:

* `name` _(str)_: A short label associated to the meaning of the event.
* `onset` _(datetime, str)_, _optional_: When the event starts.
* `offset` _(datetime, str)_, _optional_: When the event ends.

Raises:
* `AssertionError`: Neither an `onset` nor an `offset` were given.
* `AssertionError`: If the `offset` comes before the `onset`.

__________

#### Properties

Read only:

* `has_onset` _(bool)_:
True if an onset was declared.

* `has_offset` _(bool)_:
True if an offset was declared.

* `duration` _(timedelta)_:
The amount of time between onset and offset.

* `domain` _(DateTimeRange)_:
The time interval [`onset`, `offset`[.

* `name` _(str)_:
The label associated at instantiation. Cannot be changed.

Read and Write:

* `onset` _(datetime)_:
When the event starts.

* `offset` _(datetime)_:
When the event ends.

__________

## modalities

### Biosignal

In the following, `X` is any type of `Biosignal`, namely: `ACC`, `ECG`, `EDA`, `EEG`, `EMG`, `HR`, `PPG`, `RESP`, or `TEMP`.


#### Instantiation with Ad-hoc Timeseries

```
X(timeseries, source = None, patient = None, acquisition_location = None, name = None)
```

Parameters:

* `timeseries` _(dict[str|BodyLocation, Timeseries])_: Collection of channels (Timeseries) keyed by a channel name (str or BodyLocation).
* `source` _(BiosignalSource), optional_: From which institution or device did the biosignal came from.
* `patient` _(Patient), optional_: From whom the biosignal was acquired.
* `acquisition_location` _(BodyLocation), optional_: Where in the body was the biosignal was acquired.
* `name` _(str), optional_: A name to be associated to the biosignal.

__________

#### Instantiation from data files

```
X(timeseries, source, patient = None, acquisition_location = None, name = None)
```

Parameters:

* `timeseries` _(str)_: The path to the directory containing all the files to read.
* `source` _(BiosignalSource)_: From which institution or device did the biosignal came from.
* `patient` _(Patient), optional_: From whom the biosignal was acquired.
* `acquisition_location` _(BodyLocation), optional_: Where in the body was the biosignal was acquired.
* `name` _(str), optional_: A name to be associated to the biosignal.

Raises:
* `ValueError`: If no valid `source` is given.

__________

#### Instantiation from .biosignal file

```
Biosignal.load(filepath)
```

Parameters:

* `filepath` _(str)_: The path (directory + name) the biosignal is.

__________

#### Properties

Read only:

* `channel_names` _(tuple [str | BodyLocation])_:
Returns a tuple with the labels associated to every channel.

* `patient_code` _(str | int)_:
Returns the code of the associated Patient, or 'n.d.' if none was provided.

* `patient_conditions` _(set[MedicalCondition])_:
Returns the set of medical conditions of the associated Patient, or None if no Patient was associated.

* `acquisition_location` _(BodyLocation)_:
Returns the associated acquisition location, or None if none was provided.

* `source` _(BiosignalSource)_:
Returns where the data was read, or None if was not specified.

* `type` _(subclass of Biosignal)_:
Returns the biosignal modality class. E.g.: ECG, EMG, EDA, ...

* `initial_datetime` _(datetime)_:
The initial datetime of the channel that starts the earliest.

* `final_datetime` _(datetime)_:
The final datetime of the channel that ends the latest.

* `domain` _(tuple[DateTimeRange])_:
The union of time intervals in which a channel is defined. Attributes only exists for 1-channel Biosignals.

* `events` _(tuple[Event])_:
The associated Events, ordered by datetime.

* `sampling_frequency` _(float)_:
Returns the sampling frequency of all channels, if equal. Attribute does not exist if all channels don't share the same sampling frequency.

Read and Write:

* `name` _(datetime)_:
The associated name.

__________

#### set_channel_name

```
set_channel_name(current, new)
```

Allows to rename the name of an existing channel.

Parameters:

* `current` _(str | BodyLocation)_: The current channel name.
* `new` _(str | BodyLocation)_: To which the channel name should be changed.

Returns: `None`

Raises:
* `AttributeError`: No channel named `current` exists.

__________

#### set_event_name

```
set_event_name(current, new)
```

Allows to rename the name of an associated Event.

Parameters:

* `current` _(str)_: The current Event name.
* `new` _(str)_: To which the Event name should be changed.

Returns: `None`

Raises:
* `AttributeError`: There is no Event named `current` associated.

__________

#### delete_events

```
delete_events()
```

Removes the association it has with any Event.

Returns: `None`

__________

#### filter

```
filter(filter_design)
```

Filters every channel with the filter design given.

Parameters:

* `filter_design` _(Filter)_: A Filter object describing the digital filter design.

Returns:

`code` _(int)_: 0 if the filtering is applied successfully.

__________

#### undo_filters

```
undo_filters()
```

Restores the raw samples of every channel, eliminating the action of any applied filter.

Returns: `None`

__________

#### resample

```
resample(frequency)
```

Resamples every channel to the new sampling frequency given, using Fourier method.

Parameters:

* `frequency` _(float)_: Description.

Returns: `None`

__________

#### plot

```
plot(show = True, save_to = None)
```

Plots the amplitude in time of every channel.

Parameters:

* `show` _(bool)_: True if plot is to be immediately displayed; False otherwise.
* `save_to` _(str)_:  A path to save the plot as an image file; If none is provided, it is not saved.

Returns: `None`

__________

#### plot_spectrum

```
plot_spectrum(show = True, save_to = None)
```

Plots the Bode plot of every channel.

Parameters:

* `show` _(bool)_: True if plot is to be immediately displayed; False otherwise.
* `save_to` _(str)_:  A path to save the plot as an image file; If none is provided, it is not saved.

Returns: `None`

__________

#### plot_summary

```
plot_summary(show = True, save_to = None)
```

Plots a summary of relevant aspects of common analysis of each Biosignal modality.

Parameters:

* `show` _(bool)_: True if plot is to be immediately displayed; False otherwise.
* `save_to` _(str)_:  A path to save the plot as an image file; If none is provided, it is not saved.

Returns: `None`

__________

#### apply_operation

```
apply_operation(operation, **kwargs)
```

Applies `operation` in-place to every channel's samples.

Parameters:

* `operation` _(Callable)_: Any procedure that receives a ndarray of samples as first argument, and returns a ndarray fo the same size as well.
* `**kwargs` _(dict)_: Other arguments to be passed to `operation`.

Returns: `None`

__________

#### invert

```
invert(channel_name=None)
```

Inverts the amplitude axis of all channels or of a specific channel.

Parameters:

* `channel_name` _(str), optional_: If given, applies the inversion only to the channel of this name.

Returns: `None`

__________

#### associate

```
associate(events)
```

Timely associates an Event with the biosignal. Events have names that serve as keys. If keys are given,
i.e. if `events` is a `dict`, then the Event names are overridden.

Parameters:

* `events` _(Event | Collection[Event] | Dict[str, Event])_: One or multiple Event objects.

Returns: `None`

Raises:
* `ValueError`: If any Event is outside every channel's domain.
* `NameError`: If any Event has a name already associated with another Event. Cannot have two Events with the same name.

__________

#### dissociate

```
dissociate(event_name)
```

Removes any association the biosignal has with an Event with the given name.

Parameters:

* `event_name` _(str)_: The name of the Event to dissociate.

Returns: `None`

Raises:
* `NameError`: If there's no Event named `event_name` associated to the biosignal.

__________

#### save

```
save(save_to)
```

Serializes the biosignal in a `.biosignal` file.

Parameters:

* `save_to` _(str)_: The path (directory + name) where to save the biosignal.

Returns: `None`

Raises:
* `SomeError`: Describe when and why.








__________

#### name

```
signature
```

Description

Parameters:

* `1` _(type)_: Description.
* `2` _(type)_: Description.

Returns:

`what` _(type)_: Description.

Raises:
* `SomeError`: Describe when and why.
