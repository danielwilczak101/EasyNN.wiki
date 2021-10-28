Lets talk about how to make an untrained model.


I think we should go over sections of untrained model.
1. Setting up your data
2. Setting up your basic model
3. Attributes to change
4. Callbacks.
5. Using your trained model.

Show a full example of maybe MNIST number.

```Python
from EasyNN.model import Network, Normalize, Randomize, ReLU, LogSoftMax
from EasyNN.examples.mnist.number.data import dataset

# Create the mnist model.
model = Network(
    Normalize(1e-3), Randomize(0.01),
    1024, ReLU,
    256, ReLU,
    10, LogSoftMax,
)

model.training.data = dataset
```