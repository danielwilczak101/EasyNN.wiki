Every trained model allows for a ``model.show()`` function that will output the data in a format that follows the datasets form. A few examples can be seen below.

#### Number MNIST Dataset:
To learn more about the [MNIST handwritten dataset](https://github.com/danielwilczak101/EasyNN/wiki/MNIST-Numbers).
```Python
from EasyNN.examples.mnist.number.trained import model
from EasyNN.examples.mnist.number.data import dataset

images, labels = dataset

model.show(images[0])
```

#### Output:
<p>
  <img width="350px" height="300px"  src="https://github.com/danielwilczak101/EasyNN/blob/media/images/five_example_show.png">
</p>

