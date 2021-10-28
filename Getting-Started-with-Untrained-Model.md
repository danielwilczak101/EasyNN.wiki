Lets talk about how to make an untrained model.


I think we should go over sections of untrained model.
1. Setting up your data
2. Setting up your basic model
3. Attributes to change
4. Callbacks.
5. Using your trained model.

Show a full example of maybe MNIST number.

```Python


from EasyNN.examples.mnist.number.untrained import model
from EasyNN.examples.mnist.number.data import dataset
from EasyNN.model import Model

images, labels = dataset

# Train the model.
model.train()
model.save("number")

# Load the saved model
model = Model.load("number")


```