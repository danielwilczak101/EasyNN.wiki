Lets talk about how to make an untrained model.


I think we should go over sections of untrained model.
1. Setting up your data
2. Setting up your basic model
3. Attributes to change
4. Callbacks.
5. Using your trained model.

Show a full example of maybe MNIST number.

```Python
@model.on_optimization_start
def setup(model):
    model.validation.batch = MiniBatch(1024)

@model.on_validation_end
def terminate(model):
    if model.accuracy(*model.validation.sample) > model.validation.accuracy_limit:
        model.validation.successes += 1
    else:
        model.validation.successes = 0
    model.stop_training |= model.validation.successes >= model.validation.accuracy_patience

```