A Biosignal is a set of one or more channels measuring a biological variable. Each channel is represented by a <a href="[Class] Timeseries">Timeseries</a> object. See this structure illustrated below:

![biosignal](https://user-images.githubusercontent.com/25588495/167432054-7ec77e72-1639-404e-bb74-235b3600bb27.png)

A Biosignal also has some properties like the patient it belongs to, the body location where it was measured, and the source where it was acquired (instrument, hospital, ...).

### How to instantiate a Biosignal

Biosignal is an abstract class, meaning objects cannot be instantiated from it. You need to instantiate one of its **types**, corresponding to its acquisition modality. Types are:

*  Electrocardiography (ECG) [[See Class](404)]
* Electromyography (EMG) [[See Class](404)]
* Accelerometry (ACC) [[See Class](404)]

These types, each codified in their own class, inherit the properties and general behavior from Biosignal. In the followinf examples, we will show you how to instantiate an ECG, but they are applicable to any other biosignal modality. You have three ways 🤯 of getting a Biosignal to work with!  

#### Way 1: Instantiate a Biosignal from files 📁 

Give the path were the files are located and specify the source (in <a href="[Class] BiosignalSource">BiosignalSource</a>) from where the files come from:
```
biosignal = ECG("path_to_files", HSM)
```
Here, <a href="[BiosignalSource] HSM">HSM</a> represents "Hospital de Santa Maria" 🏥, which is the source of where we acquired some of our biosignals! But you can choose from a variety of biosignal sources like other Portuguese hospitals , Bitalino devices, and ScientISST SENSE boards. If your biosignals don't come from one of these sources, you can even <a href="404">create your own source</a>! 😱

#### Way 2: Instantiate a Biosignal from a Database [comming 🔜]

Give the patient code, the source (in <a href="[Class] BiosignalSource">BiosignalSource</a>) from where the files come from, and the interval of time you want to fetch from the database:
```
biosignal = ECG("path_to_files", HSM)
```

> This feature will only be available in the future, since the Research Database is still being developed.


#### Way 3: Instantiate a Biosignal ad-hoc 0️⃣1️⃣ 

Give a dictionary where the keys are the channel names and the values are teh corresponding Timeseries objects:
```
biosignal = ECG({"xx": timeseriesXX, "yy": timeseriesYY, ...})
```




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
