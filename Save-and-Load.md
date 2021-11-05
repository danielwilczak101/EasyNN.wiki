Saving and loading your trained model is critical. No one wants to spend hours training to just use there model once. EasyNN handles saving and loading in a few lines.

## Saving Model
This is all you need once your model has been saved.
```Python
model.save("name")
```

Saving the model will output two files. The **parameters file** are all the models optimized numbers. The **structure** is a pickle file that stores most of the code necessary to run a model.
```Bash
name_parameters.npz
name_structure.pkl
```

#### Full example:
```Python
PUT FULL UNTRAINED EXAMPLE.
```

## Loading Model
To load a model its only two lines. Importing the base model class and loading your saved model by using its name.
```Python
from EasyNN.model import Model

model = Model.load("name")
```

#### Full example:
```Python
PUT FULL UNTRAINED EXAMPLE.
```


