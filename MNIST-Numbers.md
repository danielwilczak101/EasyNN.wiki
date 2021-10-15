<p align="center">
  <img src="https://github.com/danielwilczak101/EasyNN/blob/media/images/MnistExamples.png">
</p>


## MNIST Number:
The MNIST dataset is an acronym that stands for the Modified National Institute of Standards and Technology dataset. It is a dataset of 60,000 small square 28×28 pixel grayscale images of handwritten single digits between 0 and 9.

### Model:
```Python
from examples.mnist.number.trained import model

print(model.classify(image))
```

### Full example:
More info can be found about [converting images](https://github.com/danielwilczak101/EasyNN/wiki/Image-Utility) in the utilities section.
```Python
from EasyNN.dataset.mnist.number import model
from EasyNN.utilities.image.image import Image
from EasyNN.utilities.download import download

# Download an example image.
download("four.jpg","https://bit.ly/3lAJrMe")

format_options = dict(
    grayscale=True,
    invert=True,
    process=True,
    contrast=30,
    resize=(28, 28),
    rotate=3,
)

# Converting your image into the correct format for the mnist number dataset.
image = Image("four.jpg").format(**format_options)

print(model.classify(image))
```
### Output
```bash
Downloading numbers.npz...
Download complete.
Downloading model.npz...
Download complete.
Downloading four.jpg...
Download complete.
9
```
