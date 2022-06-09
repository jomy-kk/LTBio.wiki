A Feature Selector is a <a href="[Abstract] PipelineUnit">Pipeline Unit</a>. Meaning, you can instantiate one and include it in a <a href="[Class] Pipeline">Pipeline</a>.

### How to instantiate

Give a selection function that decides whether an array of `float`s of a feature, it decides if that feature should be kept or not. So, it returns `True` if that feature is to be kept, and `False` otherwise. You should create your own function and pass it to the initializer:

```
def my_selection_function(array: np.array) -> bool:
    # TODO Analyse the values and decide if the feature they represent should be kept or not.

selector = FeatureSelector(my_selection_function, name = 'My first feature extractor')
```

You may also name the Feature Selector.

### How to use it

#### In a Pipeline

Add it to a <a href="[Class] Pipeline">Pipeline</a>:

```
pipeline.add(selector)
```

#### Independently 

Or apply it directly to a <a href="404">Features</a> packet:

```
selected_features = extractor.apply(features)
```

A new `Features` packet will be returned only with the features that passed the selection function. You can access them by indexing (`[]`) operations:

```
average_timeseries = selected_features['mean']
```
