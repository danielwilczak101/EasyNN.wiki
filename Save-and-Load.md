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

```Python
# Create the mnist model.
model = Network(
    Normalize(1e-6),
    Randomize(0.3), 1024, ReLU,
    Randomize(0.2), 256, ReLU,
    Randomize(0.1), 256, ReLU,
    Randomize(0.03), 10,  LogSoftMax
)
```



Click here to see a [Save full example](https://github.com/danielwilczak101/EasyNN/wiki/Save-and-Load#full-example).

## Loading Model:
To load a model its only two lines. Importing the base model class and loading your saved model by using its name.
```Python
from EasyNN.model import Model

model = Model.load("name")
```

Click here to see a [Load full example](https://github.com/danielwilczak101/EasyNN/wiki/Save-and-Load#full-example).

<br />
<br />

### Full example:
This full example creates the an [XOR model](https://towardsdatascience.com/how-neural-networks-solve-the-xor-problem-59763136bdd7), trains the model and saves it.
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
# validation accuracy hits above 90% two times.
model.callback(
    cb.ReachValidationAccuracy(limit=0.90, patience=2),
)

# Print the accuracy and iteration count every 10 iterations.
model.print.on_validation_start(iteration=True,accuracy=True)
model.print.on_training_start(iteration=True, frequency=10)

# Always at the end of your setup
model.train()

# Save your model so that you can use it later.
model.save("xor")
```

#### Output:
```
Iteration: 0
Iteration: 10
Iteration: 20
Iteration: 30
Iteration: 40
Iteration: 44, Validation Accuracy: 0.76171875
Iteration: 50
Iteration: 60
Iteration: 70
Iteration: 80
Iteration: 89, Validation Accuracy: 1.0
Iteration: 90
Iteration: 100
Iteration: 110
Iteration: 120
Iteration: 130
Iteration: 135, Validation Accuracy: 1.0
Parameters saved.
```


### Load Full example:
This example is using the [XOR model](https://towardsdatascience.com/how-neural-networks-solve-the-xor-problem-59763136bdd7) example above.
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

