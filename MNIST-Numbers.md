### Dataset features:
* Download the numpy mnist datasets when calling images,labels
* Show images from the MNIST dataset.  
* Be able to test your own number images.  
* Show the users image when scaled to 28x28.
* Compare your image to a dataset image.
* Filter images given by the user to make them similar to the datasets images.  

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