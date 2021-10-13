Image is used to be able to load and change your image so it looks similar to your datasets image.

Show the functions parameters and then an explanation of each one.


### MNIST Example:
```Python
from EasyNN.dataset.mnist.number import trained_model as model
from EasyNN.utilities.image.image import Image

format_options = dict(
    grayscale=True,
    invert=True,
    process=True,
    contrast=30,
    resize=(28, 28),
    rotate=3,
)

# This file should be downloaded for the user as the example.
file_name = "EasyNN/dataset/mnist/number/images/four.jpg"

# Converting your image into the correct format for the mnist number dataset.
image = Image(file_name).format(**format_options)

model.show(image)
```