A Biosignal is a set of channels measuring a biological variable. Each channel is represented by a [Timeseries](https://github.com/jomy-kk/IT-PreEpiSeizures/wiki/%5BClass%5D-Timeseries). It is an **abstract** class, meaning objects cannot be instantiated from it. Each Biosginal has a type corresponding to its acquisition modality. Types are:

* Electrocardiography (ECG) [[See Class](404)]
* Electromyography (EMG) [[See Class](404)]
* Accelerometry (ACC) [[See Class](404)]

These types, each codified in their own class, inherit the properties and general behavior from Biosignal. Hence you will always have objects of these classes.

### Properties

Any type of Biosignal has the following properties:

* 1+ channel names (in strings)
* 1 acquisition location (in BodyLocation)
* 1 patient (in Patient)
* 1 source (in BiosignalSource)
* 1 name (in string) - optional


### Getters and Setters

You can only reset the name after instantiation of any type of Biosignal. Other getter available are:

* `channel_names` gets the labels of the channels;
* `n_channels` gets the number of channels;
* `acquisition_location` gets the body location where the biosignal was acquired;
* `source` gets the source where the Biosignal was acquired (hospital, device, etc.);
* `patient_code` gets the code of the patient whose the biosignal belongs;
* `patient_coditions` gets the information about the medical conditions the patient has;
* `type` gets the biosignal modality.

Due to privacy-by-design, you cannot access any other patient information.


### Operations

#### Concatenation

`biosignal3 = biosignal1 + biosignal2` concatenates the beginning of all channels of `biosignal2` to the end of `biosignal1`, and stores it in `biosignal3`.

`biosignal1 += biosignal2` concatenates the beginning of all channels of `biosignal2` to the end of `biosignal1`, and stores it in `biosignal1`.

#### Slicing

`biosignal2 = biosignal1['2022-01-01 12:00' : '2022-01-01 13:30']` gets the slice of all channels of `biosignal1` from 12 AM to 1:30 PM, and stores it in `biosignal2`.

#### Filtering

The method `filter(Filter f)` applies a designed filter `f` to all channels of a biosignal. [See class [Filter](404)]


### Print

You can print a description of a Biosignal to know what is inside using `print(biosignal1)`. Something similar to this will propmt:

```
Name: My Biosignal I collected the other day
Type: ECG
Number of channels: 3
Source: vEEG from Hospital de Santa Maria
Patient: #53 (Epilepsy)
Day: 09-01-2022
Total recording hours: 5142 h
```
