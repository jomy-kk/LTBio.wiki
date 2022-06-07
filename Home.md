# Long Term Biosignals Framework

## _Tired of np.shape errors and not focusing on your research question?_
_Well, this Framework is about to change your life._

With the goal of abstracting programming technicalities in mind, we have developed a framework to manage all your long-term biosignals and to deal with all the analysis process for you. The days of infinite debugging of data structures are officially over! 🥳

**Ready? <a href="Get Started">Get started here</a>.**


# 📑 Docs by Module

## ⏦ Biosignals

### Biosignals

[Abstract] Biosignal [[See](404)]
* 🫀 Electrocardiography (ECG) [[See Class](404)]
* 🧠 Electroencephalography (EEG) [[See Class](404)]
* 💪🏼 Electromyography (EMG) [[See Class](404)]
* 🫁 Respiration (RESP) [[See Class](404)]
* 💦 Electrodermal Activity (EDA) [[See Class](404)]
* 🏃🏾‍♂️ Accelerometry (ACC) [[See Class](404)]

### Sources

[Abstract] BiosignalSource [[See](404)]
* [Static] MITDB [[See Class](404)]
* [Static] Bitalino [[See Class](404)]
* [Static] ScientISST SENSE [[See Class](404)]

### Timeseries

* Timeseries
* Unit


## 🩺 Clinical

* Patient
* Body Location

### Medical Conditions

[Abstract] MedicalCondition
* Epilepsy

### Medication

[Abstract] Medication

### Surgical Procedure

[Abstract] SurgicalProcedure

## 🧹 Processing

* Segmenter (📦 PipelineUnit)

### Filters

[Abstract] Filter (📦 PipelineUnit)
* TimeDomainFilter
* FrequencyDomainFilter

## 🔍 Features

* FeatureExtractor (📦 PipelineUnit)
* FeatureSelector (📦 PipelineUnit)
* Features

* [Static] TimeFeatures


## 🪄 Machine Learning

### Models

[Abstract] SupervisedModel
* SkLearnModel

### Trainers

* SupervisingTrainer (📦 PipelineUnit)
* SupervisedTrainConditions
* SupervisedTrainResults
* SupervisedTrainReport

## 📦 Pipeline

[Abstract] PipelineUnit

## 📈 Reports

Comming soon