Saving and loading your trained model is critical. No one wants to spend hours training to just use there model once. EasyNN handles saving and loading in a few lines.

## Save:
Once your model has been trained. This is all you will need to save. 
```Python
model.save("name")
```

Saving the model will output two files. The **parameters file** are all the models optimized numbers. The **structure** is a pickle file that stores most of the code necessary to run a model.
```Bash
name_parameters.npz
name_structure.pkl
```

Click here to see a [Save full example](https://github.com/danielwilczak101/EasyNN/wiki/Save-and-Load#save-full-xor-example).

## Loading Model:
To load a model its only two lines. Importing the base model class and loading your saved model by using its name.
```Python
from EasyNN.model import Model

model = Model.load("name")
```

Click here to see a [Load full example](https://github.com/danielwilczak101/EasyNN/wiki/Save-and-Load#load-full-example).

<br />
<br />

### Full example:
This full example creates the an XOR model, trains the model and saves it.
```Python
from EasyNN.model import Network, ReLU, LogSoftMax

import EasyNN.callbacks as cb
import numpy as np

# Setup the XOR dataset.
data = np.array([
    [0,0],
    [0,1],
    [1,0],
    [1,1]
] * 100, dtype=int)

labels = np.array([0,1,1,0] * 100, dtype=int)

# Create the Neural Network Model.
model = Network(
    16, ReLU,
    2, LogSoftMax,
)

# Set your models data
model.training.data = (data, labels)

# Set the models labels
model.labels = {
    0: 0,
    1: 1
}

# Change to a small learning rate.
model.optimizer.lr = 0.01

 
# Set when to terminate point. Training will end once your
# validation accuracy hits above 90% three times.
model.callback(
    cb.ReachValidationAccuracy(limit=0.90, patience=3),
)

# Show the accuracy of the model
model.on_validation_start(
    cb.Printer(
        validation_accuracy=True
        )
)

# Print every 20 iterations.
model.on_training_start(
    cb.Printer(
        iteration=True,
        frequency=20)
)

# Always at the end of your setup
model.train()

# Save your model so that you can use it later.
model.save("xor")
```

#### Output:
```
  model.training.iteration = 0
  model.training.iteration = 20
  model.training.iteration = 40
      model.accuracy(*model.validation.sample) = 1.0
    model._optimizer_lr = 0.010625
  model.training.iteration = 60
  model.training.iteration = 80
      model.accuracy(*model.validation.sample) = 1.0
    model._optimizer_lr = 0.0112890625
  model.training.iteration = 100
  model.training.iteration = 120
      model.accuracy(*model.validation.sample) = 1.0
    model._optimizer_lr = 0.01199462890625
Parameters saved.
```


### Load Full example:
```Python
from EasyNN.model import Model
import numpy as np

# Load the trained model we saved.
model = Model.load("xor")

# Classify an example.
print(model.classify(np.array([0,1])))
```

#### Output:
```
1
```

