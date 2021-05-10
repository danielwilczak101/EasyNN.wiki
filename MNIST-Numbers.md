### User code:
This is what the user will see when we use the networks.

#### Pre-trained:
```Python
from EasyNN.examples.mnist import images, labels, show, model

# Shows me the first image in the dataset. Second value is optional.
show(images[0],labels[0])

# Tells me what the image is.
model(images[0])
```

#### Not trained:
```Python
from EasyNN.examples.mnist import images, labels, show
from EasyNN import Classifier

# Train several models and take the best one.
model = Classifier(images, labels)

# Shows me the first image in the dataset. Second value is optional.
show(images[0],labels[0])

# Tells me what the image is.
model(images[0])
```