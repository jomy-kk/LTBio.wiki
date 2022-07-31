This package offers silent integration with the most popular machine learning Python libraries (SkLearn, PyTorch, ...). The idea is that you design your models as usual, by making use of the structures of these libraries. Once your design is ready, you may instantiate a model with it, using the `MLModel` subclass corresponding to that library. For instance, class `TorchModel` allows you to instantiate a neural network designed with PyTorch modules. This and other model classes are under the subpackage `models`.

To train models easily, inclusively within pipelines, you should use an agent from subpackage `trainers`. For instance, `SupervisingTrainer` trains a given model in a supervised way and outputs the train and test results, metrics and plots you specify. Analogously, subpackage `predictors` has agents to make predictions with already trained models.

**Subpackages Documentation:**

* **[models](#models)**: Generic classes to represent models, their state and actions.
* **[trainers](#trainers)**: Agents to train and test models.
* **[predictors](#predictors)**: Agents to make predictions with trained models.
* **[datasets](#datasets)**: Data wrappers for objects and targets.

# 🖋 Quick Start

### Create Models

Any `MLModel` has the same structure: it holds a `design`, and has the `train` and `test` methods. To instantiate a model, essentially we need to give a `design`.

Let's suppose we have this regressor architecture designed with SkLearn:
```
from sklearn.ensemble import GradientBoostingRegressor
design = GradientBoostingRegressor(n_estimators=500, max_depth=4, min_samples_split=5)
```

Since the design comes from the SkLearn library, we will instantiate a specific type of `MLModel` - a `SkLearnModel`.
To instantiate it, simply pass the `design` as argument :
```
from líbio.ml.models import SKLearnModel
model = SkLearnModel(design, name='My first model')
```
### Train and Test

To train the model, you need to provide a `Dataset` containing objects and targets of training. Objects are the inputs to the model and targets are the respective expected outputs. [How to create a Dataset?](#datasets)

Use method `train`, specifying a set of train conditions and a set of results to analyse later:
```
from ml.trainers import SupervisedTrainConditions
from ml.metrics import MeanSquaredError, Accuracy
conditions1 = SupervisedTrainConditions(loss='squared_error', learning_rate=0.02, test_ratio=0.2, shuffle=False)
results = model.train(dataset, conditions1, (MeanSquaredError, Accuracy))
```

Use method `test` to test the model with the last trained parameters, specifying a set of results to analyse later:
```
results = model.test(dataset, (MeanSquaredError, Accuracy))
```

### TTT: Train, Test and Tune (but faster 💨)

Using the `train` and `test` methods, as shown above, can be quite repetitive when we are still investigating the best configuration.
So, it is recommended to use the agents provided in subpackage `trainers`, which repeat this process for us in a variety of conditions and tells us which is best. Plus, they are reusable for further datasets. Since this is a supervised model, we will get a `SupervisingTrainer` to train it. And we have to define a set of train conditions under which this agent will train the model, and a set of results we will want to analyse later.
```
from ml.trainers import SupervisingTrainer, SupervisedTrainConditions
from ml.metrics import MeanSquaredError, Accuracy
conditions2 = SupervisedTrainConditions(loss='squared_error', learning_rate=0.5, test_size=0.2, shuffle=False)
conditions3 = SupervisedTrainConditions(loss='squared_error', learning_rate=0.01, test_ratio=0.2, shuffle=True)
[...]
trainer = SupervisingTrainer(model, (conditions1, conditions2, conditions3), (MeanSquaredError, Accuracy), name='GBR Trainer')
```

To start the training process, since `SupervisingTrainer` objects are pipeline units, simply call `apply` or add it to a pipeline.
To use `apply` on your own, i.e. without a pipeline, you need to create and provide a `Dataset` yourself:

```
results = trainer.apply(dataset)
```

If you use `trainer` inside a pipeline, datasets are dealt internally. See [Pipeline](Pipeline) package.
```
pipeline.add(trainer)
pipeline.applyAll(...)
```

Either way, `SupervisingTrainer` agents return a `SupervisedTrainResults` object, and produce a PDF report. From the `results` object you may find every performance metric and plot you specified to be produced.

### Make Predictions

To make predictions on an already trained model, it is recommended to use a `Predictor` agent. This is an agent that makes predictions on any model. You should pass `model` as argument, as well as the set of results you will want to analyse later:
```
from ml import Predictor
predictor = Predictor(model, (MeanSquaredError, Accuracy), name='GBR Predictor')
```

To make predictions, since `Predictor` objects are pipeline units, simply call `apply` or add it to a pipeline.
To use `apply` on your own, i.e. without a pipeline, you need to provide a `Dataset` containing objects to make predictions on.

```
results = predictor.apply(dataset)
```

If you use `predictor`  inside a pipeline, datasets are dealt internally.
```
pipeline.add(predictor)
pipeline.applyAll(...)
```

🏁 That's it. You have learnt the general workflow of creating and training models, and later make new predictions on unseen data! Check out the full documentation of each subpackage below.

# .models

# .trainers

# .predictors

# .datasets